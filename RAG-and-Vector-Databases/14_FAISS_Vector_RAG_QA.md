# FAISS Vector with RAG - 100 Important Questions & Answers

## Fundamentals (Q1-Q20)

### Q1: What is FAISS?
**A:** FAISS (Facebook AI Similarity Search) is a library developed by Meta AI for efficient similarity search and clustering of dense vectors. It's optimized for fast nearest neighbor search in high-dimensional spaces and can handle billions of vectors.

### Q2: What does RAG stand for and what is it?
**A:** RAG stands for Retrieval-Augmented Generation. It's an AI framework that combines information retrieval with text generation, where relevant documents are first retrieved from a knowledge base and then used to augment the context for generating accurate responses.

### Q3: Why use FAISS with RAG?
**A:** FAISS provides ultra-fast vector similarity search, making it ideal for the retrieval component in RAG systems. It can quickly find relevant documents from large knowledge bases, enabling real-time responses while maintaining accuracy.

### Q4: What are vector embeddings?
**A:** Vector embeddings are numerical representations of text, images, or other data in a high-dimensional space. They capture semantic meaning, allowing similar items to be represented by vectors that are close together in the vector space.

### Q5: How does FAISS differ from traditional databases?
**A:** Traditional databases use exact matches and structured queries, while FAISS performs approximate nearest neighbor (ANN) search on vector embeddings, enabling semantic similarity search rather than exact keyword matching.

### Q6: What programming languages support FAISS?
**A:** FAISS primarily supports Python and C++. The Python interface is most commonly used, with bindings available through pip. There are also community wrappers for other languages.

### Q7: What is the typical workflow of a RAG system?
**A:** 1) Document ingestion and chunking, 2) Embedding generation, 3) Vector storage in FAISS, 4) Query embedding, 5) Similarity search, 6) Context retrieval, 7) Prompt augmentation, 8) LLM generation.

### Q8: What are the main components of FAISS?
**A:** Index structures (IndexFlatL2, IndexIVFFlat, etc.), distance metrics (L2, inner product), training procedures, search methods, and GPU acceleration capabilities.

### Q9: What is the difference between dense and sparse vectors?
**A:** Dense vectors have most elements as non-zero values (e.g., embeddings from neural networks), while sparse vectors have mostly zero values (e.g., TF-IDF vectors). FAISS is optimized for dense vectors.

### Q10: What is semantic search?
**A:** Semantic search finds results based on the meaning and context of queries rather than exact keyword matches. It uses vector embeddings to capture semantic relationships between documents.

### Q11: What are the advantages of using FAISS over other vector databases?
**A:** FAISS offers superior speed, memory efficiency, GPU acceleration, multiple index types optimized for different use cases, and it's battle-tested at scale by Meta.

### Q12: What is the curse of dimensionality?
**A:** As the number of dimensions increases, the volume of the space increases exponentially, making data sparse and distance metrics less meaningful. FAISS uses techniques like quantization to mitigate this.

### Q13: What are the key distance metrics in FAISS?
**A:** L2 (Euclidean distance), Inner Product (IP/cosine similarity), and L1 (Manhattan distance). L2 and IP are most commonly used for embeddings.

### Q14: What is an Index in FAISS?
**A:** An Index is a data structure that stores vectors and provides efficient search capabilities. Different index types offer trade-offs between speed, memory, and accuracy.

### Q15: Can FAISS handle real-time updates?
**A:** Some FAISS indices (like IndexFlatL2) support adding vectors dynamically, while others (like IndexIVFFlat) require retraining. For frequent updates, use indices with add() support or rebuild periodically.

### Q16: What is the typical size of embeddings used with FAISS?
**A:** Common embedding dimensions are 384 (sentence-transformers mini), 768 (BERT), 1536 (OpenAI ada-002), and 1024-4096 (larger models). FAISS handles dimensions from tens to thousands.

### Q17: What is chunking in RAG?
**A:** Chunking is splitting large documents into smaller segments (chunks) before embedding. This ensures relevant portions can be retrieved precisely and fit within LLM context windows.

