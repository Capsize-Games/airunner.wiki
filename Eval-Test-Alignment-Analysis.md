# Eval Test Alignment with LangSmith Best Practices

## Executive Summary

✅ **Good News**: Our current eval tests follow the LangSmith pattern correctly for basic tool evaluation.

⚠️ **Enhancement Needed**: We need to add trajectory evaluation to test the PATHS agents take, not just final responses.

## Current Eval Tests - Compliance Check

### ✅ What We're Doing Right

1. **Using Headless Server** ✓
   ```python
   def test_store_user_data_basic(self, ..., airunner_client_function_scope):
       response = airunner_client_function_scope.generate(...)
   ```
   - ✅ Matches LangSmith pattern: `await graph.ainvoke(...)`
   - ✅ Real agent execution, not mocked

2. **Mocking External Dependencies** ✓
   ```python
   @patch("airunner.components.llm.tools.user_data_tools.User")
   @patch("airunner.components.llm.tools.user_data_tools.session_scope")
   ```
   - ✅ Matches LangSmith pattern: Mock DB/HTTP to avoid side effects
   - ✅ Keeps tests fast and deterministic

3. **Testing Response Quality** ✓
   ```python
   response_text = response.get("text", "").lower()
   assert "stored" in response_text or "saved" in response_text
   ```
   - ✅ Matches LangSmith pattern: Check response contains expected info
   - ✅ Not just "got a response" but "got USEFUL response"

4. **Testing Tool Triggering** ✓
   ```python
   assert mock_user.get_or_create.called
   ```
   - ✅ Matches LangSmith pattern: Verify tool was actually used
   - ✅ Ensures LLM understood when to call tools

5. **Testing Error Handling** ✓
   ```python
   def test_get_nonexistent_data(...):
       # No attributes set - all None
       mock_user_instance.nonexistent_field = None
       
       assert "don't have" in response_text or "not found" in response_text
   ```
   - ✅ Matches LangSmith pattern: Test graceful error handling
   - ✅ Verifies agent doesn't crash on missing data

6. **Testing Multiple Phrasings** ✓
   ```python
   test_prompts = [
       "save my email as user@example.com",
       "my phone number is 555-1234, remember that",
       "I want you to remember that I live in New York",
   ]
   ```
   - ✅ Matches LangSmith pattern: Test robustness across variations
   - ✅ Ensures agent handles different user expressions

### ⚠️ What We're Missing (From LangSmith Guide)

#### 1. Trajectory Evaluation ❌

**What LangSmith Does:**
```python
async def run_graph(inputs: dict) -> dict:
    trajectory = []
    async for namespace, chunk in graph.astream(..., stream_mode="debug"):
        if chunk['type'] == 'task':
            trajectory.append(chunk['payload']['name'])
        if chunk['type'] == 'tool_call':
            trajectory.append(chunk['payload']['tool_name'])
    return {"response": ..., "trajectory": trajectory}

def trajectory_subsequence(outputs: dict, reference_outputs: dict) -> float:
    expected = reference_outputs['trajectory']
    actual = outputs['trajectory']
    # Check if expected steps appear in order
    return match_percentage
```

**What We Do:**
```python
def test_store_user_data_basic(...):
    response = airunner_client_function_scope.generate(...)
    # ❌ No trajectory tracking
    # ❌ No path validation
```

**Why It Matters:**
- Can't tell if agent took efficient path
- Can't debug why agent made wrong choices
- Can't give partial credit for correct steps

**Example Issue We'd Miss:**
```
Expected: model → store_user_data → model
Actual:   model → get_user_data → store_user_data → get_user_data → model
```
Current tests would PASS (final response correct), but agent wasted 2 tool calls!

#### 2. Single-Step Evaluation ❌

**What LangSmith Does:**
```python
# Test intent classifier in isolation
async def run_intent_classifier(inputs: dict) -> dict:
    command = await graph.nodes['intent_classifier'].ainvoke(inputs)
    return {"route": command.goto}

def test_correct_routing():
    result = run_intent_classifier({"messages": [...]})
    assert result["route"] == "author_agent"
```

