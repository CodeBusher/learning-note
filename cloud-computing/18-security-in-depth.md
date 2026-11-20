# Security in Depth on AWS: Encryption, KMS, Secrets, WAF, and Threat Detection

This post is for developers who have learned the basics of AWS permissions and now need to secure a real application: protect data on disk and on the wire, keep passwords and API keys out of code, block attacks at the edge, and find out quickly when something goes wrong. We start from first principles (what "secure" means, how encryption works), then go deep into AWS KMS and envelope encryption, Secrets Manager and Parameter Store, WAF and Shield, CloudTrail, GuardDuty and Security Hub, and finish with a CDK lab that encrypts data with your own key, reads a secret safely, and audits every key use. You'll come away able to design the security layers of a production AWS workload and explain why each layer is there.

## TL;DR

- **Defence in depth** means stacking independent controls (identity, network, edge, data encryption, secrets handling, detection and response) so that one failure doesn't become a breach. IAM least privilege ([IAM post](02-iam.md)) is the foundation, not the whole building.
- **Encrypt at rest and in transit, everywhere.** Most AWS storage services encrypt at rest by default now; your decisions are *which key* (AWS owned, AWS managed or **customer managed KMS key**) and enforcing TLS (for example, deny S3 requests where `aws:SecureTransport` is false).
- **KMS** keys never leave KMS's hardware security modules unencrypted. Services use **envelope encryption**: KMS generates a **data key**, the data is encrypted locally with the data key, and only the small data key is encrypted under the KMS key. That's why KMS can protect terabytes while its `Encrypt` API accepts only 4 KB. Access is controlled by the **key policy** (required on every key) plus IAM and grants, and every use is logged in CloudTrail.
- Store credentials in **Secrets Manager** when you need rotation, cross-region replication or larger secrets; use **Parameter Store** (`SecureString`) for configuration and simple secrets at lower or zero cost. Never put plaintext secrets in code, environment variables in IaC templates, or AMIs.
- At the edge, **AWS WAF** filters layer-7 attacks (SQL injection, bots, request floods via rate-based rules) on CloudFront, ALB, API Gateway and others; **Shield Standard** (free, automatic) absorbs common layer-3/4 DDoS; **Shield Advanced** adds response-team support and cost protection.
- **CloudTrail** records who did what through the AWS API (keep an organization trail to S3, with log file validation). **GuardDuty** continuously analyzes CloudTrail, VPC flow logs and DNS logs for threats. **Security Hub** checks your configuration against best-practice standards and aggregates findings. Route findings through **EventBridge** to automated response.

## The problem: what Crumb & Co. needs to protect

**Crumb & Co.** is a bakery that takes custom cake orders online: customers upload a photo of the cake they want, and bakers see the list. It has grown: there's a mobile app, a payment integration, several shops. Its data now includes customer names, phone numbers, delivery addresses and a payment provider API key.

Things that can go wrong, all of which have happened to real companies:

1. A developer commits the payment API key to a public Git repository. Bots scrape GitHub for keys within minutes.
2. An S3 bucket of customer photos is accidentally made public.
3. A compromised laptop's long-lived access keys are used to mine cryptocurrency on hundreds of EC2 instances.
4. An attacker sends `' OR 1=1 --` into the order search form.
5. A botnet floods the checkout page the week before Mother's Day.
6. A disgruntled ex-contractor deletes the order table, and nobody can tell who did it or when.
7. A backup disk is copied out of the account and read elsewhere.

No single control stops all of these. That's the core idea of this post.

## Security fundamentals from zero

### Vocabulary

Some terms recur constantly (several are introduced in the [IAM post](02-iam.md); here's the full set):

- **Authentication** (*who are you?*): proving an identity, with **credentials** such as a password, an access key or temporary role credentials. **Authorization** (*what may you do?*): deciding whether an authenticated identity may perform an action on a resource. IAM handles both for AWS APIs.
- **Principle of least privilege**: every identity gets only the permissions it needs, for only as long as it needs them.
- **Confidentiality, integrity, availability (the CIA triad)**: data is seen only by those allowed (confidentiality), isn't changed without detection (integrity), and is there when needed (availability). Encryption mostly serves confidentiality; hashing and signatures serve integrity; DDoS protection and backups serve availability.
- **Threat model**: a list of who might attack, what they want, and how. Security work without a threat model tends to protect the wrong things.
- **Attack surface**: everything an attacker can reach: open ports, public endpoints, IAM users with keys, people with console access.
- **Blast radius**: how much damage one compromised component can do. Least privilege and account separation shrink it.

### Defence in depth

**Defence in depth** is a design principle borrowed from military fortification: several independent layers of protection, so that an attacker who gets through one meets the next, and you get chances to detect them along the way. In AWS terms:

```
  ┌──────────────────────────────────────────────────────────────┐
  │ Governance:  Organizations, SCPs, separate accounts           │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │ Edge:  CloudFront, WAF, Shield                          │  │
  │  │  ┌──────────────────────────────────────────────────┐  │  │
  │  │  │ Network:  VPC, private subnets, SGs, NACLs,       │  │  │
  │  │  │           VPC endpoints, Network Firewall         │  │  │
  │  │  │  ┌────────────────────────────────────────────┐  │  │  │
  │  │  │  │ Compute:  patched AMIs, IMDSv2, no SSH,    │  │  │  │
  │  │  │  │           roles not keys, Inspector        │  │  │  │
  │  │  │  │  ┌──────────────────────────────────────┐  │  │  │  │
  │  │  │  │  │ App:  input validation, authn, secrets│  │  │  │  │
  │  │  │  │  │  ┌────────────────────────────────┐  │  │  │  │  │
  │  │  │  │  │  │ Data:  KMS encryption, backups  │  │  │  │  │  │
  │  │  │  │  │  └────────────────────────────────┘  │  │  │  │  │
  │  │  │  │  └──────────────────────────────────────┘  │  │  │  │
  │  │  │  └────────────────────────────────────────────┘  │  │  │
  │  │  └──────────────────────────────────────────────────┘  │  │
  │  └────────────────────────────────────────────────────────┘  │
  └──────────────────────────────────────────────────────────────┘
   Across all layers:  IAM least privilege  ·  CloudTrail logging
                       GuardDuty / Security Hub detection  ·  automated response
```

Mapped back to Crumb & Co.'s list: the leaked API key (1) is prevented by Secrets Manager and limited by rotation; the public bucket (2) by Block Public Access and detected by Security Hub; the stolen access keys (3) prevented by using roles instead of keys and detected by GuardDuty; SQL injection (4) blocked by parameterized queries *and* WAF; the flood (5) absorbed by Shield and WAF rate limits; the mystery deletion (6) answered by CloudTrail and limited by least privilege and backups; the copied disk (7) useless without access to the KMS key.

The [shared responsibility model](01-cloud-and-aws-fundamentals.md) says AWS secures the cloud itself (data centres, hardware, hypervisors, managed-service software) while you secure what you put *in* it: identities, configuration, data, network rules, your code. Everything in this post is on your side of the line.

## Encryption from zero

### Symmetric, asymmetric, hashing

**Encryption** turns readable **plaintext** into unreadable **ciphertext** using a **key**; **decryption** reverses it with the right key.

- **Symmetric encryption** uses one secret key for both directions. It's fast and works on any amount of data. **AES-256** (Advanced Encryption Standard with a 256-bit key) is the standard; **AES-GCM** mode also detects tampering (it's *authenticated* encryption). The hard part is sharing the key safely.
- **Asymmetric (public-key) encryption** uses a key pair: a **public key** anyone can have and a **private key** only the owner has. Data encrypted with the public key can only be decrypted with the private key; data **signed** with the private key can be verified by anyone with the public key. Algorithms: RSA, elliptic-curve (ECC). It's slow and limited to small payloads, so it's used to exchange symmetric keys and to sign things, not to encrypt bulk data.
- **Hashing** (SHA-256 and friends) maps data to a fixed-size fingerprint, one-way. There's no key and nothing to decrypt. **HMAC** is a keyed hash that proves a message came from someone holding the key.

