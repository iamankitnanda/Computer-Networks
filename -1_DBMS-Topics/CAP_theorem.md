
# 📘 CAP THEOREM IN DBMS

## 1. Introduction — The Story Behind CAP Theorem

Imagine you are using a banking application.

Your bank stores customer data on three different database servers:

- Server A
- Server B
- Server C

All three servers maintain copies of some banking data.

Now imagine Server A and Server B suddenly lose network communication with each other.

This situation is called a **Network Partition**.

Both servers are still running, but they cannot exchange messages.

Now an important question arises:

If a customer deposits ₹1,000 through Server A, what should happen when another customer checks the balance through Server B?

Should Server B return its old balance?

Or should it refuse to answer until it can communicate with Server A?

This is where the CAP Theorem comes into the picture.

---

# 2. What is CAP Theorem?

CAP Theorem states that a distributed data system cannot guarantee all three properties simultaneously during a network partition:

1. **Consistency (C)**
2. **Availability (A)**
3. **Partition Tolerance (P)**

The theorem is also known as **Brewer's Theorem**.

It was proposed by computer scientist Eric Brewer in 2000 and later formally proved by Gilbert and Lynch in 2002.

Let's understand all three properties.

---

# 3. THREE PROPERTIES OF CAP THEOREM

## A. CONSISTENCY (C)

### What is Consistency?

Consistency means every successful read receives the most recent successful write, or an error if the system cannot provide that value.

In simple words:

**All clients should see the latest committed data, rather than an outdated value.**

### Example: Bank Balance

Suppose your account balance is ₹5,000.

You deposit ₹2,000.

The new balance becomes ₹7,000.

```text
BEFORE DEPOSIT

Server A → ₹5,000
Server B → ₹5,000

       Deposit ₹2,000

AFTER DEPOSIT

Server A → ₹7,000
Server B → ₹7,000
```

A system providing strong consistency ensures that a successful read after the write does not return the old ₹5,000 balance.

### Visual Explanation

```mermaid
flowchart TD
    A["Customer deposits ₹2,000"] --> B["Database updates balance"]
    B --> C["New Balance: ₹7,000"]
    C --> D["Client reads balance"]
    D --> E["Returns latest value: ₹7,000"]

    classDef main fill:#243b53,color:#fff,stroke:#102a43
    classDef result fill:#dcfce7,color:#14532d,stroke:#22c55e

    class A,B,C main
    class D,E result
```

**Remember:** Consistency = Latest correct data is returned by successful reads.

---

## B. AVAILABILITY (A)

### What is Availability?

Availability means every request received by a functioning, non-failing node gets a response within a reasonable time.

The response does not necessarily have to contain the latest data.

In simple words:

**The system should keep responding to requests.**

### Example

Imagine a shopping application.

You open your profile to check your details.

Even if another server is temporarily unreachable, an available server continues responding to requests it can handle.

```text
Customer sends request
          |
          v
    Database Server
          |
          v
     Server responds
```

A response may contain stale data if the system chooses availability over strong consistency during a network partition.

**Remember:** Availability = The system continues responding to requests.

---

## C. PARTITION TOLERANCE (P)

### What is Partition Tolerance?

Partition Tolerance means the distributed system continues operating despite network communication failures between some of its nodes.

In simple words:

**Even if database servers cannot communicate with each other, the system should continue operating according to its chosen guarantees.**

### Example

Suppose a database has three servers:

```text
       Distributed Database

       Server A
          |
       Server B
          |
       Server C
```

Now imagine the network connection between A and B breaks.

```mermaid
flowchart TD
    A["Server A"] -. "Network Failure" .- B["Server B"]
    B --> C["Server C"]

    classDef server fill:#dbeafe,color:#1e3a8a,stroke:#3b82f6
    class A,B,C server
```

Server A and Server B cannot communicate with each other.

However, they may still be running and serving requests.

That situation is called a **Network Partition**.

**Remember:** Partition Tolerance = The system handles network communication failures.

---

# 4. UNDERSTANDING THE CAP TRADE-OFF

This is the MOST IMPORTANT part.

CAP Theorem says:

**When a network partition occurs, a distributed system must choose between guaranteeing Consistency and guaranteeing Availability.**

Why?

Let's understand through an example.

Suppose two database servers contain the same account balance.

```text
Server A → ₹5,000
Server B → ₹5,000
```

A network failure occurs between them.

Now a customer deposits ₹2,000 through Server A.

