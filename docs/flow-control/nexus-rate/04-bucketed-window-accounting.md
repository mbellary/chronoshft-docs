---
spec_id: RATE-04
title: Bucketed window accounting
crate: nexus-rate
status: Draft
version: 0.1.0
satisfies:
  - src/local/sliding_window.rs
verified_by:
  - src/local/sliding_window.rs
  - tests/scenarios.rs
  - benches/perf_rate.rs
---

# RATE-04 — Bucketed window accounting

**Sliding Window groups weight into a fixed number of time buckets and removes each bucket's full count when it expires.**

## Layer A: Language-agnostic contract

**A bucketed window trades exact event expiration for fixed storage and a running total.**

### 1. Purpose & scope

**Use this limiter when the policy caps weight across recent buckets and accepts bucket-level expiration.**

A one-second window with four buckets groups events into 250 ms slices. An event charged at 200 ms expires with its whole slice at 1,000 ms. For a policy that requires each event to last exactly one second, use per-event timestamps. This limiter has one mutable owner.

### 2. Domain model & invariants

**The bucket counters add up to the running total and are reused in a ring.**

#### 2.1 Definitions

**The current bucket is the slot that receives admitted weight at the last tracked time.**

Let `M = 2^64 − 1` and `sat(x) = min(M, max(0, x))`. Let `W` be window length in nanoseconds, `N` be the bucket count, `L` be the limit, `D = floor(W / N)` be bucket width, and `t = sat(now − base)` in nanoseconds. State contains an array `A[0..N)` of unsigned 64-bit counters, current index `i`, running total `S`, and last tracked bucket start `p`.

#### 2.2 Invariants

**All counters begin at zero, and the last tracked bucket advances only on timed mutations.**

| Req ID | Rule | Invariant |
|---|---|---|
| WIN-01 | Dimensions | Require `1 ≤ W ≤ M`, `N ≥ 1`, `L ≥ 1`, and `D ≥ 1`. The effective window is `N × D` ns. The remainder of `W / N` is omitted. |
| WIN-02 | Initial state | Set all `A[j] = 0`, and `i = S = p = 0`. The configured limit and counters use 64 bits. The bucket count and index use the platform's unsigned pointer width. |
| WIN-03 | Running count | `S = sum(A)`. Lowering the limit can leave `S > L`. Remaining capacity is then zero until expiry, release, or a higher limit makes capacity available. |
| WIN-04 | Bucket boundaries | A timed call exactly at a bucket boundary processes the expiration before charging into the new bucket. Elapsed time earlier than `p` advances zero buckets. |

### 3. Operations & state transitions

**Expire old buckets before changing the count, and use the running total for admission.**

| Req ID | Operation | Transition and result |
|---|---|---|
| WIN-05 | Advance | Compute `q = floor(sat(t − p) / D)` and convert it to the unsigned index width by keeping the low bits. If the converted `q = 0`, preserve state. Otherwise repeat `min(q, N)` times: advance `i = (i + 1) mod N`, subtract `A[i]` from `S` with saturation, and clear `A[i]`. Set `p = sat(p + sat(q × D))` using the converted `q`. |
| WIN-06 | Acquire | Debug-check `cost ≤ L`, then advance to `t`. If `cost ≤ sat(L − S)`, add it to `A[i]` and `S` and return true. Otherwise return false and retain the state after expiration. |
| WIN-07 | Release | Advance to `t`. Set `delta = min(cost, A[i])`, then subtract `delta` from `A[i]` and `S`. A release affects the current bucket even if the caller acquired elsewhere. |
| WIN-08 | Observe | Return `S` for count and `sat(L − S)` for remaining. The query takes no time input and leaves the current bucket unchanged. |
| WIN-09 | Reconfigure or reset | Reconfigure changes only `L` and requires a positive new limit. Reset clears every counter, sets `i = S = p = 0`, and replaces the base. It retains the configured dimensions and limit. |

When `q ≥ N`, clearing one full turn returns `i` to its previous slot and empties every counter. The physical slot labels may shift relative to a clock-aligned ring, which is safe because all previous bucket counts have expired.

