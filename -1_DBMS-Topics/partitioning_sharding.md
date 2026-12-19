
# 📘 PARTITIONING AND SHARDING IN DBMS

## 1. Introduction — Why Do We Need Them?

Imagine a shopping website like Amazon.

It has millions of customers and billions of orders.

Suppose all orders are stored in one huge table:

```text
ORDERS TABLE
------------------------------------------------
Order_ID | Customer_ID | Amount | Order_Date
------------------------------------------------
101      | C01         | 500    | 2026-01-01
102      | C02         | 800    | 2026-01-02
103      | C03         | 300    | 2026-01-03
...
Millions of records!
```

As data grows:
- Searching records can become slower.
- Managing huge tables becomes difficult.
- Storage and maintenance become more challenging.
- A single database server may reach its capacity.

**Solution:** Divide large data into smaller, manageable parts.

Two important techniques are:

1. Partitioning
2. Sharding

---

# 2. PARTITIONING IN DBMS

## What is Partitioning?

Partitioning is the process of dividing a large database table into smaller parts called **partitions**.

Each partition contains a portion of the original table's data.

The important point:

**Partitions usually belong to the same logical table and are managed by the same database system.**

### Visual Example

Suppose we have an Orders table containing records from 2023 to 2026.

Instead of keeping everything in one physical partition, we divide it by year.

```mermaid
flowchart TD
    A["ORDERS TABLE"] --> B["Partition 1"]
    A --> C["Partition 2"]
    A --> D["Partition 3"]
    A --> E["Partition 4"]

    B --> B1["Orders from 2023"]
    C --> C1["Orders from 2024"]
    D --> D1["Orders from 2025"]
    E --> E1["Orders from 2026"]

    classDef main fill:#243b53,color:#fff,stroke:#102a43
    classDef part fill:#d9f0ff,color:#102a43,stroke:#2680c2
    class A main
    class B,C,D,E,B1,C1,D1,E1 part
```

To the application, it can still look like one logical `ORDERS` table.

The database decides which partition contains the required records.

### Why is Partitioning Useful?

Suppose you want orders from 2026.

Without partitioning:
- The database may need to examine a much larger amount of data.

With partitioning:
- The database can identify the 2026 partition.
- It may skip irrelevant partitions.
- This is called **Partition Pruning**.

### Partition Pruning

Partition pruning means skipping partitions that cannot contain the required records.

Example:

```sql
SELECT *
FROM Orders
WHERE Order_Date >= '2026-01-01'
  AND Order_Date < '2027-01-01';
```

If the table is partitioned by year, the database may read only the 2026 partition.

```mermaid
flowchart TD
    A["SQL Query: Orders from 2026"] --> B["Database checks partition rules"]
    B --> C["2023 partition"]
    B --> D["2024 partition"]
    B --> E["2025 partition"]
    B --> F["2026 partition"]

    C --> G["Skipped"]
    D --> H["Skipped"]
    E --> I["Skipped"]
    F --> J["Read required data"]

    classDef query fill:#243b53,color:#fff,stroke:#102a43
    classDef skip fill:#ffe0e0,color:#7f1d1d,stroke:#dc6b6b
    classDef read fill:#d7f5df,color:#14532d,stroke:#26934a

    class A,B query
    class C,D,E,G,H,I skip
    class F,J read
```

---

# 3. TYPES OF PARTITIONING

There are several ways to divide a table.

## A. Range Partitioning

Data is divided according to a range of values.

Example: Divide student records according to marks.

| Partition | Marks |
|---|---|
| P1 | 0–40 |
| P2 | 41–60 |
| P3 | 61–80 |
| P4 | 81–100 |

```mermaid
flowchart TD
    A["STUDENT TABLE"] --> B["P1: Marks 0–40"]
    A --> C["P2: Marks 41–60"]
    A --> D["P3: Marks 61–80"]
    A --> E["P4: Marks 81–100"]

    classDef main fill:#243b53,color:#fff
    classDef part fill:#e0f2fe,color:#0c4a6e,stroke:#0284c7
    class A main
    class B,C,D,E part
```

**Real-life example:** Store orders in separate partitions based on order date.

**Best used when:** Queries frequently search within ranges, such as dates, marks or prices.

## B. List Partitioning

Data is divided according to a predefined list of values.

Example: Students are divided according to their state.

| Partition | States |
|---|---|
| P1 | Odisha, Bihar |
| P2 | Delhi, Punjab |
| P3 | Maharashtra, Gujarat |

