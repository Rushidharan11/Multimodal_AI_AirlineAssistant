# Multimodal AI – Airline Assistant

This project is a multimodal AI assistant that helps users with airline and travel-related questions.

The project implements a `gr.Blocks` UI using Gradio.

It uses GPT-4o as the base model, `gpt-image-1.5` for image generation, and GPT-4o mini TTS for audio generation. Additionally, the project uses an SQLite3 database for tool calling.

This project demonstrates an agentic workflow.

## Features

- Prompt Engineering
- Tool calling using SQLite
- Multimodal features (Text, Image, Audio)
- Interactive Gradio chat interface

## Tech Stack

- Python
- SQLite3
- LLM - OpenAI (Main: `gpt-4.1-mini`, Image Generation: `gpt-image-1.5`, Audio Generation: `gpt-4o-mini-tts`)
- Gradio

## Demo

🎥 **Project Demo:** [Watch the demo](assets/Project1.mp4)

## Screenshots

![Chat Interface](assets/Multimod.jpg)

## Setup

### Initialize the project

```bash
uv sync
```

> **Note:** Create a `.env` file with your OpenAI API key before running the project.
