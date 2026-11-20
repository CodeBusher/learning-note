# Infrastructure as Code on AWS: CloudFormation, CDK and Terraform

This post is for engineers who have clicked around AWS (or followed the earlier posts in this series on [IAM](02-iam.md), [S3](03-storage-s3-ebs-efs.md), [VPC](04-networking-vpc.md), [EC2](05-compute-ec2.md), [containers](06-containers.md) and [Lambda](07-serverless-and-microservices.md)) and now want to set up infrastructure the way real teams do: as reviewed, repeatable code. We'll start with how the industry got here, go deep on **CloudFormation** (the engine AWS uses to build things from a description), build a small app step by step with **AWS CDK**, then build the same app with **Terraform** and compare all the major tools. By the end you'll be able to choose an IaC tool, read what it generates, change production safely, and recognize the failure modes that bite teams in practice.

## TL;DR

- **Infrastructure as Code (IaC)** means writing a *declarative description of the end state* (resources and their settings) and letting a tool create, update and delete real resources to match. Unlike a script of API calls, the tool **remembers what it manages**, which gives you clean rollback, ownership, history, drift detection and one-command cleanup.
- **CloudFormation** is AWS's built-in IaC engine. You give it a **template** (YAML/JSON); it creates a **stack**, computes a **change set** for every update, orders work by dependencies, **rolls back** on failure, and can detect **drift** between the deployed template and reality. Outputs/exports, nested stacks and StackSets let stacks share values and scale across accounts and regions.
- **AWS CDK** is a code generator: TypeScript/Python/Java/C#/Go programs → CloudFormation templates (`cdk synth`), which CloudFormation then deploys (`cdk deploy`). Its value is **L2 constructs** with secure defaults and `grant*` methods. Values that only exist after deploy appear in your code as **tokens**.
- **Terraform** describes resources in **HCL**, talks to AWS APIs directly through a **provider**, and records what it manages in a **state file** that *you* must store safely (S3 backend with locking). Workflow: `init` → `plan` → `apply`. It works across clouds, has no automatic rollback, and its next `apply` reverts drift on attributes it manages.
- Stateful resources need protection in every tool: **RemovalPolicy / DeletionPolicy `Retain`**, termination protection, `prevent_destroy`, and always reading the **diff/plan for "replace"** before deploying. Renaming a CDK construct id or a Terraform resource address replaces the resource unless you tell the tool it moved.
- Pass values between CDK stacks **through props** (CDK wires up exports and deploy order for you); use explicit `CfnOutput` exports + `Fn.importValue` only across separate apps, and beware the "deadly embrace" when removing them.
- Choose **CDK** for AWS-only teams who think in code, **Terraform/OpenTofu** for multi-cloud or platform teams standardized on HCL, **raw CloudFormation** for small templates or AWS-native tooling (StackSets, Service Catalog), and **Pulumi** for multi-cloud in general-purpose languages.

## Background: how teams set up cloud resources

Every app on AWS needs **infrastructure**: the storage, databases, servers, networks and permissions it runs on. Over the years, engineers have created that infrastructure in three main ways. Each one was invented to fix the problems of the one before it.

To make this concrete, follow one small team through all three. You've just joined **Crumb & Co.**, a local bakery that takes custom cake orders online. The owner wants a new feature: customers upload a photo of the cake they have in mind, and the bakers see a list of every photo, with its name, size and upload time.

### Era 1: clicking in the console

Most people meet AWS through the **AWS Management Console**, the website where you click "Create bucket", fill in a form and press a button. Engineers jokingly call running infrastructure this way **"ClickOps"**.

On Friday you click the feature together: a storage bucket for the photos, a database table for the list, and a small function that connects them. It works, and you go home happy.

On Monday the owner says: *"Before the holiday rush, let's have a separate test copy, so we don't break the live site."* You try to repeat about forty clicks from memory. You miss one setting: the test function times out after 3 seconds instead of 30. Now big photos work in production but fail in testing, and you lose an afternoon working out why the two copies behave differently.

That's the core problem with clicking: **the console doesn't remember *why* things are the way they are, and you can't replay it.** A setup made by hand can't be reviewed, copied exactly, or rebuilt after a mistake. It lives only in someone's memory or, at best, in a wiki page of screenshots that slowly goes out of date.

### Era 2: scripts that create resources one by one

The natural next step, and how many teams worked for years: **write code that makes the same API calls the console makes.** You can do this with shell scripts using the **AWS CLI** (the `aws` command), or with an AWS **SDK** (software development kit), a library for your programming language. For Python that's **boto3**:

```python
import boto3

s3 = boto3.client('s3')
dynamodb = boto3.client('dynamodb')
lambda_client = boto3.client('lambda')

s3.create_bucket(Bucket='crumb-cake-photos-test')
dynamodb.create_table(TableName='cake-photos-test', ...)
lambda_client.create_function(FunctionName='record-cake-photo-test', ...)   # ← fails here
```

This is a real improvement. The setup is now written down, lives in git, and can be re-run. Your teammate writes exactly this script for the test copy. Then the problems show up:

| Problem | What happens at Crumb & Co. |
|---|---|
| **No clean undo** | The script fails on line 3 (a typo in a permission). The bucket and table already exist, the function doesn't. Running the script again fails immediately with "bucket already exists". Someone has to check by hand what got created and delete it before trying again. |
| **No ownership** | Six months later the account has 40 buckets. Is `crumb-cake-photos-test-2` still in use? Which feature does it belong to? Nobody knows, so nobody dares delete it. |
| **No history** | During a busy weekend someone raises the function's timeout in the console to stop errors. The script says 30 seconds; reality says 60. There's no record of who changed it, when, or why. |
| **Can't detect changes** | Because nothing compares "what the script created" with "what's there now", that timeout change stays invisible until it causes the next mystery. |
| **Leftovers cost money** | When the test copy is no longer needed, you delete what you remember. A forgotten test server keeps running and shows up on the bill for months. |

All five problems share one root cause. A script like this is a **list of steps**: create this, then that, then the other. It knows what it did only *while it's running*. Once it finishes, **nothing remembers what was supposed to exist.**

### Era 3: Infrastructure as Code

**Infrastructure as Code (IaC)** fixes the root cause. Instead of writing *steps*, you write a **description of the end result**, and a tool keeps that description and makes reality match it.

Here's an everyday version of the difference. You can get to a friend's house by taking a taxi in two ways:
- **Turn-by-turn directions** ("left at the bakery, right after the bridge, third house"). If one road is closed, the directions break, and nobody else can tell where you were going. This is the **imperative** style of Era 2's scripts.
- **The address.** The driver works out the route, handles closed roads, and anyone who reads the address knows the destination. This is the **declarative** style of IaC.

With IaC, Crumb & Co. writes *"there should be one bucket, one table and one function, configured like this"*. The tool keeps that description, and that's what lets it answer the questions a script never could:

- **What belongs to this feature?** Everything in its description.
- **How do I undo a failed change?** Go back to the previous description, automatically.
- **What changed, and who changed it?** Every change to the description is recorded.
- **Does reality still match?** Compare the two.
- **How do I remove the whole test copy?** Delete its description, and everything in it goes.

Under the hood, every declarative IaC tool runs the same loop, often called **reconciliation**:

```
  desired state  ──┐
  (your code)      ├──► diff ──► plan of create / update / replace / delete ──► API calls ──► new recorded state
  recorded state ──┘
  (what the tool
   thinks exists)
```

The tools differ mainly in **where the recorded state lives** (inside an AWS service, or in a file you store), **who makes the API calls** (an AWS service, or a program on your machine), and **what language you write** the desired state in.

A short timeline, so the names you'll meet make sense:

| Year | Milestone |
|---|---|
| 2006 | AWS launches S3 and EC2. Infrastructure is created by clicking or calling APIs. |
| 2011 | **AWS CloudFormation** launches: describe resources in a JSON (later also YAML) **template**, and AWS creates and tracks them. |
| 2013 | The unified **AWS CLI** makes scripting AWS from a terminal easy. |
| 2014 | **Terraform** launches: declarative IaC that works across many cloud providers. |
| 2015 | **boto3**, today's Python SDK, is released. |
| 2016 | **AWS SAM** (Serverless Application Model) adds a shorthand for serverless resources on top of CloudFormation. |
| 2018 | **Pulumi** launches: multi-cloud IaC in general-purpose languages. |
| 2019 | **AWS CDK** reaches general availability: write IaC in a normal programming language, which generates CloudFormation templates. (CDK v2, the current major version, followed in 2021.) |
| 2023 | HashiCorp moves Terraform to the Business Source License; the community forks the last open-source version as **OpenTofu** (Linux Foundation). |

This post covers the three you're most likely to meet on AWS: **CloudFormation**, **AWS CDK** and **Terraform**, and compares them with Pulumi at the end.

---

## CloudFormation: the engine underneath

**AWS CloudFormation** is the AWS service that turns a description of resources into real resources and then keeps managing them. Even if you never write a CloudFormation template by hand, you need to understand it: CDK and SAM generate CloudFormation, the AWS console's "deploy this sample" buttons use it, and every CDK error message you'll ever debug comes from it.

### Templates: the description

A **template** is a YAML or JSON document describing resources. Here is part of Crumb & Co.'s cake-photo feature, written as a raw template: the table and the function that writes to it.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Crumb & Co. cake-request table and recorder function

Parameters:
  Env:
    Type: String
    AllowedValues: [dev, prod]
    Default: dev

Conditions:
  IsProd: !Equals [!Ref Env, prod]

Resources:
  UploadsTable:
    Type: AWS::DynamoDB::Table
    DeletionPolicy: Retain          # keep the data if the stack is deleted
    UpdateReplacePolicy: Retain     # keep the old table if an update replaces it
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: fileKey
          AttributeType: S
      KeySchema:
        - AttributeName: fileKey
          KeyType: HASH
      PointInTimeRecoverySpecification:
        PointInTimeRecoveryEnabled: !If [IsProd, true, false]

  RecorderRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: lambda.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
      Policies:
        - PolicyName: write-uploads-table
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action: dynamodb:PutItem
                Resource: !GetAtt UploadsTable.Arn

  RecordUpload:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.12
      Handler: index.handler
      Role: !GetAtt RecorderRole.Arn
      Timeout: 30
      Environment:
        Variables:
          TABLE_NAME: !Ref UploadsTable
      Code:
        ZipFile: |
          import os, boto3
          table = boto3.resource('dynamodb').Table(os.environ['TABLE_NAME'])
          def handler(event, context):
              for r in event['Records']:
                  o = r['s3']['object']
                  table.put_item(Item={'fileKey': o['key'], 'sizeBytes': o.get('size', 0),
                                       'uploadedAt': r['eventTime']})

Outputs:
  TableName:
    Value: !Ref UploadsTable
    Export:
      Name: !Sub '${AWS::StackName}-TableName'
```

The top-level **sections** of a template:

| Section | Required? | Purpose |
|---|---|---|
| `AWSTemplateFormatVersion` | No | Always `2010-09-09`, the only version that exists. |
| `Description` | No | Free text shown in the console. |
| `Parameters` | No | Inputs supplied at deploy time (`Env` above), with types and allowed values. |
| `Mappings` | No | Static lookup tables, e.g. region → AMI ID. |
| `Conditions` | No | Booleans computed from parameters (`IsProd`), used to switch properties or whole resources on and off. |
| `Transform` | No | Macros that rewrite the template before deployment, e.g. `AWS::Serverless-2016-10-31` for SAM. |
| `Resources` | **Yes** | The resources. Each has a **logical ID** (`UploadsTable`), a `Type` (`AWS::DynamoDB::Table`) and `Properties`. |
| `Outputs` | No | Values to show after deploy, and optionally **export** to other stacks. |

Templates are wired together with **intrinsic functions**, which CloudFormation evaluates during deployment:

| Function | Meaning | Example |
|---|---|---|
| `!Ref` | A resource's default identifier (usually its physical name), or a parameter's value | `!Ref UploadsTable` → the real table name |
| `!GetAtt` | Another attribute of a resource | `!GetAtt UploadsTable.Arn` |
| `!Sub` | String interpolation | `!Sub 'arn:aws:s3:::${Bucket}/*'` |
| `!Join`, `!Select`, `!Split` | String and list manipulation | |
| `!If`, `!Equals`, `!And`, `!Or`, `!Not` | Conditional values | `!If [IsProd, true, false]` |
| `!ImportValue` | Read another stack's export | `!ImportValue Data-TableName` |
| `!FindInMap` | Read from `Mappings` | |

There are also **pseudo parameters** that are always available: `AWS::AccountId`, `AWS::Region`, `AWS::StackName`, `AWS::Partition`, `AWS::URLSuffix`.

Notice two things. First, `!Ref` and `!GetAtt` are how CloudFormation learns the **dependency graph**: because the function's role refers to the table, the table is created first. You can also force an order with `DependsOn`. Second, this is already 70 lines for one table and one function, and we haven't connected the S3 bucket yet. (Wiring an S3 event notification in raw CloudFormation is famously awkward: the bucket needs the function's ARN, and the function's invoke permission needs the bucket's ARN, a circular reference you have to break by hand. Keep that in mind; CDK solves it for you in Step 6.)

### Stacks: the memory

You deploy a template as a **stack**: a named, managed collection of the resources the template describes. The stack *is* the memory that Era 2's scripts lacked. For every resource, CloudFormation records the mapping **logical ID → physical ID** (`UploadsTable` → `crumb-data-UploadsTable-1QW2E3R4T5Y6`), the template that was last deployed, the parameter values, and a timestamped **event log** of everything that happened. The **Events** tab in the console is your history; **AWS CloudTrail** additionally records *which IAM identity* called `CreateStack` or `UpdateStack`.

A stack moves through **status** values. The ones worth knowing:

```
CREATE_IN_PROGRESS ─► CREATE_COMPLETE
        └─► CREATE_FAILED ─► ROLLBACK_IN_PROGRESS ─► ROLLBACK_COMPLETE   (dead: can only be deleted)

