
# 📘 INDEXING IN DBMS

> **Indexing is a technique used to make data retrieval faster in a database.**

Imagine a textbook with 1,000 pages. If you want to find a particular topic, you could check every page one by one. But if the book has an index at the end, you can directly find the page number.

DBMS indexing works in a similar way.

---

## 1. 🤔 Why Do We Need Indexing?

Suppose a database contains 1,00,000 student records.

You want to find a student whose Roll_No is 501.

### Without Indexing — Full Table Scan

The database checks records one by one until it finds the required record.

```mermaid
flowchart TD
    A["Start Searching"] --> B["Check Record 1"]
    B --> C["Check Record 2"]
    C --> D["Check Record 3"]
    D --> E["Continue Checking..."]
    E --> F["Record 501 Found"]

    classDef start fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef check fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef found fill:#16a34a,color:#fff,stroke:#15803d

    class A start
    class B,C,D,E check
    class F found
```

This is called a **Full Table Scan**.

- Many records may need to be checked.
- Searching becomes slower as the table grows.
- Time complexity can be O(n) for an unsorted file.

### With Indexing — Direct Search

Instead of checking every record, DBMS uses an index to locate the required record.

```mermaid
flowchart TD
    A["Search Roll_No = 501"] --> B["Index"]
    B --> C["Find Pointer to Record"]
    C --> D["Go Directly to Record 501"]

    classDef search fill:#2563eb,color:#fff
    classDef index fill:#7c3aed,color:#fff
    classDef pointer fill:#d97706,color:#fff
    classDef result fill:#16a34a,color:#fff

    class A search
    class B index
    class C pointer
    class D result
```

**Main idea:** Indexing reduces the number of records or data blocks that DBMS needs to examine.

---

## 2. 🧠 What Exactly Is an Index?

An index is a separate data structure that stores:

1. Search key — the value used to search.
2. Pointer — the address or reference to the corresponding record or block.

### Example: Student Table

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Aman | 85 |
| 102 | Rahul | 90 |
| 103 | Priya | 78 |
| 104 | Ankit | 95 |

Suppose we create an index on Roll_No.

### Index Structure

```text
       INDEX
   ┌───────────────┐
   │ Search Key    │ Pointer
   ├───────────────┤
   │ 101           │ ────────┐
   │ 102           │ ────────┤
   │ 103           │ ────────┤
   │ 104           │ ────────┘
   └───────────────┘
                              │
                              ▼
                       STUDENT TABLE
                 ┌────────────────────┐
                 │ 101 | Aman  | 85   │
                 │ 102 | Rahul | 90   │
                 │ 103 | Priya | 78   │
                 │ 104 | Ankit | 95   │
                 └────────────────────┘
```

**Important:** The index does not usually store the entire record. It stores the search key and a reference that helps locate the record.

---

# 3. 🗂️ Types of Indexing

In traditional DBMS file-organisation terminology, indexes are commonly classified into:

1. Primary Index
2. Clustering Index
3. Secondary Index

Let's understand each with examples.

---

## 3.1 🔵 Primary Index

A Primary Index is created on the primary key of a file that is physically stored in the order of that key.

### Example

Consider a student table stored in ascending order of Roll_No.

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Aman | 85 |
| 102 | Rahul | 90 |
| 103 | Priya | 78 |
| 104 | Ankit | 95 |
| 105 | Rohan | 82 |
| 106 | Sneha | 88 |

Suppose the records are stored in three blocks:

```text
       DATA FILE

   BLOCK 1
 ┌─────────────────┐
 │ 101 | Aman      │
 │ 102 | Rahul     │
 └─────────────────┘

   BLOCK 2
 ┌─────────────────┐
 │ 103 | Priya     │
 │ 104 | Ankit     │
 └─────────────────┘

   BLOCK 3
 ┌─────────────────┐
 │ 105 | Rohan     │
 │ 106 | Sneha     │
 └─────────────────┘
```

Instead of storing every record in the index, a traditional primary index can store the first key of each block and its pointer.

### Primary Index Structure

```text
       PRIMARY INDEX
    ┌──────────────────┐
    │ Key   | Pointer  │
    ├──────────────────┤
    │ 101   | Block 1  │
    │ 103   | Block 2  │
    │ 105   | Block 3  │
    └──────────────────┘
```

### How Does Searching Work?

Suppose we want Roll_No = 104.

