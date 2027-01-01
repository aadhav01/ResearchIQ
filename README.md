# ResearchIQ

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%2F18-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/aadhav01/ResearchIQ/actions/workflows/ci.yml/badge.svg)](https://github.com/aadhav01/ResearchIQ/actions/workflows/ci.yml)

ResearchIQ is a full-stack research intelligence platform that helps researchers discover scholarly papers, extract structured AI-powered paper analyses, synthesize cross-paper relationships and gaps, visualize interactive research maps, and generate grounded Markdown research reports backed by PostgreSQL.

---

## System Architecture

```mermaid
graph LR
    User["Researcher (Browser)"] --> Frontend["Frontend<br/>React 19 + Vite + TypeScript"]
    Frontend -->|"REST JSON (/api)"| Backend["Backend<br/>FastAPI + SQLAlchemy"]
    Backend --> DB["PostgreSQL<br/>Projects, Papers, Analyses,<br/>Relationships, Insights, Reports"]
    Backend --> S2["Semantic Scholar API<br/>Live Scholarly Discovery"]
    Backend --> OR["OpenRouter API<br/>Paper Analysis & Synthesis"]
```

---

## Screenshots

| Overview & Dashboard | Search & Discovery |
| --- | --- |
| ![ResearchIQ Overview Dashboard](docs/screenshots/overview.png) | ![ResearchIQ Search and Discovery](docs/screenshots/search-discovery.png) |

| Interactive Research Map | Grounded Reports & Dossiers |
| --- | --- |
| ![ResearchIQ Research Map](docs/screenshots/research-map.png) | ![ResearchIQ Reports](docs/screenshots/reports.png) |

---

## Core Features

- **Scholarly Paper Discovery & Deduplication** — Live search via the Semantic Scholar Graph API with graceful fallback to the local PostgreSQL library, DOI/external-ID deduplication, and `PaperSource` provenance tracking.
- **AI Paper Analysis** — Single-paper and batch collection analysis via OpenRouter (`primary → fallback` model handling) producing structured summaries, problem statements, methodology, datasets, results, limitations, contributions, and future work.
- **Cross-Paper AI Synthesis** — Generates cross-paper relationships (`similar`, `extends`, `improves`, `uses`, `contradicts`) and strategic insights (`gap`, `trend`, `contradiction`, `innovation`, `opportunity`, `future_scope`).
- **Interactive Research Map** — Force/cluster visualization linking project papers through mapped citation and semantic relationships.
- **Dashboard, Evidence & Reports** — Project KPI dashboards, full provenance/evidence threads, and factual report generation compiled directly from PostgreSQL records.
- **Modern Multi-Screen UI** — 15 dedicated screens covering Overview, Discover, Search Results, Paper Detail, Compare, Research Map, Trends, Gaps, Innovations, Contradictions, Opportunities, Literature Review, Reports, Test Idea, and Settings.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript 5.8, Vite 6, Tailwind CSS 4, Recharts, Lucide React, Motion |
| **Backend** | Python 3.10+, FastAPI, Pydantic v2, Uvicorn, HTTPX |
| **Database & Migrations** | PostgreSQL, SQLAlchemy 2.0, Alembic, `psycopg` v3 |
| **AI & Scholarly APIs** | OpenRouter API (OpenAI-compatible chat completions), Semantic Scholar Graph API |
| **Testing & CI** | Pytest, FastAPI `TestClient` (isolated `researchiq_test` PostgreSQL DB), GitHub Actions |

---

## Project Structure

```text
Research_Iq/
├── .github/workflows/ci.yml      # GitHub Actions CI (frontend build + backend pytest)
├── docs/screenshots/             # Curated UI screenshots embedded in README
├── backend/
│   ├── alembic/                  # Database migrations (Alembic)
│   ├── app/
│   │   ├── api/
│   │   │   ├── router.py         # Aggregated FastAPI API router (/api)
│   │   │   └── routes/           # projects, papers, paper_analysis, research_map,
│   │   │                         # insights, dashboard, search, evidence, reports, ai_synthesis
│   │   ├── core/config.py        # Environment-backed application settings
│   │   ├── database/             # SQLAlchemy Base, engine, and session dependency
│   │   ├── models/               # 10 ORM models (projects, papers, analyses, insights, etc.)
│   │   ├── schemas/              # Pydantic request/response schemas
│   │   ├── services/             # OpenRouter AI & Semantic Scholar services
│   │   └── main.py               # FastAPI app entrypoint, CORS, /health
│   ├── tests/                    # Automated backend test suite (96 tests)
│   ├── .env.example              # Backend environment variable template
│   └── requirements.txt          # Python dependencies
├── src/
│   ├── components/               # Shared layout shell and common UI components
│   ├── data/                     # Baseline demo data
│   ├── screens/                  # ResearchIQ application screens
│   ├── services/api.ts           # Centralized REST API client (http://127.0.0.1:8000/api)
│   ├── types.ts                  # Shared TypeScript interfaces
│   └── App.tsx                   # Screen routing and active project state
├── RESEARCHIQ_FINAL_REPORT/      # Project report document, diagrams, and screenshots
├── .env.example                  # Frontend environment variable template
├── LICENSE                       # MIT License
└── package.json                  # Node.js scripts and dependencies
```

---

## Local Setup

### Prerequisites

- **Node.js** (18+) and `npm`
- **Python** (3.10+)
- **PostgreSQL** (running locally with `libpq` available on `PATH` on Windows, e.g., `C:\Program Files\PostgreSQL\18\bin`)

### 1. Environment Configuration

Copy the backend template and fill in your values:

```bash
copy backend\.env.example backend\.env   # Windows (use `cp` on macOS/Linux)
```

Key variables in `backend/.env`:

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | PostgreSQL SQLAlchemy URL (`postgresql+psycopg://user:password@localhost:5432/researchiq`) |
| `FRONTEND_URL` | Allowed frontend origin for CORS (default: `http://localhost:5173`; `3000` is also allowed) |
| `OPENROUTER_API_KEY` | Required to enable AI paper analysis and cross-paper synthesis |
| `OPENROUTER_PRIMARY_MODEL` | Primary OpenRouter model ID (default: `google/gemma-4-27b-it:free`) |
| `OPENROUTER_FALLBACK_MODEL` | Fallback OpenRouter model ID (default: `nvidia/nemotron-3.5-lightning:free`) |
| `OPENROUTER_MODEL` | Legacy alias for `OPENROUTER_PRIMARY_MODEL` |
| `OPENROUTER_TIMEOUT` | Timeout in seconds for OpenRouter requests (default: `60`) |
| `SEMANTIC_SCHOLAR_API_KEY` | Optional API key to raise Semantic Scholar rate limits |
| `SEMANTIC_SCHOLAR_TIMEOUT` | Timeout in seconds for Semantic Scholar requests (default: `20`) |

### 2. Backend & Database Setup

```bash
cd backend
python -m venv .venv

# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

Create the `researchiq` and `researchiq_test` databases in PostgreSQL, then run Alembic migrations:

```bash
alembic upgrade head
```

Start the FastAPI backend server:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

- API Base URL: `http://127.0.0.1:8000/api`
- Interactive OpenAPI Docs: `http://127.0.0.1:8000/docs`
- Health Check: `http://127.0.0.1:8000/health`

### 3. Frontend Setup

From the repository root:

```bash
npm install
npm run dev
```

- Dev Server: `http://localhost:3000/`

Other frontend commands:

```bash
npm run lint    # TypeScript type-check (tsc --noEmit)
npm run build   # Production build into dist/
npm run preview # Preview the production build locally
```

---

## Running Tests

Backend tests run against an isolated PostgreSQL database (`researchiq_test`, or `TEST_DATABASE_URL` if set):

```bash
cd backend
pytest
```

> On Windows, if `psycopg` cannot locate `libpq`, add PostgreSQL's `bin` directory (e.g. `C:\Program Files\PostgreSQL\18\bin`) to your `PATH` before running `uvicorn`, `alembic`, or `pytest`.

---

## API Overview

| Group | Endpoints |
| --- | --- |
| **Health** | `GET /health` |
| **Projects** | `GET/POST /api/projects`, `GET /api/projects/{project_id}`, `POST /api/projects/{project_id}/demo-data` |
| **Papers** | `GET/POST /api/papers`, `GET /api/papers/{paper_id}`, `GET /api/projects/{project_id}/papers`, `POST /api/projects/{project_id}/papers/{paper_id}` |
| **Search** | `GET /api/projects/{project_id}/search`, `POST /api/projects/{project_id}/search/add`, `POST /api/projects/{project_id}/search/attach/{paper_id}` |
| **Analysis & AI** | `GET/POST/PUT /api/papers/{paper_id}/analysis`, `POST /api/papers/{paper_id}/analysis/refresh`, `POST /api/projects/{project_id}/analyze-collection`, `POST /api/projects/{project_id}/ai-synthesis` |
| **Research Map** | `GET /api/projects/{project_id}/research-map` |
| **Insights & Dashboard** | `GET/POST /api/projects/{project_id}/insights`, `GET /api/projects/{project_id}/dashboard` |
| **Evidence & Sources** | `GET /api/projects/{project_id}/evidence`, `GET/POST /api/papers/{paper_id}/sources` |
| **Reports** | `GET/POST /api/projects/{project_id}/reports`, `GET /api/reports/{report_id}` |

---

## Documentation

Project report, system diagrams, and full UI screenshots are located in [`RESEARCHIQ_FINAL_REPORT/`](RESEARCHIQ_FINAL_REPORT/).

---

## License

This project is licensed under the [MIT License](LICENSE).
