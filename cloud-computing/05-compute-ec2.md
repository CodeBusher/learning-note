# Amazon EC2 from Zero: Virtual Machines, Instance Types, AMIs and Purchasing Options

This post is for developers who have never run a server on AWS. It starts with what a virtual machine actually is and how AWS builds them on the Nitro system. Then it covers every choice you make when launching an **EC2** instance: instance type, machine image, storage, login method, permissions, placement and how you pay. By the end you'll be able to launch, configure, connect to, image and clean up EC2 instances from the CLI and from Python. You'll also know enough about the internals to make sound production decisions and spot the classic expensive mistakes.

## TL;DR

- **EC2 rents you a virtual machine** (an *instance*): a slice of a physical server, with your choice of operating system. It's **Infrastructure as a Service**: AWS runs the hardware and the virtualization layer, and **you own everything from the OS up** (patching, hardening, scaling).
- **A hypervisor shares one physical machine among many VMs.** AWS's modern hypervisor is the **Nitro system**: a thin KVM-based hypervisor plus dedicated hardware cards that handle networking, storage and security. Older instance types ran on Xen.
- **An instance = instance type (hardware shape) + AMI (disk image to boot from).** Type names like `m7g.xlarge` encode *family* (m = general purpose), *generation* (7), *attributes* (g = Graviton/ARM) and *size* (xlarge = 4 vCPUs). Launching is fast because EC2 boots a copy of an image instead of installing an OS.
- **Storage choice drives architecture.** The root disk is usually an **EBS** network volume that survives stop/start. **Instance store** is fast local disk that's **lost on stop or host failure**. Keep instances **stateless** (state goes to S3, databases or EFS) so you can replace and scale them freely.
- **Connect and authorize the modern way.** Use **SSM Session Manager** (no open SSH port, no keys to leak) and give the instance an **IAM role through an instance profile** instead of storing access keys on it. Require **IMDSv2**.
- **How you pay is a design decision.** **On-Demand** is per second with no commitment. **Savings Plans / Reserved Instances** cut up to ~72% for a 1- or 3-year commitment. **Spot** cuts up to ~90% but AWS can reclaim the instance with 2 minutes' warning. Stopped instances still pay for their EBS volumes, and every public IPv4 address is billed by the hour.
- **Scale out, not just up.** One machine has a ceiling. Run copies across **Availability Zones** behind a load balancer. Use **placement groups** when you need to control how close together (or far apart) instances sit.

## The problem: owning computers is expensive and slow

Every application needs somewhere to run: CPUs, memory, disks and a network connection. Before the cloud, "somewhere" meant buying servers. That came with three big problems:

1. **You need a building.** Servers need a data center (or at least a server room) with power, cooling, physical security and network uplinks.
2. **You need people.** Someone replaces failed disks at 3 a.m., applies firmware updates, and racks new machines.
3. **You have to buy for the peak.** If your busiest day needs 40 servers and a normal day needs 6, you own 40. For most of the year, 34 of them sit idle. And if you guessed too low, the busiest day is the one your site falls over. A new server takes weeks to order and install.

Consider **Crumb & Co.**, a bakery that takes custom cake orders online: customers upload a photo of the cake they want, and bakers see the list of orders. Ordinary weeks are quiet. The week before Mother's Day, traffic is ten times higher. Owning enough hardware for that one week would cost far more than the bakery's website earns.

Cloud **compute** services fix all three problems. AWS owns the buildings, the staff and the spare capacity. You rent machines by the second, start them in about a minute, and give them back when you're done.

AWS offers compute at several levels of abstraction:

| Service | What you get | You manage | Covered in |
|---|---|---|---|
| **Amazon EC2** (Elastic Compute Cloud) | A virtual machine with an OS | OS, runtime, app, scaling | This post |
| **AWS Elastic Beanstalk** | A platform that deploys your code onto EC2 instances it creates and manages | Your app code and config | Briefly below |
| **Amazon ECS / Amazon EKS** | Run containers, on EC2 or on serverless Fargate | Container images, task/pod definitions | [Containers](06-containers.md) |
| **AWS Lambda** | Run a function when an event happens; no servers visible | Function code | [Serverless and microservices](07-serverless-and-microservices.md) |

EC2 is the foundation. ECS, EKS, Elastic Beanstalk and much of AWS's own infrastructure run on EC2 underneath, so understanding it makes everything else easier.

## Virtualization from zero

### One machine, one operating system

A physical computer has hardware (CPU cores, RAM, disks, network card) and an **operating system** (OS) such as Linux or Windows. The OS is the program that controls the hardware directly. It decides which program gets a CPU core, hands out memory and talks to devices. Normally exactly one OS owns the hardware. A quad-core machine runs one OS, and that OS owns all four cores.

### The hypervisor

**Virtualization** adds a layer of software, the **hypervisor** (also called a *virtual machine monitor*), between the hardware and the operating systems. The hypervisor carves the physical machine into several **virtual machines (VMs)**. Each VM looks like a complete computer to the OS inside it, called the **guest OS**. The guest thinks it has its own CPUs, memory and devices. In reality the hypervisor is sharing out the real ones.

Take the quad-core machine:

- **Without a hypervisor:** one OS, owning all four cores.
- **With a hypervisor, two VMs:** the hypervisor gives each VM two cores. Two operating systems run side by side, perhaps Windows and Linux.
- **With a hypervisor, five VMs of one core each:** that's more virtual cores than physical ones. It works, because the hypervisor **time-shares** the cores, giving each VM short turns. This is called **overcommitment**. Each VM then gets less than a full core when they're all busy.

```
   Without virtualization            With a (type 1) hypervisor
  ┌─────────────────────┐          ┌──────────┬──────────┬──────────┐
  │   App   App   App   │          │ App App  │ App      │ App App  │
  ├─────────────────────┤          ├──────────┼──────────┼──────────┤
  │        Linux        │          │ Linux    │ Windows  │ Linux    │  ← guest OSes
  ├─────────────────────┤          ├──────────┴──────────┴──────────┤
  │      Hardware       │          │           Hypervisor           │
  └─────────────────────┘          ├────────────────────────────────┤
                                   │            Hardware            │
                                   └────────────────────────────────┘
```

There are two broad kinds of hypervisor:

| | **Type 1 ("bare-metal")** | **Type 2 ("hosted")** |
|---|---|---|
| Runs on | Directly on the hardware | As an app inside a normal OS |
| Examples | Xen, KVM (part of the Linux kernel), VMware ESXi, Microsoft Hyper-V, AWS Nitro Hypervisor | Oracle VirtualBox, VMware Workstation/Fusion, Parallels |
| Used for | Data centers and clouds | Running Linux on your Windows or Mac laptop |
| Overhead | Low | Higher (requests pass through the host OS too) |

On a laptop, the benefit of virtualization is convenience: you can run Linux and Windows on one machine. For a cloud provider, the benefits are much bigger:

1. **The OS is decoupled from the hardware.** A VM is just data: memory contents, disk contents and a configuration. It isn't tied to a particular physical box, so AWS can put many customers' VMs on one large server and sell many instances per physical machine.
2. **Higher utilization.** Hardware bought for one customer's peak no longer sits idle. AWS packs VMs from many customers onto a big pool of servers and keeps them busy.
3. **Snapshots.** You can save the state of a VM's disk, like saving a video game. That gives you two superpowers:
   - **Clone it.** Start ten identical VMs from one saved image, instead of setting up ten machines by hand. This is how you scale quickly.
   - **Restore it.** If a VM is broken, replace it with a fresh one from a known-good image.
4. **Isolation.** A crash or compromise inside one VM doesn't affect the others on the same host, because the hypervisor enforces the boundaries.

### How a hypervisor actually works

