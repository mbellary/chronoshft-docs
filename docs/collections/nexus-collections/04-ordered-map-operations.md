---
spec_id: COL-04
title: Ordered map operations
crate: nexus-collections
status: Draft
version: 0.1.0
satisfies:
  - src/btree.rs
  - src/rbtree.rs
  - src/lib.rs
verified_by:
  - tests/btree_test.rs
  - tests/rbtree_test.rs
  - tests/compare_test.rs
  - tests/miri_tests.rs
  - benches/perf_btree.rs
  - benches/perf_rbtree.rs
---

# COL-04 — Ordered map operations

**Both trees store one value per comparator-equivalent key and support ordered traversal, with different node layouts and capacity behavior.**

## Layer A: Language-agnostic contract

**Use the comparator for all key decisions and preserve sorted order after every mutation.**

### 1. Purpose & scope

**Use an ordered map to look up entries by key and visit a band of keys in order.**

A price-level map can store a quantity for each integer price tick. A *key* identifies an entry and a *comparator* decides its position relative to other keys. A *balanced tree* maintains a height that grows logarithmically with the number of entries. For the order itself, see [COL-05](05-comparator-ordering.md). For node allocation and lifetime, see [COL-01](01-slab-ownership-and-capacity.md).

### 2. Domain model & invariants

**Choose a B-tree for multiple pairs per node or a red-black tree for one pair per node.**

#### 2.1 Definitions

**A node holds entries and links to child nodes, while a leaf has no children.**

The *root* is the top node. A *separator* is a key in a B-tree internal node that divides the key intervals of adjacent children. A *rotation* is a local change of parent and child links that preserves sorted traversal. A red-black node carries a color used for balancing.

#### 2.2 Invariants

**Every stored pair has one key position, and each tree maintains the balancing rules of its layout.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| MAP-01 | Uniqueness | Store one pair per comparator equality class. Length counts pairs. The empty map has no root and length zero. |
| MAP-02 | B-tree bounds | For even fanout parameter B ≥ 4, each live nonroot node holds B/2 − 1 through B − 1 keys. A live root holds 1 through B − 1 keys. Keys in each node are strictly ordered. An internal node with m keys has m + 1 children partitioned by those keys. All leaves have equal depth. |
| MAP-03 | Red-black bounds | Each node has one pair. Left keys precede its key and right keys follow it. The root and absent children count as black. Red nodes have black children. All paths from a node to absent children have equal black count. Cached first and last nodes match traversal endpoints. |
| MAP-04 | Node ownership | Each tree exclusively owns its node slots. Keys and values in live entries are initialized exactly once per entry. Operations can move B-tree entries between array positions or nodes. References to entries end before such mutations. |

### 3. Operations & state transitions

**Treat lookup, replacement, traversal, and deletion as map operations independent of the balancing layout.**

| Req ID | Operation | Inputs and post-condition |
| --- | --- | --- |
| MAP-05 | Lookup and endpoints | Compare the input key to stored keys during descent. Return absence when no equivalent key exists. On a hit, return the requested value or stored key and value. First and last return extrema in comparator order. |
| MAP-06 | Insert and replace | A successful new key adds one pair and returns absence of an old value. A replacement retains the original stored key, returns the previous value, and preserves pair count. Bounded failure returns the supplied key and value. |
| MAP-07 | Entry | Search once to select occupied or vacant. The occupied entry exposes its stored key and value and can replace or remove the pair. The vacant entry retains the supplied key. Inserting into it applies the allocator policy and returns mutable access to the inserted value. |
| MAP-08 | Remove | Return the matching value or full pair and decrement length on success. Missing keys return absence and preserve content. Endpoint removal applies the same deletion semantics to first or last. |
| MAP-09 | Iterate or range | Yield pairs in comparator order. A mutable traversal yields mutable values with immutable keys. Apply the inclusive, exclusive, and open bounds in [COL-05](05-comparator-ordering.md). |
| MAP-10 | Cursor | A front cursor starts before the first item. A keyed cursor starts at the first key at or after the given key in comparator order. Accessors report absence off an entry. Removing a current entry returns the pair and positions the cursor at its successor, if any. Advance uses the layout-specific rules below. |
| MAP-11 | Drain and clear | Each drain step removes and returns the first pair in comparator order. Dropping a partially consumed drain destroys the remaining entries and returns their nodes. Direct clear does the same cleanup without yielding pairs. |

