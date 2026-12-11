# dashboard

Receives events from pipeline-runner, artifact-store and release-service on `POST /events`, folds them into
views of builds, artifacts and releases in its own SQLite database, and serves a read-only web page (plain
HTML + JavaScript, no build step) with four sections: Builds, Failures, Artifacts and Releases. It calls no
other service. Area owner: `dashboard`; `app/` and `tests/` are built by `backend-dev`, `static/` by
`frontend-dev` (`docs/team/environment.md`, "Areas").

## Run

Port = 18000 + 10 x `SHIPYARD_SLOT` + 3 (dashboard is service index 3); slot 0 gives **18003**. Servers bind
to `127.0.0.1`. Needs `uv` (Python 3.12 from `.python-version`).

In the stack, from the repo root (starts all four services, waits for each `/openapi.json`, wipes the slot's
data dir first):

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-stack.sh
SHIPYARD_SLOT=<your slot> scripts/dev/stop-stack.sh
```

Alone, from the repo root (runs `uv run --locked uvicorn app.main:app --host 127.0.0.1 --port <port>` in
`services/dashboard/`):

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-service.sh dashboard
```

Use the slot the lead assigned you. Slot 0 is the lead's: starting the stack in it wipes
`/tmp/shipyard/slot0`. Inside an agent worktree the scripts refuse to run without an explicit
`SHIPYARD_SLOT`. The UI is at `http://127.0.0.1:<18003 + 10 x slot>/` (slot 0: `http://127.0.0.1:18003/`):
`GET /` serves `static/index.html`, and `app.js` and `style.css` are served under `/static/`. The page
fetches only this service's own `GET /builds?limit=200`, `GET /builds?status=failed&limit=200`,
`GET /artifacts?limit=200` and `GET /releases?limit=200` (`static/app.js`) and refreshes every 5 s.

Environment: `DASHBOARD_DATABASE_URL` (default `sqlite:///$SHIPYARD_DATA_DIR/dashboard.db`),
`SHIPYARD_DATA_DIR` (default `/tmp/shipyard/slot<SHIPYARD_SLOT>`), `SHIPYARD_SLOT` (default `0`). Logs and
pid files of the stack are in `$SHIPYARD_DATA_DIR`.

## Test

From `services/dashboard/`:

```bash
uv sync --locked
uv run pytest -q
uv run pytest --cov=app --cov-report=term-missing   # coverage gate: fail_under in pyproject.toml
uv run ruff check .
uv run ruff format --check .
uv run mypy
```

Tests use an in-memory or `tmp_path` SQLite database, never the default file. `tests/test_contract_conformance.py`
compares `app.openapi()` with `contracts/api-dashboard.yml`. `app/errors.py`, `tests/openapi_conformance.py`,
`tests/test_shared_errors.py` and `tests/test_shared_openapi_conformance.py` are verbatim copies of files in
`shared/` (CI checks them with `scripts/ci/check_shared_copy.py`); change them only through a `platform` task.

## Interfaces

Provided (contract: `contracts/api-dashboard.yml`; error bodies: `contracts/errors.yml`):

- `POST /events` (`receiveEvent`): event intake; the body is any one event of `contracts/events.yml`.
  202 with no body, also for an `event_id` already accepted (first accepted body wins).
- `GET /builds` (`listBuilds`, optional `status`, e.g. `status=failed` for the Failures view),
  `GET /artifacts` (`listArtifacts`), `GET /releases` (`listReleases`): paged views, `limit` 1-200
  (default 50) and `offset`, newest first.
- `GET /` (the page) and `/static/*`: not part of the contract.

Events received (`contracts/events.yml`): `build.started` and `build.finished` from pipeline-runner,
`artifact.uploaded` from artifact-store, `release.requested` and `release.decided` from release-service.

Calls: none. The dashboard and its page call no other service and have no write endpoint besides
`POST /events`.

Data: one SQLite database with an `events` table (every accepted event) and the view tables `builds`,
`artifacts` and `releases`, created at startup with `create_all` (no migrations yet). How each view is folded
from events, and the ordering rules, are in [`DATA_MODEL.md`](DATA_MODEL.md).

## Known limits

From `docs/DEMO.md` ("Known limitations") and open issues:

- No authentication (Q-09): anyone who can reach the port can post an event.
- No request size cap on `POST /events` (#163, Q-39): wave 3.
- Events are plain HTTP calls, no queue until wave 3 (Q-27): senders try up to three times within 5 s, then
  drop the event, so a dashboard that is down or hangs misses events (#171).
- Read-only: no approve, reject or promote buttons and no promotion shown (Q-32, Q-14); decide and promote
  with curl on release-service.
- A failed build can still show an artifact (#131, option (a)): artifacts are listed without a join to builds.
- The page shows at most 200 items per section (no paging UI).
- Data is throw-away: `start-stack.sh` wipes the slot's data dir on every start.
- Open review suggestions for this service: #166 (intake logging, `HEAD /`, id case, index, tests).
