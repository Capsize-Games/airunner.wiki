[This page has moved](https://github.com/Capsize-Games/airunner/wiki/Modules#text-to-speech)

## Text-to-Speech Features

TTS is served by the headless daemon over HTTP/WebSocket; there is no desktop voice UI.

### Supported Backends

- **espeak** (`TTSModel.ESPEAK`): The runnable headless backend. Synthesis uses the bounded eSpeak NG CLI renderer (`services/src/airunner_services/runtimes/espeak_cli_renderer.py`).
- **OpenVoice** (`TTSModel.OPENVOICE`): Deferred from this release. Requests that select OpenVoice return `503 tts_backend_unavailable` (`services/src/airunner_services/runtimes/tts_capabilities.py`). The `linux-release` profile also omits the TTS vendor extras (`tts-python-core` instead of `tts-python`).

SpeechT5 is not a supported backend; it does not appear in `TTSModel`.

### HTTP API

- `POST /api/v1/tts/synthesize` accepts `text`, `model_type`, `voice`, and `speed` (a WAV response).
- `GET /api/v1/tts/voices?model_type=Espeak` reads the voice IDs from the installed eSpeak executable.
- The eSpeak renderer accepts speeds from `0.5` through `4.0` (`1.0` maps to eSpeak rate `100`). An unknown voice or model type returns `422`; an unavailable catalog or executable returns `503`; a synthesis timeout returns `504`.

See `services/README.md` and `services/src/airunner_services/api/routes/tts.py`.

### Model Registry

The model registry contains Bark (`suno/bark`) text-to-speech metadata (`services/src/airunner_services/model_management/model_registry.py`). It is registry metadata; the selectable TTS backends remain the `TTSModel` values above.

### Advanced Settings

- **Voice selection**: Choose a voice ID from the `GET /api/v1/tts/voices` catalog.
- **Speed**: Set `speed` on the synthesize request (eSpeak range `0.5`-`4.0`).
- **Model selection**: Select the backend with `model_type` (`Espeak`; `OpenVoice` is deferred).
