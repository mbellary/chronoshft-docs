---
spec_id: COL-01
title: Slab-backed ownership and capacity
crate: nexus-collections
status: Draft
version: 0.1.0
satisfies:
  - Cargo.toml
  - src/lib.rs
  - src/list.rs
  - src/heap.rs
  - src/btree.rs
  - src/rbtree.rs
verified_by:
  - tests/list_test.rs
  - tests/heap_test.rs
  - tests/btree_test.rs
  - tests/rbtree_test.rs
  - tests/miri_tests.rs
---

# COL-01 — Slab-backed ownership and capacity

**The slab owns the storage, and every collection or caller that holds a node must release it to the slab that issued it.**

## Layer A: Language-agnostic contract

**Keep storage lifetime, collection membership, and caller ownership separate.**

### 1. Purpose & scope

**Use a fixed pool to enforce a node budget or a growable pool to admit new nodes when more storage is needed.**

A *slab* is a pool of same-sized, reusable slots. A *node* is the stored record that contains user data and links used by a collection. Each collection operates on nodes of a single type. This contract defines which component may access and release each node. The collection-specific contracts define ordering and removal behavior.

### 2. Domain model & invariants

**A slot enters the free pool only after its last release obligation is discharged.**

#### 2.1 Definitions

**A handle is a token that refers to a live node, and a borrow grants temporary access without transferring ownership.**

A list or heap node uses *reference counting*, meaning its slot records how many release obligations remain. A tree uses exclusive ownership of each node and lends key or value references while the tree is borrowed. The *issuing slab* is the exact pool instance that allocated the slot.

#### 2.2 Invariants

**Every reachable node must be live in the issuing slab and remain accessible to the owner thread.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| OWN-01 | Provenance and lifetime | Use one issuing slab per collection. The slab may serve multiple collections with matching node types. It outlives all nodes, handles, and borrows from them. |
| OWN-02 | Reference accounting | A live list or heap node's count equals caller-held obligations plus one if linked. A linked node can remain live with only the collection's reference. A detached node can remain live with only caller references. |
| OWN-03 | Tree ownership | Each tree node holds one exclusive slot obligation. Borrowed key and value references end before an operation moves or releases the corresponding entries. |
| OWN-04 | Thread locality | Run collection operations and release obligations on the owner thread. |
| OWN-05 | Capacity units | Capacity counts occupied node slots across all users of the slab. Count detached nodes with outstanding handles and count tree nodes independently of tree entries. |

### 3. Operations & state transitions

**Linking acquires a reference, popping transfers it, and clearing releases it.**

| Req ID | Operation | Input and post-condition |
| --- | --- | --- |
| OWN-06 | Allocate and link | A newly allocated reference-counted node starts with one caller handle. Linking adds one collection reference. A tree instead takes exclusive ownership of the allocated node. |
| OWN-07 | Detach a list or heap node | On unlink, remove membership and release the collection's reference. On pop or list cursor removal, remove membership and transfer that reference to the returned handle with no change in total count. |
| OWN-08 | Release or take | Free an owned handle through its issuing slab. On the last reference, destroy the node and return its slot. Tree deletion may take an entry out for the caller and return a node slot when that node becomes unnecessary. |
| OWN-09 | Bounded admission | If a required slot cannot be obtained, return the original input. A failed list or heap push leaves membership unchanged. Tree insertions follow the split and replacement rules in [COL-04](04-ordered-map-operations.md). |
| OWN-10 | Unbounded admission | If no free slot is available, add a block of slots without relocating live nodes. The API has no bounded-capacity error in this mode. |
| OWN-11 | Teardown | Empty each collection using its slab, release every remaining caller handle, end all borrows, then destroy the slab. |

| Step | Node membership | Caller references | Collection references | Slot |
| --- | --- | ---: | ---: | --- |
| Push A | Linked | 1 | 1 | Occupied |
| Pop A, keep both handles | Detached | 2 | 0 | Occupied |
| Free one handle | Detached | 1 | 0 | Occupied |
| Free the final handle | Detached | 0 | 0 | Reusable |

### 4. Acceptance criteria (Gherkin)

**Check admission and cleanup using deliberately small pools.**

