# Approach Document

**Name:** Momin Uzma

**Assessment:** PDF Generation Microservice for an ERP Application  
**Submission type:** Architecture and engineering design (not an implementation)

> **Scope note:** This is a design submission. I have not implemented, deployed or load-tested the proposed service. Numbers marked as estimates are planning assumptions, not measured results. I have used AI as a review and exploration aid; the final decisions and unresolved trade-offs are called out below.

## 1. Initial Understanding

My first read was that this is not simply an HTML-to-PDF endpoint. It is a document-processing workflow with two very different workloads: individual documents that are latency-sensitive, and bulk jobs that need progress tracking and reliable delivery.

The difficult parts I identified were:

- A bulk request is up to 100 documents, so capacity must be calculated in **documents**, not HTTP requests.
- Puppeteer is memory-heavy. The brief gives 2–3 seconds and around 400 MB temporarily per render, and specifically says 500+ row purchase orders can crash Chromium.
- The 87th invoice example is a data-consistency problem. A queue by itself does not prevent the source data changing while a batch is being rendered.
- A large ZIP sent through the application server is fragile for customers with poor connectivity. The generated file needs to remain stable so a client can resume.
- A SHA-256 hash is useful for integrity checks, but only if the expected hash is protected from the same party who could modify the PDF.
- The stated peak arrival rate and the ₹12,500 monthly cap may not be simultaneously achievable. I need to show that conflict rather than imply that adding a queue solves it.

## 2. Assumptions & Clarifying Questions

### Assumptions

1. Django remains the system of record. It calls the PDF service over authenticated HTTPS; the PDF service does not update invoice or purchase-order business data.
2. Django supplies complete, canonical render data. Workers never query live invoice or PO tables while rendering.
3. A batch contains 1–100 documents. Each document has a stable ID, document type, revision and template version.
4. The ERP can materialize all documents in a batch from one consistent database snapshot or a revisioned snapshot API. Separate reads taken at different times are not sufficient.
5. The service is deployed in Mumbai (`ap-south-1`) as a planning assumption, subject to the actual ERP region and data-residency requirements.
6. 550 KB is a midpoint used for storage and bandwidth estimates. Actual PDF sizes may range from 100 KB to 1 MB.
7. 30,000 PDFs/month is the expected monthly volume, not a claim that the peak rate runs continuously.
8. The five-second expectation is ambiguous. I distinguish API acknowledgement, PDF-ready time and first byte. A two-slot budget baseline cannot guarantee PDF-ready within five seconds during the stated peak.
9. The ₹12,500 cap is treated as incremental service cost. Existing RDS PostgreSQL is assumed reusable only if the ERP owner approves spare capacity, connection limits, isolation and cost allocation. Existing Redis remains a short-lived cache only; it is not the job store or durable queue.
10. Retention duration, legal hold, deletion rules and the applicable compliance regime are not specified. I do not invent them.
11. The initial deployment is a low-cost baseline with admission control, not a fleet sized for sustained peak throughput.

### Questions for product / engineering

- Do the single and bulk peaks happen at the same time? How long does each peak last, and what is the burst shape?
- Does “single downloads start within five seconds” mean the API acknowledges the request, the PDF is ready, or the first byte is delivered? Is the target p95 or p99?
- Can Django create one point-in-time snapshot for all documents in a batch, including GST inputs and calculated totals?
- Is the five-second target applicable to 500+ row purchase orders?
- What retention period, deletion policy, legal hold and audit requirements apply? Is WORM storage mandatory?
- Is partial success acceptable for bulk requests? I assume yes: successful PDFs are delivered and failures are listed in a manifest.
- Can users cancel a batch? What happens to completed child PDFs?
- Must a reprint use the original template version or the latest approved template?
- What are the maximum payload size, line-item count, page count and render duration?
- Does the ₹12,500 include shared RDS, taxes, backups, support, archive retention and data egress?

## 3. Capacity Planning & Math

### 3.1 Convert request rate into document rate

The brief gives approximately 1,000 single requests/minute and 5–10 bulk requests/minute, with up to 100 PDFs per bulk request.

| Workload | Documents/minute | Documents/second |
|---|---:|---:|
| Singles | 1,000 | 16.67 |
| 5 full batches/min | 500 | 8.33 |
| 10 full batches/min | 1,000 | 16.67 |
| Combined lower bulk peak | 1,500 | 25.00 |
| Combined upper bulk peak | 2,000 | 33.33 |

