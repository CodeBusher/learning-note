# Relational Databases on AWS: SQL, Indexes, Transactions, RDS and Aurora

This post is for programmers who have never run a database in the cloud, and maybe have never thought hard about what a database does under the hood. We start from the question "why not just save files?", build up the relational model, SQL, primary keys, indexes, JOINs and transactions from zero, and then move to AWS: what **Amazon RDS** manages for you, how Multi-AZ and read replicas really work, and why **Aurora** is built so differently. By the end you will be able to design a small relational schema, reason about which queries will be fast or slow, deploy an Aurora PostgreSQL database with CDK, and run a production database without the classic mistakes.

## TL;DR

- A **database** is a layer of abstraction on top of the file system, the same way a file system sits on top of block storage. In exchange for forcing your data into a **schema**, it gives you fast lookups, safe concurrent access, crash recovery and a query language (**SQL**).
- Every table needs a **primary key** (one or more columns that uniquely identify a row). Lookups by primary key are fast because the database keeps a sorted structure on it. For any other column you need an **index**, almost always a **B+tree**, which turns a full table scan (O(n)) into a few page reads (O(log n)) at the cost of extra storage and slower writes.
- **JOIN** combines rows from several tables at query time. We split data across tables (**normalization**) to avoid duplicated, contradictory data; we sometimes merge it back (**denormalization**) for read speed.
- **Transactions** give **ACID** guarantees: a group of changes either all happen or none happen, even across crashes. **Isolation levels** (read committed, repeatable read, serializable) control how much concurrent transactions can see of each other, and most bugs live in the gap between them.
- **Amazon RDS** runs PostgreSQL, MySQL, MariaDB, Oracle, SQL Server and Db2 for you: provisioning, patching, backups with point-in-time restore, monitoring and failover. **Multi-AZ** is for *availability* (a synchronous standby); **read replicas** are for *read scaling* (asynchronous copies). Don't confuse them.
- **Aurora** separates compute from storage: one shared, self-healing storage volume keeps six copies across three Availability Zones, the database sends only redo-log records to it, and up to 15 replicas read the same volume. That gives faster failover, near-zero replica lag and storage that grows automatically. **Aurora Serverless v2** scales capacity up and down (now even to zero).
- Production rules: private subnets only, no public access, secrets in Secrets Manager, connection pooling (RDS Proxy) for Lambda, deletion protection, tested restores, and an index for every hot query you can name.

---

## The running example

**Crumb & Co.** is a bakery that takes custom cake orders online: customers upload a photo of the cake they want, and the bakers see the list of orders. It started with one shop and a small DynamoDB table of photo uploads. Now it has three shops, a loyalty programme and an accountant who wants a monthly revenue report. Orders have line items, line items reference cakes from a catalogue, customers have many orders, and refunds must never leave the books half-updated. That is exactly the shape of problem relational databases were invented for, and we will use it throughout.

---

## Why not just use files?

On your laptop you store everything in files, and it works fine. So why does almost every application put its data in a database?

Honestly, **you don't have to.** Everything a database does can, in principle, be done with files. A database is just a **higher layer of abstraction built on top of a file system**, in the same way that a file system is built on top of block storage (raw numbered disk blocks; see [the storage post](03-storage-s3-ebs-efs.md)):

```
   Your application        "give me order 1042 and its items"
          │
   Database engine         tables, rows, indexes, transactions, SQL
          │
   File system             files and directories (e.g. /var/lib/postgresql/16/main/base/16384/2619)
          │
   Block storage           numbered fixed-size blocks on an SSD / EBS volume
```

PostgreSQL, for example, literally stores each table as a set of files on disk. The question is not "database or files?" but "who writes the hard code that manages those files: you, or a team that has spent 30 years on it?" Try storing Crumb & Co.'s orders in a CSV file and watch what goes wrong:

| Need | With a plain file | What a database does |
|---|---|---|
| Find order 1042 | Read the file line by line until you find it: O(n) | Keeps data sorted / indexed: O(log n) |
| Two bakers update orders at the same time | Both read, both write, one change silently lost | Locks or versions rows so concurrent changes are safe |
| Power cut halfway through a write | Half-written line, corrupted file | Write-ahead log: on restart, finish or undo the change |
| "Charge the card AND mark the order paid" | If the program crashes between the two, the data contradicts itself | **Transaction**: both or neither |
| Someone writes `"twelve"` into the price column | Accepted; breaks the report next month | Schema rejects it: price is a number |
| Total revenue per shop last month | Write a custom program | One SQL query |
| Three app servers read the data | Share a file over the network, fight over locks | Clients connect over the network to one server |

The key trade-off is the last bit of the first sentence in that diagram: **a database does not let you store arbitrary data.** A file system will happily accept any bytes you give it. A relational database insists that data is **structured**: it lives in **tables**, every **row** of a table has the same well-defined set of **columns**, and each column has a type. Here is a tiny employee table we'll reuse:

| Department | Id | Name | Salary |
|---|---|---|---|
| Finance | 1 | Tom | 100 |
| Finance | 2 | Jack | 200 |
| Engineering | 1 | Tom | 500 |

That description of the table (its name, columns, their types, which columns identify a row) is called the **schema**. The schema is a restriction, but restrictions are what make optimizations possible:

- **Sorted storage → binary search.** If the database knows every row is identified by, say, `(Department, Id)`, it can keep rows sorted by that key. Finding `(Finance, 1)` becomes a binary search instead of reading every row.
- **Known types → compression and compact layout.** If the database knows `Id` is a 4-byte integer and `Department` has only a handful of distinct values, it can store them compactly (fixed-width integers, dictionary encoding of repeated strings) and use less disk and memory.
- **Known types → validation.** Bad data is rejected at the door instead of discovered in a report.

So databases are not magic; they are file-management code that is *specialized* for structured data and *optimized* for it.

**Why you can't back up a database with `cp`.** If PostgreSQL stores tables as files, why not just copy them?

Because at any moment some changes exist only in memory or in the write-ahead log, and the data files on disk may be mid-update. Copying them while the database is running gives you an inconsistent snapshot that may not even start. Use the database's own tools (`pg_dump`, physical backups with WAL archiving) or, on AWS, RDS snapshots and automated backups, which coordinate with the engine. The same reasoning is why you should never put database files on a shared network file system and point two database servers at them.

---

## The relational model, from zero

The **relational model** (Edgar Codd, 1970) is the idea behind PostgreSQL, MySQL, Oracle, SQL Server and friends. Its vocabulary:

| Term | Everyday name | Meaning |
|---|---|---|
| **Relation** | Table | A set of rows with the same columns |
| **Tuple** | Row / record | One entry, e.g. one order |
| **Attribute** | Column / field | One named, typed property, e.g. `total_cents` |
| **Schema** | Table definition | Names and types of columns, keys, constraints |
| **Database** | Database | A named collection of tables (and other objects) |

A database typically has many tables, and each table has its own schema. The schema defines column names and types, and also the table's **primary key**, its **indexes**, and **constraints** (rules the data must obey).

### Data types worth knowing

| Kind | PostgreSQL types | Notes |
|---|---|---|
| Integers | `smallint`, `integer`, `bigint` | Use `bigint` for IDs that may exceed 2 billion |
| Exact decimals | `numeric(10,2)` | Money. **Never** `float` for money (0.1 + 0.2 ≠ 0.3). Many teams store integer cents instead |
| Text | `text`, `varchar(n)` | In PostgreSQL `text` is fine; `varchar(n)` only adds a length check |
| Time | `timestamptz`, `date` | Prefer `timestamptz` (stored in UTC) |
| Boolean | `boolean` | |
| Identifiers | `uuid` | Globally unique IDs generated without a central counter |
| Semi-structured | `jsonb` | Schemaless documents *inside* a relational table |

Notice that our employee table had salaries like `$100` in the original spreadsheet. Stored as text, `'$1000' < '$500'` is *true* (string comparison goes character by character, and `'1' < '5'`). Storing salary as a number is not pedantry; it's what makes `ORDER BY salary` and `MAX(salary)` correct.

### Constraints

| Constraint | Example | Guarantees |
|---|---|---|
| `NOT NULL` | `email text NOT NULL` | The value must be present |
| `UNIQUE` | `UNIQUE (email)` | No two rows share the value |
| `PRIMARY KEY` | `PRIMARY KEY (id)` | `UNIQUE` + `NOT NULL`; *the* identity of the row |
| `FOREIGN KEY` | `customer_id bigint REFERENCES customers(id)` | The referenced row must exist (**referential integrity**) |
| `CHECK` | `CHECK (total_cents >= 0)` | An arbitrary condition holds |

Constraints are your last line of defence against bugs in application code. Code changes every week; constraints keep holding.

**A note on NULL.**

