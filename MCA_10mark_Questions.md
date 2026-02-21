# MCA Database Management Systems
## 10-Mark Examination Questions with Diagrams

---

## SECTION 1: NORMALIZATION & FUNCTIONAL DEPENDENCIES

### Q1: Explain Functional Dependencies and Normal Forms (10 marks)

**Question:**
"Discuss functional dependencies and their role in database normalization. Explain the difference between 1NF, 2NF, and 3NF with suitable examples."

**Answer:**

**Functional Dependencies (FDs):**
A functional dependency X → Y means that if two tuples have the same value for attribute(s) X, they must have the same value for attribute(s) Y. In other words, X functionally determines Y.

**Example:** In Employee relation:
- EmpID → EmpName (Employee ID determines Employee Name)
- EmpID → DeptID (Employee ID determines Department ID)

**Normal Forms:**

**1NF (First Normal Form):**
- All attributes must contain only atomic (indivisible) values
- No repeating groups allowed

Example of violation:
```
EMPLOYEE Table (VIOLATED)
| EmpID | Name      | PhoneNumbers          |
|-------|-----------|----------------------|
| 101   | John      | 9876543210, 9123456789|
| 102   | Sarah     | 7654321098            |
```

Corrected (1NF):
```
EMPLOYEE Table (1NF - CORRECTED)
| EmpID | Name  | PhoneNumber |
|-------|-------|-------------|
| 101   | John  | 9876543210  |
| 101   | John  | 9123456789  |
| 102   | Sarah | 7654321098  |
```

**2NF (Second Normal Form):**
- Must be in 1NF
- All non-key attributes must have full functional dependency on the primary key
- No partial dependencies allowed

Example of violation:
```
STUDENT_COURSE Table (VIOLATED 2NF)
| StudentID | CourseID | StudentName | CourseTitle |
|-----------|----------|-------------|-------------|
| S001      | C101     | John        | Database    |
| S002      | C102     | Sarah       | Networks    |

Problems:
- StudentID → StudentName (partial dependency)
- CourseID → CourseTitle (partial dependency)
```

Corrected (2NF):
```
STUDENT Table
| StudentID | StudentName |
|-----------|-------------|
| S001      | John        |
| S002      | Sarah       |

COURSE Table
| CourseID | CourseTitle |
|----------|-------------|
| C101     | Database    |
| C102     | Networks    |

ENROLLMENT Table
| StudentID | CourseID |
|-----------|----------|
| S001      | C101     |
| S002      | C102     |
```

**3NF (Third Normal Form):**
- Must be in 2NF
- No non-key attribute should depend on another non-key attribute
- No transitive dependencies allowed

Example of violation:
```
STUDENT_DEPT Table (VIOLATED 3NF)
| StudentID | StudentName | DeptID | DeptName |
|-----------|-------------|--------|----------|
| S001      | John        | D10    | CSE      |
| S002      | Sarah       | D20    | ECE      |

Problem: DeptName depends on DeptID (transitive dependency)
StudentID → DeptID → DeptName
```

Corrected (3NF):
```
STUDENT Table
| StudentID | StudentName | DeptID |
|-----------|-------------|--------|
| S001      | John        | D10    |
| S002      | Sarah       | D20    |

DEPARTMENT Table
| DeptID | DeptName |
|--------|----------|
| D10    | CSE      |
| D20    | ECE      |
```

---

### Q2: Update Anomalies and Normalization (10 marks)

**Question:**
"Explain insertion, deletion, and modification anomalies with examples. How does normalization eliminate these anomalies?"

**Answer:**

**Update Anomalies:**

**1. Insertion Anomaly:**
Problem: Cannot insert a record without having all required attributes.

Example:
```
EMP_PROJ Table (UNNORMALIZED)
| EmpID | EmpName | ProjID | ProjName       | Hours |
|-------|---------|--------|----------------|-------|
| E001  | John    | P100   | Billing System | 40    |
| E002  | Sarah   | P101   | CRM System     | 35    |
| E003  | Mike    | P100   | Billing System | 38    |

PROBLEM: Cannot add a new employee without assigning a project
Cannot add a new project without assigning an employee
```

**2. Deletion Anomaly:**
Problem: Deleting a record causes loss of unrelated information.

```
If we delete: (E003, Mike, P100, Billing System, 38)
We lose information that P100 project exists!
```

**3. Modification Anomaly:**
Problem: Same information stored multiple times; updating it everywhere is inefficient.

```
Updating "Billing System" to "Billing & Accounting":
- Must update for E001, E003, and any other employees on P100
- Risk of inconsistency if any update is missed
```

**How Normalization Eliminates Anomalies:**

```
Normalized Structure:

EMPLOYEE Table
| EmpID | EmpName |
|-------|---------|
| E001  | John    |
| E002  | Sarah   |
| E003  | Mike    |

PROJECT Table
| ProjID | ProjName        |
|--------|-----------------|
| P100   | Billing System  |
| P101   | CRM System      |

ASSIGNMENT Table
| EmpID | ProjID | Hours |
|-------|--------|-------|
| E001  | P100   | 40    |
| E002  | P101   | 35    |
| E003  | P100   | 38    |

BENEFITS:
✓ Insertion: Can add new employee or project independently
✓ Deletion: Deleting employee doesn't affect project information
✓ Modification: Updating project name only in PROJECT table
```

---

## SECTION 2: PHYSICAL DATABASE DESIGN

### Q3: Physical Database Design Process (10 marks)

**Question:**
"Describe the physical database design process. What are the key steps involved and how do they differ from logical design?"

**Answer:**

**Logical Design vs Physical Design:**

```
┌─────────────────────┐
│   Logical Design     │
│   (WHAT to store)   │
│                     │
│ • Entity-Relation   │
│   Diagrams          │
│ • Normalized        │
│   Relations         │
│ • Constraints       │
└──────────┬──────────┘
           │ Input to Physical Design
           ▼
┌─────────────────────┐
│  Physical Design    │
│   (HOW to store)    │
│                     │
│ • File Organization │
│ • Indexing Strategy │
│ • Data Partitioning │
│ • Denormalization   │
│ • Storage Planning  │
└─────────────────────┘
```

**Key Steps in Physical Database Design:**

**Step 1: Translate Logical Model**
```
Logical Schema          →    Physical Implementation
────────────────────        ────────────────────────
Entity EMPLOYEE        →    CREATE TABLE EMPLOYEE (
  - EmpID (PK)              EmpID INT PRIMARY KEY,
  - Name                    Name VARCHAR(50),
  - Salary                  Salary DECIMAL(10,2)
  - DeptID (FK)        )
                       
Attributes            →    Column definitions with:
                            - Data types (INT, VARCHAR)
                            - Constraints (NOT NULL, UNIQUE)
                            - Default values
```

**Step 2: Analyze Workload and Transactions**
```
Frequency Analysis:
┌─────────────────────┬──────────┐
| Operation           | Frequency|
├─────────────────────┼──────────┤
| Get employee by ID  | 100/sec  | ← Frequent (needs index)
| List all employees  | 5/sec    | ← Less frequent
| Update salary       | 10/sec   | ← Moderate
| Delete employee     | 1/sec    | ← Rare
└─────────────────────┴──────────┘
```

**Step 3: Choose File Organizations**

```
File Organization Options:

┌─────────────┐
│  HEAP FILE  │ No specific order, append new records at end
│  (Unordered)│ Best for: Bulk inserts
└─────────────┘

┌──────────────┐
│ SEQUENTIAL  │ Records sorted by key value
│   (Ordered) │ Best for: Range queries, sorting
└──────────────┘

┌──────────────┐
│   INDEXED   │ Uses index structures (B-tree)
│  SEQUENTIAL │ Best for: Random access, frequent searches
└──────────────┘

┌─────────────┐
│    HASH     │ Hash function determines location
│  ORGANIZED  │ Best for: Exact match queries
└─────────────┘
```

**Step 4: Design Indexing Strategies**

```
Index Design Considerations:

Index on EmpID
───────────────
  Employee records
  ┌─────────────┐
  │ EmpID│Name  │
  ├─────────────┤
  │ 101 │ John  │
  │ 102 │ Sarah │
  │ 103 │ Mike  │
  └─────────────┘

Index Structure (B-tree):
     [102]
     /   \
   [101] [103]
   │      │
   ▼      ▼
  E101   E103
  │      │
  ▼      ▼
 John   Mike

Fast lookup: O(log n) instead of O(n)
```

**Step 5: Consider Denormalization**
```
Normalized (3NF)
┌─────────────┐      ┌──────────────┐
│  EMPLOYEE   │      │  DEPARTMENT  │
├─────────────┤      ├──────────────┤
│ EmpID (PK)  │──┐   │ DeptID (PK)  │
│ Name        │  └──>│ DeptName     │
│ DeptID (FK) │      │ Location     │
└─────────────┘      └──────────────┘

Challenge: Every employee lookup requires JOIN
Solution: Denormalize for frequently accessed data

Denormalized (Performance optimized)
┌────────────────────────────────┐
│        EMPLOYEE_VIEW           │
├────────────────────────────────┤
│ EmpID │ Name  │ DeptID │ DeptName│
│ 101   │ John  │ D10    │ CSE     │
├────────────────────────────────┤
│ 102   │ Sarah │ D20    │ ECE     │
└────────────────────────────────┘

Advantage: No JOIN needed for employee queries
Disadvantage: Redundant storage, update complexity
```

