# Installation

AI Runner is a headless service (daemon plus FastAPI HTTP/WebSocket API).
There is no Qt desktop application to install. The published Python package
is `airunner-services`; the shared contracts package `airunner-common`
(>=6.1.8, published from its own GitHub release; PyPI publication remains
paused) and the `airunner-native` sidecar repository are separate.

Python 3.13.3 or newer is required. The Linux CUDA profile pins the
CUDA 12.9 PyTorch stack (`cu129`); CPU-only operation is not a Linux v1
release target. See the root [README](https://github.com/Capsize-Games/airunner/blob/master/README.md)
("Install and dependency status") and `services/setup.py` for the exact
extras.

## Dependency Status (Read First)

- The vendor-bearing extras (`all`, `headless`, `desktop`, `tts-python`,
  and related aggregates) depend on the paused `airunner-tts-vendor`
  distribution and are not available from the configured public indexes
  (issue #2413). Do not use `pip install airunner[all]` or
  `pip install airunner-services[all]`.
- The `linux-release` profile is the current Linux candidate aggregate
  and excludes `airunner-tts-vendor` (OpenVoice/Melo deferred). Its V6
  hash lock (244 reviewed inputs) is for offline hash-pinned installs;
  it does not imply clean public-index resolution for other profiles.
- The `desktop` extra name is legacy; it does not install a GUI.
- Before any install, confirm the required dependencies are available from
  an approved package source.

## Option 1: Contributor / Checkout Development (uv)

From a checkout of the repository:

```bash
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -e "./services[development]" -e ./native
.venv/bin/python -m pytest services/tests/test_service_bootstrap.py -q
```

The `mcp` extra adds the `airunner-mcp` stdio server for image generation;
see `docs/mcp-image-generation.md` in the repository.

## Option 2: Docker (Headless Service)

The Dockerfile builds the headless service only (NVIDIA CUDA 12.9 on
Ubuntu 24.04). Two Compose files are provided:

- `docker-compose.dev.yml`: builds from the checkout and mounts
  `services/`/`native/` source read-only. It requires staged reviewed
  inputs (`AIRUNNER_DOCKER_REVIEWED_INPUTS`, stage via
  `python scripts/stage_docker_release_inputs.py --output-dir "$inputs"`
  with `GH_TOKEN` in the environment).
- `docker-compose.release.yml`: runs the published image
  `ghcr.io/capsize-games/airunner/airunner:linux-headless` with no source
  mounts. Registry availability has not been verified in the current
  documentation update.

Both bind `127.0.0.1:8080` (loopback only), mount `~/.local/share/airunner`
and `~/.cache/huggingface`, and require `--service-ports`:

```bash
# Release image exactly as built:
docker compose -f docker-compose.release.yml run --rm --service-ports airunner

# Checkout build with local source mounts (needs staged inputs, see root README):
inputs="$(mktemp -d /tmp/airunner-docker-inputs.XXXXXX)"
python scripts/stage_docker_release_inputs.py --output-dir "$inputs"
AIRUNNER_DOCKER_REVIEWED_INPUTS="$inputs" \
  docker compose -f docker-compose.dev.yml run --rm --service-ports airunner
```

Expose the API on all interfaces only with authentication set, for
example by changing the port binding to `0.0.0.0:8080:8080` and setting
`AIRUNNER_API_KEY` (with `MODEL_API_KEY` for the optional Muse art
provider). Set `UID`/`GID` in `.env` when your host IDs differ from 1000.

## Option 3: Distributed Daemon / systemd

The distributed install creates a daemon venv and renders the systemd
unit with the actual bundle root and Python path:

```bash
./deployment/install_distributed.sh --role daemon --systemd
```

There is only a `daemon` role (`gui-client` was removed). Render the
service template directly only for a manual bundle layout:

```bash
sudo bash deployment/systemd/install.sh
sudo systemctl daemon-reload
sudo systemctl enable airunner-headless
sudo systemctl start airunner-headless
curl http://127.0.0.1:8080/health
```

The service binds loopback by default, uses the runtime layout under
`~/.local/share/airunner` (`runtime/configs`, `runtime/logs`,
`runtime/sockets`, `cache`, `models`), and records logs in `journalctl`
(unless `AIRUNNER_SAVE_LOG_TO_FILE=1`). See
[Deployment](Deployment.md) and `deployment/systemd/README.md`.

## Running Locally (No Docker)

```bash
airunner-headless                      # 127.0.0.1:8080
airunner-headless --port 9000          # custom port
airunner-headless --ollama-mode        # Ollama-compatible on 11434
airunner-headless --connect-only --host 127.0.0.1 --port 8080
```

Binding to a non-loopback host requires `AIRUNNER_API_KEY`.
`--insecure-no-auth` disables that requirement and must not be used for a
network-facing service.

## What Used to Be Documented (Removed)

The Qt desktop install paths are gone: no compiled desktop app, no
`curl .../install.sh | bash` one-liner that launches a GUI, no
`airunner` desktop command, no `airunner-setup` wizard, no Wayland/
`qt6-*` system packages, and no `pip install airunner[all]`. The
`airunner-headless` supervisor replaces them. WSLg/XDG/Qt environment
blocks no longer apply.
