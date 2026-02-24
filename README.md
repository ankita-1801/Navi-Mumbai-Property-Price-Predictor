# Navi Mumbai Property Valuation (FastAPI + Next.js)

This repository contains a production-ready ML web app for predicting Navi Mumbai residential property prices.

Structure
- `backend/` — FastAPI application, model training and artifacts
- `frontend/` — Next.js user interface

Quick local run (backend)

1. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
pip install -r backend/requirements.txt
```

2. Train model (if you want to re-create `model.pkl`):

```bash
python backend/app/model/train_model.py
```

3. Run the API locally:

```bash
# from repository root
uvicorn pravah-template.backend.app.main:app --reload --port 8000
```

Frontend (local)

1. Install and run:

```bash
cd pravah-template/frontend
npm install
npm run dev
```

Deployment

- Backend: Render (or Docker). If using Render, you can deploy the `backend/` folder as a Python service. Set the environment variable `ALLOWED_ORIGINS` to the Vercel frontend URL (or `*` during testing).
- Frontend: Vercel. Set `NEXT_PUBLIC_API_URL` to your backend URL (e.g. `https://your-render-service.onrender.com`).

Environment variables

- `ALLOWED_ORIGINS` — Comma-separated list of allowed origins for CORS (backend). Example: `https://my-site.vercel.app`
- `NEXT_PUBLIC_API_URL` — Full URL of backend API used by Next.js frontend.

Notes

- The backend loads model artifacts on startup and exposes `/predict/real-estate` and `/predict` endpoints.
- The project follows structured logging and configuration to aid production deployments.