# B4. Databases

> SQL queries, Normalization, Keys, ACID — exam ke favourite topics.

---

## 1. Database Fundamentals

- **Data** = raw facts; **Information** = processed data; **Database** = organized collection of related data
- **DBMS** = software jo database create, manage, access karta hai (MySQL, Oracle, PostgreSQL, SQL Server, MongoDB)
- **File system vs DBMS:** DBMS me data redundancy kam, consistency, security, concurrent access, backup/recovery, data independence

### DBMS vs RDBMS
| DBMS | RDBMS |
|---|---|
| Data files/hierarchy me | Data **tables (relations)** me |
| Relationships optional | Keys se relationships |
| Normalization nahi | Normalization |
| Single user (often) | Multi-user |
| e.g., file systems, XML DB | MySQL, Oracle, PostgreSQL, SQL Server |

- **RDBMS concept:** **E.F. Codd (1970, IBM)** — **Codd's 12 rules** (actually 13: Rule 0 to 12)

### 3-Schema Architecture (ANSI/SPARC)
1. **External level** (view level – user ke views)
2. **Conceptual level** (logical – poora DB structure)
3. **Internal level** (physical storage)
- **Data independence:**
  - **Logical** – conceptual schema badle to external par asar na ho (mushkil)
  - **Physical** – internal schema badle to conceptual par asar na ho (aasaan)

### Data Models
- Hierarchical (tree – IBM IMS), Network (graph – CODASYL), **Relational** (tables), Object-oriented, **ER model**, NoSQL models

### Types of Databases
| Type | Example | Use |
|---|---|---|
| **Relational (SQL)** | MySQL, PostgreSQL, Oracle, MS SQL Server | Structured data, transactions |
| **Key-Value** | **Redis**, DynamoDB | Cache, sessions |
| **Document** | **MongoDB**, CouchDB | JSON documents |
| **Column-family** | **Cassandra**, HBase | Big data, write-heavy |
| **Graph** | **Neo4j** | Relationships (social network) |
| Time-series | InfluxDB | IoT, monitoring |
| In-memory | Redis, SAP HANA | Fast access |

### SQL vs NoSQL
| SQL | NoSQL |
|---|---|
| Relational, tables | Non-relational (doc, KV, graph, column) |
| **Fixed schema** | **Flexible / dynamic schema** |
| **Vertical scaling** (bigger server) | **Horizontal scaling** (more servers) |
| **ACID** | **BASE** (Basically Available, Soft state, Eventual consistency) |
| Complex joins/queries | Simple queries, high speed |
| Banking, ERP | Big data, real-time, social media |

---

## 2. Database Design

### ER Model (Entity-Relationship) — **Peter Chen (1976)**
| Symbol | Meaning |
|---|---|
| Rectangle | **Entity** (Student) |
| Double rectangle | **Weak entity** (apni primary key nahi) |
| Ellipse/Oval | **Attribute** |
| Underlined oval | **Key attribute** |
| Double oval | **Multivalued** attribute (phone numbers) |
| Dashed oval | **Derived** attribute (age from DOB) |
| Diamond | **Relationship** |
| Double diamond | Identifying relationship (weak entity ke liye) |

- **Attributes:** simple vs composite (Name → first, last), single vs multivalued, stored vs derived
- **Cardinality / Relationships:** **1:1** (Person–Passport), **1:N** (Department–Employees), **M:N** (Students–Courses → junction table banta hai)
- **Participation:** Total (double line) / Partial
- **Generalization** (bottom-up), **Specialization** (top-down), **Aggregation**

### Schema Design & Data Modelling
- **Conceptual model** (ER diagram) → **Logical model** (tables, keys) → **Physical model** (data types, indexes)
- **Schema** = DB ka structure (design time); **Instance** = ek waqt ka actual data

### Normalization
**Purpose:** redundancy kam karna, **anomalies** (insertion, update, deletion) hataana

