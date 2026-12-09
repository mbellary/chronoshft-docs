---
spec_id: COL-03
title: Heap priority and handle removal
crate: nexus-collections
status: Draft
version: 0.1.0
satisfies:
  - src/heap.rs
  - src/lib.rs
verified_by:
  - tests/heap_test.rs
  - tests/miri_tests.rs
  - benches/perf_heap_cycles.rs
---

# COL-03 — Heap priority and handle removal

**A pairing heap returns the smallest priority next and can remove a particular node through its handle.**

## Layer A: Language-agnostic contract

**Keep the smallest node at the root and repair order when removing a node.**

### 1. Purpose & scope

**Use the heap when scheduling by next deadline or priority and when a caller may need to cancel a known item.**

A *priority queue* chooses the next item by value. A *pairing heap* implements it as a tree that can join two subtrees with one comparison of their roots. Keep any application ID index outside the heap. Use the reference and storage lifecycle in [COL-01](01-slab-ownership-and-capacity.md).

### 2. Domain model & invariants

**Every parent sorts before or equal to each of its children, so the root is a minimum.**

#### 2.1 Definitions

**The root is the top node, and siblings are children of the same parent.**

Each node has a value, a parent, its first child, two sibling links, and an owner marker. A detached node has no active links or owner. The priority is the ordering of the stored value itself.

#### 2.2 Invariants

**Each reachable node is owned by this heap and retains its ordering value while linked.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| HEAP-01 | Structure | An empty heap has no root and length zero. A nonempty heap is one acyclic tree of exactly length nodes. Its root has no parent or siblings. |
| HEAP-02 | Order | For every parent and child, parent value compares less than or equal to child value. Comparisons remain consistent throughout membership, including comparisons affected by interior state. |
| HEAP-03 | Ownership | Each linked node carries this heap's membership marker and one heap-owned reference. Caller handles may keep a detached node live after removal. |
| HEAP-04 | Equal priority | Equal values can coexist as separate nodes. When a particular tie order is required, include a tie-breaker in the ordering value. |

### 3. Operations & state transitions

**Join roots on insertion, and join the removed node's children in two passes on removal.**

| Req ID | Operation | Input and post-condition |
| --- | --- | --- |
| HEAP-05 | Join two roots | Compare root values. Choose the smaller root, or the first argument on equality, and prepend the other root to its child list. Update parent and sibling links. |
| HEAP-06 | Link or push | Require a detached existing node, or allocate a new one from its slab. Set membership, acquire one heap reference, and join with the existing root if present. Increment length. A failed bounded allocation returns the input without changing the heap. |
| HEAP-07 | Peek and inspect | Return root access, or absence on empty. Read length, emptiness, or whether a handle belongs to this heap. Preserve membership and counts. |
| HEAP-08 | Pop the minimum | Return absence on empty. Otherwise detach the root, replace it with the paired merge of its children, decrement length, and transfer the heap reference to the result handle. |
| HEAP-09 | Unlink a specific node | Require membership. For the root, use the same structural repair as pop. Otherwise cut the node from its sibling chain, merge its children, and join the merged result to the main root if present. Decrement length and release the heap's reference. |
| HEAP-10 | Drain or conditionally drain | Each step pops the current minimum. For a conditional drain, test the current minimum first. A false result yields absence and preserves that node. Dropping either iterator leaves unconsumed nodes in the heap. |
| HEAP-11 | Clear | Visit every linked node, clear membership and structural links, and release every heap-owned reference through the issuing slab. Clear root and length. |

To merge a sibling chain, join adjacent roots left to right, retaining a final unpaired root when the count is odd. Then fold the winners right to left, passing the accumulated root as the first argument to each join. Clear the final root's parent. A chain of zero children yields no root. A chain of one child yields that child as root.

| Stage | Root or root candidates |
| --- | --- |
| Remove root 10 | Children in link order are 40, 30, 20 |
| Pair left to right | Join 40 with 30 to get 30. Keep the unpaired 20. |
| Fold right to left | Join 20 with 30 to get 20. |
| Resume scheduling | 20 is now the minimum. |

To change a node's ordering value, unlink it first. Release the handle if replacing the node. If retaining the detached node, acquire a valid mutable borrow, change its value, end the borrow, and link again.

### 4. Acceptance criteria (Gherkin)

**Verify minimum-first behavior, deletion by handle, and partial draining.**