#### 3.1 B-tree transitions

**Split full nodes on the way down and repair underfilled nodes on the way back up after removal.**

- **Lookup.** Scan the initialized keys in an encountered node from first to last. Stop on equality. For a miss, descend into the child interval at the first key after the query, or into the rightmost child if no key follows it.
- **Insertion.** Create a leaf for an empty map. Before descending into a full child, reserve a sibling slot, move the middle key and value into the parent, and partition the remaining entries and child links into two nodes. A full root needs a new parent and a sibling. Recompare with the promoted key to pick a child or replace that key's value. In a leaf with room, shift entries to open the insertion position.
- **Capacity failure.** If a full root needs two slots and the second allocation fails, restore the original root and release the first allocation. If a later split cannot get a sibling slot, preserve any splits that already completed. The input pair is returned and the logical map content and length are preserved. The shape and free-slot count can have changed. A full root or child can trigger a split before an equal key is reached. An occupied entry or `get_mut` can update a found value in place without splitting.
- **Deletion.** If the matched key is internal, move its predecessor from the rightmost leaf of the left subtree into its position. Otherwise remove directly from the leaf. Close the gap. When a nonroot underflows, borrow from the left sibling if it has more than the minimum, otherwise try the right. Borrow by moving the parent separator down and a sibling key up. If neither can spare a key, merge with a sibling using the separator and return the redundant node slot. Continue at the parent after a merge. Release an empty leaf root or promote the only child of an empty internal root.

For B = 4, inserting 40 after 10, 20, and 30 takes a full one-node root to a three-node tree. The new root holds 20. The left leaf holds 10, and the right leaf holds 30 and 40. Size a bounded slab for the required node slots, including root-split headroom.

- **Cursor boundary.** The current B-tree cursor exposes the top position of its traversal stack. `advance` consumes one position and reports whether the new top points to a live key. A leaf can be exhausted at the top while a separator remains below it, so `advance() == false` can occur before traversal is complete. For the four-key example, a front cursor first reports 10, then reports no current key on the next advance, then reports 30 on a further advance. Use `iter` for a complete ordered scan across nodes or `cursor_at` to seek a key for mutation.

#### 3.2 Red-black tree transitions

**Recolor and rotate after insertion or deletion to restore equal black counts along paths.**

- **Insertion.** Search for the key first. Replace on equality without a new slot. Otherwise allocate one red node at the missing child position. If its parent is red, examine the parent's sibling. A red sibling allows recoloring the parent and sibling black and the grandparent red, then continuing at the grandparent. With a black sibling, rotate first at the parent for an inside bend, then at the grandparent after recoloring the parent and grandparent. Mirror left and right as needed. Finish with a black root.
- **Deletion.** Splice a node with zero or one child out by replacing it with that child. For two children, transplant the leftmost node of the right subtree, preserving the removed position's color and splicing the successor out of its former position. If the splice removed a black contribution, repair using the replacement node and its sibling. For a red sibling, rotate at the parent and recolor to expose a black sibling. With a black sibling and two black children, color the sibling red and propagate the missing black contribution to the parent. Otherwise rotate the sibling to turn a near red child into a far red child if needed. Rotate at the parent, transfer its old color to the sibling, and color the parent and far child black. Mirror left and right as needed. Blacken the final replacement when present.
- **Endpoints.** Update cached first and last pointers after affected insertions or removals. A deletion returns the removed pair to the caller and releases one node slot.
- **Cursor advance.** Enter the first node on the first advance from a front cursor. For a current entry, follow its successor. Return false when there is no current entry after the advance.

### 4. Acceptance criteria (Gherkin)

**Verify equivalent map results and the distinct capacity behavior of each tree.**