| Normal Form | Rule |
|---|---|
| **1NF** | **Atomic values** — koi multivalued/repeating group nahi |
| **2NF** | 1NF + **no partial dependency** (non-key attribute poori composite key par depend kare, part par nahi) |
| **3NF** | 2NF + **no transitive dependency** (non-key → non-key nahi) |
| **BCNF** | Har functional dependency X → Y me **X super key** ho (stricter 3NF, "3.5NF") |
| **4NF** | BCNF + no **multivalued dependency** |
| **5NF** | No **join dependency** (PJNF) |

**Example:**
`Student(RollNo, Name, CourseID, CourseName, Instructor)` with key (RollNo, CourseID)
- CourseName sirf CourseID par depend → **partial dependency** → 2NF violation → split: `Student(RollNo, Name)`, `Course(CourseID, CourseName, Instructor)`, `Enrollment(RollNo, CourseID)`

- **Functional Dependency (FD):** X → Y (X ki value se Y determine hota hai)
- **Armstrong's axioms:** Reflexivity, **Augmentation**, **Transitivity** (+ Union, Decomposition, Pseudo-transitivity)
- **Denormalization:** read performance ke liye jaan-boojh kar redundancy (data warehouse)
- Decomposition properties: **Lossless join** (zaroori) + Dependency preserving

---

## 3. Relational Database Concepts

- **Relation** = table, **Tuple** = row (record), **Attribute** = column (field)
- **Degree** = number of columns; **Cardinality** = number of rows
- **Domain** = attribute ki allowed values

### Keys
| Key | Meaning |
|---|---|
| **Super key** | Attributes ka set jo row ko uniquely identify kare |
| **Candidate key** | **Minimal** super key |
| **Primary key** | Chosen candidate key — **unique + NOT NULL**, ek table me ek |
| **Alternate key** | Candidate keys jo primary nahi bane |
| **Foreign key** | Doosri table ki primary key ko refer kare — **referential integrity** |
| **Composite key** | 2+ columns milke key |
| **Unique key** | Unique values, **ek NULL allowed** (most DBs) |
| **Surrogate key** | System-generated (auto-increment ID) |

### Constraints
- `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK` (e.g., age >= 18), `DEFAULT`
- `ON DELETE CASCADE` — parent delete → child rows bhi delete; `ON DELETE SET NULL`

### Integrity
- **Entity integrity:** primary key NULL nahi ho sakti
- **Referential integrity:** foreign key ki value parent me exist kare (ya NULL)
- **Domain integrity:** valid data type/range

### Indexes
- Fast search ke liye data structure (**B-Tree / B+ Tree** mostly, Hash index)
- **Clustered index:** data physically usi order me store — table me **sirf ek**
- **Non-clustered index:** alag structure with pointers — multiple ho sakte hain
- Trade-off: SELECT fast, **INSERT/UPDATE/DELETE slow**, extra storage

---

## 4. SQL (Structured Query Language)

- Developed at **IBM (1970s)**, originally **SEQUEL**; ANSI/ISO standard

### SQL Command Categories
| Category | Full form | Commands |
|---|---|---|
| **DDL** | Data Definition Language | **CREATE, ALTER, DROP, TRUNCATE, RENAME** |
| **DML** | Data Manipulation Language | **INSERT, UPDATE, DELETE**, (SELECT) |
| **DQL** | Data Query Language | **SELECT** |
| **DCL** | Data Control Language | **GRANT, REVOKE** |
| **TCL** | Transaction Control Language | **COMMIT, ROLLBACK, SAVEPOINT** |

- DDL commands **auto-commit** hote hain (rollback nahi)

### DELETE vs TRUNCATE vs DROP
| DELETE | TRUNCATE | DROP |
|---|---|---|
| DML | DDL | DDL |
| WHERE ke saath specific rows | Saari rows | **Poori table (structure bhi)** |
| Rollback possible | Rollback nahi (mostly) | Rollback nahi |
| Slow (row-by-row log) | Fast | |
| Triggers fire | Triggers fire nahi | |