UPDATE_IN_PROGRESS ─► UPDATE_COMPLETE_CLEANUP_IN_PROGRESS ─► UPDATE_COMPLETE
        └─► UPDATE_ROLLBACK_IN_PROGRESS ─► UPDATE_ROLLBACK_COMPLETE      (failed, safely undone)
                         └─► UPDATE_ROLLBACK_FAILED                      (stuck!)

DELETE_IN_PROGRESS ─► DELETE_COMPLETE
        └─► DELETE_FAILED                                                (e.g. non-empty bucket)
```

Two of these surprise everyone once:
- **`ROLLBACK_COMPLETE`** after a *failed first creation* is not a usable stack. You can't update it; you must delete it and create it again.
- **`UPDATE_ROLLBACK_FAILED`** means the rollback itself failed, usually because someone changed or deleted a resource by hand so the old configuration can't be restored. Recover with **Stack actions → Continue update rollback** (optionally telling CloudFormation to skip the broken resources), then fix the cause. The simplest prevention: never change stack-managed resources by hand.

Quotas worth knowing at the time of writing: 500 resources per stack, 200 parameters and 200 outputs per template, and a template body of 51,200 bytes when passed directly (1 MB when uploaded to S3). See the [CloudFormation quotas page](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html) for current values.

### Change sets: how updates work

When you update a stack, CloudFormation does **not** tear it down and rebuild it. It compares the new template with the deployed one and produces a **change set**: a list of resources to **Add**, **Modify** or **Remove**. You can create a change set, inspect it, and only then execute it:

```bash
aws cloudformation create-change-set --stack-name crumb-data --change-set-name raise-timeout \
  --template-body file://template.yaml --parameters ParameterKey=Env,ParameterValue=dev \
  --capabilities CAPABILITY_IAM
aws cloudformation describe-change-set --stack-name crumb-data --change-set-name raise-timeout
aws cloudformation execute-change-set  --stack-name crumb-data --change-set-name raise-timeout
```

(`aws cloudformation deploy` wraps all three steps in one command. `--capabilities CAPABILITY_IAM` is you acknowledging that the template creates IAM resources; CloudFormation refuses otherwise. `CAPABILITY_NAMED_IAM` is needed if those IAM resources have fixed names, and `CAPABILITY_AUTO_EXPAND` if the template uses macros such as SAM's transform.)

For every **Modify**, the change set tells you *how* the property will be updated. Each resource property in the documentation is labelled with one of three **update behaviors**:

| Update behavior | Meaning | Example |
|---|---|---|
| **No interruption** | Changed in place, resource keeps working | Lambda timeout, memory, environment variables |
| **Some interruption** | Changed in place, but briefly unavailable (e.g. a restart) | EC2 instance type on an EBS-backed instance |
| **Replacement** | A **new resource is created**, references are updated to point at it, then the old one is deleted | DynamoDB table's key schema, S3 bucket's name, EC2 instance's AMI |

The change set shows this as `"Replacement": "True" | "False" | "Conditional"`. **Replacement is where data loss lives**: a replaced table is a new, empty table. Read every change set for `Replacement: True` on anything stateful.

Execution then works like a build system. CloudFormation turns `Ref`/`GetAtt`/`DependsOn` into a dependency graph, creates independent resources **in parallel**, and does work in dependency order rather than template order. After all creates and updates succeed, it enters `UPDATE_COMPLETE_CLEANUP_IN_PROGRESS` and deletes the resources that were replaced or removed. That ordering (create new first, delete old last) is what makes rollback possible.

### Rollback: the clean undo

If any resource fails during create or update, CloudFormation **rolls back**: it restores the previous template's configuration and deletes anything it created during the failed attempt. This is the Era 2 "half-finished script" problem solved at the platform level.

You can tune rollback:
- **Rollback triggers** let CloudFormation watch up to five CloudWatch alarms during the update and for a monitoring period afterward (up to three hours). If an alarm fires, say, your error rate spikes because the new function version is broken, CloudFormation rolls back even though every resource technically deployed.
- **Disable rollback** (`--disable-rollback`, or `cdk deploy --no-rollback`) keeps the successfully provisioned resources after a failure, which speeds up iteration in development. Don't do this in production.

### Protecting what matters

| Mechanism | Protects against | Where |
|---|---|---|
| **`DeletionPolicy`** (`Delete`, `Retain`, `RetainExceptOnCreate`, `Snapshot`) | Losing a resource's data when it's removed from the template or the stack is deleted | Per resource |
| **`UpdateReplacePolicy`** (`Delete`, `Retain`, `Snapshot`) | Losing the *old* resource when an update replaces it | Per resource |
| **Termination protection** | Someone deleting the whole stack | Per stack |
| **Stack policy** | Updates to specific resources, e.g. "nobody may replace `UploadsTable`" | Per stack (JSON policy) |
| **Resource-level protection** | Deletion through any path, including the console | Per service, e.g. DynamoDB `DeletionProtectionEnabled`, RDS deletion protection |

`Snapshot` is supported only by resources that can snapshot (RDS instances and clusters, EBS volumes, ElastiCache, Redshift, and a few others). CDK exposes the first two as a single setting, `removalPolicy`, which you'll use in the lab.

> **Q&A — DeletionPolicy or UpdateReplacePolicy?**
>
> They cover two different ways a resource can disappear. `DeletionPolicy` applies when the resource is **removed**: you deleted it from the template, or you deleted the whole stack. `UpdateReplacePolicy` applies when an update **replaces** it: CloudFormation creates the new resource and would normally delete the old one. A table with `DeletionPolicy: Retain` but the default `UpdateReplacePolicy: Delete` survives `delete-stack`, but is destroyed if someone changes its key schema. For anything holding data, set both. CDK's `removalPolicy` sets both at once, which is one reason to prefer it.

### Drift: when reality and the template disagree

**Drift** means the real resources no longer match the stack's last deployed template, because someone changed them outside CloudFormation (usually in the console, sometimes with a script). **Drift detection** checks each supported resource's properties against the template and reports the stack as `DRIFTED` or `IN_SYNC`, and each resource as `IN_SYNC`, `MODIFIED` (with expected vs. actual values), `DELETED` or `NOT_CHECKED`:

```bash
aws cloudformation detect-stack-drift --stack-name crumb-data
aws cloudformation describe-stack-resource-drifts --stack-name crumb-data \
  --stack-resource-drift-status-filters MODIFIED DELETED
```

What drift detection does and doesn't do:
- It compares the **deployed template** with **reality**, not your local, undeployed edits.
- It checks properties the template **explicitly sets** (plus some defaults); a setting you never declared can't drift from anything.
- Not every resource type supports it; unsupported ones show `NOT_CHECKED`.
- It **does not fix** anything, and a later deploy **does not revert drift** on resources the deploy doesn't touch. CloudFormation applies only the change set. To resolve drift, either put the setting in the template and deploy, or undo the manual change.
- It doesn't run by itself. To detect drift continuously, enable the AWS Config managed rule **`cloudformation-stack-drift-detection-check`**, which evaluates stacks periodically and can notify you through EventBridge and SNS when a stack becomes non-compliant.

### Outputs and exports: sharing values between stacks

A stack's **Outputs** are named values displayed after deployment, typically the things a human or another system needs: a bucket name, an API URL, a load balancer DNS name. An output can also be **exported** under a name that must be unique within the account and region. Another stack in the same account and region can then read it with `!ImportValue`.

Exports create a **hard link** between stacks. Once any stack imports an export:
- the exporting stack **cannot delete or change** that export's value; CloudFormation rejects the update;
- the exporting stack can't be deleted until every importer stops importing.

That's a safety feature (nobody can pull a table out from under the service using it), but it also makes refactoring awkward, as you'll see in Step 8 of the lab. Exports also only work **within one account and region**. To share values across accounts or regions, use SSM Parameter Store parameters or pass them through your deployment pipeline.

### Nested stacks, StackSets, custom resources and import

Four more tools you'll meet as templates grow:

- **Nested stacks.** A resource of type `AWS::CloudFormation::Stack` whose `TemplateURL` points to another template in S3. The parent passes parameters in and reads the child's outputs with `!GetAtt Child.Outputs.Name`. Nested stacks are deployed **as part of the parent**: one change set, one rollback, one lifecycle. They're mainly a way around the 500-resource limit and a way to reuse template fragments. CDK has `NestedStack` for the same purpose.
- **StackSets.** Deploy *one* template as **stack instances** into **many accounts and regions** with a single operation, e.g. "an audit role and a CloudTrail trail in every account of the organization." With *service-managed* permissions (via AWS Organizations) StackSets can deploy automatically into new accounts as they're added to an organizational unit. You control rollout speed with maximum concurrent accounts and failure tolerance settings.
- **Custom resources.** A resource of type `Custom::Whatever` backed by a Lambda function (or SNS topic) that CloudFormation calls on create, update and delete. They let a template do anything an API call can, like emptying a bucket before deletion. CDK uses them under the hood for features CloudFormation lacks.
- **Resource import.** An `IMPORT` change set adopts existing resources (made by hand or by another stack) into a stack without recreating them. `cdk import` wraps it. This is how you bring Era 1 ClickOps resources under management.

> **Q&A — Nested stacks or cross-stack references?**
>
> Use **nested stacks** when the pieces should always be deployed together, as one unit, by one owner; they're a way to split a big template into files. Use **separate stacks with cross-stack references** (exports/imports, or CDK props) when the pieces have **different lifecycles or owners**, like a database stack that changes twice a year and a service stack deployed daily. A failure in a nested stack rolls back the whole parent; a failure in a separate stack affects only that stack.

> **Q&A — StackSets or CDK Stages for multiple environments?**
>
> Both deploy the same infrastructure many times, but for different reasons. A **CDK Stage** (or simply deploying the same template with different parameters) is for **environments that differ**: dev, staging and prod get the same shape with different sizes, alarms and protections, promoted one after another through a pipeline. **StackSets** are for **identical baseline infrastructure everywhere**: the same security role, Config rules or logging setup in 200 accounts and five regions, managed centrally. Platform and security teams use StackSets; application teams usually use pipelines with stages.

### Working with CloudFormation directly

The `aws cloudformation` CLI is lower-level than any wrapper tool, but it can do everything: `validate-template`, `deploy`, `create-change-set`/`describe-change-set`/`execute-change-set`, `describe-stack-events`, `detect-stack-drift`, `delete-stack`, and `package` (which uploads local files such as Lambda code to S3 and rewrites the template to point at them). Two validation tools are worth installing even if you only use CDK: **cfn-lint** (catches invalid properties and common mistakes in templates) and **CloudFormation Guard** (`cfn-guard`, policy-as-code rules such as "every bucket must be encrypted").

Most teams no longer write large templates by hand. Raw YAML is verbose, has no loops beyond limited `Fn::ForEach` support, and gives poor feedback until deploy time. That's why CDK exists.

---

## AWS CDK: CloudFormation written in a real language

**AWS CDK (Cloud Development Kit)** lets you describe your infrastructure in TypeScript, Python, Java, C# or Go, with loops, functions, classes and editor autocomplete, instead of writing long template files by hand. If you remember one thing about CDK, make it this:

> **CDK is a code generator.** Your CDK program runs wherever you run the `cdk` command (your laptop, a virtual machine in the cloud, or a build server in a CI/CD pipeline), and its only job is to produce CloudFormation **templates**. CloudFormation then reads those templates and does the actual creating, updating and deleting, *inside AWS*. CDK itself never creates anything.

```
  Your CDK code    ──cdk synth──►   CloudFormation template   ──cdk deploy──►   CloudFormation   ──►   S3, Lambda,
  (TypeScript, on                   (a JSON file in                             (an AWS service        DynamoDB…
   your machine)                     cdk.out/)                                    that does the work)