**Step 6: Estimate Storage Requirements**
```
Storage Calculation:

EMPLOYEE Table:
  EmpID:    4 bytes (INT)
  Name:     50 bytes (VARCHAR)
  Salary:   8 bytes (DECIMAL)
  DeptID:   4 bytes (INT)
  ──────────────────────
  Per Row:  66 bytes

Expected Rows: 10,000 employees
Base Table Size: 10,000 × 66 = 660 KB

Indexes (assume 3 indexes):
  Index size ≈ 30% of table size = 198 KB

Total Space: 660 + 198 = 858 KB
Future Growth (50%): 858 × 1.5 = 1.3 MB
```

**Step 7: Implement Partitioning**
```
Horizontal Partitioning (by rows):
┌─────────────────────────┐
│ EMPLOYEE_2023 (2023)    │ Records from 2023
├─────────────────────────┤
│ EMPLOYEE_2024 (2024)    │ Records from 2024
├─────────────────────────┤
│ EMPLOYEE_2025 (2025)    │ Records from 2025
└─────────────────────────┘

Benefits: Smaller tables, faster queries on specific years

Vertical Partitioning (by columns):
┌──────────────────┐  ┌──────────────────┐
│ EMPLOYEE_BASIC   │  │ EMPLOYEE_SALARY  │
├──────────────────┤  ├──────────────────┤
│ EmpID            │  │ EmpID            │
│ Name             │  │ Salary           │
│ DeptID           │  │ BonusDetails     │
└──────────────────┘  └──────────────────┘

Benefits: Store sensitive data separately, improve security
```

---

### Q4: Factors Affecting Physical Database Design (10 marks)

**Question:**
"Discuss the factors that influence physical database design decisions. How do these factors impact indexing and partitioning strategies?"

**Answer:**

**Key Factors and Their Impact:**

```
┌────────────────────────────────────────────┐
│  FACTORS AFFECTING PHYSICAL DESIGN         │
├────────────────────────────────────────────┤
│                                            │
│  1. Query and Transaction Patterns    │
│  2. Data Volume and Growth            │
│  3. Performance Requirements          │
│  4. Hardware Capabilities             │
│  5. Security and Integrity Needs      │
│  6. Backup and Recovery Requirements  │
│  7. DBMS Capabilities                 │
│                                            │
└────────────────────────────────────────────┘
```

**Factor 1: Query and Transaction Patterns**

```
Analysis Example:

QUERY FREQUENCY ANALYSIS:

Query 1: SELECT * FROM Employee WHERE DeptID = ?
  Frequency: 1000 times/hour
  Recommendation: CREATE INDEX on DeptID ✓

Query 2: SELECT * FROM Employee WHERE Name LIKE 'A%'
  Frequency: 50 times/hour
  Recommendation: CREATE INDEX on Name (maybe)

Query 3: SELECT * FROM Employee
  Frequency: 2 times/day
  Recommendation: Full table scan (no need for index)

Query 4: UPDATE Employee SET Salary = ? WHERE EmpID = ?
  Frequency: 100 times/hour
  Recommendation: Cluster on EmpID for fast updates
  Warning: Many indexes slow down updates

Indexing Strategy Decision:
┌──────────────────────────────────┐
│ Frequent Query Patterns          │
├──────────────────────────────────┤
│ High Read / Low Write → More IDX │
│ High Write / Low Read → Fewer IDX│
│ Mixed Workload     → Selective   │
└──────────────────────────────────┘
```

**Factor 2: Data Volume and Growth**

```
Current vs Future Data Volume:

Current State:
  • EMPLOYEE: 500 rows
  • ORDERS: 10,000 rows
  • TRANSACTIONS: 100,000 rows

Projected (5 years):
  • EMPLOYEE: 5,000 rows (10× growth)
  • ORDERS: 1,000,000 rows (100× growth)
  • TRANSACTIONS: 100,000,000 rows (1000× growth)

Impact on Design:

Small Table (EMPLOYEE, ~5KB)
└─> No partitioning needed
    └─> Sequential scan acceptable

Medium Table (ORDERS, ~50MB)
└─> May need indexes
    └─> Consider denormalization for fast access

Large Table (TRANSACTIONS, ~500GB)
└─> MUST partition (horizontal)
    └─> Partitioning by date range:
        ├─ TRANS_2020
        ├─ TRANS_2021
        ├─ TRANS_2022
        └─ TRANS_2023
    └─> Improves query performance
    └─> Simplifies backup/recovery
```

**Factor 3: Performance Requirements**

```
Response Time Constraints:

Online Transaction Processing (OLTP)
  Required Response Time: < 1 second
  Example: ATM withdrawal, Flight booking
  Strategy:
    ✓ Many indexes for fast retrieval
    ✓ Clustering for range queries
    ✓ Minimal denormalization
    ✓ Transaction logs for recovery

Data Warehouse (OLAP)
  Required Response Time: < 10 seconds
  Example: Sales analysis, Trend reports
  Strategy:
    ✓ Selective indexing
    ✓ Aggressive denormalization
    ✓ Aggregated tables (materialized views)
    ✓ Columnar storage
    ✓ Compression

Performance vs Resource Trade-off:

Fast Queries                    Slow Queries
      ▲                              ▲
      │                              │
  Many                           Few
 Indexes    ┌──────────────────┐   Indexes
      │     │ Balanced         │     │
      │     │ Approach         │     │
      │     └──────────────────┘     │
      │                              │
      └──────────────────────────────┘
     Low Disk Space            High Disk Space
```

**Factor 4: Hardware Capabilities**

```
Hardware Resource Availability:

Scenario A: Limited Hardware (Startup)
┌──────────────────────────────────┐
│ • RAM: 8 GB                      │
│ • CPU: 4 cores @ 2.4 GHz         │
│ • Disk: 500 GB HDD               │
└──────────────────────────────────┘
Design Approach:
  → Minimal indexing
  → Tight denormalization
  → Compression enabled
  → No replication

Scenario B: Enterprise Hardware
┌──────────────────────────────────┐
│ • RAM: 256 GB                    │
│ • CPU: 32 cores @ 3.5 GHz        │
│ • Disk: 10 TB SSD + 50 TB HDD    │
│ • Network: 10 Gbps               │
└──────────────────────────────────┘
Design Approach:
  → Generous indexing
  → More denormalization possible
  → In-memory caching (Redis)
  → Master-slave replication
  → Sharding across servers

Storage Type Impact:
  HDD (Hard Disk Drive)
    - Sequential access: 100 MB/s
    - Random access: 5 MB/s
    → Favor sequential scans, clustering
  
  SSD (Solid State Drive)
    - Sequential access: 500 MB/s
    - Random access: 400 MB/s
    → Random access is practical, more indexes OK
```

**Factor 5: Security and Integrity**

```
Security Requirements Impact:

Sensitive Data (Salaries, SSN, Credit Cards)
┌─────────────────────────────────┐
│ Design Decisions:                │
│                                 │
│ ✓ Vertical partitioning         │
│   (Salary in separate table)     │
│                                 │
│ ✓ Encryption at rest            │
│   (Increases storage needs)      │
│                                 │
│ ✓ Audit logging                 │
│   (Extra table for tracking)     │
│                                 │
│ ✓ Role-based access views       │
│   (Multiple views on same table) │
│                                 │
│ ✗ Denormalization (reduces      │
│   copies of sensitive data)      │
└─────────────────────────────────┘

EMPLOYEE Table (Public)
| EmpID | Name    | DeptID |
|-------|---------|--------|
| 101   | John    | D10    |

EMPLOYEE_SALARY Table (Restricted)
| EmpID | Salary  |
|-------|---------|
| 101   | 100000  |
```

**Factor 6: Backup and Recovery Requirements**

```
Recovery Objectives Impact Design:

Recovery Time Objective (RTO): 4 hours
Recovery Point Objective (RPO): 1 hour

Strategy A: Full Backup
┌─────────────────────────────────┐
│ Daily full backup (2 AM)         │
│ Size: 500 GB → 500 GB on disk    │
│ Recovery time: 4+ hours          │
│ Data loss: Up to 24 hours        │
└─────────────────────────────────┘

Strategy B: Incremental + Transaction Log
┌─────────────────────────────────┐
│ Weekly full backup               │
│ Daily incremental (30 GB)        │
│ Hourly transaction log backup    │
│ Total disk: 500 + (7×30) = 710GB │
│ Recovery time: 1-2 hours         │
│ Data loss: < 1 hour              │
└─────────────────────────────────┘

Design Impact:
  • Table partitioning by date
  • Archive old data separately
  • Distributed storage (RAID)
  • Multiple copies across locations
```

**Factor 7: DBMS Capabilities**

```
Different DBMS Features:

Oracle Database
  ✓ Advanced partitioning (range, hash, list)
  ✓ Materialized views for denormalization
  ✓ Complex indexing (bitmap, function-based)
  ✓ Real Application Clusters
  Design: Aggressive optimization possible

MySQL
  ✓ Basic partitioning (recent versions)
  ✓ Limited indexing strategies
  ✗ No built-in replication (in older versions)
  Design: Conservative approach needed

PostgreSQL
  ✓ Table inheritance for partitioning
  ✓ GiST, GIN, BRIN indexes
  ✓ Logical replication
  Design: Good balance of features

NoSQL (MongoDB)
  ✓ Document storage (denormalized by default)
  ✓ Sharding built-in
  ✗ No JOINs
  Design: Completely different approach
```

