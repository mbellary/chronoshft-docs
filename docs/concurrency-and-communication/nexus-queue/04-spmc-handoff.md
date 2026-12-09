---
spec_id: QUEUE-04
title: Single-producer multi-consumer handoff
crate: nexus-queue
status: Draft
version: 0.1.0
satisfies:
  - src/spmc.rs
  - src/loom_impl.rs
verified_by:
  - src/spmc.rs (handoff unit tests)
  - tests/loom_spmc.rs
  - tests/miri_tests.rs
  - benches/bench_spmc.rs
---

# QUEUE-04 — Single-producer multi-consumer handoff

**One producer publishes values in order, and one consumer claims each available value.**

## Layer A: Language-agnostic contract

**Consumers compete for the next value, and the producer can reuse its slot only after the winner releases it.**

### 1. Purpose & scope

**Use a single-producer multi-consumer (SPMC) ring when one sender distributes independent work to several workers.**

A network thread can queue packets for several parser workers. Each packet goes to one worker. Use broadcast when each worker needs its own copy. Use explicit routing when the same key must always reach the same worker.

### 2. Domain model & invariants

**Distinguish a claimed position from a slot that has been freed for reuse.**

#### 2.1 Definitions

**The head names the next position consumers can claim, and the producer keeps its own write position.**

For position `p` and capacity `C`, slot `i = p mod C` and lap `l = floor(p / C)`. Each slot starts with stamp `0`. Stamp `2l` permits a write. Stamp `2l + 1` means the value has been published. Stamp `2(l + 1)` releases the slot for the next lap. Advancing the head claims a payload for one reader. Updating the stamp after moving out the payload releases the storage.

#### 2.2 Invariants

**Claim order follows the producer's insertion order while worker completion can vary.**

| Req ID | Rule | Invariant |
|---|---|---|
| SPMC-01 | Single writer | Only the producer advances the write position. It writes a slot only when its stamp marks it writable for that lap. |
| SPMC-02 | Unique claim | A ready stamp permits a claim attempt. Only the consumer whose atomic compare-and-swap (CAS) advances the head may move out the payload. |
| SPMC-03 | Publication and reuse | A write finishes before publishing readiness. A winning consumer finishes taking the payload before releasing the slot. |
| SPMC-04 | Work distribution | Each successful claim advances to the next position. There is no guarantee about which consumer wins or in what order their calls finish. |

### 3. Operations & state transitions

**The producer makes one slot check per push, while consumers can retry a contested claim.**

| Req ID | Operation | Transition and result |
|---|---|---|
| SPMC-01, SPMC-03 | Push | Read the slot stamp for the local write position. If it differs from `2l`, return the original value. Otherwise write the value, publish `2l + 1`, advance the local write position, and return success. |
| SPMC-02, SPMC-04 | Claim | Load the shared head and its slot stamp. Return no value if the stamp differs from `2l + 1`. Otherwise use weak CAS to advance the head by one. If CAS fails, pause with backoff and retry from the head load. |
| SPMC-02, SPMC-03 | Take and release | The winning consumer moves out the payload, publishes `2(l + 1)`, and returns the value. Other consumers may have claimed later positions by then. |

```text
C = 1       Head    Producer position    Slot stamp and state
Start         0              0            0 writable
Push A        0              1            1 ready
Claim A       1              1            1 claimed, release pending
Try push B    1              1            1 still unavailable for lap 1
Release A     1              1            2 writable for lap 1
Push B        1              2            3 ready
```

### 4. Acceptance criteria (Gherkin)

**Check that consumers cannot duplicate a claim and that a claim alone does not free storage.**

```gherkin
Feature: Single-producer multi-consumer handoff

  Scenario: Compete for one ready value (SPMC-02, SPMC-04)
    Given a queue with one published value and two consumer handles
    When both consumers attempt to pop and no further value is pushed
    Then one attempt obtains the value
    And the other obtains no value

  Scenario: Claim before release (SPMC-01, SPMC-03)
    Given a capacity-1 queue containing A
    And a consumer paused after claiming A before releasing the slot
    When the producer tries to push B
    Then the producer retains B
    When the consumer releases the slot and the producer retries
    Then B can be pushed and later taken once
```

## Layer B: Rust target binding

**Clone consumer handles to share the queue and keep the producer handle unique.**

### 1. Public signatures & attributes

**`spmc::Consumer<T>` clones the handle without cloning the payload type.**

| Type | Public declaration |
|---|---|
| `spmc::Producer<T>` | `pub fn push(&self, value: T) -> Result<(), Full<T>>` with `#[inline]` and `#[must_use = "push returns Err if full, which should be handled"]`. The handle is unique. |
| `spmc::Consumer<T>` | `pub fn pop(&self) -> Option<T>` with `#[inline]`. Implements `Clone` without `T: Clone`. |
| Both | `Debug`, `Send` when `T: Send`, and `!Sync` |

```rust
fn main() {
    let (tx, first) = nexus_queue::spmc::ring_buffer(2);
    let second = first.clone();
    tx.push('A').unwrap();
    tx.push('B').unwrap();
    assert_eq!((first.pop(), second.pop()), (Some('A'), Some('B')));
    assert_eq!(first.pop(), None);
}
```

### 2. Memory & performance guarantees

**A producer push takes `O(1)` work, while consumer contention can increase pop cost.**

- **Storage.** Each slot pairs an `AtomicUsize` stamp with storage for one payload. The producer advances a local write position. Consumers compete on the cache-padded shared head. Consumer cloning increments a shared reference count without allocating queue storage.
- **Write path.** Push checks one stamp and either returns the input or writes and publishes the payload. It uses no claim CAS or retry loop.
- **Read path.** Each CAS attempt does `O(1)` queue work. Backoff issues `1 << min(retries, 6)` `spin_loop()` hints on a failed CAS. There is no per-call completion guarantee. A retry count exceeding `u32::MAX` can panic with overflow checks enabled.
- **Allocation and progress.** Push and pop allocate nothing. A consumer paused before releasing a slot can make that slot unavailable to the producer on its next lap.

### 3. Compile-time vs. runtime boundary

**CAS grants read ownership, and atomic stamp updates order access to payload memory.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| SPMC-01, SPMC-02 | Role duplication | Compile time | Only `Consumer<T>` implements `Clone`. Neither endpoint can be shared by reference across threads. |
| SPMC-02, SPMC-04 | Claim | Runtime | Load the shared head with relaxed ordering. Check readiness with an acquire stamp load. Use `compare_exchange_weak` with relaxed success and failure orderings. |
| SPMC-01, SPMC-03 | Publish and recycle | Runtime | Acquire-load the stamp before writing or reading. Release-store the ready stamp after writing and the next writable stamp after reading. |
| SPMC-01, SPMC-03 | Counter range | Runtime | Position increments wrap at `usize::MAX`, but stamp arithmetic uses `usize` multiplication and addition. For a full write–read–release cycle, require `2 * (floor(p / C) + 1) <= usize::MAX` in mathematical integers. With `C = 1`, releasing position `2^(usize::BITS - 1) - 1` can panic with overflow checks enabled. With `C = 2`, that limit is reached on the final lap before position wrap. With `C >= 4`, the final release stamps remain nonzero when the wrapped positions expect zero. The current implementation has no recovery protocol for these boundaries. |
