# LangServe - 100 Important Questions & Answers

## Table of Contents
1. [Fundamentals (Q1-Q20)](#fundamentals)
2. [Setup & Configuration (Q21-Q35)](#setup-configuration)
3. [API Development (Q36-Q50)](#api-development)
4. [Deployment (Q51-Q65)](#deployment)
5. [Advanced Features (Q66-Q80)](#advanced-features)
6. [Production & Monitoring (Q81-Q95)](#production-monitoring)
7. [Best Practices & Troubleshooting (Q96-Q100)](#best-practices)

---

## Fundamentals

### Q1: What is LangServe?
**A:** LangServe is a library for deploying LangChain runnables and chains as REST APIs. Key features:
- Auto-generates FastAPI endpoints from LangChain components
- Built-in streaming support
- Async execution
- Input/output validation
- Playground UI for testing
- Production-ready with minimal code

Think of it as FastAPI specifically designed for LangChain applications.

### Q2: Why use LangServe instead of raw FastAPI?
**A:** LangServe advantages:
- **Auto-routing**: Generates `/invoke`, `/batch`, `/stream` endpoints automatically
- **Type safety**: Automatic Pydantic validation from chain schemas
- **Streaming**: Built-in SSE streaming for real-time responses
- **Playground**: Interactive UI for testing without custom frontend
- **LangChain native**: Seamless integration with chains, agents, runnables
- **Less boilerplate**: 5 lines vs 50+ for equivalent FastAPI code

Use LangServe for LangChain apps, raw FastAPI for custom logic.

### Q3: What is a LangChain Runnable?
**A:** A Runnable is LangChain's standard interface for components that can be invoked:
```python
from langchain_core.runnables import Runnable

# All these are Runnables:
- Chains (LLMChain, RetrievalQA)
- Prompts (PromptTemplate)
- LLMs (ChatOpenAI)
- Composed chains (prompt | llm | parser)
- Custom runnables
```

Runnables have standard methods: `invoke()`, `batch()`, `stream()`, `ainvoke()`.

### Q4: What are the core LangServe endpoints?
**A:** LangServe auto-generates these endpoints:
- **POST /invoke**: Single input → single output
- **POST /batch**: Multiple inputs → multiple outputs
- **POST /stream**: Single input → streaming output (SSE)
- **POST /stream_log**: Detailed streaming logs
- **GET /playground**: Interactive testing UI
- **GET /input_schema**: Input JSON schema
- **GET /output_schema**: Output JSON schema
- **GET /config_schema**: Configuration schema

### Q5: How do you install LangServe?
**A:**
```bash
# Install LangServe with server dependencies
pip install "langserve[all]"

# Or minimal install
pip install langserve

# For client only
pip install "langserve[client]"
```

Dependencies include FastAPI, uvicorn, sse-starlette, and LangChain core.

### Q6: What is the basic LangServe app structure?
**A:**
```python
from fastapi import FastAPI
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langserve import add_routes

# Create FastAPI app
app = FastAPI(title="LangServe App")

# Create chain
prompt = ChatPromptTemplate.from_template("Tell me a joke about {topic}")
chain = prompt | ChatOpenAI()

# Add LangServe routes
add_routes(app, chain, path="/joke")

# Run: uvicorn main:app --reload
```

### Q7: How does LangServe handle streaming?
**A:** LangServe uses Server-Sent Events (SSE) for streaming:
```python
# Server automatically provides streaming
add_routes(app, chain, path="/chat")

# Client usage
from langserve import RemoteRunnable

remote_chain = RemoteRunnable("http://localhost:8000/chat")

# Stream tokens as they arrive
for chunk in remote_chain.stream({"input": "Hello"}):
    print(chunk, end="", flush=True)
```

Streaming works automatically for any LLM that supports it.

### Q8: What is the LangServe playground?
**A:** Interactive UI for testing APIs without writing client code:
- Access at `http://localhost:8000/chain_name/playground`
- Input forms auto-generated from chain schema
- Test invoke, batch, and streaming modes
- View input/output schemas
- Shareable for team testing
- Built-in with every LangServe deployment

### Q9: How do you add multiple chains to one app?
**A:**
```python
from langserve import add_routes

app = FastAPI()

# Multiple chains at different paths
add_routes(app, joke_chain, path="/joke")
add_routes(app, summary_chain, path="/summarize")
add_routes(app, qa_chain, path="/qa")

# Each gets its own endpoints:
# /joke/invoke, /joke/stream, /joke/playground
# /summarize/invoke, /summarize/stream, etc.
```

### Q10: What are LangServe input/output schemas?
**A:** Automatic schema generation from chain types:
```python
# Pydantic models define structure
class JokeInput(BaseModel):
    topic: str

class JokeOutput(BaseModel):
    joke: str

# Chain with explicit schemas
chain = chain.with_types(input_type=JokeInput, output_type=JokeOutput)

add_routes(app, chain, path="/joke")

# Schemas available at:
# GET /joke/input_schema
# GET /joke/output_schema
```

Enables automatic validation and OpenAPI documentation.

### Q11: How do you run a LangServe app?
**A:**
```bash
# Development
uvicorn main:app --reload --port 8000

# Production (single worker)
uvicorn main:app --host 0.0.0.0 --port 8000

# Production (multiple workers)
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker

# With custom config
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Q12: What is RemoteRunnable?
**A:** Client for calling LangServe APIs with same interface as local chains:
```python
from langserve import RemoteRunnable

# Connect to remote chain
chain = RemoteRunnable("http://api.example.com/joke")

# Use like local chain
result = chain.invoke({"topic": "cats"})
results = chain.batch([{"topic": "dogs"}, {"topic": "birds"}])

# Async
result = await chain.ainvoke({"topic": "cats"})

# Streaming
for chunk in chain.stream({"topic": "cats"}):
    print(chunk)
```

### Q13: How does LangServe handle CORS?
**A:**
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from langserve import add_routes

app = FastAPI()

# Add CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Or specific origins
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

add_routes(app, chain, path="/chat")
```

Essential for browser-based clients.

### Q14: What is the difference between invoke and batch?
**A:**
- **invoke**: Single input → single output, synchronous
  ```python
  result = chain.invoke({"input": "hello"})
  ```

- **batch**: Multiple inputs → multiple outputs, parallel processing
  ```python
  results = chain.batch([
      {"input": "hello"},
      {"input": "goodbye"}
  ])
  # Returns: [output1, output2]
  ```

Batch is more efficient for multiple independent requests.

### Q15: How do you customize LangServe endpoints?
**A:**
```python
from langserve import add_routes

add_routes(
    app,
    chain,
    path="/custom",
    enabled_endpoints=["invoke", "stream"],  # Disable batch
    playground_type="default",  # or "chat"
    include_callback_events=True
)
```

Control which endpoints are exposed and behavior.

### Q16: What are LangServe callback events?
**A:** Real-time events during chain execution:
```python
# Enable in routes
add_routes(app, chain, path="/chat", include_callback_events=True)

# Client receives events like:
- on_llm_start
- on_llm_new_token
- on_llm_end
- on_chain_start
- on_chain_end
- on_tool_start
- on_tool_end
```

Useful for detailed monitoring and debugging.

### Q17: How do you handle authentication in LangServe?
**A:**
```python
from fastapi import FastAPI, Depends, HTTPException, Security
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

def verify_token(credentials: HTTPAuthorizationCredentials = Security(security)):
    if credentials.credentials != "secret-token":
        raise HTTPException(status_code=403, detail="Invalid token")
    return credentials.credentials

app = FastAPI()

# Add auth dependency
@app.middleware("http")
async def auth_middleware(request, call_next):
    if request.url.path.startswith("/chain"):
        await verify_token(request)
    return await call_next(request)

add_routes(app, chain, path="/chain")
```

### Q18: What is LangServe's error handling?
**A:** Automatic error handling with structured responses:
```python
# Errors automatically return:
{
    "status_code": 500,
    "message": "Error message",
    "detail": "Stack trace (if debug=True)"
}

# Custom error handling:
from fastapi import Request
from fastapi.responses import JSONResponse

@app.exception_handler(Exception)
async def custom_exception_handler(request: Request, exc: Exception):
    return JSONResponse(
        status_code=500,
        content={"error": str(exc)}
    )
```

### Q19: How do you add custom middleware to LangServe?
**A:**
```python
from starlette.middleware.base import BaseHTTPMiddleware

class CustomMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        # Pre-processing
        request_id = str(uuid.uuid4())
        request.state.request_id = request_id

        # Call endpoint
        response = await call_next(request)

        # Post-processing
        response.headers["X-Request-ID"] = request_id

        return response

app.add_middleware(CustomMiddleware)
add_routes(app, chain, path="/chat")
```

### Q20: What are LangServe's limitations?
**A:**
- **Stateless**: No built-in session management (use external state)
- **HTTP only**: Not for WebSocket-based real-time bidirectional
- **Simple routing**: Complex routing needs custom FastAPI
- **LangChain coupled**: Designed specifically for LangChain runnables
- **Memory**: Agent memory requires external persistence
- **File uploads**: Limited support for large files

Use custom FastAPI for complex non-LangChain requirements.

---

## Setup & Configuration

### Q21: How do you configure LangServe for production?
**A:**
```python
from fastapi import FastAPI
from langserve import add_routes
import os

app = FastAPI(
    title="Production API",
    version="1.0.0",
    docs_url="/docs" if os.getenv("ENV") == "dev" else None,  # Hide in prod
    redoc_url=None
)

# Disable playground in production
add_routes(
    app,
    chain,
    path="/chat",
    playground_type=None if os.getenv("ENV") == "prod" else "default"
)

# Run with:
# uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Q22: How do you add logging to LangServe?
**A:**
```python
import logging
from fastapi import Request

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.middleware("http")
async def log_requests(request: Request, call_next):
    logger.info(f"Request: {request.method} {request.url}")
    response = await call_next(request)
    logger.info(f"Response: {response.status_code}")
    return response

add_routes(app, chain, path="/chat")
```

### Q23: How do you configure rate limiting?
**A:**
```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/chat/invoke")
@limiter.limit("10/minute")
async def limited_invoke(request: Request):
    return await original_invoke(request)
```

### Q24: How do you add health check endpoints?
**A:**
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
async def health_check():
    return {"status": "healthy"}

@app.get("/ready")
async def readiness_check():
    # Check dependencies
    try:
        await check_database()
        await check_llm()
        return {"status": "ready"}
    except Exception as e:
        return {"status": "not ready", "error": str(e)}

add_routes(app, chain, path="/chat")
```

### Q25: How do you configure timeouts?
**A:**
```python
from fastapi import FastAPI, Request
import asyncio

app = FastAPI()

@app.middleware("http")
async def timeout_middleware(request: Request, call_next):
    try:
        return await asyncio.wait_for(
            call_next(request),
            timeout=30.0  # 30 second timeout
        )
    except asyncio.TimeoutError:
        return JSONResponse(
            status_code=504,
            content={"error": "Request timeout"}
        )
```

### Q26: How do you enable request validation?
**A:**
```python
from pydantic import BaseModel, Field, validator

class ChatInput(BaseModel):
    message: str = Field(..., min_length=1, max_length=1000)
    temperature: float = Field(default=0.7, ge=0, le=2)

    @validator('message')
    def validate_message(cls, v):
        if not v.strip():
            raise ValueError('Message cannot be empty')
        return v

# Use in chain
chain = chain.with_types(input_type=ChatInput)
add_routes(app, chain, path="/chat")
```

### Q27: How do you configure SSL/TLS?
**A:**
```bash
# Generate self-signed cert (development)
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# Run with SSL
uvicorn main:app --ssl-keyfile=key.pem --ssl-certfile=cert.pem

# Production: Use reverse proxy (nginx) with Let's Encrypt
```

### Q28: How do you add API versioning?
**A:**
```python
from fastapi import FastAPI

app = FastAPI()

# Version 1
add_routes(app, chain_v1, path="/v1/chat")

# Version 2
add_routes(app, chain_v2, path="/v2/chat")

# Or use prefixes
v1_app = FastAPI()
add_routes(v1_app, chain_v1, path="/chat")

v2_app = FastAPI()
add_routes(v2_app, chain_v2, path="/chat")

app.mount("/v1", v1_app)
app.mount("/v2", v2_app)
```

### Q29: How do you configure environment variables?
**A:**
```python
import os
from dotenv import load_dotenv

load_dotenv()

# Use environment variables
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
ENV = os.getenv("ENV", "development")
PORT = int(os.getenv("PORT", "8000"))

llm = ChatOpenAI(api_key=OPENAI_API_KEY)
chain = prompt | llm

app = FastAPI()
add_routes(app, chain, path="/chat")

# .env file:
# OPENAI_API_KEY=sk-...
# ENV=production
# PORT=8000
```

### Q30: How do you add metrics collection?
**A:**
```python
from prometheus_client import Counter, Histogram, make_asgi_app
import time

# Metrics
request_count = Counter('requests_total', 'Total requests')
request_duration = Histogram('request_duration_seconds', 'Request duration')

@app.middleware("http")
async def metrics_middleware(request: Request, call_next):
    start_time = time.time()

    response = await call_next(request)

    request_count.inc()
    request_duration.observe(time.time() - start_time)

    return response

# Expose metrics endpoint
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)
```

### Q31: How do you configure database connections?
**A:**
```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# Database setup
DATABASE_URL = os.getenv("DATABASE_URL")
engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(bind=engine)

# Dependency
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# Use in custom endpoints
@app.post("/save_chat")
async def save_chat(data: dict, db: Session = Depends(get_db)):
    # Save to database
    pass
```

### Q32: How do you add request/response logging?
**A:**
```python
import json

@app.middleware("http")
async def log_request_response(request: Request, call_next):
    # Log request
    body = await request.body()
    logger.info(f"Request: {request.method} {request.url}")
    logger.info(f"Body: {body.decode()}")

    # Process
    response = await call_next(request)

    # Log response
    logger.info(f"Status: {response.status_code}")

    return response
```

### Q33: How do you configure caching?
**A:**
```python
from functools import lru_cache
import hashlib
import json

cache = {}

def cache_key(input_data):
    return hashlib.md5(json.dumps(input_data).encode()).hexdigest()

@app.post("/chat/invoke")
async def cached_invoke(request: Request):
    data = await request.json()
    key = cache_key(data)

    if key in cache:
        return cache[key]

    result = chain.invoke(data)
    cache[key] = result

    return result
```

### Q34: How do you add request ID tracking?
**A:**
```python
import uuid

@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    request.state.request_id = request_id

    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id

    return response
```

### Q35: How do you configure error notifications?
**A:**
```python
import sentry_sdk
from sentry_sdk.integrations.fastapi import FastApiIntegration

# Initialize Sentry
sentry_sdk.init(
    dsn="your-sentry-dsn",
    integrations=[FastApiIntegration()],
    traces_sample_rate=1.0
)

app = FastAPI()
add_routes(app, chain, path="/chat")

# Errors automatically sent to Sentry
```

---

## API Development

### Q36: How do you create a chat API with LangServe?
**A:**
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.messages import HumanMessage, AIMessage

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])

chain = prompt | ChatOpenAI()

add_routes(app, chain, path="/chat", playground_type="chat")

# Client usage:
# POST /chat/invoke
# {"input": "Hello", "history": []}
```

### Q37: How do you create a RAG API with LangServe?
**A:**
```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain.vectorstores import FAISS
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

# Setup vector store
vectorstore = FAISS.load_local("./index", OpenAIEmbeddings())
retriever = vectorstore.as_retriever()

# RAG chain
template = """Answer based on context:
{context}

Question: {question}
"""
prompt = ChatPromptTemplate.from_template(template)

chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | ChatOpenAI()
    | StrOutputParser()
)

add_routes(app, chain, path="/rag")

# Usage: POST /rag/invoke {"input": "What is...?"}
```

### Q38: How do you create an agent API with LangServe?
**A:**
```python
from langchain.agents import create_openai_functions_agent, AgentExecutor
from langchain_openai import ChatOpenAI
from langchain.tools import Tool

# Define tools
def search(query: str) -> str:
    return f"Search results for: {query}"

tools = [
    Tool(name="Search", func=search, description="Search the web")
]

# Create agent
llm = ChatOpenAI()
agent = create_openai_functions_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools)

add_routes(app, agent_executor, path="/agent")

# Usage: POST /agent/invoke {"input": "Search for..."}
```

### Q39: How do you add file upload support?
**A:**
```python
from fastapi import File, UploadFile
from langchain.document_loaders import PyPDFLoader
import tempfile

@app.post("/upload_pdf")
async def upload_pdf(file: UploadFile = File(...)):
    # Save uploaded file
    with tempfile.NamedTemporaryFile(delete=False, suffix=".pdf") as tmp:
        content = await file.read()
        tmp.write(content)
        tmp_path = tmp.name

    # Process with LangChain
    loader = PyPDFLoader(tmp_path)
    docs = loader.load()

    # Index documents
    vectorstore = FAISS.from_documents(docs, embeddings)
    vectorstore.save_local("./index")

    return {"status": "success", "pages": len(docs)}
```

### Q40: How do you implement conversation memory?
**A:**
```python
from langchain.memory import ChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

# In-memory store (use Redis/DB in production)
store = {}

def get_session_history(session_id: str):
    if session_id not in store:
        store[session_id] = ChatMessageHistory()
    return store[session_id]

# Wrap chain with memory
chain_with_history = RunnableWithMessageHistory(
    chain,
    get_session_history,
    input_messages_key="input",
    history_messages_key="history"
)

add_routes(app, chain_with_history, path="/chat")

# Usage: POST /chat/invoke
# {"input": "Hello", "config": {"configurable": {"session_id": "user123"}}}
```

### Q41: How do you add streaming responses?
**A:**
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_template("Tell me about {topic}")
chain = prompt | ChatOpenAI() | StrOutputParser()

add_routes(app, chain, path="/stream")

# Client usage:
from langserve import RemoteRunnable

chain = RemoteRunnable("http://localhost:8000/stream")

for chunk in chain.stream({"topic": "AI"}):
    print(chunk, end="", flush=True)
```

### Q42: How do you implement custom validation?
**A:**
```python
from pydantic import BaseModel, validator
from typing import List

class QueryInput(BaseModel):
    question: str
    filters: List[str] = []
    max_tokens: int = 100

    @validator('question')
    def question_not_empty(cls, v):
        if not v.strip():
            raise ValueError('Question cannot be empty')
        return v

    @validator('max_tokens')
    def valid_tokens(cls, v):
        if v < 10 or v > 4000:
            raise ValueError('max_tokens must be between 10 and 4000')
        return v

chain = chain.with_types(input_type=QueryInput)
add_routes(app, chain, path="/query")
```

### Q43: How do you add output formatting?
**A:**
```python
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

class Answer(BaseModel):
    answer: str = Field(description="The answer")
    confidence: float = Field(description="Confidence score 0-1")
    sources: List[str] = Field(description="Source documents")

parser = PydanticOutputParser(pydantic_object=Answer)

prompt = ChatPromptTemplate.from_template(
    "Answer the question.\n{format_instructions}\n\nQuestion: {question}"
)

chain = (
    {"question": RunnablePassthrough(), "format_instructions": lambda _: parser.get_format_instructions()}
    | prompt
    | ChatOpenAI()
    | parser
)

add_routes(app, chain, path="/structured")
```

### Q44: How do you implement batch processing API?
**A:**
```python
from typing import List
from pydantic import BaseModel

class BatchInput(BaseModel):
    questions: List[str]

@app.post("/batch_process")
async def batch_process(data: BatchInput):
    # Process in parallel
    inputs = [{"question": q} for q in data.questions]
    results = chain.batch(inputs)

    return {"results": results}

# Or use built-in batch endpoint:
# POST /chain/batch
# {"inputs": [{"question": "Q1"}, {"question": "Q2"}]}
```

### Q45: How do you add custom preprocessing?
**A:**
```python
from langchain_core.runnables import RunnableLambda

def preprocess(input_dict):
    # Custom preprocessing
    text = input_dict["text"]
    text = text.lower().strip()
    text = text.replace("bad_word", "***")
    return {"processed_text": text}

def postprocess(output):
    # Custom postprocessing
    return {"result": output.upper()}

chain = (
    RunnableLambda(preprocess)
    | prompt
    | ChatOpenAI()
    | RunnableLambda(postprocess)
)

add_routes(app, chain, path="/processed")
```

### Q46: How do you implement multi-modal input?
**A:**
```python
from langchain_core.messages import HumanMessage
from langchain_openai import ChatOpenAI
import base64

@app.post("/image_chat")
async def image_chat(
    text: str,
    image: UploadFile = File(...)
):
    # Read and encode image
    image_data = await image.read()
    base64_image = base64.b64encode(image_data).decode()

    # Create message with image
    message = HumanMessage(
        content=[
            {"type": "text", "text": text},
            {
                "type": "image_url",
                "image_url": f"data:image/jpeg;base64,{base64_image}"
            }
        ]
    )

    llm = ChatOpenAI(model="gpt-4-vision-preview")
    result = llm.invoke([message])

    return {"response": result.content}
```

### Q47: How do you implement pagination?
**A:**
```python
from pydantic import BaseModel
from typing import List

class PaginatedInput(BaseModel):
    query: str
    page: int = 1
    page_size: int = 10

@app.post("/search")
async def paginated_search(data: PaginatedInput):
    # Search and paginate
    all_results = search_function(data.query)

    start = (data.page - 1) * data.page_size
    end = start + data.page_size

    return {
        "results": all_results[start:end],
        "page": data.page,
        "total": len(all_results),
        "pages": (len(all_results) + data.page_size - 1) // data.page_size
    }
```

### Q48: How do you add webhook callbacks?
**A:**
```python
import httpx
from langchain.callbacks.base import BaseCallbackHandler

class WebhookCallback(BaseCallbackHandler):
    def __init__(self, webhook_url: str):
        self.webhook_url = webhook_url

    async def on_chain_end(self, outputs, **kwargs):
        async with httpx.AsyncClient() as client:
            await client.post(
                self.webhook_url,
                json={"status": "completed", "outputs": outputs}
            )

# Use in chain
webhook = WebhookCallback("https://example.com/webhook")
chain = chain.with_config(callbacks=[webhook])

add_routes(app, chain, path="/webhook")
```

### Q49: How do you implement API key management?
**A:**
```python
from fastapi import Header, HTTPException

# Store API keys (use database in production)
VALID_API_KEYS = {"key1": "user1", "key2": "user2"}

async def verify_api_key(x_api_key: str = Header()):
    if x_api_key not in VALID_API_KEYS:
        raise HTTPException(status_code=403, detail="Invalid API key")
    return VALID_API_KEYS[x_api_key]

@app.post("/chat/invoke")
async def protected_invoke(
    request: Request,
    user_id: str = Depends(verify_api_key)
):
    data = await request.json()
    # Add user context
    data["user_id"] = user_id
    result = chain.invoke(data)
    return result
```

### Q50: How do you add response caching?
**A:**
```python
from fastapi_cache import FastAPICache
from fastapi_cache.backends.redis import RedisBackend
from fastapi_cache.decorator import cache
from redis import asyncio as aioredis

@app.on_event("startup")
async def startup():
    redis = aioredis.from_url("redis://localhost")
    FastAPICache.init(RedisBackend(redis), prefix="langserve-cache")

@app.post("/chat/invoke")
@cache(expire=3600)  # Cache for 1 hour
async def cached_chat(request: Request):
    data = await request.json()
    return chain.invoke(data)
```

---

## Deployment

### Q51: How do you deploy LangServe to Docker?
**A:**
```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
# Build and run
docker build -t langserve-app .
docker run -p 8000:8000 -e OPENAI_API_KEY=sk-... langserve-app
```

### Q52: How do you deploy to Kubernetes?
**A:**
```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: langserve-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: langserve
  template:
    metadata:
      labels:
        app: langserve
    spec:
      containers:
      - name: langserve
        image: your-registry/langserve-app:latest
        ports:
        - containerPort: 8000
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: api-secrets
              key: openai-key
---
apiVersion: v1
kind: Service
metadata:
  name: langserve-service
spec:
  selector:
    app: langserve
  ports:
  - port: 80
    targetPort: 8000
  type: LoadBalancer
```

### Q53: How do you deploy to AWS Lambda?
**A:**
```python
# Use Mangum adapter
from mangum import Mangum

app = FastAPI()
add_routes(app, chain, path="/chat")

handler = Mangum(app)

# Deploy with:
# serverless framework, AWS SAM, or CDK
```

```yaml
# serverless.yml
service: langserve-app

provider:
  name: aws
  runtime: python3.11
  environment:
    OPENAI_API_KEY: ${env:OPENAI_API_KEY}

functions:
  api:
    handler: main.handler
    events:
      - httpApi: '*'
```

### Q54: How do you deploy to Google Cloud Run?
**A:**
```bash
# Build and deploy
gcloud builds submit --tag gcr.io/PROJECT_ID/langserve-app
gcloud run deploy langserve-app \
  --image gcr.io/PROJECT_ID/langserve-app \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars OPENAI_API_KEY=sk-...
```

### Q55: How do you deploy to Azure Container Apps?
**A:**
```bash
# Create container app
az containerapp create \
  --name langserve-app \
  --resource-group myResourceGroup \
  --environment myEnvironment \
  --image myregistry.azurecr.io/langserve-app:latest \
  --target-port 8000 \
  --ingress external \
  --env-vars OPENAI_API_KEY=secretref:openai-key
```

### Q56: How do you set up load balancing?
**A:**
```nginx
# nginx.conf
upstream langserve {
    server app1:8000;
    server app2:8000;
    server app3:8000;
}

server {
    listen 80;

    location / {
        proxy_pass http://langserve;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Q57: How do you implement auto-scaling?
**A:**
```yaml
# Kubernetes HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: langserve-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: langserve-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Q58: How do you add CI/CD pipeline?
**A:**
```yaml
# .github/workflows/deploy.yml
name: Deploy LangServe

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2

    - name: Build Docker image
      run: docker build -t langserve-app .

    - name: Push to registry
      run: |
        docker tag langserve-app registry/langserve-app:${{ github.sha }}
        docker push registry/langserve-app:${{ github.sha }}

    - name: Deploy to production
      run: kubectl set image deployment/langserve-app langserve=registry/langserve-app:${{ github.sha }}
```

### Q59: How do you configure secrets management?
**A:**
```python
# Using AWS Secrets Manager
import boto3
import json

def get_secret(secret_name):
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Load secrets at startup
secrets = get_secret("langserve/production")
OPENAI_API_KEY = secrets["OPENAI_API_KEY"]

llm = ChatOpenAI(api_key=OPENAI_API_KEY)
```

### Q60: How do you set up monitoring?
**A:**
```python
# Prometheus + Grafana
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()

# Auto-instrument
Instrumentator().instrument(app).expose(app)

add_routes(app, chain, path="/chat")

# Metrics available at /metrics
# Import to Grafana for visualization
```

### Q61: How do you implement blue-green deployment?
**A:**
```bash
# Deploy new version (green)
kubectl apply -f deployment-green.yaml

# Test green deployment
curl http://green.example.com/health

# Switch traffic (update service selector)
kubectl patch service langserve-service -p '{"spec":{"selector":{"version":"green"}}}'

# Monitor for issues
# If problems, rollback:
kubectl patch service langserve-service -p '{"spec":{"selector":{"version":"blue"}}}'
```

### Q62: How do you configure backup and recovery?
**A:**
```python
# Backup vector stores and state
import schedule
import boto3

def backup_to_s3():
    s3 = boto3.client('s3')

    # Backup FAISS index
    s3.upload_file(
        './faiss_index/index.faiss',
        'backup-bucket',
        f'backups/{datetime.now().isoformat()}/index.faiss'
    )

# Schedule daily backups
schedule.every().day.at("00:00").do(backup_to_s3)
```

### Q63: How do you implement disaster recovery?
**A:**
```yaml
# Multi-region deployment
# Region 1 (Primary)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: langserve-us-east
  namespace: production
spec:
  replicas: 3
  # ... deployment spec

---
# Region 2 (DR)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: langserve-us-west
  namespace: production
spec:
  replicas: 2
  # ... deployment spec

# Use global load balancer for failover
```

### Q64: How do you optimize cold start times?
**A:**
```python
# Lazy loading
from functools import lru_cache

@lru_cache()
def get_chain():
    # Load models on first request
    llm = ChatOpenAI()
    vectorstore = FAISS.load_local("./index", embeddings)
    return create_chain(llm, vectorstore)

@app.post("/chat/invoke")
async def invoke(data: dict):
    chain = get_chain()
    return chain.invoke(data)
```

### Q65: How do you implement zero-downtime deployment?
**A:**
```yaml
# Kubernetes rolling update
apiVersion: apps/v1
kind: Deployment
metadata:
  name: langserve-app
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0  # Keep all replicas available
  template:
    spec:
      containers:
      - name: langserve
        image: langserve:v2
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
```

---

## Advanced Features

### Q66: How do you implement custom serialization?
**A:**
```python
from langchain_core.load import Serializable

class CustomRunnable(Serializable):
    def invoke(self, input):
        # Custom logic
        return process(input)

    def to_json(self):
        return {"type": "custom", "config": self.config}

    @classmethod
    def from_json(cls, data):
        return cls(**data["config"])

add_routes(app, CustomRunnable(), path="/custom")
```

### Q67: How do you add request tracing?
**A:**
```python
from opentelemetry import trace
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

tracer = trace.get_tracer(__name__)

app = FastAPI()
FastAPIInstrumentor.instrument_app(app)

@app.post("/chat/invoke")
async def traced_invoke(data: dict):
    with tracer.start_as_current_span("chain_invoke"):
        result = chain.invoke(data)
        return result

# Export to Jaeger, Zipkin, etc.
```

### Q68: How do you implement feature flags?
**A:**
```python
from flagsmith import Flagsmith

flagsmith = Flagsmith(environment_key="YOUR_KEY")

@app.post("/chat/invoke")
async def feature_flagged_invoke(data: dict):
    flags = flagsmith.get_environment_flags()

    if flags.is_feature_enabled("use_gpt4"):
        chain = gpt4_chain
    else:
        chain = gpt35_chain

    return chain.invoke(data)
```

### Q69: How do you add A/B testing?
**A:**
```python
import random

@app.post("/chat/invoke")
async def ab_test_invoke(data: dict, user_id: str):
    # Assign to variant
    variant = "A" if hash(user_id) % 2 == 0 else "B"

    if variant == "A":
        result = chain_a.invoke(data)
    else:
        result = chain_b.invoke(data)

    # Log for analysis
    log_ab_test(user_id, variant, result)

    return result
```

### Q70: How do you implement request queuing?
**A:**
```python
from asyncio import Queue, create_task
import asyncio

request_queue = Queue(maxsize=100)

async def process_queue():
    while True:
        request, future = await request_queue.get()
        try:
            result = chain.invoke(request)
            future.set_result(result)
        except Exception as e:
            future.set_exception(e)

# Start queue processor
create_task(process_queue())

@app.post("/chat/invoke")
async def queued_invoke(data: dict):
    future = asyncio.Future()
    await request_queue.put((data, future))
    return await future
```

### Q71: How do you add response streaming with metadata?
**A:**
```python
from langchain_core.runnables import RunnableConfig

async def stream_with_metadata(input_data):
    config = RunnableConfig(callbacks=[...])

    async for chunk in chain.astream(input_data, config=config):
        yield {
            "type": "chunk",
            "data": chunk,
            "metadata": {
                "timestamp": time.time(),
                "model": "gpt-4"
            }
        }

@app.post("/chat/stream")
async def streaming_endpoint(data: dict):
    return StreamingResponse(
        stream_with_metadata(data),
        media_type="text/event-stream"
    )
```

### Q72: How do you implement circuit breaker?
**A:**
```python
from circuitbreaker import circuit

@circuit(failure_threshold=5, recovery_timeout=60)
def call_llm(prompt):
    return llm.invoke(prompt)

@app.post("/chat/invoke")
async def protected_invoke(data: dict):
    try:
        result = call_llm(data["prompt"])
        return {"result": result}
    except Exception as e:
        # Fallback
        return {"result": "Service temporarily unavailable", "error": str(e)}
```

### Q73: How do you add request deduplication?
**A:**
```python
import hashlib
from datetime import datetime, timedelta

request_cache = {}

def request_hash(data):
    return hashlib.sha256(str(data).encode()).hexdigest()

@app.post("/chat/invoke")
async def deduplicated_invoke(data: dict):
    req_hash = request_hash(data)

    # Check if duplicate recent request
    if req_hash in request_cache:
        cached_time, result = request_cache[req_hash]
        if datetime.now() - cached_time < timedelta(seconds=10):
            return result

    # Process new request
    result = chain.invoke(data)
    request_cache[req_hash] = (datetime.now(), result)

    return result
```

### Q74: How do you implement priority queues?
**A:**
```python
from asyncio import PriorityQueue
from enum import IntEnum

class Priority(IntEnum):
    HIGH = 1
    MEDIUM = 2
    LOW = 3

priority_queue = PriorityQueue()

@app.post("/chat/invoke")
async def priority_invoke(data: dict, priority: Priority = Priority.MEDIUM):
    future = asyncio.Future()
    await priority_queue.put((priority, (data, future)))
    return await future
```

### Q75: How do you add dynamic chain selection?
**A:**
```python
chains = {
    "summarize": summarization_chain,
    "qa": qa_chain,
    "chat": chat_chain,
    "translate": translation_chain
}

@app.post("/dynamic/invoke")
async def dynamic_invoke(data: dict):
    task_type = data.get("task_type", "chat")

    if task_type not in chains:
        raise HTTPException(status_code=400, detail="Invalid task type")

    chain = chains[task_type]
    return chain.invoke(data)
```

### Q76: How do you implement request throttling per user?
**A:**
```python
from collections import defaultdict
from datetime import datetime, timedelta

user_requests = defaultdict(list)
MAX_REQUESTS = 10
WINDOW = timedelta(minutes=1)

@app.post("/chat/invoke")
async def throttled_invoke(data: dict, user_id: str):
    now = datetime.now()

    # Clean old requests
    user_requests[user_id] = [
        t for t in user_requests[user_id]
        if now - t < WINDOW
    ]

    # Check limit
    if len(user_requests[user_id]) >= MAX_REQUESTS:
        raise HTTPException(status_code=429, detail="Rate limit exceeded")

    user_requests[user_id].append(now)
    return chain.invoke(data)
```

### Q77: How do you add response compression?
**A:**
```python
from fastapi.middleware.gzip import GZipMiddleware

app.add_middleware(GZipMiddleware, minimum_size=1000)

add_routes(app, chain, path="/chat")

# Responses automatically compressed if > 1000 bytes
```

### Q78: How do you implement request replay?
**A:**
```python
import json

# Log all requests
@app.middleware("http")
async def log_requests(request: Request, call_next):
    body = await request.body()

    # Save request
    with open(f"logs/{datetime.now().isoformat()}.json", "w") as f:
        json.dump({
            "url": str(request.url),
            "method": request.method,
            "body": body.decode()
        }, f)

    return await call_next(request)

# Replay script
def replay_requests(log_file):
    with open(log_file) as f:
        request_data = json.load(f)

    response = httpx.post(
        request_data["url"],
        json=json.loads(request_data["body"])
    )
    print(response.json())
```

### Q79: How do you add custom metrics?
**A:**
```python
from prometheus_client import Counter, Histogram, Gauge

# Custom metrics
chain_invocations = Counter('chain_invocations_total', 'Total chain invocations', ['chain_type'])
chain_latency = Histogram('chain_latency_seconds', 'Chain execution latency', ['chain_type'])
active_requests = Gauge('active_requests', 'Number of active requests')

@app.post("/chat/invoke")
async def metered_invoke(data: dict):
    active_requests.inc()
    chain_invocations.labels(chain_type="chat").inc()

    start_time = time.time()
    try:
        result = chain.invoke(data)
        return result
    finally:
        chain_latency.labels(chain_type="chat").observe(time.time() - start_time)
        active_requests.dec()
```

### Q80: How do you implement graceful shutdown?
**A:**
```python
import signal
import sys

shutdown_event = asyncio.Event()

def signal_handler(sig, frame):
    print("Shutting down gracefully...")
    shutdown_event.set()

signal.signal(signal.SIGINT, signal_handler)
signal.signal(signal.SIGTERM, signal_handler)

@app.on_event("shutdown")
async def shutdown():
    # Wait for in-flight requests
    await shutdown_event.wait()

    # Cleanup
    await cleanup_resources()
    print("Shutdown complete")
```

---

## Production & Monitoring

### Q81: How do you implement comprehensive logging?
**A:**
```python
import logging
from pythonjsonlogger import jsonlogger

# Structured logging
logger = logging.getLogger()
logHandler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter()
logHandler.setFormatter(formatter)
logger.addHandler(logHandler)
logger.setLevel(logging.INFO)

@app.middleware("http")
async def log_requests(request: Request, call_next):
    logger.info("request_started", extra={
        "method": request.method,
        "url": str(request.url),
        "client_ip": request.client.host
    })

    start_time = time.time()
    response = await call_next(request)

    logger.info("request_completed", extra={
        "method": request.method,
        "url": str(request.url),
        "status_code": response.status_code,
        "duration": time.time() - start_time
    })

    return response
```

### Q82: How do you monitor token usage?
**A:**
```python
from langchain.callbacks import get_openai_callback

token_usage_total = Counter('token_usage_total', 'Total tokens used', ['token_type'])

@app.post("/chat/invoke")
async def monitored_invoke(data: dict):
    with get_openai_callback() as cb:
        result = chain.invoke(data)

        # Track metrics
        token_usage_total.labels(token_type="prompt").inc(cb.prompt_tokens)
        token_usage_total.labels(token_type="completion").inc(cb.completion_tokens)

        logger.info("token_usage", extra={
            "prompt_tokens": cb.prompt_tokens,
            "completion_tokens": cb.completion_tokens,
            "total_cost": cb.total_cost
        })

        return result
```

### Q83: How do you implement alerting?
**A:**
```python
import httpx

async def send_alert(message: str, severity: str):
    # Send to Slack
    await httpx.post(
        "https://hooks.slack.com/...",
        json={"text": f"[{severity}] {message}"}
    )

    # Send to PagerDuty for critical alerts
    if severity == "critical":
        await httpx.post(
            "https://events.pagerduty.com/v2/enqueue",
            json={
                "routing_key": "YOUR_KEY",
                "event_action": "trigger",
                "payload": {
                    "summary": message,
                    "severity": "critical"
                }
            }
        )

# Use in error handlers
@app.exception_handler(Exception)
async def alert_on_error(request: Request, exc: Exception):
    await send_alert(f"Error in {request.url}: {str(exc)}", "critical")
    return JSONResponse(status_code=500, content={"error": "Internal server error"})
```

### Q84: How do you track SLA metrics?
**A:**
```python
from prometheus_client import Histogram, Counter

latency_sla = Histogram('request_latency_sla', 'Request latency buckets', buckets=[0.1, 0.5, 1.0, 2.0, 5.0])
sla_violations = Counter('sla_violations_total', 'Total SLA violations')

SLA_THRESHOLD = 2.0  # 2 seconds

@app.middleware("http")
async def track_sla(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    duration = time.time() - start_time

    latency_sla.observe(duration)

    if duration > SLA_THRESHOLD:
        sla_violations.inc()
        logger.warning("sla_violation", extra={
            "url": str(request.url),
            "duration": duration
        })

    return response
```

### Q85: How do you implement performance profiling?
**A:**
```python
import cProfile
import pstats
from io import StringIO

@app.post("/chat/invoke")
async def profiled_invoke(data: dict, profile: bool = False):
    if not profile:
        return chain.invoke(data)

    # Profile execution
    profiler = cProfile.Profile()
    profiler.enable()

    result = chain.invoke(data)

    profiler.disable()
    s = StringIO()
    ps = pstats.Stats(profiler, stream=s).sort_stats('cumulative')
    ps.print_stats()

    logger.info("profile_results", extra={"profile": s.getvalue()})

    return result
```

### Q86: How do you monitor vector store performance?
**A:**
```python
from contextlib import contextmanager

search_latency = Histogram('vector_search_latency', 'Vector search latency')
search_results = Histogram('vector_search_results', 'Number of results returned')

@contextmanager
def monitor_search():
    start_time = time.time()
    try:
        yield
    finally:
        search_latency.observe(time.time() - start_time)

# Use in retrieval
def monitored_retrieval(query: str):
    with monitor_search():
        results = vectorstore.similarity_search(query, k=5)
        search_results.observe(len(results))
        return results
```

### Q87: How do you implement cost optimization?
**A:**
```python
# Token counting before LLM call
from langchain.callbacks import get_openai_callback
import tiktoken

def estimate_cost(prompt: str, model: str = "gpt-4"):
    encoding = tiktoken.encoding_for_model(model)
    tokens = len(encoding.encode(prompt))

    # Cost per 1K tokens
    costs = {"gpt-4": 0.03, "gpt-3.5-turbo": 0.002}
    estimated = (tokens / 1000) * costs.get(model, 0.002)

    return tokens, estimated

@app.post("/chat/invoke")
async def cost_aware_invoke(data: dict, max_cost: float = 1.0):
    tokens, estimated_cost = estimate_cost(data["prompt"])

    if estimated_cost > max_cost:
        # Use cheaper model
        chain = gpt35_chain
    else:
        chain = gpt4_chain

    return chain.invoke(data)
```

### Q88: How do you implement usage quotas?
**A:**
```python
from datetime import datetime
import redis

redis_client = redis.Redis()

@app.post("/chat/invoke")
async def quota_limited_invoke(data: dict, user_id: str):
    # Check daily quota
    today = datetime.now().date().isoformat()
    key = f"quota:{user_id}:{today}"

    current_usage = int(redis_client.get(key) or 0)
    user_quota = get_user_quota(user_id)  # e.g., 100 requests/day

    if current_usage >= user_quota:
        raise HTTPException(
            status_code=429,
            detail=f"Daily quota exceeded. Limit: {user_quota}"
        )

    # Process request
    result = chain.invoke(data)

    # Increment usage
    redis_client.incr(key)
    redis_client.expire(key, 86400)  # Expire after 24 hours

    return result
```

### Q89: How do you monitor model performance degradation?
**A:**
```python
from collections import deque

# Track recent error rates
error_window = deque(maxlen=100)

@app.post("/chat/invoke")
async def monitored_quality_invoke(data: dict):
    try:
        result = chain.invoke(data)
        error_window.append(0)
        return result
    except Exception as e:
        error_window.append(1)

        # Check error rate
        error_rate = sum(error_window) / len(error_window)
        if error_rate > 0.1:  # 10% error rate
            await send_alert(
                f"High error rate detected: {error_rate:.2%}",
                "warning"
            )

        raise
```

### Q90: How do you implement audit logging?
**A:**
```python
import json
from datetime import datetime

@app.middleware("http")
async def audit_log(request: Request, call_next):
    # Log request
    body = await request.body()

    audit_entry = {
        "timestamp": datetime.utcnow().isoformat(),
        "user_id": request.headers.get("X-User-ID"),
        "method": request.method,
        "path": str(request.url),
        "request_body": body.decode(),
        "ip_address": request.client.host
    }

    response = await call_next(request)

    # Log response
    audit_entry["status_code"] = response.status_code

    # Write to audit log (database, S3, etc.)
    with open(f"audit_logs/{datetime.now().date()}.jsonl", "a") as f:
        f.write(json.dumps(audit_entry) + "\n")

    return response
```

### Q91: How do you implement distributed tracing?
**A:**
```python
from opentelemetry import trace
from opentelemetry.exporter.jaeger import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# Setup tracing
trace.set_tracer_provider(TracerProvider())
jaeger_exporter = JaegerExporter(
    agent_host_name="localhost",
    agent_port=6831,
)
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(jaeger_exporter)
)

tracer = trace.get_tracer(__name__)

@app.post("/chat/invoke")
async def traced_invoke(data: dict):
    with tracer.start_as_current_span("chat_invoke") as span:
        span.set_attribute("user_query", data.get("query", ""))

        with tracer.start_as_current_span("retrieval"):
            docs = retriever.get_relevant_documents(data["query"])

        with tracer.start_as_current_span("llm_call"):
            result = llm.invoke(docs)

        return result
```

### Q92: How do you implement canary deployments?
**A:**
```python
import random

CANARY_PERCENTAGE = 10  # 10% traffic to canary

@app.post("/chat/invoke")
async def canary_invoke(data: dict):
    # Route percentage of traffic to canary
    if random.randint(1, 100) <= CANARY_PERCENTAGE:
        logger.info("routing_to_canary")
        return canary_chain.invoke(data)
    else:
        return stable_chain.invoke(data)
```

### Q93: How do you implement response validation?
**A:**
```python
from pydantic import BaseModel, validator

class ValidatedResponse(BaseModel):
    answer: str
    confidence: float

    @validator('answer')
    def answer_not_empty(cls, v):
        if not v.strip():
            raise ValueError('Answer cannot be empty')
        return v

    @validator('confidence')
    def valid_confidence(cls, v):
        if not 0 <= v <= 1:
            raise ValueError('Confidence must be between 0 and 1')
        return v

@app.post("/chat/invoke")
async def validated_invoke(data: dict):
    result = chain.invoke(data)

    # Validate response
    try:
        validated = ValidatedResponse(**result)
        return validated.dict()
    except Exception as e:
        logger.error(f"Response validation failed: {e}")
        raise HTTPException(status_code=500, detail="Invalid response generated")
```

### Q94: How do you monitor infrastructure metrics?
**A:**
```python
import psutil
from prometheus_client import Gauge

# System metrics
cpu_usage = Gauge('cpu_usage_percent', 'CPU usage percentage')
memory_usage = Gauge('memory_usage_percent', 'Memory usage percentage')
disk_usage = Gauge('disk_usage_percent', 'Disk usage percentage')

@app.on_event("startup")
async def start_monitoring():
    async def collect_metrics():
        while True:
            cpu_usage.set(psutil.cpu_percent())
            memory_usage.set(psutil.virtual_memory().percent)
            disk_usage.set(psutil.disk_usage('/').percent)
            await asyncio.sleep(60)  # Update every minute

    asyncio.create_task(collect_metrics())
```

### Q95: How do you implement data retention policies?
**A:**
```python
from datetime import datetime, timedelta
import os

@app.on_event("startup")
async def start_cleanup():
    async def cleanup_old_logs():
        while True:
            # Delete logs older than 30 days
            cutoff = datetime.now() - timedelta(days=30)

            for log_file in os.listdir("logs"):
                file_path = os.path.join("logs", log_file)
                file_time = datetime.fromtimestamp(os.path.getctime(file_path))

                if file_time < cutoff:
                    os.remove(file_path)
                    logger.info(f"Deleted old log: {log_file}")

            await asyncio.sleep(86400)  # Run daily

    asyncio.create_task(cleanup_old_logs())
```

---

## Best Practices & Troubleshooting

### Q96: What are LangServe best practices?
**A:**
- **Use async**: Always use async endpoints for better concurrency
- **Enable caching**: Cache frequent queries to reduce costs
- **Add monitoring**: Track latency, costs, and errors
- **Implement auth**: Never expose APIs without authentication
- **Rate limit**: Protect against abuse with rate limiting
- **Version APIs**: Use /v1/, /v2/ prefixes for versioning
- **Handle errors**: Implement comprehensive error handling
- **Test thoroughly**: Unit test chains before deploying
- **Use streaming**: For better UX with long responses
- **Document APIs**: Auto-generated OpenAPI docs at /docs

### Q97: How do you debug LangServe issues?
**A:**
```python
import logging

# Enable debug logging
logging.basicConfig(level=logging.DEBUG)

# Verbose chain execution
chain = chain.with_config(verbose=True)

# Add debug endpoint
@app.get("/debug/chain_info")
async def debug_info():
    return {
        "input_schema": chain.input_schema.schema(),
        "output_schema": chain.output_schema.schema(),
        "config": chain.config
    }

# Test endpoints individually
if __name__ == "__main__":
    # Test locally
    result = chain.invoke({"input": "test"})
    print(result)
```

### Q98: What are common LangServe errors and fixes?
**A:**
- **"Chain not serializable"**: Ensure all components are LangChain runnables
- **CORS errors**: Add CORSMiddleware with proper origins
- **Timeout errors**: Increase timeout in uvicorn or add timeout middleware
- **Memory leaks**: Use connection pooling, close resources properly
- **High latency**: Enable caching, use faster models, optimize chains
- **Rate limit errors**: Implement exponential backoff, use rate limiters
- **Token limit exceeded**: Chunk large inputs, use summarization
- **Streaming not working**: Ensure LLM supports streaming, use proper client

### Q99: How do you optimize LangServe performance?
**A:**
```python
# 1. Use connection pooling
from langchain.llms import OpenAI

llm = OpenAI(
    max_retries=3,
    request_timeout=30,
    max_tokens=500  # Limit response length
)

# 2. Enable caching
import langchain
from langchain.cache import RedisCache
langchain.llm_cache = RedisCache()

# 3. Use async and batch
@app.post("/batch")
async def optimized_batch(inputs: List[dict]):
    results = await chain.abatch(inputs)
    return results

# 4. Optimize vector search
vectorstore = FAISS.load_local("./index", embeddings)
retriever = vectorstore.as_retriever(
    search_kwargs={"k": 3}  # Reduce from default 4
)

# 5. Use worker processes
# uvicorn main:app --workers 4
```

### Q100: What's the future of LangServe?
**A:**
- **Better streaming**: Enhanced SSE and WebSocket support
- **Built-in auth**: Native authentication and authorization
- **Auto-scaling**: Intelligent scaling based on load
- **Observability**: Deeper integration with LangSmith
- **Edge deployment**: Support for edge runtimes (Cloudflare Workers, Deno Deploy)
- **gRPC support**: For higher performance internal services
- **GraphQL**: Alternative API paradigm for complex queries
- **Multi-modal**: Better support for images, audio, video
- **Caching layer**: Built-in intelligent caching
- **SDK generation**: Auto-generate client SDKs in multiple languages

LangServe is becoming the standard for deploying LangChain applications!
