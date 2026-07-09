# Smart Code Review Assistant (SCRA) — Running Guide

This guide details how to run the Smart Code Review Assistant (SCRA) FastAPI server, use the command-line interface (CLI) scanner, and run tests.

---

## 1. FastAPI Web Server

The backend is built with FastAPI. It is currently **running in the background** on port `10000`.

### Health Check
You can check the API health status by hitting the `/health` endpoint:
- **URL**: `http://127.0.0.1:10000/health`
- **Current Status**:
```json
{
  "status": "healthy",
  "llm_configured": true,
  "llm_model": "meta/llama-3.1-70b-instruct",
  "database_url": "sqlite:///***"
}
```

### Interactive API Documentation (Swagger UI)
The Swagger UI is fully loaded and interactive at:
👉 **[http://127.0.0.1:10000/docs](http://127.0.0.1:10000/docs)**

#### Command to start the server manually:
If you need to start it manually in the future, run this command from the project root using the virtual environment:
```powershell
.\venv\Scripts\python -m uvicorn backend.app.main:app --port 10000
```

---

## 2. Command-Line Interface (CLI)

The CLI tool allows you to run reviews and scans locally.

### Scan Command (Deterministic Static Analysis)
Runs Ruff, Bandit, Custom Secret Scanner, and Pip-audit:
```powershell
.\venv\Scripts\python cli\scra_cli.py scan --repo test_vulnerable_repo
```

### Review Command (AI-Assisted Scan)
Runs static analysis and invokes the NVIDIA LLM for a full AI review:
```powershell
.\venv\Scripts\python cli\scra_cli.py review --repo test_vulnerable_repo
```

> [!NOTE]
> `pip-audit` requires an internet connection to look up packages on PyPI. If you run scans in an offline or sandboxed environment, pip-audit may timeout or hang.

---

## 3. Running Tests

The test suite runs with `pytest` and verifies that all analyzers, db, parser, and clients function correctly.

To run the tests:
```powershell
.\venv\Scripts\pytest
```

All 13 tests are currently **passing** successfully.
