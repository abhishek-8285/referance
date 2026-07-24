# Design Patterns in Go — Backend Engineering Guide

> **Audience**: Backend engineers preparing for SDE-1/SDE-2 interviews
> **Stack**: Go (Golang) | Focus: Real-world backend systems

---

## Table of Contents

1. [Factory Pattern](#1-factory-pattern)
2. [Strategy Pattern](#2-strategy-pattern)
3. [Chain of Responsibility](#3-chain-of-responsibility)
4. [Observer Pattern](#4-observer-pattern)
5. [State Pattern](#5-state-pattern)
6. [Decorator Pattern](#6-decorator-pattern)
7. [Singleton Pattern](#7-singleton-pattern)
8. [Template Method Pattern](#8-template-method-pattern)
9. [Pattern Selection Guide](#9-pattern-selection-guide)

---

## 1. Factory Pattern

### What It Is
Creates objects without exposing creation logic. The caller doesn't need to know the concrete type — just the interface.

### When to Use
- You need to switch implementations at runtime (e.g., swap cache backends)
- Object creation is complex or involves config/env decisions
- You want to decouple consumers from concrete types

### When NOT to Use
- You only ever have one implementation — it's overkill
- Simple `struct` initialization is enough

### Go Implementation

```go
// --- cache/cache.go ---

package cache

// Cache is the interface every backend must satisfy
type Cache interface {
    Get(key string) (string, bool)
    Set(key string, value string)
    Delete(key string)
}

// --- cache/redis.go ---

type RedisCache struct {
    addr string
}

func (r *RedisCache) Get(key string) (string, bool) {
    // real redis.Client.Get(...)
    return "", false
}
func (r *RedisCache) Set(key string, value string) {}
func (r *RedisCache) Delete(key string)             {}

// --- cache/memory.go ---

type MemoryCache struct {
    store map[string]string
}

func (m *MemoryCache) Get(key string) (string, bool) {
    v, ok := m.store[key]
    return v, ok
}
func (m *MemoryCache) Set(key string, value string) { m.store[key] = value }
func (m *MemoryCache) Delete(key string)             { delete(m.store, key) }

// --- cache/factory.go ---

import "fmt"

type Config struct {
    Backend  string // "redis" | "memory"
    RedisAddr string
}

func New(cfg Config) (Cache, error) {
    switch cfg.Backend {
    case "redis":
        return &RedisCache{addr: cfg.RedisAddr}, nil
    case "memory":
        return &MemoryCache{store: make(map[string]string)}, nil
    default:
        return nil, fmt.Errorf("unknown cache backend: %s", cfg.Backend)
    }
}
```

### Real-World Usage
```go
// main.go — swap cache backend via env config, zero code change in business logic
cfg := cache.Config{Backend: os.Getenv("CACHE_BACKEND"), RedisAddr: "localhost:6379"}
c, err := cache.New(cfg)
if err != nil { log.Fatal(err) }

c.Set("session:abc", "user:42")
val, _ := c.Get("session:abc")
```

### Interview Insight
> "Factory hides `new`. It gives you a single control point for object creation — critical for testability (inject a mock) and configurability (swap prod/test backends)."

---

## 2. Strategy Pattern

### What It Is
Defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime. The context delegates behavior to the strategy.

### When to Use
- You have multiple algorithms for the same task (sorting, auth, rate limiting)
- You want to swap behavior without `if/else` chains
- Open/Closed Principle: add new behavior without touching existing code

### When NOT to Use
- Only one algorithm ever exists
- Strategies share too much state — use a method instead

### Go Implementation — Rate Limiter

```go
// ratelimit/strategy.go

package ratelimit

import "net/http"

// Strategy defines the pluggable algorithm
type Strategy interface {
    Allow(clientID string) bool
}

// --- Fixed Window ---
type FixedWindow struct {
    limit    int
    counts   map[string]int
}

func (f *FixedWindow) Allow(clientID string) bool {
    f.counts[clientID]++
    return f.counts[clientID] <= f.limit
}

// --- Token Bucket ---
type TokenBucket struct {
    tokens   map[string]int
    capacity int
}

func (t *TokenBucket) Allow(clientID string) bool {
    if t.tokens[clientID] <= 0 {
        return false
    }
    t.tokens[clientID]--
    return true
}

// --- Middleware (Context) ---
type Middleware struct {
    strategy Strategy
}

func NewMiddleware(s Strategy) *Middleware {
    return &Middleware{strategy: s}
}

// Wrap applies rate limiting around any http.Handler
func (m *Middleware) Wrap(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        clientID := r.Header.Get("X-Client-ID")
        if !m.strategy.Allow(clientID) {
            http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

### Swap Strategy at Runtime
```go
var strategy ratelimit.Strategy
if cfg.RateLimitMode == "token_bucket" {
    strategy = &ratelimit.TokenBucket{capacity: 100, tokens: make(map[string]int)}
} else {
    strategy = &ratelimit.FixedWindow{limit: 60, counts: make(map[string]int)}
}

mw := ratelimit.NewMiddleware(strategy)
http.Handle("/api/", mw.Wrap(apiRouter))
```

---

## 3. Chain of Responsibility

### What It Is
Passes a request along a chain of handlers. Each handler decides to process it and/or pass it to the next. **This is literally HTTP middleware.**

### When to Use
- HTTP middleware pipelines (auth → logging → rate limit → handler)
- Request validation pipelines
- Event processing with multiple potential handlers

### When NOT to Use
- Simple single-step logic — chain adds indirection for no gain
- When you need guaranteed processing by exactly one handler

### Go Implementation — Auth Middleware Chain

```go
// middleware/chain.go

package middleware

import "net/http"

// Handler type for clean chaining
type Handler func(http.ResponseWriter, *http.Request, http.Handler)

// Chain builds a middleware pipeline
func Chain(h http.Handler, middlewares ...func(http.Handler) http.Handler) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

// --- middleware/logging.go ---
func Logger(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Printf("[%s] %s", r.Method, r.URL.Path)
        next.ServeHTTP(w, r) // pass to next in chain
    })
}

// --- middleware/auth.go ---
func Auth(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        if !isValidToken(token) {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return // STOP the chain — does NOT call next
        }
        next.ServeHTTP(w, r) // pass to next in chain
    })
}

// --- middleware/recovery.go ---
func Recovery(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("panic recovered: %v", err)
                http.Error(w, "internal server error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

### Wiring the Chain
```go
// main.go
finalHandler := http.HandlerFunc(myBusinessHandler)

// Request flows: Recovery → Logger → Auth → finalHandler
chain := middleware.Chain(finalHandler,
    middleware.Recovery,
    middleware.Logger,
    middleware.Auth,
)

http.Handle("/api/", chain)
```

### Before/After Refactor

**Before (nested if-hell):**
```go
func handler(w http.ResponseWriter, r *http.Request) {
    log.Println(r.URL.Path)
    if !isValid(r.Header.Get("Authorization")) {
        http.Error(w, "unauthorized", 401)
        return
    }
    // business logic buried here
}
```

**After (Chain of Responsibility):** Clean separation, each middleware has one job, easy to reorder/remove/add.

---

## 4. Observer Pattern

### What It Is
One-to-many dependency: when a **subject** changes state, all registered **observers** are notified automatically. Enables decoupled event-driven systems.

### When to Use
- Event-driven notifications (order placed → notify email, SMS, analytics)
- Pub/Sub messaging systems
- Real-time updates (WebSocket push)

### When NOT to Use
- Simple sequential logic — observer adds indirection
- Memory leaks risk if observers aren't deregistered

### Go Implementation — Order Notification System

```go
// events/observer.go

package events

// Event types
type OrderEvent struct {
    OrderID  string
    UserID   string
    Amount   float64
    Status   string // "placed", "shipped", "delivered"
}

// Observer interface
type Observer interface {
    OnOrderEvent(e OrderEvent)
}

// Subject (EventBus)
type OrderEventBus struct {
    observers []Observer
}

func (b *OrderEventBus) Subscribe(o Observer) {
    b.observers = append(b.observers, o)
}

func (b *OrderEventBus) Unsubscribe(o Observer) {
    for i, obs := range b.observers {
        if obs == o {
            b.observers = append(b.observers[:i], b.observers[i+1:]...)
            return
        }
    }
}

func (b *OrderEventBus) Publish(e OrderEvent) {
    for _, obs := range b.observers {
        go obs.OnOrderEvent(e) // async notification
    }
}

// --- Concrete Observers ---

type EmailNotifier struct{ smtp string }
func (n *EmailNotifier) OnOrderEvent(e OrderEvent) {
    log.Printf("[EMAIL] Order %s status: %s → user %s", e.OrderID, e.Status, e.UserID)
}

type SMSNotifier struct{ twilioKey string }
func (n *SMSNotifier) OnOrderEvent(e OrderEvent) {
    log.Printf("[SMS] Order %s: %s", e.OrderID, e.Status)
}

type AnalyticsTracker struct{}
func (a *AnalyticsTracker) OnOrderEvent(e OrderEvent) {
    log.Printf("[ANALYTICS] order_event status=%s amount=%.2f", e.Status, e.Amount)
}
```

### Usage
```go
bus := &events.OrderEventBus{}
bus.Subscribe(&events.EmailNotifier{smtp: cfg.SMTP})
bus.Subscribe(&events.SMSNotifier{twilioKey: cfg.Twilio})
bus.Subscribe(&events.AnalyticsTracker{})

// In order service:
bus.Publish(events.OrderEvent{
    OrderID: "ord-123", UserID: "usr-42",
    Amount: 299.99, Status: "placed",
})
// Email, SMS, Analytics all notified — order service knows nothing about them
```

---

## 5. State Pattern

### What It Is
An object changes its behavior when its internal **state** changes. Looks like the object changed its class. Eliminates complex `switch/if` state machines.

### When to Use
- Finite state machines (order lifecycle, connection states, workflow engines)
- When behavior changes dramatically based on state
- Replace giant `switch` statements on status fields

### When NOT to Use
- Only 2-3 states with minimal behavior change
- States share too much logic — may indicate wrong abstraction

### Go Implementation — Order Lifecycle

```go
// order/state.go

package order

import "fmt"

type Order struct {
    ID    string
    state State
}

// State interface — each state defines allowed transitions
type State interface {
    Pay(o *Order) error
    Ship(o *Order) error
    Cancel(o *Order) error
    String() string
}

// --- Concrete States ---

type PendingState struct{}
func (s *PendingState) Pay(o *Order) error {
    fmt.Printf("Order %s: payment received\n", o.ID)
    o.state = &PaidState{} // transition
    return nil
}
func (s *PendingState) Ship(o *Order) error   { return fmt.Errorf("must pay before shipping") }
func (s *PendingState) Cancel(o *Order) error {
    o.state = &CancelledState{}
    return nil
}
func (s *PendingState) String() string { return "PENDING" }

type PaidState struct{}
func (s *PaidState) Pay(o *Order) error    { return fmt.Errorf("already paid") }
func (s *PaidState) Ship(o *Order) error {
    fmt.Printf("Order %s: shipped\n", o.ID)
    o.state = &ShippedState{}
    return nil
}
func (s *PaidState) Cancel(o *Order) error {
    o.state = &CancelledState{} // refund logic here
    return nil
}
func (s *PaidState) String() string { return "PAID" }

type ShippedState struct{}
func (s *ShippedState) Pay(o *Order) error    { return fmt.Errorf("already paid") }
func (s *ShippedState) Ship(o *Order) error   { return fmt.Errorf("already shipped") }
func (s *ShippedState) Cancel(o *Order) error { return fmt.Errorf("cannot cancel shipped order") }
func (s *ShippedState) String() string        { return "SHIPPED" }

type CancelledState struct{}
func (s *CancelledState) Pay(o *Order) error    { return fmt.Errorf("order cancelled") }
func (s *CancelledState) Ship(o *Order) error   { return fmt.Errorf("order cancelled") }
func (s *CancelledState) Cancel(o *Order) error { return fmt.Errorf("already cancelled") }
func (s *CancelledState) String() string        { return "CANCELLED" }

// --- Order delegates to state ---
func NewOrder(id string) *Order { return &Order{ID: id, state: &PendingState{}} }
func (o *Order) Pay() error     { return o.state.Pay(o) }
func (o *Order) Ship() error    { return o.state.Ship(o) }
func (o *Order) Cancel() error  { return o.state.Cancel(o) }
func (o *Order) Status() string { return o.state.String() }
```

### Usage
```go
ord := order.NewOrder("ord-001")
fmt.Println(ord.Status()) // PENDING

ord.Pay()
fmt.Println(ord.Status()) // PAID

err := ord.Pay() // error: already paid
fmt.Println(err)

ord.Ship()
fmt.Println(ord.Status()) // SHIPPED
```

---

## 6. Decorator Pattern

### What It Is
Wraps an object to add behavior dynamically **without modifying the original struct**. Go's interface embedding makes this idiomatic.

### When to Use
- Add cross-cutting concerns: logging, metrics, caching, retry, circuit-breaking
- Wrap third-party types you don't control
- Compose features without inheritance

### When NOT to Use
- You control the original type and can add methods directly
- Decoration chain becomes too deep (>3-4 layers) — hard to debug

### Go Implementation — Repository with Caching + Logging

```go
// user/repository.go

package user

type User struct {
    ID    string
    Email string
    Name  string
}

// Core interface
type Repository interface {
    FindByID(id string) (*User, error)
    Save(u *User) error
}

// --- Base implementation (DB) ---
type PostgresRepo struct{ db *sql.DB }

func (r *PostgresRepo) FindByID(id string) (*User, error) {
    // SQL query...
    return &User{ID: id, Email: "user@example.com"}, nil
}
func (r *PostgresRepo) Save(u *User) error { return nil }

// --- Decorator 1: Caching ---
type CachedRepo struct {
    inner Repository       // wraps the real repo
    cache cache.Cache
    ttl   time.Duration
}

func (c *CachedRepo) FindByID(id string) (*User, error) {
    if val, ok := c.cache.Get("user:" + id); ok {
        var u User
        json.Unmarshal([]byte(val), &u)
        return &u, nil
    }
    u, err := c.inner.FindByID(id) // delegate to inner
    if err == nil {
        b, _ := json.Marshal(u)
        c.cache.Set("user:"+id, string(b))
    }
    return u, err
}
func (c *CachedRepo) Save(u *User) error {
    c.cache.Delete("user:" + u.ID) // invalidate
    return c.inner.Save(u)
}

// --- Decorator 2: Logging ---
type LoggedRepo struct {
    inner  Repository
    logger *zap.Logger
}

func (l *LoggedRepo) FindByID(id string) (*User, error) {
    start := time.Now()
    u, err := l.inner.FindByID(id)
    l.logger.Info("FindByID",
        zap.String("id", id),
        zap.Duration("duration", time.Since(start)),
        zap.Error(err),
    )
    return u, err
}
func (l *LoggedRepo) Save(u *User) error {
    err := l.inner.Save(u)
    l.logger.Info("Save", zap.String("id", u.ID), zap.Error(err))
    return err
}
```

### Composing Decorators
```go
// Wire: DB → Cache → Logger (outermost)
base := &user.PostgresRepo{db: db}
cached := &user.CachedRepo{inner: base, cache: memCache, ttl: 5 * time.Minute}
repo := &user.LoggedRepo{inner: cached, logger: logger}

// Consumer only knows about Repository interface — unaware of layers
u, _ := repo.FindByID("usr-42")
```

---

## 7. Singleton Pattern

### What It Is
Ensures a type has **exactly one instance** and provides a global access point. In Go: `sync.Once` is the idiomatic tool.

### When to Use
- Shared global resources: DB connection pool, logger, config
- Expensive initialization that should happen once

### When NOT to Use
- It's often called an **anti-pattern** in testable code — global state makes testing hard
- Prefer dependency injection for testable code; use Singleton only for true infrastructure singletons

### Go Implementation — DB Connection Pool

```go
// db/singleton.go

package db

import (
    "database/sql"
    "sync"
    _ "github.com/lib/pq"
)

var (
    instance *sql.DB
    once     sync.Once
    initErr  error
)

// Get returns the singleton DB pool, initializing it on first call.
// Thread-safe: sync.Once guarantees exactly-once execution.
func Get(dsn string) (*sql.DB, error) {
    once.Do(func() {
        instance, initErr = sql.Open("postgres", dsn)
        if initErr != nil {
            return
        }
        instance.SetMaxOpenConns(25)
        instance.SetMaxIdleConns(5)
        instance.SetConnMaxLifetime(5 * time.Minute)

        if initErr = instance.Ping(); initErr != nil {
            instance = nil
        }
    })
    return instance, initErr
}
```

### Usage
```go
// Called multiple times across the app — same pool returned every time
db1, _ := db.Get(cfg.DSN)
db2, _ := db.Get(cfg.DSN) // same *sql.DB instance
// db1 == db2 → true
```

### Testable Alternative (Prefer This)
```go
// Instead of global singleton, inject via constructor
type UserService struct {
    db *sql.DB
}
func NewUserService(db *sql.DB) *UserService {
    return &UserService{db: db}
}
// In tests: pass a test DB or mock
```

---

## 8. Template Method Pattern

### What It Is
Defines the **skeleton of an algorithm** in a base type, deferring specific steps to subtypes. The overall flow is fixed; the details vary.

> Go Note: No inheritance → use **function fields** or **interface composition** instead.

### When to Use
- ETL pipelines (Extract→Transform→Load steps fixed, implementations vary)
- Report generation (structure fixed, data source varies)
- Data exporters (CSV vs JSON vs XML — parsing/formatting differs, workflow same)

### When NOT to Use
- The algorithm isn't really fixed — use Strategy instead
- Steps are too tightly coupled — creates fragile hierarchies

### Go Implementation — Data Export Pipeline

```go
// export/template.go

package export

// Step interfaces — the "deferred" parts
type DataFetcher interface {
    Fetch() ([]map[string]interface{}, error)
}

type DataFormatter interface {
    Format(data []map[string]interface{}) ([]byte, error)
}

type DataWriter interface {
    Write(data []byte) error
}

// Pipeline — the template (fixed algorithm)
type Pipeline struct {
    Fetcher   DataFetcher
    Formatter DataFormatter
    Writer    DataWriter
}

// Run is the "template method" — skeleton is fixed
func (p *Pipeline) Run() error {
    // Step 1: Fetch
    data, err := p.Fetcher.Fetch()
    if err != nil {
        return fmt.Errorf("fetch failed: %w", err)
    }

    // Step 2: Format
    formatted, err := p.Formatter.Format(data)
    if err != nil {
        return fmt.Errorf("format failed: %w", err)
    }

    // Step 3: Write
    if err := p.Writer.Write(formatted); err != nil {
        return fmt.Errorf("write failed: %w", err)
    }

    return nil
}

// --- Implementations ---

type PostgresFetcher struct{ db *sql.DB; query string }
func (f *PostgresFetcher) Fetch() ([]map[string]interface{}, error) {
    // execute query, scan rows...
    return []map[string]interface{}{{"id": "1", "name": "Alice"}}, nil
}

type CSVFormatter struct{}
func (f *CSVFormatter) Format(data []map[string]interface{}) ([]byte, error) {
    // csv encoding...
    return []byte("id,name\n1,Alice\n"), nil
}

type JSONFormatter struct{}
func (f *JSONFormatter) Format(data []map[string]interface{}) ([]byte, error) {
    return json.Marshal(data)
}

type S3Writer struct{ bucket, key string }
func (w *S3Writer) Write(data []byte) error {
    // upload to S3...
    log.Printf("Wrote %d bytes to s3://%s/%s", len(data), w.bucket, w.key)
    return nil
}

type FileWriter struct{ path string }
func (w *FileWriter) Write(data []byte) error {
    return os.WriteFile(w.path, data, 0644)
}
```

### Composing Pipelines
```go
// CSV export to S3 — no code change in Pipeline.Run()
csvPipeline := &export.Pipeline{
    Fetcher:   &export.PostgresFetcher{db: db, query: "SELECT * FROM users"},
    Formatter: &export.CSVFormatter{},
    Writer:    &export.S3Writer{bucket: "reports", key: "users.csv"},
}
csvPipeline.Run()

// JSON export to file — swap formatters/writers, same algorithm
jsonPipeline := &export.Pipeline{
    Fetcher:   &export.PostgresFetcher{db: db, query: "SELECT * FROM orders"},
    Formatter: &export.JSONFormatter{},
    Writer:    &export.FileWriter{path: "/tmp/orders.json"},
}
jsonPipeline.Run()
```

---

## 9. Pattern Selection Guide

### Quick Reference Table

| Pattern | Core Problem | Go Idiom | Backend Use Case |
|---|---|---|---|
| **Factory** | Object creation flexibility | Switch on config, return interface | Cache/DB/storage backends |
| **Strategy** | Swap algorithms at runtime | Interface injection | Rate limiting, auth methods |
| **Chain of Resp.** | Sequential request processing | `http.Handler` wrapping | HTTP middleware pipeline |
| **Observer** | Decouple event producers/consumers | Interface + slice of observers | Notifications, event bus |
| **State** | Behavior changes with state | Interface per state | Order lifecycle, FSM |
| **Decorator** | Add behavior without modifying | Struct wrapping interface | Caching, logging, metrics |
| **Singleton** | One shared instance | `sync.Once` | DB pool, logger, config |
| **Template Method** | Fixed algorithm, variable steps | Interface composition | ETL, export pipelines |

### Decision Flowchart

```
Need to CREATE objects?
  └─ Yes → Factory

Need to SWAP ALGORITHMS?
  └─ Yes → Strategy
  └─ At HTTP layer → Chain of Responsibility (middleware)

Need to REACT to events?
  └─ Yes → Observer

Need behavior to CHANGE WITH STATE?
  └─ Yes → State

Need to ADD BEHAVIOR to existing type?
  └─ Yes → Decorator

Need exactly ONE instance?
  └─ Yes → Singleton (prefer DI if testability matters)

Need FIXED WORKFLOW, variable steps?
  └─ Yes → Template Method
```

### Go-Specific Tips

1. **Interfaces are implicit** — no `implements` keyword. If your struct has the right methods, it satisfies the interface. Design small, focused interfaces.

2. **Prefer composition over embedding for patterns** — avoid embedding for behavioral patterns; wrap via struct fields instead.

3. **`sync.Once` > `init()` for singletons** — `init()` runs unconditionally at import time; `sync.Once` gives you lazy, controlled initialization.

4. **Chain of Responsibility IS Go's net/http** — `http.Handler` + `http.HandlerFunc` is the pattern. Libraries like `chi`, `gorilla/mux` all use it.

5. **Observer → consider channels** — For concurrent systems, `chan Event` can replace observer lists. Use a `select` loop in a goroutine per subscriber.

---

## Flashcard Review

| Q | A |
|---|---|
| Which pattern does `net/http` middleware implement? | Chain of Responsibility |
| How do you make Singleton thread-safe in Go? | `sync.Once` |
| Strategy vs State — key difference? | Strategy: algorithm chosen by client. State: transitions driven by the object itself |
| How does Go implement Template Method without inheritance? | Interface composition — inject step implementations into a pipeline struct |
| Why is Singleton an anti-pattern for testability? | Global state is hard to mock/reset between tests; use DI instead |
| Decorator vs Wrapper — same thing? | Yes, Decorator is the pattern name; struct-wrapping-interface is Go's idiomatic way |

---

*Last updated: 2026-07-24 | Part of Backend Engineer Study Plan*
