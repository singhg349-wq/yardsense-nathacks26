# YardSense

**A group-level construction equipment decision engine that decides whether to move an idle owned unit, rent from a sister rental company, rent outside, or buy using costs across the whole group.**

Built during **natHacks 2026** (Construction & Manufacturing track, Nov 6–9, 2026) by a team of five. The demo uses a fictional company group (**Northgate Group**) and labelled synthetic data.

| Requests | Timeline (What-If) |
|---|---|
| ![Requests](docs/screenshots/requests.png) | ![Timeline](docs/screenshots/timeline.png) |
| **Map** | **Dashboard** |
| ![Map](docs/screenshots/map.png) | ![Dashboard](docs/screenshots/dashboard.png) |
| **Fleet Advisor** | **Data & Assumptions** |
| ![Fleet Advisor](docs/screenshots/fleet-advisor.png) | ![Data & Assumptions](docs/screenshots/data-upload.png) |

## Problem

In a construction group with multiple operating companies and an internal rental fleet, equipment requests are handled project by project over the phone. Rental dollars leave the group while group-owned machines sit idle, because the cheapest option for one project is often not the cheapest option for the whole group.

## What It Does

- **Four-option ranking per request** (move owned unit, rent from sister company, rent outside, or buy) scored on **group cost** with project cost shown beside it and a **"Why this?"** cost breakdown.
- **Multi-unit splitting:** splits a request across sources when partial fulfilment is cheaper than a single source.
- **Timeline what-if replanning:** slip a project (e.g., *Slip Kingsway 6 weeks*) to see cascading equipment changes and a suggestion-only re-plan that nets out switching cost, without mutating the schedule of record.
- **Fleet map:** shows yards, active job sites, idle units, and recommended moves using a saved OSRM driving-distance table (no live routing required).
- **Dashboard & backtest:** tracks accepted savings, projected fleet idle days, a labelled synthetic 12-month replay ($48,112 of $286,266 outside spend avoided across 96 requests and 15 leaks), and a greedy-vs-exact PuLP/CBC comparison.
- **Fleet advisor:** add, retire, or hold calls per equipment class for Northgate Rentals using marginal-unit 12-month net economics.
- **CSV import:** ingests SAP asset-register and Procore schedule CSV exports (shapes mirrored, no live ERP connection).

## Architecture

```text
SAP / Procore CSV exports + in-app check-out log + rate cards + OSRM road distances
        |
   SQLite (seeded from data/seed/)
        |
 FastAPI engine: greedy live allocator + PuLP/CBC exact static comparison
        |
 React + Vite UI: Requests, Timeline, Map, Dashboard, Fleet Advisor, Data Upload
```

The live plan uses an explainable greedy allocator that reserves physical units across overlapping dates. On a static snapshot of 16 requests, an exact PuLP/CBC solve is 2.1% ($2,825) below a greedy pass under the same model; it is shown as a reference comparison, not the live engine.

## Tech Stack

- **Backend:** Python 3.12, FastAPI, Pydantic, SQLite, PuLP/CBC
- **Frontend:** React, Vite, Leaflet, Node 24 LTS
- **Testing & CI:** pytest (106 backend tests), Vitest (105 frontend tests), GitHub Actions on Windows & macOS

## Team

Gurshmeer Singh developed the idea, spoke with people about the equipment problems they faced, and helped the team define the question YardSense answers. Five teammates built the prototype together. Contributions documented in the project history include the following.

| Teammate | Contribution |
|---|---|
| Gurshmeer Singh | Project concept, conversations with practitioners and problem definition |
| Rakshit Singh | Configured allowed frontend origins for deployment |
| Sreeman Reddy Gokula | Group allocation, schedule replanning and CSV imports |
| Aarish Naiyer | Timeline drag counter, dashboard navigation and demo recording |
| Anant Gupta | Fleet map and continuous integration workflow |

Industry guidance from a construction professional (not a team member).

## How to Run

You need **two terminals**: one for the FastAPI backend and one for the React frontend.

### Prerequisites

- Python **3.12** (see `.python-version`)
- Node.js **24 LTS** (see `.nvmrc`)

### 1. Clone

```bash
git clone https://github.com/singhg349-wq/yardsense-nathacks26.git
cd yardsense-nathacks26
```

### 2. Backend (Terminal 1)

**macOS:**
```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
brew install cbc
uvicorn app.main:app --reload
```

**Windows (PowerShell):**
```powershell
cd backend
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Verify at `http://localhost:8000/health` (API docs at `http://localhost:8000/docs`). Reset demo seed data any time with `python backend/scripts/reset_db.py` from the repo root.

### 3. Frontend (Terminal 2)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Optional: copy `frontend/.env.example` to `frontend/.env` to set `VITE_API_URL` or `VITE_CARTO_KEY` (defaults to darkened OpenStreetMap tiles without a key).

### 4. Tests & Lint

```bash
cd backend && python -m pytest -q          # 106 tests
cd frontend && npm test                    # 105 tests
cd frontend && npm run lint && npm run build
```

## Data, Credits & Limitations

- All demo data represents the fictional **Northgate Group** and is labelled synthetic. The 4-week outside rates for the 19 ft scissor lift and telehandler come from public DOZR listings; most other rates are placeholders documented in `data/seed/sources.json` and the Data Upload tab.
- The 12-month backtest is a synthetic replay illustrating the methodology, not a customer forecast.
- Map data © OpenStreetMap contributors; dark basemap © CARTO; driving distances precomputed with OSRM.

## License

Licensed under the [Apache License 2.0](LICENSE).
