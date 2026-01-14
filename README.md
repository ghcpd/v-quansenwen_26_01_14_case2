# TaskFlow

A small, developer-focused task processing framework with support for priorities, retries, delayed/recurring scheduling and pluggable storage backends.

---

## Quick summary ✅
- Submit units of work as `Task` objects to a `TaskQueue`.
- Run workers with `Worker` / `WorkerPool` to execute handlers (Python callables loaded by dotted path).
- Built-in backends: `MemoryBackend` (testing/dev) and `RedisBackend` (production-ready but with caveats).
- Scheduler for delayed and recurring tasks via `Scheduler` + `Schedule`.

---

## Contents
- Features
- Installation
- Quick start (examples)
- API reference (core classes)
- Configuration (environment variables & defaults)
- Testing
- Known limitations & behavior notes

---

## Features
- Task submission and lifecycle (pending → running → completed/failed/cancelled)
- Priority ordering (string levels and integer priorities)
- Retry support with backoff strategies
- Scheduled (delayed) and recurring tasks
- In-memory and Redis backends
- Worker and WorkerPool for processing
- Lightweight metrics collector (in-memory)

---

## Installation
Requirements: Python 3.8+ and the packages listed in `requirements.txt`.

1. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/Scripts/activate    # Windows (bash.exe)
pip install -r requirements.txt
```

2. (Optional) To use the Redis backend, ensure a Redis server is available and set `REDIS_URL`.

---

## Quick start — run the example
1. Run the basic usage example:

```bash
python examples/basic_usage.py
```

2. Run the scheduler example:

```bash
python examples/scheduled_tasks.py
```

3. Start a worker from the package CLI (runs a WorkerPool):

```bash
python -m taskflow.worker --workers 2 --backend memory
```

---

## Core API (developer-focused) 🔧
All APIs below reflect the current code in `src/taskflow` (no features are invented).

- Task
  - Construct with: `Task(handler: str, payload: dict = {}, priority: str|int = 'normal', ...)`
  - Important methods/properties: `is_ready()`, `mark_started()`, `mark_completed()`, `mark_failed(error)`, `can_retry()`, `get_retry_delay()`, `to_dict()`, `from_dict()`
  - Note: `handler` is a dotted import path in production; simple names are allowed in development.

- TaskQueue
  - Create: `TaskQueue(backend=None)` (default backend comes from `Config`)
  - Submit a task: `queue.submit(task)` → returns `task_id`
  - Inspect tasks: `get_task(task_id)`, `get_status(task_id)`
  - Management: `cancel(task_id)`, `retry(task_id)` (manual retry), `list_pending()`, `list_failed()`
  - Hooks: `register_hook(event, callback)` for events: `before_submit`, `after_submit`, `before_complete`, `after_complete`

- Backends
  - `MemoryBackend` — in-memory store (good for tests/examples; ephemeral)
  - `RedisBackend` — persistent store; uses `redis` client. (See Known limitations for caveats.)
  - Use factory: `get_backend(backend_type)` or pass backend instance to `TaskQueue`

- Worker / WorkerPool
  - `Worker(queue=..., worker_id=..., poll_interval=1.0, max_tasks=None)`
  - `Worker.start()` blocks and polls the backend for tasks
  - `WorkerPool(num_workers=N).start()` launches N workers (threads)
  - Handlers are loaded by dotted path (e.g., `examples.handlers.send_email`)
  - Task execution uses a thread pool per task to enforce `timeout`.

- Scheduler
  - `Schedule(schedule_type, handler, ...)` supports `ONCE`, `INTERVAL`, `CRON` (cron is a placeholder)
  - `Scheduler.add_schedule(id, schedule)` and `run_pending()` to submit due tasks

- Retry policies
  - Implementations present: `ExponentialBackoff`, `LinearBackoff`, `NoRetry`, `ConditionalRetry`
  - Default policy currently maps to `ExponentialBackoff`

- Metrics
  - In-memory `MetricsCollector` singleton exposed as `metrics` in `taskflow.metrics`

---

## Configuration (environment variables) ⚙️
Defaults are implemented in `src/taskflow/config.py`.

- TASKFLOW_WORKERS (default: 4)
- TASKFLOW_BACKEND (default: "memory") — options: `memory`, `redis`, `postgres` (postgres backend not implemented)
- TASKFLOW_RETRY_LIMIT (default: 3)
- TASKFLOW_PRIORITY_MODE (default: `standard`)
- REDIS_URL (default: `redis://localhost:6379/0`)
- DATABASE_URL (no default; used for postgres backend)
- TASKFLOW_ENV (default: `development`) — when `production`, handler path validation is stricter
- TASKFLOW_METRICS (default: false)
- TASKFLOW_STRICT (default: false) — enables stricter validation in `TaskQueue`

Example to run with Redis backend:

```bash
export TASKFLOW_BACKEND=redis
export REDIS_URL=redis://localhost:6379/0
python -m taskflow.worker --workers 2
```

---

## Running tests
Run the test suite with pytest:

```bash
pytest -q
```

The test suite covers `Task`, `TaskQueue`, `MemoryBackend`, and `Worker` behavior used by examples.

---

## Behavior notes & known limitations ⚠️
These are important operational details surfaced from the code (do not assume otherwise):

- Redis pop is not fully atomic — there is a race condition in `RedisBackend.pop()`.
- `MemoryBackend` is ephemeral and intended for development/testing only.
- `postgres` backend is declared in the factory but not implemented (raises NotImplementedError).
- `Schedule.CRON` is a placeholder and currently treated like an interval.
- Retry semantics have subtle behaviors (see `Task.can_retry()`, `Task.reset_for_retry()`): the code and tests show ambiguity about when attempt counters are incremented and whether `reset_for_retry()` resets attempt; tests mark related cases as skipped.
- WorkerPool currently uses threads (not separate processes).
- Metrics are stored in-memory and lost on restart.

If your application requires stronger guarantees (exact-at-most-once / distributed locks), you must provide an external backend or extend the Redis backend for atomic operations.

---

## Examples
- See `examples/basic_usage.py` — demonstrates submitting tasks and running a `Worker`.
- See `examples/scheduled_tasks.py` — demonstrates `Scheduler` with `ScheduleType.ONCE` and `INTERVAL`.
- Example handlers are in `examples/handlers.py`.

---

## Contributing & development
- Run tests: `pytest`
- Code lives under `src/taskflow/` — add tests in `tests/` when changing behavior
- Keep public APIs stable where possible; follow existing patterns for config via environment variables

---

## Where to look in the code (quick map) 🔎
- Core data model: `src/taskflow/task.py`
- Queue & backends: `src/taskflow/queue.py`
- Worker and execution: `src/taskflow/worker.py`
- Scheduling: `src/taskflow/scheduler.py`
- Retry policies: `src/taskflow/retry.py`
- Configuration defaults: `src/taskflow/config.py`
- Examples: `examples/` and tests in `tests/`

---

If you want a focused section added to this README (e.g., full API reference for one class, or a deployment guide), tell me which area and I will add it next. 💡
