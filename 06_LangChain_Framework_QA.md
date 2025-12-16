# LangChain Framework - 150 Essential Interview Questions & Answers

## Table of Contents
1. [Fundamentals (Q1-Q15)](#fundamentals)
2. [Core Components (Q16-Q30)](#core-components)
3. [Chains & Agents (Q31-Q45)](#chains-agents)
4. [Production & Advanced (Q46-Q60)](#production-advanced)
5. [LangGraph & Advanced Workflows (Q61-Q75)](#langgraph-advanced)
6. [Production Optimization (Q76-Q90)](#production-optimization)
7. [Expert Integration Patterns (Q91-Q100)](#expert-integration)
8. [Advanced RAG Techniques (Q101-Q115)](#advanced-rag)
9. [LangChain Ecosystem & Tools (Q116-Q130)](#ecosystem-tools)
10. [Real-World Patterns & Architecture (Q131-Q150)](#real-world-patterns)

---

## Fundamentals

### Q1: What is LangChain?
**A:** LangChain is a framework for developing applications powered by language models. Provides:
- **Chains**: Sequence LLM calls and logic
- **Agents**: Autonomous decision-making with tools
- **Memory**: Persist state across interactions
- **Retrievers**: Connect to external data sources
- **Callbacks**: Monitoring and logging

Think of it as the Django/Flask for LLM applications.

### Q2: When should you use LangChain?
**A:** Use when:
- Building complex LLM applications (agents, RAG, multi-step workflows)
- Need standardized components (memory, retrievers, tools)
- Want quick prototyping with pre-built chains
- Integrating multiple LLM providers
**Don't use when**: Simple single-prompt applications (overhead not worth it)

### Q3: What are the core LangChain components?
**A:** 
1. **Models**: LLM, Chat, Embeddings
2. **Prompts**: Templates and prompt engineering
3. **Chains**: Combine components in sequence
4. **Agents**: Autonomous LLM-powered decision makers
5. **Memory**: Conversation and context persistence
6. **Retrievers**: External data integration
7. **Callbacks**: Hooks for logging/monitoring
8. **Tools**: Functions agents can use

### Q4: What is a LangChain LLM vs ChatModel?
**A:** 
**LLM**: Text-in, text-out. Single completions.
```python
from langchain.llms import OpenAI
llm = OpenAI()
llm("Tell me a joke")
```

**ChatModel**: Message-based, conversation-aware
```python
from langchain.chat_models import ChatOpenAI
chat = ChatOpenAI()
chat([HumanMessage(content="Tell me a joke")])
```
Use ChatModel for conversations, LLM for simple completions.

### Q5: What are PromptTemplates in LangChain?
**A:** Reusable prompt structures with variables:
```python
from langchain.prompts import PromptTemplate

template = PromptTemplate(
    input_variables=["product"],
    template="What is a good name for a company that makes {product}?"
)

prompt = template.format(product="colorful socks")
```
Benefits: Reusability, testing, version control.

### Q6: What is a Chain in LangChain?
**A:** Sequence of components (prompts, LLMs, tools) combined to accomplish a task:
```python
from langchain.chains import LLMChain

chain = LLMChain(
    llm=llm,
    prompt=prompt_template
)

result = chain.run(product="eco-friendly water bottles")
```
Chains enable complex workflows beyond single LLM calls.

### Q7: What is LCEL (LangChain Expression Language)?
**A:** Modern declarative syntax for building chains:
```python
chain = prompt | llm | output_parser

result = chain.invoke({"product": "socks"})
```
vs old imperative style. LCEL is more intuitive, composable, and supports streaming.

### Q8: What is LangChain memory?
**A:** Persistence of information across interactions:
- **ConversationBufferMemory**: Stores all messages
- **ConversationSummaryMemory**: Summarizes old messages
- **ConversationBufferWindowMemory**: Keeps last N messages
- **VectorStoreRetrieverMemory**: Semantic memory via embeddings

Essential for chatbots and multi-turn applications.

### Q9: What are LangChain retrievers?
**A:** Components that fetch relevant documents:
```python
from langchain.retrievers import VectorStoreRetriever

retriever = VectorStoreRetriever(
    vectorstore=faiss_index,
    search_kwargs={"k": 4}
)

docs = retriever.get_relevant_documents("query")
```
Foundation for RAG applications.

### Q10: What is a LangChain agent?
**A:** Autonomous system that uses LLM to decide which actions to take:
```python
agent = initialize_agent(
    tools=[search_tool, calculator_tool],
    llm=llm,
    agent="zero-shot-react-description"
)

agent.run("What's 25% of the weather temperature in Boston?")
```
Agent decides: search weather → calculate 25% → respond.

### Q11: What are LangChain tools?
**A:** Functions agents can use:
```python
from langchain.tools import Tool

search_tool = Tool(
    name="Search",
    func=search_function,
    description="Useful for answering questions about current events"
)
```
Extend agent capabilities beyond pure language.

### Q12: What is LangChain's callback system?
**A:** Hooks for monitoring and logging:
```python
from langchain.callbacks import StdOutCallbackHandler

handler = StdOutCallbackHandler()

llm = OpenAI(callbacks=[handler])
llm("Tell me a joke")  # Prints token usage, latency, etc.
```
Essential for production monitoring.

### Q13: What are LangChain document loaders?
**A:** Components for ingesting data:
```python
from langchain.document_loaders import TextLoader, PyPDFLoader

loader = PyPDFLoader("document.pdf")
documents = loader.load()
```
Support: PDF, CSV, HTML, Notion, Google Drive, etc.

### Q14: What are text splitters in LangChain?
**A:** Divide documents into chunks:
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)

chunks = splitter.split_documents(documents)
```
Critical for RAG to fit context windows.

### Q15: What is LangSmith?
**A:** LangChain's observability platform:
- Trace LLM calls
- Debug chains and agents
- Evaluate performance
- Monitor production

Think DataDog for LLM apps. Essential for serious development.

---

## Core Components

### Q16: How do you create a custom LLM in LangChain?
**A:** 
```python
from langchain.llms.base import LLM
from typing import Optional, List

class CustomLLM(LLM):
    @property
    def _llm_type(self) -> str:
        return "custom"
    
    def _call(
        self,
        prompt: str,
        stop: Optional[List[str]] = None
    ) -> str:
        # Your custom logic
        return my_model.generate(prompt)

llm = CustomLLM()
```

### Q17: How do you implement custom memory?
**A:** 
```python
from langchain.memory import BaseMemory

class CustomMemory(BaseMemory):
    memory_data: dict = {}
    
    @property
    def memory_variables(self) -> List[str]:
        return ["chat_history"]
    
    def load_memory_variables(self, inputs):
        return {"chat_history": self.memory_data.get("history", [])}
    
    def save_context(self, inputs, outputs):
        self.memory_data["history"].append({
            "input": inputs,
            "output": outputs
        })
```

### Q18: How do you create a custom retriever?
**A:** 
```python
from langchain.schema import BaseRetriever, Document

class CustomRetriever(BaseRetriever):
    def get_relevant_documents(self, query: str) -> List[Document]:
        # Your custom retrieval logic
        results = my_search_function(query)
        
        return [
            Document(page_content=r.text, metadata=r.metadata)
            for r in results
        ]
    
    async def aget_relevant_documents(self, query: str) -> List[Document]:
        # Async version
        return await async_search(query)
```

### Q19: How do you implement streaming in LangChain?
**A:** 
```python
from langchain.callbacks.streaming_stdout import StreamingStdOutCallbackHandler

llm = OpenAI(
    streaming=True,
    callbacks=[StreamingStdOutCallbackHandler()]
)

# Streams to stdout as tokens arrive
llm("Write a long story")

# Custom streaming handler
class CustomHandler(BaseCallbackHandler):
    def on_llm_new_token(self, token: str, **kwargs):
        print(f"Token: {token}")
```

### Q20: How do you use output parsers?
**A:** 
```python
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

class Person(BaseModel):
    name: str = Field(description="Person's name")
    age: int = Field(description="Person's age")

parser = PydanticOutputParser(pydantic_object=Person)

prompt = PromptTemplate(
    template="Extract person info: {text}\n{format_instructions}",
    input_variables=["text"],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

chain = prompt | llm | parser

result = chain.invoke({"text": "John is 30 years old"})
# Returns: Person(name="John", age=30)
```

### Q21: How do you implement RAG with LangChain?
**A:**
```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings
from langchain.chains import RetrievalQA

# Index documents
vectorstore = FAISS.from_documents(
    documents=docs,
    embedding=OpenAIEmbeddings()
)

# Create RAG chain
qa_chain = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(),
    retriever=vectorstore.as_retriever(),
    return_source_documents=True
)

# Query
result = qa_chain({"query": "What is LangChain?"})
print(result["result"])
print(result["source_documents"])
```

### Q22: How do you implement conversation memory?
**A:** 
```python
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain

memory = ConversationBufferMemory()

conversation = ConversationChain(
    llm=llm,
    memory=memory
)

conversation.run("Hi, I'm Alice")
conversation.run("What's my name?")  # Remembers "Alice"
```

### Q23: How do you implement multi-step chains?
**A:** 
```python
from langchain.chains import SequentialChain, LLMChain

# Step 1: Generate company name
chain1 = LLMChain(
    llm=llm,
    prompt=PromptTemplate(
        input_variables=["product"],
        template="What's a good name for {product} company?"
    ),
    output_key="company_name"
)

# Step 2: Generate slogan
chain2 = LLMChain(
    llm=llm,
    prompt=PromptTemplate(
        input_variables=["company_name"],
        template="Write a slogan for {company_name}"
    ),
    output_key="slogan"
)

# Combine
overall_chain = SequentialChain(
    chains=[chain1, chain2],
    input_variables=["product"],
    output_variables=["company_name", "slogan"]
)

result = overall_chain({"product": "eco-friendly water bottles"})
```

### Q24: How do you implement RouterChain?
**A:** 
```python
from langchain.chains.router import MultiPromptChain

physics_template = """Answer physics questions: {input}"""
math_template = """Solve math problems: {input}"""

prompt_infos = [
    {
        "name": "physics",
        "description": "Good for physics questions",
        "prompt_template": physics_template
    },
    {
        "name": "math",
        "description": "Good for math problems",
        "prompt_template": math_template
    }
]

router_chain = MultiPromptChain.from_prompts(
    llm=llm,
    prompt_infos=prompt_infos
)

# Automatically routes to appropriate chain
router_chain.run("What is Newton's first law?")  # → physics
router_chain.run("Calculate 25 * 17")  # → math
```

### Q25: How do you implement custom callbacks?
**A:** 
```python
from langchain.callbacks.base import BaseCallbackHandler

class CustomCallbackHandler(BaseCallbackHandler):
    def on_llm_start(self, serialized, prompts, **kwargs):
        print(f"LLM started with prompts: {prompts}")
    
    def on_llm_end(self, response, **kwargs):
        print(f"LLM ended with response: {response}")
    
    def on_llm_error(self, error, **kwargs):
        print(f"LLM error: {error}")
    
    def on_chain_start(self, serialized, inputs, **kwargs):
        print(f"Chain started: {serialized}")
    
    def on_tool_start(self, serialized, input_str, **kwargs):
        print(f"Tool {serialized['name']} started")

chain = LLMChain(llm=llm, prompt=prompt, callbacks=[CustomCallbackHandler()])
```

### Q26: How do you integrate external APIs as tools?
**A:** 
```python
from langchain.tools import Tool
import requests

def weather_api(location: str) -> str:
    response = requests.get(f"https://api.weather.com/{location}")
    return response.json()["temperature"]

weather_tool = Tool(
    name="Weather",
    func=weather_api,
    description="Get weather for a location. Input should be a city name."
)

agent = initialize_agent(
    tools=[weather_tool],
    llm=llm,
    agent="zero-shot-react-description"
)

agent.run("What's the weather in Boston?")
```

### Q27: How do you implement document Q&A with sources?
**A:** 
```python
from langchain.chains.qa_with_sources import load_qa_with_sources_chain

chain = load_qa_with_sources_chain(
    llm=ChatOpenAI(),
    chain_type="stuff"  # or "map_reduce", "refine"
)

result = chain(
    {
        "input_documents": docs,
        "question": "What is the main topic?"
    },
    return_only_outputs=True
)

print(result["output_text"])  # Includes source citations
```

### Q28: How do you implement conversational retrieval?
**A:** 
```python
from langchain.chains import ConversationalRetrievalChain

qa = ConversationalRetrievalChain.from_llm(
    llm=ChatOpenAI(),
    retriever=vectorstore.as_retriever(),
    memory=ConversationBufferMemory(memory_key="chat_history", return_messages=True)
)

qa({"question": "What is LangChain?"})
qa({"question": "How does it work?"})  # Understands "it" refers to LangChain
```

### Q29: How do you implement multi-document retrieval?
**A:** 
```python
from langchain.retrievers import MergerRetriever

# Multiple vector stores
retriever1 = vectorstore1.as_retriever()
retriever2 = vectorstore2.as_retriever()

# Merge results
merged_retriever = MergerRetriever(retrievers=[retriever1, retriever2])

qa = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=merged_retriever
)
```

### Q30: How do you implement caching in LangChain?
**A:** 
```python
from langchain.cache import InMemoryCache, RedisCache
import langchain

# In-memory caching
langchain.llm_cache = InMemoryCache()

# Redis caching (production)
from redis import Redis
langchain.llm_cache = RedisCache(redis_=Redis())

# Now LLM calls are automatically cached
llm = OpenAI()
llm("Tell me a joke")  # First call: hits API
llm("Tell me a joke")  # Second call: returns cached result
```

---

## Chains & Agents

### Q31: What are the different agent types?
**A:** 
- **zero-shot-react-description**: General purpose, decides tools based on descriptions
- **react-docstore**: For document-based Q&A with search/lookup tools
- **conversational-react-description**: ReAct with conversation memory
- **structured-input-react-description**: For tools requiring multiple inputs
- **openai-functions**: Uses OpenAI function calling API

Choose based on use case and tool complexity.

### Q32: How do you create a zero-shot agent?
**A:** 
```python
from langchain.agents import initialize_agent, AgentType

tools = [search_tool, calculator_tool]

agent = initialize_agent(
    tools=tools,
    llm=llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True,
    max_iterations=5,
    early_stopping_method="generate"
)

agent.run("What's 25% of the GDP of France?")
```

### Q33: How do you create a custom agent?
**A:** 
```python
from langchain.agents import Tool, AgentExecutor, BaseMultiActionAgent

class CustomAgent(BaseMultiActionAgent):
    def plan(self, intermediate_steps, **kwargs):
        # Your custom planning logic
        return [AgentAction(tool="search", tool_input="query", log="")]
    
    @property
    def input_keys(self):
        return ["input"]

agent = CustomAgent()
agent_executor = AgentExecutor.from_agent_and_tools(
    agent=agent,
    tools=tools,
    verbose=True
)
```

### Q34: How do you implement Plan-and-Execute agent?
**A:** 
```python
from langchain_experimental.plan_and_execute import PlanAndExecute, load_agent_executor, load_chat_planner

planner = load_chat_planner(llm)
executor = load_agent_executor(llm, tools)

agent = PlanAndExecute(
    planner=planner,
    executor=executor
)

agent.run("Research climate change and write a report")
# Creates plan first, then executes each step
```

### Q35: How do you implement OpenAI Functions agent?
**A:** 
```python
from langchain.agents import initialize_agent, AgentType

tools = [search_tool, calculator_tool]

agent = initialize_agent(
    tools=tools,
    llm=ChatOpenAI(model="gpt-4", temperature=0),
    agent=AgentType.OPENAI_FUNCTIONS,
    verbose=True
)

# Uses OpenAI's native function calling
agent.run("Find the weather in Boston and calculate 25% of the temperature")
```

### Q36: How do you implement multi-agent collaboration?
**A:** 
```python
# Create specialized agents
researcher = initialize_agent([search_tool], llm, agent="zero-shot-react-description")
analyst = initialize_agent([calculator_tool], llm, agent="zero-shot-react-description")

# Orchestrator
def multi_agent_task(query):
    # Step 1: Research
    research_result = researcher.run(f"Research: {query}")
    
    # Step 2: Analyze
    analysis = analyst.run(f"Analyze this data: {research_result}")
    
    # Step 3: Synthesize
    synthesis_chain = LLMChain(llm=llm, prompt=synthesis_prompt)
    final_result = synthesis_chain.run(research=research_result, analysis=analysis)
    
    return final_result
```

### Q37: How do you implement agent memory?
**A:** 
```python
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory(memory_key="chat_history")

agent = initialize_agent(
    tools=tools,
    llm=llm,
    agent=AgentType.CONVERSATIONAL_REACT_DESCRIPTION,
    memory=memory
)

agent.run("My name is Alice")
agent.run("What's my name?")  # Agent remembers
```

### Q38: How do you implement tool error handling?
**A:** 
```python
from langchain.tools import Tool

def safe_tool_function(input_str):
    try:
        result = risky_function(input_str)
        return result
    except Exception as e:
        return f"Error: {str(e)}"

tool = Tool(
    name="SafeTool",
    func=safe_tool_function,
    description="A tool with error handling"
)

# Agent can handle tool failures gracefully
agent = initialize_agent([tool], llm, agent="zero-shot-react-description")
```

### Q39: How do you limit agent iterations?
**A:** 
```python
agent = initialize_agent(
    tools=tools,
    llm=llm,
    agent="zero-shot-react-description",
    max_iterations=5,  # Maximum steps
    max_execution_time=60,  # Maximum seconds
    early_stopping_method="generate"  # or "force"
)

# Agent stops after 5 iterations or 60 seconds
```

### Q40: How do you implement agent tracing?
**A:** 
```python
from langchain.callbacks import get_openai_callback

with get_openai_callback() as cb:
    result = agent.run("Complex task")
    print(f"Total Tokens: {cb.total_tokens}")
    print(f"Prompt Tokens: {cb.prompt_tokens}")
    print(f"Completion Tokens: {cb.completion_tokens}")
    print(f"Total Cost (USD): ${cb.total_cost}")
```

### Q41: How do you implement agent with custom prompts?
**A:** 
```python
from langchain.agents import ZeroShotAgent

prefix = """Answer questions as best you can. You have access to these tools:"""
suffix = """Begin! Remember to be helpful and accurate.

Question: {input}
Thought: {agent_scratchpad}"""

prompt = ZeroShotAgent.create_prompt(
    tools=tools,
    prefix=prefix,
    suffix=suffix,
    input_variables=["input", "agent_scratchpad"]
)

llm_chain = LLMChain(llm=llm, prompt=prompt)
agent = ZeroShotAgent(llm_chain=llm_chain, tools=tools)
agent_executor = AgentExecutor.from_agent_and_tools(agent=agent, tools=tools)
```

### Q42: How do you implement structured tool inputs?
**A:** 
```python
from langchain.tools import StructuredTool
from pydantic import BaseModel, Field

class CalculatorInput(BaseModel):
    operation: str = Field(description="math operation: add, subtract, multiply, divide")
    a: float = Field(description="first number")
    b: float = Field(description="second number")

def calculator(operation: str, a: float, b: float) -> float:
    if operation == "add":
        return a + b
    elif operation == "multiply":
        return a * b
    # ...

calculator_tool = StructuredTool.from_function(
    func=calculator,
    name="Calculator",
    description="Perform math operations",
    args_schema=CalculatorInput
)
```

### Q43: How do you implement agent checkpointing?
**A:** 
```python
class CheckpointAgent:
    def __init__(self):
        self.checkpoints = []
    
    def save_checkpoint(self, state):
        self.checkpoints.append({
            "state": state,
            "timestamp": datetime.now()
        })
    
    def run_with_checkpoints(self, task):
        for step in self.plan_steps(task):
            self.save_checkpoint(self.current_state)
            try:
                result = self.execute_step(step)
            except Exception as e:
                # Restore from last checkpoint
                self.restore_checkpoint(self.checkpoints[-1])
                raise
```

### Q44: How do you implement agent reflection?
**A:** 
```python
# Create chain that reflects on agent output
reflection_chain = LLMChain(
    llm=llm,
    prompt=PromptTemplate(
        template="""Review this agent output:
        {output}
        
        Is it correct and complete? If not, what's missing?"""
    )
)

# Agent loop with reflection
def agent_with_reflection(task, max_iterations=3):
    for i in range(max_iterations):
        result = agent.run(task)
        
        # Reflect
        reflection = reflection_chain.run(output=result)
        
        if "correct and complete" in reflection.lower():
            return result
        
        # Refine task based on reflection
        task = f"{task}\n\nPrevious attempt: {result}\nImprovement needed: {reflection}"
    
    return result
```

### Q45: How do you implement parallel tool execution?
**A:** 
```python
import asyncio
from langchain.tools import Tool

# Async tools
async def async_search(query):
    return await search_api(query)

async_tool = Tool(
    name="AsyncSearch",
    func=lambda q: asyncio.run(async_search(q)),
    coroutine=async_search,  # For true async
    description="Search the web"
)

# Agent executes tools in parallel when possible
agent = initialize_agent(
    tools=[async_tool],
    llm=llm,
    agent="zero-shot-react-description"
)
```

---

## Production & Advanced

### Q46: How do you deploy a LangChain app to production?
**A:** Considerations:
```python
# Production setup
import os
from langchain.cache import RedisCache
from langchain.callbacks import get_openai_callback
import langchain

# Caching
langchain.llm_cache = RedisCache(redis_url=os.getenv("REDIS_URL"))

# Monitoring
class ProductionHandler(BaseCallbackHandler):
    def on_llm_end(self, response, **kwargs):
        log_to_monitoring_system(response)

# Initialize with production config
llm = ChatOpenAI(
    temperature=0,
    model="gpt-4",
    max_retries=3,
    request_timeout=30,
    callbacks=[ProductionHandler()]
)
```

### Q47: How do you implement error handling in chains?
**A:** 
```python
from langchain.schema import OutputParserException

def robust_chain(input_data):
    try:
        result = chain.run(input_data)
        return {"status": "success", "result": result}
    except OutputParserException as e:
        # Parsing failed - try with different prompt
        return fallback_chain.run(input_data)
    except Exception as e:
        logger.error(f"Chain failed: {e}")
        return {"status": "error", "message": str(e)}
```

### Q48: How do you implement rate limiting?
**A:** 
```python
from langchain.llms import OpenAI
from langchain.callbacks import RateLimitCallback

# Rate limit callback
rate_limiter = RateLimitCallback(
    max_requests_per_minute=60,
    max_tokens_per_minute=90000
)

llm = OpenAI(callbacks=[rate_limiter])

# Will automatically throttle requests
for query in queries:
    result = llm(query)
```

### Q49: How do you implement LangChain with FastAPI?
**A:** 
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

# Initialize chain once
qa_chain = RetrievalQA.from_chain_type(...)

class Query(BaseModel):
    question: str

@app.post("/ask")
async def ask_question(query: Query):
    result = qa_chain({"query": query.question})
    return {"answer": result["result"]}

# Run: uvicorn main:app
```

### Q50: How do you implement cost tracking?
**A:** 
```python
from langchain.callbacks import get_openai_callback

total_cost = 0

def track_costs(query):
    global total_cost
    
    with get_openai_callback() as cb:
        result = chain.run(query)
        total_cost += cb.total_cost
        
        print(f"Query cost: ${cb.total_cost}")
        print(f"Total cost: ${total_cost}")
        
        return result
```

### Q51: How do you implement LangChain testing?
**A:** 
```python
import pytest
from langchain.llms.fake import FakeListLLM

def test_chain():
    # Mock LLM with predefined responses
    fake_llm = FakeListLLM(responses=["Mocked response"])
    
    chain = LLMChain(llm=fake_llm, prompt=prompt)
    result = chain.run("test input")
    
    assert result == "Mocked response"

def test_agent():
    # Mock tools
    mock_tool = Tool(
        name="MockTool",
        func=lambda x: "Mocked tool result",
        description="A mock tool"
    )
    
    agent = initialize_agent([mock_tool], fake_llm, agent="zero-shot-react-description")
    result = agent.run("test task")
    
    assert "Mocked tool result" in result
```

### Q52: How do you implement LangChain with async?
**A:** 
```python
from langchain.chains import LLMChain
import asyncio

# Async chain execution
async def async_chain_run(inputs):
    tasks = [chain.arun(inp) for inp in inputs]
    results = await asyncio.gather(*tasks)
    return results

# Async agent
async def async_agent_run(query):
    result = await agent.arun(query)
    return result

# Run
asyncio.run(async_chain_run(["query1", "query2"]))
```

### Q53: How do you implement custom chain types?
**A:** 
```python
from langchain.chains.base import Chain

class CustomChain(Chain):
    llm: BaseLanguageModel
    prompt: PromptTemplate
    
    @property
    def input_keys(self) -> List[str]:
        return ["input"]
    
    @property
    def output_keys(self) -> List[str]:
        return ["output"]
    
    def _call(self, inputs):
        prompt_value = self.prompt.format(**inputs)
        response = self.llm(prompt_value)
        
        # Custom processing
        processed = self.custom_processing(response)
        
        return {"output": processed}
    
    def custom_processing(self, text):
        # Your custom logic
        return text.upper()
```

### Q54: How do you implement batch processing?
**A:** 
```python
from langchain.chains import LLMChain

chain = LLMChain(llm=llm, prompt=prompt)

# Batch inputs
inputs = [{"product": f"product_{i}"} for i in range(100)]

# Process in batches
batch_size = 10
results = []

for i in range(0, len(inputs), batch_size):
    batch = inputs[i:i+batch_size]
    batch_results = chain.apply(batch)
    results.extend(batch_results)
```

### Q55: How do you implement LangChain monitoring?
**A:** 
```python
from langsmith import Client
import os

os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-key"
os.environ["LANGCHAIN_PROJECT"] = "my-project"

# Now all chains/agents automatically traced to LangSmith

chain = LLMChain(llm=llm, prompt=prompt)
chain.run("test")  # Automatically logged to LangSmith
```

### Q56: How do you implement fallback chains?
**A:** 
```python
from langchain.chains import LLMChain

primary_chain = LLMChain(llm=gpt4, prompt=prompt)
fallback_chain = LLMChain(llm=gpt3_5, prompt=simplified_prompt)

def chain_with_fallback(input_data):
    try:
        return primary_chain.run(input_data)
    except Exception as e:
        logger.warning(f"Primary chain failed: {e}, using fallback")
        return fallback_chain.run(input_data)
```

### Q57: How do you implement LangChain with vector stores?
**A:**
```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings

# Create FAISS index from documents
vectorstore = FAISS.from_documents(
    documents=docs,
    embedding=OpenAIEmbeddings()
)

# Save index for persistence
vectorstore.save_local("./faiss_index")

# Load existing index
vectorstore = FAISS.load_local("./faiss_index", OpenAIEmbeddings())

# Use in RAG
retriever = vectorstore.as_retriever()
qa = RetrievalQA.from_chain_type(llm=llm, retriever=retriever)
```

### Q58: How do you implement document QA at scale?
**A:** 
```python
# For large document sets
from langchain.chains import MapReduceDocumentsChain, ReduceDocumentsChain

# Map: Process each doc separately
map_chain = LLMChain(llm=llm, prompt=map_prompt)

# Reduce: Combine results
reduce_chain = LLMChain(llm=llm, prompt=reduce_prompt)

# Combine
combine_chain = MapReduceDocumentsChain(
    llm_chain=map_chain,
    reduce_documents_chain=ReduceDocumentsChain(llm_chain=reduce_chain)
)

# Process many documents efficiently
result = combine_chain.run(input_documents=large_doc_set, question="query")
```

### Q59: What are common LangChain anti-patterns?
**A:** Avoid:
- **No error handling**: Chains fail unpredictably
- **No caching**: Expensive repeated calls
- **No monitoring**: Can't debug issues
- **Overusing agents**: Simple tasks don't need agents
- **Ignoring costs**: Uncontrolled token usage
- **No testing**: Discover bugs in production
- **Synchronous for long chains**: Use async
- **Not using LCEL**: Old imperative style harder to maintain
- **No versioning**: Can't reproduce results

### Q60: What's the future of LangChain?
**A:** Trends:
- **LangGraph**: More control over agent flows
- **LangServe**: Easy API deployment
- **LangSmith**: Better observability
- **More integrations**: Every data source, LLM, vector DB
- **Performance**: Faster execution, better caching
- **Simpler APIs**: LCEL becoming standard
- **Production focus**: More reliability, monitoring tools
- **Multi-modal**: Image, audio, video support

LangChain is becoming the standard framework for LLM applications!

---

## LangGraph & Advanced Workflows

### Q61: What is LangGraph and why use it?
**A:** LangGraph is LangChain's library for building stateful, cyclic agent workflows:

```python
from langgraph.graph import StateGraph, END

# Define state
class AgentState(TypedDict):
    messages: List[Message]
    next_step: str

# Build graph
workflow = StateGraph(AgentState)

# Add nodes
workflow.add_node("researcher", research_node)
workflow.add_node("writer", write_node)
workflow.add_node("reviewer", review_node)

# Add edges
workflow.add_edge("researcher", "writer")
workflow.add_conditional_edges(
    "reviewer",
    lambda state: "writer" if state["feedback"] else END
)

# Compile
app = workflow.compile()
result = app.invoke(initial_state)
```

**Benefits over standard chains**:
- Explicit state management
- Cyclic flows (loops, retries)
- Conditional branching
- Better debugging
- Human-in-the-loop

Use for complex agents needing multiple iterations.

### Q62: How do you implement human-in-the-loop with LangGraph?
**A:** 
```python
from langgraph.checkpoint import MemorySaver
from langgraph.graph import StateGraph

class WorkflowState(TypedDict):
    task: str
    draft: str
    approved: bool

def create_draft(state):
    return {"draft": llm.invoke(state["task"])}

def human_review(state):
    # Pause execution for human input
    return state  # Human will update 'approved'

workflow = StateGraph(WorkflowState)
workflow.add_node("draft", create_draft)
workflow.add_node("review", human_review)

workflow.add_conditional_edges(
    "review",
    lambda s: "draft" if not s["approved"] else END,
    {True: END, False: "draft"}
)

# Use checkpointer to persist state
memory = MemorySaver()
app = workflow.compile(checkpointer=memory)

# Run until human review needed
config = {"configurable": {"thread_id": "abc123"}}
result = app.invoke({"task": "Write article"}, config)

# Human reviews offline...
# Resume with approval
result = app.invoke(
    {"approved": True}, 
    config  # Same thread_id resumes
)
```

### Q63: How do you implement agent supervision with LangGraph?
**A:** Supervisor pattern for multi-agent coordination:

```python
from langchain.chat_models import ChatOpenAI
from langgraph.graph import StateGraph

class SupervisorState(TypedDict):
    messages: List[Message]
    next_worker: str
    
# Worker agents
researcher = create_agent(llm, [search_tool], "You research topics")
writer = create_agent(llm, [], "You write content")

# Supervisor agent
supervisor_prompt = """You coordinate workers.
Workers: researcher, writer
Decide next worker or FINISH."""

def supervisor_node(state):
    decision = llm.invoke([
        SystemMessage(content=supervisor_prompt),
        *state["messages"]
    ])
    return {"next_worker": decision.content}

def researcher_node(state):
    result = researcher.invoke(state["messages"])
    return {"messages": [result]}

def writer_node(state):
    result = writer.invoke(state["messages"])
    return {"messages": [result]}

# Build graph
workflow = StateGraph(SupervisorState)
workflow.add_node("supervisor", supervisor_node)
workflow.add_node("researcher", researcher_node)
workflow.add_node("writer", writer_node)

# Routing
workflow.add_conditional_edges(
    "supervisor",
    lambda s: s["next_worker"],
    {
        "researcher": "researcher",
        "writer": "writer",
        "FINISH": END
    }
)

workflow.add_edge("researcher", "supervisor")
workflow.add_edge("writer", "supervisor")

app = workflow.compile()
```

### Q64: How do you implement streaming with LangGraph?
**A:** 
```python
from langgraph.graph import StateGraph

async def stream_workflow(input_data):
    app = workflow.compile()
    
    # Stream intermediate steps
    async for event in app.astream(input_data):
        node_name = event["node"]
        output = event["output"]
        
        print(f"Node: {node_name}")
        print(f"Output: {output}")
        
        # Stream to UI/client
        yield {
            "step": node_name,
            "data": output,
            "timestamp": time.time()
        }

# Usage
async for step in stream_workflow({"task": "Research AI"}):
    print(f"Step {step['step']}: {step['data']}")
```

### Q65: How do you implement error handling in LangGraph?
**A:** 
```python
from langgraph.graph import StateGraph

class WorkflowState(TypedDict):
    task: str
    result: str
    errors: List[str]
    retry_count: int

def risky_operation(state):
    try:
        result = external_api_call(state["task"])
        return {"result": result, "retry_count": 0}
    except Exception as e:
        return {
            "errors": [str(e)],
            "retry_count": state.get("retry_count", 0) + 1
        }

def error_handler(state):
    if state["errors"]:
        # Log error
        log_error(state["errors"][-1])
        
        # Decide: retry or fail
        if state["retry_count"] < 3:
            return "retry"
        else:
            return "fallback"
    return "success"

workflow = StateGraph(WorkflowState)
workflow.add_node("operation", risky_operation)
workflow.add_node("fallback", fallback_handler)

workflow.add_conditional_edges(
    "operation",
    error_handler,
    {
        "retry": "operation",
        "fallback": "fallback",
        "success": END
    }
)

app = workflow.compile()
```

### Q66: How do you implement parallel execution in LangGraph?
**A:** 
```python
from langgraph.graph import StateGraph
import asyncio

class ParallelState(TypedDict):
    query: str
    web_results: List
    db_results: List
    vector_results: List

async def web_search(state):
    results = await search_web(state["query"])
    return {"web_results": results}

async def db_search(state):
    results = await search_database(state["query"])
    return {"db_results": results}

async def vector_search(state):
    results = await search_vectors(state["query"])
    return {"vector_results": results}

def merge_results(state):
    all_results = (
        state["web_results"] +
        state["db_results"] +
        state["vector_results"]
    )
    return {"final_results": rank_and_merge(all_results)}

workflow = StateGraph(ParallelState)

# Add parallel nodes
workflow.add_node("web", web_search)
workflow.add_node("db", db_search)
workflow.add_node("vector", vector_search)
workflow.add_node("merge", merge_results)

# All three run in parallel
workflow.set_entry_point("web")
workflow.set_entry_point("db")
workflow.set_entry_point("vector")

# All feed into merge
workflow.add_edge("web", "merge")
workflow.add_edge("db", "merge")
workflow.add_edge("vector", "merge")
workflow.add_edge("merge", END)

app = workflow.compile()

# Execute - web, db, vector run concurrently
result = await app.ainvoke({"query": "LangChain"})
```

### Q67: How do you implement agent memory with LangGraph?
**A:** 
```python
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import StateGraph

class ConversationState(TypedDict):
    messages: List[Message]
    user_id: str
    context: dict

# Persistent checkpointer
checkpointer = SqliteSaver.from_conn_string("conversations.db")

def chat_node(state):
    response = llm.invoke(state["messages"])
    return {
        "messages": state["messages"] + [response],
        "context": update_context(state["context"], response)
    }

workflow = StateGraph(ConversationState)
workflow.add_node("chat", chat_node)
workflow.add_edge("chat", END)

# Compile with checkpointer
app = workflow.compile(checkpointer=checkpointer)

# Each user gets their own thread
def chat(user_id, message):
    config = {"configurable": {"thread_id": user_id}}
    
    result = app.invoke(
        {
            "messages": [HumanMessage(content=message)],
            "user_id": user_id
        },
        config=config
    )
    
    return result["messages"][-1]

# Conversation persists across calls
chat("user123", "Hi, I'm Alice")
chat("user123", "What's my name?")  # Remembers "Alice"
```

### Q68: How do you implement sub-graphs in LangGraph?
**A:** 
```python
from langgraph.graph import StateGraph

# Sub-workflow for research
def create_research_subgraph():
    subgraph = StateGraph(ResearchState)
    subgraph.add_node("search", search_node)
    subgraph.add_node("filter", filter_node)
    subgraph.add_node("summarize", summarize_node)
    
    subgraph.add_edge("search", "filter")
    subgraph.add_edge("filter", "summarize")
    
    return subgraph.compile()

# Main workflow
class MainState(TypedDict):
    task: str
    research_results: str
    final_output: str

research_workflow = create_research_subgraph()

def research_node(state):
    # Execute sub-workflow
    result = research_workflow.invoke({"query": state["task"]})
    return {"research_results": result}

def write_node(state):
    output = llm.invoke(f"Write about: {state['research_results']}")
    return {"final_output": output}

# Main workflow
workflow = StateGraph(MainState)
workflow.add_node("research", research_node)
workflow.add_node("write", write_node)
workflow.add_edge("research", "write")
workflow.add_edge("write", END)

app = workflow.compile()
```

### Q69: How do you implement time-based triggers in LangGraph?
**A:** 
```python
import asyncio
from datetime import datetime, timedelta

class ScheduledWorkflowState(TypedDict):
    task: str
    last_run: datetime
    interval_minutes: int

async def scheduled_task(state):
    # Check if enough time has passed
    now = datetime.now()
    last_run = state.get("last_run")
    
    if last_run:
        elapsed = (now - last_run).total_seconds() / 60
        if elapsed < state["interval_minutes"]:
            await asyncio.sleep((state["interval_minutes"] - elapsed) * 60)
    
    # Execute task
    result = await execute_task(state["task"])
    
    return {
        "last_run": datetime.now(),
        "result": result
    }

def should_continue(state):
    # Run indefinitely or until condition met
    return "task" if state.get("continue", True) else END

workflow = StateGraph(ScheduledWorkflowState)
workflow.add_node("task", scheduled_task)
workflow.add_conditional_edges("task", should_continue)

app = workflow.compile()

# Run periodic task
await app.ainvoke({
    "task": "Check for updates",
    "interval_minutes": 5
})
```

### Q70: How do you implement agent collaboration in LangGraph?
**A:** 
```python
class CollaborationState(TypedDict):
    task: str
    proposals: List[dict]
    consensus: str

# Multiple agents propose solutions
def agent_proposal(agent_name, state):
    proposal = llm.invoke(f"{agent_name} proposes solution for: {state['task']}")
    return {
        "proposals": state["proposals"] + [{
            "agent": agent_name,
            "solution": proposal
        }]
    }

def agent1_node(state):
    return agent_proposal("Agent1", state)

def agent2_node(state):
    return agent_proposal("Agent2", state)

def agent3_node(state):
    return agent_proposal("Agent3", state)

def consensus_node(state):
    # Analyze all proposals
    consensus = llm.invoke(f"""
    Review these proposals and create consensus solution:
    {state['proposals']}
    """)
    return {"consensus": consensus}

# Build collaboration workflow
workflow = StateGraph(CollaborationState)

workflow.add_node("agent1", agent1_node)
workflow.add_node("agent2", agent2_node)
workflow.add_node("agent3", agent3_node)
workflow.add_node("consensus", consensus_node)

# Agents work in parallel
workflow.set_entry_point("agent1")
workflow.set_entry_point("agent2")
workflow.set_entry_point("agent3")

# All feed into consensus
workflow.add_edge("agent1", "consensus")
workflow.add_edge("agent2", "consensus")
workflow.add_edge("agent3", "consensus")
workflow.add_edge("consensus", END)

app = workflow.compile()
```

### Q71: How do you implement workflow versioning?
**A:** 
```python
from typing import Literal

WorkflowVersion = Literal["v1", "v2", "v3"]

class VersionedWorkflowState(TypedDict):
    input: str
    version: WorkflowVersion
    output: str

def route_version(state) -> str:
    return f"process_{state['version']}"

# Different versions of processing
def process_v1(state):
    return {"output": old_processing(state["input"])}

def process_v2(state):
    return {"output": improved_processing(state["input"])}

def process_v3(state):
    return {"output": latest_processing(state["input"])}

workflow = StateGraph(VersionedWorkflowState)

workflow.add_node("process_v1", process_v1)
workflow.add_node("process_v2", process_v2)
workflow.add_node("process_v3", process_v3)

# Route based on version
workflow.set_conditional_entry_point(
    route_version,
    {
        "process_v1": "process_v1",
        "process_v2": "process_v2",
        "process_v3": "process_v3"
    }
)

workflow.add_edge("process_v1", END)
workflow.add_edge("process_v2", END)
workflow.add_edge("process_v3", END)

app = workflow.compile()

# Use specific version
result = app.invoke({"input": "data", "version": "v2"})
```

### Q72: How do you implement agent debugging with LangGraph?
**A:** 
```python
from langgraph.graph import StateGraph
from langgraph.prebuilt import ToolExecutor

class DebugState(TypedDict):
    messages: List[Message]
    debug_info: List[dict]

def debug_node(state):
    # Log state at each step
    debug_entry = {
        "timestamp": time.time(),
        "messages": len(state["messages"]),
        "last_message": state["messages"][-1] if state["messages"] else None
    }
    
    return {"debug_info": state.get("debug_info", []) + [debug_entry]}

def agent_node(state):
    result = agent.invoke(state["messages"])
    return {"messages": state["messages"] + [result]}

# Wrap nodes with debugging
workflow = StateGraph(DebugState)
workflow.add_node("debug_before", debug_node)
workflow.add_node("agent", agent_node)
workflow.add_node("debug_after", debug_node)

workflow.add_edge("debug_before", "agent")
workflow.add_edge("agent", "debug_after")
workflow.add_edge("debug_after", END)

app = workflow.compile()

# Get full debug trace
result = app.invoke({"messages": [HumanMessage("Hello")]})
print(result["debug_info"])  # Full execution trace
```

### Q73: How do you implement conditional loops in LangGraph?
**A:** 
```python
class LoopState(TypedDict):
    task: str
    attempts: int
    max_attempts: int
    success: bool
    result: str

def attempt_task(state):
    try:
        result = risky_operation(state["task"])
        return {
            "result": result,
            "success": True
        }
    except Exception as e:
        return {
            "attempts": state["attempts"] + 1,
            "success": False,
            "error": str(e)
        }

def should_retry(state):
    if state["success"]:
        return "end"
    elif state["attempts"] < state["max_attempts"]:
        return "retry"
    else:
        return "failed"

workflow = StateGraph(LoopState)
workflow.add_node("attempt", attempt_task)
workflow.add_node("failed", lambda s: {"result": "Max attempts exceeded"})

workflow.set_entry_point("attempt")

workflow.add_conditional_edges(
    "attempt",
    should_retry,
    {
        "retry": "attempt",  # Loop back
        "end": END,
        "failed": "failed"
    }
)

workflow.add_edge("failed", END)

app = workflow.compile()

# Will retry up to max_attempts
result = app.invoke({
    "task": "unstable_operation",
    "attempts": 0,
    "max_attempts": 3
})
```

### Q74: How do you implement agent reflection in LangGraph?
**A:** 
```python
class ReflectionState(TypedDict):
    task: str
    draft: str
    critique: str
    iterations: int
    max_iterations: int

def generate_draft(state):
    draft = llm.invoke(f"Write about: {state['task']}")
    return {"draft": draft}

def critique_draft(state):
    critique = llm.invoke(f"""
    Critique this draft:
    {state['draft']}
    
    What can be improved?
    """)
    return {"critique": critique}

def should_continue(state):
    if state["iterations"] >= state["max_iterations"]:
        return "end"
    
    # Check if critique is satisfied
    if "excellent" in state["critique"].lower():
        return "end"
    
    return "improve"

def improve_draft(state):
    improved = llm.invoke(f"""
    Improve this draft based on critique:
    
    Draft: {state['draft']}
    Critique: {state['critique']}
    """)
    return {
        "draft": improved,
        "iterations": state["iterations"] + 1
    }

workflow = StateGraph(ReflectionState)
workflow.add_node("draft", generate_draft)
workflow.add_node("critique", critique_draft)
workflow.add_node("improve", improve_draft)

workflow.add_edge("draft", "critique")
workflow.add_edge("improve", "critique")

workflow.add_conditional_edges(
    "critique",
    should_continue,
    {
        "improve": "improve",
        "end": END
    }
)

app = workflow.compile()

# Self-improving loop
result = app.invoke({
    "task": "Write about LangChain",
    "iterations": 0,
    "max_iterations": 3
})
```

### Q75: How do you implement workflow cancellation?
**A:** 
```python
import asyncio
from langgraph.graph import StateGraph

class CancellableState(TypedDict):
    task: str
    cancel_requested: bool
    result: str

async def long_running_task(state):
    for i in range(10):
        if state.get("cancel_requested"):
            return {"result": "Cancelled"}
        
        await asyncio.sleep(1)  # Simulate work
        
        # Check cancellation between steps
        if state.get("cancel_requested"):
            return {"result": "Cancelled"}
    
    return {"result": "Completed"}

workflow = StateGraph(CancellableState)
workflow.add_node("task", long_running_task)
workflow.add_edge("task", END)

app = workflow.compile()

# Run with cancellation support
async def run_cancellable():
    task_handle = asyncio.create_task(
        app.ainvoke({"task": "long_operation"})
    )
    
    # Simulate cancellation after 3 seconds
    await asyncio.sleep(3)
    
    # Update state to request cancellation
    # (In practice, use external signal/database flag)
    task_handle.cancel()
    
    try:
        result = await task_handle
    except asyncio.CancelledError:
        print("Workflow cancelled")

asyncio.run(run_cancellable())
```

---

## Production Optimization

### Q76: How do you implement response caching in LangChain?
**A:** 
```python
from langchain.cache import InMemoryCache, RedisCache
from langchain.globals import set_llm_cache
import redis

# In-memory cache (development)
set_llm_cache(InMemoryCache())

# Redis cache (production)
redis_client = redis.Redis(host='localhost', port=6379)
set_llm_cache(RedisCache(redis_=redis_client))

# Now all LLM calls are cached
llm = OpenAI()
llm("What is LangChain?")  # Calls API
llm("What is LangChain?")  # Returns from cache!

# Semantic caching for similar queries
from langchain.cache import SQLiteCache
from langchain.embeddings import OpenAIEmbeddings

cache = SQLiteCache(
    database_path="semantic_cache.db",
    embedding=OpenAIEmbeddings(),
    similarity_threshold=0.9
)
set_llm_cache(cache)

# Similar queries hit cache
llm("What is LangChain?")
llm("Can you explain LangChain?")  # Cache hit (similar)!
```

**Benefit**: 80-90% cost reduction for repeated queries.

### Q77: How do you implement request batching?
**A:** 
```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
import asyncio

class BatchProcessor:
    def __init__(self, llm, batch_size=10):
        self.llm = llm
        self.batch_size = batch_size
        self.queue = []
    
    async def process_batch(self, items):
        # Process multiple items concurrently
        tasks = [
            self.llm.agenerate([item])
            for item in items
        ]
        results = await asyncio.gather(*tasks)
        return results
    
    async def add_and_process(self, item):
        self.queue.append(item)
        
        if len(self.queue) >= self.batch_size:
            batch = self.queue[:self.batch_size]
            self.queue = self.queue[self.batch_size:]
            
            return await self.process_batch(batch)
        
        return None

# Usage
processor = BatchProcessor(OpenAI(), batch_size=10)

# Accumulate and batch
for query in queries:
    result = await processor.add_and_process(query)
    if result:
        process_results(result)
```

### Q78: How do you implement retry logic with exponential backoff?
**A:** 
```python
from langchain.llms import OpenAI
from tenacity import retry, stop_after_attempt, wait_exponential
from langchain.callbacks import get_openai_callback

llm = OpenAI(
    max_retries=3,  # Built-in retries
    request_timeout=60
)

# Custom retry decorator
@retry(
    stop=stop_after_attempt(5),
    wait=wait_exponential(multiplier=1, min=2, max=60),
    reraise=True
)
def call_llm_with_retry(prompt):
    try:
        return llm(prompt)
    except Exception as e:
        logger.warning(f"LLM call failed: {e}, retrying...")
        raise

# Circuit breaker pattern
class CircuitBreakerLLM:
    def __init__(self, llm, failure_threshold=5, timeout=60):
        self.llm = llm
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failures = 0
        self.last_failure_time = 0
        self.state = "closed"  # closed, open, half-open
    
    def __call__(self, prompt):
        if self.state == "open":
            # Check if timeout passed
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "half-open"
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = self.llm(prompt)
            
            # Success - reset
            if self.state == "half-open":
                self.state = "closed"
            self.failures = 0
            
            return result
        
        except Exception as e:
            self.failures += 1
            self.last_failure_time = time.time()
            
            if self.failures >= self.failure_threshold:
                self.state = "open"
                logger.error("Circuit breaker opened")
            
            raise

llm = CircuitBreakerLLM(OpenAI())
```

### Q79: How do you implement cost tracking?
**A:** 
```python
from langchain.callbacks import get_openai_callback
from langchain.llms import OpenAI

class CostTracker:
    def __init__(self):
        self.total_tokens = 0
        self.total_cost = 0
        self.call_count = 0
    
    def track_call(self, callback):
        self.total_tokens += callback.total_tokens
        self.total_cost += callback.total_cost
        self.call_count += 1
    
    def get_stats(self):
        return {
            "total_calls": self.call_count,
            "total_tokens": self.total_tokens,
            "total_cost": f"${self.total_cost:.4f}",
            "avg_cost_per_call": f"${self.total_cost / max(self.call_count, 1):.4f}"
        }

tracker = CostTracker()
llm = OpenAI()

# Track individual calls
with get_openai_callback() as cb:
    result = llm("Tell me a joke")
    tracker.track_call(cb)
    print(f"Cost: ${cb.total_cost:.4f}")

# Track chain execution
chain = LLMChain(llm=llm, prompt=prompt)

with get_openai_callback() as cb:
    chain.run(input="query")
    tracker.track_call(cb)

print(tracker.get_stats())

# Budget enforcement
class BudgetLLM:
    def __init__(self, llm, max_cost=10.0):
        self.llm = llm
        self.max_cost = max_cost
        self.current_cost = 0
    
    def __call__(self, prompt):
        if self.current_cost >= self.max_cost:
            raise Exception(f"Budget exceeded: ${self.current_cost:.2f} >= ${self.max_cost}")
        
        with get_openai_callback() as cb:
            result = self.llm(prompt)
            self.current_cost += cb.total_cost
        
        return result

budget_llm = BudgetLLM(OpenAI(), max_cost=5.0)
```

### Q80: How do you implement token counting and optimization?
**A:** 
```python
import tiktoken
from langchain.text_splitter import RecursiveCharacterTextSplitter

class TokenOptimizer:
    def __init__(self, model="gpt-3.5-turbo", max_tokens=4096):
        self.encoding = tiktoken.encoding_for_model(model)
        self.max_tokens = max_tokens
    
    def count_tokens(self, text):
        return len(self.encoding.encode(text))
    
    def optimize_prompt(self, prompt, context, max_context_tokens=3000):
        prompt_tokens = self.count_tokens(prompt)
        available_tokens = self.max_tokens - prompt_tokens - 500  # Buffer for response
        
        # Trim context if needed
        if self.count_tokens(context) > available_tokens:
            # Split and keep most relevant
            splitter = RecursiveCharacterTextSplitter(
                chunk_size=available_tokens,
                length_function=self.count_tokens
            )
            chunks = splitter.split_text(context)
            context = chunks[0]  # Take first chunk
        
        return prompt + "\n\n" + context
    
    def batch_optimize(self, prompts):
        total_tokens = sum(self.count_tokens(p) for p in prompts)
        
        if total_tokens > self.max_tokens * 0.8:
            # Compress prompts
            compressed = [self.compress_prompt(p) for p in prompts]
            return compressed
        
        return prompts
    
    def compress_prompt(self, prompt):
        # Remove redundant information
        lines = prompt.split('\n')
        unique_lines = list(dict.fromkeys(lines))  # Remove duplicates
        return '\n'.join(unique_lines)

optimizer = TokenOptimizer()

# Optimize before sending
prompt = "Long prompt..."
context = "Very long context..."
optimized = optimizer.optimize_prompt(prompt, context)

print(f"Original: {optimizer.count_tokens(prompt + context)} tokens")
print(f"Optimized: {optimizer.count_tokens(optimized)} tokens")
```

### Q81: How do you implement rate limiting?
**A:** 
```python
from ratelimit import limits, sleep_and_retry
import time
from collections import deque

class RateLimitedLLM:
    def __init__(self, llm, max_calls=60, period=60):
        self.llm = llm
        self.max_calls = max_calls
        self.period = period
        self.calls = deque()
    
    @sleep_and_retry
    @limits(calls=60, period=60)
    def __call__(self, prompt):
        return self.llm(prompt)

# Token bucket algorithm
class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate
        self.last_refill = time.time()
    
    def consume(self, tokens=1):
        # Refill tokens
        now = time.time()
        elapsed = now - self.last_refill
        self.tokens = min(
            self.capacity,
            self.tokens + elapsed * self.refill_rate
        )
        self.last_refill = now
        
        # Try to consume
        if self.tokens >= tokens:
            self.tokens -= tokens
            return True
        
        return False
    
    def wait_time(self, tokens=1):
        if self.tokens >= tokens:
            return 0
        
        needed = tokens - self.tokens
        return needed / self.refill_rate

# Usage
bucket = TokenBucket(capacity=100, refill_rate=10)  # 10 tokens/sec

def rate_limited_call(prompt):
    if not bucket.consume(1):
        wait = bucket.wait_time(1)
        time.sleep(wait)
        bucket.consume(1)
    
    return llm(prompt)
```

### Q82: How do you implement async/parallel processing?
**A:** 
```python
import asyncio
from langchain.llms import OpenAI
from langchain.chains import LLMChain

# Async chain execution
async def process_queries_parallel(queries):
    llm = OpenAI()
    chain = LLMChain(llm=llm, prompt=prompt_template)
    
    # Create tasks
    tasks = [chain.arun(query) for query in queries]
    
    # Execute in parallel
    results = await asyncio.gather(*tasks)
    
    return results

# Usage
queries = ["Query 1", "Query 2", "Query 3"]
results = asyncio.run(process_queries_parallel(queries))

# With semaphore for concurrency control
async def process_with_concurrency_limit(queries, max_concurrent=5):
    semaphore = asyncio.Semaphore(max_concurrent)
    
    async def process_one(query):
        async with semaphore:
            return await chain.arun(query)
    
    tasks = [process_one(q) for q in queries]
    return await asyncio.gather(*tasks)

# Batch processing with rate limiting
async def batch_process(items, batch_size=10, delay=1.0):
    results = []
    
    for i in range(0, len(items), batch_size):
        batch = items[i:i+batch_size]
        
        # Process batch in parallel
        batch_results = await asyncio.gather(*[
            chain.arun(item) for item in batch
        ])
        
        results.extend(batch_results)
        
        # Rate limit between batches
        if i + batch_size < len(items):
            await asyncio.sleep(delay)
    
    return results
```

### Q83: How do you implement monitoring and alerting?
**A:** 
```python
from langchain.callbacks import BaseCallbackHandler
import prometheus_client as prom
from datadog import statsd

# Prometheus metrics
llm_calls = prom.Counter('llm_calls_total', 'Total LLM calls')
llm_errors = prom.Counter('llm_errors_total', 'Total LLM errors')
llm_latency = prom.Histogram('llm_latency_seconds', 'LLM call latency')
llm_tokens = prom.Counter('llm_tokens_total', 'Total tokens used')

class MonitoringCallback(BaseCallbackHandler):
    def on_llm_start(self, serialized, prompts, **kwargs):
        self.start_time = time.time()
        llm_calls.inc()
    
    def on_llm_end(self, response, **kwargs):
        latency = time.time() - self.start_time
        llm_latency.observe(latency)
        
        # Track tokens
        if hasattr(response, 'llm_output'):
            tokens = response.llm_output.get('token_usage', {})
            llm_tokens.inc(tokens.get('total_tokens', 0))
        
        # DataDog metrics
        statsd.histogram('llm.latency', latency)
        statsd.increment('llm.calls')
    
    def on_llm_error(self, error, **kwargs):
        llm_errors.inc()
        statsd.increment('llm.errors')
        
        # Alert on high error rate
        error_rate = llm_errors._value.get() / llm_calls._value.get()
        if error_rate > 0.1:  # 10% error rate
            send_alert(f"High LLM error rate: {error_rate:.2%}")

# Usage
llm = OpenAI(callbacks=[MonitoringCallback()])

# Expose metrics endpoint
from prometheus_client import start_http_server
start_http_server(8000)  # Metrics at http://localhost:8000
```

### Q84: How do you implement graceful degradation?
**A:** 
```python
class FallbackChain:
    def __init__(self, primary_llm, fallback_llm, cache=None):
        self.primary = primary_llm
        self.fallback = fallback_llm
        self.cache = cache
        self.failure_count = 0
    
    def run(self, prompt):
        # Try cache first
        if self.cache:
            cached = self.cache.get(prompt)
            if cached:
                return cached
        
        # Try primary LLM
        try:
            result = self.primary(prompt)
            self.failure_count = 0  # Reset on success
            
            if self.cache:
                self.cache.set(prompt, result)
            
            return result
        
        except Exception as e:
            self.failure_count += 1
            logger.warning(f"Primary LLM failed: {e}")
            
            # Use fallback
            try:
                result = self.fallback(prompt)
                logger.info("Fallback LLM succeeded")
                return result
            
            except Exception as e2:
                logger.error(f"Fallback also failed: {e2}")
                
                # Return cached/default response
                return self.get_default_response(prompt)
    
    def get_default_response(self, prompt):
        return "I'm temporarily unable to process your request. Please try again later."

# Tiered LLM strategy
class TieredLLM:
    def __init__(self):
        self.llms = [
            ("gpt-4", OpenAI(model="gpt-4"), 0.03),  # Expensive, accurate
            ("gpt-3.5", OpenAI(model="gpt-3.5-turbo"), 0.002),  # Cheap, fast
            ("local", LocalLLM(), 0)  # Free, basic
        ]
    
    def run(self, prompt, budget="medium"):
        if budget == "high":
            return self.llms[0][1](prompt)
        elif budget == "medium":
            return self.llms[1][1](prompt)
        else:
            return self.llms[2][1](prompt)

fallback_chain = FallbackChain(
    primary_llm=OpenAI(model="gpt-4"),
    fallback_llm=OpenAI(model="gpt-3.5-turbo")
)
```

### Q85: How do you implement A/B testing for prompts?
**A:** 
```python
import random

class PromptABTest:
    def __init__(self, variant_a, variant_b, llm, split=0.5):
        self.variant_a = variant_a
        self.variant_b = variant_b
        self.llm = llm
        self.split = split
        self.results = {"A": [], "B": []}
    
    def run(self, input_data, user_id=None):
        # Consistent assignment per user
        if user_id:
            variant = "A" if hash(user_id) % 2 == 0 else "B"
        else:
            variant = "A" if random.random() < self.split else "B"
        
        prompt_template = self.variant_a if variant == "A" else self.variant_b
        prompt = prompt_template.format(**input_data)
        
        # Execute
        start_time = time.time()
        result = self.llm(prompt)
        latency = time.time() - start_time
        
        # Track metrics
        self.results[variant].append({
            "input": input_data,
            "result": result,
            "latency": latency,
            "user_id": user_id
        })
        
        return result, variant
    
    def analyze(self):
        a_results = self.results["A"]
        b_results = self.results["B"]
        
        return {
            "variant_a": {
                "count": len(a_results),
                "avg_latency": sum(r["latency"] for r in a_results) / len(a_results),
            },
            "variant_b": {
                "count": len(b_results),
                "avg_latency": sum(r["latency"] for r in b_results) / len(b_results),
            }
        }

# Usage
prompt_a = PromptTemplate(template="Answer concisely: {question}")
prompt_b = PromptTemplate(template="Provide detailed answer: {question}")

ab_test = PromptABTest(prompt_a, prompt_b, llm, split=0.5)

for user_query in queries:
    result, variant = ab_test.run({"question": user_query}, user_id=user.id)
    print(f"Variant {variant}: {result}")

print(ab_test.analyze())
```

### Q86: How do you implement distributed tracing?
**A:** 
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.jaeger import JaegerExporter

# Setup tracing
trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)

jaeger_exporter = JaegerExporter(
    agent_host_name="localhost",
    agent_port=6831,
)
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(jaeger_exporter)
)

class TracedChain:
    def __init__(self, chain):
        self.chain = chain
    
    def run(self, input_data):
        with tracer.start_as_current_span("chain_execution") as span:
            span.set_attribute("input", str(input_data))
            
            try:
                result = self.chain.run(input_data)
                span.set_attribute("output", str(result))
                span.set_attribute("status", "success")
                return result
            
            except Exception as e:
                span.set_attribute("error", str(e))
                span.set_attribute("status", "error")
                raise

# LangChain callback for tracing
class TracingCallback(BaseCallbackHandler):
    def __init__(self, tracer):
        self.tracer = tracer
        self.spans = {}
    
    def on_chain_start(self, serialized, inputs, run_id, **kwargs):
        span = self.tracer.start_span(f"chain_{serialized.get('name', 'unknown')}")
        span.set_attribute("inputs", str(inputs))
        self.spans[run_id] = span
    
    def on_chain_end(self, outputs, run_id, **kwargs):
        span = self.spans.pop(run_id)
        span.set_attribute("outputs", str(outputs))
        span.end()
    
    def on_llm_start(self, serialized, prompts, run_id, **kwargs):
        span = self.tracer.start_span("llm_call")
        span.set_attribute("prompts", str(prompts))
        self.spans[run_id] = span
    
    def on_llm_end(self, response, run_id, **kwargs):
        span = self.spans.pop(run_id)
        span.set_attribute("response", str(response))
        span.end()
```

### Q87: How do you implement model fallback chains?
**A:** 
```python
from langchain.llms import OpenAI, Anthropic, Cohere

class ModelFallbackChain:
    def __init__(self):
        self.models = [
            ("gpt-4", OpenAI(model="gpt-4"), {"timeout": 30}),
            ("claude", Anthropic(), {"timeout": 30}),
            ("cohere", Cohere(), {"timeout": 30}),
        ]
        self.model_stats = {name: {"calls": 0, "failures": 0} 
                           for name, _, _ in self.models}
    
    def run(self, prompt):
        for model_name, model, config in self.models:
            try:
                self.model_stats[model_name]["calls"] += 1
                
                result = model(prompt, **config)
                
                logger.info(f"Success with {model_name}")
                return result
            
            except Exception as e:
                self.model_stats[model_name]["failures"] += 1
                logger.warning(f"{model_name} failed: {e}, trying next...")
                
                # Try next model
                continue
        
        raise Exception("All models failed")
    
    def get_stats(self):
        return {
            name: {
                **stats,
                "success_rate": 1 - (stats["failures"] / max(stats["calls"], 1))
            }
            for name, stats in self.model_stats.items()
        }
```

### Q88: How do you implement result validation?
**A:** 
```python
from pydantic import BaseModel, Field, validator
from langchain.output_parsers import PydanticOutputParser

class ValidatedResult(BaseModel):
    answer: str = Field(description="The answer to the question")
    confidence: float = Field(ge=0.0, le=1.0, description="Confidence score")
    sources: List[str] = Field(description="Source citations")
    
    @validator('answer')
    def answer_not_empty(cls, v):
        if not v or len(v.strip()) == 0:
            raise ValueError('Answer cannot be empty')
        return v
    
    @validator('sources')
    def has_sources(cls, v):
        if not v:
            raise ValueError('Must provide sources')
        return v

class ValidatingChain:
    def __init__(self, chain, validator):
        self.chain = chain
        self.validator = validator
    
    def run(self, input_data, max_retries=3):
        for attempt in range(max_retries):
            try:
                # Generate result
                result = self.chain.run(input_data)
                
                # Validate
                validated = self.validator.parse(result)
                
                # Additional business logic validation
                if not self.business_validation(validated):
                    raise ValueError("Business rules not satisfied")
                
                return validated
            
            except Exception as e:
                logger.warning(f"Validation failed (attempt {attempt + 1}): {e}")
                
                if attempt == max_retries - 1:
                    raise
                
                # Retry with refinement
                input_data = self.refine_input(input_data, e)
    
    def business_validation(self, result):
        # Custom validation logic
        if result.confidence < 0.5:
            return False
        
        if len(result.answer) < 10:
            return False
        
        return True

parser = PydanticOutputParser(pydantic_object=ValidatedResult)
validating_chain = ValidatingChain(chain, parser)
```

### Q89: How do you implement custom callbacks for logging?
**A:** 
```python
from langchain.callbacks.base import BaseCallbackHandler
import logging
import json

class DetailedLoggingCallback(BaseCallbackHandler):
    def __init__(self):
        self.logger = logging.getLogger(__name__)
        self.call_stack = []
    
    def on_chain_start(self, serialized, inputs, **kwargs):
        self.logger.info(f"Chain started: {serialized.get('name')}")
        self.logger.debug(f"Inputs: {json.dumps(inputs, indent=2)}")
        self.call_stack.append({
            "type": "chain",
            "name": serialized.get('name'),
            "start_time": time.time()
        })
    
    def on_chain_end(self, outputs, **kwargs):
        call = self.call_stack.pop()
        duration = time.time() - call["start_time"]
        
        self.logger.info(f"Chain ended: {call['name']} (took {duration:.2f}s)")
        self.logger.debug(f"Outputs: {json.dumps(outputs, indent=2)}")
    
    def on_llm_start(self, serialized, prompts, **kwargs):
        self.logger.info("LLM call started")
        for i, prompt in enumerate(prompts):
            self.logger.debug(f"Prompt {i}: {prompt[:200]}...")
    
    def on_llm_end(self, response, **kwargs):
        self.logger.info("LLM call ended")
        self.logger.debug(f"Response: {str(response)[:200]}...")
        
        # Log token usage
        if hasattr(response, 'llm_output'):
            tokens = response.llm_output.get('token_usage', {})
            self.logger.info(f"Tokens: {tokens}")
    
    def on_tool_start(self, serialized, input_str, **kwargs):
        self.logger.info(f"Tool started: {serialized.get('name')}")
        self.logger.debug(f"Tool input: {input_str}")
    
    def on_tool_end(self, output, **kwargs):
        self.logger.info("Tool ended")
        self.logger.debug(f"Tool output: {output}")
    
    def on_agent_action(self, action, **kwargs):
        self.logger.info(f"Agent action: {action.tool}")
        self.logger.debug(f"Action input: {action.tool_input}")
    
    def on_agent_finish(self, finish, **kwargs):
        self.logger.info("Agent finished")
        self.logger.debug(f"Final output: {finish.return_values}")

# Usage
logging.basicConfig(level=logging.INFO)
callback = DetailedLoggingCallback()

llm = OpenAI(callbacks=[callback])
chain = LLMChain(llm=llm, prompt=prompt, callbacks=[callback])
```

### Q90: How do you implement health checks?
**A:** 
```python
from fastapi import FastAPI, HTTPException
from langchain.llms import OpenAI

app = FastAPI()

class HealthChecker:
    def __init__(self, llm, vector_db=None):
        self.llm = llm
        self.vector_db = vector_db
        self.last_check = {}
    
    async def check_llm(self):
        try:
            start = time.time()
            result = await self.llm.agenerate(["test"])
            latency = time.time() - start
            
            return {
                "status": "healthy",
                "latency_ms": latency * 1000,
                "last_check": time.time()
            }
        except Exception as e:
            return {
                "status": "unhealthy",
                "error": str(e),
                "last_check": time.time()
            }
    
    async def check_vector_db(self):
        if not self.vector_db:
            return {"status": "not_configured"}
        
        try:
            start = time.time()
            # Test query
            await self.vector_db.asimilarity_search("test", k=1)
            latency = time.time() - start
            
            return {
                "status": "healthy",
                "latency_ms": latency * 1000
            }
        except Exception as e:
            return {
                "status": "unhealthy",
                "error": str(e)
            }
    
    async def full_health_check(self):
        return {
            "llm": await self.check_llm(),
            "vector_db": await self.check_vector_db(),
            "timestamp": time.time()
        }

health_checker = HealthChecker(OpenAI(), vector_db)

@app.get("/health")
async def health():
    result = await health_checker.full_health_check()
    
    # Return 503 if any component unhealthy
    if any(c.get("status") == "unhealthy" for c in result.values()):
        raise HTTPException(status_code=503, detail=result)
    
    return result

@app.get("/health/live")
async def liveness():
    # Simple liveness check
    return {"status": "alive"}

@app.get("/health/ready")
async def readiness():
    # Readiness check - can handle traffic?
    health = await health_checker.full_health_check()
    
    is_ready = all(
        c.get("status") in ["healthy", "not_configured"] 
        for c in health.values()
    )
    
    if not is_ready:
        raise HTTPException(status_code=503, detail=health)
    
    return health
```

---

## Expert Integration Patterns

### Q91: How do you integrate LangChain with FastAPI for production APIs?
**A:** 
```python
from fastapi import FastAPI, BackgroundTasks, HTTPException
from pydantic import BaseModel
from langchain.llms import OpenAI
from langchain.chains import LLMChain

app = FastAPI()

class QueryRequest(BaseModel):
    question: str
    user_id: str
    context: Optional[dict] = None

class QueryResponse(BaseModel):
    answer: str
    sources: List[str]
    confidence: float
    request_id: str

# Initialize chain
llm = OpenAI(temperature=0.7)
chain = LLMChain(llm=llm, prompt=prompt_template)

@app.post("/api/query", response_model=QueryResponse)
async def process_query(request: QueryRequest):
    try:
        # Run chain asynchronously
        result = await chain.arun(
            question=request.question,
            context=request.context
        )
        
        return QueryResponse(
            answer=result,
            sources=extract_sources(result),
            confidence=calculate_confidence(result),
            request_id=generate_request_id()
        )
    
    except Exception as e:
        logger.error(f"Query failed: {e}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/api/query/async")
async def process_query_async(
    request: QueryRequest,
    background_tasks: BackgroundTasks
):
    # Return immediately, process in background
    request_id = generate_request_id()
    
    background_tasks.add_task(
        process_and_store,
        request,
        request_id
    )
    
    return {"request_id": request_id, "status": "processing"}

@app.get("/api/result/{request_id}")
async def get_result(request_id: str):
    result = await result_store.get(request_id)
    
    if not result:
        return {"status": "processing"}
    
    return result
```

### Q92: How do you integrate with Streamlit for interactive demos?
**A:** 
```python
import streamlit as st
from langchain.llms import OpenAI
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferMemory

st.title("LangChain Chatbot")

# Initialize session state
if "messages" not in st.session_state:
    st.session_state.messages = []
    st.session_state.memory = ConversationBufferMemory()
    st.session_state.chain = ConversationChain(
        llm=OpenAI(),
        memory=st.session_state.memory
    )

# Display chat history
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.write(message["content"])

# Chat input
if prompt := st.chat_input("Ask me anything"):
    # Add user message
    st.session_state.messages.append({"role": "user", "content": prompt})
    
    with st.chat_message("user"):
        st.write(prompt)
    
    # Get bot response
    with st.chat_message("assistant"):
        with st.spinner("Thinking..."):
            response = st.session_state.chain.run(prompt)
            st.write(response)
    
    st.session_state.messages.append({"role": "assistant", "content": response})

# Sidebar with settings
with st.sidebar:
    st.subheader("Settings")
    temperature = st.slider("Temperature", 0.0, 1.0, 0.7)
    model = st.selectbox("Model", ["gpt-3.5-turbo", "gpt-4"])
    
    if st.button("Clear History"):
        st.session_state.messages = []
        st.session_state.memory.clear()
        st.rerun()
```

### Q93: How do you integrate with database systems?
**A:** 
```python
from langchain.sql_database import SQLDatabase
from langchain.chains import SQLDatabaseChain
from langchain_experimental.sql import SQLDatabaseSequentialChain

# Connect to database
db = SQLDatabase.from_uri("postgresql://user:pass@localhost/mydb")

# SQL generation chain
db_chain = SQLDatabaseChain.from_llm(
    llm=OpenAI(temperature=0),
    db=db,
    verbose=True
)

# Natural language to SQL
result = db_chain.run("How many users registered last month?")

# For complex queries - sequential chain
from langchain.chains import SQLDatabaseSequentialChain

sequential_chain = SQLDatabaseSequentialChain.from_llm(
    llm=OpenAI(temperature=0),
    database=db,
    query_checks=True,  # Validate SQL before execution
    return_intermediate_steps=True
)

result = sequential_chain("Show me top 10 products by revenue")

# Custom database integration
class CustomDBTool:
    def __init__(self, connection_string):
        self.db = SQLDatabase.from_uri(connection_string)
    
    def query_with_validation(self, natural_language_query):
        # Generate SQL
        sql = self.generate_sql(natural_language_query)
        
        # Validate (prevent DELETE, DROP, etc.)
        if not self.is_safe_query(sql):
            raise ValueError("Unsafe query detected")
        
        # Execute
        result = self.db.run(sql)
        
        # Format results
        return self.format_results(result)
    
    def is_safe_query(self, sql):
        dangerous_keywords = ["DELETE", "DROP", "UPDATE", "INSERT", "ALTER"]
        return not any(kw in sql.upper() for kw in dangerous_keywords)
```

### Q94: How do you integrate with messaging systems?
**A:** 
```python
from langchain.llms import OpenAI
import aio_pika
import asyncio

class MessageQueueHandler:
    def __init__(self, rabbitmq_url):
        self.rabbitmq_url = rabbitmq_url
        self.llm = OpenAI()
        self.chain = LLMChain(llm=self.llm, prompt=prompt)
    
    async def start_consuming(self):
        # Connect to RabbitMQ
        connection = await aio_pika.connect_robust(self.rabbitmq_url)
        channel = await connection.channel()
        
        # Declare queue
        queue = await channel.declare_queue('langchain_tasks', durable=True)
        
        # Start consuming
        await queue.consume(self.process_message)
        
        print("Started consuming messages...")
        await asyncio.Future()  # Run forever
    
    async def process_message(self, message):
        async with message.process():
            try:
                # Parse message
                task = json.loads(message.body)
                
                # Process with LangChain
                result = await self.chain.arun(task['input'])
                
                # Send result
                await self.send_result(task['task_id'], result)
                
            except Exception as e:
                logger.error(f"Failed to process message: {e}")
                # Send error notification
                await self.send_error(task['task_id'], str(e))
    
    async def send_result(self, task_id, result):
        # Publish result to result queue
        connection = await aio_pika.connect_robust(self.rabbitmq_url)
        channel = await connection.channel()
        
        await channel.default_exchange.publish(
            aio_pika.Message(
                body=json.dumps({
                    "task_id": task_id,
                    "result": result
                }).encode()
            ),
            routing_key="langchain_results"
        )

# Start consumer
handler = MessageQueueHandler("amqp://localhost")
asyncio.run(handler.start_consuming())
```

### Q95: How do you integrate with cloud storage?
**A:** 
```python
from langchain.document_loaders import S3FileLoader, GCSFileLoader
from langchain.vectorstores import FAISS
import boto3

class CloudStorageRAG:
    def __init__(self, bucket_name, aws_region='us-east-1'):
        self.bucket_name = bucket_name
        self.s3 = boto3.client('s3', region_name=aws_region)
        self.vectorstore = None
    
    def load_from_s3(self, prefix='documents/'):
        # List all objects in bucket
        response = self.s3.list_objects_v2(
            Bucket=self.bucket_name,
            Prefix=prefix
        )
        
        documents = []
        for obj in response.get('Contents', []):
            key = obj['Key']
            
            # Load document
            loader = S3FileLoader(
                bucket=self.bucket_name,
                key=key
            )
            docs = loader.load()
            documents.extend(docs)
        
        return documents
    
    def build_index(self):
        # Load documents from S3
        documents = self.load_from_s3()
        
        # Split
        text_splitter = RecursiveCharacterTextSplitter(
            chunk_size=1000,
            chunk_overlap=200
        )
        splits = text_splitter.split_documents(documents)
        
        # Create vectorstore
        self.vectorstore = FAISS.from_documents(
            splits,
            OpenAIEmbeddings()
        )
        
        # Save to S3
        self.vectorstore.save_local("index")
        self.upload_to_s3("index/")
    
    def upload_to_s3(self, local_path):
        # Upload index to S3
        for root, dirs, files in os.walk(local_path):
            for file in files:
                local_file = os.path.join(root, file)
                s3_key = f"indexes/{file}"
                self.s3.upload_file(local_file, self.bucket_name, s3_key)

# Usage
rag = CloudStorageRAG("my-documents-bucket")
rag.build_index()
```

### Q96: How do you integrate with webhooks?
**A:** 
```python
from fastapi import FastAPI, Request
from langchain.llms import OpenAI
import hmac
import hashlib

app = FastAPI()

class WebhookHandler:
    def __init__(self, llm, secret_key):
        self.llm = llm
        self.secret_key = secret_key
    
    def verify_signature(self, payload, signature):
        # Verify webhook signature
        expected = hmac.new(
            self.secret_key.encode(),
            payload.encode(),
            hashlib.sha256
        ).hexdigest()
        
        return hmac.compare_digest(expected, signature)
    
    async def process_webhook(self, event_type, data):
        # Process different event types
        if event_type == "new_message":
            return await self.handle_new_message(data)
        elif event_type == "document_uploaded":
            return await self.handle_document(data)
        else:
            logger.warning(f"Unknown event type: {event_type}")
            return None
    
    async def handle_new_message(self, data):
        # Generate response with LLM
        response = await self.llm.agenerate([data['message']])
        
        # Send back via API
        await self.send_response(data['chat_id'], response)
        
        return {"status": "processed"}

webhook_handler = WebhookHandler(OpenAI(), "secret_key_123")

@app.post("/webhook")
async def receive_webhook(request: Request):
    # Get payload
    payload = await request.body()
    signature = request.headers.get('X-Signature')
    
    # Verify signature
    if not webhook_handler.verify_signature(payload.decode(), signature):
        raise HTTPException(status_code=401, detail="Invalid signature")
    
    # Parse and process
    data = await request.json()
    result = await webhook_handler.process_webhook(
        data['event_type'],
        data['data']
    )
    
    return result
```

### Q97: How do you integrate with authentication systems?
**A:** 
```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from langchain.llms import OpenAI

security = HTTPBearer()

class AuthenticatedLangChainApp:
    def __init__(self):
        self.user_chains = {}  # User-specific chains
    
    def get_user_chain(self, user_id):
        if user_id not in self.user_chains:
            # Create user-specific chain with their data
            self.user_chains[user_id] = self.create_chain_for_user(user_id)
        
        return self.user_chains[user_id]
    
    def create_chain_for_user(self, user_id):
        # Load user's documents
        vectorstore = self.load_user_vectorstore(user_id)
        
        # Create RAG chain
        return RetrievalQA.from_chain_type(
            llm=OpenAI(),
            retriever=vectorstore.as_retriever()
        )

app = FastAPI()
auth_app = AuthenticatedLangChainApp()

async def verify_token(credentials: HTTPAuthorizationCredentials = Depends(security)):
    token = credentials.credentials
    
    # Verify JWT token
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        user_id = payload.get("user_id")
        return user_id
    except jwt.JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

@app.post("/api/query")
async def query(
    request: QueryRequest,
    user_id: str = Depends(verify_token)
):
    # Get user-specific chain
    chain = auth_app.get_user_chain(user_id)
    
    # Process query
    result = await chain.arun(request.question)
    
    return {"answer": result, "user_id": user_id}
```

### Q98: How do you integrate with analytics platforms?
**A:** 
```python
from langchain.callbacks import BaseCallbackHandler
import segment.analytics as analytics
from mixpanel import Mixpanel

class AnalyticsCallback(BaseCallbackHandler):
    def __init__(self, segment_key, mixpanel_key):
        analytics.write_key = segment_key
        self.mp = Mixpanel(mixpanel_key)
    
    def on_chain_start(self, serialized, inputs, run_id, **kwargs):
        # Track chain start
        analytics.track(
            user_id=inputs.get('user_id'),
            event='Chain Started',
            properties={
                'chain_type': serialized.get('name'),
                'run_id': str(run_id),
                'inputs': inputs
            }
        )
    
    def on_chain_end(self, outputs, run_id, **kwargs):
        # Track chain completion
        analytics.track(
            event='Chain Completed',
            properties={
                'run_id': str(run_id),
                'outputs': outputs,
                'timestamp': time.time()
            }
        )
    
    def on_llm_end(self, response, **kwargs):
        # Track LLM usage
        if hasattr(response, 'llm_output'):
            tokens = response.llm_output.get('token_usage', {})
            
            self.mp.track('llm_usage', {
                'total_tokens': tokens.get('total_tokens'),
                'prompt_tokens': tokens.get('prompt_tokens'),
                'completion_tokens': tokens.get('completion_tokens'),
                'model': response.llm_output.get('model_name')
            })

# Usage
callback = AnalyticsCallback(
    segment_key="YOUR_SEGMENT_KEY",
    mixpanel_key="YOUR_MIXPANEL_KEY"
)

chain = LLMChain(llm=OpenAI(), prompt=prompt, callbacks=[callback])
```

### Q99: How do you implement multi-tenancy?
**A:**
```python
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings
import os

class MultiTenantLangChain:
    def __init__(self, base_path="./tenant_indexes"):
        self.tenant_indexes = {}
        self.base_path = base_path
        self.embeddings = OpenAIEmbeddings()
        os.makedirs(base_path, exist_ok=True)

    def get_tenant_index(self, tenant_id):
        if tenant_id not in self.tenant_indexes:
            # Create/load tenant-specific FAISS index
            index_path = f"{self.base_path}/tenant_{tenant_id}"

            if os.path.exists(index_path):
                # Load existing index
                self.tenant_indexes[tenant_id] = FAISS.load_local(
                    index_path,
                    self.embeddings
                )
            else:
                # Create new empty index for tenant
                self.tenant_indexes[tenant_id] = None

        return self.tenant_indexes[tenant_id]

    def query(self, tenant_id, question):
        # Get tenant's vectorstore
        vectorstore = self.get_tenant_index(tenant_id)

        if vectorstore is None:
            return "No documents indexed for this tenant"

        # Create tenant-specific chain
        chain = RetrievalQA.from_chain_type(
            llm=OpenAI(),
            retriever=vectorstore.as_retriever()
        )

        return chain.run(question)

    def index_document(self, tenant_id, document):
        # Add tenant_id to metadata
        document.metadata["tenant_id"] = tenant_id

        # Get or create tenant index
        vectorstore = self.get_tenant_index(tenant_id)

        if vectorstore is None:
            # Create new index with first document
            vectorstore = FAISS.from_documents([document], self.embeddings)
            self.tenant_indexes[tenant_id] = vectorstore
        else:
            # Add to existing index
            vectorstore.add_documents([document])

        # Save index
        index_path = f"{self.base_path}/tenant_{tenant_id}"
        vectorstore.save_local(index_path)

# Usage
multi_tenant = MultiTenantLangChain()

# Tenant A
multi_tenant.index_document("tenant_a", doc_a)
result_a = multi_tenant.query("tenant_a", "Question for A")

# Tenant B - completely isolated
multi_tenant.index_document("tenant_b", doc_b)
result_b = multi_tenant.query("tenant_b", "Question for B")
```

### Q100: What are the best practices for production LangChain applications?
**A:** 

**1. Error Handling & Resilience**
- Implement retry logic with exponential backoff
- Use circuit breakers for external services
- Graceful degradation with fallback models
- Comprehensive error logging

**2. Performance & Cost**
- Cache LLM responses (in-memory, Redis, or semantic)
- Batch API calls when possible
- Use cheaper models for simple tasks
- Monitor and optimize token usage
- Implement rate limiting

**3. Monitoring & Observability**
- Custom callbacks for metrics
- Distributed tracing (OpenTelemetry)
- LangSmith for debugging
- Health checks and readiness probes
- Cost tracking per user/tenant

**4. Security**
- Input validation and sanitization
- Output filtering (no PII exposure)
- API authentication and rate limiting
- Tenant isolation for multi-tenancy
- Secrets management (env vars, vaults)

**5. Testing**
- Unit tests for chains and tools
- Integration tests with mock LLMs
- Evaluation datasets for quality
- A/B testing for prompts
- Load testing for scale

**6. Code Organization**
- Separate prompts from code
- Version control for prompts
- Modular chain composition
- Use LCEL for clarity
- Document tool descriptions well

**7. Deployment**
- Async endpoints for better throughput
- Background job processing for long tasks
- Auto-scaling based on load
- Blue-green deployments
- Canary releases for new prompts

**8. Data Management**
- Regular vector index updates
- Document versioning
- Backup strategies
- GDPR compliance (data deletion)
- Audit logs

**Key Insight**: Treat LLM apps like traditional software - test, monitor, version control, and iterate based on real usage data!

---

## Advanced RAG Techniques

### Q101: What is Hybrid Search in RAG?
**A:** Combines vector similarity search with keyword-based search:
```python
from langchain.retrievers import EnsembleRetriever
from langchain.retrievers import BM25Retriever

# Keyword retriever
bm25_retriever = BM25Retriever.from_documents(docs)
bm25_retriever.k = 5

# Vector retriever
vector_retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# Combine with weights
ensemble_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, vector_retriever],
    weights=[0.3, 0.7]
)
```
Hybrid search captures both semantic meaning and exact keyword matches.

### Q102: What is Contextual Compression in retrievers?
**A:** Filters and compresses retrieved documents to only relevant parts:
```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import LLMChainExtractor

compressor = LLMChainExtractor.from_llm(llm)
compression_retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=retriever
)

# Returns only relevant portions of documents
docs = compression_retriever.get_relevant_documents(query)
```
Reduces noise and improves context efficiency.

### Q103: What is Parent Document Retriever?
**A:** Retrieves small chunks but returns parent documents for context:
```python
from langchain.retrievers import ParentDocumentRetriever
from langchain.storage import InMemoryStore

store = InMemoryStore()
retriever = ParentDocumentRetriever(
    vectorstore=vectorstore,
    docstore=store,
    child_splitter=child_splitter,
    parent_splitter=parent_splitter
)

# Small chunks for retrieval, full documents for context
retriever.add_documents(documents)
```
Best of both worlds: precise retrieval with complete context.

### Q104: What is Self-Query Retriever?
**A:** Converts natural language to structured filters:
```python
from langchain.retrievers.self_query.base import SelfQueryRetriever
from langchain.chains.query_constructor.base import AttributeInfo

metadata_field_info = [
    AttributeInfo(
        name="year",
        description="Year of publication",
        type="integer"
    ),
    AttributeInfo(
        name="author",
        description="Author name",
        type="string"
    )
]

retriever = SelfQueryRetriever.from_llm(
    llm=llm,
    vectorstore=vectorstore,
    document_contents="Research papers",
    metadata_field_info=metadata_field_info
)

# Query: "Papers by Smith after 2020"
# Automatically creates filter: author="Smith" AND year>2020
```

### Q105: What is Multi-Query Retriever?
**A:** Generates multiple query variations to improve recall:
```python
from langchain.retrievers.multi_query import MultiQueryRetriever

retriever = MultiQueryRetriever.from_llm(
    retriever=base_retriever,
    llm=llm
)

# Original query: "What are the effects of climate change?"
# Generated queries:
# 1. "How does climate change impact the environment?"
# 2. "What are the consequences of global warming?"
# 3. "Climate change effects on ecosystems"
```
Captures different phrasings of the same intent.

### Q106: What is Time-Weighted Retrieval?
**A:** Scores documents based on recency and relevance:
```python
from langchain.retrievers import TimeWeightedVectorStoreRetriever
import datetime

retriever = TimeWeightedVectorStoreRetriever(
    vectorstore=vectorstore,
    decay_rate=0.01,  # How fast old docs become less relevant
    k=4
)

# Recent documents get higher scores
# score = semantic_similarity * (decay_rate ^ hours_passed)
```
Essential for news, updates, or time-sensitive data.

### Q107: How do you implement Re-ranking in RAG?
**A:** Use a cross-encoder to re-rank retrieved documents:
```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import CrossEncoderReranker
from langchain_community.cross_encoders import HuggingFaceCrossEncoder

model = HuggingFaceCrossEncoder(model_name="cross-encoder/ms-marco-MiniLM-L-6-v2")
compressor = CrossEncoderReranker(model=model, top_n=3)

reranking_retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=retriever
)
```
Re-ranking significantly improves retrieval quality.

### Q108: What is Maximal Marginal Relevance (MMR)?
**A:** Retrieval strategy balancing relevance and diversity:
```python
# Avoid redundant similar documents
retriever = vectorstore.as_retriever(
    search_type="mmr",
    search_kwargs={
        "k": 5,
        "fetch_k": 20,  # Fetch more, then diversify
        "lambda_mult": 0.7  # 0=max diversity, 1=max relevance
    }
)
```
Prevents returning 5 documents that say the same thing.

### Q109: What is Hypothetical Document Embeddings (HyDE)?
**A:** Generate hypothetical answer, embed it, then retrieve:
```python
from langchain.chains import HypotheticalDocumentEmbedder

embeddings = HypotheticalDocumentEmbedder.from_llm(
    llm=llm,
    base_embeddings=base_embeddings,
    prompt_key="web_search"
)

# Query: "How to train a neural network?"
# Step 1: LLM generates hypothetical answer
# Step 2: Embed the hypothetical answer
# Step 3: Search for similar real documents
```
Often outperforms direct query embedding.

### Q110: How do you handle multi-modal RAG?
**A:** Combine text and image retrieval:
```python
from langchain.vectorstores import Chroma
from langchain_experimental.open_clip import OpenCLIPEmbeddings

# Multi-modal embeddings
embeddings = OpenCLIPEmbeddings()

# Store both images and text
vectorstore = Chroma(
    collection_name="multi_modal",
    embedding_function=embeddings
)

# Add images
vectorstore.add_images(uris=image_paths)

# Query with text, retrieve images
results = vectorstore.similarity_search("sunset over mountains")
```

### Q111: What is Agentic RAG?
**A:** RAG with agent-like capabilities for complex queries:
```python
from langchain.agents import create_openai_tools_agent

# Tools for different retrieval strategies
tools = [
    Tool(name="dense_search", func=dense_retriever.invoke),
    Tool(name="keyword_search", func=bm25_retriever.invoke),
    Tool(name="sql_query", func=sql_chain.invoke),
    Tool(name="web_search", func=web_tool.invoke)
]

agent = create_openai_tools_agent(llm, tools, prompt)

# Agent decides: "For recent news, use web_search"
# "For internal docs, use dense_search"
```
Agent chooses optimal retrieval strategy per query.

### Q112: How do you implement Query Routing in RAG?
**A:** Route queries to specialized retrievers:
```python
from langchain.chains import LLMRouterChain

route_prompt = """Given the query, select the best data source:
- 'technical': For programming and technical questions
- 'hr': For HR policies and benefits
- 'sales': For sales data and customer info

Query: {query}
Data source:"""

router = LLMRouterChain.from_llm(llm, route_prompt)

retrievers = {
    "technical": tech_retriever,
    "hr": hr_retriever,
    "sales": sales_retriever
}

def routed_retrieval(query):
    route = router.invoke(query)["destination"]
    return retrievers[route].invoke(query)
```

### Q113: What is RAPTOR (Recursive Abstractive Processing)?
**A:** Hierarchical summarization for better long-context RAG:
```python
# Concept: Build a tree of summaries
# Level 0: Original chunks
# Level 1: Summaries of chunk clusters
# Level 2: Summaries of level 1
# ...

def build_raptor_tree(documents):
    # Cluster documents
    clusters = cluster_documents(documents)

    # Summarize each cluster
    summaries = [summarize(cluster) for cluster in clusters]

    # Recursively build tree
    if len(summaries) > 1:
        return build_raptor_tree(summaries)

    return summaries

# Query traverses tree from top to bottom
```
Enables retrieval across different abstraction levels.

### Q114: How do you evaluate RAG systems?
**A:** Key metrics and tools:
```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall
)

# Evaluate RAG pipeline
result = evaluate(
    dataset,
    metrics=[
        faithfulness,        # Is answer grounded in context?
        answer_relevancy,    # Is answer relevant to question?
        context_precision,   # Is retrieved context precise?
        context_recall       # Did we retrieve all needed info?
    ]
)

# Also consider:
# - Hit rate: % queries with relevant doc in top-k
# - MRR: Mean Reciprocal Rank
# - NDCG: Normalized Discounted Cumulative Gain
```

### Q115: What is CRAG (Corrective RAG)?
**A:** Self-correcting RAG that validates and improves retrieval:
```python
def corrective_rag(query):
    # Step 1: Initial retrieval
    docs = retriever.invoke(query)

    # Step 2: Grade relevance
    grades = [grade_document(doc, query) for doc in docs]

    # Step 3: If poor relevance, try alternatives
    if all(grade == "low" for grade in grades):
        # Rewrite query
        new_query = rewrite_query(query)
        docs = retriever.invoke(new_query)

        # Or use web search as fallback
        if still_poor:
            docs = web_search(query)

    # Step 4: Generate with validated context
    return generate_answer(query, docs)
```
Adds self-reflection to improve reliability.

---

## LangChain Ecosystem & Tools

### Q116: What is LangServe?
**A:** Deploy LangChain runnables as REST APIs:
```python
from fastapi import FastAPI
from langserve import add_routes

app = FastAPI()

# Your chain
chain = prompt | llm | output_parser

# Automatically creates /invoke, /stream, /batch endpoints
add_routes(app, chain, path="/my-chain")

# Run with: uvicorn app:app --reload
```
Instant production-ready API with playground UI.

### Q117: What is LangChain Hub?
**A:** Repository for sharing and discovering prompts:
```python
from langchain import hub

# Pull a prompt from hub
prompt = hub.pull("hwchase17/react")

# Push your own prompt
hub.push("my-org/my-prompt", my_prompt)
```
Version control and collaboration for prompts.

### Q118: What are Runnables in LangChain?
**A:** Base protocol for all chainable components:
```python
from langchain_core.runnables import RunnableLambda, RunnablePassthrough

# Any function can be a Runnable
def add_prefix(text):
    return f"PREFIX: {text}"

runnable = RunnableLambda(add_prefix)

# Passthrough for parallel processing
chain = RunnablePassthrough.assign(
    upper=lambda x: x["text"].upper(),
    lower=lambda x: x["text"].lower()
)
```
Runnables provide: invoke, stream, batch, async variants.

### Q119: How do you use RunnableParallel?
**A:** Execute multiple runnables concurrently:
```python
from langchain_core.runnables import RunnableParallel

parallel = RunnableParallel(
    summary=summarize_chain,
    translation=translate_chain,
    sentiment=sentiment_chain
)

# All three run simultaneously
result = parallel.invoke({"text": "Hello world"})
# result = {"summary": ..., "translation": ..., "sentiment": ...}
```
Reduces latency for independent operations.

### Q120: What is RunnableBranch for conditional logic?
**A:** Route based on conditions:
```python
from langchain_core.runnables import RunnableBranch

branch = RunnableBranch(
    (lambda x: "code" in x["query"], code_chain),
    (lambda x: "math" in x["query"], math_chain),
    default_chain  # Fallback
)

# Routes to appropriate chain based on query content
result = branch.invoke({"query": "Write code for sorting"})
```

### Q121: How do you implement retry logic in LCEL?
**A:** Use with_retry for resilience:
```python
chain = (prompt | llm | parser).with_retry(
    stop_after_attempt=3,
    wait_exponential_jitter=True
)

# Also available:
chain_with_fallback = chain.with_fallbacks([
    backup_chain,
    simple_chain
])
```

### Q122: What is LangChain's Structured Output?
**A:** Force LLM to output specific schemas:
```python
from langchain_core.pydantic_v1 import BaseModel, Field

class Person(BaseModel):
    name: str = Field(description="Person's name")
    age: int = Field(description="Person's age")

structured_llm = llm.with_structured_output(Person)

result = structured_llm.invoke("John is 25 years old")
# result = Person(name="John", age=25)
```
Essential for reliable data extraction.

### Q123: What are Output Parsers?
**A:** Parse LLM output into structured formats:
```python
from langchain.output_parsers import (
    PydanticOutputParser,
    CommaSeparatedListOutputParser,
    JsonOutputParser
)

# List parser
list_parser = CommaSeparatedListOutputParser()
result = list_parser.parse("apple, banana, cherry")
# result = ["apple", "banana", "cherry"]

# JSON parser with schema
json_parser = JsonOutputParser(pydantic_object=MySchema)
```
Parsers also provide format instructions for prompts.

### Q124: How do you use Few-Shot Prompting in LangChain?
**A:**
```python
from langchain.prompts import FewShotPromptTemplate

examples = [
    {"input": "happy", "output": "sad"},
    {"input": "tall", "output": "short"}
]

example_prompt = PromptTemplate(
    input_variables=["input", "output"],
    template="Input: {input}\nOutput: {output}"
)

few_shot_prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    prefix="Give the antonym of every input",
    suffix="Input: {adjective}\nOutput:",
    input_variables=["adjective"]
)
```

### Q125: What is Example Selector?
**A:** Dynamically select relevant examples:
```python
from langchain.prompts.example_selector import SemanticSimilarityExampleSelector

