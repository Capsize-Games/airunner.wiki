# Evaluation Testing Strategy

## Current Coverage Analysis

### Math Testing

**Datasets Currently Used:**

1. **GSM8K (Grade School Math 8K)**
   - **Level:** Elementary to middle school (ages 8-12)
   - **Complexity:** Basic arithmetic, word problems, multi-step reasoning
   - **Sample Size:** 5 problems from 8,000+ total
   - **Coverage:** ✅ Good for basic math capabilities

2. **MATH Dataset (Competition Mathematics)**
   - **Level:** High school to early undergraduate (AMC/AIME competition level)
   - **Complexity:** Advanced algebra, geometry, number theory, precalculus
   - **Difficulty Levels:** 1-5 (we test all 5)
     - Level 1-2: High school honors (~9th-10th grade)
     - Level 3-4: Advanced high school / Math Olympiad prep (~11th-12th grade)
     - Level 5: Math competition / Early college level
   - **Sample Size:** 5 problems per level (25 total) from 12,500+ total
   - **Coverage:** ✅ Excellent for advanced math

**Total Current Coverage:** 30 problems (5 GSM8K + 25 MATH)

### Gap Analysis

**What We're Testing:**
- ✅ Grade school arithmetic (GSM8K)
- ✅ High school math (MATH Levels 1-3)
- ✅ Competition math (MATH Levels 4-5)
- ✅ Multi-step reasoning
- ✅ Algebra, geometry, number theory

**What We're NOT Testing:**
- ❌ College-level calculus
- ❌ Linear algebra
- ❌ Differential equations
- ❌ Abstract algebra
- ❌ Real analysis
- ❌ Statistics and probability (though some in MATH dataset)
- ❌ Applied mathematics (physics, engineering problems)

### Recommendations for Math

**Option 1: Keep Current (Recommended)**
- **Rationale:** MATH Level 5 problems are already quite challenging and represent competition-level mathematics that most college students would struggle with
- **Sufficient for:** General-purpose LLM evaluation, production readiness assessment
- **Increase sample size:** 5→10 per level for more statistical significance

**Option 2: Add College-Level Datasets**
If targeting advanced mathematical capabilities:
- **MMLU Math Subset** - College-level math questions
- **TheoremQA** - Theorem-based math and science reasoning
- **OCWCourses** - MIT OpenCourseWare problem sets
- **Sample size:** 10-20 problems per dataset

**Option 3: Domain-Specific Math**
If targeting specific domains:
- **MathQA** - Math word problems with multiple-choice
- **NumGLUE** - Numerical reasoning across domains
- **Phy-QA** - Physics problems requiring mathematical reasoning

## Code Testing Strategy

### Current Status: HumanEval Available but Not Tested

**HumanEval Dataset:**
- **Description:** 164 hand-written programming problems
- **Coverage:** Python function generation with test cases
- **Difficulty:** Entry-level to intermediate programming
- **Current Implementation:** Dataset loader exists, but no comprehensive tests

### Recommended Code Evaluation Framework

#### 1. Basic Code Generation (HumanEval)

**Test Structure:**
```python
class TestCodeGeneration:
    def test_humaneval_comprehensive(self, airunner_client):
        """Test code generation across HumanEval problems."""
        evaluators = [
            create_code_correctness_evaluator(airunner_client),
            create_code_quality_evaluator(airunner_client),
        ]
        
        # Test 20-30 problems from HumanEval
        # Evaluate: correctness, syntax, test passing, code quality
```

**Evaluators Needed:**
1. **Code Correctness Evaluator**
   - Extracts code from LLM response
   - Runs unit tests against code
   - Returns pass/fail + execution results

2. **Code Quality Evaluator**
   - Checks for syntax errors
   - Evaluates code style (PEP 8)
   - Assesses readability and best practices

3. **Code Security Evaluator**
   - Checks for common vulnerabilities
   - Validates input handling
   - Detects unsafe operations

#### 2. Additional Code Benchmarks

**MBPP (Mostly Basic Python Problems)**
- **Size:** 1,000 problems
- **Level:** Entry to intermediate
- **Focus:** Basic programming constructs
- **Use case:** Validate fundamental coding ability

**CodeContests**
- **Size:** 13,000+ competitive programming problems
- **Level:** Intermediate to advanced
- **Focus:** Algorithms, data structures
- **Use case:** Advanced coding capabilities

