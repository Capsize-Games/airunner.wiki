# Trajectory Evaluation Guide

## Overview

Trajectory evaluation measures **how** an AI agent arrives at an answer, not just whether the final answer is correct. This is critical for complex LangGraph agents that use multiple tools and decision points.

**Why Trajectory Evaluation?**
- **Partial Credit**: Agent gets credit for correct intermediate steps even if final answer is wrong
- **Efficiency Detection**: Identify redundant or unnecessary tool calls
- **Path Validation**: Ensure agent follows expected reasoning patterns
- **Mode Verification**: Once mode-based architecture is implemented, verify correct mode selection

## Quick Start

### Basic Usage

```python
from airunner.components.eval.utils.tracking import track_trajectory_sync

# Instead of this:
response = client.generate(prompt="What is Python?", max_tokens=500)

# Use this:
result = track_trajectory_sync(
    client,
    prompt="What is Python?",
    max_tokens=500,
    tool_categories=["SEARCH"]
)

# Result contains:
# {
#     "response": "Python is a programming language...",
#     "trajectory": ["__start__", "agent", "tools", "agent", "__end__"],
#     "tool_calls": [
#         {"name": "rag_search", "args": {"query": "Python programming"}, ...},
#     ],
#     "nodes": ["__start__", "agent", "tools", "agent", "__end__"],
#     "tools": ["rag_search"]
# }
```

### In Tests

```python
def test_my_feature(self, airunner_client_function_scope):
    """Test that agent correctly uses search tools."""
    prompt = "Search for information about machine learning"
    
    result = track_trajectory_sync(
        airunner_client_function_scope,
        prompt=prompt,
        max_tokens=500,
        tool_categories=["SEARCH"]
    )
    
    response = result["response"]
    tools = result["tools"]
    trajectory = result["trajectory"]
    
    # Validate tools were used
    assert any("search" in tool.lower() for tool in tools), \
        f"Expected search tools, got: {tools}"
    
    # Validate trajectory
    assert "tools" in trajectory, \
        "Expected agent to call tools node"
    
    # Validate response
    response_text = (
        response.lower() 
        if isinstance(response, str) 
        else response.get("text", "").lower()
    )
    assert "machine learning" in response_text
```

## Result Dictionary Structure

### `response` (str | dict)
The final agent response. May be a string or a dictionary with `"text"` key depending on the agent configuration.

**Safe extraction pattern:**
```python
response_text = (
    response.lower()
    if isinstance(response, str)
    else response.get("text", "").lower()
)
```

### `trajectory` (List[str])
Ordered list of all nodes the agent visited during execution.

**Common nodes:**
- `__start__` - Entry point
- `agent` - LLM reasoning node
- `tools` - Tool execution node
- `__end__` - Exit point

**Example trajectories:**
```python
# Simple query (no tools):
["__start__", "agent", "__end__"]

# Single tool use:
["__start__", "agent", "tools", "agent", "__end__"]

# Multi-step workflow:
["__start__", "agent", "tools", "agent", "tools", "agent", "__end__"]
```

### `tool_calls` (List[dict])
Detailed information about each tool invocation.

**Structure:**
```python
{
    "name": "rag_search",
    "args": {"query": "Python tutorials"},
    "output": "Found 3 documents about Python...",
    "type": "tool",
    "id": "call_abc123"
}
```

### `nodes` (List[str])
Deduplicated list of unique nodes visited (same as `trajectory` but without repeats in order of first visit).

### `tools` (List[str])
List of tool names that were called, extracted from `tool_calls`.

**Example:**
```python
tools = ["rag_search", "web_scrape", "knowledge_recall"]
```

## Evaluation Functions

All evaluators return scores between **0.0** (complete mismatch) and **1.0** (perfect match).

### 1. `trajectory_subsequence(expected, actual)`

Checks if `expected` appears as a **subsequence** in `actual` (allows extra steps).

**Use when:** You want to ensure certain steps happen in order, but don't care about extra steps.