example_selector = SemanticSimilarityExampleSelector.from_examples(
    examples,
    embeddings,
    vectorstore_cls=FAISS,
    k=2  # Select top 2 similar examples
)

# Automatically selects most relevant examples for each query
dynamic_prompt = FewShotPromptTemplate(
    example_selector=example_selector,
    example_prompt=example_prompt,
    ...
)
```

### Q126: What is LangChain's Chat History management?
**A:**
```python
from langchain_community.chat_message_histories import (
    ChatMessageHistory,
    RedisChatMessageHistory,
    PostgresChatMessageHistory
)

# In-memory
history = ChatMessageHistory()
history.add_user_message("Hi")
history.add_ai_message("Hello!")

# Redis for production
history = RedisChatMessageHistory(
    session_id="user123",
    url="redis://localhost:6379"
)

# Use with RunnableWithMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

chain_with_history = RunnableWithMessageHistory(
    chain,
    get_session_history=lambda session_id: get_history(session_id)
)
```

### Q127: How do you implement Tool Calling?
**A:** Modern approach using function calling:
```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """Get weather for a city."""
    return f"Weather in {city}: Sunny, 72°F"

@tool
def search_web(query: str) -> str:
    """Search the web for information."""
    return f"Results for: {query}"

# Bind tools to LLM
llm_with_tools = llm.bind_tools([get_weather, search_web])