```mermaid
flowchart TD
    A["Search 104"] --> B["Check Primary Index"]
    B --> C["Largest starting key <= 104 is 103"]
    C --> D["Go to Block 2"]
    D --> E["Search inside Block 2"]
    E --> F["Find Record 104"]

    classDef a fill:#2563eb,color:#fff
    classDef b fill:#7c3aed,color:#fff
    classDef c fill:#d97706,color:#fff
    classDef d fill:#16a34a,color:#fff

    class A a
    class B,C b
    class D,E c
    class F d
```

### Characteristics

- Created on the ordering primary key.
- Data records are physically ordered by that key.
- Usually a sparse index in the traditional block-indexing model.
- Helps locate the required data block quickly.

**Real-life example:** A school stores student files according to roll number. A small directory containing the starting roll number of each storage section helps locate a student's file.

---

## 3.2 🟢 Clustering Index

A Clustering Index is created on a non-unique field that determines the physical ordering of records.

Unlike a primary index, multiple records can have the same value.

### Example

Consider an employee table physically arranged according to Department.

| Emp_ID | Name | Department |
|---|---|---|
| 101 | Aman | CSE |
| 102 | Rahul | CSE |
| 103 | Priya | IT |
| 104 | Ankit | IT |
| 105 | Rohan | HR |
| 106 | Sneha | HR |

Notice that Department is not unique.

Multiple employees belong to the same department.

### Data Organisation

```text
          EMPLOYEE FILE

      CSE GROUP
   ┌─────────────────┐
   │ 101 | Aman      │
   │ 102 | Rahul     │
   └─────────────────┘

      IT GROUP
   ┌─────────────────┐
   │ 103 | Priya     │
   │ 104 | Ankit     │
   └─────────────────┘

      HR GROUP
   ┌─────────────────┐
   │ 105 | Rohan     │
   │ 106 | Sneha     │
   └─────────────────┘
```

### Clustering Index Structure

The index stores one entry for each distinct department value.

```text
       CLUSTERING INDEX
   ┌──────────────────────┐
   │ Department | Pointer │
   ├──────────────────────┤
   │ CSE        | Block 1 │
   │ IT         | Block 2 │
   │ HR         | Block 3 │
   └──────────────────────┘
```

### How Does Searching Work?

Suppose we want all employees from IT.

```mermaid
flowchart TD
    A["Search Department = IT"] --> B["Check Clustering Index"]
    B --> C["Find IT Entry"]
    C --> D["Go to IT Data Block"]
    D --> E["Retrieve All IT Employees"]

    classDef a fill:#2563eb,color:#fff
    classDef b fill:#7c3aed,color:#fff
    classDef c fill:#d97706,color:#fff
    classDef d fill:#16a34a,color:#fff

    class A a
    class B,C b
    class D c
    class E d
```

### Characteristics

- Created on a non-unique ordering field.
- Records with the same field value are stored together.
- Usually contains one index entry per distinct value.
- Traditionally implemented as a sparse index.

**Real-life example:** A college keeps all CSE student files together, all IT files together, and all Mechanical files together. A department-wise directory points to each group.

---

## 3.3 🟠 Secondary Index

A Secondary Index is created on a field that does not determine the physical ordering of the data file.

It provides an additional way to search records.

### Example

Suppose our student table is physically sorted by Roll_No.

| Roll_No | Name | City |
|---|---|---|
| 101 | Aman | Delhi |
| 102 | Rahul | Cuttack |
| 103 | Priya | Delhi |
| 104 | Ankit | Rairangpur |
| 105 | Rohan | Cuttack |

Now suppose we frequently search students by City.

But the table is not physically arranged according to City.

We can create a Secondary Index on City.

### Secondary Index Structure

```text
         SECONDARY INDEX
     ┌──────────────────────┐
     │ City       | Pointer │
     ├──────────────────────┤
     │ Cuttack    | 102,105 │
     │ Delhi      | 101,103 │
     │ Rairangpur | 104     │
     └──────────────────────┘
```

Here, duplicate city values are handled by maintaining a list or bucket of record pointers.

### How Does Searching Work?

Suppose we want all students from Delhi.

```mermaid
flowchart TD
    A["Search City = Delhi"] --> B["Check Secondary Index"]
    B --> C["Find Delhi Entry"]
    C --> D["Get Record Pointers"]
    D --> E["Go to Records 101 and 103"]
    E --> F["Return Matching Students"]

    classDef a fill:#2563eb,color:#fff
    classDef b fill:#7c3aed,color:#fff
    classDef c fill:#d97706,color:#fff
    classDef d fill:#16a34a,color:#fff

    class A a
    class B,C b
    class D,E c
    class F d
```

