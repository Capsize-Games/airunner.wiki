# Using AI Runner with RAG (Retrieval-Augmented Generation)

AI Runner provides Retrieval-Augmented Generation (RAG) that enhances responses with knowledge from ingested documents.

> **Note**: For long-term memory and fact retention, see the [Knowledge System](Knowledge-System.md) documentation.

## How RAG Works in AI Runner

RAG uses embedding-based retrieval: documents are indexed with an embedding model, and search returns the most relevant passages for a query. Knowledge files are also indexed so stored facts can be retrieved.

Documents are loaded into memory before they can be searched. `rag_search` only searches loaded documents; documents must be loaded or indexed first.

## RAG vs Knowledge System

- **RAG Search** (this page): Retrieves relevant passages from ingested documents (PDFs, text files, etc.) for document-based Q&A
- **[Knowledge System](Knowledge-System.md)**: Stores specific facts learned from conversations for long-term memory and personalization

Use RAG for document-based Q&A and the Knowledge System for remembering user-specific facts and preferences.

## Using RAG with Your Documents

There is no desktop interface; ingestion is through the service API and tools:

- `rag_search` - Search loaded documents for a query
- `search_knowledge_base_documents` - Search registered knowledge-base document names and paths
- `save_to_knowledge_base` - Save a document to the knowledge base

Loaded documents are exposed through the RAG service interface:

- `load_file_into_rag` - Load one file into the index
- `load_html_into_rag` - Load one HTML string into the index
- `load_bytes_into_rag` - Load raw document bytes into the index
- `index_all_documents` - Index every active document
- `search(query, k=3)` - Return up to `k` retrieved document chunks

Source: `services/src/airunner_services/llm/rag_service.py` and `services/src/airunner_services/llm/tools/rag_tools.py`.

## Troubleshooting

If RAG search returns nothing:

- Ensure documents are loaded or indexed before searching
- Reduce the number of documents or split large documents into smaller chunks
- Check the logs for errors related to indexing or the embedding model
