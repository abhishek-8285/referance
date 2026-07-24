# LLM Fundamentals — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go / Python  
> **Goal**: Production-grade LLM integration proficiency for technical interviews

---

## 1. Overview
- **What is it and why is it important for SDE-1?** Large Language Models (LLMs) are deep learning models trained on massive text datasets to predict the next token. For an SDE-1 backend engineer, understanding LLMs is no longer restricted to ML engineers. You are expected to know how to integrate them reliably, handle their high latency, manage token limits, and orchestrate API calls (e.g., using OpenAI, Anthropic, or local open-source models).
- **Where does it fit in a modern backend system?** LLMs sit behind API gateways as external dependencies or internal GPU-hosted services. Backend engineers wrap them in orchestration logic, build Retrieval-Augmented Generation (RAG) pipelines linking them to vector databases (like `pgvector`), and implement streaming mechanisms (SSE/WebSockets) to deliver responsive user experiences.

---

## 2. Core Concepts (Must Know)

### Transformers
- **Definition:** The foundational neural network architecture for LLMs that processes entire sequences in parallel using self-attention, rather than sequentially.
- **Why it matters:** It explains why LLMs have fixed context windows and why sequence length drastically affects memory and compute.
- **Example:** In a Go/Python backend, you don't build transformers from scratch, but you must validate that a user's input fits within the transformer's maximum context limit before executing an API call.

### Tokens & Tokenization
- **Definition:** The fundamental units of text processing. A token is typically a sub-word (e.g., ~4 characters in English) rather than a whole word.
- **Why it matters:** Pricing, latency, and context limits are entirely based on token counts, not characters or bytes.
- **Example:** `len(tiktoken.encode("Hello World"))` in Python is used to count tokens and calculate API costs before dispatching a request.

### Self-Attention
- **Definition:** The mechanism that allows the model to weigh the importance of every word in the context relative to every other word.
- **Why it matters:** Compute scales quadratically ($O(N^2)$) with sequence length. Doubling the prompt length quadruples the processing cost and time.
- **Example:** When generating a summary, attention helps the model link a pronoun ("it") in paragraph 3 back to a noun ("database") in paragraph 1.

### KV Cache (Key-Value Cache)
- **Definition:** An optimization that stores the computed Keys and Values from previous tokens in attention layers so they don't have to be recomputed for every new generated token.
- **Why it matters:** It shifts the bottleneck of LLM generation from compute-bound to memory-bound. SDE-1s must understand that long context windows eat up massive GPU VRAM on inference servers.
- **Example:** Like memoization in DSA, the KV cache saves previous states (O(1) lookup) instead of re-calculating the entire sequence tree for every new word.

### Sampling (Temperature & Top-p)
- **Definition:** Parameters that control the randomness of the model's output distribution. Temperature scales logits, while Top-p truncates the distribution tail.
- **Why it matters:** You must configure these based on the use case. Deterministic tasks (code generation, JSON extraction) need Temperature=0. Creative tasks need Temperature=0.7+.
- **Example:** `client.chat.completions.create(model="gpt-4", temperature=0.0)` for predictable JSON responses in a Python backend.

---

## 3. Advanced Concepts (Should Know)

### GQA (Grouped-Query Attention)
- **Definition:** A variant of attention where multiple Query heads share a single Key and Value head, reducing the size of the KV Cache.
- **Why it matters:** It significantly reduces the memory footprint during inference, allowing larger batch sizes and higher throughput on the server.
- **Example:** Llama-3 uses GQA, which is why it runs much faster and uses less VRAM on a backend inference server than standard Multi-Head Attention models.

### RoPE (Rotary Position Embedding)
- **Definition:** A method to inject positional information into tokens by rotating their vector representations, natively supporting relative positions.
- **Why it matters:** It enables models to extrapolate to sequence lengths longer than they were explicitly trained on.
- **Example:** When you send a 32K token document to an LLM, RoPE helps the model understand that word 31,000 and word 31,005 are exactly 5 positions apart, keeping the context intact.

### MoE (Mixture of Experts)
- **Definition:** An architecture where the model is divided into specialized "experts" (sub-networks). A router selectively activates only a few experts (e.g., 2 out of 8) per token.
- **Why it matters:** It drastically increases the parameter count (capacity) without increasing the compute (latency) per token.
- **Example:** Mixtral 8x7B has 47B parameters but runs at the speed of a 12B parameter model because it only uses ~12B active parameters per forward pass.

---

## 4. System Design Integration

- **How does this fit into a system design interview?** SDE-1s are often asked to design LLM wrappers, chatbots, or RAG systems. The LLM should be treated as an external, high-latency, unreliable API. 
- **Key trade-offs to discuss:**
  - *Streaming vs. Blocking*: Blocking waits for the full response (high latency). Streaming (Server-Sent Events) gives immediate visual feedback (low Time-To-First-Token).
  - *Managed API (OpenAI) vs. Self-Hosted (vLLM)*: Managed is easier but has privacy/cost constraints. Self-hosted requires GPU orchestration but is cheaper at a massive scale.
- **Components to include in production:**
  - **Rate Limiter / Circuit Breaker:** Protect against API quotas and provider outages.
  - **Async Task Queue:** (e.g., Celery/Kafka) for long-running LLM batch jobs.
  - **Vector Database:** (e.g., pgvector, Pinecone) for semantic search/RAG.
  - **Prompt Cache:** (e.g., Redis) to cache exact-match or semantic-match responses.

