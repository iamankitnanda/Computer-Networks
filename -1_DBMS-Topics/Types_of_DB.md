
# 📘 TYPES OF DATABASES

> A Database is an organised collection of related data that can be easily stored, accessed, managed and updated.

Imagine a college that needs to store:
- Student records
- Teacher details
- Attendance
- Examination results
- Library information
- Fees and payments

All this information needs to be stored systematically.

But every application does not store data in the same way.

Some databases use tables, some use documents, some use graphs, and others distribute data across multiple computers.

Therefore, databases are classified into different types based on their structure, data organisation and working method.

---

# 1. 🧠 Classification of Databases

Databases can be classified in different ways.

One common classification is based on their data model.

### Main Types

1. Hierarchical Database
2. Network Database
3. Relational Database
4. Object-Oriented Database
5. NoSQL Database

Other classifications are based on architecture, location and workload.

```mermaid
flowchart TD
    A["TYPES OF DATABASES"] --> B["Hierarchical"]
    A --> C["Network"]
    A --> D["Relational"]
    A --> E["Object-Oriented"]
    A --> F["NoSQL"]

    F --> G["Document"]
    F --> H["Key-Value"]
    F --> I["Column-Family"]
    F --> J["Graph"]

    classDef root fill:#7c3aed,color:#fff
    classDef main fill:#2563eb,color:#fff
    classDef sub fill:#0891b2,color:#fff

    class A root
    class B,C,D,E,F main
    class G,H,I,J sub
```

---

# 2. 🌳 Hierarchical Database

A Hierarchical Database stores data in a tree-like structure.

It organises records in a parent-child relationship.

### Main Concept

- One parent can have multiple children.
- Each child generally has only one parent.
- Data is organised in levels.
- Relationships follow a tree structure.

### Example: College Structure

Imagine a college having different departments.

Each department has multiple students.

```mermaid
flowchart TD
    A["COLLEGE"] --> B["CSE Department"]
    A --> C["IT Department"]
    A --> D["Mechanical Department"]

    B --> E["Student 1"]
    B --> F["Student 2"]

    C --> G["Student 3"]
    C --> H["Student 4"]

    D --> I["Student 5"]
    D --> J["Student 6"]

    classDef root fill:#7c3aed,color:#fff
    classDef department fill:#2563eb,color:#fff
    classDef student fill:#16a34a,color:#fff

    class A root
    class B,C,D department
    class E,F,G,H,I,J student
```

Here:

- College = Root node
- Departments = Child nodes
- Students = Further child nodes

### Characteristics

1. Data is stored in a tree structure.
2. Follows parent-child relationships.
3. Each child has one parent in the basic model.
4. Navigation generally follows predefined paths.
5. Suitable for naturally hierarchical data.

### Advantages

- Simple structure.
- Fast navigation along known paths.
- Easy to understand parent-child relationships.

### Disadvantages

- Difficult to represent many-to-many relationships.
- Structural changes can be difficult.
- Data access can become complex when relationships do not follow the tree.

### Example Database

IBM Information Management System (IMS).

### Real-Life Analogy

Think of a computer's folder structure:

```text
COLLEGE
│
├── CSE
│   ├── Ankit
│   └── Aman
│
├── IT
│   ├── Rahul
│   └── Priya
│
└── Mechanical
    ├── Rohan
    └── Sneha
```

Each folder can contain subfolders or files, following a hierarchical arrangement.

---

# 3. 🕸️ Network Database

A Network Database stores data in a graph-like structure using records and links.

Unlike a hierarchical database, a child record can have multiple parent records.

This makes it suitable for representing complex relationships.

### Main Concept

- Records are connected through links.
- A record can have multiple relationships.
- Supports many-to-many relationships.
- Data can be accessed through different paths.

### Example: Students and Courses

Suppose:

- Ankit studies DBMS and Java.
- Rahul studies DBMS and Python.
- Priya studies Java and Python.

A student can study multiple courses, and one course can have multiple students.

