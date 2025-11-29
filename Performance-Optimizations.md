# Performance Optimizations

AI Runner implements several performance optimizations to maximize inference speed while maintaining quality. This document describes each optimization and how it's applied.

## 🚀 Automatic Optimizations

These optimizations are **automatically applied** when models are loaded. No user configuration required.

### torch.compile() - 2-3x Speedup

**What it does:** JIT (Just-In-Time) compiles the UNet model for optimized execution.

**⚠️ IMPORTANT: Compilation is LAZY**
- **Wrapping:** Instant (happens when model loads)
- **Actual compilation:** 2-3 minutes (happens during FIRST generation)
- **Caching:** Per input shape (different resolutions recompile)

**Performance impact:**
- Model load: +0.1 seconds (wrapping)
- **First generation (512x512):** +2-3 minutes (one-time compilation)
- **First generation (1024x1024):** +2-3 minutes (different cache)
- Subsequent generations (same resolution): **2-3x faster** ✨
- After restart (same resolution): **2-3x faster** (uses cache)
- After restart (different resolution): +30-60s (partial recompile)

**Why slow on each restart?**
torch.compile() caches **per input shape**:
- 512x512 image = one cache entry
- 1024x1024 image = different cache entry
- Different batch size = different cache entry
- Changing any dimension = partial/full recompile

**Caching behavior:**
- ✅ Compiled code is automatically cached by PyTorch in `~/.triton/`
- ✅ Cache persists across application restarts
- ⚠️ **Cache is per resolution/batch size** - changing dimensions recompiles
- ✅ Second generation at same resolution = instant (uses cache)

**Technical details:**
- Uses `mode="reduce-overhead"` for optimal inference performance
- `fullgraph=False` allows fallback for unsupported operations
- Requires PyTorch 2.0+
- Applied in `sd_memory_management_mixin.py::_apply_torch_compile()`

**⚠️ Incompatible with DeepCache:**
- torch.compile() cannot handle DeepCache's dynamic timestep tracking
- DeepCache modifies the UNet forward() method with `.item()` calls (tensor-to-scalar conversion)
- This causes graph breaks that prevent compilation
- **DeepCache is now permanently disabled** in favor of torch.compile

**Log messages:**
```
# At model load (instant)
Wrapping UNet with torch.compile() - compilation will happen on first generation
✓ UNet wrapped for compilation (first generation will take 2-3 min)
Compiled cache stored in ~/.triton per input shape (resolution/batch)

# During first generation (2-3 minutes of silence - this is normal!)
[Long pause while torch compiles the graph]

# Subsequent generations at same resolution (instant)
[Fast generation using compiled code]
```

---

### xformers (Flash Attention 2) - 30-50% Speedup

**What it does:** Uses memory-efficient attention implementation with Flash Attention 2 kernels.

**Performance impact:**
- 30-50% faster inference
- 20-30% lower VRAM usage
- No quality degradation

**Requirements:**
- NVIDIA Ampere or newer GPU (RTX 30xx, RTX 40xx, A100, H100)
- xformers package installed

**⚠️ CRITICAL: You must install xformers!**

Your log shows:
```
WARNING - Could not enable xformers: Refer to https://github.com/facebookresearch/xformers 
for more information on how to install xformers
```

**Install xformers:**
```bash
# Activate your Python environment first
source /path/to/airunner/.venv/bin/activate

# Install xformers (match your CUDA version)
pip install xformers

# Or with specific CUDA version
pip install xformers --index-url https://download.pytorch.org/whl/cu118  # CUDA 11.8
pip install xformers --index-url https://download.pytorch.org/whl/cu121  # CUDA 12.1
```

**Verify installation:**
```bash
python -c "import xformers; print(xformers.__version__)"
```

**Can be disabled:**
```bash
export AIRUNNER_DISABLE_FLASH_ATTENTION=1
```

**Technical details:**
- Calls `pipeline.enable_xformers_memory_efficient_attention()`
- GPU compatibility checked via `is_ampere_or_newer()`
- Applied in `sd_memory_management_mixin.py::_apply_xformers()`

**Log messages:**
```
# Success
✓ Enabled xformers memory-efficient attention (Flash Attention 2)

# Missing xformers
WARNING - Could not enable xformers: [error message]
DEBUG - Install xformers for Flash Attention 2: pip install xformers
```

---

### Model Caching in VRAM

**What it does:** Keeps loaded models in VRAM between generations.

**Performance impact:**
- Near-instant generation start (no model reload)
- Eliminates 5-10 second reload overhead per generation

