---
spec_id: RATE-06
title: Configuration and state changes
crate: nexus-rate
status: Draft
version: 0.1.0
satisfies:
  - src/error.rs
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

# RATE-06 — Configuration and state changes

**Build validates a limiter's policy, reconfigure replaces settings without clearing history, and reset clears history without changing settings.**

## Layer A: Language-agnostic contract

**Configuration and state changes have distinct effects on the budget callers observe.**

### 1. Purpose & scope

**Use this contract when initializing a limiter or deliberately changing its settings or recorded state.**

Build creates a budget owned by one instance. Reconfigure changes that budget's settings during operation. Release gives capacity back according to the algorithm. Reset starts a new accounting history. A release has no request identifier, so callers track the business event that authorizes a refund.

### 2. Domain model & invariants

**Configuration stores the budget rules, while admission state records their use.**

#### 2.1 Definitions

**A builder collects configuration and distinguishes an omitted setting from one supplied with value zero.**

Let `M = 2^64 − 1`, `sat(x) = min(M, max(0, x))`, and `t = sat(now − base)` in nanoseconds. Each rate policy uses rate `R`, period `P` in nanoseconds, and burst `B`. A window uses window length `W` in nanoseconds, bucket count `N`, and limit `L`.

#### 2.2 Invariants

**Validate before writing policy fields or allocating the window buffer.**

| Req ID | Rule | Invariant |
|---|---|---|
| CFG-01 | Rate builders | Require rate and period. Require a burst setting for Token Bucket. GCRA defaults its extra burst to zero. When specified, zero burst is valid for both. |
| CFG-02 | Window builder | Require window length, bucket count, and limit. All three must be positive and `floor(W / N) ≥ 1`. |
| CFG-03 | Time ranges | A positive rate period or window must fit in unsigned 64-bit nanoseconds. The derived rate interval is `ceil(P / R)` with `R > 0`. A positive rate higher than the period's nanosecond count is valid and yields a one-nanosecond interval. |
| CFG-04 | Starting clock | An explicit base is used as supplied. If omitted, read the monotonic clock during construction. |
| CFG-05 | Invalid configurations | Distinguish missing fields from invalid values. An unsuccessful reconfiguration leaves both policy and accounting unchanged. |
| CFG-06 | Runtime policy change | Preserve the current accounting fields and base during reconfiguration. Preserve all policy settings during reset and release. |

### 3. Operations & state transitions

**Choose the operation based on whether you need to change settings, return capacity, or clear history.**

| Req ID | Operation | Transition and result |
|---|---|---|
| CFG-07 | Build GCRA | Validate the rate policy and initialize TAT `S = 0`. Compute `I = ceil(P / R)` and `T = sat(I × sat(B + 1))`. With the default extra burst of zero, one unit fits at the base clock reading. |
| CFG-08 | Build Token Bucket | Validate the rate policy and initialize zero time `Z = 0`. Compute `I = ceil(P / R)`. Balance is zero at the base. |
| CFG-09 | Build Sliding Window | Validate the dimensions and allocate `N` zero counters. Set running total, current index, and last bucket time to zero. |
| CFG-10 | Reconfigure | GCRA computes new `I` and `T`. Token Bucket replaces `R`, `P`, `B`, and `I`. Sliding Window changes only `L`. A new setting can change immediately available capacity without erasing recorded use. Shared variants publish settings field by field. |
| CFG-11 | Release | GCRA stores `max(t, sat(S − sat(cost × I)))`. Token Bucket sets `Z = sat(t − sat(min(B, sat(available + cost)) × I))` using the current balance. Sliding Window first advances the buckets to the supplied time, then subtracts up to the requested weight from the current bucket and running total. |
| CFG-12 | Reset | Local GCRA and Token Bucket set the base to the supplied time and set the relevant state timestamp to zero. Shared variants keep the original base and store `t`. Sliding Window resets its base, clears every counter, and zeros the running total, current index, and last bucket time. |

See the individual [GCRA](02-gcra-scheduling.md), [Token Bucket](03-token-accumulation-and-spending.md), and [Sliding Window](04-bucketed-window-accounting.md) contracts for acquisition and the balance formulas. See [RATE-05](05-shared-atomic-admission.md) for coordinated shared cutovers.

### 4. Acceptance criteria (Gherkin)

**Verify builder defaults, validation, preservation of accounting, and the state seen immediately after reset.**

```gherkin
Feature: Configuration and state changes

  Scenario: Distinguish an omitted burst from zero (CFG-01, CFG-05)
    Given builders with a valid rate and period
    When GCRA is built without setting burst
    And Token Bucket is built without setting burst
    Then GCRA is created with extra burst 0
    And Token Bucket returns a missing burst error
    And Token Bucket accepts an explicitly supplied burst of 0

  Scenario: Reject a reconfiguration without changing the policy or history (CFG-05, CFG-10)
    Given a GCRA with a 100 nanosecond interval and zero extra burst
    And GCRA acquired 1 unit at elapsed time 0
    When reconfiguration supplies a rate of 0
    Then it returns an invalid rate error
    And another unit is denied at elapsed time 0
    And one unit is admitted at elapsed time 100 nanoseconds

  Scenario: Reset produces the algorithm's fresh budget (CFG-06, CFG-12)
    Given a used GCRA, a token bucket, and a sliding window
    When each is reset at the same timestamp
    Then GCRA has its configured immediate capacity
    And the token bucket has 0 tokens at that timestamp
    And the sliding window has a count of 0
```

## Layer B: Rust target binding

**Rust exports three builder shapes and one error type for validation failures.**

### 1. Public signatures & attributes

