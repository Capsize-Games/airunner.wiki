# Installation

AI Runner is a headless service consisting of a daemon and a FastAPI HTTP/WebSocket API. There is no desktop GUI. The published Python packages are `airunner-services` and `airunner-native`; shared contracts live in `airunner-common` (`~=6.1.8`, published on PyPI), and native `llama.cpp` and `whisper.cpp` sidecar binaries are published from [`Capsize-Games/airunner-native`](https://github.com/Capsize-Games/airunner-native).

Python 3.13.3 or newer is required (Linux CI uses 3.13.5). The Linux CUDA profile pins the CUDA 12.9 PyTorch stack (`cu129`). See the repository [`README.md`](https://github.com/Capsize-Games/airunner/blob/master/README.md) and [`services/setup.py`](https://github.com/Capsize-Games/airunner/blob/master/services/setup.py) for the exact dependency pins and extras.

## Dependency Status

- `airunner-common~=6.1.8` resolves from PyPI.
- `facehuggershield` is optional via the `legacy-shield` extra and is excluded from `linux-release`.
- Extras that depend on `airunner-tts-vendor` (`all`, `all_dev`, `all_native`, `all_dev_native`, `headless`, `desktop`, `tts-python`, `windows`, and explicit OpenVoice/Melo extras) are not installable from public PyPI while `airunner-tts-vendor` publication remains unresolved (issue [#2413](https://github.com/Capsize-Games/airunner/issues/2413)). Do not use `pip install airunner[all]` or `pip install airunner-services[all]`.
- The `linux-release` profile is the current Linux candidate aggregate. It selects `tts-python-core` (excluding `airunner-tts-vendor`; OpenVoice and Melo are deferred) and uses the offline V6 hash lock for release builds.
- The `desktop` extra name is retained for compatibility as a broader service profile; it does not install a GUI.

## Option 1: Contributor Checkout (uv)

From a checkout of `Capsize-Games/airunner`:

```bash
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -e "./services[development]" -e ./native
.venv/bin/python -m pytest services/tests/test_service_bootstrap.py -q
```

To install the optional stdio MCP server for image generation (`airunner-mcp`), add the `mcp` extra (`-e "./services[mcp]"`); see `docs/mcp-image-generation.md` in the main repository.

To install the repo-local runtime and pinned native sidecars from `Capsize-Games/airunner-native`, use `./scripts/install.sh` (or `./scripts/install.sh --sidecars-cuda` to build CUDA sidecars from the pinned tag).

## Option 2: Docker (Headless Service)

The root `Dockerfile` builds the headless service on NVIDIA CUDA 12.9.2 (`nvidia/cuda:12.9.2-devel-ubuntu24.04`) using `AIRUNNER_INSTALL_PROFILES=linux-release`. Two Compose files are provided:

- `docker-compose.dev.yml`: builds from the checkout and mounts `./services` and `./native` read-only. It requires staged reviewed release inputs (`AIRUNNER_DOCKER_REVIEWED_INPUTS`), staged with `scripts/stage_docker_release_inputs.py` and a `GH_TOKEN` that can read the repository's Actions artifacts.
- `docker-compose.release.yml`: references `ghcr.io/capsize-games/airunner/airunner:linux-headless` with no source mounts. Automated GHCR image publishing in `.github/workflows/docker-release.yml` is currently deferred pending full OS/Python input review (issue [#2449](https://github.com/Capsize-Games/airunner/issues/2449)).

Both Compose files bind `127.0.0.1:8080`, mount `~/.local/share/airunner` and `~/.cache/huggingface`, and require `--service-ports` when invoked with `docker compose run`:

```bash
# Development build from checkout with staged reviewed inputs
inputs="$(mktemp -d /tmp/airunner-docker-inputs.XXXXXX)"
python scripts/stage_docker_release_inputs.py --output-dir "$inputs"
AIRUNNER_DOCKER_REVIEWED_INPUTS="$inputs" \
  docker compose -f docker-compose.dev.yml run --rm --service-ports airunner

# Release Compose file (requires published or locally tagged image)
docker compose -f docker-compose.release.yml run --rm --service-ports airunner
```

Copy `.env.example` to `.env` to set `UID` and `GID` if your host IDs differ from `1000`, or to supply `MODEL_API_KEY` for the optional Meta Muse art provider. Only bind to a non-loopback interface (`0.0.0.0:8080:8080`) with `AIRUNNER_API_KEY` set.

## Option 3: Distributed Daemon and systemd

The distributed installer creates a daemon virtual environment and renders the systemd unit with the resolved install root and Python executable:

```bash
./deployment/install_distributed.sh --role daemon --systemd
```

`daemon` is the only supported role. To render the unit manually for an existing bundle or virtual environment layout:

```bash
sudo bash deployment/systemd/install.sh
sudo systemctl daemon-reload
sudo systemctl enable airunner-headless
sudo systemctl start airunner-headless
curl http://127.0.0.1:8080/health
```

The rendered service binds loopback by default, uses the runtime layout under `~/.local/share/airunner` (`runtime/configs`, `runtime/logs`, `runtime/sockets`, `cache`, `models`), and logs to stdout/stderr for `journalctl` unless `AIRUNNER_SAVE_LOG_TO_FILE=1` is set. See [Deployment](Deployment.md) and `deployment/systemd/README.md` in the main repository.

## Running Locally

```bash
airunner-headless                      # 127.0.0.1:8080
airunner-headless --port 9000          # custom port
airunner-headless --ollama-mode        # Ollama-compatible API on 11434
airunner-headless --connect-only --host 127.0.0.1 --port 8080
```

Binding to a non-loopback host requires `AIRUNNER_API_KEY`. The `--insecure-no-auth` flag disables that check and must not be used on network-facing deployments.
