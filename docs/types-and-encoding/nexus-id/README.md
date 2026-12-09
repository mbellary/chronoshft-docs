# nexus-id overview

**Use `nexus-id` to assign an event a compact identifier, carry that identifier through your system, and turn it into text or bytes when another component needs it.**

## 1. What the crate does

**A Snowflake ID stores the event's tick, the worker that issued it, and the worker's sequence number in one integer.**

Suppose worker 5 accepts an order at tick 42. A tick is a number supplied by your application. It can count milliseconds from an agreed starting point. If the worker accepts two orders at tick 42, the first gets sequence 0 and the second gets sequence 1. The sequence is the counter that distinguishes orders issued by the same worker during that tick.

| Part of `SnowflakeId64<42, 6, 16>` | Bit positions | First order | Second order |
| --- | --- | ---: | ---: |
| Tick (42 bits) | 63–22 | 42 | 42 |
| Worker (6 bits) | 21–16 | 5 | 5 |
| Sequence (16 bits) | 15–0 | 0 | 1 |

The three widths tell Rust how many binary digits to reserve for each part. The generator moves each value into its assigned positions and joins the parts into a single number. The first order's number is `42 × 2²² + 5 × 2¹⁶ + 0 = 176488448`. The next order gets `176488449`. When the tick advances to 43, the sequence starts again at 0. Given the same layout, a reader can recover each part from the number.

Snowflake generators also support 32-bit layouts and signed integer outputs. The crate generates UUIDs and ULIDs for applications that need those formats. It also converts existing values into text. For example, `HexId64` represents the same order number with 16 hexadecimal characters. The conversion preserves the number and introduces no new uniqueness.

## 2. When to use the crate

**Choose the format by the uniqueness rules, ordering, and representation your application needs.**

| Format | Choose it when | Boundary |
| --- | --- | --- |
| Snowflake | You need 4- or 8-byte numeric IDs and can coordinate worker numbers and ticks. | Workers sharing an ID space need distinct worker numbers during overlapping operation. Plan restart and reassignment so the same worker never reissues a tick and sequence pair. |
| UUID v4 | Another system expects a UUID and timestamp sorting is unnecessary. | Uniqueness is probabilistic. Give independently running generators independent seeds. Use a cryptographically secure generator for security tokens. |
| UUID v7 | Another system expects a UUID and you want a timestamp at the front of the value. | Each generator can issue up to 4,096 IDs per millisecond. Use a separate ordering mechanism for an exact sequence across workers. |
| ULID | You need a sortable 26-character identifier. | The encoded millisecond sorts first. Within one millisecond, one generator increments the suffix. Different generators can interleave. |
| TypeID | A label such as `order_` should travel with a ULID suffix. | The full string sorts by prefix first. Choose enough inline capacity for the prefix, underscore, and 26-character suffix. |
| Hex, Base62, or Base36 | A fixed-width text field needs to carry an existing `u64`. | The output takes 16, 11, or 13 ASCII characters respectively. Values fit a single `u64`. |

With `Snowflake64<42, 6, 16>` and millisecond ticks, the fields allow 64 worker numbers, 65,536 IDs per worker per tick, and about 139 years of tick values from the chosen starting point. Size the sequence field for the busiest single tick. Workers using independent clocks can disagree about time, and IDs for the same tick sort by worker number before sequence.

## 3. Where to use the crate

**Assign the ID on the thread that accepts the event, then pass the finished value to the components that store, look up, or export it.**

| Boundary | Example | Value crossing it |
| --- | --- | --- |
| Order entry | One gateway thread owns its mutable generator and issues the ID. | Caller-provided tick in, typed Snowflake ID out. |
| In-memory handoff | A strategy or risk thread uses the ID to correlate an update with the original order. | The 8-byte ID inside the event record. |
| External export | A log writer prints the ID or a protocol adapter writes it into a message. | Text or explicitly ordered bytes, as required by the receiver. |

Reuse the ID through the order's lifecycle. Keep the generator state on its owning thread. A binary format must define byte order, which is the order in which an integer's bytes appear. Use `id.raw().to_be_bytes()` for most-significant-byte-first order when the protocol calls for it. Share the bit layout and tick definition with readers that need to unpack it.

## 4. Why to use the crate

**The ID value can stay small in memory, and the repeated generation path uses the time input and state already available to the caller.**

