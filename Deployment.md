# Deployment

This guide covers running AI Runner as a headless service. The daemon exposes a FastAPI HTTP and WebSocket API consumed by applications such as `airunnerweb`.

## Installation Profiles

Service extras are declared in `services/setup.py`:

- `core`, `llm-native`, `stt-native`, `art-python`, `tts-python-core`, `development`, `mcp`, `postgresql`: individual and contributor extras.
- `linux-release`: current Linux candidate aggregate (`llm-native`, `stt-native`, `art-python`, `tts-python-core`, `llm_weather`, `search`, `nvidia`, `linux`, `postgresql`); excludes `airunner-tts-vendor`.
- `desktop`: legacy extra name for a broader service profile; it does not install a GUI.
- Vendor-bearing aggregates (`all`, `all_dev`, `all_native`, `all_dev_native`, `headless`, `desktop`, `tts-python`, `windows`) inherit `airunner-tts-vendor` and cannot resolve from public indexes while its publication remains unresolved (issue [#2413](https://github.com/Capsize-Games/airunner/issues/2413)). `airunner-common~=6.1.8` resolves from PyPI.

```bash
# Contributor checkout
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -e "./services[development]" -e ./native
```

## Headless Server

```bash
airunner-headless                             # 127.0.0.1:8080
airunner-headless --host 0.0.0.0 --port 8080  # requires AIRUNNER_API_KEY
airunner-headless --insecure-no-auth          # not for network exposure
airunner-headless --ollama-mode               # Ollama-compatible on 11434
```

`airunner-headless` supervises a daemon that owns the external HTTP API. Verify health with `curl http://127.0.0.1:8080/health` and inspect OpenAPI docs at `/docs`.

## Service Management

```bash
airunner-service install --enable
airunner-service start
airunner-service status
airunner-service stop
airunner-service restart
airunner-service uninstall
```

`airunner-service` manages the background service (`services/src/airunner_services/service_manager.py`). For Linux distributed daemon deployments, use `./deployment/install_distributed.sh --role daemon --systemd`, which creates the daemon virtual environment and renders the systemd unit via `deployment/systemd/install.sh`.

## systemd (Packaged Unit)

```bash
sudo bash deployment/systemd/install.sh
sudo systemctl daemon-reload
sudo systemctl enable airunner-headless
sudo systemctl start airunner-headless
sudo systemctl status airunner-headless
sudo journalctl -u airunner-headless -f
```

The rendered unit template resolves the bundle root, Python executable, and runtime data directories. Supported overrides before rendering are `AIRUNNER_BUNDLE_ROOT`, `AIRUNNER_PYTHON`, and `AIRUNNER_DATA_DIR`. The layout defaults to `~/.local/share/airunner` (`runtime/configs`, `runtime/logs`, `runtime/sockets`, `cache`, `models`). The unit binds loopback (`127.0.0.1`), sets `AIRUNNER_HEADLESS=1` and `AIRUNNER_LLM_ON=1`, auto-restarts with a 10-second delay, and logs to stdout/stderr (`journalctl`). Daemon log files are written only when `AIRUNNER_SAVE_LOG_TO_FILE=1`. See `deployment/systemd/README.md` in the main repository.

## Docker

```bash
# Development build from checkout (requires staged reviewed inputs and GH_TOKEN)
inputs="$(mktemp -d /tmp/airunner-docker-inputs.XXXXXX)"
python scripts/stage_docker_release_inputs.py --output-dir "$inputs"
AIRUNNER_DOCKER_REVIEWED_INPUTS="$inputs" \
  docker compose -f docker-compose.dev.yml run --rm --service-ports airunner

# Published or locally tagged release image
docker compose -f docker-compose.release.yml run --rm --service-ports airunner
```

`docker-compose.release.yml` references `ghcr.io/capsize-games/airunner/airunner:linux-headless` (automated GHCR pushing in `.github/workflows/docker-release.yml` is currently deferred under issue [#2449](https://github.com/Capsize-Games/airunner/issues/2449)). Both Compose files bind `127.0.0.1:8080`, mount `~/.local/share/airunner` and `~/.cache/huggingface`, and require `--service-ports` to publish the host port.

## API Server and Daemon Lifecycle

Versioned routes live under `/api/v1`, including `POST /api/v1/llm/chat`, `POST /api/v1/llm/completion`, `WS /api/v1/llm/stream`, `POST /api/v1/art/generate`, `POST /api/v1/tts/synthesize`, `GET /api/v1/health`, and `GET /api/v1/health/daemon` (with `GET /health` also mounted at root).

```bash
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/api/v1/health/daemon
```

If `AIRUNNER_API_KEY` is set, send `X-API-Key` or `Authorization: Bearer <key>`. Non-loopback binds require `AIRUNNER_API_KEY`.

`DaemonConfig` (`services/src/airunner_services/runtimes/daemon_config.py`) defaults to `127.0.0.1:8188` when started directly via `airunner-daemon`, while `airunner-headless`, systemd, and Docker Compose bind `127.0.0.1:8080`. Align ports explicitly when combining them.

## Reverse Proxy (nginx)

Proxy external traffic to the loopback headless port and pass `X-API-Key`:

```nginx
server {
    listen 80;
    server_name ai.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-API-Key $upstream_api_key;
    }
}
```

## Key Environment Variables

| Variable | Description | Default |
|---|---|---|
| `AIRUNNER_BASE_PATH` / `AIRUNNER_DATA_DIR` | Data directory | `~/.local/share/airunner` |
| `AIRUNNER_LOG_LEVEL` | Log level | `INFO` |
| `AIRUNNER_HTTP_HOST` / `AIRUNNER_HTTP_PORT` | Headless bind host and port | `127.0.0.1` / `8080` |
| `AIRUNNER_API_KEY` | API key (required off loopback) | unset |
| `AIRUNNER_INSECURE_NO_AUTH` | Disable auth | `0` |
| `AIRUNNER_OLLAMA_MODE` | Ollama-compatible mode on port 11434 | `0` |
| `AIRUNNER_LLAMA_BACKEND` | Native llama.cpp backend (`auto`, `cpu`, `cuda-sm120a`) | `auto` |
| `MODEL_API_KEY`, `AIRUNNER_MUSE_*` | Meta Muse art provider | unset / documented defaults |
| `PYTORCH_CUDA_ALLOC_CONF` | PyTorch CUDA allocator config | unset |

## Hardware Notes

Model and runtime requirements vary by workload; the repository does not define a single hardware or language support matrix. Package metadata requires Python 3.13.3+, and the Linux CUDA profile pins the CUDA 12.9 PyTorch stack. The native CUDA llama.cpp profile (`cuda-sm120a`) targets Linux x86_64 with compute capability 12.0. Verify GPU availability on the host with `nvidia-smi` and `python -c "import torch; print(torch.cuda.is_available())"`.

## Troubleshooting

### Service Won't Start

1. Check logs: `sudo journalctl -u airunner-headless -n 100`.
2. Verify the rendered Python path and runtime data directory permissions.
3. Confirm the configured port is free.

### GPU Not Detected

1. Check driver and GPU visibility with `nvidia-smi`.
2. Verify PyTorch CUDA support with `python -c "import torch; print(torch.cuda.is_available())"`.

### Out of Memory

Use a smaller model or lower quantization, reduce batch size, enable diffusion memory-saving toggles (such as `AIRUNNER_USE_ATTENTION_SLICING`, `AIRUNNER_USE_ENABLE_VAE_SLICING`, or `AIRUNNER_ENABLE_MODEL_CPU_OFFLOAD`; see [Settings](Settings.md)), or tune `PYTORCH_CUDA_ALLOC_CONF`.

## See Also

- [Installation](Installation-instructions.md)
- [Settings](Settings.md)
- [Architecture](Architecture.md)
