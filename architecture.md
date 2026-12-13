# PDF Generation Service — Architecture

## 1. Scope

This is a proposed design for an independent PDF service. Django remains the system of record and is not re-architected. The API accepts canonical snapshots; workers render them asynchronously. This repository does not claim that the service has been implemented or load-tested.

## 2. Components and data flow

```mermaid
flowchart LR
    U[Customer / ERP UI] -->|HTTPS| DJ[Django ERP monolith]
    DJ -->|Authenticated HTTPS + snapshot refs| API[FastAPI control plane]
    API --> AUTH[Auth / tenant checks / schema validation / idempotency]
    AUTH --> DB[(Existing RDS PostgreSQL<br/>separate schema and DB user)]
    AUTH --> S3S[(Private S3 snapshot objects<br/>versioned and encrypted)]
    AUTH --> Q1[SQS single queue]
    AUTH --> Q2[SQS bulk queue]
    AUTH --> Q3[SQS large-document queue]
    Q1 --> WP[Node.js + Puppeteer worker pool<br/>2 active render slots total]
    Q2 --> WP
    Q3 --> WP
    WP --> PDF[(Private S3 PDF artifacts)]
    WP --> DB
    DB --> AGG[Batch status aggregator]
    AGG --> ZIP[ZIP builder + failure manifest]
    PDF --> ZIP
    ZIP --> Z[(Private S3 ZIP artifacts)]
    API -->|Status / progress| DJ
    API -->|Short-lived signed URL| U
    PDF -->|Range GET| U
    Z -->|Range GET| U
    API -.-> OBS[Logs / metrics / alarms]
    WP -.-> OBS
    AGG -.-> OBS
```

**Important sizing detail:** the three queues are logical workload lanes, not three separately funded worker fleets. The budget baseline has one 8 GiB worker host and a hard cap of two active Chromium renders total. A large-document task uses a slot on that same host; it does not add a third concurrent render.


## 2.1 Existing cache and storage responsibilities

The existing Redis instance remains the ERP cache. It may hold short-lived, rebuildable values such as a recently-read batch progress response or template metadata, with a TTL. It is not the source of truth for jobs, snapshots, artifact metadata or download offsets, and it is not the durable work queue. Losing Redis must not lose a job or make a batch unrecoverable. PostgreSQL remains authoritative for job and batch state; SQS remains the durable delivery mechanism; S3 holds immutable PDF, ZIP and snapshot objects. The browser download manager stores its own resumable byte offset in browser-persistent storage.

## 3. Request flow

### Single document

1. Django materializes a complete invoice/PO snapshot and calls `POST /v1/documents`.
2. API authenticates the ERP service, validates tenant/document/template fields and checks the idempotency key.
3. API stores the snapshot durably, creates the job row and sends a small SQS message containing IDs/object references.
4. Worker claims the job using a conditional database lease, renders with the pinned template version, uploads the PDF and computes SHA-256.
5. Worker commits the artifact version, digest and terminal status before acknowledging the SQS message.
6. Customer polls status; API authorizes tenant ownership and returns a short-lived signed URL when ready.

### Bulk request

1. Django creates all document payloads from one consistent database view/revision contract.
2. API creates a parent batch and up to 100 child jobs, persists snapshot references and publishes child messages.
3. Each child renders independently. Batch progress is derived from child states.
4. When every child is terminal, the aggregator builds a ZIP of successful PDFs plus a failure manifest.
5. The batch is not marked downloadable until every expected child has reached a terminal state and the ZIP plus manifest are committed. If one or more PDFs have a permanent rendering failure after bounded retries, the batch is marked `PARTIAL_FAILED`; the successful PDFs remain available and the manifest identifies the failed document IDs and reasons. This is a rendering outcome, not a response to a customer's network disconnect.
6. For a successful batch, the ZIP is uploaded once as an immutable S3 object. The UI starts a resumable download session; it does not stream the ZIP through Django or the PDF API.

## 4. Illustrative API contract

### `POST /v1/documents`

Headers:
- `Authorization: Bearer <service-token>` (or mTLS identity)
- `Idempotency-Key: <unique-key>`

Body:
- `tenant_id`
- `document_id`
- `document_type`: `INVOICE` or `PURCHASE_ORDER`
- `document_revision`
- `template_version`
- `document_snapshot`: complete canonical render input

Returns `202 Accepted` with `job_id` and `status_url`. A duplicate idempotency key returns the existing job. A download URL is returned only when the artifact is ready.

