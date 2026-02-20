---

# 🔹 1. RAG (Retrieval Augmented Generation)

### Q1: What is RAG and why is it better than fine-tuning?

**Answer:**
RAG combines retrieval + generation. Instead of retraining the model, we:

1. Convert documents into embeddings
2. Store them in a vector database
3. Retrieve relevant chunks at query time
4. Pass context to the LLM for grounded answers

**Advantages over fine-tuning:**

* No expensive retraining
* Real-time knowledge updates
* Lower hallucination
* More explainable (source citations)

---

### Q2: How do you design a production-grade RAG pipeline?

**Answer structure (Senior-level answer):**

1. **Ingestion Layer**

   * Document parsing (PDF, DOCX, HTML)
   * Cleaning & normalization
   * Chunking (semantic or recursive)

2. **Embedding Layer**

   * Use models like BGE / E5 / OpenAI embeddings
   * Batch embedding generation
   * Store metadata

3. **Vector Store**

   * Pinecone / FAISS / OpenSearch / Weaviate
   * Hybrid search (BM25 + vector)

4. **Retrieval Optimization**

   * MMR
   * Re-ranking models
   * Metadata filtering

5. **LLM Orchestration**

   * Prompt templates
   * Context window optimization
   * Guardrails

6. **Monitoring**

   * Retrieval precision
   * Latency
   * Hallucination detection
   * Feedback loop

---

### Q3: How do you reduce hallucination in RAG?

**Answer:**

* High-quality chunking
* Smaller chunk sizes (300–500 tokens)
* Top-k tuning
* Re-ranking
* Strict prompt: “Answer only from context”
* Add source citations
* Confidence scoring
* Use guardrails like LangChain output parsers

---

# 🔹 2. Embeddings & Vector Databases

### Q4: How do embeddings work?

**Answer:**
Embeddings convert text into high-dimensional dense vectors capturing semantic meaning. Similar meaning → similar vectors → cosine similarity search.

Example:

* "car" and "vehicle" will have close vectors
* "car" and "banana" will be far apart

---

### Q5: FAISS vs Pinecone vs OpenSearch?

**FAISS**

* In-memory
* Best for local / custom infra
* No managed scaling

**Pinecone**

* Fully managed
* Easy scaling
* Costly

**OpenSearch**

* Good for hybrid search
* Useful in enterprise AWS environments

Senior-level tip:
"In enterprise, hybrid search significantly improves retrieval quality compared to pure vector search."

---

# 🔹 3. LLM & Prompt Engineering

### Q6: How do you optimize prompts for enterprise use?

* Clear role definition
* Strict instructions
* Few-shot examples
* Output schema enforcement
* Token optimization
* Temperature tuning (0–0.3 for factual tasks)

---

### Q7: How do you handle structured output from LLM?

**Answer:**

* Use JSON schema
* Pydantic validation
* LangChain output parser
* Retry on invalid JSON
* Use function calling (if supported)

Example:

```python
class Royalty(BaseModel):
    rate: Optional[float]
    basis: Optional[str]
```

---

# 🔹 4. AWS + AI Infrastructure

### Q8: How would you deploy an LLM pipeline on AWS?

**Answer:**

* API layer → API Gateway
* Lambda or ECS for inference
* S3 for documents
* Glue/EMR for preprocessing
* DynamoDB for metadata
* OpenSearch for vector storage
* CloudWatch for monitoring

For heavy workloads:

* Use GPU EC2 instances
* Auto-scaling groups
* Async processing via SQS

---

### Q9: How do you optimize latency in RAG?

* Pre-computed embeddings
* Smaller chunk sizes
* Efficient index (HNSW)
* Caching retrieval results
* Streaming responses
* Parallel retrieval + re-ranking

---

# 🔹 5. NLP & ML

### Q10: When would you use BERT vs LLM?

**BERT**

* Classification
* NER
* Sentiment
* Low cost
* Fast inference

**LLM**

