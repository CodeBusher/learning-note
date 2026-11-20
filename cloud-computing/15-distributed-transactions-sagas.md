# Distributed Transactions on AWS: Two-Phase Commit, the Transactional Outbox, Event Sourcing and Sagas with Step Functions

This post is for developers who know what a database transaction is but have never had to keep data consistent across *several* services, each with its own database. By the end you'll understand why classic ACID transactions stop working once a system is split into microservices, what two-phase commit is and why almost nobody uses it in the cloud, and the patterns that replaced it: the **transactional outbox**, **event sourcing**, and **sagas** in both their orchestrated and choreographed forms. You'll then build an orchestrated saga with **AWS Step Functions** and feed it from a transactional outbox on **DynamoDB**, all in AWS CDK.

## TL;DR

- **One database, one transaction; many databases, no transaction.** ACID guarantees stop at the edge of a single database. As soon as an order touches an Orders service, an Inventory service and a Payments service, each with its own store, you need a different tool.
- **Two-phase commit (2PC)** makes several databases commit atomically, but it blocks when the coordinator fails, holds locks across the network, and isn't supported by most cloud services (DynamoDB across services, SQS, SNS, EventBridge, third-party APIs). Treat it as a historical baseline, not an option.
- **Transactional outbox** solves the "dual write" problem: write the business row *and* an event row in the *same local transaction*, then relay the event to a queue or bus. It gives **at-least-once** delivery, so consumers must be idempotent. On DynamoDB, **DynamoDB Streams** replaces the polling relay.
- **Event sourcing** stores the *events* as the source of truth and derives current state by replaying them. It gives a perfect audit log and time travel, but reads need projections (**CQRS**), which are usually eventually consistent. The outbox is the industry default; event sourcing is for domains that genuinely think in events.
- **A saga** is a sequence of local transactions, one per service. If a step fails, the saga runs **compensating transactions** for the steps already done. Sagas are ACD, not ACID: there is no isolation, so you design for it (semantic locks such as `PENDING` states, idempotency, careful step ordering).
- **Orchestration** puts the saga's logic in one place (a state machine); **choreography** lets services react to each other's events over a bus such as EventBridge. Orchestration is easier to observe and change; choreography is more loosely coupled but harder to follow as it grows.
- **AWS Step Functions** is a serverless, managed orchestrator: Standard workflows run up to a year with exactly-once step transitions, and its built-in `Retry`/`Catch` make compensation logic declarative.

---

## The problem: one business action, many databases

Meet **Crumb & Co.**, a bakery that takes custom cake orders online: customers upload a photo of the cake they want, pick a pickup date and pay; bakers see the queue. When the business was small, all of this lived in one application with one database, and placing an order looked like this:

```sql
BEGIN;
  INSERT INTO orders (id, customer_id, status) VALUES (42, 7, 'CONFIRMED');
  UPDATE oven_slots SET reserved = reserved + 1 WHERE day = '2026-12-24' AND reserved < capacity;
  INSERT INTO payments (order_id, amount_cents, state) VALUES (42, 4500, 'CHARGED');
COMMIT;
```

That `BEGIN … COMMIT` gave them four guarantees for free, the famous **ACID** properties (covered in depth in [Relational Databases and RDS](09-relational-databases-rds.md)):

| Property | What it means here |
|---|---|
| **Atomicity** | All three writes happen, or none do. No order without a payment. |
| **Consistency** | Constraints (like `reserved < capacity`) hold before and after. |
| **Isolation** | Another customer booking the last Christmas Eve slot at the same moment can't see a half-finished order. |
| **Durability** | Once `COMMIT` returns, a crash doesn't lose it. |

Then Crumb & Co. grew: three shops, a mobile app, a payment provider, a courier partner. The team split the monolith into **microservices** (see [Serverless and Microservices](07-serverless-and-microservices.md)), each owning its data:

```
  Order service ──► orders table (DynamoDB)
  Kitchen service ─► oven_slots table (Aurora)
  Payment service ─► calls Stripe, stores payment records
  Delivery service ─► calls the courier's HTTP API
```

The **database-per-service** rule is what makes microservices independently deployable: the Kitchen team can change its schema without asking anyone. But it also means there's no longer a single `BEGIN … COMMIT` that spans an order. The Order service can commit its row, the Kitchen service can commit its slot, and then the card is declined. Now there's a reserved oven slot for a cake nobody paid for.

This post is about the patterns that answer: **how do we keep a multi-service business operation consistent when no single transaction covers it?**

Two separate problems hide inside that question, and it helps to name them up front:

1. **The dual-write problem** (inside one service). The Order service must both *save the order* and *tell the world* ("OrderPlaced"). Those are two different systems (a database and a message bus). How do we make sure both happen? → **Transactional outbox** or **event sourcing**.
2. **The distributed-transaction problem** (across services). Ordering a cake requires work in several services that must all succeed or all be undone. → **Sagas** (orchestration or choreography), with **Step Functions** as the AWS-native orchestrator.

Before the modern answers, let's look at the classic one and why it doesn't fit.

## The classic answer: two-phase commit, and why the cloud avoided it

**Two-phase commit (2PC)** is an algorithm for making several databases (the **participants**) commit or abort a transaction *together*. A **coordinator** (often a library in the application, or a transaction manager) drives it:

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant O as Orders DB
    participant K as Kitchen DB
    participant P as Payments DB
    Note over C,P: Each participant has already done its writes, uncommitted, holding locks
    C->>O: PREPARE
    C->>K: PREPARE
    C->>P: PREPARE
    O-->>C: YES (promise: I can commit, durably)
    K-->>C: YES
    P-->>C: YES
    Note over C: Writes COMMIT decision to its own log (the point of no return)
    C->>O: COMMIT
    C->>K: COMMIT
    C->>P: COMMIT
```

- **Phase 1, prepare.** The coordinator asks every participant: "can you commit?" A participant that answers **yes** writes everything to disk and *promises* it will commit if asked, no matter what (even after a crash). From that moment it can no longer unilaterally abort.
- **Phase 2, commit/abort.** If every participant said yes, the coordinator durably records "commit" and tells everyone to commit. If anyone said no (or timed out), it tells everyone to abort.

It works, and it's standardised (the **X/Open XA** interface, supported by PostgreSQL, MySQL, Oracle and Java's JTA). So why is this post mostly about other patterns?

**1. It blocks.** If the coordinator crashes *after* participants voted yes but *before* they heard the decision, they are **in doubt**: they promised not to abort, but they don't know whether to commit. They must hold their row locks until the coordinator recovers. Kleppmann (DDIA ch. 9) describes this vividly: in-doubt transactions can hold locks for hours, blocking every other transaction that touches those rows. Three-phase commit tries to fix this but assumes bounded network delays, which real networks don't provide.

**2. It couples availability.** A 2PC transaction succeeds only if *every* participant and the coordinator are up. If each of four services is 99.9% available, the transaction is at best about 99.6% available. You've made the system *less* available by distributing it.

**3. Locks across the network.** Locks are held for at least one full round trip to the slowest participant. Throughput drops as latency rises.

**4. Most cloud building blocks don't speak it.** SQS, SNS, EventBridge, Kinesis, S3 and third-party HTTP APIs (Stripe, the courier) cannot participate in an XA transaction. DynamoDB has transactions (`TransactWriteItems`), but they are scoped to tables in one account and region and are not exposed as an XA participant you could enlist alongside Aurora. You can't 2PC your way across "write to DynamoDB, charge a card through Stripe, publish to EventBridge".

> **Q&A — Doesn't DynamoDB `TransactWriteItems` solve this?**
>
> It solves it *inside one service*. `TransactWriteItems` atomically writes up to 100 items (at the time of writing) across one or more tables in the same account and region. Internally DynamoDB runs its own coordinator protocol, which is why a transactional write consumes twice the write capacity of a normal one. That's perfect for "save the order and its outbox event together" (we'll use it in the lab). It does *not* help when the second write belongs to another team's database, a payment API or a message bus. The pattern that does is the saga.

So the cloud industry, following Richardson (*Microservices Patterns*, ch. 4), largely settled on: **use local ACID transactions inside each service, and coordinate across services with messages and sagas.** That needs messages you can trust, which brings us to the first pattern.

## The dual-write problem

Take the Order service alone. Placing an order must do two things:

1. Insert the order into the orders table.
2. Publish an `OrderPlaced` event so the Kitchen, Payment and Notification services can react.

The naive code:

```python
def place_order(order):
    orders_table.put_item(Item=order)            # write 1: database
    events.put_events(Entries=[order_placed(order)])   # write 2: message bus
