# LlamaIndex Q&A - From Beginner to Expert

## Set 1: Fundamentals and Core Concepts (Q1-Q25)

### Q1: What is LlamaIndex and what problem does it solve?
**A:** LlamaIndex is a data framework designed to connect custom data sources to Large Language Models (LLMs). It solves the problem of LLMs having limited knowledge about your private or domain-specific data by providing tools to ingest, structure, index, and query that data effectively.

### Q2: What are the main components of LlamaIndex?
**A:** The main components are:
- **Data Connectors (Readers)**: Ingest data from various sources
- **Data Indexes**: Structure data for efficient retrieval
- **Query Engines**: Interface for asking questions over your data
- **Chat Engines**: Enable conversational interactions
- **Agents**: Autonomous systems that can use tools and make decisions

### Q3: What is the difference between a Document and a Node in LlamaIndex?
**A:** A **Document** is the raw data container (e.g., a PDF, text file) that you load initially. A **Node** is a chunk of a Document after it has been processed and split. Nodes are the atomic units that get indexed and retrieved during queries.

### Q4: What is a VectorStoreIndex and when should you use it?
**A:** A VectorStoreIndex stores documents as embedding vectors in a vector database. Use it when you need semantic search capabilities - finding information based on meaning rather than exact keyword matches. It's the most common index type for RAG applications.

### Q5: What is the difference between query() and chat() methods?
**A:** `query()` is for one-off questions without conversation history - each query is independent. `chat()` maintains conversation context across multiple turns, allowing follow-up questions and referencing previous messages.

### Q6: How does LlamaIndex handle large documents that exceed token limits?
**A:** LlamaIndex uses chunking strategies to split large documents into smaller Nodes. The default is a fixed-size chunker, but you can use semantic chunkers, sentence splitters, or custom strategies. During queries, only relevant chunks are retrieved and sent to the LLM.

### Q7: What are embeddings and why are they important in LlamaIndex?
**A:** Embeddings are numerical vector representations of text that capture semantic meaning. They're crucial because they enable semantic search - finding relevant information based on meaning similarity rather than just keyword matching. LlamaIndex uses embeddings to index and retrieve documents.

### Q8: What is the default LLM and embedding model in LlamaIndex?
**A:** By default, LlamaIndex uses OpenAI's `gpt-3.5-turbo` as the LLM and `text-embedding-ada-002` as the embedding model. These can be configured to use other models from providers like Anthropic, Cohere, HuggingFace, or local models.

### Q9: What is a ServiceContext and why was it important (pre-v0.10)?
**A:** ServiceContext was a configuration container that held shared resources like LLM, embedding model, chunk size, and callbacks. In v0.10+, it was replaced with the Settings singleton for global configuration, making the API simpler.

### Q10: How do you load data from a directory in LlamaIndex?
**A:** Use `SimpleDirectoryReader`:
```python
from llama_index.core import SimpleDirectoryReader
documents = SimpleDirectoryReader("./data").load_data()
```
This automatically detects file types and loads them as Document objects.

### Q11: What is the purpose of Response Synthesis?
**A:** Response Synthesis is the process of combining retrieved chunks with the query to generate a final answer. LlamaIndex offers multiple modes: `refine` (iterative refinement), `compact` (combine chunks), `tree_summarize` (hierarchical), and `simple_summarize`.

### Q12: What is retrieval and how does it work in LlamaIndex?
**A:** Retrieval is the process of finding the most relevant documents/nodes for a given query. In vector-based retrieval, the query is embedded and compared to stored embeddings using similarity metrics (usually cosine similarity) to find the top-k most relevant chunks.

### Q13: What is the difference between a QueryEngine and a RetrieverQueryEngine?
**A:** A `QueryEngine` is a high-level interface for querying data (created from an index). A `RetrieverQueryEngine` is a specific implementation that uses a separate Retriever component, giving you more control over the retrieval process and allowing custom retrievers.

### Q14: How do you customize the chunk size in LlamaIndex?
**A:** Set it globally using Settings:
```python
from llama_index.core import Settings
Settings.chunk_size = 512
Settings.chunk_overlap = 50
```
Or use a custom NodeParser when creating nodes.

### Q15: What is a SimpleKeywordTableIndex and when would you use it?
**A:** It's an index that extracts keywords from each document and maps them to the document. Use it for keyword-based retrieval when you want exact matches or when semantic search isn't necessary, or for hybrid retrieval combined with vector search.

### Q16: What are the different query modes available in LlamaIndex?
**A:** Common query modes include:
- **Default**: Standard retrieval and synthesis
- **Embedding**: Pure vector similarity search
- **LLM**: Use LLM to select relevant documents
- **Hybrid**: Combines multiple retrieval strategies
- **Recursive**: Queries multiple indexes hierarchically

### Q17: How do you persist and load an index in LlamaIndex?
**A:** Use the `persist()` and `load_from_storage()` methods:
```python
# Persist
index.storage_context.persist(persist_dir="./storage")

# Load
from llama_index.core import load_index_from_storage, StorageContext
storage_context = StorageContext.from_defaults(persist_dir="./storage")
index = load_index_from_storage(storage_context)
```

