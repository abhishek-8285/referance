# Microservices Architecture — Backend Engineer's Playbook

> **Audience**: SDE-1 with 2 years of backend experience transitioning to distributed systems.
> **Tech Stack Focus**: Go, Kafka, Redis, PostgreSQL, Kubernetes.
> **Philosophy**: Microservices solve organizational and deployment scaling problems, not performance problems. Don't split a monolith until it hurts.

---

## 1. Service Decomposition Strategies

### How to Split a System
Decomposing a system isn't about lines of code; it's about business domains and data ownership.

1.  **Decompose by Business Capability**: Split by business functions (e.g., `Order Service`, `Billing Service`, `Shipping Service`).
2.  **Domain-Driven Design (DDD) - Bounded Contexts**: Every service owns its specific data model. A "User" in the `Billing Service` has a credit card; a "User" in the `Shipping Service` has an address. They don't need to share a database table.
3.  **Strangler Fig Pattern**: How to migrate a monolith. Don't rewrite from scratch. Instead, intercept traffic at the edge, route a specific endpoint (e.g., `/api/payments`) to a new microservice, and route everything else to the legacy monolith.

### 🚩 When NOT to Split (Anti-Patterns)
*   **The Distributed Monolith**: You split the code, but they still share the same PostgreSQL database. Now you have network latency *and* database coupling. (Rule: One database per service).
*   **Chatty Microservices**: Service A needs to call Service B 50 times per request. Merge them back together.

---

## 2. API Gateway Pattern

### What It Is
Instead of frontend clients (React, iOS) talking to 15 different microservices, they talk to one single entry point: The API Gateway.

### Responsibilities
*   **Routing**: `/users/*` goes to User Service, `/orders/*` goes to Order Service.
*   **Cross-Cutting Concerns**: 
    *   **Authentication**: Validate JWTs once at the gateway. Downstream services trust the gateway.
    *   **Rate Limiting**: Use Redis-backed sliding windows at the edge.
*   **Backend for Frontend (BFF)**: Sometimes you need one gateway for Mobile (smaller payloads) and one for Web (heavy payloads).

### Real-World Go Context
You can build a fast, concurrent API Gateway in Go using `net/http` or lightweight reverse proxies like Traefik/Kong.

---

## 3. Service Discovery

### The Problem
In Kubernetes, Pod IPs change constantly. How does the `Order Service` know the IP of the `Payment Service`?

### The Solution: Server-Side Discovery (Kubernetes)
You don't need Eureka or Consul if you are on Kubernetes.
*   K8s provides an internal DNS (`payment-service.default.svc.cluster.local`).
*   When your Go code makes an HTTP request to `http://payment-service:8080`, K8s internal DNS resolves it to a virtual IP (ClusterIP).
*   `kube-proxy` load-balances the request across the healthy Pods.

---

## 4. Resilience: Circuit Breakers

### The Problem
If the `Payment Service` goes down, the `Order Service` will hang waiting for HTTP timeouts. The threads/goroutines pile up, memory spikes, and soon the `Order Service` crashes too (Cascading Failure).

### The Solution: Circuit Breaker
Wrap external calls in a state machine (Closed → Open → Half-Open).

*   **Closed**: Normal operation.
*   **Open**: If >50% of requests fail in the last 10 seconds, "open" the circuit. Fast-fail all new requests immediately (return 503) without hitting the downed service.
*   **Half-Open**: After 30 seconds, let 1 request through. If it succeeds, close the circuit. If it fails, open it again.

### Go Implementation Example
Use `sony/gobreaker`.
```go
var cb *gobreaker.CircuitBreaker

func init() {
    cb = gobreaker.NewCircuitBreaker(gobreaker.Settings{
        Name:        "PaymentAPI",
        MaxRequests: 1, // for half-open
        Interval:    0,
        Timeout:     30 * time.Second, // Open to Half-Open time
        ReadyToTrip: func(counts gobreaker.Counts) bool {
            return counts.ConsecutiveFailures > 5
        },
    })
}

// In your service layer:
body, err := cb.Execute(func() (interface{}, error) {
    // Make the actual HTTP call to Payment Service
    return http.Get("http://payment-service/api/pay")
})
```

