# Workflows

AI Runner workflows run inside the headless service as LangGraph agent execution. The former nodegraph system and its JSON templates are retired.

## Retired: nodegraph templates

AI Runner previously had a nodegraph system with workflow templates (`rag_workflow.json`, `agent_loop_workflow.json`, `cot_workflow.json`, `doc_processing_workflow.json`) loaded through `airunner.components.nodegraph.template_manager.TemplateManager` and stored under `~/.local/share/airunner/workflows/templates/`. That system is removed:

- Database migrations mark nodegraph schema as retired and remove it (`remove_nodegraph_schema`; other workflow migrations are kept for continuity only).
- There is no `TemplateManager`, no templates directory, and no nodegraph editor in `services/src/airunner_services/`.

Do not use nodegraph template files or `TemplateManager`. Use the workflow tools below instead.

## Current workflow system

The service has two cooperating pieces:

1. **`WorkflowManager`** in `services/src/airunner_services/llm/workflow_manager.py` — a LangGraph-based manager for agent execution. It composes tool management, tool execution, workflow building, system prompts, node functions, and streaming behavior, and checkpoints state with `DatabaseCheckpointSaver`.
2. **Workflow management tools** in `services/src/airunner_services/llm/agents/workflow_tools.py` — LLM tools (registered via the `@tool` decorator) that let the model select and track structured workflows. They integrate with `WorkflowState` and `WorkflowType` (`CODING`, `RESEARCH`, `WRITING`, `DYNAMIC`).

## Workflow tools

| Tool | Purpose |
|---|---|
| `start_workflow` | Start a predefined workflow (`research`, `writing`, `math`, or `simple`) for a multi-step task. |
| `create_custom_workflow` | Create a dynamic workflow at runtime. |
| `get_workflow_status` | Report the current workflow status. |
| `transition_phase` | Move the workflow between phases. |
| `add_todo_item` | Add a task item to the workflow. |
| `start_todo_item` | Mark a task item started. |
| `complete_todo_item` | Mark a task item complete. |
| `list_todos` | List workflow task items. |
| `store_artifact` | Store a workflow artifact. |
| `retrieve_artifact` | Retrieve a stored artifact. |

These tools are registered in `ToolCategory.WORKFLOW` and are auto-loaded with the other built-in tools when `airunner_services.llm.tools` is imported.

## Related concepts

- **Tools:** [Tools](Tools.md) — how tools are registered and discovered.
- **Agents:** [Agents](Agents.md) — the agent system that uses workflows.
- **RAG Search:** [Rag-Search.md](Rag-Search.md) — document retrieval for research workflows.
