# LLM Tools

AI Runner provides LLM tools for web search, document retrieval, knowledge storage, math, file operations, image generation, and workflow tracking. Tools register through the service's decorator-based `ToolRegistry` (`services/src/airunner_services/llm/core/tool_registry.py`).

## Overview

Importing `airunner_services.llm.tools` registers built-in tool modules (`author_tools`, `companion_memory_tools`, `conversation_tools`, `generation_tools`, `image_tools`, `knowledge_tools`, `math_tools`, `mood_tools`, `qa_tools`, `rag_tools`, `reasoning_tools`, `research_rag_tools`, `research_validation_tools`, `system_tools`, `user_data_tools`), web tools (`services/src/airunner_services/tools/web_tools.py`), and long-running project tools (`airunner_services.llm.long_running.tools`). Workflow tools live in `services/src/airunner_services/llm/agents/workflow_tools.py`, and tool discovery lives in `services/src/airunner_services/llm/tools/tool_search_tool.py`.

Most tools default to `defer_loading=True` so they stay out of the initial prompt until discovered via `search_tools`. When binding tools for LangChain/LangGraph execution, `ToolManager._get_tool_by_name()` (`services/src/airunner_services/llm/tool_manager.py`) wraps each registry entry through `_wrap_tool_with_dependencies()` and attaches `.name`, `.description`, `.return_direct`, and `.category`.

## Tool Categories

`ToolCategory` values in `services/src/airunner_services/llm/core/tool_registry.py`:

- **Task-oriented**: `AUTHOR`, `CODE`, `RESEARCH`, `QA`
- **Cross-mode**: `CHAT`, `IMAGE`, `SYSTEM`, `FILE`, `MATH`, `CONVERSATION`, `MOOD`, `ANALYSIS`, `WORKFLOW`, `GENERATION`, `PROJECT`, `KNOWLEDGE`
- **Legacy (still routed)**: `SEARCH`, `RAG`, `USER`

## Built-in Tools by Area

### Web Search and Scraping

| Tool | Description |
|---|---|
| `search_web` | Search the web via DuckDuckGo (`tools/web_tools.py`) |
| `search_news` | Search recent news via DuckDuckGo (`tools/web_tools.py`) |
| `scrape_website` | Fetch and extract main content from a URL (`tools/web_tools.py`) |
| `intelligent_crawl` | Crawl pages with LLM guidance (`llm/tools/intelligent_crawl_tool.py`) |

Search providers live in `services/src/airunner_services/tools/search_providers/`: `DuckDuckGoProvider` (web and news, no API key required) and `ArxivProvider` (arXiv public API).

### Knowledge, Companion Memory, and RAG

| Tool | Description |
|---|---|
| `record_knowledge`, `recall_knowledge` | Store and search daily markdown user facts (`knowledge_tools.py`) |
| `read_knowledge_file`, `update_knowledge`, `delete_knowledge`, `list_knowledge_files` | Manage daily knowledge files (`knowledge_tools.py`) |
| `store_user_data`, `get_user_data` | Store and retrieve user profile data (`user_data_tools.py`) |
| `record_companion_fact`, `recall_companion_facts`, `update_companion_fact`, `retract_companion_fact`, `recall_companion_turns` | Scoped companion memory operations (`companion_memory_tools.py`) |
| `rag_search`, `search_knowledge_base_documents`, `save_to_knowledge_base` | Search and manage indexed RAG documents (`rag_tools.py`) |
| `search_document_chunks`, `update_research_summary`, `get_research_summary` | Research chunk retrieval and summaries (`research_rag_tools.py`) |

### Math and Reasoning

| Tool | Description |
|---|---|
| `sympy_compute` | Symbolic algebra and calculus (`math_tools.py`) |
| `numpy_compute` | Numerical array computation (`math_tools.py`) |
| `python_compute` | Sandboxed Python calculation (`math_tools.py`) |
| `polya_reasoning`, `chain_of_thought` | Structured reasoning helpers (`reasoning_tools.py`) |

### System, Files, and Discovery

| Tool | Description |
|---|---|
| `get_current_datetime` | Return current date and time (`system_tools.py`) |
| `list_directory`, `read_file`, `write_file` | Path-validated file operations (`system_tools.py`) |
| `quit_application`, `toggle_tts` | Service control actions (`system_tools.py`) |
| `search_tools`, `list_available_tools` | Discover deferred and registered tools (`tool_search_tool.py`) |

Weather context is injected through `WeatherMixin` (Open-Meteo, `llm_weather` extra) rather than a registered tool.

### Conversation, Mood, Writing, QA, and Generation

| Tool | Description |
|---|---|
| `clear_chat_history`, `get_conversation_summary`, `load_conversation` | Conversation controls (`conversation_tools.py`) |
| `update_mood` | Update chatbot mood state (`mood_tools.py`) |
| `generate_direct_response`, `generate_description`, `categorize` | Direct text generation and classification (`generation_tools.py`) |
| `improve_writing`, `check_grammar`, `find_synonyms`, `analyze_writing_style` | Writing tools (`author_tools.py`) |
| `verify_answer`, `score_answer_confidence`, `extract_answer_from_context`, `generate_clarifying_questions`, `rank_answer_candidates`, `identify_answer_type` | Question-answering helpers (`qa_tools.py`) |

### Image Tools

| Tool | Description |
|---|---|
| `generate_image` | Generate an image from a text prompt, adapting to the active generator's capabilities (`image_tools.py`) |
| `set_image_dimensions` | Set target image width and height |
| `clear_canvas`, `open_image`, `get_image_model_info` | Image state and model metadata actions |

## Web Content Extraction

`WebContentExtractor` (`services/src/airunner_services/tools/web_content_extractor.py`) fetches, extracts, cleans, caches, and summarizes web pages using Scrapy, Twisted, Trafilatura, and Sumy:

```python
from airunner_services.tools.web_content_extractor import WebContentExtractor

# Fetch a URL and return extracted text
text = WebContentExtractor.fetch_and_extract("https://example.com/article")

# Fetch with metadata
result = WebContentExtractor.fetch_and_extract_with_metadata(
    "https://example.com/article"
)
```

`WebContentExtractor.extract(content)` accepts an already-fetched HTML string and returns extracted text.

## Registering a Custom Tool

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

Supported decorator arguments: `name`, `category`, `description`, `return_direct`, `requires_agent`, `requires_api`, `defer_loading` (default `True`), `keywords`, `allowed_callers`, and `input_examples`.

## Search Dependencies

The `search` extra in `services/setup.py` supplies `ddgs`, `aiohttp`, `google-api-python-client`, `scrapy`, `Twisted`, and `trafilatura`:

```bash
uv pip install -e "./services[search]"
```

Built-in web search (`DuckDuckGoProvider`) and paper lookup (`ArxivProvider`) require no API keys.

## See Also

- [Tool & Agent System](Tool-Agent-System.md) - Tool registry, workflow state, and agent architecture
- [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md) - Per-request category selection
- [Extensions](Extensions.md) - Registering external tools
- [Knowledge System](Knowledge-System.md) - Long-term user memory
- [RAG Search](Rag-Search.md) - Document retrieval
- [Architecture](Architecture.md) - System design
