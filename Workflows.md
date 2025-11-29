# Workflow Templates

AI Runner's nodegraph system supports workflow templates for common AI patterns.

## Overview

Workflow templates provide pre-built node configurations for common AI tasks:

- RAG (Retrieval-Augmented Generation)
- Agent loops with tool calling
- Multi-step reasoning
- Document processing pipelines

## Available Templates

### RAG Workflow

**File:** `rag_workflow.json`  
**Category:** knowledge  
**Tags:** rag, search, knowledge, retrieval

Retrieval-Augmented Generation workflow that searches a knowledge base and generates responses based on retrieved context.

**Variables:**
| Variable | Default | Description |
|----------|---------|-------------|
| `collection_name` | "default" | Knowledge collection to search |
| `top_k` | 5 | Number of documents to retrieve |
| `temperature` | 0.7 | LLM temperature |

**Flow:**
```
User Input → RAG Search → Prompt Template → LLM Generation → Output
```

**Use Cases:**
- Question answering over documents
- Knowledge base chat
- Document-grounded responses

---

### Agent Loop Workflow

**File:** `agent_loop_workflow.json`  
**Category:** agent  
**Tags:** agent, reasoning, tools, loop, autonomous

Autonomous agent workflow with reasoning, action selection, tool execution, and observation feedback loop.

**Variables:**
| Variable | Default | Description |
|----------|---------|-------------|
| `max_iterations` | 5 | Maximum loop iterations |
| `temperature` | 0.7 | LLM temperature |
| `agent_name` | "research_expert" | Expert agent to use |

**Flow:**
```
Task Input → Agent Reasoning → Action Selection → Tool Execution 
     ↑                                                    ↓
     └──────────────── Loop Condition ←──────── Observation
                            ↓
                       Final Result
```

**Use Cases:**
- Multi-step task completion
- Research and analysis tasks
- Autonomous problem solving

---

### Chain of Thought Workflow

**File:** `cot_workflow.json`  
**Category:** reasoning  
**Tags:** reasoning, chain-of-thought, step-by-step

Step-by-step reasoning workflow for complex problems.

**Flow:**
```
Problem → Break Down → Step-by-Step Analysis → Synthesis → Answer
```

---

### Document Processing Workflow

**File:** `doc_processing_workflow.json`  
**Category:** document  
**Tags:** documents, processing, ingestion

Pipeline for processing and indexing documents.

**Flow:**
```
Document → Extract Text → Chunk → Generate Embeddings → Index
```

## Using Templates

### Loading a Template

```python
from airunner.components.nodegraph.template_manager import TemplateManager

manager = TemplateManager()

# Load template
workflow = manager.load_template("rag_workflow")

# Customize variables
workflow.set_variable("top_k", 10)
workflow.set_variable("temperature", 0.5)

# Execute
result = workflow.execute(input_text="What is quantum computing?")
```

### Creating Custom Templates

1. Design your workflow in the node graph editor
2. Export to JSON
3. Add template metadata:

```json
{
    "name": "my_workflow",
    "category": "custom",
    "tags": ["custom", "my-tag"],
    "description": "My custom workflow",
    "variables": {
        "my_var": {
            "default": "value",
            "description": "Variable description"
        }
    },
    "nodes": [...],
    "edges": [...]
}
```

4. Save to templates directory

### Template Directory

Templates are stored in:
```
~/.local/share/airunner/workflows/templates/
```

## Node Types

Common nodes used in workflows:

| Node | Description |
|------|-------------|
| `UserInputNode` | Entry point for user queries |
| `LLMGenerationNode` | Generate text with LLM |
| `RAGSearchNode` | Search vector store |
| `PromptTemplateNode` | Format prompts with variables |
| `ToolExecutionNode` | Execute LLM tools |
| `ConditionalNode` | Branch based on conditions |
| `LoopNode` | Iterate until condition met |
| `OutputNode` | Final workflow output |

## See Also

- [Architecture](Architecture.md) - System design
- [RAG Search](Rag-Search.md) - Document retrieval
- [Tools](Tools.md) - Available tools
- [Agents](Agents.md) - Agent system
