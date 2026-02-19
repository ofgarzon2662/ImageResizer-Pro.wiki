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
}