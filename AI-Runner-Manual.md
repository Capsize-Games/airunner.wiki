# General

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

# LLM

## Chatbots

### Mood / personality

### Weather

Weather is an experimental feature that makes use of the [Open-Meteo API](https://open-meteo.com/).

To enable, set your zipcode in `AI Runner Preferences > User Settings > Zipcode`

![image](https://github.com/user-attachments/assets/1d05e062-f759-4076-bde7-6d700becf20f)

And check the `Use Datetime` option under `AI Runner Preferences > Chatbot`

![image](https://github.com/user-attachments/assets/52204c57-0b80-4c72-9887-1577bed1c039)

After setting 

## RAG

## Text-to-speech

## Speech-to-text

---

# Art

## Supported file types

- Safetensors

## Supported Model versions

- Stable Diffusion 1.5
- SDXL / SDXL Turbo / SDXL Lightning

## Supported Model types

- Text-to-image
- Image-to-image
- Inpaint / Outpaint
- Controlnet
- LoRA
- Embeddings

## Where to get models

By default AI Runner comes with no Stable Diffusion models. You must acquire those on your own.

## Where to place art models

`[AI Runner path]/art/models/[VERSION]/[PIPELINE]`

Example:

```bash
~/airunner/art/models/SDXL/txt2img/some_ai_art_model.safetensors
```

By default the AI Runner Stable Diffusion settings interface will update available models and your newly downloaded model will show in the dropdown.

---

## LoRA

## Embeddings