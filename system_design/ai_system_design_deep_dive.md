# AI System Design — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go / Python + Kafka + Redis + Postgres + vLLM / OpenAI  
> **Goal**: Production-grade AI System Architecture proficiency for technical interviews

---

### AI System Design - Complete Interview Guide

#### 1. Overview
- **What is it and why is it important for SDE-1?** AI System Design focuses on architecting scalable, reliable, and cost-effective backend systems powered by LLMs and machine learning models. For an SDE-1 candidate, system design interviews test your ability to design robust wrapper services around non-deterministic, high-latency, and expensive AI models while maintaining traditional backend SLA guarantees (availability, latency, security).
- **Where does it fit in a modern backend system?** AI services span across API Gateways, Streaming Server-Sent Events (SSE) interfaces, Async Task Queues (Kafka/RabbitMQ), Vector Storage (pgvector/Qdrant), Guardrail Proxy Firewalls, and Multi-Tier Caching layers.

---

#### 2. Core Concepts (Must Know)

**Time-to-First-Token (TTFT) vs. Inter-Token Latency (ITL)**
- **Definition:** TTFT is the time taken from request submission until the first token streams back to the user. ITL is the time delay between subsequent tokens.
- **Why it matters for interviews:** LLMs can take 3-10 seconds for full outputs. Optimizing for low TTFT via streaming (SSE) drastically improves perceived latency.
- **Simple Example:** Aiming for TTFT < 500ms and ITL < 50ms in user-facing chat apps.

**Multi-Tier Prompt Caching (Exact vs. Semantic Caching)**
- **Definition:** Exact Caching matches identical prompt strings (SHA-256 in Redis). Semantic Caching matches queries with similar vector embeddings.
- **Why it matters for interviews:** Saves up to 40% of LLM API costs and reduces latency from seconds down to <10ms for repeated/similar questions.
- **Simple Example:** Checking Redis vector index for queries with Cosine Similarity > 0.95 before invoking OpenAI.

**Guardrails & Safety Proxies**
- **Definition:** Gateway components that scan incoming prompts (Pre-Guardrail) and outgoing responses (Post-Guardrail) for PII leaks, jailbreaks, and toxicity.
- **Why it matters for interviews:** Essential for enterprise security; prevents prompt injections and regulatory compliance violations.
- **Simple Example:** Passing text through a lightweight local regex/BERT proxy before forwarding to the main LLM.

**Async Queue Decoupling (Batching & Asynchronous Processing)**
- **Definition:** Moving long-running LLM calls out of synchronous HTTP request handlers and into background message queues.
- **Why it matters for interviews:** Prevents web server worker thread starvation when thousands of requests wait 10+ seconds for LLM outputs.
- **Simple Example:** Producer writes prompt job to Kafka; background worker pool executes LLM call and pushes result to WebSocket/Postgres.

**LLM Router & Fallback Topology**
- **Definition:** An intelligent backend gateway that routes prompts to different models based on complexity, cost, and rate limits.
- **Why it matters for interviews:** Prevents total outages when a primary model provider (e.g., OpenAI) degrades, while optimizing cost.
- **Simple Example:** Route simple queries to GPT-4o-mini / Llama-3-8B ($), complex code tasks to Claude 3.5 Sonnet ($$$).

---

#### 3. Advanced Concepts (Should Know)

**Speculative Decoding**
- **Definition:** Using a small, fast "draft model" to generate candidate tokens quickly, which are then validated in a single parallel step by a larger "target model".
- **Why it matters:** Increases inference speed by 2x-3x without losing any output quality of the target model.
- **Simple Example:** Small 1B model drafts 5 tokens -> Big 70B model checks all 5 tokens in 1 forward pass.

**Continuous Batching (vLLM / TensorRT-LLM Architecture)**
- **Definition:** An inference engine technique where iteration-level scheduling inserts new requests into running batches as soon as completed sequences finish.
- **Why it matters:** Increases GPU utilization from 20% to 90%+, dramatically reducing self-hosted inference cost.
- **Simple Example:** PagedAttention + Continuous Batching in vLLM handling 100+ concurrent requests on a single GPU.

