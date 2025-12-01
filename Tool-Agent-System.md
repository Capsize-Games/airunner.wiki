# Tool and Agent System Architecture

This document provides comprehensive documentation of AI Runner's tool and agent system, including how tools work, how workflows execute, and advanced capabilities like code execution and dynamic workflow creation.

## Table of Contents

- [System Overview](#system-overview)
- [Tool System](#tool-system)
  - [Tool Registry](#tool-registry)
  - [Tool Categories](#tool-categories)
  - [Creating Tools](#creating-tools)
  - [Tool Discovery](#tool-discovery)
- [Agent System](#agent-system)
  - [LangGraph Workflow](#langgraph-workflow)
  - [Specialized Agents](#specialized-agents)
- [Workflow State Machine](#workflow-state-machine)
  - [Predefined Workflows](#predefined-workflows)
  - [Dynamic Workflows](#dynamic-workflows)
- [Code Execution](#code-execution)
  - [Code Sandbox](#code-sandbox)
  - [Tool Orchestration](#tool-orchestration)
- [Advanced Capabilities](#advanced-capabilities)
  - [Custom Tool Creation](#custom-tool-creation)
  - [Dynamic Workflow Creation](#dynamic-workflow-creation)

---

## System Overview

AI Runner's agent system is built on three core components:

```
┌─────────────────────────────────────────────────────────────────────┐
│                         User Request                                 │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    LangGraph Workflow Manager                        │
│  ┌───────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐  │
│  │  Message  │───▶│   LLM     │───▶│   Tool    │───▶│  Response │  │
│  │  Handler  │    │  Invoke   │    │  Executor │    │  Builder  │  │
│  └───────────┘    └───────────┘    └───────────┘    └───────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
          ┌─────────────┐ ┌───────────┐ ┌───────────────┐
          │Tool Registry│ │ Workflow  │ │ Code Sandbox  │
          │(50+ tools)  │ │   State   │ │(orchestration)│
          └─────────────┘ └───────────┘ └───────────────┘
```

### Key Principles

1. **Single Graph Architecture**: One LangGraph workflow handles all requests, avoiding complexity of multiple graphs
2. **Tool-Based Autonomy**: LLM decides which tools to use based on context
3. **State Machine Integration**: Optional workflow state tracks multi-phase execution
4. **Code Sandbox**: LLM can write Python to orchestrate multiple tools efficiently

---

## Tool System

### Tool Registry

All tools are registered via the decorator-based `ToolRegistry` system:

```python
from airunner.components.llm.core.tool_registry import tool, ToolCategory

@tool(
    name="my_tool",
    category=ToolCategory.RESEARCH,
    description="What this tool does",
    keywords=["search", "find"],  # For discovery
    defer_loading=False,  # True = not in initial context
    requires_api=True,  # Needs API instance
)
def my_tool(query: str) -> str:
    """Tool implementation."""
    return f"Result for {query}"
```

**Tool Registration Location**: `src/airunner/components/llm/tools/`

### Tool Categories

| Category | Description | Example Tools |
|----------|-------------|---------------|
| `RESEARCH` | Web search, source gathering | `search_web`, `search_news`, `scrape_website` |
| `CODE` | Programming assistance | `execute_python`, `format_code`, `lint_code` |
| `AUTHOR` | Writing assistance | `improve_writing`, `check_grammar` |
| `QA` | Question answering | `rag_search`, `recall_knowledge` |
| `KNOWLEDGE` | Memory and facts | `record_knowledge`, `search_knowledge_base` |
| `IMAGE` | Image generation | `generate_image`, `describe_image` |
| `MATH` | Calculations | `calculate`, `python_compute` |
| `SYSTEM` | Core operations | `get_current_datetime`, `toggle_tts` |
| `WORKFLOW` | Process management | Workflow tools (new) |

### Creating Tools

**Basic Tool:**
```python
@tool(
    name="greet_user",
    category=ToolCategory.CHAT,
    description="Greet a user by name",
)
def greet_user(name: str) -> str:
    return f"Hello, {name}!"
```

**Tool with API Access:**
```python
@tool(
    name="generate_image",
    category=ToolCategory.IMAGE,
    description="Generate an image from text",
    requires_api=True,
    return_direct=True,  # Returns directly to user
)
def generate_image(prompt: str, api=None) -> str:
    api.art.generate_image(prompt=prompt)
    return "Image generation started"
```

**Deferred Tool (Loaded On-Demand):**
```python
@tool(
    name="advanced_analysis",
    category=ToolCategory.ANALYSIS,
    description="Deep analysis of complex data",
    defer_loading=True,  # Not in initial context
    keywords=["analyze", "deep", "complex"],
)
def advanced_analysis(data: str) -> str:
    # Heavy processing
    return "Analysis complete"
```

### Tool Discovery

Tools can be discovered dynamically using `search_tools`:

```python
# LLM can call this to find relevant tools
search_tools(query="image generation")
# Returns: [{"name": "generate_image", "description": "..."}]
```

**Implementation**: `src/airunner/components/llm/tools/tool_search_tool.py`

---

## Agent System

### LangGraph Workflow

The core workflow is a LangGraph `StateGraph` that manages the conversation loop:

```python
# Simplified workflow structure
class AgentState(TypedDict):
    messages: List[BaseMessage]
    tool_calls: List[ToolCall]
    workflow_state: Optional[WorkflowState]

graph = StateGraph(AgentState)
graph.add_node("agent", call_model)
graph.add_node("tools", execute_tools)
graph.add_edge("agent", "tools")  # Conditional on tool calls
graph.add_edge("tools", "agent")  # Loop back
```

**Location**: `src/airunner/components/llm/managers/workflow_manager.py`

### Specialized Agents

Pre-built agents for specific tasks:

| Agent | Location | Purpose |
|-------|----------|---------|
| `CodeAgent` | `agents/code_agent.py` | Programming tasks with TDD |
| `ResearchAgent` | `agents/research_agent.py` | Multi-source research |
| `AuthorAgent` | `agents/author_agent.py` | Writing assistance |
| `QAAgent` | `agents/qa_agent.py` | Question answering |

**Usage:**
```python
from airunner.components.llm.agents import CodeAgent

agent = CodeAgent(chat_model=model)
graph = agent.compile()
result = graph.invoke({"messages": [HumanMessage(content="Fix this bug")]})
```

---

## Workflow State Machine

The workflow state machine enables structured multi-phase execution.

**Location**: `src/airunner/components/llm/agents/workflow_state.py`

### Workflow State Structure

```python
@dataclass
class WorkflowState:
    workflow_type: WorkflowType  # CODING, RESEARCH, WRITING, etc.
    current_phase: Phase  # DISCOVERY, PLANNING, EXECUTION, REVIEW
    todo_list: List[TodoItem]  # Structured task list
    artifacts: Dict[str, Any]  # Collected outputs
    iterations: int  # Loop counter
```

### Predefined Workflows

#### Coding Workflow
```
DISCOVERY → PLANNING → EXECUTION → REVIEW → COMPLETE
    │           │           │           │
    ▼           ▼           ▼           ▼
Search code   Design    Write tests   Final
Read files    TODOs     Write code    checks
Take notes    Outline   Run tests
```

#### Research Workflow
```
DISCOVERY → PLANNING → EXECUTION → REVIEW → COMPLETE
    │           │           │           │
    ▼           ▼           ▼           ▼
Web search   Outline   Write doc    Verify
Gather       TODOs     Cite sources facts
sources      Plan      Fill gaps
```

### Using Workflow Tools

The LLM uses these tools to manage its workflow:

```python
# Start a structured workflow
start_workflow(workflow_type="coding", task_description="Add user auth")

# Check status
get_workflow_status()  # → "Phase: PLANNING, TODOs: 2/5 complete"

# Manage TODOs
add_todo_item(title="Write auth tests", description="...")
start_todo_item(todo_id="todo_1")
complete_todo_item(todo_id="todo_1", summary="Tests written")

# Transition phases
transition_phase(to_phase="execution", reason="Planning complete")

# Store/retrieve artifacts
store_artifact(key="design_doc", value="...", artifact_type="text")
retrieve_artifact(key="design_doc")
```

**Location**: `src/airunner/components/llm/agents/workflow_tools.py`

### Dynamic Workflows

The LLM can create custom workflows at runtime:

```python
create_custom_workflow(
    name="Data Pipeline",
    description="ETL workflow for data processing",
    phases_json='''[
        {"name": "discovery", "description": "Load data sources", "required_steps": ["connect", "validate"]},
        {"name": "execution", "description": "Transform data", "required_steps": ["clean", "transform", "aggregate"]},
        {"name": "complete", "description": "Export results", "required_steps": ["export"]}
    ]'''
)
```

---

## Code Execution

### Code Sandbox

The `CodeSandbox` provides a restricted Python execution environment:

**Location**: `src/airunner/components/llm/core/code_sandbox.py`

```python
from airunner.components.llm.core.code_sandbox import CodeSandbox

# Create sandbox with available tools
sandbox = CodeSandbox({"search_web": search_func, "calculate": calc_func})

# Execute code
result = sandbox.execute('''
results = []
for topic in ["AI", "ML", "DL"]:
    results.append(search_web(query=topic))
result = {"topics": results}
''')

print(result['result'])  # {"topics": [...]}
print(result['success'])  # True
```

**Security Features:**
- No file system access
- No network access (except through tools)
- No dangerous builtins (`eval`, `exec`, `open`, `import`)
- Timeout protection
- AST validation before execution

**Available in Sandbox:**
- Safe builtins (math, string ops, collections)
- `json` module
- `re` module
- All registered tools as callable functions

### Tool Orchestration

The `execute_code` tool allows the LLM to orchestrate multiple tools efficiently:

```python
@tool(name="execute_code", category=ToolCategory.CODE)
def execute_code(code: str) -> str:
    """Execute Python code to orchestrate tools."""
    sandbox = create_sandbox_with_registry_tools()
    return sandbox.execute(code)
```

**Example LLM Usage:**
```python
# Instead of 5 separate tool calls, write one batch:
execute_code(code='''
# Batch research
sources = []
for query in ["topic A", "topic B", "topic C"]:
    web_results = search_web(query=query)
    sources.append(web_results)

# Process results
combined = []
for source in sources:
    if "relevant" in source.lower():
        combined.append(source)

result = {"sources": combined, "count": len(combined)}
''')
```

**Benefits:**
- Reduces round-trips (5 tool calls → 1)
- Keeps intermediate data in sandbox (reduces context)
- Enables complex data transformations
- Supports loops and conditionals

---

## Advanced Capabilities

### Custom Tool Creation

The LLM can create new agents with custom tool sets:

```python
# Via create_agent tool
create_agent(
    name="python_expert",
    system_prompt="You are an expert Python developer...",
    tools=["execute_python", "format_code", "lint_code", "create_code_file"],
    template="coding"
)
```

### Dynamic Tool Creation

**NEW:** The LLM can now create entirely new tools at runtime using `create_dynamic_tool`:

```python
# LLM creates a new tool
create_dynamic_tool(
    name="count_words",
    description="Count words in text",
    parameters_json='{"text": {"type": "str", "description": "Text to count"}}',
    code="result = len(text.split())"
)

# Tool is now available for use
count_words(text="Hello world this is a test")  # Returns: 6
```

**Capabilities:**
- Create tools with any parameters
- Code runs in restricted sandbox (no file/network access)
- Tools persist for the session
- Can be listed with `list_dynamic_tools()`
- Can be deleted with `delete_dynamic_tool(name)`

**Example - Extract emails:**
```python
create_dynamic_tool(
    name="extract_emails",
    description="Extract email addresses from text",
    parameters_json='{"text": {"type": "str", "description": "Text to search"}}',
    code="import re; result = re.findall(r'[\\w.+-]+@[\\w-]+\\.[\\w.-]+', text)",
    category="research"
)
```

### Dynamic Workflow Creation

The LLM CAN create custom workflows dynamically:

```python
# LLM decides it needs a custom workflow
create_custom_workflow(
    name="Bug Investigation",
    description="Systematic bug hunting workflow",
    phases_json='''[
        {"name": "discovery", "description": "Reproduce and understand bug", "required_steps": ["reproduce", "gather_logs", "identify_area"]},
        {"name": "planning", "description": "Plan fix approach", "required_steps": ["analyze_root_cause", "design_fix"]},
        {"name": "execution", "description": "Implement and test fix", "required_steps": ["write_test", "implement_fix", "verify"]},
        {"name": "review", "description": "Ensure no regressions", "required_steps": ["run_full_tests", "code_review"]},
        {"name": "complete", "description": "Done", "required_steps": []}
    ]'''
)
```

---

## Slash Commands

Slash commands provide quick access to specialized workflows:

| Command | Action | Description |
|---------|--------|-------------|
| `/code` | CODE workflow | Structured TDD coding with phases |
| `/deepsearch` | DEEP_RESEARCH | Multi-source research |
| `/search` | search_web | Quick web search |
| `/news` | search_news | Recent news search |
| `/image` | generate_image | Image generation |
| `/rag` | rag_search | Document search |
| `/remember` | record_knowledge | Store fact in memory |
| `/recall` | recall_knowledge | Retrieve from memory |

**Usage:**
```
/code add a login feature to the user model
/deepsearch current state of quantum computing
/search python asyncio tutorial
```

### Future: Self-Creating Tools

To enable the LLM to create new tools at runtime, we would need:

1. **Tool Definition Tool**:
```python
@tool(name="define_tool", category=ToolCategory.SYSTEM)
def define_tool(
    name: str,
    description: str,
    parameters: str,  # JSON schema
    implementation: str,  # Python code
) -> str:
    """Define a new tool dynamically."""
    # Validate code safety
    # Register in ToolRegistry
    # Return confirmation
```

2. **Persistent Tool Storage**: Save user-created tools to database
3. **Enhanced Sandbox**: Allow tool creation with strict safety validation
4. **Tool Versioning**: Track tool versions and updates

**Current Status**: Not implemented. The code sandbox can call existing tools but cannot register new ones.

---

## File Locations Summary

| Component | Location |
|-----------|----------|
| Tool Registry | `src/airunner/components/llm/core/tool_registry.py` |
| Code Sandbox | `src/airunner/components/llm/core/code_sandbox.py` |
| Built-in Tools | `src/airunner/components/llm/tools/` |
| Workflow State | `src/airunner/components/llm/agents/workflow_state.py` |
| Workflow Tools | `src/airunner/components/llm/agents/workflow_tools.py` |
| Workflow Prompts | `src/airunner/components/llm/agents/workflow_prompts.py` |
| Specialized Agents | `src/airunner/components/llm/agents/` |
| Workflow Manager | `src/airunner/components/llm/managers/workflow_manager.py` |

---

## See Also

- [Tools.md](Tools.md) - Tool reference guide
- [Agents.md](Agents.md) - Agent management
- [Workflows.md](Workflows.md) - Workflow templates
- [Architecture.md](Architecture.md) - System architecture
- [Mode-Based-Architecture.md](Mode-Based-Architecture.md) - Mode-based routing
