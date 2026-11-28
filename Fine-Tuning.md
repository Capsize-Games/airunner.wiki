# Fine-Tuning (removed)

Fine-tuning has been removed from AI Runner. There is no fine-tuning UI, training widget, training presets, or LoRA/PEFT training code in the current headless service.

Current code state:

- No training mixin, training widget, or training preset modules under `services/src/`.
- `FineTunedModel` is an empty compatibility stub (`services/src/airunner_services/database/models/fine_tuned_model.py`); the `fine_tuned_models`, `lora`, and `embeddings` tables and adapter columns were dropped by migration `0f8b4e43d1c2` (`services/src/airunner_services/database/alembic/versions/0f8b4e43d1c2_remove_retired_adapter_schema.py`).
- Art LoRA support left with the SDXL removal (release issue #2249; see `services/tests/test_release_2249_sdxl_removed.py`).

## What To Use Instead

- For facts and documents, use [Rag-Search](Rag-Search.md) (document retrieval) and [Knowledge-System](Knowledge-System.md) (stored user facts).
- Personality, style, and response-format changes must be handled in prompts or consumer application logic, not by fine-tuning this service.

If LoRA fine-tuning is reintroduced, document the new API or tool surface here rather than the retired desktop UI.
