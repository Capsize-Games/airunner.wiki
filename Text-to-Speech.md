# Text-to-Speech

Text-to-speech (TTS) runs inside the headless daemon and is exposed over HTTP and WebSocket.

## Supported Backends

Selectable backends are defined by `TTSModel` in `airunner_common.contract_enums`:

- **eSpeak** (`TTSModel.ESPEAK`, value `"Espeak"`): the active headless backend. Synthesis runs through the bounded eSpeak NG CLI renderer (`services/src/airunner_services/runtimes/espeak_cli_renderer.py`).
- **OpenVoice** (`TTSModel.OPENVOICE`, value `"OpenVoice"`): deferred from the `linux-release` profile (which selects `tts-python-core` without `airunner-tts-vendor`). Requests that select OpenVoice return `503` (`tts_backend_unavailable`; see `services/src/airunner_services/runtimes/tts_capabilities.py`).

SpeechT5 is not a supported backend and does not appear in `TTSModel`.

## HTTP and WebSocket API

Routes are mounted under `/api/v1/tts` (`services/src/airunner_services/api/routes/tts.py` and `tts_ws.py`):

- `POST /api/v1/tts/synthesize`: accepts `text`, `model_type`, `voice`, and `speed`, returning WAV audio.
- `GET /api/v1/tts/voices`: lists available voice IDs. Pass `?model_type=Espeak` to query the installed eSpeak executable without starting a playback worker; omitting `model_type` reads metadata from an already-ready runtime.
- `GET /api/v1/tts/models`: lists TTS model metadata.
- `WS /api/v1/tts/ws`: WebSocket TTS endpoint.

Example synthesis request:

```bash
curl -sS -X POST http://127.0.0.1:8080/api/v1/tts/synthesize \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello.","model_type":"Espeak","voice":"en-us","speed":1.0}' \
  --output hello.wav
```

### Parameters and Status Codes

- **Speed**: the shared HTTP schema accepts `0.25` through `4.0`, and the eSpeak renderer accepts `0.5` through `4.0` (`1.0` maps to eSpeak rate `100`). Values below `0.5` for eSpeak return `422`.
- **Validation and errors**: unknown voices or model types return `422`; an unavailable executable, voice catalog, or deferred OpenVoice backend returns `503`; synthesis timeouts return `504`.

## Model Registry

`ModelRegistry` (`services/src/airunner_services/model_management/model_registry.py`) includes metadata for Bark (`suno/bark`), but selectable runtime backends remain the `TTSModel` values above.

## See Also

- [Modules](Modules.md) - Service module overview
- [Settings](Settings.md) - TTS environment variables
- [AI Runner Manual](AI-Runner-Manual.md) - Operator API reference
