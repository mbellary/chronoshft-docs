---
spec_id: QUEUE-03
title: Multi-producer single-consumer handoff
crate: nexus-queue
status: Draft
version: 0.1.0
satisfies:
  - src/mpsc.rs
  - src/loom_impl.rs
verified_by:
  - src/mpsc.rs (handoff unit tests)
  - tests/loom_mpsc.rs
  - tests/miri_tests.rs
  - benches/bench_mpsc.rs
  - benches/bench_mpsc_pingpong.rs
---

# QUEUE-03 — Multi-producer single-consumer handoff

**Several producers claim write positions in one ring, and one consumer reads those positions in claim order.**

## Layer A: Language-agnostic contract

**A producer must claim a slot before writing it and publish the finished value before the consumer can take it.**

### 1. Purpose & scope

**Use a multi-producer single-consumer (MPSC) ring to merge messages from several threads into one reader.**

Workers can send log records to one writer. The queue's ordering follows successful slot claims. The order in which threads start or finish calls does not choose the order. A merge by event timestamp belongs to the application.

### 2. Domain model & invariants

**Give each pass around the ring a distinct slot stamp so a producer and consumer can distinguish successive uses.**

#### 2.1 Definitions

**The head names the next read position, and the tail names the next position a producer can claim.**

For position `p` and capacity `C`, slot `i = p mod C` and lap `l = floor(p / C)`. Initially every slot has stamp `0`. For lap `l`, stamp `2l` means the slot is writable, `2l + 1` means the payload is ready, and `2(l + 1)` means it is writable on the next lap. A *compare-and-swap* (CAS) atomically updates a position only if its previous value matches. A weak CAS may also fail spuriously.

#### 2.2 Invariants

**Each position belongs to one producer after a successful claim, and only the consumer advances the head.**

| Req ID | Rule | Invariant |
|---|---|---|
| MPSC-01 | Exclusive slot claim | Producer handles share one tail. Only the producer that advanced the observed tail from `p` to `p + 1` may write the slot for `p`. |
| MPSC-02 | Publication and reuse | The writer publishes the ready stamp after writing. The reader publishes the next writable stamp after taking the payload. Reading and reusing require the appropriate stamp with memory synchronization. |
| MPSC-03 | Ordered reads | The consumer checks only its current head. A later ready value cannot bypass an earlier claimed position still awaiting publication. |
| MPSC-04 | Bounded reservations | The tail includes reserved positions. When the observed tail-to-head distance is at least `C`, the producer cannot reserve another position using that observation. |

### 3. Operations & state transitions

**The producer can retry its claim, while the consumer checks the next position once per call.**

| Req ID | Operation | Transition and result |
|---|---|---|
| MPSC-01, MPSC-04 | Claim | Load the shared tail. If its distance from the cached head is at least `C`, reload the head. If that distance still reaches `C`, return the original value as refused. Otherwise inspect the target stamp. If writable, attempt a weak CAS to advance the tail. Retry when the stamp is unavailable or CAS fails. |
| MPSC-01, MPSC-02 | Publish | After winning CAS, move the input to the claimed slot and publish the ready stamp. Return success. |
| MPSC-02, MPSC-03 | Pop | Load the stamp for the current head. If it differs from `2l + 1`, return no value. Otherwise move out the payload, publish `2(l + 1)`, advance the local head, and publish the new shared head. |
| MPSC-01, MPSC-04 | Retry | Pause with a backoff before reloading positions. The Rust binding can return the original value when it detects disconnection during this loop. |

```text
C = 2       Head    Tail    Slot 0          Slot 1         Pop
A claims      0       1     A reserved      available     None
B publishes   0       2     A reserved      B ready       None
A publishes   0       2     A ready         B ready       A, then B
```

### 4. Acceptance criteria (Gherkin)

**Use a controlled thread schedule to check the publication gap and the race for the last slot.**

