# DevOps and Infrastructure (Terraform + GitHub Actions + Blue/Green + release process)

This page describes how ImageResizer-Pro is **built, tested, deployed, and operated** in a bounded, portfolio-grade way.

**Guiding principle:** prioritize **deployability, observability, and correctness** over feature complexity.

---

## 1) Target outcomes (what we must demonstrate)

By the end of the project, we should be able to show:
- **Reproducible infra** provisioned via Terraform (single environment)
- **PR quality gates** (lint + unit tests + build + terraform checks)
- **Continuous deployment** of the API using **ECS + CodeDeploy Blue/Green**
- **Post-deploy smoke tests** gating releases
- Clear **rollback** story (smoke test fails and/or alarm triggers rollback)
- Logs and metrics available for troubleshooting and demo evidence

---

## 2) Environments (bounded)

### 2.1 One environment only
- We intentionally use **one environment** (e.g., `dev` or `prod-demo`).
- No dev/stage/prod matrix for the MVP.

### 2.2 Networking stance (MVP)
- Default VPC is acceptable for MVP speed.
- For production hardening: custom VPC + private subnets + VPC endpoints.

---

## 3) Infrastructure as Code (Terraform)

### 3.1 What Terraform provisions (MVP)
**Core application infrastructure**
- ECS Cluster
- ECS Services:
  - API (Fargate) behind ALB
  - Worker (Fargate) consuming SQS
- ALB + listeners + **two target groups** (Blue/Green)
- CodeDeploy application + deployment group (ECS Blue/Green for API)
- ECR repositories (API + Worker)
- S3 buckets: input + output (private)
- SQS queue + DLQ (+ redrive policy)
- DynamoDB table for jobs
- IAM roles/policies:
  - Task execution role
  - Task role (least privilege to S3/SQS/DDB)
- CloudWatch logs for API and worker

**Optional (nice, but bounded)**
- Remote Terraform state (S3 backend + DynamoDB lock)
- One CloudWatch alarm for rollback trigger

### 3.2 What Terraform does NOT provision
- Multi-environment infra
- Complex VPC/NAT/PrivateLink setup
- Advanced security tooling (WAF, GuardDuty, etc.) unless explicitly chosen as nice-to-have

### 3.3 Naming conventions (recommended)
Use consistent prefixes:
- `imageresizer-<component>-<env>`
Examples:
- `imageresizer-api-dev`
- `imageresizer-worker-dev`
- `imageresizer-input-dev`
- `imageresizer-output-dev`

---

## 4) CI/CD (GitHub Actions)

### 4.1 PR checks (required)
Triggered on pull requests to `main` (or your default branch).

**Minimum gates**
- Lint (API + worker)
- Unit tests (API + worker)
- Build Docker images (API + worker)
- Terraform:
  - `terraform fmt -check`
  - `terraform validate`
  - (optional) `terraform plan`

**Artifacts (optional)**
- Test report / coverage report
- Built image metadata (tag/sha)

### 4.2 Main branch deployment (required)
Triggered on push/merge to `main`.

**API deployment path**
1. Build API image
2. Push image to ECR
3. Trigger CodeDeploy **Blue/Green** deployment for the ECS API service
4. Run **post-deploy smoke tests**
5. If smoke tests fail → deployment is considered failed (rollback story)

**Worker deployment path (bounded)**
- Rolling deploy is acceptable.
- Can be manual or automated; API CD is the priority.

---

## 5) Blue/Green deployment (API)

### 5.1 What “Blue/Green” means here
- Two target groups: **Blue** (current) and **Green** (new)
- CodeDeploy shifts ALB traffic from Blue → Green according to a strategy
- Rollback capability exists if release is unhealthy

### 5.2 Traffic shifting strategy (bounded)
Recommended for demos:
- **Canary / linear** strategy such as:
  - 10% → 50% → 100%
or
  - linear over a few minutes

Keep it simple and stable.

### 5.3 Rollback triggers (bounded)
At least one rollback mechanism must exist:
- **Smoke-test gating** (required): smoke test failure marks release as failed
- Optional: **CloudWatch alarm** (5xx rate or target response time)

---

## 6) Smoke tests (CD gate)

Smoke tests are the minimum checks that prove the release is viable.

### 6.1 Required smoke tests
- `GET /healthz` returns 200
- `GET /readyz` returns 200
- `GET /metrics` returns 200

### 6.2 Upgrade to E2E smoke test (by Week 4 ship line)
After infra is complete, smoke tests expand to an E2E flow (time-bounded):
1. `POST /v1/uploads` (get uploadUrl + inputKey)
2. Upload a tiny test image using the uploadUrl
3. `POST /v1/jobs` (create job with variants)
4. Poll `GET /v1/jobs/{jobId}` until DONE (timeout)
5. `GET /v1/jobs/{jobId}/downloads` returns URLs for completed variants

---

## 7) Release process (bounded and realistic)

### 7.1 Branching model
- Simple trunk-based development is fine:
  - feature branches → PR → merge to `main`
- Keep changes small and demoable.

### 7.2 Versioning (optional)
- Tag releases with `vX.Y.Z` (optional for MVP)
- Record notable changes in a short changelog

### 7.3 Evidence-first release notes (recommended)
For each “demo-worthy” release, capture:
- Deployment screenshot (CodeDeploy traffic shifting)
- Grafana screenshot (latency/errors/job throughput)
- Smoke test output (CI logs)

---

## 8) Configuration and secrets

### 8.1 Configuration
- Prefer environment variables for non-secret configuration:
  - bucket names, queue URLs, table name, log level, metrics port, etc.

### 8.2 Secrets
- Do not commit secrets.
- Use one of:
  - AWS Secrets Manager / SSM Parameter Store (cloud)
  - `.env` (local only; gitignored)

---

## 9) Local development (Week 1)

Local mode is for rapid iteration; it should be containerized to match ECS runtime.

Recommended local stack:
- API container
- Worker container
- Local S3-compatible storage (**MinIO**) for uploads/downloads
- Local queue (Redis or local alternative)

Local workflow mirrors cloud:
1. API returns pre-signed upload URL (MinIO)
2. Client uploads bytes directly to MinIO
3. Create job referencing inputKey
4. Worker processes and writes outputs
5. Downloads returns pre-signed URLs (MinIO)

---

## 10) Definition of Done (DevOps angle)
This page is satisfied when:
- Terraform can provision the stack
- PR checks run and block bad changes
- API deploys via Blue/Green from GitHub Actions
- Smoke tests run post-deploy and gate success
- Rollback story is demonstrable (smoke fail and/or alarm)
