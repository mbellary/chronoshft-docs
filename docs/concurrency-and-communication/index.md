# Concurrency & Communication

**Concurrency and communication primitives let parts of a system exchange work, state, and signals.**

Queues, channels, byte buffers, latest-value slots, and event notifications.

- **Application-controlled polling** Choose a bounded queue for the number of producers and consumers that share it. [nexus-queue overview](nexus-queue/README.md)
- **One sender and one receiver with wakeups** Choose a bounded channel that can put a waiting thread to sleep. [nexus-channel overview](nexus-channel/README.md)
- **Latest snapshot from one writer** Choose a slot when one or more readers can skip intermediate updates. [nexus-slot overview](nexus-slot/README.md)

## Nexus crate references

**These crates cover message handoffs, byte storage, event notifications, and latest-value exchange.**

- [nexus-channel](https://github.com/mbellary/nexus/tree/main/nexus-channel)
- [nexus-logbuf](https://github.com/mbellary/nexus/tree/main/nexus-logbuf)
- [nexus-notify](https://github.com/mbellary/nexus/tree/main/nexus-notify)
- [nexus-queue](https://github.com/mbellary/nexus/tree/main/nexus-queue)
- [nexus-slot](https://github.com/mbellary/nexus/tree/main/nexus-slot)
