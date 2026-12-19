
# 📘 MASTER-SLAVE ARCHITECTURE IN DBMS

## 1. What is Master-Slave Architecture?

Master-Slave Architecture is a database architecture in which multiple database servers work together with different responsibilities.

There are two main roles:

- 👑 **Master:** The main database server that handles write operations.
- 🔗 **Slave:** A secondary database server that receives copies of data from the Master and commonly handles read operations.

### Simple Example

Imagine an online shopping website.

Thousands of customers are:
- Registering accounts.
- Placing orders.
- Checking product details.
- Viewing their order history.

If one database server handles every request, it may become overloaded.

So, we use multiple servers.

```mermaid
flowchart TD
    A["🛒 Shopping Application"] --> B["👑 MASTER DATABASE"]

    B -->|"Replicates data"| C["🔗 SLAVE 1"]
    B -->|"Replicates data"| D["🔗 SLAVE 2"]

    A -->|"Write: Place Order"| B
    A -->|"Read: View Products"| C
    A -->|"Read: Order History"| D

    classDef app fill:#243b53,color:#ffffff,stroke:#102a43,stroke-width:2px
    classDef master fill:#fce7b2,color:#78350f,stroke:#d97706,stroke-width:3px
    classDef slave fill:#dbeafe,color:#1e3a8a,stroke:#2563eb,stroke-width:2px

    class A app
    class B master
    class C,D slave
```

**Main idea:** Master handles writes, while slaves commonly handle reads.

---

## 2. Understanding MASTER

The Master is the primary database server.

It is responsible for:

1. Accepting INSERT operations.
2. Accepting UPDATE operations.
3. Accepting DELETE operations.
4. Managing changes to the database.
5. Sending changes to replica servers.

### Example

A customer places an order worth ₹2,000.

The application sends this query to the Master:

```sql
INSERT INTO Orders (Order_ID, Amount)
VALUES (101, 2000);
```

The Master stores the new order.

```mermaid
flowchart TD
    A["Customer places order"] --> B["Master Database"]
    B --> C["INSERT operation"]
    C --> D["Order stored successfully"]
    D --> E["Change sent to replicas"]

    classDef input fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef master fill:#fce7b2,color:#78350f,stroke:#d97706
    classDef success fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A input
    class B,C master
    class D,E success
```

**Remember:** The Master is the main write authority in this architecture.

---

## 3. Understanding SLAVE

A Slave is a secondary database server that maintains a copy of data received from the Master.

Its common responsibility is handling read operations.

For example, a customer wants to see their order history.

Instead of sending every read request to the Master, the application can send it to a Slave.

```sql
SELECT * FROM Orders
WHERE Order_ID = 101;
```

The Slave returns the requested information from its local copy.

### Visual Example

```mermaid
flowchart TD
    A["Customer checks order history"] --> B["Slave Database"]
    B --> C["SELECT Query"]
    C --> D["Reads replicated data"]
    D --> E["Returns order details"]

    classDef input fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef slave fill:#ede9fe,color:#5b21b6,stroke:#8b5cf6
    classDef success fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A input
    class B,C,D slave
    class E success
```

**Remember:** A Slave commonly handles read requests and maintains replicated data.

---

## 4. HOW DOES MASTER-SLAVE ARCHITECTURE WORK?

Let's understand the complete process using an example.

Suppose a shopping application has:

- 1 Master
- 2 Slaves

### Step 1: Customer places an order

The application sends a write request to the Master.

```sql
INSERT INTO Orders VALUES (101, 2000);
```

### Step 2: Master updates its database

The new order is stored in the Master database.

### Step 3: Replication begins

The Master sends the database changes to its Slaves.

### Step 4: Slaves update their copies

Both Slaves apply the received changes.

### Step 5: Customers read the data

Read requests can be distributed among the Slaves.

### Complete Architecture

```mermaid
flowchart TD
    A["🛒 APPLICATION"] --> B["👑 MASTER"]

    B --> C["Write Operation"]
    C --> D["Update Master Database"]

    D --> E["Replication"]
    E --> F["🔵 SLAVE 1"]
    E --> G["🟣 SLAVE 2"]

    H["Read Request"] --> F
    I["Read Request"] --> G

    F --> J["Return Data"]
    G --> K["Return Data"]

    classDef app fill:#243b53,color:#ffffff,stroke:#102a43
    classDef master fill:#fef3c7,color:#78350f,stroke:#d97706,stroke-width:2px
    classDef slave1 fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef slave2 fill:#ede9fe,color:#5b21b6,stroke:#8b5cf6
    classDef success fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A app
    class B,C,D,E master
    class F slave1
    class G slave2
    class H,I,J,K success
```

---

## 5. WHAT IS REPLICATION?

Replication means maintaining copies of data across multiple database servers.

In Master-Slave architecture, the Master sends changes to its Slaves.

Example:

**Before an order is inserted:**

| Server | Orders |
|---|---|
| Master | 100 |
| Slave 1 | 100 |
| Slave 2 | 100 |

**After inserting one new order and completing replication:**

| Server | Orders |
|---|---|
| Master | 101 |
| Slave 1 | 101 |
| Slave 2 | 101 |

All servers eventually contain the updated data.

### Replication Flow

