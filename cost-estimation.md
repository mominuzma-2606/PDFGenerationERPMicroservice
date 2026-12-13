# Cost Estimation — Monthly Planning Model

**Region:** Mumbai (`ap-south-1`)  
**Planning period:** 730 hours/month  
**FX assumption:** ₹86/USD (planning conversion only)  
**Budget:** Under ₹12,500/month  
**Scope:** Incremental PDF service, assuming approved reuse of existing ERP RDS capacity.

| Item | Monthly allowance | Assumption |
|---|---:|---|
| API EC2, 2 GiB class | ₹1,600 | One always-on small control-plane host |
| Worker EC2, 8 GiB class | ₹6,200 | One general-purpose host; two active Chromium renders total |
| EBS | ₹500 | Small boot/data volumes; artifacts not retained on local disk |
| S3 storage + requests | ₹400 | Initial active data and request allowance; not indefinite archive |
| SQS | ₹100 | Approx. 90,000 base send/receive/delete actions/month before retries; verify account eligibility |
| Internet egress | ₹1,500 | Planning allowance for ~33 GB plus retry overhead |
| Logs/metrics/alarms | ₹500 | Bounded log retention |
| Existing RDS/Redis incremental cost | ₹0 assumed | Only if spare capacity is approved; not economically free |
| **Total** | **₹10,800** | **₹1,700 nominal headroom** |

## Workload and data-volume math

- At 550 KB per PDF: `30,000 × 550 KB = 16.5 GB/month`.
- Range: 3 GB/month at 100 KB each to 30 GB/month at 1 MB each.
- One 100-document midpoint ZIP is approximately 55 MB before ZIP overhead.
- If both individual PDFs and ZIP copies are retained, allow up to roughly another 16.5 GB/month before compression.
- Twelve months of individual PDFs at the midpoint: `16.5 × 12 = 198 GB`, before versions and replicas.
- One individual download plus one ZIP download per document-equivalent can produce approximately 33 GB/month egress before retries.

## SQS request estimate

A rough one-send, one-receive and one-delete flow for 30,000 PDFs gives:

`30,000 × 3 = 90,000 SQS API actions/month`

This excludes retries, visibility extensions and status polling. Batch API operations can reduce the count. Any advertised free tier depends on account eligibility and aggregate account usage; it is not treated as guaranteed here.

## Important exclusions and conditions

1. This is a planning envelope, not an AWS quote. Replace allowances with an account-specific AWS Pricing Calculator export for Mumbai.
2. Existing RDS/Redis are assumed to have spare capacity and are reused only with approval. If a dedicated RDS is needed, add it; the budget may no longer fit.
3. The estimate does not cover indefinite compliance retention, mandatory Object Lock, cross-region replication, unusually high retry traffic, taxes or support plans.
4. Retention and legal-hold duration are not in the brief. Archive growth and retrieval costs cannot be priced accurately until those rules are known.
5. The worker baseline is one 8 GiB host with two active Chromium renders total. Large-document jobs use the same capacity; there is no separately funded large-document host.
6. The baseline is not peak-sized. It is a low-cost starting point for 30,000 monthly documents spread over time. The stated combined peak requires 25–40 GB of renderer memory alone.
7. Exact EC2, EBS, S3, SQS, egress and tax amounts must be checked in the calculator using `ap-south-1` and the actual selected instance types.

## Cost and performance conclusion

The ₹10,800 figure is plausible only under the shared-RDS assumption, 30,000/month average volume, controlled egress and bounded worker concurrency. It is **not** a guaranteed bill and does **not** prove sustained 1,500–2,000 documents/minute throughput. If the real prices, egress, archive retention, tax or shared database allocation push the total above ₹12,500, the design does not meet the budget and must be resized or funded differently.

If the business requires the full stated peak and a PDF-ready five-second guarantee, the budget or SLO must change. Queueing and admission control protect the system; they do not create capacity.

## Pricing references

- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS EC2 instance types](https://aws.amazon.com/ec2/instance-types/)
- [AWS SQS pricing](https://aws.amazon.com/sqs/pricing/)
- [AWS S3 pricing](https://aws.amazon.com/s3/pricing/)
