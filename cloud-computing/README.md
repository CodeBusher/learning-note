# AWS from Zero to Specialist

A 21-part series on building and running systems on Amazon Web Services. It's written for engineers who have never used AWS, and it goes deep enough to help you become the person your team asks about it.

Every post:

- opens with a **TL;DR** you can stop at,
- starts from first principles, then goes into the details: internals, guarantees, limits, pricing and failure modes,
- answers common questions, and explains pairs of concepts people often confuse, in **Q&A boxes** right where the confusion comes up,
- includes a **hands-on lab** with a clean-up step, so you don't leave anything running that costs money.

The series follows one running example, **Crumb & Co.**, a bakery that takes custom cake orders online. It starts as a single upload page and grows into a multi-shop business with a mobile app and analytics.

Labs in posts 01–07 use the AWS console, the CLI and Python (boto3). From post 08 on, everything is built with infrastructure as code (AWS CDK in TypeScript).

## Part I — Foundations

| # | Post | You'll learn |
|---|---|---|
| 01 | [What the Cloud Is and How AWS Is Organized](01-cloud-and-aws-fundamentals.md) | Service models, regions and AZs, shared responsibility, pricing, safe account setup, console vs CLI vs SDK |
| 02 | [IAM: Identities, Policies and Roles](02-iam.md) | Users, groups and roles; identity-based vs resource-based policies; how AWS evaluates policies; STS; least privilege |
| 03 | [Storage: S3, EBS and EFS](03-storage-s3-ebs-efs.md) | Block vs file vs object storage; S3 in depth: consistency, storage classes, performance, security |
| 04 | [Networking: VPC from First Principles](04-networking-vpc.md) | IP and CIDR, subnets, route tables, internet and NAT gateways, security groups vs NACLs, endpoints |

## Part II — Compute

| # | Post | You'll learn |
|---|---|---|
| 05 | [Virtual Machines: EC2](05-compute-ec2.md) | Hypervisors and Nitro, AMIs, instance families, purchasing options |
| 06 | [Containers: Docker, ECS, EKS and Fargate](06-containers.md) | Images and layers, ECR, task definitions, ECS vs EKS, Fargate |
| 07 | [Serverless and Microservices: Lambda and API Gateway](07-serverless-and-microservices.md) | Cold starts, concurrency, event sources, service boundaries, choosing a compute option |
| 08 | [Infrastructure as Code: CDK, CloudFormation and Terraform](08-infrastructure-as-code.md) | Why IaC, CDK internals, CloudFormation stacks, Terraform state, tool comparison |

## Part III — Data

| # | Post | You'll learn |
|---|---|---|
| 09 | [Relational Databases and RDS](09-relational-databases-rds.md) | SQL, B-tree indexes, joins, ACID, RDS Multi-AZ and read replicas, Aurora |
| 10 | [NoSQL and DynamoDB](10-nosql-dynamodb.md) | NoSQL families, partition and sort keys, query vs scan, GSI vs LSI, single-table design |
| 11 | [Distributed Data: Sharding, Replication and Consistency](11-distributed-data.md) | Partitioning, replication topologies, quorums, consistency levels, CAP and PACELC |
| 12 | [Caching and CDNs](12-caching-and-cdn.md) | CloudFront, ElastiCache, DAX, caching strategies, invalidation and stampedes |

## Part IV — Connecting services

| # | Post | You'll learn |
|---|---|---|
| 13 | [Messaging and Events: SQS, SNS and EventBridge](13-messaging-and-events.md) | Async communication, visibility timeout, DLQs, FIFO, fan-out, streams vs queues |
| 14 | [Resilience Patterns](14-resilience-patterns.md) | Timeouts, retries with backoff and jitter, idempotency, circuit breakers, sidecars |
| 15 | [Transactions Across Services: Outbox, Event Sourcing and Sagas](15-distributed-transactions-sagas.md) | Why 2PC falls short, outbox, event sourcing, saga orchestration vs choreography, Step Functions |

## Part V — Operating in production

| # | Post | You'll learn |
|---|---|---|
| 16 | [Observability: CloudWatch and X-Ray](16-observability.md) | Logs → metrics → alarms → actions, Logs Insights, custom metrics, tracing, SLOs |
| 17 | [Scaling and Load Balancing](17-scaling-and-load-balancing.md) | Auto Scaling policies, ALB vs NLB, target groups, health checks, Route 53 routing |
| 18 | [Security in Depth](18-security-in-depth.md) | Encryption, KMS, Secrets Manager, WAF and Shield, CloudTrail, GuardDuty |

## Part VI — The bigger picture

| # | Post | You'll learn |
|---|---|---|
| 19 | [Data Engineering on AWS](19-data-engineering.md) | ETL vs ELT, data lakes and warehouses, Parquet, Glue, Athena, Redshift |
| 20 | [Beyond AWS: GCP and Multi-Cloud](20-gcp-and-multi-cloud.md) | GCP for AWS users, service map, Terraform on GCP, multi-cloud trade-offs |
| 21 | [Capstone: Designing with the Well-Architected Framework](21-capstone-well-architected.md) | The six pillars, and Crumb & Co.'s full system designed end to end |

## Recommended reading

- *Designing Data-Intensive Applications*, Martin Kleppmann (posts 09–13, 19)
- *Microservices Patterns*, Chris Richardson (posts 07, 13–15)
