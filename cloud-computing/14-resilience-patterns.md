# Resilience Patterns for Distributed Systems: Timeouts, Retries, Idempotency, Circuit Breakers, Bulkheads and Sidecars

This post is for engineers who have split an application into services (or are about to) and now have to deal with the fact that every call between them can fail in new and confusing ways. We start from why distributed failures are different, then build the standard toolkit one pattern at a time: **timeouts**, **retries with exponential backoff and jitter**, **idempotency**, **circuit breakers**, **bulkheads**, **load shedding**, **graceful degradation**, and the **sidecar/ambassador** pattern that moves much of this out of your code. You'll see how each works internally, how AWS services already apply them for you, and you'll build a small idempotent, retrying, circuit-broken order service with CDK.

## TL;DR

- In a distributed system, failure is **partial** and **ambiguous**: when a call fails you often can't tell whether the other side did the work. Every pattern here is a way to stay correct and available despite that.
- **Every remote call needs a timeout**, chosen from the dependency's real latency (p99/p99.9), and nested timeouts must shrink as you go deeper. Default SDK timeouts (60 s in boto3) are rarely what you want.
- **Retry** only transient failures (timeouts, throttling, 5xx), with **capped exponential backoff plus jitter** (full jitter is a good default), a small attempt limit, and an overall deadline. Retry at **one** layer, or retries multiply. Use the SDK's `standard` or `adaptive` retry mode for AWS calls.
- Retries are only safe if the operation is **idempotent**: same request twice = same effect as once. Get there with natural idempotency (set, not increment), **idempotency keys** stored with a **conditional write** in a dedupe table, and deterministic IDs. "Exactly-once" in practice means at-least-once + idempotency.
- A **circuit breaker** (closed → open → half-open) stops calling a dependency that is clearly down, fails fast, and probes for recovery — protecting both caller and callee from **retry storms**. **Bulkheads** isolate resource pools so one bad dependency can't consume everything; **load shedding** and **graceful degradation** keep the core working under stress.
- The **sidecar** pattern runs cross-cutting concerns (retries, timeouts, breakers, mTLS, telemetry) in a separate container beside your app; an **ambassador** is a sidecar that proxies *outbound* calls. On ECS that means a second container in the same task (or **ECS Service Connect**, which injects an Envoy proxy for you). Business-aware concerns — idempotency above all — still belong in your code.

---

## Why distributed systems fail differently

**Crumb & Co.**, our running example, is a bakery that takes custom cake orders online: customers upload a photo of the cake they want and bakers work through the orders. What began as one program is now several services: `orders` calls a third-party **payment provider**, the **oven scheduler** service, and an **SMS** provider for "your cake is ready" texts.

In the original single program, calling `charge_card()` was a function call. It either returned or raised an exception, and an unexpected exception typically propagated up, got shown to the user ("Something went wrong") and ended the request. There was no point retrying; the same code with the same data would fail the same way.

Across a network, three new things are true:

1. **Failure is partial.** The payment provider can be down while everything else is fine. Your service is still running and has to decide what to do.
2. **Failure is often transient.** A dropped packet, a deploy restarting one instance, a moment of throttling: wait a little, try again, and it works. So in a microservice, the *normal* response to an error is often to **retry** — very unlike the monolith.
3. **Failure is ambiguous.** This is the one that causes real bugs. When `orders` sends "charge $42" and gets no response, there are three possibilities:

```
orders ──"charge $42"──X                          (1) request lost: nothing happened
orders ──"charge $42"──► payments  (crashes)       (2) callee failed mid-way: maybe something happened
orders ──"charge $42"──► payments ──"ok"──X        (3) work done, response lost: card WAS charged
```

From the caller's side all three look identical: a timeout. Retrying fixes (1), may or may not be right for (2), and in case (3) **charges the customer twice**. Most of this post is about being able to retry safely anyway.

A few more ways the network lies to you, worth keeping in mind (they're adapted from the well-known *fallacies of distributed computing*: the network is not reliable, latency is not zero, bandwidth is not infinite, topology changes…):

- **Slow is worse than down.** A dependency that refuses connections fails fast; one that accepts connections and answers in 30 seconds ties up your threads, connections and Lambda concurrency while you wait. Most cascading outages start with *slowness*, not crashes.
- **Gray failure.** A service can look healthy to its own health check while failing for real users (one bad disk, one overloaded AZ, one bad host behind a load balancer).
- **Correlated failure.** When a dependency recovers, every client that was waiting retries at once — and knocks it over again. Many of the patterns below exist specifically to avoid this.

The toolkit, layered from the call outward:

| Layer | Pattern | Question it answers |
|---|---|---|
| A single call | **Timeout** | How long do I wait? |
| A single call | **Retry with backoff + jitter** | Should I try again, and when? |
| The callee | **Idempotency** | Is it safe if the same request arrives twice? |
| Calls to one dependency | **Circuit breaker** | Should I stop calling it for a while? |
| The whole service | **Bulkhead**, **load shedding**, **rate limiting** | How do I stop one problem consuming everything? |
| The product | **Graceful degradation**, **static stability** | What do I still offer when parts are broken? |
| Where the code lives | **Sidecar / ambassador** | Who implements all of the above? |

---

## Timeouts: the pattern everything else depends on

A **timeout** is the maximum time a caller waits for an operation before giving up. Without one, a slow dependency can hold your resources indefinitely; and retries, breakers and fallbacks can only kick in once you've stopped waiting. So timeouts come first.

Most clients have (at least) two:

- **Connect timeout**: how long to wait to establish the TCP (and TLS) connection. Inside a Region this normally takes milliseconds, so this can be short (1–3 s). A connect failure is also safe to retry — the server never saw the request.
- **Read (socket/response) timeout**: how long to wait for the response once connected. This must reflect how long the operation legitimately takes.

boto3 defaults both to **60 seconds**, which is far too long for most interactive paths. Set them explicitly:

```python
import boto3
from botocore.config import Config

ddb = boto3.client("dynamodb", config=Config(
    connect_timeout=2,          # seconds
    read_timeout=3,
    retries={"mode": "standard", "max_attempts": 3},
))
```

> **Q&A — Connect timeout or read timeout?**
>
> The **connect timeout** covers reaching the server; the **read timeout** covers waiting for its answer. A connect timeout means the request almost certainly wasn't processed, so retrying is safe even for non-idempotent operations. A read timeout is the ambiguous case: the server may have done the work. Keep connect timeouts short and uniform; tune read timeouts per operation (a `GetItem` and a report generation shouldn't share one).

### Choosing a timeout

AWS's own approach (described in the Amazon Builders' Library) is to measure the dependency's latency distribution and set the timeout around an acceptable **false-timeout rate** — for example at the p99.9 latency, so about 0.1% of legitimate-but-slow calls are cut off. Then sanity-check it against the user experience: if the whole page must load in 2 seconds, a 5-second timeout on one dependency is meaningless.

### Timeouts must nest

Calls form chains: browser → API Gateway → `orders` Lambda → payments API. Each layer's timeout must be **longer than the total time the layer below might take, including its retries**, or the outer layer gives up while the inner one is still working (and then the inner one's result is wasted, or worse, applied after the user was told it failed).

```
API Gateway integration timeout       29 s (default limit for REST APIs)
 └─ orders Lambda timeout             10 s
     └─ payments call: 3 attempts × 2 s read timeout + backoff ≈ 7–8 s   ✔ fits
```

A tidy way to do this is **deadline propagation**: the entry point computes an absolute deadline ("this request must finish by 09:12:44.500") and passes it down; each layer uses `remaining = deadline - now` as its budget and refuses to start work it can't finish. Lambda gives you this for free: `context.get_remaining_time_in_millis()` tells your handler how long it has left.

Common timeout limits on AWS you'll design around:

