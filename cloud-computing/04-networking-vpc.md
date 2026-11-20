# Networking on AWS: IP, Subnets, Routing, NAT and the VPC from Zero

This post is for developers who can build an app but have never configured a network. We start with how two computers find each other (layers, IP addresses, CIDR, subnets, routing, NAT and DNS), using your home Wi-Fi as the lab, and then rebuild the same ideas inside AWS with a **VPC**: subnets, route tables, internet and NAT gateways, security groups, network ACLs, VPC endpoints, peering, Transit Gateway and Route 53. By the end you'll be able to read any AWS architecture diagram, design a production three-tier VPC with a sensible IP plan, debug "why can't this instance connect?", and avoid the networking line items that quietly dominate cloud bills.

## TL;DR

- A **VPC** is your private network inside an AWS region, defined by a CIDR block such as `10.0.0.0/16`. You carve it into **subnets**, each inside exactly one Availability Zone. AWS reserves 5 addresses in every subnet.
- Routing decides where packets go by **destination only**, using the **longest matching prefix**. A **public subnet** is simply one whose route table sends `0.0.0.0/0` to an **internet gateway**; a **private subnet** has no such route.
- Private instances reach the internet *outbound only* through a **NAT gateway** that lives in a public subnet. NAT gateways are per-AZ, charge by the hour *and* per GB processed, and are the most common surprise on AWS bills.
- **Security groups** are stateful, allow-only firewalls attached to network interfaces, and can reference other security groups; they're your main tool. **Network ACLs** are stateless, ordered allow/deny lists on subnets; use them sparingly as a coarse second layer.
- **VPC endpoints** keep AWS-service traffic off the internet: **gateway endpoints** (S3 and DynamoDB only, free, via route tables) and **interface endpoints** (PrivateLink ENIs, most services, hourly + per-GB).
- Connect VPCs with **peering** (1:1, non-transitive, no overlapping CIDRs) or a **Transit Gateway** (hub-and-spoke, transitive, paid per attachment and GB). Plan non-overlapping CIDRs from day one.
- The standard production layout: **public subnets** for load balancers and NAT gateways, **private subnets** for application servers, **isolated subnets** for databases, repeated across 2–3 AZs, with security groups chained tier to tier.

---

## The problem: how does anything find anything?

Take the running example of this series: **Crumb & Co.**, a bakery that takes custom cake orders online. Customers upload a photo of the cake they want and bakers see a list. Its first real architecture looks like this:

```
 Customers' browsers ──► crumbandco.com ──► two web servers (EC2) ──► database
                                                 │
                                                 └──► S3 (cake photos)
 Bakers' internal admin tool (EC2) ── must NOT be reachable from the internet,
                                      but must download software updates
```

Customers type a domain name. The web servers talk to the database. The admin tool must be invisible to the internet but still able to download updates. How do customers find the servers among millions of machines on the internet? How do the servers find the database? How do we hide the admin tool while letting it reach out?

At the level of your code, you use **application-layer** names: a domain name (`crumbandco.com`) in a browser, or a service endpoint and resource ARN in a boto3 call. Underneath, all of that has to become packets travelling between machines. To configure a VPC confidently, you need the layers underneath.

## Networking from zero

### Layers: who does what

Networking is organised as a stack of **layers**. Each layer solves one problem and relies on the layer below. The classic **OSI model** has seven layers; the model the internet actually uses, **TCP/IP**, has four. You only need the four:

| TCP/IP layer | OSI layers | Job | Examples | Addresses used |
|---|---|---|---|---|
| **Application** | 5–7 | What the programs are saying | HTTP, HTTPS (HTTP over TLS), DNS, SSH, PostgreSQL protocol | Domain names, URLs |
| **Transport** | 4 | Which program on the machine; reliable delivery or not | **TCP**, **UDP** | **Ports** (0–65535) |
| **Internet (network)** | 3 | Which machine, across many networks | **IP** (IPv4, IPv6), ICMP (ping) | **IP addresses** |
| **Link** | 1–2 | Moving bits to the next device on the same physical network | Ethernet, Wi-Fi | **MAC addresses** |

When your browser sends an HTTP request, each layer wraps the data from the layer above in its own header, like envelopes inside envelopes (**encapsulation**):

```
[ Ethernet/Wi-Fi header | IP header (src IP, dst IP) | TCP header (src port, dst port) | HTTP request ]
  link                    internet                     transport                          application
```

Routers along the way look at the **IP header** to decide where to send the packet next. The receiving machine's operating system uses the **TCP port** to hand the data to the right program (the web server listening on port 443, say). Only that program reads the **HTTP** part.

Most of this post is about the internet layer (IP addresses and routing) and the transport layer (ports), because that's what a VPC lets you configure. AWS operates the physical and link layers for you; you'll never see a cable.

> **Q&A — TCP or UDP?**
>
> Both carry data between programs, identified by ports. **TCP** sets up a connection (the three-way handshake: SYN, SYN-ACK, ACK), numbers every byte, retransmits lost packets and delivers data in order. HTTP/1.1, HTTP/2, SSH and database protocols use TCP. **UDP** just sends individual datagrams with no connection, ordering or retries: lower overhead and latency, but the application must cope with loss. DNS queries, video calls, online games and **QUIC** (the transport under HTTP/3) use UDP. In AWS firewall rules you'll choose `tcp`, `udp`, `icmp` or "all", plus a port range.

### Ports

An IP address identifies a machine (more precisely, a network interface). A **port** identifies a program on it. Servers listen on **well-known ports**: 22 (SSH), 53 (DNS), 80 (HTTP), 443 (HTTPS), 3306 (MySQL), 5432 (PostgreSQL), 6379 (Redis), 2049 (NFS). These are conventions, not laws: you can run a web server on port 8000.

The *client* side of a connection uses a temporary **ephemeral port** chosen by its operating system (Linux typically uses 32768–60999). A connection is identified by the **5-tuple**: protocol, source IP, source port, destination IP, destination port. Remember ephemeral ports; they're why network ACLs trip people up later.

### IP addresses

The **Internet Protocol (IP)** gives each network interface an address. An **IPv4** address is 32 bits, written as four 8-bit numbers (0–255) separated by dots: `192.168.10.2`. That gives 2³² ≈ 4.3 billion addresses, fewer than the number of devices on Earth. (**IPv6** addresses are 128 bits, written in hex like `2600:1f18:abcd::1`, and solve the shortage; AWS supports them, but IPv4 still dominates most VPC designs, so we focus on it.)

A machine gets its IP address either by **manual configuration** or automatically from a **DHCP** (Dynamic Host Configuration Protocol) server. At home, your Wi-Fi router runs a DHCP server: when your laptop joins, it asks for an address and the router hands out, say, `192.168.10.2`, and remembers it's taken. Your iPad gets `192.168.10.3`. Your robot vacuum gets `.4`.

### CIDR: describing a range of addresses

Notice the pattern: everything at home starts with `192.168.10.`, and the router itself is usually `192.168.10.1`. Devices on the same local network share a **prefix**. The standard way to write a prefix is **CIDR notation** (Classless Inter-Domain Routing): an address, a slash, and the number of leading bits that are fixed.

`192.168.10.0/24` means "the first 24 bits are fixed; the remaining 8 bits vary":

```
192      .168      .10       .0
11000000 .10101000 .00001010 .00000000
└──────────── 24 fixed bits ──────────┘└ 8 free bits ┘  → 2^8 = 256 addresses: 192.168.10.0 – 192.168.10.255
```

The number after the slash is also called the **prefix length** or **subnet mask** (the older dotted form of `/24` is `255.255.255.0`). Fewer fixed bits means a bigger range:

| CIDR | Free bits | Addresses | Example range |
|---|---|---|---|
| `/32` | 0 | 1 | exactly `10.0.0.5` |
| `/28` | 4 | 16 | `10.0.0.0` – `10.0.0.15` |
| `/24` | 8 | 256 | `10.0.1.0` – `10.0.1.255` |
| `/20` | 12 | 4,096 | `10.0.16.0` – `10.0.31.255` |
| `/16` | 16 | 65,536 | `10.0.0.0` – `10.0.255.255` |
| `/8` | 24 | 16,777,216 | `10.0.0.0` – `10.255.255.255` |
| `/0` | 32 | all of them | `0.0.0.0/0` = "any IPv4 address" |

