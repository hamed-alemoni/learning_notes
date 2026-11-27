# Chapter 9: The Trouble with Distributed Systems
### Designing Data-Intensive Applications — 2nd Edition

Chapter 9 is one of the most important chapters for understanding distributed systems.

In Chapters 6, 7, and 8, you learned how to build distributed databases using **replication, sharding, and transactions**.

Chapter 9 asks a more fundamental question:

> What happens when the machines, networks, and clocks that these mechanisms depend on become unreliable?

The central lesson is:

**In a distributed system, you cannot safely assume that a machine is alive, a message will arrive on time, or two computers agree about the current time.**

Let's explore the mechanisms and problems in the chapter using practical examples.

---

# 1. The big picture

Imagine a distributed database with three servers:

```text
                  CLIENT
                     |
                     v
              +-------------+
              |   Server A  |
              |   Leader    |
              +-------------+
                /         \
               /           \
              v             v
      +-------------+  +-------------+
      |  Server B   |  |  Server C   |
      |  Follower   |  |  Follower   |
      +-------------+  +-------------+
```

Everything works perfectly until something unexpected happens.

For example:

- Server A stops responding.
- Server B's clock is five seconds behind.
- Server C receives messages several seconds late.
- Server A pauses for 30 seconds and then resumes.
- The network between A and B stops working, but both servers remain alive.

How can the system decide who should be leader?

How can it prevent two leaders from writing conflicting data?

How can it determine which event happened first?

These are the problems Chapter 9 investigates.

## Chapter 9 at a glance

| Topic | Fundamental problem | Important concept |
|---|---|---|
| Partial failures | Some components fail while others work | Fault tolerance |
| Unreliable networks | Messages can disappear or be delayed | Timeouts and retries |
| Failure detection | A slow server looks like a dead server | Failure detectors |
| Unreliable clocks | Different machines disagree about time | Clock synchronization |
| Event ordering | Timestamps don't necessarily reflect causality | Logical clocks |
| Process pauses | A paused process may resume with outdated authority | Leases |
| Distributed coordination | Multiple nodes may believe they own a resource | Fencing tokens |
| Byzantine faults | Nodes may send incorrect or contradictory information | Fault models |
| System correctness | How can we prove an algorithm works? | Safety and liveness |
| Testing | Rare faults can cause major failures | Fault injection |

---

# 2. Faults and partial failures

## 2.1 What is a partial failure?

On a single computer, we often imagine two states:

```text
Computer
   |
   +---- Working
   |
   +---- Failed
```

Distributed systems are different.

Imagine three servers:

```text
Server A: Working
Server B: Failed
Server C: Working
```

The system is neither completely working nor completely broken.

This is called a **partial failure**.

More importantly, Server A might not even know whether Server B has failed.

Perhaps B is alive but temporarily unreachable.

### Example

Suppose an application sends a request to Server B:

```text
Server A                    Server B
   |                           |
   |-------- Request --------->|
   |                           |
   |                           X
   |                       No response
   |
   |---- Timeout
```

What happened?

There are several possibilities:

1. The request never reached B.
2. B crashed before processing it.
3. B processed the request but crashed afterward.
4. B processed the request, but the response was lost.
5. B is simply taking longer than expected.

**A timeout does not tell you which situation occurred.**

This uncertainty is a fundamental property of distributed systems.

### Why does this matter?

Imagine the request was:

```text
Transfer $100 from Alice to Bob
```

Server A receives no response.

Should it retry?

If the original request was never processed, retrying is useful.

But if the original request succeeded and only the response was lost, retrying might transfer another $100.

This connects directly to Chapter 8:

**Transactions and idempotency help applications handle uncertain outcomes and retries.**

---

# 3. Unreliable networks

Most distributed systems communicate over asynchronous packet networks.

That means the network does not guarantee that a message will arrive within a particular amount of time.

## 3.1 Why TCP doesn't completely solve the problem

TCP provides mechanisms such as:

- Packet retransmission
- Ordering
- Error detection
- Flow control
- Congestion control

However, TCP cannot guarantee that the remote application successfully processed a request.

Consider:

```text
Client                  Server
   |                       |
   |------ Request ------->|
   |                       |
   |                  Process request
   |                       |
   |<------ Response ------X
   |
   | Timeout
```

Even though TCP handles packet-level reliability, the application still doesn't know whether the operation succeeded.

A TCP acknowledgment only confirms receipt at the transport layer, not successful completion of the application's operation.

