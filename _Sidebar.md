## Documentation
- [[Home]]
- [[Scope, Non-Goals, and Definition of Done]]
- [[User Stories and Acceptance Criteria]]
- [[Architecture and System Flows (components + upload→job→process→download)]]
- [[Contracts (API endpoints, SQS messages, events)]]
- [[Data Model and State Machine (DynamoDB item transitions)]]
- [[DevOps and Infrastructure (Terraform, CI/CD, deployments)]]
- [[Testing Strategy (unit + bounded integration + smoke tests)]]
- [[Observability and Operations (metrics, dashboards, alarms)]]
- [[Demo Script (5–10 min walkthrough)]]

---

## Sprints (Syllabus / Build Plan)
- [[Sprint 0 — Repo, local dev, and scaffolding]]
  - [[Sprint 0 — Definition of Done]]
  - [[Sprint 0 — Local run (API + worker + localstack)]]

- [[Sprint 1 — IaC baseline (Terraform)]]
  - [[Sprint 1 — Networking, ECS cluster, ECR, IAM]]
  - [[Sprint 1 — S3 buckets (input/output) + lifecycle policies]]
  - [[Sprint 1 — DynamoDB (job state table)]]

- [[Sprint 2 — API (uploads + jobs)]]
  - [[Sprint 2 — POST /v1/uploads (pre-signed URLs)]]
  - [[Sprint 2 — POST /v1/jobs (Idempotency-Key)]]
  - [[Sprint 2 — GET /v1/jobs/{id} + downloads]]

- [[Sprint 3 — Queue + Worker (SQS + DLQ)]]
  - [[Sprint 3 — Enqueue job + retry strategy]]
  - [[Sprint 3 — Worker resize pipeline (download → process → upload)]]
  - [[Sprint 3 — Failure modes + DLQ handling]]

- [[Sprint 4 — State machine correctness]]
  - [[Sprint 4 — Job transitions (CREATED→QUEUED→RUNNING→DONE/FAILED)]]
  - [[Sprint 4 — Idempotency + at-least-once delivery]]
  - [[Sprint 4 — Conditional writes + concurrency control]]

- [[Sprint 5 — Observability + operations]]
  - [[Sprint 5 — /metrics (Prometheus) + Grafana dashboards]]
  - [[Sprint 5 — Logs, tracing (optional), and alarms]]
  - [[Sprint 5 — Runbooks (common incidents)]]

- [[Sprint 6 — CI/CD + release hardening]]
  - [[Sprint 6 — GitHub Actions (unit + integration)]]
  - [[Sprint 6 — Smoke tests (post-deploy gate)]]
  - [[Sprint 6 — Blue/Green for API (CodeDeploy) + rollback alarms]]
  - [[Sprint 6 — Demo readiness checklist]]