# LLM decides when to call tools
result = llm_with_tools.invoke("What's the weather in Paris?")
```

### Q128: What is the @chain decorator?
**A:** Convert functions to LCEL chains:
```python
from langchain_core.runnables import chain

@chain
def my_chain(input_dict):
    # Complex logic here
    processed = preprocess(input_dict["text"])
    result = llm.invoke(processed)
    return postprocess(result)

# Now it's a proper Runnable
result = my_chain.invoke({"text": "hello"})
await my_chain.ainvoke({"text": "hello"})  # Async
my_chain.stream({"text": "hello"})  # Streaming
```

### Q129: What are ConfigurableFields?
**A:** Make chain parameters adjustable at runtime:
```python
from langchain_core.runnables import ConfigurableField

configurable_llm = llm.configurable_fields(
    temperature=ConfigurableField(
        id="llm_temperature",
        name="LLM Temperature",
        description="Controls randomness"
    )
)

# Default temperature
result = configurable_llm.invoke("Hi")

# Override at runtime
result = configurable_llm.with_config(
    configurable={"llm_temperature": 0.9}
).invoke("Hi")
```

### Q130: How do you use LangChain with async/await?
**A:** All runnables support async:
```python
import asyncio

async def main():
    # Async invoke
    result = await chain.ainvoke({"query": "Hello"})

    # Async batch
    results = await chain.abatch([
        {"query": "Q1"},
        {"query": "Q2"},
        {"query": "Q3"}
    ])

    # Async stream
    async for chunk in chain.astream({"query": "Hello"}):
        print(chunk, end="", flush=True)