**Comprehensive Decision Framework:**

```
PHYSICAL DESIGN DECISION TREE:

START: Analyze Requirements
│
├─ Is data volume > 1GB?
│  YES → Consider partitioning
│  NO  → Go to next check
│
├─ Are 80% of queries read-only?
│  YES → Aggressive indexing
│  NO  → Selective indexing
│
├─ Do queries mostly use JOINs?
│  YES → Denormalization may help
│  NO  → Keep normalized
│
├─ Is response time < 1 second critical?
│  YES → More indexes, clustering, SSD
│  NO  → Focus on consistency
│
├─ What is the hardware budget?
│  HIGH → Indexing, replication, SSD
│  LOW  → Partitioning, compression
│
└─ Final Design → Implement & Monitor
```

---

## SECTION 3: CODD'S RULES FOR RELATIONAL DATABASES

### Q5: Codd's 12 Rules for RDBMS (10 marks)

**Question:**
"Explain Codd's 12 rules that define what constitutes a true relational database management system. Give examples for at least 6 rules."

**Answer:**

Dr. Edgar F. Codd defined 12 rules (Rules 0-11) that a system must follow to be considered a true RDBMS. Let's examine each:

```
CODD'S RULES FOR RDBMS
──────────────────────────────────────────────

Rule 0: Foundation Rule
  └─ The system must be able to manage databases entirely through
     its relational interface

Rule 1: Information Rule
  └─ All data is represented and accessible via tables

Rule 2: Guaranteed Access Rule
  └─ Every single data element is guaranteed to be accessible

Rule 3: Systematic Treatment of NULL Values
  └─ NULL values must be supported for representing missing data

Rule 4: Dynamic Online Catalog Based on Relational Model
  └─ Database structure (schema) must be stored in relational tables

Rule 5: Comprehensive Data Sub-language Rule
  └─ Must have a language for data definition, manipulation, and
     control

Rule 6: View Updating Rule
  └─ All theoretically updatable views must be updatable through
     the system

Rule 7: High-level Insert, Update, and Delete
  └─ Must support non-row operations on data

Rule 8: Physical Data Independence
  └─ Application programs must be independent of physical storage
     structure changes

Rule 9: Logical Data Independence
  └─ Application programs must be independent of changes to the
     logical structure (schema) of data

Rule 10: Integrity Independence
  └─ Integrity constraints must be expressible in the relational
     language and stored in the catalog

Rule 11: Distribution Independence
  └─ The database language must support distributed databases

Rule 12: Non-subversion Rule
  └─ No way to bypass integrity rules using lower-level languages
```

**Detailed Explanation with Examples:**

**Rule 1: Information Rule**

```
Correct (Compliant):
┌──────────────────┐
│    STUDENT       │
├────┬─────┬──────┤
│ ID │Name │ GPA  │
├────┼─────┼──────┤
│ 1  │John │ 3.8  │
│ 2  │Sara │ 3.9  │
└────┴─────┴──────┘

All data is in table/relational format
✓ RDBMS Compliant

Incorrect (Non-compliant):
┌──────────────────┐
│    FILE SYSTEM   │
├──────────────────┤
│ student1.txt     │
│ student2.xml     │
│ student3.json    │
└──────────────────┘

Data in different formats
✗ Not truly relational
```

**Rule 2: Guaranteed Access Rule**

```
Each data element must be uniquely addressable:

CORRECT:
┌────────────────────────────┐
│ Can access: TABLE.COLUMN@ROW
├────────────────────────────┤
│ Student[1].Name            │
│ → Guaranteed to find "John"│
│                            │
│ Student[3].Email           │
│ → If exists, can access    │
│ → If not, returns NULL     │
└────────────────────────────┘

INCORRECT:
Some file systems:
  "Find student record" (ambiguous)
  Can find multiple matches without addressing

RDBMS Uses:
  SELECT Name FROM Student WHERE StudentID = 1
  └─> Uniquely addresses John's record
```

**Rule 3: Systematic Treatment of NULL Values**

```
NULL represents:
  • Missing data
  • Unknown value
  • Not applicable

Example Table:
┌──────┬────────┬──────────┬───────┐
│ ID   │ Name   │ Email    │ Phone │
├──────┼────────┼──────────┼───────┤
│ 1    │ John   │ john@... │ NULL  │ Not provided
│ 2    │ Sarah  │ NULL     │ 9876..│ Email not given
│ 3    │ Mike   │ NULL     │ NULL  │ No contact info
└──────┴────────┴──────────┴───────┘

Correct Treatment:
  • NULL ≠ Empty String ("")
  • NULL ≠ Zero (0)
  • NULL ≠ False
  • NULL IS NULL (not = NULL)

Query: SELECT * FROM Student WHERE Phone IS NULL
Result: Returns rows 2, 3

✓ RDBMS Systems handle NULL consistently
✗ Non-compliant systems have issues with NULL
```

**Rule 4: Dynamic Online Catalog**

```
Schema stored in relational tables (System Catalog):

INFORMATION_SCHEMA.TABLES
┌──────────────┬────────────┬─────────┐
│TABLE_SCHEMA  │TABLE_NAME  │ROW_COUNT│
├──────────────┼────────────┼─────────┤
│mydb          │STUDENT     │ 500     │
│mydb          │COURSE      │ 100     │
│mydb          │ENROLLMENT  │ 2000    │
└──────────────┴────────────┴─────────┘

INFORMATION_SCHEMA.COLUMNS
┌──────────┬──────────┬──────────┬──────────┐
│TABLE_NAME│COLUMN_NAME│DATA_TYPE│IS_NULLABLE
├──────────┼──────────┼──────────┼──────────┤
│STUDENT   │StudentID │INT       │NO        │
│STUDENT   │Name      │VARCHAR   │NO        │
│STUDENT   │GPA       │DECIMAL   │YES       │
└──────────┴──────────┴──────────┴──────────┘

You can query schema like regular data:
  SELECT * FROM INFORMATION_SCHEMA.COLUMNS
  WHERE TABLE_NAME = 'STUDENT'

✓ Dynamic - can be modified at runtime
✓ Stored relationally - queryable
```

**Rule 5: Comprehensive Data Sub-language**

```
SQL provides three components:

┌─────────────────────────────────────┐
│    DDL (Data Definition Language)   │
├─────────────────────────────────────┤
│ CREATE TABLE Student (              │
│   StudentID INT PRIMARY KEY,        │
│   Name VARCHAR(50),                 │
│   Email VARCHAR(100)                │
│ )                                   │
│                                     │
│ ALTER TABLE Student ADD COLUMN GPA  │
│ DROP TABLE Student                  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│    DML (Data Manipulation Language) │
├─────────────────────────────────────┤
│ SELECT * FROM Student               │
│ INSERT INTO Student VALUES (...)    │
│ UPDATE Student SET GPA = 3.8        │
│ DELETE FROM Student WHERE ID = 1    │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│    DCL (Data Control Language)      │
├─────────────────────────────────────┤
│ GRANT SELECT ON Student TO user1    │
│ REVOKE UPDATE ON Student FROM user2 │
│ CREATE ROLE admin                   │
└─────────────────────────────────────┘

✓ Single integrated language for all operations
✓ Not multiple command languages required
```

**Rule 6: View Updating Rule**

```
Views are updatable through proper constraints:

Base Tables:
┌──────────────┐
│   STUDENT    │
├──────────────┤
│ StudentID    │
│ Name         │
│ Dept         │
└──────────────┘

CREATE VIEW CSE_STUDENTS AS
  SELECT StudentID, Name FROM STUDENT
  WHERE Dept = 'CSE'

This view shows:
┌────────────┬──────┐
│StudentID   │Name  │
├────────────┼──────┤
│ 101        │ John │
│ 103        │ Mike │
└────────────┴──────┘

Updatable Operations:
✓ UPDATE CSE_STUDENTS SET Name='John Doe' WHERE StudentID=101
✓ INSERT INTO CSE_STUDENTS VALUES (105, 'Sarah')
✓ DELETE FROM CSE_STUDENTS WHERE StudentID=101

Why Important:
  Users interact with views, not base tables
  Changes must propagate correctly
```

**Rule 8: Physical Data Independence**

```
Changes in physical storage don't affect applications:

Scenario 1: Original Storage
┌─────────────────────────────────────┐
│ EMPLOYEE Table (Heap File)          │
│ Location: /var/data/employee.dat    │
│ Unordered, sequential access        │
└─────────────────────────────────────┘

Application Code:
  SELECT * FROM EMPLOYEE WHERE Dept = 'IT'

Scenario 2: Changed Physical Storage
┌─────────────────────────────────────┐
│ EMPLOYEE Table (B-tree Index)       │
│ Location: /ssd/database/employee/   │
│ Ordered by DeptID, clustered        │
│ Compression enabled                 │
└─────────────────────────────────────┘

Same Application Code:
  SELECT * FROM EMPLOYEE WHERE Dept = 'IT'
  ✓ Still works! No changes needed
  ✓ Just executes faster

Physical Independence Benefits:
  • DBA can optimize storage
  • Move data between disks
  • Add compression
  • Change indexing
  • All without touching application code
```

