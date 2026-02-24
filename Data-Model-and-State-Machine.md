# Data Model and State Machine (DynamoDB item + transitions)

This page defines:
1) The **single DynamoDB item** used to represent a job  
2) The **state machine** and **who** is allowed to transition states  
3) The **minimum fields** needed to support `/jobs`, `/downloads`, and the worker

---

## 1) DynamoDB Table

### 1.1 Table name
`ImageResizerJobs` (example)

### 1.2 Primary key
- **PK**: `jobId` (string)

No sort key is required for the MVP.

> Goal: one job = one item. Keep it simple.

---

## 2) Job item schema (MVP)

### 2.1 Required top-level fields
- `jobId` (string, PK)
- `status` (string: CREATED|QUEUED|RUNNING|DONE|FAILED)
- `inputKey` (string) — storage key to the uploaded input image
- `variants` (list) — requested outputs + per-variant status
- `createdAt` (ISO string)
- `updatedAt` (ISO string)
- `error` (string | null)

### 2.2 Optional fields (nice but still bounded)
- `idempotencyKey` (string | null) — if you implement idempotency
- `contentType` (string | null) — e.g., image/jpeg
- `expiresAt` (number epoch seconds | null) — TTL if you choose to auto-expire jobs

---

## 3) Variant model (stored inside the job item)

Each variant is stored as an object inside `variants[]`:

- `name` (string) — e.g., thumb, medium (unique within the job)
- `width` (number)
- `format` (string) — jpeg|png|webp
- `status` (string) — PENDING|RUNNING|DONE|FAILED (variant-level)
- `outputKey` (string | null) — storage key for the produced output
- `error` (string | null) — variant-specific error (optional)

> Variant-level status is optional, but it makes demos + debugging much nicer.

---

## 4) Example DynamoDB item (JSON)

```json
{
  "jobId": "job_01J...ABC",
  "status": "RUNNING",
  "inputKey": "uploads/2026/02/19/2c2e9b2d-photo.jpg",
  "variants": [
    {
      "name": "thumb",
      "width": 200,
      "format": "webp",
      "status": "DONE",
      "outputKey": "outputs/job_01J...ABC/thumb.webp",
      "error": null
    },
    {
      "name": "medium",
      "width": 800,
      "format": "jpeg",
      "status": "RUNNING",
      "outputKey": null,
      "error": null
    }
  ],
  "error": null,
  "createdAt": "2026-02-19T20:12:01Z",
  "updatedAt": "2026-02-19T20:12:09Z"
}
```

---

## 5) Output key naming convention (bounded)

To keep downloads simple and predictable:

- Input objects live under:  
  `uploads/<yyyy>/<mm>/<dd>/<uuid>-<filename>`

- Output objects live under:  
  `outputs/<jobId>/<variantName>.<format>`

Example:
- `outputs/job_01J...ABC/thumb.webp`
- `outputs/job_01J...ABC/medium.jpeg`

---

## 6) Job state machine (MVP)

### 6.1 States
`CREATED → QUEUED → RUNNING → DONE` or `FAILED`

### 6.2 Who changes the state?
- **API**:
  - creates job item as `CREATED`
  - enqueues worker message
  - transitions to `QUEUED` only if enqueue succeeds
- **Worker**:
  - transitions `QUEUED → RUNNING`
  - writes per-variant results
  - transitions to `DONE` when all variants succeed
  - transitions to `FAILED` on non-retryable failure (or after retries)

### 6.3 Transition rules (allowed)
- `CREATED → QUEUED` (API only)
- `QUEUED → RUNNING` (Worker only)
- `RUNNING → DONE` (Worker only)
- `RUNNING → FAILED` (Worker only)
- `QUEUED → FAILED` (Worker only, if input missing or unrecoverable)

No other transitions are valid.

---

## 7) Concurrency + correctness rules (recommended)

To avoid weird races, use **conditional writes** in DynamoDB.

### 7.1 Worker start transition (guard)
When worker sets RUNNING, enforce:
- only transition if current status is `QUEUED`

(Conceptually: `ConditionExpression status = :queued`)

### 7.2 Finalization (DONE / FAILED)
- only allow `DONE` if current status is `RUNNING`
- only allow `FAILED` if current status is `RUNNING` or `QUEUED`

### 7.3 updatedAt
- always update `updatedAt` on any mutation

> These conditions make the system robust even if messages are delivered more than once.

---

## 8) Idempotency (optional MVP extension)

If implementing `Idempotency-Key`:
- Store `idempotencyKey` on the job item
- Recommended approach (still bounded): store a **separate DynamoDB item**:
  - `jobId = "idem#<Idempotency-Key>"`
  - contains `{ jobIdRef: "<realJobId>", expiresAt: <ttl> }`

This creates a clean lookup without adding a GSI.

---

## 9) Local vs Cloud storage mapping

The data model stays the same. Only the meaning of `inputKey`/`outputKey` changes:

- Local: keys refer to objects in **MinIO** (S3-compatible)
- Cloud: keys refer to objects in **AWS S3**

The API uses `outputKey` to generate a pre-signed URL for `/downloads` in both environments.
