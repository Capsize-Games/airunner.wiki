# Eval Test Alignment with LangSmith Best Practices

> Historical analysis from the former in-tree eval era. Current eval harness and commands are documented in `docs/agent-eval-tests.md`; the daemon-backed suite formerly at `services/tests/eval/` now lives in the external `airunner-eval` repo.

## Executive Summary

The former in-tree eval cases followed the LangSmith pattern correctly for basic tool evaluation: real daemon-backed execution, external dependencies isolated, response-quality plus tool-triggering assertions.

The gap from the LangSmith guide was trajectory evaluation (path tracking through nodes/tools) and single-step component isolation. Those utilities do not exist in the current `services/` tree (no `trajectory_evaluator.py` / `tracking.py`; only an `enable_trajectory_logging` settings column), so this remains a proposal gap, not a current capability.

## Current Eval Tests — Compliance Check (historical, now external)

### What the pattern got right

1. **Real daemon-backed execution** — each case started a headless daemon and posted to `/llm/generate` (current harness: `services/tests/llm_functional_support.py` `started_daemon()`), rather than mocking the LLM.

2. **External dependencies isolated** — DB/session and HTTP/file side effects were scoped via deterministic env overrides.

3. **Response quality checked** — assertions verified the final message contained expected information, not merely that a response arrived.

4. **Tool triggering verified** — tests checked that expected tools were called, confirming the model knew when to call them.

5. **Error handling** — missing-data cases asserted graceful responses (e.g. not-found wording) rather than crashes.

6. **Multiple phrasings** — variation prompts checked robustness across expressions.

### Gaps vs. the LangSmith guide

#### 1. Trajectory Evaluation (not present)

LangSmith tracks the path through nodes/tools via streaming events and scores expected vs. actual sequences (partial credit). The former cases checked only final responses and tool presence.

The proposed helpers sometimes referenced in wiki pages (`track_trajectory()`, `trajectory_subsequence()`) are not implemented in the current tree.

#### 2. Single-Step Evaluation (not present)

No isolated component tests for intent classification or individual nodes exist in the current tree. The current `WorkflowManager` (`services/src/airunner_services/llm/workflow_manager.py`) is a single LangGraph workflow with no intent-router node.

#### 3. Trajectory Datasets (not present)

No expected-trajectory datasets exist in the current tree.

## Alignment Assessment (historical)

- Final-response evaluation: aligned (real daemon, isolated side effects, quality + triggering checks).
- Trajectory evaluation: not implemented.
- Single-step evaluation: not implemented.

## Recommendations (historical proposal, unchanged by current code)

If trajectory evaluation is reintroduced in the external repo, keep it additive: track node/tool sequences during execution, compare against expected sequences with subsequence scoring (allowing extra steps), and keep existing response-quality assertions. Validate in the external `airunner-eval` repo; there is no trajectory harness to update in `services/` today.

## Conclusion

The former suite's final-response / tool-triggering pattern was sound and is preserved in the external harness. Trajectory and single-step evaluation were identified as enhancement gaps and remain unimplemented in the current tree. See `docs/agent-eval-tests.md` for the current methods and per-suite coverage.
