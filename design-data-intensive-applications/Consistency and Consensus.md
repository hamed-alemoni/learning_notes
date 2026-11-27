# **Chapter 10: Consistency and Consensus**

*Designing Data-Intensive Applications, 2nd Edition*

Chapter 10 builds directly on Chapter 9. Chapter 9 explained why distributed systems are difficult: network delays, failures, clock differences, and processes that pause unexpectedly. Chapter 10 explores the guarantees and algorithms that help distributed systems behave correctly despite these problems.

The main question is:

**How can multiple computers behave as if they agree on the state of a system, even when they communicate over an unreliable network?**

We'll cover the chapter's main mechanisms using practical examples, especially databases and distributed services.

## **1. The big picture**

Imagine you're building a social media platform with three replicas of a database.

**Client**

Writes a new post or reads a value

**Distributed database**

Must decide how operations become visible

**Replica A**

Value: 42

**Replica B**

Value: 42

**Replica C**

Value: 41

The replicas disagree. Which value should a client see, and how should the system resolve the disagreement?

There are two related but distinct problems:

- **Consistency:** What guarantees do clients receive when reading and writing data?
- **Consensus:** How do multiple nodes agree on a decision, such as which value to commit or which node becomes leader?

Consensus is one way to implement strong consistency, but the two terms do not mean the same thing.

## **2. Linearizability: making operations look instantaneous**

Linearizability is one of the most important consistency models in this chapter.

It means that every operation should appear to take effect at a single point between its start and its completion, while respecting real-time ordering between non-overlapping operations.

In simpler terms:

**Once a write has completed, a later read must see that write or a newer value.**

### **Example: updating a score**

Suppose a game score is stored as `10`.

**Step 1: Write**

Client A changes the score from 10 to 11.

**Step 2: Write completes**

The database confirms that the score is now 11.

**Step 3: Another client reads**

Client B reads the score after the write completed.

**Linearizable result:** 11, or a newer value if another write has happened.

If Client B reads `10`, the system violates linearizability because the read began after the write had already completed.

However, if a read overlaps with the write, it may return either the old or new value, depending on when the operations take effect.

### **Where is linearizability useful?**

- Account balances and critical inventory checks
- Leader election and coordination
- Unique-name registration
- Distributed locks, when backed by appropriate ownership protections

Linearizability can be expensive in distributed systems because operations may need coordination between nodes, especially across regions.

## **3. Linearizability vs. serializability**

These two concepts sound similar but solve different problems.

|              | Linearizability                                   | Serializability                                            |
| ------------ | ------------------------------------------------- | ---------------------------------------------------------- |
| Main concern | Ordering in real time                             | Correctness of concurrent transactions                     |
| Applies to   | Individual operations or objects                  | Transactions                                               |
| Guarantee    | Completed operations respect real-time order      | Transactions behave as if executed sequentially            |
| Example      | A read after a completed write sees the new value | Two bank transfers don't create an invalid combined result |

A database can be serializable without being linearizable if it does not respect real-time ordering between transactions.

A system can also provide linearizable reads and writes without supporting multi-operation serializable transactions.

**Remember:** Linearizability is about real-time order; serializability is about transaction order.

## **4. Causal consistency: preserving cause and effect**

Linearizability is a strong guarantee, but not every application needs it.

Suppose you post this message:

```
Alice: I got the job!
Bob: Congratulations!
```

Bob saw Alice's post before replying.

The reply depends on the original post. This is a causal relationship.

Now imagine that a replica shows Bob's reply before Alice's post. Users see an effect before its cause.

That violates causal consistency.

Causal consistency guarantees that causally related operations are observed in an order consistent with their cause-and-effect relationship. Concurrent, unrelated operations do not necessarily need a single global order.

### **How it works conceptually**

**Event A:** Alice publishes a post

Bob observes A

**Event B:** Bob replies to Alice

Any observer who sees B must also see A first, or otherwise have the causal history needed to understand B.

Logical clocks, version vectors, and dependency tracking are among the mechanisms that can help systems preserve causal order.

### **Linearizability vs. causal consistency**

- Linearizability imposes a single real-time-respecting order on operations.
- Causal consistency preserves cause-and-effect order but allows unrelated concurrent operations to be observed in different orders.

Causal consistency can allow more availability and less coordination than linearizability in some architectures.

## **5. What if we need strong consistency?**

Suppose a user is registering a username.

Two users try to register `data_engineer` at almost the same time.

