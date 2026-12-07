# Frequently Asked Questions

## Is there a Windows version?

There is no desktop Windows application: AI Runner is a headless Linux service. On Windows, run the Linux service inside Docker or WSL2. See [Installation](Installation-instructions.md) and [Deployment](Deployment.md).

## Does AI Runner still support SDXL, ControlNet, or art LoRA?

No. SDXL, ControlNet, and art LoRA support were removed in release issue #2249. The built-in art catalog contains one default local model: Z-Image Turbo (`Tongyi-MAI/Z-Image-Turbo`).

## Does AI Runner support FLUX?

FLUX is not in the built-in art catalog. Local image generation uses Z-Image Turbo, and the optional cloud provider uses the Meta Muse image API (`provider="muse"`, `muse-image-1.0` by default). See [AI Runner Manual](AI-Runner-Manual.md#art) and [Image Generation](Stable-Diffusion.md).

## Does AI Runner support LLM fine-tuning or LoRA training?

No. Fine-tuning and LoRA training code were removed from the headless service, and the former `fine_tuned_models`, `lora`, and `embeddings` tables were dropped by migration `0f8b4e43d1c2`. For domain knowledge and user memory, use [RAG Search](Rag-Search.md) and the [Knowledge System](Knowledge-System.md); adjust persona, tone, and output format through system prompts or consumer application logic.

## How do other applications use AI Runner?

External applications (such as `airunnerweb`) call the headless HTTP and WebSocket API. Start the service with `airunner-headless` (binds `127.0.0.1:8080` by default) and call versioned routes under `/api/v1`, such as `POST /api/v1/llm/chat`, `WS /api/v1/llm/stream`, `POST /api/v1/art/generate`, and `POST /api/v1/tts/synthesize`. If `AIRUNNER_API_KEY` is set, pass it in `X-API-Key` or `Authorization: Bearer <key>`.

## Is there a GUI version for non-technical users?

No. The Qt desktop application is retired. Operating the headless service requires installing Python 3.13+, running Docker, or deploying with systemd. See [Installation](Installation-instructions.md).

## Where do I get models?

Models are stored under the runtime data directory (`~/.local/share/airunner` by default) and downloaded with the `airunner-hf-download` and `airunner-civitai-download` console commands or the service's download API routes (`/api/v1/downloads`). The built-in catalog (`services/src/airunner_services/bootstrap/model_bootstrap_data.py`) lists Z-Image Turbo (art), `Qwen/Qwen3.5-9B` and `openai/gpt-oss-20b` (LLM), and `intfloat/e5-large` (embeddings).
