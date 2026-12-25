# AI Browser Agent

A full-stack autonomous web agent that executes natural-language tasks in a real browser. Powered by **FastAPI**, **Playwright (Firefox)**, and **Google Gemini API** function calling, with a **React + TypeScript** dashboard streaming live browser screenshots and step-by-step execution logs over WebSockets.

## Features

- **Autonomous browser execution:** Converts natural-language tasks into step-by-step browser actions using Gemini tool calling (`navigate`, `click`, `fill`, `press`, `scroll`, `wait`, `extract_text`, `screenshot`, `go_back`, `finish`).
- **Live browser view:** Streams base64 JPEG screenshots from the active Playwright session to the frontend over WebSockets.
- **Step-by-step activity log:** Displays each action, URL, input, thought, and result in real time.
- **Human-in-the-loop pause & resume:** Detects verification challenge pages and pauses execution using `asyncio.Event` so the user can complete verification manually and click **Resume**.
- **Output validation (`validate_finish_result`):** Checks task completion against extracted page content, rejects generic search-engine footer/homepage links, and prevents finishing while a verification challenge is active.
- **Execution history & persistence:** Stores tasks, runs, and individual steps in SQLAlchemy (`Task`, `Execution`, `ExecutionStep`) using SQLite by default (PostgreSQL-ready via `psycopg2-binary`).
- **Task cancellation:** Tracks active orchestrator sessions so running tasks can be cancelled cleanly.
- **Prompt safety rule:** System prompt instructs the agent to treat webpage content as untrusted data.

## Tech Stack

**Backend**
- Python, FastAPI, Uvicorn
- Playwright (async Firefox automation)
- Google Gemini API (`google-genai`, `google-generativeai`)
- WebSockets
- SQLAlchemy, Alembic, SQLite (PostgreSQL-ready)
- Pydantic / Pydantic Settings, BeautifulSoup4

**Frontend**
- React 18, TypeScript, Vite
- Tailwind CSS
- Lucide React

## Project Structure

```text
AI-Browser-Agent/
├── backend/
│   ├── app/
│   │   ├── agent/
│   │   │   └── orchestrator.py       # Agent loop, pause/resume, finish validation
│   │   ├── api/
│   │   │   ├── routes.py             # Task REST & WebSocket endpoints
│   │   │   ├── tasks.py
│   │   │   ├── ws.py                 # WebSocket connection manager
│   │   │   └── websocket_manager.py
│   │   ├── browser/
│   │   │   └── playwright_manager.py # Async Playwright Firefox wrapper
│   │   ├── core/
│   │   │   └── config.py             # Environment settings
│   │   ├── database/
│   │   │   └── session.py            # SQLAlchemy engine & session
│   │   ├── llm/
│   │   │   └── gemini_service.py     # System prompt & Gemini tool declarations
│   │   ├── models/
│   │   │   └── task.py               # Task, Execution, ExecutionStep models
│   │   ├── schemas/
│   │   │   └── task.py               # Pydantic schemas
│   │   └── main.py                   # FastAPI entrypoint
│   ├── alembic.ini
│   ├── requirements.txt
│   └── test_agent.py
└── frontend/
    ├── src/
    │   ├── api/client.ts
    │   ├── components/
    │   │   ├── AgentActivity.tsx
    │   │   ├── FinalResult.tsx
    │   │   ├── Header.tsx
    │   │   ├── LiveBrowser.tsx
    │   │   ├── TaskHistory.tsx
    │   │   └── TaskInput.tsx
    │   ├── App.tsx
    │   └── types.ts
    ├── package.json
    └── vite.config.ts
```

## Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+
- A Google Gemini API key

### 1. Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
playwright install firefox
```

Copy `.env.example` to `.env` and set your environment variables:

```env
GEMINI_API_KEY=your_gemini_api_key_here
DATABASE_URL=sqlite:///./browser_agent.db
MAX_AGENT_STEPS=30
HEADLESS=false
```

Start the backend server:

```bash
uvicorn app.main:app --reload
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

### 3. Run the Sample Agent Script (Optional)

```bash
cd backend
python test_agent.py
```

## How It Works

1. The user submits a natural-language task from the React UI.
2. FastAPI creates a `Task` record and starts `AgentOrchestrator` asynchronously.
3. On each step (up to `MAX_AGENT_STEPS`), `PlaywrightManager` captures page state (URL, title, visible interactive elements, text) and a JPEG screenshot.
4. `GeminiService` chooses the next tool call.
5. Results and live screenshots are stored in the database and streamed to the UI over WebSockets.
6. If a challenge page is detected, execution pauses and notifies the user until they complete verification and resume.
7. When `finish` is called, `validate_finish_result` verifies the output before marking the task completed.

## Notes

- Make sure never to commit your real `.env` file or API keys.
- You can optionally switch `HEADLESS=true` when running on a server without a display.
