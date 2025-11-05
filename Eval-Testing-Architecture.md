# Evaluation Testing Architecture

## Overview

AI Runner's evaluation (eval) tests are designed to **test LLM intelligence and behavior**, not just infrastructure. These tests use **real LLM responses** to verify quality, tool usage, and coherence.

## Philosophy

### What We Test

✅ **LLM Intelligence:**
- Does the model understand when to use tools?
- Does it select the correct tool for the task?
- Does it pass appropriate arguments?
- Does it generate coherent, accurate responses?
- Does it avoid hallucination and over-calling tools?

✅ **Real-World Behavior:**
- Multi-turn conversation coherence
- Response quality and accuracy
- Tool usage patterns
- Instruction following

### What We Mock

✅ **External Side Effects:**
- Database operations (AgentConfig, session_scope)
- HTTP requests (web scraping, API calls)
- File system operations
- External service calls

❌ **What We DON'T Mock:**
- **LLM responses** - This defeats the purpose of eval tests!
- Model reasoning and decision-making
- Tool selection logic

## Test Architecture

### Two Test Types

```
tests/
├── Unit Tests (component tests/)
│   Purpose: Test individual components in isolation
│   Speed: Fast (milliseconds to seconds)
│   Mocking: Mock everything including LLM
│   Example: "Does create_agent() correctly save to database?"
│
└── Eval Tests (eval/tests/)
    Purpose: Test LLM quality and intelligent behavior
    Speed: Slower (seconds to minutes per test)
    Mocking: Mock only external side effects, NOT LLM
    Example: "Does LLM understand when to call create_agent?"
```

### Unit Tests

**Location:** `src/airunner/components/*/tests/`

**Purpose:** Fast tests that verify individual components work correctly

**Characteristics:**
- Mock the LLM completely
- Test tool execution, not tool selection
- Fast execution (< 1 second per test)
- Run on every commit

**Example:**
```python
def test_create_agent_tool(mock_session):
    """Test that create_agent tool saves to database."""
    result = create_agent(
        name="Helper",
        description="Coding assistant"
    )
    assert result.id is not None
    assert mock_session.add.called
```

### Eval Tests

**Location:** `src/airunner/components/eval/tests/`

**Purpose:** Test LLM intelligence, quality, and real-world behavior

**Characteristics:**
- Use **real LLM responses**
- Mock external side effects only
- Slower execution (10-60 seconds per test)
- Run before releases or on-demand

**Example:**
```python
@patch("airunner.components.llm.tools.agent_tools.session_scope")
def test_create_agent_basic(mock_session, airunner_client):
    """Test that LLM understands when to create an agent."""
    prompt = "Create a new agent named Helper to assist with coding"
    
    # Real LLM call - tests understanding and tool selection
    result = track_trajectory_sync(
        airunner_client,
        prompt=prompt,
        tool_categories=["AGENT"],
    )
    
    # Verify LLM selected correct tool
    assert "create_agent" in result["tools"]
    assert "Helper" in str(result["tool_calls"])
```

## Running Eval Tests

### Basic Usage

```bash
# Run all eval tests with default model
python src/airunner/bin/run_tests.py --eval

# Run with specific model
python src/airunner/bin/run_tests.py --eval --model qwen2.5-coder:32b

# Run with verbose output
python src/airunner/bin/run_tests.py --eval -v

# Skip slow integration tests
python src/airunner/bin/run_tests.py --eval --skip-slow
```

### Model Selection

Set the model to use for testing:

```bash
# Via command line
python src/airunner/bin/run_tests.py --eval --model gpt-4

# Via environment variable
export AIRUNNER_EVAL_MODEL=qwen2.5-coder:32b
python src/airunner/bin/run_tests.py --eval
```

## Test Categories

### Tool Usage Tests

**Purpose:** Verify LLM correctly selects and uses tools

