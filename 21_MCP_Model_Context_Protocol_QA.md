# MCP (Model Context Protocol) - Complete Guide with LangChain

50 diverse questions from absolute basics to advanced usage with real LangChain examples.

---

## Part 1: Understanding MCP Basics (Q1-10)

### 1. What is MCP?
**Answer**: MCP (Model Context Protocol) is a standard way for AI applications to connect with external data and tools. Think of it as USB for AI - one standard connection for everything.

**Example**:
```python
# Without MCP - different way for each tool
weather_api.get_data()
database.query()
file_system.read()

# With MCP - one standard way
mcp_client.call_tool("weather")
mcp_client.call_tool("database")
mcp_client.call_tool("files")
```

---

### 2. What are the 3 main components of MCP?
**Answer**:
1. **Resources** - Data you can read (like files, documents)
2. **Tools** - Actions you can perform (like calculate, search)
3. **Prompts** - Templates for AI conversations

**Simple analogy**: Restaurant menu (Resources = ingredients, Tools = cooking methods, Prompts = recipe cards)

---

### 3. How to install MCP?
**Answer**:
```bash
pip install mcp anthropic-mcp
```

For LangChain integration:
```bash
pip install langchain-mcp langchain-anthropic
```

---

### 4. Create your first MCP server
**Answer**:
```python
from mcp.server import Server

server = Server("my-first-server")

@server.tool()
async def hello(name: str) -> str:
    return f"Hello {name}!"

if __name__ == "__main__":
    server.run()
```

Run it: `python server.py`

---

### 5. How to create a simple MCP client?
**Answer**:
```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def main():
    server_params = StdioServerParameters(
        command="python",
        args=["server.py"]
    )

    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            result = await session.call_tool("hello", {"name": "Alice"})
            print(result)
```

---

### 6. What's the difference between Tools and Resources?
**Answer**:
- **Tools**: Execute actions (write, calculate, API calls)
- **Resources**: Read data (documents, config files)

**Example**:
```python
server = Server("demo")

# Tool - does something
@server.tool()
async def send_email(to: str, subject: str):
    return f"Email sent to {to}"

# Resource - reads something
@server.read_resource()
async def read_doc(uri: str):
    return "Document content here..."
```

---

### 7. How to list available resources?
**Answer**:
```python
from mcp.server import Server
from mcp.types import Resource

server = Server("docs")

@server.list_resources()
async def list_resources():
    return [
        Resource(uri="file://readme.md", name="README"),
        Resource(uri="file://guide.md", name="Guide")
    ]
```

**Client side**:
```python
resources = await session.list_resources()
for resource in resources:
    print(f"{resource.name}: {resource.uri}")
```

---

### 8. How to add a tool with multiple parameters?
**Answer**:
```python
@server.tool()
async def calculate(operation: str, a: float, b: float) -> float:
    """Perform math operations"""
    if operation == "add":
        return a + b
    elif operation == "multiply":
        return a * b
    elif operation == "divide":
        return a / b if b != 0 else 0
    else:
        return 0
```

Usage:
```python
result = await session.call_tool("calculate", {
    "operation": "multiply",
    "a": 5,
    "b": 3
})
```

---

### 9. How to handle errors in MCP?
**Answer**:
```python
@server.tool()
async def divide(a: float, b: float) -> dict:
    try:
        result = a / b
        return {"success": True, "result": result}
    except ZeroDivisionError:
        return {"success": False, "error": "Cannot divide by zero"}
    except Exception as e:
        return {"success": False, "error": str(e)}
```

---

### 10. How to add descriptions to tools?
**Answer**:
```python
@server.tool()
async def search_web(query: str, limit: int = 5) -> list:
    """
    Search the web for information.

    Args:
        query: Search query string
        limit: Maximum number of results (default 5)

    Returns:
        List of search results
    """
    return [f"Result {i} for {query}" for i in range(limit)]
```

---

## Part 2: LangChain Integration Basics (Q11-20)

