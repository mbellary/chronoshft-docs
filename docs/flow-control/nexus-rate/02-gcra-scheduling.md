---
spec_id: RATE-02
title: GCRA scheduling
crate: nexus-rate
status: Draft
version: 0.1.0
satisfies:
  - src/local/gcra.rs
  - src/sync/gcra.rs
verified_by:
  - src/local/gcra.rs
  - src/sync/gcra.rs
  - tests/scenarios.rs
  - benches/perf_rate.rs
---

# RATE-02 — GCRA scheduling

**GCRA admits a weighted request when the time it adds to the schedule fits within the configured burst tolerance.**

## Layer A: Language-agnostic contract

**A single saved schedule timestamp is enough to pace a budget and estimate when another request can fit.**

### 1. Purpose & scope

**Use the Generic Cell Rate Algorithm (GCRA) when unused capacity should allow short bursts around a steady rate.**

Think of each unit of weight as reserving one slot on a schedule. An idle limiter can accept several slots at once. Once the schedule is far enough ahead of the clock, new requests wait for time to catch up. This contract covers the local and shared variants. [RATE-05](05-shared-atomic-admission.md) defines shared commit behavior.

### 2. Domain model & invariants

**The schedule and the clock use elapsed nanoseconds from one base.**

#### 2.1 Definitions

**The theoretical arrival time (TAT) is the scheduled timestamp after accounting for admitted weight.**

Let `M = 2^64 − 1` and `sat(x) = min(M, max(0, x))`. Here `t = sat(now − base)` in nanoseconds, `S` is TAT, `R` is rate in units per period, `P` is the positive period in nanoseconds, and `B` is extra burst weight. Let `c` be request weight.

#### 2.2 Invariants

**Round the interval up so the configured spacing is representable in whole nanoseconds.**

| Req ID | Rule | Invariant |
|---|---|---|
| GCRA-01 | Interval | Require `1 ≤ R ≤ M` and `1 ≤ P ≤ M`. Compute `I = ceil(P / R)` via integer quotient plus one when a remainder exists. |
| GCRA-02 | Tolerance | Compute `T = sat(I × sat(B + 1))`. The normal same-instant capacity from an idle state is `floor(T / I)` before timestamp addition saturates. A new limiter has `S = 0`. |
| GCRA-03 | Arithmetic | Store the interval, tolerance, and schedule as 64-bit unsigned quantities. Apply saturation at each indicated step, including the multiplication of weight by interval. |

### 3. Operations & state transitions

**Calculate the proposed schedule from the later of the old schedule and the request time.**

| Req ID | Operation | Formula and result |
|---|---|---|
| GCRA-04 | Propose | Compute `w = sat(c × I)`, `S_next = sat(max(S, t) + w)`, then `gap = sat(S_next − t)`. The debug capacity check is `w ≤ T`. |
| GCRA-05 | Acquire | If `gap ≤ T`, commit `S_next` and return true. Otherwise return false and keep `S`. |
| GCRA-06 | Estimate wait | Return `sat(gap − T)` ns with no write. Use the same debug capacity check as acquisition. Treat this result as an estimate under the current state and use it only for a cost that fits the configured tolerance. |
| GCRA-07 | Release | Compute `S_next = max(t, sat(S − sat(c × I)))`, then commit it. This restores schedule room without moving the stored timestamp behind the supplied time. |
| GCRA-08 | Configure or reset | Successful reconfiguration replaces `I` and `T` and preserves `S` and the base. Local reset sets the base to the supplied time and `S = 0`. Shared reset stores `S = t` with the base retained. |

The formulas define the behavior at representational limits. When `t = M`, `S_next` also saturates to `M` and `gap = 0`. Capacity checks still run when debug assertions are enabled. Normal pacing assumes elapsed time and proposed timestamps stay below saturation.

For `I = 100 ms`, `B = 2` and `T = 300 ms`, two-unit orders take these steps.

| Event | Elapsed time | Proposed schedule | Gap | Decision |
|---|---:|---:|---:|---|
| First order | 0 ms | 200 ms | 200 ms | Accept and store 200 ms |
| Second order | 0 ms | 400 ms | 400 ms | Deny and keep 200 ms |
| Retry second order | 100 ms | 400 ms | 300 ms | Accept and store 400 ms |

