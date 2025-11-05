# Mode-Based Architecture

## Overview

The Mode-Based Architecture is a hierarchical routing system that intelligently directs user queries to specialized AI agents optimized for different task types. Instead of using a single general-purpose workflow for all tasks, the system classifies user intent and routes to domain-specific subgraphs with curated tools and prompts.

**Key Benefits:**
- **Specialized Optimization**: Each agent has tools and prompts tailored to its domain
- **Improved Accuracy**: Domain-specific context improves response quality
- **Better Tool Selection**: Agents only see relevant tools, reducing confusion
- **Maintainability**: Each agent is independently testable and upgradeable
- **Backward Compatibility**: Existing code continues to work unchanged

## Architecture Diagram

```
User Query
    ↓
[Intent Classification]
    ↓
[Parent Router]
    ├─→ AUTHOR Agent    (writing, documentation, creative content)
    ├─→ CODE Agent      (programming, debugging, code review)
    ├─→ RESEARCH Agent  (information gathering, citations, analysis)
    ├─→ QA Agent        (questions, explanations, verification)
    └─→ GENERAL Agent   (fallback, multi-domain tasks)
         ↓
    Response
```

## System Components

### 1. Intent Classification (`mode_router.py`)

The **ModeRouter** analyzes user queries to determine the appropriate specialized agent:

```python
from airunner.components.llm.managers.mode_router import ModeRouter, IntentMode

router = ModeRouter(chat_model=llm)
intent = router.classify_intent(user_query)
# Returns: IntentMode.AUTHOR | CODE | RESEARCH | QA | GENERAL
```

**How it works:**
- Uses few-shot prompting with example queries
- Considers keywords, phrasing, and task indicators
- Returns structured classification with confidence
- Falls back to GENERAL mode if uncertain

**Classification Examples:**
- "Write a blog post about AI" → `AUTHOR`
- "Debug this Python function" → `CODE`
- "What are the causes of climate change?" → `RESEARCH`
- "Explain how transformers work" → `QA`
- "Help me plan a project using Python" → `GENERAL` (multi-domain)

### 2. Parent Router (`parent_graph_builder.py`)

The **ParentGraphBuilder** creates a LangGraph workflow that routes to specialized subgraphs:

```python
from airunner.components.llm.managers.parent_graph_builder import ParentGraphBuilder

builder = ParentGraphBuilder(
    chat_model=llm,
    author_graph=author_agent.compile(),
    code_graph=code_agent.compile(),
    research_graph=research_agent.compile(),
    qa_graph=qa_agent.compile(),
    general_graph=general_agent.compile(),
)

parent_graph = builder.build()
```

**Routing Logic:**
1. Classify user intent using ModeRouter
2. Route to corresponding specialized subgraph
3. Execute subgraph with domain-specific tools
4. Return final response

### 3. Specialized Agents

Each agent is a complete LangGraph workflow optimized for its domain.

#### AuthorAgent (`agents/author_agent.py`)

**Purpose**: Writing, documentation, creative content, editing

**Specialized Tools** (4 total):
- `write_document` - Create structured documents
- `edit_content` - Revise and improve text
- `format_markdown` - Apply formatting standards
- `generate_outline` - Plan document structure

**State Schema**:
```python
class AuthorState(TypedDict):
    messages: Annotated[List[BaseMessage], add_messages]
    writing_style: str  # "technical", "creative", "formal", "casual"
    content_type: str   # "blog", "documentation", "story", "email"
```

**Use Cases**:
- Technical documentation
- Blog posts and articles
- Creative writing
- Email composition
- Content editing and revision

#### CodeAgent (`agents/code_agent.py`)

**Purpose**: Programming, debugging, code review, technical implementation

**Specialized Tools** (6 total):
- `execute_code` - Run code snippets
- `debug_code` - Analyze and fix bugs
- `review_code` - Check quality and style
- `generate_tests` - Create unit tests
- `refactor_code` - Improve code structure
- `explain_code` - Annotate and document

**State Schema**:
```python
class CodeState(TypedDict):
    messages: Annotated[List[BaseMessage], add_messages]
    programming_language: str  # "python", "javascript", "java", etc.
    task_type: str            # "debug", "implement", "review", "test"
    execution_context: str    # "standalone", "project", "notebook"
```

**Use Cases**:
- Write new functions/classes
- Debug existing code
- Code reviews and suggestions
- Generate unit tests
- Refactoring and optimization
- Explain complex code

#### ResearchAgent (`agents/research_agent.py`)

**Purpose**: Information gathering, fact-checking, citations, analysis

