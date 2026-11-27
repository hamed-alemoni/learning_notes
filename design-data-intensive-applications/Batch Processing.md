# **Chapter 11 — Batch Processing**

Chapter 11 explains how to process **huge amounts of data efficiently**, especially when the data is too large to handle in a single request or even on one machine.

The central idea is:

> Instead of processing data one request at a time and immediately returning a response, collect a large amount of data, process it in parallel, and produce a result.

Let's build the idea step by step, using a web crawler as our running example.

## **1. Online processing vs. batch processing**

The chapter starts by distinguishing two types of data processing.

**Online processing**

Response time matters

A user or service sends a request and expects a quick response.

**Request → Process → Response**

Usually milliseconds or seconds

Examples:

- A user searches for an Instagram account.
- An API retrieves a user's profile.
- A database executes a query.

  **Batch processing**

Throughput matters

A job processes a large dataset and produces an output.

**Large input → Process many records → Output dataset**

Minutes, hours, or sometimes days

Examples:

- Analyze 100 million Instagram posts.
- Calculate daily statistics for all channels.
- Train a machine learning model.

The key difference is the performance objective:

| Online                      | Batch                                              |
| --------------------------- | -------------------------------------------------- |
| Low latency                 | High throughput                                    |
| Individual requests         | Large datasets                                     |
| Fast response               | Efficient processing                               |
| Often read/write operations | Usually read-only input and newly generated output |

**Latency** means how long one operation takes.

**Throughput** means how much work the system completes in a given amount of time.

For example, an online API might need to return a result in 100 ms. A batch job might take two hours, but process 500 million records during that time.

### **Why does the book emphasize immutable input?**

A batch job typically reads existing input without modifying it and generates a new output from scratch.

Imagine you have these input files:

```
posts/
  posts_01.json
  posts_02.json
  posts_03.json
```

You run a job that calculates the most popular hashtags.

```
Input files
     |
     v
Batch processing job
     |
     v
hashtag_statistics/
```

Suppose your code has a bug and generates incorrect statistics.

You can fix the code and rerun the job using the same input files. You can also retain the previous output until the new result is verified.

The book calls the ability to recover from mistakes in code **human fault tolerance**.

This is a very useful property: you can experiment with processing logic without permanently damaging your source data.

## **2. Batch processing using Unix tools**

Before introducing distributed systems, the book demonstrates batch processing on a single machine.

Imagine you have an NGINX access log containing millions of requests:

```
192.168.1.10 - - [03/Nov/2026:07:00:00 +0000]
"GET /posts/123 HTTP/1.1" 200 3377

192.168.1.11 - - [03/Nov/2026:07:00:01 +0000]
"GET /posts/456 HTTP/1.1" 200 2500

192.168.1.12 - - [03/Nov/2026:07:00:02 +0000]
"GET /posts/123 HTTP/1.1" 200 3377
```

You want to find the five most frequently requested URLs.

The book uses this command:

```
cat access.log |
  awk '{print $7}' |
  sort |
  uniq -c |
  sort -r -n |
  head -n 5
```

Let's understand what each command does.

**1. Extract URLs**

```
awk '{print $7}'
```

Extracts the seventh field from each log line.

**2. Sort URLs alphabetically**

```
sort
```

Makes identical URLs appear next to each other.

**3. Count consecutive duplicates**

```
uniq -c
```

Counts how many times each URL appears.

**4. Sort by count, descending**

```
sort -r -n
```

Places the highest counts first.

**5. Return the first five**

```
head -n 5
```

For example, after counting:

```
3 /posts/123
1 /posts/456
5 /posts/789
```

After sorting by count:

```
5 /posts/789
3 /posts/123
1 /posts/456
```

The important lesson is that a large computation can be expressed as a **pipeline of smaller operations**.

### **Sorting vs. in-memory aggregation**

The book then compares two approaches.

**Approach A: In-memory aggregation**

A Python program can maintain a dictionary:

```
from collections import defaultdictcounts = defaultdict(int)for line in file:    url = line.split()[6]    counts[url] += 1
```

The dictionary stores each unique URL and its count.

**Approach B: Sorting**