| Component | Limit (at the time of writing) |
|---|---|
| Lambda function | Up to 15 minutes (configured per function; default 3 s) |
| API Gateway REST API integration | 29 s by default (can be raised for Regional and private APIs at the cost of throttle quota) |
| API Gateway HTTP API integration | 30 s |
| Application Load Balancer idle timeout | 60 s default, configurable |
| SQS visibility timeout | 0 s – 12 h (the "processing timeout" for queue consumers, see [post 13](13-messaging-and-events.md)) |

---

## Retry with backoff

When a call fails with something that's probably transient, the caller (S1) re-sends the same request to the dependency (S2). Done well, retries quietly hide most network blips. Done badly, they turn a small blip into an outage.

### What to retry

Retry only failures that a second attempt might fix:

| Failure | Retry? | Why |
|---|---|---|
| Connection refused / connect timeout | Yes | Request never arrived |
| Read timeout | Yes, **if idempotent** | Ambiguous: work may have been done |
| HTTP 429 / AWS `ThrottlingException`, `ProvisionedThroughputExceededException`, `TooManyRequestsException` | Yes, with backoff | You're going too fast; slowing down is the fix |
| HTTP 500, 502, 503, 504 | Yes | Server-side, often transient |
| HTTP 400, 401, 403, 404, 409, 422 / `ValidationException`, `AccessDenied` | **No** | The request itself is wrong; it will fail every time |
| `ConditionalCheckFailedException` (DynamoDB) | No | Not an error to retry: your condition was evaluated and is false |
| Your own business errors ("card declined") | No | Deterministic outcome |

### Constant intervals: easy and wrong

The naive strategy is "wait 1 second, try again, up to N times". It's easy, but it ignores *why* the failure happened. If S2 is overloaded, a steady stream of retries keeps it overloaded. If S2 is down for an hour, retrying every second for an hour is pointless work.

### Exponential backoff

**Exponential backoff** doubles the wait after each failure: 100 ms, 200 ms, 400 ms, 800 ms… It backs off quickly from a struggling dependency while still retrying fast after a one-off blip. Always add:

- a **cap** on any single wait (e.g. 5–20 s), so you don't wait 17 minutes on attempt 14;
- a **maximum attempt count** (often 3 total for interactive calls) and/or an **overall deadline**, after which you give up and surface the error.

```
wait(attempt) = min(cap, base × 2^attempt)
```

### Jitter: don't retry in lockstep

Imagine 1,000 Crumb & Co. clients all hit a throttling error at 09:00:00.000. With pure exponential backoff they all retry at exactly 09:00:00.100, again at .300, again at .700… Each retry wave is a synchronized spike — a **thundering herd** — and the dependency sees the same overload, just in pulses.

**Jitter** adds randomness to each wait so retries spread out. Marc Brooker's analysis on the AWS Architecture Blog ("Exponential Backoff And Jitter") compared three variants:

```python
import random

def full_jitter(attempt, base=0.1, cap=10.0):
    return random.uniform(0, min(cap, base * 2 ** attempt))

def equal_jitter(attempt, base=0.1, cap=10.0):
    t = min(cap, base * 2 ** attempt)
    return t / 2 + random.uniform(0, t / 2)          # never less than half

def decorrelated_jitter(prev_sleep, base=0.1, cap=10.0):
    return min(cap, random.uniform(base, prev_sleep * 3))
```

```
attempt:            1        2         3          4
no jitter:     ────|────────|─────────────|──────────────────────|   (everyone together)
full jitter:   ─ ─|─  ──  ─|─ ─  ─── ─ ─  |  ─ ── ─  ─── ─  ── ─|   (spread across window)
```

All three dramatically reduce total work and completion time versus no jitter; **full jitter** is simple and is the usual default (it's what the AWS SDKs' standard retry mode uses, in spirit). Equal jitter guarantees a minimum wait; decorrelated jitter avoids the attempt counter.

A complete retry helper, for calls the SDK doesn't retry for you:

```python
import random
import time

class RetryableError(Exception):
    """Raise (or map to) this for failures worth retrying."""

def call_with_retries(fn, *, max_attempts=4, base=0.1, cap=5.0, deadline_s=10.0):
    start = time.monotonic()
    for attempt in range(max_attempts):
        try:
            return fn()
        except RetryableError:
            if attempt == max_attempts - 1:
                raise                                       # out of attempts
            sleep = random.uniform(0, min(cap, base * 2 ** attempt))   # full jitter
            if time.monotonic() - start + sleep > deadline_s:
                raise                                       # would blow the deadline
            time.sleep(sleep)
```

In real code you'll usually reach for a library — **tenacity** in Python (`@retry(wait=wait_random_exponential(multiplier=0.1, max=5), stop=stop_after_attempt(4), retry=retry_if_exception_type(RetryableError))`), **resilience4j** in Java, **Polly** in .NET — rather than hand-rolling the loop.

### Retry amplification: retry at one layer

Suppose a request passes through three services, and each retries failures 3 times. If the bottom dependency is down, one user click produces 3 × 3 × 3 = **27** calls to it — exactly when it can least afford them. This **retry amplification** is a classic cause of outages that "should" have been short.

Defences:

- **Retry at one layer**, usually the one closest to the failing dependency or the one that owns the user request; layers in between fail fast and propagate the error.
- **Retry budgets / token buckets**: allow retries only while they're a small fraction of traffic (say 10%). The AWS SDKs' `standard` mode does this with a **retry quota**: each retry spends tokens from a bucket that successful calls refill; when the bucket is empty, the SDK stops retrying and fails immediately. That turns a big outage into "fail fast" instead of "amplify".
- **Honour server signals**: `Retry-After` headers, and throttling errors in general mean "slow down", not "try again immediately".