```

So CDK work happens in two phases, at different times and in different places:

| | **Synthesize** (`cdk synth`) | **Deploy** (`cdk deploy`) |
|---|---|---|
| Where it runs | Wherever you run `cdk` (laptop, VM or CI server) | Inside AWS (CloudFormation) |
| What it does | Runs your code, writes the template | Reads the template, creates or changes real resources |
| Touches your AWS account? | Barely (reads only) | Yes |
| Typical errors | Code bugs, type errors | "Access denied", "name already taken", limits |
| Analogy | Compiling Java into bytecode | The JVM running that bytecode |

Everything you just learned about CloudFormation (change sets, replacement, rollback, drift, exports) still applies, because CDK deploys *through* it. CDK's contribution is the layer above: abstractions with good defaults, real programming constructs, and type checking.

Common trap: expecting deploy-time values, like a real bucket name, to exist during synth (see Step 5).

## Hands-on lab: build Crumb & Co.'s upload tracker with CDK

### What we'll build

Crumb & Co.'s cake-photo feature, done properly this time. Whenever a customer uploads a photo to a storage bucket, a function records the file's name, size and upload time in a database table, so the bakers can see every request.

```
 customer uploads ──►  S3 bucket  ──event──►  Lambda function  ──writes──►  DynamoDB table
 a cake photo          (storage)              (runs your Python)            (file name, size, time)
```

Three AWS services, in one sentence each:
- **S3 (Simple Storage Service)** stores files ("objects") in containers called **buckets** (see [the storage post](03-storage-s3-ebs-efs.md)).
- **Lambda** runs a piece of your code when something happens. You don't manage a server (see [the serverless post](07-serverless-and-microservices.md)).
- **DynamoDB** is a fast database that stores items by key, like a giant dictionary (covered in depth in [post 10](10-nosql-dynamodb.md)).

It's small enough to understand completely, and it touches every core CDK idea: resources, permissions, passing values to running code, events, multiple stacks, and cleanup. We'll call the project `upload-tracker`.

### What you need

| Item | Version / detail | Why |
|---|---|---|
| AWS account | A personal or sandbox account, not your company's production one | Everything gets created here |
| AWS CLI | v2, configured with credentials (`aws configure` or `aws configure sso`) | Gives CDK your credentials and a default region |
| Node.js | An LTS release (20 or later) | The `cdk` command is a Node.js program, even if you write CDK in Python |
| A code editor | VS Code works well | TypeScript autocomplete catches most mistakes as you type |
| Basic TypeScript | Classes, imports, objects, interfaces | CDK code in this post is TypeScript |
| Basic Python | Functions, dictionaries | The Lambda function is written in Python |

> 💸 **Cost:** this whole lab fits within AWS's free tier for a new account, *if you clean up at the end* (Step 10). Region: `us-east-1`.

---

### Step 1: Install the CDK command-line tool

The CDK CLI (command-line interface) is the `cdk` command you'll type in a terminal. It runs your code, shows differences, and talks to CloudFormation for you.

```bash
npm install -g aws-cdk
cdk --version
```

A CDK project contains **two separate programs**, and keeping them apart in your head prevents a lot of confusion:

| | CDK code | Lambda function code |
|---|---|---|
| Language | TypeScript (here) | Python (here); any Lambda language works |
| Runs where | Wherever you run `cdk` | Inside AWS |
| Runs when | When you synthesize or deploy | Every time the function is triggered |
| Job | *Describe* the infrastructure | *Be* the application |

They never run at the same time. CDK only *defines* the Lambda function; it doesn't care what language the code inside it uses. And `cdk` runs anywhere with Node.js and AWS credentials: your laptop, a cloud VM you SSH into, or a build server. While learning, your laptop is easiest. In companies, production deploys come from a **CI/CD pipeline** (an automated system like GitHub Actions or AWS CodePipeline that tests and deploys every merged change), so no individual needs deploy permissions for production. Step 2 shows why that matters.

> **Q&A — Why does CDK need Node.js if I want to write Python, and why is TypeScript the default?**
>
> CDK itself is written in TypeScript. The versions for Python, Java, C# and Go are generated from that TypeScript by a tool called **jsii**: when you write CDK in Python, your code talks to a Node.js process running the real TypeScript library. So Node.js is always required. TypeScript is the default because it's the original: new features, docs and examples show up there first, and its type checker catches mistakes like a misspelled property name in your editor, where Python would only fail when you run `cdk synth`.

---

### Step 2: Bootstrap your account (once per account and region)

```bash
cdk bootstrap aws://123456789012/us-east-1     # your 12-digit account ID and your region
```

**What "bootstrap" means.** The word comes from the phrase *"pull yourself up by your bootstraps"*: getting started with nothing to lean on. Computers "boot" the same way. A tiny program runs first, and its only job is to load the bigger system.

CDK has a chicken-and-egg problem. To deploy anything, it needs a few things to already exist in your account:
- a **storage bucket** to upload your files to (like your Lambda code), because CloudFormation can only read files from S3, not from the machine where you run `cdk`;
- some **IAM roles** to deploy with. (A **role** is a set of permissions that a person or service can temporarily take on; see [the IAM post](02-iam.md).)

But buckets and roles are exactly the kind of thing you'd normally create *with* CDK. `cdk bootstrap` breaks the loop by creating them **once per account + region pair** (that's why the command takes `aws://ACCOUNT/REGION`), as a starter stack named **`CDKToolkit`**. Every later deploy uses it. If you deploy to a second region, bootstrap that region too.

Open **CloudFormation → Stacks → CDKToolkit → Resources** in the console and you'll see roughly:

| Resource | Purpose |
|---|---|
| Staging bucket `cdk-hnb659fds-assets-ACCOUNT-REGION` | Holds files CDK uploads for you (zipped Lambda code, large templates) |
| Container repository `cdk-hnb659fds-container-assets-…` | Holds Docker images, if your app uses them |
| File- and image-publishing roles | Used to upload files and images |
| Lookup role | Read-only; lets CDK look up existing things in your account |
| Deploy role | What `cdk deploy` uses to talk to CloudFormation |
| CloudFormation execution role | What **CloudFormation itself** uses to create your resources. **Has full admin permissions by default.** |

> **Q&A — What is `hnb659fds` in all those names?**
>
> It's a **qualifier**, a namespace label so that several bootstrap setups can coexist in one account. Suppose two teams share an account, and security policy lets Team A's deployments create only storage and functions while Team B may also change networking. One `CDKToolkit` stack has one set of roles with one set of permissions, so it can't serve both. Each team bootstraps with its own label:
>
> ```bash
> cdk bootstrap --qualifier teama --toolkit-stack-name CDKToolkit-TeamA \
>   --cloudformation-execution-policies arn:aws:iam::123456789012:policy/TeamAPolicy
> cdk bootstrap --qualifier teamb --toolkit-stack-name CDKToolkit-TeamB \
>   --cloudformation-execution-policies arn:aws:iam::123456789012:policy/TeamBPolicy
> ```
>
> and points its project at it in `cdk.json`: `{ "context": { "@aws-cdk/core:bootstrapQualifier": "teama" } }`. `hnb659fds` is just the default, a fixed meaningless string chosen not to clash with names you'd pick. Most people never change it.

**Why "full admin by default" matters.** When you run `cdk deploy`, *your own* permissions aren't what create the resources:

```
you ──use──► deploy role ──hand off to──► CloudFormation execution role (admin) ──creates──► resources
```

So **anyone who is allowed to deploy can create anything at all**, with admin power. Picture an intern whose account isn't allowed to create new users. They can still deploy a CDK app that contains this:

```ts
const user = new iam.User(this, 'Backdoor');
user.addManagedPolicy(iam.ManagedPolicy.fromAwsManagedPolicyName('AdministratorAccess'));
```

CloudFormation, running as admin, creates the user, and the intern now has an admin account. **Being allowed to deploy effectively means being admin.** In real companies:
- only an automated CI/CD pipeline (not individual people) is allowed to use the deploy role in production;
- bootstrap uses a narrower policy (`--cloudformation-execution-policies`);
- IAM **permission boundaries** cap what any role CloudFormation creates can do (see [the IAM post](02-iam.md)).

For your personal sandbox account, the default is fine.

---

### Step 3: Create a project

```bash
mkdir upload-tracker && cd upload-tracker
cdk init app --language typescript
```

This generates a ready-to-run project (and installs `aws-cdk-lib`, the single library that contains every AWS construct, plus `constructs`, the base library). Three files matter:

| File | Role |
|---|---|
| `bin/upload-tracker.ts` | The **entry point**, like `main()`. Creates the **App** and adds **stacks** to it. |
| `lib/upload-tracker-stack.ts` | A **stack**: a class where you declare AWS resources. |
| `cdk.json` | Tells the `cdk` command how to run your app, plus settings (like the qualifier above). |

Three words to learn now:
- **App**: your whole CDK program. One per project.
- **Stack**: a group of resources that is **deployed, updated and deleted together, as one unit**. Each CDK stack becomes exactly one CloudFormation stack.
- **Construct**: one building block inside a stack, representing one or more AWS resources (a bucket, a function, or a whole pre-wired pattern).

They nest: **App → Stacks → Constructs**. In fact the App and the stacks are constructs too, so the whole program is one tree. We'll come back to that tree in Step 4.

> **Q&A — One big stack or many small ones?**
>
> Group things that **change together and live together**, the same way you'd split a program into modules instead of writing everything in `main()`. Imagine Crumb & Co. a few years from now, grown into a full online store with several teams:
>
> | Stack | Contains | Owned by | Changes |
> |---|---|---|---|
> | `NetworkStack` | VPC, subnets, gateways | Platform team | A few times a year |
> | `DatabaseStack` | Orders database, product catalog table | Data team | Rarely, and carefully |
> | `OrdersServiceStack` | Order-processing functions and queues | Orders team | Several times a day |
> | `FrontendStack` | Website files and CDN | Web team | Daily |
> | `MonitoringStack` | Dashboards and alarms | On-call / SRE | As needed |
>
> A deploy succeeds or fails **as a unit**, so one giant stack means a typo in a dashboard blocks an urgent fix to order processing, and every deploy puts the database at risk. Separate stacks let a team redeploy its piece many times a day while everything else stays online, and keep you under the 500-resource limit. Don't go to the other extreme either: resources that reference each other in both directions must share a stack (Step 8).

Companies also deploy the **same set of stacks several times**, once per environment (dev, staging, production), usually each in its own AWS account. CDK groups stacks into a **Stage** for this:

```ts
class StoreStage extends cdk.Stage {
  constructor(scope: Construct, id: string, props?: cdk.StageProps) {
    super(scope, id, props);
    const network = new NetworkStack(this, 'Network');
    const db = new DatabaseStack(this, 'Database', { terminationProtection: true });  // blocks accidental deletion
    new OrdersServiceStack(this, 'Orders', { vpc: network.vpc, table: db.ordersTable });
    new FrontendStack(this, 'Frontend');
    new MonitoringStack(this, 'Monitoring');
  }
}
const app = new cdk.App();
new StoreStage(app, 'Dev',  { env: { account: '111111111111', region: 'us-east-1' } });
new StoreStage(app, 'Prod', { env: { account: '222222222222', region: 'us-east-1' } });
```

The same code produces identical dev and production setups. That's the Monday request from Era 1 ("give me a test copy") solved in one line, with no forgotten timeout settings. This repeatability is one of the biggest reasons companies adopt IaC.

---

### Step 4: Declare your first resource, a bucket

Replace the contents of `lib/upload-tracker-stack.ts`:

```ts
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';
import { Construct } from 'constructs';

export class UploadTrackerStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const uploads = new s3.Bucket(this, 'Uploads', {
      versioned: true,
    });
  }
}
```

Every construct is created the same way, with three arguments: **`(scope, id, props)`**.

```ts
new s3.Bucket(this, 'Uploads', { versioned: true });
//            ^^^^  ^^^^^^^^^  ^^^^^^^^^^^^^^^^^^
//            scope    id            props
```

| Argument | Meaning |
|---|---|
| `scope` | The **parent** in the tree. Almost always `this`, meaning "put me inside this stack." |
| `id` | A name for this building block, unique among its siblings. **Not** the real bucket name or ARN; CDK uses it to *generate* those. |
| `props` | The settings, the same options you'd fill in on the console's "Create bucket" form. You *can* set `bucketName` here, but usually shouldn't (see "Common mistakes"). |

The object you get back (`uploads`) represents the bucket. You can read properties from it (`uploads.bucketName`, `uploads.bucketArn`) and call helper methods on it (`uploads.grantRead(...)`, `uploads.addLifecycleRule(...)`).

#### Construct levels: L1, L2, L3

In the docs you'll see both `s3.Bucket` and `s3.CfnBucket`. CDK has three **levels** of constructs. Think of them as **raw ingredients → a prepared dish → a full meal**.

**Level 1 (L1): `Cfn*` classes**, a one-to-one copy of the raw CloudFormation resource, generated automatically from the CloudFormation specification. No defaults, no shortcuts:

```ts
new s3.CfnBucket(this, 'RawBucket', {
  bucketEncryption: {
    serverSideEncryptionConfiguration: [{ serverSideEncryptionByDefault: { sseAlgorithm: 'AES256' } }],
  },
  publicAccessBlockConfiguration: {
    blockPublicAcls: true, blockPublicPolicy: true, ignorePublicAcls: true, restrictPublicBuckets: true,
  },
  versioningConfiguration: { status: 'Enabled' },
});
// Want a function to read this bucket? Write the permission policy by hand.
```

**Level 2 (L2): the regular classes** (`s3.Bucket`, `lambda.Function`). Written by the CDK team on top of L1, with **secure defaults**, friendlier options and **helper methods**. Use these about 90% of the time:

```ts
const bucket = new s3.Bucket(this, 'Bucket', {
  encryption: s3.BucketEncryption.S3_MANAGED,
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  versioned: true,
  enforceSSL: true,          // one flag adds a policy that rejects non-HTTPS requests
});
bucket.grantRead(someFunction);   // writes the correct permission policy for you
```

**Level 3 (L3): "patterns"**, one construct that builds a whole common architecture:

```ts
new ecs_patterns.ApplicationLoadBalancedFargateService(this, 'Web', {
  taskImageOptions: { image: ecs.ContainerImage.fromRegistry('nginx') },
  publicLoadBalancer: true,
});
// ~5 lines → a container service, load balancer, network, security groups, roles, logs…
```

| | L1 (`Cfn*`) | L2 | L3 (patterns) |
|---|---|---|---|
| Creates | Exactly 1 resource | 1 main resource (+ helpers) | Many resources |
| Defaults | None | Secure and sensible | Opinionated |
| Effort | High | Low | Lowest |
| Use when | L2 doesn't support a feature yet | Almost always | Your use case matches the pattern |

> **Q&A — The L2 construct doesn't expose a setting I need. Do I have to rewrite it as L1?**
>
> No. Every L2 contains an L1 inside it, and you can reach in to change just that one setting. This is the **escape hatch**:
>
> ```ts
> const cfnBucket = bucket.node.defaultChild as s3.CfnBucket;
> cfnBucket.analyticsConfigurations = [{ id: 'all', storageClassAnalysis: {} }];
> // or, for a property CDK doesn't model at all:
> cfnBucket.addPropertyOverride('SomeNewProperty.Enabled', true);
> ```
>
> Because L1 classes are regenerated from the CloudFormation spec, they support new CloudFormation properties soon after release, even when the L2 hasn't caught up.

#### How it works: the construct tree

Because every construct has a parent (`scope`), your program forms a tree. For our app after Step 6 it will look like this:

```
App
└── UploadTrackerStack                  ← Stack: becomes 1 CloudFormation stack
    ├── Uploads                         ← s3.Bucket (L2)
    │   ├── Resource                    ← the L1 CfnBucket inside it
    │   └── Notifications               ← added automatically when we wire up events
    ├── UploadsTable                    ← dynamodb.TableV2 (L2)
    │   └── Resource
    └── RecordUpload                    ← lambda.Function (L2)
        ├── ServiceRole                 ← an IAM role CDK creates for you
        │   └── DefaultPolicy           ← where permissions get added
        └── Resource                    ← the L1 CfnFunction
```

CDK creates plenty of things you never wrote, like the function's role and its policy. That's part of what L2 constructs do for you, and it's also why it's worth looking at what CDK generates.

---

### Step 5: Synthesize and look at the template

```bash
cdk synth
```

This runs your code and writes the template to `cdk.out/UploadTrackerStack.template.json`. (`cdk deploy` synthesizes automatically; running `synth` yourself is for inspecting the output.) Open it. Your three lines of TypeScript became something like:

```json
"Uploads1A2B3C4D": {
  "Type": "AWS::S3::Bucket",
  "Properties": { "VersioningConfiguration": { "Status": "Enabled" } },
  "UpdateReplacePolicy": "Retain",
  "DeletionPolicy": "Retain"
}
```

There's the `DeletionPolicy` and `UpdateReplacePolicy` from the CloudFormation section: CDK's default **removal policy** for a bucket is `RETAIN`. Think of `cdk.out` as compiled bytecode: you rarely edit it, but reading it is how you learn what your code really does.

#### Tokens: values that don't exist yet

Add `console.log(uploads.bucketName)` and synth again. It prints `${Token[TOKEN.180]}`. That's not a bug. Your code runs during *synthesis*, and **the bucket doesn't exist yet**, so it has no name to give you. CDK hands you a **token**: a placeholder that means "the real value will go here later." Here's one value's whole journey:

1. **In your code (synth, on your machine):** `uploads.bucketName` → `${Token[TOKEN.180]}`
2. **In the template:** CDK swaps the token for a CloudFormation intrinsic, `{ "Ref": "Uploads1A2B3C4D" }`: "once you've created the resource called `Uploads1A2B3C4D`, put its name here." (`uploads.bucketArn` becomes `{ "Fn::GetAtt": ["Uploads1A2B3C4D", "Arn"] }`.)
3. **During deploy (in AWS):** CloudFormation creates the bucket, gets back its real name, say `uploadtrackerstack-uploads1a2b3c4d-9xk2m7q1`, and fills it in.
4. **When your function runs:** the function reads that real name (we'll set this up in Step 6).

Think of a token as a spreadsheet formula like `=A1`. You can copy the formula into other cells and it stays correct, but you can't see the number until the sheet is calculated (deployed). What follows:
- ✅ You **can** pass tokens anywhere CDK expects a value: settings, permissions, environment variables, even inside strings like `` `${bucket.bucketArn}/*` ``.
- ❌ You **can't** use them in your own logic. `if (uploads.bucketName.startsWith('prod'))` compares against the placeholder text and will never be true.
- 👀 To see the real value after deploying, add an **output**, which `cdk deploy` prints:
  ```ts
  new cdk.CfnOutput(this, 'BucketName', { value: uploads.bucketName });
  ```

> **Q&A — Construct id, logical ID or physical name: which is which?**
>
> One resource has three names:
>
> | Name | Example | Created by | Used for |
> |---|---|---|---|
> | Construct id | `Uploads` | You | Your code |
> | Logical ID | `Uploads1A2B3C4D` | CDK, during synth | Identifying the resource *inside the template* |
> | Physical name | `uploadtrackerstack-uploads1a2b3c4d-9xk2m7q1` | CloudFormation, during deploy | The real name in AWS |
>
> The **logical ID** is the construct's path in the tree plus a short **hash** of that path. The hash isn't random: the same path always gives the same hash, on every machine. That stability is how CloudFormation recognizes "same bucket as last time" and *updates* it instead of creating a new one (the hash also prevents clashes: `A/BC` and `AB/C` flatten to the same text but hash differently). The **physical name** *does* get a random suffix from CloudFormation, for three reasons: bucket names are unique across all of AWS; replacement creates the new resource *before* deleting the old one, so the two need different names; and you can deploy `Dev` and `Prod` copies into one account without clashes. The stack stores the logical → physical mapping; you can see it in the console's **Resources** tab.

> ⚠️ **Never rename a construct `id` (or move a construct to a different parent) after deploying.** Changing `'Uploads'` to `'UserUploads'` changes the logical ID. CloudFormation sees "old bucket gone, new bucket appeared" and **creates a brand-new, empty bucket**, then removes the old one from the stack (retaining or deleting it according to its policy). Your app suddenly points at an empty bucket. `cdk diff` (Step 9) shows this before it happens.

---

### Step 6: Add the table and the function, then deploy

Now the real app. First the function code. Create `lambda/index.py`:

```python
import os
import urllib.parse
import boto3

table = boto3.resource('dynamodb').Table(os.environ['TABLE_NAME'])

def handler(event, context):
    for record in event['Records']:
        obj = record['s3']['object']
        table.put_item(Item={
            'fileKey': urllib.parse.unquote_plus(obj['key']),   # S3 URL-encodes key names
            'sizeBytes': obj.get('size', 0),
            'uploadedAt': record['eventTime'],
        })
```

Then update the stack:

```ts
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as s3n from 'aws-cdk-lib/aws-s3-notifications';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import { Construct } from 'constructs';

export class UploadTrackerStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const uploads = new s3.Bucket(this, 'Uploads', {
      versioned: true,
      removalPolicy: cdk.RemovalPolicy.DESTROY,   // see Step 10
      autoDeleteObjects: true,
    });

    const table = new dynamodb.TableV2(this, 'UploadsTable', {
      partitionKey: { name: 'fileKey', type: dynamodb.AttributeType.STRING },
      removalPolicy: cdk.RemovalPolicy.DESTROY,
    });

    const recordUpload = new lambda.Function(this, 'RecordUpload', {
      runtime: lambda.Runtime.PYTHON_3_12,
      handler: 'index.handler',                    // file index.py, function handler
      code: lambda.Code.fromAsset('lambda'),       // CDK zips this folder and uploads it
      timeout: cdk.Duration.seconds(30),
      environment: { TABLE_NAME: table.tableName },
    });

    table.grantWriteData(recordUpload);
    uploads.addEventNotification(s3.EventType.OBJECT_CREATED, new s3n.LambdaDestination(recordUpload));

    new cdk.CfnOutput(this, 'BucketName', { value: uploads.bucketName });
    new cdk.CfnOutput(this, 'TableName', { value: table.tableName });
  }
}
```

Deploy it:

```bash
cdk deploy
```

CDK shows the IAM and security-group changes it's about to make and asks you to confirm. Then it prints progress and, at the end, your outputs:

```
Outputs:
UploadTrackerStack.BucketName = uploadtrackerstack-uploads1a2b3c4d-9xk2m7q1
UploadTrackerStack.TableName  = UploadTrackerStack-UploadsTable7F3A9B2C-1QW2E3R4T5Y6
```

#### How the Python code learns the table's name

The table's name is only decided during deploy, so how does the function know it? Through an **environment variable**, a named value that a program reads from its surroundings (same idea as `PATH` on Linux). Follow the token from Step 5:

```
TypeScript   environment: { TABLE_NAME: table.tableName }     ← a token
   ↓ synth
Template     "TABLE_NAME": { "Ref": "UploadsTable7F3A9B2C" }   ← an intrinsic
   ↓ deploy
Lambda       TABLE_NAME = UploadTrackerStack-UploadsTable…    ← real value, saved in the function's settings
   ↓ every run
Python       os.environ['TABLE_NAME']
```

Environment variables are the **bridge between the two programs** from Step 1: the standard way to pass anything CDK knows (names, URLs, settings) to running code without hard-coding it. Pass the **name** when code needs a name. Don't pass an ARN and then `split(':::')` it in the function; that's brittle and pointless when `bucket.bucketName` exists.

> **Q&A — `fromAsset`, `fromBucket` or `fromInline`: how does CDK get my function code?**
>
> `lambda.Code` has several sources:
>
> | Method | What happens | Use when |
> |---|---|---|
> | `Code.fromAsset('lambda')` | CDK zips the local folder at synth, uploads it to the bootstrap bucket at deploy, and points the function at it. A content hash means unchanged code isn't re-uploaded. | Almost always |
> | `Code.fromBucket(bucket, 'key.zip')` | Uses a zip that already exists in S3, e.g. built by a separate pipeline | Code is built and versioned elsewhere |
> | `Code.fromInline('...')` | Embeds source directly in the template (size-limited) | Tiny glue functions |
> | `Code.fromAssetImage('dir')` / `DockerImageCode` | Builds a container image and pushes it to the bootstrap ECR repository | Large dependencies, container-based functions (see [containers](06-containers.md)) |
>
> To point `fromBucket` at a bucket that CDK didn't create, *reference* it with a static method: `s3.Bucket.fromBucketName(this, 'CodeBucket', 'my-existing-bucket')`. That returns an object you can use like a bucket, but it creates nothing and `cdk destroy` never deletes it. For Python dependencies, the separate `@aws-cdk/aws-lambda-python-alpha` package's `PythonFunction` installs `requirements.txt` for you during bundling.

> **Q&A — `grantWriteData` or `addToRolePolicy`?**
>
> If you forget `table.grantWriteData(recordUpload)`, the deploy succeeds but every upload fails with `AccessDeniedException ... not authorized to perform: dynamodb:PutItem`. Every Lambda function runs as an IAM role, and the role CDK creates (`ServiceRole` in the tree) starts with permission only to write logs; **in AWS, everything is denied unless something allows it**. There are two ways to add permissions:
>
> ```ts
> table.grantWriteData(fn);                       // preferred: least privilege, computed for you
>
> fn.addToRolePolicy(new iam.PolicyStatement({    // manual: for anything without a grant method
>   actions: ['dynamodb:PutItem'],
>   resources: [table.tableArn],
> }));
> ```
>
> `grant*` methods know the right action list (`PutItem`, `UpdateItem`, `DeleteItem`, `BatchWriteItem`…), the right ARNs (including index ARNs, and KMS key permissions if the table is encrypted with a customer key), and scope it to **this table only**: the principle of **least privilege**. Use `addToRolePolicy` only when no grant exists, and then list specific actions. Tutorials that write `actions: ['s3:*']` work, but let the function delete objects, rewrite the bucket policy or delete the bucket.

> **Q&A — Who may the function call, and who may call the function?**
>
> Two directions of permission, two kinds of policy (see [the IAM post](02-iam.md)):
> - **What the function may do** is an **identity-based** policy on the function's role. `grantWriteData` added one.
> - **Who may invoke the function** is a **resource-based** policy on the function itself. `LambdaDestination` added one saying "S3, on behalf of this bucket, may invoke this function", plus a small custom resource that configures the bucket's notification (that's how CDK breaks the circular reference from the CloudFormation section).
>
> S3 policies add a further twist: actions on the bucket (`s3:ListBucket`) use the bucket ARN `arn:aws:s3:::my-bucket`, while actions on objects (`s3:GetObject`, `s3:PutObject`) need `arn:aws:s3:::my-bucket/*`. A policy listing only the first denies all file reads and writes. The `grant*` methods include both. (The empty region and account in `:::` are because bucket names are global.) Mixing up these directions and ARN forms causes a large share of "access denied" puzzles on AWS.