A quick way to compute: addresses = 2^(32 − prefix). And a CIDR block must start on a multiple of its size: `192.168.16.0/20` is valid (it covers `192.168.16.0`–`192.168.31.255`), while `192.168.20.0/20` isn't a proper block start, because 20 isn't a multiple of 16 in the third octet.

So if a home network needs more than ~250 devices, you shorten the prefix: a `/20` gives 4,096 addresses. Network engineers size a prefix by estimating the maximum number of devices plus growth. In a traditional network, the first address (network address) and the last (broadcast address) aren't usable by hosts, so a `/24` holds 254 devices. In AWS, as we'll see, five are reserved.

### Subnets and the router

A **subnet** (sub-network) is a range of addresses, written in CIDR, whose devices can reach each other directly on the same local network. A **router** connects subnets to other networks and forwards packets between them.

Inside one subnet, delivery doesn't need routing at all. When your laptop (`.2`) sends to your iPad (`.3`), it sees that `.3` is in its own `/24`, uses **ARP** (Address Resolution Protocol) to find the iPad's hardware **MAC address**, and sends the frame over the local network. Your home "router" is actually several devices in one box: a **switch** (or Wi-Fi access point) that delivers frames inside the subnet, a **router** that forwards to other networks, plus a DHCP server, usually a DNS forwarder, a **NAT** function and a firewall.

