# Observability on AWS: CloudWatch Logs, Metrics, Alarms, Dashboards and X-Ray Tracing

This post is for developers who have deployed something to AWS (a Lambda function, a container, an EC2 instance) and now need to answer the questions every production system eventually raises: *Is it working? How fast is it? What broke at 3 a.m., and why?* We start from zero, with what a log, a metric and a trace actually are, and build up to a production setup: structured logs, CloudWatch Logs Insights queries, built-in and custom metrics (including the Embedded Metric Format), alarms with severities, dashboards, distributed tracing with X-Ray, and SLOs. The hands-on lab wires all of it together for a real service in AWS CDK.

## TL;DR

- **Observability is a pipeline: logs → metrics → alarms → actions.** Your code emits **logs** (detailed records of events), you derive **metrics** (numbers over time) from them or publish them directly, **alarms** watch metrics against thresholds, and alarm **actions** notify people (SNS, paging) or fix things automatically (Auto Scaling, Lambda).
- **CloudWatch Logs** stores logs as **log events** in **log streams** (one per source, e.g. one Lambda execution environment) inside **log groups** (one per application or function). Log groups never expire by default: always set a **retention** period. **Logs Insights** queries them with a pipe-based language (`fields | filter | parse | stats | sort`).
- **CloudWatch Metrics** are time series identified by **namespace + metric name + dimensions**. AWS services publish built-in metrics for free; you add **custom metrics** for your application's health. Each unique dimension combination is a separate, billed metric, so keep dimension values low-cardinality.
- Three ways to create custom metrics: **`PutMetricData`** (an API call), **metric filters** (CloudWatch counts matching log lines), and the **Embedded Metric Format (EMF)** (a JSON log line that CloudWatch turns into a metric). In Lambda, EMF is usually the best choice: no extra API calls, and the log keeps the context.
- **Alarms** evaluate a metric over *periods* and fire when *M out of N* datapoints breach. Decide how to treat missing data, alarm on symptoms users feel (error rate, latency percentiles, queue age) rather than causes, and route by **severity**: high severity pages the on-call engineer, low severity opens a ticket.
- **Use percentiles, not averages, for latency.** p99 shows what your slowest 1% of users experience; the average hides it.
- **Traces** (AWS X-Ray, or OpenTelemetry via ADOT) follow one request across services. **SLIs/SLOs** turn all of this into a reliability target with an error budget, which is the most useful way to decide what deserves a page.

---

## The problem: you can't fix what you can't see

Meet **Crumb & Co.**, a bakery that takes custom cake orders online: customers upload a photo of the cake they want and pick a size and pickup date; bakers see the queue. The order API runs on Lambda behind API Gateway, with DynamoDB for orders and SQS between services.

It's the week before Christmas. A customer emails: *"Your site said 'something went wrong' three times, so I ordered from another bakery."* The team's questions:

- How many customers saw that error? Since when?
- Was it everyone, or only one cake type, or only the mobile app?
- Was the order API failing, or was DynamoDB throttling it, or was the payment provider slow?
- Why did nobody notice until a customer complained?

With nothing in place, the only way to answer is to scroll through logs by hand. That's the gap **observability** fills: the ability to understand what your system is doing from the outside, using the data it emits, without shipping new code to ask new questions.

> **Q&A — Monitoring or observability?**
>
> **Monitoring** watches for problems you predicted: "alert if CPU > 80%", "alert if errors > 10/min". It answers *known* questions. **Observability** is the broader property of a system that lets you answer questions you *didn't* predict ("why are only red-velvet orders from the mobile app slow since Tuesday?") by slicing rich telemetry after the fact. You need both. Monitoring tells you *that* something is wrong; observability lets you work out *why*. In practice, observability means high-quality structured logs, metrics with useful dimensions, and traces, all correlated by IDs.

### The three kinds of telemetry

| | **Logs** | **Metrics** | **Traces** |
|---|---|---|---|
| What it is | A timestamped record of one event, with details | A number measured over time | The path of one request through many components, with timings |
| Example | `{"level":"WARN","orderId":"ord-17","errorCode":"INVALID_CAKE_SIZE"}` | `Errors = 3` for the minute 14:02 | API Gateway 12 ms → Lambda 180 ms → DynamoDB 9 ms → Stripe 1.4 s |
| Good at | "What exactly happened to *this* request?" | "Is it getting worse? How often?" Cheap to store, fast to alarm on | "*Where* did the time go? Which service failed?" |
| Bad at | Aggregation over billions of lines (slow, expensive) | Detail: a metric can't tell you which order failed | Completeness: usually sampled |
| AWS service | CloudWatch Logs | CloudWatch Metrics | AWS X-Ray / CloudWatch Application Signals |

The rest of the post follows the pipeline in order: **logs → metrics → alarms → actions**, then dashboards, tracing and SLOs.

## Amazon CloudWatch in one paragraph

**Amazon CloudWatch** is AWS's monitoring and observability service. It isn't one thing but a family: **CloudWatch Logs** (store and query logs), **CloudWatch Metrics** (time-series data), **CloudWatch Alarms**, **Dashboards**, plus higher-level features built on them (Logs Insights, Contributor Insights, Synthetics canaries, RUM, Application Signals, Container/Lambda Insights). Almost every AWS service sends data to CloudWatch automatically. It's regional, like most AWS services: your `us-east-1` Lambda's logs and metrics live in `us-east-1`.

## CloudWatch Logs

### Where logs come from

If you've run a Lambda function, you've already used CloudWatch Logs: anything your function writes to standard output (`print()` in Python, `console.log` in Node.js) or through the `logging` module is captured by the Lambda service and sent to CloudWatch Logs, along with lines Lambda adds itself (`START`, `END`, and the `REPORT` line with duration, billed duration and memory used).

Other sources:

| Source | How logs get to CloudWatch |
|---|---|
| Lambda | Automatic (needs `logs:CreateLogStream`/`PutLogEvents` permission, which the basic execution role grants) |
| ECS / Fargate containers | The `awslogs` log driver in the task definition (or FireLens for routing elsewhere) |
| EC2 instances | Install the **CloudWatch agent**, which tails files such as `/var/log/app.log` |
| API Gateway | Enable access logging and/or execution logging per stage |
| VPC | **VPC Flow Logs** (accepted/rejected network connections) to CloudWatch Logs or S3 |
| Your own code anywhere | The `PutLogEvents` API (e.g. boto3 `logs.put_log_events`) |

Notice what's *not* in the list: S3 and DynamoDB don't write their own operational logs to CloudWatch by default, which is why you won't see log groups for them. What you get instead:

- **AWS CloudTrail** records *API calls* made in your account: who called `DeleteBucket`, from which IP, when. Management events (creating and deleting resources) are recorded by default for 90 days in the CloudTrail event history; *data events* (individual S3 `GetObject` calls, DynamoDB item reads and writes) must be enabled on a **trail** and cost extra. A trail can deliver to S3 and to CloudWatch Logs.
- **S3 server access logs** (per-request logs delivered to another bucket), opt-in.
- **Metrics**, which both services publish to CloudWatch automatically (more below).

In practice you rarely need per-request logs from managed services for day-to-day debugging; their metrics plus *your* application logs tell you most of what you need. CloudTrail is essential for security and auditing; see [Security in Depth](18-security-in-depth.md).

> **Q&A — CloudWatch Logs or CloudTrail?**
>
> **CloudWatch Logs** holds *what your applications say*: anything your code or a service writes as a log line. **CloudTrail** holds *what was done to your AWS account through the API*: every `RunInstances`, `PutBucketPolicy` or `AssumeRole`, with the caller's identity. Debugging an exception? CloudWatch Logs. "Who opened this security group to the internet?" CloudTrail. They meet when you send a CloudTrail trail into a CloudWatch Logs log group so you can alarm on suspicious API calls with metric filters.

### Log events, log streams, log groups

CloudWatch Logs organises data in three levels:

- A **log event** is one record: a timestamp plus a message (one `print()` line, typically). Its maximum size is limited (see the [quotas page](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/cloudwatch_limits_cwl.html)), so don't log whole payloads.
- A **log stream** is a sequence of log events **from the same source**. For Lambda, each *execution environment* (one running copy of your function) writes its own stream, named like `2026/12/18/[$LATEST]5c1f…`. Ten concurrent copies means ten streams written at the same time. For ECS, one stream per container; for the CloudWatch agent, usually one per instance and file.
- A **log group** is a set of log streams that share the same retention, permissions, encryption and metric filters, usually one per application or function. Lambda's default is `/aws/lambda/<function-name>`.

```
Log group  /aws/lambda/order-api                  ← settings live here: retention, KMS key, metric filters
 ├─ Log stream 2026/12/18/[$LATEST]5c1f…          ← one execution environment
 │    ├─ 14:02:01.120  START RequestId: 8f…
 │    ├─ 14:02:01.133  {"level":"INFO","message":"Order accepted","orderId":"ord-17"}   ← a log event
 │    └─ 14:02:01.301  REPORT RequestId: 8f… Duration: 168.2 ms …
 └─ Log stream 2026/12/18/[$LATEST]a90d…          ← another concurrent environment
```

> **Q&A — Log group or log stream?**
>
> Configure and query at the **log group** level: retention, encryption, metric filters, subscriptions and Logs Insights queries all target log groups. Treat **log streams** as an implementation detail of *who wrote* the events. A common beginner mistake is opening one log stream in the console, not finding the request, and concluding it wasn't logged, when it went to another concurrent stream. Search the whole group (Logs Insights, or `aws logs tail <group> --follow`), not individual streams.

### Retention, log classes and cost

