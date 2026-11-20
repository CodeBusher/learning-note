# Designing a Production System on AWS with the Well-Architected Framework: The Crumb & Co. Capstone

This is the final post in the series. It's for readers who have met the individual AWS building blocks (storage, IAM, networking, compute, databases, caching, messaging, resilience patterns, observability, security, data engineering) and now want to put them together the way a senior engineer would: starting from requirements, making one decision at a time with its trade-offs written down, and then checking the result against a structured standard. First we learn that standard, the **AWS Well-Architected Framework**, properly: its six pillars, its design principles, the Well-Architected Tool and lenses. Then we design the complete system for **Crumb & Co.**, the bakery we've followed all series: it started with one web page where customers upload a photo of the cake they want, and now has a mobile app, eight shops, holiday rushes and an owner who wants analytics. At the end we build a reduced but real version with AWS CDK v2 in TypeScript and tear it down again.

## TL;DR

- The **Well-Architected Framework** is AWS's codified set of questions and best practices for judging a cloud workload, organised into six **pillars**: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability. It's a way of *asking the right questions*, not a checklist that gives you a passing grade.
- Architecture is choosing between trade-offs. Every serious decision should record what was chosen, what was rejected and why, and which pillar it favours at whose expense (e.g. multi-region improves reliability but costs money and operational complexity).
- The free **Well-Architected Tool** in the console runs a structured review of a workload, flags **high-risk** and **medium-risk issues**, records **milestones**, and produces an improvement plan. **Lenses** add domain-specific questions (Serverless, SaaS, Data Analytics, Machine Learning, and custom lenses you write yourself).
- Crumb & Co.'s design is serverless and event-driven: CloudFront + S3 for the web app; API Gateway + Lambda for the API; Cognito for identity; DynamoDB (single-table) for orders; presigned S3 uploads for photos; a Step Functions **saga** for the order/payment flow; DynamoDB Streams → EventBridge for domain events; SQS + DLQs in front of every consumer; Firehose → S3 → Athena/QuickSight for analytics; all defined in CDK and deployed by a pipeline across separate accounts.
- Design reliability from failure modes, not from hope: for each dependency ask "what happens when it is slow, down, duplicated, or overloaded?" Idempotency keys, retries with backoff and jitter, DLQs, timeouts, and canary deployments with automatic rollback handle most of them.
- Estimate cost from **usage drivers** (requests, GB-seconds, writes, GB stored, GB transferred, monthly active users), not from a list of services. For this design, identity (per-user pricing) and observability are larger line items than compute, which surprises most people.
- A design is never "done". The pillar-by-pillar review ends with a list of accepted risks and an improvement plan, which is exactly what the framework intends.

---

## Why a framework? The problem with "it works"

By this point in the series, you can make almost anything *work* on AWS. A Lambda function that writes to DynamoDB works. An EC2 instance with a database on its local disk works too, right up until the instance is replaced and the data vanishes. A bucket that anyone can write to works, until someone fills it with 4 TB of other people's files on your bill.

"It works" is a statement about today's happy path. Production systems fail along predictable lines that have nothing to do with the happy path:

- A deploy at 5 p.m. on 23 December breaks checkout, and nobody knows how to roll back.
- An access key committed to a public repository is used within minutes to mine cryptocurrency.
- One Availability Zone has a bad hour, and the single database instance lived in it.
- Holiday traffic is ten times normal, and the function hits its account concurrency limit.
- Costs triple and nobody notices for six weeks.
- The service is fast, secure and reliable, and also runs at 4% utilisation on oversized machines around the clock.

After reviewing thousands of customer architectures, AWS's solutions architects noticed the same few dozen questions catching almost all of these problems. In 2015 they published those questions and the reasoning behind them as the **AWS Well-Architected Framework**. It started with four pillars (security, reliability, performance efficiency, cost optimization); **operational excellence** was added in 2016 and **sustainability** in late 2021. AWS revises the content regularly (most recently re-organising best practices and rewriting several pillars), so always check the current version of the pillar whitepapers.

Two things make it worth learning even if you never use the console tool:

1. **It gives a shared vocabulary.** "This design has a high-risk issue under REL 10 (fault isolation)" is a precise statement that two engineers, or an engineer and an auditor, can discuss.
2. **It makes trade-offs explicit.** Every pillar pulls in a different direction. The framework doesn't tell you which to favour; it makes sure you *chose* rather than drifted.

> **Q&A — Is a Well-Architected review an audit or a certification?**
>
> Neither. There's no score, no pass/fail and no certificate. A review is a conversation, usually an hour or a few, in which the team answers the framework's questions honestly about one **workload** and records where its practice differs from the best practice. The output is a list of risks and an improvement plan the team *owns*. Treating it as an exam ("answer so that everything is green") defeats the purpose: the value is in the risks you surface, not in the ones you hide. Compliance frameworks such as SOC 2, PCI DSS or ISO 27001 are the audits; Well-Architected overlaps with them but is an engineering tool.

---

## The Well-Architected Framework from zero

### Vocabulary

The framework uses a handful of terms precisely:

| Term | Meaning | Crumb & Co. example |
|---|---|---|
| **Component** | Code, configuration and AWS resources that together deliver against one requirement; often owned by one team | The photo-upload component: a bucket, a presign function, a thumbnail function |
| **Workload** | A set of components that together deliver business value; the unit you review | "Online custom-cake ordering" |
| **Architecture** | How components work together in a workload; how they communicate and interact is usually the focus of diagrams | The diagrams later in this post |
| **Milestone** | A recorded snapshot of the architecture and its review answers at a point in time | "v2 launch, before holiday season 2026" |
| **Technology portfolio** | The collection of workloads an organisation runs | Ordering, staff scheduling, the accounting integration |
| **Best practice** | A specific practice the framework recommends, grouped under a question | "Use temporary credentials" |
| **Risk** | The gap between your current practice and a best practice, rated **high** or **medium** | "Long-lived access keys used by CI" = high risk |

### The general design principles

Before the pillars, the framework lists a few cloud-wide principles. They're worth understanding because they explain *why* cloud architecture differs from data-centre architecture:

1. **Stop guessing your capacity needs.** On-premises you buy for the peak and waste the rest, or buy for the average and fall over at the peak. In the cloud, scale with demand: Crumb & Co. doesn't buy "Christmas servers".
2. **Test systems at production scale.** You can build a full-size copy of production for a day, load-test it and delete it, paying only for that day.
3. **Automate with architectural experimentation in mind.** If infrastructure is code ([post 08](08-infrastructure-as-code.md)), trying a different design is a branch and a deploy, and undoing it is another deploy.
4. **Consider evolutionary architectures.** Decisions aren't permanent. Design so that you *can* change the database or compute model later, because you will.
5. **Drive architectures using data.** Decide with metrics ([post 16](16-observability.md)), not opinions: "p99 latency doubled when we added the cache" beats "caches are fast".
6. **Improve through game days.** Rehearse failures on purpose (shut down a dependency, throttle a table) so the first time you meet a failure isn't during a real incident.

### The six pillars

Each pillar has a definition, a set of **design principles**, a set of **focus areas** (sometimes called best-practice areas), and numbered **questions** (OPS 1–11, SEC 1–11, REL 1–13, PERF 1–5, COST 1–11, SUS 1–6 at the time of writing; the exact count changes between revisions). We'll go through each in turn, deeply enough that you could lead a review.

#### 1. Operational Excellence

**Definition:** the ability to support development and run workloads effectively, gain insight into their operation, and continuously improve the processes and procedures that deliver business value.

In plain words: can your team ship changes safely, know what's happening in production, respond when something breaks, and get better each time?

**Design principles:**

- **Organize teams around business outcomes.** The team that owns "ordering" owns its code, infrastructure, alarms and on-call, end to end.
- **Implement observability for actionable insights.** Logs, metrics and traces that answer "is the customer experience OK?", with alarms that tell someone what to *do*.
- **Safely automate where possible.** Deployments, rollbacks, runbooks: anything a tired human might do wrong at 3 a.m.
- **Make frequent, small, reversible changes.** Ten small deploys are safer than one big one, because each is easy to understand and to roll back.
- **Refine operations procedures frequently.** Runbooks rot; review them after every incident and game day.
- **Anticipate failure.** Run "pre-mortems": assume the launch failed and ask why.
- **Learn from all operational events and metrics.** Blameless post-incident reviews, shared across teams.
- **Use managed services.** Every server you don't operate is a pager alert you don't get.

**Focus areas:** *Organization* (priorities, operating model, culture), *Prepare* (design for operations, deployment safety, operational readiness), *Operate* (understand workload health, respond to events), *Evolve* (learn, share, improve).

**Key AWS services and practices:** CloudFormation/CDK ([post 08](08-infrastructure-as-code.md)), CodePipeline and CDK Pipelines, CloudWatch and X-Ray ([post 16](16-observability.md)), Systems Manager (runbooks/Automation, Parameter Store), AWS AppConfig (feature flags), Lambda aliases with CodeDeploy canary deployments.

**Typical high-risk issues:** manual console changes in production; deployments without a rollback plan; alarms that fire but have no runbook; no defined owner for a workload.

#### 2. Security

**Definition:** the ability to protect data, systems and assets while taking advantage of cloud technologies to improve your security posture.

**Design principles:**

- **Implement a strong identity foundation.** Least privilege, separation of duties, central identity management, no long-lived credentials ([post 02](02-iam.md)).
- **Maintain traceability.** Log and monitor every action and change in real time (CloudTrail, Config), and alert on what matters.
- **Apply security at all layers.** Edge, network, load balancer, compute, application, data: defence in depth ([post 18](18-security-in-depth.md)).
- **Automate security best practices.** Security controls defined as code and checked in the pipeline.
- **Protect data in transit and at rest.** Classify data, encrypt it, control who can decrypt it.
- **Keep people away from data.** Prefer tools and dashboards over direct database access; humans touching production data is how both mistakes and leaks happen.
- **Prepare for security events.** Have an incident response plan and practise it.

**Focus areas:** *Security foundations* (accounts, shared responsibility, governance), *Identity and access management*, *Detection*, *Infrastructure protection*, *Data protection*, *Incident response*, *Application security*.

**Key AWS services:** AWS Organizations and SCPs, IAM Identity Center, IAM roles, KMS, Secrets Manager, CloudTrail, AWS Config, GuardDuty, Security Hub, WAF, Shield, Amazon Inspector, Macie.

**Typical high-risk issues:** root user without MFA; IAM users with access keys used by applications; wildcard (`*`) policies; publicly accessible buckets or databases; no CloudTrail in some regions; secrets in environment variables or source code.

#### 3. Reliability

**Definition:** the ability of a workload to perform its intended function correctly and consistently when it's expected to, including the ability to operate and test the workload through its whole lifecycle.

Before the principles, three terms that people mix up:

- **Availability** is the fraction of time the workload is usable: `available time / total time`, or for request-based systems `successful requests / total requests`.
- **Resilience** is the ability to *recover* from disruption (failures, load spikes, bad deploys) and keep meeting the requirements.
- **Reliability** is the broadest: does it do the right thing, consistently, over its life? Resilience is one ingredient; correctness and good change management are others.

**Design principles:**

- **Automatically recover from failure.** Monitor KPIs and trigger automatic recovery (health checks, retries, redeployments) when a threshold is breached.
- **Test recovery procedures.** Untested backups are hopes, not backups. Restore one every quarter.
- **Scale horizontally to increase aggregate workload availability.** Many small resources instead of one big one, so one failure takes out a small fraction ([post 17](17-scaling-and-load-balancing.md)).
- **Stop guessing capacity.** Monitor utilisation and scale with demand instead of hitting a ceiling.
- **Manage change through automation.** Changes to infrastructure go through code and pipelines, never hand edits.

**Focus areas:** *Foundations* (service quotas, network topology), *Workload architecture* (service design, distributed-system interactions), *Change management* (monitoring, adapting to demand, implementing change), *Failure management* (backups, fault isolation, designing to withstand component failure, testing, disaster recovery planning).

##### Availability arithmetic

Availability targets are usually written as "nines". It's worth having a feel for what they mean:

| Availability | Downtime per year | Downtime per 30-day month |
|---|---|---|
| 99% | ~3.65 days | ~7.2 hours |
| 99.9% | ~8.8 hours | ~43 minutes |
| 99.95% | ~4.4 hours | ~22 minutes |
| 99.99% | ~53 minutes | ~4.3 minutes |
| 99.999% | ~5.3 minutes | ~26 seconds |

Two rules let you estimate a design's availability:

- **Hard dependencies in series multiply.** If a request must pass through four components that are each 99.95% available, the best you can expect is `0.9995⁴ ≈ 99.8%`. Every extra hard dependency *lowers* your ceiling.
- **Redundant copies in parallel compound the other way.** Two independent copies each 99% available give `1 − (1 − 0.99)² = 99.99%`, *provided* failures are independent and failover works. That's why spreading across Availability Zones ([post 01](01-cloud-and-aws-fundamentals.md)) is so powerful, and why "independent" is the word to interrogate: two instances in the same AZ share a failure domain.

The practical lessons: make as many dependencies as possible *soft* (if the thumbnail service is down, orders still go through), and remove dependencies from the critical path (send the confirmation email *asynchronously*).