### Basic Queries
```sql
CREATE TABLE Employee (
    EmpID   INT PRIMARY KEY,
    Name    VARCHAR(50) NOT NULL,
    DeptID  INT,
    Salary  DECIMAL(10,2) CHECK (Salary > 0),
    FOREIGN KEY (DeptID) REFERENCES Department(DeptID)
);

INSERT INTO Employee VALUES (1, 'Ravi', 10, 45000);
UPDATE Employee SET Salary = 50000 WHERE EmpID = 1;
DELETE FROM Employee WHERE EmpID = 1;
ALTER TABLE Employee ADD Email VARCHAR(100);

SELECT DeptID, COUNT(*) AS Total, AVG(Salary)
FROM Employee
WHERE Salary > 20000
GROUP BY DeptID
HAVING COUNT(*) > 5
ORDER BY Total DESC;
```

**Logical execution order:** **FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT**
- **WHERE** = rows filter (group se pehle, aggregate use nahi kar sakte)
- **HAVING** = groups filter (aggregate ke saath)

### Operators
- `BETWEEN 10 AND 20` (inclusive), `IN ('A','B')`, `LIKE 'R%'` (**% = any chars, _ = single char**), `IS NULL` (`= NULL` kaam nahi karta), `AND/OR/NOT`, `DISTINCT`
- `UNION` (duplicates hataata hai), `UNION ALL` (duplicates rakhta hai), `INTERSECT`, `EXCEPT/MINUS`

### Joins
| Join | Result |
|---|---|
| **INNER JOIN** | Sirf matching rows dono tables se |
| **LEFT (OUTER) JOIN** | Left table ki saari rows + matching right (warna NULL) |
| **RIGHT (OUTER) JOIN** | Right ki saari + matching left |
| **FULL (OUTER) JOIN** | Dono ki saari rows |
| **CROSS JOIN** | **Cartesian product** (m × n rows) |
| **SELF JOIN** | Table khud se join (employee–manager) |
| **NATURAL JOIN** | Same-name columns par automatically |
| Equi join | `=` condition wala join |

```sql
SELECT e.Name, d.DeptName
FROM Employee e
LEFT JOIN Department d ON e.DeptID = d.DeptID;
```

### Subqueries
```sql
-- Second highest salary
SELECT MAX(Salary) FROM Employee
WHERE Salary < (SELECT MAX(Salary) FROM Employee);
```
- **Correlated subquery:** inner query outer ki har row ke liye chalti hai
- `EXISTS`, `ANY`, `ALL`

### Views
- **Virtual table** — stored query, data store nahi karta (materialized view karta hai)
- Use: **security** (limited columns dikhana), simplicity
```sql
CREATE VIEW HighPaid AS SELECT Name, Salary FROM Employee WHERE Salary > 80000;
```

### SQL Functions
- **Aggregate:** `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()` — `COUNT(*)` NULL bhi ginta hai, `COUNT(col)` NULL ignore
- **String:** `UPPER`, `LOWER`, `LENGTH/LEN`, `SUBSTRING`, `CONCAT`, `TRIM`, `REPLACE`
- **Numeric:** `ROUND`, `CEIL`, `FLOOR`, `ABS`, `MOD`
- **Date:** `NOW()`, `CURDATE()`, `SYSDATE`, `DATEDIFF`
- **NULL handling:** `COALESCE`, `IFNULL`, `NVL` (Oracle)
- **Window functions:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `OVER (PARTITION BY ...)`
  - Salaries 100, 90, 90, 80 → RANK: 1,2,2,**4**; DENSE_RANK: 1,2,2,**3**

### Relational Algebra (theory)
- **σ (Selection)** = rows (WHERE); **π (Projection)** = columns (SELECT cols); **⋈ (Join)**; ∪ Union; − Difference; × Cartesian product; ρ Rename; ÷ Division

---

## 5. Database Programming (PL/SQL, T-SQL)