### Q18: What is metadata and how can you use it in LlamaIndex?
**A:** Metadata is additional information attached to Documents or Nodes (e.g., date, author, source). You can filter queries based on metadata, use it in prompts, or leverage it for better organization and retrieval accuracy.

### Q19: What is a TreeIndex and how does it differ from VectorStoreIndex?
**A:** TreeIndex builds a hierarchical tree structure over documents, useful for summarization tasks. Unlike VectorStoreIndex which retrieves based on similarity, TreeIndex traverses the tree from root to leaves, making it better for synthesizing information across many documents.

### Q20: What are response modes and how do they affect query results?
**A:** Response modes determine how retrieved chunks are combined to create the final answer:
- **refine**: Iteratively refines answer with each chunk
- **compact**: Combines chunks into larger context
- **tree_summarize**: Creates hierarchical summaries
- **simple_summarize**: Truncates chunks to fit context
- **no_text**: Returns only retrieved nodes without synthesis

### Q21: How do you use custom LLMs (like local models) with LlamaIndex?
**A:** Import and configure the LLM in Settings:
```python
from llama_index.llms.ollama import Ollama
from llama_index.core import Settings

Settings.llm = Ollama(model="llama2", request_timeout=120.0)
```
LlamaIndex supports HuggingFace, Ollama, LangChain LLMs, and custom implementations.

### Q22: What is the purpose of node postprocessors?
**A:** Node postprocessors refine retrieved nodes after retrieval but before synthesis. They can rerank results, filter by metadata, add similarity scores, or remove duplicates - improving the quality of information sent to the LLM.

### Q23: What is streaming in LlamaIndex and how do you enable it?
**A:** Streaming allows you to receive LLM responses token-by-token as they're generated, rather than waiting for the complete response. Enable it using:
```python
streaming_response = query_engine.query("Your question")
for text in streaming_response.response_gen:
    print(text, end="")
```

### Q24: What is a ComposableGraph and what is it used for?
**A:** A ComposableGraph allows you to combine multiple indexes into a hierarchical structure. It's useful for organizing data across different sources or types, enabling complex queries that might need to search different indexes based on the query type.

### Q25: How does LlamaIndex handle different file types?
**A:** LlamaIndex uses file-specific readers: PDFReader for PDFs, DocxReader for Word docs, HTMLTagReader for HTML, etc. The `SimpleDirectoryReader` automatically detects file types and uses the appropriate reader. You can also use specialized readers from LlamaHub for 100+ data sources.

---

## Set 2: Advanced Retrieval and Query Techniques (Q26-Q50)

### Q26: What is a Router and how does it work in LlamaIndex?
**A:** A Router selects which index or query engine to use based on the query. For example, a `RouterQueryEngine` can route financial questions to a finance index and technical questions to a tech index. It uses an LLM or other selector to make routing decisions.

### Q27: What is the difference between top-k retrieval and similarity threshold filtering?
**A:** **Top-k retrieval** returns the k most similar nodes regardless of their scores (e.g., top 5 results even if poorly matched). **Similarity threshold** filters nodes that must exceed a minimum similarity score, which may return 0 to many nodes depending on relevance.

### Q28: What are Retrievers and how do they differ from Indexes?
**A:** An **Index** is a data structure that stores and organizes documents. A **Retriever** is the component that queries the index to fetch relevant nodes. You can create custom retrievers (e.g., hybrid retrievers) that combine multiple retrieval strategies independently of the index type.

### Q29: What is a SubQuestionQueryEngine and when should you use it?
**A:** A SubQuestionQueryEngine breaks down complex questions into simpler sub-questions, queries different data sources for each, and synthesizes a comprehensive answer. Use it for multi-part questions or when querying across different specialized indexes.

### Q30: How does metadata filtering work in queries?
**A:** Metadata filtering restricts retrieval to nodes matching specific criteria:
```python
from llama_index.core.vector_stores import MetadataFilters, ExactMatchFilter

filters = MetadataFilters(
    filters=[ExactMatchFilter(key="author", value="John Doe")]
)
retriever = index.as_retriever(filters=filters)
```

### Q31: What is hybrid search and how do you implement it?
**A:** Hybrid search combines multiple retrieval methods (e.g., vector + keyword search) to improve accuracy. Implement using a custom retriever that merges results from both VectorStoreIndex and KeywordTableIndex, often with reciprocal rank fusion for combining scores.

### Q32: What is the purpose of QueryBundle?
**A:** QueryBundle wraps a query string with additional metadata and embeddings. It allows you to pass custom embeddings, metadata, or custom query strings through the retrieval pipeline, giving more control over the retrieval process.

### Q33: What are Citation Query Engines and why are they important?
**A:** Citation Query Engines return answers with source references, showing which documents/nodes were used. This is crucial for:
- Verifying answer accuracy
- Tracing information back to sources
- Building trustworthy AI applications
- Meeting compliance requirements

### Q34: How do you implement re-ranking in LlamaIndex?
**A:** Use re-ranking postprocessors to re-order retrieved nodes using more sophisticated models:
```python
from llama_index.postprocessor.cohere_rerank import CohereRerank

reranker = CohereRerank(top_n=5, model="rerank-english-v2.0")
query_engine = index.as_query_engine(node_postprocessors=[reranker])
```

