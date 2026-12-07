# Workflows

AI Runner workflows run inside the headless service via LangGraph agent execution. The former nodegraph editor and JSON workflow templates were retired and their schema was removed by migration (`remove_nodegraph_schema`).

## Workflow Architecture

Two service components cooperate to manage multi-step execution:

1. **`WorkflowManager`** (`services/src/airunner_services/llm/workflow_manager.py`): compiles and runs the LangGraph workflow, composing tool management, tool execution, prompt assembly, node execution, streaming callbacks, and database checkpointing (`DatabaseCheckpointSaver`).
2. **Workflow tools** (`services/src/airunner_services/llm/agents/workflow_tools.py`): `@tool`-registered functions backed by `WorkflowState` (`services/src/airunner_services/llm/agents/workflow_state.py`). Active `WorkflowType` values are `RESEARCH`, `WRITING`, `MATH`, `DYNAMIC`, and `SIMPLE` (`CODING` remains only as a compatibility enum value and is rejected by `start_workflow`).

## Workflow Tools

| Tool | Purpose |
|---|---|
| `start_workflow` | Start a predefined workflow (`research`, `writing`, `math`, or `simple`) |
| `create_custom_workflow` | Create a dynamic workflow with custom phases at runtime |
| `get_workflow_status` | Return the active workflow, phase, and TODO progress |
| `transition_phase` | Move the active workflow to the next phase |
| `add_todo_item` | Add a TODO item to the workflow |
| `start_todo_item` | Mark a TODO item in progress |
| `complete_todo_item` | Mark a TODO item completed with a summary |
| `list_todos` | List all workflow TODO items |
| `store_artifact` | Store a named workflow artifact |
| `retrieve_artifact` | Retrieve a stored workflow artifact |

These tools are registered under `ToolCategory.WORKFLOW`.

## See Also

- [Tool & Agent System](Tool-Agent-System.md) - Full workflow state machine and tool registry details
- [Tools](Tools.md) - Built-in tool inventory
- [Agents](Agents.md) - Expert agent registry and router
- [RAG Search](Rag-Search.md) - Document retrieval for research workflows
