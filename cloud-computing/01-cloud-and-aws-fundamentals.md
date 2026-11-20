# Cloud Computing and AWS Fundamentals: What the Cloud Is and How to Start Using AWS Safely

This post is for developers who have written software but never used a cloud provider. It's the first post in a series that goes from zero to specialist on AWS, so it lays the groundwork everything else builds on. We start with what "the cloud" actually is underneath: shared pools of machines, virtualization, and the service models. Then we cover how AWS is laid out around the world, who is responsible for securing what, and how the bill is calculated. Finally we see how every tool, from the web console to Python code, talks to AWS through the same API. By the end you'll have an AWS account set up the way professionals do it: root user locked down, a budget alert on, and an admin identity with temporary credentials. You'll also have made your first API calls from both the CLI and boto3, and be able to read an ARN.

## TL;DR

- **The cloud is someone else's data centres, rented by the second through an API.** Each service (compute, storage, databases) is a distributed system: a huge pool of machines plus software that carves out a slice on demand and meters it. Virtualization is what makes that sharing safe. You stop guessing capacity, stop buying hardware, and can go global in minutes.
- **Service models trade control for convenience.** IaaS (EC2) gives you VMs and networks, PaaS (Elastic Beanstalk, RDS) runs the OS and runtime for you, and SaaS is a finished app. Serverless (Lambda, S3, DynamoDB) is the far end of the same scale. The less you manage, the less you can tune.
- **AWS is built from Regions, Availability Zones and edge locations.** A Region is an independent geographic area, an AZ is an isolated group of data centres inside it, and edge locations serve content and DNS close to users. Every service is **global** (IAM), **regional** (S3, Lambda) or **zonal** (EC2, EBS), and zonal resources survive an AZ failure only if you put copies in several AZs.
- **Security is shared.** AWS secures *the cloud*: the hardware, the facilities and the service software. You secure what you put *in* it: identities, permissions, data, network rules and, on VMs, the operating system. Most cloud breaches are on the customer's side of that line.
- **You pay for what you use.** Bills combine compute time, provisioned capacity, storage per GB-month, requests, and data transfer, which is free *in* and charged *out* and between AZs. Things billed per hour (NAT gateways, load balancers, idle databases) cause the classic surprise bills. On a paid plan the free tier is a discount, not a spending cap.
- **Secure the account on day one.** Put MFA on the root user, then lock it away. Create a zero-spend budget alert. Work through an admin identity in **IAM Identity Center**, which issues temporary credentials, rather than through root or long-lived access keys.
- **Everything is an API call.** The console, the CLI, boto3 and IaC tools all send the same signed HTTPS requests. Look around in the console, but make changes in code so they're reviewable and repeatable. In boto3, prefer **clients**: the older resource interface is feature-frozen.
- **ARNs name everything**, in the form `arn:partition:service:region:account-id:resource`. You'll read them in error messages and write them in every permission policy.

## The problem: running software means owning hardware

When you run an application on your laptop, it quietly consumes **hardware resources**: CPU time and memory to execute, a disk or SSD to keep files, and a network card to talk to the outside world. It often uses **software resources** too, such as a database server you installed locally.

Now imagine your application has real users. Throughout this series we'll follow **Crumb & Co.**, a bakery that takes custom cake orders online: customers upload a photo of the cake they want and the bakers see a list of requests. Suppose Crumb & Co. runs its site the traditional way, on a server in the back office:

- **Capacity planning is guesswork.** Buy a small server and the site falls over the week before Christmas. Buy a big one and it sits 95% idle the other 50 weeks.
- **Hardware fails.** A dead disk on Sunday means the site is down until someone drives to a shop on Monday. Backups are only as good as the last time someone remembered to take one.
- **Undifferentiated heavy lifting.** Someone has to patch the operating system, renew certificates, replace fans, pay for the power and the internet line. None of that makes cakes better.
- **Scaling up takes weeks.** Ordering, shipping and installing a new machine takes far longer than a viral social media post takes to bring a traffic spike.
- **Going global is impossible.** If a customer in Singapore wants a cake from the new Singapore shop, the photo still travels to a closet in the bakery's home town.

Large companies have the same problems, multiplied: whole teams exist to forecast hardware needs, negotiate data-centre leases and rack servers. Cloud computing turns all of that into an API call.

## What the cloud actually is

### The cloud as a giant, shared computer

A useful mental model: **think of the cloud as one enormous laptop that many customers share.** Like your laptop it has components that provide compute (CPU and memory), storage, networking and databases. In the cloud those components are called **services**, and your application asks them for resources over the network.

The important difference is what each "component" is underneath. **Every cloud service is itself a distributed system**:

- A **compute service** is a huge pool of physical machines with a central management system. When your application asks for "a machine with 2 CPUs and 4 GB of memory", the management system finds a physical host with spare capacity, carves out a virtual machine on it, and hands it to you.
- A **storage service** is a pool of machines with many disks or SSDs, plus software that decides where each piece of your data lives, keeps several copies, and finds it again when you ask.
- A **database service** is a fleet of database servers that the provider installs, patches, backs up and fails over for you.

This leads to a distinction you'll see constantly in AWS documentation:

- The **control plane** is the set of APIs that *create, configure and delete* resources ("create a bucket", "launch an instance", "change this setting"). It's the "management system" above.
- The **data plane** is what *uses* those resources at runtime ("read this object", "send a packet to that instance", "query this table").

AWS deliberately designs data planes to keep working even if the control plane is having a bad day: a running server keeps serving traffic even if you can't launch new ones for a while. That's worth remembering when you design your own recovery plans: depending on the control plane during an outage (for example "we'll just launch new servers in another zone") is riskier than having capacity already running.

### The formal definition

The US National Institute of Standards and Technology (NIST) published the definition most of the industry still uses. Cloud computing has five essential characteristics:

| Characteristic | What it means | AWS example |
|---|---|---|
| **On-demand self-service** | You get resources without talking to a human | Launch a virtual machine with one API call |
| **Broad network access** | Everything is reachable over standard network protocols | HTTPS APIs, the web console |
| **Resource pooling** | The provider serves many customers from shared hardware (**multi-tenancy**) | Your VM may share a physical host with VMs from other companies, isolated by the hypervisor |
| **Rapid elasticity** | Capacity can grow and shrink quickly, often automatically | Auto Scaling adds servers when traffic rises |
| **Measured service** | Usage is metered and billed | Per-second billing for many VM types, per-request billing for Lambda |

If a "cloud" offering lacks these, for example you must file a ticket and wait a week for a server, it's really just hosted hardware.

### Consumer cloud vs. developer cloud

When people say "the cloud" in everyday life they usually mean products like Google Drive, Dropbox or iCloud. Those are **end-user applications**. This series is about the layer underneath: the building blocks (virtual machines, object storage, managed databases, queues) that engineers use to build applications like Google Drive. End users never touch these services directly; cloud application developers do. Our goal is to be able to build and deploy applications on these building blocks **programmatically**, with code rather than clicks.

The word is used both ways, which is confusing. Dropbox, for example, is a **SaaS** product that consumers think of as "cloud storage". Historically Dropbox stored its files on Amazon S3 and later moved most storage to its own infrastructure, while still using AWS for some workloads. In this series, "the cloud" always means the **infrastructure provider** (AWS, Google Cloud, Microsoft Azure), and "cloud application" means something like Dropbox built on top of it.

### Virtualization: the trick that makes sharing possible

Resource pooling only works if many customers can share one physical machine without seeing or disturbing each other. The technology that makes this possible is **virtualization**.

A **virtual machine (VM)** is a software-defined computer: it has virtual CPUs, virtual memory, virtual disks and virtual network cards, and it boots a normal operating system that believes it owns real hardware. A layer of software called the **hypervisor** sits between the VMs and the physical machine and:

- slices the physical CPUs and memory between VMs,
- intercepts or hardware-assists privileged operations so one VM can't touch another's memory,
- presents virtual devices (disks, network cards) that are backed by real ones, which may be on a different machine entirely.

```
  ┌──────────── one physical server ("host") ─────────────┐
  │  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
  │  │  VM A    │  │  VM B    │  │  VM C    │  ← guests:  │
  │  │ Linux    │  │ Windows  │  │ Linux    │    different│
  │  │ Crumb&Co │  │ a bank   │  │ a game   │    customers│
  │  └──────────┘  └──────────┘  └──────────┘             │
  │  ─────────────── hypervisor ──────────────────        │
  │  ─────── physical CPUs, RAM, NICs, SSDs ───────       │
  └────────────────────────────────────────────────────────┘
```

AWS's current hypervisor platform is the **AWS Nitro System**: a lightweight hypervisor plus dedicated hardware cards that take over networking, storage and security functions, so almost all of the host's CPU and memory go to customers. You'll meet it properly in [Compute: EC2](05-compute-ec2.md). **Containers** are a lighter-weight form of isolation where applications share one operating system kernel; they get their own post in [Containers](06-containers.md).

For now the key insight is: **because machines are virtual, they are just data.** They can be created from a template in seconds, moved between hosts, snapshotted and destroyed. That's what turns hardware into an API.

## Service models: IaaS, PaaS, SaaS (and serverless)

Cloud services differ in how much of the stack the provider manages for you. The classic three models:

- **Infrastructure as a Service (IaaS)**: the provider gives you raw building blocks (virtual machines, virtual networks, block storage). You install and manage the operating system, runtime, application and data. Example: **Amazon EC2**.
- **Platform as a Service (PaaS)**: the provider also runs the operating system and runtime. You hand over your application code and configuration. Examples: **AWS Elastic Beanstalk**, Heroku, Google App Engine. Managed databases like **Amazon RDS** are often called PaaS too: you get a database, not a server.
- **Software as a Service (SaaS)**: the provider runs a complete application; you just use it. Examples: Gmail, Salesforce, Slack. Crumb & Co. using Shopify for its online shop would be SaaS.

**Serverless** is a newer label for services where you never think about servers or capacity at all and you pay per request or per unit of work: **AWS Lambda** (run a function per event), **Amazon S3** (store objects without provisioning disks), **Amazon DynamoDB** in on-demand mode. Function-as-a-Service (FaaS) is the compute flavour of serverless.

| Layer | On-premises | IaaS (EC2) | PaaS (Elastic Beanstalk, RDS) | Serverless (Lambda) | SaaS |
|---|---|---|---|---|---|
| Application code | You | You | You | You | Provider |
| Data | You | You | You | You | You (the content) |
| Runtime (Python, JVM) | You | You | Provider | Provider | Provider |
| Operating system | You | You | Provider | Provider | Provider |
| Capacity / scaling | You | You (with tools) | Mostly provider | Provider | Provider |
| Virtualization | You | Provider | Provider | Provider | Provider |
| Physical servers, network, building | You | Provider | Provider | Provider | Provider |

> **Q&A — IaaS, PaaS or SaaS: which should a team pick?**
>
> Pick the **highest level that still meets your requirements**, because every layer you manage yourself is work that doesn't make your product better. Drop down a level only for a concrete reason: you need an OS-level agent, a custom kernel module, GPU drivers, a database engine version the managed service doesn't offer, or the managed service's pricing doesn't fit your traffic pattern. Most real systems mix all three: Crumb & Co. might use SaaS for email, serverless functions for order processing, a managed database for orders, and one EC2 instance for a legacy image-processing tool.

Cloud providers also differ in **deployment model**: **public cloud** (AWS, Azure, Google Cloud, shared by many customers), **private cloud** (cloud-style self-service on hardware a single organisation owns), **hybrid cloud** (a mix, often an on-premises data centre connected to a public cloud), and **multi-cloud** (using more than one public provider). This series is about public cloud on AWS; [GCP and multi-cloud](20-gcp-and-multi-cloud.md) covers the last one.

## Why companies use the cloud (and when they don't)

AWS's own pitch lists six advantages. They're marketing, but they're also the genuine reasons engineering leaders sign the contract:

1. **Trade capital expense for variable expense.** No up-front hardware purchase (CapEx); you pay monthly for what you use (OpEx).
2. **Benefit from massive economies of scale.** AWS buys hardware and power at a scale no single company can.
3. **Stop guessing capacity.** Scale up for the Christmas rush and back down in January.
4. **Increase speed and agility.** A new database takes minutes, not a procurement cycle, so teams can experiment cheaply.
5. **Stop spending money running data centres.** Spend engineering time on the product.
6. **Go global in minutes.** Deploy the same application in Europe, Asia and North America.

Real-world examples make these concrete. **Netflix** moved its streaming platform onto AWS after a 2008 database corruption in its own data centre stopped DVD shipments for days; it now runs on many thousands of instances across multiple Regions, scaling up every evening when people watch and down at night. A **tax-preparation company** sees almost all of its traffic in a few weeks each year; owning hardware for April means wasting it for eleven months. A **start-up** can launch with a monthly bill of a few dollars and grow without re-architecting its hardware.

The cloud isn't automatically cheaper, though. Honest reasons teams sometimes stay on-premises or move back:

- **Large, steady, predictable workloads** can be cheaper on owned hardware once you have the people to run it.
- **Data transfer out** of the cloud (called **egress**) is billed and adds up fast for bandwidth-heavy businesses such as video hosting.
- **Lock-in**: the more managed services you use, the harder it is to leave. That's a trade-off, not a reason to avoid managed services; you're buying speed with portability.
- **Regulation or latency** requirements may demand hardware in a specific building.

> **Q&A — Is the cloud cheaper than running my own servers?**
>
> It depends on utilisation and on what you count. Comparing a cloud VM's hourly price to a server's purchase price ignores power, cooling, space, networking, spare parts, staff time and the cost of idle capacity. For **spiky or uncertain** workloads the cloud almost always wins. For **large, flat** workloads, owned or co-located hardware can win on raw cost, at the price of slower change. Most companies find the biggest saving isn't hardware at all: it's the engineering time they no longer spend on undifferentiated work.

### The major providers

The three largest public clouds are **Amazon Web Services (AWS)**, launched in 2006; **Microsoft Azure**; and **Google Cloud Platform (GCP)**. Each offers a few hundred services. AWS groups its catalogue into categories such as compute, storage, databases, networking, analytics, machine learning, security and management tools; you can browse them in the [AWS overview whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html). Nobody uses all of them. A working AWS engineer knows **15–25 core services** deeply and can look the rest up, and that's what this series covers. For each service we'll also cover the computer-science background: file systems before object storage, the relational model before managed databases, queueing theory before message queues.

## AWS global infrastructure

When you create something in AWS you nearly always have to say *where*. Understanding the physical layout is what lets you reason about latency, failure and cost.

### Regions

A **Region** is a separate geographic area where AWS operates a cluster of data centres, for example Northern Virginia, Ireland, Tokyo or São Paulo. Each Region has a code you'll type constantly:

| Region code | Location |
|---|---|
| `us-east-1` | US East (N. Virginia) |
| `us-west-2` | US West (Oregon) |
| `eu-west-1` | Europe (Ireland) |
| `eu-central-1` | Europe (Frankfurt) |
| `ap-southeast-1` | Asia Pacific (Singapore) |
| `ap-northeast-1` | Asia Pacific (Tokyo) |

