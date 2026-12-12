# Vatlas

**A personal AI assistant built with Python.**

Vatlas is a desktop AI assistant designed to help with coding, general questions, and everyday tasks. It combines cloud-based AI with a local language model fallback, persistent memory, and optional screen-text recognition.

## Features

- **AI Chat:** Uses OpenAI GPT-OSS-120B through the Groq API.
- **Local Model Fallback:** Uses Qwen2.5 Coder 7B through MLX when the cloud model is unavailable.
- **Persistent Memory:** Saves conversation history and long-term summaries locally.
- **Screen Reading:** Can capture the screen and extract visible text using Apple's Vision framework.
- **Streaming Responses:** Displays responses as they are generated.
- **Desktop Interface:** Built with Python and Tkinter.
- **Code Copying:** Allows users to copy code from responses.

## How It Works

Vatlas uses two language models:

1. **Primary model:** GPT-OSS-120B, accessed through the Groq API.
2. **Fallback model:** Qwen2.5 Coder 7B, running locally through Apple's MLX framework.

The application normally communicates with the cloud model. If that fails, it attempts to use the local model instead.

Vatlas also stores conversation history and memory in local JSON files.

### Screen Reading

When enabled, Vatlas captures a screenshot and uses Apple's Vision framework to extract text through Optical Character Recognition (OCR).

The extracted text is provided to the AI as context. Vatlas does not send the screenshot itself to the language model.

## Requirements

- macOS
- Python
- Apple Silicon Mac for the MLX local model
- Groq API key
- Internet connection for the cloud model

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd Vatlas
```

Install the required dependencies:

```bash
pip install requests mlx mlx-lm pyobjc-framework-Cocoa pyobjc-framework-Vision
```

Set your Groq API key:

```bash
export GROQ_API_KEY="YOUR_API_KEY"
```

Run Vatlas:

```bash
python3 main.py
```

Replace `main.py` with the actual name of your Python file if it differs.

## Privacy and Data

Vatlas stores conversation memory and summaries locally in JSON files.

When screen reading is enabled, screenshots are captured for text extraction. The application deletes its temporary screenshot after processing.

Users should avoid entering sensitive information into the assistant and should understand that messages sent to the cloud model are processed by the external API provider.

## Limitations

- The primary model requires an internet connection.
- The local fallback requires compatible Apple Silicon hardware.
- Screen reading uses OCR and cannot directly understand images, diagrams, or visual layouts.
- AI-generated responses may contain mistakes.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

**Developer:** Murad  
**Project:** Vatlas
