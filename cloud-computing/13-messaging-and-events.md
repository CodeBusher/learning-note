# Messaging and Events on AWS: SQS, SNS, EventBridge and Kinesis from Zero

This post is for engineers who can write code but have never connected cloud services with messages. We start from a plain question (how should two pieces of a system talk to each other?) and build up to the four AWS services that answer it: **SQS** (queues), **SNS** (pub/sub topics), **EventBridge** (an event router) and **Kinesis Data Streams** (a replayable log). By the end you'll know what each one guarantees, how they work under the hood, how to wire them to Lambda without losing or double-processing work, and how to pick the right one. You'll also build a small fan-out system with AWS CDK.

## TL;DR

- **Synchronous** calls make the caller wait for the callee to be *up*, *not busy* and *finished*. **Asynchronous** messaging puts a durable buffer in between, so the producer moves on and the consumer works at its own pace. That one change gives you reliability, load leveling and decoupling.
- **SQS** is a pull-based queue. Reading a message does **not** remove it: it hides it for the **visibility timeout**, and you must **delete** it after successful processing. Standard queues are **at-least-once** with **best-effort ordering**, so consumers must be **idempotent**. FIFO queues add ordering per message group and a 5-minute deduplication window, at lower throughput.
- Always attach a **dead-letter queue (DLQ)** with a sensible `maxReceiveCount`, alarm on its depth, and **redrive** messages after fixing the bug. Use **long polling** (`WaitTimeSeconds` up to 20) almost everywhere.
- With **Lambda + SQS**, Lambda's **event source mapping** polls, invokes and deletes for you. Set the queue's visibility timeout to at least 6× the function timeout and use **partial batch responses** (`ReportBatchItemFailures`).
- **SNS** is push-based **pub/sub**: one publish, many subscribers, no backlog you can read later. **SNS → SQS fan-out** combines broadcast with durable buffering, and is the default pattern for "many teams react to one event".
- **EventBridge** is an event bus with **content-based routing rules**, schemas, archive/replay and SaaS/AWS-service sources: choose it when routing logic and many event types matter more than raw throughput. **Kinesis** is a **stream** (ordered, retained, replayable log, many independent readers): choose it for high-volume ordered data that several consumers read at their own position.

---

## The problem: services that wait on each other

Meet **Crumb & Co.**, a bakery that takes custom cake orders online. Customers upload a photo of the cake they want, and bakers see a list of orders. Business is growing, and placing an order now has to do four things:

1. create a **kitchen ticket** so a baker schedules the cake,
2. send the customer a **confirmation email**,
3. award **loyalty points**,
4. record the order for **sales analytics**.

The first version does this the obvious way. The `place-order` function calls four other services, one after the other, over HTTP, and waits for each to answer:

```
customer ──► place-order ──HTTP──► kitchen      (wait)
                          ──HTTP──► email        (wait)
                          ──HTTP──► loyalty      (wait)
                          ──HTTP──► analytics    (wait)
             ◄── "order placed" (only after all four answered)
```

This is **synchronous communication**: the caller sends a request and **blocks** until a response comes back. It's how a function call works inside one program, and it is the right model when the caller genuinely needs the answer to continue ("is this card valid?"). But across the network it causes three kinds of coupling:

| Coupling | What goes wrong at Crumb & Co. |
|---|---|
| **Time** (waiting for completion) | The analytics service takes 2 seconds. The customer stares at a spinner for 2 seconds for something they don't care about, and `place-order` — a Lambda function billed per millisecond — is paid to sit idle. |
| **Availability** (waiting for the callee to be up) | If each of the four services is up 99.9% of the time, the chance all four are up at once is 0.999⁴ ≈ 99.6%. The email provider's outage now blocks cake orders. |
| **Capacity** (waiting for the callee to be free) | During the holiday rush 3,000 orders arrive in a minute. Each downstream Lambda function can only run so many copies at once (an account starts with a **concurrency** quota of 1,000 simultaneous executions per Region, shared by all functions). When that's exhausted, calls are **throttled** — rejected with an error — and the order fails. |

Look at what `place-order` actually needs: it needs to know the order was **recorded** and that the other work **will happen**. It doesn't need to know *when*. That's the definition of work that can be **asynchronous**: the caller hands the work off and continues immediately, and someone else does it later.

