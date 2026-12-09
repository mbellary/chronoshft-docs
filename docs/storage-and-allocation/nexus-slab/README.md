# nexus-slab overview

**Use `nexus-slab` to store short-lived values in reusable memory slots and keep each value at a stable address while its slot is occupied.**

## 1. What the crate does

**A slab sets aside space for a group of values so the application can reuse that space as values come and go.**

Suppose an order worker starts with space for one active order. That space is a *slot*. When order 42 arrives, the worker puts the order in the slot and gets a `Slot<Order>` back. A *handle* is the Rust value the worker uses to reach the stored order. When order 42 finishes, the worker returns the handle to the slab. The next order can reuse the same memory address.

A *free list* is a chain of vacant slots. The slab keeps the address of the first vacant slot, called the *head*. Each vacant slot holds the address of the next one. In this one-slot example, the link is empty because there is no second slot. The order record takes over the same memory when the slot is occupied.

```text
Event                  Free-list head    Contents of slot A
Start                  A                 [link to end of list]
Store order 42         empty             [order 42]
Try to store order 43  empty             [order 42]  Full(order 43) goes back to caller
Release order 42       A                 [link to end of list]
Retry order 43         empty             [order 43]
```

A *bounded* slab fixes its capacity at construction. An *unbounded* slab can add another block of slots, called a *chunk*, when all existing slots are occupied.

## 2. When to use the crate

**Choose a capacity policy for the busiest part of the workload, then choose the kind of value or handle each slot must support.**

| Decision | Choose it when | Boundary |
| --- | --- | --- |
| Bounded storage | You can size for peak live values and handle a full slab. | With 1,024 slots, the 1,025th simultaneous insertion returns `Full(value)` through `try_alloc`. A reserved slot also counts against capacity. |
| Unbounded storage | Demand can grow and your workload can absorb allocations or reserve chunks before entering the time-critical loop. | New chunks consume memory and stay allocated until the slab is dropped. |
| Typed slots | Every value in this slab has the same Rust type. | Use a separate slab for a different type. |
| Byte slots | One slab must hold values of different Rust types. | Each value must fit within `N` bytes and require at most 8-byte alignment. Alignment restricts the addresses at which a type can be stored. |
| Reference-counted slots | Multiple components on one thread need handles to the same typed value. | Enable `rc`, track every handle, and release each one explicitly. |

Use an ID-keyed collection when callers need to find a record by ID or iterate over active records. Pair it with a slab if the records also need stable storage. Prefer ordinary owning Rust values when automatic cleanup is the main requirement. For cross-thread handoffs, send an application ID or a message and let the owning thread operate on its slab.

## 3. Where to use the crate

**Put the slab on the worker that owns the data and keep pointer handles inside that worker.**

| System boundary | Example | Data that crosses the boundary |
| --- | --- | --- |
| Input to worker | An order gateway delivers an accepted order to its assigned worker. | Order message or ID. |
| Inside the worker | The worker stores, updates, and releases its live order record. | The worker holds the slot handle for the record's lifetime. |
| Worker to downstream consumer | The worker publishes an acknowledgement or a fill. | An event with the application order ID. |

A slot address can be reused as soon as the record is released. Use the application ID for lookup, logging, or transmission. Typed slabs can move to another thread if their value type is `Send`, meaning ownership can transfer between threads. They cannot be shared by reference across threads. Drain live slots before moving a slab. Slot handles stay on their creating thread. The `rc` slabs and their handles stay together on one thread.

## 4. Why to use the crate

**Bounded slabs reserve their slot memory up front, and growable slabs preserve occupied addresses by adding independent chunks.**

| Operation or property | Bounded typed slab | Unbounded typed slab |
| --- | --- | --- |
| Reserve slot storage | Set the positive slot count at construction. | Choose a positive chunk size and reserve chunks up front if needed. |
| Get a slot | `O(1)` bookkeeping and zero slab heap allocations after construction. | `O(1)` bookkeeping while a slot is available. Growth allocates and initializes another chunk, and may grow the chunk table. |
| Return a slot by handle | `O(1)` bookkeeping. | `O(chunks)` worst-case bookkeeping to find the chunk that owns the address. |
| Address of an occupied slot | Stable until release. | Stable until release, including across chunk growth. |

`O(1)` means the amount of bookkeeping stays bounded as the slot count grows. `O(chunks)` means a release can check each allocated chunk in turn. These bounds describe slab bookkeeping. Account separately for creating, writing, or dropping the value. For example, an order that owns a `String` can allocate its own memory.