> **Q&A — Hashing or encryption?**
>
> Encryption is reversible by design: you encrypt something you'll need to read again (a customer's address). Hashing is one-way: you hash something you only need to *compare* (a password, a file's integrity). Store user passwords with a slow, salted password hash (bcrypt, scrypt, Argon2), never with encryption, because if the key leaks every password leaks; and never with a fast hash like plain SHA-256, which is easy to brute-force. Better still, let a service such as Amazon Cognito handle passwords for you.

### At rest vs in transit

- **Encryption at rest** protects stored data: disks, database files, objects, backups, snapshots. It defends against someone obtaining the storage itself (a stolen drive, a copied snapshot, a misdirected backup).
- **Encryption in transit** protects data moving across a network, using **TLS** (Transport Layer Security, the "S" in HTTPS). It defends against eavesdropping and tampering on the wire.

> **Q&A — If my data is encrypted at rest, why do I need TLS, and vice versa?**
>
> They defend against different attackers. At-rest encryption does nothing while data travels; TLS does nothing once data lands on disk. And notice what neither protects against: an attacker who uses *valid credentials* to read data through the normal API. Services decrypt transparently for any caller with permission, so a leaked access key with `s3:GetObject` (and access to the KMS key) reads plaintext. That's why encryption is one layer, and IAM, detection and key policies are others. A customer managed KMS key helps precisely here: it adds a second, separately controlled permission (`kms:Decrypt`) that the attacker must also have.

There's a third category, **client-side encryption**: you encrypt data in your application before sending it to AWS, so the service only ever stores ciphertext. It protects against misconfigured service access, at the cost of losing server-side features like search. The **AWS Encryption SDK** and **DynamoDB Encryption Client** (now the AWS Database Encryption SDK) implement it with KMS keys.

## AWS KMS in depth

### What KMS is

**AWS Key Management Service (KMS)** creates and controls cryptographic keys and performs cryptographic operations with them. The defining property: **KMS keys never leave KMS unencrypted.** They're generated and used inside **hardware security modules (HSMs)**, tamper-resistant devices validated under FIPS 140-3 Security Level 3 (at the time of writing). You never see the key material; you send data to KMS and ask it to encrypt, decrypt, sign or generate keys.

Almost every AWS service that stores data integrates with KMS: S3, EBS, RDS, Aurora, DynamoDB, Lambda (environment variables), SQS, SNS, Secrets Manager, CloudWatch Logs, CloudTrail, Kinesis and dozens more.

### Key types and ownership

**By who owns and manages them:**

| | **AWS owned key** | **AWS managed key** | **Customer managed key** |
|---|---|---|---|
| Visible in your account | No | Yes, alias `aws/<service>` (e.g. `aws/s3`) | Yes |
| Who creates it | AWS, shared across accounts | AWS, on first use, per service per region | You |
| Key policy | Not visible | Fixed; you can't change it | You write it |
| Rotation | AWS decides | Automatic every year | Optional, configurable (90–2,560 days) or on demand |
| Usable across services/accounts | No | Only by its service, only in your account | Yes, as your policy allows |
| Usage logged in your CloudTrail | No | Yes | Yes |
| Monthly cost | Free | Free (pay for API requests) | $1/key/month (at the time of writing) + requests |
| Can disable/delete | No | No | Yes |

> **Q&A — AWS managed key or customer managed key?**
>
> The AWS managed key (`aws/s3`, `aws/rds`…) is free to keep and zero effort, and it's fine for many workloads. Choose a **customer managed key** when you need any of: a key policy that restricts *who* can decrypt (separating key administrators from data users), cross-account access (another account reading your encrypted snapshots or bucket), control over rotation schedules, the ability to disable the key as a kill switch, or a compliance requirement that you control key lifecycle. A common setup: one customer managed key per data classification per application per environment (e.g. `alias/crumb-prod-customer-data`).

**By what they do (key spec and usage):**

- **Symmetric encryption keys** (`SYMMETRIC_DEFAULT`, AES-256-GCM): the default and by far the most common. Used for encrypt/decrypt and generating data keys. Can't be exported.
- **Asymmetric keys** (RSA, ECC, and others): for encrypt/decrypt or sign/verify, where the public key can be downloaded and used outside AWS (e.g. clients verify a JWT signature).
- **HMAC keys**: generate and verify message authentication codes.

**Other variants**: **multi-Region keys** (related keys in several regions with the same key material, so data encrypted in one region can be decrypted in another without a cross-region call), **imported key material** (you bring your own key bytes; you're responsible for its durability), **custom key stores** backed by your own **CloudHSM** cluster or an **external key store** (XKS) outside AWS.

### Envelope encryption: how KMS protects big data

KMS's `Encrypt` API accepts at most **4 KB** of plaintext. And calling KMS over the network for every megabyte of every object would be slow and expensive. So AWS uses **envelope encryption**:

```mermaid
sequenceDiagram
    participant App as App / AWS service
    participant KMS
    participant Store as Storage (S3, EBS...)
    App->>KMS: GenerateDataKey(KeyId=crumb-key)
    KMS-->>App: plaintext data key + encrypted data key
    App->>App: AES-GCM encrypt the data with plaintext data key
    App->>App: wipe plaintext data key from memory
    App->>Store: store ciphertext + encrypted data key (side by side)
    Note over App,Store: Later, to read...
    App->>Store: fetch ciphertext + encrypted data key
    App->>KMS: Decrypt(encrypted data key)
    KMS-->>App: plaintext data key (if caller is allowed)
    App->>App: decrypt data locally
```

1. Ask KMS for a **data key** (`GenerateDataKey`). KMS returns it twice: once in plaintext, once encrypted under your KMS key (the **KMS key** is a **key encryption key**; the data key is a **data encryption key**).
2. Encrypt the data locally with the plaintext data key (fast, any size).
3. Throw away the plaintext data key. Store the encrypted data key **next to** the ciphertext, like a letter (the data) in an envelope with the locked key attached.
4. To decrypt, send the small encrypted data key to KMS (`Decrypt`); KMS checks permissions, logs the call, decrypts it with the KMS key inside the HSM, returns the plaintext data key; decrypt the data locally.

Why this design is good:

- **Performance**: only 32 bytes per object go to KMS; bulk crypto runs locally.
- **Security**: the root key never leaves the HSM. Compromising one data key exposes one object, not everything.
- **Central control and audit**: every decryption needs a `kms:Decrypt` call, which IAM and the key policy authorize and CloudTrail logs. Disable the KMS key and every data key it protects becomes undecryptable instantly.
- **Cheap rotation**: rotating the KMS key doesn't require re-encrypting the data (see below).

This is exactly what S3 does with SSE-KMS, EBS does per volume, and so on. In the lab you'll do it by hand.

> **Q&A — Why not just send all my data to KMS `Encrypt`?**
>
> Three reasons: the 4 KB limit, latency (a network round trip per call), and request quotas and cost. KMS has per-account, per-region request-rate quotas for cryptographic operations (thousands to tens of thousands per second depending on region and operation, at the time of writing) shared across all your services. Direct `Encrypt` is fine for tiny secrets (a short token); for anything else, use envelope encryption, ideally via the AWS Encryption SDK, which also caches data keys safely.

### Encryption context

An **encryption context** is a set of non-secret key-value pairs (e.g. `{"orderId": "4711", "tenant": "shop-boston"}`) that you pass to `Encrypt`/`GenerateDataKey` and must pass again, exactly, to `Decrypt`. It's cryptographically bound to the ciphertext as **additional authenticated data**. Benefits: a ciphertext swapped into the wrong record fails to decrypt; key policies can require specific context values (`kms:EncryptionContext:tenant`); and the context appears in CloudTrail, so logs show *what* was decrypted, not just *that* something was. AWS services use it too: S3 sets the object or bucket ARN as context.

### Who can use a key: key policies, IAM and grants

KMS authorization is stricter than most services:

- Every KMS key **must** have a **key policy** (a resource-based policy; see [IAM](02-iam.md) for policy anatomy). Unlike S3 or SQS, IAM policies alone grant **nothing** on a KMS key unless the key policy allows the account to delegate to IAM.
- The **default key policy** contains a statement giving the account root principal `kms:*`. That doesn't mean "root user can use it"; it means "IAM policies in this account may grant access to this key". Remove it and only principals named in the key policy can use the key.
- A good key policy separates **key administrators** (can manage, rotate, schedule deletion; cannot decrypt) from **key users** (can encrypt/decrypt; cannot change the key).
- **Grants** are lightweight, programmatic delegations ("this EBS volume attachment may decrypt with this key"), used heavily by AWS services; they're created and retired via API without editing the policy.
- Useful condition keys: `kms:ViaService` (only allow use when the request comes through a specific service, e.g. `s3.us-east-1.amazonaws.com`), `kms:CallerAccount`, `kms:EncryptionContext:*`.

A minimal key policy for an application key:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableIamPolicies",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AppMayUseKeyOnlyViaS3",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:role/crumb-orders-fn" },
      "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "kms:ViaService": "s3.us-east-1.amazonaws.com" }
      }
    }
  ]
}
```

(`"Resource": "*"` in a key policy means "this key".)

### Rotation

**Automatic key rotation** on a customer managed symmetric key generates new **key material** on a schedule (default 365 days; configurable from 90 to 2,560 days) and you can also **rotate on demand**. The key ID, ARN, alias and policy stay the same. KMS keeps all previous material, so old ciphertexts still decrypt (each ciphertext records which material encrypted it), and new encryptions use the newest material. That's why rotation never requires re-encrypting data. AWS managed keys rotate yearly automatically. Asymmetric, HMAC and imported-material keys don't support automatic rotation.

Note what rotation *does not* do: it doesn't revoke access to data encrypted before, and it doesn't re-encrypt data keys. If you believe a data key leaked, you must re-encrypt that data.

### Deleting keys: the most dangerous button in AWS

Deleting a KMS key makes **every piece of data encrypted under it permanently unrecoverable**: there's no backdoor, not even for AWS. So deletion is never immediate: you **schedule** it with a waiting period of 7 to 30 days (default 30), during which the key is unusable and you can cancel. Best practice: **disable** the key first, watch CloudTrail and CloudWatch for failed decrypt attempts (alarm on them), and only then schedule deletion. Restrict `kms:ScheduleKeyDeletion` tightly, and consider an SCP denying it.

### KMS vs CloudHSM

> **Q&A — KMS or CloudHSM?**
>
> **KMS** is a multi-tenant managed service: AWS operates the HSMs, you get an API, integrations with 100+ services, IAM-based access and CloudTrail audit, priced per key and request. **AWS CloudHSM** gives you dedicated, single-tenant HSMs in your VPC that *you* administer (users, keys, backups, clustering for HA), accessed through standard interfaces (PKCS#11, JCE, OpenSSL). Choose CloudHSM only when you need exclusive control of the HSM, standard HSM APIs for an existing application (e.g. a payments system), or a compliance rule that demands it; it costs on the order of a dollar or more per HSM-hour and you need at least two for availability. You can also connect the two: a KMS **custom key store** backed by CloudHSM gives KMS's integrations with key material in HSMs you control.

## Encryption at rest across AWS services

| Service | Default at rest | Options | Gotchas |
|---|---|---|---|
| **S3** | Always on since January 2023: SSE-S3 (AES-256, S3-managed keys) | **SSE-KMS** (AWS managed or customer managed key), **DSSE-KMS** (two layers, for compliance), **SSE-C** (you send the key with every request) | Use **S3 Bucket Keys** with SSE-KMS to cut KMS calls (and cost) by up to ~99 %; cross-account readers need KMS permissions too |
| **EBS** | Not by default, but an account-level **EBS encryption by default** setting per region forces it | AWS managed `aws/ebs` or customer managed key | Turn the setting on in every region you use; snapshots inherit encryption |
| **RDS / Aurora** | Chosen at creation | KMS key | Can't encrypt an existing unencrypted DB in place: snapshot, copy the snapshot with encryption, restore |
| **DynamoDB** | Always encrypted | AWS owned (default), AWS managed, or customer managed key | Switchable at any time |
| **EFS** | Chosen at creation | KMS key | Enforce with an SCP or Config rule |
| **SQS / SNS** | SQS: SSE-SQS by default; SNS: optional | KMS key | Producers need `kms:GenerateDataKey`; consumers `kms:Decrypt` |
| **Lambda env vars** | Encrypted with an AWS owned/managed key | Customer managed key | Encrypted at rest, but visible in plaintext to anyone with `lambda:GetFunctionConfiguration`: don't put secrets there |
| **CloudWatch Logs** | Encrypted by the service | Customer managed key per log group | Key policy must allow the logs service principal |

> **Q&A — SSE-S3 or SSE-KMS?**
>
> Both encrypt with AES-256 and are transparent to readers. **SSE-S3** is free, needs no setup, and any principal with `s3:GetObject` reads the object. **SSE-KMS** adds a second authorization check (`kms:Decrypt` on the key), a CloudTrail record of every key use, and the ability to cut off access by disabling the key, at the cost of KMS request charges (largely removed by Bucket Keys) and KMS request quotas on very high-throughput buckets. Use SSE-KMS with a customer managed key for sensitive data (customer PII, financial records); SSE-S3 is reasonable for public assets and low-sensitivity data.

## Encryption in transit

### TLS on AWS

- **AWS APIs**: all AWS service endpoints support TLS, and AWS has made TLS 1.2 the minimum across its API endpoints. SDKs and CLI use HTTPS by default.
- **Your endpoints**: terminate TLS on **CloudFront**, **ALB/NLB**, or **API Gateway** using certificates from **AWS Certificate Manager (ACM)**. Public ACM certificates are free, validated by DNS (a CNAME in Route 53) and **renew automatically**, which eliminates the classic "certificate expired at 3 a.m." outage. Select a modern security policy (TLS 1.2+, TLS 1.3 where available). See [load balancing](17-scaling-and-load-balancing.md).
- **Behind the load balancer**: inside a VPC, ALB→target traffic is often plain HTTP. If policy requires **end-to-end encryption**, use HTTPS to targets too (targets can use self-signed or private CA certificates; ALB doesn't validate target certificates), or NLB TLS pass-through. Some Nitro instance types also transparently encrypt traffic between them in hardware.
- **Databases**: RDS/Aurora support TLS; enforce it with the `rds.force_ssl` (PostgreSQL) or `require_secure_transport` (MySQL) parameter. ElastiCache supports in-transit encryption for Redis/Valkey.
- **Private CA**: **AWS Private CA** issues private certificates for internal services and mutual TLS.

### Enforcing TLS with policy

Allowing TLS isn't the same as requiring it. For S3, add a bucket policy statement that denies any request not over TLS:

```json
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
```

(In CDK, `enforceSSL: true` on a bucket adds exactly this.) The same `aws:SecureTransport` condition works on SQS and SNS resource policies.

### Keeping traffic off the internet

**VPC endpoints** ([VPC post](04-networking-vpc.md)) let instances in private subnets reach S3, DynamoDB, KMS, Secrets Manager and others without an internet path. Gateway endpoints (S3, DynamoDB) are free; interface endpoints (powered by **PrivateLink**) cost per hour per AZ plus data. Endpoint policies and the `aws:SourceVpce` / `aws:SourceVpc` condition keys let a bucket say "only accept requests coming through my VPC endpoint", which turns a stolen credential used from the internet into an access-denied.

## Secrets management

### What counts as a secret, and where it must not go

A **secret** is any value that grants access: database passwords, third-party API keys (Crumb & Co.'s payment provider key), OAuth client secrets, signing keys, webhook tokens. Places secrets leak from, in rough order of frequency:

- Source code and Git history (including "temporary" commits later deleted: Git history keeps them).
- IaC templates and `cdk.out`/CloudFormation parameters with plaintext defaults.
- Environment variables shown in consoles (Lambda, ECS task definitions), crash dumps and logs.
- AMIs, container images and their layers.
- Chat messages and tickets.

The fix: store secrets in a dedicated service, grant the application's **IAM role** permission to read *that one secret*, fetch at runtime, cache in memory, and **rotate**. For AWS's own services, avoid secrets entirely where possible: IAM roles instead of access keys, **IAM database authentication** for RDS, Secrets Manager-managed RDS master passwords.

### AWS Secrets Manager

**Secrets Manager** stores secrets (up to 64 KB, usually a JSON string), encrypted with a KMS key (the `aws/secretsmanager` managed key or your own), versioned with staging labels (`AWSCURRENT`, `AWSPENDING`, `AWSPREVIOUS`).

- **Rotation**: on a schedule (as often as every 4 hours), a **rotation Lambda function** creates a new credential, sets it in the target system (e.g. changes the DB user's password), tests it, then moves the `AWSCURRENT` label. AWS provides templates for RDS, Aurora, Redshift, DocumentDB and others, plus **managed rotation** for services that rotate on your behalf (e.g. RDS master user passwords managed by Secrets Manager, where you don't even deploy a function). The **alternating users** strategy keeps two DB users and rotates between them, so there's never a moment with no valid credential.
- **Replication**: replicate a secret to other regions for multi-region apps and disaster recovery.
- **Resource policies**: share a secret with another account.
- **Cost** (at the time of writing): $0.40 per secret per month plus $0.05 per 10,000 API calls. Cache secrets in your app (the AWS-provided caching libraries or the **AWS Parameters and Secrets Lambda Extension**) to reduce calls and latency.

### Systems Manager Parameter Store

**Parameter Store** (part of AWS Systems Manager) is a hierarchical key-value store for configuration: `/crumb/prod/orders/table-name`, `/crumb/prod/feature/new-checkout`. Parameter types: `String`, `StringList`, and **`SecureString`** (encrypted with KMS). Two tiers:

- **Standard**: free, up to 10,000 parameters per account/region, 4 KB each, no parameter policies.
- **Advanced**: paid per parameter per month, 8 KB each, more parameters, **parameter policies** (expiration, "notify if not changed in N days").

Parameter Store doesn't rotate anything for you. It can, however, *reference* Secrets Manager secrets (`/aws/reference/secretsmanager/<name>`), so an app can read both through one API.

> **Q&A — Secrets Manager or Parameter Store?**
>
> | | Secrets Manager | Parameter Store (SecureString) |
> |---|---|---|
> | Built for | Credentials with a lifecycle | Configuration, including simple secrets |
> | Automatic rotation | Yes (Lambda-based or managed) | No |
> | Max size | 64 KB | 4 KB standard / 8 KB advanced |
> | Cross-region replication | Built in | No |
> | Cross-account sharing | Resource policy | Advanced tier via RAM (limited) |
> | Generate random password | Yes (`GetRandomPassword`, CDK `generateSecretString`) | No |
> | Cost | $0.40/secret/month + API calls | Standard tier free |
> | CloudFormation dynamic references | `{{resolve:secretsmanager:...}}` | `{{resolve:ssm-secure:...}}` (limited resource support) |
>
> Use Secrets Manager for database credentials, third-party API keys you intend to rotate, and anything needing replication. Use Parameter Store for configuration values and feature flags, and for low-value secrets where cost matters. Both encrypt with KMS and both are audited by CloudTrail, so the security of storage is equivalent; the difference is lifecycle features.

## Edge protection: WAF and Shield

### Denial of service in two flavours

A **DDoS (distributed denial of service)** attack overwhelms a system with traffic from many sources.

- **Infrastructure (layer 3/4) attacks**: SYN floods, UDP reflection (DNS, NTP, memcached amplification). Huge volumes of junk packets meant to saturate links or connection tables. Defence needs enormous network capacity at the edge.
- **Application (layer 7) attacks**: floods of legitimate-looking HTTP requests (`GET /search?q=random`) that each cost your app real work. Low bandwidth, hard to tell from real users. Defence needs request inspection and rate limiting.

### AWS Shield

- **Shield Standard**: free and always on for every AWS customer. Protects against common layer-3/4 attacks on all AWS edge and regional infrastructure; strongest for resources behind **CloudFront** and **Route 53**, which sit on AWS's globally distributed edge network.
- **Shield Advanced**: a paid subscription (at the time of writing, $3,000/month per organization with a one-year commitment, plus data transfer fees) adding: enhanced detection for specific protected resources (CloudFront, Route 53, Global Accelerator, ALB, Elastic IPs), automatic layer-7 mitigation that writes WAF rules for you, 24/7 access to the **Shield Response Team (SRT)**, **cost protection** (credits for scaling charges caused by an attack), health-based detection using Route 53 health checks, and AWS WAF included at no extra cost for protected resources.

### AWS WAF

**AWS WAF** is a web application firewall. You create a **web ACL** (access control list) and associate it with a **CloudFront distribution, ALB, API Gateway REST API, AppSync GraphQL API, Cognito user pool, App Runner service or Verified Access instance**. Every HTTP request is evaluated against the web ACL's **rules** in priority order; each rule has an action: `Allow`, `Block`, `Count` (just record; use for testing), `CAPTCHA` or `Challenge` (a silent browser check).

Rule building blocks:

- **Match statements**: IP sets, geographic origin, string/regex match on any part of the request (URI, query, headers, body, cookies), size constraints, **SQL injection** and **cross-site scripting (XSS)** detection, label matching (rules can tag requests for later rules).
- **Rate-based rules**: block or challenge a client (by IP, forwarded IP, header, cookie, or combinations) sending more than N requests in a time window, optionally scoped to a path like `/login`. The primary tool against layer-7 floods and credential stuffing.
- **Managed rule groups**: curated rule sets maintained by AWS or marketplace sellers. Start with the **Core rule set (CRS)** (OWASP Top 10-style protections), **Known bad inputs**, **SQL database**, **Amazon IP reputation list**, and **Anonymous IP list**. Paid intelligent groups include **Bot Control**, **Account Takeover Prevention (ATP)** and **Account Creation Fraud Prevention (ACFP)**.
- **Web ACL capacity units (WCUs)**: each rule costs capacity; a web ACL has a capacity budget (1,500 WCUs base at the time of writing).

Pricing (at the time of writing): about $5 per web ACL per month, $1 per rule per month, and $0.60 per million requests inspected, plus fees for intelligent managed groups.

Deploy new rules in **Count** mode first, look at the WAF logs (to CloudWatch Logs, S3 or Firehose) and sampled requests to check for false positives, then switch to **Block**.

> **Q&A — WAF or Shield?**
>
> **Shield** is about *volume*: keeping your service reachable when someone throws more traffic at it than it could ever serve, mainly at the network layers. **WAF** is about *content*: inspecting each HTTP request and deciding whether it looks malicious (injection, bad bots, too many requests from one client). Shield Standard is free and automatic; WAF needs you to write or choose rules. For a public web app, put **CloudFront in front, WAF on CloudFront (or on the ALB), and rely on Shield Standard**; add Shield Advanced when downtime from attacks would cost more than its subscription.

> **Q&A — Security group or WAF?**
>
> A **security group** ([VPC post](04-networking-vpc.md)) is a stateful layer-3/4 firewall on a network interface: it allows or denies by protocol, port and source. It can't see URLs, headers or request bodies, and it only allows (no deny rules). **WAF** is layer 7: it understands HTTP and can block `?id=1 OR 1=1` while allowing `?id=1`, both on port 443. You use both: the security group lets only the load balancer reach your instances on port 80; WAF decides which HTTP requests reach the load balancer's targets at all. (And **NACLs** add stateless subnet-level allow/deny rules, useful for blocking specific IP ranges.) **AWS Network Firewall** adds managed stateful inspection and domain filtering for whole VPCs, and **Firewall Manager** applies WAF, Shield, security group and Network Firewall policies across all accounts in an organization.

## Detection: knowing when something is wrong

Prevention eventually fails; detection limits the damage. AWS gives you a stack of detective services, each answering a different question.

### AWS CloudTrail: who did what, when, from where

**CloudTrail** records API activity in your account: every console click, CLI command, SDK call and AWS service acting on your behalf becomes an **event** with the identity (user, role, assumed-role session), source IP, user agent, time, request parameters, and response or error code.

- **Management events** (control plane): creating buckets, changing security groups, `AssumeRole`, `ConsoleLogin`, KMS `Decrypt`/`GenerateDataKey`. Recorded by default.
- **Data events** (data plane): S3 object-level `GetObject`/`PutObject`, Lambda `Invoke`, DynamoDB item operations, and more. High volume; off by default; enable selectively (with **advanced event selectors**) for sensitive buckets and tables. Charged per event.
- **Network activity events**: API calls through VPC endpoints, useful for detecting data exfiltration attempts through your endpoints.
- **Insights events**: CloudTrail detects unusual *rates* of API calls or errors (a sudden spike in `TerminateInstances`) compared with your baseline.

Where events go:

- **Event history**: the last **90 days** of management events, free, searchable in the console or via `lookup-events`, per region. No setup.
- **Trails**: deliver events continuously to an **S3 bucket** (and optionally CloudWatch Logs for metric filters and alarms) for long-term retention. The first copy of management events per region in a trail is free; data events cost extra. Best practice: one **organization trail** (from AWS Organizations) covering all accounts and regions, delivered to a bucket in a dedicated, locked-down **log archive account**, with **log file integrity validation** on (CloudTrail writes signed digest files so you can prove logs weren't altered), encrypted with a KMS key, protected with S3 Object Lock if required.
- **CloudTrail Lake**: a managed store you can query with SQL for up to years of retention.

Crumb & Co.'s mystery deletion (problem 6) is answered with: "show me `DeleteTable` events on the orders table", which returns the role, session name (often the person's identity via IAM Identity Center), IP and exact time.

> **Q&A — CloudTrail, CloudWatch Logs or AWS Config?**
>
> **CloudTrail** records *API calls*: who called `PutBucketPolicy`, when, from where. **CloudWatch Logs** stores *your application's and services' logs* (what your Lambda printed, VPC flow logs, WAF logs); see [observability](16-observability.md). **AWS Config** records *resource configuration over time*: what did this security group look like last Tuesday, and does every bucket comply with "Block Public Access on"? They connect: CloudTrail tells you who changed the security group, Config tells you what it looked like before and after and whether the new state violates a rule, and CloudWatch Logs can receive CloudTrail events so a metric filter can alarm on, say, root user logins.

### Amazon GuardDuty: is someone attacking me right now?

**GuardDuty** is a managed threat-detection service. Turn it on (one click per account/region, or organization-wide with a delegated administrator) and it continuously analyzes, without you configuring the sources:

- **CloudTrail management events** (and, with **S3 Protection**, S3 data events),
- **VPC flow logs** (network traffic metadata),
- **Route 53 Resolver DNS query logs**,

plus optional protection plans: **EKS Protection** (Kubernetes audit logs), **Runtime Monitoring** (an agent for EC2, ECS/Fargate and EKS that sees processes and file access), **Malware Protection** for EBS volumes and for S3 uploads, **RDS Protection** (suspicious login activity on Aurora/RDS) and **Lambda Protection** (network activity of functions).

It uses threat intelligence feeds (known malicious IPs and domains), anomaly detection and machine learning to produce **findings**, each with a type and severity, for example:

- `CryptoCurrency:EC2/BitcoinTool.B!DNS`: an instance is talking to mining pools (Crumb & Co.'s problem 3).
- `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`: an EC2 role's temporary credentials are being used from outside AWS: someone stole them, probably via SSRF.
- `Recon:IAMUser/MaliciousIPCaller`: API calls from a known malicious IP.
- `Policy:S3/BucketBlockPublicAccessDisabled`.
- **Attack sequence** findings that correlate several signals into one multi-stage attack story.

GuardDuty doesn't block anything by itself; it detects. Its findings go to the console, to Security Hub, and to **EventBridge**, which is how you automate responses. Pricing is per volume of analyzed events and logs, with a **30-day free trial** per account that shows the estimated cost.

### AWS Security Hub: am I configured safely, and what's the big picture?

**Security Hub** does two jobs. (AWS reorganised this area in 2025: the posture-checking part is now named **Security Hub CSPM**, and a broader **Security Hub** unifies findings from GuardDuty, Inspector, Macie and posture checks into prioritised exposures. The concepts below apply to both.)

1. **Cloud security posture management (CSPM)**: it continuously runs automated **controls** against your resources (via AWS Config rules) grouped into **standards**: **AWS Foundational Security Best Practices (FSBP)**, **CIS AWS Foundations Benchmark**, **PCI DSS**, **NIST SP 800-53**, and others. Examples: "S3 buckets should have Block Public Access enabled", "CloudTrail should be enabled and encrypted", "EBS default encryption should be enabled", "IAM root user should not have access keys", "Security groups should not allow unrestricted access to port 22". You get a score and a list of failing resources.
2. **Findings aggregation**: it collects findings from GuardDuty, Inspector, Macie, IAM Access Analyzer, Firewall Manager, Config and third-party tools in one normalized format (the **AWS Security Finding Format**, ASFF), across accounts and regions (via a delegated administrator and a home **aggregation region**).

It requires AWS Config to be recording in each region for the controls.

> **Q&A — GuardDuty, Security Hub, Inspector, Macie: which does what?**
>
> | Service | Question it answers | Looks at |
> |---|---|---|
> | **GuardDuty** | Is someone behaving maliciously *right now*? | Activity: API calls, network flows, DNS, runtime |
> | **Security Hub (CSPM)** | Is my *configuration* safe? Where are all my findings? | Resource configuration vs standards; aggregates others |
> | **Inspector** | Does my *software* have known vulnerabilities? | EC2 packages, ECR container images, Lambda code/dependencies (CVEs, network reachability) |
> | **Macie** | Where is my *sensitive data*, and is it exposed? | S3 object contents (PII, credentials), bucket access settings |
> | **IAM Access Analyzer** | Who outside my zone of trust can reach my resources? Which permissions are unused? | Resource policies, IAM activity ([IAM post](02-iam.md)) |
> | **Detective** | What's the full story behind this finding? | Graph of CloudTrail, flow logs and GuardDuty findings for investigation |
>
> A sensible baseline for every account: CloudTrail organization trail, GuardDuty, Security Hub with FSBP, IAM Access Analyzer, and Inspector if you run EC2, containers or Lambda. Add Macie for buckets holding customer data.

### Automated response

Detection is only useful if someone (or something) acts. The common pattern:

```mermaid
flowchart LR
    GD[GuardDuty finding] --> EB[EventBridge rule]
    SH[Security Hub finding] --> EB
    CT[CloudTrail event e.g. root login] --> EB
    EB --> SNS[SNS → on-call / chat]
    EB --> L[Lambda / SSM Automation: contain]
    L --> Q[Quarantine instance: swap SG, snapshot EBS, tag]
    L --> R[Revoke role sessions / disable access key]