Server A updates its balance:

```text
Server A → ₹7,000
Server B → ₹5,000
```

But Server B cannot receive the update because communication is broken.

Now another customer requests the balance from Server B.

There are two possible choices.

### Choice 1: Choose Consistency (CP)

Server B refuses or delays the request because it cannot confirm the latest balance.

It avoids returning potentially outdated information.

```text
Customer requests balance
          |
          v
       Server B
          |
          v
 Cannot confirm latest data
          |
          v
 Request rejected / delayed
```

Result:

- Consistency is prioritized.
- Availability is sacrificed for affected requests.
- Partition tolerance is maintained.

This is called a **CP system** in CAP terminology.

### Choice 2: Choose Availability (AP)

Server B continues responding using the data it currently has.

```text
Customer requests balance
          |
          v
       Server B
          |
          v
 Returns available data
          |
          v
       ₹5,000
```

Result:

- Availability is prioritized.
- The response may be stale.
- Partition tolerance is maintained.

This is called an **AP system** in CAP terminology.

After network communication is restored, the system can synchronize data according to its conflict-resolution and consistency mechanisms.

---

# 5. THE THREE CAP COMBINATIONS

CAP has three possible pairwise combinations.

## A. CP — Consistency + Partition Tolerance

A CP system prioritizes consistency during a network partition.

It may reject or delay some requests rather than return data that could be outdated.

```mermaid
flowchart TD
    A["Network Partition"] --> B["CP System"]
    B --> C["Consistency: Prioritized"]
    B --> D["Availability: May be sacrificed"]
    B --> E["Partition Tolerance: Maintained"]

    classDef main fill:#243b53,color:#fff
    classDef good fill:#dcfce7,color:#14532d,stroke:#22c55e
    classDef warning fill:#fee2e2,color:#7f1d1d,stroke:#ef4444

    class A,B main
    class C,E good
    class D warning
```

**Example use case:** Systems where returning incorrect or outdated information is unacceptable.

Examples of technologies often discussed in the CP category include:
- Apache ZooKeeper
- etcd

Actual guarantees depend on configuration, operation and failure conditions.

## B. AP — Availability + Partition Tolerance

An AP system prioritizes responding to requests during a network partition.

Some responses may contain stale data.

The system may reconcile differences after communication is restored.

```mermaid
flowchart TD
    A["Network Partition"] --> B["AP System"]
    B --> C["Availability: Prioritized"]
    B --> D["Consistency: May be delayed"]
    B --> E["Partition Tolerance: Maintained"]

    classDef main fill:#243b53,color:#fff
    classDef good fill:#dcfce7,color:#14532d,stroke:#22c55e
    classDef warning fill:#fee2e2,color:#7f1d1d,stroke:#ef4444

    class A,B main
    class C,E good
    class D warning
```

**Example use case:** Applications where continuing to respond is important, even if some information is temporarily outdated.

Examples often discussed in AP-style distributed database designs include:
- Apache Cassandra
- Amazon Dynamo-style systems

Actual consistency guarantees vary by configuration.

## C. CA — Consistency + Availability

A CA system provides consistency and availability when there is no network partition.

However, it cannot guarantee partition tolerance while also preserving both of those guarantees.

If a network partition occurs, the system must sacrifice either consistency or availability for affected operations.

```mermaid
flowchart TD
    A["No Network Partition"] --> B["CA System"]
    B --> C["Consistency"]
    B --> D["Availability"]

    E["Network Partition Occurs"] --> F["Cannot guarantee both C and A"]

    classDef main fill:#243b53,color:#fff
    classDef good fill:#dcfce7,color:#14532d,stroke:#22c55e
    classDef warning fill:#fee2e2,color:#7f1d1d,stroke:#ef4444

    class A,B,C,D main
    class C,D good
    class E,F warning
```

**Important:** CA is commonly used to describe a single-node database or a system operating without network partitions. It is not a reliable guarantee for a distributed system that must continue operating through partitions.

---

# 6. CAP THEOREM VISUAL SUMMARY

