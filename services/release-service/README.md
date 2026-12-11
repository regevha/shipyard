# release-service

Holds release requests for one artifact version (name + version), records one final approve or reject
decision with who and when, and refuses promotion until a release is approved. Promotion only records
`promoted_at`. Python 3.12 + FastAPI, one SQLite file, no authentication (Q-09).

## Run

Ports come from the slot: port = 18000 + 10 x `SHIPYARD_SLOT` + 2, so release-service is on
`127.0.0.1:18002` in slot 0 (`scripts/dev/ports.sh` computes it). Inside an agent worktree the scripts
refuse to run without an explicit `SHIPYARD_SLOT` (slot 0 is the lead's).

Alone, from the repo root (foreground; runs `uv run --locked uvicorn app.main:app --host 127.0.0.1
--port <port>` in this folder):

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-service.sh release-service
```

In the stack (all four services, logs and pid files in `/tmp/shipyard/slot<N>/`; start wipes that
folder first):

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-stack.sh
SHIPYARD_SLOT=<your slot> scripts/dev/stop-stack.sh
```

Environment variables it reads (`app/core/config.py`): `SHIPYARD_SLOT` (default 0),
`SHIPYARD_DATA_DIR` (default `/tmp/shipyard/slot<SHIPYARD_SLOT>`), `RELEASE_SERVICE_DATABASE_URL`
(default `sqlite:///<data dir>/release_service.db`) and `DASHBOARD_URL` (default
`http://127.0.0.1:<18003 + 10 x slot>`), where events are sent. Started alone, without a dashboard,
the service works; its events are logged and dropped. `docs/DEMO.md` has a curl walkthrough
(step 5 and 6 are this service).

## Test

From `services/release-service/`:

```bash
uv sync --locked
uv run pytest -q
uv run pytest --cov=app --cov-report=term-missing   # as CI runs it; fail_under is in pyproject.toml
uv run ruff check .
uv run ruff format --check .
uv run mypy
```

Tests use an in-memory SQLite database and a fake dashboard (httpx `MockTransport`), never the
default file or a network. `tests/test_contract_conformance.py` compares the app's OpenAPI with
`contracts/api-release-service.yml`. `app/errors.py`, `tests/openapi_conformance.py`,
`tests/test_shared_errors.py` and `tests/test_shared_openapi_conformance.py` are verbatim copies of
files under `shared/` (owned by `platform`); do not edit them here.

## Interfaces

Provides (contract: `contracts/api-release-service.yml`; errors: `contracts/errors.yml`):

- `POST /releases` (`requestRelease`): new release, status `pending`, 201.
- `GET /releases/{release_id}` (`getRelease`).
- `POST /releases/{release_id}/decision` (`decideRelease`): approve or reject, once; a second
  decision is 409 `release_already_decided`.
- `POST /releases/{release_id}/promote` (`promoteRelease`): 409 `release_not_approved` unless
  approved; a repeat promote is 200 with the first `promoted_at`.

There is no list endpoint; the dashboard keeps its own release view from the events.

Sends (contract: `contracts/events.yml`, `ReleaseRequested` and `ReleaseDecided`) to the
dashboard's `POST /events` (`contracts/api-dashboard.yml`):

- `release.requested` after a release is created.
- `release.decided` after a decision (one event for both outcomes).

No event for a promotion (Q-14). Each event is sent in the background after the response, with up
to three attempts within 5 s, then dropped (`app/core/events.py`, Q-42). Receives no events. Calls
no other service: it does not ask artifact-store whether the artifact exists (Q-16).

Data: one table, `releases`, created with `create_all` at startup (no migrations yet); columns,
state changes and the transaction rules are in [`DATA_MODEL.md`](DATA_MODEL.md).

## Known limits

From `docs/DEMO.md` and open issues:

- No authentication (Q-09, #29): anyone who can reach the port can request, approve or promote;
  `requested_by` and `decided_by` are stored as sent. Login is in wave 3 scope (#177).
- The artifact is not checked (Q-16, #32): a never-built name and version can be requested,
  approved and promoted.
- The dashboard has no approve, reject or promote buttons and shows no promotion (Q-32, #89;
  Q-14, #31): use curl or a script on this service. A second look is in wave 3 scope (#177).
- Events are plain HTTP, no queue until wave 3 (Q-27, #177): a dashboard that is down or hangs
  for more than 5 s misses the event.
- No request size cap (#163): wave 3.
- Artifact versions above 2^63-1 are refused with 422 (Q-40, #170).
- Data is throw-away: every `start-stack.sh` wipes the slot's SQLite file.
- Every transaction, reads included, starts with `BEGIN IMMEDIATE`, so reads are serialised too
  (#172, deferred).
- The event sender differs in details from artifact-store's (#188, deferred); one deadline test
  has a tight timing margin under heavy CPU load (#189, deferred).