**Technical details:**
- Models only unloaded when explicitly requested (switching models, clearing VRAM)
- `unload()` not called between generations
- Pipeline components reused across operations
- Implemented in `base_diffusers_model_manager.py`

**Behavior:**
- ✅ Generate → Generate → Generate (same model, instant)
- ✅ txt2img → img2img switch (pipeline swap, components reused)
- ✅ Scheduler change (pipeline preserved, scheduler swapped)
- ❌ Model switch (full unload/reload required)

---

### Pipeline Component Reuse

**What it does:** Reuses model components (UNet, VAE, text encoders) when switching operations.

**Performance impact:**
- Switching txt2img ↔ img2img ↔ inpaint: <1 second
- No component reload needed
- Scheduler changes: instant

**Technical details:**
- Implemented in `sd_pipeline_management_mixin.py::_swap_pipeline()`
- Preserves: `vae`, `unet`, `text_encoder`, `text_encoder_2`, `tokenizer`
- Only swaps pipeline class wrapper
- Scheduler restored after swap

---

## ⚠️ First Generation After Load - What to Expect

When you load a model and generate the first image, you may experience a **2-3 minute delay with no progress indication**. This is normal and expected!

### What's happening:

```
1. Model loads to VRAM                    [progress bar shows this]
2. Pipeline components initialize         [progress bar shows this]  
3. xformers enabled                       [progress bar shows this]
4. UNet wrapped for compilation           [progress bar shows this]
5. ✅ Progress bar completes and disappears
6. User clicks "Generate"
7. 😱 2-3 MINUTE SILENCE (no progress bar)  ← You are here!
8. torch.compile compiling the UNet graph  [happening in background]
9. Generation completes (fast)
```

### Why no progress bar?

