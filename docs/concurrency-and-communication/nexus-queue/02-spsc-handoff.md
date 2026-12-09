---
spec_id: QUEUE-02
title: Single-producer single-consumer handoff
crate: nexus-queue
status: Draft
version: 0.1.0
satisfies:
  - src/spsc.rs
  - src/loom_impl.rs
verified_by:
  - src/spsc.rs (handoff unit tests)
  - tests/loom_spsc.rs
  - tests/miri_tests.rs
  - benches/bench_spsc.rs
---

# QUEUE-02 — Single-producer single-consumer handoff

**One sender and one receiver move values in insertion order by updating separate queue positions.**

## Layer A: Language-agnostic contract

**Only the producer advances the write position, and only the consumer advances the read position.**

### 1. Purpose & scope

**Use a single-producer single-consumer (SPSC) ring when exactly one endpoint writes and exactly one reads.**

A strategy can pass orders to a gateway through a buffer shared by their two threads. If multiple threads must write to the same queue, use the [MPSC handoff](03-mpsc-handoff.md). Construction and lifecycle follow [QUEUE-01](01-construction-and-capacity.md) and [QUEUE-06](06-endpoint-lifecycle-and-cleanup.md).

### 2. Domain model & invariants

**Publishing a position tells the opposite side which slots are safe to access.**

#### 2.1 Definitions

**The head identifies the next value to read, and the tail identifies the next slot to write.**

Let `C` be the capacity, `H` the published read position (head), and `P` the published write position (tail). For a `W`-bit position type, positions advance modulo `2^W`. The distance from head to tail is `(P - H) mod 2^W`. A cached position is a previously observed value of the peer's position.

#### 2.2 Invariants

**A slot can be read only after publication and reused only after consumption.**

| Req ID | Rule | Invariant |
|---|---|---|
| SPSC-01 | Exclusive roles | The producer owns the tail. The consumer owns the head. Neither role can be duplicated. |
| SPSC-02 | Capacity | The head-to-tail distance is in `0..=C`. Distance zero means there are no published items. Distance `C` means all slots are occupied. |
| SPSC-03 | Publication | Finish writing the payload before publishing the tail. Finish taking the payload before publishing the head. Observing a peer's new position must make the corresponding slot accesses safe. |
| SPSC-04 | Order | Pop only the value at the head. Reusing its physical slot on the next lap preserves insertion order. |

### 3. Operations & state transitions

**Refresh the peer position only when its cached value suggests that the operation cannot proceed.**

| Req ID | Operation | Transition and result |
|---|---|---|
| SPSC-02, SPSC-03 | Push | Compare the producer's tail against its cached head with modular subtraction. If the distance is at least `C`, refresh the head. Return the input if the refreshed distance is still at least `C`. Otherwise write at `tail & (C - 1)`, publish `tail + 1`, advance the local tail, and return success. |
| SPSC-03, SPSC-04 | Pop | Compare the consumer's head to its cached tail. On equality, refresh the tail. Return no value if they still match. Otherwise move out the value at `head & (C - 1)`, publish `head + 1`, advance the local head, and return the value. |

```text
C = 2       Head   Tail    Slot 0    Slot 1
Start         0      0       .         .
Push A        0      1       A         .
Push B        0      2       A         B
Pop A         1      2       .         B
Push C        1      3       C         B
Pop B, C      3      3       .         .
```

### 4. Acceptance criteria (Gherkin)

**Verify FIFO order, full-slot recovery, and safe reuse under concurrent access.**

```gherkin
Feature: Single-producer single-consumer handoff

  Scenario: Reuse a slot without changing queue order (SPSC-02, SPSC-04)
    Given an empty queue with capacity 2
    When the producer pushes A and B
    And the consumer takes A and the producer pushes C
    Then the next two reads return B and C in that order

  Scenario: Reuse a single slot across threads (SPSC-01, SPSC-03)
    Given a capacity-1 queue and one thread per endpoint
    When the producer repeatedly sends distinct initialized values and retries any refused send
    Then the consumer obtains each value once in insertion order
    And the producer only replaces a slot after the previous value has been taken
```

## Layer B: Rust target binding

**The `spsc` module binds the two roles to distinct handles with thread-local position caches.**

### 1. Public signatures & attributes

**Move each handle to its owning thread when `T: Send`.**

| Type | Public declaration |
|---|---|
| `spsc::Producer<T>` | `pub fn push(&self, value: T) -> Result<(), Full<T>>` with `#[inline]` and `#[must_use = "push returns Err if full, which should be handled"]` |
| `spsc::Consumer<T>` | `pub fn pop(&self) -> Option<T>` with `#[inline]` |
| Both | `Debug`, `Send` when `T: Send`, no `Clone` or `Sync` implementation |

```rust
fn main() {
    let (tx, rx) = nexus_queue::spsc::ring_buffer(2);
    tx.push('A').unwrap();
    tx.push('B').unwrap();
    assert_eq!(rx.pop(), Some('A'));
    tx.push('C').unwrap();
    assert_eq!((rx.pop(), rx.pop(), rx.pop()), (Some('B'), Some('C'), None));
}
```

### 2. Memory & performance guarantees

**Each push and pop takes `O(1)` queue work with no allocation or retry loop.**

- **Layout.** Production slots are contiguous payload storage. The shared head and tail are separately `CachePadded` using target-specific alignment. Each handle holds its local position and one cached peer position in `Cell<usize>`.
- **Shared traffic.** Each successful call publishes one shared position update. A cached peer position can avoid a shared load. A cache miss costs at most one refresh.
- **Bounds.** These counts cover queue operations. Thread scheduling, cache effects, and user code determine elapsed time.

### 3. Compile-time vs. runtime boundary

**The type system restricts handle ownership, and Rust's atomic fences publish payload access at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| SPSC-01 | One handle per role | Compile time | Distinct types with `Cell` and `Send` restricted to `T: Send`. |
| SPSC-02, SPSC-04 | Wraparound | Runtime | Use `wrapping_add(1)` and `wrapping_sub` with the power-of-two mask. |
| SPSC-03 | Peer refresh | Runtime | Relaxed load of the peer position followed by an acquire fence before using the newly observed position to access a slot. |
| SPSC-03 | Publish progress | Runtime | Release fence followed by the relaxed store of the new position. Publish the tail after writing and the head after moving out the value. |
