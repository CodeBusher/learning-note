# Scaling and Load Balancing on AWS: Auto Scaling Groups, ELB and Route 53

This post is for developers who can write a web app but have never had to keep one running when traffic jumps tenfold overnight. We start from the basic question ("one server is full, now what?"), build up the ideas of vertical and horizontal scaling, stateless design, Auto Scaling groups and load balancers from zero, then go deep: how each scaling policy actually decides, how Elastic Load Balancing picks a target, how ALB, NLB and Gateway Load Balancer differ, how health checks and connection draining work, and how Route 53 spreads traffic across regions. By the end you'll be able to design, build (with CDK) and tune a self-healing, self-sizing web tier, and explain every setting you chose.

## TL;DR

- **Scale out, not up.** Vertical scaling (a bigger machine) is simple but has a ceiling and usually needs a restart; horizontal scaling (more machines) has no practical ceiling and survives failures, but only works if your servers are **stateless**: sessions, uploads and caches live in shared services (DynamoDB, S3, ElastiCache), not on the instance.
- An **Auto Scaling group (ASG)** keeps a fleet of EC2 instances between a **min** and **max** size, built from a **launch template**, spread across Availability Zones. It replaces unhealthy instances on its own and changes the **desired capacity** according to **scaling policies**.
- Prefer **target tracking** ("keep average CPU at 50 %" or "keep requests per target at 1,000/min"): it creates and manages the CloudWatch alarms for you. Use **step scaling** for custom, asymmetric reactions, **scheduled** for known calendar peaks and **predictive** for daily/weekly cycles. The same ideas apply to DynamoDB, ECS, Aurora replicas and more through **Application Auto Scaling**.
- **Elastic Load Balancing (ELB)** gives clients one stable address and spreads requests over healthy targets. Use an **ALB** (layer 7: HTTP routing by path/host/header, TLS, WebSockets, gRPC, Lambda targets) for web apps, an **NLB** (layer 4: TCP/UDP/TLS, millions of requests per second, static IPs, source-IP preservation, PrivateLink) for non-HTTP or extreme-throughput traffic, and a **GWLB** to insert firewall/inspection appliances transparently.
- ELB does **not** pick "the least busy server by CPU". ALB uses round robin, least outstanding requests, or weighted random; NLB hashes each flow to a target. It learns about target health by actively **pulling** health checks, and an ASG only replaces instances that fail ELB checks if you switch its health check type to include **ELB**.
- **Route 53** load-balances one level higher, at DNS: weighted, latency, failover, geolocation, geoproximity, multivalue and IP-based routing, combined with health checks, let you split traffic between regions, do blue/green releases and fail over a whole region.
- Production rules of thumb: min ≥ 2 instances across ≥ 2 AZs, scale on a metric that tracks user load, scale out fast and in slowly, set a default instance warmup, keep deregistration delay short, cap max size to what your budget and database can take, and load-test your scaling before your customers do.

## The problem: Crumb & Co. gets popular

**Crumb & Co.** is a bakery that takes custom cake orders online: customers upload a photo of the cake they want, and bakers see the list of orders. For two years the website ran happily on one small EC2 virtual server. Then a food blogger posted about their "photo-to-cake" service the week before Mother's Day.

Here's what happened, hour by hour:

1. Traffic triples. Pages take 4 seconds to load. CPU on the server sits at 100 %.
2. Someone resizes the server to a bigger instance type. That needs a stop and start: the site is down for five minutes at the busiest time of the year.
3. Traffic keeps climbing. The biggest affordable instance is still not enough.
4. At 2 a.m. the server's underlying host has a hardware fault. The site is down until someone wakes up.
5. After Mother's Day, traffic drops back to normal, but the huge server keeps running (and billing) for weeks because nobody remembers to shrink it.

Every one of those problems has the same shape: **the amount of computer you have doesn't follow the amount of demand you have**, and **one computer is a single point of failure**. This post fixes both. The final architecture looks like this:

```mermaid
flowchart LR
    U[Customers] -->|DNS: shop.crumb.example| R53[Route 53]
    R53 --> ALB[Application Load Balancer]
    subgraph VPC
      ALB --> A1[EC2 in AZ a]
      ALB --> A2[EC2 in AZ b]
      ALB --> A3[EC2 in AZ c]
      subgraph ASG[Auto Scaling group: min 2, max 10]
        A1
        A2
        A3
      end
    end
    A1 & A2 & A3 --> D[(DynamoDB: orders, sessions)]
    A1 & A2 & A3 --> S3[(S3: cake photos)]
    CW[CloudWatch metrics] -.->|target tracking| ASG
```

## Core concepts from zero

### Capacity, load and the two ways to grow

**Load** is the work arriving at your system: requests per second, concurrent connections, bytes per second, messages in a queue. **Capacity** is how much load your system can handle while still meeting your goals (for example, "95 % of page loads under 300 ms"). When load exceeds capacity, latency rises, then requests start timing out, then the system falls over.

There are two ways to add capacity:

- **Vertical scaling (scaling up)**: replace the machine with a bigger one. More vCPUs, more memory, faster network. On EC2 this means changing the **instance type** (say, `t3.medium` → `m7i.2xlarge`), which requires stopping the instance.
- **Horizontal scaling (scaling out)**: add more machines of the same kind and share the work among them. Removing machines is **scaling in**.

> **Q&A — Vertical or horizontal scaling?**
>
> | | Vertical (up/down) | Horizontal (out/in) |
> |---|---|---|
> | How | Bigger instance type | More instances |
> | Code changes needed | None | App must be stateless (or state must be shared) |
> | Ceiling | The largest instance type (and its price) | Practically none for the web tier; the bottleneck moves to the database |
> | Downtime to change | Usually a stop/start (minutes) | None; instances join and leave live |
> | Failure tolerance | One machine = single point of failure | Losing one of N machines costs 1/N of capacity |
> | Granularity | Coarse: each size step roughly doubles cost | Fine: add one small instance at a time |
> | Typical use | Databases' primary node, legacy apps, quick fix | Web/API tiers, workers, anything stateless |
>
> In practice teams do both: they pick a sensible instance size (vertical, tuned rarely) and let the count change automatically (horizontal, tuned constantly). Databases are the classic exception, because writes are hard to spread; see the database section below.

### Scalability vs elasticity

Two words people use interchangeably but shouldn't:

- **Scalability** is the *ability* to handle more load by adding resources. A system that needs a rewrite to go from 1 to 10 servers isn't scalable.
- **Elasticity** is *automatically* adding resources when load rises and *removing* them when it falls, so capacity tracks demand like a rubber band. Elasticity is what saves money: in the cloud you pay for what's running, so idle capacity at 3 a.m. is wasted cash.

AWS names hint at this: **EC2** is the *Elastic* Compute Cloud, **ElastiCache** and **Elastic Load Balancing** carry the same word. Serverless services like Lambda, S3, DynamoDB on-demand and SQS are elastic without any configuration: you never choose a server count at all (see [serverless](07-serverless-and-microservices.md)).

> **Q&A — If the cloud is elastic, why do I have to configure anything?**
>
> Because "elastic" for EC2 means *you can* change capacity in minutes through an API, not that AWS guesses when to. For servers you manage (EC2, ECS tasks, database replicas) you tell AWS the rules: the range of sizes allowed, the metric to watch and the target. For fully managed storage the elasticity is automatic: S3 and EFS grow as you write, DynamoDB on-demand absorbs traffic without capacity settings. Note that not *all* storage is automatic: an EBS volume has a fixed size you must grow (Elastic Volumes lets you do it online), and RDS storage only grows by itself if you enable **storage autoscaling** with a maximum.

### Statelessness: the price of admission for horizontal scaling

A server is **stateless** if it keeps nothing between requests that another server would need. Any request can go to any server and get the same answer. A **stateful** server keeps something important locally: logged-in sessions in memory, uploaded files on its disk, a cart in a local variable.

Horizontal scaling breaks stateful servers in three ways:

