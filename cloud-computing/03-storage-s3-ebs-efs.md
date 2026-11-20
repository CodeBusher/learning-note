# Cloud Storage on AWS: S3, EBS and EFS from First Principles

This post is for developers who have never stored a byte on AWS. We start with how storage works on your own laptop, use that to explain the three kinds of cloud storage (block, file and object), and then go deep on **Amazon S3**, the default storage of the cloud: how it's built, what it guarantees, what it costs, and how to use it safely. We finish with **EBS**, **EFS** and instance store, and a decision guide. By the end you'll be able to pick the right storage for a workload, design an S3 layout that scales, and run the everyday S3 operations from the CLI and Python.

## TL;DR

- Cloud storage comes in three shapes: **block** (a raw virtual disk: EBS), **file** (a shared hierarchical file system: EFS/FSx) and **object** (a giant key→bytes map over HTTP: S3). Most cloud data lives in object storage.
- S3 has a **flat namespace**: a bucket plus a key. "Folders" are just key prefixes shown with `/`. That flatness is what lets S3 scale to trillions of objects, at the cost of no in-place edits, no real directories and higher per-request latency than a local disk.
- S3 is **strongly consistent** for reads after writes, lists and deletes (since December 2020), is designed for **11 nines of durability**, and scales throughput per **prefix** (at least 3,500 writes and 5,500 reads per second per prefix, more with more prefixes).
- Cost is driven by **storage class** × size × time, plus **requests** and **data transfer out**. Use lifecycle rules (or Intelligent-Tiering) to move cold data to cheaper classes, and remember the minimum storage durations and retrieval fees of the colder classes.
- Security defaults are good now: **Block Public Access** is on, ACLs are off, and every object is encrypted (SSE-S3) by default. Grant access with IAM and bucket policies; share single objects with **presigned URLs**, never by making a bucket public.
- **EBS** is a network-attached disk for one EC2 instance in one Availability Zone; snapshot it for backup. **Instance store** is fast but vanishes when the instance stops. **EFS** is an NFS file system many instances (and Lambda functions) can mount at once, across AZs.
- Rule of thumb: structured data → a database; write-once-read-many blobs → S3; needs POSIX file semantics shared by many machines → EFS; a disk for one server (or a self-managed database) → EBS.

---

## The problem: where does the data go?

Every application keeps data somewhere. On a laptop the answer is easy: the file system. In the cloud, there are a dozen storage services, and picking the wrong one is expensive in money, latency or both.

We'll use the running example of this series: **Crumb & Co.**, a bakery that takes custom cake orders online, where customers upload a photo of the cake they want and bakers see the list. That one feature already needs three different kinds of storage:

- **Cake photos**: millions over the years, written once, read a few times, never edited. Some must be kept for years for disputes.
- **The order-management server's disk**: the operating system and a PostgreSQL database the bakery's first developer installed on a virtual server.
- **Shared recipe PDFs and label templates** that several web servers need to read and occasionally update, through ordinary file paths.

These three map neatly onto **object**, **block** and **file** storage. To see why, start at the bottom: your laptop.

## Storage from zero: how your laptop stores a file

### Disks are block devices

A hard drive or SSD doesn't know what a "file" is. It exposes a long array of fixed-size **blocks** (also called sectors), each with a number: block 0, block 1, … block 500,000,000. The only operations are "read block *n*" and "write these bytes to block *n*". This interface is called a **block device**.

On Linux, a **block device driver** presents the physical disk as something like `/dev/nvme0n1`. The disk's sectors are typically 512 bytes or 4 KiB, and the file systems on top usually work in 4 KiB blocks.

Almost nobody talks to the block device directly. Only two kinds of software do:

1. **File systems** (ext4, XFS, NTFS, APFS), which turn the block array into files and folders.
2. **Databases** that want precise control over how their pages land on disk.

### File systems add names and hierarchy

A **file system** is a data structure written onto the blocks. It keeps:

- **Inodes** (or equivalents): a record per file with its size, owner, permissions, timestamps and *which blocks hold its content*.
- **Directories**: special files whose content is a table mapping child names to inodes.

When you open `/courses/cs/notes.txt`, the file system reads the root directory `/` to find the inode of `courses`, reads `courses` to find `cs`, reads `cs` to find `notes.txt`, and finally reads the blocks listed in that file's inode. That's one lookup per path component, which sounds slow, but the operating system keeps recently used directory entries and inodes cached in memory (the **dentry cache** and **page cache** on Linux), so most lookups never touch the disk.

Because directories are real objects in a file system, they have properties of their own: permissions, owners, timestamps. You can give one team access to `/projects/a` and another to `/projects/b`. Files also support **random writes**: change bytes 1,000–1,010 of a 1 GB file without rewriting the rest.

So your laptop has *two* layers of storage: a block layer (the disk) and a file layer (the file system on top). Cloud providers sell both layers as separate services, plus a third kind that's rare on laptops.

## The three shapes of cloud storage

| | **Block storage** | **File storage** | **Object storage** |
|---|---|---|---|
| What you get | A raw virtual disk | A mounted, shared file system | A key → bytes store over HTTP |
| Interface | Read/write numbered blocks (you format it) | POSIX: `open`, `read`, `seek`, `write`, `rename`, locks | HTTP API: `PUT`, `GET`, `DELETE`, `LIST` |
| AWS service | **EBS** (Elastic Block Store); instance store | **EFS** (Elastic File System), **FSx** family | **S3** (Simple Storage Service) |
| GCP / Azure equivalent | Persistent Disk / Managed Disks | Filestore / Azure Files | Cloud Storage / Blob Storage |
| Who attaches | Usually one server at a time | Many servers at once | Anyone with credentials, from anywhere |
| Edit in place | Yes | Yes | No: replace the whole object |
| Scale | Up to tens of TiB per volume | Petabytes | Effectively unlimited |
| Typical latency | Sub-millisecond | Low single-digit ms | Tens of ms for the first byte (single-digit ms for S3 Express One Zone) |

Cloud block and file storage are very much like your laptop's disk and file system, except they live on remote servers run by AWS and reach you over the network. **Object storage** (also called **blob storage**, "binary large object", Azure's name for it) is the cloud's specialty, and it's the default place cloud applications put data. So that's where we'll spend most of this post.

