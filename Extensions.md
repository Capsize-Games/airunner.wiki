## AI Runner Extensions

The Qt GUI plugin system previously documented here — an `extensions` directory under the AI Runner base path, `BasePlugin` / `BaseWidget` classes, PySide6 `QWidget` widgets, and `SignalCode` communication — is retired. There is no GUI, no `BasePlugin`, no `BaseWidget`, and no widget system in the current headless service.

Extension in the current codebase means LLM tool extensions: external code can register additional tools through the same `ToolRegistry` used by built-in tools. There is no separate widget/plugin install directory and no `--debug` plugin log directory documented for this system.

## Tool extensions

Built-in tools register through the `@tool` decorator in `airunner_services.llm.core.tool_registry` (see [Tools](Tools.md)). When `airunner_services.llm.tools` is imported, explicitly enabled external extensions are loaded last through the extensions loader and may override a built-in tool by registering the same name. Extensions are optional and must never break tool import.

To add a tool, register a function with `@tool` using the current import path and `ToolCategory`:

```python
from airunner_services.llm.core.tool_registry import ToolCategory, tool

@tool(
    name="my_custom_tool",
    category=ToolCategory.SYSTEM,
    description="Does something useful",
    keywords=["custom", "useful"],
    defer_loading=False,
)
def my_custom_tool(param: str) -> str:
    return f"Processed: {param}"
```

Keep extension code outside the `services/` checkout or as an explicitly enabled module; do not put widget code back into the service, since there is no GUI to display it.

## See also

- [Tools](Tools.md) — the tool registry and built-in tools.
- [Plugins](Plugins.md) — retirement note for the old plugin system.