* Summarization
* Complex reasoning
* Multi-step extraction
* Few-shot learning

Senior answer:
"I prefer small task-specific models for classification and use LLMs for reasoning-heavy tasks to optimize cost."

---

# 🔹 6. System Design Question

### Q11: Design a Legal Document Clause Extraction System

Your structured answer:

1. Ingest legal PDFs
2. OCR if needed
3. Chunk into semantic sections
4. Embed & store
5. Retrieval based on clause type
6. LLM extraction with JSON schema
7. Validation layer
8. Human review workflow
9. Feedback loop retraining

Mention:

* Evaluation metrics (precision/recall)
* Data privacy
* Audit logs

---

# 🔹 7. Behavioral Questions

### Q12: Tell me about a challenging AI project.

Use STAR format:

**Situation:** Needed IP clause extraction
**Task:** Convert unstructured legal docs to structured JSON
**Action:** Built RAG pipeline + schema validation
**Result:** 45% faster processing, improved accuracy

---

# 🔹 8. Advanced Questions (Senior Level)

### Q13: How would you evaluate RAG performance?

* Retrieval precision@k
* MRR
* Answer faithfulness
* Groundedness
* Human evaluation
* LLM-as-judge
* A/B testing

---

### Q14: What is chunking strategy?

* Fixed size chunking
* Recursive chunking
* Semantic chunking
* Section-aware chunking

Best answer:
"Chunking strategy significantly impacts retrieval quality. I prefer section-aware chunking for legal and compliance documents."

---

# 🔹 9. Tricky Questions

### Q15: Why not just fine-tune GPT?

* Costly
* Hard to update knowledge
* Risk of overfitting
* Compliance issues
* Data leakage risks


---

# 🔥 Advanced RAG & Retrieval

---

### Q1: How do you improve retrieval quality beyond cosine similarity?

**Answer:**

1. Hybrid search (BM25 + vector)
2. Cross-encoder re-ranking
3. Query expansion (LLM rewrite)
4. Metadata filtering
5. Multi-vector representations
6. Domain-specific embeddings
7. Reciprocal Rank Fusion (RRF)

Senior-level insight:

> Retrieval quality impacts final answer quality more than LLM choice.

---

### Q2: What is MMR and why use it?

**Answer:**
Maximal Marginal Relevance balances:

* Relevance to query
* Diversity among retrieved documents

Prevents:

* Top-k being nearly identical chunks

MMR formula balances similarity to query vs redundancy.

---

### Q3: How do you handle multi-hop reasoning in RAG?

**Answer:**
Options:

1. Iterative retrieval (retrieve → generate → retrieve again)
2. Graph-based retrieval (LangGraph style orchestration)
3. Query decomposition using LLM
4. Knowledge graph augmentation

Example:
User: "Compare royalty clauses across contracts in 2022 vs 2023"

→ Step 1: Retrieve 2022 contracts
→ Step 2: Retrieve 2023 contracts
→ Step 3: Structured extraction
→ Step 4: Comparison logic

---

# 🔥 Embeddings & Vector Systems

---

### Q4: How do you choose embedding model?

Criteria:

* Domain alignment
* Embedding dimension
* Latency
* Cost
* Multilingual support
* Context length

Enterprise insight:

> Domain-specific embeddings often outperform general-purpose ones.

---

### Q5: What causes embedding drift?

* Model version changes
* Domain vocabulary evolution
* Preprocessing inconsistencies
* Mixed embedding models

Mitigation:

* Versioning embeddings
* Store embedding_model_id
* Re-index periodically

---

### Q6: HNSW vs IVF index?

**HNSW**

* Better recall
* Faster search
* Higher memory usage

**IVF**

* Lower memory
* Faster build
* Slightly lower recall

For real-time enterprise → HNSW preferred.

---

# 🔥 LLM Production Challenges

---

### Q7: How do you prevent prompt injection?