```mermaid
flowchart TD
    A["STUDENT TABLE"] --> B["P1"]
    A --> C["P2"]
    A --> D["P3"]

    B --> B1["Odisha, Bihar"]
    C --> C1["Delhi, Punjab"]
    D --> D1["Maharashtra, Gujarat"]

    classDef main fill:#243b53,color:#fff
    classDef part fill:#fef3c7,color:#78350f,stroke:#d97706
    class A main
    class B,C,D,B1,C1,D1 part
```

**Real-life example:** Divide customer records according to their country or region.

**Best used when:** Data belongs to known categories.

## C. Hash Partitioning

Data is divided using a hash function.

A hash function takes a value, processes it and determines which partition should store the record.

Example:

```text
Partition Number = HASH(Customer_ID) MOD 4
```

This distributes customer records among four partitions.

```mermaid
flowchart TD
    A["Customer ID"] --> B["Hash Function"]
    B --> C["Calculate Partition"]
    C --> D["Partition 0"]
    C --> E["Partition 1"]
    C --> F["Partition 2"]
    C --> G["Partition 3"]

    classDef main fill:#243b53,color:#fff
    classDef part fill:#ede9fe,color:#4c1d95,stroke:#8b5cf6
    class A,B,C main
    class D,E,F,G part
```

**Real-life example:** Distribute customers across partitions based on their customer IDs.

**Best used when:** You want a relatively even distribution of records and frequently access data by the hash key.

Note: Hash distribution depends on the hash function and data. It does not guarantee perfectly equal partition sizes.

## D. Composite Partitioning

Composite partitioning combines two or more partitioning methods.

Example:

First, divide orders by year using range partitioning.

Then, divide each year's data using hash partitioning on Customer_ID.

```mermaid
flowchart TD
    A["ORDERS TABLE"] --> B["2025 Partition"]
    A --> C["2026 Partition"]

    B --> D["Hash Partition 1"]
    B --> E["Hash Partition 2"]

    C --> F["Hash Partition 1"]
    C --> G["Hash Partition 2"]

    classDef main fill:#243b53,color:#fff
    classDef year fill:#dbeafe,color:#1e3a8a,stroke:#3b82f6
    classDef hash fill:#dcfce7,color:#14532d,stroke:#22c55e

    class A main
    class B,C year
    class D,E,F,G hash
```

**Best used when:** One partitioning method alone is not sufficient for a large or complex dataset.

---

# 4. SHARDING IN DBMS

## What is Sharding?

Sharding is the process of dividing a large database into smaller independent databases called **shards**.

Each shard stores a portion of the overall data.

Unlike ordinary table partitioning, shards are commonly distributed across different database servers or nodes.

### Understand with an Example

Imagine a social media application with 10 million users.

Instead of storing every user on one database server, we distribute users across three servers.

```mermaid
flowchart TD
    A["Application"] --> B["Sharding Logic"]
    B --> C["Database Server 1"]
    B --> D["Database Server 2"]
    B --> E["Database Server 3"]

    C --> C1["Shard 1: Users A–H"]
    D --> D1["Shard 2: Users I–P"]
    E --> E1["Shard 3: Users Q–Z"]

    classDef main fill:#243b53,color:#fff,stroke:#102a43
    classDef server fill:#dbeafe,color:#1e3a8a,stroke:#3b82f6
    classDef data fill:#dcfce7,color:#14532d,stroke:#22c55e

    class A,B main
    class C,D,E server
    class C1,D1,E1 data
```

Each server stores only a portion of the total users.

Together, all shards represent the complete logical database.

### Why is Sharding Needed?

Suppose one database server can comfortably handle a certain amount of data and traffic.

But your application grows from 1 million to 100 million users.

A single server may become a bottleneck.

Sharding allows you to distribute data and workload across multiple servers.

Important benefits:
- Supports large datasets.
- Distributes read and write workloads.
- Allows horizontal scaling.
- Reduces dependence on one database server's storage capacity.

---

# 5. TYPES OF SHARDING

## A. Horizontal Sharding

Horizontal sharding divides rows of a table among different shards.

Each shard contains the same type of table structure but different records.

Example:

| Shard | Customer IDs |
|---|---|
| Shard 1 | 1–1000 |
| Shard 2 | 1001–2000 |
| Shard 3 | 2001–3000 |

