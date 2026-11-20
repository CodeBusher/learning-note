# Caching on AWS: CloudFront, ElastiCache, DAX and the Strategies Behind Them

This post is for engineers who have heard "just add a cache" and want to know what that actually means: where caches sit, why they're fast, how to keep them from serving wrong data, and how they fail. We start from first principles (latency, hit ratio, the cache hierarchy), then work through the two big kinds of cache in a cloud application: the **CDN** between users and your application, with Amazon CloudFront as the worked example, and the **storage cache** between your application and its database, with ElastiCache and DAX. We finish with the parts that bite in production: write strategies, invalidation, eviction, stampedes and hot keys. By the end you'll be able to put a private S3 bucket behind CloudFront correctly, choose between Memcached, Valkey/Redis and DAX, pick a read and write strategy deliberately, and recognise and prevent the common cache-induced outages.

## TL;DR

- A **cache** keeps a copy of slow-to-get data somewhere faster. It speeds up reads and shields the backend, at the price of **staleness**: the copy can be out of date. Caching is an optimisation; your system should still be *correct* (if slower) without it.
- **CDNs** (CloudFront) are fast because they're **close to users**; **storage caches** (ElastiCache, DAX) are fast because they're **in memory**. Different problems, different tools, and you often use both.
- CloudFront essentials: private S3 origin with **Origin Access Control (OAC)**, **cache policies** decide the cache key and TTL bounds, origins' `Cache-Control` headers set TTLs within those bounds, and **versioned file names** beat invalidations for anything that changes.
- **Cache-aside** (lazy loading) is the default read strategy. On writes, prefer **update the database, then delete the cache key**, plus a TTL as a safety net. **Write-through** keeps the cache warm; **write-back** is fast but can lose data; **write-around** avoids filling the cache with data nobody reads.
- **Memcached** is a simple, multithreaded, unreplicated in-memory hash map; **Valkey/Redis OSS** adds data structures, replication, failover and persistence. **DAX** is a DynamoDB-only read-through/write-through cache that speaks the DynamoDB API.
- What breaks caches in production: **stampedes** (many misses at once), **hot keys**, **mass expiry**, **penetration** (requests for keys that don't exist), race conditions that leave stale data forever, and backends that can no longer survive without the cache. Each has a known fix: request coalescing, TTL jitter, negative caching, delete-on-write with TTLs, capacity for a cold cache.

## Why cache?

Crumb & Co. is a bakery that takes custom cake orders online. Customers upload a photo of the cake they want, and bakers see the list. It now has twelve shops, a mobile app, and a gallery of past cakes that customers browse for inspiration. Two complaints arrive in the same week:

1. A customer in Lisbon says the cake gallery "takes forever" to load. The images are in an S3 bucket in `us-east-1`, 6,000 km away.
2. During the December rush, the bakers' order dashboard slows to a crawl. Every page load runs the same "today's orders per shop" query against the database, thousands of times a minute, and the database CPU sits at 95%.

Both are **read** problems, and both have the same shape: the same data is requested over and over, and fetching it from its real home is slow. That's what a cache solves.

A **cache** is a smaller, faster store that holds copies of data whose authoritative copy (the **source of truth**, or **backing store**, or **origin**) lives somewhere slower. When the requested data is in the cache, that's a **cache hit**. When it isn't, that's a **cache miss**, and the data is fetched from the source and usually stored in the cache for next time.

### The numbers that make caching worth it

Approximate, order-of-magnitude latencies:

| Operation | Time |
|---|---|
| Read from RAM | ~100 ns |
| Read 4 KB randomly from a local NVMe SSD | ~20–100 µs |
| Round trip within an AWS Availability Zone | ~100–500 µs |
| ElastiCache `GET` from an app in the same AZ | ~0.3–1 ms |
| DynamoDB `GetItem` | single-digit ms |
| A non-trivial SQL query with joins | 5–500 ms |
| Round trip Lisbon ↔ Virginia | ~90–110 ms |
| Round trip Sydney ↔ Virginia | ~200 ms |

Two very different causes of slowness show up in that table: **distance** (the network round trip to a far-away Region) and **work** (disk reads, query execution). That's why there are two big families of cache:

| | **CDN** (e.g. CloudFront) | **Storage cache** (e.g. ElastiCache, DAX) |
|---|---|---|
| Sits between | Users and your application | Your application and its database |
| Why it's faster | **Closer** to the user | **Memory** instead of disk, and precomputed results instead of query work |
| Typical content | Images, video, JS/CSS, downloads, some API responses | Database rows, query results, sessions, computed objects |
| Who fills it | The CDN itself, from your origin (transparent) | Usually your application code |

> **Q&A — CDN or storage cache?**
>
> They solve different problems, so the question is usually "which problem do I have?". If users far from your Region wait on **network round trips** for content that's the same for many users, use a CDN. If your **database** is the bottleneck because the same queries or items are read repeatedly, use a storage cache. Crumb & Co. has both problems, so it needs both: CloudFront for the gallery, ElastiCache for the dashboard.

### Hit ratio: the number that decides everything

The **hit ratio** (or hit rate) is the fraction of requests served from the cache. The **effective latency** is:

```
effective latency = hit_ratio × cache_latency + (1 − hit_ratio) × (cache_latency + origin_latency)
```

With a 1 ms cache and a 50 ms query:

| Hit ratio | Effective latency | Load reaching the database |
|---|---|---|
| 0% | 51 ms | 100% |
| 80% | 11 ms | 20% |
| 95% | 3.5 ms | 5% |
| 99% | 1.5 ms | 1% |

Two lessons. First, the last few percentage points matter enormously: going from 95% to 99% cuts database load by a factor of five. Second, **a cache is also a load shield**. At a 99% hit rate the database is sized for 1% of the traffic, which is wonderful until the cache is empty and it suddenly sees 100% (see "Cache avalanche" below).

### What's worth caching

Caching pays off when data is:

- **Read much more often than it's written** (a cake gallery: written once, viewed thousands of times).
- **Expensive to produce** (an aggregation query, a rendered page, a call to a slow third-party API).
- **Tolerant of being slightly stale** (a menu that's a minute old is fine; a bank balance used to approve a payment is not).
- **Skewed in popularity**: a small set of items gets most of the traffic. Real workloads usually are, roughly following a Zipf or "80/20" distribution, which is why a cache much smaller than the dataset can have a high hit ratio.

Don't cache data that's unique per request, changes on almost every read, or must be exactly current for correctness. And remember the most important rule: **caching is an optimisation, so correctness must not depend on it.** If the system computes wrong answers when the cache is empty or stale beyond its TTL, the cache has become part of your data model, and that needs a much more careful design.

## The cache hierarchy

Caches stack. A single image request from Crumb & Co.'s mobile app can pass through half a dozen of them:

```text
 ┌────────────┐   ┌───────────────┐   ┌──────────────────┐   ┌──────────────┐
 │ App / web  │──►│ CloudFront    │──►│ CloudFront       │──►│ Origin       │
 │ browser    │   │ edge location │   │ regional edge    │   │ Shield       │──┐
 │ cache      │   │ (PoP)         │   │ cache            │   │ (optional)   │  │
 └────────────┘   └───────────────┘   └──────────────────┘   └──────────────┘  │
                                                                               ▼
       ┌───────────────────────────── your Region ─────────────────────────────────┐
       │  Load balancer ─► App server ─► in-process cache ─► ElastiCache / DAX ─►  │
       │                   (local)       (memory of this    (shared, in memory)    │
       │                                  process)                                 │
       │                       ─► Database ─► buffer pool ─► OS page cache ─► disk │
       └───────────────────────────────────────────────────────────────────────────┘
```

Each layer is smaller and faster than the one behind it, and each one that hits saves all the work behind it. The layers closest to the user save the most, but they're also the hardest to invalidate: you can purge a CloudFront path, but you can't reach into a customer's browser. Designing a caching strategy means deciding, for each kind of data, **which layers may hold it and for how long**.

The rest of this post goes through the hierarchy from the outside in.

## CDNs from zero

### The idea

Imagine watching a video stored in a data centre on another continent. Every chunk of video crosses an ocean. The fix is obvious: put a copy of the popular videos on a server **close to the viewer**.

That nearby server doesn't need to be a full copy of the origin:

- It's **smaller**. It holds only the content that's popular *in its area*, not everything. Making every location as big as the origin would defeat the point of centralising storage.
- It's **dumb**. It doesn't run the application's logic; it serves content by key (a URL). The viewer still talks to the real application for the small, dynamic parts (log in, get the list of videos and their IDs), then fetches the large, static bytes from the nearby server.

A **content delivery network (CDN)** is a large, worldwide fleet of such servers, grouped into **points of presence (PoPs)** in many cities, plus the routing that sends each user to a nearby one (usually via DNS or anycast). It's a **transparent** cache: when the PoP doesn't have something, it fetches it from your **origin** itself; your code never "puts" anything into the CDN.

Almost every website with images, video, scripts or downloads uses a CDN. Commercial CDNs include Akamai, Cloudflare, Fastly and Amazon CloudFront. The largest content companies build their own: **Netflix Open Connect** places Netflix-owned cache appliances *inside* internet service providers' networks, so most Netflix traffic never leaves the viewer's ISP.

Besides latency, a CDN gives you:

- **Origin offload**: the origin sees one request per object per cache rather than one per viewer.
- **Lower cost**: CDN data transfer is often cheaper than serving the same bytes from your origin, and data from AWS origins to CloudFront isn't charged as data transfer out.
- **Faster dynamic content too**: TLS handshakes terminate at the nearby PoP, and the CDN keeps warm, long-lived connections to your origin over its own backbone.
- **A security perimeter**: DDoS absorption at the edge, a web application firewall, hiding the origin.

### How a CDN request works

```mermaid
sequenceDiagram
  participant U as Viewer (Lisbon)
  participant E as Edge PoP (Lisbon)
  participant R as Regional edge cache (Frankfurt)
  participant O as Origin (S3, us-east-1)
  U->>E: GET /gallery/lemon-drizzle.jpg
  alt cached and fresh at edge
    E-->>U: 200 (X-Cache: Hit from cloudfront)
  else miss at edge
    E->>R: GET
    alt cached at regional cache
      R-->>E: 200
    else miss
      R->>O: GET
      O-->>R: 200 + Cache-Control: max-age=86400
      R-->>E: 200
    end
    E-->>U: 200 (X-Cache: Miss from cloudfront)
  end
```

The CDN stores what it fetched, so the next viewer near Lisbon gets a hit.

### Freshness: TTLs and HTTP caching headers

Every cache has the same fundamental problem: if the origin's copy changes, the cached copy is **stale**. The simplest defence is a **time to live (TTL)**: each cached object expires after a set time, and the next request after that is treated as a miss (or a revalidation, below).

TTL is a trade-off:

- **Short TTL**: fresher content, more misses, more load on the origin, slower for users.
- **Long TTL**: more hits, faster, cheaper, but a change at the origin may take up to the TTL to be visible.

For content that never changes once published (photos, videos, versioned scripts), the answer is easy: cache for a long time, even a year. For things that do change, you need either a short TTL or an explicit way to force freshness.

On the web, TTLs are controlled with standard HTTP response headers that both browsers and CDNs understand:

| Header / directive | Meaning |
|---|---|
| `Cache-Control: max-age=N` | Any cache may keep the response for N seconds |
| `Cache-Control: s-maxage=N` | Like `max-age`, but only for **shared** caches (CDNs); overrides `max-age` there |
| `Cache-Control: public` / `private` | `private` means only the user's own browser may cache it, never a CDN (per-user data) |
| `Cache-Control: no-cache` | You *may* store it, but must **revalidate** with the origin before every use |
| `Cache-Control: no-store` | Don't store it anywhere |
| `Cache-Control: immutable` | It will never change; browsers needn't even revalidate on reload |
| `Cache-Control: stale-while-revalidate=N` | After expiry, serve the stale copy for up to N more seconds while fetching a fresh one in the background |
| `ETag` / `Last-Modified` | A version identifier the cache can use to revalidate |
| `Age` | How many seconds the response has spent in a shared cache |

**Revalidation** makes expiry cheaper. When a cached object with an `ETag` expires, the cache sends a **conditional request** (`If-None-Match: "<etag>"`). If the object hasn't changed, the origin replies `304 Not Modified` with no body, and the cache marks its copy fresh again. You pay a round trip but not the transfer. CloudFront reports this as `X-Cache: RefreshHit from cloudfront`.

> **Q&A — `no-cache` or `no-store`?**
>
> Despite its name, `no-cache` **does allow caching**. It means "check with the origin before reusing this", which is cheap with ETags and is the right setting for an HTML page that must always be current. `no-store` forbids keeping any copy at all, which is right for sensitive responses (bank statements, personal data). For per-user responses that are fine to keep in the user's own browser but must never be shared, use `private`.

### Forcing freshness: invalidation vs versioned names

When content changes before its TTL expires, there are two ways to make users see the new version.

**1. Invalidate.** Tell the CDN to drop its copy: `aws cloudfront create-invalidation --paths "/gallery/lemon-drizzle.jpg"`. The next request is a miss. Downsides: it takes a little time to propagate to every PoP, it costs money beyond a free allowance, it doesn't reach browser caches, and it's easy to forget.

**2. Version the name** (also called **cache busting** or **fingerprinting**). Never change a published file; publish a *new file with a new name* instead: `app.3f9a1c.js` instead of overwriting `app.js`, or `/gallery/lemon-drizzle-v2.jpg`. The new name has never been cached anywhere, so the first request is guaranteed to fetch it from the origin, and old and new versions can coexist safely.

How does the viewer learn the new name? Through a small, **short-TTL entry point** that references the long-TTL assets: the HTML page (`index.html` with `max-age=60` or `no-cache`), a JSON manifest, or an API response ("the gallery's image list"). Build tools like Vite and webpack generate fingerprinted names and rewrite the HTML automatically. This two-tier pattern is the standard for web apps:

```text
index.html            Cache-Control: no-cache                   (always revalidated, tiny)
  └─ refers to
     assets/app.3f9a1c.js     Cache-Control: public, max-age=31536000, immutable
     assets/styles.81bd02.css Cache-Control: public, max-age=31536000, immutable
     gallery/cake-8812.jpg    Cache-Control: public, max-age=31536000, immutable
```

> **Q&A — Invalidation or versioned file names?**
>
> Prefer **versioned names** for anything you control: they're instant, free, also defeat browser caches, allow rollbacks (the old file is still there), and never serve a mix of old HTML with new scripts. Use **invalidation** for the short-TTL entry points after a deploy (`/index.html`), for content whose URL is fixed and public (a well-known `/menu.pdf`), and for emergencies (a mistake that must disappear now). If you find yourself invalidating `/*` on every deploy, you're missing versioned names.

Even with all this, users sometimes refresh and still see an old image. That's usually their *browser's* cache, which no CDN invalidation can reach. Long TTLs are only safe on names that never change.

## Amazon CloudFront in depth

**Amazon CloudFront** is AWS's CDN. At the time of writing it has more than 600 PoPs worldwide plus a set of larger **regional edge caches** that sit between the PoPs and your origin. It integrates tightly with S3, Elastic Load Balancing, API Gateway, Lambda, AWS WAF and AWS Shield. You don't manage servers; you configure a **distribution**.

### Building blocks

| Concept | What it is |
|---|---|
| **Distribution** | Your CDN configuration, with a domain like `d111111abcdef8.cloudfront.net` (and optionally your own domain, `cdn.crumbandco.example`, with a TLS certificate from ACM in `us-east-1`). |
| **Origin** | Where CloudFront fetches content on a miss: an **S3 bucket**, an Application Load Balancer, an API Gateway API, a Lambda function URL, a MediaStore/MediaPackage endpoint, any public HTTP server (custom origin), or a private resource in a VPC (**VPC origins**). |
| **Origin group** | A primary and a secondary origin; CloudFront fails over to the secondary on specified error codes. |
| **Cache behavior** | A rule matching a **path pattern** (`/api/*`, `/gallery/*`, default `*`) to an origin plus settings: allowed methods, HTTPS policy, cache policy, functions. One distribution, many behaviors: static files from S3 and `/api/*` from your load balancer on the same domain. |
| **Cache policy** | What goes into the **cache key** (which headers, cookies and query strings distinguish one cached object from another) and the **minimum, default and maximum TTL**. |
| **Origin request policy** | What CloudFront *forwards* to the origin on a miss, without adding it to the cache key. |
| **Response headers policy** | Headers CloudFront adds to responses (CORS, security headers like HSTS). |

### The cache key: the most important setting

Two requests share a cached object only if their **cache keys** are equal. By default the key is the host and path. Every header, cookie or query string you add to it **multiplies** the number of distinct objects and divides your hit ratio. A classic mistake is forwarding all cookies or the `User-Agent` header: since every user has different cookies, every request becomes a miss.

Rule: put **only what changes the response** into the cache key. If the origin needs something for logging or auth but the response doesn't vary by it, send it through an *origin request policy* instead.

AWS provides **managed cache policies**. The two you'll use most:

- **CachingOptimized**: nothing in the key except the URL path, gzip and Brotli compression supported, TTLs min 1 s / default 1 day / max 1 year.
- **CachingDisabled**: TTL 0, for dynamic APIs that you route through CloudFront for TLS, WAF and connection reuse rather than caching.

### How CloudFront chooses a TTL

The cache policy's min/default/max TTLs bound what the origin asks for:

- If the origin sends `Cache-Control: max-age` (or `s-maxage`, or `Expires`), CloudFront uses it, **clamped** between the minimum and maximum TTL.
- If the origin sends no caching headers, CloudFront uses the **default TTL**.
- If the origin sends `no-cache`, `no-store` or `private`, CloudFront doesn't cache it **when the minimum TTL is 0**. If the minimum TTL is above 0, CloudFront caches it for the minimum TTL anyway.
- **Error responses** (4xx/5xx) are cached briefly too (10 seconds by default, configurable), so a broken origin isn't hammered.

The practical consequence: set **cache headers on the objects** (S3 object metadata, or your web framework's response headers) and use the cache policy as guard rails.

### Private S3 origins: Origin Access Control

Your S3 bucket should **not** be public. Users should only reach the files through CloudFront, so that caching, HTTPS, WAF and access logs apply to every request. **Origin Access Control (OAC)** does this: CloudFront signs its requests to S3 with SigV4 as the CloudFront service principal, and the bucket policy allows only that principal, for that specific distribution.

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::crumb-gallery/*",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/EDFDVBD6EXAMPLE"
    }
  }
}
```

With **S3 Block Public Access** fully on, the bucket stays private and CloudFront still works. CDK writes this policy for you (see the lab).

> **Q&A — OAC or OAI?**
>
> **Origin Access Identity (OAI)** is the older mechanism: a special CloudFront user granted access in the bucket policy. **OAC** replaces it and is what AWS recommends for all new distributions. OAC supports SSE-KMS encrypted objects, all AWS Regions (including those launched after 2022), and `PUT`/`DELETE` through CloudFront, and it scopes access to a specific distribution. If you meet OAI in an existing setup, plan a migration; don't start new work with it.

### Restricting who can view: signed URLs and cookies

For paid or private content (a customer's own order photos), CloudFront can require **signed URLs** (one file) or **signed cookies** (many files). Your application signs them with a private key whose public key is registered in a CloudFront **key group**, with an expiry time and optionally an IP range. Don't confuse these with **S3 presigned URLs** ([post 03](03-storage-s3-ebs-efs.md)), which bypass CloudFront and go straight to S3.

### Running code at the edge

| | **CloudFront Functions** | **Lambda@Edge** |
|---|---|---|
| Language | JavaScript (a restricted runtime) | Node.js, Python |
| Runs at | Every edge location | Regional edge caches |
| Triggers | Viewer request, viewer response | Viewer and **origin** request/response |
| Execution time | Sub-millisecond limit | Seconds |
| Network / body access | No | Yes |
| Typical use | URL rewrites, redirects, header normalisation (to improve the cache key), simple auth token checks, A/B bucketing | Calling other services, generating responses, image transforms on miss |
| Cost | Very low | Higher |

A common trick is to use a CloudFront Function to **normalise** requests (lowercase paths, drop irrelevant query strings, collapse `Accept-Language` into a few values) so that more requests share a cache key.

### Origin Shield and the request path

By default each regional edge cache fetches from your origin independently, so a newly popular object can cause one origin fetch per regional cache. **Origin Shield** adds one more caching layer in a Region you choose (close to your origin): every miss funnels through it, and CloudFront **collapses** simultaneous requests for the same object into one origin fetch. Use it when your origin is expensive (a media packager, an on-premises server) or when you use several CDNs in front of the same origin.

### CloudFront and dynamic content

Even with caching disabled, putting an API behind CloudFront often makes it *faster*: TCP and TLS are set up with a nearby PoP instead of across the world, CloudFront keeps persistent connections to the origin over the AWS network, and you get WAF and Shield at the edge. Short TTLs (even 1–5 seconds) on popular, non-personalised API responses ("today's specials") can absorb enormous traffic spikes. This is sometimes called **microcaching**.

> **Q&A — CloudFront or AWS Global Accelerator?**
>
> Both use AWS's edge network to get users onto the AWS backbone quickly. **CloudFront** is an HTTP(S) proxy and **cache**: it understands URLs and headers, caches content, and runs edge functions. **Global Accelerator** doesn't cache. It gives you two static anycast IP addresses and routes **TCP or UDP** traffic to the nearest healthy regional endpoint (ALB, NLB, EC2), with fast Regional failover. Use CloudFront for websites, APIs and media; use Global Accelerator for non-HTTP protocols (gaming, VoIP, MQTT), when clients need fixed IP addresses, or for fast multi-Region failover of TCP services.

### CloudFront pricing (at the time of writing)

- Pay-as-you-go pricing charges for **data transfer out** to viewers (per GB, tiered and varying by geographic area), **HTTP(S) requests** (per 10,000), and extras: invalidations beyond the free allowance, Origin Shield requests, Functions, Lambda@Edge, real-time logs.
- The always-free tier includes **1 TB of data transfer out and 10 million requests per month**, which covers many small sites entirely.
- **Invalidations**: the first 1,000 paths per month are free, then a small charge per path. A wildcard path like `/gallery/*` counts as one path.
- **Price classes** let you exclude the most expensive geographic areas (`PriceClass_100` covers North America and Europe), which saves money if your users are concentrated there, at the cost of higher latency elsewhere.
- Data transfer from AWS origins (S3, ALB, EC2) to CloudFront is free.
- AWS has also introduced **flat-rate pricing plans** that bundle CloudFront with WAF, DDoS protection and other features for a fixed monthly price. Compare them against pay-as-you-go on the [pricing page](https://aws.amazon.com/cloudfront/pricing/).

Should a small site use CloudFront or a commercial CDN? For an AWS-hosted app, CloudFront's free tier and native S3/OAC/WAF integration make it the default. Third-party CDNs are worth evaluating for multi-cloud setups, specific edge-compute features, or pricing at very large scale, and some large companies run **multi-CDN** setups for resilience.

## Storage caches: between the app and the database

The second family of cache sits **inside your Region**, between your compute (EC2, containers, Lambda) and your storage (RDS/Aurora, DynamoDB, S3, or slow external APIs). It's fast for a different reason than a CDN: not distance, but **medium and work**. A database reads from SSD and executes a query; a storage cache returns a precomputed value from RAM.

Storage caches are almost always **in-memory key-value stores**: given a key (`orders:today:brooklyn`), return a value (a serialised result). The two open-source engines that dominate are **Memcached** and **Redis**, and Redis's open-source fork **Valkey**. ([Post 11](11-distributed-data.md) covers in-memory databases as databases; here we use them as caches.)

### Memcached

**Memcached** (2003, originally built for LiveJournal) is deliberately minimal: a big, **multithreaded**, in-memory hash table of string keys to opaque byte values, with `get`, `set`, `add`, `delete`, `incr`/`decr`, `cas` and a per-item expiry. No persistence, no replication, no data types. To store more data than one machine's RAM, you run **several independent nodes**, and the **client library** decides which node holds each key, typically with consistent hashing. The nodes don't know about each other.

### Redis and Valkey

**Redis** (2009) is an in-memory **data structure server**: values can be strings, hashes, lists, sets, sorted sets, streams, bitmaps, HyperLogLogs and geospatial indexes, each with atomic server-side operations. Commands execute on a single main thread (with I/O threading in newer versions), which makes each command atomic. It also adds:

- **Replication**: each primary can have replicas; with **automatic failover**, a replica is promoted if the primary dies.
- **Cluster mode**: data sharded across up to hundreds of shards using **16,384 hash slots**.
- **Persistence** options (snapshots, append-only file), **pub/sub**, **Lua scripting** and **transactions** (`MULTI`/`EXEC`).
- **Expiry** per key and configurable **eviction policies**.

In 2024 Redis Ltd. moved Redis away from its open-source BSD licence. The Linux Foundation forked the last open-source version as **Valkey**, which AWS, Google and others back. ElastiCache supports Valkey alongside "Redis OSS" (open-source versions up to 7.2), and Valkey is AWS's recommended and lower-priced engine. Valkey is wire-compatible: Redis clients work unchanged.

> **Q&A — Memcached or Valkey/Redis?**
>
> | | Memcached | Valkey / Redis OSS |
> |---|---|---|
> | Data model | Opaque strings/blobs | Rich data structures |
> | Threads | Multithreaded (scales up on big nodes) | Mostly single-threaded command execution (scale out with shards) |
> | Replication / failover | None: a lost node's data is gone | Replicas, automatic Multi-AZ failover |
> | Persistence / backups | None | Snapshots, backup and restore |
> | Sharding | Client-side (Auto Discovery on ElastiCache) | Server-side cluster mode |
> | Extras | — | Pub/sub, Lua, transactions, geospatial, streams, sorted sets |
>
> Choose **Memcached** only for the simplest pure caching (a string key to a blob, losing a node is acceptable, multithreaded vertical scaling is attractive). Choose **Valkey** for nearly everything else: anything needing high availability, data structures (leaderboards, counters, rate limits, sessions) or backups. Most new projects on AWS use Valkey.

### Amazon ElastiCache

**Amazon ElastiCache** is the managed service for running **Valkey, Redis OSS or Memcached**. Like RDS for MySQL and PostgreSQL, ElastiCache doesn't invent a new engine. It runs the open-source engine and handles provisioning, replication, failover, patching, backups, monitoring and scaling. It comes in two forms:

- **ElastiCache Serverless**: you create a cache and get an endpoint. It scales memory and compute automatically and replicates across AZs. You pay for data stored (GB-hours, with a minimum) and **ElastiCache Processing Units (ECPUs)** consumed. It's the easiest starting point.
- **Node-based clusters**: you choose a **node type** (EC2-like instances optimised for memory, e.g. `cache.r7g.large`), number of shards and replicas. You pay per node-hour, or less with reserved nodes. More control, often cheaper at steady high load.

ElastiCache lives **inside your VPC**: clients must be able to reach it over the private network (EC2 or containers in the VPC, or a Lambda function attached to the VPC). There's no public endpoint. Secure it with security groups, **encryption in transit (TLS)** and **at rest**, and authentication (Valkey/Redis `AUTH` tokens, role-based access control users, or IAM authentication).

#### Memcached on ElastiCache: more nodes, Auto Discovery

A Memcached cluster is a set of nodes, each a memory-optimised instance. Why several? Because one node's memory is limited; more nodes means more total cache. Each key lives on exactly one node.

How does the client know which node? The naive approach is to hard-code a scheme like "keys starting A–I on node 1, J–R on node 2, the rest on node 3". It works, but adding a node means rewriting the routing in every client, and range-based splitting is uneven. Real clients use **consistent hashing** so that adding a node moves only about 1/N of the keys (see [post 11](11-distributed-data.md#rebalancing-what-happens-when-you-add-a-node)).

ElastiCache adds **Auto Discovery**: each Memcached cluster has a **configuration endpoint**, and an Auto Discovery-capable client (the ElastiCache Cluster Client, or compatible clients) asks it for the current list of nodes, then polls periodically. When you add, remove or replace a node, clients pick up the change automatically and remap keys with consistent hashing. Your application just calls `get`/`set` on the client library.

#### Valkey/Redis on ElastiCache: shards, replicas, failover

Valkey/Redis clusters combine **both** strategies from [post 11](11-distributed-data.md):

- **Sharding.** With **cluster mode disabled**, there's one shard (one primary holding all the data). With **cluster mode enabled**, keys are spread over up to 500 shards via the 16,384 hash slots, and you can **reshard online** (add or remove shards while serving traffic).
- **Replication.** Each shard has one **primary** and **0–5 replicas**. Replicas receive changes **asynchronously** and can serve reads (eventually consistent).
- **Multi-AZ with automatic failover.** Replicas are placed in different AZs. If a primary fails, ElastiCache promotes a replica, typically within seconds to tens of seconds, and updates the DNS endpoint. Because replication is async, the last writes before a failure can be lost, which is acceptable for a cache.

Clients connect through endpoints: with cluster mode disabled, a **primary endpoint** for writes and a **reader endpoint** that spreads reads across replicas; with cluster mode enabled, a **configuration endpoint**, from which a cluster-aware client learns the slot-to-shard map and then talks to each shard directly.

```text
             cluster-aware client (knows slot → shard map)
                 │                │                 │
      ┌──────────▼─────┐ ┌────────▼───────┐ ┌───────▼────────┐
      │ Shard 1        │ │ Shard 2        │ │ Shard 3        │
      │ slots 0–5460   │ │ 5461–10922     │ │ 10923–16383    │
      │ primary (AZ-a) │ │ primary (AZ-b) │ │ primary (AZ-c) │
      │ replica (AZ-b) │ │ replica (AZ-c) │ │ replica (AZ-a) │
      └────────────────┘ └────────────────┘ └────────────────┘
```

Other ElastiCache features worth knowing: **Global Datastore** (cross-Region replication for Valkey/Redis), **data tiering** (node types that keep cold items on local SSD to cut cost per GB), **backups and snapshots**, and **CloudWatch metrics** (below).

### DAX: a transparent cache for DynamoDB

**DynamoDB Accelerator (DAX)** is a managed, in-memory cache built specifically for DynamoDB. It speaks the **DynamoDB API**: you point a DAX client at the DAX cluster endpoint instead of DynamoDB, and the same `GetItem`, `Query`, `PutItem` calls now go through the cache. Reads that hit are served in **microseconds** instead of single-digit milliseconds.

How it works:

- **Item cache**: results of `GetItem` and `BatchGetItem`, keyed by primary key. **Write-through**: when you write through DAX, it writes to DynamoDB first, and only after DynamoDB succeeds does it update its item cache.
- **Query cache**: results of `Query` and `Scan`, keyed by the request parameters. **Writes don't update or invalidate the query cache.** A cached query result stays as it is until its TTL expires, so it can be stale even when written through DAX.
- **TTLs**: both caches default to **5 minutes**, configurable per cluster.
- **Eventually consistent reads only.** A strongly consistent read or a transactional read passes straight through to DynamoDB and isn't cached.
- **Writes made directly to DynamoDB** (by another service that doesn't use DAX) don't touch DAX at all, so DAX keeps serving the old item until its TTL expires.
- **Cluster**: DAX runs in your VPC as a cluster of nodes (a primary plus read replicas across AZs) that you size and pay for per node-hour.
- **Client**: you need a DAX SDK client (for Python, the `amazon-dax-client` package, imported as `amazondax`), which mirrors boto3's interface. Plain boto3 can't talk to DAX.

DAX shines for **read-heavy, eventually-consistent-tolerant** workloads with repeated reads of the same items: product catalogues, game state, ad-tech lookups. It doesn't help write-heavy workloads, strongly consistent reads, or workloads where every read is for a different item.

> **Q&A — DAX or ElastiCache in front of DynamoDB?**
>
> | | DAX | ElastiCache (Valkey/Redis) |
> |---|---|---|
> | Works with | DynamoDB only | Anything |
> | Integration | Transparent: same API, swap the client | Your code reads and writes the cache (cache-aside) |
> | Write behaviour | Write-through for items | Whatever you implement |
> | What it caches | Items and raw query results | Anything: items, aggregates, rendered pages, computed objects |
> | Invalidation control | TTL; query cache not invalidated by writes | Full control (delete keys, events) |
> | Data structures | No | Yes |
>
> Use **DAX** when you want microsecond reads of DynamoDB items with almost no code change. Use **ElastiCache** when you want to cache **computed** results (the dashboard's "orders per shop today" aggregate is not a DynamoDB item), need fine-grained invalidation, or cache data from several sources.

### Other caches you already have

- **API Gateway caching** (REST APIs): a per-stage response cache with a configurable TTL (default 300 seconds, up to 3,600), billed hourly by cache size.
- **Database buffer pools**: RDS and Aurora keep hot pages in memory. A read replica with a warm cache can be a "cache" for read-heavy SQL. Aurora's cluster cache management keeps a designated replica's buffer warm for faster failover.
- **In-process caches in Lambda**: variables defined *outside* the handler survive between invocations on the same warm execution environment. Caching configuration, secrets (with a TTL) or reference data there avoids repeated calls.
- **The local disk**: EC2 instance store (NVMe) or EBS can cache large objects fetched from S3 (Mountpoint for Amazon S3 has an optional local cache for exactly this).

## Three ways to place a cache: side, transparent, local

Regardless of the technology, a cache relates to the application and the backing store in one of three ways.

### Side cache (look-aside)

A **side cache** is a standalone system *beside* the data path. ElastiCache and Memcached are the typical examples. The cache doesn't know your database exists, so **the application does all the work**:

1. Ask the cache for the key.
2. On a hit, use it.
3. On a miss, query the database, then put the result into the cache (with a TTL), then use it.

It's flexible (cache anything, from any source, in any shape) and there are mature products. The cost is complexity in your code: two APIs (the cache client and boto3 or SQL), and you own every consistency decision.

### Transparent (inline) cache

A **transparent cache** sits *in* the data path and fetches from the backend on a miss by itself. The application talks to it as if it were the backend. **CloudFront** is a transparent cache for HTTP origins; **DAX** is a transparent cache for DynamoDB. They're much easier to adopt, but each is tied to one specific backend (DAX can't cache Aurora). Someone had to build that integration, which is why few exist, and you get only the consistency behaviour it was built with (DAX's query cache semantics, for instance).

### Local (near) cache

A **local cache** lives **in the application process or on its machine**: an in-memory LRU map in your service, Lambda globals, files on the instance's disk. It's the fastest possible: no network hop at all. The drawbacks:

- **Each instance has its own copy.** With ten instances behind a load balancer, the same item may be cached ten times (memory waste) and a request may land on an instance that doesn't have it (lower hit ratio).
- **Instances disagree.** One instance has the fresh value, another the stale one, so users see data flip between refreshes. Invalidation must reach every instance (or rely on short TTLs).
- **It's lost** when the instance is replaced or scaled in.

Mitigations: keep local TTLs short (seconds), use local caching for small, very hot, rarely changing data (configuration, feature flags, the menu), or route requests for the same key to the same instance (consistent-hash load balancing).

### Combining them

These aren't exclusive. A common, robust design is **two-level caching**: a small local cache with a few seconds of TTL in front of a shared ElastiCache cluster in front of the database. The local tier absorbs hot keys; the shared tier gives a high overall hit ratio and survives instance churn. Add CloudFront in front of the whole thing for public content.

```text
Viewer ─► CloudFront (transparent) ─► ALB ─► App instance
                                               ├─ local LRU cache (L1, seconds)
                                               ├─ ElastiCache (L2, side cache, minutes)
                                               └─ Aurora / DynamoDB (source of truth)
```

## Caching strategies: reading and writing

The strategy defines **who** loads data into the cache and **when** the cache is updated relative to the database.

### Read strategies

**Cache-aside** (also **lazy loading**; AWS uses both names): the application checks the cache, and on a miss loads from the database and populates the cache. Only requested data is cached, and a cache failure degrades to "slower" rather than "down". The downsides: the first request for each key is slow (a **cold** cache), and data can be stale until it expires or is invalidated. This is by far the most common pattern.

```python
def get_order_summary(shop_id: str) -> dict:
    key = f"summary:v1:{shop_id}"
    cached = cache.get(key)
    if cached is not None:
        return json.loads(cached)                       # hit
    summary = query_database_for_summary(shop_id)       # miss: go to the source
    cache.set(key, json.dumps(summary), ex=60)          # populate with a TTL
    return summary
```

**Read-through**: the same flow, but the *cache* fetches from the database on a miss, not the application. That's what DAX and CloudFront do. Simpler application code, less flexibility.

**Refresh-ahead**: the cache (or a background job) reloads popular entries *before* they expire, so users never see a miss on hot keys. CloudFront's `stale-while-revalidate` support and probabilistic early refresh (below) are forms of this.

### Write strategies

When data changes, the database and the cache must somehow be reconciled:

| Strategy | On write | Pros | Cons | Fits |
|---|---|---|---|---|
| **Write-through** | Write to the database **and** the cache, synchronously, as part of the same operation | Cache always warm and (mostly) fresh for written keys | Every write pays two writes; caches data that may never be read | Read-heavy data that's read soon after writing (profiles, carts) |
| **Write-around** | Write to the database only; the cache gets the data later, on the next read miss (usually combined with deleting the old key) | No cache pollution from write-once data | First read after a write is a miss | Write-heavy, rarely-read data: logs, IoT telemetry, audit records |
| **Write-back** (write-behind) | Write to the cache only, acknowledge, flush to the database **asynchronously** later (often batched) | Fastest writes; absorbs write bursts; batching reduces DB load | **Data loss** if the cache fails before flushing; database is behind; complex | Write-heavy counters and metrics where losing a little is acceptable (view counts, likes) |
| **Invalidate on write** (cache-aside's companion) | Write to the database, then **delete** the cache key | Simple; never writes a wrong value into the cache | Next read is a miss | The default for most cache-aside systems |

> **Q&A — Write-through or write-back?**
>
> Both put new data into the cache on a write. **Write-through** writes to the database *in the same request*, so when the client hears "OK" the data is durable. It trades write latency for durability and freshness. **Write-back** acknowledges after writing only the cache and persists later, trading **durability** for write speed. If the cache node dies before flushing, the write is gone. Use write-through when the data matters, and write-back only for data you could afford to lose or reconstruct (approximate counters), or when the "cache" is itself durable (MemoryDB, or a write-ahead log).

> **Q&A — Write-around vs cache-aside (lazy loading)?**
>
> They're two halves of the same design, not alternatives. **Cache-aside** is a *read* strategy: load into the cache on a miss. **Write-around** is a *write* strategy: write to the database and don't put the new value into the cache. Combining them is common, and it's what most applications mean by "lazy loading": the cache only ever contains data that someone has read. The contrast is with write-through, where writes eagerly populate the cache.

### Delete or update the cache on write?

With cache-aside, when an order changes you could **update** the cached value with the new one, or **delete** the key and let the next read reload it. Delete is almost always safer, because of races between concurrent requests:

```text
Two writers, update-the-cache:
  W1: UPDATE db SET status='BAKING'      W2: UPDATE db SET status='READY'
  W2: cache.set(status='READY')
  W1: cache.set(status='BAKING')          ← cache now says BAKING, DB says READY, until TTL
```

Deleting is idempotent and order-independent: whichever writer deletes last, the cache ends up empty and the next read loads the truth.

Deleting isn't completely race-free, though. The classic remaining race involves a **slow reader**:

```text
  Reader R: cache miss
  Reader R: SELECT ... → gets OLD value
                                   Writer W: UPDATE db → NEW value
                                   Writer W: cache.delete(key)
  Reader R: cache.set(key, OLD)    ← stale value written after the delete
```

It needs an unlucky interleaving (the read must take longer than the write plus delete), but at high traffic unlikely things happen daily. Defences, in increasing order of effort:

1. **Always set a TTL.** Even a stale entry expires. This is the universal safety net.
2. **Delayed double delete**: delete the key, and delete it again after a short delay (longer than a typical read), for example via a delayed message.
3. **Versioned values**: store a version number (or `updatedAt`) with each cached value and refuse to overwrite a newer version with an older one (use a Lua script or `WATCH`/`MULTI` to compare-and-set atomically).
4. **Leases** (from Facebook's Memcache paper): on a miss the cache hands the reader a token; a delete invalidates outstanding tokens, so the stale `set` is rejected.
5. **Change-data-capture invalidation**: drive deletes from the database's change stream (DynamoDB Streams → Lambda → `DEL key`, or MySQL binlog consumers), so every committed change invalidates the cache, even changes made by other services or scripts.

### Cache invalidation and why it's hard

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

**Cache invalidation** means removing or marking entries that no longer match the source of truth. It's hard because the cache and the database are **two separate systems with no transaction spanning them**, which is exactly the distributed consistency problem from [post 11](11-distributed-data.md). Stale data can appear even with write-through or write-back:

- **Concurrent interleaved writes** to the database and cache, as in the races above. Since there's no atomic "write both", a crash between the two writes also leaves them out of sync.
- **The database changes data by itself.** DynamoDB **TTL** deletes expired items in the background, scheduled jobs update rows, other services write directly to the database. The cache doesn't know.
- **Derived data.** A cached aggregate ("orders per shop today") depends on many rows; a write to any of them makes it stale, and it's hard to know which cache keys to delete.

Since you can't eliminate staleness, the strategy is to **bound it and design for it**:

- Put a **TTL on every entry**. The TTL is your maximum staleness promise. Choose it per data type: seconds for stock levels, minutes for a dashboard, hours for a menu, a year for an immutable image.
- **Make the application tolerate staleness**: show "updated 30 s ago", re-check critical values against the database at the moment of commitment (the cake slot is checked with a conditional write, not the cached availability), and never make an irreversible decision on cached data alone.
- **Don't cache what can't be stale**: balances, inventory at checkout, permissions that were just revoked.

> **Q&A — Strong consistency between cache and database: is it possible?**
>
> Not cheaply. True linearizability would need every read to confirm freshness with the database, which defeats the cache, or a distributed transaction across cache and database on every write. Practical systems aim for **bounded staleness** (TTL) plus **read-your-writes** for the user who made a change: after a write, serve that user from the database or from the value just written, and delete the shared key for everyone else.

## Eviction: what to drop when the cache is full

A cache is smaller than the data behind it, so when it's full, adding an entry means **evicting** another. The **eviction policy** chooses the victim:

| Policy | Evicts | Good for | Weakness |
|---|---|---|---|
| **LRU** (least recently used) | The entry unused for longest | Most workloads, where recent use predicts future use | A one-off scan of many keys flushes the useful ones |
| **LFU** (least frequently used) | The entry with fewest accesses (with decay) | Stable popularity (top products) | Slow to adapt when popularity shifts; needs counters |
| **FIFO** | The oldest inserted | Simplicity | Ignores usage |
| **Random** | A random entry | Very cheap; surprisingly decent | Can evict hot items |
| **TTL-based** | Entries closest to expiry | Data with explicit freshness | Only considers keys with TTLs |

Real implementations approximate these. Redis/Valkey's LRU and LFU are **approximate**: on eviction they sample a few keys (5 by default, `maxmemory-samples`) and evict the best candidate among them, which is nearly as good as exact LRU at a fraction of the memory. Memcached uses a segmented LRU per slab class.

In Valkey/Redis, the `maxmemory-policy` setting chooses the behaviour when memory is full:

| Policy | Behaviour |
|---|---|
| `noeviction` | Reject writes with an error (for data stores that must not lose data) |
| `allkeys-lru` / `allkeys-lfu` / `allkeys-random` | Evict from all keys |
| `volatile-lru` / `volatile-lfu` / `volatile-random` | Evict only keys that have a TTL |
| `volatile-ttl` | Evict keys with the shortest remaining TTL |

ElastiCache's default parameter group uses **`volatile-lru`**. If none of your keys have TTLs, a full cache can't evict anything and writes start failing, one more reason to put a TTL on everything (or switch to `allkeys-lru` for a pure cache).

**Expiry is not eviction.** Expiry removes entries whose TTL has passed (Valkey/Redis does it lazily on access plus by background sampling). Eviction removes *live* entries because memory is full. Frequent eviction means your working set doesn't fit: **scale up** (bigger nodes) or **scale out** (more shards), or reduce what you cache.

> **Q&A — LRU or LFU?**
>
> **LRU** adapts quickly to changing popularity and is the safe default. Its weakness is one-off bulk access: a nightly job that reads every customer once pushes the genuinely hot items out. **LFU** protects consistently popular items from such scans, but a formerly popular item may linger. Valkey/Redis's LFU decays counts over time to reduce this. Start with `allkeys-lru` for a pure cache; switch to `allkeys-lfu` if you see scans or batch jobs destroying your hit ratio.

## When caches fail: stampedes, hot keys and friends

Caches cause some of the most spectacular outages, because they hide load until the moment they don't.

### Cache stampede (thundering herd, dogpile)

A popular key expires (or is deleted). In the next 50 ms, 2,000 requests miss, and **all 2,000 run the same expensive query** against the database at once. The database slows, queries take longer, more requests pile up behind them, and the database falls over. Fixes:

- **Request coalescing** (single-flight): within a process, only one request computes the value while the others wait for its result. Across processes, use a short **lock** in the cache: `SET lock:key token NX PX 5000`. The winner recomputes; the losers wait briefly and re-read, or serve a stale copy.
- **Serve stale while revalidating**: keep a "soft" expiry inside the value and a longer "hard" TTL on the key. After the soft expiry, one request refreshes in the background while everyone else keeps getting the slightly stale value. CloudFront's support for `stale-while-revalidate` does this at the edge.
- **Probabilistic early expiration** (the "XFetch" algorithm): each reader recomputes slightly before expiry with a probability that rises as expiry approaches, so typically one request refreshes it early.
- **Refresh-ahead** for a known set of hot keys, using a background job.

CloudFront and Origin Shield do request collapsing for you; in your own cache-aside code you have to build it.

### Cache avalanche: mass expiry or a cold cache

Many keys expire **at the same moment**: they were all loaded by the same warm-up job with the same TTL. Or the whole cache is empty after a failover, a flush, or a fresh deployment. The database suddenly receives the traffic the cache was absorbing. Fixes:

- **Add jitter to TTLs**: `ttl = 300 + random.randint(0, 60)`, so expirations spread out.
- **Size the database for a cold cache**, or at least to survive one while the cache warms. If it can't, the cache is no longer an optimisation but a critical dependency, and must be run as one (replicas, Multi-AZ, alarms).
- **Warm the cache** before shifting traffic to it, and use **circuit breakers and load shedding** ([post 14](14-resilience-patterns.md)) so a struggling database fails fast instead of collapsing.
- Use replicas with **Multi-AZ failover** so losing a node doesn't mean losing the cache.

### Hot keys

One key gets a huge share of traffic: the homepage's "featured cakes" list, a celebrity's profile, a flash-sale item. In a sharded cache, one key lives on **one shard**, so that shard's CPU or network saturates while the others idle. That's the same hot-partition problem as in databases. Fixes:

- A **local (L1) cache** for the hottest keys, with a TTL of a few seconds, which removes most of the traffic before it reaches the shared cache.
- **Read replicas** for the shard (Valkey/Redis), with reads spread across them.
- **Key replication**: store N copies (`featured:0` … `featured:9`) on different shards and read a random one. That's write sharding in reverse.
- Push it out to **CloudFront** with a short TTL if it's public.

### Cache penetration: requests for things that don't exist

Requests for keys that don't exist in the database (a typo, a deleted order, or an attacker requesting random IDs) **always miss** the cache and always hit the database. Fixes:

- **Negative caching**: cache "not found" too, with a short TTL (DAX and CloudFront do this for you).
- A **Bloom filter** of existing IDs in front of the cache, to reject impossible keys cheaply.
- Input validation and rate limiting (AWS WAF at the edge).

### Other ways caches go wrong

- **Caching personalised responses publicly.** A response containing one user's data cached by a CDN under a shared key is served to everyone: a real, recurring source of data leaks. Mark per-user responses `private` or `no-store`, keep `Authorization` and session cookies out of shared caches, and review cache keys whenever you add personalisation.
- **Cache key collisions** after a code change: a new deploy reads cached objects written by the old code in an incompatible format. Put a **version in the key** (`summary:v2:…`).
- **Serialisation cost**: caching a large object and deserialising it on every hit can cost more than the query it replaced. Cache what you need, in a compact form.
- **Unbounded keys**: caching every search query string fills memory with entries that are each read once. Cache only what repeats.

## Hands-on lab: CloudFront in front of a private S3 bucket, and a cache-aside service

Two parts:

- **Part A (AWS, CDK)**: Crumb & Co.'s cake gallery behind CloudFront: private S3 bucket with OAC, a short-TTL `index.html`, long-TTL versioned assets. You'll watch misses turn into hits and run an invalidation.
- **Part B (local, free)**: a cache-aside service in Python against a local Valkey container, with TTL jitter, delete-on-write, and stampede protection.

> **Cost:** Part A fits within CloudFront's and S3's free tiers for a handful of requests (always-free tier: 1 TB transfer and 10 million requests per month; invalidations: first 1,000 paths per month free). Part B runs on your machine. A real ElastiCache cluster is not created, because it has no free tier for new accounts and would bill by the hour. See the note at the end for how you'd provision one with CDK.

### Prerequisites

The toolchain from [post 08](08-infrastructure-as-code.md): AWS CLI v2 configured for `us-east-1`, Node.js 20+, the CDK CLI, a bootstrapped account/Region. For Part B: Docker and Python 3.10+.

### Part A, Step 1: Create the project and the site files

```bash
mkdir cake-cdn && cd cake-cdn
cdk init app --language typescript
mkdir -p site/html site/assets
```

`site/html/index.html` (the short-TTL entry point; it names the versioned asset):

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Crumb &amp; Co. cake gallery</title>
    <link rel="stylesheet" href="/assets/gallery.v1.css" />
  </head>
  <body>
    <h1>Cake gallery</h1>
    <p>Version 1</p>
  </body>
</html>
```

`site/assets/gallery.v1.css` (a long-TTL, never-modified asset):

```css
body { font-family: system-ui, sans-serif; background: #fff8f0; color: #4a2c2a; }
```

### Part A, Step 2: Define the stack

Replace `lib/cake-cdn-stack.ts` with:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as s3deploy from 'aws-cdk-lib/aws-s3-deployment';
import * as cloudfront from 'aws-cdk-lib/aws-cloudfront';
import * as origins from 'aws-cdk-lib/aws-cloudfront-origins';

export class CakeCdnStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // Private bucket: no public access at all. Only CloudFront (via OAC) can read it.
    const bucket = new s3.Bucket(this, 'GalleryBucket', {
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      enforceSSL: true,
      removalPolicy: cdk.RemovalPolicy.DESTROY, // lab only
      autoDeleteObjects: true,                  // lab only
    });

    const distribution = new cloudfront.Distribution(this, 'GalleryCdn', {
      defaultBehavior: {
        // Creates an Origin Access Control and the matching bucket policy for us.
        origin: origins.S3BucketOrigin.withOriginAccessControl(bucket),
        viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
        // Cache key = path only; TTL min 1s / default 1d / max 1y; origin headers win within bounds.
        cachePolicy: cloudfront.CachePolicy.CACHING_OPTIMIZED,
      },
      defaultRootObject: 'index.html',
      priceClass: cloudfront.PriceClass.PRICE_CLASS_100,
    });

    // Long-lived, versioned assets: cache for a year, never change them in place.
    new s3deploy.BucketDeployment(this, 'DeployAssets', {
      sources: [s3deploy.Source.asset('./site/assets')],
      destinationBucket: bucket,
      destinationKeyPrefix: 'assets/',
      cacheControl: [s3deploy.CacheControl.fromString('public, max-age=31536000, immutable')],
      prune: false,
    });

    // Short-lived entry point: browsers and CloudFront keep it for 60 seconds.
    new s3deploy.BucketDeployment(this, 'DeployHtml', {
      sources: [s3deploy.Source.asset('./site/html')],
      destinationBucket: bucket,
      cacheControl: [s3deploy.CacheControl.fromString('public, max-age=60')],
      prune: false,
    });

    new cdk.CfnOutput(this, 'Url', { value: `https://${distribution.distributionDomainName}` });
    new cdk.CfnOutput(this, 'DistributionId', { value: distribution.distributionId });
    new cdk.CfnOutput(this, 'BucketName', { value: bucket.bucketName });
  }
}
```

Notes on the choices:

- `S3BucketOrigin.withOriginAccessControl` is the current CDK API for OAC. It creates the OAC and adds the bucket policy statement scoped to this distribution's ARN. The older `S3Origin` class used OAI and is deprecated.
- Two deployments with `prune: false`, because a `BucketDeployment` by default deletes any object in the bucket that isn't in its own source, so each would delete the other's files.
- `Cache-Control` is set as **S3 object metadata**, which S3 returns as a response header and CloudFront honours within the cache policy's bounds.

### Part A, Step 3: Deploy

```bash
npx cdk deploy
```

Creating a distribution takes a few minutes. Save the outputs:

```bash
STACK=CakeCdnStack
out() { aws cloudformation describe-stacks --stack-name $STACK \
  --query "Stacks[0].Outputs[?OutputKey=='$1'].OutputValue" --output text; }
URL=$(out Url); DIST=$(out DistributionId); BUCKET=$(out BucketName)
echo $URL
```

### Part A, Step 4: Prove the bucket is private

```bash
curl -s -o /dev/null -w "%{http_code}\n" "https://$BUCKET.s3.amazonaws.com/index.html"
# 403: direct access to S3 is denied
curl -s -o /dev/null -w "%{http_code}\n" "$URL/"
# 200: CloudFront, signing with OAC, is allowed
```

### Part A, Step 5: Watch misses become hits

```bash
for i in 1 2 3; do
  curl -sI "$URL/assets/gallery.v1.css" | grep -iE '^(x-cache|age|cache-control):'
  echo ---
done
```

The first response shows `x-cache: Miss from cloudfront`; the next ones show `x-cache: Hit from cloudfront` and an increasing `age` header. (Consecutive requests can occasionally land on different servers within a PoP, so you might see a second miss.) The `cache-control` header is the one you set on the object.

### Part A, Step 6: Change content, three ways

Edit `site/html/index.html` to say `Version 2` and redeploy (`npx cdk deploy`). Then:

1. **Wait for the TTL.** Fetch `$URL/` repeatedly: you'll get Version 1 until the 60-second TTL runs out, then Version 2. That's TTL-based freshness.
2. **Invalidate.** Change it to `Version 3`, redeploy, and immediately run:

   ```bash
   aws cloudfront create-invalidation --distribution-id $DIST --paths "/index.html" "/"
   aws cloudfront list-invalidations --distribution-id $DIST \
     --query "InvalidationList.Items[0].Status"
   ```

   Once the status is `Completed` (usually within a minute or two), you get Version 3 even within the TTL. (`BucketDeployment` can also do this automatically with its `distribution` and `distributionPaths` props, which is common in real pipelines.)
3. **Version the asset.** Copy `gallery.v1.css` to `gallery.v2.css` with a different background colour, point `index.html` at it, and deploy. The new CSS is fetched immediately because its name is new; `gallery.v1.css` stays cached and valid for anyone still holding the old HTML. No invalidation needed for the asset.

### Part B: Cache-aside with Valkey, locally

Start a local Valkey server and install the client (the `redis` Python package speaks the same protocol):

```bash
docker run -d --name valkey -p 6379:6379 valkey/valkey:8
python3 -m venv .venv && source .venv/bin/activate
pip install redis
```

Save as `cache_aside.py`:

```python
import json
import random
import threading
import time

import redis

cache = redis.Redis(host="localhost", port=6379, decode_responses=True)
db_queries = 0
db_lock = threading.Lock()


def slow_db_query(shop_id: str) -> dict:
    """Stand-in for an expensive aggregate query (~200 ms)."""
    global db_queries
    with db_lock:
        db_queries += 1
    time.sleep(0.2)
    return {"shop": shop_id, "orders_today": random.randint(80, 120), "at": time.time()}


def ttl_with_jitter(base: int = 60, spread: int = 15) -> int:
    return base + random.randint(0, spread)      # avoid synchronized expiry


def get_summary_naive(shop_id: str) -> dict:
    key = f"summary:v1:{shop_id}"
    if (hit := cache.get(key)) is not None:
        return json.loads(hit)
    value = slow_db_query(shop_id)
    cache.set(key, json.dumps(value), ex=ttl_with_jitter())
    return value


def get_summary_protected(shop_id: str) -> dict:
    """Cache-aside with a distributed lock so only one caller recomputes on a miss."""
    key, lock_key = f"summary:v1:{shop_id}", f"lock:summary:v1:{shop_id}"
    for _ in range(50):                                   # up to ~2.5 s of waiting
        if (hit := cache.get(key)) is not None:
            return json.loads(hit)
        if cache.set(lock_key, "1", nx=True, px=5000):    # we won: recompute
            try:
                value = slow_db_query(shop_id)
                cache.set(key, json.dumps(value), ex=ttl_with_jitter())
                return value
            finally:
                cache.delete(lock_key)
        time.sleep(0.05)                                  # someone else is computing
    return slow_db_query(shop_id)                         # fallback: give up waiting


def update_order(shop_id: str) -> None:
    """Write path: update the database (omitted), then DELETE the cache key."""
    cache.delete(f"summary:v1:{shop_id}")


def stampede(fn, n: int = 200) -> int:
    global db_queries
    cache.delete("summary:v1:brooklyn")
    db_queries = 0
    threads = [threading.Thread(target=fn, args=("brooklyn",)) for _ in range(n)]
    for t in threads: t.start()
    for t in threads: t.join()
    return db_queries


if __name__ == "__main__":
    t0 = time.perf_counter(); get_summary_naive("queens")
    t1 = time.perf_counter(); get_summary_naive("queens")
    t2 = time.perf_counter()
    print(f"miss: {(t1 - t0) * 1000:.0f} ms, hit: {(t2 - t1) * 1000:.1f} ms")

    update_order("queens")
    print("after write, key exists?", bool(cache.exists("summary:v1:queens")))

    print("stampede, naive:     ", stampede(get_summary_naive), "DB queries for 200 requests")
    print("stampede, protected: ", stampede(get_summary_protected), "DB queries for 200 requests")
```

```bash
python3 cache_aside.py
# miss: 2xx ms, hit: 0.x ms
# after write, key exists? False
# stampede, naive:      200 DB queries for 200 requests      (or close to it)
# stampede, protected:  1 DB queries for 200 requests
```

The last two lines are the whole stampede problem in miniature: without coalescing, every concurrent miss hits the database. This simple lock has known limits (if the holder takes longer than the lock's expiry, a second one can start), and production code adds a stale-value fallback. But the principle is the same.

You can also watch the cache directly:

```bash
docker exec -it valkey valkey-cli
> KEYS summary:*            # fine on a tiny local instance; never on production (use SCAN)
> TTL summary:v1:brooklyn   # remaining seconds, somewhere between 60 and 75 (jitter)
> INFO stats                # keyspace_hits, keyspace_misses, evicted_keys
```

**Taking it to AWS.** In a real deployment the same code points at an ElastiCache endpoint with TLS enabled (`ssl=True`), from compute inside the same VPC. In CDK, ElastiCache has only low-level (L1) constructs, e.g. `new elasticache.CfnServerlessCache(this, 'Cache', { engine: 'valkey', serverlessCacheName: 'crumb-cache', subnetIds, securityGroupIds })`, plus a VPC, a security group allowing port 6379 from your application's security group, and your Lambda or containers attached to that VPC. Serverless Valkey bills a minimum amount of data storage per hour even when idle, so it isn't free; check the [pricing page](https://aws.amazon.com/elasticache/pricing/) before creating one.

### Clean up

```bash
# Part A: delete the distribution, the bucket and its objects
npx cdk destroy

# Part B: remove the local container and virtualenv
docker rm -f valkey
deactivate && rm -rf .venv
```

Deleting a CloudFront distribution requires disabling it first, and CloudFormation handles that, so `cdk destroy` can take several minutes. Afterwards, check the CloudFront console to confirm the distribution is gone, and the S3 console to confirm the bucket is gone (`autoDeleteObjects` empties it first).

## Production practice

### Security

- **Never make the origin bucket public**: OAC plus Block Public Access. For ALB origins, restrict inbound traffic to CloudFront (AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing`, plus a secret custom header, or VPC origins).
- **HTTPS everywhere**: `REDIRECT_TO_HTTPS` for viewers, and HTTPS to the origin. Custom-domain certificates must come from ACM in `us-east-1`.
- **Attach AWS WAF** to public distributions (managed rule groups, rate-based rules). Shield Standard is included automatically.
- **Never cache personalised data under a shared key** (see above). Separate behaviors for `/api/me/*` with `CachingDisabled` are a good habit.
- **ElastiCache**: private subnets only, tight security groups, TLS in transit, encryption at rest, `AUTH`/RBAC or IAM authentication, and don't put secrets or personal data in the cache unless you're encrypting and protecting it like the database.

### Cost

- CloudFront often **lowers** total cost: the origin serves fewer requests and S3 → CloudFront transfer is free. Watch the cache hit ratio in CloudFront's reports; a low ratio means you're paying for a proxy, not a cache.
- ElastiCache is billed whether it's busy or not (per node-hour, or serverless storage minimum plus ECPUs). Right-size by watching memory and CPU; consider Valkey (lower price), Graviton node types, reserved nodes, and data tiering for large, mostly-cold datasets.
- A cache that reduces your database instance size or DynamoDB read capacity can pay for itself; one that doesn't is an expense. Measure before and after.

### Monitoring

| Metric | Service | What it tells you |
|---|---|---|
| `CacheHitRate` (and `CacheHits`/`CacheMisses`) | ElastiCache | The core health metric. Watch for drops after deploys (key changes) |
| `Evictions` | ElastiCache | Memory pressure. Steady evictions mean the working set doesn't fit |
| `DatabaseMemoryUsagePercentage` | ElastiCache | How full the cache is |
| `EngineCPUUtilization` | ElastiCache (Valkey/Redis) | The single main thread's load. Hot keys or slow commands show up here |
| `CurrConnections`, `NewConnections` | ElastiCache | Connection leaks or storms. Reuse connections; in Lambda, create the client outside the handler |
| `ReplicationLag` | ElastiCache | How stale replica reads may be |
| `CacheHitRate`, `OriginLatency`, `4xx/5xxErrorRate` | CloudFront (with additional metrics enabled) | Edge effectiveness and origin health |
| `ItemCacheHits`/`Misses`, `QueryCacheHits`/`Misses` | DAX | Whether DAX is earning its keep |

### Design checklist

- [ ] Every cached entry has a **TTL**, chosen per data type and documented as the staleness bound.
- [ ] The write path **deletes** (or versions) cache keys; the read path tolerates misses.
- [ ] **Cache keys** contain a schema version and only the inputs that change the result.
- [ ] Hot keys and stampedes are handled (local L1 cache, coalescing, jitter).
- [ ] The database can survive a **cold cache**, or the cache is operated as a critical, highly available component.
- [ ] The application keeps working (slower) if the cache is unreachable: short timeouts on cache calls, fall through to the database, circuit breaker.
- [ ] Personalised responses can't be served from a shared cache.
- [ ] Hit rate, evictions and memory are on a dashboard with alarms.

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| No TTL on cache entries | Stale forever after one missed invalidation; nothing evictable under `volatile-lru` | TTL on everything |
| Forwarding all headers/cookies to the cache key | CloudFront hit ratio near zero | Minimal cache key; origin request policy for the rest |
| Updating (not deleting) the cache on write | Races leave old values cached | Delete on write, TTL as backstop |
| Same TTL for everything loaded at once | Mass expiry → avalanche | TTL jitter |
| Invalidating `/*` on every deploy | Cost, slow rollouts, browser caches still stale | Fingerprinted asset names |
| Treating the cache as the source of truth | Data loss on failover or eviction | Durable database behind it, or MemoryDB |
| Creating a new cache connection per request (especially in Lambda) | Connection storms, latency | Reuse clients across invocations |
| Using `KEYS *` in production | Blocks the single thread, stalls every client | `SCAN` |

## How this connects to the rest of the series

- [03 — S3](03-storage-s3-ebs-efs.md): the typical CloudFront origin, its consistency model, presigned URLs vs CloudFront signed URLs.
- [04 — Networking and VPC](04-networking-vpc.md): ElastiCache and DAX live in your VPC; security groups and private subnets decide who can reach them.
- [07 — Serverless](07-serverless-and-microservices.md): API Gateway caching, Lambda in-process caches, and connecting Lambda to a VPC-only cache.
- [10 — DynamoDB](10-nosql-dynamodb.md): DAX, Streams-driven invalidation, and DynamoDB TTL as a source of silent staleness.
- [11 — Distributed data](11-distributed-data.md): sharding, replication and consistency, which caches inherit: Valkey cluster slots, async replicas, bounded staleness.
- [14 — Resilience patterns](14-resilience-patterns.md): timeouts, circuit breakers and load shedding that keep a cache failure from becoming a database outage.
- [16 — Observability](16-observability.md): alarms on hit rate, evictions and origin errors.
- [17 — Scaling and load balancing](17-scaling-and-load-balancing.md): stateless instances, and why local caches and load balancers interact.

## References

- CloudFront: [How CloudFront delivers content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- CloudFront: [Manage how long content stays in the cache (expiration)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
- CloudFront: [Use managed cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- CloudFront: [Restrict access to an Amazon S3 origin (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- CloudFront: [Invalidate files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html)
- CloudFront: [Use Amazon CloudFront Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html)
- CloudFront: [Differences between CloudFront Functions and Lambda@Edge](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html)
- CloudFront: [Pricing](https://aws.amazon.com/cloudfront/pricing/)
- ElastiCache: [What is Amazon ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- ElastiCache: [Caching strategies](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html)
- ElastiCache: [Comparing Valkey, Memcached, and Redis OSS](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html)
- ElastiCache: [Automatically identify nodes in your cluster (Memcached Auto Discovery)](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoDiscovery.html)
- ElastiCache: [Python tutorial](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ElastiCache-Getting-Started-Tutorials-Python.html)
- ElastiCache: [Pricing](https://aws.amazon.com/elasticache/pricing/)
- DynamoDB: [In-memory acceleration with DAX](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.html) and [DAX and DynamoDB consistency models](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.consistency.html)
- AWS Database Blog: [Amazon DynamoDB Accelerator (DAX): A read-through/write-through cache for DynamoDB](https://aws.amazon.com/blogs/database/amazon-dynamodb-accelerator-dax-a-read-throughwrite-through-cache-for-dynamodb/)
- API Gateway: [Cache settings for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html)
- Nishtala et al., "Scaling Memcache at Facebook", NSDI 2013 (leases, stampedes, regional invalidation).
- Vattani, Chierichetti, Lowenstein, "Optimal Probabilistic Cache Stampede Prevention", VLDB 2015 (XFetch).
- MDN Web Docs: [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- Martin Kleppmann, *Designing Data-Intensive Applications*: ch. 3 (in-memory databases), ch. 5 (replication lag, which caches share), ch. 11 (change data capture for keeping derived data such as caches in sync).
