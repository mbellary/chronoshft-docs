---
spec_id: CH-01
title: Construction and capacity
crate: nexus-channel
status: Draft
version: 0.1.0
satisfies:
  - src/lib.rs (constructors and endpoint capacity)
  - nexus-queue/src/spsc.rs (ring construction)
verified_by:
  - src/lib.rs (capacity_one, capacity_one_cross_thread, rapid_channel_creation)
  - nexus-queue/src/spsc.rs (capacity_rounds_to_power_of_two, zero_capacity_panics)
---

# CH-01 — Construction and capacity

**Create one sender and one receiver over an empty buffer whose slot count is the smallest power of two that can hold the request.**

## Layer A: Language-agnostic contract

**Both endpoints share one buffer and report the same fixed capacity.**

### 1. Purpose & scope

**Choose the maximum number of queued values and the retry policy before either endpoint starts work.**

Use a channel for one sending role and one receiving role in a single process. This contract covers creation and inspection. See [CH-02](02-send-and-receive.md) for message ownership and [CH-04](04-waiting-and-wakeup.md) for waiting behavior.

### 2. Domain model & invariants

**A slot holds at most one queued value, and the channel creates the complete set of slots up front.**

| Req ID | Rule | Invariant |
|---|---|---|
| CAP-01 | Round capacity | For a positive request `r`, choose the smallest representable power of two `C` such that `C >= r`. Reject zero and requests whose rounded capacity is unrepresentable. |
| CAP-02 | Start empty | Exactly one sender and one receiver refer to the same buffer. Occupancy starts at zero and stays in `0..=C`. Capacity remains `C` for the lifetime of the buffer. |
| CAP-03 | Configure wait policy | Store the same backoff iteration limit in both endpoints. The default is eight. An explicit zero skips the short retry phase and allows the operation to enter the parking phase after the immediate attempt. |

### 3. Operations & state transitions

**Validate the capacity before reserving slots and returning usable endpoints.**

| Req ID | Operation | Input and transition | Result |
|---|---|---|---|
| CAP-01–CAP-03 | Create | Validate `r`, calculate `C`, reserve storage for `C` slots, then initialize empty read and write positions and two clear wait indicators. Associate a wake mechanism with each endpoint. | Return the endpoint pair only after initialization succeeds. Invalid capacity fails without a pair. Storage reservation can fail independently. |
| CAP-02 | Inspect | Read the fixed slot count from either endpoint in any connection state. | Return `C` without altering occupancy. |

| Requested slots | Actual slots | Initial values |
|---:|---:|---:|
| 1 | 1 | 0 |
| 3 | 4 | 0 |
| 4 | 4 | 0 |

### 4. Acceptance criteria (Gherkin)

**Check rounding, the one-slot case, invalid inputs, and shared capacity.**

```gherkin
Feature: Channel construction and capacity

  Scenario: Round a request for three slots (CAP-01, CAP-02)
    Given a capacity request of 3
    When the channel is created
    Then both endpoints report a capacity of 4
    And a receive attempt on the connected channel reports empty

  Scenario: A capacity of one holds one value (CAP-01, CAP-02)
    Given a channel created with capacity 1
    When the sender queues one value
    Then the next immediate send reports full until the receiver removes the value

  Scenario Outline: Reject invalid capacity (CAP-01)
    When a channel is requested with <capacity>
    Then construction fails before returning endpoints

    Examples:
      | capacity                              |
      | zero                                  |
      | a request whose rounded size overflows |

  Scenario: Configure zero short retries (CAP-03)
    Given a channel configured with zero backoff iterations
    When a blocking call cannot proceed on its immediate attempt
    Then it skips the backoff phase and proceeds to the pre-sleep checks
```

## Layer B: Rust target binding

**Use the public constructors and read the rounded capacity from either handle.**

### 1. Public signatures & attributes

**The crate root defines the API, and the `spsc` module re-exports the same constructors and endpoint types.**

| Symbol | Declaration |
|---|---|
| `channel` | `pub fn channel<T>(capacity: usize) -> (Sender<T>, Receiver<T>)` |
| `channel_with_config` | `pub fn channel_with_config<T>(capacity: usize, snooze_iters: usize) -> (Sender<T>, Receiver<T>)` |
| `Sender<T>::capacity` and `Receiver<T>::capacity` | `#[inline] pub fn capacity(&self) -> usize` |
| Endpoint types | `pub struct Sender<T>` and `pub struct Receiver<T>` with private fields. Both implement `Debug` without a `T: Debug` bound. Their debug views include capacity and disconnection and are non-exhaustive. |

```rust
use nexus_channel::{TryRecvError, channel_with_config};

fn main() {
    let (tx, rx) = channel_with_config::<u64>(3, 0);
    assert_eq!((tx.capacity(), rx.capacity()), (4, 4));
    assert_eq!(rx.try_recv(), Err(TryRecvError::Empty));
}
```

### 2. Memory & performance guarantees

**Allocate slot storage at construction, and report capacity in constant work.**

- **Slot storage.** The native ring reserves space for `C` contiguous values. Its logical payload storage is `C * size_of::<T>()` bytes, with zero payload bytes for a zero-sized type. Fresh slots contain no live values. Slot storage stays at that capacity until final cleanup.
- **Control storage.** The queue positions, shared wait flags, thread parkers, and endpoint fields require a fixed amount of state independent of `C`. Cache padding and allocation overhead vary by target.
- **Indexing.** Retain `C - 1` as the slot mask. For a logical position `p`, compute the physical slot as `p & (C - 1)`. Both endpoints report `C` from the mask in `O(1)` work.
- **Allocation failure.** Construction delegates to the ring buffer and allocator. An invalid Rust allocation layout can panic, and allocation failure follows the allocator's failure behavior. The constructors return a pair directly.

### 3. Compile-time vs. runtime boundary

**Rust enforces endpoint ownership at compile time and validates the requested capacity at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| CAP-02 | One handle per role | Compile time | Endpoints implement neither `Clone` nor `Sync`. An endpoint is `Send` when `T: Send`. Construction itself accepts a local `T` without that bound. |
| CAP-01 | Nonzero and representable request | Runtime | The native ring asserts `capacity > 0` and uses `checked_next_power_of_two()`. Both failure paths panic. |
| CAP-02 | Allocate and initialize | Runtime | Create the SPSC ring, share one cache-padded indicator per direction, and pair each endpoint's parker with the peer's wake handle. |
| CAP-03 | Retry limit | Runtime | `channel` delegates with `8`. The configurable constructor copies the caller's `usize` into both endpoints. |
