# Performance Optimizations

AI Runner ships a headless daemon and FastAPI service (`services/`). There
is no desktop GUI or storefront; every optimization below is controlled by
persisted memory settings served over the HTTP API, or by environment
variables. Image generation defaults to the Z-Image pipeline (see
`docs/mcp-image-generation.md`); SDXL-era tuning does not apply.

## torch.compile() (opt-in)

**What it does:** Optionally wraps the diffusion UNet with
`torch.compile()` for optimized execution. The wrapped module compiles
lazily, on the first forward pass, not at model load.

**This is an explicit opt-in, not an automatic optimization:**

- It applies only when the persisted memory setting
  `use_torch_compile` is true.
- It requires CUDA to be available and the reviewed external Triton
  toolchain to pass the `ensure_available()` preflight in
  `services/src/airunner_services/art/triton_runtime.py`.
- When either check fails, the eager UNet stays active and a warning is
  logged. The code in
  `services/src/airunner_services/art/managers/stablediffusion/mixins/sd_memory_management_mixin.py`
  (`_apply_torch_compile()`) makes the eager fallback explicit.

No speedup factor is claimed here: the repository contains no measured
before/after benchmark for `torch.compile()`, so any "2-3x" figure is
unsubstantiated and has been removed. Enable the setting and measure with
your model, resolution, and GPU before treating it as faster.

**Incompatibility note:** DeepCache patches the UNet forward path and can
break graph compilation. The pipeline-swap mixin
(`sd_pipeline_management_mixin.py`) notes that DeepCache is disabled on
swap when compilation is in play, but DeepCache code still ships in the
tree (`DeepCache` in `services/setup.py` `ART_REQUIREMENTS`, and the
loader helpers in `model_loader.py` and
`sd_model_loading_mixin.py`). Do not treat either path as removed.

---

## xformers / Flash Attention 2

**What it does:** When available, enables the pipeline's
memory-efficient attention implementation
(`enable_xformers_memory_efficient_attention()`), gated by
`is_ampere_or_newer()` (`services/src/airunner_services/art/runtime_memory.py`)
and applied from `sd_memory_management_mixin.py` (`_apply_xformers()`).

- Requires an NVIDIA Ampere-class GPU or newer and the `xformers`
  package installed in the service environment.
- `xformers` is not a declared dependency in `services/setup.py` (the
  `art-python` extra pulls torch, diffusers, `DeepCache`, `tomesd`, and
  `gguf`, but not `xformers`). Install it separately if you want this
  path, matching your CUDA and PyTorch builds.
- Disable it with `AIRUNNER_DISABLE_FLASH_ATTENTION=1`. When xformers is
  missing or the GPU check fails, the code logs a warning and continues
  with the default attention path.

No measured speedup or VRAM figure is published in the repository, so
none is claimed here.

---

## Model caching in VRAM

**What it does:** Keeps loaded pipeline components resident between
requests instead of unloading after every generation.

- Models unload only on explicit requests (model switch, clearing VRAM,
  pipeline swap handling in `base_diffusers_model_manager.py` and the
  `sd_*_mixin.py` modules).
- Same-model repeated requests reuse the resident pipeline; switching
  models still requires a full unload and reload.

---

## Pipeline component reuse

**What it does:** Reuses loaded components (UNet, VAE, text encoders)
when switching between text-to-image, image-to-image, and inpainting
flows, swapping only the pipeline wrapper.

- Implemented in `sd_pipeline_management_mixin.py`
  (`_swap_pipeline()`), which preserves the components and restores the
  scheduler after the swap.

---

## Memory settings (API, not UI)

These optimizations are configured through the persisted memory settings
on the service (SQLAlchemy models under
`services/src/airunner_services/database/`), not through any desktop UI:

- **VAE slicing** — processes the VAE in tiles to lower peak VRAM at a
  small speed cost.
- **Attention slicing** — chunks attention for lower VRAM with large
  batches, at a small speed cost.
- **Tiled VAE** — tiled decoding for very large images.
- **ToMe SD** — token merging (`tomesd`, applied in
  `sd_memory_management_mixin.py` via `_apply_tome()` with the
  `use_tome_sd` / ratio settings).
- **Sequential and model CPU offload** — moves components to CPU when
  they are not in use; enables larger models on limited VRAM at a
  significant speed cost.

Set these values through the service API for your deployment; there is
no GUI toggle.

---

## GGUF quantization

- GGUF weights are supported at the dependency level (`gguf` in
  `services/setup.py` `ART_REQUIREMENTS`) and the LLM runtime uses GGUF
  models via llama.cpp (`llama-cpp-python` in the `llm-native` extra).
  The older claim that a `flux_gguf_loading_mixin.py` file already
  implements FLUX GGUF loading is stale: no such file exists in the
  current tree. Treat any FLUX-specific GGUF loader as unconfirmed.

---

## Troubleshooting

- **`torch.compile()` inactive:** check that `use_torch_compile` is
  enabled, CUDA is available, and the Triton toolchain preflight passes.
  The eager UNet is the correct fallback, not an error state.
- **xformers warning:** install `xformers` for your CUDA/PyTorch build,
  or keep `AIRUNNER_DISABLE_FLASH_ATTENTION=1` to skip the path.
- **Disable optimizations for debugging:** set
  `AIRUNNER_DISABLE_FLASH_ATTENTION=1` and leave `use_torch_compile`
  off; the service then runs every request eagerly.

---

## References

- **torch.compile():** https://pytorch.org/tutorials/intermediate/torch_compile_tutorial.html
- **xformers:** https://github.com/facebookresearch/xformers
- **Flash Attention:** https://github.com/Dao-AILab/flash-attention
- **ToMe SD:** https://github.com/dbolya/tomesd
