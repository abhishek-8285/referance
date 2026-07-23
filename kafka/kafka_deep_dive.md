# Apache Kafka Deep Dive — SDE-1 Interview Mastery Guide

> **Stack**: Go + Kafka + Sarama / franz-go  
> **Target**: SDE-1 (2 Years Experience)  
> **Focus**: Producer/Consumer config, Delivery semantics, Partitioning, Rebalancing, DLQ, Idempotency

---

## How to Use This Guide

```
Read concept → Study internals diagram → Run the Go lab → Answer interview question aloud → Check checklist
```

---

## Module 1: Kafka Architecture Internals

### 1.1 Core Components

```
Producer → [Topic: "task-events"] → Broker Cluster → Consumer Group
                                           |
                              Topic is split into Partitions
                              Each Partition is an ordered, append-only log

Partition 0: [msg1] [msg4] [msg7] ...  ← Ordered within partition
Partition 1: [msg2] [msg5] [msg8] ...
Partition 2: [msg3] [msg6] [msg9] ...
```

**Key Entities**:

| Entity | Description |
| :--- | :--- |
| **Topic** | Logical channel. Messages are published to topics. |
| **Partition** | Ordered, append-only log segment. Unit of parallelism. |
| **Offset** | Unique sequential ID of a message within a partition. |
| **Broker** | A single Kafka server. A cluster has multiple brokers. |
| **Leader** | One broker per partition that handles all reads and writes. |
| **Replica** | Copies of a partition on other brokers for fault tolerance. |
| **ISR** | In-Sync Replicas: replicas caught up with the leader. |

### 1.2 Ordering Guarantee — Most Tested Interview Concept

```
❌ Kafka does NOT guarantee global ordering across a topic.
✅ Kafka ONLY guarantees ordering within a single partition.

How to ensure related messages are ordered:
→ Use a consistent partition key (e.g., user_id, order_id)
→ hash(key) % numPartitions = partition assignment
→ All messages with key="user_123" → always go to Partition 2
```

```
Example: E-commerce Order Events
Events: ORDER_CREATED, PAYMENT_PROCESSED, ORDER_SHIPPED for order_id=789

Key = "789" → always routes to Partition 1
Partition 1: [ORDER_CREATED] → [PAYMENT_PROCESSED] → [ORDER_SHIPPED]
✅ Correct ordering preserved for this order
```

### 1.3 Replication & ISR

```
Topic: task-events, Partition 0, Replication Factor = 3

Broker 1 (Leader):  [0][1][2][3][4]  ← Leader: handles all reads/writes
Broker 2 (Replica): [0][1][2][3][4]  ← In-Sync Replica (ISR)
Broker 3 (Replica): [0][1][2]        ← Lagging → Removed from ISR temporarily

acks=all setting: Producer waits for ALL ISR brokers to acknowledge write
→ No data loss even if leader crashes immediately after write
```

---

## Module 2: Producer Configuration & Delivery Semantics

### 2.1 The 3 Delivery Guarantees

```
At-Most-Once:    Message may be lost. Never duplicated.
                 acks=0 (fire and forget)
                 Use case: Metrics, analytics where some loss is acceptable

At-Least-Once:  Message never lost. May be duplicated.
                 acks=1 or acks=all + retries > 0
                 Use case: Most business events (with idempotent consumers)

Exactly-Once:   Message never lost, never duplicated.
                 Requires: Idempotent Producer + Kafka Transactions
                 Use case: Financial transactions, billing events
```

### 2.2 Critical Producer Settings

