# Scope, Non-Goals, and Definition of Done

This page is the **hard boundary contract** for ImageResizer-Pro.  
If something is not explicitly in scope here, it does **not** get built in this MVP.

---

## 1) Scope (MVP)

### 1.1 Product behavior (what the system does)
- **Input:** one image per job
- **Output:** a small set of **web-ready variants** (minimum **2 variants**) such as `thumb` + `medium`
- **Flow:** upload → create job → async processing → download outputs
- **No UI required:** CLI/cURL/Postman demo is enough

### 1.2 Supported variants (bounded)
Each job requests a list of variants with:
- `name` (e.g., `thumb`, `medium`)
- `width` (pixels)
- `format` (e.g., `jpeg`, `png`, `webp`)

Hard limits (to avoid scope creep):
- Max variants per job: **5**
- Width range: **64–2048 px**
- Supported formats: **jpeg, png, webp**
- Max input image size: **20 MB** (adjustable, but bounded)
- Supported input types: **jpeg, png** (optional: webp as input if easy)

### 1.3 Architecture (what exists in the system)
**Cloud target (AWS-only):**
- **API** service on **ECS Fargate** behind an **ALB**
- **Worker** service on **ECS Fargate**
- **SQS** queue + **DLQ**
- **S3** input + output buckets
- **DynamoDB** table for job state
- **Blue/Green deployments** for API using **ECS + CodeDeploy**
- **Metrics endpoint** (`/metrics`) on API + worker + **Grafana dashboard** (minimal but real)

**Local dev mode (Week 1, bounded)**
- Local compose stack: **API + worker + local queue**
- Local jobs may accept `sourceUrl` for input (dev convenience only)
- Local output can be filesystem-based (dev convenience only)

### 1.4 Required API endpoints (MVP)
- `POST /v1/uploads` → returns a pre-signed upload URL + `inputKey`
- `POST /v1/jobs` → create job + enqueue message (supports `Idempotency-Key`)
- `GET /v1/jobs/{jobId}` → job status + variant progress
- `GET /v1/jobs/{jobId}/downloads` → pre-signed URLs for completed outputs
- `GET /healthz`, `GET /readyz`
- `GET /metrics`

### 1.5 Job state machine (bounded)
- `CREATED → QUEUED → RUNNING → DONE` or `FAILED`

---

## 2) Non-Goals (Explicitly Out of Scope)

### 2.1 Product features NOT included
- No authentication, accounts, orgs, roles, billing, plans
- No UI / frontend (no React, no “pretty dashboard UI” beyond Grafana)
- No multi-file uploads, zip uploads, batches, folders, albums
- No advanced image editing (crop UI, rotate UI, watermarking, filters, face detection)
- No “resume uploads” / multipart tuning beyond the basic presigned upload approach
- No CDN distribution, public asset hosting platform, or user-facing galleries
- No image metadata management features (EXIF editing, tagging, search)

### 2.2 Platform complexity NOT included
- No multi-environment matrix (no dev/stage/prod). **One environment** is enough.
- No complex networking (no custom VPC/NAT/PrivateLink). Default VPC is acceptable. For production: custom VPC + private subnets + VPC endpoints.
- No worker Blue/Green required (rolling deploy is fine).
- No autoscaling “perfect tuning” effort (optional basic scaling only if trivial).
- No heavy “chaos engineering platform” or service mesh.

### 2.3 Data / storage behaviors NOT included
- No long-term archival strategy
- No deletion API / GDPR workflows
- No content moderation or malware scanning (explicitly out for MVP)

---

## 3) Definition of Done (Acceptance Criteria)

### 3.1 Functional Done (user-visible)
- A client can request a pre-signed upload URL and upload an image to S3 input.
- A client can create a job and receive a `jobId`.
- The worker processes the job and produces at least **two** variants in S3 output.
- Job status transitions correctly and ends in `DONE` (or `FAILED` on error).
- Downloads endpoint returns valid pre-signed URLs for completed variants.

### 3.2 DevOps Done (portfolio-grade)
- Infrastructure can be provisioned via **Terraform** (single environment).
- CI (PR checks) runs: lint + unit tests + build (API + worker).
- CD (main branch) deploys **API via Blue/Green** and runs **smoke tests**.
- A rollback path exists:
  - either smoke test failure blocks deploy / triggers rollback
  - or a CloudWatch alarm triggers rollback (bounded: at least one alarm)

### 3.3 Testing Done (bounded but real)
- Unit tests exist for:
  - request validation
  - idempotency behavior
  - state transition rules
  - worker processing (happy path + one failure case)
- Smoke tests exist and run after deploy:
  - `/healthz` and `/readyz`
  - minimal E2E: upload → job → poll → downloads (time-bounded)

### 3.4 Observability Done (minimal but meaningful)
- API exposes `/metrics` with request count + latency + error count.
- Worker exposes `/metrics` with jobs processed/failed + processing duration.
- Grafana dashboard shows, at minimum:
  - API error rate + latency
  - jobs created vs jobs processed
  - worker processing time
  - queue depth (or oldest message age)

### 3.5 Documentation Done
- Wiki contains:
  - Architecture and System Flows
  - Contracts (API + SQS message schema)
  - DevOps & Infrastructure
  - Testing Strategy
  - Observability & Operations
  - Demo Script

---

## 4) Stop Rules (Anti-Scope-Creep)

If any of the following happens, we **do not expand scope**—we cut or defer:
- Anything requires a frontend UI to demonstrate value → **defer**
- Anything adds multi-tenancy/auth → **defer**
- Anything adds new AWS services beyond the agreed set → **defer**
- Anything requires more than 2–3 additional wiki pages to explain → **defer**
- Any feature that does not improve deployability, observability, or correctness → **defer**

**Feature Freeze Rule:** After Week 4, no new product features are added.  
Weeks 5–6 are only for: Blue/Green demos, dashboards, runbooks, and demo packaging.

## 5) Optional Nice-to-haves if time permits:

- Scaling the worker based on number of queued requests (up and down).
- Canary-style traffic shifting profile documented (e.g., 10% → 50% → 100%) and used in demo.
- Synthetic “chaos toggle” (CHAOS_MODE) to inject latency/5xx for demo (kept off by default).