**Rate Limiting & Token Bucket Algorithms for LLMs**
- **Definition:** Rate limiting based on **Tokens-Per-Minute (TPM)** and **Requests-Per-Minute (RPM)** simultaneously.
- **Why it matters:** Traditional HTTP rate limiters only count requests, failing to prevent token-budget quota exhaustion.
- **Simple Example:** Tracking total tokens (`prompt_tokens + max_completion_tokens`) in Redis sliding-window limiters.

---

#### 4. System Design Integration

```
[ Client UI ] ──(SSE/HTTP)──► [ API Gateway / Rate Limiter ]
                                      │
                                 (Check Cache)
                                      ▼
                             [ Redis Semantic Cache ] ──(Hit: <10ms)──► Return
                                      │ (Miss)
                                      ▼
                            [ Pre-Guardrail Proxy ] ──(Scans PII/Jailbreak)
                                      │
                                      ▼
                            [ LLM Router Engine ]
                                /     |     \
                       (Fast)  /      |      \ (Fallback)
                              ▼       ▼       ▼
                        [Llama-3]  [GPT-4o]  [Claude-3.5]
                              │       │       │
                              └───────┼───────┘
                                      │
                                      ▼
                           [ Post-Guardrail Proxy ]
                                      │
                                      ▼
                             [ Vector DB / RAG ]
```

- **Key trade-offs to discuss:**
  - *Latency vs Cost*: GPT-4o delivers top quality but costs 10x more and has higher latency than fine-tuned smaller models (Llama-3-8B).
  - *Self-Hosted vs API*: Self-hosted vLLM gives data privacy and lower cost at high scale, but requires complex Kubernetes GPU infrastructure.
- **Components to include in production:**
  - **API Gateway & TPM Rate Limiter**: Manages JWT auth, rate limits (RPM & TPM).
  - **Semantic Cache**: Redis Stack with vector index module.
  - **Asynchronous Task Workers**: Celery / Kafka / Asynq for long-running non-interactive jobs.
  - **Observability Stack**: OpenTelemetry + LangSmith / Helicone for tracking cost, latency, and token metrics.

---

#### 5. Common Interview Questions

**Q1: Design a high-throughput, low-latency AI Chatbot Backend capable of handling 10,000 concurrent users.**
**Answer**:
To support 10,000 concurrent users without server crash or latency spikes, we must decouple the web server from LLM processing and stream responses. First, the entry point uses an API Gateway with an HTTP Rate Limiter configured for both Requests-Per-Minute (RPM) and Tokens-Per-Minute (TPM) using Redis sliding-window counters.

Requests pass through a **Semantic Caching Layer** (Redis with Vector Search). If an incoming query has Cosine Similarity > 0.95 to a previously answered question, we immediately return the cached response, serving ~20% of traffic in <10ms without hitting the LLM.

For cache misses, the connection is upgraded to **Server-Sent Events (SSE)**. The backend pushes the prompt into an asynchronous event stream connected to an inference engine pool (vLLM running on Kubernetes with GPU auto-scaling). vLLM uses Continuous Batching and PagedAttention to maximize GPU throughput. Tokens are streamed back to the client chunk-by-chunk, achieving a Time-To-First-Token (TTFT) under 400ms. If the primary LLM engine experiences high error rates, a Circuit Breaker automatically fails over to a secondary cloud LLM provider (e.g., Anthropic API).

**Q2: How do you handle Rate Limiting and Token Management for an LLM-based API?**
**Answer**:
Traditional rate limiting only counts request frequency (RPM), which fails for LLM APIs because a single request with a 30,000-token prompt consumes vastly more resources than 10 requests with 50-token prompts. Therefore, we must implement a **Dual Token-Bucket Algorithm** tracking both **RPM** and **Tokens-Per-Minute (TPM)**.

Before dispatching an HTTP request to the LLM, the backend middleware calculates the estimated cost: `estimated_tokens = len(tiktoken.encode(prompt)) + requested_max_tokens`. Using Redis Lua scripts, we check if the user's current sliding-window token bucket has enough capacity. If `current_tpm + estimated_tokens > tpm_limit`, the request is rejected immediately with `429 Too Many Requests` and a `Retry-After` header.