**Rule 9: Logical Data Independence**

```
Application code survives schema changes:

Original Schema:
┌────────────────────────┐
│   EMPLOYEE TABLE       │
├────────────────────────┤
│ EmpID (PK)             │
│ Name                   │
│ DeptID (FK)            │
└────────────────────────┘

Application Query:
  SELECT EmpID, Name FROM EMPLOYEE

Logical Change: Add new columns
┌────────────────────────┐
│   EMPLOYEE TABLE       │
├────────────────────────┤
│ EmpID (PK)             │
│ Name          [SAME]   │
│ DeptID (FK)            │
│ PhoneNumber   [NEW]    │
│ Email         [NEW]    │
└────────────────────────┘

Original Query Still Works:
  SELECT EmpID, Name FROM EMPLOYEE
  ✓ No modification needed
  ✓ Just ignores new columns

More Complex Change: Normalize a table
Before: EMP_PROJ (Emp#, Name, Proj#, ProjName)
After: Separated into EMPLOYEE and PROJECT

Using a View:
  CREATE VIEW EMP_PROJ AS
    SELECT E.EmpID, E.Name, P.ProjID, P.ProjName
    FROM EMPLOYEE E
    JOIN PROJECT P ON ...

Original Query Works Through View:
  SELECT * FROM EMP_PROJ
  ✓ Transparent to application
```

**Rule 10: Integrity Independence**

```
Constraints defined in relational language, not code:

Correct (Rule 10 Compliant):
┌──────────────────────────────────────┐
│ DDL with Constraints                 │
├──────────────────────────────────────┤
│ CREATE TABLE STUDENT (               │
│   StudentID INT PRIMARY KEY,         │
│   Name VARCHAR(50) NOT NULL,         │
│   Email VARCHAR(100) UNIQUE,         │
│   GPA DECIMAL(3,2)                   │
│     CHECK (GPA >= 0 AND GPA <= 4.0), │
│   DeptID INT REFERENCES DEPT(DeptID) │
│ )                                    │
└──────────────────────────────────────┘

Enforcement: Automatic, system-level
No insert violating these constraints

Incorrect (Non-compliant):
┌──────────────────────────────────────┐
│ Constraints in Application Code      │
├──────────────────────────────────────┤
│ Java/Python Application              │
│ if (gpa >= 0 && gpa <= 4.0)          │
│   Insert into database               │
└──────────────────────────────────────┘

Problems:
  • Multiple apps could bypass validation
  • Different validation in each app
  • Hard to maintain consistency
  • Direct database access bypasses checks
```

**Compliance Matrix:**

```
┌─────────────────────┬─────────────┬──────────────┐
│ RDBMS               │ Compliance  │ Notes        │
├─────────────────────┼─────────────┼──────────────┤
│ Oracle Database     │ Full        │ Fully compliant
│                     │             │ with all rules
├─────────────────────┼─────────────┼──────────────┤
│ PostgreSQL          │ Full        │ Open source,
│                     │             │ very compliant
├─────────────────────┼─────────────┼──────────────┤
│ MySQL               │ Partial     │ Missing some
│ (older versions)    │             │ features
├─────────────────────┼─────────────┼──────────────┤
│ SQL Server          │ Full        │ Microsoft's
│                     │             │ full RDBMS
├─────────────────────┼─────────────┼──────────────┤
│ NoSQL Databases     │ None        │ Not relational
│ (MongoDB, etc)      │             │ by design
└─────────────────────┴─────────────┴──────────────┘
```

---

## SECTION 4: ENTITY-RELATIONSHIP & EER MODELS

### Q6: Extended Entity-Relationship (EER) Model (10 marks)

**Question:**
"Explain the Extended Entity-Relationship (EER) model and its specialization/generalization concepts. Provide diagrams for inheritance hierarchies."

**Answer:**

**What is EER Model?**

The Enhanced/Extended Entity-Relationship (EER) model extends the basic ER model by adding support for specialization, generalization, and inheritance - concepts from object-oriented design.

```
Basic ER vs EER:

BASIC ER MODEL
┌──────────────────────┐
│  Entity              │
│  Relationship        │
│  Attribute           │
│  Cardinality         │
└──────────────────────┘

EXTENDED ER MODEL (EER)
┌──────────────────────┐
│  Entity              │
│  Relationship        │
│  Attribute           │
│  Cardinality         │
├──────────────────────┤
│  Specialization      │ NEW!
│  Generalization      │ NEW!
│  Inheritance         │ NEW!
│  Constraints         │ ENHANCED!
└──────────────────────┘
```

**Key Concepts of EER:**

**1. Specialization (Top-Down)**

Specialization partitions a high-level entity into lower-level entities with specific attributes.

```
VEHICLE Specialization
══════════════════════

                    ┌─────────────┐
                    │  VEHICLE    │
                    │─────────────│
                    │ VehID (PK)  │
                    │ Make        │
                    │ Model       │
                    │ Year        │
                    └─────┬───────┘
                          │
                 ┌────────┼────────┐
                 │        │        │
        ┌────────▼────┐  ┌──▼──────┐  ┌─────────▼────┐
        │     CAR     │  │   BUS   │  │   TRUCK      │
        ├─────────────┤  ├─────────┤  ├──────────────┤
        │ NumDoors    │  │Seats    │  │LoadCapacity  │
        │ Transmission│  │RouteNum │  │Axles         │
        └─────────────┘  └─────────┘  └──────────────┘

Attributes:
  • CAR inherits: VehID, Make, Model, Year
  • CAR specific: NumDoors, Transmission
  • BUS inherits: VehID, Make, Model, Year
  • BUS specific: Seats, RouteNum
```

**2. Generalization (Bottom-Up)**

Generalization combines multiple low-level entities into a high-level entity.

```
EMPLOYEE Generalization
═══════════════════════

  ┌───────────────┐    ┌──────────────┐    ┌─────────────┐
  │  SALARIEDEMPLOYEE  │ HOURLYEMPLOYEE    │ CONSULTANT  │
  ├───────────────┤    ├──────────────┤    ├─────────────┤
  │EmpID          │    │EmpID         │    │EmpID        │
  │Name           │    │Name          │    │Name         │
  │Salary         │    │HourlyRate    │    │ContractRate │
  │Benefits       │    │OvertimeRate  │    │ContractEnd  │
  └───────┬───────┘    └──────┬───────┘    └──────┬──────┘
          │                   │                   │
          └───────────────────┼───────────────────┘
                              │
                       ┌──────▼─────────┐
                       │   EMPLOYEE     │
                       ├────────────────┤
                       │ EmpID (PK)     │
                       │ Name           │
                       │ Address        │
                       │ Phone          │
                       │ HireDate       │
                       └────────────────┘

Commonality: All employee types have EmpID, Name, Address
Specificity: Different salary/rate structures
```

**3. Inheritance Hierarchy**

```
PERSON Hierarchy (Multiple Levels)
═════════════════════════════════

              ┌──────────────────┐
              │     PERSON       │
              │──────────────────│
              │ PersonID (PK)    │
              │ Name             │
              │ Address          │
              │ DateOfBirth      │
              └─────────┬────────┘
                        │
            ┌───────────┴───────────┐
            │                       │
       ┌────▼──────┐        ┌──────▼──────┐
       │  EMPLOYEE │        │   STUDENT   │
       ├───────────┤        ├─────────────┤
       │ EmpID     │        │ StudentID   │
       │ Salary    │        │ GPA         │
       │ DeptID    │        │ MajorID     │
       └────┬──────┘        └─────────────┘
            │
      ┌─────┴────────────┐
      │                  │
   ┌──▼────────┐  ┌──────▼────┐
   │ FACULTY   │  │ STAFF      │
   ├───────────┤  ├────────────┤
   │ ResearchID│  │ PositionID │
   │ Rank      │  │ Dept       │
   └───────────┘  └────────────┘

Inheritance Path Example:
  Faculty → Employee → Person
  Has all attributes from all levels
```

**4. Specialization Constraints**

```
DISJOINT vs OVERLAPPING
═══════════════════════

DISJOINT Specialization:
An entity can belong to at most ONE subtype

        ┌──────────────┐
        │   ACCOUNT    │
        │  (disjoint)  │
        └────────┬─────┘
                 │
        ┌────────┼────────┐
        │        │        │
   ┌────▼──┐ ┌──▼───┐ ┌──▼────┐
   │SAVING │ │CURRENT│ │LOAN   │
   │ACCOUNT│ │ACCOUNT│ │ACCOUNT│
   └────────┘ └───────┘ └───────┘

Account #101:
  ✓ Savings Account (ONLY)
  ✗ Cannot be both Savings and Current

        EMPLOYEE ├─→ CAR
                 ├─→ TRUCK
                 └─→ BUS
        (One vehicle type per vehicle)


OVERLAPPING Specialization:
An entity can belong to MULTIPLE subtypes

        ┌──────────────┐
        │    PERSON    │
        │(overlapping) │
        └────────┬─────┘
                 │
        ┌────────┼────────┐
        │        │        │
   ┌────▼──┐ ┌──▼───┐ ┌──▼────┐
   │STUDENT│ │EMPLOYEE│ │ALUMNUS│
   └────────┘ └───────┘ └───────┘

Person #P101:
  ✓ Student (studying)
  ✓ AND Employee (part-time job)
  ✓ AND Alumnus (graduated)
  (Multiple roles simultaneously)

        BOOK ├─→ PAPERBACK
             ├─→ HARDCOVER
             └─→ E-BOOK
        (One book can have paperback AND hardcover versions)
```