### 11. How to use MCP with LangChain agents?
**Answer**:
```python
from langchain_mcp import MCPToolkit
from langchain_anthropic import ChatAnthropic
from langchain.agents import AgentExecutor, create_tool_calling_agent
from langchain_core.prompts import ChatPromptTemplate

# Connect to MCP server
toolkit = MCPToolkit(
    server_params={
        "command": "python",
        "args": ["server.py"]
    }
)

# Get tools
tools = toolkit.get_tools()

# Create agent
llm = ChatAnthropic(model="claude-sonnet-4-5-20250929")
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}"),
])

agent = create_tool_calling_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools)

# Use it
result = agent_executor.invoke({"input": "Calculate 15 * 8"})
```

---

### 12. How to create a weather tool for LangChain?
**Answer**:
```python
# Server side
@server.tool()
async def get_weather(city: str) -> dict:
    """Get current weather for a city"""
    # In real app, call weather API
    return {
        "city": city,
        "temperature": 72,
        "condition": "Sunny"
    }

# LangChain side
toolkit = MCPToolkit(server_params={...})
tools = toolkit.get_tools()

# Agent can now answer: "What's the weather in Paris?"
```

---

### 13. How to use MCP resources with LangChain?
**Answer**:
```python
# Server: Provide documents
@server.list_resources()
async def list_resources():
    return [
        Resource(uri="doc://products", name="Product Catalog")
    ]

@server.read_resource()
async def read_resource(uri: str) -> str:
    if uri == "doc://products":
        return "iPhone: $999, MacBook: $1299, iPad: $599"
    return "Not found"

# LangChain: Access documents
from langchain_mcp import MCPToolkit

toolkit = MCPToolkit(server_params={...})
resources = toolkit.get_resources()

# Agent can read product info automatically
```

---

### 14. How to create a database query tool?
**Answer**:
```python
import sqlite3

@server.tool()
async def query_database(sql: str) -> list:
    """Execute SQL query safely"""
    # Only allow SELECT queries
    if not sql.strip().upper().startswith("SELECT"):
        return {"error": "Only SELECT queries allowed"}

    conn = sqlite3.connect("data.db")
    cursor = conn.cursor()
    cursor.execute(sql)
    results = cursor.fetchall()
    conn.close()
    return results

# LangChain usage
# Agent: "Show me all users from the database"
# Calls: query_database("SELECT * FROM users")
```

---

### 15. How to add a file reading tool?
**Answer**:
```python
import os

@server.tool()
async def read_file(filepath: str) -> dict:
    """Read file contents safely"""
    # Security: only allow specific directory
    base_dir = "/safe/directory"
    full_path = os.path.join(base_dir, filepath)

    if not full_path.startswith(base_dir):
        return {"error": "Access denied"}

    try:
        with open(full_path, 'r') as f:
            return {"content": f.read()}
    except FileNotFoundError:
        return {"error": "File not found"}
```

---

### 16. How to create a web scraping tool?
**Answer**:
```python
import requests
from bs4 import BeautifulSoup

@server.tool()
async def scrape_website(url: str) -> dict:
    """Extract text content from a webpage"""
    try:
        response = requests.get(url, timeout=10)
        soup = BeautifulSoup(response.text, 'html.parser')

        # Extract main text
        text = soup.get_text(separator=' ', strip=True)

        return {
            "url": url,
            "title": soup.title.string if soup.title else "No title",
            "content": text[:1000]  # First 1000 chars
        }
    except Exception as e:
        return {"error": str(e)}
```

---

### 17. How to integrate with LangChain memory?
**Answer**:
```python
from langchain.memory import ConversationBufferMemory
from langchain_mcp import MCPToolkit

# Create memory
memory = ConversationBufferMemory(
    memory_key="chat_history",
    return_messages=True
)

# Create agent with memory
toolkit = MCPToolkit(server_params={...})
agent_executor = AgentExecutor(
    agent=agent,
    tools=toolkit.get_tools(),
    memory=memory,
    verbose=True
)

# Conversation remembers context
agent_executor.invoke({"input": "My name is John"})
agent_executor.invoke({"input": "What's my name?"})  # Remembers "John"
```

---

