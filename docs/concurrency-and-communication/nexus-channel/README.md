# nexus-channel overview

**`nexus-channel` passes values between one sender and one receiver through a fixed number of slots and can wake either side when it can make progress.**

## 1. What the crate does

**The sender puts a value in a free slot, and the receiver takes the oldest value so that slot can be reused.**

Suppose a thread decoding market data sends events numbered 10, 11, and 12 to a strategy thread. The channel has two slots. Its *capacity* is the maximum number of values that can be waiting inside it. A channel with a fixed capacity is *bounded*.

| Action | Slot 0 | Slot 1 | What happens |
|---|---|---|---|
| Send 10, then 11 | 10 | 11 | Both values are accepted. |
| Try to send 12 | 10 | 11 | The channel is full. The sender gets 12 back. |
| Receive once | Free | 11 | The receiver gets 10 and frees slot 0. |
| Retry sending 12 | 12 | 11 | The sender wraps around to slot 0. |
| Receive twice | Free | Free | The receiver gets 11, then 12. |

The slots make a *ring buffer*, an array whose positions cycle back to the start. Values leave in the order they entered, called *first in, first out* (FIFO). One sender produces values and one receiver consumes them. This arrangement is *single-producer, single-consumer* (SPSC).

`try_send` and `try_recv` report the result of one attempt. `send` can wait for space, and `recv` can wait for data. A successful send moves ownership of the value into the channel. A successful receive moves ownership to the receiver.

## 2. When to use the crate

**Use it when two threads in one process exchange ordered values and either thread may wait for the other.**

| Requirement | What to use |
|---|---|
| One sender, one receiver, with sleeping waits during idle periods or bursts | Use `nexus-channel`. |
| Each thread checks several inputs or follows its own polling schedule | Use a direct queue matched to the number of producers and consumers. [nexus-queue overview](../nexus-queue/README.md) |
| Multiple senders or receivers share one channel | Use a channel that supports that topology. Each `nexus-channel` endpoint has one owner. |
| A task on an async runtime must wait | Use an async channel so the runtime can schedule other tasks on the same thread. |
| Producers and consumers run in separate processes | Use an interprocess transport. The ring buffer and wakeup state here live inside one process. |

- **Choose a full-buffer policy.** Use `send` when the producer can slow down. Use `try_send` when the producer must return to other work and decide what to do with the unsent value.
- **Check the latency budget.** A sleeping thread depends on the operating system to schedule it again. Measure wakeup latency on the target system when a missed deadline matters.

## 3. Where to use the crate

**Put the channel where ownership of an event crosses from the thread that decodes it to the thread that acts on it.**

```text
Market-data thread          Shared memory             Strategy thread
[Decode event] --- send --> [Bounded event slots] --- recv --> [Update state]
                     |                                  |
                     +-- waits when full                +-- waits when empty
```

Create the channel at startup and give each thread its *endpoint*, the handle for its side of the channel. Moving the endpoints across threads requires `T: Send`. In Rust, this means the message type can safely cross a thread boundary.

When the strategy thread falls behind, a full channel applies *backpressure*. A blocking `send` slows the decoder until the strategy frees a slot. If the decoder also reads a network feed, blocking it can delay the next read. For a socket-reading loop that must keep running, use `try_send` and apply the feed's overload policy to the returned value.

Size the buffer against the largest expected backlog and the time allowed to drain it. From an empty buffer, arrivals exceeding processing by 20,000 events per second for 2 ms add about 40 events. Requesting 40 slots gives 64 because construction rounds up to a power of two. Include any backlog already present.

## 4. Why to use the crate

**The channel reuses slots allocated at startup and only attempts to wake the peer on a successful transfer when the peer has marked itself as waiting.**

| Waiting phase | What the thread does | Cost to account for |
|---|---|---|
| Immediate attempt | Write to a free slot or read an occupied one. | Queue work per attempt is constant, `O(1)`. |
| Backoff | Retry after short pauses. The backoff can spin briefly or yield the CPU. | More retries can catch short gaps at the cost of more active waiting. The default is eight backoff iterations. |
| Park | Mark the thread as waiting, recheck the queue, and sleep if the operation still cannot proceed. | A wakeup can involve the operating system. Scheduling affects the time before the thread runs again. |

After a successful send or receive, the channel checks the other side's waiting flag and calls its wakeup mechanism if the flag is set. The flag is set before the final queue check, so the peer can signal a wakeup while the thread is preparing to sleep. Dropping an endpoint signals the peer after publishing disconnection.

- **Memory.** Queue slots scale with the rounded capacity and the size of `T`. Channel operations reuse the queue storage. Heap allocations made by a message type, such as a `String`, belong to that type.
- **Cache traffic.** A cache line is a block the CPU moves into or out of its cache as a unit. The sender and receiver waiting flags use `CachePadded` to separate frequently accessed state. The padding is target-dependent.
- **Timing.** The underlying queue does a fixed amount of work per attempt. Blocking operations can repeat attempts, and `recv_timeout` uses a waiting budget whose observed duration depends on thread scheduling.
- **Platform.** Use the Rust standard library (`std`) for this channel. The ring buffer and wakeup state are internal Rust data structures.