### Characteristics

- Created on a non-ordering field.
- Provides an additional search path.
- Can be created on unique or non-unique attributes.
- Traditionally, secondary indexes are generally dense.
- Duplicate values may point to multiple records.

**Real-life example:** A school record room stores files by roll number but also maintains a separate city-wise directory to find students from a particular city.

---

# 4. 📊 Difference Between Primary, Clustering and Secondary Index

| Feature | Primary Index | Clustering Index | Secondary Index |
|---|---|---|---|
| Created on | Primary ordering key | Non-unique ordering field | Non-ordering field |
| Unique values | Yes | No | May be unique or non-unique |
| Physical ordering | Based on key | Based on field | Not based on index field |
| Traditional index type | Sparse | Sparse | Usually dense |
| Main purpose | Find records by primary key | Find groups of records | Additional search method |

**Remember:**

- Primary = unique ordering key.
- Clustering = non-unique ordering field.
- Secondary = additional index on a non-ordering field.

---

# 5. ⚡ Dense Indexing and Sparse Indexing

Dense and Sparse describe how many entries an index contains.

They are different from Primary, Clustering and Secondary classifications.

## 5.1 🔵 Dense Index

A Dense Index contains an index entry for every search-key value or every record, depending on the implementation.

For a unique key, each entry can point directly to its record.

### Example

Data File:

```text
101 → Aman
102 → Rahul
103 → Priya
104 → Ankit
```

Dense Index:

```text
┌───────────────┐
│ Key | Pointer │
├───────────────┤
│ 101 | Record1 │
│ 102 | Record2 │
│ 103 | Record3 │
│ 104 | Record4 │
└───────────────┘
```

Every record has a corresponding index entry.

### Advantages

- Faster direct access.
- Searching requires fewer data-file checks.
- Useful when frequent searches are performed.

### Disadvantages

- Requires more storage.
- More index entries must be maintained.
- Insertions and deletions may require index updates.

---

## 5.2 🟢 Sparse Index

A Sparse Index contains entries for only some search-key values.

In a common block-based implementation, it stores one entry for each data block, usually pointing to the first key in that block.

### Example

Data File:

```text
BLOCK 1
101 → Aman
102 → Rahul
103 → Priya

BLOCK 2
104 → Ankit
105 → Rohan
106 → Sneha

BLOCK 3
107 → Karan
108 → Neha
109 → Ravi
```

Sparse Index:

```text
┌───────────────┐
│ Key | Pointer │
├───────────────┤
│ 101 | Block 1 │
│ 104 | Block 2 │
│ 107 | Block 3 │
└───────────────┘
```

Notice that the index does not contain every record.

### How Does Searching Work?

Suppose we want Roll_No = 105.

1. Search the sparse index.
2. Find the largest starting key smaller than or equal to 105.
3. That key is 104.
4. Go to Block 2.
5. Search inside Block 2 and find 105.

### Advantages

- Requires less storage.
- Smaller index size.
- Fewer index entries to maintain.

### Disadvantages

- May require searching within a data block.
- Data file generally needs to be ordered on the search key.

### Dense vs Sparse

```mermaid
flowchart TD
    A["Indexing Density"] --> B["Dense Index"]
    A --> C["Sparse Index"]

    B --> D["Entry for Every Record / Key"]
    C --> E["Entries for Selected Keys"]

    D --> F["More Storage"]
    E --> G["Less Storage"]

    classDef root fill:#7c3aed,color:#fff
    classDef dense fill:#2563eb,color:#fff
    classDef sparse fill:#0891b2,color:#fff
    classDef result fill:#16a34a,color:#fff

    class A root
    class B,D dense
    class C,E sparse
    class F,G result
```

---

# 6. 🏢 Multilevel Indexing

What happens when the index itself becomes very large?

Suppose a database contains millions of records. Even the index may contain thousands of entries.

Searching the entire index would also take time.

**Solution: Multilevel Indexing.**

Multilevel indexing means creating an index on another index.

### Level 1 — Data Blocks

```text
DATA BLOCKS

 B1       B2       B3       B4
101-110  111-120  121-130  131-140
```

### Level 2 — First-Level Index