```

Examples: on `InstanceCredentialExfiltration`, revoke the role's active sessions (an inline deny policy with an `aws:TokenIssueTime` condition, which is what the IAM console's "Revoke active sessions" button does); on a crypto-mining finding, swap the instance's security group for an isolation group with no rules and snapshot its volume for forensics; on a public bucket, re-enable Block Public Access. Keep humans in the loop for destructive steps, and practise with runbooks and game days.

## Network security recap

The [VPC post](04-networking-vpc.md) covers these in detail; in a defence-in-depth design they're the network layer:

- **Private subnets** for everything except load balancers and NAT; no public IPs on instances.
- **Security groups** referencing each other (ALB SG → app SG → DB SG) instead of IP ranges; nothing open to `0.0.0.0/0` except 443 on the public load balancer.
- **No SSH/RDP from the internet**: use **SSM Session Manager**, which needs no open ports, no keys, and logs sessions.
- **IMDSv2 required** on instances, blocking SSRF-based credential theft from the metadata service.
- **VPC endpoints** for AWS services, with endpoint policies; bucket policies restricted by `aws:SourceVpce`.
- **VPC Flow Logs** for investigation (and GuardDuty, which reads flow logs independently).
- **Network Firewall** or a **GWLB** appliance fleet ([load balancing](17-scaling-and-load-balancing.md)) for egress filtering when you need to restrict which domains workloads can reach.

## Governance: the outermost layer

- **Multiple accounts.** An AWS account is the strongest isolation boundary. Separate production, staging, development, security tooling and log archive accounts, managed with **AWS Organizations** and **Control Tower**. A compromised dev account then can't touch production data.
- **Service control policies (SCPs)** and **resource control policies (RCPs)** set maximum permissions for whole accounts ([IAM post](02-iam.md)): deny leaving the organization, deny disabling CloudTrail or GuardDuty, deny regions you don't use, deny `kms:ScheduleKeyDeletion` except for a break-glass role, require encryption.
- **Root user**: MFA, no access keys, used only for the handful of tasks that require it ([fundamentals](01-cloud-and-aws-fundamentals.md)).
- **Human access through IAM Identity Center** with short-lived credentials, not IAM users with long-lived keys.
- **Backups** as a security control: **AWS Backup** with vault lock (immutable, ransomware-resistant) in a separate account.

## Hands-on lab: encrypted storage, a managed secret and an audit trail (CDK)

You'll build, in CDK (TypeScript) with a Python Lambda:

- a **customer managed KMS key** with rotation,
- an **S3 bucket** encrypted with SSE-KMS and a Bucket Key, Block Public Access, and TLS enforced,
- a **Secrets Manager** secret with a generated value, encrypted with the same key,
- an **SSM parameter** for non-secret configuration,
- a **Lambda function** that reads the secret (with caching) and writes an encrypted order record to the bucket, with least-privilege permissions granted by CDK.

Then you'll do envelope encryption by hand with boto3, prove TLS enforcement, and find the KMS calls in CloudTrail.

> **Cost note.** At the time of writing: the customer managed KMS key costs $1/month prorated hourly (cents for a lab), the secret $0.40/month prorated, KMS and Secrets Manager API calls fractions of a cent, Lambda and S3 usage within free-tier amounts. CloudTrail event history is free. Expect well under $0.10 if you clean up the same day. After `cdk destroy`, the key enters a 7-day pending-deletion window; see the KMS pricing page for how pending keys are billed.

Prerequisites: AWS CLI v2, Node.js 20+, CDK v2, a bootstrapped account/region (`us-east-1`), Python 3.10+ locally, and the [IaC post](08-infrastructure-as-code.md) basics.

### Step 1: Create the project

```bash
mkdir security-lab && cd security-lab
cdk init app --language typescript
mkdir lambda
```

### Step 2: The Lambda handler

`lambda/index.py`:

```python
import json
import os
import time
import uuid