```mermaid
flowchart LR
    A["Ankit"] --> D["DBMS"]
    A --> E["Java"]

    B["Rahul"] --> D
    B --> F["Python"]

    C["Priya"] --> E
    C --> F

    classDef student fill:#2563eb,color:#fff
    classDef course fill:#16a34a,color:#fff

    class A,B,C student
    class D,E,F course
```

Notice that DBMS has multiple students connected to it.

This kind of relationship is difficult to represent using a simple hierarchical tree.

### Characteristics

1. Data is organised as interconnected records.
2. Supports multiple parent-child relationships.
3. Can represent many-to-many relationships.
4. Provides multiple navigation paths.
5. Uses links or pointers to connect records.

### Advantages

- Handles complex relationships.
- More flexible than a basic hierarchical model.
- Efficient navigation through predefined links.

### Disadvantages

- Complex database design.
- Difficult to maintain large networks of relationships.
- Application developers may need to understand navigation paths.

### Example

Integrated Data Store (IDS) is an early example of a network database system. IDMS is another well-known network DBMS.

### Real-Life Analogy

Think of a social network.

One person can be connected to hundreds of people, and every person can have many connections.

It does not follow a simple parent-child tree.

---

# 4. 📊 Relational Database

A Relational Database stores data in the form of tables.

It is one of the most widely used database models.

Each table contains:
- Rows (Records)
- Columns (Attributes)

Tables can be connected using keys.

### Example: Student Table

| Student_ID | Name | Dept_ID |
|---|---|---|
| 101 | Ankit | 1 |
| 102 | Aman | 2 |
| 103 | Rahul | 1 |

### Department Table

| Dept_ID | Department_Name |
|---|---|
| 1 | CSE |
| 2 | IT |

### How Are Tables Connected?

The `Dept_ID` in the Student table refers to `Dept_ID` in the Department table.

```mermaid
flowchart TD
    A["STUDENT TABLE"] --> B["Student_ID"]
    A --> C["Name"]
    A --> D["Dept_ID"]

    D -->|"Foreign Key"| E["DEPARTMENT TABLE"]
    E --> F["Dept_ID"]
    E --> G["Department_Name"]

    classDef table fill:#2563eb,color:#fff
    classDef column fill:#0891b2,color:#fff
    classDef relation fill:#16a34a,color:#fff

    class A,E table
    class B,C,D,F,G column
```

### Important Terms

**1. Relation:** A table in a relational database.

**2. Tuple:** A row or record in a table.

**3. Attribute:** A column or property.

**4. Primary Key:** A field that uniquely identifies each record.

**5. Foreign Key:** A field that refers to a key in another table.

### Characteristics

1. Stores data in tables.
2. Uses rows and columns.
3. Supports relationships between tables.
4. Uses SQL for querying and managing data.
5. Supports constraints and transaction processing.

### Advantages

- Easy to organise structured data.
- Supports powerful queries.
- Maintains relationships using keys.
- Reduces unnecessary duplication through good database design.
- Strong transaction support is common.

### Disadvantages

- Complex relationships can require multiple joins.
- Schema changes need careful management.
- Large distributed workloads may require additional architecture.

### Examples

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- SQLite

### Real-Life Analogy

Think of an Excel workbook containing separate sheets for students, teachers and departments.

The sheets are connected using common IDs.

A relational database follows a similar idea, with additional rules and powerful query capabilities.

---

# 5. 🧱 Object-Oriented Database

An Object-Oriented Database stores data in the form of objects.

It follows concepts from Object-Oriented Programming (OOP).

An object contains:

- Attributes (Data)
- Methods (Functions or Behaviour)

### Example: Student Object

Imagine a Student class in Java.

```java
class Student {

    int studentId;
    String name;
    int age;

    void display() {
        System.out.println(name);
    }
}
```

An object of this class contains its own data.

```java
Student s1 = new Student();

s1.studentId = 101;
s1.name = "Ankit";
s1.age = 19;
```

An object-oriented database can store and retrieve objects while preserving their object-oriented structure.