**Files:**
- `test_agent_tool_eval.py` - Agent management tools
- `test_calendar_tool_eval.py` - Calendar and scheduling tools
- `test_web_tool_eval.py` - Web scraping and search tools
- `test_rag_tool_eval.py` - RAG and knowledge tools
- `test_user_data_tool_eval.py` - User data access tools
- `test_knowledge_tool_eval.py` - Knowledge extraction tools

**What We Test:**
- ✅ Does LLM recognize when tool is needed?
- ✅ Does it select the correct tool?
- ✅ Does it pass appropriate arguments?
- ✅ Does it avoid calling tools unnecessarily?

**Example:**
```python
def test_search_trigger_basic(mock_search_tool, airunner_client):
    """Test LLM triggers search for information requests."""
    prompt = "Search for Python tutorials"
    
    result = track_trajectory_sync(
        airunner_client,
        prompt=prompt,
        tool_categories=["SEARCH"],
    )
    
    # Verify correct tool was selected
    assert any("search" in tool.lower() for tool in result["tools"])
    
    # Verify tool was called with correct query
    assert mock_search_tool.aggregated_search_sync.called
    call_args = mock_search_tool.aggregated_search_sync.call_args
    assert "python" in call_args[0][0].lower()
```

### Mode-Based Tests

**Purpose:** Test mode-specific behavior and routing

**Files:**
- `test_code_mode_eval.py` - Code generation mode
- `test_qa_mode_eval.py` - Q&A mode
- `test_research_mode_eval.py` - Research mode
- `test_author_mode_eval.py` - Content authoring mode
- `test_mode_switching_eval.py` - Mode transitions

**What We Test:**
- ✅ Does mode selection work correctly?
- ✅ Are mode-specific tools available?
- ✅ Does behavior match mode expectations?
- ✅ Do mode transitions preserve context?

### Response Quality Tests

**Purpose:** Evaluate response accuracy and coherence

**Metrics:**
- Factual accuracy
- Instruction following
- Coherence and relevance
- Hallucination detection

**Example Structure:**
```python
def test_response_quality_qa():
    """Test Q&A responses are accurate and concise."""
    test_cases = [
        {
            "prompt": "What is 2+2?",
            "expected_content": "4",
            "max_tokens": 50,
        },
        {
            "prompt": "What is the capital of France?",
            "expected_content": "Paris",
            "max_tokens": 50,
        },
    ]
    
    for case in test_cases:
        result = airunner_client.generate(case["prompt"])
        response = result["text"]
        
        # Verify expected content present
        assert case["expected_content"] in response
        
        # Verify no hallucination (stays on topic)
        assert is_relevant(response, case["prompt"])
```

## Quality Metrics

### Tool Usage Metrics

```python
def evaluate_tool_usage(result: dict) -> dict:
    """
    Evaluate quality of tool usage in LLM response.
    
    Returns:
        {
            "tool_called": bool,
            "correct_tool": bool,
            "correct_args": bool,
            "overcalling": bool,
            "score": float (0-1),
        }
    """
```

**Metrics:**
- **Precision:** Were only necessary tools called?
- **Recall:** Were all needed tools called?
- **Accuracy:** Were correct tools selected?
- **Efficiency:** Were tools called optimal number of times?

### Response Quality Metrics

```python
def evaluate_response_quality(response: str, prompt: str) -> dict:
    """
    Evaluate quality of LLM response.
    
    Returns:
        {
            "relevance": float (0-1),
            "coherence": float (0-1),
            "completeness": float (0-1),
            "conciseness": float (0-1),
            "score": float (0-1),
        }
    """
```

**Metrics:**
- **Relevance:** Does response address the prompt?
- **Coherence:** Is response logically structured?
- **Completeness:** Does it fully answer the question?
- **Conciseness:** Is it appropriately brief?
- **Accuracy:** Is information factually correct?

## Test Fixtures

### Server Fixture

```python
@pytest.fixture(scope="session")
def airunner_server():
    """Start headless server for entire test session."""
    # Starts server once, reused by all tests
```

### Client Fixture

```python
@pytest.fixture(scope="function")
def airunner_client_function_scope(airunner_server):
    """Provide fresh client for each test."""
    # New client per test, shares server
```

