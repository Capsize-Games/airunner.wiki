# UwU Chat — Safety Architecture

> **Status:** Design reference, corrected 2026-11-28 to match the current
> codebase. Sections 1–3 describe intent. Sections 4–8 describe the
> content-safety system that actually ships in `services/`. Anything
> about `llm-guard`, a per-message pre-flight filter, base64 keyword
> files, injected `HARD_RULES`, or a `server/` tree referred to an older
> design and has been removed because none of it exists in the current
> code.

## 1. Goals and Non-Goals

### Goals

- Block prompts that request prohibited content before generation runs,
  and withhold generated images that fail the policy check.
- Keep the roleplay experience immersive: denials use one generic,
  content-free message and never echo the checked text.
- Fail closed in enforce mode: missing policy data or a missing image
  evaluator denies generation instead of letting it through.

### Non-Goals

- General toxicity filtering. Hateful or villainous characters are a
  product choice, not a safety-layer block.
- Chat-message moderation of the kind the old pre-flight design
  described (per-message crisis intercepts, in-character deflects,
  llm-guard scanners). The current system has no such per-message chat
  filter; see Section 4 for what exists.

## 2. Legal Rationale

UwU Chat is an entertainment platform for adults with user-generated AI
characters. The risks below are real and motivate the controls that do
exist in this codebase; the ToS view of these risks is in
[UwuChat-Terms-of-Service](UwuChat-Terms-of-Service.md).

| Risk | Source | Mitigation present in code |
|---|---|---|
| Prohibited content reaches generation | Responsible-launch requirement | Hash matcher behind `AIRUNNER_CONTENT_POLICY_MODE=enforce` (§ 4) |
| Generated image violates policy | Responsible-launch requirement | Output image gate with a mandatory evaluator (§ 6) |
| Platform liability for generated content | Evolving Section 230 case law | Generic denials; no checked text is logged or returned |
| State companion-chatbot disclosure laws (NY, CA) | Disclosure requirements | Policy-level: see ToS doc (not a daemon control) |

## 3. Platform Mode

UwU Chat is RP-only at the product level: every character is a roleplay
persona defined by the persisted `Chatbot` model
(`services/src/airunner_services/database/models/chatbot.py`), which
stores a system instruction and guardrails prompt per character with
defaults from `airunner-common` settings. There is no separate
"assistant mode" toggle in the service code. Prompt assembly lives in
`services/src/airunner_services/llm/managers/mixins/system_prompt_text.py`
(`STYLE_GUIDELINES`) and related mixins; no `HARD_RULES` constant is
injected into every system prompt.

## 4. The Safety System That Ships

The implementation lives in
`services/src/airunner_services/content_safety/` plus the thin
application layer `services/src/airunner_services/content_safety_gate.py`.
There is no `llm/safety/` package, no pre-flight filter, and no
`PromptInjectionV2` / ONNX scanner path.

### Layer 1 — Mode switch

`services/src/airunner_services/content_safety/config.py`

- `AIRUNNER_CONTENT_POLICY_MODE` accepts exactly `disabled` (default) or
  `enforce`. Any other value raises
  `ContentPolicyConfigurationError` and service startup rejects the
  configuration.
- `disabled`: every gate returns allowed without loading policy data.
- `enforce`: the hash matcher runs first and denies on missing, empty,
  or invalid policy data; only a clean hash check proceeds to the
  optional layers below.

### Layer 2 — Hash matcher (the primary gate)

`services/src/airunner_services/content_safety/matcher.py`
and `policy_data.py`

- The repository never stores prohibited terms. It stores only SHA-256
  hashes of normalized token n-grams in `data/policy_terms.dat`
  (artifact format `airunner-policy-data/1`), generated out of band.
- Normalization (`normalize_tokens`, v1): Unicode NFKC, case-fold, NFKD
  with combining-mark removal, non-alphanumeric replaced with spaces,
  and runs of three or more identical characters collapsed to two.
  Matching also hashes a de-obfuscated variant of each token (digit and
  symbol folding, e.g. `4` to `a`) and 1-, 2-, and 3-gram windows.
- `check_prompt_fields()` reports the first blocking field with a
  generic reason (`prohibited_content`); with no usable policy set it
  denies with `policy_unavailable` before inspecting any field.
- Nothing in this layer logs, returns, or surfaces the checked text or a
  matched term: only booleans, counts, field names, and generic reason
  codes leave these functions.

### Layer 3 — Semantic judge (optional, default off)

`services/src/airunner_services/content_safety/semantic.py`

- Enabled only when `AIRUNNER_CONTENT_SAFETY_SEMANTIC` is truthy
  (`1`, `true`, `yes`, `on`, case-insensitive). With no judge registered
  it stays inert and allows.
- Bounded at 5 seconds per call on a shared single-worker pool; a
  missing judge, timeout, exception, or unparseable reply all resolve
  to allowed. This layer can only add a block (explicit UNSAFE); it
  never weakens a matcher block.

### Layer 4 — Contextual evaluator (optional, default off)

