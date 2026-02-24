# Observability and Operations (metrics, dashboards, alarms, DLQ runbook)

This page defines the **minimum observability** and **operational runbooks** for ImageResizer-Pro.

**Goal:** provide enough signals to (a) debug failures quickly, (b) prove DevOps maturity in demos, and (c) support rollback decisions during Blue/Green deployments.

---

## 1) What we observe (signals)

### 1.1 Golden signals (API)
We care about:
- **Traffic**: requests per second (RPS)
- **Errors**: 4xx/5xx rate (especially 5xx)
- **Latency**: p50/p95/p99
- **Saturation** (optional): CPU/memory, connection counts

### 1.2 Work signals (Worker + Queue)
We care about:
- **Throughput**: jobs processed per minute
- **Failure rate**: jobs failed per minute
- **Processing time**: p95 processing duration
- **Backlog**: SQS queue depth
- **Staleness**: age of oldest message (optional but great for demos)

---

## 2) Metrics (Prometheus)

### 2.1 Metrics endpoints
Both services expose:
- `GET /metrics` (Prometheus exposition format)

### 2.2 API metrics (minimum set)
Recommended metric names (examples):
- `http_requests_total{method,route,status}`
- `http_request_duration_seconds_bucket{method,route}`
- `http_request_duration_seconds_count{method,route}`
- `http_request_duration_seconds_sum{method,route}`

Job-related API metrics:
- `jobs_created_total`
- `jobs_enqueued_total`
- `jobs_create_failed_total`

### 2.3 Worker metrics (minimum set)
Recommended worker metrics:
- `jobs_started_total`
- `jobs_completed_total`
- `jobs_failed_total`
- `job_processing_duration_seconds_bucket`
- `job_processing_duration_seconds_count`
- `job_processing_duration_seconds_sum`

Optional (nice-to-have):
- `variants_generated_total{variant}`
- `storage_download_errors_total`
- `storage_upload_errors_total`

---

## 3) Dashboards (Grafana)

### 3.1 Required dashboard panels (minimal but real)

**API panels**
1. **API RPS** (requests/sec)
2. **API error rate** (5xx over time; optionally 4xx too)
3. **API latency** (p95)

**Worker + queue panels**
4. **Jobs created vs jobs completed** (two lines)
5. **Job processing p95 duration**
6. **Queue depth** (ApproximateNumberOfMessagesVisible)
7. (Optional) **Age of oldest message**

> Keep the dashboard small: 6–8 panels max.

### 3.2 Demo narrative (recommended)
When recording a video:
- Start a batch of jobs → show queue depth rising
- Show worker throughput draining queue
- Trigger a failure scenario → show jobs_failed_total increases
- Deploy a new API version via Blue/Green → correlate deploy time with metrics

---

## 4) Logs (CloudWatch)

### 4.1 What must be logged
Both API and worker should log:
- `jobId` (always)
- action/event (created, enqueued, started, completed, failed)
- error summary (no stack trace required, but ok if present)
- elapsed time (for worker processing)
- storage keys: `inputKey`, `outputKey` (safe; avoid secrets)

### 4.2 Correlation IDs (recommended)
- Use `jobId` as the primary correlation key across services.
- If you add `requestId` (from API), include it in logs for traceability.

---

## 5) Alarms (bounded)

Alarms are intentionally minimal for MVP. Prefer **one** rollback-relevant alarm.

### 5.1 Recommended rollback alarm (API)
Pick ONE:
- **Target 5xx rate** exceeds threshold for N minutes, OR
- **Target response time** exceeds threshold for N minutes

This alarm can be attached to the CodeDeploy deployment group for rollback (optional), or used as a manual signal.

### 5.2 Worker alarms (optional)
- DLQ has messages > 0
- Queue age of oldest message too high

---

## 6) DLQ runbook (Dead-Letter Queue)

### 6.1 What is a DLQ?
A DLQ (Dead-Letter Queue) is a separate SQS queue where messages go after repeated failures.
This prevents “poison messages” from retrying forever and blocking normal throughput.

### 6.2 Symptoms
- Jobs stuck in `QUEUED` or `RUNNING` for too long
- `jobs_failed_total` rising rapidly
- DLQ has non-zero messages
- Queue depth is not draining

### 6.3 Triage checklist (fast)
1. Confirm DLQ message count > 0 (CloudWatch / SQS console)
2. Identify the associated `jobId` from the message body
3. Look up the job record in DynamoDB (`GET /v1/jobs/{jobId}`)
4. Check worker logs around that `jobId`
5. Classify the failure:
   - **Retryable** (transient: storage/network)
   - **Non-retryable** (bad input, unsupported format, bug)

### 6.4 Resolution paths
**Path A — Bug fix required**
- Fix code, deploy worker
- Then re-drive messages from DLQ back to main queue

**Path B — Bad input / non-retryable**
- Mark job `FAILED` (if not already)
- Do **not** re-drive the message

### 6.5 Re-drive procedure (manual, bounded)
After you fix the root cause:
- Use the AWS console “Redrive to source queue” (SQS UI), OR
- Use AWS CLI to move messages back to the main queue (optional)

> MVP rule: manual redrive is fine. No custom tooling required.

---

## 7) Operational scenarios (what we can demo)

### 7.1 Blue/Green deployment visibility
- Trigger a deployment
- Show traffic shifting (CodeDeploy/ECS)
- Show API metrics remain stable (or degrade intentionally in chaos demo)

### 7.2 Controlled failure (safe demo)
Two bounded options:
- **API chaos toggle**: add latency or return 5xx for a small percent of requests
- **Worker failure case**: submit an intentionally bad job so it fails and lands in DLQ

### 7.3 Self-healing (ECS)
- Stop a worker task intentionally
- Show ECS replaces it automatically
- Show queue continues draining

---

## 8) Definition of Done (Observability & Ops)

This page is satisfied when:
- API and worker expose `/metrics`
- Grafana dashboard shows API + worker + queue signals (minimal set)
- CloudWatch logs are available for both services
- DLQ exists and the runbook above is valid
- At least one rollback-relevant alarm exists (or smoke-test gating is demonstrable)
