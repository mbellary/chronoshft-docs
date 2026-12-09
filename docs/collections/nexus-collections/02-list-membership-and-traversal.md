---
spec_id: COL-02
title: List membership and traversal
crate: nexus-collections
status: Draft
version: 0.1.0
satisfies:
  - src/list.rs
  - src/lib.rs
verified_by:
  - tests/list_test.rs
  - tests/cursor_test.rs
  - tests/miri_tests.rs
  - benches/perf_list_cycles.rs
---

# COL-02 — List membership and traversal

**A list keeps items in a chosen sequence and can remove or reposition a known item directly through its handle.**

## Layer A: Language-agnostic contract

**Represent the sequence with links from each node to both its neighbors.**

### 1. Purpose & scope

**Use the list for queues that need both end operations and cancellation of a specific pending item.**

A job scheduler can append jobs in arrival order and cancel a job using its saved handle. The application resolves a job ID to a handle. The list maintains order and membership. Storage and release follow [COL-01](01-slab-ownership-and-capacity.md).

### 2. Domain model & invariants

**Maintain a single chain whose forward and backward links describe the same sequence.**

#### 2.1 Definitions

**The head and tail are the first and last nodes, and a cursor records a position in the sequence.**

A node has one payload, two neighbor links, and a membership marker. A detached node has empty links and no owner. A cursor state is before the first node, at a particular node, or after the last node.

#### 2.2 Invariants

**Each linked node belongs to one list and contributes one to that list's length.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| LIST-01 | Chain | Empty means no head or tail and length zero. The head has no previous node and the tail has no next node. Every adjacent pair points to each other. |
| LIST-02 | Membership | Follow next links from the head to reach exactly the length's worth of nodes once. Each reachable node records the list's identity and has one list-owned reference. |
| LIST-03 | Detached state | Removing a node clears both links and its owner marker. Any remaining caller handle still refers to the same node and payload. |

### 3. Operations & state transitions

**Change only neighboring links, end pointers, and ownership when adding or removing a known node.**

| Req ID | Operation | Valid input and result |
| --- | --- | --- |
| LIST-04 | Link at an end or beside an anchor | Receive a detached node and, for relative placement, an anchor linked to this list. Splice the node between its new neighbors or at the requested end. Update the end pointers when the sequence boundary changes. Increment length and acquire one reference. |
| LIST-05 | Push a value | Obtain a new node from the selected slab and link it at the requested end. Return a caller handle. Bounded failure returns the original value and preserves the list. |
| LIST-06 | Unlink or pop | For unlink, require membership and release the list's reference. For pop, return absence on an empty list or transfer the end node's list reference to the caller. In either successful removal, connect the old neighbors, update boundary pointers and length, and mark the removed node detached. |
| LIST-07 | Move to an end | Require membership. Rewire the node at the requested end and preserve length and reference count. A move to the current end is a no-op. |
| LIST-08 | Inspect | Read length, emptiness, and end nodes. Test an individual handle's membership and end position with constant work. |
| LIST-09 | Traverse | Forward from before-start enters the head. Forward from a node follows its next link. A missing successor enters after-end. Backward mirrors these rules. A forward step at after-end or a backward step at before-start reports failure. |
| LIST-10 | Remove at cursor | Require a current node. Return one owned handle, then position at the removed node's former successor or after-end. Conditional removal tests the current node once and preserves position and membership if false. |
| LIST-11 | Clear | Unlink every node, release all list-owned references through the slab, and reset length and ends. |

| Step | List sequence | Cursor |
| --- | --- | --- |
| Create forward cursor | 41, 42, 43 | Before-start |
| Advance twice | 41, 42, 43 | At 42 |
| Remove | 41, 43 | At 43 |
| Advance | 41, 43 | After-end |
| Advance backward | 41, 43 | At 43 |

### 4. Acceptance criteria (Gherkin)

**Verify singleton boundaries, local movement, and the cursor's position after removal.**

```gherkin
Feature: Intrusive list membership and traversal

  Scenario: Remove the only node (LIST-01, LIST-03, LIST-06)
    Given a list with one node
    When the caller pops the back
    Then the popped node is detached and the list has no head or tail
    And the list length is zero

  Scenario: Move while retaining the node's address (LIST-02, LIST-07)
    Given a list containing 41, 42, 43 in that order
    When the caller moves the handle for 42 to the front
    Then the sequence is 42, 41, 43
    And the length and each reference count are unchanged

  Scenario: Remove a middle node during traversal (LIST-09, LIST-10)
    Given a cursor positioned on 42 in the sequence 41, 42, 43
    When the caller removes the current node
    Then the returned handle contains 42
    And the cursor is already positioned on 43

  Scenario: Reject a second membership (LIST-02, LIST-04)
    Given a node linked to one list
    When a checked link operation tries to add that node to another list
    Then it panics before adding any membership
```

