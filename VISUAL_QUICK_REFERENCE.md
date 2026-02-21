# MCA Database - Visual Quick Reference Guide
## One-Page Summaries for Each Topic

---

## TOPIC 1: NORMALIZATION LADDER

```
START (Unnormalized)
│
│ Eliminate: Repeating groups, Multi-valued attributes
│ Add: Atomic values only
│
▼
1NF (First Normal Form)
│
│ Eliminate: Partial dependencies
│ Add: Full functional dependency on primary key
│
▼
2NF (Second Normal Form)
│
│ Eliminate: Transitive dependencies
│ Add: No non-key → non-key dependency
│
▼
3NF (Third Normal Form)
│
│ Consider: Multi-valued dependencies
│
▼
BCNF (Boyce-Codd Normal Form)
│
│ Consider: Join dependencies
│
▼
4NF (Fourth Normal Form)
│
│ Rarely needed, mostly theoretical
▼
5NF (Fifth Normal Form)
└─ Ultimate goal (Complete elimination of anomalies)

Most practical: 3NF is sufficient for most applications
```

---

## TOPIC 2: UPDATE ANOMALIES

```
┌──────────────────────────────────────────────────┐
│          UPDATE ANOMALIES IN DESIGN              │
├──────────────────────────────────────────────────┤
│                                                  │
│  INSERTION ANOMALY                              │
│  ═══════════════════                            │
│  Problem: Cannot insert partial data            │
│  Example: Add new employee without a project    │
│  Solution: Separate into multiple tables        │
│                                                  │
│  ────────────────────────────────────────       │
│                                                  │
│  DELETION ANOMALY                               │
│  ══════════════════                             │
│  Problem: Lose unrelated data when deleting     │
│  Example: Delete employee loses project data    │
│  Solution: Normalize to maintain independence   │
│                                                  │
│  ────────────────────────────────────────       │
│                                                  │
│  MODIFICATION ANOMALY                           │
│  ══════════════════════                         │
│  Problem: Redundancy causes inconsistency       │
│  Example: Update project name in 100 places     │
│  Solution: Single location for each fact        │
│                                                  │
└──────────────────────────────────────────────────┘

KEY: Normalization ═► Eliminate anomalies
```

---

## TOPIC 3: PHYSICAL DESIGN FLOW

```
LOGICAL DESIGN (What to store)
         │
         ▼
┌──────────────────────────────────┐
│  Analyze Business Requirements   │
├──────────────────────────────────┤
│  • Query patterns                │
│  • Transaction volume            │
│  • Performance constraints       │
│  • Security requirements         │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  Translate Logical Model         │
├──────────────────────────────────┤
│  Entities → Tables               │
│  Attributes → Columns            │
│  Relationships → Foreign Keys    │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  Choose File Organization        │
├──────────────────────────────────┤
│  ○ Heap (unordered)              │
│  ○ Sequential (sorted)           │
│  ○ Indexed (with index)          │
│  ○ Hash (hash function)          │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  Design Indexes                  │
├──────────────────────────────────┤
│  • Primary Key (automatic)       │
│  • Foreign Keys                  │
│  • Frequently searched columns   │
│  • JOIN columns                  │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  Consider Denormalization        │
├──────────────────────────────────┤
│  Trade-off: Speed vs Complexity  │
│  When: High read, low update     │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  Plan Storage & Partitioning     │
├──────────────────────────────────┤
│  • Estimate disk space           │
│  • Plan for growth               │
│  • Partition large tables        │
└──────────────┬───────────────────┘
               │
               ▼
PHYSICAL DATABASE DESIGN (How to store)
```

---

## TOPIC 4: INDEXING DECISION MATRIX

