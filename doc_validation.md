# Documentation validation — TaskFlow

This file maps the missing documentation items I found to the sections I added in `README.md`, and gives short validation steps a new developer can follow to confirm the documentation matches the code.

Summary (high-level)
- Scanner scope: all files under `src/`, `examples/`, `tests/`, and `docs/adr/`.
- Primary gaps found: configuration reference, CLI & examples, retry semantics, operational/runbook guidance, CONTRIBUTING.md.

---

1) Missing documentation: Configuration reference (env vars, defaults)
- Severity: Medium
- Why required: Several runtime behaviours (backend selection, retry limits, metrics, strict/production validations) are controlled exclusively via env vars in `src/taskflow/config.py`.
- Evidence in code:
  - `src/taskflow/config.py`: `self.workers = int(os.getenv("TASKFLOW_WORKERS", "4"))`, `self.backend = os.getenv("TASKFLOW_BACKEND", "memory")`, `self.redis_url = os.getenv("REDIS_URL", "redis://localhost:6379/0")`, etc.
- README section added: `3) Configuration — environment variables`
- How to validate quickly:
  - Inspect `src/taskflow/config.py` and confirm every env var listed in that file appears in the README table.
  - Example: run `python -c "from taskflow.config import Config; print(Config().workers)"` to confirm default `4`.

2) Missing documentation: CLI & runnable examples (how to start worker, run examples)
- Severity: Low→Medium (developer UX)
- Why required: The repository exposes a module entrypoint and example scripts but had no top-level usage instructions.
- Evidence in code:
  - `src/taskflow/__main__.py` contains CLI args `--workers/-w` and `--backend/-b` and shows `python -m taskflow.worker` usage.
  - `examples/basic_usage.py` and `examples/scheduled_tasks.py` are runnable examples used by tests.
- README sections added: `4) Quick start (run the examples)` and `5) Core API (concise reference)` (example snippets refer to `examples/`).
- How to validate quickly:
  - Run `python examples/basic_usage.py` and `python examples/scheduled_tasks.py` — they should execute with the in-memory backend.
  - Run `python -m taskflow.worker --workers 1 --backend memory`.

3) Missing documentation: API reference for public classes/methods
- Severity: Medium
- Why required: Consumers need concise method signatures and behavioral notes (e.g., what `retry()` does, hook events).
- Evidence in code:
  - Public classes and methods in `src/taskflow/{task.py,queue.py,worker.py,scheduler.py,metrics.py}`.
  - Hook names present in `TaskQueue._hooks` and used by `TaskQueue._run_hooks` (registration API exists).
- README sections added: `5) Core API (concise reference)` (includes Task, TaskQueue, Worker, Scheduler, Backends, Retry policies, Metrics).
- How to validate quickly:
  - Cross-check README method descriptions with the actual signatures in `src/taskflow/` (examples and unit tests exercise these APIs).

4) Missing documentation: Retry semantics & edge-cases
- Severity: High
- Why required: Retry behavior affects correctness and cost — tests are skipped where behavior is ambiguous.
- Evidence in code/tests/ADR:
  - `src/taskflow/task.py`: `can_retry()`, `get_retry_delay()`, `reset_for_retry()` — implementation details that influence retry semantics.
  - `src/taskflow/retry.py` and `docs/adr/002-retry-mechanism.md` describe intended policy but code/tests show TODOs and skipped tests for exact semantics.
  - `tests/test_worker.py` and `tests/test_task.py` contain `@pytest.mark.skip` entries referencing unclear behavior.
- README sections added: `7) Retry, scheduling and metrics — important details` and `9) Known limitations & recommended cautions`.
- How to validate quickly:
  - Run the relevant unit tests: `pytest tests/test_task.py::TestTask::test_task_can_retry -q` and inspect the `Task` implementation for attempt-count semantics.
  - Review `docs/adr/002-retry-mechanism.md` (already present) against the code paths in `Worker._handle_failure()` and `Task.reset_for_retry()`.

5) Missing documentation: Operational runbook / production guidance
- Severity: High (for operators)
- Why required: There are backend-specific caveats (Redis race conditions), metrics are in-memory, and the Postgres backend is not implemented.
- Evidence in code/tests:
  - `src/taskflow/queue.py` (RedisBackend.pop) contains a comment about non-atomicity and `get_backend()` raises `NotImplementedError` for postgres.
  - `src/taskflow/metrics.py` stores metrics in memory only.
- README sections added: `6) Backends & operational notes`, `9) Known limitations & recommended cautions`.
- How to validate quickly:
  - For Redis: set `TASKFLOW_BACKEND=redis` and point `REDIS_URL` to a test instance; review `src/taskflow/queue.py` for the pop sequence and test under contention if desired.
  - Confirm metrics are only in-process by setting `TASKFLOW_METRICS=true` and observing that `taskflow.metrics.metrics.get_recent_tasks()` returns data only for the running process.

6) Missing documentation: CONTRIBUTING.md (project contribution guidelines)
- Severity: Medium
- Why required: Tests reference `CONTRIBUTING.md` in skipped tests, and contributors need guidance on expectations and how to run or add tests.
- Evidence in code/tests:
  - `tests/test_task.py` and `tests/test_worker.py` include `@pytest.mark.skip(reason="Behavior unclear - see CONTRIBUTING.md")` indicating the repo expects contributor guidance that does not exist.
- README: I added an explicit note under `10) Missing documentation` calling this out.
- How to validate quickly:
  - Search the repository for references to `CONTRIBUTING.md` (e.g., `grep -R "CONTRIBUTING.md" -n`) — confirm the file is absent.

---

How the README additions enable a new developer to proceed (short checklist)

1. Understand the project
   - Read `README.md` (Overview + Quick facts) and `docs/adr/002-retry-mechanism.md` for design intent.
2. Run the project locally
   - `pip install -r requirements.txt`
   - `python examples/basic_usage.py` (in-memory)
   - `python -m taskflow.worker --workers 1 --backend memory`
3. Use the exposed APIs correctly
   - Follow `README.md` examples (Task creation, `TaskQueue.submit`, `Worker` usage) and cross-check with `examples/basic_usage.py` and unit tests.
4. Verify behavior described in docs
   - `pytest -q` (unit tests exercise the public surface);
   - For Redis-specific behavior, run redis-marked tests only when Redis is available (`pytest -m redis`).

---

Files added by this documentation task
- `README_backup.md` — byte-for-byte copy of the original short README
- `README.md` — expanded, code-accurate documentation
- `doc_validation.md` (this file)
- `AUDIT_README.md` — reviewer-facing audit checklist (generated alongside this file)

If you want, I can now (A) open a draft `CONTRIBUTING.md` that contains the missing contributor-level guidance, and (B) propose small changes to the code/tests to remove ambiguity in retry semantics (separate PR). Let me know which you'd prefer next.
