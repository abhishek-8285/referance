# Embeddings & Vector Databases — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go / Python + pgvector + Qdrant / Pinecone  
> **Goal**: Production-grade Vector Storage & Search engineering proficiency for technical interviews

---

### Embeddings & Vector Databases - Complete Interview Guide

#### 1. Overview
- **What is it and why is it important for SDE-1?** Embeddings convert unstructured data (text, images, audio) into dense numerical vectors that capture semantic meaning. Vector Databases store and index these vectors to support $O(\log N)$ semantic similarity search. For an SDE-1 backend engineer, understanding vector databases is critical for building search engines, recommendation systems, and RAG pipelines at scale.
- **Where does it fit in a modern backend system?** Vector databases act as primary or secondary data stores alongside relational/document databases. Backend services generate embeddings via external model APIs or local microservices, write the vectors + metadata payload into the database, and execute k-NN (k-Nearest Neighbors) queries during user searches.

---

#### 2. Core Concepts (Must Know)

**Dense vs. Sparse Embeddings**
- **Definition:** Dense vectors have continuous float values across all dimensions (e.g., 1536 floats from OpenAI). Sparse vectors have high dimensions (e.g., 30,000+) but mostly zeros (e.g., BM25 term frequencies).
- **Why it matters for interviews:** Dense vectors capture conceptual meaning ("cat" $\approx$ "feline"), whereas sparse vectors capture exact keyword matches.
- **Simple Example:** `[0.12, -0.44, 0.89]` (Dense) vs `{term_idx_442: 1.5, term_idx_8819: 0.8}` (Sparse).

**Distance Metrics (Cosine, Inner Product, Euclidean)**
- **Definition:** Formulas to compute mathematical closeness between two $N$-dimensional vectors.
  - **Cosine Similarity:** Measures the angle between vectors (ignores magnitude).
  - **Dot / Inner Product:** Measures angle + magnitude (fastest if vectors are normalized).
  - **Euclidean (L2) Distance:** Measures straight-line spatial distance.
- **Why it matters for interviews:** Choosing the wrong metric breaks search accuracy; normalized vectors should always use Dot Product for maximum performance.
- **Simple Example:** In `pgvector`: `<=>` is Cosine distance, `<->` is L2 distance, `<#>` is Negative Inner Product.

**Approximate Nearest Neighbor (ANN) Search**
- **Definition:** Algorithms that sacrifice 100% exact accuracy to return $\sim 95-99\%$ accurate nearest neighbors in $O(\log N)$ time rather than scanning every vector ($O(N)$).
- **Why it matters for interviews:** Exact k-NN scanning millions of 1536-dimensional vectors causes CPU/memory collapse. ANN is mandatory in production.
- **Simple Example:** Searching 1,000,000 vectors takes 500ms with exact k-NN, but only 2ms with HNSW ANN search.

**HNSW (Hierarchical Navigable Small World)**
- **Definition:** A graph-based ANN index structure built with multi-layer graphs where top layers allow long-range jumps and bottom layers perform fine-grained searches.
- **Why it matters for interviews:** HNSW is the gold standard for high-throughput, high-recall vector search (used in `pgvector`, Qdrant, Pinecone).
- **Simple Example:** `CREATE INDEX ON items USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);`

**IVF (Inverted File Index)**
- **Definition:** A cluster-based ANN index that partitions vector space into Voronoi cells using k-means clustering and searches only neighboring cells.
- **Why it matters for interviews:** IVF uses significantly less memory than HNSW during index construction, but requires a pre-built training set of vectors.
- **Simple Example:** `CREATE INDEX ON items USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);`

**Metadata Filtering (Pre-filtering vs Post-filtering)**
- **Definition:** Restricting vector searches based on relational data (e.g., `WHERE tenant_id = 'org_123' AND created_at > '2024-01-01'`).
- **Why it matters for interviews:** Pre-filtering can cause index graph disconnection; post-filtering can return 0 results if filters discard top vector matches. Modern vector DBs use **Single-Stage Filtering**.
- **Simple Example:** Efficiently filtering tenant data without performing full-table scans.

---

#### 3. Advanced Concepts (Should Know)