**Specialized Tools** (5 total):
- `search_web` - Find online information
- `extract_facts` - Pull key information
- `verify_claim` - Check accuracy
- `generate_citations` - Create references
- `summarize_sources` - Condense information

**State Schema**:
```python
class ResearchState(TypedDict):
    messages: Annotated[List[BaseMessage], add_messages]
    research_topic: str       # Main topic being researched
    source_count: int         # Number of sources to consult
    citation_style: str       # "APA", "MLA", "Chicago", etc.
```

**Use Cases**:
- Literature reviews
- Fact-checking
- Background research
- Citation generation
- Source summarization
- Comparative analysis

#### QAAgent (`agents/qa_agent.py`)

**Purpose**: Answering questions, explanations, educational content

**Specialized Tools** (6 total):
- `answer_question` - Provide direct answers
- `explain_concept` - Teach and clarify
- `provide_examples` - Illustrate ideas
- `verify_answer` - Check accuracy
- `suggest_resources` - Recommend learning materials
- `assess_understanding` - Test comprehension

**State Schema**:
```python
class QAState(TypedDict):
    messages: Annotated[List[BaseMessage], add_messages]
    question_type: str             # "factual", "conceptual", "procedural"
    requires_verification: bool    # Whether to fact-check
    confidence_threshold: float    # Minimum confidence for answer
```

**Use Cases**:
- Answer direct questions
- Explain concepts and ideas
- Provide step-by-step instructions
- Educational tutoring
- Knowledge verification
- Recommend learning resources

#### General Fallback (Standard Workflow)

**Purpose**: Fallback for multi-domain tasks, mixed workflows, and unclear intent

**Implementation**: Uses the standard `WorkflowManager` workflow without mode-specific specialization

**Tools**: All cross-mode tools available
- CHAT, IMAGE, SYSTEM, FILE, MATH, CONVERSATION, MOOD, ANALYSIS, WORKFLOW

**When Used**:
- Tasks involving multiple domains
- Uncertain intent classification (low confidence)
- User explicitly requests general mode
- Complex workflows needing many tool types
- Backward compatibility for existing code

**Note**: Unlike the specialized agents (Author, Code, Research, QA), there is no separate `GeneralAgent` class. The general mode simply uses the standard workflow graph as a fallback when intent cannot be reliably classified or when `use_mode_routing=False`.

## Tool Organization

Tools are organized by primary mode and cross-mode categories:

### Mode-Specific Tools

**Category: AUTHOR** (4 tools)
- Writing and content creation
- Only available to AuthorAgent

**Category: CODE** (6 tools)
- Programming and development
- Only available to CodeAgent

**Category: RESEARCH** (5 tools)
- Information gathering and verification
- Only available to ResearchAgent

**Category: QA** (6 tools)
- Question answering and explanation
- Only available to QAAgent

### Cross-Mode Tools

Available to all agents:
- **CHAT**: Conversation and dialogue
- **IMAGE**: Image generation and analysis
- **SYSTEM**: System operations
- **FILE**: File manipulation
- **MATH**: Mathematical computation
- **CONVERSATION**: Multi-turn interactions
- **MOOD**: Emotional context
- **ANALYSIS**: General analysis
- **WORKFLOW**: Workflow control

## Usage Guide

### Basic Usage (WorkflowManager)

```python
from airunner.components.llm.managers.workflow_manager import WorkflowManager

# Enable mode-based routing
manager = WorkflowManager(use_mode_routing=True)

# Process queries - automatic routing
response = manager.process("Write a blog post about Python")  # → AUTHOR
response = manager.process("Debug this function: ...")         # → CODE
response = manager.process("What causes inflation?")           # → RESEARCH
response = manager.process("Explain neural networks")          # → QA
```

### Advanced: Mode Override

Force a specific mode regardless of intent classification:

```python
# Force CODE mode even for a writing task
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE
)

response = manager.process("Write documentation")
# Still uses CODE agent (not AUTHOR) due to override
```

### Direct Agent Usage

Use agents directly without routing:

```python
from airunner.components.llm.agents import AuthorAgent, CodeAgent

# Use AuthorAgent directly
author = AuthorAgent(chat_model=llm)
graph = author.compile()

result = graph.invoke({
    "messages": [HumanMessage(content="Write a haiku about coding")],
    "writing_style": "creative",
    "content_type": "poetry"
})
```

### Backward Compatibility

Existing code works unchanged:

```python
# Old code - uses standard workflow (not mode-based)
manager = WorkflowManager()  # use_mode_routing=False (default)
response = manager.process("Any query")
# → Uses general agent workflow (backward compatible)
```

