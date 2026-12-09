---
spec_id: CH-05
title: Endpoint shutdown and cleanup
crate: nexus-channel
status: Draft
version: 0.1.0
satisfies:
  - src/lib.rs (endpoint drop and is_disconnected)
  - nexus-queue/src/spsc.rs (peer observation and shared storage cleanup)
verified_by:
  - src/lib.rs (recv_wakes_on_sender_drop, send_wakes_on_receiver_drop)
  - src/lib.rs (recv_drains_before_error_when_sender_dropped, values_dropped_on_channel_drop)
  - src/lib.rs (send_error_returns_value_on_disconnect)
---

# CH-05 — Endpoint shutdown and cleanup

**Publish disconnection before waking the peer, preserve queued values while the receiver can still drain them, and release unread values on final drop.**

## Layer A: Language-agnostic contract

**Peer lifetime and queue occupancy are separate pieces of state.**

### 1. Purpose & scope

**Use endpoint destruction to signal shutdown and dispose of values the application leaves in the buffer.**

A writer can process final queued records after the producer has finished. If both endpoints are destroyed first, the channel destroys unread values. Applications provide their own processing acknowledgments and, when needed, confirmation that the producer has finished.

### 2. Domain model & invariants

**Each endpoint keeps storage alive, and an unread value remains owned by the channel until receive or final cleanup.**

| Req ID | Rule | Invariant |
|---|---|---|
| LIFE-01 | Disconnection observation | A connection check reports whether the peer endpoint is observed gone at the time of the check. The result describes peer lifetime independently of occupancy. |
| LIFE-02 | Drop and notify | Release the underlying queue endpoint first, then signal the peer's wait mechanism. Send the signal even if the peer has yet to announce a wait. |
| LIFE-03 | Drain | A receiver that outlives the sender can take published values in FIFO order. A receive error that races sender drop can follow an empty check made before the last publish. Confirm producer completion and make a fresh receive attempt when complete draining matters. |
| LIFE-04 | Final cleanup | When the last queue endpoint releases storage, destroy each queued value still owned by the channel once under normal destruction. Values already received or returned by a failed send remain with their new owners. |

### 3. Operations & state transitions

**Allow the remaining endpoint to inspect or drain the buffer, and release storage only when neither queue endpoint remains.**

| Action | Transition | Effect |
|---|---|---|
| Sender drops while receiver lives | Release the sender's queue reference, then signal the receiver. | The receiver can observe disconnection and take pending values. An empty blocking receiver can wake and return disconnection. |
| Receiver drops while sender lives | Release the receiver's queue reference, then signal the sender. | A waiting sender can return disconnection with its unsent value. Previously accepted values still in the buffer remain owned by the channel. |
| Last endpoint drops | The last queue reference releases the shared state. Visit initialized positions from the final read position up to the final write position, wrapping as needed. | Destroy unread values, then release the buffer under normal destruction. |

For a complete drain across threads, keep processing while the producer can still block in `send`. After producer completion is confirmed, such as with a thread join, call `try_recv` until a fresh attempt reports disconnection. This extra drain covers an earlier empty observation that raced the final enqueue.

### 4. Acceptance criteria (Gherkin)

**Test shutdown from both directions and verify which owner destroys each value.**

```gherkin
Feature: Endpoint shutdown and cleanup

  Scenario: Drain after confirmed sender drop (LIFE-01, LIFE-03)
    Given a channel holding A and B
    When the sender has finished and dropped its endpoint
    Then the receiver observes that the sender is gone
    And fresh receive attempts return A and then B
    And the following receive reports disconnection

  Scenario: Receiver drop releases a waiting sender (LIFE-02)
    Given a full channel and a sender waiting to send B
    When the receiver drops
    Then the sender can finish with a disconnection error carrying B

  Scenario: Release unread values only when the last endpoint drops (LIFE-04)
    Given two queued values with observable destruction
    And the receiver has taken ownership of the first value
    When both endpoints are dropped
    Then the remaining queued value is destroyed once
    And the taken value stays alive until its owner destroys it
```

## Layer B: Rust target binding

**Use `is_disconnected` to inspect peer lifetime and Rust's `Drop` to signal shutdown.**

### 1. Public signatures & attributes

**Either endpoint reports peer lifetime, and dropping either endpoint signals the other side.**

| Location | Public declaration or behavior |
|---|---|
| `Sender<T>` and `Receiver<T>` | `#[inline] pub fn is_disconnected(&self) -> bool` |
| `Sender<T>` and `Receiver<T>` | Implement `Drop` without a bound on `T`. Invoke destruction through scope exit or `std::mem::drop`. |
| `Receiver<T>::try_recv` | `#[inline] pub fn try_recv(&self) -> Result<T, TryRecvError>`. Use fresh attempts after confirmed producer completion. |

```rust
use nexus_channel::{TryRecvError, channel};
use std::{cell::Cell, rc::Rc};

struct Record(Rc<Cell<usize>>);

impl Drop for Record {
    fn drop(&mut self) {
        self.0.set(self.0.get() + 1);
    }
}

fn main() {
    let drops = Rc::new(Cell::new(0));
    let (tx, rx) = channel(2);
    assert!(tx.send(Record(Rc::clone(&drops))).is_ok());
    assert!(tx.send(Record(Rc::clone(&drops))).is_ok());

    drop(tx);
    assert!(rx.is_disconnected());
    let retained = rx.try_recv().unwrap();
    assert_eq!(drops.get(), 0);

    drop(rx);
    assert_eq!(drops.get(), 1);
    drop(retained);
    assert_eq!(drops.get(), 2);

    let (tx, rx) = channel::<u64>(1);
    drop(tx);
    assert_eq!(rx.try_recv(), Err(TryRecvError::Disconnected));
}
```

### 2. Memory & performance guarantees

**Check disconnection in constant work and destroy unread values on the thread that releases the last queue reference.**

- **Lifetime tracking.** The underlying ring counts its two endpoint references with `Arc`. Each `is_disconnected` call does `O(1)` work and is a snapshot.
- **Nonfinal drop.** Releasing a nonfinal queue endpoint does constant queue work and leaves the payload slots allocated. Signaling the peer can involve operating-system work.
- **Final drop.** For `Q` unread values, cleanup visits exactly `Q` live positions, with `0 <= Q <= C`. Work is `O(Q)` plus payload destructor and deallocation costs.
- **Panic boundary.** If a payload destructor panics during the ring's final drop, later payload destruction and storage release can be interrupted.

### 3. Compile-time vs. runtime boundary

**Rust owns endpoint destruction, and runtime queue references and positions determine its effects.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| LIFE-01 | Observe the peer | Runtime | The underlying SPSC endpoint checks `Arc::strong_count(...) == 1` on its own ring state. The separate channel notification state is outside that count. |
| LIFE-02 | Publish disconnection before notification | Runtime | Use `ManuallyDrop` for the underlying endpoint. The wrapper's destructor explicitly drops the queue endpoint before calling the peer's `Unparker::unpark`, regardless of the wait flag. |
| LIFE-03 | Separate value ownership from endpoint lifetime | Compile time and runtime | A returned `T` remains live independently of the endpoint. Drain only published positions and check queue state independently of peer state. |
| LIFE-04 | Destroy only live slots | Runtime | On final queue-reference release, read stable positions and drop the logical initialized range using masked indices. Free the native slot allocation after the scan. |
