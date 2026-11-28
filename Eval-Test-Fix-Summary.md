# Eval Test Fix Summary (Historical)

**Date:** November 6, 2025
**Status:** Historical — the former in-tree eval suite has been removed and moved to the external `airunner-eval` repo (2026-09-17, issue #2194). See `docs/agent-eval-tests.md` for current methods.

---

## Problem Statement (historical)

88 of 120 eval tests were failing with timeout errors (60–900 seconds). Tests using the `tool_categories` parameter would hang waiting for LLM responses.

---

## Root Cause Analysis

### Issue 1: Missing Category Aliases

**Problem (historical):**

- Tests requested categories that did not exist in the `ToolCategory` enum
- `_normalize_tool_categories()` / `_apply_tool_filter()` failed to resolve them
- No tools were found, workflow rebuilt with 0 tools, generation hung

**Current code:**

`services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`:

```python
CATEGORY_ALIASES = {
    "user_data": "knowledge",
    "agent": "system",
    "agents": "system",
    "memory": "knowledge",
}
```

`user_data_tools.py` tools are `ToolCategory.KNOWLEDGE`; agent/system tools are `ToolCategory.SYSTEM` (see `services/src/airunner_services/llm/core/tool_registry.py`).

### Issue 2: Missing Tool Attributes

**Problem (historical):**

- Tool lookup returned raw functions without `.name`, `.description`, `.return_direct`
- LangChain `bind_tools()` requires those attributes and failed silently

**Current code:**

`services/src/airunner_services/llm/tool_manager.py` — `_get_tool_by_name()` wraps via `_wrap_tool_with_dependencies()` and sets `.name`, `.description`, `.return_direct`, and `.category`.

---

## Results (historical)

- Before: 88/120 tests timing out (60–900s).
- After: Tests completed in ~10–25 seconds and `tool_categories` filtering worked.

These results describe the removed in-tree suite, not current CI (Hybrid Runtime CI in `.github/workflows/eval-tests.yml`).

---

## Files Modified (current equivalents)

1. `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py` — `CATEGORY_ALIASES` in `_normalize_tool_categories()`
2. `services/src/airunner_services/llm/tool_manager.py` — `_get_tool_by_name()` attribute assignment
3. `docs/agent-eval-tests.md` — current harness documentation

---

## Remaining Issue (historical): ReAct Text-Based Tool Calling

Some local models emit tool calls as ReAct text rather than native function calls, with hallucinated `Observation:` lines. LangGraph sees no `tool_calls` and ends.

Current guidance (from `docs/agent-eval-tests.md`): assert on payload tool names and daemon-log signals where relevant, with message-text fallback parsing for models that emit pseudo-calls; prefer deterministic forced-tool cases.

---

## References (current paths)

- Tool registry: `services/src/airunner_services/llm/core/tool_registry.py`
- Tool manager: `services/src/airunner_services/llm/tool_manager.py`
- Tool filtering: `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`
- Workflow: `services/src/airunner_services/llm/workflow_manager.py`
- Eval docs: `docs/agent-eval-tests.md`
- External eval repo: https://github.com/Capsize-Games/airunner-eval
