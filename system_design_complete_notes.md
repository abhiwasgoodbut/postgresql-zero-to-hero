# 🏗️ System Design — Complete Zero-to-Mastery Course

> **Honest promise**: This is **not** a surface-level cheat sheet. Every concept is explained from first principles — **how it works internally**, **when it breaks**, **concrete schemas/code/configs**, **exact trade-offs**, and **8 full end-to-end production case studies** with capacity math, APIs, database schemas, and failure handling.
>
> **How to study this**:
> 1. **Chapters 1–5**: Master how requests travel, get balanced, and get cached.
> 2. **Chapters 6–10**: Master databases at scale, queues, distributed locks, consensus, and search.
> 3. **Chapters 11–13**: See how everything fits together in observability, security, and **8 full real-world architectures**.

---

## 📑 Table of Contents

1. [Chapter 1 — System Design Foundations & Core Trade-Offs](#chapter-1)
2. [Chapter 2 — Back-of-the-Envelope Estimation (Capacity Math)](#chapter-2)
3. [Chapter 3 — Networking, Protocols & Real-Time Communication](#chapter-3)
4. [Chapter 4 — DNS, CDN, Reverse Proxies & Load Balancing](#chapter-4)
5. [Chapter 5 — Caching Deep Dive (Strategies, Redis Internals & Failure Modes)](#chapter-5)
6. [Chapter 6 — Storage & Databases Deep Dive (B-Tree vs LSM, ACID, Replication, Sharding, CAP)](#chapter-6)
7. [Chapter 7 — Asynchronous Processing, Message Queues & Apache Kafka](#chapter-7)
8. [Chapter 8 — Architecture Patterns: Monolith vs Microservices, API Gateways & Rate Limiting](#chapter-8)
9. [Chapter 9 — Distributed Systems Fundamentals (Clocks, Consensus, Locks, Snowflake, Bloom Filters)](#chapter-9)
10. [Chapter 10 — Search Engines, Data Pipelines & File Storage](#chapter-10)
11. [Chapter 11 — Observability, Reliability, Security & Disaster Recovery](#chapter-11)
12. [Chapter 12 — 8 Complete Real-World System Design Case Studies](#chapter-12)
    - [12.1 URL Shortener (TinyURL / bit.ly)](#case-1)
    - [12.2 Distributed Rate Limiter](#case-2)
    - [12.3 Real-Time Chat System (WhatsApp)](#case-3)
    - [12.4 Social Media News Feed (Instagram / X)](#case-4)
    - [12.5 Video Streaming Platform (YouTube / Netflix)](#case-5)
    - [12.6 Ride-Sharing & Location Engine (Uber)](#case-6)
    - [12.7 Payment & E-Commerce Checkout System (Stripe / Amazon)](#case-7)
    - [12.8 Search Autocomplete / Typeahead (Google Search)](#case-8)
13. [Chapter 13 — The 45-Minute System Design Playbook & Anti-Patterns](#chapter-13)

---

<a id="chapter-1"></a>

## Chapter 1 — System Design Foundations & Core Trade-Offs

### 1.1 What Is System Design Actually About?

Writing a single backend that works for 10 users on `localhost` is easy. System design begins when your application needs to serve **millions of users simultaneously**, survive **servers crashing at 3 AM**, keep **latency under 200ms worldwide**, and never **lose a dollar or corrupt a record** — all without bankrupting the company on cloud bills.

Every system design problem reduces to balancing **5 competing forces**:

```
                  Scalability
                 /           \
         Cost ──               ── Latency
                 \           /
          Consistency ─── Availability
```

You can never maximize all 5 at once. Senior engineers don't say *"X is best"* — they say *"X improves latency by 10×, at the cost of eventual consistency and +$200/mo in Redis RAM."*

---

### 1.2 Functional vs Non-Functional Requirements

| Category | Definition | Questions to Ask | Example (Uber) |
|---|---|---|---|
| **Functional** | Core features the product performs | Who are the users? What are the exact flows? What is out of scope? | Rider requests ride; Driver updates GPS; System matches driver; Trip payment |
| **Non-Functional** | Quality attributes & constraints | Scale (DAU/QPS)? Latency target? Availability? Consistency? Data retention? | `< 100ms` nearby driver lookup; `99.99%` uptime; 1M active drivers sending GPS every 4s |

---

### 1.3 Scalability: Vertical vs Horizontal Scaling

#### Vertical Scaling (Scale Up)
Upgrade a single machine: 4 vCPU / 8 GB RAM → 64 vCPU / 512 GB RAM.
- **Pros**: Zero application code changes, no distributed state headaches, single DB handles ACID transactions trivially.
- **Cons**:
  - **Hard hardware ceiling** (you can't buy a 10,000-core CPU).
  - **Exponential cost** (a 64-core cloud server often costs more than 16× 4-core servers).
  - **Single Point of Failure (SPOF)**: If that one box dies or needs a kernel reboot, your entire product goes down.

#### Horizontal Scaling (Scale Out)
Add more commodity servers (`Server 1, Server 2, ..., Server N`) behind a Load Balancer.
- **Pros**: Virtually unlimited scale, fault tolerant (if 1 server dies, others take over), linear cost growth, zero-downtime rolling deploys.
- **Cons**:
  - **App servers MUST be stateless** (you cannot store login sessions or uploaded files on local server disk — store sessions in Redis, files in S3).
  - **Databases don't scale horizontally easily** (requires replication, sharding, and careful consistency trade-offs).
  - **Network complexity**: Services must communicate over unreliable networks.

> **Golden Rule**: Start simple (vertical + stateless app servers + managed DB), and scale horizontally **where the bottleneck actually is**.

---

### 1.4 Availability, Reliability & Fault Tolerance

- **Reliability**: The system does the *right thing* (no data corruption, no lost payments, accurate results) even when faults occur.
- **Availability**: The system responds when asked (`Uptime / Total Time`).
  - *Note*: A system can be **available but unreliable** (returns `200 OK` with corrupted/wrong data) or **reliable but unavailable** (refuses writes during network outage to protect money).

| Availability | Allowed Downtime / Year | Allowed Downtime / Month | Typical Architecture Required |
|---|---|---|---|
| **99%** ("Two 9s") | 3.65 days | 7.3 hours | Single server + manual restarts |
| **99.9%** ("Three 9s") | 8.77 hours | 43.8 minutes | Load balancer + 2 app servers + DB primary/standby |
| **99.99%** ("Four 9s") | 52.6 minutes | 4.38 minutes | Multi-AZ active-active, automated failover, zero-downtime deploys |
| **99.999%** ("Five 9s") | 5.26 minutes | 26.3 seconds | Multi-Region active-active, global DNS failover, chaos testing |

#### Availability Math (Why Dependencies Multiply Against You)
- **Series (both must work)**: If Service A (99.9%) depends synchronously on Service B (99.9%):
  $$\text{Total Availability} = 0.999 \times 0.999 = 99.8\%$$
  *If you chain 10 microservices synchronously at 99.9% each, total availability drops to $0.999^{10} = 99.0\%$!*
- **Parallel (redundant backups)**: If you have two independent servers at 99% each behind a load balancer:
  $$\text{Total Availability} = 1 - (0.01 \times 0.01) = 99.99\%$$

---

### 1.5 Latency vs Throughput & Percentiles (Why Averages Lie!)

- **Latency**: Duration of a single request (ms).
- **Throughput**: Volume of work completed per second (`QPS` = Queries Per Second, `RPS` = Requests Per Second).

#### Why You NEVER Measure Performance by "Average Latency"
Suppose 99 requests take `10ms` and 1 request takes `10,000ms` (10 seconds):
- **Average (mean)** = `109ms` → Looks totally fine!
- **p50 (median)** = `10ms` → 50% of requests are faster than 10ms.
- **p95** = `10ms` → 95% of requests are faster than 10ms.
- **p99 (Tail Latency)** = `10,000ms` → Your **paying power users** (who have the biggest shopping carts / longest feeds!) hit that 10-second freeze!

Always design for **p95 and p99 tail latency**.

---

<a id="chapter-2"></a>

## Chapter 2 — Back-of-the-Envelope Estimation (Capacity Math)

Before drawing boxes, calculate **Traffic (QPS)**, **Storage**, **Memory (Cache)**, and **Bandwidth**. Why? Because `500 QPS` fits on a single PostgreSQL node, whereas `500,000 QPS` demands sharding, caching, and queues.

### 2.1 Numbers Every System Designer Must Memorize

#### Latency Ladder (Relative Scale Makes It Unforgettable)
If **1 CPU cycle (0.3 ns)** = **1 second** to a human:
- **L1 Cache** (`1 ns`) ≈ `3 seconds`
- **RAM access** (`100 ns`) ≈ `5 minutes`
- **NVMe SSD Random Read** (`100 µs`) ≈ `3.8 days`
- **Redis call in same datacenter** (`500 µs`) ≈ `19 days`
- **PostgreSQL indexed query** (`5 ms`) ≈ `6 months`
- **Network packet US ↔ Europe** (`150 ms`) ≈ **`15 years`**!

*Lesson*: Network round-trips and disk seeks are orders of magnitude slower than RAM. **Batch calls, cache in RAM, and put CDNs near users.**

#### Quick Mental Math Conversions
- **Seconds in a day**: `86,400` → Round to **`100,000` ($10^5$)** for effortless division!
- **Seconds in a month**: `2.5 million` ($2.5 \times 10^6$).
- **Seconds in a year**: `31.5 million` ($\approx 3 \times 10^7$).
- **1 Million requests/day** = $\frac{10^6}{10^5} = \mathbf{10\text{ QPS}}$ average (and **2–3× peak = 25 QPS**).
- **100 Million requests/day** = $\mathbf{1,000\text{ QPS}}$ average (**2,500–3,000 QPS peak**).
- **1 Billion requests/day** = $\mathbf{10,000\text{ QPS}}$ average (**25,000–30,000 QPS peak**).

#### Data Size Rules of Thumb
- 1 ASCII character = `1 byte` | 1 UTF-8 character ≈ `1–4 bytes`
- 1 UUID = `16 bytes` (binary) or `36 bytes` (string)
- 1 typical JSON row / Tweet metadata = `~500 bytes – 1 KB`
- 1 compressed mobile photo = `~200 KB – 500 KB`
- 1 minute of 1080p compressed video = `~50–100 MB`

---

### 2.2 Complete Worked Estimation: Instagram

Let's size Instagram from scratch:
- **Assumptions**:
  - `500 Million` Daily Active Users (DAU)
  - `10%` of users upload `1 photo/day` → `50 Million` photos uploaded/day
  - Average user views `50 photos/day` → `25 Billion` photo views/day
  - Average photo size = `500 KB` (+ `500 bytes` metadata)

1. **QPS (Queries Per Second)**:
   - **Write QPS (uploads)**: $\frac{50 \times 10^6}{10^5} = \mathbf{500\text{ uploads/sec}}$ (Peak ≈ `1,500/sec`)
   - **Read QPS (feed/views)**: $\frac{25 \times 10^9}{10^5} = \mathbf{250,000\text{ reads/sec}}$ (Peak ≈ `750,000/sec`)
   - **Read:Write Ratio** = **500 : 1** → Extremely read-heavy! Demands **CDN** for images + **Redis** for feed metadata.

2. **Storage (Over 5 Years)**:
   - **Image Blob Storage (S3)**:
     - Daily: `50M × 500 KB` = `25 TB / day`
     - Yearly: `25 TB × 365` ≈ **`9.1 PB / year`**
     - 5 Years: **`~45 PB`** (stored in Object Storage like S3, NOT in a database!)
   - **Database Metadata (PostgreSQL/Cassandra)**:
     - Daily: `50M × 500 bytes` = `25 GB / day`
     - 5 Years: `25 GB × 365 × 5` ≈ **`45 TB`** (too big for 1 DB server → requires **Sharding**!)

3. **Bandwidth (Egress)**:
   - **Incoming (Uploads)**: `500/sec × 500 KB` = **`250 MB/sec`** (`2 Gbps`)
   - **Outgoing (Views)**: `250,000/sec × 500 KB` = **`125 GB/sec`** (`1 Tbps`!) → Without a **CDN (CloudFront)** absorbing 95%+ of this, your origin servers would melt immediately.

4. **Cache RAM (80/20 Rule)**:
   - Assume 20% of daily active metadata drives 80% of traffic.
   - Cache the last 24 hours of active post metadata: `25 GB × 20%` ≈ `5 GB` — easily fits in a small Redis cluster (`64 GB` RAM)!

---

<a id="chapter-3"></a>

## Chapter 3 — Networking, Protocols & Real-Time Communication

### 3.1 What Happens Under the Hood of a Request

```
1. DNS Resolution:     browser checks cache → OS → Router → ISP Resolver → Root → TLD (.com) → Authoritative NS (Route 53)
                       Returns IP: 54.210.12.88
2. TCP 3-Way Handshake: Client ──SYN──► Server ──SYN-ACK──► Client ──ACK──► (Costs 1 RTT!)
3. TLS 1.3 Handshake:  Key exchange + Server certificate verify (Costs 1 RTT; 0-RTT on resume)
4. HTTP Request/Resp:  GET /api/orders HTTP/2  ──► JSON payload returned
```

### 3.2 TCP vs UDP

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
|---|---|---|
| **Connection** | Connection-oriented (3-way handshake) | Connectionless (fire-and-forget) |
| **Reliability** | Guaranteed delivery, ordered packets, auto-retransmit | Packets can be lost, duplicated, or arrive out of order |
| **Speed / Overhead** | Higher overhead (20+ byte header, congestion control) | Ultra-low latency, tiny 8-byte header |
| **Use Cases** | HTTP, Databases, Email, File Transfers, Chat | Live Video/Voice Calls (WebRTC), Multiplayer Gaming, DNS, HTTP/3 (QUIC) |

---

### 3.3 HTTP/1.1 vs HTTP/2 vs HTTP/3

| Version | Key Mechanism | Limitation / Upgrade |
|---|---|---|
| **HTTP/1.1** | 1 request per TCP connection at a time (Keep-Alive reuses connection). Browsers open ~6 parallel TCP connections per domain. | **Head-of-Line (HOL) Blocking**: Request #2 must wait for Request #1 to finish on that connection. Verbose plain-text headers. |
| **HTTP/2** | **Multiplexing** over a single TCP connection + binary framing + **HPACK header compression**. | Fixes HTTP HOL blocking, **but TCP HOL blocking remains** (if 1 TCP packet drops, all multiplexed streams pause waiting for retransmit). |
| **HTTP/3** | Runs over **QUIC (built on UDP)**. Independent streams + built-in TLS 1.3 (1-RTT/0-RTT). | Dropped packet only stalls *that one stream*, not the whole page! Faster on flaky mobile 4G/5G networks. |

---

### 3.4 REST vs GraphQL vs gRPC

```
REST:     GET /users/42  →  { "id": 42, "name": "Abhi", "email": "...", "address": "..." }
GraphQL:  POST /graphql  →  query { user(id: 42) { name orders(limit: 3) { total } } }
gRPC:     HTTP/2 binary stream using compiled .proto contract
```

| Dimension | REST | GraphQL | gRPC |
|---|---|---|---|
| **Payload** | JSON (text, larger) | JSON (exact fields requested) | **Protobuf (binary, 3–10× smaller & faster)** |
| **Caching** | Built-in HTTP caching (`GET`, ETag, CDN) | Hard (`POST` requests bypass standard HTTP caches) | Custom |
| **Over/Under-fetching** | Common (fixed endpoints) | **Solved** (client asks exact shape) | Fixed contracts |
| **Browser Support** | Native | Native | Needs gRPC-Web proxy |
| **Best Used For** | Public APIs, SaaS backends, CRUD | Complex mobile/web UIs aggregating many entities | **Internal microservice-to-microservice calls**, streaming |

---

### 3.5 Real-Time Communication: Choosing the Right Protocol

```
Short Polling:  Client: "New msg?" ──► Server: "No"  (Wait 3s)  Client: "New msg?" ──► Server: "Yes!"
Long Polling:   Client: "New msg?" ────────────────────────(holds 30s)──────────────────► Server: "Yes!"
SSE:            Client: "Subscribe" ──► Server: ──msg1──► ──msg2──► ──msg3──► (1-way HTTP stream)
WebSockets:     Client ◄═══════ Bidirectional Persistent Full-Duplex Pipe ═══════► Server
```

| Use Case | Best Choice | Why |
|---|---|---|
| **Chat App (WhatsApp / Slack)** | **WebSockets** | Instant 2-way communication (typing indicators, sending + receiving) |
| **AI Token Streaming (ChatGPT) / Stock Ticker** | **Server-Sent Events (SSE)** | Server pushes updates over plain HTTP; auto-reconnects; much simpler to load balance than WebSockets |
| **Live Sports Scoreboard (every 10s)** | **Short Polling + CDN Cache** | Simple, stateless, infinitely scalable via CDN |
| **Video/Audio Calls** | **WebRTC (UDP)** | Peer-to-peer ultra-low latency media streaming |

> ⚠️ **WebSocket Scaling Trap**: WebSockets are **stateful** (a TCP socket is pinned to *Server A*). If you run 20 servers, Server B can't push directly to a user connected to Server A! You must introduce a **Pub/Sub layer (Redis Pub/Sub or Kafka)** between servers + configure **sticky connections** or L4/L7 WebSocket support on the Load Balancer.

---

<a id="chapter-4"></a>

## Chapter 4 — DNS, CDN, Reverse Proxies & Load Balancing

### 4.1 DNS (Domain Name System)
Translates `api.myapp.com` → `54.210.12.88`.
- **TTL (Time To Live)**: How long resolvers cache the IP (e.g., `300s`). Lower TTL before a planned migration so traffic switches fast!
- **DNS Load Balancing / Geo-Routing**: Route 53 returns the **Tokyo IP** to Japanese users and the **Virginia IP** to US users, plus performs **health checks** to stop returning dead data center IPs.

### 4.2 CDN (Content Delivery Network)
A globally distributed network of edge servers (Cloudflare, AWS CloudFront, Fastly).
- **Pull CDN (Most common)**: First user in Mumbai requests `logo.png` → CDN edge doesn't have it (Cache Miss) → Fetches from Origin (S3), caches it with `Cache-Control: max-age=86400`, serves user. Next 1,000,000 Mumbai users get `logo.png` in **10ms** without touching your origin!
- **Push CDN**: You explicitly upload files to CDN edges (good for huge files that rarely change).
- **Cache Busting**: Never overwrite `app.js` without changing its name; use content hashes (`app.8f2a9c.js`) with `Cache-Control: public, max-age=31536000, immutable` so users never see stale code.

---

### 4.3 Forward Proxy vs Reverse Proxy

| Proxy Type | Who Does It Represent? | Purpose | Examples |
|---|---|---|---|
| **Forward Proxy** | Sits in front of **Clients** | Privacy/anonymity, corporate firewall filtering, bypassing geo-blocks | VPNs, corporate proxy, Squid |
| **Reverse Proxy** | Sits in front of **Servers** | SSL termination, load balancing, caching, compression (`gzip`/`brotli`), hiding backend IPs | **Nginx**, HAProxy, Envoy, Cloudflare, AWS ALB |

---

### 4.4 Load Balancing & Consistent Hashing

#### L4 vs L7 Load Balancers
- **L4 (Transport Layer)**: Looks only at `(Src IP, Src Port, Dst IP, Dst Port)`. Copies bytes straight through. Handles **millions of packets/sec** (AWS NLB, IPVS).
- **L7 (Application Layer)**: Terminates TLS, reads HTTP path/headers/cookies, routes `/auth/*` to Auth Cluster and `/orders/*` to Order Cluster, enforces rate limits (Nginx, Envoy, AWS ALB).

#### Consistent Hashing (Why Modulo Hashing Breaks!)
Suppose you have 4 cache servers and distribute keys with `server = hash(key) % 4`:
- What happens if Server #3 crashes (`N` changes from `4` to `3`)?
  **Almost EVERY key changes its modulo (`hash(key) % 3 != hash(key) % 4`) → ~75% of your cache misses all at once → Database melts!**

**How Consistent Hashing Fixes It**:
1. Imagine a **Hash Ring** from `0` to $2^{32}-1$.
2. Hash each server's IP onto the ring.
3. Hash each data key onto the ring, then walk **clockwise** until you hit the first server.
4. Now if Server #3 crashes, **only the keys that belonged to Server #3** move to Server #4 — the other **75% stay untouched**!
5. **Virtual Nodes (vnodes)**: Instead of placing each server once on the ring (which causes uneven distribution), place each physical server at **100–200 virtual points** around the ring (`ServerA#1, ServerA#2...`). When a server dies, its load spreads evenly across *all* surviving servers instead of crushing just its single clockwise neighbor!

```
              0 (2^32)
           S1#1  ●
       ● K1          ● S2#1
   S3#2 ●              ● K2
          \          /
            ● S1#2 ●
         K3          S3#1
```

#### Real Nginx Reverse Proxy + Load Balancer Config
```nginx
upstream backend_servers {
    least_conn;                          # Route to server with fewest active requests
    server 10.0.1.10:8080 max_fails=3 fail_timeout=30s;
    server 10.0.1.11:8080 max_fails=3 fail_timeout=30s;
}

server {
    listen 443 ssl http2;
    server_name api.myapp.com;

    location /api/ {
        proxy_pass http://backend_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_next_upstream error timeout http_502 http_503; # Auto-retry healthy node
    }
}
```

---

<a id="chapter-5"></a>

## Chapter 5 — Caching Deep Dive (Strategies, Redis Internals & Failure Modes)

### 5.1 Multi-Layer Caching Architecture

A fast system caches at **every layer** possible:

```
[Browser Cache]          (Cache-Control, LocalStorage)         — 0ms
      │
      ▼
[CDN Edge Cache]         (CloudFront / Cloudflare)             — 10–20ms
      │
      ▼
[L1 App In-Memory Cache] (Local RAM inside Node/Go process)    — < 0.01ms
      │
      ▼
[L2 Distributed Cache]   (Redis / Valkey Cluster)              — 0.5–1ms
      │
      ▼
[Database Buffer Pool]   (PostgreSQL shared_buffers in RAM)    — 1–2ms
      │
      ▼
[Database Disk]          (SSD B-Tree / LSM Pages)              — 5–20ms
```

### 5.2 Caching Read & Write Patterns

#### 1. Cache-Aside (Lazy Loading) — *Most Common*
```javascript
async function getUser(userId) {
  const key = `user:${userId}`;
  // 1. Check Redis
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  // 2. Cache Miss → Query PostgreSQL
  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
  if (!user) return null;

  // 3. Populate Redis with TTL (e.g., 300s)
  await redis.set(key, JSON.stringify(user), 'EX', 300);
  return user;
}

async function updateUser(userId, data) {
  await db.query('UPDATE users SET ... WHERE id = $1', [userId]);
  await redis.del(`user:${userId}`); // INVALIDATE (delete), don't update, to avoid race conditions!
}
```
> **Why `DELETE` instead of `SET` on writes?** Two concurrent updates (`T1` writes DB then `T2` writes DB, but `T2` updates cache *before* `T1` updates cache) will leave stale `T1` data stuck in Redis! Deleting the key makes the next read fetch the latest committed state.

#### 2. Read-Through & Write-Through
Your application talks *only* to the Cache Provider, and the Cache synchronously talks to the DB.
- **Pros**: App code stays clean; Cache and DB stay consistent.
- **Cons**: Higher write latency (two sequential network hops per write).

#### 3. Write-Back (Write-Behind)
Writes go to Cache (`0.5ms`!) and return immediately to the user; a background thread flushes dirty cache entries to the DB in batches every few seconds.
- **Use case**: Like counters, view counts, game leaderboards, high-frequency IoT ingestion.
- **Risk**: If Redis crashes before flushing to DB, those recent writes are **lost**.

---

### 5.3 Redis Internals: Why Is Redis So Fast?

1. **Purely In-Memory**: RAM is ~1,000× faster than SSDs.
2. **Single-Threaded Event Loop (I/O Multiplexing)**: Uses `epoll` / `kqueue` to handle 100,000+ operations/sec on 1 CPU core with **zero lock contention or context switching**!
   - *Danger*: Never run `KEYS *` or massive `O(N)` Lua scripts in production — because Redis is single-threaded, a 5-second command **freezes the entire Redis server for every user**! Use `SCAN` instead of `KEYS`.
3. **Rich Data Structures**:
   - `STRING`: Simple key-value, counters (`INCR`, `DECR` atomic).
   - `HASH`: Store objects (`HSET user:42 name "Abhi" age 25`).
   - `LIST`: Queues, recent activity feeds (`LPUSH` + `LTRIM`).
   - `SET`: Unique visitors, mutual friends (`SINTER`).
   - `SORTED SET (ZSET)`: Real-time gaming leaderboards, sliding-window rate limiters (`ZADD`, `ZRANGE`).
4. **Persistence Options**:
   - **RDB (Snapshot)**: Forks a child process every N minutes to dump RAM to disk. Fast restart, loses last few minutes on crash.
   - **AOF (Append-Only File)**: Logs every write command. Minimal data loss (`fsync everysec`), larger file.
   - **Production**: Enable **both RDB + AOF** (or rely on Redis Replication + Sentinel/Cluster).

---

### 5.4 Cache Failure Modes & Production Fixes

| Failure Mode | Exact Cause | Real-World Solution |
|---|---|---|
| **Cache Stampede (Thundering Herd)** | A viral key expires at `12:00:00`. 5,000 concurrent requests miss Redis and hit the DB simultaneously, crashing the DB. | 1. **Distributed Lock / Singleflight**: Only 1 request queries DB; others wait 20ms and retry cache.<br>2. **Jittered TTL**: Add randomness (`TTL = 300 + rand(0, 60)`) so keys don't all expire at once. |
| **Cache Penetration** | Bot queries `GET /product/99999999` (non-existent ID). Never in cache → always hits DB! | 1. Cache `NULL` placeholder (`"__EMPTY__"`) with short `TTL = 60s`.<br>2. Put a **Bloom Filter** in front of cache to reject non-existent IDs in `O(1)`. |
| **Cache Avalanche** | Whole Redis cluster crashes or restarts cold → 100% traffic slams DB. | Multi-AZ Redis replication + **Circuit Breaker** + graceful degradation. |
| **Hot Key Problem** | 1 celebrity post gets 300K req/sec → saturates network card of the single Redis shard holding that key. | 1. **Local L1 in-memory cache** (5-second TTL inside API server RAM).<br>2. **Key Sharding**: Duplicate across 10 keys (`post:99#0`..`post:99#9`) and read randomly! |

---

<a id="chapter-6"></a>

## Chapter 6 — Storage & Databases Deep Dive

### 6.1 How Databases Actually Store Data on Disk: B-Trees vs LSM-Trees

This is the fundamental difference between **PostgreSQL/MySQL** and **Cassandra/DynamoDB/RocksDB**:

#### 1. B-Tree / B+Tree (PostgreSQL, MySQL InnoDB) — *Optimized for Reads*
- Data is stored in fixed-size **Pages (8 KB in Postgres, 16 KB in MySQL)** organized as a balanced tree.
- Every leaf page points to actual row data. Lookup depth for **100 million rows** is only **3–4 hops** (`O(log N)`).
- **Write path**: Updates happen **in-place** on disk pages (random I/O) + recorded in a sequential **Write-Ahead Log (WAL)** for crash recovery.
- **Why fast for reads**: 1 lookup finds the exact page.
- **Why slower for heavy random writes**: Modifying scattered B-Tree pages causes random disk I/O and page splits.

#### 2. LSM-Tree (Log-Structured Merge Tree — Cassandra, RocksDB, ScyllaDB, DynamoDB storage) — *Optimized for Massive Writes*
- **Write path** (purely sequential — blazingly fast!):
  1. Append to disk **WAL** (Commit Log).
  2. Insert into an in-memory sorted structure (**MemTable**). Return success immediately!
  3. When MemTable reaches ~64 MB, flush it sequentially to disk as an **immutable SSTable (Sorted String Table)**.
  4. Background **Compaction** merges SSTables and removes deleted/overwritten keys.
- **Read path**: Checks MemTable → checks SSTables newest-to-oldest (uses **Bloom Filters** per SSTable to skip files that definitely don't contain the key).

| Engine | Strengths | Weaknesses |
|---|---|---|
| **B-Tree (PostgreSQL/MySQL)** | Blazing reads, range queries (`BETWEEN`), strict ACID, predictable latency | Slower at extreme random write rates (100K+ writes/sec) |
| **LSM-Tree (Cassandra/RocksDB)** | Extreme write throughput, high compression | Read amplification (must check multiple SSTables), compaction CPU/disk spikes |

---

### 6.2 ACID & Isolation Levels (Why Bugs Happen Under Concurrency)

- **Atomicity**: All statements in a transaction succeed, or all roll back (transferring `$100`: debit A + credit B never leaves money missing).
- **Consistency**: Database constraints (`CHECK balance >= 0`, foreign keys) are always valid.
- **Isolation**: Concurrent transactions don't corrupt each other.
- **Durability**: Once `COMMIT` returns, data survives power loss (because it's flushed to the **WAL** on disk).

#### Concurrency Anomalies & SQL Isolation Levels
| Anomaly | What Goes Wrong |
|---|---|
| **Dirty Read** | Reading uncommitted data from another transaction that later rolls back |
| **Non-Repeatable Read** | Running `SELECT balance` twice inside one transaction and getting `$100` then `$50` because another txn committed in between |
| **Phantom Read** | Running `SELECT COUNT(*)` twice and seeing a new row appear from another txn |
| **Lost Update** | Two users read `stock = 1`, both decrement to `0`, and both think they bought the last item! |

| Isolation Level | Dirty Read | Non-Repeatable | Phantom | Used By Default In |
|---|---|---|---|---|
| **Read Uncommitted** | Possible | Possible | Possible | Almost never used |
| **Read Committed** | Prevented | Possible | Possible | **PostgreSQL default** (uses **MVCC** snapshots per statement) |
| **Repeatable Read** | Prevented | Prevented | Prevented (in PG) | **MySQL InnoDB default** |
| **Serializable** | Prevented | Prevented | Prevented | Strictest; slows throughput via locks/retries |

> 💡 **Real-World Concurrency Fix (Optimistic vs Pessimistic Locking)**:
> - **Pessimistic (`SELECT ... FOR UPDATE`)**: Locks the row until `COMMIT`. Great for high contention (ticket booking, inventory).
> - **Optimistic (`version` column)**: `UPDATE products SET stock = stock - 1, version = version + 1 WHERE id = 5 AND version = 3`. If 0 rows updated, retry! Zero locks held.

---

### 6.3 Replication: Scaling Reads & Surviving Crashes

#### 1. Leader-Follower (Single-Leader)
- **Async Replication** (Default): Leader commits and replies immediately; ships WAL to Followers in the background.
  - *Risk*: If Leader explodes before shipping the last 200ms of WAL, those committed writes are lost (**RPO > 0**).
  - *Issue*: **Replication Lag** — User updates avatar → immediately refreshes page → hits Follower 50ms behind → sees old avatar!
  - *Fixes*: Route user's reads to Leader for 5s after their own write, or pass a WAL sequence timestamp (`LSN`) so Follower waits until caught up.
- **Sync Replication**: Leader waits for at least 1 Follower to confirm disk write before returning `OK`. Zero data loss, higher write latency; if Follower stalls, writes stall.

#### 2. Leaderless (Dynamo-style: Cassandra, DynamoDB)
Any node accepts writes. Uses **Quorum Math**:
$$W + R > N$$
- $N$ = Total replicas (typically `3`)
- $W$ = Nodes that must confirm a write (`2`)
- $R$ = Nodes queried during a read (`2`)
- Since $2 + 2 > 3$, at least **1 node in the read quorum overlaps** with the write quorum and holds the latest version (determined via timestamps/vector clocks)!
- Adjust `W=1, R=3` for ultra-fast writes, or `W=3, R=1` for ultra-fast reads.

---

### 6.4 Sharding (Horizontal Partitioning) Deep Dive

Before you shard, exhaust this exact checklist:
1. Add proper **SQL Indexes** (`EXPLAIN ANALYZE`).
2. Add **Redis Caching** (absorbs 80–95% of reads).
3. Add **Read Replicas** (scales read QPS horizontally).
4. **Vertical Partitioning** (move huge `BLOB`/analytics columns to separate tables/S3).
5. **Table Partitioning** inside Postgres (partition `orders` by month).
6. **ONLY THEN -> Shard across multiple DB servers.**

#### Shard Key Selection Rules (Critical!)
Pick a bad shard key and your whole cluster breaks:
- **Bad**: Sharding `orders` by `country` → 80% of users in India/US overload Shard 1 while Shard 4 sits empty (**Data Skew / Hotspot**).
- **Good**: Sharding by `user_id` (or `tenant_id` in B2B SaaS) using Consistent Hashing → Even distribution, and all queries for one user stay on **one shard** (fast single-shard queries!).
- **Handling Cross-Shard Queries**: E.g., *"Find top 10 most expensive orders globally."* Must do **Scatter-Gather** (query all shards in parallel, merge & sort in app layer) OR maintain an aggregated **Elasticsearch / Read Model** fed via Kafka!

---

### 6.5 CAP & PACELC Theorems (No Confusion Version)

- In a distributed database across multiple servers/zones, **Network Partitions (P)** *will* happen (switches fail, cables get cut).
- During a Partition, the DB must choose:
  - **CP (Consistency)**: Reject requests to the minority side so nobody reads stale data or causes split-brain corruption. *(Examples: Zookeeper, etcd, HBase, Spanner, single-leader SQL with sync quorum).*
  - **AP (Availability)**: Both sides keep serving reads/writes, reconciling conflicts later via Last-Write-Wins or CRDTs. *(Examples: Cassandra, DynamoDB default, DNS).*
- **PACELC** adds the normal-times trade-off:
  - **P**artition → **A**vailability vs **C**onsistency
  - **E**lse (normal operation) → **L**atency vs **C**onsistency (e.g., DynamoDB is PA/EL; Spanner is PC/EC).

---

<a id="chapter-7"></a>

## Chapter 7 — Asynchronous Processing, Message Queues & Apache Kafka

### 7.1 Why Async? Decoupling & Load Leveling
Imagine a flash sale where traffic spikes from `500 QPS` to `50,000 QPS` for 2 minutes:
- **Without a Queue**: API servers forward 50,000 QPS directly to Postgres → Postgres crashes → Everyone gets `500 Internal Server Error`.
- **With a Queue**: API writes orders to Kafka/SQS (`50K/sec` trivially!) → Returns *"Order Received"* → Workers pull from the queue at a steady `1,000/sec` that Postgres handles calmly (**Load Leveling / Shock Absorber**).

---

### 7.2 Apache Kafka Internals (Why It Handles Millions of Events/Sec)

```
Topic: "order-events" (3 Partitions)
  Partition 0: [ msg0 ] [ msg1 ] [ msg2 ] [ msg3 ] ──► Offset 3 (Consumer Group A - Worker 1)
  Partition 1: [ msg0 ] [ msg1 ] [ msg2 ]          ──► Offset 2 (Consumer Group A - Worker 2)
  Partition 2: [ msg0 ] [ msg1 ]                   ──► Offset 1 (Consumer Group B - Analytics)
```

1. **Topics & Partitions**: A Topic is split into **Partitions** across different broker servers.
   - Events with the same **Partition Key** (e.g., `order_id` or `user_id`) **always land in the same partition** → guaranteeing **strict ordering per entity**!
2. **Consumer Groups**:
   - Within **one** Consumer Group, each partition is read by **at most 1 consumer** (scales horizontally up to `num_partitions` workers!).
   - **Multiple different** Consumer Groups (e.g., `EmailService`, `FraudService`, `DataWarehouse`) each track their own **Offset** independently and read the **same stream** without interfering with each other!
3. **Why Kafka Is Blazing Fast**:
   - **Sequential Disk I/O**: Appending to log files on modern disks is nearly as fast as RAM (~hundreds of MB/s).
   - **Zero-Copy (`sendfile` syscall)**: OS transfers bytes directly from Page Cache to Network Socket without copying into user-space JVM memory.

---

### 7.3 Delivery Guarantees & Reliability Patterns

| Guarantee | Meaning | How to Achieve |
|---|---|---|
| **At-Most-Once** | May lose messages, never duplicates | Fire-and-forget (logs, metrics) |
| **At-Least-Once** | Never loses messages, **may deliver duplicates** | Consumer processes message, *then* commits offset/ACK (**industry standard**) |
| **Exactly-Once** | Processed once semantically | **At-Least-Once Delivery + Idempotent Consumer** |

#### Pattern 1: Idempotent Consumer (Preventing Double Charges)
Every event carries a unique `event_id` (UUID). Before applying business logic, insert `event_id` into a `processed_events` table inside the **same DB transaction**:
```sql
BEGIN;
INSERT INTO processed_events (event_id) VALUES ('evt_99182') ON CONFLICT DO NOTHING;
-- Check if row was inserted! If 0 rows affected → Duplicate! ROLLBACK and ACK queue.
UPDATE wallets SET balance = balance - 50 WHERE user_id = 42;
COMMIT;
```

#### Pattern 2: Transactional Outbox (Keeping DB & Kafka in Sync)
*Problem*: You update `orders` in Postgres, then try to publish to Kafka — if the server crashes *between* those two lines, the order exists in DB but Kafka never hears about it!
*Solution*: Write the order AND an `outbox` row inside **one atomic SQL transaction**:
```sql
BEGIN;
INSERT INTO orders (id, total, status) VALUES (101, 49.99, 'PAID');
INSERT INTO outbox_events (id, aggregate_type, payload) VALUES ('evt_1', 'ORDER_PAID', '{"orderId": 101}');
COMMIT;
```
A separate relay process (or **Debezium CDC** reading Postgres WAL!) reads `outbox_events` and publishes reliably to Kafka.

#### Pattern 3: Saga Pattern (Distributed Transactions Across Microservices)
You can't wrap 3 microservices' databases in one SQL `BEGIN...COMMIT`. Instead, a **Saga** executes a sequence of local transactions, each with a **Compensating Transaction (Undo)** if a later step fails:
1. `Order Service`: Create order (`PENDING`) → *(Undo: mark `CANCELLED`)*
2. `Payment Service`: Charge card → *(Undo: issue refund)*
3. `Inventory Service`: Reserve stock → **FAILS (Out of Stock!)**
4. Trigger Compensating Transactions backwards: Refund card → Cancel order!

---

<a id="chapter-8"></a>

## Chapter 8 — Architecture Patterns: Monolith vs Microservices, API Gateways & Rate Limiting

### 8.1 Modular Monolith vs Microservices

Don't blindly copy Netflix or Uber when you have 5 developers!
- **Modular Monolith**: Single deployable binary/repo, strictly separated internal modules (`auth/`, `billing/`, `orders/`) communicating via in-process function calls + clean interfaces.
  - Zero network latency, easy refactoring, single DB ACID transactions, 1 CI/CD pipeline.
- **Move to Microservices ONLY when**:
  1. Teams step on each other's toes (50+ engineers deploying daily).
  2. One component has radically different scaling/hardware needs (e.g., Python GPU ML inference vs Go high-QPS API).
  3. Fault isolation is critical (a memory leak in PDF generation shouldn't crash Checkout).

---

### 8.2 API Gateway & Circuit Breaker

#### API Gateway
Single front door (Kong, AWS API Gateway, Envoy, NGINX):
- Terminates TLS, verifies JWTs/API keys, enforces Rate Limits, transforms/routes requests to internal microservices, aggregates responses (**BFF — Backend for Frontend**).

#### Circuit Breaker (Preventing Cascading Failures)
If `RecommendationService` hangs for 10 seconds per request, calling services quickly exhaust all threads waiting for it — **taking down the whole homepage!**
```
  [CLOSED] (Normal traffic)
     │  Error rate > 50% in last 10s
     ▼
   [OPEN] (Fail fast in 0ms! Return fallback/cached recommendations for 30s)
     │  Cooldown 30s expires
     ▼
[HALF-OPEN] (Allow 3 test requests through)
     ├── Success → Back to [CLOSED]
     └── Fail    → Back to [OPEN]
```

---

### 8.3 Rate Limiting Deep Dive (With Production Redis Lua Code!)

| Algorithm | How It Works | Best For |
|---|---|---|
| **Token Bucket** | Bucket of capacity $B$ refills at $R$ tokens/sec. Supports controlled bursts. | **General APIs (Stripe, AWS, Shopify)** |
| **Leaky Bucket** | Fixed FIFO queue draining at steady rate $R$. Smooths bursts completely. | Payment gateways, protecting fragile downstream DBs |
| **Sliding Window Counter** | Weighted average of current minute + previous minute counters. | Accurate, `O(1)` memory per user (just 2 integers!) |

#### Production Token Bucket in Redis (Atomic Lua Script)
Why Lua? Running `GET` then `SET` from Node/Python creates a race condition under concurrency. Redis executes a Lua script **atomically** in one step:

```lua
-- KEYS[1] = rate_limit:user:42
-- ARGV[1] = max_tokens (e.g., 10)
-- ARGV[2] = refill_rate_per_sec (e.g., 2)
-- ARGV[3] = current_timestamp_sec

local bucket = redis.call("HMGET", KEYS[1], "tokens", "last_refill")
local tokens = tonumber(bucket[1]) or tonumber(ARGV[1])
local last_refill = tonumber(bucket[2]) or tonumber(ARGV[3])

-- Refill tokens based on elapsed time
local elapsed = math.max(0, tonumber(ARGV[3]) - last_refill)
tokens = math.min(tonumber(ARGV[1]), tokens + (elapsed * tonumber(ARGV[2])))

if tokens < 1 then
  return 0 -- 429 Too Many Requests!
end

tokens = tokens - 1
redis.call("HMSET", KEYS[1], "tokens", tokens, "last_refill", ARGV[3])
redis.call("EXPIRE", KEYS[1], 3600)
return 1 -- Allowed!
```

---

<a id="chapter-9"></a>

## Chapter 9 — Distributed Systems Fundamentals

### 9.1 Time, Clock Skew & Ordering Events
In a single machine, `Date.now()` moves forward cleanly. Across 100 servers, **physical clocks lie**:
- **Clock Skew / Drift**: Quartz crystals drift; **NTP** syncs clocks over the network, so Server A's clock can easily be **10–100ms ahead** of Server B's! Even worse, NTP can jump a clock **backwards**!
- **Rule**: **Never use wall-clock timestamps (`Date.now()`) to order distributed transactions or determine "who won"!** Use **Monotonic Clocks** for measuring elapsed time (`process.hrtime()`), and **Logical Clocks** for ordering:
  - **Lamport Timestamps**: Each node increments an integer counter `t = t + 1` on every local event and sends `t` in every message (`t_receiver = max(t_receiver, t_msg) + 1`). Guarantees: *If A happened before B, `L(A) < L(B)`*.
  - **Vector Clocks**: Array `[c1, c2, c3]` tracking causal counts per node (used in Dynamo-style DBs to detect **concurrent conflicting writes** rather than blindly dropping data!).

---

### 9.2 Consensus & The Raft Algorithm (How Clusters Agree)

How do 5 servers agree on **who the Leader is** or commit a config change even if 2 servers crash? That's **Consensus** (**Raft** — used by `etcd`, Kubernetes, CockroachDB, Consul; **Paxos** — used by Spanner/Chubby).

#### How Raft Works (Simple Mental Model)
1. **3 Roles**: Every node is either **Leader**, **Follower**, or **Candidate**.
2. **Leader Election**:
   - Followers expect periodic **Heartbeats** from the Leader.
   - Each Follower sets a **randomized election timeout** (e.g., `150–300ms`). If it hears no heartbeat, it becomes a **Candidate**, increments the **Term**, votes for itself, and asks peers for votes.
   - Whoever gets a **Majority Quorum (`N/2 + 1`)** becomes the new Leader! (Odd cluster sizes like `3` or `5` prevent split votes: 3 nodes tolerate 1 failure; 5 tolerate 2).
3. **Log Replication**:
   - All writes go to the **Leader**.
   - Leader appends entry to its log and sends `AppendEntries` to Followers.
   - Once a **Majority** confirm, Leader **commits** the entry and responds `OK` to the client.
4. **Why Split-Brain Can't Corrupt Data**: If a network split leaves 2 nodes on Side A and 3 nodes on Side B, Side A **cannot reach majority (3/5)** so it refuses all writes!

---

### 9.3 Distributed Locks & The Fencing Token Trap

Suppose two cron workers try to process the same payout at midnight. You grab a lock in Redis:
```bash
SET lock:payout_99 "worker_A" NX PX 30000   # Set if Not Exists, expire in 30s
```
*(Wait: to release safely without deleting someone else's lock, always use a Lua script checking that the value equals `"worker_A"` before `DEL`!)*

#### 🚨 The Hidden Danger: GC Pause + Expired Lock!
1. Worker A acquires lock (30s TTL).
2. Worker A freezes for **35 seconds** due to a Garbage Collection pause or network stall!
3. Redis TTL expires → Worker B acquires the lock and writes to the DB!
4. Worker A wakes up, thinks it still holds the lock, and **overwrites Worker B's data!**

**The Fix: Fencing Tokens!**
Every time the lock service issues a lock, it also returns a **monotonically increasing number** (`token = 33`, next `token = 34`). The Storage/DB rejects any write whose `token < last_seen_token`!

```
Worker A (gets token=33) ──[stalls 35s]──────────────────────► DB: Rejects token 33 (< 34)!
Worker B (gets token=34) ──► DB: Writes with token=34 (OK!)
```

---

### 9.4 Distributed Unique ID Generation (Snowflake)

| Approach | Bits | Pros | Cons |
|---|---|---|---|
| **DB `SERIAL` / Auto-Increment** | 64 | Simple, sortable | Single point of failure; breaks under multi-DB sharding |
| **UUID v4** | 128 | Zero coordination | Too big; **random inserts fragment B-Tree indexes** |
| **UUID v7 / ULID** | 128 | **Time-sortable** + zero coordination | 128 bits (2× size of BIGINT) |
| **Twitter Snowflake** | **64** | Fits in `BIGINT`, **time-sortable**, ~4M IDs/sec/node | Requires Worker ID registry & careful NTP drift check |

#### Snowflake 64-Bit Layout & Working Code
```
| 1 bit (0) | 41 bits: Timestamp (ms since epoch) | 10 bits: Machine ID | 12 bits: Sequence |
```
```javascript
class SnowflakeGenerator {
  constructor(machineId) {
    this.epoch = 1704067200000n; // Custom epoch: Jan 1, 2024
    this.machineId = BigInt(machineId) & 0x3FFn; // 10 bits (0–1023)
    this.sequence = 0n;
    this.lastTimestamp = -1n;
  }

  nextId() {
    let ts = BigInt(Date.now());
    if (ts < this.lastTimestamp) throw new Error('Clock moved backwards!');
    if (ts === this.lastTimestamp) {
      this.sequence = (this.sequence + 1n) & 0xFFFn; // 12 bits (0–4095)
      if (this.sequence === 0n) {
        while (ts <= this.lastTimestamp) ts = BigInt(Date.now()); // Wait 1ms
      }
    } else {
      this.sequence = 0n;
    }
    this.lastTimestamp = ts;
    return ((ts - this.epoch) << 22n) | (this.machineId << 12n) | this.sequence;
  }
}
```

---

### 9.5 Probabilistic Data Structures (Massive Scale in Tiny RAM)

| Structure | Question Answered | Accuracy | Memory Example |
|---|---|---|---|
| **Bloom Filter** | *"Have we seen X before?"* | **"Definitely NO"** (100%) or **"Probably YES"** (e.g., 1% false positive) | 100 Million URLs in just **~120 MB**! |
| **HyperLogLog (HLL)** | *"How many UNIQUE elements (cardinality)?"* | `~0.81%` standard error | Count **1 Billion unique visitors** using only **12 KB** (`PFADD` / `PFCOUNT` in Redis)! |
| **Count-Min Sketch** | *"How frequent is item X?"* (Top-K heavy hitters) | Slight over-estimate | Real-time trending hashtags / DDoS IP detection in a few MB |

---

<a id="chapter-10"></a>

## Chapter 10 — Search Engines, Data Pipelines & File Storage

### 10.1 Full-Text Search & Elasticsearch Internals
Why is `SELECT * FROM products WHERE description LIKE '%wireless%'` slow in PostgreSQL? Because a B-Tree only indexes from the *start* of a string — `%wireless%` triggers a **full table scan**!

**How Elasticsearch / OpenSearch Solves It: The Inverted Index**
Instead of mapping `Document → Words`, it flips it to `Normalized Word → List of Document IDs`:
```
Doc 1: "Apple iPhone 15 Pro"
Doc 2: "Apple MacBook Pro M3"

Inverted Index:
  "apple"   → [Doc 1, Doc 2]
  "iphone"  → [Doc 1]
  "macbook" → [Doc 2]
  "pro"     → [Doc 1, Doc 2]
```
Searching `"apple pro"` simply intersects `[Doc 1, Doc 2] ∩ [Doc 1, Doc 2]` in milliseconds and ranks results by **BM25** (term frequency × inverse document frequency)!

- **Architecture Rule**: Elasticsearch is **NOT a primary database** (eventual consistency, weaker durability). Always store the source of truth in **PostgreSQL**, and sync changes asynchronously via **Kafka / Debezium CDC** into Elasticsearch.

---

### 10.2 Large File Uploads & Object Storage Patterns
**Golden Rule**: **Never stream 500 MB videos or images through your Node.js/Python API servers** — it eats all worker threads, RAM, and doubles bandwidth bills!

**The Pre-Signed URL Pattern**:
```
1. Client ──► API Server: "I want to upload avatar.png (2 MB)"
2. API Server checks auth/quota, generates short-lived S3 Pre-Signed PUT URL (valid 60s)
3. Client ──(PUT directly to S3)──► S3 Bucket (API server does ZERO heavy lifting!)
4. S3 fires EventBridge/SQS notification ──► Image Resize Worker creates thumbnails
```
For **multi-GB files** (videos): Use **Multipart Upload** (split into 5–10 MB chunks, upload chunks in parallel, retry only failed chunks, S3 stitches them together).

---

### 10.3 Pagination at Scale: Offset vs Cursor

| Approach | Query | Performance at Page 10,000 | Verdict |
|---|---|---|---|
| **Offset Pagination** (`LIMIT 20 OFFSET 200000`) | Scans & throws away 200,000 rows first! | **Terrible (`O(N)`)** + skips/duplicates items when new rows arrive | Avoid for feeds/large tables |
| **Cursor / Keyset Pagination** (`WHERE id < last_seen_id ORDER BY id DESC LIMIT 20`) | Uses B-Tree index to jump straight to `last_seen_id` | **Constant `O(log N)`** even at row 100 Million! | **Always use for infinite scroll & APIs** |

---

<a id="chapter-11"></a>

## Chapter 11 — Observability, Reliability, Security & Disaster Recovery

### 11.1 The 3 Pillars of Observability
1. **Structured Logging**: Never log plain text strings; emit JSON with `request_id`, `user_id`, `latency_ms`, `error_code` so logs are searchable in ELK / Loki / CloudWatch Logs Insights.
2. **Metrics (RED & USE Methods)**:
   - **RED** (for APIs): **R**ate (QPS), **E**rrors (% 5xx), **D**uration (p50/p95/p99 latency).
   - **USE** (for Hardware/DBs): **U**tilization (CPU/RAM %), **S**aturation (Queue depth), **E**rrors.
3. **Distributed Tracing (OpenTelemetry)**: Inject a `traceparent` HTTP header at the API Gateway. Every downstream microservice, Kafka message, and SQL query inherits that `trace_id` → renders a **waterfall flamegraph** showing exactly which service burned `1.8s` of a `2.0s` request.

### 11.2 Essential Security Checklist for System Design
- **Encryption in Transit**: TLS 1.3 everywhere (including internal service-to-service mTLS in zero-trust networks).
- **Encryption at Rest**: AES-256 on S3, EBS, RDS; hash passwords with **Argon2id** or **bcrypt** (never MD5/SHA-256 without salt).
- **Auth**: Short-lived **JWT Access Tokens (15 min)** + stateful **Refresh Tokens** (stored hashed in Redis/DB so you can revoke stolen sessions!).
- **DDoS & Edge Protection**: Cloudflare / AWS WAF + Rate Limiting + Input Validation.

### 11.3 Disaster Recovery Strategies (RPO vs RTO Trade-Offs)

| Strategy | How It Works | Cost | RTO (Downtime) | RPO (Data Loss) |
|---|---|---|---|---|
| **Backup & Restore** | Nightly DB snapshots in another region | `$` | Hours | Up to 24 hrs |
| **Pilot Light** | Core DB replicates cross-region 24/7; app servers scaled down until disaster | `$$` | 10–30 mins | Seconds–Minutes |
| **Warm Standby** | Scaled-down copy of full stack running cross-region | `$$$` | Minutes | Seconds |
| **Multi-Region Active-Active** | All regions serve live traffic simultaneously | `$$$$` | **~0 seconds** | **~0** |

---

<a id="chapter-12"></a>

## Chapter 12 — 8 Complete Real-World System Design Case Studies

---

<a id="case-1"></a>

### 12.1 URL Shortener (TinyURL / bit.ly)

#### 1. Requirements & Scale
- **Functional**: Shorten `long_url → short_code`, redirect `GET /{code}`, custom aliases, optional expiration, basic click count analytics.
- **Non-Functional**: `< 10ms` redirect latency, `99.99%` availability, `100M` new URLs/month, `10B` redirects/month (**100:1 read:write**).
- **Estimation**:
  - Writes: `100M / (30 × 10⁵)` ≈ **`33 QPS`** (Peak `100 QPS`).
  - Reads: `10B / (30 × 10⁵)` ≈ **`3,333 QPS`** (Peak `10,000 QPS`).
  - Storage (5 years): `6B URLs × 500 bytes` ≈ **`3 TB`** (easily fits on 1–2 DBs or sharded DynamoDB/Postgres).

#### 2. Short Code Encoding Math
- Alphabet: Base62 (`0-9`, `a-z`, `A-Z` = 62 chars).
- 7 chars = $62^7 \approx \mathbf{3.52\text{ Trillion}}$ combinations (enough for 2,900 years at 100M/month!).
- **Why NOT MD5/SHA-256 truncation?** Truncating a hash to 7 chars causes **hash collisions** that require DB checks + retry loops.
- **Better**: Generate unique integer IDs via **Redis `INCRBY` counter ranges** (each API server fetches a batch of `1,000` IDs in RAM, e.g., `100001–101000`, so zero DB round-trips per write!) and Base62-encode the integer (`100001 → "q0U"`).

#### 3. API & Schema
```http
POST /api/v1/urls   { "long_url": "https://example.com/very/long", "custom_alias": "promo", "expires_at": "2027-01-01" }
→ 201 Created       { "short_url": "https://sho.rt/promo" }

GET /:short_code
→ 302 Found (Location: https://example.com/very/long)
```
```sql
CREATE TABLE urls (
    short_code VARCHAR(10) PRIMARY KEY,
    long_url   TEXT NOT NULL,
    user_id    BIGINT,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 4. Architecture & Trade-Offs
```
Client ──► CDN / Load Balancer ──► API Servers ──► Redis Cache (hot 20% URLs, ~100GB)
                                        │                  │ (cache miss)
                                        ▼                  ▼
                              Kafka ("clicks" topic)   Sharded DB (key = short_code)
                                        │
                                        ▼
                             ClickHouse / Analytics Worker
```
- **301 vs 302**: `301` caches in the user's browser (saves server load, **loses click analytics**); `302` hits your server every time (**accurate analytics**).
- **Malicious Bot Protection**: Use a **Bloom Filter** in API RAM for invalid codes so random 404 probes don't hit the DB!

---

<a id="case-2"></a>

### 12.2 Distributed Rate Limiter

#### 1. Requirements & Scale
- Limit requests by `user_id`, `IP`, or `API_key` (e.g., `100 req/min`), `< 2ms` latency overhead, shared across 100 API Gateway nodes, accurate under race conditions.

#### 2. Architecture
```
Client ──► API Gateway (Rate Limiter Middleware)
                 │
                 ├──► Local Rules Cache (e.g., /login = 5/min, /feed = 100/min)
                 ├──► Redis Cluster (Token Bucket / Sliding Window via Lua script)
                 │
                 ├── Allowed ──► Forward to Microservices (headers: X-RateLimit-Remaining)
                 └── Blocked ──► Return HTTP 429 + Retry-After header
```

#### 3. Key Deep-Dive Decisions
- **Where does it live?** Inside the **API Gateway** (Envoy/Kong/Cloudflare), before hitting backend business logic.
- **Why Redis + Lua?** Single-threaded atomic Lua execution guarantees `read → check → decrement` cannot suffer race conditions across concurrent requests.
- **Fail-Open vs Fail-Closed**: If Redis crashes, **Fail-Open** (allow traffic through while paging on-call) so a Redis hiccup doesn't cause a total company outage.
- **Multi-Region**: Keeping strict global counts across US + EU adds `100ms` cross-ocean latency. Use **region-local Redis** with eventual async sync, or sticky-region routing per user.

---

<a id="case-3"></a>

### 12.3 Real-Time Chat System (WhatsApp)

#### 1. Requirements & Scale
- 1-on-1 chat, group chat (up to 500 members), delivery receipts (`Sent ✓`, `Delivered ✓✓`, `Read Blue ✓✓`), online/last-seen status, media sharing, offline message queue.
- **Scale**: `500M DAU`, `50 Billion messages/day` (`~580,000 messages/sec` average, `1.5M/sec` peak!).

#### 2. Architecture
```
Sender (Mobile) ──(WebSocket)──► Chat Gateway 1
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          ▼                           ▼                           ▼
  Message Service              Presence Service            Media Service
          │                   (Redis heartbeat)         (S3 Pre-Signed URL)
          ▼
   Kafka ("messages") ──► ScyllaDB / Cassandra (partition_key: chat_id, cluster: message_id)
          │
          ├── User B Online?  ──► Look up Redis (userB → Chat Gateway 7) ──► Push via WebSocket
          └── User B Offline? ──► Offline Sync Table + Push Notification (FCM / APNs)
```

#### 3. Deep-Dive Mechanics
1. **Why Cassandra / ScyllaDB instead of PostgreSQL?**
   `1.5M writes/sec` destroys a single-leader SQL DB. LSM-Tree DBs partition cleanly by `chat_id` and cluster by `message_id` (Snowflake ID = time-ordered!), so fetching the last 50 messages of any chat is one sequential disk read!
2. **Message Ordering Guarantee**: Never trust client device clocks (`Date.now()`). Assign a server-generated **Snowflake ID** (or per-chat monotonic `sequence_id`) at the Chat Service.
3. **Group Chat Fan-Out (Max 500 users)**:
   When Alice posts in a 200-person group, the Group Worker looks up the 200 member IDs, pushes a message copy to each member's **Message Sync Inbox** (or pushes directly over active WebSockets + FCM for offline members). Limiting group size to 500–1,000 keeps fan-out trivial.
4. **Online Presence Storm Fix**:
   - Heartbeat every `30s` updates `SET presence:user_42 1 EX 35` in Redis.
   - **Trap**: If you broadcast *"User A is online"* to all 500 friends every 30s, traffic explodes! **Fix**: Fetch online status **on-demand** only when a friend actively opens User A's chat window!

---

<a id="case-4"></a>

### 12.4 Social Media News Feed (Instagram / X)

#### 1. Requirements & Scale
- Publish posts (text + image/video), follow/unfollow users, view personalized Home Feed sorted by time/relevance in `< 200ms`.
- `500M DAU`, `100:1` read:write ratio.

#### 2. Core Problem: Fan-Out Architecture (Push vs Pull vs Hybrid)

```
Post Creation Flow:
User posts photo ──► Post Service ──► Saves post to DB + S3/CDN
                          │
                          ▼
                   Fan-Out Service (Kafka Worker)
                          │
              ┌───────────┴───────────┐
      (< 10K followers)       (Celebrity >= 10K followers)
              │                       │
              ▼                       ▼
   [PUSH MODEL]               [SKIP PUSH!]
   Append post_id to          Store in Celebrity
   each follower's            Post Cache only
   Redis Feed List
   (LPUSH feed:follower_id)
```

**Feed Read Flow (`GET /feed?cursor=...`)**:
1. Fetch pre-computed `post_ids` from `LRANGE feed:user_id 0 50` in Redis (`< 1ms`!).
2. Fetch recent posts from the few **Celebrities** `user_id` follows (cached per celebrity).
3. Merge & sort by timestamp/ML ranking score.
4. Hydrate `post_ids` (text, author info, like counts) from Post Cache + CDN image URLs.

#### 3. Why Hybrid Wins
- Pure Push crashes workers when Cristiano Ronaldo (600M followers) posts.
- Pure Pull makes every feed load query 1,000 friends' timelines (`JOIN` nightmare).
- **Hybrid** gives `< 50ms` reads for 99.9% of users while avoiding the celebrity write storm!

---

<a id="case-5"></a>

### 12.5 Video Streaming Platform (YouTube / Netflix)

#### 1. Requirements & Scale
- Upload multi-GB videos, stream smoothly on both 4G mobile and 4K Fiber TVs without buffering, search videos, track views.
- `1B` hours watched/day.

#### 2. Upload & Transcoding Pipeline (DAG)
```
Creator ──► API Server (gets S3 Pre-Signed Multipart URL)
Creator ──(uploads chunks directly)──► S3 Raw Bucket
                                            │ (S3 Event)
                                            ▼
                                   Transcoding Queue (SQS/Kafka)
                                            │
                       ┌────────────────────┼────────────────────┐
                       ▼                    ▼                    ▼
               [Split into GOPs]   [Encode 360p/720p/1080p/4K]  [Generate Thumbnails]
               (2–6s video chunks)  (H.264 / VP9 / AV1)          + Audio Tracks
                       │
                       ▼
           S3 Processed Bucket (HLS .m3u8 manifest + .ts/.m4s chunks)
                       │
                       ▼
           Multi-Tier CDN (Edge ISP Pop → Regional Mid-Tier → S3 Origin)
```

#### 3. Streaming Magic: Adaptive Bitrate Streaming (ABR)
- The video isn't one 4 GB `.mp4` file! It's chopped into **4-second segments** (`seg_001.m4s`, `seg_002.m4s`) at `360p, 480p, 720p, 1080p, 4K`.
- Player downloads a tiny `.m3u8` **Playlist Manifest** describing all chunks.
- If the user enters an elevator and bandwidth drops, the player seamlessly requests `seg_005` in **`480p`**; when signal returns, `seg_006` switches back to **`1080p`**!
- **View Counter at Scale**: Never run `UPDATE videos SET views = views + 1` per view (row-lock meltdown!). Push view events to **Kafka**, aggregate in **Flink/Spark** every 30s, and batch-flush to DB.

---

<a id="case-6"></a>

### 12.6 Ride-Sharing & Location Engine (Uber)

#### 1. Requirements & Scale
- Drivers send GPS `(lat, lng)` every `4 seconds`.
- Riders see nearby available cars within `3km` and request a ride (match with 1 driver atomically — never double-book a driver!).
- `1M` active drivers → **`250,000 GPS writes/sec`**!

#### 2. Geospatial Indexing (How to Find Nearby Drivers Fast)
Searching `WHERE lat BETWEEN x1 AND x2 AND lng BETWEEN y1 AND y2` across 1M rows in SQL is way too slow.
- **Geohash / Uber H3 (Hexagons)**: Divides the Earth's surface into a grid of cells, encoding `(lat, lng)` into a **single string/integer ID** (e.g., `"9q8yyk"`). Nearby points share the same prefix!
  - *Boundary Edge Case*: Two drivers 10 meters apart can sit on opposite sides of a grid line → Always query **the target cell + its 8 surrounding neighbor cells**!
- **Why In-Memory Location Store (Redis GEO / Sharded H3 RAM Index)?**
  Driver locations go stale in 4 seconds anyway! Never hammer disk-based PostgreSQL with 250K writes/sec. Store active `driver_id → (h3_cell, lat, lng, status)` in sharded **in-memory RAM** with `TTL = 15s`.

#### 3. Ride Matching (Preventing Double Booking)
1. Rider requests ride → Dispatch Service queries Location Index for top 10 nearest `AVAILABLE` drivers in nearby H3 cells.
2. Ranks by **ETA** (actual road routing distance, not straight-line crow-flies distance!).
3. Sends offer to Driver #1 and sets a **Distributed Lock** (`SET lock:driver:77 "trip_99" NX EX 15`) so no other rider simultaneously gets Driver #1.
4. Driver #1 declines or times out (15s) → release lock, offer to Driver #2!
5. Driver #1 accepts → Trip State Machine transitions `REQUESTED → ACCEPTED` inside **PostgreSQL** (`ACID` transaction).

---

<a id="case-7"></a>

### 12.7 Payment & E-Commerce Checkout System (Stripe / Amazon)

#### 1. Requirements
- **Zero lost money, zero double charges, 100% auditable financial history**, handles flash-sale inventory contention.

#### 2. Key Engineering Pillars
1. **Idempotency Keys (Mandatory!)**:
   Mobile client generates a UUID (`Idempotency-Key: 9b1deb4d-...`) before calling `POST /pay`. If the network drops and the user taps "Pay" 3 times, the server checks the `idempotency_keys` table inside the DB transaction and returns the **cached response from attempt #1** without charging the card again!
2. **Integer Minor Units (Never Use Floats!)**:
   In IEEE-754 floats, `0.1 + 0.2 === 0.30000000000000004`. Store all money as **`BIGINT` in smallest currency unit** (e.g., `$19.99` = `1999` cents; `₹500.50` = `50050` paise)!
3. **Double-Entry Ledger (Immutable Audit Trail)**:
   Never just `UPDATE accounts SET balance = balance - 100`. Every movement creates **two balanced rows** (Debit + Credit summing to `0`) in an append-only `ledger_entries` table:
   ```sql
   -- Transfer $50 from Buyer (acct 1) to Merchant (acct 2)
   INSERT INTO ledger_entries (tx_id, account_id, amount) VALUES
     ('tx_555', 1, -5000),   -- Debit Buyer $50.00
     ('tx_555', 2, +5000);   -- Credit Merchant $50.00
   ```
4. **Inventory Flash Sale Contention**:
   Reserve stock atomically in Postgres (`UPDATE inventory SET stock = stock - 1 WHERE sku = 'PS5' AND stock >= 1 RETURNING stock`) or use a Redis Lua reservation with a 10-minute checkout hold timer, followed by **Transactional Outbox → Kafka** to trigger receipts & shipping.

---

<a id="case-8"></a>

### 12.8 Search Autocomplete / Typeahead (Google Search)

#### 1. Requirements
- User types `"sys"` → return top 5–10 popular completions (`"system design"`, `"system design interview"`, `"system restore"`) in **`< 50ms`** (every single keystroke!).

#### 2. Data Structure: The Trie (Prefix Tree) + Top-K Precomputation
```
              (root)
                │
               [s]
                │
               [y]
                │
               [s] ──► Top 5 Cached here: ["system design" (9M), "system32" (2M), ...]
              /   \
            [t]   ...
```
- **Naive Trie Problem**: Walking down to `"s→y→s"` and traversing millions of child leaves on every keystroke is way too slow!
- **Optimization**: **Cache the Top 5–10 queries directly at EVERY Trie node!** Now lookup for `"sys"` is just **3 pointer hops = `O(prefix_length)` (~0.1ms)**!

#### 3. Architecture (Decoupling Reads from Analytics Writes)
- **Read Path** (`< 20ms`): Client debounces keystrokes (`150ms`) + local browser cache → CDN / Edge → **Trie Servers** (whole top-10M-query Trie fits in ~1–2 GB RAM!) → Sharded by first letter (`a–m` on Shard 1, `n–z` on Shard 2, or dynamic load-balanced ranges).
- **Write / Ranking Path** (Offline / Async):
  Log user searches to **Kafka** → **Spark / Flink** aggregates frequencies every hour/day (with **exponential time decay** so recent trending topics outrank old ones) → Builds fresh Trie snapshot offline → Swaps new Trie into memory with **zero downtime**!

---

<a id="chapter-13"></a>

## Chapter 13 — The 45-Minute System Design Playbook & Anti-Patterns

### 13.1 Exact 45-Minute Execution Plan

| Phase | Time | Checklist |
|---|---|---|
| **1. Requirements** | 0–5 min | Clarify 3–4 core features, read/write ratio, DAU, latency SLA, consistency needs. State what is **out of scope**. |
| **2. Estimation** | 5–10 min | Compute Read QPS, Write QPS, Peak QPS (`3×`), Storage/5yr, Cache RAM (`20%`). Circle the **biggest bottleneck**! |
| **3. High-Level Design** | 10–25 min | Define API endpoints (`POST`/`GET`), DB Schema, and draw clean flow: `Client → CDN/LB → API → Cache → DB / Queue`. Walk through 1 Write flow + 1 Read flow end-to-end. |
| **4. Deep Dive** | 25–42 min | Solve the core hard problems: Sharding key, Hot-key caching, Idempotency, Async fan-out, Rate limiting, Replication lag, Dead Letter Queues. |
| **5. Wrap-Up** | 42–45 min | Check SPOFs, monitoring/alerts (RED metrics), and discuss future bottlenecks (10× scale). |

---

### 13.2 Top 10 System Design Anti-Patterns (Avoid These!)

1. **Jumping into Microservices & Kafka for 100 QPS**: Over-engineering kills velocity; justify every box with scale math!
2. **Storing Images/Videos in PostgreSQL**: Always store binary blobs in **S3 + CDN**, and only store the URL string in DB.
3. **Using `OFFSET` for infinite scroll**: Always use **Cursor/Keyset pagination**.
4. **Trusting client clocks or `FLOAT` for money**: Use **Server Snowflake IDs / Logical clocks** and **`BIGINT` cents + Double-Entry Ledgers**.
5. **Forgetting Read:Write ratios**: Optimizing writes when a system is `500:1` read-heavy (or vice versa) picks the wrong DB!
6. **Putting stateful sessions on API server RAM**: Breaks horizontal scaling behind a Load Balancer — keep app servers **stateless** (Redis/JWT).
7. **Syncing two writes across DB + Queue without Outbox**: Causes silent partial failures when a crash happens mid-request.
8. **Ignoring Hot Keys & Celebrity Fan-out**: Works in small tests, explodes in production when 1 viral user hits 1 shard.
9. **Assuming Redis / Networks never fail**: Always ask *"What if Redis is down? What if this webhook fires twice?"* (Fail-open, Circuit Breakers, Idempotency).
10. **Never calculating numbers**: Guessing *"maybe we need 50 shards"* when `3 TB` fits easily on 1–2 modern machines.

---

> 🏆 **Mastery Tip**: Don't just read this once. Pick **one case study per day**, close the notes, grab a blank sheet of paper or Excalidraw, set a 45-minute timer, and design it from scratch — then compare your design against Chapter 12!