**5. TOTAL vs PARTIAL Generalization/Specialization**

```
TOTAL Specialization:
Every entity in supertype must belong to some subtype

        ┌──────────────┐
        │  VEHICLE     │ (total)
        └────────┬─────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
 ┌──▼──┐  ┌──────▼──┐  ┌──────▼──┐
 │ CAR │  │  TRUCK   │  │   BUS   │
 └─────┘  └──────────┘  └─────────┘

Every VEHICLE must be one of: CAR, TRUCK, or BUS
No unclassified vehicles allowed


PARTIAL Specialization:
Some entities in supertype may not belong to any subtype

        ┌──────────────┐
        │  EMPLOYEE    │ (partial)
        └────────┬─────┘
                 │
    ┌────────────┴────────────┐
    │                         │
 ┌──▼──────────┐    ┌────────▼──┐
 │  MANAGER    │    │   STAFF    │
 └─────────────┘    └────────────┘

Some employees might not be classified as MANAGER or STAFF
(e.g., contractors, temporary staff)
```

**Complete EER Diagram Example:**

```
UNIVERSITY SYSTEM
═════════════════

                    ┌──────────────────┐
                    │     PERSON       │
                    ├──────────────────┤
                    │ PersonID (PK)    │ ← Supertype
                    │ Name             │
                    │ Address          │
                    │ DOB              │
                    └────────┬─────────┘
                             │
                    ┌────────┴──────────┐
                    │ overlapping       │
                    │ partial           │
                    └────────┬──────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
       ┌────▼──────┐   ┌────▼──────┐   ┌────▼──────┐
       │  STUDENT  │   │ EMPLOYEE  │   │ FACULTY   │
       ├───────────┤   ├───────────┤   ├───────────┤
       │StudentID  │   │EmpID      │   │FacultyID  │
       │GPA        │   │Dept       │   │ResearchID │
       │Major      │   │Salary     │   │Rank       │
       └────┬──────┘   └───────────┘   └───────────┘
            │
            │ (disjoint, total)
        ┌───┴────────┐
        │            │
    ┌───▼──────┐ ┌──▼───────┐
    │FULLTIME  │ │ PARTTIME  │
    │STUDENT   │ │ STUDENT   │
    ├──────────┤ ├───────────┤
    │FTCredits │ │PTCredits  │
    │FTStatus  │ │JobTitle   │
    └──────────┘ └───────────┘

Legend:
  ├─→ Attribute
  ├─→ Inheritance
  (overlapping) = Can be multiple subtypes
  (partial) = Not required to be in any subtype
  (disjoint, total) = Must be one and only one
```

**Relational Schema Mapping:**

```
How to convert EER to Relational Tables:

Option 1: Single Table with Discriminator

PERSON Table:
┌──────────┬────────┬─────────┬──────────┬────────────┐
│PersonID  │Name    │Type     │StudentID │EmployeeID │
├──────────┼────────┼─────────┼──────────┼────────────┤
│P001      │John    │STUDENT  │S101      │ NULL       │
│P002      │Sarah   │EMPLOYEE │ NULL     │E201        │
│P003      │Mike    │BOTH     │S103      │E203        │
└──────────┴────────┴─────────┴──────────┴────────────┘

Pros: Single query, simple joins
Cons: Many NULLs, space waste


Option 2: Separate Tables (Class Table Inheritance)

PERSON Table:
│PersonID  │Name    │Address       │
│P001      │John    │123 Main St   │
│P002      │Sarah   │456 Oak Ave   │

STUDENT Table:
│PersonID  │StudentID │GPA   │
│P001      │S101      │3.8   │

EMPLOYEE Table:
│PersonID  │EmpID │Dept  │Salary │
│P002      │E201  │HR    │60000  │

For Mike (both): One row in PERSON, rows in both STUDENT and EMPLOYEE

Pros: No redundancy, clean design
Cons: JOINs required, complex for overlapping

Option 3: Denormalized (For overlapping)

STUDENT Table:
│StudentID │Name  │GPA │Dept  │
│S101      │John  │3.8 │CSE   │
│S103      │Mike  │3.6 │ IT   │

EMPLOYEE Table:
│EmpID │Name  │Dept  │Salary │
│E201  │Sarah │HR    │60000  │
│E203  │Mike  │CSE   │50000  │

Pros: Simple queries, handles overlapping
Cons: Data redundancy, anomalies
```

---

## SECTION 5: DATABASE TUNING

### Q7: Database Tuning Techniques (10 marks)

**Question:**
"Explain the key areas of database tuning. How do query optimization, index management, and schema design impact overall database performance?"

**Answer:**

**Database Tuning Framework:**

```
┌────────────────────────────────────────────────┐
│     DATABASE TUNING AREAS (Pillars)            │
├────────────────────────────────────────────────┤
│                                                │
│  1. Query Optimization                        │
│     ├─ Analysis (EXPLAIN plans)               │
│     └─ Rewriting (Better SQL)                 │
│                                                │
│  2. Index Management                          │
│     ├─ Creating relevant indexes              │
│     └─ Avoiding over-indexing                 │
│                                                │
│  3. Schema Design Optimization                │
│     ├─ Normalization vs Denormalization      │
│     └─ Data type selection                    │
│                                                │
│  4. Configuration & Hardware Tuning           │
│     ├─ Memory allocation                      │
│     └─ Hardware upgrades                      │
│                                                │
│  5. Monitoring & Continuous Improvement       │
│     ├─ Performance metrics                    │
│     └─ Identifying bottlenecks                │
│                                                │
└────────────────────────────────────────────────┘
```

**Area 1: Query Optimization**

```
Technique 1.1: Use EXPLAIN to Analyze Plans

SLOW Query:
SELECT * FROM ORDERS
WHERE Status = 'Pending' AND OrderDate > '2024-01-01'

EXPLAIN Output:
┌─────────────────────────────────────────────┐
│ Query Execution Plan                        │
├─────────────────────────────────────────────┤
│ Seq Scan on ORDERS (cost=0.00..45000.00)   │
│   Filter: Status = 'Pending' AND OrderDate │
│   Actual rows: 1200 out of 100000          │
│   Execution time: 850ms                    │
└─────────────────────────────────────────────┘

Issue: Full table scan on 100,000 rows!

Solution: Create indexes
  CREATE INDEX idx_orders_status ON ORDERS(Status)
  CREATE INDEX idx_orders_date ON ORDERS(OrderDate)

After Optimization:
┌─────────────────────────────────────────────┐
│ Query Execution Plan                        │
├─────────────────────────────────────────────┤
│ Index Scan using idx_orders_status          │
│   (cost=0.00..45.00)                        │
│   Filter: OrderDate > '2024-01-01'          │
│   Actual rows: 1200                         │
│   Execution time: 12ms                      │
└─────────────────────────────────────────────┘

Result: 850ms → 12ms (70× faster!)


Technique 1.2: Select Specific Columns

INEFFICIENT:
SELECT * FROM ORDERS

Transfers entire rows to application:
  OrderID, CustomerID, OrderDate, Amount,
  Status, ShippingAddress, Notes, Metadata...
  = 500 bytes per row × 100,000 rows = 50 MB

EFFICIENT:
SELECT OrderID, Amount, Status FROM ORDERS

Transfers only needed columns:
  OrderID, Amount, Status
  = 20 bytes per row × 100,000 rows = 2 MB

Benefit: 25× less data transfer


Technique 1.3: Optimize JOINs

INEFFICIENT (Multiple tables joined incorrectly):
SELECT E.Name, D.DeptName, P.ProjectName
FROM EMPLOYEE E
LEFT OUTER JOIN DEPARTMENT D ON E.DeptID = D.DeptID
CROSS JOIN PROJECT P
LEFT OUTER JOIN ASSIGNMENT A ON E.EmpID = A.EmpID

╔════════════════════════════════════════╗
║ Multiple unnecessary JOINs             ║
║ CROSS JOIN creates cartesian product  ║
║ LEFT JOINs can't use hash join         ║
╚════════════════════════════════════════╝

EFFICIENT:
SELECT E.Name, D.DeptName, P.ProjectName
FROM EMPLOYEE E
INNER JOIN DEPARTMENT D ON E.DeptID = D.DeptID
INNER JOIN ASSIGNMENT A ON E.EmpID = A.EmpID
INNER JOIN PROJECT P ON A.ProjID = P.ProjID

Benefits:
  ✓ INNER JOIN eliminates unmatched rows early
  ✓ Can use hash join (very fast)
  ✓ Filters data at each stage


Technique 1.4: Avoid Functions in WHERE

SLOW (Functions prevent index usage):
SELECT * FROM ORDERS WHERE YEAR(OrderDate) = 2024

The YEAR() function is applied to EVERY row
  • Cannot use index on OrderDate
  • Full table scan required

FAST (Range condition):
SELECT * FROM ORDERS
WHERE OrderDate >= '2024-01-01'
  AND OrderDate < '2025-01-01'

  • Can use index on OrderDate
  • Index efficiently filters the range


Technique 1.5: Use UNION ALL over UNION

UNION (Inefficient):
SELECT Name FROM EMPLOYEE WHERE Dept = 'IT'
UNION
SELECT Name FROM EMPLOYEE WHERE Dept = 'HR'

Processing:
  1. Execute first query → 50 rows
  2. Execute second query → 30 rows
  3. Combine results → 80 rows
  4. SORT to remove duplicates → 80 rows
  5. Return final result

Sort operation: O(n log n) = overhead!

UNION ALL (Efficient):
SELECT Name FROM EMPLOYEE WHERE Dept = 'IT'
UNION ALL
SELECT Name FROM EMPLOYEE WHERE Dept = 'HR'

Processing:
  1. Execute first query → 50 rows
  2. Execute second query → 30 rows
  3. Combine results → 80 rows
  4. Return final result (NO SORT!)

Result: Faster, especially for large datasets
```

