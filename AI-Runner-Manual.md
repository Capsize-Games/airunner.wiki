# AI Runner Manual

AI Runner is a headless service consisting of a daemon that manages model workers and a FastAPI HTTP/WebSocket API consumed by other applications (such as `airunnerweb`). Configure the service through environment variables, the daemon YAML config, and the local INI settings file; operate it with the `airunner-headless`, `airunner-daemon`, and `airunner-service` console commands.

## Starting the Service

```bash
airunner-headless
airunner-headless --host 127.0.0.1 --port 8080
```

`airunner-headless` connects to an existing daemon or supervises a managed daemon that exposes the HTTP API on `127.0.0.1:8080` by default. Binding to a non-loopback address requires `AIRUNNER_API_KEY`; `--insecure-no-auth` disables that check and must not be used for a network-facing deployment. Interactive OpenAPI docs are served at `/docs`.

Common flags (see `airunner-headless --help` and `services/src/airunner_services/bin/airunner_headless.py`):

- `--host` / `--port` (env: `AIRUNNER_HTTP_HOST`, `AIRUNNER_HTTP_PORT`): external bind host and port.
- `--daemon-config` (env: `AIRUNNER_DAEMON_CONFIG`): base daemon YAML config cloned for the session.
- `--connect-only`: verify an already running daemon without starting one.
- `--ollama-mode` (env: `AIRUNNER_OLLAMA_MODE=1`): serve Ollama-compatible (`/api/`) and OpenAI-compatible (`/v1/`) endpoints on port `11434`.
- `--model` (`-m`), `--art-model`, `--tts-model`, `--stt-model` (env: `AIRUNNER_LLM_MODEL_PATH`, `AIRUNNER_ART_MODEL_PATH`, `AIRUNNER_TTS_MODEL_PATH`, `AIRUNNER_STT_MODEL_PATH`): model paths to load; each flag also enables its service.
- `--enable-llm`, `--enable-art`, `--enable-tts`, `--enable-stt`: explicitly enable individual services.
- `--preload` / `--no-preload` (env: `AIRUNNER_PRELOAD`, `AIRUNNER_NO_PRELOAD`): load models at startup (`--preload`) or lazily on first request (default).

## HTTP and WebSocket API

Versioned routes are mounted under `/api/v1`, with legacy compatibility routes mounted at root (including `GET /health` and `POST /llm/generate`). Selected endpoints:

| Route | Purpose |
|---|---|
| `GET /health`, `GET /api/v1/health` | Service health check |
| `GET /api/v1/health/daemon` | Daemon lifecycle status |
| `POST /api/v1/llm/chat` | Non-streaming chat completion |
| `POST /api/v1/llm/completion` | Text completion |
| `WS /api/v1/llm/stream` | Streaming LLM WebSocket (supports optional `request_id`) |
| `POST /api/v1/daemon/runtimes/llm/cancel` | Cancel an active LLM stream by `request_id` |
| `POST /llm/generate` | Legacy NDJSON streaming LLM endpoint |
| `POST /api/v1/llm/rag/index`, `/reindex` | Document RAG indexing |
| `POST /api/v1/art/generate` | Image generation job (`provider`: `"local"` or `"muse"`) |
| `POST /api/v1/tts/synthesize` | Speech synthesis (WAV) |
| `GET /api/v1/tts/voices` | TTS voice catalog |
| `WS /api/v1/tts/ws` | Streaming TTS WebSocket |
| `WS /api/v1/events` | UwUChat-compatible bootstrap and RPC WebSocket |

Example HTTP requests:

```bash
# Health check
curl http://127.0.0.1:8080/health

# Non-streaming chat completion
curl -sS -X POST http://127.0.0.1:8080/api/v1/llm/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'

# Legacy NDJSON streaming generation
curl -N -X POST http://127.0.0.1:8080/llm/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Hello","action":"CHAT","stream":true}'
```

For streaming over `/api/v1/llm/stream`, connect with a WebSocket client. Messages accept an optional `request_id` (1 to 128 ASCII letters, digits, `.`, `_`, `:`, or `-`, starting with a letter or digit); when omitted, the server generates a UUID and echoes it in stream frames. Cancel an active stream by calling `POST /api/v1/daemon/runtimes/llm/cancel` with `{"request_id": "..."}` using the same auth and tenant namespace, or by disconnecting the socket.

## Authentication and Binding

- Loopback binding (`127.0.0.1`) is the default. Non-loopback binding without `AIRUNNER_API_KEY` is refused.
- When `AIRUNNER_API_KEY` is set, callers must pass it via `X-API-Key` or `Authorization: Bearer <key>`.
- `AIRUNNER_INSECURE_NO_AUTH=1` (`--insecure-no-auth`) disables authentication and must not be used on untrusted networks.

## Content Policy

Application content moderation is disabled by default. Set `AIRUNNER_CONTENT_POLICY_MODE=enforce` before startup to enable text and image policy enforcement. Accepted values are `disabled` and `enforce`; any other value is rejected at startup. In `enforce` mode, missing policy data or unavailable image evaluators fail closed. Set `AIRUNNER_CONTENT_SAFETY_ENFORCE_SIGNED=1` to require a signed policy corpus and trust store. See [UwU Chat Safety Architecture](UwuChat-Safety-Architecture.md) for details.

## Art

Image generation runs through `POST /api/v1/art/generate`. Callers select the provider per request with `provider`, with no silent fallback between providers:

- `provider="local"` (default): runs on the installed local art runtime.
- `provider="muse"`: calls the Meta image API (`muse-image-1.0` by default). Reads its credential only from `MODEL_API_KEY`; prompts leave the host. See `docs/art-providers.md` in the main repository.

The built-in art catalog contains one default local model: **Z-Image Turbo** (`Tongyi-MAI/Z-Image-Turbo`). SDXL, ControlNet, and art LoRA are not supported. Local art models live under `<AIRUNNER_BASE_PATH>/art/models/<version>/<pipeline>/` (default base path `~/.local/share/airunner`), for example `Z-Image Turbo/txt2img/`. See [Image Generation](Stable-Diffusion.md).

## LLM

Local LLM inference runs through the native `llama.cpp` sidecar backend. `AIRUNNER_LLAMA_BACKEND` accepts `auto` (default), `cpu`, or `cuda-sm120a`. The built-in LLM catalog includes `Qwen/Qwen3.5-9B` (default), `openai/gpt-oss-20b`, and the `intfloat/e5-large` embedding model. Run `airunner-headless --ollama-mode` to expose Ollama- and OpenAI-compatible routes on port `11434`.

### Mood and Weather

Companion mood tracking, conversation summaries, and related behavior are controlled by `AIRUNNER_LLM_*` environment variables (see [Settings](Settings.md)). When the `llm_weather` extra is installed, weather prompts use the Open-Meteo API and require a configured location (zipcode and coordinates on the user record).

## Memory Options

Diffusion memory controls (attention slicing, VAE slicing, tiled VAE, model/sequential CPU offload, ToMe SD, and per-service devices) are configured through environment variables and persisted memory settings. See [Settings](Settings.md) and [Performance Optimizations](Performance-Optimizations.md). `PYTORCH_CUDA_ALLOC_CONF` is also honored by PyTorch.

## Downloading Models

Console scripts handle model downloads and cleanup:

```bash
airunner-hf-download --help
airunner-civitai-download --help
airunner-cleanup-llm-models --help
```

See `services/README.md` in the main repository for additional TTS, art-provider, and streaming details.
