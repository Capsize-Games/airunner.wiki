# Mode-Based Architecture - Quick Start Guide

Get started with AI Runner's intelligent mode-based routing in 5 minutes.

## What is Mode-Based Routing?

Mode-based routing automatically directs your queries to specialized AI agents optimized for different tasks:

- **Author** 🖋️ - "Write a blog post" → Uses writing tools
- **Code** 💻 - "Debug this function" → Uses programming tools  
- **Research** 🔍 - "Find sources on AI" → Uses research tools
- **QA** ❓ - "Explain how this works" → Uses explanation tools
- **General** ⚙️ - Multi-domain tasks → Uses all tools

**Why use it?**
- ✅ **Faster** - 4-6 focused tools per mode (vs 37 global tools)
- ✅ **Smarter** - Specialized context for each domain
- ✅ **Trackable** - Monitor which agent handled your query
- ✅ **Optional** - Backward compatible, opt-in only

---

## 1-Minute Start

### Enable Mode Routing

```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

# Old way (general workflow)
manager = WorkflowManager()

# New way (mode-based routing)
manager = WorkflowManager(use_mode_routing=True)

# That's it! Same API, smarter routing
response = manager.process("Write code to parse JSON")
# Automatically routes to CODE mode
```

**No other changes required!** Existing code continues to work.

---

## 5-Minute Tutorial

### Example 1: Writing Tasks → Author Mode

```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

manager = WorkflowManager(use_mode_routing=True)

# Creative writing
response = manager.process("Write a haiku about programming")
# Routes to: AUTHOR mode
# Uses: write_document, format_markdown, etc.

# Technical documentation
response = manager.process("Document this API endpoint: POST /users")
# Routes to: AUTHOR mode
# Uses: write_document, generate_outline, etc.
```

### Example 2: Programming Tasks → Code Mode

```python
# Write code
response = manager.process("Create a Python function to calculate factorial")
# Routes to: CODE mode
# Uses: execute_code, generate_tests, etc.

# Debug code
response = manager.process("""
    Debug this:
    def avg(nums):
        return sum(nums) / len(nums)
    Error: ZeroDivisionError
""")
# Routes to: CODE mode
# Uses: debug_code, explain_code, etc.
```

### Example 3: Research Tasks → Research Mode

```python
# Information gathering
response = manager.process("Research the benefits of functional programming")
# Routes to: RESEARCH mode
# Uses: search_web, extract_facts, generate_citations, etc.

# Fact-checking
response = manager.process("Verify: Python was created in 1991")
# Routes to: RESEARCH mode
# Uses: verify_claim, search_web, etc.
```

### Example 4: Questions → QA Mode

```python
# Factual questions
response = manager.process("What is the capital of France?")
# Routes to: QA mode
# Uses: answer_question, verify_answer, etc.

# Explanations
response = manager.process("Explain how neural networks learn")
# Routes to: QA mode
# Uses: explain_concept, provide_examples, etc.
```

---

## Advanced: Force a Specific Mode

Skip intent classification and force a specific mode:

```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager
from airunner.components.llm.managers.mode_router import IntentMode

# Always use CODE mode
code_manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE
)

# Even non-code queries use CODE mode
response = code_manager.process("Write documentation")
# Uses: CODE mode (not AUTHOR)
```

**When to use:**
- Building code-only applications (IDE plugins)
- Performance optimization (skip classification)
- Testing specific agent behavior

---

## Check Which Mode Was Used

```python
from airunner.components.llm.managers.mode_router import ModeRouter

router = ModeRouter(chat_model=your_llm)

# Test classification
intent = router.classify_intent("Write a blog post about AI")
print(f"Will route to: {intent}")  # Output: IntentMode.AUTHOR

intent = router.classify_intent("Debug this Python code")
print(f"Will route to: {intent}")  # Output: IntentMode.CODE
```

---

## Enable Debug Logging