```gherkin
Feature: Slab-backed ordered maps

  Scenario: A full red-black slab can replace a known key (MAP-01, MAP-06)
    Given a red-black map with key 100 and value 5 in a one-slot slab
    When the caller inserts key 100 and value 7
    Then insertion returns the previous value 5
    And length is one and lookup of 100 returns 7

  Scenario: A full B-tree root needs two additional slots (MAP-02, MAP-06)
    Given a B-tree with B equal to 4 and keys 10, 20, and 30 in a two-slot slab
    When the caller tries to insert key 40 and value 4
    Then Full returns the pair 40 and 4
    And traversal still yields 10, 20, and 30
    And the temporary parent slot is available again

  Scenario: Cursor seeks the first key at or after the query (MAP-09, MAP-10)
    Given an ascending map holding keys 100, 102, and 105
    When a cursor is opened at key 101
    Then its current key is 102
    When the caller removes the current entry
    Then the returned pair contains key 102
    And the cursor is positioned at key 105

  Scenario: Dropping a tree drain clears the remainder (MAP-08, MAP-11)
    Given a map with three entries
    When the caller consumes one pair and drops its drain
    Then the yielded pair remains owned by the caller
    And the map is empty and every node slot has been returned

  Scenario: B-tree iterator crosses a split root (MAP-02, MAP-09, MAP-10)
    Given a B-tree with B equal to 4 and keys 10, 20, 30, and 40
    When the caller runs the ordered iterator to completion
    Then it yields all four keys in order
    And the B-tree cursor reports no current key after advancing from 10 at the leaf boundary
```

## Layer B: Rust target binding

**Use a plain slab of matching node type and an explicit comparator type where needed.**

### 1. Public signatures & attributes

**The two modules expose parallel map APIs, with the B-tree carrying an additional const fanout parameter.**

Types and auxiliary objects are under `nexus_collections::slab::{btree, rbtree}`. `BTree<K,V,const B: usize = 8,C = Natural>`, `BTreeNode<K,V,B>`, `RbTree<K,V,C = Natural>`, and `RbNode<K,V>` are also re-exported directly under `slab`. Below, `N` is the matching node type and `S: SlabOps<N>`. `Entry`, `Cursor`, and drain result types include the tree's type parameters, including `B` for B-tree, and `S`.

| Receiver | Public methods |
| --- | --- |
| Map | `new() -> Self` and `Default` select the natural comparator. `with_comparator(comparator: C) -> Self` selects the comparator type. Ordered operations require `C: Compare<K>`. |
| Map | `len(&self) -> usize`, `is_empty(&self) -> bool`, `contains_key(&self, key: &K) -> bool`, `get(&self, key: &K) -> Option<&V>`, `get_mut(&mut self, key: &K) -> Option<&mut V>`, `get_key_value(&self, key: &K) -> Option<(&K,&V)>` |
| Map | `first_key_value(&self) -> Option<(&K,&V)>`, `last_key_value(&self) -> Option<(&K,&V)>`, `pop_first(&mut self, slab: &impl SlabOps<N>) -> Option<(K,V)>`, `pop_last(&mut self, slab: &impl SlabOps<N>) -> Option<(K,V)>` |
| Map | `try_insert(&mut self, slab: &nexus_slab::bounded::Slab<N>, key: K, value: V) -> Result<Option<V>, Full<(K,V)>>`, `insert(&mut self, slab: &nexus_slab::unbounded::Slab<N>, key: K, value: V) -> Option<V>` |
| Map | `remove(&mut self, slab: &impl SlabOps<N>, key: &K) -> Option<V>`, `remove_entry(&mut self, slab: &impl SlabOps<N>, key: &K) -> Option<(K,V)>`, `clear(&mut self, slab: &impl SlabOps<N>)` |
| Map | `iter(&self) -> Iter<'_, …>`, `keys(&self) -> Keys<'_, …>`, `values(&self) -> Values<'_, …>`, `iter_mut(&mut self) -> IterMut<'_, …>`, `values_mut(&mut self) -> ValuesMut<'_, …>` |
| Map | `range<R: RangeBounds<K>>(&self, range: R) -> Range<'_, …>`, `range_mut<R: RangeBounds<K>>(&mut self, range: R) -> RangeMut<'_, …>` |
| Map | `entry<'a, S>(&'a mut self, slab: &'a S, key: K) -> Entry<'a, …, S>`, `cursor_front<'a, S>(&'a mut self, slab: &'a S) -> Cursor<'a, …, S>`, `cursor_at<'a, S>(&'a mut self, slab: &'a S, key: &K) -> Cursor<'a, …, S>`, `drain<'a, S>(&'a mut self, slab: &'a S) -> Drain<'a, …, S>` for red-black or `DrainBTree<'a, …, S>` for B-tree |
| Map | `#[doc(hidden)] verify_invariants(&self)` checks structural invariants. |
| `Entry<'a, …, S>` | Variants `Occupied(OccupiedEntry<'a, …, S>)` and `Vacant(VacantEntry<'a, …, S>)`. Methods `key(&self) -> &K` and `and_modify<F: FnOnce(&mut V)>(self, f: F) -> Self`. |
| `OccupiedEntry<'a, …, S>` | `key(&self) -> &K`, `get(&self) -> &V`, `get_mut(&mut self) -> &mut V`, `into_mut(self) -> &'a mut V`, `insert(&mut self, value: V) -> V`, `remove(self) -> (K,V)` |
| `VacantEntry<'a, …, S>` | `key(&self) -> &K`. Bounded: `try_insert(self, value: V) -> Result<&'a mut V, Full<(K,V)>>`, `insert(self, value: V) -> &'a mut V` which panics on full. Unbounded: `insert(self, value: V) -> &'a mut V`. |
| `Cursor<'a, …, S>` | `key(&self) -> Option<&K>`, `value(&self) -> Option<&V>`, `value_mut(&mut self) -> Option<&mut V>`, `advance(&mut self) -> bool`, `remove(&mut self) -> Option<(K,V)>` |
| `RbNode<K,V>` | `new(key: K, value: V) -> Self`, `key(&self) -> &K`, `value(&self) -> &V`, `value_mut(&mut self) -> &mut V`, `#[doc(hidden)] into_value(self) -> (K,V)`. B-tree nodes are created by the tree. |