This is the **offered load** if all bulk requests contain 100 documents and both peaks overlap. The brief does not say that they do or how long they last.

### 3.2 Concurrent renders and renderer memory

A first-order concurrency estimate uses Little’s Law:

`concurrent render slots = documents/second × render duration`

At 2.5 seconds:

- 25 × 2.5 = 62.5 concurrent renders.
- 33.33 × 2.5 = 83.3 concurrent renders.
- At 400 MB per render, renderer memory alone is approximately 25.0–33.3 GB.

At 3 seconds:

- 25 × 3 = 75 concurrent renders.
- 33.33 × 3 = 100 concurrent renders.
- Renderer memory alone is approximately 30–40 GB.

This excludes Node.js, Chromium parent processes, OS memory, temporary buffers, ZIP work, monitoring and safety headroom. It is therefore not credible to claim that one small worker can sustain the combined peak.

### 3.3 Budget baseline and the correction I made

An earlier sizing pass was inconsistent: it described two workers with 10 concurrent renders each and a throughput figure of roughly 480 PDFs/minute, while the cost estimate only included one small 4 GiB worker. Ten renders × 400 MB already consume about 4 GB before Chromium and OS overhead. That worker could not safely support the stated concurrency. I corrected the design rather than carrying that throughput claim forward.

The current budget baseline is:

- One 8 GiB general-purpose worker host.
- **Two active Chromium render slots total across that host**, not two slots per queue.
- Normal jobs use those slots. A large-document job takes one slot and is run exclusively with respect to other large jobs; it does not create a separately funded third worker.
- A queue separates work from the API, but admission control limits how much work is accepted.

At the 2.5-second midpoint:

- 2 slots ÷ 2.5 seconds = 0.8 documents/second.
- 0.8 × 60 = **48 documents/minute theoretical throughput**.
- 30,000 ÷ 48 = 625 minutes, or about **10.4 hours of ideal rendering time per month** if work is spread evenly.

This is an average-volume affordability check, not a peak-capacity claim. During the combined offered peak of 1,500–2,000 documents/minute, the backlog would grow by approximately 1,452–1,952 documents/minute while that peak persists. Even the single-only peak exceeds this baseline by a wide margin.

The service must therefore apply admission control. It returns `429` or `503` with `Retry-After` when queue age or capacity crosses configured limits. Single jobs receive reserved/priority capacity; bulk jobs are fairly scheduled per tenant. Queue age is a better operational signal than queue length alone.

### 3.4 CPU and worker sizing

The brief gives elapsed render time and temporary memory, but not CPU-seconds per render. I cannot derive exact vCPU demand from wall-clock duration alone.

Before increasing concurrency I would benchmark:

- CPU-seconds and p50/p95 render duration by document class.
- Peak RSS, Chromium child-process count and memory growth over repeated renders.
- Browser startup overhead, font/image loading and template complexity.
- ZIP assembly CPU and memory.
- Retry rate, OOM rate and browser restart frequency.

The two-slot limit is a starting guardrail, not a measured capacity result. The worker should recycle browser processes after a bounded number of jobs or when RSS crosses a threshold. The large-document path must be benchmarked separately.

### 3.5 Queue depth and drain time

At 48 documents/minute, a backlog of 100 documents takes at least:

`100 ÷ 48 = 2.08 minutes`

That excludes retries, snapshot reads, ZIP assembly and download time. A queue absorbs bursts; it does not create rendering capacity.

I would configure:

- Separate SQS queues for single, bulk and large-document work.
- A shared hard cap of two active Chromium renders on the baseline host.
- Reserved capacity for single documents.
- Per-tenant bulk fairness and maximum batch size of 100.
- Maximum queue age and maximum accepted backlog based on the product's wait-time objective.
- Bounded retries with exponential backoff and jitter, then a dead-letter queue.
- Alerts on oldest-message age, queue age, worker saturation and DLQ growth.

### 3.6 Storage

At the 550 KB midpoint:

- 30,000 × 550 KB = **16.5 GB** of PDF bytes per month.
- Low estimate: 30,000 × 100 KB = 3 GB/month.
- High estimate: 30,000 × 1 MB = 30 GB/month.
- A 100-document batch is approximately 55 MB before ZIP overhead.

