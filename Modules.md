# Modules

AI Runner is a headless daemon and FastAPI service (`services/`). External applications such as `airunnerweb` connect over HTTP and WebSocket. Importable service code lives under `services/src/airunner_services/`.

## LLM

### Chatbots

- **Mood**: analyzes conversation context and sentiment to update chatbot mood across turns.
- **Conversation summary**: summarizes long conversations to preserve context across sessions.
- **Conversation indexing**: indexes past conversations for retrieval through the RAG layer.
- **User data extraction**: records user preferences and facts for personalization.
- **Weather**: injects Open-Meteo weather context into prompts when the `llm_weather` extra is installed, weather prompts are enabled, and a user location is configured.

## RAG

- **Documents**: indexes and retrieves passages from user-supplied documents, including PDF, Markdown, EPUB, and MOBI files. See [RAG Search](Rag-Search.md).
- **Knowledge files**: indexes daily markdown knowledge files alongside document corpora. See [Knowledge System](Knowledge-System.md).
- **Conversations**: indexes past conversations for context continuity.

## Text-to-Speech

- **eSpeak** (`TTSModel.ESPEAK`): active headless backend using the bounded eSpeak NG CLI renderer. Accepts speeds from `0.5` through `4.0` (`1.0` maps to eSpeak rate `100`) and returns WAV audio via `POST /api/v1/tts/synthesize` with voice discovery at `GET /api/v1/tts/voices?model_type=Espeak`.
- **OpenVoice** (`TTSModel.OPENVOICE`): deferred from the `linux-release` profile (`tts-python-core` omits `airunner-tts-vendor`) and returns `503` when requested over HTTP. SpeechT5 is not a supported backend.

See [Text-to-Speech](Text-to-Speech.md).

## Speech-to-Text

- **Whisper**: transcription uses the `whisper.cpp` sidecar runtime managed by the daemon runtime registry. Settings are stored in `services/src/airunner_services/database/models/whisper_settings.py`, and the default STT model is `Systran/faster-distil-whisper-large-v3` (`ggml-large-v3.bin`).

## Art

- **Z-Image Turbo**: the built-in local image-generation runtime under `services/src/airunner_services/art/managers/zimage/` (`Tongyi-MAI/Z-Image-Turbo`). Model loading goes through the hardware-aware resource manager (`services/src/airunner_services/model_management/`).
- **Providers**: `POST /api/v1/art/generate` selects `"local"` (default) or `"muse"` (Meta image API) per request, with no silent fallback between providers. See [Image Generation](Stable-Diffusion.md) and `docs/art-providers.md` in the main repository.
- SDXL, ControlNet, and art LoRA pipelines are not supported.

## Image Processing

- **Filters**: the service seeds image-filter metadata and emits filter signals for consumers to render. See [Filters](Filters.md).
