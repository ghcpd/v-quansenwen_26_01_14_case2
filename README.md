# TaskFlow

A lightweight Python task processing framework with support for priorities, retries, scheduling, and pluggable storage backends.

---

## Quick overview ✅

- Submit tasks (handler + payload) to a queue and process them with workers.
- Built-in in-memory backend for development and a Redis backend for production-like persistence.
- Supports task priorities, scheduled/delayed execution, retries with backoff, and simple metrics collection.

---

## Installation 🔧

Requirements are listed in `requirements.txt`. Install in a virtualenv:

```bash
python -m pip install -r requirements.txt
```

Note: Redis backend requires a running Redis server and the `redis` package.

---

## Running workers (CLI) ⚙️

Start the worker pool from the package entry point:

```bash
python -m taskflow.worker
```

CLI options (also configurable via environment variables):
- `--workers, -w`: number of workers to spawn (overrides `TASKFLOW_WORKERS`)
- `--backend, -b`: storage backend; allowed values: `memory`, `redis`, `postgres` (postgres backend raises NotImplementedError)

Environment variables (defaults shown):
- `TASKFLOW_WORKERS=4`
- `TASKFLOW_BACKEND=memory`
- `TASKFLOW_RETRY_LIMIT=3`
- `TASKFLOW_PRIORITY_MODE=standard`
- `REDIS_URL=redis://localhost:6379/0`
- `DATABASE_URL` (Postgres DSN, optional)
- `TASKFLOW_ENV=development` (affects strict validations)
- `TASKFLOW_METRICS=false` (set to `true` to enable in-memory metrics)
- `TASKFLOW_STRICT=` (set to `true` to enable stricter validation)

---

## Core concepts & API ✨

### Task

Tasks represent units of work. Key fields and behavior (derived from `src/taskflow/task.py`):

- `handler` (str): dotted import path to a callable (e.g., `myapp.tasks.send_email`). In production (`TASKFLOW_ENV=production`) a dotted path is required.
- `payload` (dict): data passed to the handler when executed.
- `priority` (str|int): name (`"high"`, `"normal"`, etc.) or integer value. Numeric ordering uses higher = higher priority.
- `task_id` (str): generated UUID if not provided.
- `max_retries` (int|None): per-task retry limit; falls back to `TASKFLOW_RETRY_LIMIT` if `None`.
- `timeout` (int|None): per-task timeout in seconds; falls back to global `TASK_TIMEOUT` (300s).
- `scheduled_at` (float|None): unix timestamp for delayed execution.
- `metadata` (dict): arbitrary metadata; TaskFlow uses `_worker`, `_result` and similar keys internally.

State transitions: `pending` → `running` → `completed` or `failed`. `cancelled` can be set for pending tasks.

Serialization: `to_dict()` and `from_dict()` provide storage-friendly formats.

Important implementation notes / caveats:
- `mark_started()` increments the attempt counter. `reset_for_retry()` prepares a task to be retried but does not reset `_attempt` and will raise if task cannot be retried. This behavior is mentioned in tests and ADRs and is a documented ambiguity in the code.

### TaskQueue

Primary interface for submitting and managing tasks (`src/taskflow/queue.py`):

- `TaskQueue(backend=None)`: create a queue; if `backend` is `None`, uses configured backend via `get_backend()`.
- `submit(task: Task) -> task_id`: validates (handler required; strict mode adds more checks) then pushes to backend.
- `submit_batch(tasks: List[Task]) -> List[str]`
- `get_task(task_id) -> Task|None` and `get_status(task_id) -> str|None`.
- `cancel(task_id) -> bool`: cancels only pending tasks.
- `retry(task_id) -> bool`: manual retry; resets `_state` to pending and clears `_error` but does not always reset attempts—see caveats.
- `list_pending()` / `list_failed()` and `get_queue_depth()`.
- Hooks: register callbacks for `before_submit`, `after_submit`, `before_complete`, `after_complete` via `register_hook(event, callable)`.

Validation: strict mode (`TASKFLOW_STRICT=true`) enforces handler format and priority types.

