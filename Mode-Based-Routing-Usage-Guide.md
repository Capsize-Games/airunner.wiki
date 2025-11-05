# Mode-Based Routing - Usage Guide

## Overview

AI Runner now features **intelligent mode-based routing** that automatically directs your queries to specialized agents based on intent. This results in:

- ✅ **Faster responses** (4-6 focused tools vs 37 global tools)
- ✅ **Better accuracy** (specialized agents with domain context)
- ✅ **Clearer reasoning** (focused tool sets reduce confusion)
- ✅ **Trajectory tracking** (monitor agent decision paths)

## Quick Start

### Enable Mode Routing (Headless/API)

```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

# Enable mode-based routing
manager = WorkflowManager(
    use_mode_routing=True,  # Enable intelligent routing
)

workflow = manager.build_workflow()
result = workflow.invoke({
    "messages": [{"role": "user", "content": "Write a short story about robots"}]
})
# Automatically routed to Author Mode → uses writing tools
```

### Force Specific Mode

```python
# Force code mode (skip intent classification)
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override="code",  # Always use code mode
)
```

## Available Modes

### 1. Author Mode 🖋️

**When to Use**: Creative writing, editing, style improvement

**Example Queries**:
- "Write a short story about space exploration"
- "Improve this essay's readability"
- "Check this article for grammar errors"
- "Find better words for 'said' in my dialogue"

**Available Tools** (4):
- `improve_writing()` - Style and clarity suggestions
- `check_grammar()` - Grammar and spelling checks
- `find_synonyms()` - Thesaurus lookup
- `analyze_writing_style()` - Tone, readability analysis

**Example**:
```python
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "Write a poem about autumn"
    }]
})
# Mode: author
# Tools used: analyze_writing_style, improve_writing
# Output: Creative poem with refined language
```

### 2. Code Mode 💻

**When to Use**: Programming, debugging, code review

**Example Queries**:
- "Debug this Python function"
- "Format this code with Black"
- "What's the complexity of this algorithm?"
- "Create a Python file for a web scraper"

**Available Tools** (6):
- `execute_python()` - Safe code execution
- `format_code()` - Code formatting (Black)
- `lint_code()` - Code linting (Pylint)
- `create_code_file()` - Create code files
- `read_code_file()` - Read code files
- `analyze_code_complexity()` - Complexity metrics

**Example**:
```python
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "Debug this code:\ndef sum(a, b):\n  return a + c"
    }]
})
# Mode: code
# Tools used: lint_code, execute_python
# Output: Identifies undefined variable 'c', suggests fix
```

### 3. Research Mode 🔍

**When to Use**: Information gathering, source synthesis, citations

**Example Queries**:
- "Research the impacts of climate change"
- "Compare sources on AI ethics"
- "Cite these sources in APA format"
- "Extract key points from these articles"

**Available Tools** (5):
- `synthesize_sources()` - Combine multiple sources
- `cite_sources()` - Format citations (APA/MLA/Chicago)
- `organize_research()` - Structure findings by theme
- `extract_key_points()` - Extract main ideas
- `compare_sources()` - Compare perspectives

**Example**:
```python
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "Research quantum computing applications and cite sources"
    }]
})
# Mode: research
# Tools used: synthesize_sources, cite_sources
# Output: Structured research summary with citations
```

### 4. QA Mode ❓

**When to Use**: Fact-based questions, answer verification

**Example Queries**:
- "What causes rainbows?"
- "Who invented the telephone?"
- "When did World War II end?"
- "Is this answer accurate: [claim]?"

**Available Tools** (6):
- `verify_answer()` - Fact check against sources
- `score_answer_confidence()` - Confidence scoring
- `extract_answer_from_context()` - Reading comprehension
- `generate_clarifying_questions()` - Ask for more context
- `rank_answer_candidates()` - Rank possible answers
- `identify_answer_type()` - Question classification

**Example**:
```python
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "What causes the northern lights?"
    }]
})
# Mode: qa
# Tools used: identify_answer_type, verify_answer, score_answer_confidence
# Output: Verified factual answer with confidence score
```

### 5. General Mode ⚙️

**When to Use**: Ambiguous queries, multi-mode requests, fallback

**Activated When**:
- Intent confidence < 0.6 (configurable threshold)
- Query spans multiple modes ("Write code and explain the algorithm")
- User explicitly requests general mode
- Intent classification unclear

**Available Tools**: All cross-mode tools (SYSTEM, IMAGE, MATH, CONVERSATION, etc.)

**Example**:
```python
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "Help me with my project"  # Ambiguous
    }]
})
# Mode: general (confidence too low)
# Tools: All available
# Output: Asks clarifying questions
```

## Advanced Usage

### Monitor Intent Classification

