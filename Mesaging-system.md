# Messaging System

> **Scope note:** AI Runner is a headless daemon. The Qt desktop
> application and desktop storefront are retired; there is no GUI process
> on the consumer side. Consumers reach the service over HTTP/WebSocket
> APIs. This page covers messaging *inside* the daemon and between the
> daemon and its runtimes.

## In-process signals

Internal components communicate through a singleton `SignalMediator`
(`services/src/airunner_services/utils/application/signal_mediator.py`):

- `SignalMediator.register(code, slot_function)` subscribes a callback to
  a signal key.
- `SignalMediator.emit_signal(code, data)` publishes one payload to all
  subscribers.
- `SignalMediator.unregister(code, slot_function)` removes one
  subscription.

Components use `MediatorMixin`
(`services/src/airunner_services/utils/application/mediator_mixin.py`)
to get a mediator, register the handlers listed in `signal_handlers`, and
unregister them on teardown:

```python
from airunner_services.utils.application.mediator_mixin import MediatorMixin

class MyService(MediatorMixin):
    @property
    def signal_handlers(self):
        return {
            "some_signal": self._on_some_signal,
        }
```

The mixin accepts an optional `message_backend` argument but **ignores
it** (`del message_backend`); the mediator is always the in-process
`SignalMediator`. References to a `PySide6` signal backend, a RabbitMQ
fallback, an `AIRUNNER_MESSAGE_BACKEND` environment variable, and
`messaging/backends/` modules describe the retired desktop-era design
and do not exist in the current code:

- `grep -rn AIRUNNER_MESSAGE_BACKEND` over `services/src` finds no
  matches.
- There is no `services/src/airunner_services/components/messaging/`
  package, no `rabbitmq_backend.py`, and no pluggable backend
  instantiation in the mediator mixin.

## Transport between daemon and runtimes

Cross-boundary communication uses versioned in-process envelopes, not
signals:

- `RequestEnvelope` / `ResponseEnvelope` / `ErrorEnvelope`
  (`services/src/airunner_services/ipc/messages.py`) carry `request_id`,
  runtime/action identifiers, payload, and metadata between the daemon
  and runtime clients. Payloads are size-capped; oversize envelopes are
  rejected at the transport boundary.
- The FastAPI service (`services/src/airunner_services/api/routes/`)
  exposes HTTP and WebSocket endpoints for external consumers. LLM
  generation, streaming, model management, conversations, art, TTS, STT,
  and knowledge routes are split across route modules in that package.

## Extending internals

To add an internal signal, register a handler through `MediatorMixin`
(or `SignalMediator` directly) using a new signal key. There is no
backend interface to implement; if a future deployment needs an
external broker, that would be new work, not a configuration override.

## Related Documentation

- [[Architecture]] - Daemon, API, and runtime layout
- [[Tool-Agent-System]] - Tools and expert agents over the API surface
- [[Auto-Mode-Tool-Classification]] - Per-request tool selection
