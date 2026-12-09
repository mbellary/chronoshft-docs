# nexus-collections overview

**`nexus-collections` provides a linked list, a priority queue, and two sorted maps that store their nodes in caller-managed memory pools.**

## 1. What the crate does

**A slab supplies reusable storage slots, and each collection decides how to connect the values stored in those slots.**

Suppose orders 41, 42, and 43 enter a pending queue in that order. A *slab* is a pool of equally sized storage slots. Each slot used by the queue holds a *node*, which contains an order and links to its neighbors. A *handle* is a token the caller can keep to access a specific node later. The list is *intrusive* because the links live inside the nodes.

The queue reaches the orders in order even though the slots have different numbers. This table shows logical links. Slot numbers are illustrative.

| Queue position | Slab slot | Order ID | Previous slot | Next slot |
|---|---:|---:|---:|---:|
| Front | 5 | 41 | — | 2 |
| Middle | 2 | 42 | 5 | 7 |
| Back | 7 | 43 | 2 | — |

When order 42 is canceled, pass its handle to `unlink`. The list changes slot 5's next link to slot 7 and slot 7's previous link to slot 5. Order 42 leaves the queue immediately. Slot 2 becomes available for reuse once the caller frees the last handle to it.

`List` and `Heap` track how many handles and collection references keep each node alive. Their handles are called `RcSlot`, short for reference-counted slot. `BTree` and `RbTree` manage their nodes internally and expose entries by key or through borrows tied to the tree.

## 2. When to use the crate

**Choose the collection by the operation you need to repeat on the event-processing path.**

| Need | Type | Operating boundary |
|---|---|---|
| Take the oldest pending item or cancel an item using its handle | `List<T>` | Keep the handle if you need direct cancellation. Looking up an order ID by walking the list takes up to a full scan. |
| Read the next item by priority | `Heap<T>` | The smallest value under Rust's ordering comes first. Include a tie-breaker in the value if the application requires a specific order among equal deadlines. |
| Look up keys and scan sorted ranges across nodes that hold multiple entries | `BTree<K, V, B>` | Size the slab in nodes and leave room for splits. |
| Look up keys and scan sorted ranges with one key-value pair per node | `RbTree<K, V>` | Size the slab for one node per distinct key in each tree that uses it. |

- **Capacity policy.** Use a bounded slab when you can budget peak live nodes and decide how to handle `Full`.
- **Growth policy.** Use an unbounded slab when the workload can accept allocation during growth.
- **Thread boundary.** Keep collections and their live nodes on the owner thread. Pass IDs or owned event values through a queue when another thread needs to request a change.
- **Cleanup policy.** Use a standard collection when its ownership and automatic cleanup fit the workload and explicit slab management brings no measured benefit.

## 3. Where to use the crate

**Place the collection in the in-memory state owned by a single event-processing thread.**

| Stage | Data crossing the boundary | Work on the owner thread |
|---|---|---|
| Startup | Capacity settings | Create the slabs and empty collections. |
| Dispatch | Decoded event, such as `Cancel(42)` | Resolve the ID in the application's index and unlink the pending node. |
| Processing | Current time or a price update | Pop a due deadline or update the ordered price map. |
| Shutdown | Stop signal | Clear each collection with its corresponding slab, return remaining handles, then drop the slabs. |

Keep the application ID index, the collections, and slab handles together. If a cancellation arrives from another thread, send the order ID and resolve its handle where the queue is owned.

## 4. Why to use the crate

**A bounded slab fixes the node-storage budget at initialization, while collection operations still have their own costs.**

A bounded slab reserves a fixed number of slots and reuses freed ones. Its node storage does not grow. An unbounded slab can allocate another block of slots when it runs out. Include the cost of key comparisons, payload construction and cleanup, and any application indexes when budgeting the complete operation.

In the table, `n` is the number of live items. `O(1)` means the collection does a bounded amount of structural work independent of `n`. `O(log n)` describes work that grows with the height of the structure. *Amortized* means the bound applies across a sequence of operations, and an individual operation can cost more.

| Collection | Structural work | Node layout |
|---|---|---|
| `List` | `O(1)` end insertion, end removal, and unlink by handle | One value plus previous and next links per node |
| `Heap` | `O(1)` push and peek. `O(log n)` amortized pop and unlink | One value plus links used to group nodes by priority |
| `BTree` | `O(log n)` lookup, insert, and removal for fixed `B` and constant-cost comparisons | Up to `B - 1` key-value pairs and `B` child pointers per node |
| `RbTree` | `O(log n)` worst-case lookup, insert, and removal with constant-cost comparisons | One key-value pair per node plus tree links and balance information |

`BTree` checks that `B` is even and at least 4, and that the Rust node type occupies at most 1,024 bytes. With the default `B = 8`, a node holds up to seven entries. Grouping entries can reduce the number of node addresses the CPU must follow. A node can span multiple cache lines. A cache line is the block of neighboring bytes the CPU loads together.