### 18. How to create a calculator tool for LangChain?
**Answer**:
```python
import math

@server.tool()
async def advanced_calculator(expression: str) -> dict:
    """
    Evaluate math expressions safely.
    Supports: +, -, *, /, sqrt, pow, sin, cos
    """
    try:
        # Safe eval with limited functions
        allowed = {
            "sqrt": math.sqrt,
            "pow": math.pow,
            "sin": math.sin,
            "cos": math.cos,
            "pi": math.pi
        }
        result = eval(expression, {"__builtins__": {}}, allowed)
        return {"result": result}
    except Exception as e:
        return {"error": f"Invalid expression: {str(e)}"}

# LangChain can now solve: "What is sqrt(144) + pow(2, 3)?"
```

---

### 19. How to create a custom prompt template?
**Answer**:
```python
@server.get_prompt()
async def get_prompt(name: str) -> str:
    prompts = {
        "email": """Write a professional email with:
Subject: {subject}
To: {recipient}
Message: {message}""",

        "summarize": """Summarize the following text in {length} sentences:
{text}""",

        "translate": """Translate this text to {language}:
{text}"""
    }
    return prompts.get(name, "")

# LangChain usage
prompt = await session.get_prompt("email", {
    "subject": "Meeting",
    "recipient": "team@company.com",
    "message": "Let's meet tomorrow"
})
```

---

### 20. How to chain multiple MCP tools in LangChain?
**Answer**:
```python
# Server: Multiple related tools
@server.tool()
async def search_products(query: str) -> list:
    return [{"id": 1, "name": "Laptop", "price": 999}]

@server.tool()
async def get_product_details(product_id: int) -> dict:
    return {"id": 1, "name": "Laptop", "specs": "16GB RAM, 512GB SSD"}

@server.tool()
async def check_inventory(product_id: int) -> dict:
    return {"product_id": 1, "in_stock": True, "quantity": 15}

# LangChain agent chains automatically:
# User: "Find laptops and check if they're in stock"
# Agent: 1. search_products("laptop")
#        2. check_inventory(1)
```

---

## Part 3: Real-World Applications (Q21-30)

### 21. How to create a document Q&A system?
**Answer**:
```python
from langchain.vectorstores import Chroma
from langchain.embeddings import OpenAIEmbeddings

# Server: Document search
@server.tool()
async def search_documents(query: str, top_k: int = 3) -> list:
    """Search documents using embeddings"""
    embeddings = OpenAIEmbeddings()
    vectorstore = Chroma(
        persist_directory="./docs",
        embedding_function=embeddings
    )

    results = vectorstore.similarity_search(query, k=top_k)
    return [{"content": doc.page_content} for doc in results]

# LangChain agent can now answer questions about your documents
```

---

### 22. How to add authentication to MCP server?
**Answer**:
```python
import os
from functools import wraps

API_KEY = os.getenv("MCP_API_KEY")

def require_auth(func):
    @wraps(func)
    async def wrapper(api_key: str, *args, **kwargs):
        if api_key != API_KEY:
            return {"error": "Unauthorized"}
        return await func(*args, **kwargs)
    return wrapper

@server.tool()
@require_auth
async def secure_operation(api_key: str, data: str) -> dict:
    """Requires API key"""
    return {"status": "success", "data": f"Processed: {data}"}

# Usage requires key
result = await session.call_tool("secure_operation", {
    "api_key": "secret-key",
    "data": "sensitive info"
})
```

---

### 23. How to create an email sending tool?
**Answer**:
```python
import smtplib
from email.mime.text import MIMEText

@server.tool()
async def send_email(to: str, subject: str, body: str) -> dict:
    """Send email via SMTP"""
    try:
        msg = MIMEText(body)
        msg['Subject'] = subject
        msg['From'] = "bot@example.com"
        msg['To'] = to

        with smtplib.SMTP('localhost') as server:
            server.send_message(msg)

        return {"success": True, "message": "Email sent"}
    except Exception as e:
        return {"success": False, "error": str(e)}

# LangChain: "Send an email to john@example.com about the meeting"
```

---

### 24. How to integrate with REST APIs?
**Answer**:
```python
import requests

@server.tool()
async def call_api(endpoint: str, method: str = "GET", data: dict = None) -> dict:
    """Make HTTP API calls"""
    base_url = "https://api.example.com"
    url = f"{base_url}/{endpoint}"

    try:
        if method == "GET":
            response = requests.get(url)
        elif method == "POST":
            response = requests.post(url, json=data)

        return {
            "status": response.status_code,
            "data": response.json()
        }
    except Exception as e:
        return {"error": str(e)}

# LangChain: "Get user data from the API"
```