```mermaid
flowchart TD
    A["CUSTOMER TABLE"] --> B["Shard 1"]
    A --> C["Shard 2"]
    A --> D["Shard 3"]

    B --> B1["Rows: 1–1000"]
    C --> C1["Rows: 1001–2000"]
    D --> D1["Rows: 2001–3000"]

    classDef main fill:#243b53,color:#fff
    classDef shard fill:#dbeafe,color:#1e3a8a,stroke:#3b82f6
    class A main
    class B,C,D,B1,C1,D1 shard
```

**Remember:** Horizontal sharding divides rows.

## B. Vertical Sharding

Vertical sharding divides data according to columns or groups of related tables.

Example: An e-commerce application has a customer table with:

```text
CUSTOMER
--------------------------------
Customer_ID
Name
Email
Address
Payment_Details
```

We can distribute different groups of columns across separate database servers.

```mermaid
flowchart TD
    A["CUSTOMER DATA"] --> B["Shard 1: Profile"]
    A --> C["Shard 2: Contact"]
    A --> D["Shard 3: Payment"]

    B --> B1["Customer_ID, Name"]
    C --> C1["Customer_ID, Email, Address"]
    D --> D1["Customer_ID, Payment_Details"]

    classDef main fill:#243b53,color:#fff
    classDef shard fill:#fef3c7,color:#78350f,stroke:#d97706
    class A main
    class B,C,D,B1,C1,D1 shard
```

The common `Customer_ID` helps associate the distributed information.

**Remember:** Vertical sharding divides columns or related data groups.

Note: Sensitive payment information needs appropriate security and access controls. Vertical sharding is a data distribution strategy, not a security guarantee.

---

# 6. WHAT IS A SHARD KEY?

A shard key is the column or set of columns used to decide which shard stores a record.

Example:

```text
Customer_ID = 1050
```

Suppose the sharding rule is:

```text
1–1000     → Shard 1
1001–2000  → Shard 2
2001–3000  → Shard 3
```

Since Customer_ID is 1050, the record goes to Shard 2.

```mermaid
flowchart TD
    A["Customer_ID = 1050"] --> B["Check Shard Key"]
    B --> C{"Which range?"}
    C --> D["1001–2000"]
    D --> E["Shard 2"]

    classDef main fill:#243b53,color:#fff
    classDef decision fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef result fill:#dcfce7,color:#14532d,stroke:#22c55e

    class A,B main
    class C,D decision
    class E result
```

### Characteristics of a Good Shard Key

A good shard key should:
- Distribute records relatively evenly.
- Avoid creating overloaded shards.
- Help route queries to the correct shard.
- Match common access patterns.
- Avoid concentrating too many writes on one shard.

**Important:** Choosing a poor shard key can create a hotspot, where one shard receives much more traffic than others.

---

# 7. PARTITIONING VS SHARDING

This is the most important comparison.

| Feature | Partitioning | Sharding |
|---|---|---|
| Meaning | Dividing data into partitions | Dividing data into independent shards |
| Common location | Often within one database system | Commonly across multiple servers |
| Main purpose | Manage large tables efficiently | Distribute data and workload |
| Scaling | Often improves management and query efficiency | Enables horizontal scaling |
| Data division | Rows or other partitioning schemes | Rows or columns/data groups |
| Complexity | Usually lower | Usually higher |
| Management | Often managed by the DBMS | Requires shard routing and coordination |

### Visual Difference

**Partitioning:**

```text
ONE DATABASE SERVER
        |
   ORDERS TABLE
        |
   +----+----+
   |    |    |
  P1   P2   P3
```

**Sharding:**

```text
       APPLICATION
            |
       SHARD ROUTER
            |
      +-----+-----+
      |     |     |
   SERVER SERVER SERVER
      1     2     3
      |     |     |
    Shard Shard Shard
      1     2     3
```

**Easy way to remember:**

- Partitioning = Divide a large table into smaller parts.
- Sharding = Distribute parts of a database across different servers.

The terms can overlap: a shard may itself contain partitioned tables.

---

# 8. WHAT IS A SHARD ROUTER?

When an application requests data, it needs to know which shard contains that data.

A shard router performs this job.

Example:

```text
Application requests Customer_ID = 1050
                  |
                  v
             Shard Router
                  |
          Checks shard key
                  |
                  v
              Shard 2
                  |
                  v
            Returns record
```

Without proper routing, the system might need to contact multiple shards to find the requested record.

A query that accesses only one shard is often called a **single-shard query**.

