---
spec_id: SLT-05
title: Endpoint lifecycle
crate: nexus-slot
status: Draft
version: 0.1.0
satisfies:
  - "src/spsc.rs (endpoint lifetime and is_disconnected)"
  - "src/spmc.rs (writer-alive flag, writer drop, and is_disconnected)"
verified_by:
  - "src/spsc.rs (writer_detects_disconnect, reader_detects_disconnect, can_read_after_writer_disconnect)"
  - "src/spmc.rs (writer_detects_all_readers_dropped, cloned_reader_detects_writer_dropped, can_read_after_writer_disconnect)"
  - tests/loom_spsc.rs
  - tests/loom_spmc.rs
---

# SLT-05 — Endpoint lifecycle

**A peer can disappear while a final snapshot remains available, and the last endpoint releases the shared cell.**

## Layer A: Language-agnostic contract

**Treat peer lifetime, payload availability, and shared storage lifetime as separate facts.**

### 1. Purpose & scope

**Observe shutdown and give a surviving reader a chance to consume the final unseen snapshot.**

The writer may publish a final value and exit. A reader that still holds its handle can read the last publication under the usual sequence and last-seen rules. The slot communicates lifetime through a check. The application decides when to check, who needs the final snapshot, and how to confirm that processing finished.

### 2. Domain model & invariants

**Endpoints retain the shared cell, while disconnection reports whether a peer is still present.**

| Req ID | Rule | Invariant |
|---|---|---|
| LIFE-001 | Writer observation | A writer reports disconnection when it observes that every reader handle is gone. The single-reader case has exactly one reader to check. |
| LIFE-002 | Reader observation | Each reader can report that the writer is gone. The shared-reader form uses a separate writer-liveness flag because a live reader count alone cannot identify which kind of endpoint remains. |
| LIFE-003 | Final publication | Peer drop leaves the payload and reader positions unchanged. A surviving reader may consume a final unseen, readable sequence under the normal read rules. |
| LIFE-004 | Storage ownership | Dropping a nonfinal endpoint leaves the cell live. The final endpoint releases the cell with constant metadata cleanup and no payload destructor. |
| LIFE-005 | Publication after disconnect | A writer can continue overwriting while its handle is live. Writing neither fails nor wakes a peer because of disconnection. |

Disconnection is a snapshot of peer lifetime. It provides no processing acknowledgment. If final delivery matters, establish that the writer has finished and then attempt a fresh read. An earlier empty read may have occurred before the final publication.

### 3. Operations & state transitions

**Keep the final snapshot eligible while any reader survives and reclaim the allocation when the last endpoint leaves.**

| Action | Transition | Observable effect |
|---|---|---|
| Drop a reader while another reader lives | Release one endpoint reference. | The writer still has a peer, and the other reader's position is unchanged. |
| Drop the final reader while the writer lives | Release the final reader reference. | The writer can observe disconnection and can still publish. |
| Drop the writer with a live SPSC reader | Release the writer reference. | A sole reader sees disconnection through the endpoint count. To drain across threads, establish writer completion separately and then read again. |
| Drop the writer with live SPMC readers | Publish the writer-gone flag with release ordering, then release the writer reference. | A reader that observes the flag with acquire ordering can make a fresh read with visibility of the writer's earlier publication. |
| Drop the last endpoint | Release the final reference. | Reclaim the shared cell with no scan of older publications or destructor call on its payload. |

A reader that consumed the final sequence gets no second copy from the same handle. A zero or aliased sequence can suppress a final read near wrap. [Update checks and version tracking](04-update-checks-and-version-tracking.md)

### 4. Acceptance criteria (Gherkin)

**Test writer drop, partial reader drop, and final allocation release separately.**