```mermaid
flowchart LR
    A["👑 Master<br/>101 Orders"] -->|"Changes"| B["🔵 Slave 1<br/>101 Orders"]
    A -->|"Changes"| C["🟣 Slave 2<br/>101 Orders"]

    classDef master fill:#fef3c7,color:#78350f,stroke:#d97706,stroke-width:2px
    classDef slave fill:#dbeafe,color:#1e3a8a,stroke:#2563eb,stroke-width:2px

    class A master
    class B,C slave
```

**Important:** Replication may take some time. A Slave can temporarily contain older data. This is called replication lag.

---

## 6. TYPES OF REPLICATION

Two common replication approaches are:

### A. Synchronous Replication

In synchronous replication, the Master waits for the required replica acknowledgement before confirming a write, according to the configured commit policy.

```mermaid
sequenceDiagram
    participant App as Application
    participant M as Master
    participant S as Slave

    App->>M: Write data
    M->>S: Send changes
    S-->>M: Acknowledge
    M-->>App: Confirm write
```

**Advantages:**
- Helps maintain up-to-date replicas.
- Can provide stronger durability guarantees.

**Disadvantages:**
- Can increase write latency.
- A slow or unavailable replica may delay writes.

### B. Asynchronous Replication

In asynchronous replication, the Master confirms the write without waiting for the replica to acknowledge that it has applied the change.

```mermaid
sequenceDiagram
    participant App as Application
    participant M as Master
    participant S as Slave

    App->>M: Write data
    M-->>App: Confirm write
    M->>S: Send changes
    S->>S: Apply changes
```

**Advantages:**
- Faster write acknowledgement.
- Less dependency on replica response time.

**Disadvantages:**
- Replicas may temporarily contain old data.
- Recent changes may be lost during a failure before replication completes.

---

## 7. WHAT HAPPENS IF THE MASTER FAILS?

This is an important concept.

Imagine the Master suddenly becomes unavailable.

```mermaid
flowchart TD
    A["👑 MASTER"] --> B["🔵 SLAVE 1"]
    A --> C["🟣 SLAVE 2"]

    A -.-> D["❌ MASTER FAILURE"]

    B --> E["Available Replica"]
    C --> F["Available Replica"]

    classDef master fill:#fee2e2,color:#991b1b,stroke:#ef4444,stroke-width:2px
    classDef slave fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef fail fill:#fee2e2,color:#991b1b,stroke:#dc2626
    classDef available fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A master
    class B,C slave
    class D fail
    class E,F available
```

The system may perform a process called **Failover**.

### What is Failover?

Failover means switching operations from a failed database server to another suitable server.

For example:

1. Master becomes unavailable.
2. System detects the failure.
3. A suitable Slave is selected.
4. The selected Slave is promoted to become the new Master.
5. Applications are redirected to the new Master.

```mermaid
flowchart TD
    A["Master Failure"] --> B["Detect Failure"]
    B --> C["Select Suitable Slave"]
    C --> D["Promote Slave"]
    D --> E["New Master"]
    E --> F["Redirect Application"]

    classDef fail fill:#fee2e2,color:#991b1b,stroke:#ef4444
    classDef process fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef success fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A fail
    class B,C,D process
    class E,F success
```

**Important:** Failover may be automatic or manual. It requires appropriate monitoring and configuration. It does not always guarantee zero data loss.

---

## 8. ADVANTAGES AND DISADVANTAGES

### ✅ Advantages

1. **Read Scalability:** Multiple Slaves can handle read requests.
2. **Reduced Master Load:** Many read operations can be shifted away from the Master.
3. **Data Replication:** Copies of data exist on multiple servers.
4. **High Availability Support:** A suitable replica may be promoted if the Master fails.
5. **Backup Support:** Replicas can assist with certain backup and reporting workflows, but are not a replacement for independent backups.

### ❌ Disadvantages

1. **Replication Lag:** Slaves may temporarily contain outdated data.
2. **Single Write Point:** A single-Master design concentrates writes on one server.
3. **Master Failure:** Writes may stop until failover is completed.
4. **Management Complexity:** Replication and failover need careful configuration.
5. **Data Consistency Challenges:** Applications must handle situations where a recent write is not yet visible on a Slave.

---

## 9. REAL-LIFE EXAMPLE — E-COMMERCE WEBSITE

Imagine a website receiving thousands of requests every second.

| User Activity | Database Server |
|---|---|
| Register a new account | Master |
| Place an order | Master |
| Update customer address | Master |
| View products | Slave |
| View order history | Slave |
| Generate reports | Slave |

The exact routing depends on the application's consistency requirements.

For example, immediately after placing an order, the application may read from the Master to ensure it sees the latest order.

---

## 10. QUICK REVISION

| Term | Meaning |
|---|---|
| Master | Main database server handling writes |
| Slave | Replica commonly handling reads |
| Replication | Copying database changes to replicas |
| Synchronous | Waits for required replica acknowledgement |
| Asynchronous | Does not wait for replica acknowledgement |
| Replication Lag | Delay in applying changes on a replica |
| Failover | Switching operations after a server failure |
| Promotion | Making a replica the new Master |

### Final Concept

```text
             MASTER
          (Write Data)
               |
          Replication
           /       \
          /         \
      SLAVE 1     SLAVE 2
      (Read)       (Read)
```

**One-line revision:**

Master-Slave Architecture is a database design where one primary server handles write operations and one or more replica servers maintain copies of its data and commonly handle read operations.
