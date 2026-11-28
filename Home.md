AI Runner is a headless model-worker service written in Python. It ships a daemon and a FastAPI HTTP/WebSocket API in `services/` plus a native launcher in `native/`. Other applications such as airunnerweb consume it over HTTP/WebSocket. There is no desktop GUI: the Qt desktop application and the paid desktop storefront are retired.

This repository contains the headless service. The shared contracts and settings package [`airunner-common`](https://github.com/Capsize-Games/airunner-common) is a separate repository, as is [`airunner-native`](https://github.com/Capsize-Games/airunner-native), which builds and publishes the llama.cpp and whisper.cpp sidecars.

This wiki documents installation, configuration, and API use.

## Quick Start

Requires Python 3.13.3 or newer. The Linux CUDA profile uses the CUDA 12.9 PyTorch stack (see [`services/setup.py`](https://github.com/Capsize-Games/airunner/blob/master/services/setup.py) and the root [`README.md`](https://github.com/Capsize-Games/airunner/blob/master/README.md)).

```bash
# Contributor checkout (requires dependencies available from an approved source)
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -e "./services[development]" -e ./native

# Start the headless service (binds 127.0.0.1:8080 by default)
airunner-headless
curl http://127.0.0.1:8080/health
```

The published package is `airunner-services`. The legacy `desktop` extra name does not install a GUI. The vendor-bearing extras (`all`, `headless`, `desktop`, `tts-python`, and related aggregates) depend on the paused `airunner-tts-vendor` distribution and are not available from the configured public indexes; the `linux-release` profile excludes that vendor. See the root README "Install and dependency status" before installing.

## Documentation

### Getting Started
- **[Installation](Installation-instructions.md)** - Install and run the headless service
- **[AI Runner Manual](AI-Runner-Manual.md)** - API-centered operator guide
- **[FAQ](FAQ.md)** - Frequently asked questions
- **[Settings](Settings.md)** - Configuration options and environment variables
- **[Deployment](Deployment.md)** - Docker, systemd, and reverse-proxy deployment

### Services and APIs
- **[Architecture](Architecture.md)** - System design and components
- **[Database](Database.md)** - Database schema and migrations
- **[Model Management](Model-Management.md)** - Hardware detection and backend selection
- **[Tool & Agent System](Tool-Agent-System.md)** - Tool and agent architecture
- **[Mode-Based Architecture](Mode-Based-Architecture.md)** - Routing to specialized agents
- **[Agents](Agents.md)** - Custom AI agents
- **[Tools](Tools.md)** - LLM tool calling
- **[Workflows](Workflows.md)** - Workflow templates
- **[Knowledge System](Knowledge-System.md)** - Long-term memory and fact retention
- **[RAG Search](Rag-Search.md)** - Document-based knowledge retrieval
- **[Text-to-Speech](Text‐to‐Speech.md)** - Speech synthesis
- **[Fine-Tuning](Fine-Tuning.md)** - Model customization workflows

### Developer Resources
- **[Development](Development.md)** - Contributing to AI Runner
- **[Performance Optimizations](Performance-Optimizations.md)** - Speed and memory notes
- **[Evaluation Testing](Evaluation-Testing-Strategy.md)** - LLM evaluation framework
- **[CI/CD Pipeline](CI-CD-Pipeline.md)** - Continuous integration

## Links

- **[GitHub Repository](https://github.com/Capsize-Games/airunner)**
- **[Issue Tracker](https://github.com/Capsize-Games/airunner/issues)**
- **[Discussions](https://github.com/Capsize-Games/airunner/discussions)**
