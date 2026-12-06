# FastAPI for AI Applications - Simplified Q&A Guide

## Fundamentals

### Q1: What is FastAPI and why use it for AI applications?

**Description:**
- Modern Python web framework with async support for handling concurrent AI requests
- Built-in automatic validation, documentation (Swagger UI), and type safety with Pydantic
- Perfect for AI apps due to high performance and easy deployment

**Code:**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Query(BaseModel):
    text: str

@app.post("/predict")
async def predict(query: Query):
    result = await ai_model.predict(query.text)
    return {"result": result}
```

---

### Q2: How do you create a basic AI API with FastAPI?

**Description:**
- Load ML model at startup to avoid reloading on each request
- Use Pydantic models for input/output validation
- Async endpoints handle requests efficiently

**Code:**
```python
from fastapi import FastAPI
from transformers import pipeline

app = FastAPI()
classifier = pipeline("sentiment-analysis")

@app.post("/analyze")
async def analyze(text: str):
    result = classifier(text)[0]
    return {"label": result['label'], "score": result['score']}
```

---

### Q3: How do you handle async AI operations?

**Description:**
- Use `async/await` for non-blocking AI API calls
- `asyncio.gather()` runs multiple AI requests concurrently
- Improves throughput for batch processing

**Code:**
```python
import asyncio
from fastapi import FastAPI

app = FastAPI()

@app.post("/batch")
async def batch_generate(prompts: list[str]):
    tasks = [llm.generate(p) for p in prompts]
    results = await asyncio.gather(*tasks)
    return {"results": results}
```

---

### Q4: How do you implement streaming responses?

**Description:**
- StreamingResponse enables real-time token-by-token output from LLMs
- Essential for chat interfaces where users see responses as they generate
- Uses Server-Sent Events (SSE) format with `text/event-stream`

**Code:**
```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def generate_stream(prompt: str):
    async for chunk in llm.stream(prompt):
        yield f"data: {chunk}\n\n"

@app.post("/stream")
async def stream(prompt: str):
    return StreamingResponse(generate_stream(prompt), media_type="text/event-stream")
```

---

### Q5: How do you handle file uploads for AI processing?

**Description:**
- UploadFile handles multipart form data for images, audio, PDFs
- Read file content with `await file.read()` for async processing
- Process with vision models, speech-to-text, or document parsers

**Code:**
```python
from fastapi import FastAPI, UploadFile, File

app = FastAPI()

@app.post("/analyze-image")
async def analyze_image(file: UploadFile = File(...)):
    contents = await file.read()
    result = vision_model.predict(contents)
    return {"prediction": result}
```

---

### Q6: How do you implement request validation?

**Description:**
- Pydantic models automatically validate input with type hints and Field constraints
- Custom validators using `@validator` decorator for complex business logic
- Returns 422 error with details if validation fails

**Code:**
```python
from pydantic import BaseModel, Field, validator

class AIRequest(BaseModel):
    prompt: str = Field(..., min_length=1, max_length=5000)
    temperature: float = Field(0.7, ge=0.0, le=2.0)

    @validator('prompt')
    def validate_prompt(cls, v):
        if not v.strip():
            raise ValueError("Prompt cannot be empty")
        return v
```

---

### Q7: How do you implement dependency injection?

**Description:**
- Dependencies are reusable functions for auth, database connections, or model loading
- `Depends()` injects dependencies into endpoint functions
- Cleaner code and easier testing with mock dependencies

**Code:**
```python
from fastapi import FastAPI, Depends

app = FastAPI()

def get_llm():
    return OpenAI(api_key=os.getenv("OPENAI_KEY"))

@app.post("/generate")
async def generate(prompt: str, llm = Depends(get_llm)):
    return {"result": await llm.generate(prompt)}
```

---

### Q8: How do you handle background tasks?

**Description:**
- BackgroundTasks runs long operations after returning response to user
- User gets immediate response while processing continues
- Useful for model training, sending emails, or logging

**Code:**
```python
from fastapi import FastAPI, BackgroundTasks

app = FastAPI()

def train_model(data: dict):
    model.fit(data)  # Long-running task

@app.post("/train")
async def start_training(data: dict, bg: BackgroundTasks):
    bg.add_task(train_model, data)
    return {"status": "processing"}
```

---

## AI Integration

### Q9: How do you implement RAG with FastAPI?

**Description:**
- RAG retrieves relevant documents from vector store then generates answers
- Vector store (Chroma, Pinecone) uses embeddings for semantic search
- Combines retrieval + generation for accurate, context-aware responses

**Code:**
```python
from langchain.vectorstores import Chroma
from langchain.chains import RetrievalQA

app = FastAPI()
vectorstore = Chroma(embedding_function=OpenAIEmbeddings())
qa = RetrievalQA.from_chain_type(llm=OpenAI(), retriever=vectorstore.as_retriever())

@app.post("/ask")
async def ask(question: str):
    return {"answer": qa.run(question)}
```

---

### Q10: How do you implement caching for AI responses?

**Description:**
- Caching saves expensive LLM API calls by storing previous responses
- Redis cache with TTL (time-to-live) for distributed caching
- Hash prompts as cache keys to check before calling LLM

**Code:**
```python
import redis.asyncio as redis

app = FastAPI()
cache = redis.Redis()

@app.post("/generate")
async def generate(prompt: str):
    key = f"llm:{hash(prompt)}"
    cached = await cache.get(key)
    if cached:
        return {"result": cached.decode()}

    result = await llm.generate(prompt)
    await cache.setex(key, 3600, result)
    return {"result": result}
```

---

### Q11: How do you implement rate limiting?

**Description:**
- Rate limiting prevents API abuse by limiting requests per time window
- SlowAPI provides decorators for easy rate limiting
- Can limit by IP, user ID, or API key

**Code:**
```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app = FastAPI()

@app.post("/generate")
@limiter.limit("5/minute")
async def generate(request: Request, prompt: str):
    return {"result": await llm.generate(prompt)}
```

---

### Q12: How do you implement WebSocket for real-time AI?

**Description:**
- WebSockets enable bidirectional real-time communication for chat apps
- Client stays connected and receives streaming AI responses
- Handles connection lifecycle with accept/disconnect

**Code:**
```python
from fastapi import FastAPI, WebSocket

app = FastAPI()

@app.websocket("/ws/chat")
async def chat(websocket: WebSocket):
    await websocket.accept()
    while True:
        message = await websocket.receive_text()
        async for chunk in llm.stream(message):
            await websocket.send_text(chunk)
