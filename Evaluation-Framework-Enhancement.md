# Evaluation Framework Enhancement — Historical Proposal

## Status

Historical proposal. The eval suite it describes was the former in-tree `services/tests/eval/` suite, now removed in-tree (2026-09-17) and hosted in the external `airunner-eval` repo. None of the proposed trajectory helpers exist in the current `services/` tree. Current eval methods are in `docs/agent-eval-tests.md`.

## What Existed Then

- Basic daemon-backed eval cases checking tool triggering plus response content (now external).
- Pattern compliance via `started_daemon()` and deterministic env overrides (current harness: `services/tests/llm_functional_support.py`).

## What Was Proposed (not implemented)

1. Trajectory tracking helpers (`trajectory_evaluator.py`, `tracking.py`) with subsequence scoring — not present in `services/`.
2. Expected-trajectory datasets — not present.
3. Intent-classification single-step evals — no intent-router node exists in the current single LangGraph workflow (`services/src/airunner_services/llm/workflow_manager.py`).
4. Mode-specific eval datasets for a parent+subgraph graph — no such graph exists in the current tree.

## Current Tooling (for context)

If trajectory evaluation is revived, it belongs in the external `airunner-eval` repo (or a new service-owned utility). Current in-tree tooling is:

- Tool registry: `services/src/airunner_services/llm/core/tool_registry.py`
- Tool manager: `services/src/airunner_services/llm/tool_manager.py`
- Tool filtering: `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`
- Workflow: `services/src/airunner_services/llm/workflow_manager.py`
- Checkpointing: `services/src/airunner_services/llm/managers/database_checkpoint_saver.py`

The conceptual subsequence-scoring idea (flexible matching with partial credit, allowing extra steps) remains a reasonable design pattern, but no implementation is available to reference.

## Current Eval Coverage

See `docs/agent-eval-tests.md` for the maintained coverage matrix: flow, mood, response, forced-tool, tool-selection, and attached-document suites over `qwen3.5-9b` and `gpt-oss-20b`, with per-suite pytest commands.

## Notes

- Existing eval cases remain valid for checking tool triggering plus response quality.
- Trajectory validation would be additive rather than a replacement.
- Mode routing via intent classification is not implemented; per-request tool selection uses `tool_categories` / `auto_select` / `force_tool` in `tool_filtering_mixin.py`.
