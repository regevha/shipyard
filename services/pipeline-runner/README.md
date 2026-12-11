# pipeline-runner

Runs a pipeline definition (a name and a list of steps) step by step and reports each step's result.
Steps are simulated: a step's `command` is recorded but never executed; a command of exactly `fail`
fails, anything else passes, and the run stops at the first failed step. When every step has passed, the
runner uploads one fake artifact named after the pipeline to artifact-store, then marks the run `passed`
(or `failed` with `artifact upload failed`). It tells the dashboard about each run with two events.
FastAPI app in `app/main.py`, HTTP routes in `app/routers/runs.py`, run logic in `app/core/runner.py`,
event sender in `app/core/events.py`, SQL in `app/repos/`. Service index 0 in the port formula.

## Run

From the repository root. Slot 0 is the lead's; inside an agent worktree the scripts refuse to run
without an explicit `SHIPYARD_SLOT`. Port = 18000 + 10 x slot + 0, so slot 0 serves on
`http://127.0.0.1:18000`.

The whole stack (all four services, plain uvicorn processes, logs and pids in `/tmp/shipyard/slot<N>/`;
every start wipes that slot's data):

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-stack.sh
SHIPYARD_SLOT=<your slot> scripts/dev/stop-stack.sh
```

This service alone, in the foreground (runs `uv run --locked uvicorn app.main:app --host 127.0.0.1
--port 18000` from `services/pipeline-runner/`):

```bash
SHIPYARD_SLOT=<your slot> scripts/dev/start-service.sh pipeline-runner
```

Alone, the other services are not there: a run whose steps all pass then fails with
`artifact upload failed` (nothing answers on artifact-store's port), and its events are dropped.

Environment (read at startup by `app/core/config.py`):

| Variable | Default |
| --- | --- |
| `SHIPYARD_SLOT` | `0` |
| `SHIPYARD_DATA_DIR` | `/tmp/shipyard/slot<SHIPYARD_SLOT>` |
| `PIPELINE_RUNNER_DATABASE_URL` | `sqlite:///<data dir>/pipeline_runner.db` |
| `ARTIFACT_STORE_URL` | `http://127.0.0.1:<18001 + 10 x slot>` |
| `DASHBOARD_URL` | `http://127.0.0.1:<18003 + 10 x slot>` |
| `PIPELINE_RUNNER_UPLOAD_TIMEOUT_SECONDS` | `10` (timeout of the one upload attempt) |
| `PIPELINE_RUNNER_STEP_SECONDS` | `0.5` (simulated duration of each step) |

The scripts (`scripts/dev/ports.sh`) export the slot's ports, the four `*_URL` variables and
`SHIPYARD_DATA_DIR`. The last two variables are this service's own and are not set by the scripts.

## Test

From `services/pipeline-runner/`:

```bash
uv sync --locked
uv run pytest -q
uv run pytest --cov=app --cov-report=term-missing   # coverage gate: fail_under = 85 (pyproject.toml)
uv run ruff check .
uv run ruff format --check .
uv run mypy
```

Tests use an in-memory SQLite database and fake the other services with `httpx.MockTransport`
(`create_app(settings, transport, sleep, events)` in `app/main.py`). `tests/test_contract_conformance.py`
compares `app.openapi()` with `contracts/api-pipeline-runner.yml`. `app/errors.py`,
`tests/openapi_conformance.py`, `tests/test_shared_errors.py` and `tests/test_shared_openapi_conformance.py`
are verbatim copies of files in `shared/` (CI checks this with `scripts/ci/check_shared_copy.py`); change
them only in `shared/`, through a `platform` task.

## Interfaces

Provides (contract: [`contracts/api-pipeline-runner.yml`](../../contracts/api-pipeline-runner.yml);
errors are the envelope of [`contracts/errors.yml`](../../contracts/errors.yml)):

- `POST /runs` (`startRun`): accepts a `PipelineDefinition`, answers 202 with the new `Run` at once and
  runs it in the background. 422 `validation_failed` for an invalid definition (bad pipeline name,
  duplicate step names, ...).
- `GET /runs/{build_id}` (`getRun`): the `Run` with its status and per-step results; 404 if unknown, 422
  if `build_id` is not a UUID.

No authentication. The contract lists no service that calls pipeline-runner: any client may.

Sends (schemas in [`contracts/events.yml`](../../contracts/events.yml)), to the dashboard's `POST /events`
([`contracts/api-dashboard.yml`](../../contracts/api-dashboard.yml)):

- `build.started`, when a run's first step starts.
- `build.finished`, when a run ends, passed or failed (after the upload when every step passed).

Each event gets one `event_id`, reused on retries: up to 3 attempts within 5 s, retrying only on a network
error, a timeout or a 5xx, then the event is logged and dropped. Sending never blocks a run.

Calls: artifact-store `POST /artifacts/{pipeline_name}?build_id=<build_id>`
([`contracts/api-artifact-store.yml`](../../contracts/api-artifact-store.yml)), once per run whose steps all
passed, no retry; only a 201 counts as success. Receives no events.

**Data.** Two tables, `runs` and `run_steps`, in a SQLite file, created at startup with
`metadata.create_all` (no migrations yet; the data is throw-away). Columns, statuses and keys are in
[`DATA_MODEL.md`](DATA_MODEL.md).

## Known limits

From [`docs/DEMO.md`](../../docs/DEMO.md) "Known limitations" and open issues:

- No authentication for clients or between services (Q-09); wave 3.
- Steps are simulated, commands are never executed (Q-19, Q-33).
- One upload attempt, no retry; a failed or timed-out attempt fails the run with `artifact upload failed`
  ([#120](https://github.com/regevha/shipyard/issues/120)). The 10 s timeout applies per httpx phase, not to
  the whole upload, so a store that trickles bytes can keep a run `running` longer
  ([#167](https://github.com/regevha/shipyard/issues/167)).
- A failed build can still leave a stored artifact when the upload times out after the store saved the
  bytes ([#131](https://github.com/regevha/shipyard/issues/131), decided: accepted).
- Events are plain HTTP calls, no queue until wave 3: a dashboard that is down or hangs for more than 5 s
  misses events ([#171](https://github.com/regevha/shipyard/issues/171)).
- Simulated steps and the upload run on the request-handler threads (FastAPI background tasks), so under
  load they can delay other requests; they move off those threads with the queue in wave 3 (Q-42).
- An unexpected error inside a run fails it with `failure_reason` `internal error` and `failed_step` null
  ([#167](https://github.com/regevha/shipyard/issues/167), Q-41). If even that write fails (database gone),
  the run stays `running` (ignored until the end of wave 3).
- No request size cap on `POST /runs`: a 3000-step definition is accepted
  ([#163](https://github.com/regevha/shipyard/issues/163), [#167](https://github.com/regevha/shipyard/issues/167));
  wave 3.
- `GET /runs/{build_id}` accepts non-canonical UUID forms (uppercase, no hyphens, `urn:uuid:`); an unknown
  one answers 404, not 422 ([#167](https://github.com/regevha/shipyard/issues/167)).
- No cancel and no re-run of a run (Q-20).
- SQLite only, data wiped by every `start-stack.sh`; no migrations until the database decision.
