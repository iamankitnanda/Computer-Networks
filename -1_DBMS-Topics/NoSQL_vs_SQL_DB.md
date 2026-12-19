
# 📘 SQL vs NoSQL DATABASES

> **SQL and NoSQL are two different approaches to storing, organising and managing data in a database.**

Imagine you are building an online shopping application like Amazon.

You need to store:
- Customer details
- Product information
- Orders
- Payments
- Reviews
- Shopping carts

But how should this data be stored?

Should everything follow a fixed table structure, or should the database allow flexible data formats?

This is where SQL and NoSQL databases come into the picture.

---

# 1. 🧠 What Is an SQL Database?

SQL stands for **Structured Query Language**.

An SQL database is generally a relational database (RDBMS) that stores data in the form of tables consisting of rows and columns.

It follows a predefined structure called a **schema**.

### Example: Student Database

Suppose we have a Student table.

| Student_ID | Name | Age | Department |
|---|---|---|---|
| 101 | Aman | 19 | CSE |
| 102 | Rahul | 20 | IT |
| 103 | Priya | 19 | CSE |
| 104 | Ankit | 20 | CSE |

Here:

- Each row represents one student.
- Each column represents one attribute.
- Student_ID can uniquely identify each student.

### Visual Representation

```mermaid
flowchart TD
    A["SQL DATABASE"] --> B["STUDENT TABLE"]
    B --> C["Rows = Records"]
    B --> D["Columns = Attributes"]
    B --> E["Schema = Table Structure"]

    classDef root fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef child fill:#0891b2,color:#fff,stroke:#0e7490

    class A root
    class B,C,D,E child
```

### Example SQL Query

```sql
-- Create a table
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT,
    Department VARCHAR(20)
);

-- Insert data
INSERT INTO Student
VALUES (101, 'Aman', 19, 'CSE');

-- Retrieve data
SELECT * FROM Student;
```

### Popular SQL Databases

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- SQLite

**Real-life analogy:** An SQL database is like a school register. Every student record follows the same predefined columns, such as Roll Number, Name, Age and Department.

---

# 2. 🌐 What Is a NoSQL Database?

NoSQL generally means **Not Only SQL**.

NoSQL databases are non-relational databases that provide different ways of storing and managing data.

Unlike traditional relational databases, many NoSQL databases allow flexible data structures.

Data does not always need to be stored in rows and columns.

### Example

Suppose we store student information in a document format.

```json
{
  "student_id": 101,
  "name": "Aman",
  "age": 19,
  "department": "CSE",
  "skills": ["Python", "Java", "C++"]
}
```

Another student can have additional information:

```json
{
  "student_id": 102,
  "name": "Rahul",
  "age": 20,
  "department": "IT",
  "skills": ["JavaScript", "React"],
  "internship": "Web Development"
}
```

Notice that both documents do not have exactly the same fields.

Many document databases allow this kind of flexible structure.

### Visual Representation

```mermaid
flowchart TD
    A["NoSQL DATABASE"] --> B["Document 1"]
    A --> C["Document 2"]
    A --> D["Document 3"]

    B --> E["Name, Age, Skills"]
    C --> F["Name, Age, Internship"]
    D --> G["Name, Address, Projects"]

    classDef root fill:#7c3aed,color:#fff
    classDef doc fill:#0891b2,color:#fff
    classDef data fill:#16a34a,color:#fff

    class A root
    class B,C,D doc
    class E,F,G data
```

### Popular NoSQL Databases

- MongoDB
- Apache Cassandra
- Redis
- Couchbase
- Neo4j

**Real-life analogy:** A NoSQL database is like a collection of digital files. One file can contain student details and skills, while another can contain additional information such as internships or projects.

---

# 3. 🔍 Types of NoSQL Databases

NoSQL is not just one database structure.

It has four major types:

1. Document Database
2. Key-Value Database
3. Column-Family Database
4. Graph Database

Let's understand each.

---

## 3.1 📄 Document Database

A Document Database stores data in document formats such as JSON-like structures.

