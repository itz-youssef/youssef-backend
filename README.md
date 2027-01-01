# Portfolio AI Assistant | Flask & Gemini API

A small Flask API powering a portfolio-oriented assistant. The server passes user questions and a career-specific system instruction to Gemini and returns generated answers as JSON.

## What it implements

- GET `/` provides a simple health/status response.
- POST `/chat` accepts a JSON object with a `message` field and returns `reply`.
- Google GenAI SDK uses the configured Gemini 2.0 Flash model; API credentials are loaded from the environment.
- Flask-CORS enables requests from a separate frontend.

## Source layout

- [`bot.py`](bot.py) — Flask routes, model configuration and service startup.
- [`requirements.txt`](requirements.txt) — Python dependencies.

## Getting started

Install the dependencies, set your own API key and run:

```bash
pip install -r requirements.txt
export GEMINI_API_KEY='your-key'
python bot.py
```

```bash
curl -X POST http://localhost:5000/chat -H 'Content-Type: application/json' -d '{"message":"What projects has Youssef built?"}'
```

Model/API availability depends on your Google account; never commit the key.

## Scope and limitations

Prototype with prompt-based scope, not fine-tuning or RAG. It does not include rate limiting, authentication or robust error handling; restrict CORS and add safeguards before public deployment.
