# Performance Optimizations

Image-generation memory and execution optimizations in AI Runner are configured through persisted memory settings (via the HTTP API) and environment variables. Local image generation defaults to the Z-Image Turbo pipeline (`services/src/airunner_services/art/`). No fixed speedup figures are published in the repository; benchmark any optimization on your own model, resolution, and GPU before relying on it.

## torch.compile() (Opt-In)

`torch.compile()` optionally compiles the diffusion UNet lazily on the first forward pass rather than at model load (`_apply_torch_compile()` in `services/src/airunner_services/art/managers/stablediffusion/mixins/sd_memory_management_mixin.py`):

- Enabled only when the persisted `use_torch_compile` memory setting is true.
- Requires CUDA and a passing external Triton toolchain preflight (`ensure_available()` in `services/src/airunner_services/art/triton_runtime.py`).
- If CUDA or Triton is unavailable, the manager logs a warning and keeps the eager UNet active.

**DeepCache note:** DeepCache patches the UNet forward path and conflicts with graph compilation. `sd_pipeline_management_mixin.py` disables DeepCache during pipeline swaps when compilation is active, though `DeepCache` remains in `services/setup.py` (`ART_REQUIREMENTS`) and the model loader helpers.

## xformers and Flash Attention

`_apply_xformers()` in `sd_memory_management_mixin.py` calls `enable_xformers_memory_efficient_attention()` when all of the following hold:

- The GPU passes `is_ampere_or_newer()` (`services/src/airunner_services/art/runtime_memory.py`), requiring an NVIDIA Ampere-class GPU or newer.
- The `xformers` package is installed in the environment matching your PyTorch and CUDA builds (`xformers` is not declared in `services/setup.py` `art-python`).
- `AIRUNNER_DISABLE_FLASH_ATTENTION` is not set to `1`.

When `xformers` is missing or disabled, the pipeline logs a warning and continues with the default attention implementation.

## Model Caching in VRAM

Loaded diffusion components remain resident in VRAM between requests instead of unloading after every image. Models unload only on explicit unload requests, model switches, or memory-pressure evictions handled by `ModelResourceManager` and the diffusers manager mixins (`base_diffusers_model_manager.py`, `sd_model_unloading_mixin.py`).

## Pipeline Component Reuse

When switching between text-to-image, image-to-image, and inpainting flows on the same model, `_swap_pipeline()` (`sd_pipeline_management_mixin.py` and `zimage_pipeline_loading_mixin.py`) reuses loaded components and restores scheduler settings instead of reloading weights from disk.

## Memory Settings

Persisted memory settings (`services/src/airunner_services/database/models/memory_settings.py`) and their corresponding environment overrides (see [Settings](Settings.md)):

- **VAE slicing** (`AIRUNNER_USE_ENABLE_VAE_SLICING`): slices VAE decoding to reduce peak VRAM.
- **Attention slicing** (`AIRUNNER_USE_ATTENTION_SLICING`): chunks attention computation to reduce peak VRAM on larger batches.
- **Tiled VAE** (`AIRUNNER_USE_TILED_VAE`): decodes large images in tiles.
- **ToMe SD** (`AIRUNNER_USE_TOME_SD`, `AIRUNNER_TOME_SD_RATIO`): applies token merging via `tomesd` (`_apply_tome()` in `sd_memory_management_mixin.py`).
- **Model and sequential CPU offload** (`AIRUNNER_ENABLE_MODEL_CPU_OFFLOAD`, `AIRUNNER_USE_ENABLE_SEQUENTIAL_CPU_OFFLOAD`): keeps inactive components on CPU so larger models fit in smaller GPUs at a latency cost.

## GGUF Quantization

The native LLM runtime uses GGUF weights via `llama.cpp` (`llama-cpp-python` in the `llm-native` extra), and `gguf` is declared in `ART_REQUIREMENTS` in `services/setup.py`. Quantization level selection for model management is handled by `QuantizationStrategy` (see [Model Management](Model-Management.md)).

## Troubleshooting

- **`torch.compile()` stays inactive**: confirm `use_torch_compile` is enabled, CUDA is available, and `triton_runtime.ensure_available()` passes. Eager fallback is expected when preflight fails.
- **xformers warnings**: install an `xformers` wheel matching your PyTorch/CUDA version, or set `AIRUNNER_DISABLE_FLASH_ATTENTION=1`.
- **Isolate eager execution for debugging**: set `AIRUNNER_DISABLE_FLASH_ATTENTION=1` and keep `use_torch_compile` disabled.

## References

- [PyTorch `torch.compile()` tutorial](https://pytorch.org/tutorials/intermediate/torch_compile_tutorial.html)
- [xformers](https://github.com/facebookresearch/xformers)
- [Flash Attention](https://github.com/Dao-AILab/flash-attention)
- [ToMe SD](https://github.com/dbolya/tomesd)
- [Settings](Settings.md)
- [Model Management](Model-Management.md)
