# TDS ROE August 2026 — Emergency Workspace

Neutral scratch repository for solving legitimate live ROE tasks. The live question and its exact grader contract always override templates and past solutions.

## Run

```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

## URL-question checklist

- Public HTTPS URL
- Exact route and HTTP method
- Exact request and response JSON shape
- CORS enabled when required
- Required response headers preserved
- Base URL versus full route checked
- Deployed URL tested and kept warm

## Exam workflow

1. Scan all questions before solving.
2. Send the whole question, all data/files, and exact Check error.
3. Take deterministic quick wins first.
4. Start GitHub/deployment/collaboration tasks early.
5. Verify types, rounding, sorting, tie-breaks, and output format.
6. Save well before the deadline.