A query that needs data from multiple shards is called a **cross-shard query**.

Cross-shard queries can be more complex because data must be gathered from multiple servers.

---

# 9. ADVANTAGES AND DISADVANTAGES

## Partitioning

### Advantages
- Improves management of large tables.
- Can improve query performance through partition pruning.
- Makes archiving and maintenance easier.
- Allows individual partitions to be managed separately.

### Disadvantages
- Requires careful partition design.
- Poor partition choices can cause uneven data distribution.
- Queries that touch many partitions may still be expensive.
- It does not automatically distribute work across multiple servers.

## Sharding

### Advantages
- Supports horizontal scaling.
- Distributes storage across servers.
- Can distribute read and write workloads.
- Reduces the workload handled by each individual server.

### Disadvantages
- More complex architecture.
- Requires shard routing and coordination.
- Cross-shard queries are more difficult.
- Rebalancing data between shards can be challenging.
- Transactions involving multiple shards can be complicated.

---

# 10. REAL-WORLD EXAMPLE

Imagine a large social media platform.

It has:
- 100 million users.
- Billions of posts.
- Millions of daily interactions.

How could it organize this data?

### Step 1: Sharding

Divide users among different database servers.

```text
Shard 1 → Users 1–1,000,000
Shard 2 → Users 1,000,001–2,000,000
Shard 3 → Users 2,000,001–3,000,000
```

### Step 2: Partitioning

Inside each shard, divide posts by date.

```text
Shard 1
   |
   +-- Posts 2024
   +-- Posts 2025
   +-- Posts 2026
```

### Combined Architecture

```mermaid
flowchart TD
    A["Social Media Application"] --> B["Shard Router"]

    B --> C["Database Server 1"]
    B --> D["Database Server 2"]

    C --> E["Shard 1: Users 1–1M"]
    D --> F["Shard 2: Users 1M–2M"]

    E --> G["Partition: Posts 2024"]
    E --> H["Partition: Posts 2025"]
    E --> I["Partition: Posts 2026"]

    F --> J["Partition: Posts 2024"]
    F --> K["Partition: Posts 2025"]
    F --> L["Partition: Posts 2026"]

    classDef main fill:#243b53,color:#fff
    classDef server fill:#dbeafe,color:#1e3a8a,stroke:#3b82f6
    classDef shard fill:#dcfce7,color:#14532d,stroke:#22c55e
    classDef part fill:#fef3c7,color:#78350f,stroke:#d97706

    class A,B main
    class C,D server
    class E,F shard
    class G,H,I,J,K,L part
```

This demonstrates how partitioning and sharding can work together.

---

# 11. QUICK REVISION

```mermaid
flowchart TD
    A["Large Database"] --> B["Data Distribution Techniques"]

    B --> C["Partitioning"]
    B --> D["Sharding"]

    C --> E["Range"]
    C --> F["List"]
    C --> G["Hash"]
    C --> H["Composite"]

    D --> I["Horizontal Sharding"]
    D --> J["Vertical Sharding"]

    I --> K["Divides Rows"]
    J --> L["Divides Columns / Data Groups"]

    classDef main fill:#243b53,color:#fff,stroke:#102a43
    classDef partition fill:#dbeafe,color:#1e3a8a,stroke:#3b82f6
    classDef shard fill:#dcfce7,color:#14532d,stroke:#22c55e
    classDef detail fill:#fef3c7,color:#78350f,stroke:#d97706

    class A,B main
    class C,E,F,G,H partition
    class D,I,J shard
    class K,L detail
```

## Important Terms to Remember

| Term | Meaning |
|---|---|
| Partition | Smaller part of a table |
| Shard | Independent portion of a distributed database |
| Partition Pruning | Skipping unnecessary partitions |
| Shard Key | Value used to decide the destination shard |
| Shard Router | Directs queries to the correct shard |
| Horizontal Sharding | Dividing rows |
| Vertical Sharding | Dividing columns or related data groups |
| Hotspot | One shard receiving disproportionate workload |
| Rebalancing | Redistributing data among shards |

## Final Concept

Think of a huge library.

- **Partitioning:** Divide the library's books into sections, such as Science, History and Technology.
- **Sharding:** Distribute different sections across separate library buildings.

Both organize large amounts of information, but sharding additionally distributes the data across independent systems.

**One-line revision:**

Partitioning organizes large tables into smaller parts, whereas sharding distributes database data across multiple servers to support scalability.
```
