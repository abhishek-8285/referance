# RAG (Retrieval-Augmented Generation) — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go / Python + pgvector + Cohere / OpenAI  
> **Goal**: Production-grade RAG engineering proficiency for technical interviews

---

### RAG (Retrieval-Augmented Generation) - Complete Interview Guide

#### 1. Overview
- **What is it and why is it important for SDE-1?** Retrieval-Augmented Generation (RAG) is a pattern that connects external data stores (databases, internal docs, knowledge bases) to an LLM context window at runtime. For an SDE-1 backend engineer, RAG is the most common real-world application of AI engineering, requiring strong database, search, and system architecture skills without requiring low-level ML model training.
- **Where does it fit in a modern backend system?** RAG operates between the client HTTP API and the LLM provider. The backend takes a user prompt, retrieves relevant domain knowledge from a vector/relational database, constructs a augmented prompt with retrieved context, and sends it to the LLM to generate a grounded response.

---

#### 2. Core Concepts (Must Know)

**Chunking Strategies**
- **Definition:** The process of splitting large documents into smaller text segments (chunks) before embedding and storing them.
- **Why it matters for interviews:** Chunk size directly affects search recall and prompt budget; too small loses context, too large dilutes embedding quality and wastes tokens.
- **Simple Example:** `RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)` in Python to keep paragraphs together with overlap for boundary context.

**Text Embeddings**
- **Definition:** High-dimensional vector representations of text where semantically similar phrases are located close together in vector space.
- **Why it matters for interviews:** You must select the right model (e.g., OpenAI `text-embedding-3-small`, Cohere v3) based on dimensionality (1536 vs 768) and latency/cost requirements.
- **Simple Example:** Converting `"How to set up DB connections"` into `[0.012, -0.045, ..., 0.891]` (1536 float32 values).

**Vector Indexing (HNSW & IVF)**
- **Definition:** Data structures used inside vector databases to perform Approximate Nearest Neighbor (ANN) search instead of brute-force $O(N)$ scanning.
- **Why it matters for interviews:** Standard B-Trees fail on vectors; knowing HNSW (Hierarchical Navigable Small World) graph indexing vs IVF (Inverted File Index) is essential for scaling vector search.
- **Simple Example:** `CREATE INDEX ON items USING hnsw (embedding vector_cosine_ops);` in PostgreSQL using `pgvector`.

**Similarity Metrics (Cosine vs. Euclidean vs. Inner Product)**
- **Definition:** Mathematical formulas used to measure distance/similarity between two vectors in high-dimensional space.
- **Why it matters for interviews:** You must match the metric used during index creation with the metric your embedding model was trained on (e.g., Cosine for normalized vectors).
- **Simple Example:** Cosine distance measures angle ($\theta \in [0, 2]$ in `pgvector`), whereas Inner Product (`<=>`) is faster for normalized embeddings.

**Vector Databases (pgvector vs Dedicated Vector DBs)**
- **Definition:** Specialized storage engines optimized for indexing, querying, and storing high-dimensional vector data alongside metadata.
- **Why it matters for interviews:** SDE-1s should know when to use existing Postgres (`pgvector`) vs dedicated vector databases (Pinecone, Qdrant, Milvus).
- **Simple Example:** Using `pgvector` in Go via `pgx` keeps ACID compliance and transactional data in the same DB instance.

**Hybrid Search (Sparse + Dense)**
- **Definition:** Combining keyword-based search (BM25 / Full-Text Search) with semantic vector search (Dense Embeddings) to retrieve context.
- **Why it matters for interviews:** Pure vector search fails on exact keyword matches (e.g., order IDs, product part numbers `SKU-9942`); Hybrid search solves this.
- **Simple Example:** Executing both `tsvector` query and `<->` vector search in PostgreSQL and combining results via Reciprocal Rank Fusion (RRF).

**Reranking (Cross-Encoders)**
- **Definition:** A second-stage model that takes the top-N retrieved candidate chunks and scores their exact semantic relevance to the prompt using full self-attention.
- **Why it matters for interviews:** Bi-encoder embeddings are fast for initial retrieval (top 50), but a Cross-Encoder Reranker (Cohere Rerank) yields far higher precision for the top 5 sent to the LLM.
- **Simple Example:** `cohere_client.rerank(query=prompt, documents=top_50_chunks, top_n=5)` in Python.

---

#### 3. Advanced Concepts (Should Know)

