![image](https://github.com/user-attachments/assets/1249c794-d86c-4452-8cb3-ad21d761e32a)

AI Runner is a desktop application written in Python with PySide6. It can be packaged with PyInstaller for both Linux and Windows, run from source, or used as a library with your own applications.

This wiki contains detailed installation and usage information about AI Runner.

## Quick Start

```bash
# One-line install
curl -sSL https://raw.githubusercontent.com/Capsize-Games/airunner/develop/install.sh | bash

# Or via pip
pip install airunner[all]
airunner-setup
airunner
```

## Documentation

### Getting Started
- **[Installation](Installation-instructions.md)** - Get started with AI Runner
- **[AI Runner Manual](AI-Runner-Manual.md)** - Complete user guide
- **[FAQ](FAQ.md)** - Frequently asked questions
- **[Settings](Settings.md)** - Configuration options

### Key Features
- **[Stable Diffusion](Stable-Diffusion.md)** - Image generation with SDXL and FLUX
- **[LLM Chat](AI-Runner-Manual.md#llm-chat)** - Conversational AI with LangGraph workflows
- **[Knowledge System](Knowledge-System.md)** - Long-term memory and fact retention
- **[RAG Search](Rag-Search.md)** - Document-based knowledge retrieval
- **[Text-to-Speech](Text‐to‐Speech.md)** - Convert text to natural-sounding speech
- **[Fine-Tuning](Fine-Tuning.md)** - Customize models to match specific styles

### AI Agents & Tools
- **[Tool & Agent System](Tool-Agent-System.md)** - Complete tool/agent architecture
- **[Mode-Based Architecture](Mode-Based-Architecture.md)** - Intelligent routing to specialized agents
- **[Agents](Agents.md)** - Create and manage custom AI agents
- **[Tools](Tools.md)** - LLM tool calling (search, knowledge, utilities)
- **[Workflows](Workflows.md)** - Node-based workflow templates

### Developer Resources
- **[Architecture](Architecture.md)** - System design and components
- **[Development](Development.md)** - Contributing to AI Runner
- **[Deployment](Deployment.md)** - Server deployment and systemd services
- **[Model Management](Model-Management.md)** - Hardware detection and quantization
- **[Database](Database.md)** - Database schema and migrations

### Extending AI Runner
- **[Plugins](Plugins.md)** - Create custom plugins
- **[Extensions](Extensions.md)** - Extension system
- **[Filters](Filters.md)** - Image filters and effects

### Performance & Testing
- **[Performance Optimizations](Performance-Optimizations.md)** - Speed and memory tips
- **[Evaluation Testing](Evaluation-Testing-Strategy.md)** - LLM evaluation framework
- **[CI/CD Pipeline](CI-CD-Pipeline.md)** - Continuous integration

## Links

- **[GitHub Repository](https://github.com/Capsize-Games/airunner)**
- **[Issue Tracker](https://github.com/Capsize-Games/airunner/issues)**
- **[Discussions](https://github.com/Capsize-Games/airunner/discussions)**
