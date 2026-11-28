# Agent Management System

The agents component (`services/src/airunner_services/agents/`) provides an in-process registry, router, and templates for specialized expert agents. Expert agents are specialized AI assistants that excel at specific tasks or domains. The daemon exposes agent state through its HTTP API; the registry and routers below are service-internal.

## Overview

- **ExpertAgent base class** (`expert_agent.py`) - abstract base class for specialized agents. Each agent declares its name, description, and a list of `AgentCapability` entries (name, description, keywords, priority).
- **AgentRegistry** (`agent_registry.py`) - thread-safe registry for discovering and retrieving registered agents by name or capability.
- **AgentRouter** (`agent_router.py`) - routes tasks to the best-matching registered agent.
- **Templates** (`templates.py`) - predefined configurations in `AGENT_TEMPLATES` (`research`, `creative`, `custom`) with a default system prompt and recommended tool names.
- **Expert agents** (`expert_agents/`) - shipped implementations (`creative_agent.py`, `research_agent.py`).

## Agent Templates

`AGENT_TEMPLATES` in `services/src/airunner_services/agents/templates.py` defines three templates:

| Template | Description | Suggested tools |
|----------|-------------|---------------|
| `research` | Research assistant for finding and analyzing information | `search_web`, `read_file`, `search_files`, `recall_knowledge`, `extract_knowledge` |
| `creative` | Creative writing and content generation specialist | `generate_image`, `write_file`, `read_file`, `search_files` |
| `custom` | User-defined configuration | User-selected |

Each template carries a `system_prompt` string and a `tools` list. Resolve one with `get_template(name)`; unknown names raise a `KeyError` naming the available templates.

## Creating Agents

```python
from airunner_services.agents.templates import get_template, AgentTemplate

template = get_template("research")
# template.system_prompt and template.tools come from the definition above
```

For a custom agent, subclass `ExpertAgent` and register the instance with an `AgentRegistry`:

```python
from airunner_services.agents.agent_registry import AgentRegistry
from airunner_services.agents.expert_agent import ExpertAgent

registry = AgentRegistry()
registry.register(my_agent_instance)  # raises ValueError on duplicate names
```

## Registry API

```python
registry.register(agent)                       # ValueError if name already registered
registry.unregister(agent_name)                # KeyError if name not found
registry.get(agent_name)                       # ExpertAgent or None
registry.list_agents()                         # names of registered agents
registry.list_agents_by_capability("research") # agents matching a capability
```

## Agent Runtime Records

Agent sessions, runs, tasks, messages, and tool calls are persisted under `services/src/airunner_services/agents/runtime/` (for example `agent_run_record.py`, `agent_task_record.py`, `agent_tool_call_record.py`, `agent_role.py`). These records are the service-side state for agent coordination; the HTTP surface for them is provided by the daemon API routes.

## Database Storage

Custom agent definitions are persisted in the `agent_configs` table (`services/src/airunner_services/database/models/agent_config.py`):

```python
class AgentConfig(BaseModel):
    __tablename__ = "agent_configs"
    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String(255), nullable=False, unique=True, index=True)
    description = Column(Text, nullable=True)
    system_prompt = Column(Text, nullable=False)
    tools = Column(Text, nullable=True)  # comma-separated; see tool_list property
    template = Column(String(50), nullable=False, default="custom", index=True)
    created_at = Column(DateTime, nullable=False, default=datetime.utcnow, index=True)
    updated_at = Column(DateTime, nullable=False, default=datetime.utcnow, onupdate=datetime.utcnow)
    is_active = Column(Integer, nullable=False, default=1, index=True)
```

The `tool_list` property parses `tools` into a list and writes it back as a comma-separated string. `to_dict()` serializes the full record including `is_active` as a boolean.

## See Also

- [Tool-Agent-System.md](Tool-Agent-System.md) - Tool registry, workflow state, and agent system
- [Architecture.md](Architecture.md) - System design
