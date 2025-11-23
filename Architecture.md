# Architecture Overview

AI Runner is built on a modular, signal-based architecture that enables decoupled communication between components and supports both GUI and headless usage.

## Core Principles

- **Signal-Based Communication**: All components communicate via signals (PySide6 or RabbitMQ backend)
- **Modularity**: Features organized in independent components under `src/airunner/components/`
- **Decoupling**: Business logic separated from GUI through API service layer
- **Privacy-First**: Runs entirely offline with local models (and some online tools such as the ability to download models from huggingface and civitai, internet search tools, remote weather reports etc)
- **Hardware-Aware**: Automatic hardware detection and model optimization

---

## System Architecture

### Signal Mediator Pattern

All inter-component communication uses the **SignalMediator** pattern:

```python
# Components inherit MediatorMixin
class MyComponent(MediatorMixin):
    def __init__(self):
        super().__init__()
        # Register signal handlers
        self.register(SignalCode.SOME_EVENT, self.handle_event)
    
    def handle_event(self, data: dict):
        # Process event
        pass
    
    def trigger_something(self):
        # Emit signal
        self.emit_signal(SignalCode.SOME_RESULT, {"status": "done"})
```

**Benefits:**
- Components don't need direct references to each other
- Easy to add new features without modifying existing code
- Supports both local (PySide6) and distributed (RabbitMQ) messaging
- Thread-safe with weak references to prevent memory leaks

See [Mesaging-system.md](Mesaging-system.md) for details on signal backends.

---

## Component Structure

### Core Components (`src/airunner/components/`)