### Q35: What is a SentenceWindowNodeParser and what problem does it solve?
**A:** It creates nodes with a small chunk of text but stores surrounding context as metadata. During retrieval, you get precise matching but can expand to see the full context, solving the "lost context" problem of small chunks.

### Q36: What is auto-merging retrieval?
**A:** Auto-merging retrieval uses hierarchical nodes (parent-child relationships). If multiple child nodes from the same parent are retrieved, they're automatically merged back into the parent node, providing more complete context.

### Q37: How does recursive retrieval work?
**A:** Recursive retrieval follows references between nodes. For example, if a node references another document or section, the system can automatically retrieve and include that referenced content, building a more complete information chain.

### Q38: What is a Knowledge Graph Index?
**A:** A Knowledge Graph Index represents data as entities and relationships in a graph structure. It's useful for:
- Understanding relationships between concepts
- Multi-hop reasoning (A relates to B, B relates to C)
- Domain knowledge with complex interconnections

### Q39: What are the different similarity metrics available in LlamaIndex?
**A:** Common similarity metrics include:
- **Cosine similarity**: Most common, measures angle between vectors
- **Euclidean distance**: Straight-line distance
- **Dot product**: Raw vector multiplication
- **Manhattan distance**: Sum of absolute differences

### Q40: How do you create a custom retriever?
**A:** Extend the `BaseRetriever` class and implement the `_retrieve` method:
```python
from llama_index.core.retrievers import BaseRetriever

class CustomRetriever(BaseRetriever):
    def _retrieve(self, query_bundle):
        # Your custom retrieval logic
        return [nodes]
```

### Q41: What is the purpose of PromptTemplate and how do you customize it?
**A:** PromptTemplate defines how queries and context are formatted for the LLM. Customize to:
- Change the instruction style
- Add specific formatting
- Include custom variables
```python
from llama_index.core import PromptTemplate

template = PromptTemplate("Context: {context}\n\nQuestion: {query}\n\nAnswer:")
query_engine.update_prompts({"response_synthesizer:text_qa_template": template})
```

### Q42: What is a Multi-Document Agent?
**A:** A Multi-Document Agent can intelligently select and query across multiple documents or indexes. It uses reasoning to determine which documents to access, formulate sub-queries, and synthesize information from different sources autonomously.

### Q43: How do you handle temporal queries (time-based filtering)?
**A:** Add timestamp metadata to nodes and use metadata filters:
```python
# Add metadata
node.metadata["date"] = "2024-01-15"

# Query with date filter
filters = MetadataFilters(
    filters=[FilterCondition(key="date", value="2024-01-01", operator=">")]
)
```

### Q44: What is the difference between chat_mode "condense_question" and "context"?
**A:**
- **condense_question**: Reformulates the current question using chat history into a standalone question, then retrieves
- **context**: Retrieves based on the current question only, then includes chat history in the LLM prompt for answer generation

### Q45: What are Agents in LlamaIndex and how do they differ from Query Engines?
**A:** Agents are autonomous systems that can use tools, make decisions, and execute multi-step reasoning. Unlike Query Engines (which follow a fixed pipeline), Agents can dynamically choose which tools to use, iterate, and handle complex workflows.

### Q46: How do you implement multi-modal retrieval (text + images)?
**A:** Use multi-modal embedding models and appropriate indexes:
```python
from llama_index.multi_modal_llms.openai import OpenAIMultiModal
from llama_index.core import SimpleDirectoryReader

# Load images and text
documents = SimpleDirectoryReader("./data", required_exts=[".jpg", ".txt"]).load_data()

# Use multi-modal embeddings
index = MultiModalVectorStoreIndex.from_documents(documents)
```

### Q47: What is BM25 retrieval and how does it compare to vector search?
**A:** BM25 is a keyword-based ranking function that considers term frequency and document length. It's better for exact term matching and rare words, while vector search excels at semantic similarity. Combining both (hybrid search) often gives best results.

### Q48: How do you handle very large indexes that don't fit in memory?
**A:** Use external vector databases:
```python
from llama_index.vector_stores.pinecone import PineconeVectorStore
import pinecone

pinecone.init(api_key="...")
vector_store = PineconeVectorStore(pinecone_index=pinecone.Index("index-name"))
index = VectorStoreIndex.from_vector_store(vector_store)
```

### Q49: What is the purpose of the DocStore, IndexStore, and VectorStore?
**A:** These are storage components:
- **DocStore**: Stores raw documents and nodes
- **IndexStore**: Stores index metadata and structure
- **VectorStore**: Stores embeddings for similarity search
Together they form the StorageContext, allowing persistence and retrieval of all index components.

### Q50: How do you implement query transformations?
**A:** Query transformations modify queries before retrieval:
```python
from llama_index.core.indices.query.query_transform import HyDEQueryTransform

# HyDE: Generate hypothetical document, use it for retrieval
hyde = HyDEQueryTransform(include_original=True)
query_engine = index.as_query_engine(query_transform=hyde)
```

---

## Set 3: Agents, Tools, and Production Optimization (Q51-Q75)