**What We Do:**
```python
# ❌ No isolated component testing
# ❌ No intent classification tests
# ❌ Only test full end-to-end flows
```

**Why It Matters:**
- Can't quickly pinpoint which component failed
- Can't iterate on specific weak points
- Slower debugging cycle

#### 3. Trajectory Datasets ❌

**What LangSmith Does:**
```python
examples = [
    {
        "inputs": {"question": "..."},
        "outputs": {
            "response": "...",
            "trajectory": ["refund_agent", "gather_info", "lookup"]  # ← Expected path
        }
    }
]
```

**What We Do:**
```python
# ❌ No expected trajectories defined
# ❌ No reference paths to compare against
```

**Why It Matters:**
- Can't measure if agent is improving efficiency
- Can't catch regressions in tool selection
- No baseline for optimization

## Alignment Score by Test Type

### Final Response Evaluation: 90% ✅
- ✅ Uses headless server
- ✅ Mocks external dependencies
- ✅ Checks response quality
- ✅ Tests tool triggering
- ✅ Tests error handling
- ✅ Tests multiple phrasings
- ❌ Missing trajectory tracking

### Trajectory Evaluation: 0% ❌
- ❌ No trajectory tracking
- ❌ No expected paths defined
- ❌ No path comparison
- ❌ No partial credit scoring

### Single-Step Evaluation: 0% ❌
- ❌ No component isolation
- ❌ No intent classification tests
- ❌ No individual node testing

## Recommended Enhancements

### Priority 1: Add Trajectory Tracking (Week 1)

**Create helper function:**
```python
# src/airunner/components/eval/utils/tracking.py

async def track_trajectory(client, prompt: str, **kwargs) -> dict:
    """Track path through nodes and tools."""
    trajectory = []
    response_text = ""
    
    # Use streaming to capture events
    async for event in client.astream_events(prompt=prompt, **kwargs):
        if event['type'] == 'node':
            trajectory.append(event['name'])
        elif event['type'] == 'tool':
            trajectory.append(event['tool_name'])
        elif event['type'] == 'response':
            response_text = event['text']
    
    return {
        'response': response_text,
        'trajectory': trajectory,
    }
```

**Update existing tests:**
```python
def test_store_user_data_basic(...):
    expected_trajectory = ["model", "tools", "store_user_data", "model"]
    
    result = await track_trajectory(
        airunner_client_function_scope,
        prompt="Remember that my favorite color is blue",
        max_tokens=300,
        tool_categories=["USER_DATA"],
    )
    
    # ✅ NEW: Trajectory validation
    assert all(step in result['trajectory'] for step in expected_trajectory)
    
    # ✅ EXISTING: Response quality checks
    assert "stored" in result['response'].lower()
```

### Priority 2: Add Trajectory Evaluator (Week 1)

**Create evaluator function:**
```python
# src/airunner/components/eval/utils/trajectory_evaluator.py

def trajectory_subsequence(outputs: dict, reference_outputs: dict) -> float:
    """
    Evaluate trajectory as subsequence match.
    
    Returns:
        Float 0-1 representing percentage of expected steps completed
    """
    expected = reference_outputs.get('trajectory', [])
    actual = outputs.get('trajectory', [])
    
    if not expected:
        return 1.0  # No trajectory specified = pass
    
    i = j = 0
    while i < len(expected) and j < len(actual):
        if expected[i] == actual[j]:
            i += 1
        j += 1
    
    return i / len(expected) if expected else 1.0
```

### Priority 3: Create Intent Classification Tests (Week 2)

**New test file:**
```python
# src/airunner/components/eval/tests/test_intent_classification_eval.py

@pytest.mark.eval
class TestIntentClassificationEval:
    """Single-step evaluation of intent classification."""
    
    def test_user_data_intent(self, airunner_client_function_scope):
        """Test correct identification of user data operations."""
        test_cases = [
            ("Remember my email is joe@example.com", "store"),
            ("What's my phone number?", "retrieve"),
            ("Save my birthday", "store"),
        ]
        
        for prompt, expected_intent in test_cases:
            result = await track_trajectory(
                airunner_client_function_scope,
                prompt=prompt,
                max_tokens=200,
                tool_categories=["USER_DATA"],
            )
            
            # First tool should match intent
            if expected_intent == "store":
                assert "store_user_data" in result['trajectory']
            else:
                assert "get_user_data" in result['trajectory']
```