```python
from airunner.components.eval.utils.tracking import track_trajectory

result, trajectory = track_trajectory(
    workflow,
    {"messages": [{"role": "user", "content": "Debug this code"}]},
)

print(f"Classified Mode: {trajectory['metadata']['mode']}")
# Output: code

print(f"Confidence: {trajectory['metadata']['confidence']}")
# Output: 0.92

print(f"Reasoning: {trajectory['metadata']['reasoning']}")
# Output: "User explicitly requested debugging, a code-related task"
```

### Adjust Confidence Threshold

Lower threshold = more aggressive routing (might misclassify)
Higher threshold = more conservative (uses general mode more)

```python
from airunner.components.llm.managers.mode_router import classify_intent

# Default: 0.6
intent = classify_intent(query, model, threshold=0.5)  # More aggressive

intent = classify_intent(query, model, threshold=0.8)  # More conservative
```

### Track Tools Used

```python
result, trajectory = track_trajectory(workflow, input_data)

print(f"Tools Called: {trajectory['tools']}")
# Output: ['lint_code', 'execute_python']

print(f"Node Path: {trajectory['nodes']}")
# Output: ['classify_intent', 'code_node', 'analyze_code', 'call_model', 'lint_code']
```

### Multi-Turn Conversations

Mode persists across turns if context unchanged:

```python
# Turn 1
result1 = workflow.invoke({
    "messages": [{"role": "user", "content": "Write a story about cats"}]
})
# Mode: author

# Turn 2 (continues in author mode)
result2 = workflow.invoke({
    "messages": [
        {"role": "user", "content": "Write a story about cats"},
        {"role": "assistant", "content": result1["messages"][-1]},
        {"role": "user", "content": "Make it more dramatic"}
    ]
})
# Mode: author (context indicates continuation)
```

### Switch Modes Mid-Conversation

```python
# Turn 1: Author mode
result1 = workflow.invoke({
    "messages": [{"role": "user", "content": "Write a poem"}]
})

# Turn 2: Explicitly switch to code mode
result2 = workflow.invoke({
    "messages": [
        *result1["messages"],
        {"role": "user", "content": "Now debug this Python code: ..."}
    ]
})
# Mode: code (detected mode switch)
```

## Configuration

### Via WorkflowManager

```python
manager = WorkflowManager(
    use_mode_routing=True,      # Enable/disable routing
    mode_override="code",        # Force specific mode (optional)
    chat_model=custom_model,     # Custom LLM model
)
```

### Via Settings (Future)

```python
# In GUI settings
settings = {
    "llm": {
        "use_mode_routing": True,
        "mode_confidence_threshold": 0.6,
        "default_mode": "general",
    }
}
```

## Troubleshooting

### Wrong Mode Selected

**Problem**: Query classified to incorrect mode

**Solutions**:
1. Use `mode_override` to force correct mode:
   ```python
   manager = WorkflowManager(use_mode_routing=True, mode_override="code")
   ```

2. Lower confidence threshold for more aggressive routing:
   ```python
   intent = classify_intent(query, model, threshold=0.5)
   ```

3. Rephrase query with mode keywords:
   ```
   ❌ "Fix this" → Ambiguous
   ✅ "Debug this Python code" → Clear code intent
   ```

### General Mode Too Often

**Problem**: Most queries routed to general fallback

**Causes**:
- Threshold too high (default 0.6)
- Ambiguous phrasing
- Multi-mode requests

**Solutions**:
1. Lower threshold:
   ```python
   intent = classify_intent(query, model, threshold=0.5)
   ```

2. Add mode-specific keywords:
   ```
   ❌ "Help with my work" → Ambiguous
   ✅ "Help me write this essay" → Author mode
   ```

3. Use mode override if you know the mode:
   ```python
   manager = WorkflowManager(use_mode_routing=True, mode_override="research")
   ```

### Tool Not Available

**Problem**: Agent can't find expected tool

**Check**:
1. Tool registered with correct category:
   ```python
   @tool(category=ToolCategory.CODE)  # Correct category
   ```

2. Tool imported in `tools/__init__.py`:
   ```python
   from .code_tools import execute_python
   ```

3. Debug available tools:
   ```python
   from airunner.components.llm.core.tool_registry import ToolRegistry
   
   registry = ToolRegistry()
   code_tools = registry.get_tools_by_category(ToolCategory.CODE)
   print([t.name for t in code_tools])
   ```

### Slow Responses

**Problem**: Mode routing adds latency

**Optimizations**:
1. Use faster model for intent classification:
   ```python
   from langchain_openai import ChatOpenAI
   
   fast_model = ChatOpenAI(model="gpt-3.5-turbo")  # For classification
   powerful_model = ChatOpenAI(model="gpt-4")      # For tasks
   ```

2. Skip classification with mode_override (if mode known):
   ```python
   manager = WorkflowManager(use_mode_routing=True, mode_override="code")
   # Skips intent classification call
   ```

3. Cache common patterns (future enhancement)

## Performance Comparison

