# Sprint 2 — Cloud Core + Blue/Green Early (FastAPI on ECS + Terraform) — Weeks 4–5

Sprint 2 moves the working local MVP to **AWS**, provisions the stack with **Terraform**, and proves **API Blue/Green deployments** early with a CI/CD gate.

Time budget: **~12 hours total** (6h/week × 2 weeks).

---

## 1) Sprint Goal

By the end of Sprint 2:
- The AWS stack is provisioned via **Terraform** (single environment).
- The API runs on **ECS Fargate behind an ALB**.
- The API deploys via **CodeDeploy Blue/Green** from **GitHub Actions**.
- The worker runs on **ECS Fargate** (rolling deploy is OK).
- End-to-end works on AWS: upload → create job → DONE → downloads.

---

## 2) AWS Architecture (Sprint 2 scope)

### 2.1 Required AWS services
- **ECR** (api + worker images)
- **ECS Fargate** (api service + worker service)
- **ALB** (for API)
- **CodeDeploy** (Blue/Green for API)
- **S3** (input + output buckets)
- **SQS + DLQ** (job queue + dead-letter queue)
- **DynamoDB** (job state table)
- **CloudWatch Logs** (api + worker)

### 2.2 Networking stance (bounded)
- Default VPC acceptable.
- Only ALB is public.
- ECS tasks are not directly reachable from the internet.

---

## 3) Deliverables (super specific)

### 3.1 Terraform deliverables (must exist)
Repo structure:
```
infra/
  main.tf
  variables.tf
  outputs.tf
  versions.tf
  modules/ (optional)
  envs/ (optional; one env only)
```

Terraform must provision at minimum:

**A) Container + deploy foundation**
- ECS Cluster
- ECR repositories: `api`, `worker`
- CloudWatch log groups for API + worker
- IAM roles:
  - ECS task execution role
  - API task role
  - Worker task role (least privilege)

**B) API load balancing + Blue/Green**
- ALB + listener (80/443 as you prefer)
- Target Group **Blue**
- Target Group **Green**
- ECS service for API configured with deployment controller = CodeDeploy
- CodeDeploy application + deployment group for ECS Blue/Green
- (Optional) one rollback alarm (can be deferred to Sprint 3)

**C) Core async pipeline**
- S3 input bucket (private)
- S3 output bucket (private)
- SQS main queue
- SQS DLQ
- SQS redrive policy (main queue -> DLQ after maxReceiveCount)
- DynamoDB table `ImageResizerJobs` with PK `jobId`

**D) Worker service**
- ECS task definition for worker
- ECS service for worker (rolling update OK)
- Networking/security groups allowing egress to AWS services as needed

> Keep Terraform bounded: one environment, minimal networking, minimal alarms.

### 3.2 Application deliverables (cloud mode)
**API must run in AWS with the same contracts as local:**
- `GET /healthz` (200)
- `GET /readyz` (200 when dependencies reachable)
- `GET /metrics` (200)
- `POST /v1/uploads` returns S3 pre-signed upload URL + inputKey
- `POST /v1/jobs` writes DynamoDB item, enqueues SQS message
- `GET /v1/jobs/{jobId}` reads DynamoDB
- `GET /v1/jobs/{jobId}/downloads` returns S3 pre-signed download URLs

**Worker must run in AWS and:**
- consume SQS messages
- transition job status in DynamoDB
- download input from S3
- generate at least 2 variants
- upload outputs to S3 output bucket
- update DynamoDB item to DONE/FAILED

### 3.3 GitHub Actions deliverables (CI/CD)
**PR workflow (required)**
- `ruff` + `pytest` for API and worker
- Docker build for API and worker
- Terraform `fmt -check` + `validate`

**Main branch workflow (required)**
- Build + push **API image** to ECR
- Trigger **CodeDeploy Blue/Green** deployment for API
- Run post-deploy **smoke tests** (see section 4)
- (Optional but recommended) Build + push worker image and update worker service (rolling)

### 3.4 Config deliverables (runtime)
Both API and worker must be configured via env vars (or task definition secrets):
- `AWS_REGION`
- `S3_INPUT_BUCKET`, `S3_OUTPUT_BUCKET`
- `SQS_QUEUE_URL`
- `DDB_TABLE_NAME`
- `UPLOAD_URL_TTL_SECONDS`
- logging level, metrics port, etc.

No secrets committed. Use SSM/Secrets Manager if needed (bounded).

---

## 4) Smoke tests (must gate deploy)

### 4.1 Minimum smoke tests (Week 4)
Run after API deployment:
- `GET /healthz` returns 200
- `GET /readyz` returns 200
- `GET /metrics` returns 200

### 4.2 E2E smoke test (required by end of Sprint 2)
Time-bounded (e.g., 2–4 minutes max):
1. `POST /v1/uploads` (get uploadUrl + inputKey)
2. Upload a tiny test image to the returned uploadUrl
3. `POST /v1/jobs` (create job with 2 variants)
4. Poll `GET /v1/jobs/{jobId}` until `DONE` (timeout)
5. `GET /v1/jobs/{jobId}/downloads` returns URLs for produced variants

> This becomes the “ship line” for cloud correctness.

---

## 5) Exit Criteria (Sprint 2 “Done”)

Sprint 2 is done when:
- Terraform can provision the stack end-to-end in AWS.
- API is reachable behind ALB.
- API deploys via **Blue/Green** from GitHub Actions.
- Worker is deployed and processes jobs from SQS.
- E2E smoke test passes on main (time-bounded).
- S3 outputs exist for at least two variants per job.

---

## 6) Explicit Non-Goals (Sprint 2)

Not allowed in Sprint 2:
- Grafana dashboards (Sprint 3)
- Fancy alarms/tuning beyond one rollback-relevant alarm (optional)
- Worker autoscaling
- Multi-environment setup
- Advanced security hardening (WAF, private subnets, VPC endpoints)
