# Mode-Based Architecture - Usage Examples (Retired)

> **Status:** Every example on this page used
> `WorkflowManager(use_mode_routing=True)` and the `ModeRouter`, `IntentMode`,
> `AuthorAgent`, `CodeAgent`, `ResearchAgent`, `QAAgent`, and
> `ParentGraphBuilder` machinery. **None of those exist in the current code.**
> The examples below are replaced by the current mechanisms so this page
> does not mislead new consumers. The original mode examples were never
> implemented and are not reproduced.

## What does not exist

- `WorkflowManager(use_mode_routing=..., mode_override=...)` and its
  `process()` / `build_workflow()` entry points. The current
  `WorkflowManager` (`services/src/airunner_services/llm/workflow_manager.py`)
  takes `(system_prompt, chat_model, tools=None, max_history_tokens=8000,
  conversation_id, llm_settings, chatbot, event_sink, signal_emitter)`.
- `mode_router.py`, `parent_graph_builder.py`, and LangGraph subgraph
  agents (`AuthorAgent`, `CodeAgent`, `ResearchAgent`, `QAAgent`) under
  `airunner.components.llm.agents`, whose import paths no longer resolve.
- Per-mode tool sets (4/6/5/6 tools), per-mode state schemas
  (`writing_style`, `programming_language`, etc.), `GENERAL` fallback
  subgraph, trajectory tracking (`track_trajectory_sync`), and intent
  classification with confidence thresholds. The service has one workflow
  graph; there is nothing to track a trajectory through or a mode to
  persist across turns.
- Any `AIRUNNER_MODE_ROUTING` environment variable or GUI mode override.

## Current usage: tool categories per request

AI Runner is a headless daemon consumed over HTTP/WebSocket. Tool
availability is controlled per request, not by a mode switch:

- **Auto:** omit `tool_categories` — the service picks categories via
  heuristics (datetime, greeting, search-trigger) plus the active chat model
  as classifier (`ToolClassificationMixin._classify_prompt_for_tools`).
- **None:** send `[]` (adds `knowledge` back except for greetings/raw mode).
- **Explicit:** send a `ToolCategory` list (author, code, research, qa,
  chat, image, system, file, math, conversation, mood, analysis, workflow,
  generation, project, knowledge; legacy search, rag, user). `knowledge`
  is always included in non-empty selections.
- **One tool:** set `force_tool` to restrict the request to a single tool.

See [[Auto-Mode-Tool-Classification]] for the full semantics and fallback
broad set (`search`, `knowledge`, `system`, `math`) when classification is
unavailable.

## Current usage: expert agents

Delegation to specialized agents uses keyword-scored routing, not intent
classification to a mode:

```python
from airunner_services.agents.agent_registry import AgentRegistry
from airunner_services.agents.agent_router import AgentRouter

router = AgentRouter(AgentRegistry())
result = await router.route_task("Write a blog post about type hints")
# Keyword-scored against registered ExpertAgent capabilities
# (CreativeExpertAgent, ResearchExpertAgent, ...).
```

Expert capabilities are registered with keywords and priorities on
`ExpertAgent` subclasses (`agents/expert_agent.py`); available experts
live under `agents/expert_agents/` and starter prompts in
`agents/templates.py`.

## Troubleshooting (current system)

- **Wrong tools selected** — the heuristics or classifier reply chose a
  different set. Override with an explicit `tool_categories` list or
  `force_tool` for the request.
- **Agent lacks a tool** — check the tool's `ToolCategory` in
  `llm/core/tool_registry.py`; deferred tools require
  `include_deferred=True` when fetched by category.
- **Slower responses** — auto-selection adds at most one classifier call;
  an explicit category list skips it entirely.

## Related Documentation

- [[Mode-Based-Architecture]] - Category organization and retirement note
- [[Mode-Based-Agent-Architecture]] - Retired LangGraph parent-graph plan
- [[Auto-Mode-Tool-Classification]] - Per-request category selection
- [[Architecture]] - Daemon and API layout

## References (current code)

- **Workflow:** `services/src/airunner_services/llm/workflow_manager.py`
- **Tool selection:** `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`, `tool_classification_mixin.py`
- **Tool registry:** `services/src/airunner_services/llm/core/tool_registry.py`
- **Expert agents:** `services/src/airunner_services/agents/`