`NULL` means "unknown / not applicable", not zero and not empty string. It follows **three-valued logic**: `NULL = NULL` is not true, it is `NULL` (unknown). That's why you must write `WHERE phone IS NULL`, not `WHERE phone = NULL`, and why `NOT IN (subquery)` returns nothing if the subquery contains a `NULL`. Aggregates like `SUM` and `AVG` skip nulls; `COUNT(*)` counts rows while `COUNT(phone)` counts non-null phones.

---

## SQL: talking to a relational database

You interact with tables through **SQL (Structured Query Language)**. SQL is **declarative**: you describe *what* result you want, and the database's **query planner** decides *how* to get it (which index to use, in what order to join tables). That separation is the source of SQL's power and of most performance surprises.

SQL statements fall into a few families:

| Family | Statements | Purpose |
|---|---|---|
| **DDL** (data definition) | `CREATE`, `ALTER`, `DROP` | Define schema: tables, indexes |
| **DML** (data manipulation) | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Read and change rows |
| **TCL** (transaction control) | `BEGIN`, `COMMIT`, `ROLLBACK` | Group statements into transactions |
| **DCL** (data control) | `GRANT`, `REVOKE` | Permissions inside the database |

### Creating and filling a table

```sql
CREATE TABLE employees (
    department text    NOT NULL,
    id         integer NOT NULL,
    name       text    NOT NULL,
    salary     numeric(12,2) NOT NULL CHECK (salary >= 0),
    PRIMARY KEY (department, id)
);

INSERT INTO employees (department, id, name, salary) VALUES
    ('Finance',     1, 'Tom',  100),
    ('Finance',     2, 'Jack', 200),
    ('Engineering', 1, 'Tom',  500);
```

### Reading: SELECT

The most common SQL statement finds rows matching conditions. "Find the name of the employee with id 1 in Finance":

```sql
SELECT name
FROM employees
WHERE id = 1 AND department = 'Finance';
```

(Note: standard SQL uses single quotes for strings. Double quotes are for identifiers such as column names.)

The full shape of a `SELECT`, with the order in which the database *logically* evaluates each clause:

```sql
SELECT   department, COUNT(*) AS headcount, AVG(salary) AS avg_salary   -- 5. pick/compute output columns
FROM     employees                                                      -- 1. which table(s)
WHERE    salary > 50                                                    -- 2. filter rows
GROUP BY department                                                     -- 3. form groups
HAVING   COUNT(*) >= 1                                                  -- 4. filter groups
ORDER BY avg_salary DESC                                                -- 6. sort
LIMIT    10;                                                            -- 7. keep the first N
```

Knowing that order explains several classic errors: you can't use a `SELECT` alias inside `WHERE` (it doesn't exist yet at step 2), and you can't filter on `COUNT(*)` in `WHERE` (groups don't exist yet; use `HAVING`).

> **Q&A — WHERE or HAVING?**
>
> `WHERE` filters **individual rows before** grouping; `HAVING` filters **groups after** aggregation. "Orders over £50" is a `WHERE total > 50`. "Customers with more than 5 orders" is `GROUP BY customer_id HAVING COUNT(*) > 5`. If a condition doesn't involve an aggregate, put it in `WHERE`: it throws rows away earlier and can use an index.

### Changing data

```sql
UPDATE employees SET salary = salary * 1.05 WHERE department = 'Finance';
DELETE FROM employees WHERE department = 'Engineering' AND id = 1;
```

An `UPDATE` or `DELETE` without a `WHERE` clause affects **every row**. Most engineers do this once in their career. Run destructive statements inside a transaction (`BEGIN; ... ;` check the row count, then `COMMIT` or `ROLLBACK`) and never on production by hand if you can avoid it.

You can practise everything in this section with a local PostgreSQL (`docker run -e POSTGRES_PASSWORD=pw -p 5432:5432 postgres:16`) or in the lab later in this post.

---

## Primary keys: the identity of a row

Look at the employee table again. `Id` alone does **not** identify a row: there is a Tom with id 1 in Finance *and* a Tom with id 1 in Engineering. Ids are only unique *within* a department. To identify a row uniquely you need a **set** of columns, `{Department, Id}`.

A **primary key** is a set of one or more columns whose values uniquely identify each row in a table. It's specified when the table is created (`PRIMARY KEY (department, id)` above). A key with more than one column is a **composite key**.

There may be several column sets that *could* serve as the key: these are **candidate keys**. `{Department, Name}` would also work for our three rows, but only as long as no department ever hires a second Tom, which is not a rule you can promise. A good primary key is:

- **Unique and never null**: enforced by the database.
- **Stable**: it never changes. Emails and phone numbers change; don't use them as primary keys.
- **Small**: it gets copied into every index and every foreign key that refers to it.

That leads to the **natural vs surrogate key** decision:

| | **Natural key** | **Surrogate key** |
|---|---|---|
| What | Real-world data: `(department, badge_no)`, ISBN, country code | Meaningless generated ID: `bigint GENERATED ALWAYS AS IDENTITY` or `uuid` |
| Pros | Meaningful, no extra column | Stable, small, never needs to change |
| Cons | Real-world "unique" data often turns out not to be | Need a separate `UNIQUE` constraint for the natural uniqueness rule |
| Typical use | Lookup tables (currencies, countries) | Almost everything else |

Most production schemas use surrogate keys plus `UNIQUE` constraints on the natural identifiers.

> **Q&A — Sequential integer IDs or UUIDs?**
>
> Sequential `bigint` identities are small (8 bytes) and insert at the "right edge" of the B+tree, which is cache-friendly. But they leak information (order 1042 tells a competitor your volume) and need a single counter. Random **UUIDv4** values (16 bytes) can be generated anywhere, which suits distributed systems and offline mobile clients, but random inserts scatter across the whole index and hurt cache efficiency on large tables. **UUIDv7** (time-ordered UUIDs, standardized in RFC 9562) gives you most of both: generated anywhere, yet roughly sequential. A common pattern is an internal `bigint` key plus a public UUID for URLs.

### How the database uses the primary key

The database maintains a sorted structure on the primary key so that "find `(Finance, 1)`" is a search through a sorted structure, not a scan. Exactly *how* differs by engine:

- **MySQL InnoDB** and **SQL Server** (by default) store the table itself *as* a B+tree sorted by the primary key: a **clustered index**. The rows physically live in primary-key order.
- **PostgreSQL** stores rows in an unordered **heap** file and builds a separate B+tree index on the primary key that points to row locations.

Either way, lookup by primary key costs O(log n). But what about this query?

```sql
SELECT name, id, department FROM employees WHERE name = 'Tom';
```

Nothing is sorted by `name`, so the database has no choice but to read every row and check it: a **sequential scan** (also called a full table scan). With three rows that's nothing. With 50 million rows it's seconds of disk I/O, on *every* call. To search efficiently on columns that aren't the primary key, databases provide **indexes**.

---

## Indexes: how databases find rows fast

### The idea

An **index** is a separate data structure, maintained automatically by the database, that maps values of one or more columns to the rows containing them, kept in sorted order. It's the index at the back of a book: instead of reading every page for "B-tree", you look up "B-tree → pages 112, 140".

```sql
CREATE INDEX employees_name_idx ON employees (name);
```

After this, `WHERE name = 'Tom'` walks the index to find the matching entries and fetches only those rows.

### Under the hood: the B+tree

Nearly every relational index is a **B+tree**, a balanced *N*-way search tree designed for disks. A binary search tree has 2 children per node, so finding one of a billion keys takes about 30 steps, and each step could be a separate disk read. A B+tree instead makes each node one **page** (8 KB in PostgreSQL, 16 KB in InnoDB) holding hundreds of keys, so each node has hundreds of children:

```
                         ┌───────────────────────────┐
  root (1 page)          │   Hank  │  Pete           │
                         └───┬─────────┬─────────┬───┘
                  ┌──────────┘         │         └───────────┐
         ┌────────▼───────┐   ┌────────▼───────┐   ┌─────────▼──────┐
 inner   │ Ann │ Dee │ Fay│   │ Jack│ Lin │ Ned│   │ Sue │ Tom │ Zed│   ...hundreds of keys per page
         └──┬─────┬─────┬─┘   └──┬─────┬─────┬─┘   └──┬─────┬─────┬─┘
            ▼     ▼     ▼        ▼     ▼     ▼        ▼     ▼     ▼
 leaves   [Ann→row ptrs]⇄[Dee→…]⇄ … ⇄[Jack→(Finance,2)]⇄ … ⇄[Tom→(Finance,1),(Engineering,1)]⇄ …
          (sorted, and linked left-to-right for range scans)
```

Key properties:

- **Huge fan-out, tiny height.** With ~500 keys per page, three levels index 500³ ≈ 125 million rows and four levels index ~62 billion. The root and inner pages are hot, so they stay in the database's memory cache (the **buffer pool** / shared buffers). A lookup is typically **one or two actual disk reads**.
- **Leaves are sorted and linked.** That makes **range queries** (`WHERE created_at BETWEEN … AND …`, `ORDER BY name LIMIT 20`) efficient: find the start, then walk sideways.
- **Always balanced.** Inserts that overflow a page **split** it and push a key up; the tree grows from the root, so every leaf is at the same depth and worst-case lookups stay O(log n).

