# Mode-Based Architecture - Quick Start (Retired)

> **Status:** The quick start on this page used
> `WorkflowManager(use_mode_routing=True)`, `ModeRouter`, and
> `IntentMode` overrides. **None of those exist in the current code.**
> This page is retained only to redirect readers to the two mechanisms
> that actually exist today: per-request tool-category selection and the
> expert-agent router. The replacement quick start is below.

## Why this quick start was retired

- `WorkflowManager.__init__` takes `(system_prompt, chat_model, tools=None,
  max_history_tokens=8000, ...)` — there is no `use_mode_routing` or
  `mode_override` parameter, and no `process()` method.
- There is no `ModeRouter` class, no `IntentMode` enum, and no
  `classify_intent()` anywhere under `services/src/airunner_services/`.
- The old import path `airunner.components.llm.managers.workflow_manager`
  does not resolve. The current module is
  `airunner_services.llm.workflow_manager`.
- AI Runner is a headless daemon. There is no desktop chat UI and no
  dropdown to set a mode in.

## Current quick start: tool categories per request

The supported way to limit what tools a request can use is the
`tool_categories` field processed by `ToolFilteringMixin`
(`services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`)
and `ToolClassificationMixin`
(`services/src/airunner_services/llm/managers/mixins/tool_classification_mixin.py`):

- **Omit the field** (`None` through the LLM request path): categories are
  auto-selected for the prompt — datetime/greeting/search heuristics first,
  then the active chat model as classifier.
- **Send `[]`:** no tools (plus the always-included `knowledge` category,
  except for greetings and raw mode).
- **Send `["code"]` (or any explicit list):** only those categories, plus
  `knowledge`. Categories are the `ToolCategory` values in
  `services/src/airunner_services/llm/core/tool_registry.py`
  (`author`, `code`, `research`, `qa`, `chat`, `image`, `system`, `file`,
  `math`, `conversation`, `mood`, `analysis`, `workflow`, `generation`,
  `project`, `knowledge`, plus legacy `search`, `rag`, `user`).
- **`force_tool`:** restrict the request to a single named tool.

Consumers in other applications use these fields through the HTTP/WebSocket
LLM endpoints under `services/src/airunner_services/api/routes/`, not via a
desktop widget.

## Current quick start: expert agents

For task-level delegation, use the registry/router instead of mode agents
(`services/src/airunner_services/agents/`):

```python
from airunner_services.agents.agent_registry import AgentRegistry
from airunner_services.agents.agent_router import AgentRouter

registry = AgentRegistry()
router = AgentRouter(registry)
result = await router.route_task("Research the benefits of functional programming")
# {"success": ..., "result": ..., "agents_used": [...], "scores": {...}}
```

`ExpertAgent` subclasses register capabilities with keywords and priorities;
`AgentRouter` scores them per task. Built-in experts are
`CreativeExpertAgent` and `ResearchExpertAgent` (`agents/expert_agents/`);
starter configurations are in `AGENT_TEMPLATES` (`agents/templates.py`).

## What to read instead

- [[Auto-Mode-Tool-Classification]] - Auto tool selection in detail
- [[Mode-Based-Architecture]] - Category organization and retirement note
- [[Architecture]] - Daemon and API layout for the headless service

## References (current code)

- **Workflow:** `services/src/airunner_services/llm/workflow_manager.py`
- **Tool selection plan:** `services/src/airunner_services/llm/managers/tool_selection_plan.py`, `mixins/tool_filtering_mixin.py`, `mixins/tool_classification_mixin.py`
- **Expert agents:** `services/src/airunner_services/agents/agent_registry.py`, `agent_router.py`