### Q18: What is a vector store?
**A:** A vector store (or vector database) is a database optimized for storing and querying vector embeddings. FAISS acts as a high-performance vector store.

### Q19: What are the main challenges in RAG systems?
**A:** Retrieval quality, chunk size optimization, handling multi-hop reasoning, managing context window limits, maintaining relevance, reducing hallucinations, and scalability.

### Q20: What is the difference between exact and approximate search?
**A:** Exact search finds the true nearest neighbors (100% accurate but slower), while approximate search finds near-neighbors quickly with high accuracy (99%+) but not perfect guarantees.

## FAISS Index Types (Q21-Q35)

### Q21: What is IndexFlatL2?
**A:** IndexFlatL2 is a brute-force index that computes L2 distances to all vectors. It provides exact search results and requires no training but is slower for large datasets.

### Q22: What is IndexIVFFlat?
**A:** IndexIVFFlat (Inverted File with Flat storage) partitions the vector space into cells using k-means clustering. It searches only the nearest cells, providing approximate but fast search after training.

### Q23: What is IndexIVFPQ?
**A:** IndexIVFPQ combines inverted file structure with Product Quantization, compressing vectors to reduce memory usage significantly while maintaining reasonable search quality.

### Q24: What is Product Quantization (PQ)?
**A:** PQ is a compression technique that splits vectors into subvectors, quantizes each independently, and stores codebook indices instead of raw values, achieving 4-64x compression.

### Q25: What is IndexHNSWFlat?
**A:** IndexHNSWFlat implements Hierarchical Navigable Small World graphs, providing excellent speed-accuracy tradeoffs for high-dimensional data without training, but with higher memory usage.

### Q26: When should you use IndexFlatL2?
**A:** Use IndexFlatL2 for small datasets (< 100K vectors), when you need exact results, for baseline comparisons, or when search speed is not critical.

### Q27: When should you use IndexIVFFlat?
**A:** Use IndexIVFFlat for medium to large datasets (100K-10M+ vectors) when you need a good balance between speed and accuracy with moderate memory usage.

### Q28: When should you use IndexIVFPQ?
**A:** Use IndexIVFPQ for very large datasets (millions to billions) where memory is constrained, accepting some accuracy loss for massive compression.

### Q29: What is the nlist parameter in IVF indices?
**A:** nlist is the number of clusters/cells created during training. Typical values are sqrt(N) to 4*sqrt(N) where N is dataset size. More clusters = faster search but more memory.

### Q30: What is the nprobe parameter?
**A:** nprobe is the number of nearest clusters to search during query. Higher nprobe = better accuracy but slower. Typical values: 1-100, with 10-20 being common.

### Q31: What is IndexFlatIP?
**A:** IndexFlatIP performs exact search using Inner Product (IP) distance, suitable for normalized vectors where IP equals cosine similarity.

### Q32: What is the m parameter in PQ?
**A:** m is the number of subquantizers in Product Quantization. It must divide the vector dimension evenly. Typical values: 8, 16, 32, 64. Higher m = better accuracy but more memory.

### Q33: What is IndexScalarQuantizer?
**A:** IndexScalarQuantizer reduces each vector dimension from float32 to 8-bit or 4-bit integers, offering 4-8x compression with minimal accuracy loss, faster than PQ but less compression.

### Q34: Can you combine different index types?
**A:** Yes, FAISS allows composing indices. For example, IndexIVFPQ combines IVF (inverted file) with PQ (product quantization). You can also use preprocessing indices for normalization.

### Q35: What is IndexLSH?
**A:** IndexLSH uses Locality-Sensitive Hashing for approximate search. It's faster than brute force but generally less accurate than IVF-based methods. Rarely used in modern RAG systems.

## Implementation & Setup (Q36-Q50)

### Q36: How do you install FAISS?
**A:** For CPU: `pip install faiss-cpu`. For GPU: `pip install faiss-gpu`. Conda also available: `conda install -c pytorch faiss-cpu` or `faiss-gpu`.