##### RTO, RPO and disaster recovery strategies

> **Q&A — RTO or RPO?**
>
> **Recovery Time Objective (RTO)** is the maximum acceptable time between the disruption and restoring service: "how long can we be down?". **Recovery Point Objective (RPO)** is the maximum acceptable data loss, measured as time: "how many minutes of orders can we afford to lose?". They're independent. A nightly backup restored in 20 minutes gives a good RTO (20 min) and a poor RPO (up to 24 hours). Continuous replication with a manual, day-long failover gives the opposite. The business sets both; architecture is how you meet them, and the tighter they are, the more it costs.

AWS describes four disaster recovery (DR) strategies for losing a whole Region, in increasing order of cost and decreasing RTO/RPO:

| Strategy | What runs in the recovery Region | Typical RPO / RTO | Cost |
|---|---|---|---|
| **Backup & restore** | Nothing but backups (and IaC to rebuild) | Hours / hours | Lowest |
| **Pilot light** | Data replicated live; compute defined but off or minimal | Minutes / tens of minutes | Low |
| **Warm standby** | A scaled-down but fully working copy | Seconds–minutes / minutes | Medium |
| **Multi-site active/active** | Full production serving traffic in each Region | Near zero / near zero | Highest, plus hardest consistency problems ([post 11](11-distributed-data.md)) |

Note that *within* a Region, AWS's managed services (S3, DynamoDB, Lambda, SQS, Step Functions) are already spread across multiple AZs. Region-level DR is a separate decision you should make deliberately, not by default.

#### 4. Performance Efficiency

**Definition:** the ability to use cloud resources efficiently to meet performance requirements, and to maintain that efficiency as demand changes and technologies evolve.

**Design principles:**

- **Democratize advanced technologies.** Consume hard things (machine learning, NoSQL at scale, media transcoding) as managed services rather than building expertise in operating them.
- **Go global in minutes.** Deploy to Regions near users, or put content at edge locations with a CDN ([post 12](12-caching-and-cdn.md)).
- **Use serverless architectures.** Remove the need to run and scale servers yourself ([post 07](07-serverless-and-microservices.md)).
- **Experiment more often.** Compare instance types, memory sizes or databases with real tests; it's cheap.
- **Consider mechanical sympathy.** Choose the technology that matches how your data is accessed: a key-value store for key lookups, a columnar format for analytics scans, a queue for buffering.

**Focus areas:** *Architecture selection*, *Compute and hardware*, *Data management*, *Networking and content delivery*, *Process and culture*.

**Typical high-risk issues:** choosing a database because it's familiar rather than because it fits the access pattern; no load testing before known peaks; serving static content from application servers instead of a CDN; never revisiting instance types or memory settings.

#### 5. Cost Optimization

**Definition:** the ability to run systems that deliver business value at the lowest price point.

Note "lowest price point *that delivers the value*", not "lowest price". Cutting the DynamoDB backups saves money and destroys value.

**Design principles:**

- **Implement cloud financial management.** Someone owns cost; it's measured, reported and part of engineering decisions ("FinOps").
- **Adopt a consumption model.** Pay for what you use; turn dev environments off at night; prefer pay-per-request services when load is spiky.
- **Measure overall efficiency.** Track business output per dollar: *cost per order* is a better metric than *total bill*.
- **Stop spending money on undifferentiated heavy lifting.** Patching database servers doesn't make cakes better; let AWS do it.
- **Analyze and attribute expenditure.** Tag everything so each cost can be traced to a workload, team and environment.

**Focus areas:** *Practice cloud financial management*, *Expenditure and usage awareness*, *Cost-effective resources*, *Manage demand and supply resources*, *Optimize over time*.

**Key AWS services:** AWS Budgets, Cost Explorer, Cost Anomaly Detection, cost allocation tags, Savings Plans and Reserved capacity ([post 05](05-compute-ec2.md)), Compute Optimizer, the AWS Pricing Calculator.

#### 6. Sustainability

**Definition:** the ability to continually improve sustainability impacts by reducing energy consumption and increasing efficiency across all components of a workload, maximising the benefits from provisioned resources and minimising the total resources required.

Under the shared responsibility model, AWS is responsible for the sustainability *of* the cloud (efficient data centres, renewable energy procurement); you're responsible for sustainability *in* the cloud (how much you provision, store, move and compute).

**Design principles:**

- **Understand your impact.** Measure it (the Customer Carbon Footprint Tool in the billing console gives an account-level view) and relate it to business output.
- **Establish sustainability goals.** For example, reduce compute per order by 20% this year.
- **Maximize utilization.** An idle server still draws power. Right-size, and prefer services that share capacity (serverless, managed).
- **Anticipate and adopt new, more efficient hardware and software offerings.** E.g. AWS Graviton (ARM) processors, which give better performance per watt.
- **Use managed services.** Shared infrastructure runs at higher utilisation than yours would.
- **Reduce the downstream impact of your cloud workloads.** Send fewer, smaller bytes to customers' devices (compressed images, less polling) so *their* devices do less work.

**Focus areas:** *Region selection*, *Alignment to demand*, *Software and architecture*, *Data*, *Hardware and services*, *Process and culture*.

A pleasant fact: sustainability and cost optimisation point the same way about 90% of the time. Deleting data you don't need, right-sizing, and avoiding idle resources help both.

### Pillars pull against each other

The framework is clear that you'll trade pillars against each other, *except* security and operational excellence, which you should almost never sacrifice. Common tensions:

| Decision | Favours | Costs |
|---|---|---|
| Multi-Region active/active | Reliability, Performance (latency) | Cost, Operational complexity, Sustainability (duplicate resources) |
| Aggressive caching | Performance, Cost | Reliability of *freshness* (stale data), more moving parts |
| Provisioned concurrency / always-on capacity | Performance (no cold starts) | Cost, Sustainability (idle capacity) |
| Spot instances | Cost | Reliability (interruptions) unless the workload tolerates them |
| Fine-grained microservices | Operational agility for big teams | Performance (network hops), Cost, Operational overhead for small teams |
| Keeping every log forever | Security (forensics), Operational insight | Cost, Sustainability |

The right answer depends on the business. A bank and a bakery should make different choices for the same diagram.

> **Q&A — Pillar or lens?**
>
> A **pillar** is one *dimension* of quality (security, cost…) that applies to every workload. A **lens** is a *domain-specific* extension that adds questions and best practices for a particular kind of workload, cutting across all pillars. The Serverless Applications Lens, for example, asks reliability questions specific to Lambda (concurrency limits, event-source retries, DLQs) and cost questions specific to pay-per-request pricing. You apply the base framework (itself delivered as the "Well-Architected Framework lens") to every workload, and add lenses that match what the workload is.

### The Well-Architected Tool

The **AWS Well-Architected Tool** is a free service in the AWS console (you pay nothing for the tool itself). It turns the framework into a guided review:

1. **Define a workload.** Name, description, owner, environment (production or pre-production), Regions, account IDs, and optionally an AWS Service Catalog AppRegistry application to link the resources.
2. **Choose lenses.** The Well-Architected Framework lens is applied automatically; add others from the **lens catalog** (AWS-published) or **custom lenses** you've authored or that were shared with you.
3. **Optionally apply a profile.** A **profile** captures business context (e.g. "early-stage, cost-sensitive" or "regulated, availability-critical") so the tool prioritises the questions that matter most for that context.
4. **Answer the questions.** For each question, tick the best practices you follow, mark questions or practices as not applicable with a reason, and add notes. Each question links to the relevant whitepaper guidance.
5. **Review risks.** The tool rates each question as **high risk (HRI)**, **medium risk (MRI)** or no risk, based on which best practices are missing.
6. **Save a milestone.** A point-in-time snapshot, so you can compare "before holiday 2025" with "before holiday 2026".
7. **Work the improvement plan.** A prioritised list of missing best practices with links to guidance. Teams typically turn HRIs into tickets (there's a Jira integration for this) and revisit.

Other features worth knowing: workloads can be **shared** with other accounts or your whole organisation (so a central architecture team can review); **review templates** pre-fill common answers across many similar workloads; **Trusted Advisor** checks can be shown alongside questions so you see real resource findings next to the self-assessment; there's a **consolidated report** across workloads; and everything is available through an API (`wellarchitected` in boto3 and the AWS CLI) so you can automate reporting.

**Custom lenses** are JSON documents that define pillars, questions, choices and the rules that turn missing choices into risks. Companies use them to encode internal standards ("all customer data is tagged with a data-classification tag") so reviews check those too.

**Lenses in the catalog** at the time of writing include, among others, the Serverless Applications, SaaS, Data Analytics, Machine Learning, Generative AI, IoT, Container Build, Financial Services Industry and Games Industry lenses. For Crumb & Co. we'd apply the base framework plus the **Serverless Applications Lens**; the **SaaS Lens** is worth reading for its tenant-isolation thinking, because "many shops sharing one system" is a multi-tenant problem.

> **Q&A — Well-Architected Tool, Trusted Advisor, or Security Hub?**
>
> They answer different questions. The **Well-Architected Tool** is a *self-assessment of practices and design*: humans answer questions like "how do you test recovery?", which no scanner can see. **AWS Trusted Advisor** *inspects your actual resources* for known issues across cost, security, fault tolerance, performance and service limits (e.g. "this EBS volume is unattached", "this security group allows 0.0.0.0/0 on port 22"); the number of checks available depends on your support plan. **Security Hub** aggregates *security findings* from GuardDuty, Inspector, Macie, Config rules and its own control checks against standards such as the AWS Foundational Security Best Practices. A mature team uses all three: the review sets direction, and the scanners tell you whether reality matches.

---

## Designing Crumb & Co.'s platform

Now the practical part. We'll follow the workflow experienced engineers use for any system design, whether in an interview or a real design document:

1. Clarify the requirements (functional and non-functional).
2. Back-of-the-envelope estimation.
3. API design.
4. Data model.
5. High-level architecture.
6. Decisions and trade-offs, one at a time.
7. "Fancy" requirements: error handling, deduplication, ordering.
8. Cross-cutting concerns: scalability, availability, security, observability, cost.

Then we'll review the result pillar by pillar.

### 1. Requirements

**The business today.** Crumb & Co. has grown from one shop to **eight shops in two cities**. Customers order custom cakes on the website or the new iOS/Android app: they choose a shop and a pickup date, describe the cake, upload one or more reference photos, and pay. Bakers at each shop see that shop's queue of orders by pickup date and move orders through statuses (*placed → confirmed → baking → ready → collected*). Customers get notified at each step. The owner wants weekly analytics: orders by shop, popular cake styles, lead time, revenue.

**Functional requirements:**

| # | Requirement |
|---|---|
| F1 | Browse shops, menus and availability (web + mobile) |
| F2 | Place a custom order with 1–5 reference photos, a pickup shop and date |
| F3 | Pay online (card, wallets) |
| F4 | Each shop's staff see and update their own shop's queue, and only theirs |
| F5 | Customers see order status and get notified (email; push for app users; SMS if opted in) |
| F6 | Each shop has a daily custom-cake capacity; orders beyond it are refused for that day |
| F7 | Owner analytics, refreshed at least daily |

**Non-functional requirements (agreed with the owner):**

| # | Requirement |
|---|---|
| N1 | Ordering availability 99.9% monthly (≈ 43 minutes of failed ordering a month is the absolute maximum) |
| N2 | Placing an order: p95 latency under 1 second, excluding the payment page |
| N3 | Holiday peaks (Mother's Day, Christmas week) at 10× normal traffic, with no pre-planning beyond quota checks |
| N4 | **RPO ≤ 1 minute** for orders and payments; **RTO ≤ 4 hours** for a full Region loss, ≤ 15 minutes for anything less |
| N5 | Never charge a customer twice; never accept an order beyond a shop's capacity |
| N6 | Keep card data out of Crumb & Co.'s systems entirely (minimise PCI DSS scope) |
| N7 | Infrastructure cost proportional to orders; a quiet January should cost much less than December |
| N8 | Two developers and one part-time ops person maintain everything |

N8 is the most important requirement on the page, and it's easy to forget. A design that needs a Kubernetes expert on call is wrong for this company no matter how elegant it is.

### 2. Back-of-the-envelope estimation

Estimates don't need to be right; they need to be within a factor of a few, so you know whether you're designing for 10 requests per second or 10,000.

- **Orders:** ~2,000 per day normally → ~60,000 per month. Peak day ~20,000.
- **Order rate:** 2,000/day over a 12-hour active window ≈ 0.05 orders/s on average. Peak hour on the peak day: say 15% of 20,000 in one hour ≈ 3,000/hour ≈ **under 1 order/s**. Even at 10× safety margin, that's a few orders per second.
- **API requests:** browsing, status checks and staff dashboards ≈ 50 requests per order → ~3 million requests/month; peak ≈ 50 requests/s.
- **Photos:** 2 photos/order × ~3 MB = 6 MB/order → ~360 GB/month of originals; thumbnails ~5% of that.
- **Order data:** ~2 KB per order item plus a few status records → ~0.5 GB/year. Tiny.
- **Users:** ~40,000 monthly active users (most customers order once or twice a year, so many accounts, few logins each).
- **Events:** ~8 domain events per order (placed, payment succeeded, confirmed, status changes, notifications sent) → ~500,000/month.

Conclusions that shape the design:

- **Throughput is low.** Nothing here needs sharding cleverness or big clusters; any managed service handles it. The real challenges are **spikiness** (10× peaks), **correctness** (no double charges, no overbooking) and **a tiny team**.
- **Storage is dominated by photos**, which belong in object storage with lifecycle rules, not in a database.
- **Per-user costs matter** because there are many users per order.

### 3. API design

A REST-style API, used by both the web app and the mobile app:

| Method & path | Who | Purpose |
|---|---|---|
| `GET /shops`, `GET /shops/{shopId}/menu`, `GET /shops/{shopId}/availability?month=` | Anyone | Browse (cacheable) |
| `POST /uploads` | Signed-in customer | Returns a presigned S3 URL and a `photoKey` |
| `POST /orders` (header `Idempotency-Key`) | Signed-in customer | Creates an order in `PENDING_PAYMENT`; returns the payment page URL |
| `GET /orders/{orderId}`, `GET /me/orders` | Owning customer | Status |
| `GET /shops/{shopId}/queue?date=` | Staff of that shop | The baker's list |
| `PATCH /orders/{orderId}/status` | Staff of that shop | Move along *confirmed → baking → ready → collected* |
| `POST /webhooks/payments` | The payment provider | Payment succeeded/failed notifications (signature-verified) |

Two design points to notice. `POST /orders` requires an **idempotency key**, a client-generated unique ID (a UUID) sent with the request, so that if the mobile app's request times out on a train and the app retries, the server recognises the retry and returns the same order instead of creating a second one ([post 14](14-resilience-patterns.md)). And photos don't travel through the API at all; the API only hands out permission to upload them (decision D4 below).

### 4. Data model

The orders component uses **DynamoDB** ([post 10](10-nosql-dynamodb.md)) with a **single-table design**: several entity types live in one table, distinguished by key prefixes, so each access pattern is a single `GetItem` or `Query`.

Start from access patterns, not entities:

| Access pattern | Key condition |
|---|---|
| Get an order by ID | `PK = ORDER#<id>`, `SK = META` |
| Get an order's status history | `PK = ORDER#<id>`, `SK begins_with EVENT#` |
| A shop's queue for a date | GSI1: `GSI1PK = SHOP#<shopId>#<date>`, sorted by `GSI1SK = <pickupTime>#<orderId>` |
| A customer's orders, newest first | GSI2: `GSI2PK = CUSTOMER#<customerId>`, `GSI2SK = <createdAt>` |
| A shop's remaining capacity on a date | `PK = SHOP#<shopId>`, `SK = CAPACITY#<date>` |
| Shop profile and menu | `PK = SHOP#<shopId>`, `SK = PROFILE` / `MENU#<itemId>` |
| Has this idempotency key been used? | `PK = IDEMP#<key>`, `SK = IDEMP` (expires via TTL) |

The capacity rule (F6, N5) becomes one conditional write:

```text
UpdateItem  PK=SHOP#07, SK=CAPACITY#2026-12-24
  SET reserved = reserved + 1
  CONDITION reserved < capacity
```

If two customers race for the last slot, DynamoDB serialises the two conditional updates on that item; exactly one succeeds and the other gets `ConditionalCheckFailedException`. No locks, no transactions across services. Could this item become a **hot key** on Christmas Eve? A single item supports up to 1,000 write units per second; we expect a handful. Not a concern at this scale, but it's the kind of question to ask.

### 5. High-level architecture

```mermaid
flowchart LR
    subgraph Clients
        WEB["Web app (SPA)"]
        MOB["iOS / Android app"]
        STAFF["Staff tablets in shops"]
    end

    subgraph Edge
        CF["CloudFront + AWS WAF"]
    end

    subgraph Identity
        COG["Cognito user pools<br/>customers / staff"]
    end

    subgraph API
        APIGW["API Gateway HTTP API<br/>JWT authorizer"]
        LAPI["Lambda: orders, uploads,<br/>queue, webhooks"]
    end

    subgraph Data
        DDB[("DynamoDB<br/>single table + GSIs<br/>PITR, Streams")]
        S3P[("S3: photo originals")]
        S3T[("S3: thumbnails")]
        S3W[("S3: web assets")]
    end

    subgraph Workflow
        SFN["Step Functions<br/>order saga"]
        PAY["Payment provider<br/>hosted checkout"]
    end

    subgraph Events
        EB["EventBridge bus<br/>crumb-domain"]
        Q1["SQS + DLQ<br/>notifications"]
        Q2["SQS + DLQ<br/>thumbnails"]
        LN["Lambda: notifier"]
        LT["Lambda: thumbnailer"]
        SES["SES / SNS push /<br/>End User Messaging SMS"]
    end

    subgraph Analytics
        FH["Data Firehose"]
        LAKE[("S3 data lake<br/>Parquet")]
        ATH["Glue Catalog + Athena"]
        QS["QuickSight"]
    end

    WEB --> CF
    MOB --> CF
    STAFF --> CF
    WEB -. sign in .-> COG
    MOB -. sign in .-> COG
    STAFF -. sign in .-> COG
    CF --> S3W
    CF --> S3T
    CF -->|/api/*| APIGW
    APIGW --> LAPI
    LAPI --> DDB
    LAPI -->|presigned PUT| S3P
    LAPI --> SFN
    SFN --> DDB
    SFN <--> PAY
    PAY -->|webhook| APIGW
    DDB -->|Streams| EB
    S3P -->|ObjectCreated| EB
    EB --> Q1 --> LN --> SES
    EB --> Q2 --> LT --> S3T
    EB --> FH --> LAKE --> ATH --> QS
```

And the life of one order:

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer app
    participant A as API (Lambda)
    participant S3 as S3 photos
    participant D as DynamoDB
    participant W as Step Functions saga
    participant P as Payment provider
    participant E as EventBridge
    participant N as Notifier

    C->>A: POST /uploads
    A-->>C: presigned URL + photoKey
    C->>S3: PUT photo (direct)
    C->>A: POST /orders (Idempotency-Key)
    A->>D: put order PENDING_PAYMENT + idempotency record (transaction)
    A->>W: StartExecution(orderId)
    W->>D: reserve shop capacity (conditional update)
    W->>P: create checkout session
    A-->>C: 201 + payment page URL
    C->>P: pays on hosted page
    P->>A: webhook payment_succeeded (signed)
    A->>W: SendTaskSuccess(taskToken)
    W->>D: status = CONFIRMED
    D-->>E: stream record → OrderConfirmed event
    E->>N: via SQS
    N-->>C: email / push
```

### 6. The decisions, one at a time

Each decision below is written as a short **architecture decision record (ADR)**: context, decision, alternatives rejected, consequences. This is the habit the framework's Operational Excellence pillar wants: *why* survives longer than *what*.

#### D1. Accounts: separate AWS accounts per environment

- **Decision:** AWS Organizations with a management account, a **log-archive** account (CloudTrail and Config logs, write-once), a **security-tooling** account (GuardDuty and Security Hub delegated administrator), and **crumb-dev**, **crumb-staging**, **crumb-prod** workload accounts. Humans sign in through **IAM Identity Center** with short-lived credentials; nobody has IAM users. Service control policies (SCPs) deny leaving the organisation, disabling CloudTrail, and using Regions other than `us-east-1` and `us-west-2` (the DR Region). See [post 01](01-cloud-and-aws-fundamentals.md) and [post 02](02-iam.md).
- **Rejected:** one account with `-dev`/`-prod` name suffixes. It's simpler on day one, but a dev mistake (a too-broad IAM policy, a runaway loop, a `cdk destroy` in the wrong terminal) can then reach production. The account is AWS's strongest isolation boundary, for security *and* for quotas and billing.
- **Consequences:** a little more setup (AWS Control Tower can automate it), cross-account deploys from the pipeline, and clean per-environment cost reporting for free.

#### D2. Compute: Lambda behind API Gateway

- **Decision:** API handlers, workflow steps and event consumers run on **AWS Lambda** (Python, arm64/Graviton) behind an **API Gateway HTTP API** ([post 07](07-serverless-and-microservices.md)).
- **Rejected:**
  - **EC2 + Auto Scaling group** ([post 05](05-compute-ec2.md), [post 17](17-scaling-and-load-balancing.md)): patching, AMIs, capacity planning and a load balancer running 24/7 for under 1 request per second on average. Fails N7 and N8.
  - **ECS on Fargate** ([post 06](06-containers.md)): a strong option, and the one we'd move to if the API became steadily busy (say, tens of requests per second around the clock) or needed long-lived connections. Today the always-on tasks and load balancer would cost more than the Lambda bill and add container image management.
- **Consequences:** cold starts on rarely used endpoints (a few hundred ms for Python; acceptable under N2); per-function **concurrency** to manage at peak (see D11); a 15-minute maximum run time and 6 MB synchronous payload limit, which shape D4.

> **Q&A — Lambda or Fargate for an API?**
>
> Lambda bills per request and per millisecond of execution and scales to zero, so it's cheapest for spiky or low traffic and needs no capacity planning, but each environment handles one request at a time, has cold starts, and has a 15-minute limit. Fargate bills per vCPU-second and GB-second of *running tasks* whether they're busy or not, handles many concurrent requests per task, has no cold start per request, and suits steady traffic, long connections (WebSockets you manage yourself, streaming), or existing containerised apps. A useful rule of thumb: if your functions would be busy most of every second, a container is usually cheaper; if they'd mostly sit idle, Lambda is. Many systems use both.

#### D3. Front end: static SPA on S3 behind CloudFront

- **Decision:** the web app is a single-page application built to static files, stored in a private S3 bucket and served by **CloudFront** using **Origin Access Control (OAC)** so the bucket is never public ([post 03](03-storage-s3-ebs-efs.md), [post 12](12-caching-and-cdn.md)). The same distribution routes `/api/*` to API Gateway and `/img/*` to the thumbnails bucket, so the browser sees one domain (no CORS headaches) with a certificate from ACM and DNS in Route 53. **AWS WAF** is attached to the distribution with AWS managed rule groups and a rate-based rule per IP.
- **Rejected:** serving pages from application servers (wastes compute on static bytes, slower for users); a public S3 website endpoint (no HTTPS on custom domains, bucket must be public).
- **Consequences:** deploys must invalidate `index.html` (or version asset filenames so only `index.html` needs a short TTL). Menu and availability responses can be cached at the edge for 30–60 seconds, which absorbs most of the browse traffic at peak.

#### D4. Photo uploads: presigned URLs straight to S3, processed asynchronously

- **Decision:** `POST /uploads` returns a short-lived **presigned URL** (or presigned POST policy), and the client uploads directly to a private originals bucket under `uploads/<uuid>`. The bucket sends `Object Created` events to EventBridge; a thumbnailer Lambda (fed through an SQS queue) writes resized WebP images to a *separate* thumbnails bucket. Optionally, the thumbnailer calls **Amazon Rekognition** `DetectModerationLabels` to flag inappropriate images for staff review.
- **Rejected:** uploading through the API. API Gateway caps payloads at 10 MB and Lambda synchronous invocations at 6 MB; base64 encoding inflates files by a third; and every upload would burn Lambda time just copying bytes.
- **Consequences:** the server never sees the photo bytes, so it validates *after* the fact (type, size, moderation). A presigned **POST** with a `content-length-range` condition is preferred over a presigned PUT because it lets S3 enforce a maximum size. Thumbnails go to a separate bucket on purpose: writing back into the bucket that triggers the function is the classic recursive-invocation bill (Lambda now detects and stops some recursive loops, but don't rely on it). Lifecycle rules move originals to S3 Standard-IA after 30 days and Glacier Instant Retrieval after 180, and delete them after 2 years; abandoned uploads never attached to an order are deleted after 1 day.

> **Q&A — Presigned PUT URL or presigned POST?**
>
> Both let a client upload to S3 without AWS credentials, using a signature made by your backend with *its* credentials. A **presigned PUT URL** signs one specific request (bucket, key, optionally content type) and is simple to use from any HTTP client. A **presigned POST** signs a *policy document* with conditions that S3 enforces, such as `content-length-range` (min/max size) and key prefix, and is submitted as an HTML form upload. Use POST when you need S3 to enforce a size limit; use PUT for simplicity or when uploading from tools that don't do multipart form data. Either way, the URL stops working when its expiry passes *or* when the credentials that signed it expire, whichever is sooner, which matters when Lambda's temporary credentials sign it.

#### D5. Database: DynamoDB on-demand, single table

- **Decision:** DynamoDB in **on-demand** capacity mode, with point-in-time recovery (PITR), deletion protection, Streams enabled, TTL for idempotency and short-lived records, and AWS Backup copying daily backups to `us-west-2`.
- **Rejected:**
  - **Aurora PostgreSQL Serverless v2** ([post 09](09-relational-databases-rds.md)): genuinely tempting, because SQL makes ad-hoc questions easy and the team knows it. Rejected because (a) it lives in a VPC, so every Lambda that uses it needs VPC networking and connection management (RDS Proxy), (b) our access patterns are all known key lookups, and (c) the analytics questions that SQL would help with go to Athena anyway (D10). If Crumb & Co. later builds inventory and supplier management with many relationships and reporting queries, a relational database becomes the better fit for *that* component.
  - **DynamoDB provisioned capacity:** cheaper per request for steady load, but our load is spiky and small; on-demand removes capacity planning entirely.
- **Consequences:** we must design keys from access patterns up front (done above) and accept that new query patterns may need a new GSI. Strongly consistent reads are available on the base table when needed (the idempotency check uses them); GSI reads are eventually consistent, which is fine for a baker's queue that refreshes every few seconds ([post 11](11-distributed-data.md)).

> **Q&A — DynamoDB or Aurora for the core orders data?**
>
> | | DynamoDB | Aurora (PostgreSQL/MySQL) |
> |---|---|---|
> | Data model | Key-value / document; queries by key and pre-built indexes | Relational; arbitrary SQL, JOINs, ad-hoc queries |
> | Scaling | Horizontal, automatic partitioning; effectively unlimited throughput | Vertical for writes (one writer), up to 15 read replicas |
> | Connections | HTTPS API, no connection pool | TCP connections; Lambda at scale needs RDS Proxy |
> | Networking | Public AWS endpoint (IAM-auth), no VPC needed | Inside a VPC |
> | Transactions | Up to 100 items per transaction | Full ACID, any size |
> | Pricing | Per request (on-demand) or provisioned units, plus storage | Per instance-hour or ACU-hour, plus storage and I/O |
>
> Choose DynamoDB when you know your access patterns, need predictable latency at any scale, and want zero operations. Choose Aurora when the data is highly relational, queries are varied or unknown, or the team's productivity depends on SQL. Neither is "more scalable" for a bakery; the deciding factors are access patterns and operations.

#### D6. The order workflow: a Step Functions saga

Placing an order touches three things that can't share one ACID transaction: our database (order and capacity), the payment provider, and (later) notifications. This is the **saga** problem from [post 15](15-distributed-transactions-sagas.md): a sequence of local transactions, each with a **compensating transaction** that undoes it if a later step fails.

- **Decision:** a **Step Functions Standard workflow** orchestrates the critical part:
  1. `ReserveCapacity`: conditional update on the shop-day item. *Compensation:* `ReleaseCapacity`.
  2. `CreateCheckoutSession`: call the payment provider with the order ID as the provider's idempotency key.
  3. `WaitForPayment`: a `.waitForTaskToken` task with a 30-minute timeout; the payment webhook handler calls `SendTaskSuccess` or `SendTaskFailure` with the token.
  4. `ConfirmOrder`: set status `CONFIRMED`.
  - On payment failure or timeout: `ReleaseCapacity` → `CancelOrder`. If payment succeeded but confirmation keeps failing after retries: `RefundPayment` → `ReleaseCapacity` → `CancelOrder` and alert staff.
- Everything *after* confirmation (notifications, thumbnails, analytics) is **choreographed**: services react to events on the EventBridge bus without a central coordinator.
- **Rejected:**
  - **Pure choreography for the payment flow** (each service reacts to the previous one's events). For four steps with compensation it's harder to answer "where is order 4711 stuck?" and easy to create event loops. The orchestrator's execution history is an audit trail for free.
  - **Express workflows:** cheaper per execution, but limited to 5 minutes and at-least-once execution, while we wait up to 30 minutes for payment and want exactly-once step execution for money-adjacent work.
- **Consequences:** Step Functions becomes a dependency on the ordering path (it's a regional, multi-AZ managed service, so this is acceptable). Standard workflows are billed per state transition; at ~60,000 orders × ~10 transitions that's a modest line item (see the cost section).

> **Q&A — Orchestration or choreography?**
>
> In **orchestration**, one component (here a Step Functions state machine) tells each participant what to do and handles failures centrally; the flow is explicit, visible and easy to change in one place, but the orchestrator is a dependency every flow passes through. In **choreography**, participants publish and subscribe to events and nobody is in charge; it's loosely coupled and avoids a central coordinator, but the overall flow exists only implicitly, spread across many subscriptions, and is harder to trace and change. It's often claimed that choreography is "the cloud way" because it avoids a single point of failure; in practice, managed orchestrators like Step Functions are highly available regional services, so the trade-off is mostly about *visibility versus coupling*. A common, sensible hybrid is the one used here: orchestrate the short, critical, money-related flow; choreograph the long tail of reactions.

> **Q&A — Step Functions Standard or Express?**
>
> **Standard** workflows run up to one year, execute each step exactly once (unless you configure retries), keep a full execution history for 90 days, support callback patterns like `.waitForTaskToken`, and are billed per state transition. **Express** workflows run up to five minutes, are billed by number of requests and duration (much cheaper at high volume), and offer at-least-once (asynchronous) or at-most-once (synchronous) execution, with history sent to CloudWatch Logs if you enable it. Use Standard for long-running, auditable business processes like orders and payments; use Express for high-volume, short, idempotent processing such as transforming IoT events or streaming records.

#### D7. Events: transactional outbox via DynamoDB Streams into EventBridge

When the order status changes, several things must happen, and *must not be lost*. The trap is the **dual write**: code that updates DynamoDB and then calls `PutEvents` can crash between the two, leaving a confirmed order that nobody is notified about.

- **Decision:** treat the table's change stream as the outbox. **DynamoDB Streams** capture every committed change; a small publisher Lambda (or an **EventBridge Pipe**) turns `META` item changes into domain events (`OrderPlaced`, `OrderConfirmed`, `OrderStatusChanged`) on a custom EventBridge bus named `crumb-domain`. Each consumer gets its own **SQS queue with a dead-letter queue (DLQ)**, subscribed through an EventBridge rule. An EventBridge **archive** keeps 30 days of events for replay. See [post 13](13-messaging-and-events.md) and [post 15](15-distributed-transactions-sagas.md).
- **Rejected:**
  - **Explicit outbox table plus poller:** the classic pattern for relational databases; unnecessary when the database has built-in change data capture.
  - **SNS topics with SQS fan-out:** works well, but EventBridge's content-based filtering on any field (e.g. route only `status = READY` to SMS) and its archive/replay are worth more to us than SNS's lower latency and higher throughput.
  - **Lambda consumers directly as EventBridge targets:** simpler, but an SQS queue in between gives buffering, batch control, visibility into backlog (`ApproximateAgeOfOldestMessage`) and a DLQ we can redrive.
- **Consequences:** delivery is **at-least-once** end to end (streams retry, EventBridge retries, SQS redelivers). Every consumer must be **idempotent**, deduplicating on the event ID. Ordering across orders isn't guaranteed; consumers that care compare a version or timestamp on the order and ignore stale events.

> **Q&A — EventBridge, SNS or SQS for domain events?**
>
> **SQS** is a *queue*: one logical consumer group pulls messages, which buffers load and lets consumers go at their own pace. **SNS** is *pub/sub push*: one message is copied to many subscribers (SQS queues, Lambda, HTTP, email, SMS), with filtering on message attributes or body, very high throughput and low latency. **EventBridge** is an *event router*: rules match on any part of a JSON event and deliver to many target types (including other buses, other accounts, Step Functions and API destinations), with schema discovery, archive and replay, but with lower default throughput quotas per Region than SNS and somewhat higher latency. The usual composition is EventBridge or SNS for fan-out, and an SQS queue in front of each consumer for buffering and DLQs.

#### D8. Notifications

- **Decision:** a notifier service subscribes (via its SQS queue) to customer-facing events. It looks up the customer's preferences and sends **email via Amazon SES**, **push via SNS mobile push** (to APNs and FCM), and **SMS via AWS End User Messaging** only for customers who opted in. It records each sent notification keyed by event ID, so a redelivered event doesn't send a second email.
- **Rejected:** sending emails inline in the API request (adds latency and a hard dependency to the ordering path; if SES throttles, ordering fails); building on Amazon Pinpoint's engagement features, which AWS is retiring (its SMS and push capabilities continue under the End User Messaging name).
- **Consequences:** SES requires domain verification, DKIM/SPF/DMARC setup and moving out of the SES sandbox; bounce and complaint notifications must be processed so that bad addresses stop being mailed. SMS has per-message costs and country-specific registration rules, so it's opt-in only.

#### D9. Caching

- **Decision:** CloudFront caching for static assets, thumbnails and the public browse endpoints, with short TTLs for anything that changes (availability: 30 seconds). No application-level cache.
- **Rejected:** **ElastiCache** (Valkey/Redis) or **DAX** ([post 12](12-caching-and-cdn.md)). DynamoDB already answers our key lookups in single-digit milliseconds; a cache would add a VPC, a cluster to size and pay for around the clock, and cache-invalidation bugs, to save a few milliseconds nobody would notice. We'd revisit if read volume grew by orders of magnitude or if we moved to a relational database with expensive queries.
- **Consequences:** a customer may see availability that's up to 30 seconds stale. That's acceptable because the capacity check at order time is authoritative (the conditional write in D6), so stale availability can only cause a polite "sorry, that day just filled up" message, never an overbooking.

#### D10. Analytics

- **Decision:** an EventBridge rule sends all `crumb.*` domain events to **Amazon Data Firehose**, which batches them, converts JSON to **Parquet** using a schema in the **Glue Data Catalog**, and writes them to an S3 data lake partitioned by date. **Athena** queries the lake with SQL; **QuickSight** dashboards sit on Athena for the owner. A weekly **DynamoDB export to S3** gives a full snapshot for reconciling the event-based numbers. See [post 19](19-data-engineering.md).
- **Rejected:** running analytics queries against DynamoDB (Scans are slow and expensive and would compete with production traffic: an OLTP store serving OLAP); **Redshift** (a warehouse is overkill for a few GB a year; Athena's pay-per-TB-scanned model costs cents at this size).
- **Consequences:** analytics is near-real-time (Firehose buffers for up to a few minutes), which more than meets F7. The lake is append-only, so corrections are new events, not edits.

#### D11. Scaling and limits

- **Decision:** rely on managed scaling everywhere, and manage the *limits* explicitly:
  - Lambda **concurrency** is shared across all functions in an account and Region (1,000 by default for established accounts; new accounts may start lower). At our peak we expect under 100 concurrent executions, but we request a higher quota before the holidays anyway and set **reserved concurrency** on non-critical functions (thumbnailer, analytics) so they can't starve the ordering API: a **bulkhead** ([post 14](14-resilience-patterns.md)).
  - SQS consumers use **maximum concurrency** on the event source mapping so a backlog drains steadily instead of stampeding downstream services.
  - API Gateway **stage throttling** caps request rates so abusive traffic gets HTTP 429 instead of reaching Lambda.
  - DynamoDB on-demand absorbs spikes instantly up to double the previous peak, and adapts beyond that; we pre-warm the table before known peaks (switching to provisioned capacity at a high value briefly is one documented technique, or, more simply, configuring **warm throughput**).
- **Rejected:** **provisioned concurrency** for all API functions (removes cold starts but bills around the clock; our latency target is met without it). We'd enable it only on `POST /orders` during peak weeks if p95 slipped.
- **Consequences:** a quota review is a checklist item before every peak season, owned by the ops person.

#### D12. Multi-shop tenancy

Eight shops share one system: it's a small **multi-tenant** application, where each shop is a tenant.

- **Decision:** the **pool model**: all shops share the same table, functions and queues, and every record carries a `shopId`. Staff users in Cognito have a `shopId` attribute (or belong to a `shop-07-staff` group); every staff endpoint checks that the token's shop matches the shop in the request path, in one shared authorisation function with tests. Owner/managers belong to an `admin` group that can see all shops.
- **Rejected:** the **silo model** (one stack or account per shop): strongest isolation, but eight copies to deploy, monitor and pay for, for tenants who all belong to one company and trust each other. Fine-grained IAM with `dynamodb:LeadingKeys` conditions would push isolation into IAM, but requires the partition key to start with the tenant ID, which conflicts with our order-centric keys; not worth the redesign for internal tenants.
- **Consequences:** a bug in the authorisation check could expose one shop's queue to another shop's staff. That's an accepted, tested risk; it would *not* be accepted if the tenants were different companies (then the SaaS Lens's silo or bridge models apply).

#### D13. Networking

- **Decision:** **no VPC** for the core path. Lambda, DynamoDB, S3, SQS, EventBridge and Step Functions are all reached over AWS's public service endpoints with IAM-signed TLS requests, so there's no NAT gateway to pay for or fail ([post 04](04-networking-vpc.md)).
- **Rejected:** putting Lambdas in a VPC "for security". It adds NAT gateways (hourly plus per-GB charges, the series' most common cost trap) or a set of VPC endpoints, and doesn't make IAM-authorised calls to DynamoDB meaningfully safer.
- **Consequences:** if we add a VPC-only resource later (Aurora, ElastiCache, an EC2 integration server), the functions that use it move into private subnets, with **VPC gateway endpoints** for S3 and DynamoDB (free) and interface endpoints only where needed, rather than routing AWS traffic through NAT.

#### D14. Security controls

Pulling together [post 02](02-iam.md) and [post 18](18-security-in-depth.md):

- **Identity:** Cognito user pools for customers (email/passwordless sign-in and social providers) and a separate pool for staff with MFA required. API Gateway **JWT authorizers** validate tokens before Lambda runs.
- **Payments:** a hosted checkout page from the payment provider means card numbers never touch Crumb & Co. systems, keeping PCI DSS scope to the smallest self-assessment questionnaire. Webhooks are verified by signature and processed idempotently by the provider's event ID.
- **Least privilege:** one IAM role per function, generated by CDK `grant*` methods so each role can touch only its own table actions, bucket prefixes and queues.
- **Secrets:** the payment provider's API key lives in **Secrets Manager** (rotation supported), fetched and cached in memory by the functions that need it; nothing secret in environment variables or code.
- **Encryption:** S3 and DynamoDB encrypt at rest by default; we use a customer managed **KMS** key for the orders table and photo bucket so access to decrypt is itself auditable and revocable. TLS everywhere; S3 bucket policies deny non-TLS requests.
- **Edge:** WAF managed rules (common exploits, known bad inputs, IP reputation) plus rate limiting; Shield Standard is automatic.
- **Detection:** organisation-wide CloudTrail to the log-archive account, GuardDuty and Security Hub in every account, AWS Config recording; Security Hub findings of high severity go to the on-call email.
- **Data minimisation:** analytics events carry `customerId` but not names, emails or phone numbers. Photo originals are deleted after two years.

#### D15. Observability

- **Decision:** **Powertools for AWS Lambda (Python)** in every function for structured JSON logs with correlation IDs, CloudWatch **Embedded Metric Format** (EMF) business metrics (`OrdersPlaced`, `PaymentFailures`, `CapacityRejected` by shop), and X-Ray traces. See [post 16](16-observability.md).
- **SLOs** (service level objectives) that drive alarms:
  - *Order placement success:* 99.9% of `POST /orders` return non-5xx over 30 days.
  - *Order placement latency:* p95 < 1 s.
  - *Notification freshness:* 99% of `OrderConfirmed` notifications sent within 2 minutes.
- **Alarms:** API 5xx rate and p95 latency; Lambda errors and throttles; any message in any DLQ; `ApproximateAgeOfOldestMessage` on each queue; Step Functions `ExecutionsFailed` and `ExecutionsTimedOut`; DynamoDB throttled requests; AWS Budgets and Cost Anomaly Detection alerts. Each alarm's description links to its runbook.
- **Rejected:** a third-party observability platform. Good products, but another bill and another login for a three-person team; CloudWatch covers the need today.

#### D16. Delivery: CDK, pipelines and safe deployments

- **Decision:** all infrastructure in **CDK v2 TypeScript** ([post 08](08-infrastructure-as-code.md)), deployed by **CDK Pipelines** (on CodePipeline) from the main branch through dev → staging → prod accounts, with automated tests in each stage and a manual approval before prod during peak weeks. Lambda functions deploy through **aliases** with **CodeDeploy** canary configuration (10% of traffic for 5 minutes), automatically rolling back if alarms fire. Risky features ship dark behind **AWS AppConfig** feature flags.
- **Rejected:** **Terraform** ([post 20](20-gcp-and-multi-cloud.md)): an excellent tool, and the right one if Crumb & Co. were multi-cloud or already had Terraform skills; for an AWS-only TypeScript team, CDK's `grant*` methods and constructs remove a lot of IAM boilerplate. **Multi-cloud** itself was rejected: it would double the knowledge required of a three-person team to defend against a risk (a whole provider failing) that multi-Region already addresses more cheaply.

> **Q&A — Multi-AZ or multi-Region?**
>
> **Multi-AZ** protects against the failure of a data centre or a group of data centres within one Region; AWS's serverless and managed services are multi-AZ by default, and for EC2/RDS it's a deployment setting. It's cheap, synchronous replication is possible (AZs are close), and it should be the default for anything in production. **Multi-Region** protects against a whole Region being unavailable (rare, but it happens to individual services), and against Region-scoped mistakes. It's expensive and hard: data replicates asynchronously between Regions (so you face RPO and conflicting writes), and failover has to be designed and rehearsed. Most workloads should be multi-AZ always and choose a multi-Region *DR strategy* (from backup & restore to active/active) proportional to the business cost of a Region outage.

### 7. The CDK project layout

The production repository mirrors the decisions. Stateful resources live in their own stack with termination protection, so a refactor of the stateless stacks can never accidentally replace the table or buckets.

```text
crumb-platform/
├── bin/
│   └── crumb.ts                  # App entry: pipeline stack (prod) or a dev stage (local)
├── lib/
│   ├── pipeline-stack.ts         # CDK Pipelines: synth, test, dev → staging → prod
│   ├── crumb-stage.ts            # A Stage = one full copy of the system for one account
│   ├── stacks/
│   │   ├── data-stack.ts         # STATEFUL: DynamoDB table, buckets, KMS key, backup plan
│   │   ├── identity-stack.ts     # Cognito user pools (customers, staff), groups
│   │   ├── api-stack.ts          # HTTP API, JWT authorizer, API Lambdas
│   │   ├── order-workflow-stack.ts # Step Functions saga + its task Lambdas
│   │   ├── events-stack.ts       # EventBridge bus, archive, stream publisher
│   │   ├── media-stack.ts        # Thumbnailer queue/Lambda, moderation
│   │   ├── notifications-stack.ts# Notifier queue/Lambda, SES identity config
│   │   ├── analytics-stack.ts    # Firehose, Glue database/table, Athena workgroup
│   │   ├── edge-stack.ts         # CloudFront, WAF web ACL (in us-east-1), ACM, Route 53
│   │   └── observability-stack.ts# Alarms, dashboards, SNS alarm topic, budgets
│   └── constructs/
│       ├── crumb-function.ts     # Lambda with Powertools layer, arm64, log retention, tracing
│       └── queue-with-dlq.ts     # SQS + DLQ + alarms, used by every consumer
├── services/                     # Lambda code (Python), one folder per component
│   ├── orders/   (handlers + tests)
│   ├── media/
│   ├── notifications/
│   └── shared/   (authz, idempotency, events schema)
├── test/
│   ├── *.test.ts                 # CDK assertions: e.g. "table has PITR", "no public buckets"
│   └── nag.test.ts               # cdk-nag AwsSolutions checks as a test
├── cdk.json
└── package.json
```

Three habits embedded in this layout:

- **Stages, not copy-paste.** One `CrumbStage` class is instantiated per environment with different props (account, domain, alarm email, capacity settings), so dev and prod can't drift structurally.
- **House constructs.** `CrumbFunction` and `QueueWithDlq` bake in the defaults we never want to forget (log retention, tracing, DLQ, alarms). That's how one person's Well-Architected review findings become everyone's defaults.
- **Policy as tests.** Unit tests using `aws-cdk-lib/assertions` and the open-source **cdk-nag** rule packs fail the build if, say, a bucket lacks encryption or a function has a wildcard IAM action. This is "automate security best practices" in practice.

### 8. Estimating cost

A cost estimate is a *model*, and the method matters more than the numbers, which change. The steps:

1. **Start from the usage model** you already built in the back-of-the-envelope section.
2. **Map each service to its pricing dimensions**: Lambda (requests, GB-seconds), API Gateway (requests), DynamoDB on-demand (read/write request units, GB-month), S3 (GB-month by storage class, requests), CloudFront (GB out, requests), Step Functions Standard (state transitions), EventBridge (events published), SES (emails), Cognito (monthly active users), CloudWatch (GB of logs ingested and stored, custom metrics, alarms), WAF (web ACLs, rules, requests).
3. **Price it with the [AWS Pricing Calculator](https://calculator.aws/)**, which produces a shareable estimate.
4. **Do a sensitivity analysis:** what happens at 10× orders? What dominates?
5. **Express it as unit economics:** cost per order.
6. **Put guardrails in place:** AWS Budgets with alerts at 80% and 100% of forecast, Cost Anomaly Detection, and **cost allocation tags** (`project`, `component`, `environment`) on every resource, applied by CDK `Tags.of(...)`.

An illustrative month at normal volume (us-east-1, rounded, using list prices at the time of writing; check the pricing pages before relying on any of these):

| Service | Driver | Rough monthly cost |
|---|---|---|
| Lambda | ~5M invocations, ~0.5M GB-s on arm64 | a few dollars (partly free tier) |
| API Gateway HTTP API | ~3M requests at ~$1/million | ~$3 |
| DynamoDB on-demand | ~1M writes, ~10M reads, a few GB | a few dollars |
| S3 | photos accumulating ~360 GB/month, tiered by lifecycle | ~$10–40, growing with history |
| CloudFront | well under 1 TB out | ~$0–10 (generous free tier) |
| Step Functions Standard | ~600k state transitions at ~$0.025/1,000 | ~$15 |
| EventBridge + SQS | ~0.5M events, a few million queue requests | ~$1–3 |
| SES | ~180k emails at ~$0.10/1,000 | ~$18 |
| Cognito | ~40k MAU, of which the first 10k are free on the Lite/Essentials tiers | **~$150–450** depending on tier |
| CloudWatch | ~20 GB logs, ~50 custom metrics, ~30 alarms | ~$30–50 |
| WAF | 1 web ACL, a few rules, ~3M requests | ~$15–20 |
| GuardDuty, Config, Security Hub | depends on event volume | ~$20–50 |
| Analytics (Firehose, Athena, QuickSight) | a few GB, small scans, a handful of users | ~$20–60 |

Rough total: **a few hundred dollars a month, roughly $0.005–0.015 per order**. The interesting lessons are in the shape, not the total:

- **Compute is almost free.** The classic instinct to optimise Lambda memory first is wrong here.
- **Per-user identity pricing is the largest line.** That suggests a product question: offer **guest checkout** (email-verified order links) so occasional customers don't count as monthly active users at all, and keep accounts for regulars. Architecture and product decisions are entangled.
- **Observability and security tooling** together cost more than compute. That's normal and worth it, but log retention and log *volume* (don't log full request bodies at INFO) are real levers.
- **At 10× volume** costs grow roughly linearly with orders, except CloudFront and Lambda, which stay near free-tier levels longer. Nothing jumps a step, which is what N7 asked for.

### 9. Failure-mode walkthrough

Reliability is designed by walking through failures one at a time. For each: what happens, how we detect it, and how the design limits the damage.

| # | Failure | What the design does | Detected by |
|---|---|---|---|
| 1 | One AZ in us-east-1 degrades | Lambda, DynamoDB, S3, SQS, Step Functions are multi-AZ; requests shift to healthy AZs. Nothing to do. | AWS Health events; brief latency bump |
| 2 | Customer's app retries `POST /orders` after a timeout | Idempotency record in the same DynamoDB transaction as the order → the retry returns the original order. Same key with a different body → 422. | `IdempotentReplay` metric |
| 3 | Payment provider is down or slow | Checkout session creation has a 5 s timeout and retries with exponential backoff and jitter; a **circuit breaker** (state kept in a DynamoDB item) fails fast after repeated failures so we don't pile up waiting executions; the app shows "payments are temporarily unavailable, your order is saved for 30 minutes". Capacity reservations are released by the saga's timeout path. | `PaymentProviderErrors` alarm |
| 4 | Payment webhook delivered twice, or arrives before the app's redirect | Webhook handler dedupes on the provider's event ID; `SendTaskSuccess` on an already-completed token fails harmlessly. | Logs |
| 5 | Webhook never arrives | `WaitForPayment` times out after 30 min → saga queries the provider's API for the session's status before compensating, so a lost webhook doesn't cancel a paid order. | `ExecutionsTimedOut` metric |
| 6 | Two customers race for the last Christmas Eve slot | Conditional update: one wins, the other gets a clear "sold out" response. | `CapacityRejected` metric |
| 7 | A malformed event makes the notifier crash ("poison message") | Partial batch responses let the other messages in the batch succeed; after 3 receives, the bad message moves to the DLQ; ordering is unaffected. Fix the bug, then **redrive** the DLQ. | DLQ depth alarm |
| 8 | SES throttles during peak | Notifier errors → messages return to the queue and retry later; SQS absorbs the backlog; reserved concurrency limits pressure. Notifications are late, orders are not. | Queue age alarm |
| 9 | Holiday spike: 10× traffic in an hour | Managed services scale; CloudFront absorbs browse traffic; quotas raised in advance; bulkheads protect ordering from analytics and thumbnails. | Throttle alarms (should stay silent) |
| 10 | Thumbnail service broken by a bad deploy | Thumbnails are a soft dependency: the queue grows, the UI shows the original via a signed URL or a placeholder. Canary deploy should have rolled back automatically. | Canary alarm, queue age |
| 11 | Bad deploy of the orders API | CodeDeploy canary sends 10% of traffic to the new version; the 5xx alarm fires; traffic shifts back automatically within minutes. | Deployment alarm |
| 12 | S3 event for an upload is duplicated, or (rarely) not delivered | Thumbnailer is idempotent (deterministic output key); a nightly job lists orders with missing thumbnails and re-enqueues them. | Reconciliation metric |
| 13 | Someone deletes the table or corrupts data | Deletion protection and IaC prevent accidental deletion; **PITR** restores to any second in the retention window (up to 35 days) into a new table. | CloudTrail alert on `DeleteTable`/`UpdateTable` |
| 14 | Leaked credentials | No long-lived keys exist for humans or apps; GuardDuty flags anomalous API use; SCPs block the most damaging actions. | GuardDuty finding |
| 15 | Full Region outage of us-east-1 | **Backup & restore** DR: AWS Backup copies daily snapshots to us-west-2 (plus DynamoDB PITR in-Region); the whole stack is CDK, so we deploy a `CrumbStage` to us-west-2, restore the table, point DNS there. RTO ~2–4 hours; RPO up to 24 h for the cross-Region copy, which **does not meet N4's 1-minute RPO** (see the review). | AWS Health, everything red |
| 16 | Cost runaway (a loop, a bot) | Budgets and anomaly alerts; WAF rate limits; Lambda recursive-loop detection; reserved concurrency caps the blast radius. | Budget alert |

Walking failure 15 honestly is the most valuable thing in this table: it exposes a gap between the stated requirement (RPO ≤ 1 minute even for Region loss) and the design. That's exactly what reviews are for.

### 10. Pillar-by-pillar review

Here's the design reviewed the way the Well-Architected Tool would, with the base framework plus the Serverless Applications Lens. For each pillar: what's strong, and the risks we found.

#### Operational Excellence

- **Strong:** everything in code; one pipeline across separate accounts; canary deploys with automatic rollback; house constructs encode defaults; alarms tied to SLOs with runbook links; feature flags.
- **Risks:**
  - *MRI:* runbooks exist only for the top five alarms. **Plan:** write a runbook for every paging alarm before the holiday freeze; run a game day (disable the payment provider in staging) in November.
  - *MRI:* a three-person team means on-call fatigue. **Plan:** page only on SLO-threatening alarms; everything else goes to a daily digest.

#### Security

- **Strong:** multi-account with SCPs; Identity Center, no IAM users; per-function least-privilege roles; KMS customer managed keys; card data never in scope; WAF; org-wide CloudTrail, GuardDuty and Security Hub; cdk-nag in CI.
- **Risks:**
  - *MRI:* the API Gateway default endpoint is reachable without going through CloudFront, so WAF can be bypassed. All non-public routes still require a valid JWT and stage throttling applies, so the residual risk is abuse of public browse endpoints. **Plan:** accept for now; if abuse appears, either attach WAF directly by moving to a REST API (which supports WAF association) or require a secret origin header that CloudFront adds.
  - *MRI:* multi-tenant authorisation relies on application code. **Plan:** keep the check in one shared, unit-tested function; add an automated test per staff endpoint that a shop-03 token gets 403 on shop-07 data.

#### Reliability

- **Strong:** multi-AZ managed services throughout; asynchronous, soft dependencies off the critical path; idempotency at every write and consumer; DLQs and alarms on every queue; saga compensation; PITR and deletion protection; tested restores.
- **Risks:**
  - **HRI:** Region-loss RPO is up to 24 hours, violating N4. **Options:** (a) **DynamoDB global tables** replicating to us-west-2 (RPO of seconds; roughly doubles DynamoDB write cost and requires idempotent, last-writer-wins-safe writes, which our design already mostly has), plus S3 **Cross-Region Replication** for photos; this upgrades us to *pilot light*. (b) Renegotiate N4 with the owner: "lose up to a day of orders in a once-a-decade event; we'd re-contact customers from payment-provider records". **Decision:** the owner chose (a) for the table only (orders and payments are irreplaceable; photos can be re-requested from customers). Cost: a few dollars a month at our volume. This is a nice example of a review changing the design.
  - *MRI:* the Region-level failover has never been rehearsed. **Plan:** once a year, deploy the full stage to us-west-2 from the pipeline and run the end-to-end tests against the replica.

#### Performance Efficiency

- **Strong:** serverless, so capacity follows demand; CDN for all static and cacheable content; direct-to-S3 uploads; DynamoDB keyed access with predictable latency; arm64 functions.
- **Risks:**
  - *MRI:* no load test at 10× yet. **Plan:** run a load test in staging (production-scale for a day, then delete) in October, using the synthetic order generator, and record the p95 per endpoint as a milestone.
  - *Low:* cold starts on rare endpoints; acceptable against N2. Revisit with provisioned concurrency only if p95 slips.

#### Cost Optimization

- **Strong:** pay-per-use services everywhere, near-zero idle cost; no NAT gateways; S3 lifecycle rules; tags, budgets and anomaly detection; unit cost per order tracked monthly.
- **Risks:**
  - *MRI:* identity cost dominates and grows with *users*, not orders. **Plan:** guest checkout in the next product iteration; keep Cognito on the cheapest tier that meets the security requirements (the staff pool needs MFA; customers don't need the advanced security features).
  - *Low:* CloudWatch Logs volume. **Plan:** DEBUG logs sampled at 1%, retention 30 days in prod (90 days for audit-relevant logs exported to the log-archive account).

#### Sustainability

- **Strong:** almost nothing idles; Graviton functions; thumbnails in WebP so phones download less; photos tiered and deleted on a schedule; Region with a high share of renewable-matched energy.
- **Risks:**
  - *Low:* the mobile app polls order status every 30 seconds while open. **Plan:** switch to push notifications plus fetch-on-open, which cuts requests (cost) and device battery use (downstream impact) at once.

The output of the review is a milestone ("Design review, Nov 2026") with **one HRI, now addressed**, and a list of MRIs with owners and dates. That's a well-architected workload: not one without risks, but one whose risks are known, chosen and tracked.

---

## Hands-on lab: building a reduced Crumb & Co. with CDK

We'll build the core of the design, end to end:

```
POST /uploads  ─► Lambda ─► presigned URL ─► client PUTs photo straight to S3
POST /orders   ─► Lambda ─► DynamoDB (order + idempotency record, one transaction)
                                │ Streams (the outbox)
                                ▼
                     Lambda publisher ─► EventBridge bus ─► rule ─► SQS (+DLQ) ─► notifier Lambda
GET /shops/{id}/queue ─► Lambda ─► DynamoDB GSI (the baker's list)
Ops stack: SNS alarm topic, alarms on DLQs, function errors and API 5xx
```

We'll leave out Cognito, Step Functions, CloudFront, WAF and analytics to keep it short and free; the patterns you'll build (separate stateful stack, idempotency, outbox via streams, queue-per-consumer with DLQ, alarms on failure signals, least-privilege grants, cleanup) are the load-bearing ones.

> **Cost note:** at lab volumes everything here fits in the AWS Free Tier, except EventBridge custom events (about $1 per million; you'll publish a few dozen) and possibly X-Ray beyond its free traces. We create 8 CloudWatch alarms; the free tier covers 10. Run the **Clean up** step when you finish.
>
> **Security note:** the lab API has **no authentication** so you can call it with `curl`. Don't leave it deployed, and don't put real customer data in it. The production design puts a Cognito JWT authorizer in front of every route.

### Prerequisites

- An AWS account you can experiment in, with the AWS CLI v2 configured (`aws sts get-caller-identity` works) and region `us-east-1`.
- Node.js 20+ and the CDK CLI: `npm install -g aws-cdk`.
- The account/region bootstrapped once: `cdk bootstrap aws://ACCOUNT_ID/us-east-1`.
- `jq` and `curl`, and a small JPEG named `cake.jpg` (any photo).

### Step 1: Create the project

```bash
mkdir crumb-capstone && cd crumb-capstone
cdk init app --language typescript
rm lib/crumb-capstone-stack.ts test/*.ts      # we'll write our own stacks
mkdir services
```

### Step 2: The stateful stack

Stateful resources (table, bucket) live in their own stack, as in the production layout. In production they'd use `RemovalPolicy.RETAIN` and deletion protection; here we use `DESTROY` so cleanup is complete.

`lib/data-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as s3 from 'aws-cdk-lib/aws-s3';

export class DataStack extends cdk.Stack {
  public readonly table: dynamodb.Table;
  public readonly photoBucket: s3.Bucket;

  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // Single table: orders, idempotency records, notification dedupe records.
    this.table = new dynamodb.Table(this, 'Table', {
      partitionKey: { name: 'PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'SK', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
      stream: dynamodb.StreamViewType.NEW_AND_OLD_IMAGES,   // our outbox
      timeToLiveAttribute: 'expiresAt',
      pointInTimeRecoverySpecification: { pointInTimeRecoveryEnabled: true },
      removalPolicy: cdk.RemovalPolicy.DESTROY,             // lab only: RETAIN in prod
    });

    // The baker's list: one shop, one pickup date, sorted by pickup time.
    this.table.addGlobalSecondaryIndex({
      indexName: 'ShopQueue',
      partitionKey: { name: 'GSI1PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'GSI1SK', type: dynamodb.AttributeType.STRING },
    });

    this.photoBucket = new s3.Bucket(this, 'Photos', {
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      encryption: s3.BucketEncryption.S3_MANAGED,
      enforceSSL: true,
      cors: [{
        allowedMethods: [s3.HttpMethods.PUT],
        allowedOrigins: ['*'],          // production: your web origin only
        allowedHeaders: ['*'],
      }],
      lifecycleRules: [{
        abortIncompleteMultipartUploadAfter: cdk.Duration.days(1),
        transitions: [{
          storageClass: s3.StorageClass.INFREQUENT_ACCESS,
          transitionAfter: cdk.Duration.days(30),
        }],
      }],
      removalPolicy: cdk.RemovalPolicy.DESTROY,  // lab only
      autoDeleteObjects: true,                   // lab only: empties the bucket on destroy
    });
  }
}
```

### Step 3: The service stack

This stack holds the API, the event bus, the outbox publisher and the notification consumer. A small helper function stamps our "house defaults" onto every Lambda: arm64, tracing, a log group with a retention period that's deleted with the stack.

`lib/service-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as logs from 'aws-cdk-lib/aws-logs';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as sqs from 'aws-cdk-lib/aws-sqs';
import * as events from 'aws-cdk-lib/aws-events';
import * as targets from 'aws-cdk-lib/aws-events-targets';
import * as apigwv2 from 'aws-cdk-lib/aws-apigatewayv2';
import { HttpLambdaIntegration } from 'aws-cdk-lib/aws-apigatewayv2-integrations';
import { DynamoEventSource, SqsEventSource, SqsDlq } from 'aws-cdk-lib/aws-lambda-event-sources';

export interface ServiceStackProps extends cdk.StackProps {
  table: dynamodb.Table;
  photoBucket: s3.Bucket;
}

export class ServiceStack extends cdk.Stack {
  public readonly api: apigwv2.HttpApi;
  public readonly functions: lambda.Function[] = [];
  public readonly dlqs: sqs.Queue[] = [];

  constructor(scope: Construct, id: string, props: ServiceStackProps) {
    super(scope, id, props);
    const { table, photoBucket } = props;

    // House defaults for every function.
    const makeFn = (name: string, handler: string, env: Record<string, string> = {}) => {
      const fn = new lambda.Function(this, name, {
        runtime: lambda.Runtime.PYTHON_3_12,
        architecture: lambda.Architecture.ARM_64,
        handler,
        code: lambda.Code.fromAsset('services'),
        memorySize: 256,
        timeout: cdk.Duration.seconds(10),
        tracing: lambda.Tracing.ACTIVE,
        environment: { TABLE_NAME: table.tableName, ...env },
        logGroup: new logs.LogGroup(this, `${name}Logs`, {
          retention: logs.RetentionDays.ONE_WEEK,
          removalPolicy: cdk.RemovalPolicy.DESTROY,
        }),
      });
      this.functions.push(fn);
      return fn;
    };

    // ---------- API ----------
    const createOrder = makeFn('CreateOrder', 'create_order.handler');
    table.grantReadWriteData(createOrder);

    const uploadUrl = makeFn('UploadUrl', 'upload_url.handler', {
      BUCKET_NAME: photoBucket.bucketName,
    });
    photoBucket.grantPut(uploadUrl);   // only PutObject on this bucket

    const listQueue = makeFn('ListQueue', 'list_queue.handler');
    table.grantReadData(listQueue);

    this.api = new apigwv2.HttpApi(this, 'Api', {
      corsPreflight: {
        allowOrigins: ['*'],
        allowMethods: [apigwv2.CorsHttpMethod.GET, apigwv2.CorsHttpMethod.POST],
        allowHeaders: ['content-type', 'idempotency-key'],
      },
    });
    this.api.addRoutes({
      path: '/orders', methods: [apigwv2.HttpMethod.POST],
      integration: new HttpLambdaIntegration('CreateOrderInt', createOrder),
    });
    this.api.addRoutes({
      path: '/uploads', methods: [apigwv2.HttpMethod.POST],
      integration: new HttpLambdaIntegration('UploadUrlInt', uploadUrl),
    });
    this.api.addRoutes({
      path: '/shops/{shopId}/queue', methods: [apigwv2.HttpMethod.GET],
      integration: new HttpLambdaIntegration('ListQueueInt', listQueue),
    });

    // ---------- Events: outbox (Streams) -> EventBridge ----------
    const bus = new events.EventBus(this, 'Bus', { eventBusName: 'crumb-capstone' });
    bus.archive('Archive', {
      eventPattern: { source: ['crumb.orders'] },
      retention: cdk.Duration.days(7),
    });

    const streamDlq = new sqs.Queue(this, 'StreamPublisherDlq', {
      retentionPeriod: cdk.Duration.days(14),
    });
    this.dlqs.push(streamDlq);

    const publisher = makeFn('PublishEvents', 'publish_events.handler', {
      BUS_NAME: bus.eventBusName,
    });
    bus.grantPutEventsTo(publisher);
    publisher.addEventSource(new DynamoEventSource(table, {
      startingPosition: lambda.StartingPosition.LATEST,
      batchSize: 25,
      bisectBatchOnError: true,         // isolate a bad record by splitting the batch
      retryAttempts: 5,
      onFailure: new SqsDlq(streamDlq), // record pointers land here after retries
    }));

    // ---------- Notifications: rule -> SQS (+DLQ) -> Lambda ----------
    const notifyDlq = new sqs.Queue(this, 'NotifyDlq', {
      retentionPeriod: cdk.Duration.days(14),
    });
    this.dlqs.push(notifyDlq);

    const notifyQueue = new sqs.Queue(this, 'NotifyQueue', {
      visibilityTimeout: cdk.Duration.seconds(60),   // >= 6x the function timeout
      deadLetterQueue: { queue: notifyDlq, maxReceiveCount: 3 },
    });

    new events.Rule(this, 'OrderEventsToNotify', {
      eventBus: bus,
      eventPattern: {
        source: ['crumb.orders'],
        detailType: ['OrderPlaced', 'OrderStatusChanged'],
      },
      targets: [new targets.SqsQueue(notifyQueue)],
    });

    const notifier = makeFn('Notify', 'notify.handler');
    table.grantWriteData(notifier);   // dedupe records only
    notifier.addEventSource(new SqsEventSource(notifyQueue, {
      batchSize: 10,
      reportBatchItemFailures: true,  // only failed messages are retried
    }));

    // ---------- Outputs ----------
    new cdk.CfnOutput(this, 'ApiUrl', { value: this.api.apiEndpoint });
    new cdk.CfnOutput(this, 'NotifyLogGroup', {
      value: notifier.logGroup.logGroupName,
    });
    new cdk.CfnOutput(this, 'NotifyDlqArn', { value: notifyDlq.queueArn });
  }
}
```

Notice how little IAM you wrote. Each `grant*` call adds exactly the actions that function needs on exactly that resource; `uploadUrl` can put objects in one bucket and do nothing else. That's the Security pillar's "strong identity foundation" without hand-writing policies.

### Step 4: The ops stack

`lib/ops-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as cloudwatch from 'aws-cdk-lib/aws-cloudwatch';
import * as cwActions from 'aws-cdk-lib/aws-cloudwatch-actions';
import * as sns from 'aws-cdk-lib/aws-sns';
import * as subs from 'aws-cdk-lib/aws-sns-subscriptions';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as sqs from 'aws-cdk-lib/aws-sqs';
import * as apigwv2 from 'aws-cdk-lib/aws-apigatewayv2';

export interface OpsStackProps extends cdk.StackProps {
  api: apigwv2.HttpApi;
  functions: lambda.Function[];
  dlqs: sqs.Queue[];
  alarmEmail?: string;
}

export class OpsStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props: OpsStackProps) {
    super(scope, id, props);

    const topic = new sns.Topic(this, 'AlarmTopic');
    if (props.alarmEmail) {
      topic.addSubscription(new subs.EmailSubscription(props.alarmEmail));
    }
    const notify = new cwActions.SnsAction(topic);

    // Any message in any DLQ means something failed and was set aside.
    props.dlqs.forEach((q) => {
      new cloudwatch.Alarm(this, `${q.node.id}Alarm`, {
        alarmDescription: `Messages in ${q.node.id}. Inspect, fix, then redrive.`,
        metric: q.metricApproximateNumberOfMessagesVisible({ period: cdk.Duration.minutes(1) }),
        threshold: 1,
        evaluationPeriods: 1,
        comparisonOperator: cloudwatch.ComparisonOperator.GREATER_THAN_OR_EQUAL_TO_THRESHOLD,
        treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
      }).addAlarmAction(notify);
    });

    // Function errors.
    props.functions.forEach((fn) => {
      new cloudwatch.Alarm(this, `${fn.node.id}Errors`, {
        metric: fn.metricErrors({ period: cdk.Duration.minutes(5) }),
        threshold: 1,
        evaluationPeriods: 1,
        comparisonOperator: cloudwatch.ComparisonOperator.GREATER_THAN_OR_EQUAL_TO_THRESHOLD,
        treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
      }).addAlarmAction(notify);
    });

    // Customer-facing failures.
    new cloudwatch.Alarm(this, 'Api5xx', {
      metric: props.api.metricServerError({ period: cdk.Duration.minutes(5) }),
      threshold: 5,
      evaluationPeriods: 1,
      treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
    }).addAlarmAction(notify);
  }
}
```

### Step 5: Wire up the app

Replace `bin/crumb-capstone.ts`:

```typescript
#!/usr/bin/env node
import * as cdk from 'aws-cdk-lib';
import { DataStack } from '../lib/data-stack';
import { ServiceStack } from '../lib/service-stack';
import { OpsStack } from '../lib/ops-stack';

const app = new cdk.App();
const env = { account: process.env.CDK_DEFAULT_ACCOUNT, region: 'us-east-1' };

const data = new DataStack(app, 'CrumbCapstoneData', { env });
const service = new ServiceStack(app, 'CrumbCapstoneService', {
  env,
  table: data.table,
  photoBucket: data.photoBucket,
});
new OpsStack(app, 'CrumbCapstoneOps', {
  env,
  api: service.api,
  functions: service.functions,
  dlqs: service.dlqs,
  alarmEmail: app.node.tryGetContext('alarmEmail'),
});

// Cost allocation: every resource in every stack gets these tags.
cdk.Tags.of(app).add('project', 'crumb-capstone');
cdk.Tags.of(app).add('environment', 'lab');
```

Passing `data.table` into `ServiceStack` makes CDK create a CloudFormation export in the data stack and an import in the service stack, and records that the service stack depends on the data stack, so deploys and destroys happen in the right order.

### Step 6: The Lambda handlers (Python)

`services/create_order.py`: idempotent order creation. The order and the idempotency record are written in **one DynamoDB transaction**, so you can never get one without the other.

```python
import json
import os
import time
import uuid

import boto3
from boto3.dynamodb.types import TypeSerializer
from botocore.exceptions import ClientError

TABLE_NAME = os.environ["TABLE_NAME"]
ddb = boto3.client("dynamodb")
table = boto3.resource("dynamodb").Table(TABLE_NAME)
ser = TypeSerializer()

REQUIRED = ("shopId", "pickupDate", "pickupTime", "customerEmail", "photoKey")


def _item(d):
    return {k: ser.serialize(v) for k, v in d.items()}


def _resp(status, body):
    return {"statusCode": status,
            "headers": {"content-type": "application/json"},
            "body": json.dumps(body)}


def handler(event, context):
    headers = {k.lower(): v for k, v in (event.get("headers") or {}).items()}
    key = headers.get("idempotency-key")
    if not key:
        return _resp(400, {"error": "Idempotency-Key header is required"})

    try:
        body = json.loads(event.get("body") or "{}")
    except json.JSONDecodeError:
        return _resp(400, {"error": "body must be JSON"})
    missing = [f for f in REQUIRED if not body.get(f)]
    if missing:
        return _resp(400, {"error": f"missing fields: {missing}"})

    order_id = str(uuid.uuid4())
    now = int(time.time())
    order = {
        "PK": f"ORDER#{order_id}", "SK": "META",
        "orderId": order_id, "status": "PLACED", "createdAt": now,
        "shopId": body["shopId"], "pickupDate": body["pickupDate"],
        "pickupTime": body["pickupTime"], "customerEmail": body["customerEmail"],
        "photoKey": body["photoKey"], "notes": body.get("notes", ""),
        "GSI1PK": f"SHOP#{body['shopId']}#{body['pickupDate']}",
        "GSI1SK": f"{body['pickupTime']}#{order_id}",
    }
    idem = {
        "PK": f"IDEMP#{key}", "SK": "IDEMP",
        "orderId": order_id, "expiresAt": now + 24 * 3600,  # TTL cleans these up
    }

    try:
        ddb.transact_write_items(TransactItems=[
            {"Put": {"TableName": TABLE_NAME, "Item": _item(idem),
                     "ConditionExpression": "attribute_not_exists(PK)"}},
            {"Put": {"TableName": TABLE_NAME, "Item": _item(order),
                     "ConditionExpression": "attribute_not_exists(PK)"}},
        ])
    except ClientError as e:
        if e.response["Error"]["Code"] != "TransactionCanceledException":
            raise
        # Most likely this key was used before: return the original order.
        existing = table.get_item(Key={"PK": f"IDEMP#{key}", "SK": "IDEMP"},
                                  ConsistentRead=True).get("Item")
        if existing:
            return _resp(200, {"orderId": existing["orderId"], "replayed": True})
        raise  # e.g. a transaction conflict: let the client retry with the same key

    print(json.dumps({"msg": "order placed", "orderId": order_id,
                      "shopId": body["shopId"]}))
    return _resp(201, {"orderId": order_id, "status": "PLACED"})
```

A production version would also store a hash of the request body with the idempotency record and reject a reused key with a *different* body (HTTP 422); Powertools' idempotency utility does this for you.

`services/upload_url.py`:

```python
import json
import os
import uuid

import boto3
from botocore.config import Config

BUCKET = os.environ["BUCKET_NAME"]
s3 = boto3.client("s3", config=Config(signature_version="s3v4"))
ALLOWED = {"image/jpeg", "image/png", "image/webp"}


def handler(event, context):
    body = json.loads(event.get("body") or "{}")
    content_type = body.get("contentType", "image/jpeg")
    if content_type not in ALLOWED:
        return {"statusCode": 400, "body": json.dumps({"error": "unsupported type"})}

    key = f"uploads/{uuid.uuid4()}"
    url = s3.generate_presigned_url(
        "put_object",
        Params={"Bucket": BUCKET, "Key": key, "ContentType": content_type},
        ExpiresIn=300,  # 5 minutes
    )
    return {"statusCode": 200,
            "headers": {"content-type": "application/json"},
            "body": json.dumps({"uploadUrl": url, "photoKey": key})}
```

`services/list_queue.py`:

```python
import json
import os

import boto3
from boto3.dynamodb.conditions import Key

table = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])


def handler(event, context):
    shop_id = event["pathParameters"]["shopId"]
    date = (event.get("queryStringParameters") or {}).get("date")
    if not date:
        return {"statusCode": 400, "body": json.dumps({"error": "date is required"})}

    resp = table.query(
        IndexName="ShopQueue",
        KeyConditionExpression=Key("GSI1PK").eq(f"SHOP#{shop_id}#{date}"),
    )
    orders = [{k: item[k] for k in ("orderId", "pickupTime", "status", "notes", "photoKey")}
              for item in resp["Items"]]
    return {"statusCode": 200,
            "headers": {"content-type": "application/json"},
            "body": json.dumps({"shopId": shop_id, "date": date, "orders": orders},
                               default=str)}
```

`services/publish_events.py`: the outbox relay. It turns committed order changes into domain events. If `PutEvents` partially fails, it raises so Lambda retries the batch; that may publish some events twice, which is why consumers deduplicate.

```python
import json
import os

import boto3
from boto3.dynamodb.types import TypeDeserializer

BUS = os.environ["BUS_NAME"]
events = boto3.client("events")
deser = TypeDeserializer()


def _image(rec, name):
    raw = rec["dynamodb"].get(name) or {}
    return {k: deser.deserialize(v) for k, v in raw.items()}


def handler(event, context):
    entries = []
    for rec in event["Records"]:
        if rec["eventName"] not in ("INSERT", "MODIFY"):
            continue
        new, old = _image(rec, "NewImage"), _image(rec, "OldImage")
        if new.get("SK") != "META":           # only order items become events
            continue
        if rec["eventName"] == "INSERT":
            detail_type = "OrderPlaced"
        elif old.get("status") != new.get("status"):
            detail_type = "OrderStatusChanged"
        else:
            continue
        detail = {
            "eventId": rec["eventID"],        # unique per stream record: the dedupe key
            "orderId": new["orderId"], "shopId": new["shopId"],
            "status": new["status"], "previousStatus": old.get("status"),
            "customerEmail": new["customerEmail"], "pickupDate": new["pickupDate"],
        }
        entries.append({"EventBusName": BUS, "Source": "crumb.orders",
                        "DetailType": detail_type,
                        "Detail": json.dumps(detail, default=str)})

    for i in range(0, len(entries), 10):     # PutEvents takes up to 10 entries
        resp = events.put_events(Entries=entries[i:i + 10])
        if resp["FailedEntryCount"]:
            raise RuntimeError(f"{resp['FailedEntryCount']} events failed; retrying batch")
```

`services/notify.py`: an idempotent consumer with partial batch failures. A customer email containing `fail` simulates a poison message so you can watch the DLQ work.

```python
import json
import os
import time

import boto3
from botocore.exceptions import ClientError

table = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])


def first_time(event_id):
    """Record that we handled this event; False if we already had."""
    try:
        table.put_item(
            Item={"PK": f"NOTIFIED#{event_id}", "SK": "NOTIFIED",
                  "expiresAt": int(time.time()) + 7 * 24 * 3600},
            ConditionExpression="attribute_not_exists(PK)",
        )
        return True
    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            return False
        raise


def handler(event, context):
    failures = []
    for record in event["Records"]:
        try:
            envelope = json.loads(record["body"])        # the EventBridge event
            detail = envelope["detail"]
            if "fail" in detail.get("customerEmail", ""):
                raise ValueError("simulated poison message")
            if not first_time(detail["eventId"]):
                print(json.dumps({"msg": "duplicate skipped", "eventId": detail["eventId"]}))
                continue
            # Production: SES send_email / SNS push here.
            print(json.dumps({"msg": "notification sent",
                              "type": envelope["detail-type"],
                              "orderId": detail["orderId"],
                              "status": detail["status"]}))
        except Exception as exc:
            print(json.dumps({"msg": "notification failed", "error": str(exc),
                              "messageId": record["messageId"]}))
            failures.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failures}
```

Note one subtlety: the dedupe record is written *before* sending. If the send then failed, a retry would skip it. In production, either write the record *after* a successful send (accepting a rare duplicate email) or store a `SENDING`/`SENT` state; choosing which failure you prefer, a duplicate or a missed message, is itself a design decision.

### Step 7: Synthesize and deploy

```bash
npx cdk synth > /dev/null && echo "synth OK"
npx cdk deploy --all --context alarmEmail=you@example.com
```

Use your own address for `alarmEmail` (or omit the `--context` flag to skip email). AWS sends a subscription confirmation email; click the link to receive alarms. CDK shows the IAM changes and asks for confirmation; read them: every statement should name a specific resource.

### Step 8: Exercise the system

```bash
API=$(aws cloudformation describe-stacks --stack-name CrumbCapstoneService \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" --output text)
echo "$API"

# 1. Ask for an upload URL, then upload the photo straight to S3.
curl -s -X POST "$API/uploads" -H 'content-type: application/json' \
  -d '{"contentType":"image/jpeg"}' > upload.json
curl -s -X PUT "$(jq -r .uploadUrl upload.json)" \
  -H 'content-type: image/jpeg' --data-binary @cake.jpg -o /dev/null -w "S3 PUT: %{http_code}\n"
PHOTO_KEY=$(jq -r .photoKey upload.json)

# 2. Place an order twice with the SAME idempotency key (a simulated retry).
KEY=$(uuidgen)
ORDER="{\"shopId\":\"shop-01\",\"pickupDate\":\"2026-12-24\",\"pickupTime\":\"10:30\",
        \"customerEmail\":\"ana@example.com\",\"photoKey\":\"$PHOTO_KEY\",\"notes\":\"Two tiers, lemon\"}"
for i in 1 2; do
  curl -s -X POST "$API/orders" -H 'content-type: application/json' \
    -H "idempotency-key: $KEY" -d "$ORDER"; echo
done
```

The first call returns `201` with an `orderId`; the second returns `200` with the **same** `orderId` and `"replayed": true`. Now the baker's view:

```bash
curl -s "$API/shops/shop-01/queue?date=2026-12-24" | jq
```

Watch the event flow reach the notifier (give it a few seconds):

```bash
LOG=$(aws cloudformation describe-stacks --stack-name CrumbCapstoneService \
  --query "Stacks[0].Outputs[?OutputKey=='NotifyLogGroup'].OutputValue" --output text)
aws logs tail "$LOG" --since 10m
```

You should see one `notification sent` line for `OrderPlaced`, even though you called the API twice. Now move the order along the way a baker would, directly in the table, and watch an `OrderStatusChanged` event flow through:

```bash
TABLE=$(aws cloudformation describe-stack-resources --stack-name CrumbCapstoneData \
  --query "StackResources[?ResourceType=='AWS::DynamoDB::Table'].PhysicalResourceId" --output text)
ORDER_ID=$(curl -s "$API/shops/shop-01/queue?date=2026-12-24" | jq -r '.orders[0].orderId')

aws dynamodb update-item --table-name "$TABLE" \
  --key "{\"PK\":{\"S\":\"ORDER#$ORDER_ID\"},\"SK\":{\"S\":\"META\"}}" \
  --update-expression "SET #s = :s" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":s":{"S":"BAKING"}}'

sleep 10; aws logs tail "$LOG" --since 2m
```

Note what just happened: you changed the database with no awareness of events, and the notification still went out, because the stream is the outbox. No code path can "forget" to publish.

### Step 9: Break it on purpose (a mini game day)

Place an order whose email triggers the simulated poison message:

```bash
curl -s -X POST "$API/orders" -H 'content-type: application/json' \
  -H "idempotency-key: $(uuidgen)" \
  -d "{\"shopId\":\"shop-01\",\"pickupDate\":\"2026-12-24\",\"pickupTime\":\"11:00\",
       \"customerEmail\":\"fail@example.com\",\"photoKey\":\"$PHOTO_KEY\"}"; echo
```

The order succeeds (the notification path is not on the critical path). The notifier fails, the message becomes visible again after the 60-second visibility timeout, and after the third receive SQS moves it to the DLQ. A few minutes later the `NotifyDlq` alarm goes into `ALARM` and, if you confirmed the subscription, you get an email. Check:

```bash
aws cloudwatch describe-alarms --state-value ALARM \
  --query "MetricAlarms[].AlarmName" --output table
```

In real life you'd fix the bug, deploy, then **redrive** the DLQ back to the source queue:

```bash
DLQ_ARN=$(aws cloudformation describe-stacks --stack-name CrumbCapstoneService \
  --query "Stacks[0].Outputs[?OutputKey=='NotifyDlqArn'].OutputValue" --output text)
aws sqs start-message-move-task --source-arn "$DLQ_ARN"
```

(Here the "bug" is in the data, so the message would fail again and return to the DLQ; that's also a realistic outcome, and why DLQ messages need a human decision.)

**Optional: a Well-Architected linter.** Install `cdk-nag` (`npm install cdk-nag`), add `import { Aspects } from 'aws-cdk-lib'; import { AwsSolutionsChecks } from 'cdk-nag';` and `Aspects.of(app).add(new AwsSolutionsChecks({ verbose: true }));` to `bin/crumb-capstone.ts`, then run `npx cdk synth`. You'll get a list of findings (no API authorization, no S3 access logs, AWS-managed policies on roles, and so on), each with a rule ID and explanation. Several are deliberate lab shortcuts; in a real project you'd either fix each one or suppress it *with a written reason*, which is the review process in miniature. Remove the aspect afterwards.

### Step 10: Clean up

```bash
npx cdk destroy --all
```

Confirm each stack. CDK destroys the ops stack, then the service stack, then the data stack (in dependency order); the bucket is emptied by the `autoDeleteObjects` helper and the table is deleted because of `RemovalPolicy.DESTROY`.

Then check for leftovers that aren't part of any stack:

```bash
# Log groups created by CDK's helper Lambdas (e.g. the bucket auto-delete function)
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/CrumbCapstone \
  --query "logGroups[].logGroupName" --output text
# Delete any that are listed:
# aws logs delete-log-group --log-group-name <name>

# Confirm the stacks are gone
aws cloudformation list-stacks --stack-status-filter DELETE_COMPLETE \
  --query "StackSummaries[?starts_with(StackName,'CrumbCapstone')].StackName"
```

Leave the `CDKToolkit` bootstrap stack if you'll use CDK again; it costs a few cents a month at most. Finally, delete `upload.json` and the local project folder if you no longer need them.

---

## Production practice: what to carry from this capstone into any project

- **Write requirements as numbers.** "Highly available" is not a requirement; "99.9% of order submissions succeed per month, RPO 1 minute" is. Numbers make design trade-offs decidable and let reviews find real gaps (as failure 15 did).
- **Record decisions as ADRs.** One page each: context, decision, rejected alternatives, consequences. Future you will want to know *why* you didn't use Aurora.
- **Separate stateful from stateless.** In code (stacks), in deployment risk (termination protection, retain policies), and in mind: stateless parts can be destroyed and recreated freely; stateful parts need backups, migrations and care.
- **Make every write idempotent and every consumer deduplicating.** At-least-once delivery is the norm across AWS (streams, SQS, EventBridge, S3 events, webhooks). Design for duplicates from the first line.
- **Put a queue and a DLQ in front of every asynchronous consumer, and alarm on the DLQ.** A DLQ nobody watches is a silent data-loss bucket.
- **Keep non-essential work off the critical path.** Email, thumbnails and analytics should never be able to fail an order.
- **Mind quotas before peaks.** Lambda concurrency, API Gateway throttles, SES sending rate, account-level limits. Service Quotas and Trusted Advisor show where you stand.
- **Review regularly, not once.** Run a Well-Architected review at design time, before major launches, and yearly; save milestones so you can see progress.

Common mistakes this design avoids, and that reviews frequently catch elsewhere: a NAT gateway carrying all AWS traffic for serverless functions that didn't need a VPC; synchronous chains of five Lambdas calling each other (latency and availability multiply the wrong way); a single shared IAM role for all functions; "temporary" console changes that drift from code; logging full request bodies containing personal data; alarms on CPU of managed services instead of on customer-facing symptoms.

## How it all connects

Every post in this series showed up in this design:

| Post | Where it appears in Crumb & Co. |
|---|---|
| [01 Cloud & AWS fundamentals](01-cloud-and-aws-fundamentals.md) | Regions/AZs (multi-AZ default, us-west-2 DR), shared responsibility, budgets |
| [02 IAM](02-iam.md) | Identity Center, per-function roles, `grant*`, SCPs |
| [03 Storage & S3](03-storage-s3-ebs-efs.md) | Photos, presigned uploads, lifecycle, data lake, web assets |
| [04 Networking & VPC](04-networking-vpc.md) | The decision *not* to use a VPC, and when we would |
| [05 EC2](05-compute-ec2.md), [06 Containers](06-containers.md) | Rejected alternatives, and the growth path to Fargate |
| [07 Serverless & microservices](07-serverless-and-microservices.md) | Lambda, API Gateway, service boundaries |
| [08 Infrastructure as code](08-infrastructure-as-code.md) | CDK project, stages, pipeline |
| [09 RDS](09-relational-databases-rds.md), [10 DynamoDB](10-nosql-dynamodb.md), [11 Distributed data](11-distributed-data.md) | Database choice, single-table design, consistency, global tables |
| [12 Caching & CDN](12-caching-and-cdn.md) | CloudFront; why no ElastiCache |
| [13 Messaging & events](13-messaging-and-events.md) | EventBridge, SQS, DLQs |
| [14 Resilience patterns](14-resilience-patterns.md) | Idempotency, retries with jitter, circuit breaker, bulkheads |
| [15 Sagas](15-distributed-transactions-sagas.md) | Step Functions order saga, outbox via Streams |
| [16 Observability](16-observability.md) | Powertools, EMF, SLOs, alarms |
| [17 Scaling](17-scaling-and-load-balancing.md) | Concurrency, throttling, quotas |
| [18 Security in depth](18-security-in-depth.md) | KMS, Secrets Manager, WAF, GuardDuty, Security Hub |
| [19 Data engineering](19-data-engineering.md) | Firehose, Parquet, Glue, Athena, QuickSight |
| [20 GCP & multi-cloud](20-gcp-and-multi-cloud.md) | Why Terraform and multi-cloud were rejected *for this team* |

## References

- AWS Well-Architected Framework (overview, general design principles, pillars): https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- Operational Excellence Pillar: https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html
- Security Pillar: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html
- Reliability Pillar: https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html
- Performance Efficiency Pillar: https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/welcome.html
- Cost Optimization Pillar: https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html
- Sustainability Pillar: https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html
- AWS Well-Architected Tool User Guide: https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html
- Serverless Applications Lens: https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html
- Disaster Recovery of Workloads on AWS (whitepaper): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html
- AWS Prescriptive Guidance, Cloud design patterns (saga, transactional outbox, circuit breaker…): https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/introduction.html
- AWS Step Functions Developer Guide: https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html
- Amazon DynamoDB, NoSQL design best practices: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html
- Uploading objects with presigned URLs: https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html
- Using Lambda with Amazon SQS (partial batch responses): https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- Powertools for AWS Lambda (Python): https://docs.powertools.aws.dev/lambda/python/latest/
- AWS CDK v2 Developer Guide: https://docs.aws.amazon.com/cdk/v2/guide/home.html
- AWS Pricing Calculator: https://calculator.aws/
- Martin Kleppmann, *Designing Data-Intensive Applications*: Ch. 1 (reliable, scalable and maintainable applications), Ch. 5 (replication), Ch. 9 (consistency and consensus), Ch. 11 (stream processing, change data capture).
- Chris Richardson, *Microservices Patterns*: Ch. 3 (interprocess communication, transactional outbox), Ch. 4 (managing transactions with sagas), Ch. 11 (developing production-ready services).