> **Q&A — Is "asynchronous messaging" the same as `async`/`await` in my code?**
>
> No, though they share the idea of "don't block while waiting". `async`/`await` (in Python, JavaScript, C#) is about one process not wasting a thread while *it* waits for I/O; the caller still gets the result back and the callee still has to be up right now. **Asynchronous messaging** is an architectural choice between *services*: the producer writes a message to a durable intermediary and doesn't wait for the consumer at all — the consumer might be down, busy, or not even deployed yet. One is a programming-language feature; the other changes your system's failure modes.

### Asynchronous needs somewhere to put the work

In a synchronous call the request travels directly from caller to callee. For asynchronous communication the work has to *sit somewhere* between "producer finished writing it" and "consumer started reading it". You could use storage you already know: `place-order` could write a row to a DynamoDB table called `pending-work`, and each downstream service could scan it every few seconds.

People do build this, and it hurts, because general-purpose storage isn't designed to be a mailbox:

- **Lifetime mismatch.** S3 and DynamoDB are built for data that lives for months. Work items live for milliseconds to minutes; you pay for and manage their deletion yourself.
- **No "claim" operation.** If three copies of the kitchen service scan the table, all three see the same row. You need to invent locking so only one baker gets each ticket, and handle a worker that crashes while holding the lock.
- **Polling cost.** Scanning an empty table every second costs money and adds latency.
- **No failure handling.** What happens to a row that makes the consumer crash every time? You need retry counters, a quarantine area, alarms…

All of that machinery already exists as a category of software: a **message broker** (or **messaging service**), a system whose only job is to hold messages temporarily and hand them out safely. Message queues predate the cloud by decades (IBM MQ dates from 1993; RabbitMQ, ActiveMQ and Kafka are well-known open-source ones). On AWS the native services are **SQS**, **SNS**, **EventBridge** and **Kinesis**, and Amazon MQ runs ActiveMQ/RabbitMQ for you if you need those exact protocols.

Lambda itself has one more asynchronous trick worth knowing. When you call a function with `InvocationType="Event"` (or when S3, SNS or EventBridge invokes it), Lambda puts the request on an **internal queue** it manages, returns `202 Accepted` immediately, and runs your function later. That's handy, but you can't see, size, inspect or replay that internal queue. The rest of this post is about the services where *you* own the queue.

```python
import boto3, json
lam = boto3.client("lambda")
# Fire-and-forget: returns as soon as Lambda has queued the event.
lam.invoke(FunctionName="send-confirmation-email",
           InvocationType="Event",
           Payload=json.dumps({"orderId": "1001"}).encode())
```

## Vocabulary: messages, queues, topics, streams and buses

A few terms, used precisely from here on:

- A **message** is a self-contained piece of data sent from one component to another: usually a small JSON document plus metadata (an ID, timestamps, optional **attributes**, which are key/value headers).
- A **producer** (or **publisher**, **sender**) writes messages. A **consumer** (or **subscriber**, **receiver**) reads and acts on them.
- A **broker** sits in the middle and stores or routes the messages.

Brokers come in four shapes, and AWS has one service for each:

| Shape | Mental model | Who gets a message | After it's processed | AWS |
|---|---|---|---|---|
| **Queue** (point-to-point) | A ticket rail in a kitchen | **One** consumer out of a pool | Deleted | **SQS** |
| **Topic** (publish/subscribe) | A group text message | **Every** subscriber gets a copy | Nothing is kept to re-read | **SNS** |
| **Event bus** (router) | A mail-sorting room | Every **rule** whose pattern matches | Nothing kept (unless archived) | **EventBridge** |
| **Stream** (log) | A ledger anyone can read from any page | Every consumer reads everything, at its own position | Kept until retention expires | **Kinesis Data Streams**, Amazon MSK (Kafka) |

> **Q&A — Message, event or command?**
>
> All three travel as "messages"; the difference is intent, and it changes how you design them.
>
> | | Meaning | Tense | Who knows the receiver? | Example |
> |---|---|---|---|---|
> | **Command** | "Please do this" | Imperative | Sender targets one specific handler | `BakeCake{orderId: 1001}` |
> | **Event** | "This happened" | Past | Sender doesn't know or care who listens | `OrderPlaced{orderId: 1001}` |
> | **Document/query result** | "Here's some data" | — | Usually a reply | `Order{...}` |
>
> Commands go naturally on a **queue** owned by the service that will execute them. Events go naturally on a **topic** or **bus**, because new listeners can appear without changing the sender. Mixing them up leads to "events" that are really commands in disguise, which re-couples services.

### Delivery guarantees

Every messaging system makes a promise about how many times a message is delivered:

- **At-most-once**: delivered zero or one times. Fast, but messages can be lost. (Fire-and-forget UDP, or deleting a message *before* processing it.)
- **At-least-once**: never lost, but sometimes delivered **more than once**. This is what SQS standard, SNS, EventBridge and Kinesis give you.
- **Exactly-once**: every message processed precisely once. Across a network, true exactly-once *delivery* is impossible in general — a consumer can always crash after doing the work but before acknowledging it. What systems actually offer is **effectively-once processing**: at-least-once delivery plus deduplication, so the *effect* happens once. SQS FIFO deduplicates within a window; the rest is your job.

The practical consequence, worth tattooing somewhere: **consumers must be idempotent** — processing the same message twice must have the same effect as processing it once. [Post 14](14-resilience-patterns.md) is largely about how.

---

## Amazon SQS from zero

**Amazon SQS (Simple Queue Service)** was one of the first AWS services (2004, before S3). It's a fully managed queue: you don't size servers or disks, you create a queue and call an API. A queue has a URL like `https://sqs.us-east-1.amazonaws.com/123456789012/kitchen-orders` and an ARN like `arn:aws:sqs:us-east-1:123456789012:kitchen-orders`.

### Sending and receiving

Create a queue (console: **SQS → Create queue**, all defaults) and send a message. The body is a string, so structured data is JSON-encoded:

```python
import json
import boto3

sqs = boto3.client("sqs", region_name="us-east-1")
QUEUE_URL = "https://sqs.us-east-1.amazonaws.com/123456789012/kitchen-orders"

order = {"orderId": "1001", "cake": "lemon drizzle", "shop": "Leith"}
resp = sqs.send_message(QueueUrl=QUEUE_URL, MessageBody=json.dumps(order))
print(resp["MessageId"])
```

Now read it back:

```python
resp = sqs.receive_message(QueueUrl=QUEUE_URL)
for message in resp.get("Messages", []):          # key is absent when nothing came back
    order = json.loads(message["Body"])
    print("Baking", order["cake"], "for order", order["orderId"])
```

Two things stand out.

**First, `receive_message` returns a list.** In synchronous communication every request triggers the handler once. Here the consumer runs on its own schedule — in a loop, on a timer, or when a poller wakes it — so by the time it asks, several messages may be waiting. You can ask for up to 10 at a time with `MaxNumberOfMessages=10`, which is also cheaper (one API request, many messages).

**Second, run the receiver again immediately: nothing comes back. Wait 30 seconds and run it again: the same message reappears.** That isn't a bug; it's the most important idea in SQS.

### Visibility timeout: how SQS avoids losing or double-handing work

Reading a message does **not** remove it from the queue. Imagine it did: your consumer reads the order, removes it, then crashes before baking. The order is gone forever. A queue that deletes on read gives you at-most-once delivery.

So SQS splits "take" into two steps:

1. **Receive** hides the message for a period called the **visibility timeout** (default 30 seconds, configurable from 0 seconds to 12 hours). While hidden, no other consumer can receive it. The response includes a **receipt handle**, a token proving you're the current holder.
2. **Delete** with that receipt handle, *after* you've finished processing, removes the message permanently.

```python
resp = sqs.receive_message(QueueUrl=QUEUE_URL, MaxNumberOfMessages=10, WaitTimeSeconds=20)
for message in resp.get("Messages", []):
    process(json.loads(message["Body"]))                     # if this raises, we never delete
    sqs.delete_message(QueueUrl=QUEUE_URL, ReceiptHandle=message["ReceiptHandle"])
```

If the consumer crashes, or simply doesn't delete in time, the visibility timeout expires and the message becomes visible again for another consumer to try. This is the queue's **lease**: you're borrowing the message, not owning it.

Why hide it at all, rather than just leaving it visible until deleted? Because queues are designed for **competing consumers** — several copies of the same worker reading from one queue to share the load. Without hiding, all five kitchen workers would grab the same ticket. With it, the first receiver gets it and the others get different messages.

SQS's documentation describes a message's life in three states:

```mermaid
stateDiagram-v2
    [*] --> Stored: SendMessage
    Stored --> InFlight: ReceiveMessage\n(ApproximateReceiveCount += 1,\nvisibility timer starts)
    InFlight --> Stored: visibility timeout expires\n(or ChangeMessageVisibility to 0)
    InFlight --> [*]: DeleteMessage (success)
    Stored --> [*]: retention period expires
    Stored --> DLQ: receive count would exceed maxReceiveCount
```

- **Stored** (visible): sent and waiting.
- **In flight**: received by a consumer, not yet deleted, invisible. Every time a message enters this state its **`ApproximateReceiveCount`** attribute goes up by one. (Ask for it with `AttributeNames=["ApproximateReceiveCount"]` — or `MessageSystemAttributeNames` in newer SDKs.)
- **Deleted**: gone.

A few operational details:

- **Choosing the timeout.** Measure how long processing takes at the slow end (p99, not average) and set the visibility timeout comfortably above it. Too short and a slow-but-healthy consumer's message reappears and gets processed *twice in parallel*. Too long and a crashed consumer's message waits that long before anyone retries it.
- **Heartbeats.** For work of unpredictable length, receive with a moderate timeout and call `ChangeMessageVisibility` periodically to extend it while you're still working. Setting it to `0` releases the message immediately ("I can't handle this, give it to someone else").
- **The receipt handle is per-receive.** Each receive returns a new one; delete with the latest. If your timeout expired and someone else received the message, your delete may fail or succeed depending on timing — another reason duplicates happen.
- **In-flight limit.** A standard queue allows roughly 120,000 in-flight messages and a FIFO queue 20,000 (at the time of writing). Hitting it usually means consumers receive but never delete.

> **Q&A — Visibility timeout, delivery delay or retention period?**
>
> Three timers on the same queue that beginners mix up:
>
> | Setting | Starts when | Controls | Default / range |
> |---|---|---|---|
> | **Delivery delay** (`DelaySeconds`) | The message is **sent** | How long before it can be received *at all* | 0 s; 0 s–15 min |
> | **Visibility timeout** | The message is **received** | How long it stays hidden from other consumers | 30 s; 0 s–12 h |
> | **Retention period** | The message is **sent** | How long SQS keeps an undeleted message before discarding it | 4 days; 1 min–14 days |
>
> Delay is "not yet"; visibility is "someone's working on it"; retention is "give up and throw it away".

### Why duplicates happen (and why that's a feature)

A standard queue may deliver a message more than once, even if your consumers behave perfectly. Two mechanisms cause it:

1. **The lease expired.** Processing took longer than the visibility timeout, the message reappeared, and a second consumer took it while the first was still working.
2. **Replication.** SQS stores every message redundantly on multiple servers across multiple Availability Zones so it isn't lost when a server dies. A delete has to reach every copy. If a server holding a copy is briefly unreachable during the delete, that copy may later be handed out again.

It's the same trade-off you meet in distributed databases ([post 11](11-distributed-data.md)): you can coordinate every operation through a single leader with a consensus protocol and get stronger guarantees, but you pay in throughput and availability. Standard SQS chooses availability and near-unlimited scale; **FIFO** queues choose stronger guarantees and lower throughput.

Ordering is similar. Standard queues are **best-effort ordering**: messages *usually* come out roughly in the order sent, but a message held on a slower server or one that was retried can come out later than its neighbours.

Most applications live with this happily:

- **Duplicates:** put a unique ID in each message (`orderId`, or a UUID) and have the consumer ignore IDs it's already processed, or make the operation naturally idempotent ("set order 1001 status to BAKING" is safe to repeat; "add 10 loyalty points" is not).
- **Order:** carry a timestamp or version number and have the consumer ignore stale updates.
- **Or don't care:** a function that adds an uploaded photo's size to a running total doesn't care which photo arrived first.

### Short polling vs long polling

Send 10 messages, then call `receive_message` with default settings. You'll often get back 1, 2 or 3 — sometimes zero — even though 10 are waiting. Again, by design.

SQS is a large distributed system; your queue's messages are spread across many servers. A default receive does **short polling**: SQS queries a **weighted random subset** of those servers and returns immediately with whatever they had. That's quick, and over repeated receives every server gets sampled, so nothing is lost. But on a lightly loaded queue many receives come back **empty** — and you pay for every one.

**Long polling** fixes that. Pass `WaitTimeSeconds` (1–20 seconds), or set the queue attribute `ReceiveMessageWaitTimeSeconds` so every receive is long by default. SQS then queries **all** the servers and holds the connection open until at least one message is available or the wait time runs out. It still returns as soon as it has *something*: with a 20-second wait you may get 2 messages after 50 ms, even though 10 are queued.

```python
resp = sqs.receive_message(
    QueueUrl=QUEUE_URL,
    MaxNumberOfMessages=10,     # 1–10
    WaitTimeSeconds=20,         # long poll: fewer empty responses, lower cost
)
```

> **Q&A — Short polling or long polling?**
>
> Long polling, almost always: fewer empty responses (cheaper), and messages are found sooner because every server is checked. AWS's guidance names two exceptions: an application that must have an *immediate* answer to each poll even when it's empty, and a **single thread polling several queues in turn** — it would sit for up to 20 seconds on an empty queue while another queue has work. The fix for the second case is usually one thread per queue rather than short polling. Note that "short" vs "long" is about **one API call**, not how often you call it; a long-polling consumer in a loop typically sees new messages within milliseconds.

### Dead-letter queues: quarantining poison messages

Suppose a buggy website release sends orders without an `orderId`. The consumer does `order["orderId"]`, raises `KeyError`, never deletes, and the message reappears 30 seconds later. Another consumer picks it up and crashes the same way. Forever — or until the retention period (up to 14 days) runs out. A message that can never be processed successfully is called a **poison message** (or poison pill), and it wastes compute, clutters logs, and in FIFO queues can block everything behind it.

You don't want to simply delete it either: maybe the message is fine and the *consumer* has the bug, and either way you want it for debugging.

The answer is to move it aside. A **dead-letter queue (DLQ)** is an ordinary SQS queue that another queue (the **source queue**) is configured to use for messages that keep failing. You configure it on the source queue with a **redrive policy**:

```json
{ "deadLetterTargetArn": "arn:aws:sqs:us-east-1:123456789012:kitchen-orders-dlq",
  "maxReceiveCount": 5 }
```

When a message's receive count would exceed `maxReceiveCount`, SQS moves it to the DLQ instead of handing it out again. There are two ways messages reach a DLQ:

- **Automatically**, via the redrive policy above.
- **Manually**: since a DLQ is just a queue, a consumer that *knows* a message is malformed (schema validation failed) can `send_message` it to the DLQ and delete it from the source straight away, rather than burning five retries.

Once messages are in the DLQ, a human (alerted by an alarm) inspects them:

- If they're **garbage**, purge the DLQ (`PurgeQueue`, or **Purge** in the console).
- If they're **valid** and the consumer had a bug, fix and deploy the consumer, then **redrive** the messages back to the source queue: console **Start DLQ redrive**, or the `StartMessageMoveTask` API (`aws sqs start-message-move-task --source-arn <dlq-arn>` — without a destination it sends each message back to the queue it came from).

Rules and gotchas:

- The DLQ must be the **same type** as the source (FIFO source needs a FIFO DLQ) and in the same account and Region.
- A **redrive allow policy** on the DLQ can restrict which source queues may use it.
- **Retention clock.** For standard queues, a message's expiry is based on its *original* enqueue time, so a message that spent 3 days failing in a 4-day source queue has only 1 day left in the DLQ. Set the DLQ's retention longer than the source's — 14 days is common. (For FIFO queues the enqueue timestamp resets when the message moves to the DLQ.)
- **Choosing `maxReceiveCount`.** Too low (1–2) and a brief downstream blip sends good messages to the DLQ. AWS recommends at least 5 when Lambda is the consumer, because throttles and batch failures also count as receives.
- **A DLQ nobody watches is a black hole.** Put a CloudWatch alarm on its `ApproximateNumberOfMessagesVisible > 0` ([post 16](16-observability.md)).

> **Q&A — Why not just catch the exception and delete the bad message?**
>
> Because you can't always tell, inside the consumer, whether the *message* is bad or the *code* is bad — and if it's the code, every message is about to look "bad". Deleting turns a bug into silent data loss. A DLQ turns it into a visible, recoverable backlog: alarm, fix, redrive, nothing lost. Delete in the consumer only when you're certain a message is meaningless (and log it); otherwise let the DLQ catch it.

### Standard vs FIFO queues

When you create a queue you choose its type, and you can't change it later.

| | **Standard** | **FIFO** (First-In-First-Out) |
|---|---|---|
| Delivery | At-least-once (occasional duplicates) | Exactly-once *processing* within a 5-minute deduplication window |
| Ordering | Best-effort | Strict, **per message group** |
| Throughput | Nearly unlimited | 300 API calls/s per action (3,000 messages/s with batches of 10); **high-throughput mode** raises this to tens of thousands per second (Region-dependent) |
| Name | Anything | Must end in `.fifo` |
| Per-message delay | Yes | No (queue-level only) |
| Price (at the time of writing) | ~$0.40 per million requests | ~$0.50 per million requests |
| Typical use | Almost everything | Ledgers, state machines, commands where order matters |

Two FIFO concepts make the guarantees work:

- **`MessageGroupId`** (required on send) defines the unit of ordering. Messages with the same group ID are delivered strictly in order, and while one is in flight, no other message *from that group* is handed out. Different groups are processed in parallel. For Crumb & Co., using the `orderId` as group ID means "PLACED, PAID, BAKED, COLLECTED" for one order always arrive in sequence, while thousands of different orders proceed concurrently. A single group ID for everything gives you global ordering — and a throughput of one message at a time.
- **`MessageDeduplicationId`**: if two sends carry the same ID within 5 minutes, the second is accepted but not delivered. Supply it yourself, or enable **content-based deduplication** to have SQS use a SHA-256 hash of the body. This makes producer retries safe: if `send_message` timed out and you resend, there's no duplicate.

```python
sqs.send_message(
    QueueUrl="https://sqs.us-east-1.amazonaws.com/123456789012/order-status.fifo",
    MessageBody=json.dumps({"orderId": "1001", "status": "PAID"}),
    MessageGroupId="1001",                        # order of events within one order
    MessageDeduplicationId="1001-PAID",           # retry-safe within 5 minutes
)
```

Note what FIFO does *not* promise: it deduplicates **sends**, but a consumer that crashes after processing and before deleting will still see the message again after the visibility timeout. Idempotent consumers are still required.

> **Q&A — Standard or FIFO?**
>
> Default to **standard**, and make consumers idempotent and tolerant of reordering — you need idempotency anyway, and standard queues scale without thinking. Choose **FIFO** when the *business* breaks on reordering and you can't fix it in the consumer: applying account debits and credits in order, processing commands to a state machine, or keeping "cancel" from being applied before "create". Then pick a `MessageGroupId` with many distinct values so you keep parallelism. Also check integrations: some services can't target FIFO queues (S3 event notifications, for example).

### Other features you'll meet

- **Message attributes**: up to 10 typed key/value headers per message (`String`, `Number`, `Binary`), readable without parsing the body. Useful for routing and SNS filtering.
- **Message size**: the maximum message was 256 KiB for most of SQS's history and was raised to **1 MiB** in 2025. For anything larger, use the **claim-check pattern**: store the payload in S3 and send only its key (the *Amazon SQS Extended Client Library* automates this). Billing counts every 64 KiB chunk as one request, so large messages cost more.
- **Delay queues and message timers**: a queue-level `DelaySeconds` postpones delivery of every new message; standard queues also allow a per-message `DelaySeconds` (max 15 minutes). Good for "check payment status in 5 minutes", not for "retry tomorrow" ([post 14](14-resilience-patterns.md) covers long delays).
- **Batch APIs**: `SendMessageBatch`, `DeleteMessageBatch` and `ChangeMessageVisibilityBatch` take up to 10 entries and cost one request. Check the per-entry results: a batch can partially fail.
- **Encryption**: queues are encrypted at rest by default with SQS-managed keys (**SSE-SQS**). Choose **SSE-KMS** to use your own KMS key for audit and key-policy control ([post 18](18-security-in-depth.md)); producers then need `kms:GenerateDataKey` and consumers `kms:Decrypt`.
- **Access policy**: a **resource-based policy** on the queue (like a bucket policy, see [IAM](02-iam.md)) controls which principals — other accounts, or services like S3 and SNS — may send to it.
- **Purge**: deletes all messages; takes up to 60 seconds and can run once per 60 seconds.

### Pricing

You pay per **request** (any API call; each 64 KiB chunk of payload counts as one), plus data transfer out of the Region. At the time of writing, the first 1 million requests per month are free, then about $0.40 per million for standard and $0.50 per million for FIFO in us-east-1 ([pricing page](https://aws.amazon.com/sqs/pricing/)). An idle queue costs nothing; a consumer short-polling an empty queue once a second costs ~2.6 million requests a month — one more reason for long polling. Batching (10 messages per call) cuts cost by up to 10×.

---

## When the producer isn't your code: S3 events into SQS

The producer doesn't have to be your program. Many AWS services emit **events** — notifications that something happened — and can deliver them to SQS. The classic example: S3 can notify you whenever an object is created. At Crumb & Co., every cake photo upload should be resized into a thumbnail.

To let S3 send to the queue, the queue's access policy must allow it. Without this, configuring the notification fails with the error **"Unable to validate the following destination configurations"** — when you see that from S3, it almost always means a missing permission on the destination.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowS3PhotoBucket",
    "Effect": "Allow",
    "Principal": { "Service": "s3.amazonaws.com" },
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:us-east-1:123456789012:photo-uploads",
    "Condition": {
      "ArnLike":      { "aws:SourceArn": "arn:aws:s3:::crumb-cake-photos" },
      "StringEquals": { "aws:SourceAccount": "123456789012" }
    }
  }]
}
```

The `Condition` matters: without it, *any* bucket in *any* account could send to your queue (the "confused deputy" problem). With S3 → Lambda you'd add a similar resource-based permission to the function.

When you save the notification configuration, S3 immediately sends a message with `"Event": "s3:TestEvent"`. Expect it and ignore it. Real events look like this (trimmed):

```json
{ "Records": [{
    "eventSource": "aws:s3",
    "eventName": "ObjectCreated:Put",
    "eventTime": "2026-11-18T09:12:44.123Z",
    "s3": { "bucket": { "name": "crumb-cake-photos" },
            "object": { "key": "orders/1001/photo.jpg", "size": 482113 } } }] }
