## Overview

This repository contains AI Runner's headless service: the daemon and FastAPI implementation in `services/`, plus the Python launcher in `native/`. The Qt desktop application and desktop storefront are retired; there is no GUI to build or test. Contributions should target the service, its Python launcher, native sidecar integration, packaging, or documentation.

## Installation

[See installation page for detailed instructions](https://github.com/Capsize-Games/airunner/wiki/Installation-instructions).

For local development, create an isolated environment with `uv` and install the service package and development tools:

```bash
uv venv --python 3.13.5 .venv
uv pip install --python .venv/bin/python -e "./services[development]"
```

The base metadata requires `airunner-common~=6.1.8`; its reviewed wheel is published in the [common v6.1.8 GitHub release](https://github.com/Capsize-Games/airunner-common/releases/tag/v6.1.8), while PyPI publication remains paused. See [CONTRIBUTING.md](https://github.com/Capsize-Games/airunner/blob/master/CONTRIBUTING.md) for the current contributor path and dependency status.

## Environment Variables

- All values must be set in your environment or a `.env` file before running the service.
- Be careful not to share sensitive tokens or API keys publicly.
- See `services/README.md` for the API key (`AIRUNNER_API_KEY`), content policy (`AIRUNNER_CONTENT_POLICY_MODE`), and native backend (`AIRUNNER_LLAMA_BACKEND`) variables, and [Database.md](Database.md) for `AIRUNNER_DATABASE_URL`.

## Development Guidelines

### Documentation

All user-facing documentation lives in this wiki repository. Component-level `README.md` files in the main repository (for example `services/README.md`, `native/README.md`) are part of the code. Design and architecture notes that belong with the code live under `docs/` in the main repository (for example `docs/architecture/layered_product_architecture.md`).

### AI development tools

_**The use of AI tools to develop AI Runner is encouraged.**_

- Keep full agent development limited to focused changes such as widgets (where applicable), tests, and small features.
- Point your agent at existing code as a reference and provide detailed instructions.
- Do some manual testing to ensure everything works as expected.
- Your code must still be formatted correctly and follow other expected development standards.
- Agents tend to fail on large features that span multiple modules.
- [Join the Discord server](https://discord.gg/PUVDDCJ7gz) and share some of the things you create and the prompts and techniques you used to create them.

### Setting Up the Environment

1. Clone the repository:
   ```bash
   git clone https://github.com/Capsize-Games/airunner.git
   cd airunner
   ```
2. Install dependencies:
   ```bash
   uv venv --python 3.13.5 .venv
   uv pip install --python .venv/bin/python -e "./services[development]"
   ```
3. Set up environment variables in a `.env` file or export them directly:
   ```bash
   export AIRUNNER_DATABASE_URL="sqlite:///path/to/database.db"
   export AIRUNNER_LOG_LEVEL="DEBUG"
   ```

### Running the Service in Development Mode

Use the service console entry points declared in `services/setup.py` (`airunner-daemon`, `airunner-headless`, `airunner-service`):

```bash
airunner-headless
```

`airunner-headless` supervises a daemon and exposes its HTTP API on loopback by default. See `services/README.md` for the compose-based runs:

```bash
docker compose -f docker-compose.dev.yml run --rm --service-ports airunner
```

### Testing

Test files live under `services/tests/`, following the naming convention `test_<module_name>.py`.

```bash
# Focused bootstrap check (must pass)
.venv/bin/python -m pytest services/tests/test_service_bootstrap.py -q
```

The suite also includes runtime smoke and functional checks that can require sidecars, model files, or GPU capacity. A skipped test or absent model does not verify that workload; report them as unverified.

Use the quality reports as advisory review tools:

```bash
.venv/bin/python scripts/code_quality_report.py --path services/src/airunner_services
.venv/bin/python scripts/services_complexity_report.py
```

### Code Style

- Use spaces for indentation.
- Follow PEP 8 guidelines for Python code.
- Use `black` for code formatting:
  ```bash
  black .
  ```
  - Check for linting issues with `flake8`: **Note:** This one is optional, but recommended.
  ```bash
  flake8 services/src/airunner_services
  ```

### Editor Configuration

If you're using VSCode add this to the settings:

```json
{
   "black-formatter.args": ["--line-length", "79"],
   "[python]": {
        "editor.defaultFormatter": "ms-python.black-formatter",
        "editor.formatOnSave": true,
        "editor.rulers": [
          {
            "column": 72,
            "color": "#222"
          },
          {
            "column": 79,
            "color": "#888"
          },
      ]
    }
}
```

### Contributing

- Fork the repository and create a feature branch.
- Ensure all tests pass before submitting a pull request.
- Include detailed commit messages and documentation for new features.

---

## LLM & Agent Development

### Workflow State Machine

The LLM layer uses a structured workflow state machine (`services/src/airunner_services/llm/agents/workflow_state.py`) with predefined workflows (coding, research, writing, math), dynamic LLM-defined workflows, phases (discovery, planning, execution, review, complete), and TODO tracking:

```python
from airunner_services.llm.agents.workflow_state import WorkflowState, WorkflowType

state = WorkflowState(workflow_type=WorkflowType.RESEARCH)
```

Workflow tools for the LLM live in `services/src/airunner_services/llm/agents/workflow_tools.py`. See [Tool-Agent-System.md](Tool-Agent-System.md) for the tool registry, workflow tools, and dynamic workflow creation.

### Creating New Agents

To create a new specialized agent:

1. **Define State Schema:**
   ```python
   from typing import TypedDict, Annotated
   from langchain_core.messages import BaseMessage
   from langgraph.graph.message import add_messages

   class MyAgentState(TypedDict):
       messages: Annotated[list[BaseMessage], add_messages]
       custom_field: str
   ```

2. **Create the agent class** under `services/src/airunner_services/agents/` (see [Agents.md](Agents.md) for the `ExpertAgent` base class, `AgentRegistry`, and templates).

3. **Add Tests:**
   - Create `services/tests/test_my_agent.py`
   - Test agent initialization, compilation, and execution
   - Test trajectory and tool usage

4. **Register the agent** with the registry (`services/src/airunner_services/agents/agent_registry.py`).

### Tool Development

**Creating New Tools:**

1. **Define Tool Function:**
   ```python
   from airunner_services.llm.core.tool_registry import tool, ToolCategory

   @tool(
       name="my_custom_tool",
       category=ToolCategory.CODE,
       description="What this tool does",
   )
   def my_custom_tool(param: str) -> str:
       """Tool description for LLM.

       Args:
           param: Parameter description

       Returns:
           Result description
       """
       return f"Result: {param}"
   ```

2. **Register Tool:**
   - Add to the appropriate file in `services/src/airunner_services/llm/tools/`
   - Export from `__init__.py`
   - Tool automatically available to agents in matching category

3. **Test Tool:**
   ```python
   def test_my_custom_tool():
       result = my_custom_tool.invoke({"param": "test"})
       assert "Result: test" in result
   ```

**Tool Categories** (`services/src/airunner_services/llm/core/tool_registry.py`):
- **Mode-specific:** `AUTHOR`, `CODE`, `RESEARCH`, `QA`
- **Cross-mode:** `CHAT`, `IMAGE`, `SYSTEM`, `FILE`, `MATH`, `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`
- **Legacy:** `SEARCH`, `RAG`, `USER` (being phased out in favor of the categories above)

---

## Docker container maintenance

If you make changes to the build files, be sure to test them locally before doing a PR. For this you can use the `act` tool to run the GitHub actions locally.

- [Install act](https://lindevs.com/install-act-on-ubuntu/)
- Create a github personal access token
- Add the personal access token to a `.secrets` file in the root of the project. The file should look like this:
  ```bash
  CR_PAT=[REDACTED]
  ```
- Run the build action locally:
  ```bash
  act push --secret-file .secrets --verbose
  ```