---

### 25. How to create a code execution tool?
**Answer**:
```python
import subprocess
import tempfile
import os

@server.tool()
async def run_python_code(code: str) -> dict:
    """Execute Python code safely in sandbox"""
    try:
        # Create temp file
        with tempfile.NamedTemporaryFile(mode='w', suffix='.py', delete=False) as f:
            f.write(code)
            temp_file = f.name

        # Run with timeout
        result = subprocess.run(
            ['python', temp_file],
            capture_output=True,
            text=True,
            timeout=5
        )

        os.unlink(temp_file)

        return {
            "stdout": result.stdout,
            "stderr": result.stderr,
            "returncode": result.returncode
        }
    except subprocess.TimeoutExpired:
        return {"error": "Code execution timeout"}
    except Exception as e:
        return {"error": str(e)}
```

---

### 26. How to create a data visualization tool?
**Answer**:
```python
import matplotlib.pyplot as plt
import base64
from io import BytesIO

@server.tool()
async def create_chart(data: list, chart_type: str = "bar") -> dict:
    """Generate charts from data"""
    try:
        fig, ax = plt.subplots()

        if chart_type == "bar":
            ax.bar(range(len(data)), data)
        elif chart_type == "line":
            ax.plot(data)

        # Save to base64
        buffer = BytesIO()
        plt.savefig(buffer, format='png')
        buffer.seek(0)
        image_base64 = base64.b64encode(buffer.read()).decode()

        plt.close()
        return {"image": image_base64, "format": "png"}
    except Exception as e:
        return {"error": str(e)}
```

---

### 27. How to add CSV file processing?
**Answer**:
```python
import pandas as pd

@server.tool()
async def analyze_csv(filepath: str, operation: str) -> dict:
    """Analyze CSV files"""
    try:
        df = pd.read_csv(filepath)

        if operation == "summary":
            return df.describe().to_dict()
        elif operation == "columns":
            return {"columns": df.columns.tolist()}
        elif operation == "head":
            return df.head().to_dict()
        elif operation == "count":
            return {"rows": len(df), "columns": len(df.columns)}

    except Exception as e:
        return {"error": str(e)}

# LangChain: "Summarize the sales data in data.csv"
```

---

### 28. How to create a translation tool?
**Answer**:
```python
from googletrans import Translator

@server.tool()
async def translate_text(text: str, target_lang: str = "es") -> dict:
    """Translate text to another language"""
    try:
        translator = Translator()
        result = translator.translate(text, dest=target_lang)

        return {
            "original": text,
            "translated": result.text,
            "source_lang": result.src,
            "target_lang": target_lang
        }
    except Exception as e:
        return {"error": str(e)}

# LangChain: "Translate 'Hello world' to French"
```

---

### 29. How to add image analysis capabilities?
**Answer**:
```python
from PIL import Image
import base64
from io import BytesIO

@server.tool()
async def analyze_image(image_base64: str) -> dict:
    """Analyze image properties"""
    try:
        # Decode image
        image_data = base64.b64decode(image_base64)
        image = Image.open(BytesIO(image_data))

        return {
            "format": image.format,
            "size": image.size,
            "mode": image.mode,
            "width": image.width,
            "height": image.height
        }
    except Exception as e:
        return {"error": str(e)}
```

---

### 30. How to create a calendar/scheduling tool?
**Answer**:
```python
from datetime import datetime, timedelta

@server.tool()
async def schedule_meeting(title: str, date: str, duration_hours: int = 1) -> dict:
    """Schedule a meeting"""
    try:
        start_time = datetime.fromisoformat(date)
        end_time = start_time + timedelta(hours=duration_hours)

        # In real app, save to calendar API
        meeting = {
            "title": title,
            "start": start_time.isoformat(),
            "end": end_time.isoformat(),
            "duration": duration_hours
        }

        return {"success": True, "meeting": meeting}
    except Exception as e:
        return {"error": str(e)}

# LangChain: "Schedule a team meeting tomorrow at 2 PM for 1 hour"
```

---

## Part 4: Advanced Patterns (Q31-40)