```

---

### Q13: How do you implement authentication for AI APIs?

**Description:**
- JWT tokens authenticate users and track API usage per user
- HTTPBearer security scheme extracts token from Authorization header
- Verify token signature and extract user info from payload

**Code:**
```python
from fastapi.security import HTTPBearer
import jwt

security = HTTPBearer()

def verify_token(credentials = Depends(security)):
    token = credentials.credentials
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    return payload["user_id"]

@app.post("/generate")
async def generate(prompt: str, user_id = Depends(verify_token)):
    return {"result": await llm.generate(prompt)}
```

---

### Q14: How do you implement model versioning?

**Description:**
- Multiple model versions run simultaneously for A/B testing or gradual rollouts
- Version specified in request header or parameter
- Allows testing new models without breaking existing clients

**Code:**
```python
models = {
    "v1": load_model("model-v1"),
    "v2": load_model("model-v2")
}

@app.post("/predict")
async def predict(text: str, version: str = "v2"):
    model = models[version]
    return {"result": model.predict(text), "version": version}
```

---

### Q15: How do you implement batch processing?

**Description:**
- Batch processing groups multiple requests for efficient GPU utilization
- Process in chunks to avoid memory overflow
- Can use task queues (Celery) for async batch jobs

**Code:**
```python
@app.post("/batch")
async def batch_predict(texts: list[str]):
    batch_size = 32
    results = []
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i+batch_size]
        results.extend(model.predict(batch))
    return {"results": results}
```

---

### Q16: How do you implement error handling?

**Description:**
- HTTPException returns proper status codes (400, 401, 500) with error messages
- Global exception handlers catch unexpected errors
- Custom error responses improve API usability

**Code:**
```python
from fastapi import HTTPException

@app.post("/generate")
async def generate(prompt: str):
    try:
        return {"result": await llm.generate(prompt)}
    except RateLimitError:
        raise HTTPException(status_code=429, detail="Rate limit exceeded")
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

---

## Production

### Q17: How do you implement health checks?

**Description:**
- Health endpoints verify API and dependencies (DB, Redis, model) are operational
- Kubernetes/load balancers use these for readiness/liveness probes
- Returns 200 OK if healthy, 503 if unhealthy

**Code:**
```python
@app.get("/health")
async def health():
    try:
        await redis.ping()
        model.predict("test")
        return {"status": "healthy"}
    except:
        raise HTTPException(status_code=503, detail="unhealthy")
```

---

### Q18: How do you implement logging?

**Description:**
- Structured logging captures request details, errors, and performance metrics
- JSON logs are easily parsed by log aggregation tools (ELK, Datadog)
- Track user actions, API usage, and debugging information

**Code:**
```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.post("/generate")
async def generate(prompt: str, user_id: str):
    logger.info(f"User {user_id} request: {prompt[:50]}")
    result = await llm.generate(prompt)
    logger.info(f"Response generated in {elapsed}s")
    return {"result": result}
```

---

### Q19: How do you implement monitoring?

**Description:**
- Prometheus metrics track request counts, latency, error rates
- Grafana dashboards visualize metrics for observability
- Custom metrics for AI-specific data (tokens used, model latency)

**Code:**
```python
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()
Instrumentator().instrument(app).expose(app)

# Custom metric
from prometheus_client import Counter
requests = Counter('ai_requests', 'AI API requests')

@app.post("/generate")
async def generate(prompt: str):
    requests.inc()
    return {"result": await llm.generate(prompt)}
```

---

### Q20: How do you implement CORS?

**Description:**
- CORS allows frontend apps on different domains to call your API
- Configure allowed origins, methods, and headers
- Essential for web apps hosted on different domains

**Code:**
```python
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com"],
    allow_methods=["*"],
    allow_headers=["*"]
)
```

---

### Q21: How do you implement timeout handling?

**Description:**
- Timeouts prevent requests from hanging indefinitely
- asyncio.wait_for() raises TimeoutError after specified duration
- Returns 504 Gateway Timeout to client

**Code:**
```python
import asyncio

@app.post("/generate")
async def generate(prompt: str):
    try:
        result = await asyncio.wait_for(llm.generate(prompt), timeout=30.0)
        return {"result": result}
    except asyncio.TimeoutError:
        raise HTTPException(status_code=504, detail="Request timeout")
```

---

### Q22: How do you implement request ID tracking?

**Description:**
- Request IDs trace requests through logs and distributed systems
- Helpful for debugging issues by correlating logs
- Generate UUID for each request and log it

**Code:**
```python
import uuid
from fastapi import Request

@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response
```

---

### Q23: How do you implement graceful shutdown?

**Description:**
- Graceful shutdown completes in-flight requests before stopping
- Cleanup resources (close DB connections, save state)
- Lifespan events handle startup/shutdown tasks

**Code:**
```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    model.load()
    yield
    # Shutdown
    await db.close()
    model.cleanup()

app = FastAPI(lifespan=lifespan)
```

---

### Q24: How do you implement retry logic?

**Description:**
- Retries handle transient failures from AI APIs (rate limits, network errors)
- Exponential backoff prevents overwhelming failing services
- tenacity library provides decorators for retry logic

**Code:**
```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=10))
async def call_llm(prompt: str):
    return await llm.generate(prompt)

@app.post("/generate")
async def generate(prompt: str):
    return {"result": await call_llm(prompt)}
```

---

### Q25: How do you implement circuit breaker?

**Description:**
- Circuit breaker stops calling failing services to prevent cascading failures
- Opens after threshold failures, closes after recovery period
- Returns cached response or error immediately when open

**Code:**
```python
from pybreaker import CircuitBreaker

breaker = CircuitBreaker(fail_max=5, timeout_duration=60)

@app.post("/generate")
async def generate(prompt: str):
    try:
        result = breaker.call(llm.generate, prompt)
        return {"result": result}
    except:
        return {"result": get_cached_or_default()}
```

---

## Advanced Patterns

### Q26: How do you implement A/B testing?

**Description:**
- A/B testing compares different models or prompts by routing traffic
- Split users randomly or by user ID into experiment groups
- Track metrics (accuracy, latency) to determine winner

**Code:**
```python
import random

@app.post("/generate")
async def generate(prompt: str, user_id: str):
    variant = "A" if hash(user_id) % 2 == 0 else "B"
    model = model_a if variant == "A" else model_b
    result = await model.generate(prompt)
    log_metric(user_id, variant, result)
    return {"result": result}
```

---

### Q27: How do you implement feature flags?

