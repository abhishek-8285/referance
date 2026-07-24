# Prometheus Metrics & Observability in Go — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go, Prometheus (`github.com/prometheus/client_golang`)  
> **Goal**: Metric types, HTTP middleware instrumentation, and production observability

---

## 1. The 4 Golden Signals & Metric Types

- **Counter**: Value only goes up (or resets to 0 on restart). Used for tracking total requests, error counts, completed jobs.
- **Gauge**: Value goes up and down. Used for memory usage, active concurrent requests, CPU utilization.
- **Histogram**: Samples observations into configurable buckets and provides sum/count. Used for measuring request latencies or payload sizes.
- **Summary**: Similar to histogram, but calculates configurable quantiles over a sliding time window.

---

## 2. Instrumenting HTTP Middleware in Go

```go
package observability

import (
	"net/http"
	"strconv"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
	// Counter: Total HTTP requests processed
	httpRequestsTotal = promauto.NewCounterVec(
		prometheus.CounterOpts{
			Name: "http_requests_total",
			Help: "Total number of HTTP requests processed by status code and method.",
		},
		[]string{"method", "path", "status"},
	)

	// Histogram: Response latency distribution
	httpRequestDurationSeconds = promauto.NewHistogramVec(
		prometheus.HistogramOpts{
			Name:    "http_request_duration_seconds",
			Help:    "Histogram of response latency for HTTP requests.",
			Buckets: prometheus.DefBuckets, // DefBuckets: .005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10
		},
		[]string{"method", "path"},
	)
)

type statusResponseWriter struct {
	http.ResponseWriter
	statusCode int
}

func (w *statusResponseWriter) WriteHeader(code int) {
	w.statusCode = code
	w.ResponseWriter.WriteHeader(code)
}

func PrometheusMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		sw := &statusResponseWriter{ResponseWriter: w, statusCode: http.StatusOK}

		next.ServeHTTP(sw, r)

		duration := time.Since(start).Seconds()
		path := r.URL.Path

		httpRequestsTotal.WithLabelValues(r.Method, path, strconv.Itoa(sw.statusCode)).Inc()
		httpRequestDurationSeconds.WithLabelValues(r.Method, path).Observe(duration)
	})
}

// Register metrics endpoint in main.go
func ExposeMetrics(mux *http.ServeMux) {
	mux.Handle("/metrics", promhttp.Handler())
}
```

---

## 3. Checklist
- [ ] Understand Counter vs Gauge vs Histogram vs Summary
- [ ] Know how to build a Prometheus middleware for HTTP latency and status codes
- [ ] Understand how Prometheus scrapes metrics from the `/metrics` endpoint