The core trick is that the guest OS runs its normal instructions directly on the real CPU at full speed. Only **privileged** operations get intercepted: changing page tables, talking to devices, handling interrupts. Modern CPUs help with this in hardware (**Intel VT-x**, **AMD-V**, and the virtualization extensions on ARM). The CPU has a special mode for guest code. When the guest attempts a sensitive operation, the CPU traps to the hypervisor, which handles it and resumes the guest. That's called **trap-and-emulate**. Memory virtualization is also done in hardware (Intel EPT, AMD NPT), so the guest's memory addresses are translated to real physical memory without the hypervisor stepping in on every access.

Devices are the expensive part. If every network packet or disk write had to be emulated in software by the hypervisor, VMs would be slow and the hypervisor would steal CPU from customers. The industry tried several fixes:

- **Full emulation**: the hypervisor pretends to be a well-known physical device. Compatible, but slow.
- **Paravirtualization**: the guest OS knows it's virtualized and uses special efficient drivers (Xen's PV drivers, *virtio* in KVM). Faster.
- **Hardware offload / SR-IOV**: a physical device presents itself as many "virtual functions", and each VM talks to one directly, bypassing the hypervisor for data. Fastest.

AWS took the last approach to its logical end.

### AWS Nitro: from Xen to custom hardware

EC2 launched in 2006 on the open-source **Xen** hypervisor. Xen ran a privileged management VM (called *dom0*) on every host that handled networking and storage for all the customer VMs. That management VM consumed a significant share of each server's CPU and memory, and every I/O passed through software.

Starting with the C5 instance family in 2017, AWS moved to the **Nitro System**. Almost all current-generation instance types use it. (Google Cloud, by comparison, uses KVM-based hypervisors. Some older EC2 generations, such as T2 and M4, still run on Xen.) Nitro has three parts:

| Component | What it does |
|---|---|
| **Nitro Cards** | Dedicated PCIe cards built on AWS-designed chips. One handles **VPC networking** (exposed to the guest as the **ENA**, Elastic Network Adapter). One handles **EBS** remote storage, exposed as an NVMe device, with encryption done on the card. Others handle local instance storage and act as the controller for the whole host. |
| **Nitro Security Chip** | Hardware root of trust on the motherboard. It verifies firmware at boot and blocks unauthorized writes to it. |
| **Nitro Hypervisor** | A deliberately minimal, KVM-based hypervisor. Because the cards do networking and storage, all it does is allocate CPU and memory to VMs. |

Why this matters to you, not just to AWS:

- **Near bare-metal performance.** Almost all of the host's CPU and memory goes to customer instances, and I/O doesn't pass through software on the host CPU.
- **Bare-metal instances** (`.metal` sizes, such as `m7i.metal-24xl`) become possible. You get the whole physical server with no hypervisor at all, but still with VPC networking and EBS, because those live on the Nitro Cards. That's useful for running your own hypervisor or for software licensed per physical core.
- **Security.** The Nitro design has no interactive access path for anyone, AWS operators included, to log in to a host and read customer memory. **Nitro Enclaves** go further: they carve out an isolated VM with no network or persistent storage, for handling things like private keys.
- **Fast innovation.** New instance types (high-memory, GPU, ARM) mostly need new cards and firmware, not a new hypervisor.

> **Q&A — Is a vCPU a CPU core?**
>
> Not always. On most x86 instance types (Intel and AMD), one **vCPU** is one **hardware thread**: a physical core running simultaneous multithreading (Intel calls it Hyper-Threading) presents two threads, so `m7i.xlarge`'s 4 vCPUs are 2 physical cores. On **Graviton** (AWS's ARM processors), one vCPU **is** one physical core, because Graviton has no SMT. That's one reason Graviton instances often beat same-sized x86 instances on CPU-heavy work. On standard and Nitro-based instances your vCPUs are **not** overcommitted: they map to threads reserved for you. The exception is **burstable** instances (T family), which deliberately share CPU using credits (see below). For per-core-licensed software you can even launch with fewer active cores or SMT disabled using **CPU options**.

## EC2 core concepts

An **EC2 instance** is one virtual machine (or one bare-metal server) running in one **Availability Zone (AZ)**, a group of one or more data centers within an AWS **Region**. (See [Cloud and AWS fundamentals](01-cloud-and-aws-fundamentals.md) for Regions and AZs.) To launch one, called **provisioning** an instance, you decide:

1. **Instance type**: the hardware shape (CPU, memory, network, local disk).
2. **AMI**: the disk image to boot, which determines the OS and preinstalled software.
3. **Storage**: the root volume and any extra volumes.
4. **Network**: which VPC and subnet, whether it gets a public IP, and which **security groups** (virtual firewalls) apply. See [Networking and VPC](04-networking-vpc.md).
5. **Access**: a key pair and/or Session Manager, and an **IAM instance profile** for AWS permissions.
6. **Bootstrap**: optional **user data** script to run at first boot.
7. **Purchasing option**: On-Demand, Spot, or covered by a Savings Plan / Reserved Instance.

Let's go through them.

### Instance types: families, generations, sizes

AWS has hundreds of instance types, but the names follow a pattern. Take `m7gd.2xlarge`:

```
   m      7       g d     .   2xlarge
   │      │       │ │          │
 family  generation  attributes  size
 (general (7th)   g = Graviton    2xlarge = 8 vCPUs, 32 GiB
 purpose)         d = local NVMe instance store
```

**Families** (the first letter or letters) group types by their CPU-to-memory ratio and special hardware:

| Category | Families (examples) | Shape | Typical workloads |
|---|---|---|---|
| General purpose | **M** (m7i, m7g, m8g), **T** (t3, t4g), Mac | Balanced, ~4 GiB per vCPU | Web servers, app servers, small databases, dev/test |
| Compute optimized | **C** (c7i, c7g, c8g) | ~2 GiB per vCPU, fast CPUs | Batch processing, video encoding, game servers, high-traffic APIs |
| Memory optimized | **R** (r7i, r8g), **X**, high-memory **U**, **z** (high-frequency) | ~8+ GiB per vCPU (X and U far more) | In-memory caches and databases, big JVM heaps, SAP HANA |
| Accelerated computing | **P** and **G** (NVIDIA GPUs), **Inf** (Inferentia), **Trn** (Trainium), **F** (FPGAs) | GPUs or custom ML chips | ML training and inference, generative AI, graphics, video |
| Storage optimized | **I** (i4i, i7ie), **D**, **H** | Large, very fast local NVMe or HDD | NoSQL databases, search indexes, data warehouses, Kafka |
| HPC optimized | **Hpc** (hpc7g, hpc7a) | Many cores, high-bandwidth networking | Weather, fluid dynamics, simulations |

**Generation** is the number. Higher is newer and usually gives better price-performance, so prefer the newest generation available in your Region unless you have a reason not to.

**Attribute letters** (after the generation):

| Letter | Meaning |
|---|---|
| `g` | AWS Graviton (ARM64) processor |
| `i` / `a` | Intel / AMD processor |
| `d` | Local NVMe instance-store disks included |
| `n` | Enhanced networking bandwidth |
| `e` | Extra memory or storage |
| `z` | High CPU frequency |
| `b` | Higher EBS bandwidth |
| `flex` | Cheaper "flex" variant that can't sustain 100% CPU all the time (for example `m7i-flex`) |

**Sizes** roughly double each step, and so does the price, within a family:

| Size | vCPUs (typical for M/C/R) |
|---|---|
| `large` | 2 |
| `xlarge` | 4 |
| `2xlarge` | 8 |
| `4xlarge` | 16 |
| … up to `48xlarge` and beyond | 192+ |
| `metal` | The whole physical server |

