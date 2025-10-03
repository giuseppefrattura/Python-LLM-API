# Python LLM API

A lightweight Python application that exposes a REST API to interact with an LLM powered by [OLLAMA](https://ollama.ai/).

## Features
- Simple REST API built with **FastAPI** (or Flask, depending on your setup)
- Integration with OLLAMA to run and interact with LLMs locally
- Easy to extend with custom endpoints

## Requirements
- Python 3.13+
- OLLAMA installed and running locally → [Installation Guide](https://ollama.ai/download)

## Installation

Clone the repository and install dependencies:

```bash
uv venv
uv pip install -r requirements.txt
