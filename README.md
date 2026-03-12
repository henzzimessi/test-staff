# Outstaff (Flask + Tailwind)

A Flask-based web app with Tailwind CSS assets.

## Requirements

- Python 3.12+
- Node.js 18+ (for Tailwind build)

## Setup

### 1) Create and activate a virtual environment

**Windows (PowerShell):**

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2) Install Python dependencies

```
pip install -r requirements.txt
```

### 3) Install Node dependencies

```
npm install
```

## Build CSS (Tailwind)

```
npm run build:css
```

For watch mode:

```
npm run watch:css
```

## Run the app

The app uses a SQLite database. If you’re on Windows, the database path can be sensitive to relative paths. Use an absolute path for `DATABASE_URL` to avoid `sqlite3.OperationalError: unable to open database file`.

**PowerShell (recommended):**

```
$env:DATABASE_URL="sqlite:///E:/Test/OnlineCode(Hutility)/instance/outstaff.db"
python wsgi.py
```

Then open:

- http://127.0.0.1:5000

## Environment variables

This project reads configuration from `.env`:

- `SECRET_KEY`
- `SECURITY_PASSWORD_SALT`
- `DATABASE_URL`
- `MAIL_SENDER`

> Tip: If you move the project folder, update `DATABASE_URL` to the new absolute path.

## Project structure

```
app/            Flask application package
assets/         Tailwind source CSS
app/static/     Built CSS and static assets
app/templates/  Jinja templates
instance/       SQLite database and instance data
wsgi.py         App entry point
```
