## Documentation
- [[Home]]
- [[Scope, Non‐Goals, and Definition of Done]]
- [[User Stories and Acceptance Criteria]]
- [[Architecture and System Flows]]
- [[Contracts, API End Points, and SQS Message schema]]
- [[Data Model and State Machine]]
- [[DevOps and Infrastructure]]
- [[Testing Strategy]]
- [[Observability and Operations]]
- [[Demo Script]]

---

## Sprints (Syllabus / Build Plan)

- [[Sprint 0 — Repo, local dev, and scaffolding - Week 1]]

- [[Sprint 1 — Local MVP + CI Discipline (Weeks 2–3)]]
  - [[Sprint 1 — Local stack (Docker Compose + MinIO + local queue)]]
  - [[Sprint 1 — Local API contracts (uploads → jobs → status → downloads)]]
  - [[Sprint 1 — Worker pipeline (download → process → upload) — local]]
  - [[Sprint 1 — PR CI pipeline (lint + unit tests + docker build)]]
  - [[Sprint 1 — Postman collection (local) + minimal /metrics]]

- [[Sprint 2 — Cloud Core + Blue/Green Early (Weeks 4–5)]]
  - [[Sprint 2 — Terraform baseline (ECR, ECS, ALB, IAM, logs)]]
  - [[Sprint 2 — API Blue/Green deployment (CodeDeploy) + smoke gate]]
  - [[Sprint 2 — Add AWS core services (S3 input/output, SQS+DLQ, DynamoDB)]]
  - [[Sprint 2 — Deploy worker on ECS (rolling deploy)]]

- [[Sprint 3 — Evidence Sprint (Week 6)]]
  - [[Sprint 3 — Grafana dashboard (minimal panels) + /metrics hardening]]
  - [[Sprint 3 — Failure demo: poison job → DLQ + runbook steps]]
  - [[Sprint 3 — Failure demo: kill worker task → ECS replacement + recovery]]
  - [[Sprint 3 — Demo script + screenshots + “release evidence pack”]]