### 4. Acceptance criteria (Gherkin)

**Cover the admission boundary, rounding, and restored capacity at fixed times.**

```gherkin
Feature: GCRA scheduling

  Scenario: Wait until a weighted request fits (GCRA-04, GCRA-05, GCRA-06)
    Given a new limiter with interval 100 nanoseconds and extra burst 2
    When a cost of 2 is acquired at elapsed time 0
    And a second cost of 2 is requested at elapsed time 0
    Then the second request is denied
    And its wait estimate is 100 nanoseconds
    And it is admitted at elapsed time 100 nanoseconds

  Scenario: Round up the schedule interval (GCRA-01, GCRA-02, GCRA-06)
    Given a limiter configured for 3 units per 10 nanoseconds with extra burst 0
    When it acquires 1 unit at elapsed time 0
    Then the wait estimate for another unit at that time is 4 nanoseconds

  Scenario: Release capacity without banking it (GCRA-07)
    Given a fresh limiter with interval 100 nanoseconds and extra burst 0
    When it releases 3 units at elapsed time 200 nanoseconds
    Then it admits 1 unit at time 200 nanoseconds
    And it denies a second unit at that time
```

## Layer B: Rust target binding

**Both Rust variants expose the same budget and time parameters with receivers that match their sharing model.**

### 1. Public signatures & attributes

**Use `local::Gcra` for exclusive access or `sync::Gcra` for shared access.**

The type paths are under `nexus_rate`. In each variant, `GcraBuilder` is in the same module as `Gcra`. See [RATE-06](06-configuration-and-state-changes.md) for exact validation and error payloads.

| Receiver | Public method declarations |
|---|---|
| Associated | `pub fn builder() -> GcraBuilder` |
| Either variant | `pub fn time_until_allowed(&self, cost: u64, now: Instant) -> Duration` |
| Local | `pub fn try_acquire(&mut self, cost: u64, now: Instant) -> bool`<br>`pub fn release(&mut self, cost: u64, now: Instant)`<br>`pub fn reset(&mut self, now: Instant)`<br>`pub fn reconfigure(&mut self, rate: u64, period: Duration, burst: u64) -> Result<(), ConfigError>` |
| Shared | `pub fn try_acquire(&self, cost: u64, now: Instant) -> bool`<br>`pub fn release(&self, cost: u64, now: Instant)`<br>`pub fn reset(&self, now: Instant)`<br>`pub fn reconfigure(&self, rate: u64, period: Duration, burst: u64) -> Result<(), ConfigError>` |

`builder`, `try_acquire`, and `time_until_allowed` carry `#[inline]` and `#[must_use]`. The mutation methods carry `#[inline]`. Local GCRA implements `Clone` and `Debug`. Shared GCRA implements `Debug`.

### 2. Memory & performance guarantees

**The instance holds three fixed-width scheduling fields and one clock base without a heap buffer.**

- **State footprint.** The schedule, interval, and tolerance use `u64` locally and `AtomicU64` in the shared variant. `Instant` and alignment contribute to the total size. The Rust types promise no fixed binary layout.
- **Steady check.** Each proposal uses bounded arithmetic and comparisons, including one saturating multiplication and zero divisions. Local acquisition and wait estimation take `O(1)` work.
- **Shared retry.** A shared acquisition or release takes `O(1)` work per atomic attempt with no fixed bound on attempts per call.
- **Setup cost.** The division for the interval takes place during construction or reconfiguration.

### 3. Compile-time vs. runtime boundary

**The Rust type system selects the access model, and arithmetic and capacity checks run at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| GCRA-01, GCRA-02 | Representable period and positive rate | Runtime setup | Builder or reconfiguration returns `ConfigError` on invalid inputs. |
| GCRA-03–GCRA-06 | Schedule math and request bounds | Runtime check | Saturating operations and capacity `debug_assert!`. With assertions disabled, the formulas also apply to out-of-contract costs. |
| GCRA-05, GCRA-07, GCRA-08 | Exclusive or shared mutation | Compile time and runtime | Receiver borrow selects access. Shared acquisition and release commit with compare-and-swap. Shared reset stores the timestamp atomically. |
