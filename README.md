<div align="center">

# ✈️ TripMate AI

**Plan smarter trips with a team of AI agents that check your request, gather live travel data, pause for your approval, and export a polished PDF itinerary.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.136.3-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1.2.2-1C3C3C?style=for-the-badge)](https://github.com/langchain-ai/langgraph)
[![MCP](https://img.shields.io/badge/MCP-1.28.1-6E56CF?style=for-the-badge)](https://modelcontextprotocol.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Checkpointer-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Groq](https://img.shields.io/badge/Groq-Llama%203.3%2070B-F55036?style=for-the-badge)](https://groq.com/)
[![License](https://img.shields.io/badge/License-Apache%202.0-2F81F7?style=for-the-badge)](./LICENSE)

[How It Works](#-how-it-works) • [Diagrams](#-architecture-diagrams) • [Agents & Tools](#-agents--mcp-tools) • [Quick Start](#-quick-start) • [API](#-api-reference) • [Docker](#-docker)

</div>

---

## 💡 What Is TripMate AI?

**TripMate AI** is a full-stack multi-agent travel planner built with **LangGraph**, **MCP (Model Context Protocol)**, **Groq**, **PostgreSQL**, and **FastAPI**.

Give it a single prompt like:

> *"Plan a 7-day Japan trip from Dhaka including flights, hotels, and sightseeing under 2 lakhs."*

And here is what happens behind the scenes in plain English:

1. **Checks safety & relevance** — An input guardrail rejects off-topic or harmful requests right away.
2. **Picks only the agents needed** — A Supervisor agent reads your prompt, pulls out constraints (destination, budget, duration, style), and chooses the right specialists.
3. **Fetches live travel context** — Specialists talk to three independent MCP servers for airport/airline data, hotels, and weather.
4. **Builds a draft & pauses for you** — Instead of blindly returning a final answer, the workflow saves its state to PostgreSQL and waits for you to **approve** or **request changes**.
5. **Polishes & exports** — Once you review it, the final agent writes a structured 7-section plan you can **copy** or **download as a PDF**.

---

## 🌟 Core Features

| Feature | Why It Matters |
| --- | --- |
| **🛡️ Input Guardrails** | Blocks unrelated, harmful, or illegal prompts before spending tool calls. Fails open on temporary JSON parsing errors so valid trips still go through. |
| **🧭 Dynamic Supervisor** | Chooses only the specialists needed for each prompt instead of running everything blindly. Always includes `itinerary_agent` and falls back to all 5 agents if parsing fails. |
| **🔌 Multi-Server MCP** | Combines a remote HTTP MCP server (Tavily) with local `stdio` MCP servers (AviationStack + a custom OpenWeather `FastMCP` server). Each server loads in isolation. |
| **👤 Human-in-the-Loop** | Uses LangGraph `interrupt()` and `Command(resume=...)` so you stay in control before the final plan is produced. |
| **💾 PostgreSQL Memory** | Checkpoints every step per `thread_id` with `PostgresSaver`, so paused reviews survive across API calls. |
| **🧯 Graceful Fallbacks** | If any external MCP tool fails or lacks data, that agent returns clearly labeled fallback advice instead of crashing the whole plan. |
| **🎨 Clean Web UI & PDF** | Dark-mode responsive interface with quick prompts, `Ctrl + Enter` submit, active agent chips, Markdown rendering, one-click Copy, and A4 PDF export. |

---

## 🗺️ Architecture Diagrams

### 1. High-Level System Architecture

How the browser, backend, LLM, database, and external MCP tool servers connect together.

```mermaid
flowchart LR
    subgraph Client["Frontend (Browser)"]
        UI["TripMate Web UI (HTML, CSS, JS)"]
    end

    subgraph Server["FastAPI Backend (app.py)"]
        API["REST API + Static Assets"]
    end

    subgraph Brain["LangGraph Workflow (backend.py)"]
        Graph["Supervisor + 5 Specialists + HITL"]
        LLM["Groq LLM (llama-3.3-70b-versatile)"]
        DB["PostgreSQL (PostgresSaver)"]
    end

    subgraph Tools["MCP Layer (mcp_client.py)"]
        MCP["MultiServerMCPClient"]
        T["Tavily MCP (streamable_http)"]
        A["AviationStack MCP (stdio via uvx)"]
        W["Weather MCP (stdio FastMCP)"]
    end

    UI -->|"HTTP JSON"| API
    API -->|"run / resume"| Graph
    Graph <--> LLM
    Graph <-->|"checkpoints"| DB
    Graph --> MCP
    MCP --> T
    MCP --> A
    MCP --> W
```

---

### 2. End-to-End Request Flow (2-Step HITL)

Every trip runs in **two clean steps**: generate a draft, then approve or revise it.

```mermaid
sequenceDiagram
    actor User
    participant UI as Web UI
    participant API as FastAPI (app.py)
    participant LG as LangGraph (backend.py)
    participant MCP as MCP Servers
    participant DB as PostgreSQL

    User->>UI: Enter travel prompt
    UI->>API: POST /api/travel
    API->>LG: run_travel_agent(message, thread_id)
    LG->>LG: Guardrail + Supervisor routing

    alt Request blocked by guardrail
        LG-->>API: guardrail_allowed = false + reason
        API-->>UI: Show blocked badge & message
    else Valid travel request
        LG->>MCP: Call only selected tools
        MCP-->>LG: Airports, hotels, weather
        LG->>LG: Analyze budget & build draft itinerary
        LG->>DB: Save checkpoint at interrupt()
        LG-->>API: Draft + requires_approval = true
        API-->>UI: Show Execution Plan + Draft + Review Card

        User->>UI: Click Approve or Revise with feedback
        UI->>API: POST /api/travel/approve
        API->>LG: resume_travel_agent(thread_id, approved, feedback)
        LG->>DB: Load paused checkpoint
        LG->>LG: final_agent writes 7-section plan
        LG-->>API: Final polished travel plan
        API-->>UI: Render Markdown (Copy / Download PDF)
    end
```

---

### 3. LangGraph Routing & Decision Flow

The Supervisor picks a subset of agents while keeping a fixed logical order (`flight` → `hotel` → `weather` → `budget` → `itinerary`). Dashed lines show how unselected agents are skipped automatically.

```mermaid
flowchart TD
    Start(("START")) --> Sup["supervisor"]

    Sup -->|"Blocked"| Block["guardrail_blocked"]
    Block --> End1(("END"))

    Sup -->|"Allowed"| F["flight_agent"]
    Sup -.->|"skip"| H["hotel_agent"]
    Sup -.->|"skip"| W["weather_agent"]
    Sup -.->|"skip"| B["budget_agent"]
    Sup -.->|"skip"| I["itinerary_agent"]

    F --> H
    F -.->|"skip"| W
    H --> W
    H -.->|"skip"| B
    W --> B
    W -.->|"skip"| I
    B --> I

    I --> HITL["human_approval (interrupt)"]
    HITL -->|"Command(resume)"| Final["final_agent"]
    Final --> End2(("END"))
```

---

### 4. Shared `TravelState` Lifecycle

All nodes read from and update one shared `TravelState` object (17 fields total), which PostgreSQL saves at every step.

```mermaid
flowchart LR
    subgraph Input["1. Input"]
        A1["user_query, messages"]
    end

    subgraph Supervisor["2. Supervisor"]
        A2["guardrail_allowed, guardrail_reason"]
        A3["selected_agents, trip_constraints"]
        A4["supervisor_reasoning"]
    end

    subgraph Specialists["3. Specialists"]
        A5["flight_results, hotel_results"]
        A6["weather_results, budget_results"]
    end

    subgraph Review["4. Draft & HITL"]
        A7["itinerary, approval_request"]
        A8["approved, human_feedback"]
    end

    subgraph Output["5. Output"]
        A9["final_response, llm_calls"]
    end

    Input --> Supervisor --> Specialists --> Review --> Output
```

> **Bonus visual:** [`demo.excalidraw`](./demo.excalidraw) includes conceptual diagrams showing how this design evolved across **Part-1** (without MCP), **Part-2** (with MCP), and **Part-3** (with Supervisor, Guardrails & HITL). The Mermaid diagrams above reflect the exact code implemented in this repository.

---

## 🤖 Agents & MCP Tools

### Specialist Nodes (`backend.py`)

| Node | What It Does | Powered By | If External Data Fails |
| --- | --- | --- | --- |
| `supervisor` | Checks safety/relevance, extracts trip constraints, picks needed agents, explains why | Groq (`llama-3.3-70b-versatile`) | Guardrail fails open; routing falls back to all 5 agents |
| `guardrail_blocked` | Returns the refusal message and ends the workflow immediately | State pass-through | Default TripMate travel-only message |
| `flight_agent` | Suggests airports, airlines, duration, airfare range, peak warnings & booking tips | AviationStack MCP + Groq | Returns unavailable note without crashing |
| `hotel_agent` | Finds hotel options matching the user's prompt | Tavily MCP (`tavily_search`) | Tells LLM to give non-live neighborhood advice |
| `weather_agent` | Extracts destination city and fetches current weather + next 5 three-hour forecasts | `extract_destination()` + Weather MCP | Returns general seasonal travel guidance |
| `budget_agent` | Breaks down estimated cost categories, risk areas, savings tips & feasibility | Groq (reads upstream results) | Clearly labels prices as approximate |
| `itinerary_agent` | Combines selected specialist outputs into a review-ready draft itinerary | Groq | Uses whatever upstream data succeeded |
| `human_approval` | Pauses execution with `interrupt()` and returns the draft for review | LangGraph + PostgreSQL | — |
| `final_agent` | Writes the final 7-section plan and applies human feedback if revised | Groq | Notes when live ticket pricing is unavailable |

### The 7 Sections of Every Final Plan

1. **Trip Summary**
2. **Flight Information**
3. **Hotel Suggestions**
4. **Weather Information**
5. **Day-by-Day Itinerary**
6. **Estimated Budget**
7. **Final Recommendations**

### MCP Servers (`mcp_client.py` & `custom_weather_mcp_server.py`)

| Server | Transport | How It Connects | Tools |
| --- | --- | --- | --- |
| `tavily` | `streamable_http` | `https://mcp.tavily.com/mcp/?tavilyApiKey=...` | `tavily_search` |
| `aviationstack` | `stdio` | `uvx aviationstack-mcp` | `list_airports`, `list_airlines` |
| `weather` | `stdio` | `<python> custom_weather_mcp_server.py` (`FastMCP`) | `get_current_weather`, `get_forecast` |

> **Nice design touch:** `_get_server_tool()` loads **only one tool from the requested server**, so a missing key or error in Weather or AviationStack never breaks Tavily (and vice versa).

---

## 📁 Project Files at a Glance

```text
TripMate_AI/
├── app.py                        # FastAPI server, API routes, request validation, nest_asyncio
├── backend.py                    # LangGraph state, agents, guardrails, dynamic routing, PostgresSaver
├── mcp_client.py                 # MultiServerMCPClient setup, isolated tool loader, destination extractor
├── custom_weather_mcp_server.py  # Custom FastMCP server wrapping OpenWeather REST APIs (metric, 20s timeout)
├── templates/
│   └── index.html                # Web UI layout (prompt card, execution plan, review card, PDF area)
├── static/
│   ├── script.js                 # Fetch calls, localStorage thread ID, marked & html2pdf.js logic
│   └── style.css                 # Responsive dark glassmorphism theme + print styles
├── requirements.txt              # Pinned Python packages
├── Dockerfile                    # Container setup (python:3.11-slim, port 8000)
├── .dockerignore                 # Excludes virtual environments from Docker context
├── .gitignore                    # Excludes .env, caches, venvs, IDE files
├── demo.excalidraw               # Editable architecture diagrams (Parts 1–3)
└── LICENSE                       # Apache License 2.0
```

---

## 🚀 Quick Start

### What You Need

- **Python 3.10+**
- **PostgreSQL database URL** (Render Postgres, Neon, Supabase, or local Postgres)
- **[`uv` / `uvx`](https://docs.astral.sh/uv/)** on your `PATH` (launches `aviationstack-mcp`)
- API keys for **[Groq](https://console.groq.com/)**, **[Tavily](https://tavily.com/)**, **[AviationStack](https://aviationstack.com/)**, and **[OpenWeather](https://openweathermap.org/api)**

### Step 1 — Clone & Enter the Repo

```bash
git clone https://github.com/MallaManoj/TripMate_AI.git
cd TripMate_AI
```

### Step 2 — Create a Virtual Environment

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

### Step 3 — Install Dependencies & Check `uvx`

```bash
pip install -r requirements.txt
uvx --version
```

### Step 4 — Create a `.env` File

Create `.env` in the project root (already ignored by `.gitignore`):

```env
# Required at startup
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=postgresql://user:password@host:5432/dbname?sslmode=require

# Used by individual MCP servers
TAVILY_API_KEY=your_tavily_api_key
AVIATION_STACK_API_KEY=your_aviationstack_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
```

> **Tip:** Both `AVIATION_STACK_API_KEY` and `AVIATIONSTACK_API_KEY` are accepted. If `DATABASE_URL` doesn't include `sslmode=`, `backend.py` automatically appends `sslmode=require`.

### Step 5 — Start the App

```bash
# Option A: run directly (auto-reload enabled)
python app.py

# Option B: run with Uvicorn CLI
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000** in your browser (interactive API docs are at **http://127.0.0.1:8000/docs**).

> **Note:** You do **not** need to start `custom_weather_mcp_server.py` manually — `mcp_client.py` spawns it automatically over `stdio` whenever weather tools are needed.

### Optional — Test All MCP Servers Independently

```bash
python -c "import asyncio, mcp_client; asyncio.run(mcp_client.get_all_tools())"
```

---

## 🐳 Docker

```bash
docker build -t tripmate-ai .
docker run --env-file .env -p 8000:8000 tripmate-ai
```

Visit **http://localhost:8000**.

> **Heads-up:** The current [`Dockerfile`](./Dockerfile) (`python:3.11-slim`) installs `build-essential`, `git`, and `curl`, but does **not** install `uv`/`uvx`. Tavily and Weather MCP servers work out of the box, while `flight_agent` (`uvx aviationstack-mcp`) will fall back unless you install `uv` in the image.

---

## 📡 API Reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Serves the TripMate AI web UI |
| `POST` | `/api/travel` | Starts a planning run and pauses at human approval (or stops if blocked) |
| `POST` | `/api/travel/approve` | Resumes a paused `thread_id` with approval or revision feedback |
| `GET` | `/health` | Returns API status and enabled feature flags |

### `POST /api/travel`

```json
{
  "message": "Plan a 5-day Dubai trip from Dhaka with flights, hotels, and sightseeing.",
  "thread_id": null
}
```

- `thread_id` is optional (backend generates `user_<uuid>` when omitted).
- Empty messages return `400 Bad Request`.

<details>
<summary><b>View full example response</b></summary>

```json
{
  "success": true,
  "thread_id": "user_a1b2c3d4e5f6...",
  "answer": "<draft itinerary markdown or guardrail refusal>",
  "requires_approval": true,
  "approval_request": "Please review the generated draft itinerary. Approve it to create the final polished plan, or provide feedback for revision.",
  "flight_results": "...",
  "hotel_results": "...",
  "weather_results": "...",
  "budget_results": "...",
  "itinerary": "...",
  "selected_agents": [
    "flight_agent",
    "hotel_agent",
    "weather_agent",
    "budget_agent",
    "itinerary_agent"
  ],
  "trip_constraints": {
    "destination": "Dubai",
    "origin": "Dhaka",
    "duration": "5 days",
    "budget": "",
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

</details>

### `POST /api/travel/approve`

```json
{
  "thread_id": "user_a1b2c3d4e5f6...",
  "approved": false,
  "feedback": "Lower the hotel cost and add a relaxed beach day."
}
```

- Set `approved: true` to keep the draft's decisions and polish the final response.
- Set `approved: false` with non-empty `feedback` to revise the plan (`400 Bad Request` if feedback is blank).

### `GET /health`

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

## 🖥️ Web UI Highlights

- **Quick prompts** — One-click examples for Japan, Dubai, Thailand, and Global Flights
- **Keyboard shortcut** — Press `Ctrl + Enter` to generate a draft
- **Execution Plan panel** — Shows guardrail status (`Guardrail passed` / `Guardrail blocked`), Supervisor reasoning, and active agent chips
- **Review card** — Approve the draft or submit revision feedback before finalizing (locks starting a new draft while a review is pending)
- **Export options** — Clean Markdown rendering (`marked`), one-click **Copy**, and **Download PDF** (`ai-travel-plan.pdf`, A4 portrait via `html2pdf.js`)
- **Thread persistence** — Saves the latest `thread_id` in browser `localStorage` under `travel_thread_id`

---

## 🔧 Good to Know / Troubleshooting

- **Why is `nest_asyncio` used in `app.py`?**
  The LangGraph node functions in `backend.py` are synchronous and call async MCP helpers with `asyncio.run(...)`. `nest_asyncio.apply()` lets that work smoothly inside FastAPI's running event loop.
- **Why does `certifi` appear in `backend.py` and `mcp_client.py`?**
  Both modules point `SSL_CERT_FILE` and `REQUESTS_CA_BUNDLE` to `certifi.where()` to avoid SSL certificate issues on different OS setups.
- **Flight agent says `uvx was not found`?**
  Install `uv` (`curl -LsSf https://astral.sh/uv/install.sh | sh` on macOS/Linux or via PowerShell on Windows), reopen your terminal, and verify `uvx --version`.
- **Database fails on startup?**
  `backend.py` requires `DATABASE_URL` and calls `checkpointer.setup()` on import. Make sure Postgres is reachable and accepts SSL (or adjust `sslmode=` in `DATABASE_URL` for local Postgres without SSL).
- **Automated tests?**
  No automated test suite is included yet. Use the web UI, `/docs`, `/health`, or the standalone `get_all_tools()` command to verify your setup.

---

## 📄 License

Licensed under the **Apache License 2.0**. See [`LICENSE`](./LICENSE) for the full text.

---

## 🤝 Contributing

Issues and pull requests are welcome! Great places to start:
- Adding `uv`/`uvx` to the [`Dockerfile`](./Dockerfile)
- Adding unit/integration tests for routing and guardrails
- Adding new MCP adapters (e.g., trains, visas, currency rates)
- Improving docs or UI polish