```go
// go get github.com/IBM/sarama (formerly Shopify/sarama)
package producer

import (
    "github.com/IBM/sarama"
    "log/slog"
)

func NewProducer(brokers []string) (sarama.SyncProducer, error) {
    config := sarama.NewConfig()

    // ---- DELIVERY GUARANTEE SETTINGS ----

    // acks=all: Wait for ALL In-Sync Replicas to acknowledge
    // This is the safest setting — no data loss even on leader failure
    config.Producer.RequiredAcks = sarama.WaitForAll

    // Retry failed sends (network blips, leader elections)
    config.Producer.Retry.Max = 5
    config.Producer.Retry.Backoff = 100 * time.Millisecond

    // IDEMPOTENT PRODUCER: Assigns sequence numbers to detect duplicate sends
    // Prevents duplicates caused by producer retrying after a network timeout
    // (where the broker DID receive the message but ACK was lost)
    config.Producer.Idempotent = true

    // Required when Idempotent = true
    config.Net.MaxOpenRequests = 1

    // Return successes and errors for SyncProducer
    config.Producer.Return.Successes = true
    config.Producer.Return.Errors = true

    // Compression (reduces network I/O significantly for text/JSON payloads)
    config.Producer.Compression = sarama.CompressionSnappy

    return sarama.NewSyncProducer(brokers, config)
}

// Sending a message with a partition key
func PublishTaskEvent(producer sarama.SyncProducer, userID string, payload []byte) error {
    msg := &sarama.ProducerMessage{
        Topic: "task-events",
        // KEY determines partition routing: hash(key) % numPartitions
        // All events for same userID go to same partition → ordering preserved
        Key:   sarama.StringEncoder(userID),
        Value: sarama.ByteEncoder(payload),
        // Optional: Add metadata headers for tracing
        Headers: []sarama.RecordHeader{
            {Key: []byte("event-type"), Value: []byte("TASK_CREATED")},
            {Key: []byte("trace-id"),   Value: []byte("abc-123")},
        },
    }

    partition, offset, err := producer.SendMessage(msg)
    if err != nil {
        return fmt.Errorf("publish task event: %w", err)
    }

    slog.Info("message published",
        "topic", "task-events",
        "partition", partition,
        "offset", offset,
    )
    return nil
}
```

### 2.3 Interview Q: How Does the Idempotent Producer Work?

```
Problem Without Idempotency:
1. Producer sends message (seq=1)
2. Broker writes message, sends ACK
3. ACK is lost in network
4. Producer retries (thinks it failed)
5. Broker writes DUPLICATE message (seq=1 again)
6. Consumer receives msg twice → Bug!

With Idempotent Producer:
1. Kafka assigns each producer a PID (Producer ID)
2. Each message gets a monotonically increasing sequence number
3. Broker tracks: "last seq number seen from PID=42"
4. When retry arrives with same seq=1 → Broker deduplicates
5. Consumer receives exactly once per producer session ✅
```

---

## Module 3: Consumer Configuration & Group Rebalancing

### 3.1 Consumer Groups — Scaling Out Consumption

```
Topic: task-events (4 Partitions)

Consumer Group A (Task Processing Service):
  Consumer A1 → Partition 0, Partition 1
  Consumer A2 → Partition 2, Partition 3

Consumer Group B (Analytics Service):
  Consumer B1 → Partition 0, Partition 1, Partition 2, Partition 3

Key Rules:
1. Each partition is assigned to EXACTLY ONE consumer within a group
2. Multiple consumer groups can read the SAME partition independently
3. Adding consumers beyond numPartitions → extra consumers sit IDLE
4. numPartitions = maximum parallelism for a consumer group
```

### 3.2 Consumer Rebalancing — What Triggers It

```
Rebalance is triggered when:
1. A consumer joins the group (scale up)
2. A consumer leaves (crash, graceful shutdown, heartbeat timeout)
3. New partitions are added to the topic
4. session.timeout.ms exceeded (consumer didn't send heartbeat in time)

During rebalance:
→ ALL consumers in the group STOP consuming (stop-the-world)
→ Group Coordinator (a broker) reassigns partitions
→ Consumers resume from last committed offset

Interview tip: Rebalancing is expensive. Minimize by:
1. Using Static Group Membership (group.instance.id) — avoids rebalance on short restarts
2. Setting session.timeout.ms correctly (not too low → false timeouts)
3. Using Cooperative Sticky Assignor (incremental rebalancing — only moves partitions that need reassigning)
```

### 3.3 Offset Management — Manual vs Auto Commit