### Composite indexes and the leftmost-prefix rule

An index can cover several columns, sorted by the first, then by the second within ties, like a phone book sorted by (last name, first name):

```sql
CREATE INDEX orders_shop_created_idx ON orders (shop_id, created_at);
```

| Query | Uses the index? |
|---|---|
| `WHERE shop_id = 3` | Yes (leftmost column) |
| `WHERE shop_id = 3 AND created_at > now() - interval '7 days'` | Yes, both columns: an equality then a range |
| `WHERE shop_id = 3 ORDER BY created_at DESC LIMIT 20` | Yes, and avoids a sort |
| `WHERE created_at > now() - interval '7 days'` | Usually not efficiently: the phone book isn't sorted by first name |

Rule of thumb for column order: **equality columns first, then the range or sort column.** Our employee table's primary key `(department, id)` follows the same rule, which is why `WHERE id = 1` alone can't use it efficiently.

A **covering index** contains every column a query needs, so the database never touches the table (an **index-only scan**). In PostgreSQL: `CREATE INDEX … ON orders (customer_id) INCLUDE (status, total_cents);`.

### The costs of indexes

Indexes are not free, which is why you don't index every column:

| Cost | Why |
|---|---|
| **Slower writes** | Every `INSERT`, every `DELETE`, and every `UPDATE` of an indexed column must also update every affected index. Ten indexes ≈ eleven structures to change per insert. |
| **Storage and memory** | Each index is a full sorted copy of its columns plus pointers. Indexes compete with table data for the buffer pool. |
| **Planner doesn't always use them** | If a condition matches a large fraction of rows (low **selectivity**, e.g. `WHERE is_active = true` on a table where 95% are active), reading the whole table sequentially is cheaper than millions of random index hops, and the planner will (correctly) skip the index. |
| **Easily defeated** | `WHERE lower(email) = 'a@b.com'` cannot use a plain index on `email`; create an **expression index** on `lower(email)`. Similarly, `LIKE '%cake'` can't use a B+tree; `LIKE 'cake%'` can (with the right operator class/collation). |

The discipline is: **list the queries your application actually runs, then index for those.** Then verify with `EXPLAIN`:

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 42;
-- Before index:  Seq Scan on orders  (rows=… ) Execution Time: 812.4 ms
-- After index:   Index Scan using orders_customer_id_idx on orders  Execution Time: 0.09 ms
```

You'll do exactly this in the lab.

Other index types exist for other shapes of data: **hash** indexes (equality only), **GIN** (inside `jsonb` documents, arrays, full-text search), **GiST** (geometric and range types, e.g. "shops within 5 km"), and **BRIN** (tiny indexes for huge append-only tables that are naturally ordered by time).

> **Q&A — Primary key, unique constraint, or index: what's the difference?**
>
> An **index** is a physical data structure for speed. A **unique constraint** is a logical rule ("no duplicates"), which databases enforce by building a unique index. A **primary key** is the one unique, non-null constraint you designate as the row's identity (and, in InnoDB, the clustered index that orders the table). So every primary key and unique constraint comes with an index, but most indexes are not constraints at all; they exist purely for performance.

> **Q&A — Clustered or secondary index?**
>
> A **clustered** index *is* the table: leaf pages hold the full rows, sorted by the key (InnoDB's primary key). There can be only one. A **secondary** index holds the indexed columns plus a pointer to the row. In InnoDB that pointer is the primary key value, so a secondary-index lookup is two B+tree searches, and a fat primary key makes every secondary index fatter. In PostgreSQL every index, including the primary key, is secondary and points at a heap location.

---

## JOINs: querying across tables

Most SQL operations work on one table. The interesting one is **JOIN**, which combines rows from two or more tables. Suppose a second table records where each employee works:

| Department | Id | Region |
|---|---|---|
| Finance | 1 | Sunnyvale |
| Finance | 2 | Mountain View |
| Engineering | 1 | Mountain View |

```sql
CREATE TABLE employee_locations (
    department text    NOT NULL,
    id         integer NOT NULL,
    region     text    NOT NULL,
    PRIMARY KEY (department, id),
    FOREIGN KEY (department, id) REFERENCES employees (department, id)
);
```

A JOIN matches rows from both tables using a condition, here "same department and same id":

```sql
SELECT e.department, e.id, e.name, e.salary, l.region
FROM employees e
JOIN employee_locations l
  ON e.department = l.department AND e.id = l.id;
```

Conceptually this produces one intermediate table, and any other SQL operation (filter, group, sort) can then be applied to it:

| department | id | name | salary | region |
|---|---|---|---|---|
| Finance | 1 | Tom | 100 | Sunnyvale |
| Finance | 2 | Jack | 200 | Mountain View |
| Engineering | 1 | Tom | 500 | Mountain View |

### A worked example: highest-paid person per region

"Find the name of the highest-paid person in each region" needs `name`, `salary` and `region`, so it needs both tables. A tempting query is:

```sql
-- WRONG: not valid standard SQL
SELECT name, MAX(salary) FROM employees e JOIN employee_locations l USING (department, id)
GROUP BY region;
```

After `GROUP BY region` each output row represents a *group* of employees; `name` isn't aggregated, so which name should it show? PostgreSQL rejects this ("column e.name must appear in the GROUP BY clause or be used in an aggregate function"); MySQL rejects it by default too (`ONLY_FULL_GROUP_BY`), and older MySQL would return an *arbitrary* name from the group, a silent bug. The correct tool is a **window function**, which computes over a group without collapsing it:

```sql
SELECT region, name, salary
FROM (
    SELECT l.region, e.name, e.salary,
           RANK() OVER (PARTITION BY l.region ORDER BY e.salary DESC) AS rnk
    FROM employees e
    JOIN employee_locations l USING (department, id)
) ranked
WHERE rnk = 1;
```

| region | name | salary |
|---|---|---|
| Mountain View | Tom | 500 |
| Sunnyvale | Tom | 100 |

`RANK()` keeps ties (two people with the same top salary both appear); use `ROW_NUMBER()` to pick exactly one.

### Kinds of JOIN

| JOIN | Returns | Crumb & Co. example |
|---|---|---|
| `INNER JOIN` (or just `JOIN`) | Only rows with a match on both sides | Orders together with their customer |
| `LEFT [OUTER] JOIN` | All rows from the left; right-side columns `NULL` if no match | All customers, including those who never ordered |
| `RIGHT [OUTER] JOIN` | Mirror of LEFT | Rarely used; rewrite as LEFT |
| `FULL [OUTER] JOIN` | All rows from both, matched where possible | Reconciling payments against orders |
| `CROSS JOIN` | Every combination (Cartesian product) | Every shop × every cake for a price grid |

> **Q&A — INNER JOIN or LEFT JOIN?**
>
> Ask: "should a row disappear if it has no partner?" Listing *orders with their customer name*: every order has a customer, so `INNER JOIN`. Listing *customers with their order count*: customers with zero orders must still appear, so `LEFT JOIN customers → orders` and `COUNT(o.id)` (which counts only non-null matches, giving 0). A classic bug is to `LEFT JOIN` and then add `WHERE o.status = 'paid'`, which throws away the null rows and silently turns it back into an inner join; put that condition in the `ON` clause instead.

### How the database executes a JOIN

The planner chooses among three algorithms, based on table sizes, indexes and statistics:

| Algorithm | How | Good when |
|---|---|---|
| **Nested loop** | For each row of the outer table, look up matches in the inner table (ideally via an index) | Outer side is small and the inner side has an index on the join key |
| **Hash join** | Build an in-memory hash table on the smaller input, stream the larger one through it | Large, unsorted inputs; equality conditions |
| **Merge join** | Sort both inputs on the join key (or read them sorted from indexes), then zip them together | Both sides already sorted; very large inputs |

This is why **foreign-key columns should almost always be indexed** (`orders.customer_id`, `order_items.order_id`): it makes the nested-loop plan cheap and makes deleting a parent row fast. PostgreSQL does *not* create these indexes automatically.

### Why split data across tables at all? Normalization

If JOINs cost work, why not keep everything in one giant table? Look at what happens if Crumb & Co. stores orders like this:

| order_id | customer_email | customer_phone | shop_name | shop_address | cake | price |
|---|---|---|---|---|---|---|
| 1001 | ana@x.com | 555-0101 | Riverside | 1 River St | Lemon drizzle | 30 |
| 1002 | ana@x.com | 555-0101 | Riverside | 1 River St | Red velvet | 45 |
| 1003 | ana@x.com | 555-0199 | Hilltop | 9 Hill Rd | Lemon drizzle | 32 |

Ana's phone number is stored three times, and two of the copies already disagree. That's an **update anomaly**. Deleting order 1003 would also delete the only record of the Hilltop shop's address (**deletion anomaly**). And you can't add a new shop until it has an order (**insertion anomaly**).

**Normalization** is the process of splitting tables so that **each fact is stored exactly once**, and relationships are expressed with keys:

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    SHOPS ||--o{ ORDERS : fulfils
    ORDERS ||--|{ ORDER_ITEMS : contains
    CAKES ||--o{ ORDER_ITEMS : "appears in"
    CUSTOMERS {
        bigint id PK
        text email UK
        text phone
    }
    SHOPS {
        bigint id PK
        text name
        text address
    }
    CAKES {
        bigint id PK
        text name
        int base_price_cents
    }
    ORDERS {
        bigint id PK
        bigint customer_id FK
        bigint shop_id FK
        text status
        timestamptz created_at
    }
    ORDER_ITEMS {
        bigint order_id PK,FK
        int line_no PK
        bigint cake_id FK
        int qty
        int price_cents
    }
```

