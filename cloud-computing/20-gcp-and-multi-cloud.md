# Google Cloud for AWS Engineers, Terraform on GCP, and the Multi-Cloud Question

This post is for engineers who have learned AWS and now need to work on Google Cloud Platform (GCP) — because a client uses it, because the company acquired a team that does, or because one GCP service (often BigQuery) is too good to ignore. Rather than learning GCP from scratch, we map it onto what you already know, and spend most of our time on the places where the mapping *breaks*: how identity works, why the network is global, why a "queue" needs a topic, why a Bigtable doesn't behave like a DynamoDB table. By the end you'll be able to navigate GCP confidently, translate an AWS architecture to GCP, deploy GCP resources with Terraform, and argue sensibly for or against going multi-cloud.

## TL;DR

- **Most AWS concepts have a GCP twin**: project ≈ account, region/zone ≈ region/AZ, Cloud Storage ≈ S3, Compute Engine ≈ EC2, Cloud Run ≈ Lambda + Fargate, Cloud SQL / AlloyDB ≈ RDS / Aurora, Pub/Sub ≈ SNS + SQS, BigQuery ≈ Redshift + Athena, Cloud Monitoring/Logging ≈ CloudWatch. Learn the map, then learn the differences.
- **Identity is inverted.** In GCP, an **allow policy** is attached to a *resource* (project, bucket…) and lists **bindings** of *roles* (bundles of permissions) to *principals*. A **service account** is the workload identity (like an IAM role you attach to compute); **impersonating** it is like `AssumeRole`. Policies are inherited down the **organization → folder → project → resource** hierarchy.
- **Beware defaults.** Historically the default Compute Engine service account had the project-wide **Editor** role, so any code running as it could change almost anything. Always give workloads a dedicated service account with narrow roles.
- **The network is global.** A GCP VPC spans all regions; subnets are regional (not zonal); firewall rules live on the VPC and target instances by tag or service account; a single global load balancer IP can front backends in many regions.
- **Data services differ in substance**: **Bigtable** is one big range-sharded, sorted key space (great prefix/range scans, but sequential keys hotspot); **Pub/Sub** always has a topic, and each **subscription** is effectively a queue (push or pull); **Spanner** offers globally consistent relational transactions with no exact AWS match.
- **Terraform is the lingua franca across clouds**, but resources are provider-specific — you don't "write once, deploy anywhere". On GCP, authenticate with Application Default Credentials, enable APIs with `google_project_service`, understand the `_iam_policy` / `_iam_binding` / `_iam_member` trio, and keep state in a versioned GCS bucket.
- **Multi-cloud is a cost, not a default.** Good reasons: best-of-breed services, acquisitions, regulation, customer demands. Bad reason: vague "avoiding lock-in". The price is duplicated skills, tooling and security models, plus data egress fees.

---

## Why an AWS engineer should learn GCP

Crumb & Co., the bakery we've followed through this series, takes custom cake orders online: customers upload a photo of the cake they want and the bakers see the list. It started on AWS and grew into a multi-shop business with a mobile app and an analytics platform (see [Data engineering](19-data-engineering.md)). Now two things happen in the same quarter:

1. Crumb & Co. buys a small catering company whose ordering system runs entirely on Google Cloud.
2. The new head of analytics wants to use BigQuery, which her team already knows.

Suddenly Crumb & Co. is a **multi-cloud** company — not by grand strategy, but by circumstance, which is how most companies get there. The engineers need to operate GCP safely, connect it to AWS, and decide what should live where.

The good news: clouds are far more alike than different. They all sell the same primitives — compute, block/file/object storage, managed databases, queues, identity, networks, monitoring — because those are what applications need. The trap is assuming the *details* are the same. They aren't, and the differences are where security incidents and surprise bills come from.

---

## The big picture: how GCP is organised

### Projects, folders and the organization

In AWS, the **account** is the fundamental container: resources live in an account, billing is per account, and the strongest isolation boundary is between accounts. Large companies use **AWS Organizations** to group accounts into organizational units (OUs) and apply service control policies (SCPs).

GCP's equivalent of an account is a **project**. Every resource — a VM, a bucket, a database — belongs to exactly one project. A project has three identifiers:

| Identifier | Example | Notes |
|---|---|---|
| **Project ID** | `crumb-catering-prod` | Globally unique, chosen by you, **immutable**. Used in APIs, CLI and Terraform. |
| **Project name** | "Crumb Catering Prod" | Display name; can change, need not be unique. |
| **Project number** | `438122907713` | Assigned by Google; appears in some service account emails and resource names. |

Above projects sits a **resource hierarchy**:

```
Organization (crumbandco.com)            ← tied to a Google Workspace or Cloud Identity domain
├── Folder: catering
│   ├── Project: crumb-catering-prod
│   └── Project: crumb-catering-dev
└── Folder: analytics
    └── Project: crumb-analytics
```

- The **organization** node exists if your company has a Google Workspace or Cloud Identity domain; without one, projects stand alone (like individual AWS accounts with no Organization).
- **Folders** group projects, like OUs, and can nest.
- **IAM policies and organization policies are inherited** downwards: grant someone a role on a folder and they have it in every project below.
- **Organization policies** (constraints such as "VMs may not have external IPs" or "resources only in EU regions") play the role of SCPs and AWS Organizations policies.
- A project is linked to a **billing account**, which pays for it. Several projects can share one billing account; moving a project to another billing account is a setting, not a migration.

> **Q&A — Is a GCP project really the same as an AWS account?**
>
> Close enough for a first mental model, with two important differences. First, **weight**: AWS accounts are heavyweight (separate root user, separate sign-up, usually managed by a platform team), while GCP projects are lightweight — a developer with permission can create one in seconds, and teams routinely create one project per app per environment. Second, **identity**: AWS accounts each have their own IAM users and roles, whereas GCP identities (Google accounts, groups) live at the organization/domain level and are *granted* roles in many projects. So "one human, one login, roles in many projects" is the GCP norm, where AWS needs IAM Identity Center to achieve the same thing. The isolation property is the same: separate prod from dev by putting them in separate projects, as you would in separate AWS accounts.

### Regions, zones and global resources

The geography maps directly: a GCP **region** (e.g. `us-central1`, `europe-west1`) is like an AWS region, and a **zone** (e.g. `us-central1-a`) is like an Availability Zone — an isolated failure domain within a region. Zone names in GCP are stable identifiers (in AWS, `us-east-1a` in your account may be a different physical AZ than `us-east-1a` in mine; AWS exposes AZ IDs like `use1-az1` to disambiguate).

Where GCP differs is that more resources are **global** rather than regional:

| Resource | AWS scope | GCP scope |
|---|---|---|
| VPC network | Regional | **Global** |
| Subnet | Zonal (one AZ) | **Regional** (all zones in the region) |
| Load balancer front-end IP | Regional (ALB/NLB); global needs Global Accelerator or CloudFront | **Global** anycast IP available natively |
| Machine images | Regional (copy AMIs between regions) | Global |
| Object storage bucket | Regional | Region, **dual-region** or **multi-region** |
| Persistent block disk | One AZ (EBS) | Zonal **or regional** (synchronously replicated across two zones) |

### APIs must be enabled

A surprise for AWS users: in a new GCP project, most services are **off**. Before you can create a Cloud Run function or a Pub/Sub topic, you enable its **API** for that project (`gcloud services enable run.googleapis.com`, or in Terraform with `google_project_service`). Enabling an API may also create **service agents** — Google-managed service accounts that the service uses to act in your project, the equivalent of AWS service-linked roles.

### Tooling: console, gcloud, client libraries

| AWS | GCP |
|---|---|
| AWS Management Console | Google Cloud console |
| AWS CLI (`aws s3 ls`) | `gcloud` CLI (`gcloud storage ls`), plus `bq` for BigQuery |
| AWS CloudShell | Cloud Shell (a free VM with tools preinstalled and a web editor) |
| boto3 — **one** package covering all services | **One package per service**: `google-cloud-storage`, `google-cloud-pubsub`, `google-cloud-bigquery`, … |
| Credential provider chain (env vars → `~/.aws` → instance role) | **Application Default Credentials (ADC)** |

The per-service "micro-library" approach means smaller dependencies and independent versioning; boto3's single library means one install gives you every service. Both work fine.

