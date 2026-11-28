## AI Runner Settings

Configuration is layered: environment variables and the shared contracts
package `airunner-common` supply defaults, the daemon config supplies the
runtime layout, and the local INI file at
`<base>/config/settings.ini` stores service-owned settings (read and
written by `services/src/airunner_services/config/local_settings_store.py`).
The standardized runtime layout (`runtime/configs`, `runtime/logs`,
`runtime/sockets`, `cache`, `models`) is resolved by
`services/src/airunner_services/config/runtime_layout.py`.

Base paths resolve in this order: explicit argument, then the
`AIRUNNER_*` environment override, then the default under
`~/.local/share/airunner` (`AIRUNNER_BASE_PATH`, also mirrored to
`AIRUNNER_DATA_DIR`).

There is no settings GUI. The color, theme, brush, and file-dialog
entries from the retired desktop app are not settings in the headless
service and are omitted here.

--- 

## Paths

**`AIRUNNER_BASE_PATH` / `AIRUNNER_DATA_DIR`**
- **Default:** `~/.local/share/airunner`
- **Description:** Base directory for runtime data, models, database, caches, and logs.

**`AIRUNNER_RUNTIME_ROOT`**
- **Default:** `<base>/runtime`
- **Description:** Root for managed runtime files (configs, logs, sockets).

**`AIRUNNER_RUNTIME_CONFIG_DIR` / `_LOG_DIR` / `_SOCKET_DIR`**
- **Defaults:** `<base>/runtime/configs`, `logs`, `sockets`.
- **Description:** Daemon and sidecar config, log, and socket directories.

**`AIRUNNER_CACHE_DIR` / `AIRUNNER_MODEL_DIR`** (also `HF_HOME`, `TRANSFORMERS_CACHE`)
- **Defaults:** `<base>/cache` and `<base>/models`.
- **Description:** Runtime caches (including the Hugging Face cache) and model storage.

**`AIRUNNER_DAEMON_CONFIG`**
- **Default:** `<base>/runtime/configs/daemon.yaml`
- **Description:** Daemon config the headless supervisor clones for a session.

**`AIRUNNER_DB_URL`** (via `AIRUNNER_DATABASE_URL`)
- **Description:** SQLAlchemy database URL. Defaults to SQLite at
  `<base>/data/airunner.db` (`airunner.dev.db` in dev). PostgreSQL is
  supported only by the full Linux release profile.

--- 

## Server and Authentication

**`AIRUNNER_API_KEY`**
- **Description:** When set, callers must pass it via `X-API-Key` or
  `Authorization: Bearer <key>`. Required to bind to a non-loopback host.

**`AIRUNNER_HTTP_HOST` / `AIRUNNER_HTTP_PORT`**
- **Defaults:** `127.0.0.1` and `8080` (11434 in `--ollama-mode`).
- **Description:** Headless bind address and external API port. `no
  PREFETCH` equivalents etc. resolve through the headless parser.

**`AIRUNNER_INSECURE_NO_AUTH` / `--insecure-no-auth`**
- **Description:** Disables API authentication. Not for network exposure.

**`AIRUNNER_HEADLESS`**, **`AIRUNNER_HEADLESS_SERVER_HOST` / `_PORT`**
- **Description:** Headless mode and server host/port. The systemd unit
  sets `AIRUNNER_HEADLESS=1` and loopback `AIRUNNER_RUNTIME_BIND_HOST=127.0.0.1`.

**`AIRUNNER_LOG_LEVEL`**
- **Default:** `INFO`.
- **Description:** Daemon log level.

--- 

## Services and Models

**`AIRUNNER_LLM_ON`**, **`AIRUNNER_TTS_ON`**, **`AIRUNNER_STT_ON`**, **`AIRUNNER_SD_ON`**
- **Description:** Service enablement flags (`AIRUNNER_LLM_ON` defaults to
  `0` in the library, `1` in the packaged systemd unit).

**`AIRUNNER_LLM_MODEL_PATH`**, **`AIRUNNER_ART_MODEL_PATH`**,
**`AIRUNNER_TTS_MODEL_PATH`**, **`AIRUNNER_STT_MODEL_PATH`**
- **Description:** Model paths to preload; each also enables its service.

**`AIRUNNER_NO_PRELOAD`** (default `1`) / **`AIRUNNER_PRELOAD`**
- **Description:** Load models on first request (default) or at startup.

**`AIRUNNER_DEFAULT_LLM_HF_PATH`**
- **Description:** Default Hugging Face LLM path (or `AIRUNNER_LLM_MODEL_PATH`
  for compatibility). Currently unset by default; the built-in catalog
  default is `Qwen/Qwen3.5-9B`.

**`AIRUNNER_DEFAULT_STT_HF_PATH`**
- **Default:** `Systran/faster-distil-whisper-large-v3` with
  `AIRUNNER_DEFAULT_STT_MODEL_FILENAME=ggml-large-v3.bin`.
- **Description:** Default speech-to-text model. (The retired `openai/whisper-tiny`
  default no longer applies.)