| Event in a four-bucket, 1,000 ms window with limit 2 | Current counts by physical slot | Total |
|---|---|---:|
| Admit weight 2 at 200 ms | `[2, 0, 0, 0]` | 2 |
| Deny weight 1 at 999 ms | `[2, 0, 0, 0]` | 2 |
| Admit weight 1 at 1,000 ms | `[1, 0, 0, 0]` | 1 |

### 4. Acceptance criteria (Gherkin)

**Test time boundaries, refund locality, and observation after a limit change.**

```gherkin
Feature: Bucketed window accounting

  Scenario: Expire the first bucket at the window boundary (WIN-04, WIN-05, WIN-06)
    Given a 1000 millisecond window with 4 buckets and limit 2
    When it acquires 2 units at elapsed time 200 milliseconds
    Then an acquisition of 1 unit at 999 milliseconds is denied
    And an acquisition of 1 unit at 1000 milliseconds is accepted
    And the count is 1

  Scenario: Release applies only to the current bucket (WIN-07)
    Given a 100 nanosecond window with 2 buckets and limit 5
    And it acquired 2 units at elapsed time 0
    When 2 units are released at elapsed time 50 nanoseconds
    Then the count remains 2

  Scenario: Lower a limit without erasing counts (WIN-03, WIN-08, WIN-09)
    Given a window with limit 5 and current count 4
    When the limit is changed to 2
    Then the count is 4
    And the remaining capacity is 0
```

## Layer B: Rust target binding

**The Rust window type owns one vector of counters and exposes mutations through a mutable borrow.**

### 1. Public signatures & attributes

**Use `nexus_rate::local::SlidingWindow` and its builder for one owner.**

| Receiver | Public method declarations |
|---|---|
| Associated | `pub fn builder() -> SlidingWindowBuilder` |
| Exclusive | `pub fn try_acquire(&mut self, cost: u64, now: Instant) -> bool`<br>`pub fn release(&mut self, cost: u64, now: Instant)`<br>`pub fn reconfigure(&mut self, new_limit: u64) -> Result<(), ConfigError>`<br>`pub fn reset(&mut self, now: Instant)` |
| Shared borrow of the local value | `pub fn count(&self) -> u64`<br>`pub fn remaining(&self) -> u64` |

`builder`, `try_acquire`, `count`, and `remaining` carry `#[inline]` and `#[must_use]`. The mutation methods carry `#[inline]`. The type implements `Debug` and `Clone`. Cloning copies the current counts into independent storage. See [RATE-06](06-configuration-and-state-changes.md) for builder signatures and errors.

### 2. Memory & performance guarantees

**Pay for the bucket array at construction and budget for clearing up to the full array on one timed call.**

- **Allocation.** Allocate one `Vec<u64>` holding `N` counters, with `8 × N` bytes of counter payload. Inline size also includes the vector descriptor, base, counters and indices. There is no fixed binary layout guarantee.
- **Runtime work.** A timed acquire or release takes `O(1 + min(q, N))` work using the effective bucket advance `q`. Getters and reconfiguration take `O(1)`. Reset clears all `N` slots in `O(N)`. None of these operations allocates.
- **Sizing.** Construction and cloning use `O(N)` work and storage. Budget heap capacity and initialization time for the chosen bucket count.

### 3. Compile-time vs. runtime boundary

**Rust checks the owner borrow and integer types, while window dimensions and capacity are checked at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| WIN-01, WIN-02 | Required fields and positive dimensions | Runtime setup | Builder checks settings before allocating the counter vector. |
| WIN-05 | Bucket advance width | Runtime | Rust's `as usize` retains the low bits on narrower platforms. For exact untruncated advancement on such a target, keep `floor(sat(t − p) / D)` within `usize::MAX`. |
| WIN-06, WIN-07 | Borrow and capacity | Compile time and runtime | `&mut self` grants exclusive access. An acquisition above the configured limit trips `debug_assert!`, or returns false after expiration when assertions are disabled. |
| WIN-09 | New limit validity | Runtime | `try`-style configuration result via `reconfigure` with zero rejected before mutation. |
