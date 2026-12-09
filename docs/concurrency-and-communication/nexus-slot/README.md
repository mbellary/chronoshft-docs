# nexus-slot overview

**`nexus-slot` lets one thread publish the latest snapshot for one or more readers that can skip intermediate updates.**

## 1. What the crate does

**A slot holds one shared value, and every write replaces the previous value even if a reader has yet to see it.**

A market-data thread assembles complete quotes. Each quote contains the current bid and ask. The strategy thread checks the slot only after the market-data thread has published three quotes.

| Action | Quote in the slot | What the strategy sees |
|---|---|---|
| Create the slot and check it | Empty | `None` |
| Publish A at bid 100 and ask 101 | A | The strategy is doing other work. |
| Publish B at bid 101 and ask 102 | B | A has been replaced. |
| Publish C at bid 102 and ask 103 | C | B has been replaced. |
| Check the slot | C | `Some(C)` |
| Check again before another write | C | `None` because this reader already saw C. |

Replacing several pending updates with the newest one is called *conflation*. Reading marks the current publication as seen for that reader. The data stays in the slot so other readers can still get it. A later write counts as a new publication even when the payload bytes are identical.

## 2. When to use the crate

**Use a slot when every update is a complete state and a later state can safely replace any earlier one.**

| Requirement | Primitive |
|---|---|
| One writer publishes replaceable snapshots, and readers decide when to check. | Use `nexus-slot`. |
| Each accepted event needs individual, ordered handling, and the application controls polling. | Use a bounded queue and choose a policy for a full buffer. [nexus-queue overview](../nexus-queue/README.md) |
| One sender and one receiver need ordered handoff with sleeping waits and wakeups. | Use a bounded channel. [nexus-channel overview](../nexus-channel/README.md) |

- **Event deltas.** Route fills, ledger entries, or increments through a transport that preserves each event. Missing one delta changes the final state.
- **Writer ownership.** Designate one publishing thread per slot. Route updates from multiple writers through a handoff to that thread.
- **Thread boundary.** Use the slot between threads in one process. Use an interprocess transport when readers run in another process.

## 3. Where to use the crate

**Place the slot after the publisher has assembled a complete snapshot and before reader threads make decisions from it.**

```text
Market-data thread                  Shared state                Reader threads
[Decode and build quote] -- write -> [One complete quote] --+--> [Strategy]
                                                           +--> [Display]
```

| Readers | Constructor | What each reader owns |
|---|---|---|
| One | `spsc::slot` for single-producer, single-consumer (SPSC) | Its reader handle and last-seen version. |
| Several | `spmc::shared_slot` for single-producer, multiple-consumer (SPMC) | A cloned `SharedReader` handle and its own last-seen version. |

Create the slot at startup and move each endpoint, the handle for its side of the exchange, to its owning thread. In Rust, the payload must implement `Send` for the endpoints to cross threads. Choose a polling cadence that fits the reader's freshness budget.

## 4. Why to use the crate

**The writer reuses one allocation and publishes without waiting for readers, while a reader may have to retry if a write overlaps its copy.**

Both variants use a *sequence lock*, a way to check a copy against a shared counter. A write marks the counter odd, copies the value, then marks the counter even. A reader checks for a new even counter, copies the payload, and checks the counter again. If it changed, the reader discards the copy and retries. This lets the reader detect a *torn read*, a copy containing parts of two different writes.

| Operation | Work and memory |
|---|---|
| Construct the slot | Allocate one shared block for one payload and its metadata. |
| Clone a shared reader | Copy its last-seen counter and increment the shared reference count. This adds one handle and no payload allocation. |
| Check for an update | `has_update()` loads the sequence counter and returns without copying the payload. |
| Publish or copy a snapshot | Each copy takes `O(size_of::<T>())` work, using atomic machine words when the payload alignment permits and bytes otherwise. Writes and reads reuse the shared allocation. |
| Read during publication | A reader can spin, repeatedly checking or retrying without going to sleep. The API gives no fixed retry limit. |

- **Cache traffic.** A cache line is a block of memory the CPU moves as a unit. The writer and readers share the sequence counter and payload, so measuring a small payload on one pair of cores gives little information about a larger payload with several readers.
- **Platform.** The crate uses Rust's standard library (`std`). Treat the shared Rust layout as internal and measure the polling and copy costs on the deployment hardware.
- **Benchmark scope.** The upstream README reports a median of 159 cycles for SPSC on an Intel Core Ultra 7 155H with threads pinned to physical cores and turbo disabled. The latency harness uses a 64-byte message and estimates one-way latency by halving a round trip. The result measures that workload. [Upstream README][crate-readme] · [Latency harness][latency-bench]

