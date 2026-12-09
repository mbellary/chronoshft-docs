---
spec_id: SLAB-01
title: Fixed capacity and reservation
crate: nexus-slab
status: Draft
version: 0.1.0
satisfies:
  - src/bounded.rs
  - src/shared.rs
  - src/byte/bounded.rs
  - src/rc/bounded.rs
verified_by:
  - tests/allocator_tests.rs
  - tests/miri_tests.rs
  - src/byte/bounded.rs (unit tests)
  - src/rc/bounded.rs (unit tests)
---

# SLAB-01 — Fixed capacity and reservation

**A bounded slab sets aside a fixed number of slots and lets callers handle exhaustion without losing the value they tried to store.**

## Layer A: Language-agnostic contract

**Reserve and reuse slots from one contiguous allocation for the life of the slab.**

### 1. Purpose & scope

**Use fixed capacity when the application can budget for its maximum live values and decide what happens when that budget runs out.**

This contract defines initial layout, reservation, insertion, exhaustion, and reuse. Use growable storage when the application must accept more live values than it can reserve in advance. The handle and cleanup rules apply to every occupied slot. [SLAB-02](02-chunk-growth-and-reservation.md) · [SLAB-03](03-handle-lifecycle-and-pinning.md)

### 2. Domain model & invariants

**A slot is either available to allocate, reserved for a pending write, or occupied by one live value.**

#### 2.1 Definitions

**The free list is the chain of available slots, and the head points to the first one.**

A *claim* reserves one slot before a value is written. The link in each free slot points to the next free slot or is null at the end. A slab's configured capacity counts all its slots, including claimed and occupied ones.

#### 2.2 Invariants

**Each slot belongs to exactly one state and one slab.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| FIX-01 | Positive capacity | Construction requires a capacity C greater than zero. Initialize C contiguous vacant slots. Wire them in ascending address order and set the head to slot 0. |
| FIX-02 | Partition | Free + claimed + occupied = C. Each free slot occurs once in the free list. A null head means free = 0. |
| FIX-03 | Overlaid storage | The free link and value begin at the same address. Read a link only in a free slot. A claimed slot holds storage for a future value. Read or drop a value only after initialization. |
| FIX-04 | Address stability | A slot address stays fixed through reservation and occupancy. Release ends the lifetime of that occupant and makes its address available for reuse. |

### 3. Operations & state transitions

**Take a slot from the head and push it back when its claim is abandoned or its value is released.**

| Req ID | Operation | Input, transition, and result |
| --- | --- | --- |
| FIX-05 | Claim | If the head is null, return no reservation and preserve state. Otherwise unlink the head in one step and return a claim bound to that slot and slab. |
| FIX-06 | Initialize | Consume the claim, write one value into its storage, and return a live handle. The slot becomes occupied. |
| FIX-07 | Abandon | Consume an unwritten claim, store the current head as its link, and make it the head. Run no value cleanup. |
| FIX-08 | Allocate directly | Combine claim and initialize. A fallible request on a full slab returns the supplied value unchanged. A panicking request on a full slab panics without taking a slot. |
| FIX-09 | Return an occupied slot | Once the occupant has been dropped in place or moved out under the handle contract, push the slot to the head. The next successful claim takes that slot unless an intervening return changes the head. |

```text
Capacity 2, one order already stored
[slot A holds order 42] [slot B is free]  head = B
Claim B                                head = null
Abandon B                              head = B
Write order 43 through a new claim     head = null, B holds order 43
Release order 43                       head = B
```

### 4. Acceptance criteria (Gherkin)

**Verify full-capacity behavior, cancellation, and reuse with small slabs.**