### Backends

- MemoryBackend: in-memory storage intended for development and tests. Not persistent across restarts.
- RedisBackend: persistent Redis-based storage. Notes:
  - Pop implementation is not fully atomic (code comments note a race condition).
  - `list_tasks` is inefficient (scans keys) and intended as an example.
- Postgres backend: `get_backend('postgres')` currently raises `NotImplementedError`.

Factory: `get_backend(backend_type=None)` uses `Config.backend` by default.

### Worker

- `Worker(queue=None, worker_id=None, poll_interval=1.0, max_tasks=None)` polls the backend and executes tasks.
- Handlers are loaded via `load_handler(dotted_path)`; missing handlers raise `HandlerNotFoundError`.
- Execution runs in a `ThreadPoolExecutor` and honors a `timeout` (task or global `TASK_TIMEOUT`). Timeout triggers `FutureTimeoutError` handling.
- On failure, `mark_failed()` is invoked and the worker may schedule a retry if `task.can_retry()` returns `True`.
- Important caveats: `Worker._schedule_retry()` updates `scheduled_at` and task state but comments note it may not re-add tasks to a backend queue consistently for some backends.

### Retry policies

Defined in `src/taskflow/retry.py`:
- `ExponentialBackoff` (default), `LinearBackoff`, `NoRetry`, `ConditionalRetry`.
- `get_default_policy()` currently always returns `ExponentialBackoff` (config option for policy not implemented).

### Utilities

- `utils.generate_task_id`, `parse_handler_path`, `format_duration`.
- `RateLimiter` (token-bucket) and `TaskDeduplicator` (process-local dedupe using a TTL).

### Metrics

- `taskflow.metrics.metrics` is a singleton `MetricsCollector` storing metrics in-memory.
- Enable metrics by setting `TASKFLOW_METRICS=true`.
- API: `metrics.record_start(task_id, handler)`, `metrics.record_success(task_id)`, `metrics.record_failure(task_id, error)` and `metrics.get_handler_stats()`.

---

## Examples 🧾

See `examples/basic_usage.py` and `examples/handlers.py` for runnable examples.
Basic usage pattern:

```python
from taskflow.queue import MemoryBackend
from taskflow import TaskQueue, Task, Worker

backend = MemoryBackend()
queue = TaskQueue(backend=backend)

task = Task(handler="examples.handlers.process_order", payload={"order_id": 1})
queue.submit(task)

worker = Worker(queue=queue, max_tasks=1)
worker.start()
```

Notes: handlers are called with a single argument (the `payload` dict) and must be importable by dotted path.

---

## Testing 🧪

Run unit tests with:

```bash
pytest -q
```

Some tests assume a running Redis instance (those tests are commented/marked in the test suite).

---

## Known limitations & behavior notes ⚠️

These are explicitly visible in the code and tests and should be considered by developers:

- Redis `pop()` is not atomic and can have races under contention (see `RedisBackend.pop` comments).
- `Worker._schedule_retry()` updates `scheduled_at` and task state but may not re-add tasks to a backend queue consistently; this is noted in code comments and some tests are skipped because of the ambiguity.
- Retry attempt counting and whether `max_retries` is inclusive/exclusive is not fully specified (see ADR-002 and skipped tests).
- Postgres backend is not implemented (raises `NotImplementedError`).
- Task deduplication is process-local only; it does not provide cross-process deduplication.

If you plan to use TaskFlow in production, review these sections and the code comments before deploying.

---

## Contributing & reporting issues ✍️

- Tests and examples live under `tests/` and `examples/` respectively.
- The project contains ADRs under `docs/adr/` (e.g., `002-retry-mechanism.md`) that document selected design decisions.

If you find behavior that is unclear or a missing contract (for example, retry semantics), please open an issue and reference the relevant ADR and tests that are currently skipped.

---

## Where to look in the codebase 🔍

- `src/taskflow/` — core implementation
- `examples/` — runnable usage examples
- `tests/` — unit tests that document expected behavior
- `docs/adr/` — architecture decision records

---

