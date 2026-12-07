# AI Runner Extensions

AI Runner is a headless service; the retired Qt GUI plugin system (`BasePlugin`, `BaseWidget`, `PluginLoader`, and `~/.local/share/airunner/plugins/`) is no longer part of the codebase. Extending the service today means registering custom LLM tools through `ToolRegistry`.

## Tool Extensions

Built-in tools register via the `@tool` decorator in `airunner_services.llm.core.tool_registry` (see [Tools](Tools.md)). Both `airunner_services.llm.tools` and `ToolRegistry` check for an optional `airunner_services.llm.core.extensions_loader.load_extensions` hook inside a best-effort `try/except` block so external tool loaders can run after built-in tools and override a tool by registering the same name without breaking imports when no extension loader is installed.

To register a tool against the service registry:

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

Keep extension code outside the core service modules or in an explicitly imported package, and do not add GUI widget code to `services/`.

## See Also

- [Tools](Tools.md) - Built-in tool inventory and registration
- [Tool & Agent System](Tool-Agent-System.md) - Registry, workflow state, and sandbox validation
- [Architecture](Architecture.md) - Service package boundaries
