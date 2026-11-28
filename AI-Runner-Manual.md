# AI Runner Manual

AI Runner is a headless service: a daemon that owns model workers and a
FastAPI HTTP/WebSocket API consumed by other applications (for example
airunnerweb). There is no desktop GUI, no keyboard shortcuts, and no
Preferences window. Configure the service with environment variables,
the daemon config, and the local settings file; operate it with the
`airunner-headless`, `airunner-daemon`, and `airunner-service` commands.

## Starting the Service

```bash
airunner-headless
airunner-headless --host 127.0.0.1 --port 8080
```

The headless command supervises a daemon and exposes its HTTP API on
loopback (`127.0.0.1:8080`) by default. Binding to a non-loopback address
requires `AIRUNNER_API_KEY`; `--insecure-no-auth` bypasses that check and
must not be used for a network-facing deployment. Health is at
`GET /health` (also under `/api/v1`), and interactive docs are at `/docs`.

Useful flags (see `airunner-headless --help` and
`services/src/airunner_services/bin/airunner_headless.py`):

- `--host` / `--port`, or `AIRUNNER_HTTP_HOST` / `AIRUNNER_HTTP_PORT`
- `--daemon-config` / `AIRUNNER_DAEMON_CONFIG`: daemon config to clone
- `--connect-only`: verify an already running daemon; do not launch one
- `--ollama-mode`: run as an Ollama-compatible replacement on port 11434
- `--model`, `--art-model`, `--tts-model`, `--stt-model` (or
  `AIRUNNER_*_MODEL_PATH`): preload specific models
- `--enable-llm`, `--enable-art`, `--enable-tts`, `--enable-stt`
- `--preload` / `--no-preload` (`AIRUNNER_PRELOAD` / `AIRUNNER_NO_PRELOAD`):
  load models at startup or on first request

## HTTP API

Versioned routes are mounted under `/api/v1`. Selected endpoints:

| Route | Purpose |
|---|---|
| `POST /api/v1/llm/chat` | Chat completion (non-streaming) |
| `POST /api/v1/llm/completion` | Text completion |
| `WS /api/v1/llm/stream` | Streaming LLM messages; optional `request_id` |
| `POST /api/v1/llm/rag/index`, `/rag/reindex` | Document RAG indexing |
| `POST /api/v1/art/generate` | Image generation job; see Art below |
| `POST /api/v1/tts/synthesize` | Speech synthesis |
| `GET /api/v1/tts/voices` | Voice catalog |
| `GET /health`, `/health/daemon` | Health and daemon lifecycle status |

```bash
curl http://127.0.0.1:8080/health
curl -N -X POST http://127.0.0.1:8080/api/v1/llm/stream -H "Content-Type: application/json" -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

If `AIRUNNER_API_KEY` is set, callers must pass it via `X-API-Key` or
`Authorization: Bearer <key>`.

## Authentication and Binding

- Loopback binding is the default (`127.0.0.1`). Non-loopback binding
  without `AIRUNNER_API_KEY` is refused.
- `AIRUNNER_INSECURE_NO_AUTH=1` / `--insecure-no-auth` disables
  authentication. Do not expose such a service to untrusted networks.

## Content Policy

Application content moderation is disabled by default. Set
`AIRUNNER_CONTENT_POLICY_MODE=enforce` before starting the service to
enable text and image policy. Accepted values are exactly `disabled` and
`enforce`; any other value is rejected at startup. With enforcement
enabled, unavailable policy data or evaluators fail closed.

## Art

Art generation goes through `POST /api/v1/art/generate`. The request selects
a provider per request; there is no silent fallback:

- `provider="local"` (default): runs on the installed local art runtime.
- `provider="muse"`: calls the Meta image API (`muse-image-1.0` by
  default). The key is read only from `MODEL_API_KEY`; the prompt leaves
  the host. See `docs/art-providers.md` in the repository.

The built-in art catalog contains one default model:
**Z-Image Turbo** (`Tongyi-MAI/Z-Image-Turbo`). SDXL support has been
removed (release issue #2249): SDXL models, ControlNet, and art LoRA are
no longer supported, and the SDXL template manager and related modules
were deleted.

Models live under the runtime data directory (`~/.local/share/airunner`
by default), typically `<data>/art/models/<version>/<pipeline>/`, for
example `Z-Image Turbo/txt2img/`. The service scans installed versions
under that tree; the preferred supported version is `Z-Image Turbo`.

## LLM

Local LLM generation uses the native (llama.cpp) sidecar backend. Backend
selection is controlled by `AIRUNNER_LLAMA_BACKEND` (`auto`, the default,
`cpu`, or `cuda-sm120a`). The built-in LLM catalog includes
`Qwen/Qwen3.5-9B` (default), `openai/gpt-oss-20b`, and the
`intfloat/e5-large` embedding model. Optionally, the local terminal can
also front an Ollama-compatible endpoint with `--ollama-mode` (port
11434); the `llm-native` extra includes `langchain-ollama`.

### Mood and Weather

Mood, scheduling, and related companion behavior are controlled by the
LLM companion settings and the `AIRUNNER_LLM_*` environment variables
(see [Settings](Settings.md)). When the weather integration is installed
(`llm_weather` extra), weather prompts use the Open-Meteo API and require
a location; configure the zipcode and feature switches through
environment variables and the local settings file.

## Memory Options

Memory behavior is configured with environment variables (see
`AIRUNNER_MEM_*` in the shared settings package), for example attention
slicing, VAE slicing, tiled VAE, CPU offload, and sequential offload.
`PYTORCH_CUDA_ALLOC_CONF` is also supported by the underlying PyTorch
runtime.

## Downloading Models

Console commands are provided for downloads and maintenance:

```bash
airunner-hf-download --help
airunner-civitai-download --help
airunner-cleanup-llm-models --help
```

See `services/README.md` for the TTS, art-provider, and LLM streaming
details and their `curl` examples.
