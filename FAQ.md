## Is there a Windows version?

There is no desktop Windows application: AI Runner is headless. The service
runs on Linux; for Windows use Docker or WSL2 with the Linux service
inside. See [Installation](Installation-instructions.md) and
[Deployment](Deployment.md).

## Does AI Runner still support SDXL, ControlNet, or art LoRA?

No. SDXL support was removed in release issue #2249. The built-in art
catalog's only default model is Z-Image Turbo (`Tongyi-MAI/Z-Image-Turbo`),
and art adapters (ControlNet and art LoRA) are no longer supported.

## Does AI Runner support FLUX?

FLUX is not in the current built-in art catalog. The supported local art
path is Z-Image Turbo; the alternative cloud path is the Meta Muse image
API (`provider="muse"`, `muse-image-1.0` by default). See the
[Manual](AI-Runner-Manual.md#art).

## How do other applications use AI Runner?

They call the headless HTTP/WebSocket API (consumer example: airunnerweb).
Start the service with `airunner-headless` (loopback `127.0.0.1:8080` by
default) and call the versioned routes under `/api/v1`, such as
`/api/v1/llm/chat`, the `/api/v1/llm/stream` WebSocket,
`/api/v1/art/generate`, and `/api/v1/tts/synthesize`. If
`AIRUNNER_API_KEY` is set, pass it via `X-API-Key` or
`Authorization: Bearer`.

## Is there a version for non-technical users?

No GUI application is currently supported. The headless service expects an
operator who can install Python 3.13+, run Docker, or deploy with systemd.
See [Installation](Installation-instructions.md).

## Where do I get models?

Models are downloaded to the runtime data directory
(`~/.local/share/airunner` by default) using the download console commands
(`airunner-hf-download`, `airunner-civitai-download`) or the service's
download APIs. The built-in catalog (`services/src/airunner_services/bootstrap/model_bootstrap_data.py`)
lists the Z-Image Turbo (art), Qwen3.5-9B / GPT-OSS-20B (LLM), and
E5-large (embedding) defaults.