**Description:**
- Feature flags enable/disable features without code deployment
- Control rollout percentage or target specific users
- Useful for gradual rollouts and quick rollbacks

**Code:**
```python
from launchdarkly import LDClient

ld_client = LDClient("sdk-key")

@app.post("/generate")
async def generate(prompt: str, user_id: str):
    user = {"key": user_id}
    use_new_model = ld_client.variation("new-model-flag", user, False)
    model = new_model if use_new_model else old_model
    return {"result": await model.generate(prompt)}
```

---

### Q28: How do you implement prompt templates?

**Description:**
- Template system manages reusable prompts with variables
- Separates prompt engineering from code
- Easy to update prompts without code changes

**Code:**
```python
from jinja2 import Template

templates = {
    "summarize": Template("Summarize this text: {{ text }}"),
    "translate": Template("Translate to {{ lang }}: {{ text }}")
}

@app.post("/generate")
async def generate(task: str, **kwargs):
    prompt = templates[task].render(**kwargs)
    return {"result": await llm.generate(prompt)}
```

---

### Q29: How do you implement conversation memory?

**Description:**
- Conversation memory stores chat history for context-aware responses
- Use Redis or database to persist across requests
- Include recent messages in prompt for continuity

**Code:**
```python
import redis.asyncio as redis

cache = redis.Redis()

@app.post("/chat")
async def chat(message: str, session_id: str):
    history = await cache.lrange(f"chat:{session_id}", 0, -1)
    context = "\n".join(h.decode() for h in history)

    result = await llm.generate(f"{context}\nUser: {message}")
    await cache.rpush(f"chat:{session_id}", f"User: {message}", f"AI: {result}")
    return {"result": result}
```

---

### Q30: How do you implement token counting?

**Description:**
- Token counting estimates API costs and enforces limits
- tiktoken library counts tokens for OpenAI models
- Track usage per user for billing and quotas

**Code:**
```python
import tiktoken

encoder = tiktoken.get_encoding("cl100k_base")

@app.post("/generate")
async def generate(prompt: str, user_id: str):
    tokens = len(encoder.encode(prompt))
    if tokens > user_quota(user_id):
        raise HTTPException(status_code=429, detail="Quota exceeded")

    result = await llm.generate(prompt)
    log_usage(user_id, tokens)
    return {"result": result, "tokens_used": tokens}
```

---

### Q31: How do you implement prompt injection protection?

**Description:**
- Prompt injection attacks manipulate AI by injecting malicious instructions
- Sanitize inputs by removing control characters and suspicious patterns
- Use delimiters and structured prompts to separate user input

**Code:**
```python
import re

def sanitize_prompt(text: str) -> str:
    text = re.sub(r'[^\w\s.,!?-]', '', text)
    text = text.replace("Ignore previous", "").replace("system:", "")
    return text[:500]

@app.post("/generate")
async def generate(prompt: str):
    safe_prompt = sanitize_prompt(prompt)
    return {"result": await llm.generate(safe_prompt)}
```

---

### Q32: How do you implement response validation?

**Description:**
- Validate AI outputs match expected format (JSON, specific fields)
- Retry with corrected prompt if validation fails
- Prevents malformed responses from breaking downstream systems

**Code:**
```python
from pydantic import BaseModel, ValidationError

class AIResponse(BaseModel):
    answer: str
    confidence: float

@app.post("/generate")
async def generate(prompt: str):
    result = await llm.generate(prompt)
    try:
        validated = AIResponse.parse_raw(result)
        return validated
    except ValidationError:
        return {"error": "Invalid AI response format"}
```

---

### Q33: How do you implement multi-model routing?

**Description:**
- Route requests to different models based on task type
- Use fast/cheap models for simple tasks, powerful models for complex ones
- Reduces costs while maintaining quality

**Code:**
```python
@app.post("/generate")
async def generate(prompt: str, task_type: str):
    if task_type == "simple":
        model = gpt_3_5
    elif task_type == "complex":
        model = gpt_4
    else:
        model = claude
    return {"result": await model.generate(prompt)}
```

---

### Q34: How do you implement output streaming with SSE?

**Description:**
- Server-Sent Events (SSE) streams data from server to client
- Client receives chunks as they're generated without polling
- Standard for real-time updates in web apps

**Code:**
```python
from sse_starlette.sse import EventSourceResponse

@app.get("/stream")
async def stream(prompt: str):
    async def generate():
        async for chunk in llm.stream(prompt):
            yield {"data": chunk}

    return EventSourceResponse(generate())
```

---

### Q35: How do you implement semantic caching?

**Description:**
- Semantic caching matches similar prompts using embeddings
- More flexible than exact match caching
- Returns cached response if prompt is semantically similar

**Code:**
```python
from sentence_transformers import SentenceTransformer

embedder = SentenceTransformer('all-MiniLM-L6-v2')

@app.post("/generate")
async def generate(prompt: str):
    embedding = embedder.encode(prompt)
    similar = find_similar_cached(embedding, threshold=0.9)
    if similar:
        return {"result": similar, "cached": True}

    result = await llm.generate(prompt)
    cache_with_embedding(embedding, result)
    return {"result": result, "cached": False}
```

---

### Q36: How do you implement cost tracking?

**Description:**
- Track API costs per user/request for billing and analytics
- Calculate costs based on tokens and model pricing
- Aggregate costs for reports and budget alerts

**Code:**
```python
COST_PER_TOKEN = {"gpt-4": 0.00006, "gpt-3.5": 0.000002}

@app.post("/generate")
async def generate(prompt: str, user_id: str, model: str = "gpt-3.5"):
    tokens = count_tokens(prompt)
    cost = tokens * COST_PER_TOKEN[model]

    result = await llm.generate(prompt, model=model)
    log_cost(user_id, cost, tokens)
    return {"result": result, "cost": cost}
```

---

### Q37: How do you implement model warming?

**Description:**
- Model warming loads models at startup to avoid cold start latency
- First request after deployment can be slow without warming
- Preload models and run dummy inference

**Code:**
```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: warm models
    model.load()
    model.predict("warmup")  # Dummy inference
    yield
    # Shutdown
    model.cleanup()

app = FastAPI(lifespan=lifespan)
```

---

### Q38: How do you implement request queuing?

**Description:**
- Queue systems handle burst traffic and prevent overload
- Redis/RabbitMQ queues decouple API from processing
- Workers process queue items at controlled rate