Each document can contain different fields and nested information.

### Example

```json
{
  "product_id": 101,
  "name": "Laptop",
  "price": 55000,
  "brand": "ASUS",
  "specifications": {
    "ram": "16GB",
    "storage": "512GB SSD",
    "processor": "Ryzen 5"
  }
}
```

Here, product information is stored together inside one document.

### Structure

```mermaid
flowchart TD
    A["Document Database"] --> B["Collection: Products"]
    B --> C["Document 1"]
    B --> D["Document 2"]

    C --> E["Product Details"]
    E --> F["Name"]
    E --> G["Price"]
    E --> H["Specifications"]

    classDef root fill:#7c3aed,color:#fff
    classDef collection fill:#2563eb,color:#fff
    classDef document fill:#0891b2,color:#fff
    classDef field fill:#16a34a,color:#fff

    class A root
    class B collection
    class C,D document
    class E,F,G,H field
```

**Example database:** MongoDB

**Used in:** Content management systems, product catalogues, user profiles and applications with flexible data structures.

---

## 3.2 🔑 Key-Value Database

A Key-Value Database stores data as a pair:

- Key = Unique identifier
- Value = Data associated with that key

Think of it like a dictionary in Python.

### Example

```text
Key              Value
--------------------------------
user_101         Ankit
user_102         Rahul
user_103         Priya
```

The key is used to retrieve its corresponding value.

### Visual Representation

```mermaid
flowchart TD
    A["KEY-VALUE DATABASE"] --> B["Key: user_101"]
    A --> C["Key: user_102"]
    A --> D["Key: user_103"]

    B --> E["Value: Ankit"]
    C --> F["Value: Rahul"]
    D --> G["Value: Priya"]

    classDef root fill:#7c3aed,color:#fff
    classDef key fill:#2563eb,color:#fff
    classDef value fill:#16a34a,color:#fff

    class A root
    class B,C,D key
    class E,F,G value
```

### Python Dictionary Analogy

```python
students = {
    "user_101": "Ankit",
    "user_102": "Rahul",
    "user_103": "Priya"
}

print(students["user_101"])
```

Output:

```text
Ankit
```

**Example database:** Redis

**Used in:** Caching, session management, quick lookups and temporary data storage.

---

## 3.3 🏢 Column-Family Database

A Column-Family Database stores data using rows and column families.

It is designed for handling large amounts of distributed data.

Unlike a traditional relational table, different rows can have different columns within a column family, depending on the database design.

### Example

Imagine a social media application.

```text
USER PROFILE COLUMN FAMILY

User 101:
    Name = Ankit
    City = Odisha
    Age = 18

User 102:
    Name = Rahul
    Age = 20

User 103:
    Name = Priya
    City = Delhi
```

Notice that every user does not necessarily have the same stored columns.

### Visual Representation

```mermaid
flowchart TD
    A["Column-Family Database"] --> B["User 101"]
    A --> C["User 102"]

    B --> D["Name: Ankit"]
    B --> E["City: Odisha"]
    B --> F["Age: 18"]

    C --> G["Name: Rahul"]
    C --> H["Age: 20"]

    classDef root fill:#7c3aed,color:#fff
    classDef row fill:#2563eb,color:#fff
    classDef data fill:#16a34a,color:#fff

    class A root
    class B,C row
    class D,E,F,G,H data
```

**Example database:** Apache Cassandra

**Used in:** Large-scale distributed applications, event data, analytics and applications that handle massive amounts of data.

---

## 3.4 🕸️ Graph Database

A Graph Database stores data using:

- Nodes = Entities
- Edges = Relationships
- Properties = Information about nodes or relationships

It is especially useful when relationships between data are important.

### Example: Social Media

Imagine a social network.

- Ankit is connected to Rahul.
- Rahul is connected to Priya.
- Ankit follows Priya.

These relationships can be represented as a graph.

```mermaid
flowchart LR
    A["Ankit"] -->|"Follows"| B["Rahul"]
    B -->|"Follows"| C["Priya"]
    A -->|"Follows"| C

    classDef person fill:#2563eb,color:#fff,stroke:#1d4ed8
    class A,B,C person
```