```
User A                    User B
   |                         |
   | Register name           | Register name
   | data_engineer           | data_engineer
   |                         |
   +------------+------------+
                |
                v
       Distributed database
                |
                v
       Exactly one succeeds
```

The system must prevent both users from successfully claiming the same name.

A common mechanism is an atomic **compare-and-set (CAS)** operation:

```
IF username does not exist:
    create username
    return success
ELSE:
    return failure
```

The check and insertion must be atomic. If they are separate operations, both requests could check that the username is available before either inserts it.

On one machine, CAS may be a hardware-supported atomic operation. Across multiple machines, implementing an equivalent guarantee requires coordination.

This brings us to consensus.

## **6. The CAP theorem: consistency, availability, and partitions**

CAP is often summarized as:

> During a network partition, a distributed system cannot guarantee both linearizable consistency and successful responses to every request.

Let's unpack that carefully.

Suppose a database has two replicas:

```
Replica A  ---- network partition ----  Replica B
```

Both replicas are alive, but they cannot communicate.

A client writes:

```
balance = 100
```

to A.

Another client reads from B.

What should B do?

- Return its old value, perhaps `80`, and remain responsive.
- Refuse or delay the read until it can safely establish the current value.

If B returns `80` after the write to A has completed, the read may violate linearizability.

If B refuses the read, it sacrifices availability for that request.

| Choice during a partition | Behavior                                                | Trade-off                                       |
| ------------------------- | ------------------------------------------------------- | ----------------------------------------------- |
| CP-style behavior         | Reject or delay operations that cannot be served safely | Some requests become unavailable                |
| AP-style behavior         | Continue serving operations using local data            | Clients may observe stale or conflicting values |

These are useful shorthand labels, not complete descriptions of every database's behavior.

**Important:** CAP does not mean you must choose consistency or availability all the time. It concerns what happens when a network partition prevents coordination. Outside a partition, a system may provide both linearizability and availability.

# **7. Consensus: getting multiple nodes to agree**

Now we reach the second major half of the chapter.

Consensus is the problem of getting multiple nodes to agree on a value or decision despite failures.

For example, a cluster may need to agree on:

- Which node is the leader
- Whether a write is committed
- The order of database updates
- Which configuration version is active
- Which worker owns a particular shard

The core problem is deceptively simple:

```
Node A proposes: value = 10
Node B proposes: value = 20
Node C proposes: value = 10

             |
             v

All correct nodes must agree on one
valid decision.
```

A consensus algorithm generally aims to provide these properties:

- **Agreement:** Nodes don't decide on conflicting values.
- **Validity:** A decided value must be allowed by the algorithm's rules.
- **Termination:** Nodes eventually decide, under the algorithm's stated assumptions.

The exact formulation varies by protocol, but these are the core ideas.

## **7.1 Why majority voting helps**

Consider a cluster of five voting nodes.

## **A**

Node

## **B**

Node

## **C**

Node

## **D**

Node

## **E**

Node

### **Majority = 3 of 5**

A decision requires at least three votes.

Why three?

Because any two groups of three nodes in a five-node cluster must overlap in at least one node.

That overlap helps prevent two disjoint groups from independently deciding conflicting outcomes, provided the consensus protocol correctly manages votes and prior decisions.

A five-node cluster can generally tolerate two unavailable voting nodes and still form a majority of three.

A three-node cluster generally tolerates one unavailable voting node.

But if the cluster loses its majority, it may stop accepting consensus-dependent writes. That is how it preserves safety rather than allowing two disconnected groups to make conflicting decisions.

## **8. Consensus vs. leader election**

Leader election and consensus are closely related, but they are not identical.

**Leader election** selects a node to coordinate work.

**Consensus** ensures that distributed nodes agree on decisions according to the protocol's rules.

Imagine a database cluster:

```
         Consensus protocol
                 |
                 v
       Elect a valid leader
                 |
                 v
       Leader orders writes
                 |
                 v
       Replicas apply writes
```

A simple election mechanism is not sufficient if two nodes can both believe they are the leader.

The system needs a protocol that prevents conflicting leadership decisions from corrupting the replicated state.

This is why Chapter 9's discussion of leases, pauses, and fencing tokens matters.

# **9. Shared logs and state machine replication**

One of the most practical ideas in the chapter is a **shared log**.

Instead of asking every replica to independently decide how to handle each write, the system agrees on an ordered sequence of operations.

For example:

```
Shared log
----------------------------------
1. Set balance = 100
2. Add 50 to balance
3. Subtract 20 from balance
----------------------------------
```

Each replica processes the same entries in the same order.