1. **Requests land on different servers.** Customer logs in on server A, next click goes to server B, which has never heard of them. Logged out.
2. **Scale-in deletes data.** The ASG terminates server C at 3 a.m.; every photo uploaded to C's disk is gone.
3. **New servers start empty.** A server added during a spike has no cache, so the first requests are slow.

The fix is to **move state out of the instance** into services built to share it:

| State | Where it should live |
|---|---|
| User sessions / login tokens | Signed tokens (JWT) the client carries, or a session table in DynamoDB / ElastiCache |
| Uploaded files | S3 (with presigned URLs so uploads skip your servers entirely; see [storage](03-storage-s3-ebs-efs.md)) |
| Business data | RDS / Aurora / DynamoDB |
| Caches | ElastiCache (Redis/Valkey/Memcached), see [caching](12-caching-and-cdn.md) |
| Background jobs | SQS queues, see [messaging](13-messaging-and-events.md) |
| Configuration | Parameter Store / AppConfig / environment, baked into the launch template |
| Logs | CloudWatch Logs via the agent, see [observability](16-observability.md) |

Once the instance holds nothing precious, it becomes **disposable** ("cattle, not pets"): any instance can be killed at any time and replaced by an identical one. Everything else in this post depends on that.

> **Q&A — Sticky sessions or stateless servers?**
>
> **Sticky sessions** (session affinity) make the load balancer send all requests from one client to the same target, usually via a cookie. They let a stateful app run behind a load balancer without changes, which is why they exist. But they fight scaling: new instances get no existing users, a hot customer can overload one target, scale-in or a crash still logs people out, and load gets uneven. Use stickiness as a migration crutch or when the protocol truly requires it (some WebSocket or legacy apps), and set a short duration. The goal is stateless servers with shared state.

## Auto Scaling groups in depth

### What an ASG is

An **Auto Scaling group** is a logical collection of EC2 instances that AWS manages as one unit. You give it:

- **What to launch**: a **launch template** (AMI, instance type, security groups, IAM instance profile, user data, storage, metadata options; see [EC2](05-compute-ec2.md)).
- **Where to launch**: a list of subnets, ideally one per Availability Zone.
- **How many**: **minimum**, **maximum** and **desired** capacity.
- **When to change**: scaling policies (optional; without them the ASG just keeps the count steady).
- **How to judge health**: EC2 status checks only, or also ELB health checks (and optionally VPC Lattice or EBS checks).

The ASG then runs a simple control loop forever: *"Do I have `desired` healthy, running instances? If fewer, launch; if more, terminate."* That loop alone gives you **self-healing**, even with no scaling policies at all. A one-instance ASG with min = max = desired = 1 is a perfectly valid pattern: it means "keep exactly one of these alive".

> **Q&A — Min, max and desired: who sets what?**
>
> **Min** and **max** are the guard rails you set; nothing ever pushes the group outside them. **Desired** is the current target count, and it's the knob that scaling policies, scheduled actions and humans turn. If a policy asks for 15 but max is 10, you get 10. Common trap in IaC: if your template hard-codes `desiredCapacity`, every deploy resets the group to that number, undoing whatever scaling had done. In CDK, leave `desiredCapacity` unset unless you mean it.

### Launch templates

A **launch template** is a versioned blueprint for instances. Each change creates a new version; the ASG points at a specific version, `$Latest` or `$Default`. Launch templates replaced the older **launch configurations**, which are immutable, unversioned and lack newer features (mixed instance types, Spot options, IMDSv2 settings, multiple network interfaces). AWS has deprecated launch configurations; newer accounts can't create them at all. Use launch templates.

Good launch templates for ASGs:

- Use an AMI that boots fast. Either bake the app into a custom AMI (with EC2 Image Builder or Packer) or keep user data short. Every minute of boot time is a minute of overload during a spike.
- Require **IMDSv2** (instance metadata service with session tokens), which blocks a class of SSRF credential theft.
- Attach an **instance profile** (IAM role) instead of storing keys; see [IAM](02-iam.md).
- Don't assign public IPs to web instances; put them in private subnets behind the load balancer (see [VPC](04-networking-vpc.md)).

### Spreading across Availability Zones

An ASG with subnets in three AZs tries to keep the instance count **balanced** across them. When it launches, it picks the AZ with the fewest instances. If an AZ has trouble (no capacity for your instance type, or an outage), it launches in the others, and later **rebalances** (launching in the recovered AZ before terminating elsewhere, so capacity never dips).

This is the main availability benefit of horizontal scaling: if one AZ fails, you lose roughly a third of capacity, not all of it, and the ASG refills the other AZs. To survive an AZ loss *without* overload, run with enough headroom: with three AZs, plan for each pair of AZs to carry full load (this is called **static stability**: you don't depend on scaling, which might be slow or impaired during the very event you're surviving).

### Health checks and replacement

The ASG decides an instance is unhealthy from one or more sources:

| Health check type | What it catches | Default? |
|---|---|---|
| **EC2** | Instance not `running`, or failing EC2 **status checks** (host hardware, hypervisor, OS not responding to network) | Always on |
| **ELB** | Load balancer's health checks failing: app crashed, port closed, `/health` returning 500, dependency down | Off until you enable it |
| **VPC Lattice** | Lattice target group health checks | Off |
| **EBS** | Attached volume impaired | Off |
| **Custom** | You call `SetInstanceHealth` from your own monitoring | Manual |

An unhealthy instance is terminated and replaced. To avoid killing instances that are still booting, the ASG ignores failing checks during the **health check grace period** after launch. Set it a bit longer than your real boot-plus-warm-up time.

> **Q&A — EC2 health check or ELB health check for the ASG?**
>
> With only EC2 checks, an instance whose web server crashed but whose OS is fine looks perfectly healthy to the ASG. The load balancer stops sending it traffic (because its own checks fail), but nobody replaces it: you quietly run with one less server. Turning on the ELB health check type makes the ASG treat "failing the load balancer's checks" as unhealthy and replace it. For any ASG behind a load balancer, enable it. One caution: make the `/health` endpoint check only the instance itself, not shared dependencies. If `/health` checks the database and the database blips, *every* instance fails, and the ASG starts replacing your whole fleet at once.

### Scaling policies

A **scaling policy** changes desired capacity in response to something. AWS offers four kinds for EC2 ASGs (plus the old "simple scaling").

#### Target tracking (default choice)

You pick a metric and a target value: "keep average CPU across the group at 50 %". AWS creates CloudWatch alarms for you (one for high, one for low) and computes how many instances to add or remove, roughly:

```
new_capacity ≈ current_capacity × (current_metric / target_value)
```

So at 6 instances with 90 % CPU and a 50 % target, it aims for about 6 × 90 / 50 ≈ 11. It behaves like a thermostat.

Predefined metrics for EC2 ASGs:

| Metric | Use when |
|---|---|
| `ASGAverageCPUUtilization` | CPU-bound apps (most simple web apps) |
| `ALBRequestCountPerTarget` | Requests per instance is your real limit; tracks user load directly |
| `ASGAverageNetworkIn` / `ASGAverageNetworkOut` | Network-bound workloads (proxies, media) |

You can also track a **custom metric**, including metric math, for example "SQS messages visible ÷ number of instances" for a worker fleet ("backlog per instance").

Key behaviours to know:

- It **scales out aggressively and in conservatively**. By default the scale-out alarm fires after about 3 minutes above target; the scale-in alarm needs about 15 minutes below target. Scale-in removes capacity gradually. This asymmetry is deliberate: being under-provisioned hurts users, being over-provisioned only costs money briefly.
- **Don't edit or delete the alarms it creates.** They're managed; changes get overwritten or break the policy.
- You can **disable scale-in** on a policy (and let another policy or a human handle it).
- Use metrics with **1-minute** resolution. EC2's free "basic monitoring" publishes every 5 minutes; enabling **detailed monitoring** (1-minute, small per-instance charge) makes reactions much faster.
- Multiple target tracking policies can coexist; the group scales out if *any* wants more and scales in only if *all* agree.

#### Step scaling