## Testing Strategy

The mode-based architecture has comprehensive test coverage:

### Unit Tests (79 tests)

**Trajectory Evaluation** (25 tests)
- Tests for each evaluator: relevance, helpfulness, safety, coherence, trajectory
- Located in: `components/llm/evaluators/tests/`

**Tool Organization** (14 tests)
- Tool registration and categorization
- Located in: `components/llm/tools/tests/`

**Mode Router** (14 tests)
- Intent classification accuracy
- Edge cases and fallbacks
- Located in: `components/llm/managers/tests/test_mode_router.py`

**Parent Router** (4 tests)
- Routing logic and graph building
- Located in: `components/llm/managers/tests/test_parent_graph_builder.py`

**Specialized Agents** (42 tests)
- AuthorAgent: 9 tests
- CodeAgent: 11 tests
- ResearchAgent: 11 tests
- QAAgent: 11 tests
- Located in: `components/llm/agents/tests/`

### Integration Tests (6 tests)

**End-to-End Routing** (`test_e2e_mode_routing.py`)
- Full workflow building and compilation
- Tool integration with agents
- Backward compatibility verification
- Mode override functionality
- Subgraph wiring validation

**Total: 105 tests passing**

## Performance Considerations

### Computational Overhead

**Intent Classification**:
- Single LLM call per query
- Latency: ~100-500ms (depends on model)
- Can be cached for repeated query patterns

**Subgraph Routing**:
- Zero overhead - pure conditional logic
- No additional LLM calls

**Overall Impact**:
- One extra LLM call for classification
- Offset by better tool selection and specialized prompts
- Net improvement in most cases due to focused context

### Optimization Tips

1. **Use mode override** for known task types:
   ```python
   # Skip classification for known code tasks
   manager = WorkflowManager(
       use_mode_routing=True,
       mode_override=IntentMode.CODE
   )
   ```

2. **Cache intent classifications** for similar queries
3. **Profile agent performance** using trajectory evaluation
4. **Monitor tool usage** to identify inefficiencies

## Migration Guide

### Enabling Mode-Based Routing

**Step 1: Update WorkflowManager instantiation**

```python
# Before
manager = WorkflowManager()

# After
manager = WorkflowManager(use_mode_routing=True)
```

**Step 2: Test with existing queries**

Run your existing test suite - all should pass (backward compatible).

**Step 3: Monitor routing decisions**

Enable logging to see which agents are selected:

```python
import logging
logging.getLogger("airunner.components.llm.managers").setLevel(logging.DEBUG)
```

**Step 4: Optimize with overrides (optional)**

For known task types, use mode override:

```python
# Code-heavy application
manager = WorkflowManager(
    use_mode_routing=True,
    mode_override=IntentMode.CODE
)
```

### Troubleshooting

**Problem**: Wrong agent selected for queries

**Solution**: Check intent classification:
```python
from airunner.components.llm.managers.mode_router import ModeRouter

router = ModeRouter(chat_model=llm)
intent = router.classify_intent("Your query here")
print(f"Classified as: {intent}")
```

**Problem**: Agent lacks needed tools

**Solution**: Either:
1. Use GENERAL mode for multi-domain tasks
2. Add tool to agent's category
3. Promote tool to cross-mode category

**Problem**: Performance degradation

**Solution**:
1. Profile with trajectory evaluation
2. Use mode override to skip classification
3. Check if tools are being used efficiently

## Future Enhancements

### Planned Improvements

1. **Adaptive Routing**
   - Learn from user feedback
   - Adjust classifications over time
   - Personalized routing profiles

2. **Multi-Agent Collaboration**
   - Allow agents to delegate to each other
   - Complex workflows spanning multiple domains
   - Orchestrated multi-step tasks

3. **Custom Agent Creation**
   - User-defined specialized agents
   - Custom tool sets
   - Domain-specific prompts

4. **Performance Monitoring**
   - Real-time routing analytics
   - Tool usage heatmaps
   - A/B testing of routing strategies

## Related Documentation

- [Trajectory Evaluation Guide](Trajectory-Evaluation-Guide.md) - Evaluate agent performance
- [Evaluation Testing Strategy](Evaluation-Testing-Strategy.md) - Overall testing approach
- [Architecture](Architecture.md) - General system architecture
- [Development](Development.md) - Development guidelines

## References

- **Implementation**: `src/airunner/components/llm/managers/`
- **Agents**: `src/airunner/components/llm/agents/`
- **Tools**: `src/airunner/components/llm/tools/`
- **Tests**: `src/airunner/components/llm/*/tests/`