At the time of writing AWS operates more than 30 Regions, with more announced; the [global infrastructure page](https://aws.amazon.com/about-aws/global-infrastructure/) has the current list.

Regions are **isolated from each other by design.** Each has its own independent copy of most services' control and data planes, so a failure in one Region doesn't cascade into another. The consequence: **resources live in a Region, and data doesn't leave it unless you move it.** A bucket created in `eu-west-1` stores its data in Ireland. That's what lets companies meet data-residency laws such as the GDPR's restrictions on transfers.

Some Regions are **opt-in**: newer Regions launched since 2019 (for example `ap-east-1`, Hong Kong, or `me-south-1`, Bahrain) are disabled by default and must be enabled in your account settings before you can use them. Separate **partitions** exist for China (`aws-cn`, operated by local partners) and the US government (`aws-us-gov`, called GovCloud); they have separate accounts and separate credentials.

How to choose a Region, in rough priority order:

1. **Compliance and data residency.** If the law says data stays in Germany, the decision is made.
2. **Latency to your users.** Light in fibre takes about 5 ms per 1,000 km one way; a request from Sydney to Virginia and back takes roughly 200 ms before your code even runs.
3. **Service and feature availability.** New services and instance types usually launch in a few big Regions first. Check the [Regional services list](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/).
4. **Price.** Prices differ by Region; `us-east-1`, `us-east-2` and `us-west-2` are typically among the cheapest, São Paulo and some Asia-Pacific Regions among the most expensive.

> **Q&A — Why does every tutorial use `us-east-1`, and is it special?**
>
> `us-east-1` is AWS's oldest and largest Region, it gets new features first, and it's among the cheapest, so tutorials default to it. It is special in a few ways: the control planes of some **global services** are hosted there, so certain things must be created there. For example, TLS certificates used by CloudFront must be requested in `us-east-1`, and billing metrics for alarms only exist there. Its size also means a `us-east-1` incident makes headlines. For production, don't pick it by habit: pick the Region closest to your users that meets your requirements, and design for that Region (or several) failing. In this series we use `us-east-1` so commands work as written.

### Availability Zones

Each Region contains several **Availability Zones (AZs)**. An AZ is **one or more discrete data centres** with redundant power, networking and cooling, physically separated from the other AZs in the Region: far enough apart that a fire, flood or local power cut is unlikely to hit two of them, close enough (AWS says within about 100 km) that the network latency between them is low, typically single-digit milliseconds. AZs in a Region are linked by high-bandwidth, low-latency, redundant fibre.

AZ names are the Region code plus a letter: `us-east-1a`, `us-east-1b`, and so on. AWS designs new Regions with **at least three AZs**; most have three to six.

```mermaid
flowchart TB
  subgraph R["Region us-east-1 (N. Virginia)"]
    direction LR
    subgraph A["AZ use1-az1"]
      A1[data centre]
      A2[data centre]
    end
    subgraph B["AZ use1-az2"]
      B1[data centre]
    end
    subgraph C["AZ use1-az4"]
      C1[data centre]
      C2[data centre]
    end
    A <-->|low-latency private fibre| B
    B <--> C
    A <--> C
  end
  E1([Edge location: New York]) --- R
  E2([Edge location: Miami]) --- R
```

A subtle detail that matters once you work with several accounts: **AZ names are shuffled per account.** Your `us-east-1a` may be a different physical zone from another account's `us-east-1a`; AWS does this so customers don't all pile into "a". The stable identifier is the **AZ ID**, such as `use1-az1`. If two teams in different accounts need to be in the same physical zone (for example to avoid cross-AZ data charges), compare AZ IDs, not names:

```bash
aws ec2 describe-availability-zones --region us-east-1 \
  --query "AvailabilityZones[].[ZoneName,ZoneId]" --output table
```

**Why AZs matter: they're your unit of failure.** AWS's reliability advice boils down to "run in at least two AZs, preferably three". A web application with servers in two AZs behind a load balancer survives an entire data-centre outage. Many managed services do this for you: S3 stores data across at least three AZs (except the single-AZ storage classes), DynamoDB replicates each table across three AZs, and RDS Multi-AZ keeps a standby database in a second AZ.

> **Q&A — Region or Availability Zone: what's the difference, and which one fails?**
>
> A **Region** is a geographic area (e.g. Ireland). An **Availability Zone** is an isolated set of data centres *inside* a Region. AZ-level problems (a power failure, a network issue in one building) happen occasionally, and you should design every production system to survive one. Region-wide problems are rare but have happened, usually from a software or control-plane issue rather than a physical one. Surviving a Region failure means running in two Regions, which is much more expensive and complex (data replication, DNS failover), so you do it only when the business case justifies it.
>
> | | Region | Availability Zone |
> |---|---|---|
> | What it is | Geographic area | Isolated data centre(s) within a Region |
> | Example | `eu-west-1` | `eu-west-1b` (ID `euw1-az2`) |
> | Typical distance apart | Hundreds to thousands of km | Kilometres to tens of km |
> | Latency between them | Tens to hundreds of ms | ~1–2 ms |
> | Design for its failure? | Only if the business requires it | Always |

### Edge locations and other infrastructure

**Edge locations** (also called **points of presence**, PoPs) are smaller sites in many more cities than Regions; at the time of writing there are several hundred. They don't run your general workloads. They host:

- **Amazon CloudFront**, AWS's **content delivery network (CDN)**, which caches content close to users. A customer in Lyon gets Crumb & Co.'s cake gallery images from a Paris edge location instead of from Virginia. See [Caching and CDN](12-caching-and-cdn.md).
- **Amazon Route 53**, AWS's DNS service, answering DNS queries from the nearest edge.
- **AWS Global Accelerator** and **AWS Shield** (DDoS protection), which accept traffic at the edge and carry it over AWS's private backbone.

Other infrastructure types you'll hear about:

| Type | What it is | When it's used |
|---|---|---|
| **Local Zones** | Small extensions of a Region placed in a large city (e.g. Los Angeles) | Single-digit-ms latency for video editing, gaming, real-time apps |
| **Wavelength Zones** | AWS infrastructure inside telecom providers' 5G networks | Ultra-low-latency mobile apps |
| **AWS Outposts** | AWS-managed racks installed in *your* data centre | Data that must stay on-premises but should use AWS APIs |

### Global, regional and zonal services

Because of this layout, every AWS service has a **scope**:

| Scope | Meaning | Examples |
|---|---|---|
| **Global** | One instance for the whole account; not tied to a Region | IAM, Route 53, CloudFront, AWS Organizations |
| **Regional** | Exists in one Region, usually spread across its AZs automatically | S3 buckets, DynamoDB tables, Lambda functions, SQS queues, VPCs |
| **Zonal** | Lives in one AZ; you must place copies in several AZs yourself | EC2 instances, EBS volumes, subnets |

Two common surprises: S3 is regional (your data lives in one Region), yet **bucket names are globally unique** across all AWS accounts. And IAM is global, so a user you create can be used in every Region; that's why the IAM console doesn't show a Region selector.

## The shared responsibility model

Security on AWS is split between AWS and you, and confusing the two is behind many real breaches. AWS states it as:

- **AWS is responsible for security *of* the cloud**: the physical data centres, hardware, the global network, the hypervisor, and the software that runs managed services.
- **You are responsible for security *in* the cloud**: what you configure and put there.

Where exactly the line falls depends on the service model:

| Responsibility | EC2 (IaaS) | RDS (managed DB) | Lambda / S3 (serverless) |
|---|---|---|---|
| Physical security, hardware, network | AWS | AWS | AWS |
| Hypervisor / host OS | AWS | AWS | AWS |
| Guest operating system patching | **You** | AWS | AWS |
| Database engine / runtime patching | **You** | AWS (you pick the maintenance window and version) | AWS |
| Network rules (security groups, firewalls) | **You** | **You** | **You** (where applicable) |
| Identity and permissions (IAM) | **You** | **You** | **You** |
| Encryption choices, key management | **You** | **You** | **You** |
| Your data and who can read it | **You** | **You** | **You** |
| Application code and its vulnerabilities | **You** | **You** | **You** |

Notice the bottom rows never move. **No matter how managed the service, you own your identities, permissions and data.** The classic cloud breach isn't someone breaking into an AWS data centre; it's a storage bucket a customer made public, or an access key a developer committed to a public Git repository. AWS gives you the tools (Block Public Access, IAM Access Analyzer, GuardDuty) but you have to use them. [IAM](02-iam.md) and [Security in depth](18-security-in-depth.md) cover them.

So why do companies still get breached on AWS? Because almost all incidents are on the customer's side of the line: overly broad permissions, leaked long-lived credentials, public storage buckets, unpatched software on VMs, or open network ports. Gartner famously predicted that through 2025, 99% of cloud security failures would be the customer's fault. AWS's infrastructure being secure means your **configuration** is now the attack surface. That's why the first IAM lesson is least privilege, and why safe account setup (next section) matters even for a hobby account.

## How AWS charges you

### The pricing model

AWS pricing is **pay-as-you-go**: no up-front commitment (unless you choose one for a discount), and you're billed monthly for what you used. Almost every service bills along some combination of a few dimensions:

| Dimension | Unit | Example |
|---|---|---|
| **Compute time** | Per second or hour of a running VM; per GB-second of Lambda | An EC2 instance running 24/7 for a month is ~730 instance-hours |
| **Provisioned capacity** | Per hour of something reserved, used or not | A database instance, a NAT gateway, a load balancer |
| **Storage** | Per GB-month | S3 Standard is a couple of US cents per GB-month in `us-east-1` at the time of writing |
| **Requests / operations** | Per million or per thousand | S3 `PUT` and `GET` requests, Lambda invocations, DynamoDB reads |
| **Data transfer** | Per GB | Free **into** AWS; charged **out** to the internet, between Regions, and (usually) between AZs |

Data transfer is the one beginners forget. At the time of writing, transfer **into** AWS from the internet is free; transfer **out** to the internet costs roughly $0.09 per GB for the first tiers in US Regions, with the first 100 GB per month free across your account; transfer **between AZs** in the same Region is typically $0.01 per GB in each direction. A design that ships a lot of data between AZs or out to users can cost more in transfer than in compute. Always check the service's pricing page, which lists the exact dimensions.

Ways to pay less, which later posts cover in context:

- **Savings Plans and Reserved Instances**: commit to a consistent amount of compute for 1 or 3 years in exchange for a large discount (often 30–70%). See [EC2](05-compute-ec2.md).
- **Spot Instances**: use spare EC2 capacity at a steep discount, accepting that AWS can reclaim it with a two-minute warning.
- **Right-sizing and turning things off**: the cheapest resource is the one you deleted.
- **Picking the right storage class or capacity mode** for S3 and DynamoDB.

Tools to understand cost: the **[AWS Pricing Calculator](https://calculator.aws/)** to estimate before you build, **AWS Cost Explorer** to analyse your bill after the fact, **cost allocation tags** to attribute spend to teams or features, **AWS Budgets** to alert on spend, and **Cost Anomaly Detection** to flag unusual spikes automatically.

### The free tier

AWS offers a **free tier** so you can learn without paying. Its shape changed on **15 July 2025**:

- **Accounts created on or after that date** get up to **$200 in credits** at the time of writing ($100 at sign-up and up to $100 more for completing introductory activities) and choose between a **free plan** and a **paid plan**. On the free plan you can't be charged; the plan ends after six months or when the credits run out, after which you must upgrade to a paid plan to keep using the account. The paid plan lets you use every service and spends the credits first, then bills you normally.
- **Accounts created before that date** keep the older model: many services free up to a monthly limit for 12 months after sign-up.
- **Always-free offers** continue for everyone, for example (at the time of writing) 1 million AWS Lambda requests per month and 25 GB of DynamoDB storage.

The details change, so read the current [AWS Free Tier page](https://aws.amazon.com/free/) before relying on it. The labs in this series are designed to cost nothing or a few cents, and every one ends with a **clean-up** step.

> **Q&A — Will the free tier stop me from getting a bill?**
>
> Only on the **free plan** for new accounts, which blocks charges by design. On a paid plan, or on an older account, the free tier is a *discount*, not a *limit*: if you exceed it, or use a service that isn't covered, you're billed. The classic surprise bills come from things that charge per hour whether used or not: a NAT gateway, a load balancer, an idle database, or a GPU instance someone forgot. That's why the next section sets up budgets and alerts before anything else.

## Setting up an AWS account safely

An **AWS account** is the basic container for everything you do in AWS. It's simultaneously:

- a **resource container**: every bucket, function and database belongs to exactly one account;
- a **billing boundary**: one bill per account (or consolidated across an organisation);
- a **security boundary**: by default, nothing in one account can access anything in another.

Each account has a 12-digit **account ID** like `123456789012`, which you'll see inside resource names.

### The root user

When you sign up, AWS creates the **root user**: an identity signed in with the email address and password you used to sign up. **The root user can do anything in the account, and no policy can restrict it** (with the exception of organisation-level controls covered in [IAM](02-iam.md)). It can close the account, change the payment method, and delete every resource.

So the rule is: **secure the root user, then put it away.** Use it only for the handful of tasks that require it, such as changing the account's email or name, changing the support plan, closing the account, restoring access if all administrators lock themselves out, or setting up certain S3 protections. Everything else should be done with less-powerful identities.

Root-user checklist:

1. **Use a strong unique password** stored in a password manager.
2. **Enable multi-factor authentication (MFA).** A passkey or hardware security key (FIDO2) is best; an authenticator app is acceptable. AWS has been progressively making root MFA mandatory, but turn it on yourself immediately. You can register several MFA devices, so add a backup.
3. **Do not create access keys for the root user.** Long-lived programmatic keys with unlimited power are the single most dangerous credential in AWS. If any exist, delete them. The console warns you when you try to create one, and that warning is right.
4. **Use an email address that isn't a single person's inbox**, ideally a distribution list the company controls, so the account isn't lost when someone leaves.
5. **Set alternate contacts** (billing, operations, security) so AWS can reach the right people.

In organisations with many accounts, AWS Organizations can now **centrally manage root access** so that member accounts have no root password at all; [IAM](02-iam.md) covers organisations.

### Budgets and billing alarms

Set these up on day one, before you create anything:

- **AWS Budgets** lets you define a spending amount and get emailed when actual or forecast spend crosses thresholds. The console offers templates: a **zero-spend budget** (alerts as soon as you spend $0.01 beyond the free tier) and a **monthly cost budget** (e.g. alert at 85% and 100% of $10). Basic budgets without automated actions don't cost anything at the time of writing.
- **CloudWatch billing alarms** are the older mechanism: after enabling *Receive Billing Alerts* in the billing preferences, AWS publishes an `EstimatedCharges` metric in `us-east-1` that you can alarm on. Budgets is easier and more flexible; use it unless you already rely on CloudWatch alarms.
- **Cost Anomaly Detection** uses machine learning to flag spend that doesn't match your usual pattern. It's free and worth enabling.

A budget **alerts**; it doesn't stop spending by default. Budgets can be configured with **actions** (for example, apply a deny-everything policy when a threshold is hit), but for a learning account an email alert plus the habit of cleaning up is usually enough.

Also, by default only the root user can see billing information. If you want administrators to see the Billing console, activate **IAM user and role access to Billing information** in the account settings (as root, once).

### Day-to-day access: IAM Identity Center or an IAM user

You need an identity with administrator permissions for daily work that isn't the root user. There are two ways:

- **AWS IAM Identity Center** (formerly AWS Single Sign-On) is AWS's recommended way for **humans** to access AWS. You create users there (or connect an existing identity provider such as Google Workspace, Microsoft Entra ID or Okta), assign them **permission sets** (bundles of permissions) for specific accounts, and they sign in through a portal. Credentials are **temporary**: the CLI gets short-lived keys that expire automatically.
- An **IAM user** with an **administrator** policy, a password for the console and, if needed, an access key for the CLI. This is simpler and still common in tutorials and small accounts, but its access keys are **long-lived**: if they leak, they stay valid until someone deletes them.

> **Q&A — IAM Identity Center user or IAM user: which should I create?**
>
> For people, prefer **IAM Identity Center**. It gives temporary credentials, one login for many accounts, central MFA, and easy off-boarding (disable one user, lose access everywhere). Enabling it creates an **AWS Organization** for your account, which is free and which you'll want anyway once you have more than one account. **IAM users** remain appropriate for a handful of cases: a very small single account where setup speed matters, or a third-party tool that can only use static access keys (and even then, prefer a role if the tool supports it). The [IAM post](02-iam.md) explains the difference in depth; the lab below uses Identity Center.

## Talking to AWS: console, CLI, SDKs

### Everything is an API

Every action in AWS, from creating a bucket to reading one object, is an **HTTPS request to a service's API endpoint**, such as `https://s3.us-east-1.amazonaws.com` or `https://dynamodb.eu-west-1.amazonaws.com`. Every request is **signed** with your credentials using a scheme called **Signature Version 4 (SigV4)**: the client computes an HMAC over the request (method, path, headers, body hash, timestamp) using a key derived from your secret access key. AWS recomputes the signature to verify who you are and that the request wasn't tampered with; the secret key itself never travels over the network.

All the tools you'll use are just different front-ends for those same API calls:

```
 ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐
 │ Web console  │  │   AWS CLI    │  │ SDK (boto3,  │  │ IaC (CloudForm.,  │
 │ (browser)    │  │ (terminal)   │  │ Java, JS...) │  │ CDK, Terraform)   │
 └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬──────────┘
        └────────── signed HTTPS requests (SigV4) ─────────────┘
                                  │
                ┌─────────────────▼──────────────────┐
                │ AWS service API endpoints          │
                │ authenticate → authorize (IAM) →   │
                │ do the work → log to CloudTrail    │
                └────────────────────────────────────┘
```

That's why anything you can click, you can script, and why IAM permissions are named after API actions (`s3:ListBucket`, `dynamodb:PutItem`).

### The console: great for looking, risky for changing

The **AWS Management Console** is the website at `console.aws.amazon.com`. It's the best way to explore a new service, see what settings exist, look at graphs and debug. But using it to *change* production has two serious problems:

1. **No reviewable record of intent.** AWS CloudTrail does log the API calls the console makes, so you can find out *who* changed *what*. But there's no code review beforehand, no commit message saying *why*, and no easy way to see what the full configuration is supposed to be.
2. **It can't be replayed.** Repeating forty clicks exactly in a second account (staging) or a second Region is error-prone, as anyone who has tried knows.

So the common rule in professional teams: **the console is for reading; changes go through code**, whether CLI scripts, SDK programs or, best of all, Infrastructure as Code ([IaC post](08-infrastructure-as-code.md)). Many companies enforce this by giving engineers read-only console access in production.

> **Q&A — Console, CLI or SDK: when do I use which?**
>
> | Tool | Best for | Weakness |
> |---|---|---|
> | **Console** | Exploring, learning, viewing dashboards, one-off investigation | Not repeatable, not reviewable |
> | **CLI** | Quick tasks, shell scripts, automation in CI, checking what exists | Shell scripting gets messy for complex logic |
> | **SDK (boto3 etc.)** | Application code that calls AWS at runtime (upload a file, send a message), and complex automation | You write and maintain the error handling |
> | **IaC (CDK, CloudFormation, Terraform)** | Creating and changing *infrastructure* | Learning curve; not for runtime data operations |
>
> A rough rule: **infrastructure** (buckets, tables, roles) belongs in IaC; **data** (objects, items, messages) is handled by application code using an SDK; the CLI is the Swiss-army knife for everything in between.

### Credentials for the CLI and SDKs

The console authenticates you with a username and password (plus MFA). The CLI and SDKs can't type a password into a web page, so they use **access keys**:

- an **access key ID** (public part, e.g. `AKIAIOSFODNN7EXAMPLE`), which identifies the key;
- a **secret access key** (private part, e.g. `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`), used to sign requests;
- for **temporary** credentials, also a **session token**, and the key ID starts with `ASIA` instead of `AKIA`.

Temporary credentials (from IAM Identity Center or from assuming a role) expire after minutes to hours, so a leak has a short shelf life. Long-lived keys belong to IAM users and never expire on their own. The [IAM post](02-iam.md) covers both in depth.

The CLI and SDKs look for credentials in a fixed order, called the **credential provider chain**. Simplified, for boto3 and the CLI:

1. Credentials passed explicitly in code (avoid this).
2. **Environment variables**: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, and `AWS_PROFILE` to select a profile.
3. The **shared config and credentials files** in `~/.aws/` (the default profile, or the profile you name), including profiles that use IAM Identity Center or assume a role.
4. **Container credentials** (when running in ECS or EKS with a task or pod role).
5. **Instance metadata** (when running on an EC2 instance with an instance profile).

The first one found wins. This is powerful: **the same code runs on your laptop with your profile and in production with a role, without changing a line**, because the SDK finds different credentials in each place. It's also a common source of confusion: if an old `AWS_ACCESS_KEY_ID` is exported in your shell, it silently overrides your profile. When in doubt, ask AWS who you are:

```bash
aws sts get-caller-identity
```

```json
{
    "UserId": "AROAEXAMPLEID:alex",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/AWSReservedSSO_AdministratorAccess_abc123/alex"
}
```

This call needs no permissions and is the first thing to run when debugging "access denied".

### The AWS CLI in depth

The **AWS CLI v2** is a single `aws` command covering every service. Install it from the [official installer](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) (not from `pip`, which only offers the older v1).

The command shape is always:

```
aws <service> <operation> [--parameters ...] [--profile p] [--region r] [--output fmt] [--query expr]
```

Operations are the API action names in kebab-case: the S3 API action `ListObjectsV2` becomes `aws s3api list-objects-v2`.

**Configuration files.** `aws configure` (for access keys) and `aws configure sso` (for IAM Identity Center) write two files:

```ini
# ~/.aws/config  — settings and non-secret profile definitions
[default]
region = us-east-1
output = json

[profile crumb-admin]
sso_session = crumb
sso_account_id = 123456789012
sso_role_name = AdministratorAccess
region = us-east-1

[sso-session crumb]
sso_start_url = https://d-1234567890.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access
```

```ini
# ~/.aws/credentials  — secrets for long-lived keys only (keep it private!)
[default]
aws_access_key_id = AKIA...
aws_secret_access_key = ...
```

A **profile** is a named set of credentials and settings. Select one per command with `--profile crumb-admin`, or for the whole shell with `export AWS_PROFILE=crumb-admin`. Note the slightly odd syntax: in `config` the section is `[profile name]`, in `credentials` it's just `[name]`.

**Global options worth knowing:**

| Option | What it does |
|---|---|
| `--region us-east-1` | Overrides the profile's Region for this call |
| `--output json \| yaml \| text \| table` | Output format; `text` is easiest to use in shell scripts |
| `--query '...'` | A **JMESPath** expression that filters the output client-side |
| `--no-cli-pager` | Prints directly instead of opening a pager (or set `AWS_PAGER=""`) |
| `--dry-run` | Supported by EC2 operations: checks permissions without doing anything |
| `--debug` | Shows the raw HTTP requests, the credential source and much more |

The `--query` option is how you avoid piping JSON through other tools:

```bash
# Names of all buckets created in 2026
aws s3api list-buckets \
  --query "Buckets[?starts_with(CreationDate, '2026')].Name" --output text
```

**Pagination.** Many list APIs return results one page at a time (e.g. 1,000 S3 keys per page). The CLI follows the pages automatically unless you pass `--max-items` or `--no-paginate`. In SDK code you have to handle this yourself, as we'll see.

> **Q&A — `aws s3` or `aws s3api`?**
>
> S3 has two command sets. `aws s3` is a **high-level** set of file-system-like commands (`ls`, `cp`, `sync`, `mv`, `rm`, `mb`, `rb`) that does useful work for you: recursive copies, multipart uploads for large files, parallel transfers. `aws s3api` is a **one-to-one mapping of the S3 API** (`put-object`, `list-objects-v2`, `put-bucket-policy`...) and exposes every parameter. Use `aws s3` for moving files around; use `aws s3api` for configuration and anything the high-level commands don't cover. Most other services only have the API-style commands.

### Python and boto3

**boto3** is the AWS SDK for Python. (It's named after a river dolphin in the Amazon.) Install it with `pip install boto3`. Under the hood it uses a library called **botocore**, which loads JSON descriptions of every AWS API and generates the Python methods from them at runtime; that's why boto3 supports new APIs within days of their release.

boto3 offers **two interfaces**: clients and resources.

A **client** is a low-level interface that maps one-to-one to the service API. Every API operation is a method in snake_case, parameters are the API's parameters, and the response is a plain Python dictionary:

```python
import boto3

s3 = boto3.client("s3")
response = s3.list_objects_v2(Bucket="crumb-cake-photos", MaxKeys=2)
for obj in response.get("Contents", []):
    print(obj["Key"], obj["Size"])
```

A **resource** is a higher-level, object-oriented interface. Instead of dictionaries you get Python objects with attributes, actions and collections that page automatically:

```python
import boto3

s3 = boto3.resource("s3")
bucket = s3.Bucket("crumb-cake-photos")
for obj in bucket.objects.all():          # pages through all keys for you
    print(obj.key, obj.size)
```

The resource version reads nicely, and for S3 and DynamoDB it's pleasant to use. But there's an important fact to know before choosing: **the boto3 team has announced that the resource interface is in feature freeze** and won't get new features. Resources exist only for a handful of older services (S3, DynamoDB, EC2, IAM, SQS, SNS, CloudFormation, CloudWatch, Glacier); every newer service is client-only.

> **Q&A — boto3 client or resource?**
>
> | | Client | Resource |
> |---|---|---|
> | Level | Low-level, mirrors the API exactly | High-level, object-oriented |
> | Returns | Dictionaries | Objects with attributes (`obj.key`) |
> | Service coverage | Every service, every operation | ~9 older services, not all operations |
> | Pagination | Use a paginator | Collections page automatically |
> | Future | Actively developed | Feature-frozen |
> | Thread safety | Clients are generally thread-safe | Resources are not; create one per thread |
>
> **Default to clients for new code.** They cover everything, match the API docs one-to-one (so the documentation and IAM action names line up), and are the only option for most services. Use resources where they genuinely simplify code in S3 or DynamoDB, and you can always reach the client underneath a resource with `s3.meta.client`.

**Sessions.** A **session** holds configuration: which credentials, which Region. `boto3.client(...)` uses a default session built from the credential provider chain. To pick a profile explicitly, create your own session:

```python
import boto3

session = boto3.Session(profile_name="crumb-admin", region_name="us-east-1")
s3 = session.client("s3")
```

You *can* pass `aws_access_key_id=` and `aws_secret_access_key=` to `Session()`, but **never hardcode secrets in code**: they end up in Git, in logs, in screenshots. Use profiles locally and roles in production, and let the provider chain do the work.

**Paginators** handle multi-page results with clients:

```python
paginator = s3.get_paginator("list_objects_v2")
for page in paginator.paginate(Bucket="crumb-cake-photos", Prefix="orders/"):
    for obj in page.get("Contents", []):
        print(obj["Key"])
```

Forgetting pagination is a classic bug: code that works perfectly in testing with 20 objects silently ignores everything after the first 1,000 in production.

**Waiters** poll until a resource reaches a state, e.g. `s3.get_waiter("bucket_exists").wait(Bucket=name)`.

**Errors** come back as `botocore.exceptions.ClientError` with an AWS error code you can branch on:

```python
from botocore.exceptions import ClientError

try:
    s3.head_object(Bucket="crumb-cake-photos", Key="orders/42.jpg")
except ClientError as e:
    code = e.response["Error"]["Code"]
    if code in ("404", "NoSuchKey"):
        print("photo not uploaded yet")
    elif code in ("403", "AccessDenied"):
        print("permission problem: check IAM")
    else:
        raise
```

**Retries.** AWS APIs occasionally return throttling or transient errors; the SDK retries them with exponential backoff automatically. You can tune this with `botocore.config.Config(retries={"max_attempts": 10, "mode": "standard"})`; the `adaptive` mode also rate-limits the client when it's being throttled. [Resilience patterns](14-resilience-patterns.md) explains why backoff with jitter matters.

## ARNs: how AWS names things

Every AWS resource has an **Amazon Resource Name (ARN)**, a globally unique identifier with a fixed structure:

```
arn:partition:service:region:account-id:resource
```

| Part | Meaning | Example |
|---|---|---|
| `arn` | Literal prefix | `arn` |
| `partition` | Which AWS partition | `aws` (standard), `aws-cn` (China), `aws-us-gov` (GovCloud) |
| `service` | Service namespace | `s3`, `iam`, `lambda`, `dynamodb` |
| `region` | Region code, **empty for global resources** | `us-east-1` or empty |
| `account-id` | 12-digit owner account, **empty where names are globally unique** | `123456789012` or empty |
| `resource` | Resource type and ID, separated by `/` or `:` depending on service | `table/Orders`, `function:resize-photo` |

Real examples:

```
arn:aws:s3:::crumb-cake-photos                               # S3 bucket: no region, no account
arn:aws:s3:::crumb-cake-photos/orders/42.jpg                 # an object inside it
arn:aws:iam::123456789012:user/alex                          # IAM user: global, so no region
arn:aws:iam::123456789012:role/crumb-oncall                  # IAM role
arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess               # AWS-managed policy ("aws" as account)
arn:aws:lambda:us-east-1:123456789012:function:record-order  # Lambda function
arn:aws:dynamodb:us-east-1:123456789012:table/Orders         # DynamoDB table
arn:aws:sqs:us-east-1:123456789012:order-queue               # SQS queue
```

Notice the S3 quirk: because bucket names are globally unique, S3 ARNs omit both the Region and the account. And objects are identified by the bucket ARN plus `/` plus the full object key.

Where you'll use ARNs:

- In **IAM policies**, to say which resources a permission applies to. Wildcards are allowed: `arn:aws:s3:::crumb-cake-photos/orders/*` means every object under `orders/`.
- To **reference resources across services**: an S3 event notification targets a Lambda function by its ARN.
- To **refer unambiguously to resources in other accounts**, since a name like `Orders` is only unique within one account and Region.

You can usually find a resource's ARN on its detail page in the console, in the output of the `describe`/`get` API call, or by building it yourself from the documented format. The [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html) lists the exact ARN format for every resource type of every service.

> **Q&A — ARN, name, or ID: which identifier does an API want?**
>
> It varies by service and by API, which is annoying but predictable once you know where to look. Many APIs accept a **name** within your account and Region (`Bucket="crumb-cake-photos"`, `TableName="Orders"`). Some generate an **ID** (`i-0abc123...` for EC2 instances, `vpc-...` for VPCs). Some accept either a name or an **ARN** (Lambda's `FunctionName` takes both). The API reference for each operation states which. **Policies always use ARNs** (or `*`), because a policy must identify resources unambiguously across accounts and Regions.

## How to read the AWS documentation

AWS documentation is enormous, and finding the right page quickly is a real skill. For every service there are several kinds of document, each answering a different question:

| Document | Answers | Example URL pattern |
|---|---|---|
| **User Guide / Developer Guide** | Concepts, how-tos, best practices | `docs.aws.amazon.com/AmazonS3/latest/userguide/` |
| **API Reference** | Every operation, every parameter, every error code | `docs.aws.amazon.com/AmazonS3/latest/API/` |
| **CLI Command Reference** | Every `aws` command and flag | `awscli.amazonaws.com/v2/documentation/api/latest/reference/` |
| **boto3 reference** | Every Python method, parameter types, response shapes | `boto3.amazonaws.com/v1/documentation/api/latest/reference/services/` |
| **Service Authorization Reference** | IAM actions, resource ARN formats, condition keys | `docs.aws.amazon.com/service-authorization/latest/reference/` |
| **Quotas page** | Limits, which are adjustable | In each user guide, and the **Service Quotas** console |
| **Pricing page** | Every billing dimension | `aws.amazon.com/<service>/pricing/` |
| **Whitepapers & Well-Architected** | Architecture guidance | `docs.aws.amazon.com/whitepapers/` |
| **What's New** | Feature launches (to check whether something now exists) | `aws.amazon.com/new/` |

The trick that ties these together: **the same operation has the same name everywhere.** Once you know the API action, you can find everything about it:

| Where | Name for "list objects in a bucket" |
|---|---|
| API Reference | `ListObjectsV2` |
| CLI | `aws s3api list-objects-v2` |
| boto3 client | `s3.list_objects_v2(...)` |
| IAM permission | `s3:ListBucket` (an exception: permission names don't always match action names exactly) |

That last row hints at a gotcha: IAM permission names usually equal the API action name (`dynamodb:PutItem` for `PutItem`), but not always. The Service Authorization Reference is the source of truth for which permission each action needs.

A few habits that save hours:

- **Read the "Concepts" or "How it works" page first**, then the API reference. Most confusion comes from skipping the concepts.
- **Check the quotas page early** in a design: limits like "Lambda's maximum timeout is 15 minutes" shape architecture.
- **Use the API reference's "Errors" section** when debugging: it lists what each error code means.
- **Note the date.** Blog posts and Stack Overflow answers age fast; AWS changes defaults (for example, new S3 buckets have blocked public access and disabled ACLs by default since April 2023). Prefer the official docs, and check What's New when something seems off.
- **AWS re:Post** (AWS's Q&A forum) and the **AWS Knowledge Center** articles answer many "why does X fail" questions.

## Hands-on lab: a safe account and your first API calls

In this lab you'll secure an account, set up a cost alert, create an administrator identity with IAM Identity Center, configure the CLI, and use both the CLI and boto3 to store and list Crumb & Co.'s first cake photo.

> 💸 **Cost:** everything here is free or costs a fraction of a cent: IAM Identity Center, AWS Organizations and basic budgets cost nothing at the time of writing, and a few small S3 objects for a few minutes are far below any free allowance. Do the **Clean up** step anyway.

**Prerequisites:** an AWS account you control (not your employer's production account), a terminal, Python 3.10 or later.

### Step 1: Secure the root user

1. Sign in to the [console](https://console.aws.amazon.com/) as the root user (choose *Root user* and use the sign-up email).
2. Open the account menu (top right) → **Security credentials**.
3. Under **Multi-factor authentication (MFA)**, choose **Assign MFA device**, pick **Passkey or security key** (or **Authenticator app**), and follow the prompts. Add a second device as a backup if you can.
4. On the same page, check **Access keys**. If any exist for the root user, **delete them**.
5. Open account menu → **Account**, scroll to **IAM user and role access to Billing information**, choose **Edit**, and activate it. This lets your administrator (Step 3) see costs.

### Step 2: Create a budget

1. Open the **Billing and Cost Management** console → **Budgets** → **Create budget**.
2. Choose **Use a template** → **Zero spend budget**. Enter your email and create it. You'll now be emailed the moment anything costs money.
3. Optionally create a second one with the **Monthly cost budget** template at, say, $10, alerting at 85% actual and 100% forecasted.

### Step 3: Create an administrator with IAM Identity Center

1. Make sure the Region selector (top right) says **US East (N. Virginia)**. Identity Center lives in one Region you choose.
2. Open **IAM Identity Center** → **Enable**. When asked, choose the option to enable it **with AWS Organizations** (recommended). This creates an organisation with your account as the management account.
3. **Users** → **Add user**: username `alex` (use your own name), your email address. Choose to send an email invitation. Skip groups for now.
4. **Permission sets** → **Create permission set** → **Predefined permission set** → **AdministratorAccess** → keep the defaults (session duration 1 hour) → **Create**.
5. **AWS accounts** → tick your account → **Assign users or groups** → select `alex` → select the `AdministratorAccess` permission set → **Submit**.
6. Open the invitation email, accept it, set a password and register MFA when prompted.
7. Back on the Identity Center **Dashboard**, copy the **AWS access portal URL** (looks like `https://d-1234567890.awsapps.com/start`). Bookmark it: from now on you sign in there, not as root. Sign out of the root user.

### Step 4: Install and configure the CLI

1. Install AWS CLI v2 following the [installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) and check it:

   ```bash
   aws --version        # aws-cli/2.x.x ...
   ```

2. Configure an Identity Center profile:

   ```bash
   aws configure sso
   ```

   Answer the prompts:

   ```
   SSO session name (Recommended): crumb
   SSO start URL [None]: https://d-1234567890.awsapps.com/start
   SSO region [None]: us-east-1
   SSO registration scopes [sso:account:access]:            (press Enter)
   ```

   A browser opens; sign in as `alex` and allow access. Back in the terminal, choose your account and the `AdministratorAccess` role, then:

   ```
   Default client Region [None]: us-east-1
   CLI default output format [None]: json
   Profile name [...]: crumb-admin
   ```

3. Check who you are:

   ```bash
   export AWS_PROFILE=crumb-admin
   aws sts get-caller-identity
   ```

   The `Arn` should look like `arn:aws:sts::<account>:assumed-role/AWSReservedSSO_AdministratorAccess_.../alex`. You're using **temporary credentials** from a role, not a long-lived key. When they expire (after the session duration), run `aws sso login` to refresh them.

4. Look at what was written:

   ```bash
   cat ~/.aws/config
   ls ~/.aws/sso/cache/      # cached short-lived tokens, not long-lived secrets
   ```

### Step 5: Create a bucket and upload with the CLI

Bucket names are global, so include your account ID to make the name unique:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="crumb-cake-photos-lab-${ACCOUNT_ID}"

aws s3 mb "s3://${BUCKET}" --region us-east-1

echo "chocolate, three tiers, for Saturday" > order-001.txt
aws s3 cp order-001.txt "s3://${BUCKET}/orders/order-001.txt"
aws s3 cp order-001.txt "s3://${BUCKET}/orders/order-002.txt"

aws s3 ls "s3://${BUCKET}/orders/"
aws s3api list-objects-v2 --bucket "${BUCKET}" \
  --query "Contents[].{key: Key, bytes: Size}" --output table
```

Try `--debug` on one command and skim the output: you'll see where the CLI found credentials, the endpoint it called, and the signed `Authorization` header.

### Step 6: List and read with boto3

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install boto3
```

Save as `list_orders.py`:

```python
import sys

import boto3
from botocore.exceptions import ClientError

bucket_name = sys.argv[1]
session = boto3.Session(profile_name="crumb-admin", region_name="us-east-1")

# 1. Client interface: dictionaries, explicit pagination
s3_client = session.client("s3")
paginator = s3_client.get_paginator("list_objects_v2")
print("client:")
for page in paginator.paginate(Bucket=bucket_name, Prefix="orders/"):
    for obj in page.get("Contents", []):
        print(f"  {obj['Key']}  {obj['Size']} bytes  {obj['LastModified']:%Y-%m-%d %H:%M}")

body = s3_client.get_object(Bucket=bucket_name, Key="orders/order-001.txt")["Body"].read()
print("  order-001 says:", body.decode().strip())

# 2. Resource interface: objects and automatic paging
s3_resource = session.resource("s3")
print("resource:")
for obj in s3_resource.Bucket(bucket_name).objects.filter(Prefix="orders/"):
    print(f"  {obj.key}  {obj.size} bytes")

# 3. Error handling: ask for something that doesn't exist
try:
    s3_client.head_object(Bucket=bucket_name, Key="orders/order-999.txt")
except ClientError as e:
    print("expected error code:", e.response["Error"]["Code"])
```

Run it:

```bash
python3 list_orders.py "${BUCKET}"
```

You should see both listings and `expected error code: 404`.

### Step 7: Find the ARN

```bash
echo "arn:aws:s3:::${BUCKET}"
echo "arn:aws:s3:::${BUCKET}/orders/order-001.txt"
```

Open the bucket in the S3 console → **Properties**: the ARN shown there matches the one you built.

### Step 8: Clean up

```bash
aws s3 rm "s3://${BUCKET}" --recursive
aws s3 rb "s3://${BUCKET}"
rm -f order-001.txt
```

Keep the IAM Identity Center user, the `crumb-admin` profile and the budgets: they cost nothing and the next posts use them. If you never plan to use AWS again, delete the budgets and close the account from the root user's **Account** page.

## Production practice

What experienced teams do from the first day, and the mistakes they've learned to avoid:

**Account structure.** One account for everything is fine for learning; production companies use **many accounts** under AWS Organizations: separate accounts for production, staging, development, security tooling and log archiving. The account is the strongest isolation boundary AWS has, so a bug or breach in a dev account can't touch production data. AWS Control Tower automates setting up this structure. [IAM](02-iam.md) covers how access works across accounts.

**Identity.** Humans sign in through IAM Identity Center with MFA; machines use **roles** with temporary credentials; long-lived access keys are the exception and are rotated. The root user is locked away, with MFA, and its use triggers an alert.

**Cost hygiene.**
- Budgets and anomaly detection on every account.
- **Tag** resources (`project=cake-orders`, `env=prod`, `owner=team-web`) and activate cost allocation tags, so the bill can be broken down.
- Shut down non-production environments outside working hours where possible.
- Watch the per-hour charges: NAT gateways, load balancers, idle databases, unattached Elastic IPs, old EBS snapshots.

**Region strategy.** Choose a primary Region deliberately, run across **at least two AZs** for anything that matters, and decide explicitly (with the business) whether you need multi-Region disaster recovery. Many services support cross-Region replication when you do.

**Changes through code.** Infrastructure changes go through version control and review via IaC ([post 08](08-infrastructure-as-code.md)), deployed by a pipeline. Console access in production is read-only by default; emergency write access is granted temporarily through a role.

**Know your quotas.** Every account has **service quotas** (e.g. how many vCPUs of a given instance family you can run, how many Lambda executions can run concurrently). Check them in the **Service Quotas** console before a launch and request increases ahead of time; increases can take days.

Common beginner mistakes:

| Mistake | Consequence | Fix |
|---|---|---|
| Using the root user daily, or creating root access keys | One leak = total account compromise | MFA on root, no root keys, use Identity Center |
| Committing access keys to Git | Bots scan GitHub and abuse keys within minutes, often to mine cryptocurrency | Use profiles/roles; enable secret scanning; rotate immediately if leaked |
| No budget alert | Surprise bill weeks later | Zero-spend budget on day one |
| Creating resources in the "wrong" Region and forgetting them | Invisible ongoing charges | Check the Region selector; use Cost Explorer grouped by Region; tag everything |
| Running production in a single AZ | One data-centre issue takes you down | Multi-AZ for every stateful component |
| Ignoring pagination in SDK code | Silent data loss past the first page | Use paginators |

## How this connects to the rest of the series

Everything in this post is a foundation the following posts build on:

- **[IAM](02-iam.md)** takes the identities and credentials introduced here and explains policies, roles and how AWS decides whether a request is allowed.
- **[Storage: S3, EBS, EFS](03-storage-s3-ebs-efs.md)** goes deep on the bucket you just created, and on block and file storage.
- **[Networking: VPC](04-networking-vpc.md)** explains how Regions and AZs show up in your own private network.
- **[Compute: EC2](05-compute-ec2.md)** revisits virtualization and the Nitro hypervisor in detail.
- **[Infrastructure as Code](08-infrastructure-as-code.md)** replaces the CLI scripts from this lab with reviewable, repeatable code.
- **[Well-Architected capstone](21-capstone-well-architected.md)** brings everything together into Crumb & Co.'s full system.

## References

- NIST, *SP 800-145: The NIST Definition of Cloud Computing* — https://csrc.nist.gov/pubs/sp/800/145/final
- Overview of Amazon Web Services (whitepaper) — https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html
- Six advantages of cloud computing — https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html
- Types of cloud computing — https://docs.aws.amazon.com/whitepapers/latest/aws-overview/types-of-cloud-computing.html
- AWS Global Infrastructure — https://aws.amazon.com/about-aws/global-infrastructure/
- Regions and Availability Zones — https://aws.amazon.com/about-aws/global-infrastructure/regions_az/
- AZ IDs for your AWS resources — https://docs.aws.amazon.com/ram/latest/userguide/working-with-az-ids.html
- Shared Responsibility Model — https://aws.amazon.com/compliance/shared-responsibility-model/
- AWS Free Tier — https://aws.amazon.com/free/
- AWS Pricing Calculator — https://calculator.aws/
- AWS Budgets user guide — https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
- Root user best practices — https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html
- Tasks that require root user credentials — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html#root-user-tasks
- IAM Identity Center user guide — https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html
- AWS CLI v2 user guide — https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html
- Configuring IAM Identity Center authentication with the AWS CLI — https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html
- Configuration and credential file settings — https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html
- Filtering CLI output with `--query` — https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-filter.html
- boto3 quickstart — https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html
- boto3 credentials (provider chain) — https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html
- boto3 resources (including the feature-freeze note) — https://boto3.amazonaws.com/v1/documentation/api/latest/guide/resources.html
- boto3 paginators — https://boto3.amazonaws.com/v1/documentation/api/latest/guide/paginators.html
- Signature Version 4 — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html
- Amazon Resource Names (ARNs) — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html
- Service Authorization Reference — https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html
- AWS Service Quotas — https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 1 ("Reliable, Scalable, and Maintainable Applications") for the reliability and scalability vocabulary used throughout this series.
