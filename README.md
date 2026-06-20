# Mavim Risk Intelligence

An agent-driven **risk analysis** tool for business processes. Chat with the agent,
turn an event log into a risk assessment, and review it as a report — risk posture,
risk map, risk matrix, register and controls.

- **Frontend** — a single self-contained HTML app (pitch-black Fluent UI, Microsoft-blue accents).
  Runs in any browser, no build step.
- **Backend** — a FastAPI process-mining + Monte-Carlo simulation engine (pm4py + SimPy),
  with optional Azure OpenAI narrative insights.

```
mavim-risk-intelligence/
├── frontend/
│   └── index.html          # standalone app — just open it
├── backend/
│   ├── main.py             # FastAPI app (3 endpoints + health + CORS)
│   ├── services/           # log_parser, process_miner, simulator, insight_generator
│   ├── models/
│   ├── pyproject.toml      # deps (uv)
│   ├── requirements.txt    # deps (pip alternative)
│   └── .env.example        # Azure OpenAI credentials template
└── README.md
```

---

## 1. Run the frontend

The frontend is fully self-contained — no server or install needed.

```bash
# simplest: just open the file
open frontend/index.html            # macOS
# or double-click frontend/index.html
```

Or serve it (recommended, so browser fetch() to the API works without file:// quirks):

```bash
cd frontend
python3 -m http.server 5500
# visit http://localhost:5500
```

It ships with realistic demo data, so it works on its own. Wiring it to the live
backend (upload → map/matrix/KPIs) is the next step — see "Connecting the two".

---

## 2. Run the backend

The backend uses [`uv`](https://docs.astral.sh/uv/) (lockfile included). With uv:

```bash
cd backend
uv sync
uv run uvicorn main:app --reload --port 8000
```

Prefer plain pip?

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Check it's up: open <http://localhost:8000> → `{"status":"ok"}`, or the
interactive docs at <http://localhost:8000/docs>.

### Azure OpenAI (only needed for `/simulate/insights`)

```bash
cp .env.example .env
# then fill in your Azure AI Foundry values
```

| Variable | Meaning |
|---|---|
| `AZURE_OPENAI_ENDPOINT` | Foundry endpoint, ending in `/openai/v1` |
| `AZURE_OPENAI_API_KEY`  | API key |
| `AZURE_OPENAI_DEPLOYMENT` | deployment name (e.g. `gpt-4o-mini`) |

---

## 3. The API (3 endpoints)

| Method | Path | Body | Returns |
|---|---|---|---|
| `POST` | `/simulate/upload`   | multipart `file` (CSV: `case_id,activity,timestamp,resource`) | baseline `parameters` |
| `POST` | `/simulate/whatif`   | `{ scenario_patch:{activity_speedup,resource_capacities}, sim_days, num_runs }` | simulation `results` |
| `POST` | `/simulate/insights` | `{ simulation_results }` | plain-English `insights` |

`GET /` is a health check.

---

## Connecting the two

Everything the UI shows is derived from the two payloads above — **no extra endpoints needed**:

- **Risk Map** ← `parameters.branching_probabilities` + `parameters.activities` (structure),
  coloured by `results.resource_utilization` (bottlenecks).
- **KPIs** ← `parameters.total_cases` + `results.cycle_time`, `avg_rework_per_run`, `completion_rate`.
- **Risk Matrix / index** ← computed in the frontend from likelihood (path frequency) × impact
  (cycle-time / rework / cost). Tunable client-side without redeploying the API.

The risk **register** (named risks, owners, € exposure) is business framing layered in the
frontend; pass a cost-per-hour figure to turn it into real exposure numbers.

---

## Notes & caveats (hackathon scope)

- Baseline parameters are cached server-side in `current_params.json` — single-session.
  Fine for a demo; key it per-session for multi-user.
- CORS is wide open (`*`). Lock it down before any real deployment.
- The frontend is generated from a source design component; re-generate rather than
  hand-editing `index.html`.