```
┌──────────────────┬────────────────┬─────────────────┐
│ Situation        │ Recommendation │ Reason          │
├──────────────────┼────────────────┼─────────────────┤
│ Frequent         │ ✓ YES          │ Speed up SELECT │
│ WHERE clause     │                │                 │
├──────────────────┼────────────────┼─────────────────┤
│ Frequent         │ ✓ YES          │ Speed up JOINS  │
│ JOIN condition   │                │                 │
├──────────────────┼────────────────┼─────────────────┤
│ Frequently       │ ✓ YES          │ Speed up sort   │
│ ORDER BY/GROUP   │                │ operations      │
├──────────────────┼────────────────┼─────────────────┤
│ Frequently       │ ✗ NO           │ Slows INSERT/   │
│ INSERT/UPDATE    │                │ UPDATE/DELETE   │
├──────────────────┼────────────────┼─────────────────┤
│ Low cardinality  │ ✗ NO           │ Index not       │
│ (few distinct)   │                │ effective       │
├──────────────────┼────────────────┼─────────────────┤
│ High cardinality │ ✓ YES          │ Index very      │
│ (many distinct)  │                │ effective       │
├──────────────────┼────────────────┼─────────────────┤
│ Foreign Key      │ ✓ YES          │ Speed up JOINS  │
│ column           │                │ to parent table │
├──────────────────┼────────────────┼─────────────────┤
│ Rarely used      │ ✗ NO           │ Waste space,    │
│ column           │                │ slow writes     │
└──────────────────┴────────────────┴─────────────────┘

RULE OF THUMB: 
  Read-Heavy Systems (80% read) ──► More indexes (4-6)
  Write-Heavy Systems (80% write) ─► Fewer indexes (1-2)
  Mixed Systems ────────────────► Selective (2-3)
```

---

## TOPIC 5: CODD'S RULES SUMMARY

```
CRITICAL RULES (Related to Independence)
═════════════════════════════════════════

Rule 8: PHYSICAL DATA INDEPENDENCE
┌─────────────────────────────────────────┐
│ Change: Storage location, disk layout    │
│ Application: No changes needed           │
│ Example:                                 │
│   Before: File stored on Disk C          │
│   After:  File stored on SSD             │
│   Query:  SELECT * FROM EMPLOYEE         │
│   Result: Still works, just faster!      │
└─────────────────────────────────────────┘

Rule 9: LOGICAL DATA INDEPENDENCE
┌─────────────────────────────────────────┐
│ Change: Schema structure (add columns)   │
│ Application: No changes needed           │
│ Example:                                 │
│   Before: SELECT Name FROM EMPLOYEE     │
│   Add:    New column "PhoneNumber"      │
│   After:  SELECT Name FROM EMPLOYEE    │
│   Result: Still works, uses old columns!│
└─────────────────────────────────────────┘

IMPLEMENTATION RULES
═══════════════════

Rule 5: Comprehensive Language (SQL)
┌──────────────┐
│ DDL (Create) │ ──┐
├──────────────┤  │
│ DML (Query)  │  ├─── Must all be in ONE integrated language
├──────────────┤  │
│ DCL (Control)│ ──┘
└──────────────┘

NOT multiple languages required!

Rule 10: Integrity Independence
┌──────────────────────────────────────────┐
│ WHERE TO DEFINE CONSTRAINTS              │
├──────────────────────────────────────────┤
│ ✗ WRONG: In application code             │
│ ✗ WRONG: In each application separately  │
│ ✓ RIGHT: In database schema (CREATE)     │
│                                          │
│ Benefit:                                 │
│ • Single point of truth                  │
│ • Enforced for all users/apps            │
│ • Cannot be bypassed                     │
└──────────────────────────────────────────┘
```

---

## TOPIC 6: EER MODEL AT A GLANCE