```gherkin
Feature: Pairing-heap priority

  Scenario: Pop using priority rather than insertion sequence (HEAP-02, HEAP-06, HEAP-08)
    Given deadlines 30, 10, and 20 pushed in that order
    When the caller pops three times
    Then the values are 10, 20, and 30 in that order
    And each returned handle refers to a detached node

  Scenario: Cancel a node by its handle (HEAP-03, HEAP-09)
    Given a heap with deadlines 10, 20, and 30 and the handle for 20
    When the caller unlinks 20
    Then the handle remains valid and the heap length is two
    And the remaining deadlines pop in the order 10, 30

  Scenario: Stop draining before a future deadline (HEAP-07, HEAP-10)
    Given deadlines 10 and 30 and a predicate accepting values at most 15
    When the caller collects the due values and drops the drain
    Then the drain has returned only 10
    And the heap still contains 30

  Scenario: Capacity failure preserves the root (HEAP-06)
    Given a heap occupying the sole slot of its bounded slab with deadline 30
    When the caller attempts to push deadline 10
    Then Full returns 10 and the root still contains 30
```

## Layer B: Rust target binding

**Use an ordered value type and an Rc slab with a matching `HeapNode<T>`.**

### 1. Public signatures & attributes

**Use `Ord` to define priority and `RcSlot` to own or cancel a particular node.**

Types are available under `nexus_collections::slab::heap`. `Heap` and `HeapNode` are also re-exported under `slab`. The table uses `N = HeapNode<T>` and `H = RcSlot<N>`.

| Receiver | Public methods |
| --- | --- |
| `HeapNode<T>` | `new(value: T) -> Self`, `is_linked(&self) -> bool`, `value(&self) -> &T`, `#[doc(hidden)] into_value(self) -> T`. The `value: T` field is public. |
| `Heap<T: Ord>` | `new() -> Self`, `len(&self) -> usize`, `is_empty(&self) -> bool`, `peek(&self) -> Option<&N>`, `contains(&self, handle: &H) -> bool`. Implements `Default`. |
| `Heap<T: Ord>` | `try_push(&mut self, slab: &nexus_slab::rc::bounded::Slab<N>, value: T) -> Result<H, Full<T>>`, `push(&mut self, slab: &nexus_slab::rc::unbounded::Slab<N>, value: T) -> H` |
| `Heap<T: Ord>` | `link(&mut self, handle: &H)`, `unlink(&mut self, handle: &H, slab: &impl RcFree<N>)`, `pop(&mut self) -> Option<H>`, `clear(&mut self, slab: &impl RcFree<N>)` |
| `Heap<T: Ord>` | `unsafe fn link_unchecked(&mut self, handle: &H)`, `unsafe fn unlink_unchecked(&mut self, handle: &H, slab: &impl RcFree<N>)` |
| `Heap<T: Ord>` | `drain(&mut self) -> Drain<'_, T>`, `drain_while<F: FnMut(&N) -> bool>(&mut self, pred: F) -> DrainWhile<'_, T, F>` |

Both drains yield items of type `H`. Release each yielded handle through its issuing slab. `Drain` implements `ExactSizeIterator` with length equal to remaining heap size. `DrainWhile` may evaluate its predicate again on a subsequent call to `next` after returning `None`.

### 2. Memory & performance guarantees

**Insert and peek perform fixed structural work, while removing a node can revisit each of its direct children.**

| Operation | Structural time | Storage used during the operation |
| --- | --- | --- |
| Peek, length, membership | O(1) | O(1) working state |
| Link or push | O(1), plus slab allocation for a push | One new node for push. Linking an existing node allocates no slot. |
| Pop or unlink | O(log n) amortized. O(d + 1) structural work for a removal with d direct children. | Reuse links for the two-pass merge with O(1) working state and no extra node. |
| Clear | O(n), plus slot return and destruction | Iteratively reuses links, without a recursive traversal stack. |

A node contains four pointer-sized links and a native owner word in addition to its value. This is 40 bytes of link and owner fields on a 64-bit target before the Rc cell metadata and alignment costs. Bounds assume constant-cost value comparisons. A single removal can touch a number of nodes proportional to heap size.

### 3. Compile-time vs. runtime boundary

**Rust requires `Ord`, and the caller keeps each linked node's ordering stable.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| HEAP-02 | Value has no `Ord` implementation | Compile time | `Heap<T: Ord>` bound |
| HEAP-02, HEAP-04 | Ordering changes while linked or ties need application ordering | Caller contract | Keep the ordering value stable. Use a tie-breaker in `T` where needed. |
| HEAP-06, HEAP-09 | Link a linked node or unlink from the wrong heap | Runtime | Checked variants panic. Unchecked variants require correct membership as a safety precondition. |
| HEAP-06 | Bounded slab is exhausted | Runtime | `Err(Full(value))` |
| HEAP-10 | Heap modified while a drain borrows it | Compile time | The drain holds a mutable borrow of the heap. |
