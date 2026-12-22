---
title: NIVARA
emoji: 🏥
colorFrom: blue
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# NIVARA

A Flask-based hostel health, safety and wellness support prototype. The application includes account registration and email OTP verification, personal check-ins, a speak-up form, a help hub, profile management and an AI buddy interface.

## Local development

```bash
git clone https://github.com/nandkishor-ux/NIVARA.git
cd NIVARA
python -m venv .venv
# Activate the virtual environment for your OS
pip install -r requirements.txt
gunicorn --bind 127.0.0.1:7860 app:app
```

Open http://127.0.0.1:7860. Gunicorn requires a Unix-like environment; use the included Dockerfile on other operating systems.

## Configuration

Set environment variables through your local shell or the hosting platform's secrets manager. Do not commit credentials.

- `MAIL_SERVER`, `MAIL_PORT`, `MAIL_USE_TLS`, `MAIL_USERNAME`, `MAIL_PASSWORD`: email delivery and verification.
- `HF_API_TOKEN`: Hugging Face inference for the AI buddy.

## Project layout

- `app.py` — Flask routes and application configuration
- `models.py` — database models
- `chatbot.py` — AI buddy integration
- `templates/`, `static/` — user interface
- `Dockerfile` — deployment on Hugging Face Spaces (port 7860)

## Limitations

This is a student prototype, not a production health or emergency service. Verify privacy, authorization, data handling and help-hub contact information before any real-world deployment. Use synthetic data for demonstrations. The AI buddy is not a medical professional or an emergency-response system.