```

Two caveats: S3 event notifications can't target **FIFO** queues, and S3 itself delivers notifications at-least-once and not necessarily in order, so even a perfectly ordered queue wouldn't make them ordered.

### Why put a queue between S3 and Lambda?

S3 can invoke a Lambda function directly. Why add a queue?

| Benefit | Without a queue | With S3 → SQS → Lambda |
|---|---|---|
| **Durability and control of retries** | S3 invokes Lambda **asynchronously**: Lambda's internal queue retries a failing function twice, keeps retrying throttles for up to 6 hours, and then **discards** the event unless you configured an on-failure destination. You can't inspect that internal queue. | Undeleted messages stay in *your* queue for up to 14 days, with your own retry count, DLQ, metrics and alarms. |
| **Load leveling** | A burst of 50,000 uploads becomes a burst of 50,000 invocations, fighting for the account's concurrency (and starving other functions). | The queue absorbs the burst; consumers drain it at a rate you choose (e.g., *maximum concurrency* of 20). SQS holds an effectively unlimited number of messages. |
| **Decoupling** | To swap the consumer (a backup worker, a debugging tool, a new team's service) you must reconfigure the bucket. | Anything with permission can read the queue. Point a test script at it; nobody touches S3. |
| **Competing consumers** | One event → one invocation. | Many workers share the queue; the visibility timeout ensures each message goes to one worker at a time. |

> **Q&A — S3 → Lambda directly, or S3 → SQS → Lambda?**
>
> Go direct for low-volume, low-stakes, latency-sensitive work where an occasional dropped event is acceptable — but even then, configure an **on-failure destination** so nothing vanishes silently. Put SQS in between when events must not be lost, when bursts can exceed your concurrency budget, when you want to control the processing rate, or when more than one kind of consumer might read them. In serious production systems the queue is the default. (If several *different* services need the same event, use SNS or EventBridge to fan out — see below.)

### When *not* to use a queue

In a microservice architecture you'll put a queue between most pairs of services that don't need an immediate answer. Skip it when:

- **The caller needs the result to continue.** "Is this discount code valid?" is a synchronous question; answer it with a synchronous call (with a timeout, [post 14](14-resilience-patterns.md)).
- **A human is waiting for the outcome in real time** and the added hop adds nothing. Note that a well-configured SQS consumer (long polling, or Lambda's poller) usually picks up a message within tens of milliseconds, so latency alone is rarely the reason — "the user needs the answer in this HTTP response" is.
- **The volume and stakes are tiny** and the extra moving part costs more attention than it saves.

---

## Lambda + SQS: the event source mapping

Writing a polling loop, scheduling it, deleting messages and scaling workers is boilerplate. Because SQS + Lambda is so common, Lambda has it built in: an **event source mapping (ESM)** is a Lambda-managed poller that reads from a queue (or a stream) and invokes your function with batches.

```
SQS queue ◄── long-poll ── Lambda pollers (managed by AWS) ── invoke(batch) ──► your function
                 ▲                                                                   │
                 └──────────────── DeleteMessage on success ◄────────────────────────┘