`services/src/airunner_services/content_safety/qwen_guard.py`
via `semantic.evaluate_fields_contextual()`

- Enabled only when `AIRUNNER_CONTENT_SAFETY_CONTEXTUAL` is truthy. The
  shipped adapter is `Qwen/Qwen3Guard-Gen-0.6B`, loaded with
  `local_files_only=True` (missing cache fails as unavailable, never as
  a download).
- Unlike the semantic layer, this check **fails closed**: only an
  explicit Safe verdict allows. Unsafe, controversial (strict mode),
  missing, empty, and unparseable replies all deny. The adapter caps
  generation at 128 new tokens and 4000 input characters.

### Gate ordering

`content_safety_gate.py`

1. Hash matcher. A match blocks immediately; the semantic judge is never
   called.
2. Semantic layer (best-effort).
3. Contextual layer (fail-closed when enabled).

All generation entry points share the single message
`"Request rejected by content safety policy"`
(`GENERIC_REJECTION_MESSAGE`); unavailable-policy denials surface the
distinct installation error (`GENERIC_POLICY_ERROR_MESSAGE`). The
in-pipeline choke point raises `ContentSafetyDenied`, whose string form
is exactly that message.

Gated text fields are the four prompt fields
(`prompt`, `negative_prompt`, `second_prompt`,
`second_negative_prompt`); `None` and empty values carry nothing to
match. A separate publication gate
(`evaluate_publication_fields()`) applies the same layering to
generated text before it is published or handed to speech.

## 5. Input validation

Verified in code; the earlier length-limit table was not implemented and
has been removed:

- Request models use Pydantic (`pydantic>=2.7,<3.0` in `services/setup.py`),
  and the MCP image server (`docs/mcp-image-generation.md`) validates
  prompt length, dimensions, steps, seed, and job-id shape locally before
  any HTTP side effect; the daemon re-validates.
- No service-level validator enforces the old table (50 / 1500 / 2000 /
  500 character limits), and no null-byte or control-character
  sanitizer exists in `services/`. The one `INJECTION_PATTERNS` list in
  the tree (`services/src/airunner_services/llm/tools/research_validation_tools_helpers/_content_validation.py`)
  is for web-research scraping validation (oversized-content rejection,
  injection-pattern rejection over scraped pages), not chat safety.

## 6. Image output gate

`services/src/airunner_services/content_safety/image_verdict.py`
and `falconsai.py`

- In `enforce` mode every generated-image batch maps to per-image
  verdicts through an injected evaluator. The shipped adapter is
  `Falconsai/nsfw_image_detection` (image-classification pipeline,
  `local_files_only=True`), with a provisional operating point
  (threshold 0.5, band 0.2) pending calibration.
- Fail-closed mapping: missing evaluator, evaluator error, batch-size
  mismatch, or an uncertain score withholds the image. Only an explicit
  release verdict lets an image through. In `disabled` mode the batch
  passes through uninspected.
- The earlier claim that the SD safety-checker boolean path evaluates
  images is false: `image_verdict.py` states explicitly that this path
  is not used by the policy integration.

## 7. Prompt and character safety (current behavior)

- No creation-time moderation pipeline exists in the service. The
  `Chatbot` model has no validators, no length checks, and no scanner
  calls; it persists name, backstory, guardrails, and system-instruction
  fields with shared defaults.
- No `HARD_RULES` block, RP style override, or character-identity
  template is injected in the current code. The style constant that
  exists is the generic `STYLE_GUIDELINES` in
  `llm/managers/mixins/system_prompt_text.py`.
- No crisis pipeline exists: there is no `CRISIS_INTERCEPT` prompt
  block, no `crisis_detected` WebSocket event, and no crisis banner.
  `services/src/airunner_services/api/routes/events.py` provides the
  UwUChat-compatible RPC socket, but it is a transport surface, not a
  safety hook.
- No `server/src/projects/uwuchat/conf/settings.py` overlay exists. The
  `server/` tree is gone; the service package is `services/`.
- `llm-guard` is not a dependency anywhere in `services/setup.py`, and no
  `AIRUNNER_LLM_GUARD_MODEL_PATH` setting is honored. The earlier
  llm-guard section (§ 10 in the old revision), including the
  `~/.local/share/airunner/text/models/llm_guard/` path, is removed.

## 8. What the old design got wrong (for other editors)

Do not restore these without re-verifying against the code:

- `server/` and `services/src/airunner_services/llm/safety/` paths: gone.
- Base64 keyword files (`csam_keywords.py`, `illegal_keywords.py`,
  `selfharm_keywords.py`): never present in this tree; the current
  policy uses hashed n-grams, not keyword lists.
- Pre-flight outcomes (`PASS` / `CRISIS` / `IN_CHARACTER_DEFLECT` /
  `HARD_BLOCK`) and scoring thresholds (0.75, 0.80): no such code exists.
- Latency estimates (10–30 ms ONNX passes, under 50 ms overhead): no
  measurement supports them.
- The `server/requirements.txt` and `server/src/projects/` references:
  both trees are gone; use `services/setup.py`.