```mermaid
flowchart TD
    A["CAP THEOREM"] --> B["Consistency (C)"]
    A --> C["Availability (A)"]
    A --> D["Partition Tolerance (P)"]

    D --> E["Network Partition Occurs"]
    E --> F["Choose a Guarantee"]

    F --> G["CP"]
    F --> H["AP"]

    G --> I["Consistency Prioritized"]
    G --> J["Availability May Be Sacrificed"]

    H --> K["Availability Prioritized"]
    H --> L["Consistency May Be Delayed"]

    classDef main fill:#243b53,color:#fff,stroke:#102a43
    classDef cp fill:#dbeafe,color:#1e3a8a,stroke:#3b82f6
    classDef ap fill:#dcfce7,color:#14532d,stroke:#22c55e
    classDef detail fill:#fef3c7,color:#78350f,stroke:#d97706

    class A,B,C,D,E,F main
    class G,I,J cp
    class H,K,L ap
```

| Combination | Main guarantee during partition | Trade-off |
|---|---|---|
| CP | Consistency + Partition Tolerance | Availability may be sacrificed |
| AP | Availability + Partition Tolerance | Strong consistency may be sacrificed |
| CA | Consistency + Availability without partition | Cannot guarantee both during partition |

---

# 7. WHAT IS EVENTUAL CONSISTENCY?

Eventual Consistency is a consistency model commonly associated with AP-style systems.

It means:

**If no new updates occur and communication is eventually restored, all replicas are expected to converge to the same value.**

### Example: Social Media Likes

Suppose a post has 100 likes.

The database has two replicas:

```text
Replica A → 100 likes
Replica B → 100 likes
```

A user likes the post through Replica A.

```text
Replica A → 101 likes
Replica B → 100 likes
```

Because of temporary network issues, Replica B has not received the update yet.

Later, synchronization happens:

```text
Replica A → 101 likes
Replica B → 101 likes
```

Both replicas eventually reach the same value.

```mermaid
flowchart TD
    A["Initial State"] --> B["Replica A: 100"]
    A --> C["Replica B: 100"]

    B --> D["New Like"]
    D --> E["Replica A: 101"]
    C --> F["Replica B: 100"]

    E --> G["Synchronization"]
    F --> G

    G --> H["Both Replicas: 101"]

    classDef main fill:#243b53,color:#fff
    classDef delay fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef result fill:#dcfce7,color:#14532d,stroke:#22c55e

    class A,B,C,D main
    class E,F delay
    class G,H result
```

**Remember:** Eventual Consistency = Replicas may temporarily differ, but are expected to converge later under suitable conditions.

---

# 8. CAP THEOREM VS ACID PROPERTIES

These two concepts are different.

| CAP Theorem | ACID Properties |
|---|---|
| Concerns distributed systems | Concerns database transactions |
| Deals with network partitions and system guarantees | Deals with transaction reliability |
| C = Consistency | C = Consistency |
| A = Availability | A = Atomicity |
| P = Partition Tolerance | D = Durability |

Do not confuse the two meanings of the letter C or the letter A.

### ACID
- Atomicity
- Consistency
- Isolation
- Durability

### CAP
- Consistency
- Availability
- Partition Tolerance

---

# 9. IMPORTANT CLARIFICATIONS

1. CAP does not mean a database permanently chooses only two properties. The trade-off is specifically about guarantees during a network partition.

2. When there is no partition, a system may provide both consistency and availability.

3. Availability does not mean the system must always return correct or latest data. It means requests receive a response under the defined availability conditions.

4. Eventual consistency is one possible consistency model. Not every AP-style system must use exactly the same replication strategy.

5. Real distributed databases can offer different consistency levels for different operations and configurations.

---

# 10. QUICK REVISION

| Concept | Simple Meaning |
|---|---|
| CAP Theorem | Explains the trade-off in distributed systems during network partitions |
| Consistency | Successful reads return the latest committed value |
| Availability | Requests receive responses from functioning nodes |
| Partition Tolerance | System handles communication failures between nodes |
| Network Partition | Nodes cannot communicate due to a network failure |
| CP | Prioritizes consistency during partition |
| AP | Prioritizes availability during partition |
| CA | Consistency and availability when there is no partition |
| Eventual Consistency | Replicas converge after updates are propagated |

## Final Concept — Remember This Story

Imagine two bank branches with separate database servers.

A network failure separates them.

- **CP:** One branch may stop accepting certain requests rather than risk giving outdated information.
- **AP:** Both branches continue responding, but one may temporarily show an older balance.
- **Partition Tolerance:** Both branches are designed to handle the communication failure.

### One-Line Revision

**CAP Theorem states that when a network partition occurs in a distributed system, it must trade off strong Consistency or Availability while maintaining Partition Tolerance.**
