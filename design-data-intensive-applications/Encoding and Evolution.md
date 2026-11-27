This part of DDIA is basically answering one big question:

> **When data moves between different parts of a system, how does it move, and how do we keep different versions of the software compatible?**

The chapter discusses **4 important ways data can flow**:

1. Through a **database**
2. Through **services/APIs** such as REST and RPC
3. Through **workflows**
4. Through **events/messages** using a message broker

It also connects these ideas to **schema evolution, forward/backward compatibility, load balancing, and distributed systems**. 

---

# 1. First: Why do we need schemas?

Imagine you have:

```json
{
  "name": "Hamed",
  "age": 25
}
```

JSON tells us the field names directly.

But with something like **Protocol Buffers**, we define a schema:

```protobuf
message User {
    string name = 1;
    int32 age = 2;
}
```

The schema tells the program how to encode and decode the binary data.

The advantage is that binary formats such as Protobuf and Avro can be compact because they don't need to repeat field names in every record. The schema also acts as documentation and can be checked for compatibility when schemas evolve. 

### Simple analogy

Think of a schema as a **contract**.

```text
Schema:
User
 ├── name → string
 └── age  → integer
```

Both sides agree:

> "If you send me a User, I'll know how to decode it."

---

# 2. What does "dataflow" mean?

**Dataflow simply means data moving from one process to another.**

For example:

```text
Application A
     |
     | data
     ↓
Application B
```

The data has to be converted into bytes when it leaves one process and decoded when it enters another.

The important question is:

> **Who encodes the data, and who decodes it?**

This changes depending on the architecture. 

---

# 3. Dataflow through a Database

Suppose you have:

```text
User Service
      |
      ↓
   Database
      |
      ↓
Order Service
```

The User Service writes data:

```text
User Service
     ↓
 encode
     ↓
 Database
```

Later, another process reads it:

```text
Database
   ↓
 decode
   ↓
Order Service
```

The database is therefore acting as a place where **one process leaves data for another process to read later**.

Interestingly, DDIA says you can even think of a database as:

> **sending a message to your future self.**

For example:

```text
Application v1
     |
     | writes user
     ↓
  Database
     |
     | several months later
     ↓
Application v2
```

Your future application needs to understand the old data.

That's why **backward compatibility** is important for databases. 

---

# 4. Why do databases need BOTH backward and forward compatibility?

This is an important point.

Imagine you're doing a rolling deployment:

```text
Server 1 → v2
Server 2 → v2
Server 3 → v1
```

Some servers are new and some are old.

Suppose v2 writes:

```text
{
    name: "Hamed",
    age: 25,
    country: "Iran"
}
```

Then v1 reads it.

```text
v2
 ↓
Database
 ↓
v1
```

The **old application must be able to understand data produced by the new application**.

That's **forward compatibility** from the perspective used in this chapter.

Conversely:

```text
v1
 ↓
Database
 ↓
v2
```

The new application must understand old data.

That's **backward compatibility**.

So during a rolling deployment:

```text
        Database
       ↙        ↘
    v1            v2
   old            new
```

You potentially need **both**.

The book emphasizes that old and new code can coexist while a new version is being deployed. 

---

# 5. "Data outlives code"

This is one of the most important ideas in this section.

Suppose your application has existed for 5 years.

Your database might contain:

```text
User A → data written 5 years ago
User B → data written 2 years ago
User C → data written yesterday
User D → data written today
```

Then you deploy a completely new version of your application.

The code changes immediately:

```text
Old Code ❌
     ↓
New Code ✅
```

But the database doesn't magically rewrite all its old data.

```text
Database

2019 data ← still exists
2022 data ← still exists
2025 data ← still exists
2026 data ← new format
```

That's what the book means by:

> **Data outlives code.** 

This is why schema evolution is so important.

---

# 6. Example: Adding a database column

Suppose the old database had:

```text
users

id | name
---|------
1  | Hamed
2  | Ali
```

Now you add:

```text
country
```

New schema:

```text
id | name  | country
---|-------|--------
1  | Hamed | Iran
2  | Ali   | Netherlands
```

But old rows might physically still be stored without `country`.

The database can simply interpret missing values as:

```text
country = NULL
```

So you don't necessarily need to rewrite every old row immediately. 

This is a very useful idea in large databases.

---

# 7. Database migration can be expensive

Imagine:

```text
10 billion rows
```

and you change the structure of every row.

Rewriting everything could be extremely expensive.

Therefore, systems often avoid doing everything immediately.

For example, an LSM-tree may rewrite data gradually during **compaction**. 

This connects directly to what we discussed earlier about:

**LSM → SSTables → Compaction**

---

# 8. Dataflow through Services

Now instead of:

```text
Application
     ↓
 Database
```

we have:

```text
Client
  |
  | HTTP request
  ↓
Server
```

The server exposes an **API**.

For example:

```text
GET /users/123
```

Response:

```json
{
    "name": "Hamed",
    "age": 25
}
```

The server is a **service** and the client communicates with it through its API. 