```

This is a **dual write**: two writes to two systems with no transaction around them. Every possible failure is a bug:

| Crash point | Result |
|---|---|
| After the DB write, before publishing | Order is saved but nobody hears about it. The cake is never baked. Silent data loss. |
| Swap the order: publish first, then DB write fails | Kitchen reserves an oven slot for an order that doesn't exist. |
| Publish times out, but actually succeeded; code retries | Event published twice. |

Wrapping it in `try/except` doesn't help, because the process can die (Lambda timeout, out-of-memory, deployment, hardware failure) between any two lines. In cloud applications, the user's data is the most important thing; actions like baking, charging and notifying are *driven by* that data. So we need a way to guarantee that **once the data is persisted, the follow-up actions will eventually be triggered**, even across crashes and restarts.

## Transactional outbox

The **transactional outbox** pattern (Richardson ch. 3) makes the event part of the same local transaction as the business data:

1. Next to the business table (e.g. `orders`), keep an **outbox** table.
2. Whenever the service changes the business table, it writes a row describing the change (the **event**, e.g. "order 42 was inserted") into the outbox **in the same local transaction**. Either both rows commit or neither does.
3. A separate **message relay** reads the outbox, publishes each event to a queue or bus (SQS, SNS, EventBridge, Kafka), and then marks the event as sent (deletes it or flags it).

```mermaid
flowchart LR
    API[Order service] -- "one local transaction" --> DB[(orders + outbox)]
    DB -- "relay reads new outbox rows" --> R[Message relay]
    R -- publish --> BUS[[SQS / SNS / EventBridge]]
    R -- "delete or mark sent" --> DB
    BUS --> K[Kitchen service]
    BUS --> P[Payment service]
```

Because the order and the event commit atomically, the system can never end up with an order nobody hears about. If the process crashes after the commit, the event is sitting in the outbox; when the relay restarts, it finds it and publishes it.

In SQL it looks like this:

```sql
BEGIN;
  INSERT INTO orders (id, customer_id, status) VALUES (42, 7, 'PENDING');
  INSERT INTO outbox (id, aggregate_type, aggregate_id, event_type, payload, created_at)
  VALUES (gen_random_uuid(), 'Order', 42, 'OrderPlaced', '{"orderId":42,...}', now());
COMMIT;
```

### Two ways to build the relay

**Polling publisher.** A periodic job (for example a Lambda run every few seconds by EventBridge Scheduler) queries `SELECT … FROM outbox ORDER BY created_at LIMIT 100`, publishes them, then deletes them. Simple, works on any database, but polling adds latency and load, and running more than one poller needs care (e.g. `SELECT … FOR UPDATE SKIP LOCKED` in PostgreSQL) to avoid both pollers publishing the same rows.

**Transaction log tailing (change data capture).** Every database already writes a log of committed changes for its own durability and replication (PostgreSQL's WAL, MySQL's binlog). **Change data capture (CDC)** reads that log and turns committed changes into a stream. The relay subscribes to the stream instead of polling. Examples: Debezium for PostgreSQL/MySQL, AWS DMS, Aurora's integrations, and on DynamoDB, **DynamoDB Streams**.

> **Q&A — Polling publisher or transaction log tailing?**
>
> | | Polling publisher | Log tailing / CDC |
> |---|---|---|
> | Latency | Polling interval (seconds) | Near real time (typically sub-second) |
> | DB load | Repeated queries, even when idle | Reads the log the DB writes anyway |
> | Ordering | Whatever your `ORDER BY` gives; tricky with concurrent writers | Commit order per key/shard |
> | Setup | Trivial, any database | Needs a CDC-capable store or tool (DynamoDB Streams, Debezium, DMS) |
> | Good for | Low-volume services, prototypes | Production, high volume |
>
> On AWS the decision is often made for you: with DynamoDB, Streams is built in and cheap, so you never write a poller.

### The DynamoDB version: Streams as the relay

**DynamoDB Streams** records every item-level change (insert, modify, remove) to a table, in order per item, and keeps each record for 24 hours. A Lambda **event source mapping** polls the stream for you and invokes your function with batches of records. That's a fully managed relay.

With DynamoDB you have two options:

- **Stream the business table directly.** Every change to an `ORDER#…` item *is* the event. No outbox table at all. This is the leanest option when consumers are happy with "row changed" events.
- **Write an explicit outbox item** with `TransactWriteItems` alongside the business item, and filter the stream to outbox items only. This lets you publish *domain* events ("OrderPlaced", with exactly the fields consumers need) rather than leaking your internal table layout. This is what the lab does.

DynamoDB Streams is change data capture for DynamoDB. So, as the outbox pattern always intended, the relay doesn't need a poller you operate.

### The big caveat: at-least-once delivery

Suppose the relay publishes an event and then crashes before deleting the outbox row (or, with Streams, before the batch is acknowledged). On restart it publishes the same event again. There's no way to make "publish" and "delete" atomic either; that would be another dual write. So:

> **The transactional outbox guarantees at-least-once delivery, not exactly-once. Every consumer must be idempotent** (processing the same event twice has the same effect as once), usually by deduplicating on an event ID or making the update naturally idempotent.

The tools for idempotent consumers (idempotency keys, dedupe tables, conditional writes) are covered in [Resilience Patterns](14-resilience-patterns.md). In short: give every event a unique `eventId`; the consumer records processed IDs with a conditional write (`attribute_not_exists`), or makes its update naturally idempotent ("set status to CHARGED" rather than "add 45 to balance").

Other details that bite in production:

- **Ordering.** Streams preserve order per item (per partition key). Across different orders there's no global order; design consumers not to need one.
- **Outbox growth.** Delete published rows or set a DynamoDB **TTL** (time to live) attribute so old rows expire automatically. In SQL, a cleanup job.
- **Poison events.** An event the relay can't publish (malformed, too big) blocks the shard behind it. Configure the event source mapping with `bisectBatchOnError`, a `maxRecordAge`/`retryAttempts` limit, and an on-failure destination (an SQS queue) so one bad record doesn't stall everything.
- **Schema.** The outbox payload is a public contract. Version it (`"schemaVersion": 2`), and add fields rather than renaming them.

## Event sourcing

The outbox keeps **two** representations of the same truth: the current state (the `orders` table) and a trail of changes (the outbox). **Event sourcing** (Richardson ch. 6) asks: why not keep *only* the changes?

In an event-sourced system, the database of record is an append-only **event store**. Every change to a business entity (an **aggregate**, in domain-driven design terms: an order, an account, a cart) is stored as an immutable event:

| aggregate_id | version | event_type | data | timestamp |
|---|---|---|---|---|
| order-42 | 1 | OrderPlaced | `{customer: 7, cake: "lemon drizzle", size: 8}` | 14:00:01 |
| order-42 | 2 | PhotoAttached | `{s3Key: "uploads/42.jpg"}` | 14:00:09 |
| order-42 | 3 | OvenSlotReserved | `{day: "2026-12-24"}` | 14:00:12 |
| order-42 | 4 | PaymentCaptured | `{amountCents: 4500}` | 14:00:15 |
| order-42 | 5 | SizeChanged | `{from: 8, to: 10}` | 16:30:40 |

There is no `orders` table storing "size = 10". To know the current state, you **replay** the events in order: start from nothing, apply `OrderPlaced`, then `PhotoAttached`, and so on. Replay up to *any* timestamp and you get the state as it was then: a **point-in-time (PIT)** view. "What did order 42 look like at 15:00?" is just "replay events with timestamp ≤ 15:00".

```python
def apply(state, event):
    match event["event_type"]:
        case "OrderPlaced":      return {**event["data"], "status": "PLACED"}
        case "OvenSlotReserved": return {**state, "slot": event["data"]["day"]}
        case "PaymentCaptured":  return {**state, "status": "PAID"}
        case "SizeChanged":      return {**state, "size": event["data"]["to"]}
        case _:                  return state

def load(order_id, as_of=None):
    state = None
    for e in event_store.read(order_id):          # ordered by version
        if as_of and e["timestamp"] > as_of:
            break
        state = apply(state, e)
    return state
```

### How it works under the hood

**Writing.** A command ("change size to 10") loads the aggregate by replaying its events, checks business rules against that state, and appends new events. To prevent two concurrent commands from both appending version 6, the append is **optimistically locked**: "append version 6 only if the latest version is still 5". On DynamoDB, an event store table with partition key `aggregateId` and sort key `version`, and a conditional put `attribute_not_exists(version)`, gives exactly this. Whoever loses the race retries with fresh state.