```
ENTITY-RELATIONSHIP vs EXTENDED ER
═══════════════════════════════════

ER Model                    EER Model
─────────────               ──────────────
┌─────────┐                 ┌─────────┐
│ Entity  │                 │ Entity  │
└─────────┘                 └────┬────┘
                                 │
                        ┌────────┴────────┐
                        │ Inheritance     │
                        │ Specialization  │
                        │ Generalization  │
                        └─────────────────┘

SPECIALIZATION (Top-Down)
═════════════════════════

Parent: VEHICLE
         │
    ┌────┼────┐
    │    │    │
   CAR  TRUCK BUS
   
   ├─ CAR has: Engine, Transmission
   ├─ TRUCK has: LoadCapacity, Axles  
   └─ BUS has: Seats, RouteNumber

DISJOINT: Vehicle must be ONE type only
OVERLAPPING: Person can be STUDENT and EMPLOYEE both

GENERALIZATION (Bottom-Up)
═══════════════════════════

SALARIED ──┐
            ├──► EMPLOYEE (common attributes)
HOURLY ────┘
            
Common: EmpID, Name, HireDate
Specific: Salary vs HourlyRate
```

---

## TOPIC 7: QUERY OPTIMIZATION TECHNIQUES

```
OPTIMIZATION HIERARCHY
═════════════════════

Level 1: Query Rewriting (Biggest Impact)
┌─────────────────────────────────────────┐
│ ✓ SELECT specific columns (not *)       │
│   Impact: 70% data reduction            │
│                                         │
│ ✓ Use INNER JOIN, not OUTER             │
│   Impact: Better index usage            │
│                                         │
│ ✓ Avoid functions in WHERE              │
│   Impact: 100× performance gain         │
│                                         │
│ ✓ Use UNION ALL, not UNION              │
│   Impact: No expensive sort             │
└─────────────────────────────────────────┘

Level 2: Indexing
┌─────────────────────────────────────────┐
│ ✓ Index WHERE clause columns            │
│   Impact: 10-50× speedup                │
│                                         │
│ ✓ Index JOIN columns                    │
│   Impact: 5-20× speedup                 │
│                                         │
│ ✓ Composite indexes for complex queries │
│   Impact: 2-5× speedup                  │
└─────────────────────────────────────────┘

Level 3: Schema Changes
┌─────────────────────────────────────────┐
│ ✓ Denormalize heavily read tables       │
│   Impact: 2-10× speedup                 │
│                                         │
│ ✓ Partition huge tables                 │
│   Impact: Manageable query scope        │
│                                         │
│ ✓ Aggregate in materialized views       │
│   Impact: Real-time aggregations        │
└─────────────────────────────────────────┘

Level 4: Hardware/Configuration
┌─────────────────────────────────────────┐
│ ✓ Increase buffer cache                 │
│   Impact: More RAM = more cache hits    │
│                                         │
│ ✓ Upgrade to SSD                        │
│   Impact: 5-10× faster disk access      │
│                                         │
│ ✓ Add CPU cores                         │
│   Impact: Parallel query execution      │
└─────────────────────────────────────────┘
```

---

## TOPIC 8: PERFORMANCE IMPACT CHART

```
┌──────────────────────────────────────────┐
│   WHAT CAN BE OPTIMIZED & BY HOW MUCH    │
├──────────────────────────────────────────┤
│                                          │
│ Query Rewriting         ████████ 70%    │
│ Index Selection         ██████ 50%      │
│ Denormalization         ████ 30%        │
│ Hardware Upgrade        ███ 20%         │
│ Partitioning           ██ 15%           │
│ Caching                ████ 30%         │
│ Compression            █ 5%             │
│                                          │
│ Combined Impact: Can achieve 100-200x   │
│ speedup for poorly designed queries!    │
│                                          │
└──────────────────────────────────────────┘
```

---

## TOPIC 9: STORAGE CALCULATION QUICK REFERENCE

