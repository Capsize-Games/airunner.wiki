# AI Runner Eval Testing — Quick Reference

> **Current status (see `docs/agent-eval-tests.md`):** The daemon-backed eval suite formerly at `services/tests/eval/` was removed in-tree on 2026-09-17 (issue #2194) and moved to the external `airunner-eval` repo. Counts below from the old in-tree era are historical. The in-tree suite is now `services/tests/` (flat, ~294 test files). CI is now the Hybrid Runtime CI (`.github/workflows/eval-tests.yml`): runtime-contract tests, runtime smoke (llm/stt/art/tts), and packaging gates — not 120 eval tests with timeouts.

## Architecture (current)

**Single LangGraph workflow (services-owned):**

```
START → model → tools → model → END
```

- One workflow for all tasks (`services/src/airunner_services/llm/workflow_manager.py`)
- Tools come from `ToolRegistry` (`services/src/airunner_services/llm/core/tool_registry.py`) and `ToolManager` (`services/src/airunner_services/llm/tool_manager.py`)
- Checkpointing via `DatabaseCheckpointSaver` (`services/src/airunner_services/llm/managers/database_checkpoint_saver.py`)
- Tool filtering per request via `tool_filtering_mixin.py` (`tool_categories`, `force_tool`, aliases)

Tool categories (current `ToolCategory` enum): `AUTHOR`, `CODE`, `RESEARCH`, `QA`, `CHAT`, `IMAGE`, `SYSTEM`, `FILE`, `MATH`, `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`, plus legacy `SEARCH`, `RAG`, `USER`.

Tool files live in `services/src/airunner_services/llm/tools/` (e.g. `author_tools.py`, `qa_tools.py`, `research_rag_tools.py`, `rag_tools.py`, `knowledge_tools.py`, `user_data_tools.py`).

## Historical Proposal (not in current tree)

The following were proposals from the old in-tree era and are **not present** in the current `services/` code — do not treat them as current capabilities:

- Parent graph with specialized subgraphs (Author/Code/Research/QA modes with an intent router): there are `AUTHOR`/`CODE`/`RESEARCH`/`QA` tool categories, but no intent-classifier node, no mode router, and no parent+subgraph graph in `services/src/airunner_services/llm/`.
- Trajectory evaluation utilities (`track_trajectory_sync`, `trajectory_evaluator.py`, `tracking.py`): no such files or functions exist in the current tree (only an `enable_trajectory_logging` settings column).
- Mode-based routing with automatic intent switching: not implemented as a graph today; tool selection uses per-request `tool_categories` / `auto_select` / `force_tool` in `tool_filtering_mixin.py`.

These proposals are kept in the wiki history for context only.

## Running Current Tests

### In-tree unit / contract tests

```bash
python scripts/run_tests.py --unit
python scripts/run_tests.py --unit -v
python scripts/run_tests.py --component llm
```

Or directly:

```bash
pytest services/tests -m "not eval and not benchmark and not integration" -ra
```

### Eval tests (external repo)

```bash
# Run from the airunner-eval checkout; former in-tree commands:
AIRUNNER_TEST_NO_GUI_LAUNCH=1 ./venv/bin/python -m pytest services/tests/eval --tb=short -ra
AIRUNNER_TEST_NO_GUI_LAUNCH=1 ./venv/bin/python -m pytest services/tests/eval -m eval --tb=short -ra
# Or see docs/agent-eval-tests.md for per-suite commands
python scripts/run_tests.py --eval   # prints the external-repo pointer
```

### CI

`.github/workflows/eval-tests.yml` (Hybrid Runtime CI) runs:

- `runtime-contract-tests` — safety/auth/download/migration and other contract files (explicit pytest list)
- `runtime-smoke` — `--llm-runtime-smoke`, `--stt-runtime-smoke`, `--art-runtime-smoke`, `--tts-runtime-smoke` via `scripts/run_tests.py`
- `packaging-gates` — import-boundary, dead-module, and wheel artifact checks

It does not run the former 120 eval tests with 60–900s timeouts.

## Tooling Reference (current paths)

- Tool registry: `services/src/airunner_services/llm/core/tool_registry.py` (`@tool` decorator, `ToolRegistry`)
- Tool manager: `services/src/airunner_services/llm/tool_manager.py` (`ToolManager._get_tool_by_name`, `_wrap_tool_with_dependencies` sets `.name`, `.description`, `.return_direct`)
- Tool filtering: `services/src/airunner_services/llm/managers/mixins/tool_filtering_mixin.py` with `CATEGORY_ALIASES = {"user_data": "knowledge", "agent": "system", "agents": "system", "memory": "knowledge"}`
- Workflow: `services/src/airunner_services/llm/workflow_manager.py` (`WorkflowManager`)
- Checkpointing: `services/src/airunner_services/llm/managers/database_checkpoint_saver.py`
- Harness: `services/tests/llm_functional_support.py` (`started_daemon()`)
- Eval docs: `docs/agent-eval-tests.md`

## Notes for Writing New Eval Cases

- Write eval cases in the external `airunner-eval` repo; they boot a real daemon and post to `/llm/generate`.
- Prefer deterministic surfaces (no-argument / return-direct tools) — most stable per `docs/agent-eval-tests.md`.
- For local GGUF models, selection assertions may need payload/log inspection plus message fallback parsing rather than final-answer wording.
- The old in-tree paths (`src/airunner/components/eval/`, `src/airunner/bin/run_tests.py`, `airunner_client_function_scope`, `track_trajectory_sync`) are retired and must not be used.

## Reference Links

- External eval repo: https://github.com/Capsize-Games/airunner-eval
- In-tree eval docs: `docs/agent-eval-tests.md`
- Tool registry: `services/src/airunner_services/llm/core/tool_registry.py`
- [LangSmith complex agent eval](https://docs.langchain.com/langsmith/evaluate-complex-agent) (background)
