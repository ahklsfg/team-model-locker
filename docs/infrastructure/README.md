# Infrastructure documentation

What was built on AWS, why, and how to rebuild it. Scripts and configuration files live in [`infra/`](../../infra/README.md); this folder explains them.

| File | Content |
| --- | --- |
| `network.md` | CIDR plan and rationale, route tables, Internet Gateway, S3 gateway endpoint, traffic path, security group rules with a reason for each |
| `ec2.md` | AMI name and ID, instance type and sizing rationale, region and AZ, IMDSv2, bootstrap steps, systemd unit, **public IP log** after each lab restart |
| [iam-matrix.md](iam-matrix.md) | Permissions needed by the team, the EC2 workload and S3 access; allowed and denied tests; why roles beat access keys |
| `storage.md` | S3 bucket settings (versioning, Block Public Access, SSE-S3, lifecycle), EBS volume and mount, container storage vs Docker volumes vs EBS, snapshot and restore procedure |

Each document should answer the questions the teaching team will ask in the oral defence: *what did you configure, why that and not the alternative, and how do you know it works?*