### Practical solution

Use an application-level request ID.

For example:

```json
{
  "request_id": "abc-123",
  "operation": "transfer",
  "amount": 100
}
```

The server can record successfully processed request IDs transactionally.

If the same request arrives again, it can recognize the duplicate instead of executing the transfer twice.

This is an example of **idempotent request processing**.

---

# 4. Failure detection and timeouts

Suppose Server A sends a heartbeat to Server B every second.

```text
Time       Server B
---------------------
00:00      Responds
00:01      Responds
00:02      Responds
00:03      No response
00:04      No response
00:05      No response
```

Should A declare B dead?

Not necessarily.

B might be:

- Overloaded
- Paused by garbage collection
- Waiting for disk I/O
- Experiencing network congestion
- Actually crashed

The problem is that **a slow server and a failed server can look identical from another node's perspective**.

## 4.1 Choosing a timeout

Imagine two configurations:

| Timeout | Advantage | Disadvantage |
|---|---|---|
| 1 second | Detects suspected failures quickly | More false positives |
| 30 seconds | Fewer false positives | Slow failure detection |
| Adaptive | Adjusts to observed latency | More complex |

A false positive occurs when a healthy server is incorrectly classified as failed.

This can cause serious problems.

For example:

```text
Server A is slow
      |
      v
Cluster declares A dead
      |
      v
Server B takes over
      |
      v
A resumes working
      |
      v
Potentially two active leaders
```

This connects to **leader failover in Chapter 6**.

## 4.2 Adaptive failure detectors

Instead of always waiting a fixed number of seconds, some systems use historical response times.

For example:

```text
Normal response time: 20 ms

Observed delay: 30 ms
→ Probably fine

Observed delay: 500 ms
→ Suspicious

Observed delay: 5 seconds
→ Highly suspicious
```

One mechanism discussed in the chapter is the **Phi Accrual Failure Detector**.

It calculates a suspicion level based on the statistical distribution of heartbeat arrival times.

The important distinction:

**It estimates how suspicious a node's silence is; it does not prove the node is dead.**

---

# 5. Synchronous vs. asynchronous networks

This distinction explains why timeouts are so difficult.

## Synchronous network

Imagine a hypothetical network with guaranteed timing:

```text
Maximum network delay = 100 ms
Maximum processing time = 200 ms
```

The request and response together should take at most:

\[
T_{\max}=2(100)+200=400\text{ ms}
\]

If 400 ms passes without a response, you know some assumed guarantee has been violated.

## Asynchronous network

In a typical distributed system:

```text
Network delay: Unknown
Processing delay: Unknown
Scheduling delay: Unknown
```

There is no guaranteed upper bound.

A request that takes 10 seconds might still succeed.

Therefore, you cannot always distinguish a failed node from an extremely slow one.

### Why don't we use synchronous networks everywhere?

Predictable delays generally require reserving resources or tightly controlling scheduling.

That costs money and reduces flexibility.

Packet-switched networks share resources dynamically, which makes them efficient but introduces variable delays.

**The trade-off is resource utilization versus timing predictability.**

---

# 6. Unreliable clocks

Now we reach another major topic.

Imagine two servers:

```text
Server A clock: 10:00:05
Server B clock: 10:00:02
```

Both servers are running correctly, but their clocks disagree.

This is called **clock skew**.

Computer clocks are imperfect because hardware oscillators drift, synchronization takes time, and network delays introduce uncertainty.

## 6.1 Two types of clocks

| Feature | Time-of-day clock | Monotonic clock |
|---|---|---|
| Purpose | Determine calendar time | Measure elapsed time |
| Example | 2026-10-24 10:00:00 | 5.23 seconds elapsed |
| Can jump backward? | Yes | Normally no |
| Requires synchronization? | For accurate cross-node timestamps | No |
| Best for | Logs, timestamps, schedules | Timeouts, durations |
| Comparable across machines? | Approximately, subject to clock error | No |

### Python example

```python
import time

# Wall-clock timestamp
print(time.time())

# Monotonic timer
start = time.monotonic()

do_something()

elapsed = time.monotonic() - start

print(f"Elapsed: {elapsed} seconds")
```

For measuring durations and implementing timeouts, prefer monotonic clocks.

Why?

Because an NTP correction can cause the wall clock to jump.

For example:

```text
Wall clock:

10:00:05
10:00:06
10:00:03  <- clock corrected backward
10:00:04
```