#### How it works: what `cdk deploy` actually does

1. **Synthesize**: runs your code and writes the templates and an **asset manifest**.
2. **Publish assets**: zips `lambda/` and uploads it to the bootstrap staging bucket from Step 2 (skipped if the hash hasn't changed).
3. **Create a change set**: CloudFormation compares the new template with what's deployed and decides *add*, *modify* or *remove* for each resource, and for each modification, *update in place* or *replace*.
4. **Execute**: CloudFormation orders the work from the references (the function refers to the table, so the table comes first) and builds independent things in parallel.
5. **Roll back on failure**: if anything fails, the stack returns to its previous state. No more half-finished setups like the failed script in Era 2.

---

### Step 7: Try it

```bash
aws s3 cp cake.jpg s3://<BucketName from the outputs>/     # any photo works

aws dynamodb scan --table-name <TableName from the outputs>
```

You should see an item with `fileKey: cake.jpg`, its size and a timestamp: the bakers' first cake request. If not, check the function's logs:

```bash
aws logs tail /aws/lambda/<function name> --follow
```

(You'll find the function's physical name in the console under **CloudFormation → UploadTrackerStack → Resources**.)

Resist the urge to fix things by editing the function's settings in the console. That makes reality disagree with the template (**drift**, Step 9). Change the code and run `cdk deploy` again. For fast iteration in a dev account, `cdk watch` redeploys every time you save a file (and uses "hotswap" to update Lambda code directly, deliberately skipping CloudFormation, which is why it's for development only).

---

### Step 8: Split into two stacks

The feature is a hit, and the owner wants more: resize photos, email the bakers, tag rush orders. The processing logic will now change every week. The table of cake requests is the bakery's real business data and should rarely be touched. Two different lifecycles belong in two stacks, so let's move the table into its own.

`lib/data-stack.ts`:

```ts
export class DataStack extends cdk.Stack {
  public readonly table: dynamodb.TableV2;           // expose it so other stacks can use it

  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    this.table = new dynamodb.TableV2(this, 'UploadsTable', {
      partitionKey: { name: 'fileKey', type: dynamodb.AttributeType.STRING },
      removalPolicy: cdk.RemovalPolicy.DESTROY,
    });
  }
}
```

`lib/ingest-stack.ts`:

```ts
export interface IngestStackProps extends cdk.StackProps {
  table: dynamodb.ITableV2;                           // receive the table, not a string
}

export class IngestStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props: IngestStackProps) {
    super(scope, id, props);
    const uploads = new s3.Bucket(this, 'Uploads', {
      versioned: true,
      removalPolicy: cdk.RemovalPolicy.DESTROY,
      autoDeleteObjects: true,
    });
    const recordUpload = new lambda.Function(this, 'RecordUpload', {
      runtime: lambda.Runtime.PYTHON_3_12,
      handler: 'index.handler',
      code: lambda.Code.fromAsset('lambda'),
      timeout: cdk.Duration.seconds(30),
      environment: { TABLE_NAME: props.table.tableName },
    });
    props.table.grantWriteData(recordUpload);
    uploads.addEventNotification(s3.EventType.OBJECT_CREATED, new s3n.LambdaDestination(recordUpload));
  }
}
```

`bin/upload-tracker.ts`:

```ts
const app = new cdk.App();
const data = new DataStack(app, 'Data');
new IngestStack(app, 'Ingest', { table: data.table });
```

The app no longer defines `UploadTrackerStack`, but removing a stack from your code **doesn't delete it from AWS**: CDK only deploys what's in the app. So destroy the old stack first, then deploy the new pair (`cdk list` shows the stack names):

```bash
cdk destroy UploadTrackerStack
cdk deploy --all
```

Passing a value from one stack to another is the ordinary programming problem of passing a value from one object to another: the source stack exposes a public member, and the target stack receives it through its props interface (you could equally use a constructor parameter or a setter). What's special is what CDK does behind the scenes. Two stacks can't share memory, since they're deployed separately, so when a token crosses a stack boundary CDK generates:
1. an **export** in `Data` (a `CfnOutput` with an auto-generated export name like `Data:ExportsOutputRefUploadsTable…`);
2. an **`Fn::ImportValue`** of that export in `Ingest`;
3. a **stack dependency**, so `cdk deploy --all` always deploys `Data` first.

> **Q&A — Pass objects through props, or use `CfnOutput` exports and `Fn.importValue`?**
>
> You can wire stacks together by hand:
>
> ```ts
> // In DataStack
> new cdk.CfnOutput(this, 'TableNameExport', { value: this.table.tableName, exportName: 'CrumbUploadsTableName' });
> // In IngestStack
> const tableName = cdk.Fn.importValue('CrumbUploadsTableName');   // a token
> ```
>
> Within one CDK app, **prefer props**. CDK generates the same export/import for you, picks collision-free names, records the deploy order, and TypeScript checks you passed a table, not some random string. Passing the **object** rather than a name string also matters: with an `ITableV2`, the receiving stack can call `grantWriteData` and read `tableName`; with a bare string, you'd hand-write IAM policies with hand-built ARNs. Note the prop type is the **interface** `ITableV2`: a table you create and one you merely look up (`TableV2.fromTableName(...)`) both fit it. Use explicit `exportName`/`Fn.importValue` only to share values with stacks **outside** this CDK app (another team's app, a hand-written template). Either way, it's the same hard link described in the CloudFormation section, with the same refactoring pain; and for sharing across accounts or regions, use SSM parameters instead, because exports don't cross those boundaries.

**Why the bucket and function stay together.** If the bucket lived in `Data` and the function in `Ingest`, the bucket's notification would need the function (to call it) and the function's invoke permission would need the bucket (who may call it). Each stack would need the other deployed first, and CDK refuses with a "cyclic reference" error. **Keep tightly coupled resources in the same stack**; split along one-way dependencies only.

> **Q&A — I removed a cross-stack reference and now `cdk deploy` fails: "Export … cannot be deleted as it is in use". What happened?**
>
> This is the **"deadly embrace"**. When `Ingest` stops using the table, CDK removes the export from `Data`. But `Data` deploys *first*, while `Ingest` still imports the export, and CloudFormation refuses to delete an export that's in use. The fix takes two deploys:
> 1. Keep the export alive on purpose: in `DataStack` add `this.exportValue(this.table.tableName)` and deploy (`Data` keeps exporting, `Ingest` stops importing).
> 2. Remove that line and deploy again.

**Does the table keep its data when it moves?** No. Each stack tracks only its own resources, so to CloudFormation the table in `Data` is brand new and empty, even though the code is identical. Fine for a lab; for real data you'd migrate it, or remove it from the old stack with `RETAIN` and adopt it into the new one with resource import (`cdk import`). This is why stack boundaries are worth deciding early.

---

### Step 9: Change things safely

#### Before every deploy: `cdk diff`

```bash
cdk diff
```

`cdk diff` compares **your local code** with **the deployed template** and lists every resource that would be added, modified or removed, plus IAM and security-group changes. Watch for anything marked **replace** (`[-]` old, `[+]` new, or "requires replacement"): a table's partition key, a bucket's name, a server's image, or a renamed construct id. For anything that holds data, replacement means data loss. **Make `cdk diff` a habit before every deploy that touches data**, and in CI post the diff on every pull request.

#### Drift: the third version

Remember the busy weekend in Era 2, when someone raised the function's timeout in the console and nobody noticed? With a stack, drift detection reports the function as `MODIFIED`: *expected 30 seconds, actual 60*. There are really **three versions** of your setup, and each tool compares a different pair:

```
 (1) Your local CDK code        ← what you're editing
          │   cdk diff            compares (1) with (2)
          ▼
 (2) Deployed template          ← what CloudFormation last deployed
          │   drift detection     compares (2) with (3)
          ▼
 (3) Real resources in AWS      ← what actually exists
```

Run drift detection from the console (**CloudFormation → your stack → Stack actions → Detect drift**) or with `aws cloudformation detect-stack-drift --stack-name Ingest`.

> **Q&A — `cdk diff`, change set or drift detection: which one answers my question?**
>
> | Question | Tool | Compares |
> |---|---|---|
> | "What will my next deploy do?" | `cdk diff` (CDK) or a **change set** (CloudFormation) | Local code / new template vs. deployed template |
> | "Did someone change things by hand?" | **Drift detection** | Deployed template vs. real resources |
>
> `cdk diff` is computed locally by CDK and is a quick preview; a change set is computed by CloudFormation itself and is authoritative about replacement. Neither sees console edits, and drift detection doesn't see your undeployed code. And a deploy **won't undo** a teammate's console edit unless your change set happens to touch that resource: to fix drift, put the setting in code and deploy, or revert it by hand. Manual edits can also leave stacks stuck in `UPDATE_ROLLBACK_FAILED` (see the CloudFormation section), which is the strongest argument for "change the code, not the console."

---

### Step 10: Clean up

```bash
cdk destroy --all
```

CloudFormation deletes stacks in reverse dependency order (`Ingest` first, then `Data`). Each resource then follows its **removal policy**:

| CDK `RemovalPolicy` | What happens to the resource | CDK default for |
|---|---|---|
| `RETAIN` | Left in AWS. CloudFormation just stops managing it. | Things that hold data: S3 buckets, DynamoDB tables, log groups, and more |
| `DESTROY` | Deleted | Most other resources |
| `SNAPSHOT` | Backed up, then deleted | Databases and volumes that support snapshots |
| `RETAIN_ON_UPDATE_OR_DELETE` | Retained on both replacement and deletion | When you want the strongest protection |

That's why we set `removalPolicy: DESTROY` on the bucket and table (add `import { RemovalPolicy } from 'aws-cdk-lib'` if you prefer writing `RemovalPolicy.DESTROY`). Without it, they'd survive `cdk destroy` and keep costing (a little) money. The `RETAIN` default exists so you never lose production data by accident; in production, keep it.

Compare this with Era 2, when the test copy was cleaned up from memory and a forgotten server stayed on the bill for months. Here the stack knows everything it created. What can still be left behind:

- **Non-empty buckets.** S3 refuses to delete a bucket that still contains objects, leaving the stack in `DELETE_FAILED`. That's why we set `autoDeleteObjects: true`: CDK adds a custom resource (a Lambda function CloudFormation calls during deletion) that empties the bucket first.
- **Lambda log groups.** The Lambda service creates `/aws/lambda/<name>` the first time your function runs; CloudFormation never created it, so it doesn't delete it. Delete it by hand (`aws logs delete-log-group --log-group-name ...`), or create the log group in CDK (`logGroup: new logs.LogGroup(...)` on the function) so the stack owns it.
- **Anything `RETAIN`ed, and anything merely referenced** (`fromBucketName` and friends). CDK never deletes what it didn't create.
- **The `CDKToolkit` bootstrap stack.** Keep it if you'll use CDK again; it costs close to nothing. To remove it, empty its staging bucket and delete the stack in the CloudFormation console.

---

## A bigger example: a load-balanced website

To see how much CDK does for you, here's a classic setup from the open [aws-devops-zero-to-hero](https://github.com/iam-veeramalla/aws-devops-zero-to-hero) repository (Day 24): a VPC with two public subnets in two **availability zones**, one web server in each, and a **load balancer** spreading visitors across them (networking from [post 04](04-networking-vpc.md), servers from [post 05](05-compute-ec2.md)). That repository builds it with Terraform in about 17 hand-written resources and 130 lines. In CDK:

```ts
// Network: rarely changes
export class NetworkStack extends cdk.Stack {
  public readonly vpc: ec2.Vpc;
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    this.vpc = new ec2.Vpc(this, 'Vpc', {
      ipAddresses: ec2.IpAddresses.cidr('10.0.0.0/16'),
      maxAzs: 2,
      natGateways: 0,  // the default would add NAT gateways, roughly $30+/month each
      subnetConfiguration: [{ name: 'Public', subnetType: ec2.SubnetType.PUBLIC, cidrMask: 24 }],
    });
  }
}

// Web tier: changes often
export interface WebStackProps extends cdk.StackProps { vpc: ec2.IVpc; }

export class WebStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props: WebStackProps) {
    super(scope, id, props);
    const { vpc } = props;

    const albSg = new ec2.SecurityGroup(this, 'AlbSg', { vpc });
    albSg.addIngressRule(ec2.Peer.anyIpv4(), ec2.Port.tcp(80), 'HTTP from the internet');

    const webSg = new ec2.SecurityGroup(this, 'WebSg', { vpc });
    webSg.addIngressRule(albSg, ec2.Port.tcp(80), 'HTTP from the load balancer only');

    const makeServer = (id: string, subnet: ec2.ISubnet, script: string) =>
      new ec2.Instance(this, id, {
        vpc,
        vpcSubnets: { subnets: [subnet] },
        securityGroup: webSg,
        instanceType: ec2.InstanceType.of(ec2.InstanceClass.T3, ec2.InstanceSize.MICRO),
        machineImage: ec2.MachineImage.latestAmazonLinux2023(),
        userData: ec2.UserData.custom(fs.readFileSync(script, 'utf8')),
      });
    const web1 = makeServer('WebServer1', vpc.publicSubnets[0], 'userdata.sh');
    const web2 = makeServer('WebServer2', vpc.publicSubnets[1], 'userdata1.sh');

    const alb = new elbv2.ApplicationLoadBalancer(this, 'Alb', { vpc, internetFacing: true, securityGroup: albSg });
    alb.addListener('Http', { port: 80 }).addTargets('Web', {
      port: 80,
      targets: [new targets.InstanceTarget(web1), new targets.InstanceTarget(web2)],
      healthCheck: { path: '/' },
    });

    new cdk.CfnOutput(this, 'LoadBalancerDns', { value: alb.loadBalancerDnsName });
  }
}
```

And the construct tree it produces. Most of it you never wrote:

```
App
├── Network
│   └── Vpc                           ← you wrote one construct…
│       ├── Resource                  (the VPC)
│       ├── PublicSubnet1             ← …and CDK generated the rest
│       │   ├── Subnet                (zone a)
│       │   ├── RouteTable
│       │   ├── RouteTableAssociation
│       │   └── DefaultRoute          (internet traffic → gateway)
│       ├── PublicSubnet2             (same, zone b)
│       ├── IGW                       (internet gateway)
│       └── VPCGW                     (attaches the gateway to the VPC)
└── Web
    ├── AlbSg, WebSg                  (firewall rules)
    ├── WebServer1
    │   ├── InstanceRole              (IAM role, auto-created)
    │   ├── InstanceProfile
    │   └── Resource                  (the server)
    ├── WebServer2                    (same)
    ├── Alb
    │   ├── Resource                  (the load balancer)
    │   └── Http                      (listener on port 80)
    │       └── WebGroup              (target group + both servers)
    └── LoadBalancerDns               (output)
```

Takeaways:
- **One L2 construct can mean a dozen real resources.** That's leverage, and it's also why you should read what CDK generates. The default VPC would have quietly added NAT gateways that cost money.
- **Security comes almost free.** Only the load balancer is open to the internet; the servers accept traffic only from the load balancer's security group. (The original demo opened web and SSH ports on the servers to everyone.)
- **`vpc` crosses from `Network` to `Web`** exactly like our table did in Step 8.

---

## Terraform on AWS

**Terraform** (by HashiCorp, now part of IBM) is the most widely used IaC tool that isn't tied to one cloud. The same tool and language manage AWS, Azure, Google Cloud, Kubernetes, GitHub, Datadog, Cloudflare and hundreds of other platforms. Many companies run Terraform even when they're AWS-only, because their platform team standardized on it. If you join a company with existing infrastructure, the odds are good you'll meet Terraform before CDK.

The architecture differs from CDK in one fundamental way:

```
 CDK:        your code ──synth──► template ──► CloudFormation (AWS service) ──► AWS APIs
                                               └── stores state, rolls back, detects drift

 Terraform:  .tf files ──► terraform (a program on your machine or CI) ──► AWS APIs directly
                           └── reads/writes a STATE FILE that you must store somewhere
```

There's no Terraform service inside AWS. The `terraform` binary, running wherever you run it, reads your configuration, calls AWS's APIs itself (the same APIs boto3 calls), and records what it created in a **state file**. That gives Terraform reach (any API that has a provider) and speed, but it makes *you* responsible for things CloudFormation does for you: storing state durably, preventing two people from applying at once, and recovering from partial failures.

### HCL: the language

Terraform configurations are written in **HCL** (HashiCorp Configuration Language) in files ending in `.tf`. HCL is declarative, like a CloudFormation template, but far terser, and it has expressions, functions and loops. All `.tf` files in a directory are merged into one configuration (called a **root module**); file names like `main.tf` and `variables.tf` are pure convention.

HCL is built from **blocks**, which have a type, zero or more labels, and a body of **arguments**:

```hcl
resource "aws_s3_bucket" "uploads" {     # block type, resource type, local name
  bucket_prefix = "crumb-uploads-"       # argument = expression
  force_destroy = true

  tags = {                               # a map
    Team = "bakery"
  }
}
```

The main block types:

| Block | Purpose | Referenced as |
|---|---|---|
| `terraform { }` | Settings: required Terraform version, required providers, backend | n/a |
| `provider "aws" { }` | Configures a provider (region, default tags, credentials) | n/a |
| `resource "TYPE" "NAME" { }` | Something Terraform **creates and manages** | `TYPE.NAME.attribute`, e.g. `aws_s3_bucket.uploads.arn` |
| `data "TYPE" "NAME" { }` | A **data source**: something Terraform only **reads** (an existing VPC, the current account ID, an IAM policy document) | `data.TYPE.NAME.attribute` |
| `variable "NAME" { }` | An input | `var.NAME` |
| `locals { }` | Named intermediate values | `local.NAME` |
| `output "NAME" { }` | A value to print and expose to callers | n/a |
| `module "NAME" { }` | An instance of a reusable module | `module.NAME.output` |

A resource's **address** (`aws_s3_bucket.uploads`) plays the role of CloudFormation's logical ID: it's how Terraform matches configuration to state, and renaming it means "destroy the old one and create a new one" unless you say otherwise (see `moved` blocks below). A data source is the Terraform equivalent of CDK's `Bucket.fromBucketName`: a reference to something not managed here.

References between blocks (`role = aws_iam_role.recorder.arn`) build the **dependency graph**, exactly like `!Ref`/`!GetAtt` in CloudFormation. Terraform walks the graph and makes independent API calls in parallel (10 at a time by default). When a dependency is invisible to Terraform, such as a bucket notification that only works after a Lambda permission exists, you add `depends_on`.

Expressions include string interpolation (`"${local.name}-uploads"`), conditionals (`var.env == "prod" ? 30 : 7`), built-in functions (`jsonencode`, `merge`, `cidrsubnet`, `file`), and two ways to create many copies of a resource: **`count`** (a number, instances addressed by index) and **`for_each`** (a map or set, instances addressed by key). Prefer `for_each`: removing an item from the middle of a `count` list shifts every later index and makes Terraform replace them.

### Providers

A **provider** is a plugin that teaches Terraform about one platform's resource types and how to call its API. The AWS provider (`hashicorp/aws`) defines `aws_s3_bucket`, `aws_lambda_function` and well over a thousand other resource and data source types. Providers are downloaded from the **Terraform Registry** by `terraform init` and pinned with version constraints:

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"      # any 6.x, never 7.0
    }
  }
}

provider "aws" {
  region = "us-east-1"
  default_tags {               # added to every taggable resource this provider creates
    tags = { Project = "upload-tracker", ManagedBy = "terraform" }
  }
}
```

`terraform init` records the exact versions and checksums it chose in **`.terraform.lock.hcl`**. Commit that file, so everyone and every CI run uses the same provider build. The AWS provider finds credentials the same way the AWS CLI and boto3 do (environment variables, `~/.aws` profiles and SSO sessions, or an instance/task role), so no secrets belong in `.tf` files.

You can configure the same provider more than once with an `alias`, e.g. a second `provider "aws" { alias = "eu", region = "eu-west-1" }` for resources in another region, or one that assumes a role in another account. That's how one configuration spans regions and accounts.

Because the provider is just a plugin, the same workflow manages other clouds. Swap `hashicorp/aws` for `hashicorp/google` and `aws_s3_bucket` for `google_storage_bucket`, and you're managing Google Cloud; [post 20](20-gcp-and-multi-cloud.md) does exactly that. What *doesn't* transfer is the resources themselves: Terraform is multi-cloud as a *tool*, not as an abstraction. An `aws_lambda_function` doesn't become a Cloud Run service by changing a setting.

### State: Terraform's memory

The **state** is a JSON document mapping every resource address in your configuration to the real object's ID and its last known attributes:

```
aws_s3_bucket.uploads          → id = "crumb-dev-uploads-20261118093012345600000001"
aws_lambda_function.record     → id = "crumb-dev-record-upload", arn = ..., timeout = 30, ...
```

State is the Terraform equivalent of a CloudFormation stack's resource list, and it's the single most important thing to get right with Terraform:

- **Without state, Terraform can't tell "create" from "already exists".** Lose the state file and the next `apply` tries to create everything again (and fails on name clashes, or worse, succeeds and duplicates).
- **State contains secrets in plain text.** Database passwords, generated keys and any sensitive attribute end up in it, even if marked `sensitive` (that only hides them from CLI output). Treat the state file like a credential.
- **Only one writer at a time.** Two engineers running `apply` against the same state concurrently can corrupt it or create duplicate resources.

By default state is a local file, `terraform.tfstate`, next to your code. That's fine for a solo experiment and wrong for anything else: it lives on one laptop, can't be shared, and is easily committed to git by mistake (add `*.tfstate*` and `.terraform/` to `.gitignore`). Teams use a **remote backend**. On AWS the standard choice is the **S3 backend**:

```hcl
terraform {
  backend "s3" {
    bucket       = "crumb-tfstate-123456789012"
    key          = "upload-tracker/dev/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true     # S3-native locking: writes a .tflock object with a conditional write
  }
}
```

The state bucket should have **versioning** (so a corrupted or deleted state can be restored), **encryption**, **Block Public Access**, and a bucket policy that restricts access to the pipeline and a few administrators. **Locking** ensures only one `plan`/`apply` holds the state at a time: Terraform 1.10 introduced S3-native locking (`use_lockfile`), which uses S3 conditional writes to create a lock object next to the state. Older configurations use a DynamoDB table for locks (`dynamodb_table = "..."`); that option still works but is deprecated in favor of `use_lockfile`. If a run crashes while holding the lock, `terraform force-unlock LOCK_ID` releases it, only after confirming nobody else is running.

Two practical notes. The backend block can't use variables (it's read before anything else is evaluated), so teams leave values out and pass them at init time with `terraform init -backend-config=backend.hcl` (called **partial configuration**). And the state bucket has its own chicken-and-egg problem, just like CDK's bootstrap: it must exist before Terraform can use it, so it's usually created once by hand, by a separate tiny Terraform configuration with local state, or by CloudFormation.

Alternatives to the S3 backend include **HCP Terraform** (HashiCorp's hosted service, which stores state and can also run plans and applies remotely) and other backends for other clouds. **Never edit state by hand.** Use the commands built for it: `terraform state list`, `state show`, `state mv`, `state rm`, and `terraform import` or `import` blocks.

> **Q&A — Terraform state or a CloudFormation stack: what's actually different?**
>
> Both are "the tool's memory of what it manages". The differences are about who looks after that memory:
>
> | | CloudFormation stack | Terraform state |
> |---|---|---|
> | Stored by | AWS, inside the CloudFormation service | You: a file in S3, HCP Terraform, or locally |
> | Concurrency control | Built in: one operation per stack at a time | Your backend's locking (`use_lockfile`) |
> | Can be lost or corrupted | Not by you | Yes, if the file is deleted or overwritten; use bucket versioning |
> | Contains secrets? | Parameter values with `NoEcho` are masked | Yes, in plain text; restrict and encrypt |
> | Scope | One stack, one account and region | Whatever one configuration manages: many regions, accounts, even clouds |
> | Who calls AWS APIs | CloudFormation, with its own role | The `terraform` process, with your (or the pipeline's) credentials |
>
> The last row has a security consequence. In CDK, deploy permission flows through the bootstrap roles; in Terraform, whoever runs `apply` needs IAM permissions for every resource in the configuration, which is why production applies run from a pipeline using a dedicated role.

### The workflow: init, plan, apply

```bash
terraform init        # download providers and modules, configure the backend
terraform fmt         # format files (style)
terraform validate    # check syntax and internal consistency, without calling AWS
terraform plan        # refresh state from AWS, diff against config, show what would change
terraform apply       # do it (shows the plan again and asks for "yes")
terraform destroy     # delete everything in the state
```

`plan` is the equivalent of `cdk diff` and a change set combined. It reads every managed resource's current attributes from AWS (the **refresh**), compares them with your configuration, and prints the actions with symbols:

```
  + create
  ~ update in-place