> **Q&A — Where should retries live: client, server, or queue?**
>
> Pick **one** owner per hop. For synchronous calls, the immediate caller of the flaky dependency usually retries (a few quick attempts within the user's deadline). For work that can wait, push it onto a **queue** and let the queue be the retry mechanism ([post 13](13-messaging-and-events.md)): SQS redelivers after the visibility timeout, the DLQ catches what never succeeds, and nobody holds a thread while waiting. Don't do both for the same failure, and don't retry in a middle layer that is itself being retried from above.

### Built-in retries in the AWS SDK (boto3)

Every AWS SDK retries transient errors automatically. In boto3 the behaviour is controlled by a **retry mode**:

| Mode | Behaviour |
|---|---|
| `legacy` | The original botocore handler: a limited set of retryable errors, exponential backoff, default 5 total attempts (DynamoDB historically got more). Kept for backward compatibility. |
| `standard` | The cross-SDK standard: broader set of transient and throttling errors, **exponential backoff with jitter** (base 2, max backoff 20 s), **retry quota** (token bucket), default **3 total attempts**. |
| `adaptive` | `standard` plus **client-side rate limiting**: after throttling errors, the client slows its own request rate. Useful for batch jobs hammering one table; experimental, and it can delay requests even before the first attempt. |

Set it in code or by environment/config, and set it explicitly — older botocore versions default to `legacy`:

```python
from botocore.config import Config
cfg = Config(retries={"mode": "standard", "max_attempts": 5})   # max_attempts includes the first call
s3 = boto3.client("s3", config=cfg)
```

```bash
export AWS_RETRY_MODE=standard
export AWS_MAX_ATTEMPTS=5
```

The SDK only retries errors it knows are transient. Failures that come back as a *successful* API response — for example a Lambda function you invoked raising an exception (`FunctionError` in the `Invoke` response), or `put_events` returning `FailedEntryCount > 0` — are **your** job to detect and retry, with a loop like the one above.

> **Q&A — `standard` or `adaptive` retry mode?**
>
> Use **standard** by default: predictable, jittered, and bounded by the retry quota. Consider **adaptive** for a single-purpose, throughput-heavy client (a backfill job writing to one DynamoDB table) where repeated throttling is expected and you'd rather the client pace itself than burn retries. Avoid it for a client shared by many unrelated operations: throttling on one resource slows the client's calls to everything.

### Retries you get from AWS services

Before writing retry logic, check what the platform already does:

| Service | Built-in retry behaviour |
|---|---|
| Lambda, **asynchronous** invocations (S3, SNS, EventBridge, `InvocationType=Event`) | Function errors retried 2 more times by default (configurable 0–2); throttles retried up to 6 h (max event age configurable); then on-failure destination/DLQ |
| Lambda + SQS event source mapping | Failed messages reappear after the visibility timeout; DLQ after `maxReceiveCount` |
| Lambda + Kinesis/DynamoDB Streams | Retries until success or record expiry by default; configure `MaximumRetryAttempts`, `BisectBatchOnFunctionError`, on-failure destination |
| SNS | Delivery retry policy per protocol; subscription DLQ |
| EventBridge | Up to 24 h / 185 attempts by default, exponential backoff with jitter; target DLQ |
| Step Functions | Per-state `Retry` with `IntervalSeconds`, `BackoffRate`, `MaxAttempts`, `MaxDelaySeconds`, `JitterStrategy: FULL` |

A Step Functions retry block, for example, is exactly the pattern from this section in configuration form:

```json
"Retry": [{
  "ErrorEquals": ["Payments.Timeout", "States.TaskFailed"],
  "IntervalSeconds": 1, "BackoffRate": 2.0, "MaxAttempts": 4,
  "MaxDelaySeconds": 10, "JitterStrategy": "FULL"
}]
```

### Long-delay retries (hours, not seconds)

Some retries are measured in hours. Consider a **webhook** system — Crumb & Co. notifying a wedding planner's website whenever an order changes, the way Stripe or GitHub notify yours. If the planner's site is down, retrying every few seconds is useless; a schedule like *2 h, 8 h, 24 h, then every 24 h until 3 days, then give up* is reasonable. Two problems appear: you need something to **wake you up** later, and you need to **remember the payload** so you don't recompute it.

An SQS message delay maxes out at 15 minutes, so a queue alone can't do it. Options:

- **A retry table** (DynamoDB) holding the destination, payload, attempt count and `nextAttemptAt`. A scheduled sender queries due rows (a GSI on a status + `nextAttemptAt` key avoids scans), sends, and either deletes the row or updates `nextAttemptAt` with backoff. TTL removes rows that exceed the give-up time. Alarm on the table's size.
- **EventBridge Scheduler one-time schedules**: create a schedule "at 11:00 tomorrow, send this payload to the sender Lambda"; delete it after success.
- **Step Functions** with a `Wait` state between attempts (a Standard workflow can wait up to a year).

Whichever you choose, the receiving side must be idempotent, because the "lost response" case (the planner processed it but your request timed out) is guaranteed to happen over thousands of deliveries — which brings us to the next pattern.

---

## Idempotency: making retries safe

An operation is **idempotent** if performing it multiple times has the same effect as performing it once. "Set the oven temperature to 180 °C" is idempotent; "raise the oven temperature by 10 °C" is not. "Set order 1001's status to PAID" is idempotent; "add $42 to the customer's balance" is not.

Idempotency is what lets you resolve the ambiguous-failure problem from the start of the post: when you don't know if the request was processed, you just send it again, and the callee makes sure it only takes effect once. Retries (yours, the SDK's, SQS's at-least-once delivery, EventBridge's, a user double-clicking "Pay") all depend on it.

### HTTP methods give you a head start

HTTP defines `GET`, `PUT`, `DELETE` (and `HEAD`, `OPTIONS`) as idempotent: `PUT /orders/1001 {status: "PAID"}` can be repeated safely; `DELETE /orders/1001` twice leaves it deleted. `POST` ("create a new thing") and `PATCH` are not idempotent by default — and `POST /charges` is exactly the dangerous one. Note that "idempotent" is about the **effect on state**, not the response: the second `DELETE` may return 404 instead of 204, and that's fine.

### Strategy 1: design operations to be naturally idempotent

The cheapest idempotency is the kind you don't have to implement:

- **Set, don't increment.** Instead of "add 10 loyalty points", record "order 1001 earned 10 points" as an item keyed by order ID; the balance is the sum of those items. Writing the same item twice is harmless.
- **Deterministic IDs.** If the order ID is derived from the request (or chosen by the client before the first attempt), a repeated create writes the same key instead of a second row.
- **Conditional writes / versions.** "Set status to BAKING *if* status is PAID" (a DynamoDB `ConditionExpression`, a SQL `UPDATE … WHERE status = 'PAID'`) can only apply once. Version numbers (optimistic concurrency) do the same for general updates.

```python
# Applying a state transition at most once, even if the message is delivered twice.
table.update_item(
    Key={"orderId": "1001"},
    UpdateExpression="SET #s = :baking",
    ConditionExpression="#s = :paid",
    ExpressionAttributeNames={"#s": "status"},
    ExpressionAttributeValues={":baking": "BAKING", ":paid": "PAID"},
)   # second delivery raises ConditionalCheckFailedException → treat as "already done"
```

### Strategy 2: idempotency keys

When an operation can't be made naturally idempotent (charging a card, sending an SMS, creating a resource with a server-generated ID), use an **idempotency key**: a unique value the **client** generates once per logical operation (typically a UUID) and sends with *every attempt* of that operation. The server records keys it has processed and, on seeing a repeat, returns the original result instead of doing the work again.

This is how real payment APIs work. Stripe accepts an `Idempotency-Key` header on `POST` requests and replays the saved response for repeats. AWS uses the same idea: EC2 `RunInstances` takes a **`ClientToken`**, and many other APIs have a `ClientToken`/`ClientRequestToken` parameter, so a retried "launch 10 instances" doesn't launch 20.

The key must identify the **operation**, not the **attempt**: generate it before the first try and reuse it on retries. A new UUID per attempt defeats the purpose.

### Strategy 3: a dedupe table with conditional writes

On the server, the simplest durable implementation is a **dedupe table** (also called an idempotency store): one row per key, written with a **conditional put** that only succeeds if the key doesn't exist yet. In DynamoDB that's `attribute_not_exists`. The full protocol handles three cases — new key, completed key, and a key whose first attempt is still running:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as orders service
    participant I as Idempotency table
    participant P as Payments
    C->>S: POST /orders (Idempotency-Key: k1)
    S->>I: PutItem k1 status=IN_PROGRESS if attribute_not_exists
    I-->>S: OK (we own k1)
    S->>P: charge $42 (passing k1 downstream)
    P-->>S: charged
    S->>I: UpdateItem k1 status=COMPLETED, response=...
    S--xC: response lost (timeout)
    C->>S: POST /orders (Idempotency-Key: k1)  [retry]
    S->>I: PutItem k1 if attribute_not_exists
    I-->>S: ConditionalCheckFailed
    S->>I: GetItem k1 → COMPLETED, response
    S-->>C: original response (no second charge)
```

Design details that separate a toy from a production implementation:

- **Record "in progress" first.** If you only write the key after finishing, two concurrent attempts both pass the check and both do the work. Claim the key, then work, then mark it complete with the response.
- **Expire stuck claims.** If the worker crashes after claiming, the key would be stuck forever. Store a `lockedUntil` timestamp (a bit longer than the max processing time) and let a later attempt take over expired claims.
- **Store the response** so repeats return exactly what the first caller would have seen — including errors that were final (e.g. "card declined"), but *not* transient ones (release the key on transient failure so a retry can try again).
- **Fingerprint the payload.** Store a hash of the request body. If the same key arrives with a *different* body, it's a client bug; reject it (Stripe returns an error) rather than silently returning the old result.
- **Expire old keys** with DynamoDB **TTL** (24 hours to a few days is typical). Your dedupe window only needs to exceed your longest retry horizon.
- **Pass the key downstream.** If your operation calls a payment provider, send *its* idempotency key (derived from yours) so its side is safe too. Your dedupe table can't protect a side effect that happened before a crash between "charged" and "mark completed".
- **Atomicity with your data.** For the strongest guarantee, write the business change and the idempotency record in **one transaction** (DynamoDB `TransactWriteItems`, or a single SQL transaction). Otherwise there's a small window where one is written and not the other.

You rarely need to write this from scratch on Lambda: **Powertools for AWS Lambda** (Python, TypeScript, Java, .NET) has an idempotency utility that implements this exact protocol — in-progress records, expiry, payload validation, stored responses — backed by DynamoDB:

```python
from aws_lambda_powertools.utilities.idempotency import (
    DynamoDBPersistenceLayer, IdempotencyConfig, idempotent,
)

