# Expense Tracker System

This is a Flask-based expense tracking system with admin and user dashboards, authentication, and reporting features.

## Features
- User signup & login
- Admin password reset
- Expense tracking
- Dashboard analytics
- Mobile-responsive UI

## How to Run Locally
1. (Recommended) Create and activate a virtual environment.
2. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
3. (Optional) configure stronger secrets:
   ```powershell
   set FLASK_SECRET_KEY="change-me"
   set MASTER_ADMIN_PASSWORD="choose-strong"
   ```
4. Start the server:
   ```bash
   python app.py
   ```
5. Visit http://127.0.0.1:5000 and sign up. Any signup using the master admin password becomes an admin.

## Environment Variables
- `FLASK_SECRET_KEY` – session signing key (required in production)
- `MASTER_ADMIN_PASSWORD` – password that promotes signups/login to admin
- `EXPENSE_DB` – path to the SQLite DB (defaults to `expense.db`). When using persistent disks in the cloud, point this to the mounted path (e.g. `/var/lib/expense-data/expense.db`).

## Deploying to Render (recommended)
This repo ships with a `Procfile` and `render.yaml`, so Render can provision and deploy automatically.

1. Push this folder to GitHub/GitLab (skip `expense.db`; it is ignored via `.gitignore`).
2. In https://render.com click **New + → Blueprint** and pick your repo. Render will read `render.yaml` and create a web service.
3. After the blueprint imports, go to the service → **Environment** tab and add:
   - `FLASK_SECRET_KEY` – long random string.
   - `MASTER_ADMIN_PASSWORD` – the admin password you want live.
   - (Optional) `EXPENSE_DB` if you change the disk mount path.
4. The blueprint provisions a 1 GB persistent disk mounted at `/var/lib/expense-data`. The app stores `expense.db` there so it survives restarts.
5. Click **Deploy**. Render will install dependencies, run `gunicorn app:app`, and give you a public HTTPS URL.

### Redeploys / updates
Push new commits to the default branch and Render redeploys automatically. To force a rebuild, use **Manual Deploy → Clear build cache & deploy** in the service dashboard.

## Alternative Hosts
You can also host on Railway, Fly.io, Azure App Service, etc. Make sure to:
- Install `requirements.txt`
- Run `gunicorn app:app` (or `python app.py` behind a process manager)
- Provide the environment variables listed above
- Mount persistent storage for `expense.db`, or migrate to a managed database (Postgres/MySQL) if you need horizontal scaling
