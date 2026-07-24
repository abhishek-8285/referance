# Foundational High-Level System Design (HLD) — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Distributed Systems, Databases, Load Balancers, Caching, Message Queues  
> **Goal**: Mastering foundational System Design concepts and trade-offs for technical interviews

---

## 1. Core System Design Building Blocks

```
[ Client / Mobile ]
        │
   (HTTPS / DNS)
        ▼
[ API Gateway / Load Balancer ] (Nginx / HAProxy / ALB)
        │
 ┌──────┴──────┐
 ▼             ▼
[ App Node 1 ] [ App Node 2 ] (Stateless Microservices)
 │      │        │      │
 │ (Read/Write)  │ (Read/Write)
 ▼      ▼        ▼      ▼
[ Redis Cache ]  [ Relational DB Primary ] (PostgreSQL / MySQL)
                        │
                  (Replication)
                        ▼
                 [ Read Replicas ]
```

---

## 2. Fundamental Architectural Concepts

### 2.1 Scaling Strategies: Horizontal vs. Vertical
- **Vertical Scaling (Scale-Up)**: Adding more CPU/RAM to a single server instance.
  - *Pros*: Simple, no code changes, no distributed complexity.
  - *Cons*: Hard hardware ceiling, expensive, single point of failure (SPOF).
- **Horizontal Scaling (Scale-Out)**: Adding more server instances behind a Load Balancer.
  - *Pros*: Virtually unlimited scale, fault-tolerant.
  - *Cons*: Requires **stateless** application design, introduces distributed system challenges (eventual consistency, network partitions).

### 2.2 Load Balancing Algorithms
1. **Round Robin**: Distributes requests sequentially across servers.
2. **Weighted Round Robin**: Routes more traffic to servers with higher specs.
3. **Least Connections**: Routes to the server with fewest active connections (ideal for long-lived WebSocket / database connections).
4. **IP Hash (Consistent Hashing)**: Hashes client IP to assign them to a fixed server (sticky sessions).

### 2.3 Caching Strategies
| Strategy | How it Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy Loading)** | Application reads Cache. On miss, reads DB, writes to Cache, and returns. | Cache contains only requested data; resilient to cache failures. | Initial read penalty (cache miss); stale data risk if DB updates bypass cache. |
| **Write-Through** | Application writes to Cache AND DB synchronously in one transaction. | Cache is never stale; immediate consistency for reads. | Write latency penalty (2 writes per update); cache populated with unread data. |
| **Write-Back (Write-Behind)** | Application writes to Cache; Cache asynchronously flushes to DB in background. | Extremely high write throughput; minimal write latency. | High risk of data loss if Cache node crashes before DB flush. |

### 2.4 Database Partitioning: Sharding vs. Replication
- **Replication (Primary-Replica)**: One Primary node accepts writes and streams WAL (Write-Ahead Log) to multiple Read Replicas.
  - *Use Case*: Read-heavy workloads (90% reads, 10% writes).
- **Sharding (Horizontal Partitioning)**: Dividing a large dataset across multiple database instances using a **Shard Key** (e.g., `hash(user_id) % num_shards`).
  - *Use Case*: Massive write volume or datasets exceeding single DB storage capacity (>2TB).
  - *Challenge*: Cross-shard joins are extremely slow and expensive.

---

## 3. Distributed System Theorems & Metrics

### 3.1 CAP Theorem
In a distributed data store experiencing a **Network Partition (P)**, you MUST choose between:
- **Consistency (C)**: Every read receives the most recent write or an error.
- **Availability (A)**: Every non-failing node returns a non-error response (without guaranteeing latest data).

> **Trade-off Rule**: You cannot choose "CA". Network partitions are inevitable in real networks. You must choose **CP** (e.g., HBase, MongoDB primary) or **AP** (e.g., Cassandra, DynamoDB).

### 3.2 Reliability Metrics: SLA, SLO, SLI
- **SLI (Service Level Indicator)**: The actual measured metric (e.g., Current p99 latency = 45ms).
- **SLO (Service Level Objective)**: The target goal agreed upon with engineering (e.g., p99 latency < 100ms for 99.9% of requests).
- **SLA (Service Level Agreement)**: The formal legal contract with clients including financial penalties if SLO is breached (e.g., 99.9% monthly uptime).

---

## 4. Engineering Trade-Off Decision Matrix

| Dimension | Option A | Option B | Decision Criteria |
| :--- | :--- | :--- | :--- |
| **Communication** | REST / HTTP (JSON) | gRPC / Protobuf | Use REST for public APIs; use gRPC for high-throughput internal microservice-to-microservice RPCs. |
| **Storage** | Relational (Postgres) | NoSQL (DynamoDB/Mongo) | Use Relational for ACID transactions & structured relationships; use NoSQL for unstructured, high-write key-value data. |
| **Data Flow** | Synchronous (REST API) | Asynchronous (Kafka) | Use Sync when client requires immediate response; use Async (Kafka) for background processing & event-driven decoupling. |

---

## 5. Common System Design Interview Questions

**Q1: How do you handle database scaling when reads outpace writes by 100:1?**
**Answer**: 
First, implement **Read Replicas** behind a database load balancer. All `INSERT`/`UPDATE` queries route to the Primary DB, while `SELECT` queries are distributed across 3+ Read Replicas using asynchronous replication.
Second, introduce a **Cache-Aside layer (Redis)** in front of the database for high-frequency queries. Set reasonable TTLs (e.g., 5 minutes) and invalidate cache keys upon updates. This offloads ~90% of read traffic from reaching the database entirely.

**Q2: What is the difference between Strong Consistency and Eventual Consistency?**
**Answer**:
*Strong Consistency* guarantees that after an update completes, any subsequent read across any replica will immediately return the updated value. This requires synchronous replication and locking, which increases write latency and decreases availability.
*Eventual Consistency* allows read replicas to temporarily return stale data immediately after a write, but guarantees all replicas will converge to the same state eventually (typically within milliseconds). This provides maximum availability and low write latency (used in AP systems like Cassandra).

---

## 6. Checklist
- [ ] Understand Horizontal vs Vertical Scaling
- [ ] Know the 3 caching strategies (Cache-Aside, Write-Through, Write-Back)
- [ ] Understand Primary-Replica Replication vs Sharding
- [ ] Can explain CAP theorem trade-offs clearly
- [ ] Know how SLA, SLO, and SLI differ
