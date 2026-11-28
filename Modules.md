# Modules

AI Runner is a headless daemon and FastAPI service (`services/`). There is no Qt desktop GUI and no desktop storefront; other applications (such as airunnerweb) consume the service over HTTP and WebSocket. Importable code lives under `services/src/airunner_services/`.

## LLM

### Chatbots

#### Mood
Chatbots analyze conversations to determine their mood based on context, personality, and user sentiment. A mood engine and prompts drive dynamic mood shifts during interactions.

#### Conversation summary
Conversations are summarized into concise overviews that help maintain context across sessions.

#### Conversation indexing
Conversations are indexed for efficient retrieval as part of the Retrieval-Augmented Generation (RAG) system.

#### User data extraction
Chatbots extract relevant user information from conversations, such as preferences and interests, to personalize interactions.

#### Weather
Chatbots can incorporate weather data (Open-Meteo API) into responses when the user enables weather prompts and sets a location.

## RAG

### Documents
The RAG system retrieves and references information from user-provided documents, including PDF, Markdown, and EPUB formats.

### News
Chatbots can access and summarize news articles through the RAG system.

### Conversations
The RAG system indexes past conversations so chatbots can reference them for context and continuity.

## Text-to-Speech

### eSpeak
The headless TTS path uses the eSpeak NG CLI renderer. Speeds from 0.5 through 4.0 are accepted (1.0 maps to eSpeak rate 100); unknown voices or model types return 422. See `services/README.md` for the `POST /api/v1/tts/synthesize` request shape and `GET /api/v1/tts/voices` voice catalog.

### SpeechT5 and OpenVoice
OpenVoice is unavailable in the current Linux release profile (`linux-release` selects `tts-python-core`, which omits OpenVoice/Melo) and returns `503` when selected through the HTTP API.

## Speech-to-Text

### Whisper
Transcription uses the Whisper runtime (whisper.cpp sidecar, managed through the daemon runtime registry). Configuration lives in the `whisper_settings` model (`services/src/airunner_services/database/models/whisper_settings.py`).

## Art

### Z-Image
The current image-generation runtime is Z-Image, under `services/src/airunner_services/art/managers/zimage/`. Model loading goes through the shared hardware-aware resource manager (`services/src/airunner_services/model_management/`).

### Providers
Art generation selects its provider per request: `"local"` (the default) runs on the host, and `"muse"` calls the Meta image API. There is no silent fallback between providers. See `services/README.md` and `docs/art-providers.md` for the comparison table, privacy and error behavior, and `curl` examples.

> Retired: Stable Diffusion / SDXL, ControlNet, and LoRA GUI pipelines were removed. Do not document SDXL, ControlNet, or the desktop art canvas as current behavior.

## Image Processing

### Filters
Image filters are available for enhancing and transforming generated images. See the [Filters documentation](Filters.md) for details on available filters and their usage.
