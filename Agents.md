# Agent Management System

The agents package (`services/src/airunner_services/agents/`) provides an in-process registry, keyword-scored router, expert agent implementations, and runtime state records. External consumers interact with the daemon over HTTP and WebSocket; the classes below are service-internal.

## Components

- **`ExpertAgent` and `AgentCapability`** (`expert_agent.py`): abstract base class for specialized agents. Each agent declares its name, description, and `AgentCapability` entries (name, description, keywords, and priority `0`–`10`) and implements `async execute_task(task, context=None)`.
- **`AgentRegistry`** (`agent_registry.py`): thread-safe registry for registering, discovering, and scoring expert agents by name, capability, or task text.
- **`AgentRouter`** (`agent_router.py`): scores registered agents against a task and executes the best match (or multiple collaborating agents) asynchronously with timeouts.
- **Shipped expert agents** (`expert_agents/`): `ResearchExpertAgent` (`research_agent.py`) and `CreativeExpertAgent` (`creative_agent.py`).
- **Runtime records** (`runtime/`): dataclasses for agent sessions, runs, tasks, messages, handoffs, tool calls, meetings, and research briefs/evidence.

## Creating and Registering an Agent

Subclass `ExpertAgent`, register capabilities in `__init__`, implement `execute_task`, and register the instance with `AgentRegistry`:

```python
from typing import Any, Dict, Optional
from airunner_services.agents import (
    AgentRegistry,
    AgentRouter,
    ExpertAgent,
)


class SummaryAgent(ExpertAgent):
    def __init__(self):
        super().__init__(
            name="summary_agent",
            description="Summarizes notes and documents",
        )
        self.register_capability(
            name="summarization",
            description="Condense text into bullet points",
            keywords=["summarize", "summary", "tl;dr"],
            priority=8,
        )

    async def execute_task(
        self, task: str, context: Optional[Dict] = None
    ) -> Dict[str, Any]:
        return {"success": True, "result": f"Handled: {task}", "metadata": {}}


registry = AgentRegistry()
registry.register(SummaryAgent())

router = AgentRouter(registry)
# Inside an async function:
# result = await router.route_task("Summarize the release notes")
```

## Registry and Router API

```python
registry.register(agent)                           # raises ValueError on duplicate name
registry.unregister(agent_name)                    # raises KeyError if missing
registry.get(agent_name)                           # ExpertAgent or None
registry.list_agents()                             # list of registered names
registry.list_agents_by_capability("research")     # agent names matching capability
registry.find_agents_for_task(task, min_score=0.1) # scored (agent, score) pairs
registry.get_agent_info(agent_name)                # metadata dict or None
registry.clear()                                   # remove all registered agents
```

`AgentRouter` exposes:

- `await router.route_task(task, context=None, ...)`: selects and runs the highest-scoring agent(s) for `task`.
- `await router.collaborate(task, agent_names, context=None)`: coordinates multiple named agents on one task.

## Database Persistence

Custom agent configurations persist in the `agent_configs` table (`services/src/airunner_services/database/models/agent_config.py`):

```python
class AgentConfig(BaseModel):
    __tablename__ = "agent_configs"
    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String(255), nullable=False, unique=True, index=True)
    description = Column(Text, nullable=True)
    system_prompt = Column(Text, nullable=False)
    tools = Column(Text, nullable=True)  # comma-separated; exposed via tool_list
    template = Column(String(50), nullable=False, default="custom", index=True)
    created_at = Column(DateTime, nullable=False, default=datetime.utcnow, index=True)
    updated_at = Column(DateTime, nullable=False, default=datetime.utcnow, onupdate=datetime.utcnow)
    is_active = Column(Integer, nullable=False, default=1, index=True)
```

`AgentConfig.tool_list` parses `tools` into a `list[str]` and writes it back as a comma-separated string. `to_dict()` serializes the record with `is_active` as a boolean.

## See Also

- [Tool & Agent System](Tool-Agent-System.md) - Tool registry, workflow state, and code sandbox
- [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md) - Per-request tool filtering
- [Architecture](Architecture.md) - System design