**Parent Document Retriever**
- **Definition:** A retrieval technique where small text chunks are embedded for accurate vector search, but their larger parent document (or parent section) is returned to the LLM context.
- **Why it matters:** Solves the granularity dilemma: small chunks embed better, but large context chunks give the LLM better answers.
- **Simple Example:** Search hits a 100-token chunk, but backend retrieves the 1000-token parent document ID stored in Redis/Postgres before prompt assembly.

**HyDE (Hypothetical Document Embeddings)**
- **Definition:** An approach where an LLM generates a hypothetical answer to a user query first, and that generated answer is embedded to retrieve actual documents.
- **Why it matters:** Queries and documents often look different (question vs answer format); embedding an answer matches answer-like text in the vector database much better.
- **Simple Example:** Query: `"Fix error 500 in pgx"` -> HyDE LLM generates fake error stack -> Embed fake stack -> Retrieve exact docs matching stack traces.

**RAG Triad Evaluation (Faithfulness, Answer Relevance, Context Relevance)**
- **Definition:** An automated framework (Ragas/TruLens) for evaluating RAG pipelines without human labelers.
- **Why it matters:** Gives quantitative metrics to test chunking/embedding changes in CI/CD before deploying to production.
- **Simple Example:** Measuring *Faithfulness* = (number of claims in LLM output supported by context) / (total claims in LLM output).

---

#### 4. System Design Integration
- **How does this fit into a system design interview?** RAG is often the core architecture in "Design a Company Knowledge Base" or "Design a Code Assistant". It requires an Ingestion Pipeline (batch/event-driven) and a Retrieval & Generation Pipeline (real-time HTTP/SSE).
- **Key trade-offs to discuss:**
  - *Ingestion Speed vs Query Precision*: Overlapping small chunks + Reranking increases storage and retrieval latency but delivers vastly better answers.
  - *pgvector vs Dedicated Vector DB*: `pgvector` simplifies operational overhead and maintains ACID joins; dedicated DBs (Qdrant) scale better for >100M 1536-dim vectors.
- **Components to include in production:**
  - **Document Ingestion Worker:** Kafka / RabbitMQ + Celery processing pipeline for chunking and embedding documents asynchronously.
  - **Hybrid Search Engine:** PostgreSQL with `pgvector` and `tsvector` indexes.
  - **Reranking Microservice:** Fast, GPU-accelerated or API-based Cross-Encoder service.
  - **LLM Gateway:** Handles streaming (SSE), rate-limiting, and prompt templating.

---

#### 5. Common Interview Questions

**Q1: How do you prevent hallucination in a RAG system?**
**Answer**:
Preventing hallucination requires engineering controls across retrieval, prompting, and post-processing. First, in prompt engineering, we must enforce strict grounding rules using system prompts (e.g., *"Answer the question ONLY using the provided context. If the answer cannot be found in the context, explicitly state 'I do not have enough information'"*). Setting `temperature=0.0` ensures greedy, deterministic token sampling without creative variance.

Second, retrieval quality is paramount—garbage in, garbage out. Implementing Hybrid Search (BM25 + Dense Embeddings) and a second-stage Cross-Encoder Reranker ensures the top retrieved chunks are actually relevant. If the maximum similarity score of all retrieved chunks falls below a predefined threshold (e.g., Cosine similarity < 0.7), the backend should short-circuit immediately and return a fallback message without calling the LLM at all.

Finally, in production, we can run automated guardrails (like Llama Guard or Ragas Faithfulness checks) as a post-generation step. If the output contains facts not present in the retrieved context payload, the response is rejected or flagged.

**Q2: Explain how Hybrid Search works and why pure vector search is often insufficient in production.**
**Answer**:
Pure vector search relies on dense embeddings, which represent overall semantic meaning but often fail at exact keyword matches, specific technical jargon, part numbers, or rare proper nouns (e.g., searching for `error code ERR_9921_X` or `user_id_8814`). Embeddings blur distinct character combinations into continuous floating-point vectors, leading to low similarity scores for exact alphanumeric strings.

Hybrid Search solves this by running two parallel queries: a **Sparse Search** (using BM25 / TF-IDF or PostgreSQL `tsvector` full-text search) for exact keyword precision, and a **Dense Search** (using vector embeddings and HNSW indexes) for conceptual understanding. 

The backend merges results from both queries using an algorithm like **Reciprocal Rank Fusion (RRF)**. RRF calculates a combined rank score for each document based on its relative position in both result sets using the formula $RRF\_Score(d) = \sum \frac{1}{k + r(d)}$. The top re-ranked documents from this combined pool are then passed to the LLM, capturing both semantic context and exact keyword matches.

