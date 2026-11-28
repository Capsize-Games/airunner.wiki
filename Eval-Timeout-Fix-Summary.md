# Eval Test Timeout Fix — Historical Summary

## Status

Historical note. The timeouts described here date from the former in-tree eval suite (`src/airunner/components/eval/tests/`), which was removed in-tree on 2026-09-17 (issue #2194) and moved to the external `airunner-eval` repo. The in-tree CI (`.github/workflows/eval-tests.yml`, Hybrid Runtime CI) no longer runs those 120 eval tests. Current eval methods are documented in `docs/agent-eval-tests.md`.

## Problem (historical)

88 of 120 eval tests were timing out at 60–900 seconds when using the `tool_categories` parameter.

## Root Causes Identified

### 1. Missing Category Aliases

**Issue:** Tests used category names that did not resolve to `ToolCategory` enum values, so tool filtering returned empty lists and the LangGraph workflow hung waiting for tools.

### 2. Missing Tool Attributes

**Issue:** Tools returned by the tool lookup lacked required `.name`, `.description`, `.return_direct` attributes, so LangChain's `bind_tools()` failed silently.

## Fixes (current locations)

### Fix #1: Category Aliasing

Current code: `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`

```python
CATEGORY_ALIASES = {
    "user_data": "knowledge",
    "agent": "system",
    "agents": "system",
    "memory": "knowledge",
}
```

Note: This replaced an earlier alias map (`user_data` → `system`, `knowledge` → `rag`). Current mapping reflects that `user_data_tools.py` tools are registered as `ToolCategory.KNOWLEDGE` and agent/system tools are `ToolCategory.SYSTEM` (see `services/src/airunner_services/llm/tools/user_data_tools.py` and `services/src/airunner_services/llm/core/tool_registry.py`).

### Fix #2: Tool Attribute Assignment

Current code: `services/src/airunner_services/llm/tool_manager.py`

`_get_tool_by_name()` wraps the registry entry with `_wrap_tool_with_dependencies()` and sets `.name`, `.description`, `.return_direct` (and `.category`) before returning the tool.

## Results (historical, pre-removal)

- User data, knowledge, RAG, agent, and calendar eval cases that previously timed out at 60s completed in roughly 10–22 seconds after the fixes.
- Mode cases previously timing out at 900s were reported as likely fixed.

These timings are historical observations from the removed in-tree suite, not current CI behavior.

## Verification Commands (historical)

The former verification commands targeted `src/airunner/components/eval/tests/test_*_tool_eval.py`, which no longer exists in-tree. Current eval runs use the external harness:

```bash
AIRUNNER_TEST_NO_GUI_LAUNCH=1 ./venv/bin/python -m pytest services/tests/eval --tb=short -ra
# (run from the airunner-eval checkout; see docs/agent-eval-tests.md)
python scripts/run_tests.py --eval   # prints the external-repo pointer
```

## Remaining Issue (historical): ReAct Text Format

Some local models emit tool calls as ReAct text (`Action: ...`) rather than native function calls. Test assertions that expected executed tools then saw empty tool lists.

Current note only: external eval cases should assert on payload tool names and daemon-log signals where relevant, with message-text fallback parsing for models that emit pseudo-calls (see `docs/agent-eval-tests.md`).

## Files (current equivalents)

1. `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py` — `CATEGORY_ALIASES` and `_normalize_tool_categories()` / `_apply_tool_filter()`
2. `services/src/airunner_services/llm/tool_manager.py` — `_get_tool_by_name()` attribute assignment via `_wrap_tool_with_dependencies()`
3. `docs/agent-eval-tests.md` — current eval harness and tool inventory