## 5. How to use the crate

**Start with a built-in payload such as `u64` or `[u64; 2]`, then choose the constructor by reader count.**

Add the pinned dependency to a Cargo binary project's `Cargo.toml`. Put either example in `src/main.rs` and run `cargo run`.

```toml
[dependencies]
nexus-slot = { git = "https://github.com/mbellary/nexus.git", rev = "5135dde04ff0e7396423cb3a57be3e6c4e421dbc" }
```

### Read the latest quote on one reader

**`read_versioned` returns the latest unread snapshot and a counter that can reveal skipped writes between observed versions.**

```rust
use nexus_slot::spsc;

fn main() {
    let (mut writer, mut reader) = spsc::slot::<[u64; 2]>();
    assert_eq!(reader.read(), None);

    writer.write([100, 101]);
    let (_, first_version) = reader.read_versioned().unwrap();

    writer.write([101, 102]);
    writer.write([102, 103]);

    assert!(reader.has_update());
    let (quote, latest_version) = reader.read_versioned().unwrap();
    assert_eq!(quote, [102, 103]);
    assert_eq!(latest_version - first_version - 1, 1);
    assert_eq!(reader.read(), None);
}
```

The subtraction counts skipped writes between two reads before the counter wraps. The returned `u64` comes from a machine-sized counter, so wraparound arrives sooner on 32-bit targets. At wraparound, the internal zero sequence is treated as no update. Use an application-defined sequence if a reader needs continuity tracking across that boundary or across restarts.

### Give two readers independent progress

**A cloned reader starts at its parent's last-seen position and advances independently from then on.**

```rust
use nexus_slot::spmc;

fn main() {
    let (mut writer, mut strategy) = spmc::shared_slot::<u64>();
    let mut display = strategy.clone();

    writer.write(42);
    assert_eq!(strategy.read(), Some(42));
    assert_eq!(display.read(), Some(42));

    let mut late_reader = strategy.clone();
    assert_eq!(late_reader.read(), None);

    writer.write(43);
    drop(writer);

    assert!(display.is_disconnected());
    assert_eq!(display.read(), Some(43));
    assert_eq!(display.read(), None);
}
```

### API quick reference

**`None` means the read found no new snapshot for that reader, while `is_disconnected()` checks whether the peer is gone.**

| Need | API | Behavior |
|---|---|---|
| Publish a complete snapshot | `write(value)` | Replaces the stored value. The writer has no full-buffer outcome and may still write after readers are gone. |
| Read the latest unread snapshot | `read()` | Returns `Some(value)` or `None`. A successful read marks that publication seen for this reader. |
| Track skipped publications | `read_versioned()` | Returns `Some((value, version))` or `None`. It advances the same reader position as `read()`. |
| Check without advancing the reader | `has_update()` | Reports whether the observed counter is stable and new to this reader. Treat the answer as a momentary observation during concurrent publication. |
| Check for endpoint shutdown | `is_disconnected()` | On a reader, reports writer drop. On a writer, reports that all readers are gone. A reader can still have a final unread snapshot. |

`Pod` stands for *plain old data*. Every possible byte pattern must be valid for the type, and every byte must be part of the value, with no padding gaps. Slot construction also requires that the type needs no destructor. Built-in integers, floats, and arrays of `Pod` elements already qualify. `bool`, `char`, and padded structs fail the payload rules. For a custom type, verify its layout and validity before writing an `unsafe impl Pod`. `Copy` and `#[repr(C)]` alone cannot establish the contract. [Payload source][payload-source]

## 6. Capabilities and contracts

**The contracts describe which values fit, how publication and reading work, and what happens when an endpoint goes away.**

