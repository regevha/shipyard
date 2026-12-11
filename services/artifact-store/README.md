# artifact-store

Stores the artifacts that pipeline-runner uploads and serves them back. Each upload of a name becomes the
next integer version of that name (starting at 1); the store computes the SHA-256 of the bytes, checks it
against an optional checksum the uploader sends, keeps the bytes as a file and the metadata in SQLite, and
after each stored upload sends an `artifact.uploaded` event to the dashboard. FastAPI app in `app/main.py`,
routes in `app/routers/artifacts.py`, storage in `app/repos/`, event sender in `app/core/events.py`.

## Run

Needs `uv`. Ports come from the slot: port = 18000 + 10 x `SHIPYARD_SLOT` + 1, so slot 0 is
`http://127.0.0.1:18001` and slot 1 is `http://127.0.0.1:18011` (`scripts/dev/ports.sh` computes it). Inside an
agent worktree the scripts refuse to run without an explicit `SHIPYARD_SLOT`. Slot 0 is the lead's, so an
agent uses the slot the lead assigned it, never 0: `start-stack.sh` wipes `/tmp/shipyard/slot<N>`.

Alone, in the foreground, from the repo root:

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-service.sh artifact-store
```

This runs `uv run --locked uvicorn app.main:app --host 127.0.0.1 --port <18001 + 10 x slot>` from
`services/artifact-store/`.
Without the dashboard running, uploads still work; their events are dropped (see Known limits).

In the stack (all four services, background processes), from the repo root:

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-stack.sh
SHIPYARD_SLOT=<your slot> scripts/dev/stop-stack.sh
```

`start-stack.sh` first stops a stack already running in the slot, then wipes the slot's data dir, so every
start begins with no artifacts. Logs and pid files are in the data dir.

Environment variables read by the service (`app/core/config.py`):

| Variable | Default (worked example: slot 0) |
| --- | --- |
| `SHIPYARD_SLOT` | `0` |
| `SHIPYARD_DATA_DIR` | `/tmp/shipyard/slot<SHIPYARD_SLOT>` |
| `ARTIFACT_STORE_DATABASE_URL` | `sqlite:///<data dir>/artifact_store.db` |
| `DASHBOARD_URL` | `http://127.0.0.1:<18000 + 10 x slot + 3>` (18003) |

Blob files go to `<data dir>/artifact_store_blobs/`.

## Test

From `services/artifact-store/`:

```bash
uv sync --locked
uv run pytest -q
uv run pytest --cov=app --cov-report=term-missing   # coverage gate: fail_under in pyproject.toml
uv run ruff check .
uv run ruff format --check .
uv run mypy
```

Tests use an in-memory database and a `tmp_path` data dir, never the slot's files, and a fake transport for
the event sender. `tests/test_contract_conformance.py` compares `app.openapi()` with
`contracts/api-artifact-store.yml`. `app/errors.py`, `tests/openapi_conformance.py`,
`tests/test_shared_errors.py` and `tests/test_shared_openapi_conformance.py` are verbatim copies of files in
`shared/`; change them only through the `platform` area (CI checks the copies).

## Interfaces

Provides (contract: `contracts/api-artifact-store.yml`; errors: `contracts/errors.yml`):

- `POST /artifacts/{name}?build_id=<uuid>` (`uploadArtifact`): raw bytes as `application/octet-stream`, at
  most 100 MiB, optional `X-Checksum-SHA256` header; answers 201 with the stored version's metadata
  (`Artifact` in `contracts/events.yml`).
- `GET /artifacts/{name}/versions/{version}` (`downloadArtifact`): the stored bytes, with their checksum in
  `X-Checksum-SHA256`.

Sends: the `artifact.uploaded` event (`ArtifactUploaded` in `contracts/events.yml`) to the dashboard's
`POST /events` (`contracts/api-dashboard.yml`), after the upload is committed and without making the upload
wait for it.

Calls: only the dashboard (that event). It does not call pipeline-runner: `build_id` is recorded as sent and
not checked (Q-17). Callers: pipeline-runner uploads; anyone may download (the demo uses curl).

Data: one SQLite table `artifacts` (one row per version, never updated or deleted) plus one blob file per
version under the data dir; see [DATA_MODEL.md](DATA_MODEL.md). The data model is internal to this service,
not a contract.

## Known limits

- No authentication for clients or between services (Q-09, decided in #29); revisited in wave 3.
- Data is throw-away: tables are created at startup with no migrations, and every `start-stack.sh` wipes the
  slot's data dir, blobs included.
- Events are plain HTTP calls, no queue until wave 3 (Q-27): up to three tries within 5 s, then the event is
  dropped (also when more than 1000 are pending, and pending ones at shutdown), so the dashboard can miss
  an upload. A hanging dashboard no longer delays uploads (Q-42, #171).
- Concurrent uploads of one name can answer 500 "could not assign a version" after 10 lost version races
  (#192, rare case, ignored until the end of wave 3).
- Versions are capped at 2^63-1; an upload that would need a larger one stores nothing and answers 500, and a
  larger `{version}` in a download is 422 (Q-40; dashboard side in #170).
- A failed build can still show an artifact: when the runner's upload times out after the store saved the
  bytes, the build fails but the version stays stored and listed (#131, decided by the project owner).
- Upload hashing and buffering run on the event loop, so a 100 MiB upload can delay other requests; any
  `Content-Type` is accepted; bytes are written twice (spool, then blob); the database URL is read in
  `app/core/config.py`, not in `app/repos/engine.py` as environment.md says (#165, deferred).
- A crash between writing the blob and committing the row can leave an orphan blob file (DATA_MODEL.md).
- Downloads always send the whole file: no `Range` support (the contract has no 206).
- The event sender differs in details from release-service's (#188, deferred to wave 3).