import boto3

secrets = boto3.client("secretsmanager")
ssm = boto3.client("ssm")
s3 = boto3.client("s3")

# Simple in-memory cache: execution environments are reused between
# invocations, so we avoid calling Secrets Manager on every request.
_cache = {"value": None, "fetched_at": 0.0}
CACHE_SECONDS = 300


def get_payment_api_key() -> str:
    if _cache["value"] is None or time.time() - _cache["fetched_at"] > CACHE_SECONDS:
        resp = secrets.get_secret_value(SecretId=os.environ["SECRET_ARN"])
        _cache["value"] = json.loads(resp["SecretString"])["apiKey"]
        _cache["fetched_at"] = time.time()
    return _cache["value"]


def handler(event, context):
    api_key = get_payment_api_key()
    checkout_flag = ssm.get_parameter(Name=os.environ["FLAG_NAME"])["Parameter"]["Value"]

    order = {
        "orderId": str(uuid.uuid4()),
        "customer": event.get("customer", "Ada"),
        "cake": event.get("cake", "lemon drizzle, 3 tiers"),
        "newCheckout": checkout_flag == "on",
        # Never log or store the secret itself; prove we have it.
        "paymentKeyLoaded": len(api_key) > 0,
    }
    key = f"orders/{order['orderId']}.json"
    # No encryption parameters needed: the bucket's default (SSE-KMS) applies.
    s3.put_object(Bucket=os.environ["BUCKET"], Key=key, Body=json.dumps(order))
    print(json.dumps({"msg": "order stored", "key": key}))  # no secrets in logs
    return {"stored": key}
