# Low-Level Design (LLD): Concurrency & Thread Safety — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go (Goroutines, Channels, sync package) & Python (asyncio, threading, multiprocessing)  
> **Goal**: Production-grade concurrent low-level design for technical interviews

---

## 1. Core Concurrency Primitives

### Go Concurrency Mechanics
- **Goroutines**: Lightweight threads managed by Go runtime (M:N scheduler with GMP model). Initial stack size is only 2KB.
- **Channels**: Communication primitives (`chan T`) used to share memory by communicating.
  - *Unbuffered (`make(chan int)`)*: Synchronous handover; sender blocks until receiver reads.
  - *Buffered (`make(chan int, 100)`)*: Asynchronous up to capacity; sender blocks only when buffer is full.
- **`sync.Mutex` & `sync.RWMutex`**:
  - `Mutex`: Mutual exclusion lock. Only one goroutine can acquire `Lock()`.
  - `RWMutex`: Multiple concurrent readers (`RLock()`), but exclusive writer (`Lock()`). Ideal for read-heavy workloads (e.g., in-memory caches).
- **`sync.WaitGroup`**: Synchronization barrier to wait for a collection of goroutines to finish.
- **`sync.Once`**: Guarantees a function executes exactly once across all goroutines (Singleton pattern).
- **`sync.Map`**: Thread-safe map optimized for append-only or disjoint key read-write patterns.

---

## 2. Common Concurrency Pitfalls & Race Conditions

### Race Conditions
A race condition occurs when two or more concurrent processes access shared memory, and at least one access is a **write**, without proper synchronization.

```go
// ❌ Dangerous: Data Race on counter
type Counter struct {
    value int
}

func (c *Counter) Increment() {
    c.value++ // Read -> Modify -> Write (NOT Atomic!)
}
```

**Detection**: Run tests/builds with `-race` flag: `go test -race ./...`

```go
// ✅ Thread-Safe: Using sync/atomic
import "sync/atomic"

type Counter struct {
    value atomic.Int64
}

func (c *Counter) Increment() {
    c.value.Add(1)
}

func (c *Counter) Value() int64 {
    return c.value.Load()
}
```

### Deadlocks
A deadlock occurs when concurrent processes wait on each other in a circular chain, holding resources that others need.

**The 4 Coffman Conditions for Deadlocks**:
1. *Mutual Exclusion*: Resource cannot be shared.
2. *Hold and Wait*: Process holds a resource while waiting for another.
3. *No Preemption*: Resource can only be released voluntarily.
4. *Circular Wait*: Cycle of dependencies ($P_1 \rightarrow P_2 \rightarrow P_1$).

**Prevention**:
- Always acquire locks in a strict, uniform global order.
- Use `context.WithTimeout` or channel select timeouts to avoid blocking indefinitely.

---

## 3. LLD Pattern: Thread-Safe Worker Pool in Go

A Worker Pool limits the maximum number of concurrent tasks executing, avoiding CPU/memory starvation.

```go
package concurrency

import (
	"context"
	"fmt"
	"sync"
	"time"
)

type Task func(ctx context.Context) error

type WorkerPool struct {
	numWorkers int
	taskQueue  chan Task
	wg         sync.WaitGroup
}

func NewWorkerPool(numWorkers int, queueSize int) *WorkerPool {
	return &WorkerPool{
		numWorkers: numWorkers,
		taskQueue:  make(chan Task, queueSize),
	}
}

func (wp *WorkerPool) Start(ctx context.Context) {
	for i := 1; i <= wp.numWorkers; i++ {
		wp.wg.Add(1)
		go wp.worker(ctx, i)
	}
}

func (wp *WorkerPool) worker(ctx context.Context, workerID int) {
	defer wp.wg.Done()

	for {
		select {
		case <-ctx.Done():
			return
		case task, ok := <-wp.taskQueue:
			if !ok {
				return // Channel closed
			}
			if err := task(ctx); err != nil {
				fmt.Printf("[Worker %d] Task error: %v\n", workerID, err)
			}
		}
	}
}

func (wp *WorkerPool) Submit(task Task) bool {
	select {
	case wp.taskQueue <- task:
		return true
	default:
		return false // Queue is full (backpressure)
	}
}

func (wp *WorkerPool) Stop() {
	close(wp.taskQueue)
	wp.wg.Wait()
}
```

---

## 4. LLD Pattern: Thread-Safe In-Memory Cache with TTL & Eviction

```go
package cache

import (
	"sync"
	"time"
)

type item struct {
	value      any
	expiration int64
}

type MemoryCache struct {
	mu    sync.RWMutex
	items map[string]item
}

func NewMemoryCache(cleanupInterval time.Duration) *MemoryCache {
	c := &MemoryCache{
		items: make(map[string]item),
	}
	go c.startJanitor(cleanupInterval)
	return c
}

func (c *MemoryCache) Set(key string, val any, ttl time.Duration) {
	c.mu.Lock()
	defer c.mu.Unlock()

	var exp int64
	if ttl > 0 {
		exp = time.Now().Add(ttl).UnixNano()
	}

	c.items[key] = item{
		value:      val,
		expiration: exp,
	}
}

func (c *MemoryCache) Get(key string) (any, bool) {
	c.mu.RLock()
	item, found := c.items[key]
	c.mu.RUnlock()

	if !found {
		return nil, false
	}

	if item.expiration > 0 && time.Now().UnixNano() > item.expiration {
		return nil, false
	}

	return item.value, true
}

func (c *MemoryCache) startJanitor(interval time.Duration) {
	ticker := time.NewTicker(interval)
	for range ticker.C {
		c.mu.Lock()
		now := time.Now().UnixNano()
		for k, v := range c.items {
			if v.expiration > 0 && now > v.expiration {
				delete(c.items, k)
			}
		}
		c.mu.Unlock()
	}
}
```

---

## 5. Interview Questions & Model Answers

**Q1: What is the difference between concurrency and parallelism?**
**Answer**: 
*Concurrency* is about structure; it is the composition of independently executing processes (managing multiple things at once). *Parallelism* is about execution; it is executing multiple things simultaneously on separate physical CPU cores. In Go, goroutines allow you to write concurrent programs; if multiple CPU cores are available, the Go scheduler executes those goroutines in parallel.

**Q2: How do you prevent Goroutine leaks?**
**Answer**:
A goroutine leak occurs when a goroutine is launched but blocks indefinitely on a channel read/write, lock acquisition, or network call, preventing GC cleanup.
To prevent leaks:
1. Always use `context.WithTimeout` or `context.WithCancel` for IO/channel calls.
2. Ensure buffered channels have adequate capacity if workers write and exit.
3. Use `select` with `case <-ctx.Done(): return` to allow goroutines to exit when parent contexts cancel.

---

## 6. Checklist
- [ ] Understand Mutex vs RWMutex vs Atomic operations
- [ ] Can write a thread-safe worker pool from memory
- [ ] Understand Channel semantics (buffered vs unbuffered vs closed)
- [ ] Know how to run `go test -race` to catch data races