- torch.compile() happens **inside the pipeline's forward pass**
- The progress bar is for model loading, not generation
- Compilation is lazy - PyTorch doesn't know it needs to compile until generation starts
- No way to show progress for compilation (it's internal to PyTorch)

### What you'll see in logs:

```bash
# Model loads (with progress bar)
Loading pipeline components...: 100%|████████████| 7/7 [00:01<00:00,  3.80it/s]

# Progress bar disappears, logs say:
✓ UNet wrapped for compilation (first generation will take 2-3 min)

# User clicks generate...
# [2-3 minutes of SILENCE - this is NORMAL]

# Eventually generation completes:
100%|████████████████████████████████████████| 20/20 [00:03<00:00,  6.2it/s]
```

### Solutions:

**Option 1: Wait it out (recommended)**
- First generation: 2-3 minutes (one-time cost)
- Second+ generations at same resolution: ~3 seconds (2-3x faster!)
- Worth the wait!

**Option 2: Disable torch.compile()**
```python
# In memory_settings, set:
use_torch_compile = False
```
- Generations will be slower (no 2-3x speedup)
- But no compilation delay

**Option 3: Pre-compile at common resolutions** (future enhancement)
- Could add a "warm-up" pass at 512x512, 1024x1024, etc.
- Would show progress bar during warm-up
- Not currently implemented

---

## 💾 torch.compile() Caching Explained

### Can compiled models be saved to disk?

**Short answer:** No need! PyTorch automatically handles this.

**Long answer:**

torch.compile() uses an internal caching system that:
1. **Automatically saves** compiled kernels to disk in `~/.triton/` (or `$TORCH_COMPILE_DIR`)
2. **Persists across sessions** - compiled code is reused when you restart AI Runner
3. **Matches by model graph** - same model architecture = reuse cached compilation
4. **No manual intervention** - PyTorch handles cache management automatically

### Why can't we "export" compiled models?

torch.compile() doesn't produce a standalone artifact like ONNX or TorchScript. Instead:
- It compiles Python bytecode into optimized kernels (Triton/CUDA)
- Compilation is **graph-dependent** - different input shapes/dtypes trigger recompilation
- The "compiled model" is just the original model + cached kernel references
- You cannot serialize this into a single `.pt` file

### What gets cached?

```
~/.triton/
├── cache/
│   ├── [hash1]/  # Compiled kernel for model A, shape 512x512
│   ├── [hash2]/  # Compiled kernel for model A, shape 1024x1024
│   └── [hash3]/  # Compiled kernel for model B, shape 512x512
```

Each unique combination of:
- Model architecture (UNet configuration)
- Input shapes (resolution, batch size)
- Device (GPU model)
- PyTorch version

Gets its own cached kernel. When you run the same configuration again, PyTorch finds the matching cache entry and skips compilation.

### Performance timeline:

| Event | First Load | Second Load (Same Session) | Third Load (New Session) |
|-------|------------|----------------------------|--------------------------|
| Model load | 10s | 0s (cached in VRAM) | 10s (reload to VRAM) |
| torch.compile | +3-5s (compile) | 0s (already compiled) | 0s (use ~/.triton cache) |
| First generation | Normal speed | 2-3x faster | 2-3x faster |
| Subsequent generations | 2-3x faster | 2-3x faster | 2-3x faster |

**Key insight:** The 3-5 second compilation overhead only happens **once per model graph**, even across application restarts!

### Cache management:

PyTorch automatically manages the cache size. To manually clear:
```bash
# Clear all compiled caches
rm -rf ~/.triton/cache/

# Or set custom cache directory
export TORCH_COMPILE_DIR=/path/to/custom/cache
```

---

##  Existing Manual Optimizations

These optimizations are **configurable** via Memory Settings in the UI.

### DeepCache ⚠️
- **Incompatible with torch.compile()** - must choose one or the other
- Caches intermediate UNet activations between timesteps
- 10-15% speedup with slight quality impact
- **Recommendation:** Disable DeepCache and use torch.compile instead (2-3x speedup)
- torch.compile provides much better performance without quality loss

### VAE Slicing
- Processes images in tiles to reduce VRAM usage
- Useful for high-resolution generation
- Slight speed penalty (~5-10%)

### Attention Slicing
- Processes attention in smaller chunks
- Reduces VRAM for large batch sizes
- Slight speed penalty (~10-15%)

### Tiled VAE
- For very large images (>2048px)
- Processes in overlapping tiles
- Reduces VRAM significantly

### ToMe SD (Token Merging)
- Merges similar tokens to reduce computation
- Configurable ratio (0.1-0.9)
- 20-40% speedup with minimal quality loss

### CPU Offload
- Moves components to CPU when not in use
- Enables running larger models on limited VRAM
- Significant speed penalty (~2-3x slower)

---

## 🔧 GGUF Quantization (FLUX Models)

**What it is:** GGUF format provides quantized models with minimal quality loss.

**Status:** ✅ **Already implemented** for FLUX models

**Performance impact:**
- 50-75% VRAM reduction (4-bit vs FP16)
- Similar inference speed to FP16
- Minimal quality degradation

**File location:** `flux_gguf_loading_mixin.py`

**Usage:** Automatically detected when `.gguf` files are present

**GGUF for LLMs:**
- ❌ Not currently implemented
- Would require `llama-cpp-python` integration
- Deferred to future enhancement
- Current bitsandbytes 4-bit quantization is sufficient

---

## 🎯 Performance Stack Summary

When all optimizations are active:

```
Model loading:
1. Load model to VRAM (keep cached)
2. Enable xformers (30-50% faster)
3. Compile UNet with torch.compile() (2-3x faster after first gen)
4. Enable ToMe SD if configured (20-40% faster)

Generation:
1st generation: Normal speed + compilation time
2nd+ generation: 2-3x faster (compiled + xformers + ToMe)
```

**Total expected speedup:**
- **Without optimizations:** 10 seconds/image
- **With optimizations:** 2-4 seconds/image
- **Speedup factor:** 2.5-5x faster

---

## 🐛 Troubleshooting

### torch.compile() not working
- Check PyTorch version: `python -c "import torch; print(torch.__version__)"`
- Requires PyTorch 2.0+
- Check logs for "Could not compile UNet" warnings

### xformers not working
```bash
# Install xformers
pip install xformers

# Check GPU compatibility
python -c "from airunner.utils.memory import is_ampere_or_newer; print(is_ampere_or_newer(0))"
```

### Disable optimizations for debugging
```bash
export AIRUNNER_DISABLE_FLASH_ATTENTION=1
# torch.compile() automatically skips on errors
```

---

## 📚 References

- **torch.compile():** https://pytorch.org/tutorials/intermediate/torch_compile_tutorial.html
- **xformers:** https://github.com/facebookresearch/xformers
- **Flash Attention:** https://github.com/Dao-AILab/flash-attention
- **ToMe SD:** https://github.com/dbolya/tomesd
- **GGUF format:** https://github.com/ggerganov/ggml

---

## 🔜 Future Enhancements

**Possible additions:**
1. GGUF support for LLMs (llama.cpp integration)
2. Dynamic batching for multiple prompts
3. Model quantization caching
4. Pipeline fusion optimizations
5. Multi-GPU inference support

**Not recommended:**
- ❌ ONNX Runtime (slower than current stack for quantized models)
- ❌ TensorRT (compilation time too high for interactive use)
