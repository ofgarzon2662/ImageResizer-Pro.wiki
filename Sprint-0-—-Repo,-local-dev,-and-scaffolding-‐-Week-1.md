# Sprint 0 — Repo, local dev, and scaffolding (Week 1)

Sprint 0 is **Planning + scaffolding**. The goal is to “lock the contract” and set up the repo so future work is **fast, repeatable, and bounded**.

Time budget: **~6 hours total**.

---

## 1) Sprint Goal

By the end of Sprint 0:
- The **MVP scope is frozen** (no ambiguity, no creep).
- The **contracts are written** and treated as the source of truth.
- The repo has a clean **monorepo skeleton** + **local dev** baseline.
- CI is running from Day 1 (lint/tests/build).

---

## 2) Deliverables (what must exist by end of Sprint 0)

### 2.1 Wiki deliverables (planning artifacts)
Required pages (minimum):
- ✅ **Scope, Non-Goals, and Definition of Done**
- ✅ **User Stories and Acceptance Criteria** (3–4 stories only)
- ✅ **Contracts (API endpoints + queue message schema; what it gets/returns)**
- ✅ **Data Model and State Machine (DynamoDB item + transitions)**
- ✅ **DevOps and Infrastructure (Terraform + GitHub Actions + Blue/Green + release process)**
- ✅ **Observability and Operations (metrics, dashboards, alarms, DLQ runbook)**
- ✅ **Architecture and System Flows** *(diagram + short explanation)*

> Note: Architecture diagrams can be high-level boxes/arrows. No need to over-detail.

### 2.2 Repo deliverables (scaffolding)
Repo structure exists (example):



Local dev baseline exists:
- `docker-compose.yml` (even if services are placeholders)
- API starts locally (`/healthz`, `/readyz`)
- Worker starts locally (can be a stub process)
- A simple `Makefile` or `./scripts/` commands to run locally

### 2.3 CI deliverables (DevOps foundations)
GitHub Actions PR workflow exists and passes on a sample PR:
- Lint (API + worker)
- Unit tests (can be minimal placeholder tests)
- Docker build (API + worker)
- Terraform checks (even if infra not implemented yet): `fmt` + `validate`

### 2.4 Testing deliverables (developer-facing)
- Postman collection skeleton (local environment):
  - `GET /healthz`
  - `GET /readyz`
  - (Optional placeholder) `GET /metrics`

---

## 3) Exit Criteria (Sprint 0 “Done”)

Sprint 0 is done when:
- The wiki pages above exist and reflect the agreed MVP boundaries.
- Repo builds locally with one command (even if not fully functional yet).
- A PR triggers CI and shows **green checks**.
- Architecture diagram is published in the wiki.

---

## 4) Explicit Non-Goals (Sprint 0)

Not allowed in Sprint 0 (defer to later sprints):
- Implementing the full resize pipeline
- AWS provisioning / Terraform “real resources”
- Blue/Green deployments
- Grafana dashboards
- DLQ behavior testing
- E2E tests

Sprint 0 is **planning + scaffolding only**.

---

## 5) Sprint Checklist

### Wiki
- [ ] Scope / Non-goals / DoD page finalized
- [ ] User stories finalized (3–4 max)
- [ ] Contracts page finalized
- [ ] Data model + state machine page finalized
- [ ] DevOps & Infra page created (high level)
- [ ] Observability & Ops page created (high level)
- [ ] Architecture diagram added (local + cloud view)

### Repo scaffold
- [ ] Create repo folders: `api/ worker/ infra/ scripts/ docs/`
- [ ] Add `docker-compose.yml` (API + worker placeholders)
- [ ] Add basic API skeleton with `/healthz` and `/readyz`
- [ ] Add basic worker skeleton (no real processing yet)

### CI
- [ ] Add GitHub Actions PR workflow: lint + unit tests + docker build
- [ ] Add Terraform `fmt` + `validate` step (infra can be empty/stub)
- [ ] Confirm a sample PR gets green checks

### Postman
- [ ] Create Postman collection with health endpoints
- [ ] Export collection JSON into `/docs/postman/` (optional but nice)

---

## 6) Evidence to capture (portfolio-friendly)

- Screenshot: Wiki sidebar showing the key pages
- Screenshot: GitHub Actions PR checks passing (green)
- Screenshot: local compose running (terminal output) and a successful `/healthz` call

## 7) Architectural Diagrams required

Sprint 0 requires **four** diagrams. Keep them simple (boxes + arrows). No over-detail.

### 7.1 System Context Diagram (C4 – Level 1)
Must show:
- Actor: **User / Client** (Postman/CLI/UI)
- System: **ImageResizer-Pro**
- External dependencies (cloud view): **S3**, **SQS**, **DynamoDB**
- High-level intent: “upload → job → variants → download”

### 7.2 Container Diagram (C4 – Level 2) — Local + Cloud
Must show the main runtime components and how they connect.

**Local view**
- API (FastAPI)
- Worker (Python)
- Object storage: **MinIO**
- Queue: **Redis**
- Job store: **SQLite or in-memory**

**Cloud view**
- API (ECS Fargate behind ALB)
- Worker (ECS Fargate)
- Object storage: **S3 input/output**
- Queue: **SQS + DLQ**
- Job store: **DynamoDB**

Include arrows for:
- upload URL generation
- direct upload to storage
- job creation → queue enqueue
- worker consumption → processing → output upload
- status polling + downloads

### 7.3 Sequence Diagram — Happy Path (End-to-End)
Must include these interactions in order:
1. Client → API: `POST /v1/uploads`
2. Client → Storage: `PUT uploadUrl` (direct upload)
3. Client → API: `POST /v1/jobs`
4. API → Queue: enqueue job message
5. Worker → Queue: consume message
6. Worker → Storage: download input
7. Worker → Storage: upload outputs
8. Worker → Job store: update status + output keys
9. Client → API: poll `GET /v1/jobs/{jobId}`
10. Client → API: `GET /v1/jobs/{jobId}/downloads`

### 7.4 State Machine Diagram — Job Lifecycle
Must include:
- States: `CREATED → QUEUED → RUNNING → DONE` or `FAILED`
- Who transitions each step:
  - API: `CREATED → QUEUED`
  - Worker: `QUEUED → RUNNING → DONE/FAILED`
- Note: no other transitions are valid

**Optional (not required in Sprint 0):**
- Deployment diagram (ALB + ECS + CodeDeploy Blue/Green target groups). Defer to Sprint 2.
