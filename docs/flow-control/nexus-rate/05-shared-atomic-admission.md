---
spec_id: RATE-05
title: Shared atomic admission
crate: nexus-rate
status: Draft
version: 0.1.0
satisfies:
  - src/sync/mod.rs
  - src/sync/gcra.rs
  - src/sync/token_bucket.rs
verified_by:
  - src/sync/gcra.rs
  - src/sync/token_bucket.rs
  - benches/perf_rate.rs
---

# RATE-05 — Shared atomic admission

**The shared limiters let several threads spend one budget by committing each successful update to one atomic state word.**

## Layer A: Language-agnostic contract

**The atomic state update ensures that competing attempts recompute against the latest budget before committing.**

### 1. Purpose & scope

**Use this contract when workers in one process must share one GCRA or Token Bucket instance.**

An atomic word is a value the platform reads or writes as one unit. Compare-and-swap checks that a word still holds an expected value and replaces it in the same operation. In a gateway with two workers and one available token, one worker spends that token. A queued retry, fairness, and coordination with another limiter belong to the caller.

### 2. Domain model & invariants

**One word carries admission history, while configuration fields are published individually.**

#### 2.1 Definitions

**The expected value is the state word read for the current attempt.**

GCRA uses its theoretical arrival time (TAT), the end of the stored schedule. Token Bucket uses its zero time, the reference timestamp for counting available tokens. Both are unsigned 64-bit elapsed nanoseconds. Use `t = min(2^64 − 1, max(0, now − base))` in nanoseconds. The base is set at construction and stays fixed. A *weak* compare-and-swap may report failure even when the expected value still matches.

#### 2.2 Invariants

**Use a stable configuration across racing admission calls when they must enforce one consistent policy.**

| Req ID | Rule | Invariant |
|---|---|---|
| ATM-01 | One state word | All callers sharing an instance read and update the same mutable TAT or zero time. |
| ATM-02 | Commit point | An admission or release commits at its successful compare-and-swap. A failed attempt commits no write. A denial returns from the calculation for the loaded state and sampled configuration. |
| ATM-03 | Configuration visibility | Policy fields are independent atomic values. A call overlapping reconfiguration may observe fields from different settings. A call that already sampled fields can continue using them through retries. |
| ATM-04 | Operational boundary | Capacity observations reserve nothing. Reset is an atomic write to the state word. An application that needs a strict policy or reset cutover must coordinate callers through that cutover. |

### 3. Operations & state transitions

**Retry a failed write with a fresh state word and the same call timestamp and policy samples.**

| Req ID | Operation | Transition and result |
|---|---|---|
| ATM-05 | Acquire | Convert the supplied time and sample the admission policy fields once. Load the state word. Evaluate GCRA using that value and the sampled interval and tolerance, or evaluate Token Bucket using that value and the sampled interval and burst. Return false if the algorithm denies. Otherwise compare-and-swap from the word originally loaded to the proposed word. Return true on success. On failure, reload the word and recompute. |
| ATM-06 | Token clamp | A Token Bucket proposal can raise the loaded zero time to the burst floor before calculating the debit. Use the original loaded word as the compare value even when the proposal uses the raised value. |
| ATM-07 | Release | Sample the relevant policy fields and convert the supplied time once. Load the mutable word, calculate the algorithm's release proposal, and attempt to replace the loaded word. On failure, reload it and recompute. |
| ATM-08 | Observe | Read the relevant fields and calculate GCRA's wait or Token Bucket's balance as a read-only estimate. The reads do not form a transaction. |
| ATM-09 | Reset and reconfigure | Reset stores `t` as the new TAT or zero time. Reconfiguration validates the inputs, then stores each policy field individually and leaves the state word untouched. |

For the proposal formulas use [GCRA scheduling](02-gcra-scheduling.md) and [Token accumulation and spending](03-token-accumulation-and-spending.md).