persistence = DynamoDBPersistenceLayer(table_name="IdempotencyTable")
config = IdempotencyConfig(event_key_jmespath="headers.\"Idempotency-Key\"",
                           expires_after_seconds=24 * 3600)

@idempotent(persistence_store=persistence, config=config)
def handler(event, context):
    return place_order(event)
```

> **Q&A — Idempotency or deduplication?**
>
> Related, not identical. **Deduplication** is a *mechanism*: detect that a message or request was seen before and drop it (SQS FIFO's 5-minute `MessageDeduplicationId` window, a dedupe table). **Idempotency** is a *property* of an operation: repeating it doesn't change the outcome. You can get idempotency without dedupe (a pure "set" operation), and dedupe is one way to make a non-idempotent operation behave idempotently. Dedupe windows are finite, so an operation protected only by a 5-minute window isn't idempotent against a retry 10 minutes later — size the window to your retry horizon.

> **Q&A — Idempotency key or message ID?**
>
> For a consumer of a queue, it's tempting to dedupe on the broker's message ID (SQS `MessageId`). That catches redelivery of the *same message*, but not the producer sending the *same business event twice* (a retried `send_message` produces a new message ID). Dedupe on a **business key** the producer controls — the order ID plus event type, or an explicit idempotency key in the payload — so both kinds of duplicate are caught.

### "Exactly once" means at-least-once plus idempotency

You'll meet the phrase "exactly-once" in product pages. Across a network, a message can't be guaranteed to be *delivered* exactly once — the receiver can always crash after acting but before acknowledging. What systems actually achieve is **effectively-once**: at-least-once delivery (never lose anything) plus idempotent processing (duplicates have no extra effect). Design for that and you won't be surprised.

One more subtlety: idempotency protects state you control. Side effects in other systems — sending an email, calling an API without idempotency keys — need ordering discipline: record the intent durably first, then perform the side effect from that record, so a retry can see it was already done. That's the **transactional outbox**, covered in [post 15](15-distributed-transactions-sagas.md).

---

## Circuit breaker: stop hammering a broken dependency

Retries handle *brief* failures. But suppose the payment provider is down for 20 minutes. With retries alone, every incoming order:

1. waits through 3–4 attempts and their timeouts — wasting the caller's CPU, network and (on Lambda) billed duration, and making the user wait to be told "no";
2. adds load to a dependency that may be down *because* it's overloaded, making recovery harder;
3. and if retries are buffered (queued requests, client backlogs), they all **flush at once** the moment the dependency comes back — a retry storm that can knock it straight back over.

A **circuit breaker**, named after the electrical device that cuts power when current is dangerous, wraps calls to a dependency and tracks failures. It does two things:

- **Fail fast:** after enough consecutive (or a high rate of) failures, it **opens** and immediately rejects calls without touching the network, for a cool-down period.
- **Recover gradually:** after the cool-down it lets a **trial** call (or a small fraction of traffic) through. If that succeeds, it resumes normal traffic; if not, it opens again.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Closed: success / failure below threshold
    Closed --> Open: failures reach threshold
    Open --> Open: calls rejected immediately (CircuitBreakerError)
    Open --> HalfOpen: reset timeout elapsed
    HalfOpen --> Closed: trial call(s) succeed
    HalfOpen --> Open: trial call fails
```

- **Closed**: normal operation; calls pass through and failures are counted.
- **Open**: calls fail immediately. The caller should use a **fallback** (see graceful degradation below) or return a clear error such as HTTP 503 with `Retry-After`.
- **Half-open**: a limited probe. Only one or a few calls are allowed; their outcome decides the next state.

In Python, **pybreaker** implements this:

```python
import boto3
import pybreaker

# Open after 5 consecutive failures; try again after 30 s.
dynamodb_breaker = pybreaker.CircuitBreaker(fail_max=5, reset_timeout=30)
dynamodb = boto3.client("dynamodb")

@dynamodb_breaker
def get_order(table_name: str, order_id: str):
    return dynamodb.get_item(TableName=table_name, Key={"orderId": {"S": order_id}})

try:
    item = get_order("Orders", "1001")
except pybreaker.CircuitBreakerError:
    item = None          # breaker is open: fail fast, use a fallback
```

Design decisions that matter:

- **What counts as a failure.** Timeouts, connection errors, 5xx and throttling — yes. A 404 or "card declined" is a correct answer, not a sick dependency, and must not trip the breaker (pybreaker's `exclude` parameter takes exception types to ignore).
- **Threshold style.** Consecutive-failure counts are simple but jumpy at low traffic and slow at high traffic. Production libraries (resilience4j, Polly, Envoy's outlier detection) usually use a **failure rate over a sliding window** with a **minimum number of calls** before judging.
- **One breaker per dependency** (or per dependency endpoint). A single breaker around "all outbound calls" would let the SMS provider's outage block payments.
- **Breaker plus retries.** Put the breaker **inside** the retry loop (each attempt goes through the breaker), and treat "breaker open" as **non-retryable** — retrying into an open breaker is pointless.
- **Observe it.** Emit a metric or log on every state change; an opened breaker is an incident signal ([post 16](16-observability.md)). pybreaker supports listeners for this.

### Circuit breakers on serverless

Breaker state lives in memory. On Lambda, each **execution environment** (each concurrent copy of your function) has its own memory, so with 200 concurrent environments you have 200 independent breakers, each of which must see 5 failures before opening. That's still useful — it bounds each environment's wasted work — but it trips later and less consistently than one shared breaker. Options:

- **Accept per-environment breakers** (simplest; often good enough).
- **Share state** in a fast store: a DynamoDB item or ElastiCache key per dependency holding state and timestamps. Costs a read per call; keep it cheap with short local caching.
- **Use the queue as the breaker** for asynchronous work: when a dependency is down, stop *consuming* rather than failing every message. Lower the SQS event source mapping's maximum concurrency, or disable the mapping, and let messages wait safely in the queue; re-enable when the dependency recovers.

> **Q&A — Circuit breaker or retry?**
>
> They're complementary and answer different questions. **Retry** says "this one failure is probably a blip; try again soon." **Circuit breaker** says "failures are no longer blips; stop trying for a while." Retries without a breaker amplify long outages; a breaker without retries turns every blip into a user-visible error. Use both: a few jittered retries for individual calls, wrapped by a breaker that cuts off sustained failure.

> **Q&A — Circuit breaker or rate limiter (throttling)?**
>
> A **rate limiter** caps how much traffic flows (e.g. 100 requests/s) regardless of health — it protects a service from too much *load*, usually enforced by the callee (API Gateway throttling returns 429). A **circuit breaker** reacts to observed *failures* and cuts traffic to near zero, enforced by the caller. A healthy-but-busy service needs rate limiting; a sick service needs callers' breakers to open.

---

## Bulkheads: contain the blast radius

Ships are divided into watertight compartments — **bulkheads** — so a hole floods one compartment, not the whole hull. In software, a **bulkhead** isolates resources so one failing dependency or noisy customer can only exhaust *its* share.

The failure it prevents: Crumb & Co.'s `orders` service uses one pool of 50 HTTP connections for everything. The SMS provider becomes slow (30-second responses). Within seconds all 50 connections are stuck waiting on SMS, and *payments* calls — which are healthy — can't get a connection. A slow, unimportant dependency has taken down the important path.

Bulkheads at different levels:

| Level | Bulkhead | AWS example |
|---|---|---|
| Inside a process | Separate thread pools / connection pools / semaphores per dependency | A max of 10 concurrent SMS calls; payments has its own pool |
| Per function | **Reserved concurrency** guarantees (and caps) a function's share of the account's concurrency | Give `place-order` 300 reserved; the analytics function can't starve it |
| Per consumer | Separate **queues** per workload or tenant; **maximum concurrency** on each SQS event source mapping | Wedding orders' slow processing doesn't delay birthday cakes |
| Per deployment | Separate services / clusters / accounts per criticality | Internal reporting runs in a different account from checkout |
| Per customer | **Cell-based architecture** and **shuffle sharding**: each customer is served by a small subset of identical cells/nodes | A poison request from one customer only affects their cell (AWS uses this internally, e.g. Route 53) |

Bulkheads cost efficiency — idle capacity in one compartment can't help another — so size them from measured needs.

## Load shedding, throttling and backpressure

When demand exceeds capacity, something must give. Without a plan, *everything* gets slow, timeouts fire everywhere, clients retry, and goodput (successful work per second) collapses toward zero. Better to deliberately reject some work quickly so the rest succeeds:

- **Rate limiting / throttling** at the edge: API Gateway stage and usage-plan throttles (token bucket rate + burst), WAF rate-based rules. Callers get a fast **429**.
- **Load shedding** inside the service: when in-flight requests or queue time exceed a threshold, reject new low-priority requests with **503** before doing expensive work. Shed by priority — health checks and checkout before recommendations.
- **Backpressure**: let a slow consumer signal producers to slow down. Queues give you this naturally — the backlog grows instead of the consumer falling over — but watch the **age of the oldest message**: a huge backlog after an outage can mean hours of stale work processed before new work. Sometimes the right move is to drop or deprioritise stale messages (the Builders' Library article "Avoiding insurmountable queue backlogs" discusses this).

## Graceful degradation and static stability

**Graceful degradation** means the product keeps working in a reduced form when a dependency fails, instead of failing completely. It's what you *do* when the breaker is open:

| Dependency down | Degraded behaviour at Crumb & Co. |
|---|---|
| Recommendations service | Show bestsellers from a static list |
| Price service | Serve last-known prices from cache, flagged with a timestamp |
| SMS provider | Queue the text and fall back to email |
| Payment provider | Accept "pay on collection" orders for regulars, or queue the order and confirm later |
| Photo thumbnailer | Show the original image, scaled by the browser |

The general tools: **cached or stale data**, **default values**, **queueing for later**, **feature flags** to switch off expensive features, and **read-only mode**.

A related AWS design principle is **static stability**: a system should keep working when a dependency it uses for *changes* fails, without needing to make changes itself. Example: run enough capacity in each of three AZs that losing one needs no new instances to be launched — because during a large event, the control plane you'd use to launch them may be the thing that's struggling. In code, it means things like caching configuration and credentials so a config service outage doesn't stop request processing.

> **Q&A — Graceful degradation or failover?**
>
> **Failover** replaces a failed component with an equivalent one — a standby database, another Region, another instance — so users get the *same* functionality (see RDS Multi-AZ in [post 09](09-relational-databases-rds.md), Route 53 failover in [post 17](17-scaling-and-load-balancing.md)). **Graceful degradation** keeps running *without* the failed component, offering *less* functionality. Failover is about redundancy; degradation is about priorities. Mature systems use both: fail over where you can afford redundancy, degrade where you can't.

### A word on health checks

Load balancers and orchestrators decide where traffic goes using **health checks**. A **shallow** check ("process responds") won't notice a broken database connection; a **deep** check ("can reach every dependency") will take *every* instance out of service when a shared dependency blips — turning a partial outage into a total one. Prefer checks that test the instance's *own* health, and be aware that ALB "fails open" (routes to all targets) when every target is unhealthy, precisely to avoid that trap.

---

## Sidecar and ambassador: moving resilience out of your code

So far we've written timeouts, retries and breakers **inside the application**. That works, but in a fleet of microservices it has real problems:

- **Every service reimplements it**, in every language: Python with tenacity and pybreaker, Java with resilience4j, Node with something else — each with different bugs and defaults.
- **Policy changes need redeploys.** Changing the payment timeout from 2 s to 3 s means rebuilding and deploying each caller.
- **Inconsistent observability.** Each library emits different metrics, if any.

So production microservice platforms commonly **offload** network resilience into a separate process that runs next to each service: a **sidecar**.

### The sidecar pattern

A **sidecar** is a helper container deployed alongside the main application container, sharing its lifecycle and its local environment (network namespace, sometimes volumes), and providing a supporting feature. The name comes from a motorcycle sidecar: attached, travels with the bike, not the bike itself.

On **Amazon ECS** ([post 06](06-containers.md)), the unit of deployment is a **task**, defined by a **task definition** that can list several containers. A sidecar is simply a second container **in the same task** (not merely the same cluster): with the `awsvpc` network mode used by Fargate, all containers in a task share one network interface, so the app reaches the sidecar on `localhost`. They are scheduled together, scaled together and die together.

```
┌──────────────────────── ECS task (one ENI, one IP) ────────────────────────┐
│                                                                              │
│   orders app container  ──http://localhost:9000/payments──►  proxy sidecar  ──┼──► payments API
│   (business logic,                                         (timeouts, retries │
│    idempotency keys)                                        w/ jitter, breaker,│
│                                                             mTLS, metrics)    │
└──────────────────────────────────────────────────────────────────────────────┘
```

Think of the sidecar as an app whose `main` wraps your retry and breaker logic around every outbound call — but configured, not coded, and language-agnostic. The most common implementation is **Envoy**, an open-source high-performance proxy. A trimmed Envoy route and cluster configuration for the payments dependency:

```yaml
route_config:
  virtual_hosts:
  - name: payments
    domains: ["*"]
    routes:
    - match: { prefix: "/" }
      route:
        cluster: payments
        timeout: 3s                       # overall deadline for the request
        retry_policy:
          retry_on: "5xx,reset,connect-failure,retriable-4xx"
          num_retries: 2
          per_try_timeout: 1s
          retry_back_off: { base_interval: 0.1s, max_interval: 1s }   # jittered exponential
clusters:
- name: payments
  connect_timeout: 1s
  circuit_breakers:                       # Envoy's "circuit breakers" are concurrency limits (bulkheads)
    thresholds:
    - max_connections: 100
      max_pending_requests: 50
      max_retries: 3                      # a cap on concurrent retries: a retry budget
  outlier_detection:                      # ejects failing hosts: closest to a classic breaker
    consecutive_5xx: 5
    interval: 10s
    base_ejection_time: 30s
```

Note the naming trap: what Envoy calls **circuit breakers** are concurrency caps (a bulkhead), while its **outlier detection** — eject an upstream host after N consecutive errors, then let it back after a cool-down — behaves like the breaker state machine described earlier.

And the ECS side, in CDK (illustrative, not deployed in the lab — Fargate tasks cost money while running):

```typescript
const taskDef = new ecs.FargateTaskDefinition(this, 'OrdersTask', { cpu: 512, memoryLimitMiB: 1024 });

const proxy = taskDef.addContainer('envoy', {
  image: ecs.ContainerImage.fromRegistry('envoyproxy/envoy:v1.31-latest'),
  essential: true,
  memoryReservationMiB: 128,
  healthCheck: { command: ['CMD-SHELL', 'curl -sf http://localhost:9901/ready || exit 1'] },
  logging: ecs.LogDrivers.awsLogs({ streamPrefix: 'envoy' }),
});

const app = taskDef.addContainer('orders', {
  image: ecs.ContainerImage.fromAsset('./orders-service'),
  essential: true,
  environment: { PAYMENTS_URL: 'http://localhost:9000/payments' },   // talk to the sidecar
  logging: ecs.LogDrivers.awsLogs({ streamPrefix: 'orders' }),
});

// Don't start the app until the proxy is ready to take its traffic.
app.addContainerDependencies({ container: proxy, condition: ecs.ContainerDependencyCondition.HEALTHY });
```

(In practice you'd bake the Envoy config file into a custom image or mount it; that's omitted here.)

### The ambassador pattern

An **ambassador** is a sidecar with a specific job: it represents the application to the *outside world*, proxying **outbound** calls to remote services. The app talks to "payments" on `localhost` as if it were local; the ambassador handles service discovery, TLS, authentication, retries, timeouts and breaking, then forwards to the real endpoint. The Envoy example above *is* an ambassador. Ambassadors are especially handy for legacy apps you can't modify: you get modern resilience without touching their code.

### Sidecars beyond resilience

The sidecar pattern is used widely for features that support the main app without being part of its business logic:

- **Observability**: the CloudWatch agent or AWS Distro for OpenTelemetry collector as a sidecar to ship metrics and traces; **CloudWatch Application Signals** on ECS can be deployed with a sidecar agent ([post 16](16-observability.md)).
- **Log routing**: **FireLens** (a Fluent Bit sidecar) routes container logs to CloudWatch, S3, OpenSearch or third parties.
- **Security**: mTLS termination, secret refreshing, auth proxies.
- **Configuration**: fetching and refreshing config (the AWS AppConfig agent can run as a sidecar).

On **Lambda** there are no containers to sit beside, but **Lambda extensions** fill the same role: a companion process in the execution environment (for telemetry, secrets caching, the AppConfig agent) with its own lifecycle hooks. On **Kubernetes/EKS**, sidecars are first-class (native sidecar containers start before and stop after the main containers).

### Service meshes and ECS Service Connect

Once *every* service has a proxy sidecar, you need a way to configure all those proxies consistently. A **service mesh** is that: a **data plane** of sidecar proxies (usually Envoy) plus a **control plane** that pushes routing, retry, timeout, TLS and breaker policies to them. Istio and Linkerd are the best-known on Kubernetes.

On AWS:

- **AWS App Mesh** was AWS's managed Envoy mesh for ECS, EKS and EC2. AWS discontinued it (end of support on 30 September 2026), so don't start new designs on it.
- **Amazon ECS Service Connect** is the ECS-native replacement for service-to-service communication: you enable it on ECS services, and ECS injects and manages an Envoy-based proxy in each task, giving you service discovery by short name, load balancing, outlier detection, configurable timeouts and per-service traffic metrics in CloudWatch — without writing Envoy config. Check the Service Connect documentation for the current set of retry and timeout knobs; it deliberately exposes fewer than raw Envoy.
- On EKS, open-source meshes (Istio, Linkerd) or **Amazon VPC Lattice** (an application networking service that handles service-to-service connectivity, auth and routing without sidecars) are the common choices.

> **Q&A — Sidecar, ambassador or service mesh?**
>
> A **sidecar** is the general deployment pattern: a helper container beside the app, for any supporting concern (logs, metrics, proxying). An **ambassador** is a sidecar whose specific role is to proxy the app's **outbound** calls to remote services. A **service mesh** is a *fleet* of proxy sidecars plus a control plane that configures them all centrally. Sidecar is a shape; ambassador is a role; mesh is a platform.

> **Q&A — Resilience in a library or in a sidecar?**
>
> | | **Library** (tenacity, pybreaker, resilience4j, Polly) | **Sidecar proxy** (Envoy, Service Connect) |
> |---|---|---|
> | Languages | One per language, reimplemented | Language-agnostic |
> | Change a policy | Redeploy the app | Change proxy config (no app rebuild) |
> | Business awareness | Can tell "card declined" from "timeout", knows which operations are idempotent | Sees only HTTP/gRPC: status codes, resets, timeouts |
> | Overhead | None beyond the code | Extra hop (sub-millisecond on localhost), extra CPU/memory per task, more moving parts |
> | Works on Lambda | Yes | No (no sidecars; use the library or extensions) |
>
> Use the sidecar/mesh for uniform **transport-level** policy across a container fleet, and keep **business-level** resilience in code: idempotency keys, deciding which operations are safe to retry, fallbacks and degraded modes. A proxy that retries a non-idempotent `POST` because it saw a 503 can cause the very double-charge you were avoiding — configure proxy retries only for idempotent routes or ones protected by idempotency keys.

---

## Putting it together: Crumb & Co.'s resilient checkout

Here's how the patterns stack for one call path — placing an order that charges a card:

```mermaid
flowchart LR
    U[Customer app] -->|POST /orders\nIdempotency-Key| GW[API Gateway\nthrottling = rate limit]
    GW --> L[place-order Lambda\nreserved concurrency = bulkhead\ndeadline from context]
    L --> I[(Idempotency table\nconditional put + TTL)]
    L -->|breaker per dependency\n3 attempts, full jitter,\n2 s timeout| P[Payment provider\n+ downstream idempotency key]
    L -->|publish OrderPlaced| T((SNS / EventBridge))
    T --> Q[[SQS per consumer\nretries + DLQ]] --> K[kitchen, email, loyalty...]
    L -.breaker open.-> F[Fallback: queue order,\n'we'll confirm shortly']
```

1. The client generates an **idempotency key** once per checkout and retries the `POST` with it (with backoff and jitter) if the response is lost.
2. **API Gateway throttling** sheds excess load with fast 429s.
3. The Lambda function has **reserved concurrency**, so the analytics backfill can't starve checkout.
4. It **claims the key** in the idempotency table; repeats return the stored response.
5. It calls the payment provider with a **2 s timeout**, up to **3 attempts** with **full jitter**, within the remaining **deadline**, through a **circuit breaker**, passing a **downstream idempotency key**.
6. If the breaker is open, it **degrades**: accept the order as "payment pending" and queue it.
7. Everything non-essential (kitchen, email, loyalty) happens **asynchronously** via **fan-out to queues**, each with its own retries and DLQ — so their failures never affect checkout ([post 13](13-messaging-and-events.md)).

---

## Hands-on lab: an idempotent, retrying, circuit-broken order service

We'll build a `place-order` Lambda function that writes orders to DynamoDB with a home-made idempotency layer, plus a chaos switch that makes it fail before doing work or "lose" its response after doing it. Then a local Python client calls it with SDK timeouts, a custom retry loop with full jitter, and a pybreaker circuit breaker. You'll verify that:

- retries hide transient failures, and lost responses **don't** create duplicate orders;
- during a sustained outage the breaker opens and fails fast, then closes once the service recovers.

**Cost:** two on-demand DynamoDB tables and one Lambda function used for a few hundred requests — comfortably within the free tier, and well under $0.01 otherwise. Clean up at the end.

**Prerequisites:** AWS CLI v2 configured for `us-east-1`, Node.js 20+, the CDK CLI, a bootstrapped account ([post 08](08-infrastructure-as-code.md)), Python 3.10+.

### Step 1: Create the project

```bash
mkdir crumb-resilience && cd crumb-resilience
cdk init app --language typescript
mkdir lambda
python3 -m venv .venv && source .venv/bin/activate
pip install boto3 pybreaker
```

### Step 2: Write the function

`lambda/place_order.py`:

```python
import hashlib
import json
import os
import random
import time

import boto3
from botocore.exceptions import ClientError

ddb = boto3.resource("dynamodb")
orders = ddb.Table(os.environ["ORDERS_TABLE"])
idem = ddb.Table(os.environ["IDEMPOTENCY_TABLE"])

KEY_TTL_SECONDS = 24 * 3600      # how long we remember a key
LOCK_SECONDS = 30                # how long an IN_PROGRESS claim is honoured


class Retryable(Exception):
    """Transient failure: the client may retry with the same idempotency key."""


def handler(event, context):
    key = event["idempotencyKey"]
    order = event["order"]
    chaos = event.get("chaos", {})            # test-only knobs, not part of the fingerprint
    fingerprint = hashlib.sha256(json.dumps(order, sort_keys=True).encode()).hexdigest()
    now = int(time.time())

    # Simulated outage: fail before doing anything.
    if random.random() < chaos.get("failBefore", 0):
        raise Retryable("simulated outage (nothing was done)")

    # 1. Claim the key, unless someone already has it (or their claim expired).
    try:
        idem.put_item(
            Item={"idempotencyKey": key, "status": "IN_PROGRESS",
                  "fingerprint": fingerprint, "lockedUntil": now + LOCK_SECONDS,
                  "expiresAt": now + KEY_TTL_SECONDS},
            ConditionExpression="attribute_not_exists(idempotencyKey) OR "
                                "(#s = :inprog AND lockedUntil < :now)",
            ExpressionAttributeNames={"#s": "status"},
            ExpressionAttributeValues={":inprog": "IN_PROGRESS", ":now": now},
        )
    except ClientError as err:
        if err.response["Error"]["Code"] != "ConditionalCheckFailedException":
            raise
        existing = idem.get_item(Key={"idempotencyKey": key}, ConsistentRead=True)["Item"]
        if existing["fingerprint"] != fingerprint:
            return {"status": 422, "error": "idempotency key reused with a different order"}
        if existing["status"] == "COMPLETED":
            return {**json.loads(existing["response"]), "replayed": True}
        raise Retryable("an earlier attempt with this key is still in progress")

    # 2. Do the work. The order ID is derived from the key, so even this write is idempotent.
    order_id = "ord-" + hashlib.sha256(key.encode()).hexdigest()[:12]
    orders.put_item(Item={"orderId": order_id, **order, "createdAt": now})
    response = {"status": 201, "orderId": order_id}

    # 3. Record the outcome so retries get the same answer.
    idem.update_item(
        Key={"idempotencyKey": key},
        UpdateExpression="SET #s = :done, #r = :resp",
        ExpressionAttributeNames={"#s": "status", "#r": "response"},
        ExpressionAttributeValues={":done": "COMPLETED", ":resp": json.dumps(response)},
    )

    # Simulated lost response: the work is done, but the caller never hears about it.
    if random.random() < chaos.get("loseResponse", 0):
        raise Retryable("simulated lost response (order WAS created)")

    return response
```

(`status` and `response` are DynamoDB reserved words, hence the `#s`/`#r` placeholders.)

### Step 3: Define the stack

Replace `lib/crumb-resilience-stack.ts`:

```typescript
import { Stack, StackProps, Duration, RemovalPolicy, CfnOutput } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as lambda from 'aws-cdk-lib/aws-lambda';

export class CrumbResilienceStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    const orders = new dynamodb.Table(this, 'Orders', {
      partitionKey: { name: 'orderId', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
      removalPolicy: RemovalPolicy.DESTROY,          // lab only: delete data on cdk destroy
    });

    const idempotency = new dynamodb.Table(this, 'Idempotency', {
      partitionKey: { name: 'idempotencyKey', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
      timeToLiveAttribute: 'expiresAt',              // DynamoDB deletes expired keys for free
      removalPolicy: RemovalPolicy.DESTROY,
    });

    const fn = new lambda.Function(this, 'PlaceOrder', {
      runtime: lambda.Runtime.PYTHON_3_12,
      handler: 'place_order.handler',
      code: lambda.Code.fromAsset('lambda'),
      timeout: Duration.seconds(5),
      // In production, add reservedConcurrentExecutions (e.g. 50) as a bulkhead.
      environment: {
        ORDERS_TABLE: orders.tableName,
        IDEMPOTENCY_TABLE: idempotency.tableName,
      },
    });
    orders.grantWriteData(fn);
    idempotency.grantReadWriteData(fn);

    new CfnOutput(this, 'FunctionName', { value: fn.functionName });
    new CfnOutput(this, 'OrdersTableName', { value: orders.tableName });
  }
}
```

Deploy and export the outputs:

```bash
cdk deploy
export FUNCTION_NAME=CrumbResilienceStack-PlaceOrder...      # from the output
export ORDERS_TABLE=CrumbResilienceStack-Orders...
```

### Step 4: See idempotency by hand

Invoke twice with the same key:

```bash
cat > req.json <<'EOF'
{"idempotencyKey": "test-key-1", "order": {"cake": "carrot", "price": 30}}
EOF
aws lambda invoke --function-name "$FUNCTION_NAME" \
  --cli-binary-format raw-in-base64-out --payload file://req.json out.json && cat out.json
aws lambda invoke --function-name "$FUNCTION_NAME" \
  --cli-binary-format raw-in-base64-out --payload file://req.json out.json && cat out.json
```

The first prints `{"status": 201, "orderId": "ord-…"}`; the second the same plus `"replayed": true`. Now change the price to 35 in `req.json` and invoke again: you get the 422 "reused with a different order" — the fingerprint check.

### Step 5: Write the resilient client

`client.py`:

```python
import json
import os
import random
import sys
import time
import uuid

import boto3
import pybreaker
from botocore.config import Config

FN = os.environ["FUNCTION_NAME"]

# Transport level: short timeouts; the SDK retries throttling and network errors itself.
lam = boto3.client("lambda", region_name="us-east-1", config=Config(
    connect_timeout=2, read_timeout=8, retries={"mode": "standard", "max_attempts": 3}))


class RetryableError(Exception): ...
class PermanentError(Exception): ...


class LogStateChanges(pybreaker.CircuitBreakerListener):
    def state_change(self, cb, old_state, new_state):
        print(f"    [breaker] {old_state.name} -> {new_state.name}")


# Open after 5 consecutive failures, probe again after 10 s. Business errors don't count.
breaker = pybreaker.CircuitBreaker(fail_max=5, reset_timeout=10,
                                   exclude=[PermanentError], listeners=[LogStateChanges()])


@breaker
def invoke_once(payload):
    resp = lam.invoke(FunctionName=FN, Payload=json.dumps(payload).encode())
    body = json.loads(resp["Payload"].read())
    if "FunctionError" in resp:                       # the function raised; the SDK won't retry this
        if body.get("errorType") == "Retryable":
            raise RetryableError(body.get("errorMessage"))
        raise PermanentError(body)
    if body.get("status", 200) >= 400:
        raise PermanentError(body)
    return body


def place_order(order, chaos, max_attempts=5, base=0.1, cap=2.0, deadline_s=15):
    key = str(uuid.uuid4())                           # one key per logical order, reused on retries
    start = time.monotonic()
    for attempt in range(max_attempts):
        try:
            return invoke_once({"idempotencyKey": key, "order": order, "chaos": chaos})
        except pybreaker.CircuitBreakerError:
            raise                                     # open breaker: fail fast, don't retry
        except RetryableError as err:
            sleep = random.uniform(0, min(cap, base * 2 ** attempt))   # full jitter
            out_of_time = time.monotonic() - start + sleep > deadline_s
            if attempt == max_attempts - 1 or out_of_time:
                raise
            print(f"    attempt {attempt + 1} failed ({err}); retrying in {sleep:.2f}s")
            time.sleep(sleep)


def run(n, chaos_for):
    for i in range(n):
        chaos = chaos_for(i)
        try:
            result = place_order({"cake": random.choice(["carrot", "lemon", "chocolate"]), "n": i}, chaos)
            print(f"order {i}: OK {result}")
        except pybreaker.CircuitBreakerError:
            print(f"order {i}: FAST FAIL (breaker {breaker.current_state}) -> queue it for later")
        except Exception as err:
            print(f"order {i}: FAILED after retries: {err}")
        time.sleep(0.5)


if __name__ == "__main__":
    scenario = sys.argv[1] if len(sys.argv) > 1 else "flaky"
    if scenario == "flaky":      # 30% fail before work, 30% lose the response after work
        run(10, lambda i: {"failBefore": 0.3, "loseResponse": 0.3})
    elif scenario == "outage":   # hard down for the first 20 orders, then healthy
        run(40, lambda i: {"failBefore": 1.0} if i < 20 else {})
```

Note the layering: the **SDK** retries transport problems (throttling, network); **our loop** retries application-level `Retryable` errors, which the SDK can't see; the **breaker** wraps each attempt; and an open breaker is never retried. Each failure class has exactly one owner.

### Step 6: Run the flaky scenario

```bash
python client.py flaky
```

You'll see output like:

```
    attempt 1 failed (simulated lost response (order WAS created)); retrying in 0.07s
order 0: OK {'status': 201, 'orderId': 'ord-5c1f…', 'replayed': True}
    attempt 1 failed (simulated outage (nothing was done)); retrying in 0.04s
    attempt 2 failed (simulated outage (nothing was done)); retrying in 0.31s
order 1: OK {'status': 201, 'orderId': 'ord-9ad2…'}
...
```

Every order eventually succeeds. The `replayed: True` lines are the dangerous case — the order was created but the response lost — handled correctly. Now count orders. You should have exactly 10 from this run, plus the 1 from Step 4:

```bash
aws dynamodb scan --table-name "$ORDERS_TABLE" --select COUNT
```

Try disabling idempotency in your head: every `replayed` line would have been a duplicate cake.

### Step 7: Run the outage scenario

```bash
python client.py outage
```

Watch the breaker work:

```
    attempt 1 failed (simulated outage (nothing was done)); retrying in 0.09s
    ...
    [breaker] closed -> open
order 0: FAST FAIL (breaker open) -> queue it for later
order 1: FAST FAIL (breaker open) -> queue it for later      <- returns instantly, no network call
...
    [breaker] open -> half-open                               <- after 10 s, one trial call
    [breaker] half-open -> open                               <- still down
...
    [breaker] open -> half-open
    [breaker] half-open -> closed                             <- service recovered (order >= 20)
order 27: OK {...}
```

The first order burns its retries and trips the breaker; subsequent orders fail in microseconds instead of seconds, without touching the struggling service; every 10 seconds one probe tests recovery; once the service is healthy the breaker closes and traffic resumes. In a real system, the "FAST FAIL" branch would be your graceful degradation — queue the order and tell the customer you'll confirm shortly.

(Exact output varies run to run because of the randomness — that's jitter doing its job.)

### Step 8: Clean up

```bash
cdk destroy
deactivate
```

Both tables (with `RemovalPolicy.DESTROY`) and the function are deleted. Delete the function's CloudWatch log group too if you like (`/aws/lambda/<function name>`).

---

## Production checklist and anti-patterns

**Checklist**

- [ ] Every remote call has an explicit connect and read timeout, derived from measured latency, nested within the caller's deadline.
- [ ] Retries: only for transient errors, capped exponential backoff with jitter, small max attempts, overall deadline, at **one** layer, with a retry budget (SDK `standard` mode for AWS calls).
- [ ] Every operation that can be retried — by you, an SDK, a queue or a user — is idempotent: natural idempotency, idempotency keys with a conditional-write dedupe store and TTL, deterministic IDs, downstream keys.
- [ ] One circuit breaker per dependency, counting only real failures, with state changes logged as metrics and alarms.
- [ ] Bulkheads: separate pools/concurrency for critical vs non-critical work (reserved concurrency, per-queue max concurrency, separate services/cells).
- [ ] Load shedding and throttling at the edge; queue backlogs alarmed by age.
- [ ] A defined degraded mode for each dependency; static stability for control-plane dependencies.
- [ ] Transport policy in a sidecar/Service Connect where a container fleet benefits; business-aware resilience in code.
- [ ] Test it: inject failures (latency, errors, dropped responses) in staging — **AWS Fault Injection Service (FIS)** can inject faults into EC2, ECS, EKS, RDS and Lambda — and verify the behaviour you designed.

**Anti-patterns**

| Anti-pattern | Why it hurts |
|---|---|
| Default 60 s timeouts everywhere | One slow dependency ties up every thread/concurrency slot |
| Retrying 4xx and business errors | Wasted work that can't succeed, plus misleading metrics |
| Retries without jitter | Synchronized retry waves re-create the overload |
| Retries at every layer | Multiplicative amplification during outages |
| Retrying non-idempotent operations (or letting a proxy do it) | Double charges, duplicate orders |
| New idempotency key per attempt | Defeats idempotency entirely |
| Checking for a key, then writing it later (no conditional write) | Two concurrent attempts both "win" |
| A breaker that trips on 404s / validation errors | Healthy dependency cut off by callers' own bad requests |
| One breaker / one connection pool for all dependencies | One failure spreads to everything |
| Deep health checks on shared dependencies | One database blip removes every instance from the load balancer |
| Treating the circuit breaker as the fix | It limits damage; you still need alarms, fallbacks and the actual repair |

---

## How this connects to the rest of the series

- [Post 13](13-messaging-and-events.md) provides the asynchronous plumbing — queues, DLQs, fan-out — that turns many synchronous failure problems into "the message waits and is retried".
- [Post 15](15-distributed-transactions-sagas.md) continues with patterns for keeping data consistent across services when steps fail: the transactional outbox (publishing reliably), event sourcing, and sagas with compensating transactions, orchestrated with Step Functions (whose `Retry`/`Catch` you saw above).
- [Post 16](16-observability.md) shows how to see these patterns working: retry and breaker metrics, alarms, traces that reveal retry amplification.
- [Post 17](17-scaling-and-load-balancing.md) covers load balancers, health checks and Auto Scaling — the infrastructure half of availability.
- [Post 06](06-containers.md) explains ECS tasks and task definitions, where sidecars live; [post 07](07-serverless-and-microservices.md) covers Lambda's concurrency model behind the bulkhead discussion.

## References

- Amazon Builders' Library: [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- Amazon Builders' Library: [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- Amazon Builders' Library: [Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/) and [Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/)
- Amazon Builders' Library: [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- AWS Architecture Blog: [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- AWS Prescriptive Guidance, Cloud design patterns: [Introduction](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/introduction.html), [Retry with backoff](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/retry-backoff.html), [Circuit breaker](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/circuit-breaker.html)
- boto3 guide: [Retries](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/retries.html)
- AWS SDKs and Tools Reference Guide: [Retry behavior](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html)
- Powertools for AWS Lambda (Python): [Idempotency](https://docs.powertools.aws.dev/lambda/python/latest/utilities/idempotency/)
- Amazon ECS Developer Guide: [Service Connect](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-connect.html)
- Amazon CloudWatch: [Application Signals on Amazon ECS with the sidecar strategy](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Application-Signals-ECS-Sidecar.html)
- AWS Fault Injection Service: [What is AWS FIS?](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html)
- AWS Well-Architected Framework: [Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- Microsoft Azure Architecture Center: [Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) (Retry, Circuit Breaker, Bulkhead, Sidecar, Ambassador)
- Envoy documentation: [Circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking) and [Outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier)
- Chris Richardson, *Microservices Patterns*, chapter 3 (handling partial failure, circuit breakers) and chapter 11 (developing production-ready services).
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 8 "The Trouble with Distributed Systems" (unreliable networks, timeouts, partial failure) and chapter 11 (idempotence and exactly-once semantics).
- Michael T. Nygard, *Release It!* (2nd ed.) — origin of the circuit breaker and bulkhead patterns as stability patterns.