```

How it works:

1. Lambda runs pollers that **long-poll** the queue continuously. (It isn't a slow timer: pickup latency is typically sub-second.)
2. When messages arrive, Lambda groups them into a **batch** — up to `BatchSize` messages (1–10,000 for standard queues, max 10 for FIFO), waiting up to `MaximumBatchingWindowInSeconds` (0–300 s) to fill it, and capped at the 6 MB invocation payload.
3. It invokes your function **synchronously** with the batch in `event["Records"]`.
4. If the function **returns successfully**, Lambda deletes every message in the batch. If it **raises**, nothing is deleted, and the messages reappear after the visibility timeout.

That last point is a trap. If your handler catches every exception and returns normally, Lambda deletes messages you *didn't* process. Conversely, if one message out of ten is bad and you raise, all ten are retried — including nine you already processed (duplicates again). The fix is **partial batch responses**: enable `ReportBatchItemFailures` on the mapping and return the IDs of only the failed messages.

```python
import json

def handler(event, context):
    failures = []
    for record in event["Records"]:
        try:
            order = json.loads(record["body"])
            bake(order)                                # your idempotent business logic
        except Exception as exc:
            print(f"failed {record['messageId']}: {exc!r}")
            failures.append({"itemIdentifier": record["messageId"]})
    # Lambda deletes everything *except* these; they become visible again later.
    return {"batchItemFailures": failures}
