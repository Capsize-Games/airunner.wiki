# Messaging System

AI Runner is a headless daemon with HTTP and WebSocket APIs for external consumers. This page covers messaging inside the daemon and between the daemon and its runtimes.

## In-Process Signals

Internal components communicate through a singleton `SignalMediator` (`services/src/airunner_services/utils/application/signal_mediator.py`):

- `SignalMediator.register(code, slot_function)`: subscribe a callback to a signal key.
- `SignalMediator.emit_signal(code, data)`: publish a payload to all subscribers.
- `SignalMediator.unregister(code, slot_function)`: remove a subscription.

Components mix in `MediatorMixin` (`services/src/airunner_services/utils/application/mediator_mixin.py`) to obtain the shared mediator, register handlers declared in `signal_handlers`, and unregister them on teardown:

```python
from airunner_services.utils.application.mediator_mixin import MediatorMixin

class MyService(MediatorMixin):
    @property
    def signal_handlers(self):
        return {
            "some_signal": self._on_some_signal,
        }
```

`MediatorMixin` accepts an optional `message_backend` argument for compatibility but ignores it (`del message_backend`). All in-process signaling runs through `SignalMediator`; there is no external message broker backend (such as RabbitMQ) or `AIRUNNER_MESSAGE_BACKEND` configuration in the service.

## Transport Between Daemon and Runtimes

Communication between the daemon and runtime clients uses versioned envelopes rather than in-process signals:

- `RequestEnvelope`, `ResponseEnvelope`, and `ErrorEnvelope` (`services/src/airunner_services/ipc/messages.py`) carry `request_id`, runtime and action identifiers, payload, and metadata. Payloads are size-capped, and oversized envelopes are rejected at the transport boundary.
- The FastAPI server (`services/src/airunner_services/api/routes/`) exposes HTTP and WebSocket endpoints for external consumers across LLM, art, video, TTS, STT, conversations, downloads, state, and events routes.

## Adding Internal Signals

To add an internal signal, register a handler through `MediatorMixin` (or `SignalMediator` directly) using a `SignalCode` key from `airunner_common.contract_enums`.

## Related Documentation

- [Architecture](Architecture.md) - Daemon, API, and runtime layout
- [Tool & Agent System](Tool-Agent-System.md) - Tools and expert agents
- [Auto Mode Tool Classification](Auto-Mode-Tool-Classification.md) - Per-request tool selection