### Q51: How do you create a basic ReAct Agent in LlamaIndex?
**A:** ReAct Agents combine reasoning and acting to solve tasks:
```python
from llama_index.core.agent import ReActAgent
from llama_index.core.tools import QueryEngineTool

tools = [
    QueryEngineTool.from_defaults(query_engine=engine, name="docs", description="Documentation")
]
agent = ReActAgent.from_tools(tools, verbose=True)
response = agent.chat("What is LlamaIndex?")
```

### Q52: What are Tools in LlamaIndex and how do you create custom tools?
**A:** Tools are functions that agents can use. Create custom tools using the `@tool` decorator:
```python
from llama_index.core.tools import FunctionTool

def multiply(a: int, b: int) -> int:
    """Multiply two numbers."""
    return a * b

tool = FunctionTool.from_defaults(fn=multiply)
```

### Q53: What is the difference between OpenAI Agent and ReAct Agent?
**A:**
- **OpenAI Agent**: Uses OpenAI's function calling API, more efficient, requires OpenAI models
- **ReAct Agent**: Model-agnostic, uses reasoning traces in prompts, works with any LLM but uses more tokens

### Q54: How do you implement observability and debugging in LlamaIndex?
**A:** Use callbacks and logging:
```python
from llama_index.core.callbacks import CallbackManager, LlamaDebugHandler
from llama_index.core import Settings

debug_handler = LlamaDebugHandler()
Settings.callback_manager = CallbackManager([debug_handler])

# View events
print(debug_handler.get_llm_inputs_outputs())
```

### Q55: What is ingestion pipeline and how does it improve performance?
**A:** An ingestion pipeline combines transformations (parsing, embedding) into a reusable, cacheable workflow:
```python
from llama_index.core.ingestion import IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter

pipeline = IngestionPipeline(
    transformations=[SentenceSplitter(chunk_size=512), embed_model]
)
nodes = pipeline.run(documents=documents)
```

### Q56: How do you implement caching to reduce costs and latency?
**A:** Use multiple caching strategies:
```python
# Cache embeddings
from llama_index.core import StorageContext
storage_context = StorageContext.from_defaults()
storage_context.persist()  # Reuse embeddings

# Cache LLM responses
from llama_index.llms.openai import OpenAI
llm = OpenAI(model="gpt-3.5-turbo", cache=True)
```

### Q57: What is the best way to evaluate RAG system performance?
**A:** Use LlamaIndex's evaluation modules:
```python
from llama_index.core.evaluation import FaithfulnessEvaluator, RelevancyEvaluator

faithfulness = FaithfulnessEvaluator()
relevancy = RelevancyEvaluator()

response = query_engine.query("Question")
faith_result = faithfulness.evaluate_response(response=response)
relevancy_result = relevancy.evaluate(query="Question", response=response)
```

### Q58: How do you handle rate limiting and API errors in production?
**A:** Configure retry logic and rate limiting:
```python
from llama_index.llms.openai import OpenAI

llm = OpenAI(
    model="gpt-4",
    max_retries=3,
    timeout=60.0,
    additional_kwargs={"request_timeout": 60}
)
```

### Q59: What is the LLMRerank and when should you use it?
**A:** LLMRerank uses an LLM to re-rank retrieved nodes by relevance. Use it when you need high-quality ranking but can afford the extra LLM calls:
```python
from llama_index.core.postprocessor import LLMRerank

reranker = LLMRerank(top_n=3, choice_batch_size=5)
query_engine = index.as_query_engine(node_postprocessors=[reranker])
```

### Q60: How do you implement async operations for better performance?
**A:** Use async methods throughout the pipeline:
```python
import asyncio

async def async_query():
    response = await query_engine.aquery("What is LlamaIndex?")
    return response

# Run multiple queries concurrently
results = await asyncio.gather(
    query_engine.aquery("Question 1"),
    query_engine.aquery("Question 2")
)
```

### Q61: What is a SQLTableRetriever and how does it work?
**A:** It converts natural language to SQL queries:
```python
from llama_index.core import SQLDatabase
from llama_index.core.query_engine import NLSQLTableQueryEngine

sql_database = SQLDatabase(engine)
query_engine = NLSQLTableQueryEngine(sql_database=sql_database)
response = query_engine.query("How many users signed up in 2024?")
```

### Q62: How do you implement structured output extraction?
**A:** Use Pydantic programs for structured data:
```python
from llama_index.core.program import LLMTextCompletionProgram
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    occupation: str

program = LLMTextCompletionProgram.from_defaults(output_cls=Person)
output = program(prompt="Extract: John is 30 and works as an engineer")
```

### Q63: What are the best practices for chunk size selection?
**A:** Consider these factors:
- **Smaller chunks (128-256)**: Better precision, more retrieval calls, less context
- **Medium chunks (512-1024)**: Balanced approach, most common
- **Larger chunks (2048+)**: More context, may include irrelevant info
- **Rule**: Match chunk size to query complexity and domain

### Q64: How do you implement multi-tenancy in LlamaIndex applications?
**A:** Use metadata filtering and separate indexes:
```python
# Add tenant metadata
for doc in documents:
    doc.metadata["tenant_id"] = "tenant_123"

# Query with tenant filter
filters = MetadataFilters(
    filters=[ExactMatchFilter(key="tenant_id", value="tenant_123")]
)
query_engine = index.as_query_engine(filters=filters)
```

