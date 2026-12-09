# nexus-queue overview

**`nexus-queue` hands values between threads through a fixed number of reusable slots.**

## 1. What the crate does

**A producer puts a value in a slot, and a consumer takes it out so the slot can hold another value.**

Imagine a strategy thread handing orders to a gateway thread. The strategy is the *producer*, the side that calls `push`. The gateway is the *consumer*, the side that calls `pop`. If the gateway has yet to take any orders and all the slots fill up, the next order stays with the strategy. This fixed storage limit makes the queue *bounded*.

The slots form a *ring buffer*. After using the last slot, each side returns to the first slot when its turn comes around. For a queue with four slots, consider this sequence with the two threads taking turns:

```text
Action                       Slot 0   Slot 1   Slot 2   Slot 3
Push A, B, C, D                 A        B        C        D
Try to push E -> Full(E)        A        B        C        D
Pop -> A                        .        B        C        D
Retry push E -> Ok              E        B        C        D

Next pops: B -> C -> D -> E
```

The queue moves ownership of a Rust value `T`. A successful `push` gives the queue the value. A successful `pop` gives it to one consumer.

## 2. When to use the crate

**Choose the queue by how many producers and consumers share one buffer.**

| Queue | Producers | Consumers | Example |
|---|---|---|---|
| `spsc` — single producer, single consumer | One | One | One strategy sends orders to one gateway. |
| `mpsc` — multiple producers, single consumer | Multiple | One | Several workers submit logs to one writer. |
| `spmc` — single producer, multiple consumers | One | Multiple | One network thread feeds interchangeable parser workers. Each packet goes to one worker. |

- **Use a multi-producer, multi-consumer queue** when several threads must send to and receive from the same buffer.
- **Use broadcast** when every subscriber must receive each item.
- **Use a channel with wakeups** when the receiver must sleep or await a message. With this crate, the application controls when to poll again.
- **Use interprocess transport** when the handoff crosses a process boundary. This queue's endpoints share memory inside one process.
- **Use explicit routing** when one key must always go to the same worker. An SPMC consumer claims the next available item regardless of its key.

## 3. Where to use the crate

**Put the queue at the point where one thread hands responsibility for a value to another.**

```text
Strategy thread             Shared memory             Gateway thread
[Validate order] -> push -> [Bounded order queue] -> pop -> [Send order]
                      |
                      +-> Full(order) -> [Apply overload policy]
```

Create the queue during startup. Move each endpoint to the thread that uses it. An endpoint is the handle for one side of the queue. `T: Send` is required to move a handle across threads, which means Rust must allow the value type to cross that boundary. For MPSC, clone the producer handle for each sending thread. For SPMC, clone the consumer handle for each receiving thread. All clones refer to the same queue and share its capacity.

Choose capacity using the maximum backlog the consumer can drain within the application's latency budget. For example, if arrivals temporarily exceed processing by 50,000 items per second for 2 ms, about 100 items accumulate from an empty start. A request for 100 slots creates 128. Include any backlog already present when the burst starts in the sizing calculation.

## 4. Why to use the crate

**The crate allocates queue storage up front and limits competition for a slot to the side that has multiple threads.**

An *atomic* operation lets threads coordinate on a shared variable safely. *Compare-and-swap* (CAS) is an atomic update that succeeds only if the variable still holds the value the caller observed. Multiple threads can try to claim the same position, and a failed claim can cause a retry.

| Queue | Storage and coordination | Work per attempt |
|---|---|---|
| SPSC | Contiguous value slots. Sender and receiver cache the last position they saw from the other side. | `push` and `pop` do a fixed amount of queue work, `O(1)`, with no CAS retry loop. |
| MPSC | Each slot also has an atomic turn counter that tells producers and the consumer who can use it on this pass around the ring. Producers use CAS to claim a write position. | `pop` checks the next slot in `O(1)`. `push` can spin and retry. |
| SPMC | Each slot has a turn counter. Consumers use CAS to claim a read position. | `push` checks the next slot in `O(1)`. `pop` can spin and retry. |