```

Settings that matter in production:

- **Visibility timeout ≥ 6 × the function timeout.** AWS's recommendation: the poller may hold messages while retrying throttled invocations, and a batch must not reappear while the function is still working on it.
- **`maxReceiveCount` ≥ 5** on the DLQ, so a throttle or two doesn't send good messages to the DLQ.
- **Scaling.** For standard queues Lambda adds pollers and concurrent invocations as the backlog grows (rapidly — up to hundreds of extra concurrent executions per minute at the time of writing). Use the mapping's **maximum concurrency** setting (2–1,000) to cap how many copies run, protecting a fragile downstream database. Prefer this over the function's *reserved concurrency* as a cap: with reserved concurrency, excess invocations are throttled and the throttled messages count as receives, drifting toward the DLQ.
- **FIFO queues.** Lambda processes each message group in order, with at most one batch per group in flight. If a message fails, the rest of its group waits — so in a partial batch response, stop at the first failure and report it *and every later message from that group* as failed.
- **Filtering.** An ESM can have **filter criteria** (JSON patterns on the body or attributes); non-matching messages are deleted without invoking you. Useful, but remember they are *deleted*.

### Lambda can trigger things too: destinations

It's often said that Lambda "can't send notifications" the way S3 can. That was once true; now, for **asynchronous** invocations, Lambda supports **destinations**: on success and/or on failure it can send a record of the invocation (request, response or error) to an SQS queue, SNS topic, EventBridge bus or another Lambda function — no code required. For anything richer (a domain event with your own schema), the function simply publishes to SNS or EventBridge itself, which is what the next sections are about.

---

## Amazon SNS: publish/subscribe

SQS is **pull**: consumers ask for messages. Sometimes you want **push**: the moment something happens, every interested party is told, and nobody has to poll. Lambda's SQS poller *feels* like push, but under the hood something is still polling.

**Amazon SNS (Simple Notification Service)** is a managed **publish/subscribe** (pub/sub) service:

- A **topic** is a named channel, e.g. `order-events`.
- A **subscription** connects a topic to an endpoint. Supported protocols include **SQS**, **Lambda**, **HTTP/HTTPS**, **email**/**email-JSON**, **SMS**, **mobile push** (APNs, FCM…) and **Amazon Data Firehose**.
- A **publisher** calls `Publish` once; SNS **pushes** a copy to **every** subscription.

```python
sns = boto3.client("sns")
sns.publish(
    TopicArn="arn:aws:sns:us-east-1:123456789012:order-events",
    Message=json.dumps({"orderId": "1001", "cake": "lemon drizzle", "total": 42.0}),
    MessageAttributes={"cakeType": {"DataType": "String", "StringValue": "birthday"}},
)
```

To let Lambda function L2 react instantly to something L1 does: create a topic, subscribe L2, have L1 publish. Add L3 next month by subscribing it — L1 doesn't change. That is the main value of pub/sub: **the publisher doesn't know who's listening.**

### What SNS does and doesn't keep

SNS is not a queue; there's no backlog you can come back and read. When a message is published, SNS stores it durably across multiple AZs just long enough to deliver it, and then tries each subscription:

- For AWS-managed endpoints (SQS, Lambda, Firehose) it retries aggressively and for a long time (at the time of writing, up to 100,015 attempts over 23 days).
- For HTTP/S, email, SMS and push, it follows a **delivery retry policy** (by default 50 attempts over about 6 hours for HTTP/S; customisable).
- If delivery ultimately fails, the message is **dropped** — unless that subscription has its own **redrive policy** pointing to an SQS **dead-letter queue**. Configure one on important subscriptions.

There's also a subtler loss mode: for a **Lambda** subscription, SNS's job ends once Lambda *accepts* the asynchronous invocation. If your function then fails three times (one attempt plus two retries), the event is gone unless the function has an on-failure destination. And if a subscriber didn't exist when the message was published, it never gets it.

### Filter policies

By default each subscriber gets every message. A **subscription filter policy** lets a subscription receive only matching messages, evaluated by SNS so non-matches never reach the subscriber (and you don't pay to process them). Filters can apply to **message attributes** (default) or, with filter policy scope `MessageBody`, to fields inside a JSON body:

```json
{ "cakeType": ["wedding", "tiered"], "total": [{ "numeric": [">=", 200] }] }
```

That subscription — say, the "senior baker review" queue — receives only wedding or tiered cakes worth $200 or more. Filters support exact match, `prefix`, `anything-but`, numeric ranges and `exists`.

### FIFO topics and limits

**SNS FIFO topics** (names ending `.fifo`) preserve order per message group and deduplicate, and deliver to **SQS queues** only (not Lambda, HTTP or email). They also support **message archiving and replay**, the one case where SNS keeps messages for later. Messages are limited to 256 KB; for more, use the claim-check pattern (an extended client library exists for SNS too). Pricing is per million publishes and per delivery, varying by protocol — SMS and mobile push are the expensive ones.

> **Q&A — SQS or SNS?**
>
> They solve different problems and are often used together.
>
> | | **SQS** | **SNS** |
> |---|---|---|
> | Model | Queue, **pull** | Topic, **push** |
> | Receivers per message | **One** (of possibly many competing workers) | **All** subscribers, each gets a copy |
> | Stores messages for later? | Yes, up to 14 days | No backlog; only retries in-flight deliveries |
> | Consumer down for an hour? | Messages wait | That subscriber's deliveries retry, then drop (or go to its DLQ) |
> | Producer faster than consumer? | Queue buffers | No buffering — the subscriber absorbs the rate |
> | Typical use | Distributing **work** | Broadcasting **notifications/events** |
>
> Rules of thumb: need **1:N broadcast** or instant push to many endpoints (including email/SMS)? SNS. Need **durability**, **buffering** a fast producer, or a **pool of workers**? SQS. Need both? Fan-out.

## The fan-out pattern: SNS + SQS

Back to Crumb & Co.: one `OrderPlaced` event must reach the kitchen, email, loyalty and analytics services. Each of those wants its own durable buffer (the email provider might be down for an hour; analytics might process in batches overnight). Neither service alone fits — SNS broadcasts but doesn't buffer; SQS buffers but delivers each message to one consumer.

So glue them: **subscribe one SQS queue per consumer to an SNS topic.**

```mermaid
flowchart LR
    P[place-order] -->|Publish OrderPlaced| T((SNS topic\norder-events))
    T --> Q1[[SQS kitchen]] --> C1[kitchen Lambda]
    T --> Q2[[SQS email]] --> C2[email worker]
    T --> Q3[[SQS loyalty]] --> C3[loyalty Lambda]
    T -->|filter: total >= 200| Q4[[SQS senior-review]] --> C4[review tool]
    Q1 -.DLQ.-> D1[[kitchen-dlq]]
```

Each queue receives its own copy, keeps it until its consumer deletes it, has its own DLQ, retry count and scaling. Adding a fifth consumer is one new queue and one subscription; the publisher never changes. Note that this uses SNS for its **1:N broadcast**, not its instant push: the push goes to queues, which buffer, so consumers still pull at their own pace.

Two practical details:

1. **The queue needs a policy** allowing `sns.amazonaws.com` to `sqs:SendMessage`, with an `aws:SourceArn` condition naming the topic. (CDK's `SqsSubscription` writes this for you.) If the queue uses a customer-managed KMS key, the key policy must also let SNS use it.
2. **Double wrapping.** By default SNS delivers its **envelope** into the queue, so the SQS message body is a JSON document whose `Message` field is *your* JSON as a string:

```json
{
  "Type": "Notification",
  "MessageId": "8b0e...",
  "TopicArn": "arn:aws:sns:us-east-1:123456789012:order-events",
  "Message": "{\"orderId\": \"1001\", \"cake\": \"lemon drizzle\"}",
  "Timestamp": "2026-11-18T09:12:44.123Z",
  "MessageAttributes": { "cakeType": { "Type": "String", "Value": "birthday" } },
  "...": "signature fields"
}
```

And when Lambda reads that queue, it wraps *that* in an SQS record — so your handler does `json.loads(json.loads(record["body"])["Message"])`. Turn on **raw message delivery** on the subscription and SNS puts your message body in the queue unchanged (attributes become SQS message attributes). Use it unless you need the envelope's metadata.

> **Q&A — Fan-out or competing consumers?**
>
> Both involve "several consumers", which is why they get confused. **Competing consumers** are *identical* workers sharing *one queue* to go faster: each message is handled by exactly one of them. **Fan-out** sends a copy of each message to *different* services, each with its own queue: every service handles every (matching) message. Crumb & Co. uses both: SNS fans `OrderPlaced` out to four queues, and the kitchen queue has five competing Lambda instances draining it.

---

## Amazon EventBridge: routing events by content

SNS + filter policies scales nicely for one topic. But as Crumb & Co. grows to dozens of event types (`OrderPlaced`, `PaymentFailed`, `CakeCollected`, `ShopOpened`…) from many services, plus events from AWS itself and from SaaS tools (their payment provider, their helpdesk), managing topics and per-subscription filters gets messy. **Amazon EventBridge** is built for that: a serverless **event bus** with routing rules.

Core concepts:

- An **event bus** receives events. Every account has a **default bus**, which automatically receives events from many AWS services (an EC2 instance changed state, a CodePipeline stage failed…). You create **custom buses** for your own applications, and **partner buses** receive events from SaaS integrations.
- An **event** is JSON with a standard envelope; your payload goes in `detail`:

```json
{
  "version": "0", "id": "6a7e8feb-...", "account": "123456789012", "region": "us-east-1",
  "time": "2026-11-18T09:12:44Z", "resources": [],
  "source": "com.crumbandco.orders",
  "detail-type": "OrderPlaced",
  "detail": { "orderId": "1001", "cakeType": "wedding", "total": 240.0 }
}
```

- A **rule** on a bus has an **event pattern** (which events it matches) and up to five **targets** (Lambda, SQS, SNS, Step Functions, Kinesis, API destinations for arbitrary HTTP endpoints, another event bus — dozens of options). A pattern is JSON that mirrors the event's shape:

```json
{ "source": ["com.crumbandco.orders"],
  "detail-type": ["OrderPlaced"],
  "detail": { "cakeType": ["wedding"], "total": [{ "numeric": [">=", 200] }] } }