- **application/** - Core app infrastructure
  - `api/` - Service layer for LLM, TTS, STT, Art (see API Services below)
  - `workers/` - Background processing (model loading, downloads)
  - `managers/` - Model lifecycle management
- **llm/** - Language models, agents, LangGraph workflows
- **art/** - Stable Diffusion and Flux pipelines, ControlNet, LoRA
- **tts/** - Text-to-speech (espeak, SpeechT5, OpenVoice)
- **stt/** - Speech-to-text (Whisper)
- **knowledge/** - RAG, embeddings, document search
- **model_management/** - Universal hardware-aware model management
- **settings/** - Configuration persistence (QSettings)
- **nodegraph/** - Visual workflow editor for LangGraph
- **chat/** - Chat UI and conversation management
- **canvas/** - Image editing canvas
- **video/** - Video generation (Hunyuan)

---

## API Services

The API service layer (`src/airunner/components/application/api/`) provides a clean interface for all major features:

```python
from airunner.api import API

api = API()

# LLM Services
api.llm.generate_text(prompt="Hello", callback=my_callback)
api.llm.start_conversation()

# Art Services  
api.art.generate_image(request_data)
api.art.load_controlnet()

# TTS/STT Services
api.tts.say("Hello world")
api.stt.start_recording()

# Video Services
api.video.generate(prompt="dancing cat")
```

**Service Modules:**
- `art_services.py` - Stable Diffusion, image generation
- `llm_services.py` - LLM requests, chat, RAG
- `chatbot_services.py` - Chatbot mood and interaction signals
- `tts_services.py` - Text-to-speech playback
- `stt_services.py` - Speech-to-text processing
- `video_services.py` - Video generation
- `canvas_services.py` - Canvas/image editing
- `nodegraph_services.py` - Workflow execution
- `lora_services.py` - LoRA model management
- `embedding_services.py` - Embedding status
- `image_filter_services.py` - Image filter application
- `tool_services.py` - Tool management
- `document_editor_service.py` - Document editing operations

All services inherit from `APIServiceBase` and emit signals for results.

---

## Model Management System

Universal model resource management with automatic hardware detection and quantization:

### Components

- **HardwareProfiler** - Detects VRAM, RAM, compute capability (CUDA/ROCm)
- **QuantizationStrategy** - Auto-selects optimal quantization (FP16, INT8, INT4, etc.)
- **ModelRegistry** - Database of supported models with requirements
- **MemoryAllocator** - Tracks VRAM/RAM allocation, prevents OOM
- **ModelResourceManager** - Central coordinator (singleton)

### Usage Example

```python
from airunner.components.model_management import ModelResourceManager

manager = ModelResourceManager()

# Auto-select best model for your hardware
model = manager.select_best_model(provider=ModelProvider.MISTRAL)

# Prepare loading with auto quantization
metadata, quant, allocation = manager.prepare_model_loading(
    model_id="mistralai/Ministral-8B-v0.1"
)

# After unloading
manager.cleanup_model(model_id)
```

**Features:**
- Automatic model/quantization selection based on available VRAM
- Memory pressure detection and auto-swapping
- Conflict prevention (won't load if insufficient memory)
- External VRAM tracking (nvidia-smi/rocm-smi)
- Canvas undo/redo memory tracking

---

## Database Architecture

AI Runner uses SQLAlchemy with Alembic migrations. See [Database.md](Database.md) for details.

**Key Database Systems:**
- **Conversation Memory** - LangGraph DatabaseCheckpointSaver + DatabaseChatMessageHistory
- **Knowledge System** - RAG with vector store (KnowledgeFact, ConversationSummary models)
- **Settings** - QSettings for user preferences (not database)
- **Fine-Tuning** - FineTunedModel table for trained adapters

**Supported Engines:**
- SQLite (default): `~/.local/share/.airunner/`
- PostgreSQL: Via `AI_RUNNER_DATABASE_URL` environment variable

---

## LLM System Architecture

### Mode-Based Routing (NEW)

AI Runner features **intelligent mode-based routing** that automatically directs queries to specialized agents:

**Architecture:**
```
User Query → Intent Classifier → Parent Routing Graph
                                        ↓
                    ┌──────────────────┼──────────────────┐
                    ↓                  ↓                  ↓
              Author Agent        Code Agent       Research Agent
              (specialized)       (specialized)    (specialized)
                    ↓                  ↓
              QA Agent            General Fallback
              (specialized)       (standard workflow)
```

**Benefits:**
- **Faster**: Specialized tools per mode (vs all tools)
- **Smarter**: Specialized agents with domain-specific context
- **Trackable**: Monitor agent decision paths via trajectory evaluation
- **Optional**: Backward compatible (opt-in via `use_mode_routing=True`)

**Available Modes:**
- **Author** 🖋️ - Creative writing, editing, style improvement
- **Code** 💻 - Programming, debugging, code review
- **Research** 🔍 - Information gathering, source synthesis
- **QA** ❓ - Fact-based question answering with verification
- **General** ⚙️ - Fallback using standard workflow for ambiguous/multi-mode queries

**Usage:**
```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

# Enable mode routing
manager = WorkflowManager(use_mode_routing=True)
workflow = manager.build_workflow()

result = workflow.invoke({
    "messages": [{"role": "user", "content": "Write a poem about robots"}]
})
# Automatically routed to Author Mode
```

**Documentation:** See [Mode-Based-Architecture.md](Mode-Based-Architecture.md) for comprehensive guide including:
- Detailed architecture diagrams
- All 4 specialized agents (Author, Code, Research, QA) plus General fallback
- Tool organization and categorization
- Usage examples and migration guide
- Performance considerations and optimization tips

### LangGraph Workflows

AI Runner uses **LangGraph** (state machine) instead of legacy LangChain agents:

- **StateGraph** - Defines agent workflow with nodes and edges
- **DatabaseCheckpointSaver** - Persists conversation state to database
- **Tool Calling** - Three modes: Native (Mistral), JSON (Qwen/Llama), ReAct (fallback)
- **Visual Editor** - Node graph GUI generates Python code at runtime

### Three-Mode Tool Calling

| Mode | Models | Format |
|------|--------|--------|
| **Native** | Mistral, Claude | Uses model's built-in tool calling API |
| **JSON** | Qwen, Llama | JSON schema with structured output |
| **ReAct** | Fallback | Text-based Thought→Action→Observation |

Auto-detected based on model capabilities.

### LangChain Tools

Built-in tools include:
- `record_knowledge` / `recall_knowledge` - RAG/knowledge system
- `search_documents` - Semantic search across ingested docs
- `execute_code` - Safe code execution (FaceHuggerShield sandboxed)
- `web_search` - Internet search (optional)

---

## Worker Pattern

All background tasks use the `Worker` pattern (QObject-based threads):

```python
from airunner.components.application.workers.worker import Worker

class MyWorker(Worker):
    queue_type = QueueType.GET_NEXT_ITEM  # or GET_LAST_ITEM, NONE
    
    def handle_message(self, message: Any):
        # Process queue item
        self.emit_signal(SignalCode.RESULT, {"data": result})
```

**Key Points:**
- Workers created via `create_worker()` helper
- Use signals to communicate results to main thread
- Queue types: FIFO (`GET_NEXT_ITEM`), LIFO (`GET_LAST_ITEM`), None (immediate)
- Examples: `LLMGenerateWorker`, `ModelDownloadWorker`, `ControlNetWorker`

---

## Security: FaceHuggerShield

Filesystem sandboxing layer that restricts file access:

- **Whitelist-based** - Only approved directories accessible
- **Darklock mode** - Blocks all non-whitelisted paths
- **Use case** - Protects system when LLM executes code via `execute_code` tool

Default whitelisted directories:
- User home directory
- Temp directory
- llama_index cache
- HuggingFace cache

Configure via `darklock_os_whitelisted_directories` in `main.py`.

---

## GUI Architecture

- **Qt/PySide6** - Cross-platform GUI framework
- **Widget System** - Modular widgets in `components/*/gui/widgets/`
- **Templates** - `.ui` files edited in Qt Designer, compiled to `*_ui.py`
- **Settings Widgets** - Auto-generated forms from settings schemas

**IMPORTANT:** Never edit `*_ui.py` files directly - they're auto-generated. Edit `.ui` files and run `airunner-build-ui`.

---

## Extension System

See [Extensions.md](Extensions.md) for creating plugins.

Extensions can:
- Add custom LangChain tools
- Register new signal handlers
- Add UI widgets
- Provide custom model providers

---

## Development Tools

- `airunner-quality-report` - Code quality analysis (excludes auto-generated files)
- `airunner-remove-unused-imports` - Clean up imports automatically
- `airunner-build-ui` - Compile Qt Designer `.ui` files to Python
- `airunner-generate-migration` - Create Alembic database migration
- `airunner-create-component` - Scaffold new component structure

---

## Further Reading

- [Development.md](Development.md) - Development setup and guidelines
- [Mesaging-system.md](Mesaging-system.md) - Signal system details
- [Database.md](Database.md) - Database schema and migrations
- [Modules.md](Modules.md) - Component module overview
- [Style-guide.md](Style-guide.md) - Code style and conventions
- [Fine-Tuning.md](Fine-Tuning.md) - LLM fine-tuning system
- [Knowledge-System.md](Knowledge-System.md) - Long-term memory and fact retention
- [Rag-Search.md](Rag-Search.md) - Document-based retrieval system