```text
INDEX LEVEL 1

101 → B1
111 → B2
121 → B3
131 → B4
```

### Level 3 — Second-Level Index

```text
INDEX LEVEL 2

101 → Index Block 1
121 → Index Block 2
```

### Complete Structure

```mermaid
flowchart TD
    A["TOP LEVEL INDEX"] --> B["Index Block 1"]
    A --> C["Index Block 2"]

    B --> D["101 → B1"]
    B --> E["111 → B2"]

    C --> F["121 → B3"]
    C --> G["131 → B4"]

    D --> H["Data Block 1"]
    E --> I["Data Block 2"]
    F --> J["Data Block 3"]
    G --> K["Data Block 4"]

    classDef top fill:#7c3aed,color:#fff
    classDef mid fill:#2563eb,color:#fff
    classDef low fill:#0891b2,color:#fff
    classDef data fill:#16a34a,color:#fff

    class A top
    class B,C mid
    class D,E,F,G low
    class H,I,J,K data
```

### Advantages

- Reduces the number of index blocks to access.
- Makes searching more efficient for large files.
- Helps organise very large indexes.

**Real-life example:** A library has a main catalogue that points to smaller catalogues, which then point to the exact bookshelf.

---

# 7. 🌳 B-Tree Indexing

A B-Tree is a self-balancing tree data structure used for efficient searching, insertion and deletion.

It stores keys in sorted order and allows searching through multiple levels.

### Basic Structure

```text
                 [50]
                /    \
          [20,30]    [70,90]
          /  |  \     /  |  \
         ... ... ... ... ... ...
```

A B-Tree node can contain:

- Multiple keys.
- Multiple child pointers.
- Record references in internal and/or leaf nodes, depending on the implementation.

### Searching in a B-Tree

Suppose we want to search for 70.

```mermaid
flowchart TD
    A["Start at Root: 50"] --> B{"Is 70 < 50?"}
    B -->|No| C["Move to Right Child"]
    C --> D["Search Child Node"]
    D --> E["Find 70"]

    classDef root fill:#7c3aed,color:#fff
    classDef decision fill:#d97706,color:#fff
    classDef result fill:#16a34a,color:#fff

    class A root
    class B,C,D decision
    class E result
```

### Properties

- Self-balancing tree.
- Keys remain sorted.
- Each node can contain multiple keys.
- Searching, insertion and deletion are efficient.
- The tree remains balanced as data changes.

---

# 8. 🌲 B+ Tree Indexing

B+ Tree is a variation of B-Tree and is widely used for database indexing.

The biggest difference is:

**In a B+ Tree, actual record pointers are stored at the leaf level, while internal nodes guide the search.**

### Structure

```text
                    [30 | 60]
                   /    |    \
                  /     |     \
             [10,20] [30,40,50] [60,70,80]
                ↔         ↔          ↔
              LEAF      LEAF       LEAF
```

Internal nodes contain separator keys and child pointers.

Leaf nodes contain keys and record pointers. Leaf nodes are also linked with each other.

### Visual Structure

```mermaid
flowchart TD
    A["ROOT NODE<br/>30 | 60"] --> B["Internal Node"]
    A --> C["Internal Node"]

    B --> D["Leaf: 10, 20"]
    B --> E["Leaf: 30, 40, 50"]

    C --> F["Leaf: 60, 70, 80"]

    D <--> E
    E <--> F

    classDef root fill:#7c3aed,color:#fff
    classDef internal fill:#2563eb,color:#fff
    classDef leaf fill:#16a34a,color:#fff

    class A root
    class B,C internal
    class D,E,F leaf
```

### Why Are Leaf Nodes Linked?

Suppose we want all records between 30 and 70.

Instead of repeatedly returning to the root, DBMS can:

1. Search for 30.
2. Reach the appropriate leaf node.
3. Follow the leaf-level links.
4. Continue until reaching 70.

This makes range queries efficient.

### B-Tree vs B+ Tree

| Feature | B-Tree | B+ Tree |
|---|---|---|
| Record references | May be in internal and leaf nodes | Stored at leaf level |
| Internal nodes | Can store data references | Store separator keys and child pointers |
| Leaf nodes | Not necessarily linked | Usually linked |
| Range queries | Supported | Particularly efficient |
| Database use | Less common in many DBMS indexing implementations | Widely used |

---

# 9. #️⃣ Hash Indexing