### Q65: What is token usage tracking and how do you implement it?
**A:** Track costs using token counting callbacks:
```python
from llama_index.core.callbacks import TokenCountingHandler
import tiktoken

token_counter = TokenCountingHandler(
    tokenizer=tiktoken.encoding_for_model("gpt-3.5-turbo").encode
)
Settings.callback_manager = CallbackManager([token_counter])

# After queries
print(f"Total tokens: {token_counter.total_llm_token_count}")
print(f"Total cost: ${token_counter.total_llm_token_count * 0.000002}")
```

### Q66: How do you implement document versioning and updates?
**A:** Use document IDs and upsert operations:
```python
# Initial insert
doc = Document(text="Content v1", doc_id="doc_1")
index.insert(doc)

# Update
updated_doc = Document(text="Content v2", doc_id="doc_1")
index.refresh_ref_docs([updated_doc])  # Updates existing

# Delete
index.delete_ref_doc("doc_1")
```

### Q67: What is the ContextChatEngine and how does it differ from CondenseQuestionChatEngine?
**A:**
- **ContextChatEngine**: Retrieves based on current query, uses chat history in prompt for synthesis
- **CondenseQuestionChatEngine**: Condenses current query + history into standalone query, then retrieves
- Use ContextChatEngine for simpler history handling, CondenseQuestion for better retrieval on follow-ups

### Q68: How do you implement custom node parsers for domain-specific content?
**A:** Extend NodeParser base class:
```python
from llama_index.core.node_parser import NodeParser
from llama_index.core.schema import BaseNode, TextNode

class CustomParser(NodeParser):
    def _parse_nodes(self, nodes, show_progress=False):
        # Custom parsing logic
        parsed_nodes = []
        for node in nodes:
            # Your domain-specific logic
            parsed_nodes.append(TextNode(text=processed_text))
        return parsed_nodes
```

### Q69: What are the different vector store backends and when to use each?
**A:**
- **In-memory (default)**: Development, small datasets
- **Pinecone**: Production, serverless, easy scaling
- **Chroma**: Local-first, open-source, good for development
- **Weaviate**: Production, advanced filtering, hybrid search
- **Qdrant**: High performance, on-premise or cloud
- **Milvus**: Large-scale, distributed deployments

### Q70: How do you implement semantic caching?
**A:** Cache responses based on semantic similarity:
```python
from llama_index.core.storage.cache import SemanticCache

cache = SemanticCache(similarity_threshold=0.95)
query_engine = index.as_query_engine(cache=cache)

# Similar queries return cached results
response1 = query_engine.query("What is Python?")
response2 = query_engine.query("Can you explain Python?")  # Cached
```

### Q71: What is workflow orchestration and how do you build complex workflows?
**A:** Use LlamaIndex workflows to chain multiple steps:
```python
from llama_index.core.workflow import Workflow, StartEvent, StopEvent

class RAGWorkflow(Workflow):
    async def run_step(self, ev: StartEvent):
        # Retrieve
        nodes = await self.retriever.aretrieve(ev.query)
        # Rerank
        reranked = self.reranker.rerank(nodes)
        # Generate
        response = await self.generator.agenerate(reranked)
        return StopEvent(result=response)
```

### Q72: How do you implement A/B testing for different retrieval strategies?
**A:** Create wrapper to compare strategies:
```python
class ABTestQueryEngine:
    def __init__(self, engine_a, engine_b):
        self.engine_a = engine_a
        self.engine_b = engine_b

    def query(self, query_str):
        # Route 50/50
        engine = random.choice([self.engine_a, self.engine_b])
        response = engine.query(query_str)
        # Log which engine was used
        response.metadata["engine"] = engine.name
        return response
```

### Q73: What is the difference between insert, update, and refresh operations?
**A:**
- **insert()**: Add new document/node to index
- **update()**: Modify existing node (deprecated in favor of refresh)
- **refresh_ref_docs()**: Update documents by doc_id, handles additions/modifications
- **delete_ref_doc()**: Remove document and all its nodes

### Q74: How do you implement guardrails and content filtering?
**A:** Add pre/post processing filters:
```python
def filter_query(query_str):
    # Check for sensitive content
    if contains_pii(query_str):
        raise ValueError("Query contains PII")
    return query_str

def filter_response(response):
    # Sanitize response
    response.response = sanitize(response.response)
    return response

# Wrap query engine
filtered_response = filter_response(
    query_engine.query(filter_query(user_query))
)
```

### Q75: What are best practices for monitoring LlamaIndex in production?
**A:** Implement comprehensive monitoring:
```python
# 1. Track latency
import time
start = time.time()
response = query_engine.query(query)
latency = time.time() - start

# 2. Log failures and retries
# 3. Monitor token usage and costs
# 4. Track retrieval quality metrics
# 5. Set up alerts for errors
# 6. Use observability platforms (LangSmith, Arize, etc.)
# 7. Monitor vector store performance
# 8. Track user satisfaction metrics
```

---

