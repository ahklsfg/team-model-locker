# Acceptance tests

Eight acceptance tests were run against the AWS deployment on 17 and 18 December 2026. The lab
account has since been torn down, so the raw screenshots are not published here. Addresses and
resource IDs in this repository are placeholders.

| ID | Test | What was run | Result |
|---|---|---|---|
| T1 | Reachability | [`tests/smoke/workflows.sh`](../tests/smoke/workflows.sh) over HTTPS: uploads, exact-version download, restore, refused tampered upload, runs, leaderboard, role checks | 29 of 29 checks passed |
| T2 | Container cooperation | [`tests/smoke/stack.sh`](../tests/smoke/stack.sh) | `proxy`, `api`, `db` healthy; only the proxy publishes ports |
| T3 | Persistence | Containers recreated; instance stopped and started | Same records before and after; the stack came back on a new public IP with no manual step |
| T4 | Storage protection | S3 version history, presigned link and unsigned access | Exact old version served; public access blocked |
| T5 | Recovery | [`infra/storage/snapshot-restore-test.sh`](../infra/storage/snapshot-restore-test.sh) | Snapshot restored to a new volume; marker file and latest run identical |
| T6 | Security boundaries | [`infra/network/probe-ports.py`](../infra/network/probe-ports.py) from outside the VPC, plus IAM checks | 443 allowed; 5432, 8000 and SSH from an unlisted source timed out; `iam:CreateUser` denied |
| T7 | Automation | [`scripts/status.sh`](../scripts/status.sh), [`scripts/reconcile-s3-db.sh`](../scripts/reconcile-s3-db.sh) | Healthy; the reconciliation surfaced the one orphan left by the tampered upload |
| T8 | Failure drill | `docker compose stop db` while serving | `/health` returned 503, cause found in the API log, healthy again under 40 s after restart |

## Automated tests

| Suite | Needs | Command |
|---|---|---|
| API | PostgreSQL 16; S3 is simulated with moto | `cd app && TEST_ADMIN_URL=postgresql://postgres@localhost:5432/postgres pytest` |
| MCP server and agent | Nothing external | `python -m pytest -q mcp/tests agent/tests` |