A typed `Slot<T>` holds one pointer, which is 8 bytes on a 64-bit target. The typed slot storage has room for the larger of the value and a free-list link, rounded up to the alignment required by either. For example, a `u32` value uses 4 bytes, but its slot needs 8 bytes on a target with 8-byte pointers and pointer alignment. Cache behavior depends on slot size and the access pattern.

The upstream benchmark reports 2 cycles at p50 and 4 at p99 for 64-byte bounded allocate/read/free operations in a batched run on 14th-generation Intel hardware with Linux and glibc. P99 is the point at or below which 99% of measured samples fell. Treat those figures as measurements for that setup and measure your own workload against its latency budget. [Upstream benchmarks](https://github.com/mbellary/nexus/blob/main/nexus-slab/BENCHMARKS.md)

## 5. How to use the crate

**Start with a bounded typed slab and make the component that allocates each value responsible for releasing it.**

The constructor is `unsafe` because Rust cannot check which slab issued a handle or tie a handle's lifetime to that slab. Return every handle to its issuing slab before the slab is dropped. Use `free` to run the value's cleanup or `take` to keep the value after returning the slot. A plain slot handle requires an explicit release. For a pinned value, which must stay at its address, call `free_pinned` so cleanup runs in place before the slab releases the memory.

### Handle a full slab

**Recover the incoming order from `Full`, then retry when space is available.**

The Rust examples use `nexus-slab` 2.4.0. Add it with `cargo add nexus-slab@2.4.0` and run either example as `src/main.rs` in a Cargo binary project.

```rust
use nexus_slab::{Full, bounded::Slab};

#[derive(Debug)]
struct Order {
    id: u64,
}

fn main() {
    // SAFETY: All handles stay on this thread and go back to this slab.
    let orders = unsafe { Slab::with_capacity(1) };

    let first = orders.alloc(Order { id: 42 });
    let first_address = first.as_ptr();

    let pending = match orders.try_alloc(Order { id: 43 }) {
        Err(Full(order)) => order,
        Ok(unexpected) => {
            orders.free(unexpected);
            orders.free(first);
            panic!("a one-slot slab should be full");
        }
    };

    let finished = orders.take(first);
    let second = orders.alloc(pending);
    let second_address = second.as_ptr();
    let second_id = second.id;
    orders.free(second);

    assert_eq!(finished.id, 42);
    assert_eq!(second_id, 43);
    assert_eq!(first_address, second_address);
}
```

The example compares the two pointer values after returning the handles. The comparison demonstrates storage reuse. Keep handles for access and order IDs for identity.

### Grow without moving a value

**Add a second chunk and keep using the handle from the first chunk.**

```rust
use nexus_slab::unbounded::Slab;

fn main() {
    // SAFETY: All handles stay on this thread and go back to this slab.
    let timers = unsafe { Slab::with_chunk_capacity(1) };
    let first = timers.alloc(42_u64);
    let original_address = first.as_ptr();
    let second = timers.alloc(43_u64);

    let chunks = timers.chunk_count();
    let first_address = first.as_ptr();
    let first_value = *first;
    let second_value = *second;
    timers.free(second);
    timers.free(first);

    assert_eq!(chunks, 2);
    assert_eq!(first_address, original_address);
    assert_eq!((first_value, second_value), (42, 43));
}
```

### API and feature quick reference

**Choose the API by what must happen when capacity runs out and when a value's lifetime ends.**

| Need | API or feature | Behavior |
| --- | --- | --- |
| Handle fixed capacity | `bounded::Slab::try_alloc` | Returns the input in `Err(Full(value))`. The bounded `alloc` method panics when full. |
| Reserve a slot before writing | `bounded::Slab::claim`, then `Claim::write` | Returns `None` when full. Dropping an unused claim returns its slot. |
| Preallocate growable capacity | `unbounded::Builder::initial_chunks` or `Slab::reserve_chunks` | Sets up chunks before the worker starts processing. |
| Store different fitting types | `byte::bounded::Slab<N>` or `byte::unbounded::Slab<N>` | The handle retains the original Rust type. Invalid size or alignment panics. `free` runs typed cleanup. |
| Release a pinned value | `Slot::into_pinned`, then `Slab::free_pinned` | Drops the value in place and returns the slot. |
| Keep multiple handles on one thread | `rc::bounded::Slab` or `rc::unbounded::Slab` | Release every handle with `free`. The last release drops the value. Only one read or write borrow guard can be active at a time. |
| Use the default build | `std` | Enabled by default and includes `alloc`. |
| Build without the standard library | Disable default features and enable `alloc` | The crate still needs a heap allocator. |
| Enable reference counting | Add feature `rc` alongside `std` or `alloc` | Adds the reference-counted variants. |

A borrow guard is a temporary handle returned by `borrow()` or `borrow_mut()`. End its scope before borrowing the same value again.

## 6. Capabilities and contracts

**Each capability describes a behavior callers can rely on and the conditions they must uphold.**

| ID | Capability | Contract summary |
| --- | --- | --- |
| SLAB-01 | [Fixed capacity and reservation](01-fixed-capacity-and-reservation.md) | A positive capacity fixes the slot count. Fallible allocation returns the original input when full. An unused claim returns its slot. |
| SLAB-02 | [Chunk growth and reservation](02-chunk-growth-and-reservation.md) | Allocate from an available chunk or add one. Earlier occupied slots retain their addresses. |
| SLAB-03 | [Handle lifecycle and pinning](03-handle-lifecycle-and-pinning.md) | Typed and byte handles are move-only. Return each to the issuing slab. `take` moves a value out. Pinned values require in-place cleanup. |
| SLAB-04 | [Byte storage](04-byte-storage.md) | Each typed value must meet the slot's size and alignment bounds. Typed release drops the value. Raw byte APIs require the caller to manage typed cleanup when applicable. |
| SLAB-05 | [Reference-counted ownership](05-reference-counted-ownership.md) | Each clone adds one reference. Each explicit release removes one. The last release drops the value, and a second active borrow panics. |

## 7. Use cases

**Use a slab where one worker repeatedly creates and retires values that need stable addresses during their lifetimes.**

| Use case | How the slot is used | Boundary to enforce |
| --- | --- | --- |
| Order lifecycle | Allocate when an order is accepted, update it in place, and release it on completion. | Keep lookup IDs separate and define the full-capacity response. |
| Timer records | Store pending timer records and release them on expiry or cancellation. | Budget chunk growth and release scans if using a growable slab. |
| Pinned task storage | Keep a task that requires a fixed address in a pinned slot. | Stop access and drop the task in place before tearing down the slab. |
| Mixed callback records | Store different callback record types in equal-size byte slots. | Validate each type's size and alignment and release it through its typed handle. |
| Local cancellation handles | Let a scheduler and a cancellation component hold separate handles to the same record. | Keep both on the owning thread and release both explicitly. |

## 8. Source-to-capability traceability matrix

**Use these source paths and upstream verification targets to locate the behavior behind each contract.**

| Source in `nexus-slab` | Capabilities | Verification targets |
| --- | --- | --- |
| `src/bounded.rs` | SLAB-01, SLAB-03 | `tests/allocator_tests.rs` covers full capacity and reuse. `tests/miri_tests.rs` covers abandoned claims. |
| `src/unbounded.rs` | SLAB-02, SLAB-03 | `tests/allocator_tests.rs` covers automatic growth. `tests/miri_tests.rs` covers stored pointers across chunks. |
| `src/shared.rs` | SLAB-01, SLAB-03 | `tests/allocator_tests.rs` covers release and take. `tests/miri_tests.rs` covers pinned destruction in place. |
| `src/byte/{mod,bounded,unbounded}.rs` | SLAB-01, SLAB-02, SLAB-03, SLAB-04 | Module tests cover mixed types, size rejection, raw claims, and pinning across growth. `tests/allocator_tests.rs` covers typed byte-slot cleanup. |
| `src/rc/{mod,bounded,unbounded}.rs` | SLAB-01, SLAB-02, SLAB-05 | With `rc` enabled, module tests cover conflicting borrows, clones, final release, and growth. |
| `src/lib.rs`, `Cargo.toml` | SLAB-01–SLAB-05 | Build with default features, with `alloc` alone, and with `rc` enabled to check the exposed variants. |
| `BENCHMARKS.md`, `examples/perf_vs_box.rs` | SLAB-01, SLAB-03 | Upstream measurements and harness for allocation and release costs. |

Miri runs Rust code with additional checks for invalid memory access. [Upstream crate source](https://github.com/mbellary/nexus/tree/main/nexus-slab)

## 9. Use case-to-capability matrix

**Use this matrix to identify the contracts that govern each integration.**

| Use case | Capabilities used |
| --- | --- |
| Order lifecycle | SLAB-01 fixed capacity, SLAB-03 handle lifecycle |
| Timer records | SLAB-01 fixed capacity or SLAB-02 chunk growth, plus SLAB-03 handle lifecycle |
| Pinned task storage | SLAB-01 fixed capacity or SLAB-02 chunk growth, plus SLAB-03 pinning |
| Mixed callback records | SLAB-01 fixed capacity or SLAB-02 chunk growth, plus SLAB-03 handle lifecycle and SLAB-04 byte storage |
| Local cancellation handles | SLAB-01 fixed capacity or SLAB-02 chunk growth, plus SLAB-05 reference-counted ownership |
