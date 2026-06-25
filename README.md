# Butterfly AI Chatbot

A Flask-based chatbot UI that uses OpenAI's API. This project includes a simple front-end, chat modes, and a backend endpoint for streaming GPT responses.

## Setup

1. Create a Python virtual environment.

```bash
python -m venv venv
venv\Scripts\activate
```

2. Install dependencies.

```bash
pip install -r requirements.txt
```

3. Create a `.env` file with your OpenAI API key.

```env
OPENAI_API_KEY=your_api_key_here
```

4. Run the app.

```bash
python app.py
```

5. Open http://127.0.0.1:5000 in your browser.

## Files

- `app.py` — Flask app and chat endpoint
- `templates/index.html` — Front-end chat UI
- `static/style.css` — Visual styling and animations
- `static/script.js` — Client-side chat behavior
- `.env` — Local environment variables (not committed)

## Notes

- Keep your `OPENAI_API_KEY` secret.
- This repository is intended for deployment or local testing.