You create the CloudWatch alarm yourself (see [alarms](16-observability.md)) and map ranges of the metric's breach to actions:

```
CPU 60–75 %  → add 1 instance
CPU 75–90 %  → add 3 instances
CPU > 90 %   → add 30 % of current capacity
CPU < 30 %   → remove 1 instance
```

Step scaling is for when you need explicit control: asymmetric jumps, a metric target tracking can't model, or reacting to an alarm on a different resource (for example, scale workers when a queue's age-of-oldest-message alarm fires). **Simple scaling** is the older version that does one action and then waits out a **cooldown**; step scaling is better in every way, since it keeps responding while the alarm stays in breach.

> **Q&A — Target tracking or step scaling?**
>
> Start with target tracking: one number to tune, alarms managed for you, proportional response. Reach for step scaling when (a) the relationship between metric and capacity isn't proportional (adding servers doesn't reduce the metric, like queue age with a fixed producer rate), (b) you need very different scale-out and scale-in shapes, or (c) you already have a carefully tuned alarm you want to drive scaling. A common combination is target tracking for the steady-state plus a step policy as an "emergency" fast scale-out on an extreme threshold.

#### Scheduled scaling

You know the bakery's traffic jumps every Saturday at 8 a.m. and before holidays. **Scheduled actions** set min/max/desired at a time (one-off or cron, in a time zone you choose):

```
Every Saturday 07:30 America/New_York → min 6
Every Saturday 14:00 America/New_York → min 2
```

Raising *min* (rather than desired) is the usual trick: it guarantees a floor while still letting target tracking go higher.

#### Predictive scaling

**Predictive scaling** uses machine learning on up to 14 days of a load metric (CPU, network, request count, or custom) to forecast the next 48 hours, refreshes the forecast every few hours, and launches capacity **ahead** of the predicted curve. It's ideal for strong daily or weekly cycles where boot time is long, because reactive scaling always lags. Run it first in **forecast only** mode, compare the forecast with reality in the console, then switch it to **forecast and scale**. Pair it with target tracking to handle the unforecastable.

### Making scaling smooth: warmup, cooldowns and lifecycle hooks

Scaling has a feedback problem. A new instance takes time to boot and warm caches. If the policy looks at the group's metrics during that time, it sees CPU still high (the new instance isn't helping yet) and adds even more instances: overshoot. Then everything cools down and it removes them: oscillation.

- **Default instance warmup**: tells the ASG "a newly launched instance's metrics don't count toward group aggregates for N seconds". Set it to your measured time-to-useful. AWS recommends enabling it on every group; it's used by target tracking, step scaling and instance refresh.
- **Cooldown**: applies to simple scaling only; after an action, wait N seconds before another.
- **Lifecycle hooks** pause an instance in `Pending:Wait` (on launch) or `Terminating:Wait` (on terminate) until you call `CompleteLifecycleAction` or a timeout passes. Use them to run setup that must finish before traffic arrives (download a model, register with a service) or to drain work before termination (finish a job, upload logs). Hooks can notify EventBridge, SNS or SQS.
- **Warm pools** keep pre-initialized instances stopped (cheap: you pay for EBS, not compute), running, or hibernated, so scale-out starts in seconds instead of minutes. Useful for apps with very long boot.

### Scale-in: who gets terminated

When the ASG removes instances, it picks victims using a **termination policy**. The default: first balance across AZs (pick from the AZ with the most instances), then prefer instances with the oldest launch template/configuration, then those closest to the next billing hour (relevant for some purchase options), then random. You can choose other policies (`OldestInstance`, `NewestInstance`, `AllocationStrategy`) or plug in a Lambda function for custom choice.

Protect individual instances with **scale-in protection** (for example, a worker currently running a 2-hour job sets it on itself, then clears it when done).

### Changing the fleet: instance refresh

To roll out a new AMI or user-data change, update the launch template and start an **instance refresh**. The ASG replaces instances in batches while keeping a **minimum healthy percentage** (say 90 %), waits for each new instance to pass health checks and warm up, and can automatically **roll back** if CloudWatch alarms fire or checks fail. You can add **checkpoints** (pause at 20 %, verify, continue). Instance refresh, plus the **instance maintenance policy** (whether to launch-before-terminate or terminate-before-launch during replacements), is how you do rolling deployments on plain EC2.

### Mixed instances and Spot

