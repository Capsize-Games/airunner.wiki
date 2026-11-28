# Integrating Pygame with AI Runner

The Pygame integration described in this page is retired. The `PygameManager`, `PygameWidget`, and `PygameWindow` classes, the `src/airunner/pygame_example` samples, and the `API(main_window_class=...)` embedding approach depended on the Qt desktop GUI (PySide6 `QMainWindow`, `QTimer`, window mixins), which has been removed. There is no Pygame, PySide6 window, or `PygameManager` code in the current headless service, and no repository-local Pygame example.

This repository now ships a headless daemon with a FastAPI service. Consumers such as airunnerweb and other applications use its HTTP/WebSocket API; the health endpoint is `GET /health` and the service is bound to loopback by default.

## How a Pygame game uses AI Runner today

Run AI Runner as a service and talk to it over HTTP/WebSocket from your Pygame process. Verified routes include:

- `POST /api/v1/llm/stream` — stream LLM responses (optionally with a `request_id` for cancellation).
- `POST /api/v1/daemon/runtimes/llm/cancel` — cancel an active LLM stream by `request_id`.
- `POST /api/v1/tts/synthesize` — synthesize text to speech.

Your game loop calls these endpoints (for example with `requests` or an async HTTP client), renders the responses with Pygame directly, and calls `pygame.quit()` on exit. There is no AI Runner window to embed and no `send_llm_request` / `LLMResponse` callback to implement inside the game: the daemon entry point is `airunner-headless`, which binds to loopback unless `AIRUNNER_API_KEY` is set for a non-loopback bind.