```
FORMULA: Total Size = (Rows × Avg_Record_Size) + Index_Overhead

Example Calculation:
═══════════════════

Table: CUSTOMER
  CustomerID:     INT        =  4 bytes
  Name:          VARCHAR(50) = 50 bytes
  Email:         VARCHAR(100)= 100 bytes
  Phone:         VARCHAR(15) = 15 bytes
  ────────────────────────────────────
  Total per row:             = 169 bytes

Expected rows: 1,000,000
Base table size: 1,000,000 × 169 = 169 MB

Indexes (assume 3 indexes on CustomerID, Email, Phone):
  Index size ≈ 30% of base table = 50 MB

Total required storage: 169 + 50 = 219 MB

With 50% growth buffer: 219 × 1.5 = 328 MB

Plan for: 500 MB (round up for safety)
```

---

## TOPIC 10: DATABASE ARCHITECTURE PATTERNS

```
OLTP (Online Transaction Processing)
════════════════════════════════════

Use Case: Banking, E-commerce, Order Processing
Characteristics:
  • Short queries (< 1 second)
  • Many concurrent users
  • Frequent updates
  • Data must be normalized (3NF)

Design:
  ✓ Many indexes
  ✓ No denormalization
  ✓ Row-based storage
  ✓ Real-time consistency


OLAP (Online Analytical Processing)
═══════════════════════════════════

Use Case: Data Warehouse, Business Intelligence
Characteristics:
  • Complex queries (5-60 minutes)
  • Few concurrent users
  • Read-only access
  • Data is pre-aggregated

Design:
  ✓ Minimal indexes
  ✓ Aggressive denormalization
  ✓ Columnar storage
  ✓ Materialized views
  ✓ Aggregation tables


HYBRID (HTAP - Hybrid Transactional/Analytical)
═══════════════════════════════════════════════

Modern approach combining both:
  • Multiple storage formats
  • Incremental aggregation
  • Real-time analytics
  • High throughput and low latency
```

---

## TOPIC 11: WHEN TO NORMALIZE vs DENORMALIZE

```
DECISION MATRIX
═══════════════

Situation: "Should I denormalize?"

Ask these questions:
┌────────────────────────────────────┐
│ 1. Is this a read-heavy operation? │
│    YES → Consider denormalization  │
│    NO  → Keep normalized           │
├────────────────────────────────────┤
│ 2. How frequent are the reads?     │
│    100+ times/sec → Denormalize    │
│    10 times/sec   → Maybe denormalize
│    1 time/sec     → Keep normalized
├────────────────────────────────────┤
│ 3. How complex are the JOINs?      │
│    10+ tables → Denormalize        │
│    3-5 tables → Marginal benefit   │
│    1-2 tables → Not worth it       │
├────────────────────────────────────┤
│ 4. How important is data size?     │
│    Critical → Keep normalized      │
│    Not critical → Can denormalize  │
└────────────────────────────────────┘

SCORING:
  All YES ──────► Strong denormalization candidate
  Mix ──────────► Selective denormalization
  All NO ───────► Keep normalized (3NF)
```

---

## TOPIC 12: INDEXING TRADE-OFF

```
INDEX BENEFITS vs COSTS
═══════════════════════

BENEFIT: Faster SELECT Operations
┌──────────────────────────────────┐
│ Without index:                   │
│   SELECT * FROM ORDERS           │
│   WHERE CustomerID = 5           │
│   → Full table scan: 1,000,000   │
│   → 5 seconds                    │
│                                  │
│ With index:                      │
│   → B-tree lookup: log(1,000,000)│
│   → 10ms                         │
│   → 500× faster!                 │
└──────────────────────────────────┘

COST: Slower INSERT/UPDATE/DELETE Operations
┌──────────────────────────────────┐
│ INSERT without index:            │
│   Time: 10ms                     │
│                                  │
│ INSERT with 5 indexes:           │
│   Update table: 2ms              │
│   Update index 1: 2ms            │
│   Update index 2: 2ms            │
│   Update index 3: 2ms            │
│   Update index 4: 2ms            │
│   Update index 5: 2ms            │
│   Total: 12ms (20% slower)       │
└──────────────────────────────────┘

BEST PRACTICE:
┌──────────────────────────────────┐
│ Workload           │ Indexes      │
├────────────────────┼──────────────┤
│ Read-only (90%+)   │ 8-10 per tbl │
│ Mostly read (70%)  │ 4-6 per tbl  │
│ Mixed (50/50)      │ 2-3 per tbl  │
│ Mostly write (70%) │ 1-2 per tbl  │
│ Write-only (90%+)  │ 0-1 per tbl  │
└────────────────────┴──────────────┘
```