New log groups default to **Never expire**. Logs are billed on **ingestion** (per GB written) and **storage** (per GB-month), so a chatty function left at defaults quietly costs more every month. In `us-east-1` at the time of writing, Standard-class ingestion starts at $0.50/GB, storage is about $0.03/GB-month, and Logs Insights charges $0.005 per GB *scanned* by queries. Check the [pricing page](https://aws.amazon.com/cloudwatch/pricing/).

Best practice:

- Set retention on every log group: 7–30 days for debug-level application logs, longer (or export to S3 with lifecycle rules to Glacier) for audit logs.
- In CDK, create the log group yourself with a retention and pass it to the function, rather than letting Lambda create one on first invocation (which is outside your stack and survives `cdk destroy`).
- The **Infrequent Access** log class halves ingestion cost for logs you rarely query, but gives up some features (for example metric filters and Live Tail; check the [log classes page](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html) for the current list). It's chosen at log group creation.
- Log at the right level. `DEBUG` in production for a high-traffic function can easily cost more than the function itself.

### Structured logging

Plain text logs (`"Order 17 failed: bad size 7"`) are easy for people to read and awkward for machines to query. **Structured logging** means emitting each event as JSON with consistent field names:

```json
{"timestamp":"2026-12-18T14:02:01.133Z","level":"WARN","service":"order-api",
 "message":"Rejected order: invalid cake size","orderId":"ord-17","sizeInches":7,
 "errorCode":"INVALID_CAKE_SIZE","requestId":"8f3c…","traceId":"1-6762…"}
```

Why it matters:

- **Logs Insights discovers JSON fields automatically**, so you can write `filter errorCode = "INVALID_CAKE_SIZE"` and `stats count() by sizeInches` without parsing.
- **Metric filters** can match on JSON fields (`{ $.errorCode = "INVALID_CAKE_SIZE" }`).
- **Correlation**: include the same `orderId`, `requestId` and trace ID in every line, in every service, and you can follow one order across the whole system.

Rules of thumb: one event per line; stable field names (agree on `orderId`, not sometimes `order_id`); stable machine-readable codes (`errorCode`) separate from human messages; never log secrets, card numbers or full personal data (CloudWatch Logs **data protection policies** can detect and mask common sensitive data types, but don't rely on them as the only line of defence).

In Lambda you can do this by hand with `print(json.dumps(...))` (as the lab does, so you see every byte), set the function's **log format to JSON** so the runtime's `logging` output is emitted as JSON with request ID included, or use **Powertools for AWS Lambda**, an open-source library whose `Logger` adds request ID, cold-start flag and trace ID to every line.

### Getting logs out: tail, export, subscriptions

- **Console**: CloudWatch → Log groups → a group → *Search log group*. Fine for quick looks.
- **CLI**: `aws logs tail /aws/lambda/order-api --follow --since 10m` streams new events from every stream in the group to your terminal. **Live Tail** does the same in the console.
- **Subscription filters** stream matching log events in near real time to Lambda, Kinesis Data Streams, Amazon Data Firehose (e.g. into S3 or OpenSearch) or a cross-account destination. This is how logs reach a SIEM or a third-party observability tool.
- **Export to S3** for archival and analytics with Athena (see [Data Engineering](19-data-engineering.md)).

### Querying logs with CloudWatch Logs Insights

Clicking through logs works for debugging one request. To extract insight from *a lot* of logs (how many errors of each type? what's the p99 latency per hour? which customer triggers most failures?), you query them programmatically. **CloudWatch Logs Insights** is a query engine built into CloudWatch Logs. You pick one or more log groups and a time range, and write a query as a pipeline of commands separated by `|`:

| Command | What it does | Example |
|---|---|---|
| `fields` | Choose fields to show (and create computed ones) | `fields @timestamp, orderId, errorCode` |
| `filter` | Keep events matching a condition | `filter level = "ERROR" and sizeInches > 12` |
| `parse` | Extract fields from unstructured text, with a glob (`*`) or regex | `parse @message "user=* action=*" as user, action` |
| `stats` | Aggregate: `count()`, `sum()`, `avg()`, `min()`, `max()`, `pct()`, `count_distinct()`, grouped `by` fields or time `bin()` | `stats count(*) by errorCode, bin(5m)` |
| `sort` | Order results | `sort @timestamp desc` |
| `limit` | Cap the number of rows | `limit 20` |
| `dedup` | Remove duplicates by field | `dedup orderId` |
| `display` | Choose which fields appear in the final output | `display orderId, errorCode` |
| `pattern` | Cluster log lines into recurring patterns automatically | `pattern @message` |

Every event has system fields: `@timestamp`, `@message` (the raw text), `@logStream`, `@log` (the log group). For Lambda's `REPORT` lines, Insights also discovers `@type`, `@duration`, `@billedDuration`, `@maxMemoryUsed`, `@memorySize` and `@initDuration` (present only on cold starts).

Text matching uses `like` with a substring or a regular expression in slashes (`filter @message like /(?i)timeout/`). Comparisons work on discovered JSON fields directly.

**Example 1: parsing unstructured text.** Suppose an older function logs Python dictionaries like `{'month': 7, 'day': 11, 'hour': 12}` (not valid JSON, so no fields are discovered automatically). To extract `hour` and aggregate it:

```
fields @timestamp, @message
| filter @message like 'hour'
| parse @message "'hour': *}" as hour
| stats sum(hour) as totalHours, count(*) as events
```

`parse` matches the literal text around `*` and captures what's in place of the `*` into a new field named after `as`. The regex form does the same with named groups and is more robust: `parse @message /'hour': (?<hour>\d+)/`. (Summing hours is meaningless; the point is the mechanics. Summing `bytesUploaded` or counting `errorCode` works the same way.)

**Example 2: error breakdown from structured logs.**

```
fields @timestamp, orderId, errorCode
| filter ispresent(errorCode)
| stats count(*) as occurrences by errorCode
| sort occurrences desc
```

**Example 3: Lambda latency and cold starts over time, from REPORT lines.**

```
filter @type = "REPORT"
| stats avg(@duration) as avgMs,
        pct(@duration, 99) as p99Ms,
        max(@maxMemoryUsed / 1000 / 1000) as maxMemMB,
        count(@initDuration) as coldStarts
  by bin(5m)
```

**Example 4: the slowest individual requests, with context.**

```
fields @timestamp, orderId, latencyMs, cake
| filter level = "INFO" and ispresent(latencyMs)
| sort latencyMs desc
| limit 20
```

Things to know:

- You're billed per GB **scanned**, so narrow the time range and log groups first. A query over 30 days of a busy group can scan terabytes.
- Queries are asynchronous: `StartQuery` returns a query ID, then `GetQueryResults` polls for results (the lab does this from the CLI). Queries time out after a while (60 minutes at the time of writing) and return a capped number of rows.
- Insights also accepts OpenSearch PPL and SQL as alternative query languages; this post uses the native language because it's the one used in most docs and examples.
- Save useful queries (*Saved queries*) and put them on dashboards (`LogQueryWidget`).

> **Q&A — Logs Insights query or metric filter?**
>
> A **Logs Insights query** is *ad hoc and retrospective*: you run it when you have a question, it scans the stored logs for that time range, and you pay per GB scanned. A **metric filter** is *continuous and forward-only*: it's evaluated on every new log event as it arrives, increments a metric, and costs nothing per query; but it only sees events ingested *after* you create it, and it only produces numbers. Investigate with Insights; once you know a pattern matters enough to alarm on, turn it into a metric (filter or EMF).

## CloudWatch Metrics

### What a metric is

A **metric** is a time series: a sequence of **datapoints**, each a timestamp and a value (plus a unit). "Number of objects in this bucket, per day" or "this function's error count, per minute" are metrics.

Metrics are identified by a hierarchy:

- **Namespace**: a container that keeps metrics from different sources apart. AWS services use `AWS/<Service>`: `AWS/Lambda`, `AWS/DynamoDB`, `AWS/SQS`, `AWS/EC2`. Namespaces starting with `AWS/` are reserved for AWS; your own go in namespaces like `CrumbCo/OrderApi`.
- **Metric name**: e.g. `Errors`, `ConsumedReadCapacityUnits`, `OrdersPlaced`.
- **Dimensions**: name/value pairs that identify *which* thing the metric is about: `FunctionName=order-api`, `TableName=orders`, `QueueName=bake-queue`. A metric can have several dimensions (up to 30 at the time of writing).

**The key rule: a metric is uniquely identified by namespace + name + the full set of dimensions.** `Errors{FunctionName=order-api}` and `Errors{FunctionName=photo-resizer}` are *different metrics*. So is `Errors` with no dimensions at all. When you browse metrics in the console, it groups them by their dimension sets ("By Function Name", "By Resource", "Across All Functions"). Those groups aren't separate concepts; it's the console organising metrics by which dimensions they carry.

DynamoDB is a good example: almost all its metrics carry a `TableName` dimension, so you can look at each table on its own. Some add `Operation` (`GetItem`, `Query`…) or `GlobalSecondaryIndexName`, which gives you separate metrics for each index.

> **Q&A — Dimension or a different metric name?**
>
> Use **dimensions** for "the same measurement about different things" (errors *per function*, orders *per cake type*), and **different metric names** for different measurements (errors vs duration). The trap is **cardinality**: each unique combination of dimension values is a separate custom metric, billed monthly. `CakeType` (5 values) is fine. `OrderId` or `CustomerId` as a dimension creates a new metric per order: thousands of metrics, a large bill, and graphs nobody can read. High-cardinality detail belongs in *logs* (searchable with Insights), not metric dimensions.

### Statistics, periods and resolution

You never look at raw datapoints directly. You ask for a **statistic** over a **period**:

- **Period**: the time bucket, e.g. 60 seconds or 5 minutes.
- **Statistic**: how to combine the datapoints in each bucket: `Sum`, `Average`, `Minimum`, `Maximum`, `SampleCount`, **percentiles** (`p50`, `p90`, `p99`, `p99.9`), trimmed mean (`TM(10%:90%)`) and others.

Choose the statistic deliberately. For a count-type metric such as "invalid cake size errors" you want **Sum** per period (the console's default is often Average, which for a counter emitting `1`s is always 1 and tells you nothing). For latency, use percentiles.

> **Q&A — Average or p99?**
>
> Suppose 98 requests take 100 ms and 2 take 5 seconds. The **average** is about 200 ms: looks fine. The **p99** (the value below which 99% of requests fall) is 5 s: two in a hundred customers wait five seconds. Users *feel* the tail, and in a microservice architecture tails compound (a page that calls 10 services is likely to hit at least one slow p99). Alarm and set SLOs on **p95/p99** latency; use averages for capacity-style metrics like CPU utilisation, where they're meaningful. Percentiles need the raw distribution, so CloudWatch can compute them for metrics published as individual values or value/count arrays, but not from pre-aggregated statistic sets.

**Resolution**: standard metrics have 1-minute granularity; **high-resolution** custom metrics can go down to 1 second (useful for fast-reacting alarms, at higher cost). Some built-in metrics are coarser: EC2 **basic monitoring** publishes every 5 minutes (free), **detailed monitoring** every minute (paid); S3 storage metrics (`BucketSizeBytes`, `NumberOfObjects`) are daily.

**Retention** is automatic and tiered, at the time of writing: sub-minute datapoints for 3 hours, 1-minute for 15 days, 5-minute for 63 days, 1-hour for 455 days (15 months). Older data is aggregated, not deleted outright. You can't delete a metric; it disappears from search after it stops receiving data.

### Built-in metrics worth knowing

Many AWS services publish metrics automatically, at no extra cost. The ones people actually alarm on:

| Service | Metric(s) | Why it matters |
|---|---|---|
| **Lambda** | `Errors`, `Invocations` | Error *rate* = Errors / Invocations |
| | `Duration` (use p99) | Latency; approaching the timeout? |
| | `Throttles` | Concurrency limit hit: requests rejected (sync) or delayed (async) |
| | `ConcurrentExecutions` | How close you are to the account/function concurrency limit |
| | `AsyncEventsDropped`, `AsyncEventAge` | Async invocations dropped or waiting too long |
| | `IteratorAge` | For stream sources (Kinesis, DynamoDB Streams): how far behind processing is |
| **API Gateway** | `5XXError`, `4XXError`, `Latency`, `Count` | What clients actually experience |
| **SQS** | `ApproximateAgeOfOldestMessage` | Processing delay: the single best "are consumers keeping up?" signal |
| | `ApproximateNumberOfMessagesVisible` (on the **DLQ**) | Anything > 0 in a dead-letter queue means messages failed repeatedly |
| **DynamoDB** | `ThrottledRequests`, `ReadThrottleEvents`, `WriteThrottleEvents` | Capacity or hot-partition problems |
| | `ConsumedRead/WriteCapacityUnits` | Usage vs provisioned capacity; drives auto scaling |
| | `SuccessfulRequestLatency`, `SystemErrors` | Service-side latency and errors |
| **EC2** | `CPUUtilization`, `NetworkIn/Out`, `StatusCheckFailed` | Load and instance health. **Memory and disk usage are not built-in**: install the CloudWatch agent |
| **S3** | `BucketSizeBytes`, `NumberOfObjects` (daily, free) | Growth and cost; per-request metrics (`4xxErrors`, `FirstByteLatency`) are opt-in and paid |
| **Step Functions** | `ExecutionsFailed`, `ExecutionsTimedOut` | Failed workflows and sagas (see [Distributed Transactions](15-distributed-transactions-sagas.md)) |
| **ALB** | `HTTPCode_Target_5XX_Count`, `TargetResponseTime`, `UnHealthyHostCount` | Backend health behind a load balancer (see [Scaling and Load Balancing](17-scaling-and-load-balancing.md)) |

The full list per service is in the [AWS services that publish CloudWatch metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/aws-services-cloudwatch-metrics.html) page.

### Custom metrics

Built-in metrics describe the health of *AWS services*. They can't tell you how many customers picked an invalid cake size, how many orders were placed per cake type, or how long the payment provider took. Those are **custom metrics**, and every real application needs them. There are three ways to create them.

#### Option 1: `PutMetricData`

Call the CloudWatch API directly. You don't create the metric first: it's created the first time you publish to it.

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

cloudwatch.put_metric_data(
    Namespace="CrumbCo/OrderApi",          # your own namespace; "AWS/..." is reserved
    MetricData=[{
        "MetricName": "OrdersPlaced",
        "Dimensions": [
            {"Name": "Service", "Value": "order-api"},
            {"Name": "CakeType", "Value": "lemon-drizzle"},
        ],
        "Unit": "Count",
        "Value": 1.0,
    }],
)
```

A single request can carry many metrics (up to 1,000 per request and 1 MB at the time of writing), and each entry can use `Values`/`Counts` arrays to send many observations at once. Good for batch jobs, scripts and long-running processes that aggregate in memory and flush periodically.

The downsides: each call is a synchronous network request (latency in your hot path, a failure mode to handle, an API cost at scale), and it ties your application code to CloudWatch. That makes it awkward to migrate an existing application to the cloud, since you have to add CloudWatch calls throughout it.

#### Option 2: metric filters on logs

Let your application just *log*, and have CloudWatch derive the metric. A **metric filter** is attached to a log group and has:

- a **filter pattern**: which log events count. Text patterns (`"INVALID_CAKE_SIZE"`, `?ERROR ?Exception`), JSON patterns (`{ $.errorCode = "INVALID_CAKE_SIZE" }`, `{ $.latencyMs > 1000 }`), or space-delimited patterns for formats like access logs;
- a **metric** to publish to (namespace, name), a **value** per match (usually `1`, or a field such as `$.latencyMs`), and optionally a **default value** (e.g. `0`) published for periods with no matches, so the metric has no gaps;
- optionally **dimensions** taken from JSON fields of the log event (keep them low-cardinality).

Your code stays plain: `print()` (or a logger) writes to the function's log group. To log to a different log group from arbitrary code, use `put_log_events`, but for Lambda the built-in log group (or a custom one configured on the function) is the norm.

When viewing a metric-filter metric, remember to set the statistic to **Sum** to see total occurrences per period.

Limits: filters only apply to events ingested after the filter is created (no backfill), and they produce simple counts or values. They can't compute percentiles from a value you didn't log.

#### Option 3: Embedded Metric Format (EMF)

**EMF** combines the two: you write a single *structured log line* that contains both context and a special `_aws` block telling CloudWatch which fields are metrics. CloudWatch Logs extracts the metrics asynchronously. No `PutMetricData` call, no metric filter to maintain, and the log line keeps all the high-cardinality context for Insights queries.

```json
{
  "_aws": {
    "Timestamp": 1797602521133,
    "CloudWatchMetrics": [{
      "Namespace": "CrumbCo/OrderApi",
      "Dimensions": [["Service"], ["Service", "CakeType"]],
      "Metrics": [{ "Name": "OrdersPlaced", "Unit": "Count" },
                  { "Name": "PaymentLatency", "Unit": "Milliseconds" }]
    }]
  },
  "Service": "order-api",
  "CakeType": "lemon-drizzle",
  "OrdersPlaced": 1,
  "PaymentLatency": 412,
  "orderId": "ord-17"
}
```

This one line produces `OrdersPlaced` and `PaymentLatency` both per `Service` and per `Service + CakeType`, while `orderId` (not a dimension) stays only in the log, searchable but not billed as a metric. In Lambda, just print the line; the Lambda log pipeline recognises EMF automatically. On EC2/ECS, the CloudWatch agent handles it. Libraries generate the JSON for you: the `aws-embedded-metrics` packages, and the `Metrics` utility in Powertools for AWS Lambda.

> **Q&A — PutMetricData, metric filter or EMF?**
>
> | | `PutMetricData` | Metric filter | EMF |
> |---|---|---|---|
> | Code change | CloudWatch API calls in your code | None: just log | Log a specific JSON shape |
> | Latency/failure in request path | Yes (network call) | No | No |
> | Defined where | Code | Infrastructure (filter on log group) | Code |
> | Percentiles from raw values | Yes | Limited (value per match) | Yes |
> | Context for debugging | Separate from logs | In the matching log line | Same line as the metric |
> | Cost | Metric + API requests | Metric + log ingestion | Metric + log ingestion |
> | Best for | Batch jobs, non-log environments | Existing/legacy apps, counting error lines, logs you don't control | New Lambda/container code |
>
> Rule of thumb: new code in Lambda or containers → **EMF**. An application you can't or don't want to change, or counting errors in third-party logs → **metric filter**. Periodic jobs that aggregate first → **`PutMetricData`**.

### Metric math, Metrics Insights and anomaly detection

- **Metric math** combines metrics with expressions: error rate is `100 * errors / invocations`; `IF(invocations > 0, …, 0)` avoids dividing by zero; `SUM(METRICS())` adds series. You can graph and alarm on expressions.
- **Metrics Insights** is a SQL-like query over metrics, e.g. `SELECT MAX(Duration) FROM SCHEMA("AWS/Lambda", FunctionName) GROUP BY FunctionName ORDER BY MAX() DESC LIMIT 10` ("my ten slowest functions"), usable in graphs and alarms.
- **Anomaly detection** learns a metric's normal pattern (including daily and weekly seasonality) and draws an expected band; you can alarm when the metric leaves the band instead of choosing a fixed threshold. Useful for traffic-like metrics where "normal" changes with time of day.

## CloudWatch Alarms

A metric that nobody watches is just a graph. Nobody can sit in front of a dashboard all day, so for a metric to be really useful it needs an **alarm**: a rule that watches a metric (or a math expression) and changes state when it crosses a threshold, triggering **actions**.

### How an alarm evaluates

An alarm has:

- the **metric** (or expression), **statistic** and **period**, e.g. `Sum` of `InvalidCakeSize` per 1 minute;
- a **threshold** and **comparison operator**, e.g. `>= 5`;
- **evaluation periods (N)** and **datapoints to alarm (M)**: "M out of the last N periods must breach". `3 out of 3` is strict and slow; `2 out of 3` tolerates one quiet minute; `1 out of 1` is fast and noisy;
- **missing data treatment**: what a period with *no* datapoint means. `missing` (default: ignore it in the evaluation and, if everything is missing, go to INSUFFICIENT_DATA), `notBreaching` (treat as good; right for error counts that only exist when errors happen), `breaching` (treat as bad; right for heartbeat-style metrics where silence means something died), or `ignore` (keep the current state).

An alarm is always in one of three **states**:

| State | Meaning |
|---|---|
| `OK` | The metric is within the threshold |
| `ALARM` | The metric breached for M of the last N periods |
| `INSUFFICIENT_DATA` | Just created, or not enough data to decide |

**Actions fire on state transitions**, not continuously. An alarm that goes `OK → ALARM` sends one notification and doesn't repeat it every minute while still in `ALARM`. You can also attach actions to the `OK` transition ("recovered") and to `INSUFFICIENT_DATA`.

> **Q&A — Period, evaluation periods or datapoints to alarm?**
>
> **Period** is the size of each time bucket the statistic is computed over (60 s). **Evaluation periods** (N) is how many recent buckets the alarm looks at (5). **Datapoints to alarm** (M) is how many of those must breach (3). "Error rate > 5% in 3 of the last 5 one-minute periods" means: look at the last five minutes, alarm if at least three were bad. Shorter periods and smaller M react faster but flap more. Time-to-alarm is roughly M × period (plus up to a minute or two of metric delivery delay).

### Alarm actions

| Action | Use |
|---|---|
| **SNS topic** | The workhorse. Subscribe email, SMS, an HTTPS endpoint, a Lambda, or a paging tool (PagerDuty, Opsgenie and others integrate via SNS). Chat notifications to Slack/Teams via Amazon Q Developer in chat applications (formerly AWS Chatbot). |
| **Lambda function** | Run code directly on state change (e.g. auto-remediation, rich notifications) |
| **EC2 Auto Scaling** | Scale out/in a group; the basis of step scaling policies (see [Scaling and Load Balancing](17-scaling-and-load-balancing.md)) |
| **EC2 actions** | Stop, terminate, reboot or **recover** an instance (e.g. on `StatusCheckFailed_System`) |
| **Systems Manager** | Create an OpsItem for operations teams to track |

### Severity and routing

In production a system has many alarms, and they must not all be treated equally, or people learn to ignore them (**alarm fatigue**). Give every alarm a severity, and route by severity:

| Severity | Example | Action |
|---|---|---|
| **High (SEV1/2): page** | Order API error rate > 5% for 3 min; checkout p99 > 3 s; DLQ has messages for payment events | SNS → paging tool → on-call engineer's phone, day or night |
| **Medium: same business day** | Invalid-size errors spiking (maybe a broken form on the mobile app); a single queue slowly growing | SNS → team chat channel / ticket |
| **Low: informational** | Cost anomalies, a certificate expiring in 30 days | Ticket or daily digest |

Good alarm hygiene:

- **Alarm on symptoms, not causes.** "Customers get errors" (API 5XX rate) and "orders wait" (SQS oldest message age) are what matter. High CPU is a cause; if users are happy, a busy CPU doesn't need to wake anyone.
- **Every paging alarm has a runbook** linked in the alarm description: what it means, the dashboard to open, first steps.
- **Use rates, not counts**, for anything that scales with traffic: 50 errors per minute is a disaster at 100 requests per minute and noise at 100,000.
- **Composite alarms** combine alarms with `AND`/`OR`/`NOT` logic (`ALARM(HighErrorRate) AND ALARM(HighLatency)`), to page only when a combination is true or to suppress child alarms during a known incident or deployment. They cut noise considerably.
- **Test the notification path.** `aws cloudwatch set-alarm-state` forces a state change so you can verify the page actually arrives before a real incident.

A note on "built-in alarms": CloudWatch doesn't come with a set of default alarms for your account. The alarms you may find already in the console were created *by other services on your behalf*. For example, enabling DynamoDB auto scaling or a target-tracking scaling policy creates `TargetTracking-…` alarms that drive the scaling. They're plumbing, not useful for humans, and you shouldn't edit them. The alarms that protect your users are ones you create, typically on the built-in metrics in the table above plus your custom metrics.

### The typical setup

Putting the pipeline together, the most common CloudWatch pattern looks like this:

```mermaid
flowchart LR
    APP[Application code<br/>structured JSON logs] --> LG[(Log group)]
    LG -- "metric filter / EMF" --> M[Custom metrics]
    AWS[AWS services] -- built-in --> BM[Built-in metrics]
    M --> A1{{Alarm: low severity}}
    BM --> A2{{Alarm: high severity}}
    M --> A2
    A1 --> T1[SNS: team chat / ticket]
    A2 --> T2[SNS: pager / on-call]
    A2 --> AUTO[Auto Scaling / Lambda remediation]
    LG --> LI[Logs Insights: investigate]
```

Generate logs from your application → translate the important ones into metrics → alarm on those metrics with different severities → notify or act. Dashboards and traces help humans investigate once an alarm fires.

## Dashboards

A **CloudWatch dashboard** is a customisable page of widgets: line and stacked graphs, single numbers, gauges, alarm status, text (Markdown, good for runbook links) and Logs Insights query results. Dashboards can mix metrics from several regions and, with cross-account observability, several accounts. Many services also have **automatic dashboards** in the CloudWatch console.

What makes a dashboard useful in an incident:

- **Top row answers "are users OK?"**: request rate, error rate, p99 latency, for the user-facing entry point.
- **Then one section per dependency**: DynamoDB throttles, queue age, payment provider latency.
- **Put alarm thresholds on graphs** (horizontal annotations) so a reader sees how close to alarming each metric is.
- **Consistent time ranges and periods**; avoid 30 tiny widgets nobody can read.
- **Define dashboards in code** (the lab does) so every environment gets the same one and changes are reviewed.

Pricing at the time of writing: a few dashboards are free; beyond that, about $3 per dashboard per month.

## Distributed tracing with AWS X-Ray

In a microservice system, one customer click may pass through API Gateway, three Lambda functions, DynamoDB, SQS and an external payment API. Logs tell you what each piece said; metrics tell you each piece's averages. Neither tells you **where the time went for this particular request**. That's what **distributed tracing** does.

### Concepts

- A **trace** is the full journey of one request, identified by a **trace ID**.
- It's made of **segments** (the work done by one service, e.g. the order-api Lambda) and **subsegments** (finer work inside a service: a DynamoDB call, an HTTP call to Stripe, a block of your code).
- **Context propagation**: the trace ID travels with the request between services in a header (`X-Amzn-Trace-Id` for X-Ray, `traceparent` for W3C/OpenTelemetry), so each service's segment joins the same trace. Many AWS services propagate it for you (API Gateway, Lambda, SQS, SNS, EventBridge, Step Functions).
- **Annotations** are indexed key/value pairs you add to segments (e.g. `cakeType`, `customerTier`) so you can search for traces with them; **metadata** is unindexed extra detail.
- **Sampling**: recording every request is expensive, so tracers sample. X-Ray's default rule records the first request each second plus 5% of additional requests; you can define custom rules (e.g. 100% of `/checkout`, 1% of health checks).
- The **trace map** (formerly service map) draws the services and their connections, with latency and error rates on each edge, built automatically from traces.

```
Trace 1-6762a1f3-…   total 1.82 s
├─ API Gateway  /orders POST                    ▕██                    ▏  14 ms
└─ Lambda order-api                             ▕ ██████████████████   ▏ 1.79 s
    ├─ DynamoDB PutItem orders                  ▕  █                   ▏  11 ms
    ├─ HTTPS POST api.payments.example          ▕   ███████████████    ▏ 1.61 s   ← here's your problem
    └─ SQS SendMessage bake-queue               ▕                  █   ▏   8 ms
```

### Turning it on

- **Lambda**: enable **active tracing** (`tracing: lambda.Tracing.ACTIVE` in CDK). Lambda then records a segment for every sampled invocation. To get subsegments for AWS SDK calls and HTTP calls *inside* your function, instrument the code: with OpenTelemetry (AWS Distro for OpenTelemetry, ADOT, provides a Lambda layer), with Powertools' `Tracer`, or with the X-Ray SDK.
- **API Gateway, Step Functions, SNS, EventBridge**: a tracing toggle on the stage, state machine or resource.
- **ECS/EKS/EC2**: run the ADOT collector or the CloudWatch agent alongside the app (as a sidecar in ECS; the sidecar pattern is discussed in [Resilience Patterns](14-resilience-patterns.md)).

AWS now recommends **OpenTelemetry** (via ADOT or the CloudWatch agent) for new instrumentation rather than the X-Ray-specific SDKs: it's vendor-neutral, and the same instrumentation can send traces to X-Ray, CloudWatch Application Signals or a third-party backend.

> **Q&A — Traces or logs?**
>
> They answer different questions and work best together. A **trace** shows the *shape and timing* of a request across services ("1.6 s of 1.8 s was the payment call"). It's sampled and carries limited detail. **Logs** carry the *detail* ("the payment provider returned `rate_limited` for order ord-17"), for every request. Link them by putting the trace ID in every log line; then from a slow trace you can jump straight to that request's logs, and from an error log to its trace.

### Application Signals

**CloudWatch Application Signals** is CloudWatch's application performance monitoring (APM) layer. Using OpenTelemetry-based auto-instrumentation, it automatically collects the standard request metrics (call volume, availability, latency, faults and errors) per service and per operation, links them to traces, and lets you define **SLOs** on them directly. For teams that don't want to hand-assemble metrics, alarms and SLOs, it's the quickest path.

## SLIs, SLOs and error budgets

All of the above produces a lot of numbers. **Service level objectives** turn them into a decision tool: how reliable must this be, and are we on track?

- An **SLI (service level indicator)** is a measurement of user-facing behaviour, usually as a ratio of good events to valid events. "Proportion of `POST /orders` requests that return non-5XX in under 1 s."
- An **SLO (service level objective)** is a target for an SLI over a window. "99.9% of order requests succeed in under 1 s, measured over 28 days."
- An **SLA (service level agreement)** is a *contract* with consequences (usually credits) if a level isn't met. AWS publishes SLAs for its services. Your SLOs should be stricter than any SLA you offer, so you notice problems before they cost money.
- The **error budget** is what the SLO allows to go wrong: 99.9% over 28 days is 0.1% × 40,320 minutes ≈ **40 minutes** of full outage, or the equivalent in partial failures. While budget remains, ship features; when it's spent, prioritise reliability work.

> **Q&A — SLI, SLO or SLA?**
>
> **SLI** = what you measure (success rate of order requests). **SLO** = the internal target for it (99.9% over 28 days). **SLA** = the external promise with penalties (99.5%, or the customer gets a credit). Engineers own SLIs and SLOs; lawyers and sales are involved in SLAs. Most internal services need SLOs and never need an SLA.

**Alert on the budget, not on every blip.** A refined approach from Google's SRE practice is **burn-rate alerting**: page when the error budget is being consumed much faster than sustainable. For a 30-day SLO, a burn rate of 14.4 sustained over an hour means 2% of the monthly budget gone in that hour: page. A burn rate of 1–2 over several hours: ticket. Pairing a long window with a short one (e.g. 1 hour and 5 minutes) makes the alert fire fast and reset fast once the problem stops. In CloudWatch you can build this with metric math (error ratio over the window divided by the allowed ratio) and composite alarms, or use Application Signals SLOs, which compute attainment and burn rate for you.

Useful frameworks for choosing what to measure:

- **The four golden signals** (Google SRE): **latency**, **traffic**, **errors**, **saturation** (how full the most constrained resource is).
- **RED** for request-driven services: **R**ate, **E**rrors, **D**uration.
- **USE** for resources: **U**tilisation, **S**aturation, **E**rrors.

## Hands-on lab: an observable order API

You'll build Crumb & Co.'s order API as a Lambda function with full observability:

- structured JSON logs into a log group with 1-week retention;
- an **EMF** custom metric (`OrdersPlaced`, by service and cake type);
- a **metric filter** counting `INVALID_CAKE_SIZE` errors;
- three **alarms** with two severities, notifying two SNS topics;
- a **dashboard** with graphs, a Logs Insights widget and alarm status;
- **X-Ray** active tracing;
- then **Logs Insights** queries from the CLI.

> **Cost note.** At the time of writing, the CloudWatch free tier includes 10 custom metrics, 10 alarms, 3 dashboards and 5 GB of log data per month, and X-Ray includes 100,000 traces recorded per month. This lab creates about 6 custom metric series, 3 alarms and 1 dashboard and ingests well under 1 MB of logs; Lambda and SNS email usage stays in the free tier. If your account is already using its free allowances, expect a few cents (custom metrics are prorated hourly). Clean up at the end.

**Prerequisites:** AWS account, AWS CLI v2 configured, Node.js 20+, CDK CLI, Python 3 with boto3, and a bootstrapped account/region (see [Infrastructure as Code](08-infrastructure-as-code.md)). Region: `us-east-1`.

### Step 1: Create the project

```bash
mkdir observable-orders && cd observable-orders
cdk init app --language typescript
mkdir lambda scripts
```

### Step 2: Write the function

`lambda/order_api.py`:

```python
import json
import random
import time

SERVICE = "order-api"
NAMESPACE = "CrumbCo/OrderApi"
VALID_SIZES = {6, 8, 10, 12}   # inches


def log(level, message, **fields):
    """One structured JSON log event per call."""
    print(json.dumps({"level": level, "message": message, "service": SERVICE, **fields}))


def record_order_metric(cake):
    """Embedded Metric Format: CloudWatch turns this log line into metrics."""
    print(json.dumps({
        "_aws": {
            "Timestamp": int(time.time() * 1000),
            "CloudWatchMetrics": [{
                "Namespace": NAMESPACE,
                "Dimensions": [["Service"], ["Service", "CakeType"]],
                "Metrics": [{"Name": "OrdersPlaced", "Unit": "Count"}],
            }],
        },
        "Service": SERVICE,
        "CakeType": cake,
        "OrdersPlaced": 1,
    }))


def handler(event, context):
    started = time.time()
    ctx = {"orderId": event.get("orderId", "unknown"), "requestId": context.aws_request_id}

    time.sleep(random.uniform(0.02, 0.25))           # pretend to do work
    if event.get("simulate") == "slow":
        time.sleep(2)                                 # a slow dependency

    if event.get("simulate") == "crash":
        log("ERROR", "Payment provider unavailable", errorCode="PAYMENT_PROVIDER_DOWN", **ctx)
        raise RuntimeError("payment provider unavailable")   # counted in Lambda's Errors metric

    size = event.get("sizeInches")
    if size not in VALID_SIZES:
        log("WARN", "Rejected order: invalid cake size",
            errorCode="INVALID_CAKE_SIZE", sizeInches=size, **ctx)
        return {"statusCode": 400, "body": "invalid cake size"}

    cake = event.get("cake", "custom")
    record_order_metric(cake)
    log("INFO", "Order accepted", cake=cake, sizeInches=size,
        latencyMs=int((time.time() - started) * 1000), **ctx)
    return {"statusCode": 201, "body": json.dumps({"orderId": ctx["orderId"]})}
```

Note `errorCode` is a stable machine-readable field separate from the human `message`, and `orderId` is in the log (searchable) but *not* a metric dimension (it would explode cardinality).

### Step 3: Define the infrastructure

Replace `lib/observable-orders-stack.ts`:

```typescript
import { Stack, StackProps, Duration, RemovalPolicy, CfnOutput } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as logs from 'aws-cdk-lib/aws-logs';
import * as cloudwatch from 'aws-cdk-lib/aws-cloudwatch';
import * as cwActions from 'aws-cdk-lib/aws-cloudwatch-actions';
import * as sns from 'aws-cdk-lib/aws-sns';
import * as subs from 'aws-cdk-lib/aws-sns-subscriptions';

export class ObservableOrdersStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    // ---- Logs: our own log group, with retention, owned by the stack ----
    const logGroup = new logs.LogGroup(this, 'OrderApiLogs', {
      logGroupName: '/crumbco/order-api',
      retention: logs.RetentionDays.ONE_WEEK,
      removalPolicy: RemovalPolicy.DESTROY,          // lab only
    });

    const fn = new lambda.Function(this, 'OrderApi', {
      runtime: lambda.Runtime.PYTHON_3_12,
      handler: 'order_api.handler',
      code: lambda.Code.fromAsset('lambda'),
      timeout: Duration.seconds(10),
      memorySize: 256,
      logGroup,                                       // write here instead of /aws/lambda/<name>
      tracing: lambda.Tracing.ACTIVE,                 // X-Ray
    });

    // ---- Metric filter: count INVALID_CAKE_SIZE log events ----
    const invalidSizeFilter = logGroup.addMetricFilter('InvalidCakeSizeFilter', {
      filterPattern: logs.FilterPattern.stringValue('$.errorCode', '=', 'INVALID_CAKE_SIZE'),
      metricNamespace: 'CrumbCo/OrderApi',
      metricName: 'InvalidCakeSize',
      metricValue: '1',
      defaultValue: 0,                                // publish 0 when nothing matches
    });
    const invalidSize = invalidSizeFilter.metric({
      statistic: cloudwatch.Stats.SUM, period: Duration.minutes(1),
    });

    // ---- Metric from EMF (no filter needed; created by the log line) ----
    const ordersPlaced = new cloudwatch.Metric({
      namespace: 'CrumbCo/OrderApi',
      metricName: 'OrdersPlaced',
      dimensionsMap: { Service: 'order-api' },
      statistic: cloudwatch.Stats.SUM,
      period: Duration.minutes(1),
    });

    // ---- Built-in metrics, combined with metric math ----
    const errorRate = new cloudwatch.MathExpression({
      expression: 'IF(invocations > 0, 100 * errors / invocations, 0)',
      usingMetrics: {
        errors: fn.metricErrors({ statistic: cloudwatch.Stats.SUM }),
        invocations: fn.metricInvocations({ statistic: cloudwatch.Stats.SUM }),
      },
      period: Duration.minutes(1),
      label: 'Error rate (%)',
    });
    const p99Duration = fn.metricDuration({ statistic: cloudwatch.Stats.p(99), period: Duration.minutes(1) });

    // ---- Notification routing by severity ----
    const pageTopic = new sns.Topic(this, 'PageOnCall');      // high severity
    const ticketTopic = new sns.Topic(this, 'TeamTickets');   // low severity
    const email = this.node.tryGetContext('alarmEmail');
    if (email) {
      pageTopic.addSubscription(new subs.EmailSubscription(email));
      ticketTopic.addSubscription(new subs.EmailSubscription(email));
    }

    // ---- Alarms ----
    const highErrorRate = new cloudwatch.Alarm(this, 'HighErrorRate', {
      alarmName: 'order-api-high-error-rate',
      alarmDescription: 'SEV2: >5% of order requests failing. Runbook: https://wiki.example/runbooks/order-api',
      metric: errorRate,
      threshold: 5,
      comparisonOperator: cloudwatch.ComparisonOperator.GREATER_THAN_THRESHOLD,
      evaluationPeriods: 5,
      datapointsToAlarm: 3,
      treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
    });

    const slowOrders = new cloudwatch.Alarm(this, 'SlowOrders', {
      alarmName: 'order-api-p99-latency',
      alarmDescription: 'SEV2: p99 order latency above 1.5 s',
      metric: p99Duration,
      threshold: 1500,                                // milliseconds
      comparisonOperator: cloudwatch.ComparisonOperator.GREATER_THAN_THRESHOLD,
      evaluationPeriods: 3,
      datapointsToAlarm: 2,
      treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
    });

    const invalidSizeSpike = new cloudwatch.Alarm(this, 'InvalidSizeSpike', {
      alarmName: 'order-api-invalid-cake-size',
      alarmDescription: 'Low severity: many invalid sizes; is a client form broken?',
      metric: invalidSize,
      threshold: 5,
      comparisonOperator: cloudwatch.ComparisonOperator.GREATER_THAN_OR_EQUAL_TO_THRESHOLD,
      evaluationPeriods: 3,
      datapointsToAlarm: 2,
      treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
    });

    for (const alarm of [highErrorRate, slowOrders]) {
      alarm.addAlarmAction(new cwActions.SnsAction(pageTopic));
      alarm.addOkAction(new cwActions.SnsAction(pageTopic));     // "recovered" message
    }
    invalidSizeSpike.addAlarmAction(new cwActions.SnsAction(ticketTopic));

    // ---- Dashboard ----
    const dashboard = new cloudwatch.Dashboard(this, 'Dashboard', {
      dashboardName: 'crumbco-order-api',
    });
    dashboard.addWidgets(
      new cloudwatch.TextWidget({
        markdown: '# Order API\nUser-facing health first. Runbook: https://wiki.example/runbooks/order-api',
        width: 24, height: 2,
      }),
    );
    dashboard.addWidgets(
      new cloudwatch.GraphWidget({
        title: 'Traffic', width: 8,
        left: [fn.metricInvocations({ statistic: cloudwatch.Stats.SUM, period: Duration.minutes(1) }), ordersPlaced],
      }),
      new cloudwatch.GraphWidget({
        title: 'Error rate (%)', width: 8, left: [errorRate],
        leftAnnotations: [{ value: 5, label: 'alarm', color: cloudwatch.Color.RED }],
      }),
      new cloudwatch.GraphWidget({
        title: 'Latency p99 (ms)', width: 8, left: [p99Duration],
        leftAnnotations: [{ value: 1500, label: 'alarm', color: cloudwatch.Color.RED }],
      }),
    );
    dashboard.addWidgets(
      new cloudwatch.GraphWidget({ title: 'Invalid cake sizes / min', width: 8, left: [invalidSize] }),
      new cloudwatch.LogQueryWidget({
        title: 'Errors by code', width: 8,
        logGroupNames: [logGroup.logGroupName],
        queryLines: [
          'fields @timestamp, errorCode',
          'filter ispresent(errorCode)',
          'stats count(*) as n by errorCode',
          'sort n desc',
        ],
      }),
      new cloudwatch.AlarmStatusWidget({
        title: 'Alarms', width: 8, alarms: [highErrorRate, slowOrders, invalidSizeSpike],
      }),
    );

    new CfnOutput(this, 'FunctionName', { value: fn.functionName });
    new CfnOutput(this, 'LogGroupName', { value: logGroup.logGroupName });
  }
}
```

Check that `bin/observable-orders.ts` instantiates `ObservableOrdersStack` (the `cdk init` template does), then deploy, optionally passing your email for notifications:

```bash
npx cdk deploy -c alarmEmail=you@example.com
```

If you passed an email, SNS sends two "AWS Notification - Subscription Confirmation" emails. Click **Confirm subscription** in both, or no alarm emails will arrive.

```bash
FN=$(aws cloudformation describe-stacks --stack-name ObservableOrdersStack \
  --query "Stacks[0].Outputs[?OutputKey=='FunctionName'].OutputValue" --output text)
```

### Step 4: Generate traffic

`scripts/traffic.py`:

```python
"""Invoke the order API for N seconds. mode=normal (mostly good) or mode=bad (mostly invalid)."""
import json
import random
import sys
import time

import boto3

fn, seconds = sys.argv[1], int(sys.argv[2])
mode = sys.argv[3] if len(sys.argv) > 3 else "normal"
lam = boto3.client("lambda", region_name="us-east-1")
cakes = ["lemon-drizzle", "chocolate", "red-velvet"]

end, i = time.time() + seconds, 0
while time.time() < end:
    payload = {"orderId": f"ord-{i:05d}", "cake": random.choice(cakes),
               "sizeInches": random.choice([6, 8, 10, 12])}
    r = random.random()
    if mode == "bad" or r < 0.10:
        payload["sizeInches"] = 7                     # invalid size
    elif r < 0.13:
        payload["simulate"] = "crash"
    elif r < 0.16:
        payload["simulate"] = "slow"
    resp = lam.invoke(FunctionName=fn, Payload=json.dumps(payload))
    print(i, payload.get("simulate", ""), payload["sizeInches"], resp.get("FunctionError", "ok"))
    i += 1
    time.sleep(0.3)
```

Run normal traffic for three minutes:

```bash
python3 scripts/traffic.py "$FN" 180
```

While it runs, watch the logs arrive in another terminal:

```bash
aws logs tail /crumbco/order-api --follow --format short
```

You'll see `START`/`END`/`REPORT` lines from Lambda, your JSON lines, and the EMF lines.

### Step 5: Explore metrics

Metrics appear a minute or two after the first datapoints. In the console go to **CloudWatch → Metrics → All metrics**:

1. Open the **CrumbCo/OrderApi** namespace. You'll see groupings like **Service** and **CakeType, Service**: the dimension sets from your EMF line, plus a group with no dimensions holding `InvalidCakeSize` from the metric filter.
2. Graph `OrdersPlaced` by `CakeType, Service`, and set **Statistic = Sum**, **Period = 1 minute**. Then try **Average** to see why it's the wrong statistic for counters (always 1).
3. Open **Lambda → By Function Name** and graph `Duration` for your function with statistic `p99`, then `Average`. The `slow` requests barely move the average but dominate p99.

From the CLI:

```bash
aws cloudwatch list-metrics --namespace CrumbCo/OrderApi
```

### Step 6: Query with Logs Insights

In the console (**CloudWatch → Logs Insights**, select `/crumbco/order-api`, last 1 hour), run the queries from earlier: the error breakdown, the `REPORT` latency query, and the slowest requests. Or from the CLI:

```bash
QID=$(aws logs start-query \
  --log-group-name /crumbco/order-api \
  --start-time $(( $(date +%s) - 3600 )) --end-time $(date +%s) \
  --query-string 'filter @type = "REPORT"
    | stats count(*) as invocations, avg(@duration) as avgMs, pct(@duration, 99) as p99Ms,
            count(@initDuration) as coldStarts by bin(1m)' \
  --query queryId --output text)

sleep 5    # queries run asynchronously
aws logs get-query-results --query-id "$QID" --output json | head -60
```

If `status` is `Running`, wait and run `get-query-results` again. Try the `parse` mechanics too, on Lambda's plain-text `REPORT` line:

```
filter @message like /^REPORT/
| parse @message "Billed Duration: * ms" as billedMs
| stats sum(billedMs) as totalBilledMs
```

(Insights already exposes `@billedDuration`; parsing it yourself shows how to handle any unstructured format.)

### Step 7: Trigger alarms

Run bad traffic for four minutes. The invalid-size alarm needs ≥ 5 per minute in 2 of 3 minutes:

```bash
python3 scripts/traffic.py "$FN" 240 bad
```

Watch the states:

```bash
aws cloudwatch describe-alarms --alarm-name-prefix order-api \
  --query 'MetricAlarms[].{name:AlarmName,state:StateValue,reason:StateReason}' --output table
```

Within a few minutes `order-api-invalid-cake-size` goes to `ALARM` and the ticket topic emails you. Open the dashboard (**CloudWatch → Dashboards → crumbco-order-api**) and see the spike, the Logs Insights widget counting `INVALID_CAKE_SIZE`, and the alarm widget turning red.

To test the *paging* path without breaking anything, force a state change:

```bash
aws cloudwatch set-alarm-state --alarm-name order-api-high-error-rate \
  --state-value ALARM --state-reason "Testing the paging path"
```

You should get the page email; the alarm returns to `OK` at its next evaluation (and the OK action sends a "recovered" email).

### Step 8: Look at a trace

Open **CloudWatch → X-Ray traces → Traces** (or **Trace Map**). Filter for traces with response time > 1 s, and open one of the `slow` requests: you'll see the Lambda service segment, the function's segment with its **Initialization** (on cold starts) and **Invocation** subsegments, and where the two seconds went. With the function instrumented with OpenTelemetry or Powertools' `Tracer`, each DynamoDB and HTTP call would appear as its own subsegment too.

### Step 9: Clean up

```bash
npx cdk destroy
```

This removes the function, the log group (because of `RemovalPolicy.DESTROY`), the metric filter, alarms, topics and dashboard. Custom metrics can't be deleted; they stop being billed once no new data arrives and disappear from the console after about two weeks. Check **CloudWatch → Log groups** for any leftover `/aws/lambda/…` groups from other experiments and delete them.

## Production practice

### Instrument for questions you'll be asked

- **Every request** logs one structured "summary" line at the end with outcome, latency and key business fields (order ID, cake type, client app version). This line answers most incident questions.
- **Correlation IDs everywhere.** Generate (or accept from the client) a request ID at the edge, pass it through every call and message, and log it in every service along with the trace ID. Step Functions execution names, SQS message attributes and EventBridge event `detail` are good carriers.
- **Business metrics, not just technical ones.** `OrdersPlaced` dropping to zero at 7 p.m. on a Friday is an incident even if every technical metric is green. An alarm on "orders per 15 minutes below the anomaly band" catches what error alarms miss.
- **Log at boundaries**: incoming request, outgoing call result, and errors with full context. Don't log inside tight loops.

### What to alarm on, per service type

| Component | Page on | Ticket on |
|---|---|---|
| Public API (API Gateway/ALB) | 5XX rate, p99 latency (or SLO burn rate) | 4XX spikes |
| Lambda | Error rate, throttles on critical functions | Duration approaching timeout, `AsyncEventsDropped` |
| SQS consumers | `ApproximateAgeOfOldestMessage` above the business deadline | DLQ messages visible > 0 (page if it's payments) |
| Streams (Kinesis, DynamoDB Streams) | `IteratorAge` growing | |
| DynamoDB | Sustained throttling on user-facing tables | Consumed vs provisioned capacity trending up |
| Step Functions | `ExecutionsFailed` on business-critical workflows | `ExecutionsTimedOut` |
| EC2 | `StatusCheckFailed` (with auto-recover action) | Memory/disk via CloudWatch agent |

### Security

- **Never log secrets or personal data**: card numbers, passwords, tokens, full addresses. Log IDs instead. Use data protection policies as a safety net.
- **Encrypt sensitive log groups with a KMS key** (log groups are always encrypted at rest; a customer-managed key adds control and auditability).
- **Restrict who can read logs**: `logs:GetLogEvents` and `logs:StartQuery` on production log groups are effectively access to production data. See [IAM](02-iam.md).
- **Centralise** logs and metrics into a monitoring account with **CloudWatch cross-account observability**, so application accounts can't tamper with their own audit trail.

### Cost

CloudWatch is often a top-five line item for serverless teams. The usual culprits:

| Cost driver | Fix |
|---|---|
| Log ingestion from verbose/DEBUG logging | Log levels set by config; sample debug logs; drop health-check noise |
| Logs kept forever | Retention on every log group; export old logs to S3 |
| Custom metric cardinality (IDs as dimensions) | Keep IDs in logs; only low-cardinality dimensions |
| Logs Insights scanning huge ranges | Narrow time range and log groups; use metrics for recurring questions |
| High-resolution metrics/alarms everywhere | Use 1-second resolution only where seconds matter |
| Too many dashboards / API polling by third-party tools | Consolidate; check `GetMetricData` request volume |

### Common mistakes

- **No retention** on log groups; the bill creeps up forever.
- **Wrong statistic**: averaging a counter, or alarming on average latency.
- **Alarms on raw counts** that fire every peak hour and never at night.
- **Missing data misread**: an error-count alarm stuck in `INSUFFICIENT_DATA` because errors are rare (use `notBreaching` or a metric filter default value of 0), or a heartbeat alarm that stays `OK` when the producer dies (use `breaching`).
- **Alarms with no owner or runbook**, which become noise and get muted.
- **Only infrastructure metrics**: CPU looks fine while customers can't check out.
- **Lambda-created log groups** outside your IaC, which survive stack deletion and have no retention.

## How this connects to the rest of AWS

- **[Scaling and Load Balancing](17-scaling-and-load-balancing.md)**: alarms on CPU, request count or queue depth are what drive Auto Scaling; ELB health checks are a form of monitoring.
- **[Messaging and Events](13-messaging-and-events.md)**: queue age and DLQ depth are the key signals for asynchronous systems. CloudWatch alarm state changes are themselves events on EventBridge, so you can route them anywhere.
- **[Distributed Transactions and Sagas](15-distributed-transactions-sagas.md)**: tracing and correlation IDs are how you follow a saga across services; Step Functions metrics show failed sagas.
- **[Resilience Patterns](14-resilience-patterns.md)**: circuit-breaker state, retry counts and fallback usage are metrics worth emitting; observability agents often run as sidecars.
- **[Security in Depth](18-security-in-depth.md)**: CloudTrail, GuardDuty and Security Hub are the security side of observability.
- **[Data Engineering](19-data-engineering.md)**: logs exported to S3 and queried with Athena for long-term analysis.

## References

- Amazon CloudWatch Logs: [Concepts (log events, streams, groups)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatchLogsConcepts.html), [Logs Insights query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html), [Supported logs and discovered fields](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_AnalyzeLogData-discoverable-fields.html), [Creating metrics from log events using filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html), [Filter pattern syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html), [Log classes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html), [Quotas](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/cloudwatch_limits_cwl.html)
- Amazon CloudWatch: [Metrics concepts (namespaces, dimensions, statistics, resolution, retention)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html), [AWS services that publish CloudWatch metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/aws-services-cloudwatch-metrics.html), [Publishing custom metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html), [Embedded Metric Format specification](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html), [Using metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html), [Using Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html), [Composite alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html), [Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html), [Application Signals](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Application-Monitoring-Sections.html), [Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- AWS X-Ray: [Concepts (segments, subsegments, sampling, annotations)](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html), [Using Lambda with X-Ray](https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html); [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction)
- AWS Lambda: [Working with Lambda function logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html), [Lambda metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics.html)
- AWS CDK: [aws-logs module, including exposing a metric on a metric filter](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_logs-readme.html), [aws-cloudwatch module](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_cloudwatch-readme.html)
- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Powertools for AWS Lambda (Python)](https://docs.powertools.aws.dev/lambda/python/latest/): Logger, Metrics (EMF) and Tracer utilities
- Google, *Site Reliability Engineering*, ch. 4 (Service Level Objectives) and ch. 6 (Monitoring Distributed Systems, the four golden signals); *The Site Reliability Workbook*, ch. 5 (Alerting on SLOs, burn rates). Free online at sre.google/books.
- Martin Kleppmann, *Designing Data-Intensive Applications*, ch. 1 (describing performance: percentiles, tail latency and tail-latency amplification).
- Chris Richardson, *Microservices Patterns*, ch. 11 (developing production-ready services: health checks, log aggregation, distributed tracing, application metrics, audit logging).