**Q3: How would you optimize chunking strategy for long unstructured technical documents vs FAQ data?**
**Answer**:
Chunking strategies must align with document layout and query intent. For **long unstructured technical documents** (e.g., API documentation, manuals), a **Recursive Character Chunking** approach with a sliding window (e.g., 500 tokens with 50-token overlap) or **Document Structure Chunking** (splitting on Markdown headers `#`, `##`) works best. Overlap is critical to prevent losing context across boundary lines. Additionally, utilizing a **Parent Document Retriever** pattern allows us to index small 200-token sub-chunks for accurate vector retrieval, but retrieve the full 1000-token parent section to feed the LLM.

For **FAQ data**, standard chunking is completely counterproductive because splitting a Q&A pair destroys the context. Instead, we use **Semantic Entity Chunking** or **Question-Answer Pair Indexing**. We treat each Q&A item as a single discrete document. To optimize vector search, we embed *only the Question string* (or generate hypothetical user questions), but store the full Answer as the payload payload. When a user prompt matches the indexed question vector, the associated complete answer is retrieved directly.

---

#### 6. Production Best Practices

| Best Practice | Why | Implementation |
| :--- | :--- | :--- |
| **Async Document Ingestion** | Embedding generation and chunking are slow HTTP/CPU ops that block API threads. | Offload document uploads to a background queue (e.g., Kafka / Asynq / Celery) with status callbacks. |
| **Reciprocal Rank Fusion (RRF)** | Merges dense vector and sparse keyword search scores without needing weight calibration. | Implement RRF algorithm in Go/Python to combine `tsvector` and `pgvector` rank arrays. |
| **Reranking Top Candidates** | Bi-encoder vector search is fast for top-50, but Cross-Encoders are much more accurate for top-5. | Send top 50 vector search candidates to Cohere Rerank API before assembling the final LLM prompt context. |

---

#### 7. Common Pitfalls

| Pitfall | Cause | Solution |
| :--- | :--- | :--- |
| **The "Lost in the Middle" Problem** | LLMs pay high attention to the beginning and end of long prompts, ignoring text in the middle. | Put the most relevant retrieved chunks at the very beginning and very end of the context prompt block. |
| **Vector Index Staleness** | Deleting/updating DB records without updating vector embeddings in `pgvector`. | Enforce transactional updates or DB triggers to delete/re-index embeddings when rows change. |

---

#### 8. Hands-On Practice
- **Task 1**: Set up a PostgreSQL database with `pgvector`, insert 500 chunked text embeddings, and write a Go/Python script to perform HNSW Cosine Similarity search.
- **Task 2**: Implement a Hybrid Search endpoint using PostgreSQL full-text search (`to_tsquery`) and `pgvector` (`<=>`), and combine the results using Reciprocal Rank Fusion (RRF) in code.
- **Task 3**: Write a Python script using `Cohere Rerank` or a local HuggingFace Cross-Encoder model to take 20 raw search results and return the top 3 most relevant context snippets.

---

#### 9. Checklist

### 🧠 Concepts — Can You Explain Without Notes?
- [ ] Chunking strategies (Recursive, Markdown, Overlap)
- [ ] Vector Indexing (HNSW vs IVF)
- [ ] Similarity metrics (Cosine vs Inner Product vs Euclidean)
- [ ] Hybrid Search (BM25 + Vector) and Reciprocal Rank Fusion (RRF)
- [ ] Reranking (Bi-Encoders vs Cross-Encoders)
- [ ] Advanced RAG patterns (Parent Document Retrieval, HyDE)

### 💻 Labs — Have You Actually Run These?
- [ ] Created a `pgvector` HNSW index in Postgres
- [ ] Implemented a Hybrid Search query in Go/Python
- [ ] Ran a Reranker model over candidate search results

---

#### 10. Resources
- **Recommended reading:** 
  - *Pinecone Learning Center: All About Vector Databases & HNSW*
  - *LangChain Documentation on Parent Document Retriever & HyDE*
  - *PostgreSQL pgvector Official Repository and Indexing Docs*
- **Practice project ideas:** 
  - A documentation assistant CLI in Go that ingests a GitHub repo's `.md` files into `pgvector` and lets you ask questions with grounded answers.
  - A FastAPI service that accepts PDF uploads, runs async background chunking/embedding, and exposes a hybrid-search + Cohere reranked Q&A endpoint.