Read iterators yield keys, values, or pairs of shared references. Mutable iterators yield mutable values, alone or paired with shared key references. Tree drains yield owned `(K,V)` pairs and implement `ExactSizeIterator`.

### 2. Memory & performance guarantees

**Red-black nodes trade one slab slot per key for small individual nodes, while B-tree nodes group keys at the cost of per-node scans and shifts.**

| Property | `RbTree` | `BTree` |
| --- | --- | --- |
| Layout | A `#[repr(C)]` node holds one pair, two child pointers, and a native parent word whose low bit stores color. | A `#[repr(C)]` node holds a `u16` count, a leaf flag, B key cells, B value cells, and B child pointers. At most B − 1 key-value cells are live in normal state. |
| Search and update | O(log n) comparisons and structural work. Insert uses at most two rotations, and deletion at most three. | With height h, point operations use O(B × (h + 1)) work for scans, shifts, and rebalancing. For fixed B this is O(log n) in a nonempty tree. |
| First or last | O(1) from cached endpoints. | O(h + 1) by descending to the extreme leaf. |
| Ordered reads | Follow successor links with constant iterator state. | Use a fixed 32-entry traversal stack for iterators and cursors. |
| Range walk | Bound lookup is O(log n). Stepping over k selected entries uses O(log n + k) total structural work including setup. | Bound lookup uses per-node comparisons. Walking k selected entries uses O(B × (h + 1) + k) structural work including setup. |

Bounds assume constant-cost comparison and exclude allocator and payload costs. Read and traversal operations allocate no node slots. B-tree deletion paths also use fixed 32-entry path storage. Tree drains repeatedly remove an endpoint. Dropping a drain or calling clear visits the remaining nodes and runs their destruction. Red-black clear uses constant traversal state. B-tree clear recurses with O(h + 1) call frames. C layout controls field ordering and alignment for the Rust node representation on a target. Use a separate encoding for persisted or transmitted entries.

### 3. Compile-time vs. runtime boundary

**Rust binds key and node types at compile time, while constructors and bounded insertion check runtime limits.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| MAP-02 | Odd B, B below 4, or instantiated node larger than 1,024 bytes | Runtime at construction | `BTree::new` and `with_comparator` assert these limits. |
| MAP-04, MAP-07, MAP-09, MAP-10 | Mutation during an incompatible borrow | Compile time | Lifetimes tie iterators, entries, cursors, and references to the tree. |
| MAP-06, MAP-07 | Required bounded insertion slot unavailable | Runtime | Return `Err(Full((key, value)))` on checked insertion. Bounded vacant `insert` panics on full. |
| MAP-08, MAP-10 | No matching key or no current entry | Runtime | Removal returns `None`. |
| MAP-11 | Caller drops a drain early | Runtime | Drain owns the cleanup obligation and clears the remaining entries in `Drop`. |
