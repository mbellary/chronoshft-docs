---
spec_id: NID-04
title: ULID and TypeID
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/ulid.rs
  - src/typeid.rs
  - src/types.rs
verified_by:
  - tests/lifecycle.rs
---

# NID-04 — ULID and TypeID

**A ULID puts milliseconds first in a sortable 26-character identifier, and a TypeID adds a domain label before it.**

## Layer A — Language-agnostic contract

**A ULID puts milliseconds first in a sortable 26-character identifier, and a TypeID adds a domain label before it.**

| Rule | Operation |
| --- | --- |
| UL-01 | Pack the low 48 bits of the millisecond timestamp above an 80-bit suffix. Express the resulting 128-bit unsigned number as 26 base-32 digits, most significant first, with alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ`. The first digit is at most 7. |
| UL-02 | Parse exactly 26 bytes. Accept either letter case. Map O/o to 0 and I/i/L/l to 1. Reject other nonalphabet bytes and a first digit above 7. For success, emit canonical uppercase text. |
| UL-03 | Start with last timestamp 2⁶⁴ − 1 and suffix zero. Compute time as in [UUID-03](03-uuid-generation-and-representation.md#layer-a-language-agnostic-contract). On a changed millisecond draw two pseudorandom words using UUID-01. Take the low 16 bits of the first and all 64 of the second as the new suffix. On an equal millisecond, increment the 80-bit suffix. At the maximum return exhaustion with the timestamp and a reported maximum of 2⁶⁴ − 1. Preserve state and the random stream on exhaustion. |
| UL-04 | Write binary big-endian as six timestamp bytes and ten suffix bytes, most significant first. Reverse all 16 bytes for little-endian. To convert to UUID v7, retain the timestamp and the top 74 suffix bits, inserting version 7 and variant binary 10 into their UUID positions. This discards six suffix bits. |
| TI-01 | Construct a TypeID as a nonempty lowercase ASCII `a–z` prefix, an underscore, and the supplied ULID’s 26 text bytes. Check empty prefix first, total byte length against capacity second, then prefix characters. |
| TI-02 | Parse TypeID by checking capacity, then requiring at least 27 bytes and an underscore 27 bytes from the end. Reject an empty prefix, then validate the prefix and parse the final 26 bytes as a ULID. Store the original spelling of the complete input. The suffix accessor copies the validated bytes verbatim into a ULID value. Parse that value’s text explicitly when canonical spelling is required. |

For TypeID, capacity includes the underscore and the suffix. Limit prefixes to 255 bytes because the Rust implementation stores prefix length in one byte, even if a larger buffer is selected. Compare canonical ULIDs for ordering. TypeID text sorts by prefix first, and alternate suffix spellings can affect comparisons.

### Acceptance criteria

**Exercise alias handling, timestamp bounds, and the TypeID spelling distinction.**

| Input | Expected |
| --- | --- |
| ULID of 26 lowercase `o` bytes | Canonical all-zero ULID. |
| ULID starting with `8` followed by 25 zeros | Invalid character at byte 0. |
| TypeID `order_` followed by 26 lowercase `o` bytes | `as_str()` preserves the input. `suffix()` preserves the 26 lowercase bytes. Parsing those bytes as a ULID separately gives the canonical all-zero value. |
| Prefix `orders` and a valid suffix at capacity 32 | Construction fails with expected capacity 32 and attempted length 33. |

## Layer B — Rust binding

**Use `Ulid` for the canonical sortable value and `TypeId<CAP>` for the label and suffix together.**

- **Generation.** With `std`, `UlidGenerator::new(epoch: Instant, unix_base_ms: u64, seed: u64)` and `from_entropy(epoch, unix_base_ms)` have the UUID v7 time and seed conventions. `next(&mut self, now: Instant) -> Result<Ulid, SequenceExhausted>` advances as in UL-03. Use nondecreasing samples and keep actual timestamps below 2⁴⁸.
- **ULID API.** `Ulid<CAP = 32>` exposes `from_raw(timestamp_ms: u64, rand_hi: u16, rand_lo: u64)`, `timestamp_millis()`, `random() -> (u16, u64)`, `nil()`, `is_nil()`, `as_str()`, `as_bytes()`, `to_uuid()`, checked and unchecked endian conversion, and `parse(&str)` or `FromStr`. Checked binary input requires exactly 16 bytes. Unchecked methods require at least 16 readable bytes and read the first 16. Parsing uses `ParseError` with byte-indexed invalid characters.
- **TypeID API.** `TypeId<CAP = 32>::new(prefix: &str, suffix: Ulid)` and `parse(&str)` return `Result<Self, TypeIdParseError>`. `InvalidLength { expected, got }` reports the capacity violation. `InvalidFormat` covers missing separators, too-short input, or a suffix that cannot be interpreted as UTF-8 after byte slicing. `InvalidPrefix` covers an empty prefix. `InvalidChar { position, byte }` reports invalid prefix bytes or invalid suffix bytes, with suffix positions relative to the suffix. Accessors are `prefix()`, `suffix_str()`, `suffix()`, `as_str()`, `as_bytes()`, and `timestamp_millis()`.
- **Memory and performance.** ULID operations are fixed-size O(1). Its encoder requires CAP ≥ 32. TypeID validation and copying are linear in text length, with CAP-sized inline storage and a CAP-sized temporary array during construction. These operations allocate no heap memory. Only generation requires `std`; both representation types are available without it.

