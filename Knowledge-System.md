# Knowledge System

The knowledge system provides long-term memory for the LLM, remembering facts about the user and conversations across sessions.

## Overview

Knowledge uses daily markdown files, organized by section and indexed for retrieval.

### Key Features

- **Daily Files**: Facts stored in dated markdown files (`YYYY-MM-DD.md`)
- **Section Organization**: Facts organized by category (Identity, Work, Interests, etc.)
- **RAG Integration**: Knowledge files are indexed for retrieval
- **Human-Readable**: Easy to view, edit, and backup using any text editor

## File Storage

Knowledge is stored as markdown files under the configured base path (`~/.local/share/airunner` by default), tenant-scoped:

```
~/.local/share/airunner/text/knowledge/tenants/<tenant>/
├── 2025-01-15.md
├── 2025-01-16.md
└── ...
```

Each daily file follows this template:

```markdown
# Knowledge - 2025-01-15

## Identity

User's name is Joe.

## Work & Projects

## Interests & Hobbies

## Preferences

## Health & Wellness

## Relationships

## Goals

## Notes
```

### Sections

| Section | Description |
|---------|-------------|
| **Identity** | Name, age, gender, basic personal info |
| **Work & Projects** | Job, company, current projects |
| **Interests & Hobbies** | Hobbies, topics of interest |
| **Preferences** | Likes, dislikes, habits |
| **Health & Wellness** | Health info (if shared) |
| **Relationships** | Family, friends |
| **Goals** | What user wants to achieve |
| **Notes** | Miscellaneous information |

## How It Works

### Adding Facts

Facts are recorded through the LLM tool:

```python
# Via tool calling (automatic)
# When user says: "Remember that I prefer Python over JavaScript"
# The LLM calls: record_knowledge(fact="User prefers Python over JavaScript",
#                                  section="Preferences")
```

### Retrieving Facts

```python
from airunner_services.knowledge import get_knowledge_base

kb = get_knowledge_base()

# Bounded background context for prompting
context = kb.get_context()

# Ranked keyword search over knowledge lines
matches = kb.search("Python", max_results=10)
```

### Related RAG Operations

```python
files = kb.get_all_files_for_rag()
kb.ensure_rag_indexed()
```

## Viewing and Editing

Open any daily knowledge file with a text editor:

```bash
cat ~/.local/share/airunner/text/knowledge/tenants/<tenant>/$(date +%Y-%m-%d).md
```

The knowledge directory can be backed up with a normal file copy.

## LLM Tools

The LLM has access to these knowledge tools (`services/src/airunner_services/llm/tools/knowledge_tools.py`):

### record_knowledge
Records a new fact.

**Parameters:**
- `fact` (str): The fact to record
- `section` (str): Section to add it to

### recall_knowledge
Searches the knowledge base for relevant facts.

**Parameters:**
- `query` (str): Search query

### read_knowledge_file
Reads a specific day's knowledge file or all recent knowledge.

### update_knowledge
Updates or replaces a fact.

### delete_knowledge
Deletes a fact.

### list_knowledge_files
Lists knowledge files.

## Configuration

Automatic fact extraction can be enabled through LLM settings:

```python
llm_settings.auto_extract_knowledge = True
```

## Troubleshooting

### Facts Not Being Remembered

1. Check if knowledge files exist under `~/.local/share/airunner/text/knowledge/`
2. Verify the LLM has knowledge tools available
3. Check logs for errors during tool execution

### Slow Retrieval

1. Ensure RAG indexing is complete
2. Consider reducing the number of historical knowledge files

## See Also

- [RAG Search](Rag-Search.md) - Document-based knowledge retrieval
- [Architecture](Architecture.md) - System design overview
- [Tools](Tools.md) - Available LLM tools