A timeout based on this clock could behave incorrectly.

A monotonic clock is designed to avoid backward jumps.

---

# 7. Why timestamps cannot always determine event order

This is one of the most important connections between Chapters 6 and 9.

Suppose two database nodes accept writes.

```text
Real order:

1. Server A writes x = 1
2. Server B reads x = 1
3. Server B writes x = 2
```

Clearly, the second write happened after the first.

But their timestamps might be:

```text
Server A:
x = 1
timestamp = 10:00:05

Server B:
x = 2
timestamp = 10:00:04
```

Why?

Because B's clock is behind A's.

If the database uses **Last Write Wins (LWW)**, it may select:

```text
x = 1
```

and discard:

```text
x = 2
```

Even though `x = 2` is the causally later value!

### The fundamental problem

**Physical timestamps do not necessarily represent causal ordering.**

This is why logical clocks are useful.

## 7.1 Logical clocks

A logical clock does not measure actual time.

Instead, it tracks the relative order of events.

Conceptually:

```text
Event A: logical time 1
         |
         v
Event B: logical time 2
         |
         v
Event C: logical time 3
```

If B causally depends on A, a correctly implemented logical-clock protocol ensures B receives a greater logical timestamp.

Lamport clocks are one example.

However, a larger Lamport timestamp alone does not prove that two events are causally related. Vector clocks and version vectors can provide richer causal information.

### Comparison

| Physical clock | Logical clock |
|---|---|
| Measures time | Represents event ordering |
| Can drift | Uses logical counters or related metadata |
| Useful for timestamps | Useful for causal reasoning |
| Requires synchronization for cross-node accuracy | Does not require physical-clock synchronization |

---

# 8. Process pauses: when a server comes back too late

A process can stop executing temporarily without crashing.

Possible causes include:

- Garbage collection
- CPU scheduling
- Virtual machine suspension
- Disk I/O
- Memory swapping
- Operating system pauses

The dangerous part is that the process may resume without realizing how much time has passed.

## Example: an expired leader lease

Imagine Server A is the leader of a database shard.

It has a lease that expires in 30 seconds.

```text
Time 0:
Server A obtains leadership lease

Time 10:
Server A checks that its lease is valid

Time 11:
Server A pauses

Time 30:
Lease expires

Time 31:
Server B becomes leader

Time 45:
Server A resumes
```

Now we have a problem.

Server A might continue executing code based on its earlier lease check.

```text
Server A                 Server B
   |                        |
   | Leader                 |
   |                        |
   | PAUSED                 |
   |                        |
   |                    New leader
   |                        |
   | RESUMES                |
   |                        |
   | Writes data            | Writes data
   |                        |
   +------------------------+
        CONFLICT!
```

Server A is sometimes called a **zombie**: a former leaseholder that continues acting as though it still has authority.

This demonstrates an important rule:

**Checking that a lease is valid before an operation does not guarantee that the lease remains valid when the operation executes.**

Even checking the lease with a monotonic clock does not eliminate the possibility of a pause between checking and writing.

---

# 9. Distributed locks, leases, and fencing tokens

This is one of the most practical mechanisms in Chapter 9.

Suppose two workers process the same file.

We want only one worker to modify it at a time.

A common approach is a distributed lock.

```text
Worker A
    |
    v
Acquire distributed lock
    |
    v
Modify file
    |
    v
Release lock
```

But what if Worker A pauses and its lease expires?

Worker B might obtain the lock and start modifying the file.

When A resumes, both workers could modify it.

## 9.1 Why a distributed lock alone isn't enough

Consider:

```text
Worker A obtains lock
        |
        v
Worker A pauses
        |
        v
Lock expires
        |
        v
Worker B obtains lock
        |
        v
Worker B writes
        |
        v
Worker A resumes and writes
```

The lock service correctly transferred ownership.

Yet the protected resource might still be corrupted.

The solution discussed in the chapter is **fencing tokens**.

## 9.2 How fencing tokens work

Every time a worker acquires the lease, the lock service gives it a monotonically increasing token.

For example:

```text
Worker A acquires lock
Token = 33

Worker B later acquires lock
Token = 34
```

Every write includes the token.

```text
                   STORAGE SERVICE
                          |
                  Last token = 34
                          |
            +-------------+-------------+
            |                           |
            v                           v
     Worker A writes              Worker B writes
       Token = 33                   Token = 34
            |                           |
            v                           v
         REJECT                       ACCEPT
```