### Visual Representation

```mermaid
flowchart TD
    A["STUDENT OBJECT"] --> B["Attributes"]
    A --> C["Methods"]

    B --> D["Student ID = 101"]
    B --> E["Name = Ankit"]
    B --> F["Age = 19"]

    C --> G["display()"]
    C --> H["updateDetails()"]

    classDef object fill:#7c3aed,color:#fff
    classDef attribute fill:#2563eb,color:#fff
    classDef method fill:#16a34a,color:#fff

    class A object
    class B,D,E,F attribute
    class C,G,H method
```

### Characteristics

1. Stores data as objects.
2. Supports object-oriented concepts.
3. Can support inheritance and encapsulation.
4. Stores complex objects and relationships.
5. Useful for applications with complex data structures.

### Advantages

- Natural integration with object-oriented programming.
- Suitable for complex data.
- Can reduce the need for converting objects into relational tables.

### Disadvantages

- Less widely adopted than relational databases.
- Fewer standardised query approaches.
- Can have a steeper learning curve.

### Examples

- ObjectDB
- db4o (historical example)

### Real-Life Analogy

Think of a Java application where a Student object contains the student's details and related behaviour.

An object-oriented database stores objects in a way that matches this programming model.

---

# 6. 🌐 NoSQL Database

NoSQL means "Not Only SQL".

NoSQL databases use non-relational data models and offer different ways to store data.

They are often used when applications need flexible data structures, specialised access patterns or distributed storage.

There are four major types.

## 6.1 📄 Document Database

Stores data in documents, often using JSON-like structures.

Example:

```json
{
  "student_id": 101,
  "name": "Ankit",
  "department": "CSE",
  "skills": ["Python", "Java", "C++"]
}
```

**Example:** MongoDB

## 6.2 🔑 Key-Value Database

Stores information in key-value pairs.

```text
user_101 → Ankit
user_102 → Rahul
user_103 → Priya
```

**Example:** Redis

## 6.3 🏢 Column-Family Database

Organises data into rows and column families, with flexible columns across records.

**Example:** Apache Cassandra

## 6.4 🕸️ Graph Database

Stores entities as nodes and relationships as edges.

**Example:** Neo4j

### Complete NoSQL Classification

```mermaid
flowchart TD
    A["NoSQL DATABASE"] --> B["Document"]
    A --> C["Key-Value"]
    A --> D["Column-Family"]
    A --> E["Graph"]

    B --> F["MongoDB"]
    C --> G["Redis"]
    D --> H["Cassandra"]
    E --> I["Neo4j"]

    classDef root fill:#7c3aed,color:#fff
    classDef type fill:#2563eb,color:#fff
    classDef example fill:#16a34a,color:#fff

    class A root
    class B,C,D,E type
    class F,G,H,I example
```

### Characteristics

1. Supports different data models.
2. Many systems offer flexible schemas.
3. Often designed for distributed storage.
4. Useful for large-scale and specialised workloads.
5. Features vary depending on the database type.

---

# 7. 🖥️ Types of Databases Based on Architecture

Databases can also be classified according to how they are deployed and accessed.

## 7.1 Centralized Database

A Centralized Database stores data at one central location or system.

All users access the same central database.

### Example

A college maintains all student records on one central database server.

```mermaid
flowchart TD
    A["Central Database Server"] --> B["Admin"]
    A --> C["Teacher"]
    A --> D["Student"]

    classDef db fill:#7c3aed,color:#fff
    classDef user fill:#2563eb,color:#fff

    class A db
    class B,C,D user
```

### Advantages

- Centralised management.
- Easier to maintain consistency.
- Easier central backup and administration.

### Disadvantages

- Server failure can interrupt access.
- Heavy traffic can overload the central system.
- Users may experience network delays.

---

## 7.2 Distributed Database

A Distributed Database stores logically related data across multiple computers or locations connected through a network.

Although data is distributed, the system is designed to work as one logical database.

### Example

A banking organisation has branches in different cities.

Each location may maintain or access distributed database components.