1. Input sanitization
2. Strict system prompt hierarchy
3. Tool restriction
4. Output filtering
5. Context separation
6. Deny-list patterns

Critical for enterprise RAG.

---

### Q8: How do you handle token limit constraints?

* Dynamic chunk selection
* Top-k tuning
* Context compression
* Summarization before generation
* Sliding window strategy

---

### Q9: What is context poisoning?

When malicious or irrelevant retrieved docs influence LLM output.

Prevention:

* Re-ranking
* Confidence scoring
* Source verification
* Metadata trust scoring

---

# 🔥 Evaluation & Monitoring

---

### Q10: How do you measure hallucination?

Metrics:

* Faithfulness score
* Groundedness
* Citation correctness
* Human eval
* LLM-as-judge

Production practice:
Log:

* Query
* Retrieved chunks
* Final output
* Confidence score

---

### Q11: What is retrieval precision@k?

Precision@k = Relevant docs in top-k / k

If k=5 and 3 relevant → 0.6

Used for:

* Evaluating retriever independent of LLM

---

### Q12: How do you monitor LLM drift?

* Track output distribution
* Schema validation failure rate
* Feedback loop
* Response length anomalies
* Confidence drop

---

# 🔥 System Design – Deep Level

---

### Q13: Design a scalable multi-tenant RAG system

Architecture:

* API Layer
* Auth Layer (tenant isolation)
* Metadata filtering per tenant
* Separate vector namespace per tenant
* Cost tracking per tenant
* Rate limiting
* Monitoring dashboard

Key concerns:

* Data isolation
* Billing
* Security

---

### Q14: How do you reduce LLM cost in production?

1. Use smaller models when possible
2. Cache frequent responses
3. Use embeddings + search first
4. Early exit classification models
5. Batch inference
6. Streaming for partial responses

Senior answer:

> Use LLM only where reasoning is required.

---

# 🔥 AWS AI Infra

---

### Q15: How would you scale embedding generation?

Options:

* Batch processing via AWS Glue
* EMR for large-scale embeddings
* Lambda for small scale
* SQS for async embedding jobs
* Auto-scaling GPU EC2

Pipeline:
S3 upload → SQS → Worker cluster → Vector DB

---

### Q16: How do you design low-latency inference?

* Warm Lambda
* Use ECS Fargate
* Pre-load model in memory
* Use async calls
* Reduce serialization overhead

---

# 🔥 NLP & ML Deep Questions

---

### Q17: Why use LSTM when transformers exist?

LSTM still useful when:

* Small dataset
* Time-series forecasting
* Low compute environments
* Sequential numerical data

Transformers better for:

* Long context
* Parallel computation
* NLP tasks

---

### Q18: How do you validate extraction accuracy?

1. Ground truth dataset
2. Precision / Recall
3. F1 score
4. Human review sampling
5. Schema validation errors

---

# 🔥 Real-World Failure Scenarios

---

### Q19: What if retrieval returns irrelevant documents?

Steps:

1. Check embedding quality
2. Check chunk size
3. Check metadata filters
4. Add re-ranker
5. Try hybrid search

---

### Q20: What if model output breaks JSON schema?

* Retry with stricter prompt
* Use function calling
* Validate with Pydantic
* Fallback correction LLM
* Log and alert

---

# 🔥 Behavioral + Leadership

---

### Q21: How do you mentor junior engineers in GenAI?

* Teach fundamentals (embeddings, retrieval)
* Code reviews
* Encourage evaluation-first mindset
* Document best practices
* Run architecture sessions

---

### Q22: How do you decide between build vs buy?

Consider:

* Time to market
* Data sensitivity
* Customization needs
* Scaling requirements
* Cost over 3 years

---

# 🔥 Staff-Level Question

---

### Q23: How would you future-proof an AI platform?

1. Modular architecture
2. Model abstraction layer
3. Versioning system
4. Observability layer
5. Pluggable vector DB
6. Cloud-agnostic infra (Terraform)