The specifications describe `nexus-slot` 1.1.2 at the source revision pinned in the [example setup](#5-how-to-use-the-crate).

| ID | Capability | Contract summary |
|---|---|---|
| SLT-01 | [Construction and payload eligibility](01-construction-and-payload-eligibility.md) | Create one writer and one reader over a single initially empty payload cell. Require `Pod` and reject types that need a destructor. |
| SLT-02 | [Publication and overwrite](02-publication-and-overwrite.md) | Publish one complete replacement. Intermediate publications can be overwritten before a reader sees them. |
| SLT-03 | [Reader topology and consumption](03-reader-topology-and-consumption.md) | Provide one reader for SPSC and clonable readers for SPMC. Read a consistent unseen snapshot and track progress independently per reader handle. |
| SLT-04 | [Update checks and version tracking](04-update-checks-and-version-tracking.md) | Query for a new stable publication without advancing progress, or read the value and its bounded version together. |
| SLT-05 | [Endpoint lifecycle](05-endpoint-lifecycle.md) | Detect a dropped writer or the loss of every reader. Read a final unseen snapshot while its reader still holds the shared allocation. Release storage when the final endpoint is dropped. |

## 7. Source-to-capability traceability matrix

**Each capability maps to the `nexus-slot` 1.1.2 implementation and the checks that exercise it.**

Loom explores possible thread execution orders with a modeled payload access. The Miri tests exercise real `u64` reads and writes under Rust's memory interpreter when run with Miri. Compile-fail tests exercise the `Pod` trait bound for types without an implementation.

| Capability | Implementation | Verification targets |
|---|---|---|
| SLT-01 | [Payload rules][payload-source], [SPSC constructor][spsc-source], and [SPMC constructor][spmc-source] | [Payload compile checks][pod-tests] and `read_before_write_returns_none`. |
| SLT-02 | Writer methods and [atomic payload access][payload-source] | `multiple_writes_before_read_conflates`, `multiple_writes_conflate`, [Miri overwrite test][miri-tests], and [Loom SPSC][loom-spsc] `no_torn_reads`. |
| SLT-03 | [SPSC reader][spsc-source] and [SPMC clone and read][spmc-source] | `two_readers_independent_consumption`, `clone_after_read_starts_at_parent_position`, `cross_thread_two_readers`, and [Loom SPMC][loom-spmc] `no_torn_reads`. |
| SLT-04 | `has_update` and `read_versioned` in [SPSC][spsc-source] and [SPMC][spmc-source] | `has_update_does_not_consume`, `read_versioned_detects_conflation`, and [Loom SPSC][loom-spsc] `read_versioned_consistent`. |
| SLT-05 | Endpoint checks and [SPMC writer drop][spmc-source] | `can_read_after_writer_disconnect`, `writer_detects_all_readers_dropped`, and [Loom SPMC][loom-spmc] `writer_disconnect_ordering`. |

The profiling harness counts writes and observed reads for a fixed-size quote. The latency harness times cross-thread round trips. [Profiling workload][profiling-bench] · [Latency harness][latency-bench]

## 8. Use cases

**Use the slot for complete snapshots that independently answer what the state is now.**

| ID | Scenario | What can be skipped |
|---|---|---|
| UC-01 | A market-data thread sends current bid and ask to a strategy running on a fixed cadence. | Earlier quote snapshots between strategy polls. Use version gaps to observe skipped publications between reads. |
| UC-02 | A sampler publishes cumulative request and error totals to a dashboard and an alert worker. | Earlier samples. Each published value carries the complete totals, and each reader keeps its own pace. |
| UC-03 | A control thread publishes a complete numeric limits table to several calculation threads. | Superseded table versions when every calculation may use the latest table. Each worker keeps its last adopted copy. |

## 9. Use case-to-capability matrix

**Map each scenario to its reader topology and the contracts it uses.**

| Use case | SLT-01 Construction | SLT-02 Overwrite | SLT-03 Readers | SLT-04 Version and status | SLT-05 Lifecycle |
|---|---|---|---|---|---|
| UC-01 Current quote | Bid and ask pair | Replace each complete quote | SPSC strategy reader | Track skipped publications | — |
| UC-02 Cumulative telemetry | Fixed set of counters | Replace complete totals | SPMC dashboard and alert readers | Check for an update on each schedule | Read the sampler's final publication on shutdown |
| UC-03 Numeric limits | Fixed-size numeric table | Replace the whole table | SPMC calculation threads | Adopt a new version between calculations | — |

[crate-readme]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/README.md
[payload-source]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/src/lib.rs
[spsc-source]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/src/spsc.rs
[spmc-source]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/src/spmc.rs
[pod-tests]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/tests/pod_compile_fail.rs
[miri-tests]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/tests/miri_tests.rs
[loom-spsc]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/tests/loom_spsc.rs
[loom-spmc]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/tests/loom_spmc.rs
[profiling-bench]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/benches/perf_slot.rs
[latency-bench]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-slot/benches/perf_slot_latency.rs