- **Budget live storage.** A list or heap slot stays occupied while any reference survives, including one held by the collection. Count detached handles when sizing the pool.
- **Budget splits.** A B-tree can need two additional node slots to split a full root. A failed insert can retain splits already completed along the search path. Successful replacement returns the old value, and the bounded insertion path can need split space even when the key already exists.
- **Measure tail latency.** Check the slowest operations in representative bursts, including heap pops and tree splits. Structural bounds do not specify a microsecond latency.

## 5. How to use the crate

**Create the matching slab before inserting values and release all collection entries and handles before dropping it.**

Create a Cargo binary named `collections-demo` beside a local checkout named `nexus`. Use this `Cargo.toml`, then replace `src/main.rs` with one example at a time and run `cargo run`. The examples use the checked-out interface for `nexus-collections` 1.1.5 and `nexus-slab` 2.4.0.

```toml
[package]
name = "collections-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
nexus-collections = { path = "../nexus/nexus-collections", features = ["slab"] }
nexus-slab = { path = "../nexus/nexus-slab", features = ["rc"] }
```

### Cancel a pending order and reuse its slot

**Unlinking removes the order from the queue, and releasing the final handle makes space for another order.**

```rust
use nexus_collections::slab::{Full, List, ListNode};
use nexus_slab::rc::bounded::Slab;

fn main() {
    // SAFETY: The list and handles stay on this thread and use this slab.
    // Every handle is freed and the list is cleared before the slab drops.
    let slab = unsafe { Slab::<ListNode<u64>>::with_capacity(1) };
    let mut pending = List::new();

    let order_42 = pending.try_push_back(&slab, 42).unwrap();
    pending.unlink(&order_42, &slab);
    assert!(pending.is_empty());
    assert_eq!(order_42.borrow().value, 42);

    let retry = match pending.try_push_back(&slab, 43) {
        Err(Full(order_id)) => order_id,
        Ok(unexpected) => {
            pending.clear(&slab);
            slab.free(unexpected);
            slab.free(order_42);
            panic!("the outstanding handle should still occupy the slot");
        }
    };

    slab.free(order_42);
    let order_43 = pending.try_push_back(&slab, retry).unwrap();
    assert_eq!(pending.front().unwrap().value, 43);

    pending.clear(&slab);
    slab.free(order_43);
}
```

### Take the earliest deadline

**Peek at the earliest deadline and pop it once the current time reaches it.**

```rust
use nexus_collections::slab::{Heap, HeapNode};
use nexus_slab::rc::bounded::Slab;

fn main() {
    // SAFETY: All heap nodes and handles stay on this thread and use
    // this slab. The heap is cleared and every handle is freed.
    let slab = unsafe { Slab::<HeapNode<u64>>::with_capacity(2) };
    let mut timers = Heap::new();

    let later = timers.try_push(&slab, 30).unwrap();
    let earlier = timers.try_push(&slab, 10).unwrap();
    // Release the insertion handles. The heap still owns both nodes.
    slab.free(later);
    slab.free(earlier);

    let now = 15;
    if timers.peek().is_some_and(|node| *node.value() <= now) {
        let due = timers.pop().unwrap();
        assert_eq!(*due.borrow().value(), 10);
        slab.free(due);
    }

    assert_eq!(*timers.peek().unwrap().value(), 30);
    timers.clear(&slab);
}
```

The heap's `pop` hands its reference to the caller. Return that handle to the slab just as you would an insertion handle.

### Look up and scan price levels

**Store a quantity under each price tick and ask the map for a sorted price range.**

```rust
use nexus_collections::slab::{BTree, BTreeNode};
use nexus_slab::bounded::Slab;

fn main() {
    // SAFETY: The map uses this slab for all nodes, stays on this thread,
    // and releases all remaining nodes before the slab drops.
    let slab = unsafe { Slab::<BTreeNode<u64, u64, 8>>::with_capacity(4) };
    let mut levels = BTree::<u64, u64, 8>::new();

    assert_eq!(levels.try_insert(&slab, 103, 50).unwrap(), None);
    assert_eq!(levels.try_insert(&slab, 101, 25).unwrap(), None);
    assert_eq!(levels.try_insert(&slab, 102, 40).unwrap(), None);
    assert_eq!(levels.get(&102), Some(&40));

    let mut band = levels.range(101..=102);
    assert_eq!(band.next(), Some((&101, &25)));
    assert_eq!(band.next(), Some((&102, &40)));
    assert_eq!(band.next(), None);

    assert_eq!(levels.remove(&slab, &101), Some(25));
    levels.clear(&slab);
}
```

### API and feature quick reference

**Match the collection's node type and allocator family before selecting an insertion or cleanup method.**

| Task | Type or API | Result or rule |
|---|---|---|
| Enable public types | `nexus_collections::slab` | The `slab` feature is enabled by default. The implementation uses `std`. |
| Queue an item | `List::try_push_back`, `try_push_front` | Use a reference-counted bounded slab. Success returns an `RcSlot`. `Full<T>` returns the rejected item. |
| Schedule an item | `Heap::try_push`, `peek`, `pop` | Use a reference-counted bounded slab. Inspect through `peek`, then free the handle returned by `pop`. |
| Update a sorted map | `BTree::try_insert`, `RbTree::try_insert` | Use a plain bounded slab. `Ok(None)` is a new key, `Ok(Some(old))` is a replacement, and `Err(Full((key, value)))` returns the input. |
| Allow growth | `List::push_back`, `Heap::push`, tree `insert` | Supply the corresponding unbounded slab. |
| Order keys | `Natural`, `Reverse`, `Compare<K>` | Tree comparators define both traversal order and which keys compare equal. |
| Release memory | `clear(&slab)` and, for each caller-owned `RcSlot`, `slab.free(handle)` | Use the issuing slab. Dropping a populated collection leaves its slots unreleased and is diagnosed in debug builds. |

