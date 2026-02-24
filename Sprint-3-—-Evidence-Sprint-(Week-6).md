# Sprint 3 — Evidence Sprint (Dashboards + Failure Demos) — Week 6

Sprint 3 is **not** about new product features. It is about producing **evidence artifacts**:
dashboards, failure scenarios, runbooks, and demo recordings.

Time budget: **~6 hours total**.

---

## 1) Sprint Goal

By the end of Sprint 3:
- Grafana shows the minimum “production signals” for API + worker + queue.
- You can demonstrate **2 failure scenarios** and recovery using dashboards/logs.
- A demo script exists (5–10 min) + screenshots (“evidence pack”).

---

## 2) Observability deliverables (super specific)

### 2.1 Metrics (required)
API `/metrics` must expose (at minimum):
- HTTP request count + latency histogram (or equivalent)
- `jobs_created_total`
- `jobs_enqueued_total`

Worker `/metrics` must expose (at minimum):
- `jobs_completed_total`
- `jobs_failed_total`
- `job_processing_duration_seconds` (histogram)

Queue metrics (required):
- SQS queue depth (ApproximateNumberOfMessagesVisible)
- (Optional) age of oldest message

### 2.2 Grafana dashboard (required; keep small)
Create a dashboard with **6–8 panels max**:

**API**
1. API RPS
2. API 5xx rate
3. API p95 latency

**Worker + queue**
1. Jobs created vs jobs completed
2. Worker job processing p95
3. Queue depth (messages visible)
4. DLQ messages visible (optional panel)
5. Oldest message age (optional panel)

Export dashboard JSON into repo:
- `docs/grafana/imageresizer-dashboard.json`

---

## 3) Failure scenarios (pick exactly these 2)

### Scenario A — Poison job → DLQ (required)
**What you will do**
- Submit a job that the worker will fail deterministically (e.g., unsupported image content, forced error flag).
- Confirm message retries and eventually ends in the **DLQ**.
- Confirm job status becomes `FAILED`.

**What you must capture**
- Screenshot: DLQ has messages > 0
- Screenshot: Grafana shows `jobs_failed_total` increased and/or DLQ panel non-zero
- Logs: worker error line containing `jobId`

**Runbook deliverable**
- Add a short “DLQ triage” section to the wiki (or keep it in Observability page):
  1) check DLQ count
  2) read message body (jobId)
  3) check job status in API
  4) check worker logs
  5) decide: re-drive vs mark failed

### Scenario B — Kill worker task → ECS self-healing (required)
**What you will do**
- Stop one running worker task in ECS (manually).
- Observe ECS starting a replacement task.
- Submit a small batch of jobs and show the system continues draining the queue.

**What you must capture**
- Screenshot: ECS shows task stopped + new task started
- Screenshot: Grafana queue depth rises briefly then drains
- Screenshot: jobs completed continues increasing

---

## 4) “Batch jobs” demo (optional but strong)
Not required, but a great clip if time permits.

Deliverable:
- `scripts/load_submit_100_jobs.py` (or k6 script) that:
  - reuses one `inputKey` to submit ~100 jobs quickly
  - prints jobIds (optional) and exits
- Dashboard shows backlog and drain behavior (queue depth + jobs completed)

---

## 5) Demo kit deliverables (must exist)

### 5.1 Demo script (required)
Create a page or file with a repeatable sequence:
- deploy API (Blue/Green)
- create upload URL + upload tiny image
- create job + poll to DONE
- open Grafana dashboard
- run failure scenarios A and B
- show recovery

Suggested location:
- Wiki page: **Demo Script (5–10 min walkthrough)**
- Optional file: `docs/demo/demo-script.md`

### 5.2 Evidence pack (required)
Capture and store in repo (or attach to wiki):
- Screenshot: CodeDeploy traffic shifting (Blue/Green)
- Screenshot: Grafana dashboard overview
- Screenshot: DLQ non-zero during poison message
- Screenshot: ECS worker replacement

---

## 6) Exit Criteria (Sprint 3 “Done”)

Sprint 3 is done when:
- Grafana dashboard exists and shows meaningful signals.
- Failure Scenario A (DLQ) is reproducible with a clear triage workflow.
- Failure Scenario B (worker replacement) is reproducible and visible in metrics.
- Demo script exists and can be executed in 5–10 minutes.

---

## 7) Explicit Non-Goals (Sprint 3)

Not allowed in Sprint 3:
- New product endpoints
- Major refactors
- Worker autoscaling tuning
- Multi-environment setup
- “Perfect” alerting or tracing (keep it bounded)
