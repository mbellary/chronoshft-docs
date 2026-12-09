---
spec_id: COL-05
title: Comparator ordering
crate: nexus-collections
status: Draft
version: 0.1.0
satisfies:
  - src/compare.rs
  - src/btree.rs
  - src/rbtree.rs
  - src/lib.rs
verified_by:
  - tests/compare_test.rs
  - tests/btree_test.rs
  - tests/rbtree_test.rs
---

# COL-05 — Comparator ordering

**A tree's comparator decides which key comes first and which inputs refer to the same stored entry.**

## Layer A: Language-agnostic contract

**Apply one stable comparison rule to lookup, insertion, range boundaries, and ordered traversal.**

### 1. Purpose & scope

**Use the comparator to express which entries should appear first without changing the stored key type.**

A price map can visit low-to-high prices on one side and high-to-low prices on the other. A *comparator* examines two keys and returns less, equal, or greater. The same comparison also decides whether an insertion updates an existing value. This contract applies to [both ordered maps](04-ordered-map-operations.md). The heap uses the stored value's ordinary order.

### 2. Domain model & invariants

**A comparator must give consistent answers for each pair and across chains of keys.**

#### 2.1 Definitions

**Read less as “comes before,” equal as “same map entry,” and greater as “comes after.”**

Write `cmp(a,b)` for the decision about whether `a` comes before `b`. Distinct representations can be equivalent. For example, a comparator may use just the numeric tick in a structured key with an additional display label.

#### 2.2 Invariants

**Keys that compare equal must have identical order relative to every other key.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| CMP-01 | Reflexivity and reversal | `cmp(a,a)` is equal. Reversing the operands reverses less and greater, and preserves equal. |
| CMP-02 | Transitivity | If `a` precedes `b` and `b` precedes `c`, then `a` precedes `c`. If `a` and `b` compare equal, they compare identically with any `c`. |
| CMP-03 | Stability | Keep decisions stable for as long as keys are stored and during operations using them. Compare without changing the ordering state or unwinding. |
| CMP-04 | Entry identity | Compare to find matches and order. Keep the original stored key when inserting an equivalent key with a new value. |

### 3. Operations & state transitions

**Resolve inclusive and exclusive bounds in comparator order, which may differ from the key's natural order.**

| Req ID | Operation | Input and result |
| --- | --- | --- |
| CMP-05 | Natural order | Compare the left operand to the right under the key's ordinary total order. |
| CMP-06 | Reverse order | Compare the right operand to the left under the key's ordinary total order. Equivalence is unchanged. |
| CMP-07 | Seek a bound | Lower bound is the first stored key that compares equal to or after the query. Upper bound is the first key strictly after it. Return absence if no candidate exists. |
| CMP-08 | Form a valid range | An included start uses lower bound. An excluded start uses upper bound. An included end stops before upper bound. An excluded end stops before lower bound. An open start begins at the first key, and an open end continues to exhaustion. |
| CMP-09 | Traverse and remove extrema | First, last, cursor order, and endpoint pops all use comparator order. |

Place the start at or before the end in comparator order. Handle reversed bounds or an equal-endpoint interval with both ends excluded as an empty selection before calling the B-tree range APIs. Their traversal uses a resolved stop position and does not uniformly detect an inverted interval. The red-black implementation also checks whether the resolved start is at or beyond its stop.

| Stored keys | Comparator | Included start | Included end | Traversal |
| --- | --- | ---: | ---: | --- |
| 100, 101, 102, 103 | Natural | 101 | 103 | 101, 102, 103 |
| 100, 101, 102, 103 | Reverse | 103 | 101 | 103, 102, 101 |

### 4. Acceptance criteria (Gherkin)

**Verify that order, key identity, and range boundaries use the same comparison.**

```gherkin
Feature: Tree comparator order

  Scenario: Natural and reverse change traversal endpoints (CMP-05, CMP-06, CMP-09)
    Given both maps hold keys 100, 101, and 102
    When one map uses natural order and the other reverse order
    Then the natural map visits 100, 101, 102
    And the reverse map visits 102, 101, 100
    And first returns 100 and 102 respectively

  Scenario: Lookup and replacement use comparator equality (CMP-02, CMP-04)
    Given stored key tick 100 with label A and value 5
    And a comparator that compares only tick
    When key tick 100 with label B and value 7 is inserted
    Then the old value is 5 and the length is one
    And lookup with tick 100 and any label returns value 7 and stored label A

  Scenario: Reverse range applies comparator bounds (CMP-06, CMP-07, CMP-08)
    Given keys 100, 101, 102, and 103 stored under reverse order
    When the caller requests an excluded start of 103 and included end of 101
    Then it visits 102 followed by 101
```