### Q37: How do you create a basic FAISS index?
**A:**
```python
import faiss
import numpy as np

dimension = 768
index = faiss.IndexFlatL2(dimension)
vectors = np.random.random((1000, dimension)).astype('float32')
index.add(vectors)
```

### Q38: How do you save and load a FAISS index?
**A:**
```python
# Save
faiss.write_index(index, "index.faiss")

# Load
index = faiss.read_index("index.faiss")
```

### Q39: How do you perform a search in FAISS?
**A:**
```python
k = 5  # number of nearest neighbors
query = np.random.random((1, dimension)).astype('float32')
distances, indices = index.search(query, k)
```

### Q40: How do you create an IVF index?
**A:**
```python
nlist = 100
quantizer = faiss.IndexFlatL2(dimension)
index = faiss.IndexIVFFlat(quantizer, dimension, nlist)
index.train(vectors)  # Must train before adding
index.add(vectors)
```

### Q41: How do you normalize vectors for cosine similarity?
**A:**
```python
faiss.normalize_L2(vectors)  # In-place normalization
# Then use IndexFlatIP for cosine similarity
index = faiss.IndexFlatIP(dimension)
```

### Q42: How do you use FAISS with GPU?
**A:**
```python
res = faiss.StandardGpuResources()
index_flat = faiss.IndexFlatL2(dimension)
gpu_index = faiss.index_cpu_to_gpu(res, 0, index_flat)
gpu_index.add(vectors)
```

### Q43: How do you set nprobe for IVF index?
**A:**
```python
index.nprobe = 10  # Search 10 nearest clusters
distances, indices = index.search(query, k)
```

### Q44: How do you check if an index needs training?
**A:**
```python
if not index.is_trained:
    index.train(vectors)
index.add(vectors)
```

### Q45: How do you get the number of vectors in an index?
**A:**
```python
num_vectors = index.ntotal
```

### Q46: How do you create an IVFPQ index?
**A:**
```python
nlist = 100
m = 8  # number of subquantizers
bits = 8  # bits per subquantizer
quantizer = faiss.IndexFlatL2(dimension)
index = faiss.IndexIVFPQ(quantizer, dimension, nlist, m, bits)
index.train(vectors)
index.add(vectors)
```

### Q47: How do you remove vectors from an index?
**A:**
```python
# Only supported by some indices with remove_ids()
index.remove_ids(np.array([0, 5, 10]))  # Remove vectors at these IDs
```

### Q48: How do you batch add vectors efficiently?
**A:**
```python
batch_size = 10000
for i in range(0, len(vectors), batch_size):
    batch = vectors[i:i+batch_size]
    index.add(batch)
```

### Q49: How do you create an HNSW index?
**A:**
```python
M = 32  # number of connections per layer
index = faiss.IndexHNSWFlat(dimension, M)
index.hnsw.efConstruction = 40  # construction time/accuracy tradeoff
index.add(vectors)
```

### Q50: How do you set HNSW search parameters?
**A:**
```python
index.hnsw.efSearch = 64  # higher = better accuracy, slower search
distances, indices = index.search(query, k)
```

## RAG Implementation (Q51-Q65)

### Q51: How do you implement a basic RAG pipeline?
**A:**
```python
from sentence_transformers import SentenceTransformer
import faiss

# 1. Load embedding model
model = SentenceTransformer('all-MiniLM-L6-v2')

# 2. Create embeddings
docs = ["doc1", "doc2", "doc3"]
embeddings = model.encode(docs)

# 3. Create FAISS index
index = faiss.IndexFlatL2(embeddings.shape[1])
index.add(embeddings.astype('float32'))

# 4. Query
query = "search query"
query_embedding = model.encode([query])
D, I = index.search(query_embedding.astype('float32'), k=3)
retrieved_docs = [docs[i] for i in I[0]]
```

### Q52: What are popular embedding models for RAG?
**A:** sentence-transformers (all-MiniLM-L6-v2, all-mpnet-base-v2), OpenAI (text-embedding-ada-002, text-embedding-3-small), Cohere, BGE, E5, Instructor models, and domain-specific models.