The storage system must enforce the fencing rule.

For example:

```python
def write_data(data, token):
    if token < highest_accepted_token:
        raise PermissionError("Stale fencing token")

    # Atomically validate the token and apply the write.
    save_data(data)
    highest_accepted_token = token
```

This is conceptual pseudocode: the check, update, and write must be coordinated atomically. Otherwise, concurrent requests could bypass the protection.

### Why is this powerful?

Because the storage system no longer needs to trust the worker's belief that it owns the lock.

Instead, it checks the worker's authority.

A delayed request from an old leaseholder can be rejected after a newer token has been accepted.

**Important limitation:** The resource must actually enforce fencing. Merely generating fencing tokens does not make writes safe.

---

# 10. Knowledge, truth, and majority decisions

Now we get to a deeper question:

> How can a server know that it is the leader?

Imagine a cluster of three servers:

```text
A
B
C
```

Server A believes it is the leader.

However, A loses network connectivity.

B and C cannot communicate with A.

They might decide that A has failed and elect B as the new leader.

```text
Network partition

       A
       |
       X
       |
   B ------- C
```

A might still be alive.

It might even believe that it is still the leader.

But the other servers have made a different decision.

## 10.1 The majority rules

Many distributed algorithms rely on a **quorum**.

A quorum is a sufficiently large group of nodes whose agreement is required for certain decisions.

The most common quorum is a majority.

| Cluster size | Majority required | Failures potentially tolerated |
|---|---:|---:|
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

For example, with five voting nodes:

```text
A  B  C  D  E
```

A majority requires three votes.

Why is this useful?

Because two majorities must overlap.

You cannot divide five nodes into two disjoint groups containing three nodes each.

This intersection is fundamental to many consensus protocols.

However, majority voting alone is not sufficient to implement safe leader election. The protocol must also define how votes, terms, and accepted decisions work.

We'll study those details in Chapter 10.

---

# 11. Byzantine faults

Until now, we've mostly assumed that nodes fail by crashing, pausing, or becoming unreachable.

But what if a node sends incorrect information?

For example:

```text
Server A tells B:
"Balance = 100"

Server A tells C:
"Balance = 500"
```

The messages contradict each other.

This is an example of the behavior considered in the **Byzantine fault model**.

A Byzantine node may behave arbitrarily, including sending contradictory information.

It does not necessarily have to be malicious. Software bugs, corruption, or other unexpected behavior can also cause incorrect messages.

## 11.1 Crash faults vs. Byzantine faults

| Crash fault | Byzantine fault |
|---|---|
| Node stops responding | Node may send arbitrary information |
| Other nodes notice missing responses | Other nodes may receive misleading responses |
| Relatively simpler to handle | More difficult to handle |
| Common assumption in database consensus | Important in adversarial or high-integrity environments |

For example:

A crashed server cannot respond to a request.

A Byzantine server might respond with a fabricated value.

Protocols designed to tolerate Byzantine faults generally require stronger assumptions and additional coordination.

The chapter also discusses weaker forms of incorrect behavior, such as corrupted data and invalid messages, which can sometimes be handled with checksums, validation, and other defensive techniques.

---

# 12. System models: defining what can go wrong

A distributed algorithm cannot guarantee correctness without assumptions.

For example, suppose every node fails permanently.

No algorithm can continue processing requests if no machines remain available.

Therefore, we need to define a **system model**.

A system model specifies the types of failures and timing behavior an algorithm must handle.

## 12.1 Timing models

| Model | Assumptions | Practical meaning |
|---|---|---|
| Synchronous | Bounded network delays, process pauses, and clock errors | Timing limits are guaranteed |
| Partially synchronous | Timing bounds usually hold, but may temporarily be exceeded | A useful model for many real systems |
| Asynchronous | No timing guarantees | Algorithms cannot depend on clocks or timeouts |

### Example

Imagine a message normally takes 20 milliseconds.

**Synchronous model**

```text
Guaranteed maximum = 100 ms
```

A message cannot legitimately take longer than that under the model's assumptions.

**Partially synchronous model**

```text
Usually: 20 ms
Sometimes: 5 seconds
```

Delays can temporarily exceed the normal bounds.

**Asynchronous model**

```text
Delay = Unknown
```

The algorithm cannot assume any maximum delay.

## 12.2 Node failure models

The chapter also distinguishes several types of node failures.

