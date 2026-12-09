---
spec_id: CH-02
title: Send and receive
crate: nexus-channel
status: Draft
version: 0.1.0
satisfies:
  - src/lib.rs (send, try_send, recv, try_recv, and errors)
  - nexus-queue/src/spsc.rs (push and pop)
verified_by:
  - src/lib.rs (try_send_try_recv, fifo_ordering_cross_thread, failed_send_returns_value)
  - src/lib.rs (try_send_error_full_helpers, try_recv_error_empty_helpers)
---

# CH-02 — Send and receive

**Move values through the buffer in the order they arrived, and return the original value whenever a send fails.**

## Layer A: Language-agnostic contract

**A value changes owners only when it is queued or removed successfully.**

### 1. Purpose & scope

**Choose immediate attempts for application-controlled polling and blocking operations when the thread may wait.**

A successful send publishes a value for the receiver. A successful receive takes ownership and releases the slot for reuse. See [CH-03](03-timed-receive.md) for timed receive and [CH-04](04-waiting-and-wakeup.md) for how threads wait.

### 2. Domain model & invariants

**The receiver consumes the oldest published value, and a full buffer preserves its existing values.**

| Req ID | Rule | Invariant |
|---|---|---|
| IO-01 | FIFO | Successful sends append. Successful receives remove the oldest queued value, once. |
| IO-02 | Send failure | A refused send leaves the input with the sender through the error payload. A full attempt preserves the queue. |
| IO-03 | Observations | Full and empty describe a single attempt. The other endpoint can change the queue immediately afterward. Successful enqueue confirms transfer into the buffer. Processing confirmation belongs to the application. |
| IO-04 | Peer shutdown | Sending checks for receiver disconnection before an enqueue attempt. Receiving tries for a queued value before reporting sender disconnection on the paths below. Peer drop can race those observations. |

### 3. Operations & state transitions

**On each attempt, apply the checks in order and publish the corresponding result.**

| Operation | Check order and outcome | Req IDs |
|---|---|---|
| Try send | If the receiver is observed gone, return disconnected with the value. Otherwise attempt enqueue once. Return success or full with the value. | IO-01–IO-04 |
| Send | Use the same order as try send. If full, retain the value and continue through the wait policy until enqueue or observed disconnection. | IO-01–IO-04 |
| Try receive | Attempt one dequeue. If it returns a value, return it. Otherwise check sender state and return either disconnected or empty. | IO-01, IO-03, IO-04 |
| Receive | Attempt dequeue immediately. On an empty attempt, continue through backoff and parking. During backoff, if sender disconnection is observed after an empty dequeue, attempt one final dequeue. In the pre- and post-park checks, attempt dequeue and then test disconnection. | IO-01, IO-04 |

When receiver drop races a send, an enqueue can succeed after the sender's connection check. When a final send and sender drop race a receive, an empty check can precede the final publish and the subsequent connection check can observe the sender gone. See [CH-05](05-endpoint-shutdown-and-cleanup.md) for the final drain.

### 4. Acceptance criteria (Gherkin)

**Check order across slot reuse, temporary empty, and value recovery on disconnection.**

```gherkin
Feature: Send and receive

  Scenario: Recover a full send and reuse the released slot (IO-01, IO-02)
    Given a one-slot connected channel containing A
    When the sender tries to send B
    Then it receives a full error carrying B
    When the receiver takes A and the sender retries B
    Then the next receive returns B

  Scenario: Observe a temporary empty buffer (IO-03)
    Given a connected empty channel
    When the receiver tries to receive
    Then it receives an empty error
    And a subsequent send and receive can succeed

  Scenario: Recover an owned value after receiver drop (IO-02, IO-04)
    Given the receiver has been dropped
    When the sender tries to send an owned value
    Then it receives a disconnection error carrying that value
```

## Layer B: Rust target binding

**Use typed results to distinguish a temporary full or empty buffer from peer disconnection.**