```go
// Auto-commit is DANGEROUS for at-least-once semantics:
// → Kafka commits offset on a timer BEFORE your processing succeeds
// → If processing fails after auto-commit → message is LOST (at-most-once!)

// ✅ ALWAYS use manual offset commit for business-critical consumers

func NewConsumer(brokers []string, groupID string) (sarama.ConsumerGroup, error) {
    config := sarama.NewConfig()

    // DISABLE auto-commit
    config.Consumer.Offsets.AutoCommit.Enable = false

    // Start reading from oldest unread message on first run
    config.Consumer.Offsets.Initial = sarama.OffsetOldest

    // Heartbeat interval (must be < session.timeout.ms / 3)
    config.Consumer.Group.Heartbeat.Interval = 3 * time.Second

    // If no heartbeat received within this window → consumer considered dead → rebalance
    config.Consumer.Group.Session.Timeout = 10 * time.Second

    // Max time for a rebalance to complete
    config.Consumer.Group.Rebalance.Timeout = 60 * time.Second

    return sarama.NewConsumerGroup(brokers, groupID, config)
}

// Sarama ConsumerGroupHandler implementation
type TaskEventHandler struct {
    taskService *service.TaskService
}

// Called at start of each rebalance session
func (h *TaskEventHandler) Setup(sess sarama.ConsumerGroupSession) error {
    slog.Info("consumer session started", "claims", sess.Claims())
    return nil
}

// Called at end of each rebalance session
func (h *TaskEventHandler) Cleanup(sess sarama.ConsumerGroupSession) error {
    slog.Info("consumer session ended")
    return nil
}

// ConsumeClaim is called in a separate goroutine for each partition assigned
func (h *TaskEventHandler) ConsumeClaim(
    sess sarama.ConsumerGroupSession,
    claim sarama.ConsumerGroupClaim,
) error {
    for {
        select {
        case msg, ok := <-claim.Messages():
            if !ok {
                return nil // channel closed during rebalance
            }

            // Process the message
            if err := h.taskService.ProcessEvent(sess.Context(), msg.Value); err != nil {
                slog.Error("failed to process message",
                    "topic", msg.Topic,
                    "partition", msg.Partition,
                    "offset", msg.Offset,
                    "error", err,
                )
                // Do NOT mark message as processed → it will be redelivered
                // Route to DLQ instead (see Module 4)
                continue
            }

            // ✅ Mark AFTER successful processing (manual commit)
            sess.MarkMessage(msg, "")

        case <-sess.Context().Done():
            return nil
        }
    }
}
```

---

## Module 4: Idempotency Patterns (Critical for SDE-1)

### 4.1 Why Idempotent Consumers Are Non-Negotiable

```
At-least-once delivery means: your consumer WILL receive duplicates.
Cause: Network failures, broker leader elections, consumer crashes before commit.

Consumer receives: [msg offset=50] → processes → crashes before MarkMessage()
Consumer restarts → reads from last committed offset=49
Consumer receives: [msg offset=50] AGAIN

If your processing isn't idempotent → duplicate database writes, double charges, etc.
```

### 4.2 Idempotency Implementation Patterns

```go
// Pattern 1: Unique Event ID + DB Deduplication (Most Reliable)
// Every event payload must contain a globally unique event_id (UUID)

type TaskCreatedEvent struct {
    EventID   string    `json:"event_id"`   // UUID v4 from producer
    TaskID    string    `json:"task_id"`
    UserID    int       `json:"user_id"`
    CreatedAt time.Time `json:"created_at"`
}

func (s *TaskService) ProcessEvent(ctx context.Context, raw []byte) error {
    var event TaskCreatedEvent
    if err := json.Unmarshal(raw, &event); err != nil {
        return fmt.Errorf("unmarshal event: %w", err)
    }

    // Check if we already processed this event
    // Uses INSERT ... ON CONFLICT DO NOTHING (atomic deduplication)
    inserted, err := s.repo.InsertEventIfNotSeen(ctx, event.EventID)
    if err != nil {
        return fmt.Errorf("dedup check: %w", err)
    }
    if !inserted {
        // Already processed — safe to skip (idempotent!)
        slog.Info("duplicate event skipped", "event_id", event.EventID)
        return nil
    }

    // Process the event for the first time
    return s.repo.CreateTask(ctx, event.TaskID, event.UserID)
}
```