**Area 2: Index Management**

```
Strategy 1: Create Relevant Indexes

Index Candidates:
  ✓ Primary Key columns (automatic)
  ✓ Foreign Key columns (for JOINs)
  ✓ WHERE clause columns (filtering)
  ✓ ORDER BY columns (sorting)
  ✓ JOIN condition columns
  ✗ Rarely queried columns

Example:
CREATE INDEX idx_cust_country ON CUSTOMER(Country);
CREATE INDEX idx_orders_date ON ORDERS(OrderDate);
CREATE INDEX idx_emp_dept ON EMPLOYEE(DepartmentID);

With Indexes:
┌────────────────────────────────────────┐
│ Query: WHERE Country = 'India'         │
│ Without index: Scan all 1M rows        │
│ With index: Direct lookup 50k rows     │
│ Performance improvement: 20×           │
└────────────────────────────────────────┘


Strategy 2: Composite Indexes

Multi-column queries benefit from composite indexes:

QUERY:
SELECT * FROM ORDERS
WHERE CustomerID = 123 AND OrderDate = '2024-02-15'

SEPARATE INDEXES (Less optimal):
  Index 1: ORDERS(CustomerID)
  Index 2: ORDERS(OrderDate)
  → Must use one index, then filter by second column
  → Half the filtering benefit

COMPOSITE INDEX (Optimal):
  CREATE INDEX idx_cust_date ON ORDERS(CustomerID, OrderDate);
  → Both columns in one index
  → Faster filtering on both conditions

Query Execution:
  Find rows where CustomerID=123 AND OrderDate='2024-02-15'
  → Direct access with single index lookup


Strategy 3: Avoid Over-Indexing

Problem: Too many indexes slow down writes

WRITE Operation (INSERT/UPDATE/DELETE):

Without indexes:
  INSERT INTO ORDERS VALUES (...)
  Time: 10ms (just write to table)

With 5 indexes:
  INSERT INTO ORDERS VALUES (...)
  • Update table: 2ms
  • Update index 1: 2ms
  • Update index 2: 2ms
  • Update index 3: 2ms
  • Update index 4: 2ms
  • Update index 5: 2ms
  Total: 12ms (120% slower!)

Balance needed:

┌──────────────────────────────────┐
│ Indexing Strategy by Workload    │
├──────────────────────────────────┤
│ Read-Heavy (80% reads):          │
│   → More indexes (4-6 per table) │
│                                  │
│ Write-Heavy (80% writes):        │
│   → Fewer indexes (1-2 per table)│
│                                  │
│ Mixed Workload:                  │
│   → Selective indexing (2-3)     │
└──────────────────────────────────┘


Strategy 4: Regular Statistics Updates

Database optimizer uses statistics to choose best plans:

WITHOUT Updated Statistics:
  SELECT * FROM EMPLOYEES WHERE Salary > 100000
  
  Old stats: "1% of employees earn > 100k" (outdated)
  Optimizer chooses: Full table scan
  Actual result: 40% earn > 100k (bad choice!)
  Performance: Slow

WITH Updated Statistics:
  SELECT * FROM EMPLOYEES WHERE Salary > 100000
  
  Current stats: "40% of employees earn > 100k"
  Optimizer chooses: Use index more selectively
  Actual result: 40% earn > 100k (good choice!)
  Performance: Fast

Update frequency: Daily for active tables, Weekly for others
  ANALYZE TABLE EMPLOYEES;
  ANALYZE TABLE ORDERS;
```

**Area 3: Schema Design Optimization**

```
Consideration 1: Normalization vs Denormalization

Normalized Schema (3NF):
┌──────────────┐         ┌──────────────┐
│   ORDER      │─────┐   │  CUSTOMER    │
├──────────────┤     │   ├──────────────┤
│ OrderID (PK) │     │   │ CustomerID   │
│ CustomerID   │     │   │ Name         │
│ OrderDate    │     │   │ Email        │
│ OrderAmount  │     │   │ Phone        │
└──────────────┘     └──>├──────────────┤
                         │ Address      │
JOIN Required for customer info
TIME: 100ms

Denormalized Schema:
┌────────────────────────────────────┐
│         ORDER_SUMMARY              │
├────────────────────────────────────┤
│ OrderID │ CustomerID │ CustomerName│
│ OrderDate│ Email     │ OrderAmount │
│ Address │ Phone                    │
└────────────────────────────────────┘

No JOIN needed for common queries
TIME: 10ms

Trade-offs:
  Normalized: Safe (no anomalies), 2-3 tables, slower reads
  Denormalized: Faster reads, 1 table, update complexity


Consideration 2: Data Type Selection

Inefficient:
CREATE TABLE ORDERS (
  OrderID VARCHAR(100) PRIMARY KEY,
  Quantity VARCHAR(100),
  IsActive VARCHAR(100)
)

Issues:
  • VARCHAR for integers wastes space
  • VARCHAR(100) for boolean is wasteful
  • Slower comparisons (string vs numeric)

Efficient:
CREATE TABLE ORDERS (
  OrderID INT PRIMARY KEY,
  Quantity INT NOT NULL,
  IsActive BOOLEAN NOT NULL
)

Benefits:
  • INT: 4 bytes vs VARCHAR(100): 100 bytes
  • Faster comparisons
  • Proper constraints
  • Better indexing

Storage comparison for 1M records:
  Inefficient: 100 + 100 + 100 = 300 bytes/row × 1M = 300 MB
  Efficient:   4 + 4 + 1 = 9 bytes/row × 1M = 9 MB
  Savings: 97% reduction!


Consideration 3: Data Partitioning

LARGE Table (1 billion rows):
  Sequential scan: 5+ hours
  Individual query: 30 seconds

Horizontal Partitioning by Date:
┌──────────────────────┐
│ TRANSACTION_2022     │ 100M rows ✓
├──────────────────────┤
│ TRANSACTION_2023     │ 200M rows ✓
├──────────────────────┤
│ TRANSACTION_2024     │ 300M rows ✓
├──────────────────────┤
│ TRANSACTION_2025     │ 400M rows ✓
└──────────────────────┘

Query: "Get 2024 transactions"
  → Scan only TRANSACTION_2024 (300M rows)
  → Ignore other partitions (400M+ rows)
  → Query 50% faster!

Sequential scan of one partition: 1.5 hours (vs 5 hours)
```

**Area 4: Configuration & Hardware Tuning**

```
Memory Allocation:

Buffer Cache Size:
  Too Small (256 MB):
    • Disk I/O: 10,000 operations/sec
    • Response time: 500ms
    
  Optimal (8 GB):
    • Disk I/O: 100 operations/sec
    • Response time: 50ms (10× faster!)
    
  Too Large (>RAM):
    • System swapping (disk used as RAM)
    • Very slow
    
Recommendation: 40% of system RAM


Hardware Upgrade Impact:

Scenario: Large data warehouse query
Query time with:
  CPU Cores: 4  → 8   = 2× speedup
  RAM:       32GB → 128GB = 3-5× speedup
  Storage:   HDD → SSD = 5-10× speedup
  
  Combined: 2 × 4 × 7 = 56× total speedup!
```

**Area 5: Continuous Monitoring**

```
Key Metrics to Monitor:

CPU Utilization:
  ✓ 50-70%: Healthy
  ✗ >90%: Add indexes, denormalize
  ✗ <20%: Over-provisioned hardware

Memory Usage:
  ✓ 70-85%: Optimal
  ✗ >95%: Add more RAM
  ✗ <40%: Reduce allocation

Disk I/O:
  ✓ <1000 ops/sec: Good
  ✗ >5000 ops/sec: Upgrade to SSD

Query Response Time:
  ✓ <100ms: Excellent
  ✓ <500ms: Good
  ✗ >5000ms: Needs tuning

Slow Query Log:
  Queries taking >1 second
  Action: Analyze with EXPLAIN, add indexes
```

---

## SECTION 6: COMPREHENSIVE CASE STUDY

### Q8: Complete Database Design Case Study (10 marks)

**Question:**
"Design a complete database for an Online E-Commerce System. Include ER diagram, normalize to 3NF, identify indexes, and suggest optimization strategies."

**Answer:**