- **Numeric storage.** The typed Snowflake and mixed IDs have the size and alignment of their wrapped integers. Eight standalone 64-bit IDs fit in an aligned 64-byte cache line. A cache line is a block the CPU moves between memory and cache. An event record can hold fewer IDs per line because it also contains other fields and may include padding.
- **Text storage.** The formatted types store ASCII text inside the value and format without heap allocation. The text length differs from the Rust object's size. For example, a dashed UUID has 36 text bytes and a 16-byte binary representation. Use the exposed text or byte conversion when exporting it.
- **Repeated generation.** Generators update local state and make no operating-system calls in the generation method. Clock reads and entropy acquisition for seeding happen outside that method. Hexadecimal conversion can process several bytes with one instruction on supported x86-64 builds. Hex encoding has a scalar fallback when the build lacks SSSE3, and non-x86-64 targets use scalar paths.
- **Lookup.** A hash function spreads keys across a lookup table. Packed IDs can cluster when a table uses integer bits directly as its hash. Use a general-purpose hasher for raw IDs, or use `.mixed()` with an identity hasher that takes the integer as-is. Mixing is reversible and changes numeric sort order.

The crate reports the following measurements on an Intel Core Ultra 7 165U with one pinned core, an SSSE3-enabled build, 10,000 warm-up iterations, and 1 million measured iterations. Values use the CPU timestamp counter. The measurement floor is around 20 cycles. p50 is the median and p99 is the value at or below which 99% of samples fell. Measure the full path on your target hardware, including clock sampling, lookup, and any conversion you perform. [Crate benchmark report](https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-id/BENCHMARKS.md)

| Operation | p50 cycles | p99 cycles |
| --- | ---: | ---: |
| Snowflake `next()`, same tick | 22 | 24 |
| Snowflake `next()`, new tick | 22 | 48 |
| UUID v4 `next_raw()` | 22 | 38 |
| UUID v4 `next()`, including dashed formatting | 48 | 106 |
| ULID `next()`, same millisecond | 80 | 102 |

## 5. How to use the crate

**Generate an ID once, reuse the typed value internally, and convert it at the boundary that needs text or bytes.**

Add `nexus-id = "2"` under `[dependencies]` with the default features for these examples.

### Generate and read a Snowflake ID

**Read the same three values back from the packed number.**

```rust
use nexus_id::{Snowflake64, SnowflakeId64};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut worker = Snowflake64::<42, 6, 16>::try_new(5)?;
    let first: SnowflakeId64<42, 6, 16> = worker.next_id(42)?;
    let second = worker.next_id(42)?;
    let next_tick = worker.next_id(43)?;

    assert_eq!(first.unpack(), (42, 5, 0));
    assert_eq!(first.raw(), 176_488_448);
    assert_eq!(second.unpack(), (42, 5, 1));
    assert_eq!(next_tick.unpack(), (43, 5, 0));
    assert_eq!(first.to_hex().decode(), first.raw());
    Ok(())
}
```

### Format and parse a UUID

**Parse the text received at a boundary and compare the recovered value to the original bytes.**

```rust
use nexus_id::{Uuid, UuidV4};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut generator = UuidV4::from_entropy();
    let (high, low) = generator.next_raw();
    let formatted: Uuid = Uuid::from_raw(high, low);
    let parsed: Uuid = formatted.as_str().parse()?;

    assert_eq!(formatted.as_str().len(), 36);
    assert_eq!(parsed.version(), 4);
    assert_eq!(parsed.to_raw(), (high, low));
    assert_eq!(parsed.to_be_bytes().len(), 16);
    Ok(())
}
```

### Handle inputs and feature flags

**Treat a full sequence counter as a capacity limit for the current tick.**

| Need | API or configuration | Caller action |
| --- | --- | --- |
| Validate a worker number | `Snowflake64::try_new` or `Snowflake32::try_new` | Handle `WorkerIdError` during startup. |
| Handle Snowflake exhaustion | `SnowflakeError::Exhausted` | Defer or reject the event until a later valid tick. Retrying the same tick cannot issue another ID. |
| Handle a tick outside the layout | `SnowflakeError::TimestampOverflow` | Check the clock source and the layout's lifetime. Prevent decreasing or reused ticks before calling the generator. |
| Generate UUID v7 or ULID | `UuidV7::next` or `UlidGenerator::next` | Pair a monotonic time origin with its Unix millisecond base. Supply nondecreasing samples and handle `SequenceExhausted`. |
| Parse incoming text | `str::parse` into the expected ID type | Handle length, character, or numeric range errors according to the format. Check version or domain rules separately when required by the application. |
| Build without the Rust standard library | `default-features = false` | Use Snowflake generators and the ID representation APIs. The UUID and ULID generators require `std`. |
| Integrate with other Rust crates | `serde`, `uuid`, or `bytes` | Enable serialization, UUID conversion, or buffer writing support as needed. |