> **Q&A — Block, file or object: what's the actual difference?**
>
> It's about *what unit you address* and *what you can do to it*.
>
> | | Address | Smallest change | Shared by many machines? |
> |---|---|---|---|
> | Block | Volume + block number | One block | Rarely (needs a cluster file system) |
> | File | Path like `/recipes/lemon.pdf` | A byte range inside a file | Yes, via a network file protocol (NFS/SMB) |
> | Object | Bucket + key like `photos/42.jpg` | The whole object | Yes, via HTTP |
>
> A useful mental model: block storage is a *disk*, file storage is a *shared drive*, object storage is a *web service that stores bytes*. A file system can even be built on top of block storage (that's what your laptop does), and AWS builds S3 on top of its own internal storage layers. The categories describe the interface you get, not the hardware underneath.

---

## Amazon S3 from zero

### Buckets, objects and keys

**Amazon S3** stores **objects** in **buckets**.

- An **object** is any sequence of bytes (a cake photo, a CSV of sales, a video, a log file, a 40 GB database backup) plus some **metadata**. "Object" here has nothing to do with object-oriented programming; it's just the name.
- A **key** is the object's identifier: a string up to 1,024 bytes of UTF-8. Think of S3 as a gigantic hash map: key → object.
- A **bucket** is a named container of objects. Grouping objects into buckets means you configure common settings (access control, encryption, versioning, lifecycle, region) once on the bucket instead of on each object.

Some facts about buckets that surprise beginners:

- **Bucket names are global.** General purpose bucket names share a single namespace across all AWS accounts in a partition. If someone, anywhere, already owns `cake-photos`, you can't have it. Names are 3–63 characters of lowercase letters, digits, dots and hyphens. A common convention is `company-purpose-accountid-region`, e.g. `crumb-cake-photos-123456789012-us-east-1`.
- **A bucket lives in exactly one region**, chosen at creation. The data never leaves that region unless you copy it out (for example with replication).
- **Bucket counts are limited per account** (at the time of writing, 10,000 general purpose buckets by default, raisable by request). That's plenty for "one bucket per purpose", but not for "one bucket per customer". Use prefixes for that.
- **Object sizes** range from 0 bytes up to a very large maximum (5 TB for most of S3's history; AWS raised it to 50 TB in late 2025, so check the [current limit](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)). A single `PUT` request can upload at most 5 GB; anything bigger must use multipart upload.

Every object is addressable by a URL. For a bucket `crumb-cake-photos` in `us-east-1` and key `orders/2026/11/1042/cake.jpg`:

```
https://crumb-cake-photos.s3.us-east-1.amazonaws.com/orders/2026/11/1042/cake.jpg
s3://crumb-cake-photos/orders/2026/11/1042/cake.jpg        ← the form the CLI and many tools use
arn:aws:s3:::crumb-cake-photos/orders/2026/11/1042/cake.jpg ← the ARN, used in IAM policies
```

Having a URL doesn't mean the object is public. Without permission, that URL returns `403 Access Denied`.

### The key is the whole path

When you create a "folder" `orders` in the S3 console and upload `cake.jpg` into it, the object's key is not `cake.jpg`. It's `orders/cake.jpg`. The official definition: **the key is the full path of the object relative to the bucket**, not including the bucket name. There's no separate "name" field. The slash is just a character in the key.

### Folders are an illusion: the flat namespace

In a file system, folders are real things with their own permissions and size. In S3, **there are only buckets and keys**. Internally, it doesn't matter whether your key is `cake.jpg` or `a/b/c/d/e/f/cake.jpg`; it's always two levels: bucket, then key. This is what people mean when they say **file storage is hierarchical and object storage has a flat namespace**. (A **namespace** is just a set of names in which no two may be the same: inside a bucket, every key is unique.)

So how does the console show folders? Two mechanisms:

1. **Prefix + delimiter listing.** The `ListObjectsV2` API accepts a `Prefix` and a `Delimiter`. Ask for prefix `orders/2026/` with delimiter `/`, and S3 returns the objects directly "in" that folder plus a list of **CommonPrefixes** (`orders/2026/10/`, `orders/2026/11/`), which the console draws as subfolders. It's string matching on keys, not a directory lookup.
2. **Zero-byte placeholder objects.** When you click "Create folder" on an empty location, the console writes an empty object whose key ends in `/` (e.g. `orders/`) so the folder shows up before anything is in it.

```
What the console shows             What S3 actually stores (bucket: crumb-cake-photos)
──────────────────────             ───────────────────────────────────────────────────
orders/                            key: orders/                         (0 bytes, placeholder)
  2026/                            key: orders/2026/11/1042/cake.jpg    (2.1 MB)
    11/                            key: orders/2026/11/1042/notes.txt   (300 B)
      1042/                        key: orders/2026/11/1043/cake.png    (3.4 MB)
        cake.jpg
        notes.txt
      1043/
        cake.png
```

The flat namespace has real consequences:

- **"Folder size" is expensive.** A file system can keep a running total per directory. S3 must list every key with that prefix (1,000 keys per page) and sum the sizes. For large buckets, use **S3 Inventory** (a scheduled CSV/Parquet listing of all objects) or **S3 Storage Lens** (aggregated metrics dashboards) instead of listing.
- **Renaming a folder is expensive.** There is no rename. "Moving" `orders/` to `archive/orders/` means copying every object to a new key and deleting the old one. With a million objects, that's two million requests.
- **Folders don't have their own settings.** You can't set an owner or a timestamp on `orders/2026/`. You *can*, however, write policies that match a prefix, which covers most real needs (see the Q&A below).

> **Q&A — Can different "folders" have different permissions?**
>
> Yes, but not because folders are real. Permissions in S3 are expressed in policies whose `Resource` can be a key *pattern*. A bucket policy statement with `"Resource": "arn:aws:s3:::crumb-docs/public-menu/*"` applies to every key starting with `public-menu/`, while another statement can cover `arn:aws:s3:::crumb-docs/finance/*`. For listing, the condition key `s3:prefix` controls which prefixes a principal may list. For many teams sharing one bucket, **S3 Access Points** give each team its own named endpoint with its own policy, typically scoped to a prefix.
>
> What you *can't* do is attach a permission to a folder object and have it inherit down, the way a file system ACL does. It's pattern matching on key strings, evaluated per request. In a file system, sharing `d1/f2` with one group and `d2/*` with another is natural; in S3 you express the same thing as two prefix rules.

### Why would anyone choose the "less capable" storage?

Object storage is missing real directories, in-place edits and some speed. Yet it's the default storage of the cloud. Three reasons:

1. **Most cloud storage is "dump lots of data, read it later."** Backups, logs, user uploads, images and video, sensor readings (imagine one object per smart speaker per minute), transaction records (one object per order), data-lake files for analytics, build artifacts, static websites. None of these need directory permissions or random writes. They need cheap, durable, effectively infinite capacity.
2. **It has features file systems traditionally didn't**: an HTTP API reachable from anywhere, per-object metadata, versioning, lifecycle tiering across storage classes, event notifications, cross-region replication, presigned URLs. (A file system *could* implement many of these; historically most didn't.)
3. **It scales almost without limit**, precisely because it has no hierarchy to keep consistent. To see why, look under the hood.

## How S3 works under the hood

AWS doesn't publish S3's full internal design, but the general architecture of large object stores is well understood (Google's Colossus, the file system under Google Cloud Storage, is publicly described; S3 engineers have also talked about their design in conference talks). The shape is:

```mermaid
flowchart LR
    C[Client<br/>HTTP PUT / GET] --> FE[Front-end fleet<br/>auth, routing, request handling]
    FE --> IDX[(Index / metadata<br/>distributed key-value store<br/>key → version → chunk locations)]
    FE --> ST[Storage fleet<br/>chunks on many disks<br/>across 3+ AZs]
    IDX -.points to.-> ST
```

1. **Front ends** receive HTTP requests, authenticate the signature, check permissions and route the request.
2. A **metadata index** (a distributed key-value store, partitioned across many machines) maps each key (and version) to where its data lives.
3. The **storage layer** splits object data into chunks, adds redundancy (replicas or **erasure coding**, which stores data plus parity pieces so the object can be rebuilt even if several pieces are lost), and spreads them across many disks in multiple Availability Zones.

A `GET` therefore does (1) a lookup in the index by key to find the chunk locations, then (2) reads the chunks in parallel from the storage layer and streams them back.

Compare that with a file system. A local file system resolves paths through an in-memory cache, which is very fast, but memory is finite: once you have billions of files, the metadata no longer fits on one machine, and a single file system starts to struggle. S3 replaces "metadata cached in one machine's RAM" with "metadata in a distributed key-value store partitioned across a fleet". Each lookup is a network hop (slower), but capacity grows by adding machines (practically unlimited). That trade is the whole story of object storage.

It also explains why there are **no random writes**. An object's bytes are spread as immutable chunks across a fleet, with an index entry pointing to them. Changing 10 bytes in the middle would mean rewriting chunks and updating the index atomically, the equivalent of inserting into the middle of an array. S3 avoids the problem by not offering it: **an overwrite writes a complete new object and atomically swaps the index entry to point at it**. A nice side effect: readers never see a half-written object. A `GET` running during a `PUT` returns either the complete old object or the complete new one.

Modern file systems at cloud scale (Colossus, and AWS's own EFS) use a similar architecture: metadata in a distributed store, data in chunks across a fleet. The line between "file" and "object" storage is now mostly about the *interface* (POSIX vs HTTP) and the *semantics* (hierarchy, in-place edits, locking) rather than the underlying machinery. Google Cloud Storage literally runs on Colossus.

> **Q&A — If S3 is "slower", why do big data systems read from it?**
>
> "Slower" means *latency per request*: the time to the first byte of one object is typically tens of milliseconds, against well under a millisecond for a local SSD. But *throughput* is a different story. Because data is spread across a huge fleet, you can run hundreds of parallel requests (different objects, or different byte ranges of one object) and get many gigabytes per second in aggregate. Analytics engines like Athena, Spark and Redshift Spectrum are built to issue many parallel range reads, so for them S3's throughput matters far more than per-request latency. A database doing millions of tiny random reads, on the other hand, wants block storage.

### Consistency: what you read after you write

When data is stored in several copies, a write has to reach all of them, and that takes time. What should a read see while the write is propagating? Two broad answers:

- **Strong consistency**: once a write is acknowledged, every subsequent read sees it. Simple to program against, but the system must do extra coordination before acknowledging or serving reads.
- **Eventual consistency**: reads might briefly return old data; if writes stop, all copies converge. Cheaper and faster, but your code must tolerate stale reads.

For its first 14 years, S3 was eventually consistent for overwrites and deletes. Since **December 2020, S3 provides strong read-after-write consistency** for all `PUT`s and `DELETE`s of objects, and for **list** operations, in all regions, at no extra cost. Concretely:

- After a successful `PUT` (new object or overwrite), any subsequent `GET` or `LIST` returns the new data.
- After a successful `DELETE`, subsequent `GET`s return `404` and the key disappears from listings.
- Object metadata and tags read after a write are also consistent.

What S3 does **not** give you:

- **No locking or transactions across objects.** If two clients `PUT` the same key at the same time, the one with the latest timestamp wins, and the other write is silently lost (**last writer wins**). To prevent that, use **conditional writes**: `If-None-Match: *` makes a `PUT` fail if the key already exists, and `If-Match: <ETag>` makes it fail unless the object is still the version you read (optimistic concurrency, much like compare-and-swap).
- **Bucket configuration is eventually consistent.** Enabling versioning, changing a bucket policy or deleting a bucket can take a short while to take effect everywhere. AWS recommends waiting about 15 minutes after enabling versioning before writing objects you expect to be versioned.

AWS hasn't published exactly how S3 implements strong consistency, but the cost is visible in the product line-up. **S3 Express One Zone** keeps data in a single Availability Zone and lives in a different kind of bucket (a **directory bucket**), with session-based authentication and a design tuned for small, frequent requests. It delivers consistent single-digit-millisecond latency, roughly an order of magnitude faster than S3 Standard, at the price of lower availability and the risk of losing data if that AZ is destroyed. Fewer copies spread over less distance means less coordination on the write path, and placing the bucket in the same AZ as your compute removes cross-AZ round trips.

All of this is an instance of the fundamental trade-offs of distributed storage, summarised by the **CAP theorem** (when a network partition happens, a system must choose between consistency and availability) and its refinement **PACELC** (even without a partition, there's a trade-off between latency and consistency). Every AWS service is a distributed system underneath, so all of them make these choices; we'll explore them in [Distributed data](11-distributed-data.md).

> **Q&A — Strong consistency vs eventual consistency: which do I need?**
>
> Ask: "If a reader sees data that's a second old, does anything break?" For a social feed's like counter, no: eventual consistency is fine and faster. For "the customer just paid, show the order as paid", yes: a stale read looks like a bug. S3's strong consistency means the classic pattern "write a file, then tell another service to read it" just works. Before 2020, that pattern sometimes returned `404` or old content, and teams built workarounds such as never overwriting keys. DynamoDB, by contrast, still lets *you* choose per read (eventually consistent reads cost half as much); see [DynamoDB](10-nosql-dynamodb.md).

### Durability and availability: the numbers

Two different promises, often confused:

- **Durability**: the probability your data is *not lost* over a year. S3 Standard is designed for **99.999999999%** (eleven 9s). In AWS's own illustration, if you store 10,000,000 objects you can on average expect to lose one object every 10,000 years.
- **Availability**: the fraction of time you can *access* the data. S3 Standard is designed for 99.99% availability, and the **SLA** (service level agreement: what AWS refunds credits for) is 99.9%.

Durability comes from storing data redundantly across **at least three Availability Zones** (for most classes), continuous integrity checking with checksums, and automatic repair when a disk or server fails.

A quick reminder of the geography (covered in depth in [post 01](01-cloud-and-aws-fundamentals.md)): AWS has many **regions** (e.g. `us-east-1` in Northern Virginia), which are fully independent; a bucket in `us-east-1` doesn't exist in `eu-west-1` at all. Each region contains several **Availability Zones (AZs)**: one or more physically separate data centers with independent power, cooling and networking, close enough for fast links but far enough apart that a fire, flood or power failure in one is unlikely to hit another. Storing copies in three AZs means a whole data center burning down doesn't lose your object or even interrupt access.

> **Q&A — Durability vs availability?**
>
> Durability is "will my data still exist?"; availability is "can I reach it right now?". A system can be highly durable but briefly unavailable: during an outage your photos are safe on disk but requests fail. The reverse is possible too: a single-AZ store can answer quickly every day and then lose everything in one fire. S3 One Zone-IA and Express One Zone have the *same* 11-nines design durability against device failures, but because they live in one AZ, data is lost if that AZ is destroyed. That's why they're for data you can recreate.
>
> And remember: S3's durability protects you from *AWS* losing data, not from *you* deleting it. A bug that runs `delete_object` across a prefix is perfectly durable in its effects. Protect against that with versioning, Object Lock and backups in a different account.

## Storage classes: paying for how often you read

Not all data is equally hot. A cake photo is viewed a lot in the week before the party and almost never after. S3 lets each object live in a **storage class** that trades storage price against access cost, retrieval latency and redundancy.

The idea is old: banks and governments that must keep records for years historically kept current data on fast disks, older data on cheaper hard drives, and very old data on tape in a warehouse. The cheaper the medium, the slower it is to get data back, which is fine for data you'll probably never read. S3's classes are the cloud version of that ladder.

| Storage class | AZs | Design availability | Min storage duration | Min billable size | Retrieval | Typical use |
|---|---|---|---|---|---|---|
| **S3 Standard** | ≥3 | 99.99% | none | none | ms, free | Hot data, default |
| **S3 Intelligent-Tiering** | ≥3 | 99.9% | none | objects <128 KB stay in frequent tier, not monitored | ms (for the automatic tiers) | Unknown or changing access patterns |
| **S3 Standard-IA** (Infrequent Access) | ≥3 | 99.9% | 30 days | 128 KB | ms, per-GB fee | Read ~monthly, must be instant |
| **S3 One Zone-IA** | 1 | 99.5% | 30 days | 128 KB | ms, per-GB fee | Re-creatable infrequent data |
| **S3 Glacier Instant Retrieval** | ≥3 | 99.9% | 90 days | 128 KB | ms, higher per-GB fee | Read ~quarterly, must be instant |
| **S3 Glacier Flexible Retrieval** | ≥3 | 99.99% (after restore) | 90 days | 40 KB overhead | minutes to hours (restore first) | Backups, archives |
| **S3 Glacier Deep Archive** | ≥3 | 99.99% (after restore) | 180 days | 40 KB overhead | within 12 h (standard) / 48 h (bulk) | Compliance archives kept 7–10 years |
| **S3 Express One Zone** | 1 | 99.95% | none (billed hourly) | none | single-digit ms | Latency-critical, high request rate (ML training, analytics scratch) |

Notes on the details that bite:

- **Minimum storage duration**: delete or transition a Standard-IA object after 10 days and you're billed for 30 anyway. Deep Archive charges for 180 days.
- **Minimum billable size**: a 2 KB object in Standard-IA is billed as 128 KB. Moving millions of tiny objects to IA can *increase* cost. (Lifecycle rules now skip objects under 128 KB by default for this reason.)
- **Retrieval fees**: IA and Glacier classes charge per GB read. Data you think is cold but actually read often is cheaper in Standard.
- **Restore before read**: objects in Glacier Flexible Retrieval and Deep Archive can't be `GET` directly. You call `RestoreObject` to make a temporary copy available for a number of days. Flexible Retrieval offers Expedited (typically 1–5 minutes), Standard (3–5 hours) and Bulk (5–12 hours) restores.
- **Transition and request costs**: each lifecycle transition is a billed request. Transitioning a billion tiny objects costs real money.
- **Intelligent-Tiering** charges a small per-object monitoring fee and automatically moves objects between Frequent Access, Infrequent Access (after 30 days without access) and Archive Instant Access (after 90 days) tiers, with no retrieval fees for those tiers. Optional Archive and Deep Archive Access tiers can be enabled for asynchronous access. For data whose access pattern you can't predict, it's the default choice.

At the time of writing in `us-east-1`, S3 Standard costs about **$0.023 per GB-month** for the first 50 TB, Glacier Deep Archive about **$0.00099 per GB-month**, a 23× difference. Always check the [pricing page](https://aws.amazon.com/s3/pricing/).

You choose the class per object: at upload (`--storage-class STANDARD_IA`), by copying the object onto itself with a new class, or automatically with lifecycle rules.

> **Q&A — Standard-IA, One Zone-IA or Intelligent-Tiering?**
>
> - **Standard-IA**: you *know* the data is read rarely (say, once a month), objects are reasonably large (>128 KB), and you'll keep them at least 30 days. Same resilience as Standard, about 45% cheaper storage, plus a retrieval fee.
> - **One Zone-IA**: same as Standard-IA but one AZ, about 20% cheaper again. Only for data you can regenerate: thumbnails derived from originals, secondary copies of replicated data.
> - **Intelligent-Tiering**: you *don't* know the access pattern, or it changes. You pay a small monitoring fee per object (objects under 128 KB aren't monitored or charged) and never pay retrieval fees for the automatic tiers. Many teams just set it as the default for new data.
>
> For Crumb & Co.'s cake photos: hot for a few weeks, rarely viewed after. Either a lifecycle rule (Standard → Standard-IA at 30 days → Glacier Instant Retrieval at 180 days) or simply Intelligent-Tiering works.

## Versioning: never lose an object by accident

By default, overwriting a key replaces the object and deleting a key removes it. **Versioning** changes that: S3 keeps every version of every object.

A bucket is in one of three states: **unversioned** (the default), **versioning-enabled** or **versioning-suspended**. Once enabled, versioning can be suspended but never turned fully off.

With versioning enabled:

- **Every write gets a version ID.** Overwriting `menu.pdf` creates a new **current version**; the old one becomes a **noncurrent version**, still stored (and still billed).
- **A plain delete doesn't delete.** `DELETE menu.pdf` (without a version ID) inserts a **delete marker**: a tiny placeholder that becomes the current version. A normal `GET menu.pdf` now returns `404 Not Found`, and the object disappears from normal listings, but all older versions are still there.
- **You can read any version** by passing its version ID: `GET menu.pdf?versionId=3HL4kqtJl...`.
- **You can permanently delete a specific version** by passing its version ID to `DELETE`. Two uses:
  - **Undelete**: delete the *delete marker* itself. The previous version becomes current again, and the object is "back".
  - **Save money**: delete old noncurrent versions you no longer need.

```
Timeline for key "menu.pdf" in a versioned bucket

PUT v1        PUT v2         DELETE           DELETE (versionId = marker)
  │             │               │                     │
  ▼             ▼               ▼                     ▼
[v1*]        [v1][v2*]     [v1][v2][DM*]          [v1][v2*]        (* = current version)
                            GET → 404             GET → v2 again
```

Practical points:

- **Versions cost storage.** A file overwritten daily for a year is 365 billed copies. Pair versioning with a lifecycle rule that expires noncurrent versions (next section).
- **MFA Delete** can require a multi-factor code to permanently delete versions or change versioning state; only the root user can enable it, so it's rarely used. **S3 Object Lock** is the modern tool for "nobody may delete this" (below).
- **Suspending** versioning stops creating new versions (new writes get the version ID `null`) but keeps existing ones.

### Object Lock: write once, read many

For records that legally must not be altered (financial statements, medical records, audit logs), **S3 Object Lock** enforces a **WORM** (write once, read many) model on top of versioning:

- A **retention period** protects a version until a date. In **governance mode**, users with a special permission (`s3:BypassGovernanceRetention`) can still remove it; in **compliance mode**, *nobody*, not even the root user, can delete the version or shorten its retention until it expires.
- A **legal hold** protects a version indefinitely until the hold is removed, independent of retention.

Object Lock is also the backbone of ransomware-resistant backups: an attacker who steals admin credentials still can't destroy locked versions.

> **Q&A — Versioning, replication, Object Lock or a backup?**
>
> They protect against different things:
>
> | Threat | Versioning | Replication | Object Lock | AWS Backup (separate account) |
> |---|---|---|---|---|
> | Accidental overwrite or delete | ✅ | ❌ (it replicates the mistake, except delete markers if you choose) | ✅ | ✅ |
> | Region-wide disaster | ❌ | ✅ (cross-region) | ❌ | ✅ (if copied cross-region) |
> | Malicious admin or ransomware | ❌ (they can delete versions) | Partly | ✅ (compliance mode) | ✅ (with vault lock) |
>
> Real systems combine them: versioning + lifecycle on everything important; replication for disaster recovery; Object Lock or AWS Backup for data that must survive a compromised account.

## Lifecycle rules: automating tiering and cleanup

A **lifecycle configuration** is a set of rules on a bucket. Each rule has a **filter** (a key prefix, object tags, object size range, or everything) and one or more **actions** that S3 applies in the background, roughly once a day:

| Action | What it does |
|---|---|
| `Transitions` | Move current versions to another storage class N days after creation |
| `Expiration` | Delete current versions N days after creation (in a versioned bucket, this adds a delete marker) |
| `NoncurrentVersionTransitions` | Move noncurrent versions to another class N days after they became noncurrent |
| `NoncurrentVersionExpiration` | Permanently delete noncurrent versions N days after they became noncurrent; optionally keep the newest *k* (`NewerNoncurrentVersions`) |
| `ExpiredObjectDeleteMarker` | Remove delete markers that no longer have any versions behind them |
| `AbortIncompleteMultipartUpload` | Delete the parts of multipart uploads that never finished (these are billed but invisible in normal listings) |

There are some constraints on transitions; for example, objects must stay at least 30 days in Standard before a lifecycle rule moves them to Standard-IA or One Zone-IA, and transitions only go "downhill" (towards colder classes).

Crumb & Co.'s photo bucket might use:

```json
{
  "Rules": [
    {
      "ID": "photos-cool-down",
      "Filter": { "Prefix": "orders/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 180, "StorageClass": "GLACIER_IR" },
        { "Days": 730, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 90, "NewerNoncurrentVersions": 2 }
    },
    {
      "ID": "housekeeping",
      "Filter": {},
      "Status": "Enabled",
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 },
      "Expiration": { "ExpiredObjectDeleteMarker": true }
    }
  ]
}
```

A financial institution that must keep *every* version forever would leave out the noncurrent expiration and instead transition noncurrent versions to Deep Archive, keeping full history at roughly a dollar per terabyte-month.

> **Tip:** the `AbortIncompleteMultipartUpload` rule belongs on almost every bucket. Failed large uploads leave orphaned parts that you pay for and can't see with `aws s3 ls`.

## Metadata and tags

Each object carries **metadata**, key-value pairs stored with it and returned by `HEAD` and `GET`:

- **System metadata**, set and managed by S3 or standard HTTP: `Content-Type`, `Content-Length`, `Last-Modified`, `ETag` (a hash-like identifier of the content; for single-part uploads without KMS encryption, it's the MD5 of the bytes), `x-amz-storage-class`, `x-amz-server-side-encryption`, `Cache-Control`, `Content-Disposition`.
- **User-defined metadata**, any `x-amz-meta-*` headers you set at upload, up to 2 KB in total. For Crumb & Co.: `x-amz-meta-order-id: 1042`, `x-amz-meta-occasion: birthday`. A photo app might store `date-taken` and `location`; a video platform might store a video's tags right next to the video so one `GET` returns both.

Metadata is **immutable** once written: to change it, copy the object onto itself with new metadata (which creates a new version). And S3 can't *search* by user metadata: there's no "find all objects where occasion = birthday". If you need to query it, store it in a database (DynamoDB is the usual companion) or use **S3 Metadata**, a newer feature that maintains a queryable table of your objects' metadata.

**Object tags** are different: up to 10 key-value pairs per object, *mutable* without rewriting the object, and usable in lifecycle filters, IAM conditions and cost allocation. Use tags for things that drive policy (`retention=7y`, `classification=pii`); use metadata for things your application reads with the object.

## Performance and request-rate scaling

### The per-prefix rule

S3 scales request throughput automatically by partitioning the index by key **prefix**. At the time of writing, your application can achieve at least **3,500 `PUT`/`COPY`/`POST`/`DELETE` and 5,500 `GET`/`HEAD` requests per second per partitioned prefix**, and there's no limit on the number of prefixes. Ten prefixes receiving parallel traffic can reach 55,000 reads per second.

When traffic ramps up quickly, S3 splits partitions behind the scenes. During that time you may see **HTTP 503 Slow Down** errors; the AWS SDKs retry these with exponential backoff automatically, and throughput then rises. Two consequences for design:

- **Spread hot workloads across prefixes.** `orders/2026/11/18/...` for every write today concentrates on one prefix; if you need very high write rates, introduce variety early in the key, for example by putting a hash or the order ID before the date. (The old advice to randomise the first characters of every key is obsolete for most workloads, since S3 now partitions on any part of the prefix as traffic grows, but sustained very high rates still benefit from spread.)
- **Ramp up gradually** for large batch jobs, or expect and retry 503s.

### Making big transfers fast

- **Multipart upload** splits an object into parts (5 MiB to 5 GiB each, up to 10,000 parts) uploaded independently and in parallel, then assembled with `CompleteMultipartUpload`. A failed part is retried alone. AWS recommends it for objects over 100 MB; the CLI's `aws s3 cp` and boto3's `upload_file` do it automatically above a configurable threshold (8 MB by default).
- **Byte-range GETs** (`Range: bytes=0-8388607`) let you download one large object as parallel chunks, or read just the footer of a Parquet file.
- **S3 Transfer Acceleration** routes uploads from far-away clients through CloudFront edge locations over AWS's backbone. Useful for global users uploading big files; it costs extra per GB.
- **Keep compute in the same region** as the bucket. Cross-region reads add latency and data-transfer charges.
- **Cache hot objects** with CloudFront (see [Caching and CDN](12-caching-and-cdn.md)) rather than serving millions of identical `GET`s from S3.
- **Use S3 Express One Zone** for workloads that need consistent single-digit-millisecond latency and hundreds of thousands of requests per second, such as ML training data loaders. Interestingly, its **directory buckets** organise keys into *real* directories internally, which is part of how they get their performance. The flat-versus-hierarchical line is a design choice, not a law.

## Security: who can read the cake photos?

### The access-control layers

Every S3 request is either **anonymous** or signed with AWS credentials (Signature Version 4). S3 then decides whether to allow it by combining:

1. **IAM identity policies** on the user or role making the request ("this Lambda role may `s3:PutObject` on `crumb-cake-photos/orders/*`"). See [IAM](02-iam.md).
2. **Bucket policies**: a resource-based policy attached to the bucket ("role X from account Y may read; deny any request not using HTTPS").
3. **Access point policies**, if the request comes through an S3 Access Point.
4. **ACLs** (access control lists), a legacy per-object/per-bucket grant mechanism from 2006. Since April 2023, new buckets have **Object Ownership = Bucket owner enforced**, which disables ACLs entirely. Keep it that way.
5. **Block Public Access** settings, at account and bucket level, which override everything above to stop public exposure.
6. Organisation-level guardrails (SCPs and resource control policies) and VPC endpoint policies, if you use them.

An explicit `Deny` anywhere wins. Within the same account, an `Allow` in either the identity policy or the bucket policy is enough; for cross-account access, both sides must allow.

A bucket policy that every production bucket should have, refusing non-TLS traffic:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::crumb-cake-photos",
        "arn:aws:s3:::crumb-cake-photos/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

Note the two resources: actions like `s3:ListBucket` apply to the bucket ARN; object actions like `s3:GetObject` apply to `bucket/*`. Forgetting one of them is the most common bucket-policy bug.

> **Q&A — IAM policy, bucket policy or ACL?**
>
> - **IAM policy**: "what can *this identity* do?" Attached to users/roles. Best for granting your own workloads access, because all of a role's permissions are in one place.
> - **Bucket policy**: "who can do what *to this bucket*?" Attached to the bucket. Use it for cross-account access, for access from AWS services (CloudFront, log delivery), and for guardrails that must apply to everyone (deny non-HTTPS, deny unencrypted uploads, restrict to a VPC endpoint).
> - **ACL**: legacy. Disabled by default on new buckets; leave them disabled. The rare exception is some old log-delivery setups.

### Block Public Access

Misconfigured public buckets have leaked billions of records over the years. **S3 Block Public Access** is four switches (block new public ACLs, ignore existing public ACLs, block new public bucket policies, restrict access granted by existing public policies), settable on the account and on each bucket. It's **on by default for new buckets** (since April 2023), and you should also enable it at the account level. If you genuinely need public content, such as a public website, the better pattern is a private bucket behind **CloudFront with Origin Access Control (OAC)**, so only CloudFront can read the bucket.

### Encryption

- **In transit**: use HTTPS endpoints (the SDKs and CLI do by default) and enforce it with the policy above.
- **At rest**: since January 2023, **every new object is encrypted by default** with **SSE-S3** (S3-managed AES-256 keys) at no cost. Options:

| Option | Who manages the key | Audit of key use | Typical reason |
|---|---|---|---|
| **SSE-S3** | S3, fully | No per-request key log | Default; fine for most data |
| **SSE-KMS** | You, in AWS KMS (AWS-managed or customer-managed key) | Every use logged in CloudTrail; key policy controls who can decrypt | Compliance, separation of duties, ability to revoke by disabling the key |
| **DSSE-KMS** | KMS, two layers of encryption | Same as SSE-KMS | Regulations requiring dual-layer encryption |
| **SSE-C** | You supply the key on every request; S3 never stores it | Your responsibility | Rare; you must manage keys yourself |
| **Client-side** | You encrypt before uploading | Your responsibility | Data S3 must never see in plaintext |

With SSE-KMS, every object read or write calls KMS, which costs money and is subject to KMS request quotas. Enable **S3 Bucket Keys**, which derive a short-lived bucket-level key from your KMS key and cut KMS calls (and cost) by up to 99%. KMS and envelope encryption are covered in [Security in depth](18-security-in-depth.md).

> **Q&A — SSE-S3 or SSE-KMS?**
>
> Both encrypt with AES-256 at rest, and both are transparent to readers who have permission. The difference is *control*: with SSE-KMS, reading an object also requires `kms:Decrypt` on the key, so a leaked bucket permission alone isn't enough; you can disable the key to cut off all access instantly; and CloudTrail records every decryption. SSE-S3 is free and zero-maintenance. Default to SSE-S3; choose SSE-KMS with a customer-managed key (plus Bucket Keys) for regulated or sensitive data such as Crumb & Co.'s customer invoices.

### Presigned URLs: lending a key for a few minutes

Crumb & Co. wants customers' browsers to upload photos straight to S3 without passing 5 MB images through its own servers, and without making the bucket public. The tool is a **presigned URL**: a URL that embeds a signature made with *your* credentials, granting *one* operation on *one* object until an expiry time.

```python
import boto3

s3 = boto3.client("s3", region_name="us-east-1")
url = s3.generate_presigned_url(
    "put_object",
    Params={"Bucket": "crumb-cake-photos", "Key": "orders/2026/11/1042/cake.jpg",
            "ContentType": "image/jpeg"},
    ExpiresIn=300,  # seconds
)
# Give `url` to the browser; it does: PUT url, with header Content-Type: image/jpeg
```

How it works: S3 checks the signature as if the request came from the identity that signed it. So:

- Generating the URL is a **local computation**: no API call, no check that the object exists. If the signer lacks `s3:PutObject`, the URL is generated fine and then fails with 403 when used.
- The URL can't outlive the credentials that signed it. With IAM user keys and Signature V4, the maximum is 7 days; with temporary role credentials (Lambda, EC2), it expires when the session does, often within hours, whatever `ExpiresIn` says.
- Anyone who has the URL can use it until it expires. Keep expiries short, and treat URLs like secrets in logs.
- For browser form uploads with constraints (maximum size, allowed content-type prefix), use **presigned POST** (`generate_presigned_post` with `Conditions`), which can enforce a `content-length-range`.

> **Q&A — Presigned URL, public bucket or CloudFront?**
>
> - **Public bucket**: almost never. Everything in it is readable by the whole internet forever, and you pay for every download.
> - **Presigned URL**: temporary, per-object access for a specific person: a customer uploading their photo, or downloading their own invoice.
> - **CloudFront + OAC**: content meant for many people (product images, a static website). It's cached at the edge (faster, cheaper egress), the bucket stays private, and you can add **CloudFront signed URLs or cookies** for paid or private content at scale.

### Event notifications: reacting to new objects

S3 can emit an event when something happens to an object: `s3:ObjectCreated:*`, `s3:ObjectRemoved:*`, restores, replication events, lifecycle actions and more. Destinations:

- **AWS Lambda**: run code per object (generate a thumbnail, record the upload in DynamoDB; this is exactly the Crumb & Co. pipeline built in [Infrastructure as code](08-infrastructure-as-code.md)).
- **Amazon SQS**: queue events for a worker fleet to process at its own pace.
- **Amazon SNS**: fan out one event to several subscribers.
- **Amazon EventBridge**: send *all* events to EventBridge, then route them with rich filtering (by key suffix, size, metadata) to many targets.

Each configuration can filter on key prefix and suffix (e.g. `orders/` and `.jpg`). Delivery is **at least once** (rarely, you get duplicates) and **not ordered**, and usually arrives within seconds. Design handlers to be **idempotent** (processing the same event twice must be harmless; see [Resilience patterns](14-resilience-patterns.md)).

The classic trap is the **recursive loop**: a Lambda triggered by `ObjectCreated` on a bucket writes its output (a thumbnail) back to the *same* bucket and prefix, which triggers itself again, forever, with a bill to match. Write outputs to a different bucket or a prefix that the trigger doesn't match. (Lambda now detects and stops some recursive loops, but don't rely on it.)

Messaging services are covered in [Messaging and events](13-messaging-and-events.md).

### Replication

**S3 Replication** copies objects asynchronously from a source bucket to one or more destination buckets:

- **Cross-Region Replication (CRR)**: disaster recovery, lower latency for users in another region, compliance copies.
- **Same-Region Replication (SRR)**: aggregate logs from many buckets, keep a copy in another account (protection against account compromise), or give a separate team a copy.

Rules worth knowing: **both buckets need versioning**; replication covers objects written **after** the rule exists (use **S3 Batch Replication** for existing objects); **deleting a specific version is never replicated** (protection against malicious deletes), while delete markers are replicated only if you opt in; replicas can go to a different storage class (e.g. Deep Archive in the DR region) and a different owner. Most objects replicate within seconds to minutes; **S3 Replication Time Control** adds an SLA of 99.99% of objects within 15 minutes, for an extra fee.

## What S3 costs

Your bill is the sum of:

1. **Storage**: GB-month, by storage class.
2. **Requests**: per 1,000 requests, by type. At the time of writing in `us-east-1`, Standard is about $0.005 per 1,000 `PUT`/`COPY`/`POST`/`LIST` and $0.0004 per 1,000 `GET`s. Cheap per request, painful at billions of tiny objects.
3. **Retrieval**: per GB for IA and Glacier classes.
4. **Data transfer**: *into* S3 from the internet is free. *Out* to the internet is charged per GB (around $0.09/GB for the first 10 TB a month after a free allowance; at the time of writing, the first 100 GB a month across your account is free). Same-region transfer to EC2/Lambda is free. Cross-region transfer is charged.
5. **Management features**: Inventory, Storage Lens advanced metrics, Replication Time Control, Intelligent-Tiering monitoring, and so on.

Common cost mistakes:

- Billions of tiny objects (request costs and per-object overheads dominate). Batch small records into bigger files.
- Versioning without noncurrent-version expiration.
- Incomplete multipart uploads accumulating.
- Serving popular files directly from S3 to the internet instead of through CloudFront.
- Transitioning small or short-lived objects into IA/Glacier classes and paying minimums.
- NAT gateway processing charges when private EC2 instances talk to S3; a free **S3 gateway endpoint** fixes it (see [Networking and VPC](04-networking-vpc.md)).

---

## Block storage: Amazon EBS

### What EBS is

**Amazon Elastic Block Store (EBS)** provides **volumes**: virtual disks that attach to EC2 instances (virtual servers, covered in [Compute: EC2](05-compute-ec2.md)). The instance sees a raw block device (on modern Nitro instances, an NVMe device like `/dev/nvme1n1`), and you format it with a file system and mount it, just like a new SSD in a PC. Most EC2 instances boot from an EBS **root volume**.

Under the hood, an EBS volume isn't a disk in your server. It's a distributed, replicated storage service *in the same Availability Zone*, reached over the network. That gives EBS its defining properties:

- **Persistent independently of the instance.** Stop the instance, and the volume keeps its data. Detach it and attach it to another instance. (Root volumes are deleted when the instance is terminated by default, the `DeleteOnTermination` flag; extra volumes are kept by default.)
- **AZ-scoped.** A volume in `us-east-1a` can only attach to instances in `us-east-1a`. To move data to another AZ or region, go through a snapshot.
- **Replicated within its AZ** to protect against component failure. That's not the same as AZ-level protection: you need snapshots for that.
- **Usually one instance at a time.** **Multi-Attach** lets an io1/io2 volume attach to up to 16 Nitro instances in the same AZ, but only software that coordinates writes (a cluster-aware file system or database) can use it safely; two ordinary ext4 mounts would corrupt each other.
- **Elastic.** You can grow a volume, change its type, or change its IOPS while it's in use (with a cooldown of about six hours between modifications), then extend the file system.

### Volume types

| Type | Media | Use | Performance (at the time of writing) |
|---|---|---|---|
| **gp3** (General Purpose SSD) | SSD | Default for almost everything: boot volumes, most databases, dev/test | 3,000 IOPS and 125 MiB/s baseline at any size; provision more IOPS and throughput independently of size (AWS has raised gp3's maximums over time; see the docs) |
| **gp2** | SSD | Previous generation | IOPS tied to size (3 IOPS/GB) with burst credits; migrate to gp3, usually ~20% cheaper |
| **io2 Block Express** | SSD | Critical, I/O-heavy databases | Up to 256,000 IOPS and 64 TiB per volume; sub-millisecond latency; 99.999% durability |
| **io1** | SSD | Previous generation provisioned IOPS | Up to 64,000 IOPS |
| **st1** (Throughput Optimized HDD) | HDD | Big sequential reads/writes: log processing, data warehouses on EC2 | Up to 500 MiB/s; can't be a boot volume |
| **sc1** (Cold HDD) | HDD | Infrequently accessed sequential data | Lowest cost per GB; up to 250 MiB/s |

Two units to keep straight: **IOPS** (I/O operations per second, what small random reads and writes need: databases) and **throughput** (MiB per second, what large sequential reads need: video processing, log scans). gp3 lets you buy each separately.

Durability: gp2/gp3/io1/st1/sc1 volumes are designed for 99.8–99.9% durability (an annual failure rate of 0.1–0.2%), io2 for 99.999%. That's far less than S3's eleven 9s, which is why **snapshots matter**.

### Snapshots

An **EBS snapshot** is a point-in-time backup of a volume, stored by AWS in S3-backed storage (you don't see it in your buckets). Snapshots are **incremental**: the first copies every used block, later ones copy only blocks that changed. Deleting an old snapshot is safe; AWS keeps any blocks later snapshots still need.

- **Restore** by creating a new volume from a snapshot, in any AZ of the region. Copy snapshots to other regions or accounts for disaster recovery.
- New volumes from snapshots load blocks **lazily** from S3 on first access, so the first read of each block is slow. For latency-sensitive restores, enable **Fast Snapshot Restore** (extra cost) or pre-read the volume.
- Snapshots are **crash-consistent**, like pulling the power cord. For databases, flush or freeze writes first, or use the database's own backup tools.
- Automate with **Amazon Data Lifecycle Manager** or **AWS Backup**; protect against accidental deletion with **Recycle Bin** retention rules.
- An **AMI** (machine image) is essentially snapshots of an instance's volumes plus launch metadata.

### Encryption

EBS encryption uses KMS keys and covers data at rest, snapshots, and data moving between the instance and the volume, with no measurable performance cost on Nitro instances. Turn on **EBS encryption by default** for each region in your account so no unencrypted volume can be created by accident.

### When to use EBS

Use EBS when software on an EC2 instance needs a **local-looking disk**: the boot volume, a self-managed database (PostgreSQL, MongoDB, Elasticsearch) installed on EC2, or an application that expects files on a local path. If a managed database fits, use RDS or DynamoDB instead; they manage storage, replication and backup for you, and RDS uses EBS underneath anyway.

At the time of writing, gp3 costs about **$0.08 per GB-month** in `us-east-1`, more than three times S3 Standard, and you pay for **provisioned** size, not used size. A 500 GB volume holding 20 GB costs as much as a full one. Unattached volumes and forgotten snapshots are classic waste.

## Instance store: the fast, forgetful disk

Some EC2 instance types (those with a `d` in the name like `m6id`, and storage-optimised families like `i4i`) come with **instance store** volumes: NVMe SSDs **physically attached to the host** machine. They're very fast (millions of IOPS on the largest sizes) and included in the instance price.

The catch: instance store is **ephemeral**. Data survives a reboot, but is **lost when the instance stops, hibernates or terminates**, or when the underlying hardware fails. You can't snapshot it or detach it.

Use it for caches, scratch space, temporary files, buffers, or replicated data stores (Cassandra, Kafka, some Elasticsearch setups) where the software keeps copies on other nodes anyway.

> **Q&A — EBS or instance store?**
>
> | | EBS | Instance store |
> |---|---|---|
> | Survives stop/start | ✅ | ❌ |
> | Survives host failure | ✅ (replicated in the AZ) | ❌ |
> | Snapshots, resize, detach | ✅ | ❌ |
> | Latency | Low (network-attached) | Lowest (local NVMe) |
> | Cost | Per provisioned GB | Included with the instance |
>
> Default to EBS. Use instance store only for data you can lose: caches, scratch, or replicas of data that lives elsewhere.

## File storage: Amazon EFS

### What EFS is

**Amazon Elastic File System (EFS)** is a managed **NFS** (Network File System, version 4.0/4.1) file system. You create a file system, and Linux EC2 instances, containers (ECS, EKS) and Lambda functions **mount** it at a path like `/mnt/shared`. Applications use ordinary file operations (open, read, seek, write in the middle, rename, lock), and every client sees the same files.

Key properties:

- **Shared**: thousands of clients can mount the same file system at once.
- **Elastic**: no size to provision; it grows and shrinks as you add and remove files, up to petabytes, and you pay for what you store.
- **Multi-AZ by default**: a **Regional** file system stores data redundantly across AZs, and you create a **mount target** (a network interface with an IP address) in each AZ where clients run. **One Zone** file systems are cheaper, in a single AZ.
- **POSIX semantics** with real directories, permissions, and NFS **close-to-open consistency** (when one client closes a file, another client that opens it afterwards sees the changes).
- **Linux only.** For Windows (SMB), use **FSx for Windows File Server**.

Under the hood, EFS follows the architecture described for S3: metadata and data spread across a distributed fleet rather than one server's memory. That's how it scales, and why each operation has a bit more latency than a local disk, especially metadata-heavy work like listing directories with millions of small files.

### Storage classes, throughput and access

- **Storage classes**: EFS Standard, EFS Infrequent Access (IA) and EFS Archive, with **lifecycle management** moving files that haven't been accessed for N days to the cheaper tiers (and optionally back on access). At the time of writing, Standard storage costs about $0.30 per GB-month in `us-east-1`, more than ten times S3 Standard, so tiering matters.
- **Throughput modes**: **Elastic** (the default and usually best: scales automatically, pay per GB transferred), **Provisioned** (pay for a fixed throughput) and **Bursting** (throughput scales with stored size, using credits).
- **Security**: mount targets have **security groups**; allow NFS (TCP port 2049) only from your application's security group. Use encryption at rest (KMS) and in transit (TLS via the EFS mount helper), and **EFS access points** to give each application its own root directory and enforced user/group IDs.

### When to use EFS

EFS fits when **several machines need the same files through file paths**: Crumb & Co.'s web servers sharing recipe PDFs and label templates; a content management system (WordPress uploads) behind a load balancer; shared home directories; machine-learning teams sharing datasets and notebooks; Lambda functions that need large libraries or models beyond their package size limits; lift-and-shift applications that assume a shared NFS drive.

The wider **FSx** family covers specialised file systems: **FSx for Windows File Server** (SMB, Active Directory), **FSx for Lustre** (high-performance computing, can be linked to an S3 bucket), **FSx for NetApp ONTAP** and **FSx for OpenZFS** (enterprise NAS features, migrations from on-premises storage).

> **Q&A — EFS, or S3 with a mount tool?**
>
> Tools like **Mountpoint for Amazon S3** (an AWS open-source file client) let you mount a bucket as a directory. That's great for high-throughput *reading* of large objects and for writing new files sequentially, but it doesn't turn S3 into a file system: no editing files in place, no renaming directories cheaply, no file locks. If your application edits files, renames them or needs locking, it wants EFS. If it reads big files and writes new ones, Mountpoint on S3 is far cheaper.

---

## Choosing: a decision guide

```mermaid
flowchart TD
    A[What are you storing?] --> B{Structured records you query<br/>by fields, with transactions?}
    B -- Yes --> DB[A database:<br/>RDS / Aurora / DynamoDB]
    B -- No --> C{Is it a disk for one server<br/>or a self-managed DB / file system?}
    C -- Yes --> D{Can the data be lost<br/>when the instance stops?}
    D -- Yes, it's scratch/cache --> IS[Instance store]
    D -- No --> EBS[EBS volume<br/>+ snapshots]
    C -- No --> E{Do many machines need it via file paths,<br/>with in-place edits, renames, locks,<br/>a real hierarchy, or very low latency?}
    E -- Yes --> EFS[EFS / FSx]
    E -- No --> S3[S3<br/>pick a storage class / lifecycle]
```

In words:

1. **Structured data you query?** Use a database ([RDS](09-relational-databases-rds.md), [DynamoDB](10-nosql-dynamodb.md)). Don't build a database out of files.
2. **Unstructured data?** Ask whether the application is very latency-sensitive, whether the data is naturally hierarchical with hierarchy-based sharing, and whether it overwrites existing data in place a lot. If yes, use **file storage (EFS/FSx)**. If no (the common case: write once, read many, at large scale), use **object storage (S3)**.
3. **Block storage (EBS)** is for when you run your own file system or database software on EC2: say you want MongoDB instead of a managed service, so you install it on EC2 and put its data on EBS volumes.

| Workload at Crumb & Co. | Choice | Why |
|---|---|---|
| Customer cake photos | S3 (Intelligent-Tiering or lifecycle) | Write once, read a few times, unlimited growth, browser uploads via presigned URLs |
| Nightly order exports for analytics | S3, Parquet files | Analytics engines read S3 in parallel; see [Data engineering](19-data-engineering.md) |
| Order-management server's OS and PostgreSQL | EBS gp3 + daily snapshots (later: migrate to RDS) | A disk for one server |
| Image-resizing scratch space | Instance store or the instance's EBS volume | Temporary, recreatable |
| Recipe PDFs shared by all web servers | EFS | Many servers, file paths, occasional edits |
| Legal record of every invoice for 7 years | S3 + Object Lock (compliance) + Deep Archive lifecycle | WORM, cheapest long-term |

## Hands-on lab: Crumb & Co.'s photo bucket

You'll create a bucket, store order photos with metadata, explore prefixes, use versioning to recover a deleted object, add a lifecycle rule, and hand out a presigned upload URL, using the console, the AWS CLI v2 and boto3.

**Prerequisites**: an AWS account with an admin (or S3 full-access) identity, the AWS CLI v2 configured (`aws configure` or `aws sso login`), Python 3.10+ with `pip install boto3`, and `curl`. Setup is covered in [post 01](01-cloud-and-aws-fundamentals.md).

> 💸 **Cost**: a handful of tiny objects and a few hundred requests cost well under one cent, and are covered by free tier benefits for new accounts. Nothing here runs by the hour. Do the clean-up step anyway.

### 1. Create a bucket with a unique name

```bash
export AWS_REGION=us-east-1
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export BUCKET="crumb-lab-photos-${ACCOUNT}-${AWS_REGION}"

aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION"
# (In any region other than us-east-1 you must also pass
#  --create-bucket-configuration LocationConstraint=<region>.)
```

Check the secure defaults you got for free:

```bash
aws s3api get-public-access-block --bucket "$BUCKET"     # all four settings: true
aws s3api get-bucket-encryption --bucket "$BUCKET"       # SSEAlgorithm: AES256 (SSE-S3)
aws s3api get-bucket-ownership-controls --bucket "$BUCKET"  # BucketOwnerEnforced (ACLs off)
```

### 2. Turn on versioning

```bash
aws s3api put-bucket-versioning --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled
aws s3api get-bucket-versioning --bucket "$BUCKET"
```

### 3. Upload "photos" with metadata

Create some stand-in files (any small images work too):

```bash
echo "chocolate, 3 tiers, blue roses"  > cake-1042.txt
echo "lemon drizzle, gluten free"      > cake-1043.txt

aws s3api put-object --bucket "$BUCKET" \
  --key orders/2026/11/1042/cake.txt --body cake-1042.txt \
  --content-type text/plain \
  --metadata order-id=1042,occasion=birthday

aws s3api put-object --bucket "$BUCKET" \
  --key orders/2026/11/1043/cake.txt --body cake-1043.txt \
  --content-type text/plain --metadata order-id=1043,occasion=wedding

aws s3api head-object --bucket "$BUCKET" --key orders/2026/11/1042/cake.txt
```

The `head-object` output shows `"Metadata": {"order-id": "1042", "occasion": "birthday"}`, the `ETag`, `VersionId`, and `ServerSideEncryption: AES256`.

### 4. See that folders are just prefixes

```bash
# Everything, flat: full keys
aws s3api list-objects-v2 --bucket "$BUCKET" --query 'Contents[].Key'

# "Folder view": prefix + delimiter
aws s3api list-objects-v2 --bucket "$BUCKET" \
  --prefix orders/2026/11/ --delimiter / --query 'CommonPrefixes[].Prefix'
# → ["orders/2026/11/1042/", "orders/2026/11/1043/"]
```

Now open the **S3 console**, find the bucket, and click into `orders/` → `2026/` → `11/` → `1042/` → `cake.txt`. On the object's page, note the **Key** field: `orders/2026/11/1042/cake.txt`. The console's "folders" are drawn from the same prefix listing you just ran. Also click **Create folder** somewhere, then rerun the first list command: you'll see the zero-byte key ending in `/` that the console created.

### 5. Overwrite, delete, and recover with versioning

```bash
KEY=orders/2026/11/1042/cake.txt
echo "chocolate, 4 tiers (customer changed mind)" > cake-1042.txt
aws s3 cp cake-1042.txt "s3://$BUCKET/$KEY"      # overwrite → new current version

aws s3api list-object-versions --bucket "$BUCKET" --prefix "$KEY" \
  --query 'Versions[].{id:VersionId,latest:IsLatest,modified:LastModified}'
# two versions; the newest has latest=true

aws s3 rm "s3://$BUCKET/$KEY"                     # "delete" → adds a delete marker
aws s3 cp "s3://$BUCKET/$KEY" -                   # fails: 404 (Not Found)

aws s3api list-object-versions --bucket "$BUCKET" --prefix "$KEY" \
  --query 'DeleteMarkers[].{id:VersionId,latest:IsLatest}'
```

Undelete by removing the delete marker:

```bash
MARKER=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix "$KEY" \
  --query 'DeleteMarkers[?IsLatest].VersionId' --output text)
aws s3api delete-object --bucket "$BUCKET" --key "$KEY" --version-id "$MARKER"

aws s3 cp "s3://$BUCKET/$KEY" -    # → "chocolate, 4 tiers (customer changed mind)"
```

Read the *old* version by ID:

```bash
OLD=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix "$KEY" \
  --query 'Versions[?!IsLatest].VersionId' --output text)
aws s3api get-object --bucket "$BUCKET" --key "$KEY" --version-id "$OLD" old.txt && cat old.txt
```

In the console, the object list has a **Show versions** toggle that displays the same thing visually.

### 6. Add a lifecycle rule

Save as `lifecycle.json`:

```json
{
  "Rules": [
    {
      "ID": "orders-tiering",
      "Filter": { "Prefix": "orders/" },
      "Status": "Enabled",
      "Transitions": [{ "Days": 30, "StorageClass": "STANDARD_IA" }],
      "NoncurrentVersionTransitions": [{ "NoncurrentDays": 30, "StorageClass": "GLACIER_IR" }],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 365, "NewerNoncurrentVersions": 3 }
    },
    {
      "ID": "housekeeping",
      "Filter": {},
      "Status": "Enabled",
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 },
      "Expiration": { "ExpiredObjectDeleteMarker": true }
    }
  ]
}
```

```bash
aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET" \
  --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET"
```

Nothing visible happens today (the rule acts after 30 days), but you can upload an object directly into a colder class to see storage classes in action:

```bash
aws s3 cp cake-1043.txt "s3://$BUCKET/archive/2024/cake-0001.txt" --storage-class GLACIER_IR
aws s3api head-object --bucket "$BUCKET" --key archive/2024/cake-0001.txt --query StorageClass
```

(Glacier Instant Retrieval has a 90-day minimum and 128 KB minimum billable size; for one tiny file that's a fraction of a cent.)

### 7. Presigned upload and download with boto3

Save as `presign.py`:

```python
import os
import sys

import boto3

bucket = os.environ["BUCKET"]
s3 = boto3.client("s3", region_name="us-east-1")

# 1) An upload URL a customer's browser could use for 5 minutes
upload_url = s3.generate_presigned_url(
    "put_object",
    Params={"Bucket": bucket, "Key": "orders/2026/11/1044/cake.txt",
            "ContentType": "text/plain"},
    ExpiresIn=300,
)
print("UPLOAD URL:\n", upload_url, "\n")

# 2) A download URL for an existing object, valid 60 seconds
download_url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": bucket, "Key": "orders/2026/11/1043/cake.txt"},
    ExpiresIn=60,
)
print("DOWNLOAD URL:\n", download_url)

# 3) "Folder size" the hard way: list every key under a prefix and sum
total = 0
paginator = s3.get_paginator("list_objects_v2")
for page in paginator.paginate(Bucket=bucket, Prefix="orders/"):
    for obj in page.get("Contents", []):
        total += obj["Size"]
print(f"\nTotal bytes under orders/: {total}", file=sys.stderr)
```

```bash
python3 presign.py
```

Use the URLs with plain `curl`, which has no AWS credentials at all:

```bash
echo "red velvet, 2 tiers" > cake-1044.txt
curl -X PUT -H "Content-Type: text/plain" --upload-file cake-1044.txt "<UPLOAD URL>"
curl "<DOWNLOAD URL>"                       # prints the lemon drizzle order
# Wait 60+ seconds and repeat: 403 AccessDenied, "Request has expired"
aws s3 ls "s3://$BUCKET/orders/2026/11/" --recursive
```

Try the download URL *without* the query string (just the part before `?`): you get `403`, because the bucket isn't public. The signature is the only thing granting access.

### 8. Clean up

A versioned bucket can only be deleted once **every version and delete marker** is gone; `aws s3 rm --recursive` only adds delete markers. The simplest complete clean-up uses boto3's resource API:

```bash
python3 - <<'EOF'
import os, boto3
bucket = boto3.resource("s3").Bucket(os.environ["BUCKET"])
bucket.object_versions.delete()   # deletes all versions and delete markers
bucket.delete()
print("deleted", bucket.name)
EOF
rm -f cake-*.txt old.txt lifecycle.json presign.py
```

Confirm with `aws s3api head-bucket --bucket "$BUCKET"` (it should now return a 404 error).

## Production practice

### Designing buckets and keys

- **One bucket per purpose and data classification**, not per customer: `crumb-cake-photos`, `crumb-invoices`, `crumb-logs`. Different retention, encryption and access needs → different buckets.
- **Design keys for how you'll list and expire data**: `orders/{yyyy}/{mm}/{order-id}/...` makes it easy to apply lifecycle by prefix and to list a month's orders. If you'll need very high request rates, put a high-cardinality component (like the order ID) earlier.
- **Keep an index elsewhere.** S3 lists keys; it doesn't query. Store "which photos belong to order 1042, uploaded when, by whom" in DynamoDB or RDS, and store only the object key there.
- **Avoid tiny objects at scale.** Millions of 1 KB objects mean high request costs and slow listings. Batch records into larger files (for analytics, Parquet files of 100 MB+).

### Security checklist

- Block Public Access on at **account** level. ACLs disabled. Bucket policies that deny non-TLS access.
- Least-privilege IAM: grant `s3:GetObject` on `bucket/prefix/*`, not `s3:*` on `*`.
- SSE-KMS with Bucket Keys for sensitive data; SSE-S3 otherwise.
- Versioning on any bucket you'd be sad to lose; Object Lock for records with legal retention.
- **Server access logs** or **CloudTrail data events** for audit of object-level access on sensitive buckets.
- **IAM Access Analyzer for S3** flags buckets shared publicly or with other accounts.
- Private EC2/Lambda access through a **gateway VPC endpoint**, optionally with a bucket policy that only allows requests from that endpoint (`aws:SourceVpce`).

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Treating S3 like a file system (append to a log object, rename folders) | Slow, expensive full rewrites/copies | Write new objects; use a database or EFS when you need edits |
| Making a bucket public to share a few files | Data leaks | Presigned URLs or CloudFront + OAC |
| Lambda writes to the bucket that triggers it | Infinite loop, huge bill | Separate output bucket or non-matching prefix |
| Versioning with no lifecycle | Storage grows forever | `NoncurrentVersionExpiration` |
| Relying on listing to find data | Slow, costly at scale | Keep an index in a database; S3 Inventory for audits |
| Ignoring 503 Slow Down | Failed batch jobs | SDK retries with backoff; spread prefixes; ramp up |
| EBS volumes and snapshots left after instances die | Steady waste | Tag everything; DLM/AWS Backup retention; regular clean-up |

## How storage connects to the rest of AWS

- **IAM** ([post 02](02-iam.md)) controls every S3, EBS and EFS API call; roles let EC2 and Lambda reach S3 without keys.
- **VPC** ([post 04](04-networking-vpc.md)): EBS lives in one AZ's network; EFS mount targets sit in your subnets behind security groups; S3 is reached privately via gateway endpoints.
- **EC2** ([post 05](05-compute-ec2.md)) boots from EBS; AMIs are EBS snapshots.
- **Lambda** ([post 07](07-serverless-and-microservices.md)) is triggered by S3 events and can mount EFS.
- **CloudFront** ([post 12](12-caching-and-cdn.md)) caches S3 content at the edge.
- **SQS/SNS/EventBridge** ([post 13](13-messaging-and-events.md)) receive S3 event notifications.
- **Analytics** ([post 19](19-data-engineering.md)): S3 is the foundation of data lakes, queried by Athena, Glue, Redshift Spectrum and EMR; **S3 Tables** add managed Apache Iceberg tables directly in S3.
- **Databases** ([posts 09](09-relational-databases-rds.md) and [10](10-nosql-dynamodb.md)) export backups and snapshots to S3; RDS runs on EBS.

## References

- [What is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon S3 storage classes](https://aws.amazon.com/s3/storage-classes/) and [Using storage classes (user guide)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Amazon S3 data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel) and [Amazon S3 update: strong read-after-write consistency](https://aws.amazon.com/blogs/aws/amazon-s3-update-strong-read-after-write-consistency/)
- [Organizing objects using prefixes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html)
- [Using versioning in S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [Managing the lifecycle of objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Locking objects with Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [Best practices design patterns: optimizing Amazon S3 performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Sharing objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)
- [Amazon S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
- [Replicating objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Protecting data with encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html)
- [S3 Express One Zone](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-express-one-zone.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html) and [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Amazon EC2 instance store](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)
- [What is Amazon EFS?](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [The difference between block, file and object storage (AWS)](https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/)
- [A peek behind Colossus, Google's file system](https://cloud.google.com/blog/products/storage-data-transfer/a-peek-behind-colossus-googles-file-system)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 3 (Storage and Retrieval) and chapters 5 and 9 (Replication; Consistency and Consensus).
