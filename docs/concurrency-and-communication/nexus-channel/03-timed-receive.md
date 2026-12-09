---
spec_id: CH-03
title: Timed receive
crate: nexus-channel
status: Draft
version: 0.1.0
satisfies:
  - src/lib.rs (recv_timeout and RecvTimeoutError)
verified_by:
  - src/lib.rs (recv_timeout_success, recv_timeout_expires, recv_timeout_data_arrives)
  - src/lib.rs (recv_timeout_disconnected, recv_timeout_disconnect_while_waiting)
---

# CH-03 — Timed receive

**Try to receive a queued value immediately, then use one deadline to decide how long to keep waiting.**

## Layer A: Language-agnostic contract

**Timed receive can return a value, deadline expiry, or peer disconnection.**

### 1. Purpose & scope

**Use timed receive when a worker needs to resume other work after an idle period.**

For example, a worker can collect calculation results and return to housekeeping when its receive budget expires. This operation uses a monotonic clock, a clock intended for measuring elapsed time. The timeout controls waiting. Thread scheduling affects when the call actually returns.

### 2. Domain model & invariants

**Calculate one deadline per call and retain it through all retries and wakes.**

| Req ID | Rule | Invariant |
|---|---|---|
| TIME-01 | Deadline | Use `deadline = start + wait duration`. The duration is nonnegative. The clock representation must be able to represent the result. |
| TIME-02 | Immediate attempt | After calculating the deadline, make one dequeue attempt before checking expiry. Return any value found by that attempt. |
| TIME-03 | Check order | Check expiry before starting each backoff iteration and each pre-park pass. A value or disconnection observed by a later recheck can win when the checks occur around the deadline. |
| TIME-04 | Distinct outcomes | Expiry ends this call. It does not close the channel or consume a value. Disconnection reports a peer-lifetime observation under the check order below. |

### 3. Operations & state transitions

**Preserve the order of the deadline, queue, and connection checks so callers can interpret boundary results.**

| Phase | Required order | Effect |
|---|---|---|
| Entry | Calculate the deadline, then try to dequeue. | Return a value and perform the normal transfer notification if a value is ready. |
| Backoff | Before each configured iteration, return timeout if the clock has reached the deadline. Otherwise perform the backoff step and try to dequeue. If empty and the sender is observed gone, try one more dequeue. | Return the first value found, or return disconnected if the final dequeue finds nothing. |
| Prepare to park | Sample the clock and return timeout if it has reached the deadline. Set the waiting flag, perform the ordering barrier, try to dequeue, then check disconnection. | Clear the waiting flag before returning a value or disconnection. If still waiting, park for the difference between the deadline and the sampled time. |
| After timed park | Clear the waiting flag. Try to dequeue, then check disconnection. | Return a value or disconnection if observed. Otherwise loop to a fresh clock sample against the original deadline. |

A zero wait still tries to dequeue once. If that attempt finds nothing, an expired deadline is reported before the method checks peer disconnection. Around a nonzero deadline, the pre-park sample can precede the actual sleep and the post-park queue check runs before the next expiry check. See [CH-05](05-endpoint-shutdown-and-cleanup.md) for draining when a final send races disconnection.

### 4. Acceptance criteria (Gherkin)

**Test zero duration, expiry with a connected sender, and disconnection observed before expiry.**

```gherkin
Feature: Timed receive

  Scenario: Zero duration returns a ready value (TIME-01, TIME-02)
    Given a channel containing A
    When the receiver requests a wait of zero
    Then it receives A

  Scenario: Zero duration on an empty channel takes the expiry path (TIME-02, TIME-03)
    Given an empty channel whose sender has been dropped
    When the receiver requests a wait of zero
    Then it receives a timeout error

  Scenario: Expiry preserves a connected channel (TIME-04)
    Given an empty channel with a live sender
    When a timed receive expires
    Then it receives a timeout error
    And a subsequent send and receive can succeed

  Scenario: Disconnection is observed before expiry (TIME-03, TIME-04)
    Given an empty channel where the peer has disconnected
    And the timed receive reaches its disconnection check before expiry
    When the receiver observes disconnection
    Then it receives a disconnection error
```

## Layer B: Rust target binding

**Use `Duration` for the budget and match the two variants of `RecvTimeoutError`.**

### 1. Public signatures & attributes

**The method returns an owned `T` on success and a payload-free error otherwise.**

| Symbol | Public declaration or behavior |
|---|---|
| `Receiver<T>::recv_timeout` | `pub fn recv_timeout(&self, timeout: std::time::Duration) -> Result<T, RecvTimeoutError>` |
| `RecvTimeoutError` | `pub enum RecvTimeoutError { Timeout, Disconnected }`. Derives `Debug`, `Clone`, `Copy`, `PartialEq`, and `Eq`. Implements `std::error::Error`. |
| Error helpers | `pub fn is_timeout(&self) -> bool` and `pub fn is_disconnected(&self) -> bool` |
| Error display | `timed out` for `Timeout` and `channel disconnected` for `Disconnected` |

```rust
use nexus_channel::{RecvTimeoutError, channel};
use std::time::Duration;

fn main() {
    let (tx, rx) = channel::<u64>(1);
    assert_eq!(rx.recv_timeout(Duration::from_millis(5)), Err(RecvTimeoutError::Timeout));
    tx.send(42).unwrap();
    drop(tx);
    assert_eq!(rx.recv_timeout(Duration::ZERO), Ok(42));
    assert_eq!(rx.recv_timeout(Duration::ZERO), Err(RecvTimeoutError::Timeout));
}
```

### 2. Memory & performance guarantees

**Timed receive adds clock checks to the ordinary receive path and reuses the existing buffer and parker.**

- **Memory.** Keep the deadline and current sample in call-local state. The channel allocates no per-receive timer or queue slot.
- **Work.** A ready value takes one deadline calculation and one `O(1)` queue attempt plus optional peer notification. Each wait cycle adds clock, ordering, and queue checks. The total number of attempts depends on progress, wakes, and expiry.
- **Timing.** The budget uses a monotonic `Instant`. Clock resolution, backoff, the sampled remainder, and OS scheduling can affect elapsed time. The method supplies no hard upper bound on when a thread is scheduled to return.

### 3. Compile-time vs. runtime boundary

**The type system fixes the duration and result types, and runtime observations select the result.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| TIME-01 | Nonnegative wait | Compile time and construction | The parameter type is `Duration`. Its public representation expresses nonnegative time spans. |
| TIME-01 | Deadline fits | Runtime | Compute `Instant::now() + timeout` before the first dequeue. If the addition overflows the platform's `Instant` range, it can panic before an outcome is returned. |
| TIME-02–TIME-04 | Choose the result | Runtime | Apply the check order in Layer A, using `park_timeout(deadline - now)` with the pre-park sample and rechecking after wake. |
