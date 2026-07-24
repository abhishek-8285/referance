# PostgreSQL Deep Dive — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go + PostgreSQL + pgx/sqlc + Docker  
> **Goal**: Production-grade PostgreSQL proficiency for technical interviews

---

## How to Use This Guide

```
Read the concept → Understand the internals diagram → Run the Lab SQL hands-on
→ Answer the interview question aloud (Feynman Method) → Check yourself with the checklist
```

**Priority Order for Interviews**:
1. B-Tree Indexing & EXPLAIN ANALYZE (most tested)
2. Transactions & Isolation Levels (conceptually tested)
3. MVCC (asked at senior SDE-1 / SDE-2 boundary)
4. Connection Pooling with pgx (practical implementation)

---

## Module 1: B-Tree Indexing (Most Frequently Tested)

### 1.1 What Is a B-Tree Index?

A B-Tree (Balanced Tree) index is a sorted data structure stored separately from the table's heap (actual row data). It enables PostgreSQL to find rows in O(log N) time instead of O(N) full table scan.

```
                        [Root Node]
                       /            \
              [Internal: 50]      [Internal: 150]
             /      \               /       \
        [Leaf:1-49] [Leaf:50-99] [Leaf:100-149] [Leaf:150+]
            |             |             |              |
         [Heap]        [Heap]        [Heap]         [Heap]
         (actual rows)
```

**Key Properties**:
- All leaf nodes are at the same depth (balanced)
- Leaf nodes are linked as a doubly linked list for efficient range scans
- Default index type in PostgreSQL — used for `=`, `<`, `>`, `BETWEEN`, `ORDER BY`

### 1.2 How PostgreSQL Decides to Use an Index (Critical for Interviews)

The **Query Planner** uses **statistics** (stored in `pg_statistic`) and the **selectivity** of the condition to decide between:

| Scan Type         | When Used                                                         | Cost     |
| :---------------- | :---------------------------------------------------------------- | :------- |
| **Sequential Scan** | Low selectivity (>10-20% of rows match), small tables           | O(N)     |
| **Index Scan**      | High selectivity (<5% of rows match), random heap access        | O(log N) |
| **Index-Only Scan** | All needed columns exist IN the index (covering index)          | O(log N) |
| **Bitmap Heap Scan**| Medium selectivity, combines index + bitmap before heap access  | O(log N) |

> **Interview Trap**: Even if an index exists on `is_active` (boolean), PostgreSQL will often choose a Sequential Scan because selecting `is_active = TRUE` might return 90% of rows — making the index useless.

### 1.3 Types of Indexes (Know All 5)

```sql
-- 1. B-Tree (Default) — Equality, range, ordering
CREATE INDEX idx_tasks_user_id ON tasks(user_id);

-- 2. Composite Index — Column order matters critically!
-- Rule: Put the column used in WHERE equality first, then range/sort column
CREATE INDEX idx_tasks_user_status ON tasks(user_id, status);
-- This index helps: WHERE user_id = 5 AND status = 'pending'
-- This index DOES NOT help: WHERE status = 'pending' (skips first column)

-- 3. Partial Index — Index only a subset of rows (small, fast, saves space)
CREATE INDEX idx_tasks_pending ON tasks(created_at) WHERE status = 'pending';

-- 4. Covering Index (INCLUDE) — Avoid heap access entirely
-- All needed columns are stored IN the index
CREATE INDEX idx_tasks_covering ON tasks(user_id) INCLUDE (title, status);
-- Query: SELECT title, status FROM tasks WHERE user_id = 5
-- Result: Index-Only Scan (never touches heap) — extremely fast

-- 5. Expression Index — Index a computed expression
CREATE INDEX idx_tasks_lower_title ON tasks(lower(title));
-- Helps: WHERE lower(title) = 'fix bug'
-- DOES NOT help: WHERE title = 'Fix Bug' (different expression)
```

### 1.4 Composite Index Column Order — The Most Common Interview Question

```
Interview Question: "You have a query: WHERE user_id = 5 AND created_at > '2024-01-01'
Which index column should come first?"

Answer: user_id goes FIRST because:
1. user_id uses EQUALITY (=) — most selective filter, prunes B-Tree nodes aggressively
2. created_at uses RANGE (>) — goes second, scans the linked leaf list after the equality filter

Index: CREATE INDEX ON tasks(user_id, created_at);
```

