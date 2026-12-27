# Mana Kirana — Digital Credit Ledger

A mobile-friendly web application for a kirana shopkeeper to record customer credit and payments, built with **Flask**, **SQLAlchemy**, and vanilla **HTML/CSS/JavaScript**.

## Features
- Customer list with name and optional mobile number
- Credit and payment entries, including partial payments
- Automatically calculated outstanding balance
- Dashboard totals: outstanding, customer count, credit given, payments received
- Customer-wise transaction history
- Telugu/English interface toggle (main interface labels)
- Browser voice input (where supported) and spoken confirmation
- Actual transaction date/time
- Edit transactions and undo/restore entries
- Flask API + SQL database (SQLite by default, plus MySQL and PostgreSQL support via `DATABASE_URL`)

## Project Structure
- `app.py` — Flask backend, SQLAlchemy models, and REST API routes
- `static/index.html`, `static/style.css`, `static/app.js` — Frontend UI
- `requirements.txt` — Python dependencies including Gunicorn
- `Procfile` — Production process command for hosting platforms
- `render.yaml` — Optional Render Blueprint configuration
- `.env.example` — Environment variable template
- `.gitignore` — Excludes `venv/`, `.env`, local `.db` files, and cache files

## Local Setup (Windows / VS Code)

1. Install Python 3.10 or newer.
2. Open this folder in VS Code and run:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

3. Open `http://127.0.0.1:5000` in Chrome.

The default database is `mana_kirana.db` (SQLite), created automatically.

### Using MySQL Locally
1. Create a database:
```sql
CREATE DATABASE mana_kirana CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```
2. Set `DATABASE_URL` in your `.env` file (copied from `.env.example`) or shell:
```powershell
$env:DATABASE_URL="mysql+pymysql://YOUR_USER:YOUR_PASSWORD@localhost/mana_kirana?charset=utf8mb4"
python app.py
```

## Deploy to GitHub + Render

1. Push this project to a new GitHub repository (do **not** commit `venv/`, `.env`, or `*.db`).
2. Sign in to [Render](https://render.com/) and click **New + → Web Service**.
3. Connect your GitHub repository.
4. Use these settings (auto-detected if using `render.yaml`):
   - **Environment:** Python
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
   - **Health Check Path:** `/api/health`
5. Add Environment Variables:
   - `SECRET_KEY`: a strong random string
   - `FLASK_DEBUG`: `false`
   - `DATABASE_URL`: your persistent database URL (see below)
6. Click **Create Web Service**.

## Database Persistence on Render
Render's free filesystem is **ephemeral**, meaning a local SQLite file is reset on every deploy or restart. For persistent data:
- **Recommended:** Create a managed **PostgreSQL** database on Render (or an external **MySQL** database) and set its connection URL as `DATABASE_URL`.
- **Alternative (Paid Disk):** Attach a Render Persistent Disk mounted at `/var/data` and set `DATABASE_URL=sqlite:////var/data/mana_kirana.db`.

## API Overview
- `GET /api/health`
- `GET /api/summary`
- `GET /api/customers?q=`
- `POST /api/customers`
- `GET /api/customers/<id>/transactions`
- `POST /api/transactions`
- `PATCH /api/transactions/<id>`
- `POST /api/transactions/<id>/undo`