**Application Default Credentials** is how GCP libraries (and Terraform's Google provider) find credentials, in order: the `GOOGLE_APPLICATION_CREDENTIALS` environment variable (path to a credentials file); the user credentials you created with `gcloud auth application-default login`; and, when running on GCP, the **metadata server** of the VM/Cloud Run instance, which hands out short-lived tokens for the attached service account — just like the EC2 instance metadata service hands out role credentials.

> **Q&A — `gcloud auth login` or `gcloud auth application-default login`?**
>
> They set up two *different* credentials. `gcloud auth login` authorises the **gcloud CLI itself**. `gcloud auth application-default login` writes a credentials file that **client libraries and Terraform** use through ADC. Newcomers run only the first, then wonder why their Python script or `terraform apply` says "could not find default credentials". On AWS one `aws configure` serves the CLI and the SDKs alike; on GCP, run both commands on your workstation. On GCP compute, neither is needed — ADC uses the attached service account.

---

## Identity and access: GCP IAM for AWS minds

IAM is where AWS intuition most often misleads, so we'll go slowly. (For AWS IAM itself, see [IAM](02-iam.md).)

### The building blocks

- A **principal** (formerly "member") is who is acting: a **Google account** (`user:ana@crumbandco.com`), a **Google group** (`group:bakers@crumbandco.com`), a **service account** (`serviceAccount:…`), a whole **domain** (`domain:crumbandco.com`), or an external identity via **workload identity federation**.
- A **permission** is a single action, named `service.resource.verb`: `storage.objects.list`, `compute.instances.start`. These correspond to AWS actions like `s3:ListBucket` or `ec2:StartInstances`.
- A **role** is a named collection of permissions. You never grant permissions directly; you grant roles.
- An **allow policy** (often just "IAM policy") is attached to a resource and contains **bindings**: "*this role* is granted to *these principals*", optionally with a **condition**.

An allow policy on a bucket looks like this:

```json
{
  "bindings": [
    {
      "role": "roles/storage.objectViewer",
      "members": [
        "serviceAccount:list-photos-fn@crumb-catering-prod.iam.gserviceaccount.com",
        "group:bakers@crumbandco.com"
      ]
    },
    {
      "role": "roles/storage.objectAdmin",
      "members": ["user:ana@crumbandco.com"],
      "condition": {
        "title": "until-launch",
        "expression": "request.time < timestamp('2026-12-31T00:00:00Z')"
      }
    }
  ],
  "etag": "BwYb2f8…",
  "version": 3
}
```

### Three kinds of roles

| Kind | Examples | Use |
|---|---|---|
| **Basic** (formerly "primitive") | `roles/owner`, `roles/editor`, `roles/viewer` | Avoid in production. **Owner**: everything, including managing IAM and billing setup. **Editor**: create, modify and delete most resources, but not manage IAM policies. **Viewer**: read-only. |
| **Predefined** | `roles/storage.objectViewer`, `roles/run.invoker`, `roles/pubsub.publisher` | Curated by Google per service. The normal choice. |
| **Custom** | `projects/crumb/roles/photoAuditor` | Your own permission list when no predefined role fits. |

### The mapping, and where it breaks

| AWS | GCP | Comment |
|---|---|---|
| IAM policy (a JSON list of allowed actions/resources) | **Role** (a list of permissions) | Both are "bundles of permissions" |
| Attaching a policy to a user/role | **Binding** a role to a principal *in a resource's allow policy* | Direction is inverted — see below |
| IAM user (human) | Google account / Google group | Humans are managed outside the project |
| IAM role (assumed by workloads) | **Service account** | Identity for code and machines |
| `sts:AssumeRole` | **Service account impersonation** | Get short-lived credentials for another identity |
| `iam:PassRole` (allow a service to use a role) | `iam.serviceAccounts.actAs` (in `roles/iam.serviceAccountUser`) | Needed to attach a service account to a VM/function |
| Resource-based policy (bucket policy) | Allow policy on the resource | In GCP, *every* grant is resource-based |
| SCPs / permission boundaries | Organization policies, **deny policies**, principal access boundaries | Guardrails above normal grants |
| Instance profile | Service account attached to a VM/Cloud Run service | Credentials via metadata server |
| Service-linked role | Service agent | Google-managed identity of a service |

The crucial inversion: **AWS policies are mostly attached to identities and name resources** ("this role may `s3:GetObject` on `arn:aws:s3:::photos/*`"). **GCP policies are always attached to resources and name identities** ("on this bucket, these principals have `objectViewer`"). And because of the hierarchy, a binding on the *project* applies to every bucket in it, and a binding on a *folder* to every project in it. The effective permissions of a principal on a resource are the **union** of the bindings on the resource and all its ancestors — you can't take away at a lower level what was granted higher up, except with a deny policy.

> **Q&A — GCP role or AWS policy: which is which?**
>
> A **GCP role** is the closest thing to an **AWS managed policy**: a reusable set of permissions with no identity or resource in it (`roles/storage.objectViewer` ≈ `AmazonS3ReadOnlyAccess`, though scoped differently). What AWS calls *attaching a policy to a role*, GCP calls *binding a role to a principal*, and the binding always lives in a policy on some resource — which sets the scope. Binding `objectViewer` on one bucket lets the principal read that bucket; binding it on the project lets them read every bucket in the project. In AWS you'd express that difference inside the policy's `Resource` element; in GCP you express it by *where* you put the binding.

### Service accounts

A **service account** is an identity for a non-human workload. It has an email address like `list-photos-fn@crumb-catering-prod.iam.gserviceaccount.com`, and it plays two roles at once:

1. **As a principal**: you grant it roles on resources (it can read *this* bucket).
2. **As a resource**: it has its own allow policy controlling who may *use* it — who can attach it to a VM (`roles/iam.serviceAccountUser`) and who can **impersonate** it to mint tokens (`roles/iam.serviceAccountTokenCreator`).

**Impersonation** is GCP's `AssumeRole`: a user or another service account with Token Creator on a service account can obtain its short-lived access token, and act as it:

```bash
gcloud storage ls gs://crumb-catering-photos \
  --impersonate-service-account=deployer@crumb-catering-prod.iam.gserviceaccount.com
```

Terraform's Google provider supports the same via `impersonate_service_account`, which is the recommended way to run Terraform with a narrowly-scoped identity instead of your personal Owner rights.

> **Q&A — Service account or IAM role?**
>
> Functionally, a service account attached to a workload behaves like an IAM role attached to a Lambda function or EC2 instance profile: the code gets short-lived credentials automatically and you never handle secrets. The differences: a service account is a first-class *identity* with an email you can grant roles to anywhere (even in other projects), and it can have **keys** — long-lived JSON private keys, the equivalent of an IAM user's access keys. Avoid keys: they leak, they don't expire by default, and many organizations block creating them with an org policy. Use attached service accounts on GCP, impersonation for humans and CI, and **workload identity federation** for workloads outside GCP (GitHub Actions, AWS, on-premises), which exchanges their native tokens for short-lived GCP credentials — keyless, like an IAM OIDC identity provider in AWS.

### The default service account trap

When you create a Compute Engine VM, or deploy a Cloud Run function, without specifying a service account, GCP attaches the **Compute Engine default service account** (`PROJECT_NUMBER-compute@developer.gserviceaccount.com`). Historically this account was **automatically granted the Editor role on the project**. That's why a beginner's GCP function that lists a bucket "just works" while the same Lambda on AWS fails until you grant its role `s3:ListBucket`: the GCP function quietly runs with permission to read and write nearly everything in the project.

Convenient, and dangerous: any vulnerability in that function (say, server-side request forgery) yields Editor over the whole project. Google has since changed the default for new organizations — an organization policy (`iam.automaticIamGrantsForDefaultServiceAccounts`) now prevents the automatic Editor grant in organizations created from 2024 onward — but older organizations and standalone projects may still have it. Check, and in every case follow the rule: **create a dedicated service account per workload, grant it only predefined roles on only the resources it needs.** When you switch a working function to a fresh custom service account, it will fail with "403 Forbidden" until you bind the needed role — which is exactly what we'll do in the lab.

---

## Storage

### Cloud Storage ≈ S3

**Cloud Storage** (often "GCS") is object storage: **buckets** contain **objects**, also called **blobs** in the client libraries. Everything you learned in [S3](03-storage-s3-ebs-efs.md) mostly transfers:

| Concept | S3 | Cloud Storage |
|---|---|---|
| Container | Bucket (regional) | Bucket: **region**, **dual-region** or **multi-region** location |
| Item | Object | Object ("blob") |
| Names | Globally unique bucket names | Globally unique bucket names |
| Consistency | Strong read-after-write, strong listing | Strong read-after-write, strong listing |
| Storage classes | Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant/Flexible/Deep Archive | **Standard**, **Nearline** (30-day minimum), **Coldline** (90-day), **Archive** (365-day); **Autoclass** moves objects automatically |
| Cold retrieval | Glacier Flexible/Deep Archive need a restore taking minutes–hours | All classes, including Archive, are readable in milliseconds (with retrieval fees) |
| Access control | IAM + bucket policies; ACLs disabled by default | IAM; turn on **uniform bucket-level access** to disable legacy ACLs |
| Stop public exposure | Block Public Access | **Public access prevention** |
| Temporary links | Presigned URLs | **Signed URLs** |
| Large uploads | Multipart upload | Resumable uploads; parallel composite uploads |
| WORM | Object Lock | Retention policies + Bucket Lock; object holds |
| Lifecycle, versioning, events | Yes | Yes (events via Pub/Sub notifications or Eventarc) |

Location type is the biggest conceptual difference. An S3 bucket lives in one region (with replication as an add-on), while a GCS **dual-region** or **multi-region** bucket stores data redundantly across regions behind a single name — higher availability and geo-redundancy without configuring replication.

### Block and file storage

- **Persistent Disk** (and its newer generation, **Hyperdisk**) ≈ **EBS**: network-attached block volumes for VMs, with snapshots. Unlike EBS, a **regional persistent disk** synchronously replicates across two zones, so a VM can be failed over to the other zone with its disk intact. A disk can also be attached read-only to many VMs.
- **Local SSD** ≈ EC2 **instance store**: fast, physically attached, ephemeral.
- **Filestore** ≈ **EFS**: managed NFS file shares.

---

## Compute

### Compute Engine ≈ EC2

**Compute Engine** (GCE) runs VMs. The concepts are the same as [EC2](05-compute-ec2.md) — images, machine types, disks, metadata startup scripts (≈ user data), instance templates and **managed instance groups** (≈ launch templates and Auto Scaling groups) — with a few distinctive features:

- **Machine families** like E2 (cost-optimised, shared-core `e2-micro` and `e2-small`), N2/N4 (general purpose), C3/C4 (compute-optimised), M3 (memory-optimised), A3 (GPUs).
- **Custom machine types**: pick exactly the vCPU count and memory you need instead of the nearest preset size.
- **Live migration**: during host maintenance, Google moves running VMs to another host without rebooting them, where AWS typically schedules a retirement or reboot event.
- **Pricing**: per-second billing (1-minute minimum); automatic **sustained use discounts** on some families when a VM runs most of the month; **committed use discounts** (≈ Savings Plans/Reserved Instances); **Spot VMs** (≈ Spot Instances) at large discounts with preemption.
- **SSH without open ports**: OS Login plus **Identity-Aware Proxy (IAP) TCP forwarding** — the equivalent of SSM Session Manager.

### GKE ≈ EKS (and ECS)

**Google Kubernetes Engine** is managed Kubernetes — unsurprisingly polished, since Kubernetes grew out of Google's internal Borg system. GKE **Standard** mode gives you control of node pools (like EKS with managed node groups); **Autopilot** mode manages nodes entirely and bills per pod resource request (comparable in spirit to EKS on Fargate or EKS Auto Mode). GCP has no direct ECS equivalent; its simpler-than-Kubernetes container platform is Cloud Run. See [Containers](06-containers.md).

### Cloud Run ≈ Lambda + Fargate

**Cloud Run** is GCP's serverless compute platform, and it's built on a different idea from Lambda. Lambda runs a *function* inside an AWS-managed runtime; Cloud Run runs a **container** that listens for HTTP requests on a port. Anything that can run as a stateless web server in a container — Flask, Express, Spring, Go's `net/http` — runs on Cloud Run unchanged. It comes in three shapes:

| Shape | What it is | AWS analogue |
|---|---|---|
| **Cloud Run services** | Your container serves HTTP; autoscales by request load, including to zero | Lambda behind API Gateway / function URL, or Fargate + ALB |
| **Cloud Run jobs** | Containers that run to completion (batch tasks, migrations), optionally in parallel | ECS RunTask on Fargate, AWS Batch |
| **Cloud Run functions** | You upload source code with a handler; Google builds the container for you | Lambda with a zip package |

**Cloud Run functions** is the current name of what was **Cloud Functions** (its second generation was rebuilt on Cloud Run, and the product was renamed in 2024). When you deploy a function, **Cloud Build** uses Google's buildpacks to turn your source into a container image, stores it in **Artifact Registry**, and deploys it as a Cloud Run service. Dependencies come from your `requirements.txt` (Python) or `package.json` (Node.js), which the build installs — there's no equivalent of Lambda layers, and none is needed. (On Lambda you can also just bundle dependencies into the deployment zip or use a container image; layers are optional, but the packaging is your job, not the platform's.)

In Python, a function is written against the open-source **Functions Framework**, which wraps your handler in a small web server. For HTTP functions it uses **Flask** under the hood: your handler receives a Flask `Request` and returns anything Flask accepts. That's why GCP functions feel like "lightweight web servers": they are. Cloud Run itself is not built on Flask — it runs any container — but the Python Functions Framework is.

```python
import functions_framework
from flask import jsonify

@functions_framework.http
def hello(request):            # request is a flask.Request
    name = request.args.get("name", "world")
    return jsonify({"hello": name}), 200
```

Event-driven functions use `@functions_framework.cloud_event` and receive a **CloudEvent** (a CNCF standard envelope), delivered via **Eventarc** from sources like Cloud Storage, Pub/Sub or audit logs.

> **Q&A — Cloud Run or Lambda: what's actually different?**
>
> | | AWS Lambda | Cloud Run |
> |---|---|---|
> | Unit you deploy | Function (zip or container image implementing the Lambda runtime API) | Container serving HTTP (or source, built for you) |
> | Concurrency per instance | **1 request per execution environment** | **Up to 80 concurrent requests by default, configurable up to 1,000** |
> | Max duration | 15 minutes | Up to 60 minutes per request for services; jobs run much longer |
> | Scale to zero | Yes | Yes (or keep `min-instances` warm) |
> | Billing | Per request + GB-seconds of each invocation | Per request + vCPU/GiB-seconds while instances handle requests (or per instance lifetime in instance-based billing) |
> | Portability | Lambda-specific handler model | Standard container; runs anywhere |
>
> The concurrency difference matters most. On Lambda, 500 simultaneous requests need 500 execution environments (and 500 cold starts if traffic spikes). On Cloud Run, a handful of instances can serve them, sharing in-memory caches and database connection pools — but your code must be thread-safe, and one slow request can affect others on the same instance. Neither is better; they're tuned for different workloads. See [Serverless and microservices](07-serverless-and-microservices.md) for Lambda's model.

> **Q&A — Cloud Run functions or Cloud Run services?**
>
> Same runtime underneath. Choose **functions** when you want to write just a handler and let Google build and patch the container (closest to the Lambda developer experience). Choose **services** when you need control of the container — a custom base image, system packages, a language or framework the buildpacks don't support, or a multi-route web app.

Other compute options: **App Engine** (an older PaaS; for new work prefer Cloud Run) and **Google Cloud VMware Engine**, **Batch**, and so on, which mirror their AWS cousins.

---

## Databases

### Relational

| Need | AWS | GCP |
|---|---|---|
| Managed MySQL / PostgreSQL / SQL Server | RDS | **Cloud SQL** (HA option = synchronous standby in another zone ≈ Multi-AZ; read replicas) |
| Cloud-native, high-performance PostgreSQL | Aurora PostgreSQL | **AlloyDB for PostgreSQL** (disaggregated storage, plus a built-in columnar engine for analytics queries) |
| Horizontally scalable relational DB with strongly consistent multi-region transactions | Aurora DSQL is the closest match | **Spanner** |

**Spanner** deserves a word because it has no long-standing AWS twin. It's a SQL database that shards itself across many machines and regions while keeping **external consistency** (transactions appear to execute in a single global order matching real time). It achieves this with **TrueTime**, a clock API backed by GPS receivers and atomic clocks in Google's data centres that returns time as an interval with bounded uncertainty; Spanner waits out that uncertainty before committing, so timestamps are globally comparable. (For the theory of why this is hard, see [Distributed data](11-distributed-data.md) and DDIA chapter 9.)

### NoSQL: Firestore and Bigtable vs DynamoDB

GCP splits the space that [DynamoDB](10-nosql-dynamodb.md) covers on AWS between two services:

- **Firestore** is a serverless **document database**: **collections** of **documents** (JSON-like, with nested subcollections), automatic single-field indexes, composite indexes you declare, transactions, and real-time listeners with mobile/web SDKs that sync offline. It's the natural choice for app backends — the GCP answer to "DynamoDB for a mobile app" (and on AWS, AppSync/Amplify DataStore would cover the sync part).
- **Bigtable** is a **wide-column** store for massive throughput and low latency: time series, IoT, ad tech, financial ticks, ML features. It's the service the Bigtable paper (2006) described, which inspired HBase and Cassandra.

#### How Bigtable stores data

A Bigtable table is one giant map, **sorted lexicographically by row key**:

```
row key                         | family "reading"            | family "meta"
--------------------------------+-----------------------------+---------------
oven#harbour-03#20261118T0900   | temp:212  door:closed       | fw:2.1
oven#harbour-03#20261118T0905   | temp:214  door:closed       |
oven#harbour-03#20261118T0910   | temp:251  door:open         |
oven#uptown-01#20261118T0900    | temp:198  door:closed       | fw:2.0
```

- You write by giving a **row key** and the cell values (organised in **column families**, with timestamped versions).
- There is no separate partition key and sort key: the row key *is* the whole ordering.
- Bigtable splits the sorted key space into contiguous ranges called **tablets** and spreads them over the cluster's nodes, **splitting and moving tablets automatically** as they grow or get busy. Because the data itself lives in Google's distributed file system (Colossus), moving a tablet just reassigns which node serves it — no bulk copying.
- Reads are by single row key, by **row key prefix**, or by **row key range** — and a range scan can cover any part of the whole table.
- Transactions are atomic only **within a single row**; there are no joins and no general secondary indexes.

That makes Bigtable **range-sharded**, whereas DynamoDB is **hash-sharded** on the partition key.

> **Q&A — Bigtable or DynamoDB: what does range vs hash sharding change?**
>
> In **DynamoDB**, the partition key is hashed to choose a physical partition, and items sharing a partition key (an *item collection*) are sorted by the sort key. A `Query` must name one partition key; reading "everything between A and B" across keys requires a `Scan`. If you gave every item the *same* partition key to get one global sort order, all traffic would concentrate on one key — an anti-pattern that hits per-partition throughput limits (DynamoDB can split a hot item collection by sort-key range, but it's still a design smell). In **Bigtable**, the whole table is one sorted key space split into ranges, so a single "logical" ordering across all data is the *normal* design, and efficient prefix and range scans work across the entire table. The catch moves elsewhere: if your row keys are **sequential** (start with a timestamp, or an auto-increment ID), all new writes go to the *last* tablet and one node becomes the hotspot. Bigtable row-key design therefore promotes a well-distributed field first (`oven#harbour-03#timestamp`, not `timestamp#oven`), or salts/hashes a prefix. Both systems reward thinking about access patterns up front; they just punish different mistakes. Kleppmann's DDIA chapter 6 compares range and hash partitioning in depth.

Bigtable is provisioned by **nodes** (with autoscaling) and has a meaningful minimum monthly cost, so it's not a hobby-project database; Firestore is serverless and has a free tier.

### Analytics: BigQuery

**BigQuery** is GCP's serverless data warehouse, and often the reason companies adopt GCP. It separates storage (columnar **Capacitor** files on Colossus) from compute (the **Dremel** execution engine, which runs queries on thousands of workers across Google's Jupiter network), and allocates compute in units called **slots**.

> **Q&A — BigQuery or Redshift?**
>
> BigQuery sits between **Athena** and **Redshift** from [the data engineering post](19-data-engineering.md). Like Athena, it's fully serverless — no clusters, no nodes, no distribution keys — and its **on-demand** pricing charges per TiB of data scanned (with a monthly free allowance at the time of writing). Like Redshift, it stores data in its own managed, optimised columnar format with full SQL DML, and offers **capacity pricing** (editions with reserved or autoscaling slots) for predictable heavy use. You tune it with **partitioned tables** (by date or integer range) and **clustered tables** (sorted by up to four columns) — the same "skip data you don't need" principles as Parquet partitioning and Redshift sort keys. Redshift gives more knobs (distribution styles, WLM queues, node types) and fits naturally if your data and tools are on AWS; BigQuery requires less operational thinking. Both can query open-format data in object storage (Redshift Spectrum; BigQuery external and BigLake tables).

---

## Messaging: Pub/Sub ≈ SNS + SQS

On AWS, [messaging](13-messaging-and-events.md) is split into SQS (queues: one consumer group pulls and deletes messages) and SNS (topics: fan-out to many subscribers), and the classic pattern combines them: **SNS topic → several SQS queues → consumers**.

GCP's **Pub/Sub** is a single global service that is *always* that combined pattern:

```
publisher ──► Topic: orders ──┬──► Subscription: kitchen-display   ──► (pull) kitchen app instances
                              ├──► Subscription: send-confirmation ──► (push) Cloud Run service
                              └──► Subscription: orders-to-bq      ──► (BigQuery subscription) table
```

- You **publish** to a **topic**. You can't publish to a queue directly.
- Each **subscription** attached to the topic receives its own copy of every message (fan-out, like SNS).
- Within one subscription, messages are distributed among the subscriber's workers and must be **acknowledged** (like SQS). Unacknowledged messages are redelivered after the **ack deadline** (default 10 seconds, up to 10 minutes; client libraries extend it automatically while you work) — the equivalent of SQS's **visibility timeout**.
- So: **a Pub/Sub subscription is effectively an SQS queue fed by an SNS topic.** That's why creating "a queue" in GCP means creating a topic first. Because Pub/Sub was designed as one system, the topic in front costs nothing extra, whereas on AWS SNS and SQS are separate services you wire together.

Other features mapped to AWS:

| Feature | AWS | Pub/Sub |
|---|---|---|
| Retry limit → dead letters | SQS redrive policy `maxReceiveCount` → DLQ | **Dead-letter topic** with max delivery attempts (5–100) |
| Ordering | SQS FIFO with message group ID | **Ordering keys** (enable message ordering on the subscription) |
| Exactly-once | SQS FIFO deduplication | **Exactly-once delivery** option on pull subscriptions |
| Filtering | SNS subscription filter policies | **Subscription filters** on message attributes |
| Retention | SQS: up to 14 days | Subscription: 7 days by default (configurable); topic retention up to 31 days |
| Replay | Not in SQS (Kinesis can) | **Seek** a subscription to a timestamp or snapshot to replay |
| Direct to warehouse/storage | Firehose | **BigQuery** and **Cloud Storage** subscriptions |

### Push or pull? The better mental model

Instead of "queue vs topic", think about **who initiates delivery**:

- **Push subscription**: Pub/Sub sends each message as an HTTPS POST to an endpoint — typically a Cloud Run service or function — and treats a success response as the ack. When you create a Cloud Run function with a Pub/Sub trigger, Eventarc creates such a push subscription for you, so there *is* a queue in between, automatically. The AWS equivalent is **SNS → SQS → Lambda** (the SQS buffer gives retries and back-pressure). Push suits Cloud Run perfectly because Cloud Run scales on incoming HTTP requests.
- **Pull subscription**: your long-running worker asks for messages. With the client library you register a callback and the library maintains a streaming connection, flow control and lease extension for you:

```python
from google.cloud import pubsub_v1

subscriber = pubsub_v1.SubscriberClient()
path = subscriber.subscription_path("crumb-catering-prod", "kitchen-display")

def handle(message: pubsub_v1.subscriber.message.Message) -> None:
    print("new order:", message.data.decode())
    message.ack()                      # like sqs.delete_message

future = subscriber.subscribe(path, callback=handle)
with subscriber:
    future.result()                    # block forever, processing messages
```

  Pull is the right model for always-running workers on Compute Engine or GKE that want to control their own throughput — the equivalent of an EC2 or ECS worker long-polling SQS. It's a poor fit for request-driven Cloud Run services, which may scale to zero and have no request to keep them alive.

> **Q&A — Pub/Sub or SQS + SNS?**
>
> Conceptually the same building blocks, packaged differently. Pub/Sub = SNS topic + one SQS queue per subscription, in one global service, with push or pull delivery and replay via seek. AWS keeps them separate, which gives more choice (an SQS queue with no topic at all; FIFO everywhere; very long visibility timeouts) at the cost of wiring. When translating an AWS design: each SQS queue becomes a Pub/Sub subscription; each SNS topic becomes a topic; an SQS queue with *no* SNS in front becomes a topic with exactly one subscription. For *task dispatch* with per-queue rate limiting and scheduled delivery (a common SQS use), also look at **Cloud Tasks**. **Eventarc** is GCP's counterpart to EventBridge for routing events between services.

---

## Observability

GCP's operations suite, **Google Cloud Observability**, follows the same mental model as [CloudWatch](16-observability.md): **logs → metrics → alerts → actions**.

- **Cloud Logging** collects logs from almost every GCP service **by default** — Cloud Run, functions, load balancers and GKE write there with no agent or configuration. **Logs Explorer** queries them; the **log router** and **sinks** export logs to BigQuery, Cloud Storage or Pub/Sub (≈ CloudWatch Logs subscription filters/Firehose).
- **Log-based metrics** turn matching log entries into counters or distributions (≈ CloudWatch metric filters).
- **Cloud Monitoring** stores metrics, draws dashboards, runs **uptime checks** (≈ CloudWatch Synthetics, simpler), and evaluates **alerting policies** that notify email, SMS, Slack, PagerDuty, Pub/Sub or webhooks.
- **Cloud Trace** ≈ X-Ray; **Error Reporting** groups exceptions automatically.
- **Cloud Audit Logs** ≈ CloudTrail. Admin Activity audit logs are always on and free; Data Access audit logs are mostly off by default and must be enabled.

---

## Networking: the global VPC

Networking is where GCP differs most structurally from AWS (compare with [Networking and VPC](04-networking-vpc.md)).

| | AWS VPC | GCP VPC |
|---|---|---|
| Scope | One region | **Global** — one network across all regions |
| Subnets | In one AZ | **Regional** — span all zones in a region |
| Internet access | Attach an Internet Gateway; route `0.0.0.0/0` to it in a public subnet's route table | Default route to the internet exists; a VM needs an **external IP** (or Cloud NAT) to use it |
| Route tables | Per subnet | Routes are per network, optionally scoped by network tags |
| Firewalls | **Security groups** on ENIs (stateful, allow-only) + **NACLs** on subnets (stateless) | **VPC firewall rules** (stateful, allow *and* deny, with priorities) targeting instances by **network tag** or **service account**; plus hierarchical firewall policies at org/folder level |
| NAT | NAT gateway (a managed resource per AZ, with per-GB processing fees) | **Cloud NAT** — software-defined, no appliance, configured on a Cloud Router |
| Private access to managed services | Gateway/interface VPC endpoints, PrivateLink | **Private Google Access**, **Private Service Connect** |
| Sharing a network across accounts/projects | VPC sharing via AWS RAM | **Shared VPC** (a host project shares subnets with service projects) |
| Connect networks | VPC peering, Transit Gateway | VPC Network Peering, Network Connectivity Center |
| On-prem links | Direct Connect, Site-to-Site VPN | Cloud Interconnect, Cloud VPN (HA VPN) |

Some consequences:

- **Multi-region is easy inside one network.** A VM in `us-central1` and another in `europe-west1` on the same VPC talk over private IPs on Google's backbone, without peering or transit gateways.
- **Two subnet creation modes.** An **auto mode** network creates one subnet in every region with predefined IP ranges (convenient, but ranges overlap with every other auto-mode network, making peering impossible). A **custom mode** network has only the subnets you define — the right choice for production.
- **The default network.** New projects (unless an org policy prevents it) get a `default` auto-mode network with firewall rules allowing SSH (22), RDP (3389) and ICMP from anywhere, plus all internal traffic. Delete it, or at least delete those rules, in anything serious.
- **Global load balancing.** The global external **Application Load Balancer** gives you one anycast IP address worldwide; Google's edge routes each user to the nearest healthy backend region. On AWS you'd combine regional ALBs with Global Accelerator or CloudFront and Route 53 latency routing. **Cloud CDN** plugs into the same load balancer (≈ CloudFront), and **Cloud DNS** ≈ Route 53.
- **Network service tiers.** Premium Tier (default) carries traffic on Google's private backbone as far as possible; Standard Tier hands it to the public internet sooner, for less money. AWS has no direct equivalent.

> **Q&A — Firewall rules or security groups?**
>
> Both are stateful, but they're attached differently. A **security group** is attached to network interfaces, and rules reference CIDRs or *other security groups* ("allow 5432 from the app tier's SG"). A **GCP firewall rule** is defined on the VPC network and applies to instances selected by **target tags** or **target service accounts** ("allow 5432 to instances with service account `db-sa` from instances with service account `app-sa`"). Targeting by service account is the stronger pattern, because changing an instance's service account requires IAM permission, whereas anyone who can edit an instance can change its tags. GCP firewall rules can also **deny**, and rules are evaluated in **priority** order — more like a stateful NACL than a security group.

**Memorystore** (for Redis, Valkey or Memcached) ≈ ElastiCache, and **Cloud CDN** ≈ CloudFront, apply the [caching](12-caching-and-cdn.md) ideas unchanged.

---

## Data and AI services

| Need | AWS | GCP |
|---|---|---|
| Managed Spark/Hadoop clusters | EMR | **Dataproc** |
| Serverless batch + streaming pipelines | Glue ETL, Managed Service for Apache Flink | **Dataflow** (runs **Apache Beam**, one programming model for batch and streaming) |
| Data catalog, discovery, governance | Glue Data Catalog + Lake Formation (+ DataZone) | **Dataplex** (Universal Catalog, data quality, lineage) |
| Visual ETL | Glue Studio | Cloud Data Fusion |
| CDC from databases | DMS | **Datastream** |
| Managed Airflow | MWAA | **Cloud Composer** |
| Warehouse / serverless SQL | Redshift / Athena | **BigQuery** |
| BI dashboards | QuickSight | **Looker**, Looker Studio |
| ML platform | SageMaker AI | **Vertex AI** |
| Foundation models as a service | Bedrock | Vertex AI (Gemini and partner models) |

---

## The AWS ↔ GCP service map

A reference table to keep at hand:

| Category | AWS | GCP |
|---|---|---|
| Account container | Account (in AWS Organizations) | Project (in folders, in an organization) |
| Geography | Region / Availability Zone | Region / zone |
| Identity | IAM users, roles, policies | Cloud IAM: principals, roles, allow policies |
| Workload identity | IAM role (instance profile, execution role) | Service account |
| Federation for external workloads | IAM OIDC/SAML providers, Roles Anywhere | Workload identity federation |
| Org guardrails | SCPs | Organization policies, deny policies |
| Object storage | S3 | Cloud Storage |
| Block storage | EBS | Persistent Disk / Hyperdisk |
| File storage | EFS | Filestore |
| VMs | EC2 | Compute Engine |
| VM autoscaling | Auto Scaling groups | Managed instance groups |
| Kubernetes | EKS | GKE |
| Serverless functions | Lambda | Cloud Run functions |
| Serverless containers | Fargate (via ECS/EKS), App Runner | Cloud Run |
| Relational DB | RDS | Cloud SQL |
| Cloud-native PostgreSQL | Aurora | AlloyDB |
| Global relational | Aurora DSQL (closest) | Spanner |
| Key-value / wide-column | DynamoDB, Keyspaces | Bigtable |
| Document DB | DynamoDB, DocumentDB | Firestore |
| In-memory cache | ElastiCache | Memorystore |
| Warehouse | Redshift | BigQuery |
| Queue + pub/sub | SQS + SNS | Pub/Sub |
| Event routing | EventBridge | Eventarc |
| Workflow orchestration | Step Functions | Workflows |
| Scheduler | EventBridge Scheduler | Cloud Scheduler |
| Streaming ingestion | Kinesis Data Streams, MSK | Pub/Sub, Managed Service for Apache Kafka |
| Monitoring & logs | CloudWatch | Cloud Monitoring, Cloud Logging |
| Tracing | X-Ray | Cloud Trace |
| Audit | CloudTrail | Cloud Audit Logs |
| Networking | VPC | VPC (global) |
| Load balancing | ELB (ALB/NLB) | Cloud Load Balancing |
| CDN | CloudFront | Cloud CDN |
| DNS | Route 53 | Cloud DNS |
| Dedicated link | Direct Connect | Cloud Interconnect |
| Secrets | Secrets Manager | Secret Manager |
| Keys | KMS | Cloud KMS |
| Container registry | ECR | Artifact Registry |
| CI builds | CodeBuild | Cloud Build |
| Native IaC | CloudFormation (and CDK) | Infrastructure Manager (managed Terraform) |
| ETL | Glue, EMR | Dataflow, Dataproc, Dataplex |
| ML | SageMaker AI, Bedrock | Vertex AI |

Google maintains its own, more exhaustive [comparison page](https://cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison).

---

## Terraform on Google Cloud

[Infrastructure as Code](08-infrastructure-as-code.md) covers Terraform's fundamentals — HCL, providers, resources, `init` / `plan` / `apply` / `destroy`, state and modules — and compares it with CDK and CloudFormation. Here we focus on what's specific to GCP. A quick recap of the trade-off as it applies to multi-cloud:

- **CDK** lets developers write infrastructure in TypeScript, Python and other languages and compiles it to (very verbose) CloudFormation templates, which the **CloudFormation service** then deploys and tracks *inside AWS*. It's AWS-only.
- **Terraform** uses **HCL**, a declarative configuration language — much terser than CloudFormation JSON/YAML, and with expressions, `for_each`, `count`, functions and modules, though not a general-purpose programming language. It works with **any provider**: AWS, Google Cloud, Azure, Kubernetes, Cloudflare, GitHub, Datadog and thousands more. Its workflow resembles CDK's — write config, `plan` (like `cdk diff`), `apply` (like `cdk deploy`) — but there is **no cloud-side service** tracking your resources. Terraform's own **state file** records what it created.

That last point has a direct operational consequence. By default the state is a local `terraform.tfstate` file; lose it and Terraform no longer knows it owns your resources. Never rely on a laptop: store state in a **remote backend** with versioning and locking (below), or use HCP Terraform, or Google's **Infrastructure Manager**, which runs Terraform as a managed GCP service and stores state for you. (Google's older template service, Deployment Manager, is being retired in favour of Infrastructure Manager.)

A licensing note: since version 1.6 (2023), Terraform is distributed under the Business Source License, which is source-available rather than open source. The Linux Foundation's **OpenTofu** is an open-source fork with a compatible language and the same providers; everything in this section works with either.

> **Q&A — Does Terraform make my infrastructure portable across clouds?**
>
> No — this is a common misunderstanding. Terraform makes the *tool and workflow* portable: the same language, plan/apply cycle, state handling, modules and CI pipeline everywhere. But every resource is provider-specific: `aws_s3_bucket` and `google_storage_bucket` have different arguments and different semantics, and nothing translates one into the other. Moving Crumb & Co.'s stack from AWS to GCP with Terraform means *rewriting* the resources — just in a familiar language. Its real multi-cloud value is a single toolchain, and the ability to wire clouds together in one plan (e.g. a GCP service account plus the AWS IAM role it federates into).

### The Google provider

```hcl
terraform {
  required_version = ">= 1.5"
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 7.0"   # pin a major version; check the registry for the current one
    }
  }
}

provider "google" {
  project = var.project_id
  region  = "us-central1"
  zone    = "us-central1-a"

  # Labels are GCP's equivalent of AWS tags; this applies them to every resource that supports labels.
  default_labels = {
    managed-by = "terraform"
    team       = "catering"
  }
}
```

Points worth knowing:

- **Authentication** uses Application Default Credentials: run `gcloud auth application-default login` locally; in CI use workload identity federation. To run with a scoped deployer identity instead of your own, set `impersonate_service_account = "deployer@PROJECT.iam.gserviceaccount.com"` in the provider block.
- **Two providers**: `hashicorp/google` for GA features and `hashicorp/google-beta` for features still in beta. You can use both in one configuration and choose per resource with `provider = google-beta`.
- **Pin versions** with `~>` and commit the generated `.terraform.lock.hcl` so every machine uses the same provider build. Major versions remove or rename arguments, so read the upgrade guide before bumping.
- **APIs must be enabled** — and can be managed as code:

```hcl
resource "google_project_service" "run" {
  service            = "run.googleapis.com"
  disable_on_destroy = false   # don't switch the API off on destroy; other things may use it
}
```

### The IAM resource trio — read this before writing any IAM in Terraform

For almost every GCP resource that has an allow policy, the provider offers three resource types, and mixing them up is the classic way to lock a whole team out of a project:

| Resource | Authority | What it does | Danger |
|---|---|---|---|
| `google_<thing>_iam_policy` | **Authoritative for the whole policy** | Replaces the resource's entire allow policy with exactly what you declare | Removes every binding not in your config — including other people's and Google's service agents' |
| `google_<thing>_iam_binding` | Authoritative **for one role** | Sets the complete member list for one role | Removes members of that role added elsewhere |
| `google_<thing>_iam_member` | **Non-authoritative** | Adds one member to one role; leaves everything else alone | Safest; use by default |

So `google_project_iam_policy` on a project is almost never what you want; `google_project_iam_member` and `google_storage_bucket_iam_member` usually are. Never combine `_iam_policy` with the other two on the same resource — they will fight on every apply.

### Revisiting a classic: a network and a VM

Here is the "hello world" of Terraform on GCP — a VPC network and a small VM — written carefully, with the reasoning in comments:

```hcl
# 1. A VPC network. Custom mode: only the subnets we define exist.
resource "google_compute_network" "vpc" {
  name                    = "crumb-network"
  auto_create_subnetworks = false   # 'true' would create a subnet in every region
}

# 2. A regional subnet (spans all zones in us-central1).
resource "google_compute_subnetwork" "app" {
  name                     = "crumb-app-us-central1"
  region                   = "us-central1"
  network                  = google_compute_network.vpc.id
  ip_cidr_range            = "10.10.0.0/24"
  private_ip_google_access = true   # reach Google APIs without an external IP
}

# 3. Allow SSH only through Identity-Aware Proxy (Google's documented IAP range),
#    and only to instances carrying the 'ssh' tag. No 0.0.0.0/0.
resource "google_compute_firewall" "iap_ssh" {
  name          = "allow-iap-ssh"
  network       = google_compute_network.vpc.id
  direction     = "INGRESS"
  source_ranges = ["35.235.240.0/20"]
  target_tags   = ["ssh"]
  allow {
    protocol = "tcp"
    ports    = ["22"]
  }
}

# 4. A dedicated, permission-less identity for the VM (instead of the default service account).
resource "google_service_account" "vm" {
  account_id   = "crumb-vm"
  display_name = "Crumb demo VM"
}

# 5. The VM.
resource "google_compute_instance" "vm" {
  name         = "crumb-vm"
  machine_type = "e2-micro"   # free-tier eligible in some US regions
  zone         = "us-central1-a"
  tags         = ["ssh"]

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-12"   # image family: always the latest Debian 12
      size  = 10
      type  = "pd-standard"
    }
  }

  network_interface {
    subnetwork = google_compute_subnetwork.app.id
    # No access_config block → no external IP. Adding an empty `access_config {}`
    # would give the VM an ephemeral public IP (which is billed and exposed).
  }

  service_account {
    email  = google_service_account.vm.email
    scopes = ["cloud-platform"]   # let IAM, not legacy scopes, decide access
  }

  shielded_instance_config {
    enable_secure_boot = true
  }
}
```

Connect with `gcloud compute ssh crumb-vm --zone us-central1-a --tunnel-through-iap` — no public IP, no open port 22 to the world, the same posture as SSM Session Manager on AWS. (If the VM needs outbound internet for package updates, add Cloud NAT via `google_compute_router` and `google_compute_router_nat`.)

### Remote state on Cloud Storage

```hcl
terraform {
  backend "gcs" {
    bucket = "crumb-tfstate-prod"   # create this bucket once, by hand or in a bootstrap config
    prefix = "catering/app"         # one prefix per stack/environment
  }
}
```

The GCS backend supports **state locking** natively, so two engineers can't apply at once. Turn on **object versioning** on the state bucket so you can recover an earlier state, restrict access to the deployer identity (state files can contain secrets), and use one prefix (or bucket) per environment. On AWS the equivalent is the S3 backend, which can now lock with an S3 lock file (`use_lockfile = true`) rather than requiring a DynamoDB table.

---

## Hands-on lab: a Cloud Run function with least privilege, deployed by Terraform

We'll reproduce on GCP the first feature Crumb & Co. ever built: a function that lists the cake photos in a bucket. Terraform will create the bucket, a few sample objects, a **dedicated service account**, and a **Cloud Run function** (Python) that runs as it. We'll deploy it *without* storage permissions, watch it fail with 403, then add one IAM binding and watch it succeed — the GCP equivalent of granting a Lambda role `s3:ListBucket`.

**What you need**

- A Google Cloud account with a **billing account**. New customers typically get free trial credits, and everything here stays within the **Always Free** limits at the time of writing (Cloud Run requests and compute, Cloud Build minutes, Cloud Storage in `us-central1`, Artifact Registry storage). Google requires billing to be enabled even for free usage.
- The `gcloud` CLI and Terraform ≥ 1.5 (or OpenTofu).
- About 20 minutes.

> **Cost note.** Expect **$0** if you stay within free-tier limits and run the clean-up step. To be safe, create a budget with alerts (Step 1). Like AWS budgets, GCP budgets *alert*; they don't stop spending.

### Step 1: Create an isolated project

Using a fresh project makes clean-up trivial: delete the project and everything inside goes with it.

```bash
gcloud auth login                          # for the gcloud CLI
gcloud auth application-default login      # for Terraform (ADC)

export PROJECT_ID="crumb-gcp-lab-$RANDOM"  # must be globally unique
gcloud projects create "$PROJECT_ID" --name="Crumb GCP lab"

gcloud billing accounts list               # note your billing account ID
export BILLING_ACCOUNT="XXXXXX-XXXXXX-XXXXXX"
gcloud billing projects link "$PROJECT_ID" --billing-account="$BILLING_ACCOUNT"

gcloud config set project "$PROJECT_ID"
gcloud auth application-default set-quota-project "$PROJECT_ID"
```

Optionally create a budget in the console (**Billing → Budgets & alerts**) for, say, $5 with alerts at 50% and 100%.

### Step 2: Write the function

```bash
mkdir -p crumb-gcp-lab/function && cd crumb-gcp-lab
```

`function/main.py`:

```python
import os

import functions_framework
from flask import jsonify
from google.api_core.exceptions import Forbidden
from google.cloud import storage

# Created once per instance and reused across requests (like initialising
# a boto3 client outside the Lambda handler).
client = storage.Client()
BUCKET = os.environ["BUCKET_NAME"]


@functions_framework.http
def list_photos(request):
    try:
        names = [blob.name for blob in client.list_blobs(BUCKET)]
        return jsonify({"bucket": BUCKET, "objects": names, "count": len(names)}), 200
    except Forbidden as e:
        # Surfacing the message is fine for a lab; don't leak details in production.
        return jsonify({"error": "forbidden", "detail": e.message}), 403
```

`function/requirements.txt`:

```text
functions-framework==3.*
google-cloud-storage>=2.16,<4
```

No layers, no packaging step: Cloud Build installs these when it builds the function.

### Step 3: Write the Terraform configuration

`main.tf`:

```hcl
terraform {
  required_version = ">= 1.5"
  required_providers {
    google  = { source = "hashicorp/google", version = "~> 7.0" }
    archive = { source = "hashicorp/archive", version = "~> 2.4" }
  }
}

variable "project_id" {
  type = string
}

variable "region" {
  type    = string
  default = "us-central1"
}

variable "grant_read" {
  description = "Bind storage read access for the function's service account?"
  type        = bool
  default     = false
}

provider "google" {
  project        = var.project_id
  region         = var.region
  default_labels = { app = "crumb-photos", managed-by = "terraform" }
}

# --- APIs ---------------------------------------------------------------
locals {
  apis = [
    "cloudfunctions.googleapis.com",
    "run.googleapis.com",
    "cloudbuild.googleapis.com",
    "artifactregistry.googleapis.com",
    "storage.googleapis.com",
    "iam.googleapis.com",
  ]
}

resource "google_project_service" "apis" {
  for_each           = toset(local.apis)
  service            = each.value
  disable_on_destroy = false
}

# --- The photo bucket, with a few sample objects ------------------------
resource "google_storage_bucket" "photos" {
  name                        = "${var.project_id}-cake-photos"
  location                    = "US-CENTRAL1"
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"
  force_destroy               = true # lab only: allow destroy with objects inside
  depends_on                  = [google_project_service.apis]
}

resource "google_storage_bucket_object" "samples" {
  for_each = toset(["chocolate-fudge.jpg", "lemon-drizzle.jpg", "red-velvet.jpg"])
  bucket   = google_storage_bucket.photos.name
  name     = "uploads/${each.value}"
  content  = "placeholder image for ${each.value}"
}

# --- Function source: zip it and upload to a source bucket -------------
data "archive_file" "fn" {
  type        = "zip"
  source_dir  = "${path.module}/function"
  output_path = "${path.module}/build/function.zip"
}

resource "google_storage_bucket" "source" {
  name                        = "${var.project_id}-fn-source"
  location                    = "US-CENTRAL1"
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"
  force_destroy               = true
  depends_on                  = [google_project_service.apis]
}

resource "google_storage_bucket_object" "fn_zip" {
  # The hash in the name forces a redeploy whenever the code changes.
  name   = "list-photos-${data.archive_file.fn.output_md5}.zip"
  bucket = google_storage_bucket.source.name
  source = data.archive_file.fn.output_path
}

# --- A dedicated identity for the function ------------------------------
resource "google_service_account" "fn" {
  account_id   = "list-photos-fn"
  display_name = "Runtime identity for the list-photos function"
  depends_on   = [google_project_service.apis]
}

# The ONLY permission it gets: read objects in the photo bucket.
# Non-authoritative (_iam_member), scoped to one bucket, toggled by a variable.
resource "google_storage_bucket_iam_member" "fn_reads_photos" {
  count  = var.grant_read ? 1 : 0
  bucket = google_storage_bucket.photos.name
  role   = "roles/storage.objectViewer"
  member = "serviceAccount:${google_service_account.fn.email}"
}

# --- The Cloud Run function ---------------------------------------------
resource "google_cloudfunctions2_function" "list_photos" {
  name     = "list-cake-photos"
  location = var.region

  build_config {
    runtime     = "python312"
    entry_point = "list_photos"
    source {
      storage_source {
        bucket = google_storage_bucket.source.name
        object = google_storage_bucket_object.fn_zip.name
      }
    }
  }

  service_config {
    available_memory      = "256M"
    timeout_seconds       = 30
    max_instance_count    = 2 # cap scale-out: a cheap safety net
    service_account_email = google_service_account.fn.email
    environment_variables = {
      BUCKET_NAME = google_storage_bucket.photos.name
    }
  }

  depends_on = [google_project_service.apis]
}

output "function_url" {
  value = google_cloudfunctions2_function.list_photos.service_config[0].uri
}

output "photos_bucket" {
  value = google_storage_bucket.photos.name
}
```

Things to notice, from an AWS perspective:

- `google_project_service` is the "enable APIs" step that has no AWS counterpart.
- `service_account_email` is the equivalent of a Lambda **execution role**. Leaving it out would fall back to the default compute service account — exactly what we're avoiding.
- The IAM grant is made **on the bucket**, naming the service account — the resource-centric model in action.
- The function is **private by default**: invoking it requires an identity with `roles/run.invoker` (as project Owner, you have it). Making it public would mean binding `roles/run.invoker` to `allUsers` — don't, unless you mean it.

### Step 4: Deploy without the permission

```bash
terraform init
terraform apply -var "project_id=$PROJECT_ID"
```

Review the plan and type `yes`. The first apply takes a few minutes: enabling APIs, then Cloud Build building your function into a container image stored in Artifact Registry. If it fails with an error saying a just-created service account or API "does not exist" or "has not been used in project", wait a minute and run `apply` again — enabling APIs and creating identities is eventually consistent.

> **If the build fails with a permissions error**: in some newer projects, Cloud Build runs as the Compute Engine default service account and, due to the organization policy that blocks automatic Editor grants, that account lacks build permissions. Grant it the builder role, then re-apply:
>
> ```bash
> PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')
> gcloud projects add-iam-policy-binding "$PROJECT_ID" \
>   --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
>   --role="roles/cloudbuild.builds.builder"
> ```

### Step 5: Call it and watch least privilege work

```bash
URL=$(terraform output -raw function_url)
curl -s -H "Authorization: Bearer $(gcloud auth print-identity-token)" "$URL"
```

You should get:

```json
{"detail": "... does not have storage.objects.list access to the Google Cloud Storage bucket ...", "error": "forbidden"}
```

The function runs as `list-photos-fn`, which has no roles at all. Exactly like a Lambda function whose execution role lacks `s3:ListBucket`.

Inspect the bucket's allow policy to see who *does* have access:

```bash
gcloud storage buckets get-iam-policy "gs://$(terraform output -raw photos_bucket)"
```

You'll see the convenience bindings that every bucket gets (project owners/editors/viewers via `projectOwner:`, `projectEditor:` and `projectViewer:` principals) and nothing for our service account.

### Step 6: Grant the role and try again

```bash
terraform apply -var "project_id=$PROJECT_ID" -var "grant_read=true"
```

The plan should show exactly **one** resource to add: the IAM member. After applying, wait about a minute (IAM changes usually propagate within seconds, but can take a few minutes) and call the function again:

```bash
curl -s -H "Authorization: Bearer $(gcloud auth print-identity-token)" "$URL"
```

```json
{"bucket": "crumb-gcp-lab-12345-cake-photos", "count": 3, "objects": ["uploads/chocolate-fudge.jpg", "uploads/lemon-drizzle.jpg", "uploads/red-velvet.jpg"]}
```

### Step 7: Look around

- **Logs**: `gcloud functions logs read list-cake-photos --region us-central1 --gen2`, or Logs Explorer in the console. Nothing was configured — logging is on by default.
- **It's a Cloud Run service**: `gcloud run services list --region us-central1` shows `list-cake-photos`. Open it in the console to see revisions, concurrency settings and metrics.
- **The built image**: `gcloud artifacts repositories list --location us-central1` shows the `gcf-artifacts` repository Cloud Build created.

### Step 8: Clean up

1. Destroy what Terraform created:

   ```bash
   terraform destroy -var "project_id=$PROJECT_ID"
   ```

2. Remove what the platform created on your behalf (Terraform doesn't own these): the Artifact Registry repository holding the built image, and any buckets Cloud Functions created for sources.

   ```bash
   gcloud artifacts repositories delete gcf-artifacts --location=us-central1 --quiet
   gcloud storage ls     # delete any remaining gcf-* buckets with: gcloud storage rm -r gs://BUCKET_NAME
   ```

3. The most thorough option — and the recommended one for a lab project — is to **delete the whole project**, which shuts down every resource in it:

   ```bash
   gcloud projects delete "$PROJECT_ID"
   ```

   The project enters a 30-day pending-deletion state (recoverable with `gcloud projects undelete`) and stops incurring charges.

4. Delete the local state and build directory: `rm -rf .terraform terraform.tfstate* build/`.

---

## Multi-cloud: when, why and how

With GCP mapped onto AWS, we can tackle the strategic question Crumb & Co. now faces.

### Terminology

- **Multi-cloud**: using two or more public cloud providers.
- **Hybrid cloud**: combining a public cloud with your own data centres.
- Within multi-cloud, a key distinction is **workload-per-cloud** (each system lives in one cloud, chosen for its fit) versus **one workload spread across clouds** (the same application running active-active in two providers). The first is common and manageable; the second is rare and expensive.

### Good reasons to go multi-cloud

| Reason | Example |
|---|---|
| **Best-of-breed services** | BigQuery for analytics, Vertex AI for a particular model, while the core app stays on AWS |
| **Mergers and acquisitions** | Crumb & Co.'s acquired catering business already runs on GCP; migrating may not be worth it soon |
| **Customer or market requirements** | A B2B SaaS deploys into whichever cloud each enterprise customer uses |
| **Regulation and sovereignty** | Some regulators expect a credible exit plan from a single provider, or data residency in a region only one provider serves |
| **Commercial leverage** | Credible alternatives strengthen pricing negotiations |

### The costs people underestimate

- **Lowest common denominator.** If you insist on portability, you can only use features every cloud has — giving up DynamoDB, Lambda event sources, BigQuery, Spanner. Abstraction layers (Kubernetes everywhere, self-managed databases) add operational work that managed services would have done for you.
- **Data egress.** Moving data *out* of a cloud costs money per GB (inbound is generally free). An architecture that constantly shuttles data between AWS and GCP pays egress on every byte and adds internet latency. Keep compute next to its data.
- **Two of everything.** Two IAM models (with the inverted semantics above), two network models, two sets of monitoring, billing, security tooling, compliance evidence, and on-call runbooks. Skills dilute; most engineers become deep in one cloud and shallow in the other.
- **Security surface.** Cross-cloud trust relationships, duplicated secrets and inconsistent guardrails are where breaches happen.
- **Resilience is rarely better.** Failing over a whole application between providers is far harder than between regions of one provider, and rarely tested enough to work when needed.

> **Q&A — Multi-cloud or multi-region for resilience?**
>
> For almost every organisation, **multi-region within one cloud** is the better resilience investment. Regions are designed as independent failure domains; the same services, IAM, IaC and tooling work in each; and data replication features (DynamoDB global tables, Aurora Global Database, S3 Cross-Region Replication, multi-region GCS buckets, Spanner multi-region) are built in. Provider-wide outages do happen — usually in global control planes such as IAM or DNS — but the engineering cost of active-active across providers is enormous, and the failover path rots unless it's exercised constantly. Choose multi-cloud for business reasons (best-of-breed, acquisitions, customers, regulation), and multi-region for availability.

### Making multi-cloud work

If you are multi-cloud — by choice or by acquisition — these practices keep it sane:

1. **One IaC toolchain.** Terraform (or OpenTofu) for both clouds, the same module conventions, the same CI pipeline and review process, remote state per environment.
2. **Keyless cross-cloud identity.** Never copy long-lived keys between clouds. For a GCP workload that must call AWS, use AWS **`AssumeRoleWithWebIdentity`** with Google-issued OIDC identity tokens (the AWS role's trust policy trusts `accounts.google.com` and a specific service account's unique ID). For an AWS workload that must call GCP, use GCP **workload identity federation** with an AWS provider, which accepts signed AWS credentials and returns short-lived GCP tokens. For humans, federate both clouds to one identity provider (Okta, Entra ID, or Google Workspace with SAML into IAM Identity Center).
3. **Private, encrypted connectivity** where traffic is significant: HA VPN between AWS Site-to-Site VPN and GCP Cloud VPN, or dedicated links (Direct Connect and Cloud Interconnect — including Google's Cross-Cloud Interconnect — via a colocation partner).
4. **Portable building blocks where cheap**: containers (ECS/EKS ↔ Cloud Run/GKE), PostgreSQL (Aurora ↔ AlloyDB/Cloud SQL), open table formats (Iceberg readable by Athena, Redshift and BigQuery), OpenTelemetry for traces and metrics.
5. **Central visibility**: aggregate logs and security findings into one place, and track costs per cloud with consistent tags/labels.
6. **Put data and compute together.** Decide which cloud is the system of record for each dataset; replicate deliberately (batch exports, CDC) rather than querying across clouds.

### What Crumb & Co. decides

- The **ordering platform stays on AWS**: it's mature, built with CDK, and depends on DynamoDB, Lambda and Step Functions.
- The **catering system stays on GCP for now**, brought under Terraform, its default service accounts replaced with dedicated ones, its default network removed, and a migration evaluated after a year.
- **Analytics goes to BigQuery** because the team knows it: a nightly job exports curated order data from the S3 lake as Parquet into Cloud Storage and loads it into BigQuery — one deliberate, batched egress flow rather than chatty cross-cloud queries. The job authenticates to AWS with workload identity, no keys.
- **One Terraform pipeline** deploys the GCP side; CDK continues on AWS. Both report into one on-call rotation with shared runbooks.

That's a pragmatic multi-cloud architecture: each workload in one cloud, a small number of well-defined, secured connections between them.

---

## Production practice on GCP — a checklist for AWS engineers

- **Hierarchy first**: organization → folders per business unit/environment → one project per app per environment. Apply org policies early (disable service account key creation, restrict resource locations, skip default network creation, require uniform bucket-level access, disable external IPs on VMs where possible).
- **Groups, not users**: bind roles to Google groups; give humans predefined roles, not Owner/Editor.
- **One service account per workload**, granted narrow predefined roles on specific resources. No service account keys; impersonation for humans and CI; workload identity federation for anything outside GCP.
- **Terraform IAM hygiene**: prefer `_iam_member`; never `google_project_iam_policy` unless you truly intend to own the whole policy.
- **Networks**: custom-mode VPCs, no default network, firewall rules targeting service accounts, Cloud NAT instead of external IPs, Private Google Access, IAP for SSH.
- **Storage**: uniform bucket-level access, public access prevention enforced, lifecycle rules, CMEK via Cloud KMS where required.
- **Observability**: alerting policies on error rates and latency, log sinks to BigQuery for long-term analysis, Data Access audit logs enabled for sensitive services.
- **Cost**: budgets and alerts per project, labels for cost allocation, billing export to BigQuery for analysis, `max_instance_count` on Cloud Run to bound runaway scaling, committed use discounts for steady VMs.

---

## How this connects to the rest of the series

Every service in this post has an AWS counterpart covered earlier: [IAM](02-iam.md), [S3/EBS/EFS](03-storage-s3-ebs-efs.md), [VPC](04-networking-vpc.md), [EC2](05-compute-ec2.md), [containers](06-containers.md), [Lambda](07-serverless-and-microservices.md), [RDS](09-relational-databases-rds.md), [DynamoDB](10-nosql-dynamodb.md), [distributed data](11-distributed-data.md), [caching](12-caching-and-cdn.md), [messaging](13-messaging-and-events.md), [observability](16-observability.md), [security](18-security-in-depth.md) and [data engineering](19-data-engineering.md). Terraform's foundations are in [Infrastructure as Code](08-infrastructure-as-code.md), and [the capstone](21-capstone-well-architected.md) revisits the multi-cloud decision through the lens of the Well-Architected Framework.

---

## References

Google Cloud documentation:

- [Compare AWS and Azure services to Google Cloud](https://cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)
- [Resource hierarchy](https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
- [IAM overview](https://cloud.google.com/iam/docs/overview)
- [Roles and permissions](https://cloud.google.com/iam/docs/roles-overview)
- [Service accounts overview](https://cloud.google.com/iam/docs/service-account-overview)
- [Service account impersonation](https://cloud.google.com/iam/docs/service-account-impersonation)
- [Workload identity federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [How Application Default Credentials works](https://cloud.google.com/docs/authentication/application-default-credentials)
- [Cloud Storage classes](https://cloud.google.com/storage/docs/storage-classes)
- [Cloud Run documentation](https://cloud.google.com/run/docs)
- [Cloud Run functions documentation](https://cloud.google.com/functions/docs)
- [Bigtable schema design best practices](https://cloud.google.com/bigtable/docs/schema-design)
- [Pub/Sub overview](https://cloud.google.com/pubsub/docs/overview)
- [VPC networks](https://cloud.google.com/vpc/docs/vpc)
- [VPC firewall rules](https://cloud.google.com/firewall/docs/firewalls)
- [Google Cloud free program](https://cloud.google.com/free/docs/free-cloud-features)

Terraform:

- [Google provider documentation (Terraform Registry)](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [Backend type: gcs](https://developer.hashicorp.com/terraform/language/backend/gcs)
- [OpenTofu](https://opentofu.org/docs/)

AWS documentation:

- [Overview of Amazon Web Services (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)
- [AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)

Books:

- Martin Kleppmann, *Designing Data-Intensive Applications*: chapter 6 (partitioning by key range vs hash — Bigtable vs DynamoDB), chapter 9 (consistency and consensus — the problem Spanner's TrueTime addresses), chapter 11 (stream processing and message brokers — Pub/Sub, SQS, Kinesis).