### 31. How to implement streaming responses?
**Answer**:
```python
import asyncio

@server.tool()
async def stream_data(count: int):
    """Stream data incrementally"""
    for i in range(count):
        yield f"Item {i+1}\n"
        await asyncio.sleep(0.5)

# Client receives data as it's generated
async for chunk in session.call_tool_stream("stream_data", {"count": 5}):
    print(chunk, end='')
```

---

### 32. How to add retry logic?
**Answer**:
```python
import asyncio
from functools import wraps

def retry(max_attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        return {"error": f"Failed after {max_attempts} attempts: {str(e)}"}
                    await asyncio.sleep(delay * (attempt + 1))
        return wrapper
    return decorator

@server.tool()
@retry(max_attempts=3, delay=2)
async def unreliable_api_call(endpoint: str):
    """Call API with automatic retry"""
    response = requests.get(endpoint)
    return response.json()
```

---

### 33. How to implement caching?
**Answer**:
```python
from functools import lru_cache
import hashlib
import json

class Cache:
    def __init__(self):
        self.cache = {}

    def get(self, key):
        return self.cache.get(key)

    def set(self, key, value):
        self.cache[key] = value

cache = Cache()

@server.tool()
async def expensive_operation(data: dict) -> dict:
    """Operation with caching"""
    # Create cache key
    cache_key = hashlib.md5(json.dumps(data, sort_keys=True).encode()).hexdigest()

    # Check cache
    cached = cache.get(cache_key)
    if cached:
        return {"result": cached, "cached": True}

    # Expensive computation
    await asyncio.sleep(2)
    result = f"Processed: {data}"

    # Save to cache
    cache.set(cache_key, result)
    return {"result": result, "cached": False}
```

---

### 34. How to use MCP with LangChain RAG?
**Answer**:
```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings
from langchain.text_splitter import RecursiveCharacterTextSplitter

# Server: RAG tool
@server.tool()
async def rag_search(query: str, k: int = 3) -> list:
    """Search documents using RAG"""
    # Load documents
    embeddings = OpenAIEmbeddings()
    vectorstore = FAISS.load_local("./faiss_index", embeddings)

    # Search
    docs = vectorstore.similarity_search(query, k=k)

    return [{"content": doc.page_content, "source": doc.metadata} for doc in docs]

# LangChain agent with RAG
toolkit = MCPToolkit(server_params={...})
agent = create_tool_calling_agent(llm, toolkit.get_tools(), prompt)

# Agent: "Find information about machine learning in our docs"
```

---

### 35. How to handle file uploads?
**Answer**:
```python
import base64
import os

@server.tool()
async def upload_file(filename: str, content_base64: str) -> dict:
    """Save uploaded file"""
    try:
        # Decode content
        content = base64.b64decode(content_base64)

        # Save to uploads directory
        upload_dir = "./uploads"
        os.makedirs(upload_dir, exist_ok=True)

        filepath = os.path.join(upload_dir, filename)
        with open(filepath, 'wb') as f:
            f.write(content)

        return {
            "success": True,
            "filename": filename,
            "size": len(content),
            "path": filepath
        }
    except Exception as e:
        return {"error": str(e)}
```

---

### 36. How to create a multi-step workflow?
**Answer**:
```python
# Server: Multiple steps
@server.tool()
async def step1_validate(data: dict) -> dict:
    """Validate input data"""
    if not data.get("email"):
        return {"valid": False, "error": "Email required"}
    return {"valid": True, "data": data}

@server.tool()
async def step2_process(data: dict) -> dict:
    """Process validated data"""
    return {"processed": True, "result": f"Processed: {data}"}

@server.tool()
async def step3_save(result: dict) -> dict:
    """Save final result"""
    # Save to database
    return {"saved": True, "id": "12345"}

# LangChain chains steps automatically
# Agent: "Process this user data: {email: test@example.com}"
# Calls: step1_validate -> step2_process -> step3_save
```

---