## Layer B: Rust target binding

**Use `List<T>`, `ListNode<T>`, and an Rc slab whose node type matches.**

### 1. Public signatures & attributes

**Checked methods validate membership at runtime, and the unchecked variants require the caller to establish it.**

The types are in `nexus_collections::slab::list`. `List` and `ListNode` are also available directly under `slab`. The table uses `H = RcSlot<ListNode<T>>` and `N = ListNode<T>` as abbreviations.

| Receiver | Public methods |
| --- | --- |
| `ListNode<T>` | `new(value: T) -> Self`, `is_linked(&self) -> bool`, `#[doc(hidden)] into_value(self) -> T`. Payload field `pub value: T`. |
| `List<T>` | `new() -> Self`, `len(&self) -> usize`, `is_empty(&self) -> bool`, `front(&self) -> Option<&N>`, `back(&self) -> Option<&N>`. Implements `Default`. |
| `List<T>` | `link_front(&mut self, handle: &H)`, `link_back(&mut self, handle: &H)`, `link_after(&mut self, after: &H, handle: &H)`, `link_before(&mut self, before: &H, handle: &H)` |
| `List<T>` | `try_push_front` and `try_push_back` take `(&mut self, slab: &nexus_slab::rc::bounded::Slab<N>, value: T) -> Result<H, Full<T>>`. `push_front` and `push_back` take the same arguments with `rc::unbounded::Slab<N>` and return `H`. |
| `List<T>` | `unlink(&mut self, handle: &H, slab: &impl RcFree<N>)`, `pop_front(&mut self) -> Option<H>`, `pop_back(&mut self) -> Option<H>`, `clear(&mut self, slab: &impl RcFree<N>)` |
| `List<T>` | `contains(&self, handle: &H) -> bool`, `is_head(&self, handle: &H) -> bool`, `is_tail(&self, handle: &H) -> bool`, `move_to_front(&mut self, handle: &H)`, `move_to_back(&mut self, handle: &H)` |
| `List<T>` | `unsafe fn link_front_unchecked`, `link_back_unchecked`, `unlink_unchecked`, `move_to_front_unchecked`, `move_to_back_unchecked`. Each keeps the corresponding checked signature and skips the membership check. |
| `List<T>` | `cursor(&mut self) -> Cursor<'_, T>` starts before-first. `cursor_back(&mut self) -> Cursor<'_, T>` starts after-last. |
| `Cursor<'a,T>` | `advance(&mut self) -> bool`, `advance_back(&mut self) -> bool`, `current(&self) -> Option<&N>`, `remove(&mut self) -> H`, `remove_if(&mut self, f: impl FnOnce(&N) -> bool) -> Option<H>` |

When processing a cursor, inspect `current` after a successful removal before advancing again. Advancing immediately would skip the successor.

### 2. Memory & performance guarantees

**Each list node carries two links and one owner word, so moving or unlinking a known node takes fixed structural work.**

- **Metadata.** The list stores a head pointer, a tail pointer, a length, and a native owner ID. Each node stores two pointer-sized links and a native owner ID in addition to its value. On a 64-bit target those node metadata fields account for 24 bytes before the reference-counted cell and padding.
- **Single operation.** End access, membership, placement around a known node, end movement, unlink, pop, and one cursor step use O(1) structural work. Linking an existing node does not allocate or move its payload.
- **Traversal.** Visiting all nodes takes O(n) structural work and a cursor with constant state. Clearing also visits all nodes. Slab allocation, slot return, and user cleanup add the costs in [COL-01](01-slab-ownership-and-capacity.md).
- **Layout boundary.** Pointer-following can touch different cache lines on each step. The Rust node type has no public byte layout guarantee and the list offers no fixed latency.

### 3. Compile-time vs. runtime boundary

**A mutable borrow prevents concurrent cursor changes, while checked operations detect invalid positions and membership.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| LIST-04 | New node already linked or anchor belongs elsewhere | Runtime | Checked link methods panic before rewiring. |
| LIST-06, LIST-07 | Wrong owner or detached node | Runtime | Checked unlink and move panic on membership mismatch. |
| LIST-04, LIST-06, LIST-07 | Membership bypass | Unsafe caller contract | Pass a detached node for unchecked link and a node linked to this list for unchecked unlink or move. |
| LIST-05 | Bounded allocation fails | Runtime | Return `Err(Full(value))`. |
| LIST-09, LIST-10 | Additional list access during cursor use | Compile time | Cursor holds an exclusive borrow of the list. |
| LIST-10 | Removal requested at a boundary | Runtime | `remove` and `remove_if` panic. `current` returns `None`. |