asyncio.run(main())
```
Use async for high-throughput applications.

---

## Real-World Patterns & Architecture

### Q131: How do you build a Conversational RAG system?
**A:**
```python
from langchain.chains import create_history_aware_retriever
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain.chains import create_retrieval_chain

# Contextualize question based on chat history
contextualize_prompt = ChatPromptTemplate.from_messages([
    ("system", "Given chat history and question, reformulate the question"),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}")
])

history_aware_retriever = create_history_aware_retriever(
    llm, retriever, contextualize_prompt
)

# QA chain
qa_prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer based on context: {context}"),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}")
])

qa_chain = create_stuff_documents_chain(llm, qa_prompt)
rag_chain = create_retrieval_chain(history_aware_retriever, qa_chain)
```

### Q132: How do you implement a Research Assistant?
**A:**
```python
research_agent = create_openai_tools_agent(
    llm=llm,
    tools=[
        TavilySearchResults(),       # Web search
        WikipediaQueryRun(),          # Wikipedia
        ArxivQueryRun(),              # Academic papers
        PubmedQueryRun(),             # Medical research
        create_retriever_tool(local_retriever, "local_docs", "...")
    ],
    prompt=research_prompt
)

# Agent iteratively searches, synthesizes, validates
executor = AgentExecutor(agent=research_agent, tools=tools, verbose=True)
result = executor.invoke({
    "input": "What are the latest treatments for Type 2 diabetes?"
})
```

### Q133: How do you build a Code Assistant?
**A:**
```python
from langchain_community.tools import ShellTool
from langchain_community.utilities import PythonREPL