Here:

- Ankit, Rahul and Priya are nodes.
- Follows is the relationship or edge.

**Example database:** Neo4j

**Used in:** Social networks, recommendation engines, fraud detection and relationship analysis.

---

# 4. ⚔️ SQL vs NoSQL — Main Differences

Now let's compare both approaches.

| Feature | SQL Database | NoSQL Database |
|---|---|---|
| Structure | Tables | Documents, key-value, graphs, column families |
| Data model | Relational | Non-relational |
| Schema | Generally predefined | Often flexible |
| Relationships | Tables connected using keys | Depends on database type |
| Query language | SQL | Varies by database |
| Scaling | Traditionally vertical; horizontal options exist | Often designed for horizontal scaling |
| Transactions | Strong ACID support is common | Depends on database; many support ACID transactions |
| Data format | Structured data | Structured, semi-structured or other flexible models |
| Examples | MySQL, PostgreSQL | MongoDB, Redis, Cassandra |

---

# 5. 🏗️ Schema: Fixed vs Flexible

One of the major differences is how databases organise their structure.

## SQL — Predefined Schema

In SQL databases, we generally define the table structure before inserting records.

Example:

```sql
CREATE TABLE Student (
    ID INT,
    Name VARCHAR(50),
    Age INT
);
```

The table has three defined columns.

```text
STUDENT TABLE

┌─────┬────────┬─────┐
│ ID  │ Name   │ Age │
├─────┼────────┼─────┤
│ 101 │ Aman   │ 19  │
│ 102 │ Rahul  │ 20  │
│ 103 │ Priya  │ 19  │
└─────┴────────┴─────┘
```

The database enforces the defined structure and constraints.

## NoSQL — Flexible Schema

Many NoSQL databases allow documents with different fields.

```json
{
  "id": 101,
  "name": "Aman",
  "age": 19
}
```

Another document:

```json
{
  "id": 102,
  "name": "Rahul",
  "age": 20,
  "skills": ["Python", "Java"]
}
```

The second document contains an additional field.

### Visual Difference

```mermaid
flowchart TD
    A["Database Schema"] --> B["SQL"]
    A --> C["NoSQL"]

    B --> D["Predefined Structure"]
    D --> E["Consistent Table Columns"]

    C --> F["Often Flexible Structure"]
    F --> G["Documents May Have Different Fields"]

    classDef root fill:#7c3aed,color:#fff
    classDef sql fill:#2563eb,color:#fff
    classDef nosql fill:#0891b2,color:#fff
    classDef result fill:#16a34a,color:#fff

    class A root
    class B,D,E sql
    class C,F,G nosql
```

**Important:** Flexible schema does not mean NoSQL databases have no structure or rules. Applications and databases can still enforce validation and constraints.

---

# 6. 🔗 How Relationships Are Managed

This is another important difference.

## SQL — Relationships Through Foreign Keys

Suppose we have two tables.

### Student Table

| Student_ID | Name |
|---|---|
| 101 | Aman |
| 102 | Rahul |

### Department Table

| Dept_ID | Department |
|---|---|
| 1 | CSE |
| 2 | IT |

A student table can store Dept_ID as a Foreign Key.

```text
       STUDENT TABLE
   ┌─────────────────────┐
   │ Student_ID | Dept_ID│
   ├─────────────────────┤
   │ 101        | 1      │
   │ 102        | 2      │
   └─────────────────────┘
               |
               | Foreign Key
               ▼
      DEPARTMENT TABLE
   ┌─────────────────────┐
   │ Dept_ID | Department│
   ├─────────────────────┤
   │ 1       | CSE       │
   │ 2       | IT        │
   └─────────────────────┘
```

The tables are connected through the foreign key.

## NoSQL — Relationships Through Different Approaches

Depending on the database, relationships may be managed using:

1. Embedded documents
2. References
3. Graph edges

### Example: Embedded Document