## Set 4: Expert-Level Topics, Integrations, and Advanced Use Cases (Q76-Q100)

### Q76: How do you implement fine-tuning for better retrieval with LlamaIndex?
**A:** Fine-tune embedding models on your domain data:
```python
from llama_index.finetuning import EmbeddingQAFinetuneDataset, SentenceTransformersFinetuneEngine

# Generate training data from your documents
finetune_dataset = EmbeddingQAFinetuneDataset.from_index(index)

# Fine-tune
finetune_engine = SentenceTransformersFinetuneEngine(
    finetune_dataset,
    model_id="BAAI/bge-small-en",
    model_output_path="./finetuned_model"
)
finetune_engine.finetune()
```

### Q77: What is LlamaHub and how do you use custom data loaders?
**A:** LlamaHub is a repository of 100+ data loaders for different sources:
```python
from llama_index.readers.web import SimpleWebPageReader
from llama_index.readers.notion import NotionPageReader
from llama_index.readers.database import DatabaseReader

# Web pages
web_docs = SimpleWebPageReader().load_data(["https://example.com"])

# Notion
notion_docs = NotionPageReader(integration_token="token").load_data(page_ids=["page_id"])

# Database
db_docs = DatabaseReader(connection_string="...").load_data(query="SELECT * FROM table")
```

### Q78: How do you implement privacy-preserving RAG with local models?
**A:** Use fully local setup with Ollama or HuggingFace:
```python
from llama_index.llms.ollama import Ollama
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.core import Settings

# Local LLM
Settings.llm = Ollama(model="llama2", base_url="http://localhost:11434")

# Local embeddings
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5")

# Local vector store
from llama_index.vector_stores.chroma import ChromaVectorStore
vector_store = ChromaVectorStore(persist_directory="./chroma_db")
```

### Q79: What is Contextual Compression and how does it improve retrieval?
**A:** Contextual Compression extracts only relevant portions of retrieved documents:
```python
from llama_index.core.postprocessor import LongContextReorder
from llama_index.retrievers import ContextualCompressionRetriever

# Reorder to put most relevant at beginning/end
reorder = LongContextReorder()
query_engine = index.as_query_engine(node_postprocessors=[reorder])

# Or use LLM to extract relevant parts only
from llama_index.core.postprocessor import LLMExtractor
extractor = LLMExtractor()
```

### Q80: How do you implement cross-encoder re-ranking for better accuracy?
**A:** Use cross-encoders which jointly encode query and document:
```python
from llama_index.postprocessor.colbert_rerank import ColbertRerank

reranker = ColbertRerank(
    top_n=5,
    model="colbert-ir/colbertv2.0",
    tokenizer="colbert-ir/colbertv2.0",
    keep_retrieval_score=True
)
query_engine = index.as_query_engine(node_postprocessors=[reranker])
```

### Q81: What is RAG Fusion and how do you implement it?
**A:** RAG Fusion generates multiple query variations and fuses results:
```python
from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.core.retrievers import QueryFusionRetriever

# Generate query variations and merge results
fusion_retriever = QueryFusionRetriever(
    retrievers=[retriever1, retriever2],
    similarity_top_k=5,
    num_queries=4,  # Generate 4 variations
    mode="reciprocal_rerank"  # Use RRF for merging
)
query_engine = RetrieverQueryEngine(fusion_retriever)
```

### Q82: How do you implement incremental indexing for streaming data?
**A:** Add documents incrementally without rebuilding:
```python
# Create index with initial documents
index = VectorStoreIndex.from_documents(initial_docs)

# Stream new documents
for new_doc in streaming_source:
    # Insert immediately
    index.insert(new_doc)
    # Or batch for efficiency
    if len(batch) >= 100:
        index.insert_nodes(nodes)
        batch.clear()

# Optionally persist after batches
index.storage_context.persist()
```

### Q83: What is FLARE (Forward-Looking Active Retrieval) and when to use it?
**A:** FLARE retrieves information on-demand as the LLM generates responses:
```python
from llama_index.core.query_engine import FLAREInstructQueryEngine

# Retrieves dynamically during generation when uncertain
query_engine = FLAREInstructQueryEngine(
    query_engine=base_query_engine,
    max_iterations=5,
    verbose=True
)
# Useful for complex, multi-hop questions
```

### Q84: How do you implement custom similarity functions?
**A:** Override the similarity calculation:
```python
from llama_index.core.vector_stores.types import VectorStoreQueryMode
import numpy as np

def custom_similarity(query_embedding, node_embeddings):
    # Custom logic: weighted combination
    cosine_sim = np.dot(query_embedding, node_embeddings.T)
    # Add custom weighting based on metadata
    weighted_sim = cosine_sim * metadata_weights
    return weighted_sim

# Use in custom retriever or vector store implementation
```

### Q85: What is hypothetical document embedding (HyDE) and its benefits?
**A:** HyDE generates a hypothetical answer, embeds it, and uses it for retrieval:
```python
from llama_index.core.indices.query.query_transform import HyDEQueryTransform

# LLM generates hypothetical answer
# That answer is embedded and used for search
# Often finds better matches than raw query
hyde = HyDEQueryTransform(include_original=True)
query_engine = index.as_query_engine(query_transform=hyde)

# Best for: complex queries, when query differs from document style
```

