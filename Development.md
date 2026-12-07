# Development

AI Runner is a headless model-worker service consisting of the daemon and FastAPI application in `services/` plus the Python launcher in `native/`. Contributions target the service, launcher, native sidecar integration, packaging, and documentation.

## Setup

See [Installation](Installation-instructions.md) for all deployment options and [CONTRIBUTING.md](https://github.com/Capsize-Games/airunner/blob/master/CONTRIBUTING.md) for contributor policy and review rules.

Create an isolated local environment with `uv` (requires Python 3.13.3+; Linux CI uses 3.13.5):

```bash
git clone https://github.com/Capsize-Games/airunner.git
cd airunner
uv venv --python 3.13.5 .venv
uv pip install --python .venv/bin/python -e "./services[development]" -e ./native
```

`airunner-common~=6.1.8` resolves from PyPI. Extras that pull in `airunner-tts-vendor` (`all`, `headless`, `desktop`, `tts-python`, and related aggregates) are not installable from public indexes (issue [#2413](https://github.com/Capsize-Games/airunner/issues/2413)); use `./services[development]` for local development.

## Environment Variables

Set runtime configuration in your shell or a `.env` file before starting the service, and never commit API keys or secrets. Common variables include `AIRUNNER_DATABASE_URL` ([Database](Database.md)), `AIRUNNER_API_KEY`, `AIRUNNER_CONTENT_POLICY_MODE`, `AIRUNNER_LLAMA_BACKEND`, and `AIRUNNER_LOG_LEVEL` ([Settings](Settings.md)):

```bash
export AIRUNNER_DATABASE_URL="sqlite:///path/to/database.db"
export AIRUNNER_LOG_LEVEL="DEBUG"
```

## Running the Service Locally

Console entry points are declared in `services/setup.py` (`airunner-headless`, `airunner-daemon`, `airunner-service`):

```bash
airunner-headless
```

`airunner-headless` supervises a daemon and binds `127.0.0.1:8080` by default. For container development against live checkout mounts (requires staged reviewed inputs; see [Installation](Installation-instructions.md)):

```bash
docker compose -f docker-compose.dev.yml run --rm --service-ports airunner
```

## Testing and Quality Checks

Service tests live under `services/tests/` (`testpaths = ["services/tests"]` in root `pyproject.toml`), following `test_<module_name>.py`:

```bash
# Fast bootstrap check
.venv/bin/python -m pytest services/tests/test_service_bootstrap.py -q

# Full unit suite or component slice
.venv/bin/python scripts/run_tests.py --unit
.venv/bin/python scripts/run_tests.py --component llm
```

Runtime smoke and functional suites may require native sidecars, local models, or a GPU. Treat skipped tests or missing runtime resources as unverified rather than passing. See [Evaluation and Testing](Evaluation-Testing-Strategy.md) for the test matrix and external `airunner-eval` harness.

Advisory code-quality reports:

```bash
.venv/bin/python scripts/code_quality_report.py --path services/src/airunner_services
.venv/bin/python scripts/services_complexity_report.py
```

## Code Style

Follow [Style Guide](Style-guide.md) (PEP 8, 4-space indentation, 79-character line length):

```bash
black .
flake8 services/src/airunner_services
mypy services/src/airunner_services
```

Optional VS Code settings for `black` and 72/79-column rulers:

```json
{
  "black-formatter.args": ["--line-length", "79"],
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true,
    "editor.rulers": [
      { "column": 72, "color": "#222" },
      { "column": 79, "color": "#888" }
    ]
  }
}
```

## Documentation Layout

- Package READMEs (`services/README.md`, `native/README.md`) and design docs (`docs/` in the main repo) live alongside the code they describe.
- Supplementary operator and developer guides live in this wiki (`Capsize-Games/airunner.wiki`).

## Working with AI Coding Tools

AI coding tools are welcome for focused changes such as unit tests, bug fixes, and scoped modules:

- Point the tool at existing service modules as references and give concrete acceptance criteria.
- Run formatting, linting, and targeted tests locally and inspect diffs before opening a pull request.
- Share prompts and workflows in the [Discord community](https://discord.gg/7254Hkzc4T).

## LLM, Agent, and Tool Development

### Workflow State Machine

Structured multi-phase tasks use `WorkflowState` and `WorkflowType` (`services/src/airunner_services/llm/agents/workflow_state.py`) with `research`, `writing`, `math`, `simple`, and `dynamic` workflows:

```python
from airunner_services.llm.agents.workflow_state import WorkflowState, WorkflowType

state = WorkflowState(workflow_type=WorkflowType.RESEARCH)
```

Workflow tools live in `services/src/airunner_services/llm/agents/workflow_tools.py`. See [Tool & Agent System](Tool-Agent-System.md) and [Workflows](Workflows.md).

### Creating Expert Agents

1. Subclass `ExpertAgent` (`services/src/airunner_services/agents/expert_agent.py`), register capabilities with `register_capability(...)`, and implement `async execute_task(self, task, context=None)`.
2. Register the agent with `AgentRegistry` (`services/src/airunner_services/agents/agent_registry.py`) and route tasks via `AgentRouter`.
3. Add unit tests under `services/tests/` covering capability scoring and `execute_task`.

See [Agents](Agents.md) for full examples and `AgentConfig` persistence.

### Creating LLM Tools

1. Decorate the function with `@tool` from `airunner_services.llm.core.tool_registry`:

```python
from airunner_services.llm.core.tool_registry import ToolCategory, tool

@tool(
    name="my_custom_tool",
    category=ToolCategory.RESEARCH,
    description="What this tool does",
)
def my_custom_tool(param: str) -> str:
    """Tool description for the model.

    Args:
        param: Parameter description.

    Returns:
        Result description.
    """
    return f"Result: {param}"
```

2. Place the module in `services/src/airunner_services/llm/tools/` and import/export it in `services/src/airunner_services/llm/tools/__init__.py`.
3. Add unit tests under `services/tests/`.

Available `ToolCategory` values (`services/src/airunner_services/llm/core/tool_registry.py`):

- **Task-oriented**: `AUTHOR`, `CODE`, `RESEARCH`, `QA`
- **Cross-mode**: `CHAT`, `IMAGE`, `SYSTEM`, `FILE`, `MATH`, `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`
- **Legacy (still routed)**: `SEARCH`, `RAG`, `USER`

## Submitting Changes

1. Fork `Capsize-Games/airunner` and branch from `master`.
2. Keep pull requests focused and update related documentation when behavior changes.
3. Run the relevant tests under `services/tests/` and include exact test output in the pull request description.
4. Keep model weights, credentials, policy corpora, and local runtime state out of commits, and preserve Apache-2.0 and third-party license notices.
