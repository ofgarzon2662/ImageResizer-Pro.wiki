# Contracts (API endpoints + SQS message schema; what it gets/returns)

This page defines the **public contracts** for ImageResizer-Pro:
- HTTP API contracts (what clients call)
- Worker message contract (what the worker consumes)

The goal is **stability**: contracts should not change across local vs cloud, only the *implementation* behind them.

---

## 0) Local vs Cloud differences (minimal by design)

**Same contracts in both environments.** Differences are only:
- **Upload destination**
  - Local: pre-signed URL points to **MinIO** (S3-compatible)
  - Cloud: pre-signed URL points to **AWS S3**
- **Download URLs**
  - Local: MinIO pre-signed URLs
  - Cloud: S3 pre-signed URLs

Everything else (job schema, status model, endpoints) stays the same.

---

## 1) Common types

### 1.1 Variant
```json
{
  "name": "thumb",
  "width": 200,
  "format": "webp"
}```

## Rules (validated by API):

- name: required, unique within a job

- width: integer, 64–2048

- format: one of jpeg | png | webp

- max variants per job: 5

### 1.2 Job status (state machine)
One of:
- `CREATED`
- `QUEUED`
- `RUNNING`
- `DONE`
- `FAILED`

---

## 2) Error format (standard)

All 4xx/5xx responses use:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable summary",
    "details": {
      "field": "variants[0].width",
      "reason": "must be between 64 and 2048"
    }
  }
}```

