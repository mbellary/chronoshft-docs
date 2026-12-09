---
spec_id: RATE-03
title: Token accumulation and spending
crate: nexus-rate
status: Draft
version: 0.1.0
satisfies:
  - src/local/token_bucket.rs
  - src/sync/token_bucket.rs
verified_by:
  - src/local/token_bucket.rs
  - src/sync/token_bucket.rs
  - tests/scenarios.rs
  - benches/perf_rate.rs
---

# RATE-03 — Token accumulation and spending

**A token bucket earns whole credits with elapsed time and spends them only when an acquisition fits the available balance.**

## Layer A: Language-agnostic contract

**One saved timestamp represents the balance, so time itself refills the bucket.**

### 1. Purpose & scope

**Use a token bucket to admit weighted work up to a refill rate and an explicit credit ceiling.**

A gateway can charge one token per message or charge several for more expensive work. A fresh bucket starts empty. Queries and attempts compute the balance from the time supplied by the caller. The [shared atomic admission contract](05-shared-atomic-admission.md) defines how competing updates commit.

### 2. Domain model & invariants

**The number of complete token intervals since the saved timestamp determines the available credit.**

#### 2.1 Definitions

**Zero time is the saved reference point from which the bucket counts token intervals.**

Let `M = 2^64 − 1` and `sat(x) = min(M, max(0, x))`. Let `t = sat(now − base)` in nanoseconds, `Z` be the saved zero time, `P` be the period in nanoseconds, `R` be the number of tokens per period, `B` be the maximum number of tokens, and `c` be request weight. All are unsigned 64-bit quantities.

#### 2.2 Invariants

**At most `B` whole tokens are available at any supplied time.**

| Req ID | Rule | Invariant |
|---|---|---|
| TOK-01 | Configuration | Require `P > 0`, `R > 0`, and an explicit builder value for `B`. Zero is permitted for `B`. Compute `I = ceil(P / R)` ns without overflowing, using a quotient plus one when a remainder exists. |
| TOK-02 | Initial balance | Set `Z = 0` at construction. At the base clock reading the available balance is zero. |
| TOK-03 | Balance | `A(t, Z) = min(B, floor(sat(t − Z) / I))`. No partial tokens can be spent. |
| TOK-04 | Credit ceiling | Discard credit older than one burst when spending, so idle time beyond a full bucket cannot pay for another burst immediately. |

### 3. Operations & state transitions

**Clamp the effective zero time before spending, then advance it by the intervals consumed.**

| Req ID | Operation | Formula and result |
|---|---|---|
| TOK-05 | Observe | Return `A(t, Z)`. Preserve `Z`. |
| TOK-06 | Acquire | Debug-check `c ≤ B`. Compute `Z_eff = max(Z, sat(t − sat(B × I)))` and `available = A(t, Z_eff)`. If `available < c`, return false and preserve `Z`. Otherwise commit `Z = sat(Z_eff + sat(c × I))` and return true. |
| TOK-07 | Release | Let `target = min(B, sat(A(t, Z) + c))`. Commit `Z = sat(t − sat(target × I))`. The balance after release at the same time is `min(target, floor(t / I))`. The zero-time floor can limit early refunds and the rewrite can discard a partial token interval. |
| TOK-08 | Reconfigure and reset | Reconfigure replaces `R`, `P`, `B`, and `I` while preserving `Z` and the base. Local reset sets the base to the supplied time and `Z = 0`. Shared reset retains the base and stores `Z = t`. |

For `I = 100 ns` and `B = 2`, a bucket idle through 1,000 ns can pay for exactly two units at that time.

| Step | `t` | Saved `Z` after step | Observable balance |
|---|---:|---:|---:|
| Build | 0 | 0 | 0 |
| Observe after a long idle period | 1,000 | 0 | 2 |
| Acquire two units | 1,000 | 1,000 | 0 |
| Try one more unit | 1,000 | 1,000 | 0 |
| Wait one interval | 1,100 | 1,000 | 1 |

