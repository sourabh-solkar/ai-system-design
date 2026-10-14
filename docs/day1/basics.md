# System Design Basics

## High-Level Design (HLD)

The architecture of a system, built from components such as:

- Load balancers
- Application servers
- Databases
- Content delivery networks (CDNs)
- Message queues

## Low-Level Design (LLD)

The internal implementation of those components, covering details such as:

- Class structures
- Methods
- Database schemas
- Specific algorithms



## CAP Theorem

During a network partition, a distributed system keeps partition tolerance and chooses either consistency or availability.

```mermaid
flowchart TD
  partition(["Network partition"]) --> choice{"Keep consistency or availability?"}
  choice -->|"Consistency"| cpRefuse["CP: refuse the write or return an error"]
  choice -->|"Availability"| apAccept["AP: accept the write on the reachable side"]
  cpRefuse --> cpEnd(["Data stays consistent. The request is unavailable."])
  apAccept --> apEnd(["The request succeeds. The other side stays stale until it syncs."])
```

| System type | What happens during a partition? | Real-world analogy | Example databases |
| --- | --- | --- | --- |
| CP (Consistency + Partition tolerance) | Sacrifices availability. The system refuses the write or returns an error, because it cannot update the other partition yet. It blocks the user so the data cannot diverge. | A bank ATM: if it loses its connection to the vault network, it stops dispensing cash so the account cannot be overdrawn. | MongoDB, HBase, Redis |
| AP (Availability + Partition tolerance) | Sacrifices consistency. The system accepts the write on the reachable partition and returns success. Other partitions keep the old data until the network heals and they sync. | A social media feed: you can still post a comment. People on your side see it immediately. People on the other side see it after the servers sync. | |