### Q86: How do you implement entity extraction and linking in LlamaIndex?
**A:** Extract entities and create relationships:
```python
from llama_index.core.node_parser import EntityNodeParser
from llama_index.core.extractors import EntityExtractor

# Extract entities during ingestion
entity_extractor = EntityExtractor(
    prediction_threshold=0.5,
    label_entities=True
)

pipeline = IngestionPipeline(
    transformations=[entity_extractor, SentenceSplitter()]
)
nodes = pipeline.run(documents=documents)

# Query using entity relationships
```

### Q87: What are the best practices for handling multilingual data?
**A:** Use multilingual models and language-aware chunking:
```python
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.llms.anthropic import Anthropic

# Multilingual embedding model
Settings.embed_model = HuggingFaceEmbedding(
    model_name="sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2"
)

# Add language metadata
for doc in documents:
    doc.metadata["language"] = detect_language(doc.text)

# Filter by language in queries
filters = MetadataFilters(filters=[ExactMatchFilter(key="language", value="es")])
```

### Q88: How do you implement custom response synthesizers?
**A:** Create custom synthesis logic:
```python
from llama_index.core.response_synthesizers import BaseSynthesizer

class CustomSynthesizer(BaseSynthesizer):
    def synthesize(self, query, nodes, **kwargs):
        # Custom logic: template-based, rule-based, or specialized LLM prompting
        context = self._prepare_context(nodes)
        prompt = self._create_custom_prompt(query, context)
        response = self._llm.complete(prompt)
        return Response(response=str(response))

    def _prepare_context(self, nodes):
        # Custom context preparation
        return "\n".join([n.get_content() for n in nodes])
```

### Q89: What is the Agent Reasoning Loop and how do you customize it?
**A:** Agents use observe-reason-act loops, customizable via:
```python
from llama_index.core.agent import CustomSimpleAgentWorker

class CustomAgent(CustomSimpleAgentWorker):
    def _run_step(self, state, task):
        # Custom reasoning logic
        # 1. Observe: Get current state
        # 2. Reason: Decide next action
        # 3. Act: Execute tool or respond

        if self._should_use_tool(state):
            tool_output = self._execute_tool(state)
            return AgentChatResponse(response=tool_output)
        else:
            return self._finalize_response(state)
```

### Q90: How do you implement document deduplication?
**A:** Use similarity-based or hash-based deduplication:
```python
from llama_index.core.node_parser import SimpleNodeParser
from llama_index.core.schema import Document

def deduplicate_documents(documents):
    seen_hashes = set()
    unique_docs = []

    for doc in documents:
        # Content-based hash
        doc_hash = hash(doc.text.strip().lower())
        if doc_hash not in seen_hashes:
            seen_hashes.add(doc_hash)
            unique_docs.append(doc)

    return unique_docs

# Or use similarity-based deduplication
from llama_index.core.postprocessor import SimilarityPostprocessor
dedup = SimilarityPostprocessor(similarity_cutoff=0.95)
```

### Q91: What is prompt compression and when should you use it?
**A:** Compress prompts to reduce tokens while preserving information:
```python
from llama_index.core.postprocessor import LongLLMLinguaPostprocessor

# Uses LLMLingua to compress retrieved context
compressor = LongLLMLinguaPostprocessor(
    target_token=2000,
    rank_method="longllmlingua",
    compress_ratio=0.5
)
query_engine = index.as_query_engine(node_postprocessors=[compressor])

# Use when: context exceeds token limits, cost optimization
```

### Q92: How do you implement custom metadata extractors?
**A:** Create extractors that analyze documents and add metadata:
```python
from llama_index.core.extractors import BaseExtractor

class CustomMetadataExtractor(BaseExtractor):
    def extract(self, nodes):
        for node in nodes:
            # Extract custom metadata
            node.metadata["word_count"] = len(node.text.split())
            node.metadata["has_code"] = "```" in node.text
            node.metadata["sentiment"] = self.analyze_sentiment(node.text)
            node.metadata["topic"] = self.classify_topic(node.text)
        return nodes

# Use in pipeline
pipeline = IngestionPipeline(
    transformations=[CustomMetadataExtractor(), SentenceSplitter()]
)
```

### Q93: What are the different chat memory types and when to use each?
**A:** LlamaIndex supports various memory strategies:
```python
from llama_index.core.memory import ChatMemoryBuffer, ChatSummaryMemoryBuffer

# Simple buffer: keeps last k messages
simple_memory = ChatMemoryBuffer.from_defaults(token_limit=3000)

# Summary buffer: summarizes old messages
summary_memory = ChatSummaryMemoryBuffer.from_defaults(token_limit=3000)

chat_engine = index.as_chat_engine(memory=summary_memory)

# Simple: short conversations
# Summary: long conversations, preserves context
```

### Q94: How do you implement retrieval with temporal decay?
**A:** Weight recent documents higher:
```python
from datetime import datetime
import numpy as np

