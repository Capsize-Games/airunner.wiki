# Evaluation and Testing Strategy

AI Runner splits testing between a fast in-tree service test suite (`services/tests/`) and an external daemon-backed LLM evaluation repository ([`Capsize-Games/airunner-eval`](https://github.com/Capsize-Games/airunner-eval)).

The daemon-backed agent evaluation suite formerly under `services/tests/eval/` was moved out of this repository on 2026-09-17 (issue #2194) into `Capsize-Games/airunner-eval`. Running `python scripts/run_tests.py --eval` prints a pointer to that repository rather than executing local evals. The in-tree reference for the external harness is [`docs/agent-eval-tests.md`](https://github.com/Capsize-Games/airunner/blob/master/docs/agent-eval-tests.md).

## In-Tree Service Tests

In-tree unit, contract, and runtime smoke tests live in a flat layout under `services/tests/` (`testpaths = ["services/tests"]` in root `pyproject.toml`). They test individual modules, API contracts, safety boundaries, migrations, and runtime smoke paths using doubles or isolated fixtures.

Common commands:

```bash
# Fast unit suite
.venv/bin/python scripts/run_tests.py --unit
.venv/bin/python scripts/run_tests.py --unit -v

# Component slice (matches test_<prefix>*.py: llm, art, tts, stt, daemon, release)
.venv/bin/python scripts/run_tests.py --component llm

# Runtime smoke suites (doubles only)
.venv/bin/python scripts/run_tests.py --llm-runtime-smoke
.venv/bin/python scripts/run_tests.py --stt-runtime-smoke
.venv/bin/python scripts/run_tests.py --art-runtime-smoke
.venv/bin/python scripts/run_tests.py --tts-runtime-smoke

# Direct pytest invocation
.venv/bin/python -m pytest services/tests/test_service_bootstrap.py -q
.venv/bin/python -m pytest services/tests -m "not eval and not benchmark and not integration" -ra
```

### Hybrid Runtime CI

`.github/workflows/eval-tests.yml` (`Hybrid Runtime CI`) runs on pull requests and pushes to `master`, `llm-refactor`, and `hybrid-runtime-foundation` (and manual dispatch) with Python 3.13 across three jobs:

- `runtime-contract-tests`: safety, auth, download, migration, and API contract suites.
- `runtime-smoke`: `--llm-runtime-smoke`, `--stt-runtime-smoke`, `--art-runtime-smoke`, and `--tts-runtime-smoke` via `scripts/run_tests.py`.
- `packaging-gates`: import-boundary, dead-module, and wheel artifact checks.

## External Agent Evaluation Suite (`airunner-eval`)

The external evaluation suite tests real model behavior (tool selection, argument formation, RAG retrieval, mood updates, and response quality) against a live headless daemon rather than mocked LLM outputs. External side effects (database sessions, filesystem access, and network calls) are isolated via deterministic environment overrides.

### Harness Flow

1. `started_daemon()` (`services/tests/llm_functional_support.py`) launches a temporary `airunner_services.daemon` on an ephemeral port and waits for `/health`.
2. Request helpers build deterministic payloads (prepending `/no_think` for short Qwen prompts) and post to `POST /llm/generate`.
3. Hidden thinking blocks are stripped from the visible reply before assertions run.
4. Assertions check visible reply text, tool names in the response payload or daemon logs, daemon-log side effects (mood updates or document retrieval anchors), or LLM-as-judge scores.

### Documented Coverage Matrix

Per `docs/agent-eval-tests.md`, the external suites target `qwen3.5-9b` and `gpt-oss-20b`:

| Suite | Coverage |
|---|---|
| `test_agent_flow_eval.py` | Baseline chat flow plus forced argument-bearing math tool execution |
| `test_agent_mood_eval.py` | Mood update logged on a persisted follow-up turn |
| `test_agent_response_eval.py` | Short-reference response quality checked by judge helpers |
| `test_agent_tool_eval.py` | Forced tool execution across conversation, system, math, QA, file, and search tools |
| `test_agent_tool_selection_eval.py` | Non-forced routing for datetime, math, and web search prompts |
| `test_agent_document_eval.py` | Attached-document `rag_search` retrieval over markdown, EPUB, MOBI, and PDF fixtures |

For judged response cases using an external judge provider (such as Groq), export `AIRUNNER_TEST_JUDGE_SERVICE`, `AIRUNNER_TEST_JUDGE_MODEL`, and `GROQ_API_KEY` before running pytest. Missing local model artifacts result in skips rather than failures; treat skips as unverified.

## LLM Architecture Under Test

```text
START -> model -> tools -> model -> END
```

- **Workflow**: single LangGraph workflow in `services/src/airunner_services/llm/workflow_manager.py` (`WorkflowManager`).
- **Checkpointing**: `DatabaseCheckpointSaver` (`services/src/airunner_services/llm/managers/database_checkpoint_saver.py`).
- **Tool registry and binding**: `@tool` and `ToolRegistry` (`services/src/airunner_services/llm/core/tool_registry.py`), wrapped with LangChain metadata attributes by `ToolManager` (`services/src/airunner_services/llm/tool_manager.py`).
- **Per-request filtering**: `ToolFilteringMixin` (`services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py`), supporting `tool_categories`, auto-selection, `force_tool`, and `CATEGORY_ALIASES` (`user_data`/`memory` -> `knowledge`; `agent`/`agents` -> `system`).

## Scope Boundaries

The following items are not implemented in `services/`:

- **Trajectory evaluation utilities**: no `trajectory_evaluator.py`, `tracking.py`, or `track_trajectory_sync` helpers exist in `services/src/airunner_services/` (only the `enable_trajectory_logging` settings column exists in `llm_generator_settings`).
- **Standard academic benchmark loaders**: no GSM8K, MATH, HumanEval, MBPP, MMLU, or ARC loaders exist in `services/`. Any new benchmark datasets belong in `Capsize-Games/airunner-eval`.
- **Mode-subgraph routers**: there is no intent-classifier node or parent/subgraph mode router; tool isolation uses per-request category filtering (see [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md)).

## Writing and Troubleshooting Eval Cases

- Prefer deterministic forced-tool or return-direct tool surfaces for regression checks; reserve non-forced selection and judged response tests for prompt-variation suites.
- For local GGUF models, non-forced tool-selection cases can complete tool selection and still hit `504 Gateway Timeout` on final synthesis. Assert on observed tool calls in both response payloads and daemon logs, with fallback parsing for models that emit text pseudo-calls.
- Verify `/health` and confirm local model files exist if a live daemon case skips or times out.

## See Also

- [`docs/agent-eval-tests.md`](https://github.com/Capsize-Games/airunner/blob/master/docs/agent-eval-tests.md)
- [`Capsize-Games/airunner-eval`](https://github.com/Capsize-Games/airunner-eval)
- [CI/CD Pipeline](CI-CD-Pipeline.md)
- [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md)
- [Development](Development.md)
