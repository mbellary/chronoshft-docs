---
spec_id: QUEUE-05
title: Push and pop outcomes
crate: nexus-queue
status: Draft
version: 0.1.0
satisfies:
  - src/lib.rs
  - src/spsc.rs
  - src/mpsc.rs
  - src/spmc.rs
verified_by:
  - src/spsc.rs (empty and full unit tests)
  - src/mpsc.rs (empty and full unit tests)
  - src/spmc.rs (empty and full unit tests)
  - tests/loom_spsc.rs
  - tests/loom_mpsc.rs
  - tests/loom_spmc.rs
---

# QUEUE-05 — Push and pop outcomes

**A refused push returns the original value, and an unavailable pop returns no value.**

## Layer A: Language-agnostic contract

**Use the result to decide who owns the value and whether to try another call.**

### 1. Purpose & scope

**Handle queue pressure without losing ownership of work the queue refuses.**

A failed send leaves the application free to retry, reject, or dispose of the item. The queue provides an outcome for that call. Acknowledgments, wakeups, and retry scheduling belong to the application.

### 2. Domain model & invariants

**Each outcome describes a value transfer or the absence of a transfer.**

#### 2.1 Definitions

**An accepted item belongs to the queue until a consumer takes it or the queue destroys it.**

- **Accepted push** means the input became a published queue value. A consumer can take it before the producer's call returns.
- **Refused push** means the call returns the original value to the caller without publishing it.
- **Unavailable pop** means the call could obtain no value at the inspected position.

#### 2.2 Invariants

**Preserve ownership and distinguish a failed handoff from connection status.**

| Req ID | Rule | Invariant |
|---|---|---|
| OUT-01 | Push success | Transfer one value into the queue without copying or destroying it. Success confirms publication. Delivery requires a consumer. |
| OUT-02 | Push refusal | Return the original value exactly once. Leave it available for the caller to retry or dispose of. |
| OUT-03 | Pop success | Transfer one published value to one caller. The caller owns the returned value. |
| OUT-04 | Pop unavailable | Return no value. This result carries neither an end-of-stream signal nor a promise about the next call. |

### 3. Operations & state transitions

**Interpret refusal or unavailability using the topology's slot protocol.**

| Req ID | Operation | Decision and result |
|---|---|---|
| OUT-01, OUT-02 | SPSC push | Refuse if the distance from the refreshed head still fills the ring. Otherwise publish the input. |
| OUT-01, OUT-02 | MPSC push | Refuse if the observed tail and refreshed head fail the space check, or if disconnection is detected during claim retries. Observations can race with other endpoints. Otherwise publish after claiming the slot. |
| OUT-01, OUT-02 | SPMC push | Refuse if the target slot is unavailable, including when a consumer has claimed it and has yet to release it. Otherwise write and publish. |
| OUT-03, OUT-04 | Pop | SPSC checks the head against the published tail. MPSC checks the head's ready stamp and cannot bypass a pending write. SPMC checks the stamp at the observed head and competes for a claim when it sees readiness. Return a payload only after the topology's read condition succeeds. |

```text
Caller owns X -> push(X) -> accepted -> queue publishes X -> pop -> consumer owns X
                         -> refused  -> caller recovers X
```

### 4. Acceptance criteria (Gherkin)

**Test recovery with a value that cannot be implicitly copied and check that unavailability does not end the stream.**

```gherkin
Feature: Push and pop outcomes

  Scenario: Recover and retry the original value (OUT-01, OUT-02, OUT-03)
    Given a capacity-1 queue holding A and a caller owning B
    When the caller attempts to push B
    Then the result returns B intact
    When the consumer pops A and the caller retries with the returned B
    Then the retry succeeds and B is the next value received

  Scenario: A poll can return no value before a send (OUT-04)
    Given an empty queue with its producer still alive
    When the consumer polls the queue
    Then it receives no value
    When the producer pushes a value successfully
    Then a later poll can return that value
```

## Layer B: Rust target binding

**All three queues use `Result<(), Full<T>>` for sends and `Option<T>` for reads.**

### 1. Public signatures & attributes

**Recover the original `T` from `Full<T>` by moving it out.**

| Item | Public declaration or observable behavior |
|---|---|
| Error wrapper | `pub struct Full<T>(pub T)` exported from `nexus_queue`. Derives `Debug`, `Clone`, `Copy`, `PartialEq`, and `Eq` with the corresponding bounds on `T`. |
| Value recovery | `pub fn into_inner(self) -> T`. The public tuple field also permits destructuring with `Full(value)`. |
| Formatting | `Display` writes `queue is full`, without requiring `T: Display`. `std::error::Error` is implemented when `T: Debug`. |
| Queue operations | `pub fn push(&self, value: T) -> Result<(), Full<T>>` and `pub fn pop(&self) -> Option<T>`. Both are `#[inline]`. Push carries `#[must_use = "push returns Err if full, which should be handled"]`. |

```rust
fn main() {
    let (tx, rx) = nexus_queue::spsc::ring_buffer(1);
    tx.push(String::from("A")).unwrap();
    let pending = tx.push(String::from("B")).unwrap_err().into_inner();
    assert_eq!(rx.pop().as_deref(), Some("A"));
    tx.push(pending).unwrap();
    assert_eq!(rx.pop().as_deref(), Some("B"));
    assert_eq!(rx.pop(), None);
}
```

### 2. Memory & performance guarantees

**The queue moves the payload and allocates no memory to carry a push or pop result.**

- **Ownership.** A refusal returns `T` by value. Dropping that result runs the payload's normal destruction, and retries must reuse the recovered value when identity matters.
- **Work.** Moving or formatting `T` can have a type-dependent cost. The queue's own result handling is constant in the capacity. Internal retries follow the [MPSC](03-mpsc-handoff.md) and [SPMC](04-spmc-handoff.md) contracts.
- **Diagnosis.** `Full<T>` has one payload field and one display message. There are no distinct variants for fullness, a pending release, or MPSC's disconnection during retries.

### 3. Compile-time vs. runtime boundary

**Rust moves payload ownership at the API boundary, and queue observations determine the runtime result.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| OUT-01, OUT-02 | Pass in a value and handle the result | Compile time | Push takes `T` by value. The `must_use` annotation diagnoses ignored results. `T: Copy` or `T: Clone` is optional. |
| OUT-01, OUT-02 | Attempt to publish | Runtime | Return `Ok(())` after publication or `Err(Full(value))` on refusal. Check lifecycle separately under [QUEUE-06](06-endpoint-lifecycle-and-cleanup.md). |
| OUT-03, OUT-04 | Attempt to read | Runtime | Return `Some(value)` after taking ownership or `None` when the call cannot obtain a value. |