```json
{
  "student_id": 101,
  "name": "Aman",
  "department": {
    "dept_id": 1,
    "department_name": "CSE"
  }
}
```

Here, department information is stored inside the student document.

### Example: Reference

```json
{
  "student_id": 101,
  "name": "Aman",
  "department_id": 1
}
```

The department information can be stored separately and referenced using its ID.

**Remember:** SQL commonly uses relational tables and foreign keys. NoSQL can use embedded data, references or graph relationships, depending on its model.

---

# 7. 📈 Scalability — Vertical vs Horizontal

Scalability means the ability of a database system to handle increasing workloads.

There are two important approaches.

## 7.1 Vertical Scaling (Scale Up)

Vertical scaling means increasing the resources of one server.

For example:

- More RAM
- Faster CPU
- More storage

```mermaid
flowchart TD
    A["One Database Server"] --> B["Upgrade Server"]
    B --> C["More RAM + Faster CPU"]
    C --> D["Higher Processing Capacity"]

    classDef a fill:#2563eb,color:#fff
    classDef b fill:#7c3aed,color:#fff
    classDef c fill:#d97706,color:#fff
    classDef d fill:#16a34a,color:#fff

    class A a
    class B b
    class C c
    class D d
```

## 7.2 Horizontal Scaling (Scale Out)

Horizontal scaling means adding more servers to distribute the workload or data.

```mermaid
flowchart TD
    A["Application"] --> B["Database System"]

    B --> C["Server 1"]
    B --> D["Server 2"]
    B --> E["Server 3"]

    C --> F["Data / Workload"]
    D --> G["Data / Workload"]
    E --> H["Data / Workload"]

    classDef app fill:#7c3aed,color:#fff
    classDef db fill:#2563eb,color:#fff
    classDef server fill:#0891b2,color:#fff
    classDef data fill:#16a34a,color:#fff

    class A app
    class B db
    class C,D,E server
    class F,G,H data
```

NoSQL systems are often designed with horizontal distribution in mind.

However, modern SQL databases can also support horizontal scaling through replication, partitioning, sharding and distributed architectures.

**Real-life analogy:**

- Vertical scaling = Making one restaurant kitchen bigger.
- Horizontal scaling = Opening more restaurant branches to distribute customers.

---

# 8. 🔒 ACID Properties and Transactions

A transaction is a group of database operations treated as one logical unit.

ACID stands for:

- Atomicity
- Consistency
- Isolation
- Durability

SQL databases commonly provide strong ACID transaction support.

Many modern NoSQL databases also support ACID transactions, although the exact capabilities and scope vary.

### Example: Bank Transfer

Suppose ₹1,000 is transferred from Account A to Account B.

Two operations are required:

```text
1. Deduct ₹1,000 from Account A.
2. Add ₹1,000 to Account B.
```

Both operations should succeed together.

If the second operation fails, the first should not remain as a completed transfer.

```mermaid
flowchart TD
    A["Start Transaction"] --> B["Deduct ₹1,000 from A"]
    B --> C["Add ₹1,000 to B"]
    C --> D{"Both Operations Successful?"}

    D -->|Yes| E["COMMIT"]
    D -->|No| F["ROLLBACK"]

    classDef start fill:#2563eb,color:#fff
    classDef process fill:#7c3aed,color:#fff
    classDef decision fill:#d97706,color:#fff
    classDef success fill:#16a34a,color:#fff
    classDef failure fill:#dc2626,color:#fff

    class A start
    class B,C process
    class D decision
    class E success
    class F failure
```

**Important:** Do not assume every NoSQL database has weaker transaction support. Transaction guarantees depend on the particular database and its configuration.

---

# 9. 🏢 Real-World Use Cases

Different applications have different data requirements.

## When SQL Is Suitable

- Banking systems
- Financial applications
- Inventory management
- University management systems
- Employee management systems
- Applications requiring complex relational queries

Why?

Because these systems often need structured records, relationships, constraints and reliable transactions.

## When NoSQL Is Suitable