If individual PDFs and ZIP copies are both retained, the new stored data can approach twice the PDF volume. Individual PDFs are the durable source artifacts; a ZIP is a delivery convenience. Retention of the ZIP can be shorter only if policy permits. At the midpoint, individual PDFs alone accumulate to about 198 GB over 12 months without deletion or lifecycle transition.

### 3.7 Network bandwidth

At 550 KB per PDF:

- 30,000 individual downloads once = approximately 16.5 GB outbound/month.
- If customers also download a ZIP containing those documents, total outbound can approach another 16.5 GB, before retries.
- A 100-document ZIP is approximately 55 MB.

At the combined peak, the PDF artifact write rate is roughly 13.75–18.33 MB/s at the 550 KB midpoint (about 110–147 Mbps), if every document is rendered at that rate. Across the stated 100 KB–1 MB size range, it could be approximately 2.5–33.3 MB/s. This is another reason not to claim that the budget worker can serve the full offered peak.

The API should authorize and issue a short-lived signed URL; it should not proxy PDF or ZIP bytes. This keeps slow client connections out of the API's memory and connection pool.

## 4. Design Decisions

### Decision 1: Keep rendering outside Django

**Alternatives considered:** Render inside Django; render synchronously in the API; run Puppeteer in a separate service with asynchronous workers.

**Chosen approach:** Django calls a FastAPI control plane over authenticated HTTPS. Node.js/Puppeteer workers render HTML templates outside the monolith.

**Why:** Chromium is memory-intensive and should not compete with Django request handling on the existing 2-vCPU ERP host. Node.js also avoids adding a Python-to-Node bridge around Puppeteer.

**Tradeoff accepted:** There are more services and failure boundaries. Job state, retries and duplicate delivery need explicit handling.

### Decision 2: SQS for delivery; PostgreSQL for authoritative job state

**Alternatives considered:** Reuse Redis/Celery, deploy another Redis cluster, use SQS, or poll the database.

**Chosen approach:** SQS Standard queues carry small job references. PostgreSQL stores batches, child jobs, idempotency keys, snapshot references, state and artifact metadata. Reuse the existing RDS only with approval and a separate schema/user or equivalent isolation.

**Why:** SQS provides durable managed delivery without making the ERP Redis cache responsible for job delivery. PostgreSQL remains the source of truth for job state and progress. Redis may cache rebuildable progress reads briefly, but a Redis loss must not lose work.

**Tradeoff accepted:** SQS Standard is at-least-once, not exactly-once. Workers must use idempotency, conditional leases and deterministic artifact keys. Reusing RDS creates a dependency on shared capacity and connection limits.

### Decision 3: Snapshot all documents before asynchronous rendering

**Alternatives considered:** Fetch each invoice when its worker starts; store only IDs and revisions; materialize immutable render payloads at batch acceptance.

**Chosen approach:** Django creates a consistent batch snapshot, persists the complete render payloads durably and passes immutable snapshot references to the PDF service. Workers never fetch live ERP rows.

**Why:** This directly addresses the stale 87th invoice. The batch should represent one defined ERP view even if records change during rendering.

**Tradeoff accepted:** Snapshot materialization adds storage and acceptance work. If the ERP cannot provide a consistent read or revisioned API, the service cannot guarantee point-in-time consistency; this is an integration prerequisite.

### Decision 4: Isolate large documents and render bounded segments

**Alternatives considered:** Increase worker memory, render the whole table in one DOM, rely on CSS page breaks, or split the content into bounded PDF segments and merge.

**Chosen approach:** Route 500+ row/high-complexity documents to a low-concurrency lane. Render bounded chunks (initially 50–100 rows, to be tuned) and merge segments in source order.

**Why:** CSS page breaks change pagination, not necessarily DOM memory. Bounded segments reduce the amount of HTML held by one Chromium render.

**Tradeoff accepted:** Segment merging complicates page numbering, repeated headers, totals and visual consistency. Totals must come from the canonical snapshot, not rounded chunk subtotals. This requires visual regression tests.

### Decision 5: Store artifacts once and resume downloads from object storage

**Alternatives considered:** Stream ZIP through the API; regenerate ZIP after disconnect; store a stable ZIP in S3 and use HTTP Range requests.

**Chosen approach:** Build the ZIP once, upload it as an immutable private S3 object and return a short-lived signed URL. Support `Range`/`If-Range`; if the URL expires, issue a new URL for the same object version.

