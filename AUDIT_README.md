Audit note — Documentation review performed

What I reviewed
- Source files under `src/taskflow/` (task, queue, worker, scheduler, retry, metrics, utils, config, __main__)
- Examples in `examples/`
- Unit tests in `tests/`
- `requirements.txt` and `.env.example`
- Existing `README.md` (short project header)

What was missing (summary)
- Installation/setup instructions
- Usage and quickstart guidance (examples and running the worker)
- Clear configuration / environment-variable documentation and defaults
- API summary/reference for the main public surfaces
- Notes about implementation limitations and TODOs visible in the code
- Test-run instructions and contribution pointers

Files I produced
- `README_backup.md` — unchanged snapshot of the original README
- `README.md` — expanded, code-accurate documentation (installation, config, API, examples, limitations, tests)
- `doc_validation.md` — list of missing docs, where they were added, and severity justification

How to verify completeness
1. Read the new `README.md` and confirm each section references code in `src/taskflow/` or the examples. The README was written only from repository contents.
2. Run the example scripts to confirm the quickstart steps:
   - `python examples/basic_usage.py`
   - `python examples/scheduled_tasks.py`
3. Run unit tests with `pytest` to confirm the test instructions.
4. Inspect code comments and TODOs (e.g. `queue.py`, `scheduler.py`, `worker.py`) and verify the README lists the same limitations.

If you want, I can also add a brief `CONTRIBUTING.md` and a `LICENSE` placeholder — tell me if you want those files created.