# Deployment

Guide for running AI Runner headless. The service is a daemon with a
FastAPI HTTP/WebSocket API; consumers (for example airunnerweb) call it
over HTTP/WebSocket. The Qt desktop application is retired.

## Installation Profiles

- `core`, `llm-native`, `stt-native`, `art-python`, `tts-python-core`,
  `headless` (aggregate), `development` — service extras in
  `services/setup.py`.
- `desktop` — legacy extra name for a broader service profile; it does
  **not** install a GUI.
- `linux-release` — current Linux candidate aggregate (llm-native,
  stt-native, art-python, tts-python-core, llm_weather, search, nvidia,
  linux, postgresql); excludes the paused `airunner-tts-vendor`.
- Vendor-bearing aggregates (`all`, `all_dev`, `headless`, `desktop`,
  `tts-python`, `all_native`, `all_dev_native`, `windows`) inherit the
  `airunner-tts-vendor` dependency and are not available from the public
  indexes (issue #2413). `airunner-common~=6.1.8` is published from its
  own GitHub release; PyPI publication remains paused.

```bash
# Contributor checkout (approved dependency source required):
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -e "./services[development]" -e ./native
```

## Headless Server

```bash
airunner-headless                       # 127.0.0.1:8080
airunner-headless --host 0.0.0.0 --port 8080   # requires AIRUNNER_API_KEY
airunner-headless --insecure-no-auth  # not for network exposure
airunner-headless --ollama-mode       # Ollama-compatible on 11434
```

The headless command supervises a daemon; the daemon owns the external
HTTP API. Verify with `curl http://127.0.0.1:8080/health` and docs at
`/docs`.

## Service Management

```bash
airunner-service install --enable
airunner-service start
airunner-service status
airunner-service stop
airunner-service restart
airunner-service uninstall
```

`airunner-service` manages the background service (`install`,
`uninstall`, `start`, `stop`, `restart`, `status`); see
`services/src/airunner_services/service_manager.py`. The packaged systemd
unit is rendered via `deployment/systemd/install.sh` (the distributed
path is `./deployment/install_distributed.sh --role daemon --systemd`).

## systemd (Packaged Unit)

```bash
sudo bash deployment/systemd/install.sh
sudo systemctl daemon-reload
sudo systemctl enable airunner-headless
sudo systemctl start airunner-headless
sudo systemctl status airunner-headless
sudo journalctl -u airunner-headless -f
```

The rendered unit is a template: it resolves the bundle root, Python
executable, and runtime data directories. Overrides: `AIRUNNER_BUNDLE_ROOT`,
`AIRUNNER_PYTHON`, `AIRUNNER_DATA_DIR`. Layout defaults to
`~/.local/share/airunner` (`runtime/configs`, `runtime/logs`,
`runtime/sockets`, `cache`, `models`). The unit binds loopback
(`127.0.0.1`), sets `AIRUNNER_HEADLESS=1` and `AIRUNNER_LLM_ON=1`,
auto-restarts with a 10 s delay, and logs to stdout/stderr
(`journalctl`). Write daemon log files only when
`AIRUNNER_SAVE_LOG_TO_FILE=1`. See `deployment/systemd/README.md`.

## Docker

```bash
docker compose -f docker-compose.release.yml run --rm --service-ports airunner
```

The release Compose file pins
`ghcr.io/capsize-games/airunner/airunner:linux-headless`, binds host port
`127.0.0.1:8080`, and mounts `~/.local/share/airunner` and
`~/.cache/huggingface`. `--service-ports` is required to publish the port.
The dev Compose file (`docker-compose.dev.yml`) builds from the checkout
with source mounted read-only and requires staged reviewed inputs
(`AIRUNNER_DOCKER_REVIEWED_INPUTS`, plus `GH_TOKEN` for staging).

## API Server

Versioned routes live under `/api/v1` (for example
`POST /api/v1/llm/chat`, `POST /api/v1/llm/completion`,
`WS /api/v1/llm/stream`, `POST /api/v1/art/generate`,
`POST /api/v1/tts/synthesize`, `GET /health`). The daemon's API docs are
at `/docs` when the service is started via the daemon or headless
supervisor.

```bash
curl http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/docs >/dev/null
```

If `AIRUNNER_API_KEY` is set, send `X-API-Key` or
`Authorization: Bearer <key>`; non-loopback binds require it.

## Reverse Proxy (nginx)

Proxy to the loopback headless port (authentication via
`AIRUNNER_API_KEY`):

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

### API Server Lifecycle (Daemon)

The daemon (`airunner-daemon` / `airunner-headless` supervisor) creates
the API server on `host:port` from the daemon config (defaults
`127.0.0.1:8188` in the daemon config, `127.0.0.1:8080` for the headless
CLI default and the packaged systemd/Compose bindings; align them when
deploying). Lifecycle state is at `GET /health/daemon`. `airunner-service`
and the systemd units above are the supported service-management surfaces.

## Environment Variables

| Variable | Description | Default |
|---|---|---|
| `AIRUNNER_BASE_PATH` / `AIRUNNER_DATA_DIR` | Data directory | `~/.local/share/airunner` |
| `AIRUNNER_LOG_LEVEL` | Log level | `INFO` |
| `AIRUNNER_HTTP_HOST` / `AIRUNNER_HTTP_PORT` | Headless bind host/port | `127.0.0.1` / `8080` |
| `AIRUNNER_API_KEY` | API key (required off loopback) | unset |
| `AIRUNNER_INSECURE_NO_AUTH` | Disable auth | `0` |
| `AIRUNNER_OLLAMA_MODE` | Ollama-compatible mode | `0` |
| `MODEL_API_KEY`, `AIRUNNER_MUSE_*` | Meta Muse art provider | unset / documented defaults |
| `PYTORCH_CUDA_ALLOC_CONF` | PyTorch memory config | unset |

## Hardware Requirements

No validated general-purpose hardware or language support matrix is
defined; model and runtime requirements vary by workload. The package
metadata requires Python 3.13.3+ and the Linux CUDA profile uses the
CUDA 12.9 PyTorch stack. The native backend (`AIRUNNER_LLAMA_BACKEND`)
targets Linux x86_64; the CUDA profile is `cuda-sm120a` (compute
capability 12.0). Check `nvidia-smi` and `python -c "import torch; print(torch.cuda.is_available())"` on the operator machine.

## Troubleshooting

### Service Won't Start

1. `sudo journalctl -u airunner-headless -n 100`
2. Verify the rendered Python path and runtime data directory permissions.
3. Check that the configured port is free.

### GPU Not Detected

1. `nvidia-smi`, driver/CUDA presence.
2. `python -c "import torch; print(torch.cuda.is_available())"`.

### Out of Memory

Use a smaller model or quantization, reduce batch size, enable memory
efficient attention / CPU offload (`AIRUNNER_MEM_*`), or set
`PYTORCH_CUDA_ALLOC_CONF`.

## See Also

- [Installation](Installation-instructions.md)
- [Settings](Settings.md)
- [Architecture](Architecture.md)