The T family also has `nano`, `micro`, `small` and `medium` for tiny workloads. Because price is roughly proportional to size within a family, one `4xlarge` costs about the same as four `xlarge`s. That makes the choice between "one big" and "several small" mostly about architecture (redundancy, scaling), not price.

**Burstable instances (T family).** A `t3.micro` doesn't get 2 full vCPUs all the time. It has a **baseline** (10% per vCPU for `t3.micro`) and earns **CPU credits** while running below it. It spends credits to **burst** to 100% when needed. This suits workloads that are idle most of the time with occasional spikes, like a small website, a dev box or a build agent. T3 and T4g launch in **unlimited mode** by default: if credits run out, the instance keeps bursting and you pay a small surcharge for the extra CPU. In **standard mode** it's throttled to baseline instead. A T instance that's busy all the time is a sign you should switch to M or C.

**Graviton.** The `g` types use AWS's own ARM-based processors. AWS cites up to around 40% better price-performance than comparable x86 instances for many workloads. Most Linux software (Python, Java, Node.js, Go, databases, containers built for `arm64`) runs unchanged. Software shipped only as x86 binaries, and Windows, needs x86.

> **Q&A — How do I pick an instance type and size?**
>
> There's no formula. AWS's own guidance is that nothing substitutes for **measuring your actual application**, because performance depends on your code, your data and your architecture as much as on the hardware. A practical process:
>
> 1. Start with a recent **general-purpose** type (for example `m7g.large` or `m7i.large`) unless you already know you're CPU-bound (go to C), memory-bound (R) or need GPUs.
> 2. Load-test it with realistic traffic and watch CPU, memory, network and disk in CloudWatch. Memory and disk usage need the **CloudWatch agent**, because the hypervisor can't see inside your OS.
> 3. If CPU is pegged and memory is idle, move to C. If memory is full and CPU is idle, move to R. If you're barely using it, go down a size.
> 4. Once it's running in production, **AWS Compute Optimizer** analyses the metrics and recommends right-sizing.
>
> And prefer *more, smaller* instances over one huge one when the app can scale horizontally. You lose less capacity when one fails.

### AMIs: the image you boot from

An **Amazon Machine Image (AMI)** is a template for an instance's disks. Under the hood, an EBS-backed AMI is:

- one or more **EBS snapshots** (point-in-time copies of volumes, stored durably by AWS in S3), one per disk;
- a **block device mapping** that says which snapshot becomes which device (for example `/dev/xvda` as root) and the volume type and size;
- **metadata**: architecture (`x86_64` or `arm64`), boot mode, virtualization type, and **launch permissions** (private, shared with specific accounts, or public).

When you launch from an AMI, EC2 creates fresh EBS volumes from those snapshots and boots the instance. That's why a new instance is running in under a minute: nothing installs an OS from scratch. EC2 copies a disk that already has one installed, much like restoring a saved game. EBS creates the volume lazily, fetching blocks from the snapshot on first access, so the instance can start before the whole disk has been copied. (The side effect: the first read of each block on a brand-new volume is slower. For latency-sensitive databases you can pre-warm the volume or use EBS fast snapshot restore.)

Where AMIs come from:

| Source | Examples | Notes |
|---|---|---|
| **AWS-provided** | Amazon Linux 2023, Windows Server | Maintained and patched by AWS. Amazon Linux 2023 is the default choice for Linux on AWS. |
| **Vendor / partner** | Ubuntu (Canonical), Red Hat, SUSE, Debian | Published by the OS vendor |
| **AWS Marketplace** | Pre-configured firewalls, databases, AI stacks | May add a software charge per hour |
| **Community** | Anything public | Use with caution: you're running a stranger's disk image |
| **Your own** | Created from your instances with `CreateImage` or **EC2 Image Builder** | Your "golden images" |

AMIs are **Regional**. An AMI ID like `ami-0abc…` in `us-east-1` doesn't exist in `eu-west-1`, and the same Amazon Linux release has a different ID in each Region. Copy AMIs between Regions with `copy-image`. AWS-provided AMI IDs also change every time a patched version is released, so **don't hard-code them**. Look up the latest one from the public **SSM parameters** AWS publishes, for example `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`. The lab does this.

> **Q&A — Instance, AMI, snapshot, volume: what's the difference?**
>
> | Thing | What it is | Analogy |
> |---|---|---|
> | **EBS volume** | A virtual disk attached to a running instance | The hard drive in your PC |
> | **EBS snapshot** | A point-in-time, incremental backup of one volume, stored in S3 | A backup of that drive |
> | **AMI** | Snapshot(s) + block device mapping + launch metadata | An installer image you can stamp out new PCs from |
> | **Instance** | A running (or stopped) VM created from an AMI | One PC built from that image |
>
> You make snapshots to back up data. You make AMIs to launch new instances. Deregistering an AMI does **not** delete its snapshots, which keep costing money until you delete them too.

### User data: configure at first boot

**User data** is a script (or a `cloud-init` config) you pass at launch. On Linux AMIs, a tool called **cloud-init** runs it **once, as root, on the first boot**. It's how you install packages, write config files or start your app without logging in:

```bash
#!/bin/bash
dnf install -y nginx
systemctl enable --now nginx
```

Things to know:

- It's limited to **16 KB** (before base64 encoding). For anything bigger, have the script download the real setup from S3.
- It runs only on first boot by default, not on every start.
- Output goes to `/var/log/cloud-init-output.log`. That's the first place to look when "my user data didn't work".
- **Never put secrets in user data.** Anyone with `ec2:DescribeInstanceAttribute` permission, and any process on the instance, can read it. Fetch secrets at runtime from Secrets Manager or Parameter Store using the instance's role (see [Security in depth](18-security-in-depth.md)).

> **Q&A — Bake an AMI or configure with user data?**
>
> Both put software on an instance. The difference is *when* the work happens.
>
> | | **Bake** (build a custom AMI) | **Fry** (configure at boot with user data) |
> |---|---|---|
> | Boot-to-ready time | Fast: everything is already installed | Slow: installs on every launch |
> | Risk at launch time | Low: the image was tested | A package repo outage can break scale-out |
> | Updating | Rebuild the image (automate with EC2 Image Builder) | Edit the script |
> | Drift between instances | None: identical images | Possible if package versions move |
>
> Production teams usually **bake** the heavy, slow-changing parts (OS patches, runtime, agents) into a golden AMI and use a **small** user-data script for the last-mile config (which environment, where to fetch config). Fast boot matters most when you're [auto scaling](17-scaling-and-load-balancing.md) under a sudden spike.

### Storage: EBS root volume vs instance store

Every instance needs a root disk, and you choose where data lives. This choice has architectural consequences. (For the full storage deep dive, see [Storage: S3, EBS and EFS](03-storage-s3-ebs-efs.md).)

**Amazon EBS (Elastic Block Store)** volumes are network-attached virtual disks. They live in one AZ, are replicated within that AZ, and exist independently of any instance. Almost every modern AMI is **EBS-backed**: the root volume is EBS. Key facts:

- The volume **survives stop/start**, so you can stop an instance and start it again later with all its data.
- The root volume's `DeleteOnTermination` flag defaults to **true**: terminating the instance deletes the root volume. Extra volumes you attach default to false.
- Default type is **gp3** (general-purpose SSD), with a baseline of 3,000 IOPS and 125 MiB/s whatever its size, and more provisionable separately. **io2 Block Express** is for databases that need very high, consistent IOPS. **st1/sc1** are cheaper HDDs for big sequential reads.
- Because it's over the network, EBS has slightly more latency than a local disk, and each instance type has a maximum EBS bandwidth.
- You can snapshot it, resize it online, and detach and reattach it to another instance **in the same AZ**.

**Instance store** (also called *ephemeral storage*) is NVMe SSD (or HDD) physically inside the host server. It's available only on certain types, the ones with a `d` in the name or storage-optimized families like `i4i`.