```gherkin
Feature: Endpoint lifecycle

  Scenario: A shared writer observes the last reader leaving (LIFE-001, LIFE-005)
    Given a writer and two reader handles
    When one reader is dropped
    Then the writer still reports connected
    When the second reader is dropped
    Then the writer reports disconnected
    And a write still completes

  Scenario: A shared reader sees the final publication after writer drop (LIFE-002, LIFE-003)
    Given a shared reader that has not read the writer's final publication of 42
    When the reader observes the writer-gone flag
    Then a fresh read returns 42
    And a following read returns no value

  Scenario: A single reader drains after confirmed writer completion (LIFE-002, LIFE-003)
    Given a writer on another thread publishes 42 and exits
    When the reader joins the writer thread
    Then the reader observes that the writer is gone
    And a fresh read returns 42

  Scenario: Release storage at the final drop (LIFE-004)
    Given an instrumented allocation holding a writer and a reader
    When the writer drops
    Then the allocation remains live
    When the reader drops
    Then the allocation is released once
```

## Layer B: Rust target binding

**Use `is_disconnected()` for peer lifetime, and let `Arc` reclaim storage when the last endpoint drops.**

### 1. Public signatures & attributes

**All endpoints expose the same check, and only the shared writer has an explicit drop hook.**

| Location | Public declaration or trait |
|---|---|
| `spsc::Writer<T>`, `spsc::Reader<T>`, `T: Pod` | `#[inline] pub fn is_disconnected(&self) -> bool` |
| `spmc::Writer<T>`, `spmc::SharedReader<T>`, `T: Pod` | `#[inline] pub fn is_disconnected(&self) -> bool` |
| `spmc::Writer<T>` | `impl<T> Drop for Writer<T>` publishes the writer-gone flag before its fields drop. |
| `spsc::Writer<T>`, `spsc::Reader<T>`, `spmc::SharedReader<T>` | Field destruction releases the endpoint's `Arc` reference. |

Run the example with the pinned dependency. [Dependency setup](README.md#5-how-to-use-the-crate)

```rust
use nexus_slot::{spmc, spsc};
use std::thread;

fn main() {
    let (mut writer, mut reader) = spsc::slot::<u64>();
    thread::spawn(move || writer.write(42)).join().unwrap();
    assert!(reader.is_disconnected());
    assert_eq!(reader.read(), Some(42));
    assert_eq!(reader.read(), None);

    let (mut shared_writer, reader_a) = spmc::shared_slot::<u64>();
    let reader_b = reader_a.clone();
    drop(reader_a);
    assert!(!shared_writer.is_disconnected());
    drop(reader_b);
    assert!(shared_writer.is_disconnected());
    shared_writer.write(43);
}
```

### 2. Memory & performance guarantees

**Checking and dropping endpoints take constant slot work, independent of the number of previous publications.**

- **SPSC check.** A single strong-reference-count observation checks either side. This lifetime check has no explicit acquire handshake for the final payload.
- **SPMC check.** The writer uses a single reference-count observation. Each reader uses one acquire load of the shared atomic writer-alive flag.
- **Drop cost.** Each drop releases one reference. The SPMC writer also performs one release store. Final drop incurs the normal `Arc` deallocation cost, with no slot-owned payload destructor or backlog traversal.
- **Waiting behavior.** These paths allocate no memory and issue no wakeup. Any thread join or notification used by the application is external to the slot.

### 3. Compile-time vs. runtime boundary

**Tie allocation lifetime to endpoint ownership and use runtime observations to detect peer departure.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| LIFE-001, LIFE-002 | Observe peer lifetime | Runtime | Both writers and the SPSC reader test `Arc::strong_count(&inner) == 1`. Each SPMC reader returns the inverse of an acquire load of `writer_alive`. |
| LIFE-002, LIFE-003 | Publish SPMC disconnect in order | Runtime | The writer stores `false` with release ordering in `Drop`. An acquire load that reads this value orders a subsequent read after the writer's earlier publications. |
| LIFE-003 | Drain SPSC across threads | Runtime | Wait for writer thread completion with `join` or an equivalent synchronization mechanism, then make a fresh read. The reference-count check describes lifetime. |
| LIFE-004 | Reclaim storage only on the last drop | Compile time and runtime | Rust ownership controls when each `Arc` handle is dropped. On final release the allocation is freed, and `MaybeUninit<T>` invokes no destructor for stored bytes. |
| LIFE-005 | Keep writes independent of peer count | Runtime | Write directly to the still-live shared cell and omit the disconnection check from `write`. |