-/+ destroy and then create replacement
  - destroy
 <= read (data sources)

  # aws_dynamodb_table.uploads must be replaced
-/+ resource "aws_dynamodb_table" "uploads" {
      ~ hash_key = "fileKey" -> "photoId" # forces replacement
```

`# forces replacement` is Terraform's version of `Replacement: True`; read it the same way. In CI, run `terraform plan -out=tfplan`, have a human review the saved plan, and then `terraform apply tfplan`, which applies *exactly* that reviewed plan (and refuses if the state has changed since).

What happens when `apply` fails halfway is the biggest behavioral difference from CloudFormation: **Terraform doesn't roll back**. Resources that were created successfully stay created and are recorded in state; the failed one isn't. You fix the configuration and run `apply` again, and Terraform converges from wherever it is. That's safe, because state records what exists (unlike Era 2's scripts), but your infrastructure can sit in a half-updated state until someone re-applies.

Drift handling differs too. Because every `plan` refreshes from AWS, **Terraform notices drift on every run**, and the next `apply` **reverts** managed attributes back to the configuration. CloudFormation, recall, leaves untouched resources alone. To look at drift without changing anything, run `terraform plan -refresh-only`; to accept reality into state (for example, after confirming a manual change was intended and adding it to the code), `terraform apply -refresh-only`.

### Variables, outputs and locals

**Input variables** parameterize a configuration:

```hcl
variable "env" {
  type        = string
  description = "Deployment environment"
  default     = "dev"
  validation {
    condition     = contains(["dev", "staging", "prod"], var.env)
    error_message = "env must be dev, staging or prod."
  }
}
```

Values come from (lowest to highest precedence) defaults, `TF_VAR_env` environment variables, `terraform.tfvars` / `*.auto.tfvars` files, `-var-file=prod.tfvars`, and `-var env=prod` on the command line. Mark secrets `sensitive = true` so they're hidden in output, and better still, don't pass secrets through Terraform at all: store them in Secrets Manager and let the application read them at runtime (see [post 18](18-security-in-depth.md)).

**Locals** name computed values so you don't repeat expressions: `locals { name = "crumb-${var.env}" }`. **Outputs** print values after `apply` (`terraform output table_name`) and are how a module returns values to its caller, the Terraform equivalent of `CfnOutput`.

### Modules: reuse

A **module** is a directory of `.tf` files with variables as its inputs and outputs as its return values: Terraform's equivalent of a CDK construct. Every configuration is already the root module; you call others with a `module` block:

```hcl
module "upload_tracker" {
  source = "./modules/upload-tracker"   # local path, git URL, or registry address
  env    = "prod"
}

module "logs_bucket" {
  source  = "terraform-aws-modules/s3-bucket/aws"   # community module from the public registry
  version = "~> 4.0"
  bucket_prefix = "crumb-logs-"
}

output "uploads_bucket" { value = module.upload_tracker.bucket_name }
```

Modules are how platform teams encode their standards ("every bucket is encrypted, versioned and tagged"), much like CDK L2/L3 constructs. Pin versions of external modules, and read them before using them: a popular module can create many resources you didn't expect, just like an L3 construct.

### Workspaces and environments

A **workspace** is a named, separate state for the same configuration:

```bash
terraform workspace new staging      # with the S3 backend, state goes to env:/staging/<key>
terraform workspace select staging
terraform apply                      # manages a separate copy
```

Inside the code, `terraform.workspace` returns the current name, so `local.name = "crumb-${terraform.workspace}"` yields distinct resource names per workspace.

> **Q&A — Workspaces, or separate directories per environment?**
>
> Workspaces share **one configuration, one backend and one set of credentials**; only the state differs. That's great for short-lived copies (a feature-branch environment, a load-test copy) and risky for dev vs. production: it's easy to run `apply` in the wrong workspace, and nothing stops dev and prod from drifting into using the same account. Most teams give each long-lived environment its **own root directory (or its own backend config and variable file) and its own AWS account**, all calling the same shared modules: `envs/dev/main.tf` and `envs/prod/main.tf` both contain `module "upload_tracker" { source = "../../modules/upload-tracker" ... }`. That mirrors CDK's Stage-per-account pattern from Step 3.

### Lifecycle, import and refactoring

A few features map directly onto lessons from the CDK lab:

- **`lifecycle { prevent_destroy = true }`** makes any plan that would destroy the resource fail. Use it on stateful resources, the counterpart of `RemovalPolicy.RETAIN` plus termination protection.
- **`lifecycle { create_before_destroy = true }`** reverses Terraform's default replacement order (destroy first, then create) so there's no gap. CloudFormation always creates first.
- **`lifecycle { ignore_changes = [tags] }`** tells Terraform to stop reverting drift on specific attributes that something else legitimately manages.
- **`moved { from = aws_s3_bucket.uploads  to = aws_s3_bucket.photos }`** tells Terraform a resource was renamed or moved into a module, so it updates the state instead of replacing the resource. This is the fix for the "renamed construct id" trap, and CDK has no equally simple equivalent.
- **`import { to = aws_s3_bucket.legacy  id = "crumb-old-photos" }`** (or the older `terraform import` command) adopts an existing resource into state, like a CloudFormation `IMPORT` change set. `terraform plan -generate-config-out=generated.tf` can even write the matching configuration for you.
- **`removed { from = aws_s3_bucket.legacy  lifecycle { destroy = false } }`** stops managing a resource without deleting it.

### Licensing: Terraform and OpenTofu

In 2023 HashiCorp relicensed Terraform from the open-source MPL 2.0 to the Business Source License, which restricts offering it as part of a competing commercial product. The community forked the last MPL version as **OpenTofu**, now a Linux Foundation project. OpenTofu's `tofu` command is a drop-in replacement for the configurations in this post (same HCL, same providers, same S3 backend), and has since added features of its own, such as client-side state encryption. For an engineer writing infrastructure, the skills are the same; the choice is an organizational one.

---

## Hands-on lab: the same upload tracker in Terraform

Now build exactly what the CDK lab built (bucket → Lambda → DynamoDB table), in Terraform, with state in S3. Seeing the same app in both tools is the fastest way to understand what each one does for you.

> 💸 **Cost:** free-tier friendly. The state bucket holds a few kilobytes (fractions of a cent per month). Clean up at the end (step 8). Region: `us-east-1`.

