# Architecture Overview

AI Runner is a headless daemon and FastAPI service. The Qt desktop GUI and desktop storefront are retired; there is no GUI. Consumers such as airunnerweb and other applications talk to the service over HTTP and WebSocket.

See [docs/architecture/layered_product_architecture.md](https://github.com/Capsize-Games/airunner/blob/master/docs/architecture/layered_product_architecture.md) for the package boundary document.

## Core Principles

- **Headless service**: the daemon and API live in `services/`; the native launcher (`native/`) starts and supervises it
- **Modularity**: features are organized as packages under `services/src/airunner_services/`
- **HTTP/WebSocket boundary**: external applications use the daemon HTTP client (`airunner_services.daemon_client`), not in-process GUI widgets
- **Privacy-first**: runs offline with local models, with optional online features (model downloads from Hugging Face, web search, remote weather) that consumers opt into
- **Hardware-aware**: model management detects hardware and applies resource limits

---

## Package Layout

| Path | Role |
|---|---|
| `services/` | Headless daemon, FastAPI server, runtime orchestration, downloads, persistence |
| `native/` | Python launcher entry point and runtime layout helpers |
| `airunner-common` (separate repo) | Shared contracts and settings required by the service packages (`AIRUNNER_BASE_PATH`, `AIRUNNER_DB_URL`, `SignalCode`, and related shared code) |
| `airunner-native` (separate repo) | Builds and publishes the llama.cpp and whisper.cpp sidecars |

Importable service code is under `services/src/airunner_services/`. There is no `src/` GUI tree in this repository.

```
Consumer app (airunnerweb, etc.)
        │  HTTP / WebSocket
        ▼
native/ launcher ──► services/ daemon ──► llama.cpp / whisper.cpp sidecars
                        │
                        ▼
                   AIRUNNER_BASE_PATH (data, database, caches)
```

---

## Signal Mediator Pattern

In-process components communicate through the **SignalMediator** pattern. The mediator lives in `services/src/airunner_services/utils/application/signal_mediator.py`; components mix in `MediatorMixin` (`services/src/airunner_services/utils/application/mediator_mixin.py`) to register handlers and emit signals. `SignalCode` values come from `airunner_common.contract_enums`.

```python
from airunner_services.utils.application import MediatorMixin

class MyComponent(MediatorMixin):
    def __init__(self):
        super().__init__()
        self.register(SignalCode.SOME_EVENT, self.handle_event)

    def handle_event(self, data: dict):
        # Process event
        pass

    def trigger_something(self):
        self.emit_signal(SignalCode.SOME_RESULT, {"status": "done"})
```

The mediator decouples components so they do not hold direct references to each other. It is an in-process mechanism; external applications connect over HTTP/WebSocket instead.

---

## Module Structure

### Service modules (`services/src/airunner_services/`)

- **api/** - FastAPI server (`api/server.py`), route modules under `api/routes/`, and the shared API service base (`api/api_service_base.py`)
- **daemon.py / daemon_client/** - Daemon entry point and the canonical daemon HTTP client
- **agents/** - Expert agent registry, router, and templates (`agent_registry.py`, `agent_router.py`, `expert_agent.py`, `templates.py`)
- **llm/** - Language models, LangGraph workflow state, and tools (`llm/agents/`, `llm/managers/`, `llm/tools/`, `llm/core/`)
- **art/** - Image generation runtimes (currently Z-Image; see `art/managers/zimage/`)
- **tools/** - Service-owned tool helpers (`tools/base_tool.py`, `tools/web_tools.py`)
- **model_management/** - Hardware-aware model resource management
- **database/** - SQLAlchemy models, session management, and Alembic migrations
- **conversations/** - Conversation history management
- **workers/** - Background service workers (see Worker Pattern below)

### Native launcher (`native/`)

- **native/src/airunner_native/** - Launcher entry point and runtime layout helpers
- Sidecar binaries (llama.cpp, whisper.cpp) are built in the separate `airunner-native` repository

---

## API Services

The FastAPI server in `services/src/airunner_services/api/server.py` exposes REST and WebSocket endpoints for the service surface (LLM, art generation, TTS, STT, conversations, state, catalog, and administration). Route modules live under `services/src/airunner_services/api/routes/`.

External consumers use the canonical HTTP client in `services/src/airunner_services/daemon_client/` rather than importing service internals. The server binds to loopback by default; a non-loopback bind requires `AIRUNNER_API_KEY`.

See `services/README.md` for the console entry points (`airunner-daemon`, `airunner-headless`, `airunner-service`) and per-feature API notes.

---

## Model Management System

Universal model resource management with automatic hardware detection and quantization, in `services/src/airunner_services/model_management/`:

- **HardwareProfiler** (`hardware_profiler.py`) - Detects VRAM, RAM, and compute capability
- **QuantizationStrategy** (`quantization_strategy.py`) - Selects quantization based on detected hardware
- **ModelRegistry** (`model_registry.py`) - Registry of supported models and requirements
- **MemoryAllocator** (`memory_allocator.py`) - Tracks VRAM/RAM allocation to prevent OOM
- **ModelResourceManager** (`model_resource_manager.py`) - Central coordinator (singleton)

```python
from airunner_services.model_management import ModelResourceManager

manager = ModelResourceManager()
# Auto-selects a suitable model/quantization for the detected hardware,
# then prepares loading with resource allocation checks.
```

Art model loading resolves through this manager (for example, `art/managers/zimage/mixins/zimage_pretrained_loader_helper.py`).

---

## Database Architecture

AI Runner uses SQLAlchemy with Alembic migrations. See [Database.md](Database.md) for details. Models live in `services/src/airunner_services/database/models/` and inherit from the service `BaseModel` (`services/src/airunner_services/database/base.py`), which provides a swappable `.objects` manager (the default `RealBaseManager` is used by the API layer).

**Key systems:**
- **Conversation state** - `database_chat_message_history.py` and `database_checkpoint_saver.py` under `services/src/airunner_services/llm/managers/`
- **Knowledge** - RAG models under `services/src/airunner_services/database/models/` (for example `companion_fact.py`, `embedding.py`, `document.py`)
- **Agent configs** - `agent_configs` table (`database/models/agent_config.py`)
- **Settings** - persisted rows (for example `airunner_settings.py`, `llm_generator_settings.py`), not QSettings

**Supported engines:**
- SQLite (default, under `AIRUNNER_BASE_PATH`, typically `~/.local/share/.airunner/`)
- PostgreSQL via `AIRUNNER_DATABASE_URL` (see `services/src/airunner_services/database/runtimes/postgresql_runtime.py`)

---

## LLM System Architecture

### Structured workflow state

The LLM layer uses a single LangGraph workflow with an explicit workflow state machine (`services/src/airunner_services/llm/agents/workflow_state.py`) that supports:

- **Predefined workflows** - coding, research, writing, math (`WorkflowType.CODING/RESEARCH/WRITING/MATH`)
- **Dynamic workflows** - LLM-defined phase sequences at runtime (`WorkflowType.DYNAMIC`)
- **Phases** - discovery, planning, execution, review, complete (`Phase`)
- **TODO items** - tracked through `TodoStatus` (not started, in progress, blocked, completed, skipped)

Workflow tools for the LLM live in `services/src/airunner_services/llm/agents/workflow_tools.py`; prompts live in `workflow_prompts.py`. See [Tool-Agent-System.md](Tool-Agent-System.md) for the tool registry and agent system in detail.

> Retired: the former per-mode routing columns (`use_mode_routing`, `mode_override`) were removed; the corresponding Alembic revision `48b1c0d3e4f5_drop_retired_mode_routing_columns` drops them. Do not document mode-based routing as current behavior.

### LangGraph workflows

- **StateGraph** - defines the single workflow with nodes and edges
- **Checkpointing** - conversation state persists via `database_checkpoint_saver.py` in `services/src/airunner_services/llm/managers/`
- **Tool calling** - tools are registered through the decorator-based `ToolRegistry` (`services/src/airunner_services/llm/core/tool_registry.py`)

### Tools

Built-in tools live in `services/src/airunner_services/llm/tools/` and include knowledge/recall (`knowledge_tools.py`), retrieval (`rag_tools.py`, `research_rag_tools.py`), conversation tools (`conversation_tools.py`), math tools (`math_tools.py`), image tools (`image_tools.py`), and system tools (`system_tools.py`), plus on-demand tool discovery (`tool_search_tool.py`). Custom tools persist via the `llm_tool` model (`database/models/llm_tool.py`).

---

## Worker Pattern

Background tasks use service-owned workers (`services/src/airunner_services/workers/worker.py`). The base class mixes in `RuntimeContextMixin`, `MediatorMixin`, and a `QObject` fallback shim (`utils/application/runtime_primitives.py`), so workers keep the signal-based shape without requiring Qt.

```python
from airunner_services.workers.worker import Worker, QueueType

class MyWorker(Worker):
    queue_type = QueueType.GET_NEXT_ITEM  # or GET_LAST_ITEM, NONE

    def handle_message(self, message: Any):
        # Process queue item
        self.emit_signal(SignalCode.RESULT, {"data": result})
```

- **Queue types**: FIFO (`GET_NEXT_ITEM`), LIFO (`GET_LAST_ITEM`), none (immediate)
- **Shipped workers**: `llm_generate_worker.py`, `sd_worker.py`, `tts_generator_worker.py`, `audio_processor_worker.py`, `image_export_worker.py`

---

## Service Runtime

The service has no Qt GUI. Startup, logging, and lifecycle are handled by the daemon entry points declared in `services/setup.py` (`airunner-daemon`, `airunner-headless`, `airunner-service`). Log hygiene helpers live in `services/src/airunner_services/utils/application/log_hygiene.py`.

---

## Further Reading

- [Development.md](Development.md) - Development setup and guidelines
- [Database.md](Database.md) - Database schema and migrations
- [Modules.md](Modules.md) - Component module overview
- [Tool-Agent-System.md](Tool-Agent-System.md) - Tool registry, workflow state, and agent system
- [Agents.md](Agents.md) - Expert agent registry and templates
- [Fine-Tuning.md](Fine-Tuning.md) - LLM fine-tuning system
- [Knowledge-System.md](Knowledge-System.md) - Long-term memory and fact retention
