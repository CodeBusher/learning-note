# AWS IAM in Depth: Identities, Policies, Roles and How AWS Decides "Allow" or "Deny"

This post is for developers who are new to AWS and keep running into `AccessDenied`. IAM (Identity and Access Management) is the permission system behind every single AWS API call, so understanding it is the difference between guessing at policies until something works and designing access deliberately. We'll start from the basic vocabulary of computer security, build up users, groups, roles and policies, walk through exactly how AWS evaluates a request, and finish with the tools professionals use to keep permissions tight across many accounts. By the end you'll be able to write and debug policies by hand, use roles and temporary credentials instead of long-lived keys, and set up guardrails that stop even administrators from doing dangerous things.

## TL;DR

- **Authentication** answers "who are you?" (credentials); **authorization** answers "what may you do?" (policies). IAM does both for every AWS API call, and it is **deny by default**: nothing is allowed until a policy allows it.
- **Identities:** the **root user** (unrestricted; lock it away), **IAM users** (long-lived credentials; use sparingly), **groups** (a way to attach policies to many users; not an identity you can act as) and **roles** (identities with no permanent credentials that people, services and other accounts *assume* to get **temporary credentials** from **STS**). Prefer roles everywhere.
- **Policies are JSON documents** of statements with `Effect`, `Action`, `Resource`, optional `Condition` and, for resource-based policies, `Principal`. **Identity-based policies** attach to users, groups and roles; **resource-based policies** attach to resources such as S3 buckets, SQS queues, KMS keys and a role's **trust policy**.
- **Evaluation rule:** an **explicit `Deny` anywhere wins**; otherwise you need at least one `Allow`; with no matching statement the answer is an **implicit deny**. Within one account an allow in *either* the identity policy *or* the resource policy is enough; **across accounts both sides must allow**.
- **Guardrails set the maximum, never grant:** **permission boundaries** cap what a user or role can do, **SCPs** and **RCPs** cap what a whole account in AWS Organizations can do, **session policies** cap a single role session.
- **Services use roles too**: a Lambda function's execution role, an EC2 instance profile, an ECS task role. Handing a role to a service requires **`iam:PassRole`**, one of the most security-sensitive permissions.
- **Least privilege is a process**: start from a reasonable policy, then tighten it with **IAM Access Analyzer** (external and unused access findings, policy validation, policy generation from CloudTrail) and last-accessed data.

## The problem: who can do what, to which resource?

**Crumb & Co.** is a bakery that takes custom cake orders online: customers upload a photo of the cake they want, and bakers see a list of requests. When it was one developer and one AWS account, everyone used the same login. Now the team has grown:

- **Two developers** need to deploy code, but shouldn't be able to delete the production orders database by accident while running a test.
- **The bakers' tablet app** needs to read new orders and photos, and nothing else.
- **An order-processing function** running in AWS needs to write to the orders table, but must not be able to read the payroll bucket.
- **An external accounting firm** needs read-only access to monthly sales reports in a bucket, from *its own* AWS account.
- **Whoever is on call** this week needs near-full access to fix incidents, but only while on call.
- **The founder** wants a guarantee that no one, not even an administrator, can turn off audit logging or create resources outside Europe.

Every one of these is an IAM problem. Sharing the root login can't solve any of them: it gives everyone unlimited power, leaves no trace of who did what, and can't be revoked for one person without changing it for all. IAM lets you create precise **identities**, give each exactly the **permissions** it needs, hand out **temporary** access, and set **guardrails** on top.

## Security vocabulary from zero

A few terms from computer security that IAM uses precisely:

- **Principal**: an entity that can make a request to AWS. A person signed in as an IAM user, an application using a role, an AWS service acting on your behalf, or an anonymous caller.
- **Identity**: the IAM object that a principal is authenticated as: the root user, an IAM user, or an IAM role (via a role session).
- **Credentials**: the proof a principal presents to show it is that identity: a password, an access key, a temporary security token.
- **Authentication (AuthN)**: verifying the credentials, i.e. *who is making this request?*
- **Authorization (AuthZ)**: deciding whether that principal may perform this action on this resource, i.e. *is this request allowed?*
- **Policy**: a document that grants or denies permissions.
- **Principle of least privilege**: every principal should have exactly the permissions it needs to do its job, and no more. A test script that only reads orders should be unable to delete them, so a bug in it can't.

