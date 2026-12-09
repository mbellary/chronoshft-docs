# nexus-rate overview

**`nexus-rate` lets an application decide whether a request fits its time-based budget before doing the work.**

## 1. What the crate does

**A rate limiter spends part of a budget each time it admits a request.**

An order gateway might charge one unit for a cancellation and two for a new order. That charge is the request's *weight*, passed as `cost`. Before sending a new order, the gateway calls `try_acquire(2, now)`. A return value of `true` admits the order and charges two units. A return value of `false` denies the order without charging it. The gateway decides whether to reject the order or schedule a retry.

The caller supplies `now` as a Rust `Instant`, a reading from a clock for measuring elapsed time. Configure periods and windows with `Duration`, a length of time. The admission check uses the supplied timestamp. If a builder receives no starting timestamp, it reads `Instant::now()` during construction.

## 2. When to use the crate

**Choose the limiter that matches how your budget earns or frees capacity.**

| Policy | Limiter | How capacity becomes available |
|---|---|---|
| Pace weighted requests while allowing short bursts | `local::Gcra` or `sync::Gcra` | The Generic Cell Rate Algorithm (GCRA) moves a stored schedule forward for each admitted request. Time passing creates room in that schedule. With ordinary configuration values, `burst(2)` allows three units at one instant from a fresh limiter. |
| Spend credits and report the balance | `local::TokenBucket` or `sync::TokenBucket` | A token is one credit. The bucket starts empty, earns whole tokens as time passes, and holds at most `burst` tokens. |
| Cap the total weight counted across recent time buckets | `local::SlidingWindow` | Requests share counters for fixed time slices called buckets. Each expired bucket frees all its weight at once. |

- **Use a queue or scheduler** when denied work must wait and run later. The caller supplies storage, wakeups, and retry policy.
- **Use a quota coordinator** when workers in separate processes or hosts must spend one budget. One limiter instance tracks the budget in its own process.
- **Use a per-event window** when the policy requires each event to expire exactly one full window after its arrival. With four 250 ms buckets in a 1 s window, an event at 200 ms in the first bucket ages out at 1,000 ms, when it is 800 ms old.

## 3. Where to use the crate

**Place the check immediately before the action that consumes the budget, after validating the request and determining its weight.**

```text
[Validated order] -> [Assign weight] -> [Check session limiter]
                                        | true  -> [Send order]
                                        | false -> [Reject or schedule retry]
```

On the inbound side, apply the same check before dispatching expensive work, after identifying whose budget to charge.

| Budget owner | API | Thread boundary |
|---|---|---|
| One event loop or worker owns the budget | `local`, with `&mut self` for admission | Keep the limiter with the owner. Use one instance per independent quota, such as an exchange session. |
| Multiple threads in one process spend one budget | `sync`, with `&self` for admission | Share the same GCRA or Token Bucket instance. Give workers a shared reference or use `Arc`, Rust's shared ownership pointer. |

## 4. Why to use the crate

**Admission checks allocate no heap memory, and the amount of work depends on bucket expiration or thread contention.**

| Variant | Storage | Admission work |
|---|---|---|
| Local GCRA | Inline timestamp and configuration fields | `O(1)`, meaning a fixed number of operations independent of request history. |
| Local Token Bucket | Inline timestamp and configuration fields | `O(1)`. Calculates available whole tokens from elapsed time and spends them on admission. |
| Local Sliding Window | Inline state plus one heap buffer with `N` 64-bit counters, or `8 × N` bytes of counter payload | `O(1)` while staying in the current bucket. When time advances across `k` buckets, the call clears up to `min(k, N)` counters. Worst case `O(N)`. |
| Shared GCRA and Token Bucket | Inline state with 64-bit atomic fields | `O(1)` work per attempt. An atomic compare-and-swap updates the state only if it still matches the value read. The call can retry, with no fixed retry bound per call. |

Build the Sliding Window before entering the request loop so its buffer is allocated in advance. A 60-bucket window uses 480 bytes for counters, plus the limiter's inline state and any allocator overhead. On a multicore gateway, an atomic update can move the cache line holding the shared state between cores. Measure admission latency with the expected number of workers spending the same budget.

The repository benchmark reports median successful checks of 12–15 CPU cycles for the local variants and 24–29 for the shared variants on an Intel Core Ultra 7 165U. These are pinned-core measurements that include constructing the supplied timestamp. Measure long-idle window expiration and shared-budget contention against your own latency budget. [Pinned benchmark results and setup](https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-rate/BENCHMARKS.md)

## 5. How to use the crate

**Build the limiter once, pass the operation's weight and current time on each attempt, and act on the admission result.**

