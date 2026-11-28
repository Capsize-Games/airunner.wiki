# Mode-Based Agent Architecture (Retired)

> **Status:** This page described a proposed LangGraph parent-graph design
> (`ModeRouter`, `ParentGraphBuilder`, and `AuthorAgent` / `CodeAgent` /
> `ResearchAgent` / `QAAgent` subgraphs built under
> `airunner.components.llm.agents`). **That implementation does not exist in
> the current code and must not be used as a guide.** The mode-oriented
> *tool categories* described below still exist; the LangGraph routing
> machinery does not. See the retirement notes at the end of this page for
> what the service implements today.

## What this page used to describe

The page was a LangSmith-inspired plan: an intent classifier routing user
queries to specialized LangGraph subgraphs (author, code, research, QA,
general), each with its own curated toolset, plus trajectory evaluation for
mode switching. It was written against the desktop-era
`airunner.components.llm` layout and assumed `WorkflowManager(use_mode_routing=True)`
with a `mode_override` parameter.

None of those pieces were built as described:

- There is no `mode_router.py`, no `parent_graph_builder.py`, and no
  `AuthorAgent`, `CodeAgent`, `ResearchAgent`, or `QAAgent` class anywhere
  under `services/src/airunner_services/`.
- `WorkflowManager`
  (`services/src/airunner_services/llm/workflow_manager.py`) takes
  `(system_prompt, chat_model, tools=None, max_history_tokens=8000,
  conversation_id, llm_settings, chatbot, event_sink, signal_emitter)`.
  It has no `use_mode_routing`, no `mode_override`, and no `process()` or
  `build_workflow()` entry point.
- The old import paths (`airunner.components.llm.*`) no longer resolve. The
  service code lives under `airunner_services.*`.

## What the current code implements instead

### Tool categories (concept kept)

`ToolCategory` (`services/src/airunner_services/llm/core/tool_registry.py`)
still defines the mode-oriented categories the plan anticipated:

- **Mode-oriented:** `author`, `code`, `research`, `qa`
- **General:** `chat`, `image`, `system`, `file`, `math`, `conversation`,
  `mood`, `analysis`, `workflow`, `generation`, `project`, `knowledge`
- **Legacy (still accepted):** `search`, `rag`, `user`

Tools are registered per category, and each request is filtered to a subset
of categories by `ToolFilteringMixin._build_tool_selection_plan()` /
`ToolClassificationMixin` (see [[Auto-Mode-Tool-Classification]]). Tool
categories, not subgraphs, are what limits the tools a request can see; there
is no per-mode subgraph, state schema, or confidence-threshold router.

### Expert agents (current equivalent of specialized agents)

Specialized behavior is implemented as keyword-scored expert agents, not
LangGraph subgraphs:

- `ExpertAgent` (abstract base), `AgentCapability`, and `AgentRegistry`
  (`services/src/airunner_services/agents/expert_agent.py` and
  `agent_registry.py`) describe what an agent can do and which agents are
  available.
- `AgentRouter.route_task()` (`agents/agent_router.py`) scores registered
  agents against a task and executes the best match asynchronously with a
  per-agent timeout. It supports single- or multi-agent routing.
- Built-in experts are `CreativeExpertAgent` and `ResearchExpertAgent`
  (`agents/expert_agents/`). Starter configurations live in
  `AGENT_TEMPLATES` (`agents/templates.py`).

### LLM workflow (single graph)

`WorkflowManager` is one LangGraph workflow (model → tools → model) with
database checkpointing (`DatabaseCheckpointSaver`). There is no parent graph
and no mode switch mid-workflow; tool filtering per request replaces
mode-based tool isolation.

## Retirement note

This page is retained for historical context only. The LangGraph
parent-graph plan, its phase breakdown, eval trajectory framework, and GUI
integration steps were never implemented and have been superseded by the
category-filtered single workflow plus the `AgentRegistry`/`AgentRouter`
expert-agent system described above. Consumers use the service over
HTTP/WebSocket APIs; there is no desktop GUI to integrate with.

## Related Documentation

- [[Auto-Mode-Tool-Classification]] - How tool categories are selected per request
- [[Mode-Based-Architecture]] - Current category organization (also retired where it describes the old router)
- [[Tool-Agent-System]] - Tool registration and expert agents
- [[Architecture]] - Daemon and API layout
