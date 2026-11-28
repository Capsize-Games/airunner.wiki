# Evaluation Testing Architecture

## Overview

AI Runner's evaluation (eval) tests are designed to **test LLM intelligence and behavior**, not just infrastructure. These tests use **real LLM responses** to verify quality, tool usage, and coherence.

> **Location (current):** The daemon-backed eval suite formerly at `services/tests/eval/` was removed in-tree on 2026-09-17 (issue #2194) and moved to the external `airunner-eval` repository (https://github.com/Capsize-Games/airunner-eval). `scripts/run_tests.py --eval` now prints that pointer and does not run the suite locally. See `docs/agent-eval-tests.md` for the current harness and commands. The in-tree unit suite lives at `services/tests/` (flat, ~294 test files).

## Philosophy

### What We Test

- Does the model understand when to use tools?
- Does it select the correct tool for the task?
- Does it pass appropriate arguments?
- Does it generate coherent, accurate responses?
- Does it avoid hallucination and over-calling tools?

Real-world behavior covered by eval cases:

- Multi-turn conversation coherence
- Response quality and accuracy
- Tool usage patterns
- Instruction following

### What We Mock

External side effects are isolated:

- Database operations (session scope, checkpointing)
- HTTP requests (web scraping, API calls)
- File system operations
- External service calls

### What We DON'T Mock

- **LLM responses** — mocking them defeats the purpose of eval tests
- Model reasoning and decision-making
- Tool selection logic

## Test Architecture

### Two Test Types (current tree)

```
services/tests/                  # In-tree unit + runtime-contract tests
  test_llm_*.py, test_art_*.py, ...  # Flat layout, no per-component subdirs
  llm_functional_support.py      # started_daemon() harness (real headless daemon)

services/tests/eval/             # REMOVED 2026-09-17 — now external airunner-eval repo
  (former daemon-backed agent evals; see docs/agent-eval-tests.md)
```

### Unit / Contract Tests

**Location:** `services/tests/` (flat)

**Purpose:** Fast tests that verify individual components work correctly

**Characteristics:**

- Mock the LLM where relevant, or exercise pure logic
- Test tool execution, not tool selection, or test contracts directly
- Fast execution (milliseconds to seconds)
- Run on every commit

**Example runner:**

```bash
python scripts/run_tests.py --unit
python scripts/run_tests.py --unit -v
python scripts/run_tests.py --component llm   # resolves to test_llm*.py
```

### Eval Tests (external repo, formerly in-tree)

**Location (now):** https://github.com/Capsize-Games/airunner-eval

**Purpose:** Test LLM intelligence, quality, and real-world behavior via a real headless daemon

**Characteristics (per `docs/agent-eval-tests.md`):**

- Each case starts a temporary `airunner_services.daemon`, waits for `/health`, posts to `/llm/generate`
- Assertions check visible reply text, tool names in the payload or daemon log, or LLM-as-judge scores
- Slower execution (seconds to minutes per case)
- Clean skips when required model artifacts are missing
- Run on demand or before releases

**Harness (from `docs/agent-eval-tests.md`):**

- `services/tests/llm_functional_support.py` starts a real headless daemon on an ephemeral port
- Request payloads are built per case and posted to `/llm/generate`
- Hidden thinking is stripped from the visible reply before asserting

## Running Eval Tests (current)

```bash
# External repo (current home of the suite)
git clone https://github.com/Capsize-Games/airunner-eval

# Former in-tree commands (now external):
AIRUNNER_TEST_NO_GUI_LAUNCH=1 ./venv/bin/python -m pytest services/tests/eval --tb=short -ra
AIRUNNER_TEST_NO_GUI_LAUNCH=1 ./venv/bin/python -m pytest services/tests/eval -m eval --tb=short -ra

# In-tree run_tests pointer (returns failure with message if eval dir missing):
python scripts/run_tests.py --eval
```

Model selection for eval cases is handled by the external harness (currently `qwen3.5-9b` and `gpt-oss-20b` per `docs/agent-eval-tests.md`). Judge-provider variables (`AIRUNNER_TEST_JUDGE_SERVICE`, `AIRUNNER_TEST_JUDGE_MODEL`, `GROQ_API_KEY`) apply to judged response cases.

## Test Categories (current tool surfaces)

Tools live in `services/src/airunner_services/llm/tools/` and are registered with `@tool(name=..., category=ToolCategory....)` in `services/src/airunner_services/llm/core/tool_registry.py`. Categories include `AUTHOR`, `CODE`, `RESEARCH`, `QA`, `CHAT`, `IMAGE`, `SYSTEM`, `FILE`, `MATH`, `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`, plus legacy `SEARCH`, `RAG`, `USER`.

Documented eval surfaces (see `docs/agent-eval-tests.md` for the full matrix):

- Conversation/system/math/QA/file/search via forced `test_agent_tool_eval.py` (external)
- Non-forced routing quality (datetime, math, search) via `test_agent_tool_selection_eval.py` (external)
- Attached-document retrieval via `rag_search` and `rag_files` via `test_agent_document_eval.py` (external)
- Mood via service log path via `test_agent_mood_eval.py` (external)
- Judged response quality via `test_agent_response_eval.py` (external, Groq judge optional)

Per-case flow (external harness): `started_daemon()` → `build_agent_request()` → `run_agent_eval_case()` → assertions on reply text, tool names, daemon-log signals, or judge scores.

## Quality Metrics (conceptual)

Tool usage:

- Precision: Were only necessary tools called?
- Recall: Were all needed tools called?
- Accuracy: Were correct tools selected?
- Efficiency: Were tools called an optimal number of times?

Response quality:

- Relevance, coherence, completeness, conciseness, factual accuracy

> Note: No `trajectory_evaluator.py` or `tracking.py` utilities exist in the current `services/` tree (search finds only the `enable_trajectory_logging` settings column). Trajectory-tracking helpers described in some wiki pages are historical proposals, not current code. See `docs/agent-eval-tests.md` for what the current harness actually asserts.

## Test Fixtures (current harness)

- **Daemon fixture:** `started_daemon()` in `services/tests/llm_functional_support.py` boots a real headless daemon on an ephemeral port, waits for `/health`, tears down after the case.
- **Request builder:** `build_agent_request()` constructs deterministic payloads (for Qwen, prepends `/no_think` for short deterministic prompts).
- **Post + assert:** `run_agent_eval_case()` posts to `/llm/generate`; helpers strip hidden thinking and assert on reply/tool/log/judge surfaces.

## Best Practices

1. **Test Real Behavior:** Don't mock the LLM in eval cases.
2. **Mock or scope side effects:** Use deterministic env overrides in `started_daemon()`.
3. **Use realistic prompts:** Test how users actually interact.
4. **Verify multiple aspects:** Check tools, response, and daemon-log signals.
5. **Prefer deterministic surfaces:** No-argument / return-direct tools are most stable (per `docs/agent-eval-tests.md`).

### Common Assertion Patterns (external harness)

```python
# Verify correct tool was selected (payload or daemon log)
assert "python_compute" in payload_tools

# Verify response is coherent and relevant
response = payload["message"]
assert len(response) > 10
```

## Troubleshooting

### Tests Are Slow

**Expected:** Eval cases use real LLMs and boot a daemon per case.

**Solutions:**

- Run a single suite/file during development
- Expect clean skips when model artifacts are missing
- Run full suites on demand, not on every unit-test run

### Tests Are Flaky

**Causes:**

- LLM responses vary between runs
- Tool selection may change with different phrasings
- For local GGUF models, some non-forced selection cases may return `504 Gateway Timeout` on synthesis; selection assertions use payload/log inspection with message fallback parsing (see `docs/agent-eval-tests.md`).

**Solutions:**

- Test multiple prompt variations
- Use flexible assertions (contains vs equals)
- Focus on tool usage patterns, not exact wording

### Model Not Responding

**Causes:**

- Server not started or not healthy
- Model not loaded / artifact missing
- Wrong model configuration

**Solutions:**

- Check daemon `/health`
- Verify model artifact exists locally
- Check harness env overrides in `llm_functional_support.py`

## Summary

**Eval cases test LLM intelligence, not just infrastructure (external repo):**

- Use real LLM responses via a real headless daemon
- Isolate external side effects with deterministic env overrides
- Measure quality, not just functionality
- Test realistic interactions

**For fast tests, use the in-tree unit suite (`services/tests/`):**

- Run via `python scripts/run_tests.py --unit`
- Test individual components and contracts
- Run on every commit