**Quantization (Scalar & Product Quantization - SQ / PQ)**
- **Definition:** Compression techniques that convert 32-bit floating-point vector dimensions into 8-bit integers (SQ8) or compact byte codes (PQ).
- **Why it matters:** Reduces VRAM/RAM consumption by 4x-16x, allowing billions of vectors to fit in memory with minimal recall loss (~1-2%).
- **Simple Example:** Converting 1536 `float32` (6 KB per vector) down to 1536 `int8` (1.5 KB per vector).

**Multi-Vector Embeddings (ColBERT / Late Interaction)**
- **Definition:** Storing multiple vector tokens per document instead of a single pooled vector, allowing fine-grained token-to-token similarity comparisons.
- **Why it matters:** Provides superior retrieval quality over single dense vectors, especially for complex technical documents.
- **Simple Example:** Computing token-level max-similarity matrices during search query evaluation.

**Dimensions & Embedding Scaling (Matryoshka Embeddings)**
- **Definition:** Embeddings trained such that the first $M$ dimensions (e.g., 256 out of 1536) retain most of the semantic information.
- **Why it matters:** Allows developers to truncate vectors to save storage and search latency without retraining models.
- **Simple Example:** Truncating an OpenAI 1536-dim embedding to 512-dim with <1% loss in accuracy.

---

#### 4. System Design Integration
- **How does this fit into a system design interview?** Vector databases appear in "Design Multi-Tenant Search", "Design E-Commerce Recommendation Engine", or "Design Semantic Code Search".
- **Key trade-offs to discuss:**
  - *HNSW vs IVFFlat*: HNSW gives higher recall and query speed but consumes 2x memory and takes longer to build. IVF uses less memory but drops recall as dataset scales.
  - *Postgres (`pgvector`) vs Dedicated (Qdrant/Pinecone)*: `pgvector` allows transactional consistency with relational SQL; dedicated stores scale better for >50M vectors.
- **Components to include in production:**
  - **Embedding Microservice:** Fast, batch-processing service using ONNX/TensorRT or external APIs.
  - **Vector DB Cluster:** Read-replicas with HNSW indexes loaded in RAM.
  - **Relational Metadata DB:** PostgreSQL for tenant, user, and authorization state.
  - **Redis Cache:** Storing frequent query vector results.

---

#### 5. Common Interview Questions

**Q1: What is the difference between Pre-filtering, Post-filtering, and Single-Stage Filtering in Vector Databases?**
**Answer**:
When querying vectors with relational constraints (e.g., `WHERE tenant_id = 42 AND category = 'tech'`), how the database handles metadata filtering impacts both speed and recall:

1. **Post-filtering**: The database runs the vector ANN search first to find the top $k$ nearest vector matches (e.g., top 100), and then applies the metadata filter on those 100 rows. **Problem**: If tenant 42 only owns 2% of the total dataset, all 100 top vector matches might belong to other tenants, resulting in 0 rows returned to the user despite matching documents existing.
2. **Pre-filtering**: The database filters the relational metadata first to get a list of matching row IDs, and then performs a vector scan on only those IDs. **Problem**: If the filter matches 500,000 rows, the pre-built HNSW vector index graph cannot be traversed efficiently because the graph nodes are disconnected by the filter, forcing a slow brute-force scan.
3. **Single-Stage (Iterative) Filtering**: Modern vector engines (and updated `pgvector` HNSW implementations) evaluate metadata constraints *during* the graph traversal itself. As the algorithm traverses the HNSW graph, it checks metadata criteria before adding candidate nodes to the priority queue, maintaining $O(\log N)$ search speed and 100% accurate recall.

**Q2: How do you choose between Cosine Distance, L2 (Euclidean) Distance, and Dot Product for vector search?**
**Answer**:
The choice of distance metric depends directly on whether the vector representations are normalized (magnitude equal to 1.0) and what metric the embedding model was trained with:

- **Cosine Distance** measures the angle between two vectors regardless of their length. It is ideal for text embeddings where document length might vary, but angle captures semantic direction. Cosine is calculated as $1 - \frac{A \cdot B}{\|A\| \|B\|}$.
- **Dot (Inner) Product** multiplies corresponding dimensions and sums them ($A \cdot B$). It accounts for both angle and magnitude. If vectors are **unit-normalized** ($\|A\| = \|B\| = 1$), Dot Product is mathematically identical to Cosine distance, but computationally much faster because it skips square-root division operations.
- **Euclidean (L2) Distance** measures straight-line distance between vector endpoints in Euclidean space. It is typically used for spatial embeddings, image features, or unnormalized data where absolute magnitude matters.

