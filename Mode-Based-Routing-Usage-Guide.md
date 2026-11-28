# Mode-Based Routing - Usage Guide (Retired)

> **Status:** This guide documented `WorkflowManager(use_mode_routing=True)`
> routing to Author / Code / Research / QA / General specialist agents.
> **That routing layer was never implemented and does not exist in the
> current code.** This page is retained to redirect readers to the two
> mechanisms that exist today. The per-mode examples have been removed
> rather than repeated, since the classes and entry points they used do
> not resolve.

## What does not exist

- `WorkflowManager(use_mode_routing=..., mode_override=...)`,
  `build_workflow()`, and `process(...)`. The current
  `WorkflowManager` (`services/src/airunner_services/llm/workflow_manager.py`)
  is `(system_prompt, chat_model, tools=None, max_history_tokens=8000,
  conversation_id, llm_settings, chatbot, event_sink, signal_emitter)`.
- `ModeRouter`, `classify_intent()`, `IntentMode`, and the parent-graph
  builder. Intent-confidence thresholds, multi-turn mode persistence,
  mode-switching detection, and trajectory metadata (`mode`, `confidence`,
  `reasoning`) have no implementation.
- Per-mode agent classes and per-mode tool menus (improve_writing,
  execute_python, synthesize_sources, verify_answer, etc. as mode-bound
  sets). Tools are registered by `ToolCategory`, not bound to agent
  classes. The old import paths (`airunner.components.llm.*`,
  `airunner.components.eval.*`) do not resolve.
- GUI settings (`llm.use_mode_routing`) and desktop integration. AI Runner
  is a headless daemon; consumers use HTTP/WebSocket APIs.

## What to do instead

### Per-request tool categories

Tool availability is selected per request in
`ToolFilteringMixin._build_tool_selection_plan()` /
`ToolClassificationMixin._auto_select_tool_categories()`:

- Omit `tool_categories` → auto-select (heuristics for datetime,
  greetings/simple prompts, and search triggers, then the active chat
  model classifying against every `ToolCategory` value).
- `[]` → no tools (plus always-included `knowledge` except when the
  prompt is a greeting/simple prompt or raw mode is enabled).
- Explicit list → only those categories plus `knowledge`.
- `force_tool` → a single tool.

Categories are defined in
`services/src/airunner_services/llm/core/tool_registry.py`: `author`,
`code`, `research`, `qa` (mode-oriented), `chat`, `image`, `system`,
`file`, `math`, `conversation`, `mood`, `analysis`, `workflow`,
`generation`, `project`, `knowledge` (general), and legacy `search`,
`rag`, `user`. Full behavior, fallbacks, and troubleshooting are in
[[Auto-Mode-Tool-Classification]].

### Expert agents

Specialized agents are keyword-scored `ExpertAgent` subclasses routed by
`AgentRouter.route_task()`, not LLM intent classification:

```python
from airunner_services.agents.agent_registry import AgentRegistry
from airunner_services.agents.agent_router import AgentRouter

router = AgentRouter(AgentRegistry())
await router.route_task("Debug the null handling in my Python script")
```

Registered experts (`CreativeExpertAgent`, `ResearchExpertAgent`) declare
capabilities with keywords and priorities; templates live in
`agents/templates.py`.

### Workflow

`WorkflowManager` exposes one compiled LangGraph workflow built internally
(`_build_and_compile_workflow()`), with `DatabaseCheckpointSaver`
persistence, `set_conversation_id()` for conversation scoping, and
token/thinking streaming callbacks. There is no mode to force, migrate,
or monitor.

## Retirement note

The mode router, its confidence-threshold behavior, per-mode state
schemas, trajectory tracking, and the gradual-rollout guidance in earlier
revisions were never built. They have been replaced by per-request
category filtering and the registry-based expert-agent router above.

## Further Reading

- [[Mode-Based-Agent-Architecture]] - Retired LangGraph parent-graph plan
- [[Auto-Mode-Tool-Classification]] - Per-request category selection
- [[Mode-Based-Architecture]] - Category organization
- [[Architecture]] - Daemon and API layout

## References (current code)

- **Workflow:** `services/src/airunner_services/llm/workflow_manager.py`
- **Tool selection:** `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`, `tool_classification_mixin.py`
- **Tool registry:** `services/src/airunner_services/llm/core/tool_registry.py`
- **Expert agents:** `services/src/airunner_services/agents/`
- **API:** `services/src/airunner_services/api/routes/`