```

Publishing and consuming from Python:

```python
import json, boto3
events = boto3.client("events")

def lambda_handler(event, context):                     # producer
    events.put_events(Entries=[{                          # up to 10 entries per call
        "EventBusName": "crumb-orders",
        "Source": "com.crumbandco.orders",                 # your own reverse-DNS namespace
        "DetailType": "OrderPlaced",
        "Detail": json.dumps({"orderId": "1001", "cakeType": "wedding", "total": 240.0}),  # must be a JSON string
    }])
```

```python
def lambda_handler(event, context):                     # target
    detail = event["detail"]                              # EventBridge delivers the full envelope
    print(f"Senior review for order {detail['orderId']}")
```

Check `FailedEntryCount` in the `put_events` response: the call can succeed while individual entries fail, and those you must retry yourself.

What EventBridge adds beyond SNS:

| Capability | Why it matters |
|---|---|
| **Rich content-based patterns** on any field of the event (prefix, suffix, wildcard, numeric, `anything-but`, `exists`, IP ranges) | Routing lives in configuration, not in consumer `if` statements |
| **AWS service and SaaS events** on the same model | "When any EC2 instance stops, notify ops" is one rule |
| **Input transformation** | Reshape the event for a target without a glue Lambda |
| **Archive and replay** | Keep events and re-send a time range after fixing a bug |
| **Schema registry and discovery** | Infer and publish event schemas; generate typed bindings |
| **Cross-account/cross-Region bus targets** | Central event hubs in multi-account organisations |
| **EventBridge Scheduler** | Cron and one-time schedules at large scale (successor to "scheduled rules") |
| **EventBridge Pipes** | Point-to-point source (SQS, Kinesis, DynamoDB Streams…) → filter → enrich → target, without glue code |

Delivery is **at-least-once**. If a target is unavailable, EventBridge retries with backoff for up to 24 hours and 185 attempts by default (both configurable per target), then drops the event — unless the target has a **DLQ** (an SQS queue). Ordering is not guaranteed. Pricing at the time of writing is about $1 per million custom events published, with AWS service events on the default bus free; events are capped at 256 KB.

> **Q&A — SNS or EventBridge?**
>
> | Choose **SNS** when… | Choose **EventBridge** when… |
> |---|---|
> | You need very high fan-out throughput and the lowest latency | Routing depends on many fields of the event, across many event types |
> | Subscribers include email, SMS or mobile push | You consume AWS-service or SaaS events |
> | You need FIFO ordering to SQS | You want archive/replay, schemas or input transformation |
> | One event type, many subscribers, simple attribute filters | You're building an organisation-wide event backbone |
>
> They coexist happily: many systems publish domain events to EventBridge and use SNS for user-facing notifications. A common pattern is still EventBridge → **SQS** per consumer, for the same buffering reasons as SNS fan-out.

---

## Streams: Kinesis Data Streams (and Kafka)

Queues and topics forget a message once it's delivered. Some problems need the opposite: an **ordered, retained log** that many consumers read independently, each tracking its own position, able to rewind. Clickstreams, IoT telemetry, the feed of every order for real-time dashboards, and change-data-capture are typical. That's a **stream** (see *Designing Data-Intensive Applications*, chapter 11, for the full theory).

**Amazon Kinesis Data Streams** is AWS's native stream:

- A **stream** is split into **shards**, ordered append-only sequences. Each record has a **partition key**; its hash decides the shard, and order is guaranteed **within a shard** (so all events for one order, keyed by `orderId`, stay in order).
- A provisioned shard accepts about 1 MB/s or 1,000 records/s of writes and serves 2 MB/s of reads (shared by standard consumers; **enhanced fan-out** gives each registered consumer its own 2 MB/s). **On-demand** mode scales shards for you.
- Records are **retained** for 24 hours by default, extendable up to 365 days. Reading doesn't delete anything.
- Each consumer keeps a **checkpoint** (its position, a sequence number per shard). The analytics job, a fraud detector and an archiver can read the same records at different speeds; a new consumer can start from the beginning.

Lambda can consume Kinesis through an event source mapping too, but the failure semantics differ from SQS, and this catches people out: records in a shard are processed **in order**, so a failing batch **blocks its shard** — Lambda retries it until it succeeds or the records expire, holding up everything behind it. Configure `MaximumRetryAttempts`, `BisectBatchOnFunctionError` (split the batch to isolate the poison record), an on-failure destination, and partial batch responses. `ParallelizationFactor` (up to 10) processes a shard with several concurrent batches while keeping per-partition-key order.

Related services: **Amazon MSK** runs Apache Kafka (the dominant open-source log) when you want Kafka's ecosystem; **DynamoDB Streams** is a built-in stream of item changes ([post 10](10-nosql-dynamodb.md)); **Amazon Data Firehose** (formerly Kinesis Data Firehose) loads streaming data into S3, Redshift or OpenSearch without consumer code ([post 19](19-data-engineering.md)).

> **Q&A — Queue or stream?**
>
> | | **Queue (SQS)** | **Stream (Kinesis/Kafka)** |
> |---|---|---|
> | Unit of work | Individual message, acknowledged and deleted | Position in an ordered log |
> | After consumption | Gone | Still there until retention expires; replayable |
> | Multiple consumer *services* | Need one queue each (fan-out) | Built in: each reads independently |
> | Ordering | Best-effort (standard) or per group (FIFO) | Per shard/partition key |
> | One bad record | Retried alone, then DLQ'd | Can block its shard until handled |
> | Scaling unit | Invisible — just add consumers | Shards/partitions (consumers ≤ shards per app for ordered processing) |
> | Best for | Task distribution, per-message work | High-volume ordered data, analytics, replay, event history |
>
> If you'd describe the data as "jobs to be done", use a queue; if you'd describe it as "a history of what happened that several systems analyse", use a stream.

---

## Choosing between them

| Need | Use |
|---|---|
| Hand work to a pool of workers; buffer bursts; retry and DLQ per message | **SQS standard** |
| Same, but strict order per entity or dedup of producer retries | **SQS FIFO** |
| Push one message to many endpoints, including email/SMS/mobile | **SNS** |
| One event, many services, each must not lose it | **SNS → SQS fan-out** (or EventBridge → SQS) |
| Route many event types by content; consume AWS/SaaS events; replay | **EventBridge** |
| Run something on a schedule or at a future time | **EventBridge Scheduler** |
| Ordered, high-volume, replayable data read by several consumers | **Kinesis Data Streams** (or **MSK**) |
| Lift-and-shift an app that speaks AMQP/JMS/MQTT/STOMP | **Amazon MQ** |
| Caller needs the answer now | No broker: a synchronous call, with timeouts and retries |

```mermaid
flowchart TD
    A[Does the caller need the result to continue?] -->|yes| S[Synchronous call\n+ timeout/retry]
    A -->|no| B[How many different consumers per message?]
    B -->|one kind| C[Need replay / ordered high-volume log?]
    C -->|no| Q[SQS\nFIFO if order per entity matters]
    C -->|yes| K[Kinesis / MSK]
    B -->|many| D[Routing by content, AWS/SaaS events, replay?]
    D -->|yes| E[EventBridge → SQS per consumer]
    D -->|no| F[SNS → SQS per consumer]
