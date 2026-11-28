# LLM Tools

AI Runner provides LLM tools that let the model interact with external services, manage knowledge, search the web, and perform local operations. Tools are registered through the service's own `ToolRegistry` (not LangChain's `StructuredTool`).

## Overview

Tools are Python functions registered with the `@tool` decorator from `airunner_services.llm.core.tool_registry`. Importing `airunner_services.llm.tools` registers every built-in tool; the registry then routes calls and, by default with `defer_loading=True`, keeps most tools out of the initial prompt context to be discovered on demand via the `search_tools` tool.

Built-in tool modules live in `services/src/airunner_services/llm/tools/` (`author_tools`, `companion_memory_tools`, `conversation_tools`, `generation_tools`, `image_tools`, `knowledge_tools`, `math_tools`, `mood_tools`, `qa_tools`, `rag_tools`, `reasoning_tools`, `research_rag_tools`, `research_validation_tools`, `system_tools`, `user_data_tools`, `tool_search_tool`), plus web tools in `services/src/airunner_services/tools/web_tools.py` and workflow tools in `services/src/airunner_services/llm/agents/workflow_tools.py`. Long-running project tools register from `airunner_services.llm.long_running.tools`.

## Tool categories

Tools are organized by `ToolCategory` in `tool_registry.py`. Current categories include:

- Mode-specific: `AUTHOR`, `CODE`, `RESEARCH`, `QA`
- Cross-mode: `CHAT`, `IMAGE`, `SYSTEM`, `FILE`, `MATH`, `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`
- Legacy (kept for backward compatibility): `SEARCH`, `RAG`, `USER`

## Built-in tools by area

### Web search and scraping

| Tool | Description |
|---|---|
| `search_web` | Search the web via DuckDuckGo (`tools/web_tools.py`). |
| `search_news` | Search recent news via DuckDuckGo news search (`tools/web_tools.py`). |
| `scrape_website` | Fetch and extract content from a URL (`tools/web_tools.py`). |
| `intelligent_crawl` | Crawl pages with LLM guidance (`llm/tools/intelligent_crawl_tool.py`). |

Search providers live in `tools/search_providers/`: `DuckDuckGoProvider` (web and news search) and `ArxivProvider` (arXiv academic papers). There is no Google Custom Search, Wikipedia, NewsAPI, StackExchange, GitHub, or OpenLibrary tool in the current codebase.

**Example:**
```
User: "What's the latest news about AI?"
AI: [calls search_news(query="artificial intelligence news")]
```

### Knowledge and RAG

| Tool | Description |
|---|---|
| `record_knowledge` | Save a fact to the knowledge base. |
| `recall_knowledge` | Recall stored knowledge. |
| `read_knowledge_file` | Read a knowledge file. |
| `update_knowledge` | Update stored knowledge. |
| `delete_knowledge` | Delete stored knowledge. |
| `list_knowledge_files` | List knowledge files. |
| `rag_search` | Search indexed documents. |
| `search_knowledge_base_documents` | Search knowledge base documents. |
| `save_to_knowledge_base` | Save content to the knowledge base. |
| `search_document_chunks` | Search indexed document chunks. |

### System and utility

| Tool | Description |
|---|---|
| `get_current_datetime` | Get current date and time. |
| `list_directory` | List files in a directory. |
| `read_file` | Read a file. |
| `write_file` | Write a file. |
| `quit_application` | Stop the application. |
| `toggle_tts` | Enable/disable text-to-speech. |

There is no `get_weather` or `calculate` tool. Weather is provided as a `WeatherMixin` prompt helper for the agent manager (Open-Meteo based, via the `llm_weather` extra), not as a registered tool. Math is provided by `sympy_compute`, `numpy_compute`, and `python_compute` (`llm/tools/math_tools.py`).

### Conversation, mood, and generation

| Tool | Description |
|---|---|
| `clear_chat_history` | Clear chat history (not `clear_conversation`). |
| `get_conversation_summary` | Summarize the conversation. |
| `load_conversation` | Load a conversation. |
| `update_mood` | Update the AI's mood state. |
| `generate_direct_response` | Generate a direct text response. |
| `generate_description` | Generate a description. |
| `categorize` | Categorize text. |

### Image tools

| Tool | Description |
|---|---|
| `generate_image` | Generate an image from a text prompt. Adapts to the currently selected image generator's capabilities (`llm/tools/image_tools.py`). |
| `set_image_dimensions` | Set image dimensions. |
| `clear_canvas` | Clear the canvas. |
| `open_image` | Open an image. |
| `get_image_model_info` | Read image model information. |

There is no `describe_image` tool.

## Web content extraction

`WebContentExtractor` (`tools/web_content_extractor.py`) fetches, extracts, cleans, caches, and summarizes main content from web pages. It uses Scrapy, Twisted, Trafilatura, and Sumy for extraction and summarization.

```python
from airunner_services.tools.web_content_extractor import WebContentExtractor

# Fetch and extract main content from a URL
text = WebContentExtractor.fetch_and_extract("https://example.com/article")
```

Note the API: `fetch_and_extract(url, use_cache=True)` fetches by URL. `extract(content)` takes already-fetched HTML content as a string and returns extracted text; it does not take a URL and there is no `main_text` attribute. Use `fetch_and_extract_with_metadata(url)` for text plus metadata.

There is no `AggregatedSearchTool`; multi-source search described under that name does not exist in the codebase.

## Tool registration

Use the `@tool` decorator from the current import path:

```python
from airunner_services.llm.core.tool_registry import ToolCategory, tool

@tool(
    name="my_custom_tool",
    category=ToolCategory.RESEARCH,
    description="Does something useful",
    keywords=["custom", "useful"],
    defer_loading=False,
    requires_api=False,
)
def my_custom_tool(param1: str, param2: int = 10) -> str:
    """Tool docstring used for LLM guidance."""
    return f"Result: {param1}, {param2}"
```

The decorator accepts `name`, `category`, `description`, `return_direct`, `requires_agent`, `requires_api`, `defer_loading`, `keywords`, `allowed_callers`, and `input_examples`. `defer_loading` defaults to `True`; set it to `False` for tools that should always be in the initial context.

There is no `execute_code` tool that runs LLM-generated Python to orchestrate other tools.

## Configuration

### Installing search dependencies

The `search` extra provides the web search runtime dependencies (`ddgs`, `aiohttp`, Scrapy, Twisted, Trafilatura):

```bash
pip install "airunner-services[search]"
```

### API keys

No `GOOGLE_API_KEY`, `GOOGLE_CSE_ID`, `NEWS_API_KEY`, or `OPENWEATHER_API_KEY` configuration appears in the current tool code. Web search uses DuckDuckGo without an API key; arXiv uses its public API via `ArxivProvider`.

## See Also

- [Tool-Agent-System](Tool-Agent-System.md) - Complete tool/agent architecture
- [Knowledge System](Knowledge-System.md) - Long-term memory
- [RAG Search](Rag-Search.md) - Document search
- [Architecture](Architecture.md) - System design