### Before (Global Tools)
- 37 tools available every query
- Tool selection slow (large search space)
- Model confused by irrelevant tools
- Average response time: ~3-5 seconds

### After (Mode-Based)
- 4-6 tools per mode
- Tool selection fast (focused search)
- Model focused on relevant tools
- Average response time: ~2-3 seconds
- Intent classification overhead: ~200-500ms

**Net Improvement**: 20-40% faster responses + better accuracy

## Migration Guide

### From Standard Workflow

**Before**:
```python
manager = WorkflowManager()
workflow = manager.build_workflow()
```

**After**:
```python
manager = WorkflowManager(use_mode_routing=True)
workflow = manager.build_workflow()
```

**That's it!** Backward compatible - no breaking changes.

### Gradual Rollout

```python
# Toggle per session based on feature flag
use_routing = settings.get("enable_mode_routing", False)

manager = WorkflowManager(use_mode_routing=use_routing)
```

### Testing Migration

```python
# Test with diverse queries
test_queries = [
    "Write a poem",           # Should route to author
    "Debug this code",        # Should route to code
    "Research AI ethics",     # Should route to research
    "What is photosynthesis?", # Should route to qa
]

for query in test_queries:
    result, trajectory = track_trajectory(
        workflow,
        {"messages": [{"role": "user", "content": query}]}
    )
    print(f"{query} → {trajectory['metadata']['mode']}")
```

## Examples

### Writing Assistant

```python
# Enable author mode
manager = WorkflowManager(use_mode_routing=True)
workflow = manager.build_workflow()

# Write creative content
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "Write a suspenseful opening paragraph for a mystery novel"
    }]
})

# Agent uses:
# - analyze_writing_style() to determine tone
# - improve_writing() for clarity
# - find_synonyms() for variety
```

### Code Debugger

```python
# Enable code mode
manager = WorkflowManager(use_mode_routing=True)
workflow = manager.build_workflow()

# Debug code
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": """
        Debug this Python function:
        def factorial(n):
            if n = 0:
                return 1
            return n * factorial(n - 1)
        """
    }]
})

# Agent uses:
# - lint_code() to find syntax error (= vs ==)
# - execute_python() to test fix
# - analyze_code_complexity() for optimization suggestions
```

### Research Assistant

```python
# Enable research mode
manager = WorkflowManager(use_mode_routing=True)
workflow = manager.build_workflow()

# Gather research
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "Research renewable energy trends and cite sources in APA format"
    }]
})

# Agent uses:
# - synthesize_sources() to combine findings
# - organize_research() to structure by topic
# - cite_sources() for APA citations
```

### Question Answering

```python
# Enable QA mode
manager = WorkflowManager(use_mode_routing=True)
workflow = manager.build_workflow()

# Answer factual question
result = workflow.invoke({
    "messages": [{
        "role": "user",
        "content": "What causes ocean tides?"
    }]
})

# Agent uses:
# - identify_answer_type() → "explanation"
# - verify_answer() against sources
# - score_answer_confidence() → 0.95
```

## Best Practices

### 1. Use Mode Override for Known Contexts

If you know the mode in advance, skip classification:

```python
# Building a code-only chat interface
manager = WorkflowManager(use_mode_routing=True, mode_override="code")
```

### 2. Monitor Trajectories in Production

Track mode classification accuracy:

```python
from airunner.components.eval.utils.tracking import track_trajectory

result, trajectory = track_trajectory(workflow, input_data)

# Log to monitoring system
logger.info(f"Mode: {trajectory['metadata']['mode']}")
logger.info(f"Confidence: {trajectory['metadata']['confidence']}")
logger.info(f"Tools: {trajectory['tools']}")
```

### 3. Provide Clear Context in Queries

Better queries = better routing:

```
❌ "Help me" → General mode (ambiguous)
✅ "Help me debug this code" → Code mode
✅ "Help me write this essay" → Author mode
```

### 4. Use Multi-Turn for Complex Tasks

Build context across turns:

```python
# Turn 1: Research
result1 = workflow.invoke({"messages": [...]})

# Turn 2: Write (uses research context)
result2 = workflow.invoke({"messages": [..., "Now write an article from this research"]})
```

### 5. Test Edge Cases

Test ambiguous and multi-mode queries:

```python
test_cases = [
    "Create a Python program and explain how it works",  # Multi-mode
    "Help me",  # Ambiguous
    "",  # Empty
]
```

## Further Reading

- [Mode-Based Agent Architecture (Planning Doc)](./Mode-Based-Agent-Architecture.md)
- [Trajectory Evaluation Guide](./Trajectory-Evaluation-Guide.md)
- [Evaluation Testing Strategy](./Evaluation-Testing-Strategy.md)
- [Architecture Overview](./Architecture.md)

---

**Last Updated**: 2025-11-01  
**Version**: 1.0.0  
**Status**: Production Ready
