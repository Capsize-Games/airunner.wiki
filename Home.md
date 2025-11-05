![image](https://github.com/user-attachments/assets/1249c794-d86c-4452-8cb3-ad21d761e32a)


AI Runner is a desktop application written in python with Pyside6. It can be packaged with Pyinstaller for both Linux and Windows, run from source, or used as a library with your own applications. When used as a package, AI Runner does not rely on any additional requirements such as python or Torch to run.

This wiki contains detailed installation and usage information about AI Runner.

## Documentation

- **[Installation](Installation-instructions.md)** - Get started with AI Runner
- **[AI Runner Manual](AI-Runner-Manual.md)** - Complete user guide
- **[Architecture](Architecture.md)** - System architecture and developer guide
- **[FAQ](FAQ.md)** - Frequently asked questions

## Key Features

- [Stable Diffusion](Stable-Diffusion.md) - Generate and manipulate images with SD 1.5, SDXL, and FLUX
- [LLM Chat](AI-Runner-Manual.md#llm-chat) - Conversational AI with LangGraph workflows
- [Mode-Based Architecture](Mode-Based-Architecture.md) - **NEW!** Intelligent routing to specialized AI agents
- [Knowledge System](Knowledge-System.md) - Long-term memory and fact retention for the LLM
- [Fine-Tuning](Fine-Tuning.md) - Customize LLM models to match specific styles and tones
- [RAG Search](Rag-Search.md) - Teach the AI facts and knowledge through document ingestion
- [Text-to-Speech](Text‐to‐Speech.md) - Convert text to natural-sounding speech
- [Image Filters](Filters.md) - Apply various image filters and effects
- [Settings](Settings.md) - Configure AI Runner to your needs

## Developer Resources

- [Architecture](Architecture.md) - System design, components, API services
- [Mode-Based Architecture](Mode-Based-Architecture.md) - Intelligent agent routing system (**NEW!**)
  - [Quick Start Guide](Mode-Based-Architecture-Quick-Start.md) - Get started in 5 minutes
  - [Usage Examples](Mode-Based-Architecture-Examples.md) - Detailed examples and patterns
- [Evaluation & Testing](Evaluation-Testing-Strategy.md) - Testing strategy and trajectory evaluation
- [Development](Development.md) - Development setup and environment
- [Style Guide](Style-guide.md) - Code style and contribution guidelines
- [Database](Database.md) - Database schema and migrations
- [Mesaging System](Mesaging-system.md) - Signal-based communication
- [Extensions](Extensions.md) - Creating plugins and extensions
- [Modules](Modules.md) - Component module overview
- [CI/CD Pipeline](CI-CD-Pipeline.md) - Continuous integration and deployment