# KrushiMitra — Local Smart Farming Assistant

A college-project starter application built without external APIs or cloud AI services.

## What works
- React + TypeScript + Vite frontend
- FastAPI backend
- SQLite database initialization (local user accounts and saved reports)
- Local email/password register + login screen with PBKDF2 password hashing
- Local rule-based crop recommendations
- Profit/loss calculator
- Irrigation guidance from user-entered values (not live weather)
- Soil-care guidance from questionnaire inputs
- Local keyword-based farmer FAQ assistant
- English / Hindi / Marathi interface language switch (core UI labels)
- Local health-check endpoint
- API-free runtime: frontend calls only your local FastAPI server

## Important limitations
- Disease image upload is available, and an offline training script is included. A trained disease classifier is **not bundled**; the UI reports this honestly until you provide labelled data and train a local model. See `docs/DISEASE_MODEL.md`.
- A photo cannot reliably determine soil pH, NPK, fertility, or moisture percentage. The soil tool uses user-entered observations.
- Weather is not fetched live. Enter current conditions yourself.
- Authentication is intended for a local college demo only. The API is not hardened for public deployment; do not expose it to the internet without adding server-side authorization, stronger secret management, rate limits, and security review.
- "No external API" does not mean "no internet ever": installing packages may require internet once. After dependencies are installed, application features use local code/data.

## Requirements
- Python 3.10+
- Node.js 18+
- npm

## Run on Windows

### 1. Start backend
Open PowerShell in the project folder:

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend runs at `http://127.0.0.1:8000`.
Local API documentation: `http://127.0.0.1:8000/docs`.

### 2. Start frontend
Open a second PowerShell window:

```powershell
cd frontend
npm install
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173`.

## Run on macOS/Linux

Backend:
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Frontend:
```bash
cd frontend
npm install
npm run dev
```

## Project structure
- `frontend/` React interface
- `backend/app/main.py` local FastAPI endpoints
- `backend/app/data.py` local crop and FAQ datasets
- `backend/app/db.py` SQLite database initialization
- `backend/tests/` basic tests
- `docs/` design and model notes

## Authentication
Register or log in from the opening screen. Passwords are stored as salted PBKDF2 hashes in the local SQLite database. This is a college-demo implementation, not production-grade security; API endpoints are not fully protected by authentication yet.

## Tests
Backend:
```bash
cd backend
pip install -r requirements.txt
pytest
```

Frontend build:
```bash
cd frontend
npm install
npm run build
```

## Local disease-model training
See `docs/DISEASE_MODEL.md` for the dataset folder structure and the optional TensorFlow training command. A trained model is not bundled. Do not claim disease recognition is working until a compatible, licensed model is installed and inference is tested. The current app intentionally shows a clear "model not installed" state.

## Data disclaimer
Recommendations are educational examples, not a substitute for local agricultural extension services, soil tests, weather observations, or product labels. Crop suitability varies by district, variety, sowing date, rainfall, and management.
