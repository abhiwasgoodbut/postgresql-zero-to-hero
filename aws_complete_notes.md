# ☁️ AWS (Amazon Web Services) — Complete Technical & Cost Optimization Notes

> **What this covers**: Every essential AWS service explained clearly — what it does, how it works under the hood, **exact pricing breakdowns** (`us-east-1` baseline), **cost-effective alternatives**, **hidden billing traps**, and **real-world architecture budgets**.
>
> **Note on Pricing**: Prices below use **US East (N. Virginia / `us-east-1`)** as the standard baseline. Regions like **Mumbai (`ap-south-1`)** or **Europe (`eu-west-1`)** are typically 5–15% different. Always verify in the [AWS Pricing Calculator](https://calculator.aws/).

---

## 📑 Table of Contents

1. [Chapter 1 — AWS Core Concepts & Global Infrastructure](#chapter-1)
2. [Chapter 2 — IAM (Identity & Access Management) & Security](#chapter-2)
3. [Chapter 3 — Compute Services (EC2, Lambda, Fargate, Lightsail)](#chapter-3)
4. [Chapter 4 — Storage Services (S3, EBS, EFS)](#chapter-4)
5. [Chapter 5 — Database Services (RDS, Aurora, DynamoDB, ElastiCache)](#chapter-5)
6. [Chapter 6 — Networking & Content Delivery (VPC, NAT, ALB, CloudFront, Route 53, API Gateway)](#chapter-6)
7. [Chapter 7 — Messaging & Event-Driven Services (SQS, SNS, EventBridge, SES)](#chapter-7)
8. [Chapter 8 — Monitoring, Secrets & DevOps (CloudWatch, Secrets Manager, Parameter Store, Amplify)](#chapter-8)
9. [Chapter 9 — AWS Free Tier & Billing Protection (Do This First!)](#chapter-9)
10. [Chapter 10 — Top 10 Hidden AWS Cost Traps & How to Avoid Them](#chapter-10)
11. [Chapter 11 — Real-World Monthly Cost Breakdowns (Side Project → Production)](#chapter-11)
12. [Chapter 12 — Quick Decision Cheat Sheet: Which Service Should I Pick?](#chapter-12)

---

<a id="chapter-1"></a>

## Chapter 1 — AWS Core Concepts & Global Infrastructure

### 1.1 How AWS is Physically Built

```
AWS Global Cloud
  │
  ├── Region (e.g., us-east-1, ap-south-1 Mumbai)
  │     │  (Geographic area, completely isolated from other regions)
  │     │
  │     ├── Availability Zone A (ap-south-1a) ── Data Center(s) with own power/network
  │     ├── Availability Zone B (ap-south-1b) ── Miles apart (survives floods/outages)
  │     └── Availability Zone C (ap-south-1c) ── Connected via ultra-fast fiber
  │
  └── Edge Locations (450+ worldwide)
        └── Used by CloudFront (CDN) & Route 53 (DNS) to cache content near users
```

- **Region**: A physical geographic location (e.g., `us-east-1` Virginia, `ap-south-1` Mumbai). Choose the region closest to your users for lowest latency, or cheapest (`us-east-1`) for global/learning apps.
- **Availability Zone (AZ)**: One or more discrete data centers inside a Region. Running your app across 2+ AZs = **High Availability**.
- **Edge Location**: Mini data centers in major cities used to cache static files (images, JS, videos) close to users.

### 1.2 Shared Responsibility Model

| Who is Responsible? | Examples |
|---|---|
| **AWS** ("Security **OF** the Cloud") | Physical data centers, hardware, power, cooling, hypervisor, managed service OS patching (RDS/Lambda) |
| **YOU** ("Security **IN** the Cloud") | IAM permissions, S3 bucket privacy, Security Groups (firewall), OS updates on EC2, encrypting your data |

> **Rule of thumb**: If AWS gives you a server (EC2), **you** patch the OS. If AWS gives you a managed service (RDS, S3, Lambda), **AWS** patches the OS, and **you** configure access & data.

---

<a id="chapter-2"></a>

## Chapter 2 — IAM (Identity & Access Management) & Security

**Cost**: **100% FREE** (always).

IAM controls **who** can access **what** in your AWS account.

### 2.1 Core IAM Building Blocks

| Concept | What It Is | Real-World Example |
|---|---|---|
| **Root User** | The email/password you signed up with. Has god-mode power. | Lock it away with MFA; **never** use it for daily work. |
| **IAM User** | A login for a specific human or service. | `abhi-admin` for daily console/CLI access. |
| **IAM Group** | A collection of users sharing permissions. | `Developers` group, `Admins` group. |
| **IAM Policy** | A JSON document defining Allowed/Denied actions. | "Allow `s3:GetObject` on bucket `my-app-uploads`". |
| **IAM Role** | Temporary credentials assumed by AWS services or apps. | Give an EC2 server permission to read S3 without hardcoding API keys! |

### 2.2 Example IAM Policy (Least Privilege)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-ecom-images/*"
    }
  ]
}
```

### 2.3 Security Best Practices (Cost = $0)
1. Enable **MFA (Multi-Factor Authentication)** on Root User and all IAM Users.
2. **Never hardcode AWS Access Keys** (`AKIA...`) in code or GitHub. Use **IAM Roles** instead.
3. Follow **Principle of Least Privilege**: Only grant the exact permissions needed.

---

<a id="chapter-3"></a>

## Chapter 3 — Compute Services

### 3.1 Amazon EC2 (Elastic Compute Cloud) — Virtual Servers

EC2 gives you raw virtual machines (Linux or Windows) where you have full OS control.

#### Understanding EC2 Instance Naming: `t4g.micro`
```
  t       4       g      .  micro
  │       │       │          │
Family  Gen.   Processor   Size
               (g=Graviton/ARM, a=AMD, blank=Intel)
```

| Family | Use Case | Example |
|---|---|---|
| **T-series (`t3`, `t4g`)** | Burstable general purpose (web apps, dev, small DBs) | `t4g.micro` (2 vCPU, 1 GB RAM) |
| **M-series (`m6i`, `m7g`)** | Balanced CPU & RAM (production backends) | `m7g.medium` (1 vCPU, 4 GB RAM) |
| **C-series (`c6i`, `c7g`)** | Compute optimized (video encoding, heavy APIs) | `c7g.large` (2 vCPU, 4 GB RAM) |
| **R-series (`r6i`, `r7g`)** | Memory optimized (in-memory caches, analytics) | `r7g.large` (2 vCPU, 16 GB RAM) |

#### EC2 Pricing Models

| Model | Discount | Commitment | Best For |
|---|---|---|---|
| **On-Demand** | 0% (Baseline) | None — pay per second/hour | Short-term testing, unpredictable traffic |
| **Savings Plans / Reserved** | **30% – 72% off** | 1-year or 3-year commit | Steady 24/7 production workloads |
| **Spot Instances** | **Up to 90% off** | None — AWS can reclaim with 2-min warning | Batch jobs, CI/CD runners, fault-tolerant workers |

#### EC2 Price Breakdown (`us-east-1`, Linux On-Demand)

| Instance | vCPU | RAM | Hourly | Monthly (730 hrs) | 1-Yr Savings Plan |
|---|---|---|---|---|---|
| `t4g.nano` (ARM) | 2 | 0.5 GB | $0.0042 | **~$3.07/mo** | ~$1.97/mo |
| `t4g.micro` (ARM) | 2 | 1 GB | $0.0084 | **~$6.13/mo** | ~$3.94/mo |
| `t3.micro` (x86) | 2 | 1 GB | $0.0104 | **~$7.59/mo** | ~$4.80/mo |
| `t4g.small` (ARM) | 2 | 2 GB | $0.0168 | **~$12.26/mo** | ~$7.88/mo |
| `t3.medium` (x86) | 2 | 4 GB | $0.0416 | **~$30.37/mo** | ~$19.20/mo |

> 💡 **Cost Tip**: Always prefer **ARM Graviton (`t4g`, `m7g`, `c7g`)** over Intel (`t3`, `m6i`) — they are **~20% cheaper AND faster** for Node.js, Python, Go, Docker, and PostgreSQL!

---

### 3.2 AWS Lambda — Serverless Functions

Run code without managing any servers. You upload a function; AWS runs it only when triggered and scales from 0 to 10,000+ concurrent executions automatically.

#### Price Breakdown
- **Free Tier (Always Free)**: **1,000,000 requests/month** + **400,000 GB-seconds** of compute every month forever!
- **Paid Requests**: **$0.20 per 1 million requests**
- **Paid Compute**: **$0.0000166667 per GB-second** (x86) or **20% cheaper on ARM/Graviton2** (`$0.0000133334`)

#### Real Cost Example
An API handling **3 million requests/month** (each taking 200ms at 256MB RAM):
- Requests: (3M - 1M free) × $0.20 = **$0.40**
- Compute: 3M × 0.2s × 0.25 GB = 150,000 GB-sec → **100% covered by 400K Free Tier ($0.00)**
- **Total Monthly Cost = $0.40/mo!**

> ⚠️ **Watch Out**: Lambda has **cold starts** (100ms–1s delay if idle) and a **15-minute max execution timeout**. Not ideal for long-running WebSockets or heavy steady 24/7 traffic (where EC2/Fargate becomes cheaper).

---

### 3.3 ECS & Fargate — Containers Without Server Management

- **ECS (Elastic Container Service)**: Orchestrates your Docker containers (free control plane!).
- **EKS (Elastic Kubernetes Service)**: Managed Kubernetes (costs **$0.10/hr = $73/mo** just for the control plane!).
- **AWS Fargate**: Serverless compute for ECS/EKS — you don't manage EC2 hosts.

#### Fargate Price Breakdown (`us-east-1`)
- **vCPU**: `$0.04048 per vCPU/hour`
- **Memory**: `$0.004445 per GB/hour`
- Example: **0.25 vCPU + 0.5 GB RAM** container running 24/7 = **~$9.02/mo** (or ~30% cheaper with **Fargate Spot**).

> 💡 **Cost Tip**: Avoid **EKS** unless you genuinely need Kubernetes — the $73/mo control plane fee alone wastes money for small teams. Use **ECS + Fargate** (or EC2) instead.

---

### 3.4 Amazon Lightsail — Simple Fixed-Price VPS

If AWS EC2 + VPC + EBS pricing feels confusing, **Lightsail** bundles compute + SSD storage + static IP + generous data transfer into one predictable monthly bill (like DigitalOcean).

| Plan | RAM | vCPU | SSD | Data Transfer | Price |
|---|---|---|---|---|---|
| Nano | 512 MB | 2 | 20 GB | 1 TB | **$3.50 – $5/mo** |
| Micro | 1 GB | 2 | 40 GB | 2 TB | **$5 – $7/mo** |
| Small | 2 GB | 2 | 60 GB | 3 TB | **$10 – $12/mo** |

> 💡 **Cost Tip**: Standard EC2 charges **$0.09/GB** for outbound internet data, whereas Lightsail includes **1–3 TB free**! For bandwidth-heavy apps, Lightsail is massively cheaper.

---

<a id="chapter-4"></a>

## Chapter 4 — Storage Services

### 4.1 Amazon S3 (Simple Storage Service) — Object Storage

Store unlimited files (images, videos, backups, static websites, logs) with **99.999999999% (11 nines)** durability.

#### S3 Storage Classes & Price Breakdown (`us-east-1`)

| Storage Class | Price / GB / Month | Retrieval Fee | Min Duration | Use Case |
|---|---|---|---|---|
| **S3 Standard** | **$0.023 / GB** | Free | None | Active files, images, static web assets |
| **S3 Intelligent-Tiering** | $0.023 → $0.0125 (auto) | Free | None (+$0.0025/1K objects monitor fee) | Unknown/changing access patterns |
| **S3 Standard-IA** (Infrequent) | **$0.0125 / GB** | $0.01 / GB | 30 days | Monthly backups, older user uploads |
| **S3 Glacier Instant Retrieval** | **$0.004 / GB** | $0.03 / GB | 90 days | Medical/media archives needing instant ms access |
| **S3 Glacier Flexible Retrieval** | **$0.0036 / GB** | Varies (minutes–hrs) | 90 days | Yearly compliance backups |
| **S3 Glacier Deep Archive** | **$0.00099 / GB** (~$1/TB!) | $0.02 / GB (12–48 hrs) | 180 days | Cold legal/audit archives |

#### Hidden S3 Costs to Know
1. **API Requests**: `PUT/POST/LIST` = **$0.005 per 1,000 requests**; `GET` = **$0.0004 per 1,000 requests**.
2. **Data Transfer Out**: Downloading directly from S3 to the internet costs **$0.09/GB** (after 100GB free).
   - **Cost Hack**: Put **CloudFront** in front of S3! S3 → CloudFront transfer is **$0.00**, and CloudFront gives you **1 TB/month FREE** outbound transfer!

---

### 4.2 Amazon EBS (Elastic Block Store) — Hard Drives for EC2

Network-attached SSD/HDD volumes for your EC2 instances.

| Volume Type | Price / GB / Mo | Performance | Recommendation |
|---|---|---|---|
| **`gp3` (General Purpose SSD)** | **$0.08 / GB** | 3,000 IOPS + 125 MB/s included free | ✅ **Always use `gp3`** |
| `gp2` (Older SSD) | $0.10 / GB | Scales with size (slow on small disks) | ❌ Legacy — migrate to `gp3` to save 20% |
| `io2` (Provisioned IOPS) | $0.125 / GB + IOPS fees | Ultra-high IOPS | Only for massive enterprise DBs |
| **EBS Snapshots (Backups)** | **$0.05 / GB / Mo** | Incremental backups stored in S3 | Delete old snapshots automatically! |

---

### 4.3 Amazon EFS (Elastic File System)

Shared NFS file system that multiple EC2/Lambda instances can mount simultaneously.
- **Cost**: **$0.30 / GB / month** (Standard) — nearly **4× more expensive than EBS** and **13× more than S3**. Only use when multiple servers genuinely need a shared POSIX filesystem.

---

<a id="chapter-5"></a>

## Chapter 5 — Database Services

### 5.1 Amazon RDS (Relational Database Service)

Managed PostgreSQL, MySQL, MariaDB, SQL Server, or Oracle. AWS handles backups, patching, and failover.

#### RDS PostgreSQL Price Breakdown (`us-east-1`, Single-AZ)

| Instance | vCPU | RAM | Hourly | Monthly | Best For |
|---|---|---|---|---|---|
| `db.t4g.micro` | 2 | 1 GB | $0.016 | **~$11.68/mo** | Dev, hobby apps, small prod (750 hrs Free Tier yr 1) |
| `db.t4g.small` | 2 | 2 GB | $0.032 | **~$23.36/mo** | Small-to-medium SaaS |
| `db.t4g.medium` | 2 | 4 GB | $0.065 | **~$47.45/mo** | Growing production apps |
| `db.m7g.large` | 2 | 8 GB | $0.159 | **~$116/mo** | Serious production workloads |

**Plus Storage**: `gp3` EBS = **$0.115 / GB / month** (e.g., 20 GB = $2.30/mo).
**Multi-AZ (High Availability Standby)**: **2× the instance + storage cost** (e.g., `db.t4g.small` Multi-AZ = ~$47/mo).

> 💡 **Cost-Effective Alternatives to RDS for Small Projects**:
> 1. Run PostgreSQL in Docker on a `$6/mo` EC2 `t4g.micro` (you manage backups via `pg_dump` to S3).
> 2. Use serverless Postgres providers (Neon / Supabase) with generous free tiers, or **RDS Free Tier** (750 hrs/mo of `db.t4g.micro` + 20GB storage free for 12 months).

---

### 5.2 Amazon Aurora

AWS's cloud-native, ultra-fast PostgreSQL/MySQL compatible database (up to 3–5× faster than standard RDS, auto-scaling storage up to 128 TB).
- **Aurora Serverless v2**: Scales compute per second (`ACU` = Aurora Capacity Units).
  - Price: **$0.12 per ACU-hour**. Minimum 0.5 ACU = **~$43.80/mo** minimum if kept warm (or **$0 when paused** with auto-pause enabled!).
- **Storage**: **$0.10 / GB / month** + **$0.20 per 1 million I/O requests** (use *Aurora I/O-Optimized* if I/O heavy).

---

### 5.3 Amazon DynamoDB — Serverless NoSQL Database

Key-value & document database with single-digit millisecond latency at any scale.

#### Price Breakdown
- **Always Free Tier**: **25 GB storage** + **25 WCU & 25 RCU** (~200 million requests/month FREE forever!).
- **On-Demand Mode** (pay per request — great for spiky/unknown traffic):
  - **Writes**: `$1.25 per million write request units`
  - **Reads**: `$0.25 per million read request units`
  - **Storage**: `$0.25 / GB / month`
- **Provisioned Mode**: Up to **50–70% cheaper** if traffic is predictable.

---

### 5.4 Amazon ElastiCache (Managed Redis / Valkey / Memcached)

In-memory caching for sessions, rate limiting, and speeding up DB queries.
- **Valkey (open-source Redis fork)** on `cache.t4g.micro` (0.5 GB): **~$11.68/mo** (or **30% cheaper** with Valkey vs Redis!).
- **ElastiCache Serverless**: Starts at **$0.125/GB-hour** (~$90/mo minimum — expensive for small apps; stick to `cache.t4g.micro` or self-host Redis on EC2).

---

<a id="chapter-6"></a>

## Chapter 6 — Networking & Content Delivery

### 6.1 Amazon VPC (Virtual Private Cloud)

Your isolated private network inside AWS.

```
VPC (10.0.0.0/16)
  │
  ├── Public Subnet (10.0.1.0/24) ──► Route to Internet Gateway (IGW) [FREE]
  │     └── Load Balancer (ALB) / Bastion Host
  │
  └── Private Subnet (10.0.2.0/24) ──► No direct internet access!
        ├── App Servers (EC2 / Fargate)
        └── Databases (RDS PostgreSQL)
```

#### Networking Cost Breakdown (Watch the Traps!)

| Component | Cost | Notes |
|---|---|---|
| **VPC, Subnets, Route Tables, Security Groups, Internet Gateway** | **$0.00 (FREE)** | Never costs anything |
| **Public IPv4 Address** (attached or unattached!) | **$0.005 / hr (~$3.60/mo)** | **New AWS charge since 2024!** Use IPv6 or minimize public IPs |
| **NAT Gateway** (lets Private Subnets reach internet) | **$0.045/hr (~$32.40/mo)** + **$0.045/GB processed** | 🚨 **#1 Beginner Bill Shock!** |
| **Data Transfer IN (from internet)** | **$0.00 (FREE)** | Uploading to AWS is free |
| **Data Transfer OUT (to internet)** | **$0.09 / GB** (first 100 GB/mo free across account) | Downloading/egress is expensive |
| **Cross-AZ Data Transfer** (e.g., EC2 in AZ-a talking to RDS in AZ-b) | **$0.01 / GB each way ($0.02/GB total)** | Keep chatty services in the same AZ when cost-cutting |

> 💡 **How to Avoid the $32/mo NAT Gateway Fee**:
> - For dev/small apps, put EC2 in a **Public Subnet** locked down tightly with **Security Groups**, OR
> - Use **VPC Endpoints** for S3 & DynamoDB (Gateway Endpoints are **100% FREE**!), OR
> - Use a tiny `t4g.nano` EC2 running `fck-nat` (~$3/mo instead of $32/mo).

---

### 6.2 Application Load Balancer (ALB)

Distributes HTTP/HTTPS traffic across multiple EC2/ECS targets, handles SSL/TLS certificates (free via ACM!), and routes paths (`/api` → backend, `/` → frontend).
- **Price**: **$0.0225 / hour (~$16.20 / month)** + **$0.008 per LCU-hour** (traffic/connections).
- **Cost Hack**: For tiny apps, terminate SSL with **Nginx/Caddy** on a single EC2 or use **CloudFront + API Gateway** to avoid the $16/mo ALB base fee.

---

### 6.3 Amazon CloudFront (CDN)

Caches static assets and proxies APIs globally across 450+ Edge Locations.
- **Always Free Tier**: **1 TB of Data Transfer Out** + **10,000,000 HTTP/HTTPS requests** + **2,000,000 CloudFront Function invocations** FREE every month!
- **Paid (after 1 TB)**: ~$0.085 / GB (US/EU), ~$0.109 / GB (India).
- **SSL Certificates**: **FREE** via AWS Certificate Manager (ACM).

> 💡 **Pro Tip**: Hosting a React/Next.js static site on **S3 + CloudFront** usually costs **$0.00 – $0.50/month** even with tens of thousands of visitors!

---

### 6.4 Amazon Route 53 (DNS)

- **Hosted Zone**: **$0.50 / month per domain**
- **DNS Queries**: **$0.40 per 1 million queries** (Alias queries to CloudFront/ALB/S3 are **FREE**!)
- **Cost Hack**: You can use **Cloudflare DNS for $0.00/mo** instead of Route 53 and still point to AWS CloudFront/ALB!

---

### 6.5 Amazon API Gateway

Front door for Serverless (Lambda) APIs.

| Type | Price per Million Requests | Features | Recommendation |
|---|---|---|---|
| **HTTP API (v2)** | **$1.00 / million** | Fast, JWT auth, CORS, Lambda/HTTP proxy | ✅ **Use this! 71% cheaper!** |
| **REST API (v1)** | **$3.50 / million** | API keys, usage plans, request caching, WAF | Only if you need enterprise API key throttling |
| **WebSocket API** | $1.00 / million msgs + $0.25/million connection mins | Real-time chat/dashboards | Good for serverless WebSockets |

> 💡 **Cost Hack**: **Lambda Function URLs** are **100% FREE** (no API Gateway fee at all) if you just need a simple HTTPS endpoint for a webhook or microservice!

---

<a id="chapter-7"></a>

## Chapter 7 — Messaging & Event-Driven Services

| Service | What It Does | Free Tier (Always Free) | Paid Pricing |
|---|---|---|---|
| **SQS** (Simple Queue Service) | Decouples services via message queues (e.g., background email/PDF jobs) | **1,000,000 requests/mo FREE** | **$0.40 / million** (Standard), $0.50 / million (FIFO) |
| **SNS** (Simple Notification Service) | Pub/Sub fan-out to Lambda, SQS, HTTP, Email, SMS | **1,000,000 publishes/mo FREE** | $0.50 / million publishes (SMS billed per country) |
| **EventBridge** | Serverless cron jobs (`EventBridge Scheduler`) & event routing | **14 million Scheduler invocations/mo FREE** | $1.00 / million custom events |
| **SES** (Simple Email Service) | Transactional & bulk email sending (replaces SendGrid) | 3,000 msgs/mo (first 12 mos) | **$0.10 per 1,000 emails** (cheapest email API on earth!) |

---

<a id="chapter-8"></a>

## Chapter 8 — Monitoring, Secrets & DevOps

| Service | Purpose | Pricing & Cost Trap | Cost-Effective Alternative |
|---|---|---|---|
| **CloudWatch** | Logs, Metrics, Alarms | 5 GB log ingestion free, then **$0.50/GB ingested** + $0.03/GB stored | Set **Log Retention to 7 or 14 days** (default is *Never Expire*!) |
| **Secrets Manager** | Stores & auto-rotates DB passwords/API keys | **$0.40 per secret / month** + $0.05 / 10k API calls | Use **SSM Parameter Store (Standard)** — it's **$0.00 FREE** (up to 10,000 parameters, encrypted with KMS)! |
| **CloudTrail** | Audit log of every AWS API call | First trail (management events) is **FREE** | Data events (S3 object-level) cost extra — only enable if needed |
| **AWS Amplify** | Vercel/Netlify-like CI/CD & hosting | Build: $0.01/min; Storage: $0.023/GB; Transfer: $0.15/GB | S3 + CloudFront + GitHub Actions is cheaper at scale |
| **ECR** (Container Registry) | Private Docker image registry | 500 MB free (12 mos), then **$0.10 / GB / mo** | Set lifecycle policies to delete untagged/old Docker images |

---

<a id="chapter-9"></a>

## Chapter 9 — AWS Free Tier & Billing Protection (Do This First!)

### 9.1 Three Types of AWS Free Tier

1. **12 Months Free** (from account creation):
   - 750 hrs/mo of `t2.micro` or `t3.micro` EC2
   - 750 hrs/mo of `db.t3.micro` / `db.t4g.micro` RDS + 20 GB storage
   - 5 GB S3 Standard + 20,000 GET + 2,000 PUT
   - 30 GB EBS storage
2. **Always Free** (never expires!):
   - **Lambda**: 1M requests + 400K GB-sec/mo
   - **DynamoDB**: 25 GB + 25 RCU/WCU
   - **CloudFront**: 1 TB data out + 10M requests/mo
   - **SQS / SNS**: 1M requests/mo
   - **Parameter Store**: 10,000 standard parameters
3. **Short-Term Trials** (e.g., 2 months Lightsail, 3 months SageMaker).

### 9.2 Mandatory Billing Setup (5 Minutes, Saves Thousands)

Before launching *anything*, do these 3 steps:
1. **Billing Preferences**: Enable *"Receive Free Tier Usage Alerts"* and *"Receive Billing Alerts"*.
2. **AWS Budgets**: Go to **Billing → Budgets → Create Budget → Zero-Spend Budget** (alerts you immediately if your bill crosses **$0.01**) + a **Monthly Cost Budget** (e.g., **$10/mo**).
3. **Check Cost Explorer** weekly to see exact per-service spend.

---

<a id="chapter-10"></a>

## Chapter 10 — Top 10 Hidden AWS Cost Traps & How to Avoid Them

| # | Cost Trap | Why It Happens | Fix |
|---|---|---|---|
| 1 | **NAT Gateway** (`$32+/mo`) | Created automatically by default VPC wizards for private subnets | Use Public Subnets + strict Security Groups in dev, or Gateway Endpoints (free) for S3/DynamoDB |
| 2 | **Public IPv4 Addresses** (`$3.60/mo` each) | AWS now charges $0.005/hr for EVERY IPv4 address (even unattached Elastic IPs!) | Release unused Elastic IPs; use CloudFront/ALB instead of giving every EC2 a public IP |
| 3 | **Idle RDS Databases** (`$12–$100+/mo`) | Leaving dev/staging DBs running 24/7 | Stop RDS instances when not working (auto-starts after 7 days, so use a quick EventBridge rule or run DB in Docker on EC2) |
| 4 | **CloudWatch Logs "Never Expire"** | Default log retention is forever; verbose debug logs explode bills | Set retention to **7–30 days** on every Log Group |
| 5 | **EBS Volumes Left Behind** | Terminating an EC2 instance deletes the server, sometimes leaving unattached EBS disks | Check *"Delete on termination"* or audit unattached volumes |
| 6 | **Cross-AZ Data Transfer** | Chatty microservices/DBs talking across Availability Zones ($0.02/GB) | Keep single-instance dev DB + app in the **same AZ** |
| 7 | **EKS Control Plane** (`$73/mo`) | Spinning up Kubernetes just to run 2 containers | Use **ECS + Fargate** or a single EC2 with Docker Compose |
| 8 | **Secrets Manager** (`$0.40/secret`) | Storing 25 env vars as 25 separate secrets = $10/mo | Store 1 JSON secret (`$0.40`) or use **Parameter Store Standard ($0.00)** |
| 9 | **S3 Egress Directly to Users** (`$0.09/GB`) | Serving images/videos straight from S3 URLs | Put **CloudFront** in front (1 TB/mo free!) |
| 10 | **Forgotten Snapshots & AMIs** | Old backups silently accumulating $0.05/GB/mo | Configure **AWS Data Lifecycle Manager** to auto-delete snapshots older than 14–30 days |

---

<a id="chapter-11"></a>

## Chapter 11 — Real-World Monthly Cost Breakdowns

### Scenario A: Side Project / Portfolio App
- **Stack**: React/Next.js static frontend on **S3 + CloudFront** + Serverless API (**Lambda Function URL**) + **DynamoDB** + **Cloudflare DNS**
- **Monthly Cost**: **$0.00 – $0.50 / month** (99% covered by Always Free Tier!)

### Scenario B: Early-Stage SaaS / Startup MVP (1,000–10,000 users)
- **Stack**:
  - Backend API: 1× `t4g.small` EC2 (2 vCPU, 2 GB RAM, Docker + Caddy SSL) = **$12.26/mo** (or ~$7.88 with Savings Plan)
  - Storage: 30 GB `gp3` EBS = **$2.40/mo**
  - Database: RDS `db.t4g.micro` (1 GB RAM, 20 GB `gp3`) = **$13.98/mo** (or **$0** in Year 1 Free Tier!)
  - Frontend & Media: S3 + CloudFront = **~$0.50/mo**
  - Emails: SES (10,000 emails) = **$1.00/mo**
  - Secrets: SSM Parameter Store = **$0.00**
- **Monthly Cost**: **~$16/mo (Year 1)** → **~$30/mo (Year 2+)**

### Scenario C: High-Availability Production SaaS (50,000+ users)
- **Stack**:
  - Load Balancer: 1× ALB = **~$18/mo**
  - Compute: 2× ECS Fargate tasks (0.5 vCPU, 1 GB each across 2 AZs) = **~$36/mo**
  - Database: RDS `db.t4g.medium` **Multi-AZ** (50 GB `gp3`) = **~$106/mo**
  - Cache: ElastiCache `cache.t4g.micro` Valkey = **~$12/mo**
  - CDN + S3 (100 GB assets) + SQS + SES + CloudWatch = **~$10/mo**
- **Monthly Cost**: **~$182 / month** (or ~**$130/mo** with 1-Yr Savings Plans + Reserved Instances)

---

<a id="chapter-12"></a>

## Chapter 12 — Quick Decision Cheat Sheet: Which Service Should I Pick?

| Need | Budget / Simple Choice | Scalable / Production Choice |
|---|---|---|
| **Static Website / React / Vue** | S3 + CloudFront ($0–$1/mo) | S3 + CloudFront or AWS Amplify |
| **Simple Backend / VPS** | Lightsail ($5/mo) or EC2 `t4g.micro` ($6/mo) | ECS Fargate + ALB |
| **Event / Webhook / Cron API** | Lambda + Function URL ($0/mo) | Lambda + HTTP API Gateway |
| **Relational DB (PostgreSQL)** | PostgreSQL on EC2 or RDS Free Tier | RDS Multi-AZ or Aurora |
| **NoSQL / Key-Value DB** | DynamoDB (25 GB Always Free) | DynamoDB On-Demand |
| **File / Image Uploads** | S3 Standard + CloudFront | S3 + CloudFront + Lifecycle to IA |
| **Environment Variables / Keys** | SSM Parameter Store Standard ($0) | Secrets Manager (if auto-rotation needed) |
| **Transactional Emails** | Amazon SES ($0.10 / 1,000 emails) | Amazon SES + Dedicated IP (if massive volume) |
| **Background Jobs / Queues** | SQS Standard (1M/mo Free) | SQS + Lambda / ECS Worker |
| **DNS** | Cloudflare ($0) or Route 53 ($0.50/zone) | Route 53 (with health checks & failover) |
