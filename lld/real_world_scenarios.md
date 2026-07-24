# Low-Level Design (LLD): Real-World Scenarios — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go / Python  
> **Goal**: Mastering Object-Oriented & Interface-driven Low-Level System Designs for interviews

---

## 1. Scenario 1: In-Memory Token Bucket Rate Limiter

### Requirements
- Limit requests per client (e.g., `user_id` or `IP`).
- Capacity $N$ tokens, refill rate $R$ tokens/sec.
- Thread-safe and low-overhead.

```go
package ratelimiter

import (
	"sync"
	"time"
)

type TokenBucket struct {
	capacity   float64
	tokens     float64
	refillRate float64 // tokens per second
	lastRefill time.Time
	mu         sync.Mutex
}

type RateLimiter struct {
	buckets map[string]*TokenBucket
	mu      sync.RWMutex
	rate    float64
	cap     float64
}

func NewRateLimiter(rate float64, capacity float64) *RateLimiter {
	return &RateLimiter{
		buckets: make(map[string]*TokenBucket),
		rate:    rate,
		cap:     capacity,
	}
}

func (rl *RateLimiter) Allow(clientID string) bool {
	rl.mu.RLock()
	bucket, exists := rl.buckets[clientID]
	rl.mu.RUnlock()

	if !exists {
		rl.mu.Lock()
		// Double-check lock pattern
		bucket, exists = rl.buckets[clientID]
		if !exists {
			bucket = &TokenBucket{
				capacity:   rl.cap,
				tokens:     rl.cap,
				refillRate: rl.rate,
				lastRefill: time.Now(),
			}
			rl.buckets[clientID] = bucket
		}
		rl.mu.Unlock()
	}

	return bucket.consume(1)
}

func (tb *TokenBucket) consume(tokens float64) bool {
	tb.mu.Lock()
	defer tb.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(tb.lastRefill).Seconds()
	tb.lastRefill = now

	// Refill tokens based on elapsed time
	tb.tokens += elapsed * tb.refillRate
	if tb.tokens > tb.capacity {
		tb.tokens = tb.capacity
	}

	if tb.tokens >= tokens {
		tb.tokens -= tokens
		return true
	}

	return false
}
```

---

## 2. Scenario 2: In-Memory Pub/Sub Message Bus

### Requirements
- Publish messages to named topics.
- Subscribe handler functions to topics.
- Support async non-blocking dispatch.

```go
package pubsub

import (
	"sync"
)

type Message struct {
	Topic   string
	Payload any
}

type Handler func(msg Message)

type PubSub struct {
	mu          sync.RWMutex
	subscribers map[string][]Handler
}

func NewPubSub() *PubSub {
	return &PubSub{
		subscribers: make(map[string][]Handler),
	}
}

func (ps *PubSub) Subscribe(topic string, handler Handler) {
	ps.mu.Lock()
	defer ps.mu.Unlock()
	ps.subscribers[topic] = append(ps.subscribers[topic], handler)
}

func (ps *PubSub) Publish(topic string, payload any) {
	ps.mu.RLock()
	handlers, exists := ps.subscribers[topic]
	ps.mu.RUnlock()

	if !exists {
		return
	}

	msg := Message{Topic: topic, Payload: payload}

	// Dispatch concurrently to subscribers
	for _, handler := range handlers {
		h := handler
		go h(msg)
	}
}
```

---

## 3. Scenario 3: Parking Lot Low-Level Design

### Core Domain Entities & Interfaces

```go
package parkinglot

import (
	"fmt"
	"sync"
	"time"
)

type VehicleType string

const (
	Motorcycle VehicleType = "MOTORCYCLE"
	Car        VehicleType = "CAR"
	Truck      VehicleType = "TRUCK"
)

type Vehicle interface {
	GetType() VehicleType
	GetLicensePlate() string
}

type BaseVehicle struct {
	LicensePlate string
	Type         VehicleType
}

func (v *BaseVehicle) GetType() VehicleType       { return v.Type }
func (v *BaseVehicle) GetLicensePlate() string   { return v.LicensePlate }

type ParkingSpot struct {
	ID          int
	Type        VehicleType
	IsOccupied  bool
	ParkedVehicle Vehicle
	mu          sync.Mutex
}

func (s *ParkingSpot) Park(v Vehicle) bool {
	s.mu.Lock()
	defer s.mu.Unlock()

	if s.IsOccupied || s.Type != v.GetType() {
		return false
	}

	s.IsOccupied = true
	s.ParkedVehicle = v
	return true
}

func (s *ParkingSpot) Unpark() Vehicle {
	s.mu.Lock()
	defer s.mu.Unlock()

	if !s.IsOccupied {
		return nil
	}

	v := s.ParkedVehicle
	s.ParkedVehicle = nil
	s.IsOccupied = false
	return v
}

type Ticket struct {
	ID        string
	SpotID    int
	Vehicle   Vehicle
	EntryTime time.Time
}

type ParkingLot struct {
	spots map[int]*ParkingSpot
	mu    sync.RWMutex
}

func NewParkingLot(numSpots int) *ParkingLot {
	pl := &ParkingLot{
		spots: make(map[int]*ParkingSpot),
	}
	for i := 1; i <= numSpots; i++ {
		vt := Car
		if i%5 == 0 {
			vt = Truck
		} else if i%3 == 0 {
			vt = Motorcycle
		}
		pl.spots[i] = &ParkingSpot{ID: i, Type: vt}
	}
	return pl
}

func (pl *ParkingLot) ParkVehicle(v Vehicle) (*Ticket, error) {
	pl.mu.RLock()
	defer pl.mu.RUnlock()

	for _, spot := range pl.spots {
		if spot.Park(v) {
			return &Ticket{
				ID:        fmt.Sprintf("TICK-%d-%d", spot.ID, time.Now().Unix()),
				SpotID:    spot.ID,
				Vehicle:   v,
				EntryTime: time.Now(),
			}, nil
		}
	}

	return nil, fmt.Errorf("no available spots for vehicle type %s", v.GetType())
}
```

---

## 4. Checklist for LLD Interviews

- [ ] Identify core domain entities and relationships first (OOP / Struct Composition).
- [ ] Define interfaces to allow loose coupling and easy mocking.
- [ ] Explicitly handle Thread Safety (`sync.Mutex`, `sync.RWMutex`, atomic counters).
- [ ] Discuss time and space complexity ($O(1)$ lookup vs $O(N)$ scanning).
- [ ] Handle error edge cases gracefully (no available spots, nil values, capacity bounds).
