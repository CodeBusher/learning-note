# Containers on AWS from Zero: Docker, ECR, ECS, Fargate and EKS

This post is for developers who can write an application but have never packaged one in a container or run one on AWS. We start with why virtual machines are a clumsy way to ship software, open up what a container really is inside the Linux kernel, and build images with Docker. Then we run them on AWS with **ECR** (image storage), **ECS** (AWS's own orchestrator), **Fargate** (serverless capacity) and **EKS** (managed Kubernetes). By the end you'll be able to containerize an app, deploy it as a self-healing ECS service, run one-off container jobs from Python, and make an informed ECS-vs-EKS and Fargate-vs-EC2 decision.

## TL;DR

- **A container is an ordinary Linux process with an isolated view of the system**: its own root filesystem, process tree, network stack and resource limits. The kernel provides this with **namespaces** (what the process can see) and **cgroups** (how much it can use). There's no guest OS, so containers start in milliseconds and are a fraction of a VM's size. The trade-off is that they share the host's kernel.
- **An image is a stack of read-only, content-addressed layers** plus metadata, built from a **Dockerfile** and stored in a **registry**. On AWS that's **Amazon ECR**. The same image runs identically on a laptop, a CI server and in production. That's the core promise: ship the app *with* its dependencies.
- **ECS** is AWS's own container orchestrator (not Kubernetes). You describe containers in a **task definition**, run them as **tasks**, and keep N copies alive with a **service**, which replaces failed tasks, rolls out new versions and plugs into load balancers and auto scaling. ECS's control plane costs nothing.
- **Fargate** runs tasks without any servers for you to manage. You pay per second for the vCPU and memory you request, and each task gets its own isolated micro-VM-level boundary. The **EC2 capacity** option runs tasks on instances you manage: cheaper at steady high utilization, and needed for GPUs, privileged containers or special hardware.
- **EKS** is managed **Kubernetes**: AWS runs the control plane (about $0.10/hour per cluster at the time of writing), and you run pods on managed node groups, Karpenter, Fargate or EKS Auto Mode. Choose it for Kubernetes portability, its ecosystem, or an existing Kubernetes skill set. Choose ECS for the simplest AWS-native path.
- **Production essentials:** small, non-root, multi-stage images pinned by digest. Scan in ECR. Separate the **task execution role** (pulls images, writes logs) from the **task role** (your app's AWS permissions). Health checks and deployment circuit breakers. Logs to CloudWatch. Build for the right CPU architecture (`arm64` vs `amd64`).

## The problem: shipping software on virtual machines is heavy

In [the EC2 post](05-compute-ec2.md) we scaled **Crumb & Co.**, a bakery that takes custom cake orders online, by baking a machine image and cloning instances from it. That works, but look at what each copy carries:

```
 What we want to ship         What we actually ship with a VM image
 ┌──────────────┐             ┌─────────────────────────────────────┐
 │ orders app   │             │ orders app                          │
 │ (~20 MB)     │             │ Python 3.12, Flask, gunicorn, libs  │
 └──────────────┘             │ full Linux userland, package manager│
                              │ kernel, init system, SSH, agents... │
                              │ (~2–8 GB, boots in 30–90 s)         │
                              └─────────────────────────────────────┘
```

Every copy of the app drags a whole operating system with it. Why not copy just the application? Because an application is never just its own files. It depends on a specific language runtime, shared libraries (`libssl`, `libpq`, `libjpeg` for resizing cake photos), configuration files and environment variables, all scattered across the filesystem. On a typical Linux machine, every app installs its executables into the same `/usr/bin` and its libraries into the same `/usr/lib`. Ask "which of these 2,000 files in `/usr/lib` does the orders app need?" and nobody knows for sure.

This causes the classic problems:

- **"It works on my machine."** The developer's laptop has `libjpeg` 9, the server has 8, and photo resizing silently breaks.
- **Dependency conflicts.** The orders app needs Python 3.12, the old invoicing script needs 3.8, and they share one `/usr/bin/python3`.
- **Slow, wasteful scaling.** Adding capacity means booting a whole VM, even when you only need a few hundred more megabytes for one more copy of a small service.
- **Low density.** Each VM reserves its own OS memory and CPU overhead. Ten small services means ten mostly-idle VMs.

**Containerization** solves this by packaging an application **together with its entire runtime filesystem**, everything except the kernel, into one portable unit that runs the same everywhere.

## Containers from zero

### The core idea: give each app its own root directory

Containers grew out of a very old Unix trick. In 1979, Unix Version 7 added the **`chroot`** ("change root") system call. It starts a process with a chosen directory as its `/`. If you run the orders app with `chroot /srv/orders`, then when the app opens `/usr/lib/libjpeg.so` it actually gets `/srv/orders/usr/lib/libjpeg.so`. The app believes `/srv/orders` is the root of the whole system.

That's the heart of it: **each app carries its own `/usr/bin`, `/usr/lib` and `/etc`**, so dependencies no longer collide, and you can ship the app by shipping its root directory. The recipient needs no setup.

But `chroot` alone is not a container. A chrooted process can still see every other process on the machine, share the host's network, use all the memory, and with root privileges, escape the chroot. Modern containers add two more kernel features.

### Namespaces: what a process can see

A **namespace** gives a process its own private copy of a global system resource. Linux has several kinds:

| Namespace | Isolates | Effect inside the container |
|---|---|---|
| **mount** (`mnt`) | The filesystem tree | Its own root filesystem and mounts (a more robust `chroot`, done with `pivot_root`) |
| **PID** | Process IDs | Sees only its own processes. The app is PID 1. |
| **network** (`net`) | Network interfaces, IPs, routes, ports | Its own `eth0`, IP address and port 8080, no clash with other containers |
| **UTS** | Hostname | Its own hostname |
| **IPC** | Shared memory, message queues | Can't touch other processes' IPC |
| **user** | User and group IDs | Can be "root" inside while mapped to an unprivileged user outside |
| **cgroup**, **time** | The cgroup view, clocks | Further isolation |

### Control groups: how much a process can use

**Control groups (cgroups)**, contributed to Linux by Google engineers in 2006–2008, limit and account for resources used by a group of processes: CPU time, memory, disk I/O and process count. If a container has a 512 MiB memory limit and tries to use more, the kernel's **OOM (out-of-memory) killer** kills it. That's the "exit code 137" you'll meet eventually. CPU limits are enforced by throttling: the container gets its share of CPU time per period and then waits.

On top of these, container runtimes drop most Linux **capabilities** (root's special powers), apply a **seccomp** filter blocking dangerous system calls, and often apply AppArmor or SELinux profiles.

### So what is a container?

Put together:

> A **container** is one or more ordinary Linux processes, started with their own namespaces (an isolated view of the filesystem, processes, network and hostname), constrained by cgroups (resource limits), and given a root filesystem unpacked from an **image**.

There's no hypervisor and no guest kernel. From the host's point of view, the orders app inside a container is just another process. You can see it with `ps` on the host. That's why containers start in milliseconds (starting a process, not booting an OS) and why dozens can share one machine.

```
          Virtual machines                         Containers
 ┌────────┐ ┌────────┐ ┌────────┐        ┌────────┐ ┌────────┐ ┌────────┐
 │ App A  │ │ App B  │ │ App C  │        │ App A  │ │ App B  │ │ App C  │
 │ Libs A │ │ Libs B │ │ Libs C │        │ Libs A │ │ Libs B │ │ Libs C │
 │Guest OS│ │Guest OS│ │Guest OS│        └────────┘ └────────┘ └────────┘
 │+kernel │ │+kernel │ │+kernel │        ┌──────────────────────────────┐
 └────────┘ └────────┘ └────────┘        │ Container runtime(containerd)│
 ┌──────────────────────────────┐        ├──────────────────────────────┤
 │          Hypervisor          │        │  Host OS + ONE shared kernel │
 ├──────────────────────────────┤        ├──────────────────────────────┤
 │           Hardware           │        │  Hardware (or a VM, e.g. EC2)│
 └──────────────────────────────┘        └──────────────────────────────┘
```

> **Q&A — Container or virtual machine?**
>
> | | **Virtual machine** | **Container** |
> |---|---|---|
> | Isolation boundary | Hypervisor + hardware virtualization | Kernel namespaces and cgroups |
> | Contains | Full OS **including its own kernel** | App + its userland files; **shares the host kernel** |
> | Typical size | Gigabytes | Megabytes to a few hundred MB |
> | Start time | Tens of seconds | Milliseconds to seconds |
> | Density per host | Tens | Hundreds |
> | Can run a different OS | Yes (Windows on a Linux host) | Must match the host kernel (Linux containers need a Linux kernel) |
> | Security isolation | Strong | Weaker: a kernel exploit can escape to the host |
>
> They're not rivals. They're usually **stacked**: containers run *inside* VMs. On AWS, ECS and EKS containers run on EC2 instances, and Fargate puts each task in its own VM-level isolation boundary. You get the VM's strong boundary between customers and the container's lightweight packaging within a workload.

### A short history

| Year | Milestone |
|---|---|
| 1979 | `chroot` in Unix V7 |
| 2000 | FreeBSD **jails**: chroot plus process and network isolation |
| 2004 | Solaris **Zones** |
| 2006–2008 | **cgroups** (from Google) and namespaces land in Linux. **LXC** combines them. |
| 2013 | **Docker** makes containers easy: a simple CLI, the **image** format and Docker Hub |
| 2014 | Google open-sources **Kubernetes**, based on its internal cluster manager **Borg**, which had run nearly everything at Google in containers for about a decade. AWS announces **ECS**. |
| 2015 | The **Open Container Initiative (OCI)** standardizes image and runtime formats |
| 2017–2018 | AWS launches **Fargate** and **EKS** |
| 2022 | Kubernetes 1.24 removes "dockershim". Clusters use **containerd** directly, and Docker-built images keep working because they're OCI images. |

### Docker and the pieces of the toolchain

**Docker** is the tool most people use to build and run containers on their own machine. It's several layers:

```
 docker CLI  ──REST──►  dockerd (Docker Engine)  ──►  containerd  ──►  runc
 (you type)             builds images (BuildKit),     manages images    creates the actual
                        networks, volumes             and containers    namespaces + cgroups
```

**containerd** is a standalone container runtime, used directly by Kubernetes and by Fargate. **runc** is the low-level OCI runtime that makes the kernel calls. Because everything speaks OCI, an image built with Docker runs under containerd, Podman, ECS, EKS or Lambda (which also accepts container images).

> **Q&A — Docker, containerd, Kubernetes: which is which?**
>
> **Docker** builds images and runs containers on *one* machine, for developers. **containerd** (and runc) is the engine that actually runs containers. Docker uses it internally, and so do Kubernetes nodes. **Kubernetes** (and ECS) is an **orchestrator**: it decides *which machine* in a fleet runs each container, keeps the right number running, restarts failures, connects them to load balancers and rolls out new versions. Docker is to Kubernetes roughly what a single truck is to a logistics company.

## Images: what you actually ship

### Layers and the union filesystem

An **image** is a read-only template for a container's filesystem plus metadata (which command to run, environment variables, the exposed port, the CPU architecture). Physically it's a **stack of layers**. Each layer is a tarball of filesystem changes: files added, modified or deleted.

```
 ┌──────────────────────────────┐  ← container's thin WRITABLE layer (discarded with the container)
 ├──────────────────────────────┤
 │ COPY app.py              4 KB │  ← read-only image layers
 │ RUN pip install ...     45 MB │
 │ COPY requirements.txt   1 KB  │
 │ python:3.12-slim base  ~120 MB│  (itself several layers: Debian, Python)
 └──────────────────────────────┘
```

At runtime a **union filesystem** (usually **overlayfs**) stacks the layers into one merged view and adds a thin **writable layer** on top. When the container modifies a file from a lower layer, the file is first copied up into the writable layer (**copy-on-write**). Consequences:

- **Layers are shared.** Twenty containers from the same image on one host share one copy of the read-only layers on disk and in the page cache.
- **Layers are content-addressed.** Each is identified by the SHA-256 digest of its content, so a registry stores and transfers each unique layer only once. A new version of your app that changes only `app.py` uploads and downloads only that 4 KB layer.
- **Containers are ephemeral.** When a container is deleted, its writable layer goes with it. Anything that must persist goes in a **volume** or, in the cloud, in S3 or a database. It's the same "stateless" rule as for EC2 instances, only stricter.
- **Deleting a file in a later layer doesn't shrink the image.** The file still exists in the earlier layer. Clean up in the *same* `RUN` that created the mess.

An image is described by a **manifest** (the list of layer digests plus a config). A multi-architecture image is an **image index** pointing to one manifest per platform (`linux/amd64`, `linux/arm64`). The runtime picks the right one automatically.

> **Q&A — Image or container?**
>
> An **image** is the read-only template, like a class in programming or an AMI for EC2. A **container** is a running (or stopped) instance of an image with its own writable layer, namespaces and limits, like an object or an EC2 instance. You build and push images. You run containers. One image can back thousands of containers at once.

### Writing a Dockerfile

A **Dockerfile** is the recipe for building an image. Here's Crumb & Co.'s orders service, a small Flask API:

```dockerfile
# syntax=docker/dockerfile:1
# Base image: Debian slim + Python
FROM python:3.12-slim

# Flush logs immediately so they reach CloudWatch; don't write .pyc files
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Create a non-root user (rarely changes, so this layer stays cached)
RUN useradd --create-home --uid 10001 appuser

# Dependencies first...
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ...code last (changes most often)
COPY app.py report.py ./

# Don't run as root
USER appuser
# Documentation only: the app listens on 8080
EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app:app"]
```

Docker only treats `#` as a comment at the **start of a line**. A trailing `# ...` after an instruction gets passed to the instruction as arguments.

The key instructions:

| Instruction | What it does |
|---|---|
| `FROM` | The base image to start from. Every image builds on another, down to `scratch` (empty). |
| `WORKDIR` | Sets the working directory for later instructions and for the container |
| `COPY` / `ADD` | Copies files from the **build context** (the folder you build from) into the image. Prefer `COPY`. `ADD` also fetches URLs and unpacks archives, which surprises people. |
| `RUN` | Runs a command **at build time** and saves the result as a new layer |
| `ENV` / `ARG` | Environment variable present at runtime / build-time-only variable |
| `USER` | Which user later instructions and the container run as |
| `EXPOSE` | Documents the listening port. It doesn't publish or open anything. |
| `CMD` / `ENTRYPOINT` | What runs when the container starts |

**Order matters because of the build cache.** Docker caches each layer and reuses it if the instruction *and everything before it* are unchanged. Copy `requirements.txt` and install dependencies **before** copying your source code. Then editing `app.py` rebuilds only the last layers, in seconds, instead of reinstalling every package. Copy everything first and every one-line code change triggers a full `pip install`.

Add a **`.dockerignore`** so the build context doesn't include `.git`, virtualenvs, local secrets (`.env`) or `node_modules`. Excluding them makes builds faster and keeps secrets out of images.

> **Q&A — CMD or ENTRYPOINT?**
>
> Both define what runs at start. **`ENTRYPOINT`** is the fixed executable. **`CMD`** supplies default arguments, or the whole command if there's no ENTRYPOINT. At run time, arguments after the image name (`docker run image ARGS`) or an ECS `command` override **replace `CMD`** but are appended to `ENTRYPOINT`. A common pattern is `ENTRYPOINT ["python", "-m", "crumb"]` + `CMD ["serve"]`, so `docker run crumb report` runs `python -m crumb report`.
>
> Always use the **exec form** (JSON array: `CMD ["gunicorn", ...]`), not the shell form (`CMD gunicorn ...`). The shell form runs your app under `/bin/sh -c`, so the shell becomes PID 1 and **doesn't forward SIGTERM** to your app. When ECS or Kubernetes stops the container, your app never gets the signal to shut down gracefully, and it's SIGKILLed after the timeout (30 seconds by default in ECS) mid-request.

### Multi-stage builds: small, clean images

Build tools (compilers, header files, dev dependencies) shouldn't ship to production. **Multi-stage builds** use one stage to build and copy only the results into a slim final stage:

```dockerfile
# Stage 1: build wheels with compilers available
FROM python:3.12 AS build
WORKDIR /src
COPY requirements.txt .
RUN pip wheel --wheel-dir /wheels -r requirements.txt

# Stage 2: runtime image, no compilers
FROM python:3.12-slim
COPY --from=build /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels
COPY app.py .
USER 10001
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

For compiled languages (Go, Rust, Java with jlink) the final stage can be tiny: a **distroless** image (just the runtime, no shell or package manager) or even `scratch`. Smaller images pull faster (which means faster scale-out), cost less to store, and have fewer packages for vulnerabilities to hide in. Be careful with **Alpine** for Python: it uses musl instead of glibc, so many prebuilt wheels don't apply and builds get slower. `-slim` Debian images are a safer default.

### Running containers locally

```bash
docker build -t crumb-orders:dev .
docker run --rm -p 8080:8080 -e SHOP_NAME="Crumb & Co." crumb-orders:dev
#          │     │             └ environment variable
#          │     └ publish: host port 8080 → container port 8080
#          └ delete the container when it exits
docker ps                     # running containers
docker logs <id>              # stdout/stderr
docker exec -it <id> sh       # a shell inside the running container's namespaces
docker run --rm hello-world   # the classic first container
```

Use `-v` to mount **volumes** (persistent or host directories) and `--memory`/`--cpus` to set cgroup limits.

### Registries, tags and digests

A **registry** stores and serves images. Images are named `registry/repository:tag`:

```
123456789012.dkr.ecr.us-east-1.amazonaws.com/crumb-orders:v1
└──────────────── registry ────────────────┘└ repository ┘└tag┘
```

- **Docker Hub** is the default public registry (`python:3.12-slim` means `docker.io/library/python:3.12-slim`). It rate-limits anonymous and free-account pulls, which can break production scale-out if your servers pull from it directly.
- **Amazon ECR Public** and its gallery at `gallery.ecr.aws` host public images, including official Docker images mirrored by AWS.
- **Amazon ECR (Elastic Container Registry)** private repositories are where your own images should live on AWS.

> **Q&A — Tag or digest?**
>
> A **tag** (`:v1`, `:latest`) is a movable, human-friendly label: anyone can push a different image under the same tag. A **digest** (`@sha256:9f86d0…`) is the hash of the image manifest. It's **immutable** and identifies exactly one image forever. In production, deploy a **specific version**: either unique tags (a version number or git commit SHA) with **tag immutability** enabled on the ECR repository, or digests. Never deploy `:latest`, because you can't tell what's running, and a restart can silently pull a different image than its neighbours run. ECS resolves the tag to a digest when a deployment starts, so all tasks in that deployment run the same image.

### Amazon ECR in depth

ECR is a managed, highly available OCI registry, storing image layers in S3 behind the scenes. Things a specialist uses:

- **Authentication is IAM.** `docker login` uses a 12-hour token from `aws ecr get-login-password`. ECS, EKS and Lambda pull using their IAM roles automatically.
- **Repository policies** (resource-based IAM policies) grant cross-account pulls, for example a central "images" account shared with dev, staging and prod accounts.
- **Image scanning.** *Basic* scanning checks OS packages for known CVEs on push. *Enhanced* scanning uses **Amazon Inspector** to scan OS and language packages continuously as new CVEs are published.
- **Lifecycle policies** expire old images automatically (for example "keep the last 30 tagged images, delete untagged after 7 days"). Without them, storage grows forever.
- **Tag immutability** stops anyone overwriting `v1.4.2`.
- **Encryption** at rest by default (AES-256), or with your own KMS key.
- **Replication** to other Regions and accounts, so each Region pulls locally.
- **Pull-through cache** rules mirror upstream registries (Docker Hub, ECR Public, GitHub Container Registry, Quay and others) into your ECR. That avoids rate limits and outages of third-party registries.

Pricing at the time of writing: storage per GB-month, plus data transfer out of the Region. Pulls within the same Region to AWS compute are free. Check [ECR pricing](https://aws.amazon.com/ecr/pricing/).

## Orchestration: running containers on a fleet

Running one container on your laptop is easy. Running Crumb & Co.'s orders API as 6 copies across 3 AZs, restarting them when they crash, replacing them one by one when you deploy a new version, scaling to 30 copies the week before Mother's Day, and wiring them to a load balancer? That needs a **container orchestrator**. An orchestrator:

- **schedules** containers onto machines with enough free CPU and memory;
- **reconciles** reality with a desired state ("6 copies of version v7"), restarting or replacing containers that die;
- **deploys** new versions safely (rolling updates, rollbacks);
- **connects** containers to load balancers, service discovery and secrets;
- **scales** the number of containers, and sometimes the machines, with load.

AWS gives you two orchestrators (**ECS** and **EKS**) and two kinds of capacity to run them on (**EC2** instances you manage, or serverless **Fargate**):

```
                    Orchestrator (control plane: decides what runs where)
                    ┌──────────────────────┬───────────────────────────┐
                    │  Amazon ECS          │  Amazon EKS               │
                    │  (AWS-native, free)  │  (managed Kubernetes)     │
 ┌──────────────────┼──────────────────────┼───────────────────────────┤
 │ Capacity: EC2    │ ECS on EC2           │ EKS with managed nodes /  │
 │ (you see the     │ (capacity providers, │ Karpenter / self-managed  │
 │  instances)      │  Managed Instances)  │ / Auto Mode               │
 ├──────────────────┼──────────────────────┼───────────────────────────┤
 │ Capacity: Fargate│ ECS on Fargate       │ EKS on Fargate            │
 │ (no instances)   │ (most common start)  │ (Fargate profiles)        │
 └──────────────────┴──────────────────────┴───────────────────────────┘
```

## Amazon ECS in depth

**Amazon Elastic Container Service (ECS)** is AWS's own orchestrator, launched in 2014 and used heavily inside Amazon. It isn't Kubernetes and has its own (simpler) concepts and API. But it runs **standard OCI/Docker container images**, so the same image works on ECS, EKS or your laptop. Its control plane is fully managed, deeply integrated with IAM, VPC, ELB and CloudWatch, and **free**: you pay only for the capacity your containers run on.

### The building blocks

```mermaid
flowchart TB
    subgraph Cluster["ECS cluster: crumb"]
      subgraph Svc["Service: crumb-orders (desired = 3)"]
        T1["Task (rev 7)<br/>container: web"]
        T2["Task (rev 7)<br/>container: web"]
        T3["Task (rev 7)<br/>container: web"]
      end
      J["Standalone task: nightly-report<br/>(runs, exits)"]
    end
    TD["Task definition crumb-orders:7<br/>image, cpu, memory, ports, roles, logs"] -.blueprint.-> T1 & T2 & T3
    ALB[Load balancer target group] --> T1 & T2 & T3
    ECR[(ECR image)] -.pulled by.-> T1
```

**Cluster.** A logical grouping of capacity and workloads, often one per environment or team (`crumb-prod`). A cluster has **capacity providers** that say *where* tasks can run:

- **`FARGATE`** and **`FARGATE_SPOT`**: serverless.
- **Auto Scaling group capacity providers**: EC2 instances you own, running the **ECS agent** (preinstalled on the **ECS-optimized AMI**). With **managed scaling**, ECS grows and shrinks the Auto Scaling group to fit the tasks.
- **ECS Managed Instances** (at the time of writing, a newer option): AWS provisions, patches and scales EC2 instances for you, while you still get to choose instance types, including GPUs.

**Task definition.** A versioned JSON **blueprint** for one or more containers that run together. Each registration creates a new immutable **revision** (`crumb-orders:1`, `:2`, …). Key fields:

| Field | Meaning |
|---|---|
| `family` | Name; revisions are numbered within it |
| `containerDefinitions[]` | One or more containers: `image`, `portMappings`, `environment`, `secrets` (from Secrets Manager or Parameter Store), `command`/`entryPoint` overrides, `healthCheck`, `essential` (if this one stops, the whole task stops), `logConfiguration`, `dependsOn` |
| `cpu`, `memory` | Task-level size (required on Fargate). For example `"256"` (0.25 vCPU) and `"512"` (MiB). |
| `networkMode` | `awsvpc` (each task gets its own ENI and private IP in your VPC; required on Fargate), or `bridge`/`host` on EC2 |
| `executionRoleArn` | Role **ECS itself** uses to pull the image from ECR, fetch secrets and write logs |
| `taskRoleArn` | Role **your application code** uses to call AWS (S3, DynamoDB…) |
| `runtimePlatform` | `cpuArchitecture` (`X86_64` or `ARM64`) and OS family |
| `ephemeralStorage` | Fargate scratch disk (20 GiB default, configurable up to 200 GiB) |

**Task.** A running **instantiation** of a task definition: one or more containers placed together on the same host, sharing a network namespace (they reach each other on `localhost`) and optionally volumes. A task is the unit of scheduling, the ECS equivalent of a Kubernetes **pod**. Multi-container tasks are how you add **sidecars**: a log router (FireLens), a proxy, a monitoring agent alongside the app. See [Resilience patterns](14-resilience-patterns.md) for the sidecar pattern.

**Service.** A long-running controller that keeps **`desiredCount`** tasks of a task definition running. It's what makes containers behave like a durable web tier:

- **Self-healing:** if a task crashes, fails its container health check or fails its load balancer health check, the service stops it and starts a replacement. If an AZ has trouble, it rebalances across the remaining AZs.
- **Load balancing:** registers each task's IP and port in an **Elastic Load Balancing target group**, and deregisters it (with connection draining) before stopping it.
- **Deployments:** changing the task definition revision triggers a **rolling update** governed by `minimumHealthyPercent` and `maximumPercent`. With desired=4, min=100% and max=200%, ECS starts 4 new tasks, waits until they're healthy, then stops the 4 old ones. The **deployment circuit breaker** detects a deployment whose tasks keep failing and **automatically rolls back** to the last working revision. At the time of writing, ECS also supports built-in **blue/green** deployments (shifting load-balancer traffic between old and new task sets, with bake time and lifecycle hooks), as well as CodeDeploy-driven blue/green.
- **Auto scaling:** **Service Auto Scaling** (through Application Auto Scaling) adjusts `desiredCount` with target tracking ("keep average CPU at 60%" or "1,000 requests per target"), step or scheduled policies. See [Scaling and load balancing](17-scaling-and-load-balancing.md).
- **Service discovery:** **ECS Service Connect** (or AWS Cloud Map DNS) lets services call each other by name, such as `http://orders:8080`, with retries and metrics.

A service uses the **REPLICA** strategy (spread N copies) or, on EC2 capacity only, **DAEMON** (exactly one task per container instance, for agents like log shippers).

**Standalone tasks.** You can also call `RunTask` directly to start tasks that run **to completion** and exit, with nothing restarting them. Use these for batch jobs, migrations and scheduled work. Combine with **EventBridge Scheduler** for cron-style jobs ("generate the bakers' daily order report at 5 a.m."). For large queue-driven batch workloads, **AWS Batch** schedules ECS or EKS tasks for you.

> **Q&A — Task definition, task or service?**
>
> | | **Task definition** | **Task** | **Service** |
> |---|---|---|---|
> | What it is | Versioned blueprint (JSON) | A running copy of the blueprint | A controller that keeps N tasks running |
> | Analogy | A recipe | One cake baked from it | A bakery shelf that's always restocked to 12 cakes |
> | Lifetime | Until deregistered | Until its essential container exits or it's stopped | Until you delete it |
> | If it dies | n/a | Stays dead (standalone) | Replaced automatically |
> | Use for | Every workload | Batch jobs, one-off scripts, scheduled jobs | Web servers, APIs, queue workers |
>
> Think of a service as "run forever, like an EC2 instance in an Auto Scaling group" and a standalone task as "run on demand and finish, a bit like a Lambda invocation but without its 15-minute limit".

> **Q&A — Task role or task execution role?**
>
> Two different principals need AWS permissions, at two different moments:
>
> | | **Task execution role** (`executionRoleArn`) | **Task role** (`taskRoleArn`) |
> |---|---|---|
> | Used by | The ECS agent / Fargate platform | **Your application code** inside the container |
> | When | Before and around your container: pulling the image, fetching `secrets`, sending logs | While your app runs: `boto3.client("s3").put_object(...)` |
> | Typical permissions | `AmazonECSTaskExecutionRolePolicy` (ECR pull, CloudWatch Logs write) + read on the specific secrets | Least privilege for the app, for example `s3:PutObject` on `crumb-photos/*` |
> | Missing it causes | `CannotPullContainerError`, `ResourceInitializationError` for secrets, no logs | `AccessDenied` / `NoCredentialsError` from your SDK |
>
> The task role's credentials reach the container through a credentials endpoint ECS injects (the `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` variable), which the SDK finds automatically. So, like EC2 instance profiles, there are **no keys in the image or environment**. On EC2 capacity, also block containers from reaching the *instance's* metadata service (IMDSv2 with hop limit 1, or `awsvpc` mode), so a container can't borrow the instance role.

### How ECS works under the hood

- **Scheduling.** When a task needs placing, ECS picks capacity that has enough free CPU, memory, ports and ENIs. On EC2 capacity you can steer it with **placement strategies** (`spread` across AZs or instances, `binpack` to fill instances tightly and save money, `random`) and **constraints** (`distinctInstance`, or `memberOf` with an expression like `attribute:ecs.instance-type =~ g5.*`). By default, service tasks are spread across AZs.
- **The agent.** On EC2 capacity, the **ECS container agent** on each instance registers it with the cluster, reports free resources and starts and stops containers. On Fargate, AWS runs the equivalent invisibly.
- **Networking.** In `awsvpc` mode each task gets its own **ENI**, so security groups apply per task, exactly like EC2 instances, and VPC Flow Logs show task traffic. On EC2 instances the number of ENIs per instance is limited. **ENI trunking** raises the per-instance task density on supported instance types.
- **Stopping.** ECS sends **SIGTERM** to each container, waits `stopTimeout` (30 s default; up to 120 s on Fargate), then sends SIGKILL. Handle SIGTERM: stop accepting requests, finish in-flight ones, close connections.
- **Health.** A container `healthCheck` runs a command inside the container. Load balancer health checks probe from outside. Either failing makes the service replace the task. Set a `healthCheckGracePeriodSeconds` for slow-starting apps, or they get killed before they're ready.
- **Debugging.** **ECS Exec** (`aws ecs execute-command`) opens a shell inside a running container through Systems Manager, the same mechanism as Session Manager on EC2, with no SSH and no open ports.

### Fargate: serverless capacity

**AWS Fargate** runs ECS tasks (and EKS pods) without you provisioning, patching or scaling any servers. You declare the task's CPU and memory, and AWS finds somewhere to run it.

- **Isolation:** each Fargate task runs in its own dedicated isolation boundary and **does not share a kernel, CPU, memory or ENI with other tasks**. That's VM-level isolation, stronger than containers sharing one EC2 host.
- **Sizes:** fixed CPU/memory combinations, from 0.25 vCPU with 0.5–2 GB up to 16 vCPU with up to 120 GB at the time of writing.
- **Pricing:** per second (1-minute minimum) for requested vCPU and GB of memory, from image-pull start until the task stops. In `us-east-1`, at the time of writing, roughly $0.0405 per vCPU-hour and $0.0044 per GB-hour on Linux/x86. ARM64 (Graviton) is about 20% cheaper. Compute Savings Plans apply.
- **Fargate Spot:** the same tasks on spare capacity at up to 70% off, interruptible with a **two-minute warning** (SIGTERM). Good for fault-tolerant workers. A common pattern runs a base of tasks on `FARGATE` and the rest on `FARGATE_SPOT` via a capacity provider strategy.
- **Limits:** no GPUs, no privileged containers or custom kernel modules, no host networking, no daemon tasks, and no instance store. Tasks must use `awsvpc`. Startup is slower than a warm EC2 host that already has the image, typically tens of seconds, because each task boots its own isolated environment and pulls the image. Smaller images help.

Fargate is the second of AWS's two flagship "serverless" compute services, alongside Lambda. "Serverless" here means you never see or manage servers and you pay for what your workload requests, not that no servers exist.

> **Q&A — Fargate or EC2 capacity?**
>
> | | **Fargate** | **EC2 (capacity providers / Managed Instances)** |
> |---|---|---|
> | Servers to manage | None | Instances: AMIs, patching, scaling (less with Managed Instances) |
> | Billing | Per task: vCPU + memory requested, per second | Per instance, whether or not it's full |
> | Cost at high, steady utilization | Higher per unit of compute | Lower, if you bin-pack well and use Savings Plans / Spot |
> | Isolation | Each task in its own VM-level boundary | Tasks share an instance's kernel |
> | GPUs, privileged mode, daemons, special instance types | No | Yes |
> | Scaling speed | Per task, no capacity planning | Must first add instances if the cluster is full |
> | Best for | Most web services and workers, small teams, spiky or uneven workloads | Large steady fleets, GPU/ML, heavy customization, maximum cost efficiency |
>
> Start with Fargate. Move a workload to EC2 capacity when a specific requirement (GPUs, cost at scale, host-level agents) justifies the operations work.

## Kubernetes and Amazon EKS

### Kubernetes in one sitting

**Kubernetes** (often "K8s") is the open-source orchestrator that grew out of Google's Borg, now maintained by the Cloud Native Computing Foundation. It's the industry-standard way to run containers across clouds and data centers, with a huge ecosystem of tools.

A Kubernetes **cluster** has two halves:

- The **control plane**: the **API server** (everything talks to it), **etcd** (a consistent key-value store holding the cluster's desired and current state), the **scheduler** (chooses a node for each pod) and **controller managers** (reconciliation loops).
- **Worker nodes** (EC2 instances on AWS), each running the **kubelet** (starts pods and reports status), **kube-proxy** or an equivalent (service networking) and a **container runtime** (containerd).

Its core objects, all declared as YAML and applied with `kubectl apply`:

| Object | What it is | Nearest ECS concept |
|---|---|---|
| **Pod** | One or more containers scheduled together, sharing network and volumes | Task |
| **Deployment** (→ ReplicaSet) | Keeps N pod replicas running and does rolling updates | Service |
| **Service** | Stable virtual IP/DNS name load-balancing across matching pods | Service Connect / target group |
| **Ingress** / Gateway | HTTP routing from outside into Services | ALB listener rules |
| **ConfigMap / Secret** | Configuration and sensitive values injected into pods | `environment` / `secrets` |
| **Namespace** | A virtual partition of the cluster for teams or apps | Separate clusters or services |
| **HorizontalPodAutoscaler** | Scales replicas on metrics | Service Auto Scaling |
| **Job / CronJob** | Run-to-completion and scheduled pods | Standalone task / EventBridge Scheduler |
| **DaemonSet** | One pod per node | DAEMON service |

A minimal Deployment for the orders service:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crumb-orders
spec:
  replicas: 3
  selector:
    matchLabels: { app: crumb-orders }
  template:
    metadata:
      labels: { app: crumb-orders }
    spec:
      serviceAccountName: crumb-orders        # mapped to an IAM role (see below)
      containers:
        - name: web
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/crumb-orders:v1
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits:   { memory: 512Mi }
          readinessProbe:
            httpGet: { path: /health, port: 8080 }
```

The central idea is the **reconciliation loop**. You declare desired state. Controllers continuously compare it with actual state and act to close the gap. Pod died? The ReplicaSet controller creates another. Node died? Its pods get rescheduled elsewhere. ECS services work on the same principle, but Kubernetes exposes it as an extensible platform. You can add your own object types (**Custom Resource Definitions**) and controllers (**operators**), which is how tools for databases, certificates, GitOps (Argo CD, Flux) and service meshes plug in.

### What EKS adds

**Amazon Elastic Kubernetes Service (EKS)** runs a **certified, upstream Kubernetes** control plane for you: API servers and etcd spread across three AZs, patched, backed up and scaled by AWS. You pay a per-cluster hourly fee (at the time of writing $0.10/hour, about $73/month, for versions in standard support, and more for versions in extended support) plus whatever the workers cost. Ordinary Kubernetes tools (`kubectl`, Helm, Argo CD) work unchanged.

You choose how the **data plane** (worker nodes) is run:

| Option | Who manages nodes | Notes |
|---|---|---|
| **Managed node groups** | AWS creates and updates an Auto Scaling group of EKS-optimized AMIs; you choose types | The common baseline |
| **Self-managed nodes** | You | Full control, full responsibility |
| **Karpenter** | An open-source autoscaler (originally from AWS) that launches right-sized EC2 instances directly for pending pods, mixing On-Demand and Spot | Faster and more efficient than the older Cluster Autoscaler |
| **EKS Auto Mode** | AWS manages compute (Karpenter-based), networking, storage and load-balancer controllers and patches nodes | Closest to "managed Kubernetes that just runs pods" |
| **Fargate profiles** | AWS; each pod runs on Fargate | No DaemonSets, no GPUs; simple isolation |

The AWS integrations a specialist must know:

- **Networking: the Amazon VPC CNI** gives every pod a real IP address from your VPC subnets, so pods are first-class on the network. The flip side is that large clusters can **exhaust subnet IPs**, so plan CIDRs (prefix delegation and secondary CIDRs help).
- **Load balancing: the AWS Load Balancer Controller** turns Kubernetes `Ingress` objects into ALBs and `Service type: LoadBalancer` into NLBs.
- **Pod permissions: EKS Pod Identity** (or the older **IRSA**, IAM Roles for Service Accounts) maps a Kubernetes service account to an IAM role, so each pod gets its own least-privilege AWS credentials. Don't rely on the node's instance role for app permissions.
- **Cluster access:** **access entries** map IAM principals to Kubernetes permissions (replacing the old `aws-auth` ConfigMap).
- **Upgrades.** Kubernetes ships about three minor versions a year. Each EKS version gets about 14 months of standard support, then paid extended support. **Planning regular control-plane, add-on and node upgrades is a real, recurring operational cost** of running Kubernetes.

> **Q&A — ECS task or Kubernetes pod?**
>
> They're the same idea: a group of co-scheduled containers sharing a network namespace and volumes, treated as one unit. Differences are mostly in the surrounding machinery. A pod is managed by Kubernetes controllers (Deployment, Job, DaemonSet) and described in YAML. A task is managed by the ECS scheduler and services and described in a task definition. On AWS both can get their own VPC IP address and security groups, and both get per-workload IAM roles (task role, Pod Identity).

### ECS or EKS?

> **Q&A — ECS or EKS?**
>
> | | **Amazon ECS** | **Amazon EKS** |
> |---|---|---|
> | Orchestrator | AWS-proprietary | Upstream Kubernetes |
> | Control-plane cost | Free | Per cluster per hour |
> | Learning curve | Small: a handful of concepts | Large: Kubernetes plus its AWS integrations |
> | AWS integration | Native and immediate (IAM, ALB, CloudWatch, Service Connect) | Through controllers and add-ons you install and upgrade |
> | Portability | AWS only (images are portable, definitions aren't) | Same manifests run on GKE, AKS, on-premises |
> | Ecosystem | AWS features | Huge open-source ecosystem (Helm, operators, Argo CD, service meshes) |
> | Upgrades | Managed transparently | Regular version upgrades are your job |
> | Choose when | You're all-in on AWS, want the least operations, small or medium platform team | You already know Kubernetes, need multi-cloud/hybrid, want the ecosystem, or run a large internal platform |
>
> A common pattern: startups and AWS-focused teams pick **ECS on Fargate** and never look back. Organizations with Kubernetes expertise or multi-cloud requirements pick **EKS**. Both are first-class. Don't choose Kubernetes for your résumé if a five-person team has to run it.

## Hands-on lab: containerize Crumb & Co.'s orders API and run it on ECS Fargate

You'll build an image, push it to ECR, run it as a self-healing **ECS service** on Fargate, watch it replace a killed task, roll out a new version, and launch a run-to-completion **standalone task** from Python.

**Prerequisites:** AWS CLI v2 configured with an admin-capable (non-root) identity, Docker Desktop (or another Docker engine) running, Python 3.10+ with `boto3`.

> 💸 **Cost:** Fargate isn't in the free tier. One 0.25 vCPU / 0.5 GB task costs about $0.012/hour, plus $0.005/hour for its public IPv4 address. ECR storage for a ~150 MB image is a few cents per month. Doing this lab in an hour and cleaning up costs well under $0.10. **Do the Clean up step.**

### Step 1: Write the app

Create a folder `crumb-orders/` with these files.

`requirements.txt`:

```text
flask==3.0.3
gunicorn==23.0.0
```

`app.py`:

```python
import os
import socket
from flask import Flask, jsonify

app = Flask(__name__)
VERSION = os.environ.get("APP_VERSION", "v1")

ORDERS = [
    {"id": 101, "cake": "lemon drizzle", "photo": "s3://crumb-photos/101.jpg", "status": "baking"},
    {"id": 102, "cake": "chocolate fudge", "photo": "s3://crumb-photos/102.jpg", "status": "ready"},
]


@app.get("/")
def orders():
    # hostname = the task's ID-like hostname, so you can see which copy answered
    return jsonify(shop="Crumb & Co.", version=VERSION, served_by=socket.gethostname(), orders=ORDERS)


@app.get("/health")
def health():
    return {"ok": True}
```

`report.py`, a batch job you'll run as a standalone task:

```python
import datetime
from app import ORDERS

ready = [o for o in ORDERS if o["status"] == "ready"]
print(f"{datetime.date.today()}: {len(ORDERS)} orders, {len(ready)} ready for pickup")
```

`.dockerignore`:

```text
.git
__pycache__
*.pyc
.venv
.env
```

And the `Dockerfile` from the [Writing a Dockerfile](#writing-a-dockerfile) section above.

### Step 2: Build and run locally

```bash
cd crumb-orders
# Fargate task below uses X86_64; on an Apple Silicon Mac, build for amd64 explicitly
docker build --platform linux/amd64 -t crumb-orders:v1 .
docker run --rm -d --name crumb -p 8080:8080 crumb-orders:v1
curl localhost:8080/        # JSON with served_by = the container ID
docker exec crumb whoami    # appuser, not root
docker stop crumb
```

Now edit `app.py` (change an order status) and rebuild. Watch the build output: the `pip install` step says `CACHED`, and only the `COPY app.py` layer rebuilds. That's layer ordering paying off.

If you skip `--platform` on an Apple Silicon Mac you build an `arm64` image, and an `X86_64` Fargate task fails with `exec format error`. Alternatively, keep `arm64` and set `cpuArchitecture` to `ARM64` in the task definition, which is cheaper on Fargate.

### Step 3: Push to ECR

```bash
export AWS_REGION=us-east-1
export AWS_PAGER=""
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

aws ecr create-repository --repository-name crumb-orders \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true

aws ecr get-login-password | docker login --username AWS --password-stdin $REGISTRY

docker tag crumb-orders:v1 $REGISTRY/crumb-orders:v1
docker push $REGISTRY/crumb-orders:v1

aws ecr describe-images --repository-name crumb-orders \
  --query 'imageDetails[].[imageTags[0],imageDigest,imageSizeInBytes]' --output table
```

Try pushing a different image as `v1` again: ECR refuses, because tags are immutable. After a minute, check the scan: `aws ecr describe-image-scan-findings --repository-name crumb-orders --image-id imageTag=v1`.

### Step 4: Create the task execution role, log group and security group

```bash
cat > ecs-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ecs-tasks.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF
aws iam create-role --role-name crumb-ecs-execution-role \
  --assume-role-policy-document file://ecs-trust.json
aws iam attach-role-policy --role-name crumb-ecs-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

aws logs create-log-group --log-group-name /ecs/crumb-orders
aws logs put-retention-policy --log-group-name /ecs/crumb-orders --retention-in-days 1

VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=default-for-az,Values=true \
  --query 'Subnets[0:2].SubnetId' --output text | tr '\t' ',')
MY_IP=$(curl -s https://checkip.amazonaws.com)
SG_ID=$(aws ec2 create-security-group --group-name crumb-orders-sg \
  --description "Crumb orders tasks" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 8080 --cidr ${MY_IP}/32
echo "$SUBNETS $SG_ID"
```

This app doesn't call AWS, so it needs no **task role**. If it wrote photos to S3, you'd create a second role (same trust policy) with S3 permissions and set `taskRoleArn`.

### Step 5: Register the task definition

```bash
cat > taskdef.json <<EOF
{
  "family": "crumb-orders",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::$ACCOUNT_ID:role/crumb-ecs-execution-role",
  "containerDefinitions": [{
    "name": "web",
    "image": "$REGISTRY/crumb-orders:v1",
    "essential": true,
    "portMappings": [{ "containerPort": 8080, "protocol": "tcp" }],
    "environment": [{ "name": "APP_VERSION", "value": "v1" }],
    "healthCheck": {
      "command": ["CMD-SHELL", "python -c \"import urllib.request; urllib.request.urlopen('http://localhost:8080/health')\" || exit 1"],
      "interval": 15, "timeout": 5, "retries": 3, "startPeriod": 10
    },
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/crumb-orders",
        "awslogs-region": "$AWS_REGION",
        "awslogs-stream-prefix": "web"
      }
    }
  }]
}
EOF
aws ecs register-task-definition --cli-input-json file://taskdef.json \
  --query 'taskDefinition.[family,revision]' --output text      # crumb-orders 1
```

### Step 6: Create a cluster and a service

```bash
aws ecs create-cluster --cluster-name crumb \
  --capacity-providers FARGATE FARGATE_SPOT

aws ecs create-service --cluster crumb --service-name crumb-orders \
  --task-definition crumb-orders \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNETS],securityGroups=[$SG_ID],assignPublicIp=ENABLED}" \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},maximumPercent=200,minimumHealthyPercent=100"

aws ecs wait services-stable --cluster crumb --services crumb-orders   # a minute or two
```

If `create-cluster` fails about a missing service-linked role (rare on first ECS use), run `aws iam create-service-linked-role --aws-service-name ecs.amazonaws.com` and retry.

Note `assignPublicIp=ENABLED`. It lets tasks in the default VPC's public subnets pull from ECR and lets you reach them directly. In production, tasks sit in **private subnets** behind an ALB and reach ECR through a NAT gateway or VPC endpoints (see [Networking and VPC](04-networking-vpc.md)).

### Step 7: Call the tasks

Each task has its own ENI and IP. Find them:

```bash
task_ips() {
  for T in $(aws ecs list-tasks --cluster crumb --service-name crumb-orders --query 'taskArns[]' --output text); do
    ENI=$(aws ecs describe-tasks --cluster crumb --tasks $T \
      --query "tasks[0].attachments[0].details[?name=='networkInterfaceId'].value" --output text)
    aws ec2 describe-network-interfaces --network-interface-ids $ENI \
      --query 'NetworkInterfaces[0].Association.PublicIp' --output text
  done
}
for IP in $(task_ips); do curl -s http://$IP:8080/ | python3 -m json.tool | head -5; done
aws logs tail /ecs/crumb-orders --since 10m
```

Two tasks with two different `served_by` hostnames and two different IPs. Clients shouldn't have to know task IPs, which change every time a task is replaced. In production a **load balancer** sits in front, and the service registers tasks in its target group automatically. That's covered in [post 17](17-scaling-and-load-balancing.md).

### Step 8: Watch self-healing

Kill one task, as if it had crashed:

```bash
VICTIM=$(aws ecs list-tasks --cluster crumb --service-name crumb-orders --query 'taskArns[0]' --output text)
aws ecs stop-task --cluster crumb --task $VICTIM --reason "chaos test"
sleep 20
aws ecs describe-services --cluster crumb --services crumb-orders \
  --query 'services[0].events[0:4].message' --output text
aws ecs list-tasks --cluster crumb --service-name crumb-orders
```

The service events show it noticed the running count dropped below desired and started a replacement. Nobody was paged.

### Step 9: Roll out version 2

```bash
sed -i.bak 's/"v1")/"v2")/' app.py          # change the default version string
docker build --platform linux/amd64 -t $REGISTRY/crumb-orders:v2 .
docker push $REGISTRY/crumb-orders:v2

sed -e 's/crumb-orders:v1/crumb-orders:v2/' -e 's/"value": "v1"/"value": "v2"/' taskdef.json > taskdef-v2.json
aws ecs register-task-definition --cli-input-json file://taskdef-v2.json \
  --query 'taskDefinition.revision' --output text    # 2

aws ecs update-service --cluster crumb --service crumb-orders --task-definition crumb-orders:2
aws ecs wait services-stable --cluster crumb --services crumb-orders
for IP in $(task_ips); do curl -s http://$IP:8080/ | grep -o '"version":"v[0-9]"'; done
```

During the rollout, ECS started two v2 tasks (up to `maximumPercent=200`), waited for them to pass health checks, then stopped the v1 tasks, without dropping below 100% healthy. Had v2 crashed on start, the circuit breaker would have rolled back to revision 1. To see this, try deploying a revision whose `command` is `["false"]`.

### Step 10: Run a one-off job from Python

A **standalone task** reuses the same image and task definition but overrides the command, runs to completion and stops. Save as `run_report.py`:

```python
"""Run the nightly report as a standalone ECS task and print its exit code."""
import sys
import boto3

ecs = boto3.client("ecs", region_name="us-east-1")
subnets, security_group = sys.argv[1].split(","), sys.argv[2]

resp = ecs.run_task(
    cluster="crumb",
    taskDefinition="crumb-orders",          # latest ACTIVE revision
    capacityProviderStrategy=[{"capacityProvider": "FARGATE_SPOT", "weight": 1}],  # batch job: Spot is fine
    networkConfiguration={"awsvpcConfiguration": {
        "subnets": subnets, "securityGroups": [security_group], "assignPublicIp": "ENABLED"}},
    overrides={"containerOverrides": [{"name": "web", "command": ["python", "report.py"]}]},
)
if resp["failures"]:
    sys.exit(f"failed to start: {resp['failures']}")

task_arn = resp["tasks"][0]["taskArn"]
print("started", task_arn.split("/")[-1])

ecs.get_waiter("tasks_stopped").wait(cluster="crumb", tasks=[task_arn])
task = ecs.describe_tasks(cluster="crumb", tasks=[task_arn])["tasks"][0]
container = task["containers"][0]
print("stopped:", task.get("stoppedReason"), "| exit code:", container.get("exitCode"))
```

```bash
python run_report.py "$SUBNETS" "$SG_ID"
aws logs tail /ecs/crumb-orders --since 5m | grep "ready for pickup"
```

Exit code 0 and a log line with the report. This exact pattern, `run_task` triggered on a schedule by EventBridge Scheduler, is how teams run cron jobs that are too long or too heavy for Lambda. The `tasks_stopped` waiter gives up after 10 minutes by default, so for longer jobs configure the waiter or poll yourself.

### Step 11: Clean up

```bash
# 1. Service: scale to zero, then delete
aws ecs update-service --cluster crumb --service crumb-orders --desired-count 0
aws ecs delete-service --cluster crumb --service crumb-orders --force
aws ecs wait services-inactive --cluster crumb --services crumb-orders

# 2. Cluster
aws ecs delete-cluster --cluster crumb

# 3. Task definitions: deregister (→ INACTIVE), then delete
aws ecs deregister-task-definition --task-definition crumb-orders:1 >/dev/null
aws ecs deregister-task-definition --task-definition crumb-orders:2 >/dev/null
aws ecs delete-task-definitions --task-definitions crumb-orders:1 crumb-orders:2

# 4. Images and repository
aws ecr delete-repository --repository-name crumb-orders --force

# 5. Logs, security group (retry after a minute if task ENIs are still detaching), IAM role
aws logs delete-log-group --log-group-name /ecs/crumb-orders
aws ec2 delete-security-group --group-id $SG_ID
aws iam detach-role-policy --role-name crumb-ecs-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name crumb-ecs-execution-role

# 6. Local images
docker rmi crumb-orders:v1 $REGISTRY/crumb-orders:v1 $REGISTRY/crumb-orders:v2
```

Again, a dozen interdependent resources created by hand and deleted in the right order. [Infrastructure as code](08-infrastructure-as-code.md) turns this into one `deploy` and one `destroy`.

## Production practice

### Image hygiene

- **Small, minimal bases** (`-slim`, distroless) and **multi-stage builds**. Fewer packages mean fewer CVEs and faster pulls.
- **Non-root `USER`**, a **read-only root filesystem** (`readonlyRootFilesystem: true` in ECS) with explicit writable volumes, and no unneeded Linux capabilities.
- **Pin versions**: base image tags (or digests), dependency versions in lock files. Rebuild regularly anyway to pick up security patches.
- **Immutable, unique tags** (git SHA) and **scanning** (ECR enhanced scanning with Inspector). Gate deployments on critical findings.
- **No secrets in images or plain environment variables.** Use ECS `secrets` from Secrets Manager or Parameter Store, or Kubernetes Secrets backed by them. Anything `COPY`'d or set with `ENV`/`ARG` is readable by anyone who can pull the image, and `docker history` shows it.
- **Match architecture** (`amd64`/`arm64`), or publish multi-arch images with `docker buildx build --platform linux/amd64,linux/arm64`. Graviton (ARM64) tasks and nodes are cheaper.

### Runtime and reliability

- **One main process per container**, logging to **stdout/stderr** (the `awslogs` driver or FireLens ships it). Don't write log files inside the container.
- **Handle SIGTERM** and keep shutdown under `stopTimeout`. Use exec-form `CMD`.
- **Set CPU and memory deliberately.** Too little memory means OOM kills (exit code 137). Too much means paying for idle capacity. Watch **Container Insights** metrics and right-size.
- **Health checks** with a grace period. **Deployment circuit breaker with rollback** on every service.
- **At least two tasks across at least two AZs** for anything user-facing.
- **Stateless containers.** Persist to S3, databases or EFS (ECS and EKS can mount EFS volumes).
- **Private subnets + VPC endpoints** for ECR (`ecr.api`, `ecr.dkr`), S3 (gateway endpoint, where the layers come from) and CloudWatch Logs. This avoids NAT gateway data charges on every image pull.
- Use a **pull-through cache** for public base images, so a Docker Hub rate limit or outage can't stop your scale-out.

### Cost

- ECS control plane: free. EKS: a fee per cluster, so avoid "one cluster per developer" sprawl.
- Fargate: size tasks tightly, use **ARM64**, put fault-tolerant work on **Fargate Spot**, and cover the baseline with **Compute Savings Plans**.
- EC2 capacity: **binpack** placement, managed scaling, Spot for the variable part. Watch cluster utilization: idle instances are pure waste.
- ECR: **lifecycle policies**, or old images accumulate forever.

### Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Shell-form `CMD`, or no SIGTERM handling | Requests dropped on every deploy; tasks take 30 s to stop | Exec form; handle SIGTERM |
| Building `arm64` on a Mac, running on `X86_64` | `exec format error` | `--platform`, or match `runtimePlatform` |
| Missing or misconfigured execution role | `CannotPullContainerError`, no logs | Attach `AmazonECSTaskExecutionRolePolicy`; check network path to ECR |
| App permissions put on the execution role | App gets `AccessDenied`, or the execution role is over-privileged | Put app permissions on the **task role** |
| Private subnet without NAT or VPC endpoints | Tasks stuck in `PENDING`, then fail to pull the image | Add ECR, S3 and Logs endpoints or a NAT gateway |
| Deploying `:latest` | Can't tell what's running; inconsistent tasks; no rollback target | Immutable, unique tags |
| Memory limit too low | Exit code 137, restart loops | Right-size from metrics |
| Health check too strict or with no grace period | Healthy-but-slow apps killed in a loop | `startPeriod` / `healthCheckGracePeriodSeconds` |
| Writing state to the container filesystem | Data lost on every deploy or restart | S3, databases, EFS |

## How containers connect to the rest of AWS

```mermaid
flowchart LR
    Dev[Developer / CI] -->|docker push| ECR[(Amazon ECR)]
    R53[Route 53] --> ALB[Application Load Balancer]
    ALB --> SVC[ECS service on Fargate<br/>tasks in private subnets, 3 AZs]
    ECR -.image pull via VPC endpoint.-> SVC
    SVC -->|task role| S3[(S3: cake photos)]
    SVC --> DB[(RDS / DynamoDB: orders)]
    SVC --> CW[CloudWatch Logs + Container Insights]
    SCHED[EventBridge Scheduler] -->|RunTask| JOB[Standalone task:<br/>nightly report]
    SM[Secrets Manager] -.secrets at start.-> SVC
```

- **EC2** ([post 05](05-compute-ec2.md)) is the capacity under ECS-on-EC2 and EKS nodes. Everything about instance types, Spot and AMIs applies.
- **IAM** ([post 02](02-iam.md)) provides execution roles, task roles and EKS Pod Identity.
- **VPC** ([post 04](04-networking-vpc.md)): `awsvpc`/VPC CNI give tasks and pods real VPC IPs and security groups. VPC endpoints keep image pulls private.
- **Lambda and microservices** ([post 07](07-serverless-and-microservices.md)): the other serverless compute option, the microservice architecture containers usually implement, and the full **EC2 vs containers vs Lambda** decision guide.
- **Infrastructure as code** ([post 08](08-infrastructure-as-code.md)): CDK's `ecs-patterns` constructs build an ALB + Fargate service in a few lines.
- **Messaging** ([post 13](13-messaging-and-events.md)): queue-driven ECS workers scaled on queue depth.
- **Resilience** ([post 14](14-resilience-patterns.md)): sidecar and ambassador containers inside a task.
- **Observability** ([post 16](16-observability.md)): logs, Container Insights, X-Ray/OpenTelemetry sidecars.
- **Scaling and load balancing** ([post 17](17-scaling-and-load-balancing.md)): target groups, Service Auto Scaling, Karpenter.

## References

- Docker docs: [Dockerfile reference](https://docs.docker.com/reference/dockerfile/), [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/), [Build cache](https://docs.docker.com/build/cache/)
- Open Container Initiative: [Image and runtime specifications](https://opencontainers.org/)
- Linux man pages: [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html), [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html)
- Amazon ECR User Guide: [What is Amazon ECR?](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html), [Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html), [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html), [Pull through cache](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html); [Amazon ECR Public Gallery](https://gallery.ecr.aws/)
- Amazon ECS Developer Guide: [What is Amazon ECS?](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html), [Task definition parameters](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html), [Amazon ECS services](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html), [Deployment circuit breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html), [Task IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html), [Task execution IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html), [ECS Exec](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-exec.html)
- [Amazon ECS best practices guide](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/intro.html)
- AWS Fargate: [Fargate for Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [Fargate task CPU and memory](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-tasks-services.html), [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- Amazon EKS User Guide: [What is Amazon EKS?](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html), [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html), [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html), [Kubernetes version lifecycle on EKS](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html); [Amazon EKS Best Practices Guide](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html)
- Kubernetes docs: [Concepts overview](https://kubernetes.io/docs/concepts/overview/) and [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- Verma et al., ["Large-scale cluster management at Google with Borg"](https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/), EuroSys 2015
- Richardson, *Microservices Patterns*, Chapter 12 ("Deploying microservices": the service-as-a-container and serverless deployment patterns)