### 37. How to add logging and monitoring?
**Answer**:
```python
import logging
from datetime import datetime

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class Monitor:
    def __init__(self):
        self.calls = []

    def log_call(self, tool_name, args, result):
        self.calls.append({
            "timestamp": datetime.now().isoformat(),
            "tool": tool_name,
            "args": args,
            "result": result
        })

monitor = Monitor()

@server.tool()
async def monitored_tool(data: str) -> dict:
    """Tool with monitoring"""
    start = datetime.now()

    try:
        result = f"Processed: {data}"
        monitor.log_call("monitored_tool", {"data": data}, result)
        logger.info(f"Tool executed in {datetime.now() - start}")
        return {"result": result}
    except Exception as e:
        logger.error(f"Tool failed: {str(e)}")
        return {"error": str(e)}
```

---

### 38. How to implement rate limiting?
**Answer**:
```python
import time
from collections import defaultdict

class RateLimiter:
    def __init__(self, max_calls=10, time_window=60):
        self.max_calls = max_calls
        self.time_window = time_window
        self.calls = defaultdict(list)

    def is_allowed(self, user_id: str) -> bool:
        now = time.time()

        # Remove old calls
        self.calls[user_id] = [
            call_time for call_time in self.calls[user_id]
            if now - call_time < self.time_window
        ]

        # Check limit
        if len(self.calls[user_id]) < self.max_calls:
            self.calls[user_id].append(now)
            return True
        return False

limiter = RateLimiter(max_calls=10, time_window=60)

@server.tool()
async def limited_tool(user_id: str, data: str) -> dict:
    """Tool with rate limiting"""
    if not limiter.is_allowed(user_id):
        return {"error": "Rate limit exceeded. Try again later."}

    return {"result": f"Processed: {data}"}
```

---

### 39. How to create a chatbot with conversation history?
**Answer**:
```python
from collections import defaultdict

# Store conversations
conversations = defaultdict(list)

@server.tool()
async def chat(user_id: str, message: str) -> dict:
    """Chat with conversation memory"""
    # Add to history
    conversations[user_id].append({"role": "user", "content": message})

    # Keep last 10 messages
    history = conversations[user_id][-10:]

    # Generate response (simplified)
    response = f"You said: {message}. I remember our last {len(history)} messages."

    conversations[user_id].append({"role": "assistant", "content": response})

    return {
        "response": response,
        "history_length": len(conversations[user_id])
    }

@server.tool()
async def get_chat_history(user_id: str) -> list:
    """Get conversation history"""
    return conversations[user_id]
```

---

### 40. How to integrate with LangChain chains?
**Answer**:
```python
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate
from langchain_anthropic import ChatAnthropic

# Create custom chain with MCP tools
toolkit = MCPToolkit(server_params={...})

# Define chain
prompt = PromptTemplate(
    input_variables=["product", "budget"],
    template="Find the best {product} within ${budget} budget"
)

llm = ChatAnthropic(model="claude-sonnet-4-5-20250929")
chain = LLMChain(llm=llm, prompt=prompt)

# Combine with MCP tools
from langchain.agents import AgentExecutor, create_tool_calling_agent

agent = create_tool_calling_agent(
    llm=llm,
    tools=toolkit.get_tools(),
    prompt=prompt
)

executor = AgentExecutor(agent=agent, tools=toolkit.get_tools())

# Use chain with MCP tools
result = executor.invoke({
    "product": "laptop",
    "budget": 1000
})
```

---

## Part 5: Production & Best Practices (Q41-50)

### 41. How to handle environment configuration?
**Answer**:
```python
import os
from dataclasses import dataclass

@dataclass
class Config:
    server_name: str
    host: str
    port: int
    debug: bool
    api_key: str

    @classmethod
    def from_env(cls):
        return cls(
            server_name=os.getenv("SERVER_NAME", "mcp-server"),
            host=os.getenv("HOST", "localhost"),
            port=int(os.getenv("PORT", "8000")),
            debug=os.getenv("DEBUG", "false").lower() == "true",
            api_key=os.getenv("API_KEY", "")
        )

config = Config.from_env()
server = Server(config.server_name)
```

---

### 42. How to test MCP tools?
**Answer**:
```python
import pytest
from mcp.server import Server

server = Server("test-server")

@server.tool()
async def add(a: int, b: int) -> int:
    return a + b

# Test
@pytest.mark.asyncio
async def test_add_tool():
    result = await add(5, 3)
    assert result == 8

@pytest.mark.asyncio
async def test_add_negative():
    result = await add(-5, 3)
    assert result == -2

# Run: pytest test_server.py
```