| Model | Behavior |
|---|---|
| Crash-stop | A node crashes and never returns |
| Crash-recovery | A node can crash and later restart |
| Fail-slow / gray failure | A node remains partly functional but performs poorly |
| Byzantine | A node can behave arbitrarily |

### Example: crash-recovery

```text
Server A starts
      |
      v
Processes requests
      |
      v
CRASH
      |
      v
Restarts
      |
      v
Recovers durable state
      |
      v
Processes requests again
```

The crash-recovery model typically assumes that durable storage survives the crash, while in-memory state is lost.

A particularly useful combination for reasoning about real distributed systems is:

**Partial synchrony + crash-recovery faults.**

---

# 13. Safety and liveness

This is one of the most important theoretical concepts in Chapter 9.

Distributed algorithms often need to satisfy two categories of properties:

1. Safety
2. Liveness

## 13.1 Safety

Safety means:

**Something incorrect must never happen.**

Examples:

- Two conflicting transactions must not both commit when doing so violates serializability.
- Two clients must not receive the same supposedly unique fencing token.
- A stale leader must not corrupt protected data.

Imagine a database that must never allow an account balance to become negative.

If a transaction violates that invariant, the safety property has been broken.

Safety violations can be identified at a particular point in an execution.

## 13.2 Liveness

Liveness means:

**Something desirable must eventually happen.**

Examples:

- A request eventually receives a response.
- A new leader is eventually elected.
- A transaction eventually completes.

Consider a cluster that loses its majority.

```text
5-node cluster

A  B  C  D  E

Only A and B are reachable.
```

The cluster might stop accepting writes that require majority agreement.

That can preserve safety.

But progress is temporarily unavailable.

If connectivity eventually returns, the system may resume processing requests.

## 13.3 Safety vs. liveness table

| Property | Safety | Liveness |
|---|---|---|
| Main question | Can something incorrect happen? | Will progress eventually happen? |
| Example | Never commit conflicting decisions | Eventually commit a valid request |
| Failure | Incorrect result | No progress |
| Common priority | Must hold despite allowed failures | May require recovery assumptions |

### Important insight

A distributed system may deliberately sacrifice availability during a network failure to preserve correctness.

For example:

```text
Network partition
        |
        v
No majority available
        |
        v
Reject writes
        |
        v
Avoid conflicting decisions
```

This is not necessarily a bug.

It can be an intentional safety guarantee.

---

# 14. Testing distributed systems

So far, we've discussed many failures that are difficult to reproduce:

- Network partitions
- Delayed messages
- Process pauses
- Clock drift
- Node crashes
- Concurrent operations

The chapter emphasizes that these situations should be tested deliberately.

## 14.1 Fault injection

Fault injection means deliberately introducing failures into a test environment.

For example:

```text
Normal system
     |
     v
Inject network delay
     |
     v
Observe timeout behavior
     |
     v
Restore network
     |
     v
Verify recovery
```

Another test might simulate a leader crashing during an operation.

The goal is not merely to check whether the application remains online.

It is also to verify that its data remains correct.

## 14.2 Deterministic simulation

Ordinary tests can miss concurrency bugs because the timing of events changes between executions.

A deterministic simulator gives the test control over events such as:

```text
1. Node A sends request
2. Delay request
3. Node B becomes leader
4. Deliver delayed request
5. Check whether stale write is rejected
```

This makes it possible to reproduce problematic event sequences.

It is especially useful for testing distributed algorithms because failures can occur in an enormous number of possible orders.

---

# 15. How Chapter 9 connects to Chapters 6, 7, and 8

Now let's connect everything you've studied.

| Earlier chapter | Mechanism | Chapter 9 problem | Why the connection matters |
|---|---|---|---|
| Chapter 6 | Leader-based replication | Network failures | Followers may incorrectly suspect the leader has failed |
| Chapter 6 | Failover | Process pauses | An old leader may resume after replacement |
| Chapter 6 | Last Write Wins | Clock skew | A causally newer write may have an older timestamp |
| Chapter 6 | Leaderless replication | Network partitions | Different replicas may be reachable at different times |
| Chapter 7 | Sharding | Partial failures | One shard may become unavailable while others work |
| Chapter 7 | Shard leadership | Leases and fencing | An outdated shard leader must not corrupt data |
| Chapter 8 | Transactions | Lost responses | A client may not know whether a transaction committed |
| Chapter 8 | Distributed transactions | Coordinator failure | Participants may be unable to determine the commit outcome |
| Chapter 8 | Isolation | Concurrent execution | Correctness must survive unexpected timing and interleavings |
| Chapter 8 | Distributed commit | Network delays | Coordination can block while preserving atomicity |