### Q53: How do you handle document metadata in RAG?
**A:** Store metadata separately in a dictionary or database, using FAISS indices as keys. When retrieving vectors, use the returned indices to fetch corresponding metadata.

### Q54: What is the optimal chunk size for RAG?
**A:** Typically 256-512 tokens (roughly 200-400 words) balances context and precision. Smaller chunks (128-256) for precise retrieval, larger (512-1024) for more context. Experiment based on your use case.

### Q55: How do you implement chunk overlap?
**A:**
```python
def chunk_text(text, chunk_size=500, overlap=50):
    words = text.split()
    chunks = []
    for i in range(0, len(words), chunk_size - overlap):
        chunk = ' '.join(words[i:i + chunk_size])
        chunks.append(chunk)
    return chunks
```

### Q56: How do you handle multiple document sources in RAG?
**A:** Store all embeddings in a single FAISS index with metadata tracking the source. Use filtering or separate indices per source if needed, though a single index with metadata is more efficient.

### Q57: What is hybrid search in RAG?
**A:** Hybrid search combines dense vector search (FAISS) with sparse retrieval (BM25/TF-IDF), merging results using techniques like Reciprocal Rank Fusion for improved retrieval quality.

### Q58: How do you implement re-ranking in RAG?
**A:**
```python
from sentence_transformers import CrossEncoder

# After FAISS retrieval
reranker = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')
pairs = [[query, doc] for doc in retrieved_docs]
scores = reranker.predict(pairs)
reranked_docs = [doc for _, doc in sorted(zip(scores, retrieved_docs), reverse=True)]
```

### Q59: How do you handle query expansion in RAG?
**A:** Generate multiple query variations using LLMs (e.g., "generate 3 alternative phrasings"), retrieve documents for each variation, and combine results using deduplication and ranking.

### Q60: What is the role of the LLM in RAG?
**A:** The LLM generates the final response using retrieved context as augmentation. It's instructed to answer based on provided context, reducing hallucinations and improving factual accuracy.

### Q61: How do you construct prompts for RAG?
**A:**
```python
prompt = f"""Answer the question based on the context below.

Context:
{retrieved_context}

Question: {user_question}

Answer:"""
```

### Q62: How do you handle "no relevant results" in RAG?
**A:** Set a distance threshold; if all retrieved documents exceed it, return "I don't have enough information to answer." Check if max similarity score is below a confidence threshold.

### Q63: What is MMR (Maximal Marginal Relevance) in RAG?
**A:** MMR balances relevance and diversity in retrieval. It selects documents that are relevant to the query while being dissimilar to already selected documents, reducing redundancy.

### Q64: How do you implement multi-turn conversations in RAG?
**A:** Maintain conversation history, embed the full context or use query rewriting to incorporate history, retrieve relevant documents for the contextualized query, and pass both history and retrieved docs to the LLM.

### Q65: How do you evaluate RAG system performance?
**A:** Use metrics like retrieval precision/recall, MRR (Mean Reciprocal Rank), NDCG, answer accuracy, faithfulness (groundedness in context), and end-user satisfaction. Tools like RAGAS provide automated evaluation.

## Optimization & Performance (Q66-Q80)

### Q66: How do you optimize FAISS for speed?
**A:** Use GPU acceleration, choose appropriate index types (IVF for large datasets), tune nprobe/efSearch parameters, use compression (PQ, SQ), batch queries, and precompute query embeddings.

### Q67: How do you optimize FAISS for memory?
**A:** Use compression indices (IndexIVFPQ, IndexScalarQuantizer), reduce m parameter in PQ, use lower precision, employ IndexIVFFlat instead of IndexFlat, and shard across multiple indices if needed.

### Q68: What is the speed-accuracy tradeoff in FAISS?
**A:** Exact indices (Flat) are slow but accurate. Approximate indices (IVF, HNSW) are fast but slightly less accurate. Parameters like nprobe and efSearch control this tradeoff.

### Q69: How do you benchmark FAISS performance?
**A:**
```python
import time

start = time.time()
D, I = index.search(queries, k)
elapsed = time.time() - start
qps = len(queries) / elapsed  # queries per second
```

