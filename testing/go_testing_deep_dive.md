# Advanced Go Testing Patterns — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go `testing`, `httptest`, `Testcontainers-go`, `uber-go/mock`  
> **Goal**: Production-grade unit, integration, and mock testing proficiency for technical interviews

---

## 1. Unit Testing & Table-Driven Tests in Go

Table-driven tests are the idiomatic standard in Go for testing multiple input/output scenarios cleanly.

```go
package service

import (
	"testing"
)

func Add(a, b int) int {
	return a + b
}

func TestAdd(t *testing.T) {
	tests := []struct {
		name     string
		a        int
		b        int
		expected int
	}{
		{name: "positive numbers", a: 2, b: 3, expected: 5},
		{name: "negative numbers", a: -1, b: -4, expected: -5},
		{name: "zero value", a: 0, b: 5, expected: 5},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := Add(tt.a, tt.b)
			if got != tt.expected {
				t.Errorf("Add(%d, %d) = %d; want %d", tt.a, tt.b, got, tt.expected)
			}
		})
	}
}
```

---

## 2. Testing HTTP Handlers with `net/http/httptest`

`httptest.ResponseRecorder` isolates HTTP handlers without opening real network sockets.

```go
package handler

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"
)

func UserHandler(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	_ = json.NewEncoder(w).Encode(map[string]string{"name": "Alice"})
}

func TestUserHandler(t *testing.T) {
	req := httptest.NewRequest(http.MethodGet, "/user", nil)
	w := httptest.NewRecorder()

	UserHandler(w, req)

	res := w.Result()
	defer res.Body.Close()

	if res.StatusCode != http.StatusOK {
		t.Errorf("expected status 200, got %d", res.StatusCode)
	}

	var body map[string]string
	if err := json.NewDecoder(res.Body).Decode(&body); err != nil {
		t.Fatalf("failed to decode response: %v", err)
	}

	if body["name"] != "Alice" {
		t.Errorf("expected name Alice, got %s", body["name"])
	}
}
```

---

## 3. Interface Mocking with `uber-go/mock` (gomock)

Using interfaces allows dependency injection and mock generation for isolated unit testing.

```go
// Generate mock using command: gomock -source=user_service.go -destination=mock_user_service.go -package=service

type UserRepository interface {
    GetUserByID(ctx context.Context, id string) (*User, error)
}

// In service_test.go:
func TestGetUser_Success(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()

    mockRepo := NewMockUserRepository(ctrl)
    svc := NewUserService(mockRepo)

    expectedUser := &User{ID: "123", Name: "Bob"}
    
    // Set expectations
    mockRepo.EXPECT().
        GetUserByID(gomock.Any(), "123").
        Return(expectedUser, nil).
        Times(1)

    user, err := svc.GetUser(context.Background(), "123")
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }

    if user.Name != "Bob" {
        t.Errorf("expected Bob, got %s", user.Name)
    }
}
```

---

## 4. Integration Testing with `Testcontainers-go` (Real Postgres)

Testcontainers programmatically spins up real Docker containers for integration tests.

```go
package repository_test

import (
	"context"
	"testing"

	"github.com/testcontainers/testcontainers-go"
	"github.com/testcontainers/testcontainers-go/modules/postgres"
)

func TestPostgresIntegration(t *testing.T) {
	ctx := context.Background()

	pgContainer, err := postgres.RunContainer(ctx,
		testcontainers.WithImage("postgres:16-alpine"),
		postgres.WithDatabase("testdb"),
		postgres.WithUsername("postgres"),
		postgres.WithPassword("secret"),
	)
	if err != nil {
		t.Fatalf("failed to start container: %v", err)
	}

	t.Cleanup(func() {
		if err := pgContainer.Terminate(ctx); err != nil {
			t.Fatalf("failed to terminate container: %v", err)
		}
	})

	connStr, err := pgContainer.ConnectionString(ctx, "sslmode=disable")
	if err != nil {
		t.Fatalf("failed to get connection string: %v", err)
	}

	// Now connect pgxpool to connStr and execute real SQL integration assertions!
	_ = connStr
}
```

---

## 5. Test Suite Setup with `TestMain` & Coverage Profiling

```go
// Main test entrypoint for global setup/teardown
func TestMain(m *testing.M) {
    // 1. Setup DB connection / seed fixtures
    setup()

    // 2. Run all tests
    code := m.Run()

    // 3. Teardown resources
    teardown()

    os.Exit(code)
}
```

### Coverage Commands
```bash
# Run tests with race detection and generate coverage profile
go test -v -race -coverprofile=coverage.out ./...

# View coverage breakdown in browser
go tool cover -html=coverage.out
```

---

## 6. Checklist
- [ ] Master table-driven test syntax in Go
- [ ] Know how to test HTTP handlers using `httptest.ResponseRecorder`
- [ ] Understand interface mocking with `uber-go/mock`
- [ ] Know how to spin up Postgres/Redis using `Testcontainers-go`
- [ ] Can run `go test -coverprofile=coverage.out` and view html reports
