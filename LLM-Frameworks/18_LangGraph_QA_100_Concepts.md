# LangGraph QA - 100 Important Concepts with Code Examples

## Table of Contents
1. [Core Concepts (1-20)](#core-concepts)
2. [Graph Building (21-40)](#graph-building)
3. [State Management (41-50)](#state-management)
4. [Nodes and Edges (51-60)](#nodes-and-edges)
5. [Control Flow (61-70)](#control-flow)
6. [Memory & Persistence (71-80)](#memory--persistence)
7. [Advanced Patterns (81-90)](#advanced-patterns)
8. [Integration & Production (91-100)](#integration--production)

---

## Core Concepts

### 1. Q: What is LangGraph?
**A:** LangGraph is a library for building stateful, multi-actor applications with LLMs using graph-based workflows.

```python
from langgraph.graph import StateGraph
from typing import TypedDict

class State(TypedDict):
    messages: list

# Basic graph creation
graph = StateGraph(State)
```

### 2. Q: What is a State in LangGraph?
**A:** State is a shared data structure that flows through the graph and gets updated by nodes.

```python
from typing import TypedDict, Annotated
from langgraph.graph import add_messages

class AgentState(TypedDict):
    messages: Annotated[list, add_messages]
    count: int
```

### 3. Q: How do you create a basic node?
**A:** A node is a Python function that takes state and returns updated state.

```python
def my_node(state: State):
    return {"messages": state["messages"] + ["new message"]}
```

### 4. Q: What is a Graph in LangGraph?
**A:** A graph is a directed flow of nodes connected by edges that process state.

```python
from langgraph.graph import StateGraph, END

workflow = StateGraph(State)
workflow.add_node("process", my_node)
workflow.add_edge("process", END)
workflow.set_entry_point("process")
```

### 5. Q: How do you compile a graph?
**A:** Use the `.compile()` method to create an executable graph.

```python
app = workflow.compile()
result = app.invoke({"messages": []})
```

### 6. Q: What is an entry point?
**A:** The entry point is the first node executed when the graph runs.

```python
workflow.set_entry_point("start_node")
```

### 7. Q: What is the END node?
**A:** END is a special node that terminates graph execution.

```python
from langgraph.graph import END

workflow.add_edge("final_node", END)
```

### 8. Q: How do you add a node to a graph?
**A:** Use the `add_node()` method with a name and function.

```python
def processor(state):
    return {"count": state["count"] + 1}

workflow.add_node("counter", processor)
```

### 9. Q: What are edges in LangGraph?
**A:** Edges define the flow between nodes, determining which node executes next.

```python
workflow.add_edge("node_a", "node_b")  # node_a -> node_b
```

### 10. Q: How do you invoke a compiled graph?
**A:** Use the `.invoke()` method with initial state.

```python
app = workflow.compile()
output = app.invoke({"messages": [], "count": 0})
```

### 11. Q: What is StateGraph?
**A:** StateGraph is the main class for creating stateful graphs.

```python
from langgraph.graph import StateGraph

graph = StateGraph(State)
```

### 12. Q: How do you stream graph execution?
**A:** Use the `.stream()` method to get incremental outputs.

```python
for chunk in app.stream({"messages": ["hello"]}):
    print(chunk)
```

### 13. Q: What is add_messages?
**A:** A reducer function that intelligently merges message lists.

```python
from langgraph.graph import add_messages
from typing import Annotated

class State(TypedDict):
    messages: Annotated[list, add_messages]
```

### 14. Q: How do you handle errors in nodes?
**A:** Use try-except blocks within node functions.

```python
def safe_node(state):
    try:
        result = risky_operation()
        return {"result": result}
    except Exception as e:
        return {"error": str(e)}
```

### 15. Q: What is a conditional edge?
**A:** An edge that determines the next node based on state conditions.

```python
def route(state):
    if state["count"] > 10:
        return "high"
    return "low"

workflow.add_conditional_edges("check", route)
```

### 16. Q: How do you create a simple chain?
**A:** Connect nodes sequentially with edges.

```python
workflow.add_node("step1", func1)
workflow.add_node("step2", func2)
workflow.add_edge("step1", "step2")
workflow.add_edge("step2", END)
```

### 17. Q: What is the invoke vs stream difference?
**A:** `invoke` returns final result; `stream` yields intermediate results.

```python
# Invoke - get final result
result = app.invoke(input_state)

# Stream - get intermediate updates
for update in app.stream(input_state):
    print(update)
```

### 18. Q: How do you pass configuration to a graph?
**A:** Use the `config` parameter in invoke/stream.

```python
config = {"configurable": {"thread_id": "1"}}
result = app.invoke(state, config=config)
```

### 19. Q: What are TypedDict states?
**A:** Python TypedDicts that define the structure of state.

```python
from typing import TypedDict

class MyState(TypedDict):
    name: str
    age: int
    active: bool
```

### 20. Q: How do you access graph state history?
**A:** Use checkpointers to save and retrieve state history.

```python
from langgraph.checkpoint.memory import MemorySaver

memory = MemorySaver()
app = workflow.compile(checkpointer=memory)
```

---

## Graph Building

### 21. Q: How do you create a multi-node graph?
**A:** Add multiple nodes and connect them with edges.

```python
workflow.add_node("input", input_processor)
workflow.add_node("process", data_processor)
workflow.add_node("output", output_formatter)
workflow.add_edge("input", "process")
workflow.add_edge("process", "output")
workflow.add_edge("output", END)
```

### 22. Q: How do you create parallel execution?
**A:** Add multiple edges from one node to multiple nodes.

```python
workflow.add_node("split", splitter)
workflow.add_node("branch_a", process_a)
workflow.add_node("branch_b", process_b)
workflow.add_edge("split", "branch_a")
workflow.add_edge("split", "branch_b")
```

### 23. Q: How do you merge parallel branches?
**A:** Create a node that receives from multiple nodes.

```python
def merger(state):
    return {"merged": True}

workflow.add_node("merge", merger)
workflow.add_edge("branch_a", "merge")
workflow.add_edge("branch_b", "merge")
```

### 24. Q: How do you create a loop in a graph?
**A:** Add an edge from a later node back to an earlier node.

```python
def should_continue(state):
    if state["count"] < 5:
        return "loop"
    return "end"

workflow.add_conditional_edges(
    "process",
    should_continue,
    {"loop": "process", "end": END}
)
```

### 25. Q: How do you add metadata to nodes?
**A:** Store metadata in the node function or state.

```python
def node_with_metadata(state):
    return {
        "result": "processed",
        "metadata": {"timestamp": "2024-01-01", "version": "1.0"}
    }
```

### 26. Q: How do you visualize a graph?
**A:** Use the `.get_graph()` method and mermaid/ascii visualization.

```python
graph = app.get_graph()
print(graph.draw_ascii())

# Or generate mermaid
print(graph.draw_mermaid())
```

### 27. Q: How do you create a subgraph?
**A:** Create a separate graph and use it as a node.

```python
def create_subgraph():
    sub = StateGraph(State)
    sub.add_node("sub_node", func)
    sub.set_entry_point("sub_node")
    return sub.compile()

subgraph = create_subgraph()
workflow.add_node("subprocess", subgraph)
```

### 28. Q: How do you add dynamic edges?
**A:** Use conditional edges with runtime logic.

```python
def dynamic_router(state):
    return state.get("next_node", "default")

workflow.add_conditional_edges(
    "router",
    dynamic_router,
    {"option_a": "node_a", "option_b": "node_b"}
)
```

### 29. Q: How do you handle multiple entry points?
**A:** Set entry point based on initial state or use routing.

```python
def entry_router(state):
    if state.get("mode") == "fast":
        return "fast_path"
    return "normal_path"

workflow.add_conditional_edges(START, entry_router)
```

### 30. Q: How do you create a fan-out pattern?
**A:** One node broadcasts to multiple downstream nodes.

```python
workflow.add_node("broadcast", broadcaster)
workflow.add_node("receiver1", receiver_1)
workflow.add_node("receiver2", receiver_2)
workflow.add_edge("broadcast", "receiver1")
workflow.add_edge("broadcast", "receiver2")
```

### 31. Q: How do you implement error handling nodes?
**A:** Create dedicated error handling nodes.

```python
def error_handler(state):
    error = state.get("error")
    return {"error_logged": True, "error": None}

workflow.add_node("error_handler", error_handler)
workflow.add_conditional_edges(
    "risky_node",
    lambda s: "error" if s.get("error") else "success",
    {"error": "error_handler", "success": "next_node"}
)
```

### 32. Q: How do you add retry logic?
**A:** Use conditional edges to loop back on failure.

```python
def retry_logic(state):
    if state.get("error") and state.get("retries", 0) < 3:
        return "retry"
    elif state.get("error"):
        return "failed"
    return "success"

workflow.add_conditional_edges(
    "task",
    retry_logic,
    {"retry": "task", "success": END, "failed": "error_handler"}
)
```

### 33. Q: How do you create a decision tree?
**A:** Use nested conditional edges.

```python
def level1_decision(state):
    return "path_a" if state["value"] > 50 else "path_b"

def level2_decision(state):
    return "option_1" if state["flag"] else "option_2"

workflow.add_conditional_edges("root", level1_decision)
workflow.add_conditional_edges("path_a", level2_decision)
```

### 34. Q: How do you implement timeout logic?
**A:** Track time in state and use conditional routing.

```python
import time

def timed_node(state):
    start = state.get("start_time", time.time())
    if time.time() - start > 10:
        return {"timeout": True}
    return {"result": "processed", "start_time": start}
```

### 35. Q: How do you create priority-based routing?
**A:** Use conditional edges with priority checks.

```python
def priority_router(state):
    priority = state.get("priority", 0)
    if priority > 80:
        return "urgent"
    elif priority > 50:
        return "normal"
    return "low"

workflow.add_conditional_edges(
    "triage",
    priority_router,
    {"urgent": "fast_track", "normal": "standard", "low": "queue"}
)
```

### 36. Q: How do you build a state machine?
**A:** Use nodes as states and conditional edges as transitions.

```python
def idle(state): return {"status": "idle"}
def processing(state): return {"status": "processing"}
def complete(state): return {"status": "complete"}

workflow.add_node("idle", idle)
workflow.add_node("processing", processing)
workflow.add_node("complete", complete)

def state_transition(state):
    return state["status"]

workflow.add_conditional_edges("idle", state_transition)
```

### 37. Q: How do you create a feedback loop?
**A:** Connect output back to input with conditions.

```python
def feedback_check(state):
    if state.get("quality_score", 0) < 0.8:
        return "improve"
    return "done"

workflow.add_conditional_edges(
    "evaluate",
    feedback_check,
    {"improve": "generate", "done": END}
)
```

### 38. Q: How do you implement A/B testing in graphs?
**A:** Route randomly or based on criteria.

```python
import random

def ab_router(state):
    return "variant_a" if random.random() < 0.5 else "variant_b"

workflow.add_conditional_edges("experiment", ab_router)
```

### 39. Q: How do you create checkpoint nodes?
**A:** Use nodes that save state snapshots.

```python
def checkpoint(state):
    state["checkpoints"] = state.get("checkpoints", [])
    state["checkpoints"].append(state.copy())
    return state
```

### 40. Q: How do you build a pipeline graph?
**A:** Chain nodes in sequence with transformations.

```python
workflow.add_node("extract", extract_data)
workflow.add_node("transform", transform_data)
workflow.add_node("load", load_data)
workflow.set_entry_point("extract")
workflow.add_edge("extract", "transform")
workflow.add_edge("transform", "load")
workflow.add_edge("load", END)
```

---

## State Management

### 41. Q: How do you update state partially?
**A:** Return only the fields you want to update.

```python
def partial_update(state):
    return {"count": state["count"] + 1}  # Only updates count
```

### 42. Q: How do you use state reducers?
**A:** Annotate state fields with reducer functions.

```python
from operator import add
from typing import Annotated

class State(TypedDict):
    total: Annotated[int, add]  # Values will be added
```

### 43. Q: How do you reset state?
**A:** Return a new state dictionary with default values.

```python
def reset_node(state):
    return {"messages": [], "count": 0, "reset": True}
```

### 44. Q: How do you validate state?
**A:** Check state values in nodes and raise errors.

```python
def validate_state(state):
    if "required_field" not in state:
        raise ValueError("Missing required field")
    return state
```

### 45. Q: How do you use nested state?
**A:** Define nested TypedDicts.

```python
class Config(TypedDict):
    timeout: int
    retries: int

class State(TypedDict):
    config: Config
    data: str
```

### 46. Q: How do you merge lists in state?
**A:** Use add_messages or custom reducers.

```python
def merge_lists(a, b):
    return a + b

class State(TypedDict):
    items: Annotated[list, merge_lists]
```

### 47. Q: How do you track state history?
**A:** Maintain a history list in state.

```python
def track_history(state):
    history = state.get("history", [])
    history.append(state.copy())
    return {"history": history}
```

### 48. Q: How do you use state for caching?
**A:** Store computed values in state.

```python
def cached_compute(state):
    if "cached_result" in state:
        return state
    result = expensive_operation()
    return {"cached_result": result}
```

### 49. Q: How do you handle large state?
**A:** Store references or use external storage.

```python
def handle_large_data(state):
    data_id = save_to_external_storage(state["large_data"])
    return {"data_ref": data_id, "large_data": None}
```

### 50. Q: How do you use state for configuration?
**A:** Pass config through state.

```python
class State(TypedDict):
    config: dict
    data: str

def configured_node(state):
    max_items = state["config"].get("max_items", 10)
    return {"data": process(max_items)}
```

---

## Nodes and Edges

### 51. Q: How do you create async nodes?
**A:** Define node functions as async.

```python
async def async_node(state):
    result = await async_operation()
    return {"result": result}
```

### 52. Q: How do you pass data between nodes?
**A:** Return updated state from one node, accessed in next.

```python
def node1(state):
    return {"intermediate": "data"}

def node2(state):
    data = state["intermediate"]
    return {"final": process(data)}
```

### 53. Q: How do you create conditional nodes?
**A:** Use if-else logic within node functions.

```python
def conditional_node(state):
    if state["condition"]:
        return {"result": "branch_a"}
    return {"result": "branch_b"}
```

### 54. Q: How do you add edge weights?
**A:** Use metadata or state to track priorities.

```python
def weighted_router(state):
    weights = {"high": 10, "medium": 5, "low": 1}
    priority = max(weights, key=weights.get)
    return priority
```

### 55. Q: How do you create self-loops?
**A:** Add a conditional edge from a node to itself.

```python
def should_loop(state):
    if state["iterations"] < 5:
        return "self"
    return "next"

workflow.add_conditional_edges(
    "loop_node",
    should_loop,
    {"self": "loop_node", "next": "next_node"}
)
```

### 56. Q: How do you implement node dependencies?
**A:** Use edges to enforce execution order.

```python
workflow.add_node("dependency", dep_node)
workflow.add_node("dependent", main_node)
workflow.add_edge("dependency", "dependent")
```

### 57. Q: How do you skip nodes conditionally?
**A:** Use conditional edges to bypass nodes.

```python
def should_skip(state):
    if state.get("skip_processing"):
        return "skip"
    return "process"

workflow.add_conditional_edges(
    "check",
    should_skip,
    {"skip": "output", "process": "processor"}
)
```

### 58. Q: How do you create map-reduce patterns?
**A:** Split work across nodes, then merge results.

```python
def map_node(state):
    items = state["items"]
    return {"mapped": [process(item) for item in items]}

def reduce_node(state):
    return {"result": sum(state["mapped"])}
```

### 59. Q: How do you add node timeouts?
**A:** Wrap nodes with timeout logic.

```python
import asyncio

async def node_with_timeout(state):
    try:
        result = await asyncio.wait_for(
            long_running_task(),
            timeout=10
        )
        return {"result": result}
    except asyncio.TimeoutError:
        return {"error": "timeout"}
```

### 60. Q: How do you create dynamic nodes?
**A:** Generate nodes at runtime based on state.

```python
def create_dynamic_node(name):
    def node(state):
        return {f"{name}_result": f"Processed by {name}"}
    return node

for i in range(3):
    workflow.add_node(f"dynamic_{i}", create_dynamic_node(f"node_{i}"))
```

---

## Control Flow

### 61. Q: How do you implement if-else logic?
**A:** Use conditional edges with two branches.

```python
def if_else(state):
    return "true_branch" if state["condition"] else "false_branch"

workflow.add_conditional_edges(
    "decision",
    if_else,
    {"true_branch": "node_a", "false_branch": "node_b"}
)
```

### 62. Q: How do you create switch-case logic?
**A:** Use conditional edges with multiple options.

```python
def switch(state):
    return state["case"]

workflow.add_conditional_edges(
    "switch",
    switch,
    {
        "case1": "handler1",
        "case2": "handler2",
        "case3": "handler3",
        "default": "default_handler"
    }
)
```

### 63. Q: How do you implement while loops?
**A:** Use conditional edge that loops back.

```python
def while_condition(state):
    if state["condition"]:
        return "loop"
    return "exit"

workflow.add_conditional_edges(
    "loop_body",
    while_condition,
    {"loop": "loop_body", "exit": END}
)
```

### 64. Q: How do you create for-each loops?
**A:** Iterate in a node and track progress in state.

```python
def for_each(state):
    items = state.get("items", [])
    index = state.get("index", 0)

    if index < len(items):
        result = process(items[index])
        return {"index": index + 1, "current": result}
    return {"done": True}

workflow.add_conditional_edges(
    "iterator",
    lambda s: "continue" if not s.get("done") else "end",
    {"continue": "iterator", "end": END}
)
```

### 65. Q: How do you implement break logic?
**A:** Use conditional edge to exit loop early.

```python
def break_condition(state):
    if state.get("break_flag"):
        return "break"
    if state["count"] < 10:
        return "continue"
    return "complete"

workflow.add_conditional_edges(
    "loop",
    break_condition,
    {"continue": "loop", "break": END, "complete": END}
)
```

### 66. Q: How do you implement continue logic?
**A:** Skip to next iteration using routing.

```python
def continue_check(state):
    if state.get("skip_current"):
        return "next_iteration"
    return "process"

workflow.add_conditional_edges(
    "check",
    continue_check,
    {"process": "process_node", "next_iteration": "iterator"}
)
```

### 67. Q: How do you create nested loops?
**A:** Use state to track multiple loop counters.

```python
def nested_loop(state):
    i = state.get("i", 0)
    j = state.get("j", 0)

    if j < 3:
        return {"i": i, "j": j + 1}
    elif i < 3:
        return {"i": i + 1, "j": 0}
    return {"done": True}
```

### 68. Q: How do you implement try-catch-finally?
**A:** Use error handling nodes with guaranteed paths.

```python
def try_node(state):
    try:
        result = risky_operation()
        return {"result": result, "error": None}
    except Exception as e:
        return {"error": str(e)}

def finally_node(state):
    cleanup()
    return state

workflow.add_node("try", try_node)
workflow.add_node("finally", finally_node)
workflow.add_conditional_edges(
    "try",
    lambda s: "catch" if s.get("error") else "finally",
    {"catch": "error_handler", "finally": "finally"}
)
workflow.add_edge("error_handler", "finally")
```

### 69. Q: How do you implement early return?
**A:** Route directly to END when condition is met.

```python
def early_return_check(state):
    if state.get("early_exit_condition"):
        return "end"
    return "continue"

workflow.add_conditional_edges(
    "check",
    early_return_check,
    {"end": END, "continue": "next_node"}
)
```

### 70. Q: How do you create guard clauses?
**A:** Add validation nodes at entry points.

```python
def guard(state):
    if not state.get("authorized"):
        return {"error": "Unauthorized", "exit": True}
    if not state.get("valid_input"):
        return {"error": "Invalid input", "exit": True}
    return {"validated": True}

workflow.add_conditional_edges(
    "guard",
    lambda s: "exit" if s.get("exit") else "proceed",
    {"exit": END, "proceed": "main_logic"}
)
```

---

## Memory & Persistence

### 71. Q: How do you add memory to a graph?
**A:** Use a checkpointer to save state.

```python
from langgraph.checkpoint.memory import MemorySaver

memory = MemorySaver()
app = workflow.compile(checkpointer=memory)
```

### 72. Q: How do you use thread IDs?
**A:** Pass thread_id in config for separate conversations.

```python
config1 = {"configurable": {"thread_id": "user1"}}
config2 = {"configurable": {"thread_id": "user2"}}

app.invoke(input1, config=config1)
app.invoke(input2, config=config2)
```

### 73. Q: How do you retrieve conversation history?
**A:** Use the same thread_id to continue conversations.

```python
config = {"configurable": {"thread_id": "123"}}

# First call
app.invoke({"messages": ["Hello"]}, config=config)

# Second call - maintains history
app.invoke({"messages": ["Follow up"]}, config=config)
```

### 74. Q: How do you implement checkpoints?
**A:** Checkpointer automatically saves after each node.

```python
from langgraph.checkpoint.memory import MemorySaver

checkpointer = MemorySaver()
app = workflow.compile(checkpointer=checkpointer)

# State is automatically checkpointed
result = app.invoke(initial_state, config=config)
```

### 75. Q: How do you get state at a checkpoint?
**A:** Use `get_state()` method.

```python
config = {"configurable": {"thread_id": "123"}}
state = app.get_state(config)
print(state.values)
```

### 76. Q: How do you list all checkpoints?
**A:** Use `get_state_history()` method.

```python
history = app.get_state_history(config)
for checkpoint in history:
    print(checkpoint.values)
```

### 77. Q: How do you implement persistent storage?
**A:** Use SQLite or other database checkpointers.

```python
from langgraph.checkpoint.sqlite import SqliteSaver

with SqliteSaver.from_conn_string("checkpoints.db") as checkpointer:
    app = workflow.compile(checkpointer=checkpointer)
```

### 78. Q: How do you resume from a checkpoint?
**A:** Invoke with the same config/thread_id.

```python
config = {"configurable": {"thread_id": "123"}}

# First run
app.invoke(state1, config=config)

# Resume from checkpoint
app.invoke(state2, config=config)
```

### 79. Q: How do you clear memory?
**A:** Create a new thread_id or clear the checkpointer.

```python
# New conversation
new_config = {"configurable": {"thread_id": "new_id"}}
app.invoke(fresh_state, config=new_config)
```

### 80. Q: How do you implement time-based expiry?
**A:** Add timestamp checking in nodes.

```python
import time

def check_expiry(state):
    if time.time() - state.get("timestamp", 0) > 3600:
        return {"expired": True, "messages": []}
    return state
```

---

## Advanced Patterns

### 81. Q: How do you implement human-in-the-loop?
**A:** Add interrupt points before critical nodes.

```python
workflow.add_node("human_review", human_review_node)
app = workflow.compile(
    checkpointer=memory,
    interrupt_before=["human_review"]
)

# Execution pauses before human_review
result = app.invoke(state, config=config)

# Resume after human input
app.invoke(None, config=config)
```

### 82. Q: How do you create agent workflows?
**A:** Combine LLM calls with tool execution nodes.

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI()

def agent_node(state):
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def tool_node(state):
    # Execute tools
    return {"messages": [tool_result]}

workflow.add_node("agent", agent_node)
workflow.add_node("tools", tool_node)
```

### 83. Q: How do you implement reflection?
**A:** Create a loop with critique and refinement.

```python
def generate(state):
    response = llm.invoke(state["task"])
    return {"draft": response}

def reflect(state):
    critique = llm.invoke(f"Critique: {state['draft']}")
    return {"feedback": critique}

def should_continue(state):
    if state.get("iterations", 0) < 3:
        return "refine"
    return "end"

workflow.add_node("generate", generate)
workflow.add_node("reflect", reflect)
workflow.add_conditional_edges("reflect", should_continue)
```

### 84. Q: How do you create multi-agent systems?
**A:** Create separate agent nodes that communicate.

```python
def researcher_agent(state):
    response = researcher_llm.invoke(state["query"])
    return {"research": response}

def writer_agent(state):
    response = writer_llm.invoke(state["research"])
    return {"article": response}

workflow.add_node("researcher", researcher_agent)
workflow.add_node("writer", writer_agent)
workflow.add_edge("researcher", "writer")
```

### 85. Q: How do you implement tool calling?
**A:** Parse LLM output for tool calls and execute.

```python
def should_use_tool(state):
    last_message = state["messages"][-1]
    if hasattr(last_message, "tool_calls"):
        return "tools"
    return "end"

workflow.add_conditional_edges(
    "agent",
    should_use_tool,
    {"tools": "tool_executor", "end": END}
)
```

### 86. Q: How do you create planning workflows?
**A:** Separate planning and execution nodes.

```python
def planner(state):
    plan = llm.invoke(f"Create plan for: {state['goal']}")
    return {"plan": parse_plan(plan)}

def executor(state):
    step = state["plan"][state.get("step", 0)]
    result = execute_step(step)
    return {"results": result, "step": state["step"] + 1}
```

### 87. Q: How do you implement RAG in graphs?
**A:** Add retrieval and generation nodes.

```python
def retrieve(state):
    docs = vector_store.similarity_search(state["query"])
    return {"documents": docs}

def generate(state):
    context = "\n".join(state["documents"])
    response = llm.invoke(f"Context: {context}\nQuery: {state['query']}")
    return {"answer": response}

workflow.add_node("retrieve", retrieve)
workflow.add_node("generate", generate)
workflow.add_edge("retrieve", "generate")
```

### 88. Q: How do you create hierarchical workflows?
**A:** Nest graphs within nodes.

```python
def create_subworkflow():
    sub = StateGraph(SubState)
    # Add nodes...
    return sub.compile()

main_workflow = StateGraph(MainState)
main_workflow.add_node("subprocess", create_subworkflow())
```

### 89. Q: How do you implement streaming responses?
**A:** Use stream mode with events.

```python
for event in app.stream(state, stream_mode="values"):
    print(event)

# Or stream messages
for msg in app.stream(state, stream_mode="messages"):
    print(msg.content)
```

### 90. Q: How do you add observability?
**A:** Use callbacks or logging in nodes.

```python
def monitored_node(state):
    start = time.time()
    result = process(state)
    duration = time.time() - start
    log_metric("node_duration", duration)
    return result
```

---

## Integration & Production

### 91. Q: How do you integrate with LangChain?
**A:** Use LangChain components in nodes.

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOpenAI()
prompt = ChatPromptTemplate.from_template("Answer: {query}")

def langchain_node(state):
    chain = prompt | llm
    response = chain.invoke({"query": state["query"]})
    return {"response": response}
```

### 92. Q: How do you handle API rate limits?
**A:** Add rate limiting logic in nodes.

```python
import time

def rate_limited_node(state):
    last_call = state.get("last_api_call", 0)
    time.sleep(max(0, 1 - (time.time() - last_call)))

    result = api_call()
    return {"result": result, "last_api_call": time.time()}
```

### 93. Q: How do you deploy graphs as APIs?
**A:** Wrap in FastAPI or similar framework.

```python
from fastapi import FastAPI

app_api = FastAPI()
graph_app = workflow.compile()

@app_api.post("/invoke")
async def invoke_graph(input_data: dict):
    result = graph_app.invoke(input_data)
    return result
```

### 94. Q: How do you add authentication?
**A:** Check credentials in guard nodes.

```python
def auth_guard(state):
    if not verify_token(state.get("token")):
        raise ValueError("Unauthorized")
    return state

workflow.add_node("auth", auth_guard)
workflow.set_entry_point("auth")
```

### 95. Q: How do you implement caching?
**A:** Store results in state or external cache.

```python
cache = {}

def cached_node(state):
    key = state["cache_key"]
    if key in cache:
        return {"result": cache[key]}

    result = expensive_operation()
    cache[key] = result
    return {"result": result}
```

### 96. Q: How do you add metrics and monitoring?
**A:** Integrate monitoring in nodes.

```python
def monitored_node(state):
    with metrics.timer("node_execution"):
        result = process(state)
        metrics.increment("node_calls")
        return result
```

### 97. Q: How do you handle environment configs?
**A:** Pass config through state or environment.

```python
import os

def configured_node(state):
    api_key = os.getenv("API_KEY")
    timeout = state["config"].get("timeout", 30)
    return process(api_key, timeout)
```

### 98. Q: How do you implement versioning?
**A:** Track version in state or metadata.

```python
def versioned_node(state):
    version = state.get("graph_version", "1.0")
    if version == "1.0":
        return process_v1(state)
    return process_v2(state)
```

### 99. Q: How do you test graphs?
**A:** Create unit tests for nodes and integration tests for graphs.

```python
def test_node():
    state = {"count": 0}
    result = my_node(state)
    assert result["count"] == 1

def test_graph():
    app = workflow.compile()
    result = app.invoke({"count": 0})
    assert result["count"] == 5
```

### 100. Q: How do you optimize graph performance?
**A:** Use async nodes, caching, and minimize state size.

```python
async def optimized_node(state):
    # Run operations in parallel
    results = await asyncio.gather(
        async_op1(),
        async_op2(),
        async_op3()
    )
    return {"results": results}

# Keep state minimal
def minimal_state_node(state):
    # Only return what's needed
    return {"result": process(), "temp": None}
```

---

## Additional Tips

- Always define clear state types using TypedDict
- Use descriptive node and edge names
- Add error handling in all nodes
- Leverage checkpointers for complex workflows
- Test individual nodes before integrating
- Use conditional edges for dynamic routing
- Keep state updates minimal and focused
- Monitor graph execution with logging
- Use subgraphs for modular design
- Implement retries for unreliable operations

---

## Quick Reference

**Common Imports:**
```python
from langgraph.graph import StateGraph, END, START
from typing import TypedDict, Annotated
from langgraph.graph import add_messages
from langgraph.checkpoint.memory import MemorySaver
```

**Basic Graph Template:**
```python
class State(TypedDict):
    messages: Annotated[list, add_messages]

workflow = StateGraph(State)
workflow.add_node("node_name", node_function)
workflow.set_entry_point("node_name")
workflow.add_edge("node_name", END)
app = workflow.compile()
```

**Common Patterns:**
- **Sequential**: A → B → C → END
- **Conditional**: A → (B or C) → END
- **Loop**: A → B → (back to A or END)
- **Parallel**: A → (B and C) → D → END

---

## Advanced State Management (101-110)

### 101. Q: How do you implement state inheritance across multiple graph types?
**A:** Create a base state TypedDict and extend it for specific workflows using composition to share common fields.

```python
from typing import TypedDict, Annotated
from langgraph.graph import add_messages

class BaseState(TypedDict):
    messages: Annotated[list, add_messages]
    user_id: str

class AgentState(BaseState):
    tools_used: list
    iterations: int

class ChatState(BaseState):
    context: str
    session_id: str
```

### 102. Q: How do you handle state conflicts when merging parallel branches?
**A:** Use custom reducer functions that define merge strategies when multiple branches update the same state field.

```python
def merge_results(a: list, b: list) -> list:
    """Union merge - combine unique items"""
    return list(set(a + b))

def merge_scores(a: int, b: int) -> int:
    """Max merge - take highest value"""
    return max(a, b)

class State(TypedDict):
    results: Annotated[list, merge_results]
    score: Annotated[int, merge_scores]
```

### 103. Q: How do you implement state versioning for backward compatibility?
**A:** Include a version field in state and handle different versions with migration functions.

```python
def migrate_to_v2(state):
    return {
        **state,
        "new_field": state.get("old_field", "default"),
        "state_version": "2.0"
    }

def version_aware_node(state):
    version = state.get("state_version", "1.0")
    if version == "1.0":
        state = migrate_to_v2(state)
    return process_v2(state)
```

### 104. Q: How do you implement state compression for large workflows?
**A:** Store only essential data in state, use references for large objects, and implement custom serializers.

```python
import hashlib

def compress_state(state):
    large_data = state.get("full_data")
    if large_data and len(str(large_data)) > 10000:
        data_hash = hashlib.md5(str(large_data).encode()).hexdigest()
        save_to_external_storage(data_hash, large_data)
        return {
            **state,
            "full_data": None,
            "data_ref": data_hash,
            "summary": summarize(large_data)
        }
    return state
```

### 105. Q: How do you create read-only state fields?
**A:** Use validation in nodes to check if protected fields were modified and raise errors.

```python
PROTECTED_FIELDS = {"user_id", "session_id"}

def protect_fields(state):
    original = state.get("_original_state", {})
    for field in PROTECTED_FIELDS:
        if field in original and state.get(field) != original.get(field):
            raise ValueError(f"Cannot modify protected field: {field}")
    return state
```

### 106. Q: How do you implement state snapshots at specific points?
**A:** Create snapshot nodes that deep-copy current state before critical operations.

```python
import copy
from datetime import datetime

def snapshot_node(state):
    snapshots = state.get("snapshots", [])
    snapshot = {
        "timestamp": datetime.now().isoformat(),
        "state": copy.deepcopy({k: v for k, v in state.items() if k != "snapshots"}),
        "node": "pre_critical_operation"
    }
    snapshots.append(snapshot)
    return {"snapshots": snapshots, "snapshot_count": len(snapshots)}
```

### 107. Q: How do you handle circular references in state?
**A:** Avoid storing objects with circular references; use IDs/references instead.

```python
def safe_node_storage(state):
    node = state.get("current_node")
    if node:
        return {
            "current_node_id": node.id,
            "parent_node_id": node.parent.id if node.parent else None,
            "current_node": None
        }
    return state
```

### 108. Q: How do you implement state transactions (rollback on error)?
**A:** Save state before risky operations and restore on failure.

```python
import copy

def transactional_node(state):
    backup = copy.deepcopy(state)
    try:
        result = risky_operation(state)
        return {"result": result, "transaction_status": "committed"}
    except Exception as e:
        return {**backup, "error": str(e), "transaction_status": "rolled_back"}
```

### 109. Q: How do you create state schemas with optional fields?
**A:** Use `NotRequired` from typing_extensions or provide default values in nodes.

```python
from typing_extensions import NotRequired

class State(TypedDict):
    user_id: str
    query: str
    context: NotRequired[str]
    max_tokens: NotRequired[int]
```

### 110. Q: How do you implement state encryption for sensitive data?
**A:** Encrypt sensitive fields before storing in state and decrypt when accessing.

```python
from cryptography.fernet import Fernet

cipher = Fernet(Fernet.generate_key())

def encrypt_sensitive(state):
    for field in ["password", "api_key"]:
        if field in state and state[field]:
            encrypted = cipher.encrypt(state[field].encode())
            state[f"{field}_encrypted"] = encrypted.decode()
            state[field] = None
    return state
```

---

## Complex Routing & Flow Control (111-120)

### 111. Q: How do you implement weighted random routing?
**A:** Use random selection based on weights to distribute traffic across paths.

```python
import random

def weighted_router(state):
    routes = {
        "fast_path": 0.7,
        "thorough_path": 0.2,
        "experimental": 0.1
    }
    return random.choices(list(routes.keys()), weights=list(routes.values()))[0]
```

### 112. Q: How do you create time-based routing?
**A:** Route based on current time or time windows for scheduled workflows.

```python
from datetime import datetime, time

def time_based_router(state):
    current_time = datetime.now().time()
    business_start = time(9, 0)
    business_end = time(17, 0)

    if business_start <= current_time <= business_end:
        return "business_hours_handler"
    return "off_hours_handler"
```

### 113. Q: How do you implement priority queues in graphs?
**A:** Use state to track priority and route high-priority items to fast paths.

```python
def priority_router(state):
    items = state.get("queue", [])
    if not items:
        return "empty"

    sorted_items = sorted(items, key=lambda x: -x.get("priority", 0))
    highest_priority = sorted_items[0]["priority"]

    if highest_priority >= 90:
        return "urgent"
    elif highest_priority >= 50:
        return "normal"
    return "low_priority"
```

### 114. Q: How do you create fallback chains (try multiple strategies)?
**A:** Create a chain where each can fail and route to the next strategy.

```python
def fallback_router(state):
    attempts = state.get("attempted_strategies", [])

    if "primary" not in attempts:
        return "primary"
    elif "secondary" not in attempts:
        return "secondary"
    else:
        return "failed"

def primary_strategy(state):
    try:
        result = expensive_but_accurate(state)
        return {"result": result, "strategy": "primary"}
    except Exception as e:
        attempts = state.get("attempted_strategies", [])
        return {"attempted_strategies": attempts + ["primary"]}
```

### 115. Q: How do you implement circuit breaker patterns?
**A:** Track failures in state and stop routing to failing nodes after threshold.

```python
import time

def circuit_breaker_router(state):
    failures = state.get("service_failures", 0)
    last_failure = state.get("last_failure_time", 0)

    if failures >= 5 and time.time() - last_failure < 60:
        return "fallback"
    return "primary"

def update_circuit_breaker(state, success: bool):
    if success:
        return {"service_failures": 0}
    else:
        return {
            "service_failures": state.get("service_failures", 0) + 1,
            "last_failure_time": time.time()
        }
```

### 116. Q: How do you create conditional loops with maximum iterations?
**A:** Track iteration count in state and force exit after maximum.

```python
def safe_loop_router(state):
    iterations = state.get("iterations", 0)
    max_iterations = state.get("max_iterations", 100)

    if iterations >= max_iterations:
        return "force_exit"
    if state.get("condition_met"):
        return "exit"
    return "continue"

def loop_body(state):
    iterations = state.get("iterations", 0)
    result = process(state)
    return {
        "result": result,
        "iterations": iterations + 1,
        "condition_met": check_completion(result)
    }
```

### 117. Q: How do you implement load balancing across nodes?
**A:** Distribute work across multiple worker nodes based on load metrics.

```python
class LoadBalancer:
    def __init__(self):
        self.worker_loads = {"worker1": 0, "worker2": 0, "worker3": 0}

    def get_least_loaded(self):
        return min(self.worker_loads, key=self.worker_loads.get)

balancer = LoadBalancer()

def load_balancer_router(state):
    worker = balancer.get_least_loaded()
    balancer.worker_loads[worker] += 1
    return worker
```

### 118. Q: How do you create state-dependent dynamic routing?
**A:** Use complex state analysis to determine routing at runtime.

```python
def smart_router(state):
    task_complexity = calculate_complexity(state["task"])
    context_quality = len(state.get("context", [])) / 100
    user_tier = state.get("user_tier", "free")

    if task_complexity > 0.8 and context_quality > 0.7 and user_tier == "premium":
        return "expert_agent"
    elif task_complexity > 0.5:
        return "intermediate_agent"
    return "basic_agent"
```

### 119. Q: How do you implement percentage-based routing for gradual rollouts?
**A:** Use user ID hashing to consistently route percentage of traffic.

```python
import hashlib

def gradual_rollout_router(state):
    user_id = state.get("user_id", "anonymous")
    rollout_percentage = 10

    user_hash = int(hashlib.md5(user_id.encode()).hexdigest(), 16)
    bucket = user_hash % 100

    if bucket < rollout_percentage:
        return "new_version"
    return "stable_version"
```

### 120. Q: How do you create fan-in patterns with synchronization?
**A:** Track which branches completed and wait for all before proceeding.

```python
def synchronization_router(state):
    completed = len(state.get("completed_branches", set()))
    total = state.get("total_branches", 0)

    if completed >= total:
        return "merge"
    return "wait"

def merge_node(state):
    total = state.get("total_branches", 0)
    results = [state.get(f"branch_{i}_result") for i in range(total)]
    return {"merged_result": combine_results(results)}
```

---

## Error Handling & Resilience (121-128)

### 121. Q: How do you implement exponential backoff for retries?
**A:** Track retry attempts and calculate increasing delays between attempts.

```python
import time
import random

def exponential_backoff_node(state):
    retries = state.get("retries", 0)
    max_retries = 5

    if retries >= max_retries:
        return {"error": "Max retries exceeded", "failed": True}

    base_delay = 2 ** retries
    jitter = random.uniform(0, 0.1 * base_delay)
    delay = min(base_delay + jitter, 60)

    time.sleep(delay)

    try:
        result = unreliable_operation(state)
        return {"result": result, "retries": 0}
    except Exception as e:
        return {"error": str(e), "retries": retries + 1}
```

### 122. Q: How do you implement graceful degradation?
**A:** Provide reduced functionality when full service is unavailable.

```python
def graceful_degradation_node(state):
    try:
        result = full_service_with_ai(state)
        return {"result": result, "service_level": "full"}
    except Exception as primary_error:
        try:
            result = basic_service_without_ai(state)
            return {"result": result, "service_level": "degraded"}
        except Exception:
            return {"result": cached_response(state), "service_level": "minimal"}
```

### 123. Q: How do you create error recovery workflows?
**A:** Build separate recovery paths that attempt to fix errors and retry.

```python
def error_recovery_router(state):
    error_type = state.get("error_type")
    error_count = state.get("error_count", 0)

    if error_count > 3:
        return "give_up"
    if error_type == "network":
        return "retry_with_backoff"
    elif error_type == "data_validation":
        return "data_cleanup"
    return "log_and_fail"

def data_cleanup_recovery(state):
    try:
        cleaned_data = sanitize_and_validate(state["data"])
        return {"data": cleaned_data, "error": None}
    except Exception as e:
        return {"error": str(e), "error_count": state.get("error_count", 0) + 1}
```

### 124. Q: How do you implement dead letter queues for failed items?
**A:** Route permanently failed items to a dead letter node for later analysis.

```python
def dead_letter_router(state):
    retries = state.get("retries", 0)

    if state.get("result") is not None:
        return "success"
    elif retries >= 3:
        return "dead_letter"
    return "retry"

def dead_letter_queue_node(state):
    failed_item = {
        "original_data": state.get("data"),
        "error": state.get("error"),
        "timestamp": datetime.now().isoformat()
    }
    store_in_dead_letter_queue(failed_item)
    return {"status": "dead_lettered"}
```

### 125. Q: How do you handle partial failures in batch processing?
**A:** Track successful and failed items separately and continue processing.

```python
def batch_processor_node(state):
    batch = state.get("batch", [])
    successes, failures = [], []

    for item in batch:
        try:
            result = process_item(item)
            successes.append({"item": item, "result": result})
        except Exception as e:
            failures.append({"item": item, "error": str(e)})

    return {
        "successes": successes,
        "failures": failures,
        "success_count": len(successes),
        "failure_count": len(failures)
    }
```

### 126. Q: How do you implement health checks in workflows?
**A:** Create guard nodes that verify system health before proceeding.

```python
def health_check_node(state):
    health_status = {"timestamp": datetime.now().isoformat(), "checks": {}}

    try:
        health_status["checks"]["database"] = {"status": "healthy"}
    except Exception as e:
        health_status["checks"]["database"] = {"status": "unhealthy", "error": str(e)}

    critical_healthy = all(
        c.get("status") == "healthy"
        for c in health_status["checks"].values()
    )

    return {"health_status": health_status, "healthy": critical_healthy}
```

### 127. Q: How do you implement compensating transactions?
**A:** Track operations and implement rollback logic for each step.

```python
COMPENSATION_HANDLERS = {
    "create_user": lambda user_id: delete_user(user_id),
    "charge_payment": lambda tx_id: refund_payment(tx_id)
}

def compensate_node(state):
    completed_ops = state.get("completed_ops", [])

    for operation in reversed(completed_ops):
        try:
            handler = COMPENSATION_HANDLERS[operation["type"]]
            handler(operation["id"])
        except Exception as e:
            log_critical_error(f"Compensation failed: {e}")

    return {"compensation_complete": True}
```

### 128. Q: How do you create circuit breakers with automatic recovery?
**A:** Track failures and successes, automatically retry after cooldown period.

```python
import time

class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failures = 0
        self.last_failure_time = 0
        self.state = "closed"

    def can_attempt(self):
        if self.state == "closed":
            return True
        if time.time() - self.last_failure_time >= self.timeout:
            self.state = "half_open"
            return True
        return False
```

---

## Performance & Optimization (129-136)

### 129. Q: How do you implement lazy evaluation in nodes?
**A:** Compute values only when needed and cache results in state.

```python
def lazy_evaluation_node(state):
    needs_calculation = state.get("requires_detailed_analysis", False)

    if needs_calculation:
        if "expensive_result" not in state:
            expensive_result = expensive_computation(state["data"])
            return {"expensive_result": expensive_result, "computed": True}
        return {"cache_hit": True}

    return {"skipped_computation": True}
```

### 130. Q: How do you parallelize independent operations in a node?
**A:** Use asyncio.gather() to run multiple async operations concurrently.

```python
import asyncio

async def parallel_operations_node(state):
    user_id = state["user_id"]

    results = await asyncio.gather(
        fetch_user_data(user_id),
        fetch_preferences(user_id),
        fetch_history(user_id),
        return_exceptions=True
    )

    return {
        "user_data": results[0] if not isinstance(results[0], Exception) else None,
        "preferences": results[1] if not isinstance(results[1], Exception) else {},
        "history": results[2] if not isinstance(results[2], Exception) else []
    }
```

### 131. Q: How do you implement result memoization across graph runs?
**A:** Use external cache keyed by input parameters.

```python
import hashlib
import json

memo_cache = {}

def create_cache_key(state, relevant_fields):
    key_data = {k: state.get(k) for k in relevant_fields}
    key_string = json.dumps(key_data, sort_keys=True)
    return hashlib.md5(key_string.encode()).hexdigest()

def memoized_node(state):
    cache_key = create_cache_key(state, ["query", "context"])

    if cache_key in memo_cache:
        return {"result": memo_cache[cache_key], "cached": True}

    result = expensive_llm_call(state)
    memo_cache[cache_key] = result
    return {"result": result, "cached": False}
```

### 132. Q: How do you implement batching for efficiency?
**A:** Accumulate items in state until batch size reached, then process together.

```python
def batching_node(state):
    batch = state.get("batch", [])
    batch_size = state.get("batch_size", 10)
    new_item = state.get("new_item")

    if new_item:
        batch.append(new_item)

    if len(batch) >= batch_size:
        results = batch_process(batch)
        return {"results": results, "batch": [], "processed_count": len(batch)}

    return {"batch": batch, "waiting_for": batch_size - len(batch)}
```

### 133. Q: How do you implement connection pooling in nodes?
**A:** Reuse connections stored outside state across multiple invocations.

```python
import queue

class ConnectionPool:
    def __init__(self, max_connections=10):
        self.pool = queue.Queue(maxsize=max_connections)

    def get_connection(self):
        try:
            return self.pool.get_nowait()
        except queue.Empty:
            return create_new_connection()

    def release_connection(self, conn):
        try:
            self.pool.put_nowait(conn)
        except queue.Full:
            conn.close()

db_pool = ConnectionPool()

def pooled_node(state):
    conn = db_pool.get_connection()
    try:
        result = conn.execute(state["query"])
        return {"result": result}
    finally:
        db_pool.release_connection(conn)
```

### 134. Q: How do you optimize state size for checkpointing?
**A:** Remove temporary fields before returning from nodes.

```python
def cleanup_state_node(state):
    result = process(state)

    temp_fields = ["temp_data", "intermediate_results", "cache"]
    cleaned_state = {k: v for k, v in state.items() if k not in temp_fields}
    cleaned_state["result"] = result

    return cleaned_state

def compact_state_node(state):
    messages = state.get("messages", [])

    if len(messages) > 50:
        old_messages = messages[:-20]
        recent_messages = messages[-20:]
        summary = summarize_messages(old_messages)

        return {
            "messages": recent_messages,
            "conversation_summary": summary
        }
    return state
```

### 135. Q: How do you implement request deduplication?
**A:** Track request signatures and skip processing duplicates.

```python
import hashlib

processed_requests = {}

def deduplication_node(state):
    signature = hashlib.sha256(str(state["query"]).encode()).hexdigest()

    if signature in processed_requests:
        return {
            "result": processed_requests[signature],
            "deduplicated": True
        }

    result = process_request(state)
    processed_requests[signature] = result

    return {"result": result, "deduplicated": False}
```

### 136. Q: How do you implement prefetching for anticipated needs?
**A:** Predict and fetch data proactively based on patterns.

```python
import asyncio

async def prefetch_node(state):
    current_id = state["item_id"]

    current_item = await fetch_item(current_id)
    next_ids = predict_next_items(current_id, state.get("user_history", []))

    # Start prefetching without waiting
    prefetch_tasks = [fetch_item(id) for id in next_ids]
    asyncio.gather(*prefetch_tasks)

    return {"current_item": current_item, "prefetched_ids": next_ids}
```

---

## Advanced Agent Patterns (137-144)

### 137. Q: How do you implement agent handoff between specialized agents?
**A:** Create a supervisor node that routes to different expert agents based on task type.

```python
def supervisor_node(state):
    query = state["query"]
    classification = classify_task(query)
    return {"task_type": classification}

def supervisor_router(state):
    task_type = state.get("task_type", "general")
    if task_type == "code":
        return "code_agent"
    elif task_type == "research":
        return "research_agent"
    return "general_agent"

workflow.add_conditional_edges("supervisor", supervisor_router)
```

### 138. Q: How do you create collaborative multi-agent workflows?
**A:** Chain agents where each adds their contribution to shared state.

```python
def research_agent(state):
    findings = research(state["topic"])
    return {"research_findings": findings}

def analysis_agent(state):
    analysis = analyze(state["research_findings"])
    return {"analysis": analysis}

def writer_agent(state):
    article = write(state["research_findings"], state["analysis"])
    return {"final_article": article}

workflow.add_edge("research", "analysis")
workflow.add_edge("analysis", "writer")
```

### 139. Q: How do you implement agent memory and context management?
**A:** Maintain conversation history and relevant context in state with summarization.

```python
def context_manager_node(state):
    messages = state.get("messages", [])
    max_messages = 20

    if len(messages) > max_messages:
        old_messages = messages[:-10]
        recent_messages = messages[-10:]
        summary = summarize_messages(old_messages)

        return {
            "messages": recent_messages,
            "conversation_summary": summary
        }
    return state
```

### 140. Q: How do you create self-improving agents?
**A:** Store feedback and performance metrics, adjust behavior based on results.

```python
def adaptive_agent_node(state):
    performance_scores = state.get("performance_scores", [])
    avg_performance = sum(performance_scores) / len(performance_scores) if performance_scores else 0.5

    if avg_performance < 0.6:
        strategy = "conservative"
        temperature = 0.3
    elif avg_performance > 0.8:
        strategy = "aggressive"
        temperature = 0.9
    else:
        strategy = "balanced"
        temperature = 0.7

    llm = ChatOpenAI(temperature=temperature)
    response = llm.invoke(state["task"])

    return {"result": response.content, "strategy_used": strategy}
```

### 141. Q: How do you implement agent chains with result validation?
**A:** Add validation nodes between agents that verify output quality.

```python
def validator_node(state):
    agent_output = state.get("agent_output")
    score = evaluate_quality(agent_output)
    return {"quality_score": score, "validation_passed": score >= 0.7}

def validation_router(state):
    if state.get("validation_passed"):
        return "accept"
    if state.get("retries", 0) >= 3:
        return "manual_review"
    return "regenerate"

workflow.add_conditional_edges("validator", validation_router)
```

### 142. Q: How do you create debate-style multi-agent systems?
**A:** Create agents with different perspectives that critique each other.

```python
def proposer_agent(state):
    proposal = generate_proposal(state["topic"])
    return {"proposal": proposal}

def critic_agent(state):
    critique = criticize(state["proposal"])
    return {"critique": critique}

def refiner_agent(state):
    refined = refine(state["proposal"], state["critique"])
    return {"refined_proposal": refined}

workflow.add_edge("proposer", "critic")
workflow.add_edge("critic", "refiner")
```

### 143. Q: How do you implement tool selection and execution?
**A:** Parse LLM tool calls and dynamically route to tool executor.

```python
def tool_selector(state):
    last_message = state["messages"][-1]
    if hasattr(last_message, "tool_calls") and last_message.tool_calls:
        return "execute_tools"
    return "respond"

def tool_executor(state):
    tool_calls = state["messages"][-1].tool_calls
    results = [execute_tool(tc) for tc in tool_calls]
    return {"messages": [ToolMessage(content=r) for r in results]}

workflow.add_conditional_edges("agent", tool_selector, {
    "execute_tools": "tools",
    "respond": END
})
```

### 144. Q: How do you create meta-agents that manage other agents?
**A:** Build a coordinator agent that delegates tasks to sub-agents.

```python
def meta_agent_coordinator(state):
    task = state["complex_task"]
    subtasks = decompose_task(task)
    return {"subtasks": subtasks, "current_index": 0}

def task_delegator(state):
    subtasks = state["subtasks"]
    current_index = state.get("current_index", 0)

    if current_index >= len(subtasks):
        return "synthesize"

    task_type = subtasks[current_index]["type"]
    return f"{task_type}_specialist"

workflow.add_conditional_edges("coordinator", task_delegator)
```

---

## Testing & Debugging (145-150)

### 145. Q: How do you create deterministic tests for graphs with randomness?
**A:** Use seed values and mock random functions for reproducible tests.

```python
import random
from unittest.mock import patch

def test_random_routing():
    random.seed(42)
    state = {"value": 10}
    result = random_routing_node(state)
    assert result["path"] == "expected_path"

@patch('random.random', return_value=0.7)
def test_with_mock(mock_random):
    state = {"value": 10}
    result = random_routing_node(state)
    assert result["path"] == "A"
```

### 146. Q: How do you test conditional routing logic?
**A:** Test the routing function directly with various state inputs.

```python
def test_router():
    assert my_router({"count": 5}) == "low"
    assert my_router({"count": 15}) == "high"
    assert my_router({"count": 10}) == "medium"
    assert my_router({"error": "fail"}) == "error_handler"
```

### 147. Q: How do you debug state changes through graph execution?
**A:** Use stream mode and log state at each step.

```python
import logging

logger = logging.getLogger(__name__)

def debug_graph():
    for i, step in enumerate(app.stream(initial_state, stream_mode="values")):
        logger.debug(f"Step {i}: {step}")
        if step.get("error"):
            logger.error(f"Error detected: {step['error']}")
```

### 148. Q: How do you test error handling in nodes?
**A:** Mock failures and verify error handling paths are triggered.

```python
from unittest.mock import patch

@patch('risky_operation')
def test_error_handling(mock_operation):
    mock_operation.side_effect = ValueError("Test error")

    state = {"data": "test"}
    result = error_handling_node(state)

    assert result["error"] is not None
    assert "Validation error" in result["error"]
```

### 149. Q: How do you validate graph structure before execution?
**A:** Check that all nodes are reachable and no dead ends exist.

```python
def validate_graph_structure(workflow):
    graph = workflow.compile().get_graph()
    nodes = set(graph.nodes.keys())
    edges = graph.edges
    errors = []

    for node in nodes:
        if node == END:
            continue
        has_outgoing = any(e.source == node for e in edges)
        if not has_outgoing:
            errors.append(f"Node '{node}' has no outgoing edges")

    return {"valid": len(errors) == 0, "errors": errors}
```

### 150. Q: How do you create integration tests for complete workflows?
**A:** Test end-to-end execution with realistic inputs and verify outputs.

```python
def test_complete_workflow():
    app = workflow.compile()

    input_state = {
        "query": "Test query",
        "context": ["relevant info"]
    }

    result = app.invoke(input_state)

    assert "answer" in result
    assert len(result["answer"]) > 0
    assert result["status"] == "complete"
```

---

*This comprehensive QA guide now covers 150 essential LangGraph concepts with practical code examples. Practice these patterns to master building complex, production-ready AI workflows!*