class TemporalRetriever(BaseRetriever):
    def _retrieve(self, query_bundle):
        nodes = self._base_retriever.retrieve(query_bundle)

        for node in nodes:
            # Apply temporal decay
            doc_date = datetime.fromisoformat(node.metadata["date"])
            days_old = (datetime.now() - doc_date).days
            decay_factor = np.exp(-0.01 * days_old)  # Exponential decay

            # Adjust score
            node.score *= decay_factor

        return sorted(nodes, key=lambda x: x.score, reverse=True)
```

### Q95: What is query planning and how does it improve complex queries?
**A:** Break complex queries into structured plans:
```python
from llama_index.core.query_engine import SubQuestionQueryEngine
from llama_index.core.tools import QueryEngineTool

# Define specialized tools
finance_tool = QueryEngineTool.from_defaults(
    query_engine=finance_engine,
    name="finance",
    description="Financial data and reports"
)

tech_tool = QueryEngineTool.from_defaults(
    query_engine=tech_engine,
    name="technical",
    description="Technical documentation"
)

# Auto-generates sub-questions and routes to appropriate tools
planner = SubQuestionQueryEngine.from_defaults(
    query_engine_tools=[finance_tool, tech_tool]
)
```

### Q96: How do you implement dynamic chunk sizing based on content?
**A:** Use semantic-aware chunking:
```python
from llama_index.core.node_parser import SemanticSplitterNodeParser

# Chunks based on semantic similarity
semantic_splitter = SemanticSplitterNodeParser(
    buffer_size=1,  # Sentences to group
    breakpoint_percentile_threshold=95,  # Sensitivity
    embed_model=Settings.embed_model
)

nodes = semantic_splitter.get_nodes_from_documents(documents)

# Produces variable-sized chunks based on topic changes
```

### Q97: What are embedding adapters and how do they improve retrieval?
**A:** Adapters fine-tune embeddings for specific tasks without full retraining:
```python
from llama_index.embeddings import AdapterEmbeddingModel

# Add lightweight adapter layer
adapter_model = AdapterEmbeddingModel(
    base_embed_model=base_embed_model,
    adapter_path="./adapters/domain_specific"
)

Settings.embed_model = adapter_model

# Benefits: faster than full fine-tuning, preserves general knowledge
# Use for: domain adaptation, task-specific optimization
```

### Q98: How do you implement feedback loops for continuous improvement?
**A:** Collect user feedback and refine the system:
```python
from llama_index.core.evaluation import DatasetGenerator

class FeedbackLoop:
    def __init__(self, index):
        self.index = index
        self.feedback_store = []

    def collect_feedback(self, query, response, rating, correction=None):
        self.feedback_store.append({
            "query": query,
            "response": response,
            "rating": rating,
            "correction": correction
        })

    def improve_system(self):
        # Generate training data from negative feedback
        poor_responses = [f for f in self.feedback_store if f["rating"] < 3]

        # Fine-tune on corrections
        # Adjust retrieval parameters
        # Update prompts based on patterns
```

### Q99: What is agentic RAG and how does it differ from standard RAG?
**A:** Agentic RAG uses autonomous agents that can reason and use tools:
```python
from llama_index.core.agent import ReActAgent
from llama_index.core.tools import QueryEngineTool, FunctionTool

# Standard RAG: Fixed retrieve → generate pipeline
standard_engine = index.as_query_engine()

# Agentic RAG: Agent decides when/how to retrieve, can use multiple tools
search_tool = QueryEngineTool.from_defaults(query_engine=standard_engine)
calculator_tool = FunctionTool.from_defaults(fn=calculator)
web_search_tool = FunctionTool.from_defaults(fn=web_search)

agent = ReActAgent.from_tools([search_tool, calculator_tool, web_search_tool])

# Agent can: chain multiple queries, validate answers, use external tools
```

### Q100: What are the emerging trends and future directions in LlamaIndex?
**A:** Key developments to watch:
1. **Agentic workflows**: More sophisticated multi-agent systems
2. **Multimodal RAG**: Better integration of text, images, audio, video
3. **Fine-tuning automation**: Easier embedding and LLM fine-tuning
4. **Graph-based RAG**: Enhanced knowledge graph integration
5. **Streaming & real-time**: Better support for live data
6. **Evaluation frameworks**: More comprehensive RAG metrics
7. **Privacy & security**: Improved PII detection, secure enclaves
8. **Cost optimization**: Better caching, compression, model selection
9. **Hybrid search**: Advanced fusion of multiple retrieval methods
10. **Self-improving systems**: Automated feedback loops and optimization

---

## Summary

You've completed all 100 Q&A covering LlamaIndex from beginner to expert level!

**Key Learning Paths:**
- **Beginner (Q1-25)**: Core concepts, basic indexing, simple queries
- **Intermediate (Q26-50)**: Advanced retrieval, routers, metadata, transformations
- **Advanced (Q51-75)**: Agents, production deployment, optimization, monitoring
- **Expert (Q76-100)**: Fine-tuning, custom components, cutting-edge techniques

**Next Steps:**
1. Build projects using concepts from each section
2. Experiment with different retrieval strategies
3. Optimize for your specific use case
4. Stay updated with LlamaIndex releases and community contributions
5. Contribute back to the ecosystem

Good luck with your LlamaIndex journey! 🚀