```gherkin
Feature: Fixed capacity and reservation

  Scenario: Recover an input from a full slab (FIX-01, FIX-08)
    Given a bounded typed slab with capacity 1 containing order 42
    When fallible allocation receives order 43
    Then it returns the unchanged order 43
    And the handle to order 42 remains usable

  Scenario: Abandon a reservation (FIX-02, FIX-05, FIX-07)
    Given a bounded typed slab with capacity 1
    When its only slot is claimed
    Then another claim returns no reservation
    When the first claim is dropped without writing
    Then the next claim succeeds without changing capacity

  Scenario: Reuse the most recently released slot (FIX-04, FIX-09)
    Given a capacity-2 slab with occupied slots A and B
    When B and then A are released
    Then the next two allocations use addresses A and B in that order

  Scenario: Reject a zero slot count (FIX-01)
    Given a requested capacity of zero
    When the slab is constructed
    Then construction panics
```

## Layer B: Rust target binding

**The typed, byte, and reference-counted variants use the same capacity policy and expose distinct handle types.**

### 1. Public signatures & attributes

**Construct via an unsafe function and use the fallible method to recover from exhaustion.**

In this table, the typed implementation is `nexus_slab::bounded::Slab<T>`. Its `Claim` lives in the same module, and `Slot<T>` and `Full<T>` are re-exported at the crate root.

| Receiver | Signature |
| --- | --- |
| `Slab<T>` | `pub unsafe fn with_capacity(capacity: usize) -> Self` |
| `Slab<T>` | `pub fn capacity(&self) -> usize` |
| `Slab<T>` | `pub fn claim(&self) -> Option<Claim<'_, T>>` |
| `Claim<'a, T>` | `pub fn write(self, value: T) -> Slot<T>` |
| `Slab<T>` | `pub fn try_alloc(&self, value: T) -> Result<Slot<T>, Full<T>>` |
| `Slab<T>` | `pub fn alloc(&self, value: T) -> Slot<T>` |
| `Slab<T>` | `#[doc(hidden)] pub fn contains_ptr(&self, ptr: *const ()) -> bool` |
| `Full<T>` | `pub struct Full<T>(pub T)` and `pub fn into_inner(self) -> T` |

`Claim` implements `Drop` for cancellation. `Full<T>` formats as `Full(..)` for `Debug` and `allocator full` for `Display`, without bounds on T. It implements `std::error::Error` with `std`. The pointer membership query tests the half-open storage address range. It also accepts an interior address or an address in a vacant slot. Use the original handle for release. Byte and reference-counted APIs are specified in [SLAB-04](04-byte-storage.md) and [SLAB-05](05-reference-counted-ownership.md).

```rust
use nexus_slab::{Full, bounded::Slab};

fn main() {
    // SAFETY: The handle stays on this thread and is returned to this slab.
    let slab = unsafe { Slab::with_capacity(1) };
    let order = slab.alloc(42_u64);
    let pending = match slab.try_alloc(43) {
        Err(Full(value)) => value,
        Ok(extra) => {
            slab.free(extra);
            slab.free(order);
            panic!("capacity was exceeded");
        }
    };
    slab.free(order);
    assert_eq!(pending, 43);
}
```

### 2. Memory & performance guarantees

**Reserve backing storage once and do constant-time bookkeeping for each claim or release.**

Use one contiguous array of C slot cells. Initialization requires O(C) writes. The slot representation in SLAB-03 determines its stride, the distance between successive slots. After successful construction, claim, write, abandon, and release require no allocator calls from the slab itself. List bookkeeping is O(1) in C. Value construction, copying bytes into storage, and destructor work have separate costs. Zero and oversized capacities are separate failure cases. Allocation failure follows the backing allocator and collection limits.

### 3. Compile-time vs. runtime boundary

**Rust enforces claim lifetimes and moves, while runtime state determines whether a new value fits.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| FIX-01 | Capacity is zero | Runtime | Constructor panics with `capacity must be non-zero`. |
| FIX-05 | No free slot | Runtime | Typed `claim` returns `None`. |
| FIX-06, FIX-07 | A claim is consumed or dropped | Compile time and runtime | Consuming write prevents a second use. Normal drop returns an unwritten reservation. |
| FIX-08 | Slab is full | Runtime | `try_alloc` returns `Err(Full(value))`. Typed `alloc` panics with `slab full`. |
| FIX-09 | Slot belongs to this slab and is released once | Unsafe construction contract | Move-only handles enforce normal single consumption. Debug address checks diagnose some wrong-slab releases. |