python_repl = PythonREPL()
shell = ShellTool()

tools = [
    Tool(
        name="python_repl",
        func=python_repl.run,
        description="Execute Python code. Input should be valid Python."
    ),
    Tool(
        name="terminal",
        func=shell.run,
        description="Run shell commands"
    ),
    create_retriever_tool(
        code_retriever,
        "codebase_search",
        "Search the codebase for relevant code"
    )
]

code_agent = create_openai_tools_agent(llm, tools, code_prompt)
```

### Q134: How do you implement Document QA with Citations?
**A:**
```python
from langchain_core.pydantic_v1 import BaseModel, Field
from typing import List

class Citation(BaseModel):
    source: str
    page: int
    quote: str

class AnswerWithCitations(BaseModel):
    answer: str
    citations: List[Citation]

def qa_with_citations(question, docs):
    formatted_docs = "\n\n".join([
        f"[Source: {d.metadata['source']}, Page: {d.metadata['page']}]\n{d.page_content}"
        for d in docs
    ])

    structured_llm = llm.with_structured_output(AnswerWithCitations)

    return structured_llm.invoke(
        f"Answer with citations:\n\n{formatted_docs}\n\nQuestion: {question}"
    )
```

### Q135: How do you build a Multi-Agent System?
**A:**
```python
from langgraph.graph import StateGraph, END

