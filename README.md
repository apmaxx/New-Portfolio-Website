# Minimal Portfolio (Flask + HTML/CSS)

This is a small portfolio starter built with Flask. It contains a single route that serves a static HTML template and a CSS stylesheet.

## Files

- `app.py` — Flask application with one route (`/`).
- `templates/index.html` — The portfolio page (hero, about, projects, contact).
- `static/style.css` — Simple responsive styling.
- `requirements.txt` — Python dependencies.

## Quick start (Windows PowerShell)

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Run the app:

```powershell
$env:FLASK_APP = 'app.py'; python -m flask run --host=0.0.0.0 --port=5000
```

Open http://127.0.0.1:5000 in your browser.

## Customization

- Replace the sample project cards in `templates/index.html` with your real projects.
- Update the contact email in the contact section.
- Add images under `static/` and reference them from the template.

If you want, I can add routing for individual project pages, a small admin form, or deploy instructions (GitHub Pages via static export, or Heroku/Gunicorn+NGINX).