**Publishing.** Appending events *is* the state change, so there's no dual-write problem: the event store's own change stream (DynamoDB Streams again) feeds every downstream consumer. Event sourcing gets the outbox's guarantee for free, because the events *are* the outbox.

**Snapshots.** An aggregate with 50,000 events (a long-lived bank account) is slow to replay. Periodically store a **snapshot** ("state as of version 49,000"), then replay only the events after it.

**Reading and CQRS.** Replaying events on *every* read request is too costly in practice, and queries like "all orders for Christmas Eve over £40" can't be answered by replaying one aggregate at a time. So event sourcing almost always comes with **CQRS (Command Query Responsibility Segregation)**: the write side appends events; one or more **projections** (read models) subscribe to the event stream and maintain query-optimised tables (a DynamoDB table keyed by pickup day, an OpenSearch index for search, a Redshift table for analytics). Reads go to the projections.

```mermaid
flowchart LR
    CMD[Commands] --> W[Write model<br/>validate + append]
    W --> ES[(Event store<br/>append-only)]
    ES -- stream --> P1[Projection: orders by day]
    ES -- stream --> P2[Projection: search index]
    ES -- stream --> P3[Other services]
    Q[Queries] --> P1
    Q --> P2
```

The projections are updated *after* the event is stored, asynchronously. So a customer who changes the cake size and immediately reloads the page may briefly see the old size. CQRS read models are **eventually consistent**. (A command handler can still read its own aggregate strongly by replaying from the event store, so business rules are enforced on current data; it's the *query* side that lags.)

> **Q&A — Event sourcing or CQRS?**
>
> They're different patterns that are often confused because they're often combined. **Event sourcing** is about *storage*: the source of truth is a log of events. **CQRS** is about *separating* the model you write to from the model(s) you read from. You can do CQRS without event sourcing (write to a normalised Aurora schema, project into a denormalised DynamoDB table via CDC). Event sourcing without CQRS is rarely practical beyond trivial queries, because the only thing an event store answers efficiently is "give me the events of aggregate X".

### What's hard about event sourcing

- **Schema evolution.** Events are immutable and kept forever. When `SizeChanged` gains a unit field, old events don't have it. You write **upcasters** that translate old event versions into the new shape on read.
- **Deleting data.** Privacy laws (GDPR's right to erasure) clash with an immutable log. A common technique is **crypto-shredding**: encrypt each customer's personal data with a per-customer key (e.g. in KMS, see [Security in Depth](18-security-in-depth.md)), and delete the key to make the data unreadable.
- **Learning curve and tooling.** Most developers, ORMs, admin tools and BI tools assume "a table of current state". Debugging "why is this field wrong" means reading a sequence of events.
- **Eventual consistency of reads**, as above, which leaks into UX.

### Transactional outbox vs event sourcing

Both are event-driven on the write path. The difference is **which data is the first-class citizen, the source of truth**:

| | Transactional outbox | Event sourcing |
|---|---|---|
| Source of truth | Current state (base table) | Event log |
| Events are… | A side effect of state changes | The state changes themselves |
| Write path | Update state + insert event, one transaction | Append event (optimistic lock on version) |
| Read path | Read the base table: **strongly consistent** if you read the primary | Read projections: usually **eventually consistent** |
| History / audit | Only what you chose to keep | Complete, by construction |
| Time travel (PIT) | Not without extra work | Built in |
| Familiarity / tooling | High: it's just tables | Low: new mental model |
| Typical use | Most business systems | Ledgers, audit-heavy domains, collaborative editing, systems that need "what happened and when" |

The outbox is still the dominant pattern in industry because it's easier to reason about and because existing tools and developer knowledge are built around state tables. Event sourcing shines where the *history* is the product.

A good illustration is collaborative editing. Suppose a document contains "CAT". Bob prepends "S" (wanting "SCAT") while Alice, at the same moment, appends "S" (wanting "CATS"). If the system stores only the latest *state*, one write overwrites the other: the result is "SCAT" or "CATS", and someone's edit is lost. If the system stores *operations* ("insert S at position 0", "insert S at position 3"), it can merge them into "SCATS". Note that the log alone isn't the whole story: concurrent operations must be transformed against each other (Alice's "position 3" becomes position 4 after Bob's insert). Real editors such as Google Docs use **operational transformation (OT)** or **CRDTs** for that step. But both rely on keeping the operations, not just the latest state, which is the event-sourcing idea.

> **Q&A — Transactional outbox or event sourcing?**
>
> Default to the **outbox** (or plain CDC from your table). Choose **event sourcing** only when you can name a concrete need that only a full event history meets: regulators asking "show every change to this account", undo/replay of user actions, rebuilding read models in new shapes, or temporal queries ("what was the balance at month-end?"). If your main motivation is "we want to publish events reliably", the outbox already does that with far less machinery.

## Sagas: transactions that span services

Now the cross-service problem. Placing a cake order at the grown-up Crumb & Co. needs four local transactions in four services:

1. **Order service**: register the order (status `PENDING`).
2. **Kitchen service**: reserve an oven slot on the pickup day.
3. **Payment service**: charge the customer's card.
4. **Delivery service**: book a courier (for delivery orders).

Each service can commit its own step. The question is how to make the *whole* thing behave like one transaction: if step 3 fails, steps 1 and 2 must be undone.

A **saga** (the term comes from a 1987 paper by Garcia-Molina and Salem on long-lived transactions) is a sequence of local transactions where each step is paired with a **compensating transaction** that semantically undoes it. If step *n* fails, the saga executes the compensations for steps *n−1 … 1* in reverse order.

| Step | Service | Forward transaction | Compensating transaction |
|---|---|---|---|
| T1 | Order | Create order `PENDING` | Mark order `REJECTED` |
| T2 | Kitchen | Reserve oven slot | Release oven slot |
| T3 | Payment | Charge card | Refund card |
| T4 | Delivery | Book courier | Cancel courier booking |

If T3 fails (card declined), the saga runs C2 (release slot) then C1 (reject order). The customer sees "payment declined", and no oven slot is wasted.

> **Q&A — Compensating transaction or rollback?**
>
> A database **rollback** erases uncommitted work as if it never happened; nobody else ever saw it. A **compensating transaction** is a *new*, committed transaction that semantically reverses an earlier committed one. The earlier one *did* happen, and others may have seen it. A refund is the classic example: the charge appears on the customer's statement, and then a refund appears. Compensation is business logic, not a database feature, so you design it per step. Some actions can't be compensated at all (an email that's already sent can only be followed by an apology email), which affects how you order the steps.

### Structuring a saga: compensatable, pivot, retriable

Richardson (ch. 4) classifies saga steps into three kinds, and the classification tells you how to *order* them:

- **Compensatable transactions** can be undone. They go first.
- The **pivot transaction** is the go/no-go point. If it succeeds, the saga will run to completion. It's typically the step most likely to fail for business reasons, or the one that's hard to undo, such as charging a card.
- **Retriable transactions** come after the pivot and are guaranteed to eventually succeed if retried (perhaps with a fallback), so they never need compensation.

For Crumb & Co.: create order (compensatable) → reserve oven slot (compensatable) → **charge card (pivot)** → confirm order and notify bakers (retriable). Courier booking could be made retriable by having a fallback: "if no courier is available, convert to in-store pickup and notify the customer". Putting irreversible things (emails, physical shipping) *after* the pivot is the single most useful saga design rule.

### The isolation problem

A saga is **ACD**: atomic in the sense that it eventually completes or compensates, consistent per service, durable. It is **not isolated**. Between T2 and C2, other transactions can see the reserved slot; between T1 and C1, an admin dashboard can see the order. Richardson lists the resulting anomalies:

- **Lost updates**: one saga overwrites changes made by another without reading them.
- **Dirty reads**: a transaction reads data that a saga later compensates away (e.g. a report counts a slot reservation that's about to be released).
- **Fuzzy (non-repeatable) reads**: two steps of one saga read the same data and see different values because another saga changed it in between.

And the countermeasures:

| Countermeasure | Idea | Crumb & Co. example |
|---|---|---|
| **Semantic lock** | Mark records touched by an in-flight saga with a status flag; others treat flagged records carefully | Order status `PENDING` until the saga ends; the bakers' screen hides `PENDING` orders |
| **Commutative updates** | Design updates so order doesn't matter | `reserved = reserved + 1` and `- 1` rather than "set reserved to 4" |
| **Pessimistic view** | Reorder steps to minimise the business risk of dirty reads | Reserve the slot before charging, so you never charge for a slot that doesn't exist |
| **Reread value** | Before overwriting, reread and verify the record hasn't changed (optimistic locking) | Conditional update on a `version` attribute |
| **Version file** | Record operations as they arrive so they can be reordered | A cancel that arrives before the create is remembered and applied |
| **By value** | Choose the mechanism per request by business risk | Large wedding-cake orders go through a stricter flow |

There are two ways to coordinate the steps: **orchestration** and **choreography**.

## Saga orchestration

In an **orchestrated** saga, a dedicated component, the **orchestrator**, tells each participant what to do and decides the next step based on the reply. It's a state machine whose state is "which step is this saga at?".

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant Ord as Order svc
    participant K as Kitchen svc
    participant P as Payment svc
    O->>Ord: CreateOrder (PENDING)
    Ord-->>O: ok
    O->>K: ReserveOvenSlot
    K-->>O: ok
    O->>P: ChargeCard
    P-->>O: FAILED (card declined)
    Note over O: switch to compensation
    O->>K: ReleaseOvenSlot
    K-->>O: ok
    O->>Ord: RejectOrder
    Ord-->>O: ok
```

The orchestrator persists its progress after every step, so that if it crashes it resumes where it left off. If you built one yourself, its table would look like this:

| saga_id | current_step | failure_reason | created_at | customer_id |
|---|---|---|---|---|
| 101 | RESERVING_OVEN_SLOT | | 14:00:01 | 2 |
| 102 | COMPENSATING_OVEN_SLOT | Card declined | 14:02:10 | 3 |
| 103 | COMPLETED | | 14:03:44 | 9 |

Walking through saga 102:

1. The orchestrator invokes the Order service; it commits a local transaction (order `PENDING`) and replies success.
2. The orchestrator commits *its own* local transaction (`current_step = RESERVING_OVEN_SLOT`), then invokes the Kitchen service, which reserves a slot and replies success.
3. The orchestrator records progress and invokes the Payment service. The card is declined; Payment replies failure.
4. The orchestrator can't simply stop. It records `COMPENSATING_OVEN_SLOT` with the reason, commands the Kitchen service to release the slot, then commands the Order service to reject the order. Only then is the saga finished (as "rolled back").

Notice the orchestrator is itself doing dual writes: "update my state" and "send a command". In a hand-built orchestrator you'd use an outbox for its commands too. Managed orchestrators like Step Functions handle this internally.

**Pros of orchestration**

- **Centralised visibility.** "Where is order 101 right now?" and "why did checkout fail?" are a single lookup in the orchestrator's state.
- **The flow lives in one place.** Adding a step or changing the order is one change, reviewed in one file.
- **Participants stay simple.** They expose commands ("reserve slot", "release slot") and don't need to know about each other, which also avoids cyclic dependencies between services.

**Cons**

- **A central component to keep alive.** If a self-hosted orchestrator goes down or is overloaded, every in-flight workflow stops. (A managed, multi-AZ service like Step Functions largely removes the "single point of failure" concern, but you still depend on it.)
- **Risk of a "smart orchestrator, dumb services" design**, where business logic drifts into the orchestrator. Keep the orchestrator to sequencing; keep business rules in the services.

## AWS Step Functions: a managed orchestrator

**AWS Step Functions** is a serverless service for running **state machines** (called **workflows**). You describe the steps and transitions; AWS runs each execution, stores its state durably, retries failures as you specify, and records a full, visual history. It's exactly the orchestrator above, without the table, the poller or the crash-recovery code.

### Core concepts

- A **state machine** is defined in the **Amazon States Language (ASL)**, a JSON document. (You'll usually generate it with CDK, or draw it in **Workflow Studio** in the console.)
- An **execution** is one run of the state machine with a JSON input. Each saga instance is one execution.
- **States** are the nodes:

| State type | What it does |
|---|---|
| `Task` | Does work: invoke a Lambda, call any AWS API through an SDK integration (e.g. DynamoDB `PutItem`, SQS `SendMessage`), run an ECS task, call an HTTPS endpoint |
| `Choice` | Branches on the data ("if `$.amountCents` > 20000 go to ManualReview") |
| `Parallel` | Runs branches concurrently and waits for all |
| `Map` | Runs the same steps for each item of an array (the **Distributed Map** mode fans out to thousands of child executions, e.g. over objects in S3) |
| `Wait` | Pauses for a duration or until a timestamp, without paying for compute |
| `Pass` | Passes or reshapes data; handy for stubs |
| `Succeed` / `Fail` | End the execution |

- **Data flow.** Each state receives JSON input and produces JSON output. With the classic **JSONPath** query language, fields like `InputPath`, `Parameters`, `ResultSelector`, `ResultPath` and `OutputPath` shape that data. Since late 2024 you can instead set `"QueryLanguage": "JSONata"` and use `Arguments`/`Output` with JSONata expressions, plus **variables** (`Assign`) to share data between states. The lab uses JSONPath because CDK's examples and most existing workflows do.
- **Error handling** is declarative. Any `Task` (and `Parallel`/`Map`) can have:
  - `Retry`: a list of rules. Each has `ErrorEquals` (error names), `IntervalSeconds`, `MaxAttempts`, `BackoffRate` (exponential backoff multiplier), and optionally `MaxDelaySeconds` and `JitterStrategy: "FULL"` (randomised backoff; see [Resilience Patterns](14-resilience-patterns.md)).
  - `Catch`: when retries are exhausted, go to another state (e.g. the compensation) with the error info placed at `ResultPath`.
  - Error names: Lambda exceptions surface by their class name (a Python `class CardDeclined(Exception)` becomes `"CardDeclined"`); built-ins include `States.ALL` (anything), `States.Timeout`, `States.TaskFailed`, `States.Permissions`.

A saga step in raw ASL:

```json
"ChargeCard": {
  "Type": "Task",
  "Resource": "arn:aws:lambda:us-east-1:123456789012:function:charge-card",
  "ResultPath": null,
  "Retry": [
    {
      "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException", "PaymentProviderUnavailable"],
      "IntervalSeconds": 2,
      "MaxAttempts": 4,
      "BackoffRate": 2.0,
      "JitterStrategy": "FULL"
    }
  ],
  "Catch": [
    { "ErrorEquals": ["States.ALL"], "ResultPath": "$.error", "Next": "ReleaseOvenSlot" }
  ],
  "Next": "ConfirmOrder"
}
```

`"ResultPath": null` means "discard this task's result and pass the input through unchanged", which keeps the saga's data (`orderId`, `pickupDate`…) flowing from step to step.

### Service integration patterns

How a `Task` waits for work matters for sagas:

| Pattern | Resource suffix | Behaviour | Use for |
|---|---|---|---|
| **Request-response** | (none) | Call the API, move on as soon as it returns | Lambda invocations, DynamoDB writes, publishing a message |
| **Run a job** | `.sync` | Start a job and wait until it completes | ECS tasks, Glue jobs, AWS Batch, child state machines |
| **Wait for callback** | `.waitForTaskToken` | Send a **task token** to someone, pause (possibly for days) until they call `SendTaskSuccess`/`SendTaskFailure` with it | Human approval, a participant that replies asynchronously over SQS, a third-party webhook |

The callback pattern is how Step Functions orchestrates services that communicate by messages rather than synchronous calls: the orchestrator sends a command message containing the token to the Kitchen service's SQS queue, and the Kitchen service replies by calling `SendTaskSuccess`.

### Standard vs Express workflows

> **Q&A — Standard or Express workflow?**
>
> | | Standard | Express |
> |---|---|---|
> | Max duration | 1 year | 5 minutes |
> | Execution semantics | **Exactly-once** workflow execution (each state transition happens once) | **At-least-once** (asynchronous) or at-most-once (synchronous) |
> | History | Kept by the service (90 days), visual debugging in console | Sent to CloudWatch Logs if you enable logging |
> | Pricing model | Per **state transition** | Per request + duration × memory |
> | Callback / `.sync` patterns | Supported | Not supported |
> | Throughput | High, but lower start rate | Very high (100,000+ starts/second) |
> | Good for | Sagas, long-running business processes, anything with human steps or non-idempotent actions | High-volume, short, idempotent processing: IoT ingestion, stream transforms, synchronous API backends |
>
> For sagas, choose **Standard**. Exactly-once transitions and durable history are precisely what you want when one of the steps moves money. You can also nest them: a Standard saga can call an Express workflow for a high-volume sub-task.

### Starting executions, limits, pricing

Executions can be started by: the SDK/CLI (`StartExecution`); an **API Gateway** REST/HTTP API integration (a common way to expose a workflow as an API); an **EventBridge** rule or **EventBridge Pipes** (the lab does this); **EventBridge Scheduler** (on a schedule); or another state machine.

`StartExecution` takes an optional execution `name`, unique per state machine for 90 days. For Standard workflows, starting again with the same name and same input *while the first is still running* simply returns the existing execution; once it has finished, or if the input differs, the call fails with `ExecutionAlreadyExists`. Either way no second saga starts, so using the order ID as the execution name is a cheap way to stop duplicate events from starting duplicate sagas.

Limits worth knowing (at the time of writing; see the [quotas page](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html)): payload between states max 256 KiB (store big data in S3 and pass the key); a Standard execution's history is capped at 25,000 events (use child workflows or Distributed Map for big loops). Standard workflows are priced per state transition (in `us-east-1`, about $0.025 per 1,000 transitions, with a monthly free allowance); Express per request plus GB-seconds. See [pricing](https://aws.amazon.com/step-functions/pricing/).

Failed Standard executions can be **redriven** (`RedriveExecution`) from the failed state after you fix the cause, without re-running the steps that already succeeded. That's a lifesaver when a saga failed halfway through *compensation* because of a bug.

> **Q&A — Is Step Functions "a saga"?**
>
> No. Step Functions is a general workflow engine; a saga is a *pattern* you can implement with it. Step Functions gives you the durable state, retries and history. You still have to write the compensating steps, make every step idempotent (Lambda can be invoked more than once on retry), and handle the lack of isolation in your data model. A workflow with no `Catch`-to-compensation paths is just a pipeline, not a saga.

## Saga choreography

A **choreographed** saga has no central coordinator. Each service listens for events, does its local transaction, and publishes an event saying what happened. The saga emerges from the subscriptions, like dancers reacting to one another rather than following a conductor.

The Crumb & Co. order, choreographed:

1. Order service creates the order (`PENDING`) and publishes **`OrderCreated`** (reliably, with an outbox).
2. Kitchen service subscribes to `OrderCreated`, reserves a slot, and publishes **`OvenSlotReserved`** (or **`OvenSlotUnavailable`**).
3. Payment service subscribes to `OvenSlotReserved`, charges the card, and publishes **`PaymentCaptured`** or **`PaymentFailed`**.
4. On `PaymentFailed`: Kitchen service releases the slot and publishes **`OvenSlotReleased`**; Order service marks the order `REJECTED`.
5. On `PaymentCaptured`: Order service marks the order `CONFIRMED`; Notification service emails the customer.

```mermaid
flowchart LR
    O[Order svc] -- OrderCreated --> BUS{{EventBridge bus}}
    BUS -- OrderCreated --> K[Kitchen svc]
    K -- OvenSlotReserved --> BUS
    BUS -- OvenSlotReserved --> P[Payment svc]
    P -- "PaymentCaptured / PaymentFailed" --> BUS
    BUS -- PaymentFailed --> K
    BUS -- "PaymentCaptured / PaymentFailed" --> O
    BUS -- PaymentCaptured --> N[Notification svc]
```

The result is a publish/subscribe network between the services. On AWS you can wire it with SNS topics (one per event type, with SQS queues subscribed; see [Messaging and Events](13-messaging-and-events.md)), but **Amazon EventBridge** is usually the better fit because it routes on event *content*:

1. Create an **event bus** (or use the account's `default` bus).
2. Add **rules** to the bus. A rule has an **event pattern** (a JSON filter over the event, e.g. `{"source": ["crumbco.orders"], "detail-type": ["OrderCreated"]}`) and up to five **targets** (Lambda, SQS, Step Functions, another bus, API destinations…). Each rule is one route from producers to a consumer.
3. Add code in the services to publish (`PutEvents`) and handle events.

The publisher (Order service):

```python
import json, os
import boto3

events_client = boto3.client("events")
EVENT_BUS_NAME = os.environ["EVENT_BUS_NAME"]

def lambda_handler(event, context):
    order_payload = {
        "orderId": "ORD-9988",
        "cake": "lemon drizzle",
        "pickupDate": "2026-12-24",
        "amountCents": 4500,
        "customerId": "CUST-101",
    }
    response = events_client.put_events(
        Entries=[{
            "EventBusName": EVENT_BUS_NAME,
            "Source": "crumbco.orders",          # your own namespace; must not start with "aws."
            "DetailType": "OrderCreated",        # the event name rules match on
            "Detail": json.dumps(order_payload), # must be a JSON *string*
        }]
    )
    # PutEvents can partially fail without raising: always check this.
    if response["FailedEntryCount"]:
        raise RuntimeError(response["Entries"])
```

A subscriber (Kitchen service), whose Lambda is the target of a rule matching `OrderCreated`:

```python
def lambda_handler(event, context):
    # EventBridge wraps your payload: metadata at the top, your data in event["detail"]
    detail = event["detail"]
    order_id = detail["orderId"]
    print(f"Reserving an oven slot on {detail['pickupDate']} for order {order_id}")
    # ... conditional write keyed by order_id so a redelivered event is a no-op ...
```

The rule, in CDK:

```typescript
new events.Rule(this, 'KitchenOnOrderCreated', {
  eventBus: bus,
  eventPattern: { source: ['crumbco.orders'], detailType: ['OrderCreated'] },
  targets: [new targets.LambdaFunction(reserveSlotFn, { deadLetterQueue: kitchenDlq, retryAttempts: 10 })],
});
```

EventBridge delivers to targets **at least once** and retries failed deliveries (by default for up to 24 hours and 185 attempts), after which events go to the target's dead-letter queue if you configured one. So, again, every handler must be idempotent. EventBridge also offers **archive and replay** (re-send past events to a bus, handy for rebuilding a consumer) and a **schema registry**.

> **Q&A — EventBridge or SNS for choreography?**
>
> **SNS** is a fast fan-out pipe: publishers send to a *topic*, every subscriber gets a copy, and filtering is by subscription filter policies. You typically end up with one topic per event type. **EventBridge** is an event *router*: one bus, many rules that match on any field of the event, with built-in targets for most AWS services, archive/replay, schema discovery and cross-account buses. For a choreographed saga with many event types and consumers, EventBridge keeps the wiring in readable rules. SNS wins on raw throughput and latency and for SMS/email/mobile push. Both deliver at least once.

### Pros and cons of choreography

**Pros**

- **Loose coupling.** The Order service doesn't know the Payment service exists; it just announces facts. New consumers (an analytics service, a loyalty-points service) subscribe without changing anyone.
- **No central component** to scale or keep alive.
- **Simple sagas are simple.** Two or three participants with obvious reactions need almost no extra infrastructure.

**Cons**

- **The flow is implicit.** There's no single place that says "an order goes create → reserve → charge → confirm". To understand it you read every service's subscriptions. "Where is order 102?" needs distributed tracing or a correlation ID searched across logs (see [Observability](16-observability.md)).
- **Cyclic dependencies.** Kitchen listens to Payment's events and Payment listens to Kitchen's; services become entangled through events.
- **Changing the flow** (insert a fraud check before payment) means changing several services in a coordinated way.
- **Testing** the whole saga needs all participants.

In traditional monolithic applications, this kind of many-to-many communication mesh between components is considered an anti-pattern. Object-oriented design solves it with the **Mediator** pattern: components talk to a mediator rather than to each other, which is exactly what saga orchestration is at service scale.

> **Q&A — Orchestration or choreography?**
>
> | | Orchestration | Choreography |
> |---|---|---|
> | Where the flow lives | One state machine | Spread across services' subscriptions |
> | Visibility | "Where is order X?" is one lookup | Needs tracing/correlation across services |
> | Coupling | Participants coupled to the orchestrator's commands | Participants coupled to each other's event schemas |
> | Adding a step | Change the orchestrator | Change several services |
> | Central dependency | Yes (managed if Step Functions) | No |
> | Network hops | Command + reply per step | One event per step (through the bus) |
> | Best for | Complex sagas, many steps, branching, timeouts, human approvals, money | Simple sagas with 2–4 participants, broadcasting facts many teams consume |
>
> Many cloud teams lean towards choreography to avoid a central component and extra hops. In practice the AWS-managed orchestrator removes most of the availability argument, and the visibility of orchestration becomes decisive as soon as a saga has more than a few steps or touches money. Richardson recommends orchestration for all but the simplest sagas. A common hybrid: **choreography between bounded contexts** (Orders announces `OrderPlaced` on EventBridge) and **orchestration within a business process** (an EventBridge rule starts a Step Functions saga). That's what the lab builds.

## Hands-on lab: an orchestrated cake-order saga fed by a transactional outbox

You'll build Crumb & Co.'s order flow:

```
 place_order ──TransactWriteItems──► DynamoDB: ORDER#id (PENDING) + OUTBOX#id
                                        │
                                  DynamoDB Stream (filtered to OUTBOX# inserts)
                                        ▼
                                  relay Lambda ──PutEvents──► EventBridge default bus
                                                                   │ rule: OrderPlaced
                                                                   ▼
                       Step Functions saga: ReserveOvenSlot → ChargeCard (pivot) → ConfirmOrder
                                                │ catch            │ catch
                                                ▼                  ▼
                                            RejectOrder ◄── ReleaseOvenSlot
```

Everything is in one CDK app. All the data lives in a single DynamoDB table with a string partition key `pk`, using prefixes: `ORDER#…`, `SLOTS#<day>`, `PAYMENT#…`, `OUTBOX#…`.

> **Cost note.** Everything here is serverless and pay-per-use. A few dozen executions cost well under one US cent: Step Functions Standard is billed per state transition (each saga run here is roughly 10 transitions), Lambda and DynamoDB on-demand charges are fractions of a cent, and EventBridge custom events cost about $1 per million. At the time of writing new accounts also get free-tier allowances for these services. Do the clean-up step anyway.

**Prerequisites:** an AWS account, AWS CLI v2 configured, Node.js 20+, and the CDK CLI. Your account/region must be bootstrapped (`cdk bootstrap`); see [Infrastructure as Code](08-infrastructure-as-code.md). Region: `us-east-1`.

### Step 1: Create the project

```bash
mkdir cake-saga && cd cake-saga
cdk init app --language typescript
mkdir lambda
```

### Step 2: Write the saga participants (Python)

Each step is idempotent: running it twice with the same input has the same effect as once, because Step Functions and EventBridge may retry.

`lambda/saga.py`:

```python
import os
import boto3
from botocore.exceptions import ClientError

table = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])
OVEN_CAPACITY = 3   # cakes per day; tiny so you can hit the limit in the lab


class OvenFull(Exception):
    pass


class CardDeclined(Exception):
    pass


def _conditional_failed(e: ClientError) -> bool:
    return e.response["Error"]["Code"] == "ConditionalCheckFailedException"


# ---------- T2: reserve an oven slot (compensatable) ----------
def reserve_slot(event, context):
    order_id, day = event["orderId"], event["pickupDate"]
    key = {"pk": f"SLOTS#{day}"}
    try:
        table.update_item(
            Key=key,
            UpdateExpression="ADD reserved :one, orderIds :ids",
            ConditionExpression=(
                "(attribute_not_exists(reserved) OR reserved < :cap) "
                "AND NOT contains(orderIds, :oid)"
            ),
            ExpressionAttributeValues={
                ":one": 1, ":ids": {order_id}, ":cap": OVEN_CAPACITY, ":oid": order_id,
            },
        )
        return {"status": "reserved"}
    except ClientError as e:
        if not _conditional_failed(e):
            raise
    # The condition failed: either we already reserved (a retry) or the day is full.
    item = table.get_item(Key=key, ConsistentRead=True).get("Item", {})
    if order_id in item.get("orderIds", set()):
        return {"status": "already-reserved"}
    raise OvenFull(f"No oven slots left on {day}")


# ---------- C2: release the slot (compensation; must always eventually succeed) ----------
def release_slot(event, context):
    order_id, day = event["orderId"], event["pickupDate"]
    try:
        table.update_item(
            Key={"pk": f"SLOTS#{day}"},
            UpdateExpression="ADD reserved :minus DELETE orderIds :ids",
            ConditionExpression="contains(orderIds, :oid)",
            ExpressionAttributeValues={":minus": -1, ":ids": {order_id}, ":oid": order_id},
        )
        return {"status": "released"}
    except ClientError as e:
        if _conditional_failed(e):
            return {"status": "nothing-to-release"}   # already released: idempotent
        raise


# ---------- T3: charge the card (the pivot) ----------
def charge_card(event, context):
    order_id = event["orderId"]
    if event.get("simulate") == "card_declined":
        raise CardDeclined("The card was declined")
    # A real implementation calls the payment provider with an idempotency key = order_id.
    try:
        table.put_item(
            Item={"pk": f"PAYMENT#{order_id}", "amountCents": event["amountCents"], "state": "CHARGED"},
            ConditionExpression="attribute_not_exists(pk)",
        )
        return {"status": "charged"}
    except ClientError as e:
        if _conditional_failed(e):
            return {"status": "already-charged"}
        raise


# ---------- T4 / C1: set the order's final status ----------
def _set_status(order_id, status, reason=None):
    names = {"#s": "status"}                  # "status" is a DynamoDB reserved word
    values = {":s": status}
    expr = "SET #s = :s"
    if reason:
        expr += ", failureReason = :r"
        values[":r"] = reason
    table.update_item(
        Key={"pk": f"ORDER#{order_id}"},
        UpdateExpression=expr,
        ExpressionAttributeNames=names,
        ExpressionAttributeValues=values,
    )


def confirm_order(event, context):
    _set_status(event["orderId"], "CONFIRMED")
    return {"status": "confirmed"}


def reject_order(event, context):
    error = event.get("error", {})
    _set_status(event["orderId"], "REJECTED", reason=error.get("Error", "unknown"))
    return {"status": "rejected"}
```

Points to notice:

- `reserve_slot` uses a **conditional update** for both capacity and idempotency: it records which orders hold a slot, so a retried call recognises its own earlier reservation instead of booking a second slot.
- `reserve_slot` and `release_slot` use `ADD` (+1 / −1): **commutative updates**, so concurrent sagas can't lose each other's changes.
- The order stays `PENDING` until the saga ends: a **semantic lock**.
- `CardDeclined` is a Python exception class, so Step Functions sees the error name `"CardDeclined"`.

### Step 3: Write the outbox writer and the relay

`lambda/orders.py`:

```python
import json
import os
import uuid
import boto3

TABLE = os.environ["TABLE_NAME"]
ddb = boto3.client("dynamodb")          # low-level client: values carry DynamoDB types
events = boto3.client("events")
table = boto3.resource("dynamodb").Table(TABLE)


def place_order(event, context):
    """The Order service API: save the order AND its event in one transaction."""
    order_id = event.get("orderId") or f"ord-{uuid.uuid4().hex[:8]}"
    detail = {
        "orderId": order_id,
        "pickupDate": event["pickupDate"],
        "amountCents": int(event["amountCents"]),
        "simulate": event.get("simulate", "none"),
    }
    ddb.transact_write_items(TransactItems=[
        {"Put": {
            "TableName": TABLE,
            "Item": {
                "pk": {"S": f"ORDER#{order_id}"},
                "status": {"S": "PENDING"},
                "pickupDate": {"S": detail["pickupDate"]},
                "amountCents": {"N": str(detail["amountCents"])},
            },
            "ConditionExpression": "attribute_not_exists(pk)",   # no double orders
        }},
        {"Put": {
            "TableName": TABLE,
            "Item": {
                "pk": {"S": f"OUTBOX#{order_id}"},
                "eventType": {"S": "OrderPlaced"},
                "payload": {"S": json.dumps(detail)},
            },
        }},
    ])
    return {"orderId": order_id, "status": "PENDING"}


def relay(event, context):
    """Message relay: DynamoDB Stream (OUTBOX# inserts only) -> EventBridge."""
    for record in event["Records"]:
        image = record["dynamodb"]["NewImage"]
        response = events.put_events(Entries=[{
            "Source": "crumbco.orders",
            "DetailType": image["eventType"]["S"],
            "Detail": image["payload"]["S"],
        }])
        if response["FailedEntryCount"]:
            # Raising makes Lambda retry the batch: events already sent are sent again
            # (at-least-once), which is why every consumer is idempotent.
            raise RuntimeError(response["Entries"])
        table.delete_item(Key={"pk": image["pk"]["S"]})   # outbox row done
```

### Step 4: Define the infrastructure

Replace `lib/cake-saga-stack.ts`:

```typescript
import { Stack, StackProps, Duration, RemovalPolicy, CfnOutput } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import { DynamoEventSource } from 'aws-cdk-lib/aws-lambda-event-sources';
import * as sfn from 'aws-cdk-lib/aws-stepfunctions';
import * as tasks from 'aws-cdk-lib/aws-stepfunctions-tasks';
import * as events from 'aws-cdk-lib/aws-events';
import * as targets from 'aws-cdk-lib/aws-events-targets';

export class CakeSagaStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    // One table for everything, with a stream for the outbox relay.
    const table = new dynamodb.Table(this, 'CrumbOrders', {
      partitionKey: { name: 'pk', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
      stream: dynamodb.StreamViewType.NEW_IMAGE,
      removalPolicy: RemovalPolicy.DESTROY,     // lab only: deletes data on destroy
    });

    const fn = (id: string, file: string, handler: string) => {
      const f = new lambda.Function(this, id, {
        runtime: lambda.Runtime.PYTHON_3_12,
        handler: `${file}.${handler}`,
        code: lambda.Code.fromAsset('lambda'),
        timeout: Duration.seconds(10),
        environment: { TABLE_NAME: table.tableName },
      });
      table.grantReadWriteData(f);
      return f;
    };

    // ---- Saga steps ----
    const invoke = (id: string, f: lambda.IFunction) =>
      new tasks.LambdaInvoke(this, id, {
        lambdaFunction: f,
        payloadResponseOnly: true,
        resultPath: sfn.JsonPath.DISCARD,   // pass the saga input through unchanged
      });

    // Forward steps: retry only *transient* errors; business errors go to Catch.
    const transient = {
      errors: ['Lambda.ServiceException', 'Lambda.AWSLambdaException',
               'Lambda.SdkClientException', 'Lambda.TooManyRequestsException'],
      interval: Duration.seconds(2), maxAttempts: 3, backoffRate: 2,
    };
    // Compensations and retriable steps must eventually succeed: retry everything, longer.
    const mustSucceed = {
      errors: [sfn.Errors.ALL], interval: Duration.seconds(2), maxAttempts: 6, backoffRate: 2,
    };

    const rejectOrder = invoke('RejectOrder', fn('RejectFn', 'saga', 'reject_order')).addRetry(mustSucceed);
    rejectOrder.next(new sfn.Fail(this, 'OrderRejected', {
      error: 'OrderRejected', cause: 'Saga compensated',
    }));

    const releaseSlot = invoke('ReleaseOvenSlot', fn('ReleaseFn', 'saga', 'release_slot')).addRetry(mustSucceed);
    releaseSlot.next(rejectOrder);

    const reserveSlot = invoke('ReserveOvenSlot', fn('ReserveFn', 'saga', 'reserve_slot'))
      .addRetry(transient)
      .addCatch(rejectOrder, { resultPath: '$.error' });       // C1 only

    const chargeCard = invoke('ChargeCard', fn('ChargeFn', 'saga', 'charge_card'))
      .addRetry(transient)
      .addCatch(releaseSlot, { resultPath: '$.error' });       // C2 then C1

    const confirmOrder = invoke('ConfirmOrder', fn('ConfirmFn', 'saga', 'confirm_order'))
      .addRetry(mustSucceed);                                   // retriable: after the pivot

    const definition = reserveSlot
      .next(chargeCard)
      .next(confirmOrder)
      .next(new sfn.Succeed(this, 'OrderConfirmed'));

    const saga = new sfn.StateMachine(this, 'CakeOrderSaga', {
      definitionBody: sfn.DefinitionBody.fromChainable(definition),
      stateMachineType: sfn.StateMachineType.STANDARD,
      timeout: Duration.minutes(5),
    });

    // ---- Transactional outbox ----
    const placeOrder = fn('PlaceOrderFn', 'orders', 'place_order');

    const relay = fn('OutboxRelayFn', 'orders', 'relay');
    events.EventBus.grantAllPutEvents(relay);
    relay.addEventSource(new DynamoEventSource(table, {
      startingPosition: lambda.StartingPosition.LATEST,
      batchSize: 10,
      retryAttempts: 5,
      bisectBatchOnError: true,
      filters: [lambda.FilterCriteria.filter({
        eventName: lambda.FilterRule.isEqual('INSERT'),
        dynamodb: { NewImage: { pk: { S: lambda.FilterRule.beginsWith('OUTBOX#') } } },
      })],
    }));

    // ---- Choreography between contexts: OrderPlaced starts the saga ----
    new events.Rule(this, 'StartSagaOnOrderPlaced', {
      eventPattern: { source: ['crumbco.orders'], detailType: ['OrderPlaced'] },
      targets: [new targets.SfnStateMachine(saga, {
        input: events.RuleTargetInput.fromEventPath('$.detail'),
      })],
    });

    new CfnOutput(this, 'TableName', { value: table.tableName });
    new CfnOutput(this, 'StateMachineArn', { value: saga.stateMachineArn });
    new CfnOutput(this, 'PlaceOrderFunction', { value: placeOrder.functionName });
  }
}
```

Check that `bin/cake-saga.ts` instantiates `CakeSagaStack` (the `cdk init` template does, under your project's name), then:

```bash
npx cdk synth > /dev/null   # catches type errors
npx cdk deploy
```

Save the outputs:

```bash
STACK=CakeSagaStack
out() { aws cloudformation describe-stacks --stack-name $STACK \
          --query "Stacks[0].Outputs[?OutputKey=='$1'].OutputValue" --output text; }
TABLE=$(out TableName); SM=$(out StateMachineArn); PLACE=$(out PlaceOrderFunction)
```

### Step 5: Run the happy path directly

Start a saga by hand, using the order ID as the execution name:

```bash
aws stepfunctions start-execution --state-machine-arn "$SM" --name ord-001 \
  --input '{"orderId":"ord-001","pickupDate":"2026-12-24","amountCents":4500}'

aws stepfunctions describe-execution \
  --execution-arn "${SM/:stateMachine:/:execution:}:ord-001" --query status
```

You should see `"SUCCEEDED"`. Open **Step Functions → State machines → CakeOrderSaga → ord-001** in the console: the graph shows the path taken, and each state's input, output and timing is one click away. That is the "where is order 101?" visibility of orchestration.

Check the data:

```bash
aws dynamodb get-item --table-name "$TABLE" --key '{"pk":{"S":"ORDER#ord-001"}}'
aws dynamodb get-item --table-name "$TABLE" --key '{"pk":{"S":"SLOTS#2026-12-24"}}'
```

Order `CONFIRMED`; the slot item shows `reserved: 1` and `orderIds: ["ord-001"]`.

Now run the *same* `start-execution` command again. Because `ord-001` has already finished, Step Functions refuses with `ExecutionAlreadyExists` instead of starting a second saga (had it still been running, you'd have got the existing execution back). Execution names give you deduplication.

### Step 6: Watch a compensation

```bash
aws stepfunctions start-execution --state-machine-arn "$SM" --name ord-002 \
  --input '{"orderId":"ord-002","pickupDate":"2026-12-24","amountCents":5200,"simulate":"card_declined"}'
```

In the console the execution goes `ReserveOvenSlot → ChargeCard ✗ → ReleaseOvenSlot → RejectOrder → OrderRejected`. Expand the **ChargeCard** event: the error is `CardDeclined`. The order item now has `status: REJECTED, failureReason: CardDeclined`, and the slot counter is back where it was. (Execution status is `FAILED` because the saga ends in a `Fail` state; that's deliberate, so failed orders show up in metrics and alarms.)

Fill the oven to see the *other* compensation path. Run `ord-003`, `ord-004` and `ord-005` for the same day without `simulate`: two succeed (capacity 3, one already used), and the third fails at `ReserveOvenSlot` with `OvenFull` and goes straight to `RejectOrder`, since there's nothing to release.

### Step 7: Go through the outbox

Now place an order the way a real client would, through the Order service:

```bash
aws lambda invoke --function-name "$PLACE" --cli-binary-format raw-in-base64-out \
  --payload '{"orderId":"ord-100","pickupDate":"2026-12-23","amountCents":3900}' /dev/stdout
```

The function returns immediately with `PENDING`. Within a second or two:

1. The stream delivers the `OUTBOX#ord-100` insert to the relay (the `ORDER#` insert is filtered out before your function is invoked, so you don't pay for it).
2. The relay publishes `OrderPlaced` to the default event bus and deletes the outbox row.
3. The rule starts a saga execution (with an auto-generated name).

```bash
aws stepfunctions list-executions --state-machine-arn "$SM" --max-results 3 \
  --query 'executions[].{name:name,status:status}'
aws dynamodb get-item --table-name "$TABLE" --key '{"pk":{"S":"ORDER#ord-100"}}' \
  --query 'Item.status'
```

The order flips from `PENDING` to `CONFIRMED`. Try it with `"simulate":"card_declined"` and a new order ID and watch it become `REJECTED`.

**Experiment: prove the outbox's guarantee.** Simulate a relay outage by pausing its stream trigger, place an order, then resume:

```bash
RELAY=$(aws lambda list-functions --query "Functions[?contains(FunctionName,'OutboxRelay')].FunctionName" --output text)
ESM=$(aws lambda list-event-source-mappings --function-name "$RELAY" --query 'EventSourceMappings[0].UUID' --output text)

aws lambda update-event-source-mapping --uuid "$ESM" --no-enabled
aws lambda invoke --function-name "$PLACE" --cli-binary-format raw-in-base64-out \
  --payload '{"orderId":"ord-200","pickupDate":"2026-12-22","amountCents":3100}' /dev/stdout
# wait a minute: the order is PENDING, no saga has started
aws lambda update-event-source-mapping --uuid "$ESM" --enabled
```

(Enabling or disabling a mapping can take a few seconds to take effect.) The order was saved as `PENDING` the whole time, the outbox record waited in the stream (which keeps records for 24 hours), and the saga runs as soon as the relay resumes from its checkpoint. With a dual write, that event would have been lost.

**Experiment: at-least-once.** Because the EventBridge rule doesn't set an execution name, a duplicate `OrderPlaced` would start a second execution for the same order. Both would succeed without double-booking, because every step is idempotent (the second `reserve_slot` returns `already-reserved`, the second `charge_card` returns `already-charged`). For a stricter guarantee, the relay could call `StartExecution` itself with `name=orderId`.

### Step 8: Clean up

```bash
npx cdk destroy
```

This deletes the state machine, functions, rule and table (because of `RemovalPolicy.DESTROY`). CloudWatch log groups created automatically by Lambda (`/aws/lambda/CakeSagaStack-…`) are *not* part of the stack. Delete them in **CloudWatch → Log groups** or with `aws logs delete-log-group --log-group-name <name>`. Then check **Step Functions** and **DynamoDB** in the console to confirm nothing is left.

## Production practice

### Designing sagas that survive reality

- **Every step and every compensation must be idempotent.** Step Functions retries, Lambda retries async invocations, EventBridge and Streams redeliver. Key everything on the order/saga ID. Pass the ID as the idempotency key to external APIs (payment providers support this precisely for this reason).
- **Compensations must not fail permanently.** Give them generous retries, and alarm when a compensation exhausts them: that's a human-intervention case (a slot that's reserved forever, a charge without a cake). Use redrive after fixing the cause.
- **Order steps by reversibility.** Compensatable first, pivot, then retriable. Never send the "your cake is confirmed!" email before the charge.
- **Make in-flight state visible to users and other services.** `PENDING` is a semantic lock; show "processing payment…" instead of pretending the order is done.
- **Timeouts are failures too.** A participant that never replies must eventually trigger compensation: set `TimeoutSeconds` (and `HeartbeatSeconds` for callback tasks) on every Task, and a timeout on the whole state machine.
- **Version your events and commands.** Add fields; don't rename or remove. Consumers ignore unknown fields.
- **Correlate.** Put the order ID in every event, command and log line so you can trace one saga across services. Enable X-Ray tracing on the state machine (`tracingEnabled: true` in CDK) to get an end-to-end trace; see [Observability](16-observability.md).

### Observability for sagas

Step Functions publishes CloudWatch metrics per state machine (`ExecutionsStarted`, `ExecutionsSucceeded`, `ExecutionsFailed`, `ExecutionsTimedOut`, `ExecutionTime`). Useful alarms: failed executions above normal, and specifically any execution that failed inside a compensation state. For the outbox: the relay's `IteratorAge` metric (how far behind the stream it is) and errors; for EventBridge rules, `FailedInvocations`; for choreographed sagas, DLQ depth on every consumer. A "stuck sagas" check is also worth having: orders `PENDING` for longer than the saga's timeout.

### Security

- Each participant's IAM role should only reach its own data. In the lab one table is shared for simplicity; in production each service owns its table, and the orchestrator's role can invoke only the participant functions (CDK's `LambdaInvoke` grants exactly that).
- Don't put card numbers or personal data in saga inputs: they're stored in execution history and logs. Pass IDs and tokens.
- If events cross accounts (common when each team has its own AWS account), use EventBridge cross-account bus policies, not shared credentials. See [IAM](02-iam.md).

### Cost

Standard workflows are billed per transition, so a saga that polls in a loop (Wait → check → Choice → Wait…) can cost far more than the work itself. Prefer the callback pattern, or an Express child workflow for high-volume inner loops. DynamoDB transactional writes cost twice a normal write; Streams reads by Lambda are free. EventBridge charges per published event (custom events about $1 per million at the time of writing).

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Publishing an event right after a DB write ("dual write") | Lost or phantom events on crashes | Outbox, CDC (DynamoDB Streams) or event sourcing |
| Non-idempotent consumers | Double charges, double bookings on redelivery | Idempotency keys, conditional writes |
| `Retry` on `States.ALL` for forward steps | Business errors like "card declined" retried pointlessly, delaying compensation | Retry only transient errors; Catch business errors |
| Sending irreversible side effects before the pivot | Customers get confirmations for cancelled orders | Order steps: compensatable → pivot → retriable |
| Treating a choreographed saga as "no infrastructure" | Nobody can answer "where is order X?" | Correlation IDs, tracing, or move the flow to an orchestrator |
| Large payloads in events or state | 256 KiB limits hit; personal data stored in history | Pass references (S3 keys, IDs) |
| No alarm on compensation failure | Silent inconsistency | Alarm + runbook + redrive |

## How this connects to the rest of AWS

- **[Messaging and Events](13-messaging-and-events.md)**: SQS, SNS and EventBridge are the transport for outbox relays and choreographed sagas.
- **[Resilience Patterns](14-resilience-patterns.md)**: retries with backoff and jitter, idempotency and circuit breakers are what make each saga step safe to repeat.
- **[NoSQL and DynamoDB](10-nosql-dynamodb.md)**: transactions, conditional writes and Streams are the building blocks of the outbox and of DynamoDB event stores.
- **[Distributed Data](11-distributed-data.md)**: sagas trade isolation for availability, the same trade-off CAP and PACELC describe; CQRS read models are eventually consistent replicas.
- **[Observability](16-observability.md)**: tracing a saga across services and alarming on stuck or failed sagas.
- **[Capstone](21-capstone-well-architected.md)**: the full Crumb & Co. system uses this outbox + orchestrated saga for ordering.

## References

- AWS Prescriptive Guidance, cloud design patterns: [Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html), [Saga pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html), [Event sourcing](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/event-sourcing.html), [introduction and full list](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/introduction.html)
- AWS Step Functions Developer Guide: [What is Step Functions?](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html), [Choosing workflow type (Standard vs Express)](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html), [Handling errors (Retry/Catch)](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html), [Service integration patterns](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html), [Service quotas](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html), [Pricing](https://aws.amazon.com/step-functions/pricing/)
- [Amazon States Language specification](https://states-language.net/spec.html)
- Amazon DynamoDB: [Change data capture with DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html), [Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)
- AWS Lambda: [Event filtering](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventfiltering.html), [Using Lambda with DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html)
- Amazon EventBridge: [Event buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html), [Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html), [PutEvents](https://docs.aws.amazon.com/eventbridge/latest/APIReference/API_PutEvents.html)
- Microsoft Azure Architecture Center, [Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) (Saga, Event Sourcing, CQRS, Compensating Transaction): good vendor-neutral descriptions.
- Chris Richardson, *Microservices Patterns* (Manning, 2018): ch. 3 (interprocess communication, transactional outbox, polling publisher, transaction log tailing, idempotent consumers), ch. 4 (sagas, orchestration vs choreography, compensatable/pivot/retriable transactions, lack of isolation and countermeasures), ch. 6 (event sourcing, snapshots, event store, CQRS link).
- Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017): ch. 7 (transactions, ACID, isolation), ch. 9 (atomic commit and two-phase commit, in-doubt transactions, XA), ch. 11 (change data capture, event sourcing, state as a derivation of the log).
- Hector Garcia-Molina and Kenneth Salem, "Sagas", *ACM SIGMOD* 1987: the original paper.