### Q70: How many vectors can FAISS handle?
**A:** FAISS can handle billions of vectors with appropriate indices (IndexIVFPQ). Practical limits depend on hardware: millions on CPU with flat indices, billions with GPU and compressed indices.

### Q71: How do you scale FAISS horizontally?
**A:** Shard data across multiple FAISS indices, query all shards in parallel, merge results using a heap or sorting. Use IndexShards or IndexReplicas for built-in sharding support.

### Q72: What is the impact of vector dimension on performance?
**A:** Higher dimensions increase computation time and memory linearly for flat indices, but impact is reduced with compression. Quantization, PQ, and approximate methods help scale to high dimensions.

### Q73: How do you tune nlist for optimal performance?
**A:** Use nlist = sqrt(N) to 4*sqrt(N) where N is dataset size. Train on representative data. Test different values measuring recall@k and query time. Balance memory and speed needs.

### Q74: How do you tune nprobe for optimal recall?
**A:** Start with nprobe=1, gradually increase while measuring recall. Typically nprobe=10-20 gives 95%+ recall. Use more for critical applications. Plot recall vs. nprobe to find the sweet spot.

### Q75: Should you normalize vectors before adding to FAISS?
**A:** Yes, for cosine similarity use cases. Normalize vectors with faiss.normalize_L2() and use IndexFlatIP or IndexIVFFlat with IP metric. For L2 distance, normalization is optional.

### Q76: How do you handle updates in production RAG systems?
**A:** For frequent updates: use IndexFlatL2 or HNSW with incremental adds. For batch updates: rebuild indices periodically (daily/weekly). Use blue-green deployment for zero-downtime index swaps.

### Q77: What is the training data requirement for IVF indices?
**A:** Minimum: 30*nlist vectors. Recommended: 50-100*nlist vectors. Use representative data covering the distribution. More training data generally improves clustering quality.

### Q78: How do you monitor FAISS in production?
**A:** Track query latency (p50, p95, p99), throughput (QPS), memory usage, index size, recall@k on test sets, cache hit rates, and error rates. Use APM tools and custom metrics.

### Q79: How do you handle cold start problems?
**A:** Preload indices into memory at startup, warm up with dummy queries, use memory mapping for faster loads, implement index caching, and use smaller indices or sharding for faster initialization.

### Q80: What are FAISS memory requirements?
**A:** IndexFlatL2: N * D * 4 bytes. IndexIVFFlat: similar to Flat + clustering overhead. IndexIVFPQ: N * m bytes + codebooks. IndexHNSWFlat: N * D * 4 bytes * (1 + M/4) approximately.

## Advanced Topics (Q81-Q95)

### Q81: What is IndexPreTransform?
**A:** IndexPreTransform applies transformations (PCA, OPQ) before indexing. It reduces dimensionality or optimizes vector layout for better quantization, improving memory and speed with minimal accuracy loss.

### Q82: What is OPQ (Optimized Product Quantization)?
**A:** OPQ learns a rotation matrix to make vector dimensions more independent before applying PQ, significantly improving quantization quality. Use faiss.IndexPreTransform with OPQMatrix.

### Q83: How do you implement filtered search in FAISS?
**A:** FAISS doesn't natively support filtering. Implement post-filtering (retrieve more, filter after), use IDSelector for some indices, or maintain separate indices per filter category.

### Q84: What is IndexBinaryFlat?
**A:** IndexBinaryFlat stores binary vectors (hamming distance), used for binary embeddings or hashing methods. Requires 32x less memory than float vectors.

### Q85: How do you implement multi-vector retrieval?
**A:** For documents with multiple embeddings (e.g., passages), store all embeddings in FAISS with metadata linking to the parent document. Retrieve unique documents using deduplication.

### Q86: What is the difference between FAISS and other vector databases?
**A:** FAISS is a library (not a full database), optimized for speed/memory but lacks features like ACID transactions, built-in metadata filtering, distributed architecture, and query languages that full vector DBs provide.

