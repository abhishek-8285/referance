# Backend Engineer Master Handbook — Study Plan

## Philosophy

> **Learn → Do → Teach → Review**
> You don't "know" something until you can explain it simply, build it from scratch, and debug it under pressure.

---

## 📚 Study Modules & Deep-Dive Reference Index

| Category | Study Guides & Deep-Dives |
| :--- | :--- |
| **Go Engineering** | - [Go Top 100 Interview Q&A](file:///home/abhishek/Desktop/referance/golang/golang_top_100_interview_questions.md)<br>- [Go Design Patterns](file:///home/abhishek/Desktop/referance/golang/go_design_patterns.md)<br>- [Go 1.22/1.23 Features & Best Practices](file:///home/abhishek/Desktop/referance/golang/go_latest_features_and_best_practices.md)<br>- [Go Modules & HTTP Client Hardening](file:///home/abhishek/Desktop/referance/golang/go_modules_and_http_hardening.md) |
| **Testing & Protocols** | - [Advanced Go Testing Patterns (Testcontainers & Mocks)](file:///home/abhishek/Desktop/referance/testing/go_testing_deep_dive.md)<br>- [gRPC & Protocol Buffers in Go](file:///home/abhishek/Desktop/referance/grpc/grpc_deep_dive.md) |
| **Low-Level Design (LLD)** | - [LLD Concurrency & Thread Safety](file:///home/abhishek/Desktop/referance/lld/concurrency.md)<br>- [LLD Real-World Scenarios](file:///home/abhishek/Desktop/referance/lld/real_world_scenarios.md) |
| **High-Level Design (HLD)** | - [Foundational HLD Deep Dive](file:///home/abhishek/Desktop/referance/system_design/foundational_hld_deep_dive.md)<br>- [AI System Design Deep Dive](file:///home/abhishek/Desktop/referance/system_design/ai_system_design_deep_dive.md)<br>- [Microservices Architecture](file:///home/abhishek/Desktop/referance/architecture/microservices_architecture.md) |
| **Data, Messaging & Observability** | - [PostgreSQL Deep Dive](file:///home/abhishek/Desktop/referance/databases/postgres/postgresql_deep_dive.md)<br>- [Kafka Deep Dive](file:///home/abhishek/Desktop/referance/message_brokers/kafka/kafka_deep_dive.md)<br>- [Prometheus Metrics & Observability](file:///home/abhishek/Desktop/referance/observability/prometheus_metrics_guide.md) |
| **DevOps & CI/CD** | - [GitHub Actions & CI/CD Pipelines](file:///home/abhishek/Desktop/referance/ci_cd/github_actions_guide.md) |
| **AI Engineering & LLMs** | - [AI Overview for Backend SDEs](file:///home/abhishek/Desktop/referance/ai/ai_for_sde.md)<br>- [LLM Fundamentals](file:///home/abhishek/Desktop/referance/llm/llm_fundamentals_deep_dive.md)<br>- [RAG Deep Dive](file:///home/abhishek/Desktop/referance/rag/rag_deep_dive.md)<br>- [Agentic AI Deep Dive](file:///home/abhishek/Desktop/referance/agentic_ai/agentic_ai_deep_dive.md)<br>- [Vector DBs & Embeddings](file:///home/abhishek/Desktop/referance/vector_db/vector_db_deep_dive.md)<br>- [LLMOps & Evals](file:///home/abhishek/Desktop/referance/llmops/llmops_deep_dive.md)<br>- [Prompt Engineering](file:///home/abhishek/Desktop/referance/prompt_engineering/prompt_engineering_deep_dive.md)<br>- [MCP & A2A Protocols](file:///home/abhishek/Desktop/referance/mcp/mcp_a2a_deep_dive.md) |
| **DSA & Projects** | - [DSA Masterlist](file:///home/abhishek/Desktop/referance/dsa/dsa_masterlist.md)<br>- [Project 1: Task Manager](file:///home/abhishek/Desktop/referance/projects/project_1_task_manager.md)<br>- [Project 2: Event Pipeline](file:///home/abhishek/Desktop/referance/projects/project_2_event_pipeline.md)<br>- [Project 3: URL Shortener](file:///home/abhishek/Desktop/referance/projects/project_3_url_shortener.md)<br>- [Project 4: E-Commerce](file:///home/abhishek/Desktop/referance/projects/project_4_java_ecommerce.md) |
| **Meta & Blueprint** | - [Repository Blueprint](file:///home/abhishek/Desktop/referance/repo_blueprint.md) |

---

## 🗺️ Master Weekly Execution Roadmap (All 24 Study Files Mapped)

To ensure maximum retention and zero guesswork, here is how all reference guides map to your **22-Week Study Schedule**:

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                                DAILY ROUTINE (3 Hours)                           │
├──────────────────────────────────────────────────────────────────────────────────┤
│ 1. [45 min] Deep-Dive Reading  ──► Open the assigned Markdown Guide              │
│ 2. [75 min] Hands-On Lab        ──► Type code/SQL/bash, test & execute locally   │
│ 3. [45 min] Daily LLD / DSA     ──► Solve 1 LLD pattern or DSA problem           │
│ 4. [15 min] Active Recall Dump  ──► Blank page summary & flashcards              │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### 🗓️ Phase-by-Phase Roadmap

| Phase & Weeks | Focus Module | Primary Reference File(s) to Study | Hands-on Deliverable / Target |
| :--- | :--- | :--- | :--- |
| **Phase 1: W1–W3** | Linux, Bash & Git | `backend_engineer_study_plan.md` | System CLI scripts & Git pre-commit hooks |
| **Phase 2: W4–W5** | Go Core & Patterns | - [Go Top 100 Q&A](file:///home/abhishek/Desktop/referance/golang/golang_top_100_interview_questions.md)<br>- [Go Design Patterns](file:///home/abhishek/Desktop/referance/golang/go_design_patterns.md) | Task Manager domain & interface layer |
| **Phase 2: W6** | Go Concurrency & LLD | - [LLD Concurrency](file:///home/abhishek/Desktop/referance/lld/concurrency.md)<br>- [Go 1.22/1.23 Features](file:///home/abhishek/Desktop/referance/golang/go_latest_features_and_best_practices.md) | Thread-Safe Worker Pool & Cache with TTL |
| **Phase 2: W7–W8** | HTTP, Modules & Postgres | - [Go Modules & HTTP Hardening](file:///home/abhishek/Desktop/referance/golang/go_modules_and_http_hardening.md)<br>- [PostgreSQL Deep Dive](file:///home/abhishek/Desktop/referance/databases/postgres/postgresql_deep_dive.md) | Gin REST API backed by `pgxpool` & `sqlc` |
| **Phase 2: W9** | Testing & Hardening | - [Advanced Testing Patterns](file:///home/abhishek/Desktop/referance/testing/go_testing_deep_dive.md)<br>- [gRPC & Protobuf](file:///home/abhishek/Desktop/referance/grpc/grpc_deep_dive.md) | Testcontainers integration tests & gRPC endpoints |
| **Phase 3: W10–W13** | Redis, Kafka & Microservices | - [Kafka Deep Dive](file:///home/abhishek/Desktop/referance/message_brokers/kafka/kafka_deep_dive.md)<br>- [Microservices Architecture](file:///home/abhishek/Desktop/referance/architecture/microservices_architecture.md) | Event-Driven Notification Service + Kafka |
| **Phase 3: W14–W16** | Docker, K8s & CI/CD | - [GitHub Actions & CI/CD](file:///home/abhishek/Desktop/referance/ci_cd/github_actions_guide.md) | Multi-stage Docker build & K8s deployment pipeline |
| **Phase 4: W17–W18** | Networking & Foundational HLD | - [Foundational HLD Deep Dive](file:///home/abhishek/Desktop/referance/system_design/foundational_hld_deep_dive.md) | High-Level Design for URL Shortener & Feed System |
| **Phase 4: W19** | Low-Level Design Sprint | - [LLD Real-World Scenarios](file:///home/abhishek/Desktop/referance/lld/real_world_scenarios.md) | 60-min timed code: Rate Limiter & Parking Lot |
| **Phase 4: W20** | AI Overview & Prompt Eng | - [AI Overview for Backend SDEs](file:///home/abhishek/Desktop/referance/ai/ai_for_sde.md)<br>- [Prompt Engineering](file:///home/abhishek/Desktop/referance/prompt_engineering/prompt_engineering_deep_dive.md) | Robust JSON API wrapper with XML injection defense |
| **Phase 5: W21** | Observability & AI Systems | - [Prometheus Metrics](file:///home/abhishek/Desktop/referance/observability/prometheus_metrics_guide.md)<br>- [AI System Design](file:///home/abhishek/Desktop/referance/system_design/ai_system_design_deep_dive.md) | Prometheus HTTP latency middleware & SSE streaming gateway |
| **Phase 5: W22** | Advanced AI & Job Ready | - [LLM Fundamentals](file:///home/abhishek/Desktop/referance/llm/llm_fundamentals_deep_dive.md)<br>- [RAG Deep Dive](file:///home/abhishek/Desktop/referance/rag/rag_deep_dive.md)<br>- [Agentic AI](file:///home/abhishek/Desktop/referance/agentic_ai/agentic_ai_deep_dive.md)<br>- [Vector DBs](file:///home/abhishek/Desktop/referance/vector_db/vector_db_deep_dive.md)<br>- [LLMOps](file:///home/abhishek/Desktop/referance/llmops/llmops_deep_dive.md)<br>- [MCP Protocols](file:///home/abhishek/Desktop/referance/mcp/mcp_a2a_deep_dive.md) | **🎯 FULL JOB READY — Start applying for Go & AI Backend roles** |

---

## Retention Framework (Use Daily)

| Technique             | How                                                        | When                          |
| --------------------- | ---------------------------------------------------------- | ----------------------------- |
| **Active Recall**     | Close notes, write everything you remember on a blank page | End of each study session     |
| **Spaced Repetition** | Review Day 1 → Day 3 → Day 7 → Day 14 → Day 30             | Use Anki or plain flashcards  |
| **Feynman Method**    | Explain the concept as if teaching a 10-year-old           | Before marking a topic "done" |
| **Hands-On Labs**     | Every concept gets a terminal session or code file         | During study                  |
| **Interleaving**      | Mix old topics into new study days                         | 20% of daily time             |

### Daily Routine Template (2.5-3.5 hrs/day)

```
[15 min] Review flashcards (spaced repetition of old topics)
[45 min] Core Topic — read, take notes, highlight internals
[45 min] Hands-on lab / Coding — type commands, write code, break things
[30-45 min] Daily LLD & Machine Coding Practice — OOP patterns, SOLID, custom structures
[15-30 min] Behavioral STAR Story Refinement — 1 STAR story, Amazon LP alignment, follow-up practice
[15 min] Active recall — blank page dump of what you learned & flashcard creation
```

---

## Dependency Graph

```mermaid
graph TD
    A[Phase 1: Foundations<br>Linux, Git, GitHub] --> B[Phase 2: Go<br>Weeks 4-9]
    B --> C[Phase 3: Data and Infra<br>MySQL, Redis, Kafka, Docker, K8s]
    A --> C
    C --> D[Phase 4: Architecture, LLD & HLD<br>APIs, AWS, LLD/HLD, Security]
    B --> D
    D --> E[Phase 5: Mastery & Behavioral<br>Monitoring, Debugging, Machine Coding, STAR Prep]
    E --> F[JOB READY - Week 22 / 17-Week Accelerated]
    F --> G[Phase 6: Java + Spring Boot<br>Weeks 23-28]
    style F fill:#22c55e,color:#fff
```

---

## Phase 1 — Foundations (Weeks 1–3)

> **Goal**: Master the environment you'll live in every day. No shortcuts.

### Week 1: Linux Core (Parts 1–4)

| Day | Topics                                                           | Hands-On Lab                                                      | Daily LLD / Behavioral Integration |
| --- | ---------------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------- |
| 1   | Filesystem, File Types, Directory Structure, Paths               | Navigate `/proc`, `/etc`, `/var`. Draw the FHS tree from memory   | Study SOLID: Single Responsibility |
| 2   | `ls`, `cp`, `mv`, `rm`, `mkdir`, `touch`, `tree`                 | Create a nested project structure, copy/move/delete in bulk       | Study SOLID: Open-Closed & Liskov |
| 3   | `find`, `locate`, `cat`, `less`, `head`, `tail`, `nl`, `tac`     | Find all `.conf` files on system, view logs with head/tail combos | LLD: Parking Lot Entity Modeling   |
| 4   | `grep` deep-dive (regex, `-r`, `-l`, `-c`, `-v`, `-E`)           | Grep through `/var/log` for error patterns                        | LLD: Strategy Pattern              |
| 5   | `awk`, `sed` — pattern matching, field extraction, in-place edit | Parse `/etc/passwd`, transform CSV files                          | Behavioral: Draft STAR Story 1 (Ownership) |
| 6   | `cut`, `sort`, `uniq`, `xargs`, `wc`, pipe chains                | Build a one-liner that finds top 10 largest files                 | Behavioral: Draft STAR Story 2 (Conflict) |
| 7   | **Review day** — blank page recall of all 30+ commands           | Recreate your cheat sheet from memory                             | Review SOLID & Parking Lot diagram |

> [!TIP]
> **Internal to understand**: How the VFS (Virtual Filesystem) layer works. Why "everything is a file" in Linux. How inodes map to data blocks.

### Week 2: Linux Power User (Parts 5–9)

| Day | Topics                                                        | Hands-On Lab                                               | CS Fundamentals / Behavioral Focus |
| --- | ------------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------- |
| 1   | `chmod` (numeric + symbolic), `chown`, `chgrp`, `umask`       | Create users, set permissions, test access denial          | OS: Process vs Thread, Scheduling  |
| 2   | ACLs (`setfacl`, `getfacl`), SUID/SGID/Sticky bit             | Set up a shared directory with ACL-based access            | OS: Memory Paging & Virtual Memory |
| 3   | `useradd`, `passwd`, `sudo`, `groups`, `/etc/sudoers`         | Create a non-root user, grant specific sudo privileges     | Network: TCP 3-way handshake & UDP |
| 4   | `ps`, `top`, `htop`, `jobs`, `kill`, `pkill`, `nohup`, `nice` | Run background processes, monitor, reprioritize, kill      | Network: HTTP vs HTTPS, DNS flow   |
| 5   | `ip`, `ping`, `curl`, `wget`, `traceroute`, `dig`, `nslookup` | Trace DNS resolution, download files, inspect HTTP headers | DB: ACID properties & B+Tree index |
| 6   | `ssh`, `scp`, `df`, `du`, `mount`, `lsblk`, `fdisk`           | SSH to localhost, measure disk usage of home directory     | Behavioral: STAR Story 3 (Failure/Learning) |
| 7   | **Review** + Permissions + Process mental model quiz          | Draw the process lifecycle diagram from memory             | Review OS & Networking concepts    |

> [!IMPORTANT]
> **Internals**: Understand the Linux process model — `fork()`, `exec()`, zombie/orphan processes, signal handling (SIGTERM vs SIGKILL). Know what `/proc/[pid]/` contains.

### Week 3: Bash Scripting + Git (Parts 10, 11–12)

| Day | Topics                                                             | Hands-On Lab                                           | Daily LLD & Machine Coding Prep |
| --- | ------------------------------------------------------------------ | ------------------------------------------------------ | ------------------------------- |
| 1   | Variables, Quoting, Arithmetic, Exit codes                         | Write a script that validates input arguments          | LLD: Observer Pattern           |
| 2   | Conditionals (`if`, `case`), Loops (`for`, `while`, `until`)       | Script: batch rename files, process CSV line-by-line   | LLD: Decorator Pattern (Pizza Pricing) |
| 3   | Functions, Arrays, String manipulation                             | Script: a simple CLI tool with subcommands             | LLD: Factory & Abstract Factory |
| 4   | Redirection (`>`, `>>`, `2>&1`, `<`), Pipes, Here docs             | Build a log analyzer pipeline with pipes               | Behavioral: STAR Story 4 (Ambiguity) |
| 5   | Git: `init`, `add`, `commit`, `log`, `diff`, `branch`, `merge`     | Initialize repo, create branches, merge with conflicts | Behavioral: STAR Story 5 (Teamwork) |
| 6   | Git: `rebase`, `cherry-pick`, `reflog`, `reset`, `revert`, `stash` | Practice rebase -i, recover "lost" commits via reflog  | Behavioral: STAR Story 6 (Leadership) |
| 7   | Git: Tags, Hooks, Git Flow vs Trunk-Based Development              | Set up a pre-commit hook, practice both workflows      | Mock 15-min Behavioral Delivery |

> [!TIP]
> **Git internals**: Understand the object model — blobs, trees, commits, refs. Run `git cat-file -p HEAD` and trace the DAG manually.

---

## Phase 2 — Go Deep Dive (Weeks 4–9)

> **Goal**: Deep fluency in Go — your PRIMARY language. You will build a **complete REST API project (Task Manager)** incrementally across all 6 weeks. Every concept learned gets applied to the project the same day.

### 🔨 Running Project: Task Manager API

> You'll build this across Weeks 4–9. By Week 9, you'll have a production-grade Go microservice with clean architecture, GORM/sqlc, JWT auth, middleware, tests, and Docker.

```
task-manager/
├── cmd/
│   └── server/
│       └── main.go              # Entry point
├── internal/
│   ├── config/
│   │   └── config.go            # Env/YAML config loading
│   ├── domain/
│   │   ├── task.go              # Domain models (structs)
│   │   ├── user.go
│   │   └── errors.go            # Domain-specific errors
│   ├── handler/
│   │   ├── task_handler.go      # HTTP handlers
│   │   ├── user_handler.go
│   │   └── middleware.go        # Auth, logging, recovery
│   ├── repository/
│   │   ├── task_repo.go         # Interface
│   │   ├── task_postgres.go     # sqlc/pgx implementation
│   │   └── mock_task_repo.go    # Mock for testing
│   ├── service/
│   │   ├── task_service.go      # Business logic
│   │   └── task_service_test.go # Unit tests
│   └── router/
│       └── router.go            # Route definitions
├── pkg/
│   └── response/
│       └── response.go          # Standard API response
├── migrations/
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── go.mod
└── go.sum
```

### Week 4: Go Fundamentals — Language Core

| Day | Topics                                                                             | Build in Project                                                                       |
| --- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 1   | Syntax, Variables, Types, Constants, Iota, Zero values                             | Set up `go mod init`, create `cmd/server/main.go`, define config constants             |
| 2   | Arrays, Slices — internals (len, cap, backing array, append growth)                | Build `pkg/response/` with slice-based error collection                                |
| 3   | Maps — internals (hash table, buckets, load factor), Structs, Tags                 | Create `internal/domain/task.go` and `user.go` with JSON struct tags                   |
| 4   | Pointers, Value vs Reference semantics, Method receivers (value vs pointer)        | Add methods to domain structs, understand when to use `*Task` vs `Task`                |
| 5   | Strings, Runes, `strings` package, `fmt`, String builders                          | Build input validation helpers, string sanitization utilities                          |
| 6   | Control flow: `if`, `switch`, `for`, `range`, `defer` stack order                  | Write a config loader that reads from env vars with defaults using `defer` for cleanup |
| 7   | **Mini Project**: Run a basic HTTP server (`net/http`) that returns JSON task list | `go run cmd/server/main.go` serves tasks on `:8080`                                    |

> [!TIP]
> **Internals**: Slice header (pointer + len + cap), when `append()` copies vs grows in-place, map evacuation during resize, string immutability and `[]byte` conversion cost.

### Week 5: Go Intermediate — Interfaces, Errors & Packages

| Day | Topics                                                                                    | Build in Project / DSA Addition                                                        |
| --- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 1   | Interfaces — implicit satisfaction, empty interface, type assertions, type switches       | Define `TaskRepository` interface in `internal/repository/task_repo.go`                |
| 2   | Embedding (struct + interface), Composition over inheritance                              | Embed `BaseModel` (ID, CreatedAt, UpdatedAt) into Task and User structs                |
| 3   | Error handling — `error` interface, custom errors, `errors.New`, `fmt.Errorf` with `%w`   | Create `internal/domain/errors.go` — `ErrNotFound`, `ErrValidation`, `ErrUnauthorized` |
| 4   | `errors.Is()`, `errors.As()`, error wrapping chains, sentinel vs behavioral errors        | Wire error types through service → handler, return proper HTTP status codes            |
| 5   | Packages — visibility rules, `internal/` convention, `cmd/` convention, `pkg/` convention | Refactor project into proper package layout, fix circular import issues                |
| 6   | Generics — type parameters, constraints, `comparable`, generic utility functions          | Build generic `Paginate[T]()`, `Map[T,U]()`, `Filter[T]()` utility functions           |
| 7   | **Mini Project**: In-memory CRUD API — Create, Read, Update, Delete tasks via HTTP        | All 4 endpoints working with proper error responses; Practice **Binary Search on Answer** |

> [!IMPORTANT]
> **Key pattern**: Repository interface in `domain/` or `repository/`, implementation in separate file. This is the foundation of testable Go code.

### Week 6: Concurrency — Goroutines, Channels & Sync

| Day | Topics                                                                                        | Build in Project                                                                    |
| --- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 1   | Goroutines — lightweight threads, GMP scheduler model (G=goroutine, M=OS thread, P=processor) | Add background task: periodic cleanup of expired tasks using goroutine              |
| 2   | Channels — unbuffered vs buffered, directional channels, closing, `range` over channel        | Build a notification channel — when task is created, send to a buffered channel     |
| 3   | `select` — multiplexing, timeouts with `time.After`, non-blocking with `default`              | Add graceful shutdown: `select` on OS signal channel + context cancellation         |
| 4   | Fan-out/Fan-in pattern, Worker pools, Pipeline pattern                                        | Build a worker pool that processes task notifications concurrently                  |
| 5   | `sync.WaitGroup`, `sync.Mutex`, `sync.RWMutex`, race detector (`go run -race`)                | Protect in-memory task store with RWMutex, run with `-race` flag                    |
| 6   | `sync.Once`, `sync.Pool`, `sync.Map`, Atomic operations (`sync/atomic`)                       | Use `sync.Once` for DB connection init, benchmark atomic vs mutex                   |
| 7   | Context — `context.Background()`, `WithCancel`, `WithTimeout`, `WithValue`, propagation       | Wire context through handler → service → repository, add request timeout middleware |

> [!IMPORTANT]
> **GMP Internals**: Go runtime creates M OS threads, each M needs a P (processor) to run G (goroutines). P has a local run queue. Work stealing happens when a P's queue is empty. Set `GOMAXPROCS` to control P count. Visualize with `GODEBUG=schedtrace=1000`.

### Week 7: HTTP Framework, Middleware & Project Structure

| Day | Topics                                                                        | Build in Project                                                  |
| --- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| 1   | `net/http` deep dive — `Handler`, `HandlerFunc`, `ServeMux`, Go 1.22+ routing | Understand what Gin/Echo abstract away                            |
| 2   | Gin framework — Router, Groups, Params, Query, JSON binding                   | Migrate from `net/http` to Gin, set up route groups               |
| 3   | Middleware — logging, recovery, CORS, request ID, rate limiting               | Build custom middleware: `LoggerMiddleware`, `RecoveryMiddleware` |
| 4   | Request/Response patterns — DTOs, mappers                                     | Create `CreateTaskRequest`, `TaskResponse` DTOs                   |
| 5   | Configuration — Viper (YAML + env), 12-factor app                             | Build `internal/config/config.go` with Viper                      |
| 6   | Logging & Tracing — `slog`, OpenTelemetry basics                              | Replace `fmt` with `slog`, setup structured logging               |
| 7   | **Mini Project**: Full API with Gin + middleware                              | Clean, production-style HTTP layer                                |

> [!TIP]
> **2026 Architecture Standard**: The industry expects **Hexagonal Architecture (Ports & Adapters)** or Clean Architecture. Handlers (Ports) parse HTTP. Services contain pure business logic (Domain). Repositories (Adapters) handle DBs. Never leak `pgx` or `net/http` into the Service layer.

### Week 8: PostgreSQL, sqlc & Repository Pattern

> **2026 Trend**: While ORMs like GORM are popular, `sqlc` and `pgx` are the industry standard for high-performance Go services.

| Day | Topics                                                   | Build in Project                                                 |
| --- | -------------------------------------------------------- | ---------------------------------------------------------------- |
| 1   | PostgreSQL setup — Docker, `pgx` driver, connection pool | Connect to Postgres, configure `pgxpool`                         |
| 2   | Schema design & Migrations — `golang-migrate`            | Write raw SQL migrations for Users and Tasks                     |
| 3   | `sqlc` — type-safe Go code from SQL                      | Write SQL queries in `queries.sql`, generate Go code with `sqlc` |
| 4   | Implementing the Repository — wrapping `sqlc`            | Implement `TaskPostgresRepository` using generated code          |
| 5   | Database Transactions in `sqlc`                          | Implement a transaction using `pgx` and `sqlc` `Queries.WithTx`  |
| 6   | Advanced Postgres — JSONB, UUIDs, Indexes                | Update schema to use UUIDv7 and JSONB for metadata               |
| 7   | **Mini Project**: High-performance CRUD API              | API now backed by Postgres + sqlc (zero reflection, pure speed)  |

> [!IMPORTANT]
> **sqlc vs GORM**: `sqlc` generates type-safe Go code from raw SQL. It is significantly faster and safer than reflection-based ORMs like GORM.

### Week 9: Testing, Profiling & Production Readiness

| Day | Topics                                               | Build in Project                                                  |
| --- | ---------------------------------------------------- | ----------------------------------------------------------------- |
| 1   | Unit testing — `testing` package, table-driven tests | Write unit tests for `TaskService`                                |
| 2   | Mocking — interfaces for testability, `uber-go/mock` | Create `MockTaskRepository`, inject into service tests            |
| 3   | Integration testing — Testcontainers-Go for Postgres | Write integration tests for `TaskPostgresRepository` with real DB |
| 4   | HTTP testing — `httptest.NewServer`                  | Write API tests asserting HTTP responses                          |
| 5   | Test coverage (`go test -cover`), Benchmarking       | Get 80%+ coverage, benchmark DB queries                           |
| 6   | Profiling — `pprof` (CPU, memory), escape analysis   | Profile the running service, find allocations                     |
| 7   | **Capstone**: Dockerize, Makefile, graceful shutdown | Complete production-ready Task Manager API                        |

> [!IMPORTANT]
> **Testing philosophy**: If your service layer imports `*gorm.DB` directly, it's untestable. Always depend on interfaces. Test behavior, not implementation.

> [!CAUTION]
> **Go internals to master by end of Phase 2**:
>
> - GMP scheduler — draw it from memory
> - Slice growth algorithm (double until 256, then +25%)
> - Map bucket structure and evacuation
> - Channel internal structure (ring buffer + goroutine queues)
> - Garbage collector: tri-color mark & sweep, write barriers, STW pauses
> - Stack growth: contiguous stacks, 2x growth, stack copying
> - Escape analysis: what goes to heap vs stack
> - Interface internal: (type, value) pair, nil interface vs nil pointer in interface

✅ **Phase 2 Checkpoint**: Your Task Manager API is complete with: Gin routes, Postgres + sqlc, structured logging, 80%+ test coverage, Docker, and Makefile. Push to GitHub — this is your **portfolio project**.

---

## Phase 3 — Data & Infrastructure (Weeks 10–16)

### Weeks 10–11: PostgreSQL Deep Dive & Redis Integration

> **Project Goal**: Optimize your Task API database layer and introduce Redis for caching, rate limiting, and real-time pub/sub.

| Day | Topics                                                | Build in Project                                                           |
| --- | ----------------------------------------------------- | -------------------------------------------------------------------------- |
| 1   | SQL fundamentals, Joins, Query Analysis (`EXPLAIN`)   | Analyze Postgres generated queries with `EXPLAIN`, optimize slow queries   |
| 2   | Indexes — B+Tree internals, composite, covering       | Add strategic composite indexes to Postgres schema for Task/User lookups   |
| 3   | Transactions, Locks (row/table/gap), Isolation levels | Demonstrate dirty read/phantom read, fix concurrency bugs with row locking |
| 4   | Redis: String, Hash, List, Set, TTL                   | Integrate `go-redis`, add caching to `GET /tasks` to bypass Postgres       |
| 5   | Redis: Pub/Sub, Streams                               | Add Pub/Sub: publish a message when a task is completed                    |
| 6   | Redis: Persistence (RDB/AOF), Lua scripting           | Build a rate-limiter middleware in Gin using a Redis Lua script            |
| 7   | **Mini Project**: Cache invalidation + Rate Limiter   | API is now protected by rate limits and reads are 10x faster via Redis     |

> [!IMPORTANT]
> **Postgres internals**: Page structure, shared buffers, WAL (Write-Ahead Logging), MVCC implementation, Vacuum process.
> **Redis internals**: Event loop (single-threaded), SDS strings, skip lists for sorted sets, ziplist optimization.

### Weeks 12–13: Kafka & Event-Driven Architecture

> **Project Goal**: Break the monolith! Create a new **Notification Service** and connect it to the Task API using Kafka.

| Day | Topics                                            | Build in Project                                                       |
| --- | ------------------------------------------------- | ---------------------------------------------------------------------- |
| 1   | Broker architecture, Topics, Partitions           | Set up a local Kafka cluster using Docker Compose                      |
| 2   | Producer internals — batching, acks, retries      | Add Kafka Producer to Task API: send `TaskCreated` event               |
| 3   | Consumer internals — offsets, groups, rebalancing | Create new Go project: `notification-service`. Add Kafka Consumer      |
| 4   | Event processing, Idempotency                     | Make Notification Consumer idempotent (handle duplicate events safely) |
| 5   | Replication, ISR, Leader election                 | Kill a Kafka broker, observe failover and partition rebalancing        |
| 6   | Schema validation, Dead Letter Queues (DLQ)       | Implement a DLQ for events the Notification Service fails to process   |
| 7   | **Mini Project**: Two communicating microservices | Task API (Producer) → Kafka → Notification Service (Consumer)          |

> [!TIP]
> **Kafka internals**: Log segment structure, zero-copy transfer (`sendfile`), consumer group coordinator, partition assignment strategies, ISR shrink/expand.

### Weeks 14–15: Docker & Kubernetes

> **Project Goal**: Containerize your distributed system and deploy it to a local Kubernetes cluster (Minikube/Kind).

| Day | Topics                                      | Build in Project                                                           |
| --- | ------------------------------------------- | -------------------------------------------------------------------------- |
| 1   | Images, Layers, Union FS, Containers vs VMs | Write optimized multi-stage Dockerfiles for Task and Notification services |
| 2   | Docker Compose, Networks, Volumes           | Create `docker-compose.yml` (Postgres, Redis, Kafka, Task API, Notifier)   |
| 3   | K8s: Pods, ReplicaSet, Deployment, Rollouts | Write Deployment manifests for both Go services with rolling updates       |
| 4   | K8s: Service (ClusterIP, NodePort), Ingress | Expose the Task API using an Ingress controller                            |
| 5   | K8s: StatefulSet, PVC, ConfigMap, Secret    | Deploy Postgres and Redis to K8s using StatefulSets and Secrets            |
| 6   | K8s debugging — logs, exec, events, probes  | Add Liveness and Readiness probes to the Go services                       |
| 7   | **Phase 3 Grand Review**: Full Stack on K8s | Your entire microservices architecture is running on local Kubernetes      |

> [!IMPORTANT]
> **Docker internals**: Namespaces (pid, net, mnt, uts, ipc, user), cgroups, Union FS (OverlayFS), container runtime (containerd → runc).
> **K8s internals**: Control plane (API server, etcd, scheduler, controller manager), kubelet, kube-proxy, CNI, CSI, CRI.

---

### Week 16: GitHub Actions & CI/CD

| Day | Topics                                          | Hands-On Lab                                    |
| --- | ----------------------------------------------- | ----------------------------------------------- |
| 1   | PRs, Reviews, Branch Protection, CODEOWNERS     | Set up a repo with branch protection rules      |
| 2   | Releases, Secrets                               | Create a tagged release with changelog          |
| 3   | Actions: Workflow syntax, triggers, Jobs, Steps | Write a CI workflow that runs Go tests on push  |
| 4   | Actions: Matrix builds, Caching, Artifacts      | Add matrix testing for Go 1.21/1.22             |
| 5   | Actions: Docker Build + Push to registry        | Build and push your Go Docker images in CI      |
| 6   | Actions: AWS Deploy, Self-Hosted Runners        | Deploy to EC2/ECS from GitHub Actions           |
| 7   | **Phase 3 Grand Review** — K8s & CI/CD Pipeline | Full automated deployment pipeline working        |

---

## Phase 4 — Architecture, LLD & System Design (Weeks 17–20)

### Week 17: Networking, APIs & Advanced Protocols

| Day | Topics                                              | Lab                                                       |
| --- | --------------------------------------------------- | --------------------------------------------------------- |
| 1   | OSI model, TCP/IP, TCP handshake, UDP               | Capture packets with `tcpdump` or Wireshark               |
| 2   | DNS resolution, HTTP/1.1 vs HTTP/2 vs HTTP/3        | Trace a DNS lookup with `dig +trace`                      |
| 3   | TLS handshake, Certificates, HTTPS                  | Generate self-signed cert, inspect TLS with `openssl`     |
| 4   | WebSocket, Load Balancers (L4 vs L7), Reverse Proxy | Set up Nginx as reverse proxy                             |
| 5   | REST: Methods, Headers, Status Codes, Idempotency   | Build a REST API following best practices                 |
| 6   | REST & GraphQL: Pagination, Filtering, DataLoader   | Implement cursor pagination & GraphQL DataLoader pattern  |
| 7   | gRPC & Protobuf: Proto syntax, Streaming            | Convert Task API to expose a gRPC endpoint alongside REST |

### Week 18: AWS & Infrastructure as Code (Terraform)

| Day | Topics                                           | Lab                                           |
| --- | ------------------------------------------------ | --------------------------------------------- |
| 1   | AWS Core: IAM, VPC, EC2, S3                      | Set up secure VPC with private/public subnets |
| 2   | Infrastructure as Code (IaC) — Terraform         | Write Terraform to provision VPC, EC2, RDS    |
| 3   | RDS (Postgres), ElastiCache (Redis), MSK (Kafka) | Provision managed DBs via Terraform           |
| 4   | ECS / EKS (Elastic Kubernetes Service)           | Deploy the K8s cluster created in W16 to EKS  |
| 5   | Serverless: Lambda, API Gateway, DynamoDB        | Build a serverless webhook receiver           |
| 6   | SQS, SNS, CloudWatch, Secrets Manager, Route53   | Set up secure secrets management              |
| 7   | **AWS Review** — CI/CD via GitHub Actions        | Build a GHA pipeline that applies Terraform   |

### Week 19: Low-Level Design (LLD) & Machine Coding Sprint

> **Critical Focus**: Modern SDE-1 interviews heavily test LLD and Timed Machine Coding.

#### 15+ Specific LLD Problems Masterlist
- **Parking Lot**: Multi-level spots, multi-threading spot allocation, concurrency locks.
- **LRU Cache**: HashMap + Doubly LinkedList with `RWMutex`.
- **Unix "find" Command**: Specification/Filter pattern, Composite filter chaining.
- **Splitwise / Expense Sharing App**: Strategy, Observer, debt simplification graph algorithm.
- **Digital Wallet System**: State, Command, atomic transfer, pessimistic locking.
- **Elevator System**: State, Strategy, LOOK elevator dispatch algorithm.
- **Rate Limiter**: Token Bucket, Leaky Bucket, Sliding Window Log with Redis.
- **Pizza Pricing System**: Decorator pattern for toppings/crusts.
- **Chess Game**: Command pattern, move validation, Check/Checkmate detection.
- **Movie Ticket Booking System**: Optimistic/Pessimistic locking, temporary seat reservation timeouts.
- **Text Editor with Undo/Redo**: Command pattern with dual stacks.
- **Snake and Ladder Game**: Matrix board representation, queue-based game loop.
- **ATM System**: State pattern, Chain of Responsibility bill dispenser.
- **Library Management System**: Strategy, Observer, reservation queue.
- **Car Rental System**: Factory, Strategy, date collision checks.

#### Timed Machine Coding Sessions (60–90 min)
1. **Calculator with Expression Evaluation** (90 mins) — Custom stack, no built-in `eval()`.
2. **Parking Lot Full Implementation** (90 mins) — Modularized OOP code with thread-safety.
3. **Discount Engine & Seat Booking** (60 mins) — Stackable promos, priority rules.
4. **Calendar System** (60 mins) — Recurring meetings, time overlap detection.
5. **LRU Cache Implementation** (60 mins) — Generics-based doubly linked list + map.
6. **Code Archaeology Practice** — Refactoring poorly written legacy code under time pressure.

### Week 20: High-Level Design (HLD) & Backend Architecture

| Day | Topics                                                               | Lab / HLD Focus                                 |
| --- | -------------------------------------------------------------------- | ----------------------------------------------- |
| 1   | CAP, PACELC, Consistency models & Requirements Clarification         | Classify real systems (Cassandra, MySQL, Redis) |
| 2   | Sharding, Partitioning, Consistent Hashing                           | Implement consistent hashing in Go              |
| 3   | **HLD Problem 1**: URL Shortener (Base62, capacity estimation)       | Write full HLD doc with storage/QPS math        |
| 4   | **HLD Problem 2**: Design a Document Processing System (Async, S3)   | Event-driven worker pipeline design             |
| 5   | **HLD Problem 3**: Design Twitter Feed (Fan-out write vs read)       | Design hybrid feed push/pull caching            |
| 6   | **HLD Problem 4**: Design WhatsApp / Chat System (WebSockets)        | Design presence service & message ACKs          |
| 7   | Security: CSRF, CORS, SQL Injection, XSS, Secrets Management        | Exploit and patch each vulnerability            |

---

## Phase 5 — Mastery & Job Readiness (Weeks 21–22)

### Week 21: Observability, Performance + Debugging

> **2026 Trend**: OpenTelemetry is the absolute standard for observability.

| Day | Topics                                       | Lab                                                       |
| --- | -------------------------------------------- | --------------------------------------------------------- |
| 1   | Observability pillars: Logs, Metrics, Traces | Understand the difference and when to use each            |
| 2   | OpenTelemetry (OTel) — Tracing               | Instrument Go microservices with OTel tracing             |
| 3   | Prometheus + Grafana — Metrics               | Export metrics, build a Grafana dashboard for Go services |
| 4   | ELK / Grafana Loki — Log Aggregation         | Aggregate `slog` output across all microservices          |
| 5   | Load Testing — `k6` or `wrk`                 | Load test the Task API, find bottlenecks                  |
| 6   | Debugging: Linux (`strace`), Go (`dlv`), K8s | Debug a production-like incident using OTel traces        |
| 7   | **Review** — simulate an on-call incident    | Use Grafana to identify the root cause                    |

### Week 22: Interview Prep, Behavioral STAR Stories & Apply

| Day | Focus Area                                                      | Lab / Deliverable                      |
| --- | --------------------------------------------------------------- | -------------------------------------- |
| 1   | Go interview questions — explain internals (GMP, channels, GC)  | Timed verbal explanations (2 min each) |
| 2   | LLD & Timed Machine Coding Mock Round                           | 60-min timed code delivery             |
| 3   | System Design mock interviews (HLD)                             | Practice 2 designs (45 min each)       |
| 4   | **Behavioral STAR Stories Prep** (5-6 stories)                  | Align with Amazon Leadership Principles|
| 5   | Behavioral Practice: Follow-up questions                        | Master: "What would you do differently?"|
| 6   | Resume Tuning: Quantify metrics & project defense               | Highlight metrics ("Reduced latency by 40%")|
| 7   | Finalize resume, portfolio, cheat sheets                        | **🎯 YOU ARE NOW JOB-READY — APPLY NOW**|

> [!IMPORTANT]
> **🎯 MILESTONE: By Week 22 you can start applying for Go backend roles.** You have: Linux mastery, Go fluency with a portfolio project, MySQL/Redis/Kafka, Docker/K8s, AWS, System Design, LLD/Machine Coding, STAR Stories, and interview prep. Start applying NOW while continuing to Phase 6 if desired.

---

## Phase 6 — Java + Spring Boot (Weeks 23–28)

> **Goal**: Add Java to your arsenal. Expands your job market 5x. Learn at your own pace since you're already job-ready.

### Week 23: Java Core — OOP & Language Fundamentals

| Day | Topics                                                             | Hands-On Lab                                    |
| --- | ------------------------------------------------------------------ | ----------------------------------------------- |
| 1   | Classes, Objects, Constructors, `this`, Access Modifiers           | Build a domain model (User, Order, Product)     |
| 2   | Inheritance, `super`, Method Overriding, `final`, Abstract classes | Extend the domain model with specialization     |
| 3   | Interfaces, Default methods, Functional interfaces, Lambdas        | Refactor with Strategy pattern using interfaces |
| 4   | Polymorphism (compile-time vs runtime), Type casting, `instanceof` | Write a polymorphic payment processing system   |
| 5   | Enums (with fields/methods), Records, Sealed classes               | Model order states with rich enums              |
| 6   | Generics — type params, bounds, wildcards, type erasure            | Build a generic Repository and Pair             |
| 7   | **Review** — draw class diagrams from memory, explain SOLID        | Refactor code to follow SOLID                   |

> [!TIP]
> **Internals**: vtable dispatch, type erasure at bytecode level, why generics are compile-time only.

### Week 24: Java Core — Collections, Streams & Concurrency

| Day | Topics                                                               | Hands-On Lab                                |
| --- | -------------------------------------------------------------------- | ------------------------------------------- |
| 1   | ArrayList, LinkedList internals (dynamic array vs doubly-linked)     | Implement custom ArrayList, benchmark both  |
| 2   | HashMap internals (bucket → linked list → red-black tree at Java 8+) | Implement custom HashMap, test collisions   |
| 3   | TreeMap, ConcurrentHashMap, LinkedHashMap                            | LRU cache with LinkedHashMap                |
| 4   | Queue, PriorityQueue, Comparable vs Comparator                       | Build a task scheduler                      |
| 5   | Streams — `map`, `filter`, `reduce`, `flatMap`                       | Transform large dataset, benchmark vs loops |
| 6   | Optional, Method references, Parallel streams                        | Refactor null-heavy code to Optional        |
| 7   | **Review** — whiteboard Big-O and internals                          |                                             |

### Week 25: Java Concurrency + Virtual Threads (Java 21)

> **2026 Trend**: Project Loom (Virtual Threads) revolutionized Java concurrency.

| Day | Topics                                                                      | Hands-On Lab                                                |
| --- | --------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1   | Thread, Runnable, lifecycle, `synchronized`, `volatile`                     | Demonstrate visibility bugs, fix them                       |
| 2   | ReentrantLock, ReadWriteLock, Deadlock detection                            | Create and resolve deadlock                                 |
| 3   | ExecutorService, CompletableFuture                                          | Build parallel HTTP fetcher                                 |
| 4   | **Java 21 Virtual Threads** (`Executors.newVirtualThreadPerTaskExecutor()`) | Benchmark Platform threads vs Virtual threads for I/O       |
| 5   | Structured Concurrency (Java 21 Preview)                                    | Implement scatter-gather pattern with `StructuredTaskScope` |
| 6   | JVM Architecture & JIT (C1/C2)                                              | Inspect with `javap -c`                                     |
| 7   | GC — G1, ZGC (Generational ZGC in Java 21)                                  | Tune GC flags, observe with VisualVM                        |

> [!IMPORTANT]
> **JVM internals**: Virtual threads vs OS threads (continuation stealing), JIT tiered compilation, Generational ZGC.

### Week 26: Spring Framework — Core & Web

| Day | Topics                                                                 | Hands-On Lab                   |
| --- | ---------------------------------------------------------------------- | ------------------------------ |
| 1   | IoC Container, ApplicationContext, Bean lifecycle                      | Manual wiring → auto-config    |
| 2   | DI — Constructor/Setter/Field, `@Qualifier`, `@Primary`, Circular deps | Multiple implementations       |
| 3   | AOP — `@Aspect`, Pointcuts, JDK vs CGLIB proxy                         | Build logging + timing aspects |
| 4   | Bean Scopes, `@Configuration`, Profiles                                | Configure dev/staging/prod     |
| 5   | Spring MVC — `@RestController`, request/response DTOs                  | Full CRUD REST API             |
| 6   | Validation, `@ControllerAdvice`, ProblemDetail (RFC 7807)              | Global error handler           |
| 7   | **Review** — draw DispatcherServlet request lifecycle                  |                                |

### Week 27: Spring Boot — Data, Security & Advanced

| Day | Topics                                                      | Hands-On Lab                                             |
| --- | ----------------------------------------------------------- | -------------------------------------------------------- |
| 1   | JPA + Hibernate — Entity lifecycle, annotations             | Map a 5-table schema                                     |
| 2   | Relationships, LAZY vs EAGER, Cascade, Orphan removal       | Model User→Orders→Items                                  |
| 3   | N+1 detection, `JOIN FETCH`, `@EntityGraph`, Specifications | Fix N+1 with EntityGraph                                 |
| 4   | `@Transactional` — Propagation, Isolation, Rollback         | Test nested transaction rollbacks                        |
| 5   | Spring Security 6 — SecurityFilterChain, OAuth2, JWT        | Implement JWT + OAuth2 Resource Server                   |
| 6   | GraalVM Native Image for Spring Boot                        | Compile Spring app to Native Image, compare startup time |
| 7   | **Bonus Trend**: Spring AI / LangChain4j                    | Add a basic LLM RAG endpoint to the service              |

> [!IMPORTANT]
> **Hibernate internals**: First/second-level cache, dirty checking, N+1 problem. **Security**: Filter chain order, SecurityContext propagation. **GraalVM**: AOT (Ahead-of-Time) compilation limits (reflection).

### Week 28: Java/Spring Capstone + Final Review

| Day | Topics                                                 | Hands-On Lab                     |
| --- | ------------------------------------------------------ | -------------------------------- |
| 1   | **Capstone**: Design complete REST API (E-Commerce)    | Domain model + API spec + schema |
| 2   | Implement domain layer — entities, repos, services     | Clean Architecture               |
| 3   | Implement web layer — controllers, DTOs, validation    | Full CRUD + pagination           |
| 4   | Add security, caching, async operations                | Production-grade middleware      |
| 5   | Add tests — JUnit + Mockito + Testcontainers + MockMvc | 80%+ coverage                    |
| 6   | Dockerize, performance tuning (connection pool, GC)    | Monitor with Actuator            |
| 7   | **FINAL REVIEW** — full handbook blank-page recall     | **🏆 HANDBOOK COMPLETE**         |

> [!CAUTION]
> **Java 2026 interview traps to master**:
>
> - Virtual Threads (Loom) vs Reactive Programming (WebFlux)
> - GraalVM AOT limitations
> - HashMap vs ConcurrentHashMap internals
> - N+1 problem — detect + fixes (`JOIN FETCH`, `@EntityGraph`)
> - Generational ZGC internals

---

## Spaced Repetition Schedule

After completing each phase, follow this review cadence:

```
Phase completed → Review at:
  +3 days  (quick recall)
  +7 days  (flashcard session)
  +14 days (hands-on lab redo)
  +30 days (teach it to someone / write a blog post)
```

```mermaid
gantt
    title 28-Week Study Timeline (Job-Ready by Week 22)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d

    section Phase 1: Foundations
    Linux Core              :a1, 2026-07-15, 7d
    Linux Power User        :a2, after a1, 7d
    Bash + Git              :a3, after a2, 7d

    section Phase 2: Go Deep Dive
    Go Fundamentals         :b1, after a3, 7d
    Interfaces + Errors     :b2, after b1, 7d
    Concurrency             :b3, after b2, 7d
    HTTP + Middleware        :b4, after b3, 7d
    Postgres + sqlc         :b5, after b4, 7d
    Testing + Production    :b6, after b5, 7d

    section Phase 3: Data and Infra
    MySQL + Redis           :c1, after b6, 14d
    Kafka                   :c2, after c1, 14d
    Docker + K8s            :c3, after c2, 14d
    GitHub + CI/CD          :c4, after c3, 7d

    section Phase 4: Architecture & Design
    Networking + APIs       :d1, after c4, 7d
    AWS + Terraform         :d2, after d1, 7d
    LLD & Machine Coding    :d3, after d2, 7d
    HLD + Architecture      :d4, after d3, 7d

    section Phase 5: Job Ready
    Monitoring + Debug      :e1, after d4, 7d
    Behavioral & STAR Prep  :milestone, e2, after e1, 7d

    section Phase 6: Java + Spring Boot
    Java OOP                :f1, after e2, 7d
    Collections + Streams   :f2, after f1, 7d
    Concurrency + JVM       :f3, after f2, 7d
    Spring Core + Web       :f4, after f3, 7d
    Spring Boot Advanced    :f5, after f4, 7d
    Java Capstone           :f6, after f5, 7d
```

---

## Milestone Checkpoints

| Phase | Weeks | Checkpoint                                               | Pass Criteria                       |
| ----- | ----- | -------------------------------------------------------- | ----------------------------------- |
| **1** | 1–3   | Bash script: System automation and Git workflows         | Runs without errors                 |
| **2** | 4–9   | **Task Manager API** on GitHub (Gin + pgx/sqlc + Docker) | 80%+ coverage, zero race conditions |
| **3** | 10–16 | Deploy full stack (Go + Postgres + Redis + Kafka) on K8s | CI/CD pipeline pushes to K8s        |
| **4** | 17–20 | Design URL shortener + 15 LLD systems + Machine coding   | Complete design + prototype + code  |
| **5** | 21–22 | **🎯 Pass mock interview — START APPLYING FOR JOBS**     | System design + Go coding + STAR    |
| **6** | 23–28 | Build same service in Java/Spring Boot                   | Clean architecture, tests pass      |

---

## Key Rules

> [!CAUTION]
>
> 1. **No passive reading**. If your hands aren't on a keyboard, you're not learning.
> 2. **No skipping internals**. "How does it work under the hood?" is the most important question.
> 3. **No moving forward without recall**. If you can't explain it from memory, you don't know it.
> 4. **Build projects, not just examples**. Each phase ends with a real deliverable.
> 5. **Review is non-negotiable**. 20% of each day is reviewing old material.
