# Go 1.22 / 1.23 Features & Modern Backend Practices — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go 1.22+, Go 1.23+, `net/http`, `Testcontainers`, `uber-go/mock`  
> **Goal**: Modern Go language features and production testing patterns for technical interviews

---

## 1. Critical Go 1.22 & Go 1.23 Language Updates

### 1.1 `for` Loop Variable Scoping Fix (Go 1.22+)
**Old Behavior (Pre-1.22)**: Loop variables were shared across iterations, leading to famous goroutine closure bugs.
**New Behavior (Go 1.22+)**: Each iteration creates a **new instance** of the loop variable. No more `v := v` workarounds needed!

```go
// Go 1.22+ automatically creates a distinct 'v' per iteration!
values := []int{1, 2, 3}
for _, v := range values {
    go func() {
        fmt.Println(v) // Safely prints 1, 2, 3 in non-deterministic order (No race condition!)
    }()
}
```

### 1.2 Range Over Integers (Go 1.22+)
```go
// Clean loop from 0 to 9 without boilerplate
for i := range 10 {
    fmt.Println(i)
}
```

### 1.3 Iterators & `iter` Package (Go 1.23+)
Go 1.23 introduces standardized pull and push iterator types: `iter.Seq` and `iter.Seq2`.

```go
package main

import (
	"fmt"
	"iter"
)

// Custom iterator function returning an iter.Seq2[K, V]
func Backward[T any](s []T) iter.Seq2[int, T] {
	return func(yield func(int, T) bool) {
		for i := len(s) - 1; i >= 0; i-- {
			if !yield(i, s[i]) {
				return // Consumer stopped the loop early
			}
		}
	}
}

func main() {
	items := []string{"apple", "banana", "cherry"}
	for i, item := range Backward(items) {
		fmt.Printf("%d: %s\n", i, item)
	}
}
```

### 1.4 `net/http` Enhanced Routing (Go 1.22+)
The standard library `http.ServeMux` now natively supports HTTP methods (`GET`, `POST`) and wildcard path parameters, eliminating the strict need for external routers like `chi` or `gorilla/mux` for basic services!

```go
mux := http.NewServeMux()

// Method matching + Path parameters natively supported!
mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
    userID := r.PathValue("id")
    fmt.Fprintf(w, "User ID: %s", userID)
})

mux.HandleFunc("POST /tasks", createTaskHandler)
```

---

## 2. Production HTTP Server Hardening

Never use default `http.ListenAndServe(":8080", nil)` in production! Default servers lack timeouts, exposing your application to Slowloris Denial of Service (DoS) attacks.

```go
package main

import (
	"context"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
		w.Write([]byte(`{"status":"ok"}`))
	})

	server := &http.Server{
		Addr:         ":8080",
		Handler:      mux,
		ReadTimeout:  5 * time.Second,  // Max duration for reading full request (headers + body)
		WriteTimeout: 10 * time.Second, // Max duration before timing out writes of response
		IdleTimeout:  120 * time.Second,// Max amount of time to wait for next request when keep-alives are enabled
	}

	// Graceful Shutdown Channel
	shutdownComplete := make(chan struct{})
	go func() {
		sigint := make(chan os.Signal, 1)
		signal.Notify(sigint, os.Interrupt, syscall.SIGTERM)
		<-sigint

		// Shutdown with deadline
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()

		if err := server.Shutdown(ctx); err != nil {
			log.Printf("HTTP server Shutdown error: %v", err)
		}
		close(shutdownComplete)
	}()

	if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
		log.Fatalf("HTTP server ListenAndServe error: %v", err)
	}

	<-shutdownComplete
	log.Println("Server gracefully stopped")
}
```

---

## 3. Advanced Go Testing Patterns

### 3.1 Unit Testing Handlers with `net/http/httptest`

```go
func TestHealthCheckHandler(t *testing.T) {
    req, err := http.NewRequest("GET", "/health", nil)
    if err != nil {
        t.Fatal(err)
    }

    rr := httptest.NewRecorder()
    handler := http.HandlerFunc(HealthCheckHandler)

    handler.ServeHTTP(rr, req)

    if status := rr.Code; status != http.StatusOK {
        t.Errorf("handler returned wrong status code: got %v want %v", status, http.StatusOK)
    }

    expected := `{"status":"ok"}`
    if rr.Body.String() != expected {
        t.Errorf("handler returned unexpected body: got %v want %v", rr.Body.String(), expected)
    }
}
```

### 3.2 Integration Testing with `Testcontainers-go`

Testcontainers allows running real PostgreSQL or Redis instances inside ephemeral Docker containers during integration tests.

```go
// Example concept for Integration Test with PostgreSQL Testcontainer
func TestPostgresRepository(t *testing.T) {
    ctx := context.Background()
    
    // Spawns real PostgreSQL container dynamically
    pgContainer, err := postgres.RunContainer(ctx,
        testcontainers.WithImage("postgres:16-alpine"),
        postgres.WithDatabase("testdb"),
        postgres.WithUsername("user"),
        postgres.WithPassword("password"),
    )
    if err != nil {
        t.Fatal(err)
    }
    defer func() {
        if err := pgContainer.Terminate(ctx); err != nil {
            t.Fatalf("failed to terminate container: %s", err)
        }
	}()

    connStr, _ := pgContainer.ConnectionString(ctx, "sslmode=disable")
    
    // Connect with pgxpool and run actual DB tests!
}
```

---

## 4. Checklist
- [ ] Understand Go 1.22 loop variable scoping fix
- [ ] Know Go 1.22 `net/http` routing enhancements (`GET /users/{id}`)
- [ ] Understand HTTP Server timeouts (`ReadTimeout`, `WriteTimeout`, `IdleTimeout`)
- [ ] Can write tests using `httptest.ResponseRecorder`