# Define agents
researcher = create_agent(llm, research_tools, "Research Agent")
writer = create_agent(llm, writing_tools, "Writer Agent")
reviewer = create_agent(llm, review_tools, "Reviewer Agent")

# Define workflow
workflow = StateGraph(AgentState)
workflow.add_node("research", researcher)
workflow.add_node("write", writer)
workflow.add_node("review", reviewer)

# Routing
workflow.add_edge("research", "write")
workflow.add_conditional_edges(
    "review",
    should_revise,
    {"revise": "write", "approve": END}
)

workflow.set_entry_point("research")
app = workflow.compile()
```

### Q136: How do you implement a SQL Agent?
**A:**
```python
from langchain_community.agent_toolkits import create_sql_agent
from langchain_community.utilities import SQLDatabase

db = SQLDatabase.from_uri("postgresql://user:pass@localhost/db")

agent_executor = create_sql_agent(
    llm=llm,
    db=db,
    agent_type="openai-tools",
    verbose=True
)

# Agent: understands schema → writes query → executes → explains
result = agent_executor.invoke({
    "input": "What are the top 5 customers by total order value?"
})
```

### Q137: How do you build a Summarization Pipeline?
**A:**
```python
from langchain.chains.summarize import load_summarize_chain

# For short documents: stuff all in context
stuff_chain = load_summarize_chain(llm, chain_type="stuff")