### Q87: How do you implement approximate nearest neighbor verification?
**A:** Retrieve candidates with approximate index, recompute exact distances with IndexFlatL2 on candidates, verify recall by comparing with ground truth, and tune parameters to meet recall targets.

### Q88: What is the role of clustering in FAISS?
**A:** Clustering (k-means) partitions vector space in IVF indices, creating cells. At search time, only nearest cells are searched, dramatically reducing comparisons while maintaining high recall.

### Q89: How do you handle high-cardinality metadata filtering?
**A:** Use composite keys or separate indices per major category. For complex filters, maintain mappings externally and use FAISS for similarity only, filtering results post-retrieval.

### Q90: What is quantization in FAISS?
**A:** Quantization reduces precision by mapping continuous values to discrete codes. Product Quantization splits vectors, Scalar Quantization reduces float32 to int8. Both compress memory with controlled accuracy loss.

### Q91: How do you implement semantic caching in RAG?
**A:** Store query embeddings and responses in cache. For new queries, search FAISS cache index. If similarity exceeds threshold, return cached response. Update cache with new query-response pairs.

### Q92: What is the impact of embedding model choice on RAG?
**A:** Larger models (e.g., 1024-dim) often provide better semantic understanding but slower encoding and more memory. Smaller models (384-dim) are faster with good performance. Domain-specific models excel in specialized areas.

### Q93: How do you implement parent-child retrieval?
**A:** Embed smaller chunks for precise retrieval but retrieve larger parent documents for context. Store mapping from chunk IDs to parent IDs, search chunks, return parent documents.

### Q94: What is late interaction in retrieval?
**A:** Instead of single-vector per document, store multiple token-level embeddings. At query time, compute maximum similarity across all tokens (ColBERT model), providing finer-grained matching.

### Q95: How do you handle multilingual RAG with FAISS?
**A:** Use multilingual embedding models (e.g., multilingual-E5, LaBSE) that map different languages to shared vector space. Single FAISS index works across languages, or use language-specific indices with routing.

## Troubleshooting & Best Practices (Q96-Q100)

### Q96: Why is my FAISS search returning poor results?
**A:** Check: 1) Vectors are normalized if using IP, 2) Embedding model matches between indexing and querying, 3) nprobe is sufficient (try increasing), 4) Training data was representative, 5) Distance metric is appropriate.

### Q97: How do you handle FAISS "assertion failed" errors?
**A:** Common causes: dimension mismatch, vectors not trained before add(), wrong data type (use float32), index doesn't support operation (e.g., remove_ids), or GPU memory exceeded. Verify inputs and index type.

### Q98: What are FAISS best practices for production?
**A:** 1) Version control indices with metadata, 2) Implement monitoring and alerting, 3) Use appropriate index for scale, 4) Benchmark before deployment, 5) Plan for index rebuilds, 6) Cache frequently accessed results, 7) Use GPU for large-scale, 8) Document index parameters.

### Q99: How do you debug slow FAISS queries?
**A:** Profile: 1) Embedding generation time, 2) FAISS search time, 3) Post-processing time. For FAISS: check index type, reduce nprobe/efSearch, use GPU, ensure index is in memory, batch queries, verify hardware resources.

### Q100: What are common pitfalls in RAG systems?
**A:** 1) Chunk size too large/small, 2) No overlap causing context loss, 3) Poor embedding model choice, 4) Insufficient retrieval (k too small), 5) No re-ranking, 6) Ignoring metadata, 7) Not handling "no answer" cases, 8) Over-relying on LLM without grounding, 9) No evaluation metrics, 10) Stale indices without updates.

---

## Additional Resources

- **FAISS Documentation**: https://github.com/facebookresearch/faiss/wiki
- **FAISS Paper**: "Billion-scale similarity search with GPUs"
- **LangChain FAISS Integration**: For production RAG implementations
- **Sentence Transformers**: https://www.sbert.net/
- **RAG Evaluation**: RAGAS framework, TruLens
- **Advanced Indexing**: Study IVF, HNSW, PQ papers for deep understanding

---

*This Q&A covers fundamental to advanced topics in FAISS and RAG systems. Practice with real datasets and iterate on these concepts for mastery.*