**DS-1000 (Data Science)**
- **Size:** 1,000 problems
- **Level:** Real-world data science tasks
- **Focus:** NumPy, Pandas, SciPy, sklearn
- **Use case:** Domain-specific code generation

### Tool-Specific Testing

Since you have code execution tools, you should test:

**Tool Integration Tests:**
1. **File Operations**
   - Create, read, write, delete files
   - Directory navigation
   - File search and manipulation

2. **Code Execution**
   - Python code execution
   - Error handling
   - Output capture

3. **Debugging**
   - Error identification
   - Fix suggestions
   - Iterative debugging

**Example Test Structure:**
```python
class TestCodeTools:
    def test_file_operations_workflow(self, airunner_client):
        """Test LLM can use file tools correctly."""
        # Prompt: "Create a Python file that calculates fibonacci"
        # Expected: LLM uses create_file tool
        # Validation: File exists, code is correct
        
    def test_code_debugging_workflow(self, airunner_client):
        """Test LLM can debug code using tools."""
        # Prompt: "This code has a bug: [buggy code]"
        # Expected: LLM identifies bug, suggests fix
        # Validation: Fixed code passes tests
```

## Comprehensive Evaluation Categories

### 1. Math (Current - Excellent Coverage)
- ✅ GSM8K (grade school)
- ✅ MATH Levels 1-5 (high school to competition)
- 🔄 Increase samples: 5→10 per level

### 2. Code Generation (TODO - High Priority)
- ❌ HumanEval comprehensive test (20-30 problems)
- ❌ Code correctness evaluator (with test execution)
- ❌ Code quality evaluator
- ❌ MBPP for basic programming

### 3. Reasoning & Logic (TODO - Medium Priority)
- ❌ **ARC (AI2 Reasoning Challenge)** - Visual and logical reasoning
- ❌ **HellaSwag** - Commonsense reasoning
- ❌ **WinoGrande** - Commonsense reasoning
- ❌ **PIQA** - Physical commonsense

### 4. Knowledge & QA (TODO - Medium Priority)
- ❌ **MMLU (Massive Multitask Language Understanding)** - 57 subjects
- ❌ **TriviaQA** - Factual knowledge
- ❌ **NaturalQuestions** - Real-world questions

### 5. Language Understanding (TODO - Low Priority)
- ❌ **SQuAD** - Reading comprehension
- ❌ **BoolQ** - Yes/no questions
- ❌ **MultiRC** - Multi-sentence reasoning

### 6. Tool Usage & Trajectory Evaluation ✅ IMPLEMENTED

**Status:** Phase 1 Complete (Nov 2025)

#### Trajectory Tracking

AI Runner now includes comprehensive trajectory evaluation for LangGraph agents, measuring **how** the agent arrives at answers, not just whether the final answer is correct.

**What is Trajectory Evaluation?**
- Captures the **execution path** through the agent's decision graph
- Records which **nodes** were visited (e.g., `agent`, `tools`, `__end__`)
- Tracks which **tools** were called and their parameters
- Enables **partial credit** for correct intermediate steps

**Implementation:**
- `track_trajectory_sync()` - Captures full execution path during generation
- 5 evaluation functions for scoring trajectories:
  - `trajectory_subsequence()` - Flexible path matching
  - `trajectory_exact_match()` - Strict path matching
  - `trajectory_contains()` - Node presence checking
  - `trajectory_tool_usage()` - Tool usage validation
  - `trajectory_efficiency_score()` - Path optimization detection

**Current Coverage:**
- ✅ 54 eval tests updated with trajectory tracking across 6 test files:
  - test_user_data_tool_eval.py (8 tests)
  - test_agent_tool_eval.py (8 tests)
  - test_rag_tool_eval.py (7 tests)
  - test_knowledge_tool_eval.py (10 tests)
  - test_calendar_tool_eval.py (12 tests)
  - test_web_tool_eval.py (9 tests)

**Benefits:**
- **Partial Credit:** Agent gets credit even if final answer is wrong but steps were correct
- **Efficiency Detection:** Identifies redundant or unnecessary tool calls
- **Mode Validation:** ✅ Mode-based architecture now implemented - validates correct mode selection and specialized agent routing
- **Debugging:** Clear visibility into agent's decision-making process

**Documentation:** See [Trajectory-Evaluation-Guide](./Trajectory-Evaluation-Guide.md) for usage examples and [Mode-Based-Architecture](./Mode-Based-Architecture.md) for the complete mode routing system.