# For long documents: map-reduce
map_reduce_chain = load_summarize_chain(
    llm,
    chain_type="map_reduce",
    map_prompt=map_prompt,
    combine_prompt=combine_prompt
)

# For very long: refine iteratively
refine_chain = load_summarize_chain(
    llm,
    chain_type="refine",
    question_prompt=question_prompt,
    refine_prompt=refine_prompt
)
```

### Q138: How do you implement Semantic Caching?
**A:**
```python
from langchain.cache import RedisSemanticCache
from langchain.globals import set_llm_cache

set_llm_cache(RedisSemanticCache(
    redis_url="redis://localhost:6379",
    embedding=embeddings,
    score_threshold=0.95  # Similarity threshold
))

# Similar queries hit cache
llm.invoke("What is the capital of France?")  # Cache miss
llm.invoke("Capital of France?")  # Cache hit (similar)
llm.invoke("France's capital city?")  # Cache hit (similar)
```

### Q139: How do you handle Long Context with Map-Reduce?
**A:**
```python
from langchain.chains import MapReduceDocumentsChain, ReduceDocumentsChain
from langchain.chains.combine_documents.stuff import StuffDocumentsChain

# Map: Process each document
map_chain = LLMChain(llm=llm, prompt=map_prompt)

# Reduce: Combine results
reduce_chain = LLMChain(llm=llm, prompt=reduce_prompt)

