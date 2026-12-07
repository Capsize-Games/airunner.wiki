# RAG Search (Retrieval-Augmented Generation)

AI Runner supports Retrieval-Augmented Generation (RAG) to retrieve relevant passages from ingested documents (PDF, Markdown, EPUB, MOBI, and HTML) and indexed knowledge files.

For long-term user facts stored in daily markdown files, see [Knowledge System](Knowledge-System.md).

## RAG vs Knowledge System

- **RAG Search** (this page): retrieves passages from ingested documents for document-based Q&A.
- **[Knowledge System](Knowledge-System.md)**: stores user-specific facts and preferences learned across conversations.

## How Retrieval Works

Documents are embedded and indexed before they can be queried (`intfloat/e5-large` is the default embedding model in `model_bootstrap_data.py`). `rag_search` queries loaded and indexed documents; documents must be loaded or indexed first.

## Service API, HTTP Routes, and Tools

### HTTP Indexing Routes

Mounted under `/api/v1/llm` (`services/src/airunner_services/api/routes/llm_rag_routes.py`):

- `POST /api/v1/llm/rag/index`
- `POST /api/v1/llm/rag/reindex`
- `POST /api/v1/llm/rag/index/cancel`
- `GET /api/v1/llm/rag/index/status`

### LLM Tools

Defined in `services/src/airunner_services/llm/tools/rag_tools.py`:

- `rag_search`: search loaded documents for relevant passages.
- `search_knowledge_base_documents`: search registered knowledge-base document names and paths.
- `save_to_knowledge_base`: save a document to the knowledge base.

### Service Interface

`services/src/airunner_services/llm/rag_service.py` exposes:

- `load_file_into_rag(file_path)`: load a file into the RAG index.
- `load_html_into_rag(html)`: load an HTML string into the index.
- `load_bytes_into_rag(...)`: load raw document bytes into the index.
- `ensure_indexed_files(file_paths)`: ensure the given files are indexed.
- `index_all_documents()`: index all active documents.
- `search(query, k=3)`: return up to `k` matching chunks.
- `reload_rag()`, `clear_rag_documents()`, `unload_rag()`: lifecycle controls.

## Troubleshooting

If `rag_search` returns no matches:

- Verify the target documents are loaded and indexed (`GET /api/v1/llm/rag/index/status`).
- Split oversized documents or reduce the active document count if indexing is slow.
- Check daemon logs for embedding model loading or extraction errors.

## See Also

- [Knowledge System](Knowledge-System.md) - Daily markdown user memory
- [Tools](Tools.md) - LLM tool reference
- [AI Runner Manual](AI-Runner-Manual.md) - HTTP API reference