### 4. Acceptance criteria (Gherkin)

**Check the first whole token, the post-idle ceiling, and the refund floor.**

```gherkin
Feature: Token accumulation and spending

  Scenario: A fresh bucket earns only whole tokens (TOK-01, TOK-02, TOK-03, TOK-05)
    Given a fresh bucket with 3 tokens per 10 nanoseconds and burst 2
    When balance is observed at elapsed times 0, 3, and 4 nanoseconds
    Then the respective balances are 0, 0, and 1

  Scenario: Idle time pays for one burst (TOK-04, TOK-06)
    Given a fresh bucket with interval 100 nanoseconds and burst 2
    When it acquires 2 units at elapsed time 1000 nanoseconds
    Then another unit at that time is denied
    And one unit at elapsed time 1100 nanoseconds is admitted

  Scenario: A refund cannot move zero time before the base (TOK-07)
    Given a fresh bucket with interval 100 nanoseconds and burst 2
    When 2 units are released at elapsed time 50 nanoseconds
    Then the balance at that time is 0
    And the balance at elapsed time 100 nanoseconds is 1
```

## Layer B: Rust target binding

**Rust exposes an observational balance query and an admission call that consumes capacity.**

### 1. Public signatures & attributes

**Use the constructor and receiver appropriate for whether one owner or several threads share the budget.**

The public paths are `nexus_rate::local::TokenBucket` and `nexus_rate::sync::TokenBucket`. Each module exports its own `TokenBucketBuilder`. [RATE-06](06-configuration-and-state-changes.md) defines the complete builder surface.

| Receiver | Public method declarations |
|---|---|
| Associated | `pub fn builder() -> TokenBucketBuilder` |
| Either variant | `pub fn available(&self, now: Instant) -> u64` |
| Local | `pub fn try_acquire(&mut self, cost: u64, now: Instant) -> bool`<br>`pub fn release(&mut self, cost: u64, now: Instant)`<br>`pub fn reset(&mut self, now: Instant)`<br>`pub fn reconfigure(&mut self, rate: u64, period: Duration, burst: u64) -> Result<(), ConfigError>` |
| Shared | `pub fn try_acquire(&self, cost: u64, now: Instant) -> bool`<br>`pub fn release(&self, cost: u64, now: Instant)`<br>`pub fn reset(&self, now: Instant)`<br>`pub fn reconfigure(&self, rate: u64, period: Duration, burst: u64) -> Result<(), ConfigError>` |

`builder`, `try_acquire`, and `available` carry `#[inline]` and `#[must_use]`. The mutation methods carry `#[inline]`. The local type implements `Clone` and `Debug`. The shared type implements `Debug`.

### 2. Memory & performance guarantees

**A token bucket stores five numeric fields and a clock base with no per-token storage.**

- **State.** Zero time, rate, period, burst, and interval are inline `u64` fields locally and `AtomicU64` fields in the shared implementation. The type has no fixed binary layout guarantee.
- **Check work.** A local check or balance query is `O(1)`. A shared acquisition or release does `O(1)` work per atomic attempt and can retry. A shared balance observation has no retry loop.
- **Arithmetic.** Balance calculation uses 64-bit integer division. The interval's ceiling division is done during setup. Admission, release, and observation allocate no heap memory and read no clock.

### 3. Compile-time vs. runtime boundary

**Rust enforces receiver access, while configuration and budget checks use runtime values.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| TOK-01, TOK-02 | Required settings and input range | Runtime setup | Builder returns `ConfigError` for missing or invalid settings. |
| TOK-03–TOK-07 | Available units and configured ceiling | Runtime operation | Integer arithmetic and saturating updates. Debug assertions flag `cost > burst` in acquisition. Without the assertion that cost is denied. |
| TOK-06–TOK-08 | State update access | Compile time and runtime | A mutable borrow governs the local type. An atomic compare-and-swap commits a shared acquisition or release. Shared reset stores zero time atomically. |