- **Pros:** very low latency and very high throughput, and it's included in the instance price.
- **Cons:** the data is **lost when the instance stops, hibernates, terminates, or its underlying host fails**. It survives only a reboot. And only that one instance can use it.

You can also use shared storage over the network: **Amazon EFS** (a managed NFS file system mounted by many instances at once) or **Amazon S3** (object storage accessed through an API).

> **Q&A — Instance store or EBS?**
>
> | | **Instance store** | **EBS** |
> |---|---|---|
> | Location | Physically in the host | Over the network, same AZ |
> | Latency | Lowest (local NVMe) | Low, but network-bound |
> | Survives stop/start | **No** | Yes |
> | Survives host failure | **No** | Yes (it's replicated in the AZ) |
> | Snapshots/backups | Do it yourself | Built in |
> | Cost | Included in instance price | Billed per GB-month (plus IOPS/throughput for some types) |
> | Use for | Caches, scratch space, temp files, buffers, data that's replicated elsewhere (for example a Cassandra or Kafka node with replicas) | Root disks, databases, anything you can't lose |
>
> Rule of thumb: if losing the disk would lose data that exists nowhere else, it must not live only on instance store.

#### Why local state makes scaling hard: sticky sessions and stateful servers

Imagine Crumb & Co. keeps uploaded cake photos on each web server's local disk. A customer uploads a photo, and the request lands on server A. Their next request, "show me my order", hits server B, which doesn't have the photo. To make it work you'd need the load balancer to always send that customer back to server A. That's a **sticky session** (session affinity).

Sticky sessions make servers **stateful**, and that causes trouble:

- **You can't freely remove a server.** Scaling in or replacing an unhealthy instance destroys the data and sessions it held.
- **Load gets uneven.** A server with many sticky "heavy" users stays hot while new servers sit idle.
- **Failure loses data.** If the host dies, so does everything on its disk.

The cloud-native answer is **stateless instances**. Any instance can serve any request because no request depends on data that only one instance holds. Photos go to S3, orders to a database, sessions to a cache like ElastiCache or a database. Then instances become **cattle, not pets**: interchangeable and replaceable by an identical copy from the AMI. That's what lets [auto scaling](17-scaling-and-load-balancing.md) add and remove them without anyone noticing.

### Connecting to an instance: key pairs, Instance Connect, Session Manager

Being able to log in to a server is a classic security weak point. EC2 offers three main ways:

**1. SSH with a key pair.** A **key pair** is a public/private key pair (RSA or ED25519). When you launch a Linux instance with a key pair, EC2 stores the **public** key and cloud-init places it in the default user's `~/.ssh/authorized_keys`. The default user is `ec2-user` on Amazon Linux and `ubuntu` on Ubuntu. You keep the **private** key (a `.pem` file), which AWS gives you exactly once and never stores. You need port 22 open in the security group:

```bash
chmod 400 crumb-key.pem
ssh -i crumb-key.pem ec2-user@<public-ip>
```

Problems: private keys get copied around, shared between people and never rotated. Port 22 open to `0.0.0.0/0` is scanned constantly by bots. And there's no record of who ran what.

**2. EC2 Instance Connect.** Uses your IAM permissions to push a **one-time public key** valid for 60 seconds, then you SSH in. No long-lived keys. It still needs port 22 reachable, though **EC2 Instance Connect Endpoint** can reach instances in private subnets without a public IP.

**3. AWS Systems Manager Session Manager (recommended).** The **SSM Agent**, preinstalled on Amazon Linux and many other AMIs, opens an **outbound** HTTPS connection to the Systems Manager service. You start a shell through AWS:

```bash
aws ssm start-session --target i-0123456789abcdef0
```

- **No inbound ports** at all, not even 22. The security group can have zero inbound rules.
- **No SSH keys.** Access is controlled by **IAM policies** (who may start a session on which instances).
- Every session can be **logged** to CloudWatch Logs or S3 and is recorded in **CloudTrail**.
- Requirements: the instance has an instance profile with the `AmazonSSMManagedInstanceCore` managed policy, it can reach the SSM endpoints over HTTPS (through the internet or VPC endpoints), and your laptop has the **Session Manager plugin** for the AWS CLI.

> **Q&A — SSH key pair or Session Manager?**
>
> | | **SSH + key pair** | **Session Manager** |
> |---|---|---|
> | Inbound port | 22 must be open | None |
> | Credentials | Long-lived private key file | Your IAM identity (MFA, SSO, temporary credentials) |
> | Revoking access | Remove the key from every instance | Change an IAM policy |
> | Audit trail | Whatever you build | CloudTrail + optional full session logs |
> | Works in private subnet | Needs a bastion host or Instance Connect Endpoint | Yes (with NAT or VPC endpoints) |
> | Port forwarding, `scp`-like copying | Native | Supported (port forwarding, SSH-over-SSM) |
>
> Use Session Manager by default. Keep SSH for the rare tool that needs it, and even then tunnel it through Session Manager rather than opening port 22.

### Giving the instance AWS permissions: instance profiles and IMDS

Code on an instance often needs to call AWS. The Crumb & Co. web server has to write photos to S3. The **wrong** way is to run `aws configure` on the instance and paste in an access key. That key sits on disk forever, ends up in AMIs and backups, and is the cause of a large share of real-world AWS breaches.

The **right** way is an **IAM role** (see [IAM](02-iam.md)). A role is a set of permissions that can be assumed temporarily. To attach a role to an EC2 instance, you wrap it in an **instance profile**, a container that EC2 can hand to an instance. Then:

1. EC2 uses AWS STS to assume the role on the instance's behalf and gets **temporary credentials** that expire after a few hours.
2. It exposes those credentials to the instance through the **Instance Metadata Service (IMDS)**, a link-local HTTP endpoint at `169.254.169.254` reachable only from inside the instance.
3. AWS SDKs and the CLI find credentials there automatically (it's part of the default credential chain) and refresh them before they expire.

Your code just does `boto3.client("s3")` with no keys anywhere.

> **Q&A — IAM role or instance profile?**
>
> The **role** holds the permissions (a trust policy saying `ec2.amazonaws.com` may assume it, plus permission policies). The **instance profile** is the wrapper that attaches a role to an instance, and it contains exactly one role. When you create a role for EC2 in the console, the console silently creates an instance profile with the same name, so many people never notice there are two things. With the CLI, SDK or CloudFormation you create both and link them, as the lab shows. In the API, `--iam-instance-profile` takes the *profile* name or ARN, not the role's.

IMDS also serves **metadata**: the instance ID, AZ, private IP, AMI ID, the user data, and more. There are two versions:

- **IMDSv1**: plain `GET` requests. If your app has a **server-side request forgery (SSRF)** bug, where an attacker can make your server fetch a URL of their choice, they can make it fetch `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>` and steal the role's credentials. That's what happened in the 2019 Capital One breach.
- **IMDSv2**: you first `PUT` to get a session token, then send the token as a header on every request. Typical SSRF bugs can't issue a `PUT` with custom headers. The default **hop limit** of 1 (2 is common when containers run on the host) stops the token response from travelling beyond the instance.

```bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

**Always launch with `HttpTokens=required`** (IMDSv2 only). Amazon Linux 2023 AMIs default to it, and you can make IMDSv2 the default for every new instance at the account level.

### Networking in one paragraph

Every instance gets at least one **elastic network interface (ENI)** in a **subnet** of a **VPC**, with a private IP. In a public subnet it can also get a **public IPv4** address. That address is released when the instance stops, so the instance gets a different one when it starts. If you need a fixed address, use an **Elastic IP**, though a load balancer or DNS name is usually better. Since February 2024 AWS charges for **every public IPv4 address**, in use or not, at the time of writing $0.005 per hour (about $3.60/month). **Security groups** are stateful firewalls attached to the ENI: allow only the ports you need, from only the sources you need. Network bandwidth scales with instance size. Small sizes say "Up to 12.5 Gbps", which is a burst figure backed by a credit system, not a sustained guarantee. All of this is covered in depth in [Networking and VPC](04-networking-vpc.md).

## The instance lifecycle

An instance moves through a small set of states:

```mermaid
stateDiagram-v2
    [*] --> pending: RunInstances
    pending --> running
    running --> stopping: StopInstances
    stopping --> stopped
    stopped --> pending: StartInstances
    running --> running: Reboot
    running --> shutting_down: TerminateInstances
    stopped --> shutting_down: TerminateInstances
    shutting_down --> terminated
    terminated --> [*]
```

| State | Billed for compute? | Notes |
|---|---|---|
| `pending` | No | Being placed on a host and booted |
| `running` | **Yes**, per second (60-second minimum) for Linux, Windows and several other OSes; some commercial OSes bill differently | |
| `stopping` | No (unless hibernating) | |
| `stopped` | No compute charge. **EBS volumes and Elastic IPs still bill.** | Instance store data is gone. On start it usually lands on a **different host**, which is a classic fix for underlying hardware trouble. |
| `shutting-down` → `terminated` | No | Root EBS deleted by default. The terminated instance stays visible for about an hour, then disappears. **Irreversible.** |

You can protect important instances with **termination protection** (`DisableApiTermination`) and **stop protection**.

> **Q&A — Reboot, stop, hibernate or terminate?**
>
> | Action | RAM | EBS root | Instance store | Public IPv4 | Host |
> |---|---|---|---|---|---|
> | **Reboot** | Lost (OS restarts) | Kept | Kept | Kept | Same |
> | **Stop** | Lost | Kept | **Lost** | Released (changes) | Usually new |
> | **Hibernate** | **Saved to the EBS root**, restored on start | Kept | **Lost** | Released | Usually new |
> | **Terminate** | Lost | Deleted (default) | **Lost** | Released | Gone for good |
>
> Stop to save money overnight on a dev box (you still pay for EBS). Hibernate when the app takes a long time to warm up (caches, big JVMs). Hibernation must be enabled at launch, needs an encrypted root volume big enough to hold the RAM, and is supported only on some types. Terminate when you're done. With stateless, image-based instances, terminating and launching a fresh one is the *normal* way to update.

**Health and maintenance.** EC2 runs two automatic **status checks** every minute. The **system status check** detects problems with AWS's side (host hardware, power, network). The **instance status check** detects problems inside your instance (a kernel panic, a full disk, a broken network config). An instance with a failing system check can be **automatically recovered**: moved to new hardware while keeping its instance ID, private IPs and EBS volumes. Supported instance types do this by default, and you can also trigger it from a CloudWatch alarm. When AWS needs to retire degraded hardware it posts a **scheduled event**, and you stop/start the instance before the deadline to move it. AWS can also update the Nitro hypervisor underneath running instances without rebooting them. None of this replaces running more than one instance: a single instance in a single AZ is a single point of failure.

**Monitoring.** EC2 sends CPU, network, disk-I/O and status-check metrics to CloudWatch every 5 minutes for free, or every minute with **detailed monitoring** (paid). It can't see memory or filesystem usage, because those live inside your guest OS. Install the **CloudWatch agent** for those. See [Observability](16-observability.md).

## Scaling and placement

### Vertical vs horizontal scaling

Why would anyone need more than one EC2 instance? Because one machine, however large, has a ceiling. Even the biggest instances can't serve a million simultaneous users. They're also a single point of failure, and resizing one means a stop/start, which is downtime.

- **Vertical scaling (scaling up):** move to a bigger instance (`m7g.large` → `m7g.4xlarge`). Simple, needs no code changes, and works well for databases. But it has a hard limit, a reboot each time, and no redundancy.
- **Horizontal scaling (scaling out):** run **several copies** of the same application on several instances and spread requests among them with a **load balancer**. Practically unlimited, and naturally redundant. But it requires the stateless design described above.

```
                  ┌───────────────┐
  customers ────► │ Load balancer │
                  └──────┬────────┘
            ┌────────────┼────────────┐
            ▼            ▼            ▼
      ┌──────────┐ ┌──────────┐ ┌──────────┐
      │ web AZ-a │ │ web AZ-b │ │ web AZ-c │   ← identical, stateless, from one AMI
      └─────┬────┘ └─────┬────┘ └─────┬────┘
            └────────────┼────────────┘
                 S3 (photos) + database (orders)
```

> **Q&A — Scale up or scale out?**
>
> Scale **up** when the software can't be split (a traditional relational database primary, a legacy monolith that keeps state in memory) or when you're small and one instance is plenty. Scale **out** for stateless web and API tiers, workers and anything that must stay available when an instance dies. Most real systems do both: a scaled-out stateless tier in front of a scaled-up (plus replicated) database. **Auto Scaling groups** automate scaling out and in. They're covered in [Scaling and load balancing](17-scaling-and-load-balancing.md).

### Placement: close together or far apart?

Once you have several instances, *where* they physically sit becomes a trade-off:

- **Close together** (same AZ, same rack): the lowest network latency and highest bandwidth between them, but one power or network event can take them all down.
- **Far apart** (different racks, different AZs): an outage hits only some of them, but they talk to each other more slowly. Cross-AZ latency is typically single-digit milliseconds versus well under one millisecond within an AZ, and **cross-AZ data transfer is billed** in each direction.

There's no universally right answer. The default for availability is to **spread across at least two AZs**. Within an AZ, **placement groups** let you choose explicitly:

| Placement group | How instances are placed | Limits | Use for |
|---|---|---|---|
| **Cluster** | Packed close together in one AZ, on a high-bisection-bandwidth network segment | Single AZ. Launch all instances in one request, ideally of one type, to avoid capacity errors. | HPC, tightly coupled MPI jobs, distributed ML training with heavy inter-node traffic |
| **Partition** | Divided into logical partitions; no two partitions share racks | Up to 7 partitions per AZ; can span AZs | Large distributed and replicated systems (HDFS, Cassandra, Kafka) that need to know which nodes share a failure domain |
| **Spread** | Each instance on distinct hardware (its own rack) | Max 7 running instances per AZ per group | A small number of critical instances that must not fail together (for example 3 primary nodes) |

Partition placement exposes the partition number to the instance through metadata, so a topology-aware system like Cassandra can place replicas in different partitions.

**Tenancy** is a related choice. **Shared** (default) means your VM may share a host with other customers' VMs, isolated by Nitro. A **Dedicated Instance** runs on hardware dedicated to your account. A **Dedicated Host** gives you a whole physical server you can see and control, mainly for **bring-your-own-license** software licensed per socket or core (some Windows Server, SQL Server and Oracle licenses) or strict compliance rules. Both cost more. Most workloads don't need them.

**Capacity** isn't infinite either. A launch can fail with `InsufficientInstanceCapacity` when an AZ is short of a particular type. Mitigations: be flexible (several instance types and AZs in an Auto Scaling group), or reserve capacity ahead of time with an **On-Demand Capacity Reservation**. Separately, each account has **vCPU-based service quotas** per instance family group, and they start low on new accounts. Request increases in **Service Quotas** well before a big event like Mother's Day.

## Purchasing options: how you pay for EC2

The same `m7g.large` can cost very different amounts depending on how you buy it. At the time of writing:

| Option | Discount vs On-Demand | Commitment | Can AWS take it away? | Best for |
|---|---|---|---|---|
| **On-Demand** | none | None; per second | No | Spiky or unpredictable loads, short experiments, new workloads |
| **Savings Plans** | up to ~72% | $/hour of spend for 1 or 3 years | No | Steady baseline usage |
| **Reserved Instances (RIs)** | up to ~72% | A specific instance configuration for 1 or 3 years | No | Steady usage, older model (mostly replaced by Savings Plans) |
| **Spot Instances** | up to ~90% | None | **Yes, with a 2-minute warning** | Fault-tolerant, flexible work: batch, CI, rendering, stateless workers |
| **Dedicated Hosts / Instances** | Premium | Optional reservations | No | Licensing and compliance |
| **On-Demand Capacity Reservations** | none (combine with Savings Plans for a discount) | Pay while reserved, used or not | No | Guaranteeing capacity in an AZ for a known event |

### On-Demand

Pay per second while `running`, with no commitment. It's the most flexible and the most expensive. For illustration, a `t3.micro` in `us-east-1` is about $0.0104/hour at the time of writing, roughly $7.60/month if left on 24/7. Always check the [pricing page](https://aws.amazon.com/ec2/pricing/on-demand/) for current numbers.

### Savings Plans and Reserved Instances

Both trade commitment for discount. You promise to use something for 1 or 3 years, paid all upfront, partially upfront or monthly with no upfront payment. Longer terms and more upfront payment earn bigger discounts.

- **Compute Savings Plans**: commit to, say, $10/hour of compute spend. The discount applies automatically to **any** EC2 instance family, size, OS or Region, plus **Fargate** and **Lambda**. The most flexible, with discounts up to about 66%.
- **EC2 Instance Savings Plans**: commit to one instance **family in one Region** (for example M7g in us-east-1), with any size, OS or AZ. Up to about 72%.
- **Reserved Instances**: the older model, committing to a specific instance type, Region (or AZ), OS and tenancy. **Standard RIs** give the biggest discount and can be sold on the RI Marketplace. **Convertible RIs** can be exchanged for other types. A **zonal RI** also reserves capacity in that AZ.

> **Q&A — Reserved Instances or Savings Plans?**
>
> For new commitments, **Savings Plans** are almost always the better choice. They give similar discounts and the commitment is in dollars per hour, not a specific instance configuration, so you can change instance families, move Regions (Compute SP) or migrate to Fargate or Lambda and keep your discount. RIs still matter for services Savings Plans don't cover (RDS, ElastiCache, OpenSearch and Redshift have their own reservations) and when you need a zonal capacity reservation bundled with the discount. Either way, commit only to your **steady baseline**, the usage you'd have even on your quietest day. Cover the variable part with On-Demand or Spot.

### Spot Instances

**Spot Instances** use AWS's spare capacity at a steep discount. The price changes slowly with long-term supply and demand. Since 2017 there's no bidding war: you pay the current Spot price, and you can optionally set a maximum. The catch: when AWS needs the capacity back, it **interrupts** your instance (terminate, stop or hibernate) with a **two-minute warning**, delivered through instance metadata and EventBridge. It may also send an earlier **rebalance recommendation** when interruption risk rises.

How to use Spot well:

- Only for work that tolerates interruption: stateless web workers behind a load balancer, queue consumers, CI builds, batch jobs that checkpoint, big data and rendering.
- **Diversify.** Ask for many instance types across many AZs, and use the **price-capacity-optimized** allocation strategy in your Auto Scaling group or EC2 Fleet, so you draw from the deepest pools. Interruptions are much rarer when you're flexible.
- Handle the two-minute notice: stop taking new work, finish or checkpoint, deregister from the load balancer.
- Mix: a baseline of On-Demand (covered by Savings Plans) plus Spot for the rest.

> **Q&A — Spot or On-Demand?**
>
> Ask: "If this instance vanished with two minutes' notice, would anything bad happen?" If the answer is "another instance picks up the work" (a stateless web tier behind a load balancer, a worker reading from an SQS queue, a CI runner), Spot can save 60–90%. If the answer is "we lose data or the site goes down" (a single database, a stateful server, a long job with no checkpoints), use On-Demand, or fix the architecture first. Spot isn't a cheaper kind of hardware. It's the same hardware with a different contract.

### Free tier

Free-tier rules for EC2 changed in July 2025. Accounts created before then get 750 hours per month of an eligible micro instance for 12 months. Newer accounts get **credits** on a free plan instead, and certain small instance types are marked **"Free tier eligible"** in the launch wizard. Check the [Free Tier page](https://aws.amazon.com/free/) for what applies to your account, and set a budget alarm as described in [Cloud and AWS fundamentals](01-cloud-and-aws-fundamentals.md).

### The cost traps that actually bite

- **Forgotten instances.** The biggest one. A test `g5.xlarge` (GPU) left running over a holiday costs more than a year of a small web server. Tag everything with an owner and set budget alarms.
- **Stopped is not free.** EBS volumes and Elastic IPs keep billing while an instance is stopped.
- **Orphaned volumes and snapshots.** Terminating an instance deletes only volumes with `DeleteOnTermination=true`. Deregistering an AMI leaves its snapshots behind.
- **Public IPv4 addresses**, about $3.60/month each, add up across many instances. Put instances in private subnets behind a load balancer where possible.
- **Data transfer.** Inbound is free. Outbound to the internet and cross-AZ traffic are billed per GB. NAT gateway data processing is a notorious one (see [Networking and VPC](04-networking-vpc.md)).
- **Oversizing.** Instances sized "to be safe" and running at 5% CPU. Use Compute Optimizer.

## Where EC2 sits: IaaS and its neighbours

EC2 is the textbook **Infrastructure as a Service (IaaS)**: AWS gives you raw infrastructure (virtual hardware and networking), and everything above the hypervisor is yours. Compare **Platform as a Service (PaaS)**, where you hand over code and the platform runs it, and **Software as a Service (SaaS)**, where you just use finished software such as Gmail. Under the **shared responsibility model**, AWS secures the physical hosts, the Nitro hypervisor and the network. **You** patch the guest OS, configure firewalls, manage users, encrypt data and keep the app secure.

That burden is what the rest of Part II is about:

- **AWS Elastic Beanstalk** is a PaaS layered on EC2. You upload a Java, Python, Node.js, .NET, PHP, Ruby, Go or Docker app, and it creates the EC2 instances, load balancer, Auto Scaling group and monitoring for you. You can still see and tweak the underlying instances. It suits teams that want "Heroku on AWS" without learning every piece. It's a good stepping stone, though many teams outgrow it for containers or infrastructure as code.
- **Containers** ([next post](06-containers.md)) package your app with its dependencies so you ship a small image instead of a whole OS, and let ECS or EKS place them on instances, or on serverless **Fargate** with no instances at all.
- **Lambda** ([post 07](07-serverless-and-microservices.md)) removes the server entirely. You pay only while your code runs, and AWS handles OS patching and scaling.

With EC2 you pay for the instance's size and running time **whether or not it's doing useful work**. Turning instances off at night or downsizing them when traffic is low is your job, and so is OS patching. Serverless models move that work to AWS. The full "EC2 vs containers vs Lambda" decision guide is in [post 07](07-serverless-and-microservices.md).

### When to use EC2

EC2 can run practically anything, from a simple website to training a large language model on GPU clusters. It's the right choice when:

- **You need control of the OS**: custom kernels or kernel modules, specific drivers, unusual system software, root-level agents.
- **You're lifting and shifting** an existing application (often a monolith) from a data center with minimal changes.
- **Special hardware**: GPUs, AWS Trainium/Inferentia, FPGAs, huge memory (multiple TiB), local NVMe, bare metal.
- **Long-running, steady, heavy workloads** where an always-on, committed-use instance is cheaper than per-request serverless pricing.
- **Licensing** ties software to cores, sockets or dedicated hardware.
- **Stateful systems you run yourself**: self-managed databases, Kafka, Elasticsearch, game servers.
- **Underneath your containers** when you use the ECS or EKS EC2 launch types for cost or hardware control.

Choose something higher-level when you mostly want to run *your code* and don't care about the machine. Running a stateless web app on hand-managed EC2 instances in 2026 usually means doing work a managed service would do for you. That's fine for learning, and less fine at 3 a.m. when a disk fills up.

## Hands-on lab: launch, connect, image and clone a Crumb & Co. web server

You'll launch an Amazon Linux 2023 instance that serves a "Crumb & Co. orders" page with nginx. It will have **no SSH key and no port 22**, you'll connect with Session Manager, and it will use an IAM role and IMDSv2. Then you'll **bake an AMI** from it, launch a clone from that AMI, and drive EC2 from Python.

**Prerequisites:** an AWS account with an admin-capable IAM Identity Center user or IAM user (not root), AWS CLI v2 configured with a profile, Python 3.10+ with `boto3` installed (`pip install boto3`), and the [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) for the AWS CLI.

> 💸 **Cost:** `t3.micro` is free-tier eligible on many accounts. Otherwise two `t3.micro` instances for an hour cost about $0.02, plus public IPv4 at $0.005/hour each, plus a few cents of EBS and snapshot storage. **Do the Clean up step** or charges continue.

### Step 1: Set variables

```bash
export AWS_REGION=us-east-1
export AWS_PAGER=""           # don't open a pager for each command's output

# Your public IP, so only you can reach the web server
MY_IP=$(curl -s https://checkip.amazonaws.com)

# The default VPC and one of its subnets (default subnets assign public IPs)
VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text)
SUBNET_ID=$(aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=$VPC_ID Name=default-for-az,Values=true \
  --query 'Subnets[0].SubnetId' --output text)
echo "$VPC_ID $SUBNET_ID $MY_IP"
```

If `VPC_ID` prints `None`, your account has no default VPC. Create one with `aws ec2 create-default-vpc`.

### Step 2: Create a security group allowing HTTP from your IP only

```bash
SG_ID=$(aws ec2 create-security-group \
  --group-name crumb-web-sg \
  --description "Crumb and Co lab web server" \
  --vpc-id $VPC_ID --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --protocol tcp --port 80 --cidr ${MY_IP}/32
```

There's no rule for port 22. Session Manager doesn't need one.

### Step 3: Create an IAM role and instance profile for Session Manager

```bash
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name crumb-web-role \
  --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name crumb-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

aws iam create-instance-profile --instance-profile-name crumb-web-profile
aws iam add-role-to-instance-profile \
  --instance-profile-name crumb-web-profile --role-name crumb-web-role

sleep 15   # IAM is eventually consistent; give the new profile a moment to propagate
```

The trust policy says *who may assume* the role (the EC2 service). The attached managed policy says *what the role may do* (talk to Systems Manager).

### Step 4: Write the user data script

```bash
cat > user-data.sh <<'EOF'
#!/bin/bash
set -euxo pipefail
dnf install -y nginx

# Ask IMDSv2 which instance and AZ we are, to prove requests hit different machines later
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
IID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)

cat > /usr/share/nginx/html/index.html <<HTML
<h1>Crumb &amp; Co. cake orders</h1>
<p>Served by $IID in $AZ</p>
HTML

systemctl enable --now nginx
EOF
```

### Step 5: Launch the instance

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --iam-instance-profile Name=crumb-web-profile \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --user-data file://user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=crumb-web-1},{Key=project,Value=crumb-lab}]' \
  --query 'Instances[0].InstanceId' --output text)
echo $INSTANCE_ID

aws ec2 wait instance-running --instance-ids $INSTANCE_ID
aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].[State.Name,PublicIpAddress,Placement.AvailabilityZone]' \
  --output text
```

Notes:
- `resolve:ssm:` tells EC2 to look up the latest Amazon Linux 2023 AMI ID from AWS's public SSM parameter at launch, so there's no hard-coded AMI ID.
- No `--key-name`: this instance has no SSH key at all.
- Notice how fast `running` arrives. EC2 cloned a prepared disk image rather than installing an OS.

If the launch fails with an error saying the instance profile is invalid, IAM hasn't propagated yet. Wait 30 seconds and retry.

### Step 6: Test the web server

User data needs a minute or two to install nginx after the instance reaches `running`.

```bash
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
curl http://$PUBLIC_IP/
```

You should see the Crumb & Co. heading and the instance's ID and AZ.

### Step 7: Connect with Session Manager

```bash
aws ssm start-session --target $INSTANCE_ID
```

The SSM agent needs to register first. If you get "TargetNotConnected", wait a minute. Inside the session, explore:

```bash
whoami                                # ssm-user
sudo tail -n 20 /var/log/cloud-init-output.log   # your user data's output
nproc; free -m                        # 2 vCPUs, ~1 GiB RAM for t3.micro
lsblk                                 # root EBS volume appears as an NVMe device (Nitro)
curl -s http://169.254.169.254/latest/meta-data/instance-id   # fails: IMDSv1 is disabled
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/info
exit
```

The last command shows the instance profile in use. The temporary credentials an SDK would use live under `iam/security-credentials/crumb-web-role`, which is exactly why IMDSv2 matters.

### Step 8: Bake an AMI and launch a clone

```bash
AMI_ID=$(aws ec2 create-image --instance-id $INSTANCE_ID \
  --name "crumb-web-v1-$(date +%Y%m%d%H%M)" \
  --description "Crumb and Co web server with nginx" \
  --query ImageId --output text)
echo $AMI_ID
aws ec2 wait image-available --image-ids $AMI_ID    # a few minutes
```

By default `create-image` **reboots** the instance so the filesystem is consistent. `--no-reboot` avoids that, at the risk of an inconsistent image.

Launch a second instance from your own AMI. Its user data doesn't need to install nginx this time, because nginx is already on the disk. It only rewrites the page so you can tell the two apart:

```bash
cat > user-data-clone.sh <<'EOF'
#!/bin/bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
IID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
sed -i "s/Served by .* in/Served by $IID (clone) in/" /usr/share/nginx/html/index.html
EOF

CLONE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t3.micro \
  --subnet-id $SUBNET_ID --security-group-ids $SG_ID \
  --iam-instance-profile Name=crumb-web-profile \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --user-data file://user-data-clone.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=crumb-web-2},{Key=project,Value=crumb-lab}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids $CLONE_ID
CLONE_IP=$(aws ec2 describe-instances --instance-ids $CLONE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
sleep 30; curl http://$CLONE_IP/
```

The clone serves the page almost immediately: no package install. That's "baking" in action, and it's the building block of horizontal scaling. In [post 17](17-scaling-and-load-balancing.md) an Auto Scaling group launches these clones for you behind a load balancer.

### Step 9: Drive EC2 from Python with boto3

Save as `crumb_ec2.py`:

```python
"""List, stop and start the lab's instances by tag using boto3."""
import sys
import boto3

ec2 = boto3.client("ec2", region_name="us-east-1")


def lab_instances(states=("pending", "running", "stopping", "stopped")):
    """Return lab instances, following pagination like production code should."""
    paginator = ec2.get_paginator("describe_instances")
    pages = paginator.paginate(Filters=[
        {"Name": "tag:project", "Values": ["crumb-lab"]},
        {"Name": "instance-state-name", "Values": list(states)},
    ])
    for page in pages:
        for reservation in page["Reservations"]:
            yield from reservation["Instances"]


def show():
    for inst in lab_instances():
        name = next((t["Value"] for t in inst.get("Tags", []) if t["Key"] == "Name"), "-")
        print(f'{inst["InstanceId"]}  {name:12}  {inst["InstanceType"]:9}  '
              f'{inst["State"]["Name"]:9}  {inst.get("PublicIpAddress", "-")}')


def stop_all():
    ids = [i["InstanceId"] for i in lab_instances(states=("running",))]
    if ids:
        ec2.stop_instances(InstanceIds=ids)
        ec2.get_waiter("instance_stopped").wait(InstanceIds=ids)
        print("stopped:", ids)


def start_all():
    ids = [i["InstanceId"] for i in lab_instances(states=("stopped",))]
    if ids:
        ec2.start_instances(InstanceIds=ids)
        ec2.get_waiter("instance_running").wait(InstanceIds=ids)
        print("started:", ids)


if __name__ == "__main__":
    {"show": show, "stop": stop_all, "start": start_all}[sys.argv[1] if len(sys.argv) > 1 else "show"]()
```

```bash
python crumb_ec2.py show
python crumb_ec2.py stop     # observe: compute billing stops, EBS still bills
python crumb_ec2.py start
python crumb_ec2.py show     # the public IPs have changed: stop/start released them
```

Notice the public IP change after stop/start. That's exactly why production systems put a load balancer or DNS name in front instead of handing out instance IPs. This script is also a seed of the "stop dev instances every night" automation many teams run from a scheduled Lambda function.

### Step 10: Clean up

Run every command. Order matters: instances must be gone before the security group can be deleted.

```bash
# 1. Terminate both instances (their root EBS volumes are deleted with them)
aws ec2 terminate-instances --instance-ids $INSTANCE_ID $CLONE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID $CLONE_ID

# 2. Deregister the AMI, then delete its snapshot (deregistering does NOT delete it)
SNAP_ID=$(aws ec2 describe-images --image-ids $AMI_ID \
  --query 'Images[0].BlockDeviceMappings[0].Ebs.SnapshotId' --output text)
aws ec2 deregister-image --image-id $AMI_ID
aws ec2 delete-snapshot --snapshot-id $SNAP_ID

# 3. Security group
aws ec2 delete-security-group --group-id $SG_ID

# 4. IAM: unlink, then delete profile and role
aws iam remove-role-from-instance-profile \
  --instance-profile-name crumb-web-profile --role-name crumb-web-role
aws iam delete-instance-profile --instance-profile-name crumb-web-profile
aws iam detach-role-policy --role-name crumb-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name crumb-web-role

# 5. Verify nothing is left
python crumb_ec2.py show                   # prints nothing
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].VolumeId'             # unattached volumes still billing
```

Count how many commands that took, and how carefully they had to be ordered. Tracking and deleting everything by hand is exactly the problem [infrastructure as code](08-infrastructure-as-code.md) solves.

## Production practice

### Security checklist

- **No long-lived credentials on instances.** Use instance profiles. Scan AMIs and repos for stray access keys.
- **IMDSv2 required**, ideally enforced account-wide and with an SCP or IAM condition (`ec2:MetadataHttpTokens`).
- **No SSH from the internet.** Use Session Manager. If port 22 must exist, restrict it to specific sources.
- **Private subnets by default.** Only load balancers belong in public subnets. Instances reach the internet through a NAT gateway or, better, reach AWS services through VPC endpoints.
- **Security groups per tier**, referencing each other (for example, "the web tier may talk to the app tier on 8080") instead of IP ranges.
- **Encrypt EBS by default.** Turn on EBS encryption by default for the account and Region. It's free and has negligible performance cost on Nitro.
- **Patch.** Use **SSM Patch Manager**, or better, rebuild golden AMIs regularly with EC2 Image Builder and replace instances (immutable infrastructure).
- **Least-privilege roles.** One role per application, granting only the S3 prefixes and tables it needs.
- **Detect.** Turn on **GuardDuty** (it flags crypto-mining, credential exfiltration from IMDS and similar) and **AWS Config** rules (for example "instances must require IMDSv2"). See [Security in depth](18-security-in-depth.md).

### Reliability checklist

- At least **two instances in two AZs** behind a load balancer for anything user-facing.
- **Stateless** instances, so any one can be terminated at any time. Chaos-test this by actually terminating one.
- **Auto Scaling group** even for a single instance: with min=max=1, it replaces the instance if it fails.
- **Health checks** at the load balancer and in the Auto Scaling group.
- Instances launched from a **launch template** that references a versioned golden AMI.
- **Backups** of any EBS data that matters, via **AWS Backup** or Data Lifecycle Manager snapshot policies.

### Common mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Storing user uploads or sessions on the instance | Lost data on termination, sticky sessions, can't scale | S3, a database, ElastiCache |
| Hard-coding AMI IDs | Breaks in other Regions, misses security patches | SSM public parameters, launch templates |
| Access keys in `~/.aws/credentials` on the instance | Credential theft | Instance profile |
| Keeping one "pet" server and patching it by hand for years | Snowflake config nobody can rebuild | Golden AMIs + replace instances |
| A single huge instance | Single point of failure, expensive idle capacity | Scale out across AZs |
| T instances under constant load | Throttling (standard mode) or surprise surcharges (unlimited mode) | Use M or C |
| Building on an Apple Silicon Mac, deploying to x86 (or the reverse) | `exec format error` | Match architecture, or build multi-arch |
| Forgetting stopped instances, unattached volumes, old snapshots | A slowly growing bill | Tagging, budgets, cleanup automation |

## How EC2 connects to the rest of AWS

```mermaid
flowchart LR
    R53[Route 53] --> ALB[Application Load Balancer]
    ALB --> ASG[Auto Scaling group<br/>EC2 instances across AZs]
    ASG -->|instance profile| IAM[IAM role]
    ASG --> S3[(S3: cake photos)]
    ASG --> RDS[(RDS: orders)]
    ASG --> CW[CloudWatch metrics & logs]
    SSM[Systems Manager] -.->|Session Manager, patching| ASG
    AMI[Golden AMI<br/>EC2 Image Builder] -.->|launch template| ASG
```

- **IAM** ([post 02](02-iam.md)): roles and instance profiles give instances permissions.
- **EBS, EFS, S3** ([post 03](03-storage-s3-ebs-efs.md)): disks and storage.
- **VPC, security groups** ([post 04](04-networking-vpc.md)): where instances live and who can reach them.
- **ECS, EKS** ([post 06](06-containers.md)): run containers on fleets of EC2 instances.
- **Infrastructure as code** ([post 08](08-infrastructure-as-code.md)): define all of the above reproducibly instead of with the 25 CLI commands from the lab.
- **RDS** ([post 09](09-relational-databases-rds.md)): managed databases that run on EC2 underneath, so you don't have to.
- **CloudWatch** ([post 16](16-observability.md)): metrics, logs and alarms.
- **Auto Scaling and load balancing** ([post 17](17-scaling-and-load-balancing.md)): turn single instances into elastic, highly available fleets.

## References

- Amazon EC2 User Guide: [What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EC2 instance types](https://aws.amazon.com/ec2/instance-types/) and [instance type naming conventions](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html)
- [The AWS Nitro System](https://aws.amazon.com/ec2/nitro/) and the whitepaper [The Security Design of the AWS Nitro System](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.html)
- [Burstable performance instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html)
- [Amazon Machine Images (AMIs)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) and [Query for the latest Amazon Linux AMI IDs using Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-public-parameters-ami.html)
- [Run commands when you launch an EC2 instance with user data input](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Instance store temporary block storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)
- [Amazon EC2 instance state changes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html) and [Hibernate your instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html)
- [IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) and [Use the Instance Metadata Service (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Placement groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html)
- [Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/), [Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html), [Spot Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html) and [Spot Instance interruptions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html)
- [Status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) and [Automatic instance recovery](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-recover.html)
- [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [AWS Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
- Kleppmann, *Designing Data-Intensive Applications*, Chapter 1 ("Reliable, Scalable, and Maintainable Applications": scaling up vs scaling out, and hardware faults).