**Production Rule**: Always unit-normalize your vectors upon insertion and use Dot Product for maximum query performance.

**Q3: How do you handle multi-tenancy safely in a shared Vector Database?**
**Answer**:
Multi-tenancy in vector databases can be implemented using three main strategies based on scale and security requirements:

1. **Partitioning by Namespace / Collection (Hard Isolation)**: Creating separate vector collections/indexes per tenant. Excellent for high data isolation and compliance, but does not scale if you have 100,000 small tenants because maintaining thousands of HNSW indexes consumes massive RAM overhead.
2. **Metadata Filtering (Soft Isolation)**: Storing all tenants' vectors in a single large vector index, with a `tenant_id` metadata payload on every vector. Queries enforce `WHERE tenant_id = X` in Single-Stage Filtering. Highly cost-effective and scalable for B2B SaaS, provided the database engine guarantees single-stage index filtering.
3. **Hybrid Tenant Clusters**: Assigning large enterprise clients to dedicated vector collections (Hard Isolation) while grouping thousands of small SMB clients into a shared multi-tenant collection with metadata filtering (Soft Isolation).

---

#### 6. Production Best Practices

| Best Practice | Why | Implementation |
| :--- | :--- | :--- |
| **Vector Normalization** | Normalizing vectors to length 1.0 allows using high-speed Inner Product queries instead of slow Cosine Math. | Normalize vectors in backend code (`vec / np.linalg.norm(vec)`) prior to DB insertion. |
| **RAM Sizing for HNSW** | HNSW graph nodes and vectors MUST fit in RAM; reading vector indexes from disk causes 100x latency spikes. | Calculate RAM: `(num_vectors * dims * 4 bytes) * 1.5 (HNSW overhead)`. Provision DB memory accordingly. |
| **Batch Vector Insertion** | Inserting vectors one-by-one causes continuous, expensive HNSW graph rebalancing. | Write vectors in batches of 500-1000 using pipeline transactions. |

---

#### 7. Common Pitfalls

| Pitfall | Cause | Solution |
| :--- | :--- | :--- |
| **Index Creation Failures** | Creating an HNSW index on a table with millions of rows without sufficient memory. | Set `maintenance_work_mem = '4GB'` in PostgreSQL before running `CREATE INDEX`. |
| **Dimension Mismatch** | Querying a 1536-dim `pgvector` column with a 768-dim embedding model. | Validate embedding dimension array length in backend API validation layers. |

---

#### 8. Hands-On Practice
- **Task 1**: Create a PostgreSQL table with a `vector(1536)` column, populate 10,000 dummy normalized vectors, and build an HNSW index with `vector_ip_ops`.
- **Task 2**: Benchmarking: Measure query performance difference between an un-indexed exact scan vs an HNSW index scan using `EXPLAIN ANALYZE`.
- **Task 3**: Write a Python/Go service that takes a text query, generates an embedding using OpenAI/HuggingFace, and executes a metadata-filtered multi-tenant vector search.

---

#### 9. Checklist

### 🧠 Concepts — Can You Explain Without Notes?
- [ ] Dense vs Sparse Embeddings
- [ ] HNSW graph indexing mechanics
- [ ] Cosine vs Inner Product vs Euclidean distance
- [ ] Single-Stage vs Pre vs Post Metadata Filtering
- [ ] Quantization (Scalar vs Product Quantization)
- [ ] Multi-tenant vector storage strategies

### 💻 Labs — Have You Actually Run These?
- [ ] Created `pgvector` HNSW indexes and tuned `m` and `ef_construction`
- [ ] Computed dot product similarity on normalized vectors in Go/Python
- [ ] Benchmarked query latency with `EXPLAIN ANALYZE`

---

#### 10. Resources
- **Recommended reading:** 
  - *Efficient and Robust Approximate Nearest Neighbor Using HNSW Graphs (Malkov & Yashunin Paper)*
  - *Qdrant / Pinecone Architecture Deep Dive Articles*
  - *pgvector GitHub Indexing and Memory Optimization Guide*
- **Practice project ideas:** 
  - An E-commerce Vector Search service in Go that searches products by semantic image/text embeddings with price and category filters.
  - A high-performance Python microservice that benchmarks search recall vs latency across HNSW, IVFFlat, and Flat indexes.
