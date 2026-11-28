# Performance Investigation: AI Runner vs Ollama

**Issue:** [#1861](https://github.com/Capsize-Games/airunner/issues/1861)
**Status:** Historical. The benchmark plan below was never executed to a
measured result and the framework it names no longer exists in this
repository.

## Current state

There is no AI Runner vs Ollama performance comparison in the current
codebase. Do not rely on this page for benchmark methodology:

- The previously referenced framework
  (`src/airunner/components/llm/tests/benchmarks/llm_performance.py`) does
  not exist in the current tree. The repository layout is a headless
  daemon plus FastAPI service under `services/`, with a native launcher
  under `native/`. The Qt desktop GUI is retired.
- No benchmark suite under `services/` measures LLM time to first token,
  tokens per second, or Ollama parity for performance. The file
  `services/tests/ollama_parity_support.py` backs compatibility tests
  (loopback server plus canned LLM doubles); it is not a performance
  benchmark and contains no throughput measurements.
- No measured AI Runner vs Ollama numbers are recorded in the repo. Any
  table with TBD values was a placeholder and has been removed.

## What performance evidence does exist

The only recorded benchmark in the repository is the video benchmark in
`docs/benchmarks/ltx23-720p.md` (LTX 720p, 97 frames, 24 fps). Its own
banner, dated 2026-11-24, states: denoise is proven (8/8 steps in about
52 seconds, about 6.3 seconds per step, with recorded peak VRAM and RSS),
but the end-to-end clip was not produced; the run stopped in the VAE
decode step. No number from that page should be reused as an LLM or
image-generation figure. The accompanying harness is
`scripts/ltx_benchmark.py`; it targets that video path, not LLM serving.

For image-generation performance settings, see
[Performance-Optimizations](Performance-Optimizations.md), which
describes the optimizations that currently ship in `services/`.

## How to run the one recorded benchmark

Only the LTX video benchmark above can be re-run from the repository.
It requires the LTX weights and a CUDA host with the disk layout described
in `docs/benchmarks/ltx23-720p.md`; the page lists its resume path and
host blockers (slow HDD paging on cold loads). Results were paused and
were not re-run for that banner.

```bash
# See docs/benchmarks/ltx23-720p.md for the resume path and weight layout.
# No LLM vs Ollama command exists in this repository.
```

An Ollama comparison would need a new harness, identical models and
prompts, pinned versions for both servers, and recorded hardware. None of
those exist yet, so no such numbers are published here.

## What is not verified

- Time to first token, tokens per second, and memory comparisons
  against Ollama for Llama, Mistral, CodeLlama, or Gemma: no runs exist.
- The previously listed models, quantizations, context lengths, and
  temperature sweeps: never executed, so no matrix is reproduced here.
- Architectural hypotheses (signal-based overhead, queue lag, VRAM
  allocation, tokenizer differences): untested; no measurement supports
  them.

---

**Last Updated:** 2026-11-28