### Mock Fixtures

```python
# Mock database operations
@patch("airunner.components.llm.tools.agent_tools.session_scope")

# Mock web requests
@patch("airunner.components.llm.tools.web_tools.AggregatedSearchTool")

# Mock file operations
@patch("airunner.components.llm.tools.file_tools.FileManager")
```

## Best Practices

### Writing Eval Tests

1. **Test Real Behavior:** Don't mock the LLM
2. **Mock Side Effects:** Mock external APIs, databases, files
3. **Use Realistic Prompts:** Test how users actually interact
4. **Verify Multiple Aspects:** Check tools, response, trajectory
5. **Add Quality Metrics:** Measure response quality objectively

### Test Structure

```python
@pytest.mark.eval
@pytest.mark.timeout(60)
class TestFeatureEval:
    """Eval tests for feature X."""
    
    @patch("external.service.api_call")  # Mock side effects
    def test_feature_basic(self, mock_api, airunner_client):
        """Test basic feature behavior."""
        # Configure mock side effects
        mock_api.return_value = {"data": "test"}
        
        # Real LLM call
        result = track_trajectory_sync(
            airunner_client,
            prompt="realistic user prompt",
            tool_categories=["RELEVANT"],
        )
        
        # Verify tool usage
        assert "expected_tool" in result["tools"]
        
        # Verify response quality
        assert is_coherent(result["response"])
        
        # Verify mock was called correctly
        assert mock_api.called
```

### Common Patterns

**Testing Tool Selection:**
```python
# Verify correct tool was selected
assert "create_agent" in result["tools"]
assert len(result["tool_calls"]) == 1  # Not over-calling
```

**Testing Tool Arguments:**
```python
# Verify tool was called with correct args
tool_call = next(
    c for c in result["tool_calls"] 
    if c["tool"] == "create_agent"
)
assert "Helper" in str(tool_call["args"])
```

**Testing Response Quality:**
```python
# Verify response is coherent and relevant
response = result["response"].lower()
assert "created" in response or "agent" in response
assert len(response) > 10  # Not empty or truncated
```

## Troubleshooting

### Tests Are Slow

**Expected:** Eval tests use real LLMs, which take time
**Solutions:**
- Use `--skip-slow` flag for quick feedback
- Run subset of tests during development
- Use faster model for local testing
- Run full suite in CI/CD only

### Tests Are Flaky

**Causes:**
- LLM responses vary between runs
- Tool selection may change with different phrasings

**Solutions:**
- Test multiple prompt variations
- Use flexible assertions (contains vs equals)
- Focus on tool usage patterns, not exact wording
- Add retry logic for flaky tests

### Model Not Responding

**Causes:**
- Server not started
- Model not loaded
- Wrong model configuration

**Solutions:**
```bash
# Check server health
curl http://127.0.0.1:8188/health

# Check server logs
tail -f /tmp/airunner_test_server.log

# Verify model is configured
echo $AIRUNNER_EVAL_MODEL
```

## Future Enhancements

### Planned Features

1. **Batch Testing:** Process multiple test prompts in parallel
2. **Quality Scoring:** Automated response quality metrics
3. **Regression Detection:** Track quality over time
4. **Model Comparison:** Test same prompts across models
5. **Benchmark Integration:** Standard evaluation datasets

### Quality Metrics Framework

**Goal:** Automated evaluation of:
- Factual accuracy (against ground truth)
- Hallucination detection
- Tool usage efficiency
- Conversation coherence
- Instruction following

**Implementation:** See `src/airunner/components/eval/utils/quality_metrics.py` (planned)

## Summary

**Eval tests test LLM intelligence, not just infrastructure:**
- ✅ Use real LLM responses
- ✅ Mock only external side effects
- ✅ Measure quality, not just functionality
- ✅ Test realistic user interactions

**For fast tests, use unit tests:**
- Mock the LLM completely
- Test individual components
- Run on every commit

**For quality assurance, use eval tests:**
- Test with real LLM
- Verify intelligent behavior
- Run before releases
