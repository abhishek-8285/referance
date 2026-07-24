# Go Module Management & HTTP Client Hardening — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go 1.22+, `go.mod`, `net/http`  
> **Goal**: Go module resolution, private package management, and production HTTP client hardening

---

## 1. Go Module Internals & Commands

### `go.mod` and `go.sum` Architecture
- `go.mod`: Defines the module path and direct/indirect dependency version requirements.
- `go.sum`: Stores cryptographic hashes (SHA-256) of specific module version contents to guarantee tamper-proof builds.

### Key Module Directives
```go
module github.com/myorg/myapp

go 1.23

require (
    github.com/gin-gonic/gin v1.9.1
)

// Replace a remote dependency with a local directory path for debugging
replace github.com/myorg/sharedlib => ../sharedlib

// Exclude buggy dependency version
exclude github.com/buggy/pkg v1.0.0
```

### Private Module Configuration
To fetch private enterprise repositories (e.g., GitHub Enterprise or private GitLab):

```bash
# Tell Go toolchain to bypass public checksum database & proxy for company domains
export GOPRIVATE=github.com/mycompany/*,gitlab.internal.com/*

# Download dependencies safely
go mod tidy
```

### Go Workspaces (`go.work` - Go 1.18+)
Allows multi-module local development without modifying individual `go.mod` files.

```bash
go work init ./service-a ./service-b
```

---

## 2. Production HTTP Client Hardening

Default `http.Client{}` has **NO timeout**, meaning a slow remote API can hang your server goroutines forever.

```go
package client

import (
	"context"
	"fmt"
	"net"
	"net/http"
	"time"
)

func NewProductionHTTPClient() *http.Client {
	// Custom Transport with Connection Pooling
	transport := &http.Transport{
		Proxy: http.ProxyFromEnvironment,
		DialContext: (&net.Dialer{
			Timeout:   5 * time.Second,  // Connection establishment timeout
			KeepAlive: 30 * time.Second, // TCP keep-alive interval
		}).DialContext,
		MaxIdleConns:        100,               // Total idle connections across all hosts
		MaxIdleConnsPerHost: 10,                // Max idle connections to a single host
		IdleConnTimeout:     90 * time.Second,  // Max time an idle connection is kept alive
		TLSHandshakeTimeout: 5 * time.Second,   // TLS handshake deadline
	}

	return &http.Client{
		Transport: transport,
		Timeout:   10 * time.Second, // Overall request deadline (connection + body read)
	}
}

func FetchDataWithContext(ctx context.Context, client *http.Client, url string) error {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return fmt.Errorf("failed to create request: %w", err)
	}

	resp, err := client.Do(req)
	if err != nil {
		return fmt.Errorf("request failed: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("unexpected status code: %d", resp.StatusCode)
	}

	return nil
}
```

---

## 3. Checklist
- [ ] Understand `go.mod` vs `go.sum` security hashes
- [ ] Know how to configure `GOPRIVATE` for enterprise Go setups
- [ ] Know why `http.DefaultClient` is dangerous in production
- [ ] Can configure custom `http.Transport` connection pools