- **Allocation** Queue storage scales with the rounded capacity. Calls to `push` and `pop` reuse it without queue allocation. A `String` or another heap-backed value can still allocate when the caller creates it.
- **Cache traffic** A cache line is a block of bytes a CPU moves between memory and its cache. The shared head and tail counters use `CachePadded` to keep their updates apart. Size and alignment depend on the target.
- **Latency** `O(1)` describes queue work. CPU scheduling, cache misses, and contention affect elapsed time. The contended operations have no fixed retry bound.
- **Build environment** Use a Rust build with `std` and heap allocation. Treat internal layouts as implementation details and use the public handles as the interface.

The crate's benchmark report gives one-way SPSC latency estimates of 200 cycles at the median and 266 cycles at the 99.9th percentile on separate physical performance cores of an Intel Core Ultra 7 165U. The same report shows SPMC saturation throughput varying with the number of consumers. Use the measured workload, payload size, and CPU placement when interpreting either metric. [Queue benchmark methodology and results](https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-queue/BENCHMARKS.md)

## 5. How to use the crate

**Create the queue with `ring_buffer`, handle a failed send as a value you still own, and check disconnection separately from `pop`.**

Run each example as a standalone `main.rs` with the `nexus-queue` dependency available.

### Fill, recover, and drain an SPSC queue

**A request for three slots gives four, and a failed push returns the fifth value so it can be retried.**

```rust
use nexus_queue::spsc;

fn main() {
    let (orders, gateway) = spsc::ring_buffer::<u64>(3);
    assert_eq!(orders.capacity(), 4);

    for order in 1..=4 {
        orders.push(order).unwrap();
    }
    let pending = orders.push(5).unwrap_err().into_inner();
    assert_eq!(gateway.pop(), Some(1));
    orders.push(pending).unwrap();

    drop(orders);
    assert!(gateway.is_disconnected());
    let remaining: Vec<_> = std::iter::from_fn(|| gateway.pop()).collect();
    assert_eq!(remaining, [2, 3, 4, 5]);
}
```

### Merge reports from two producers

**Clone the producer so each worker can send to one collector.**

```rust
use nexus_queue::mpsc;
use std::thread;

fn main() {
    let (first, collector) = mpsc::ring_buffer(2);
    let second = first.clone();

    let first_worker = thread::spawn(move || first.push("first").unwrap());
    let second_worker = thread::spawn(move || second.push("second").unwrap());
    first_worker.join().unwrap();
    second_worker.join().unwrap();

    assert!(collector.is_disconnected());
    let mut reports: Vec<_> = std::iter::from_fn(|| collector.pop()).collect();
    reports.sort_unstable();
    assert_eq!(reports, ["first", "second"]);
}
```

The queue has room for both reports, so the example can wait for the workers before reading. Either worker can claim the first slot. While producers are active, `pop` can return `None` if a producer has claimed the next slot and has yet to publish its value.

### Distribute work to two consumers

**Clone the consumer so both workers can claim tasks from one shared queue.**

```rust
use nexus_queue::spmc;
use std::thread;

fn main() {
    let (network, first) = spmc::ring_buffer(2);
    let second = first.clone();
    network.push(10_u64).unwrap();
    network.push(20_u64).unwrap();
    drop(network);

    let first_worker = thread::spawn(move || first.pop().unwrap());
    let second_worker = thread::spawn(move || second.pop().unwrap());
    let mut packets = [first_worker.join().unwrap(), second_worker.join().unwrap()];
    packets.sort_unstable();
    assert_eq!(packets, [10, 20]);
}
```

Each worker takes one packet in this example. In a loop, one worker can claim several packets in a row. Processing completion order can differ from queue claim order.

### API quick reference

**Read each result as the outcome of one call and apply the application's retry, overload, or shutdown policy.**

| Need | API | Rule |
|---|---|---|
| Create a queue | `ring_buffer::<T>(requested)` | Rounds up to a power of two. Zero and rounding overflow panic. Capacity must also fit the available allocation. |
| Read usable slots | `capacity()` | Returns the rounded slot count on either handle. |
| Hand off a value | `push(value)` | `Ok(())` transfers ownership. `Err(Full(value))` returns it. Use `into_inner()` to recover it. |
| Take a value | `pop()` | `Some(value)` transfers ownership. `None` means the next item was unavailable to that call. |
| Observe a shutdown | `is_disconnected()` | A consumer can check whether all producers are gone. Once that check is true, keep popping to drain queued values. |
| Detect receiver loss | Producer `is_disconnected()` | SPSC detects the sole consumer's drop. SPMC detects the last consumer's drop. In MPSC the producer returns `true` only when it is the last remaining handle, so another producer clone can mask receiver loss. |