**Why:** The customer can resume without asking the service to render or package the documents again. The API is not tied to a slow connection.

**Tradeoff accepted:** Client-side resume logic and S3 Range behaviour must be tested through the real browser/proxy path. A changed ETag means the client must restart rather than combine bytes from different objects.

### Decision 6: Use hashes with a protected trust anchor

**Alternatives considered:** Store only a hash in the job table; sign the digest; use S3 versioning; enable Object Lock for every object.

**Chosen approach:** Calculate SHA-256 over the exact final PDF bytes and record the digest with the S3 object version, document revision, template version, timestamp and actor. If privileged database tampering is in scope, sign the digest with a KMS-protected key or write it to an independently controlled immutable audit destination. Use Object Lock only if compliance requires WORM retention/legal hold.

**Why:** This keeps the default integrity mechanism simple while distinguishing integrity, authenticity and retention.

**Tradeoff accepted:** A hash stored only in a mutable database does not protect against an attacker who can modify both the PDF and its hash. Stronger evidence requires protected signing/audit controls and adds operational cost.

## 5. AI Usage Log

I used ChatGPT to check the capacity calculations, compare implementation options and review failure cases. I treated its suggestions as input, not as final decisions. The table below records the main areas where I used it and what I decided to do.

| Area | What I asked | What the AI suggested | What I kept, changed or rejected |
|---|---|---|---|
| Capacity | Convert singles and full bulk batches into render demand | Multiply document arrival rate by render duration | Kept the method and checked both 2.5s and 3s. Rejected the idea that a small worker pool could meet combined peak. |
| Queue | Compare Redis/Celery with a managed queue | Use a managed queue and durable job state | Chose SQS + PostgreSQL; kept at-least-once delivery and added idempotency rather than claiming exactly-once. |
| Consistency | Prevent the 87th invoice from using newer ERP data | Snapshot payloads before background work | Tightened this to a consistent batch snapshot/revision contract; workers do not fetch live rows. |
| Large documents | Avoid Chromium OOM for 500+ rows | Add memory, paginate or split | Rejected memory increase as the only fix and rejected CSS page breaks as a guaranteed memory fix. Chose bounded segments and merge, subject to testing. |
| Downloads and integrity | Recover failed bulk downloads and detect modified PDFs | Stable object storage, signed URLs and SHA-256 | Added Range/If-Range, URL renewal and object version IDs. Noted that the digest itself needs protection if privileged tampering is in scope. |
| Cost review | Check worker sizing against the proposed cost | Reconcile host memory, concurrency and cost boundary | Corrected an earlier inconsistent estimate: 10 parallel renders × 400 MB already used about 4 GB before overhead, while the cost table only included one 4 GiB host. Replaced it with a two-slot 8 GiB planning baseline and removed the earlier throughput claim. |

**ChatGPT conversations:**

- https://chatgpt.com/share/69b6fc15-ba58-800f-a71b-8c90401eccdd
- https://chatgpt.com/share/69b6fc43-adf0-800f-b172-51e2f5b629a0

## 6. Weaknesses & Future Improvements

### Weakest part of the design

The biggest unresolved issue is the conflict between the stated peak arrival rate, the five-second expectation and the monthly budget. The combined peak requires roughly 62.5–100 concurrent renders and 25–40 GB of renderer memory alone. The proposed low-cost baseline has two active render slots. Queueing and admission control protect the service, but they do not make the peak disappear.

The second dependency is the ERP snapshot contract. If Django cannot materialize a consistent point-in-time view of all documents in a batch, the PDF service cannot guarantee that the 87th invoice represents the same data view as the first invoice.

The cost estimate is also provisional. It assumes spare capacity in the existing RDS and does not yet price an agreed compliance retention policy, taxes or an account-specific AWS bill.

### If the service needed 10× the load

I would not raise concurrency blindly on the same host. I would scale API and worker pools independently, use measured CPU/RSS and queue age for autoscaling, retain hard per-worker concurrency caps, isolate large documents, add tenant quotas/fairness and revisit database connection pooling. I would also revisit the five-second SLO and budget because 10× throughput is a different cost envelope.

## 7. One Thing the Problem Statement Didn't Mention

**Tenant isolation and authorization for financial documents.**