**`AIRUNNER_ART_ENABLED`** (default `1`); **`AIRUNNER_ART_MODEL_PATH`**; **`AIRUNNER_ART_MODEL_VERSION`**
- **Description:** Art enablement, art model path, and preferred version (falls back to the installed scan, defaulting to `Z-Image Turbo`).

--- 

## LLM Behavior and Prompts

All LLM settings are environment variables consumed by the shared
package; the headless service reads them at startup. Representative
variables: `AIRUNNER_LLM_AGENT_MAX_FUNCTION_CALLS` (default `5`),
`AIRUNNER_LLM_AGENT_UPDATE_MOOD_AFTER_N_TURNS` (default `3`),
`AIRUNNER_LLM_AGENT_SUMMARIZE_AFTER_N_TURNS` (default `5`),
`AIRUNNER_LLM_PERFORM_ANALYSIS` (default `1`),
`AIRUNNER_LLM_PERFORM_CONVERSATION_SUMMARY` (default `1`),
`AIRUNNER_LLM_PERFORM_CONVERSATION_RAG` (default `1`),
`AIRUNNER_LLM_USE_CHATBOT_MOOD` (default `1`),
`AIRUNNER_LLM_USE_WEATHER_PROMPT` (default `1`),
`AIRUNNER_LLM_USE_YARN` (default `0`), and prompt-template overrides
`AIRUNNER_DEFAULT_*_SYSTEM_PROMPT` / guardrail variables. External LLM
backends are opt-in: `AIRUNNER_LLM_USE_OPENROUTER` with
`AIRUNNER_LLM_OPENROUTER_MODEL` / `AIRUNNER_LLM_OPENROUTER_API_KEY`, and
`AIRUNNER_LLM_USE_OPENAI` with `AIRUNNER_LLM_OPENAI_API_KEY`.

--- 

## Image Generation

**`AIRUNNER_DEFAULT_SCHEDULER`** (default `DPM++ 2M Karras`) and
**`AIRUNNER_MIN_NUM_INFERENCE_STEPS_IMG2IMG`** (default `3`) remain in
the shared settings, as do `AIRUNNER_MAX_SEED` (default `4294967295`) and
optional `AIRUNNER_SD_DEFAULT_VAE_PATH`. The built-in art catalog default
is Z-Image Turbo; the SDXL-era negative-prompt entries and ControlNet /
LoRA entries are removed. Art uses `V6` v1 conventions: inference stereo
steps etc. are validated by the runtime.

--- 

## Art Providers (Muse)

**`MODEL_API_KEY`**; **`AIRUNNER_MUSE_BASE_URL`** (default
`https://api.meta.ai/v1`), **`AIRUNNER_MUSE_MODEL`** (default
`muse-image-1.0`), **`AIRUNNER_MUSE_TIMEOUT_S`**,
**`AIRUNNER_MUSE_MAX_IMAGE_BYTES`**, **`AIRUNNER_MUSE_MAX_IMAGES_PER_JOB`**
(default `8`). See `docs/art-providers.md`.

--- 

## Content Policy

**`AIRUNNER_CONTENT_POLICY_MODE`**: `disabled` (default) or `enforce`.
**`AIRUNNER_CONTENT_SAFETY_ENFORCE_SIGNED`**: `1`/`true`/`yes`/`on` for
signed bundled policy (accepts `1`, `true`, `yes`, `on` as true and `0`,
`false`, `no`, `off` as false).

--- 

## TTS

**`AIRUNNER_TTS_MODEL_TYPE`** selects the renderer. The headless eSpeak
CLI renderer is explicit (`model_type=Espeak` on `POST /api/v1/tts/synthesize`).
OpenVoice/Melo are deferred from the `linux-release` profile.

--- 

## Identity and Links

**`AIRUNNER_ORGANIZATION`** (default `Capsize LLC`),
**`AIRUNNER_APPLICATION_NAME`** (default `AI Runner`),
`AIRUNNER_BUG_REPORT_LINK`, `AIRUNNER_VULNERABILITY_REPORT_LINK`,
`AIRUNNER_DISCUSSIONS_URL`.

--- 

## Advanced Settings

- **Memory:** `AIRUNNER_MEM_USE_ATTENTION_SLICING`, `..._VAE_SLICING`,
  `..._TILED_VAE`, `..._CPU_OFFLOAD` / `..._SEQUENTIAL_CPU_OFFLOAD`,
  `..._TOME_SD` (+ `..._TOME_SD_RATIO`), `..._SD_DEVICE` and per-service
  devices, `AIRUNNER_DISABLE_FLASH_ATTENTION`, and `PYTORCH_CUDA_ALLOC_CONF`.
- **Database:** `AIRUNNER_DB_NAME`, `AIRUNNER_DB_URL` /
  `AIRUNNER_DATABASE_URL`.
- **Logging:** `AIRUNNER_LOG_FILE`, `AIRUNNER_SAVE_LOG_TO_FILE` (default
  `0`; systemd logs to stdout/stderr via `journalctl`).
