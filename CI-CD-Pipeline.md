# AI Runner CI/CD Pipeline

This page documents the GitHub Actions workflows and release packaging targets in `Capsize-Games/airunner`. The pipeline builds and validates the headless service, native Python launcher, Debian packages, and headless Docker image.

## Repository Artifacts Built by the Pipeline

- `services/`: headless daemon, FastAPI server, runtime orchestration, downloads, and persistence (`airunner-services`).
- `native/`: Python launcher (`airunner-native`) and runtime layout helpers (`airunner-native`).
- `airunner-common` (separate repository): shared contracts and settings (`airunner-common~=6.1.8`).
- `Dockerfile`: headless server image based on `nvidia/cuda:12.9.2-devel-ubuntu24.04` with `ARG AIRUNNER_INSTALL_PROFILES=linux-release`.
- `docker-compose.dev.yml` and `docker-compose.release.yml`: development and published-image Compose files, both binding `127.0.0.1:8080`.
- `deployment/systemd/`: systemd unit templates for the headless server.

## GitHub Actions Workflows

All workflow definitions live under `.github/workflows/`:

| Workflow name | File | Triggers |
|---|---|---|
| `Hybrid Runtime CI` | `eval-tests.yml` | PRs and pushes to `master`, `llm-refactor`, `hybrid-runtime-foundation`; manual dispatch |
| `Dependency review` | `dependency-review.yml` | PRs targeting `master` |
| `PyPI Distribution` | `pypi-dispatch.yml` | Published releases; manual dispatch |
| `Docker Release` | `docker-release.yml` | Completed `Hybrid Runtime CI` on `master`; published releases; manual dispatch |
| `CORE Debian candidate` | `core-debian-candidate.yml` | Manual dispatch |
| `CUDA native build bootstrap` | `cuda-build-image-inventory.yml` | PRs touching workflow or llama-cpp-python patch; manual dispatch |
| `CUDA wheel notice-complete candidate` | `cuda-notice-complete-candidate.yml` | PRs touching workflow or CUDA wheel inputs; manual dispatch |
| `libzim candidate validation` | `libzim-candidate-validation.yml` | PRs touching libzim candidate inputs; manual dispatch |
| `Runtime wheel hardening candidates` | `runtime-wheel-hardening.yml` | PRs touching workflow or hardening inputs; manual dispatch |
| `Triton redistributable subset candidate` | `triton-subset-candidate.yml` | PRs touching Triton subset inputs; manual dispatch |

### Hybrid Runtime CI (`eval-tests.yml`)

The main CI workflow runs on Python `3.13` across three jobs:

- `runtime-contract-tests`: safety, authentication, download, migration, and API contract tests under `services/tests/`.
- `runtime-smoke`: `--llm-runtime-smoke`, `--stt-runtime-smoke`, `--art-runtime-smoke`, and `--tts-runtime-smoke` via `scripts/run_tests.py`.
- `packaging-gates`: import-boundary, dead-module, and wheel artifact validation.

### Dependency Review (`dependency-review.yml`)

Scans changed dependency manifests on pull requests targeting `master` for known vulnerabilities and posts a summary comment (`comment-summary-in-pr: always`).

### PyPI Distribution (`pypi-dispatch.yml`)

Builds Python distributions and Debian packages on Python `3.13.5` across `linux-candidate`, `candidate-gate`, `build-python-package`, `build-debian-package`, `fetch-sidecars`, `publish-release-assets`, and `verify-published-release`. Manual `workflow_dispatch` inputs include:

- `packages`: space-separated package directories (defaults to `services` and `native`).
- `publish_pypi`: publishes built packages to PyPI (defaults to `false`; separate from GitHub Release promotion).
- `promote_release`: promotes artifacts to an immutable GitHub Release from an existing annotated version tag after `candidate-gate` succeeds.

### Docker Release (`docker-release.yml`)

Configures building, smoke-testing, and pushing the headless `linux-release` image to GitHub Container Registry under:

- `ghcr.io/capsize-games/airunner/airunner:linux-headless`
- `ghcr.io/capsize-games/airunner/airunner:linux`
- `ghcr.io/capsize-games/airunner/airunner:latest`

The `build-and-push` job is currently disabled (`if: false && ...`) while full OS and Python image input review (issue [#2449](https://github.com/Capsize-Games/airunner/issues/2449)) is pending. Manual runs also require `publish_image=true` on `master` or a `v*` version tag to push.

### Candidate and Hardening Workflows

`core-debian-candidate.yml`, `cuda-build-image-inventory.yml`, `cuda-notice-complete-candidate.yml`, `libzim-candidate-validation.yml`, `runtime-wheel-hardening.yml`, and `triton-subset-candidate.yml` validate individual release inputs and wheel/Debian candidates independently of the main release gate. `CORE Debian candidate` can publish the tested CORE Debian package from an annotated version tag via manual dispatch.

## Version Management

Each package declares its own `_RELEASE_VERSION` in its `setup.py` (overridable via `AIRUNNER_BUILD_VERSION`):

- `services/setup.py`: version for `airunner-services`.
- `native/setup.py`: version for `airunner-native`.

There is no repository-root `setup.py`.

## Distribution Targets

- **PyPI**: `airunner-services` and `airunner-native` via `PyPI Distribution`.
- **GitHub Releases**: promoted release assets from annotated version tags via `PyPI Distribution`.
- **Debian packages**: built via `CORE Debian candidate` and `build-debian-package` in `PyPI Distribution`.
- **GitHub Container Registry (`ghcr.io`)**: headless server image (`Docker Release`, currently gated pending issue #2449).
- **systemd**: Linux host service deployed via `deployment/install_distributed.sh --role daemon --systemd` and `deployment/systemd/`.

## Troubleshooting

1. **Test failures**: inspect `Hybrid Runtime CI` job logs (`runtime-contract-tests`, `runtime-smoke`, or `packaging-gates`).
2. **Docker build failures**: verify staged reviewed inputs (`scripts/stage_docker_release_inputs.py`) and `AIRUNNER_INSTALL_PROFILES=linux-release`.
3. **Dependency review failures**: check the PR summary comment for flagged vulnerable versions in modified manifests.
4. **Release promotion failures**: verify that the annotated version tag matches the source SHA with `scripts/check_release_identity.py` and that `candidate-gate` passed.

## See Also

- [Evaluation and Testing](Evaluation-Testing-Strategy.md)
- [Deployment](Deployment.md)
- [Installation](Installation-instructions.md)
