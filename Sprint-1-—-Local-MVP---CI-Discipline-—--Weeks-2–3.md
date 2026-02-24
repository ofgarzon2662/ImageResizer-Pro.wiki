# Sprint 1 — Local MVP + CI Discipline (FastAPI + MinIO + Redis) — Weeks 2–3

**Tech choices (locked for Sprint 1):**
- API: **Python + FastAPI**
- Worker: **Python worker process**
- Local object storage: **MinIO** (S3-compatible)
- Local queue: **Redis**
- Local job store: **SQLite** (recommended) OR in-memory (allowed)
- Image processing: **Pillow** (PIL)
- Metrics: `prometheus-client` (minimal counters + histograms)
- Containers: Docker + Docker Compose

Time budget: **~12 hours total** (6h/week × 2 weeks).

---

## 1) Sprint Goal

By the end of Sprint 1:
- Local happy-path works: upload → create job → status → downloads.
- Worker resizes images and uploads outputs to MinIO.
- CI runs on every PR: lint + unit tests + docker build.
- Postman collection can run the full flow end-to-end locally.

---

## 2) Local Architecture (Sprint 1)

Docker Compose services:
- `api` (FastAPI)
- `worker` (Python)
- `redis` (queue)
- `minio` (S3-compatible storage)
- `postgres` **NOT used in Sprint 1** (explicitly out)
- `grafana/prometheus` **NOT required in Sprint 1**

Data flow:
1) API generates MinIO pre-signed URL (`POST /v1/uploads`)
2) Client uploads binary directly to MinIO using the URL
3) Client calls `POST /v1/jobs` with `inputKey + variants`
4) API enqueues job into Redis
5) Worker consumes job, downloads input from MinIO, generates variants, uploads outputs, updates job store
6) Client polls `GET /v1/jobs/{jobId}` and then calls `GET /downloads`

---

## 3) Deliverables (super specific)

### 3.1 Repo structure (required)
```
api/
  app/
    main.py
    models.py         # Pydantic request/response models
    routes/
      health.py
      uploads.py
      jobs.py
    services/
      storage.py       # MinIO presign + get/put helpers
      queue.py         # Redis enqueue
      jobs_store.py    # SQLite or in-memory
      metrics.py
  tests/
  Dockerfile
worker/
  worker.py
  services/
    storage.py
    queue.py
    jobs_store.py
    image.py          # Pillow resize helpers
    metrics.py
  tests/
  Dockerfile
docker-compose.yml
Makefile (or scripts/)
docs/postman/
README.md
```

### 3.2 docker-compose (required)
`docker compose up --build` must start:
- `minio` with a default bucket created on startup (input + output or a single bucket with prefixes)
- `redis`
- `api`
- `worker`

### 3.3 Environment variables (required)
API:
- `MINIO_ENDPOINT` (e.g., `minio:9000`)
- `MINIO_ACCESS_KEY`
- `MINIO_SECRET_KEY`
- `MINIO_BUCKET` (or input/output buckets)
- `REDIS_URL` (e.g., `redis://redis:6379/0`)
- `JOBS_DB_PATH` (if SQLite)
- `UPLOAD_URL_TTL_SECONDS` (e.g., 900)

Worker:
- same MinIO + Redis + DB vars

---

## 4) API Contracts (Sprint 1 must match wiki)

### 4.1 Health
- `GET /healthz` → 200
- `GET /readyz` → 200 only if Redis + MinIO reachable

### 4.2 Uploads
- `POST /v1/uploads`
  - Request: `{ "contentType": "image/jpeg", "fileName": "x.jpg" }`
  - Response: `{ "uploadUrl": "...", "inputKey": "...", "expiresInSeconds": 900 }`

### 4.3 Jobs
- `POST /v1/jobs`
  - Request: `{ "inputKey": "...", "variants": [ {name,width,format} ] }`
  - Response: `{ "jobId": "...", "status": "QUEUED", "createdAt": "..." }`

- `GET /v1/jobs/{jobId}`
  - Response includes: `jobId, status, inputKey, variants[], error, createdAt, updatedAt`

- `GET /v1/jobs/{jobId}/downloads`
  - Response includes pre-signed URLs for completed variants (MinIO)

### 4.4 Validation (must be enforced)
- Max variants: 5
- Width: 64–2048
- Format: jpeg|png|webp
- Variant name unique per job

---

## 5) Worker behavior (Sprint 1)

### 5.1 Consume queue message from Redis
Message body includes:
- `jobId`
- `inputKey`
- `variants[]`

### 5.2 Processing steps
For each message:
1) set job `RUNNING`
2) download input bytes from MinIO
3) generate variants with Pillow
4) upload outputs to MinIO under:
   - `outputs/<jobId>/<variantName>.<format>`
5) update job:
   - variant statuses + outputKey
   - set job `DONE` if all succeed
   - set job `FAILED` on non-retryable error

---

## 6) Job store (Sprint 1 bounded choice)

Choose ONE:
- **SQLite (recommended)**: a simple `jobs` table storing job JSON
- **In-memory**: a dict in the API process (acceptable, but resets on restart)

If SQLite:
- Single file DB (e.g., `./data/jobs.db`)
- Minimal schema: `job_id TEXT PK`, `status TEXT`, `job_json TEXT`, timestamps

---

## 7) Postman deliverables (must run end-to-end)

Export collection to:
- `docs/postman/ImageResizer-Pro.local.postman_collection.json`

Requests (exact):
1. `GET {{apiBaseUrl}}/healthz`
2. `GET {{apiBaseUrl}}/readyz`
3. `POST {{apiBaseUrl}}/v1/uploads`
4. `PUT {{uploadUrl}}` (binary file, correct Content-Type)
5. `POST {{apiBaseUrl}}/v1/jobs`
6. `GET {{apiBaseUrl}}/v1/jobs/{{jobId}}` (poll)
7. `GET {{apiBaseUrl}}/v1/jobs/{{jobId}}/downloads`

---

## 8) CI deliverables (PR gates)

GitHub Actions PR workflow must run:
- `ruff` (lint) for API + worker
- `pytest` for API + worker
- `docker build` for API + worker

Minimum tests:
- API: variants validation (bounds + dup names)
- Worker: output naming + resize helper happy path (mock I/O)

---

## 9) Observability starter (Sprint 1 only)

Both services expose `GET /metrics` with minimal metrics:
- API: `jobs_created_total`, `jobs_enqueued_total`
- Worker: `jobs_completed_total`, `jobs_failed_total`, `job_processing_duration_seconds`

No Grafana dashboard required in Sprint 1.

---

## 10) Exit Criteria (Sprint 1 Done)

Sprint 1 is done when:
- A Postman run succeeds end-to-end locally
- At least **2 variants** are produced and downloadable
- CI PR checks are green and enforced
- README contains a “Local Quickstart” that works

---

## 11) Explicit Non-Goals (Sprint 1)

Not allowed in Sprint 1:
- AWS provisioning
- Terraform real resources
- Blue/Green deployments
- DLQ behavior (cloud-only)
- Grafana dashboards
- Perfect reliability tuning
