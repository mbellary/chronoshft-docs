---
spec_id: QUEUE-01
title: Construction and capacity
crate: nexus-queue
status: Draft
version: 0.1.0
satisfies:
  - src/spsc.rs
  - src/mpsc.rs
  - src/spmc.rs
verified_by:
  - src/spsc.rs (construction unit tests)
  - src/mpsc.rs (construction unit tests)
  - src/spmc.rs (construction unit tests)
---

# QUEUE-01 — Construction and capacity

**Construction allocates one empty ring and returns two handles that report the same fixed capacity.**

## Layer A: Language-agnostic contract

**Round a valid request up to a power of two and make every resulting slot usable.**

### 1. Purpose & scope

**Create storage for a bounded handoff between threads in one process.**

A ring is a row of slots that wraps back to the first slot after the last. A producer handle adds values. A consumer handle removes them. Use this contract when setup can reserve the maximum backlog in advance. Applications requiring growth or interprocess transport need a different storage contract.

### 2. Domain model & invariants

**The slot count is fixed for the lifetime of the ring.**

#### 2.1 Definitions

**Distinguish the requested capacity from the actual number of usable slots.**

- **Request `r`** is the minimum number of slots the caller asks for.
- **Capacity `C`** is the smallest representable power of two greater than or equal to `r`.
- **Position `p`** is a logical sequence number. Its physical slot is `p mod C`.

#### 2.2 Invariants

**Both handles refer to the same storage and start with no queued values.**

| Req ID | Rule | Invariant |
|---|---|---|
| CAP-01 | Positive request | Reject zero and requests whose rounded capacity exceeds the index type's range. |
| CAP-02 | Full capacity | A successful construction provides exactly `C` usable queue slots. `C = 1` is valid. |
| CAP-03 | Empty start | Set initial read and write positions to zero. All slots start without a live value. |
| CAP-04 | Single ring | Both handles and any allowed clones refer to one ring. Capacity queries reserve nothing. |

### 3. Operations & state transitions

**Validate the slot count before allocating storage and exposing either handle.**

| Req ID | Operation | Transition and result |
|---|---|---|
| CAP-01–CAP-03 | Construct | Validate `r > 0`. Find the smallest `k ≥ 0` with `2^k ≥ r`, using checked arithmetic. If `2^k` fits, reserve storage for `C = 2^k` slots and initialize shared control state. Return one producer and one consumer only after setup succeeds. |
| CAP-02, CAP-04 | Query capacity | Return `C` from either handle without inspecting or changing occupancy. |
| CAP-02 | Index a slot | Since `C` is a power of two, select `p & (C - 1)`. With `C = 4`, positions `0, 1, 2, 3, 4` select slots `0, 1, 2, 3, 0`. |

### 4. Acceptance criteria (Gherkin)

**Check that rounding preserves all usable slots and invalid requests fail before a queue is returned.**

```gherkin
Feature: Construction and capacity

  Scenario: Round a request and use the whole ring (CAP-02, CAP-03, CAP-04)
    Given a newly constructed queue with requested capacity 3
    Then both handles report capacity 4
    And the first read returns no value
    When four values are pushed without a pop
    Then all four pushes succeed
    And a fifth push returns its value to the caller

  Scenario: Reject invalid requests (CAP-01)
    Given a requested capacity of zero or a request above the largest representable power of two
    When construction is attempted
    Then construction fails before returning either handle
```

## Layer B: Rust target binding

**Each module binds the same construction and capacity rules to its own endpoint types.**

### 1. Public signatures & attributes

**Call `ring_buffer` in `spsc`, `mpsc`, or `spmc` with the desired item type.**

| Location | Public declaration |
|---|---|
| All three modules | `pub fn ring_buffer<T>(capacity: usize) -> (Producer<T>, Consumer<T>)` |
| Each endpoint | `pub fn capacity(&self) -> usize` with `#[inline]` |
| `mpsc` and `spmc` only | `pub fn bounded<T>(capacity: usize) -> (Producer<T>, Consumer<T>)` with `#[inline]` and `#[deprecated(since = "1.3.0", note = "renamed to ring_buffer()")`. It forwards to `ring_buffer`. |

```rust
use nexus_queue::{mpsc, spmc, spsc};

fn main() {
    let (a, b) = spsc::ring_buffer::<u64>(3);
    let (c, d) = mpsc::ring_buffer::<u64>(3);
    let (e, f) = spmc::ring_buffer::<u64>(3);
    assert_eq!([a.capacity(), b.capacity(), c.capacity(),
                d.capacity(), e.capacity(), f.capacity()], [4; 6]);
}
```

### 2. Memory & performance guarantees

**Setup reserves the slots once and capacity queries take constant work.**

- **Storage.** The production SPSC build reserves storage for `C` contiguous `T` values plus fixed shared metadata. A zero-sized `T` needs no payload allocation. MPSC and SPMC allocate `C` aligned slots, each containing an atomic turn counter and room for one `T`. Include padding and shared metadata when budgeting bytes.
- **Work.** Production SPSC reserves uninitialized payload storage without a per-slot initialization loop. MPSC and SPMC initialize `C` turn counters in `O(C)` work, excluding allocator cost. Each capacity query is `O(1)` and allocates nothing.
- **Addressing.** Store the mask `C - 1`. MPSC and SPMC also store `log2(C)` to derive a lap by shifting the position. The internal representation is target dependent.

### 3. Compile-time vs. runtime boundary

**The type is fixed at compile time, and the capacity and layout are checked at construction.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| CAP-01 | Zero or unrepresentable rounding | Runtime | Zero panics with `capacity must be non-zero`. `checked_next_power_of_two()` returning `None` panics with `capacity too large (must be <= usize::MAX / 2)`. The mathematical rounding limit is `2^(usize::BITS - 1)`. |
| CAP-02, CAP-03 | Layout or allocation failure | Runtime | Standard collection layout limits and allocator behavior apply after rounding. The constructor exposes no allocation error in its return type. |
| CAP-04 | Typed handles | Compile time | The constructor has no `T: Send` bound. Moving either handle across threads requires `T: Send`. |
| CAP-02, CAP-04 | Capacity query | Runtime | SPSC returns `mask + 1`. MPSC and SPMC return `1 << shift`. |
