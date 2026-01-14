TaskFlow
========

A small, developer-focused framework for background job processing. TaskFlow provides an in-process memory backend for development and a Redis-backed backend for production, plus primitives for task submission, worker execution, retries, scheduling and basic metrics.

This README documents how to set up, run, and use the project based strictly on the code in this repository.

Key points
- Package exports: `Task`, `TaskQueue`, `Worker` (single), `WorkerPool`, `Scheduler`, `Schedule`, `ScheduleType`, and `Config`.
- Examples live in the `examples/` folder and demonstrate submission, handlers, and scheduling.
- Unit tests are under `tests/` and run with `pytest`.

Requirements
- Python 3.8+ (code uses dataclasses and typing features)
- Optional runtime dependencies (listed in `requirements.txt`): `redis`, `psycopg2-binary`, `pydantic`, `python-dotenv`.

Installation

1. Create a virtual environment and install test/runtime deps:

    python -m venv .venv
    source .venv/bin/activate   # on Windows use: .\.venv\Scripts\activate
    pip install -r requirements.txt

2. The project is a plain Python package under `src/taskflow`. To use it from this repo add the project root to `PYTHONPATH` or install in editable mode:

    pip install -e .

Running the examples

- Basic usage (in-memory backend):

    python examples/basic_usage.py

- Scheduled tasks demo:

    python examples/scheduled_tasks.py

The examples use the in-memory backend (`MemoryBackend`) and are safe for local experimentation.

Command-line worker

Run workers with the module entry point. Supported flags (from `src/taskflow/__main__.py`):

- `--workers, -w` : override number of workers
- `--backend, -b` : choose backend (`memory`, `redis`, `postgres`)

Example:

    python -m taskflow  # starts default WorkerPool (reads env or defaults)

Configuration (environment variables)

Configuration is read by `taskflow.config.Config`. The code defines defaults and environment variables; the repository includes `.env.example` documenting these variables.

Important configuration options (with code defaults):

- `TASKFLOW_WORKERS` (default: 4)
- `TASKFLOW_BACKEND` (default: "memory") — supported backends in code: `memory`, `redis`. `postgres` is referenced but raises NotImplementedError.
- `TASKFLOW_RETRY_LIMIT` (default: 3)
- `TASKFLOW_PRIORITY_MODE` (default: "standard")
- `REDIS_URL` (default: `redis://localhost:6379/0`)
- `DATABASE_URL` (no default; referenced but Postgres backend not implemented)
- `TASKFLOW_ENV` (default: "development")
- `TASKFLOW_METRICS` (default: false) — when true, the in-memory metrics collector is enabled
- `TASKFLOW_STRICT` (default: false) — enables additional validation in `TaskQueue._validate_task`

API reference (behavior derived from code)

Core types
- Task (src/taskflow/task.py)
  - Create with: `Task(handler="module.func", payload={...}, priority="normal")`.
  - Properties: `task_id`, `handler`, `payload`, `priority`, `max_retries`, `timeout`, `scheduled_at`, `metadata`.
  - Methods: `is_ready()`, `is_active()`, `can_retry()`, `get_retry_delay()`, `mark_started()`, `mark_completed()`, `mark_failed(error)`, `mark_cancelled()`, `reset_for_retry()`, `to_dict()`, `from_dict()`.
  - Notes: `Task.__post_init__` enforces dotted handler paths only when `Config.is_production()` is true.

- TaskQueue / Backends (src/taskflow/queue.py)
  - `get_backend()` returns `MemoryBackend` or `RedisBackend` depending on `Config().backend`.
  - `MemoryBackend`: in-memory thread-safe storage — not persistent.
  - `RedisBackend`: stores task JSON and a sorted set queue. The implementation contains comments that `pop` is not fully atomic and `list_tasks` is inefficient (uses SCAN).
  - `TaskQueue` provides: `submit(task)`, `submit_batch(tasks)`, `get_task(task_id)`, `get_status(task_id)`, `cancel(task_id)`, `retry(task_id)` (manual retry), `list_pending()`, `list_failed()`, `get_queue_depth()`, `register_hook(event, callback)`.
  - Hooks supported: `before_submit`, `after_submit`, `before_complete`, `after_complete`.
  - Validation: additional checks in strict mode (`TASKFLOW_STRICT=true`).

- Worker and WorkerPool (src/taskflow/worker.py)
  - `Worker` polls a backend and executes handler functions loaded by dotted path via `load_handler`.
  - Execution uses a `ThreadPoolExecutor` to enforce `timeout` (task.timeout or Config.TASK_TIMEOUT default 300s).
  - Failure handling: `mark_failed` and `can_retry()` lead to retry scheduling. The retry scheduling code updates the task state and `scheduled_at` but contains comments indicating potential issues (the task is updated but may not be re-enqueued correctly).
  - `WorkerPool` spawns `num_workers` threads (the code notes it uses threads currently, not processes).

- Scheduler (src/taskflow/scheduler.py)
  - `Schedule` supports `ONCE`, `INTERVAL`, and a placeholder `CRON` (cron parsing is not implemented; currently treated as a 60s interval).
  - `Scheduler` keeps schedules in memory and submits tasks when due; it must be driven by calling `run_pending()` periodically.

- Retry policies (src/taskflow/retry.py)
  - Provided policies: `ExponentialBackoff`, `LinearBackoff`, `NoRetry`, `ConditionalRetry`.
  - `get_default_policy()` currently always returns `ExponentialBackoff` (config option for choosing policy is TODO in code).

- Metrics (src/taskflow/metrics.py)
  - `metrics = MetricsCollector()` is a global in-memory collector. It records per-task timings and aggregates handler stats. Data is stored in-process and lost on restart.

Utilities
- `taskflow.utils` contains helpers: `generate_task_id`, `parse_handler_path`, `format_duration`, `is_valid_priority`, `RateLimiter`, and `TaskDeduplicator`.
- Deduplicator is process-local only (does not share state between processes/workers).

Limitations and implementation notes (observed in code)
- PostgreSQL backend is referenced but not implemented (raises NotImplementedError in `get_backend`).
- `RedisBackend.pop()` is documented in code as not fully atomic — potential race conditions under contention.
- `RedisBackend.list_tasks()` is inefficient (scans all task keys).
- `Scheduler`'s `CRON` schedule type is a placeholder — cron parsing is not implemented.
- Retry policy selection from configuration is not implemented; the repository provides retry policy classes but no config switch.
- `Worker._schedule_retry()` updates `scheduled_at` and updates the task in the backend but the code comments indicate it may not re-enqueue the task for scheduled execution.
- Metrics are in-memory; production export is not implemented.

Testing

Run the unit tests with pytest:

    pytest

Some tests are skipped with explanatory reasons in the test code (e.g. concurrency and retry-edge tests). See `tests/` for coverage of Task, Queue, Worker behaviors.

What is intentionally not included here

This README only documents features and behaviors that are present in the code. It does not add or speculate about features that are referenced but not implemented (for example: a PostgreSQL backend, cron parsing, or a configured retry-policy selector).

Contribution and review

- There is no `CONTRIBUTING.md` in the repository. If you plan to extend TaskFlow, consult the in-code TODO comments (e.g. retry/backoff config, cron parsing, Postgres backend) and the tests for intended behavior.

License

- No license file is present in the repository; add one if you intend to publish this project.

If anything in this README looks incorrect relative to the code, point it out and I'll adjust the write-up to match the implementation precisely.