```python
from airunner.components.eval.utils.trajectory_evaluator import trajectory_subsequence

expected = ["agent", "tools", "agent"]
actual = ["__start__", "agent", "tools", "agent", "tools", "agent", "__end__"]

score = trajectory_subsequence(expected, actual)
# Returns: 1.0 (expected is a subsequence of actual)
```

**Scoring:**
- `1.0` = Perfect subsequence match
- `0.0` = Not a subsequence

### 2. `trajectory_exact_match(expected, actual)`

Checks if trajectories match **exactly** (no extra or missing steps).

**Use when:** You need the agent to follow a precise path.

```python
from airunner.components.eval.utils.trajectory_evaluator import trajectory_exact_match

expected = ["__start__", "agent", "tools", "agent", "__end__"]
actual = ["__start__", "agent", "tools", "agent", "__end__"]

score = trajectory_exact_match(expected, actual)
# Returns: 1.0 (exact match)

actual_extra = ["__start__", "agent", "tools", "agent", "tools", "__end__"]
score = trajectory_exact_match(expected, actual_extra)
# Returns: 0.0 (has extra "tools" step)
```

**Scoring:**
- `1.0` = Exact match
- `0.0` = Any difference

### 3. `trajectory_contains(expected_nodes, actual_trajectory)`

