# TaskFlow

A compact, developer-focused background task framework (in-memory first) with priorities, retries, scheduling, and a small metrics surface.

This README documents how to install, configure, run, and integrate with TaskFlow — strictly reflecting the code and tests in this repository.

---

## Quick facts ✅

- Language: Python
- Entry point (worker): `python -m taskflow.worker`
- Default storage: in-memory (`MemoryBackend`) — **not durable**
- Optional durable backend: `redis` (requires a running Redis and `redis` package)
- PostgreSQL backend: mentioned in code but **not implemented** (raises `NotImplementedError`)

---

## Table of contents

1. Overview
2. Installation
3. Configuration (environment variables)
4. Quick start (examples)
5. Core API reference (Task, TaskQueue, Worker, Scheduler)
6. Backends & limitations
7. Retry, scheduling and metrics behavior
8. Testing
9. Known limitations & gotchas
10. Where documentation is intentionally missing (and why)

---

## 1) Overview

TaskFlow provides primitives to submit, schedule and process background jobs. It is designed for developer testing and small deployments; production-readiness depends on choosing a durable backend (e.g. Redis) and addressing documented limitations.

Key components (public API):
- `Task` — unit of work
- `TaskQueue` — submit/manage tasks
- `Worker` / `WorkerPool` — execute tasks
- `Scheduler` / `Schedule` — delayed & recurring tasks
- `Backend` implementations — `MemoryBackend`, `RedisBackend`
- `metrics` — in-memory metrics collector

All behavior documented below is derived from the code in `src/taskflow/` and verified by the tests in `tests/`.

---

## 2) Installation

Prerequisite: Python 3.8+ (tests and code assume modern stdlib features).

Install runtime dependencies (only the ones required by the features you use):

```bash
# install required extras for Redis/Postgres when needed
pip install -r requirements.txt
```

Notes:
- `redis` is required only for the Redis backend.
- `psycopg2-binary` is listed in requirements but **the Postgres backend is not implemented** in code (see Backends & limitations).

---

## 3) Configuration — environment variables

All configuration is read from environment variables via `taskflow.config.Config`.

Important variables (and defaults):

- `TASKFLOW_WORKERS` (default: `4`) — number of workers used by `WorkerPool`
- `TASKFLOW_BACKEND` (default: `memory`) — storage backend: `memory`, `redis`, `postgres`
- `TASKFLOW_RETRY_LIMIT` (default: `3`) — default retry attempts for tasks
- `TASKFLOW_PRIORITY_MODE` (default: `standard`) — priority behaviour (string present in config)
- `REDIS_URL` (default: `redis://localhost:6379/0`) — Redis connection URL
- `DATABASE_URL` (default: unset) — Postgres DSN (backend not implemented)
- `TASKFLOW_ENV` (default: `development`) — affects validations (production is stricter)
- `TASKFLOW_METRICS` (default: `false`) — set to `true` to enable in-process metrics
- `TASKFLOW_STRICT` (default: `false`) — opt-in strict validations

These defaults and behaviours are implemented in `src/taskflow/config.py`.

---

## 4) Quick start (run the examples)

Run the basic example (uses `MemoryBackend`):

```bash
python examples/basic_usage.py
```

Run the scheduler example (shows delayed/recurring tasks):

```bash
python examples/scheduled_tasks.py
```

Start worker(s) via module entrypoint (CLI args override env vars):

```bash
python -m taskflow.worker --workers 2 --backend memory
# or use environment variable
TASKFLOW_WORKERS=2 TASKFLOW_BACKEND=memory python -m taskflow.worker
```

---

## 5) Core API (concise reference)

All APIs below are implemented in `src/taskflow/` — this is a focused reference (not exhaustive docs).

Task
- Class: `taskflow.task.Task`
- Important fields: `handler` (dotted path), `payload` (dict), `priority` (str|int), `max_retries`, `timeout`, `scheduled_at`, `metadata`.
- Behavior:
  - `handler` must be a dotted path in production (`TASKFLOW_ENV=production`) — otherwise allowed in development.
  - `is_ready()` checks `pending` + `scheduled_at` (if set).
  - `can_retry()` consults `RETRYABLE_STATES = ["failed", "timeout"]` and configured retry limit.
  - `mark_started()`, `mark_completed()`, `mark_failed(error)`, `reset_for_retry()` implement lifecycle transitions.

TaskQueue
- Class: `taskflow.queue.TaskQueue`
- Key methods: `submit(task) -> task_id`, `submit_batch(tasks)`, `get_task(id)`, `get_status(id)`, `cancel(id)`, `retry(id)`, `list_pending()`, `list_failed()`, `get_queue_depth()`.
- Hooks: supported events are `before_submit`, `after_submit`, `before_complete`, `after_complete` (register with `register_hook`).
- Cancellation only succeeds for tasks in `pending` state.
- Manual `retry()` resets task state to `pending` and clears the error (it does not reset attempt count implicitly).