```sql
-- Database schema for event deduplication
CREATE TABLE processed_events (
    event_id    UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ DEFAULT NOW()
);

-- The atomic deduplication query (used by InsertEventIfNotSeen)
INSERT INTO processed_events (event_id)
VALUES ($1)
ON CONFLICT (event_id) DO NOTHING
RETURNING event_id;
-- Returns row if inserted (first time), returns nothing if duplicate
```

```go
// Pattern 2: Redis-based Deduplication (Lower latency, not durable)
func (s *TaskService) isAlreadyProcessed(ctx context.Context, eventID string) (bool, error) {
    key := "processed_event:" + eventID
    // SET key 1 NX PX 86400000  (NX=only set if not exists, PX=expire after 24h)
    set, err := s.redis.SetNX(ctx, key, 1, 24*time.Hour).Result()
    if err != nil {
        return false, err
    }
    // set=true means we set it (first time) → NOT already processed
    // set=false means key existed (duplicate) → already processed
    return !set, nil
}
```

---

## Module 5: Dead Letter Queue (DLQ) Implementation

### 5.1 Why You Need a DLQ

```
Problem: Consumer receives a malformed/unparseable message
→ Processing fails every time
→ Consumer is stuck retrying forever
→ All subsequent messages in that partition are BLOCKED

Solution: After N retries, route the failed message to a DLQ topic
→ Normal consumer continues processing
→ DLQ messages are investigated/replayed separately
```

### 5.2 Complete DLQ Pattern in Go

```go
// DLQ Producer — sends failed messages to dead letter topic
type DLQProducer struct {
    producer sarama.SyncProducer
}

type DLQMessage struct {
    OriginalTopic     string            `json:"original_topic"`
    OriginalPartition int32             `json:"original_partition"`
    OriginalOffset    int64             `json:"original_offset"`
    FailureReason     string            `json:"failure_reason"`
    RetryCount        int               `json:"retry_count"`
    OriginalPayload   []byte            `json:"original_payload"`
    FailedAt          time.Time         `json:"failed_at"`
    Headers           map[string]string `json:"headers"`
}

func (d *DLQProducer) SendToDLQ(ctx context.Context, original *sarama.ConsumerMessage, reason string, retries int) error {
    dlqPayload := DLQMessage{
        OriginalTopic:     original.Topic,
        OriginalPartition: original.Partition,
        OriginalOffset:    original.Offset,
        FailureReason:     reason,
        RetryCount:        retries,
        OriginalPayload:   original.Value,
        FailedAt:          time.Now().UTC(),
    }

    encoded, err := json.Marshal(dlqPayload)
    if err != nil {
        return fmt.Errorf("marshal dlq message: %w", err)
    }

    dlqTopic := original.Topic + ".dlq"
    _, _, err = d.producer.SendMessage(&sarama.ProducerMessage{
        Topic: dlqTopic,
        Key:   sarama.ByteEncoder(original.Key),
        Value: sarama.ByteEncoder(encoded),
    })
    return err
}

// Consumer with retry + DLQ routing
const maxRetries = 3

func (h *TaskEventHandler) processWithRetryAndDLQ(
    ctx context.Context,
    msg *sarama.ConsumerMessage,
    sess sarama.ConsumerGroupSession,
) {
    var lastErr error
    for attempt := 1; attempt <= maxRetries; attempt++ {
        lastErr = h.taskService.ProcessEvent(ctx, msg.Value)
        if lastErr == nil {
            sess.MarkMessage(msg, "")
            return
        }

        slog.Warn("processing failed, retrying",
            "attempt", attempt,
            "max_retries", maxRetries,
            "error", lastErr,
        )

        // Exponential backoff between retries
        time.Sleep(time.Duration(attempt*attempt) * 100 * time.Millisecond)
    }

    // All retries exhausted → send to DLQ
    slog.Error("sending message to DLQ after max retries",
        "topic", msg.Topic,
        "partition", msg.Partition,
        "offset", msg.Offset,
        "error", lastErr,
    )

    if err := h.dlqProducer.SendToDLQ(ctx, msg, lastErr.Error(), maxRetries); err != nil {
        slog.Error("failed to send to DLQ", "error", err)
        // Do NOT mark message → will be retried on next consumer restart
        return
    }

    // Mark as processed so main consumer moves forward
    sess.MarkMessage(msg, "")
}
```