The upstream README reports a median of 665 cycles and a 99.9th percentile of 2,501 cycles for the channel on an Intel Core Ultra 7 155H with the threads pinned to physical cores and turbo disabled. The latency harness sends one value, waits for its echo, and halves the round-trip measurement to estimate one-way latency. The separate upstream benchmark report shows a run where Crossbeam had a lower 99th percentile. Use these results as workload-specific measurements. [Upstream README][crate-readme] · [Benchmark report][benchmarks] · [Latency harness][latency-harness]

## 5. How to use the crate

**Choose an operation by what the calling thread should do when the buffer is full, empty, or disconnected.**

In a Cargo binary project, add the dependency below to `Cargo.toml`. Run each example as `src/main.rs` with `cargo run`. The dependency tracks the source revision used for this overview.

```toml
[dependencies]
nexus-channel = { git = "https://github.com/mbellary/nexus.git", rev = "5135dde04ff0e7396423cb3a57be3e6c4e421dbc" }
```

### Hand values to another thread

**A buffer with one slot can carry several values in order because each receive frees the slot for the next send.**

```rust
use nexus_channel::channel;
use std::thread;

fn main() {
    let (tx, rx) = channel::<u64>(1);
    let producer = thread::spawn(move || {
        for event in [10, 11, 12] {
            tx.send(event).unwrap();
        }
        tx
    });

    for expected in [10, 11, 12] {
        assert_eq!(rx.recv().unwrap(), expected);
    }
    let _tx = producer.join().unwrap();
}
```

### Recover a value when the buffer is full

**A failed `try_send` returns the unsent value so the caller can retry or route it elsewhere.**

```rust
use nexus_channel::{TryRecvError, TrySendError, channel};

fn main() {
    let (tx, rx) = channel::<u64>(2);
    tx.try_send(10).unwrap();
    tx.try_send(11).unwrap();

    let pending = match tx.try_send(12) {
        Err(TrySendError::Full(value)) => value,
        other => panic!("expected a full buffer, got {other:?}"),
    };

    assert_eq!(rx.try_recv().unwrap(), 10);
    tx.try_send(pending).unwrap();
    assert_eq!(rx.try_recv().unwrap(), 11);
    assert_eq!(rx.try_recv().unwrap(), 12);
    assert!(matches!(rx.try_recv(), Err(TryRecvError::Empty)));
}
```

### Bound the receive wait

**A timeout lets a worker resume other work while its sender stays connected.**

```rust
use nexus_channel::{RecvTimeoutError, channel};
use std::time::Duration;

fn main() {
    let (tx, rx) = channel::<u64>(2);
    let wait = Duration::from_millis(5);
    assert!(matches!(rx.recv_timeout(wait), Err(RecvTimeoutError::Timeout)));

    tx.send(10).unwrap();
    assert_eq!(rx.recv_timeout(wait).unwrap(), 10);
}
```

### Drain after the producer stops

**Once the sender has stopped, read the queued values before treating disconnection as the end of the stream.**

```rust
use nexus_channel::{RecvError, channel};

fn main() {
    let (tx, rx) = channel::<u64>(2);
    tx.send(10).unwrap();
    tx.send(11).unwrap();
    drop(tx);

    assert!(rx.is_disconnected());
    assert_eq!(rx.recv().unwrap(), 10);
    assert_eq!(rx.recv().unwrap(), 11);
    assert!(matches!(rx.recv(), Err(RecvError)));
}
```

For concurrent shutdown, keep consuming while the producer can still be blocked in `send`. When shutdown races the last send, some receive paths can check for a value before the final send and observe disconnection afterward. If every queued value matters, confirm the producer has finished and drain again with `try_recv` before dropping the receiver.

### API quick reference

**Capacity describes how many values fit, and disconnection describes whether the peer endpoint still exists.**

| Need | API | Result or behavior |
|---|---|---|
| Create a channel | `channel(capacity)`, `channel_with_config(capacity, snooze_iters)` | Return one sender and one receiver. Capacity rounds up to a power of two. Zero or a capacity whose rounding overflows causes a panic. |
| Inspect either endpoint | `capacity()`, `is_disconnected()` | Return the rounded capacity or report whether the peer is gone. Buffered values can remain after the sender is gone. |
| Send and wait for space | `send(value)` | `Ok(())` when queued or `SendError(value)` on disconnection. |
| Attempt one send | `try_send(value)` | `Ok(())`, `Full(value)`, or `Disconnected(value)`. Recover a failed value with `into_inner()`. |
| Receive and wait for data | `recv()` | A value or `RecvError` on disconnection. |
| Receive with a waiting budget | `recv_timeout(duration)` | A value, `RecvTimeoutError::Timeout`, or `RecvTimeoutError::Disconnected`. |
| Attempt one receive | `try_recv()` | A value, `TryRecvError::Empty`, or `TryRecvError::Disconnected`. |

