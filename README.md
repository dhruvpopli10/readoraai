# VeritasAI

VeritasAI is a news-intelligence application with a FastAPI backend and a React/Vite frontend. It collects articles, analyzes narratives with a LangGraph workflow, and produces credibility, bias, verification, and consensus reports.

## Requirements

- Python 3.14 or newer
- Node.js 20 or newer
- npm

## Local setup

From the project root in PowerShell:

```powershell
py -3.14 -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
Copy-Item .env.example .env
```

The default `.env.example` uses `LLM_PROVIDER=mock`, so the app can run without an AI key. For real analysis, set `LLM_PROVIDER` and the matching provider key in `.env`.

Install and run the frontend in a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Run the backend from the project root:

```powershell
.\\.venv\\Scripts\\python.exe -m uvicorn main:app --reload --port 8000
```

Open http://localhost:5173. The Vite development server proxies `/api` requests to the backend on port 8000.

## Production-style local run

```powershell
cd frontend
npm run build
cd ..
.\\.venv\\Scripts\\python.exe -m uvicorn main:app --port 8000
```

Then open http://localhost:8000.

## Useful checks

```powershell
Invoke-RestMethod http://localhost:8000/health
.\\.venv\\Scripts\\python.exe -c "import main; print('backend import ok')"
cd frontend
npm run build
```

## Configuration

Copy `.env.example` to `.env`. Never commit `.env` or API keys. `CORS_ORIGINS` accepts a comma-separated list of allowed frontend origins.

## Project structure

- `main.py` — FastAPI API and production static-file serving
- `app/agents` — LangGraph analysis workflow and LLM adapters
- `app/tools` — news retrieval and article scraping
- `app/db.py` — SQLite persistence for users, sessions, reports, and analytics
- `frontend/` — React/Vite user interface