---

## TOPIC 13: PERFORMANCE TUNING CHECKLIST

```
BEFORE OPTIMIZATION
═══════════════════

□ Establish baseline metrics
  - Current query time
  - CPU utilization
  - Memory usage
  - Disk I/O rate

□ Identify bottleneck
  - Which query is slowest?
  - What resource is maxed out?
  - Is it CPU, memory, or disk-bound?

□ Collect statistics
  - Row counts
  - Column cardinality
  - NULL value frequency


DURING OPTIMIZATION
═══════════════════

□ Step 1: Analyze query with EXPLAIN
□ Step 2: Rewrite query (biggest impact)
□ Step 3: Add appropriate indexes
□ Step 4: Update table statistics
□ Step 5: Test with EXPLAIN again


AFTER OPTIMIZATION
═══════════════════

□ Measure new performance
□ Calculate improvement percentage
□ Document changes made
□ Monitor for regressions
□ Plan for maintenance

SUCCESS CRITERIA:
  ✓ Query time < target (e.g., < 500ms)
  ✓ CPU utilization 50-70%
  ✓ Memory usage stable
  ✓ Other queries unaffected
```

---

## IMPORTANT MNEMONICS

```
Remember: ACID for transactions
═════════════════════════════════
A = Atomicity       (All or nothing)
C = Consistency     (Valid state always)
I = Isolation       (Concurrent independence)
D = Durability      (Permanent once committed)


Remember: Normalization progression
═══════════════════════════════════
UNF → 1NF → 2NF → 3NF → BCNF
 │    │     │     │
 └─ Remove repeating groups
      └─ Remove partial dependencies
           └─ Remove transitive dependencies
                └─ Remove anomalies for all keys


Remember: Index types by use case
═════════════════════════════════
B-tree   ──► Range queries (>, <, BETWEEN)
Hash     ──► Equality queries (=)
Bitmap   ──► Low cardinality columns
BRIN     ──► Very large tables with sorting


Remember: Three levels of database design
═════════════════════════════════════════
Conceptual ──► What to store? (ER diagram)
Logical    ──► How to represent? (Relations)
Physical   ──► How to implement? (Storage)
```

---

## FINAL EXAM TIPS

```
During the Exam (10-mark questions):
════════════════════════════════════

Time Management:
  ✓ Read question: 1 minute
  ✓ Plan answer: 2 minutes
  ✓ Write main content: 12 minutes
  ✓ Draw diagrams: 4 minutes
  ✓ Review: 1 minute
  ─────────────────────────
  Total: 20 minutes per question

Scoring Breakdown:
  ✓ Concept explanation: 2-3 marks
  ✓ Examples: 2-3 marks
  ✓ Diagrams: 2-3 marks
  ✓ Analysis: 2 marks

Maximum Impact Strategies:
  1. Always include a diagram (worth 2-3 marks)
  2. Provide before/after examples (3 marks)
  3. Show quantified benefits where possible (1 mark)
  4. Mention trade-offs (1 mark)
  5. State key assumptions (0.5 mark)

Common Mistakes to Avoid:
  ✗ Not drawing diagrams (lose 2-3 marks)
  ✗ No concrete examples (vague answers)
  ✗ Poor handwriting (markers can't read)
  ✗ Not addressing all parts of question
  ✗ Spending 30 mins on one question
  ✗ No clear structure to answer
```

---

**Master these visual summaries and you'll ace all 10-mark questions!**

Print this guide and keep it nearby during revision.
