# Knowledge System

The AI Runner knowledge system provides long-term memory capabilities for the LLM, allowing it to remember facts about the user, conversations, and context across sessions.

## Overview

As of version 2.0.0, AI Runner uses a **database-backed knowledge system** (`KnowledgeMemoryManager`) that replaces the legacy JSON-based system (`UserKnowledgeManager`).

### Key Features

- **Persistent Memory**: Facts are stored in SQLite database for reliability
- **RAG Integration**: Vector-based retrieval using embeddings for efficient fact recall
- **Automatic Extraction**: Facts are automatically extracted from conversations
- **Categorization**: Facts organized by category (identity, health, preferences, etc.)
- **Verification**: Facts can be verified and edited by users
- **Access Tracking**: Tracks which facts are accessed most frequently

## Architecture

### Database Schema

The knowledge system uses the `knowledge_facts` table with the following structure:

| Column | Type | Description |
|--------|------|-------------|
| `id` | Integer | Primary key |
| `text` | Text | The factual statement |
| `category` | String | Category (identity, health, preferences, etc.) |
| `tags` | JSON | Array of tags for flexible categorization |
| `confidence` | Float | Confidence score (0.0-1.0) |
| `source` | String | Where this fact came from |
| `source_conversation_id` | Integer | Source conversation ID (if applicable) |
| `verified` | Boolean | Whether user has verified this fact |
| `enabled` | Boolean | Whether this fact is active |
| `metadata_json` | JSON | Additional context |
| `created_at` | DateTime | When fact was learned |
| `updated_at` | DateTime | Last modification |
| `last_accessed` | DateTime | Last time fact was retrieved |
| `access_count` | Integer | Number of times fact has been accessed |

### Vector Store

Facts are indexed in an in-memory vector store using LangChain's `InMemoryVectorStore` for efficient similarity-based retrieval.

## Usage

### Basic Operations

```python
from airunner.components.knowledge.knowledge_memory_manager import KnowledgeMemoryManager

# Initialize (with optional embeddings for RAG)
knowledge = KnowledgeMemoryManager(embeddings=your_embeddings)

# Add a fact
fact = knowledge.add_fact(
    text="User prefers dark mode",
    category="preferences",
    confidence=0.9,
    tags=["ui", "theme"]
)

# Retrieve all facts
facts = knowledge.get_all_facts(enabled_only=True)

# Search for relevant facts (requires embeddings)
relevant_facts = knowledge.recall_knowledge(
    query="What are user's preferences?",
    limit=5
)

# Update a fact
knowledge.update_fact(
    fact_id=1,
    verified=True,
    confidence=0.95
)

# Delete a fact
knowledge.delete_fact(fact_id=1)
```

### Automatic Extraction

Facts are automatically extracted from conversations when the knowledge extraction system is enabled:

```python
# This happens automatically in the LLM pipeline
# No manual intervention needed
```

### Categories

Facts are organized into the following categories:

- **identity**: Name, age, gender, etc.
- **location**: Where user lives, works
- **preferences**: Likes, dislikes, habits
- **relationships**: Family, friends
- **work**: Job, company, projects
- **interests**: Hobbies, topics of interest
- **skills**: What user can do
- **goals**: What user wants to achieve
- **history**: Past events, experiences
- **health**: Medical conditions, symptoms, health status
- **other**: Miscellaneous

## Migration from Legacy System

### Deprecation Notice

⚠️ **UserKnowledgeManager is deprecated** and will be removed in version 3.0.0 (approximately 3 months from 2.0.0 release).

### Automatic Migration

On first launch after upgrading to 2.0.0, AI Runner will automatically:

1. Check if legacy JSON knowledge data exists
2. Migrate all facts to the database
3. Create a backup of the original JSON file
4. Mark migration as complete

### Manual Migration

If you need to manually migrate your knowledge data:

```bash
# Run the migration command
airunner-migrate-knowledge

# Options:
airunner-migrate-knowledge --dry-run        # Validate without migrating
airunner-migrate-knowledge --verbose        # Show detailed logging
airunner-migrate-knowledge --skip-backup    # Don't create backup
```

### Migration Details

The migration process:
- ✅ Preserves all data (text, category, confidence, source, timestamp, metadata)
- ✅ Creates automatic backup (`.json.backup`)
- ✅ Detects and skips duplicate facts
- ✅ Handles malformed data gracefully
- ✅ Provides detailed statistics and logging

### Code Migration

**Old Code (Deprecated):**
```python
from airunner.components.knowledge.user_knowledge_manager import UserKnowledgeManager

knowledge = UserKnowledgeManager()
facts = knowledge.get_all_facts()
```

**New Code (Recommended):**
```python
from airunner.components.knowledge.knowledge_memory_manager import KnowledgeMemoryManager

knowledge = KnowledgeMemoryManager(embeddings=your_embeddings)
facts = knowledge.get_all_facts(enabled_only=True)
```

## Advanced Features

### Working Memory (Planned)

Future versions will include:
- Short-term memory cache for recent facts
- Automatic conversation summaries (daily/weekly/monthly)
- Intelligent context injection into prompts
- Memory pruning strategies

### Knowledge Relationships (Planned)

Future versions will support:
- Entity extraction (people, places, organizations)
- Fact relationships and connections
- Fact verification and correction
- Knowledge graph visualization

### Knowledge Browser (Planned)

A GUI widget for:
- Viewing all facts
- Editing and verifying facts
- Searching and filtering
- Bulk operations
- Export to JSON/CSV

## Troubleshooting

### Migration Issues

**Problem**: Migration command not found
```bash
# Solution: Reinstall AI Runner
pip install -e .
```

**Problem**: Migration fails with database error
```bash
# Solution: Run database migrations first
alembic -c src/airunner/alembic.ini upgrade head
```

**Problem**: Duplicate facts after migration
```bash
# Solution: Migration detects duplicates automatically
# Check the migration log for "skipped" count
```

### Performance Issues

**Problem**: Slow fact retrieval
```bash
# Solution: Ensure embeddings are configured
# Vector search requires embeddings model
```

**Problem**: High memory usage
```bash
# Solution: Disable unused facts
knowledge.update_fact(fact_id=X, enabled=False)
```

## Configuration

### Settings

Knowledge system settings are controlled via:

```python
# Auto-extraction enabled by default
llm_settings.auto_extract_knowledge = True

# Set confidence threshold
knowledge_settings.min_confidence = 0.7

# Set max facts to recall
knowledge_settings.max_recall_facts = 10
```

### Environment Variables

```bash
# Disable automatic knowledge extraction
export AIRUNNER_DISABLE_KNOWLEDGE_EXTRACTION=1
```

## See Also

- [LLM Documentation](LLM.md)
- [RAG Search](Rag-Search.md)
- [Database](Database.md)
- [Migration Guide (CHANGELOG)](../CHANGELOG.md#migration-guide-userknowledgemanager--knowledgememorymanager)
