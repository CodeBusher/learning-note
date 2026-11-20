# Data Engineering on AWS: Pipelines, Data Lakes, Glue, Athena and Redshift

This post is for developers who have built applications on AWS (or are learning to) and now face the next question every growing business asks: *"What does all this data tell us?"* We start from zero — what a data pipeline is, why analytics can't just run on your production database — and go all the way to how columnar files, data catalogs, serverless SQL engines and massively parallel warehouses work under the hood. By the end you'll be able to design a batch and streaming pipeline on AWS, choose between a data lake, a warehouse and a lakehouse, and build a small, real data lake with S3, Glue and Athena using AWS CDK.

## TL;DR

- A **data pipeline** moves data from where it is produced to where it is analysed, in three steps: **Extract** (get it out of sources), **Transform** (clean, join, aggregate) and **Load** (write it to a destination). On AWS: Kinesis, DMS, AppFlow and DataSync extract; Lambda, Glue, EMR and Managed Service for Apache Flink transform; Data Firehose, Glue and Redshift `COPY` load.
- **OLTP** systems (DynamoDB, RDS) serve the application one row at a time; **OLAP** systems scan millions of rows to answer aggregate questions. Run analytics on OLAP storage — usually **columnar** — never on the production OLTP database.
- **ETL** transforms before loading into a schema designed up front (**schema-on-write**); **ELT** loads raw data cheaply into an S3 **data lake** first and lets each team transform later (**schema-on-read**). Cheap, infinite object storage is what made ELT the default.
- A data lake is only useful if you can find things in it. The **Glue Data Catalog** stores table definitions (schema + S3 location + partitions) for files in S3; **crawlers** infer them; **Lake Formation** adds fine-grained governance (column-, row- and tag-based access) on top.
- File layout decides cost and speed: **Parquet** (columnar, compressed, with min/max statistics) plus **Hive-style partitioning** (`s3://…/order_date=2026-11-01/`) can make an **Athena** query scan 100–1,000× less data — and Athena bills per byte scanned.
- **Redshift** is AWS's data warehouse: a massively parallel, columnar SQL engine (provisioned RA3 clusters or Serverless) for heavy, repeated, high-concurrency BI. **Athena** is serverless SQL directly over S3 for ad-hoc and infrequent queries. A **lakehouse** (Apache Iceberg tables on S3, e.g. S3 Tables) gives the lake warehouse-like features: ACID updates, schema evolution, time travel.
- **Batch** processes accumulated data on a schedule (minutes to hours of latency, cheapest); **streaming** processes each event within seconds or less (Kinesis Data Streams + Flink). Pick the slowest latency the business can accept.

---

## The problem: the bakery wants answers

Throughout this series we follow **Crumb & Co.**, a bakery that takes custom cake orders online. Customers upload a photo of the cake they want and bakers see the order list. By now the business has grown: four shops, a mobile app, a loyalty programme, and smart ovens that report their temperature every few seconds.

Orders live in DynamoDB (see [NoSQL and DynamoDB](10-nosql-dynamodb.md)), customer accounts in a PostgreSQL database on RDS (see [Relational databases](09-relational-databases-rds.md)), the mobile app emits clickstream events, the payment provider is a SaaS product with its own API, and the ovens send sensor readings. The owner now asks questions like:

- *Which cakes sell best in which shop on weekends, and how did that change since last year?*
- *Do customers who browse the "custom photo" page for more than a minute actually order?*
- *Is oven 3 in the harbour shop about to fail?*

None of these can be answered by any one of those systems. The data is spread across five places, in five shapes, and the systems that hold it are busy serving customers. This is the job of **data engineering**: building the reliable plumbing that collects data from everywhere, cleans and reshapes it, and puts it somewhere analysts, dashboards and machine-learning models can use it.

### The "big data" era

For decades, a company's important data was the rows in its transactional database. Then three things changed at once, usually summarised as the "three Vs":

| V | What it means | Crumb & Co. example |
|---|---|---|
| **Volume** | Far more data than one machine can store or scan | Every tap in the mobile app, every oven reading every 5 s |
| **Velocity** | Data arrives continuously and some of it must be acted on quickly | An oven overheating must raise an alert in seconds, not tomorrow |
| **Variety** | Structured rows, semi-structured JSON, logs, images, free text | Orders (structured), app events (JSON), cake photos (binary), reviews (text) |

Users, machines and sensors generate huge amounts of data, and organisations want to capture *all* of it and derive value from it as quickly as possible. That ambition is what the rest of this post is about.

---

## OLTP vs OLAP: why analytics needs its own home

[Post 10](10-nosql-dynamodb.md) introduced two kinds of workloads. They are the foundation of everything here, so let's make them precise.

**OLTP (Online Transaction Processing)** is what your application does: *place this order*, *fetch this customer*, *update this order's status*. Each request touches a handful of rows, identified by key, and must finish in milliseconds. There are many concurrent users, and correctness of each individual write matters a lot.

**OLAP (Online Analytical Processing)** is what analysts do: *total revenue per shop per week for the last two years*. Each query reads millions or billions of rows but usually only a few columns, aggregates them, and returns a small result. There are few concurrent users, queries can take seconds or minutes, and the data is mostly appended, rarely updated.

| | OLTP | OLAP |
|---|---|---|
| Typical question | "Get order #8812" | "Revenue by shop by month for 2 years" |
| Rows touched per query | 1–100 | Millions to billions |
| Columns touched | Usually all columns of a row | A few of many columns |
| Access pattern | Point lookups by key, small updates | Large scans + aggregation |
| Writes | Constant small inserts/updates | Bulk loads (batch or micro-batch) |
| Latency target | Milliseconds | Seconds to minutes |
| Users | Thousands to millions (via the app) | Tens to hundreds (analysts, dashboards) |
| Storage layout | Row-oriented (B-trees, key-value) | **Column-oriented** |
| AWS examples | DynamoDB, RDS, Aurora | Redshift, Athena over Parquet, (and EMR/Glue for processing) |

Why not just run the analyst's query on the production database? Three reasons:

1. **It hurts customers.** A query that scans two years of orders will consume the database's CPU, memory and I/O. On DynamoDB it burns read capacity (or money in on-demand mode) and a `Scan` of a big table can take a very long time; on RDS it evicts hot pages from the buffer cache and slows every checkout.
2. **The data isn't all there.** The clickstream isn't in the orders table. The payment data is in someone else's SaaS product.
3. **The layout is wrong.** OLTP stores are optimised for reading whole rows by key. Analytics reads a few columns across all rows. That difference in physical layout is worth looking at closely, because it explains most of the technology in this post.

### Under the hood: row stores vs column stores

Imagine an orders table with 10 columns and 100 million rows. A row-oriented database stores each row's values together on disk:

```
Row store (one page holds a few whole rows):
[ord1, downtown, web, chocolate, 1, 38, 2026-11-01T09:12, cust77, card, NULL]
[ord2, harbour, app, lemon, 2, 30, 2026-11-01T09:13, cust12, cash, "no nuts"]
...
```

To compute `SUM(price) GROUP BY shop`, the database must read *every page of the table* — all 10 columns — even though it needs only two. A column-oriented store keeps each column's values together:

```
Column store (each column in its own file/segment):
shop:   [downtown, harbour, downtown, downtown, uptown, ...]
price:  [38, 30, 42, 38, 65, ...]
cake:   [chocolate, lemon, red-velvet, chocolate, custom, ...]
...
```

Now the same query reads only the `shop` and `price` segments: about 20% of the data. And it gets better:

- **Compression works far better on a column.** Values in one column have the same type and often repeat (`downtown, downtown, downtown`). Techniques like **dictionary encoding** (store each distinct string once, then small integer codes) and **run-length encoding** (`downtown ×3`) routinely shrink columns 5–10×. Less data on disk means less data to read.
- **Vectorised execution.** The CPU can process a tight array of integers with SIMD instructions far faster than it can pick fields out of heterogeneous rows.
- **Min/max statistics per block** (often called **zone maps**) let the engine skip whole blocks: if a block's `order_date` range is October and you asked for November, it is never read.

The price: writing a single row means touching every column file, so column stores are poor at OLTP-style single-row inserts and updates. That's why they are loaded in bulk. Kleppmann's *Designing Data-Intensive Applications*, chapter 3, has an excellent longer treatment of this trade-off.

> **Q&A — OLTP or OLAP: which database is "better"?**
>
> Neither; they optimise for opposite access patterns. OLTP databases (DynamoDB, RDS, Aurora) are row- or key-oriented so that fetching or updating *one* record is fast and concurrent writes are safe. OLAP engines (Redshift, Athena over Parquet, BigQuery) are column-oriented so that scanning *a few columns across billions of rows* is fast and cheap. A healthy architecture has both: the application writes to OLTP, and a pipeline copies the data into OLAP storage for analysis. In the data-engineering world, an OLAP database that is the final, curated destination of pipelines is called a **data warehouse**.

---

## Anatomy of a data pipeline

A **data pipeline** is a series of automated steps that move data from **sources** to **destinations**, changing its shape along the way. Every pipeline, however complex, is made of three kinds of step:

1. **Extract** — get the raw data out of the source system and into the pipeline.
2. **Transform** — run code over it: clean it, validate it, join it with other data, aggregate it, convert its format.
3. **Load** — write the result into the destination storage.

A fourth activity, **Analyze**, happens on the destination: analysts, data scientists, dashboards and ML models query the loaded data. Data engineers build the first three; data scientists and business analysts mostly live in the fourth.