---

## Module 6: Transactional Outbox Pattern

### 6.1 The Dual-Write Problem

```
❌ WRONG — Race Condition:
HTTP Handler:
  1. INSERT task INTO postgres  ← Succeeds
  2. producer.SendMessage(kafka) ← FAILS (network blip)
  Result: Task exists in DB, but NO event in Kafka
          → Notification Service never knows task was created
          → DATA INCONSISTENCY

✅ CORRECT — Transactional Outbox:
HTTP Handler:
  1. BEGIN postgres transaction
  2. INSERT task INTO tasks
  3. INSERT event INTO outbox_events  ← Same transaction!
  4. COMMIT
  ← If anything fails, BOTH inserts rollback atomically

Background Worker (Outbox Publisher):
  5. SELECT * FROM outbox_events WHERE published = false LIMIT 100
  6. producer.SendMessage(kafka) for each event
  7. UPDATE outbox_events SET published = true WHERE id = $1
  → At-least-once delivery: if step 6 crashes, step 5 retries
  → Consumer must be idempotent (handles duplicates)
```

### 6.2 Go Implementation

```go
// Domain layer — Outbox event schema
type OutboxEvent struct {
    ID          uuid.UUID `db:"id"`
    AggregateID string    `db:"aggregate_id"`
    EventType   string    `db:"event_type"`
    Payload     []byte    `db:"payload"`
    Published   bool      `db:"published"`
    CreatedAt   time.Time `db:"created_at"`
}

// Service layer — write task + outbox in one transaction
func (s *TaskService) CreateTask(ctx context.Context, req CreateTaskRequest) (*Task, error) {
    var task *Task

    err := s.db.BeginTxFunc(ctx, func(tx pgx.Tx) error {
        var err error
        // Step 1: Insert the actual task
        task, err = s.taskRepo.CreateWithTx(ctx, tx, req)
        if err != nil {
            return fmt.Errorf("create task: %w", err)
        }

        // Step 2: Insert outbox event in SAME transaction
        payload, _ := json.Marshal(TaskCreatedEvent{
            EventID:  uuid.New().String(),
            TaskID:   task.ID.String(),
            UserID:   task.UserID,
        })

        outboxEvent := OutboxEvent{
            ID:          uuid.New(),
            AggregateID: task.ID.String(),
            EventType:   "TASK_CREATED",
            Payload:     payload,
        }
        return s.outboxRepo.InsertWithTx(ctx, tx, outboxEvent)
    })

    return task, err
}

// Background Outbox Publisher (runs as a goroutine in main.go)
func (p *OutboxPublisher) Run(ctx context.Context) {
    ticker := time.NewTicker(500 * time.Millisecond)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            if err := p.publishPendingEvents(ctx); err != nil {
                slog.Error("outbox publish error", "error", err)
            }
        case <-ctx.Done():
            return
        }
    }
}

func (p *OutboxPublisher) publishPendingEvents(ctx context.Context) error {
    events, err := p.outboxRepo.GetUnpublished(ctx, 100)
    if err != nil {
        return err
    }

    for _, event := range events {
        _, _, err := p.kafkaProducer.SendMessage(&sarama.ProducerMessage{
            Topic: "task-events",
            Key:   sarama.StringEncoder(event.AggregateID),
            Value: sarama.ByteEncoder(event.Payload),
        })
        if err != nil {
            slog.Error("kafka publish failed", "event_id", event.ID, "error", err)
            continue // retry next tick
        }

        if err := p.outboxRepo.MarkPublished(ctx, event.ID); err != nil {
            slog.Error("mark published failed", "event_id", event.ID, "error", err)
        }
    }
    return nil
}
```

---

## Module 7: Top Interview Questions & Model Answers

### Q1: "How does Kafka guarantee message ordering?"