---

# 9. Database vs Service

This distinction is important.

A database generally allows you to perform relatively flexible queries.

For example:

```sql
SELECT *
FROM users
WHERE age > 20;
```

A service usually gives you **specific operations**.

For example:

```text
GET /users/123
POST /users
DELETE /users/123
```

So:

```text
Database
→ relatively general query interface

Service
→ application-specific API
```

The service controls what clients are allowed to do. 

---

# 10. REST

One popular way of designing web services is **REST**.

Example:

```text
GET    /users/123
POST   /users
PUT    /users/123
DELETE /users/123
```

The client and server communicate using HTTP.

Usually JSON is used for the data:

```json
{
    "id": 123,
    "name": "Hamed"
}
```

REST emphasizes things such as:

- URLs for resources
- HTTP methods
- HTTP caching
- authentication
- content types

The book calls an API designed according to these principles **RESTful**. 

---

# 11. What is an IDL?

IDL means:

**Interface Definition Language**

Think of it as a formal description of your API.

For example:

```text
GET /users/{id}

Response:
    id: integer
    name: string
```

Instead of everyone manually figuring out how the API works, you define it formally.

Two examples mentioned in the book are:

```text
OpenAPI → commonly used for REST/JSON APIs
Protocol Buffers → used for gRPC
```



---

# 12. REST vs RPC

Now we get to an important DDIA point.

RPC tries to make a remote operation look like a normal function call.

For example:

```python
user = get_user(123)
```

It *looks* like:

```python
user = local_function(123)
```

But they're fundamentally different.

### Local function

```text
Your program
     |
     ↓
function()
     |
     ↓
result
```

Usually very predictable.

### Network call

```text
Your program
     |
     ↓
Network
     |
     ↓
Server
     |
     ↓
Network
     |
     ↓
Your program
```

Many things can go wrong.

For example:

```text
Request sent
     ↓
Server receives it
     ↓
Server processes it
     ↓
Server sends response
     X
Response lost
```

Now the client doesn't know:

> Did the server process my request or not?

That's a huge difference between local functions and network requests. 

---

# 13. The retry problem

Suppose:

```text
Client → "Charge $100"
```

The server successfully charges the card.

But the response gets lost.

Client thinks:

```text
"No response. Maybe it failed."
```

So it retries:

```text
Client → "Charge $100"
```

Now the server might charge the card **twice**.

That's why distributed systems care about:

**Idempotence**

For example, instead of:

```text
charge($100)
```

you might use:

```text
charge(payment_id=ABC123, amount=$100)
```

If the server sees `ABC123` again, it knows:

> "I already processed this payment."

The book highlights this retry problem explicitly. 

---

# 14. Load Balancing

Suppose your service has only one server:

```text
Client
   |
   ↓
Server
```

If 1 million users arrive, that's a problem.

Instead:

```text
             ┌── Server 1
             │
Client → Load Balancer
             │
             ├── Server 2
             │
             └── Server 3
```

The load balancer distributes requests among servers.

This gives you:

- scalability
- higher availability
- failure handling

The book calls this **load balancing**. 

---

# 15. Service Discovery

But now we have another problem.

The client needs to know:

> "Where is Server 1?"

Servers can:

- crash
- restart
- move
- scale up
- scale down

So instead of manually configuring IP addresses, we can use **service discovery**.

For example:

```text
             Service Registry
              /     |     \
             /      |      \
         Server1 Server2 Server3
```

Servers register themselves:

```text
"Hello, I'm User Service.
I'm running at 10.0.0.5:8080"
```

The client asks:

```text
"Where can I find User Service?"
```

The registry responds with available instances.

The book mentions systems such as **etcd** and **ZooKeeper** for this purpose. 

---

# 16. Service Mesh

A service mesh takes this idea further.

Imagine:

```text
Service A
   |
   ↓
Sidecar
   |
   ↓
Sidecar
   |
   ↓
Service B
```

The sidecars can handle things such as:

- service discovery
- load balancing
- encryption
- observability
- failure detection

This is common in highly dynamic Kubernetes environments; the book gives **Istio** and **Linkerd** as examples. 

---

# 17. RPC compatibility

Suppose you have:

```text
Client v1
     ↓
Server v2
```

During deployment, different versions can coexist.

The book makes a useful assumption for service communication:

```text
Servers updated first
        ↓
Clients updated later
```

Therefore:

### Requests

New server must understand requests from old clients.

```text
Old Client
    ↓
New Server
```

→ **Backward compatibility**

### Responses

Old clients must understand responses from new servers.

```text
New Server
    ↓
Old Client
```

→ **Forward compatibility**

The book summarizes this as:

> backward compatibility on requests, forward compatibility on responses. 

This connects directly to what we discussed earlier about **Protobuf and Avro**.

---

# 18. Workflows

Now imagine a payment system:

```text
Payment
   |
   ↓
Fraud Detection
   |
   ↓
Credit Card
   |
   ↓
Bank
```

That's a **workflow**.

Each step is a **task**.