If the operations are deterministic and the replicas start from the same state, they can reach the same resulting state.

This approach is called **state machine replication**.

**Consensus establishes the log order**

**Replica A**

Applies 1 → 2 → 3

**Replica B**

Applies 1 → 2 → 3

**Replica C**

Applies 1 → 2 → 3

The log order is shared. Each replica applies the same deterministic operations to its own state.

This is useful for database replication, event-sourced systems, and stream processing.

A key distinction: replicas may temporarily be at different log positions, even when they agree on the committed prefix. Consensus determines which entries are safely committed; it does not guarantee that every replica has applied every entry at every instant.

# **10. Consensus algorithms: Raft and Paxos**

The chapter discusses several consensus algorithms, including Raft and Paxos.

They solve related problems but use different protocol designs.

| Algorithm   | Main idea                                                                       | Practical note                                                       |
| ----------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Paxos       | Repeatedly reaches agreement on values through proposal and acceptance phases   | A foundational consensus algorithm; often extended to maintain a log |
| Multi-Paxos | Optimizes repeated consensus decisions using stable leadership                  | Common practical approach to replicated logs                         |
| Raft        | Uses leader election, replicated logs, and commitment rules                     | Designed to be easier to understand and implement                    |
| Zab         | A protocol used by ZooKeeper to maintain a replicated state and ordered history | Closely associated with coordination services                        |

The chapter's practical emphasis is that many consensus systems provide a **shared log**, also called total-order broadcast.

That is more useful for a database than agreeing on only one isolated value, because a database needs to agree on a sequence of writes.

## **10.1 A simplified Raft-style example**

Imagine three nodes: A, B, and C.

**1. Elect a leader**

The voting nodes select A for the current term.

**2. Client submits a write**

A proposes a new log entry.

**3. Replicate the entry**

A sends the entry to B and C.

**4. Reach the commit condition**

The protocol establishes that the entry is committed.

**5. Apply the committed entry**

The replicas apply the write in log order.

This is a simplified illustration, not the full Raft protocol. Real implementations must handle terms, voting restrictions, log consistency, node restarts, and other edge cases.

### **What if the leader crashes?**

If the remaining nodes can form a majority, they can elect a new leader and continue.

If no majority is available, the cluster generally cannot safely commit new entries.

This is the safety-versus-availability trade-off from Chapter 9 appearing again.

# **11. The FLP result: why consensus is difficult**

The chapter discusses the famous FLP impossibility result.

In an asynchronous system, where messages can be delayed without a known upper bound, no deterministic consensus algorithm can guarantee that it always terminates if even one node may crash.

This does **not** mean consensus is impossible in practice.

It means that unconditional termination cannot be guaranteed under those assumptions.

Practical systems make progress by relying on additional conditions, such as:

- Timeouts to suspect failed nodes
- Periods when the network behaves sufficiently well
- Randomization in some algorithms
- Quorums and carefully designed protocol rules

These assumptions let systems make progress in ordinary conditions while preserving safety through many failures.

**The key distinction is safety versus guaranteed termination.** An algorithm can preserve agreement even when it temporarily cannot make progress.

# **12. Atomic commitment vs. consensus**

This connects Chapter 10 to the distributed transactions from Chapter 8.

Suppose a transaction writes to two shards:

```
Transaction T
      |
      +------ Shard A
      |
      +------ Shard B
```

The database needs to ensure that both shards commit, or neither does.

That is the atomic commitment problem.

**Two-phase commit (2PC)** is a traditional solution, but a coordinator failure can leave participants waiting for a decision.

Consensus can be used to replicate the coordinator's state and help the system recover from failures. Some distributed databases combine consensus replication with atomic commitment protocols to provide fault-tolerant distributed transactions.

The concepts are related, but they are not interchangeable:

- **Consensus:** Nodes agree on a decision or ordered log.
- **Atomic commitment:** All transaction participants agree to commit or abort the transaction.
- **2PC:** A protocol for coordinating that commit-or-abort decision.
- **Consensus-replicated transaction processing:** Can make the coordination infrastructure more fault tolerant.

This is one reason modern distributed databases often use consensus internally rather than relying on a single, unreplicated transaction coordinator.

# **13. Coordination services: ZooKeeper, etcd, and Consul**

The final practical topic is the use of dedicated coordination services.

These systems maintain small amounts of important shared state and provide coordination mechanisms.

Examples include:

- Apache ZooKeeper
- etcd
- Consul

They are commonly used for:

| Use case                 | Example                                                      |
| ------------------------ | ------------------------------------------------------------ |
| Leader election          | Choose the active scheduler                                  |
| Service discovery        | Find the current address of a service                        |
| Configuration management | Distribute configuration changes                             |
| Work allocation          | Assign shards or tasks to workers                            |
| Locks and leases         | Coordinate access to shared resources                        |
| Fencing                  | Help prevent stale owners from modifying protected resources |

These systems typically use consensus internally to maintain a reliable, ordered view of coordination state.

### **Example: assigning a shard**

Suppose a database has 1,000 shards and 10 worker nodes.

A coordination service maintains an assignment such as:

```
Shard 1  -> Worker A
Shard 2  -> Worker D
Shard 3  -> Worker B
...
Shard 1000 -> Worker C
```

If Worker D fails, the system can update the assignment and move its shards to other workers.

The coordination service is especially useful for relatively infrequent changes to cluster membership, leadership, and ownership. It is generally not intended to replace the primary database for extremely high-volume application writes.

# **14. How Chapter 10 connects to Chapters 6–9**

| Chapter                          | Main question                                 | Connection to Chapter 10                                                  |
| -------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------- |
| 6 — Replication                  | How do we keep copies of data?                | Consensus can establish the order of replicated writes                    |
| 7 — Sharding                     | How do we distribute data?                    | Consensus can coordinate leadership and shard ownership                   |
| 8 — Transactions                 | How do we preserve transactional correctness? | Consensus can make transaction coordination more fault tolerant           |
| 9 — Distributed systems failures | What can go wrong?                            | Consensus algorithms must account for delays, crashes, and partitions     |
| 10 — Consistency and consensus   | What guarantees can we provide?               | Linearizability, causal consistency, consensus, and coordination services |

## **One complete example: your distributed crawler platform**

Imagine you have multiple crawler workers and a database storing which channels need crawling.

```
               Coordination service
                         |
                 Assign work safely
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
         Worker A     Worker B     Worker C
             |           |           |
             +-----------+-----------+
                         |
                         v
                  Distributed DB
```

You want to guarantee that:

1. Two workers do not both believe they exclusively own the same task.
2. A worker that resumes after a long pause cannot overwrite work performed by a newer owner.
3. All replicas apply committed updates in the correct order.
4. A network partition does not cause two conflicting leaders to commit incompatible decisions.

Different mechanisms solve different parts:

- **Consensus:** establishes agreed decisions and log order.
- **Linearizability:** provides real-time guarantees for relevant reads and writes.
- **Leases:** provide temporary ownership.
- **Fencing tokens:** reject stale owners' operations when enforced by the resource.
- **Replication:** keeps copies of state across nodes.
- **Sharding:** distributes the workload.
- **Transactions:** protect data invariants.

The important architectural lesson is that these mechanisms complement each other; none replaces all the others.

# **15. Final revision table**

| Concept                   | Remember this                                                                                                               |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Linearizability           | Completed operations respect real-time order                                                                                |
| Causal consistency        | Cause-and-effect relationships are preserved                                                                                |
| Serializability           | Transactions behave as if executed sequentially                                                                             |
| CAP theorem               | During a partition, linearizability and availability for every request cannot both be guaranteed                            |
| Consensus                 | Nodes agree on decisions according to a protocol                                                                            |
| Quorum                    | A sufficient set of votes is required for a decision                                                                        |
| Raft                      | Leader-based consensus with a replicated log                                                                                |
| Paxos                     | Foundational consensus protocol family                                                                                      |
| Shared log                | Replicas process the same committed operations in the same order                                                            |
| State machine replication | Deterministic replicas apply the same ordered log                                                                           |
| FLP result                | Guaranteed termination is impossible under fully asynchronous assumptions with possible crashes for deterministic consensus |
| Atomic commitment         | Transaction participants agree to commit or abort                                                                           |
| Coordination service      | Maintains shared coordination state, such as leadership and assignments                                                     |

## **The mental model for Chapters 6–10**

## **6**

**Replication**

Keep multiple copies.

## **7**

**Sharding**

Distribute the data.

## **8**

**Transactions**

Protect correctness across operations.

## **9**

**Distributed failures**

Understand what can go wrong.

## **10**

**Consistency and consensus**

Define guarantees and coordinate decisions.

The biggest takeaway from Chapter 10 is this:

**Replication gives you copies, but consensus helps those copies agree on the decisions that matter. Linearizability defines a strong guarantee clients can observe, while causal consistency provides a weaker but often useful guarantee.**

These distinctions help you choose the right architecture instead of assuming every distributed database provides the same kind of consistency.