Worker / WorkerPool
- `Worker` polls the backend and executes handlers loaded by `load_handler()`.
- Execution runs in a `ThreadPoolExecutor` and observes a timeout (`Task.timeout` or global `TASK_TIMEOUT` default 300s).
- Exceptions raised by the handler mark the task `failed`; worker will schedule retries where `Task.can_retry()` returns `True`.
- `WorkerPool` starts multiple `Worker` instances in threads (default workers from config).

Scheduler
- `Schedule` supports `ONCE`, `INTERVAL`, `CRON` types. `CRON` is a placeholder (cron parsing not implemented).
- `Scheduler.run_pending()` must be called periodically (example in `examples/scheduled_tasks.py`).

Backends
- Provided: `MemoryBackend`, `RedisBackend` (factory: `get_backend()` uses `TASKFLOW_BACKEND`).
- `MemoryBackend` is for development/testing only (data lost on restart).
- `RedisBackend` persists tasks but has documented race-conditions in `pop()` — see Known limitations.

Retry policies
- Implemented policies: `ExponentialBackoff` (default), `LinearBackoff`, `NoRetry`, `ConditionalRetry`.
- `get_default_policy()` currently returns `ExponentialBackoff` (config hook not implemented).

Metrics
- In-memory `MetricsCollector` available as `taskflow.metrics.metrics`.
- Enable with `TASKFLOW_METRICS=true` (data is not exported by default).

Utilities
- `RateLimiter`, `TaskDeduplicator`, `generate_task_id()` and other helpers exist in `taskflow.utils`.

---

## 6) Backends & operational notes

MemoryBackend
- Use for development and unit tests only; not durable.

RedisBackend
- Requires `redis` library and a running Redis instance.
- The `pop()` implementation contains a non-atomic sequence (code comment: "not fully atomic — there's a race condition here"). Take caution under high contention.

Postgres
- The code references a Postgres backend but raises `NotImplementedError` in `get_backend()` — do not expect a working Postgres backend.

---

## 7) Retry, scheduling and metrics — important details

Retries
- Default retry limit: `3` (see `Config` and ADR-002).
- Backoff: exponential (base 2), capped at 3600s.
- Retry eligibility: tasks in `failed` or `timeout` states.
- Edge cases: the code and tests contain TODOs and skipped tests around exact attempt-count semantics and re-queueing behavior; these are documented in Known limitations below.

Scheduling
- `Scheduler` will create `Task` objects and submit them to the queue. You must call `run_pending()` periodically.
- `CRON` support is a placeholder — cron expressions are not parsed.

Metrics
- Collected in-process only; enable with `TASKFLOW_METRICS=true`.
- Metrics are lost on restart unless you export them yourself.

---

## 8) Testing

Run the test-suite locally:

```bash
pip install -r requirements.txt
pytest -q
```

Notes:
- Tests that require Redis/Postgres are marker-tagged; run them only if the service is available.
- Several tests are intentionally skipped because the behavior is underspecified in code — see the `tests/` directory for details.

---

## 9) Known limitations & recommended cautions ⚠️

These are direct observations from the implementation and test-suite (no speculation):

- Redis `pop()` is not atomic and may exhibit race conditions under contention (see `src/taskflow/queue.py`).
- PostgreSQL backend is referenced but not implemented (`NotImplementedError`).
- Some retry behaviors are ambiguous (off-by-one in attempt counting, whether `reset_for_retry()` resets attempt); tests are skipped for these cases.
- `Scheduler.cron` is not implemented — cron-like scheduling is a placeholder.
- Metrics are in-memory only and not exported by default.
- `WorkerPool` uses threads (not processes) — CPU-bound handlers may be limited by Python threads.

---

## 10) Missing documentation (what I DID NOT find in the repo)

The repository is missing these developer-facing documents (I list them here and the code locations that motivate them):

- `CONTRIBUTING.md` — tests reference it in skipped tests; contributor workflow and expectations are not documented. (Severity: Medium)
- Detailed configuration reference (env vars + their effect) — present only implicitly in code; a single canonical table was missing. (Severity: Medium)
- Operational runbook (how to run in production, Redis caveats, metrics exporting). (Severity: High for production users)
- API reference for public classes/methods (concise signatures & return values). (Severity: Medium)
- Clarification of retry semantics & edge-cases (tests/skipped tests and ADR-002 point to ambiguities). (Severity: High)

See `doc_validation.md` and `AUDIT_README.md` for the full evaluator output and verification steps.

---

## Where to go next

- Read `examples/` for runnable snippets that match the documented API.
- Run `pytest -q` to confirm behavior matches the docs.
- If you plan to use Redis in production, run stress tests and review `src/taskflow/queue.py::RedisBackend.pop` for the noted race condition.

---

If anything in this README contradicts your expectations, open an issue with a short reproduction (include example code and exact environment variables). Thank you.