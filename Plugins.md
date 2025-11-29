# Plugins

AI Runner supports plugins to extend functionality with custom features.

## Overview

The plugin system allows:

- Dynamic loading of custom plugins
- No code modification required for core AI Runner
- Each plugin is isolated in its own directory
- Simple Python-based plugin interface

## Plugin Directory Structure

Plugins are stored in the plugins directory:

```
~/.local/share/airunner/plugins/
├── my_plugin/
│   └── plugin.py
├── another_plugin/
│   └── plugin.py
└── ...
```

## Writing a Plugin

### Basic Structure

1. Create a subdirectory under the plugins directory
2. Add a `plugin.py` file
3. Define a `Plugin` class

### Example Plugin

```python
# plugins/my_plugin/plugin.py

class Plugin:
    """Example plugin for AI Runner."""
    
    def __init__(self):
        """Initialize the plugin."""
        print("My Plugin Initialized!")
    
    def run(self):
        """Main plugin logic."""
        print("Plugin logic goes here.")
    
    def on_message(self, message: str) -> str:
        """Handle incoming messages."""
        # Modify or process messages
        return message
    
    def cleanup(self):
        """Clean up resources on unload."""
        pass
```

### Plugin Lifecycle

1. **Loading**: Plugin loader scans the plugins directory
2. **Instantiation**: `Plugin` class is instantiated
3. **Running**: Plugin methods are called as needed
4. **Cleanup**: `cleanup()` called on shutdown

## Using Plugins

### Loading Plugins

```python
from airunner.components.plugins.plugin_loader import PluginLoader

# Load all plugins
loader = PluginLoader("~/.local/share/airunner/plugins")
plugins = loader.load_plugins()

# Use loaded plugins
for plugin in plugins:
    plugin.run()
```

### Plugin Discovery

The loader automatically:

- Scans subdirectories for `plugin.py` files
- Looks for `Plugin` class in each module
- Creates instances of valid plugins
- Restores `sys.path` after loading to avoid conflicts

## Plugin API

### Available Hooks

| Hook | Description |
|------|-------------|
| `__init__` | Called when plugin is loaded |
| `run` | Main execution entry point |
| `on_message` | Called for each user message |
| `on_response` | Called for each AI response |
| `on_tool_call` | Called when tools are invoked |
| `cleanup` | Called on plugin unload |

### Accessing AI Runner

Plugins can access AI Runner components:

```python
class Plugin:
    def __init__(self, app=None):
        self.app = app
    
    def run(self):
        if self.app:
            # Access settings
            settings = self.app.settings
            
            # Access LLM
            llm = self.app.llm_manager
```

## Best Practices

1. **Isolation**: Keep plugin dependencies self-contained
2. **Error Handling**: Catch exceptions to prevent crashes
3. **Cleanup**: Release resources in `cleanup()`
4. **Logging**: Use AI Runner's logging system
5. **Configuration**: Store plugin config in plugin directory

## Examples

### Message Logger Plugin

```python
class Plugin:
    def __init__(self):
        self.log_file = open("messages.log", "a")
    
    def on_message(self, message: str) -> str:
        self.log_file.write(f"User: {message}\n")
        self.log_file.flush()
        return message
    
    def on_response(self, response: str) -> str:
        self.log_file.write(f"AI: {response}\n")
        self.log_file.flush()
        return response
    
    def cleanup(self):
        self.log_file.close()
```

### Custom Tool Plugin

```python
from airunner.components.tools.registry import register_tool

class Plugin:
    def __init__(self):
        self._register_tools()
    
    def _register_tools(self):
        @register_tool(name="my_custom_tool")
        def custom_tool(param: str) -> str:
            return f"Processed: {param}"
```

## See Also

- [Extensions](Extensions.md) - Extension system
- [Architecture](Architecture.md) - System design
- [Tools](Tools.md) - Tool system