```mermaid
flowchart LR
  subgraph Sources
    A[DynamoDB orders]
    B[RDS customers]
    C[Mobile clickstream]
    D[SaaS payments API]
    E[Oven sensors]
  end
  A & B & C & D & E --> X[Extract]
  X --> T[Transform]
  T --> L[Load]
  L --> W[(Data lake / warehouse)]
  W --> Y[Analyze: SQL, dashboards, ML]
```

### Extraction: easy or hard depends on the source

Extraction can be trivial. If the data you want is application logs that are already written to S3, "extraction" is just reading S3 objects.

It can also be hard:

- **Real-time sources.** For live sensor data you can't wait for readings to pile up in a file; each reading must be *pushed* into the pipeline as it happens.
- **Databases in use.** Copying a production table without overloading it, and then capturing every subsequent change, needs **change data capture (CDC)** — reading the database's own change log (the MySQL binlog, the PostgreSQL write-ahead log, DynamoDB Streams) rather than repeatedly querying it.
- **Third-party SaaS.** Salesforce, Zendesk or a payment provider expose data only through rate-limited APIs with pagination and authentication quirks.
- **On-premises files.** Terabytes on a NAS in a back office must be copied over the network efficiently, incrementally and with integrity checks.

AWS has a service shaped for each of these:

| Source type | AWS service | What it does |
|---|---|---|
| SaaS applications (Salesforce, ServiceNow, Zendesk, Google Analytics, …) | **Amazon AppFlow** | Managed connectors that pull (or push) records between SaaS apps and S3/Redshift on a schedule or on events, with field mapping and filtering. No code. |
| Files on on-premises storage (NFS, SMB, HDFS) or other clouds | **AWS DataSync** | An agent near the source copies files to S3/EFS/FSx with parallel transfer, incremental sync and checksums. |
| Streaming events (IoT sensors, clickstream, logs) | **Amazon Kinesis Data Streams** (or **Amazon MSK**, managed Apache Kafka) | A durable, ordered, replayable log that producers push records into and many consumers read from. |
| Relational and NoSQL databases (one-off copy + ongoing changes) | **AWS Database Migration Service (DMS)** | Full load, then CDC from the source's transaction log into S3, Kinesis, Redshift or another database. |
| Aurora / RDS / DynamoDB into Redshift | **Zero-ETL integrations** | AWS-managed, near-real-time replication of operational tables into Redshift without building a pipeline. |
| Files uploaded by partners over SFTP | **AWS Transfer Family** | Managed SFTP/FTPS/AS2 endpoints that land files directly in S3. |
| Your own application | Direct `PutObject` to S3, or `PutRecord` to Kinesis/Firehose | The simplest extract is the one you design into the app. |

### Transformation: running code over data

Transformation is "just" running code on the extracted data — but at a scale where one machine is not enough, so the code usually runs on a distributed engine. Your options, from smallest to largest:

| Engine | Best for | Notes |
|---|---|---|
| **AWS Lambda** | Small, per-event or per-file transforms (validate a JSON event, resize an image, convert one CSV) | 15-minute max runtime, up to 10 GB memory. Great glue, poor for joins across big datasets. See [Serverless](07-serverless-and-microservices.md). |
| **AWS Glue (ETL jobs)** | Serverless Apache Spark (and plain Python) batch and streaming ETL | You pay per DPU-second; no cluster to manage. Glue Studio gives a visual editor. |
| **Amazon EMR** | Managed big-data clusters: Spark, Hive, Trino, HBase, Flink | Most control and often cheapest at large, steady scale (Spot instances). EMR on EC2, EMR on EKS, or EMR Serverless. |
| **Amazon Managed Service for Apache Flink** | Real-time stream processing with state, windows, exactly-once | Formerly "Kinesis Data Analytics". The industry standard for low-latency streaming. |
| **Redshift / Athena SQL** | Transformations expressed in SQL *inside* the warehouse or lake (ELT) | `INSERT … SELECT`, CTAS, materialised views; tools like dbt orchestrate them. |

**Apache Spark** is the industry standard for large-scale batch processing, and both Glue and EMR run it, so it's worth knowing roughly how it works:

- You write a program against **DataFrames** (distributed tables) in Python (PySpark), Scala or SQL.
- A **driver** process turns your program into a plan — a DAG (directed acyclic graph) of operations. Nothing runs until you ask for a result (**lazy evaluation**), which lets Spark optimise the whole plan, for example pushing filters down to the file reader.
- Data is split into **partitions** (chunks, typically ~128 MB). Each partition is processed by a **task** running on an **executor** (a worker JVM on some machine). 1,000 partitions on 50 executors with 4 cores each means 200 tasks run in parallel.
- Operations like `filter` and `map` work on each partition independently (*narrow* transformations). Operations like `groupBy`, `join` and `distinct` need all rows with the same key on the same machine, so Spark performs a **shuffle**: every executor writes its rows out by key and every other executor fetches its share over the network. Shuffles split the job into **stages** and are usually the most expensive part of a job — and the place where **data skew** (one key with far more rows than others) makes one task run for an hour while the rest finish in a minute.

> **Q&A — Glue or EMR?**
>
> Both run Apache Spark; they differ in how much you manage. **Glue** is serverless: you hand it a script, pick a worker type and count, and pay per DPU-second while the job runs (a **DPU**, Data Processing Unit, is 4 vCPUs and 16 GB of memory). It integrates natively with the Glue Data Catalog, has job bookmarks for incremental processing, and needs zero cluster knowledge. **EMR** gives you a cluster (or EMR Serverless application) with your choice of open-source frameworks and versions, full Spark configuration, Spot instances for cheap task nodes, and long-running clusters for interactive work. Rule of thumb: start with Glue for periodic ETL jobs; move to EMR when you need frameworks Glue doesn't offer, very fine-grained tuning, or when steady, large-scale usage makes managed EC2 capacity (especially Spot) cheaper than per-DPU pricing. Glue is *not* "EMR underneath" — it is a separate serverless Spark service; they just share the same engine.

### Batch vs streaming

There are two fundamentally different ways to run transformation jobs.

**Batch processing** runs periodically over a large amount of accumulated data. Jobs often run during off-peak hours — overnight — so results are ready in the morning. A bank receives transactions all day; instead of processing each one as it occurs for reporting, it collects the whole day's transactions and runs end-of-day jobs that produce reports for stakeholders, regulators and partner systems. Crumb & Co.'s "best-selling cake by shop" dashboard is a perfect batch job: nobody needs it updated more than daily.

**Stream processing** reacts to each event (or small group of events) with a short delay — sometimes extremely short. The acceptable delay depends on the use case:

| Use case | Acceptable delay |
|---|---|
| Detect which data-centre machine is down or overloaded from its logs | A few minutes |
| Track public sentiment about a brand by analysing social-media streams, so the business can respond | Minutes |
| Fraud check on a card payment before approving it | Sub-second (it's in the request path) |
| Anomaly detection on medical sensor data so staff can respond to a patient | Sub-second to seconds |
| Crumb & Co.'s oven overheating alert | Seconds |

| | Batch | Streaming |
|---|---|---|
| Input | A bounded dataset (yesterday's files) | An unbounded, never-ending sequence of events |
| Latency | Minutes to hours | Milliseconds to seconds |
| Typical tools | Glue, EMR Spark, Redshift/Athena SQL, Step Functions schedules | Kinesis Data Streams / MSK + Managed Flink, Lambda, Firehose |
| Reprocessing after a bug | Easy: re-run the job on the same input | Harder: replay the stream from a retained offset |
| Cost | Lowest: big efficient runs, then nothing | Higher: always-on capacity |
| Hard parts | Late-arriving data, job dependencies, backfills | Ordering, state, late events, exactly-once semantics |

> **Q&A — Batch or streaming: how do I choose?**
>
> Ask the business how stale the answer may be, then pick the *slowest* option that meets it. Streaming feels modern, but it is more expensive, harder to operate, and harder to correct when you find a bug. A daily sales report built as a streaming job is over-engineering; an oven-failure alert built as a nightly batch is useless. Many real systems use both: a streaming path for "right now" signals and a batch path that recomputes accurate totals overnight. (Historically this two-path design was called the **Lambda architecture** — unrelated to AWS Lambda. Its simpler rival, the **Kappa architecture**, uses only a stream and reprocesses by replaying the log.)

#### Under the hood: what makes streaming hard

A stream processor like Apache Flink has to answer questions that a batch job never faces:

- **Event time vs processing time.** An oven reading taken at 10:00:01 may arrive at 10:00:09 because the shop's Wi-Fi hiccuped. If you compute "average temperature per minute", you must group by when the reading was *taken* (event time), not when it *arrived* (processing time).
- **Windows.** Aggregations over an infinite stream need boundaries: **tumbling windows** (fixed, non-overlapping: every minute), **sliding windows** (last 5 minutes, recomputed every 30 seconds) and **session windows** (activity separated by gaps of inactivity — perfect for "a user's browsing session").
- **Watermarks.** How long do you wait for late events before closing the 10:00–10:01 window? A **watermark** is the processor's estimate that "all events up to time T have probably arrived"; events after it are *late* and are dropped or sent to a side output.
- **State and exactly-once.** A running count per oven is **state**. Flink periodically **checkpoints** that state (to S3, in the managed service) together with the stream offsets it has read, so after a crash it restores both and continues as if nothing happened — giving exactly-once *state* updates even though the underlying delivery is at-least-once.

### Load: writing to the destination

**Load** writes the transformed data to its destination: object storage, a warehouse, a search index.

- **Amazon Data Firehose** (formerly Kinesis Data Firehose) is the purpose-built loader for streams. You send it records (directly, or by attaching it to a Kinesis stream or MSK topic), and it **buffers** them by size (1–128 MiB) or time (0–900 seconds), optionally transforms them with a Lambda function, optionally **converts JSON to Parquet or ORC** using a schema from the Glue Data Catalog, optionally **dynamically partitions** them into S3 prefixes based on fields in the record, and then delivers them to S3, Redshift, Amazon OpenSearch Service, Apache Iceberg tables, Splunk, Snowflake or HTTP endpoints. It is fully serverless and you pay per GB ingested (plus extras for conversion and dynamic partitioning).
- **AWS Glue** jobs come with built-in **sinks** (writers) for S3, the Data Catalog, JDBC databases, Redshift, DynamoDB and more.
- **Redshift `COPY`** loads files from S3 in parallel — the fastest way to bulk-load a warehouse.

> **Q&A — Kinesis Data Streams or Data Firehose?**
>
> They are often used together but do different jobs. **Kinesis Data Streams** is a durable, ordered, replayable log: you provision (or let on-demand mode manage) shards, records are retained for 24 hours by default and up to 365 days, and *many* consumers — Lambda, Flink, KCL applications — read it independently and can rewind. **Data Firehose** is a delivery pipe: no consumers, no replay, no ordering guarantees you can rely on; it batches records and writes them to a destination, with zero capacity planning. Use Streams when you need custom real-time processing, multiple readers or replay. Use Firehose when you just need "get these events into S3/Redshift/OpenSearch, in batches, as Parquet". A common pattern is `producers → Kinesis Data Streams → (Flink for alerts) + (Firehose → S3 for the lake)`.

#### Kinesis Data Streams in a little more depth

A **stream** is made of **shards**. Each record a producer writes carries a **partition key**; Kinesis hashes it (MD5) to choose a shard, so all records with the same key (say, the same oven ID) land in the same shard **in order**. At the time of writing, each shard accepts up to 1 MB/s or 1,000 records/s of writes and serves 2 MB/s of reads shared among standard consumers; **enhanced fan-out** gives each registered consumer its own 2 MB/s per shard over a push (HTTP/2) connection. In **provisioned mode** you choose the shard count and reshard (split/merge) as traffic changes; in **on-demand mode** Kinesis scales shards automatically and you pay per GB. Because each shard is ordered, the hot-key problem from DynamoDB reappears here: if one partition key produces most of the traffic, its shard throttles (`ProvisionedThroughputExceededException`) while others sit idle.

### ETL, ELT and the pipeline chain

Traditionally the three steps run in the order **Extract → Transform → Load**, abbreviated **ETL**. A newer architecture, **ELT**, swaps the last two; we'll get to why shortly.

In production, a piece of data rarely goes through one pipeline. It flows through a *chain* of pipelines and becomes more organised at each stage. Customer shopping records in a retail company might go:

```
S3 (raw records)
  └─ job: clean records (drop malformed rows, fix types, de-duplicate) ─► S3 (cleaned)
       └─ job: aggregate by region ─► S3 (one dataset per region)
            └─ job: aggregate by day ─► S3 (one per region per day)
                 └─ job: insert into analytical database ─► data warehouse
                      ├─ job: daily business-report queries ─► dashboards
                      └─ job: feature queries ─► machine-learning training
```

The first step, **data cleansing**, deserves emphasis: detecting and fixing or removing corrupt, inaccurate, duplicated or incomplete records. In practice a large share of a data engineer's time goes here, because every downstream number is only as trustworthy as the cleanest step before it.

The industry has a name for this layered approach: the **medallion architecture**.

| Layer | Also called | Contents | Who uses it |
|---|---|---|---|
| **Bronze** | raw, landing | Exactly what arrived, immutable, in its original format | Engineers, for reprocessing and audits |
| **Silver** | cleaned, conformed | Validated, de-duplicated, typed, joined, in Parquet/Iceberg | Data scientists, other pipelines |
| **Gold** | curated, marts | Business-level aggregates and models ("daily revenue per shop") | Dashboards, analysts, executives |

On S3 these are usually separate prefixes or buckets — `s3://crumb-lake/raw/`, `…/clean/`, `…/curated/` — with different access permissions and lifecycle rules.

---

## The data warehouse: Amazon Redshift

The final destination of ETL pipelines is typically a database, because each stage makes the data more organised, and the last stage is organised enough to be tables with a schema. And it is typically an OLAP database. In data engineering, such a database is called a **data warehouse**: a central, curated, query-optimised store of an organisation's historical data, integrated from many sources.

AWS's data warehouse is **Amazon Redshift**. Compared with a traditional on-premises warehouse appliance, Redshift is cloud-native: it is **elastic** (resize or let Serverless scale compute up and down), **reliable** (data is replicated within the cluster and continuously backed up to S3), and **integrated** with other AWS services (you can `COPY` data from S3 in one statement, query S3 directly with Spectrum, and replicate from Aurora or DynamoDB with zero-ETL).

### Under the hood: how Redshift runs a query

Redshift is a **massively parallel processing (MPP)**, column-oriented SQL database, derived originally from PostgreSQL (its SQL dialect still looks like PostgreSQL, but the engine underneath is entirely different).

```
                      SQL client / BI tool
                              │
                       ┌──────▼──────┐
                       │ Leader node │  parses SQL, plans, compiles,
                       └──┬───┬───┬──┘  distributes work, merges results
              ┌───────────┘   │   └───────────┐
        ┌─────▼─────┐   ┌─────▼─────┐   ┌─────▼─────┐
        │ Compute 1 │   │ Compute 2 │   │ Compute 3 │   each node split into
        │ slice│slice│  │ slice│slice│  │ slice│slice│  "slices" (a share of CPU,
        └─────┬─────┘   └─────┬─────┘   └─────┬─────┘  memory and data)
              └───────────────┼───────────────┘
                  Redshift Managed Storage (on S3, cached on local SSD)
```

- The **leader node** receives your SQL, builds a query plan, compiles it to machine code, and sends pieces to the compute nodes.
- Each **compute node** is divided into **slices**; each slice owns a portion of every table's rows and processes it in parallel with all other slices.
- Data is stored **by column** in 1 MB compressed **blocks**, each with min/max metadata (**zone maps**) so filters skip blocks that can't match.
- With **RA3** nodes (the current generation for provisioned clusters) and **Redshift Serverless**, storage is **Redshift Managed Storage**: the durable copy lives in S3 and hot blocks are cached on local SSDs, so compute and storage scale independently.

Because rows are spread across slices, *how* they are spread matters enormously for joins:

| Distribution style | How rows are placed | Use when |
|---|---|---|
| `AUTO` (default) | Redshift chooses and adapts over time | Start here |
| `KEY` | Rows with the same value of the **distribution key** go to the same slice | Large tables that are frequently joined on that column (e.g. `orders` and `order_items` on `order_id`): the join happens locally with no network shuffle |
| `EVEN` | Round-robin | Big tables not joined on a consistent key |
| `ALL` | A full copy on every node | Small, slowly changing dimension tables (`shops`, `cake_types`) that join to everything |

**Sort keys** decide the order of rows inside each slice. If `orders` is sorted by `order_date`, a query for last week touches only the blocks whose zone maps overlap last week. Pick the column you most often filter on by range — usually a date.

Other features worth knowing:

- **`COPY` from S3** loads in parallel: each slice reads files concurrently, so split input into several files (a multiple of the slice count, each roughly 1 MB–1 GB after compression) rather than one giant file.
- **Redshift Spectrum** queries data in S3 (registered in the Glue Data Catalog) from inside Redshift, so you can join warehouse tables to lake data without loading it.
- **Concurrency scaling** adds temporary capacity when many queries queue up; **workload management (WLM)** sets queues and priorities.
- **Materialized views** precompute expensive aggregates and can refresh incrementally.
- **Redshift Serverless** bills per **RPU-hour** (Redshift Processing Unit) only while queries run, billed per second with a 60-second minimum; provisioned RA3 clusters bill per node-hour (with Reserved Instance discounts). See the [pricing page](https://aws.amazon.com/redshift/pricing/) for current rates.

A gotcha that bites newcomers: **Redshift does not enforce primary key, unique or foreign key constraints.** You can declare them (the planner uses them as hints), but duplicate rows will happily load. De-duplication is the pipeline's job.

> **Q&A — Redshift or RDS/Aurora for analytics?**
>
> If the data fits on one machine and queries are modest, a read replica of your Aurora PostgreSQL database can do light reporting. But Aurora is a row store built for OLTP: a query aggregating 500 million rows reads every column of every row through one node's buffer pool. Redshift stores columns separately, compresses them, skips blocks with zone maps and splits the scan across dozens of slices — the same query can be orders of magnitude faster and cheaper. Conversely, Redshift is terrible at OLTP: single-row inserts and updates are slow and it doesn't enforce uniqueness. Use Aurora for the application; replicate into Redshift (zero-ETL makes this almost free to set up) for analytics.

---

## From ETL to ELT: the data lake

### The drawbacks of classic ETL

Classic ETL into a warehouse has served companies well for decades, but it has structural drawbacks:

1. **The schema must be designed first.** Data scientists and analysts carefully design the final tables *before* any data flows. Every question you'll ask must be anticipated.
2. **The raw data is lost.** Once data has been transformed and loaded, the original is usually discarded. If someone later needs a field that wasn't extracted — say, the device type in the clickstream — then (a) it's impossible to recover it for historical data, and (b) for new data you must revamp the pipeline to extract, process and load the extra field.
3. **Every new use case is a pipeline change.** The data engineering team becomes a bottleneck.

The good thing about ETL is that it **saves storage**: you only keep the refined result. When storage was expensive, that was decisive.

### Why the cloud flipped it

Object storage changed the economics. S3 Standard costs on the order of two cents per GB-month at the time of writing, with colder storage classes far cheaper, and it scales without limit. Keeping *everything* raw is now affordable. That led to the shift from **ETL to ELT**:

- **Extract** data from sources and **Load** it — unprocessed — into object storage.
- Each BI or data-science team designs its **own Transform** phase that runs against the raw data whenever it needs to.

Advantages of ELT:

- **All raw data is kept**, so any future question can be answered on full history, and any bug in a transformation can be fixed by re-running it.
- **No schema is needed until you actually transform.** This is called **schema-on-read**, as opposed to ETL's **schema-on-write**.
- Teams work independently; ingestion is decoupled from interpretation.
- Transformation can use the scalable engines of the destination (Athena, Redshift, Spark) instead of a fixed ETL server.

A concrete AWS example of ELT: stream database **change data capture** records (from DMS or DynamoDB Streams) into Data Firehose, use **dynamic partitioning** to write each source table's changes into its own S3 prefix (`table=orders/…`, `table=customers/…`), and let downstream jobs merge those changes into clean tables later. The raw change log stays in S3 forever as the source of truth.

> **Q&A — ETL or ELT? Schema-on-write or schema-on-read?**
>
> **ETL / schema-on-write**: you define the structure up front, transform data into it on the way in, and reject anything that doesn't fit. Queries are fast and consumers get clean, documented tables; but you lose the raw data and every new question means changing the pipeline. **ELT / schema-on-read**: you land everything raw and cheap, and impose structure only when someone reads it. You keep full flexibility and history, but without discipline the lake becomes a mess and every consumer re-solves the same parsing problems. Real systems do both: ELT into a raw (bronze) zone, then ETL-style curated transformations into silver and gold tables with well-defined schemas. ETL still wins when data must be filtered *before* storage — for example, removing personal data that you are not allowed to keep.

### What a data lake is

The essential component of ELT is effectively infinite, cheap storage that accepts any data in any format. In data engineering this is called a **data lake**: a central repository that stores structured, semi-structured and unstructured data at any scale, in its native format, until it's needed.

In practice a data lake is rarely *just* object storage. It's a mix: object storage (S3) for raw files and large analytical datasets, plus relational and NoSQL databases for structured data that lives elsewhere. You throw unstructured raw data into object storage and keep structured data in databases; the **lake management layer** ties it together and is responsible for **data discovery** (what exists, where, in what shape), **sharing** and **access control**.

On AWS the storage layer is S3, and a typical lake layout is:

```
s3://crumb-lake-123456789012/
  raw/                         ← bronze: as delivered, immutable
    orders/ingest_date=2026-11-01/part-0000.json.gz
    clickstream/year=2026/month=11/day=01/hour=09/…
    oven-readings/…
  clean/                       ← silver: Parquet/Iceberg, typed, de-duplicated
    orders/order_date=2026-11-01/…parquet
  curated/                     ← gold: aggregates for dashboards
    daily_revenue_by_shop/…
  athena-results/              ← query output (with a lifecycle rule to expire it)
```

### The central problem: finding anything

Storing raw data is easy. *Finding* it later is the hard part. If you had processed the data and loaded it into a database, you would navigate **database → table → schema** and know exactly where everything is and what type each field has. But with machine logs dumped as files into S3, how do you find, say, all logs produced by one particular EC2 instance? S3 only knows keys and bytes; it has no idea that the bytes are JSON with an `instanceId` field.

Without a solution, the lake turns into what practitioners call a **data swamp**: petabytes nobody can find, trust or use. The solution has two parts: **metadata** (describe what the files contain) and **governance** (control and audit who may see what). On AWS those are **AWS Glue** and **AWS Lake Formation**.

> **Q&A — Data warehouse, data lake or lakehouse?**
>
> | | Data warehouse | Data lake | Lakehouse |
> |---|---|---|---|
> | Stores | Curated, structured tables | Anything, raw, any format | Open-format tables (e.g. Iceberg/Parquet) on object storage |
> | Schema | On write | On read | On write for tables, with schema evolution |
> | Engine | Tightly coupled (Redshift) | Any (Athena, Spark, Redshift Spectrum) | Any engine that speaks the table format |
> | Updates/deletes | Full SQL, ACID | Rewriting files by hand | ACID `MERGE`/`UPDATE`/`DELETE` via the table format |
> | Strengths | Fast, concurrent BI; mature SQL | Cheap, flexible, keeps history, ML-friendly | Lake economics with warehouse-like reliability |
> | AWS | Redshift | S3 + Glue Catalog + Athena/EMR | S3 Tables or Iceberg on S3 + Glue Catalog, queried by Athena/Redshift/EMR |
>
> Most mature platforms combine them: a lake (or lakehouse) as the system of record and a warehouse for the hottest, most concurrent dashboards.

### The lakehouse and open table formats

Plain files in S3 have limitations a database doesn't: you can't atomically update one row; two writers can corrupt each other; a reader can see a half-written dataset; renaming a column means rewriting everything. **Open table formats** — **Apache Iceberg**, **Delta Lake** and **Apache Hudi** — fix this by adding a metadata layer on top of Parquet files:

- A table is a set of data files plus **metadata files** listing exactly which data files make up each **snapshot** of the table.
- A write creates new data files and then atomically swaps a pointer to a new snapshot (in the catalog). Readers see either the old snapshot or the new one, never a mix: **ACID transactions** on object storage.
- Old snapshots remain readable for a while: **time travel** (`SELECT … FOR TIMESTAMP AS OF …`) and easy rollback.
- Columns are tracked by ID, so **schema evolution** (add, drop, rename, widen) is safe and cheap; **hidden partitioning** means users filter on `ordered_at` and the engine figures out partitions itself.
- Row-level `UPDATE`, `DELETE` and `MERGE` work — essential for applying CDC and for privacy deletion requests.

Iceberg has become the most widely supported of the three on AWS: Athena, Redshift, EMR, Glue and Firehose read and write it, and **Amazon S3 Tables** (table buckets) store Iceberg tables with automatic maintenance such as compaction and snapshot expiry. A lake built on such tables is called a **lakehouse**.

---

## File formats and partitioning: where the money is

Before we meet Glue and Athena, you need to know how files should be laid out, because in a data lake the *file layout is the index*. It decides how much data a query must read, and Athena and Redshift Spectrum charge by bytes scanned.

### Row formats vs columnar formats

| Format | Layout | Schema | Splittable | Compression | Best for |
|---|---|---|---|---|---|
| **CSV** | Row, text | None (header at best) | Yes (uncompressed) | Poor; gzip makes it unsplittable | Interchange with humans and spreadsheets |
| **JSON / JSON Lines** | Row, text | Self-describing per record | JSON Lines yes | Poor | Raw event landing, flexible schemas |
| **Avro** | Row, binary | Embedded, with evolution rules | Yes | Good | Streaming, Kafka messages, write-heavy raw zones |
| **Parquet** | Columnar, binary | Embedded | Yes | Excellent | Analytics — the default choice |
| **ORC** | Columnar, binary | Embedded | Yes | Excellent | Analytics, Hive ecosystem |

A **splittable** file can be divided so multiple workers read different parts of it in parallel. One 10 GB gzip-compressed CSV can only be read by one worker from start to end; the same data as 80 Parquet files of 128 MB each can be read by 80 workers at once.

**JSON Lines** (also called NDJSON) is the standard for raw events: one complete JSON object per line, no commas between lines and no surrounding array brackets:

```json
{"customerName":"tom","item":"socks","quantity":2,"price":3}
{"customerName":"jack","item":"tree","quantity":1}
{"customerName":"alice","item":"soda","quantity":2,"price":3}
{"customerName":"json","item":"book","price":3}
```

(A common mistake is to put a comma at the end of each line, which makes the file neither valid JSON nor valid JSON Lines.)

### Under the hood: inside a Parquet file

A **Parquet** file is organised as:

```
Parquet file
├── Row group 1   (e.g. ~128 MB of rows)
│   ├── Column chunk: order_id   → pages (compressed, encoded)
│   ├── Column chunk: shop       → pages (dictionary-encoded: 4 distinct values)
│   ├── Column chunk: price      → pages
│   └── …
├── Row group 2
│   └── …
└── Footer: schema + for every row group and column: offset, size,
            min/max value, null count
```

When an engine reads a Parquet file it first reads the **footer**, then:

1. **Column pruning (projection pushdown):** it reads only the column chunks your query references.
2. **Predicate pushdown:** using the min/max statistics, it skips entire row groups that cannot contain matching rows (`WHERE price > 100` skips row groups whose max price is 65).
3. **Decoding:** dictionary and run-length encoding plus a compression codec (Snappy is fast; ZSTD compresses better) keep the bytes actually read small.

Sorting data by a commonly filtered column before writing makes the min/max ranges tight and predicate pushdown far more effective.

### Partitioning: skipping whole directories

**Partitioning** splits a dataset into separate S3 prefixes by the value of one or more columns, using the **Hive-style** `column=value` naming convention:

```
s3://crumb-lake/clean/orders/order_date=2026-11-01/part-0000.parquet
s3://crumb-lake/clean/orders/order_date=2026-11-02/part-0000.parquet
…
```

The catalog records each partition and its location. A query with `WHERE order_date = '2026-11-01'` reads only that prefix — the engine never even lists the others. This is **partition pruning**, and it's the single biggest cost lever in a data lake.

How much difference does it make? Say Crumb & Co. keeps a year of order events, 500 GB as raw JSON, with 10 fields, and the analyst asks for revenue by shop for one month. At Athena's price of $5 per TB scanned (at the time of writing):

| Layout | Data scanned | Cost per query |
|---|---|---|
| Raw JSON, unpartitioned | 500 GB (everything) | ~$2.44 |
| Parquet + Snappy (≈10× smaller), unpartitioned | 50 GB | ~$0.24 |
| Parquet, partitioned by month | ~4.2 GB (one month) | ~$0.02 |
| …reading only 2 of 10 columns | ~0.8 GB | ~$0.004 |

Same answer, ~600× cheaper, and proportionally faster. Now multiply by a dashboard that refreshes every 15 minutes.

Partitioning has its own traps:

- **Choose low-to-medium cardinality columns you filter on.** Date is the classic. Partitioning by `customer_id` would create millions of tiny partitions.
- **The small-files problem.** Every file has fixed overhead (an S3 request, a footer read, a task to schedule). A million 10 KB files is dramatically slower than a hundred 100 MB files holding the same data. Streaming ingestion naturally creates small files, so you run **compaction** jobs that rewrite them into files of roughly 128 MB–1 GB (Iceberg and S3 Tables can do this automatically).
- **Too many partitions** slows down query planning, because the engine must fetch partition metadata from the catalog. **Partition projection** in Athena avoids the catalog lookup entirely by computing partition locations from a rule (e.g. "`order_date` is every day from 2024-01-01 to today").

> **Q&A — Partitioning or sorting/bucketing?**
>
> **Partitioning** splits data into separate directories by a column's value, and the engine skips whole directories — ideal for a low-cardinality column used in almost every query, like date. **Sorting** (or clustering) orders rows *within* files so Parquet min/max statistics can skip row groups — ideal for a high-cardinality column you filter by range, like `customer_id` or a timestamp. **Bucketing** hashes a column into a fixed number of files per partition so joins and lookups on that column read one bucket. Use partitioning for the coarse cut and sorting for the fine cut; never partition by a column with millions of values.

---

## AWS Glue: the catalog, crawlers and ETL jobs

**Data governance** — knowing what data exists, what it means, who owns it, who may access it, and how it's protected — is the most important job of a data lake management system. It lets you associate **metadata** with raw data so it can be discovered, and configure access control and security policies. AWS splits this between two services:

- **AWS Glue** handles the **discovery** side: a central catalog of table definitions, crawlers that build it, and ETL jobs that process data.
- **AWS Lake Formation**, built on top of the Glue Data Catalog, handles **governance and fine-grained access control**.

AWS Glue is easiest to understand as the "brain" of the data lake. It connects to many storage services — S3, DynamoDB, RDS/Aurora, Redshift, JDBC databases, Kafka, and third-party stores outside AWS — records what they contain, and lets query engines find and read that data.

### The Glue Data Catalog

How do you run SQL over files in S3? The trick is that a **table** doesn't have to own its data. The **Glue Data Catalog** stores *only metadata*:

```
Data Catalog
└── Database: crumb_lake               (just a namespace)
    └── Table: orders
        ├── Columns: order_id string, shop string, cake string, quantity int, price double, …
        ├── Partition keys: order_date string
        ├── Location: s3://crumb-lake/clean/orders/
        ├── Format: Parquet (SerDe + input/output format)
        └── Partitions: order_date=2026-11-01 → s3://…/order_date=2026-11-01/
                        order_date=2026-11-02 → s3://…/order_date=2026-11-02/ …
```

It's like a database table whose **data lives in S3** and whose **schema lives in Glue**. Any engine that understands the catalog can then query the table: Athena, Redshift Spectrum, EMR (Spark, Hive, Trino), Glue jobs, Lake Formation and QuickSight. The catalog is compatible with the **Apache Hive Metastore**, which is why open-source engines speak it natively. There is one Data Catalog per account per region. At the time of writing, the first million objects stored and the first million requests per month are free.

This is the **schema-on-read** idea made concrete: the files don't change, but now they have a schema you can query by.

### Crawlers: inferring schemas automatically

You can define tables manually (via the console, `CREATE EXTERNAL TABLE` DDL in Athena, the API, or IaC). Or you can let a **Glue crawler** do it. A crawler:

1. Connects to a **data store** (an S3 path, a JDBC database, DynamoDB, …).
2. Samples files and runs **classifiers** — built-in ones recognise JSON, CSV, Parquet, ORC, Avro, XML and common log formats; you can add custom grok, JSON-path, XML or CSV classifiers.
3. **Infers a schema**, merging compatible schemas across files. If some records lack a field, the field still appears in the table and missing values read as `NULL`.
4. **Detects partitions** from the folder structure (`order_date=2026-11-01/` becomes a partition column named `order_date`; folders without `=` become `partition_0`, `partition_1`, …).
5. **Creates or updates tables** in the catalog according to its **schema change policy** (update the table, add new columns only, or just log changes) and handles deleted objects (delete the table, mark it deprecated, or log).

Take the four order records shown earlier. A crawler pointed at their folder would produce a table with `customername string, item string, quantity int, price int`. Note two details: column names are **lowercased** (`customerName` becomes `customername`), and the records missing `quantity` or `price` simply return `NULL` for those columns.

Crawlers can run on demand, on a schedule, or triggered by S3 events (crawling only changed folders, which is much cheaper for big lakes). They are billed per DPU-hour (per second, with a 10-minute minimum per run at the time of writing).

> **Q&A — Crawler or manually defined table?**
>
> Crawlers are great for exploration and for messy, evolving raw zones: point and go. But inference is a guess — a column that is sometimes `"12"` and sometimes `12` may be typed as `string`; an unexpected folder can produce a surprise extra table; and crawling a huge lake repeatedly costs time and money. For curated (silver/gold) tables, define the schema explicitly in code (Glue table definitions in CDK, Athena DDL, or tables created by your Spark/Iceberg jobs) so the contract with consumers is versioned and reviewed. For partition discovery on predictable layouts, prefer **partition projection** or have the writing job register partitions, rather than re-crawling.

### Glue ETL jobs

A **Glue job** is your transformation code, run on serverless infrastructure. Job types:

- **Spark** (batch) — PySpark or Scala, on a chosen number of workers (worker types like G.1X = 1 DPU, G.2X = 2 DPUs…).
- **Spark Streaming** — reads from Kinesis or Kafka in micro-batches.
- **Python shell** — a single small Python process for lightweight tasks.

Glue adds a few things on top of plain Spark:

- **DynamicFrame**: a DataFrame variant that tolerates inconsistent schemas (a field that is sometimes a string and sometimes a number becomes a "choice" type you resolve explicitly). You can convert freely to and from Spark DataFrames.
- **Job bookmarks**: Glue remembers which files (or which rows, for JDBC sources) a job has already processed, so each run handles only new data — incremental ETL without writing your own state tracking.
- **Glue Studio**: a visual drag-and-drop editor that generates the PySpark script for you, plus notebooks and interactive sessions for development.
- **Glue Data Quality**: rules written in DQDL (e.g. `IsComplete "price"`, `ColumnValues "quantity" > 0`) evaluated against catalog tables or within jobs.
- **Connections** to JDBC databases, Kafka and other stores, including inside your VPC.
- **Triggers and workflows** to chain crawlers and jobs (many teams use Step Functions or Amazon MWAA, managed Apache Airflow, for orchestration instead).
- **Flex execution** runs non-urgent jobs on spare capacity at a lower price.

A minimal Glue PySpark job that turns the raw orders into clean Parquet looks like this:

```python
import sys
from awsglue.context import GlueContext
from awsglue.job import Job
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from pyspark.sql import functions as F

args = getResolvedOptions(sys.argv, ["JOB_NAME", "OUTPUT_PATH"])
glue = GlueContext(SparkContext.getOrCreate())
job = Job(glue)
job.init(args["JOB_NAME"], args)

# Read via the catalog; the bookmark (transformation_ctx) makes this incremental.
raw = glue.create_dynamic_frame.from_catalog(
    database="crumb_lake", table_name="raw_orders", transformation_ctx="raw"
).toDF()

clean = (
    raw.dropDuplicates(["orderid"])
       .filter(F.col("orderid").isNotNull() & (F.col("quantity") > 0))
       .withColumn("ordered_at", F.to_timestamp("orderedat"))
       .withColumn("order_date", F.to_date("ordered_at"))
       .select("orderid", "shop", "channel", "cake", "quantity", "price",
               "ordered_at", "order_date")
)

(clean.repartition("order_date")            # roughly one file per day
      .write.mode("append")
      .partitionBy("order_date")
      .parquet(args["OUTPUT_PATH"]))

job.commit()   # saves the bookmark
```

At the time of writing Glue ETL jobs cost $0.44 per DPU-hour, billed per second with a 1-minute minimum (Glue 2.0 and later); a 10-minute job on 10 DPUs costs about $0.73. See [Glue pricing](https://aws.amazon.com/glue/pricing/).

---

## AWS Lake Formation: governance

The catalog tells you *what* exists. **AWS Lake Formation** controls *who can see it*, centrally, at a much finer grain than S3 permissions can express.

With plain IAM and S3 bucket policies (see [IAM](02-iam.md) and [S3](03-storage-s3-ebs-efs.md)), access is per object or prefix: you can grant a role `s3:GetObject` on `clean/orders/*`, but you can't say "the marketing team may see the `orders` table but not the `customer_email` column, and only rows for the shops they manage". Files don't know about columns and rows. Lake Formation does, because it governs the *catalog tables*:

- **Register S3 locations** with Lake Formation. Lake Formation then becomes the gatekeeper: integrated engines (Athena, Redshift Spectrum, EMR, Glue) ask it for permission and it **vends temporary credentials** scoped to exactly the data the principal may read.
- **Grant permissions** with database-like semantics: `SELECT`, `INSERT`, `ALTER`, `DROP`, `DESCRIBE` on databases, tables and **columns**.
- **Data filters** add **row-level** and **cell-level** security (`shop = 'harbour'`).
- **LF-Tags** enable **tag-based access control** at scale: tag columns `sensitivity=pii` and tables `domain=sales`, then grant "analysts may read `domain=sales` AND `sensitivity=public`". New tables inherit access by tag instead of needing new grants.
- **Cross-account sharing** shares catalog tables with other AWS accounts (via AWS RAM) without copying data — the basis of a **data mesh**, where each domain team owns its data products in its own account.
- **Audit**: data access through Lake Formation is logged in CloudTrail.

By default, for backward compatibility, new accounts run the catalog in an "IAM-only" mode (a special `IAMAllowedPrincipals` group has access to everything, so IAM policies alone decide). You opt tables into Lake Formation permissions, and **hybrid access mode** lets you migrate gradually.

> **Q&A — Lake Formation permissions or IAM/S3 bucket policies?**
>
> IAM and bucket policies speak in **files and prefixes**; Lake Formation speaks in **databases, tables, columns and rows**. If every consumer may see every column of a dataset, IAM is simpler. As soon as you need column masking, row filters, tag-based policies across hundreds of tables, or cross-account sharing of tables, Lake Formation is the right tool. Note that they combine: under Lake Formation, a principal still needs IAM permission to *call* Athena or Glue, while Lake Formation decides *which data* those calls may return. A frequent setup bug is granting one without the other.

---

## Analysis: Athena and QuickSight

Once data is in the lake and catalogued, it's time for the fourth step: analysis, typically done by data scientists and business analysts.

### Amazon Athena

**Amazon Athena** is a serverless, interactive SQL query service over data in S3 (and, through connectors, other sources). From the user's side it is "just" a SQL editor: pick a database from the catalog, type standard SQL, get results. There are no servers or clusters to create.

Under the hood:

- Athena's SQL engine is based on **Trino** (formerly PrestoSQL), a distributed query engine. When you submit a query, a coordinator plans it, fetches table and partition metadata from the Glue Data Catalog, prunes partitions, and fans the work out to a large shared fleet of workers that read S3 directly in parallel, applying Parquet/ORC column pruning and predicate pushdown.
- Results are written as CSV to an S3 **query result location** (plus a metadata file), and you can download them or fetch them via the API.
- **Workgroups** separate users and teams: each has its own result location, encryption settings, per-query **data-scanned limits** (a cost guard), CloudWatch metrics and tags for cost allocation.

Pricing (at the time of writing): **$5 per TB scanned**, rounded up to the nearest MB with a **10 MB minimum** per query. DDL statements (`CREATE TABLE`, `ALTER TABLE ADD PARTITION`) and failed queries are free. For predictable heavy use you can buy **provisioned capacity** (DPU-hours) instead. Since you pay for bytes scanned, everything in the "file formats and partitioning" section translates directly into money.

Things Athena can do beyond `SELECT`:

- **CTAS** (`CREATE TABLE AS SELECT`) and `INSERT INTO`: write query results as a new Parquet/ORC table, optionally partitioned — a one-statement ELT transformation. (A single CTAS or `INSERT INTO` can create at most 100 partitions.)
- **`UNLOAD`**: write results to S3 in Parquet, ORC, Avro or JSON.
- **Iceberg tables**: `CREATE TABLE … TBLPROPERTIES ('table_type'='ICEBERG')`, then `UPDATE`, `DELETE`, `MERGE INTO`, time travel, `OPTIMIZE` (compaction) and `VACUUM`.
- **Federated queries**: Lambda-based connectors let you `JOIN` S3 data with DynamoDB, RDS, CloudWatch Logs and more.
- **Partition projection**: compute partitions from table properties instead of storing them.
- **Athena for Apache Spark**: run PySpark notebooks with the same serverless model.

> **Q&A — Athena or Redshift?**
>
> **Athena** is serverless SQL over files in S3: nothing to provision, pay per TB scanned, ideal for ad-hoc exploration, infrequent reports, and querying the lake directly. Costs and latency depend heavily on file layout, and very high concurrency or complex, repeated joins get expensive. **Redshift** is a warehouse with its own optimised storage, distribution and sort keys, result caching, materialized views and workload management, ideal for dashboards hit by many users all day and for complex joins over large curated tables, at a more predictable cost. They share the Glue catalog, and Redshift Spectrum lets Redshift query the same S3 tables, so a common pattern is: everything in the lake queryable by Athena; the hot, curated gold tables loaded into Redshift for BI.

### Amazon QuickSight

**Amazon QuickSight** is AWS's business-intelligence (BI) service for building interactive **dashboards**. (At the time of writing AWS has been folding QuickSight's capabilities into a broader product called Amazon Quick Suite; the dashboarding concepts below are unchanged — check the console for current naming.)

- **Data sources**: Athena, Redshift, RDS/Aurora, S3 files, many SaaS sources.
- **Datasets**: a prepared view of a source (joins, calculated fields, filters). You can query the source **directly** each time, or import it into **SPICE** — an in-memory, columnar engine that makes dashboards fast and avoids re-scanning (and re-paying for) Athena on every view.
- **Analyses** are where authors build visuals; **dashboards** are published, read-only versions for readers, which can be embedded in your own applications.
- **Row-level security** restricts what each reader sees (the harbour shop manager sees only harbour's numbers).
- Natural-language querying ("Q"/generative BI) lets users ask questions in plain English.
- Pricing is per user (authors and readers) or capacity-based; see the pricing page.

A Crumb & Co. dashboard might read the gold `daily_revenue_by_shop` table through Athena into SPICE, refreshed nightly after the batch job finishes.

---

## Putting it together: Crumb & Co.'s data platform

Here is the full picture for the bakery, combining batch and streaming:

```mermaid
flowchart LR
  subgraph Sources
    DDB[(DynamoDB orders)]
    RDS[(RDS customers)]
    APP[Mobile app events]
    OVEN[Oven sensors]
    PAY[Payments SaaS]
  end
  DDB -- DynamoDB export / Streams --> RAW
  RDS -- DMS CDC --> RAW
  PAY -- AppFlow --> RAW
  APP -- Firehose: JSON->Parquet, partitioned --> RAW
  OVEN --> KDS[Kinesis Data Streams]
  KDS --> FLINK[Managed Flink: 1-min windows]
  FLINK -- overheating --> SNS[SNS alert to shop manager]
  KDS --> FH[Firehose] --> RAW
  RAW[(S3 raw / bronze)] --> GLUE[Glue jobs, nightly]
  GLUE --> CLEAN[(S3 clean / silver, Iceberg)]
  CLEAN --> GOLD[(S3 curated / gold)]
  CAT[[Glue Data Catalog + Lake Formation]] -.-> RAW & CLEAN & GOLD
  GOLD --> ATH[Athena] --> QS[QuickSight dashboards]
  GOLD --> RS[Redshift Serverless] --> QS
  CLEAN --> ML[SageMaker: demand forecast]
```

- **Batch path**: overnight, Glue jobs read the day's raw data (job bookmarks ensure only new files), clean and merge it into silver Iceberg tables, then compute gold aggregates. A Step Functions workflow (see [Sagas and Step Functions](15-distributed-transactions-sagas.md)) orchestrates: run jobs → run data-quality rules → refresh QuickSight SPICE → notify.
- **Streaming path**: ovens push readings to Kinesis Data Streams (partition key = oven ID). A Flink application computes per-oven 1-minute averages with event-time windows and publishes an alert to SNS (see [Messaging and events](13-messaging-and-events.md)) when a threshold is crossed. Firehose also writes every reading to the lake for later analysis.
- **Governance**: Lake Formation hides customer emails from analysts and limits shop managers to their own shop's rows.

---

## Hands-on lab: a mini data lake with S3, Glue and Athena

We'll build the core of the batch path: an S3 data lake, a Glue database and crawler, and an Athena workgroup — with AWS CDK in TypeScript (see [Infrastructure as Code](08-infrastructure-as-code.md) if CDK is new to you). Then we'll load a month of synthetic Crumb & Co. orders as raw JSON Lines, let the crawler discover the schema and partitions, query it with Athena, convert it to partitioned Parquet with one CTAS statement, and measure how much less data the same query scans.

**What you need**: an AWS account you can experiment in, AWS CLI v2 configured, Node.js 20+, the CDK CLI (`npm install -g aws-cdk`), Python 3, and a bootstrapped account/region (`cdk bootstrap`). Region: `us-east-1`.

> **Cost note.** This lab is *nearly* free but not entirely free-tier. The Glue crawler bills per DPU-hour with a 10-minute minimum per run — roughly $0.15 per run at the time of writing. Athena queries over a few MB cost a fraction of a cent each (10 MB minimum per query). S3 storage for ~20 MB is negligible. Expect well under $1 in total if you clean up.

### Step 1: Create the CDK project

```bash
mkdir crumb-lake && cd crumb-lake
cdk init app --language typescript
```

### Step 2: Define the stack

Replace `lib/crumb-lake-stack.ts` with:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as iam from 'aws-cdk-lib/aws-iam';
import * as glue from 'aws-cdk-lib/aws-glue';
import * as athena from 'aws-cdk-lib/aws-athena';

export class CrumbLakeStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // 1. The data lake bucket: private, encrypted, TLS-only.
    const lake = new s3.Bucket(this, 'LakeBucket', {
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      encryption: s3.BucketEncryption.S3_MANAGED,
      enforceSSL: true,
      removalPolicy: cdk.RemovalPolicy.DESTROY, // lab only!
      autoDeleteObjects: true,                  // lab only!
      lifecycleRules: [
        // Athena result files are disposable; don't pay to keep them.
        { prefix: 'athena-results/', expiration: cdk.Duration.days(7) },
      ],
    });

    // 2. A Glue database: just a namespace in the Data Catalog.
    const databaseName = 'crumb_lake';
    const db = new glue.CfnDatabase(this, 'LakeDatabase', {
      catalogId: this.account,
      databaseInput: {
        name: databaseName,
        description: 'Crumb & Co. data lake',
      },
    });

    // 3. A role the crawler assumes. It may read only the raw zone.
    const crawlerRole = new iam.Role(this, 'CrawlerRole', {
      assumedBy: new iam.ServicePrincipal('glue.amazonaws.com'),
      managedPolicies: [
        iam.ManagedPolicy.fromAwsManagedPolicyName('service-role/AWSGlueServiceRole'),
      ],
    });
    lake.grantRead(crawlerRole, 'raw/*');

    // 4. The crawler: infers schema + partitions under raw/orders/.
    const crawler = new glue.CfnCrawler(this, 'RawOrdersCrawler', {
      name: 'crumb-raw-orders',
      role: crawlerRole.roleArn,
      databaseName,
      tablePrefix: 'raw_',
      targets: {
        s3Targets: [{ path: `s3://${lake.bucketName}/raw/orders/` }],
      },
      schemaChangePolicy: {
        updateBehavior: 'UPDATE_IN_DATABASE',
        deleteBehavior: 'LOG',
      },
    });
    crawler.addDependency(db);

    // 5. An Athena workgroup with a per-query cost guard.
    new athena.CfnWorkGroup(this, 'AnalyticsWorkgroup', {
      name: 'crumb-analytics',
      recursiveDeleteOption: true,
      workGroupConfiguration: {
        enforceWorkGroupConfiguration: true,
        publishCloudWatchMetricsEnabled: true,
        bytesScannedCutoffPerQuery: 1_000_000_000, // cancel any query scanning > 1 GB
        resultConfiguration: {
          outputLocation: `s3://${lake.bucketName}/athena-results/`,
        },
      },
    });

    new cdk.CfnOutput(this, 'LakeBucketName', { value: lake.bucketName });
  }
}
```

A few things to notice:

- We use the L1 (`Cfn*`) constructs for Glue and Athena because they are stable in `aws-cdk-lib`; higher-level Glue constructs exist in the separate experimental `@aws-cdk/aws-glue-alpha` package.
- `lake.grantRead(crawlerRole, 'raw/*')` scopes the crawler to the raw zone: least privilege, as in [IAM](02-iam.md). The managed `AWSGlueServiceRole` policy lets it write to the catalog and to CloudWatch Logs.
- `bytesScannedCutoffPerQuery` is the workgroup's cost guard: Athena cancels any query in this workgroup that scans more than 1 GB.

Deploy it:

```bash
cdk deploy
```

Note the `LakeBucketName` output and save it in a shell variable:

```bash
export LAKE=$(aws cloudformation describe-stacks --stack-name CrumbLakeStack \
  --query "Stacks[0].Outputs[?OutputKey=='LakeBucketName'].OutputValue" --output text)
echo $LAKE
```

### Step 3: Generate and upload raw data

Create `make_orders.py` in the project root. It writes 30 days of orders as JSON Lines, one folder per ingestion day in Hive-style naming, and deliberately leaves out the price on ~2% of records, as real raw data does:

```python
"""Generate a month of synthetic Crumb & Co. orders as JSON Lines."""
import datetime
import json
import pathlib
import random
import uuid

random.seed(42)
SHOPS = ["downtown", "harbour", "uptown", "airport"]
CAKES = {"chocolate-fudge": 38, "lemon-drizzle": 30, "red-velvet": 42,
         "carrot": 34, "custom-photo": 65}
CHANNELS = ["web", "mobile", "in-store"]
START = datetime.date(2026, 10, 1)
OUT = pathlib.Path("data/raw/orders")

for d in range(30):
    day = START + datetime.timedelta(days=d)
    folder = OUT / f"ingest_date={day.isoformat()}"
    folder.mkdir(parents=True, exist_ok=True)
    with open(folder / "orders.jsonl", "w") as f:
        for _ in range(random.randint(1500, 2500)):
            cake = random.choice(list(CAKES))
            ts = datetime.datetime.combine(
                day, datetime.time(random.randint(7, 20), random.randint(0, 59)))
            rec = {
                "orderId": str(uuid.uuid4()),
                "shop": random.choice(SHOPS),
                "channel": random.choice(CHANNELS),
                "cake": cake,
                "quantity": random.choice([1, 1, 1, 2, 3]),
                "orderedAt": ts.isoformat() + "Z",
            }
            if random.random() > 0.02:   # ~2% of records arrive without a price
                rec["price"] = CAKES[cake]
            f.write(json.dumps(rec) + "\n")

print("done")
```

Run it and upload:

```bash
python3 make_orders.py
aws s3 cp data/raw s3://$LAKE/raw/ --recursive
aws s3 ls s3://$LAKE/raw/orders/ | head
```

You should see 30 `ingest_date=…/` prefixes.

### Step 4: Run the crawler

```bash
aws glue start-crawler --name crumb-raw-orders

# Poll until it returns to READY (usually 1–2 minutes)
aws glue get-crawler --name crumb-raw-orders --query Crawler.State --output text
```

Then inspect what it built:

```bash
aws glue get-table --database-name crumb_lake --name raw_orders \
  --query "Table.{columns: StorageDescriptor.Columns[].[Name,Type], partitions: PartitionKeys[].Name, location: StorageDescriptor.Location}"

aws glue get-partitions --database-name crumb_lake --table-name raw_orders \
  --query "length(Partitions)"
```

You should see columns `orderid`, `shop`, `channel`, `cake`, `quantity`, `orderedat`, `price` (note the lowercasing), a partition key `ingest_date`, and 30 partitions. The crawler understood the folder layout as partitions and merged records with and without `price` into one schema.

If the crawler fails with an access error and your account has Lake Formation permissions enabled (not the default), grant the crawler role `CREATE_TABLE` on the `crumb_lake` database in the Lake Formation console.

### Step 5: Query with Athena

You can use the Athena console (choose the `crumb-analytics` workgroup and the `crumb_lake` database) or the CLI. For the CLI, define a small helper in your shell:

```bash
run_q () {
  local id state
  id=$(aws athena start-query-execution --work-group crumb-analytics \
        --query-execution-context Database=crumb_lake \
        --query-string "$1" --query QueryExecutionId --output text)
  while true; do
    state=$(aws athena get-query-execution --query-execution-id "$id" \
              --query QueryExecution.Status.State --output text)
    case "$state" in SUCCEEDED|FAILED|CANCELLED) break ;; esac
    sleep 2
  done
  echo "State: $state   Bytes scanned: $(aws athena get-query-execution \
        --query-execution-id "$id" \
        --query QueryExecution.Statistics.DataScannedInBytes --output text)"
  [ "$state" = "SUCCEEDED" ] && aws athena get-query-results \
        --query-execution-id "$id" --max-items 15 --output table
}
```

Best sellers by shop:

```bash
run_q "SELECT shop, cake, SUM(quantity) AS cakes, SUM(quantity * price) AS revenue
       FROM raw_orders
       GROUP BY shop, cake
       ORDER BY revenue DESC
       LIMIT 10"
```

A data-quality check — how many orders arrived without a price?

```bash
run_q "SELECT COUNT(*) AS missing_price FROM raw_orders WHERE price IS NULL"
```

Partition pruning on the raw table — one week only:

```bash
run_q "SELECT shop, SUM(quantity * price) AS revenue
       FROM raw_orders
       WHERE ingest_date BETWEEN '2026-10-01' AND '2026-10-07'
       GROUP BY shop"
```

Compare the bytes scanned with the first query: about a quarter, because Athena read only 7 of 30 folders.

### Step 6: Transform to partitioned Parquet with CTAS (ELT in one statement)

Now build a "silver" table: typed timestamps, renamed columns, Parquet, partitioned by order date. Replace `YOUR_BUCKET` with the value of `$LAKE` (or let the shell substitute it, as here):

```bash
run_q "CREATE TABLE crumb_lake.orders_clean
WITH (
  format = 'PARQUET',
  write_compression = 'SNAPPY',
  external_location = 's3://$LAKE/clean/orders/',
  partitioned_by = ARRAY['order_date']
) AS
SELECT
  orderid                                               AS order_id,
  shop,
  channel,
  cake,
  quantity,
  price,
  CAST(from_iso8601_timestamp(orderedat) AS timestamp)  AS ordered_at,
  ingest_date                                           AS order_date
FROM crumb_lake.raw_orders
WHERE orderid IS NOT NULL"
```

Rules worth remembering: the partition column must come **last** in the `SELECT`, the `external_location` must be empty, and one CTAS can create at most 100 partitions (we create 30).

Run the same weekly query against the Parquet table:

```bash
run_q "SELECT shop, SUM(quantity * price) AS revenue
       FROM orders_clean
       WHERE order_date BETWEEN '2026-10-01' AND '2026-10-07'
       GROUP BY shop"
```

The answer is identical; the bytes scanned should be several times smaller than the same query on JSON, because Athena now reads only the `shop`, `quantity`, `price` and partition columns of compressed Parquet. On this tiny dataset, both may hit Athena's 10 MB billing minimum — but the *ratio* is what you'd see at terabyte scale, where it becomes real money.

Look at what CTAS wrote:

```bash
aws s3 ls s3://$LAKE/clean/orders/ --recursive | head
```

### Step 7 (optional): Explore further

- In the Glue console, open **Tables → raw_orders → Data quality** and generate recommended rules.
- Try `EXPLAIN SELECT …` in Athena to see the distributed plan.
- Turn `orders_clean` into an Iceberg table with `CREATE TABLE … WITH (table_type = 'ICEBERG', …)` and try `UPDATE` and time travel.

### Step 8: Clean up

1. Drop the table that CTAS created outside CDK (its files are in the bucket, which CDK will empty):

   ```bash
   run_q "DROP TABLE IF EXISTS crumb_lake.orders_clean"
   ```

2. Destroy the stack. This deletes the crawler, the Glue database (and its remaining tables), the Athena workgroup, the IAM role, and — because of `autoDeleteObjects` — empties and deletes the bucket:

   ```bash
   cdk destroy
   ```

3. Delete the crawler's log group, which CDK didn't create:

   ```bash
   aws logs delete-log-group --log-group-name /aws-glue/crawlers
   ```

   (Skip this if other crawlers in the account use it.)

4. Confirm nothing is left: `aws glue get-databases --query "DatabaseList[].Name"` should not list `crumb_lake`, and `aws s3 ls | grep crumblake` should return nothing.

---

## Production practice

### Security

- **Encrypt everything**: SSE-S3 or SSE-KMS on lake buckets (KMS gives key-level access control and audit; see [Security in depth](18-security-in-depth.md)), encryption on Athena query results, Redshift encryption at rest, TLS-only bucket policies.
- **Separate zones by permission.** Producers can write only to `raw/`; transformation roles read `raw/` and write `clean/`; analysts read `clean/` and `curated/` only. Nobody deletes from `raw/` (consider S3 Object Lock for regulatory data).
- **Treat PII deliberately.** Decide at ingestion what personal data you may keep at all; tag PII columns and use Lake Formation column filters; support deletion requests (row-level `DELETE` on Iceberg tables makes this practical).
- **Keep the lake private**: S3 gateway endpoints and interface endpoints for Glue/Athena from inside your VPC (see [Networking](04-networking-vpc.md)), and Block Public Access on every bucket.

### Cost

- **Columnar + compressed + partitioned** is the biggest lever for Athena and Spectrum.
- Set **workgroup scan limits** and per-team workgroups for cost attribution.
- Put **lifecycle rules** on raw and result prefixes: transition old raw data to S3 Standard-IA or Glacier tiers, expire Athena results.
- **Compact small files**; avoid crawling huge lakes on short schedules; use partition projection.
- For Redshift, **Serverless** suits spiky or low usage; **RA3 provisioned + reserved nodes** suits steady heavy use. Pause or scale down dev clusters.
- Use SPICE in QuickSight so dashboard views don't re-scan the lake.
- Use **Glue Flex** and **EMR on Spot** for non-urgent batch work.

### Reliability and correctness

- **Make jobs idempotent.** A re-run of yesterday's job must produce the same result, not duplicates: write to a partition by overwriting it, or `MERGE` by primary key into an Iceberg table. (See [Resilience patterns](14-resilience-patterns.md) for idempotency in general.)
- **Expect duplicates and late data.** Firehose, Kinesis and DMS are at-least-once; de-duplicate by a business key. Decide how long late events are accepted and reprocess affected partitions.
- **Validate before publishing.** Run data-quality checks between silver and gold; fail the workflow rather than publish a wrong dashboard.
- **Version transformations in git** and deploy them with IaC like any other code; keep raw data immutable so any transformation can be replayed.
- **Monitor freshness**: alarm when a table hasn't received a new partition by its expected time (CloudWatch metrics from your workflow; see [Observability](16-observability.md)).

### Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Running analytics on the production DB | Slows down customers; wrong layout for scans | Replicate into the lake/warehouse (zero-ETL, DMS, exports) |
| Landing everything as tiny JSON files and querying it directly | Slow and expensive Athena queries | Convert to Parquet, compact, partition |
| Partitioning by a high-cardinality column | Millions of tiny partitions, slow planning | Partition by date; sort/bucket by the high-cardinality column |
| Crawling everything every hour | Cost, surprise schema changes | Explicit schemas for curated tables; partition projection |
| No owner or documentation for datasets | Data swamp | Catalog descriptions, owners, LF-Tags; a data-product mindset |
| Streaming when daily batch would do | Higher cost and complexity | Match latency to the real business need |
| Assuming Redshift enforces primary keys | Silent duplicates | De-duplicate in the pipeline |

---

## How this connects to the rest of AWS

- **S3** ([post 03](03-storage-s3-ebs-efs.md)) is the lake's storage layer: its durability, lifecycle rules, storage classes and event notifications are all used here.
- **DynamoDB** and **RDS/Aurora** ([posts 10](10-nosql-dynamodb.md) and [09](09-relational-databases-rds.md)) are the main OLTP sources; DynamoDB export to S3, DynamoDB Streams and zero-ETL integrations feed the lake and warehouse.
- **Kinesis, SNS, SQS, EventBridge** ([post 13](13-messaging-and-events.md)) carry events into pipelines and alerts out of them.
- **Lambda** ([post 07](07-serverless-and-microservices.md)) handles small per-event transforms and Firehose record transformation.
- **Step Functions** ([post 15](15-distributed-transactions-sagas.md)) orchestrates multi-step batch workflows.
- **CloudWatch** ([post 16](16-observability.md)) monitors job durations, failures and data freshness.
- **KMS, CloudTrail, IAM** ([posts 18](18-security-in-depth.md) and [02](02-iam.md)) secure and audit data access.
- Google Cloud's equivalents — **BigQuery**, **Dataflow**, **Dataplex**, **Pub/Sub** — are compared in [GCP and multi-cloud](20-gcp-and-multi-cloud.md), and the bakery's analytics platform takes its place in the full architecture in [the capstone](21-capstone-well-architected.md).

---

## References

AWS documentation:

- [What is AWS Glue?](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)
- [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)
- [Using crawlers to populate the Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)
- [AWS Glue job bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)
- [AWS Glue pricing](https://aws.amazon.com/glue/pricing/)
- [What is Amazon Athena?](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
- [Partitioning data in Athena](https://docs.aws.amazon.com/athena/latest/ug/partitions.html)
- [Partition projection with Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html)
- [Creating a table from query results (CTAS)](https://docs.aws.amazon.com/athena/latest/ug/ctas.html)
- [Amazon Athena pricing](https://aws.amazon.com/athena/pricing/)
- [Amazon Redshift system architecture](https://docs.aws.amazon.com/redshift/latest/dg/c_high_level_system_architecture.html)
- [Choosing the best distribution style](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html)
- [Amazon Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-serverless.html)
- [What is AWS Lake Formation?](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- [What is Amazon Data Firehose?](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)
- [What is Amazon Kinesis Data Streams?](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [What is Amazon Managed Service for Apache Flink?](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html)
- [What is Amazon EMR?](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)
- [What is Amazon AppFlow?](https://docs.aws.amazon.com/appflow/latest/userguide/what-is-appflow.html)
- [What is AWS DataSync?](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html)
- [What is AWS Database Migration Service?](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [Amazon S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html)
- [What is Amazon QuickSight?](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html)
- [AWS blog: Load CDC data by table and shape using Amazon Kinesis Data Firehose dynamic partitioning](https://aws.amazon.com/blogs/big-data/load-cdc-data-by-table-and-shape-using-amazon-kinesis-data-firehose-dynamic-partitioning/)

Other:

- [Apache Parquet documentation](https://parquet.apache.org/docs/)
- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)
- Martin Kleppmann, *Designing Data-Intensive Applications*: chapter 3 (OLTP vs OLAP, column-oriented storage, data warehousing), chapter 4 (encoding formats such as Avro), chapter 10 (batch processing), chapter 11 (stream processing: event time, windows, exactly-once).