### Stored Procedure
- Precompiled SQL statements ka named block, DB me stored
- Benefits: performance, reusability, security (direct table access ki zaroorat nahi), network traffic kam
```sql
CREATE PROCEDURE GetEmp(IN dept INT)
BEGIN
    SELECT * FROM Employee WHERE DeptID = dept;
END;
CALL GetEmp(10);
```

### Function vs Procedure
| Function | Procedure |
|---|---|
| **Value return zaroor karta hai** | Return optional (OUT parameters) |
| SELECT statement me use ho sakta hai | Nahi (CALL/EXEC se) |
| DML usually nahi | DML kar sakta hai |
| Transaction (COMMIT) nahi | Kar sakta hai |

### Trigger
- **Event** (INSERT/UPDATE/DELETE) hone par **automatically** chalne wala code
- Timing: **BEFORE / AFTER** (INSTEAD OF – views par)
- Level: row-level / statement-level
- Use: audit log, validation, auto-update
```sql
CREATE TRIGGER log_salary AFTER UPDATE ON Employee
FOR EACH ROW INSERT INTO AuditLog VALUES (OLD.EmpID, OLD.Salary, NEW.Salary, NOW());
```

### Cursor
- Result set ko **row-by-row** process karne ka pointer
- Steps: **DECLARE → OPEN → FETCH → CLOSE** (→ DEALLOCATE)
- **Implicit cursor** (auto – single DML) vs **Explicit cursor** (programmer define)

### Transactions
- **Transaction** = logical unit of work (e.g., bank transfer: A se debit + B me credit)
- **States:** Active → Partially committed → **Committed** / Failed → **Aborted**
- `BEGIN TRANSACTION; ... COMMIT;` ya `ROLLBACK;` ; `SAVEPOINT sp1; ROLLBACK TO sp1;`

---

## 6. ACID Properties
| Property | Meaning | Ensured by |
|---|---|---|
| **A**tomicity | All or nothing | Transaction manager / undo log |
| **C**onsistency | DB ek valid state se doosri valid state | Constraints, application |
| **I**solation | Concurrent transactions ek doosre ko disturb na karein | **Concurrency control** (locks) |
| **D**urability | Commit ke baad data permanent (crash ke baad bhi) | **Recovery manager / redo log** |

### Concurrency problems
- **Dirty read** (uncommitted data padhna), **Non-repeatable read** (same row do baar padha, value badal gayi), **Phantom read** (naye rows aa gaye), **Lost update**

### Isolation levels (weak → strong)
| Level | Dirty read | Non-repeatable | Phantom |
|---|---|---|---|
| Read Uncommitted | ✅ possible | ✅ | ✅ |
| **Read Committed** | ❌ | ✅ | ✅ |
| Repeatable Read | ❌ | ❌ | ✅ |
| **Serializable** | ❌ | ❌ | ❌ |

- **Locks:** Shared (S – read), Exclusive (X – write)
- **Two-Phase Locking (2PL):** growing phase → shrinking phase → serializability guarantee
- **Deadlock:** do transactions ek doosre ke lock ka wait — **Wait-for graph** me cycle; prevention: Wait-Die, Wound-Wait
- **Timestamp ordering**, MVCC (Multi-Version Concurrency Control – PostgreSQL, Oracle)

---

## 7. CAP Theorem (Basic Awareness)
- **Eric Brewer (2000)** — distributed system me teeno ek saath nahi mil sakte, **sirf 2**:
  - **C**onsistency — har node same latest data dikhaye
  - **A**vailability — har request ko response mile
  - **P**artition tolerance — network toot jaaye tab bhi system chale
- Network partition real me hota hi hai → choice **CP vs AP**
  - **CP:** MongoDB (default), HBase, Redis cluster
  - **AP:** Cassandra, CouchDB, DynamoDB
  - **CA:** traditional single-node RDBMS (no partition)

---

## 8. Database Administration