---

### 43. How to deploy MCP server with Docker?
**Answer**:
```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY server.py .

CMD ["python", "server.py"]
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  mcp-server:
    build: .
    ports:
      - "8000:8000"
    environment:
      - SERVER_NAME=mcp-prod
      - API_KEY=${API_KEY}
    volumes:
      - ./data:/app/data
```

```bash
# Deploy
docker-compose up -d
```

---

### 44. How to add health checks?
**Answer**:
```python
from datetime import datetime

@server.tool()
async def health_check() -> dict:
    """Check server health"""
    return {
        "status": "healthy",
        "timestamp": datetime.now().isoformat(),
        "version": "1.0.0"
    }

@server.tool()
async def detailed_health() -> dict:
    """Detailed health check"""
    # Check dependencies
    db_ok = check_database_connection()
    cache_ok = check_cache_connection()

    return {
        "status": "healthy" if (db_ok and cache_ok) else "unhealthy",
        "components": {
            "database": "ok" if db_ok else "error",
            "cache": "ok" if cache_ok else "error"
        },
        "timestamp": datetime.now().isoformat()
    }
```

---

### 45. How to implement async batch processing?
**Answer**:
```python
import asyncio

@server.tool()
async def process_batch(items: list) -> list:
    """Process multiple items in parallel"""
    async def process_one(item):
        await asyncio.sleep(0.1)  # Simulate work
        return {"item": item, "processed": True}

    # Process all items concurrently
    tasks = [process_one(item) for item in items]
    results = await asyncio.gather(*tasks)

    return results

# Usage
result = await session.call_tool("process_batch", {
    "items": [1, 2, 3, 4, 5]
})
# Processes all 5 items in parallel, not sequentially
```

---

### 46. How to add request validation?
**Answer**:
```python
from pydantic import BaseModel, validator, EmailStr

class UserInput(BaseModel):
    name: str
    email: EmailStr
    age: int

    @validator('name')
    def name_must_not_be_empty(cls, v):
        if not v.strip():
            raise ValueError('Name cannot be empty')
        return v

    @validator('age')
    def age_must_be_valid(cls, v):
        if v < 0 or v > 150:
            raise ValueError('Age must be between 0 and 150')
        return v

@server.tool()
async def create_user(data: dict) -> dict:
    """Create user with validation"""
    try:
        user = UserInput(**data)
        return {"success": True, "user": user.dict()}
    except Exception as e:
        return {"success": False, "error": str(e)}
```

---

### 47. How to implement webhook notifications?
**Answer**:
```python
import requests

class WebhookManager:
    def __init__(self):
        self.webhooks = []

    def register(self, url: str, events: list):
        self.webhooks.append({"url": url, "events": events})

    async def notify(self, event: str, data: dict):
        for webhook in self.webhooks:
            if event in webhook["events"]:
                try:
                    requests.post(webhook["url"], json={
                        "event": event,
                        "data": data,
                        "timestamp": datetime.now().isoformat()
                    })
                except Exception as e:
                    print(f"Webhook failed: {e}")

webhooks = WebhookManager()

@server.tool()
async def subscribe_webhook(url: str, events: list) -> dict:
    """Subscribe to events"""
    webhooks.register(url, events)
    return {"success": True, "subscribed_to": events}

@server.tool()
async def trigger_event(event: str, data: dict) -> dict:
    """Trigger event and notify webhooks"""
    await webhooks.notify(event, data)
    return {"event": event, "notified": True}
```

---

### 48. How to add API versioning?
**Answer**:
```python
@server.tool()
async def process_data_v1(data: str) -> dict:
    """Version 1 - Simple processing"""
    return {"version": 1, "result": data.upper()}

@server.tool()
async def process_data_v2(data: str, options: dict = None) -> dict:
    """Version 2 - Advanced processing"""
    result = data.upper()

    if options:
        if options.get("reverse"):
            result = result[::-1]
        if options.get("prefix"):
            result = f"{options['prefix']}{result}"

    return {"version": 2, "result": result, "options": options}

# Client can choose version
result_v1 = await session.call_tool("process_data_v1", {"data": "hello"})
result_v2 = await session.call_tool("process_data_v2", {
    "data": "hello",
    "options": {"reverse": True}
})
```