**Step 1: Identify Requirements**

```
E-COMMERCE SYSTEM REQUIREMENTS
═══════════════════════════════

Entities:
  • CUSTOMER (Customers making purchases)
  • PRODUCT (Items for sale)
  • CATEGORY (Product categories)
  • ORDERS (Customer purchases)
  • ORDER_ITEMS (Individual items in orders)
  • PAYMENT (Payment information)
  • REVIEWS (Product reviews)
  • INVENTORY (Stock information)

Key Attributes:
  CUSTOMER: CustomerID, Name, Email, Phone, Address, DOB, JoinDate
  PRODUCT: ProductID, Name, Description, Price, WeightS
  CATEGORY: CategoryID, CategoryName, Description
  ORDERS: OrderID, CustomerID, OrderDate, TotalAmount, Status
  ORDER_ITEMS: OrderItemID, OrderID, ProductID, Quantity, Price
  PAYMENT: PaymentID, OrderID, Amount, Method, Status, Date
  REVIEWS: ReviewID, ProductID, CustomerID, Rating, Comment
  INVENTORY: InventoryID, ProductID, WarehouseID, Quantity

Business Rules:
  • One customer can place multiple orders
  • One order contains multiple products
  • One product belongs to one category
  • Each order must have a payment
  • Customers can review products they purchased
```

**Step 2: Create ER Diagram**

```
E-COMMERCE ER DIAGRAM
═════════════════════

              ┌───────────────┐
              │   CATEGORY    │
              ├───────────────┤
              │CategoryID (PK)│
              │CategoryName   │
              │Description    │
              └───────┬───────┘
                      │
                      │ 1:N
                      │
              ┌───────▼───────┐
              │    PRODUCT    │
              ├───────────────┤
              │ProductID (PK) │
              │Name           │
              │Description    │
              │Price          │
              │CategoryID(FK) │
              │Weight         │
              │CreatedDate    │
              └───┬───────────┘
                  │
            ┌─────┴─────────┐
            │               │
         ┌──▼──┐        ┌──▼──────────┐
         │1:N  │        │     1:N      │
         │     │        │              │
    ┌────▼───────────┐ ┌──────────────▼────┐
    │ ORDER_ITEMS    │ │  INVENTORY         │
    ├────────────────┤ ├────────────────────┤
    │OrderItemID(PK) │ │InventoryID(PK)    │
    │OrderID(FK)     │ │ WarehouseID        │
    │ProductID(FK)   │ │ProductID(FK)       │
    │Quantity        │ │Quantity            │
    │Price           │ │LastUpdated         │
    └────▲───────────┘ └────────────────────┘
         │
         │ 1:N
         │
    ┌────▼───────────┐
    │    ORDERS      │
    ├────────────────┤
    │OrderID (PK)    │
    │CustomerID(FK)  │
    │OrderDate       │
    │TotalAmount     │
    │Status          │
    │ShipAddress     │
    └────▲───────────┘
         │
         │ 1:1
         │
    ┌────┴────────────┐
    │    PAYMENT      │
    ├─────────────────┤
    │PaymentID(PK)    │
    │OrderID(FK)      │
    │Amount           │
    │Method           │
    │Status           │
    │ProcessedDate    │
    └─────────────────┘

    ┌──────────────┐
    │   CUSTOMER   │
    ├──────────────┤
    │CustomerID(PK)│
    │Name          │
    │Email         │
    │Phone         │
    │Address       │
    │DOB           │
    │JoinDate      │
    │Status        │
    └──────┬───────┘
           │
      ┌────┴─────────────┐
      │                  │
   ┌──▼──────────┐   ┌──▼──────────┐
   │ 1:N (review)│   │1:N (orders) │
   │             │   │             │
┌──▼───────────┐ │  ORDERS (above)
│   REVIEWS    │ │
├──────────────┤ │
│ReviewID(PK)  │ │
│ProductID(FK) │ │
│CustomerID(FK)│ │
│Rating(1-5)   │ │
│Comment       │ │
│ReviewDate    │ │
└──────────────┘ │
                 └─
```

**Step 3: Relational Schema (3NF)**

```
NORMALIZED TABLES
═════════════════

CUSTOMER (CustomerID ← PK)
┌──────────┬──────────┬────────────┬───────────┐
│CustomerID│Name      │Email       │Phone      │
├──────────┼──────────┼────────────┼───────────┤
│C001      │John Doe  │john@...    │9876543210 │
│C002      │Jane Smith│jane@...    │9123456789 │
└──────────┴──────────┴────────────┴───────────┘

CATEGORY (CategoryID ← PK)
┌──────────┬────────────┐
│CategoryID│CategoryName│
├──────────┼────────────┤
│CAT001    │Electronics │
│CAT002    │Books       │
└──────────┴────────────┘

PRODUCT (ProductID ← PK, CategoryID ← FK)
┌───────────┬────────┬─────────┬──────────┐
│ProductID  │Name    │Price    │CategoryID│
├───────────┼────────┼─────────┼──────────┤
│PROD001    │Laptop  │50000.00 │CAT001    │
│PROD002    │Book    │500.00   │CAT002    │
└───────────┴────────┴─────────┴──────────┘

ORDERS (OrderID ← PK, CustomerID ← FK)
┌─────────┬──────────────┬────────────┬─────────────┐
│OrderID  │CustomerID    │OrderDate   │TotalAmount  │
├─────────┼──────────────┼────────────┼─────────────┤
│O001     │C001          │2024-01-15  │50500.00     │
│O002     │C002          │2024-01-18  │500.00       │
└─────────┴──────────────┴────────────┴─────────────┘

ORDER_ITEMS (OrderItemID ← PK, OrderID ← FK, ProductID ← FK)
┌──────────────┬─────────┬──────────┬──────────┐
│OrderItemID   │OrderID  │ProductID │Quantity  │
├──────────────┼─────────┼──────────┼──────────┤
│OI001         │O001     │PROD001   │1         │
│OI002         │O001     │PROD002   │1         │
└──────────────┴─────────┴──────────┴──────────┘

PAYMENT (PaymentID ← PK, OrderID ← FK)
┌───────────┬─────────┬────────┬────────────┐
│PaymentID  │OrderID  │Amount  │Method      │
├───────────┼─────────┼────────┼────────────┤
│P001       │O001     │50500   │CreditCard  │
│P002       │O002     │500     │Debit Card  │
└───────────┴─────────┴────────┴────────────┘

REVIEWS (ReviewID ← PK, ProductID ← FK, CustomerID ← FK)
┌──────────┬──────────┬──────────┬────────┐
│ReviewID  │ProductID │CustomerID│Rating  │
├──────────┼──────────┼──────────┼────────┤
│R001      │PROD001   │C001      │5       │
└──────────┴──────────┴──────────┴────────┘

INVENTORY (InventoryID ← PK, ProductID ← FK)
┌──────────────┬──────────┬──────────┐
│InventoryID   │ProductID │Quantity  │
├──────────────┼──────────┼──────────┤
│INV001        │PROD001   │50        │
│INV002        │PROD002   │1000      │
└──────────────┴──────────┴──────────┘
```

**Step 4: Create Indexes**

```
INDEXING STRATEGY
═════════════════

Frequent Queries & Recommended Indexes:

Query 1: "Get all orders by a customer"
  SELECT * FROM ORDERS WHERE CustomerID = ?
  → CREATE INDEX idx_orders_customer ON ORDERS(CustomerID);

Query 2: "Get orders placed after a date"
  SELECT * FROM ORDERS WHERE OrderDate > ?
  → CREATE INDEX idx_orders_date ON ORDERS(OrderDate);

Query 3: "Get items in an order"
  SELECT * FROM ORDER_ITEMS WHERE OrderID = ?
  → CREATE INDEX idx_order_items_order ON ORDER_ITEMS(OrderID);

Query 4: "Search products by category"
  SELECT * FROM PRODUCT WHERE CategoryID = ?
  → CREATE INDEX idx_product_category ON PRODUCT(CategoryID);

Query 5: "Check inventory for product"
  SELECT * FROM INVENTORY WHERE ProductID = ?
  → CREATE INDEX idx_inventory_product ON INVENTORY(ProductID);

Query 6: "Find reviews for product"
  SELECT * FROM REVIEWS WHERE ProductID = ?
  → CREATE INDEX idx_reviews_product ON REVIEWS(ProductID);

Composite Index (for complex queries):
Query: "Get payment status for order"
  SELECT * FROM PAYMENT WHERE OrderID = ? AND Status = ?
  → CREATE INDEX idx_payment_order_status 
    ON PAYMENT(OrderID, Status);


Index Summary:
┌────────────────────────────────────────────┐
│ CREATE INDEX idx_orders_customer           │
│   ON ORDERS(CustomerID);                   │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_orders_date                │
│   ON ORDERS(OrderDate);                    │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_order_items_order          │
│   ON ORDER_ITEMS(OrderID);                 │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_order_items_product        │
│   ON ORDER_ITEMS(ProductID);               │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_product_category           │
│   ON PRODUCT(CategoryID);                  │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_inventory_product          │
│   ON INVENTORY(ProductID);                 │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_reviews_product            │
│   ON REVIEWS(ProductID);                   │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_reviews_customer           │
│   ON REVIEWS(CustomerID);                  │
├────────────────────────────────────────────┤
│ CREATE INDEX idx_payment_order_status       │
│   ON PAYMENT(OrderID, Status);             │
└────────────────────────────────────────────┘
```

