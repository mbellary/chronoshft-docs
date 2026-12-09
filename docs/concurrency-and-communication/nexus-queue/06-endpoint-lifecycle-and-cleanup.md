---
spec_id: QUEUE-06
title: Endpoint lifecycle and cleanup
crate: nexus-queue
status: Draft
version: 0.1.0
satisfies:
  - src/spsc.rs
  - src/mpsc.rs
  - src/spmc.rs
verified_by:
  - src/spsc.rs (disconnection and drop unit tests)
  - src/mpsc.rs (disconnection and drop unit tests)
  - src/spmc.rs (disconnection and drop unit tests)
  - tests/loom_spsc.rs
  - tests/loom_mpsc.rs
  - tests/loom_spmc.rs
  - tests/miri_tests.rs
---

# QUEUE-06 — Endpoint lifecycle and cleanup

**Dropping endpoints changes connection observations, and the final handle destroys values still in the queue.**

## Layer A: Language-agnostic contract

**Connection checks report endpoint lifetime separately from queued data.**

### 1. Purpose & scope

**Use endpoint lifecycle to coordinate shutdown after a producer or consumer finishes.**

A log writer can take pending records after its producers finish. If every handle goes away first, queue cleanup takes responsibility for any queued payload still in storage. Applications that need delivery confirmation or an explicit cancellation signal provide that separately.

### 2. Domain model & invariants

**The shared queue remains alive while at least one handle owns it.**

#### 2.1 Definitions

**A live handle counts as one owner of the shared queue.**

An endpoint is a producer or consumer handle. When a topology permits clones, each clone counts as its own endpoint. A pending value has been published and still belongs to the queue. A moved-out value belongs to the consumer, and a refused value belongs to the caller.

#### 2.2 Invariants

**Release storage only after the last handle is gone and destroy only values the queue still owns.**

| Req ID | Rule | Invariant |
|---|---|---|
| LIFE-01 | Shared lifetime | Each handle owns one reference to the queue. Dropping one handle leaves other handles and pending items intact. |
| LIFE-02 | Observations | A connection check is a snapshot of endpoint state. It does not reserve capacity or indicate whether values remain. |
| LIFE-03 | Drain | Consumers can read queued values after producer disconnection. A refused push still returns the input, and an available slot can accept a push after the receiver is gone. |
| LIFE-04 | Final cleanup | Under normal destruction, destroy each remaining initialized payload once, then release storage. Skip moved-out values, refused values, and slots without live payloads. |

### 3. Operations & state transitions

**Use the appropriate handle count or producer-alive flag to report disconnection.**

| Req ID | Topology or action | Producer observes disconnection when | Consumer observes disconnection when |
|---|---|---|---|
| LIFE-02 | SPSC | It is the sole remaining handle. | It is the sole remaining handle. |
| LIFE-02 | MPSC | It is the sole remaining handle, including among producer clones. | It is the sole remaining handle, so all producers are gone. |
| LIFE-02 | SPMC | It is the sole remaining handle, so all consumers are gone. | The sole producer has published that it is gone. Other consumer clones can remain alive. |

| Req ID | Operation | Transition and result |
|---|---|---|
| LIFE-01 | Drop one handle | In SPMC the producer publishes its final write position and clears its alive flag before relinquishing its ownership. Releasing any handle reduces the owner count. |
| LIFE-02, LIFE-03 | Finish reading | After observing that all producers are gone, a sole draining consumer reads until a read yields no value. With competing consumers, coordinate their completion when the application needs confirmation that all claimed work has finished. |
| LIFE-04 | Drop the final handle | Use the final read and write positions to visit the remaining logical range. Drop each live payload and free the slot and control storage. The stamped variants verify readiness for the corresponding lap before dropping a slot. |

```text
Producer and consumer alive -> producer drops -> consumer reads pending values
                                                -> final handle drops -> cleanup
```

### 4. Acceptance criteria (Gherkin)

**Test producer shutdown with buffered data, MPSC clone counting, and final cleanup.**

```gherkin
Feature: Endpoint lifecycle and cleanup

  Scenario: Drain after producer shutdown (LIFE-02, LIFE-03)
    Given a queue holding A and B and one consumer handle
    When all producer handles are dropped
    Then the consumer observes disconnection
    And it can take A and then B before a read returns no value

  Scenario: MPSC producer clones affect the observation (LIFE-01, LIFE-02)
    Given an MPSC queue with two producer handles and one consumer handle
    When the consumer handle is dropped
    Then both producers still report connected
    When one producer handle is dropped
    Then the remaining producer reports disconnected

  Scenario: Drop only values still owned by the queue (LIFE-04)
    Given two pushed values with observable destructors
    And the consumer has taken and retained the first value
    When all queue handles are dropped
    Then the pending value is destroyed once
    And the retained value is destroyed only when its owner drops it
```

## Layer B: Rust target binding

**Rust handle destruction releases shared ownership automatically, and `is_disconnected()` exposes the topology-specific observation.**

### 1. Public signatures & attributes

**Call `is_disconnected()` on either endpoint and drain independently of that boolean.**

| Location | Public declaration or behavior |
|---|---|
| All producer and consumer types | `pub fn is_disconnected(&self) -> bool` with `#[inline]` |
| `mpsc::Producer<T>`, `spmc::Consumer<T>` | `Clone` creates a new handle for the same shared queue. |
| `spmc::Producer<T>` | Implements `Drop` to record the final tail and mark the producer as gone. |

```rust
fn main() {
    let (first, rx) = nexus_queue::mpsc::ring_buffer::<u64>(2);
    let second = first.clone();
    drop(rx);
    assert!(!first.is_disconnected());
    assert!(first.push(42).is_ok());
    drop(second);
    assert!(first.is_disconnected());
}
```

### 2. Memory & performance guarantees

**Disconnection checks take `O(1)` work, while final cleanup scales with the occupied range.**

- **Tracking.** Shared ownership uses `Arc`, a reference-counted owner that can cross threads. SPMC has one additional atomic producer-alive flag.
- **Endpoint release.** Dropping a non-final handle does constant queue work and keeps the storage allocated. The final drop scans at most `C` remaining positions under the normal position and stamp invariants, plus the cost of payload destructors and deallocation.
- **Execution context.** The thread that drops the last handle runs cleanup. Drain or move final destruction off a latency-sensitive thread when payload destruction is expensive.
- **Panic boundary.** Complete cleanup assumes payload destructors return normally. A panic from a payload destructor can interrupt the scan and prevent later values or slot storage from being released.

### 3. Compile-time vs. runtime boundary

**The compiler enforces handle and payload ownership, and the reference count and atomic flag report runtime state.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| LIFE-01 | Share the supported side | Compile time | Only the MPSC producer and SPMC consumer implement `Clone`. A handle can cross threads when `T: Send`. |
| LIFE-01, LIFE-02 | Observe endpoint state | Runtime | Use `Arc::strong_count(&shared) == 1` on both SPSC and MPSC endpoints and the SPMC producer. The SPMC consumer uses an acquire read of the producer-alive flag. |
| LIFE-01, LIFE-03 | Drop the SPMC producer | Runtime | Store its final local tail with relaxed ordering, then release-store `false` into the producer-alive flag. Drop the `Arc` after these stores. |
| LIFE-04 | Destroy the ring | Runtime | On final shared destruction, read the stable positions. SPSC drops the initialized range with a masked slot index. MPSC and SPMC drop entries only with the expected ready stamp. Then free the slot storage with its original layout. |