The **normal forms** formalize this. In one line each: **1NF**, every column holds a single value (no comma-separated lists); **2NF**, no column depends on just *part* of a composite key; **3NF**, no column depends on another non-key column (shop address depends on the shop, not on the order). "Every non-key column depends on the key, the whole key, and nothing but the key."

Notice that `order_items.price_cents` duplicates the cake's price on purpose. It records the price *at the time of the order*, which is a different fact from today's catalogue price. Good normalization is about facts, not about mechanically removing every repeated value.

There is also a physical benefit. Relational databases usually store data **row by row**, so reading one column of a row means reading the page that holds the whole row. At Amazon scale a customer might have hundreds of attributes; if they all live in one wide table, a query that wants only the shipping address still drags every other column through memory. Splitting rarely-used attributes into separate tables keeps the hot rows small.

> **Q&A — Normalize or denormalize?**
>
> Normalize by default: it keeps data correct and the schema flexible for queries you haven't thought of yet. **Denormalize** (store a derived or duplicated value) when a specific, measured read path is too slow and you can keep the copy consistent, e.g. an `orders.total_cents` column updated in the same transaction as the line items, or a nightly summary table for the revenue dashboard. The cost of denormalization is that *you* now own keeping copies in sync. NoSQL databases like DynamoDB push you to denormalize from the start because they have no JOIN; see [the DynamoDB post](10-nosql-dynamodb.md).

---

## Transactions and ACID

Here is the textbook example. A bank has an `accounts` table `(user_id, balance)` and a `transfers` table `(transfer_id, from_user, to_user, amount, created_at)`. When user A sends $10 to user B, three things must happen:

1. Subtract $10 from A's balance.
2. Add $10 to B's balance.
3. Record the transfer.

If the server crashes after step 1, $10 has vanished. It is never acceptable for only some of these to happen. A **transaction** groups statements so they succeed or fail **as a unit**:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 10 WHERE user_id = 'A' AND balance >= 10;
-- application checks that exactly 1 row was updated, otherwise ROLLBACK (insufficient funds)
UPDATE accounts SET balance = balance + 10 WHERE user_id = 'B';
INSERT INTO transfers (from_user, to_user, amount, created_at) VALUES ('A', 'B', 10, now());
COMMIT;
```

Transactions provide four guarantees, remembered as **ACID**:

| Letter | Guarantee | How engines implement it |
|---|---|---|
| **Atomicity** | All statements take effect, or none do. A crash or `ROLLBACK` undoes partial work. | Every change is first written to a **write-ahead log (WAL)** / redo log; uncommitted changes are discarded or undone on recovery. |
| **Consistency** | The transaction moves the database from one valid state to another: constraints (`CHECK balance >= 0`, foreign keys) hold at commit. | Constraint checks. (Mostly the application's job: the DB can't know your business rules unless you encode them as constraints.) |
| **Isolation** | Concurrent transactions don't see each other's half-finished work; the result is as if they ran one at a time (to a degree set by the **isolation level**). | Locks and/or **MVCC** (multi-version concurrency control): writers create new row versions, readers see a consistent snapshot. |
| **Durability** | Once `COMMIT` returns, the change survives a crash or power loss. | The WAL record is flushed to durable storage (`fsync`) before `COMMIT` returns. On AWS, replication to a standby or to Aurora's storage quorum adds durability beyond one disk. |

The WAL deserves one more sentence because it shows up again in Aurora: the database never modifies data pages in place *first*. It appends a description of the change to a sequential log, flushes the log, and only later writes the changed pages lazily. After a crash, it replays the log. Sequential log writes are fast; random page writes can be deferred and batched.

> **Q&A — Is the "C" in ACID the same as the "C" in CAP?**
>
> No, and the shared letter causes endless confusion. ACID **consistency** means "your invariants and constraints hold". CAP **consistency** (more precisely *linearizability*) is about replicas in a distributed system: does every read see the latest write? A single-node PostgreSQL is ACID-consistent; whether its *read replicas* are CAP-consistent is a different question (they aren't; replication is asynchronous). Consistency models for replicated data are the subject of [the distributed data post](11-distributed-data.md).

### Isolation levels: what concurrent transactions may see

Full isolation (**serializable**: as if transactions ran one after another) is expensive, so SQL defines weaker **isolation levels** that allow some anomalies in exchange for concurrency:

| Anomaly | What happens |
|---|---|
| **Dirty read** | You read another transaction's uncommitted change, which may later be rolled back. |
| **Non-repeatable read** | You read a row twice in one transaction and get different values, because someone committed in between. |
| **Phantom read** | You run the same `WHERE` query twice and new rows appear. |
| **Lost update** | Two transactions read a value, both compute a new one, both write; one update is lost. |
| **Write skew** | Two transactions each check a condition ("at least one baker on shift"), both see it holds, and each makes a change that together violates it. |

| Level | Dirty read | Non-repeatable read | Phantom | Notes |
|---|---|---|---|---|
| Read uncommitted | possible (not in PostgreSQL) | possible | possible | PostgreSQL treats it as read committed |
| **Read committed** | no | possible | possible | Default in PostgreSQL, Oracle, SQL Server |
| **Repeatable read** | no | no | possible per SQL standard; no in PostgreSQL | Default in MySQL InnoDB. In PostgreSQL this is **snapshot isolation**: prevents lost updates, still allows write skew |
| **Serializable** | no | no | no | PostgreSQL uses SSI: transactions may fail with a serialization error and must be **retried** |

What this means in practice:

- The most common real bug is the **lost update** under read committed: "read balance in the app, add 10, write it back". Fix it with an atomic statement (`SET balance = balance + 10`), a row lock (`SELECT … FOR UPDATE`), or **optimistic concurrency** (a `version` column: `UPDATE … SET …, version = version + 1 WHERE id = $1 AND version = $2` and retry if 0 rows changed).
- If you choose `SERIALIZABLE`, your code **must** retry transactions that fail with serialization errors.
- Keep transactions **short**. A transaction left open (e.g. while calling a payment API) holds locks and, in PostgreSQL, stops vacuum from cleaning up old row versions.

> **Q&A — Read committed or repeatable read?**
>
> Under **read committed**, each *statement* sees data committed before that statement began, so two `SELECT`s in the same transaction can disagree. Under **repeatable read**, the whole *transaction* sees one snapshot taken at its first statement. Use read committed (the PostgreSQL default) for typical web requests made of one or two statements; use repeatable read for reports that must be internally consistent across many queries (e.g. a revenue report whose totals and line items must agree); use serializable when correctness depends on invariants spanning several rows, and add retries.

Transactions spanning **several databases or services** are a whole other problem; ACID stops at the database boundary. See [distributed transactions and sagas](15-distributed-transactions-sagas.md).

---

## Relational or not?

The relational model is not the only one. **NoSQL** databases such as DynamoDB trade JOINs, ad-hoc queries and (some) transactional power for predictable performance at any scale. The decision is covered properly in [the DynamoDB post](10-nosql-dynamodb.md); the short version:

| Choose relational (RDS/Aurora) when… | Consider NoSQL (DynamoDB) when… |
|---|---|
| You need JOINs and ad-hoc queries you can't predict today | You know your access patterns up front and they're mostly key lookups |
| You need multi-row, multi-table transactions everywhere | You need consistent single-digit-millisecond latency at very high, spiky scale |
| Your team and tools (ORMs, BI tools) expect SQL | Your schema evolves quickly, item by item |
| You have no strong reason otherwise (the safe default) | You want zero servers, zero connection management, pay-per-request |

Large systems often use both: Crumb & Co.'s orders and payments in Aurora; its high-traffic "where is my cake?" tracking page in DynamoDB.

---

## Running relational databases on AWS: Amazon RDS

You can run PostgreSQL yourself on an EC2 virtual machine (see [the EC2 post](05-compute-ec2.md)). You'd then own installing it, patching the OS and the database, configuring replication, taking and testing backups, detecting failures and failing over at 3 a.m. **Amazon RDS (Relational Database Service)** is a **managed database service**: you choose the engine, size and options; AWS runs the server.

### Who does what

| Task | Self-managed on EC2 | Amazon RDS |
|---|---|---|
| Hardware, host OS, OS patching | You (hardware: AWS) | AWS |
| Install database, apply minor-version patches | You | AWS, in your **maintenance window** (or automatically if enabled) |
| Backups, point-in-time restore | You | AWS (automated) |
| Replication and failover | You | AWS (Multi-AZ, read replicas: a few settings) |
| Monitoring basics | You | Built in (CloudWatch metrics, Enhanced Monitoring, Database Insights) |
| **Schema design, indexes, queries** | You | **Still you** |
| **Network access, users, encryption choices** | You | **Still you** |
| OS shell / superuser access | Yes | No (RDS Custom exists for Oracle and SQL Server if you truly need it) |

That bottom part is the **shared responsibility model** (from [the fundamentals post](01-cloud-and-aws-fundamentals.md)) applied to databases: AWS makes the database *run*; you make it *fast and safe*.

### Engines

At the time of writing RDS supports **PostgreSQL, MySQL, MariaDB, Oracle, Microsoft SQL Server and IBM Db2**, plus **Aurora** (MySQL- and PostgreSQL-compatible), which is technically part of RDS but architecturally very different (next section). For new applications without legacy constraints, PostgreSQL is the most common choice; Oracle and SQL Server carry licence costs (license-included or bring-your-own).

### The building blocks of an RDS database

```mermaid
flowchart LR
    subgraph VPC["VPC (your private network)"]
        subgraph AZa["AZ a — private subnet"]
            P[(Primary DB instance)]
        end
        subgraph AZb["AZ b — private subnet"]
            S[(Standby, Multi-AZ)]
        end
        App[App / Lambda in VPC] -- "port 5432, allowed by security group" --> P
        P -. synchronous replication .-> S
    end
    P -- automated backups + logs --> S3[(S3, AWS-managed)]
