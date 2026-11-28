# MATH Level 5 Accuracy Investigation (Historical)

**Date:** October 31, 2025
**Historical status:** The eval suite that ran this benchmark (`services/tests/eval/`, `test_math_level5.py`, `benchmark_datasets`) was removed in-tree on 2026-09-17 (issue #2194) and moved to the external `airunner-eval` repo. No MATH Level 5 harness is present in the current `services/` tree. Current eval methods are in `docs/agent-eval-tests.md` (which documents `qwen3.5-9b` and `gpt-oss-20b` coverage, not Qwen2.5-7B). Metrics below are a historical snapshot, not a current benchmark contract.

## Summary (historical)

Investigated MATH Level 5 evaluation. Baseline without tools: 5/10 (50%). Tool-enhanced variants performed worse (4/10 with MATH/ANALYSIS tools; 0/10 with enhanced prompting that produced tool JSON). The investigation fixed the scoring metric and answer extraction.

## Key Findings (historical)

### 1. Test Metric Was Deceptive

- Original scorer counted `score >= 0.80` as correct, reporting 90% when exact-match accuracy was 50%.
- Fix: normalized exact matching only.

### 2. LLM Evaluator Was Unreliable

- Evaluator gave 1.00 to wrong answers (e.g. `45` for `87.5`; 3x3 matrix for 3x1 vector).
- Fix at the time: removed from scoring, used exact string matching. Do not reintroduce an LLM judge for this benchmark without calibration.

### 3. Matrix Extraction Bug

- `re.search` took the first matrix; fixed in the historical `benchmark_datasets/__init__.py` to take the last (`re.findall(...)[-1]`).

### 4. LaTeX Normalization Issues

- `\frac{a}{b}` vs `a/b`, `\\` line breaks, whitespace. Historical normalization handled these.

### 5. Response Truncation

- Continuation loop (max 10) helped truncated responses.

### 6. Tools Hurt Performance (historical)

- Baseline (no tools): 5/10.
- With tools: 4/10. Enhanced prompting + tools: 0/10.
- Historical conclusion: tools added complexity for this benchmark.

## Test Results (historical)

Passing: Problems 2, 3, 4, 6 (after matrix fix), 10. Failing: 1, 5, 7, 8, 9 — algebraic, trigonometric, and problem-requirement errors.

## Attempted vs. Working Strategies (historical)

Tried without success: enhanced prompting, few-shot, self-correction, temperature tuning, continuation, higher `max_tokens`.

Working: simple baseline without tools, exact string matching, matrix extraction fix, LaTeX normalization.

## Code Changes (historical, paths retired)

- `benchmark_datasets/__init__.py` — `extract_numeric_answer()` and `normalize_answer()` (retired with the suite)
- `test_math_level5.py` — continuation loop, exact-match scoring, 300s → 600s timeout, debug output (retired)
- Diagnostic tests `test_token_limits.py`, `test_truncation_investigation.py` (retired)

## Technical Details (historical)

- Model: Qwen2.5-7B-Instruct (4-bit quantized)
- Hardware: NVIDIA RTX 5080, 16GB VRAM
- Parameters: temperature 0.0, max_tokens 4096, no tools
- Duration: ~6.5 minutes for 10 problems
- Method: normalized exact string matching

These details describe the 2025 run and are not verified for current models (`qwen3.5-9b`, `gpt-oss-20b`).

## References (historical)

- MATH dataset: https://github.com/hendrycks/math
- Former code: `src/airunner/components/eval/tests/test_math_level5.py` (retired); current eval docs: `docs/agent-eval-tests.md`; external suite: https://github.com/Capsize-Games/airunner-eval
