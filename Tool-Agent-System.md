# Tool and Agent System Architecture

This page describes AI Runner's tool registry, expert agent router, workflow state machine, and restricted-builtins execution helpers under `services/src/airunner_services/`.

## Table of Contents

- [System Overview](#system-overview)
- [Tool System](#tool-system)
  - [Tool Registry](#tool-registry)
  - [Tool Categories](#tool-categories)
  - [Creating Tools](#creating-tools)
  - [Tool Discovery](#tool-discovery)
- [Agent System](#agent-system)
- [Workflow State Machine](#workflow-state-machine)
  - [Predefined Workflows](#predefined-workflows)
  - [Using Workflow Tools](#using-workflow-tools)
  - [Dynamic Workflows](#dynamic-workflows)
- [Code Execution](#code-execution)
- [File Locations Summary](#file-locations-summary)

## System Overview

```text
Consumer request (HTTP/WebSocket)
         |
         v
LangGraph WorkflowManager (llm/workflow_manager.py)
         |
         +--> Tool Registry & Manager (llm/core/tool_registry.py, llm/tool_manager.py)
         +--> Workflow State (llm/agents/workflow_state.py)
         +--> Restricted Builtins (llm/core/code_sandbox.py)
```

Core principles:

1. **Single graph workflow**: one LangGraph workflow (`WorkflowManager`) executes requests, with per-request tool filtering (`Auto Mode Tool Classification`) rather than separate mode subgraphs.
2. **Tool-based autonomy**: the model selects and invokes registered tools based on the request context.
3. **Structured workflow state**: multi-step tasks can track phases, TODO items, and artifacts through `WorkflowState`.
4. **Deferred tool loading**: tools default to `defer_loading=True` and are discovered on demand via `search_tools` to keep initial prompts compact.

## Tool System

### Tool Registry

Tools register through the `@tool` decorator in `services/src/airunner_services/llm/core/tool_registry.py`:

```python
from airunner_services.llm.core.tool_registry import ToolCategory, tool

@tool(
    name="my_tool",
    category=ToolCategory.RESEARCH,
    description="What this tool does",
    keywords=["search", "find"],
    # defer_loading defaults to True; set False to include in initial context
    requires_api=True,
)
def my_tool(query: str) -> str:
    """Tool implementation."""
    return f"Result for {query}"
```

Decorator parameters: `name`, `category`, `description`, `return_direct`, `requires_agent`, `requires_api`, `defer_loading` (default `True`), `keywords`, `allowed_callers`, and `input_examples`.

Built-in tool modules live in `services/src/airunner_services/llm/tools/`, web tools live in `services/src/airunner_services/tools/web_tools.py`, workflow tools live in `services/src/airunner_services/llm/agents/workflow_tools.py`, and long-running project tools live under `services/src/airunner_services/llm/long_running/`. Service tool helpers also live under `services/src/airunner_services/llm/managers/tools/`.

### Tool Categories

`ToolCategory` is defined in `services/src/airunner_services/llm/core/tool_registry.py`:

**Task-oriented categories:**

| Category | Description | Example registered tools |
|---|---|---|
| `AUTHOR` | Writing assistance and editing | `improve_writing`, `check_grammar`, `find_synonyms`, `analyze_writing_style` |
| `CODE` | Reserved for custom programming tools | None built in (Python/math compute tools are in `MATH`) |
| `RESEARCH` | Source validation, document chunks, summaries | `search_document_chunks`, `update_research_summary`, `validate_url`, `intelligent_crawl` |
| `QA` | Question answering and verification | `verify_answer`, `score_answer_confidence`, `identify_answer_type` |

**Cross-mode categories:** `CHAT`, `IMAGE`, `SYSTEM`, `FILE`, `MATH` (`python_compute`, `sympy_compute`, `numpy_compute`), `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`.

**Legacy categories (still routed):** `SEARCH` (`search_web`, `search_news`, `scrape_website`, `search_knowledge_base_documents`), `RAG` (`rag_search`, `save_to_knowledge_base`), `USER`.

### Creating Tools

Basic tool:

```python
@tool(
    name="greet_user",
    category=ToolCategory.CHAT,
    description="Greet a user by name",
)
def greet_user(name: str) -> str:
    return f"Hello, {name}!"
```

Tool requiring API access:

```python
@tool(
    name="generate_image",
    category=ToolCategory.IMAGE,
    description="Generate an image from text",
    requires_api=True,
    return_direct=True,
)
def generate_image(prompt: str, api=None) -> str:
    return "Image generation started"
```

Deferred tool (loaded on demand):

```python
@tool(
    name="advanced_analysis",
    category=ToolCategory.ANALYSIS,
    description="Deep analysis of structured data",
    defer_loading=True,
    keywords=["analyze", "deep", "complex"],
)
def advanced_analysis(data: str) -> str:
    return "Analysis complete"
```

### Tool Discovery

Deferred tools can be discovered dynamically at runtime using `search_tools`:

```python
search_tools(query="image generation")
```

Implementation: `services/src/airunner_services/llm/tools/tool_search_tool.py`, backed by `services/src/airunner_services/llm/core/tool_search.py` and `tool_schema.py`.

## Agent System

Specialized task routing lives under `services/src/airunner_services/agents/`:

- `ExpertAgent` and `AgentCapability` (`expert_agent.py`): abstract base class and keyword-priority capability declarations.
- `AgentRegistry` (`agent_registry.py`): registers and scores agents by name, capability, or task.
- `AgentRouter` (`agent_router.py`): selects and executes the best-matching agent(s) asynchronously.
- Shipped implementations (`expert_agents/`): `ResearchExpertAgent` (`research_agent.py`) and `CreativeExpertAgent` (`creative_agent.py`).
- Runtime records (`runtime/`): session, run, task, message, handoff, tool call, meeting, and research records.

See [Agents](Agents.md) for registry API details and the `agent_configs` table.

## Workflow State Machine

The workflow state machine (`services/src/airunner_services/llm/agents/workflow_state.py`) tracks structured multi-phase execution:

```python
class WorkflowType(Enum):
    CODING = "coding"      # Legacy compatibility value (rejected by start_workflow)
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

`start_workflow` supports `research`, `writing`, `math`, and `simple`. Passing `coding` returns a message directing the caller to use `simple` or one of the active structured workflows (`research`, `writing`, `math`).

Example `research` phase flow:

```text
DISCOVERY --> PLANNING --> EXECUTION --> REVIEW --> COMPLETE
    |             |            |           |
    v             v            v           v
Web search    Outline      Write doc    Verify facts
Gather        TODOs        Cite sources
sources       Plan         Fill gaps
```

### Using Workflow Tools

Workflow tools in `services/src/airunner_services/llm/agents/workflow_tools.py`:

```python
start_workflow(workflow_type="research", task_description="Survey local TTS options")
get_workflow_status()
add_todo_item(title="Compare backends", description="...")
start_todo_item(todo_id="todo_1")
complete_todo_item(todo_id="todo_1", summary="Comparison complete")
transition_phase(to_phase="execution", reason="Planning complete")
store_artifact(key="summary", value="...", artifact_type="text")
retrieve_artifact(key="summary")
list_todos()
```

State helpers in the same module: `get_current_state`, `set_current_state`, `reset_workflow_state`, and `is_workflow_active`.

### Dynamic Workflows

The model can define custom phases at runtime via `create_custom_workflow`:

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

## Code Execution

`services/src/airunner_services/llm/core/code_sandbox.py` provides a restricted builtins mapping (`SAFE_BUILTINS`, `create_safe_builtins()`):

```python
from airunner_services.llm.core.code_sandbox import create_safe_builtins

safe_builtins = create_safe_builtins()
```

**Security boundary note:** `code_sandbox.py` is defense-in-depth, not a standalone security boundary. Removing Python builtins cannot safely sandbox `exec` on its own because crafted code can still traverse `object.__subclasses__` or import internals. The gate that determines whether a custom database-stored tool can run at all is `LLMTool.safety_validated` (`services/src/airunner_services/database/models/llm_tool.py`), enforced by `ToolManager._load_custom_tools()`.

- **Omitted builtins**: `format`, `hasattr`, `getattr`, and `dir`.
- **Rejected by `LLMTool` validation**: denylisted calls (`exec`, `eval`, `compile`, `__import__`, `getattr`/`setattr`/`delattr`, `globals`, `locals`, `vars`, `open`, `input`, `breakpoint`, `help`, `memoryview`) and denylisted module roots (`os`, `sys`, `subprocess`, `shutil`, `socket`, `ctypes`, `pathlib`, `importlib`).

## File Locations Summary

| Component | Location |
|---|---|
| Workflow Manager | `services/src/airunner_services/llm/workflow_manager.py` |
| Tool Registry | `services/src/airunner_services/llm/core/tool_registry.py` |
| Tool Manager | `services/src/airunner_services/llm/tool_manager.py` |
| Tool Filtering & Classification | `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`, `tool_classification_mixin.py` |
| Tool Search | `services/src/airunner_services/llm/core/tool_search.py`, `tool_schema.py`, `llm/tools/tool_search_tool.py` |
| Restricted Builtins | `services/src/airunner_services/llm/core/code_sandbox.py` |
| Built-in Tools | `services/src/airunner_services/llm/tools/`, `tools/web_tools.py` |
| Tool Manager Helpers | `services/src/airunner_services/llm/managers/tools/` |
| Custom Tool Model | `services/src/airunner_services/database/models/llm_tool.py` |
| Workflow State, Tools, Prompts | `services/src/airunner_services/llm/agents/workflow_state.py`, `workflow_tools.py`, `workflow_prompts.py` |
| Expert Agents & Registry | `services/src/airunner_services/agents/` |
| Agent Runtime Records | `services/src/airunner_services/agents/runtime/` |

## See Also

- [Tools](Tools.md) - Built-in tool reference
- [Agents](Agents.md) - Expert agent registry and persistence
- [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md) - Per-request category selection
- [Workflows](Workflows.md) - Workflow manager and tools
- [Architecture](Architecture.md) - System architecture
