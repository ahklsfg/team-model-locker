# scripts/ · AWS CLI operations

| Script | Purpose | Services |
| --- | --- | --- |
| `status.sh` | Instance state, public IP, status checks, attached volumes, bucket versioning | EC2, EBS, S3 |
| `reconcile-s3-db.sh` | Report-only check: S3 object versions without a committed record, and committed records whose S3 version is missing | S3, PostgreSQL |
| `snapshot-data-volume.sh` | Tagged snapshot of the data volume, waits until completed | EBS |
| `demo/upload_artifact.py` | Workflow 1 demo client: uploads one file through a presigned URL and commits the exact S3 version | Application API, S3 |
| `demo/preflight.sh` | One-command readiness check before a live demo: volume, start-at-boot unit, containers, `/health`, `401` on `/mcp`, host allow-list and demo data (`--seed-runs` adds runs if needed); prints today's Claude and Codex URLs | Instance, application API |

## Conventions every script follows

- `#!/usr/bin/env bash` and `set -euo pipefail`.
- A header comment: purpose, inputs, example, expected output, exit codes.
- `-h` / `--help` prints usage. Inputs come from flags with safe defaults (`--region us-east-1`, `--tag Project=team-model-locker`).
- A preflight check: `aws` is installed and `aws sts get-caller-identity` works, with a clear message when Learner Lab credentials have expired.
- Exit codes: `0` OK, `1` usage or preflight error, `2` resource missing or unhealthy.
- **No embedded credentials.** Scripts use the instance profile on EC2 or the environment's credentials.
- Read-only or report-only by default. Anything that changes resources asks for an explicit flag.
- Runs in Git Bash, AWS CloudShell or on the EC2 host. Lint with `shellcheck` when available.
