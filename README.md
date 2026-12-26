# Team Model Locker

> A versioned AWS locker for datasets, model checkpoints and reproducible ML run records — deployed as a Docker Compose stack on EC2 inside a custom VPC, with PostgreSQL on EBS, artifacts in a private versioned S3 bucket, and an optional MCP server + AI agent on top.

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20VPC%20%7C%20IAM%20%7C%20EBS%20%7C%20S3-ff9900?logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.12-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

> **Team project** (six-person cloud-computing team). My areas were the runs data model and API (authenticated run logging with metric validation and the leaderboard query), the as-deployed architecture with its three design-decision records, the EBS persistence test, and the in-app AI agent in the bonus. This is a sanitised copy: deployment account IDs, addresses and personal details are removed, and because the live AWS environment has been torn down, the public IPs and resource IDs in the docs are placeholders.

## The problem

Student ML teams train on Colab or Kaggle, keep code on GitHub (which rejects files over 100 MB) and push models to Hugging Face. The score lives in a notebook, the checkpoint in one place and the dataset in another. When someone reports **F1 = 0.91**, nobody can say which `best.ckpt` and which version of the data produced it — and the next run that saves `best.ckpt` quietly overwrites it.

Team Model Locker keeps every version of a team's datasets and checkpoints, records which data produced which model and score, and shares one exact file through a short-lived private link.

## What it does

| Workflow | Creates | Retrieves later |
|---|---|---|
| **Upload a versioned artifact** — the API records the upload as *pending* and returns a presigned S3 URL; the file goes straight to S3; the API then verifies the S3 version, size and checksum and marks it *committed*. Re-uploading the same name makes a new version instead of replacing the old one. | S3 object version + database record | Version history, restore of an earlier version, a 15-minute download link for one exact version |
| **Log and compare runs** — a member records a run linking one dataset version and one checkpoint version with its metrics (F1, accuracy…). | Run + metrics in PostgreSQL | Leaderboard ("best F1 on dataset v3"); the lead promotes the winner to a **release** |

A web dashboard at `/` (member or lead token) covers all of it; the API docs stay at `/docs`.

## Architecture

![As-deployed architecture](docs/architecture/architecture.png)

| Layer | Design |
|---|---|
| **Compute** | One Amazon Linux 2023 EC2 instance, IMDSv2 required; a systemd unit starts the Compose stack at boot so it survives a restart. |
| **Network** | Custom VPC. Public subnet routes to an Internet Gateway; a reserved private subnet has no IGW route and no NAT. An S3 **gateway endpoint** (free) carries S3 traffic. |
| **Containers** | `proxy` (Caddy, automatic HTTPS) → `api` (FastAPI, multi-stage non-root image with a health check) → `db` (PostgreSQL 16 on an internal-only network). |
| **Storage** | **EBS gp3** holds PostgreSQL's files and is snapshotted and restored; **S3** holds artifact bytes with versioning, Block Public Access and SSE-S3. |
| **Identity** | The instance assumes an instance-profile role — **no access keys are stored anywhere**. boto3 uses the default credential chain. |

Network boundary: `443` (and `80` for certificates) are public; `22` is restricted to specific `/32` addresses; the API port `8000` and PostgreSQL `5432` have **no security-group rule** and are reachable only through Caddy / the internal Compose network. The workflows are traced layer-by-layer in [docs/architecture/workflows.md](docs/architecture/workflows.md), and the full endpoint and data contract is in [docs/architecture/api-contract.md](docs/architecture/api-contract.md).

## Tech stack

Python 3.12 · FastAPI · Pydantic · boto3 · PostgreSQL 16 · Caddy 2 · Docker Compose v2 · AWS (EC2, VPC, IAM, EBS, S3) · Bash + AWS CLI · pytest. Optional bonus: an MCP server over Streamable HTTP and an in-app AI agent.

## Getting started (local)

```bash
cp .env.example .env              # set the change-me values; leave S3_BUCKET empty to run without S3
docker compose up -d --build
docker compose ps                 # proxy, api, db -> "healthy"
curl -k https://localhost/health  # Caddy serves localhost with a local certificate
```

Only the proxy publishes ports (80, 443); the API and database are reachable only inside Docker. Every endpoint except `/health` needs `Authorization: Bearer <token>`; at start-up the API creates a lead and a member demo token from `.env`, storing only SHA-256 hashes.

AWS deployment (VPC, EC2, S3, EBS) is scripted end to end under [`infra/`](infra/) and documented in [docs/infrastructure/](docs/infrastructure/README.md); operations (runbook, cost, cleanup, risks) are in [docs/operations/](docs/operations/runbook.md).

## Bonus: MCP server and AI agent

![MCP server and agent](docs/architecture/architecture-bonus.png)

A separate `mcp` container exposes five typed tools over **Streamable HTTP** at `/mcp`, behind the same Caddy. Every tool calls the application API with the **caller's own token**; the MCP server has no database credentials and no route to the database. Auth is enforced in three places: the MCP middleware rejects an invalid token (`401`), the API enforces roles (`403` when a member tries a lead-only action), and the in-app agent asks before any write tool.

| Tool | Kind | Does |
|---|---|---|
| `whoami` | read | username and role of this token |
| `list_dataset_versions` | read | every version of a dataset + the latest committed one |
| `rank_runs` | read | runs on one dataset version, best first |
| `get_run` | read | one run with its metrics and exact versions |
| `promote_release` | **write**, lead only | makes a run's checkpoint the release |

```bash
docker compose -f compose.yaml -f compose.bonus.yaml up -d --build
python -m pytest -q mcp/tests agent/tests        # no key, no AWS needed
```

Details: [mcp/README.md](mcp/README.md) and [agent/README.md](agent/README.md).

## Testing

| Suite | Needs | Command |
|---|---|---|
| API | PostgreSQL 16 (S3 simulated with moto) | `cd app && TEST_ADMIN_URL=postgresql://postgres@localhost:5432/postgres pytest` |
| MCP + agent | nothing external | `python -m pytest -q mcp/tests agent/tests` |

The eight acceptance tests run against the AWS deployment (reachability, container cooperation, persistence across restart, storage protection, snapshot recovery, security boundaries, automation, a failure drill) are summarised in [docs/testing.md](docs/testing.md).

## Security and data policy

- No credentials, `.env` files, private keys, live presigned URLs or tokens in Git. `.env.example` holds placeholders only.
- The EC2 instance uses an instance-profile role; nobody creates or stores access keys.
- PostgreSQL and the API port are never exposed to the internet.
- **Synthetic data only** — no personal or real datasets.

## License

[MIT](LICENSE).