**Recent Enhancements (✅ COMPLETED):**
- ✅ Mode-based architecture with 4 specialized agents (Author, Code, Research, QA)
- ✅ Intent classification for automatic mode routing
- ✅ Mode-specific trajectory validation in all 54 eval tests
- ✅ 105 total tests passing (including 42 agent tests, 18 routing tests, 6 e2e tests)

### Legacy: Other NLP Benchmarks (TODO - Low Priority)
- ❌ **SQuAD** - Reading comprehension
- ❌ **BoolQ** - Yes/no questions
- ❌ **MultiRC** - Multi-sentence reasoning

## Implementation Priority

### Phase 1: Core Capabilities (Current Sprint)
1. ✅ Math evaluation (DONE)
2. ❌ **Code generation (HumanEval)** - Next
3. ❌ Wiki update script - In progress

### Phase 2: Advanced Code Testing
1. Code correctness evaluator with test execution
2. MBPP dataset integration
3. Tool usage evaluation framework

### Phase 3: Reasoning & Knowledge
1. MMLU integration (general knowledge)
2. ARC integration (reasoning)
3. Commonsense reasoning benchmarks

### Phase 4: Production Readiness
1. Multi-modal evaluation (if image support added)
2. Long-context evaluation
3. Adversarial robustness testing

## Sample Size Recommendations

**For Production Evaluation:**
- **Math:** 10 problems per difficulty level (60 total)
- **Code:** 30 problems from HumanEval (18% coverage)
- **Reasoning:** 20 problems per benchmark
- **Knowledge:** 50 problems from MMLU across subjects

**For Quick Validation:**
- **Math:** 3 problems per level (18 total) - Current
- **Code:** 10 problems (6% coverage)
- **Other:** 5-10 problems per category

## Measurement & Tracking

**Key Metrics:**
1. **Pass Rate:** % of problems that meet minimum score threshold
2. **Average Score:** Mean evaluation score (0-1 scale)
3. **Grade:** Letter grade (A-F) based on score
4. **Execution Time:** Total evaluation time
5. **Cost:** Token usage for evaluation
6. **Trajectory Match:** % of agent paths matching expected node/tool sequences (NEW)

**Wiki Update:**
- Automated script updates `Evaluation-Results.md`
- Timestamp, scores, pass rates by category
- Historical tracking via git commits

## Trajectory Evaluation (NEW)

### Overview

AI Runner now includes **trajectory evaluation** for monitoring agent decision paths through workflows:

**What is Trajectory?**
- The sequence of nodes visited during workflow execution
- Tools called at each step
- State transitions and reasoning steps
- Decision points (routing, tool selection)

**Why Evaluate Trajectories?**
1. **Correctness:** Did agent take expected path?
2. **Efficiency:** Did agent take shortest/optimal path?
3. **Tool Usage:** Did agent use appropriate tools?
4. **Error Recovery:** Did agent handle failures gracefully?
5. **Mode Routing:** Did intent classification select correct mode?

### Trajectory Evaluators

**Available Evaluators** (in `src/airunner/components/eval/utils/trajectory_evaluator.py`):

1. **`trajectory_subsequence(trajectory, expected_nodes)`**
   - Checks if expected nodes appear in order (allows gaps)
   - Score: 0.0 to 1.0 (% of expected nodes found)
   - Use: Verify critical path steps without being too strict

2. **`trajectory_exact_match(trajectory, expected_nodes)`**
   - Requires exact node sequence match
   - Score: 1.0 (perfect match) or 0.0 (any deviation)
   - Use: Strict validation of deterministic workflows