combine_documents_chain = StuffDocumentsChain(
    llm_chain=reduce_chain,
    document_variable_name="docs"
)

reduce_documents_chain = ReduceDocumentsChain(
    combine_documents_chain=combine_documents_chain,
    collapse_documents_chain=combine_documents_chain,
    token_max=4000
)

map_reduce_chain = MapReduceDocumentsChain(
    llm_chain=map_chain,
    reduce_documents_chain=reduce_documents_chain
)
```

### Q140: How do you implement Guardrails?
**A:**
```python
from langchain_core.runnables import RunnableLambda

def input_guardrail(input_dict):
    text = input_dict.get("query", "")

    # Check for PII
    if contains_pii(text):
        raise ValueError("PII detected in input")

    # Check for prompt injection
    if detect_injection(text):
        raise ValueError("Potential prompt injection")

    return input_dict

def output_guardrail(response):
    # Check for harmful content
    if is_harmful(response):
        return "I cannot provide that information."

    # Remove any leaked PII
    return redact_pii(response)

safe_chain = (
    RunnableLambda(input_guardrail)
    | main_chain
    | RunnableLambda(output_guardrail)
)
```

### Q141: How do you implement A/B Testing for Prompts?
**A:**
```python
import random
from langchain_core.runnables import ConfigurableField

prompt_a = ChatPromptTemplate.from_template("Concise: {query}")
prompt_b = ChatPromptTemplate.from_template("Detailed: {query}")

configurable_prompt = prompt_a.configurable_alternatives(
    ConfigurableField(id="prompt_version"),
    default_key="version_a",
    version_b=prompt_b
)

def ab_test_chain(query, user_id):
    # Deterministic assignment based on user_id
    version = "version_a" if hash(user_id) % 2 == 0 else "version_b"

    result = chain.with_config(
        configurable={"prompt_version": version}
    ).invoke({"query": query})

    # Log for analysis
    log_experiment(user_id, version, result)

    return result
```

### Q142: How do you build an Extraction Pipeline?
**A:**
```python
from langchain_core.pydantic_v1 import BaseModel
from typing import List, Optional

class Company(BaseModel):
    name: str
    industry: str
    founded: Optional[int]
    ceo: Optional[str]

class ExtractionResult(BaseModel):
    companies: List[Company]

extraction_prompt = ChatPromptTemplate.from_messages([
    ("system", "Extract company information from the text."),
    ("human", "{text}")
])

extraction_chain = extraction_prompt | llm.with_structured_output(ExtractionResult)

result = extraction_chain.invoke({
    "text": "Apple Inc., founded in 1976, is led by CEO Tim Cook..."
})
# result.companies = [Company(name="Apple Inc.", founded=1976, ceo="Tim Cook", ...)]
```

### Q143: How do you implement Query Understanding?
**A:**
```python
class QueryAnalysis(BaseModel):
    intent: str = Field(description="User's intent: question, command, chat")
    entities: List[str] = Field(description="Key entities mentioned")
    time_sensitivity: str = Field(description="high, medium, low")
    complexity: str = Field(description="simple, moderate, complex")

query_analyzer = llm.with_structured_output(QueryAnalysis)

def route_query(query):
    analysis = query_analyzer.invoke(query)

    if analysis.complexity == "simple":
        return simple_chain.invoke(query)
    elif analysis.time_sensitivity == "high":
        return realtime_chain.invoke(query)
    else:
        return full_rag_chain.invoke(query)
```

### Q144: How do you build a Feedback Loop?
**A:**
```python
from langsmith import Client

client = Client()

def collect_feedback(run_id, score, comment=None):
    client.create_feedback(
        run_id=run_id,
        key="user-rating",
        score=score,
        comment=comment
    )

# In your chain
def chain_with_feedback(query):
    with tracing_v2_enabled() as cb:
        result = chain.invoke({"query": query})
        run_id = cb.latest_run.id

    return {
        "result": result,
        "run_id": run_id,
        "feedback_url": f"/feedback/{run_id}"
    }

# Use feedback for fine-tuning and prompt optimization
```

### Q145: How do you implement Progressive Disclosure?
**A:**
```python
def progressive_response(query):
    # Level 1: Quick answer
    quick_answer = quick_chain.invoke(query)
    yield {"level": 1, "content": quick_answer}

    # Level 2: Detailed explanation
    detailed = detailed_chain.invoke({
        "query": query,
        "quick_answer": quick_answer
    })
    yield {"level": 2, "content": detailed}

    # Level 3: Examples and code
    examples = examples_chain.invoke({
        "query": query,
        "context": detailed
    })
    yield {"level": 3, "content": examples}

# Frontend shows levels progressively
for level in progressive_response("Explain transformers"):
    update_ui(level)
```

### Q146: How do you handle Multimodal Inputs?
**A:**
```python
from langchain_core.messages import HumanMessage

def process_multimodal(text, image_path):
    # Encode image
    with open(image_path, "rb") as f:
        image_data = base64.b64encode(f.read()).decode()

    message = HumanMessage(
        content=[
            {"type": "text", "text": text},
            {
                "type": "image_url",
                "image_url": {
                    "url": f"data:image/jpeg;base64,{image_data}"
                }
            }
        ]
    )

    return llm.invoke([message])

# Use case: "What's in this image?"
result = process_multimodal("Describe this chart", "sales_chart.png")
```

### Q147: How do you implement Conversation Branching?
**A:**
```python
class ConversationState(TypedDict):
    messages: List[BaseMessage]
    branches: Dict[str, List[BaseMessage]]
    current_branch: str

def create_branch(state, branch_name):
    state["branches"][branch_name] = state["messages"].copy()
    state["current_branch"] = branch_name
    return state

def switch_branch(state, branch_name):
    state["messages"] = state["branches"][branch_name].copy()
    state["current_branch"] = branch_name
    return state

# User can explore different conversation paths
# "What if I asked about X instead?"
```

### Q148: How do you implement Knowledge Graph Integration?
**A:**
```python
from langchain_community.graphs import Neo4jGraph
from langchain.chains import GraphCypherQAChain

graph = Neo4jGraph(
    url="bolt://localhost:7687",
    username="neo4j",
    password="password"
)

chain = GraphCypherQAChain.from_llm(
    llm=llm,
    graph=graph,
    verbose=True
)

# Natural language to Cypher
result = chain.invoke({
    "query": "Who are the colleagues of John who work in Engineering?"
})
# Generated Cypher: MATCH (p:Person {name: 'John'})-[:WORKS_WITH]->(c:Person)
#                   WHERE c.department = 'Engineering' RETURN c.name
```

### Q149: How do you implement Streaming with Intermediate Steps?
**A:**
```python
async def stream_with_steps(query):
    async for event in agent_executor.astream_events(
        {"input": query},
        version="v1"
    ):
        kind = event["event"]

        if kind == "on_chat_model_stream":
            # Token by token
            yield {"type": "token", "content": event["data"]["chunk"].content}

        elif kind == "on_tool_start":
            yield {"type": "tool_start", "name": event["name"]}

        elif kind == "on_tool_end":
            yield {"type": "tool_result", "output": event["data"]["output"]}

        elif kind == "on_chain_end":
            yield {"type": "complete"}

# Frontend shows: "Searching..." → results → "Calculating..." → answer
```

### Q150: What are the key architecture patterns for production LangChain?
**A:**

**1. Layered Architecture**
```
┌─────────────────┐
│   API Layer     │  FastAPI/LangServe
├─────────────────┤
│  Chain Layer    │  LCEL chains, agents
├─────────────────┤
│  Service Layer  │  Retrievers, tools, memory
├─────────────────┤
│   Data Layer    │  Vector stores, databases
└─────────────────┘
```

**2. Event-Driven Processing**
- Use message queues for long tasks
- Webhook callbacks for completion
- Async workers for heavy processing

**3. Microservices Split**
- Separate embedding service
- Dedicated retrieval service
- LLM gateway service

**4. Caching Strategy**
```
Request → L1 (In-memory) → L2 (Redis) → L3 (Semantic) → LLM
```

**5. Observability Stack**
- LangSmith for tracing
- Prometheus for metrics
- Grafana for dashboards
- PagerDuty for alerts

**6. Security Layers**
- API gateway authentication
- Input sanitization
- Output filtering
- Audit logging

**7. Deployment Pattern**
```yaml
# Kubernetes deployment
- Horizontal pod autoscaling
- Resource limits per model
- Separate GPU nodes for embeddings
- Redis cluster for state
```

**Key Insight**: Treat LangChain apps as distributed systems - apply the same patterns (retry, circuit breaker, bulkhead, observability) that work for microservices!

---

## Quick Reference

### Chain Types

| Type | Use Case | When to Use |
|------|----------|-------------|
| **LLMChain** | Single LLM call | Simple tasks |
| **SequentialChain** | Multi-step pipeline | Steps depend on each other |
| **RouterChain** | Conditional routing | Different prompts for different inputs |
| **MapReduceChain** | Parallel processing | Large document sets |
| **RetrievalQA** | RAG | Question answering over docs |

### Agent Types

| Type | Use Case | Pros | Cons |
|------|----------|------|------|
| **Zero-shot ReAct** | General purpose | Flexible | Can be unreliable |
| **OpenAI Functions** | Structured tasks | Reliable | OpenAI only |
| **Conversational** | Chatbots | Memory included | More complex |
| **Plan-and-Execute** | Complex tasks | Organized | Slower |

### Memory Types

- **Buffer**: Store all messages (simple, grows unbounded)
- **Window**: Keep last N messages (fixed size)
- **Summary**: Summarize old messages (compact, lossy)
- **Vector**: Semantic memory (relevant retrieval)

---

*LangChain is the leading framework for building production LLM applications. Master it to accelerate your AI development!*