After the LLM completes generation, the backend reads the *actual* token count returned by the LLM response metadata (`usage.total_tokens`). The Redis bucket is then adjusted for the difference between estimated and actual usage, ensuring accurate tracking.

**Q3: How do you implement Fallbacks and Circuit Breakers when depending on external LLM APIs?**
**Answer**:
External LLM APIs suffer from transient latency spikes, rate limits, and service degradations. To ensure 99.9% uptime, we implement an **LLM Gateway Router with Circuit Breakers**.

We wrap API client instances using a circuit breaker pattern (e.g., `sony/gobreaker` in Go). The circuit breaker tracks error rates over a 1-minute rolling window. If error rates exceed 15% or average latency exceeds 5 seconds, the circuit opens (`OPEN` state).

When the circuit is OPEN, the router automatically redirects traffic to a fallback model strategy:
1. **Primary**: OpenAI `gpt-4o`
2. **Fallback 1**: Anthropic `claude-3-5-sonnet` (Cross-provider fallback)
3. **Fallback 2**: Self-hosted vLLM cluster running `llama-3-70b` (On-premise safety net)
4. **Fallback 3**: Static error message / cached degraded response

The circuit remains OPEN for 30 seconds before sending half-open trial requests (`HALF-OPEN`). Once trial requests succeed, the primary route is restored automatically.

---

#### 6. Production Best Practices

| Best Practice | Why | Implementation |
| :--- | :--- | :--- |
| **Server-Sent Events (SSE)** | Lower perceived latency than blocking HTTP requests. | Use SSE (`text/event-stream`) in Go/FastAPI to stream tokens instantly. |
| **Semantic Caching** | Cuts LLM API costs by up to 40% and speeds up response times. | Use Redis Vector Search to cache prompt embeddings with similarity threshold 0.95. |
| **Telemetry & Cost Tracking** | Unmonitored LLM usage leads to unexpected cloud bills. | Record `prompt_tokens` and `completion_tokens` per user/tenant in Prometheus / OpenTelemetry. |

---

#### 7. Common Pitfalls

| Pitfall | Cause | Solution |
| :--- | :--- | :--- |
| **HTTP Timeout Crashes** | Standard HTTP clients timeout after 10-30s while waiting for long LLM responses. | Use streaming (SSE) or decouple execution into async background queues (Kafka/Celery). |
| **Prompt Injection Exploits** | User input injected directly into system prompts overrides rules. | Sanitize input and wrap user prompts in explicit XML delimiter tags (`<user_input>...</user_input>`). |

---

#### 8. Hands-On Practice
- **Task 1**: Build an API Gateway in Go/Python that implements SSE streaming from OpenAI/Anthropic with an automatic timeout and fallback provider.
- **Task 2**: Write a Redis-backed TPM & RPM rate limiter middleware that inspects prompt token length using `tiktoken`.
- **Task 3**: Create a Semantic Cache module using Python and Redis Vector Search that checks for cached responses before calling an LLM.

---

#### 9. Checklist

### 🧠 Concepts — Can You Explain Without Notes?
- [ ] Time-to-First-Token (TTFT) vs Inter-Token Latency (ITL)
- [ ] Multi-tier prompt caching (Exact vs Semantic)
- [ ] TPM (Tokens-Per-Minute) vs RPM Rate Limiting
- [ ] Pre-Guardrails vs Post-Guardrails architecture
- [ ] Circuit breakers & Multi-LLM fallback topologies
- [ ] Speculative decoding and Continuous Batching (vLLM)

### 💻 Labs — Have You Actually Run These?
- [ ] Implemented an SSE streaming API with circuit breaker fallbacks
- [ ] Built a Redis TPM sliding-window rate limiter
- [ ] Set up a Redis semantic prompt cache

---

#### 10. Resources
- **Recommended reading:** 
  - *vLLM Paper: Efficient Memory Management for Large Language Model Serving with PagedAttention*
  - *OpenAI Production Best Practices & Cost Optimization Guide*
  - *LangSmith / Helicone System Architecture Engineering Blogs*
- **Practice project ideas:** 
  - An open-source LLM Gateway proxy in Go that provides unified API formatting, automatic retries, TPM rate-limiting, and semantic caching for OpenAI, Anthropic, and Ollama.