```

### Step 3: The stack

Replace `lib/security-lab-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as kms from 'aws-cdk-lib/aws-kms';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as secretsmanager from 'aws-cdk-lib/aws-secretsmanager';
import * as ssm from 'aws-cdk-lib/aws-ssm';
import * as lambda from 'aws-cdk-lib/aws-lambda';

export class SecurityLabStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // 1. Customer managed KMS key with automatic rotation.
    //    DESTROY + 7-day window only because this is a lab; production keys
    //    should use RETAIN and the default 30-day window.
    const key = new kms.Key(this, 'CustomerDataKey', {
      alias: 'alias/crumb-lab-customer-data',
      description: 'Crumb & Co. lab: customer data',
      enableKeyRotation: true,
      removalPolicy: cdk.RemovalPolicy.DESTROY,
      pendingWindow: cdk.Duration.days(7),
    });

    // 2. Bucket: SSE-KMS with a Bucket Key, no public access, TLS only.
    const bucket = new s3.Bucket(this, 'Orders', {
      encryption: s3.BucketEncryption.KMS,
      encryptionKey: key,
      bucketKeyEnabled: true,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      enforceSSL: true,
      versioned: true,
      removalPolicy: cdk.RemovalPolicy.DESTROY,
      autoDeleteObjects: true,
    });

    // 3. Secret with a generated value; nothing sensitive appears in the template.
    const paymentSecret = new secretsmanager.Secret(this, 'PaymentApiKey', {
      description: 'Payment provider API key (lab: randomly generated)',
      encryptionKey: key,
      generateSecretString: {
        secretStringTemplate: JSON.stringify({ provider: 'example-pay' }),
        generateStringKey: 'apiKey',
        excludePunctuation: true,
        passwordLength: 40,
      },
    });

    // 4. Non-secret configuration in Parameter Store.
    const checkoutFlag = new ssm.StringParameter(this, 'NewCheckoutFlag', {
      parameterName: '/crumb-lab/feature/new-checkout',
      stringValue: 'on',
    });

    // 5. The function, with only the permissions it needs.
    const fn = new lambda.Function(this, 'StoreOrderFn', {
      runtime: lambda.Runtime.PYTHON_3_12,
      handler: 'index.handler',
      code: lambda.Code.fromAsset('lambda'),
      timeout: cdk.Duration.seconds(10),
      environment: {
        BUCKET: bucket.bucketName,
        SECRET_ARN: paymentSecret.secretArn, // an ARN, not the secret value
        FLAG_NAME: checkoutFlag.parameterName,
      },
    });

    // grantRead on a KMS-encrypted secret also grants kms:Decrypt on the key.
    paymentSecret.grantRead(fn);
    // grantPut on a KMS-encrypted bucket also grants kms:GenerateDataKey etc.
    bucket.grantPut(fn);
    checkoutFlag.grantRead(fn);

    new cdk.CfnOutput(this, 'BucketName', { value: bucket.bucketName });
    new cdk.CfnOutput(this, 'FunctionName', { value: fn.functionName });
    new cdk.CfnOutput(this, 'KeyArn', { value: key.keyArn });
  }
}
```

Before deploying, inspect what CDK generated:

```bash
npx cdk synth > template.yaml
grep -n "aws:SecureTransport" template.yaml      # the TLS-only bucket policy
grep -n -A3 "kms:Decrypt" template.yaml          # the function's KMS permissions
```

Note that the key policy CDK generates gives the account root principal access (enabling IAM policies), and the function's IAM role receives only `kms:Decrypt`, `kms:Encrypt`, `kms:GenerateDataKey*`-style actions on this one key, `secretsmanager:GetSecretValue`/`DescribeSecret` on this one secret, `ssm:GetParameter*` on this one parameter, and `s3:PutObject*`-style actions on this one bucket. That's least privilege for free.

### Step 4: Deploy and invoke

```bash
npx cdk deploy
BUCKET=<BucketName output>
FN=<FunctionName output>
KEY_ARN=<KeyArn output>