### `POST /v1/batches`

Body:
- `tenant_id`
- `batch_idempotency_key`
- `snapshot_id`
- `documents`: 1–100 immutable document snapshot references

Returns `202 Accepted` with `batch_id`, `status_url` and document count. Large payloads should be stored as immutable snapshot objects, not embedded in SQS messages.

### `GET /v1/batches/{batch_id}`

Example response:

```json
{
  "batch_id": "batch_123",
  "status": "PROCESSING",
  "total": 100,
  "queued": 12,
  "running": 3,
  "succeeded": 82,
  "failed": 3,
  "processed": 85,
  "progress_percent": 85,
  "zip_status": "NOT_READY"
}
```

Progress means terminal child jobs (`succeeded + failed + cancelled`), not successful PDFs alone. The UI must show success and failure counts separately.

### Download endpoints

- `POST /v1/batches/{batch_id}/download-sessions`
- `POST /v1/download-sessions/{session_id}/refresh-url`
- `GET /v1/documents/{job_id}/download` (individual PDF fallback)

The API checks tenant ownership and artifact state, then creates a short-lived download session for the exact S3 object version. The session response contains the session ID, object version, byte length, ETag validator, SHA-256 checksum and a short-lived signed URL. Refreshing the URL is allowed only for that same session and object version. The API does not proxy file bytes. The browser sends range requests directly to S3. S3 CORS must allow the ERP origin and `GET` with the `Range` header, and expose `ETag`, `Content-Range`, `Accept-Ranges` and `Content-Length` to the browser.

## 5. State, retries and idempotency

Child job:

`ACCEPTED → SNAPSHOTTED → QUEUED → RUNNING → UPLOADING → SUCCEEDED`

Terminal alternatives: `FAILED_PERMANENT`, `CANCELLED`.

- Retry only transient errors (temporary S3/network errors, worker interruption).
- Use bounded exponential backoff with jitter.
- A conditional database lease prevents two workers from owning the same logical job concurrently.
- SQS Standard is at-least-once. Deterministic object keys and committed job state make redelivery idempotent.
- A worker acknowledges a message only after the final state is durable.
- Set visibility timeout longer than normal render timeout and extend it for long work.
- Move poison messages to a DLQ after bounded attempts.
- Reconcile orphan objects if upload succeeds but the database commit fails.

Batch:

`ACCEPTED → SNAPSHOTTED → PROCESSING → ZIP_BUILDING → COMPLETED | PARTIAL_FAILED | FAILED`

`PARTIAL_FAILED` means some child PDFs and a ZIP/manifest are available. `FAILED` means no usable batch result or ZIP creation failed permanently.

## 6. Implementation-Level Design Examples

The following snippets illustrate how the critical architectural guarantees can be implemented. They are representative examples, not production-ready application code.

### 6.1 Atomic Job Creation and Transactional Outbox

[PostgreSQL transaction demonstrating that job creation and outbox insertion happen atomically.]

### 6.2 Atomic Admission Control

[SQL or pseudocode demonstrating capacity reservation, including pending, processing and retry-pending jobs.]

### 6.3 Worker Job Claiming and Lease Management

[SQL demonstrating conditional job claiming, lease ownership and recovery after lease expiry.]

### 6.4 Idempotent Artifact Finalization

[Pseudocode demonstrating artifact verification, checksum validation and safe PostgreSQL state transitions after S3 upload.]

## 7. Consistent batch snapshot

The 87th invoice must not be fetched from live ERP tables minutes after the batch starts. Django must:

1. Start a consistent read transaction (or call a revisioned snapshot API).
2. Materialize all render-affecting values for every document: parties, addresses, GST identifiers, line items, tax rates, discounts, currency, totals, terms and document revision.
3. Persist the materialized payloads durably and record the snapshot/revision identifier.
4. Commit the transaction before asynchronous rendering continues.

Do not hold a database transaction open while PDF workers render. Workers consume only immutable snapshot references. If ERP cannot provide a consistent snapshot, the integration cannot promise point-in-time batch consistency.

## 8. Large-document rendering

- Classify by row count and estimated HTML bytes.
- Normal documents use the normal lane.
- 500+ row or high-complexity documents use the large-document lane, with at most one such job active at a time on the baseline host.
- All queues share a hard cap of two active Chromium renders total.
- Render bounded row chunks (initially 50–100 rows, tuned by benchmark) into separate PDF segments.
- Merge segments in source order.
- Repeat table headings and preserve widths, page numbering, continuation labels and totals.
- Compute totals from canonical snapshot values, not rounded chunk subtotals.
- Enforce maximum rows, HTML bytes, pages and render duration.
- Do not retry deterministic OOM or invalid input indefinitely.

