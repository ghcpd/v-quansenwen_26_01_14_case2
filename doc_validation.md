# Documentation validation — TaskFlow

This file documents the missing documentation items found, which README sections were added to cover them, and a short validation checklist for a new developer.

## Missing documentation items (identified)
1. Installation / setup guide
   - What was missing: steps to install dependencies, virtualenv, and Redis usage.
   - Why required: developers cannot run examples/tests without dependency instructions.
   - Evidence: no install instructions in original `README.md`; `requirements.txt` and `examples/` indicate dependencies and example usage.
   - Severity: High
   - README section added: "Installation"

2. How to run examples and the worker CLI
   - What was missing: concrete commands to run `examples/basic_usage.py`, `examples/scheduled_tasks.py`, and `python -m taskflow.worker`.
   - Why required: examples demonstrate primary usage and are the fastest way to verify behavior.
   - Evidence: `examples/` exists and `src/taskflow/__main__.py` documents CLI usage.
   - Severity: High
   - README sections added: "Quick start — run the example", "Examples"

3. Configuration and environment variables
   - What was missing: list of env vars, defaults and effect (e.g., `TASKFLOW_BACKEND`, `REDIS_URL`, `TASKFLOW_STRICT`).
   - Why required: runtime behavior depends on configuration; missing docs force trial-and-error.
   - Evidence: `src/taskflow/config.py` defines defaults and env var names.
   - Severity: High
   - README section added: "Configuration (environment variables)"

4. API overview for core classes and methods
   - What was missing: concise reference for `Task`, `TaskQueue`, `Worker`, `Scheduler`, backends, and retry policies.
   - Why required: developers need to know how to construct/inspect tasks and run workers without reading source code.
   - Evidence: core functionality implemented in `src/taskflow/*.py` and exercised in `examples/` and `tests/`.
   - Severity: Medium
   - README section added: "Core API (developer-focused)"

5. Retry semantics and edge cases (behavioral clarity)
   - What was missing: precise explanation of retry counting, `reset_for_retry()` effects, and scheduled retry behaviour.
   - Why required: tests mark retry-related cases as skipped and code contains TODOs/ambiguities; developers need to know expected behavior.
   - Evidence: `task.py`, `worker.py`, and tests (`tests/test_task.py`, `tests/test_worker.py`) contain TODOs and skipped tests related to retry logic.
   - Severity: Medium
   - README section added: "Behavior notes & known limitations"

6. Limitations and guarantees (backend atomicity, persistence)
   - What was missing: warnings about non-atomic Redis pop, ephemeral MemoryBackend, unimplemented Postgres backend, and in-memory metrics.
   - Why required: prevents incorrect assumptions in production deployments.
   - Evidence: comments and TODOs in `queue.py`, `metrics.py`, and `config.py`.
   - Severity: High
   - README section added: "Behavior notes & known limitations"

7. Testing instructions
   - What was missing: how to run the test suite.
   - Why required: enables validation after changes.
   - Evidence: `tests/` directory with pytest files.
   - Severity: Medium
   - README section added: "Running tests"

## Mapping: README sections added
- Installation → covers item 1
- Quick start — run the example → covers item 2
- Core API (developer-focused) → covers item 4
- Configuration (environment variables) → covers item 3
- Behavior notes & known limitations → covers items 5 and 6
- Running tests → covers item 7

## How a new developer can now verify and use the project (short checklist)
1. Install deps and activate virtualenv (see `Installation`).
2. Run `python examples/basic_usage.py` — confirms basic submit/worker flow.
3. Run `python examples/scheduled_tasks.py` — confirms scheduler behavior.
4. Start workers with `python -m taskflow.worker` (see CLI examples).
5. Run `pytest -q` — test suite should pass for the codebase as-is.

---

If you want, I can add a detailed API reference (per-class doc table), or expand the retry semantics section into a formal spec and tests to remove the current ambiguities. Tell me which you'd prefer next. 