Use the same slab instance for every node in a collection so `clear(&slab)` returns the nodes to their issuing slab. Keep that slab alive for all collection operations and all borrows from its nodes. With a list or heap, a node can belong to only one collection at a time. Unlink it before linking it elsewhere. An `RcSlot` must be returned explicitly to its issuing slab. See [nexus-slab overview](../../storage-and-allocation/nexus-slab/README.md) for the allocator contract.

## 6. Capabilities and contracts

**Five specifications define the behavior callers rely on, from slot ownership to key ordering.**

| ID | Capability | Contract boundary |
|---|---|---|
| COL-01 | [Slab-backed ownership and capacity](01-slab-ownership-and-capacity.md) | Matching slab and node types, bounded insertion failure, unbounded growth, live-handle accounting, and teardown |
| COL-02 | [List membership and traversal](02-list-membership-and-traversal.md) | Front and back operations, direct unlink, relinking, and cursor traversal and removal |
| COL-03 | [Heap priority and handle removal](03-heap-priority-and-removal.md) | Minimum-first access, pop and unlink, stable priority while linked, and draining |
| COL-04 | [Ordered map operations](04-ordered-map-operations.md) | Key lookup and replacement, entries, range scans, cursors and drains, and the two tree layouts' capacity and rebalancing behavior |
| COL-05 | [Comparator ordering](05-comparator-ordering.md) | Natural and reverse ordering, custom key comparison, and the comparator's effect on key equality and range bounds |

## 7. Use cases

**Each case ties a concrete event to the collection operation and the storage that must remain live.**

| ID | Case | Event and action | Capacity and ownership |
|---|---|---|---|
| UC-01 | Pending order cancellation | Look up the order ID in an application-owned index, unlink its `List` node, then free the application's handle. | Count pending orders and any detached nodes with live handles. Direct unlink starts after the application resolves the ID to a handle. |
| UC-02 | Deadline scheduling | Insert an absolute deadline, peek on each clock tick, and pop and free every due node. Keep a handle only when keyed cancellation is needed. | Size for peak outstanding timers. A single pop can merge many child nodes, so measure bursts of simultaneous deadlines. |
| UC-03 | Ordered price-level lookup | Update quantity by integer price tick and scan a price band. Use `Natural` order for ascending prices and `Reverse` order when highest-first traversal is required. | Budget one node per price in `RbTree` or multiple price levels per B-tree node with room to split. Keep the map and slab with the owner of this order-book state. |

## 8. Source-to-capability traceability matrix

**The local Nexus source at revision `5135dde0` defines the API and identifies where to verify each capability.**

Paths are relative to the `nexus-collections` crate. Miri is a Rust interpreter that checks for certain forms of invalid memory access. The table names verification targets in the repository.

| Source | Capability IDs | Verification targets |
|---|---|---|
| `Cargo.toml`, `src/lib.rs` | COL-01 through COL-05 | Feature-gated integrations and public imports |
| `src/list.rs` | COL-01, COL-02 | `tests/list_test.rs`, `tests/cursor_test.rs`, list cases in `tests/miri_tests.rs`, `benches/perf_list_cycles.rs` |
| `src/heap.rs` | COL-01, COL-03 | `tests/heap_test.rs`, heap cases in `tests/miri_tests.rs`, `benches/perf_heap_cycles.rs` |
| `src/btree.rs` | COL-01, COL-04, COL-05 | `tests/btree_test.rs`, `tests/compare_test.rs`, B-tree cases in `tests/miri_tests.rs`, `benches/perf_btree.rs` |
| `src/rbtree.rs` | COL-01, COL-04, COL-05 | `tests/rbtree_test.rs`, `tests/compare_test.rs`, red-black tree cases in `tests/miri_tests.rs`, `benches/perf_rbtree.rs` |
| `src/compare.rs` | COL-05 | `tests/compare_test.rs` covers reverse ordering, traversal, and key access. |

[Nexus source at revision 5135dde0](https://github.com/mbellary/nexus/tree/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-collections)

## 9. Use case-to-capability matrix

**Use these mappings to identify the contracts a workload depends on.**

| Use case | Capability IDs | Behavior the workload relies on |
|---|---|---|
| UC-01 Pending order cancellation | COL-01, COL-02 | Unlink a known node and reclaim the slot after the final release. |
| UC-02 Deadline scheduling | COL-01, COL-03 | Read and remove the minimum deadline, then return its storage. |
| UC-03 Ordered price-level lookup | COL-01, COL-04, COL-05 | Update by key and traverse a bounded price range in comparator order. |
