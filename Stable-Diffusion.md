# Image Generation

AI Runner serves image generation through the headless HTTP API (`POST /api/v1/art/generate`).

## Supported Local Model

The built-in art catalog (`services/src/airunner_services/bootstrap/model_bootstrap_data.py`) ships one default local model:

- **Z-Image Turbo** (`Tongyi-MAI/Z-Image-Turbo`, `txt2img`).

Z-Image uses a single detailed prompt and does not use negative prompts or a second prompt. It supports English and Chinese text rendering. Generator capability metadata is defined in `services/src/airunner_services/art/config/image_generator_capabilities.py`.

SDXL, ControlNet, and art LoRA support were removed in release issue #2249. FLUX models are not included in the built-in catalog. Shared diffusers manager modules remain under `services/src/airunner_services/art/managers/stablediffusion/`, while Z-Image loading and generation live under `services/src/airunner_services/art/managers/zimage/`.

## Providers

Every `POST /api/v1/art/generate` request selects a provider via `GenerationRequest.provider`, with no silent fallback between providers:

- `"local"` (default): runs on the host's local art runtime. Prompts and input images stay on the host.
- `"muse"`: sends requests to the Meta image API (`muse-image-1.0` at `https://api.meta.ai/v1` by default). Reads its API key only from `MODEL_API_KEY` and supports `AIRUNNER_MUSE_*` overrides.

For comparison tables, privacy details, error behavior, and `curl` examples, see [`docs/art-providers.md`](https://github.com/Capsize-Games/airunner/blob/master/docs/art-providers.md) in the main repository.

## MCP Image Server

The optional `mcp` extra (`airunner-mcp`) exposes a stdio MCP server backed by the public art HTTP API. See [`docs/mcp-image-generation.md`](https://github.com/Capsize-Games/airunner/blob/master/docs/mcp-image-generation.md) in the main repository.

## See Also

- [AI Runner Manual](AI-Runner-Manual.md#art) - Art API usage
- [Performance Optimizations](Performance-Optimizations.md) - Diffusion memory and execution controls
- [Filters](Filters.md) - Image filter metadata and signals
- [Settings](Settings.md) - Art and Muse environment variables
