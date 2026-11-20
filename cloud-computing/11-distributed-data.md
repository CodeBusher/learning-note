# Distributed Data on AWS: Sharding, Replication, Consistency and In-Memory Databases

This post is for engineers who can use a database but have never had to think about what happens when that database no longer fits on one machine. We start from the single-server database and its limits, then build up the two ideas every distributed database is made of, **sharding** and **replication**, and the question they force on you: *when I read, which version of the data do I get?* Along the way we open up DynamoDB, Aurora, RDS, S3, ElastiCache and MemoryDB to see how each one answers that question. By the end you'll be able to pick a partition key that won't melt on your busiest day, choose a consistency level on purpose rather than by default, explain CAP and PACELC without the usual myths, and reason about what your AWS database actually guarantees during a failure.

## TL;DR

- **Sharding (partitioning)** splits data across machines so each handles a slice; **replication** keeps copies of each slice on several machines. Real systems do both: every shard is replicated, usually across three Availability Zones.
- **Hash partitioning** spreads load evenly but loses range scans; **range partitioning** keeps range scans but creates **hot spots** on monotonically increasing keys (dates, timestamps). DynamoDB's partition key is hashed, its sort key is ordered *within* a partition: you get both, if you choose keys well.
- **Leader-based replication** (one writer per shard, followers copy its log) is what DynamoDB, Aurora, RDS, ElastiCache and MemoryDB use. Reads from the leader are strongly consistent; reads from followers are cheaper but may be stale. **Leaderless** quorum systems (Cassandra, the original Dynamo paper) trade that for write availability.
- **Consistency is a menu, not a switch**: linearizable (strong) > causal > read-your-writes / monotonic reads / consistent prefix > eventual. Most bugs that look like "the database lost my write" are actually missing read-your-writes.
- **CAP** says only that during a network partition you choose between consistency and availability; **PACELC** adds the everyday trade-off: *else*, latency vs consistency. DynamoDB's `ConsistentRead=True` costs twice the read capacity for exactly this reason.
- AWS specifics worth memorising: DynamoDB partitions cap at roughly 3,000 RCU / 1,000 WCU / 10 GB each, GSIs are asynchronous, LSIs are synchronous; Aurora writes 6 copies across 3 AZs with a 4-of-6 quorum; S3 has been strongly read-after-write consistent since December 2020.
- **In-memory databases** (Redis/Valkey, MemoryDB) are fast because they skip disk *and* on-disk data formats, not because they are flimsy: ElastiCache can lose recent writes on failover, MemoryDB is designed not to.

## Why distribute data at all?

Crumb & Co. started as one bakery taking custom cake orders online: customers upload a photo of the cake they want, bakers see the list. Today it has twelve shops, a mobile app, and a holiday season where December 23 and 24 bring in more orders than all of February. The orders database has started to feel it.

A single database server can fail you in three different ways, and each one has a different fix:

| Problem | Symptom at Crumb & Co. | Fix |
|---|---|---|
| **Too much data or too much traffic** for one machine | Christmas Eve: CPU at 100%, writes queue up, the app times out | **Sharding**: split the data so several machines each do part of the work |
| **The machine (or its data centre) dies** | A disk fails at 7 a.m.; no one can place or see orders until it's restored | **Replication**: keep copies on other machines that can take over |
| **Users are far away** | The new Singapore franchise sees 250 ms on every request to `us-east-1` | **Replication** to a nearby Region, so reads (and maybe writes) stay local |

You could buy a bigger machine instead. That's **vertical scaling** (scale *up*), and it's genuinely the right first move: it needs no code changes and a large RDS instance handles an astonishing amount of traffic. But vertical scaling has a ceiling (the biggest instance AWS sells), its cost grows faster than its capacity, and a bigger machine is still *one* machine, so it fixes neither availability nor distance. **Horizontal scaling** (scale *out*) adds more ordinary machines instead. The architecture most distributed databases use for this is **shared-nothing**: each node has its own CPU, memory and disk, and nodes coordinate only by sending messages over the network.

Shared-nothing is powerful, but the network between nodes is where every hard problem in this post comes from. Messages get delayed, lost or reordered; a node can't tell whether a silent peer has crashed or is just slow; clocks on different machines disagree. Everything below is a strategy for living with that.

One clarification before we go on: whether a database is distributed is a question about its **implementation**, not its data model. Relational databases can be distributed (Aurora, Spanner, CockroachDB), key-value stores can run on one box (a single Redis process). Sharding and replication apply to both. Post [09](09-relational-databases-rds.md) covers the relational model and [10](10-nosql-dynamodb.md) covers DynamoDB's data model; this post is about what happens underneath both.

```mermaid
flowchart LR
  subgraph "Shard A (keys hash 0–33%)"
    A1[(Leader<br/>AZ-1)] --> A2[(Follower<br/>AZ-2)]
    A1 --> A3[(Follower<br/>AZ-3)]
  end
  subgraph "Shard B (33–66%)"
    B2[(Leader<br/>AZ-2)] --> B1[(Follower<br/>AZ-1)]
    B2 --> B3[(Follower<br/>AZ-3)]
  end
  subgraph "Shard C (66–100%)"
    C3[(Leader<br/>AZ-3)] --> C1[(Follower<br/>AZ-1)]
    C3 --> C2[(Follower<br/>AZ-2)]
  end
  R[Request router] --> A1 & B2 & C3
```

The picture above is the shape of almost every system in this post: data split into shards, each shard replicated three times across AZs, one replica leading. Leaders are spread across AZs so no single AZ holds all the write traffic.

> **Q&A — Sharding, partitioning, replication: what's the difference?**
>
> **Sharding** and **partitioning** are the same idea with different names: split the data so that each piece of data lives in exactly one *shard* (MongoDB, Elasticsearch), *partition* (DynamoDB, Kafka, Cassandra), *region* (HBase), *tablet* (Bigtable, Spanner) or *vBucket* (Couchbase). Its purpose is **scale**: more machines, more total capacity.
>
> **Replication** keeps the *same* piece of data on several machines. Its purpose is **availability, durability and read throughput or latency**. It does nothing for write capacity, because every replica must apply every write.
>
> They're orthogonal, and production systems combine them: a DynamoDB table is sharded into partitions, and each partition is replicated three times. (Confusingly, "partition" also means a *network* partition in the CAP theorem: a break in communication between nodes. Context tells you which.)

## Sharding from zero

### The goal and the enemy

The goal of sharding is to spread both **data** and **query load** evenly. If ten nodes share the work evenly, you get roughly ten times the throughput. If they don't, you get a **skewed** distribution, and in the worst case one **hot spot** (also called a **hot partition** or **hot key**) receives most of the traffic while nine nodes idle. A cluster is only as fast as its busiest shard.

To shard, you need a rule that maps each record's key to a shard. There are two families.

### Key-range partitioning

Assign each shard a contiguous range of keys, like volumes of an encyclopedia: A–F on shard 1, G–N on shard 2, and so on. Within a shard, keys are kept sorted.

- **Strength: range queries.** "All orders between 2026-12-20 and 2026-12-24" touches only the shard(s) holding that range, and reads them sequentially.
- **Weakness: hot spots on sequential keys.** If the key is a timestamp or date, *every new write* lands on the shard that owns "now". All the other shards hold history and sit idle.
- **Boundaries must adapt to the data.** Names aren't uniformly distributed across the alphabet, so equal-width ranges give unequal shards. Systems that use range partitioning (HBase, Bigtable, Spanner, MongoDB's range sharding) move the boundaries automatically as data grows.

### Hash partitioning

Run each key through a hash function and assign *ranges of the hash* to shards. A good hash scatters similar keys uniformly, so `order#1001` and `order#1002` land on unrelated shards. The hash doesn't need to be cryptographically strong, only well spread (Cassandra uses Murmur3; DynamoDB doesn't document its function).

- **Strength: even distribution**, even when keys are sequential.
- **Weakness: range queries die.** Adjacent keys are no longer adjacent on disk, so a range query must ask *every* shard.

### The compound key: DynamoDB's answer to "both"

You can have both properties with a **compound primary key**: hash *one* part of the key to choose the shard, and keep the rest sorted *within* the shard. Cassandra calls these the partition key and clustering columns; DynamoDB calls them the **partition key** (also called hash key) and **sort key** (also called range key), and the group of items sharing a partition key an **item collection**.

