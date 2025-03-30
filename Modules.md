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

## SpeechT5

## Experimental

### OpenVoice

[OpenVoice](https://github.com/myshell-ai/OpenVoice) is an opensource voice cloning and text-to-speech inference library that matches or exceeds similar state-of-the-art models.

In order to use this experimental voice feature, follow these steps

1. Obtain a voice recording and store it as an MP3 file
2. [Set environment variables](https://github.com/Capsize-Games/airunner/wiki/Settings#openvoice-settings)
3. Follow OpenVoice [installation instructions](https://github.com/myshell-ai/OpenVoice/blob/main/docs/USAGE.md#openvoice-v2) (including for v2)

Checkpoints must go in your `airunner` folder

```plaintext
~/airunner/text/models/tts/openvoice/
├── checkpoints
└── checkpoints_v2
```

# 💬➡️📃 Speech-to-Text

## Whisper

# 🎨 Art

## Stable Diffusion

### Supported models

### Text-to-Image

### Image-to-Image

### Inpaint / Outpaint

### Controlnet

### Prompt weighting

#### Prompt bridge