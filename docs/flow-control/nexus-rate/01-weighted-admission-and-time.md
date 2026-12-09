---
spec_id: RATE-01
title: Weighted admission and time
crate: nexus-rate
status: Draft
version: 0.1.0
satisfies:
  - src/lib.rs
  - src/local/gcra.rs
  - src/local/token_bucket.rs
  - src/local/sliding_window.rs
  - src/sync/gcra.rs
  - src/sync/token_bucket.rs
verified_by:
  - tests/scenarios.rs
  - src/local/gcra.rs
  - src/local/token_bucket.rs
  - src/local/sliding_window.rs
  - src/sync/gcra.rs
  - src/sync/token_bucket.rs
---

# RATE-01 — Weighted admission and time

**A request supplies a weight and a timestamp, and each limiter decides immediately whether to charge that weight to its own budget.**

## Layer A: Language-agnostic contract

**Admission is a state change on one limiter instance.**

### 1. Purpose & scope

**Apply this contract immediately before work that consumes a time-based budget.**

An order gateway can charge one unit for a cancellation and two for a new order. The limiter records admitted weight. The caller owns the actual send, rejection, queue, or retry. Gate admission with each algorithm's rule in [RATE-02](02-gcra-scheduling.md), [RATE-03](03-token-accumulation-and-spending.md), or [RATE-04](04-bucketed-window-accounting.md).

### 2. Domain model & invariants

**Use a common weight unit and a consistent clock for one budget.**

#### 2.1 Definitions

**The base is the clock reading from which a limiter measures elapsed time.**

Let `M = 2^64 − 1`, `sat(x) = min(M, max(0, x))`, and `t = sat(now − base)` with the time difference in nanoseconds. The caller supplies `now` and unsigned 64-bit `cost`. The *per-request capacity* is the largest weight the policy is meant to admit in one call with its budget available.

#### 2.2 Invariants

**An admitted request uses the algorithm's accounting unit and a denied request adds no weight.**

| Req ID | Rule | Invariant |
|---|---|---|
| ADM-01 | Elapsed time | A reading before the base maps to zero. A difference above `M` ns maps to `M`. Elapsed time is computed per call. |
| ADM-02 | Weight bounds | Keep costs within the configured capacity. For Token Bucket use `cost ≤ burst`, for Sliding Window use `cost ≤ limit`, and for GCRA use `sat(cost × I) ≤ T` with interval `I` and tolerance `T`. |
| ADM-03 | Time ordering | Supply nondecreasing readings when a budget must model real elapsed time. The limiter accepts an earlier reading without clamping it to the previous call's reading. |
| ADM-04 | Isolation | One instance tracks one budget. Independent instances have independent accounting. |

### 3. Operations & state transitions

**Charge on success, then use the result to decide whether to perform the work.**

| Req ID | Operation | Transition and result |
|---|---|---|
| ADM-05 | Acquire | Convert the supplied time and evaluate admission. On acceptance return true and commit the algorithm's accounting update. On denial return false and charge no request weight. Window expiration may still change window state. |
| ADM-06 | Check zero cost | Apply the ordinary algorithm with cost zero. This charges zero units. The call can still advance a window or update a timestamp. GCRA can deny zero cost if the existing schedule is beyond the supplied time plus the current tolerance. |
| ADM-07 | Compose checks | Evaluate each limiter as a separate operation. If one accepts and a later one denies, the earlier charge persists. To make admission across budgets indivisible, supply an application-owned transaction or coordination policy. |
| ADM-08 | Observe capacity | A query leaves admission accounting unchanged. A time estimate or reported balance carries no reservation. |

| Step at the same time | First budget | Second budget | Request outcome |
|---|---|---|---|
| Charge one unit to each in sequence | One unit available | No units available | Pending |
| First check accepts | One unit spent | No units available | Pending |
| Second check denies | One unit spent | No units available | Denied by the application |

### 4. Acceptance criteria (Gherkin)

**Check weighted decisions, clock conversion, and independent charges at fixed timestamps.**

```gherkin
Feature: Weighted admission and time

  Scenario: Charge the requested weight (ADM-05)
    Given a token bucket with 2 available units
    When a request acquires 2 units
    And a request acquires 1 unit at the same instant
    Then the first request is accepted
    And the second request is denied

  Scenario: Clamp time before the base (ADM-01)
    Given a fresh token bucket with a 100 nanosecond interval
    When available credit is queried before the base
    Then the result is 0

  Scenario: A later denial does not roll back the first charge (ADM-07)
    Given a GCRA limiter with one immediate unit
    And a sliding window with all capacity used
    When one unit is requested from GCRA and then from the window
    Then GCRA accepts and the window denies
    And GCRA denies another unit at the same timestamp
```

## Layer B: Rust target binding

**The local receiver takes an exclusive borrow, and a shared receiver takes a shared borrow.**

### 1. Public signatures & attributes

**Every admission method accepts `u64` weight and `std::time::Instant` and returns a Boolean.**

| Public types under `nexus_rate` | Method declaration | Attributes |
|---|---|---|
| `local::{Gcra, TokenBucket, SlidingWindow}` | `pub fn try_acquire(&mut self, cost: u64, now: Instant) -> bool` | `#[inline]`, `#[must_use]` |
| `sync::{Gcra, TokenBucket}` | `pub fn try_acquire(&self, cost: u64, now: Instant) -> bool` | `#[inline]`, `#[must_use]` |

`#[must_use]` asks the compiler to warn when the result is discarded. Time and clock types come from the standard library. This release defines no Cargo features.

### 2. Memory & performance guarantees

**Acquisition stores no per-request records and allocates no heap memory.**

- **Local rate checks.** GCRA and Token Bucket use fixed-size inline state and constant work per check.
- **Window check.** The window can clear up to the configured bucket count on one call, using the buffer allocated by its builder.
- **Shared rate checks.** Each attempt uses constant work and can retry on a failed atomic update.
- **Clock boundary.** The check converts the supplied reading with constant work and performs no internal clock read, sleep, or queue operation.

### 3. Compile-time vs. runtime boundary

**Rust checks the types and borrow rules, and the call evaluates time and budget at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| ADM-01, ADM-05 | Timestamp type, unsigned weight, receiver access | Compile time | `Instant`, `u64`, and the receiver borrow |
| ADM-01, ADM-03 | Clock conversion and ordering | Runtime | Saturating conversion. Clock ordering belongs to the caller. |
| ADM-02 | Oversized cost | Runtime | `debug_assert!` checks capacity. With assertions disabled, the normal algorithm runs. Token Bucket and Sliding Window deny oversized acquisitions. GCRA uses saturating schedule arithmetic, so its return at saturation follows [RATE-02](02-gcra-scheduling.md). |
| ADM-05–ADM-08 | Charges, zero cost, composition, observation | Runtime | Per-instance algorithm and caller dispatch policy |
