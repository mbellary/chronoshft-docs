---
spec_id: SLAB-02
title: Chunk growth and reservation
crate: nexus-slab
status: Draft
version: 0.1.0
satisfies:
  - src/unbounded.rs
  - src/byte/unbounded.rs
  - src/rc/unbounded.rs
verified_by:
  - tests/allocator_tests.rs
  - tests/miri_tests.rs
  - src/byte/unbounded.rs (unit tests)
  - src/rc/unbounded.rs (unit tests)
---

# SLAB-02 — Chunk growth and reservation

**A growable slab adds independent blocks of slots so existing values stay at their original addresses as capacity increases.**

## Layer A: Language-agnostic contract

**Grow by appending a new block and leaving every earlier block in place.**

### 1. Purpose & scope

**Use chunk growth when the number of live objects can rise beyond the initial reservation.**

A *chunk* is a contiguous block of slots. Reserve chunks before a time-critical workload when it has a known working set. Use bounded storage for a hard capacity limit or constant-time release by handle. [SLAB-01](01-fixed-capacity-and-reservation.md)

### 2. Domain model & invariants

**An unbounded slab owns a table of chunks and a chain of chunks that have space.**

#### 2.1 Definitions

**The chunk index identifies a block by its position in the table from zero.**

Let K be the positive slot count per chunk, and M be the number of allocated chunks. Every chunk has its own free list. A second chain links only the chunks whose free lists are nonempty. Its head identifies the next chunk to allocate from.

#### 2.2 Invariants

**Chunk indices and slot addresses stay valid until slab teardown.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| CHK-01 | Fixed chunk size | K > 0, M ≥ 0, and total capacity is K × M, including free, claimed, and occupied slots. |
| CHK-02 | Independent storage | Each chunk owns its slot array. Adding a chunk can move table entries but must preserve the address and contents of all existing slot arrays. |
| CHK-03 | Available-chunk chain | A chunk is present exactly once when its free-list head is non-null and absent when it has no free slots. |
| CHK-04 | Retention | Add chunks only at the end of the table. Keep empty chunks available for reuse until the slab is destroyed. |

### 3. Operations & state transitions

**Allocate from the first chunk with space and grow exactly when an allocation needs space and the chain is empty.**

| Req ID | Operation | Input, transition, and result |
| --- | --- | --- |
| CHK-05 | Construct | Store K and start with an empty table. If an initial count is configured, append that many chunks before returning the slab. Every appended chunk starts vacant and becomes the available-chunk head. |
| CHK-06 | Reserve capacity | For requested chunk count R, append max(0, R − M) chunks. The resulting count is max(M, R). A smaller reservation changes nothing. |
| CHK-07 | Claim or allocate | When no chunk has space, append one. Pop the head slot from the available-chunk head. If the chunk is now full, unlink it from the available chain. A claim records the owning index. Direct allocation writes the value and returns its handle. |
| CHK-08 | Return a slot | After moving, dropping, or abandoning the occupant as appropriate, push the slot onto its own chunk's free list. If the chunk was full, push the chunk onto the available chain. Otherwise keep the chunk in its existing position. |
| CHK-09 | Locate owning chunk | Ordinary handle release checks chunk ranges in table order. An indexed return uses the supplied index and requires the address to belong to that chunk. A claim can use its saved index when dropped. |

```text
K = 1. Allocate X, then Y       Release X, then allocate Z
Chunk 0: [X]  address A          Chunk 0: [Z]  address A
Chunk 1: [Y]  address B          Chunk 1: [Y]  address B
M = 2, capacity = 2              M = 2, capacity = 2
```

### 4. Acceptance criteria (Gherkin)

**Check growth, reservation, and reuse with observable capacities and stable addresses.**

```gherkin
Feature: Chunk growth and reservation

  Scenario: Grow past a full chunk (CHK-01, CHK-02, CHK-07)
    Given a lazy slab with chunk capacity 1 and one live value
    When a second value is allocated
    Then chunk count and total capacity are both 2
    And the first handle still reads its original value at its original address

  Scenario: Reserve a floor without shrinking (CHK-04, CHK-06)
    Given an empty slab with chunk capacity 4
    When the caller reserves 3 chunks and then reserves 1 chunk
    Then chunk count is 3 and total capacity is 12

  Scenario: Return space to a full chunk (CHK-03, CHK-08, CHK-09)
    Given two full one-slot chunks
    When the value in chunk 0 is freed
    And another value is allocated
    Then the allocation reuses the slot in chunk 0
    And the chunk count remains 2
```