## Layer B: Rust target binding

**Select the comparator by type, and use `RangeBounds<K>` to supply endpoints in that comparator's order.**

### 1. Public signatures & attributes

**Implement `Compare<K>` as a static function and choose its type when constructing the tree.**

| API | Public binding |
| --- | --- |
| Trait | `pub trait Compare<K> { fn cmp(a: &K, b: &K) -> std::cmp::Ordering; }` |
| Natural | `pub struct Natural;` with `impl<K: Ord> Compare<K> for Natural` using `a.cmp(b)` |
| Reverse | `pub struct Reverse;` with `impl<K: Ord> Compare<K> for Reverse` using `b.cmp(a)` |
| Tree construction | `BTree<K,V,B,C>::with_comparator(comparator: C) -> Self`, `RbTree<K,V,C>::with_comparator(comparator: C) -> Self` |
| Ranges | `range<R: std::ops::RangeBounds<K>>` and `range_mut<R: std::ops::RangeBounds<K>>`. Supply `Bound::Included`, `Excluded`, or `Unbounded` directly or through Rust range syntax. |

`Compare`, `Natural`, and `Reverse` are re-exported under `nexus_collections::slab` and `nexus_collections::slab::compare`. `new` selects `Natural`, whose ordered operations require `K: Ord`. Custom comparison requires `C: Compare<K>` for ordered operations. The key type itself may lack `Ord` in a custom-comparator tree.

The example uses the dependencies in the [overview setup](README.md#5-how-to-use-the-crate). It visits the tick immediately below 103 and includes the lower numeric endpoint at 101.

```rust
use nexus_collections::slab::{BTree, BTreeNode, Reverse};
use nexus_slab::bounded::Slab;
use std::ops::Bound::{Excluded, Included};

fn main() {
    // SAFETY: This tree uses only this slab. Its nodes stay on this
    // thread and are cleared before the slab drops.
    let slab = unsafe { Slab::<BTreeNode<u64, u64, 8>>::with_capacity(3) };
    let mut bids = BTree::<u64, u64, 8, Reverse>::with_comparator(Reverse);
    for key in 100..=103 {
        bids.try_insert(&slab, key, key * 10).unwrap();
    }

    let mut prices = bids.range((Excluded(103), Included(101)));
    assert_eq!(prices.next(), Some((&102, &1020)));
    assert_eq!(prices.next(), Some((&101, &1010)));
    assert_eq!(prices.next(), None);

    bids.clear(&slab);
}
```

### 2. Memory & performance guarantees

**Comparator dispatch is static, and a tree stores no comparator instance per map or per node.**

- **State.** `with_comparator` takes a value to select a type. It does not retain that value. The tree carries the comparator type through a zero-sized marker.
- **Dispatch.** Ordered operations call `C::cmp` for the chosen type without a trait object or stored function pointer.
- **Storage.** Comparison metadata consumes no node storage. Custom comparator work, allocations, side effects, and the cost of comparing variable-length keys are properties of the comparator, outside the tree's structural complexity bounds.
- **Cost of a reverse key comparison.** `Reverse` invokes the underlying comparison once with swapped operands.

### 3. Compile-time vs. runtime boundary

**Rust checks whether a comparator exists, and the caller supplies a lawful order and valid range.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| CMP-05, CMP-06 | Built-in comparator used with an unordered key | Compile time | Built-in `Compare<K>` implementations require `K: Ord`. |
| CMP-01 through CMP-03 | Inconsistent, changing, or unwinding comparator | Caller contract | The trait compiler checks the signature. Tree operations assume consistent ordering and normal completion of comparisons. |
| CMP-04, CMP-07 | Key compares equal or no bound candidate exists | Runtime | Tree lookup uses comparator results. Bound search can exhaust the tree without a match. |
| CMP-08 | Endpoints inverted in comparator order | Caller validation for portable behavior | Validate before forming the range. The APIs return an iterator with no range error payload. |