For Crumb & Co., a key of `PK = shopId`, `SK = orderDate#orderId` means: hash the shop to pick a partition, then within that shop, orders are stored sorted by date. "All orders for the Brooklyn shop this week" is one efficient `Query`. "All orders across all shops this week" is not: it has to touch every partition key, which is why you'd add an index or a separate access pattern for it (more below).

### Hot spots and how to cool them

Even with hashing, a hot spot appears whenever **one key** is extremely popular. Hashing can't split a single key: every request for it goes to the same shard. The classic examples:

- **The date as partition key.** A shopping-records table keyed by date sends every Black Friday write to one partition. For Crumb & Co., keying orders by pickup date means December 24 is one key absorbing a whole day's traffic.
- **The celebrity.** A social network keyed by user ID is fine until a celebrity posts and millions of reads and writes hit one key.
- **Low-cardinality keys.** **Cardinality** is the number of distinct values. A `status` key with three values (`PENDING`, `BAKING`, `DONE`) can never spread over more than three partitions, however large the table gets.

The rule follows directly: **choose a high-cardinality partition key whose traffic is spread roughly evenly over its values**: customer ID, order ID, device ID. A date, a status, a country or a boolean makes a bad partition key.

When the access pattern forces a hot key on you, the standard fix is **write sharding** (also called **key salting**): append a small random or computed suffix to spread one logical key over N physical keys.

```text
logical key:   2026-12-24
physical keys: 2026-12-24#0, 2026-12-24#1, …, 2026-12-24#9     (suffix = hash(orderId) % 10)
```

Writes now spread over ten partitions. The price is paid on reads: "all orders for December 24" becomes ten queries, one per suffix, merged by the application. This is called **scatter-gather**. Choose the suffix carefully:

- A **random** suffix spreads writes best, but you can't find a single item again without querying all N keys.
- A **computed** suffix (`hash(orderId) % N`) spreads nearly as well and lets you compute the exact key when you know the order ID.
- **N** is a trade-off: larger N means cooler writes and more expensive reads. It suits workloads that write constantly and read in bulk later (analytics jobs, end-of-day reports), which is common.

DynamoDB also defends against hot spots itself. **Adaptive capacity** lets a busy partition borrow unused throughput from the table, and **split for heat** splits a partition whose traffic stays high, even if it's under the size limit, so different sort-key ranges of a hot item collection can land on different partitions. Neither can split a *single item*, though: one item is still bounded by one partition's throughput (around 3,000 reads and 1,000 writes per second at the time of writing). The [partition key design guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-uniform-load.html) has a useful table of good and bad keys.

### Rebalancing: what happens when you add a node

Data grows, nodes die, traffic spikes. Moving data between nodes is called **rebalancing**, and it should: spread load fairly afterwards, keep serving reads and writes while it happens, and move no more data than necessary. The obvious approach fails that last test badly.

**Why `hash(key) mod N` is a trap.** If you pick a shard with `hash(key) % N` and change N from 4 to 5, almost every key changes shard. A key with hash 12 lives on node 0 (12 mod 4), then node 2 (12 mod 5). In general about `1 − 1/(N+1)` of keys move, so adding a fifth node moves 80% of your data across the network. Strategies that avoid this:

| Strategy | How it works | Used by |
|---|---|---|
| **Fixed number of partitions** | Create many more partitions than nodes up front (e.g. 1,000 for 10 nodes). A new node *steals whole partitions* from existing ones; the key→partition mapping never changes, only partition→node does. | Redis Cluster / ElastiCache (16,384 hash slots), Elasticsearch, Riak, Couchbase |
| **Dynamic partitioning** | Start with one partition; **split** it when it exceeds a size (or traffic) threshold, merge when it shrinks. The number of partitions tracks data volume. | DynamoDB, HBase, Bigtable, MongoDB |
| **Consistent hashing** | Place nodes at points on a hash ring; each key belongs to the next node clockwise. Adding a node takes over only the keys between it and its predecessor: about `1/N` of the data. **Virtual nodes** (many ring points per physical node) smooth out the unevenness. | Cassandra, the original Dynamo, Memcached clients |

The phrase "consistent hashing" is used loosely; strictly, it's the ring technique, and it has nothing to do with *consistency* in the replication sense.

Should rebalancing be **automatic or manual**? Fully automatic rebalancing is convenient but dangerous when combined with automatic failure detection: an overloaded node is slow, peers decide it's dead, and the cluster starts moving its data, adding more load to an already struggling system. Many self-managed systems keep a human in the loop. Managed AWS services (DynamoDB, ElastiCache's online resharding, Aurora storage) hide this from you and handle it carefully. That's a large part of what you're paying for.

### Request routing: how does a client find the right shard?

Once data is spread out, someone has to know where each key lives. Three designs:

1. **Any node forwards.** The client contacts any node; if it doesn't own the key, it forwards the request. Nodes learn the layout from each other via a **gossip protocol** (Cassandra).
2. **A routing tier.** Clients talk to a stateless router that knows the layout (DynamoDB's request routers, MongoDB's `mongos`, Aurora Limitless Database's routers).
3. **Partition-aware clients.** The client library holds the map and talks directly to the right node (Redis Cluster clients, ElastiCache Memcached with Auto Discovery; see [post 12](12-caching-and-cdn.md)).

All three need an authoritative answer to "which node owns which partition right now", especially during rebalancing and failover. Many systems keep it in a coordination service built on consensus, such as ZooKeeper or etcd. DynamoDB keeps partition metadata in an internal, replicated metadata service that its request routers cache.

### Secondary indexes on a sharded database

A **secondary index** lets you look up records by something other than the primary key (see [post 09](09-relational-databases-rds.md) for the single-node version). On a sharded database, an index has to be sharded too, and there are exactly two ways to do it:

- **Local (document-partitioned) index.** Each shard indexes only its own data. Writes are cheap and synchronous: one shard updates its data and its index together. Reads by the indexed attribute must ask *every* shard (scatter-gather), unless the query also names the partition.
- **Global (term-partitioned) index.** The index is its own sharded structure, partitioned by the *indexed* value. Reads go to exactly one index shard. But a single write may now touch the base shard *and* a different index shard on another machine, so keeping them in sync needs either a distributed transaction or asynchronous propagation. Nearly every system picks async.

DynamoDB offers both, and they map exactly onto this theory:

| | **Local secondary index (LSI)** | **Global secondary index (GSI)** |
|---|---|---|
| Partition key | **Same** as the table | **Any** attribute |
| Sort key | A different attribute | Optional, any attribute |
| Stored | Alongside the base items, in the same partition | In its own, separately partitioned structure |
| Updated | **Synchronously**, with the base write | **Asynchronously**, usually within a second |
| Strongly consistent reads | Supported | **Not supported** |
| Created | Only at table creation; up to 5 | Any time; up to 20 by default |
| Gotcha | An item collection (one partition key value plus its LSI entries) is limited to 10 GB | A GSI with a skewed key is a hot partition; under provisioned capacity a throttled GSI throttles writes to the base table |

So DynamoDB's answer to "the table is keyed by customer, but I need orders by pickup date" is a GSI on the date. Because the GSI is partitioned *by that date*, it inherits the date's hot-spot problem. Because it's asynchronous, an order you just wrote **may not** appear in a GSI query issued a millisecond later. An LSI updates synchronously, but it must share the table's partition key, so it can only re-sort items *within* a partition: it lets you sort one customer's orders by pickup time instead of by order ID. It can't help with the date hot spot at all.

> **Q&A — GSI or LSI?**
>
> Use a **GSI** whenever you need to query by a different *partition* key. That's most of the time. Accept that it's eventually consistent and give it a high-cardinality key.
>
> Use an **LSI** only when you need an alternative *sort order within the same partition key* **and** you need strongly consistent reads on it, and you know at table-creation time. The 10 GB item-collection limit makes LSIs risky for partition keys that can grow without bound. In practice, many DynamoDB experts default to GSIs and treat LSIs as a niche tool.

### What sharding costs you

Sharding isn't free. Before you shard a relational database by hand, know what you lose:

- **Cross-shard queries** become scatter-gather, and their latency is set by the *slowest* shard (the "tail at scale" problem).
- **Cross-shard joins** are either impossible or done in application code.
- **Cross-shard transactions** need a distributed commit protocol (two-phase commit, covered in [post 15](15-distributed-transactions-sagas.md)) that's slower and has painful failure modes. DynamoDB's `TransactWriteItems` does exactly this internally, which is why a transactional write costs twice the capacity of a normal one.
- **Uniqueness constraints and auto-increment IDs** are no longer local properties.

That's why the classic advice for relational databases is **scale up, then add read replicas, then cache (post 12), and shard last.** When you do need it on AWS, Aurora PostgreSQL Limitless Database shards tables across "shard groups" with a routing tier, and Aurora DSQL offers a distributed SQL engine. DynamoDB is sharded from day one, which is why its data model forces you to design around partition keys.

## Replication from zero

Replication keeps copies of the same data on multiple nodes. It gives you:

- **Availability**: if a node or an AZ fails, another copy can serve requests.
- **Durability**: data survives the loss of a disk or machine.
- **Read throughput**: several copies can serve reads in parallel.
- **Latency**: a copy near the user (another Region, or another AZ) answers faster.

If data never changed, replication would be trivial: copy it once. Every difficulty comes from **changes**. There are three families of algorithms for handling them: single-leader, multi-leader and leaderless.

### Single-leader (leader–follower) replication

One replica is designated the **leader** (also called primary, master or writer). **All writes go to the leader.** The leader writes the change to its local storage and sends it, as a **replication log** or change stream, to the other replicas, called **followers** (also secondaries, read replicas, standbys). Each follower applies changes in the same order the leader did. Reads can go to the leader or, if you accept the consequences, to any follower.

This is by far the most common design, and it's what you'll find inside RDS, Aurora, DynamoDB, ElastiCache (Redis OSS/Valkey), MemoryDB, MongoDB, and Kafka.

```mermaid
sequenceDiagram
  participant C as Client
  participant L as Leader (AZ-1)
  participant F1 as Follower (AZ-2)
  participant F2 as Follower (AZ-3)
  C->>L: write order #42
  L->>L: append to log
  par synchronous follower
    L->>F1: replicate
    F1-->>L: ack
  and asynchronous follower
    L-)F2: replicate (no wait)
  end
  L-->>C: OK
  Note over F2: may lag behind for a while
```

#### Synchronous vs asynchronous replication

The leader can wait for followers to confirm before telling the client "OK" (**synchronous**), or reply immediately and let followers catch up in the background (**asynchronous**).

| | Synchronous | Asynchronous |
|---|---|---|
| Write latency | Higher: waits for the slowest required follower | Lowest: leader only |
| Durability on leader failure | Acknowledged write exists on at least one other node | Recent acknowledged writes **can be lost** |
| Availability | One slow or dead sync follower blocks all writes | Writes continue even if all followers are down |
| Follower freshness | Up to date | May lag milliseconds to minutes |

Making *every* follower synchronous is impractical: any single node outage would stop all writes. Real systems choose a middle ground. **Semi-synchronous** replication waits for *some* followers. A **quorum** waits for a majority (2 of 3, or Aurora's 4 of 6). That gives durability without being held hostage by the slowest node.

> **Q&A — Should replication be synchronous or asynchronous?**
>
> Use synchronous or quorum replication **within a Region**, across AZs. The extra latency is one AZ round trip, typically well under 2 ms, and in exchange an acknowledged write survives the loss of a node or AZ. DynamoDB, Aurora storage, RDS Multi-AZ and MemoryDB all do this.
>
> Use asynchronous replication **across Regions**, where a synchronous round trip would add tens to hundreds of milliseconds to every write. DynamoDB global tables (default mode), Aurora Global Database and S3 Cross-Region Replication all do this, and all accept that a Regional disaster may lose the last second or so of writes. That is the **RPO** (recovery point objective). If you can't accept that, you need a design that pays the cross-Region latency on every write. DynamoDB's multi-Region strong consistency mode and Aurora DSQL are examples.

#### Adding a follower without stopping the world

To create a new replica without locking the leader: take a consistent **snapshot** of the leader, tagged with its exact position in the replication log (PostgreSQL calls it the log sequence number; MySQL, the binlog coordinates). Copy the snapshot to the new node, then have it request every change since that position. Once it has caught up, it's a normal follower. This is what happens when you click "Create read replica" in RDS.

#### Failover: when the leader dies

If a follower dies, it reconnects and catches up from its last log position. If the **leader** dies, someone must promote a follower. That's **failover**, and it has three steps:

1. **Detect** the failure. There's no reliable way to tell "dead" from "slow", so systems use a **timeout**. Too short, and a load spike triggers needless failovers. Too long, and you wait longer to recover.
2. **Choose** a new leader, ideally the most up-to-date follower. Getting all nodes to agree on the choice is a **consensus** problem (see below).
3. **Reconfigure** clients to send writes to the new leader. On AWS this usually means a DNS name (an RDS or ElastiCache endpoint) that's repointed. This is one reason your clients should cache DNS lookups only briefly.

Failover is where single-leader replication gets dangerous:

- **Lost writes.** With async replication, the new leader may not have the old leader's last writes. When the old leader comes back, its unreplicated writes conflict and are usually discarded. Kleppmann's book recounts a GitHub incident in which a promoted, out-of-date MySQL follower reissued auto-increment IDs that the old leader had already handed out. Those IDs were also used as keys in a Redis store, so private data was shown to the wrong users.
- **Split brain.** Two nodes both believe they're leader and both accept writes. Defences include **fencing**: the new leader's term number (an **epoch** or **fencing token**) is attached to every write, and storage rejects writes from older terms. A designated quorum that must approve leadership is another.
- **Unnecessary failovers** under load, as described above.

Managed services exist largely to get these details right. RDS Multi-AZ fails over in about one to two minutes, Aurora usually in under 30 seconds, and both handle fencing internally. You still have to handle the client side: retry failed connections, and don't assume the write you sent just before the failover succeeded until you've checked (idempotency, [post 14](14-resilience-patterns.md)).

#### What is actually replicated?

| Method | Idea | Trade-off |
|---|---|---|
| **Statement-based** | Ship the SQL statements | Breaks on non-deterministic functions (`NOW()`, `RAND()`, auto-increment, triggers) |
| **Write-ahead log (WAL) shipping** | Ship the low-level disk-block changes | Exact, but tied to the storage engine version, which makes zero-downtime upgrades hard |
| **Logical (row-based) log** | Ship "row with key K now has values V" | Decoupled from storage internals, so other systems can consume it too. This is **change data capture (CDC)** |

Logical logs are what make **DynamoDB Streams**, **MySQL binlog** consumers and **PostgreSQL logical replication** possible. Replication and CDC are the same mechanism pointed at different consumers ([post 10](10-nosql-dynamodb.md), [post 13](13-messaging-and-events.md)).

Aurora takes this furthest: **"the log is the database."** The writer instance sends only redo-log records to a distributed storage layer, which materialises pages itself. Replicas read the same shared storage, so they don't need the data shipped to them at all, only cache-invalidation hints. More on that in the AWS section.

### Replication lag and the anomalies it causes

With asynchronous followers serving reads, a follower can be behind the leader. That delay is **replication lag**. Usually it's milliseconds; under load, during a big migration, or across Regions it can be seconds or minutes. Followers catch up *eventually*, which is where the name **eventual consistency** comes from. "Eventually" has no upper bound, though, and three specific anomalies show up in real apps. Each has a named guarantee that prevents it.

**1. Reading your own writes.** A customer submits a cake order (written to the leader), the app redirects to "My orders" (read from a lagging follower), and the order isn't there. The customer orders again. **Read-your-writes consistency** (also *read-after-write*) guarantees that a user always sees their *own* updates; it promises nothing about other users' updates. Ways to get it:

- Read data the user may have modified from the leader. For example, read your own profile from the leader and other people's from replicas.
- Read from the leader for a short window after the user writes (say 1 second), or until replicas report lag below that.
- Have the client remember the log position or timestamp of its last write, and route reads only to replicas that have caught up to it.
- On DynamoDB: just use `ConsistentRead=True` for that read.

**2. Monotonic reads.** The baker refreshes the order list twice. The first request hits a fresh replica and shows order #42; the second hits a lagging one and #42 has vanished. Time appears to run backwards. **Monotonic reads** guarantees that once you've seen data at some point in time, you never later see older data. A simple implementation is to pin each user to one replica (for example, choose the replica by a hash of the user ID).

**3. Consistent prefix reads.** Writes that are causally related arrive at a replica out of order. A customer comments "Can you make it gluten-free?" and the baker replies "Yes!", but an observer reading from shards with different lag sees the reply before the question. **Consistent prefix reads** guarantees that if writes happen in a certain order, anyone reading them sees them in that order. It's mainly a problem in sharded systems, where different shards replicate independently.

If your system is eventually consistent, ask: **what will the user experience if lag grows to 10 seconds?** If the answer is "a duplicate order", you need one of these guarantees, not hope.

### Multi-leader replication

**Multi-leader** (also called **active-active** or master-master) replication lets more than one node accept writes. Each leader replicates its writes to the others.

Why do it?

- **Multiple Regions.** With one leader, every write from Singapore crosses the Pacific. With a leader per Region, writes are local and replicated asynchronously, and a Region can fail without stopping writes elsewhere. DynamoDB global tables work this way by default.
- **Offline clients.** A phone app that lets bakers update orders without signal is a leader. Its local database accepts writes and syncs later. Calendar apps and note apps work the same way.
- **Collaborative editing.** Each user's editor is a local leader, as in Google Docs or Figma.

The price is **write conflicts**: two leaders accept concurrent, incompatible writes to the same record. The Singapore baker marks order #42 `BAKING` while the New York manager marks it `CANCELLED`, both in the same second. Ways to resolve them:

- **Avoid them.** Route all writes for a given record to one "home" leader, for example the shop's own Region. This is the most practical answer.
- **Last write wins (LWW).** Attach a timestamp to each write and keep the highest. It's simple and it converges, but it **silently discards** the other write. Clock skew between machines can even make an earlier write "win". DynamoDB global tables in their default mode use LWW.
- **Merge.** Keep both values and merge them in application code, or use **CRDTs** (conflict-free replicated data types): counters, sets and text types mathematically designed so that concurrent updates always merge the same way.

Multi-leader setups can also be connected in different **topologies** (all-to-all, ring, star), and they must stop a write from looping forever, typically by tagging each write with the IDs of the leaders it has passed through.

### Leaderless replication and quorums

In **leaderless** replication there is no leader at all. The client, or a coordinator node acting for it, sends each write to *several* replicas in parallel and each read to several replicas in parallel. Amazon's 2007 **Dynamo paper** popularised this design, and Cassandra, ScyllaDB and Riak implement it.

The key idea is the **quorum**. With **n** replicas, require **w** of them to confirm a write and query **r** of them on a read. If

```
w + r > n
```

then the set of nodes you wrote to and the set you read from **must overlap** in at least one node, so at least one of the replies contains the latest value. You pick the newest by version number. A typical setting is n = 3, w = 2, r = 2: you can tolerate one unavailable node for both reads and writes.

```text
n = 3 replicas:   [A]   [B]   [C]
write v2, w = 2:   ✔     ✔     ✗ (down, still has v1)
read,     r = 2:         ✔     ✔   ← overlap at B guarantees we see v2
```

Lowering w and r below the quorum (say w = 1, r = 1) gives lower latency and higher availability, but stale reads become possible.

Replicas that missed writes have to be repaired:

- **Read repair.** When a read sees a stale replica, the client writes the newer value back to it. This fixes frequently read data.
- **Anti-entropy.** A background process compares replicas, using **Merkle trees** (hash trees that quickly find which key ranges differ), and copies missing data. This fixes rarely read data.

Under network trouble, a **sloppy quorum** accepts writes on *any* w reachable nodes, even ones that aren't among the key's n "home" nodes. **Hinted handoff** later moves those writes home. This improves write availability but breaks the overlap guarantee: w + r > n no longer means you'll read the latest value.

Even strict quorums are **not** the same as strong consistency. With concurrent writes, sloppy quorums, a write that succeeded on fewer than w nodes (it reports failure but isn't rolled back), or a node restored from a stale copy, edge cases still return old values. Leaderless systems therefore need a way to detect **concurrent writes**. **Version vectors** (one counter per replica) tell "B overwrote A" apart from "A and B happened concurrently", so siblings can be merged rather than silently overwritten.

> **Q&A — Is DynamoDB the same as the "Dynamo" paper?**
>
> No, and the shared name causes real confusion. The 2007 **Dynamo** paper described a leaderless, sloppy-quorum, vector-clock key-value store used inside Amazon (for the shopping cart). It inspired Cassandra and Riak.
>
> **Amazon DynamoDB** (2012) took the lessons and the name but uses a **different design**: each partition is a replication group of three replicas across three AZs, with an elected **leader** (using Multi-Paxos). All writes go through the leader and are acknowledged once a quorum of replicas has persisted them. Strongly consistent reads are served by the leader; eventually consistent reads can be served by any replica. Within a Region there are no write conflicts to merge, because there's only one writer per partition. The 2022 USENIX ATC paper on DynamoDB (see References) describes this in detail.

### Choosing a replication family

| | Single-leader | Multi-leader | Leaderless |
|---|---|---|---|
| Who accepts writes | One node per shard | Several | Any |
| Write conflicts | None (within a shard) | Yes, must resolve | Yes, must resolve |
| Strong consistency possible | Yes (read from leader / consensus) | Not across leaders | Not really, even with quorums |
| Write availability during failures | Pauses during failover | High | High |
| Typical use | Almost everything: RDS, Aurora, DynamoDB, Redis | Multi-Region, offline apps, collaboration | High-write, always-on stores (Cassandra) |

## Consistency models: what does a read promise?

Replication gives us copies; a **consistency model** is the contract that says what a read is allowed to return given the writes that came before it. Stronger models are easier to program against and cost more latency or availability. From strongest to weakest:

| Model | Promise (informally) | Example of what it rules out |
|---|---|---|
| **Linearizable** ("strong") | The system behaves as if there's **one copy** of the data and every operation takes effect atomically at some instant between its start and end. Once any read returns a new value, all later reads (by anyone) return it too. | Alice sees the final score, then Bob, after her, sees the old score |
| **Causal** | Operations that are causally related (one could have influenced the other) are seen by everyone in that order; concurrent ones may be seen in any order. | Seeing a reply before the question it answers |
| **Session guarantees**: read-your-writes, monotonic reads, monotonic writes, consistent prefix | Weaker, per-client promises (see above). Together roughly what Azure Cosmos DB calls "session" consistency. | Your own order vanishing after you place it |
| **Bounded staleness** | Reads may lag, but by no more than K versions or T seconds | Reading data a day old |
| **Eventual** | If writes stop, all replicas *eventually* converge to the same value. Nothing more. | Only permanent divergence |

The [Azure Cosmos DB consistency levels page](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) is a nice concrete illustration of five points on this spectrum (strong, bounded staleness, session, consistent prefix, eventual). DynamoDB exposes just the two ends within a Region: **eventually consistent reads** (the default) and **strongly consistent reads** (`ConsistentRead=True`).

### Linearizability in practice

A linearizable system is what most developers *assume* a database is: after a write completes, every reader sees it. Concretely, you need it for:

- **Locks and leader election.** "Only one baker may claim order #42" must hold even when two bakers click at the same instant.
- **Uniqueness constraints.** Two customers must not both get the username `cakefan`.
- **Cross-channel timing.** The app writes a photo to S3, then sends a message to a queue telling a worker to resize it. If the worker reads a stale (missing) photo, the pipeline breaks. Before December 2020 this was a real S3 problem; today S3 is strongly consistent for this case.

The single-leader recipe for linearizable reads is to **read from the leader**, and even then the leader must be sure it still *is* the leader (another may have been elected during a network partition). That's why it involves consensus or leases. Strongly consistent reads in DynamoDB are routed to the partition leader, which is why they cost twice as much: 1 RCU per 4 KB instead of 0.5, they can't be served by the other two replicas, and they're slightly more exposed to failures.

> **Q&A — Strong consistency or eventual consistency?**
>
> **Default to eventual, and opt into strong per read where a stale answer causes a bug.** Eventually consistent reads are cheaper (half the RCUs in DynamoDB), slightly faster, and keep working when the leader is briefly unavailable. Most reads, like a product catalogue, a dashboard, or yesterday's analytics, can tolerate staleness that's normally under a second.
>
> Use strong reads for read-modify-write flows, right after a user's own write (read-your-writes), for anything that enforces a rule (is this slot still free?), and for check-then-act logic. Better still, push the rule into the database as an atomic **conditional write** (`ConditionExpression` in DynamoDB, `If-Match` in S3), which is correct regardless of read consistency.

> **Q&A — Linearizability vs serializability?**
>
> They sound alike and are often confused, but they answer different questions.
>
> **Serializability** is an **isolation** property of **transactions** (multiple operations, multiple objects): the outcome is as if transactions ran one at a time in *some* order. It says nothing about real time; that order may not match the wall clock. See isolation levels in [post 09](09-relational-databases-rds.md).
>
> **Linearizability** is a **recency** guarantee on **single objects**: every read sees the latest completed write, in real-time order.
>
> A database can provide both, which is called **strict serializability** (Spanner, Aurora DSQL, FoundationDB), either one, or neither. DynamoDB's `TransactWriteItems` is serializable; its single-item strongly consistent reads are, for practical purposes, linearizable.

### Consensus: how nodes agree

Leader election, fencing, linearizable reads and atomic commit all reduce to one problem: **consensus**, getting several nodes to agree on a value (who is leader for term 7? was transaction T committed?) even when some nodes crash and messages are delayed. The well-known algorithms are **Paxos** (and its practical form, Multi-Paxos), **Raft** (designed to be easier to understand; used in etcd, Consul, CockroachDB) and **Zab** (ZooKeeper).

The properties you need to know:

- They work by **majority quorum**. With 2f + 1 nodes they tolerate f failures: **3 nodes tolerate 1, 5 tolerate 2.** That's why replicas come in odd numbers and why AWS designs spread three copies across three AZs: losing an entire AZ still leaves a majority.
- They use **terms or epochs**, and a new leader needs a majority vote, so two leaders can't both get a majority in the same term. That's the defence against split brain.
- A minority that's cut off **can't make progress**. That's the CAP trade-off below, showing up in practice.
- Consensus isn't free: every decision is at least one round trip to a majority.

You'll rarely implement consensus yourself. You'll use systems built on it, and choose between them by the guarantees they expose.

## CAP and PACELC without the myths

### CAP

The **CAP theorem** (Brewer's conjecture from 2000, proved by Gilbert and Lynch in 2002) is usually stated as "Consistency, Availability, Partition tolerance: pick two." That slogan is misleading. Precisely:

- **C** means *linearizability*, not the "C" in ACID.
- **A** means every request to a non-failed node gets a non-error response, eventually.
- **P** means the system keeps operating despite a **network partition**: some nodes can't talk to others.

Network partitions *will* happen; you don't get to opt out of them. So the real statement is: **when a network partition occurs, a system must choose between staying linearizable (refusing some requests: CP) and staying available (answering with possibly stale data: AP).** When there's no partition, you can have both.

A concrete example: DynamoDB's partition leader is in AZ-1, and AZ-3 gets cut off. A strongly consistent read arriving in AZ-3 can't reach the leader, so it fails or is retried elsewhere. That's choosing C. An eventually consistent read in AZ-3 can be answered by the local replica, possibly stale. That's choosing A. **The same database makes different CAP choices per request.**

CAP's practical value is limited: it considers only one kind of fault (partitions), one consistency model (linearizability), and says nothing about latency. Most practitioners now use PACELC instead.

### PACELC

Daniel Abadi's **PACELC** (2010) adds the trade-off you pay *all the time*, not just during failures:

> if there's a **P**artition, choose **A**vailability or **C**onsistency; **E**lse (normal operation), choose **L**atency or **C**onsistency.

The "else" half is the important one day to day. Even with a perfectly healthy network, keeping replicas in sync means waiting for round trips. Linearizable reads must reach the leader or a quorum, while eventual reads take the nearest copy.

| System | Partition (P→A/C) | Else (E→L/C) | Notes |
|---|---|---|---|
| DynamoDB, eventual reads (default) | PA | EL | Strong reads are PC/EC, per request |
| DynamoDB global tables (default, multi-Region eventual consistency) | PA | EL | LWW across Regions |
| DynamoDB global tables, multi-Region strong consistency | PC | EC | Writes and strong reads pay cross-Region latency |
| Cassandra | PA | EL | Tunable with per-query consistency levels |
| Aurora (single Region, writer) | PC | EC | Replicas offer EL reads |
| Spanner, Aurora DSQL | PC | EC | Strict serializability |
| ElastiCache (Valkey/Redis OSS) | PA-ish | EL | Async replication: failover can lose writes |

> **Q&A — Is CAP really "pick two of three"?**
>
> No. You can't give up P: networks fail whether you like it or not. The choice is only C *or* A, and only *during* a partition, often per operation rather than per system. Calling a database "AP" or "CP" is shorthand at best. Most of the time the trade-off that actually affects your users is PACELC's **latency vs consistency**, which you're paying on every request.

## How AWS services implement all this

Theory is only useful if you can map it to the services you'll run. Here is what each one does under the hood. Numbers are at the time of writing; check the linked docs.

### DynamoDB

- **Partitioning.** A table is split into **partitions** chosen by a hash of the partition key. Partitions are split automatically by size (about 10 GB) and by traffic. Each partition can serve roughly **3,000 RCU and 1,000 WCU per second**. Splitting is invisible to you except through these limits. **Adaptive capacity** and **split for heat** handle moderate skew; nothing fixes a single overloaded item. **CloudWatch Contributor Insights** for DynamoDB shows your most-accessed keys, the fastest way to find a hot partition.
- **Replication.** Each partition has **three replicas in three AZs**, forming a replication group with a Multi-Paxos-elected leader. A write is acknowledged once the leader and enough replicas have persisted it to their write-ahead logs. An AZ outage doesn't lose acknowledged writes.
- **Reads.** Eventually consistent reads (default) can be served by any replica: **0.5 RCU per 4 KB**. Strongly consistent reads (`ConsistentRead=True`) go to the leader: **1 RCU per 4 KB**. Transactional reads cost 2 RCU per 4 KB.
- **Indexes.** LSIs are synchronous and support strong reads; GSIs are asynchronous and eventual-only.
- **Transactions.** `TransactWriteItems` / `TransactGetItems` provide serializable, all-or-nothing operations across up to 100 items in one Region, at double the capacity cost. They use a coordinator and a two-phase protocol internally.
- **Global tables.** Replicas of a table in several Regions, all writable. In the default **multi-Region eventual consistency (MREC)** mode, cross-Region replication is asynchronous (typically around a second) and concurrent writes to the same item are resolved by **last writer wins**. A strongly consistent read only reflects writes made in *its own* Region. **Multi-Region strong consistency (MRSC)**, generally available since mid-2025, synchronously replicates writes to at least one other Region, so strongly consistent reads anywhere see the latest write. It requires exactly three Regions (or two replicas plus a witness), and writes pay cross-Region latency.
- **Streams.** DynamoDB Streams exposes each partition's ordered change log (CDC) for 24 hours, the hook for keeping caches, search indexes and analytics in sync.

### RDS (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Db2)

- **No built-in sharding.** One writer instance holds all the data. You scale it vertically and add read replicas.
- **Multi-AZ (instance deployment).** A **standby** in another AZ receives **synchronous** block-level replication. It doesn't serve reads; it exists only for failover, which usually takes one to two minutes and repoints the endpoint's DNS.
- **Multi-AZ DB cluster** (MySQL and PostgreSQL). One writer and **two readable standbys** in different AZs, with **semi-synchronous** replication: a commit waits for at least one standby. Failover is typically under 35 seconds.
- **Read replicas.** **Asynchronous** copies (up to 15 for MySQL, MariaDB and PostgreSQL), in the same or another Region, each with its own endpoint. Lag is visible in the `ReplicaLag` CloudWatch metric. Reads from them are eventually consistent.

> **Q&A — RDS Multi-AZ standby vs read replica?**
>
> | | Multi-AZ standby (instance) | Read replica |
> |---|---|---|
> | Purpose | **Availability** (failover) | **Read scaling** (and DR if cross-Region) |
> | Replication | Synchronous | Asynchronous |
> | Serves reads | No | Yes |
> | Failover | Automatic, same endpoint | Manual promotion (becomes a standalone DB) |
> | Data loss on failover | None for committed transactions | Possible (lag) |
>
> They're complementary: production databases commonly use Multi-AZ *and* replicas. A Multi-AZ DB cluster blends the two by making its standbys readable.

### Aurora

Aurora (MySQL- and PostgreSQL-compatible) separates compute from a purpose-built, distributed storage layer, and it's a great case study of everything above:

- **Storage is sharded** into 10 GB **protection groups**, spread across a large fleet of storage nodes.
- **Storage is replicated six ways**: two copies in each of three AZs. Writes use a **quorum of 4 of 6**, reads (used for repair and recovery, not normal queries) **3 of 6**. Since 4 + 3 > 6, the sets overlap. Aurora can lose an entire AZ (2 copies) and keep writing, or an AZ plus one more node (3 copies) and still read and repair.
- **"The log is the database."** The writer instance sends only redo-log records to storage. Storage nodes apply them and build pages in the background. Network traffic is far smaller than shipping full pages, and crash recovery is nearly instant.
- **Replicas share the storage.** Up to 15 **Aurora Replicas** read the same storage volume, so a new replica needs no data copy. Replica lag is usually under 100 ms; it covers only the replica's in-memory cache, not the data itself. Failover promotes a replica, typically in under 30 seconds.
- **Aurora Global Database** replicates at the storage layer to up to several secondary Regions, typically with under a second of lag, for disaster recovery and local reads.
- **Scaling writes.** A single Aurora cluster still has one writer. **Aurora PostgreSQL Limitless Database** adds horizontal write scaling by sharding tables across a routing tier. **Aurora DSQL** is a separate serverless distributed SQL service offering active-active, strongly consistent writes across Regions.

### S3

S3 stores every object redundantly across at least three AZs (except One Zone classes). Its consistency model, which [post 03](03-storage-s3-ebs-efs.md) covers in detail, is:

- **Strong read-after-write consistency** for all `PUT`, overwrite and `DELETE` operations on objects, and for `LIST` operations, since December 2020. Before that, overwrites and deletes were eventually consistent. Many old blog posts still say so.
- **Bucket configuration** (policies, lifecycle rules, versioning settings) is eventually consistent: a change may take a while to apply everywhere.
- **No locking between concurrent writers**: simultaneous `PUT`s to the same key resolve as last writer wins. For coordination, use **conditional writes**: `If-None-Match: *` (only create if absent) and `If-Match: <etag>` (only overwrite the version you read). They turn S3 into a safe compare-and-swap store.
- **Replication** (Same- or Cross-Region Replication) is **asynchronous**. Most objects replicate within seconds; **S3 Replication Time Control** offers an SLA of 99.99% of objects within 15 minutes.

### ElastiCache and MemoryDB

These are in-memory and covered next; both use single-leader replication per shard. **ElastiCache** replicates **asynchronously**, so a failover can lose the most recent acknowledged writes. Fine for a cache, risky for a primary database. **MemoryDB** commits every write to a **Multi-AZ transaction log** before acknowledging it, giving durability and strongly consistent reads from the primary (replicas are eventually consistent).

### Cheat sheet

| Service | Sharded? | Replicas | Write ack | Read options |
|---|---|---|---|---|
| DynamoDB | Yes, automatic (hash) | 3 per partition, 3 AZs | Leader + quorum | Eventual (default) or strong |
| DynamoDB global tables | Per Region | +1 per Region | Async (MREC) or sync (MRSC) | Strong only local (MREC) / global (MRSC) |
| RDS Multi-AZ instance | No | 1 standby | Synchronous | Writer only |
| RDS read replicas | No | Up to 15 | Async | Eventual from replicas |
| Aurora | Storage yes (10 GB groups) | 6 storage copies, ≤15 replicas | 4 of 6 storage quorum | Writer (strong) or replicas (lag < ~100 ms) |
| S3 | Yes, internal (by key prefix) | ≥3 AZs | Durable across AZs | Strong read-after-write |
| ElastiCache Valkey/Redis OSS | Optional (cluster mode, 16,384 slots) | 0–5 per shard | Async | Primary or replicas |
| MemoryDB | Yes (cluster) | 0–5 per shard | Multi-AZ transaction log | Strong on primary, eventual on replicas |

## In-memory databases

So far every database assumed data lives on disk. An **in-memory database** keeps its entire dataset in RAM. The best known is **Redis**; **Valkey** is its open-source fork (created under the Linux Foundation in 2024 after Redis changed its licence) and is now the default engine on AWS. Memcached, an even simpler in-memory key-value store, also belongs to this family.

### Why they're fast

The obvious reason is that RAM is about a thousand times faster than SSD for random access (around 100 ns vs around 100 µs). The less obvious reason, which Kleppmann highlights in *DDIA* chapter 3, is that a disk-based database with plenty of RAM *also* serves most reads from memory (its buffer pool and the OS page cache). The bigger win is that an in-memory database **doesn't have to encode data into disk-friendly structures** like B-tree pages. It can keep rich data structures directly in memory and operate on them:

- **Sorted sets**: a leaderboard is `ZADD leaderboard 4200 player:17` and `ZREVRANGE leaderboard 0 9 WITHSCORES` (top 10), each O(log N). Keeping millions of players sorted by score on a disk-based store requires an index and a range scan; in Redis it's the native structure.
- **Hashes, lists, sets, streams, bitmaps, HyperLogLog, geospatial indexes.**
- **Atomic operations** on them: `INCR` for counters and rate limiters, `SET key value NX PX 30000` for a lock with an expiry, `LPUSH`/`BRPOP` for lightweight queues.

Commands execute one at a time on a single main thread, so each command is atomic without locks. Performance is typically sub-millisecond. The flip side is that a slow command (`KEYS *` on a large dataset, a huge `SMEMBERS`) blocks everyone.

### Durability: not as fragile as it sounds

"In-memory" doesn't mean "data vanishes on restart". The options, from weakest to strongest:

| Mechanism | How | What you can lose |
|---|---|---|
| None | Pure cache | Everything on restart (fine for a cache) |
| **Snapshots** (Redis RDB) | Periodically fork and write the full dataset to disk | Everything since the last snapshot |
| **Append-only file** (Redis AOF) | Log every write to disk, `fsync` every second or every write | ~1 second, or nothing at a high cost |
| **Replication** | Copy writes to replicas in other AZs | With async replication, the last writes before a failover |
| **Multi-AZ transaction log** (MemoryDB) | Every write is durably committed across AZs *before* acknowledgement | Nothing acknowledged |

So the honest summary is: **in-memory databases trade capacity and cost per GB for speed**, and you can buy back durability with replication and logging. RAM is far more expensive than disk, so datasets are usually limited to hundreds of GB to low TB.

### Use cases

- **Caching** in front of a slower database, by far the most common use. [Post 12](12-caching-and-cdn.md) is entirely about this.
- **Leaderboards and rankings** (sorted sets). Crumb & Co.'s "most-ordered cakes this week" is one `ZINCRBY` per order.
- **Session stores**: login sessions keyed by session ID, with a TTL.
- **Rate limiting and counters**: `INCR` plus `EXPIRE` per user per minute.
- **Real-time features**: pub/sub, presence ("3 bakers online"), queues, geospatial lookups ("nearest shop").

### On AWS: ElastiCache vs MemoryDB

**Amazon ElastiCache** is a managed service that runs Valkey, Redis OSS or Memcached for you. It doesn't implement its own cache engine; it provisions nodes (EC2 instances with lots of memory, or a serverless option that scales automatically), configures replication and sharding, handles failover, patching and backups, and exposes endpoints. **Amazon MemoryDB** is a Valkey- and Redis OSS-compatible **durable primary database**: same API, plus the Multi-AZ transaction log.

> **Q&A — ElastiCache or MemoryDB?**
>
> | | ElastiCache (Valkey/Redis OSS) | MemoryDB |
> |---|---|---|
> | Intended role | **Cache** in front of another database | **Primary database** |
> | Durability | Async replication + snapshots; failover can lose recent writes | Multi-AZ transaction log; acknowledged writes survive |
> | Write latency | Sub-millisecond | Single-digit milliseconds (it waits for the log) |
> | Read latency | Sub-millisecond / microseconds | Microseconds |
> | Cost | Lower | Higher |
>
> If losing the last second of data on a failover would be a bug (an order book, a game's inventory, a rate limiter that must be exact), use MemoryDB, or keep the source of truth in DynamoDB/Aurora and use ElastiCache as a cache. If the data can always be rebuilt from elsewhere, ElastiCache is the cheaper, faster fit.

ElastiCache and MemoryDB both use everything from this post: data is **sharded** across up to hundreds of shards in **cluster mode** (keys map to one of **16,384 hash slots** via CRC16, and slots are assigned to shards, the fixed-number-of-partitions strategy), and each shard has a primary and **0–5 replicas** spread across AZs with **automatic failover**. A cluster-aware client fetches the slot map and talks directly to the right shard (partition-aware routing). Keys that must be used together in one multi-key command must hash to the same slot; you force that with a **hash tag**: `{order:42}:items` and `{order:42}:status` both hash only on `order:42`.

## Hands-on lab: partitions, consistency and indexes in DynamoDB

You'll deploy a DynamoDB table with an LSI and a GSI plus a Python Lambda function that runs three experiments, then run two small simulations locally:

1. Compare the **cost** of eventually vs strongly consistent reads.
2. Watch a **GSI lag** behind its table, and see that an LSI doesn't.
3. Use **write sharding** to spread a hot date over ten keys and read it back with scatter-gather.
4. (Local, no AWS) Measure how much data moves with `mod N` vs **consistent hashing**.

> **Cost:** an on-demand DynamoDB table with a few hundred items and a handful of Lambda invocations costs well under $0.01, and both services have free tiers. The local simulation is free. Run the **Clean up** step at the end.

### Prerequisites

The same toolchain as [post 08](08-infrastructure-as-code.md): an AWS account you can experiment in, AWS CLI v2 configured for `us-east-1`, Node.js 20+, the CDK CLI (`npm install -g aws-cdk`), an already bootstrapped account/Region, and Python 3.10+ locally.

### Step 1: Create the CDK project

```bash
mkdir distributed-data-lab && cd distributed-data-lab
cdk init app --language typescript
mkdir lambda
```

### Step 2: Define the stack

Replace `lib/distributed-data-lab-stack.ts` with:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as lambda from 'aws-cdk-lib/aws-lambda';

export class DistributedDataLabStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // Orders, partitioned by a generic "pk" so we can try different key designs.
    const table = new dynamodb.Table(this, 'Orders', {
      partitionKey: { name: 'pk', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'sk', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
      removalPolicy: cdk.RemovalPolicy.DESTROY, // lab only: delete data on destroy
    });

    // LSI: same partition key, different sort order. Updated synchronously.
    table.addLocalSecondaryIndex({
      indexName: 'byPickupTime',
      sortKey: { name: 'pickupAt', type: dynamodb.AttributeType.STRING },
    });

    // GSI: a different partition key. Updated asynchronously.
    table.addGlobalSecondaryIndex({
      indexName: 'byCustomer',
      partitionKey: { name: 'customerId', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'sk', type: dynamodb.AttributeType.STRING },
      projectionType: dynamodb.ProjectionType.KEYS_ONLY,
    });

    const fn = new lambda.Function(this, 'Experiments', {
      runtime: lambda.Runtime.PYTHON_3_12,
      handler: 'experiments.handler',
      code: lambda.Code.fromAsset('lambda'),
      timeout: cdk.Duration.seconds(60),
      environment: { TABLE_NAME: table.tableName },
    });
    table.grantReadWriteData(fn);

    new cdk.CfnOutput(this, 'FunctionName', { value: fn.functionName });
    new cdk.CfnOutput(this, 'TableName', { value: table.tableName });
  }
}
```

Note that the LSI has to be declared *now*: DynamoDB only allows LSIs at table creation. The GSI could be added later.

### Step 3: Write the experiments

Create `lambda/experiments.py`:

```python
import os
import time
import uuid
from concurrent.futures import ThreadPoolExecutor

import boto3
from boto3.dynamodb.conditions import Key
from botocore.exceptions import ClientError

table = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])
SHARDS = 10


def read_cost():
    """Experiment 1: eventually vs strongly consistent GetItem."""
    table.put_item(Item={"pk": "SHOP#brooklyn", "sk": "ORDER#0001",
                         "pickupAt": "2026-12-24T09:00", "cake": "lemon drizzle"})
    out = {}
    for consistent in (False, True):
        r = table.get_item(Key={"pk": "SHOP#brooklyn", "sk": "ORDER#0001"},
                           ConsistentRead=consistent,
                           ReturnConsumedCapacity="TOTAL")
        out["strong" if consistent else "eventual"] = r["ConsumedCapacity"]["CapacityUnits"]
    return out  # expect {'eventual': 0.5, 'strong': 1.0}


def index_lag():
    """Experiment 2: how long until a new item shows up in the GSI vs the LSI?"""
    customer = f"CUST#{uuid.uuid4().hex[:8]}"
    sk = f"ORDER#{uuid.uuid4().hex[:8]}"
    table.put_item(Item={"pk": "SHOP#queens", "sk": sk, "customerId": customer,
                         "pickupAt": "2026-12-24T10:30"})

    # LSI: strongly consistent query is allowed and sees the item immediately.
    lsi = table.query(IndexName="byPickupTime", ConsistentRead=True,
                      KeyConditionExpression=Key("pk").eq("SHOP#queens")
                      & Key("pickupAt").eq("2026-12-24T10:30"))

    # GSI: strongly consistent query is rejected outright...
    try:
        table.query(IndexName="byCustomer", ConsistentRead=True,
                    KeyConditionExpression=Key("customerId").eq(customer))
        gsi_strong = "allowed?!"
    except ClientError as e:
        gsi_strong = e.response["Error"]["Code"]  # ValidationException

    # ...and an eventual query may miss the item for a short while.
    start, attempts = time.perf_counter(), 0
    while True:
        attempts += 1
        r = table.query(IndexName="byCustomer",
                        KeyConditionExpression=Key("customerId").eq(customer))
        if r["Count"] > 0 or attempts > 200:
            break
        time.sleep(0.01)
    return {
        "lsi_visible_immediately": lsi["Count"] == 1,
        "gsi_strong_read": gsi_strong,
        "gsi_attempts_until_visible": attempts,
        "gsi_ms_until_visible": round((time.perf_counter() - start) * 1000, 1),
    }


def write_sharding():
    """Experiment 3: spread one hot date over SHARDS keys, then scatter-gather."""
    day = "2026-12-24"
    with table.batch_writer() as batch:
        for i in range(200):
            order_id = uuid.uuid4().hex
            shard = int(order_id, 16) % SHARDS          # computed suffix
            batch.put_item(Item={"pk": f"DAY#{day}#{shard}",
                                 "sk": f"ORDER#{order_id}"})

    def query_shard(shard):
        items, kwargs = [], {"KeyConditionExpression": Key("pk").eq(f"DAY#{day}#{shard}")}
        while True:
            r = table.query(**kwargs)
            items += r["Items"]
            if "LastEvaluatedKey" not in r:
                return items
            kwargs["ExclusiveStartKey"] = r["LastEvaluatedKey"]

    start = time.perf_counter()
    with ThreadPoolExecutor(max_workers=SHARDS) as pool:   # scatter...
        results = list(pool.map(query_shard, range(SHARDS)))
    per_shard = [len(r) for r in results]                   # ...gather
    return {"items_per_shard": per_shard, "total": sum(per_shard),
            "scatter_gather_ms": round((time.perf_counter() - start) * 1000, 1)}


def handler(event, _context):
    exp = event.get("experiment")
    return {"read_cost": read_cost, "index_lag": index_lag,
            "write_sharding": write_sharding}[exp]()
```

### Step 4: Deploy

```bash
npx cdk deploy
```

Note the `FunctionName` output (it starts with `DistributedDataLabStack-Experiments`).

### Step 5: Run the experiments

```bash
FN=$(aws cloudformation describe-stacks --stack-name DistributedDataLabStack \
  --query "Stacks[0].Outputs[?OutputKey=='FunctionName'].OutputValue" --output text)

for exp in read_cost index_lag write_sharding; do
  aws lambda invoke --function-name "$FN" \
    --cli-binary-format raw-in-base64-out \
    --payload "{\"experiment\": \"$exp\"}" out.json >/dev/null && cat out.json; echo
done
```

What to look for:

- **`read_cost`** returns `{"eventual": 0.5, "strong": 1.0}`: the strongly consistent read of a small item costs exactly twice as much, because only the leader replica can serve it.
- **`index_lag`** shows `lsi_visible_immediately: true`, `gsi_strong_read: "ValidationException"`, and usually one or a few attempts (tens of milliseconds) before the GSI sees the item. Run it several times; occasionally the first attempt succeeds. Your code has to be correct either way.
- **`write_sharding`** shows 200 items spread roughly evenly (around 20 per shard) and the time for ten parallel queries. Try changing `SHARDS` to 1 and redeploying: with the date alone as key, every write of a real Christmas Eve would land on one partition.

### Step 6: Look at the hot keys (optional)

In the DynamoDB console, open the table → **Monitor** → enable **CloudWatch Contributor Insights**, then re-run `write_sharding` a few times. The "most accessed keys" graph shows the `DAY#2026-12-24#N` keys sharing the load. Contributor Insights is billed per event, so disable it again afterwards (it's also removed when the table is deleted).

### Step 7: Simulate rebalancing locally

No AWS needed. Save as `rebalance.py`:

```python
import bisect
import hashlib

def h(s: str) -> int:
    return int(hashlib.md5(s.encode()).hexdigest(), 16)

keys = [f"order#{i}" for i in range(100_000)]

# 1) hash mod N: 4 nodes -> 5 nodes
moved = sum(h(k) % 4 != h(k) % 5 for k in keys)
print(f"mod-N:            {moved / len(keys):.0%} of keys moved")

# 2) consistent hashing with virtual nodes
def ring(nodes, vnodes=100):
    points = sorted((h(f"{n}#{v}"), n) for n in nodes for v in range(vnodes))
    return [p for p, _ in points], [n for _, n in points]

def owner(r, key):
    hashes, names = r
    i = bisect.bisect(hashes, h(key)) % len(hashes)   # next point clockwise
    return names[i]

before = ring(["n1", "n2", "n3", "n4"])
after = ring(["n1", "n2", "n3", "n4", "n5"])
moved = sum(owner(before, k) != owner(after, k) for k in keys)
print(f"consistent hash:  {moved / len(keys):.0%} of keys moved")
```

```bash
python3 rebalance.py
# mod-N:            80% of keys moved
# consistent hash:  ~20% of keys moved   (≈ 1/5: only what the new node takes over)
```

That 80% vs 20% is why no real system uses plain `mod N`.

### Step 8: Clean up

```bash
npx cdk destroy
```

The table's `RemovalPolicy.DESTROY` makes CloudFormation delete it along with its data. Confirm in the DynamoDB console that the table is gone, and in CloudWatch → Log groups delete `/aws/lambda/DistributedDataLabStack-Experiments…` if you don't want to keep the logs (CDK doesn't delete Lambda log groups it didn't create).

## Production practice

### Designing for distribution

- **Start from access patterns.** List every query the application makes, with its expected rate, *before* choosing keys. In DynamoDB the table design *is* the query design ([post 10](10-nosql-dynamodb.md)).
- **Pick high-cardinality, evenly accessed partition keys.** Then ask: what happens on the busiest day of the year? Black Friday, Christmas Eve, the minute a concert goes on sale.
- **Avoid cross-shard operations on hot paths.** Keep data that's read or written together under the same partition key (an item collection), so one request touches one partition.
- **Write-shard known hot keys**, and document the shard count; changing it later means migrating data.
- **Don't shard a relational database until you've exhausted the alternatives**: vertical scaling, read replicas, caching, archiving old data, and moving specific hot workloads to DynamoDB.

### Choosing consistency on purpose

- For every read, ask **"what goes wrong if this is a second stale?"** Use strong reads only where the answer is "a bug".
- Prefer **conditional writes** and **transactions** over check-then-act. A strongly consistent read followed by an unconditional write still has a race.
- Make the read path **read-your-writes** for the user who just wrote: route to the leader, use `ConsistentRead`, or return the written object in the write response so the client never needs to re-read.
- **Never use a GSI** (or any async index or read replica) for logic that requires the latest data, such as uniqueness checks or "has this customer already ordered?"

### Operating replicated systems

- **Watch replication lag**: `ReplicaLag` (RDS), `AuroraReplicaLag`, `ReplicationLatency` (DynamoDB global tables), `ReplicationLag` (ElastiCache). Alarm on it; lag that grows without bound means a replica can't keep up.
- **Test failover**. RDS and Aurora support forced failover (`aws rds reboot-db-instance --force-failover`, `aws rds failover-db-cluster`), ElastiCache has a `TestFailover` API, and **AWS Fault Injection Service** can inject AZ-level faults. Measure how long your *application* takes to recover, not just the database; client connection pools and DNS caching are the usual culprits.
- **Spread across three AZs**, so a majority survives an AZ loss.
- **Know your RPO and RTO** for Regional disasters, and which replication mode delivers them: async global replication gives seconds of RPO, synchronous gives zero at a latency cost.

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Date or status as partition key | Hot partition, throttling on peak days | High-cardinality key; GSI or write sharding for the date |
| Reading from a replica or GSI right after writing | "My order disappeared"; duplicate submissions | Read-your-writes: leader / `ConsistentRead` / return data from the write |
| Assuming ElastiCache is durable | Lost sessions or counters after failover | MemoryDB, or keep truth in a durable DB |
| `Scan` to answer "all orders today" | Reads the whole table on every request | A GSI or a precomputed aggregate |
| LWW multi-Region writes to the same item | Silent lost updates | Home-Region writes, or MRSC, or conflict-free data design |
| Long DNS caching in clients | Minutes of errors after a failover | Short DNS TTL; reconnect on error |
| Treating a quorum as strong consistency | Rare stale reads in edge cases | Use a leader- or consensus-based read if you need linearizability |

## How this connects to the rest of the series

- [09 — Relational databases and RDS](09-relational-databases-rds.md): the single-node foundations (indexes, transactions, isolation) that this post distributes.
- [10 — NoSQL and DynamoDB](10-nosql-dynamodb.md): the DynamoDB data model, capacity modes and single-table design built on the partitioning described here.
- [12 — Caching and CDN](12-caching-and-cdn.md): replication's cousin. A cache is a copy you're allowed to lose, with all the same consistency questions.
- [13 — Messaging and events](13-messaging-and-events.md): streams and CDC as a way to propagate changes between systems.
- [14 — Resilience patterns](14-resilience-patterns.md): timeouts, retries and idempotency for clients of databases that fail over.
- [15 — Distributed transactions and sagas](15-distributed-transactions-sagas.md): what to do when a business operation spans shards or services.

## References

- Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 1st ed.): ch. 3 (in-memory databases), ch. 5 "Replication", ch. 6 "Partitioning", ch. 9 "Consistency and Consensus".
- DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store", SOSP 2007.
- Elhemali et al., "Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service", USENIX ATC 2022.
- Verbitski et al., "Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases", SIGMOD 2017.
- Daniel Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design" (PACELC), IEEE Computer, 2012.
- DynamoDB: [Partitions and data distribution](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.Partitions.html)
- DynamoDB: [Designing partition keys to distribute your workload](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-uniform-load.html)
- DynamoDB: [Using write sharding](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-sharding.html)
- DynamoDB: [Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- DynamoDB: [Local secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html) and [Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
- DynamoDB: [Global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)
- DynamoDB: [CloudWatch Contributor Insights](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/contributorinsights_HowItWorks.html)
- RDS: [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) and [Read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- Aurora: [Amazon Aurora storage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html) and [Replication with Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html)
- S3: [Amazon S3 data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel) and [Conditional requests](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-requests.html)
- ElastiCache: [What is Amazon ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- MemoryDB: [What is MemoryDB?](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html)
- AWS: [In-memory databases](https://aws.amazon.com/nosql/in-memory/)
- Azure Cosmos DB: [Consistency levels](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) (a clear illustration of the consistency spectrum)