```

| Component | What it is |
|---|---|
| **DB instance** | One database server. Its **instance class** sets CPU and memory: burstable `db.t4g.*` for dev/small, general-purpose `db.m7g.*`, memory-optimized `db.r7g.*` for large working sets (`g` = AWS Graviton ARM processors, usually the best price/performance). |
| **Storage** | EBS volumes under the hood: **gp3** (general purpose; baseline 3,000 IOPS, configurable IOPS/throughput) or **io2 Block Express** (provisioned IOPS, high and consistent). **Storage autoscaling** grows the volume when free space runs low. Storage can grow but not shrink. |
| **DB subnet group** | Which subnets (at least two AZs) RDS may place instances in. Use **private** subnets. |
| **Security group** | The firewall: allow the database port only *from the application's security group* (see [the VPC post](04-networking-vpc.md)). |
| **Endpoint** | A DNS name like `crumb.abc123.us-east-1.rds.amazonaws.com`. Always connect by name: on failover the name moves to a new IP. |
| **Parameter group** | Engine configuration (`max_connections`, `work_mem`, `log_min_duration_statement`…). Default groups can't be edited; create your own. Some changes need a reboot. |
| **Option group** | Engine add-ons (mainly Oracle/SQL Server/MySQL features). |
| **Master user + password** | The initial admin. Let RDS manage it in **Secrets Manager** (`ManageMasterUserPassword`) with automatic rotation. |

### High availability: Multi-AZ

A single DB instance lives in one Availability Zone (AZ, an independent data centre group within a region). If that AZ, host or disk fails, your database is down. **Multi-AZ** fixes that. RDS offers two flavours:

| | **Multi-AZ DB instance** (classic) | **Multi-AZ DB cluster** |
|---|---|---|
| Layout | 1 primary + 1 **standby** in another AZ | 1 writer + **2 readable standbys** in 3 AZs |
| Replication | Synchronous, at the storage level | Semi-synchronous, engine log replication (commit waits for at least one standby) |
| Standby readable? | **No**: it only waits to take over | Yes, via a reader endpoint |
| Typical failover | 60–120 seconds | Typically under 35 seconds |
| Engines | All RDS engines | MySQL and PostgreSQL |

On failure (host, AZ, storage) or during some maintenance, RDS promotes the standby and points the endpoint's DNS name at it. Your application sees connections drop, and must **reconnect**; good drivers and pools handle that, but test it (`aws rds reboot-db-instance --force-failover`). Because commits wait for the standby, Multi-AZ adds a little write latency and doubles instance cost. It's the default for anything in production.

### Read scaling: read replicas

A **read replica** is a separate DB instance that receives changes from the primary **asynchronously** and serves read-only queries on its own endpoint. At the time of writing you can create up to 15 read replicas for RDS for MySQL, MariaDB and PostgreSQL, in the same region or another region, and replicas can themselves be Multi-AZ.

Use them to offload reporting queries and read-heavy pages. Remember they are **asynchronous**: a replica can lag seconds behind (watch the `ReplicaLag` metric), so a user who just placed an order and is redirected to a page served by a replica might not see it. That is the **read-your-writes** problem, covered in [the distributed data post](11-distributed-data.md). A replica can also be **promoted** to a standalone database, which is a common disaster-recovery and migration technique.

> **Q&A — Multi-AZ standby or read replica?**
>
> | | Multi-AZ standby (instance) | Read replica |
> |---|---|---|
> | Purpose | **Availability**: survive a failure | **Scale reads** (and DR in another region) |
> | Replication | Synchronous: no committed data lost on failover | Asynchronous: may lag, may lose recent writes if promoted |
> | Serves traffic? | No | Yes, read-only, own endpoint |
> | Failover | Automatic, same endpoint | Manual promotion, new endpoint |
>
> They solve different problems, and production databases often have both. (Aurora blurs the line: its replicas are also failover targets; see below.)

### Backups and restore

RDS gives you two kinds of backup, both stored in S3 (managed by AWS, not visible in your buckets):

- **Automated backups.** A daily snapshot taken during your **backup window**, plus the transaction logs uploaded every few minutes. Together they allow **point-in-time recovery (PITR)** to any second within the **retention period** (1–35 days; 0 disables backups, don't), typically up to about the last five minutes. They're deleted when the retention period passes or (by default) when you delete the instance.
- **Manual snapshots.** Taken whenever you ask, kept **until you delete them**, can be copied to other regions or shared with other accounts. Use them before risky changes and for long-term retention (or use **AWS Backup** to automate this policy across services).

Two facts surprise people: **a restore always creates a new DB instance** (with a new endpoint; you repoint the app), and backup storage up to the size of your provisioned database storage is included at no extra charge in each region, with more billed per GB-month.

> **Q&A — Automated backup or manual snapshot?**
>
> **Automated backups** are for "undo the last few days": continuous, PITR to the second, but they expire. **Manual snapshots** are for "keep this exact state": a single point in time, kept until you delete them, survive deleting the instance, and can be copied cross-region/cross-account. A healthy setup uses automated backups (7–35 days) *plus* scheduled snapshots copied to another region or account for disaster recovery and ransomware protection. A backup you have never restored is a hope, not a backup: practise restores.

### Connections, RDS Proxy and Lambda

Each PostgreSQL connection is a server process using several MB of memory, and `max_connections` is sized from instance memory. A traditional app server holds a small **connection pool** and reuses connections. AWS Lambda breaks that model: 500 concurrent invocations can mean 500 new connections, each with a TLS + authentication handshake, which can exhaust the database. **RDS Proxy** is a managed connection pooler between your app and the database: it multiplexes many client connections onto few database connections, retrieves credentials from Secrets Manager, supports IAM authentication, and keeps client connections open during failover, cutting failover disruption. Use it with Lambda and other bursty clients (see [the serverless post](07-serverless-and-microservices.md)). The **RDS Data API** (an HTTPS API for running SQL, available for Aurora) is another way to avoid connection management entirely; the lab uses it.

### Other features worth knowing

- **Encryption at rest** with AWS KMS: enable at creation (you can't simply turn it on for an existing unencrypted instance; you copy an encrypted snapshot and restore). Snapshots, replicas and backups inherit it. **In transit**: require TLS (`rds.force_ssl=1` for PostgreSQL). Details in [security in depth](18-security-in-depth.md).
- **IAM database authentication**: log in with a short-lived token generated from IAM credentials instead of a password ([IAM post](02-iam.md)).
- **Blue/Green Deployments**: RDS creates a synchronized copy ("green"), you upgrade or change it, then switch over in about a minute. The safe way to do major-version upgrades.
- **Monitoring**: CloudWatch metrics (`CPUUtilization`, `FreeableMemory`, `DatabaseConnections`, `ReadIOPS`/`WriteIOPS`, `FreeStorageSpace`, `ReplicaLag`), **Enhanced Monitoring** (OS-level metrics), and **CloudWatch Database Insights**, which builds on Performance Insights to show which SQL statements are consuming database load. See [observability](16-observability.md).
- **Deletion protection** and **final snapshot on delete**: switch both on for production.
- **Extended Support**: when a major engine version reaches end of standard support, RDS keeps running it but charges an extra per-vCPU-hour fee. Plan major upgrades; this is a real cost trap.

### What RDS costs

You pay for: **instance hours** (×2 for Multi-AZ instance, ×3 for a Multi-AZ cluster), **storage** per GB-month (plus provisioned IOPS/throughput above the gp3 baseline), **backup storage** beyond the free allowance, **data transfer** out of the AZ/region, and features like RDS Proxy and Extended Support. Reserved Instances (1 or 3 years) discount steady workloads substantially. At the time of writing AWS's free offer includes a small single-AZ `db.t3/t4g.micro` RDS instance for eligible accounts (the exact terms changed in 2025; check the [free tier page](https://aws.amazon.com/free/)). Always check [RDS pricing](https://aws.amazon.com/rds/pricing/) for your region.

---

## Amazon Aurora: a database rebuilt for the cloud

**Aurora** is AWS's own relational engine, wire-compatible with **MySQL** or **PostgreSQL**: your drivers, SQL and most extensions work unchanged. It's managed through RDS but its storage layer is entirely different, and that difference is the whole point.

### The problem with a traditional database in the cloud

A traditional engine writes its WAL *and* its data pages to a local disk. With Multi-AZ, every write is also shipped synchronously to a standby with its own full copy of the disk. Each read replica keeps yet another full copy and replays changes to it. In the cloud, where storage is network-attached (EBS), this means many large page writes crossing the network for every transaction, replicas that lag because they redo all the work, and crash recovery that must replay the log before the database opens.

### Aurora's idea: "the log is the database"

Aurora **separates compute from storage**:

```mermaid
flowchart TB
    W[Writer instance<br/>query processing, buffer cache] -- "redo log records only" --> SV
    R1[Aurora Replica 1] -. reads pages .-> SV
    R2[Aurora Replica 2] -. reads pages .-> SV
    W -- "log stream (cache updates)" --> R1
    W -- "log stream" --> R2
    subgraph SV["Shared cluster volume: 6 copies across 3 AZs"]
      direction LR
      subgraph A["AZ a"]
        a1[(copy 1)]
        a2[(copy 2)]
      end
      subgraph B["AZ b"]
        b1[(copy 3)]
        b2[(copy 4)]
      end
      subgraph C["AZ c"]
        c1[(copy 5)]
        c2[(copy 6)]
      end
    end
    SV -- continuous backup --> S3[(S3)]