**1. Install Terraform** (1.10 or newer, for S3-native locking). On macOS: `brew tap hashicorp/tap && brew install hashicorp/tap/terraform`; other platforms are covered in [HashiCorp's install guide](https://developer.hashicorp.com/terraform/install). Check with `terraform version`. Make sure `aws sts get-caller-identity` works, since Terraform uses the same credentials.

**2. Create the state bucket** (the one-time chicken-and-egg step, the equivalent of `cdk bootstrap`):

```bash
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
STATE_BUCKET=crumb-tfstate-$ACCOUNT
aws s3api create-bucket --bucket $STATE_BUCKET --region us-east-1
aws s3api put-bucket-versioning --bucket $STATE_BUCKET --versioning-configuration Status=Enabled
aws s3api put-public-access-block --bucket $STATE_BUCKET --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

(New buckets are encrypted with SSE-S3 by default.)

**3. Create the project.** Make a directory `upload-tracker-tf/`, copy `lambda/index.py` from the CDK lab into `upload-tracker-tf/lambda/`, and add a `.gitignore` containing `.terraform/`, `*.tfstate*`, `build/` and `*.tfplan`.

`backend.hcl` (partial backend configuration; replace the account ID):

```hcl
bucket       = "crumb-tfstate-123456789012"
key          = "upload-tracker/dev/terraform.tfstate"
region       = "us-east-1"
encrypt      = true
use_lockfile = true
```

`versions.tf`:

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws     = { source = "hashicorp/aws", version = "~> 6.0" }
    archive = { source = "hashicorp/archive", version = "~> 2.4" }
  }
  backend "s3" {}   # values come from backend.hcl at init time
}

provider "aws" {
  region = var.region
  default_tags {
    tags = { Project = "upload-tracker", Env = var.env, ManagedBy = "terraform" }
  }
}
```

`variables.tf`:

```hcl
variable "region" {
  type    = string
  default = "us-east-1"
}

variable "env" {
  type    = string
  default = "dev"
}

locals {
  name = "crumb-${var.env}"
}
```

**4. Describe the resources.** `main.tf`:

```hcl
# --- Storage -------------------------------------------------------------
resource "aws_s3_bucket" "uploads" {
  bucket_prefix = "${local.name}-uploads-"   # Terraform appends a unique suffix
  force_destroy = true                        # lab only: lets destroy delete a non-empty bucket
}

resource "aws_s3_bucket_versioning" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_dynamodb_table" "uploads" {
  name         = "${local.name}-uploads"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "fileKey"

  attribute {
    name = "fileKey"
    type = "S"
  }
  # In production: deletion_protection_enabled = true, and lifecycle { prevent_destroy = true }
}

# --- Function and its permissions ----------------------------------------
data "aws_iam_policy_document" "lambda_assume" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["lambda.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "record_upload" {
  name_prefix        = "${local.name}-record-"
  assume_role_policy = data.aws_iam_policy_document.lambda_assume.json
}

resource "aws_iam_role_policy_attachment" "logs" {
  role       = aws_iam_role.record_upload.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

data "aws_iam_policy_document" "write_table" {
  statement {
    actions   = ["dynamodb:PutItem"]
    resources = [aws_dynamodb_table.uploads.arn]
  }
}

resource "aws_iam_role_policy" "write_table" {
  role   = aws_iam_role.record_upload.id
  policy = data.aws_iam_policy_document.write_table.json
}

data "archive_file" "record_upload" {
  type        = "zip"
  source_dir  = "${path.module}/lambda"
  output_path = "${path.module}/build/record_upload.zip"
}

resource "aws_cloudwatch_log_group" "record_upload" {
  name              = "/aws/lambda/${local.name}-record-upload"
  retention_in_days = 7          # owned by Terraform, so destroy removes it
}

resource "aws_lambda_function" "record_upload" {
  function_name    = "${local.name}-record-upload"
  role             = aws_iam_role.record_upload.arn
  runtime          = "python3.12"
  handler          = "index.handler"
  filename         = data.archive_file.record_upload.output_path
  source_code_hash = data.archive_file.record_upload.output_base64sha256   # redeploy when code changes
  timeout          = 30

  environment {
    variables = {
      TABLE_NAME = aws_dynamodb_table.uploads.name
    }
  }

  depends_on = [aws_cloudwatch_log_group.record_upload, aws_iam_role_policy_attachment.logs]
}

# --- Wiring: S3 may invoke the function; the bucket notifies it -----------
resource "aws_lambda_permission" "allow_s3" {
  statement_id  = "AllowS3Invoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.record_upload.function_name
  principal     = "s3.amazonaws.com"
  source_arn    = aws_s3_bucket.uploads.arn
}

resource "aws_s3_bucket_notification" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  lambda_function {
    lambda_function_arn = aws_lambda_function.record_upload.arn
    events              = ["s3:ObjectCreated:*"]
  }
  depends_on = [aws_lambda_permission.allow_s3]   # S3 validates the permission when saving the config
}
```

`outputs.tf`:

```hcl
output "bucket_name"   { value = aws_s3_bucket.uploads.bucket }
output "table_name"    { value = aws_dynamodb_table.uploads.name }
output "function_name" { value = aws_lambda_function.record_upload.function_name }
```

Compare this with the CDK version. Everything CDK generated silently is explicit here: the role and its trust policy, the log permission, the least-privilege table policy (`grantWriteData`), the resource-based invoke permission and the notification (`LambdaDestination`), the code zip and upload (`Code.fromAsset`). No custom resource is needed for the notification, because Terraform calls S3's `PutBucketNotificationConfiguration` API directly and orders it after the permission with `depends_on`. You write more lines, but there's less magic to discover.

**5. Initialize, plan and apply:**

```bash
cd upload-tracker-tf
terraform init -backend-config=backend.hcl
terraform fmt && terraform validate
terraform plan -out=tfplan
```

The plan should end with `Plan: 10 to add, 0 to change, 0 to destroy.` Read it: every resource is `+ create`, and attributes known only after creation show `(known after apply)`, the same idea as a CDK token. Then:

```bash
terraform apply tfplan
terraform output
```

Look in the state bucket: there's now an object at `upload-tracker/dev/terraform.tfstate`. `terraform state list` shows the ten addresses it manages.

**6. Try it,** exactly as in the CDK lab:

```bash
aws s3 cp cake.jpg s3://$(terraform output -raw bucket_name)/
aws dynamodb scan --table-name $(terraform output -raw table_name)
aws logs tail /aws/lambda/$(terraform output -raw function_name)
```

**7. See drift handling.** Change the function's timeout in the console to 60 seconds, then run:

```bash
terraform plan -refresh-only    # reports: timeout changed outside of Terraform, 30 -> 60
terraform plan                  # proposes: ~ timeout = 60 -> 30  (apply would revert it)
```

This is the behavioral difference from CloudFormation in action: Terraform detects drift on every plan and corrects it on the next apply. Run `terraform apply` to put it back to 30.

**8. Clean up:**

```bash
terraform destroy                    # type "yes"; removes all ten resources
aws s3 rm s3://$STATE_BUCKET --recursive
aws s3api delete-objects --bucket $STATE_BUCKET --delete "$(aws s3api list-object-versions \
  --bucket $STATE_BUCKET --query '{Objects: [Versions, DeleteMarkers][][].{Key: Key, VersionId: VersionId}}' --output json)"
aws s3api delete-bucket --bucket $STATE_BUCKET
```

The state bucket is versioned, so its old state versions and delete markers must be removed before the bucket can be deleted. (If you'll keep using Terraform, keep the state bucket instead.) Because Terraform created the Lambda log group itself, nothing is left behind in CloudWatch.

---

## CloudFormation vs CDK vs Terraform vs Pulumi

| | CloudFormation | AWS CDK | Terraform / OpenTofu | Pulumi |
|---|---|---|---|---|
| You write | YAML / JSON | TypeScript, Python, Java, C#, Go | HCL | TypeScript, Python, Go, C#, Java, YAML |
| Who calls cloud APIs | CloudFormation service | CloudFormation service | `terraform` process via providers | Pulumi engine via providers |
| Where state lives | AWS (the stack) | AWS (the stack) | You: S3 backend, HCP Terraform, local | Pulumi Cloud by default, or self-managed (S3, local…) |
| Concurrency/locking | Built in | Built in | Backend locking (`use_lockfile`) | Built in (Pulumi Cloud) or backend-specific |
| Preview | Change set | `cdk diff` | `terraform plan` | `pulumi preview` |
| Apply | Create/update stack | `cdk deploy` | `terraform apply` | `pulumi up` |
| Failure mid-deploy | **Automatic rollback** | **Automatic rollback** | No rollback; fix and re-apply | No rollback; fix and re-run |
| Drift | Detect drift (no auto-fix) | Via CloudFormation | Every `plan` refreshes; `apply` reverts | `pulumi refresh` |
| Abstraction / reuse | Nested stacks, modules, macros | L1/L2/L3 constructs, any library | Modules + registry | Components, any library |
| Clouds | AWS (plus registry extensions) | AWS | Any platform with a provider | Any platform with a provider |
| New AWS features | Usually at launch, some lag | L1 at once (generated); L2 later | Provider updates, often fast | Via AWS Native (Cloud Control) or bridged Terraform provider |
| Hard limits to know | 500 resources/stack, template size | Same as CloudFormation | Large states get slow; split them | Similar to Terraform |
| Cost | Free (pay for resources; small charges for third-party resource types) | Free | CLI free; HCP Terraform paid tiers | CLI free; Pulumi Cloud paid tiers |

Two related tools you'll hear about: **AWS SAM** is a CloudFormation transform plus a CLI focused on serverless apps (shorthand like `AWS::Serverless::Function`, local invoke and testing). And **CDK for Terraform (CDKTF)** let you write Terraform in CDK-style languages; HashiCorp deprecated it in 2025, so don't start new projects on it.

> **Q&A — CDK or Terraform?**
>
> Both are excellent; the deciding factors are organizational more than technical.
>
> **Choose CDK when** you're AWS-only, your team is mostly application developers who'd rather write TypeScript or Python than a config language, you want CloudFormation's managed state and automatic rollback, and you value high-level constructs (`grant*`, L3 patterns) that encode AWS best practices.
>
> **Choose Terraform (or OpenTofu) when** you manage more than AWS (other clouds, plus SaaS like Datadog, GitHub, Cloudflare, PagerDuty), your company already has Terraform modules, pipelines and expertise, or your infrastructure team prefers a declarative config language where the plan is exactly what will happen, with no program that can behave differently between runs.
>
> **Choose raw CloudFormation when** templates are small, you need AWS-native distribution (StackSets across an organization, Service Catalog products, "Launch stack" buttons), or you want zero tooling beyond the AWS CLI. **Choose Pulumi when** you want multi-cloud *and* general-purpose languages.
>
> Don't choose by line count: CDK is shorter because L2 constructs hide resources, Terraform is longer because it hides nothing. Whichever you choose, the habits are the same: read the diff, protect stateful resources, never edit managed resources by hand.

---

## Production practice

What separates a team that "uses IaC" from one that operates safely with it:

**Deploy from pipelines, not laptops.** Every change goes through a pull request; CI runs synth/validate, tests and linters, and posts `cdk diff` or `terraform plan` output for review; merging deploys to dev, then staging, then production. The pipeline authenticates with short-lived credentials, e.g. GitHub Actions assuming an IAM role through OIDC federation, with no long-lived access keys (see [the IAM post](02-iam.md)). CDK Pipelines (`aws-cdk-lib/pipelines`) builds such a pipeline in CDK itself.

**One AWS account per environment.** Dev, staging and prod in separate accounts (managed with AWS Organizations) means a mistake in dev can't touch prod data, and permissions can be much tighter in prod. CDK Stages and Terraform per-environment directories both map naturally onto this.

**Protect stateful resources in layers.** Retain/`prevent_destroy` in code, termination protection on stacks, service-level deletion protection (DynamoDB, RDS), backups or point-in-time recovery, and a human reading every plan that says *replace*.

**Policy as code.** Automatically reject unsafe infrastructure before it deploys: **cdk-nag** (rule packs such as AWS Solutions checks, run at synth time), **cfn-lint** and **cfn-guard** for templates, **Checkov**, **tflint** or **Trivy** for Terraform, and **CloudFormation Hooks** to enforce rules server-side for every stack in an account.

**Test infrastructure code.** CDK's `assertions` module lets you unit-test synthesized templates:

```ts
import { Template, Match } from 'aws-cdk-lib/assertions';

const template = Template.fromStack(new DataStack(new cdk.App(), 'Test'));
template.hasResource('AWS::DynamoDB::GlobalTable', { DeletionPolicy: 'Retain' });   // TableV2 synthesizes to GlobalTable
// (this test would fail on the lab's DataStack, which sets DESTROY: exactly what it's for in production)
```

Snapshot tests (compare the whole template to a stored copy) catch unintended changes. Terraform has `terraform test` with `.tftest.hcl` files, which can run plans or real applies against a test account.

**Keep secrets out.** Never put secrets in templates, CDK code, `.tfvars` or outputs. Reference them: CloudFormation dynamic references (`{{resolve:secretsmanager:crumb/db:SecretString:password}}`), CDK's `Secret.fromSecretNameV2`, or let the application fetch them at runtime. Remember that Terraform state stores whatever it touches.

**Tag everything** (`Tags.of(app).add('CostCenter', 'bakery')` in CDK, `default_tags` in Terraform) so cost reports and cleanup can tell what belongs to whom, the "ownership" problem from Era 2.

**Monitor drift** continuously (the AWS Config rule for CloudFormation, a scheduled `terraform plan -detailed-exitcode` for Terraform, which exits with code 2 when there are changes), and lock down console write access in production so drift is rare to begin with.

**Pin versions.** `aws-cdk-lib` in `package-lock.json`, providers in `.terraform.lock.hcl`, modules with `version =`. Upgrade deliberately and read the diff.

### Common mistakes

1. **Hard-coding names** (`bucketName: 'my-bucket'`, fixed Lambda or role names). They collide with other buckets worldwide, block safe replacement, and break dev/prod copies in one account. Let the tool generate names (CloudFormation suffixes, Terraform `name_prefix`/`bucket_prefix`) and pass them around with tokens, references and environment variables.
2. **Using a CDK token in your own logic.** `if`, `.split()` and `.length` on a token act on the placeholder, not the real value.
3. **Granting `*` permissions by hand** instead of `grant*` methods or tightly scoped policy documents.
4. **Renaming construct ids or Terraform resource addresses** without a migration (`moved` block in Terraform; in CDK, avoid it or override the logical ID). The resource is replaced.
5. **Expecting `DESTROY` to delete a non-empty bucket.** Add `autoDeleteObjects: true` (CDK) or `force_destroy = true` (Terraform), in non-production only.
6. **Editing managed resources in the console.** That causes drift, surprises, stuck CloudFormation stacks, and in Terraform, your fix silently reverted on the next apply.
7. **Keeping Terraform state on a laptop or in git**, or running two applies at once without locking.
8. **Old Lambda runtimes.** Copy-pasted examples often use runtimes past end of support (like Python 3.9). Use a current one (3.12 or newer).
9. **Passing an ARN where a name is needed**, then string-splitting it in the function. Pass the name directly.
10. **One giant stack or state** for everything. Every change risks everything, deploys get slow, and you'll hit the 500-resource limit or minutes-long Terraform refreshes. Split by lifecycle and ownership.

---

## How this connects to the rest of the series

From here on, every lab in this series uses CDK in TypeScript, because describing infrastructure as code is how you'll work in practice:

- **[IAM](02-iam.md)**: everything here is IAM underneath: the bootstrap roles, Lambda execution roles, resource-based policies created by `grant*` and `LambdaDestination`, permission boundaries for deploy roles, and OIDC roles for pipelines.
- **[S3](03-storage-s3-ebs-efs.md)**, **[VPC](04-networking-vpc.md)**, **[EC2](05-compute-ec2.md)**, **[containers](06-containers.md)** and **[Lambda](07-serverless-and-microservices.md)**: every resource you created by hand or with boto3 in those posts has an L2 construct and a Terraform resource; try re-creating one of those labs as a stack.
- **[DynamoDB](10-nosql-dynamodb.md)** and **[RDS](09-relational-databases-rds.md)**: where removal policies, deletion protection and "replacement means data loss" matter most.
- **[Observability](16-observability.md)**: alarms and dashboards belong in code too, and alarms can drive CloudFormation rollback triggers.
- **[Security in depth](18-security-in-depth.md)**: Secrets Manager dynamic references, KMS keys in stacks, and policy-as-code.
- **[GCP and multi-cloud](20-gcp-and-multi-cloud.md)**: the same Terraform workflow with the Google provider.
- **[Capstone](21-capstone-well-architected.md)**: Crumb & Co.'s full system as a multi-stack CDK app.

---

## Command cheat sheet

| Command | What it does |
|---|---|
| `cdk bootstrap aws://ACCOUNT/REGION` | One-time CDK setup per account + region |
| `cdk init app --language typescript` | Create a new CDK project |
| `cdk ls` | List the stacks in your app |
| `cdk synth` | Generate templates into `cdk.out/` |
| `cdk diff` | Compare local code with what's deployed (watch for replacements!) |
| `cdk deploy` / `cdk deploy --all` | Deploy one or all stacks |
| `cdk watch` | Redeploy on every save (development only) |
| `cdk import` | Adopt existing resources into a stack |
| `cdk destroy` / `cdk destroy --all` | Delete stacks, following removal policies |
| `aws cloudformation deploy --template-file t.yaml --stack-name X` | Create/update a stack from a raw template |
| `aws cloudformation create-change-set` / `describe-change-set` / `execute-change-set` | Preview, inspect and apply an update |
| `aws cloudformation describe-stack-events --stack-name X` | The stack's history |
| `aws cloudformation detect-stack-drift --stack-name X` | Check a stack for drift |
| `terraform init -backend-config=backend.hcl` | Download providers, configure remote state |
| `terraform fmt` / `terraform validate` | Format and check configuration |
| `terraform plan -out=tfplan` / `terraform apply tfplan` | Preview, then apply exactly that plan |
| `terraform plan -refresh-only` | Show drift without proposing changes |
| `terraform state list` / `terraform state show ADDR` | Inspect what Terraform manages |
| `terraform workspace new NAME` / `select NAME` | Separate state for another copy |
| `terraform destroy` | Delete everything in the state |

---

## References

- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html): templates, stacks, change sets, rollback, drift detection
- [CloudFormation template anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html) and [intrinsic function reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html)
- [Update behaviors of stack resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html)
- [DeletionPolicy attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html) and [UpdateReplacePolicy attribute](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-updatereplacepolicy.html)
- [Detecting unmanaged configuration changes (drift)](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)
- [Working with AWS CloudFormation StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html)
- [CloudFormation quotas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html)
- [AWS CDK v2 Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html): concepts, getting started, best practices
- [AWS CDK API Reference](https://docs.aws.amazon.com/cdk/api/v2/): every construct and its options
- [CDK bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html): what bootstrap creates and how to customize it
- [AWS Config rule cloudformation-stack-drift-detection-check](https://docs.aws.amazon.com/config/latest/developerguide/cloudformation-stack-drift-detection-check.html)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs) and [Terraform language reference](https://developer.hashicorp.com/terraform/language)
- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3): state storage and locking
- [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [OpenTofu documentation](https://opentofu.org/docs/)
- [Pulumi documentation](https://www.pulumi.com/docs/)
- [iam-veeramalla/aws-devops-zero-to-hero](https://github.com/iam-veeramalla/aws-devops-zero-to-hero): Day 11 (CloudFormation) and Day 24 (Terraform), useful for comparison
