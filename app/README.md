# app/ · FastAPI service

The API that records artifact versions and runs, talks to S3 with the instance role, and serves the leaderboard. The contract it implements is [docs/architecture/api-contract.md](../docs/architecture/api-contract.md).

## Layout

```text
app/
├── Dockerfile                 multi-stage, non-root (uid 10001)
├── Dockerfile.single-stage    the baseline ADR-003 measures against
├── requirements.txt           pinned versions
├── src/locker/
│   ├── main.py                app, routers, GET /health
│   ├── config.py              settings from environment variables only
│   ├── db.py                  connection pool
│   ├── auth.py                bearer token -> user, require_role("lead")
│   ├── routers/               runs, artifacts, leaderboard + releases, team
│   ├── services/storage.py    presign, head, copy (boto3)
│   └── static/index.html      web dashboard
├── tests/                     API tests (PostgreSQL + moto S3)
└── tests_unit/                tests that need no database
```

The build context for the image is `app/`, so `.dockerignore` lives here. SQL schema and seed files live in [`db/init/`](../db/README.md).

## Run and test locally

```bash
cd app
pip install -r requirements-dev.txt
# API (needs a PostgreSQL built from db/init/*.sql)
DATABASE_URL=postgresql://locker:change-me@localhost:5432/locker PYTHONPATH=src \
  uvicorn locker.main:app --host 0.0.0.0 --port 8000
# Tests create and drop their own throw-away database; any role allowed to CREATE DATABASE works
TEST_ADMIN_URL=postgresql://postgres@localhost:5432/postgres pytest
```

Container start command: `uvicorn locker.main:app --host 0.0.0.0 --port 8000` with `PYTHONPATH=/app/src` (or `pip install` the package). Variables: `DATABASE_URL` (required), `LOG_LEVEL` (optional).

## Rules

- Configuration comes **only** from environment variables (see the contract's configuration table). No credentials in code.
- boto3 uses the default credential chain: the instance profile on EC2, the Learner Lab credentials file locally. Never pass access keys.
- Request and response bodies are Pydantic models, so the OpenAPI docs at `/docs` stay accurate.
- Each router ships with tests for its success path and its main error paths.
- Change the contract first, then the code, in the same PR.
