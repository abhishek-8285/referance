# Project 3: Scalable URL Shortener (System Design & AWS)

**Phase:** 4 (Weeks 17-20)
**Primary Technologies:** System Design, AWS, Terraform, Go
**Goal:** Design a scalable system on paper, build a prototype, and deploy it to AWS using Infrastructure as Code (IaC).

## System Requirements

1. **System Design Document (The Blueprint):**
   - Write a formal System Design document outlining a highly available URL Shortener (like Bitly).
   - **Functional Requirements:** Generate a short URL, redirect a short URL to a long URL, and track click analytics.
   - **Non-Functional Requirements:** Highly available, low latency for redirects, capable of handling 10,000 writes/sec and 100,000 reads/sec.
   - Include API Specifications and Database Schema.
   - Detail the Shortening Algorithm (e.g., Base62 encoding, Key Generation Service).
   - Provide a system architecture diagram.

2. **Prototype Implementation (Go):**
   - Build a lightweight Go microservice that implements the core shortening and redirect logic.
   - Use Redis as the primary data store for fast redirects.
   - Expose both REST and gRPC endpoints for the core service.

3. **Infrastructure as Code (Terraform):**
   - Write Terraform configurations to deploy the infrastructure to AWS.
   - Provision a custom VPC with public and private subnets.
   - Provision an EC2 instance or ECS cluster to host the Go service.
   - Provision an AWS ElastiCache (Redis) instance for the data layer.
   - Use AWS IAM to ensure the compute resources have least-privilege access.

4. **Observability (OpenTelemetry):**
   - Instrument the Go prototype with OpenTelemetry.
   - Ensure distributed traces are generated when a request comes in, hits the application, hits Redis, and responds.

## Acceptance Criteria
- [ ] A written System Design document that can withstand a mock interview scenario.
- [ ] Terraform successfully applies (`terraform apply`) and provisions the required AWS resources without manual console clicks.
- [ ] The Go service runs in AWS and successfully shortens URLs and handles redirects under simulated load (using a tool like `k6`).
