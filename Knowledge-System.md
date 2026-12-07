# Knowledge System

The knowledge system (`services/src/airunner_services/knowledge.py`) stores long-term facts about users and conversations across sessions in dated markdown files, organized by section and indexed for RAG retrieval.

## File Storage

Knowledge files are tenant-scoped under `<AIRUNNER_BASE_PATH>/text/knowledge/tenants/<tenant>/` (`~/.local/share/airunner/text/knowledge/tenants/default/` by default):

```text
~/.local/share/airunner/text/knowledge/tenants/<tenant>/
├── 2026-01-15.md
├── 2026-01-16.md
└── ...
```

Each daily file uses `get_daily_template(date_str)`:

```markdown
# Knowledge - 2026-01-15

## Identity

User's name is Alex.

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
|---|---|
| **Identity** | Name, age, and basic personal information |
| **Work & Projects** | Job, organization, and current projects |
| **Interests & Hobbies** | Hobbies and topics of interest |
| **Preferences** | Likes, dislikes, and habits |
| **Health & Wellness** | Health information when shared |
| **Relationships** | Family and friends |
| **Goals** | User objectives |
| **Notes** | Miscellaneous facts |

## Programmatic Usage

```python
from airunner_services.knowledge import get_knowledge_base

kb = get_knowledge_base()

# Bounded background context for system prompts
context = kb.get_context(max_chars=3000)

# Ranked keyword search over stored lines
matches = kb.search("Python", max_results=10)

# RAG indexing helpers
files = kb.get_all_files_for_rag()
kb.ensure_rag_indexed()
```

Files are plain markdown and can be inspected, edited, or backed up directly:

```bash
cat ~/.local/share/airunner/text/knowledge/tenants/default/$(date +%Y-%m-%d).md
```

## LLM Tools

Knowledge tools are registered in `services/src/airunner_services/llm/tools/knowledge_tools.py` under `ToolCategory.KNOWLEDGE`:

- `record_knowledge(fact, section)`: record a new fact in a daily file section.
- `recall_knowledge(query)`: search the knowledge base for relevant facts.
- `read_knowledge_file`: read a specific `YYYY-MM-DD` knowledge file or recent files.
- `update_knowledge`: replace or update an existing fact.
- `delete_knowledge`: remove a fact.
- `list_knowledge_files`: list available daily knowledge files.

## Configuration

Automatic fact extraction is controlled by `auto_extract_knowledge` (default `True`) on `LLMGeneratorSettings` (`services/src/airunner_services/database/models/llm_generator_settings.py`) and `LLMSettings` (`services/src/airunner_services/llm/llm_settings.py`).

## Troubleshooting

- **Facts not remembered**: check that files exist under `~/.local/share/airunner/text/knowledge/tenants/<tenant>/`, confirm the `knowledge` tool category is enabled for the request, and inspect daemon logs for tool execution errors.
- **Slow retrieval**: verify RAG indexing has completed and trim or archive older daily files if the directory grows large.

## See Also

- [RAG Search](Rag-Search.md) - Document-based knowledge retrieval
- [Tools](Tools.md) - Available LLM tools
- [Architecture](Architecture.md) - System design overview