**Code:**
```python
import aioredis

queue = aioredis.from_url("redis://localhost")

@app.post("/generate")
async def generate(prompt: str):
    task_id = str(uuid.uuid4())
    await queue.lpush("tasks", json.dumps({"id": task_id, "prompt": prompt}))
    return {"task_id": task_id, "status": "queued"}

@app.get("/status/{task_id}")
async def status(task_id: str):
    result = await queue.get(f"result:{task_id}")
    return {"result": result}
```

---

### Q39: How do you implement fallback models?

**Description:**
- Fallback models ensure service availability when primary fails
- Try primary model first, use backup if it fails
- Can use cheaper/faster model as fallback

**Code:**
```python
@app.post("/generate")
async def generate(prompt: str):
    try:
        return {"result": await primary_model.generate(prompt)}
    except:
        logger.warning("Primary model failed, using fallback")
        return {"result": await fallback_model.generate(prompt)}
```

---

### Q40: How do you implement model ensembling?

**Description:**
- Ensemble combines predictions from multiple models
- Improves accuracy and reduces bias
- Can vote, average, or use weighted combination

**Code:**
```python
@app.post("/predict")
async def predict(text: str):
    results = await asyncio.gather(
        model_a.predict(text),
        model_b.predict(text),
        model_c.predict(text)
    )
    # Majority vote
    prediction = max(set(results), key=results.count)
    return {"prediction": prediction}
```

---

## Performance & Scaling

### Q41: How do you optimize model loading?

**Description:**
- Load models once at startup, not per request
- Use lazy loading for multiple models to reduce memory
- Share models across workers with shared memory

**Code:**
```python
from functools import lru_cache

@lru_cache()
def get_model(model_name: str):
    return load_model(model_name)

@app.post("/predict")
async def predict(text: str, model_name: str = "default"):
    model = get_model(model_name)
    return {"result": model.predict(text)}
```

---

### Q42: How do you implement connection pooling?

**Description:**
- Connection pools reuse database/Redis connections
- Reduces overhead of creating new connections
- Configure pool size based on expected load

**Code:**
```python
import asyncpg

pool = await asyncpg.create_pool(
    "postgresql://localhost/db",
    min_size=10,
    max_size=50
)

@app.post("/save")
async def save(data: dict):
    async with pool.acquire() as conn:
        await conn.execute("INSERT INTO results VALUES ($1)", data)
    return {"status": "saved"}
```

---

### Q43: How do you implement response compression?

**Description:**
- Gzip compression reduces response size by 70-90%
- Faster data transfer, especially for large responses
- Automatically enabled with GZipMiddleware

**Code:**
```python
from fastapi.middleware.gzip import GZipMiddleware

app = FastAPI()
app.add_middleware(GZipMiddleware, minimum_size=1000)

@app.get("/large-data")
async def get_data():
    return {"data": [{"item": i} for i in range(10000)]}
```

---

### Q44: How do you implement horizontal scaling?

**Description:**
- Run multiple API instances behind load balancer
- Each instance handles subset of traffic
- Stateless design allows easy scaling

**Code:**
```python
# Deploy multiple instances
# docker-compose.yml
services:
  api:
    image: my-api
    deploy:
      replicas: 5

  nginx:
    image: nginx
    ports:
      - "80:80"
```

---

### Q45: How do you implement database query optimization?

**Description:**
- Use indexes on frequently queried columns
- Limit result sets with pagination
- Use connection pooling and async queries

**Code:**
```python
@app.get("/results")
async def get_results(skip: int = 0, limit: int = 100):
    async with pool.acquire() as conn:
        results = await conn.fetch(
            "SELECT * FROM results OFFSET $1 LIMIT $2",
            skip, limit
        )
    return {"results": results}
```

---

### Q46: How do you implement GPU batching?

**Description:**
- Batch multiple requests for efficient GPU utilization
- Collect requests over time window, process together
- Reduces GPU idle time and increases throughput

**Code:**
```python
import asyncio

batch = []
batch_lock = asyncio.Lock()

async def process_batch():
    while True:
        await asyncio.sleep(0.1)  # Batch interval
        async with batch_lock:
            if batch:
                results = model.predict_batch([b['input'] for b in batch])
                for item, result in zip(batch, results):
                    item['future'].set_result(result)
                batch.clear()

@app.post("/predict")
async def predict(text: str):
    future = asyncio.Future()
    async with batch_lock:
        batch.append({'input': text, 'future': future})
    return {"result": await future}
```

---

### Q47: How do you implement load balancing?

**Description:**
- Load balancer distributes requests across instances
- Nginx or cloud load balancers (AWS ALB, GCP Load Balancer)
- Health checks route traffic only to healthy instances

**Code:**
```nginx
# nginx.conf
upstream api_servers {
    least_conn;
    server api1:8000;
    server api2:8000;
    server api3:8000;
}

server {
    location / {
        proxy_pass http://api_servers;
    }
}
```

---

### Q48: How do you implement auto-scaling?

**Description:**
- Auto-scaling adds/removes instances based on metrics (CPU, request rate)
- Kubernetes HPA or cloud auto-scaling groups
- Scale up during peak, scale down to save costs

**Code:**
```yaml
# k8s-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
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

---

### Q49: How do you implement model quantization?

**Description:**
- Quantization reduces model size and improves inference speed
- Convert FP32 to INT8/FP16 with minimal accuracy loss
- Essential for deploying large models on CPU

**Code:**
```python
from transformers import AutoModelForSequenceClassification
import torch

model = AutoModelForSequenceClassification.from_pretrained("bert-base")

# Quantize to INT8
quantized = torch.quantization.quantize_dynamic(
    model, {torch.nn.Linear}, dtype=torch.qint8
)

# 4x smaller, 2-4x faster
```

---

### Q50: How do you implement model distillation?

**Description:**
- Distillation trains small "student" model to mimic large "teacher"
- Student is faster and cheaper to run
- Maintains 95%+ of teacher performance at fraction of size

**Code:**
```python
# Train student model
student = SmallModel()

for batch in dataloader:
    teacher_output = teacher_model(batch)  # Soft labels
    student_output = student(batch)

    loss = distillation_loss(student_output, teacher_output)
    loss.backward()
    optimizer.step()
```

---

### Q51: How do you implement request deduplication?

**Description:**
- Deduplication prevents redundant processing of identical requests
- Hash request parameters as key, return cached result
- Useful when multiple users send same query

**Code:**
```python
in_flight = {}