```

How it works:

1. **One shared, distributed storage volume.** The **cluster volume** is split into 10 GB segments. Each segment is stored **six times, two copies in each of three AZs**, on a fleet of storage nodes with local SSDs.
2. **Only log records go over the network.** The writer instance doesn't write data pages at all. It sends **redo log records** (small descriptions of changes) to the storage nodes, which apply them to pages themselves, in the background, and on demand. Far less network I/O per transaction.
3. **Quorum writes.** A write is durable once **4 of the 6** copies acknowledge it; reads that need storage quorum use **3 of 6**. So Aurora keeps *writing* even if a whole AZ is lost, and keeps *reading* even if an AZ plus one more node is lost. Damaged segments are repaired from their peers in the background. (Quorums are explained in depth in [the distributed data post](11-distributed-data.md).)
4. **Replicas share the same storage.** Up to **15 Aurora Replicas** read the same volume; they don't keep their own copy. The writer sends them the log stream only to update pages *already in their memory cache*. Replica lag is typically well under 100 ms, and adding a replica doesn't copy any data.
5. **Fast failover.** Any replica can be promoted to writer (you set **failover priority tiers**). With no data to catch up, failover typically completes in about 30 seconds or less. Without replicas, Aurora creates a new writer instance, which takes longer (often several minutes).
6. **Fast crash recovery.** Because storage applies redo continuously, the database doesn't replay a big log on restart.
7. **Storage grows automatically** in 10 GB increments up to 128 TiB (larger on some recent engine versions at the time of writing), and you pay only for what's used.

### Aurora endpoints

| Endpoint | Points to | Use for |
|---|---|---|
| **Cluster (writer) endpoint** | The current writer, follows failovers | All writes, and reads that must see the latest data |
| **Reader endpoint** | Load-balances (by DNS) across replicas | Read-only traffic |
| **Custom endpoint** | A subset of instances you choose | e.g. send analytics to two big replicas |
| **Instance endpoint** | One specific instance | Diagnostics; avoid in app config |

### Aurora flavours and features

- **Aurora Serverless v2**: instead of choosing an instance class, you set a minimum and maximum capacity in **ACUs** (Aurora Capacity Units; one ACU ≈ 2 GiB of memory with matching CPU). Capacity adjusts in fine-grained steps within seconds as load changes. Since late 2024 the minimum can be **0 ACUs**: the database **auto-pauses** after a period of inactivity and resumes (taking a few seconds) on the next connection, so an idle dev database costs only storage. You can mix serverless and provisioned instances in one cluster.
- **Aurora Global Database**: one primary region plus up to several read-only secondary regions, replicated at the storage layer with typically under a second of lag; used for disaster recovery and low-latency global reads. See [distributed data](11-distributed-data.md).
- **Storage pricing modes**: **Aurora Standard** (pay per I/O request) or **Aurora I/O-Optimized** (higher instance and storage price, no I/O charges); I/O-Optimized wins when I/O is more than roughly a quarter of the bill.
- **Fast cloning**: create a copy-on-write clone of a multi-terabyte database in minutes, sharing pages until either side changes them. Great for testing against production-sized data.
- **Backtrack** (Aurora MySQL only): rewind the database in place to a point in time, without a restore.
- **Scaling beyond one writer**: Aurora has a single writer per cluster. For write-scaling, AWS offers **Aurora PostgreSQL Limitless Database** (automatic sharding of tables across many instances) and **Aurora DSQL** (a serverless, distributed SQL database with active-active multi-region writes). Both trade some PostgreSQL compatibility for scale; sharding is explained in [distributed data](11-distributed-data.md).

> **Q&A — RDS (PostgreSQL/MySQL) or Aurora?**
>
> | | RDS for PostgreSQL/MySQL | Aurora |
> |---|---|---|
> | Storage | EBS volume per instance; you size it (autoscaling optional) | Shared 6-way-replicated volume, auto-grows |
> | Replicas | Up to 15, each with full copy, seconds of lag possible | Up to 15, shared storage, usually <100 ms lag |
> | Failover | 60–120 s (Multi-AZ instance) | Usually ~30 s or less with a replica |
> | Cost | Cheaper for small/steady workloads | ~20% higher instance price, I/O charges or I/O-Optimized; can be cheaper at scale since replicas don't need their own storage |
> | Engine versions/extensions | Exactly upstream; widest choice | Compatible, slightly behind upstream; a few differences |
> | Unique features | Lowest entry price | Serverless v2, Global Database, cloning, Limitless, Data API |
>
> Small or cost-sensitive workloads: RDS. Production systems needing fast failover, many replicas, spiky capacity or global reads: Aurora.

**What about running the database yourself on EC2?**

Run it yourself only if you need something RDS can't give: OS or superuser access, an unsupported extension or engine version, exotic replication topologies, or extreme tuning. You then pay with engineering time for patching, backups, monitoring and failover, work that rarely differentiates a business. For almost everyone, managed wins.

---

## Hands-on lab: Crumb & Co.'s order database on Aurora Serverless v2 (CDK)

We'll deploy an Aurora PostgreSQL Serverless v2 cluster that scales to zero, create the order schema, see an index turn an 800 ms query into a sub-millisecond one, and place an order atomically from a Python Lambda function using a transaction.

To keep it simple and cheap, we'll talk to the database through the **RDS Data API**: an HTTPS endpoint that runs SQL for you. That means no bastion host, no VPN and no NAT gateway: the database stays in private subnets with no internet route, and your laptop and the Lambda function call the Data API with IAM credentials.

```
 laptop (AWS CLI) ──HTTPS + IAM──►  RDS Data API ──► Aurora PostgreSQL (private, isolated subnets)
 Lambda place_order ─HTTPS + IAM─┘                   credentials from Secrets Manager
```

> **Cost note.** Aurora is not part of the legacy free tier. With a minimum of 0 ACUs the cluster pauses after 5 minutes idle and then costs only storage (cents for this lab). While active it bills about 0.5–2 ACUs at roughly $0.12 per ACU-hour in us-east-1 at the time of writing, plus I/O and a Secrets Manager secret (~$0.40/month, prorated). Doing this lab in an afternoon should cost well under $1. **Do the clean-up step.**

**Prerequisites:** AWS CLI v2 configured for `us-east-1`, Node.js 20+, the CDK CLI (`npm install -g aws-cdk`), and the account bootstrapped (`cdk bootstrap`), as covered in [the IaC post](08-infrastructure-as-code.md).

### Step 1: Create the project

```bash
mkdir crumb-orders-db && cd crumb-orders-db
cdk init app --language typescript
mkdir lambda
```

### Step 2: Define the stack

Replace `lib/crumb-orders-db-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as rds from 'aws-cdk-lib/aws-rds';
import * as lambda from 'aws-cdk-lib/aws-lambda';

