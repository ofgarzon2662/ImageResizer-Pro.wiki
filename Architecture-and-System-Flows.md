# Architecture and System Flows (Local MVP)

This page documents the **local architecture** used in the ImageResizer-Pro MVP and the **architectural patterns** behind it.

> The local deployment mirrors the cloud design on purpose: the same contracts and the same flow, with local equivalents (MinIO + Redis + SQLite) standing in for AWS services.

---
<img width="1271" height="457" alt="Component Diagram" src="https://github.com/user-attachments/assets/a1e833f0-cb26-4072-a998-809779b8c15c" />

## 1) Local Architecture (What runs)

**Components**
- **Client** (Postman / CLI / future UI)
- **API** (FastAPI): control plane (contracts, validation, job creation, status, downloads)
- **Redis Queue**: async job queue for background processing
- **Worker**: consumes jobs, performs resizing, writes outputs
- **DB (SQLite or Postgres)**: job state store (local-only persistence)
- **MinIO (S3-compatible bucket)**: object storage for uploads and outputs

**Key property**
- The API does **not** proxy image bytes.
- Upload/download happens **directly between the client and MinIO** using **pre-signed URLs**.

---

## 2) System flow (Happy path)

1) Client calls API to get an upload URL  
   - `POST /v1/uploads` → returns `uploadUrl` + `inputKey`

2) Client uploads image directly to MinIO (data plane)  
   - `PUT uploadUrl` (binary file)

3) Client creates a job  
   - `POST /v1/jobs` with `inputKey` + `variants[]` → returns `jobId`

4) API enqueues async work  
   - API publishes a message to **Redis Queue** containing `jobId`, `inputKey`, `variants[]`

5) Worker processes the job  
   - consumes message
   - downloads input from MinIO (`inputKey`)
   - generates variants
   - uploads outputs to MinIO under `outputs/<jobId>/...`
   - updates job state in DB to `DONE` (or `FAILED`)

6) Client polls and downloads results  
   - `GET /v1/jobs/{jobId}` (until `DONE`)
   - `GET /v1/jobs/{jobId}/downloads` → returns pre-signed download URLs
   - Client `GET`s download URLs directly from MinIO

---

## 3) Architectural patterns used (and why)

### 3.1 Event-driven / asynchronous background processing
**Pattern:** Asynchronous processing via a queue + worker  
**Why:** Image resizing is CPU-bound and slow compared to API latency targets. The queue decouples request handling from processing and prevents API timeouts.

### 3.2 Worker / Queue (Competing consumers)
**Pattern:** Worker consumes jobs from a broker (Redis)  
**Why:** Enables scaling processing independently (later in cloud with SQS + ECS scaling). Keeps API simple and responsive.

### 3.3 Control plane vs Data plane separation
**Pattern:** API manages metadata + orchestration; storage handles large bytes  
**Why:** Upload/download bytes bypass the API, reducing complexity, cost, and timeouts. This is the standard “direct-to-object-storage” approach used in production systems.

### 3.4 Pre-signed URLs (capability-based access)
**Pattern:** API issues time-limited pre-signed URLs to storage  
**Why:** Client can upload/download without storage credentials. Access is time-bounded and scoped to a single object key.

### 3.5 Single-writer state machine (API + Worker responsibilities)
**Pattern:** API creates jobs and enqueues; Worker owns processing transitions  
**Why:** Clear ownership prevents ambiguous transitions and makes correctness/testability easier. The job lifecycle is explicit (`CREATED → QUEUED → RUNNING → DONE/FAILED`).

### 3.6 Polyglot “local equivalents” for cloud parity
**Pattern:** Local infra mimics cloud infra with compatible interfaces  
**Why:** MinIO is S3-compatible, so the same storage code paths work locally and in AWS. Redis stands in for SQS conceptually. This reduces migration friction in later sprints.

---

## 4) MVP boundary notes

This local architecture is intentionally minimal:
- No auth/tenancy
- No advanced scaling policies
- No complex networking
- No fancy workflow orchestration

It exists to validate:
- contracts
- async processing model
- direct-to-storage upload/download pattern
- job state machine behavior

## 5) Sequence Diagram
![AWS Control Plane Wallet-2026-02-25-000258](https://github.com/user-attachments/assets/5a7a9988-b7b2-4941-b108-ee59093b8291)


