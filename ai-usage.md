# AI Usage and Evidence

AI assistance is explicitly permitted by the assignment. I used ChatGPT to check the capacity calculations, compare implementation options and review failure cases. I treated its suggestions as input and made the final design decisions myself.

| Area | What I asked | What the AI suggested | What I kept, changed or rejected |
|---|---|---|---|
| Capacity | Convert singles and full bulk batches into render demand | Multiply document arrival rate by render duration | Kept the method and checked 2.5s and 3s. Rejected the idea that a small worker pool could meet the combined peak. |
| Queue | Compare Redis/Celery with a managed queue | Use a managed queue and durable job state | Chose SQS + PostgreSQL; retained at-least-once semantics and idempotency rather than claiming exactly-once. |
| Consistency | Prevent the 87th invoice from using newer ERP data | Snapshot payloads before background work | Tightened this to a consistent batch snapshot/revision contract; workers do not fetch live rows. |
| Large documents | Avoid Chromium OOM for 500+ rows | Add memory, paginate or split | Rejected memory increase as the only fix and CSS page breaks as a guaranteed memory fix. Chose bounded segments and merge, subject to testing. |
| Downloads and integrity | Recover failed bulk downloads and detect modified PDFs | Stable object storage, signed URLs and SHA-256 | Added Range/If-Range, URL renewal and object version IDs. Noted that the digest itself needs protection if privileged tampering is in scope. |
| Cost review | Check worker sizing against the proposed cost | Reconcile host memory, concurrency and cost boundary | Corrected an earlier inconsistent estimate: 10 parallel renders × 400 MB already used about 4 GB before overhead, while the cost table only included one 4 GiB host. Replaced it with a two-slot 8 GiB planning baseline and removed the earlier throughput claim. |

## Public conversation links

ChatGPT conversations used during the design review:

- https://chatgpt.com/share/6b1effe3-ffbc-83e8-82d8-2c64ec8d5c71

Before submitting, open both links in a logged-out/incognito browser and confirm that the reviewer can access the conversations.
