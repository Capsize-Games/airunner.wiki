## AI Runner Settings

This page documents the default settings used by AI Runner. These values can be customized by editing `settings.py` or setting the corresponding environment variables before launching the application.

---

**`DEFAULT_LLM_HF_PATH`**
- **Default:** `w4ffl35/Ministral-8B-Instruct-2410-doublequant`  
- **Description:** Default path to the Hugging Face LLM model.

**`DEFAULT_STT_HF_PATH`**
- **Default:** `openai/whisper-tiny`  
- **Description:** Default Hugging Face model path for speech-to-text (STT).

**`DEFAULT_IMAGE_SYSTEM_PROMPT`**
- **Default:** Long JSON-replacement instruction string  
- **Description:** Prompt used by the image description LLM to transform attribute PLACEHOLDERs based on input JSON.

**`DEFAULT_IMAGE_LLM_GUARDRAILS`**
- **Default:** Safety-focused instructions  
- **Description:** Guardrails to prevent the generation of unsafe, illegal, or offensive image prompts.

**`DEFAULT_RAG_SEARCH_SYSTEM_PROMPT`**
- **Description:** Prompt used to guide the LLM for ebook/document RAG-style search.

**`DEFAULT_APPLICATION_COMMAND_SYSTEM_PROMPT`**
- **Description:** Prompt that lets the LLM interpret user commands and map them to system actions.

**`DEFAULT_UPDATE_MOOD_SYSTEM_PROMPT`**
- **Description:** Prompt used to extract a single emotion from recent conversation history.

**`DEFAULT_SUMMARIZE_CHAT_SYSTEM_PROMPT`**
- **Description:** Prompt for summarizing chat into a single concise sentence.

**`DEFAULT_CHATBOT_SYSTEM_PROMPT`**
- **Description:** Personality-specific prompt used to generate single-sentence dialogue for characters.

**`DEFAULT_CHATBOT_GUARDRAILS_PROMPT`**
- **Description:** Guardrails for chatbot responses to ensure ethical, respectful output.

---

## Default File Paths

These are default folders for various types of input/output and model data.

**`BASE_PATH`**
- **Default:** `~/.local/share/airunner`  
- **Description:** Base directory for AI Runner persistent data.

**`DEFAULT_PATH_SETTINGS`**
- **documents_path:** `text/other/documents`
- **ebook_path:** `text/other/ebooks`
- **image_path:** `art/other/images`
- **llama_index_path:** `text/rag/db`
- **webpages_path:** `text/other/webpages`
- **stt_model_path:** `text/models/stt`
- **tts_model_path:** `text/models/tts`

---

## Image Generation Settings

**`PHOTO_REALISTIC_NEGATIVE_PROMPT`**
- **Description:** Used to exclude non-photographic elements when generating photo-style images.

**`ILLUSTRATION_NEGATIVE_PROMPT`**
- **Description:** Used to exclude photo-realistic elements when generating illustrations.

**`SD_DEFAULT_VAE_PATH`**
- **Description:** Optional override path for custom VAE when using Stable Diffusion.

**`DEFAULT_SCHEDULER`**
- **Default:** `DPM++ 2M Karras`  
- **Description:** Default image generation scheduler.

**`MIN_NUM_INFERENCE_STEPS_IMG2IMG`**
- **Default:** `3`  
- **Description:** Minimum steps allowed for image-to-image generation.

**`MAX_SEED`**
- **Default:** `4294967295`  
- **Description:** Maximum random seed value used in image generation.

---

## Text-to-Speech (eSpeak) Settings

**`ESPEAK_SETTINGS`**
- **Voices:** `m1`, `m2`, `m3` (Male), `f1`, `f2`, `f3` (Female)  
- **Rate:** Min `-100`, Max `100`, Default `0`
- **Pitch:** Min `-100`, Max `100`, Default `0`
- **Volume:** Min `0`, Max `100`, Default `100`
- **Punctuation Modes:** `none`, `some`, `all`

---

## Scheduler Options

AI Runner supports a wide range of schedulers for controlling image generation behavior:
- Euler
- Euler Ancestral
- LMS
- Heun
- DDIM
- DPM Solver (many variants)
- UniPC
- DEIS
- PNDM

---

## Color & Theme Settings

These values define default colors and theme names.

**`DEFAULT_BRUSH_PRIMARY_COLOR`**
- **Default:** `#99C1F1`

**`DEFAULT_BRUSH_SECONDARY_COLOR`**
- **Default:** `#000000`