See which agents are selected:

```python
import logging

# Enable debug logs
logging.getLogger("airunner.components.llm.managers").setLevel(logging.DEBUG)

manager = WorkflowManager(use_mode_routing=True)
response = manager.process("Write code to parse JSON")

# Console output:
# DEBUG: Classified intent: CODE
# DEBUG: Routing to code_agent
# DEBUG: Tools available: execute_code, debug_code, review_code, ...
```

---

## Migration Checklist

### ✅ Step 1: Update WorkflowManager
```python
# Before
manager = WorkflowManager()

# After  
manager = WorkflowManager(use_mode_routing=True)
```

### ✅ Step 2: Test Existing Code
Run your test suite - everything should still work (backward compatible).

### ✅ Step 3: Monitor Performance
Enable logging and monitor which agents are selected:
```python
logging.getLogger("airunner.components.llm.managers").setLevel(logging.DEBUG)
```

### ✅ Step 4: Optimize (Optional)
Use mode override for known task types:
```python
# If you know all tasks are code-related
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE
)
```

---

## Common Patterns

### Pattern 1: Application with Mixed Tasks

```python
class MyApp:
    def __init__(self):
        # Use mode routing for intelligent dispatch
        self.manager = WorkflowManager(use_mode_routing=True)
    
    def handle_user_query(self, query: str):
        # Automatically routed to best agent
        return self.manager.process(query)
```

### Pattern 2: Specialized Application

```python
class CodeAssistant:
    def __init__(self):
        # Force CODE mode for all queries
        self.manager = WorkflowManager(
            use_mode_routing=True,
            mode_override=IntentMode.CODE
        )
    
    def help_with_code(self, code_query: str):
        return self.manager.process(code_query)
```

### Pattern 3: Gradual Rollout

```python
import os

# Control via environment variable
USE_MODES = os.getenv("ENABLE_MODE_ROUTING", "false").lower() == "true"

manager = WorkflowManager(use_mode_routing=USE_MODES)

# Deploy with ENABLE_MODE_ROUTING=false
# Test in staging with ENABLE_MODE_ROUTING=true
# Gradually enable in production
```

---

## Troubleshooting

### Problem: Wrong agent selected

**Solution:** Use mode override
```python
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE  # Force correct mode
)
```

### Problem: Missing tools

**Solution:** Use GENERAL mode (has all tools)
```python
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.GENERAL
)
```

### Problem: Slower performance

**Cause:** Extra LLM call for classification

**Solution:** Use mode override to skip classification
```python
# Skip classification for known code tasks
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE
)
```

---

## What's Next?

### Learn More

- **[Mode-Based Architecture](Mode-Based-Architecture.md)** - Complete technical guide
- **[Mode-Based Architecture Examples](Mode-Based-Architecture-Examples.md)** - Detailed usage examples
- **[Trajectory Evaluation Guide](Trajectory-Evaluation-Guide.md)** - Monitor agent performance

### Extend the System

- **Create custom agents** - Add new specialized modes
- **Add custom tools** - Extend agent capabilities
- **Monitor performance** - Use trajectory evaluation

### Get Help

- [GitHub Issues](https://github.com/Capsize-Games/airunner/issues)
- [Discord Community](https://discord.gg/PUVDDCJ7gz)
- [Documentation Wiki](https://github.com/Capsize-Games/airunner/wiki)

---

## Summary

**Mode-based routing makes AI Runner smarter by:**

1. **Automatic Intent Classification** - Detects what you're trying to do
2. **Specialized Agent Routing** - Sends queries to domain experts
3. **Focused Tool Sets** - Each agent uses only relevant tools
4. **Backward Compatible** - Existing code works unchanged
5. **Optional** - Opt-in with `use_mode_routing=True`

**Get started now:**
```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

manager = WorkflowManager(use_mode_routing=True)
response = manager.process("Your query here")
```

That's it! 🚀