aws lambda invoke --function-name "$FN" \
  --cli-binary-format raw-in-base64-out \
  --payload '{"customer":"Grace","cake":"chocolate, unicorn topper"}' out.json
cat out.json
```

Check how the object was encrypted:

```bash
OBJ=$(aws s3api list-objects-v2 --bucket "$BUCKET" --prefix orders/ --query 'Contents[0].Key' --output text)
aws s3api head-object --bucket "$BUCKET" --key "$OBJ" \
  --query '{sse:ServerSideEncryption,key:SSEKMSKeyId,bucketKey:BucketKeyEnabled}'
```

You'll see `"sse": "aws:kms"`, your key's ARN and `"bucketKey": true`. Reading it back works for you because your admin identity has `s3:GetObject` *and* (through the key policy's IAM delegation) `kms:Decrypt`:

```bash
aws s3 cp "s3://$BUCKET/$OBJ" -
```

Now look at the secret in the console (**Secrets Manager → PaymentApiKey…**): the value is shown only when you click **Retrieve secret value**, and that retrieval itself is logged.

### Step 5: Prove TLS is enforced

Send the same request over plain HTTP by overriding the endpoint:

```bash
aws s3api list-objects-v2 --bucket "$BUCKET" --endpoint-url http://s3.us-east-1.amazonaws.com
```

You get `AccessDenied`: the bucket policy's `aws:SecureTransport = false` deny matched. Same credentials, same action, different transport.

### Step 6: Envelope encryption by hand

To see what S3 did internally, do it yourself. Install the `cryptography` package locally (`pip install boto3 cryptography`) and save `envelope.py`:

```python
import base64
import os
import sys