**The Leading Column Rule**: PostgreSQL can use a composite index only if the query includes the **leftmost column** of the index in the WHERE clause.

```
Index (A, B, C):
✅ WHERE A = 1                      → Uses index (leading column present)
✅ WHERE A = 1 AND B = 2            → Uses index
✅ WHERE A = 1 AND B = 2 AND C = 3  → Uses index fully
❌ WHERE B = 2                      → Cannot use index (A skipped)
❌ WHERE C = 3                      → Cannot use index (A, B skipped)
```

---

## Module 2: EXPLAIN ANALYZE — Reading Query Execution Plans

### 2.1 Running EXPLAIN ANALYZE

```sql
-- Always use ANALYZE (actually runs the query) + BUFFERS (shows I/O)
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM tasks WHERE user_id = 5 AND status = 'pending';
```

### 2.2 How to Read EXPLAIN Output (Node by Node)

```
-- Example Output to Interpret:
Bitmap Heap Scan on tasks  (cost=12.45..98.30 rows=45 width=120)
                             ^^^^^^^^^^^^^^^^  ^^^^^^^^  ^^^^^^^
                             estimated cost    est rows  row size (bytes)
  Recheck Cond: ((user_id = 5) AND (status = 'pending'))
  Buffers: shared hit=8 read=15          ← 8 pages from memory, 15 from disk (bad!)
  ->  Bitmap Index Scan on idx_tasks_user_status
        Index Cond: ((user_id = 5) AND (status = 'pending'))
        Actual Rows: 43   ← actual vs estimated: if very different → stale stats
        Actual Time: 0.123..0.456 ms
Planning Time: 1.2 ms
Execution Time: 2.8 ms
```

### 2.3 EXPLAIN Red Flags to Identify in Interviews

| Red Flag | What it Looks Like | Fix |
| :--- | :--- | :--- |
| **Full Table Scan on large table** | `Seq Scan on tasks (rows=1000000)` | Add index on WHERE/JOIN column |
| **Stale Statistics** | `rows=1` but `Actual Rows=50000` | Run `ANALYZE tasks;` |
| **Nested Loop on large tables** | `Nested Loop (cost=0..99999)` | Use Hash Join with proper index |
| **Disk-based Sort** | `Sort Method: external merge Disk: 4096kB` | Add `ORDER BY` index, increase `work_mem` |
| **Too many buffer reads** | `Buffers: shared read=10000` | Ensure frequently accessed pages fit in `shared_buffers` |

### 2.4 Lab Exercise — Run These Yourself

```sql
-- Setup
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id INT NOT NULL,
    title TEXT NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Insert 100,000 rows for realistic testing
INSERT INTO tasks (user_id, title, status)
SELECT
    (random() * 1000)::INT,
    'Task ' || i,
    (ARRAY['pending','completed','cancelled'])[ceil(random()*3)]
FROM generate_series(1, 100000) AS i;

-- Step 1: See Sequential Scan (no index)
EXPLAIN ANALYZE SELECT * FROM tasks WHERE user_id = 5;

-- Step 2: Create index, see index scan
CREATE INDEX idx_tasks_user_id ON tasks(user_id);
EXPLAIN ANALYZE SELECT * FROM tasks WHERE user_id = 5;

-- Step 3: Covering index — Index-Only Scan
CREATE INDEX idx_covering ON tasks(user_id) INCLUDE (title, status);
EXPLAIN (ANALYZE, BUFFERS)
SELECT title, status FROM tasks WHERE user_id = 5;
-- Should now show: "Index Only Scan" — never touches heap

-- Step 4: Force a bad plan (disable index to understand Sequential Scan)
SET enable_indexscan = OFF;
EXPLAIN ANALYZE SELECT * FROM tasks WHERE user_id = 5;
RESET enable_indexscan;
```

---

## Module 3: MVCC — Multi-Version Concurrency Control

### 3.1 Core Concept: Rows Have Versions

In PostgreSQL, **rows are never overwritten in-place**. Every UPDATE creates a NEW version of the row. Old versions are kept until `VACUUM` removes them.

```
Original Row:     (id=1, name='Alice', xmin=100, xmax=0)
                          ↑ created by txn 100    ↑ not deleted yet

After UPDATE:
Old Version:      (id=1, name='Alice', xmin=100, xmax=200)  ← deleted by txn 200
New Version:      (id=1, name='Bob',   xmin=200, xmax=0)    ← created by txn 200
```

