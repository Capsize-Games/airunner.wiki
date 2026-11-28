# Auto Mode Intelligent Tool Classification

> **Scope note:** AI Runner is a headless daemon with HTTP/WebSocket APIs.
> There is no desktop GUI or chat dropdown. This document describes the
> per-request tool selection behavior used by the service.

## Overview

When a caller omits `tool_categories` from an LLM request, the service selects
tool categories automatically instead of binding every registered tool. The
classifier combines fast request-local heuristics with an LLM-based
classification step. It cannot be tuned through a UI; selection is driven by
the request fields described below.

## How It Works

### Request semantics

Tool selection is planned per request from `LLMRequest.tool_categories`
(see `services/src/airunner_services/llm/managers/request_preparation.py` and
`services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`):

| Value | Behavior |
|---|---|
| omitted / `None` (via the LLM request path) | Auto-select categories for this prompt (see below) |
| `[]` | No tools, except the `knowledge` category which is always included unless the prompt is a greeting/simple prompt or raw mode is on |
| `["search", "math"]` (explicit list) | Only those categories, plus the always-included `knowledge` category |
| `force_tool` set | Restricts the toolset to that one tool |

When no `LLMRequest` is present at all, no filtering is applied and all tools
are used. The `APPLICATION_COMMAND` action also returns all tools
(`services/src/airunner_services/llm/tool_manager.py`).

### Auto-selection flow

The auto path is implemented by
`ToolFilteringMixin._auto_select_tool_categories()`
(`services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`):

1. **Direct datetime route** — prompts like "what time is it" or "what's the
   date" resolve to the `system` category and force `get_current_datetime`.
2. **Greeting / simple-prompt short-circuit** — greetings and casual prompts
   (for example "hello", "how are you?", "tell me a joke") and constrained
   "reply with one digit" style prompts select no categories.
3. **Search trigger** — prompts containing search keywords (for example
   "search", "look up", "web", "latest") select the `search` category.
4. **LLM classification** — otherwise
   `ToolClassificationMixin._classify_prompt_for_tools()`
   (`services/src/airunner_services/llm/managers/mixins/tool_classification_mixin.py`)
   asks the active chat model to reply with comma-separated category names or
   `none`. The reply is parsed against the available categories; when no
   valid category parses, the service falls back to `search`. When
   classification is unavailable (for example no model is configured), the
   fallback is a broad set: `search`, `knowledge`, `system`, `math`.

The `knowledge` category is always added to non-empty explicit and
auto-selected lists (`ALWAYS_INCLUDE_CATEGORIES` in the filtering mixin).

## Tool Categories

Categories live in `ToolCategory`
(`services/src/airunner_services/llm/core/tool_registry.py`):

- Mode-oriented: `author`, `code`, `research`, `qa`
- General: `chat`, `image`, `system`, `file`, `math`, `conversation`,
  `mood`, `analysis`, `workflow`, `generation`, `project`, `knowledge`
- Legacy (still accepted): `search`, `rag`, `user`

The `search` and `rag` categories remain in use for web/RAG tools; the
registry docstring marks them as legacy, but the code still routes them.

## Usage

### Via the service API

HTTP clients choose tools by sending (or omitting) request fields on the LLM
endpoints under `services/src/airunner_services/api/routes/`. Omitting the
category field triggers auto-selection; sending `[]` disables tools (subject
to the always-included `knowledge` rule above); sending an explicit list
restricts tools to those categories.

Programmatic use constructs an `LLMRequest`
(`services/src/airunner_services/llm/llm_request.py`) with the desired fields
and passes it through the request handling path.

### For developers

- Register a tool with `@tool(category=ToolCategory.X)` so it is discoverable
  by the classifier's available-category list.
- The classifier prompt lists every value of `ToolCategory`, so new
  categories are automatically available for selection. Whether a prompt
  maps to them depends on the model reply and the heuristic triggers above.
- Tool selection status is emitted as `tool_analyzer` workflow events while
  the auto path runs, so consumers of the stream can observe
  starting/completed selection updates.
- Debugging: the service logs the classifier reply and the selected
  categories (`"LLM classification response: ..."` and
  `"Auto mode (LLM): Selected ..."`) in `ToolClassificationMixin`. There is
  no standalone classifier module to call directly.

## Troubleshooting

- **Too few tools selected** — the heuristics or the LLM reply chose no
  categories. Send an explicit `tool_categories` list, or set `force_tool`
  for one-call tools.
- **Tool "missing"** — check the tool's `ToolCategory` and whether it is
  defer-loaded: `ToolManager.get_tools_by_categories()` skips deferred tools
  unless `include_deferred=True`.
- **Classifier unavailable** — the service falls back to the broad set
  (`search`, `knowledge`, `system`, `math`). Ensure a chat model is loaded;
  the classification LLM is the active chat model.

## Related Documentation

- [[Mode-Based-Architecture]] - Tool category organization
- [[Tool-Agent-System]] - Tool registration and discovery
- [[Architecture]] - Daemon, API, and runtime layout