## 6. Capabilities and contracts

**The channel's capabilities cover how values are stored, transferred, waited for, and cleaned up.**

The specifications describe the observable behavior of `nexus-channel` 1.2.4 at the source revision used in the [example setup](#5-how-to-use-the-crate). Use the same dependency to run their Rust examples.

| ID | Capability | Contract summary |
|---|---|---|
| CH-01 | [Construction and capacity](01-construction-and-capacity.md) | Create one sender and one receiver. Reserve a fixed, rounded number of slots and choose the backoff iteration count. |
| CH-02 | [Send and receive](02-send-and-receive.md) | Preserve FIFO delivery. Use typed outcomes to report full, empty, or disconnected. A failed send returns the original value. |
| CH-03 | [Timed receive](03-timed-receive.md) | Try for a value and use the configured wait path with a deadline. Report expiry separately from peer disconnection. |
| CH-04 | [Waiting and wakeup](04-waiting-and-wakeup.md) | Retry briefly before parking. Recheck queue state before sleeping. A transfer can signal a waiting peer. |
| CH-05 | [Endpoint shutdown and cleanup](05-endpoint-shutdown-and-cleanup.md) | Dropping an endpoint wakes the peer. Buffered values can be drained after sender drop. Unread values are dropped when both endpoints are gone. |

## 7. Source-to-capability traceability matrix

**Trace each capability to the implementation and the checks that exercise its behavior.**

The source links refer to the revision used for this overview. Loom explores thread execution orders in a model. The channel's Loom test models the waiting-flag handshake without exercising the actual thread parker.

| Capability | Implementation | Verification targets |
|---|---|---|
| CH-01 | [Channel constructors][channel-source] and [SPSC ring buffer][queue-source] | `capacity_one`, `rapid_channel_creation`, and `capacity_rounds_to_power_of_two` in the SPSC queue. |
| CH-02 | [Endpoint methods and error types][channel-source] | `try_send_try_recv`, `fifo_ordering_cross_thread`, and `failed_send_returns_value`. |
| CH-03 | [`Receiver::recv_timeout`][timeout-source] | `recv_timeout_expires`, `recv_timeout_data_arrives`, and `recv_timeout_disconnect_while_waiting`. |
| CH-04 | [Endpoint wait and notify paths][channel-source] | `send_blocks_until_recv`, `recv_blocks_until_send`, [Loom handshake model][loom-test], and [ping-pong latency harness][latency-harness]. |
| CH-05 | [Endpoint drop paths][channel-source] and [shared ring-buffer cleanup][queue-source] | `recv_wakes_on_sender_drop`, `send_wakes_on_receiver_drop`, `recv_drains_before_error_when_sender_dropped`, and `values_dropped_on_channel_drop`. |

## 8. Use cases

**Put the channel between two dedicated threads when they need to hand off ordered values and can agree on how to handle waiting and shutdown.**

| ID | Scenario | How the channel fits |
|---|---|---|
| UC-01 | Feed decoder sends events to one strategy thread. | Send decoded events in order and let the strategy sleep during quiet periods. Use `try_send` when the decoder must keep reading the feed. |
| UC-02 | A calculation thread hands results to a worker in bursts. | Bound the number of waiting results. Let the producer wait for space and let the worker use `recv_timeout` to resume periodic housekeeping during idle periods. |
| UC-03 | A producer sends final records to a writer during graceful shutdown. | Let the writer keep receiving while the producer finishes. Confirm producer completion, drain the remaining records, and then close the writer. |

## 9. Use case-to-capability matrix

**Map each scenario to the contracts it relies on.**

| Use case | CH-01 Capacity | CH-02 Transfer | CH-03 Timed receive | CH-04 Wakeup | CH-05 Shutdown |
|---|---|---|---|---|---|
| UC-01 Feed to strategy | Bounds pending events | Preserves order and reports full | — | Wakes idle strategy | — |
| UC-02 Bursty results | Bounds the result backlog | Moves each result to the worker | Resumes housekeeping on expiry | Wakes producer when space opens | — |
| UC-03 Final records | — | Delivers queued records in order | — | Wakes a waiting peer | Signals closure and permits draining |

[crate-readme]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-channel/README.md
[benchmarks]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-channel/BENCHMARKS.md
[latency-harness]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-channel/benches/perf_channel_latency.rs
[channel-source]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-channel/src/lib.rs
[timeout-source]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-channel/src/lib.rs#L404
[queue-source]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-queue/src/spsc.rs
[loom-test]: https://github.com/mbellary/nexus/blob/5135dde04ff0e7396423cb3a57be3e6c4e421dbc/nexus-channel/tests/loom_channel.rs