Hash Indexing uses a hash function to calculate where a particular key should be stored.

It is especially useful for equality searches.

### What Is a Hash Function?

A hash function takes a search key and generates a bucket number.

Example:

```text
Hash Function:

h(key) = key % 10
```

Suppose the key is 102.

```text
h(102) = 102 % 10
       = 2
```

Therefore, the record is placed in Bucket 2.

### Hash Index Structure

```text
        HASH FUNCTION
          h(key)
             |
             ▼
      ┌─────────────┐
      │ Bucket 0    │
      │ Bucket 1    │
      │ Bucket 2    │ ← Key 102
      │ Bucket 3    │
      │ Bucket 4    │
      └─────────────┘
```

### Searching Process

```mermaid
flowchart TD
    A["Search Key = 102"] --> B["Apply Hash Function"]
    B --> C["h(102) = 2"]
    C --> D["Go to Bucket 2"]
    D --> E["Find Record"]

    classDef a fill:#2563eb,color:#fff
    classDef b fill:#7c3aed,color:#fff
    classDef c fill:#d97706,color:#fff
    classDef d fill:#16a34a,color:#fff

    class A a
    class B,C b
    class D c
    class E d
```

### What Is Collision?

A collision occurs when two different keys produce the same bucket number.

Example:

```text
h(102) = 2

h(112) = 2

h(122) = 2
```

All three keys map to Bucket 2.

This is called a collision.

DBMS uses collision-handling techniques such as overflow buckets or chaining, depending on the hash-index implementation.

### Advantages

- Very fast equality searches on average.
- Does not require sorted data.
- Useful for exact-match queries.

### Disadvantages

- Not suitable for range searches.
- Collisions need to be handled.
- Performance can decrease if buckets become overloaded.

**Important:** Hash indexing is useful for queries like:

```sql
SELECT * FROM Student
WHERE Roll_No = 102;
```

But it is not suitable for queries like:

```sql
SELECT * FROM Student
WHERE Roll_No BETWEEN 100 AND 200;
```

---

# 10. ⚖️ Ordered Index vs Hash Index

| Feature | Ordered Index | Hash Index |
|---|---|---|
| Organisation | Sorted keys | Hash buckets |
| Equality search | Efficient | Very efficient on average |
| Range search | Efficient | Not suitable |
| Sorting | Supports ordered traversal | Does not maintain key order |
| Main use | Equality and range queries | Equality queries |

---

# 11. 💰 Advantages and Disadvantages of Indexing

### Advantages

1. Faster data retrieval.
2. Reduces unnecessary data-block access.
3. Helps in searching and sorting.
4. Improves performance of suitable queries.
5. Useful for large databases.

### Disadvantages

1. Requires additional storage.
2. Insertions may require index updates.
3. Deletions may require index maintenance.
4. Updates to indexed columns can be more expensive.
5. Too many indexes can slow down data modification.

---

# 12. 🧠 Quick Revision Map

```mermaid
flowchart TD
    A["INDEXING IN DBMS"] --> B["Index Types"]
    A --> C["Index Density"]
    A --> D["Advanced Indexing"]

    B --> E["Primary"]
    B --> F["Clustering"]
    B --> G["Secondary"]

    C --> H["Dense"]
    C --> I["Sparse"]

    D --> J["Multilevel"]
    D --> K["B-Tree"]
    D --> L["B+ Tree"]
    D --> M["Hash Indexing"]

    classDef root fill:#7c3aed,color:#fff
    classDef group fill:#2563eb,color:#fff
    classDef item fill:#16a34a,color:#fff

    class A root
    class B,C,D group
    class E,F,G,H,I,J,K,L,M item
```

## 🎯 Remember These Key Points

| Concept | Remember |
|---|---|
| Indexing | Faster searching |
| Primary Index | Unique ordering key |
| Clustering Index | Non-unique ordering field |
| Secondary Index | Additional index on non-ordering field |
| Dense Index | Entry for every record/key |
| Sparse Index | Entries for selected keys |
| Multilevel Index | Index on another index |
| B-Tree | Balanced multiway search tree |
| B+ Tree | Record pointers at leaf level |
| Hash Index | Hash function maps keys to buckets |
| Collision | Different keys map to same bucket |

---

> **Final Concept:** Indexing is like a book's index. Instead of reading every page to find a topic, you use the index to reach the required page directly. DBMS uses the same idea to locate records efficiently.
