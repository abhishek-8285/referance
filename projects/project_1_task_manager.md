# Project 1: Task Manager API (Go)

**Phase:** 2 (Weeks 5-10)
**Primary Technologies:** Go, Gin, PostgreSQL, sqlc, Docker
**Goal:** Build a production-ready, high-performance REST API using Hexagonal Architecture.

## System Requirements

1. **User Management:**
   - Users can register with an email and password.
   - Passwords must be hashed (bcrypt).
   - Users can log in to receive a JWT token.

2. **Task Management (Protected Routes):**
   - Users can Create, Read, Update, and Delete (CRUD) tasks.
   - A task belongs to the user who created it (Users cannot see/edit other users' tasks).
   - A task has a Title, Description, Status (Pending, In Progress, Completed), and DueDate.
   - Users can fetch a paginated list of their tasks.
   - Users can filter tasks by Status.

3. **Architecture & Standards:**
   - **Hexagonal Architecture (Ports & Adapters):** Handlers do not contain business logic. Services do not contain SQL or HTTP logic. Repositories handle DB interactions.
   - **Database:** PostgreSQL.
   - **Data Access:** Use `sqlc` to generate type-safe Go code from raw SQL queries. Do not use an ORM (like GORM).
   - **Configuration:** Use `viper` to load configuration from a `.env` file or environment variables.
   - **Logging:** Use `slog` (standard library structured logging).
   - **Middleware:** Implement Recovery (panic handling), Logging, and Auth (JWT validation) middlewares.

4. **Testing & QA:**
   - 80%+ test coverage.
   - Unit tests for the Service layer using mocked Repositories (`uber-go/mock`).
   - Integration tests for the Repository layer using `Testcontainers-go` and a real PostgreSQL container.
   - Table-driven tests must be used extensively.

5. **Deployment:**
   - Provide a multi-stage `Dockerfile`.
   - Provide a `docker-compose.yml` that spins up both PostgreSQL and the API.
   - Provide a `Makefile` with commands for: `build`, `test`, `run`, `migrate-up`, `migrate-down`, `sqlc-generate`.

## Acceptance Criteria
- [ ] `go run cmd/server/main.go` starts the server on port 8080.
- [ ] `make test` passes all tests and reports coverage.
- [ ] The API responds gracefully with proper HTTP status codes (e.g., 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Internal Server Error).
- [ ] `docker-compose up` successfully boots the database and the API without manual intervention.
