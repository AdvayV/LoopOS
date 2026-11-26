# LoopOS

LoopOS is an operating-system-inspired control layer for iterative AI agents. It models priority scheduling, aging, safe-boundary preemption, resource budgets, and checkpoint recovery.

[**Open the Crisis Lab browser demo**](https://advayv.github.io/LoopOS/) · [Crisis Lab guide](CRISIS_LAB.md) · [Linux CLI harness](harness/README.md)

## Try Crisis Lab

1. Click **One step** to prepare the background supply plan.
2. Add **Power failure** and **Rain approaching**, then click **Start simulation**.
3. Open the **Decision timeline** to see which incident the scheduler selected and why work waited for resources.

The browser demo is deterministic and runs without sign-in. Run the local app to try the invalid-plan watchdog, persist the event history in SQLite, or optionally use a signed-in local Codex CLI for planning. The [Crisis Lab guide](CRISIS_LAB.md) covers both modes.

## Linux CLI harness

The [harness](harness/README.md) is a separate CLI that runs checked file and command actions, reports their status, and retrieves saved output. The [Azure](infra/azure/README.md) and [AWS](infra/aws/README.md) guides cover the training environment and VM setup.

## Original simulator scenarios

The original deterministic simulator remains available through the API below.

1. **Research Abstract Optimizer** improves over several iterations and terminates when its score converges.
2. **Repeated Draft Detector** enters a repeated-output livelock and is stopped by the watchdog, restoring its best checkpoint.
3. **Low-priority Literature Scan** waits behind more important work and can be safely preempted by an injected urgent loop. Priority aging prevents starvation.

## Run locally

Prerequisites are Python 3.11+ and Node.js 22.12+ on the 22.x line or a newer supported LTS release. GitHub Actions uses Node.js 22.

### Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`; interactive documentation is available at `http://localhost:8000/docs`.

### Dashboard

In another terminal:

```powershell
cd frontend
npm ci
npm run dev
```

Open [the local dashboard](http://localhost:5173/LoopOS/).

## Test and build

```powershell
cd backend
python -m pytest

cd ..\frontend
npm ci
npm test
npm run build
```

## Architecture

- `backend/app/simulation.py` — loop control blocks, scheduler, detectors, checkpoints, and deterministic agent provider.
- `backend/app/database.py` — SQLite run and event persistence.
- `backend/app/main.py` — FastAPI REST controls and WebSocket event stream.
- `frontend/src/App.jsx` — live React control-plane dashboard.

SQLite data is created at `backend/loopos.db` and excluded from version control. The provider boundary in the simulation engine can later be extended to call a local or cloud language model without changing scheduler semantics.

## Main API

- `GET /api/state` — current loop table, metrics, and recent events.
- `POST /api/control/start|pause|resume|reset` — scheduler lifecycle.
- `POST /api/control/inject-urgent` — add an urgent loop.
- `POST /api/loops/{loop_id}/stop` — stop a selected loop.
- `GET /api/runs` and `GET /api/runs/{id}/events` — persisted run history.
- `WS /ws` — ordered live kernel events.