> Kafka guarantees ordering **only within a single partition**, not across the entire topic. When a producer sends a message, if a key is provided, Kafka uses `hash(key) % numPartitions` to route it deterministically. All messages with the same key always go to the same partition. For example, all events for `order_id=789` go to Partition 2, so they are always processed in order: `ORDER_CREATED → PAYMENT_PROCESSED → ORDER_SHIPPED`. If no key is provided, Kafka uses round-robin assignment, which means related messages could land in different partitions and be processed out of order.

---

### Q2: "Explain at-least-once vs exactly-once delivery."

> **At-least-once**: The producer sets `acks=all` and `retries > 0`. If the broker receives a message but the ACK is lost in the network, the producer retries and sends a duplicate. Consumers receive duplicates, so they must be designed to be idempotent — using a unique `event_id` in Redis or Postgres to detect and skip already-processed messages.
>
> **Exactly-once**: Achieved with Kafka's Idempotent Producer (assigned PID + sequence numbers to deduplicate retries at the broker) combined with Kafka Transactions, which atomically commit consumer offset and producer send in one operation. This is significantly more complex and has performance overhead. For most SDE-1 use cases, at-least-once delivery with idempotent consumers is the pragmatic choice.

---

### Q3: "What is consumer group rebalancing and why is it a problem?"

> A rebalance occurs when the consumer group membership changes — a consumer joins, crashes, or exceeds the session timeout. During a rebalance, **all consumers in the group stop consuming** while the Group Coordinator broker reassigns partitions. This "stop-the-world" pause can cause processing latency spikes. You minimize rebalances by: (1) using **Static Group Membership** (`group.instance.id`) so Kafka doesn't trigger a rebalance on short consumer restarts — it waits for `session.timeout.ms` instead. (2) Using the **Cooperative Sticky Assignor** which only reassigns partitions that actually need to move, rather than revoking all partitions and reassigning from scratch.

---

### Q4: "What is the Transactional Outbox Pattern and when do you use it?"

> The Outbox Pattern solves the dual-write problem: writing to your database AND publishing to Kafka as two separate operations is inherently unsafe — one can succeed while the other fails. Instead, you write the task and the outbox event **in the same database transaction** — they succeed or fail atomically. A separate background publisher goroutine polls the outbox table for unpublished events and publishes them to Kafka, then marks them as published. Since Kafka publishing can fail and be retried, the consumer receives at-least-once delivery and must be idempotent. I use this when data consistency between the database and Kafka is a strict requirement — for example, ensuring that every created task always results in a notification event with no possibility of silent data loss.

---

## Module 8: SDE-1 Interview Readiness Checklist

### 🧠 Concepts — Can You Explain Without Notes?
- [ ] Kafka partition model and why ordering is per-partition only
- [ ] How `hash(key) % numPartitions` determines partition routing
- [ ] Difference between `acks=0`, `acks=1`, `acks=all`
- [ ] At-most-once vs At-least-once vs Exactly-once semantics
- [ ] How idempotent producer uses PID + sequence numbers
- [ ] Consumer group partition assignment rules (1 partition → 1 consumer per group)
- [ ] What triggers rebalancing and why it pauses consumption
- [ ] Manual vs auto offset commit and why auto-commit is dangerous
- [ ] DLQ purpose and when to route messages to it
- [ ] Transactional Outbox Pattern — why it exists and how it works

### 💻 Labs — Have You Actually Run These?
- [ ] Run Kafka locally via Docker Compose with Zookeeper/KRaft
- [ ] Write a Go producer with `acks=all` + Idempotent=true, send 1000 messages
- [ ] Write a Go consumer with manual offset commit using Sarama ConsumerGroup
- [ ] Simulate a duplicate message and confirm idempotent consumer skips it
- [ ] Implement the Outbox table schema and publisher goroutine
- [ ] Send a malformed message and verify it routes to DLQ topic

### 📦 Code — Have You Written and Reviewed?
- [ ] Sarama producer config with all critical fields explained
- [ ] ConsumerGroupHandler with `Setup`, `Cleanup`, `ConsumeClaim`
- [ ] Idempotency check using `INSERT ... ON CONFLICT DO NOTHING`
- [ ] DLQ message struct with original topic/partition/offset metadata
- [ ] Retry loop with exponential backoff → DLQ on max retries
- [ ] Outbox publisher goroutine with `context.Done()` graceful shutdown
