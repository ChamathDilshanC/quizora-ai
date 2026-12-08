# ADR-0007: Single server for dev, Fargate and RDS for prod

| Field | Value |
|---|---|
| Status | **Accepted** |
| Date | 2026-12-09 |
| Deciders | ChamathDilshanC |
| Implementation | Terraform implemented; nothing applied |

## Context

The project has one maintainer and a small budget, but should have a credible path to a resilient production setup.

## Decision

- `dev`: one EC2 instance running the application, PostgreSQL + pgvector, Redis and Caddy with Docker Compose. The database sits on its own volume with nightly dumps to S3. Deployment runs one restricted SSM document.
- `prod`: ECS Fargate (`api` and `worker`) behind an Application Load Balancer, RDS PostgreSQL Multi-AZ, managed Redis. No NAT gateway.
- Both use the same S3, SQS, Cognito and Bedrock modules and the same container image.
- Deployments are manual, through GitHub OIDC.

## Alternatives considered

| Alternative | Trade-off |
|---|---|
| Fargate and RDS from the start | No server to operate; several times the monthly cost. |
| Managed free-tier database (Neon, Supabase) for `dev` | Less to run; another vendor and network path. |
| Lambda | Pay per use, but a JVM with document parsing and long model calls fits poorly. |

## Consequences

- `dev` is a single point of failure and has short interruptions during deployment.
- Operating system updates on the `dev` server are the maintainer's job.
- Fargate tasks have public IPs, restricted by security groups, to avoid NAT cost.