export class CrumbOrdersDbStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // A VPC with only isolated subnets: no internet gateway, no NAT gateway (no NAT cost).
    const vpc = new ec2.Vpc(this, 'Vpc', {
      maxAzs: 2,
      natGateways: 0,
      subnetConfiguration: [
        { name: 'db', subnetType: ec2.SubnetType.PRIVATE_ISOLATED, cidrMask: 24 },
      ],
    });

    const cluster = new rds.DatabaseCluster(this, 'OrdersDb', {
      engine: rds.DatabaseClusterEngine.auroraPostgres({
        version: rds.AuroraPostgresEngineVersion.VER_16_4, // pick a current 16.x/17.x your CDK version offers
      }),
      writer: rds.ClusterInstance.serverlessV2('writer'),
      serverlessV2MinCapacity: 0,          // auto-pause when idle
      serverlessV2MaxCapacity: 2,          // cap the bill
      vpc,
      vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_ISOLATED },
      defaultDatabaseName: 'crumb',
      credentials: rds.Credentials.fromGeneratedSecret('crumb_admin'), // stored in Secrets Manager
      enableDataApi: true,
      storageEncrypted: true,
      backup: { retention: cdk.Duration.days(1) },
      // Lab settings. In production: deletionProtection true, removalPolicy SNAPSHOT or RETAIN.
      deletionProtection: false,
      removalPolicy: cdk.RemovalPolicy.DESTROY,
    });

    const placeOrder = new lambda.Function(this, 'PlaceOrder', {
      runtime: lambda.Runtime.PYTHON_3_13,
      handler: 'place_order.handler',
      code: lambda.Code.fromAsset('lambda'),
      timeout: cdk.Duration.seconds(30), // first call may wait for the DB to resume
      environment: {
        CLUSTER_ARN: cluster.clusterArn,
        SECRET_ARN: cluster.secret!.secretArn,
        DB_NAME: 'crumb',
      },
    });
    // Allows rds-data:* on this cluster and reading its secret: least privilege, generated for us.
    cluster.grantDataApiAccess(placeOrder);

    new cdk.CfnOutput(this, 'ClusterArn', { value: cluster.clusterArn });
    new cdk.CfnOutput(this, 'SecretArn', { value: cluster.secret!.secretArn });
    new cdk.CfnOutput(this, 'FunctionName', { value: placeOrder.functionName });
  }
}
```

Points worth noticing:

- The database has **no route to the internet** and no security-group rule allowing anyone in. The Data API reaches it through AWS's internal path, authorized by IAM.
- The master password is **generated** and stored in Secrets Manager; it never appears in code or in the CloudFormation template.
- `grantDataApiAccess` produces a policy scoped to this one cluster and secret ([IAM post](02-iam.md)).

### Step 3: The Lambda function: placing an order in one transaction

Create `lambda/place_order.py`:

```python
import json
import os
import time

import boto3

rds = boto3.client("rds-data")
COMMON = {
    "resourceArn": os.environ["CLUSTER_ARN"],
    "secretArn": os.environ["SECRET_ARN"],
    "database": os.environ["DB_NAME"],
}


def call_with_resume_retry(fn, **kwargs):
    """An auto-paused cluster raises DatabaseResumingException while it wakes up."""
    for attempt in range(6):
        try:
            return fn(**kwargs)
        except rds.exceptions.DatabaseResumingException:
            time.sleep(2 ** attempt)
    return fn(**kwargs)


def handler(event, _context):
    # event: {"customer_id": 1, "shop_id": 1, "items": [{"cake_id": 1, "qty": 2}, ...]}
    tx = call_with_resume_retry(rds.begin_transaction, **COMMON)["transactionId"]
    try:
        order = rds.execute_statement(
            **COMMON, transactionId=tx,
            sql="INSERT INTO orders (customer_id, shop_id, status) "
                "VALUES (:cid, :sid, 'placed') RETURNING id",
            parameters=[
                {"name": "cid", "value": {"longValue": event["customer_id"]}},
                {"name": "sid", "value": {"longValue": event["shop_id"]}},
            ],
        )
        order_id = order["records"][0][0]["longValue"]

        for line_no, item in enumerate(event["items"], start=1):
            # Copy today's catalogue price into the line item (price at time of order).
            res = rds.execute_statement(
                **COMMON, transactionId=tx,
                sql="INSERT INTO order_items (order_id, line_no, cake_id, qty, price_cents) "
                    "SELECT :oid, :ln, id, :qty, base_price_cents FROM cakes WHERE id = :cake",
                parameters=[
                    {"name": "oid", "value": {"longValue": order_id}},
                    {"name": "ln", "value": {"longValue": line_no}},
                    {"name": "qty", "value": {"longValue": item["qty"]}},
                    {"name": "cake", "value": {"longValue": item["cake_id"]}},
                ],
            )
            if res["numberOfRecordsUpdated"] != 1:
                raise ValueError(f"unknown cake {item['cake_id']}")

        rds.commit_transaction(resourceArn=COMMON["resourceArn"],
                               secretArn=COMMON["secretArn"], transactionId=tx)
        return {"order_id": order_id, "status": "placed"}
    except Exception:
        # Atomicity: the order row and any line items inserted so far disappear together.
        rds.rollback_transaction(resourceArn=COMMON["resourceArn"],
                                 secretArn=COMMON["secretArn"], transactionId=tx)
        raise
```

Always use **parameters** (`:cid`), never string formatting, to build SQL. String formatting invites **SQL injection**, where a malicious input like `1; DROP TABLE orders` becomes part of your query.

### Step 4: Deploy

```bash
npm run build
cdk deploy
```

This takes roughly 10–15 minutes (creating the cluster and its writer instance). Save the outputs:

```bash
export CLUSTER_ARN=$(aws cloudformation describe-stacks --stack-name CrumbOrdersDbStack \
  --query "Stacks[0].Outputs[?OutputKey=='ClusterArn'].OutputValue" --output text)
export SECRET_ARN=$(aws cloudformation describe-stacks --stack-name CrumbOrdersDbStack \
  --query "Stacks[0].Outputs[?OutputKey=='SecretArn'].OutputValue" --output text)
export FN=$(aws cloudformation describe-stacks --stack-name CrumbOrdersDbStack \
  --query "Stacks[0].Outputs[?OutputKey=='FunctionName'].OutputValue" --output text)
```

### Step 5: Create the schema

A tiny helper so each command is short. Create `sql.sh`:

```bash
#!/usr/bin/env bash
# usage: ./sql.sh "SELECT 1"
aws rds-data execute-statement \
  --resource-arn "$CLUSTER_ARN" --secret-arn "$SECRET_ARN" --database crumb \
  --format-records-as JSON --sql "$1" \
  --query 'formattedRecords || numberOfRecordsUpdated' --output text
```

```bash
chmod +x sql.sh
./sql.sh "SELECT version()"     # if it says the DB is resuming, wait a few seconds and retry
```

The Data API runs one statement per call, so create the tables one at a time:

```bash
./sql.sh "CREATE TABLE customers (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  name text NOT NULL)"

./sql.sh "CREATE TABLE shops (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL)"

./sql.sh "CREATE TABLE cakes (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL,
  base_price_cents integer NOT NULL CHECK (base_price_cents > 0))"

./sql.sh "CREATE TABLE orders (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id bigint NOT NULL REFERENCES customers(id),
  shop_id bigint NOT NULL REFERENCES shops(id),
  status text NOT NULL CHECK (status IN ('placed','baking','ready','collected','cancelled')),
  created_at timestamptz NOT NULL DEFAULT now())"

./sql.sh "CREATE TABLE order_items (
  order_id bigint NOT NULL REFERENCES orders(id),
  line_no integer NOT NULL,
  cake_id bigint NOT NULL REFERENCES cakes(id),
  qty integer NOT NULL CHECK (qty > 0),
  price_cents integer NOT NULL,
  PRIMARY KEY (order_id, line_no))"
```

Seed some reference data:

```bash
./sql.sh "INSERT INTO shops (name) VALUES ('Riverside'), ('Hilltop'), ('Old Town')"
./sql.sh "INSERT INTO cakes (name, base_price_cents) VALUES ('Lemon drizzle', 3000), ('Red velvet', 4500), ('Carrot', 3500)"
./sql.sh "INSERT INTO customers (email, name)
          SELECT 'customer' || g || '@example.com', 'Customer ' || g FROM generate_series(1, 20000) g"
```

### Step 6: Watch an index work

Generate 500,000 historical orders (this runs inside the database, so it's fast):

```bash
./sql.sh "INSERT INTO orders (customer_id, shop_id, status, created_at)
          SELECT 1 + (random() * 19999)::int, 1 + (random() * 2)::int, 'collected',
                 now() - (random() * interval '365 days')
          FROM generate_series(1, 500000)"