## Capabilities and contracts

**The public API covers generation, representation, and conversion, with distinct limits for each.**

| Capability | Contract summary |
| --- | --- |
| [Snowflake generation](01-snowflake-generation.md) | Layout widths are constant Rust parameters. Construction validates the layout and worker number. Generation packs the supplied tick and a per-tick counter, with errors for exhausted sequences and oversized ticks. |
| [Packed IDs and lookup keys](02-packed-ids-and-lookup-keys.md) | Typed IDs expose the tick, worker, and sequence. Mixed types convert reversibly between packed and mixed values. |
| [UUID generation and representation](03-uuid-generation-and-representation.md) | UUID v4 generates pseudorandom UUIDs. UUID v7 combines milliseconds, a per-millisecond sequence, and pseudorandom bits. Dashed and compact values support text and binary conversions. |
| [ULID and TypeID](04-ulid-and-typeid.md) | ULID combines a 48-bit millisecond field with an 80-bit suffix. TypeID adds a validated prefix to the ULID text within compile-time buffer capacity. |
| [Numeric text codecs](05-numeric-text-codecs.md) | Hex, Base62, and Base36 encode and decode fixed-width `u64` values with format-specific validation. |
| [Optional interoperability](06-optional-interoperability.md) | Cargo features enable serialization, external UUID type conversion, or writes into caller-provided buffers. |

## Use cases

**Use the format that matches the boundary where the identifier must travel.**

- **Order lifecycle.** Issue a Snowflake ID on order acceptance and carry it through risk, execution reports, and audit records. Coordinate worker IDs across active instances and restarts.
- **Cross-service event correlation.** Use UUID v7 where services already exchange UUIDs and queries benefit from approximate time ordering. Preserve the protocol's UUID byte order.
- **Domain-labeled audit records.** Use a TypeID with an `order` prefix when operators need to recognize the record type from the ID alone.
- **In-memory order lookup.** Use the raw Snowflake ID with a general-purpose hasher, or use a mixed ID with an identity hasher.
- **Fixed-width gateway field.** Encode the existing order number in the alphabet and width defined by the receiving system.

## Source-to-capability traceability matrix

**Use these source and verification targets to check each capability against the crate.**

Paths are relative to the [reviewed nexus-id source tree](https://github.com/mbellary/nexus/tree/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-id).

| Capability | Source | Verification targets |
| --- | --- | --- |
| Snowflake generation | `src/snowflake.rs` | Module tests for layout and generation limits, Snowflake lifecycle test, `benches/perf_snowflake.rs`. |
| Packed IDs and lookup keys | `src/snowflake.rs`, `src/snowflake_id.rs` | Field extraction and mix/unmix tests, `benches/perf_id_hashing.rs`. |
| UUID generation and representation | `src/uuid/`, `src/types.rs`, `src/prng.rs`, `src/parse.rs`, `src/encode.rs`, `src/simd.rs` and `src/simd/` | UUID lifecycle and conversion tests, `benches/perf_uuid.rs`. |
| ULID and TypeID | `src/ulid.rs`, `src/typeid.rs`, `src/types.rs`, `src/prng.rs`, `src/parse.rs`, `src/encode.rs` | ULID and TypeID lifecycle tests, module tests for parsing and generation. |
| Numeric text codecs | `src/types.rs`, `src/parse.rs`, `src/encode.rs`, `src/simd.rs` and `src/simd/` | Hex, Base62, and Base36 lifecycle tests, `benches/perf_benchmark.rs`. |
| Optional interoperability | `Cargo.toml`, `src/lib.rs`, `src/serde_impl.rs`, `src/uuid_impl.rs`, `src/bytes_impl.rs` | Feature-gated module tests, all-feature tests, and a build with default features disabled. |

## Use case-to-capability matrix

**Use this matrix to find the contracts for each integration.**

| Use case | Capabilities used |
| --- | --- |
| Order lifecycle | Snowflake generation, packed IDs and lookup keys |
| Cross-service event correlation | UUID generation and representation, optional interoperability when using external UUID types |
| Domain-labeled audit records | ULID and TypeID |
| In-memory order lookup | Snowflake generation, packed IDs and lookup keys |
| Fixed-width gateway field | Packed IDs and lookup keys, numeric text codecs |