Invoices and purchase orders contain sensitive commercial data. A signed S3 URL is a bearer credential. Before issuing one, the API must verify that the authenticated caller belongs to the tenant that owns the document or batch. An unguessable object key is not authorization.

I would use service-to-service authentication between Django and the PDF API, tenant-scoped authorization on every create/status/download endpoint, private S3 buckets with public access blocked, least-privilege IAM roles, encryption in transit and at rest, and redaction of invoice payloads and signed URL query strings from logs. A cross-tenant download is a data breach even if PDF rendering itself works correctly.

## 8. Cost Estimation

### Cost boundary and assumptions

This is an **incremental planning estimate**, not a quote and not the total ERP platform cost.

- Region: Mumbai (`ap-south-1`), 730 hours/month.
- Planning FX: ₹86/USD.
- One small API host and one 8 GiB worker host, both always on.
- The worker host runs at most two active Chromium renders total. Large-document work uses the same host and consumes a slot; it is not a separately priced third worker.
- Existing RDS PostgreSQL is reused only if the ERP owner approves spare capacity and isolation. Its incremental charge is shown as ₹0 under that condition, not because the database is free.
- S3 planning assumes 16.5 GB of new PDF data/month at the 550 KB midpoint, plus temporary ZIP copies and a retention policy that is not yet defined.
- Egress allowance assumes approximately 33 GB/month for one individual download plus one ZIP download per document-equivalent, before retries.
- Prices below are planning allowances. They must be replaced with an account-specific AWS Pricing Calculator export.

### Monthly planning estimate

| Item | Monthly allowance | Calculation / caveat |
|---|---:|---|
| API EC2 (2 GiB class) | ₹1,600 | One always-on control-plane host; approximate Mumbai allowance |
| Worker EC2 (8 GiB class) | ₹6,200 | One general-purpose host; two active render slots total |
| EBS | ₹500 | Small boot/data volumes; no long-term artifacts on local disk |
| S3 storage + requests | ₹400 | Initial active footprint and requests; not indefinite compliance archive |
| SQS | ₹100 | Approx. 90,000 base send/receive/delete actions/month before retries; verify account eligibility |
| Internet egress | ₹1,500 | Allowance for about 33 GB plus retry overhead |
| Logs/metrics/alarms | ₹500 | Bounded log retention and sampling |
| Existing RDS/Redis incremental cost | ₹0 assumed | Only if existing capacity is approved; otherwise add actual allocated cost |
| **Planning total** | **₹10,800/month** | **₹1,700 nominal headroom** |

### Volume calculations

- Individual PDF data: `30,000 × 550 KB = 16.5 GB/month`.
- Range: `3 GB/month` at 100 KB each to `30 GB/month` at 1 MB each.
- If individual PDFs and ZIP copies are both retained, allow up to roughly another 16.5 GB/month before compression.
- Twelve months of individual PDFs at the midpoint: `16.5 × 12 = 198 GB`, before versions and replicas.
- One 100-document batch ZIP: approximately 55 MB before ZIP overhead.

### SQS request estimate

A rough one-send, one-receive and one-delete flow per PDF gives:

`30,000 × 3 = 90,000 SQS API actions/month`

This excludes retries, visibility extensions and status polling. Batch API calls may reduce the count. Any advertised free tier depends on account eligibility and aggregate account usage; I have not treated it as guaranteed.

### What this estimate does not prove

The ₹10,800 figure is not a guaranteed bill. It is plausible only under the shared-RDS assumption, 30,000/month average volume, controlled egress and bounded worker concurrency. It does not include indefinite compliance retention, mandatory WORM storage, cross-region replication, taxes, support plans or a dedicated database.

Most importantly, this baseline is **not sized for 1,500–2,000 documents/minute sustained throughput**. The peak math requires 25–40 GB of renderer memory alone. If the business requires the full peak and a PDF-ready five-second guarantee, the budget or SLO must change. I would not claim both are met by this baseline.

### Pricing references to verify before deployment

- AWS Pricing Calculator: https://calculator.aws/
- EC2 instance types: https://aws.amazon.com/ec2/instance-types/
- SQS pricing: https://aws.amazon.com/sqs/pricing/
- S3 pricing: https://aws.amazon.com/s3/pricing/

Use `ap-south-1` and the actual selected instance types in the calculator. Include taxes, data transfer, archive retention, shared database allocation and account-specific discounts before treating the estimate as approved.