Each example is a complete `main.rs` for a Rust project that depends on `nexus-rate`. The inspected crate uses Rust's standard library and defines no Cargo features.

### Admit a weighted order

**With GCRA configured for 10 units per second and three units of immediate capacity, a second two-unit order must wait 100 ms.**

```rust
use nexus_rate::local::Gcra;
use std::time::{Duration, Instant};

fn main() -> Result<(), nexus_rate::ConfigError> {
    let start = Instant::now();
    let mut limiter = Gcra::builder()
        .rate(10)
        .period(Duration::from_secs(1))
        .burst(2)
        .now(start)
        .build()?;

    let cost = 2;
    assert!(limiter.try_acquire(cost, start));
    assert!(!limiter.try_acquire(cost, start));

    let wait = limiter.time_until_allowed(cost, start);
    assert_eq!(wait, Duration::from_millis(100));
    assert!(limiter.try_acquire(cost, start + wait));
    Ok(())
}
```

Each unit adds 100 ms to the schedule. The first order adds 200 ms. The second would bring the schedule 400 ms ahead of the clock, past the 300 ms allowance. After 100 ms passes, the same proposed schedule fits. In production, retry using the actual timestamp at the next attempt.

### Share one budget between workers

**Two workers competing for the first token can admit only one request at that timestamp.**

```rust
use nexus_rate::sync::TokenBucket;
use std::thread;
use std::time::{Duration, Instant};

fn main() -> Result<(), nexus_rate::ConfigError> {
    let start = Instant::now();
    let limiter = TokenBucket::builder()
        .rate(10)
        .period(Duration::from_secs(1))
        .burst(2)
        .now(start)
        .build()?;

    assert_eq!(limiter.available(start), 0);
    let first_token = start + Duration::from_millis(100);
    let admitted = thread::scope(|scope| {
        let first = scope.spawn(|| limiter.try_acquire(1, first_token));
        let second = scope.spawn(|| limiter.try_acquire(1, first_token));
        u8::from(first.join().unwrap()) + u8::from(second.join().unwrap())
    });

    assert_eq!(admitted, 1);
    assert_eq!(limiter.available(first_token), 0);
    Ok(())
}
```

The first successful update spends the token for both workers. A call to `available` gives an observation at the supplied time. Always call `try_acquire` to spend capacity.

### Watch a window bucket expire

**A request at 200 ms counts until its bucket expires at the 1,000 ms boundary.**

```rust
use nexus_rate::local::SlidingWindow;
use std::time::{Duration, Instant};

fn main() -> Result<(), nexus_rate::ConfigError> {
    let start = Instant::now();
    let mut limiter = SlidingWindow::builder()
        .window(Duration::from_secs(1))
        .sub_windows(4)
        .limit(2)
        .now(start)
        .build()?;

    assert!(limiter.try_acquire(2, start + Duration::from_millis(200)));
    assert!(!limiter.try_acquire(1, start + Duration::from_millis(999)));
    assert!(limiter.try_acquire(1, start + Duration::from_millis(1_000)));
    assert_eq!(limiter.count(), 1);
    assert_eq!(limiter.remaining(), 1);
    Ok(())
}
```

### API quick reference

**Read queries as observations and use mutation methods to spend, restore, or reset capacity.**

| Need | API | Boundary |
|---|---|---|
| Configure a rate | `Gcra::builder()` or `TokenBucket::builder()` | Set `rate` and `period`. GCRA's extra `burst` defaults to zero. Token Bucket requires `burst` to be supplied as its credit ceiling. |
| Configure a window | `SlidingWindow::builder()` | Set `window`, `sub_windows`, and `limit`. Divide the window's nanoseconds by the bucket count to get each bucket's width. Any remainder is discarded. |
| Check and charge weight | `try_acquire(cost, now)` | Keep each request within the configured capacity. Oversized requests can panic in builds with debug assertions enabled. |
| Inspect capacity | GCRA `time_until_allowed`, Token Bucket `available`, Sliding Window `count` and `remaining` | Sliding Window queries report the last tracked bucket state. Timed mutations advance the window. A shared observation can change before the next check. |
| Change limits | `reconfigure(...)` | GCRA and Token Bucket change rate, period, and burst. Sliding Window changes only the limit. Shared rate settings are written separately, so coordinate a pause in admissions if readers must see the new settings together. |
| Restore or clear state | `release(cost, now)` or `reset(now)` | Release rules depend on the algorithm. Sliding Window credits the current bucket only. Reset returns GCRA to immediate capacity, Token Bucket to an empty bucket, and Sliding Window to a zero count. |
| Handle invalid setup | `ConfigError::Missing` and `ConfigError::Invalid` | Handle missing builder fields and values rejected by construction or reconfiguration. |

