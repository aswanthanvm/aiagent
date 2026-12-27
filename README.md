CinePulse Agent

AI Agent Hackathon 2026 - Conducted by Cosmicraft Labs
Team: warclash
Developer: Aswanthan VM


What It Does Most movie chatbots just guess titles. CinePulse Agent acts as a real autonomous agent that checks your city, budget, and preferred screen format (like IMAX or Dolby Atmos), fixes conflicts on its own, and builds a verified watchlist.

How the Agent Loop Works
1. Plan: Reads your mood, language, city, format, and budget.

2. Call Tools:
   
 fetch_releases_and_buzz: Finds matching movies, ratings, and ticket prices.
  
 check_conflicts_and_formats: Checks if your chosen format exists in your city.

3. Verify and Auto-Retry: If your format is unavailable (for example, requesting IMAX in Cuddalore), the agent catches the conflict, logs a RETRY, and switches to the next-best local format (Dolby Atmos or 2D).

4. Output (rank_and_build_plan): Gives you a Top Pick, a Backup Pick, total cost, and a live step-by-step trace of every decision.

Key Features
- Live Agent Trace: Shows every step (PLAN, TOOL_CALL, OBSERVATION, RETRY, FINAL) with speed (ms) and JSON data.

- One-Click Demo Presets: Test real edge cases instantly, including "Solo IMAX Check (Triggers Auto-Retry)".

- Zero-Crash Demo Mode: Uses Gemini 2.5 Flash tool-calling with a built-in local dataset (releases.json) fallback so live demos never fail.

Project Structure
cinepulse-agent/
  README.md
  server/
    main.py            (FastAPI backend)
    agent.py           (Agent loop and auto-retry logic)
    tools.py           (3 cinema tools)
    data/releases.json (Movie and theater dataset)
    requirements.txt
  web/
    src/App.tsx        (React UI and Live Agent Trace)

Quick Setup

1. Run Backend
cd server
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

2. Run Frontend
cd web
npm install
npm run dev
Open http://localhost:5173 and click any preset to see the agent in action.

Credits
Built by Aswanthan VM (Team warclash) for AI Agent Hackathon 2026 by Cosmicraft Labs.