```mermaid
flowchart TD
    A["Distributed Database System"] --> B["Bhubaneswar Server"]
    A --> C["Cuttack Server"]
    A --> D["Rairangpur Server"]

    B --> E["Local Data"]
    C --> F["Local Data"]
    D --> G["Local Data"]

    B <-->|"Network"| C
    C <-->|"Network"| D
    B <-->|"Network"| D

    classDef root fill:#7c3aed,color:#fff
    classDef server fill:#2563eb,color:#fff
    classDef data fill:#16a34a,color:#fff

    class A root
    class B,C,D server
    class E,F,G data
```

### Advantages

- Data can be accessed from multiple locations.
- Workload can be distributed.
- Can improve availability and scalability when designed properly.

### Disadvantages

- More complex management.
- Network failures can affect operations.
- Maintaining consistency across locations can be challenging.

### Important Terms

**Data Replication:** Maintaining copies of data at multiple locations.

**Data Fragmentation:** Dividing a database into smaller parts and storing them at different locations.

---

# 8. ☁️ Types of Databases Based on Location and Access

## 8.1 Cloud Database

A Cloud Database is hosted on cloud infrastructure and accessed through a network.

Instead of managing all physical database hardware yourself, you can use cloud services.

### Example

An application stores its user information using a cloud-hosted database.

```mermaid
flowchart TD
    A["User"] --> B["Application"]
    B --> C["Internet"]
    C --> D["Cloud Database"]
    D --> E["Stored Data"]

    classDef user fill:#2563eb,color:#fff
    classDef app fill:#7c3aed,color:#fff
    classDef cloud fill:#0891b2,color:#fff
    classDef data fill:#16a34a,color:#fff

    class A user
    class B app
    class C,D cloud
    class E data
```

### Examples

- Amazon RDS
- Google Cloud SQL
- Azure SQL Database
- MongoDB Atlas

### Advantages

- Access from different locations.
- Flexible resource scaling.
- Managed backup and maintenance options.
- Reduced need to manage physical database infrastructure.

### Disadvantages

- Depends on network connectivity.
- Service costs can increase with usage.
- Requires proper security and access management.

---

# 9. ⚙️ Types of Databases Based on Workload

Another way to classify databases is by the kind of work they perform.

## 9.1 OLTP Database

OLTP stands for **Online Transaction Processing**.

It is designed to handle frequent day-to-day transactions.

### Examples

- Bank money transfers
- Online shopping orders
- Ticket booking
- ATM transactions

### Example

A shopping application processes:

1. Customer places an order.
2. Payment is recorded.
3. Stock quantity is updated.
4. Order status is changed.

```mermaid
flowchart TD
    A["Customer Places Order"] --> B["Record Order"]
    B --> C["Process Payment"]
    C --> D["Update Inventory"]
    D --> E["Confirm Order"]

    classDef step fill:#2563eb,color:#fff
    classDef final fill:#16a34a,color:#fff

    class A,B,C,D step
    class E final
```

**Main focus:** Fast, reliable transaction processing.

## 9.2 OLAP Database / Data Warehouse

OLAP stands for **Online Analytical Processing**.

It is designed for analysing large amounts of historical data and supporting complex analytical queries.

### Example

An e-commerce company wants to analyse:

- Total sales per month.
- Best-selling products.
- Revenue by city.
- Customer purchasing trends.

Instead of handling individual orders, it analyses collected data.

```mermaid
flowchart TD
    A["Historical Data"] --> B["Data Warehouse"]
    B --> C["Sales Analysis"]
    B --> D["Customer Analysis"]
    B --> E["Product Analysis"]

    C --> F["Business Reports"]
    D --> F
    E --> F

    classDef source fill:#2563eb,color:#fff
    classDef warehouse fill:#7c3aed,color:#fff
    classDef analysis fill:#0891b2,color:#fff
    classDef result fill:#16a34a,color:#fff

    class A source
    class B warehouse
    class C,D,E analysis
    class F result
```