## Layer B: Rust target binding

**The typed builder configures the chunk size and eager reservation before the slab is created.**

### 1. Public signatures & attributes

**Use the builder to preallocate, or construct with a positive chunk size and grow on demand.**

The following types are in `nexus_slab::unbounded`. The crate root exports `Slot<T>` and `PinnedSlot<T>`.

| Receiver | Signature |
| --- | --- |
| `Slab<T>` | `pub unsafe fn with_chunk_capacity(chunk_capacity: usize) -> Self` |
| `Slab<T>` | `pub fn capacity(&self) -> usize`, `pub fn chunk_capacity(&self) -> usize`, `pub fn chunk_count(&self) -> usize` |
| `Slab<T>` | `pub fn reserve_chunks(&self, count: usize)` |
| `Slab<T>` | `pub fn claim(&self) -> Claim<'_, T>`, `pub fn alloc(&self, value: T) -> Slot<T>` |
| `Slab<T>` | `#[doc(hidden)] pub fn contains_ptr(&self, ptr: *const ()) -> bool` |
| `Claim<'a, T>` | `pub fn write(self, value: T) -> Slot<T>` |
| `Builder` | `pub fn new() -> Self`, `pub fn chunk_capacity(self, cap: usize) -> Self`, `pub fn initial_chunks(self, n: usize) -> Self` |
| `Builder` | `pub unsafe fn build<T>(self) -> Slab<T>` |

`Builder` implements `Clone`, `Default`, and `Debug`. Its default is 256 slots per chunk and zero initial chunks. `Claim` cancels its reservation on drop unless consumed by `write`. `contains_ptr` checks whether an address lies inside any allocated slot array. Occupancy and ownership are separate checks under the unsafe contract. For release signatures and byte or reference-counted bindings, see [SLAB-03](03-handle-lifecycle-and-pinning.md), [SLAB-04](04-byte-storage.md), and [SLAB-05](05-reference-counted-ownership.md).

```rust
use nexus_slab::unbounded::Builder;

fn main() {
    // SAFETY: Every allocated handle stays local and is freed below.
    let slab = unsafe { Builder::new().chunk_capacity(1).initial_chunks(1).build() };
    let first = slab.alloc(42_u64);
    let address = first.as_ptr();
    let second = slab.alloc(43);
    let observed = (slab.chunk_count(), first.as_ptr(), *first);
    slab.free(second);
    slab.free(first);
    assert_eq!(observed, (2, address, 42));
}
```

### 2. Memory & performance guarantees

**Use the available-chunk head for constant-time allocation bookkeeping and budget a linear scan for ordinary release.**

Without growth, allocation bookkeeping is O(1) in K and M and makes no backing allocation. Each added chunk initializes K cells, an O(K) operation. The implementation boxes the bounded chunk record and separately allocates its array. Growing the chunk table can also allocate and move O(M) table entries. Reserve cost includes that work for the appended chunks. Resident slot storage is M × K × slot stride, plus per-chunk records and table storage.

Claim cancellation uses its saved chunk index and costs O(1) bookkeeping. Ordinary `free`, `take`, and `free_pinned` are O(M) in the worst case. This bound also applies to address membership queries. User-defined cleanup has its own cost. No per-operation cycle count is part of the contract.

### 3. Compile-time vs. runtime boundary

**Zero-size chunks fail at construction, and exhausted storage grows at runtime.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| CHK-01 | K equals zero | Runtime | `with_chunk_capacity(0)` or builder `build` panics with `chunk_capacity must be non-zero`. |
| CHK-06 | Requested count ≤ M | Runtime | Return with no allocation or shrink. |
| CHK-07 | No chunk has room | Runtime | Allocate one new chunk. Backing allocation failure follows Rust allocator and collection behavior. |
| CHK-08, CHK-09 | Known owning index for claim cancellation | Compile time and runtime | Borrowed claim retains the slab and records the correct chunk index. Its drop returns the reservation. |
