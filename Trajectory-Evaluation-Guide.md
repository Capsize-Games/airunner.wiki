# Trajectory Evaluation Guide (Historical — Not Implemented)

## Status

**This guide describes a proposed capability that does not exist in the current tree.** The utilities it names (`airunner.components.eval.utils.tracking.track_trajectory_sync`, `trajectory_evaluator.py`) have no implementation in `services/src/airunner_services/`. Search finds only the `enable_trajectory_logging` settings column. The eval suite it references (`services/tests/eval/`) was removed in-tree on 2026-09-17 and moved to the external `airunner-eval` repo. Current eval methods are in `docs/agent-eval-tests.md`.

The concept below is kept for historical context only. Do not import or depend on `track_trajectory`, `trajectory_subsequence`, or related names against current code.

## Concept (proposal)

Trajectory evaluation measures **how** an agent arrives at an answer (node/tool execution path), not just whether the final answer is correct. Benefits would include partial credit for correct intermediate steps, efficiency detection (redundant tool calls), and path validation.

If implemented, it would track node visits (`__start__` / `agent` / `tools` / `__end__` and any future mode nodes) and tool call sequences, then score expected-vs-actual paths with flexible matching (subsequence allowing extra steps) for most tests, exact matching only for deterministic workflows.

## Current Agent Path (for context)

Current execution is a single LangGraph workflow (`WorkflowManager` in `services/src/airunner_services/llm/workflow_manager.py`) with per-request tool filtering (`tool_categories`, `auto_select`, `force_tool` in `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`) and checkpointing (`DatabaseCheckpointSaver`). There is no intent-classifier, mode-router, or parent+subgraph graph in the current code.

Tool categories are defined in `services/src/airunner_services/llm/core/tool_registry.py` (`ToolCategory` enum); tools live in `services/src/airunner_services/llm/tools/`.

## How Current Eval Cases Assert (per `docs/agent-eval-tests.md`)

External cases boot a real headless daemon (`started_daemon()` in `services/tests/llm_functional_support.py`), post to `/llm/generate`, and assert on:

- Visible reply text
- Tool names in the payload or daemon log
- Daemon-log side effects (mood, retrieved document evidence)
- LLM-as-judge scores (judged response cases)

Prefer deterministic surfaces (no-argument / return-direct tools). For local GGUF models, selection assertions use payload/log inspection with message-text fallback parsing rather than final-answer wording.

## Best Practices (if revived)

1. Prefer flexible subsequence matching over exact matching; exact paths are brittle.
2. Test tool presence by category/substring rather than exact names, where possible.
3. Provide helpful assertion messages showing expected vs. actual tools/trajectory.
4. Cover both success and error paths.

## Troubleshooting (general)

- Empty tool lists usually mean the prompt did not trigger a tool, or categories did not match the registered tools. Make the prompt explicit and check registered categories.
- Some models emit pseudo tool calls as message text rather than native calls; rely on payload/log inspection plus fallback parsing.
- Response assertions should handle both string and `{"text": ...}` shapes when a helper returns either.