---

### 49. How to implement graceful shutdown?
**Answer**:
```python
import signal
import asyncio

class MCPServer:
    def __init__(self, name: str):
        self.server = Server(name)
        self.running = True
        self.active_tasks = []

    async def shutdown(self):
        """Graceful shutdown"""
        print("Shutting down gracefully...")
        self.running = False

        # Wait for active tasks
        if self.active_tasks:
            await asyncio.gather(*self.active_tasks)

        print("Shutdown complete")

    def run(self):
        """Run server with signal handling"""
        loop = asyncio.get_event_loop()

        # Handle SIGINT (Ctrl+C) and SIGTERM
        for sig in (signal.SIGINT, signal.SIGTERM):
            loop.add_signal_handler(
                sig,
                lambda: asyncio.create_task(self.shutdown())
            )

        try:
            self.server.run()
        finally:
            loop.run_until_complete(self.shutdown())

# Usage
mcp_server = MCPServer("production-server")
mcp_server.run()
```

---

### 50. How to create a complete production example with LangChain?
**Answer**:
```python
# Complete production-ready MCP server with LangChain

from mcp.server import Server
from langchain_mcp import MCPToolkit
from langchain_anthropic import ChatAnthropic
from langchain.agents import AgentExecutor, create_tool_calling_agent
from langchain_core.prompts import ChatPromptTemplate
import logging
import os

# Setup logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Server
server = Server("production-server")

# Tools
@server.tool()
async def search_database(query: str) -> list:
    """Search company database"""
    logger.info(f"Database search: {query}")
    # Real database query here
    return [{"id": 1, "name": "Product A", "price": 99}]

@server.tool()
async def send_notification(user: str, message: str) -> dict:
    """Send user notification"""
    logger.info(f"Notification to {user}: {message}")
    # Real notification service here
    return {"sent": True, "user": user}

@server.tool()
async def generate_report(data: dict) -> str:
    """Generate business report"""
    logger.info("Generating report")
    # Real report generation here
    return f"Report: {data}"

# Client setup
async def create_agent():
    """Create LangChain agent with MCP tools"""

    # Connect to MCP server
    toolkit = MCPToolkit(
        server_params={
            "command": "python",
            "args": ["server.py"]
        }
    )

    # Setup LLM
    llm = ChatAnthropic(
        model="claude-sonnet-4-5-20250929",
        api_key=os.getenv("ANTHROPIC_API_KEY")
    )

    # Create prompt
    prompt = ChatPromptTemplate.from_messages([
        ("system", """You are a business assistant with access to:
        - Company database search
        - User notifications
        - Report generation

        Help users efficiently and professionally."""),
        ("human", "{input}"),
        ("placeholder", "{agent_scratchpad}"),
    ])

    # Create agent
    agent = create_tool_calling_agent(
        llm=llm,
        tools=toolkit.get_tools(),
        prompt=prompt
    )

    return AgentExecutor(
        agent=agent,
        tools=toolkit.get_tools(),
        verbose=True,
        handle_parsing_errors=True
    )

# Run
async def main():
    agent = await create_agent()

    # Example queries
    queries = [
        "Search for products priced under $100",
        "Send a notification to John about the meeting",
        "Generate a sales report for this quarter"
    ]

    for query in queries:
        result = agent.invoke({"input": query})
        print(f"Query: {query}")
        print(f"Result: {result}\n")

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

---

## Summary

**What you learned:**
1. **Basics** (Q1-10): MCP fundamentals, servers, clients, tools, resources
2. **LangChain** (Q11-20): Integration, agents, memory, chains
3. **Real-world** (Q21-30): APIs, files, databases, email, charts
4. **Advanced** (Q31-40): Streaming, caching, RAG, workflows
5. **Production** (Q41-50): Testing, deployment, monitoring, best practices

**Key takeaways:**
- MCP = Standard protocol for AI to access tools/data
- Works seamlessly with LangChain agents
- Tools = Actions, Resources = Data
- Production requires: validation, logging, testing, deployment

**Next steps:**
1. Start with Q1-10 to understand basics
2. Try Q11-20 for LangChain integration
3. Build real apps with Q21-30
4. Scale with Q41-50 best practices

Happy coding!