### Priority 4: Add Trajectory Datasets (Week 2)

**Update each eval test with expected trajectories:**
```python
# Before
def test_store_user_data_basic(...):
    prompt = "Remember that my favorite color is blue"
    response = airunner_client_function_scope.generate(...)

# After
def test_store_user_data_basic(...):
    expected = {
        'prompt': "Remember that my favorite color is blue",
        'trajectory': ["model", "tools", "store_user_data", "model"],
        'response_should_contain': ["stored", "remember", "blue"],
    }
    
    result = await track_trajectory(
        airunner_client_function_scope,
        prompt=expected['prompt'],
        max_tokens=300,
        tool_categories=["USER_DATA"],
    )
    
    # Trajectory evaluation
    score = trajectory_subsequence(
        outputs=result,
        reference_outputs={'trajectory': expected['trajectory']}
    )
    assert score >= 0.8, f"Trajectory score {score} too low"
    
    # Response quality evaluation
    assert any(
        word in result['response'].lower()
        for word in expected['response_should_contain']
    )
```

## Impact Assessment

### Low Risk Enhancements ✅
- **Adding trajectory tracking** - Purely additive, doesn't break existing tests
- **Adding trajectory evaluators** - New utility functions, no changes to existing code
- **Adding intent classification tests** - New test files, no modifications to existing

### Medium Risk Changes ⚠️
- **Refactoring eval tests** - Need to update working tests carefully
- **Adding streaming support** - May require changes to `airunner_client` fixture

### High Risk Changes ❌
- **Mode-based architecture** - Major architectural change (separate phase)
- **Tool reorganization** - Could break existing tool calls (separate phase)

## Success Metrics

### Trajectory Evaluation (Target: Week 2)
- ✅ 100% of eval tests track trajectories
- ✅ All expected paths documented
- ✅ Trajectory match score >80% on test dataset

### Single-Step Evaluation (Target: Week 3)
- ✅ Intent classification tests created
- ✅ Individual tool selection tests created
- ✅ Component isolation tests for key nodes

### Quality Metrics (Continuous)
- ✅ Maintain current response quality scores
- ✅ Tool triggering accuracy >90%
- ✅ Error handling coverage 100%
- ✅ Multi-phrasing robustness >85%

## Timeline

### Week 1: Trajectory Infrastructure
- Day 1-2: Create `tracking.py` and `trajectory_evaluator.py`
- Day 3-5: Test infrastructure with 1-2 eval files

### Week 2: Update Existing Tests
- Day 1: Add trajectories to `test_user_data_tool_eval.py`
- Day 2: Add trajectories to `test_agent_tool_eval.py`
- Day 3: Add trajectories to `test_rag_tool_eval.py`
- Day 4: Add trajectories to `test_knowledge_tool_eval.py`
- Day 5: Validate all tests passing

### Week 3: New Test Types
- Day 1-2: Create `test_intent_classification_eval.py`
- Day 3-4: Create `test_trajectory_eval.py`
- Day 5: Documentation and validation

## Conclusion

### Current Status: GOOD ✅
Our eval tests correctly follow the LangSmith pattern for:
- Final response evaluation
- Tool triggering verification
- Response quality checking
- Error handling
- Multi-phrasing robustness

### Enhancement Needed: Trajectory Evaluation ⚠️
We need to add:
- Path tracking through nodes/tools
- Expected trajectory datasets
- Subsequence matching evaluation
- Single-step component testing

### Path Forward: LOW RISK 🎯
- Enhancements are ADDITIVE
- Existing tests remain valid
- Sets foundation for mode-based architecture
- Can be done incrementally over 2-3 weeks

**Recommendation**: Proceed with trajectory evaluation enhancements before implementing mode-based architecture. This validates the pattern with our current system before making larger architectural changes.
