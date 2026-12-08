# Portfolio Hub

A Python web application for publishing and discovering developer portfolios. It explores how a portfolio-sharing service can combine user accounts, file management and community interaction in a single application.

## Features

- User registration, login and individual profile pages
- Portfolio upload, editing, deletion and file downloads
- Portfolio browsing and likes
- Administrator dashboard and access checks

## Technology

Python · Flask · Jinja templates · PostgreSQL (psycopg2) · Werkzeug · HTML/CSS

## Project structure

| Path | Purpose |
| --- | --- |
| `app.py` | Flask application, routes and database access |
| `templates/` | Server-rendered pages |
| `static/` | Frontend assets |
| `uploads/` | Portfolio file storage |
| `requirements.txt` | Python dependencies |

## Local development

```bash
git clone https://github.com/Daniel-code69/Portfolio_hub.git
cd Portfolio_hub
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install Flask==3.1.0 psycopg2-binary==2.9.10
```

Before starting the application, configure a dedicated development PostgreSQL database and a private Flask session secret. Use environment variables for credentials, never commit secrets, and do not use production data for local testing. The current application configuration needs to be reviewed and adapted before running against a new database.

After configuration, start with `python app.py`.

## Project status

Development portfolio project. Production readiness, deployment and automated tests have not been verified. Use sample data when demonstrating the application.

[Developer profile](https://github.com/Daniel-code69)