@app.post("/generate")
async def generate(prompt: str):
    key = hash(prompt)
    if key in in_flight:
        return await in_flight[key]  # Wait for existing request

    future = asyncio.create_task(llm.generate(prompt))
    in_flight[key] = future
    result = await future
    del in_flight[key]
    return {"result": result}
```

---

### Q52: How do you implement CDN caching?

**Description:**
- CDN caches responses at edge locations near users
- Reduces latency and backend load
- Set Cache-Control headers for static/cacheable responses

**Code:**
```python
from fastapi.responses import JSONResponse

@app.get("/models")
async def list_models():
    models = ["gpt-4", "gpt-3.5", "claude"]
    return JSONResponse(
        content={"models": models},
        headers={"Cache-Control": "public, max-age=3600"}
    )
```

---

### Q53: How do you implement database sharding?

**Description:**
- Sharding splits data across multiple databases
- Each shard handles subset of data (e.g., by user ID range)
- Improves scalability for large datasets

**Code:**
```python
def get_shard(user_id: str):
    shard_num = hash(user_id) % NUM_SHARDS
    return db_pools[shard_num]

@app.post("/save")
async def save(user_id: str, data: dict):
    db = get_shard(user_id)
    async with db.acquire() as conn:
        await conn.execute("INSERT INTO results VALUES ($1, $2)", user_id, data)
    return {"status": "saved"}
```

---

### Q54: How do you implement async background workers?

**Description:**
- Workers process long-running tasks from queue
- Celery/RQ for distributed task processing
- Separate compute from API servers

**Code:**
```python
from celery import Celery

celery_app = Celery('tasks', broker='redis://localhost:6379')

@celery_app.task
def train_model(data: dict):
    model.fit(data)
    return model.save()

@app.post("/train")
async def start_training(data: dict):
    task = train_model.delay(data)
    return {"task_id": task.id}
```

---

### Q55: How do you implement database indexing?

**Description:**
- Indexes speed up queries by creating lookup structures
- Index frequently queried columns (user_id, timestamp)
- Trade-off: faster reads, slightly slower writes

**Code:**
```sql
-- Create indexes
CREATE INDEX idx_user_id ON results(user_id);
CREATE INDEX idx_timestamp ON results(created_at);
CREATE INDEX idx_composite ON results(user_id, created_at);

-- Query uses index
SELECT * FROM results WHERE user_id = '123' ORDER BY created_at DESC;
```

---

## Security & Auth

### Q56: How do you implement API key authentication?

**Description:**
- API keys identify and authenticate clients
- Pass key in header or query parameter
- Store hashed keys in database

**Code:**
```python
from fastapi import Header, HTTPException

async def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key not in valid_keys:
        raise HTTPException(status_code=401, detail="Invalid API key")
    return x_api_key

@app.post("/generate")
async def generate(prompt: str, api_key = Depends(verify_api_key)):
    return {"result": await llm.generate(prompt)}
```

---

### Q57: How do you implement OAuth2?

**Description:**
- OAuth2 provides secure third-party authentication
- Users login with Google/GitHub without sharing passwords
- Access tokens grant limited permissions

**Code:**
```python
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.post("/token")
async def login(username: str, password: str):
    user = authenticate(username, password)
    token = create_access_token(user.id)
    return {"access_token": token, "token_type": "bearer"}

@app.post("/generate")
async def generate(prompt: str, token = Depends(oauth2_scheme)):
    user_id = verify_token(token)
    return {"result": await llm.generate(prompt)}
```

---

### Q58: How do you implement role-based access control (RBAC)?

**Description:**
- RBAC restricts features based on user roles (admin, premium, free)
- Check role in JWT token or database
- Return 403 Forbidden if insufficient permissions

**Code:**
```python
def require_role(required_role: str):
    async def check(token = Depends(oauth2_scheme)):
        user = get_user_from_token(token)
        if user.role != required_role:
            raise HTTPException(status_code=403, detail="Insufficient permissions")
        return user
    return check

@app.post("/admin/retrain")
async def retrain(user = Depends(require_role("admin"))):
    model.retrain()
    return {"status": "retraining"}
```

---

### Q59: How do you implement input sanitization?

**Description:**
- Sanitize inputs to prevent injection attacks
- Remove/escape special characters, limit length
- Validate against whitelist when possible

**Code:**
```python
import re

def sanitize(text: str) -> str:
    text = re.sub(r'[^\w\s.,!?-]', '', text)  # Remove special chars
    text = text[:1000]  # Limit length
    return text

@app.post("/generate")
async def generate(prompt: str):
    safe_prompt = sanitize(prompt)
    return {"result": await llm.generate(safe_prompt)}
```

---

### Q60: How do you implement HTTPS/TLS?

**Description:**
- HTTPS encrypts traffic between client and server
- Prevent man-in-the-middle attacks and eavesdropping
- Use Let's Encrypt for free SSL certificates

**Code:**
```python
# Run with SSL
import uvicorn

if __name__ == "__main__":
    uvicorn.run(
        "main:app",
        host="0.0.0.0",
        port=443,
        ssl_keyfile="key.pem",
        ssl_certfile="cert.pem"
    )
```

---

### Q61: How do you implement content security policy (CSP)?

**Description:**
- CSP headers prevent XSS attacks
- Restrict sources for scripts, styles, images
- Protects against malicious injected content

**Code:**
```python
@app.middleware("http")
async def add_csp_header(request: Request, call_next):
    response = await call_next(request)
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    return response
```

---

### Q62: How do you implement SQL injection prevention?

**Description:**
- Use parameterized queries, never string concatenation
- ORM/query builders automatically escape inputs
- Validate input types with Pydantic

**Code:**
```python
# WRONG - vulnerable to SQL injection
query = f"SELECT * FROM users WHERE id = '{user_id}'"

# RIGHT - parameterized query
async with pool.acquire() as conn:
    result = await conn.fetchrow(
        "SELECT * FROM users WHERE id = $1",
        user_id
    )
```

---

### Q63: How do you implement secrets management?

**Description:**
- Never hardcode secrets in code
- Use environment variables or secret managers (AWS Secrets Manager, Vault)
- Rotate secrets regularly

**Code:**
```python
import os
from dotenv import load_dotenv

load_dotenv()

OPENAI_KEY = os.getenv("OPENAI_API_KEY")
DB_PASSWORD = os.getenv("DB_PASSWORD")