```

---

## Hands-on lab: Crumb & Co.'s order fan-out with CDK

We'll build this:

```
aws sns publish ──► SNS topic "orders"
                       ├──► SQS kitchen-queue ──► Lambda kitchen (partial batch failures) ──► logs
                       │         └── after 3 failed receives ──► SQS kitchen-dlq
                       └──(filter cakeType=wedding)──► SQS wedding-queue ──► you, polling with boto3
```

You'll see fan-out, a filter policy, raw message delivery, the Lambda poller, a poison message landing in the DLQ, and visibility timeout behaviour with your own eyes.

**Cost:** everything here fits in the AWS free tier (SQS and SNS first million requests, Lambda's monthly free invocations). Outside the free tier it would cost well under $0.01. Clean up at the end anyway.

**Prerequisites:** an AWS account you can experiment in, AWS CLI v2 configured for `us-east-1`, Node.js 20+, Python 3.10+ with boto3, and the CDK CLI (`npm install -g aws-cdk`). If you've never used CDK, read [post 08](08-infrastructure-as-code.md) first; bootstrap the account once with `cdk bootstrap`.

### Step 1: Create the project

```bash
mkdir crumb-orders && cd crumb-orders
cdk init app --language typescript
mkdir lambda
```

### Step 2: Write the consumer

`lambda/kitchen.py` — validates each order, "bakes" it, and reports only failed messages back to Lambda:

```python
import json

def handler(event, context):
    failures = []
    for record in event["Records"]:
        try:
            order = json.loads(record["body"])          # raw delivery: body is our JSON
            order_id = order["orderId"]                  # KeyError for malformed orders
            receive_count = record["attributes"]["ApproximateReceiveCount"]
            print(f"Kitchen ticket for order {order_id}: {order.get('cake')} "
                  f"(receive #{receive_count})")
        except Exception as exc:
            print(f"FAILED message {record['messageId']}: {exc!r}")
            failures.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failures}
```

### Step 3: Define the infrastructure

Replace `lib/crumb-orders-stack.ts`:

```typescript
import { Stack, StackProps, Duration, CfnOutput } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as sns from 'aws-cdk-lib/aws-sns';
import * as subs from 'aws-cdk-lib/aws-sns-subscriptions';
import * as sqs from 'aws-cdk-lib/aws-sqs';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import { SqsEventSource } from 'aws-cdk-lib/aws-lambda-event-sources';

export class CrumbOrdersStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    // 1. The topic every order is published to.
    const topic = new sns.Topic(this, 'OrdersTopic', { displayName: 'Crumb & Co. orders' });

    // 2. Kitchen queue + its dead-letter queue.
    const kitchenDlq = new sqs.Queue(this, 'KitchenDlq', {
      retentionPeriod: Duration.days(14),          // longer than the source queue
      enforceSSL: true,
    });
    const kitchenQueue = new sqs.Queue(this, 'KitchenQueue', {
      visibilityTimeout: Duration.seconds(30),     // >= 6 x the function timeout (5 s)
      receiveMessageWaitTime: Duration.seconds(20),// long polling by default
      deadLetterQueue: { queue: kitchenDlq, maxReceiveCount: 3 },  // low for the demo; use >= 5 in prod
      enforceSSL: true,
    });

    // 3. Wedding queue: only wedding cakes, read manually by a person.
    const weddingQueue = new sqs.Queue(this, 'WeddingQueue', {
      visibilityTimeout: Duration.seconds(30),
      enforceSSL: true,
    });

    // 4. Fan-out subscriptions (CDK also writes the queue policies for SNS).
    topic.addSubscription(new subs.SqsSubscription(kitchenQueue, { rawMessageDelivery: true }));
    topic.addSubscription(new subs.SqsSubscription(weddingQueue, {
      rawMessageDelivery: true,
      filterPolicy: {
        cakeType: sns.SubscriptionFilter.stringFilter({ allowlist: ['wedding'] }),
      },
    }));

    // 5. Kitchen consumer, fed by Lambda's SQS poller.
    const kitchenFn = new lambda.Function(this, 'KitchenFn', {
      runtime: lambda.Runtime.PYTHON_3_12,
      handler: 'kitchen.handler',
      code: lambda.Code.fromAsset('lambda'),
      timeout: Duration.seconds(5),
    });
    kitchenFn.addEventSource(new SqsEventSource(kitchenQueue, {
      batchSize: 10,
      maxBatchingWindow: Duration.seconds(2),
      reportBatchItemFailures: true,               // enables partial batch responses
      maxConcurrency: 5,                           // protect downstream systems
    }));

    new CfnOutput(this, 'TopicArn', { value: topic.topicArn });
    new CfnOutput(this, 'WeddingQueueUrl', { value: weddingQueue.queueUrl });
    new CfnOutput(this, 'KitchenDlqUrl', { value: kitchenDlq.queueUrl });
    new CfnOutput(this, 'KitchenDlqArn', { value: kitchenDlq.queueArn });
    new CfnOutput(this, 'KitchenFnName', { value: kitchenFn.functionName });
  }
}
```

Notice what you *didn't* write: the queue policies letting SNS send, the IAM permissions letting Lambda receive and delete, and the event source mapping. `SqsSubscription` and `addEventSource` generate them with least privilege.

### Step 4: Deploy

```bash
cdk deploy
```

Copy the outputs into shell variables (names come from the outputs printed by `cdk deploy`):

```bash
export TOPIC_ARN=arn:aws:sns:us-east-1:123456789012:CrumbOrdersStack-OrdersTopic...
export WEDDING_URL=https://sqs.us-east-1.amazonaws.com/123456789012/CrumbOrdersStack-WeddingQueue...
export DLQ_URL=https://sqs.us-east-1.amazonaws.com/123456789012/CrumbOrdersStack-KitchenDlq...
export DLQ_ARN=arn:aws:sqs:us-east-1:123456789012:CrumbOrdersStack-KitchenDlq...
export FN=CrumbOrdersStack-KitchenFn...
```

### Step 5: Publish orders and watch fan-out

```bash
aws sns publish --topic-arn "$TOPIC_ARN" \
  --message '{"orderId":"1001","cake":"lemon drizzle"}' \
  --message-attributes '{"cakeType":{"DataType":"String","StringValue":"birthday"}}'

aws sns publish --topic-arn "$TOPIC_ARN" \
  --message '{"orderId":"1002","cake":"three-tier vanilla"}' \
  --message-attributes '{"cakeType":{"DataType":"String","StringValue":"wedding"}}'
