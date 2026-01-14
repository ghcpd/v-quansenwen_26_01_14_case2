# Documentation Validation — TaskFlow

This document lists missing documentation items that were identified, the sections added to `README.md`, and short validation steps showing how a new developer can now:
- Understand the project
- Use the exposed APIs correctly

---

## Missing documentation items (identified)

1. Setup / Installation (Severity: High)
   - Missing: how to install requirements and any runtime dependencies (Redis for Redis backend).
   - Evidence: `requirements.txt` exists and Redis backend uses `redis` module (`src/taskflow/queue.py: RedisBackend.__init__`).
   - README section added: **Installation** and **Running workers (CLI)**.

2. CLI and environment configuration (Severity: High)
   - Missing: `python -m taskflow.worker` usage and available CLI args and environment variables.
   - Evidence: `src/taskflow/__main__.py` defines CLI --workers and --backend and reads environment variables in `src/taskflow/config.py`.
   - README section added: **Running workers (CLI)** with env var defaults.

3. API Reference for core classes (Severity: High)
   - Missing: clear descriptions of `Task`, `TaskQueue`, `Worker`, `Backends` and their public methods.
   - Evidence: implementations and docstrings in `src/taskflow/task.py`, `queue.py`, `worker.py`.
   - README sections added: **Core concepts & API**, covering Task, TaskQueue, Backends, Worker.

4. Retry semantics and known ambiguities (Severity: High)
   - Missing: explanation of retry decision, backoff and known open questions.
   - Evidence: ADR `docs/adr/002-retry-mechanism.md`, tests with skipped retry tests, and code in `src/taskflow/retry.py` and `Task.can_retry()`.
   - README sections added: **Retry policies** and **Known limitations & behavior notes** referencing ADR and tests.

5. Examples and handler contract (Severity: Medium)
   - Missing: concrete examples showing how to submit tasks and what handler functions should look like.
   - Evidence: `examples/basic_usage.py` and `examples/handlers.py` exist but were not referenced in top-level README.
   - README sections added: **Examples** with sample usage and notes about handler signature.

6. Metrics and feature flags (Severity: Medium)
   - Missing: how to enable and use metrics and feature flags like `TASKFLOW_METRICS` and `TASKFLOW_STRICT`.
   - Evidence: `src/taskflow/config.py` and `src/taskflow/metrics.py` show flags and metrics API.
   - README sections added: **Metrics** and environment variable reference in **Running workers (CLI)**.

7. Limitations / Unimplemented features (Severity: Medium)
   - Missing: explicit statement of known limitations (non-atomic Redis pop, unimplemented Postgres backend, and retry edge cases).
   - Evidence: comments and `NotImplementedError` in `src/taskflow/queue.py` and comments in `worker.py` and tests that are skipped.
   - README sections added: **Known limitations & behavior notes**.

8. Testing instructions (Severity: Low)
   - Missing: how to run tests and note about Redis-dependent tests.
   - Evidence: `tests/` folder with pytest tests and comments about Redis.
   - README section added: **Testing**.

---

## How a new developer can validate the documentation

- Install dependencies: `python -m pip install -r requirements.txt` (see Installation).
- Run the example: `python examples/basic_usage.py` to see TaskQueue + Worker behavior (see Examples).
- Start workers in a separate terminal: `python -m taskflow.worker` (see Running workers).
- Submit tasks programmatically using `Task` and `TaskQueue` (see Core concepts & API). Example snippet is provided in README.
- Run tests: `pytest -q` (see Testing).

These steps exercise the code paths mentioned in README and will demonstrate the documented behavior (submission, execution, prioritization, retries, metrics).

---