### Database Security
- **Authentication** (user login), **Authorization** (GRANT/REVOKE privileges), **Roles**
- **Principle of least privilege**
- **Encryption:** at rest (**TDE** – Transparent Data Encryption), in transit (**TLS/SSL**)
- **Auditing**, data masking, **SQL injection prevention** (**parameterized queries / prepared statements**)
```sql
GRANT SELECT, INSERT ON Employee TO clerk;
REVOKE INSERT ON Employee FROM clerk;
```

### Backup & Recovery
| Backup type | Kya backup hota hai | Restore |
|---|---|---|
| **Full** | Sab kuch | Fastest restore, most storage |
| **Incremental** | Last backup (kisi bhi type) ke baad ke changes | Full + **saare** incrementals — slow restore, kam storage |
| **Differential** | Last **full** backup ke baad ke changes | Full + **last** differential |
| Logical | SQL dump (mysqldump) | |
| Physical | Data files copy | |
| Hot (online) / Cold (offline) | | |

- **Recovery techniques:** **Log-based** (undo/redo, Write-Ahead Logging – **WAL**), **Checkpoints**, Shadow paging
- **3-2-1 rule:** 3 copies, 2 different media, 1 offsite
- Point-in-time recovery (PITR)

### Performance Optimization & Management
- Indexing, query tuning, normalization/denormalization, **partitioning** (horizontal/vertical), caching, connection pooling
- **Replication** (master–slave / primary–replica), **Sharding** (data ko multiple servers par horizontal split)
- Monitoring: slow query log, statistics update
- DBA roles: installation, user management, backup, tuning, security, upgrades

---

## 9. Database Indexing Strategies
- **Primary index** (sorted key par), **Secondary index**, **Clustered** vs **Non-clustered**
- **Dense index** (har record ke liye entry) vs **Sparse index** (kuch records ke liye)
- **Composite index** (multi-column) — **leftmost prefix rule**: index (A, B) → A ya A+B par kaam karega, sirf B par nahi
- **Covering index** — query ke saare columns index me hi → table touch nahi
- **B+ Tree** — range queries ke liye best (leaf nodes linked); **Hash index** — exact match (=) ke liye
- **Bitmap index** — low cardinality columns (gender, status) — data warehouse
- **Full-text index** — text search
- Index kab **na** banayein: chhoti tables, frequently updated columns, low selectivity

## 10. Query Optimization Basics
- **Query processing:** Parsing → Translation (relational algebra) → **Optimization** → Execution
- **Cost-based optimizer** (statistics use) vs Rule-based
- `EXPLAIN` / `EXPLAIN PLAN` → execution plan dekho
- **Tips:**
  - `SELECT *` avoid karo, sirf needed columns
  - WHERE/JOIN columns par index
  - Indexed column par function mat lagao (`WHERE YEAR(date) = 2025` → index use nahi hoga)
  - `LIKE '%abc'` (leading wildcard) index use nahi karta
  - Subquery ki jagah JOIN (often faster), `EXISTS` vs `IN`
  - Early filtering (selection pehle, join baad me)
  - LIMIT/pagination

---

## 🎯 Practice MCQs

1. RDBMS concept kisne diya? → **E.F. Codd**
2. GRANT/REVOKE kis category me? → **DCL**
3. TRUNCATE kis category me? → **DDL**
4. Transitive dependency hatane par → **3NF**
5. Primary key me NULL? → **Allowed nahi**
6. HAVING kis ke saath use hota hai? → **GROUP BY / aggregate**
7. `LIKE 'A_%'` matlab? → A se shuru, kam se kam 2 characters
8. Table me kitne clustered index? → **Sirf ek**
9. Durability kaun ensure karta hai? → **Recovery manager / logs**
10. CAP me teeno me se kitne ek saath? → **2**
11. Cassandra kis type ka DB? → **Column-family (AP)**
12. Restore ke liye Full + last backup only → **Differential**
13. CROSS JOIN of 5 rows × 4 rows = ? → **20 rows**
14. RANK vs DENSE_RANK — gap kaun chhodta hai? → **RANK**

---

**⏭️ Next:** [08_Computer_Networks_and_Licenses.md](08_Computer_Networks_and_Licenses.md)
