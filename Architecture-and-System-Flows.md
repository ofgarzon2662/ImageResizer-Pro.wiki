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

```
sequenceDiagram
autonumber
actor C as Client (Postman/CLI/UI)
participant API as API (FastAPI)
participant DB as Job Store (SQLite/Postgres)
participant Q as Redis Queue
participant S3 as MinIO (S3-compatible)
participant W as Worker

%% =========================
%% Upload + Job creation
%% =========================
C->>API: POST /v1/uploads\n{contentType, fileName}
API->>S3: Create pre-signed PUT URL\n(no bytes)
S3-->>API: uploadUrl + inputKey + expiresIn
API-->>C: 200 {uploadUrl, inputKey, expiresInSeconds}

C->>S3: PUT uploadUrl\n(binary image bytes)\nContent-Type: image/*
S3-->>C: 200 OK (uploaded)

C->>API: POST /v1/jobs\n{inputKey, variants[]}\n(+ Idempotency-Key optional)
API->>API: Validate request\n- variants <= 5\n- width 64..2048\n- format in {jpeg,png,webp}\n- unique variant names
API->>DB: INSERT job item\nstatus=CREATED\nstore inputKey, variants\ncreatedAt/updatedAt
DB-->>API: OK

API->>Q: ENQUEUE message\n{jobId, inputKey, variants[], outputPrefix}
Q-->>API: OK
API->>DB: UPDATE job\nstatus=QUEUED\nupdatedAt=now
DB-->>API: OK
API-->>C: 201 {jobId, status=QUEUED, createdAt}

%% =========================
%% Worker processing
%% =========================
W->>Q: DEQUEUE message
Q-->>W: {jobId, inputKey, variants[], outputPrefix}

W->>DB: UPDATE job\nstatus=RUNNING\nupdatedAt=now
DB-->>W: OK

W->>S3: GET object (inputKey)\n(download input bytes)
S3-->>W: 200 (image bytes)

loop For each variant in variants[]
  W->>W: Resize + convert\n(Pillow)\n{name,width,format}
  W->>S3: PUT output object\noutputs/<jobId>/<name>.<format>
  S3-->>W: 200 OK
  W->>DB: UPDATE job variant\nvariant.status=DONE\nvariant.outputKey=...
  DB-->>W: OK
end

W->>DB: UPDATE job\nstatus=DONE\nupdatedAt=now
DB-->>W: OK

%% =========================
%% Client polling + downloads
%% =========================
loop Poll until DONE/FAILED (time-bounded)
  C->>API: GET /v1/jobs/{jobId}
  API->>DB: SELECT job by jobId
  DB-->>API: job item (status + variants)
  API-->>C: 200 job status payload
end

C->>API: GET /v1/jobs/{jobId}/downloads
API->>DB: SELECT job outputs\n(variant outputKey list)
DB-->>API: outputKeys for DONE variants

loop For each completed variant
  API->>S3: Create pre-signed GET URL\n(for outputKey)\n(no bytes)
  S3-->>API: downloadUrl + expiresIn
end

API-->>C: 200 {downloads:[{name,format,url,expiresInSeconds},...]}

loop Download each result (optional)
  C->>S3: GET downloadUrl\n(binary output)
  S3-->>C: 200 (resized image bytes)
end

%% =========================
%% Failure paths (documented but not executed here)
%% =========================
rect rgb(255, 245, 245)
note over W,DB: Failure path (example)\n- If download/processing/upload fails:\n  - W updates job status=FAILED\n  - (cloud later) message retries then DLQ\nLocal: decide retry policy in worker (bounded)
end
```

## 6) State Machine Diagram
![State Machine Diagram](https://github.com/user-attachments/assets/b31570b1-9a6d-4b4f-aec0-e0f53b4d3b03)

```
stateDiagram-v2
    [*] --> CREATED: API creates job record

    CREATED --> QUEUED: API enqueues message\n(only if enqueue succeeds)

    QUEUED --> RUNNING: Worker starts processing\n(consume queue message)

    RUNNING --> DONE: Worker finishes all variants\n(outputs uploaded, job updated)

    RUNNING --> FAILED: Worker hits non-retryable error\n(or retries exhausted)

    QUEUED --> FAILED: Worker cannot start / input missing\n(unrecoverable)

    DONE --> [*]
    FAILED --> [*]

    note right of CREATED
      Owner: API
      Job exists but not yet queued
    end note

    note right of QUEUED
      Owner: API set QUEUED
      Worker may start next
    end note

    note right of RUNNING
      Owner: Worker
      May update per-variant status/outputKey
    end note

    note right of DONE
      Terminal state
      Downloads endpoint returns URLs
    end note

    note right of FAILED
      Terminal state
      Error field populated
    end note
```

State transitions are persisted in the job store on every transition. API owns CREATED→QUEUED; Worker owns QUEUED→RUNNING→DONE/FAILED.