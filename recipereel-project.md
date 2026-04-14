# RecipeReel Project

**Type:** Project knowledge  
**Location:** `/Users/BlairDalziel/Documents/Claude/RecipeReel/`

## What It Is
A recipe app with a mobile frontend (Expo/React Native) and a Python backend.

## Structure
```
RecipeReel/
├── backend/          # Python/FastAPI backend
│   ├── main.py
│   ├── .env          # Contains Anthropic API key
│   ├── requirements.txt
│   └── venv/         # Python virtual environment
├── mobile/           # Expo/React Native app
├── SETUP.md
└── Start RecipeReel.command   # Double-click launcher for backend
```

## Starting the Server
Double-click `Start RecipeReel.command` in Finder, or run it from terminal.  
It handles: venv setup, .env validation, IP detection, starts `uvicorn` on port 8000, and auto-opens `http://localhost:8000/docs` in the default browser after a 2-second delay.

## Key URLs (when running)
- Backend API: `http://localhost:8000`
- API Docs: `http://localhost:8000/docs`
- Phone URL: `http://<local-IP>:8000` (phone must be on same Wi-Fi)

## Mobile Config
The Expo app's `.env` must have:
```
EXPO_PUBLIC_API_URL=http://<local-IP>:8000
```

## Notes
- Blair prefers server spinups to run in a separate terminal, not inside the Claude Code/Antigravity session