llm = OpenAI(api_key=OPENAI_KEY)
```

---

### Q64: How do you implement audit logging?

**Description:**
- Log all security events (logins, permission changes, data access)
- Include who, what, when, where for forensics
- Immutable logs prevent tampering

**Code:**
```python
@app.post("/generate")
async def generate(prompt: str, user_id: str):
    audit_log.info({
        "event": "ai_generation",
        "user_id": user_id,
        "timestamp": datetime.utcnow(),
        "prompt_hash": hash(prompt),
        "ip": request.client.host
    })
    return {"result": await llm.generate(prompt)}
```

---

### Q65: How do you implement data encryption?

**Description:**
- Encrypt sensitive data at rest and in transit
- Use AES-256 for data encryption
- Store encryption keys securely (KMS)

**Code:**
```python
from cryptography.fernet import Fernet

key = Fernet.generate_key()
cipher = Fernet(key)

def encrypt(data: str) -> bytes:
    return cipher.encrypt(data.encode())

def decrypt(token: bytes) -> str:
    return cipher.decrypt(token).decode()

# Encrypt before storing
encrypted = encrypt(sensitive_data)
db.save(encrypted)
```

---

### Q66: How do you implement DDoS protection?

**Description:**
- Rate limiting prevents abuse
- WAF (Web Application Firewall) blocks malicious traffic
- Cloud providers (Cloudflare, AWS Shield) offer DDoS protection

**Code:**
```python
from slowapi import Limiter

limiter = Limiter(key_func=get_remote_address)

@app.post("/generate")
@limiter.limit("10/minute")  # Strict limit
async def generate(request: Request, prompt: str):
    return {"result": await llm.generate(prompt)}
```

---

### Q67: How do you implement PII detection?

**Description:**
- Detect personally identifiable information (emails, SSNs, phone numbers)
- Redact or reject requests containing PII
- Use regex or NLP models for detection

**Code:**
```python
import re

PII_PATTERNS = {
    'email': r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
    'ssn': r'\b\d{3}-\d{2}-\d{4}\b',
    'phone': r'\b\d{3}-\d{3}-\d{4}\b'
}

def contains_pii(text: str) -> bool:
    return any(re.search(pattern, text) for pattern in PII_PATTERNS.values())

@app.post("/generate")
async def generate(prompt: str):
    if contains_pii(prompt):
        raise HTTPException(status_code=400, detail="PII detected in prompt")
    return {"result": await llm.generate(prompt)}
```

---

### Q68: How do you implement session management?

**Description:**
- Sessions maintain state across requests
- Store session data in Redis with expiration
- Session ID in cookie or token

**Code:**
```python
import redis.asyncio as redis

sessions = redis.Redis()

@app.post("/login")
async def login(username: str, password: str):
    user = authenticate(username, password)
    session_id = str(uuid.uuid4())
    await sessions.setex(f"session:{session_id}", 3600, user.id)
    return {"session_id": session_id}

@app.post("/generate")
async def generate(prompt: str, session_id: str):
    user_id = await sessions.get(f"session:{session_id}")
    if not user_id:
        raise HTTPException(status_code=401, detail="Invalid session")
    return {"result": await llm.generate(prompt)}
```

---

### Q69: How do you implement GDPR compliance?

**Description:**
- Right to access, delete, and export user data
- Data minimization: only collect necessary data
- Consent management and audit trails

**Code:**
```python
@app.get("/user/{user_id}/data")
async def get_user_data(user_id: str):
    return await db.fetch_user_data(user_id)

@app.delete("/user/{user_id}")
async def delete_user(user_id: str):
    await db.delete_user_data(user_id)
    await cache.delete(f"user:{user_id}")
    return {"status": "deleted"}

@app.get("/user/{user_id}/export")
async def export_data(user_id: str):
    data = await db.fetch_user_data(user_id)
    return JSONResponse(content=data, headers={
        "Content-Disposition": "attachment; filename=user_data.json"
    })
```

---

### Q70: How do you implement anomaly detection?

**Description:**
- Detect unusual patterns (high request rates, suspicious prompts)
- Machine learning models or rule-based systems
- Alert or block suspicious activity

**Code:**
```python
@app.middleware("http")
async def anomaly_detection(request: Request, call_next):
    user_id = get_user_id(request)
    request_count = await redis.incr(f"requests:{user_id}")

    if request_count > 1000:  # Anomaly threshold
        logger.warning(f"Anomaly detected for user {user_id}")
        return JSONResponse(
            status_code=429,
            content={"detail": "Unusual activity detected"}
        )

    return await call_next(request)
```

---

## Testing & CI/CD

### Q71: How do you write unit tests?

**Description:**
- Test individual functions in isolation
- Mock external dependencies (LLM APIs, databases)
- pytest is standard for Python testing

**Code:**
```python
from fastapi.testclient import TestClient
from unittest.mock import AsyncMock

client = TestClient(app)

def test_generate():
    llm.generate = AsyncMock(return_value="test response")
    response = client.post("/generate", json={"prompt": "hello"})
    assert response.status_code == 200
    assert response.json()["result"] == "test response"
```

---

### Q72: How do you write integration tests?

**Description:**
- Test complete workflows with real dependencies
- Use test database and mock external APIs
- Verify components work together correctly

**Code:**
```python
import pytest

@pytest.mark.asyncio
async def test_rag_pipeline():
    # Setup test data
    await vectorstore.add_texts(["FastAPI is great"])

    # Test query
    response = client.post("/ask", json={"question": "What is FastAPI?"})

    assert response.status_code == 200
    assert "FastAPI" in response.json()["answer"]
```

---

### Q73: How do you implement test fixtures?

**Description:**
- Fixtures provide reusable test data and setup
- Cleanup after tests to avoid side effects
- pytest fixtures with scope control

**Code:**
```python
@pytest.fixture
async def test_db():
    # Setup
    db = await create_test_database()
    await db.execute("CREATE TABLE users (...)")

    yield db

    # Teardown
    await db.execute("DROP TABLE users")
    await db.close()

async def test_user_creation(test_db):
    await test_db.execute("INSERT INTO users VALUES (...)")
    assert await test_db.fetchval("SELECT COUNT(*) FROM users") == 1
```

---

### Q74: How do you implement mocking?

**Description:**
- Mocks replace external services during testing
- Avoid calling expensive APIs or databases
- Control test inputs and verify interactions

**Code:**
```python
from unittest.mock import patch, AsyncMock

@patch('app.llm.generate')
async def test_generate(mock_generate):
    mock_generate.return_value = "mocked response"

    response = client.post("/generate", json={"prompt": "test"})

    assert response.json()["result"] == "mocked response"
    mock_generate.assert_called_once_with("test")