### 1. Public signatures & attributes

**The four operations borrow their endpoint and return a result without a payload trait bound.**

| Location | Public declaration |
|---|---|
| `Sender<T>` | `#[inline] pub fn send(&self, value: T) -> Result<(), SendError<T>>` |
| `Sender<T>` | `#[inline] pub fn try_send(&self, value: T) -> Result<(), TrySendError<T>>` |
| `Receiver<T>` | `#[inline] pub fn recv(&self) -> Result<T, RecvError>` |
| `Receiver<T>` | `#[inline] pub fn try_recv(&self) -> Result<T, TryRecvError>` |

| Public error shape | Helpers | Display |
|---|---|---|
| `pub struct SendError<T>(pub T);` | `pub fn into_inner(self) -> T` | `channel disconnected` |
| `pub enum TrySendError<T> { Full(T), Disconnected(T) }` | `pub fn into_inner(self) -> T`, `pub fn is_full(&self) -> bool`, `pub fn is_disconnected(&self) -> bool` | `channel full` or `channel disconnected` |
| `pub struct RecvError;` | — | `channel disconnected` |
| `pub enum TryRecvError { Empty, Disconnected }` | `pub fn is_empty(&self) -> bool`, `pub fn is_disconnected(&self) -> bool` | `channel empty` or `channel disconnected` |

The four errors derive `Debug`, `Clone`, `Copy`, `PartialEq`, and `Eq`, with the corresponding bounds on `T` for generic errors. The generic errors implement `std::error::Error` when `T: Debug`, and the other two implement it unconditionally.

```rust
use nexus_channel::{TryRecvError, channel};

fn main() {
    let (tx, rx) = channel(1);
    tx.try_send(String::from("A")).unwrap();

    let full = tx.try_send(String::from("B")).unwrap_err();
    assert!(full.is_full());
    assert_eq!(rx.recv().unwrap(), "A");
    tx.send(full.into_inner()).unwrap();
    assert_eq!(rx.try_recv().unwrap(), "B");
    assert_eq!(rx.try_recv(), Err(TryRecvError::Empty));

    drop(rx);
    assert_eq!(tx.send(String::from("C")).unwrap_err().into_inner(), "C");
}
```

### 2. Memory & performance guarantees

**A queue attempt does constant coordination work and reuses existing slot storage.**

- **Memory.** Move `T` into or out of the ring slot. The channel adds no per-message heap allocation. A full or disconnected send returns ownership of the original `T` without requiring `Clone`.
- **Positions.** Start both logical positions at zero and advance the corresponding position by one on success. With capacity `C`, the wrapping difference `write - read` gives occupancy when both positions are current. A producer whose cached read position indicates full refreshes it before refusing the send. A consumer whose cached write position equals its read position refreshes it before reporting empty. Index either position with `position & (C - 1)`.
- **Visibility.** Publish the write position only after initializing the slot. The receiver observes that publication before reading the slot. Publish the read position after taking the value, and observe it before overwriting the reused slot.
- **Work.** Each try operation makes one `O(1)` queue attempt. A successful attempt can signal the peer, which can incur operating-system work. Blocking calls can repeat attempts and park, with no finite bound implied by the queue's per-attempt cost.

### 3. Compile-time vs. runtime boundary

**Rust enforces value ownership, and the queue and peer state choose the result at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| IO-01, IO-02 | Move a value across an API boundary | Compile time | Send takes `T` by value. Success consumes it, send errors own it, and successful receive returns a new owner. |
| IO-01 | Identify ready and reusable slots | Runtime | One writer advances the write position and one reader advances the read position. Wrapping differences identify full and empty. The slot mask maps positions to the ring. The implementation pairs publication and refresh with release and acquire fences. |
| IO-03, IO-04 | Select outcomes and signal progress | Runtime | Apply the operation's check order. A successful queue transfer normally checks the peer's waiting flag. The final backoff dequeue after known sender drop needs no sender wakeup. |