When the destination is *outside* the subnet, the laptop sends the packet to its **default gateway** (the router's address, `192.168.10.1`), and the router consults its **routing table**: a list of destination prefixes and where to send matching packets.

```
Home router's routing table (simplified)
Destination         Next hop / interface
192.168.10.0/24     local Wi-Fi/LAN interface     ← my own subnet: deliver directly
0.0.0.0/0           ISP's router, via WAN port     ← everything else ("default route")
```

Two rules define how every router, including AWS's, picks a route:

1. **Routing looks at the destination address.** (The source is used for replies, not for choosing the route.)
2. **The most specific match wins** (**longest prefix match**). A packet to `192.168.10.7` matches both `192.168.10.0/24` and `0.0.0.0/0`; the `/24` is more specific, so it's delivered locally. `0.0.0.0/0` is the catch-all, like the `default` branch of a `switch` statement.

### The internet: subnets all the way down

The **internet** is a huge number of networks connected by routers. Your home network is one; a university campus is another; they're joined through routers run by **ISPs** (Internet Service Providers) and backbone carriers, which exchange routes with each other using **BGP** (Border Gateway Protocol). A packet from your laptop to a campus laptop goes laptop → home router → ISP routers → … → campus router → campus laptop, each router choosing the next hop by longest prefix match.

### Private addresses: why your laptop and mine can both be 192.168.10.2

With only ~4.3 billion IPv4 addresses, not every device can have a globally unique one. And it doesn't need one. Think of postal addresses: "4 Main Street" exists in thousands of towns, yet mail arrives, because the address also says *which town*. The town name must be unique; the street address only has to be unique within the town.

IPv4 does the same thing. **RFC 1918** sets aside three ranges as **private addresses**. Anyone may use them inside their own network, and they're never routed on the public internet:

| Private range | CIDR | Size |
|---|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | 16.7 million |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | 1 million |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | 65,536 |

Every home network can use `192.168.x.x` without conflict, because those addresses never leave the home. **Public addresses**, by contrast, are globally unique, allocated through regional internet registries to ISPs and companies, and they cost money. So a typical home router has two addresses: a **private** one on the inside (`192.168.10.1`) and a **public** one on the outside (say `15.12.3.2`) given by the ISP.

Two consequences follow immediately:

- A device with only a private address **can't be reached from the internet**. A packet addressed to `192.168.10.2` could mean any of millions of devices; internet routers drop it. If you want a machine to be reachable from outside, it needs a public address (or something in front of it that has one).
- That's also a security property: attackers on the internet can't address your laptop directly.

But then: when your laptop requests a page from Amazon's servers, how does the reply find its way back to a private address?

### NAT: sharing one public address

Follow a request from your laptop to a web server at public address `52.94.236.248` (you can look up a site's addresses with `dig amazon.com`):

1. Laptop builds a packet: source `192.168.10.2:51514`, destination `52.94.236.248:443`.
2. It's not on the local subnet, so the laptop sends it to the router.
3. The router forwards it toward the internet, hop by hop, to the server.
4. The server replies by swapping source and destination: destination `192.168.10.2:51514`. That's a private address. Internet routers can't deliver it.

**NAT (Network Address Translation)** fixes step 4. The router rewrites packets as they leave and remembers what it did. Specifically, home routers do **PAT/NAPT** (port address translation), which rewrites both the address and the port:

```
Outbound, at the router:
  before:  src 192.168.10.2:51514   →  dst 52.94.236.248:443
  after:   src 15.12.3.2:40001      →  dst 52.94.236.248:443
  NAT table entry: 15.12.3.2:40001 ⇄ 192.168.10.2:51514 (talking to 52.94.236.248:443)

Inbound reply, at the router:
  arrives: src 52.94.236.248:443    →  dst 15.12.3.2:40001
  lookup:  40001 → 192.168.10.2:51514
  rewrite: src 52.94.236.248:443    →  dst 192.168.10.2:51514   → delivered to the laptop
```

The rewritten **source port** (40001 here) works as a token: it identifies which conversation, and therefore which inside device, a reply belongs to. Thousands of devices can share one public IP, each conversation getting a distinct port.

NAT doesn't break the "invisible from the internet" property. Internet hosts can **reply** to conversations your devices start, but they can't **start** one: a packet arriving at `15.12.3.2:40002` with no matching NAT table entry has nowhere to go and is dropped. An attacker would have to guess an active port *and* send from exactly the right remote address and port. NAT isn't a firewall in the strict sense, but it gives this one-way property as a side effect.

Remember this shape; it reappears in AWS almost unchanged: **private devices + a NAT device that has a public address = outbound-only internet access.**

### DNS: names to addresses

People remember `crumbandco.com`, not `52.94.236.248`. **DNS (Domain Name System)** is the internet's distributed phone book that maps names to records such as IP addresses. A lookup works like this:

```mermaid
sequenceDiagram
    participant B as Browser / OS
    participant R as Recursive resolver<br/>(ISP, 8.8.8.8, or AWS's in a VPC)
    participant Root as Root servers
    participant TLD as .com TLD servers
    participant Auth as Authoritative servers<br/>for crumbandco.com (e.g. Route 53)
    B->>R: A record for www.crumbandco.com?
    R->>Root: www.crumbandco.com?
    Root-->>R: ask the .com servers
    R->>TLD: www.crumbandco.com?
    TLD-->>R: ask ns-123.awsdns-45.com (crumbandco.com's name servers)
    R->>Auth: www.crumbandco.com?
    Auth-->>R: A 52.94.236.248, TTL 300
    R-->>B: 52.94.236.248 (cached for 300 s)
```

- A **recursive resolver** does the legwork and caches answers. Your home router usually forwards DNS queries to the ISP's resolver.
- **Authoritative name servers** hold the real records for a domain (a **zone**). For domains hosted on AWS, that's **Route 53**.
- Every record has a **TTL** (time to live), how long resolvers may cache it. Long TTLs mean fewer queries and slower change propagation.

Common record types: **A** (name → IPv4), **AAAA** (name → IPv6), **CNAME** (name → another name), **MX** (mail servers), **TXT** (arbitrary text, used for domain verification and email security), **NS** (which name servers are authoritative), **SOA** (zone metadata).

Now you have every concept a VPC uses. Time to build one.

---

## Amazon VPC: your own network inside AWS

### What a VPC is

An **Amazon VPC (Virtual Private Cloud)** is a logically isolated virtual network in one AWS region that you define: its IP ranges, subnets, routing, gateways and firewalls. Resources you launch into it (EC2 instances, RDS databases, Lambda functions configured for VPC access, load balancers, EKS pods) get private IP addresses from your ranges.

It's "virtual" because there are no physical routers or cables for you to manage. Under the hood, AWS's network virtualisation (on modern instances, the **Nitro** system's network card) encapsulates your packets and enforces your VPC's rules in software and dedicated hardware on every host. Two customers' VPCs can use exactly the same `10.0.0.0/16` without ever seeing each other.

The pieces, mapped to the home network:

| Home network | AWS VPC equivalent |
|---|---|
| The whole home network's address range | The **VPC CIDR block** |
| A LAN segment | A **subnet** (in one AZ) |
| The router's routing table | **Route tables** (you can have several) |
| The router's link to the ISP | **Internet gateway** |
| The router's NAT function | **NAT gateway** |
| DHCP server | Built in (and **DHCP option sets**) |
| DNS forwarder | **Amazon Route 53 Resolver** (`AmazonProvidedDNS`) |
| Firewall on each device | **Security groups** |
| Firewall rules at the router | **Network ACLs** |
| Network card | **Elastic network interface (ENI)** |

Every account has a **default VPC** in each region (`172.31.0.0/16`, a public `/20` subnet in each AZ, an internet gateway already attached), so beginners can launch instances without networking knowledge. It's convenient for experiments; for real workloads, create your own VPC with private subnets.

### CIDR blocks for the VPC

When you create a VPC you give it an IPv4 CIDR block between `/16` (65,536 addresses) and `/28` (16 addresses). Use private RFC 1918 ranges. You can add **secondary CIDR blocks** later (up to five by default) and optionally an IPv6 `/56` block.

Pick the range carefully; it's hard to change and it will matter later:

- **Don't overlap** with other VPCs you may connect (peering and Transit Gateway refuse or misroute overlapping ranges), your office network, or a VPN range.
- **Don't use `172.17.0.0/16`**, Docker's default bridge network, or you'll get mysterious failures on hosts that run Docker.
- **Leave room**: a `/16` per VPC is common, carved into subnets by tier and AZ.

Larger organisations allocate VPC ranges centrally (with a spreadsheet or **Amazon VPC IPAM**) so that every VPC in every account and region is unique.

### Subnets and Availability Zones

A **subnet** is a range within the VPC's CIDR, and **each subnet lives in exactly one Availability Zone**. You can't stretch a subnet across AZs. High availability therefore means *one subnet per tier per AZ*: if `us-east-1a` has a bad day, the copies in `us-east-1b` keep serving.

**AWS reserves five addresses in every subnet.** For `10.0.1.0/24`:

| Address | Reserved for |
|---|---|
| `10.0.1.0` | Network address |
| `10.0.1.1` | The **VPC router** for this subnet |
| `10.0.1.2` | The Amazon DNS server (strictly, VPC base + 2; AWS reserves +2 in every subnet) |
| `10.0.1.3` | Reserved for future use |
| `10.0.1.255` | Network broadcast address (VPCs don't support broadcast, but it's reserved) |

So a `/24` gives 251 usable addresses and the smallest subnet, a `/28`, gives 11. Size subnets for growth: in particular, Lambda functions in a VPC, EKS pods (one IP per pod with the default AWS VPC CNI) and load balancers that scale out all consume IPs.

Each subnet also has an **auto-assign public IPv4 address** setting: if on, instances launched there get a public IP by default.

### The VPC router and route tables

Every VPC has an implicit **router** that you never see as a device; you configure it through **route tables**. A route table is a list of routes: **destination** (a CIDR or a managed **prefix list**) → **target** (where to send it).

- Every route table automatically contains a **local route** for the VPC's CIDR (e.g. `10.0.0.0/16 → local`). This is why **all subnets in a VPC can reach each other by default**, across AZs, without any configuration. You can't delete it.
- Each subnet is **associated with exactly one route table**. A route table can serve many subnets.
- The VPC comes with a **main route table**; subnets without an explicit association use it. Best practice: leave the main route table with only the local route (so new subnets are private by default) and create explicit route tables for anything that needs more.
- Routes are chosen by **longest prefix match** on the destination.

Possible targets include: `local`, an **internet gateway** (`igw-…`), a **NAT gateway** (`nat-…`), a **gateway VPC endpoint** (`vpce-…`), a **VPC peering connection** (`pcx-…`), a **Transit Gateway** (`tgw-…`), a **virtual private gateway** for VPN/Direct Connect (`vgw-…`), a network interface (`eni-…`, e.g. a firewall appliance), an **egress-only internet gateway** for IPv6, and a **Gateway Load Balancer endpoint**.

### Internet gateway

An **internet gateway (IGW)** connects a VPC to the internet. It's attached to the **VPC** (one IGW per VPC), not to a subnet, and it's horizontally scaled, redundant and highly available by design. There's no bandwidth limit to manage, and the IGW itself has no hourly charge.

For an instance to talk to the internet through it, three things must be true:

1. The instance's subnet route table has a route `0.0.0.0/0 → igw-…`.
2. The instance has a **public IPv4 address** (or an Elastic IP), or an IPv6 address.
3. Security groups and network ACLs allow the traffic.

Here's the part that surprises people: **the instance's operating system never sees its public IP.** Run `ip addr` on an EC2 instance with a public IP, and you'll only see the private one, e.g. `10.0.0.25`. The internet gateway performs **one-to-one NAT**: outbound packets from `10.0.0.25` get their source rewritten to the public IP `54.210.1.9`, and inbound packets to `54.210.1.9` are rewritten to `10.0.0.25`. Unlike home NAT, it's a fixed 1:1 mapping, so inbound connections work too (subject to firewalls).

### Public and private subnets

The AWS definitions are precise and worth memorising:

- A **public subnet** has a route to an internet gateway in its route table.
- A **private subnet** has no direct route to an internet gateway. (It may have a route to a NAT gateway.)
- An **isolated subnet** (an informal but widely used term; the CDK calls them `PRIVATE_ISOLATED`) has no route to the internet at all, in either direction.

"Public" is a property of the **route table**, not of a checkbox on the subnet. A subnet becomes public the moment its route table gets an IGW route.

> **Q&A — What actually makes a subnet "public"?**
>
> Only the route `0.0.0.0/0 → internet gateway` in its route table. The "auto-assign public IPv4" setting doesn't make a subnet public (an instance with a public IP in a subnet without an IGW route still can't reach the internet), and the subnet's name certainly doesn't. Conversely, an instance in a public subnet with *no* public IP can't reach the internet either: it has a route out, but the IGW has no public address to translate it to. Both pieces are needed: a route **and** a public address. For a private instance, the NAT gateway supplies the public address on its behalf.

### Public IP addresses, Elastic IPs and their cost

- A **private IPv4 address** is assigned to every network interface from its subnet's range. It stays for the life of the interface.
- An **auto-assigned public IPv4 address** comes from Amazon's pool when an instance launches (if enabled). It's **released when the instance stops** or terminates; after a start you get a different one.
- An **Elastic IP (EIP)** is a static public IPv4 address allocated to your account. You associate it with an instance or network interface and can move it to another, so the address survives stops and replacements.

**Since February 2024, AWS charges for every public IPv4 address**, auto-assigned or Elastic, attached or idle: at the time of writing, $0.005 per hour (about $3.60 a month) each. IPv4 addresses are scarce and that's now priced in. Use them only where needed (load balancers, NAT gateways, bastion-free designs) and consider IPv6.

> **Q&A — Private IP, public IP or Elastic IP?**
>
> | | Private IP | Auto-assigned public IP | Elastic IP |
> |---|---|---|---|
> | Reachable from internet | No | Yes (if routes and firewalls allow) | Yes (same) |
> | Survives stop/start | Yes | **No**, changes | Yes |
> | Can move between instances | Secondary private IPs can | No | Yes |
> | Cost | Free | Hourly | Hourly |
>
> In a modern design, almost nothing has a public IP except **load balancers** and **NAT gateways**. Customers reach Crumb & Co.'s web servers through a load balancer with a DNS name (see [Scaling and load balancing](17-scaling-and-load-balancing.md)), so the servers themselves sit in private subnets and need neither a public nor an Elastic IP. Elastic IPs are for cases where a third party must allowlist a fixed address, such as a payment provider calling back to you, or outbound traffic that must come from a known IP (a NAT gateway's EIP does exactly that).

### NAT gateway: outbound-only internet for private subnets

Crumb & Co.'s internal admin tool runs on an EC2 instance that must not be reachable from the internet, yet must download package updates. That's the home-NAT situation exactly: put the instance in a private subnet, and give it a NAT device.

First attempt: one subnet containing the instance and a NAT gateway, with an internet gateway on the VPC. Now write the route table: where should `0.0.0.0/0` go? For the instance's traffic, it should go to the NAT. For the NAT's own traffic, it should go to the IGW. But a route table can't say "internet traffic *from the NAT* goes to the IGW, internet traffic *from the instance* goes to the NAT": **routing only looks at the destination**, and one subnet has one route table. Contradiction.

The solution is **two subnets with two route tables**:

```mermaid
flowchart LR
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph PUB["Public subnet 10.0.0.0/24<br/>route table: 0.0.0.0/0 → IGW"]
            NAT["NAT gateway<br/>(has an Elastic IP)"]
        end
        subgraph PRIV["Private subnet 10.0.1.0/24<br/>route table: 0.0.0.0/0 → NAT gateway"]
            EC2["Admin tool EC2<br/>private IP only"]
        end
    end
    EC2 -- "1. to internet" --> NAT
    NAT -- "2. source rewritten to EIP" --> IGW["Internet gateway"]
    IGW --> NET(("Internet"))
```

- The **NAT gateway lives in the public subnet**, whose route table sends internet traffic to the IGW.
- The **instance lives in the private subnet**, whose route table sends internet traffic to the NAT gateway.
- The NAT gateway rewrites the source to its own private IP; the IGW then maps that to the NAT gateway's Elastic IP. Replies come back the same way. Unsolicited inbound connections from the internet are impossible, exactly like at home.

Facts about **NAT gateways** you need in production:

- **Managed and zonal.** A NAT gateway lives in one subnet, so in one AZ. It's redundant *within* that AZ, but if the AZ fails, so does the NAT gateway. For high availability, create **one NAT gateway per AZ** and point each AZ's private route table at the NAT gateway **in the same AZ** (which also avoids cross-AZ data charges). AWS has also introduced a regional availability mode for NAT gateways that spans AZs automatically; check the [NAT gateway documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) for its current behaviour and pricing before relying on it.
- **Performance.** At the time of writing, a NAT gateway starts at 5 Gbps and scales automatically to 100 Gbps, and supports up to 55,000 simultaneous connections to each unique destination (IP, port, protocol) per assigned IP address; you can add secondary IPs if a workload hits that.
- **Outbound only, TCP/UDP/ICMP.** It never accepts inbound connections from the internet.
- **Private NAT gateways** also exist (no internet access; they translate between private networks, e.g. overlapping ranges via Transit Gateway).
- **Cost** (at the time of writing, `us-east-1`): about **$0.045 per hour** (≈ $33/month) *per NAT gateway*, **plus $0.045 per GB processed**, plus the EIP charge, plus normal data-transfer charges. Three AZs means three NAT gateways before a single byte moves. More on this trap later.
- **IPv6** doesn't need NAT. For outbound-only IPv6, use a free **egress-only internet gateway**.

> **Q&A — Internet gateway or NAT gateway?**
>
> | | Internet gateway | NAT gateway |
> |---|---|---|
> | Attached to | The VPC | One subnet (a public one) |
> | Direction | Inbound and outbound | Outbound only (plus replies) |
> | Translation | 1:1 (instance's public IP ↔ private IP) | Many:1 (many private IPs → one EIP, by port) |
> | Who uses it | Resources with public IPs in public subnets (and the NAT gateway itself) | Resources in private subnets |
> | Cost | No hourly charge | Hourly + per GB processed |
>
> They work *together*: a private instance's traffic goes instance → NAT gateway → internet gateway → internet.

> **Q&A — NAT gateway or NAT instance?**
>
> Before 2015, people ran their own **NAT instance**: an EC2 instance with source/destination checking disabled and iptables rules. AWS now recommends NAT gateways (managed, highly available within the AZ, scales to 100 Gbps). NAT instances are still used in small dev environments to save money (open-source projects package this up), but you then own patching, scaling and failover. For production, use NAT gateways, and reduce their *traffic* with VPC endpoints rather than replacing them.

---

## Firewalls: security groups and network ACLs

Routing decides *where* packets can go. Firewalls decide *whether* they're allowed. AWS gives you two, at different places.

### Security groups

A **security group (SG)** is a virtual firewall attached to an **elastic network interface (ENI)**, and therefore to the instance, RDS database, load balancer, Lambda function or VPC endpoint that owns the interface. A resource can have several security groups (five per interface by default); their rules are combined.

How they behave:

- **Allow rules only.** There's no "deny" rule. Anything not explicitly allowed is denied.
- **Stateful.** If an inbound connection is allowed, the reply traffic is automatically allowed out, regardless of outbound rules (and vice versa). The SG tracks connections; you never write rules for ephemeral ports.
- **Rules specify** protocol (TCP, UDP, ICMP, or all), port range, and a **source** (inbound) or **destination** (outbound) that is a CIDR, a prefix list, or **another security group**.
- **Defaults**: a new security group has *no* inbound rules (nothing can connect) and an outbound rule allowing all traffic.
- **All rules are evaluated** together (no order). Changes apply immediately to new connections.

Referencing **other security groups** is the feature that makes SGs powerful. "Allow port 5432 from `sg-app`" means "from any interface that has `sg-app` attached", whatever their IP addresses are now or later. As instances scale in and out, the rule stays correct.

A security group filters by **protocol and port** at the transport layer; it doesn't inspect HTTP content. Port 80 is merely where HTTP usually runs. Allowing port 443 lets in any TCP traffic to 443, not "only valid HTTPS". For true application-layer filtering (blocking SQL injection patterns, rate-limiting by URL), use **AWS WAF** on a load balancer or CloudFront, or **AWS Network Firewall** for deep packet inspection (see [Security in depth](18-security-in-depth.md)).

The classic three-tier chain for Crumb & Co.:

| Security group | Inbound rules | Attached to |
|---|---|---|
| `sg-alb` | TCP 443 (and 80, to redirect) from `0.0.0.0/0` | Application Load Balancer |
| `sg-web` | TCP 8000 from `sg-alb` only | Web/app servers |
| `sg-db` | TCP 5432 from `sg-web` only | PostgreSQL on RDS |
| `sg-admin` | TCP 22 from the office VPN CIDR only (or better: none, use SSM Session Manager) | Admin tooling |

The database can't be reached by anything except the app servers, even from inside the VPC, and the app servers only by the load balancer. That's the essence of **least privilege** at the network level.

### Network ACLs

A **network access control list (network ACL, NACL)** is a firewall at the **subnet boundary**: it filters traffic entering and leaving a subnet. Each subnet is associated with exactly one NACL.

How they differ from security groups:

- **Stateless.** Each packet is evaluated on its own; there's no memory of connections. If you allow inbound TCP 443, you must *also* allow the outbound replies, which go to the client's **ephemeral port** (allow outbound TCP 1024–65535 to be safe across operating systems). Forgetting this is the classic NACL bug.
- **Allow *and* deny rules.** Useful for blocking a specific bad CIDR.
- **Numbered rules, evaluated in order**, lowest number first; the first match wins. A final `*` rule denies everything not matched.
- **Defaults**: the VPC's **default NACL allows all traffic** in both directions. A **new custom NACL denies everything** until you add rules.
- They apply to traffic crossing the subnet boundary, not to traffic between instances inside the same subnet.

Most teams leave NACLs at their allow-all defaults and do all filtering with security groups. Use NACLs for coarse, subnet-wide guardrails: blocking known-bad address ranges, or making sure an isolated database subnet can never talk to anything outside the VPC CIDR, even if someone misconfigures a security group.

> **Q&A — Security group or network ACL?**
>
> | | Security group | Network ACL |
> |---|---|---|
> | Attached to | Network interfaces (instances, DBs, LBs…) | Subnets |
> | State | **Stateful** (replies automatic) | **Stateless** (allow replies explicitly) |
> | Rule types | Allow only | Allow and deny |
> | Evaluation | All rules together | In number order, first match wins |
> | Can reference | CIDRs, prefix lists, other SGs | CIDRs only |
> | Default | No inbound, all outbound | Default NACL: allow all; new NACL: deny all |
> | Typical use | Primary, fine-grained control | Coarse guardrails, explicit blocks |
>
> A packet entering an instance from outside its subnet must pass **both**: first the subnet's NACL (inbound), then the instance's security group. The reply passes the security group automatically (stateful) but must pass the NACL's *outbound* rules again (stateless).

## How a packet actually travels

Put it together. A customer's browser requests `https://crumbandco.com/orders`:

```mermaid
flowchart TB
    U["Customer browser"] -->|"DNS: crumbandco.com → ALB's public IPs (Route 53 alias)"| IGW["Internet gateway"]
    IGW --> ALBN["Public subnet NACL (inbound 443 allowed)"]
    ALBN --> ALB["ALB ENI — sg-alb allows 443 from 0.0.0.0/0"]
    ALB -->|"new connection to 10.0.16.10:8000<br/>route: 10.0.0.0/16 → local"| APPN["Private subnet NACL"]
    APPN --> APP["App server — sg-web allows 8000 from sg-alb"]
    APP -->|"10.0.64.5:5432, local route"| DBN["Isolated subnet NACL"]
    DBN --> DB["RDS — sg-db allows 5432 from sg-web"]
    APP -->|"S3 photo: route pl-63a5400a → vpce (gateway endpoint)"| S3["Amazon S3"]
    APP -->|"payment API: 0.0.0.0/0 → NAT GW"| NAT["NAT gateway (public subnet)"] --> IGW
```

When something can't connect, debug in this order: **DNS** (does the name resolve to what you expect?) → **route tables** (is there a route to the destination from the *source* subnet, and back?) → **NACLs** (both directions, ephemeral ports) → **security groups** (inbound on the destination, outbound on the source) → **the application** (is it listening on that port and on `0.0.0.0`, not just `127.0.0.1`?). Two AWS tools help: **VPC Flow Logs** record accepted and rejected flows per interface, subnet or VPC to CloudWatch Logs or S3, and **VPC Reachability Analyzer** analyses the configuration between two resources and tells you which component blocks the path, without sending packets.

## DNS inside a VPC

Every VPC has a built-in DNS resolver, the **Route 53 Resolver** (also called `AmazonProvidedDNS`), reachable at the VPC CIDR base + 2 (e.g. `10.0.0.2`) and at `169.254.169.253`. Instances get it automatically through DHCP. It resolves public internet names, AWS service endpoints, private hosted zones and the VPC's own instance hostnames (like `ip-10-0-1-23.ec2.internal`).

Two VPC attributes control it: **`enableDnsSupport`** (the resolver works; on by default) and **`enableDnsHostnames`** (instances with public IPs get public DNS names; on for the default VPC, off for new VPCs unless the console wizard turns it on). Both must be on for interface endpoints' private DNS and for private hosted zones.

**DHCP option sets** let you change what DHCP hands out (domain name, custom DNS servers), e.g. to use a corporate Active Directory DNS. **Route 53 Resolver endpoints** forward queries between a VPC and on-premises DNS in either direction.

## VPC endpoints: reaching AWS services without the internet

Here's a puzzle. Crumb & Co.'s app servers are in private subnets and store cake photos in S3. S3's API lives at public addresses (`s3.us-east-1.amazonaws.com`). So by default, every photo upload goes app server → **NAT gateway** → internet gateway → S3. It works, but every gigabyte pays NAT processing charges, and the traffic leaves your private network (still inside AWS's network, but through a public endpoint).

**VPC endpoints** give a private path to AWS services. There are two kinds.

### Gateway endpoints (S3 and DynamoDB)

A **gateway endpoint** is a target you add to route tables. Only **S3 and DynamoDB** support it. When you create one and associate it with route tables, AWS adds a route whose destination is a **prefix list** (a managed list of the service's IP ranges in the region, like `pl-63a5400a`) and whose target is the endpoint (`vpce-…`). By longest prefix match, S3-bound traffic now takes that route instead of `0.0.0.0/0 → NAT`.

- **Free**: no hourly or per-GB charge.
- Works only for traffic from within the VPC to the service **in the same region**.
- Can carry an **endpoint policy** (an IAM-style resource policy) limiting which buckets or actions can be used through it, and buckets can require it with the condition `aws:SourceVpce`, so data can only be read from your network.
- Not reachable from on-premises or peered VPCs.

There's almost no reason not to add an S3 gateway endpoint to every VPC that has private subnets.

### Interface endpoints (AWS PrivateLink)

An **interface endpoint** puts an **ENI with a private IP** from your subnet in front of a service, using **AWS PrivateLink**. Most AWS services support it (SQS, SNS, Secrets Manager, KMS, ECR, CloudWatch, STS, SSM, Lambda, API Gateway and many more; S3 supports it too), as do third-party SaaS products and services in other accounts.

- With **private DNS** enabled, the service's normal hostname (e.g. `secretsmanager.us-east-1.amazonaws.com`) resolves to the endpoint's private IPs inside your VPC, so your code doesn't change.
- Protected by a **security group** (allow 443 from your app's SG) and optionally an endpoint policy.
- Reachable from on-premises (over VPN/Direct Connect) and from peered or Transit-Gateway-connected VPCs, unlike gateway endpoints.
- **Costs** (at the time of writing, `us-east-1`): about **$0.01 per hour per AZ** in which you deploy it (≈ $7.30/month per AZ), plus **$0.01 per GB** processed. Ten services × three AZs adds up, so add endpoints where traffic or security requirements justify them.

Interface endpoints are how fully isolated subnets (no NAT at all) still use AWS services, for example ECS tasks pulling images from ECR in a locked-down environment. The same PrivateLink technology lets *you* expose a service to other VPCs and accounts privately, by putting it behind a Network Load Balancer and creating an **endpoint service**.

> **Q&A — Gateway endpoint or interface endpoint?**
>
> | | Gateway endpoint | Interface endpoint (PrivateLink) |
> |---|---|---|
> | Services | S3 and DynamoDB only | Most AWS services, S3 included, plus partner and your own services |
> | Mechanism | Route table entry (prefix list → vpce) | ENI with private IPs in your subnets + DNS |
> | Cost | Free | Per hour per AZ + per GB |
> | Security group | No (use endpoint and bucket policies) | Yes |
> | Reachable from on-prem / other VPCs | No | Yes |
>
> For S3 traffic from inside the VPC, use the gateway endpoint (free). Add an S3 *interface* endpoint only if on-premises clients or other networks must reach S3 privately.

## Connecting networks together

As Crumb & Co. grows (a second shop with its own systems, a separate analytics account, a corporate office), VPCs need to talk to each other and to on-premises networks.

### VPC peering

A **VPC peering connection** links two VPCs (same or different accounts, same or different regions) so they can route to each other's private IPs over AWS's network. You create it, the other side accepts it, and then **both sides add routes** (`10.1.0.0/16 → pcx-…`) and adjust security groups.

- **CIDRs must not overlap.**
- **Non-transitive**: if A peers with B and B peers with C, A can't reach C through B. Every pair needs its own peering. With *n* VPCs, a full mesh needs n(n−1)/2 connections, which gets unmanageable fast.
- No hourly charge; data transfer across AZs or regions is charged as usual.

### Transit Gateway

A **Transit Gateway (TGW)** is a regional, managed **hub router**. Each VPC, VPN connection or Direct Connect gateway **attaches** to it once, and the TGW's own route tables decide who can reach whom. Routing *is* transitive through the hub, and route-table segmentation lets you keep, say, production and development apart while both reach shared services. Transit Gateways in different regions can be peered.

The cost model is different: at the time of writing, roughly **$0.05 per attachment per hour** plus **$0.02 per GB processed**. So the rough rule is: a few VPCs with heavy traffic between a specific pair → peering; many VPCs, on-premises connectivity, or centralised egress and inspection → Transit Gateway. (**AWS Cloud WAN** manages global networks of Transit-Gateway-like hubs with policies, for very large estates; **VPC Lattice** connects services rather than networks, at the application layer.)

> **Q&A — VPC peering or Transit Gateway?**
>
> | | VPC peering | Transit Gateway |
> |---|---|---|
> | Topology | Point to point | Hub and spoke |
> | Transitive routing | No | Yes (controlled by TGW route tables) |
> | Scale | Painful beyond a handful of VPCs | Thousands of attachments |
> | On-prem VPN / Direct Connect | Not through a peering | Yes, attach once, reach all VPCs |
> | Cost | Data transfer only | Per attachment-hour + per GB |
> | Overlapping CIDRs | Not allowed | Not routable either (needs NAT workarounds) |

### Reaching on-premises: VPN and Direct Connect

- **AWS Site-to-Site VPN**: encrypted IPsec tunnels over the internet between your office router and a **virtual private gateway** (on one VPC) or a Transit Gateway. Quick to set up; bandwidth and latency depend on the internet.
- **AWS Direct Connect**: a dedicated private fibre connection from your data center (via a colocation facility) into AWS, with consistent latency and lower data-transfer-out rates. Weeks to provision; used by banks, large enterprises and media companies moving lots of data.
- **AWS Client VPN**: for individual laptops connecting into a VPC.

## Route 53: DNS on AWS

**Amazon Route 53** is AWS's DNS service (named after DNS's port, 53). It does three jobs:

1. **Domain registration**: buy `crumbandco.com`.
2. **Authoritative DNS hosting** in **hosted zones**:
   - A **public hosted zone** answers queries from the internet for a domain. When created, it gets four name servers (NS records) spread across different top-level domains; set those at your registrar.
   - A **private hosted zone** answers only for VPCs you associate with it, e.g. `db.internal.crumbandco.com → 10.0.64.5`, invisible to the internet.
3. **Health checks and routing policies**: answer differently based on health, weights, latency, geography and more (simple, weighted, latency-based, failover, geolocation, geoproximity, multivalue, IP-based). These are covered in [Scaling and load balancing](17-scaling-and-load-balancing.md).

Route 53 adds a record type that standard DNS lacks: **alias records**. An alias points a name at an AWS resource (load balancer, CloudFront distribution, S3 website endpoint, API Gateway, another record in the zone) and Route 53 resolves it internally to the resource's current IP addresses.

> **Q&A — CNAME or alias record?**
>
> A **CNAME** says "this name is another name; go look that one up". It's standard DNS, works with any target, but costs the resolver an extra lookup, and DNS rules forbid a CNAME at the **zone apex** (the bare domain `crumbandco.com`, which must also hold NS and SOA records). An **alias** is Route 53-specific: it can live at the apex, answers with the target's A/AAAA records directly, follows the target's IP changes automatically, and queries to alias records pointing at AWS resources are free. Use alias for anything that points at an AWS resource (`crumbandco.com → ALB`, `www → CloudFront`); use CNAME for pointing a subdomain at something outside AWS (`shop.crumbandco.com → a SaaS storefront`).

At the time of writing, a hosted zone costs $0.50 per month and standard queries $0.40 per million. Choose TTLs deliberately: 300 seconds is a common default; lower them a day *before* a planned migration so the cutover propagates quickly.

## The typical three-tier VPC

Here's the layout that most production systems on AWS converge on, sized for Crumb & Co.:

```mermaid
flowchart TB
    subgraph VPC["VPC 10.20.0.0/16 — us-east-1"]
        IGW[Internet gateway]
        subgraph A["AZ us-east-1a"]
            PA["Public 10.20.0.0/24<br/>ALB node, NAT GW a"]
            AA["Private app 10.20.16.0/20<br/>ECS tasks / EC2"]
            DA["Isolated data 10.20.64.0/24<br/>RDS primary"]
        end
        subgraph B["AZ us-east-1b"]
            PB["Public 10.20.1.0/24<br/>ALB node, NAT GW b"]
            AB["Private app 10.20.32.0/20"]
            DB2["Isolated data 10.20.65.0/24<br/>RDS standby"]
        end
        subgraph C["AZ us-east-1c"]
            PC["Public 10.20.2.0/24<br/>ALB node, NAT GW c"]
            AC["Private app 10.20.48.0/20"]
            DC["Isolated data 10.20.66.0/24"]
        end
        S3E["S3 gateway endpoint"]
    end
    IGW --- PA & PB & PC
```

| Tier | Subnets | Route table | Contains | Security group allows in |
|---|---|---|---|---|
| **Public** | `/24` per AZ | `0.0.0.0/0 → IGW` | Load balancer, NAT gateways (and nothing else) | 443 from internet (ALB) |
| **Private (app)** | `/20` per AZ, the biggest | `0.0.0.0/0 → NAT GW in same AZ`; S3 prefix list → gateway endpoint | App servers, containers, VPC Lambdas | App port from `sg-alb` |
| **Isolated (data)** | `/24` per AZ | Local only (plus endpoints if needed) | RDS, ElastiCache, internal-only stores | DB port from `sg-app` |

### Planning the CIDR

The plan above deliberately leaves space:

- `10.20.0.0/16` for this VPC; other environments get `10.21.0.0/16` (staging), `10.22.0.0/16` (dev), and a future second region `10.30.0.0/16`, so any of them can be connected later without overlap.
- **Public subnets are small** (`/24`): only load balancers and NAT gateways live there.
- **App subnets are big** (`/20`, 4,091 usable each), because containers, Lambda ENIs and autoscaling consume IPs.
- **Data subnets are small** but present in every AZ: RDS needs a **DB subnet group** spanning at least two AZs to fail over.
- Unused space (`10.20.67.0`–`10.20.255.255`) is reserved for future tiers, such as a separate subnet for VPC endpoints or for a new service.

Why each piece is there:

- **Load balancers in public subnets, servers in private ones.** Only the load balancer has internet-facing addresses. Servers can't be attacked directly, even if someone opens a security group too wide.
- **One NAT gateway per AZ**, each private subnet routing to its own AZ's NAT. If one AZ fails, the others keep outbound access.
- **No SSH from the internet.** Use **AWS Systems Manager Session Manager** (shell access via an agent, no open inbound ports, audited) or **EC2 Instance Connect Endpoint**, not a bastion host with port 22 open. (Details in [Compute: EC2](05-compute-ec2.md).)
- **Gateway endpoints for S3 and DynamoDB** on all private route tables.

Infrastructure-as-code libraries encode this pattern: the CDK's `ec2.Vpc` construct creates public, private-with-egress and isolated subnets across AZs, NAT gateways and route tables in a few lines (see [Infrastructure as code](08-infrastructure-as-code.md)).

## Cost traps

Networking rarely appears in architecture diagrams' price estimates, and then quietly becomes a top-five line item. Prices below are `us-east-1` at the time of writing; see the [VPC pricing page](https://aws.amazon.com/vpc/pricing/).

| Trap | What happens | Fix |
|---|---|---|
| **NAT gateway data processing** | Every GB through a NAT gateway costs ~$0.045 *on top of* any transfer charges. A service pulling 10 TB/month of container images or S3 data through NAT pays ~$450/month just for NAT processing | S3/DynamoDB **gateway endpoints** (free); interface endpoints for ECR and other heavy services; keep traffic in-region |
| **NAT gateway hours** | ~$33/month per NAT gateway, per AZ, even idle. Every dev VPC with 3 NAT gateways ≈ $100/month before traffic | One NAT gateway (accepting less availability) in dev; delete dev environments when unused; IPv6 + egress-only IGW where possible |
| **Cross-AZ traffic** | ~$0.01/GB *in each direction* between AZs. Chatty services spread across AZs, or private subnets in AZ b using the NAT gateway in AZ a, pay this on every byte | Route to same-AZ NAT; prefer AZ-local replicas and caches for chatty paths |
| **Public IPv4 addresses** | ~$3.60/month each, including idle EIPs and auto-assigned IPs | Private subnets behind load balancers; release unused EIPs; IPv6 |
| **Data transfer out to the internet** | ~$0.09/GB after the free allowance | CloudFront in front (cheaper egress, caching) |
| **Interface endpoints everywhere** | ~$7.30/month per endpoint per AZ adds up across services × AZs × environments | Add them where traffic volume or security needs justify; share them via a central VPC in large estates |
| **Transit Gateway processing** | ~$0.02/GB through the hub | Peering for heavy point-to-point flows |

A useful habit: turn on **Cost Explorer** grouped by usage type and look for `NatGateway-Bytes`, `DataTransfer-Regional-Bytes` (cross-AZ), and `PublicIPv4`.

---

## Hands-on lab: build Crumb & Co.'s first VPC by hand

You'll build a VPC with a public and a private subnet, prove which machines can reach what, add a free S3 gateway endpoint, optionally add a NAT gateway, experiment with a network ACL, and inspect the result with boto3. Doing it by hand once is the best way to understand what IaC tools and the console's "VPC and more" wizard generate for you.

**Prerequisites**: AWS CLI v2 configured with an admin identity, Python 3.10+ with boto3, region `us-east-1`. Set-up is in [post 01](01-cloud-and-aws-fundamentals.md).

> 💸 **Cost**: VPCs, subnets, route tables, security groups, internet gateways, gateway endpoints and EC2 Instance Connect Endpoints are free. Two `t3.micro` instances are free-tier eligible (otherwise about $0.01/hour each). The public instance's IPv4 address costs $0.005/hour. The **optional NAT gateway step costs about $0.045/hour plus $0.005/hour for its Elastic IP**: a one-hour lab costs about 5 cents, but a forgotten NAT gateway costs ~$36/month. Do the clean-up step.

### 1. Create the VPC

```bash
export AWS_REGION=us-east-1
VPC=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=crumb-lab}]' \
  --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC --enable-dns-hostnames '{"Value":true}'
echo $VPC
```

Creating a VPC also created a **main route table** (with only the `local` route), a **default network ACL** (allow all) and a **default security group**.

### 2. Create a public and a private subnet in one AZ

```bash
PUB=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.0.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=crumb-public-a}]' \
  --query Subnet.SubnetId --output text)

PRIV=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=crumb-private-a}]' \
  --query Subnet.SubnetId --output text)

aws ec2 describe-subnets --subnet-ids $PUB $PRIV \
  --query 'Subnets[].{id:SubnetId,cidr:CidrBlock,az:AvailabilityZone,free:AvailableIpAddressCount}'
```

Note `free: 251` for each `/24`: 256 minus AWS's five reserved addresses. At this point both subnets are, by definition, private: no route to an internet gateway exists.

### 3. Add an internet gateway and a public route table

```bash
IGW=$(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW --vpc-id $VPC

PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=crumb-public-rt}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB

PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=crumb-private-rt}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV

aws ec2 describe-route-tables --route-table-ids $PUB_RT $PRIV_RT \
  --query 'RouteTables[].{rt:RouteTableId,routes:Routes[].[DestinationCidrBlock,GatewayId]}'
```

The public subnet is now public, purely because of its route table. Open the **VPC console → Your VPCs → crumb-lab → Resource map** tab to see subnets, route tables and the gateway drawn as a diagram; keep it open and refresh after each step.

### 4. Create security groups

```bash
WEB_SG=$(aws ec2 create-security-group --vpc-id $VPC --group-name crumb-web \
  --description "HTTP from anywhere" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $WEB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0

EICE_SG=$(aws ec2 create-security-group --vpc-id $VPC --group-name crumb-eice \
  --description "EC2 Instance Connect Endpoint" --query GroupId --output text)

ADMIN_SG=$(aws ec2 create-security-group --vpc-id $VPC --group-name crumb-admin \
  --description "SSH only from the connect endpoint" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $ADMIN_SG --protocol tcp --port 22 \
  --source-group $EICE_SG
```

Note that `crumb-admin` references another security group instead of an IP range.

### 5. Launch a public web server

The image ID below is resolved from AWS's public SSM parameter for the latest Amazon Linux 2023 image, so you don't need to look up an AMI ID.

```bash
cat > web-userdata.sh <<'EOF'
#!/bin/bash
mkdir -p /srv/www && cd /srv/www
echo "<h1>Crumb & Co. orders</h1><p>Served from $(hostname -I)</p>" > index.html
nohup python3 -m http.server 80 >/var/log/web.log 2>&1 &
EOF

WEB=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro --subnet-id $PUB --security-group-ids $WEB_SG \
  --associate-public-ip-address --user-data file://web-userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=crumb-web}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids $WEB

aws ec2 describe-instances --instance-ids $WEB \
  --query 'Reservations[0].Instances[0].{private:PrivateIpAddress,public:PublicIpAddress}'
```

Wait a minute for the user data to run, then from your laptop:

```bash
WEB_IP=$(aws ec2 describe-instances --instance-ids $WEB \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
curl http://$WEB_IP/
```

The page prints the instance's **private** IP (`10.0.0.x`): the operating system doesn't know its public IP; the internet gateway translates. Path: your laptop → internet → IGW (public → private translation) → NACL → `crumb-web` SG → port 80.

### 6. Launch the private admin instance and a way to reach it

```bash
ADMIN=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro --subnet-id $PRIV --security-group-ids $ADMIN_SG \
  --no-associate-public-ip-address \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=crumb-admin}]' \
  --query 'Instances[0].InstanceId' --output text)

EICE=$(aws ec2 create-instance-connect-endpoint --subnet-id $PRIV --security-group-ids $EICE_SG \
  --query InstanceConnectEndpoint.InstanceConnectEndpointId --output text)

# The endpoint takes a few minutes; repeat until it says create-complete
aws ec2 describe-instance-connect-endpoints --instance-connect-endpoint-ids $EICE \
  --query 'InstanceConnectEndpoints[0].State'
```

An **EC2 Instance Connect Endpoint** lets you SSH to instances in private subnets through AWS's API, with IAM authorisation and no public IP, bastion or NAT. When it's ready:

```bash
aws ec2-instance-connect ssh --instance-id $ADMIN --connection-type eice
```

Inside the admin instance:

```bash
ip addr show | grep 'inet 10'                     # 10.0.1.x — private only
curl -s -m 5 http://WEB_PRIVATE_IP/               # use the private IP printed in step 5
curl -sI -m 5 https://aws.amazon.com || echo "no internet: timed out"
```

The request to the web server's private IP (e.g. `http://10.0.0.37/`) works, because the `local` route connects all subnets in the VPC and `crumb-web` allows port 80 from anywhere. The internet request times out: the private route table has no `0.0.0.0/0` route. Stay logged in (or reconnect later).

### 7. Add a free S3 gateway endpoint

From your laptop (a second terminal, with the same variables exported):

```bash
VPCE=$(aws ec2 create-vpc-endpoint --vpc-id $VPC --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.us-east-1.s3 --route-table-ids $PRIV_RT \
  --query VpcEndpoint.VpcEndpointId --output text)

aws ec2 describe-route-tables --route-table-ids $PRIV_RT \
  --query 'RouteTables[0].Routes[].[DestinationCidrBlock,DestinationPrefixListId,GatewayId]'
```

A new route appeared: destination `pl-…` (the S3 prefix list), target `vpce-…`. Back on the admin instance:

```bash
curl -sI -m 5 https://s3.us-east-1.amazonaws.com | head -1   # an HTTP status line: S3 is reachable
curl -sI -m 5 https://aws.amazon.com || echo "still no general internet"
```

You get an HTTP response from S3 (the exact status doesn't matter, since you sent no credentials) while the rest of the internet stays unreachable. That's the gateway endpoint matching S3's prefixes by longest prefix match.

### 8. (Optional, costs money) Add a NAT gateway

```bash
EIP=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT=$(aws ec2 create-nat-gateway --subnet-id $PUB --allocation-id $EIP \
  --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT
aws ec2 create-route --route-table-id $PRIV_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT
```

Note the NAT gateway goes in the **public** subnet, while the route pointing at it goes in the **private** route table. On the admin instance:

```bash
curl -sI -m 5 https://aws.amazon.com | head -1     # now works
curl -s https://checkip.amazonaws.com              # shows the NAT gateway's Elastic IP
```

The admin instance can now reach out, but nothing on the internet can connect *to* it: it still has no public address.

### 9. Experiment with a stateless network ACL

Block HTTP into the public subnet with a deny rule in its (default) NACL:

```bash
NACL=$(aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=$PUB \
  --query 'NetworkAcls[0].NetworkAclId' --output text)
aws ec2 create-network-acl-entry --network-acl-id $NACL --ingress --rule-number 50 \
  --protocol tcp --port-range From=80,To=80 --cidr-block 0.0.0.0/0 --rule-action deny

curl -m 5 http://$WEB_IP/ || echo "blocked by the NACL, even though the SG allows it"

aws ec2 delete-network-acl-entry --network-acl-id $NACL --ingress --rule-number 50
curl -m 5 http://$WEB_IP/      # works again
```

Rule 50 is evaluated before the default allow rule (100), and a NACL deny beats any security group allow. (If you want to feel statelessness, try it on a *custom* NACL with only inbound port 80 allowed: requests arrive, but replies to your ephemeral port are dropped on the way out.)

### 10. Inspect the network with boto3

Save as `vpc_map.py`. It classifies each subnet the way AWS does, by its route table:

```python
import os
import sys

import boto3

ec2 = boto3.client("ec2", region_name="us-east-1")
vpc_id = sys.argv[1]

route_tables = ec2.describe_route_tables(
    Filters=[{"Name": "vpc-id", "Values": [vpc_id]}])["RouteTables"]

main_rt = next(rt for rt in route_tables
               if any(a.get("Main") for a in rt.get("Associations", [])))
rt_for_subnet = {a["SubnetId"]: rt for rt in route_tables
                 for a in rt.get("Associations", []) if "SubnetId" in a}

subnets = ec2.describe_subnets(
    Filters=[{"Name": "vpc-id", "Values": [vpc_id]}])["Subnets"]

for s in sorted(subnets, key=lambda s: s["CidrBlock"]):
    rt = rt_for_subnet.get(s["SubnetId"], main_rt)
    targets = {}
    for r in rt["Routes"]:
        dest = r.get("DestinationCidrBlock") or r.get("DestinationPrefixListId")
        target = (r.get("GatewayId") or r.get("NatGatewayId")
                  or r.get("VpcPeeringConnectionId") or r.get("TransitGatewayId"))
        targets[dest] = target
    default = targets.get("0.0.0.0/0", "")
    kind = ("PUBLIC" if default.startswith("igw-")
            else "PRIVATE (NAT egress)" if default.startswith("nat-")
            else "ISOLATED")
    name = next((t["Value"] for t in s.get("Tags", []) if t["Key"] == "Name"), "-")
    print(f"{name:18} {s['CidrBlock']:14} {s['AvailabilityZone']:11} {kind}")
    for dest, target in targets.items():
        print(f"    {dest:20} -> {target}")
```

```bash
python3 vpc_map.py $VPC
```

If you skipped step 8, the private subnet shows as `ISOLATED` (only local and the S3 endpoint); with the NAT route, it shows `PRIVATE (NAT egress)`.

### 11. Clean up

Order matters: AWS won't delete things that are still in use.

```bash
aws ec2 terminate-instances --instance-ids $WEB $ADMIN
aws ec2 wait instance-terminated --instance-ids $WEB $ADMIN

# Only if you did step 8:
aws ec2 delete-nat-gateway --nat-gateway-id $NAT
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT
aws ec2 release-address --allocation-id $EIP

aws ec2 delete-instance-connect-endpoint --instance-connect-endpoint-id $EICE
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $VPCE
aws ec2 detach-internet-gateway --internet-gateway-id $IGW --vpc-id $VPC
aws ec2 delete-internet-gateway --internet-gateway-id $IGW

# Wait until the Instance Connect Endpoint is fully deleted (a minute or two), then:
aws ec2 delete-subnet --subnet-id $PUB
aws ec2 delete-subnet --subnet-id $PRIV
aws ec2 delete-route-table --route-table-id $PUB_RT
aws ec2 delete-route-table --route-table-id $PRIV_RT
aws ec2 delete-security-group --group-id $ADMIN_SG
aws ec2 delete-security-group --group-id $EICE_SG
aws ec2 delete-security-group --group-id $WEB_SG
aws ec2 delete-vpc --vpc-id $VPC
rm -f web-userdata.sh vpc_map.py
```

If a delete fails with `DependencyViolation`, something still uses that resource (often a network interface still being cleaned up); wait a minute and retry. Finally, check **VPC console → NAT gateways** and **Elastic IPs** are empty, since those are the two items that keep billing.

## Production practice

### Design checklist

- **Your own VPC per environment** (prod, staging, dev), ideally in separate AWS accounts, with non-overlapping CIDRs from a central plan.
- **At least two AZs**, three for critical systems, with every tier present in every AZ.
- **Public subnets hold only load balancers and NAT gateways.** Everything else is private or isolated.
- **Security groups reference security groups**, not IP ranges, inside the VPC. No `0.0.0.0/0` inbound except on internet-facing load balancers.
- **No inbound SSH/RDP from the internet.** Session Manager or Instance Connect Endpoint.
- **Gateway endpoints for S3/DynamoDB** everywhere; interface endpoints for high-volume or sensitive services.
- **VPC Flow Logs** on (at least for rejected traffic) for forensics and debugging.
- **Define networks as code** (CDK, CloudFormation, Terraform). Hand-built VPCs, like the one in the lab, are impossible to reproduce reliably.

### Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| NAT gateway placed in the private subnet | Private instances still can't reach the internet | NAT GW in a **public** subnet; route from the private RT to it |
| Instance in public subnet without public IP | Can't reach internet, can't be reached | Assign a public IP, or move it to a private subnet with NAT |
| NACL allows inbound but not outbound ephemeral ports | Connections hang (SYN arrives, replies dropped) | Allow outbound 1024–65535, or leave NACLs at defaults |
| Service listening on `127.0.0.1` only | SG and routes look fine, connection refused | Bind to `0.0.0.0` |
| Overlapping CIDRs between VPCs | Peering creation fails; TGW routing breaks | Central IP plan / IPAM from day one |
| Single NAT gateway shared by all AZs | AZ outage cuts outbound access everywhere; cross-AZ charges | One NAT per AZ for prod |
| Subnets too small | Lambda/EKS/autoscaling fail with "insufficient free addresses" | Big app subnets (`/20` or larger); add secondary CIDRs |
| Security group open to `0.0.0.0/0` on database port "temporarily" | Breach | Reference the app SG only; audit with AWS Config / Security Hub |

## How networking connects to the rest of AWS

- **IAM** ([post 02](02-iam.md)) controls who can change the network, and endpoint policies and `aws:SourceVpce` conditions combine IAM with network location.
- **S3** ([post 03](03-storage-s3-ebs-efs.md)) is reached privately through gateway endpoints; EFS mount targets live in your subnets behind security groups.
- **EC2, containers and Lambda** ([posts 05](05-compute-ec2.md), [06](06-containers.md), [07](07-serverless-and-microservices.md)) all launch into subnets and get ENIs with security groups.
- **RDS and ElastiCache** ([posts 09](09-relational-databases-rds.md), [12](12-caching-and-cdn.md)) live in isolated subnets via subnet groups.
- **Load balancers and Route 53 routing policies** ([post 17](17-scaling-and-load-balancing.md)) are the public front door of the three-tier layout.
- **WAF, Shield, Network Firewall, GuardDuty** ([post 18](18-security-in-depth.md)) add application-layer filtering and threat detection on top of SGs and NACLs; GuardDuty analyses VPC Flow Logs and DNS logs.
- **CloudFront** ([post 12](12-caching-and-cdn.md)) moves the edge of your network close to users and cuts data-transfer-out costs.

## References

- [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [VPC CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html) and [Subnet CIDR blocks (reserved addresses)](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)
- [Subnet types (public, private, VPN-only)](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html#subnet-types)
- [Configure route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Connect to the internet using an internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Elastic IP addresses](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) and [New – AWS public IPv4 address charge](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/)
- [Control traffic to your AWS resources using security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Control subnet traffic with network access control lists](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-dns.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) and [Access an AWS service using an interface VPC endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html)
- [VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) and [What is a transit gateway?](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) and [VPC Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html)
- [Connect using EC2 Instance Connect Endpoint](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-using-eice.html)
- [What is Amazon Route 53?](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) and [Choosing between alias and non-alias records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
- [Building a scalable and secure multi-VPC AWS network infrastructure (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/welcome.html)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
