# BioTrajectory-Merged

## Merge decisions
- Frontend source of truth: `BioTrajectory-main/frontend`
- Backend foundation: `P1_BioTrajectory-main/backend`
- Ported from BioTrajectory to preserve frontend compatibility: `main.py`, `core/config.py`, Google Meet consultation route/service, translation, readings, nearby-care, triage, disease API, grounded chat/schema/service changes, and supporting services/data.
- Original source ZIPs were not modified.

## Local setup

### Prerequisites
- Node.js 24.12 or newer (the frontend's current Firebase packages declare this engine requirement).
- Python 3.10+ recommended.

### Frontend
```bash
cd frontend
cp .env.example .env
npm ci
npm run dev
```
Set the Firebase values and `VITE_API_BASE_URL=http://127.0.0.1:8000` in `frontend/.env`.

### Backend (new terminal)
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
Configure at minimum the existing Firebase project/service-account settings and `GROQ_API_KEY` in `backend/.env`. Configure Google OAuth, Google Maps, translation, Infermedica, and AWS only if enabling those features. Never put backend secrets in `frontend/.env` or any `VITE_` variable.

## Verification status
- Python source compilation: passed (`python -m compileall`).
- Full backend import/startup: not verified in the build environment because backend packages (starting with `firebase-admin`) are not installed there.
- Frontend dependency install/build: not verified; `npm ci` timed out in the build environment. It also reported that the installed Node 22 runtime is below the Node >=24.12 requirement of the Firebase packages in this frontend.
- This is an integration working copy, not a production-certified release. Verify authentication, API contracts, patient-data isolation, and all clinical workflows before deployment.