Instead of maintaining a dictionary, sort all URLs so that identical URLs become adjacent, then count them.

| In-memory aggregation                 | Sorting                                         |
| ------------------------------------- | ----------------------------------------------- |
| Uses a hash table                     | Uses sorted records                             |
| Memory depends on unique URLs         | Can spill data to disk                          |
| Often faster when data fits in memory | Useful when working set is too large for memory |
| Random access to counters             | Mostly sequential disk access                   |

Why is sorting useful for large datasets?

Because sorting algorithms can divide data into smaller chunks, sort each chunk in memory, write them to disk, and then merge the sorted chunks.

This is an example of **external sorting**.

The connection to Chapter 4 is important: sequential disk access is often much more efficient than repeatedly accessing random locations.

## **3. Batch processing in distributed systems**

Eventually, one machine is not enough.

Imagine your crawler has collected 10 TB of posts. Your laptop cannot efficiently process all of that data.

You need multiple machines working together.

The book introduces an important analogy:

> A distributed batch processing framework is similar to a distributed operating system.

A normal operating system has:

- A filesystem to store data.
- A scheduler to allocate CPU resources.
- Processes that execute tasks.
- Communication mechanisms between processes.

A distributed batch processing framework has equivalent components:

| Operating system | Distributed batch system                    |
| ---------------- | ------------------------------------------- |
| Local filesystem | Distributed filesystem or object storage    |
| CPU scheduler    | Distributed job scheduler                   |
| Processes        | Distributed tasks                           |
| Pipes            | Network communication or intermediate files |

Let's examine these components.

### **3.1 Distributed filesystems**

A distributed filesystem stores files across multiple machines.

For example, suppose you have a 1 GB file. A distributed filesystem can divide it into smaller blocks and distribute those blocks across different machines.

