# AI Runner Settings

Configuration is layered: environment variables and `airunner-common` supply defaults, the daemon YAML config defines the runtime layout, and the local INI file at `<base>/config/settings.ini` stores service-owned settings (managed by `services/src/airunner_services/config/local_settings_store.py`). The standardized runtime layout (`runtime/configs`, `runtime/logs`, `runtime/sockets`, `cache`, `models`) is resolved by `services/src/airunner_services/config/runtime_layout.py`.

Base paths resolve in this order: explicit argument, `AIRUNNER_*` environment override, and finally the default under `~/.local/share/airunner` (`AIRUNNER_BASE_PATH`, also mirrored to `AIRUNNER_DATA_DIR`).

## Paths

- **`AIRUNNER_BASE_PATH` / `AIRUNNER_DATA_DIR`** (default: `~/.local/share/airunner`): base directory for runtime data, models, database, caches, and logs.
- **`AIRUNNER_RUNTIME_ROOT`** (default: `<base>/runtime`): root for managed runtime files (configs, logs, sockets).
- **`AIRUNNER_RUNTIME_CONFIG_DIR`**, **`AIRUNNER_RUNTIME_LOG_DIR`**, **`AIRUNNER_RUNTIME_SOCKET_DIR`** (defaults: `<base>/runtime/configs`, `logs`, `sockets`): daemon and sidecar config, log, and socket directories.
- **`AIRUNNER_CACHE_DIR` / `AIRUNNER_MODEL_DIR`** (defaults: `<base>/cache` and `<base>/models`; also configures `HF_HOME` and `TRANSFORMERS_CACHE`): runtime caches and model storage.
- **`AIRUNNER_DAEMON_CONFIG`** (default: `<base>/runtime/configs/daemon.yaml`): daemon YAML configuration cloned by `airunner-headless`.
- **`AIRUNNER_DATABASE_URL`** (read into `AIRUNNER_DB_URL`): SQLAlchemy database URL. Defaults to SQLite at `<base>/data/airunner.db` (`airunner.dev.db` in dev). PostgreSQL is supported in the full Linux release profile.

## Server and Authentication