3. **`trajectory_contains(trajectory, required_nodes)`**
   - Checks if all required nodes appear (order doesn't matter)
   - Score: % of required nodes present
   - Use: Verify completeness without order constraints

4. **`trajectory_tool_usage(trajectory, expected_tools)`**
   - Validates tool calls during execution
   - Score: % of expected tools used
   - Use: Ensure appropriate tool selection

5. **`trajectory_efficiency_score(trajectory, optimal_length)`**
   - Measures path efficiency (shorter = better)
   - Score: optimal_length / actual_length
   - Use: Detect redundant steps or loops

### Usage Example

```python
from airunner.components.eval.utils.tracking import track_trajectory
from airunner.components.eval.utils.trajectory_evaluator import (
    trajectory_subsequence,
    trajectory_tool_usage,
)

# Track workflow execution
result, trajectory = track_trajectory(
    workflow,
    {"messages": [{"role": "user", "content": "Debug this code"}]},
)

# Validate expected path
expected_nodes = ["classify_intent", "code_node", "analyze_code", "call_model"]
path_score = trajectory_subsequence(trajectory, expected_nodes)
assert path_score >= 0.8  # At least 80% of expected nodes

# Validate tool usage
expected_tools = ["lint_code", "execute_python"]
tool_score = trajectory_tool_usage(trajectory, expected_tools)
assert tool_score >= 0.5  # At least 50% of expected tools used
```

### Mode-Specific Trajectory Patterns

**Author Mode Expected Pattern:**
```python
expected_nodes = ["classify_intent", "author_node", "analyze_writing", "call_model"]
expected_tools = ["analyze_writing_style", "improve_writing"]
```

**Code Mode Expected Pattern:**
```python
expected_nodes = ["classify_intent", "code_node", "analyze_code", "call_model"]
expected_tools = ["lint_code", "execute_python", "format_code"]
```

**Research Mode Expected Pattern:**
```python
expected_nodes = ["classify_intent", "research_node", "plan_research", "call_model"]
expected_tools = ["synthesize_sources", "cite_sources"]
```

**QA Mode Expected Pattern:**
```python
expected_nodes = ["classify_intent", "qa_node", "analyze_question", "call_model"]
expected_tools = ["verify_answer", "score_answer_confidence"]
```

### Integration with Evaluation Tests

All evaluation tests now include trajectory validation:

```python
@pytest.mark.eval
def test_code_debugging_with_trajectory(airunner_client):
    """Test code debugging with trajectory validation."""
    # Track execution
    result, trajectory = track_trajectory(
        workflow,
        {"messages": [{"role": "user", "content": "Debug this Python code"}]},
    )
    
    # Validate mode classification
    assert trajectory["metadata"]["mode"] == "code"
    assert trajectory["metadata"]["confidence"] >= 0.6
    
    # Validate trajectory
    expected_nodes = ["classify_intent", "code_node", "analyze_code"]
    score = trajectory_subsequence(trajectory, expected_nodes)
    assert score >= 0.8
    
    # Validate tool usage
    assert "lint_code" in trajectory["tools"] or "execute_python" in trajectory["tools"]
```

### Trajectory Tracking API

**Synchronous Tracking:**
```python
from airunner.components.eval.utils.tracking import track_trajectory_sync

result, trajectory = track_trajectory_sync(graph, inputs)
```

**Async Tracking (Streaming):**
```python
from airunner.components.eval.utils.tracking import track_trajectory

result, trajectory = await track_trajectory(graph, inputs)
```

**Trajectory Structure:**
```python
{
    "nodes": ["node1", "node2", "node3"],  # Nodes visited in order
    "tools": ["tool1", "tool2"],           # Tools called
    "metadata": {
        "mode": "code",                    # Detected mode (if using routing)
        "confidence": 0.92,                # Intent classification confidence
        "tool_count": 2,                   # Number of tool calls
        "node_count": 4,                   # Number of nodes visited
    }
}
```

### Current Test Coverage

**Trajectory Evaluation Tests:**
- ✅ 25 unit tests in `test_trajectory_evaluator.py`
- ✅ 14 mode router tests in `test_mode_router.py`
- ✅ 4 workflow integration tests in `test_workflow_mode_integration.py`
- ✅ 6 end-to-end integration tests in `test_e2e_mode_routing.py`
- ✅ 42 agent-specific tests (9 + 11 + 11 + 11 across 4 agents)
- **Total: 91 trajectory-related tests**

**Tool Evaluation Tests:**
- ✅ 54 tool eval tests updated with trajectory tracking
  - 8 user_data tests
  - 8 agent tool tests
  - 7 RAG tool tests
  - 10 knowledge tool tests
  - 12 calendar tool tests
  - 9 web tool tests

See [Trajectory-Evaluation-Guide.md](Trajectory-Evaluation-Guide.md) for comprehensive documentation.

## Next Steps

1. **Immediate (This Session):**
   - ✅ Complete math evaluation run
   - ✅ Create wiki update script
   - ❌ Implement HumanEval code evaluation test

2. **Short Term (Next Week):**
   - Create code correctness evaluator with test execution
   - Add MBPP dataset
   - Implement tool usage evaluation

3. **Medium Term (Next Month):**
   - Add reasoning benchmarks (ARC, HellaSwag)
   - Add knowledge benchmarks (MMLU subset)
   - Create evaluation dashboard

4. **Long Term (Next Quarter):**
   - Full MMLU coverage
   - Multi-modal evaluation
   - Production monitoring integration