**Key System Columns**:
- `xmin`: The Transaction ID (XID) that INSERTED or created this row version
- `xmax`: The XID that DELETED or UPDATED this row version (0 means still alive)

```sql
-- See MVCC hidden columns in action
SELECT id, name, xmin, xmax FROM users WHERE id = 1;
```

### 3.2 Why MVCC Matters: Readers Never Block Writers

```
Timeline (Concurrent Transactions):

Txn A (SELECT):  |---reads row------|                (sees xmin=100, xmax=0 → ALIVE)
Txn B (UPDATE):       |---updates---|---commits---|  (creates new version xmin=200)

Result: Txn A's SELECT reads the OLD version (xmin=100) without waiting for Txn B.
        NO LOCKS. NO BLOCKING. This is MVCC.
```

### 3.3 The Problem: Table Bloat & VACUUM

Because old row versions are kept, tables grow large over time. The `VACUUM` process cleans up dead row versions (rows where `xmax` is a committed transaction).

```sql
-- Check table bloat
SELECT relname, n_dead_tup, n_live_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE relname = 'tasks';

-- Manual vacuum (autovacuum runs automatically in background)
VACUUM ANALYZE tasks;

-- VACUUM FULL: Rewrites table to disk (reclaims disk space, but locks the table!)
-- Only use during maintenance windows
VACUUM FULL tasks;
```

---

## Module 4: Transaction Isolation Levels (Frequently Tested)

### 4.1 The 3 Concurrency Anomalies

| Anomaly | What Happens | Example |
| :--- | :--- | :--- |
| **Dirty Read** | Read uncommitted data from another txn that might rollback | Txn A reads a balance changed by Txn B, but B hasn't committed yet |
| **Non-Repeatable Read** | Re-reading same row gets different data within same txn | Txn A reads price=100, then B updates to 200, A reads again = 200 |
| **Phantom Read** | Re-running same query returns different rows (new rows appeared) | Txn A counts 10 orders, B inserts new order, A counts again = 11 |

### 4.2 The 4 Isolation Levels

```
PostgreSQL Default = READ COMMITTED

Level               | Dirty Read | Non-Repeatable | Phantom Read | Notes
--------------------|------------|----------------|--------------|------
READ UNCOMMITTED    | Possible   | Possible       | Possible     | PostgreSQL treats this as READ COMMITTED
READ COMMITTED      | ✅ Safe     | Possible       | Possible     | Default. Each statement sees latest committed data
REPEATABLE READ     | ✅ Safe     | ✅ Safe         | ✅ Safe*      | Snapshot taken at START of transaction
SERIALIZABLE        | ✅ Safe     | ✅ Safe         | ✅ Safe       | Strictest. Serializable Snapshot Isolation (SSI)

* PostgreSQL's REPEATABLE READ also prevents phantoms (unlike SQL standard)
```

```sql
-- Setting isolation level for a transaction
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1;  -- Snapshot taken here
-- ... other operations ...
COMMIT;
```

### 4.3 Locking: Optimistic vs. Pessimistic (Interview Staple)

```sql
-- PESSIMISTIC LOCKING: Lock the row immediately (use when conflicts are frequent)
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;  -- Row is LOCKED
-- No other txn can UPDATE this row until this txn commits/rollbacks
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;

-- OPTIMISTIC LOCKING: No DB lock — use a version column (use when conflicts are rare)
-- Schema: ALTER TABLE accounts ADD COLUMN version INT DEFAULT 0;
BEGIN;
SELECT balance, version FROM accounts WHERE id = 1;  -- version = 5
-- Application logic checks balance is sufficient
UPDATE accounts
SET balance = balance - 100, version = version + 1
WHERE id = 1 AND version = 5;  -- FAILS if another txn updated first (version became 6)
-- Check rows_affected == 0 → conflict detected in application code → retry
COMMIT;
```

