# Image generation

AI Runner ships a headless image generation service used over the HTTP API. The Qt desktop GUI and desktop storefront are retired.

## Supported Models

The built-in model catalog ships one art model:

- **Z-Image Turbo** (`Tongyi-MAI/Z-Image-Turbo`), text-to-image (`txt2img`), default model.

The catalog is defined in `services/src/airunner_services/bootstrap/model_bootstrap_data.py`.

## Removed Models

SDXL support has been stripped from the service (release issue #2249; see `services/tests/test_release_2249_sdxl_removed.py`). The catalog carries no SDXL model, version, or branch pin, and the SDXL, ControlNet, and art LoRA modules are deleted. FLUX models such as FLUX.1-schnell are not in the current catalog.

The `stablediffusion` image generator type and its manager code remain in `services/src/airunner_services/art/`, but the default catalog model is Z-Image Turbo.

## Z-Image Notes

Z-Image uses a single detailed prompt. It does not use negative prompts or a second prompt; include all details in the main prompt. It supports English and Chinese text rendering. See `services/src/airunner_services/art/config/image_generator_capabilities.py`.

## Providers

Art requests select a provider per request with `GenerationRequest.provider`:

- `"local"` (default) runs on the host
- `"muse"` calls the Meta image API

There is no silent fallback between providers. See `services/README.md` for the provider guide and examples.