import boto3
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

kms = boto3.client("kms", region_name="us-east-1")
KEY_ARN = sys.argv[1]
CONTEXT = {"purpose": "crumb-lab", "orderId": "4711"}   # encryption context


def encrypt(plaintext: bytes) -> dict:
    # 1. Ask KMS for a fresh 256-bit data key (plaintext + encrypted copy).
    dk = kms.generate_data_key(KeyId=KEY_ARN, KeySpec="AES_256", EncryptionContext=CONTEXT)
    # 2. Encrypt locally with AES-GCM.
    nonce = os.urandom(12)
    ciphertext = AESGCM(dk["Plaintext"]).encrypt(nonce, plaintext, None)
    # 3. Keep only the ENCRYPTED data key alongside the ciphertext.
    #    (Python can't truly wipe memory; real code uses the AWS Encryption SDK.)
    return {
        "encrypted_data_key": base64.b64encode(dk["CiphertextBlob"]).decode(),
        "nonce": base64.b64encode(nonce).decode(),
        "ciphertext": base64.b64encode(ciphertext).decode(),
    }


def decrypt(envelope: dict) -> bytes:
    # 4. KMS decrypts the small data key (the key ID is embedded in the blob).
    dk = kms.decrypt(
        CiphertextBlob=base64.b64decode(envelope["encrypted_data_key"]),
        EncryptionContext=CONTEXT,   # must match exactly, or decryption fails
    )
    # 5. Decrypt the data locally.
    return AESGCM(dk["Plaintext"]).decrypt(
        base64.b64decode(envelope["nonce"]), base64.b64decode(envelope["ciphertext"]), None
    )


envelope = encrypt(b"Deliver to 12 Baker Street, call +1-555-0100")
print("stored envelope:", {k: v[:24] + "..." for k, v in envelope.items()})
print("decrypted:", decrypt(envelope).decode())

# Tamper with the context: KMS refuses.
CONTEXT["orderId"] = "9999"
try:
    decrypt(envelope)
except kms.exceptions.InvalidCiphertextException:
    print("wrong encryption context -> InvalidCiphertextException")
```

Run it:

```bash
python envelope.py "$KEY_ARN"
```

Observe: the delivery address went to KMS **never**; only a 32-byte key did. Changing the encryption context makes decryption fail, which is what stops a ciphertext from being replayed into the wrong record.

### Step 7: Audit every key use in CloudTrail

KMS calls are management events, so they're in the free 90-day event history (they take a few minutes to appear):

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
  --max-results 20 \
  --query 'Events[].{time:EventTime,name:EventName,user:Username}' --output table
```

You'll see `GenerateDataKey` and `Decrypt` events from the Lambda role (via S3 and Secrets Manager) and from your own identity (the script). Pick one and print the full record:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=Decrypt --max-results 1 \
  --query 'Events[0].CloudTrailEvent' --output text | python -m json.tool
