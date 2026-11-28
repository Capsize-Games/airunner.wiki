# Plugins

The plugin system previously documented here — dynamic loading from `~/.local/share/airunner/plugins/`, a `Plugin` class with `run` / `on_message` / `on_response` / `on_tool_call` / `cleanup` hooks, `PluginLoader` from `airunner.components.plugins.plugin_loader`, and `register_tool` from `airunner.components.tools.registry` — is retired. The `airunner.components` package and the Qt desktop GUI do not exist in the current headless service, and none of those paths or hooks are present in `services/src/airunner_services/`.

To extend AI Runner today, register LLM tools through the `ToolRegistry` instead. See [Extensions](Extensions.md) and [Tools](Tools.md).

## See also

- [Extensions](Extensions.md) — tool extensions.
- [Architecture](Architecture.md) — system design.
- [Tools](Tools.md) — tool system.
