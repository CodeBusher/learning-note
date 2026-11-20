# NoSQL and Amazon DynamoDB: Keys, Partitions, Indexes, Capacity and Streams

This post is for programmers who know what a table and a primary key are (if not, start with [the relational databases post](09-relational-databases-rds.md)) but have never used a NoSQL database. We cover why NoSQL exists, the main families of non-relational databases, and then go deep on **Amazon DynamoDB**, AWS's flagship key-value database: how partition and sort keys decide everything, what happens inside a partition, why `Query` beats `Scan`, how global and local secondary indexes work, how capacity is billed, how to model data around access patterns, transactions, TTL, and DynamoDB Streams. We finish with two distinctions every system designer needs: OLTP vs OLAP, and in-memory vs disk-based databases. By the end you'll be able to design a DynamoDB table for a real workload, avoid hot partitions, write correct boto3 code, and know when DynamoDB is the wrong choice.

## TL;DR

- **NoSQL** databases give up JOINs and ad-hoc SQL queries in exchange for simple operations (get, put, query by key) that stay fast and predictable at any scale. Families: **key-value**, **document**, **wide-column**, **graph** (plus time-series, search and in-memory stores).
- **DynamoDB** stores **items** (rows) in **tables**. Every item is identified by a **primary key**: a **partition key** alone (simple key) or partition key + **sort key** (composite key). Items are otherwise schemaless. DynamoDB hashes the partition key to place items on physical **partitions** (roughly 10 GB and 3,000 read / 1,000 write units per second each), each replicated across three Availability Zones.
- **Design keys from your access patterns.** `GetItem` and `Query` (one partition key, optional sort-key range) are fast and cheap; `Scan` reads the entire table and filters afterwards, so it's slow and you pay for everything read. A partition key with few distinct values (like a date) creates a **hot partition**.
- **Secondary indexes** are automatically maintained copies of your data with different keys. **GSI**: any keys, own partitions, updated asynchronously (eventually consistent), add anytime. **LSI**: same partition key, different sort key, updated synchronously, must be defined at table creation, 10 GB per partition-key value. Every index costs storage and extra write capacity, so project only the attributes you need.
- Capacity: **on-demand** (pay per request, no planning) or **provisioned** (RCUs/WCUs, cheaper for steady load, with auto scaling). A strongly consistent read of up to 4 KB = 1 read unit; eventually consistent = half; transactional = double. A write of up to 1 KB = 1 write unit.
- Beyond basics: conditional writes and optimistic locking, **transactions** across up to 100 items, **TTL** for free expiry, **Streams** (change data capture, typically into Lambda), global tables, PITR, DAX.
- **OLTP** (many small transactional reads/writes: RDS, Aurora, DynamoDB) vs **OLAP** (big analytical scans over few columns, column-oriented: Redshift). **In-memory** databases (ElastiCache, MemoryDB) trade cost and, unless configured otherwise, durability for microsecond latency; they usually sit *in front of* a disk-based database.

---

## The running example

**Crumb & Co.** is a bakery that takes custom cake orders online: customers upload a photo of the cake they want, and bakers see the list. Its orders and payments live in Aurora PostgreSQL (see [post 09](09-relational-databases-rds.md)). Now it has a mobile app with a "where's my cake?" tracking screen that thousands of customers refresh on busy weekends, a loyalty-points balance, shopping carts that should vanish after a day, and a baker dashboard showing each shop's orders for today. These are simple, high-volume, known-in-advance lookups by key: a perfect fit for DynamoDB.

---

## Why NoSQL?

### A persistent hash table

You have used hash tables (`dict` in Python, `HashMap` in Java) a thousand times: `put(key, value)`, `get(key)`, O(1) on average. Now imagine a hash table that:

- survives power loss (it's stored on disk and replicated),
- is shared over the network by thousands of servers,
- holds terabytes, spread across hundreds of machines,
- answers in single-digit milliseconds no matter how big it gets.

That's the heart of a **key-value store**, the simplest kind of NoSQL database. Many workloads need nothing more:

- An online game stores each player's score: `player_id → score`.
- A logging system records where each log batch lives: `log_id → (s3_path, created_at)`.
- A web app stores sessions: `session_id → {user, cart, expires}`.

Using a relational database for these works, but it's overkill: you pay for a query planner, JOIN machinery, and a single-writer server you have to size, patch and fail over, and you get none of the benefit.

### The scaling wall of relational databases

Relational databases are wonderful until one server isn't enough. A single PostgreSQL writer can be scaled *up* (bigger machine) but eventually hits a ceiling. Scaling *out* (spreading data across many machines, **sharding**) is hard for a relational database because the features that make it pleasant (JOINs across any tables, transactions across any rows, ad-hoc queries on any column) all assume the data is in one place. A JOIN between two tables on different machines means network round trips per row.

NoSQL databases take the opposite approach: they **remove the features that don't distribute well** so that the remaining ones distribute perfectly. If every request must name a key, the database can hash the key, send the request to the one machine that owns it, and never coordinate with the others. That's why they scale horizontally with almost no limit and why performance at 10 TB looks like performance at 10 MB.

The name **NoSQL** is a bit misleading. It's usually read as "not only SQL": the defining traits are **no JOINs, no fixed schema across items, and access designed around keys**, not literally the absence of a SQL-like language. Cassandra has CQL, and DynamoDB supports **PartiQL**, a SQL-compatible syntax, but neither lets you join two tables, because tables in NoSQL are not supposed to have relationships. That's also why NoSQL databases are called **non-relational**.

### What you give up, what you gain

| | Relational (RDS/Aurora) | NoSQL (DynamoDB) |
|---|---|---|
| Schema | Fixed per table, changed by migrations | Only the key is fixed; each item can have different attributes |
| Queries | Anything SQL can express, decided at query time | Only what your keys and indexes support, decided at design time |
| JOINs | Yes | No: denormalize, or join in application code |
| Transactions | Any rows, any tables, interactive | Limited: up to 100 items, single request, no interactive `BEGIN … COMMIT` |
| Scaling | Vertical for writes; read replicas for reads | Horizontal, automatic, effectively unlimited |
| Performance | Excellent until a limit, can degrade with data size and complex queries | Predictable single-digit ms at any size, for key-based access |
| Operations | Instances, connections, versions, patches | None: no servers, no connection pools, HTTPS API |

**Is NoSQL simply faster than SQL?** Not inherently. A well-indexed PostgreSQL primary-key lookup on a warm cache is sub-millisecond, faster than a DynamoDB network call. NoSQL's real advantage is that its performance stays **predictable as scale grows**: the cost of a `GetItem` doesn't change from 1 GB to 100 TB or from 10 to 1,000,000 requests per second, because each request touches one partition. Relational databases can do more per query, but their performance depends on data size, query plans and a single writer's capacity.

---

## The NoSQL families

"NoSQL" covers several quite different data models. Each is optimized for a shape of data and a shape of query.

| Family | Data model | Good at | Examples | On AWS |
|---|---|---|---|---|
| **Key-value** | Key → opaque value (or attribute map) | Lookups by key at huge scale: sessions, carts, profiles, counters | DynamoDB, Redis, Riak | **DynamoDB**, ElastiCache, MemoryDB |
| **Document** | Key → JSON-like document with nested fields; can query/index inside | Content, catalogues, profiles whose shape varies per record | MongoDB, Couchbase | **DocumentDB** (MongoDB-compatible), DynamoDB (maps/lists) |
| **Wide-column** | Rows with a partition key and many, sparse, sorted columns | Very high write throughput: time series, IoT, messaging | Cassandra, Bigtable, HBase, ScyllaDB | **Keyspaces** (Cassandra-compatible) |
| **Graph** | Nodes and edges with properties | Relationship-heavy queries: social networks, fraud rings, recommendations | Neo4j, JanusGraph | **Neptune** |
| **Time-series** | Timestamped measurements | Metrics, sensor data, downsampling, time-window queries | InfluxDB, TimescaleDB | **Timestream for InfluxDB** |
| **Search** | Inverted indexes over text | Full-text search, relevance ranking, log search | Elasticsearch, OpenSearch | **OpenSearch Service** |
| **In-memory** | Data structures in RAM | Caching, leaderboards, rate limiting | Redis, Valkey, Memcached | **ElastiCache**, **MemoryDB** |

Google's **Bigtable** paper (2006) and Amazon's **Dynamo** paper (2007) started the modern NoSQL era; Cassandra combined ideas from both. (DynamoDB the service, launched in 2012, shares the name and some ideas with the Dynamo paper but is a different system.)

**Is DynamoDB a key-value store or a document database?** Both. Its access model is key-value: every operation is addressed by primary key (or an index key). But an item's value isn't an opaque blob; it's a set of typed attributes, including nested **maps** and **lists** up to 32 levels deep, and you can read or update individual nested fields (`SET address.city = :c`). So it's a key-value store with document-shaped values. What it lacks compared with MongoDB/DocumentDB is the ability to query or index arbitrary nested fields without designing an index for them.

---

## DynamoDB core concepts

### Tables, items and attributes

| DynamoDB | Relational equivalent | Notes |
|---|---|---|
| **Table** | Table | Exists in one region (global tables replicate across regions) |
| **Item** | Row | Max **400 KB**, including attribute names |
| **Attribute** | Column | Each item can have a different set; only key attributes are required |

Attribute **data types**, with the single-letter codes you'll see in the low-level API:

| Code | Type | Example |
|---|---|---|
| `S` | String | `"Lemon drizzle"` |
| `N` | Number (up to 38 digits of precision) | `"3000"` (sent as a string, stored and compared as a number) |
| `B` | Binary | base64 bytes |
| `BOOL` | Boolean | `true` |
| `NULL` | Null | `true` |
| `M` | Map (nested object) | `{"city": {"S": "Leeds"}}` |
| `L` | List | `[{"S": "a"}, {"N": "1"}]` |
| `SS`, `NS`, `BS` | String / Number / Binary **set** (unique, unordered) | `["nuts", "gluten"]` |

### The primary key

A DynamoDB table doesn't have a fixed schema, but it **always has a primary key**, and you choose it when you create the table. This is true for every database, relational or not: without a key you can't even tell two items apart, never mind find one. So even in a "schemaless" table you must roughly know what attributes items will have and decide which of them form the key.

There are two kinds:

- **Simple primary key**: just a **partition key** (historically called the **hash key**). Each item must have a unique partition key value. Example: a player-score table keyed by `PlayerId`.
- **Composite primary key**: a **partition key** plus a **sort key** (historically the **range key**). Many items can share a partition key, but the *combination* must be unique.

Take the employee table from the relational post, where `Id` is only unique within a department. In DynamoDB we'd make `Department` the partition key and `Id` the sort key:

```
 Partition key: Department   Sort key: Id     other attributes (free-form per item)
 ─────────────────────────   ────────────     ─────────────────────────────────────
 Engineering                 1                Name=Tom  Salary=500  Languages={Go, Rust}
 Finance                     1                Name=Tom  Salary=100
 Finance                     2                Name=Jack Salary=200  Manager=1  Remote=true
```

The names describe what each part does:

- The **partition key** decides **which partition** (physical storage node) an item lives on: DynamoDB runs it through a hash function. All items with the same partition key value are stored together, forming an **item collection**.
- The **sort key** decides **the order of items within** that collection. Items with the same partition key are kept sorted by sort key, so "Finance employees with Id between 10 and 20" is a contiguous range read.

Notice the two Finance items have different attributes (`Manager`, `Remote`) and the Engineering item has a set. That's what **schemaless** means: apart from the key attributes, each item carries whatever attributes it wants. You couldn't do that in a relational table without altering the schema.

### Under the hood: partitions, replicas and request routing

Understanding partitions explains almost every DynamoDB best practice, so let's be precise.

```mermaid
flowchart LR
    C[Client / SDK] -->|HTTPS request with key| RR[Request router]
    RR -->|"hash(partition key) → partition 2"| P2
    subgraph P1["Partition 1 (hash range 0–33%)"]
      L1[(Leader AZ-a)]
      F1a[(Replica AZ-b)]
      F1b[(Replica AZ-c)]
    end
    subgraph P2["Partition 2 (hash range 33–66%)"]
      L2[(Leader AZ-b)]
      F2a[(Replica AZ-a)]
      F2b[(Replica AZ-c)]
    end
    subgraph P3["Partition 3 (hash range 66–100%)"]
      L3[(Leader AZ-c)]
      F3a[(Replica AZ-a)]
      F3b[(Replica AZ-b)]
    end
```

1. **Hashing.** DynamoDB applies an internal hash function to the partition key value. The output space is divided into ranges, and each range is owned by one **partition**. This is a hash map, scaled out: the "buckets" are partitions on different servers.
2. **Partitions are physical, and hold many keys.** A partition is a slice of storage (up to about **10 GB**) with a throughput ceiling of about **3,000 read units and 1,000 write units per second**. A partition holds *many* different partition key values, all of whose hashes fall in its range. It is *not* "all items that share a partition key"; that's an item collection, which is usually much smaller than a partition.
3. **Automatic splitting.** When a partition grows past its size limit, or (with **adaptive capacity**) when sustained traffic on it is too high, DynamoDB splits it in two and moves half the hash range. You never see this, and there's no downtime.
4. **Replication.** Each partition is stored on **three replicas in three Availability Zones**. One is the **leader**, elected with a consensus protocol (Multi-Paxos). Writes go to the leader, which acknowledges once the write is durable on the leader plus at least one other replica, so a write survives the loss of an AZ.
5. **Reads.** An **eventually consistent** read (the default) can be served by any replica, which might be a fraction of a second behind. A **strongly consistent** read (`ConsistentRead=True`) is served by the leader, so it reflects every acknowledged write, and costs twice as much. Consistency models, leaders and replication are the subject of [the distributed data post](11-distributed-data.md).
6. **Request routers** are a stateless fleet that authenticate each request, look up which storage nodes own the key, and forward it. This is why there are no "connections" to DynamoDB: every request is an independent, signed HTTPS call.

For the full story see the 2022 USENIX ATC paper *Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service* in the references.

> **Q&A — Partition, partition key, or item collection?**
>
> | Term | What it is | Who controls it |
> |---|---|---|
> | **Partition key** | An attribute of your item (e.g. `CustomerId`) | You |
> | **Item collection** | All items sharing one partition key value (one customer's profile and orders) | You, through key design |
> | **Partition** | A physical storage unit holding a hash range, typically many item collections | DynamoDB, invisibly |
>
> Thinking "one partition key value = one server" is a useful *first* mental model for reasoning about hot keys, because a single key value always lives on a single partition. But partitions are shared by many keys, and DynamoDB moves and splits them without telling you.

---

## Reading data: GetItem, Query and Scan

DynamoDB has three ways to read.

- **GetItem** fetches **one item** by its **full primary key** (partition key, and sort key if the table has one). The fastest and cheapest read. **BatchGetItem** fetches up to 100 items (16 MB) by key in one call.
- **Query** reads items from **one item collection**: you must give **exactly one partition key value** (equality), and you may add a **sort key condition** (`=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `begins_with`). DynamoDB goes straight to one partition, seeks to the start of the sort-key range and reads sequentially. Results come back in sort-key order (`ScanIndexForward=False` for descending).
- **Scan** reads **every item in the table** (or index), page by page.

Both Query and Scan accept:

- a **ProjectionExpression**, to return only some attributes (in DynamoDB **projection** means "which attributes"), and
- a **FilterExpression**, to drop items that don't match a condition on any attribute.

The crucial detail: **a FilterExpression is applied *after* items are read**. DynamoDB reads the items, charges you for reading them, then throws away those that don't match before returning the response. A filter saves network bandwidth, not read capacity or time.

| What you want | Scan | Query |
|---|---|---|
| All attributes of all items | Yes | No: a query is confined to one partition key value |
| Selected attributes of all items | Yes (projection) | No, for the same reason |
| Items by full primary key | Yes, but slow: reads everything, filters after | Yes, fast (or use GetItem) |
| Items by partition key only | Yes, but slow | **Yes, fast**: key condition applied before reading |
| Items by sort key only (any partition) | Yes, but slow | No, not on the table, but possible with a **secondary index** |
| Items by non-key attribute (`Name = 'Tom'`, `Salary > 150`) | Yes, but slow | No, not on the table, but possible with a secondary index |

Scan can technically answer any question, because it reads every item and discards non-matching ones. Query can be thousands of times faster and cheaper on a big table, but only when you know the partition key of what you're looking for. You cannot efficiently ask "all employees called Tom" or "everyone with salary over 150" on our table: the hash scatters them across partitions, so only a full scan finds them. Fixing that is what indexes are for.

Some mechanics that matter in real code:

- **Pagination.** One Query or Scan call returns at most **1 MB of data read** (before filtering!). If there's more, the response contains `LastEvaluatedKey`; pass it as `ExclusiveStartKey` to get the next page. A filtered Query can therefore return **zero items and a `LastEvaluatedKey`**: always loop until there's no `LastEvaluatedKey`. `Limit` caps items *evaluated* per page, not items returned.
- **Parallel scan.** For legitimate full-table jobs (a one-off migration), split the scan with `Segment`/`TotalSegments` across workers. For regular exports, use **Export to S3** instead, which uses no table capacity.
- **Counting.** `Select='COUNT'` still reads (and charges for) every item; there's no free `COUNT(*)`. Maintain counters yourself (the lab does this with Streams).

> **Q&A — Query or Scan?**
>
> Use **Query** (or GetItem) for anything your application does on a request path. Use **Scan** only for offline jobs, tiny tables, or one-off admin tasks. If you find yourself writing a Scan with a FilterExpression in application code, that's a design smell: you have an access pattern your keys don't support, so add a GSI or change the key design. A Scan on a 10 GB table reads 10 GB and costs about 1.3 million read units (eventually consistent) every time it runs.

> **Q&A — KeyConditionExpression or FilterExpression?**
>
> The **KeyConditionExpression** (Query only) can only mention key attributes: equality on the partition key and one condition on the sort key. It decides **which items are read**, so it determines cost and speed. The **FilterExpression** can mention any attribute and decides **which of the read items are returned**. Rule: put everything you can into the key condition; use filters only to trim a result set that's already small, e.g. "this customer's orders (key condition) that aren't cancelled (filter)".

---

## Capacity, throughput and pricing

DynamoDB bills reads and writes in **capacity units**:

| Operation | Unit | Size per unit | Cost per unit of size |
|---|---|---|---|
| Strongly consistent read | 1 read unit | up to 4 KB | 1 |
| Eventually consistent read | ½ read unit | up to 4 KB | 0.5 |
| Transactional read | 2 read units | up to 4 KB | 2 |
| Standard write | 1 write unit | up to 1 KB | 1 |
| Transactional write | 2 write units | up to 1 KB | 2 |

Sizes round **up**. Worked examples:

- `GetItem` of a 7 KB item, strongly consistent: ⌈7/4⌉ = 2 read units. Eventually consistent: 1.
- `PutItem` of a 1.5 KB item: ⌈1.5/1⌉ = 2 write units. If a GSI projects the whole item, add 2 more for the index write.
- `Query` returning 10 items of 300 bytes each: sizes are **summed** first (3 KB), then rounded: 1 read unit (0.5 eventually consistent). Querying small items together is far cheaper than fetching them one by one.
- `Scan` over 2,000 items of 300 bytes (600 KB) with a filter that returns 3 items: you pay for 600 KB, ≈ 150 read units strongly consistent, 75 eventually consistent.

You can see exactly what each call consumed by passing `ReturnConsumedCapacity='TOTAL'` (or `'INDEXES'` to break it down by table and index). The lab does this.

### Capacity modes

| | **On-demand** | **Provisioned** |
|---|---|---|
| You specify | Nothing (optionally a maximum throughput cap) | Read capacity units (RCU) and write capacity units (WCU) per second, ideally with **auto scaling** (target utilization, min, max) |
| Billing | Per request: read request units, write request units | Per provisioned unit-hour, whether used or not |
| Scaling | Instant within limits; accommodates up to double the previous peak, and ramps further over time | Auto scaling reacts in minutes; sudden spikes can throttle |
| Best for | New or unpredictable workloads, spiky traffic, dev/test, most serverless apps | Steady, predictable traffic where you can keep utilization high |
| Reserved capacity | No | Yes, 1- or 3-year commitments for large steady loads |

At the time of writing, on-demand prices were cut in half in late 2024, which made on-demand the sensible default for most workloads; provisioned with good utilization is still cheaper for steady high throughput. Storage is billed per GB-month (with a free allowance), and backups, streams reads from non-Lambda consumers, global table replication and data transfer are billed separately. Check [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/).

**Throttling.** If requests exceed what a partition (or your provisioned capacity) can serve, DynamoDB rejects them with `ProvisionedThroughputExceededException` (or `ThrottlingException`). The AWS SDKs automatically retry with exponential backoff (see [resilience patterns](14-resilience-patterns.md)), so you usually see throttling as higher latency first. DynamoDB softens bursts with **burst capacity** (unused capacity from the last 5 minutes can be spent in a burst) and **adaptive capacity** (it shifts capacity toward hot partitions and splits them). Newer features let you **pre-warm** a table's throughput ahead of a known event (**warm throughput**) and cap an on-demand table's maximum spend rate.

> **Q&A — On-demand or provisioned?**
>
> Start with **on-demand**: no capacity planning, no throttling from mis-sized auto scaling, and you pay only for what you use. Switch a table to **provisioned with auto scaling** when its traffic is steady and well understood and the bill is big enough to matter; at high sustained utilization provisioned is cheaper. You can switch modes later (with a limit on how often), so this isn't a one-way door. Note that neither mode fixes a **hot partition**: per-partition limits apply in both.

---

## Secondary indexes

### Why indexes

For the first four rows of the Query/Scan table there's an obvious winner. For the last two (filter by sort key only, or by a non-key attribute) we had only Scan, and with millions of items that's far too slow. The answer is the same as in relational databases: build an **index**.

A DynamoDB **secondary index** is best understood as **an automatically maintained copy of (part of) your table, with a different primary key**. It has its own partition key, an optional sort key, and some projected non-key attributes. You `Query` it (pass `IndexName`) exactly like a table. Queries that were impossible on the base table, because they didn't know its partition key, become possible on the copy keyed the way the query needs.

Back to the employee table (`Department` + `Id`). To query by `Id` alone, create an index with `Id` as the partition key. To query by `Name` and `Id`, create another with `Name` as the partition key and `Id` as the sort key. Two important differences from a table:

- **Index keys need not be unique.** Many employees can share `Name = 'Tom'`; the index just holds several items under that key.
- **Index keys are optional on items.** An item without the index's key attributes simply isn't copied into the index (more on this "sparse index" trick below).

### Projections: choose what to copy

When you create an index you choose its **projection**, the attributes copied into it:

| Projection | Index contains | Trade-off |
|---|---|---|
| `KEYS_ONLY` | Table keys + index keys | Smallest, cheapest; fetching other attributes needs a follow-up `GetItem` |
| `INCLUDE` | Keys + attributes you list | Usually the right choice: exactly what the query needs |
| `ALL` | Every attribute | Simplest, but doubles storage and write cost for this index |

Ask: *when I query by Id, do I need the employee's Name?* If not, don't project it. Every projected attribute costs storage and write units on every change.

### The cost of indexes

Because an index is a copy kept in step with the base table:

1. **Indexes take space.** DynamoDB charges for index storage like table storage.
2. **Indexes multiply writes.** Every write to the base table that affects an index's projected attributes is also written to the index, consuming write units. An update that changes an index key attribute costs *two* index writes (delete the old index entry, put the new one). Three indexes projecting `ALL` can quadruple your write bill. You can see it: `put_item(..., ReturnConsumedCapacity='INDEXES')` reports table and per-index consumption separately.

So: **create an index only for a real, known query, and project only the attributes that query needs.** What counts as "necessary" is decided during system design, by listing the queries the application will perform (see the data modelling section).

### Global vs local secondary indexes

DynamoDB has two kinds of index, and the difference comes straight from partitioning.

A **global secondary index (GSI)** can have **any** partition key and sort key. Since its partition key differs from the table's, its items hash to completely different places, so a GSI is stored in **its own set of partitions**, separate from the table ("global" = spans all of the table's data, across all partitions). Consequences:

- **Updates are asynchronous.** When you write to the table, DynamoDB acknowledges the write and then propagates it to each GSI in the background, usually within a fraction of a second. So a query on a GSI immediately after a write **may not** include the new item yet. GSI reads are therefore **always eventually consistent**; `ConsistentRead=True` isn't allowed on a GSI.
- **A GSI has its own throughput.** In provisioned mode it has its own RCU/WCU settings. If a GSI can't keep up with writes (under-provisioned, or a **hot partition in the index**), DynamoDB **throttles writes to the base table** to protect it. This is called back-pressure, and it surprises people whose table looks healthy.
- A GSI can be **added or deleted at any time**; DynamoDB backfills it online.
- Default quota: **20 GSIs per table** at the time of writing (adjustable).

Suppose Crumb & Co. keyed its orders by `OrderDate` to answer "today's orders". That's a terrible table key (all of today's writes hit one partition; see the next section). Putting `OrderDate` in a GSI doesn't escape the problem: the GSI is partitioned by `OrderDate`, so every write to the table is also a write to *one* hot index partition, and back-pressure throttles the table. Asynchronous propagation decouples latency, not throughput.

A **local secondary index (LSI)** must have the **same partition key** as the table and a **different sort key**. Because its partition key is the same, its entries live **in the same partition, next to the base items** with that partition key ("local"). Consequences:

- **Updated synchronously** with the table, in the same partition, so LSIs support **strongly consistent reads**.
- Shares the table's throughput.
- Must be created **when the table is created**; can't be added or removed later. Maximum **5 per table**.
- Imposes the **10 GB item collection limit**: the total size of all table and LSI items sharing one partition key value can't exceed 10 GB. Tables without LSIs have no such limit.
- Can't help with hot partitions, because it doesn't change the partition key.

Since items within a partition key are already sorted by the table's sort key, the *only* reason for an LSI is to sort or range-query the same item collection **by a different attribute** (e.g. a customer's orders by `TotalCents` instead of by date) with strong consistency. That's a narrow use case.

> **Q&A — GSI or LSI?**
>
> | | Global secondary index | Local secondary index |
> |---|---|---|
> | Partition key | Any attribute | Same as table |
> | Sort key | Any attribute (optional) | Different from table (required) |
> | Storage | Own partitions | Same partition as base items |
> | Consistency | Eventually consistent only | Strong or eventual |
> | Create when | Any time | Only at table creation |
> | Throughput | Its own (back-pressure can throttle table writes) | Shared with table |
> | Limits | 20 per table (default quota) | 5 per table; 10 GB per partition-key value |
>
> Default to **GSIs**. Use an LSI only when you need strongly consistent reads of the same item collection in a different sort order, you know it at table-creation time, and no item collection will approach 10 GB.

### Index tricks: sparse and overloaded indexes

- **Sparse index.** Only items that have the index's key attributes appear in it. Give only *open* orders an `OpenShop` attribute (remove it when the order is collected) and a GSI on `OpenShop` contains only open orders: a cheap, small "work queue" for bakers, without scanning history.
- **Index overloading.** Use generic index key names (`GSI1PK`, `GSI1SK`) and put different kinds of values in them for different item types. One GSI can then serve several access patterns. This is part of single-table design, below.

---

## Hot partitions and partition key design

Recall: a single partition key value always lives on a single partition, and a partition serves about 1,000 writes and 3,000 reads per second. So **your partition key must spread traffic across many values.** In practice:

- Choose a **high-cardinality** partition key: many distinct values, each receiving a small share of traffic (customer ID, order ID, device ID, session ID).
- Avoid keys where a few values get most of the traffic (status, date, country, "type").

The classic mistake: a table of customer purchases keyed by `Date`. On Black Friday, *every* insert targets `2026-11-27`, so every write hits the one partition that owns that value. The other partitions sit idle while that one throttles: a **hot partition** (or **hot key**). Use `CustomerId` or `OrderId` instead, and it's unlikely many writes share a key at any instant.

If you genuinely need to group by date (say, writes happen online but reads come from a nightly analytics job), use **write sharding**: append a random or calculated suffix to spread one logical key over N physical keys.

```
 PK = "2026-11-27#" + str(customer_id % 200)     →  2026-11-27#0 … 2026-11-27#199
```

Writes now spread over 200 partition key values. The price is paid on reads: to fetch all of Black Friday you must issue **200 Queries** (`2026-11-27#0` through `#199`, in parallel) and merge the results. That's a deliberate trade-off: right for write-heavy data that's read in bulk by background jobs, wrong for data you read interactively. Using a calculated suffix (from customer ID) rather than a random one means you can still find one customer's record for a given day with a single Query.

| Partition key | Verdict | Why |
|---|---|---|
| `UserId` with many active users | Good | High cardinality, traffic spread across users |
| `OrderId` (UUID) | Good | Unique per item |
| `DeviceId` for IoT, each reporting every minute | Good | Many devices, even rate |
| `Status` (`placed`, `baking`, `ready`) | Bad | 3 values; nearly all traffic on one or two |
| `Date` for high-volume writes | Bad | Everything "today" on one key |
| `ShopId` for 3 shops at bakery scale | Fine | Low traffic per shop; would be bad for a 10,000-store chain with heavy writes |
| A celebrity's `UserId` in a social feed | Hot | One key gets millions of reads: cache it ([DAX/ElastiCache](12-caching-and-cdn.md)) |

Hot *reads* of a single item are often better solved with a cache than with key redesign. The general theory of partitioning, including range vs hash partitioning and rebalancing, is in [distributed data](11-distributed-data.md).

---

## Writing data

### Put, update, delete

- **PutItem** creates an item or **replaces it entirely** if the key exists.
- **UpdateItem** modifies specific attributes (creating the item if it doesn't exist) using an **UpdateExpression**:
  - `SET Score = Score + :inc, LastPlayed = :now`: set or compute attributes,
  - `REMOVE Remote`: delete an attribute,
  - `ADD Visits :one` (numbers) or `ADD Tags :newTags` (sets): atomic add,
  - `DELETE Tags :oldTags`: remove elements from a set.
- **DeleteItem** removes an item by key.
- **BatchWriteItem** puts or deletes up to **25 items** (16 MB) per call. It's *not* atomic: some items may fail and come back in `UnprocessedItems`, which you must retry (the boto3 resource `batch_writer()` does this for you).

`SET Score = Score + :inc` is an **atomic counter**: DynamoDB applies the increment on the leader, so concurrent increments never lose updates. That's the DynamoDB answer to the lost-update problem from [post 09](09-relational-databases-rds.md). Note that a retried increment (after a timeout) may be applied twice, so counters aren't idempotent; use them where approximate is fine (page views) and use conditional writes or transactions where it isn't (money).

### Condition expressions and optimistic locking

Every write can carry a **ConditionExpression**; if it's false, the write is rejected with `ConditionalCheckFailedException` and nothing changes. Conditions turn single-item writes into safe compare-and-set operations:

```text
attribute_not_exists(PK)                      create only if new (no accidental overwrite)
#status = :expected                           change status only from the expected state
Points >= :cost                               spend points only if the balance is enough
Version = :v   (and SET Version = :v + 1)     optimistic locking
```

**Optimistic locking**: each item carries a `Version` number. Read the item, compute the change, and write with `ConditionExpression='Version = :read_version'` and `SET Version = Version + 1`. If someone else updated it in between, your write fails and you re-read and retry. No locks are held, which suits a distributed database.

### Transactions

DynamoDB supports ACID transactions over **multiple items and tables in one region**:

- **TransactWriteItems**: up to **100** `Put`, `Update`, `Delete` and `ConditionCheck` actions (total 4 MB), all succeed or all fail. Any failed condition cancels the whole transaction with `TransactionCanceledException`, whose `CancellationReasons` says which action failed.
- **TransactGetItems**: up to 100 `Get`s returning a consistent snapshot.
- **Cost**: two units per item instead of one (the two-phase protocol does a prepare and a commit).
- **Idempotency**: pass a `ClientRequestToken`; repeating the same request within 10 minutes won't apply it twice. Important when a network timeout leaves you unsure whether it committed.
- **Limits**: the same item can't appear twice in one transaction; conflicting concurrent transactions or writes on the same items cause cancellations (retry with backoff). There's no interactive `BEGIN … COMMIT`: you send the whole transaction in one request, so you can't read, decide and write inside it; use `ConditionCheck`s instead.

The bank-transfer example from [post 09](09-relational-databases-rds.md) in DynamoDB:

```python
client.transact_write_items(
    ClientRequestToken=transfer_id,                # idempotent retries
    TransactItems=[
        {"Update": {
            "TableName": "Bank", "Key": {"PK": {"S": "ACCOUNT#A"}, "SK": {"S": "BALANCE"}},
            "UpdateExpression": "SET Balance = Balance - :amt",
            "ConditionExpression": "Balance >= :amt",       # no overdraft
            "ExpressionAttributeValues": {":amt": {"N": "10"}}}},
        {"Update": {
            "TableName": "Bank", "Key": {"PK": {"S": "ACCOUNT#B"}, "SK": {"S": "BALANCE"}},
            "UpdateExpression": "SET Balance = Balance + :amt",
            "ExpressionAttributeValues": {":amt": {"N": "10"}}}},
        {"Put": {
            "TableName": "Bank",
            "Item": {"PK": {"S": f"TRANSFER#{transfer_id}"}, "SK": {"S": "TRANSFER"},
                     "From": {"S": "A"}, "To": {"S": "B"}, "Amount": {"N": "10"}},
            "ConditionExpression": "attribute_not_exists(PK)"}},   # never record twice
    ],
)
```

> **Q&A — BatchWriteItem or TransactWriteItems?**
>
> **BatchWriteItem** is a throughput optimization: up to 25 independent puts/deletes in one network call, each succeeding or failing on its own, no conditions, normal price. Use it for bulk loads. **TransactWriteItems** is a correctness tool: up to 100 actions that commit atomically, with conditions, at double the price. Use it when items must change together (debit and credit; order and stock reservation). Using transactions for bulk loading just doubles the bill.

---

## Data modelling: start from the access patterns

In a relational database you model the **data** (entities and relationships, normalized), and queries come later; SQL can answer questions you didn't anticipate. In DynamoDB you model the **data and the queries together**, because only queries that match a key or index are efficient. The process:

1. **List the access patterns** (every read and write the application does, with expected rates).
2. **Choose keys** so that each pattern is a `GetItem` or a `Query` on the table or a GSI.
3. **Denormalize** where a pattern would otherwise need a JOIN: store the data together in one item collection, or copy the attributes you need.

### Crumb & Co.'s access patterns

| # | Access pattern | Volume |
|---|---|---|
| 1 | Get a customer's profile and loyalty points | High (every app open) |
| 2 | List a customer's orders, newest first | High ("where's my cake?") |
| 3 | Get one order with its status | Very high (tracking screen refresh) |
| 4 | List a shop's orders for a given day, by time | Medium (baker dashboard) |
| 5 | Update an order's status (placed → baking → ready → collected) | Medium |
| 6 | Redeem points when paying (points and order change together) | Low, must be atomic |
| 7 | Store a cart that disappears after 24 h | High |

### Single-table design

A popular DynamoDB technique is **single-table design**: put several entity types in one table, with generic key names and **prefixed** key values, so related items share an item collection and one Query fetches them together (a "pre-joined" result).

| PK | SK | Other attributes | GSI1PK | GSI1SK |
|---|---|---|---|---|
| `CUSTOMER#c42` | `PROFILE` | name, email, points | | |
| `CUSTOMER#c42` | `ORDER#2026-11-18T09:12:00Z#o1001` | shopId, status, totalCents | `SHOP#riverside` | `2026-11-18T09:12:00Z#o1001` |
| `CUSTOMER#c42` | `ORDER#2026-11-02T15:40:00Z#o0877` | shopId, status, totalCents | `SHOP#hilltop` | `2026-11-02T15:40:00Z#o0877` |
| `CART#s-8f3a` | `CART` | items, expiresAt | | |
| `SHOP#riverside` | `STATS#2026-11-18` | orderCount (counter) | | |

How each access pattern is served:

| # | Operation |
|---|---|
| 1 | `GetItem(PK=CUSTOMER#c42, SK=PROFILE)` |
| 2 | `Query(PK=CUSTOMER#c42, SK begins_with "ORDER#", ScanIndexForward=False)`: ISO timestamps sort correctly as strings |
| 1+2 | `Query(PK=CUSTOMER#c42)` returns the profile *and* the orders in one round trip |
| 3 | `Query(PK=CUSTOMER#c42, SK begins_with "ORDER#…#o1001")` or keep a small `ORDER#o1001` lookup item; many designs simply use the order ID as part of a key the client already knows |
| 4 | `Query(IndexName=GSI1, GSI1PK=SHOP#riverside, GSI1SK begins_with "2026-11-18")` |
| 5 | `UpdateItem` with `ConditionExpression="#status = :from"` |
| 6 | `TransactWriteItems`: deduct points (condition: enough points) + mark order paid |
| 7 | `PutItem` with `expiresAt` = now + 24 h, and **TTL** enabled on `expiresAt` |

Note: pattern 4 uses the shop as an index partition key. That's fine at three shops with a few hundred orders a day each. For a chain with thousands of orders per second per shop it would become a hot index partition and we'd shard it (`SHOP#riverside#0..9`).

> **Q&A — Single-table design or one table per entity?**
>
> **Single-table design** minimizes round trips (fetch a customer and their orders in one Query), keeps related items together, and was the standard advice when every table had to be capacity-planned. Its costs: harder to read, harder to evolve, hard to export to analytics, and every entity shares one set of table settings and IAM permissions. **One table per entity** (or per bounded context, one per microservice) is simpler and fine when entities aren't fetched together. Modern guidance is pragmatic: put items in the same table when they're **read together**; otherwise separate tables are perfectly fine. Never let a single table be shared between microservices ([microservices](07-serverless-and-microservices.md)).

---

## Programming DynamoDB with boto3

In production you almost never touch a database through the console; you use the API from code. boto3 offers two interfaces, and the low-level one has some unintuitive rules worth learning once.

> **Q&A — boto3 client or resource?**
>
> | | `boto3.client('dynamodb')` | `boto3.resource('dynamodb').Table(name)` |
> |---|---|---|
> | Values | Typed wire format: `{'S': 'Tom'}`, `{'N': '100'}` | Plain Python: `'Tom'`, `Decimal('100')` |
> | Conditions | Expression strings + `ExpressionAttributeValues` | Can use `Key('PK').eq(...)`, `Attr('x').gt(...)` builders |
> | Coverage | Every API, always up to date | Higher level; AWS has said no new features will be added to resources |
> | Extras | — | `batch_writer()` with automatic retries of unprocessed items |
>
> Both are fine. The client shows exactly what goes over the wire (useful for learning and for Lambda stream events, which use the same typed format). The resource is more pleasant for application code. Numbers in the resource API are `Decimal`, not `float`: `float` values raise an error, by design, to avoid precision loss.

### create_table and the AttributeDefinitions rule

Infrastructure should be created with IaC ([post 08](08-infrastructure-as-code.md)), but the API shape teaches something:

```python
client.create_table(
    TableName="GameScores",
    KeySchema=[
        {"AttributeName": "UserId", "KeyType": "HASH"},      # partition key
        {"AttributeName": "GameTitle", "KeyType": "RANGE"},  # sort key
    ],
    AttributeDefinitions=[
        {"AttributeName": "UserId", "AttributeType": "S"},
        {"AttributeName": "GameTitle", "AttributeType": "S"},
        {"AttributeName": "Score", "AttributeType": "N"},    # only because an index uses it
    ],
    GlobalSecondaryIndexes=[{
        "IndexName": "ByGameScore",
        "KeySchema": [{"AttributeName": "GameTitle", "KeyType": "HASH"},
                      {"AttributeName": "Score", "KeyType": "RANGE"}],
        "Projection": {"ProjectionType": "KEYS_ONLY"},
    }],
    BillingMode="PAY_PER_REQUEST",
)
```

`AttributeDefinitions` must list **every attribute used in a key** (table or index) and **nothing else**. Listing a non-key attribute (say `PlayerName`) is a validation error. That's the schemaless model showing through: DynamoDB only needs to know the types of key attributes; everything else is per item.

### put_item: numbers are strings on the wire

```python
client.put_item(
    TableName="GameScores",
    Item={
        "UserId": {"S": "101"},
        "GameTitle": {"S": "Angry Birds"},
        "Score": {"N": "5842"},           # a string, but typed N
        "Badges": {"SS": ["early-bird", "streak-7"]},
    },
    ReturnConsumedCapacity="INDEXES",     # see table + index write units consumed
)
```

In the low-level JSON protocol, **numbers are sent as strings** so that no precision is lost in JSON number parsing (DynamoDB numbers have up to 38 significant digits, more than a double). DynamoDB **stores and compares them as numbers**. So declaring an attribute `N` matters: comparisons (`Score > :x`), sort order on number keys (`9 < 10`, whereas as strings `"9" > "10"`), and arithmetic in update expressions (`SET Score = Score + :inc`) all depend on it.

Try `ReturnConsumedCapacity="INDEXES"` with and without a GSI on the table: the response's `ConsumedCapacity` shows the extra write units every index costs.

### get_item and ProjectionExpression

```python
resp = client.get_item(
    TableName="GameScores",
    Key={"UserId": {"S": "102"}, "GameTitle": {"S": "Angry Birds"}},
    ProjectionExpression="UserId, Score",
    ConsistentRead=True,                  # leader read: latest value, 2x cost
)
item = resp.get("Item")                  # key absent if not found: GetItem never raises for "not found"
```

`ProjectionExpression` is a comma-separated list of attribute names (nested paths like `Address.City` and list elements like `Badges[0]` work too). If a name is a **reserved word** (DynamoDB has hundreds: `name`, `status`, `date`, `year`, `size`, `data`…) or contains special characters like spaces, use a placeholder.

### Expression placeholders: `#names` and `:values`

Expressions never contain literal values or risky names directly:

- **ExpressionAttributeNames** maps `#placeholders` to attribute names: needed for reserved words, names with spaces or dots, or just for clarity.
- **ExpressionAttributeValues** maps `:placeholders` to typed values: always required for values (and handy for strings containing spaces, which you can't write inline).

### scan with FilterExpression

```python
resp = client.scan(
    TableName="GameScores",
    ExpressionAttributeNames={"#UI": "UserId", "#S": "Score"},
    ExpressionAttributeValues={":t": {"S": "Angry Birds"}},
    FilterExpression="GameTitle = :t",            # applied AFTER reading each page
    ProjectionExpression="#UI, #S",
    ReturnConsumedCapacity="TOTAL",
)
# Loop while "LastEvaluatedKey" in resp, passing ExclusiveStartKey=resp["LastEvaluatedKey"].
```

### query with KeyConditionExpression (and IndexName)

```python
resp = client.query(
    TableName="GameScores",
    ExpressionAttributeNames={"#UI": "UserId", "#S": "Score"},
    ExpressionAttributeValues={":u": {"S": "101"}, ":t": {"S": "Angry Birds"}},
    KeyConditionExpression="#UI = :u AND GameTitle = :t",   # applied BEFORE reading
    ProjectionExpression="#UI, #S",
    ReturnConsumedCapacity="TOTAL",
)

top10 = client.query(
    TableName="GameScores",
    IndexName="ByGameScore",                                 # query the GSI instead
    KeyConditionExpression="GameTitle = :t",
    ExpressionAttributeValues={":t": {"S": "Angry Birds"}},
    ScanIndexForward=False,                                  # highest scores first
    Limit=10,
)
```

### update_item: why `N` matters

```python
client.update_item(
    TableName="GameScores",
    Key={"UserId": {"S": "102"}, "GameTitle": {"S": "Angry Birds"}},
    UpdateExpression="SET Score = Score + :inc",
    ConditionExpression="attribute_exists(UserId)",        # don't create a phantom item
    ExpressionAttributeValues={":inc": {"N": "1"}},
    ReturnValues="UPDATED_NEW",
)
```

If `Score` had been stored as a string, `Score + :inc` would fail: arithmetic needs numbers. Without the condition, `UpdateItem` on a missing key would *create* an item (and `Score + :inc` would fail because `Score` doesn't exist; use `if_not_exists(Score, :zero) + :inc` when creating is intended).

### Errors to handle

| Exception | Meaning | Response |
|---|---|---|
| `ConditionalCheckFailedException` | Your condition was false | Business logic: already exists, wrong state, insufficient points |
| `TransactionCanceledException` | A transaction action failed or conflicted | Inspect `CancellationReasons`; retry conflicts with backoff |
| `ProvisionedThroughputExceededException` / `ThrottlingException` | Too much traffic for a partition or for your capacity | SDK retries automatically; persistent throttling means a hot key or too little capacity |
| `ValidationException` | Malformed request (wrong types, reserved word, AttributeDefinitions mismatch) | Fix the code |
| `ItemCollectionSizeLimitExceededException` | An LSI item collection hit 10 GB | Redesign keys |

---

## DynamoDB Streams: change data capture

### What a stream is

Like S3 event notifications ([storage post](03-storage-s3-ebs-efs.md)), DynamoDB can tell other code that data changed. A **DynamoDB stream** is an ordered log of item-level changes to a table: every insert, update and delete produces a **stream record**. In database terms this is **change data capture (CDC)**: capturing changes as a stream of events so other systems can react without polling the table.

Key properties:

- **Stream view type** decides what each record contains: `KEYS_ONLY`, `NEW_IMAGE` (item after), `OLD_IMAGE` (item before), or `NEW_AND_OLD_IMAGES`.
- Each record has an `eventName`: `INSERT`, `MODIFY` or `REMOVE`.
- Records are kept for **24 hours**.
- Each change appears **exactly once**, and changes to **the same item appear in the order they happened**. (Across different items there's no global order.)
- The stream is split into **shards**, which follow the table's partitions. Consumers read shard by shard.
- A stream has its own **stream ARN**, different from the table ARN (it ends in `/stream/<timestamp>`), and its own API (`dynamodbstreams`).

### Consuming a stream with Lambda

The common pattern is to connect the stream to a Lambda function through an **event source mapping**: Lambda polls the shards for you and invokes your function with batches of records. (If you add a DynamoDB trigger to a function in the console, the console enables the table's stream for you if it isn't already.) Event source mapping settings you'll care about:

| Setting | Purpose |
|---|---|
| `StartingPosition` | `LATEST` (new changes) or `TRIM_HORIZON` (oldest available, up to 24 h) |
| `BatchSize`, `MaximumBatchingWindowInSeconds` | Records per invocation and how long to wait to fill a batch |
| `FilterCriteria` | Only invoke for records matching a pattern (e.g. `INSERT` of order items); filtered-out records cost nothing |
| `BisectBatchOnFunctionError`, `MaximumRetryAttempts`, `MaximumRecordAgeInSeconds` | Retry behaviour. **A failing batch blocks its shard** until it succeeds or expires, so bound retries |
| `FunctionResponseTypes: ReportBatchItemFailures` | Return the IDs of failed records so only those are retried |
| `DestinationConfig.OnFailure` | Send details of discarded batches to SQS/SNS/S3 for later investigation |

Lambda reads from DynamoDB Streams are free of charge. Your handler must be **idempotent** because a batch may be retried (see [resilience patterns](14-resilience-patterns.md)).

### Polling a stream yourself

If your application isn't event-driven, enable the stream on the table and read it with the `dynamodbstreams` client: `describe_stream(StreamArn=…)` to list shards, `get_shard_iterator(…, ShardIteratorType='TRIM_HORIZON')`, then `get_records(ShardIterator=…)` in a loop, following `NextShardIterator` and handling shard splits. The **Kinesis Client Library** with the DynamoDB Streams adapter handles that bookkeeping for you; in most cases Lambda is simpler.

### What streams are used for

- **Keeping a second system in sync.** The app serves online requests from DynamoDB, while a stream feeds the same data into **OpenSearch** (full-text search), **Redshift** (analytics, where scanning is cheap) or another database. AWS also offers managed **zero-ETL integrations** from DynamoDB to Redshift and to OpenSearch that do this without your own code.
- **Materialized aggregates.** Maintain counters and summaries (orders per shop per day) as items change, instead of scanning. The lab does this.
- **Event-driven workflows.** Send a "your cake is ready" notification when `status` changes to `ready` (see [messaging](13-messaging-and-events.md)).
- **Auditing**: record who changed what, using the old and new images.
- **Reliable event publishing**: the stream is a built-in **transactional outbox**: the event exists if and only if the write happened ([sagas and outbox](15-distributed-transactions-sagas.md)).

> **Q&A — DynamoDB Streams or Kinesis Data Streams for DynamoDB?**
>
> | | DynamoDB Streams | Kinesis Data Streams for DynamoDB |
> |---|---|---|
> | Retention | 24 hours | Up to 1 year |
> | Ordering / duplicates | Exactly once, ordered per item | May contain duplicates; use timestamps to reorder |
> | Consumers | ~2 per shard recommended | Many, including enhanced fan-out |
> | Cost | Free for Lambda consumers | Kinesis shard/throughput pricing |
> | Integrations | Lambda, KCL adapter | Firehose (to S3/Redshift/OpenSearch), Managed Flink, many consumers |
>
> Use **DynamoDB Streams** for Lambda triggers and simple CDC. Use **Kinesis Data Streams** when you need longer retention, many independent consumers, or to plug into a streaming analytics pipeline ([data engineering](19-data-engineering.md)).

---

## Time to Live (TTL)

**TTL** lets DynamoDB delete items for you. Pick an attribute (e.g. `expiresAt`) holding a **Unix epoch timestamp in seconds** (type `N`) and enable TTL on it. After that time passes, DynamoDB deletes the item in the background:

- **No write capacity consumed**, so it's a free way to expire carts, sessions, one-time tokens and old logs.
- Deletion is **not immediate**: typically within a few days of expiry. Expired-but-not-yet-deleted items still appear in reads, so filter them out (`expiresAt > :now`) if exactness matters.
- TTL deletions appear in the stream as `REMOVE` records whose `userIdentity` is the DynamoDB service, so a stream consumer can tell "expired" from "deleted by a user" (useful for archiving expired items to S3).
- Items without the attribute, or with a non-number value, never expire.

---

## Other features you should know

- **Point-in-time recovery (PITR)**: continuous backups, restore to any second in the recovery period (35 days by default, configurable down to 1). Restores create a **new table**. Turn it on for production tables.
- **On-demand backups** and **AWS Backup** for long-term retention, cross-region and cross-account copies.
- **Export to S3 / import from S3**: export a table (full or incremental) to S3 in DynamoDB JSON or Ion without consuming read capacity, for Athena/Glue analytics; import bulk data into a new table.
- **Global tables**: multi-region, multi-active replication of a table, so users in each region read and write locally; conflicts resolve by "last writer wins". At the time of writing a multi-region strong consistency option is also available. Theory in [distributed data](11-distributed-data.md).
- **DAX (DynamoDB Accelerator)**: an in-memory, write-through cache in front of DynamoDB with microsecond reads and the same API ([caching](12-caching-and-cdn.md)).
- **PartiQL**: SQL-like `SELECT`/`INSERT`/`UPDATE`/`DELETE` syntax. It doesn't add JOINs or change the cost model: a `SELECT` without the partition key in `WHERE` is a Scan.
- **Security**: encryption at rest is always on (AWS-owned, AWS-managed or customer-managed KMS keys); TLS in transit; IAM controls every API call, including **fine-grained access control** (e.g. the `dynamodb:LeadingKeys` condition key so a user can only touch items whose partition key is their own ID; see [IAM](02-iam.md)); **resource-based policies** on tables for cross-account access; a **VPC gateway endpoint** keeps traffic from private subnets off the internet ([VPC](04-networking-vpc.md)); **deletion protection**.
- **Table classes**: Standard, or **Standard-Infrequent Access** (cheaper storage, pricier requests) for tables that are mostly storage, like old order history.

---

## Relational or key-value? Choosing a database

Choosing a database is one of the most consequential decisions in system design. Between a relational database and a key-value store like DynamoDB:

1. **Do you need JOINs or ad-hoc queries?** If yes, use a relational database. Some NoSQL databases offer SQL-like languages (Cassandra's CQL, DynamoDB's PartiQL), but only for basic single-table operations; none JOIN, because their tables are not meant to have relations.
2. **Do you need multi-row or multi-table transactions?** Prefer relational, where any statement can be in a transaction. DynamoDB does support transactions (up to 100 items, non-interactive), which covers many cases.
3. **Do you need very high, spiky, or unbounded read/write throughput with predictable latency?** Prefer NoSQL: its simplicity is what lets it scale horizontally.
4. **Is your schema evolving quickly, with items of different shapes?** NoSQL is more flexible. (So is PostgreSQL's `jsonb`; the line is blurrier than it used to be.)
5. **Do you know your access patterns up front?** DynamoDB rewards this; if you don't, relational is safer.
6. **No strong requirements?** Use a relational database. It's compatible with more tools and libraries, easier to query in unforeseen ways, and familiar to more engineers.

A good way to remember the difference: **a relational schema is designed around the data model; a NoSQL table is designed around the data model *and* the anticipated query patterns.**

Real systems mix them. Crumb & Co. keeps orders, payments and the accounting ledger in Aurora (relational integrity, ad-hoc reporting) and the high-traffic tracking screen, carts and loyalty balance in DynamoDB.

---

## OLTP vs OLAP

Another axis for choosing a database is the **kind of work** it does.

**OLTP (Online Transaction Processing)** is what we've done so far: many small, concurrent reads and writes, each touching a few rows found by key or index, often in transactions. The bank transfer (debit A, credit B, record the transfer, all or nothing) is the textbook case; placing an order, updating a cart and redeeming points are others. Before the era of big data, essentially all databases were OLTP. RDS, Aurora and DynamoDB (with its transactional writes) are OLTP databases.

**OLAP (Online Analytical Processing)** is a different workload: huge volumes of data are written (often in bulk), and later analytical queries **scan millions or billions of rows but only a few columns** to compute aggregates. "Revenue by shop by week over three years", "which cakes sell best in December". Few queries, each reading enormous amounts of data, latency in seconds is fine.

The two need different storage layouts:

```
 Row-oriented (OLTP)                         Column-oriented (OLAP)
 page 1: [o1, c42, riverside, 3000, 2026-11-01]   file "shop":   riverside, hilltop, riverside, …
         [o2, c17, hilltop,   4500, 2026-11-01]   file "total":  3000, 4500, 3500, …
         [o3, c42, riverside, 3500, 2026-11-02]   file "date":   2026-11-01, 2026-11-01, 2026-11-02, …
```

- **Row-oriented** storage keeps each row's columns together: perfect for "fetch order o2 with all its fields" or "insert one order". But to compute `SUM(total) GROUP BY shop`, it must read every whole row, skipping over all the columns it doesn't need, row after row.
- **Column-oriented** storage keeps each column together. A query reading 2 of 50 columns reads ~4% of the data. Columns of one type also **compress** extremely well (runs of repeated shop names, sorted dates), and the CPU can process them in tight vectorized loops. Inserting or updating one row, however, touches many column files, which is why columnar stores load in batches.

| | OLTP | OLAP |
|---|---|---|
| Typical query | Read/write a few rows by key | Aggregate over millions of rows, few columns |
| Users | Applications, customers | Analysts, BI dashboards, data scientists |
| Data | Current state | History, often from many sources |
| Storage | Row-oriented | Column-oriented |
| Latency | Milliseconds | Seconds to minutes |
| AWS | RDS, Aurora, DynamoDB | **Redshift**, Athena over S3 (Parquet) |
| Others | PostgreSQL, MySQL, Cassandra | ClickHouse, Snowflake, BigQuery |

Running heavy analytics on your OLTP database is a classic mistake: one big report can starve customer requests. The standard pattern is to **serve online requests from the OLTP database and copy data to an OLAP system** for analysis: DynamoDB Streams, zero-ETL integrations or export-to-S3 for DynamoDB; zero-ETL or snapshot export for Aurora. Data warehouses, data lakes and pipelines are covered in [data engineering](19-data-engineering.md).

**Why not just Scan DynamoDB for analytics?** Because a Scan reads every item in full through the OLTP read path, consumes read capacity that your customers need, and is billed per 4 KB read, every time the report runs. An analytical store reads only the needed columns, compressed, on separate compute. Export to S3 (which doesn't consume table capacity) plus Athena, or a zero-ETL integration into Redshift, gives analysts what they need without touching production traffic.

---

## In-memory vs disk-based databases

Every database so far is **disk-based**: data lives on SSDs (via a file system or a storage service), and memory is a cache. **In-memory databases** keep the **entire dataset in RAM**. They trade cost (RAM is far more expensive per GB than SSD) and, by default, durability for extreme performance:

- **Speed**: reading RAM takes ~100 ns versus ~100 µs for an SSD; requests complete in microseconds.
- **Rich data structures**: because everything is in memory, it's cheap to keep data *sorted* and structured. **Redis/Valkey sorted sets** keep members ordered by score with O(log n) inserts and rank queries, which makes a **game leaderboard** ("top 10", "what's my rank?") trivial; on a disk-based key-value store you'd need an index and careful design for the same thing.
- **The catch**: if data lives only in RAM, a crash or restart loses it. Redis offers optional persistence (snapshots and append-only files) and replication, which reduce the risk but by default can still lose the most recent writes.

That's why in-memory databases are usually used **alongside** a disk-based database, as a **cache** in front of it: reads hit the cache first, misses go to the durable database. Caching strategies (cache-aside, write-through, eviction, stampedes) get a whole post: [caching and CDNs](12-caching-and-cdn.md).

On AWS:

- **Amazon ElastiCache**: managed **Valkey**, **Redis OSS** or **Memcached**. It manages fleets of cache nodes for you: provisioning, replication, failover, patching, sharding (cluster mode), or a **serverless** option with no nodes to size.
- **Amazon MemoryDB**: a **durable** in-memory database, Valkey/Redis-compatible, that stores every write in a Multi-AZ transaction log before acknowledging. Use it when the in-memory store *is* the primary database (e.g. a leaderboard you can't afford to lose).
- **DAX**: an in-memory cache dedicated to DynamoDB, using the DynamoDB API.

> **Q&A — DAX, ElastiCache or MemoryDB?**
>
> **DAX** if you just want to make DynamoDB reads faster without changing code much (same API, write-through, microsecond reads). **ElastiCache** for a general-purpose cache or data-structure server in front of *any* database or API (sessions, rate limiting, leaderboards that can be rebuilt). **MemoryDB** when you need Redis/Valkey data structures *and* durability, so it can be the system of record. If the data must never be lost and doesn't need microseconds, DynamoDB alone is usually enough.

---

## A preview: DynamoDB as a distributed database

Whether a database is distributed is independent of whether it's relational or NoSQL; it's about the implementation. DynamoDB is distributed in two ways you've already met:

- **Sharding** (called **partitioning** in DynamoDB): the data is split across many servers by hashing the partition key, because no single server has enough disk, CPU and memory for the whole table and its traffic.
- **Replication**: each partition has three copies in three AZs, for availability, durability and read throughput, which raises the question of **consistency** between copies (hence eventually vs strongly consistent reads).

The theory behind both, including range vs hash partitioning, rebalancing, leader-based vs leaderless replication, quorums, consistency levels and CAP/PACELC, plus how DynamoDB, Aurora and S3 each implement them, is the subject of [distributed data](11-distributed-data.md).

> **Q&A — Strongly or eventually consistent reads?**
>
> An **eventually consistent** read (default) may be served by any of the three replicas and might miss a write from the last fraction of a second; it costs half as much. A **strongly consistent** read (`ConsistentRead=True`) goes to the partition's leader and always reflects all acknowledged writes; it costs twice as much, has slightly higher latency, and isn't available on GSIs or across regions in global tables (except with the multi-region strong consistency option). Many reads tolerate eventual consistency: a tracking screen that shows "baking" for an extra 200 ms harms nobody, and an analytics job reading yesterday's data never notices. Use strong reads for read-modify-write logic, or right after a write the user expects to see (or simply return the written data from the write call).

---

## Hands-on lab: Crumb & Co.'s order-tracking table (CDK + boto3)

We'll deploy a single-table design with a GSI, TTL and a stream, attach a Python Lambda that maintains per-shop daily order counters from the stream, and then explore the table with boto3: Query vs Scan cost, GSI queries, condition expressions, a transaction, and TTL.

```
 explore.py (boto3) ──► DynamoDB table "CrumbTable" (PK, SK; GSI1; TTL expiresAt)
                                  │ stream (NEW_AND_OLD_IMAGES)
                                  ▼
                         Lambda stream_counter.py  ──► ADD orderCount +1 on SHOP#…/STATS#date
```

> **Cost note.** On-demand DynamoDB charges per request: this lab performs a few thousand reads and writes, well under one cent at the time of writing, and storage stays within the free allowance. Lambda invocations and stream reads by Lambda fit in the free tier. **Do the clean-up step anyway.**

**Prerequisites:** AWS CLI v2 configured for `us-east-1`, Node.js 20+, CDK CLI, Python 3.10+ with `boto3` installed locally, an account bootstrapped for CDK ([post 08](08-infrastructure-as-code.md)).

### Step 1: Create the project

```bash
mkdir crumb-tracking && cd crumb-tracking
cdk init app --language typescript
mkdir lambda
```

### Step 2: Define the stack

Replace `lib/crumb-tracking-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import { DynamoEventSource } from 'aws-cdk-lib/aws-lambda-event-sources';

export class CrumbTrackingStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const table = new dynamodb.Table(this, 'CrumbTable', {
      partitionKey: { name: 'PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'SK', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,     // on-demand
      stream: dynamodb.StreamViewType.NEW_AND_OLD_IMAGES,
      timeToLiveAttribute: 'expiresAt',
      // Lab setting. In production: RETAIN, plus point-in-time recovery and deletion protection.
      removalPolicy: cdk.RemovalPolicy.DESTROY,
    });

    // Shop dashboard: a shop's orders by time. Project only what the dashboard shows.
    table.addGlobalSecondaryIndex({
      indexName: 'GSI1',
      partitionKey: { name: 'GSI1PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'GSI1SK', type: dynamodb.AttributeType.STRING },
      projectionType: dynamodb.ProjectionType.INCLUDE,
      nonKeyAttributes: ['status', 'totalCents'],
    });

    const counter = new lambda.Function(this, 'StreamCounter', {
      runtime: lambda.Runtime.PYTHON_3_13,
      handler: 'stream_counter.handler',
      code: lambda.Code.fromAsset('lambda'),
      environment: { TABLE_NAME: table.tableName },
    });
    table.grantReadWriteData(counter);

    counter.addEventSource(new DynamoEventSource(table, {
      startingPosition: lambda.StartingPosition.LATEST,
      batchSize: 50,
      bisectBatchOnError: true,
      retryAttempts: 3,
      reportBatchItemFailures: true,
      // Only new orders invoke the function; the counter's own writes never do (no loop).
      filters: [lambda.FilterCriteria.filter({
        eventName: lambda.FilterRule.isEqual('INSERT'),
        dynamodb: { NewImage: { SK: { S: lambda.FilterRule.beginsWith('ORDER#') } } },
      })],
    }));

    new cdk.CfnOutput(this, 'TableName', { value: table.tableName });
  }
}
```

Points to notice: `addEventSource` also grants the function permission to read the stream. The **filter** matters twice: it saves invocations, and it prevents an infinite loop, since the function writes to the same table whose stream triggers it. (CDK also offers a newer `TableV2` construct with the same concepts; `Table` is used here because every event-source integration accepts it.)

### Step 3: The stream consumer

Create `lambda/stream_counter.py`:

```python
import os

import boto3
from boto3.dynamodb.types import TypeDeserializer

table = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])
deserialize = TypeDeserializer().deserialize


def handler(event, _context):
    failures = []
    for record in event["Records"]:
        try:
            # Stream records use the low-level typed format: {"S": "..."}, {"N": "..."}
            new = {k: deserialize(v) for k, v in record["dynamodb"]["NewImage"].items()}
            if not new["SK"].startswith("ORDER#"):        # defensive, in addition to the filter
                continue
            day = new["GSI1SK"][:10]                       # "2026-11-18"
            table.update_item(
                Key={"PK": new["GSI1PK"], "SK": f"STATS#{day}"},
                UpdateExpression="ADD orderCount :one",    # atomic counter; creates item if missing
                ExpressionAttributeValues={":one": 1},
            )
        except Exception as exc:                            # report only this record as failed
            print(f"failed {record['eventID']}: {exc}")
            failures.append({"itemIdentifier": record["dynamodb"]["SequenceNumber"]})
    return {"batchItemFailures": failures}
```

(Because a retried batch could apply an increment twice, this counter is "at least once". For a dashboard that's fine; for money you'd record processed event IDs with a conditional put. See [resilience patterns](14-resilience-patterns.md).)

### Step 4: Deploy

```bash
npm run build
cdk deploy
export TABLE=$(aws cloudformation describe-stacks --stack-name CrumbTrackingStack \
  --query "Stacks[0].Outputs[?OutputKey=='TableName'].OutputValue" --output text)
```

### Step 5: Load data

Create `explore.py` locally (we'll grow it step by step; run with `python explore.py <step>`):

```python
import random
import sys
import time
import uuid
from datetime import datetime, timedelta, timezone

import boto3
from boto3.dynamodb.conditions import Attr, Key

import os
TABLE = os.environ["TABLE"]
ddb = boto3.resource("dynamodb", region_name="us-east-1")
table = ddb.Table(TABLE)
client = boto3.client("dynamodb", region_name="us-east-1")
SHOPS = ["riverside", "hilltop", "oldtown"]


def load():
    now = datetime.now(timezone.utc)
    with table.batch_writer() as batch:                 # BatchWriteItem + automatic retries
        for c in range(1, 201):
            batch.put_item(Item={"PK": f"CUSTOMER#c{c}", "SK": "PROFILE",
                                 "name": f"Customer {c}", "points": 100})
        for _ in range(2000):
            c = random.randint(1, 200)
            ts = (now - timedelta(minutes=random.randint(0, 60 * 24 * 30))).strftime("%Y-%m-%dT%H:%M:%SZ")
            oid = uuid.uuid4().hex[:8]
            shop = random.choice(SHOPS)
            batch.put_item(Item={
                "PK": f"CUSTOMER#c{c}", "SK": f"ORDER#{ts}#{oid}",
                "GSI1PK": f"SHOP#{shop}", "GSI1SK": f"{ts}#{oid}",
                "status": random.choice(["placed", "baking", "ready", "collected"]),
                "totalCents": random.choice([3000, 3500, 4500]),
                "notes": "x" * 200,                         # pad items so sizes are realistic
            })
    print("loaded")


if __name__ == "__main__":
    globals()[sys.argv[1]]()
```

```bash
python explore.py load
```

Within a few seconds the stream consumer will have built `SHOP#…/STATS#<date>` counter items. Check one:

```bash
aws dynamodb query --table-name "$TABLE" \
  --key-condition-expression "PK = :p AND begins_with(SK, :s)" \
  --expression-attribute-values '{":p":{"S":"SHOP#riverside"},":s":{"S":"STATS#"}}' \
  --max-items 3
```

### Step 6: Query vs Scan, measured

Add to `explore.py`:

```python
def compare():
    q = client.query(
        TableName=TABLE,
        KeyConditionExpression="PK = :p AND begins_with(SK, :o)",
        ExpressionAttributeValues={":p": {"S": "CUSTOMER#c42"}, ":o": {"S": "ORDER#"}},
        ScanIndexForward=False,
        ReturnConsumedCapacity="TOTAL",
    )
    print("Query:", q["Count"], "items, capacity", q["ConsumedCapacity"]["CapacityUnits"])

    total, returned, kwargs = 0.0, 0, {}
    while True:   # same question answered by Scan + FilterExpression, all pages
        s = client.scan(
            TableName=TABLE,
            FilterExpression="PK = :p AND begins_with(SK, :o)",
            ExpressionAttributeValues={":p": {"S": "CUSTOMER#c42"}, ":o": {"S": "ORDER#"}},
            ReturnConsumedCapacity="TOTAL", **kwargs)
        total += s["ConsumedCapacity"]["CapacityUnits"]
        returned += s["Count"]
        if "LastEvaluatedKey" not in s:
            break
        kwargs = {"ExclusiveStartKey": s["LastEvaluatedKey"]}
    print("Scan :", returned, "items, capacity", total)
```

```bash
python explore.py compare
# Query: 9 items, capacity 0.5
# Scan : 9 items, capacity ~80
```

Same answer, over 100 times the cost, and the gap grows linearly with table size.

### Step 7: The shop dashboard via the GSI

```python
def dashboard():
    today = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    resp = table.query(
        IndexName="GSI1",
        KeyConditionExpression=Key("GSI1PK").eq("SHOP#riverside") & Key("GSI1SK").begins_with(today),
        FilterExpression=Attr("status").ne("collected"),     # trims an already-small result
        ScanIndexForward=False,
    )
    for o in resp["Items"]:
        print(o["GSI1SK"], o["status"], o["totalCents"])     # 'notes' isn't projected into GSI1
```

```bash
python explore.py dashboard
```

Note the resource API's `Key`/`Attr` builders handle placeholders and reserved words (`status`) for you.

### Step 8: Conditional update and a transaction

```python
def advance():
    order = table.query(KeyConditionExpression=Key("PK").eq("CUSTOMER#c42") & Key("SK").begins_with("ORDER#"),
                        Limit=1, ScanIndexForward=False)["Items"][0]
    key = {"PK": order["PK"], "SK": order["SK"]}
    try:
        table.update_item(
            Key=key,
            UpdateExpression="SET #s = :to",
            ConditionExpression="#s = :from",
            ExpressionAttributeNames={"#s": "status"},           # 'status' is a reserved word
            ExpressionAttributeValues={":from": "placed", ":to": "baking"},
        )
        print("placed -> baking")
    except client.exceptions.ConditionalCheckFailedException:
        print(f"refused: order is '{order['status']}', not 'placed'")

    # Redeem 50 points and mark the order paid, atomically.
    try:
        client.transact_write_items(
            ClientRequestToken=uuid.uuid4().hex,
            TransactItems=[
                {"Update": {"TableName": TABLE,
                            "Key": {"PK": {"S": "CUSTOMER#c42"}, "SK": {"S": "PROFILE"}},
                            "UpdateExpression": "SET points = points - :cost",
                            "ConditionExpression": "points >= :cost",
                            "ExpressionAttributeValues": {":cost": {"N": "50"}}}},
                {"Update": {"TableName": TABLE,
                            "Key": {"PK": {"S": key["PK"]}, "SK": {"S": key["SK"]}},
                            "UpdateExpression": "SET paidWithPoints = :t",
                            "ConditionExpression": "attribute_not_exists(paidWithPoints)",
                            "ExpressionAttributeValues": {":t": {"BOOL": True}}}},
            ])
        print("points redeemed")
    except client.exceptions.TransactionCanceledException as e:
        print("transaction cancelled:", [r.get("Code") for r in e.response["CancellationReasons"]])
```

```bash
python explore.py advance     # first run: succeeds
python explore.py advance     # second run: status condition refuses; transaction cancelled (already paid)
python explore.py advance     # third run: same
```

The cancellation reasons list one entry per action: `None` for the points update (its condition held) and `ConditionalCheckFailed` for the order. Check the customer's profile: the points were **not** deducted on the second run, because the whole transaction was cancelled. To see the other condition fail, set the profile's `points` to 10 in the console and point the script at a different order.

### Step 9: A cart with TTL

```python
def cart():
    table.put_item(Item={"PK": "CART#demo", "SK": "CART",
                         "items": ["lemon-drizzle"], "expiresAt": int(time.time()) + 60})
    print(table.get_item(Key={"PK": "CART#demo", "SK": "CART"}).get("Item"))
```

```bash
python explore.py cart
aws dynamodb describe-time-to-live --table-name "$TABLE"     # TimeToLiveStatus: ENABLED
```

The cart expires after 60 seconds but will be physically deleted some time later (typically within a few days), then show up in the stream as a service-initiated `REMOVE`. Until then, a read can still return it; that's why production code also checks `expiresAt`.

### Step 10: Clean up

```bash
cdk destroy
```

This deletes the table (we set `removalPolicy: DESTROY`), the stream, the Lambda function and its event source mapping. Confirm in the DynamoDB console that the table is gone, and delete the function's CloudWatch log group (`/aws/lambda/CrumbTrackingStack-StreamCounter…`) if you don't want to keep it.

---

## Production practice

### Design

- **Write down access patterns before creating tables.** Every request-path read should be a `GetItem` or `Query`. A Scan in request-handling code is a bug waiting for scale.
- **High-cardinality partition keys**; shard deliberately when a natural key is hot; cache hot reads.
- **Indexes for known queries only**, with minimal projections; prefer GSIs; sparse indexes for "work queues".
- Keep items small (well under 400 KB); store large blobs (cake photos) in S3 and keep the S3 key in the item.
- Use ISO-8601 timestamps or zero-padded numbers in string sort keys so they sort correctly.
- Model state changes with **condition expressions**; use **transactions** only where atomicity is required.

### Cost

- On-demand by default; provisioned with auto scaling for steady, high, well-understood traffic; reserved capacity for large steady loads.
- Every GSI multiplies write cost: audit unused indexes and `ALL` projections.
- Eventually consistent reads cost half; use them by default.
- TTL deletes are free: use them instead of batch deletion jobs.
- Standard-IA table class for large, rarely accessed tables.
- Export to S3 for analytics instead of Scans.

### Operations and security

- PITR on, deletion protection on, backups copied off-account for critical data.
- CloudWatch metrics and alarms: `ThrottledRequests`, `ReadThrottleEvents`/`WriteThrottleEvents` (including per GSI), `SuccessfulRequestLatency`, `ConsumedReadCapacityUnits`/`ConsumedWriteCapacityUnits`, `SystemErrors`, and for streams the Lambda `IteratorAge` (how far behind the consumer is). **CloudWatch Contributor Insights** for DynamoDB shows the most-accessed and most-throttled keys, the fastest way to find a hot partition ([observability](16-observability.md)).
- Least-privilege IAM per function: `grantReadData` vs `grantReadWriteData`, and `LeadingKeys` for per-user isolation ([IAM](02-iam.md)).
- VPC gateway endpoint for DynamoDB from private subnets (free, and avoids NAT gateway data charges; see [VPC](04-networking-vpc.md)).

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Designing tables like normalized SQL tables, then joining in code | Many round trips, slow pages | Model around access patterns; denormalize; single-table where items are read together |
| Low-cardinality partition key (date, status) | Hot partition, throttling at a fraction of table capacity | High-cardinality keys; write sharding |
| Scan + FilterExpression in request path | Cost and latency grow with table size | Query on a key or GSI |
| Ignoring `LastEvaluatedKey` | Silently missing results beyond 1 MB | Always paginate |
| Expecting a GSI to reflect a write immediately | "Missing" items right after creation | Read from the table by key, or tolerate lag |
| `ALL` projection on several GSIs | Write bill multiplied | `INCLUDE` only needed attributes |
| Stream consumer writing to its own table without a filter | Infinite loop, runaway cost | Event filters + guard in code |
| Non-idempotent stream handlers | Double counting on retries | Idempotency keys / conditional writes |
| `float` in the resource API | `TypeError` | `Decimal` |

---

## How DynamoDB connects to the rest of AWS

- **Lambda and API Gateway**: the classic serverless backend: no connections, IAM auth, scales with requests ([serverless](07-serverless-and-microservices.md)).
- **S3**: store large objects in S3, metadata in DynamoDB; export tables to S3 for analytics ([storage](03-storage-s3-ebs-efs.md)).
- **Streams → Lambda / EventBridge Pipes / Kinesis**: react to changes, fan out events ([messaging](13-messaging-and-events.md)).
- **Step Functions**: call DynamoDB directly from workflows, e.g. in sagas ([sagas](15-distributed-transactions-sagas.md)).
- **DAX and ElastiCache**: caching ([caching](12-caching-and-cdn.md)).
- **Redshift, Athena, OpenSearch**: analytics and search via zero-ETL, Streams or exports ([data engineering](19-data-engineering.md)).
- **Global tables, partitioning, consistency**: [distributed data](11-distributed-data.md).

---

## References

- DynamoDB core components: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html
- Partitions and data distribution: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.Partitions.html
- Read consistency: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html
- Capacity modes: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html
- Query: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html and Scan: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html
- Secondary indexes: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html, GSIs: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html, LSIs: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html
- Partition key design: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html and https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-uniform-load.html
- NoSQL design best practices: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html
- Transactions: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html
- Streams: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html and Lambda with DynamoDB: https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html
- TTL: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html
- Service quotas: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html
- Reserved words: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html
- boto3 DynamoDB reference: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html and DynamoDB Streams: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodbstreams.html
- AWS CDK `aws-dynamodb` module: https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_dynamodb-readme.html
- DynamoDB pricing: https://aws.amazon.com/dynamodb/pricing/
- In-memory databases on AWS: https://aws.amazon.com/nosql/in-memory/ ; ElastiCache: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html ; MemoryDB: https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html
- Elhemali et al., *Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service*, USENIX ATC 2022.
- DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store*, SOSP 2007; Chang et al., *Bigtable*, OSDI 2006.
- Martin Kleppmann, *Designing Data-Intensive Applications*: Ch. 2 (relational vs document models), Ch. 3 (OLTP vs OLAP, column-oriented storage), Ch. 5 (replication), Ch. 6 (partitioning), Ch. 11 (change data capture).
