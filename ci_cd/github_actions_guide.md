# CI/CD Pipelines & GitHub Actions — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: GitHub Actions, Docker, Go / Python, golangci-lint, Trivy  
> **Goal**: Production-grade CI/CD and deployment automation proficiency for technical interviews

---

## 1. Overview of CI/CD for Backend Engineers

- **Continuous Integration (CI)**: Automatically building, linting, and running automated unit/integration tests whenever code is pushed or a Pull Request is opened.
- **Continuous Deployment / Delivery (CD)**: Automatically building Docker container images, running security vulnerability scans, and deploying verified code artifacts to staging/production environments.

---

## 2. Production GitHub Actions Pipeline (`ci-cd.yml`)

Here is a complete, production-grade `.github/workflows/ci-cd.yml` pipeline for a Go backend microservice:

```yaml
name: Production CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  # --------------------------------------------------------
  # JOB 1: Code Quality, Linting & Unit Tests
  # --------------------------------------------------------
  test-and-lint:
    name: Code Linting & Unit Testing
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.23'
          cache: true

      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: v1.60.0

      - name: Run Unit Tests with Race Detector
        run: |
          go test -v -race -coverprofile=coverage.out ./...

      - name: Upload Coverage Report
        uses: actions/upload-artifact@v4
        with:
          name: code-coverage
          path: coverage.out

  # --------------------------------------------------------
  # JOB 2: Docker Build & Security Vulnerability Scanning
  # --------------------------------------------------------
  build-and-scan:
    name: Build Docker Image & Security Scan
    needs: test-and-lint
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Local Docker Image
        uses: docker/build-push-action@v5
        with:
          context: .
          load: true
          tags: my-app:test-${{ github.sha }}

      - name: Run Trivy Vulnerability Scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'my-app:test-${{ github.sha }}'
          format: 'table'
          exit-code: '1' # Fail pipeline if HIGH/CRITICAL vulnerabilities found
          ignore-unfixed: true
          severity: 'CRITICAL,HIGH'

  # --------------------------------------------------------
  # JOB 3: Push Image to Registry & Deploy (Main Branch Only)
  # --------------------------------------------------------
  deploy:
    name: Deploy to Production
    needs: build-and-scan
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and Push Production Image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/my-app:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/my-app:${{ github.sha }}

      - name: Deploy to Server via SSH
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            docker pull ${{ secrets.DOCKERHUB_USERNAME }}/my-app:latest
            docker stop my-app || true
            docker rm my-app || true
            docker run -d --name my-app --restart always -p 8080:8080 ${{ secrets.DOCKERHUB_USERNAME }}/my-app:latest
```

---

## 3. Production Dockerfile Multi-Stage Build

A minimal, secure Dockerfile for Go that reduces image size from ~1GB down to ~15MB using multi-stage builds and unprivileged user accounts:

```dockerfile
# Stage 1: Build stage
FROM golang:1.23-alpine AS builder

WORKDIR /app

# Install dependencies first for Docker layer caching
COPY go.mod go.sum ./
RUN go mod download

COPY . .

# Build statically linked binary with CGO disabled
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o server ./cmd/server

# Stage 2: Minimal final runtime stage
FROM alpine:3.20

RUN apk --no-cache add ca-certificates tzdata

# Create non-root user for security
RUN adduser -D -g '' appuser
USER appuser

WORKDIR /app
COPY --from=builder /app/server .

EXPOSE 8080

ENTRYPOINT ["./server"]
```

---

## 4. Key Interview Questions & Answers

**Q1: What is multi-stage Docker building and why is it essential in CI/CD?**
**Answer**: Multi-stage builds allow you to use a large image containing compilers, build tools, and SDKs (like `golang:1.23`) during the build phase, and then copy *only* the compiled static binary into a tiny, unprivileged runtime image (like `alpine` or `scratch`). This reduces image size from 1GB+ down to ~15MB, drastically speeds up deployment transfer times, and minimizes the security attack surface by removing compilers and shell utilities from production.

**Q2: How do you handle secrets safely in CI/CD pipelines?**
**Answer**: Secrets (API keys, DB credentials, SSH keys) must **never** be committed to source control or hardcoded in Dockerfiles/YAMLs. In GitHub Actions, secrets are stored encrypted in **GitHub Actions Secrets** (`${{ secrets.DOCKERHUB_TOKEN }}`). At runtime, they are injected as environment variables. In Kubernetes/Docker deployments, secrets are mounted into containers at runtime via K8s Secrets or cloud secret managers (AWS Secrets Manager / HashiCorp Vault).

---

## 5. Checklist
- [ ] Understand Multi-Stage Docker builds
- [ ] Know how to run unit tests with `-race` in CI
- [ ] Understand security vulnerability scanning (Trivy)
- [ ] Can write a GitHub Actions workflow YAML from scratch
