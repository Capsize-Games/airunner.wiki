# Performance Investigation: AI Runner vs Ollama

**Issue:** [#1861](https://github.com/Capsize-Games/airunner/issues/1861)  
**Status:** In Progress  
**Created:** 2025-01-XX

## Overview

This investigation aims to benchmark AI Runner's LLM performance against Ollama to identify potential optimizations and performance bottlenecks.

## Objectives

1. **Baseline Performance:** Establish current AI Runner LLM performance metrics
2. **Comparative Analysis:** Compare against Ollama using identical models and prompts
3. **Bottleneck Identification:** Identify specific areas where AI Runner underperforms
4. **Optimization Recommendations:** Provide actionable recommendations for improvements

## Methodology

### Benchmark Framework

Location: `src/airunner/components/llm/tests/benchmarks/llm_performance.py`

The benchmark framework measures:
- **Time to First Token (TTFT):** Latency before first token generation
- **Tokens Per Second (TPS):** Throughput during generation
- **Total Generation Time:** End-to-end completion time
- **Memory Usage:** Peak RAM consumption during generation
- **CPU/GPU Utilization:** Resource usage patterns

### Test Scenarios

1. **Short Prompts (10-50 tokens):**
   - Quick responses (e.g., "What is Python?")
   - Tests prompt processing overhead
   
2. **Medium Prompts (100-500 tokens):**
   - Conversational exchanges
   - Tests steady-state generation performance
   
3. **Long Prompts (1000+ tokens):**
   - Complex reasoning tasks
   - Tests context handling and memory efficiency

4. **Batch Processing:**
   - Multiple concurrent requests
   - Tests resource management and queuing

### Models Tested

- **Llama 2 7B** (baseline)
- **Mistral 7B** (instruction-tuned)
- **CodeLlama 7B** (specialized)
- **Gemma 2B** (lightweight)

Each model tested with:
- Quantization: Q4_K_M, Q5_K_M, FP16
- Context lengths: 2048, 4096, 8192 tokens
- Temperature settings: 0.0, 0.7, 1.0

## Running Benchmarks

### Prerequisites

```bash
# Install dependencies
pip install psutil ollama

# Ensure Ollama is running
ollama serve

# Pull test models
ollama pull llama2:7b
ollama pull mistral:7b
```

### Execute Benchmark

```bash
# Run full benchmark suite
pytest src/airunner/components/llm/tests/benchmarks/llm_performance.py -v

# Run specific test scenario
pytest src/airunner/components/llm/tests/benchmarks/llm_performance.py::TestLLMBenchmark::test_short_prompts -v

# Generate detailed report
pytest src/airunner/components/llm/tests/benchmarks/llm_performance.py --benchmark-save=results
```

### Custom Benchmark Configuration

Edit `src/airunner/components/llm/tests/benchmarks/llm_performance.py`:

```python
benchmark = LLMBenchmark(
    model_name="llama2:7b",
    num_iterations=10,
    warmup_iterations=2,
    ollama_host="http://localhost:11434"
)
```

## Results

### Initial Findings

*(To be populated after benchmark execution)*

#### Time to First Token (TTFT)

| Model | AI Runner | Ollama | Difference |
|-------|-----------|--------|------------|
| Llama 2 7B | TBD | TBD | TBD |
| Mistral 7B | TBD | TBD | TBD |

#### Tokens Per Second (TPS)

| Model | AI Runner | Ollama | Difference |
|-------|-----------|--------|------------|
| Llama 2 7B | TBD | TBD | TBD |
| Mistral 7B | TBD | TBD | TBD |

#### Memory Usage

| Model | AI Runner | Ollama | Difference |
|-------|-----------|--------|------------|
| Llama 2 7B | TBD | TBD | TBD |
| Mistral 7B | TBD | TBD | TBD |

### Performance Analysis

#### Identified Bottlenecks

*(To be populated after analysis)*

1. **Prompt Processing:**
   - Issue: TBD
   - Impact: TBD
   - Recommendation: TBD

2. **Token Generation:**
   - Issue: TBD
   - Impact: TBD
   - Recommendation: TBD

3. **Memory Management:**
   - Issue: TBD
   - Impact: TBD
   - Recommendation: TBD

#### Root Causes

*(Hypothesis to be validated)*

- **Signal-based architecture overhead:** Mediator pattern adds latency?
- **Queue processing delays:** Worker queue introduces lag?
- **Model loading inefficiency:** Slower VRAM allocation?
- **Tokenization differences:** Different tokenizer implementations?

## Optimization Recommendations

### Quick Wins (Low Effort, High Impact)

1. **TBD:** *(To be determined after benchmarking)*
2. **TBD:** *(To be determined after benchmarking)*

### Medium-Term Improvements

1. **TBD:** *(To be determined after benchmarking)*
2. **TBD:** *(To be determined after benchmarking)*

### Long-Term Architectural Changes

1. **TBD:** *(To be determined after benchmarking)*
2. **TBD:** *(To be determined after benchmarking)*

## Implementation Plan

### Phase 1: Baseline Measurement (Current)

- [x] Create benchmark framework
- [ ] Execute initial benchmarks
- [ ] Document baseline metrics
- [ ] Identify top 3 bottlenecks

### Phase 2: Quick Wins

- [ ] Implement optimization #1
- [ ] Benchmark improvements
- [ ] Validate no regressions

### Phase 3: Deep Optimizations

- [ ] Implement medium-term improvements
- [ ] Re-benchmark full suite
- [ ] Update documentation

## Related Issues

- [#1860](https://github.com/Capsize-Games/airunner/issues/1860) - Model Lifecycle Advanced Features (closed - telemetry rejected)
- [#1859](https://github.com/Capsize-Games/airunner/issues/1859) - Optimize model loading performance

## References

- [Ollama Performance Benchmarks](https://github.com/ollama/ollama/blob/main/docs/performance.md)
- [LLM Inference Optimization Guide](https://huggingface.co/docs/transformers/main/en/perf_infer_gpu_one)
- [PyTorch Performance Tuning](https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html)

## Notes

- All benchmarks run on consistent hardware: *(Specify system specs)*
- Ollama version: *(Specify version)*
- AI Runner version: *(Specify commit hash)*
- CUDA version: *(If using GPU)*

---

**Last Updated:** 2025-01-XX  
**Next Review:** After Phase 1 completion
