# AI Runner CI/CD Pipeline

This document describes the Continuous Integration and Continuous Deployment automation in this repository. AI Runner ships a headless daemon and FastAPI service; there are no desktop application builds.

## Overview

The repository uses GitHub Actions for CI and release automation, Docker for the headless server image, and PyPI plus Debian packaging for distribution. The pipeline verifies code with the Hybrid Runtime CI workflow, reviews dependencies on pull requests, and builds release artifacts through the PyPI Distribution and CORE Debian candidate workflows.

## Repository layout the pipeline builds

- `services/` — the daemon, FastAPI routes, runtime orchestration, downloads, and persistence (`airunner-services`).
- `native/` — the Python launcher and runtime layout helpers (`airunner-native` entry point `airunner-native`).
- `airunner-common` — a separate repository providing shared contracts and settings.
- `Dockerfile` at the repository root — the headless server image. It is based on `nvidia/cuda:12.9.2-devel-ubuntu24.04` and defaults to `ARG AIRUNNER_INSTALL_PROFILES=linux-release`.
- `docker-compose.dev.yml` and `docker-compose.release.yml` — checkout development and published-image configurations. Both bind `127.0.0.1:8080`.
- `deployment/systemd/` — systemd unit templates for the headless server.

## GitHub Actions workflows

All workflow files live in `.github/workflows/`. The workflow names (`name:` field) are:

| Workflow | File |
|---|---|
| `CORE Debian candidate` | `core-debian-candidate.yml` |
| `CUDA native build bootstrap` | `cuda-build-image-inventory.yml` |
| `CUDA wheel notice-complete candidate` | `cuda-notice-complete-candidate.yml` |
| `Dependency review` | `dependency-review.yml` |
| `Docker Release` | `docker-release.yml` |
| `Hybrid Runtime CI` | `eval-tests.yml` |
| `libzim candidate validation` | `libzim-candidate-validation.yml` |
| `PyPI Distribution` | `pypi-dispatch.yml` |
| `Runtime wheel hardening candidates` | `runtime-wheel-hardening.yml` |
| `Triton redistributable subset candidate` | `triton-subset-candidate.yml` |

### Hybrid Runtime CI (`eval-tests.yml`)

The `Hybrid Runtime CI` workflow is the main test workflow. It runs on pull requests and pushes to the `master`, `llm-refactor`, and `hybrid-runtime-foundation` branches, and can be triggered manually with `workflow_dispatch`. It sets `PYTHON_VERSION: "3.13"` and runs runtime contract tests, runtime smoke checks, and packaging gates. The services test suite is collected from `services/tests` (see `testpaths` in the root `pyproject.toml`).

### Dependency review (`dependency-review.yml`)

The `Dependency review` workflow runs on pull requests targeting `master`. It uses the dependency review action to scan changed dependency manifests for known vulnerabilities and always posts a summary comment in the pull request (`comment-summary-in-pr: always`).

### PyPI Distribution (`pypi-dispatch.yml`)

The `PyPI Distribution` workflow handles Python distribution builds. It runs when releases are published and on manual `workflow_dispatch`. Dispatch inputs include:

- `packages` — space-separated build directories; the default builds `services` and `native`.
- `publish_pypi` — publishes built distributions to PyPI; defaults to `false` and is separate from GitHub Release promotion.
- `promote_release` — builds all release artifacts and publishes an immutable GitHub Release from the selected existing annotated version tag.

It sets `PYTHON_VERSION: "3.13.5"` and runs jobs including `linux-candidate`, `candidate-gate`, `build-python-package`, `build-debian-package`, `fetch-sidecars`, `publish-release-assets`, and `verify-published-release`. Candidate jobs must never publish to PyPI themselves; promotion goes through the candidate gate.

### Docker Release (`docker-release.yml`)

The `Docker Release` workflow publishes the headless server image to GitHub Container Registry. It runs after successful `Hybrid Runtime CI` runs on `master`, when releases are published, and on manual `workflow_dispatch` (with a `publish_image` input that defaults to `false`). Image tags include:

- `ghcr.io/capsize-games/airunner/airunner:linux-headless`
- `ghcr.io/capsize-games/airunner/airunner:linux`
- `ghcr.io/capsize-games/airunner/airunner:latest`

At the time of writing, the `build-and-push` job is gated by an always-false condition and does not publish; the workflow file notes this as deferred.

### Candidate and hardening workflows

The remaining workflows validate specific release inputs on pull requests touching their paths and on manual dispatch:

- `CORE Debian candidate` (`core-debian-candidate.yml`) — `workflow_dispatch` only; can publish the tested CORE Debian package from an annotated version tag.
- `CUDA native build bootstrap` (`cuda-build-image-inventory.yml`) — pull requests touching the workflow or the llama-cpp-python patch, plus manual dispatch.
- `CUDA wheel notice-complete candidate` (`cuda-notice-complete-candidate.yml`) — pull requests touching the workflow or CUDA wheel inputs, plus manual dispatch.
- `libzim candidate validation` (`libzim-candidate-validation.yml`) — manual dispatch and pull requests touching libzim candidate inputs.
- `Runtime wheel hardening candidates` (`runtime-wheel-hardening.yml`) — pull requests touching the workflow or wheel-hardening inputs, plus manual dispatch.
- `Triton redistributable subset candidate` (`triton-subset-candidate.yml`) — manual dispatch and pull requests touching Triton subset inputs.

## Version management

Each package carries its own release version in its `setup.py`:

- `services/setup.py` — `_RELEASE_VERSION` (with `AIRUNNER_BUILD_VERSION` as an environment override for `VERSION`).
- `native/setup.py` — `_RELEASE_VERSION` (same override mechanism).

There is no repository-root `setup.py`; version extraction is per-package.

## Deployment targets

- **GitHub Container Registry (ghcr.io)** — the headless server image `ghcr.io/capsize-games/airunner/airunner:linux-headless` (see `Docker Release`).
- **PyPI** — the `services` and `native` Python packages via `PyPI Distribution`.
- **GitHub Releases** — release assets via `PyPI Distribution` promotion on an annotated version tag.
- **Debian packages** — via `CORE Debian candidate` and `build-debian-package` in `PyPI Distribution`.
- **systemd** — the headless server runs as a Linux system service using `deployment/systemd/` templates and `deployment/install_distributed.sh --role daemon`.

There is no itch.io deployment, Butler CLI usage, or per-platform desktop application build in the current pipeline.

## Troubleshooting

1. **Test failures** — check the `Hybrid Runtime CI` run logs for the failing job (`runtime-contract-tests`, `runtime-smoke`, or `packaging-gates`).
2. **Docker build failures** — confirm the `Dockerfile` and the staged reviewed inputs; the release compose file requires the image reference to exist.
3. **Dependency review blocks** — read the pull-request summary comment; it lists known-vulnerable versions in changed manifests.
4. **Release promotion failures** — confirm the annotated version tag matches the source SHA using `scripts/check_release_identity.py` and that the candidate run completed successfully.

## Notes on retired pipeline

Earlier descriptions of this page covered `tests.yml`, `release-pipeline.yml`, `linux-dispatch.yml`, `windows-dispatch.yml`, a `package/Dockerfile` with Ubuntu 22.04 / Python 3.10 / Qt, `setup.py` version extraction at the repository root, and itch.io deployment via Butler. Those workflows, files, and targets no longer exist in this repository. The Qt desktop GUI and paid desktop storefront are retired; this pipeline builds only the headless service.
