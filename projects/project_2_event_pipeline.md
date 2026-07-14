# Project 2: Distributed Event Pipeline (Go, Kafka, Redis, K8s)

**Phase:** 3 (Weeks 11-16)
**Primary Technologies:** Go, Redis, Kafka, Kubernetes (Minikube/Kind)
**Goal:** Break a monolithic API into an event-driven microservices architecture deployed on Kubernetes.

## System Requirements

1. **Redis Caching & Rate Limiting (Task API Expansion):**
   - Implement caching for the `GET /tasks` endpoint. If the data is in Redis, return it directly without hitting PostgreSQL.
   - Implement a Cache Invalidation strategy (e.g., when a task is updated or deleted, clear the cache for that user).
   - Implement a custom Rate Limiter middleware using a Redis Lua script (e.g., max 100 requests per minute per IP or User).

2. **Kafka Producer (Task API Expansion):**
   - Add a Kafka Producer to the Task Manager API.
   - Every time a task's status changes to "Completed", publish an event to a Kafka topic named `task-events`.
   - The payload should be JSON: `{"event_id": UUID, "task_id": INT, "user_id": INT, "status": "Completed", "timestamp": "ISO8601"}`.

3. **Notification Microservice (New Project):**
   - Create a completely new Go microservice (`notification-service`).
   - Implement a Kafka Consumer that subscribes to the `task-events` topic.
   - When a "Completed" event is received, the service should log: `"Sending congratulatory email to user_id: {user_id} for completing task_id: {task_id}"`.
   - **Idempotency:** Ensure that if Kafka delivers the same event twice, the "email" is only sent once (you can use Redis to track processed `event_id`s).

4. **Dead Letter Queue (DLQ):**
   - If the Notification Service fails to process an event (e.g., malformed JSON), route the event to a `task-events-dlq` topic instead of crashing or getting stuck in an infinite retry loop.

5. **Kubernetes Deployment:**
   - Write multi-stage Dockerfiles for both the Task API and the Notification Service.
   - Write Kubernetes manifests (`Deployment`, `Service`, `ConfigMap`, `Secret`) for:
     - PostgreSQL (StatefulSet)
     - Redis (StatefulSet)
     - Kafka & Zookeeper
     - Task Manager API
     - Notification Service
   - Implement Liveness and Readiness probes for the Go microservices.
   - Expose the Task Manager API locally using a K8s Ingress.

## Acceptance Criteria
- [ ] Marking a task "Completed" via HTTP requests updates the Postgres DB, clears the Redis cache, and triggers a log line in the Notification Service via Kafka.
- [ ] Flooding the API triggers a `429 Too Many Requests` response from the Redis rate limiter.
- [ ] Restarting the Notification Service does not cause it to miss events that were published while it was down (Kafka consumer offset management).
- [ ] The entire architecture runs cleanly via `kubectl apply -f k8s/` on a local Minikube or Kind cluster.