**Step 5: Optimization Strategies**

```
OPTIMIZATION RECOMMENDATIONS
════════════════════════════

1. QUERY OPTIMIZATION:

Slow Query Example:
  SELECT * FROM ORDERS
  WHERE YEAR(OrderDate) = 2024

  → Problem: YEAR() function prevents index usage
  → Solution:
    SELECT * FROM ORDERS
    WHERE OrderDate >= '2024-01-01'
      AND OrderDate < '2025-01-01'


2. DENORMALIZATION STRATEGY:

For High-Traffic Dashboard:
"Show Top 10 Products by Rating & Sales"

Original (3NF - requires joins):
  SELECT P.ProductID, P.Name,
         COUNT(O.OrderID) AS SalesCount,
         AVG(R.Rating) AS AvgRating
  FROM PRODUCT P
  LEFT JOIN ORDER_ITEMS OI ON P.ProductID = OI.ProductID
  LEFT JOIN ORDERS O ON OI.OrderID = O.OrderID
  LEFT JOIN REVIEWS R ON P.ProductID = R.ProductID
  GROUP BY P.ProductID
  ORDER BY AvgRating DESC, SalesCount DESC
  LIMIT 10
  
  Time: 2-3 seconds (expensive!)

Denormalized Solution:
  Create materialized view updated hourly:
  
  CREATE TABLE PRODUCT_STATS (
    ProductID,
    Name,
    SalesCount,
    AvgRating,
    LastUpdated
  )
  
  Then simply:
    SELECT * FROM PRODUCT_STATS
    ORDER BY AvgRating DESC, SalesCount DESC
    LIMIT 10
  
  Time: 10ms (200× faster!)


3. PARTITIONING STRATEGY:

Current Size:
  ORDERS: 100 million rows
  Problem: Queries slow, backup takes hours

Partition by Year:
  CREATE TABLE ORDERS_2022
  CREATE TABLE ORDERS_2023
  CREATE TABLE ORDERS_2024
  CREATE TABLE ORDERS_2025
  
  Query: "Get 2024 orders"
    SELECT * FROM ORDERS_2024
    WHERE CustomerID = ? AND OrderDate > ?
  
  Benefits:
    ✓ Scans only 25M rows (vs 100M)
    ✓ 4× faster queries
    ✓ Backup each partition separately (parallel)
    ✓ Archive old data (delete old partitions)


4. CACHING STRATEGY:

High-Traffic Data (Cache in Redis):
  • Top 100 products
  • Customer wishlists
  • Category listings
  • User session data
  
  Cache invalidation on:
    • Product price change (5 minutes)
    • Inventory change (1 minute)
    • New review (immediate)


5. DATA TYPE OPTIMIZATION:

Inefficient:
  PRICE VARCHAR(50)
  RATING VARCHAR(50)
  IS_ACTIVE VARCHAR(50)

Efficient:
  PRICE DECIMAL(10, 2)
  RATING TINYINT (1-5)
  IS_ACTIVE BOOLEAN

Storage Reduction: ~70%


6. CONFIGURATION TUNING:

For E-commerce System:
  • Buffer Cache: 20% of RAM (read-heavy)
  • Max Connections: 1000
  • Query Timeout: 30 seconds
  • Connection Pool: 100-500
  • Log slow queries > 1 second


7. MONITORING ALERTS:

┌────────────────────────────────┐
│ Metric           │ Alert Level │
├──────────────────┼─────────────┤
│CPU Usage         │ >85%        │
│Memory Usage      │ >90%        │
│Disk I/O          │ >5000 ops/s │
│Avg Query Time    │ >500ms      │
│Failed Transactions│ >1%         │
│Slow Query Count  │ >100/hour   │
└────────────────────────────────┘
```

**Complete SQL Implementation:**

```sql
-- CREATE SCHEMA

CREATE TABLE CATEGORY (
  CategoryID VARCHAR(20) PRIMARY KEY,
  CategoryName VARCHAR(100) NOT NULL,
  Description TEXT
);

CREATE TABLE PRODUCT (
  ProductID VARCHAR(20) PRIMARY KEY,
  Name VARCHAR(200) NOT NULL,
  Description TEXT,
  Price DECIMAL(10, 2) NOT NULL CHECK (Price > 0),
  CategoryID VARCHAR(20) NOT NULL,
  Weight DECIMAL(8, 2),
  CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (CategoryID) REFERENCES CATEGORY(CategoryID)
);

CREATE TABLE CUSTOMER (
  CustomerID VARCHAR(20) PRIMARY KEY,
  Name VARCHAR(100) NOT NULL,
  Email VARCHAR(100) UNIQUE NOT NULL,
  Phone VARCHAR(15),
  Address TEXT,
  DOB DATE,
  JoinDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  Status VARCHAR(20) DEFAULT 'ACTIVE'
);

CREATE TABLE ORDERS (
  OrderID VARCHAR(20) PRIMARY KEY,
  CustomerID VARCHAR(20) NOT NULL,
  OrderDate TIMESTAMP NOT NULL,
  TotalAmount DECIMAL(12, 2) NOT NULL,
  Status VARCHAR(20) DEFAULT 'PENDING',
  ShippingAddress TEXT,
  FOREIGN KEY (CustomerID) REFERENCES CUSTOMER(CustomerID)
);

CREATE TABLE ORDER_ITEMS (
  OrderItemID VARCHAR(20) PRIMARY KEY,
  OrderID VARCHAR(20) NOT NULL,
  ProductID VARCHAR(20) NOT NULL,
  Quantity INT NOT NULL CHECK (Quantity > 0),
  Price DECIMAL(10, 2) NOT NULL,
  FOREIGN KEY (OrderID) REFERENCES ORDERS(OrderID),
  FOREIGN KEY (ProductID) REFERENCES PRODUCT(ProductID)
);

CREATE TABLE PAYMENT (
  PaymentID VARCHAR(20) PRIMARY KEY,
  OrderID VARCHAR(20) NOT NULL UNIQUE,
  Amount DECIMAL(12, 2) NOT NULL,
  Method VARCHAR(50) NOT NULL,
  Status VARCHAR(20) DEFAULT 'PENDING',
  ProcessedDate TIMESTAMP,
  FOREIGN KEY (OrderID) REFERENCES ORDERS(OrderID)
);

CREATE TABLE REVIEWS (
  ReviewID VARCHAR(20) PRIMARY KEY,
  ProductID VARCHAR(20) NOT NULL,
  CustomerID VARCHAR(20) NOT NULL,
  Rating TINYINT CHECK (Rating >= 1 AND Rating <= 5),
  Comment TEXT,
  ReviewDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (ProductID) REFERENCES PRODUCT(ProductID),
  FOREIGN KEY (CustomerID) REFERENCES CUSTOMER(CustomerID)
);

CREATE TABLE INVENTORY (
  InventoryID VARCHAR(20) PRIMARY KEY,
  ProductID VARCHAR(20) NOT NULL,
  WarehouseID VARCHAR(20),
  Quantity INT NOT NULL DEFAULT 0,
  LastUpdated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (ProductID) REFERENCES PRODUCT(ProductID)
);

-- CREATE INDEXES

CREATE INDEX idx_orders_customer ON ORDERS(CustomerID);
CREATE INDEX idx_orders_date ON ORDERS(OrderDate);
CREATE INDEX idx_order_items_order ON ORDER_ITEMS(OrderID);
CREATE INDEX idx_order_items_product ON ORDER_ITEMS(ProductID);
CREATE INDEX idx_product_category ON PRODUCT(CategoryID);
CREATE INDEX idx_inventory_product ON INVENTORY(ProductID);
CREATE INDEX idx_reviews_product ON REVIEWS(ProductID);
CREATE INDEX idx_reviews_customer ON REVIEWS(CustomerID);
CREATE INDEX idx_payment_order_status ON PAYMENT(OrderID, Status);
```

---

## Final Summary Table

```
10-MARK QUESTION CATEGORIES
════════════════════════════

Q1: Normalization & FD        │ Normal forms, dependencies, design
Q2: Update Anomalies          │ Insertion, deletion, modification
Q3: Physical Design           │ Steps, indexing, partitioning
Q4: Design Factors            │ Query patterns, hardware, security
Q5: Codd's Rules             │ 12 rules explanation with examples
Q6: EER Model                 │ Specialization, generalization
Q7: Database Tuning           │ Query optimization, index management
Q8: Complete Case Study       │ Real-world e-commerce design

TOTAL: 8 comprehensive 10-mark questions with diagrams
Each question covers core MCA database concepts
```

---

## Study Tips

1. **For Normalization Questions:** Always show the unnormalized table, identify the problem, and show the normalized solution.

2. **For Diagrams:** Use clear boxes for entities, arrows for relationships, and label cardinalities (1:1, 1:N, M:N).

3. **For Physical Design:** Always discuss trade-offs between read and write performance.

4. **For Tuning:** Back up claims with actual metrics and performance improvements.

5. **For Case Studies:** Follow the complete process from requirements → ER diagram → Normalization → Indexes → Optimization.

Good luck with your MCA exams!