---

## 5. Distributed Transactions: The Saga Pattern

### The Problem
You can't use SQL `BEGIN...COMMIT` across multiple databases. If an order requires deducting inventory (InventoryDB) and charging a card (PaymentDB), how do you ensure ACID properties?

### The Solution: Sagas
A Saga is a sequence of local transactions. If one step fails, you execute **Compensating Transactions** (undo operations) for the steps that succeeded.

### Type 1: Choreography (Event-Driven via Kafka)
No central brain. Services react to events. Highly decoupled.
1. `Order Service` saves order as PENDING. Publishes `OrderCreated` to Kafka.
2. `Inventory Service` consumes event. Reserves stock. Publishes `StockReserved`.
3. `Payment Service` consumes `StockReserved`. Charges card. Publishes `PaymentSuccess`.
4. `Order Service` consumes `PaymentSuccess`. Marks order CONFIRMED.

*What if payment fails?*
`Payment Service` publishes `PaymentFailed`. `Inventory Service` consumes it and adds the stock back (Compensation).

### Type 2: Orchestration
A central brain (Orchestrator Service) tells others what to do via sync/async commands. Better for complex workflows (like travel booking) where you need to track the exact state of the global transaction.

---

## 6. Eventual Consistency & The Outbox Pattern

### The Problem (Dual Write)
In Go, you save a user to PostgreSQL, and then publish a `UserCreated` event to Kafka.
What if the DB commits, but the network crashes before Kafka receives the event? The system is permanently inconsistent.

### The Solution: Transactional Outbox
1. Create an `outbox_events` table in PostgreSQL.
2. Open a DB Transaction.
3. Save the new User to `users` table.
4. Save the event payload to `outbox_events` table.
5. COMMIT. (Since it's one DB, it's atomic).
6. A separate background worker (or Debezium/CDC) reads the `outbox_events` table and reliably pushes them to Kafka, then marks them as sent.

> **Takeaway**: Never write to a DB and a message broker in sequence without an outbox or two-phase commit.

---

## 7. Distributed Tracing & Observability

### The Problem
A user clicks "Buy". The request hits the Gateway → Order Service → Kafka → Payment Service. It fails. Where did it fail? Without distributed tracing, logs are useless.

### The Solution: OpenTelemetry (OTel)
You must pass a `Trace-ID` through every boundary.

1. **Gateway**: Generates a `Trace-ID` and puts it in the HTTP Header `traceparent`.
2. **Order Service (Go)**: Extracts the header using `otelhttp`. When making a DB query (`pgx`), it passes the `context.Context` which contains the trace. It logs errors with `slog` injected with the `Trace-ID`.
3. **Kafka**: The producer injects the `Trace-ID` into the Kafka Record Headers.
4. **Payment Service**: Consumes the Kafka message, extracts the header, and continues the trace.

### Interview Talking Points
*   **Logs** tell you *what* happened (slog).
*   **Metrics** tell you *when* things are broken (Prometheus/Grafana).
*   **Traces** tell you *where* it's broken (OpenTelemetry/Jaeger).

---

## Practice Interview Questions
1. **"How do you handle a scenario where Service A calls Service B, but Service B is extremely slow?"** (Answer: Context timeouts, Circuit Breakers, Bulkheads).
2. **"How do you ensure data consistency across microservices?"** (Answer: Sagas for distributed transactions, Outbox Pattern for reliable event publishing).
3. **"Why not use a shared database?"** (Answer: Tight coupling. A schema change in one service breaks another. Eliminates the ability to scale DBs independently).

---
*Last Updated: July 2026 | Part of Backend Engineer Master Handbook*
