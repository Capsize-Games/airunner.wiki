# Mode-Based Architecture (Retired)

> **Status:** This page described a LangGraph intent-router design built
> around `ModeRouter`, `ParentGraphBuilder`, and `AuthorAgent` / `CodeAgent` /
> `ResearchAgent` / `QAAgent` subgraphs. **That implementation does not
> exist in the current code.** The service builds one LangGraph workflow
> (`WorkflowManager`) and filters tools by category per request. This page
> is retained for historical context; the current mechanisms are summarized
> at the end.

## What this page used to describe

The design routed every query through an LLM intent classifier
(`IntentMode.AUTHOR | CODE | RESEARCH | QA | GENERAL`), then executed a
specialized subgraph with a curated toolset and per-mode state
(`AuthorState`, `CodeState`, `ResearchState`, `QAState`). It assumed
`WorkflowManager(use_mode_routing=True)`, a `mode_override`, and
`manager.process(...)` entry points. None of those exist now:

- No `mode_router.py`, `parent_graph_builder.py`, or mode-specific agent
  classes exist under `services/src/airunner_services/`.
- `WorkflowManager.__init__` takes `(system_prompt, chat_model, tools=None,
  max_history_tokens=8000, conversation_id, llm_settings, chatbot,
  event_sink, signal_emitter)` — no routing flags and no `process()`.
- Old import paths (`airunner.components.llm.*`) do not resolve. The
  current roots are `airunner_services.llm.*` and
  `airunner_services.agents.*`.
- There is no intent confidence threshold, no per-mode LLM call for
  classification, and no `GENERAL` fallback subgraph. The general case is
  simply the single workflow with a broad category set.

## Tool organization still in effect

`ToolCategory` (`services/src/airunner_services/llm/core/tool_registry.py`)
defines the categories the design anticipated:

- **Mode-oriented:** `author`, `code`, `research`, `qa`
- **General:** `chat`, `image`, `system`, `file`, `math`, `conversation`,
  `mood`, `analysis`, `workflow`, `generation`, `project`, `knowledge`
- **Legacy (still accepted):** `search`, `rag`, `user`

Tools are registered with `@tool(category=ToolCategory.X)` and surfaced
per request through `ToolManager.get_tools_by_categories()` /
`ToolFilteringMixin` (see [[Auto-Mode-Tool-Classification]]). The `knowledge`
category is always included in non-empty selections, mirroring the old
cross-mode "available to all agents" idea without per-mode agent classes.

## Current equivalents

- **Per-request category filtering** replaces mode routing: omit
  `tool_categories` to auto-select, send `[]` for no tools, or send an
  explicit list. Category selection uses heuristics (datetime, greeting,
  simple-prompt, search-trigger) plus the active chat model as classifier.
- **Expert agents** (`services/src/airunner_services/agents/`) replace the
  subgraph agents: `ExpertAgent` + `AgentRegistry` + `AgentRouter`
  (`route_task`), with built-in `CreativeExpertAgent` and
  `ResearchExpertAgent` and templates in `agents/templates.py`. Routing is
  keyword scoring, not LLM intent classification.
- **One workflow** (`WorkflowManager`) replaces the parent graph. History
  and checkpointing are handled by `DatabaseCheckpointSaver`; streamed
  output uses token/thinking callbacks.

## Retirement note

The per-mode subgraphs, their state schemas and tool lists, the
classification-confidence behavior, and the 105-test trajectory suite
described in earlier revisions were never implemented and have been retired.
AI Runner is a headless daemon; consumers reach it over HTTP/WebSocket APIs
and there is no desktop UI to show a current mode.

## References (current code)

- **Workflow:** `services/src/airunner_services/llm/workflow_manager.py`
- **Tool filtering/classification:** `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`, `tool_classification_mixin.py`
- **Tool registry:** `services/src/airunner_services/llm/core/tool_registry.py`
- **Expert agents:** `services/src/airunner_services/agents/`
- **API surface:** `services/src/airunner_services/api/routes/`
