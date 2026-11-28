# Evaluation Testing Strategy

> Current note: The daemon-backed eval suite formerly at `services/tests/eval/` was removed in-tree on 2026-09-17 (issue #2194) and moved to the external `airunner-eval` repo. Current eval methods, model coverage, and commands are maintained in `docs/agent-eval-tests.md`. The in-tree suite is `services/tests/` (flat). Counts and dataset descriptions below from the former in-tree era are historical.

## Math Benchmarks (historical)

Former in-tree math evaluation referenced:

- **GSM8K** — elementary/middle-school word problems (historical sample: 5 problems)
- **MATH** Levels 1–5 — high-school to competition mathematics (historical sample: 5 per level, 25 total)

No benchmark dataset loaders were found in the current `services/` tree, so these recommendations describe the removed suite, not current code. See the external `airunner-eval` repo for any current math cases. Do not treat the historical sample sizes as a current benchmark contract.

Historical gap analysis (college calculus, linear algebra, statistics, applied math not covered) remains a plausible proposal for the external suite, but no implementation is present in-tree.

## Code Benchmarks (proposal)

Former plans referenced HumanEval, MBPP, CodeContests, and DS-1000 with code-correctness, quality, and security evaluators. No such evaluators exist in the current tree. These are proposals for the external suite, not current capabilities.

Tool-execution surfaces that do exist today for LangGraph agents: `python_compute`, `sympy_compute`, `numpy_compute`, file tools (`list_directory`, `read_file`, `write_file`), and web tools (`scrape_website`, `search_web`, `search_news`) — see `docs/agent-eval-tests.md` and `services/src/airunner_services/llm/tools/` (`math_tools.py`, `rag_tools.py`, `web_tools.py`).

## Comprehensive Evaluation Categories (current vs. proposal)

Documented current coverage (see `docs/agent-eval-tests.md`):

- Flow: baseline chat plus forced math tool path
- Mood: persisted follow-up turn update (service log path)
- Response quality: short-reference judged cases (`qwen3.5-9b`, `gpt-oss-20b`)
- Forced tools: conversation/system/math/QA/file/search deterministic surfaces
- Tool selection: non-forced datetime, math, and search routing
- Attached documents: `rag_search` / `rag_files` retrieval (legacy markdown fixture plus Time Machine EPUB/MOBI/PDF)

Proposed but not implemented in-tree: ARC, HellaSwag, WinoGrande, PIQA, MMLU, TriviaQA, NaturalQuestions, SQuAD, BoolQ, MultiRC, HumanEval/MBPP/CodeContests evaluators, and trajectory-evaluation utilities.

## Trajectory Evaluation (proposal only)

**Status:** No trajectory utilities exist in the current `services/` tree. Search finds only the `enable_trajectory_logging` settings column in `llm_generator_settings`.

The following evaluator names appear in old wiki pages but have no current implementation:

- `trajectory_subsequence`, `trajectory_exact_match`, `trajectory_contains`, `trajectory_tool_usage`, `trajectory_efficiency_score`
- `track_trajectory` / `track_trajectory_sync`

The concept (capture node/tool execution path, give partial credit, detect inefficiency) is a reasonable future design for the external suite, but do not import or reference these names against current code.

Mode-specific routing validates no trajectory pattern either: the current workflow is a single LangGraph graph (`WorkflowManager` in `services/src/airunner_services/llm/workflow_manager.py`) with per-request tool filtering in `tool_filtering_mixin.py` (`tool_categories`, `auto_select`, `force_tool`). Tool categories include `AUTHOR`, `CODE`, `RESEARCH`, `QA`, but there is no intent classifier, mode router, or parent+subgraph graph.

## Historical Test-Count Claims (do not treat as current)

Old wiki pages claimed trajectory coverage across 54 tool eval tests, 91 trajectory-related tests, and 105 passing tests. These counts describe the removed in-tree suite and cannot be verified against the current tree (no such test files or utilities present). Use `docs/agent-eval-tests.md` timings as current local observations, not as a benchmark contract.

## Measurement & Tracking

Suggested metrics for any future suite: pass rate, average score, execution time, token cost. Historical wiki-automation notes (an `Evaluation-Results.md` update script) refer to the removed in-tree suite; no such script exists in the current tree.

## Implementation Priority (historical)

The old priority list (code generation next, then wiki script, then MBPP/MMLU/ARC) is superseded by the relocation to `airunner-eval`. Priorities for the external suite should be tracked there, with `docs/agent-eval-tests.md` as the in-tree pointer.

## Next Steps

- Run eval cases from the external `airunner-eval` repo per `docs/agent-eval-tests.md`.
- Report in-tree unit results via `python scripts/run_tests.py --unit`.
- Propose math/code/reasoning benchmark additions in the external suite, not as in-tree `services/` features.