CSS page breaks alone are not considered a memory fix because all rows may still exist in one DOM.

## 9. Downloads that survive unreliable internet

A browser download that starts from byte zero every time is not acceptable for a 50–100 PDF batch. The design therefore treats the download as a resumable client workflow, not just an S3 URL.

1. **Build once:** After rendering finishes, create one ZIP and upload it to private S3. Store its exact object version, byte length, ETag (as an HTTP validator) and SHA-256 checksum. Do not rebuild it when a customer disconnects.
2. **Persist progress in the client:** The ERP UI's download manager writes received byte ranges to browser-persistent storage (IndexedDB or Origin Private File System where supported). It records the object version, ETag, total length and next byte offset. A page refresh or temporary network loss must not erase the saved offset.
3. **Fetch in bounded chunks:** Request fixed-size ranges (for example, 8 MiB) using `Range: bytes=start-end` and `If-Range: <etag>`. Require HTTP `206 Partial Content` and validate `Content-Range` before appending bytes. A `200` response means the server did not honor the range; do not append it to an existing partial file.
4. **Retry automatically:** On connection reset, timeout or retryable 5xx, keep the already received chunks and retry the same next range with bounded exponential backoff and jitter. Show bytes downloaded, total bytes, percentage, pause/resume and retry status in the UI. Do not restart from zero for a transient interruption.
5. **Renew expired URLs:** If the signed URL expires, call the API for a fresh URL scoped to the same immutable S3 object version, then continue from the last verified byte offset. The URL is a transport credential; its expiry must not invalidate the download session.
6. **Verify before completion:** Once all bytes are present, verify the full ZIP SHA-256 against the checksum recorded by the service. Only then expose the completed ZIP to the user and clear temporary chunks. If the checksum fails, retain diagnostic state and restart the affected transfer rather than delivering a corrupt archive.
7. **Offer a fallback:** The batch manifest lists every document and its status. Users can download an individual successful PDF again without regenerating it. If a PDF render itself permanently failed, the UI offers a retry for that child job; this is separate from resuming a network transfer.

The client must use a supported browser storage path and handle storage quota errors explicitly. If persistent browser storage is unavailable or the user declines it, offer the simpler direct ZIP download with a clear warning that automatic resume may not be available in that browser. Validate Range behaviour through the actual S3/CDN/browser path. S3 ETag is used as a version validator, not treated as a cryptographic checksum; SHA-256 is the integrity check.

## 10. Tamper evidence and archival

After producing the exact final PDF bytes, calculate SHA-256. Record the digest alongside:
- S3 bucket, key and version ID
- Tenant and document ID/revision
- Template version
- Generation timestamp and actor
- Batch ID, where applicable

Verification downloads that exact object version and recomputes SHA-256. A digest in a mutable database detects accidental changes only while the digest remains trusted. If privileged DB tampering is in scope, sign the digest with a KMS-protected key or write it to an independently controlled immutable audit destination. S3 versioning preserves object history; Object Lock is enabled only after compliance specifies WORM retention/legal hold. Retention duration remains an open requirement.

## 11. Security and operations

- Private S3 buckets; block public access; least-privilege IAM roles.
- Authenticated Django-to-service calls and tenant authorization on every job/status/download lookup.
- Short-lived signed URLs; never log URL query strings.
- TLS in transit; encryption at rest; managed secret storage.
- Reject arbitrary user-supplied HTML and untrusted remote resource URLs. Escape text and allowlist template assets.
- Metrics: queue age/depth by lane, accepted/rejected rate, render p50/p95, worker RSS, Chromium restarts, OOM, retries/DLQ, batch completion, ZIP duration, S3 failures and egress; download resume count, bytes retransferred, range failures, checksum failures and signed-URL renewals.
- Alerts: queue age near SLO, memory threshold, repeated OOM, DLQ growth, artifact upload failures and monthly budget threshold.

## 12. SLO boundary

The API should acknowledge a valid admitted request quickly. PDF-ready within five seconds is only a best-effort target when a request is admitted and a render slot is free. The combined peak implies 62.5–100 concurrent renders and 25–40 GB of renderer memory alone. The budget baseline is much smaller and therefore uses queueing and backpressure. Product must define whether the five-second target is acknowledgement, ready time or first byte, plus its p95/p99 load profile.