> **Q&A — Authentication or authorization: which one failed?**
>
> Look at the error. An **authentication** failure means AWS doesn't believe who you are: `InvalidClientTokenId` (the access key doesn't exist), `SignatureDoesNotMatch` (wrong secret key or a clock that's badly off), `ExpiredToken` (temporary credentials expired). An **authorization** failure means AWS knows exactly who you are and says no: `AccessDenied` or `AccessDeniedException`, often with a message like *"User: arn:aws:iam::123456789012:user/alex is not authorized to perform: s3:DeleteObject on resource: ... because no identity-based policy allows the s3:DeleteObject action"*. That message tells you the principal, the action, the resource, and (for many services) which policy type caused the denial. Read it carefully before changing anything.

### What happens on every AWS request

Every API call, whether from the console, the CLI, an SDK or another AWS service, goes through the same pipeline:

```mermaid
flowchart LR
  A[Signed HTTPS request] --> B[Authenticate<br/>verify SigV4 signature<br/>and credentials]
  B --> C[Build request context<br/>principal, action, resource,<br/>condition keys]
  C --> D[Gather all applicable policies<br/>identity, resource, boundary,<br/>SCP, RCP, session]
  D --> E{Evaluate}
  E -->|Allow| F[Service performs the action]
  E -->|Deny| G[AccessDenied]
  F --> H[Logged to CloudTrail]
  G --> H
```

The **request context** is the key idea. It contains:

- the **principal** (e.g. `arn:aws:iam::123456789012:user/alex`) and its tags,
- the **action** (e.g. `s3:PutObject`),
- the **resource** ARN (e.g. `arn:aws:s3:::crumb-cake-photos/orders/42.jpg`) and its tags,
- **environment data**: source IP address, time, whether MFA was used, whether TLS was used, the Region requested, and many service-specific values.

Policies are evaluated against this context. Every `Condition` you'll write is a test on one of these values.

### Some facts about IAM itself

- **IAM is global.** Users, groups, roles and policies are not tied to a Region; a role created once works everywhere. (Its control plane is in `us-east-1`; the authentication data is replicated to every Region so that sign-in and authorization keep working if that control plane has problems.)
- **IAM is free.** You pay for the resources principals use, not for identities or policies.
- **IAM is eventually consistent.** A change you make (a new policy, a new role) takes a few seconds to propagate worldwide. Scripts that create a role and immediately use it often fail the first time; production code should retry or wait.
- **IAM is deny-by-default.** A brand-new user can do nothing at all except a few calls about itself.

## Identities

IAM has four kinds of thing you'll attach permissions to, plus the special root user.

### The root user

When you create an AWS account, AWS creates the **root user**, which signs in with the account's email address and password. It has **complete, unrestricted access** to every resource, including billing and closing the account, and **IAM policies cannot restrict it**. Only AWS Organizations policies (SCPs, covered below) can limit the root user of a member account.

Some tasks can *only* be done by the root user, for example changing the account's name, email or root password, closing the account, changing the support plan, restoring permissions when all administrators have locked themselves out, and deleting an S3 bucket policy that denies all principals (including the root user). For everything else, use other identities. [The fundamentals post](01-cloud-and-aws-fundamentals.md) walks through securing the root user: MFA, no access keys, a shared mailbox.

Why so strict? Because a mistake by the root user has no safety net. With permissions scoped to a job, a buggy script can only damage what that job touches. With root, it can delete everything. And a leaked root access key is a total, irrecoverable compromise. AWS's console actively discourages creating root access keys; never do it.

In organisations, **centralized root access management** lets the management account remove root credentials from member accounts entirely and perform the rare root-only tasks through short-lived, task-scoped sessions instead.

### IAM users

An **IAM user** represents one person or one application that needs **long-lived credentials**. A user has:

- a name and an ARN, e.g. `arn:aws:iam::123456789012:user/alex`;
- optionally a **console password** (and MFA devices) for signing in to the console;
- optionally up to **two access keys** for the CLI and SDKs (two so you can rotate without downtime);
- permissions, from policies attached directly or through groups.

IAM users were how everyone accessed AWS for years, and you'll still see them in tutorials. Today AWS recommends them only for specific cases (see the Q&A after roles), because their credentials **never expire on their own**: an access key leaked in a Git commit three years ago still works today unless someone deleted it.

### IAM groups

An **IAM group** is a collection of IAM users. Attach policies to the group and every member gets them. Add a new developer to the `developers` group and they instantly have the developer permissions; remove them and the permissions go.

Groups have important limits:

- **A group is not an identity.** You can't sign in as a group or name a group as the `Principal` of a resource-based policy. It's purely a way to manage policies for users.
- **Groups can't contain other groups** (no nesting).
- **Groups only contain IAM users**, not roles.
- A user can be in several groups (up to 10 at the time of writing); its permissions are the union of all of them.

A sensible starting layout for Crumb & Co.'s single account, in the classic IAM-user style:

| Group | Purpose | Example policies |
|---|---|---|
| `developers` | Build and deploy the app | Read/write on the app's S3 bucket, Lambda and DynamoDB tables; read-only elsewhere |
| `account-admins` | Manage IAM users and permissions | IAM management, but *not* the ability to delete data |
| `read-only` | Bakers' manager, auditors | `ReadOnlyAccess` |

Each person gets their own IAM user in the right groups; nobody uses root. (We'll see shortly why the `account-admins` group is subtler than it looks, and later why most companies now use IAM Identity Center groups instead of IAM groups.)

### IAM roles

So far, permissions belong to *who you are*. But often permissions belong to *what you are doing*.

Take the on-call rotation. Every week a different developer is on call, and the on-caller needs nearly full access: they might have to delete corrupted S3 objects or resize a database at 3 a.m. Those powers are dangerous. When the developer goes back to normal work, a buggy test run with on-call permissions could wipe real data, and nothing would stop it. With only users and groups, you'd have to move people in and out of an `oncall` group every week, and inevitably someone would forget.

Fundamentally, these permissions aren't associated with a particular person; they're associated with the **on-call role**. When it's your turn, you **assume** the role and temporarily act with its permissions; when you're done, you drop back to your own.

An **IAM role** is an identity with permissions but **no permanent credentials** (no password, no access keys). Instead, a trusted principal **assumes** the role and receives **temporary security credentials** that expire automatically. A role has two policies that answer two different questions:

| Policy | Question it answers | Type |
|---|---|---|
| **Trust policy** | *Who* is allowed to assume this role? | Resource-based policy on the role |
| **Permissions policy** | *What* can someone do while acting as this role? | Identity-based policy(ies) attached to the role |

Roles are the workhorse of modern AWS security. They're used by:

- **people**: on-call access, IAM Identity Center sign-ins (every Identity Center permission set is a role behind the scenes), break-glass emergency access;
- **AWS services**: a Lambda function, an EC2 instance or an ECS task acts with a role's permissions;
- **other AWS accounts**: cross-account access;
- **external identities**: GitHub Actions, a mobile app's users or a corporate identity provider, via federation.

When you create a role in the console it asks for a **trusted entity type**: *AWS service*, *AWS account* (this one or another), *Web identity* (OIDC providers such as GitHub, Google or Amazon Cognito), *SAML 2.0 federation* (corporate identity providers), or *Custom trust policy*. That choice only pre-fills the trust policy; you can always write it by hand.

> **Q&A — IAM user or IAM role?**
>
> | | IAM user | IAM role |
> |---|---|---|
> | Represents | One specific person or app | A job, function or set of permissions anyone trusted can take on |
> | Credentials | Long-lived password and/or access keys | None of its own; temporary credentials when assumed |
> | Credential lifetime | Until someone deletes or rotates them | 15 minutes to 12 hours |
> | Who can use it | Only whoever holds the credentials | Any principal the trust policy allows |
> | Typical use | Legacy setups, tools that only support static keys | People (via Identity Center), services, cross-account, CI/CD |
>
> **Default to roles.** A leaked temporary credential is useless within hours; a leaked user access key works until noticed. AWS's current guidance is that humans should use federation (IAM Identity Center or an external identity provider) and workloads should use roles. Keep IAM users for the few cases that genuinely can't use either, and protect them with MFA and key rotation.

> **Q&A — Group or role? They both "hold permissions for several people".**
>
> A **group** is a bookkeeping tool: it attaches policies to its member *users*, who then have those permissions **all the time**, under their own identity. A **role** is an identity of its own: people (or services) **switch into it** temporarily, and while they're in it they act *as the role*, with the role's permissions *instead of* their own. Use a group for "everyone in this team always needs X". Use a role for "this permission should be used deliberately, temporarily, or by something other than a human user".

### Federated identities and IAM Identity Center

**Federation** means letting identities managed *outside* IAM, such as your company directory, Google, or GitHub, access AWS by trading their own proof of identity for temporary AWS credentials. The external system is the **identity provider (IdP)**; AWS trusts it through **SAML 2.0** (corporate single sign-on) or **OpenID Connect (OIDC)** (web and CI/CD identities).

**AWS IAM Identity Center** is the managed way to do this for your workforce. You manage users and groups in Identity Center (or sync them from Okta, Microsoft Entra ID, Google Workspace and others), define **permission sets** (templates of policies), and assign "group X gets permission set Y in account Z". Identity Center then creates a role in each target account (named `AWSReservedSSO_<PermissionSet>_<suffix>`) and people assume it when they sign in through the access portal or with `aws sso login`. The [fundamentals post's lab](01-cloud-and-aws-fundamentals.md#hands-on-lab-a-safe-account-and-your-first-api-calls) sets this up.

## Credentials

Each kind of identity proves itself with a different kind of credential:

| Credential | Used for | Lifetime | Belongs to |
|---|---|---|---|
| **Password** (+ MFA) | Console sign-in | Until changed (password policy can force rotation) | Root user, IAM user |
| **MFA device** | Second factor: passkey/FIDO2 security key, authenticator app (TOTP), or hardware TOTP token | N/A | Root user, IAM user (up to 8 devices) |
| **Access key** (ID `AKIA…` + secret) | CLI, SDKs, API | Until deleted | IAM user (max 2), root (never create) |
| **Temporary credentials** (ID `ASIA…` + secret + session token) | CLI, SDKs, API | 15 min to 36 h depending on how obtained | Role sessions, federated users, `GetSessionToken` sessions |
| **SSH public keys** | AWS CodeCommit Git access | Until deleted | IAM user |
| **Service-specific credentials** | Username/password for a few services (CodeCommit HTTPS, Amazon Keyspaces) | Until deleted | IAM user |
| **X.509 signing certificates** | A few legacy SOAP-era APIs | Until deleted | IAM user |

Some practical points on the two you'll use most:

**Access keys.** The access key ID identifies the key; the secret is used to sign requests and is shown **only once** at creation. Keep secrets out of code, out of Git, out of container images and out of chat. The CLI stores them in `~/.aws/credentials` (readable only by your user on a properly configured machine); applications should get credentials from the environment's role instead. To **rotate** a key without downtime: create the second key, deploy it everywhere, check with `aws iam get-access-key-last-used` that the old one is no longer in use, **deactivate** the old key, wait, then delete it.

**Temporary credentials.** Returned by STS (next sections) as three values plus an expiry:

```json
{
  "AccessKeyId": "ASIAEXAMPLE123",
  "SecretAccessKey": "wJalrX...",
  "SessionToken": "IQoJb3JpZ2luX2Vj...very long...",
  "Expiration": "2026-11-18T15:04:05Z"
}
```

All three values must be sent with each request (the SDK does this for you). The `ASIA` prefix tells you at a glance a key is temporary; `AKIA` means a long-lived user key, which is worth investigating whenever you see one in a log.

**Where tools find credentials** (the credential provider chain): explicit parameters, then environment variables, then the `~/.aws` profile (which may itself use Identity Center or assume a role), then container credentials, then the EC2 instance metadata service. The first match wins. When confused, run `aws sts get-caller-identity`: it requires no permissions and tells you exactly which identity your credentials resolve to.

### If an access key leaks

Act in this order: (1) **deactivate or delete the key immediately** (`aws iam update-access-key --status Inactive`); for a leaked temporary credential from a role, revoke active sessions from the role's console page ("Revoke active sessions" adds a deny policy for tokens issued before now). (2) **Look at CloudTrail** for everything that key did, filtering on its access key ID. (3) **Look for persistence**: new users, new access keys, new roles or modified trust policies that an attacker may have created. (4) Check the bill for unexpected resources, especially EC2 instances in unusual Regions. AWS itself scans public GitHub for leaked keys and will email you and attach a quarantine policy (named `AWSCompromisedKeyQuarantine` with a version suffix) to the user, but don't count on being faster than attackers' bots.

## Policies: the language of permissions

### Policy types at a glance

A **policy** is a JSON document that defines permissions. AWS has several types, and knowing which type does what is half of IAM:

| Policy type | Attached to | Grants permissions? | Purpose |
|---|---|---|---|
| **Identity-based** (managed or inline) | Users, groups, roles | Yes | "This identity may do X" |
| **Resource-based** | Resources (S3 bucket, SQS queue, KMS key, Lambda function, role trust policy…) | Yes | "These principals may do X to me" |
| **Permission boundary** | Users, roles | No, only limits | Maximum permissions an identity can ever have |
| **Service control policy (SCP)** | AWS Organizations accounts / OUs | No, only limits | Maximum permissions for principals in member accounts |
| **Resource control policy (RCP)** | AWS Organizations accounts / OUs | No, only limits | Maximum permissions on resources in member accounts |
| **Session policy** | Passed when assuming a role or federating | No, only limits | Narrow one session |
| **Access control lists (ACLs)** | Some resources (legacy S3 ACLs) | Yes, cross-account only | Older, non-JSON mechanism; avoid |

The first two **grant** permissions. Everything else is a **guardrail**: it can only take permissions away. We'll go through each.

### Anatomy of a policy document

Here's an identity-based policy that lets Crumb & Co.'s order-processing code write orders and read photos:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "WriteOrders",
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:GetItem"],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/Orders"
    },
    {
      "Sid": "ReadCakePhotos",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::crumb-cake-photos/uploads/*",
      "Condition": {
        "Bool": { "aws:SecureTransport": "true" }
      }
    }
  ]
}
```

Element by element:

- **`Version`**: the policy *language* version. Always write `"2012-10-17"`, the current version. It's not a date you update. It matters: the older `"2008-10-17"` doesn't support **policy variables** like `${aws:username}`, so with the old version, those strings are treated as literal text and your policy silently does the wrong thing. If `Version` is omitted, the old version is assumed.
- **`Statement`**: one statement object or an array of them. Each statement is an independent rule.
- **`Sid`** (statement ID): an optional label. Useful for humans and for tools that report which statement matched.
- **`Effect`**: `"Allow"` or `"Deny"`.
- **`Action`**: one or more API permissions, as `service-prefix:ActionName`. Wildcards work: `"s3:Get*"`, `"s3:*"`, `"*"`.
- **`Resource`**: one or more ARNs the statement applies to. Wildcards work in the resource part: `arn:aws:s3:::crumb-cake-photos/*`. `"*"` means all resources.
- **`Condition`** (optional): extra tests on the request context that must all be true for the statement to apply.
- **`Principal`** (resource-based policies only): who the statement applies to. Identity-based policies don't have it, because the principal is whoever the policy is attached to.

Read a statement as one sentence: *"When the principal requests **Action** on **Resource**, and **Condition** is true, then **Effect**."*

There are also negated forms, **`NotAction`**, **`NotResource`** and **`NotPrincipal`**, which match everything *except* the listed values. They're powerful but easy to get wrong: `"Effect": "Allow", "NotAction": "iam:*"` allows every action in every service except IAM, including ones AWS launches next year. Use them mainly in `Deny` statements, for example "deny everything except these global services outside the approved Regions".

A few syntax traps that produce confusing errors:

- `"Resource": "*"` must be a quoted string (or `["*"]`); a bare `*` isn't valid JSON.
- `"Principal": "arn:aws:iam::123456789012:user/alex"` is invalid; ARNs in `Principal` go inside a typed object: `"Principal": {"AWS": "arn:aws:iam::123456789012:user/alex"}`. Only the special value `"*"` can be a bare string.
- The element is spelled **`Principal`** (the security term), not "Principle".
- Smart quotes (`“ ”`) pasted from a document break the JSON parser. Use plain `"`.

### Actions: getting the names right

Every action belongs to a **service prefix** (`s3`, `dynamodb`, `lambda`, `iam`, `sts`, `ec2`...). The authoritative list of actions, the resource types each applies to, and the condition keys each supports is the **[Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)**. Bookmark it: it's the single most useful page for writing policies.

Action names mostly equal API operation names, with exceptions you have to look up. S3 is the classic source of confusion:

| You want to… | API operation | IAM action | Resource ARN it applies to |
|---|---|---|---|
| List all your buckets | `ListBuckets` | `s3:ListAllMyBuckets` | `*` |
| List objects in a bucket | `ListObjectsV2` | `s3:ListBucket` | the **bucket**: `arn:aws:s3:::crumb-cake-photos` |
| Read an object | `GetObject` | `s3:GetObject` | the **object**: `arn:aws:s3:::crumb-cake-photos/*` |
| Upload an object | `PutObject` | `s3:PutObject` | the **object**: `arn:aws:s3:::crumb-cake-photos/*` |
| Delete an object | `DeleteObject` | `s3:DeleteObject` | the **object** |
| Change the bucket policy | `PutBucketPolicy` | `s3:PutBucketPolicy` | the **bucket** |

> **Q&A — Why does my S3 policy "not work" even though I allowed `s3:PutObject` on the bucket?**
>
> Because the **resource type must match the action**. `s3:PutObject` applies to **objects**, whose ARNs are `arn:aws:s3:::bucket-name/key`. A statement with `"Resource": "arn:aws:s3:::bucket-name"` (the bucket ARN) never matches an object, so the statement silently grants nothing. Use `"arn:aws:s3:::bucket-name/*"`. The reverse mistake is just as common: `s3:ListBucket` applies to the **bucket** ARN, so `"Resource": "arn:aws:s3:::bucket-name/*"` grants no listing. A working read-write policy almost always needs **two statements**, one for the bucket (list) and one for its objects (get/put/delete). And allowing only `PutObject` doesn't let anyone *list* the bucket: with no statement allowing `s3:ListBucket`, listing is implicitly denied.

### Managed vs. inline policies

Identity-based policies come in three flavours:

- **AWS managed policies** are written and maintained by AWS, with ARNs like `arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess`. There are hundreds, from broad (`AdministratorAccess`, `PowerUserAccess`, `ReadOnlyAccess`) through per-service (`AmazonS3FullAccess`, `AmazonDynamoDBReadOnlyAccess`) to **job-function** policies (`ViewOnlyAccess`, `DatabaseAdministrator`). They're convenient but broad, and AWS may update them as services add actions.
- **Customer managed policies** are standalone policies you write, version and attach to any number of identities in your account. IAM keeps up to five versions so you can roll back.
- **Inline policies** are embedded directly in one user, group or role and deleted with it.

> **Q&A — AWS managed, customer managed or inline?**
>
> | | AWS managed | Customer managed | Inline |
> |---|---|---|---|
> | Who writes it | AWS | You | You |
> | Reusable | Yes | Yes | No, one identity only |
> | Versioned | Yes (by AWS) | Yes (5 versions) | No |
> | Precision | Broad | Exactly what you need | Exactly what you need |
> | Lifecycle | Independent | Independent | Dies with the identity |
>
> Start with **AWS managed** policies to get going (and the job-function ones for human access), move to **customer managed** policies for anything long-lived so you get least privilege and reuse, and use **inline** only when a permission must never be detached from or outlive one specific identity, e.g. a role that exists solely for one function. When you define infrastructure as code, inline policies are common because the code itself provides the reuse and versioning.

Limits shape design here. At the time of writing, a managed policy can be at most 6,144 characters, each user, group or role can have a limited number of managed policies attached (a default of 10, adjustable), and inline policies have per-identity size limits. Check [IAM quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html) before designing around them. Hitting these limits is usually a sign to use wildcards in a controlled way, use tags with conditions (ABAC, below), or split responsibilities across roles.

### Conditions

The `Condition` block is where policies get precise. Its shape is:

```json
"Condition": {
  "<operator>": { "<condition-key>": "<value or [values]>" }
}
```

Common **operators**:

| Operator family | Examples | Notes |
|---|---|---|
| String | `StringEquals`, `StringNotEquals`, `StringLike` (with `*` and `?` wildcards), `StringEqualsIgnoreCase` | Most common |
| Numeric | `NumericLessThan`, `NumericGreaterThanEquals` | |
| Date | `DateGreaterThan`, `DateLessThan` | ISO 8601 or epoch |
| Boolean | `Bool` | `aws:SecureTransport`, `aws:MultiFactorAuthPresent` |
| IP address | `IpAddress`, `NotIpAddress` | CIDR ranges |
| ARN | `ArnEquals`, `ArnLike` | For keys that hold ARNs |
| Existence | `Null` | `"Null": {"aws:TokenIssueTime": "false"}` means "the key exists" |
| Modifiers | `...IfExists` | "if the key is present, test it; otherwise the condition passes" |
| Set operators | `ForAnyValue:`, `ForAllValues:` | For multi-valued keys such as tag key lists |

Common **global condition keys** (available for every service, prefixed `aws:`):

| Key | Use |
|---|---|
| `aws:SourceIp` | Restrict to office IP ranges (only for requests from the public internet, not via VPC endpoints) |
| `aws:SecureTransport` | Require TLS |
| `aws:MultiFactorAuthPresent` / `aws:MultiFactorAuthAge` | Require recent MFA for dangerous actions |
| `aws:RequestedRegion` | Restrict which Regions can be used |
| `aws:PrincipalTag/<key>`, `aws:ResourceTag/<key>`, `aws:RequestTag/<key>`, `aws:TagKeys` | Attribute-based access control |
| `aws:PrincipalOrgID` | Allow only principals from your AWS Organization |
| `aws:SourceArn`, `aws:SourceAccount` | When a service acts for you, restrict which resource/account it acts for (confused-deputy protection) |
| `aws:SourceVpc`, `aws:SourceVpce` | Require requests to come through your VPC or a specific VPC endpoint |
| `aws:CurrentTime` | Time-boxed access |

Services add their own keys, e.g. `s3:prefix` (the prefix in a list request), `s3:x-amz-server-side-encryption`, `dynamodb:LeadingKeys` (partition key values a principal may access), `ec2:InstanceType`.

**How multiple conditions combine:**

- Several **operators** in one `Condition` block → all must be true (AND).
- Several **keys** under one operator → all must be true (AND).
- Several **values** for one key → any may match (OR).

```json
"Condition": {
  "StringEquals": {
    "aws:RequestedRegion": ["eu-west-1", "eu-central-1"],
    "aws:PrincipalTag/team": "bakery-web"
  },
  "Bool": { "aws:MultiFactorAuthPresent": "true" }
}
```

reads: *(Region is eu-west-1 OR eu-central-1) AND team tag is bakery-web AND MFA was used.*

Careful with negated operators and multiple values: `StringNotEquals` with `["a", "b"]` means "not a AND not b", which is usually what you want, but `ForAnyValue:StringNotEquals` behaves very differently. Test such policies with the policy simulator.

**Policy variables** substitute request-context values into the `Resource` or `Condition` at evaluation time. This lets one policy give every user their own folder:

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::crumb-staff-files/home/${aws:username}/*"
}
```

### Attribute-based access control (ABAC)

Classic IAM is **role-based access control (RBAC)**: you write a policy per job, listing specific resources. That breaks down as resources multiply: every new table means editing policies. **Attribute-based access control (ABAC)** uses **tags** on principals and resources instead:

```json
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:Query"],
  "Resource": "*",
  "Condition": {
    "StringEquals": { "aws:ResourceTag/shop": "${aws:PrincipalTag/shop}" }
  }
}
```

When Crumb & Co. opens a second shop, each shop's staff role is tagged `shop=downtown` or `shop=harbour`, and each table is tagged the same way. One policy now covers every shop, present and future: staff can only touch tables tagged with their own shop. The trade-off: you must control who can **change tags** (otherwise someone retags a table to grant themselves access), typically with conditions on `aws:RequestTag` and `aws:TagKeys` and by denying `TagResource` / `UntagResource` broadly. Not every action supports tag-based conditions; the Service Authorization Reference lists which do.

## Identity-based vs. resource-based policies

### The two-way model

So far, permissions have been attached to identities: *"alex may read the orders bucket."* But consider Crumb & Co.'s payroll bucket. The owner doesn't want developers in it, even developers who manage IAM. If access were controlled only from the identity side, anyone allowed to edit IAM policies could simply grant themselves access.

So AWS access control is **two-sided**:

- **Identity-based policies** are attached to the *caller* (user, group, role) and say what that identity may do.
- **Resource-based policies** are attached to the *target* (a bucket, a queue, a key, a role) and say who may do what to it.

```
   identity-based policy                     resource-based policy
   "alex may s3:GetObject                    "alex may s3:GetObject
    on payroll/*"                             on payroll/*"  (or "nobody may…")
          │                                            │
     ┌────▼─────┐        request: GetObject       ┌────▼────────────┐
     │  alex    │ ───────────────────────────────►│ payroll bucket  │
     └──────────┘                                 └─────────────────┘
```

A resource-based policy looks like an identity-based one plus a **`Principal`** element, because the policy must say *which* callers it applies to:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AccountantsReadReports",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/crumb-reports-reader" },
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::crumb-sales-reports/monthly/*"
    }
  ]
}
```

`Principal` can take several forms:

| Form | Meaning |
|---|---|
| `{"AWS": "123456789012"}` or `{"AWS": "arn:aws:iam::123456789012:root"}` | The **account**: any principal in it whose own identity policies also allow the action (the account delegates the decision to its IAM) |
| `{"AWS": "arn:aws:iam::123456789012:role/name"}` | A specific role (all of its sessions) |
| `{"AWS": "arn:aws:iam::123456789012:user/name"}` | A specific IAM user |
| `{"AWS": "arn:aws:sts::123456789012:assumed-role/name/session"}` | One specific role session |
| `{"Service": "lambda.amazonaws.com"}` | An AWS service |
| `{"Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"}` | A federated identity provider (in trust policies) |
| `"*"` or `{"AWS": "*"}` | Everyone, including anonymous callers. Almost always combine with conditions |

Groups can't be principals. One more subtlety: when you name a specific user or role in a policy, AWS stores its internal **unique ID**. If you delete the role and recreate it with the same name, the policy shows a strange ID like `AROADBQP57FF2AEXAMPLE` and no longer trusts the new role; you must re-save the policy.

**Which services support resource-based policies?** Many important ones: S3 (bucket policies), SQS (queue policies), SNS (topic policies), KMS (key policies, which are mandatory), Lambda (function policies, which is how S3 or API Gateway get permission to invoke a function), Secrets Manager, ECR, EventBridge, API Gateway, Glue, OpenSearch, and **IAM roles** themselves (the trust policy). DynamoDB added resource-based policies in 2024. Many others, such as EC2, don't have them.

**Why the `Resource` element is still needed.** It might seem redundant in a policy attached to a resource, but it's mandatory (for most services) and useful: a bucket policy can treat different keys differently. This one forbids anyone from overwriting the bakery's finalised archive while leaving the rest of the bucket alone:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ArchiveIsWriteOnce",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::crumb-cake-photos/archive/*"
    }
  ]
}
```

Because it's an explicit deny with `"Principal": "*"`, it applies to **everyone**, including administrators and the account root user, as long as the policy is in place. (Anyone with `s3:PutBucketPolicy` can still remove it, so protect that permission too.)

> **Q&A — Identity-based or resource-based policy: which should I use?**
>
> | | Identity-based | Resource-based |
> |---|---|---|
> | Attached to | User, group, role | Bucket, queue, key, function, role (trust) |
> | Has `Principal` | No (implicitly the attached identity) | Yes, required |
> | Natural question | "What can this team/app do?" | "Who can touch this resource?" |
> | Cross-account | Can't grant access on its own | Can grant another account access directly |
> | Available for | All services | Only services that support it |
>
> Use **identity-based** policies as the default way to grant your own workloads and people what they need. Use **resource-based** policies to (1) grant **cross-account** or **service** access, (2) put **protections on the resource itself** that hold no matter what identity policies say (deny non-TLS, deny outside the organisation, write-once prefixes), and (3) where the service requires it (KMS key policies, Lambda invoke permissions, role trust policies). When you hit `AccessDenied`, always check **both** sides.

## How AWS evaluates a request

Now the rule that ties it all together. Each applicable policy, for a given request, contributes one of three results: **Allow** (a statement with `Effect: Allow` matches), **Deny** (a statement with `Effect: Deny` matches) or **not applicable** (nothing matches).

### The three core rules

1. **Default deny.** Every request starts as denied. With no matching `Allow`, the answer is an **implicit deny**.
2. **An explicit `Deny` always wins.** If any statement in any applicable policy of any type denies the request, it's denied. No allow anywhere can override it.
3. **Guardrails must not block it.** If SCPs, RCPs, a permission boundary or a session policy apply, each must *also* allow the action (they define the maximum).

### Within one account

For a principal and a resource in the **same account**, a matching `Allow` in **either** the identity-based policy **or** the resource-based policy is enough (subject to the guardrails). The combinations for those two policy types:

| Identity-based policy | Resource-based policy | Result |
|---|---|---|
| Allow | Allow | **Allow** |
| Allow | not applicable / none | **Allow** |
| not applicable | Allow | **Allow** (same account) |
| Deny | anything | **Deny** |
| anything | Deny | **Deny** |
| not applicable | not applicable | **Deny** (implicit) |

That's why the bucket-policy example above blocks even administrators: the explicit deny overrides their identity policy's allow. And it's why, in the same account, a bucket policy that names `alex` directly lets alex read the bucket even if no identity policy does.

### Across accounts

When the principal is in **account A** and the resource is in **account B**, both accounts must agree:

- account A's identity-based policies must allow the principal to make the call, **and**
- account B's resource-based policy must allow that principal (or account A) to access the resource.

Neither side alone is enough. This makes sense: account B controls its resources, and account A controls what its own principals may do. If the resource doesn't support resource-based policies, cross-account access has to go through a role in account B instead (next section).

> **Q&A — Implicit deny or explicit deny: does the difference matter?**
>
> Yes, in two ways. **An implicit deny can be overcome** by adding an `Allow` somewhere; **an explicit deny can't**, except by removing the deny itself. So use explicit `Deny` statements deliberately, for rules that must hold regardless of what other policies say ("never delete the audit-log bucket", "never act outside the EU"), and rely on implicit deny for everything else. Second, error messages often tell you which one happened: *"because no identity-based policy allows"* (implicit; add an allow) versus *"with an explicit deny in a resource-based policy"* (find and change the deny). Many services include the policy type in the message; read it before editing anything.

### The full evaluation flow

Putting every policy type together, for a request within a single account, AWS's documented logic is effectively:

```mermaid
flowchart TD
  S([Request]) --> D{Explicit Deny in ANY<br/>applicable policy?}
  D -->|yes| X[Final: DENY]
  D -->|no| R{Org RCPs apply and<br/>do NOT allow?}
  R -->|yes| X
  R -->|no| P{Org SCPs apply and<br/>do NOT allow?}
  P -->|yes| X
  P -->|no| RB{Resource-based policy<br/>allows?}
  RB -->|yes| A[Final: ALLOW*]
  RB -->|no| I{Identity-based policy<br/>allows?}
  I -->|no| X
  I -->|yes| B{Permission boundary<br/>present and does NOT allow?}
  B -->|yes| X
  B -->|no| SP{Session policy present<br/>and does NOT allow?}
  SP -->|yes| X
  SP -->|no| A2[Final: ALLOW]
```

\* The shortcut from a resource-based allow has a nuance: if the resource policy names a **role** (rather than a specific role session) or an IAM user, the permission boundary and session policy can still limit the result. The [policy evaluation logic page](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) has the precise rules. For day-to-day debugging, the three core rules above explain almost every result.

Two services are notable exceptions to "either side is enough in one account":

- **KMS keys:** the **key policy** must allow access, either directly or by containing a statement that delegates to IAM (`"Principal": {"AWS": "arn:aws:iam::<account>:root"}`). Without that delegation, no IAM policy can grant access to the key. See [Security in depth](18-security-in-depth.md).
- **IAM role trust policies:** the trust policy must always allow the principal to assume the role. If the trust policy names a specific user or role ARN in the same account, that's sufficient; if it names the whole account (`...:root`), the caller additionally needs an identity-based policy allowing `sts:AssumeRole` on the role.

> **Q&A — If a user can edit IAM policies, can't they just grant themselves anything?**
>
> Yes, and that's a real risk called **privilege escalation**. Any principal with permissions like `iam:PutUserPolicy`, `iam:AttachRolePolicy`, `iam:CreatePolicyVersion`, `iam:UpdateAssumeRolePolicy` or `iam:PassRole` combined with a way to run code can usually reach full administrator access. So an "account admins" group that can manage IAM but "can't delete S3 buckets" is an illusion: they can grant themselves `s3:DeleteBucket`. Three things actually fix it: **resource-based policies with explicit denies** on critical resources (with `s3:PutBucketPolicy` itself restricted), **permission boundaries** that cap what IAM admins can grant (next sections), and **SCPs** that nobody inside the account can change.

## Roles and STS in depth

### STS: the token service behind roles

**AWS Security Token Service (STS)** is IAM's sibling service: it **issues temporary security credentials**. IAM *stores* the definitions (roles, trust policies, permission policies); STS *hands out* credentials for a role session after checking that the caller is allowed by the trust policy. Each AWS service then *enforces* the role's policies when those credentials are used.

STS's main operations:

| Operation | Who calls it | Returns |
|---|---|---|
| `AssumeRole` | An AWS principal (user, role, service) | Credentials for a role session |
| `AssumeRoleWithWebIdentity` | Anyone with an OIDC token (GitHub Actions, Cognito, EKS pods, Google) | Credentials for a role session |
| `AssumeRoleWithSAML` | Corporate SSO via SAML assertion | Credentials for a role session |
| `GetSessionToken` | An IAM user, typically to add MFA to CLI usage | Temporary credentials for the *same* user |
| `GetFederationToken` | An IAM user acting as a broker for others (legacy) | Temporary credentials with a session policy |
| `GetCallerIdentity` | Anyone | Who you are (no permissions needed) |
| `DecodeAuthorizationMessage` | Anyone with permission | Decodes the encoded details in some `AccessDenied` messages (e.g. EC2) |

STS has a global endpoint (`sts.amazonaws.com`) and **regional endpoints** (`sts.us-east-1.amazonaws.com`, ...). Prefer the regional endpoints: they reduce latency and keep working if another Region has issues. Recent SDK and CLI versions use them by default.

> **Q&A — IAM or STS: which one does what?**
>
> **IAM** is the **directory and policy store**: it defines users, groups, roles, policies and trust relationships. **STS** is the **credential vending machine**: it checks a request to assume a role against the role's trust policy and, if allowed, mints temporary credentials. Neither one makes the allow/deny decision on your S3 request; **each service** evaluates the policies at request time (using the shared IAM authorization engine). That's why the `sts:AssumeRole` permission is written with the `sts` prefix, while the role itself has an `iam` ARN: `arn:aws:iam::123456789012:role/crumb-oncall`.

### Assuming a role, step by step

To let the developer `alex` assume the on-call role `crumb-oncall`, both directions of the two-way model are needed, just as with any resource (think of the role as the resource being accessed):

**1. Trust policy on the role**: "alex may assume me."

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:user/alex" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**2. Identity policy on the user** (or their group): "alex may assume that role."

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::123456789012:role/crumb-oncall"
    }
  ]
}
```

As noted above, in the same account step 2 is technically optional when the trust policy names the user directly. Most teams instead write the trust policy with the account as principal (`"AWS": "arn:aws:iam::123456789012:root"`) and control *who* may assume it purely through identity policies; that scales better as people join and leave. Either way, add conditions for sensitive roles, for example requiring MFA:

```json
"Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }
```

**3. Permissions policy on the role**: what the on-caller may do, e.g. the AWS managed `AmazonS3FullAccess`.

**4. Assume it.** Three ways:

- **Console:** account menu → **Switch role**, enter the account ID and role name. The console shows the role name in the top bar until you switch back.
- **CLI:** add a profile that references the role, and the CLI calls `AssumeRole` and caches the credentials for you:

  ```ini
  # ~/.aws/config
  [profile alex]
  region = us-east-1

  [profile oncall]
  role_arn = arn:aws:iam::123456789012:role/crumb-oncall
  source_profile = alex
  role_session_name = alex-oncall
  # mfa_serial = arn:aws:iam::123456789012:mfa/alex-phone   # prompts for an MFA code
  # duration_seconds = 3600
  ```

  Then `aws s3 ls --profile oncall`.
- **SDK:** call `sts.assume_role` and build a session from the result:

  ```python
  import boto3

  base = boto3.Session(profile_name="alex")
  sts = base.client("sts")
  resp = sts.assume_role(
      RoleArn="arn:aws:iam::123456789012:role/crumb-oncall",
      RoleSessionName="alex-oncall-incident-417",
      DurationSeconds=3600,
  )
  creds = resp["Credentials"]
  oncall = boto3.Session(
      aws_access_key_id=creds["AccessKeyId"],
      aws_secret_access_key=creds["SecretAccessKey"],
      aws_session_token=creds["SessionToken"],
  )
  print(oncall.client("sts").get_caller_identity()["Arn"])
  # arn:aws:sts::123456789012:assumed-role/crumb-oncall/alex-oncall-incident-417
  ```

  In long-running code, prefer letting botocore refresh credentials automatically (the CLI-style `role_arn` profile does this when used through `boto3.Session(profile_name="oncall")`), since manually obtained credentials simply stop working at `Expiration`.

Key facts about role sessions:

- **Permissions are replaced, not added.** A role session is a different identity: while acting as the role, you have *only* the role's permissions (narrowed by any session policy), not your user's plus the role's. If the role can't read a bucket your user can, then as the role you can't read it either. That's exactly what makes the on-call pattern safe: going back to your own profile removes the dangerous powers.
- **Session duration** is 15 minutes to the role's **maximum session duration** (1 hour by default, configurable up to 12 hours). `DurationSeconds` defaults to 1 hour.
- **Role chaining** (using role credentials to assume another role) is limited to **1 hour** per session.
- The **`RoleSessionName`** appears in the assumed-role ARN and in **CloudTrail**, so set it to something that identifies the human or job (e.g. their username). Combined with **source identity** (`SourceIdentity`, which persists across role chaining), it lets auditors trace which person did what as a shared role.
- You can pass **session tags** (for ABAC) and a **session policy** (`Policy` or `PolicyArns`) to narrow a session further.
- **Revoking**: you can't delete issued temporary credentials, but you can revoke all sessions issued before a given time ("Revoke active sessions" on the role), which adds a deny on `aws:TokenIssueTime`.

### Service roles: letting AWS services act for you

Code running in AWS needs AWS credentials too: a Lambda function writing to DynamoDB, an EC2 instance reading S3. **Never** put access keys into the code or environment variables. Instead, give the service a **role**, and the service assumes it and supplies temporary credentials to your code automatically. The SDK's credential provider chain finds them with zero configuration.

**Lambda execution role.** The trust policy names the Lambda service:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

The permissions policy gives the function what it needs, typically `AWSLambdaBasicExecutionRole` (permission to write logs to CloudWatch Logs) plus specific data access, such as `dynamodb:PutItem` on the Orders table. Lambda places the credentials into the function's environment for each execution environment. See [Serverless](07-serverless-and-microservices.md).

**EC2 instance profiles.** EC2 needs one extra wrapper: an **instance profile**, a container that holds exactly one role and is attached to an instance. (The console creates an instance profile with the same name automatically when you create a role for EC2; with the CLI or IaC you create it explicitly.) Code on the instance gets the role's temporary credentials from the **instance metadata service (IMDS)** at `http://169.254.169.254`, which rotates them before they expire. Require **IMDSv2**, the session-token-based version, which protects against server-side request forgery attacks that tricked applications into fetching credentials from IMDSv1. See [EC2](05-compute-ec2.md).

**ECS tasks** have two roles: the **task execution role**, which the ECS agent uses to pull the container image and write logs, and the **task role**, which your application code uses. See [Containers](06-containers.md).

**Service-linked roles** are a special kind of role that a service creates and manages itself (e.g. `AWSServiceRoleForAutoScaling`), with a fixed trust policy and permissions AWS defines. You can see them but not edit their permissions.

> **Q&A — Instance profile or IAM role?**
>
> The **role** holds the trust policy and permissions. The **instance profile** is just the thing EC2 knows how to attach to an instance; it contains one role. You attach the instance profile to the instance, and EC2 delivers credentials for the role inside it. The distinction exists for historical API reasons and only surfaces when you work outside the console: `aws iam create-instance-profile` and `add-role-to-instance-profile` with the CLI, or the `InstanceProfile` resource in CloudFormation (CDK hides it).

### `iam:PassRole`: the permission that guards service roles

When you create a Lambda function and say "use role `crumb-order-writer`", you're **passing** a role to a service. If anyone could pass any role, a developer with no access to payroll could create a function that uses the `payroll-admin` role and read payroll through it. To prevent that, passing a role requires the **`iam:PassRole`** permission on that role's ARN:

```json
{
  "Effect": "Allow",
  "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::123456789012:role/crumb-app-*",
  "Condition": {
    "StringEquals": { "iam:PassedToService": "lambda.amazonaws.com" }
  }
}
```

This lets developers attach only roles whose names start with `crumb-app-`, and only to Lambda. **Never grant `iam:PassRole` on `"Resource": "*"`** to people who can create compute resources; it's equivalent to granting every permission any role in the account has.

### The confused deputy problem and External IDs

A **confused deputy** is a privileged program tricked into using its privileges on behalf of someone who shouldn't have them. In AWS it appears in two places:

**Third-party SaaS.** Suppose a cost-monitoring company asks every customer to create a role it can assume. The company's AWS account is trusted by thousands of customer roles. If an attacker signs up and tells the company "my role is `arn:aws:iam::<victim-account>:role/CostMonitor`", the company's system would happily assume the *victim's* role. The fix is an **External ID**: a unique value the vendor generates per customer, which the customer puts in the trust policy:

```json
"Condition": { "StringEquals": { "sts:ExternalId": "crumb-7f3a9c2e" } }
```

The vendor always passes the External ID it assigned to *the customer making the request*, so an attacker can't make it assume someone else's role.

**AWS services.** When S3 sends events to your SNS topic or a service writes to your bucket, the service is acting for some resource. Resource policies that trust a service principal should add `aws:SourceArn` and/or `aws:SourceAccount` conditions, so the service can only use that access on behalf of *your* resource, not someone else's that happens to target your ARN.

## Cross-account access

Companies use **many AWS accounts** (production, staging, development, security, log archive, one per team...) because the account is AWS's hardest isolation boundary. That makes cross-account access routine. There are two ways to grant it.

**Option 1: A role in the target account.** Account B (owner of the resource) creates a role whose trust policy allows account A; principals in account A, given `sts:AssumeRole` by their own admins, assume it.

```
 Account A (accounting firm)                     Account B (Crumb & Co.)
 ┌───────────────────────────┐                   ┌─────────────────────────────────┐
 │ role: reports-reader       │  sts:AssumeRole  │ role: crumb-reports-access      │
 │ identity policy allows     │ ───────────────► │ trust: Principal = account A    │
 │ sts:AssumeRole on B's role │                  │        + sts:ExternalId          │
 └───────────────────────────┘                   │ permissions: s3:GetObject on     │
                                                  │ crumb-sales-reports/monthly/*   │
                                                  └─────────────────────────────────┘
```

**Option 2: A resource-based policy.** Account B's bucket policy grants account A's role directly (as in the `AccountantsReadReports` example earlier), and account A's identity policy also allows the action.

> **Q&A — Cross-account role or resource-based policy?**
>
> | | Assume a role in account B | Resource-based policy in account B |
> |---|---|---|
> | Works for | Any service | Only services with resource-based policies |
> | Caller's own permissions while accessing | Given up (acting as B's role) | Kept (still acting as itself) |
> | Can copy data A → B in one call | Only if A's resources also grant access to B's role | Yes, the caller keeps its access to A and gains write access to B |
> | Who owns new objects (S3) | Account B (the role is in B) | Bucket owner, with Object Ownership set to *bucket owner enforced* (the default for new buckets) |
> | Audit | CloudTrail in B shows the role session | CloudTrail shows A's principal |
>
> Use a **role** when the accessing party needs several resources or services in your account, or the service has no resource policies. Use a **resource-based policy** when you're sharing one specific resource (a bucket, a queue, a KMS key) and especially when the caller needs to keep its own permissions, e.g. a pipeline copying data between accounts.

### AWS Organizations

**AWS Organizations** manages many accounts centrally. It has a **management account** (which pays the bill and administers the organisation), **member accounts**, and **organizational units (OUs)** that group accounts into a tree (e.g. `Root → Workloads → Prod`, `Root → Sandbox`). Organizations provides consolidated billing, account creation by API, and the organisation-wide guardrails (SCPs and RCPs) described next. AWS Control Tower builds a recommended multi-account layout ("landing zone") on top of it.

For cross-account resource policies inside an organisation, the `aws:PrincipalOrgID` condition key is extremely useful: "allow any principal from *my organisation*" without listing every account ID.

## Guardrails: boundaries, SCPs, RCPs and session policies

Guardrails answer the founder's question: *how do I guarantee nobody can do X, no matter what policies they're given?* All of them **set a maximum and grant nothing**; the effective permissions are the **intersection** of what's granted and what every guardrail allows.

```
      ┌──────────────── SCP (what the account may do) ────────────────┐
      │        ┌────── permission boundary (what this role may do) ─┐ │
      │        │    ┌──── identity policy (what's granted) ────┐    │ │
      │        │    │                                          │    │ │
      │        │    │   EFFECTIVE PERMISSIONS = the overlap    │    │ │
      │        │    └──────────────────────────────────────────┘    │ │
      │        └────────────────────────────────────────────────────┘ │
      └────────────────────────────────────────────────────────────────┘
```

### Permission boundaries

A **permission boundary** is a managed policy attached to a user or role as its *boundary*, not as a permissions policy. The identity can never exceed it, whatever else is attached.

The main use case is **safe delegation**. Crumb & Co. wants developers to create roles for their own Lambda functions without a central team reviewing every one, but without letting them create an admin role and escalate. The answer: allow developers to create roles **only if** they attach a specific boundary:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CreateRolesOnlyWithBoundary",
      "Effect": "Allow",
      "Action": ["iam:CreateRole", "iam:PutRolePolicy", "iam:AttachRolePolicy"],
      "Resource": "arn:aws:iam::123456789012:role/crumb-app-*",
      "Condition": {
        "StringEquals": {
          "iam:PermissionsBoundary": "arn:aws:iam::123456789012:policy/crumb-app-boundary"
        }
      }
    },
    {
      "Sid": "NoTamperingWithBoundaries",
      "Effect": "Deny",
      "Action": ["iam:DeleteRolePermissionsBoundary", "iam:CreatePolicyVersion", "iam:DeletePolicy"],
      "Resource": [
        "arn:aws:iam::123456789012:role/*",
        "arn:aws:iam::123456789012:policy/crumb-app-boundary"
      ]
    }
  ]
}
```

Whatever permissions a developer puts on a `crumb-app-*` role, the role can't exceed `crumb-app-boundary` (say, Lambda, DynamoDB and S3 on the app's resources only). A complete setup also restricts `iam:PassRole` to those roles and prevents changing the boundary policy itself.

### Service control policies (SCPs)

An **SCP** is attached to an organisation root, an OU or an account, and defines the **maximum permissions for every IAM user and role in the affected member accounts, including their root users**. Common examples:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "StayInEurope",
      "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "sts:*", "support:*", "cloudfront:*", "route53:*", "budgets:*"],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["eu-west-1", "eu-central-1"] }
      }
    },
    {
      "Sid": "ProtectAuditTrail",
      "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail", "cloudtrail:UpdateTrail"],
      "Resource": "*"
    },
    {
      "Sid": "NoLeavingTheOrg",
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    }
  ]
}
```

(The `NotAction` list exempts global services whose API calls are made through `us-east-1`, so the Region restriction doesn't break them.)

Facts to know about SCPs:

- They **don't grant** anything; principals still need identity or resource policies. By default every account has the AWS-managed `FullAWSAccess` SCP attached, which allows everything, so SCPs written as **deny lists** (like above) are the common style.
- They **don't apply to the management account**. That's a big reason to keep workloads out of the management account.
- They **don't apply to service-linked roles**.
- They apply only to principals in member accounts. They don't restrict what *external* principals can do to your resources; that's what RCPs are for.

### Resource control policies (RCPs)

**RCPs** (introduced in late 2024) are the resource-side counterpart: attached through Organizations, they set the **maximum permissions on resources** in member accounts, no matter who's calling, including principals from outside your organisation. The canonical use is a **data perimeter**: "no principal outside my organisation may access any S3 bucket, KMS key or secret in our accounts, whatever a bucket policy says." At the time of writing RCPs support a subset of services (including S3, STS, KMS, SQS and Secrets Manager); check the [RCP documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) for the current list.

### Session policies

A **session policy** is passed in the `AssumeRole` (or federation) call and narrows that one session to the intersection of the role's permissions and the session policy. Useful when one broad role serves many callers, e.g. a broker service that gives each tenant credentials scoped to its own S3 prefix.

> **Q&A — Permission boundary or SCP?**
>
> | | Permission boundary | SCP |
> |---|---|---|
> | Attached to | A single IAM user or role | An account, OU or organisation root |
> | Scope | That one identity | Every user and role (and root) in the affected member accounts |
> | Managed in | IAM in the same account | AWS Organizations (management or delegated admin account) |
> | Who can change it | IAM admins in the account (so protect it) | Only organisation administrators; nobody in the member account |
> | Typical use | Let developers create roles safely | Organisation-wide rules: Regions, protect logging, block risky services |
> | Grants permissions | No | No |
>
> Both only set ceilings. Use **SCPs** for rules that must hold for an entire account regardless of who administers it; use **permission boundaries** to delegate IAM administration within an account safely.

## Federation for workloads: no more access keys in CI

A common place long-lived keys linger is CI/CD: a GitHub Actions workflow that deploys to AWS with an IAM user's keys stored as repository secrets. **OIDC federation** removes them. GitHub issues each workflow run a signed OIDC token; AWS trusts GitHub's OIDC provider; the workflow calls `AssumeRoleWithWebIdentity` and gets temporary credentials for a role whose trust policy restricts *which repository and branch* may use it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
        "StringLike": { "token.actions.githubusercontent.com:sub": "repo:crumb-co/web:ref:refs/heads/main" }
      }
    }
  ]
}
```

Without the `sub` condition, **any GitHub repository in the world** could assume the role, so that condition is not optional. The same pattern works for GitLab, Bitbucket, Kubernetes service accounts (EKS's IAM Roles for Service Accounts and EKS Pod Identity) and Amazon Cognito identity pools for mobile app users. For on-premises servers that need AWS access, **IAM Roles Anywhere** issues temporary credentials in exchange for an X.509 certificate from your own certificate authority.

## Least privilege in practice

"Grant exactly what's needed" is easy to say and hard to do: nobody knows in advance every permission an application needs. Professionals treat least privilege as a **loop**, not a one-time design:

1. **Start reasonable.** For people, AWS managed job-function policies; for workloads, a hand-written policy scoped to the app's own resources (IaC tools like CDK generate these well: `bucket.grantRead(fn)`).
2. **Observe.** CloudTrail records every API call with the principal that made it. IAM **last accessed information** shows, per user or role, which services (and for many services, which actions) were used and when.
3. **Tighten.** Remove unused services and actions; replace `*` resources with ARNs; add conditions.
4. **Guard.** Add explicit denies, boundaries and SCPs for the things that must never happen.
5. **Repeat**, especially after features are removed.

### IAM Access Analyzer

**IAM Access Analyzer** automates much of this loop. Its main features at the time of writing:

| Feature | What it does | Cost |
|---|---|---|
| **External access analysis** | Continuously finds resources (S3 buckets, roles, KMS keys, SQS queues, Lambda functions, secrets, snapshots...) shared with principals **outside your account or organisation** (your "zone of trust"), as findings you review | Free |
| **Unused access analysis** | Finds unused roles, unused access keys and passwords, and unused permissions within policies | Paid, per IAM role/user analysed per month |
| **Policy validation** | Checks a policy against grammar and 100+ best-practice checks (errors, security warnings, suggestions) as you write it | Free |
| **Policy generation** | Generates a least-privilege policy from a role's actual activity in CloudTrail | Free (CloudTrail costs apply) |
| **Custom policy checks** | Automated reasoning checks you can run in CI: "does this new policy grant more than the old one?", "does it grant any of these actions?", "does it make this resource public?" | Paid, per check |

Policy validation is the one to start using immediately: it catches the bucket-vs-object resource mismatch, invalid actions and dangerous `PassRole` wildcards before they reach production.

```bash
aws accessanalyzer validate-policy \
  --policy-type IDENTITY_POLICY \
  --policy-document file://policy.json \
  --query "findings[].[findingType,issueCode,findingDetails]" --output table
```

Under the hood, the external-access and custom-policy-check features use **automated reasoning** (AWS's Zelkova engine translates policies into logical formulas and uses an SMT solver to prove properties like "no principal outside this organisation can read this bucket"), which is why they can make guarantees rather than just pattern-match.

### Other tools

- **IAM policy simulator** (console, or `aws iam simulate-principal-policy`): tests whether a principal's policies allow specific actions on specific resources, without making real calls.
- **Credential report** (`aws iam generate-credential-report`): a CSV of every IAM user with password and access key ages and last use. Great for finding stale keys.
- **AWS CloudTrail**: the audit log of every API call. Essential for incident response and for knowing what an app really does. See [Security in depth](18-security-in-depth.md).
- **Encoded authorization messages**: some services (notably EC2) return an encoded failure message; decode it with `aws sts decode-authorization-message` to see which policy denied the request.

### Wildcards: when `*` is acceptable

In **`Action`**, wildcards like `s3:Get*` are acceptable when you've checked what they match (note that `s3:Get*` includes `GetBucketPolicy` and `GetObjectAcl`, not just `GetObject`); `"Action": "*"` belongs only in administrator policies. In **`Resource`**, `"*"` is sometimes unavoidable: some actions (e.g. `s3:ListAllMyBuckets`, `ec2:DescribeInstances`) don't support resource-level permissions at all, which the Service Authorization Reference shows. Otherwise prefer ARNs, ARN prefixes (`table/crumb-*`) or tag conditions. And `"Principal": "*"` in a resource policy with `Allow` makes a resource **public** unless conditions restrict it; Access Analyzer will flag it.

## Hands-on lab: users, groups, policies, a bucket policy and an on-call role

In this lab you'll reproduce the main ideas of this post with the AWS CLI and boto3: a user that starts with no permissions, a group policy scoped to one prefix, a bucket policy whose explicit deny beats everything, and an on-call role that a user assumes for temporary elevated access.

> 💸 **Cost:** IAM is free. The S3 bucket holds a few bytes for a few minutes, a tiny fraction of a cent. Do the **Clean up** step anyway, especially deleting the IAM user's access key.

**Prerequisites:** the AWS CLI v2 configured with an administrator profile (the [fundamentals lab](01-cloud-and-aws-fundamentals.md#hands-on-lab-a-safe-account-and-your-first-api-calls) creates `crumb-admin` with IAM Identity Center), Python 3 with boto3, and a scratch directory.

> **Note:** this lab creates an IAM user with an access key so you can see long-lived credentials, profiles and the two-way model in action. That's fine for learning in a personal account; in a real company, people would come through IAM Identity Center and no access key would exist. Delete it at the end.

### Step 1: Set up variables and a bucket

```bash
export AWS_PROFILE=crumb-admin
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="crumb-iam-lab-${ACCOUNT_ID}"

aws s3 mb "s3://${BUCKET}"
echo "vanilla sponge, 20 guests" > order.txt
aws s3 cp order.txt "s3://${BUCKET}/orders/order-001.txt"
aws s3 cp order.txt "s3://${BUCKET}/archive/2026/order-000.txt"
```

### Step 2: Create a group and a user with no permissions

```bash
aws iam create-group --group-name bakers
aws iam create-user --user-name alex-lab
aws iam add-user-to-group --group-name bakers --user-name alex-lab

aws iam create-access-key --user-name alex-lab \
  --query "AccessKey.[AccessKeyId,SecretAccessKey]" --output text
```

The last command prints the key ID and secret **once**. Store them in a new profile (this writes to `~/.aws/credentials`):

```bash
aws configure --profile alex-lab
# AWS Access Key ID: <paste>
# AWS Secret Access Key: <paste>
# Default region name: us-east-1
# Default output format: json
```

Now act as alex. Note the explicit `--profile`, which overrides `AWS_PROFILE`:

```bash
aws sts get-caller-identity --profile alex-lab
# "Arn": "arn:aws:iam::<account>:user/alex-lab"   ← authentication works

aws s3 ls "s3://${BUCKET}/orders/" --profile alex-lab
# An error occurred (AccessDenied) when calling the ListObjectsV2 operation:
# User: arn:aws:iam::<account>:user/alex-lab is not authorized to perform:
# s3:ListBucket ... because no identity-based policy allows the s3:ListBucket action
```

Authentication succeeded, authorization failed: an **implicit deny**. (If the first call fails with `InvalidClientTokenId`, wait ten seconds; IAM is eventually consistent.)

### Step 3: Write, validate and attach a scoped group policy

Create `bakers-orders.json`, which lets the group list and read/write only the `orders/` prefix:

```bash
cat > bakers-orders.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyOrdersPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::${BUCKET}",
      "Condition": { "StringLike": { "s3:prefix": ["orders/", "orders/*"] } }
    },
    {
      "Sid": "ReadWriteOrders",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::${BUCKET}/orders/*"
    }
  ]
}
EOF

aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY \
  --policy-document file://bakers-orders.json --query findings
# []   ← no errors or warnings
```

For contrast, validate a broken version that puts `s3:PutObject` on the bucket ARN and see the finding:

```bash
cat > broken.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": "s3:PutObject",
                  "Resource": "arn:aws:s3:::${BUCKET}" }] }
EOF
aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY \
  --policy-document file://broken.json \
  --query "findings[].[findingType,issueCode,findingDetails]" --output text
```

Read whatever findings come back; the validator's checks evolve, so the exact issue codes may differ from what you expect. Policy validation catches many mistakes, but not every logically useless statement, which is why the next steps also *test* the policy with real calls.

Create the real policy as a customer managed policy and attach it to the group:

```bash
POLICY_ARN=$(aws iam create-policy --policy-name bakers-orders \
  --policy-document file://bakers-orders.json --query Policy.Arn --output text)
aws iam attach-group-policy --group-name bakers --policy-arn "$POLICY_ARN"
```

Wait a few seconds, then try again as alex:

```bash
aws s3 ls "s3://${BUCKET}/orders/" --profile alex-lab              # works
aws s3 cp "s3://${BUCKET}/orders/order-001.txt" - --profile alex-lab   # prints the order
aws s3 cp order.txt "s3://${BUCKET}/orders/order-002.txt" --profile alex-lab   # works

aws s3 ls --profile alex-lab                                       # AccessDenied: no s3:ListAllMyBuckets
aws s3 ls "s3://${BUCKET}/archive/" --profile alex-lab             # AccessDenied: prefix condition fails
aws s3 rm "s3://${BUCKET}/orders/order-002.txt" --profile alex-lab # AccessDenied: no s3:DeleteObject
```

Each denial is an implicit deny: nothing allowed it.

### Step 4: Add a bucket policy with an explicit deny

Make `archive/` write-once for everyone, using the `Resource` element to target just that prefix:

```bash
cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ArchiveIsWriteOnce",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::${BUCKET}/archive/*"
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://bucket-policy.json
```

Now even your administrator, whose `AdministratorAccess` allows `s3:*`, is blocked:

```bash
aws s3 cp order.txt "s3://${BUCKET}/archive/2026/order-new.txt"
# AccessDenied ... with an explicit deny in a resource-based policy
```

Explicit deny beats every allow.

### Step 5: Create the on-call role

Trust policy: allow the account to assume the role, and let identity policies decide who exactly:

```bash
cat > oncall-trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role --role-name crumb-oncall-lab \
  --assume-role-policy-document file://oncall-trust.json \
  --max-session-duration 3600
aws iam attach-role-policy --role-name crumb-oncall-lab \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
```

Because the trust policy names the account, alex also needs permission to assume it:

```bash
cat > assume-oncall.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::${ACCOUNT_ID}:role/crumb-oncall-lab"
    }
  ]
}
EOF
aws iam put-user-policy --user-name alex-lab \
  --policy-name assume-oncall --policy-document file://assume-oncall.json
```

(In production you'd add `"Condition": {"Bool": {"aws:MultiFactorAuthPresent": "true"}}` to the trust policy and an `mfa_serial` to the profile.)

### Step 6: Assume the role from the CLI

Add a role profile to `~/.aws/config`:

```bash
cat >> ~/.aws/config <<EOF

[profile oncall-lab]
role_arn = arn:aws:iam::${ACCOUNT_ID}:role/crumb-oncall-lab
source_profile = alex-lab
role_session_name = alex-oncall
region = us-east-1
EOF
```

```bash
aws sts get-caller-identity --profile oncall-lab
# "Arn": "arn:aws:sts::<account>:assumed-role/crumb-oncall-lab/alex-oncall"

aws s3 ls --profile oncall-lab                                       # works now: role has s3:*
aws s3 rm "s3://${BUCKET}/orders/order-002.txt" --profile oncall-lab # works
aws s3 cp order.txt "s3://${BUCKET}/archive/x.txt" --profile oncall-lab  # still denied: explicit deny
aws s3 rm "s3://${BUCKET}/orders/order-001.txt" --profile alex-lab   # still denied as plain alex
```

The same person has different permissions depending on which identity they're using, and the bucket's explicit deny holds for both.

### Step 7: Assume the role with boto3

Save as `assume_oncall.py`:

```python
import sys

import boto3
from botocore.exceptions import ClientError

account_id, bucket = sys.argv[1], sys.argv[2]
role_arn = f"arn:aws:iam::{account_id}:role/crumb-oncall-lab"

alex = boto3.Session(profile_name="alex-lab", region_name="us-east-1")
print("as alex:  ", alex.client("sts").get_caller_identity()["Arn"])

resp = alex.client("sts").assume_role(RoleArn=role_arn, RoleSessionName="alex-python")
creds = resp["Credentials"]
print("expires:  ", creds["Expiration"], "| key starts with", creds["AccessKeyId"][:4])

oncall = boto3.Session(
    aws_access_key_id=creds["AccessKeyId"],
    aws_secret_access_key=creds["SecretAccessKey"],
    aws_session_token=creds["SessionToken"],
    region_name="us-east-1",
)
print("as role:  ", oncall.client("sts").get_caller_identity()["Arn"])

s3 = oncall.client("s3")
names = [b["Name"] for b in s3.list_buckets()["Buckets"]]
print("buckets visible to the role:", len(names))

try:
    s3.put_object(Bucket=bucket, Key="archive/from-python.txt", Body=b"nope")
except ClientError as e:
    print("archive write:", e.response["Error"]["Code"])   # AccessDenied
```

```bash
python3 assume_oncall.py "$ACCOUNT_ID" "$BUCKET"
```

Note the `ASIA` prefix on the temporary key and the expiry one hour out.

### Step 8: Look at what was recorded

Open **CloudTrail → Event history** in the console and filter by **User name** `alex-oncall` or **Event name** `AssumeRole`. You'll see the role assumption with the session name, and the S3 management calls made under the role. (S3 object-level calls such as `GetObject` are **data events**, which CloudTrail records only if you enable them on a trail.)

### Step 9: Clean up

Order matters: remove the bucket policy first, then the data, then IAM objects (policies must be detached before deletion, and users must have no keys, policies or groups).

```bash
export AWS_PROFILE=crumb-admin

# S3
aws s3api delete-bucket-policy --bucket "$BUCKET"
aws s3 rm "s3://${BUCKET}" --recursive
aws s3 rb "s3://${BUCKET}"

# Role
aws iam detach-role-policy --role-name crumb-oncall-lab \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam delete-role --role-name crumb-oncall-lab

# User
aws iam delete-user-policy --user-name alex-lab --policy-name assume-oncall
for KEY in $(aws iam list-access-keys --user-name alex-lab \
             --query "AccessKeyMetadata[].AccessKeyId" --output text); do
  aws iam delete-access-key --user-name alex-lab --access-key-id "$KEY"
done
aws iam remove-user-from-group --group-name bakers --user-name alex-lab
aws iam delete-user --user-name alex-lab

# Group and policy
aws iam detach-group-policy --group-name bakers --policy-arn "$POLICY_ARN"
aws iam delete-group --group-name bakers
aws iam delete-policy --policy-arn "$POLICY_ARN"

rm -f order.txt *.json
```

Finally, remove the `[alex-lab]` section from `~/.aws/credentials` and the `[profile alex-lab]` / `[profile oncall-lab]` sections from `~/.aws/config` with a text editor.

## Production practice

### A reference setup

How a well-run company like a grown-up Crumb & Co. typically organises access:

```mermaid
flowchart TB
  IdP[Company identity provider<br/>Google Workspace / Okta / Entra ID] --> IC[IAM Identity Center]
  IC -->|permission sets| Prod[Prod account<br/>ReadOnly for devs<br/>Admin via approved on-call role]
  IC --> Stg[Staging account<br/>PowerUser for devs]
  IC --> Dev[Dev / sandbox accounts<br/>broad access]
  GH[GitHub Actions] -->|OIDC, AssumeRoleWithWebIdentity| Deploy[Deploy roles in each account]
  Org[AWS Organizations<br/>SCPs + RCPs] -.guardrails.-> Prod
  Org -.-> Stg
  Org -.-> Dev
  Prod --> SR[Service roles: Lambda, ECS task,<br/>EC2 instance profiles, least privilege]
```

- **People** sign in through IAM Identity Center with MFA, connected to the company directory. Developers get read-only access in production by default and elevate through a time-limited on-call permission set when needed.
- **Workloads** run with service roles, each scoped to the resources that workload uses, ideally generated by IaC.
- **CI/CD** uses OIDC federation; there are no long-lived keys in pipelines.
- **Organisation-wide guardrails** (SCPs and RCPs) enforce allowed Regions, protect CloudTrail and security tooling, block leaving the organisation, and keep data inside the organisation's perimeter.
- **IAM users** are rare exceptions, documented, with keys rotated and monitored.
- **Monitoring:** Access Analyzer findings, unused-access reviews, alerts on root user sign-in and on IAM changes, CloudTrail in a separate log-archive account.

### Common mistakes

| Mistake | Why it's dangerous | Better |
|---|---|---|
| Access keys in code, `.env` files committed to Git, or container images | Leaks are scanned and exploited within minutes | Roles for workloads, profiles/Identity Center for people, secret scanning in Git |
| `"Action": "*", "Resource": "*"` for an application "to get it working" | Any bug or compromise has full account power | Start from the actions the app uses; validate with Access Analyzer; generate from CloudTrail |
| `iam:PassRole` on `*` | Lets someone run code as any role, including admin | Scope to role-name prefixes and `iam:PassedToService` |
| Trust policies with `"Principal": {"AWS": "*"}` or an OIDC trust without a `sub` condition | Anyone (or any GitHub repo) can assume the role | Name specific principals; always constrain `sub`; add `aws:PrincipalOrgID` |
| Granting IAM-management rights and thinking it's limited | Self-escalation to admin | Permission boundaries, SCPs, protect the boundary policies |
| Putting workloads in the organisation's management account | SCPs don't apply there | Keep the management account empty except for org administration |
| Forgetting `aws:SourceArn`/`aws:SourceAccount` on service-principal resource policies | Confused deputy | Always add them when trusting a service principal |
| Testing permissions only as an admin | Works on your machine, `AccessDenied` in production | Test with the real role (`--profile`, policy simulator) |
| Never removing permissions | Permission creep over the years | Quarterly review with last-accessed data and unused-access findings |

### Debugging `AccessDenied`, a checklist

1. **Who am I really?** `aws sts get-caller-identity` with the same profile, environment variables and machine. A stray `AWS_ACCESS_KEY_ID` is a frequent culprit.
2. **Read the full error message**: it names the principal, the action, the resource ARN, and often the policy type that denied.
3. **Is the action name right?** Check the Service Authorization Reference: some operations need extra permissions (e.g. reading an object encrypted with a customer KMS key also needs `kms:Decrypt` on the key).
4. **Does the resource ARN match the action's resource type?** (bucket vs. object, table vs. index: `table/Orders/index/*` for GSIs).
5. **Is there an explicit deny?** In a resource-based policy, an SCP, an RCP or a permission boundary.
6. **Cross-account?** Both sides must allow.
7. **Conditions?** MFA, source IP (which doesn't apply through VPC endpoints), Region, tags.
8. **Just changed something?** Wait a few seconds; IAM is eventually consistent.
9. **Still stuck?** Use the policy simulator, or look at the CloudTrail event's `errorCode` and `errorMessage`.

## How IAM connects to everything else

IAM is in every other post of this series, because every AWS service uses it:

- **[Storage: S3, EBS, EFS](03-storage-s3-ebs-efs.md)**: bucket policies, Block Public Access, presigned URLs (which carry the signer's permissions), and object ownership.
- **[Networking: VPC](04-networking-vpc.md)**: VPC endpoint policies are another resource-based policy, and `aws:SourceVpce` conditions tie IAM to the network.
- **[EC2](05-compute-ec2.md)**, **[Containers](06-containers.md)** and **[Serverless](07-serverless-and-microservices.md)**: instance profiles, task roles and execution roles.
- **[Infrastructure as Code](08-infrastructure-as-code.md)**: CDK's `grant*` methods generate least-privilege policies for you, and deployment itself runs through roles.
- **[DynamoDB](10-nosql-dynamodb.md)**: fine-grained access with `dynamodb:LeadingKeys` for per-user data.
- **[Messaging and events](13-messaging-and-events.md)**: SQS and SNS access policies for service-to-service delivery.
- **[Security in depth](18-security-in-depth.md)**: KMS key policies, CloudTrail, GuardDuty and Security Hub, which build on everything here.
- **[GCP and multi-cloud](20-gcp-and-multi-cloud.md)**: how Google Cloud's IAM (bindings of roles to members on a resource hierarchy) differs from AWS's policy model.

## References

- IAM User Guide — https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
- Security best practices in IAM — https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- AWS account root user — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html
- IAM identities (users, groups, roles) — https://docs.aws.amazon.com/IAM/latest/UserGuide/id.html
- Policies and permissions — https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html
- IAM JSON policy elements reference — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html
- `Principal` element — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html
- Condition operators — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html
- Global condition context keys — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html
- Policy variables — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_variables.html
- Policy evaluation logic — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html
- Cross-account policy evaluation logic — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html
- Identity-based and resource-based policies — https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html
- Permissions boundaries — https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html
- ABAC for AWS — https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html
- IAM roles — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html
- Switching to a role (console) — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html
- Using an IAM role in the AWS CLI — https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html
- STS `AssumeRole` API — https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html
- boto3 STS `assume_role` — https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sts/client/assume_role.html
- boto3 sessions — https://boto3.amazonaws.com/v1/documentation/api/latest/reference/core/session.html
- Temporary security credentials — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html
- Granting a user permissions to pass a role (`iam:PassRole`) — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html
- Using an IAM role to grant permissions to applications on EC2 (instance profiles) — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html
- Lambda execution role — https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html
- The confused deputy problem — https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html
- Providing access to third parties with an external ID — https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html
- Configuring OpenID Connect in AWS for GitHub Actions — https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services
- Service control policies — https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- Resource control policies — https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html
- IAM Access Analyzer — https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
- IAM quotas — https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html
- Service Authorization Reference (actions, resources, condition keys) — https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
- Amazon S3 actions for IAM — https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazons3.html
- Backes et al., *Semantic-based Automated Reasoning for AWS Access Policies using SMT* (the Zelkova paper), FMCAD 2018.
- Chris Richardson, *Microservices Patterns*, Chapter 11 ("Developing production-ready services"), section on security, for how service identities and access tokens fit into a microservice architecture.
