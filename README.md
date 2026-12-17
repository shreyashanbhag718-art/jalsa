# JALSA

AI-Powered Voice-Controlled Music Assistant Using Fuzzy Intelligence.

**Tagline:** Harmonizing Emotions and Music with Fuzzy Intelligence.

## What it does
- Understands mood from natural language (text/voice) or manual selection.
- Runs a real Mamdani fuzzy inference engine (fuzzification, rule evaluation, aggregation, centroid defuzzification).
- Recommends music from a curated catalog based on fuzzy outputs and plays it in-browser.
- Supports voice commands (browser SpeechRecognition + SpeechSynthesis) and a full music player.
- Persists favourites, listening history, mood history, and preferences in SQLite.

## Tech stack
- Frontend: React + Vite, Tailwind CSS, React Router
- Backend: Python FastAPI
- Database: SQLite (persistent, file: `backend/jalsa.db`)
- AI: Custom Mamdani fuzzy inference (`backend/app/fuzzy_engine.py`)
- Voice/Audio: Web Speech API (recognition + synthesis), HTML5 Audio

## Project structure
```
jalsa/
  backend/
    app/
      main.py            # FastAPI app + endpoints
      fuzzy_engine.py    # Mamdani fuzzy inference (real math)
      nlp.py             # natural-language mood extraction
      recommender.py     # fuzzy-to-song matching
      db.py              # SQLite persistence
      schemas.py         # Pydantic models
      data/catalog.py    # song catalog (24 tracks, royalty-free audio URLs)
    requirements.txt
  frontend/
    src/
      api.js             # API client
      context.jsx        # player + app state
      Layout.jsx / components/ pages/
    .env                 # VITE_API_URL
  README.md
```

## Setup & run

### 1) Backend
```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
API: http://127.0.0.1:8000  (docs: http://127.0.0.1:8000/docs)

### 2) Frontend
```bash
cd frontend
npm install
npm run dev
```
App: http://127.0.0.1:5173 (or your LAN IP on phone, e.g. `http://<your-pc-ip>:5173`)

> The frontend reads `VITE_API_URL` from `frontend/.env`. If empty, it uses the current host on port 8000.

## Fuzzy logic (core)
- Inputs: `mood` (7 moods), `intensity` (0-100), `desired_energy` (0-100)
- Membership functions (overlapping): LOW trapezoid (0-20-40), MEDIUM triangle (30-50-70), HIGH trapezoid (60-80-100)
- Mamdani rules (per mood, intensity, desired energy) with MIN for AND, MAX for aggregation
- Defuzzification: centroid over 0-100 universe for `music_energy`, `relaxation`, `uplifting`, `music_intensity`
- Output: recommendation category + suitability score + full calculation trace (memberships, activated rules, aggregated strengths, defuzzified values, explanation)

## REST API
- `POST /api/emotion/analyze` – extract mood/intensity/energy from text
- `POST /api/fuzzy/recommend` – run fuzzy engine + return recommendations
- `POST /api/recommendations/from-text` – analyze + recommend in one call
- `GET /api/songs` / `GET /api/songs/{id}` – catalog
- `GET /api/recommendations` – recommend by query params
- `POST/GET/DELETE /api/favourites` – favourites (persisted)
- `GET/POST /api/history` – listening history (persisted)
- `GET/PUT /api/preferences` – user preferences
- `POST /api/assistant/command` – voice/text command handling
- `GET /api/health`, `GET /api/meta`

## Voice assistant
- Uses browser `SpeechRecognition`/`webkitSpeechRecognition` (mic button) and `speechSynthesis`.
- Wake phrase "Hey Jalsa" is supported in text/recognized commands; continuous wake-word listening depends on browser support (mic-button interaction is the reliable primary method).
- Commands: mood requests, play/pause/resume/next/previous, volume up/down, add to favourites.

## Notes / limitations
- Speech recognition support varies by browser (best in Chrome/Edge). Text input works everywhere.
- Audio uses royalty-free public MP3 sample URLs (Pixabay CDN/picsum for art); playback requires internet access.
- Auth is a simple demo user (id=1) by design.
- Emotion is inferred from text/selected mood (not facial/vocal tone analysis).

## Deployment
- Backend: any Python host (e.g., `uvicorn` behind a reverse proxy). Set CORS/host as needed.
- Frontend: `npm run build` then serve `frontend/dist` (Netlify/Vercel/static host). Set `VITE_API_URL` to the deployed backend URL.