## 6. Capabilities and contracts

**Six capabilities describe the behavior callers rely on when configuring and spending a budget.**

| ID | Capability | Contract boundary |
|---|---|---|
| RATE-01 | [Weighted admission and time](01-weighted-admission-and-time.md) | Caller supplies weight and time. A successful acquisition charges weight. A denial adds no weight, although a window can expire old buckets during the check. |
| RATE-02 | [GCRA scheduling](02-gcra-scheduling.md) | A weighted request advances the schedule by its weight times the configured interval. The gap between that proposed schedule and the current time determines admission and the retry estimate. |
| RATE-03 | [Token accumulation and spending](03-token-accumulation-and-spending.md) | Elapsed time earns whole tokens up to the configured ceiling. Acquisition consumes tokens and `available` reports the balance. |
| RATE-04 | [Bucketed window accounting](04-bucketed-window-accounting.md) | Weighted requests enter the current bucket. Expiring a bucket removes its entire count from the running total. |
| RATE-05 | [Shared atomic admission](05-shared-atomic-admission.md) | Threads spend one GCRA or Token Bucket state through atomic updates. An update can retry when threads compete. |
| RATE-06 | [Configuration and state changes](06-configuration-and-state-changes.md) | Builders validate input. Reconfiguration changes policy fields, release returns capacity according to algorithm rules, and reset clears admission history. |

## 7. Use cases

**Each use case identifies whose budget is charged and what the application does after a denial.**

| ID | Case | Budget and action |
|---|---|---|
| UC-01 | Outbound orders per exchange session | The session loop owns a `local::Gcra`. Charge each operation its assigned weight before sending. On denial, reject it or use the reported delay to schedule a retry. |
| UC-02 | One quota across gateway threads | Share a `sync::TokenBucket` across threads in one process. Check just before dispatch. On denial, reject or defer work using the gateway's policy. |
| UC-03 | Per-second pace plus a per-minute quota | The owner checks local GCRA and then a local Sliding Window with a 60 s window. Send only when both checks pass. If GCRA accepts and the window denies, GCRA has already charged the attempt. Use this behavior for attempt-based accounting. A policy that charges only jointly admitted requests needs coordinated accounting. |

## 8. Source-to-capability traceability matrix

**The Nexus checkout at revision `5135dde0` defines the public API and the verification targets listed below.**

Paths are relative to the `nexus-rate` crate.

| Source | Capability IDs | Verification targets |
|---|---|---|
| `Cargo.toml`, `src/lib.rs`, `src/local/mod.rs`, `src/sync/mod.rs` | RATE-01 through RATE-06 | Public imports, crate features, and available variants |
| `src/local/gcra.rs` | RATE-01, RATE-02, RATE-06 | Module unit tests, weighted admission and reconfiguration scenarios, local GCRA benchmarks |
| `src/local/token_bucket.rs` | RATE-01, RATE-03, RATE-06 | Module unit tests, token consumption and large timestamp scenarios, local Token Bucket benchmarks |
| `src/local/sliding_window.rs` | RATE-01, RATE-04, RATE-06 | Module unit tests, rolling quota and limit validation scenarios, Sliding Window benchmarks |
| `src/sync/gcra.rs`, `src/sync/token_bucket.rs` | RATE-01, RATE-02, RATE-03, RATE-05, RATE-06 | Module unit tests and shared GCRA and Token Bucket benchmarks |
| `src/error.rs` | RATE-06 | Builder and reconfiguration error assertions |
| `tests/scenarios.rs` | RATE-01, RATE-02, RATE-03, RATE-04, RATE-06 | Weighted and composed admission, elapsed time, oversize requests, and invalid reconfiguration |
| `benches/perf_rate.rs` | RATE-01 through RATE-05 | Admission and denial cycle measurements for the five public limiter types |

[Nexus source at revision 5135dde0](https://github.com/mbellary/nexus/tree/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-rate)

## 9. Use case-to-capability matrix

**Use the capability IDs to trace the admission behavior each workload depends on.**

| Use case | Capability IDs | Behavior the workload relies on |
|---|---|---|
| UC-01 Outbound orders per exchange session | RATE-01, RATE-02, RATE-06 | Charge weighted operations, pace bursts, estimate retry times, and configure limits per session. |
| UC-02 One quota across gateway threads | RATE-01, RATE-03, RATE-05, RATE-06 | Earn credits with elapsed time and spend them through one shared atomic state. |
| UC-03 Per-second pace plus a per-minute quota | RATE-01, RATE-02, RATE-04, RATE-06 | Apply weighted pacing and bucketed quota checks at the same timestamp, with a defined charge policy when the second check denies. |
