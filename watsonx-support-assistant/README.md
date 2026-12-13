# watsonx-support-assistant

A small Flask chat app for customer inquiries. You pick Llama, Granite or Mistral, and the model on IBM watsonx.ai returns a JSON answer with a summary, a sentiment score, a suggested response and a recommended next step.

| File | What it is |
|---|---|
| `app.py` | Flask server with the `/generate` endpoint |
| `model.py` | LangChain setup, prompt templates and JSON parsing |
| `templates/index.html` | Chat page |
| `llm_test.py` | Standalone one-question test of a Granite model |

The app also expects `config.py`, `static/styles.css` and `static/script.js`, which are not in this folder yet.