- Social media applications
- Real-time caching
- Large-scale event data
- Product catalogues with varying attributes
- Applications with flexible document structures
- Graph-based recommendation systems

Why?

Because these applications may benefit from flexible data models, specialised data structures or distributed architectures.

---

# 10. 🧪 Practical Example — SQL vs MongoDB

Let's store the same student information in both databases.

## SQL Example (MySQL)

```sql
CREATE TABLE Student (
    ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT,
    Department VARCHAR(20)
);

INSERT INTO Student
VALUES (101, 'Ankit', 19, 'CSE');

SELECT * FROM Student;
```

The data is stored in a relational table.

## NoSQL Example (MongoDB)

```javascript
db.students.insertOne({
    id: 101,
    name: "Ankit",
    age: 19,
    department: "CSE",
    skills: ["Python", "C++", "DBMS"]
});
```

To retrieve the student:

```javascript
db.students.findOne({
    id: 101
});
```

Here, the student information is stored as a document.

---

# 11. ⚖️ SQL vs NoSQL — Advantages and Disadvantages

## SQL Advantages

1. Well-defined relational structure.
2. Powerful querying using SQL.
3. Strong transaction support in many systems.
4. Supports constraints and relationships.
5. Suitable for complex relational queries.

## SQL Disadvantages

1. Schema changes may require careful planning.
2. Complex relational structures can require joins.
3. Scaling large distributed workloads can require additional architecture.

## NoSQL Advantages

1. Flexible data models in many systems.
2. Different database types suit different workloads.
3. Often designed for distributed scaling.
4. Can handle semi-structured data naturally.
5. Useful for specialised access patterns.

## NoSQL Disadvantages

1. Different databases use different query approaches.
2. Data modelling can be challenging.
3. Relationships may require additional application logic or database-specific features.
4. Transaction and consistency features vary by database.
5. Choosing the wrong NoSQL model can reduce performance.

---

# 12. 🧠 Quick Revision Map

```mermaid
flowchart TD
    A["DATABASES"] --> B["SQL"]
    A --> C["NoSQL"]

    B --> D["Relational"]
    D --> E["Tables"]
    D --> F["Predefined Schema"]
    D --> G["Foreign Keys"]

    C --> H["Non-Relational"]
    H --> I["Document"]
    H --> J["Key-Value"]
    H --> K["Column-Family"]
    H --> L["Graph"]

    classDef root fill:#7c3aed,color:#fff
    classDef sql fill:#2563eb,color:#fff
    classDef nosql fill:#0891b2,color:#fff
    classDef detail fill:#16a34a,color:#fff

    class A root
    class B,D sql
    class C,H nosql
    class E,F,G,I,J,K,L detail
```

---

# 🎯 Final Quick Revision

| Concept | SQL | NoSQL |
|---|---|---|
| Full form | Structured Query Language | Not Only SQL |
| Database model | Relational | Non-relational models |
| Storage | Tables | Documents, key-value, graphs, column families |
| Schema | Generally predefined | Often flexible |
| Relationships | Foreign keys, joins | Embedded data, references, graph edges |
| Scaling | Vertical and horizontal approaches | Often designed for horizontal scaling |
| Transactions | ACID support common | Depends on database |
| Examples | MySQL, PostgreSQL | MongoDB, Redis, Cassandra, Neo4j |

## 🧩 Remember This Story

Imagine you are building a college management application.

**SQL approach:**

You create separate tables for students, teachers, departments and courses. You connect them using primary keys and foreign keys.

**NoSQL approach:**

You may store student information as documents, cache frequently accessed data using key-value storage, or represent student-course relationships using a graph database.

Both approaches can solve real-world problems. The correct choice depends on the application's data structure, queries, consistency requirements, scalability needs and workload.

> **Final Concept:** SQL focuses on relational data organised in tables, whereas NoSQL provides multiple non-relational data models designed for different kinds of data and workloads.

---

**Next logical DBMS topic:** Database Architecture — 1-Tier, 2-Tier and 3-Tier Architecture.