---

## 5. Common Interview Questions

**Q1: How would you handle high latency when integrating an LLM into a user-facing backend application?**

**Answer**: First, I would decouple the LLM call from the main HTTP request thread if the user doesn't need the answer immediately, using an async worker queue like Kafka, Asynq (Go), or Celery. If it is a real-time chat interface, I would implement Server-Sent Events (SSE) or WebSockets to stream tokens to the frontend as they are generated, optimizing for Time-To-First-Token (TTFT) rather than total response time. 

Additionally, I would implement a caching layer using Redis for exact prompt matches. If acceptable for the product, I could also implement semantic caching (using embeddings) to return cached answers for queries that are conceptually identical but worded differently. Finally, I would ensure strict timeouts and circuit breakers are in place so the backend doesn't run out of worker threads if the LLM provider degrades.

**Q2: Explain the difference between compute-bound and memory-bound phases in LLM inference.**

**Answer**: LLM inference has two distinct phases: the "Prefill" phase and the "Decode" (generation) phase. During the Prefill phase, the model processes the entire input prompt in parallel to compute the initial KV Cache. This phase is heavily compute-bound (matrix multiplications) and scales quadratically with prompt length.

The Decode phase generates tokens one by one auto-regressively. Because it relies on the KV Cache from previous steps, it processes very little new math per token but must load massive amounts of KV Cache data from GPU memory (VRAM) into the GPU cores for every single step. Therefore, token generation is severely memory-bandwidth bound. This is why techniques like GQA are critical—they shrink the KV Cache, reducing memory I/O and speeding up generation.

**Q3: If your application uses an LLM to extract JSON data from user text, how do you guarantee reliability?**

**Answer**: Because LLMs are non-deterministic, relying on them for strict schema outputs requires engineering safeguards. First, I would set the `temperature` to 0.0 to ensure the most deterministic and greedy token selection. I would also leverage provider-specific features like OpenAI's "JSON Mode" or "Structured Outputs," which force the API to conform to a provided JSON schema.

On the backend code side, I would treat the LLM response as untrusted user input. In Go, I would `json.Unmarshal` into a strict struct. In Python, I would use Pydantic for rigorous schema validation. If parsing fails, I would implement an automatic retry mechanism—often passing the error message back to the LLM so it can correct its own formatting mistake before returning a final error to the user.

---

## 6. Production Best Practices

| Best Practice | Why | Implementation |
| :--- | :--- | :--- |
| **Circuit Breakers** | LLM APIs frequently rate-limit or experience downtime. | Wrap LLM HTTP calls in a circuit breaker (e.g., `sony/gobreaker` in Go). |
| **Token Tracking** | LLMs charge per token. Unbounded inputs cause massive cost blowouts. | Use a library like `tiktoken` to count and truncate tokens *before* sending the API request. |
| **Structured Outputs** | Hallucinated JSON keys or markdown blocks will crash downstream backend logic. | Set Temperature=0, prompt clearly, and use Pydantic (Python) or strict Structs (Go) for validation. |

---

## 7. Common Pitfalls

| Pitfall | Cause | Solution |
| :--- | :--- | :--- |
| **Context Window Overflow** | Injecting too many RAG documents into the prompt dynamically. | Calculate max tokens allowed. Slice or summarize retrieved documents to fit securely within limits. |
| **Thread Starvation** | Blocking HTTP handlers while waiting 30 seconds for an LLM response. | Use async queues (Celery/Asynq) or streaming (SSE) to free up web server threads. |

---

## 8. Hands-On Practice

- **Task 1**: Build a simple Go (or Python FastAPI) endpoint that accepts a prompt, calls the OpenAI/Anthropic API, and streams the response back to the client using Server-Sent Events (SSE).
- **Task 2**: Write a middleware that counts the tokens of an incoming request body and rejects it with a `422 Unprocessable Entity` if it exceeds a hardcoded budget limit (e.g., 1000 tokens).
- **Task 3**: Implement a RAG fallback. Query a local `pgvector` database, inject the result into a prompt, and force the LLM to return the summary strictly as a validated JSON object.

---

## 9. Checklist

### 🧠 Concepts — Can You Explain Without Notes?
- [ ] Transformers, Attention, and KV Cache
- [ ] Tokenization and limits
- [ ] GQA, RoPE, and MoE concepts
- [ ] The difference between compute-bound and memory-bound inference
- [ ] How to enforce strict JSON schemas on non-deterministic LLMs

### 💻 Labs — Have You Actually Run These?
- [ ] Built an API that successfully streams an LLM response via SSE
- [ ] Counted tokens programmatically using `tiktoken`
- [ ] Extracted JSON data using Temperature 0.0 + Schema enforcement

---

## 10. Resources

- **Recommended reading:** 
  - *The Illustrated Transformer* by Jay Alammar 
  - OpenAI API Documentation on Streaming and Structured Outputs 
  - Anthropic's Prompt Engineering Interactive Tutorial
- **Practice project ideas:** 
  - A CLI tool in Go that chats with local models (via Ollama) using streaming. 
  - A Python FastAPI service that takes a URL, scrapes the text, and extracts structured metadata (Author, Date, Summary) into a Postgres database.