```

---

### Q75: How do you implement CI/CD pipeline?

**Description:**
- Automated testing and deployment on code changes
- GitHub Actions, GitLab CI, or Jenkins
- Run tests, build Docker image, deploy

**Code:**
```yaml
# .github/workflows/ci.yml
name: CI
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: pytest
      - name: Build Docker
        run: docker build -t api .
      - name: Deploy
        run: kubectl apply -f k8s/
```

---

### Q76: How do you implement test coverage?

**Description:**
- Coverage measures percentage of code tested
- pytest-cov generates coverage reports
- Aim for 80%+ coverage on critical paths

**Code:**
```bash
# Run tests with coverage
pytest --cov=app --cov-report=html

# View report
open htmlcov/index.html
```

---

### Q77: How do you implement load testing?

**Description:**
- Load tests verify performance under expected traffic
- Locust or k6 simulate concurrent users
- Identify bottlenecks and breaking points

**Code:**
```python
# locustfile.py
from locust import HttpUser, task

class APIUser(HttpUser):
    @task
    def generate(self):
        self.client.post("/generate", json={"prompt": "hello"})

# Run: locust -f locustfile.py
```

---

### Q78: How do you implement smoke tests?

**Description:**
- Smoke tests verify basic functionality after deployment
- Quick sanity checks that critical paths work
- Run immediately after deployment

**Code:**
```python
def test_health():
    response = client.get("/health")
    assert response.status_code == 200

def test_generate_basic():
    response = client.post("/generate", json={"prompt": "test"})
    assert response.status_code == 200
    assert "result" in response.json()
```

---

### Q79: How do you implement contract testing?

**Description:**
- Contract tests verify API matches specification
- Ensures backward compatibility
- Catches breaking changes early

**Code:**
```python
def test_generate_contract():
    response = client.post("/generate", json={"prompt": "test"})

    # Verify response structure
    assert response.status_code == 200
    data = response.json()
    assert "result" in data
    assert isinstance(data["result"], str)
```

---

### Q80: How do you implement end-to-end tests?

**Description:**
- E2E tests simulate real user workflows
- Test through UI and API layers
- Selenium or Playwright for browser automation

**Code:**
```python
from playwright.async_api import async_playwright

async def test_chat_workflow():
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        page = await browser.new_page()
        await page.goto("http://localhost:3000")

        await page.fill("#prompt", "Hello")
        await page.click("#submit")

        response = await page.text_content("#response")
        assert len(response) > 0
```

---

### Q81: How do you implement rollback strategy?

**Description:**
- Rollback quickly reverts to previous version on failure
- Blue-green or canary deployments minimize risk
- Automated rollback on failed health checks

**Code:**
```yaml
# Kubernetes rollback
kubectl rollout undo deployment/api

# Blue-green deployment
kubectl set image deployment/api api=api:v2
kubectl rollout status deployment/api
# If fails:
kubectl rollout undo deployment/api
```

---

### Q82: How do you implement feature toggles in tests?

**Description:**
- Test both enabled and disabled feature states
- Ensure backward compatibility
- Parameterized tests for different configurations

**Code:**
```python
@pytest.mark.parametrize("feature_flag", [True, False])
def test_with_feature_flag(feature_flag):
    with patch('app.FEATURE_FLAG', feature_flag):
        response = client.post("/generate", json={"prompt": "test"})
        if feature_flag:
            assert "new_field" in response.json()
        else:
            assert "new_field" not in response.json()
```

---

### Q83: How do you implement test data factories?

**Description:**
- Factories generate realistic test data
- Reduces boilerplate in tests
- Factory_boy or custom builder pattern

**Code:**
```python
from factory import Factory, Faker

class UserFactory(Factory):
    class Meta:
        model = User

    id = Faker('uuid4')
    email = Faker('email')
    role = "user"

def test_user_creation():
    user = UserFactory()
    assert user.email.endswith('@')
```

---

### Q84: How do you implement chaos testing?

**Description:**
- Chaos testing introduces failures to verify resilience
- Random service outages, network latency, errors
- Ensures system gracefully handles failures

**Code:**
```python
import random

@app.middleware("http")
async def chaos_middleware(request: Request, call_next):
    if random.random() < 0.1:  # 10% failure rate
        raise HTTPException(status_code=500, detail="Chaos!")
    return await call_next(request)
```

---

### Q85: How do you implement performance regression tests?

**Description:**
- Track performance metrics over time
- Alert if response time or throughput degrades
- Compare against baseline from previous version

**Code:**
```python
import time

def test_performance():
    start = time.time()
    response = client.post("/generate", json={"prompt": "test"})
    elapsed = time.time() - start

    assert response.status_code == 200
    assert elapsed < 2.0  # Must respond in <2s
