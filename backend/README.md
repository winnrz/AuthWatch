# AuthWatch API

FastAPI service for AuthWatch.

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Setup

From the `backend/` directory:

```bash
uv sync
```

This creates `.venv` and installs the locked dependencies from `uv.lock`. If Python 3.12 isn't installed, uv downloads it automatically.

## Running

Development server, which reloads on code changes:

```bash
uv run fastapi dev authwatch/api/main.py
```

Production mode, with no reload:

```bash
uv run fastapi run authwatch/api/main.py
```

The server listens on http://127.0.0.1:8000. Interactive API docs are at http://127.0.0.1:8000/docs.

Quick check:

```bash
curl http://127.0.0.1:8000/items/1
# {"item_id":1}
```
