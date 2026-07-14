# Project 4: Java E-Commerce API (Spring Boot)

**Phase:** 6 (Weeks 23-28)
**Primary Technologies:** Java 21, Spring Boot 3, Spring Data JPA, Spring Security, PostgreSQL, GraalVM
**Goal:** Build a production-grade enterprise application demonstrating mastery of the Java ecosystem.

## System Requirements

1. **Domain Model & Database (PostgreSQL):**
   - Implement a complex domain model featuring `Users`, `Products`, `Orders`, and `OrderItems`.
   - Use Spring Data JPA (Hibernate) to map the entities.
   - Demonstrate proper handling of relationships (One-to-Many, Many-to-Many) ensuring you use `LAZY` fetching.
   - Proactively fix N+1 query problems using `@EntityGraph` or `JOIN FETCH` queries.
   - Use Flyway or Liquibase for database migrations.

2. **Spring Security (OAuth2/JWT):**
   - Implement a Resource Server using Spring Security 6.
   - Secure endpoints using Role-Based Access Control (RBAC). For example, only an `ADMIN` can create a `Product`, but any `USER` can create an `Order`.
   - Implement Stateless session management using JWTs.

3. **Concurrency (Java 21 Virtual Threads):**
   - Enable Project Loom (Virtual Threads) in Spring Boot 3.2+.
   - Simulate an external API call (e.g., verifying a payment or calculating shipping) using `CompletableFuture` running on Virtual Threads to demonstrate high-throughput non-blocking I/O.

4. **Spring AI / RAG Integration (Bonus Trend):**
   - Implement a Product Recommendation or Chat endpoint using Spring AI or LangChain4j.
   - The endpoint should take a user's prompt ("I want a cheap laptop for programming") and return a formatted response based on the products existing in your local database.

5. **Performance & Deployment:**
   - Use GraalVM to compile your Spring Boot application Ahead-Of-Time (AOT) into a Native Image.
   - Provide a Dockerfile that builds and runs the native image.
   - Verify the Native Image startup time is significantly lower (milliseconds) compared to the standard JVM startup.

6. **Testing:**
   - Write Unit tests using JUnit 5 and Mockito.
   - Write Integration tests using `@SpringBootTest` and Testcontainers for PostgreSQL.

## Acceptance Criteria
- [ ] End-to-end CRUD flows for Users, Products, and Orders function securely via HTTP requests.
- [ ] JPA logs show no N+1 query patterns when fetching a list of Orders with their OrderItems.
- [ ] Testcontainers boots up a real Postgres DB, runs all integration tests, and tears it down successfully.
- [ ] The Docker container running the GraalVM Native Image boots in under 500ms.