```text
Payment Workflow

      Start
        |
        ↓
 Fraud Check
        |
        ↓
 Charge Card
        |
        ↓
 Deposit Money
        |
        ↓
      Done
```

A workflow engine decides:

- when a task runs
- where it runs
- what happens if it fails
- how many tasks can run simultaneously

The book mentions systems such as Airflow, Dagster, Prefect, Camunda, Temporal, and Restate. 

---

# 19. Why Durable Execution is useful

Consider:

```text
1. Check fraud       ✅
2. Charge card       ✅
3. Deposit money     ❌
```

If the system crashes after step 2, we don't want to start everything from the beginning and charge the card again.

A durable execution system records what happened.

Conceptually:

```text
Workflow
   |
   ├── Fraud check ✅
   ├── Charge card ✅
   └── Deposit     ❌
```

After restarting:

```text
Don't repeat:
Fraud check
Charge card

Continue:
Deposit
```

The book explains that durable execution frameworks achieve this by recording RPC calls and state changes in durable storage, such as a write-ahead log. 

---

# 20. Event-Driven Architecture

Finally, we have **events**.

Instead of:

```text
Service A
   |
   | RPC
   ↓
Service B
```

we can have:

```text
Service A
   |
   | Event
   ↓
Message Broker
   |
   ↓
Service B
```

For example:

```text
Order Service
     |
     | "OrderCreated"
     ↓
   Kafka
   /   \
  ↓     ↓
Email   Inventory
Service  Service
```

The sender doesn't normally wait for the receiver to process the event.

That's why this communication is **asynchronous**. 

---

# 21. Why use a message broker?

A broker such as Kafka can sit between services:

```text
Producer
    |
    ↓
  Kafka
    |
    ├── Consumer A
    ├── Consumer B
    └── Consumer C
```

This gives several benefits.

### Buffering

If Consumer B is temporarily down:

```text
Producer
   ↓
 Kafka
   ↓
Consumer B ❌
```

The message can wait until B becomes available.

### Multiple consumers

One event can be consumed by multiple services:

```text
OrderCreated
     ↓
   Kafka
   / | \
  ↓  ↓  ↓
Email Inventory Analytics
```

### Decoupling

The producer doesn't need to know exactly which services consume the event.

The book highlights these advantages: buffering, redelivery, avoiding direct service discovery, multiple recipients, and logical decoupling. 

---

# 22. Queue vs Topic

The book gives two common message distribution patterns.

### Queue

```text
             ┌── Consumer A
Producer → Queue
             └── Consumer B
```

If there are multiple consumers, **one** receives a particular message.

Useful when you want to distribute work.

---

### Topic

```text
                ┌── Consumer A
Producer → Topic ├── Consumer B
                └── Consumer C
```

All subscribers receive the message.

Useful for events.

For example:

```text
OrderCreated
     ↓
   Topic
  /  |  \
 ↓   ↓   ↓
Email Inventory Analytics
```



---

# 23. Where do Protobuf and Avro fit?

This is a very important connection to our previous discussion.

Kafka, for example, doesn't necessarily care what your message looks like.

Conceptually:

```text
Application
    ↓
Encode
    ↓
Bytes
    ↓
Kafka
    ↓
Bytes
    ↓
Decode
    ↓
Application
```

You could use:

```text
JSON
Protobuf
Avro
```

The book says message brokers generally treat a message as a sequence of bytes plus metadata, and a schema registry can store valid schema versions and check compatibility. Pasted text.txt

So:

```text
Kafka
  +
Avro
  +
Schema Registry
```

is a very common architecture.

---

# 24. How all of this connects

This is probably the most useful mental model for this section:

```text
                    DATAFLOW
                       |
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
    Database        Services       Events
        |              |              |
        |           REST/RPC       Message Broker
        |              |              |
        ↓              ↓              ↓
   Old/New code    Old/New code    Consumers
        |              |              |
        └──────────────┼──────────────┘
                       ↓
                Schema Evolution
                       |
              ┌────────┴────────┐
              ↓                 ↓
       Backward             Forward
       compatible           compatible
```

And then around these we have infrastructure:

```text
Services
   |
   ├── Load Balancing
   ├── Service Discovery
   ├── Service Mesh
   └── Workflow Engines

Events
   |
   ├── Message Broker
   ├── Queue
   ├── Topic
   └── Schema Registry
```

---

## The biggest idea to remember

If I had to reduce these ~500 lines to **one idea**, it would be:

> **In a distributed system, data is constantly moving between processes, and those processes don't necessarily get upgraded at the same time. Therefore, we need carefully designed data formats, APIs, and communication mechanisms that remain compatible as the system evolves.**

And there are different ways to move the data:

```text
Database
    ↓
"Store it and someone reads it later"

REST/RPC
    ↓
"Ask another service to do something"

Workflow
    ↓
"Execute a sequence of reliable steps"

Event/Messaging
    ↓
"Publish something happened and let others react"
```

That is the core of this section of **Chapter 5: Encoding and Evolution**.
