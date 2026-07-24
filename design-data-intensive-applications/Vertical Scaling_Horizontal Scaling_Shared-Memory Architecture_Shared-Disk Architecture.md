# Understanding Vertical Scaling, Horizontal Scaling, Shared-Memory Architecture, and Shared-Disk Architecture

## Overview

These four concepts are all related to **scaling systems**, but they describe different things.

There are **two categories**:

1. **Scaling strategies** – How do we increase the capacity of a system?
   - Vertical Scaling
   - Horizontal Scaling

2. **System architectures** – If multiple processors or servers exist, how do they share resources?
   - Shared-Memory Architecture
   - Shared-Disk Architecture

A simple way to remember them:

> **Vertical vs. Horizontal = How many machines do we use?**  
> **Shared Memory vs. Shared Disk = How do those machines/processors share resources?**

---

# Restaurant Analogy

Imagine you own a restaurant that has become extremely popular.

There are two ways to serve more customers.

## Option 1 — Buy a Bigger Kitchen

Instead of opening another restaurant, you expand your existing one.

You purchase:

- Bigger ovens
- More refrigerators
- More cooking stations
- More storage

You still have **one restaurant**, but it is much more powerful.

This is **Vertical Scaling**.

---

## Option 2 — Open More Restaurants

Instead of expanding one restaurant, you open several new locations.

Customers are distributed among them.

This is **Horizontal Scaling**.

---

# Vertical Scaling (Scale Up)

## Definition

Vertical scaling means:

> **Increase the resources of a single machine.**

Instead of adding more servers, you upgrade the existing server.

### Example

Before:

```text
Server A

CPU : 4 cores
RAM : 8 GB
Disk: 200 GB
```

After upgrading:

```text
Server A

CPU : 64 cores
RAM : 512 GB
Disk: 8 TB
```

You still have **one server**, but it is much more powerful.

---

## Advantages

- Easy to implement
- No application redesign
- Simpler management
- No distributed system complexity

---

## Disadvantages

- Hardware has physical limits
- Upgrades become increasingly expensive
- Single point of failure
- Downtime may be required during upgrades

---

# Horizontal Scaling (Scale Out)

## Definition

Horizontal scaling means:

> **Increase capacity by adding more machines.**

Instead of upgrading one server, you add additional servers.

---

### Example

Instead of:

```text
1 Server
```

You now have:

```text
Server A

Server B

Server C

Server D
```

A **load balancer** distributes incoming requests among them.

```text
           Users
              │
              ▼
      Load Balancer
      /     |      \
Server1 Server2 Server3
```

Each server handles part of the workload.

---

## Advantages

- Nearly unlimited scalability
- Better fault tolerance
- High availability
- Individual server failures usually do not stop the system

---

## Disadvantages

- More complex architecture
- Requires distributed system design
- Data synchronization becomes more difficult
- Network communication introduces additional complexity

---

# Shared-Memory Architecture

## Definition

A **Shared-Memory Architecture** consists of multiple processors (or CPUs) that all access the **same physical memory (RAM).**

Every processor can directly read and write the shared memory.

---

## Restaurant Analogy

Imagine three chefs working in the same kitchen.

There is only **one refrigerator**, and every chef uses it.

```text
Chef A
Chef B ---> Shared Refrigerator
Chef C
```

Everyone accesses the same storage.

---

## Computing Example

```text
        Shared Memory
     +------------------+
CPU1 |                  |
CPU2 |                  |
CPU3 |                  |
     +------------------+
```

All processors access the same RAM.

---

## Advantages

- Extremely fast communication
- Easy data sharing
- Simpler programming model
- No need to synchronize separate copies of data

---

## Disadvantages

- Shared memory becomes a bottleneck
- Difficult to scale to many processors
- Limited by the maximum size of shared RAM

---

# Shared-Disk Architecture

## Definition

In a **Shared-Disk Architecture**, every server has its own:

- CPU
- RAM

However, all servers access the **same storage (disk).**

---

## Restaurant Analogy

Each chef has a separate kitchen.