- **`AIRUNNER_API_KEY`**: when set, callers must pass it via `X-API-Key` or `Authorization: Bearer <key>`. Required when binding to any non-loopback host.
- **`AIRUNNER_HTTP_HOST` / `AIRUNNER_HTTP_PORT`** (defaults: `127.0.0.1` and `8080`, or `11434` with `--ollama-mode`): external bind host and port for `airunner-headless`.
- **`AIRUNNER_INSECURE_NO_AUTH`** (CLI: `--insecure-no-auth`, default: `0`): disables API authentication. Do not use on untrusted networks.
- **`AIRUNNER_HEADLESS`**, **`AIRUNNER_HEADLESS_SERVER_HOST`**, **`AIRUNNER_HEADLESS_SERVER_PORT`**, **`AIRUNNER_RUNTIME_BIND_HOST`**: headless supervisor and runtime bind controls. The packaged systemd unit sets `AIRUNNER_HEADLESS=1` and `AIRUNNER_RUNTIME_BIND_HOST=127.0.0.1`.
- **`AIRUNNER_OLLAMA_MODE`** (CLI: `--ollama-mode`, default: `0`): enables Ollama-compatible (`/api/`) and OpenAI-compatible (`/v1/`) routes on port `11434`.
- **`AIRUNNER_LOG_LEVEL`** (default: `INFO`): Python logging level (`CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, `NOTSET`).

## Services and Models

- **`AIRUNNER_LLM_ON`**, **`AIRUNNER_TTS_ON`**, **`AIRUNNER_STT_ON`**, **`AIRUNNER_SD_ON`**: service enablement flags (default `0` in `airunner-common`; `airunner-headless` defaults all four to `1` unless overridden, and the packaged systemd unit sets `AIRUNNER_LLM_ON=1`).
- **`AIRUNNER_LLM_MODEL_PATH`**, **`AIRUNNER_ART_MODEL_PATH`**, **`AIRUNNER_TTS_MODEL_PATH`**, **`AIRUNNER_STT_MODEL_PATH`**: model paths to load; setting one also enables its corresponding service in `airunner-headless`.
- **`AIRUNNER_PRELOAD`** (default: `0`) / **`AIRUNNER_NO_PRELOAD`** (default: `0`): load models lazily on first request (default) or eagerly at startup (`AIRUNNER_PRELOAD=1` without `--no-preload`).
- **`AIRUNNER_LLAMA_BACKEND`** (default: `auto`): native `llama.cpp` sidecar backend selector; accepts `auto`, `cpu`, or `cuda-sm120a`.
- **`AIRUNNER_DEFAULT_LLM_HF_PATH`**: default Hugging Face LLM path override (unset by default; the built-in catalog default is `Qwen/Qwen3.5-9B`).
- **`AIRUNNER_DEFAULT_STT_HF_PATH`** (default: `Systran/faster-distil-whisper-large-v3`) and **`AIRUNNER_DEFAULT_STT_MODEL_FILENAME`** (default: `ggml-large-v3.bin`): default speech-to-text model.
- **`AIRUNNER_ART_ENABLED`** (default: `1`) and **`AIRUNNER_ART_MODEL_VERSION`**: art enablement and preferred version (falls back to scanning installed art models; built-in default is `Z-Image Turbo`).

## LLM Behavior and Providers

Environment variables read at startup by `airunner-common` and the LLM service layer:

- `AIRUNNER_LLM_AGENT_MAX_FUNCTION_CALLS` (default: `5`)
- `AIRUNNER_LLM_AGENT_UPDATE_MOOD_AFTER_N_TURNS` (default: `3`)
- `AIRUNNER_LLM_AGENT_SUMMARIZE_AFTER_N_TURNS` (default: `5`)
- `AIRUNNER_LLM_PERFORM_ANALYSIS` (default: `1`)
- `AIRUNNER_LLM_PERFORM_CONVERSATION_SUMMARY` (default: `1`)
- `AIRUNNER_LLM_PERFORM_CONVERSATION_RAG` (default: `1`)
- `AIRUNNER_LLM_USE_CHATBOT_MOOD` (default: `1`)
- `AIRUNNER_LLM_USE_WEATHER_PROMPT` (default: `1`)
- `AIRUNNER_LLM_USE_YARN` (default: `0`)
- `AIRUNNER_LLM_UPDATE_USER_DATA_ENABLED` (default: `1`)
- `AIRUNNER_LLM_DUPLICATE_TOOL_CALL_WINDOW` (default: `3`)
- `AIRUNNER_LLM_CHAT_STORE` (default: `db`)
- External provider credentials and model defaults: `OPENROUTER_API_KEY`, `AIRUNNER_LLM_OPENROUTER_MODEL` (default: `mistralai/mistral-7b-instruct:free`), and `OPENAI_API_KEY`.

## Image Generation and Art Providers

- **`AIRUNNER_DEFAULT_SCHEDULER`** (default: `DPM++ 2M Karras`): default scheduler name in `airunner-common`.
- **`AIRUNNER_MIN_NUM_INFERENCE_STEPS_IMG2IMG`** (default: `3`): minimum step floor for img2img requests.
- **`AIRUNNER_MAX_SEED`** (default: `4294967295`): maximum random seed value.
- **`AIRUNNER_ART_PIPELINE`**, **`AIRUNNER_ART_SCHEDULER`**, **`AIRUNNER_ART_USE_COMPEL`**: optional art runtime overrides.

Meta Muse cloud provider (`provider="muse"`, see `docs/art-providers.md` in the main repository):

- **`MODEL_API_KEY`**: Meta API key (required for `provider="muse"`; leave empty to keep Muse disabled).
- **`AIRUNNER_MUSE_BASE_URL`** (default: `https://api.meta.ai/v1`): Muse API base URL.
- **`AIRUNNER_MUSE_MODEL`** (default: `muse-image-1.0`): Muse model name.
- **`AIRUNNER_MUSE_TIMEOUT_S`**: request and URL-fetch timeout in seconds.
- **`AIRUNNER_MUSE_MAX_IMAGE_BYTES`**: maximum decoded image size in bytes.
- **`AIRUNNER_MUSE_MAX_IMAGES_PER_JOB`** (default: `8`): cap on images per Muse job.

## Content Policy

- **`AIRUNNER_CONTENT_POLICY_MODE`** (default: `disabled`): accepted values are `disabled` and `enforce`; any other value fails startup.
- **`AIRUNNER_CONTENT_SAFETY_ENFORCE_SIGNED`** (default: false): accepts `1`/`true`/`yes`/`on` or `0`/`false`/`no`/`off`; requires a signed bundled policy corpus and trust store when true.
- **`AIRUNNER_CONTENT_SAFETY_SEMANTIC`** (default: false): enables the optional best-effort semantic judge in `enforce` mode.
- **`AIRUNNER_CONTENT_SAFETY_CONTEXTUAL`** (default: false): enables the optional fail-closed contextual evaluator (`Qwen/Qwen3Guard-Gen-0.6B`) in `enforce` mode.

## TTS

- **`AIRUNNER_TTS_MODEL_TYPE`**: optional default TTS renderer override. Headless requests on `POST /api/v1/tts/synthesize` select `model_type="Espeak"` explicitly; OpenVoice is deferred from `linux-release`. See [Text-to-Speech](Text-to-Speech.md).

## Identity and Links

- **`AIRUNNER_ORGANIZATION`** (default: `Capsize LLC`)
- **`AIRUNNER_APPLICATION_NAME`** (default: `AI Runner`)
- **`AIRUNNER_BUG_REPORT_LINK`**, **`AIRUNNER_VULNERABILITY_REPORT_LINK`**, **`AIRUNNER_DISCUSSIONS_URL`**

## Memory, Database, and Logging

- **Diffusion memory toggles** (read by `airunner-common` into `AIRUNNER_MEM_*` constants): `AIRUNNER_USE_LAST_CHANNELS`, `AIRUNNER_USE_ATTENTION_SLICING`, `AIRUNNER_USE_ENABLE_VAE_SLICING`, `AIRUNNER_USE_ACCELERATED_TRANSFORMERS`, `AIRUNNER_USE_TILED_VAE`, `AIRUNNER_ENABLE_MODEL_CPU_OFFLOAD`, `AIRUNNER_USE_ENABLE_SEQUENTIAL_CPU_OFFLOAD`, `AIRUNNER_USE_TOME_SD`, `AIRUNNER_TOME_SD_RATIO`, `AIRUNNER_DISABLE_FLASH_ATTENTION`.
- **Per-service device overrides**: `AIRUNNER_MEM_SD_DEVICE`, `AIRUNNER_MEM_LLM_DEVICE`, `AIRUNNER_MEM_TTS_DEVICE`, `AIRUNNER_MEM_STT_DEVICE`, plus PyTorch's `PYTORCH_CUDA_ALLOC_CONF`.
- **Database**: `AIRUNNER_DB_NAME`, `AIRUNNER_DATABASE_URL`, `AIRUNNER_DB_TENANCY` (default: `single`).
- **Logging**: `AIRUNNER_LOG_FILE` (default: `<base>/airunner.log`), `AIRUNNER_SAVE_LOG_TO_FILE` (default: `0`; systemd captures stdout/stderr via `journalctl`).