```

Look for `userIdentity` (who), `sourceIPAddress` (from where; `secretsmanager.amazonaws.com` or `s3.amazonaws.com` when a service called on someone's behalf), and `requestParameters.encryptionContext`: for your script it shows `{"purpose": "crumb-lab", "orderId": "4711"}`, for S3 the bucket ARN. This is the audit trail that answers "who read customer data, and which data".

### Step 8 (optional): Peek at GuardDuty and Security Hub

If you want to see detection services, enable them in the console in `us-east-1`. **GuardDuty** has a 30-day free trial per account; under **Settings** you can **Generate sample findings** to see what real findings look like. **Security Hub** also offers a 30-day trial and needs AWS Config recording. Remember to disable them afterwards if you don't intend to keep them (Step 9).

### Step 9: Clean up

```bash
npx cdk destroy
```

This empties and deletes the bucket (via `autoDeleteObjects`), deletes the function, parameter and secret, and **schedules the KMS key for deletion** with a 7-day waiting period. Verify:

```bash
aws kms describe-key --key-id "$KEY_ARN" --query 'KeyMetadata.KeyState'   # PendingDeletion
aws secretsmanager list-secrets --query 'SecretList[?contains(Name, `PaymentApiKey`)].Name'
```

If a secret is still listed (it may be in a scheduled-deletion state), you can delete it immediately with `aws secretsmanager delete-secret --secret-id <name> --force-delete-without-recovery`. If you enabled GuardDuty or Security Hub in Step 8 and don't want to keep them, disable them in each console (**GuardDuty → Settings → Disable**; **Security Hub → Settings → General → Disable**), and stop the AWS Config recorder if you turned it on. Delete `out.json` and `template.yaml` locally.

## Production practice

### A security baseline for every AWS account

1. Root user MFA, no root access keys; human access via IAM Identity Center ([IAM](02-iam.md)).
2. Organization CloudTrail trail to a log archive account, log file validation on, KMS-encrypted.
3. GuardDuty and Security Hub (FSBP + CIS) enabled org-wide with a delegated admin in a security account; IAM Access Analyzer on.
4. S3 Block Public Access at the **account** level; EBS encryption by default in every region.
5. SCPs: deny disabling CloudTrail/GuardDuty/Config, deny unused regions, deny leaving the organization.
6. EventBridge rules sending high-severity findings and root logins to on-call.
7. AWS Backup with vault lock for critical data.

### For each workload

- **Data**: classify it; customer managed KMS keys for sensitive classes with separated admin/user roles; encryption context where you encrypt yourself; Bucket Keys on SSE-KMS buckets.
- **Transit**: HTTPS only with ACM certificates; `enforceSSL`/`aws:SecureTransport` on buckets and queues; TLS to databases.
- **Secrets**: Secrets Manager with rotation for credentials; caching in clients; no secrets in env vars, code, images or templates; secret scanning in CI (and GitHub push protection) to catch mistakes early.
- **Edge**: CloudFront + WAF (managed core rule set, known bad inputs, IP reputation, a rate-based rule on login and checkout) in front of public apps.
- **Compute**: IMDSv2 required, Session Manager instead of SSH, Inspector scanning, patched base images.
- **Least privilege**: CDK `grant*` methods; Access Analyzer unused-access findings to trim permissions over time.

### Cost awareness

Security services cost money; budget for them rather than skipping them. Rough drivers (at the time of writing): KMS $1 per customer managed key per month plus $0.03 per 10,000 requests (Bucket Keys and data-key caching keep request costs down); Secrets Manager $0.40 per secret per month; WAF per web ACL, rule and request; GuardDuty by events and GB analyzed (use the trial's estimate); Security Hub per check and finding ingested; CloudTrail data events per 100,000 events (enable them only where needed). Shield Advanced is a deliberate business decision at $3,000/month.

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Secrets in Lambda env vars or CDK code | Visible in console/templates/Git | Secrets Manager + runtime fetch |
| Long-lived IAM user access keys on laptops and servers | Stolen keys work until noticed | Roles, Identity Center, short-lived credentials |
| Removing the root statement from a key policy without naming admins | Key becomes unmanageable (needs AWS Support) | Keep the IAM-delegation statement or name admin roles explicitly |
| Deleting a KMS key "to clean up" | Permanent data loss | Disable first, monitor, then schedule deletion with a long window |
| SSE-KMS bucket shared cross-account, key policy forgotten | Readers get `AccessDenied` from KMS | Grant `kms:Decrypt` in the key policy to the other account |
| WAF rules straight into Block | Legitimate customers blocked | Count mode first, review logs |
| CloudTrail only in one region / easily deleted | Gaps and tampering | Multi-region org trail in a separate account, SCP protection |
| GuardDuty findings sent nowhere | Detection without response | EventBridge → on-call and automation |
| Health/debug endpoints exposed publicly | Information disclosure | WAF/ALB rules, or internal-only listeners |

## How this connects to the rest of the series

- **[IAM](02-iam.md)**: identities, policies, evaluation logic, roles, SCPs and Access Analyzer; the base layer everything here builds on.
- **[Storage](03-storage-s3-ebs-efs.md)**: bucket policies, Block Public Access and S3 encryption options in context.
- **[VPC](04-networking-vpc.md)**: security groups vs NACLs, private subnets, endpoints, flow logs.
- **[EC2](05-compute-ec2.md)**: instance profiles, IMDSv2, Session Manager.
- **[Serverless](07-serverless-and-microservices.md)**: Lambda execution roles and API Gateway authorizers.
- **[IaC](08-infrastructure-as-code.md)**: CDK `grant*` methods make least privilege the easy path; never put secrets in templates.
- **[Databases](09-relational-databases-rds.md)**: encryption at creation, TLS, IAM DB auth, Secrets Manager rotation.
- **[Messaging](13-messaging-and-events.md)**: SQS/SNS encryption and EventBridge for security automation.
- **[Observability](16-observability.md)**: CloudWatch Logs metric filters and alarms on CloudTrail events.
- **[Scaling and load balancing](17-scaling-and-load-balancing.md)**: TLS termination on the ALB, WAF on the ALB, GWLB for inspection appliances.
- **[Well-Architected capstone](21-capstone-well-architected.md)**: the Security pillar ties all of this together for Crumb & Co.

## References

- [AWS Key Management Service Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS KMS concepts (keys, data keys, envelope encryption, encryption context)](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)
- [Key policies in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Rotating AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [Deleting AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html)
- [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)
- [AWS CloudHSM User Guide](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html)
- [Protecting data with encryption in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html) and [S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html)
- [Amazon EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html)
- [AWS Certificate Manager User Guide](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
- [AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) and [rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [AWS WAF, AWS Firewall Manager, and AWS Shield Advanced Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS WAF managed rule groups](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-list.html)
- [AWS Shield](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) and [log file integrity validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)
- [Amazon GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) and [finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html)
- [AWS Security Hub User Guide](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) and [AWS Foundational Security Best Practices standard](https://docs.aws.amazon.com/securityhub/latest/userguide/fsbp-standard.html)
- [Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html), [Amazon Macie](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html), [Amazon Detective](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html)
- [AWS Security Reference Architecture (Prescriptive Guidance)](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [Security Pillar — AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Security Incident Response Guide](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/welcome.html)
- Chris Richardson, *Microservices Patterns*, Chapter 11 (developing production-ready services: security, externalized configuration)
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 12 ("Doing the Right Thing": privacy and data responsibility)