**Builder setters take ownership of the builder and return it for chaining, while build consumes it and returns the configured limiter or an error.**

| Public type under `nexus_rate` | Public method declarations |
|---|---|
| `local::Gcra`, `sync::Gcra` | `pub fn builder() -> GcraBuilder` |
| `local::TokenBucket`, `sync::TokenBucket` | `pub fn builder() -> TokenBucketBuilder` |
| `local::SlidingWindow` | `pub fn builder() -> SlidingWindowBuilder` |
| `{local,sync}::GcraBuilder` | `pub fn rate(self, n: u64) -> Self`<br>`pub fn period(self, duration: Duration) -> Self`<br>`pub fn burst(self, n: u64) -> Self`<br>`pub fn now(self, now: Instant) -> Self`<br>`pub fn build(self) -> Result<Gcra, ConfigError>` |
| `{local,sync}::TokenBucketBuilder` | `pub fn rate(self, tokens_per_period: u64) -> Self`<br>`pub fn period(self, duration: Duration) -> Self`<br>`pub fn burst(self, max_tokens: u64) -> Self`<br>`pub fn now(self, now: Instant) -> Self`<br>`pub fn build(self) -> Result<TokenBucket, ConfigError>` |
| `local::SlidingWindowBuilder` | `pub fn window(self, duration: Duration) -> Self`<br>`pub fn sub_windows(self, n: usize) -> Self`<br>`pub fn limit(self, max_count: u64) -> Self`<br>`pub fn now(self, now: Instant) -> Self`<br>`pub fn build(self) -> Result<SlidingWindow, ConfigError>` |
| `local::{Gcra, TokenBucket}` | `pub fn reconfigure(&mut self, rate: u64, period: Duration, burst: u64) -> Result<(), ConfigError>`<br>`pub fn release(&mut self, cost: u64, now: Instant)`<br>`pub fn reset(&mut self, now: Instant)` |
| `sync::{Gcra, TokenBucket}` | `pub fn reconfigure(&self, rate: u64, period: Duration, burst: u64) -> Result<(), ConfigError>`<br>`pub fn release(&self, cost: u64, now: Instant)`<br>`pub fn reset(&self, now: Instant)` |
| `local::SlidingWindow` | `pub fn reconfigure(&mut self, new_limit: u64) -> Result<(), ConfigError>`<br>`pub fn release(&mut self, cost: u64, now: Instant)`<br>`pub fn reset(&mut self, now: Instant)` |

A setter replaces any previous value for that field. All builders implement `Debug` and `Clone`. The methods in the table carry `#[inline]`. Builder constructors and setters additionally carry `#[must_use]`. `Instant` and `Duration` are from `std::time`.

The public `nexus_rate::ConfigError` enum has variants `Missing(&'static str)` and `Invalid(&'static str)`. It implements `Debug`, `Clone`, `PartialEq`, `Eq`, `Display`, and `std::error::Error`. Its display text is `configuration error: {field} must be set` for missing fields and `configuration error: {message}` for invalid values.

### 2. Memory & performance guarantees

**Builders validate in constant work, with window allocation and initialization proportional to the number of buckets.**

- **Rate limiter setup.** GCRA and Token Bucket build and reconfigure in `O(1)) work with no heap allocation. Both compute the interval once per successful setup.
- **Window setup.** Building allocates and zeroes one counter buffer with `8 × N` bytes of payload. An allocation failure follows the platform's allocator behavior rather than returning a `ConfigError`.
- **State changes.** Local rate limiter release and reset, shared reset, and window reconfiguration take `O(1)` work. A shared release can retry. Window release can clear up to `N` buckets. Window reset explicitly zeros `N` counters. These operations use existing storage.
- **Error storage.** Error variants carry a static string reference. Constructing a `ConfigError` does not allocate.

### 3. Compile-time vs. runtime boundary

**Types constrain field representations, and runtime validation reports the first configuration failure in a defined order.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| CFG-01–CFG-03 | Field types | Compile time | Setters accept `u64` for weight settings, `usize` for bucket count, and `Duration` for lengths. |
| CFG-01, CFG-05 | GCRA build | Runtime | Check missing `rate`, missing `period`, period overflow, zero rate, then zero period. |
| CFG-01, CFG-05 | Token Bucket build | Runtime | Check missing `rate`, missing `period`, period overflow, missing `burst`, zero rate, then zero period. |
| CFG-02, CFG-05 | Sliding Window build | Runtime | Check missing `window`, window overflow, missing `sub_windows`, missing `limit`, zero window, zero bucket count, zero limit, then zero bucket width. |
| CFG-03, CFG-10 | Rate reconfiguration | Runtime | Local and shared GCRA and local Token Bucket check zero rate, period overflow, then zero period. Shared Token Bucket checks period overflow, zero rate, then zero period. |
| CFG-02, CFG-10 | Window reconfiguration | Runtime | Reject zero new limit. |
| CFG-04, CFG-06, CFG-11, CFG-12 | Base and state changes | Runtime | Use the supplied base or the clock default. Apply the appropriate reset or release transition without reconstructing the limiter. |

| Invalid condition | Exact `Invalid` payload |
|---|---|
| Period exceeds `u64::MAX` nanoseconds | `period duration overflows u64 nanoseconds` |
| Rate zero | `rate must be > 0` |
| Period zero | `period must be > 0` |
| Window exceeds `u64::MAX` nanoseconds | `window duration overflows u64 nanoseconds` |
| Window zero | `window must be > 0` |
| Bucket count zero | `sub_windows must be > 0` |
| Limit zero | `limit must be > 0` |
| Width rounds down to zero | `window / sub_windows must be > 0` |
