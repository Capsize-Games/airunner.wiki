# 👽 LLM

## 🤖 Chatbots

### Mood
Chatbots analyze conversations to determine their mood based on context, personality, and user sentiment. This is achieved using a mood engine and prompts. The mood can shift dynamically during interactions, reflecting the tone and content of the conversation.

### Conversation summary
Conversations are summarized into concise overviews using a summary engine. These summaries help maintain context across sessions and provide a quick reference for past interactions.

### Conversation indexing
Conversations are indexed for efficient retrieval and analysis. This indexing is part of the Retrieval-Augmented Generation (RAG) system, enabling chatbots to reference past conversations and provide more informed responses.

### User data extraction
Chatbots extract relevant user information from conversations, such as preferences, interests, and other metadata. This data is used to personalize interactions and improve the chatbot's understanding of the user.

### Weather
Chatbots can integrate weather data into conversations using the Open-Meteo API. This feature requires the user to enable weather prompts and set their location in the settings. The chatbot can provide real-time weather updates and incorporate weather context into its responses.

## 📄 RAG

### Documents
The RAG system allows chatbots to retrieve and reference information from user-provided documents. This feature supports various file formats, including PDF, Markdown, and EPUB.

### News
Chatbots can access and summarize news articles using the RAG system. This enables them to provide up-to-date information and contextually relevant responses.

### Conversations
The RAG system indexes past conversations, allowing chatbots to reference them for context and continuity in ongoing interactions.

# 📃➡️💬 Text-to-Speech

## espeak
The eSpeak engine provides lightweight and fast text-to-speech capabilities. It supports multiple languages and is suitable for systems with limited resources. Users can adjust pitch, speed, and volume to customize the voice output.

## SpeechT5
SpeechT5 is a more advanced text-to-speech model that offers high-quality voice synthesis. It supports a wide range of languages and accents, making it ideal for applications requiring natural-sounding speech. Users can fine-tune the model for specific use cases.

## Experimental

### OpenVoice
[OpenVoice](https://github.com/myshell-ai/OpenVoice) is an opensource voice cloning and text-to-speech inference library that matches or exceeds similar state-of-the-art models.

In order to use this experimental voice feature, follow these steps ([see OpenVoice usage guide for more details](https://github.com/myshell-ai/OpenVoice/blob/main/docs/USAGE.md))

#### Directory structure

The instructions will assume the following directory structure. *You should only deviate from this structure if you know what you're doing.*

```plaintext
~/Projects
├── airunner
├── OpenVoice
└── venv
```

1. Obtain a voice recording and store it as an MP3 file (record your own or [take one from here for now](https://research.myshell.ai/open-voice))
1. Set environment variables. Add these to `.env` in your `airunner` root directory:
   ```plaintext
   AIRUNNER_ENABLE_OPEN_VOICE=1
   AIRUNNER_TTS_SPEAKER_RECORDING_PATH=some_file.mp3  # change to absolute path to your MP3 file from step 1
   ```
   
1. Clone openvoice to your projects directory `git clone https://github.com/myshell-ai/OpenVoice.git`
1. Change into openvoice directory `cd OpenVoice`
1. Ensure you have your Python `venv` activated
1. Install OpenVoice 2 requirements 
   ```bash
   pip install -e .
   pip install git+https://github.com/myshell-ai/MeloTTS.git
   python -m unidic download
   ```
1. Change back to airunner root directory `cd ../../../`
1. Install airunner requirements again (OpenVoice overwrites some things we needed, this fixes it)
   **Linux**
   ```bash
   pip install -e .[all_dev]
   pip install -U timm
   ```
   **Windows**
   ```bash
   pip install -e .[windows]
   pip install -U timm
   ```
1. Download [V1](https://myshell-public-repo-host.s3.amazonaws.com/openvoice/checkpoints_1226.zip) and [V2](https://myshell-public-repo-host.s3.amazonaws.com/openvoice/checkpoints_v2_0417.zip) checkpoints and unzip
1. Place checkpoints in your `airunner` folder
   ```plaintext
   ~/airunner/text/models/tts/openvoice/
   ├── checkpoints
   └── checkpoints_v2
   ```
![image](https://github.com/user-attachments/assets/e3fb03d8-80ae-4782-abdc-a6139afcc998)


# 💬➡️📃 Speech-to-Text

## Whisper
Whisper is an advanced speech-to-text model developed by OpenAI. It supports multiple languages and can transcribe audio with high accuracy. Whisper is particularly effective for noisy environments and long-form audio transcription. Users can configure the model for real-time or batch processing.

# 🎨 Art

## Stable Diffusion

### Supported models
AI Runner supports multiple versions of Stable Diffusion, including SD 1.5, SDXL 1.0, and SDXL Turbo. These models enable high-quality image generation with varying levels of detail and complexity.

### Text-to-Image
The text-to-image feature allows users to generate images based on textual descriptions. Users can specify prompts, adjust parameters like resolution and style, and generate unique visuals.

### Image-to-Image
Image-to-image generation enables users to transform existing images into new ones. This feature supports style transfer, image enhancement, and creative modifications.

### Inpaint / Outpaint
Inpainting allows users to edit specific parts of an image while preserving the surrounding context. Outpainting extends the boundaries of an image, generating new content that blends seamlessly with the original.

### Controlnet
ControlNet provides advanced control over image generation by incorporating additional input data, such as sketches or segmentation maps. This feature is ideal for precise and guided image creation.

### Prompt weighting
Prompt weighting allows users to emphasize or de-emphasize specific parts of a prompt. This feature gives users finer control over the generated output, enabling more targeted and creative results.

#### Prompt bridge
The prompt bridge feature connects multiple prompts, allowing users to combine ideas and generate complex, multi-faceted images.

# 🖼️ Image Processing

## Filters
AI Runner includes a comprehensive set of image filters for enhancing and transforming images. These filters range from basic adjustments to complex effects. See the [Filters documentation](Filters.md) for detailed information on available filters and their usage.