A **mixed instances policy** lets one ASG use several instance types (`m7i.large`, `m6i.large`, `m7a.large`…) and a mix of **On-Demand** and **Spot** capacity (Spot is spare capacity at up to ~90 % discount that AWS can reclaim with 2 minutes' notice; see [EC2](05-compute-ec2.md)). Settings like "keep 2 On-Demand as a base, then 30 % On-Demand / 70 % Spot above that", with the `price-capacity-optimized` Spot allocation strategy, give large savings for stateless web tiers. **Capacity Rebalancing** launches a replacement when AWS signals elevated interruption risk, before the Spot instance is actually reclaimed. Diversifying instance types is the single most effective way to make Spot reliable.

### Scaling beyond EC2: Application Auto Scaling

ASGs are for EC2. For other services, the same target tracking / step / scheduled ideas live in **Application Auto Scaling**, which scales a **scalable dimension** of a **scalable target**:

| Service | What scales |
|---|---|
| ECS | Service desired task count (see [containers](06-containers.md)) |
| DynamoDB | Table/GSI read and write capacity units (provisioned mode) |
| Aurora | Number of Aurora Replicas |
| Lambda | Provisioned concurrency of an alias/version |
| SageMaker, EMR, Comprehend, ElastiCache, Spot Fleet, Keyspaces, custom resources… | Their own capacity dimensions |

> **Q&A — EC2 Auto Scaling or Application Auto Scaling?**
>
> Same concepts, different scope. **Amazon EC2 Auto Scaling** manages fleets of EC2 instances (launching, health replacement, AZ balancing, lifecycle hooks) and has scaling policies built in. **Application Auto Scaling** doesn't launch anything; it only adjusts a number on another service ("desired tasks = 7", "write capacity = 800") using policies. **AWS Auto Scaling scaling plans**, an older umbrella console for both, are deprecated in favour of configuring each directly.

### Scaling databases

The stateless web tier scales out easily because the state went into the database. So the database becomes the bottleneck, and it's harder, because data must stay consistent.

**Storage vs compute.** For managed databases, think in two layers: storage (data on disk) and compute (the processes running queries). Storage scaling is mostly managed: Aurora storage grows automatically up to its limit; RDS storage grows if storage autoscaling is enabled; DynamoDB storage is unlimited. The compute layer is where you choose.

**Vertical scaling of the primary.** Changing an RDS instance class means a restart. With **Multi-AZ**, RDS applies the change to the standby first and then fails over, so the outage shrinks to the failover time (typically under a minute or two), but it's not zero. **Aurora Serverless v2** scales the compute of each instance vertically in fine-grained steps (ACUs) within seconds, without restarts, which is the closest thing to automatic vertical scaling.

**Horizontal scaling of reads.** You can add **read replicas** (RDS: asynchronous copies of the primary; Aurora: up to 15 replicas sharing the same storage volume, usually milliseconds behind). Reads go to replicas, writes go to the single primary. Why only reads? If several nodes accepted writes independently, two customers could change the same order on two nodes at once and you'd need conflict resolution; a single writer avoids that. **Aurora Replica auto scaling** (via Application Auto Scaling) adds and removes replicas by target tracking on average replica CPU or connections. Replicas are asynchronous, so a read right after a write may see old data (**replication lag**); see [distributed data](11-distributed-data.md).

**Horizontal scaling of writes** requires **sharding** (splitting data across independent databases by key), which DynamoDB does for you behind the scenes and relational databases make you do yourself (or with Aurora's sharded offerings). See [distributed data](11-distributed-data.md).

**DynamoDB** has two capacity modes (see [DynamoDB](10-nosql-dynamodb.md)):

- **On-demand**: no capacity settings, pay per request, scales instantly to roughly double the previous peak and beyond over time. The default for most new tables.
- **Provisioned + auto scaling**: you set min and max read/write capacity units and a **target utilization** (say 70 %). Application Auto Scaling watches `ConsumedReadCapacityUnits`/`ConsumedWriteCapacityUnits` and adjusts provisioned capacity to keep consumption near the target. During a sudden full-table scan, consumption jumps, the alarm fires, and capacity rises, but with a lag of minutes, so sudden spikes can still be throttled; burst capacity absorbs a little. Scale-downs are limited in number per day.

The metrics that drive database scaling are usually throughput and connection-related (consumed capacity, replica CPU, connection count, replica lag), not just CPU.

## Load balancing in depth

### The problem a load balancer solves

When the ASG launches instance number four, how does a customer's browser know to send some requests there? Clients can't track a changing list of server IPs. Even without auto scaling, any time you have more than one server you need something that:

1. Gives clients **one stable address**.
2. **Distributes** requests across servers.
3. **Notices failures** and stops sending traffic to broken servers.
4. **Absorbs change**: servers join and leave without clients noticing.

That something is a **load balancer**. It's a reverse proxy (or packet forwarder) sitting in front of a pool of servers.

### Layer 4 vs layer 7

Networking is described in layers (see [VPC](04-networking-vpc.md)). Two matter here:

- **Layer 4 (transport)**: TCP and UDP. A layer-4 balancer sees IP addresses, ports and connections, but not what's inside. It forwards a whole connection (or UDP flow) to one backend. Fast, protocol-agnostic, but can't route by URL.
- **Layer 7 (application)**: HTTP(S), gRPC. A layer-7 balancer terminates the client's connection, reads each request (method, path, host, headers, cookies), decides where it goes, and opens its own connection to the backend. Smarter, can route each request differently, can modify headers, but does more work per request.

### Push vs pull: how a balancer learns about backends

A load balancer needs two facts about each backend: **is it alive?** and **how busy is it?** There are two ways to collect them, a classic distributed-systems trade-off:

- **Push**: backends report their status (load, health) to the balancer. Fresh information, sent as soon as it changes. But silence is ambiguous: if a backend crashes or the network between them fails, the balancer just sees "no update" and may keep trusting stale "I'm fine" data.
- **Pull**: the balancer periodically probes each backend. Silence is unambiguous (a timeout means trouble), but data is only as fresh as the polling interval, and polling too often wastes resources.

Robust systems combine them: push (or in-band signals) for timely load information, and periodic pulls as a liveness check that detects dead backends.

AWS's ELB is primarily **pull-based** for health: it sends **health checks** to every registered target on a schedule. For load, it doesn't poll CPU at all. Instead it uses **in-band signals** it already sees: an ALB knows how many requests it currently has outstanding to each target, and how each target's responses look (errors, latency). NLB additionally uses **passive health checks**, noticing failed connections as they happen. This is worth stating plainly because it's a common misconception:

> ELB does **not** collect CPU utilization from your instances to route traffic. CPU is what *Auto Scaling* typically watches (through CloudWatch) to decide how many instances to run. The load balancer decides *which* instance gets each request using its routing algorithm and health checks.

### Elastic Load Balancing: the family

**Elastic Load Balancing (ELB)** is AWS's managed load balancer service. AWS runs the balancer nodes for you (in each AZ you enable), scales them with your traffic, patches them, and makes them highly available. There are four types:

| | **Application LB (ALB)** | **Network LB (NLB)** | **Gateway LB (GWLB)** | Classic LB (CLB) |
|---|---|---|---|---|
| Layer | 7 | 4 | 3 (network, bump-in-the-wire) | 4/7 (legacy) |
| Protocols | HTTP, HTTPS, HTTP/2, gRPC, WebSocket | TCP, UDP, TLS, TCP_UDP, QUIC (newer) | All IP traffic (GENEVE to appliances) | HTTP/S, TCP, SSL |
| Routing | Per request: host, path, headers, method, query string, source IP | Per flow: hash of connection tuple | Per flow: hash | Basic |
| Targets | Instances, IPs, Lambda functions | Instances, IPs, an ALB | Instances, IPs (appliances) | Instances |
| Static IP | No (use DNS name; or NLB in front, or Global Accelerator) | Yes, one per AZ; can use your Elastic IPs | n/a | No |
| Client source IP to target | Via `X-Forwarded-For` header | Preserved (for instance targets; configurable for IP) | Preserved | Via header / proxy protocol |
| TLS termination | Yes, with ACM certificates, SNI, mTLS | Yes (TLS listener) or pass-through | No | Yes |
| Auth at the edge | OIDC / Cognito login | No | No | No |
| Latency | Milliseconds | Very low (microseconds of overhead) | Low | — |
| Security groups | Yes | Yes (optional, since 2023) | No | Yes |
| PrivateLink (endpoint service) | Via NLB in front | Yes | Yes (GWLB endpoints) | No |
| Use it for | Websites, REST/gRPC APIs, microservices | Non-HTTP protocols, game servers, IoT, extreme throughput, static IPs, PrivateLink | Firewalls, IDS/IPS, deep packet inspection fleets | Nothing new; migrate off |

> **Q&A — ALB or NLB?**
>
> Ask what you need to look at. If routing depends on anything in the HTTP request (paths like `/api` vs `/images`, hostnames like `shop.` vs `admin.`, headers, cookies), or you want TLS offload with many certificates, user authentication, Lambda targets or rich request-level metrics, choose **ALB**. If your protocol isn't HTTP (MQTT, SMTP, game UDP, a database protocol), you need **static IPs** a partner can allow-list, you must preserve client IPs at the TCP level, you're exposing a service via **PrivateLink**, or you need millions of connections with the lowest latency, choose **NLB**. They compose: NLB → ALB targets gives you static IPs and PrivateLink in front of layer-7 routing.

> **Q&A — What is a Gateway Load Balancer actually for?**
>
> Not for your app. GWLB lets you insert a fleet of third-party network appliances (firewalls, intrusion detection, packet inspection) transparently into traffic paths. Route tables send traffic to a **GWLB endpoint**; GWLB wraps each packet in **GENEVE** encapsulation (UDP port 6081) and sends it to a healthy appliance chosen by flow hash, keeping both directions of a flow on the same appliance; the appliance inspects and returns it; traffic continues to its destination. The appliances scale horizontally like any target group, and neither the clients nor the servers see the GWLB. If you're not running security appliances, you won't need it.

### Anatomy: listeners, rules, target groups, targets

Every modern ELB is assembled from the same parts:

```
Load balancer  (DNS name, nodes in each enabled AZ, security group)
 └── Listener   (protocol + port, e.g. HTTPS:443, with certificate)
      └── Rules  (priority-ordered: IF conditions THEN actions)       ← ALB only
           └── Target group (protocol + port, health check, algorithm, stickiness)
                └── Targets (instance i-0abc:80, IP 10.0.3.7:8080, a Lambda function…)
```

- A **listener** waits for connections on one protocol and port. An ALB typically has HTTP:80 (which only redirects to HTTPS) and HTTPS:443.
- **Rules** (ALB) are evaluated in priority order. **Conditions**: `host-header`, `path-pattern`, `http-header`, `http-request-method`, `query-string`, `source-ip`. **Actions**: `forward` (to one target group, or several with **weights**), `redirect`, `fixed-response`, `authenticate-oidc` / `authenticate-cognito`. Each listener has a **default action** for anything that matches no rule.
- A **target group** is a named pool of targets plus how to talk to them and check them. It's the unit an ASG attaches to: the ASG registers each new instance in the target group and deregisters instances it terminates.
- A **target** is the thing receiving traffic. Target type is fixed per group: `instance` (traffic goes to the instance's primary IP, ports per registration), `ip` (any private IP, including on-premises over Direct Connect/VPN, or ECS awsvpc tasks), `lambda` (ALB invokes the function with the request as JSON), or `alb` (NLB only).

At Crumb & Co. this could look like:

| Rule priority | Condition | Action |
|---|---|---|
| 10 | Host `admin.crumb.example` | `authenticate-oidc` then forward → `admin-tg` |
| 20 | Path `/api/*` | forward → `orders-api-tg` (ECS tasks) |
| 30 | Path `/healthz` | fixed-response 200 |
| default | — | forward → `web-tg` (EC2 ASG) |

Weighted forward actions give you **blue/green** and **canary** deployments at the load balancer: forward 95 % to `web-v1-tg`, 5 % to `web-v2-tg`, watch errors, shift weight.

### Routing algorithms

Within a target group, which healthy target gets the next request?

**ALB** (configured per target group):

- **Round robin** (default): each target in turn. Simple and fair if requests cost about the same.
- **Least outstanding requests (LOR)**: send to the target with the fewest in-flight requests. Better when request cost varies a lot (a cake-photo upload vs a tiny JSON fetch) or targets have different sizes. Caveat: a newly added target has zero outstanding requests and can get flooded; combine with slow start.
- **Weighted random**: random choice with weights; enables **Automatic Target Weights (ATW)** with **anomaly mitigation**, where the ALB detects targets with abnormally high error rates or latency (compared to their peers) and automatically sends them less traffic, a smarter in-band signal than health checks alone.

**NLB**: a **flow hash**. For TCP, it hashes protocol, source IP and port, destination IP and port, and TCP sequence number, and sends the whole connection to one target. All packets of a connection go to the same target; different connections spread out. This means NLB balances *connections*, not requests: a few long-lived connections carrying heavy traffic can make load uneven. **GWLB** hashes the 5-tuple (or 3- or 2-tuple, configurable) to keep flows sticky to an appliance.

**Slow start** (ALB, round robin and LOR): a newly healthy target's share of requests ramps linearly over a window (30–900 seconds) so it can warm caches and JIT before taking full load.

### Health checks in detail

Each target group defines a health check the load balancer nodes send to every target:

| Setting | ALB default | Meaning |
|---|---|---|
| Protocol / port / path | HTTP, traffic port, `/` | What to request |
| Interval | 30 s | How often each LB node checks (multiple nodes check independently, so a target sees more probes than one per interval) |
| Timeout | 5 s | How long to wait for a response |
| Healthy threshold | 5 | Consecutive successes to mark healthy |
| Unhealthy threshold | 2 | Consecutive failures to mark unhealthy |
| Success codes (matcher) | `200` | Any code or range 200–499, e.g. `200-299` |

So with defaults, a target is marked unhealthy after about 60 seconds of failure and healthy after about 150 seconds of success. For faster reaction, use interval 10 s, healthy threshold 2–3, unhealthy threshold 2.

Target states: `initial` (registering, first checks pending), `healthy`, `unhealthy`, `unused` (not in an enabled AZ or not attached to a listener), `draining` (deregistering), `unavailable` (health checks disabled).

Two subtle behaviours:

- **Fail open.** If *every* target in a target group is unhealthy, ALB and NLB route to all of them anyway, on the theory that a probably-broken target is better than a certainly-broken empty pool (your health check may be the thing that's wrong). You can tune this with **target group health** thresholds (DNS failover / unhealthy state routing), which say "if fewer than N targets or X % are healthy, treat the whole group/zone as unhealthy".
- **Shallow vs deep health checks.** A **shallow** check ("process is up and responding") is safe. A **deep** check ("I can reach the database and S3") detects more, but a shared dependency failing makes every target fail at once, and combined with ASG ELB health checks can turn a database blip into a fleet-wide replacement storm. Common pattern: shallow `/health` for the load balancer, deep checks feeding alarms ([observability](16-observability.md)).

### Connection draining (deregistration delay)

When a target is deregistered (scale-in, deployment, health replacement), the ALB stops sending it **new** requests but lets **in-flight** requests finish, up to the **deregistration delay** (default 300 seconds). The target shows `draining`. Then the connection is closed and, for an ASG, termination proceeds.

Five minutes is too long for most web apps whose requests take under a second: it slows every deployment and scale-in. Set it to slightly more than your longest normal request (say 30 s). Keep it longer for long uploads, WebSockets or streaming.

### Stickiness

ALB supports two kinds of **sticky sessions** per target group:

- **Duration-based**: the ALB issues its own cookie (`AWSALB`) that pins a client to a target for a set time.
- **Application-based**: your app sets a cookie; the ALB issues `AWSALBAPP` tracking it, so stickiness follows your session's lifetime.

NLB offers source-IP stickiness. See the earlier Q&A on why you should usually avoid stickiness.

### Cross-zone load balancing

Each ELB has **nodes** in each enabled AZ, and DNS returns the IPs of all of them, so clients spread roughly evenly across nodes. The question is whether a node in AZ a may send traffic to targets in AZ b.

> **Q&A — Should cross-zone load balancing be on?**
>
> Imagine AZ a has 2 targets and AZ b has 8. DNS splits clients 50/50 between the two nodes. **Without** cross-zone, each of AZ a's 2 targets gets 25 % of all traffic while each of AZ b's gets 6.25 %: badly uneven. **With** cross-zone, every node spreads across all 10 targets, each getting 10 %. For **ALB**, cross-zone is always on at the load-balancer level (you can turn it off per target group) and inter-AZ traffic is free. For **NLB** and **GWLB** it's **off** by default, and turning it on incurs normal inter-AZ data transfer charges. Keep it on for ALB; for NLB, either enable it or keep target counts balanced per AZ (an ASG does that). Turning it off is useful when you want AZ isolation, for example to use **zonal shift** (Application Recovery Controller) to pull an impaired AZ out of service quickly.

### TLS, headers and other ALB features worth knowing

- **TLS termination**: attach certificates from **AWS Certificate Manager (ACM)** (public certificates are free and auto-renew) to an HTTPS listener. Multiple certificates are served by **SNI** (the client says which hostname it wants). Choose a **security policy** that sets minimum TLS version and ciphers (prefer TLS 1.2+/1.3 policies). Traffic from ALB to targets can be HTTP (inside your VPC) or HTTPS if you need encryption end to end; see [security](18-security-in-depth.md).
- **Mutual TLS (mTLS)**: ALB can verify client certificates against a trust store, or pass them through to targets.
- **Headers**: ALB adds `X-Forwarded-For` (client IP chain), `X-Forwarded-Proto` (http/https) and `X-Forwarded-Port`, plus `X-Amzn-Trace-Id` for tracing. Your app must read the client IP from `X-Forwarded-For`, not from the TCP connection (which is the ALB's IP).
- **Idle timeout**: 60 s by default; connections with no data for that long are closed. Raise it for slow long-polling; make sure your app server's keep-alive timeout is **longer** than the ALB's, or you'll get sporadic 502s when the app closes a connection the ALB is about to reuse.
- **Error codes you'll meet**: `502 Bad Gateway` (target closed the connection or sent a malformed response), `503 Service Unavailable` (no registered targets at all), `504 Gateway Timeout` (target didn't respond within the idle timeout). `HTTPCode_ELB_5XX_Count` vs `HTTPCode_Target_5XX_Count` metrics tell you whether the balancer or your app produced an error.
- **Lambda targets**: the ALB converts the HTTP request into an event and invokes the function; a cheap way to put a few serverless endpoints behind the same domain.
- **WAF**: attach AWS WAF to an ALB to filter attacks before they reach targets ([security](18-security-in-depth.md)).

### How ELB itself scales (and what it costs)

ELB is elastic too: AWS adds capacity to the balancer as traffic grows. ALB scales its nodes and changes the IPs behind its DNS name over time, which is why you must always use the **DNS name**, never a resolved IP, and why the DNS TTL is 60 seconds. For truly sudden, massive spikes (a TV ad, a ticket sale), you can pre-provision with **LCU reservation** (for ALB and NLB) instead of relying on gradual scaling.

Pricing at the time of writing (us-east-1; check the [ELB pricing page](https://aws.amazon.com/elasticloadbalancing/pricing/)):

| Type | Per hour | Per capacity unit-hour |
|---|---|---|
| ALB | ~$0.0225 | ~$0.008 per **LCU** |
| NLB | ~$0.0225 | ~$0.006 per **NLCU** |
| GWLB | ~$0.0125 | ~$0.004 per **GLCU** |

An ALB **LCU** (Load Balancer Capacity Unit) is measured on four dimensions and you pay for whichever is highest each hour: new connections (25/s), active connections (3,000/min), processed bytes (1 GB/hour for EC2/IP targets, 0.4 GB for Lambda) and rule evaluations (1,000/s, with the first 10 rules free). A load balancer also has public IPv4 addresses in each AZ, which AWS charges for per hour. A small site pays roughly $16–25/month for an idle ALB, which is why teams share one ALB across many services with host/path rules.

## The DNS layer: Route 53 routing policies

A load balancer lives in one region. To spread traffic across regions, or to do coarse-grained traffic shifting, you go one level up: **DNS**. **Amazon Route 53** is AWS's DNS service (basics in [VPC](04-networking-vpc.md)): it answers "what IP is `shop.crumb.example`?" Because the answer can depend on rules, DNS becomes a global load balancer.

### Alias records

For AWS targets use an **alias record**, a Route 53 extension that points a name at an AWS resource (ALB/NLB, CloudFront, API Gateway, S3 website, another record in the zone). Alias records work at the **zone apex** (`crumb.example` itself, where a CNAME isn't allowed), automatically follow the target's changing IPs, can inherit the target's health (**evaluate target health**), and queries to alias records pointing at AWS resources are free.

### Routing policies

| Policy | Answers with… | Typical use |
|---|---|---|
| **Simple** | The record's value(s); no health checks | One resource |
| **Weighted** | Records chosen in proportion to weights (e.g. 90/10) | Canary or blue/green across stacks or regions; A/B |
| **Latency** | The record in the region with the lowest measured latency from the resolver's location | Multi-region active-active apps |
| **Failover** | The primary if healthy, else the secondary | Active-passive disaster recovery |
| **Geolocation** | Records by the user's continent/country/US state, with a default | Compliance, localisation, licensing |
| **Geoproximity** | By geographic distance, with a **bias** to grow or shrink a region's area (Traffic Flow or record config) | Shifting load between regions by geography |
| **Multivalue answer** | Up to 8 healthy records, randomly chosen | Simple client-side spreading with health checks (not a substitute for an LB) |
| **IP-based** | Records by the client's IP range (CIDR collections you define) | Routing ISPs or corporate networks to specific endpoints |

Policies can be **nested** (for example latency between regions, then weighted within a region) using alias records pointing at other records, or visually with **Traffic Flow** policies.

### Health checks and failover

**Route 53 health checks** probe an endpoint (HTTP/HTTPS/TCP) from checkers in multiple AWS regions every 30 s (or 10 s for a higher fee); it's unhealthy when more than a set fraction of checkers see failures. Health checks can also be **calculated** (combine other checks with AND/OR/at-least-N) or **based on a CloudWatch alarm** (useful for private endpoints the public checkers can't reach). Records attached to an unhealthy check are left out of answers.

A Crumb & Co. multi-region setup once it opens shops on both coasts:

```
shop.crumb.example   latency  → us-east-1 alias → ALB-east  (evaluate target health)
                     latency  → us-west-2 alias → ALB-west  (evaluate target health)
```

Users get the closer region; if ALB-east has no healthy targets, Route 53 stops returning it and everyone goes west.

> **Q&A — Route 53 or a load balancer?**
>
> They work at different levels and you usually use both. Route 53 picks *which endpoint's address the client gets*, once per DNS lookup, with answers cached by resolvers for the record's **TTL** (alias records use the target's TTL; ALB's is 60 s). It can't see individual requests, and failover speed is bounded by health check detection plus TTL plus clients that ignore TTLs, so think minutes, not milliseconds. A load balancer picks *which target gets each request or connection*, in real time, inside a region. So: Route 53 across regions (or between whole stacks), ELB across instances. For faster, anycast-based regional failover with static IPs, **AWS Global Accelerator** sits in between.

> **Q&A — Failover routing or weighted routing for disaster recovery?**
>
> **Failover** is binary active-passive: all traffic to primary until its health check fails, then all to secondary. It's simplest when the secondary is a standby. **Weighted** with health checks gives active-active: traffic split by weight, and unhealthy records drop out automatically, so the healthy side takes everything. Weighted also lets you shift traffic gradually (0 → 10 → 50 → 100 %) for migrations. A weight of 0 on all records means "share equally"; a weight of 0 on one record means "never, unless all others are unhealthy".

## Putting it together: how a request and a spike flow

A normal request:

1. Browser resolves `shop.crumb.example`. Route 53 (latency policy) returns the IPs of the us-east-1 ALB's nodes.
2. Browser connects to one ALB node, TLS is terminated with the ACM certificate.
3. The listener's rules match path `/` → `web-tg`. The algorithm (LOR) picks a healthy instance, possibly in another AZ.
4. The instance reads the session from DynamoDB, renders the page, returns it via the ALB.

A spike:

1. Saturday 08:00, traffic doubles. Average CPU (1-minute detailed monitoring) rises from 45 % to 85 %.
2. After ~3 minutes above the 50 % target, the target tracking alarm fires. The policy computes 4 × 85/50 ≈ 7 and sets desired = 7.
3. The ASG launches 3 instances, balanced across AZs, from the launch template. They boot, run user data, and start passing the ALB health check.
4. Once healthy, the ALB adds them to rotation (slow start ramps their share). Default instance warmup keeps their early metrics from distorting the average.
5. CPU drops to ~50 %. Hours later, after traffic falls and CPU stays low for ~15 minutes, the policy scales in step by step. Each victim is deregistered, drains for 30 s, then terminates.

## Hands-on lab: a self-healing, auto-scaling web tier with CDK

You'll build: a VPC across two AZs, an ASG of small EC2 instances running a tiny Python web server, an internet-facing ALB in front, and a target tracking policy on CPU. Then you'll watch the ALB spread requests, generate load to trigger scale-out, and break an instance to watch it get replaced.

> **Cost note.** This lab is **not** entirely free. At the time of writing in us-east-1: the ALB is about $0.0225/hour plus LCUs (pennies at lab traffic), each `t3.micro` about $0.0104/hour (up to 4 during the test), public IPv4 addresses $0.005/hour each, and detailed monitoring a small per-instance charge. An hour of lab typically costs well under $0.50. Accounts covered by the AWS Free Tier may have some of this covered by free-tier usage or credits. No NAT gateway is created (that would cost more). **Do the Clean up step.**

Prerequisites: an AWS account, AWS CLI v2 configured, Node.js 20+, CDK v2 (`npm install -g aws-cdk`), and the account/region bootstrapped (`cdk bootstrap`), as in the [IaC post](08-infrastructure-as-code.md).

### Step 1: Create the project

```bash
mkdir scaling-lab && cd scaling-lab
cdk init app --language typescript
```

### Step 2: The web app (user data)

The instance runs a small Python HTTP server with four endpoints:

- `/` returns the instance ID and AZ, so you can see the load balancer spreading requests.
- `/work` burns CPU for about 200 ms, so you can create load.
- `/health` returns 200 (or 500 once broken).
- `/break` flips health to failing, to simulate an app crash.

Create `lib/app.py`:

```python
import hashlib
import json
import time
import urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

healthy = True


def imds(path: str) -> str:
    """Read instance metadata using IMDSv2 (session token required)."""
    token_req = urllib.request.Request(
        "http://169.254.169.254/latest/api/token",
        method="PUT",
        headers={"X-aws-ec2-metadata-token-ttl-seconds": "60"},
    )
    token = urllib.request.urlopen(token_req, timeout=2).read().decode()
    req = urllib.request.Request(
        f"http://169.254.169.254/latest/meta-data/{path}",
        headers={"X-aws-ec2-metadata-token": token},
    )
    return urllib.request.urlopen(req, timeout=2).read().decode()


INSTANCE_ID = imds("instance-id")
AZ = imds("placement/availability-zone")


class Handler(BaseHTTPRequestHandler):
    def _send(self, code: int, body: dict) -> None:
        data = json.dumps(body).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def do_GET(self) -> None:
        global healthy
        if self.path == "/health":
            self._send(200 if healthy else 500, {"healthy": healthy})
        elif self.path == "/break":
            healthy = False
            self._send(200, {"broken": INSTANCE_ID})
        elif self.path == "/work":
            end = time.time() + 0.2          # burn ~200 ms of CPU
            h = b"cake"
            while time.time() < end:
                h = hashlib.sha256(h).digest()
            self._send(200, {"instance": INSTANCE_ID, "az": AZ, "worked": True})
        else:
            self._send(200, {"instance": INSTANCE_ID, "az": AZ})

    def log_message(self, *args) -> None:    # keep the console quiet
        pass


ThreadingHTTPServer(("0.0.0.0", 80), Handler).serve_forever()
```

### Step 3: The stack

Replace `lib/scaling-lab-stack.ts` with:

```typescript
import * as cdk from 'aws-cdk-lib';
import * as fs from 'fs';
import * as path from 'path';
import { Construct } from 'constructs';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as autoscaling from 'aws-cdk-lib/aws-autoscaling';
import * as elbv2 from 'aws-cdk-lib/aws-elasticloadbalancingv2';

export class ScalingLabStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // 1. Network: 2 AZs, public subnets only, no NAT gateway (keeps cost down).
    //    In production, put instances in private subnets (see the VPC post).
    const vpc = new ec2.Vpc(this, 'Vpc', {
      maxAzs: 2,
      natGateways: 0,
      subnetConfiguration: [
        { name: 'public', subnetType: ec2.SubnetType.PUBLIC, cidrMask: 24 },
      ],
    });

    // 2. Instance security group: no inbound rules yet. The ALB target
    //    registration below opens port 80 from the ALB's security group only.
    const appSg = new ec2.SecurityGroup(this, 'AppSg', {
      vpc,
      description: 'Web instances; inbound only from the ALB',
    });

    // 3. User data: install the app as a systemd service.
    const appCode = fs.readFileSync(path.join(__dirname, 'app.py'), 'utf8');
    const userData = ec2.UserData.forLinux();
    userData.addCommands(
      'mkdir -p /opt/app',
      `cat > /opt/app/app.py <<'EOF'\n${appCode}\nEOF`,
      `cat > /etc/systemd/system/cakeweb.service <<'EOF'
[Unit]
Description=Crumb demo web app
After=network-online.target
[Service]
ExecStart=/usr/bin/python3 /opt/app/app.py
Restart=always
[Install]
WantedBy=multi-user.target
EOF`,
      'systemctl daemon-reload',
      'systemctl enable --now cakeweb',
    );

    // 4. Launch template: the blueprint for every instance.
    const launchTemplate = new ec2.LaunchTemplate(this, 'WebLt', {
      instanceType: ec2.InstanceType.of(ec2.InstanceClass.T3, ec2.InstanceSize.MICRO),
      machineImage: ec2.MachineImage.latestAmazonLinux2023(),
      securityGroup: appSg,
      userData,
      requireImdsv2: true,      // block IMDSv1
      detailedMonitoring: true, // 1-minute metrics → faster scaling
    });

    // 5. Auto Scaling group: 1–4 instances, spread over both AZs.
    //    desiredCapacity is deliberately NOT set, so deploys don't reset it.
    const asg = new autoscaling.AutoScalingGroup(this, 'WebAsg', {
      vpc,
      vpcSubnets: { subnetType: ec2.SubnetType.PUBLIC },
      launchTemplate,
      minCapacity: 1,
      maxCapacity: 4,
      // Replace instances that fail the ALB health check, not only EC2 checks.
      healthChecks: autoscaling.HealthChecks.withAdditionalChecks({
        additionalTypes: [autoscaling.AdditionalHealthCheckType.ELB],
        gracePeriod: cdk.Duration.seconds(90),
      }),
      defaultInstanceWarmup: cdk.Duration.seconds(60),
    });

    // 6. Target tracking: keep average CPU near 40 %.
    asg.scaleOnCpuUtilization('Cpu40', {
      targetUtilizationPercent: 40,
    });

    // (Optional) A scheduled floor for a known peak, e.g. Saturday mornings:
    // asg.scaleOnSchedule('SaturdayRush', {
    //   schedule: autoscaling.Schedule.cron({ weekDay: 'SAT', hour: '12', minute: '30' }),
    //   minCapacity: 2,
    // });

    // 7. Internet-facing ALB with an HTTP listener.
    const alb = new elbv2.ApplicationLoadBalancer(this, 'Alb', {
      vpc,
      internetFacing: true,
    });
    const listener = alb.addListener('Http', { port: 80, open: true });

    // 8. Target group = the ASG. CDK wires the SG rule ALB → instances:80.
    listener.addTargets('Web', {
      port: 80,
      targets: [asg],
      healthCheck: {
        path: '/health',
        interval: cdk.Duration.seconds(10),
        healthyThresholdCount: 2,
        unhealthyThresholdCount: 2,
      },
      deregistrationDelay: cdk.Duration.seconds(30),
    });

    new cdk.CfnOutput(this, 'Url', { value: `http://${alb.loadBalancerDnsName}` });
    new cdk.CfnOutput(this, 'AsgName', { value: asg.autoScalingGroupName });
  }
}
```

Notes on the choices:

- **HTTP only** keeps the lab short; production uses HTTPS with an ACM certificate and an HTTP→HTTPS redirect.
- **`healthChecks` with ELB**: without it, `/break` would take an instance out of rotation but never replace it.
- **`defaultInstanceWarmup`**: our app is ready in well under a minute; set it to your real readiness time.
- `scaleOnCpuUtilization` creates a target tracking policy; CDK and AWS create the two alarms. You could instead use `asg.scaleOnRequestCount('Req', { targetRequestsPerMinute: 600 })`, which tracks `ALBRequestCountPerTarget`.

### Step 4: Deploy

```bash
npx cdk diff
npx cdk deploy
```

Takes about 4–6 minutes. Note the two outputs, then:

```bash
URL=<the Url output>
ASG=<the AsgName output>
```

### Step 5: See the load balancer at work

Wait until the target is healthy, then:

```bash
for i in $(seq 1 6); do curl -s $URL/; echo; done
```

With one instance, every response has the same instance ID. Raise the floor temporarily to see spreading:

```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name "$ASG" --desired-capacity 2
# wait ~2 minutes, then:
for i in $(seq 1 10); do curl -s $URL/ | grep -o '"az": "[^"]*"'; done
```

You'll see responses alternating between two instances in two AZs. Check the target group view:

```bash
TG_ARN=$(aws elbv2 describe-target-groups --query "TargetGroups[?contains(TargetGroupName, 'Web')].TargetGroupArn | [0]" --output text)
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].{id:Target.Id,state:TargetHealth.State}' --output table
```

(If the query matches nothing, find the target group's ARN in **EC2 → Target groups** in the console.) Set desired back to 1; the target tracking policy will also scale in on its own later.

```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name "$ASG" --desired-capacity 1
```

### Step 6: Generate load and watch scale-out

Use a load generator such as [`hey`](https://github.com/rakyll/hey) (`brew install hey`, or `go install github.com/rakyll/hey@latest`). Run it for 8 minutes with 20 concurrent clients against the CPU-burning endpoint:

```bash
hey -z 8m -c 20 $URL/work
```

No `hey`? A plain shell loop works too:

```bash
seq 1 200000 | xargs -P 20 -I{} curl -s -o /dev/null $URL/work
```

In another terminal, watch what the ASG decides:

```bash
watch -n 20 "aws autoscaling describe-scaling-activities --auto-scaling-group-name $ASG \
  --max-items 5 --query 'Activities[].[StartTime,StatusCode,Description]' --output table"
```

Within a few minutes, average CPU climbs past 40 %, the managed `AlarmHigh` alarm (visible under **CloudWatch → Alarms**, named `TargetTracking-...`) goes to `ALARM`, and you'll see activities like *"Launching a new EC2 instance … changing the desired capacity from 1 to 3"*. Run the `curl` loop again during load: responses now come from several instances. After the load stops, the scale-in alarm needs about 15 minutes of low CPU, then instances are removed one at a time.

### Step 7: Break an instance and watch self-healing

```bash
curl -s $URL/break    # one instance now fails /health
```

Watch `describe-target-health`: within ~20 s (2 failures × 10 s) that instance becomes `unhealthy` and stops receiving traffic. Because the ASG uses ELB health checks, a scaling activity soon appears: *"an instance was taken out of service in response to an ELB system health check failure"*, followed by a replacement launch. The site keeps serving throughout (if more than one instance is running).

### Step 8: Clean up

```bash
npx cdk destroy
```

This deletes the ALB, ASG (terminating instances), launch template, security groups and VPC. Confirm in the EC2 console that no instances or load balancers remain, and that the `TargetTracking-...` alarms are gone from CloudWatch.

## Production practice

### Design checklist

- **Min ≥ 2, across ≥ 2 AZs** (3 is better) for anything customer-facing. A single instance, however large, is a single point of failure.
- **Statically stable headroom**: size min so that losing one AZ doesn't overload the rest before scaling catches up.
- **Max as a safety limit**: set it to what your budget and your *downstream* systems (database connections, third-party API rate limits) can tolerate. A runaway scale-out of 200 instances each opening 50 database connections will take down the database.
- **Scale on the metric that follows users**: request count per target or queue backlog per instance is often better than CPU; CPU is a fine default for CPU-bound apps.
- **Measure and set default instance warmup**; enable detailed monitoring for 1-minute metrics.
- **Fast boot**: bake AMIs; keep user data minimal; consider warm pools if boot takes minutes.
- **ELB health check type on the ASG**, with a shallow `/health` endpoint and a grace period slightly longer than boot.
- **Short deregistration delay** matched to your request durations, and graceful shutdown in the app (handle SIGTERM, finish in-flight work; use a termination lifecycle hook for long jobs).
- **HTTPS everywhere** with ACM certificates, modern TLS policy, HTTP→HTTPS redirect; WAF on the ALB.
- **Private subnets for instances**; only the load balancer is internet-facing; instance security group accepts traffic only from the load balancer's security group.
- **Load-test** scaling before launch days. Measure how long from spike to new capacity serving traffic; if it's longer than your users can tolerate, add scheduled or predictive scaling.

### Observability for scaling

Watch these, and alarm on the first few ([observability](16-observability.md)):

| Metric | Namespace | Why |
|---|---|---|
| `HTTPCode_Target_5XX_Count`, `HTTPCode_ELB_5XX_Count` | `AWS/ApplicationELB` | App errors vs balancer errors |
| `TargetResponseTime` (p90/p99) | `AWS/ApplicationELB` | User-facing latency |
| `UnHealthyHostCount`, `HealthyHostCount` | `AWS/ApplicationELB` | Fleet health per target group and AZ |
| `RequestCountPerTarget` | `AWS/ApplicationELB` | Load per instance |
| `RejectedConnectionCount` | `AWS/ApplicationELB` | ALB hit its connection limits |
| `GroupDesiredCapacity`, `GroupInServiceInstances` | `AWS/AutoScaling` (enable group metrics) | Is the group at max? Stuck launching? |
| `CPUUtilization` | `AWS/EC2` | The usual scaling signal |

An alarm on "desired capacity = max for 15 minutes" is a good early warning that you need a higher max or a bigger instance size. Also subscribe to ASG launch failures (EventBridge `EC2 Instance Launch Unsuccessful`): insufficient capacity for one instance type in one AZ happens, and a mixed instances policy is the cure.

### Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Storing sessions or uploads on the instance | Users logged out, files lost on scale-in | Move state to DynamoDB/ElastiCache/S3 |
| Hard-coding desired capacity in IaC | Every deploy undoes scaling | Leave it unset |
| Only EC2 health checks on the ASG | Crashed app instances stay forever, out of rotation | Add ELB health check type |
| Deep health check on shared dependency | One DB blip → whole fleet unhealthy/replaced | Shallow LB health checks |
| No warmup, 5-minute metrics | Slow, oscillating scaling | Default instance warmup, detailed monitoring |
| Deregistration delay left at 300 s | Slow deployments and scale-in | Set to longest normal request + margin |
| Scaling the web tier without the DB | Database connection exhaustion | Cap max; use RDS Proxy; scale reads with replicas |
| App keep-alive timeout shorter than ALB idle timeout | Random 502 errors | App keep-alive > ALB idle timeout |
| Using a resolved ALB IP in configs | Breaks when ALB IPs change | Always use the DNS name / alias record |
| Single instance type for Spot | Interruptions take out capacity | Diversify types, capacity-optimized allocation |
| One ALB per microservice | Paying ~$16+/month each | Share an ALB with host/path rules |

## How this connects to the rest of AWS

- **[Observability](16-observability.md)**: CloudWatch metrics and alarms are the sensors for scaling; step scaling is "alarm → action".
- **[EC2](05-compute-ec2.md)**: instance types, AMIs, user data, Spot; ASGs manage these.
- **[Containers](06-containers.md)**: ECS services scale task counts with Application Auto Scaling and register tasks (IP targets) with ALB target groups; ECS capacity providers manage the underlying ASG.
- **[Serverless](07-serverless-and-microservices.md)**: Lambda scales per request with no ASG; API Gateway is the load balancer equivalent for many serverless APIs.
- **[VPC](04-networking-vpc.md)**: subnets per AZ, security groups between ALB and targets, Route 53 basics.
- **[Databases](09-relational-databases-rds.md) / [DynamoDB](10-nosql-dynamodb.md) / [distributed data](11-distributed-data.md)**: where state goes, how reads and writes scale.
- **[Caching and CDN](12-caching-and-cdn.md)**: CloudFront in front of the ALB removes much of the load before it reaches your fleet.
- **[Messaging](13-messaging-and-events.md)**: queues decouple producers from consumers; worker ASGs scale on backlog per instance. ELB and SQS are the two workhorses of decoupling: ELB for synchronous requests, SQS for asynchronous work.
- **[Resilience patterns](14-resilience-patterns.md)**: timeouts, retries and circuit breakers work hand in hand with health checks.
- **[Security](18-security-in-depth.md)**: TLS on the ALB, WAF and Shield in front of it.

## References

- [What is Amazon EC2 Auto Scaling?](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Launch templates for Auto Scaling groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html)
- [Target tracking scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [Step and simple scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)
- [Scheduled scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html)
- [Predictive scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html)
- [Health checks for instances in an Auto Scaling group](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-health-checks.html)
- [Set the default instance warmup](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-default-instance-warmup.html)
- [Lifecycle hooks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html)
- [Warm pools](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)
- [What is Application Auto Scaling?](https://docs.aws.amazon.com/autoscaling/application/userguide/what-is-application-auto-scaling.html)
- [What is Elastic Load Balancing?](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html), [target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html), [health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Network Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Gateway Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)
- [Cross-zone load balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html#cross-zone-load-balancing)
- [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Route 53 routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Route 53 health checks and DNS failover](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
- [Aurora Replica auto scaling](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Integrating.AutoScaling.html)
- [DynamoDB auto scaling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AutoScaling.html)
- [AWS CDK `aws-autoscaling` module](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_autoscaling-readme.html) and [`aws-elasticloadbalancingv2` module](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_elasticloadbalancingv2-readme.html)
- AWS Builders' Library: [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/) and [Implementing health checks](https://aws.amazon.com/builders-library/implementing-health-checks/)
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 1 (scalability, describing load and performance) and Chapters 5–6 (replication and partitioning, for scaling the data tier)
- Chris Richardson, *Microservices Patterns*, Chapter 3 (service discovery and load balancing)