```

Tail the kitchen function's logs; within a second or two you should see both tickets:

```bash
aws logs tail "/aws/lambda/$FN" --follow
```

```
Kitchen ticket for order 1001: lemon drizzle (receive #1)
Kitchen ticket for order 1002: three-tier vanilla (receive #1)
```

Both orders reached the kitchen; only the wedding cake reached the wedding queue (next step).

### Step 6: Poll the wedding queue by hand and see the visibility timeout

Save as `poll.py`:

```python
import json, os, sys
import boto3

sqs = boto3.client("sqs", region_name="us-east-1")
url = os.environ["WEDDING_URL"]
delete = "--delete" in sys.argv

resp = sqs.receive_message(QueueUrl=url, MaxNumberOfMessages=10, WaitTimeSeconds=5,
                           AttributeNames=["ApproximateReceiveCount"])
messages = resp.get("Messages", [])
print(f"received {len(messages)} message(s)")
for m in messages:
    print(" ", json.loads(m["Body"]), "receive count:", m["Attributes"]["ApproximateReceiveCount"])
    if delete:
        sqs.delete_message(QueueUrl=url, ReceiptHandle=m["ReceiptHandle"])
        print("  deleted")
```

```bash
python poll.py      # received 1 message(s)  {'orderId': '1002', ...} receive count: 1
python poll.py      # received 0 message(s)  <- in flight, invisible for 30 s
# wait ~30 seconds
python poll.py      # received 1 message(s)  ... receive count: 2
python poll.py --delete  # may print 0 if still invisible; retry after 30 s, then it's deleted for good
```

You've just watched the lease: receive hides, timeout reveals, delete ends it. Notice too that the body is your JSON directly — that's raw message delivery. (Try removing `rawMessageDelivery` and redeploying to see the SNS envelope.)

### Step 7: Send a poison message

```bash
aws sns publish --topic-arn "$TOPIC_ARN" --message '{"cake":"mystery cake"}' \
  --message-attributes '{"cakeType":{"DataType":"String","StringValue":"birthday"}}'
```

In the logs you'll see `FAILED ... KeyError('orderId')` three times, about 30 seconds apart (each failure returns the message to the queue until the visibility timeout expires). After the third receive, SQS moves it to the DLQ. Check:

```bash
aws sqs get-queue-attributes --queue-url "$DLQ_URL" \
  --attribute-names ApproximateNumberOfMessages
aws sqs receive-message --queue-url "$DLQ_URL" --attribute-names All
```

In production, a CloudWatch alarm on that DLQ would now page someone. Here, decide: the message really is malformed, so purge it:

```bash
aws sqs purge-queue --queue-url "$DLQ_URL"
```

Had the bug been in the consumer, you'd fix and redeploy the function, then send the messages back with `aws sqs start-message-move-task --source-arn "$DLQ_ARN"`.

### Step 8: Clean up

```bash
cdk destroy
```

This deletes the topic, queues (and any messages in them), the function and its permissions. CDK keeps the function's log group by default; delete it in the CloudWatch console (or with `aws logs delete-log-group --log-group-name "/aws/lambda/$FN"`) if you don't want it. The `CDKToolkit` bootstrap stack can stay for later labs.

---

## Production practice

### Design consumers for at-least-once

- **Idempotent handlers** are non-negotiable: deduplicate on a business key or message ID with a conditional write, or design operations as "set" rather than "add" ([post 14](14-resilience-patterns.md)).
- **Tolerate reordering**: carry a version or timestamp and ignore stale updates.
- **Make one message one unit of work.** A message that triggers ten side effects is ten chances to half-fail; split it, or make each step idempotent.
- **Publish reliably.** If a service writes to its database and then publishes, a crash in between loses the event (or publishes an event for a write that rolled back). The **transactional outbox** pattern and DynamoDB Streams solve this — see [post 15](15-distributed-transactions-sagas.md).

### Watch the right metrics

All SQS metrics are free in CloudWatch, per queue:

| Metric | Meaning | Alarm when |
|---|---|---|
| `ApproximateAgeOfOldestMessage` | How long the oldest message has waited | Above your latency target — the best single "are consumers keeping up?" signal |
| `ApproximateNumberOfMessagesVisible` | Backlog | Growing steadily; and **> 0 on any DLQ** |
| `ApproximateNumberOfMessagesNotVisible` | In flight | Near the in-flight limit |
| `NumberOfEmptyReceives` | Wasted polls | High — switch to long polling |
| `NumberOfMessagesSent` | Traffic | Dropping to 0 unexpectedly (producer broken) |

For SNS, watch `NumberOfNotificationsFailed` and per-subscription DLQs; for EventBridge, `FailedInvocations` and target DLQs; for Kinesis, `GetRecords.IteratorAgeMilliseconds` (how far behind consumers are) and `WriteProvisionedThroughputExceeded`.

### Security

- Least-privilege IAM: producers get `sqs:SendMessage` on *their* queue only; consumers get `ReceiveMessage`, `DeleteMessage`, `ChangeMessageVisibility`, `GetQueueAttributes`.
- Resource policies for service principals (S3, SNS, EventBridge) must include `aws:SourceArn`/`aws:SourceAccount` conditions.
- Enforce TLS (`aws:SecureTransport` deny, which CDK's `enforceSSL` adds); use SSE-KMS with a customer-managed key when you need key-level audit or cross-account control.
- Use VPC interface endpoints for SQS/SNS/EventBridge so private workloads don't need a NAT gateway ([post 04](04-networking-vpc.md)).
- Treat message contents as untrusted input: validate schemas at the consumer.

### Cost

- Long polling and batching are the two big levers on SQS cost.
- SNS → SQS fan-out multiplies requests (one publish, N deliveries, N receives, N deletes) — still cheap, but count it at high volume.
- Large payloads: claim-check through S3 rather than paying per 64 KiB chunk across several hops.
- Kinesis provisioned shards cost per shard-hour whether used or not; on-demand costs more per GB but scales to zero traffic gracefully.

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Deleting before processing | At-most-once: crashes lose work | Process, then delete |
| Visibility timeout shorter than processing time | Parallel duplicate processing | Measure p99; ≥ 6× Lambda timeout; heartbeat long work |
| No DLQ, or no alarm on the DLQ | Poison messages loop for 14 days, or vanish unseen | DLQ + `> 0` alarm on every queue |
| Lambda handler swallows all exceptions | Failed messages are deleted as successes | Raise, or return `batchItemFailures` |
| Raising for the whole batch on one bad record | Nine good records reprocessed every time | Partial batch responses |
| Short polling in a tight loop | Empty receives, high cost | `WaitTimeSeconds=20` |
| One FIFO `MessageGroupId` for everything | Throughput of one consumer | Group by entity (order ID, customer ID) |
| Treating SNS as storage | Messages for a down subscriber disappear | SNS → SQS, subscription DLQs |
| Unbounded backlog after an outage | Hours of stale work processed in order while new work waits | Alarm on age; let messages expire (retention) or skip stale ones; scale consumers ([post 14](14-resilience-patterns.md)) |
| Breaking message schemas | Every consumer crashes at once | Versioned schemas, additive changes, tolerant readers |

---

## How this connects to the rest of the series

- [Post 07](07-serverless-and-microservices.md) introduced microservices and Lambda's sync/async/poll invocation models; this post supplies the "async" plumbing.
- [Post 14](14-resilience-patterns.md) covers what consumers and callers do when things fail: retries with backoff, idempotency, circuit breakers.
- [Post 15](15-distributed-transactions-sagas.md) uses SNS/EventBridge/SQS to coordinate multi-service workflows: outbox, event sourcing, sagas, Step Functions.
- [Post 16](16-observability.md) builds the alarms and dashboards on the queue metrics above.
- [Post 17](17-scaling-and-load-balancing.md) pairs queues with load balancers — the two classic loose-coupling tools — and scales EC2/ECS workers on queue depth.
- [Post 19](19-data-engineering.md) picks up Kinesis and Firehose for analytics pipelines.

## References

- Amazon SQS Developer Guide: [What is Amazon SQS?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Amazon SQS short and long polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html)
- [Using dead-letter queues in Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Amazon SQS FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
- [Amazon SQS quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-quotas.html)
- [Amazon SQS pricing](https://aws.amazon.com/sqs/pricing/)
- boto3: [Sending and receiving messages in Amazon SQS](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/sqs-example-sending-receiving-msgs.html)
- AWS Lambda: [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) and [Asynchronous invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html)
- Amazon S3: [Amazon S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
- Amazon SNS Developer Guide: [What is Amazon SNS?](https://docs.aws.amazon.com/sns/latest/dg/welcome.html), [Message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html), [Raw message delivery](https://docs.aws.amazon.com/sns/latest/dg/sns-large-payload-raw-message-delivery.html)
- Amazon EventBridge User Guide: [What is Amazon EventBridge?](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- Amazon Kinesis Data Streams Developer Guide: [What is Kinesis Data Streams?](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 11 "Stream Processing" (message brokers vs logs, delivery semantics).
- Chris Richardson, *Microservices Patterns*, chapter 3 "Interprocess communication in a microservice architecture" (sync vs async, messaging, competing consumers).
- Gregor Hohpe and Bobby Woolf, *Enterprise Integration Patterns* — the original catalogue of messaging patterns (channels, dead-letter channel, claim check, competing consumers).