```gherkin
Feature: Multi-producer single-consumer handoff

  Scenario: A later write cannot bypass an unpublished position (MPSC-02, MPSC-03)
    Given a capacity-2 queue with producer A paused after claiming position 0
    And producer B has published its value at position 1
    When the consumer attempts a pop
    Then it receives no value
    When producer A completes publication
    Then successive pops return A's value and B's value in that order

  Scenario: Only one producer can fill the last slot (MPSC-01, MPSC-04)
    Given an empty capacity-1 queue with two producer handles
    When both producers attempt one send and no value is removed
    Then exactly one send succeeds
    And the caller whose send is refused retains its original value
```

## Layer B: Rust target binding

**Clone producer handles to share the queue and keep the consumer handle unique.**

### 1. Public signatures & attributes

**`mpsc::Producer<T>` clones the handle without cloning the payload type.**

| Type | Public declaration |
|---|---|
| `mpsc::Producer<T>` | `pub fn push(&self, value: T) -> Result<(), Full<T>>` with `#[inline]` and `#[must_use = "push returns Err if full, which should be handled"]`. Implements `Clone` without `T: Clone`. |
| `mpsc::Consumer<T>` | `pub fn pop(&self) -> Option<T>` with `#[inline]`. The handle is unique. |
| Both | `Debug`, `Send` when `T: Send`, and `!Sync` |

```rust
fn main() {
    let (first, rx) = nexus_queue::mpsc::ring_buffer(2);
    let second = first.clone();
    first.push('A').unwrap();
    second.push('B').unwrap();
    assert_eq!((rx.pop(), rx.pop()), (Some('A'), Some('B')));
}
```

### 2. Memory & performance guarantees

**A producer attempt takes constant work, but the number of attempts per call can grow under contention.**

- **Storage.** Each slot pairs one `AtomicUsize` stamp with storage for one payload. Positions are cache padded and producers keep separate cached heads. Endpoint cloning increments a shared reference count without allocating queue storage.
- **Read path.** `pop` is `O(1)` and performs no CAS. A paused producer after a claim can stop the consumer from obtaining later ready values.
- **Write path.** The retry loop uses `spin_loop()` hints with `1 << min(retries, 6)` hints per backoff. After five retries it checks producer-side `is_disconnected()` on each retry. See [QUEUE-06](06-endpoint-lifecycle-and-cleanup.md) for which handle drops this check can detect.
- **Allocation and progress.** Push and pop allocate nothing. There is no per-call completion guarantee. A successful claim allows the writer to proceed directly to publication. A retry count exceeding `u32::MAX` can panic with overflow checks enabled.

### 3. Compile-time vs. runtime boundary

**CAS assigns a position and the stamp orders access to its payload.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| MPSC-01 | Role duplication | Compile time | Only `Producer<T>` implements `Clone`. Neither endpoint can be shared by reference across threads. |
| MPSC-01, MPSC-04 | Claim and fullness | Runtime | Relaxed tail load, acquire load when refreshing the head, acquire slot stamp load, and weak CAS with relaxed success and failure orderings. Use `wrapping_sub` for distance. |
| MPSC-02, MPSC-03 | Publication and release | Runtime | Use acquire stamp loads before payload access and release stamp stores after writing or reading. The consumer publishes its new head with a release store. |
| MPSC-02, MPSC-04 | Counter range | Runtime | Position increments wrap at `usize::MAX`, but stamp arithmetic uses `usize` multiplication and addition. For a full write–read–release cycle, require `2 * (floor(p / C) + 1) <= usize::MAX` in mathematical integers. With `C = 1`, releasing position `2^(usize::BITS - 1) - 1` can panic with overflow checks enabled. With `C = 2`, that limit is reached on the final lap before position wrap. With `C >= 4`, the final release stamps remain nonzero when the wrapped positions expect zero. The current implementation has no recovery protocol for these boundaries. |