## A complete example

Imagine a distributed banking database.

It uses:

- Three shards to distribute accounts.
- Three replicas per shard.
- Transactions to transfer money between accounts.
- A leader for each shard.

Now consider this scenario.

### Step 1: A transaction begins

Alice transfers $100 to Bob.

Their accounts are on different shards.

```text
Alice account             Bob account
   Shard 1                  Shard 2
      |                        |
      +------ Transaction -----+
```

### Step 2: The transaction requires coordination

The database must ensure that the transfer is atomic.

Either both account updates commit, or neither does.

This is a Chapter 8 problem.

### Step 3: A network failure occurs

One participant stops responding.

The coordinator cannot immediately determine whether the participant has crashed or is simply delayed.

This is a Chapter 9 problem.

### Step 4: A leader is replaced

A replica is promoted to leader after the previous leader becomes unreachable.

This is a Chapter 6 problem.

### Step 5: The old leader resumes

The previous leader starts executing again.

Without appropriate protections, it might attempt operations using outdated authority.

This is where Chapter 9's fencing and leadership concepts become relevant.

### Step 6: The system must preserve correctness

The database must prevent conflicting leadership decisions and ensure that the transaction's atomicity and isolation guarantees remain intact.

This requires coordination mechanisms whose details are explored further in Chapter 10.

---

# 16. Final summary: mechanisms and problems

Here is a revision table covering the chapter.

| Concept | What it means | Practical response |
|---|---|---|
| Partial failure | Some components fail while others work | Design for independent failures |
| Unreliable network | Requests or responses may be lost or delayed | Timeouts, retries, idempotency |
| Failure detection | A slow node may look dead | Carefully chosen or adaptive timeouts |
| TCP limitations | Transport delivery is not application success | Application-level acknowledgments |
| Clock drift | Machines disagree about time | Synchronization and monitoring |
| Monotonic clock | Clock designed for measuring elapsed time | Use for timeouts |
| Logical clock | Represents relative event ordering | Track causality |
| Clock uncertainty | A timestamp is not perfectly precise | Use uncertainty bounds when needed |
| Process pause | A process stops and later resumes | Do not rely on timing assumptions |
| Distributed lease | Temporary ownership of a resource | Lease renewal and authority checks |
| Fencing token | Increasing token for successive owners | Reject stale operations |
| Quorum | Sufficient group of nodes for a decision | Coordinate decisions across nodes |
| Byzantine fault | Arbitrary incorrect node behavior | Stronger fault-tolerant protocols |
| System model | Explicit assumptions about failures | Reason about algorithm correctness |
| Safety | Incorrect outcomes never occur | Preserve invariants |
| Liveness | Progress eventually occurs | Specify recovery conditions |
| Fault injection | Deliberately introduce failures | Test recovery and correctness |
| Deterministic simulation | Control event ordering in tests | Reproduce concurrency failures |

## The five ideas you should remember

If you remember only five things from Chapter 9, remember these:

**1. A timeout does not mean failure.**  
It means you have not received a response within the expected time.

**2. Physical clocks cannot always determine event order.**  
Causality and timestamps are different concepts.

**3. A distributed lock does not automatically prevent stale operations.**  
Fencing tokens can protect resources from former leaseholders.

**4. Correctness and availability are different goals.**  
A system may need to stop making progress temporarily to avoid incorrect results.

**5. Distributed algorithms are correct only under defined assumptions.**  
You must understand the system model and the failures an algorithm is designed to tolerate.

### One final connection

The progression of the book is now becoming clearer:

```text
Chapter 6: Replication
    |
    | How do we maintain multiple copies?
    v
Chapter 7: Sharding
    |
    | How do we distribute large datasets?
    v
Chapter 8: Transactions
    |
    | How do we preserve correctness?
    v
Chapter 9: Distributed Systems Failures
    |
    | What assumptions can we actually trust?
    v
Chapter 10: Consistency and Consensus
    |
    | How can nodes coordinate despite these failures?
    v
Reliable Distributed Systems
```

**Chapter 9 explains why distributed systems are difficult. Chapter 10 builds on that foundation to explain how distributed algorithms can provide useful guarantees despite those difficulties.**

The explanation above follows the topics and examples in your uploaded Chapter 9 excerpt. Pasted text.txt
