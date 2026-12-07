# Architecture Overview

AI Runner is a headless daemon and FastAPI service. Consumers such as `airunnerweb` connect to the service over HTTP and WebSocket; the Qt desktop GUI and storefront are retired.

For package ownership rules and transitional boundaries, see [docs/architecture/layered_product_architecture.md](https://github.com/Capsize-Games/airunner/blob/master/docs/architecture/layered_product_architecture.md).

## Core Principles

- **Headless service**: the daemon and API live in `services/`; `native/` provides the Python launcher and runtime layout helpers.
- **Modularity**: features are organized as packages under `services/src/airunner_services/`.
- **HTTP/WebSocket boundary**: external applications use HTTP/WebSocket routes or the daemon client (`airunner_services.daemon_client`).
- **Local-first operation**: local models run offline, while online features (Hugging Face downloads, web search, Open-Meteo weather, Meta Muse art) are opt-in.
- **Hardware-aware loading**: `model_management/` profiles system memory and GPU capabilities to select quantization and manage resource limits.

## Package Layout

| Path or repo | Role |
|---|---|
| `services/` | Headless daemon, FastAPI server, runtime orchestration, downloads, and persistence (`airunner-services`) |
| `native/` | Python launcher entry point (`airunner-native`) and runtime layout helpers |
| `airunner-common` (separate repo) | Shared contracts, enums (`SignalCode`, `TTSModel`), and environment settings (`AIRUNNER_BASE_PATH`, `AIRUNNER_DB_URL`) |
| `airunner-native` (separate repo) | Builds and publishes pinned `llama.cpp` and `whisper.cpp` sidecar binaries |

Importable service code lives under `services/src/airunner_services/`.

```text
Consumer app (airunnerweb, etc.)
        |  HTTP / WebSocket
        v
native/ launcher --> services/ daemon --> llama.cpp / whisper.cpp sidecars
                        |
                        v
                   AIRUNNER_BASE_PATH (data, database, caches, models)
```

## Signal Mediator Pattern

In-process components communicate through `SignalMediator` (`services/src/airunner_services/utils/application/signal_mediator.py`). Components inherit from `MediatorMixin` (`services/src/airunner_services/utils/application/mediator_mixin.py`) to register handlers and emit signals keyed by `SignalCode` from `airunner_common.contract_enums`:

```python
from airunner_common.contract_enums import SignalCode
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

The mediator is in-process only. Cross-boundary communication between the daemon and runtimes uses IPC envelopes, and external consumers use HTTP/WebSocket. See [Messaging System](Messaging-System.md).

## Module Structure

### Service modules (`services/src/airunner_services/`)

- `api/`: FastAPI server (`api/server.py`), route modules (`api/routes/`), Pydantic contracts, and `api/services/`.
- `daemon.py` and `daemon_client/`: daemon entry point and canonical daemon HTTP client.
- `agents/`: expert agent base class, registry, router, shipped experts, and runtime records (`expert_agent.py`, `agent_registry.py`, `agent_router.py`, `expert_agents/`, `runtime/`).
- `llm/`: language models, LangGraph workflow manager (`workflow_manager.py`), workflow state/tools (`llm/agents/`), tool registry (`llm/core/`), managers/mixins (`llm/managers/`), and built-in tools (`llm/tools/`).
- `art/`: image generation runtimes (Z-Image Turbo under `art/managers/zimage/`, shared diffusers mixins under `art/managers/stablediffusion/`, background removal under `art/managers/rmbg/`).
- `video/`: video service contracts and execution helpers.
- `tools/`: web search providers (`DuckDuckGoProvider`, `ArxivProvider`), web tools, and `WebContentExtractor`.
- `model_management/`: hardware profiling, quantization strategy, model registry, memory allocator, and resource manager.
- `content_safety/` and `content_safety_gate.py`: optional text and image content policy gates.
- `database/`: SQLAlchemy models, session management, and Alembic migrations.
- `conversations/` and `knowledge.py`: conversation history and daily markdown knowledge storage.
- `runtimes/`: sidecar clients, local fallback runtime, eSpeak CLI renderer, daemon config, and PostgreSQL runtime confinement.
- `workers/`: background service workers.

### Native launcher (`native/`)

- `native/src/airunner_native/`: launcher entry point (`launcher.py`), crash handler, and repo/runtime path helpers.
- Native `llama.cpp` and `whisper.cpp` sidecars are built in [`Capsize-Games/airunner-native`](https://github.com/Capsize-Games/airunner-native).

## API Server

`services/src/airunner_services/api/server.py` registers versioned FastAPI routers under `/api/v1` (health, daemon, llm, state, persistence, settings, catalog, library, workspace, art, video, world, stream, downloads, setup, tts, stt, and events) plus legacy compatibility routes at root. The server binds loopback (`127.0.0.1`) by default; non-loopback binds require `AIRUNNER_API_KEY`.

Console entry points declared in `services/setup.py` include `airunner-daemon`, `airunner-headless`, `airunner-service`, `airunner-mcp`, and download/maintenance scripts.

## Model Management System

Centralized resource management lives in `services/src/airunner_services/model_management/`:

- `HardwareProfiler` (`hardware_profiler.py`): detects VRAM, RAM, and CUDA compute capability.
- `QuantizationStrategy` (`quantization_strategy.py`): picks quantization level for a model size and hardware profile.
- `ModelRegistry` (`model_registry.py`): stores model metadata and aliases for LLM, image, TTS, and STT models.
- `MemoryAllocator` (`memory_allocator.py`): tracks VRAM and RAM allocations.
- `ModelResourceManager` (`model_resource_manager.py`): coordinates unload/offload and memory-pressure checks.

See [Model Management](Model-Management.md) for usage examples.

## Database Architecture

AI Runner uses SQLAlchemy 2.x with Alembic migrations. ORM models live in `services/src/airunner_services/database/models/` and inherit from `BaseModel` (`services/src/airunner_services/database/base.py`), which provides a swappable `.objects` manager (`RealBaseManager` by default).

Key persisted data:

- **Conversation state**: `database_chat_message_history.py` and `database_checkpoint_saver.py` under `services/src/airunner_services/llm/managers/`.
- **Knowledge and RAG**: `document.py`, `embedding.py`, `companion_fact.py`, `companion_session.py`, `companion_turn.py`.
- **Agent configs and custom tools**: `agent_config.py` (`agent_configs` table) and `llm_tool.py`.
- **Settings**: database rows (`airunner_settings.py`, `llm_generator_settings.py`, `memory_settings.py`, etc.).

Supported engines:

- **SQLite** (default): under `AIRUNNER_BASE_PATH` (`~/.local/share/airunner/data/`).
- **PostgreSQL**: configured via `AIRUNNER_DATABASE_URL` and normalized for Psycopg 3 through `services/src/airunner_services/runtimes/postgresql_runtime.py`.

See [Database](Database.md) for migration commands and conventions.

## LLM System Architecture

The LLM layer runs one LangGraph workflow (`WorkflowManager` in `services/src/airunner_services/llm/workflow_manager.py`) with database checkpointing (`DatabaseCheckpointSaver`) and per-request tool-category filtering (`ToolFilteringMixin` and `ToolClassificationMixin`).

- **Structured workflow state** (`services/src/airunner_services/llm/agents/workflow_state.py`): supports predefined workflows (`research`, `writing`, `math`, `simple`), runtime-defined `dynamic` workflows, phases (`discovery`, `planning`, `execution`, `review`, `complete`), and TODO tracking (`TodoStatus`). `WorkflowType.CODING` remains only as a legacy compatibility enum value and is rejected by `start_workflow`.
- **Tool registry**: built-in tools register via `@tool` in `services/src/airunner_services/llm/core/tool_registry.py` and live under `services/src/airunner_services/llm/tools/`, `tools/web_tools.py`, `llm/agents/workflow_tools.py`, and `llm/long_running/`. Custom tools persist in `llm_tool.py`.

See [Tool & Agent System](Tool-Agent-System.md) and [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md).

## Worker Pattern

Background workers inherit from `Worker` (`services/src/airunner_services/workers/worker.py`), which combines `RuntimeContextMixin`, `MediatorMixin`, and non-Qt runtime shims (`utils/application/runtime_primitives.py`).

```python
from typing import Any
from airunner_common.contract_enums import SignalCode
from airunner_services.workers.worker import QueueType, Worker

class MyWorker(Worker):
    queue_type = QueueType.GET_NEXT_ITEM  # or GET_LAST_ITEM, NONE

    def handle_message(self, message: Any):
        result = self.process(message)
        self.emit_signal(SignalCode.RESULT, {"data": result})
```

- **Queue types**: FIFO (`GET_NEXT_ITEM`), LIFO (`GET_LAST_ITEM`), or immediate (`NONE`).
- **Shipped workers**: `llm_generate_worker.py`, `sd_worker.py`, `tts_generator_worker.py`, `audio_processor_worker.py`, `image_export_worker.py`.

## Further Reading

- [Development](Development.md) - Setup and contributor workflow
- [Database](Database.md) - Schema, engines, and Alembic migrations
- [Modules](Modules.md) - Component module overview
- [Messaging System](Messaging-System.md) - Signal mediator and runtime IPC
- [Tool & Agent System](Tool-Agent-System.md) - Tool registry, workflow state, and agents
- [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md) - Per-request tool selection
- [Agents](Agents.md) - Expert agent registry and router
- [Knowledge System](Knowledge-System.md) - Daily markdown memory and fact retention