[Big Data, HDFS, Spark Project Help](https://images.openai.com/static-rsc-4/ez55AP2Gc1E8wFy6DjWnANd1a-165hDwR2h7HQdKZomCK0W20C9VqkdmvkQj56IeNxd2y0jygJMS1glW6_cmmW29jkGfjpacpOtLONShIcSIT9JdKkQExernj6f7kTKprNfNEkF6fP74tT7FP-j2evFjZl8C9Ts-7rDEd6GH0ds?purpose=inline)

[codersarts.com](https://www.codersarts.com/post/big-data-hdfs-spark-project-help?utm_source=chatgpt.com)

For example:

```
                 1 GB file
                     |
          +----------+----------+
          |          |          |
        Block 1    Block 2    Block 3
          |          |          |
        Node A     Node B     Node C
```

The book discusses HDFS as an example.

Some important concepts:

- **DataNodes:** Machines that store data blocks.
- **NameNode:** Hadoop's service that maintains filesystem metadata, including where blocks are stored.
- **Replication:** Keeping multiple copies of blocks on different machines to tolerate failures.

This connects directly to Chapter 6.

Remember:

- Chapter 6: Replication makes data available despite failures.
- Chapter 11: Distributed filesystems use replication to protect large datasets and make them accessible to batch jobs.

The chapter also discusses **erasure coding**, which provides data recovery with less storage overhead than keeping several complete copies.

### **3.2 Distributed filesystems vs. object storage**

The book then explains object storage, such as Amazon S3.

An object store organizes data using:

```
Bucket + Object Key
```

For example:

```
s3://my-bucket/posts/2026/11/posts.json
```

Here:

- `my-bucket` is the bucket.
- `posts/2026/11/posts.json` is the object key.

An important distinction:

**Object stores do not necessarily have real directories.**

The apparent directory structure is usually just part of the object's key.

| Distributed filesystem                   | Object storage                               |
| ---------------------------------------- | -------------------------------------------- |
| Files and filesystem operations          | Objects with keys                            |
| Often supports rename and file locking   | Usually lacks atomic rename and file locking |
| Can support computation near stored data | Storage and computation are often separated  |
| Examples: HDFS, CephFS                   | Examples: Amazon S3, Google Cloud Storage    |

One more important point: object storage is generally designed for large objects and relatively large reads and writes, while traditional key-value stores are optimized for smaller values and low-latency access.

**Practical example:** You might store millions of crawler JSON files in S3 and run Spark jobs to analyze them. You don't necessarily need a traditional distributed filesystem.

## **4. Distributed job orchestration**

Now we have storage, but how do we actually execute jobs across multiple machines?

This is where job orchestration comes in.

The book explains three main components.

[High-Level Kubernetes Architecture | by Rajneesh Gupta | Medium](https://images.openai.com/static-rsc-4/tXRt_B1Dry687164CsXdEXahy3IDv6PTxnOP1YxXBcxOkNSrzD0gv-L6TFEDTCXeP1UX_R0EgNL4jfsZqDrW2i8FOISpbAD7dfSA6NVe2jnUgy2y7hpWS2pYfXQQF8nM-VkTCaGp5oYA9tlqm-iqOiSDdhauCGtUjTCTiOZiLfY?purpose=inline)

[medium.com](https://medium.com/%40gupta.rajneesh2010/high-level-kubernetes-architecture-c21df456b027?utm_source=chatgpt.com)

### **4.1 Task executors**

An executor runs tasks on individual machines.

For example, Kubernetes uses `kubelet` on each node.

Its responsibilities include:

- Starting assigned tasks.
- Monitoring their execution.
- Reporting their status.
- Managing resource allocation.
- Sending heartbeats to indicate that the node is alive.

### **4.2 Resource manager**

The resource manager maintains information about the cluster:

```
Node A:
  CPU: 16 cores
  Memory: 64 GB
  Status: Available

Node B:
  CPU: 32 cores
  Memory: 128 GB
  Status: Running tasks
```

It provides a global view of available resources and running tasks.

The chapter mentions etcd in Kubernetes and ZooKeeper in YARN as examples of technologies used to maintain cluster state.

### **4.3 Scheduler**

The scheduler decides where tasks should run.

Imagine you submit a job with 10 tasks, each requiring:

- 4 CPU cores.
- 8 GB RAM.
- A particular Docker image.

The scheduler examines available nodes and assigns tasks accordingly.

| Component        | Main responsibility               |
| ---------------- | --------------------------------- |
| Task executor    | Execute tasks                     |
| Resource manager | Track cluster resources and state |
| Scheduler        | Decide where tasks should run     |

### **Resource allocation: Fairness vs. efficiency**

The book gives an interesting example.

Imagine a cluster with five machines and 160 CPU cores.

Two jobs arrive, and each requests 100 cores.

But the cluster only has 160 cores!

What should the scheduler do?

There are several possibilities:

1. Give each job 80 cores and let both progress.
2. Run the first job completely, then the second.
3. Reserve resources until all requested resources become available.
4. Preempt some running tasks to make room for another job.

Each option has disadvantages.

For example:

- Running both jobs may make both finish later.
- Running one job first may delay the other.
- Reserving resources can leave machines idle.
- Preempting tasks wastes some previous computation.

The book explains that optimal resource allocation is an NP-hard problem, so real schedulers use heuristics such as FIFO, Dominant Resource Fairness (DRF), priority queues, and bin-packing algorithms. 【Source: Chapter 11, pp. 461–463.】

### **4.4 Workflows and DAGs**

A single batch job is often not enough.

You might have multiple jobs where the output of one becomes the input of another.

This is called a **workflow**, commonly represented as a Directed Acyclic Graph (DAG).

[Apache Airflow Explained: A Simple Guide for Data Engineers | by Patharjay | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/odOmCFt95eEtOxhaFDxWW_fz2-o5dAPLL97x2X3V0NnFS77oRZXDy8ETaOtWdDMD2eubxV69T7-MSCVafWYVbEa12nY5lur33l9ovTzQSHv10n1eSMteP1y72PEr6Pe9eWEytYKeGYBgvzGADGrQoj24BKhsH1u0-NBqfh9e5fw?purpose=inline)

[medium.com](https://medium.com/%40patharjay20/apache-airflow-explained-a-simple-guide-for-data-engineers-5450302fb304?utm_source=chatgpt.com)

For example, consider this pipeline:

```
Collect Posts
     |
     v
Clean Data
     |
     v
Extract Hashtags
     |
     v
Calculate Statistics
     |
     v
Generate Report
```

Each box is a separate job, and arrows represent dependencies.

The next job should usually execute only after its required inputs are ready.

Tools such as:

- Apache Airflow
- Dagster
- Prefect

help manage these workflows.

**Important distinction:** Kubernetes schedules workloads and manages resources. Airflow, Dagster, and Prefect can manage dependencies between data-processing jobs. They solve related but different problems.

### **4.5 Backpressure**

The book also introduces backpressure.

Imagine one task produces data faster than the next task can consume it.

```
Producer  ───────────>  Consumer
 Fast                     Slow
```

Eventually, the buffer between them fills up.

The producer must slow down or wait until the consumer processes some data.

This is called **backpressure**.

It prevents a fast producer from overwhelming a slow consumer.

## **5. Handling failures in batch processing**

Distributed systems fail. Nodes crash, networks disconnect, and tasks may be terminated by the scheduler.

Why is batch processing relatively easy to recover?

Because the input is generally immutable and the output is generated from scratch.

Suppose a job has 100 tasks:

```
Task 1  ✓
Task 2  ✓
Task 3  ✓
Task 4  ✗
Task 5  ✓
...
Task 100 ✓
```

A good framework doesn't need to restart all 100 tasks.

It can retry Task 4 on another machine.

The book describes several approaches:

| System    | How it handles intermediate data                                            |
| --------- | --------------------------------------------------------------------------- |
| MapReduce | Writes intermediate data to distributed storage                             |
| Spark     | Keeps intermediate data in memory or local disk and can recompute lost data |
| Flink     | Uses periodic checkpoints                                                   |

The important trade-off is between reliability and performance.

- Writing intermediate data to distributed storage is reliable but can be expensive.
- Keeping intermediate data in memory is faster but requires recovery mechanisms.
- Checkpointing saves progress so that the system can recover without recomputing everything.

This connects to Chapter 9: distributed systems must assume that individual components can fail.

## **6. MapReduce**

Now we reach one of the most important concepts in the chapter.

**MapReduce is a programming model for processing large datasets in parallel.**

It divides processing into two main functions:

- Map
- Reduce

Let's use our crawler data again.

Suppose we have these posts:

```
Post 1: AI, Python
Post 2: Python, Data
Post 3: AI, Data
Post 4: AI, Python
```

We want to count how many times each hashtag appears.

### **Step 1: Map**

The mapper processes each input record independently and produces key-value pairs.

For example:

```
Post 1:
  (AI, 1)
  (Python, 1)

Post 2:
  (Python, 1)
  (Data, 1)

Post 3:
  (AI, 1)
  (Data, 1)

Post 4:
  (AI, 1)
  (Python, 1)
```

Notice that the mapper doesn't need to know what other records contain.

This independence allows many mappers to run in parallel.

### **Step 2: Shuffle and sort**

The framework groups all records with the same key together.

```
AI     → [1, 1, 1]
Python → [1, 1, 1]
Data   → [1, 1]
```

### **Step 3: Reduce**

The reducer aggregates the values:

```
AI     → 3
Python → 3
Data   → 2
```

[Word Count — ADMICloud  documentation](https://images.openai.com/static-rsc-4/TSlTBxfcUFqEQ-qlT8b1xzOGpt1Cc-PSXsZ9VP4IL42kvKVJGULjWaLkxxDtsiF-jz4rs3pbVFBazIjGXDM6L_OLkNozSUkF9hvOrDTeaN9ME110C2y-LezPU91777XCJmlWP81qL1jO2kgKdfNM02lFAuLq_E3KlSOe0TuHEOk?purpose=inline)

[admicloud.github.io](https://admicloud.github.io/www/wordcount.html?utm_source=chatgpt.com)

The whole process can be represented as:

**Input records**

Four posts

**MAP**

Extract hashtag → (hashtag, 1)

**SHUFFLE & SORT**

Group values by hashtag

**REDUCE**

Sum values for each hashtag

**Output**

```
AI: 3
Python: 3
Data: 2
```

### **Why is MapReduce good for parallel processing?**

The mapper processes records independently.

For example:

```
Machine A → Posts 1–1000
Machine B → Posts 1001–2000
Machine C → Posts 2001–3000
```

Each machine produces key-value pairs.

The framework then groups values with the same key so that the correct reducer can process them.

This design makes it possible to distribute a large computation across many machines.

### **MapReduce and functional programming**

The book connects MapReduce to functional programming.

The important principle is avoiding shared mutable state.

If each mapper processes its input independently, the framework can safely run multiple mapper instances in parallel.

It can also retry a failed mapper using the same input.

This is one reason MapReduce is naturally suitable for distributed computation.

## **7. Dataflow engines: Spark and Flink**

MapReduce was influential, but it has limitations.

One major problem is that traditional MapReduce writes intermediate results to distributed storage between jobs.

That creates additional disk and network overhead.

Modern dataflow engines, such as Apache Spark and Apache Flink, address these limitations.

The key difference:

**MapReduce typically divides a workflow into separate jobs, while dataflow engines can execute an entire workflow as one connected computation.**

Consider this pipeline:

```
Read Posts
    |
    v
Filter Posts
    |
    v
Extract Hashtags
    |
    v
Group By Hashtag
    |
    v
Count
```

A dataflow engine can optimize the whole pipeline.

For example:

- Combine multiple operations into one task.
- Avoid unnecessary sorting.
- Keep intermediate data in memory.
- Reuse running processes.
- Start downstream operators when their input is ready.
- Optimize where tasks execute to reduce network transfers.

| MapReduce                                               | Dataflow engines                                     |
| ------------------------------------------------------- | ---------------------------------------------------- |
| Separate map and reduce stages                          | Flexible operator pipelines                          |
| Often writes intermediate output to distributed storage | Can retain intermediate data in memory or local disk |
| More rigid programming model                            | More flexible operators                              |
| Higher I/O overhead in many workflows                   | Often more efficient execution                       |

The chapter's important point is not that MapReduce is useless. It is that dataflow engines provide a more flexible and optimized way to express complex processing workflows. 【Source: Chapter 11, pp. 466–468.】

## **8. Shuffling data**

This is one of the most important concepts to understand in Chapter 11.

The word *shuffle* might sound like randomly rearranging data.

But in distributed batch processing, shuffle generally means:

> Redistributing data across machines so that records with the same key end up together, often in sorted order.

Let's say three machines process different parts of our crawler dataset.

Initially:

```
Machine A:
  AI, Python

Machine B:
  Python, Data

Machine C:
  AI, Data
```

We want all records for `AI` to go to one reducer, all records for `Python` to another, and so on.

The framework typically uses a hash of the key to determine the destination reducer.

For example:

```
hash("AI")     → Reducer 1
hash("Python") → Reducer 2
hash("Data")   → Reducer 3
```

Then:

```
Reducer 1: AI, AI
Reducer 2: Python, Python
Reducer 3: Data, Data
```

[Hadoop Programming - MapReduce, Input, Output, Serialization, Job | PDF](https://images.openai.com/static-rsc-4/y6RgmYv4a2Zf9w-N5pKbQ0-kN_M-f00hSa5GMOP1p1HUnZF1q-rNQn6VDFFEizjLUM8zkyc3qxkBfW82c5PI4acrx3Xb-dcey30pmiby8bZjZuDdEZKaBb8RjeK2Cr3wHvpcr3ym_t6n4bSTjw-Ihciqhx-fS9QEI63PsmNNUR4?purpose=inline)

[slideshare.net](https://www.slideshare.net/slideshow/hadoop-programming-mapreduce-input-output-serialization-job/269818746?utm_source=chatgpt.com)

The book explains the mechanics:

1. Each mapper generates key-value pairs.
2. It partitions records according to their destination reducer.
3. It sorts records within each partition.
4. Reducers fetch their corresponding partitions from every mapper.
5. Reducers merge the sorted files.
6. Records with identical keys become adjacent and can be processed together.

### **Why is shuffle expensive?**

Because data often needs to move across the network.

If a dataset is very large, moving and sorting it can consume significant network bandwidth, disk I/O, and CPU resources.

This is why modern systems optimize shuffle operations heavily.

### **Connection to Chapter 7: Sharding**

This is an important connection.

Chapter 7 explains how to distribute data among nodes using partition keys and hashing.

Shuffle uses a similar idea, but for an intermediate computation.

- Chapter 7: Distribute stored data.
- Chapter 11: Redistribute processing data so that related records can be processed together.

## **9. Joins and grouping**

Why do we need shuffle?

One of its most important applications is joining large datasets.

Imagine you have two datasets:

**Dataset A: User activity**

| User ID | Page   |
| ------- | ------ |
| 1       | /home  |
| 1       | /posts |
| 2       | /home  |
| 3       | /about |

**Dataset B: User profiles**

| User ID | Age |
| ------- | --- |
| 1       | 25  |
| 2       | 30  |
| 3       | 20  |

You want to know which pages are visited by users of different ages.

This requires a JOIN on `user_id`.

In SQL:

```
SELECT
    activity.page,
    users.age
FROM activity
JOIN users
    ON activity.user_id = users.user_id;
```

But imagine both datasets contain billions of records and are distributed across hundreds of machines.

How can we perform this join?

### **Sort-merge join using shuffle**

The solution described in the chapter is:

1. The activity mapper emits `(user_id, page)`.
2. The user-profile mapper emits `(user_id, age)`.
3. Shuffle groups records by `user_id`.
4. The reducer receives the profile and activity records for that user.
5. The reducer joins them.

For example:

```
User ID 1:
  Age: 25
  Pages: /home, /posts

User ID 2:
  Age: 30
  Pages: /home

User ID 3:
  Age: 20
  Pages: /about
```

Now the reducer can produce:

| User ID | Page   | Age |
| ------- | ------ | --- |
| 1       | /home  | 25  |
| 1       | /posts | 25  |
| 2       | /home  | 30  |
| 3       | /about | 20  |

This is called a **sort-merge join** because records are sorted by their join key and then merged.

### **What about GROUP BY?**

The same mechanism can implement aggregation.

For example:

```
SELECT
    page,
    COUNT(*)
FROM activity
GROUP BY page;
```

The shuffle groups all records with the same page together. Reducers then calculate the count.

So remember:

- JOIN brings related records together.
- GROUP BY brings records with the same grouping key together.
- Shuffle is one of the mechanisms that makes both possible at scale.

## **10. SQL and the convergence of batch processing and data warehouses**

The chapter explains that batch processing systems have increasingly adopted SQL.

Historically:

- Data warehouses focused on SQL and analytical queries.
- MapReduce focused on general-purpose distributed computation.

Today, these worlds overlap.

Systems such as:

- Apache Spark
- Apache Flink
- Trino
- Google BigQuery
- Snowflake

support sophisticated analytical processing.

Why is SQL useful?

Instead of manually implementing mappers, reducers, and joins, you can write:

```
SELECT
    hashtag,
    COUNT(*) AS total
FROM posts
GROUP BY hashtag
ORDER BY total DESC;
```

The query engine translates SQL into an execution plan.

It can then optimize that plan by choosing suitable join algorithms, changing join order, and deciding where to perform operations.

However, SQL is not ideal for every workload.

For example:

- Complex machine learning tasks.
- Iterative graph algorithms such as PageRank.
- Image, audio, and video processing.
- Specialized row-by-row computations.

These may need more general-purpose processing frameworks.

# **11. How Chapter 11 connects to previous chapters**

This is the most important part for building a complete mental model of DDIA.

| Chapter                          | Main question                        | Connection to Chapter 11                                                |
| -------------------------------- | ------------------------------------ | ----------------------------------------------------------------------- |
| 6 — Replication                  | How do we maintain copies of data?   | Distributed filesystems replicate blocks for fault tolerance.           |
| 7 — Sharding                     | How do we distribute data?           | Batch jobs partition datasets and shuffle records between machines.     |
| 8 — Transactions                 | How do we preserve correctness?      | Batch jobs often avoid modifying source data and regenerate outputs.    |
| 9 — Distributed systems problems | How do we handle failures?           | Batch frameworks retry failed tasks and use checkpoints.                |
| 10 — Consistency and consensus   | How do distributed nodes coordinate? | Orchestrators maintain cluster state and coordinate task execution.     |
| 11 — Batch processing            | How do we process huge datasets?     | Parallel execution, MapReduce, dataflow, shuffle, joins, and workflows. |

## **12. A practical architecture for your crawler platform**

Let's put everything together.

Imagine your crawler collects 100 million posts every day.

You want to:

- Calculate hashtag statistics.
- Identify popular channels.
- Detect duplicate content.
- Generate daily reports.
- Prepare datasets for machine learning.

A possible architecture:

[How Drop used the Amazon EMR runtime for Apache Spark to halve costs and get results 5.4 times faster | AWS Big Data Blog](https://images.openai.com/static-rsc-4/A6tX55u-uw811cBjLbggiEdrKMi6i0LoAeNHMlamrQUn0PL4aIQiLhirXtLRZWhXfZxQvGWmNrmDrmHSBj1B7eZbsLow_JIa4UaZphuA-Uq4osNyWTZ76VCtn0aNEjUklmbRPmQd5GgRXkUpneMdxKgkXQFxAA6QTg7YrxW0KPU?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/big-data/how-drop-used-the-amazon-emr-runtime-for-apache-spark-to-halve-costs-and-get-results-5-4-times-faster/?utm_source=chatgpt.com)

```
             Crawler Services
                    |
                    v
            Raw Data Storage
              (S3 / MinIO)
                    |
                    v
          Workflow Orchestrator
             (Airflow)
                    |
          +---------+---------+
          |                   |
          v                   v
      Clean Data         Extract Features
          |                   |
          +---------+---------+
                    |
                    v
             Spark / Flink
                    |
              Shuffle / Join
                    |
                    v
           Aggregated Results
                    |
             +------+------+
             |             |
             v             v
        Elasticsearch   Data Warehouse
             |             |
             v             v
          Search         Analytics
```

This is not the only possible architecture, but it demonstrates how the concepts in the chapter fit together.

## **13. The five concepts I would prioritize**

If you want to understand Chapter 11 deeply, focus on these:

1. **Batch processing:** Processing large datasets with throughput as the main performance objective.
2. **Distributed storage and orchestration:** How data is stored and how tasks are scheduled across machines.
3. **MapReduce:** The map, shuffle, and reduce programming model.
4. **Dataflow engines:** How Spark and Flink optimize entire processing workflows.
5. **Shuffle:** How distributed systems bring related records together for joins and aggregations.

The most important mental model:

## **Chapter 11 in one sentence**

A large dataset is divided into smaller pieces, processed in parallel across machines, redistributed when necessary, and combined to produce a new result.

**Map** → Extract or transform records.

**Shuffle** → Redistribute records by key.

**Reduce** → Aggregate or combine related records.

**Dataflow** → Optimize multiple processing stages as one workflow.

## **Check your understanding**

Try answering these three questions. They will help reveal whether you've understood the underlying mechanisms rather than just memorized the terminology.

**Chapter 11 mini quiz**

3/3 answered

**1. Why does MapReduce need a shuffle phase?**

To randomly reorder all records

To ensure records with the same key reach the same reducer

To replicate every input file

To execute all mappers sequentially

**Correct**

Shuffle partitions and redistributes mapper output so that records with the same key are processed together.

**2. What is the main advantage of a dataflow engine over traditional MapReduce?**

It eliminates all network communication

It always stores all data in RAM

It can optimize and execute multiple processing stages as one workflow

It does not need a scheduler

**Correct**

Dataflow engines can pipeline operators, reduce intermediate I/O, and optimize the workflow as a whole.

**3. You need to join two enormous datasets using user_id. Why is shuffle useful?**

It sends all records to one machine

It groups records with the same user_id so they can be joined

It removes duplicate users automatically

It converts the datasets into SQL

**Correct**

The shuffle ensures that the records needed for each user_id join arrive at the same reducer.

**Your score: 3/3**

Try again

My recommendation: before moving to Chapter 12, make sure you understand **shuffle, sort-merge join, and the difference between MapReduce and dataflow engines**. These concepts are foundational for understanding how large-scale data processing systems actually work.