./sql.sh "ANALYZE orders"
```

Ask the planner how it would find one customer's orders:

```bash
./sql.sh "EXPLAIN ANALYZE SELECT id, created_at FROM orders WHERE customer_id = 42"
```

You'll see something like `Seq Scan on orders ... Rows Removed by Filter: 499975 ... Execution Time: 40–100 ms`: it read every row. (PostgreSQL may use a *parallel* sequential scan; same idea.) Now add the index that every foreign key deserves:

```bash
./sql.sh "CREATE INDEX orders_customer_id_idx ON orders (customer_id)"
./sql.sh "EXPLAIN ANALYZE SELECT id, created_at FROM orders WHERE customer_id = 42"
```

Now it's a `Bitmap Index Scan` or `Index Scan using orders_customer_id_idx` with an execution time well under a millisecond. Same query, same data, orders of magnitude less work. Try a composite index for the bakers' "today's orders at my shop" page:

```bash
./sql.sh "CREATE INDEX orders_shop_created_idx ON orders (shop_id, created_at DESC)"
./sql.sh "EXPLAIN ANALYZE SELECT id, status FROM orders
          WHERE shop_id = 2 ORDER BY created_at DESC LIMIT 20"
```

The plan reads the first 20 entries of the index and stops: no sort, no scan.

### Step 7: Place an order atomically

```bash
aws lambda invoke --function-name "$FN" --cli-binary-format raw-in-base64-out \
  --payload '{"customer_id": 7, "shop_id": 1, "items": [{"cake_id": 1, "qty": 1}, {"cake_id": 2, "qty": 2}]}' \
  out.json && cat out.json
```

Now prove atomicity with a bad cake id in the *second* line:

```bash
aws lambda invoke --function-name "$FN" --cli-binary-format raw-in-base64-out \
  --payload '{"customer_id": 7, "shop_id": 1, "items": [{"cake_id": 1, "qty": 1}, {"cake_id": 999, "qty": 1}]}' \
  out.json; cat out.json        # an error: unknown cake 999
./sql.sh "SELECT o.id, count(i.*) AS lines FROM orders o LEFT JOIN order_items i ON i.order_id = o.id
          WHERE o.customer_id = 7 GROUP BY o.id ORDER BY o.id DESC LIMIT 5"
```

The failed order does not exist: its row and its first line item were rolled back together. Finally, a JOIN for the accountant, revenue per shop:

```bash
./sql.sh "SELECT s.name, sum(i.qty * i.price_cents) / 100.0 AS revenue
          FROM order_items i JOIN orders o ON o.id = i.order_id JOIN shops s ON s.id = o.shop_id
          GROUP BY s.name ORDER BY revenue DESC"
```

### Step 8: Clean up

```bash
cdk destroy
```

This deletes the cluster (no final snapshot, because we set `removalPolicy: DESTROY`), the Lambda function, the VPC and the secret (Secrets Manager may keep it scheduled for deletion for a recovery window). Confirm in the RDS console that no clusters or manual snapshots remain, and in Secrets Manager that nothing unexpected is left.

---

## Production practice

### Security

- **Network**: databases live in private subnets; `PubliclyAccessible = false`; the security group allows the DB port only from the application's security group. No `0.0.0.0/0`, ever ([VPC post](04-networking-vpc.md)).
- **Credentials**: Secrets Manager with rotation, or IAM database authentication. Separate database users per application with only the privileges they need (`GRANT SELECT, INSERT ON orders TO order_service`); don't let apps use the master user.
- **Encryption**: KMS at rest from day one; TLS enforced in transit.
- **SQL injection**: parameterized queries only, everywhere, including in "internal" admin scripts.
- **Audit**: CloudTrail records API calls on RDS ([security in depth](18-security-in-depth.md)); database activity streams or engine audit logs record SQL activity if regulation requires it.

### Performance

- **Index for your known queries**, verify with `EXPLAIN ANALYZE`, and periodically drop indexes nobody uses (`pg_stat_user_indexes`).
- Turn on the **slow query log** (`log_min_duration_statement` in PostgreSQL) and look at Database Insights' top SQL.
- **The N+1 query problem**: an ORM loads 50 orders, then runs one query per order for its items (51 queries). Use a JOIN or batched `IN (…)` query.
- **Paginate with keysets, not OFFSET**: `WHERE created_at < $last_seen ORDER BY created_at DESC LIMIT 20` stays fast; `OFFSET 100000` reads and discards 100,000 rows.
- **Avoid `SELECT *`** in application code: it defeats covering indexes and breaks when columns are added.
- **Size memory for your working set**: if hot data and indexes fit in RAM (watch the buffer cache hit ratio and `FreeableMemory`), most reads never touch disk.
- **Connection pooling** always; **RDS Proxy** with Lambda.
- **Cache** hot, rarely changing reads (the cake catalogue) in front of the database: [caching](12-caching-and-cdn.md).

### Reliability and operations

- Multi-AZ (or an Aurora replica in another AZ) for every production database.
- Backups retained 7–35 days, snapshots copied to another region/account, **restores rehearsed**.
- Deletion protection on; final snapshot on delete (`removalPolicy: SNAPSHOT` in CDK).
- Schema changes through versioned **migrations** (Flyway, Liquibase, Alembic, Prisma) run by CI/CD, never by hand. On big tables, beware migrations that lock the table (adding a column with a volatile default, creating an index without `CONCURRENTLY`).
- Major version upgrades via **Blue/Green Deployments**, well before end of standard support.
- Alarms on CPU, free memory, free storage, connections and replica lag ([observability](16-observability.md)).

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Database in a public subnet with a wide-open security group | Brute-force attempts within minutes; data breach | Private subnets, SG-to-SG rules |
| No index on foreign keys / filter columns | Fine in dev, timeouts at 1M rows | Index the queries you run; check plans |
| Treating read replicas as consistent | Users don't see their own changes | Read-your-writes from the writer; see [post 11](11-distributed-data.md) |
| Lambda opening a connection per invocation, no proxy | `too many connections`, DB CPU burned on handshakes | RDS Proxy or Data API; reuse connections across invocations |
| Long transactions wrapping HTTP calls | Lock waits, table bloat | Keep transactions short; call external services outside them |
| Money as `float` | Rounding errors in invoices | `numeric` or integer cents |
| Never testing restore | Discovering a broken backup during an outage | Scheduled restore drills |
| Oversized instance "to be safe" | Paying for idle capacity | Right-size with metrics; Serverless v2 for spiky loads; Graviton |

---

## How relational databases connect to the rest of AWS

- **Compute**: EC2, ECS/Fargate and Lambda applications connect via VPC networking, RDS Proxy or the Data API ([compute](05-compute-ec2.md), [containers](06-containers.md), [serverless](07-serverless-and-microservices.md)).
- **Secrets and keys**: Secrets Manager for credentials, KMS for encryption ([security in depth](18-security-in-depth.md)).
- **Caching**: ElastiCache in front of hot reads ([caching](12-caching-and-cdn.md)).
- **Events out of the database**: the **transactional outbox** pattern publishes events reliably from a relational transaction ([sagas and outbox](15-distributed-transactions-sagas.md)).
- **Analytics**: Aurora **zero-ETL integration with Amazon Redshift** replicates data into the warehouse continuously, without pipelines; snapshot export to S3 writes Parquet for Athena ([data engineering](19-data-engineering.md)). Running heavy analytics on your OLTP database is a classic mistake; the difference between OLTP and OLAP is introduced in [the DynamoDB post](10-nosql-dynamodb.md).
- **Scale-out**: replication, sharding and consistency trade-offs are in [distributed data](11-distributed-data.md).

---

## References

- Amazon RDS User Guide, What is Amazon RDS: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html
- Multi-AZ deployments: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html
- Read replicas: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html
- Automated backups: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html
- RDS Proxy: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html
- Blue/Green Deployments: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html
- What is Amazon Aurora: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html
- Aurora storage and reliability: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html
- Aurora Serverless v2: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html
- RDS Data API: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html
- AWS CDK `aws-rds` module: https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_rds-readme.html
- RDS pricing: https://aws.amazon.com/rds/pricing/ and Aurora pricing: https://aws.amazon.com/rds/aurora/pricing/
- PostgreSQL docs: Indexes https://www.postgresql.org/docs/current/indexes.html, Transaction isolation https://www.postgresql.org/docs/current/transaction-iso.html, Using EXPLAIN https://www.postgresql.org/docs/current/using-explain.html
- Verbitski et al., *Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases*, SIGMOD 2017.
- Martin Kleppmann, *Designing Data-Intensive Applications*: Ch. 2 (data models and query languages), Ch. 3 (storage and retrieval: B-trees, logs, indexes), Ch. 7 (transactions and isolation levels).