> **Interview Question**: "When would you use pessimistic locking vs optimistic locking?"
>
> **Answer**: Use **pessimistic** when write conflicts are frequent and you cannot afford retry logic (e.g., bank account debits). Use **optimistic** when conflicts are rare and retry cost is low (e.g., updating a user profile picture — most users aren't simultaneously editing the same profile).

### 4.4 Deadlocks (How to Prevent Them)

```sql
-- DEADLOCK SCENARIO:
-- Txn A: Locks Row 1, then tries to lock Row 2
-- Txn B: Locks Row 2, then tries to lock Row 1
-- Result: Circular wait → PostgreSQL detects and rolls back one txn

-- PREVENTION RULE: Always acquire locks in the same consistent order

-- Bad (causes deadlocks):
-- Txn A: UPDATE accounts WHERE id = 1; UPDATE accounts WHERE id = 2;
-- Txn B: UPDATE accounts WHERE id = 2; UPDATE accounts WHERE id = 1;  ← different order!

-- Good (prevents deadlocks):
-- Both Txn A and B: Always lock lower ID first
-- Txn A: UPDATE accounts WHERE id IN (1, 2) ORDER BY id;
-- Txn B: UPDATE accounts WHERE id IN (1, 2) ORDER BY id;  ← same order
```

---

## Module 5: Connection Pooling with pgx in Go

### 5.1 Why Connection Pooling Is Critical

PostgreSQL spawns a **separate OS process per connection** (`postgres: user db [idle]`). Each process consumes ~5-10MB RAM. Opening 1,000 connections = 5-10GB RAM consumed on the DB server.

```
Without Pooling (Bad):
App Instance 1 → opens 100 connections → Postgres: 100 OS processes
App Instance 2 → opens 100 connections → Postgres: 200 OS processes
...
App Instance 10 → Postgres: 1000 OS processes → DB crashes (OOM)

With Pooling (Good):
App Instance 1 → pgxpool (max=25) → Postgres: 25 OS processes
App Instance 10 → 10 pgxpool instances (max=25 each) → Postgres: 250 processes → Safe
```

### 5.2 Configuring pgxpool Correctly in Go

```go
package database

import (
    "context"
    "time"

    "github.com/jackc/pgx/v5/pgxpool"
)

func NewPool(ctx context.Context, connStr string) (*pgxpool.Pool, error) {
    config, err := pgxpool.ParseConfig(connStr)
    if err != nil {
        return nil, err
    }

    // ---- CRITICAL POOL SETTINGS ----

    // Max open connections to DB. Rule of thumb: (CPU cores × 2) + effective spindle count
    // For a 4-core DB server: (4×2)+1 = 9. Round up to 25 for headroom.
    config.MaxConns = 25

    // Minimum connections to keep open (warm pool, avoids cold start latency)
    config.MinConns = 5

    // Close idle connections after this duration (prevents stale connections)
    config.MaxConnIdleTime = 5 * time.Minute

    // Max lifetime of any connection regardless of activity (forces fresh connections,
    // handles DB-side connection timeouts and load balancer resets)
    config.MaxConnLifetime = 30 * time.Minute

    // Max time to wait for a connection from the pool before returning error
    // CRITICAL: Set this lower than your HTTP handler timeout!
    config.HealthCheckPeriod = 1 * time.Minute

    pool, err := pgxpool.NewWithConfig(ctx, config)
    if err != nil {
        return nil, err
    }

    // Verify connectivity on startup
    if err := pool.Ping(ctx); err != nil {
        return nil, err
    }

    return pool, nil
}
```

### 5.3 Context Propagation (Non-Negotiable in Production)

```go
// handler.go
func (h *TaskHandler) GetTask(c *gin.Context) {
    // Always use the REQUEST context — not context.Background()!
    // If the HTTP client disconnects, ctx.Done() triggers automatically,
    // which cancels the pgx query mid-flight, saving DB resources.
    ctx := c.Request.Context()

    task, err := h.taskRepo.GetByID(ctx, taskID)
    if err != nil {
        // context.DeadlineExceeded = request timed out
        // context.Canceled = client disconnected
        if errors.Is(err, context.DeadlineExceeded) || errors.Is(err, context.Canceled) {
            c.JSON(http.StatusRequestTimeout, gin.H{"error": "request cancelled"})
            return
        }
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    c.JSON(http.StatusOK, task)
}

// repository.go — pgx query automatically respects ctx cancellation
func (r *TaskPostgresRepo) GetByID(ctx context.Context, id uuid.UUID) (*domain.Task, error) {
    row := r.pool.QueryRow(ctx, `SELECT id, user_id, title, status FROM tasks WHERE id = $1`, id)
    // If ctx is cancelled, QueryRow returns immediately with ctx.Err()
    var t domain.Task
    err := row.Scan(&t.ID, &t.UserID, &t.Title, &t.Status)
    return &t, err
}
```

### 5.4 Transactions in pgx (for sqlc)

```go
// Correct way to run multiple operations atomically using pgx + sqlc
func (r *TaskPostgresRepo) TransferTask(ctx context.Context, fromUser, toUser, taskID int) error {
    // Acquire a connection from pool and start transaction
    tx, err := r.pool.Begin(ctx)
    if err != nil {
        return fmt.Errorf("begin tx: %w", err)
    }

    // CRITICAL: Always defer Rollback. If Commit succeeds, Rollback is a no-op.
    // If anything fails, deferred Rollback ensures connection is released cleanly.
    defer tx.Rollback(ctx)

    // Use sqlc-generated Queries with the transaction
    qtx := r.queries.WithTx(tx)

    if err := qtx.UnassignTask(ctx, taskID); err != nil {
        return fmt.Errorf("unassign task: %w", err)  // triggers deferred Rollback
    }

    if err := qtx.AssignTaskToUser(ctx, taskID, toUser); err != nil {
        return fmt.Errorf("assign task: %w", err)  // triggers deferred Rollback
    }

    // Commit only if ALL operations succeeded
    return tx.Commit(ctx)
}
```

### 5.5 Monitoring Pool Health in Production

```go
// Log pool statistics periodically (add to a background goroutine in main.go)
func monitorPool(pool *pgxpool.Pool) {
    ticker := time.NewTicker(30 * time.Second)
    for range ticker.C {
        stats := pool.Stat()
        slog.Info("pgxpool stats",
            "total_conns",     stats.TotalConns(),       // total connections open
            "idle_conns",      stats.IdleConns(),        // waiting, unused
            "acquired_conns",  stats.AcquiredConns(),    // in use by queries RIGHT NOW
            "max_conns",       stats.MaxConns(),
        )
        // Alert if acquired_conns approaches max_conns → pool saturation warning
    }
}
```

---

## Module 6: Schema Design Best Practices (SDE-1 Practical Knowledge)

### 6.1 Data Types — Use the Right Type

```sql
-- ✅ UUIDs: Use gen_random_uuid() (UUIDv4) or pg_catalog.gen_random_uuid()
-- For high-insert-rate tables, prefer ULIDs or UUIDv7 (time-sortable → better B-Tree locality)
id UUID PRIMARY KEY DEFAULT gen_random_uuid()

-- ✅ TIMESTAMPTZ (not TIMESTAMP): Always store timezone-aware timestamps
created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
-- TIMESTAMP stores local time with no timezone → breaks when app servers are in different zones

-- ✅ JSONB (not JSON): Binary JSON, supports indexing and operators
metadata JSONB DEFAULT '{}'
CREATE INDEX idx_tasks_metadata ON tasks USING GIN (metadata)  -- enables @> operator

-- ✅ ENUM (only for truly fixed values): Changing enum requires table rewrite!
-- Better alternative: VARCHAR with CHECK constraint (easier to evolve)
status VARCHAR(20) NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending', 'in_progress', 'completed', 'cancelled'))
```

### 6.2 N+1 Query Problem — Recognizing and Fixing It

```go
// ❌ N+1 Problem: 1 query to get users + N queries to get tasks per user
users := getAllUsers(ctx)               // 1 DB query
for _, user := range users {
    user.Tasks = getTasksByUserID(ctx, user.ID)  // N DB queries — one per user!
}
// If there are 100 users → 101 total DB queries

// ✅ Fix: Use a JOIN query or batch query to fetch all in 2 queries max
users := getAllUsers(ctx)                           // 1 query
tasksByUser := getTasksForUsers(ctx, userIDs)       // 1 query with WHERE user_id = ANY($1)
// Map tasks to users in application code
```

---

## Module 7: Top Interview Questions & Model Answers

### Q1: "Walk me through how a SELECT query with a WHERE clause executes in PostgreSQL."

**Answer**:
> The query goes through the Parser (SQL → parse tree), then Rewriter (applies rules/views), then Planner/Optimizer (generates and costs multiple execution plans using statistics from `pg_statistic`), and finally the Executor. The Executor checks the Buffer Cache (`shared_buffers`) first. If the needed data pages are cached, it's a **buffer hit**. If not, it reads from disk into the buffer cache (**buffer miss**). For queries with an index, it performs an Index Scan (O(log N) B-Tree traversal) to find the heap page address, then fetches the actual row. If the index is a covering index, it performs an Index-Only Scan and never touches the heap at all.

---

### Q2: "What happens when you UPDATE a row 1,000 times in PostgreSQL?"

**Answer**:
> PostgreSQL never overwrites rows in-place. Each UPDATE creates a **new row version** with a new `xmin` and marks the old version's `xmax` with the updating transaction ID. After 1,000 updates, there are 1,000 dead row versions sitting in the heap. The `autovacuum` daemon periodically runs `VACUUM` to mark these dead tuples as reclaimable space and update the Free Space Map. Running `VACUUM FULL` physically rewrites the table file and reclaims disk space, but it holds an exclusive lock on the table. This is why tables with high UPDATE rates can suffer from **table bloat** if autovacuum is misconfigured.

---

### Q3: "How would you diagnose a slow query in production without downtime?"

**Answer**:
> 1. First, find the slow queries using `pg_stat_statements` extension which tracks query execution statistics.
> 2. Copy the slow query and run `EXPLAIN (ANALYZE, BUFFERS)` on it to see the execution plan, estimated vs actual rows, and buffer hit/read counts.
> 3. Look for red flags: Sequential Scan on large tables, Nested Loop with high row estimates, high `shared read` buffer counts (disk I/O), or massive discrepancy between `rows=1` (estimate) vs `Actual Rows=50000` (meaning stale stats — fix with `ANALYZE table_name`).
> 4. Based on findings: add a missing index, rewrite the query to match existing index column order, or increase `work_mem` for sort operations.

---

### Q4: "Explain the difference between Optimistic and Pessimistic Locking with a real example."

**Answer**:
> **Pessimistic Locking** (`SELECT ... FOR UPDATE`) acquires a row-level lock immediately when reading. Other transactions attempting to update that row will block and wait. Use this when write conflicts are frequent — for example, a bank account debit where two concurrent withdrawals could both succeed and overdraft the account.
>
> **Optimistic Locking** uses a `version` column. Read the row and version, perform business logic, then UPDATE with a `WHERE id = X AND version = N` condition. If another transaction updated the row in between (incrementing version), your UPDATE affects 0 rows — your application detects this and retries. Use this when conflicts are rare — for example, updating a user's profile settings, where two simultaneous edits are unlikely. It avoids blocking but adds retry complexity.

---

## Module 8: SDE-1 Interview Readiness Checklist

### 🧠 Concepts — Can You Explain Without Notes?
- [ ] B-Tree index structure: leaf nodes as linked list, internal nodes for routing
- [ ] Why composite index column order matters (equality before range)
- [ ] The 3 index scan types: Seq Scan, Index Scan, Index-Only Scan
- [ ] MVCC xmin/xmax mechanics and why readers never block writers
- [ ] The 4 isolation levels and which anomaly each prevents
- [ ] Deadlock prevention: consistent lock ordering
- [ ] Optimistic vs Pessimistic locking with real use case examples
- [ ] Why VACUUM is needed and when to run VACUUM FULL

### 💻 Labs — Have You Actually Run These?
- [ ] Created a 100K row table and observed Seq Scan → Index Scan transition
- [ ] Built a covering index and confirmed Index-Only Scan in EXPLAIN output
- [ ] Simulated a deadlock between two transactions in psql
- [ ] Used `SELECT FOR UPDATE` to implement pessimistic locking
- [ ] Configured `pgxpool` with correct `MaxConns`, `MinConns`, `MaxConnLifetime` in Go
- [ ] Written a transaction in Go using `tx.Rollback()` deferred correctly
- [ ] Used `pg_stat_statements` to find the top 5 slowest queries

### 📦 Code — Have You Written and Run?
- [ ] Go `pgxpool` connection pool setup with all config fields explained
- [ ] Context-propagated repository pattern (not using `context.Background()`)
- [ ] sqlc transaction using `WithTx(tx)` with deferred `Rollback`
- [ ] Fixed an N+1 query using a batch query with `WHERE user_id = ANY($1)`
