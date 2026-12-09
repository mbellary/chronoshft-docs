---
spec_id: CH-04
title: Waiting and wakeup
crate: nexus-channel
status: Draft
version: 0.1.0
satisfies:
  - src/lib.rs (blocking loops and transfer notifications)
verified_by:
  - src/lib.rs (send_blocks_until_recv, recv_blocks_until_send, stress_park_unpark_both_sides)
  - tests/loom_channel.rs (park_notify_fence_no_missed_wakeup)
  - benches/perf_channel_latency.rs (ping-pong timing)
---

# CH-04 — Waiting and wakeup

**Try immediately, retry briefly if configured, then announce the wait and check again before sleeping.**

## Layer A: Language-agnostic contract

**The wait announcement and final queue check close the gap where a peer could otherwise signal before the waiter goes to sleep.**

### 1. Purpose & scope

**Allow a dedicated thread to sleep while it needs data or free space from its peer.**

Parking means suspending the current thread until it can return from a wait. Unparking signals its paired wait mechanism. Use this contract for blocking send, blocking receive, and the sleep phase of timed receive. See [CH-03](03-timed-receive.md) for timeout ordering and [CH-05](05-endpoint-shutdown-and-cleanup.md) for drop notifications.

### 2. Domain model & invariants

**Give each side an independent wait indicator and a wake signal that can arrive before the thread sleeps.**

| Req ID | Rule | Invariant |
|---|---|---|
| WAIT-01 | Waiting predicate | A sender waits for free space or receiver disconnection. A receiver waits for an available value or sender disconnection. Timed receive also checks its deadline. |
| WAIT-02 | Advertise and recheck | Announce the wait before the final progress check. If that check can finish the operation, clear the announcement before returning. Clear it after returning from a park. |
| WAIT-03 | Notify after progress | Publish the enqueue or dequeue before inspecting the peer's indicator. If the peer announced a wait, signal it. The signal can be retained until the peer enters its wait. |
| WAIT-04 | Recheck on wake | A wake is permission to recheck queue and peer state. Treat it as a notification rather than a claim on a value or slot. |

### 3. Operations & state transitions

**Either the waiter sees the peer's progress or the peer sees the announced wait and signals it.**

| Phase | Waiting endpoint | Peer making progress |
|---|---|---|
| Immediate | Try the queue operation with the applicable connection checks. Finish if it succeeds or returns a terminal condition. | Publish the transfer, then consult the wait indicator. |
| Backoff | If still unable to proceed, repeat up to the configured iteration count. Each iteration pauses briefly, then checks again. | Signal if the peer's indicator is set. |
| Prepare to park | Set the indicator and order that publication before rechecking. Clear it and finish if the recheck permits. Otherwise enter the wait. | Order the queue change before reading the indicator. Retain a wake signal if the signaled thread has yet to enter its wait. |
| After park | Clear the indicator and recheck. If still waiting, repeat the park phase, subject to the timed receive budget where applicable. | A later transfer can signal another announced wait. |

The ordering requirement applies to a waiter and a notifier racing each other. A wake already signaled before the park call must let that park return and recheck. Multiple signals can coalesce because progress is checked in the queue.

### 4. Acceptance criteria (Gherkin)

**Check wait completion for a full sender, an empty receiver, and the pre-sleep race.**

```gherkin
Feature: Waiting and wakeup

  Scenario: A receive permits a full sender to continue (WAIT-01, WAIT-03)
    Given a one-slot channel containing A
    And the sender is waiting to send B
    When the receiver removes A
    Then the sender can queue B
    And the next receive returns B

  Scenario: A send permits an empty receiver to continue (WAIT-01, WAIT-03)
    Given a connected receiver waiting on an empty channel
    When the sender publishes A
    Then the receiver can return A

  Scenario: Progress races entry to sleep (WAIT-02, WAIT-03, WAIT-04)
    Given a waiter preparing to sleep and a peer publishing progress
    When the waiter announces and rechecks while the peer publishes and checks the announcement
    Then the waiter observes progress or the peer signals the wait
    And a signal delivered before sleep allows the waiter to recheck
```

## Layer B: Rust target binding

**The channel uses Crossbeam backoff and a pair of parkers with cache-padded atomic wait flags.**

### 1. Public signatures & attributes

**Waiting is exposed through the blocking methods and the construction-time retry setting.**

| Symbol | Public declaration |
|---|---|
| `channel_with_config` | `pub fn channel_with_config<T>(capacity: usize, snooze_iters: usize) -> (Sender<T>, Receiver<T>)` |
| `Sender<T>::send` | `#[inline] pub fn send(&self, value: T) -> Result<(), SendError<T>>` |
| `Receiver<T>::recv` | `#[inline] pub fn recv(&self) -> Result<T, RecvError>` |
| `Receiver<T>::recv_timeout` | `pub fn recv_timeout(&self, timeout: std::time::Duration) -> Result<T, RecvTimeoutError>` |

```rust
use nexus_channel::channel_with_config;
use std::thread;

fn main() {
    let (tx, rx) = channel_with_config(1, 0);
    tx.send(10_u64).unwrap();

    let producer = thread::spawn(move || {
        tx.send(11).unwrap();
        tx
    });
    assert_eq!(rx.recv().unwrap(), 10);
    assert_eq!(rx.recv().unwrap(), 11);
    let _tx = producer.join().unwrap();
}
```

### 2. Memory & performance guarantees

**Waiting reuses one flag and one park mechanism per endpoint for every call.**

- **Memory.** Each flag uses `CachePadded<AtomicBool>`, whose size and alignment depend on the target. The channel creates the parking state at construction and adds no per-wait queue allocation.
- **Per-attempt work.** Immediate queue work is `O(1)`. The success path executes an ordering fence and checks the peer flag. It can call `Unparker::unpark` when the flag is set, including while the peer is preparing to park.
- **Retry and schedule.** `Backoff::snooze` can spin or yield. The configured limit bounds this phase by iteration count. Blocking calls can park repeatedly, and wake latency depends on scheduling.

### 3. Compile-time vs. runtime boundary

**Endpoint types fix the two roles, and the atomic handshake orders queue progress against sleep.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| WAIT-01 | Wait belongs to one endpoint owner | Compile time | Parkers and the SPSC handles are encapsulated in `Sender<T>` and `Receiver<T>`. Neither endpoint is `Sync`. |
| WAIT-02 | Advertise before checking | Runtime | Store `true` to the local flag with `SeqCst`, issue a `SeqCst` fence, and recheck. Clear with a relaxed store when exiting the advertised-wait state. |
| WAIT-03 | Publish before checking peer flag | Runtime | After enqueue or dequeue, issue a `SeqCst` fence and load the peer flag with `SeqCst`. Call the peer `Unparker` when the flag is set. The final dequeue after observing sender drop in backoff can return directly. |
| WAIT-04 | Resume and recheck | Runtime | Use `Parker::park` or `Parker::park_timeout`. After returning, recheck the queue and connection state. |

The Loom test models the ordering between the queue-progress marker and the waiting flag. The threaded unit tests exercise the real parker. The example above verifies progress across a capacity-one handoff without requiring a particular thread schedule.
