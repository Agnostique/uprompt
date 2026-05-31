# Example adaptation — Python project

Fill the placeholders in `.claude/commands/uprompt.md` like this:

```
- **VERIFY WITH:** `pytest -q && mypy . && ruff check .`
- **PROTECTED — do not touch:** `alembic/versions/**`, `app/core/security.py`, `app/models/**` (schema), anything under `_generated/`.
- **LEGAL / COMPLIANCE:** keep audit-log calls; never log secrets or PII.
- **QUALITY BAR:** pytest green, mypy clean, ruff clean, coverage not reduced.
```

Usage:

```
/uprompt the CSV import drops rows with a trailing comma — fix and add a test
/uprompt cache the get_user() call, it hits the DB on every request
/uprompt the retry backoff is linear, make it exponential with jitter
```

The command reads the relevant modules, finds the root cause, applies the fix,
runs the verify commands, commits (no push), and reports what to confirm.
