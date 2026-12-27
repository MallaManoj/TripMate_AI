# ✈️ TripMate AI

**A LangGraph-powered multi-agent travel planner with dynamic Supervisor routing, input Guardrails, Model Context Protocol (MCP) tool servers, PostgreSQL checkpointing, Human-in-the-Loop (HITL) approval, and a FastAPI web UI with PDF export.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.136.3-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1.2.2-1C3C3C)
![MCP](https://img.shields.io/badge/MCP-1.28.1-6E56CF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Checkpointer-4169E1?logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq%20Llama%203.3%2070B-F55036)
![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)

---

## 📖 Overview

**TripMate AI** coordinates a team of specialized AI agents to turn a natural-language travel request into a structured, budget-aware itinerary that pauses for human review before finalizing.

Instead of running every tool on every prompt, a **Supervisor Agent** first validates the request with an **input guardrail**, extracts structured trip constraints, and routes work only to the specialist agents needed for that query. Specialist agents pull live context through **MCP servers** (AviationStack, Tavily, and a custom OpenWeather `FastMCP` server). Before generating the final 7-section plan, the graph uses LangGraph's `interrupt()` backed by **PostgreSQL checkpointing** so the user can approve the draft or request revisions with feedback.

An editable architecture diagram covering the progression of the system (`Part-1: Simple Without MCP`, `Part-2: using MCP`, and `Part-3: with Supervisor Agent + Guardrails + HITL`) is included in [`demo.excalidraw`](./demo.excalidraw).

---

## ✨ Key Features

- **🛡️ Input Guardrails**: Screens incoming prompts to allow travel-related requests (destinations, flights, hotels, weather, budgets, visas, transport, food, packing, itineraries) and block clearly unrelated, harmful, or illegal requests. Fails open on transient JSON parsing errors so valid requests aren't dropped.
- **🧭 Dynamic Supervisor Routing**: Extracts structured trip constraints (`destination`, `origin`, `duration`, `budget`, `travel_style`, `special_preferences`) and selects only the relevant specialist agents while always including `itinerary_agent`. Falls back to the full 5-agent workflow if parsing fails.
- **🔌 Multi-Server MCP Integration**: Connects to three independent MCP servers—remote `streamable_http` (Tavily) and local `stdio` subprocesses (AviationStack via `uvx` and the bundled OpenWeather `FastMCP` server). Each tool lookup targets only the requested server, so one failing integration doesn't crash the others.
- **👤 Human-in-the-Loop (HITL) Approval**: Uses LangGraph `interrupt()` and `Command(resume=...)` to pause execution after drafting the itinerary. Users can either approve the draft for polishing or reject it with revision feedback.
- **💾 Persistent PostgreSQL Checkpointing**: Stores graph state per `thread_id` using `PostgresSaver` so paused workflows survive across requests and can be resumed reliably.
- **🎨 Modern Web Interface**: Responsive dark-mode FastAPI + Jinja2 frontend featuring quick-prompt presets, `Ctrl+Enter` submission, live Supervisor routing badges, Markdown rendering (`marked`), one-click copy, and client-side A4 PDF export (`html2pdf.js`).
- **🛡️ Graceful Fallbacks**: If AviationStack, Tavily, or OpenWeather is unreachable or misconfigured, the corresponding agent degrades gracefully with clearly labeled fallback guidance instead of aborting the whole itinerary.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    User["User Request (Web UI / POST /api/travel)"] --> Sup["supervisor_agent\n(Guardrail + Constraint Extraction + Routing)"]
    Sup -->|"guardrail_allowed = false"| Blocked["guardrail_blocked_agent"]
    Blocked --> End1(("END"))

    Sup -->|"selected agents in order"| F["flight_agent\n(AviationStack MCP)"]
    F --> H["hotel_agent\n(Tavily MCP)"]
    H --> W["weather_agent\n(Custom OpenWeather MCP)"]
    W --> B["budget_agent\n(Cost & Feasibility Analysis)"]
    B --> I["itinerary_agent\n(Draft Plan Synthesis)"]

    Sup -.->|"skips unselected agents"| H
    Sup -.->|"skips unselected agents"| W
    Sup -.->|"skips unselected agents"| B
    Sup -.->|"skips unselected agents"| I

    I --> HITL["human_approval_agent\n(LangGraph interrupt() + PostgresSaver)"]
    HITL -->|"POST /api/travel/approve\nCommand(resume=...)"| Final["final_agent\n(7-Section Final Travel Plan)"]
    Final --> End2(("END"))
```

> **Note:** Routing is strictly ordered (`flight_agent` → `hotel_agent` → `weather_agent` → `budget_agent` → `itinerary_agent`), and any agent omitted by the Supervisor is skipped dynamically via conditional edges.

---

## 🤖 Specialist Agents & MCP Servers

### LangGraph Nodes (`backend.py`)

| Node | Role | Data Source / Tool |
| --- | --- | --- |
| `supervisor` | Runs input guardrail check, extracts `trip_constraints`, selects required agents, and records reasoning | Groq LLM (`llama-3.3-70b-versatile`) |
| `guardrail_blocked` | Returns the refusal reason for blocked requests and terminates the graph | State pass-through |
| `flight_agent` | Recommends departure/arrival airports, airlines, flight duration, estimated airfare range, peak-season warnings, and booking tips | AviationStack MCP (`list_airports`, `list_airlines`) + Groq LLM |
| `hotel_agent` | Searches accommodation options matching the user's travel request (falls back to non-live advice on error) | Tavily MCP (`tavily_search`) |
| `weather_agent` | Extracts destination city and retrieves current weather plus the next 5 three-hour forecast entries | `extract_destination()` + Custom Weather MCP (`get_current_weather`, `get_forecast`) |
| `budget_agent` | Estimates cost categories, flags budget risks, suggests savings, and evaluates overall feasibility | Groq LLM (synthesizes upstream results) |
| `itinerary_agent` | Combines selected specialist outputs into a practical draft itinerary ready for human review | Groq LLM |
| `human_approval` | Pauses execution with `interrupt()` and waits for `{ approved, feedback }` | LangGraph `PostgresSaver` checkpoint |
| `final_agent` | Produces the final formatted 7-section plan, incorporating human feedback when revisions are requested | Groq LLM |

### Final Output Structure

The finalized response is formatted into 7 sections:
1. Trip Summary
2. Flight Information
3. Hotel Suggestions
4. Weather Information
5. Day-by-Day Itinerary
6. Estimated Budget
7. Final Recommendations

### MCP Servers (`mcp_client.py` & `custom_weather_mcp_server.py`)

| Server | Transport | Command / Endpoint | Tools Used |
| --- | --- | --- | --- |
| `tavily` | `streamable_http` | `https://mcp.tavily.com/mcp/?tavilyApiKey=...` | `tavily_search` |
| `aviationstack` | `stdio` | `uvx aviationstack-mcp` | `list_airports`, `list_airlines` |
| `weather` | `stdio` | `<python> custom_weather_mcp_server.py` (`FastMCP`) | `get_current_weather`, `get_forecast` |

---

## 📁 Project Structure

```text
TripMate_AI/
├── app.py                        # FastAPI server, API routes, Pydantic schemas, nest_asyncio setup
├── backend.py                    # LangGraph TravelState, agents, guardrails, routing, PostgresSaver
├── mcp_client.py                 # MultiServerMCPClient config, isolated tool loaders, destination extractor
├── custom_weather_mcp_server.py  # Custom FastMCP stdio server wrapping OpenWeather REST APIs
├── templates/
│   └── index.html                # Main web UI (hero, prompt card, workflow view, HITL review, PDF view)
├── static/
│   ├── script.js                 # API calls, thread persistence (localStorage), markdown & PDF export
│   └── style.css                 # Responsive dark-mode glassmorphism styling & print rules
├── requirements.txt              # Pinned Python dependencies
├── Dockerfile                    # Container image definition (python:3.11-slim)
├── .dockerignore                 # Docker build exclusions
├── .gitignore                    # Git exclusions (.env, venvs, caches, etc.)
├── demo.excalidraw               # Editable architecture diagram (Parts 1–3)
├── LICENSE                       # Apache License 2.0
└── README.md                     # Project documentation
```

---

## 🛠️ Prerequisites

- **Python 3.10+** (Docker image uses Python 3.11)
- **PostgreSQL database** (for LangGraph checkpointing — e.g., Render PostgreSQL, Supabase, Neon, or local Postgres)
- **[`uv` / `uvx`](https://docs.astral.sh/uv/)** installed and available on `PATH` (required to launch `aviationstack-mcp` via `stdio`)
- **API Keys**:
  - [Groq](https://console.groq.com/) (`GROQ_API_KEY`) — LLM inference (`llama-3.3-70b-versatile`)
  - [Tavily](https://tavily.com/) (`TAVILY_API_KEY`) — live hotel search
  - [AviationStack](https://aviationstack.com/) (`AVIATION_STACK_API_KEY` or `AVIATIONSTACK_API_KEY`) — airport & airline data
  - [OpenWeather](https://openweathermap.org/api) (`OPENWEATHER_API_KEY`) — current weather & forecast

---

## ⚙️ Environment Variables

Create a `.env` file in the project root (already ignored by `.gitignore`):

```env
# Required on startup
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=postgresql://user:password@host:5432/dbname?sslmode=require

# Required by individual MCP tools
TAVILY_API_KEY=your_tavily_api_key
AVIATION_STACK_API_KEY=your_aviationstack_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
```

| Variable | Required | Notes |
| --- | --- | --- |
| `GROQ_API_KEY` | Yes (at startup) | Validated when `backend.py` and `mcp_client.py` are imported. |
| `DATABASE_URL` | Yes (at startup) | If `sslmode=` is absent, `backend.py` automatically appends `sslmode=require`. Checkpointer tables are created via `checkpointer.setup()`. |
| `TAVILY_API_KEY` | For `hotel_agent` | Passed to the remote Tavily MCP endpoint. |
| `AVIATION_STACK_API_KEY` | For `flight_agent` | `AVIATIONSTACK_API_KEY` (without underscore) is also accepted as an alias. |
| `OPENWEATHER_API_KEY` | For `weather_agent` | Passed into the `custom_weather_mcp_server.py` subprocess environment. |

> **Security note:** Never commit `.env` or real API keys to version control.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/MallaManoj/TripMate_AI.git
cd TripMate_AI
```

### 2. Create and activate a virtual environment

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Verify `uvx` is available (needed for AviationStack MCP):

```bash
uvx --version
```

### 4. Configure `.env`

Add your API keys and `DATABASE_URL` as shown in [Environment Variables](#️-environment-variables).

### 5. Run the application

```bash
# Option A: run app.py directly (starts Uvicorn with reload=True)
python app.py

# Option B: run via Uvicorn CLI
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000** in your browser to use the TripMate AI interface.

### 6. (Optional) Test MCP server connections

`mcp_client.py` launches `custom_weather_mcp_server.py` automatically as a `stdio` subprocess—you do **not** need to start it separately. To verify every MCP server independently from Python:

```bash
python -c "import asyncio, mcp_client; asyncio.run(mcp_client.get_all_tools())"
```

---

## 🐳 Docker

Build and run with Docker:

```bash
docker build -t tripmate-ai .
docker run --env-file .env -p 8000:8000 tripmate-ai
```

Then visit **http://localhost:8000**.

> **Heads-up:** The bundled `Dockerfile` uses `python:3.11-slim` with `build-essential`, `git`, and `curl`, and does not currently install `uv`/`uvx`. Inside the container, `tavily` and `weather` MCP servers will work as configured, while `flight_agent` (`uvx aviationstack-mcp`) will fall back with an unavailability message unless you install `uv` in the image.

---

## 📡 API Reference

Interactive OpenAPI docs are available automatically at `/docs` once the server is running.

### `GET /`
Serves the TripMate AI web application (`templates/index.html`).

### `POST /api/travel`
Starts a new travel-planning graph run and pauses at the Human-in-the-Loop approval step (or ends immediately if blocked by the input guardrail).

**Request body:**
```json
{
  "message": "Plan a 7-day Japan trip from Dhaka with flights, hotels, and sightseeing under 2 lakhs.",
  "thread_id": null
}
```

- `thread_id` is optional; if omitted, the backend generates `user_<uuid>`.
- Returns `400` if `message` is empty/whitespace.

**Success response (`200 OK`):**
```json
{
  "success": true,
  "thread_id": "user_a1b2c3d4...",
  "answer": "<draft itinerary markdown or guardrail refusal>",
  "requires_approval": true,
  "approval_request": "Please review the generated draft itinerary. Approve it to create the final polished plan, or provide feedback for revision.",
  "flight_results": "...",
  "hotel_results": "...",
  "weather_results": "...",
  "budget_results": "...",
  "itinerary": "...",
  "selected_agents": ["flight_agent", "hotel_agent", "weather_agent", "budget_agent", "itinerary_agent"],
  "trip_constraints": {
    "destination": "Japan",
    "origin": "Dhaka",
    "duration": "7 days",
    "budget": "2 lakhs",
    "travel_style": "",
    "special_preferences": []
  },
  "supervisor_reasoning": "...",
  "guardrail_allowed": true,
  "guardrail_reason": "",
  "approved": false,
  "human_feedback": "",
  "llm_calls": 6
}
```

### `POST /api/travel/approve`
Resumes a paused LangGraph thread via `Command(resume=...)` after human review.

**Request body:**
```json
{
  "thread_id": "user_a1b2c3d4...",
  "approved": false,
  "feedback": "Reduce hotel cost and add one relaxed free day."
}
```

- `approved: true` — polishes and finalizes the draft while keeping its decisions.
- `approved: false` — requires non-empty `feedback` (returns `400` otherwise) and revises the final plan accordingly.

### `GET /health`
Health check returning service status and enabled features:

```json
{
  "status": "ok",
  "message": "TripMate AI API is running",
  "features": [
    "supervisor_agent",
    "input_guardrail",
    "human_in_the_loop"
  ]
}
```

---

## 🖥️ Web UI Features

- **Quick prompts** for instant testing (Japan, Dubai, Thailand, Global Flights)
- **Keyboard shortcut**: `Ctrl + Enter` to submit a travel request
- **Execution Plan panel**: displays guardrail status (`Guardrail passed` / `Guardrail blocked`), Supervisor reasoning, and active agent chips
- **Human-in-the-Loop review card**: approve as-is or submit revision feedback before generating the final plan (prevents starting a new draft while a review is pending)
- **Export & Share**: formatted Markdown rendering (`marked`), one-click clipboard **Copy**, and **Download PDF** (`ai-travel-plan.pdf`, A4 portrait via `html2pdf.js`)
- **Thread persistence**: saves the latest `thread_id` in browser `localStorage`

---

## 🧩 Implementation Notes

- **Sync-over-async bridge**: `app.py` applies `nest_asyncio.apply()` so synchronous LangGraph agent functions in `backend.py` can call async MCP helpers via `asyncio.run(...)` inside FastAPI.
- **TLS certificates**: Both `backend.py` and `mcp_client.py` set `SSL_CERT_FILE` and `REQUESTS_CA_BUNDLE` using `certifi.where()` for consistent HTTPS verification across environments.
- **Per-server MCP isolation**: `mcp_client._get_server_tool()` loads tools only from the requested MCP server so a missing key or broken subprocess on one server doesn't impact the others.
- **Tests**: Automated test suites are not yet included in this repository; verify behavior via the web UI, `/docs`, `/health`, or `mcp_client.get_all_tools()`.

---

## 📜 License

This project is licensed under the **Apache License 2.0** — see the [`LICENSE`](./LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request for bug fixes, new MCP adapters, automated tests, Docker improvements (such as bundling `uv`/`uvx`), or documentation enhancements.
