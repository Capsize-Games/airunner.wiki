# UwU Chat Safety Architecture

Sections 1 through 3 describe product intent and legal context for UwU Chat. Sections 4 through 7 describe the content-safety system currently implemented in `services/` and note where planned controls are not yet built.

## 1. Goals and Non-Goals

### Goals

- Block prompts requesting prohibited content before generation runs, and withhold generated images that fail output checks.
- Return a single generic, content-free rejection message without echoing checked text.
- Fail closed in `enforce` mode: missing policy data or unavailable image evaluators deny generation rather than passing it through.

### Non-Goals

- General toxicity filtering for fictional or villainous roleplay characters.
- Per-message crisis interception, in-character deflection, or `llm-guard` pre-flight scanning (none of these are implemented in the service).

## 2. Legal Rationale

UwU Chat is an adult entertainment platform featuring user-generated AI characters. See [UwU Chat Terms of Service](UwuChat-Terms-of-Service.md) for the corresponding legal drafts.

| Risk | Source | Mitigation in current code |
|---|---|---|
| Prohibited content reaches generation | Responsible-launch requirement | Hash matcher behind `AIRUNNER_CONTENT_POLICY_MODE=enforce` (Section 4) |
| Generated image violates policy | Responsible-launch requirement | Output image gate with fail-closed evaluator (Section 6) |
| Liability for generated content | Evolving Section 230 case law | Generic denials; checked text is never logged or returned |
| Companion-chatbot disclosure laws (NY, CA) | State disclosure requirements | Policy and web-client concern (see Terms of Service; not enforced by the daemon) |

## 3. Platform Mode

At the product level, UwU Chat characters are roleplay personas persisted in the `Chatbot` model (`services/src/airunner_services/database/models/chatbot.py`), which stores per-character system instructions and guardrail prompts with defaults from `airunner-common`. There is no separate "assistant mode" switch in the service. System prompt assembly lives in `services/src/airunner_services/llm/managers/mixins/system_prompt_text.py` (`STYLE_GUIDELINES`) and companion mixins; no `HARD_RULES` constant is injected into system prompts.

## 4. Implemented Content Safety System

The content-safety package lives in `services/src/airunner_services/content_safety/`, wrapped by the application choke point in `services/src/airunner_services/content_safety_gate.py`.

### Layer 1: Mode Switch (`content_safety/config.py`)

- `AIRUNNER_CONTENT_POLICY_MODE` accepts `disabled` (default) or `enforce`. Any other value raises `ContentPolicyConfigurationError` and fails startup.
- In `disabled` mode, gates allow requests without loading policy data.
- In `enforce` mode, the hash matcher runs first and denies generation if policy data is missing, empty, or invalid.
- `AIRUNNER_CONTENT_SAFETY_ENFORCE_SIGNED` (`1`/`true`/`yes`/`on` vs `0`/`false`/`no`/`off`) optionally requires a signed bundled policy corpus and trust store.

### Layer 2: Hash Matcher (`content_safety/matcher.py`, `policy_data.py`)

- Prohibited terms are never stored in plaintext in the repository. Only SHA-256 hashes of normalized token n-grams are stored in `data/policy_terms.dat` (artifact format `airunner-policy-data/1`), generated out of band.
- Token normalization (`normalize_tokens`) applies Unicode NFKC, case-folding, NFKD combining-mark removal, non-alphanumeric replacement with spaces, and collapsing runs of three or more identical characters to two. Matching hashes both normalized tokens and de-obfuscated variants (digit/symbol substitutions such as `4` to `a`) across 1-, 2-, and 3-gram windows.
- `check_prompt_fields()` stops at the first blocking field and returns a generic reason (`prohibited_content`), or `policy_unavailable` when no usable policy set is loaded.
- Checked text and matched terms are never logged or returned; only booleans, counts, field names, and generic reason codes leave the matcher.

### Layer 3: Optional Semantic Judge (`content_safety/semantic.py`)

- Off by default; enabled when `AIRUNNER_CONTENT_SAFETY_SEMANTIC` is truthy (`1`, `true`, `yes`, `on`). Without a registered judge, it stays inert and allows.
- Bounded to 5 seconds per call on a shared single-worker pool. Missing judges, timeouts, exceptions, and unparseable responses resolve to allowed. This layer can only add a block (explicit `UNSAFE`); it cannot override a matcher block.

### Layer 4: Optional Contextual Evaluator (`content_safety/qwen_guard.py`)

- Off by default; enabled when `AIRUNNER_CONTENT_SAFETY_CONTEXTUAL` is truthy.
- Uses `Qwen/Qwen3Guard-Gen-0.6B` loaded with `local_files_only=True` (a missing local cache fails as unavailable and does not download).
- Fails closed when enabled: only an explicit Safe verdict allows generation; unsafe, controversial (strict mode), missing, empty, or unparseable verdicts deny. Input is capped at 4000 characters and generation at 128 new tokens.

### Gate Ordering (`content_safety_gate.py`)

1. Hash matcher (a match blocks immediately without calling optional layers).
2. Optional semantic judge (best-effort, additive blocks only).
3. Optional contextual evaluator (fail-closed when enabled).

All generation entry points share `GENERIC_REJECTION_MESSAGE` (`"Request rejected by content safety policy"`) and `GENERIC_POLICY_ERROR_MESSAGE` for unavailable-policy denials. The in-pipeline choke point raises `ContentSafetyDenied`.

Prompt gating inspects `prompt`, `negative_prompt`, `second_prompt`, and `second_negative_prompt`. `evaluate_publication_fields()` applies the same layering to generated text before publication or TTS handoff.

## 5. Input Validation

- API request models use Pydantic (`pydantic>=2.7,<3.0`), and the optional MCP image server (`docs/mcp-image-generation.md`) validates prompt length, dimensions, steps, seed, and job IDs locally before calling the daemon (which re-validates).
- `INJECTION_PATTERNS` in `services/src/airunner_services/llm/tools/research_validation_tools_helpers/_content_validation.py` applies only to scraped web-research content, not chat safety.

## 6. Image Output Gate (`content_safety/image_verdict.py`, `falconsai.py`)

- In `enforce` mode, generated image batches are scored per image by an injected evaluator. The shipped adapter uses `Falconsai/nsfw_image_detection` (`local_files_only=True`) with a provisional operating point (threshold `0.5`, uncertain band `0.2`) pending calibration.
- Mapping is fail-closed: missing evaluators, evaluator errors, batch-size mismatches, or uncertain scores withhold images. Only an explicit release verdict returns an image. In `disabled` mode, batches pass through uninspected.
- The legacy Stable Diffusion boolean safety checker is not used by this policy integration.

## 7. Current Implementation Boundaries

The following product-level features are not implemented in `services/`:

- **Character creation moderation**: `Chatbot` persists name, backstory, guardrails, and system instructions without creation-time scanners or length caps.
- **Crisis interception**: there is no `CRISIS_INTERCEPT` prompt block, no `crisis_detected` WebSocket event, and no crisis banner. `services/src/airunner_services/api/routes/events.py` provides the UwUChat WebSocket RPC transport without safety hooks.
- **Third-party scanner packages**: `llm-guard` is not a dependency in `services/setup.py`, and `AIRUNNER_LLM_GUARD_MODEL_PATH` is not used.
