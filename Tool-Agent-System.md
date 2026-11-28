# Tool and Agent System Architecture

This document describes AI Runner's tool and agent system as implemented in the headless service (`services/src/airunner_services/`). There is no desktop GUI; the daemon exposes the HTTP/WebSocket API that consumers use.

## Table of Contents

- [System Overview](#system-overview)
- [Tool System](#tool-system)
  - [Tool Registry](#tool-registry)
  - [Tool Categories](#tool-categories)
  - [Creating Tools](#creating-tools)
  - [Tool Discovery](#tool-discovery)
- [Agent System](#agent-system)
  - [Expert Agents](#expert-agents)
- [Workflow State Machine](#workflow-state-machine)
  - [Predefined Workflows](#predefined-workflows)
  - [Dynamic Workflows](#dynamic-workflows)
- [Code Execution](#code-execution)
  - [Restricted Builtins](#restricted-builtins)
- [File Locations Summary](#file-locations-summary)

---

## System Overview

AI Runner's agent system is built on three core components:

```
Consumer request (HTTP/WebSocket)
         │
         ▼
LangGraph Workflow Manager (llm/managers/)
         │
         ├──► Tool Registry (llm/core/tool_registry.py)
         ├──► Workflow State (llm/agents/workflow_state.py)
         └──► Restricted Builtins (llm/core/code_sandbox.py)
```

### Key Principles

1. **Single Graph Architecture**: one LangGraph workflow handles requests, with a state machine for structured multi-phase execution
2. **Tool-Based Autonomy**: the LLM decides which tools to use based on context
3. **State Machine Integration**: workflow state tracks multi-phase execution with explicit phases and TODO items
4. **Deferred Tool Loading**: most tools default to `defer_loading=True` and are discovered on demand to keep the initial context small

---

## Tool System

### Tool Registry

All tools are registered via the decorator-based `ToolRegistry` system in `services/src/airunner_services/llm/core/tool_registry.py`:

```python
from airunner_services.llm.core.tool_registry import tool, ToolCategory

@tool(
    name="my_tool",
    category=ToolCategory.RESEARCH,
    description="What this tool does",
    keywords=["search", "find"],  # For discovery
    # defer_loading defaults to True; set False to load with the initial context
    requires_api=True,  # Needs API instance
)
def my_tool(query: str) -> str:
    """Tool implementation."""
    return f"Result for {query}"
```

**Decorator parameters** (`tool()` in `tool_registry.py`): `name`, `category`, `description`, `return_direct` (return result directly to the user), `requires_agent` (needs the agent instance), `requires_api` (needs API access), `defer_loading` (default `True`), `keywords` (for discovery), `allowed_callers`, and `input_examples`.

**Built-in tools location**: `services/src/airunner_services/llm/tools/` (including `author_tools.py`, `conversation_tools.py`, `generation_tools.py`, `image_tools.py`, `knowledge_tools.py`, `math_tools.py`, `mood_tools.py`, `qa_tools.py`, `rag_tools.py`, `reasoning_tools.py`, `research_rag_tools.py`, `research_validation_tools.py`, `system_tools.py`, `tool_search_tool.py`, `user_data_tools.py`). Additional tool manager modules live under `services/src/airunner_services/llm/managers/tools/` (file, conversation, image, system, and autonomous-control tools).

### Tool Categories

`ToolCategory` is an enum in `services/src/airunner_services/llm/core/tool_registry.py`:

**Mode-specific** (for specialized agent routing):

| Category | Description | Example Tools |
|----------|-------------|---------------|
| `AUTHOR` | Writing assistance | `improve_writing`, `check_grammar` |
| `CODE` | Programming assistance | `execute_python`, `format_code`, `lint_code` |
| `RESEARCH` | Web search, source gathering | `search_web`, `search_news`, `scrape_website` |
| `QA` | Question answering | `rag_search`, `recall_knowledge` |

**Cross-mode** (available to all modes): `CHAT`, `IMAGE`, `SYSTEM` (core operations, user data, agent management), `FILE`, `MATH`, `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`.

**Legacy** (being phased out): `SEARCH` (use `RESEARCH` or `QA`), `RAG` (use `QA` or `RESEARCH`), `USER` (use `SYSTEM`).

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
    # Implementation via the API instance
    return "Image generation started"
```

**Deferred Tool (Loaded On-Demand):**
```python
@tool(
    name="advanced_analysis",
    category=ToolCategory.ANALYSIS,
    description="Deep analysis of complex data",
    defer_loading=True,  # Not in initial context (also the default)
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

**Implementation**: `services/src/airunner_services/llm/tools/tool_search_tool.py`, backed by `services/src/airunner_services/llm/core/tool_search.py` and `tool_schema.py`.

---

## Agent System

### Expert Agents

Specialized agents live under `services/src/airunner_services/agents/`:

- **Base class** (`expert_agent.py`): `ExpertAgent` is an abstract base class. Each agent declares its name, description, and `AgentCapability` entries (name, description, keywords, priority).
- **Registry** (`agent_registry.py`): `AgentRegistry` discovers and retrieves agents by name or capability.
- **Router** (`agent_router.py`): routes tasks to the best-matching agent.
- **Templates** (`templates.py`): `AGENT_TEMPLATES` defines `research`, `creative`, and `custom` templates with default system prompts and recommended tools.
- **Shipped agents** (`expert_agents/`): `creative_agent.py` and `research_agent.py`.

See [Agents.md](Agents.md) for the registry API and the `agent_configs` persistence model.

```python
from airunner_services.agents import ExpertAgent  # via package exports

# Custom agent: subclass ExpertAgent, register with AgentRegistry
```

> Retired: the former per-mode agent classes and mode-router entry points under the old `src/` tree no longer exist. The current agent surface is the expert-agent registry above, plus the workflow state machine below.

---

## Workflow State Machine

The workflow state machine enables structured multi-phase execution.

**Location**: `services/src/airunner_services/llm/agents/workflow_state.py`

### Workflow State Structure

```python
from dataclasses import dataclass, field
from enum import Enum

class WorkflowType(Enum):
    CODING = "coding"      # Legacy compatibility value
    RESEARCH = "research"
    WRITING = "writing"
    MATH = "math"
    DYNAMIC = "dynamic"    # LLM-defined workflow
    SIMPLE = "simple"      # Single-turn, no workflow needed

class Phase(Enum):
    DISCOVERY = "discovery"
    PLANNING = "planning"
    EXECUTION = "execution"
    REVIEW = "review"
    COMPLETE = "complete"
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

The LLM uses these tools (defined in `services/src/airunner_services/llm/agents/workflow_tools.py`) to manage its workflow:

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

Available function-level tools in `workflow_tools.py`: `start_workflow`, `create_custom_workflow`, `get_workflow_status`, `transition_phase`, `add_todo_item`, `start_todo_item`, `complete_todo_item`, `store_artifact`, `retrieve_artifact`, `list_todos`, plus state helpers (`get_current_state`, `set_current_state`, `reset_workflow_state`, `is_workflow_active`).

### Dynamic Workflows

The LLM can create custom workflows at runtime via `create_custom_workflow` and `create_dynamic_workflow` (`workflow_state.py`):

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

### Restricted Builtins

`services/src/airunner_services/llm/core/code_sandbox.py` provides a restricted builtins namespace (`SAFE_BUILTINS`, `create_safe_builtins()`) for tool execution:

```python
from airunner_services.llm.core.code_sandbox import create_safe_builtins

safe_builtins = create_safe_builtins()
```

**Security note (from the module docstring):** this module is *not* a security boundary on its own. Python `exec` cannot be safely sandboxed by removing builtins alone; a crafted tool can still reach `object.__subclasses__` or the import machinery. The module treats the restricted-builtins namespace strictly as defense-in-depth. The actual gate that decides whether a custom tool may run at all is the `safety_validated` flag on the tool record (`airunner_services.database.models.llm_tool.LLMTool`, `ToolManager._load_custom_tools`).

**Deliberately absent builtins:** `format`, `hasattr`/`getattr`, and `dir` (object-graph walking and introspection machinery). Denylisted calls (`exec`, `eval`, `compile`, `__import__`, `getattr`/`setattr`/`delattr`, `globals`, `locals`, `vars`, `open`, `input`, `breakpoint`, `help`, `memoryview`) and module roots (`os`, `sys`, `subprocess`, `shutil`, `socket`, `ctypes`, `pathlib`, `importlib`) are rejected by `llm_tool.py` validation.

**Available in the sandbox namespace:**
- Safe builtins (math, string ops, collections)
- `json` and `re` modules
- Registered tools as callable functions

---

## File Locations Summary

| Component | Location |
|-----------|----------|
| Tool Registry | `services/src/airunner_services/llm/core/tool_registry.py` |
| Tool Search | `services/src/airunner_services/llm/core/tool_search.py`, `tool_schema.py` |
| Tool Search Tool | `services/src/airunner_services/llm/tools/tool_search_tool.py` |
| Restricted Builtins | `services/src/airunner_services/llm/core/code_sandbox.py` |
| Built-in Tools | `services/src/airunner_services/llm/tools/` |
| Tool Manager Tools | `services/src/airunner_services/llm/managers/tools/` |
| Custom Tool Model | `services/src/airunner_services/database/models/llm_tool.py` |
| Workflow State | `services/src/airunner_services/llm/agents/workflow_state.py` |
| Workflow Tools | `services/src/airunner_services/llm/agents/workflow_tools.py` |
| Workflow Prompts | `services/src/airunner_services/llm/agents/workflow_prompts.py` |
| Expert Agents | `services/src/airunner_services/agents/` |
| Agent Registry | `services/src/airunner_services/agents/agent_registry.py` |
| Agent Templates | `services/src/airunner_services/agents/templates.py` |
| Agent Runtime Records | `services/src/airunner_services/agents/runtime/` |

---

## See Also

- [Tools.md](Tools.md) - Tool reference guide
- [Agents.md](Agents.md) - Agent management
- [Architecture.md](Architecture.md) - System architecture
