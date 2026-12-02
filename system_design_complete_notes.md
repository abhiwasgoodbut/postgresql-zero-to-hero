# 🏗️ System Design — Complete Zero-to-Mastery Course Notes

> **What this covers**: Everything you need to design scalable, reliable, production-grade distributed systems — from core building blocks (Load Balancers, Caching, Sharding, Consistent Hashing, Kafka, Rate Limiters) to **6 complete real-world case studies** (TinyURL, WhatsApp, Instagram, YouTube, Uber, Rate Limiter) and a step-by-step **System Design Interview & Architecture Framework**.
>
> **How to read this**: Don't memorize architectures — learn **why** each component exists and **what trade-off** it solves.

---

## 📑 Table of Contents

1. [Chapter 1 — What is System Design & Core Trade-Offs](#chapter-1)
2. [Chapter 2 — Back-of-the-Envelope Estimation (Capacity Planning)](#chapter-2)
3. [Chapter 3 — Networking, APIs & Real-Time Protocols](#chapter-3)
4. [Chapter 4 — Load Balancing & Reverse Proxies](#chapter-4)
5. [Chapter 5 — Caching (Making Systems Fast)](#chapter-5)
6. [Chapter 6 — Databases at Scale (Replication, Sharding, CAP Theorem)](#chapter-6)
7. [Chapter 7 — Asynchronous Processing, Queues & Event-Driven Systems](#chapter-7)
8. [Chapter 8 — Monolith vs Microservices, API Gateways & Rate Limiting](#chapter-8)
9. [Chapter 9 — Distributed Systems Fundamentals (Snowflake IDs, Bloom Filters, Consensus)](#chapter-9)
10. [Chapter 10 — Observability, Reliability & Disaster Recovery](#chapter-10)
11. [Chapter 11 — 6 Complete Real-World System Design Case Studies](#chapter-11)
12. [Chapter 12 — The 4-Step System Design Framework & Cheat Sheet](#chapter-12)

---

<a id="chapter-1"></a>

## Chapter 1 — What is System Design & Core Trade-Offs

System design is the art of choosing the right architecture, components, and data flow to satisfy a product's **functional** and **non-functional** requirements under real-world constraints (cost, latency, traffic spikes, hardware failures).

### 1.1 Functional vs Non-Functional Requirements

| Type | What It Means | Example (Instagram) |
|---|---|---|
| **Functional** | What the system *does* (features) | Upload photos, follow users, view home feed, like/comment |
| **Non-Functional** | How *well* the system performs | 99.99% availability, feed loads in `< 200ms`, handles 500M DAU, no lost photos |

### 1.2 Core System Qualities

- **Scalability**: Ability to handle growing traffic/data without degrading performance.
  - **Vertical Scaling (Scale Up)**: Buy a bigger machine (more CPU/RAM). Simple, no code changes, **hits a hardware ceiling** & has a Single Point of Failure (SPOF).
  - **Horizontal Scaling (Scale Out)**: Add more machines behind a load balancer. Infinitely scalable & fault-tolerant, **requires statelessness & distributed coordination**.
- **Availability**: Percentage of time the system is operational.

| Availability % | Downtime per Year | Downtime per Month |
|---|---|---|
| **99%** (Two 9s) | 3.65 days | 7.31 hours |
| **99.9%** (Three 9s) | 8.77 hours | 43.83 minutes |
| **99.99%** (Four 9s) | 52.60 minutes | 4.38 minutes |
| **99.999%** (Five 9s) | 5.26 minutes | 26.30 seconds |

- **Reliability**: Probability that a system performs its intended function correctly without data loss or corruption, even when parts fail.
- **Latency vs Throughput**:
  - **Latency**: Time taken for *one* request to complete (e.g., `50ms`).
  - **Throughput**: Number of requests handled per unit time (e.g., `10,000 QPS`).
  - **Goal**: Maximize throughput while keeping **p99 latency** (99th percentile — the slowest 1% of requests) low.

---

<a id="chapter-2"></a>

## Chapter 2 — Back-of-the-Envelope Estimation

You don't need exact math in system design — you need **order-of-magnitude** accuracy to pick the right database, cache size, and server count.

### 2.1 Essential Numbers Every Engineer Should Know

#### Latency Numbers (Approximate)
| Operation | Latency |
|---|---|
| L1 / L2 CPU Cache | `0.5 – 7 ns` |
| Main Memory (RAM) reference | `100 ns` |
| Redis / Memcached network hop (same DC) | `0.5 ms` |
| SSD Random Read | `150 µs (0.15 ms)` |
| PostgreSQL indexed query | `1 – 10 ms` |
| Network packet round-trip (US East ↔ Europe) | `70 – 150 ms` |

#### Data Size & Time Shortcuts
- **1 day** = `86,400 seconds` ≈ **`10⁵` seconds** (use `100,000` for quick mental math!)
- **1 million requests/day** ≈ `1,000,000 / 100,000` ≈ **`10 QPS`** (average), **`20–30 QPS`** (peak)
- **100 million requests/day** ≈ **`1,000 QPS`** (average), **`2,000–3,000 QPS`** (peak)
- `1 KB` = $10^3$ bytes | `1 MB` = $10^6$ | `1 GB` = $10^9$ | `1 TB` = $10^{12}$ | `1 PB` = $10^{15}$

### 2.2 Worked Estimation Example (Twitter/X Clone)
- **DAU (Daily Active Users)**: `100 Million`
- **Writes**: Each user posts `0.5` tweets/day → `50M tweets/day` → `50M / 10⁵` = **`500 Write QPS`** (Peak ≈ `1,500 QPS`).
- **Reads**: Each user views `50` timelines/day → `5B reads/day` → `5B / 10⁵` = **`50,000 Read QPS`** (Peak ≈ `150,000 QPS`).
- **Read:Write Ratio**: **100:1** → Instantly tells you this is **heavily read-dominant** → **You MUST use Caching + Read Replicas + Fan-out!**
- **Storage**: `50M tweets/day × 500 bytes` = `25 GB/day` ≈ `9 TB/year` (text only; media goes to S3 + CDN).

---

<a id="chapter-3"></a>

## Chapter 3 — Networking, APIs & Real-Time Protocols

### 3.1 Request Lifecycle (From Browser to Backend)

```
User Browser
   │ 1. DNS Lookup (Route 53 / Cloudflare) → Gets IP address
   ▼
CDN Edge (CloudFront) ──► Serves static files (HTML/JS/images) directly
   │ 2. API request forwarded to Origin
   ▼
Load Balancer (ALB / Nginx) ──► Terminates TLS/HTTPS, routes to healthy server
   │
   ▼
Stateless Web/API Servers ──► Talks to Cache (Redis) & Database (Postgres)
```

### 3.2 API Protocols Compared

| Protocol | Transport | Data Format | Best For |
|---|---|---|---|
| **REST** | HTTP/1.1 or HTTP/2 | JSON | Public APIs, CRUD web/mobile apps (universal standard) |
| **GraphQL** | HTTP POST | JSON | Complex frontends needing flexible nested queries without over-fetching |
| **gRPC** | HTTP/2 | Protocol Buffers (binary) | **Internal microservice-to-microservice** calls (5–10× faster than JSON) |

### 3.3 Real-Time Communication Patterns

| Pattern | How It Works | Pros / Cons | Use Case |
|---|---|---|---|
| **Short Polling** | Client asks server *"Any updates?"* every 3s | Simple, wastes bandwidth & server CPU | Legacy dashboards |
| **Long Polling** | Server holds request open until new data arrives, then responds | Fewer empty responses, still holds open HTTP connections | Simple notifications |
| **Server-Sent Events (SSE)** | Unidirectional stream from **Server → Client** over HTTP | Lightweight, auto-reconnects, works over standard HTTP | Live stock tickers, AI streaming (ChatGPT), news feeds |
| **WebSockets** | Full-duplex, bidirectional persistent TCP connection | Lowest latency, **2-way**, stateful (harder to scale across servers) | Chat apps (WhatsApp), multiplayer games, collaborative docs |

---

<a id="chapter-4"></a>

## Chapter 4 — Load Balancing & Reverse Proxies

A **Load Balancer (LB)** sits in front of your servers and distributes incoming traffic so no single server is overwhelmed.

### 4.1 Layer 4 (L4) vs Layer 7 (L7) Load Balancing

| Feature | L4 Load Balancer (Transport) | L7 Load Balancer (Application) |
|---|---|---|
| **Inspects** | IP Address + TCP/UDP Port only | Full HTTP headers, URL path, cookies, JWT |
| **Speed** | Ultra-fast (just forwards packets) | Slightly slower (terminates TLS, parses HTTP) |
| **Smart Routing** | ❌ No | ✅ Yes (`/api/*` → Backend, `/img/*` → Media service) |
| **AWS Example** | Network Load Balancer (NLB) | Application Load Balancer (ALB) |

### 4.2 Load Balancing Algorithms

| Algorithm | How It Works | When to Use |
|---|---|---|
| **Round Robin** | 1 → 2 → 3 → 1 → 2 → 3 | All servers have equal specs and requests take similar time |
| **Weighted Round Robin** | Bigger servers get more requests | Mixed hardware sizes |
| **Least Connections** | Sends to server with fewest active connections | Long-lived requests (WebSockets, heavy DB queries) |
| **IP Hash** | `hash(client_ip) % num_servers` | Sticky sessions (avoid if possible; store sessions in Redis instead!) |
| **Consistent Hashing** | Maps both servers and keys onto a `0–360°` hash ring | Distributed caches & sharded databases (minimizes re-hashing when nodes join/leave) |

---

<a id="chapter-5"></a>

## Chapter 5 — Caching (Making Systems Fast)

Caching stores frequently accessed data in ultra-fast **RAM** (Redis / Memcached) instead of hitting the disk-based Database every time.

### 5.1 Caching Strategies

| Strategy | Read Path | Write Path | Pros & Cons |
|---|---|---|---|
| **Cache-Aside (Lazy Loading)** | Check Cache → Miss? Read DB → Save to Cache → Return | Write to DB, **invalidate (delete)** Cache key | ✅ Most popular; only caches needed data. ❌ First request is a cache miss |
| **Write-Through** | Read from Cache | Write to Cache **AND** DB synchronously | ✅ Cache is always fresh. ❌ Higher write latency |
| **Write-Back (Write-Behind)** | Read from Cache | Write to Cache only; flush to DB asynchronously in batches | ✅ Ultra-fast writes. ❌ Risk of data loss if cache crashes before flush |

### 5.2 Eviction Policies (When Cache RAM is Full)
- **LRU (Least Recently Used)**: Evicts the item not accessed for the longest time (**default & best for most apps**).
- **LFU (Least Frequently Used)**: Evicts the item with the fewest total hits.
- **TTL (Time To Live)**: Auto-expires keys after $N$ seconds (prevents stale data).

### 5.3 Classic Cache Failure Modes & Fixes

| Problem | What Happens | Fix |
|---|---|---|
| **Cache Stampede (Thundering Herd)** | Popular key expires → 10,000 concurrent requests miss cache and crush the DB | Use **mutex/singleflight locks** (only 1 request fetches DB), or refresh proactively before TTL expires |
| **Cache Penetration** | Attackers query non-existent IDs (`id = -999`) → misses cache AND hits DB every time | Cache `null` values with short TTL, or use a **Bloom Filter** in front |
| **Hot Key Problem** | 1 viral celebrity profile gets 1M req/s → overwhelms a single Redis shard | Add **local in-memory L1 cache** on app servers, or replicate hot key across multiple Redis keys (`key_1..key_N`) |

---

<a id="chapter-6"></a>

## Chapter 6 — Databases at Scale

### 6.1 SQL vs NoSQL — How to Choose

| Choose **SQL (PostgreSQL / MySQL)** When: | Choose **NoSQL (DynamoDB / MongoDB / Cassandra)** When: |
|---|---|
| You need **ACID transactions** (payments, banking, inventory) | You need **massive write throughput** (IoT logs, analytics, chat messages) |
| Data is **highly relational** with complex JOINs | Schema is flexible or rapidly evolving |
| Data fits comfortably on 1–few nodes (< 10 TB) | You need effortless horizontal sharding out-of-the-box |

### 6.2 Replication (Scaling Reads & High Availability)

```
Writes ──► [ Leader (Primary) DB ]
                  │
      ┌───────────┼───────────┐ (Async/Sync replication)
      ▼           ▼           ▼
[ Follower 1 ] [ Follower 2 ] [ Follower 3 ]  ◄── Reads distributed here!
```

- **Leader-Follower (Master-Replica)**: All writes go to Leader; reads scale across Followers.
  - **Replication Lag**: Followers can be milliseconds behind Leader. Fix *"Read-your-own-writes"* by reading a user's own profile from Leader for a few seconds after an update.
- **Multi-Leader**: Multiple Leaders (e.g., US Leader + EU Leader) for multi-region writes. Requires conflict resolution (Last-Write-Wins or CRDTs).

### 6.3 Sharding / Partitioning (Scaling Writes & Storage)

When 1 database can't hold all the data or handle all the writes, split rows horizontally across multiple independent DBs (**Shards**).

- **Range-Based Sharding**: `user_id` 1–1M → Shard A, 1M–2M → Shard B. (Risk: **Hotspots** if all new users are active).
- **Hash-Based Sharding**: `shard = hash(user_id) % N`. Even distribution, **hard to add new shards** unless using **Consistent Hashing**.
- **Directory-Based**: A lookup service maps `tenant_id → shard_id`. Flexible, but lookup table becomes a critical dependency.

> ⚠️ **Sharding Downsides**: You lose cross-shard `JOIN`s, foreign keys, and simple ACID transactions. **Don't shard until you've already tried**: Indexing → Caching → Read Replicas → Vertical Scaling!

### 6.4 CAP & PACELC Theorems

- **CAP Theorem**: In a distributed system, during a **Network Partition (P)** (which *always* happens in real networks), you must choose between:
  - **CP (Consistency + Partition Tolerance)**: Reject writes/reads if nodes can't agree (e.g., Banking, Zookeeper, HBase).
  - **AP (Availability + Partition Tolerance)**: Keep serving requests even if data might be slightly stale (e.g., Social feeds, DNS, DynamoDB, Cassandra).
- **PACELC**: Even when there is *no* partition (**E**lse), you trade off **L**atency vs **C**onsistency.

---

<a id="chapter-7"></a>

## Chapter 7 — Asynchronous Processing, Queues & Event-Driven Systems

Never make a user wait 5 seconds on an HTTP request for work that can happen in the background (sending emails, resizing videos, generating PDFs, updating analytics).

```
User ──► API Server ──► Pushes job to Queue ──► Returns "202 Accepted" in 20ms!
                              │
                              ▼
                        [ Worker Pool ] ──► Processes job asynchronously
```

### 7.1 Message Queue vs Event Stream

| Feature | Message Queue (RabbitMQ / AWS SQS) | Event Stream (Apache Kafka / Kinesis) |
|---|---|---|
| **Model** | Point-to-point: Message deleted once acknowledged by 1 consumer | Append-only distributed log: Events stay for days/weeks; **multiple consumers** can replay |
| **Ordering** | Best-effort (or FIFO queues at lower throughput) | Strict ordering **within a Partition** |
| **Throughput** | 10K – 100K msgs/sec | **Millions of events/sec** |
| **Use Case** | Background jobs (emails, image resize, order processing) | Real-time analytics, clickstreams, CDC, event sourcing |

### 7.2 Reliability Patterns for Queues
- **Idempotency**: Consumers may receive the same message twice (*At-Least-Once Delivery*). Store a unique `idempotency_key` in DB/Redis so processing twice produces the exact same result (no double-charging!).
- **Dead Letter Queue (DLQ)**: If a message fails 3–5 retries, move it to a DLQ for manual inspection instead of blocking the queue forever.
- **Transactional Outbox Pattern**: Write business data + an `outbox` event row inside the **same SQL transaction**, then a relay worker publishes to Kafka/SQS — guarantees DB and Queue never go out of sync.

---

<a id="chapter-8"></a>

## Chapter 8 — Monolith vs Microservices, API Gateways & Rate Limiting

### 8.1 Modular Monolith vs Microservices

| Architecture | Pros | Cons | When to Use |
|---|---|---|---|
| **Modular Monolith** | Fast dev, simple deploys, ACID DB transactions, zero network latency | Single codebase/runtime scaling | **Startups, MVPs, teams < 20 devs** (90% of apps!) |
| **Microservices** | Independent deployments, tech flexibility, isolated scaling | Distributed transactions, network latency, complex debugging & DevOps | **Large orgs (50+ devs)** with distinct scaling bottlenecks |

### 8.2 API Gateway Responsibilities
Single entry point for all clients:
1. **Authentication & JWT validation**
2. **Rate Limiting & DDoS protection**
3. **Request routing** (`/users` → User Service, `/orders` → Order Service)
4. **SSL termination & Response caching**

### 8.3 Rate Limiting Algorithms

Protects your API from abuse, bots, and cascading failures. Usually implemented in **Redis** using atomic Lua scripts.

| Algorithm | How It Works | Pros / Cons |
|---|---|---|
| **Token Bucket** | Bucket holds max $N$ tokens, refills at $R$/sec. Each request consumes 1 token. | ✅ Allows short bursts; memory efficient (used by Stripe, AWS) |
| **Leaky Bucket** | Requests enter a fixed-size queue and leak out at a constant rate. | ✅ Smooths traffic spikes into steady output |
| **Fixed Window Counter** | Count requests in `12:00–12:01` window. | ❌ Burst at window boundary (`12:00:59` + `12:01:01` = 2× limit) |
| **Sliding Window Log / Counter** | Tracks timestamps or weighted overlap of previous + current window. | ✅ Accurate, no boundary spike; slightly more memory |

---

<a id="chapter-9"></a>

## Chapter 9 — Distributed Systems Fundamentals

### 9.1 Unique ID Generation (Twitter Snowflake)
Auto-increment IDs (`1, 2, 3...`) break when sharded across multiple DBs and leak business metrics.
- **UUID v4**: 128-bit random. Easy, zero coordination, **bad for SQL B-Tree indexes** (random inserts cause page splits).
- **ULID / UUID v7**: 128-bit, **time-sortable** + random. Great for DB indexes!
- **Snowflake ID (64-bit integer)**: Fits in a `BIGINT`, time-sortable, zero DB coordination:
  `[1 bit unused] [41 bits timestamp (69 yrs)] [10 bits machine ID (1,024 nodes)] [12 bits sequence (4,096 IDs/ms)]`

### 9.2 Bloom Filters
A probabilistic, ultra-compact bit array that answers **"Is element X in the set?"**:
- Returns **"Definitely NO"** (100% accurate) or **"Probably YES"** (small false-positive rate).
- **Use case**: Checking if a username is taken, blocking malicious URLs, or preventing cache penetration before querying DB.

### 9.3 Circuit Breaker Pattern
If Downstream Service B is failing/timing out, Service A stops calling it for 30 seconds (*Open* state) and returns a fallback immediately instead of exhausting all threads waiting. Periodically tests 1 request (*Half-Open*) to see if Service B recovered.

---

<a id="chapter-10"></a>

## Chapter 10 — Observability, Reliability & Disaster Recovery

### 10.1 The 3 Pillars of Observability
1. **Logs** (Structured JSON events — ELK Stack / CloudWatch / Loki): *"What happened at 14:02:11?"*
2. **Metrics** (Time-series numbers — Prometheus + Grafana): *"What is p99 latency and CPU right now?"*
3. **Distributed Tracing** (OpenTelemetry / Jaeger): Follows a single `trace_id` across 10 microservices to pinpoint which hop is slow.

### 10.2 SLIs, SLOs, and SLAs
- **SLI (Indicator)**: Measured metric (e.g., `p99 latency = 180ms`).
- **SLO (Objective)**: Internal target (e.g., `99.9% of requests < 200ms`).
- **SLA (Agreement)**: Legal contract with customers + financial penalty if breached.

### 10.3 Disaster Recovery Metrics
- **RPO (Recovery Point Objective)**: Max acceptable **data loss** (e.g., `5 minutes` → continuous WAL/binlog backups).
- **RTO (Recovery Time Objective)**: Max acceptable **downtime** to restore service (e.g., `15 minutes` → automated Multi-AZ failover).

---

<a id="chapter-11"></a>

## Chapter 11 — 6 Complete Real-World System Design Case Studies

---

### Case Study 1: URL Shortener (TinyURL / bit.ly)

- **Requirements**: Shorten long URLs (`POST /shorten`), redirect short URL (`GET /{code}` → `301/302`), 100M new URLs/month, 100:1 read:write ratio (`~4,000 Read QPS`, `~40 Write QPS`).
- **Key Design Choices**:
  - **Short Code Length**: Base62 (`a-z, A-Z, 0-9`) with **7 characters** = $62^7 \approx 3.5\text{ Trillion}$ unique URLs!
  - **Collision-Free Generation**: Use a distributed ID generator (Snowflake or Redis counter range) and Base62-encode the ID — **zero collisions, no DB lookup needed**.
  - **301 vs 302 Redirect**: `301 Moved Permanently` is cached by browsers (reduces server load, **breaks analytics**); `302 Found` hits your server every time (**use `302` if you need click analytics**).
- **Architecture**:
  ```
  Client ──► Load Balancer ──► API Servers ──► Redis Cache (hot URLs, 80/20 rule)
                                    │                  │ (on miss)
                                    ▼                  ▼
                              Kafka (Click Analytics)  PostgreSQL / DynamoDB (sharded by short_code)
  ```

---

### Case Study 2: Distributed Rate Limiter

- **Requirements**: Limit users to `100 req/min` per IP or `user_id`, `< 5ms` overhead, works across 50 API servers.
- **Architecture**:
  - Place rate limiter at the **API Gateway** (or middleware).
  - Store counters in a **Redis Cluster** using **Token Bucket** or **Sliding Window** implemented as an **atomic Lua script** (prevents race conditions between read-check-increment).
  - **Fail-Open**: If Redis goes down, let requests pass (log alert) rather than taking down the entire site!
  - Return HTTP `429 Too Many Requests` with `X-RateLimit-Remaining` and `Retry-After` headers.

---

### Case Study 3: Real-Time Chat System (WhatsApp)

- **Requirements**: 1-on-1 & group chat (up to 500 members), online/last-seen status, sent/delivered/read receipts, persistent history, 500M DAU.
- **Architecture**:
  ```
  User A ──(WebSocket)──► Chat Server 1 ──► Message Queue (Kafka) ──► Chat Server 2 ──(WebSocket)──► User B
                                │                                           │
                                ▼                                           ▼ (if User B offline)
                        Cassandra / ScyllaDB                         Push Notification Service
                        (partitioned by chat_id,                     (APNs / FCM)
                         clustered by message_id)
  ```
- **Key Design Choices**:
  - **Protocol**: Persistent **WebSockets** between client and Chat Servers.
  - **Service Discovery**: Redis maps `user_id → chat_server_id` so Server 1 knows where User B is connected.
  - **Database**: **Cassandra / ScyllaDB** (or DynamoDB) — built for massive write throughput and fast sequential reads of recent messages by `(chat_id, message_id)`.
  - **Presence (Online/Offline)**: Client sends a lightweight heartbeat every `30s` to a Presence Service (stored in Redis with `TTL = 35s`).

---

### Case Study 4: Social Media News Feed (Instagram / X)

- **Requirements**: Users post photos/updates, follow people, and view a chronological/ranked home feed in `< 200ms`. Read-heavy (`100:1`).
- **The Core Problem — Fan-Out**:
  - **Fan-Out on Write (Push Model)**: When Alice posts, immediately push her `post_id` into the pre-computed Redis Feed list of all her followers.
    - ✅ Home feed load is instant (`O(1)` Redis read).
    - ❌ **Celebrity Problem**: If Cristiano Ronaldo (600M followers) posts, pushing to 600M feeds takes hours!
  - **Fan-Out on Read (Pull Model)**: Compute feed dynamically at read time by querying posts from everyone you follow.
    - ✅ Zero write amplification for celebrities.
    - ❌ Slow reads if a user follows 2,000 accounts.
  - **Hybrid Solution (Industry Standard)**: **Push** for normal users (`< 10K followers`), **Pull** for celebrities (merge celebrity posts at read time!).

---

### Case Study 5: Video Streaming Platform (YouTube / Netflix)

- **Requirements**: Upload large videos (GBs), transcode to multiple resolutions (`360p, 720p, 1080p, 4K`), stream smoothly worldwide with zero buffering.
- **Architecture**:
  1. **Direct-to-S3 Upload**: Client gets a **Pre-Signed S3 URL** from API and uploads directly to S3 (never proxy GBs of video through your API servers!).
  2. **Transcoding Pipeline**: S3 upload triggers EventBridge/SQS → Distributed **Transcoding Workers (FFmpeg)** split video into **2–6 second chunks** in multiple resolutions + bitrates (**HLS / MPEG-DASH** formats) for **Adaptive Bitrate Streaming**.
  3. **Delivery**: Processed video segments are stored in S3 and served globally via **CDN (CloudFront)** — 95%+ of traffic never hits your origin!

---

### Case Study 6: Ride-Sharing Location Engine (Uber)

- **Requirements**: 1M+ active drivers sending GPS `(lat, lng)` every `4 seconds` (`250,000 writes/sec`), riders find nearby drivers within `3km` in `< 100ms`.
- **Key Design Choices**:
  - **Geospatial Indexing**: Standard SQL `BETWEEN lat AND lng` is too slow. Convert 2D `(lat, lng)` into a 1D string/integer using **Geohash**, **Google S2 Geometry**, or **Uber H3 (Hexagons)**.
  - **Storage**: Keep active driver locations in **in-memory Redis** (`GEOADD` / `GEORADIUS`) or custom sharded in-memory QuadTree/H3 index — GPS pings expire in 15s and don't need slow disk writes (only trip history goes to PostgreSQL/Cassandra).

---

<a id="chapter-12"></a>

## Chapter 12 — The 4-Step System Design Framework & Cheat Sheet

Whenever you design a system (for work or an interview), follow this exact **45-minute playbook**:

| Step | Time | What to Do |
|---|---|---|
| **1. Clarify & Scope** | 5 min | Ask 3–4 questions. Nail down **Functional** (3 core features) + **Non-Functional** (DAU, read/write ratio, latency, consistency). |
| **2. Back-of-Envelope Math** | 5 min | Calculate **Read QPS**, **Write QPS**, and **Storage/year**. This justifies caching, sharding, and CDN. |
| **3. High-Level Design** | 15 min | Draw boxes: `Client → LB → API → Cache → DB → Queue/CDN`. Define 2–3 core API endpoints & DB schema. |
| **4. Deep Dive & Bottlenecks** | 20 min | Address Single Points of Failure (SPOFs), database sharding, caching edge cases, async queues, and monitoring. |

### Quick Technology Selection Cheat Sheet

| Problem | Reach For |
|---|---|
| Static assets, images, videos | **Object Storage (S3) + CDN (CloudFront)** |
| Fast reads, sessions, rate limits, leaderboards | **Redis / Valkey** |
| Transactions, user accounts, orders, relational data | **PostgreSQL** (+ Read Replicas) |
| Massive write throughput, time-series, chat history | **Cassandra / ScyllaDB / DynamoDB** |
| Full-text search, autocomplete, log analytics | **Elasticsearch / OpenSearch** |
| Background jobs, decoupling microservices | **SQS / RabbitMQ** |
| High-throughput event streaming, analytics, CDC | **Apache Kafka** |
| Location / nearby search | **Redis GEO / Uber H3 / Geohash / PostGIS** |
| Service-to-service internal RPC | **gRPC (Protobuf)** |
