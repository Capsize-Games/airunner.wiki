# Auto Mode Tool Classification

AI Runner runs a single LangGraph workflow (`WorkflowManager` in `services/src/airunner_services/llm/workflow_manager.py`) and limits tool availability per request rather than routing across separate mode subgraphs. When a caller omits `tool_categories` from an LLM request, the service selects tool categories automatically using request-local heuristics and the active chat model.

## Request Semantics

Tool selection is planned per request from `LLMRequest.tool_categories` (see `services/src/airunner_services/llm/managers/request_preparation.py` and `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`):

| Request value | Behavior |
|---|---|
| Omitted / `None` (with auto-select enabled) | Auto-select categories for the prompt (flow below) |
| `[]` | No tools, except `knowledge`, which is added unless the prompt is a greeting/simple prompt or raw mode is enabled |
| Explicit list (e.g. `["search", "math"]`) | Only those categories (after alias resolution), plus `knowledge` |
| `force_tool` set | Restricts the request to that single named tool |

When no `LLMRequest` is present, no filtering is applied and all tools are bound. The `APPLICATION_COMMAND` action also exposes all tools (`services/src/airunner_services/llm/tool_manager.py`).

### Category Aliases

`ToolFilteringMixin.CATEGORY_ALIASES` normalizes legacy or shorthand category names before filtering:

| Alias | Resolved category |
|---|---|
| `user_data` | `knowledge` |
| `memory` | `knowledge` |
| `agent` | `system` |
| `agents` | `system` |

## Auto-Selection Flow

`ToolFilteringMixin._auto_select_tool_categories()` routes prompts in order:

1. **Direct datetime route**: prompts asking for the current time or date select `system` and force `get_current_datetime`.
2. **Greeting and simple-prompt short-circuit**: greetings, casual small talk, and constrained reply prompts (such as single-digit reply instructions) select no categories.
3. **Search trigger**: prompts containing web-search keywords select the `search` category.
4. **LLM classification**: otherwise `ToolClassificationMixin._classify_prompt_for_tools()` (`services/src/airunner_services/llm/managers/mixins/tool_classification_mixin.py`) asks the active chat model to reply with comma-separated category names or `none`. If no valid category parses from the reply, the service defaults to `search`. If classification is unavailable (for example, no chat model is ready), it falls back to `["search", "knowledge", "system", "math"]`.

`ALWAYS_INCLUDE_CATEGORIES = {"knowledge"}` adds `knowledge` to non-empty explicit and auto-selected category sets.

## Tool Categories

Categories are defined in `ToolCategory` (`services/src/airunner_services/llm/core/tool_registry.py`):

- **Task-oriented**: `author`, `code`, `research`, `qa`
- **General**: `chat`, `image`, `system`, `file`, `math`, `conversation`, `mood`, `analysis`, `workflow`, `generation`, `project`, `knowledge`
- **Legacy (still routed)**: `search`, `rag`, `user`

`search` and `rag` remain actively used by web search and document RAG tools.

## Usage

### Via the Service API

HTTP and WebSocket callers control tool selection by omitting or setting `tool_categories` (or `force_tool`) on LLM requests routed through `services/src/airunner_services/api/routes/`. Programmatic callers construct an `LLMRequest` (`services/src/airunner_services/llm/llm_request.py`).

### For Developers

- Register tools with `@tool(category=ToolCategory.<NAME>)` so they appear in category lookups.
- The classifier prompt enumerates `ToolCategory` values automatically.
- Auto-selection emits `tool_analyzer` workflow events while running so stream consumers can observe selection progress.
- Classifier replies and chosen categories are logged by `ToolClassificationMixin` (`"LLM classification response: ..."` and `"Auto mode (LLM): Selected ..."`).

Note on retired mode routing: earlier designs proposed separate LangGraph subgraphs (`ModeRouter`, `ParentGraphBuilder`, per-mode agent classes, and `use_mode_routing` / `mode_override` columns). Those columns were dropped in Alembic revision `48b1c0d3e4f5_drop_retired_mode_routing_columns`, and per-request category filtering plus [Agents](Agents.md) (`AgentRegistry` / `AgentRouter`) handle specialization instead.

## Troubleshooting

- **Too few tools selected**: heuristics or the classifier returned no categories. Send an explicit `tool_categories` list or set `force_tool`.
- **Expected tool missing**: verify the tool's `ToolCategory` and whether `defer_loading=True` is set. `ToolManager.get_tools_by_categories()` skips deferred tools unless `include_deferred=True`.
- **Classifier unavailable**: the service falls back to `["search", "knowledge", "system", "math"]`. Ensure a chat model is loaded, because classification runs on the active chat model.

## Related Documentation

- [Tool & Agent System](Tool-Agent-System.md) - Tool registry, workflow state, and agent architecture
- [Tools](Tools.md) - Built-in tool inventory
- [Agents](Agents.md) - Keyword-scored expert agents
- [Architecture](Architecture.md) - Daemon, API, and runtime layout
