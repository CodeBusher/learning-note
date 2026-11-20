# Serverless Computing, AWS Lambda and Microservices: From Zero to Production

This post is for programmers who have never used AWS and want to really understand serverless computing: what AWS Lambda actually does when your code runs, how it scales and fails, what it costs, how to put an HTTP API in front of it with API Gateway, and how all of this fits into a **microservice architecture**. By the end you'll be able to build and wire up Lambda functions from the command line, reason about cold starts, concurrency and retries the way a specialist does, and choose between EC2, containers and Lambda for a given workload with your reasons written down.

## TL;DR

- **Serverless** is a business and operating model, not a new kind of hardware: AWS still runs your code on servers, but *it* provisions, patches, scales and pays for idle capacity, and you pay per request and per millisecond of run time. If nothing happens, you pay (almost) nothing.
- **AWS Lambda** runs a function (a **handler**) in response to an **event**. Each copy of your function lives in an **execution environment** (a Firecracker microVM). The first request to a new environment pays a **cold start** (download code, start runtime, run your init code); later requests reuse the warm environment. One environment handles **one request at a time**, so **concurrency ≈ requests per second × average duration**.
- Lambda is invoked in three ways, and each has its own retry and error behaviour: **synchronous** (caller waits: API Gateway, SDK calls), **asynchronous** (Lambda queues the event and retries: S3, SNS, EventBridge), and **event source mappings** (Lambda polls: SQS, Kinesis, DynamoDB Streams). Every event can be delivered more than once, so handlers must be **idempotent**.
- Hard limits shape the design: **15 minutes** max per invocation, **128 MB–10,240 MB** memory (CPU scales with memory, up to 6 vCPUs), **6 MB** synchronous payloads, 250 MB unzipped code (10 GB as a container image). Long, heavy or stateful work belongs on containers or EC2.
- **API Gateway** turns Lambda functions into HTTP APIs (choose **HTTP API** for most new work, **REST API** when you need its extra features). Two separate permission questions always exist: the **execution role** (what the function may do) and the **resource-based policy** (who may invoke the function).
- A **microservice architecture** splits an application into independently deployable services, each owning one business capability *and its own data*, talking over APIs (synchronous) or events (asynchronous). It buys independent scaling, deployment, failure isolation and team ownership, at the price of distributed-systems complexity. Draw boundaries around business capabilities, not around "one function each".
- Rough compute guide: **Lambda** for event-driven, spiky or low-traffic work under 15 minutes; **containers** (ECS/EKS, often on Fargate) for long-running services and steady traffic, and as the sensible default for most new services; **EC2** when you need control of the OS, special hardware, or you're running software that can't be containerised.

---

## The problem serverless solves

Our running example is **Crumb & Co.**, a bakery that takes custom cake orders online: customers upload a photo of the cake they want, and bakers see the list of requests. Imagine you run its backend on a virtual machine (an **EC2 instance**, covered in [the EC2 post](05-compute-ec2.md)). Look at what you're actually paying for and doing:

- **You pay for capacity, not for work.** EC2 bills per second for the instance size you chose, whether it handles 10,000 orders or zero. Crumb & Co. gets most of its orders between 7 p.m. and 10 p.m. and almost none at 4 a.m., but the machine costs the same all night.
- **You do capacity planning.** Too small, and the site falls over on the Saturday before Mother's Day. Too big, and you burn money the other 364 days. To save money you might turn instances off at night or switch to a smaller size when traffic is low. That's operational work, and it's easy to get wrong.
- **You run an operating system.** Security patches, disk filling up with logs, the SSH key the last contractor never handed back, the Python version that's three years out of date: all yours.
- **You build availability yourself.** One instance in one data centre is a single point of failure. Two instances in two Availability Zones plus a load balancer is resilient, and doubles the idle cost.

None of this is *the bakery's business*. The business logic is "when a photo arrives, record the order". Everything else is undifferentiated heavy lifting.

Cloud providers noticed that many workloads look like this: short bursts of work triggered by something happening, with long quiet gaps. So they offered a different deal.

### What "serverless" means

**Serverless computing** is a model where the cloud provider runs and scales the servers for you and charges for what your code actually uses (per request and per unit of run time), not for the machines it runs on. You hand over code; the provider decides where and on how many machines it runs.

The name is misleading on purpose, for marketing: there are absolutely still servers. Lambda functions run on fleets of physical machines in AWS data centres. What disappears is *your* relationship with them. You never pick an instance type, never patch an OS, never decide how many to run. A practical definition that most practitioners use has four parts:

1. **No servers to manage**: no OS, no instance types, no capacity planning.
2. **Scales automatically**, from zero to thousands of copies and back.
3. **Pay for value**: billed per request and per unit of compute time, with no charge for idle time (or very little).
4. **Built-in high availability**: the service already spreads across Availability Zones.

There is surprisingly little *new technology* in this. The innovation is mostly the business model and the operational packaging: the provider pools many customers' bursty workloads onto shared hardware, keeps it busy, and sells you slices of it by the millisecond.

Serverless is also broader than compute. AWS considers many services serverless by this definition:

| Category | Serverless service | Covered in |
|---|---|---|
| Compute (functions) | **AWS Lambda** | this post |
| Compute (containers) | **AWS Fargate** (runs containers without you managing EC2 hosts) | [containers](06-containers.md) |
| HTTP front door | **Amazon API Gateway**, Lambda function URLs | this post |
| Storage | Amazon S3 | [storage](03-storage-s3-ebs-efs.md) |
| Database | Amazon DynamoDB, Aurora Serverless v2 | [DynamoDB](10-nosql-dynamodb.md), [RDS](09-relational-databases-rds.md) |
| Messaging and events | SQS, SNS, EventBridge | [messaging](13-messaging-and-events.md) |
| Workflow | AWS Step Functions | [sagas](15-distributed-transactions-sagas.md) |

A fully serverless application chains these together, so that nothing at all runs, or costs, when there are no customers.

> **Q&A — Is "serverless" the same as "Lambda"?**
>
> No. Lambda is AWS's serverless *function* service, the best-known example. But "serverless" describes any service where you don't manage servers and pay for usage: Fargate runs containers serverlessly, DynamoDB is a serverless database, S3 is serverless storage. Conversely, some things people casually call serverless aren't fully: Fargate bills while a task is running even if it's idle, so it's "serverless" in the "no servers to manage" sense, not in the "scale to zero" sense. When someone says serverless, ask which of the four properties they mean.

> **Q&A — Serverless or PaaS (like Elastic Beanstalk or Heroku)?**
>
> A **Platform as a Service (PaaS)** such as AWS Elastic Beanstalk also hides servers: you upload an application and the platform deploys it. The difference is the unit of scaling and billing. A PaaS runs your *application* as long-lived processes on instances you pay for by the hour, even when idle; you still choose instance sizes and a minimum count. Serverless functions run per *event*, scale to zero, and bill by the millisecond. Elastic Beanstalk, in fact, just creates and manages EC2 instances, load balancers and Auto Scaling groups for you, and you can see and pay for all of them.

---

## Event-driven programming: the mental model behind Lambda

Lambda is built on an old idea from GUI and JavaScript programming: **event-driven programming**. Instead of a program that runs from top to bottom, you write small pieces of code that run *when something happens*. Every event-driven system has three parts:

| Element | In a browser | In AWS Lambda |
|---|---|---|
| **Event source**: something that produces events | A button | S3 (an object was created), SQS (a message arrived), EventBridge (it's 9 a.m.), API Gateway (an HTTP request arrived)… |
| **Event handler** (callback): code that reacts | `function onClick(e) {…}` | Your Lambda **handler** function |
| **Handler registration**: connecting the two | `button.addEventListener("click", onClick)` | A **trigger** / notification configuration, or an **event source mapping**, plus permission |

```
 event source            registration                    handler
 ┌──────────┐   "object created"   ┌─────────────────┐   event (JSON)   ┌──────────────────┐
 │ S3 bucket│ ───────────────────► │ notification /   │ ───────────────► │ def handler(     │
 └──────────┘                      │ trigger config   │                  │   event, context)│
                                   └─────────────────┘                  └──────────────────┘
```

Many sources can produce events for Lambda. A few you'll meet constantly:

- **S3** emits events when objects are created, deleted, restored, and so on.
- **DynamoDB Streams** emits a record for every insert, update and delete on a table.
- **SQS** (queues) and **SNS** (publish/subscribe topics) carry messages between services. See [the messaging post](13-messaging-and-events.md).
- **Amazon EventBridge** routes events between AWS services, SaaS apps and your own code, and can fire events **on a schedule** ("every day at 6 a.m."), which is how you run a Lambda function on a timer. (EventBridge **Scheduler** is the newer, more capable scheduling service; EventBridge **rules** with schedule expressions still work.)
- **API Gateway** and **Lambda function URLs** turn HTTP requests into events, which lets you call a function synchronously, like a normal API.

How you register a handler depends on the source. If the source has **built-in Lambda support** (S3, SNS, SQS, DynamoDB Streams, API Gateway…), you configure it there or in Lambda's "Add trigger" screen. If it doesn't, you usually route its events through **EventBridge**, which most AWS services already publish to.

---

## AWS Lambda from zero

**AWS Lambda** is a service that runs your code in response to events, without you provisioning or managing servers. The code plus its configuration is called a **Lambda function**. Every function has:

- **Code**: a ZIP file (or a container image) containing your handler and its dependencies.
- **A runtime**: the language environment, for example `python3.13`, `nodejs22.x`, `java21`, or `provided.al2023` for custom runtimes (Go, Rust and others compile to a binary that runs on it).
- **A handler name**: which function in your code to call, written `file.function`, e.g. `app.lambda_handler`.
- **Memory size**: 128 MB to 10,240 MB. This is the one performance knob, because **CPU and network bandwidth are allocated in proportion to memory** (at about 1,769 MB you get the equivalent of one full vCPU; at 10,240 MB, up to 6 vCPUs).
- **Timeout**: how long one invocation may run, from 1 second up to **900 seconds (15 minutes)**. The default is 3 seconds, a frequent cause of "it works locally" surprises.
- **An execution role**: an IAM role the function assumes, which decides what AWS APIs your code may call. See [IAM](02-iam.md).
- **Architecture**: `x86_64` or `arm64` (AWS Graviton). Arm is cheaper per GB-second and often faster; use it unless a dependency forbids it.
- Optional: environment variables, layers, VPC settings, ephemeral storage size (`/tmp`, 512 MB–10,240 MB), and more.

### The handler

Here is the shape of a Python handler:

```python
import json

def lambda_handler(event, context):
    # event: a dict, the JSON payload describing what happened
    # context: runtime info about this invocation
    print(f"request id {context.aws_request_id}, "
          f"{context.get_remaining_time_in_millis()} ms left")
    return {"ok": True}
```

- **`event`** is the input. Its shape depends entirely on the source: an S3 event contains `Records[].s3.bucket.name` and `Records[].s3.object.key`; an API Gateway event contains the HTTP method, path, headers and body; a scheduled EventBridge event contains `time` and `detail-type`. There's no universal schema, so the AWS docs for each integration show sample events, and the console's **Test** tab has templates for them.
- **`context`** carries metadata: `aws_request_id` (unique per invocation, great for logs), `function_name`, `memory_limit_in_mb`, and `get_remaining_time_in_millis()` (check it in long loops to stop cleanly before the timeout).
- The **return value** goes back to the caller for synchronous invocations (for API Gateway it must describe an HTTP response). For asynchronous invocations it's discarded unless you configure a destination.
- Anything you `print` or log goes to **Amazon CloudWatch Logs**, in a log group named `/aws/lambda/<function-name>`, one **log stream** per execution environment. See [observability](16-observability.md).

### What the Python runtime gives you, and what it doesn't

The managed Python runtime includes the standard library **and the AWS SDK (boto3)**. It does **not** include third-party packages like `requests`, `pydantic` or `numpy`. Those you must ship yourself: inside your ZIP file, in a **layer**, or by using a container image. Also, the bundled boto3 version is whatever AWS last updated it to, which can change under you; for production, package your own pinned boto3 version so behaviour doesn't shift without a deploy.

### Code initialisation: outside the handler vs inside it

Code at module level (outside the handler) runs **once per execution environment**, during the init phase. Code inside the handler runs **on every invocation**. This distinction matters a lot:

```python
import os
import boto3

# Runs once per execution environment (during a cold start).
s3 = boto3.client("s3")                      # reuse TCP/TLS connections
BUCKET = os.environ["RECEIPTS_BUCKET"]

def lambda_handler(event, context):
    # Runs on every invocation.
    s3.put_object(Bucket=BUCKET, Key="hello.txt", Body=b"hi")
```

Creating SDK clients, loading configuration, opening database connections and loading ML models belong outside the handler, so that warm invocations reuse them. Per-request state (the current user, the current order) must stay *inside* the handler. Global variables survive between invocations in the same environment, which is a classic source of bugs where one customer's data leaks into the next request.

---

## How Lambda works under the hood

### Execution environments and Firecracker

When Lambda needs to run your function, it creates an **execution environment**: an isolated, secure sandbox containing the runtime, your code, its memory and its `/tmp` storage. Each execution environment is a lightweight virtual machine called a **Firecracker microVM**. Firecracker is an open-source virtual machine monitor AWS built specifically for Lambda and Fargate: it uses the Linux KVM hypervisor but strips the virtual hardware down to almost nothing (no BIOS, no PCI bus, no USB), so a microVM boots in around 125 ms and uses a few megabytes of overhead. That's how AWS can pack thousands of microVMs from many different customers onto one physical "worker" host while keeping hardware-level isolation between them.

```
 Physical Lambda worker host (bare-metal EC2 hardware, Nitro)
 ┌──────────────────────────────────────────────────────────────────┐
 │  Host OS + KVM                                                    │
 │  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐            │
 │  │ Firecracker   │ │ Firecracker   │ │ Firecracker   │   … many   │
 │  │ microVM       │ │ microVM       │ │ microVM       │            │
 │  │  guest kernel │ │  guest kernel │ │  guest kernel │            │
 │  │  runtime      │ │  runtime      │ │  runtime      │            │
 │  │  your code    │ │  other code   │ │  your code    │            │
 │  │  (fn A, env1) │ │ (customer B)  │ │  (fn A, env2) │            │
 │  └───────────────┘ └───────────────┘ └───────────────┘            │
 └──────────────────────────────────────────────────────────────────┘
```

A key rule: **one execution environment processes one invocation at a time.** If 50 requests arrive at the same moment, Lambda needs 50 environments. Environments are reused for later requests, but never shared concurrently. (The newer Lambda Managed Instances option, which runs functions on EC2 capacity in your account, relaxes this; the standard model described here is what you get by default.)

### The lifecycle: Init, Invoke, Shutdown

Every execution environment goes through three phases:

```mermaid
sequenceDiagram
    participant L as Lambda service
    participant E as Execution environment
    L->>E: Create microVM, download code (cold start)
    Note over E: INIT phase<br/>start extensions, start runtime,<br/>run module-level code (≤10 s)
    L->>E: Invoke(event 1)
    Note over E: INVOKE phase<br/>run handler (≤ timeout)
    E-->>L: response 1
    Note over E: frozen while idle
    L->>E: Invoke(event 2)  (warm start: no init)
    E-->>L: response 2
    Note over E: idle for a while…
    L->>E: SHUTDOWN (environment discarded)
```

1. **Init.** Lambda creates the environment, downloads your code, starts any extensions, starts the language runtime, and runs your module-level code. This has its own limit of 10 seconds (on-demand functions). If init takes longer, Lambda retries it during the first invocation under the function's normal timeout.
2. **Invoke.** Lambda calls your handler with the event. After the handler returns, the environment is **frozen**: its processes are paused. Any background thread you started, any unflushed log buffer, any un-awaited promise just stops. It resumes ("thaws") only when the next event arrives. So **finish all work before returning**; don't fire-and-forget.
3. **Shutdown.** After some period of inactivity (not documented, and not something to depend on, typically minutes), or when AWS replaces hosts or updates the runtime, Lambda shuts the environment down. Environments also get recycled periodically even under steady traffic.

### Cold starts and warm starts

A **cold start** is an invocation that has to wait for a new execution environment to go through the Init phase. A **warm start** reuses an existing, idle environment and skips straight to Invoke.

Where cold-start time goes:

| Step | Who controls it | Typical cost |
|---|---|---|
| Create microVM, place on a worker | AWS | Small |
| Download and unpack your code | You (package size) | Grows with package size |
| Start the runtime | Runtime choice | Python/Node fast; JVM and .NET slower |
| Run your init code (imports, clients, models) | You | Often the largest part |

For a small Python or Node.js function, a cold start usually adds a few hundred milliseconds; heavy frameworks, big ML libraries or the JVM can push it to seconds. In steady production traffic, cold starts typically affect well under 1% of requests, because environments are reused. They hurt most for low-traffic functions (every request may be cold) and in sudden spikes (many new environments at once).

How to reduce them, in order of how often they help:

1. **Do less at init.** Import only what you need; lazy-load rarely used libraries; avoid giant dependency trees. Measure with the `Init Duration` field in the `REPORT` log line.
2. **Give the function more memory.** More memory means more CPU, which speeds up init and the handler alike. Often this costs *nothing extra*, because the function finishes proportionally faster.
3. **Keep the package small.** Strip tests, docs and unused dependencies.
4. **Use SnapStart** (available for Java, Python and .NET runtimes at the time of writing): Lambda runs init once when you publish a version, takes a Firecracker snapshot of the initialised memory and disk, and restores new environments from that snapshot. Be careful with anything that must be unique per environment (random seeds, connections, credentials cached at init), since every restored environment starts from the same snapshot; the runtimes provide hooks to refresh such state after restore.
5. **Use provisioned concurrency** for latency-critical paths (see below). It keeps a number of environments initialised and ready, so requests up to that level never see a cold start. You pay for it whether used or not.

Old advice to "keep functions warm" by pinging them every few minutes is mostly obsolete: it keeps one environment warm, which doesn't help with concurrent spikes. Use provisioned concurrency if you truly need guaranteed warm capacity.

> **Q&A — Cold start or slow handler?**
>
> Look at the `REPORT` line Lambda writes to CloudWatch Logs after every invocation. It shows `Duration` (handler time), `Billed Duration`, `Max Memory Used`, and, only on cold starts, `Init Duration`. If `Init Duration` is large, the problem is startup (imports, package size, runtime); if `Duration` is large, the problem is your handler or what it calls (a slow database, a downstream API). The fixes are completely different, so check before optimising.

### Concurrency: the number that governs everything

**Concurrency** is the number of invocations being processed at the same moment, which equals the number of execution environments busy right now. Because each environment handles one request at a time, you can estimate it with Little's law:

```
concurrency ≈ requests per second × average duration (seconds)
```

If Crumb & Co.'s order API gets 200 requests per second and each takes 250 ms, it needs about 200 × 0.25 = **50** concurrent environments. If a slow database makes each request take 2 seconds, the same traffic needs 400. This is why a slow downstream dependency can suddenly exhaust your concurrency: **latency multiplies concurrency.**

The limits and controls:

- **Account concurrency quota**: by default 1,000 concurrent executions per account **per Region**, shared by *all* functions in that Region (new accounts may start with a lower value until they build usage history). It's a soft limit; you can request increases to tens of thousands.
- **Scaling rate**: each function can add up to 1,000 new concurrent environments every 10 seconds (at the time of writing). Scaling is fast but not instantaneous; a huge, sudden spike still sees some throttling or cold starts.
- **Reserved concurrency** (per function): carves a fixed amount out of the account pool for one function. It both *guarantees* that function can always reach that level and *caps* it there. Two classic uses: protect a critical function from being starved by a noisy neighbour, and protect a fragile downstream (a small relational database that can only handle 50 connections) by capping the function at 50. Setting it to **0** stops all invocations, a handy emergency off switch.
- **Provisioned concurrency** (per version or alias): pre-initialised environments that are always ready, eliminating cold starts up to that number. It's billed per hour whether used or not, at a lower per-GB-second rate when used. It can be scaled on a schedule or with Application Auto Scaling.

When a function hits its limit, Lambda **throttles**: it refuses to start the invocation. What happens next depends on how it was invoked (next section): a synchronous caller gets an HTTP 429 `TooManyRequestsException`; asynchronous events are retried for up to 6 hours; queue messages stay in the queue.

> **Q&A — Reserved concurrency or provisioned concurrency?**
>
> | | Reserved concurrency | Provisioned concurrency |
> |---|---|---|
> | What it is | A slice of the account quota dedicated to one function | Pre-initialised, always-warm environments |
> | Solves | Starvation by other functions; overloading a downstream (it's also a cap) | Cold-start latency |
> | Cost | Free | Paid per hour, even if idle |
> | Applies to | The whole function | A published version or alias |
>
> They're independent and are often combined: reserve 100 for a payment function so it can always run, and provision 20 so its first 20 concurrent requests never see a cold start.

### Three ways to invoke a function

This is the single most important thing to understand about Lambda in production, because retries, error handling, ordering and scaling all differ.

```mermaid
flowchart LR
    subgraph Sync["Synchronous (RequestResponse)"]
      A1[API Gateway / SDK / function URL] -->|waits for result| F1[Function]
    end
    subgraph Async["Asynchronous (Event)"]
      A2[S3 / SNS / EventBridge] -->|202 Accepted| Q[(Lambda's internal queue)] --> F2[Function]
      F2 -.on failure, after retries.-> D[Destination or DLQ]
    end
    subgraph ESM["Event source mapping (poll-based)"]
      S[(SQS / Kinesis / DynamoDB Streams / Kafka)] <-->|Lambda pollers read batches| F3[Function]
    end
```

**1. Synchronous invocation.** The caller sends the event and waits for the result. API Gateway, function URLs, Application Load Balancers, Cognito triggers and a plain `invoke` call with the SDK (`InvocationType="RequestResponse"`, the default) work this way.
- Errors come straight back to the caller. **Lambda does not retry**; the caller decides (and the AWS SDKs do retry some errors such as throttling automatically, which can surprise you).
- Payload limit: 6 MB request and 6 MB response (response streaming, supported mainly for Node.js and custom runtimes, allows larger, streamed responses).

**2. Asynchronous invocation.** The caller hands the event to Lambda and immediately gets back `202 Accepted`. Lambda puts the event in an **internal queue** and a separate poller invokes your function. S3 notifications, SNS, EventBridge, CloudWatch Logs subscriptions and SDK calls with `InvocationType="Event"` work this way.
- On a function error, Lambda **retries twice by default** (configurable 0–2), with delays between attempts. If the function is throttled, Lambda keeps retrying with backoff for up to the **maximum event age** (default and maximum 6 hours, configurable down to 60 seconds).
- When it finally gives up, it can send the event to an **on-failure destination** (an SQS queue, SNS topic, another Lambda function, an EventBridge bus, or an S3 bucket) or to a legacy **dead-letter queue (DLQ)**. Without one, the event is silently dropped, except for a metric. **Always configure a failure destination for async functions that matter.**
- **On-success destinations** let you chain a result to the next step without writing that code.
- Payload limit is smaller than synchronous: 1 MB at the time of writing (it was 256 KB for many years).
- Delivery is **at least once**: even without errors, the internal queue can occasionally deliver an event twice.

**3. Event source mappings (poll-based).** For streams and queues, nobody "pushes" to Lambda. Instead, Lambda runs pollers on your behalf that read from the source in batches and invoke your function synchronously with each batch. The mapping (an **event source mapping**, ESM) is a Lambda resource you create, and the *function's execution role* needs permission to read the source. Sources: SQS, Kinesis Data Streams, DynamoDB Streams, Amazon MSK and self-managed Kafka, Amazon MQ, and DocumentDB change streams.
- **Queues (SQS)**: on error the messages become visible again after the queue's **visibility timeout** and are retried, eventually moving to the queue's own DLQ after its `maxReceiveCount`. Use **partial batch responses** (`ReportBatchItemFailures`) so that one bad message doesn't make the whole batch retry. Set the queue's visibility timeout to at least six times the function timeout. You can cap how many concurrent invocations a queue drives with the mapping's **maximum concurrency** setting.
- **Streams (Kinesis, DynamoDB Streams)**: records are processed **in order per shard**, one batch at a time per shard. A failing batch **blocks its shard** and is retried until it succeeds or the records expire, unless you configure a maximum retry count, record age, **bisect batch on error**, and an on-failure destination. The `IteratorAge` metric tells you how far behind you are. The **parallelization factor** (up to 10) lets one shard drive several concurrent invocations while keeping per-key ordering.

| | Synchronous | Asynchronous | Event source mapping |
|---|---|---|---|
| Who waits | Caller | Nobody | Lambda's pollers |
| Retries by Lambda | None | 2 (configurable), + throttle retries up to 6 h | Until success/expiry or your configured limits |
| Where failures go | Back to caller | Destination / DLQ | Queue's DLQ, or ESM on-failure destination |
| Ordering | N/A | Not guaranteed | Per shard (streams) or FIFO group (SQS FIFO) |
| Permissions model | Caller needs `lambda:InvokeFunction` (resource-based policy) | Source needs permission via resource-based policy | Function's **execution role** reads the source |
| Examples | API Gateway, ALB, SDK | S3, SNS, EventBridge | SQS, Kinesis, DynamoDB Streams, Kafka |

> **Q&A — S3 → Lambda directly, or S3 → SQS → Lambda?**
>
> A direct S3 notification is an **asynchronous** invocation: simple, but you get 2 retries and then a destination at best, and no control over the pace. Putting an SQS queue in between gives you a durable buffer (messages wait for up to 14 days), batching, a controllable processing rate (maximum concurrency), and a DLQ you can inspect and redrive. For anything business-critical, like Crumb & Co.'s order intake, the queue is usually worth the extra piece. Many teams now route S3 events through EventBridge as well, which allows richer filtering and multiple targets.

### Idempotency: because "at least once" means "sometimes twice"

Every invocation path above can deliver the same event more than once: async retries, SQS redelivery, stream retries, SDK retries on a timeout. Lambda gives you **at-least-once** delivery, never exactly-once. Your handler must therefore be **idempotent**: running it twice with the same event must have the same effect as running it once.

For Crumb & Co., "send the baker a notification for order 1234" must not produce two notifications; "charge the customer for order 1234" absolutely must not charge twice. Standard techniques: use a natural unique key (the order ID, the S3 object key plus version ID, the SQS message ID) and record "already processed" in DynamoDB with a conditional write; make writes upserts instead of inserts; and use the idempotency utility in **Powertools for AWS Lambda**, which implements exactly this. The full story is in [resilience patterns](14-resilience-patterns.md).

### Recursive loops

A classic, expensive Lambda mistake: a function triggered by "object created in bucket X" that writes its output *to bucket X*. Each write triggers another invocation, forever, at Lambda's scaling rate. Lambda has recursive-loop detection that stops some such loops (involving Lambda, SQS, SNS and S3) after a number of repetitions, but don't rely on it: write outputs to a different bucket, or at minimum filter the trigger by a prefix that the output never uses (`uploads/` in, `receipts/` out). The lab below does exactly that.

### Two kinds of permission: execution role vs resource-based policy

Every Lambda integration involves two directions of trust, and confusing them is the most common beginner error:

- **Execution role** (identity-based): what *the function* is allowed to do when it runs. "This function may `s3:PutObject` into the receipts bucket and write logs." Lambda assumes this role and hands temporary credentials to your code automatically; boto3 picks them up from environment variables.
- **Resource-based policy** (the function policy): who is allowed to *invoke* the function. "The S3 service may invoke this function, but only for events from bucket `crumb-uploads` in account 123456789012." You add statements with `aws lambda add-permission`.

> **Q&A — Execution role or resource-based policy?**
>
> Ask which way the arrow points. **Function → something** (read S3, write DynamoDB, read an SQS queue via an event source mapping): the **execution role**. **Something → function** (S3, SNS, EventBridge rules, API Gateway invoking it): the function's **resource-based policy**. This explains a classic console surprise: if you add an S3 trigger from the **Lambda** console, Lambda adds the resource-based policy statement for you, because the Lambda console is allowed to change the function. If you configure the same event notification from the **S3** console, S3 may fail with "Unable to validate the following destination configurations", because nothing has granted S3 permission to invoke the function, and the S3 console doesn't edit Lambda's policy for you. Always scope these statements with `SourceArn` and `SourceAccount` so that only *your* bucket can trigger your function (the "confused deputy" protection described in [IAM](02-iam.md)).

### Deployment packages, layers and container images

You can ship code three ways:

1. **ZIP file**: up to 50 MB zipped if uploaded directly (larger ZIPs go via S3), and **250 MB unzipped** including all layers. Best for most functions.
2. **Layers**: a **layer** is a separate ZIP of shared code or dependencies that Lambda extracts into `/opt` in the execution environment. A function can use up to **5 layers**, and they count toward the 250 MB unzipped limit. For Python, put packages under a top-level `python/` folder in the layer ZIP so they land in `/opt/python`, which is on `sys.path`. Layers are versioned and immutable; a function references a specific layer version ARN. They're declared compatible with specific runtimes and architectures, so a layer built with compiled code for `x86_64` and Python 3.12 can break on `arm64` or Python 3.13. Build dependencies for the Lambda platform, not your laptop (the lab shows how).
3. **Container images**: up to **10 GB**, stored in Amazon ECR, built from AWS-provided base images (or any image that implements the Lambda Runtime API). Useful for large dependencies (ML libraries) or when your team already has a container build pipeline. The image still runs as a Lambda function with all the same limits; it is not a long-running container. See [containers](06-containers.md).

> **Q&A — Layer or just bundle the dependencies?**
>
> Layers look like a neat way to share code, but they have costs: versions to track across functions, no dependency resolution between layer and function, and drift when one function updates and another doesn't. Many teams bundle dependencies into each function's own package (their build tool does it automatically) and reserve layers for things genuinely shared and slowly changing: a company-wide logging or auth library, the AWS Parameters and Secrets extension, monitoring agents from vendors. Either way, the package is built once, in CI, for the right runtime and architecture.

### Versions, aliases and safe deployments

Every time you **publish a version**, Lambda takes an immutable snapshot of your code and configuration, numbered 1, 2, 3… The editable copy is called `$LATEST`. An **alias** is a named pointer (`prod`, `staging`) to a version, and can split traffic between two versions with weights, for example 90% to version 7 and 10% to version 8. That's the building block for **canary** and **linear** deployments (AWS CodeDeploy automates shifting traffic and rolls back on alarms). Point event sources and API Gateway at aliases, never at `$LATEST`, in production.

### Networking

By default, a function runs in an AWS-managed network with internet access, and can call any public endpoint including AWS APIs. If it needs to reach private resources (an RDS database, an ElastiCache cluster), you attach it to **your VPC** by choosing subnets and security groups. Lambda then creates shared **Hyperplane ENIs** (elastic network interfaces) in your subnets. Since 2019 this no longer adds significant cold-start time, but two things change:

- The function loses direct internet access. To reach the internet or public AWS endpoints it needs a **NAT gateway** in the route, or **VPC endpoints** for AWS services (cheaper and more private). See [VPC networking](04-networking-vpc.md).
- Many concurrent functions opening database connections can exhaust a relational database's connection limit. Use **RDS Proxy** to pool connections, and/or reserved concurrency to cap the function.

### Limits that shape your design

At the time of writing (see the [quotas page](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) for current values):

| Limit | Value | Adjustable? |
|---|---|---|
| Timeout per invocation | 900 s (15 min) | No |
| Memory | 128 MB – 10,240 MB, in 1 MB steps | No |
| vCPUs | Proportional to memory, max 6 | No |
| Ephemeral storage `/tmp` | 512 MB – 10,240 MB | No |
| Synchronous payload | 6 MB request, 6 MB response | No |
| Asynchronous payload | 1 MB | No |
| Deployment package | 50 MB zipped direct upload; 250 MB unzipped incl. layers; 10 GB container image | No |
| Layers per function | 5 | No |
| Environment variables | 4 KB total | No |
| Concurrent executions | 1,000 per Region (default) | **Yes** |
| Function and layer storage | 75 GB per Region (default) | **Yes** |

The hard ones decide architecture. A video transcode that takes 40 minutes cannot be one Lambda invocation. You'd split it into chunks, orchestrate it with Step Functions, or run it on a container (Fargate, AWS Batch) or EC2. Similarly, image-recognition models that need a GPU have no place in Lambda; Lambda has no GPUs.

### Pricing

Lambda bills two things, per function (us-east-1, x86, at the time of writing; see [Lambda pricing](https://aws.amazon.com/lambda/pricing/)):

- **Requests**: $0.20 per million invocations.
- **Duration**: $0.0000166667 per **GB-second**, where GB-seconds = memory (GB) × billed duration (seconds), rounded up to the nearest millisecond. Arm (`arm64`) is about 20% cheaper per GB-second. Since August 2025, the Init phase is billed too for standard on-demand functions, which makes heavy init code a cost issue as well as a latency one.
- The **free tier** includes 1 million requests and 400,000 GB-seconds per month, and doesn't expire.
- Extras: provisioned concurrency (hourly), ephemeral storage above 512 MB, data transfer, and the services you call (CloudWatch Logs ingestion is often a surprisingly large item).

A worked example for Crumb & Co.'s order API: 512 MB, 120 ms average, 3 million requests per month.

```
GB-seconds = 3,000,000 × 0.120 s × 0.5 GB = 180,000 GB-s
           → inside the 400,000 GB-s free tier: $0
requests   = 3,000,000 → 2,000,000 billable × $0.20/M = $0.40
```

Under a dollar a month. An always-on instance plus a load balancer for the same API would cost tens of dollars. But the comparison flips as traffic becomes high and steady, which is where the decision guide at the end of this post comes in.

**Memory tuning** is a cost lever that surprises people: doubling memory doubles the per-second price but also roughly doubles CPU, so CPU-bound functions often finish in half the time, at the same cost and with better latency. The open-source **AWS Lambda Power Tuning** tool runs your function at several memory sizes and plots cost against speed so you can choose.

> **Q&A — Lambda or EC2 for the same logic?**
>
> **Lambda's pros:** you write only business logic; no OS, no instances, no capacity planning; code runs (and bills) only when there are events, so a function with no traffic costs nothing, whereas an EC2 instance bills every second it's running; scaling and multi-AZ availability are built in.
> **Lambda's cons:** 15-minute and 10 GB memory ceilings, no GPUs, no long-lived connections or in-memory state between requests, cold starts, a per-request price that adds up at sustained high volume, and less control over the environment.
> Rule of thumb: short, event-driven or bursty work → Lambda. Long-running, heavy (for example ML inference on large images, video processing), latency-critical-at-p99.9 or steady high-throughput work → containers or EC2.

---

## Amazon API Gateway: putting HTTP in front of functions

To call a function like a normal web API, you need something that speaks HTTP. That's **Amazon API Gateway**, a fully managed service for creating, publishing and securing APIs. A short refresher on the vocabulary first.

### HTTP and REST in five minutes

- **HTTP** is the request/response protocol of the web. A request has a **method** (verb), a **path** (`/orders/1234`), **headers** (metadata such as `Authorization`, `Content-Type`), and an optional **body**. A response has a **status code**, headers and a body.
- Common methods: **GET** (read, no side effects), **POST** (create, or "do something"), **PUT** (replace), **PATCH** (partial update), **DELETE** (remove). GET, PUT and DELETE are supposed to be idempotent; POST is not.
- Status code families: **2xx** success (200 OK, 201 Created, 202 Accepted), **4xx** client error (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests), **5xx** server error (500, 502 Bad Gateway, 503 Unavailable, 504 Gateway Timeout).
- **REST** (Representational State Transfer) is a style for designing HTTP APIs around **resources** identified by URLs (`/orders`, `/orders/{id}`) and manipulated with the standard methods, usually exchanging JSON. "RESTful API" in practice means "a sensible JSON-over-HTTP API that uses methods and status codes properly". This is the most common way microservices talk to each other synchronously.

### API Gateway concepts

- An **API** contains **routes** (method + path, e.g. `GET /orders/{id}`) and **integrations** (what to call for that route: a Lambda function, an HTTP backend, or another AWS service directly).
- With **Lambda proxy integration**, API Gateway passes the whole HTTP request to your function as the `event` and expects the function to return a response object (`statusCode`, `headers`, `body` as a string). This is what almost everyone uses.
- A **stage** is a named, deployed snapshot of the API (`dev`, `prod`) with its own URL, settings and throttling. In a **REST API** you must explicitly **deploy** to a stage before changes are live, which is a common "why isn't my change showing up?" moment. HTTP APIs can use an auto-deploying `$default` stage.
- **Authorization** options: IAM (SigV4-signed requests, ideal for service-to-service calls inside AWS), JWT authorizers / Amazon Cognito (for end users), and **Lambda authorizers** (your own code decides).
- **Throttling**: by default an account-level limit of 10,000 requests per second with a burst of 5,000 per Region (at the time of writing), plus per-stage and per-route limits you set. Excess requests get 429.
- **Limits worth knowing**: 10 MB payload; integration timeout of 29 seconds by default (REST APIs can request a higher value for Regional and private APIs, HTTP APIs max out at 30 s). So a Lambda behind API Gateway effectively has ~29 s, not 15 minutes, to respond synchronously; long work must go async (accept the request, return 202 with a job ID, process it in the background).

### Three API types, plus function URLs

| | **HTTP API** | **REST API** | **WebSocket API** | **Lambda function URL** |
|---|---|---|---|---|
| Best for | Most new Lambda/HTTP backends | APIs needing advanced features | Real-time two-way (chat, live order status) | One function, one HTTPS endpoint, minimal setup |
| Price (first tier, us-east-1, at the time of writing) | ~$1.00 per million | ~$3.50 per million | Per message + connection minutes | No extra charge (just Lambda) |
| Auth | IAM, JWT, Lambda authorizer | IAM, Cognito, Lambda authorizer, API keys | IAM, Lambda authorizer | IAM or none (public) |
| Extras | CORS, auto-deploy | Usage plans & API keys, request validation, caching, WAF, private endpoints, request/response transformation | Connection management | Response streaming |

> **Q&A — HTTP API or REST API?**
>
> Despite the names, both serve RESTful APIs over HTTP. **HTTP API** is the newer, simpler, cheaper and lower-latency product; choose it by default for Lambda-backed APIs. Choose **REST API** when you need something only it offers: usage plans and API keys for metering external customers, response caching, request validation, AWS WAF directly on the API, private APIs reachable only from your VPC, or heavy request/response mapping. Moving between them later is a real migration, so check the feature list against your needs before starting.

> **Q&A — API Gateway or a Lambda function URL?**
>
> A **function URL** is a dedicated HTTPS endpoint built into Lambda itself: one function, one URL, nothing else to manage, no extra cost. It's great for webhooks, simple internal tools and response streaming. **API Gateway** adds what a public, multi-route API usually needs: many routes mapped to many functions, custom domains, JWT authorizers, throttling per client, usage plans, WAF and request validation. If you find yourself building routing, auth and throttling inside a function behind a URL, you wanted API Gateway (or put CloudFront in front of the URL).

### What a proxy-integration handler looks like

```python
import json

ORDERS = {"1234": {"status": "baking", "cake": "lemon drizzle"}}  # demo data

def lambda_handler(event, context):
    order_id = (event.get("pathParameters") or {}).get("id")
    order = ORDERS.get(order_id)
    if order is None:
        return {"statusCode": 404,
                "headers": {"Content-Type": "application/json"},
                "body": json.dumps({"error": "order not found"})}
    return {"statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"id": order_id, **order})}
```

If the function throws or returns a malformed object, the client sees a `502 Bad Gateway` ("Internal server error"). If it runs past the integration timeout, a `504`. Those two codes are the first thing to look for when an API "randomly" fails.

---

## Hands-on lab: an event-driven order backend with Lambda

You'll build three small pieces of Crumb & Co.'s backend from the command line, which exercises every invocation model and both permission types:

```
 (1) customer photo ──► S3 uploads/ ──async──► receipt-writer ──► S3 receipts/
 (2) HTTP GET /orders/{id} ──► API Gateway (HTTP API) ──sync──► order-status
 (3) EventBridge rule (every 5 min) ──async──► reminder ──HTTP via `requests` layer──► (2)
```

Function (3) also shows why layers exist: it calls the order API with the third-party `requests` library, which the Python runtime doesn't include.

**Prerequisites:** AWS CLI v2 configured for a sandbox account (`aws sts get-caller-identity` works), Python 3.12+ with `pip` and `boto3` locally, `zip`, a Bash-like shell. Region `us-east-1`.

> 💸 **Cost:** everything here fits in the Lambda, API Gateway (first 12 months), S3 and CloudWatch free tiers for a new account; outside the free tier you'd still pay cents. The schedule invokes a function every 5 minutes, so **do the clean-up step** at the end.

### Step 1: Set variables and create a bucket

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET=crumb-lab-$ACCOUNT_ID          # bucket names are global; the account ID keeps it unique
aws s3 mb s3://$BUCKET
```

### Step 2: Create the execution role

The trust policy says "the Lambda service may assume this role":

```bash
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name crumb-lab-lambda-role \
  --assume-role-policy-document file://trust.json

# CloudWatch Logs permissions (AWS managed policy)
aws iam attach-role-policy --role-name crumb-lab-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# Least privilege: write only to receipts/ in our bucket
cat > s3-write.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::$BUCKET/receipts/*"
  }]
}
EOF
aws iam put-role-policy --role-name crumb-lab-lambda-role \
  --policy-name write-receipts --policy-document file://s3-write.json

ROLE_ARN=arn:aws:iam::$ACCOUNT_ID:role/crumb-lab-lambda-role
sleep 10   # IAM changes take a few seconds to propagate
```

(In production each function gets its own role with only what it needs. One shared role keeps the lab short.)

### Step 3: The receipt writer (asynchronous, S3-triggered)

```python
# receipt_writer.py
import json
import os
import urllib.parse
from datetime import datetime, timezone

import boto3

s3 = boto3.client("s3")                       # init phase: once per environment
BUCKET = os.environ["BUCKET"]

def lambda_handler(event, context):
    for record in event["Records"]:
        key = urllib.parse.unquote_plus(record["s3"]["object"]["key"])  # keys arrive URL-encoded
        size = record["s3"]["object"].get("size", 0)
        order_id = key.split("/")[-1].rsplit(".", 1)[0]
        receipt = {
            "order_id": order_id,
            "photo_key": key,
            "size_bytes": size,
            "received_at": datetime.now(timezone.utc).isoformat(),
            "request_id": context.aws_request_id,
        }
        # Deterministic key → re-processing the same event overwrites, not duplicates (idempotent)
        s3.put_object(Bucket=BUCKET, Key=f"receipts/{order_id}.json",
                      Body=json.dumps(receipt).encode(),
                      ContentType="application/json")
        print(json.dumps({"msg": "receipt written", **receipt}))
    return {"processed": len(event["Records"])}
```

```bash
zip receipt_writer.zip receipt_writer.py

aws lambda create-function --function-name crumb-receipt-writer \
  --runtime python3.13 --architectures arm64 \
  --handler receipt_writer.lambda_handler \
  --role $ROLE_ARN --zip-file fileb://receipt_writer.zip \
  --memory-size 256 --timeout 10 \
  --environment "Variables={BUCKET=$BUCKET}"
```

**Test it by hand first**, with a fake S3 event, using a synchronous invoke:

```bash
cat > s3-event.json <<EOF
{"Records":[{"s3":{"bucket":{"name":"$BUCKET"},"object":{"key":"uploads/1234.jpg","size":2048}}}]}
EOF

aws lambda invoke --function-name crumb-receipt-writer \
  --cli-binary-format raw-in-base64-out --payload file://s3-event.json out.json
cat out.json                                  # {"processed": 1}
aws s3 cp s3://$BUCKET/receipts/1234.json -   # the receipt
```

**Register the real trigger.** First the resource-based policy (S3 → function), scoped to this bucket and account:

```bash
aws lambda add-permission --function-name crumb-receipt-writer \
  --statement-id s3-invoke --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::$BUCKET --source-account $ACCOUNT_ID
```

Then the bucket notification, filtered to the `uploads/` prefix so the function's own writes to `receipts/` can't retrigger it:

```bash
FN_ARN=$(aws lambda get-function --function-name crumb-receipt-writer \
  --query Configuration.FunctionArn --output text)

cat > notif.json <<EOF
{"LambdaFunctionConfigurations":[{
  "LambdaFunctionArn":"$FN_ARN",
  "Events":["s3:ObjectCreated:*"],
  "Filter":{"Key":{"FilterRules":[{"Name":"prefix","Value":"uploads/"}]}}
}]}
EOF
aws s3api put-bucket-notification-configuration --bucket $BUCKET \
  --notification-configuration file://notif.json
```

Try swapping the order of those two commands in a fresh setup: S3 validates the destination when you save the notification and fails if it isn't allowed to invoke the function. That's the "registering from the S3 side" problem from the Q&A above.

Upload a "photo" and watch the logs:

```bash
echo "pretend this is a cake" > 5678.jpg
aws s3 cp 5678.jpg s3://$BUCKET/uploads/5678.jpg
aws logs tail /aws/lambda/crumb-receipt-writer --since 5m
aws s3 ls s3://$BUCKET/receipts/
```

In the log output, find the `REPORT` line. The first invocation shows `Init Duration`; upload a second file quickly and that line disappears, because the environment was warm. (In the console, the same logs are under the function's **Monitor** tab → **View CloudWatch logs** → newest log stream.)

### Step 4: The order-status API (synchronous, via API Gateway)

Save the proxy-integration handler from the API Gateway section as `order_status.py`, then:

```bash
zip order_status.zip order_status.py
aws lambda create-function --function-name crumb-order-status \
  --runtime python3.13 --architectures arm64 \
  --handler order_status.lambda_handler \
  --role $ROLE_ARN --zip-file fileb://order_status.zip \
  --memory-size 256 --timeout 5

STATUS_ARN=$(aws lambda get-function --function-name crumb-order-status \
  --query Configuration.FunctionArn --output text)

# Create an HTTP API with one route (no auth, for the lab only)
API_ID=$(aws apigatewayv2 create-api --name crumb-orders --protocol-type HTTP \
  --query ApiId --output text)

INTEGRATION_ID=$(aws apigatewayv2 create-integration --api-id $API_ID \
  --integration-type AWS_PROXY --integration-uri $STATUS_ARN \
  --payload-format-version 2.0 --query IntegrationId --output text)

aws apigatewayv2 create-route --api-id $API_ID \
  --route-key 'GET /orders/{id}' --target integrations/$INTEGRATION_ID

aws apigatewayv2 create-stage --api-id $API_ID --stage-name '$default' --auto-deploy

# Resource-based policy: this API may invoke the function
aws lambda add-permission --function-name crumb-order-status \
  --statement-id apigw-invoke --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT_ID:$API_ID/*"

API_URL=$(aws apigatewayv2 get-api --api-id $API_ID --query ApiEndpoint --output text)
curl -i $API_URL/orders/1234     # 200 {"id": "1234", "status": "baking", ...}
curl -i $API_URL/orders/9999     # 404
```

Call it from Python too, which is exactly how one microservice calls another synchronously:

```python
import requests                      # pip install requests (locally)
resp = requests.get(f"{API_URL}/orders/1234", timeout=3)   # always set a timeout
print(resp.status_code, resp.json())
```

### Step 5: Build a `requests` layer

The reminder function will make the same call from inside Lambda. Since `requests` isn't in the runtime, package it as a layer. Build it **for the Lambda platform** (Linux, arm64, Python 3.13), not for your laptop, so any compiled wheels match:

```bash
mkdir -p layer/python
pip install requests --target layer/python \
  --platform manylinux2014_aarch64 --implementation cp \
  --python-version 3.13 --only-binary=:all:
(cd layer && zip -r ../requests-layer.zip python)

LAYER_ARN=$(aws lambda publish-layer-version --layer-name crumb-requests \
  --zip-file fileb://requests-layer.zip \
  --compatible-runtimes python3.13 --compatible-architectures arm64 \
  --query LayerVersionArn --output text)
echo $LAYER_ARN       # ...:layer:crumb-requests:1
```

The `python/` folder name matters: Lambda extracts layers to `/opt`, and `/opt/python` is on the Python path. If the runtime, architecture or folder layout don't match, you'll get `No module named 'requests'` or an `invalid ELF header` error at import.

### Step 6: The scheduled reminder (asynchronous, EventBridge-triggered)

```python
# reminder.py
import os
import requests          # comes from the layer

API_URL = os.environ["API_URL"]

def lambda_handler(event, context):
    # event["time"] is when EventBridge fired the schedule
    resp = requests.get(f"{API_URL}/orders/1234", timeout=3)
    resp.raise_for_status()          # an exception here = a failed async invocation → retried
    order = resp.json()
    print(f"[{event.get('time')}] order {order['id']} is {order['status']}")
    return order
```

```bash
zip reminder.zip reminder.py
aws lambda create-function --function-name crumb-reminder \
  --runtime python3.13 --architectures arm64 \
  --handler reminder.lambda_handler \
  --role $ROLE_ARN --zip-file fileb://reminder.zip \
  --layers $LAYER_ARN --timeout 10 \
  --environment "Variables={API_URL=$API_URL}"

# A schedule rule, its target, and the matching resource-based policy
RULE_ARN=$(aws events put-rule --name crumb-reminder-every-5-min \
  --schedule-expression "rate(5 minutes)" --query RuleArn --output text)

REMINDER_ARN=$(aws lambda get-function --function-name crumb-reminder \
  --query Configuration.FunctionArn --output text)

aws lambda add-permission --function-name crumb-reminder \
  --statement-id events-invoke --action lambda:InvokeFunction \
  --principal events.amazonaws.com --source-arn $RULE_ARN

aws events put-targets --rule crumb-reminder-every-5-min \
  --targets "Id"="reminder","Arn"="$REMINDER_ARN"
```

Wait five minutes, then `aws logs tail /aws/lambda/crumb-reminder --since 10m`.

### Step 7: Explore invocation types and concurrency with boto3

```python
# explore.py
import json
import boto3

lam = boto3.client("lambda", region_name="us-east-1")

# Synchronous: we wait and get the function's return value
r = lam.invoke(FunctionName="crumb-order-status",
               Payload=json.dumps({"pathParameters": {"id": "1234"}}))
print("sync:", r["StatusCode"], json.loads(r["Payload"].read()))

# Asynchronous: Lambda queues it, we get 202 and no result
r = lam.invoke(FunctionName="crumb-reminder", InvocationType="Event",
               Payload=json.dumps({"time": "manual-test"}))
print("async:", r["StatusCode"])      # 202

# Configure async retries and a max event age for the reminder
lam.put_function_event_invoke_config(FunctionName="crumb-reminder",
                                     MaximumRetryAttempts=1,
                                     MaximumEventAgeInSeconds=600)

# Emergency off switch: reserved concurrency 0 → all invocations throttled
lam.put_function_concurrency(FunctionName="crumb-order-status",
                             ReservedConcurrentExecutions=0)
try:
    lam.invoke(FunctionName="crumb-order-status", Payload=b"{}")
except lam.exceptions.TooManyRequestsException as e:
    print("throttled:", e.response["Error"]["Code"])
lam.delete_function_concurrency(FunctionName="crumb-order-status")

print(lam.get_account_settings()["AccountLimit"])   # your concurrency quota
```

Also run `curl $API_URL/orders/1234` while the reserved concurrency is 0 and you'll get a 5xx from API Gateway: the throttle surfaced to the HTTP client.

### Step 8: Clean up

```bash
aws events remove-targets --rule crumb-reminder-every-5-min --ids reminder
aws events delete-rule --name crumb-reminder-every-5-min
aws apigatewayv2 delete-api --api-id $API_ID
for fn in crumb-receipt-writer crumb-order-status crumb-reminder; do
  aws lambda delete-function --function-name $fn
  aws logs delete-log-group --log-group-name /aws/lambda/$fn
done
aws lambda delete-layer-version --layer-name crumb-requests --version-number 1
aws s3 rm s3://$BUCKET --recursive && aws s3 rb s3://$BUCKET
aws iam delete-role-policy --role-name crumb-lab-lambda-role --policy-name write-receipts
aws iam detach-role-policy --role-name crumb-lab-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name crumb-lab-lambda-role
rm -rf layer *.zip *.json 5678.jpg
```

Notice how long that list is, and how easy it would be to forget one item, for example the schedule that keeps invoking a function every five minutes. Eight steps of hand-wired resources with no record of what belongs together is exactly the problem [Infrastructure as Code](08-infrastructure-as-code.md) solves; from the next post onward the series builds these stacks with CDK.

---

## Lambda in production

### Security

- **One role per function, least privilege.** Scope actions and resources tightly (the lab's `receipts/*`). Use IAM Access Analyzer to generate policies from actual usage.
- **Scope every resource-based policy** with `SourceArn` and `SourceAccount`.
- **Secrets don't go in environment variables in plain text.** Environment variables are encrypted at rest, but anyone with `lambda:GetFunctionConfiguration` can read them. Store secrets in Secrets Manager or SSM Parameter Store and fetch them at init (the AWS Parameters and Secrets Lambda Extension caches them). See [security in depth](18-security-in-depth.md).
- **Keep runtimes current.** AWS deprecates runtimes when the language version reaches end of life; after that, functions stop receiving security patches and eventually can't be created or updated. Track deprecation dates.
- **Code signing** (with AWS Signer) can enforce that only code built and signed by your pipeline is deployed.
- **Public endpoints need auth and throttling**: an unauthenticated function URL or API route is a "denial of wallet" risk, because every request someone else sends costs you money. Use authorizers, throttling and AWS WAF.

### Reliability

- **Configure failure handling for every async and stream source**: on-failure destinations, DLQs, maximum retry/age, bisect-on-error, partial batch responses. Alarm on DLQ depth.
- **Make handlers idempotent** (see above).
- **Set timeouts deliberately**, and set timeouts on every outbound call *shorter* than the function's timeout, so the function can fail cleanly instead of being killed mid-write.
- **Protect downstreams** with reserved concurrency, SQS buffering, and RDS Proxy for relational databases.

### Observability

- Use **structured JSON logs** (Lambda's advanced logging controls can emit JSON natively and set log levels) with the request ID and business IDs (order ID) in every line.
- Alarm on the core metrics: `Errors`, `Throttles`, `Duration` (p99, not just average), `ConcurrentExecutions`, `IteratorAge` (streams), `DeadLetterErrors`, and async `AsyncEventsDropped`.
- Enable **AWS X-Ray** (or OpenTelemetry) tracing to follow a request across API Gateway → Lambda → DynamoDB.
- **Powertools for AWS Lambda** (Python, TypeScript, Java, .NET) gives you structured logging, metrics in Embedded Metric Format, tracing, idempotency, batch processing and parameters with very little code. See [observability](16-observability.md).
- Set a **log retention period**; CloudWatch log groups default to keeping logs forever.

### Cost

- Right-size memory with Power Tuning; prefer `arm64`.
- Don't make one function wait for another synchronously: you pay for both while one sits idle. Use asynchronous chaining (destinations, queues) or **Step Functions** (which waits for free with its own integrations).
- Watch the "glue" costs: API Gateway requests, CloudWatch Logs ingestion and NAT gateway data processing often exceed the Lambda bill itself.
- Set **AWS Budgets** alerts, and watch for runaway recursion.

### Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Default 3 s timeout | Random `Task timed out after 3.00 seconds` | Set a realistic timeout |
| Per-request state in globals | Users see each other's data | Keep request state inside the handler |
| Creating clients inside the handler | Slow, many TLS handshakes | Create at init, reuse |
| Writing to the triggering bucket | Runaway invocations and bill | Separate bucket or prefix filters |
| No DLQ/destination on async | Silently lost events | Configure on-failure destination |
| Unbounded fan-out to a database | `too many connections` | Reserved concurrency, RDS Proxy, SQS buffer |
| Fire-and-forget background work | Work "sometimes" doesn't happen | Await everything before returning |
| Long synchronous chains of functions | Latency and cost add up; cascading failures | Async events, Step Functions, fewer hops |

> **Q&A — One function per endpoint, or one function for the whole API (the "Lambdalith")?**
>
> One function per route gives fine-grained permissions, independent scaling settings and per-route metrics, but many small deployables to manage and more cold-start surfaces. One function containing a small web framework (FastAPI or Flask via an adapter, Express, etc.) behind a catch-all route is simpler to develop and test locally, shares warm environments across routes, and is easy to move to a container later. Both are legitimate. A good middle ground is **one function per microservice** (per bounded context), with routing inside it, and splitting out only routes with very different needs (a heavy report export, a public webhook).

---

## Microservice architecture

At this point a fair objection comes up: *"A function capped at 15 minutes and 10 GB is fine for writing receipts, but a real product is far more complex than one handler."* True, and that's not how Lambda is meant to be used. You don't put the whole product into one function. You divide the product into many smaller services, each deployable on its own; some of them run on Lambda, others on containers or EC2. That style is **microservice architecture**, and it's the dominant architecture for large cloud applications today.

### The monolith first

A **monolith** is an application built and deployed as a single unit. All modules (orders, payments, notifications, photo handling) live in one codebase, compile into one artifact, and call each other with ordinary **function calls** in the same process, usually sharing one database.

```
 ┌─────────────────────── Crumb & Co. monolith (one deploy) ───────────────────────┐
 │  orders module ──call──► payments module ──call──► notifications module         │
 │        │                       │                          │                     │
 │        └──────────────── one shared database ─────────────┘                     │
 └──────────────────────────────────────────────────────────────────────────────────┘
```

Monoliths are not inherently bad. A monolith is the right starting point for most new products and small teams: one thing to build, test, deploy and debug; function calls are fast and never fail because of a network; transactions across modules are a single database transaction. Plenty of very large businesses run successful monoliths.

The problems appear with scale, of the codebase and especially of the organisation:

- **Coupled deploys.** Changing one line in notifications means rebuilding, retesting and redeploying everything, including payments. Deploys get slower, riskier and rarer.
- **Coupled scaling.** You can only scale the whole thing. If photo processing needs 10× more CPU at Christmas, you run 10 copies of everything, including the admin pages nobody uses.
- **Coupled failure.** A memory leak in one module takes down the whole process, and with it every feature.
- **Coupled technology.** Everyone uses the same language, framework and library versions; upgrading anything is a company-wide project.
- **Coupled teams.** Fifty engineers in one codebase step on each other: merge conflicts, a shared release train, unclear ownership of failures.

A **modular monolith** (one deployable, but with strictly enforced internal module boundaries and separate schemas per module) solves much of the code-coupling problem and is a common stepping stone. It doesn't solve independent deployment, scaling or failure isolation.

### What a microservice is

A **microservice architecture** structures an application as a set of small, **independently deployable services**, each of which:

- implements **one business capability** (orders, payments, catalogue, notifications);
- has **its own codebase and deployment pipeline**, so it can be released without coordinating with other teams;
- **owns its data**: its own database or tables, which no other service reads or writes directly ("database per service");
- exposes a well-defined **interface**, either a synchronous API (usually REST/JSON over HTTP, sometimes gRPC) or asynchronous messages and events (via queues and topics);
- is owned by **one team** that builds and runs it.

"Micro" refers to the *scope* (one business capability, small enough for one team to understand completely), not literally to lines of code or to "one function". A microservice might be a single Lambda function, a handful of functions behind an API Gateway, or a fleet of containers.

```mermaid
flowchart LR
    Client[Web & mobile apps] --> GW[API Gateway]
    GW --> Orders[Orders service<br/>Lambda]
    GW --> Catalog[Catalog service<br/>ECS on Fargate]
    Orders --> ODB[(Orders DynamoDB)]
    Catalog --> CDB[(Catalog Aurora)]
    Orders -- "OrderPlaced event" --> Bus{{EventBridge}}
    Bus --> Notify[Notifications service<br/>Lambda]
    Bus --> Photo[Photo service<br/>ECS / Lambda]
    Photo --> S3[(S3 photos)]
```

### Why teams adopt microservices

1. **Independent scaling and right-sized compute.** Modules have very different performance and reliability needs. Crumb & Co.'s notification sender is light, bursty and not critical, a perfect Lambda function. Its order service is the core of the business and gets steady traffic, so it might run on containers with headroom. A photo-analysis service might need GPUs on EC2. In a monolith, everything runs on the hardware needed by the most demanding part.
2. **Failure isolation.** A bug that crashes the notifications service doesn't stop customers placing orders; those notifications queue up and are sent once it recovers. (This only holds if services communicate in ways that tolerate failure; see "distributed monolith" below.)
3. **Independent deployment.** Each team releases when it's ready, many times a day, with a small blast radius.
4. **Team autonomy and ownership.** Each service has a dedicated team that may choose its own language, framework and database (within company guardrails). Each team runs its **own on-call rotation**, so when something breaks the alert goes straight to the people who know that code.
5. **Visibility for management.** Per-service traffic, cost and incidents are measurable, which makes it easier to decide how many people and how much budget each area deserves.
6. **Organisational scaling.** Taken together: more agility and flexibility, and the ability to grow from one team to hundreds without everyone blocking everyone. This is the real reason companies like Amazon, Netflix and Uber moved to microservices. Amazon's well-known "two-pizza teams" each own services end-to-end behind APIs.

### What microservices cost

Microservices replace in-process complexity with **distributed-systems complexity**. Every benefit above has a price:

| Cost | Why | Mitigation (and where in this series) |
|---|---|---|
| Network calls fail and are slow | A function call takes nanoseconds and can't time out; an HTTP call takes milliseconds and can fail in many ways | Timeouts, retries with backoff, circuit breakers ([resilience](14-resilience-patterns.md)) |
| No cross-service transactions | Each service owns its database; you can't `BEGIN … COMMIT` across them | Sagas, outbox pattern ([sagas](15-distributed-transactions-sagas.md)) |
| Eventual consistency | Data copied between services by events lags | Design for it; idempotent consumers ([distributed data](11-distributed-data.md)) |
| Hard debugging | One request touches ten services | Distributed tracing, correlation IDs ([observability](16-observability.md)) |
| Operational overhead | Many pipelines, dashboards, alarms, on-call rotations | Platform teams, IaC ([IaC](08-infrastructure-as-code.md)), managed/serverless services |
| Integration testing is harder | No single process to run | Contract tests, good staging environments |
| Versioning interfaces | Changing an API can break consumers | Backward-compatible changes, versioned APIs and event schemas |

Rule of thumb: microservices pay off when organisational scaling (many teams) or wildly different scaling needs are your bottleneck. For a three-person team building a new product, they're usually premature; start with a well-structured monolith and extract services when a real pain point justifies it.

> **Q&A — Microservice or Lambda function?**
>
> They're different kinds of thing. A **microservice** is an *architectural* unit: a business capability with its own data, interface and team. A **Lambda function** is a *deployment and compute* unit. One microservice may be implemented as one function, several functions, a container service, or a mix. Making every function its own "service" (with its own repository, data and team) produces **nanoservices**: so many tiny pieces that the network and coordination overhead outweigh any benefit. Draw the service boundary around a business capability first, then pick the compute for it.

### Drawing service boundaries

The hardest and most important design decision. Good boundaries make services rarely need to change together; bad ones make every feature a multi-team project.

- **Decompose by business capability**: what the business *does* (take orders, bake, deliver, bill), not technical layers. A "database service" or "validation service" is a red flag: those are layers, and every feature would need to change them.
- **Use bounded contexts** from **Domain-Driven Design (DDD)**: a bounded context is a part of the domain within which a term has one consistent meaning. "Order" means something different to the storefront (what the customer asked for), the kitchen (a baking schedule) and accounting (an invoice). Each context is a candidate service with its own model.
- **High cohesion, loose coupling**: things that change together stay together; communication between services should be infrequent and coarse-grained.
- **Database per service** is non-negotiable in spirit: if two services share tables, they can't be deployed or changed independently, and you have a distributed monolith.
- **Conway's law**: systems end up mirroring the communication structure of the organisation that builds them. Design team boundaries and service boundaries together (the "inverse Conway manoeuvre").

For Crumb & Co. as it grows: **Storefront/Orders** (customers place and track orders), **Catalogue** (cakes, prices, shops), **Photos** (upload, thumbnails, moderation), **Kitchen** (baking schedule per shop), **Payments**, **Notifications** (email/SMS/push). Not "OrderLambda", "OrderTable", "OrderValidator".

### How microservices communicate

There are two fundamental styles:

**Synchronous request/response.** Service A calls B's API (typically REST over HTTP through API Gateway or a load balancer, or gRPC) and waits for the answer, as `crumb-reminder` did in the lab. Simple and familiar, and right when the caller genuinely needs the answer *now* ("what's the price of this cake?"). The danger is **temporal coupling**: A only works while B is up and fast. A chain A → B → C → D has availability equal to the product of all four, and latency equal to the sum.

**Asynchronous messaging and events.** Service A publishes a message or event ("OrderPlaced") to a queue, topic or event bus (SQS, SNS, EventBridge, Kinesis) and carries on; B, C and D consume it in their own time, often via Lambda triggers. A doesn't need to know who listens, and a consumer being down only delays processing. The costs: eventual consistency, harder debugging, and the need for idempotent consumers. The details belong to [messaging and events](13-messaging-and-events.md).

> **Q&A — Synchronous API call or asynchronous event between services?**
>
> Use a **synchronous call** for *queries* where the caller needs the answer to continue, and keep such chains short (one or two hops). Use **asynchronous events** for *things that happened* that other services react to ("order placed", "photo uploaded", "payment captured"), and for commands that can be processed later. A good default for Crumb & Co.: the storefront synchronously asks Catalogue for prices; once an order is placed, it publishes `OrderPlaced`, and Kitchen, Payments and Notifications each react independently. If the notification service is down for an hour, orders still flow.

Supporting patterns you'll meet: an **API gateway** as the single front door for clients (routing, auth, rate limiting); **service discovery** (how A finds B's address: DNS, AWS Cloud Map, ECS Service Connect, or simply an API Gateway URL); and the **backend-for-frontend** pattern (a thin API per client type, e.g. one for the mobile app). Service-to-service calls should be authenticated too, for example IAM-authorised API Gateway routes.

### Anti-patterns

- **Distributed monolith**: services that must be deployed together, share a database, or call each other synchronously in long chains. You pay all the costs of microservices and get none of the benefits.
- **Shared database**: the most common route to a distributed monolith.
- **Chatty services**: a page that needs 30 synchronous calls between services. Merge them, or replicate the needed data via events.
- **Nanoservices**: boundaries so fine that most work is coordination.
- **Big-bang rewrite**: stopping feature work to rewrite a monolith into microservices from scratch rarely ends well.

### Migrating a monolith: the strangler fig pattern

Many companies today are breaking up monoliths built years ago. The safe way is the **strangler fig pattern** (named after a vine that grows around a tree and gradually replaces it):

1. Put a routing layer in front of the monolith: API Gateway, an Application Load Balancer, or CloudFront.
2. Pick one capability with clear boundaries and real pain (for example, notifications, or photo handling).
3. Build it as a new service, with its own data, and route that path (`/photos/*`) to it, while everything else still goes to the monolith.
4. Move its data ownership over; have the monolith call the new service or react to its events instead of touching the old tables.
5. Repeat, one capability at a time, until the monolith is small enough to retire, or until what remains is fine as it is.

```
 Before:  clients ──► monolith (all paths)
 During:  clients ──► API Gateway ──/photos/*──► Photo service (Lambda + S3)
                                 └─everything else─► monolith
 After:   clients ──► API Gateway ──► Orders | Catalogue | Photos | Kitchen | …
```

A typical AWS version of this: a Node.js or Java monolith on EC2, with routes peeled off one by one into Lambda functions behind API Gateway, or into ECS services behind an ALB with path-based routing. AWS Migration Hub Refactor Spaces exists to set up exactly this routing layer.

---

## Choosing compute: EC2 vs containers vs Lambda

You now know three ways to run code on AWS: virtual machines ([EC2](05-compute-ec2.md)), containers ([ECS, EKS and Fargate](06-containers.md)), and functions (Lambda). They sit on a spectrum of control versus convenience:

```
 more control, more operations                         less control, less operations
 ◄──────────────────────────────────────────────────────────────────────────────────►
   EC2               ECS/EKS on EC2        ECS/EKS on Fargate           Lambda
   (you run the VM   (you run the hosts,   (AWS runs hosts,             (AWS runs everything
    and the app)      orchestrator         you run containers)           but your function)
                      runs containers)
```

### Side-by-side

| | **EC2** | **Containers on ECS/EKS** (EC2 or Fargate) | **Lambda** |
|---|---|---|---|
| Unit you deploy | A machine image + app | A container image | A function (ZIP or image) |
| You manage | OS, patching, scaling, runtime, app | Image, task/pod config; hosts too if not Fargate | Code and configuration |
| Startup time | Tens of seconds to minutes | Seconds to a minute | Milliseconds to a few seconds (cold start) |
| Max run time | Unlimited | Unlimited | 15 minutes per invocation |
| Scaling | Auto Scaling groups (minutes) | Service auto scaling (tens of seconds to minutes) | Automatic, per request, scales to zero |
| State | Long-lived processes, local disk, in-memory caches | Long-lived processes; ephemeral disk | Stateless; environments recycled |
| Hardware | Any instance type: GPUs, huge memory, local NVMe, bare metal | EC2 launch type: GPUs and most instance types; Fargate: up to 16 vCPU / 120 GB, no GPUs | Up to 10 GB / 6 vCPU, no GPUs |
| Pricing | Per second of instance time (big discounts: Savings Plans, Spot) | EC2 instances, or Fargate per vCPU-second and GB-second of task time | Per request + GB-second of execution |
| Idle cost | Full | Full (while tasks run) | ~Zero |
| Portability | High (it's just Linux/Windows) | High (OCI images run anywhere) | Lower (event shapes and integrations are AWS-specific) |
| Best for | Legacy or licence-bound software, special hardware, full OS control, very steady heavy workloads | Long-running services and APIs, steady traffic, microservices, batch, most new services | Event-driven glue, spiky or low traffic, scheduled jobs, async processing |

### A decision flow

```mermaid
flowchart TD
    A[New workload] --> B{Needs GPUs, special hardware,<br/>a specific OS/kernel, or<br/>software you can't containerise?}
    B -- yes --> EC2[EC2]
    B -- no --> C{Any single unit of work<br/>longer than 15 min, or needs<br/>> 10 GB memory, or long-lived<br/>connections/in-memory state?}
    C -- yes --> CT[Containers: ECS/EKS<br/>Fargate unless you need host control]
    C -- no --> D{Event-driven, spiky,<br/>low or unpredictable traffic,<br/>or glue between AWS services?}
    D -- yes --> L[Lambda]
    D -- no --> E{Steady, high, predictable traffic<br/>where per-request cost dominates?}
    E -- yes --> CT
    E -- no --> L
```

Some nuances the chart can't capture:

- **Containers are the sensible default for long-running services.** A container image is a portable, reproducible package of your app and all its dependencies; it runs the same on your laptop, on ECS, on EKS and on other clouds. Google famously runs essentially everything in containers on its internal cluster manager, Borg (the ancestor of Kubernetes). Fargate removes host management, which makes containers almost as low-touch as Lambda for always-on services.
- **Lambda is the most cloud-native option** and shines for spiky, short-lived, event-driven work: an image-thumbnail function that runs 50,000 times on Black Friday and 10 times on a Tuesday; a nightly report; the glue between S3, queues and databases. Many architectures are mixed: containers for core APIs, Lambda for everything around them.
- **EC2 is not an anti-pattern**, but lifting an old monolith onto EC2 unchanged ("lift and shift") gives you few of the cloud's benefits. EC2 remains the right choice for special hardware (GPU training and inference, high-memory databases, HPC), software that requires a specific OS or licence tied to hosts, and very large steady workloads where Reserved/Savings Plans pricing wins. ECS and EKS themselves often run on EC2.
- **Team skills matter.** A team fluent in Kubernetes will be productive on EKS; a small team with no ops experience will be happier on Lambda and Fargate.

> **Q&A — Lambda or Fargate?**
>
> Both are serverless: no hosts to manage. **Lambda** runs per *event*, bills per millisecond of execution, scales to zero, and limits each invocation to 15 minutes. **Fargate** runs *containers* that stay up as long as you want, bills per second while a task runs (even idle), handles long connections (WebSockets, gRPC streams), large in-memory caches and any language or framework without adapting to an event model. Use Lambda for event-driven and bursty work; use Fargate for always-on services, long jobs, and apps that already exist as containers.

### The cost crossover, with numbers

Per-request pricing is cheap at low volume and expensive at sustained high volume. Take an API handler using 512 MB for 100 ms, on Lambda x86 (prices us-east-1 at the time of writing, free tier ignored):

```
cost per request = 0.5 GB × 0.1 s × $0.0000166667  +  $0.0000002
                 = $0.00000083 + $0.0000002 ≈ $0.00000103   (~$1.03 per million)
```

| Steady traffic | Requests / month | Lambda | + API Gateway HTTP API (~$1/M) |
|---|---|---|---|
| 1 req/s | 2.6 M | ~$2.70 | ~$2.60 |
| 10 req/s | 26 M | ~$27 | ~$26 |
| 100 req/s | 259 M | ~$267 | ~$240 (tiered discounts kick in) |
| 1,000 req/s | 2.6 B | ~$2,670 | ~$2,000+ |

By comparison, two always-on Fargate tasks of 1 vCPU / 2 GB cost roughly $70–75 a month (at about $0.04 per vCPU-hour plus $0.0044 per GB-hour), plus around $20+ for an Application Load Balancer, and could comfortably handle hundreds of requests per second for a light handler. So: at 1–10 requests per second, Lambda is cheaper and far less work; somewhere in the tens to low hundreds of requests per second of *steady* traffic, containers become cheaper; at thousands per second, much cheaper. Spiky traffic shifts the crossover towards Lambda, because containers must be sized for the peak. And always count engineering time: a Lambda function nobody has to patch has a real cost advantage that doesn't show on the AWS bill.

---

## How this connects to the rest of the series

- **[IAM](02-iam.md)**: execution roles, resource-based policies, `SourceArn` conditions.
- **[S3](03-storage-s3-ebs-efs.md)**: event notifications, the most common Lambda trigger.
- **[VPC networking](04-networking-vpc.md)**: Lambda in a VPC, NAT gateways and VPC endpoints.
- **[EC2](05-compute-ec2.md)** and **[containers](06-containers.md)**: the other two compute choices in the decision guide.
- **[Infrastructure as Code](08-infrastructure-as-code.md)**: replacing this post's long list of hand-wired CLI steps with code. From there on, labs define Lambda functions, API Gateway and permissions with CDK.
- **[DynamoDB](10-nosql-dynamodb.md)**: the usual database for Lambda-based services, and DynamoDB Streams as an event source.
- **[Messaging and events](13-messaging-and-events.md)**: SQS, SNS and EventBridge, the asynchronous backbone of microservices.
- **[Resilience patterns](14-resilience-patterns.md)** and **[sagas](15-distributed-transactions-sagas.md)**: idempotency, retries, circuit breakers, and transactions across services with Step Functions.
- **[Observability](16-observability.md)**: CloudWatch Logs, metrics, alarms and X-Ray for functions and services.
- **[Scaling and load balancing](17-scaling-and-load-balancing.md)**: how the EC2 and container options scale, for comparison with Lambda's per-request model.

## References

AWS documentation:
- [What is AWS Lambda?](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Lambda execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
- [Define Lambda function handler in Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)
- [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [Understanding Lambda function scaling (concurrency)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [Configuring provisioned concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)
- [Invoking Lambda functions (synchronous and asynchronous)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-invocation.html)
- [Asynchronous invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html)
- [Lambda event source mappings](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Using Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)
- [Process DynamoDB records with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb-example.html)
- [Lambda resource-based policies](https://docs.aws.amazon.com/lambda/latest/dg/access-control-resource-based.html)
- [Lambda execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [Working with layers for Python Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/python-layers.html)
- [Improving startup performance with Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)
- [Lambda function versions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-versions.html) and [aliases](https://docs.aws.amazon.com/lambda/latest/dg/configuration-aliases.html)
- [Giving Lambda functions access to resources in a VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [Lambda function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html)
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [Choose between REST APIs and HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [Amazon API Gateway quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html)
- [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
- [Serverless on AWS](https://aws.amazon.com/serverless/)
- [Implementing microservices on AWS (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices-on-aws.html)
- [Strangler fig pattern (AWS Prescriptive Guidance)](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html)
- [Powertools for AWS Lambda (Python)](https://docs.powertools.aws.dev/lambda/python/latest/)
- [Firecracker](https://firecracker-microvm.github.io/)

Books:
- Chris Richardson, *Microservices Patterns* (Manning, 2018): ch. 1 (monolith vs microservices), ch. 2 (decomposition strategies), ch. 3 (interprocess communication), ch. 4 (sagas), ch. 12–13 (deployment, refactoring to microservices).
- Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017): ch. 4 (encoding and evolution, dataflow through services and messages), ch. 11 (stream processing).
- Sam Newman, *Building Microservices*, 2nd ed. (O'Reilly, 2021), and *Monolith to Microservices* (O'Reilly, 2019) for the strangler fig pattern.
