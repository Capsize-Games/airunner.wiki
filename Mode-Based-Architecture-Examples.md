# Mode-Based Architecture - Usage Examples

This guide provides practical examples for using AI Runner's mode-based routing system.

## Table of Contents

1. [Basic Usage](#basic-usage)
2. [Mode-Specific Examples](#mode-specific-examples)
3. [Advanced Patterns](#advanced-patterns)
4. [Migration Examples](#migration-examples)
5. [Troubleshooting](#troubleshooting)

---

## Basic Usage

### Enabling Mode-Based Routing

```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

# Enable mode routing (opt-in)
manager = WorkflowManager(use_mode_routing=True)

# Process queries - automatic routing
response = manager.process("Write a technical blog post about Python asyncio")
# Automatically routed to AUTHOR mode
```

### Checking Which Mode Was Used

```python
from airunner.components.llm.managers.mode_router import ModeRouter, IntentMode

# Create router
router = ModeRouter(chat_model=your_llm)

# Classify intent
intent = router.classify_intent("Debug this Python code: def foo(): return x")
print(f"Detected mode: {intent}")  # Output: IntentMode.CODE
```

---

## Mode-Specific Examples

### Author Mode 🖋️

**Use Cases:** Creative writing, technical documentation, content editing

```python
from airunner.components.llm.agents import AuthorAgent
from langchain_core.messages import HumanMessage

# Create Author agent
author = AuthorAgent(chat_model=llm)
graph = author.compile()

# Example 1: Blog post
result = graph.invoke({
    "messages": [HumanMessage(content="Write a blog post about the benefits of type hints in Python")],
    "writing_style": "technical",
    "content_type": "blog"
})

# Example 2: Creative writing
result = graph.invoke({
    "messages": [HumanMessage(content="Write a short story about a robot learning to paint")],
    "writing_style": "creative",
    "content_type": "story"
})

# Example 3: Documentation
result = graph.invoke({
    "messages": [HumanMessage(content="Document this API endpoint: POST /api/users")],
    "writing_style": "formal",
    "content_type": "documentation"
})
```

**Available Tools:**
- `write_document` - Create structured content
- `edit_content` - Revise and improve
- `format_markdown` - Apply formatting
- `generate_outline` - Plan structure

---

### Code Mode 💻

**Use Cases:** Programming, debugging, code review, test generation

```python
from airunner.components.llm.agents import CodeAgent
from langchain_core.messages import HumanMessage

# Create Code agent
coder = CodeAgent(chat_model=llm)
graph = coder.compile()

# Example 1: Implement a function
result = graph.invoke({
    "messages": [HumanMessage(content="Write a Python function to find the longest palindrome in a string")],
    "programming_language": "python",
    "task_type": "implement",
    "execution_context": "standalone"
})

# Example 2: Debug code
result = graph.invoke({
    "messages": [HumanMessage(content="""
        Debug this code:
        def calculate_average(numbers):
            return sum(numbers) / len(numbers)
        
        Error: ZeroDivisionError when numbers is empty
    """)],
    "programming_language": "python",
    "task_type": "debug",
    "execution_context": "project"
})

# Example 3: Code review
result = graph.invoke({
    "messages": [HumanMessage(content="""
        Review this function for performance:
        def find_duplicates(arr):
            duplicates = []
            for i in range(len(arr)):
                for j in range(i+1, len(arr)):
                    if arr[i] == arr[j]:
                        duplicates.append(arr[i])
            return duplicates
    """)],
    "programming_language": "python",
    "task_type": "review",
    "execution_context": "project"
})

# Example 4: Generate tests
result = graph.invoke({
    "messages": [HumanMessage(content="""
        Generate pytest tests for:
        def fibonacci(n: int) -> int:
            if n <= 1:
                return n
            return fibonacci(n-1) + fibonacci(n-2)
    """)],
    "programming_language": "python",
    "task_type": "test",
    "execution_context": "project"
})
```

**Available Tools:**
- `execute_code` - Run code snippets
- `debug_code` - Analyze and fix bugs
- `review_code` - Quality and style checks
- `generate_tests` - Create unit tests
- `refactor_code` - Improve structure
- `explain_code` - Add documentation

---

### Research Mode 🔍

**Use Cases:** Information gathering, fact-checking, citations, source synthesis

```python
from airunner.components.llm.agents import ResearchAgent
from langchain_core.messages import HumanMessage

# Create Research agent
researcher = ResearchAgent(chat_model=llm)
graph = researcher.compile()

# Example 1: Literature review
result = graph.invoke({
    "messages": [HumanMessage(content="Research the current state of quantum computing applications")],
    "research_topic": "quantum computing applications",
    "source_count": 5,
    "citation_style": "APA"
})

# Example 2: Fact-checking
result = graph.invoke({
    "messages": [HumanMessage(content="Verify: Python was created in 1991 by Guido van Rossum")],
    "research_topic": "Python history",
    "source_count": 3,
    "citation_style": "MLA"
})

# Example 3: Comparative analysis
result = graph.invoke({
    "messages": [HumanMessage(content="Compare React vs Vue.js for enterprise applications")],
    "research_topic": "React vs Vue comparison",
    "source_count": 4,
    "citation_style": "Chicago"
})
```

**Available Tools:**
- `search_web` - Find online information
- `extract_facts` - Pull key information
- `verify_claim` - Check accuracy
- `generate_citations` - Create references
- `summarize_sources` - Condense information

---

### QA Mode ❓

**Use Cases:** Answering questions, explanations, educational content

```python
from airunner.components.llm.agents import QAAgent
from langchain_core.messages import HumanMessage

# Create QA agent
qa = QAAgent(chat_model=llm)
graph = qa.compile()

# Example 1: Factual question
result = graph.invoke({
    "messages": [HumanMessage(content="What is the capital of France?")],
    "question_type": "factual",
    "requires_verification": True,
    "confidence_threshold": 0.95
})

# Example 2: Conceptual explanation
result = graph.invoke({
    "messages": [HumanMessage(content="Explain how neural networks learn")],
    "question_type": "conceptual",
    "requires_verification": False,
    "confidence_threshold": 0.8
})

# Example 3: Step-by-step instructions
result = graph.invoke({
    "messages": [HumanMessage(content="How do I set up a Python virtual environment?")],
    "question_type": "procedural",
    "requires_verification": False,
    "confidence_threshold": 0.9
})
```

**Available Tools:**
- `answer_question` - Provide direct answers
- `explain_concept` - Teach and clarify
- `provide_examples` - Illustrate ideas
- `verify_answer` - Check accuracy
- `suggest_resources` - Recommend materials
- `assess_understanding` - Test comprehension

---

## Advanced Patterns

### Mode Override

Force a specific mode regardless of intent classification:

```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager
from airunner.components.llm.managers.mode_router import IntentMode

# Always use CODE mode
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE
)

# Even writing queries go to CODE mode
response = manager.process("Write documentation for my API")
# Uses CODE agent (not AUTHOR) due to override
```

**When to Use:**
- Building specialized applications (code-only IDE plugin)
- Testing specific agent behavior
- Performance optimization (skip classification)

### Mixing Mode Routing with Standard Workflow

```python
# Application with dynamic routing
class MyApp:
    def __init__(self):
        self.mode_manager = WorkflowManager(use_mode_routing=True)
        self.standard_manager = WorkflowManager(use_mode_routing=False)
    
    def process(self, query: str, use_modes: bool = True):
        if use_modes:
            return self.mode_manager.process(query)
        else:
            return self.standard_manager.process(query)
```

### Custom Tool Sets Per Agent

```python
from airunner.components.llm.agents import CodeAgent
from airunner.components.llm.tools import get_tools_by_category
from airunner.enums import ToolCategory

# Get all CODE tools + selected cross-mode tools
code_tools = get_tools_by_category(ToolCategory.CODE)
file_tools = get_tools_by_category(ToolCategory.FILE)
custom_tools = code_tools + file_tools

# Create agent with custom tool set
agent = CodeAgent(chat_model=llm, tools=custom_tools)
```

### Trajectory Validation

Monitor agent decision paths:

```python
from airunner.components.llm.evaluators.utils.trajectory_tracking import track_trajectory_sync
from airunner.components.llm.evaluators.utils.trajectory_evaluator import (
    trajectory_tool_usage,
    trajectory_efficiency_score
)

# Track execution
trajectory = track_trajectory_sync(
    graph=author_agent.compile(),
    inputs={"messages": [HumanMessage(content="Write a poem")]},
    expected_nodes=["classify_intent", "author_agent", "response"]
)

# Validate tool usage
tools_used = trajectory_tool_usage(
    trajectory,
    expected_tools=["write_document", "format_markdown"]
)
assert tools_used["used_expected"]

# Check efficiency
efficiency = trajectory_efficiency_score(trajectory, expected_length=3)
print(f"Efficiency: {efficiency['score']:.2f}")
```

---

## Migration Examples

### Migrating Existing Code

**Before (Standard Workflow):**
```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

# Old code - single general workflow
manager = WorkflowManager()
response = manager.process("Write code to parse JSON")
# Uses general agent with all 37 tools
```

**After (Mode-Based Routing):**
```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

# New code - specialized routing
manager = WorkflowManager(use_mode_routing=True)
response = manager.process("Write code to parse JSON")
# Routes to CODE agent with 6 specialized tools
```

**No Other Changes Required!** 
- Same API surface
- Same response format
- Backward compatible

### Gradual Migration Strategy

```python
import os

# Use environment variable to control mode routing
USE_MODE_ROUTING = os.getenv("AIRUNNER_MODE_ROUTING", "false").lower() == "true"

manager = WorkflowManager(use_mode_routing=USE_MODE_ROUTING)

# Roll out gradually:
# 1. Deploy with AIRUNNER_MODE_ROUTING=false (default)
# 2. Test in staging with AIRUNNER_MODE_ROUTING=true
# 3. Gradually enable for production users
# 4. Monitor performance and accuracy
```

### Legacy Integration Pattern

```python
class LegacyApp:
    """Existing app using standard workflow."""
    
    def __init__(self):
        # Keep using standard workflow
        self.manager = WorkflowManager(use_mode_routing=False)
    
    def process_query(self, query: str):
        return self.manager.process(query)


class ModernApp(LegacyApp):
    """New app with mode routing."""
    
    def __init__(self):
        # Override to use mode routing
        self.manager = WorkflowManager(use_mode_routing=True)
    
    # Inherits same process_query method - no changes needed!
```

---

## Troubleshooting

### Problem: Wrong Agent Selected

**Symptom:** Query routed to incorrect mode

**Diagnosis:**
```python
from airunner.components.llm.managers.mode_router import ModeRouter

router = ModeRouter(chat_model=llm)
intent = router.classify_intent("Your problematic query")
print(f"Classified as: {intent}")
```

**Solutions:**

1. **Use mode override:**
   ```python
   manager = WorkflowManager(
       use_mode_routing=True,
       mode_override=IntentMode.CODE  # Force correct mode
   )
   ```

2. **Improve query specificity:**
   ```python
   # Vague (might misroute)
   "Help me with Python"
   
   # Specific (routes correctly)
   "Debug this Python function: def foo()..."  # → CODE
   "Write Python documentation for..."        # → AUTHOR
   "Research Python best practices"           # → RESEARCH
   ```

3. **Use GENERAL mode for multi-domain tasks:**
   ```python
   manager = WorkflowManager(
       use_mode_routing=True,
       mode_override=IntentMode.GENERAL
   )
   ```

### Problem: Missing Tools

**Symptom:** Agent can't perform requested action

**Diagnosis:** Agent doesn't have required tool in its category

**Solutions:**

1. **Check tool availability:**
   ```python
   from airunner.components.llm.tools import get_tools_by_category
   from airunner.enums import ToolCategory
   
   code_tools = get_tools_by_category(ToolCategory.CODE)
   print([tool.name for tool in code_tools])
   ```

2. **Use GENERAL mode:**
   ```python
   # GENERAL has all cross-mode tools
   manager = WorkflowManager(
       use_mode_routing=True,
       mode_override=IntentMode.GENERAL
   )
   ```

3. **Add tool to category** (for developers):
   - Modify tool definition in `src/airunner/components/llm/tools/`
   - Add appropriate `ToolCategory` to tool's metadata
   - Register in `__init__.py`

### Problem: Performance Slower Than Expected

**Symptom:** Mode routing takes longer than standard workflow

**Cause:** Extra LLM call for intent classification

**Solutions:**

1. **Use mode override to skip classification:**
   ```python
   # Skip classification if you know the mode
   manager = WorkflowManager(
       use_mode_routing=True,
       mode_override=IntentMode.CODE
   )
   ```

2. **Cache classifications for similar queries** (advanced):
   ```python
   from functools import lru_cache
   
   @lru_cache(maxsize=100)
   def classify_cached(query_hash):
       return router.classify_intent(query)
   ```

3. **Batch process known task types:**
   ```python
   # Batch code tasks
   code_manager = WorkflowManager(
       use_mode_routing=True,
       mode_override=IntentMode.CODE
   )
   
   for code_query in code_queries:
       results.append(code_manager.process(code_query))
   ```

### Problem: Backward Compatibility Broken

**Symptom:** Existing tests fail after enabling mode routing

**Diagnosis:**
```python
# Check if use_mode_routing accidentally enabled
manager = WorkflowManager()  # Should default to False
print(f"Mode routing: {manager.use_mode_routing}")  # Should be False
```

**Solution:**
```python
# Explicitly disable for legacy code
manager = WorkflowManager(use_mode_routing=False)
```

---

## Best Practices

### 1. Start with Automatic Routing

```python
# Let the system classify intent
manager = WorkflowManager(use_mode_routing=True)
response = manager.process(user_query)
```

### 2. Use Override Only When Needed

```python
# Don't do this unnecessarily:
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE  # Only if you're SURE it's always code
)

# Better - let classification work:
manager = WorkflowManager(use_mode_routing=True)
```

### 3. Monitor Routing Decisions

```python
import logging

# Enable debug logging
logging.getLogger("airunner.components.llm.managers").setLevel(logging.DEBUG)

# Will log: "Classified intent: CODE", "Routing to code_agent", etc.
```

### 4. Test Both Modes During Development

```python
import pytest

@pytest.fixture(params=[True, False])
def workflow_manager(request):
    """Test with both mode routing enabled and disabled."""
    return WorkflowManager(use_mode_routing=request.param)

def test_my_feature(workflow_manager):
    # Test runs twice - once with mode routing, once without
    response = workflow_manager.process("Test query")
    assert response is not None
```

### 5. Use Trajectory Evaluation

```python
from airunner.components.llm.evaluators.utils.trajectory_tracking import track_trajectory_sync

# Verify agent followed expected path
trajectory = track_trajectory_sync(
    graph=compiled_graph,
    inputs={"messages": [...]},
    expected_nodes=["classify_intent", "code_agent"]
)

# Check efficiency
assert len(trajectory) <= 5  # No wasted steps
```

---

## Related Documentation

- [Mode-Based Architecture](Mode-Based-Architecture.md) - Complete architecture guide
- [Trajectory Evaluation Guide](Trajectory-Evaluation-Guide.md) - Monitor agent decisions
- [Architecture](Architecture.md) - Overall system architecture
- [Development](Development.md) - Development guidelines

## References

- **Implementation**: `src/airunner/components/llm/managers/workflow_manager.py`
- **Agents**: `src/airunner/components/llm/agents/`
- **Tools**: `src/airunner/components/llm/tools/`
- **Tests**: `src/airunner/components/llm/*/tests/`