| Step with one available token | Worker A | Worker B | Result |
|---|---|---|---|
| Both read the same zero time | Proposes spending one | Proposes spending one | One token available |
| A commits first | Returns true | Compare-and-swap fails | Zero tokens available |
| B reloads | Finished | Finds zero tokens and returns false | One admission |

### 4. Acceptance criteria (Gherkin)

**Test a shared last-token race, a burst-floor update, and a coordinated policy change.**

```gherkin
Feature: Shared atomic admission

  Scenario: Two workers compete for a single token (ATM-01, ATM-02, ATM-05)
    Given a shared token bucket with one available token
    When two workers each acquire 1 unit at the same supplied time
    Then exactly one acquisition succeeds
    And available capacity at that timestamp is 0

  Scenario: Clamp a long-idle zero time before charging (ATM-05, ATM-06)
    Given a shared token bucket with interval 100 nanoseconds and burst 2
    When it acquires 2 units at elapsed time 1000 nanoseconds
    Then the update succeeds
    And another acquisition at that timestamp is denied

  Scenario: Apply a change with callers paused (ATM-03, ATM-09)
    Given a shared token bucket with old burst 2 and at least 2 elapsed token intervals
    When admission callers are paused
    And a reconfiguration reduces the burst to 1 without changing the interval
    And callers resume
    Then the available balance at that timestamp is 1
```

## Layer B: Rust target binding

**The `sync` types expose shared methods and use 64-bit atomics for mutable fields.**

### 1. Public signatures & attributes

**Share a reference to one limiter or share ownership of that limiter through `Arc`.**

| Types under `nexus_rate::sync` | Public method declarations |
|---|---|
| `Gcra`, `TokenBucket` | `pub fn try_acquire(&self, cost: u64, now: Instant) -> bool`<br>`pub fn release(&self, cost: u64, now: Instant)`<br>`pub fn reset(&self, now: Instant)`<br>`pub fn reconfigure(&self, rate: u64, period: Duration, burst: u64) -> Result<(), ConfigError>` |
| `Gcra` | `pub fn time_until_allowed(&self, cost: u64, now: Instant) -> Duration` |
| `TokenBucket` | `pub fn available(&self, now: Instant) -> u64` |

Both types implement `Send` and `Sync` through their fields. `Send` permits moving a value across threads and `Sync` permits sharing references across threads. Methods listed here carry `#[inline]`. Admission and observation methods also carry `#[must_use]`.

### 2. Memory & performance guarantees

**Each atomic attempt takes constant work, and contention can increase the total work of one call.**

- **Footprint.** GCRA holds three atomic words and a base. Token Bucket holds five atomic words and a base. There is no explicit cache-line alignment or padding guarantee.
- **Contention.** Admission and release can retry without a fixed per-call limit. The limiter has no mutex or internal wait queue. Caller-owned sharing such as `Arc::new` can allocate during setup. The limiter's check, release, query, reset, and reconfiguration paths allocate nothing.
- **Observations.** Queries load a fixed number of fields with no retry loop. A shared mutable word can cause cache-line traffic when workers on different cores update it.

### 3. Compile-time vs. runtime boundary

**The Rust compiler enforces cross-thread access traits, and atomic ordering controls runtime updates.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| ATM-01 | Shared types and target support | Compile time | `&self` methods and `AtomicU64`. The target must support 64-bit atomics. |
| ATM-02, ATM-05–ATM-07 | Competing writes | Runtime | Load the state with `Relaxed`. Use `compare_exchange_weak` with `AcqRel` on success and `Relaxed` on failure. |
| ATM-03, ATM-08, ATM-09 | Configuration and reset visibility | Runtime | Load observed fields with `Relaxed`. Use individual `Release` stores for updates. GCRA stores interval then tolerance. Token Bucket stores rate, period, burst, then interval. |
| ATM-04 | Policy cutover | Runtime caller policy | Coordinate a stop and resumption of admissions when the workload requires one cutover. |