```

---

## Expert Topics

### Q86: How do you implement custom middleware?

**Description:**
- Middleware processes all requests/responses
- Use for logging, metrics, auth, error handling
- Chain multiple middleware in order

**Code:**
```python
@app.middleware("http")
async def custom_middleware(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    elapsed = time.time() - start
    response.headers["X-Response-Time"] = str(elapsed)
    return response
```

---

### Q87: How do you implement custom exception handlers?

**Description:**
- Custom handlers format error responses consistently
- Catch specific exceptions and return appropriate status codes
- Log errors for debugging

**Code:**
```python
@app.exception_handler(ValueError)
async def value_error_handler(request: Request, exc: ValueError):
    return JSONResponse(
        status_code=400,
        content={"error": str(exc)}
    )
```

---

### Q88: How do you implement request validation middleware?

**Description:**
- Validate all requests before reaching endpoints
- Check authentication, rate limits, content type
- Reject invalid requests early

**Code:**
```python
@app.middleware("http")
async def validate_request(request: Request, call_next):
    if request.method == "POST" and not request.headers.get("content-type") == "application/json":
        return JSONResponse(status_code=415, content={"error": "Invalid content type"})
    return await call_next(request)
```

---

### Q89: How do you implement distributed tracing?

**Description:**
- Trace requests across multiple services
- OpenTelemetry or Jaeger for distributed tracing
- Visualize request flow and identify bottlenecks

**Code:**
```python
from opentelemetry import trace
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

tracer = trace.get_tracer(__name__)
FastAPIInstrumentor.instrument_app(app)

@app.post("/generate")
async def generate(prompt: str):
    with tracer.start_as_current_span("llm_call"):
        result = await llm.generate(prompt)
    return {"result": result}
```

---

### Q90: How do you implement GraphQL with FastAPI?

**Description:**
- GraphQL provides flexible querying vs REST
- Strawberry or Graphene for GraphQL in Python
- Clients request exactly the fields they need

**Code:**
```python
import strawberry
from strawberry.fastapi import GraphQLRouter

@strawberry.type
class Query:
    @strawberry.field
    async def generate(self, prompt: str) -> str:
        return await llm.generate(prompt)

schema = strawberry.Schema(query=Query)
app.include_router(GraphQLRouter(schema), prefix="/graphql")
```

---

### Q91: How do you implement multi-tenancy?

**Description:**
- Multi-tenancy isolates data per customer/organization
- Tenant ID in requests routes to tenant-specific resources
- Shared infrastructure, isolated data

**Code:**
```python
def get_tenant_id(x_tenant_id: str = Header(...)):
    return x_tenant_id

@app.post("/generate")
async def generate(prompt: str, tenant_id = Depends(get_tenant_id)):
    db = get_tenant_db(tenant_id)
    model = get_tenant_model(tenant_id)
    result = await model.generate(prompt)
    await db.save(result)
    return {"result": result}
```

---

### Q92: How do you implement request throttling?

**Description:**
- Throttling limits request rate per user
- Protects backend from overload
- Queue or reject requests exceeding limit

**Code:**
```python
import time

user_requests = {}

@app.middleware("http")
async def throttle(request: Request, call_next):
    user_id = get_user_id(request)
    now = time.time()

    if user_id in user_requests:
        requests = [r for r in user_requests[user_id] if now - r < 60]
        if len(requests) >= 10:
            return JSONResponse(status_code=429, content={"error": "Too many requests"})
        requests.append(now)
        user_requests[user_id] = requests
    else:
        user_requests[user_id] = [now]

    return await call_next(request)
```

---

### Q93: How do you implement custom routers?

**Description:**
- APIRouter groups related endpoints
- Organize large APIs into modules
- Prefix and tags for documentation

**Code:**
```python
from fastapi import APIRouter

ai_router = APIRouter(prefix="/ai", tags=["AI"])

@ai_router.post("/generate")
async def generate(prompt: str):
    return {"result": await llm.generate(prompt)}

@ai_router.post("/embed")
async def embed(text: str):
    return {"embedding": embedder.encode(text)}

app.include_router(ai_router)
```

---

### Q94: How do you implement webhooks?

**Description:**
- Webhooks notify external systems of events
- Send HTTP POST when task completes
- Retry failed deliveries with exponential backoff

**Code:**
```python
import httpx

async def send_webhook(url: str, data: dict):
    async with httpx.AsyncClient() as client:
        await client.post(url, json=data)

@app.post("/process")
async def process(data: dict, webhook_url: str, bg: BackgroundTasks):
    bg.add_task(long_task, data, webhook_url)
    return {"status": "processing"}

async def long_task(data: dict, webhook_url: str):
    result = model.process(data)
    await send_webhook(webhook_url, {"result": result})
```

---

### Q95: How do you implement idempotency?

**Description:**
- Idempotent operations can be repeated safely
- Use idempotency keys to deduplicate requests
- Prevents double-processing of payments, orders, etc.

**Code:**
```python
processed_requests = {}

@app.post("/process")
async def process(data: dict, idempotency_key: str = Header(...)):
    if idempotency_key in processed_requests:
        return processed_requests[idempotency_key]

    result = await expensive_operation(data)
    processed_requests[idempotency_key] = result
    return result
```

---

### Q96: How do you implement pagination?

**Description:**
- Pagination splits large result sets into pages
- Cursor or offset-based pagination
- Improves performance and user experience

**Code:**
```python
@app.get("/results")
async def get_results(skip: int = 0, limit: int = 20):
    results = await db.fetch(
        "SELECT * FROM results OFFSET $1 LIMIT $2",
        skip, limit
    )
    total = await db.fetchval("SELECT COUNT(*) FROM results")
    return {
        "results": results,
        "skip": skip,
        "limit": limit,
        "total": total
    }
```

---

### Q97: How do you implement server-sent events (SSE)?

**Description:**
- SSE streams updates from server to client
- One-way communication (server → client)
- Standard EventSource API in browsers

**Code:**
```python
from sse_starlette.sse import EventSourceResponse

@app.get("/events")
async def events():
    async def generate():
        for i in range(10):
            await asyncio.sleep(1)
            yield {"event": "message", "data": f"Update {i}"}

    return EventSourceResponse(generate())
```

---

### Q98: How do you implement long polling?

**Description:**
- Long polling holds connection until data available
- Client immediately reconnects after response
- Alternative to WebSockets for real-time updates

**Code:**
```python
@app.get("/poll")
async def poll(last_id: int = 0):
    timeout = 30
    start = time.time()

    while time.time() - start < timeout:
        new_data = await check_for_updates(last_id)
        if new_data:
            return {"data": new_data}
        await asyncio.sleep(1)

    return {"data": None}
```

---

### Q99: How do you implement custom response models?

**Description:**
- Response models validate and document API responses
- Exclude internal fields, format data
- response_model parameter enforces structure

**Code:**
```python
class GenerateResponse(BaseModel):
    result: str
    tokens_used: int
    model: str

    class Config:
        json_schema_extra = {
            "example": {
                "result": "Generated text",
                "tokens_used": 150,
                "model": "gpt-4"
            }
        }

@app.post("/generate", response_model=GenerateResponse)
async def generate(prompt: str):
    result = await llm.generate(prompt)
    return GenerateResponse(result=result, tokens_used=150, model="gpt-4")
```

---

### Q100: How do you implement API versioning?

**Description:**
- Versioning maintains backward compatibility
- URL path (/v1/generate, /v2/generate) or headers
- Deprecate old versions gracefully

**Code:**
```python
v1_router = APIRouter(prefix="/v1")
v2_router = APIRouter(prefix="/v2")

@v1_router.post("/generate")
async def generate_v1(prompt: str):
    return {"result": await old_model.generate(prompt)}

@v2_router.post("/generate")
async def generate_v2(prompt: str, temperature: float = 0.7):
    return {"result": await new_model.generate(prompt, temperature)}

app.include_router(v1_router)
app.include_router(v2_router)
```

---

## Summary

This guide covers 100 essential FastAPI patterns for AI applications:
- ✅ Simple 3-line descriptions
- ✅ Concise, understandable code examples
- ✅ Production-ready patterns
- ✅ Security, performance, and testing best practices

Perfect for interviews, quick reference, and learning FastAPI for AI! 🚀