However, all kitchens share the same storage room.

```text
Kitchen A

Kitchen B ----> Shared Storage

Kitchen C
```

Each kitchen works independently but retrieves ingredients from the same place.

---

## Computing Example

```text
 Server A
 CPU
 RAM
    \
     \
      Shared Disk
     /
    /
 Server B
 CPU
 RAM
```

Memory is private.

Storage is shared.

---

## Advantages

- Easier data consistency
- Every server accesses the same files
- Simplifies storage management

---

## Disadvantages

- Shared storage can become a bottleneck
- Disk failures affect every server
- Servers must coordinate concurrent access

---

# Shared Memory vs. Shared Disk

## Shared Memory

```text
CPU1
CPU2
CPU3
  │
  ▼
Shared RAM
```

All processors use the same memory.

---

## Shared Disk

```text
Server1
CPU
RAM
   \
    \
 Shared Disk
    /
   /
Server2
CPU
RAM
```

Each server has its own memory, but storage is shared.

---

# Relationship Between These Concepts

Notice that these concepts answer different questions.

## Scaling

Scaling asks:

> **How do we increase system capacity?**

Possible answers:

- Vertical Scaling
- Horizontal Scaling

---

## Architecture

Architecture asks:

> **If multiple processors or servers exist, how do they share resources?**

Possible answers:

- Shared Memory
- Shared Disk

These are **different dimensions** of system design.

---

# Real-World Example: PostgreSQL

Suppose you initially have:

```text
One PostgreSQL Server

8 CPU Cores

32 GB RAM
```

Traffic increases.

## Option 1 — Vertical Scaling

Upgrade the server:

```text
64 CPU Cores

256 GB RAM
```

Still one server.

This is **Vertical Scaling**.

---

## Option 2 — Horizontal Scaling

Deploy four PostgreSQL servers.

Now multiple servers need access to the same data.

One possible design:

```text
Server1

Server2 -----> Shared Storage

Server3

Server4
```

This is a **Horizontal Scaling** solution using a **Shared-Disk Architecture**.

---

# Real-World Example: Google Search

Google does **not** rely on one enormous server.

Instead, it operates thousands of servers.

```text
Server1

Server2

Server3

...

Server100000
```

This is **Horizontal Scaling**.

Each server has:

- Its own CPU
- Its own RAM
- Its own local storage

Data is partitioned across many machines instead of relying on one shared memory or one shared disk.

This design eliminates bottlenecks and enables massive scalability.

---

# Comparison Table

| Concept | Main Idea | What Is Shared? | Typical Use |
|----------|-----------|-----------------|-------------|
| **Vertical Scaling** | Upgrade one machine | Nothing | Traditional applications, single-server databases |
| **Horizontal Scaling** | Add more machines | Depends on architecture | Cloud systems, distributed applications |
| **Shared-Memory Architecture** | Multiple processors share one memory | RAM | Multi-CPU servers (SMP systems) |
| **Shared-Disk Architecture** | Multiple servers share one storage system | Disk | Database clusters, storage clusters |

---

# Key Differences

## Vertical Scaling

- One machine
- More CPU/RAM/Disk
- Simple
- Limited scalability

---

## Horizontal Scaling

- Multiple machines
- Load distributed across servers
- Highly scalable
- More complex

---

## Shared-Memory Architecture

- Multiple processors
- One shared RAM
- Fast communication
- Limited scalability

---

## Shared-Disk Architecture

- Multiple servers
- Private CPU and RAM
- Shared storage
- Easier data consistency
- Storage can become a bottleneck

---

# Key Takeaways

- **Vertical Scaling** increases the power of **one machine**.
- **Horizontal Scaling** increases capacity by **adding more machines**.
- **Shared-Memory Architecture** allows multiple processors to use the **same RAM**.
- **Shared-Disk Architecture** allows multiple servers to use the **same storage** while keeping their own CPU and RAM.

Remember:

> **Vertical vs. Horizontal = How do we scale?**  
> **Shared Memory vs. Shared Disk = How do multiple processors or servers share resources?**
