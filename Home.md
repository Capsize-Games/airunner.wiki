# AI Runner Wiki

AI Runner is a headless model-worker service written in Python. It ships a daemon and a FastAPI HTTP/WebSocket API in `services/` plus a Python launcher in `native/`. Consumer applications such as `airunnerweb` connect to it over HTTP and WebSocket; the Qt desktop application and paid desktop storefront are retired.

Shared contracts and settings live in [`airunner-common`](https://github.com/Capsize-Games/airunner-common). Native `llama.cpp` and `whisper.cpp` sidecars are built and published in [`airunner-native`](https://github.com/Capsize-Games/airunner-native).

## Quickstart

Requires Python 3.13.3 or newer. The Linux CUDA profile pins the CUDA 12.9 PyTorch stack (see [`services/setup.py`](https://github.com/Capsize-Games/airunner/blob/master/services/setup.py) and the repository [`README.md`](https://github.com/Capsize-Games/airunner/blob/master/README.md)).

```bash
# Contributor checkout
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -e "./services[development]" -e ./native

# Start the headless service (binds 127.0.0.1:8080 by default)
airunner-headless
curl http://127.0.0.1:8080/health
```

The published service distribution is `airunner-services`, and `airunner-common~=6.1.8` resolves from PyPI. The legacy `desktop` extra does not install a GUI. Extras that include `airunner-tts-vendor` (`all`, `all_dev`, `all_native`, `all_dev_native`, `headless`, `desktop`, `tts-python`, `windows`) cannot resolve from public indexes while `airunner-tts-vendor` publication remains unresolved (issue [#2413](https://github.com/Capsize-Games/airunner/issues/2413)); the `linux-release` profile excludes that vendor.

## Documentation

### Getting Started

- **[Installation](Installation-instructions.md)** - Install and run the headless service
- **[AI Runner Manual](AI-Runner-Manual.md)** - API-centered operator guide
- **[FAQ](FAQ.md)** - Frequently asked questions
- **[Settings](Settings.md)** - Configuration options and environment variables
- **[Deployment](Deployment.md)** - Docker, systemd, and reverse-proxy deployment

### Architecture and Core Services

- **[Architecture](Architecture.md)** - System design, packages, and runtime boundaries
- **[Modules](Modules.md)** - Overview of LLM, RAG, TTS, STT, art, and filter modules
- **[Messaging System](Messaging-System.md)** - In-process signal mediator and runtime IPC envelopes
- **[Database](Database.md)** - SQLAlchemy models, SQLite/PostgreSQL, and Alembic migrations
- **[Model Management](Model-Management.md)** - Hardware profiling, quantization, registry, and memory tracking

### LLM, Agents, and Tools

- **[Tool & Agent System](Tool-Agent-System.md)** - Tool registry, expert agents, workflow state, and code sandbox
- **[Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md)** - Per-request tool category selection and aliases
- **[Agents](Agents.md)** - Expert agent registry, router, and persistence
- **[Tools](Tools.md)** - Built-in LLM tools and registration
- **[Extensions](Extensions.md)** - Registering external LLM tools
- **[Workflows](Workflows.md)** - LangGraph workflow manager and structured workflow tools
- **[Knowledge System](Knowledge-System.md)** - Daily markdown memory and fact retention
- **[RAG Search](Rag-Search.md)** - Document ingestion and embedding retrieval

### Audio, Art, and Performance

- **[Text-to-Speech](Text-to-Speech.md)** - Headless eSpeak HTTP/WebSocket API and backend status
- **[Image Generation](Stable-Diffusion.md)** - Z-Image Turbo local runtime and Meta Muse provider
- **[Filters](Filters.md)** - Image filter metadata and signal routing
- **[Performance Optimizations](Performance-Optimizations.md)** - Diffusion memory and execution settings

### Developer Resources

- **[Development](Development.md)** - Local setup, testing, and contributor workflow
- **[Style Guide](Style-guide.md)** - Python formatting, naming, and test conventions
- **[Evaluation and Testing](Evaluation-Testing-Strategy.md)** - In-tree unit/contract tests and external `airunner-eval` harness
- **[CI/CD Pipeline](CI-CD-Pipeline.md)** - GitHub Actions workflows and release targets

### Policies and Safety

- **[UwU Chat Safety Architecture](UwuChat-Safety-Architecture.md)** - Content safety layers and implementation boundaries
- **[UwU Chat Terms of Service](UwuChat-Terms-of-Service.md)** - Pre-launch legal drafts and implementation status

## Links

- **[GitHub Repository](https://github.com/Capsize-Games/airunner)**
- **[Issue Tracker](https://github.com/Capsize-Games/airunner/issues)**
- **[Discussions](https://github.com/Capsize-Games/airunner/discussions)**