**`STATUS_ERROR_COLOR`**
- **Default:** `#ff0000`

**`STATUS_NORMAL_COLOR_LIGHT`**
- **Default:** `#000000`

**`STATUS_NORMAL_COLOR_DARK`**
- **Default:** `#ffffff`

**`DARK_THEME_NAME`**
- **Default:** `dark_theme`

**`LIGHT_THEME_NAME`**
- **Default:** `light_theme`

---

## Shortcuts (Key Bindings)

Each shortcut includes a display name, key binding, description, and the internal signal it triggers.

| Action               | Key          | Description                                  |
|----------------------|--------------|----------------------------------------------|
| Generate Image       | `F1`         | Triggers Stable Diffusion image generation   |
| Brush Tool           | `B`          | Selects the brush tool                       |
| Eraser Tool          | `E`          | Selects the eraser tool                      |
| Move Tool            | `V`          | Selects the move tool                        |
| Select Tool          | `S`          | Selects the selection tool                   |
| Interrupt Process    | `Ctrl+Shift+I`| Interrupts current AI generation task       |
| Navigate to URL      | `Ctrl+Shift+P`| Opens a URL input prompt                    |
| Quit Application     | `Ctrl+Q`     | Quits AI Runner                              |
| Refresh Stylesheet   | `F5`         | Reloads the current stylesheet               |

---

## Miscellaneous

**`BUG_REPORT_LINK`**
- **Description:** GitHub issue link for reporting bugs.

**`VULNERABILITY_REPORT_LINK`**
- **Description:** GitHub security advisory link for reporting vulnerabilities.

**`DISCORD_URL`**
- **Description:** Optional Discord invite URL.

**`SLEEP_TIME_IN_MS`**
- **Default:** `50`  
- **Description:** Delay used in some background processing loops.

**`DB_URL`**
- **Default:** SQLite path in user directory  
- **Description:** Full SQLAlchemy connection string for app database.

---

## LLM Behavior Control

**`AIRUNNER_LLM_AGENT_MAX_FUNCTION_CALLS`**
- **Default:** `5`  
- **Description:** Maximum function calls an agent can perform before stopping.

**`AIRUNNER_LLM_AGENT_UPDATE_MOOD_AFTER_N_TURNS`**
- **Default:** `3`  
- **Description:** Controls how often mood updates happen.

**`AIRUNNER_LLM_AGENT_SUMMARIZE_AFTER_N_TURNS`**
- **Default:** `5`  
- **Description:** Frequency of chat summarization.

**`AIRUNNER_LLM_PERFORM_ANALYSIS`**
- **Default:** `"1"` (True)
- **Description:** Allow mood and sentiment analysis

**`AIRUNNER_LLM_PERFORM_CONVERSATION_SUMMARY`**
- **Default:** `"1"` (True)
- **Description:** Allow conversation summaries.

**`AIRUNNER_LLM_PRINT_SYSTEM_PROMPT`**
- **Default:** `"0"` (False)
- **Description:** Allow conversation summaries.

**`AIRUNNER_LLM_OPENAIROUTER_MODEL`**
- **Default:** `"mistralai/mistral-7b-instruct:free"`
- **Description:** The model path of the OpenRouter model you wish to use.

**`AIRUNNER_LLM_USE_LOCAL`**
- **Default:** `"1"` (True)
- **Description:** Boolean that determines if you want to use an LLM running on your local hardware.

**`AIRUNNER_LLM_USE_OPENROUTER`**
- **Default:** `"0"` (False)
- **Description:** Boolean that determines if you want to use an LLM running on OpenRouter API.

**`AIRUNNER_LLM_OPENROUTER_API_KEY`**
- **Default:** `""`
- **Description:** Your OpenRouter API key (required if `AIRUNNER_LLM_USE_OPENROUTER` is True)

**`AIRUNNER_LLM_USE_OPENAI`**
- **Default:** `"0"` (False)
- **Description:** Boolean that determines if you want to use an LLM runing on OpenAI API.

**`AIRUNNER_LLM_OPENAI_API_KEY`**
- **Default:** `""`
- **Description:** Your OpenAI API key (required if `AIRUNNER_LLM_USE_OPENAI` is True)


---

## Identity

**`AIRUNNER_ORGANIZATION`**
- **Default:** `Capsize LLC`

**`AIRUNNER_APPLICATION_NAME`**
- **Default:** `AI Runner`

**`AIRUNNER_MESSAGE_BACKEND`**
- **Default:** `None`  
- **Description:** Can be used to define a custom message routing backend.