Treat `Full(value)` as a failed handoff. In SPMC a consumer may have claimed a slot and still be releasing it. MPSC also uses `Full(value)` when its internal retry loop detects disconnection. An enqueue can succeed after receiver loss if a slot is available, so use an application-level acknowledgment when delivery confirmation matters.

## 6. Capabilities and contracts

**Six specifications define the queue's behavior and bind each contract to the Rust API.**

| ID | Capability | Contract boundary |
|---|---|---|
| Q1 | [Construction and capacity](01-construction-and-capacity.md) | Create two typed handles, round and validate capacity, and reuse the allocated slots. |
| Q2 | [Single-producer single-consumer handoff](02-spsc-handoff.md) | One writer and one reader move values in insertion order and reuse slots on each pass around the ring. |
| Q3 | [Multi-producer single-consumer handoff](03-mpsc-handoff.md) | Clone producer handles, claim write positions, and publish values for one reader to take in slot order. |
| Q4 | [Single-producer multi-consumer handoff](04-spmc-handoff.md) | Clone consumer handles and let one reader claim each available value. |
| Q5 | [Push and pop outcomes](05-push-and-pop-outcomes.md) | Define ownership transfer, recovery through `Full<T>`, and temporarily unavailable reads. |
| Q6 | [Endpoint lifecycle and cleanup](06-endpoint-lifecycle-and-cleanup.md) | Define disconnection per endpoint, draining, and cleanup of values still queued when the buffer is destroyed. |

## 7. Source-to-capability traceability matrix

**The crate's implementation, tests, and benchmarks give each contract a place to verify its behavior.**

| Source or verification target | Capabilities | What to verify |
|---|---|---|
| `src/lib.rs` | Q2–Q5 | Public module exports and `Full<T>` value recovery. |
| `src/spsc.rs` | Q1, Q2, Q5, Q6 | Rounding, FIFO order, reusable slots, and cleanup. |
| `src/mpsc.rs` | Q1, Q3, Q5, Q6 | Producer cloning, contention, publication order, and last-handle detection. |
| `src/spmc.rs` | Q1, Q4, Q5, Q6 | Consumer cloning, unique claims, and producer shutdown. |
| `src/loom_impl.rs`, `tests/loom_*.rs` | Q2–Q6 | Loom varies thread schedules to check races, duplication, loss, and cleanup under alternate interleavings. |
| `tests/miri_tests.rs` | Q2–Q6 | Miri can detect invalid memory operations while running the covered push, pop, clone, and drop paths. |
| `benches/bench_*.rs` | Q2–Q4 | Queue handoff latency and throughput for the benchmark's workload and CPU placement. |

[Source and verification files at the reviewed revision](https://github.com/mbellary/nexus/tree/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-queue)

## 8. Use cases

**Choose the queue that matches the thread boundary and decide what the producer does when the consumer falls behind.**

| Use case | Queue | Application rule |
|---|---|---|
| Strategy sends orders to a gateway | SPSC | Preserve insertion order and surface a rejected handoff to the strategy. |
| Workers report events to a log writer | MPSC | Set a bounded retry or drop policy for logs and count dropped events if the policy permits loss. |
| Network thread feeds packet parsers | SPMC | Share independent packets among interchangeable workers and route ordered streams explicitly when required. |

## 9. Use case-to-capability matrix

**All three handoffs depend on bounded storage, value ownership, and endpoint lifecycle, with one topology-specific contract each.**

| Use case | Construction and capacity | Handoff | Push and pop outcomes | Lifecycle |
|---|---|---|---|---|
| Order handoff | Q1 | Q2 | Q5 | Q6 |
| Log aggregation | Q1 | Q3 | Q5 | Q6 |
| Packet parsing | Q1 | Q4 | Q5 | Q6 |