**Main focus:** Analysis, reporting and decision-making.

### OLTP vs OLAP

| Feature | OLTP | OLAP |
|---|---|---|
| Full form | Online Transaction Processing | Online Analytical Processing |
| Purpose | Daily transactions | Data analysis |
| Data | Current operational data | Historical and integrated data |
| Operations | Insert, update, delete, retrieve | Complex queries and aggregation |
| Users | Customers, employees, applications | Analysts, managers |
| Example | Banking transaction system | Sales analysis system |

---

# 10. ⚖️ Comparison of Major Database Types

| Database Type | Data Organisation | Main Feature | Example |
|---|---|---|---|
| Hierarchical | Tree | Parent-child structure | IBM IMS |
| Network | Linked records | Multiple relationships | IDMS |
| Relational | Tables | Rows, columns and keys | MySQL |
| Object-Oriented | Objects | Stores objects | ObjectDB |
| Document | Documents | Flexible document structure | MongoDB |
| Key-Value | Key-value pairs | Direct key-based lookup | Redis |
| Column-Family | Column families | Distributed data organisation | Cassandra |
| Graph | Nodes and edges | Relationship-focused | Neo4j |
| Centralized | One central location | Central management | Central college database |
| Distributed | Multiple locations | Data distributed across systems | Distributed banking system |
| Cloud | Cloud infrastructure | Network-accessible database service | Amazon RDS |
| OLTP | Transaction-oriented | Day-to-day operations | Banking transactions |
| OLAP | Analysis-oriented | Reporting and analytics | Data warehouse |

**Note:** These categories are not mutually exclusive. For example, a relational database can also be distributed, cloud-hosted and used for OLTP.

---

# 11. 🧠 Quick Revision Map

```mermaid
flowchart TD
    A["TYPES OF DATABASES"] --> B["Based on Data Model"]
    A --> C["Based on Architecture"]
    A --> D["Based on Deployment"]
    A --> E["Based on Workload"]

    B --> F["Hierarchical"]
    B --> G["Network"]
    B --> H["Relational"]
    B --> I["Object-Oriented"]
    B --> J["NoSQL"]

    J --> K["Document"]
    J --> L["Key-Value"]
    J --> M["Column-Family"]
    J --> N["Graph"]

    C --> O["Centralized"]
    C --> P["Distributed"]

    D --> Q["Cloud Database"]

    E --> R["OLTP"]
    E --> S["OLAP"]

    classDef root fill:#7c3aed,color:#fff
    classDef category fill:#2563eb,color:#fff
    classDef item fill:#0891b2,color:#fff
    classDef sub fill:#16a34a,color:#fff

    class A root
    class B,C,D,E category
    class F,G,H,I,J,O,P,Q,R,S item
    class K,L,M,N sub
```

---

# 🎯 12. Important Points to Remember

| Type | Easy Way to Remember |
|---|---|
| Hierarchical | Tree structure |
| Network | Multiple interconnected relationships |
| Relational | Tables |
| Object-Oriented | Objects and classes |
| Document | JSON-like documents |
| Key-Value | Key → Value |
| Column-Family | Rows and column families |
| Graph | Nodes and edges |
| Centralized | One central location |
| Distributed | Multiple connected locations |
| Cloud | Database hosted on cloud infrastructure |
| OLTP | Daily transactions |
| OLAP | Data analysis |

---

# 🧩 Final Concept — One Real-Life Example

Imagine you are developing a complete college management system.

Different database types can serve different purposes:

- **Relational Database:** Student details, fees and examination records.
- **Document Database:** Flexible student profiles and project information.
- **Key-Value Database:** Frequently accessed session and cache data.
- **Graph Database:** Relationships between students, courses and projects.
- **OLTP System:** Daily fee payments and attendance updates.
- **OLAP System:** Analysing attendance and academic performance over several years.
- **Cloud Database:** Hosting the database so authorised users can access it online.

> **Remember:** No single database type is best for every situation. The right choice depends on the type of data, relationships, workload, performance requirements and application needs.