```gherkin
Feature: Slab-backed collection ownership

  Scenario: Detached handle keeps the only slot occupied (OWN-02, OWN-07, OWN-09)
    Given a one-slot list slab and one linked node with a caller handle
    When the caller unlinks the node and attempts to insert value 43
    Then the list is empty and Full returns value 43
    When the caller frees the detached handle and retries with value 43
    Then insertion succeeds

  Scenario: Pops transfer the collection reference (OWN-07, OWN-08)
    Given a heap with one node and its insertion handle
    When the caller pops the heap
    Then both handles refer to the same detached node
    And the slot is reusable only after both handles have been freed

  Scenario: Grow while a retained node is live (OWN-10)
    Given a list using a growable slab with one slot per chunk
    When two values are appended and the first insertion handle is retained
    Then the first handle still addresses the original node
    And both values are linked in insertion order

  Scenario: Clear while a caller retains a handle (OWN-08, OWN-11)
    Given a list containing a node with one caller handle
    When the caller clears the list with its issuing slab
    Then the list is empty and the caller can still read the detached node
    When the caller frees that handle
    Then the slot can be reused
```

## Layer B: Rust target binding

**Select the slab family by node ownership and pass the same instance to allocation and cleanup.**

### 1. Public signatures & attributes

**Enable the default `slab` feature and import collection APIs from `nexus_collections::slab`.**

| API | Signature or binding |
| --- | --- |
| Reference-counted slabs | `nexus_slab::rc::{bounded, unbounded}::Slab<T>` for `ListNode<T>` and `HeapNode<T>` |
| Exclusive slabs | `nexus_slab::{bounded, unbounded}::Slab<T>` for `RbNode<K,V>` and `BTreeNode<K,V,B>` |
| Slab setup | `unsafe fn with_capacity(capacity: usize) -> Self` for bounded slabs. `unsafe fn with_chunk_capacity(chunk_capacity: usize) -> Self` for unbounded slabs. |
| `RcFree<T>` | Sealed trait with `fn free_rc(&self, handle: RcSlot<T>)` for both reference-counted slab classes |
| `SlabOps<T>` | Sealed trait with `fn free_slot(&self, slot: Slot<T>)`, `fn take_slot(&self, slot: Slot<T>) -> T`, and `fn contains_ptr(&self, ptr: *const ()) -> bool` for both exclusive slab classes |
| `Full<T>` | Public tuple struct `Full(pub T)`. `fn into_inner(self) -> T` recovers the rejected input. |
| `RcSlot<T>` | `Clone` adds a reference. `fn refcount(&self) -> usize`, `fn borrow(&self) -> Ref<'_, T>` and `fn borrow_mut(&self) -> RefMut<'_, T>` inspect the count or acquire a guard. `Slab::free(handle)` consumes one ownership obligation. |

The collection borrows the slab during mutating operations that need storage. The collection type carries no borrow of the issuing slab. Tree read operations need only a tree borrow. Follow the [slab handle contract](../../storage-and-allocation/nexus-slab/03-handle-lifecycle-and-pinning.md) and the [reference-counted slot contract](../../storage-and-allocation/nexus-slab/05-reference-counted-ownership.md) for guard and origin rules. In particular, keep an active guard separate from any access that conflicts with it.

### 2. Memory & performance guarantees

**Bounded storage reserves space once and reuses slots, while unbounded storage can allocate at chunk boundaries.**

- **Fixed pool.** Use positive capacity. Bounded slot acquisition and return use constant allocator bookkeeping. The collection's own work and any value destructor are additional costs.
- **Growth.** A growable slab retains its chunks and does not relocate existing nodes when it adds storage. Return through an unbounded slab can search the chunk list. Include up to O(number of chunks) per slot return in worst-case allocator work.
- **Reference count.** An Rc slot stores a native state word for its count and borrow flag. Adding a reference uses O(1) non-atomic bookkeeping and allocates no new slot.
- **Teardown.** A successful clear visits the linked nodes. Budget allocator return costs and user destructors separately. A destructor that panics is outside the normal completion guarantee.
- **Representation.** Node stride depends on the instantiated node type, slab wrapper, alignment, and target. Use the corresponding node and allocator layout for budgeting rather than payload size alone.

### 3. Compile-time vs. runtime boundary

**The type system selects the correct slab family, while the caller preserves the specific slab's identity and lifetime.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| OWN-01, OWN-03 | Wrong node or slab family | Compile time | Generic types and sealed traits bind operation to node type and slab family. |
| OWN-01 | Wrong issuing slab, early slab drop, or conflicting access | Unsafe caller contract | Constructor obligations span all subsequent uses. An address membership query does not prove a live handle is valid. |
| OWN-04 | Sharing live collection state across threads | Compile time and caller lifecycle | Collection links contain raw pointers. Rc slabs and handles are thread-local. Keep all live nodes with their owner thread. |
| OWN-09 | Required slot unavailable | Runtime | Bounded `try_*` operations return `Full` with input. |
| OWN-11 | Drop without cleanup | Debug runtime diagnostic | A populated collection or unreleased Rc handle can panic on ordinary debug drop. Drop does not release its obligations. |