Checks if all `expected_nodes` appear **anywhere** in `actual_trajectory` (order doesn't matter).

**Use when:** You want to ensure certain nodes were visited, regardless of order.

```python
from airunner.components.eval.utils.trajectory_evaluator import trajectory_contains

expected_nodes = ["tools", "agent"]
actual = ["__start__", "agent", "tools", "agent", "__end__"]

score = trajectory_contains(expected_nodes, actual)
# Returns: 1.0 (both "tools" and "agent" present)
```

**Scoring:**
- `1.0` = All expected nodes present
- `0.0` to `0.99` = Partial match (returns ratio of found nodes)

### 4. `trajectory_tool_usage(expected_tools, actual_tools)`

Checks if all `expected_tools` were used (order doesn't matter, allows extra tools).

**Use when:** You want to ensure specific tools were called, but don't care about extras.

```python
from airunner.components.eval.utils.trajectory_evaluator import trajectory_tool_usage

expected_tools = ["rag_search"]
actual_tools = ["rag_search", "web_scrape", "knowledge_recall"]

score = trajectory_tool_usage(expected_tools, actual_tools)
# Returns: 1.0 (rag_search was used)
```

**Scoring:**
- `1.0` = All expected tools present
- `0.0` to `0.99` = Partial match (returns ratio of found tools)

### 5. `trajectory_efficiency_score(trajectory, optimal_length)`

Measures how close the trajectory length is to an optimal length.

**Use when:** You want to penalize unnecessarily long paths.

```python
from airunner.components.eval.utils.trajectory_evaluator import trajectory_efficiency_score

trajectory = ["__start__", "agent", "tools", "agent", "__end__"]
optimal_length = 5

score = trajectory_efficiency_score(trajectory, optimal_length)
# Returns: 1.0 (exactly optimal length)

long_trajectory = ["__start__", "agent", "tools", "agent", "tools", "agent", "tools", "__end__"]
score = trajectory_efficiency_score(long_trajectory, optimal_length)
# Returns: 0.625 (5/8 = 0.625, penalized for being too long)
```

**Scoring:**
- `1.0` = Exactly optimal length
- `< 1.0` = Proportional to deviation from optimal

## Common Patterns

### Pattern 1: Validate Tool Categories

```python
def test_search_tool_trigger(self, airunner_client_function_scope):
    """Ensure SEARCH tools are used for search queries."""
    result = track_trajectory_sync(
        airunner_client_function_scope,
        prompt="Search for Python tutorials",
        max_tokens=500,
        tool_categories=["SEARCH"]
    )
    
    tools = result["tools"]
    assert any("search" in tool.lower() or "web" in tool.lower() for tool in tools), \
        f"Expected search/web tools, got: {tools}"
```

### Pattern 2: Multi-Step Workflow Validation

```python
def test_record_and_recall_workflow(self, airunner_client_function_scope):
    """Test that agent can record knowledge and then recall it."""
    # Step 1: Record
    result1 = track_trajectory_sync(
        airunner_client_function_scope,
        prompt="Remember that Python was created in 1991",
        max_tokens=400,
        tool_categories=["KNOWLEDGE"]
    )
    
    tools1 = result1["tools"]
    assert any("record" in tool.lower() or "knowledge" in tool.lower() for tool in tools1)
    
    # Step 2: Recall
    result2 = track_trajectory_sync(
        airunner_client_function_scope,
        prompt="When was Python created?",
        max_tokens=400,
        tool_categories=["KNOWLEDGE"]
    )
    
    tools2 = result2["tools"]
    assert any("recall" in tool.lower() or "knowledge" in tool.lower() for tool in tools2)
```

### Pattern 3: Loop-Based Variation Testing

```python
def test_prompt_variations(self, airunner_client_function_scope):
    """Test that different phrasings trigger the same tools."""
    test_prompts = [
        "search for machine learning",
        "find information about machine learning",
        "look up machine learning online",
    ]
    
    for prompt in test_prompts:
        result = track_trajectory_sync(
            airunner_client_function_scope,
            prompt=prompt,
            max_tokens=300,
            tool_categories=["SEARCH"]
        )
        
        tools = result["tools"]
        assert any("search" in tool.lower() for tool in tools), \
            f"Failed to trigger search for: {prompt}, got tools: {tools}"
```

### Pattern 4: Error Handling Validation

```python
def test_error_recovery(self, airunner_client_function_scope):
    """Test that agent handles tool errors gracefully."""
    result = track_trajectory_sync(
        airunner_client_function_scope,
        prompt="Search for xyznonexistentquery12345",
        max_tokens=300,
        tool_categories=["SEARCH"]
    )
    
    tools = result["tools"]
    response = result["response"]
    
    # Should still attempt search
    assert any("search" in tool.lower() for tool in tools)
    
    # Should acknowledge no results
    response_text = response.lower() if isinstance(response, str) else response.get("text", "").lower()
    assert "no" in response_text or "not found" in response_text
```

## Expected Trajectory Formats

### Simple Query (No Tools)
```python
["__start__", "agent", "__end__"]
```
Agent answers directly without calling tools.

### Single Tool Use
```python
["__start__", "agent", "tools", "agent", "__end__"]
```
Agent reasons → calls tools → processes results → responds.

### Multi-Tool Workflow
```python
["__start__", "agent", "tools", "agent", "tools", "agent", "__end__"]
```
Agent may call tools multiple times for complex queries.

### Error Recovery
```python
["__start__", "agent", "tools", "agent", "__end__"]
```
Even with errors, trajectory structure stays the same. Errors appear in tool outputs.

## Integration with Mode-Based Architecture

Once mode-based routing is implemented (Phase 3-6), trajectories will include mode nodes:

```python
# Future trajectory with modes:
[
    "__start__",
    "intent_classifier",  # Routes to appropriate mode
    "research_mode",      # Specialized subgraph
    "agent",
    "tools",
    "agent",
    "compile_followup",   # Combines results
    "__end__"
]
```

You'll be able to validate:
- Correct mode selection
- Mode-specific tool usage
- Mode switching behavior

## Troubleshooting

### Empty Tools List

**Problem:** `tools = []` even though agent should have called tools.

**Causes:**
1. Agent didn't recognize the prompt as requiring tools
2. Tool categories mismatch (`tool_categories=["SEARCH"]` but agent used `KNOWLEDGE` tools)
3. Agent directly answered without tools

**Solutions:**
1. Make prompt more explicit: "Search for..." instead of "Tell me about..."
2. Check correct tool categories are registered
3. Examine `trajectory` to see if "tools" node was visited

### Trajectory Doesn't Include "tools" Node

**Problem:** `trajectory = ["__start__", "agent", "__end__"]` when you expected tool use.

**Causes:**
1. Agent answered from memory/training data
2. Prompt wasn't clear enough
3. Tool categories don't match what agent needs

**Solutions:**
1. Use more specific prompts
2. Check tool availability with `airunner_client.list_tools()`
3. Verify graph structure includes tools node

### TypeError: 'str' object has no attribute 'get'

**Problem:** Treating `response` as dict when it's a string.

**Solution:** Always use safe extraction pattern:
```python
response_text = (
    response.lower()
    if isinstance(response, str)
    else response.get("text", "").lower()
)
```

### Assertion Fails: "Expected X in trajectory"

**Problem:** Expected trajectory pattern doesn't match actual.

**Solutions:**
1. Print actual trajectory to see what happened: `print(f"Trajectory: {trajectory}")`
2. Use `trajectory_subsequence()` instead of exact match
3. Check if your expected trajectory is realistic

## Best Practices

### 1. Use Flexible Matchers

Prefer `trajectory_subsequence()` over `trajectory_exact_match()` for most tests.

```python
# ✅ Good: Allows extra steps
from airunner.components.eval.utils.trajectory_evaluator import trajectory_subsequence

expected = ["agent", "tools", "agent"]
score = trajectory_subsequence(expected, result["trajectory"])
assert score >= 0.66  # Partial credit

# ❌ Too strict: Fails if agent does extra work
expected = ["__start__", "agent", "tools", "agent", "__end__"]
assert result["trajectory"] == expected
```

### 2. Test Tool Presence, Not Exact Names

Tool names may change, but categories stay stable.

```python
# ✅ Good: Flexible matching
assert any("search" in tool.lower() or "web" in tool.lower() for tool in tools)

# ❌ Brittle: Breaks if tool renamed
assert "rag_search" in tools
```

### 3. Provide Helpful Error Messages

```python
# ✅ Good: Shows what went wrong
assert any("search" in tool.lower() for tool in tools), \
    f"Expected search tools for prompt '{prompt}', got: {tools}"

# ❌ Unclear: No context
assert any("search" in tool.lower() for tool in tools)
```

### 4. Test Both Success and Failure Paths

```python
# Test successful tool use
def test_search_success(self, client):
    result = track_trajectory_sync(client, prompt="Search for Python")
    assert any("search" in tool.lower() for tool in result["tools"])

# Test error handling
def test_search_no_results(self, client):
    result = track_trajectory_sync(client, prompt="Search for xyznonexistent")
    assert any("search" in tool.lower() for tool in result["tools"])
    assert "no" in result["response"].lower() or "not found" in result["response"].lower()
```

### 5. Document Expected Trajectories

Add docstrings explaining what trajectory is expected:

```python
def test_multi_step_workflow(self, client):
    """
    Test complex workflow requiring multiple tool calls.
    
    Expected trajectory:
    1. Agent receives query
    2. Calls search tool to find information
    3. Calls knowledge_recall to check existing knowledge
    4. Synthesizes both sources in response
    
    Trajectory: ["__start__", "agent", "tools", "agent", "tools", "agent", "__end__"]
    Tools: ["search_web", "knowledge_recall"]
    """
    # Test implementation...
```

## See Also

- [Evaluation Testing Strategy](./Evaluation-Testing-Strategy.md) - Overall testing approach
- [Mode-Based Architecture TODO](../docs/MODE_BASED_ARCHITECTURE_TODO.md) - Implementation roadmap
- [LangSmith Complex Agent Evaluation](https://docs.smith.langchain.com/evaluation/how_to_guides/evaluation/evaluate_llm_application#complex-agent-trajectory-evaluation) - Original inspiration

---

**Last Updated:** 2025-11-01  
**Status:** Phase 1 Week 3 - Initial documentation  
**Next:** Add mode-specific trajectory examples once mode-based architecture is implemented
