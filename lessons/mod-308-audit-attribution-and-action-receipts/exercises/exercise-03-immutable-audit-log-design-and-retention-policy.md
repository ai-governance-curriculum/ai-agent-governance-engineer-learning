# exercise-03: Immutable audit-log design and retention policy

> Companion to [chapter 3 — Immutable audit logs: append-only, hash-chained, retention-bound, access-controlled](../03-immutable-audit-logs.md).

**Estimated effort:** 3 hours

## Objective

Produce the organisation's retention matrix, select the storage substrate for each retention band, encode a chain-verification routine over a run of hash-linked records, and exercise the routine against four adversarial tampering scenarios. The deliverable is the configuration a platform engineer would deploy for the audit plane and the runbook an auditor would use to prove a record's integrity.

## Scenario

The `customer-ops` fleet from the running example has agents spanning tiers T1 through T4. Legal has confirmed the organisation operates under:

- The EU AI Act Article 19 logging floor for high-risk systems (treat as a six-month floor on automatically generated logs within the provider's control for this exercise; your crosswalk may use a different current number from the regulatory crosswalk).
- GDPR, which may trigger Article 17 erasure requests against identified subjects.
- Financial-services record-keeping — the organisation is subject to a 5-year record retention for financial transaction records in the US and 7-year retention for EU customers.
- Healthcare adjacency: a single tier-1 agent (hypothetical `clinical-note-assist-01`) touches PHI and inherits HIPAA's 6-year retention.

The tier defaults from [mod-307 chapter 5](../../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md) are:

- T1 — 7 years.
- T2 — 2 years.
- T3 — 1 year.
- T4 — 90 days.

Choose one cloud provider for the exercise (AWS, GCP, or Azure). If unsure, pick AWS and use S3 Object Lock Compliance mode.

## Prerequisites

- [Chapter 3](../03-immutable-audit-logs.md) — append-only, hash-chain, retention, access controls.
- [Chapter 1](../01-opentelemetry-genai-semantic-conventions.md) and [chapter 2](../02-action-receipt-schema.md) — the record shapes the chain is built over.
- [mod-307 chapter 5](../../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md) — the tier default retention.
- [mod-311](../../mod-311-regulatory-mapping-for-agents) — the regulatory crosswalk, if available. Where mod-311 is not yet produced, stub the referenced floors as per the scenario above and record the stubs.
- RFC 8785 JSON Canonicalization Scheme — the canonical form the hashes are computed over.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-03-audit-store/`.

1. **`policy/retention-matrix.yaml`** — the per-(record-class, jurisdiction, tier) retention floor. Each entry carries: `record_class` (receipts, policy decisions, approval receipts, consent receipts, tier-change events, anomaly findings, access-log records, content-store entries), `tier`, `jurisdiction`, `floor_days`, `floor_source` (regulatory citation, tier-default reference). The applied window per record is `max(regulatory_floor, tier_default, incident_hold_remaining)`.
2. **`infra/storage-layout.md`** — the layout from [chapter 3](../03-immutable-audit-logs.md) instantiated against your chosen cloud: warm, cold, hot, content, keys. Each bucket / container / topic carries: the storage class, the retention configuration (Object Lock Compliance, Bucket Lock, Immutable Blob — whichever applies), the IAM policy, the encryption configuration, the backup / DR plan.
3. **`chain/append.py`** (or equivalent) — a utility that:
   - Accepts a new record (JSON).
   - Looks up the current partition's last chain head.
   - Computes `record_hash` over RFC 8785 JCS canonical form.
   - Sets `prev_hash` from the last chain head.
   - Computes `chain_hash = SHA-256(record_hash || prev_hash)`.
   - Appends the record to the partition.
   - Periodically (once per N records, or once per minute, whichever your implementation prefers) emits a witness record — a signed chain-head snapshot — to the witness store.
4. **`chain/verify.py`** — the chain-verification routine. Given a partition slice and a witness, verify:
   - Every `record_hash` equals the SHA-256 of the record's canonical form.
   - Every `prev_hash` matches the preceding record's `chain_hash`.
   - Every `chain_hash` equals `SHA-256(record_hash || prev_hash)`.
   - The witness's `chain_head` matches the slice's last `chain_hash` (or post-dates the slice if the slice does not reach the witness).
   - The witness's signature verifies against the pinned witness-signing public key.
5. **`tamper-scenarios/`** — four scenarios + a short explanation each, plus a `tamper-report.md`:
   - Scenario 1: edit a single receipt's `action.effect.account_debit_eur` in place.
   - Scenario 2: delete a record from the middle of the partition.
   - Scenario 3: reorder two records.
   - Scenario 4: history rewrite — simulate an attacker who re-signs the entire partition from genesis with their own key (legitimately signed by the attacker). Confirm the witness detects it.
6. **`policy/access-matrix.yaml`** — the role-based access matrix from [chapter 6](../06-query-interfaces.md). Each role maps to which indexes / tables it can read, under what scope (own fleet, scoped-to-incident, full), and what writes it can make. Include the auditor-of-audit role explicitly.
7. **`policy/legal-hold-runbook.md`** — a short (300-word) runbook describing how an open incident places a legal hold on relevant records, how the hold is lifted, who authorises each, and how the hold is itself audited.
8. **`README.md`** — a 400-word maximum rationale explaining:
   - Which of the four tampering scenarios is hardest to catch *without* an externally-anchored witness.
   - How the retention matrix resolves the GDPR Article 17 erasure request versus a regulatory retention floor conflict for one specific record class.
   - One role in the access matrix whose scope you tightened during this exercise and why.

## Steps

1. **Produce the retention matrix.** Walk every record class × jurisdiction × tier combination. Where the floor is a stub, record the stub and the citation it references.
2. **Pick the substrate.** For AWS: S3 Object Lock in Compliance mode is the warm/cold floor; Elasticsearch/OpenSearch is the hot index; Kafka or Kinesis is the stream; KMS for keys. Record the specific resource shapes and their retention configuration.
3. **Implement `append.py` and `verify.py`.** Keep the canonicalisation deterministic (RFC 8785 JCS). Hash algorithm is SHA-256 with the `sha256:` prefix.
4. **Generate a seed chain.** Append 20 sample records — a mix of receipts, policy decisions, and tier-change events — into one partition. Emit a witness record covering records 1..10 and another covering 11..20.
5. **Run `verify.py` over the clean partition.** Expect pass. Fix any defects in `append.py` if it fails.
6. **Apply each tamper.** For each scenario, make the specific change, run `verify.py`, and record the detection.
7. **For scenario 4 (history rewrite),** re-sign the entire chain with an attacker key. The internal chain verifies (the attacker rewrote everything consistently). The witness does not — the recorded witness `chain_head` does not match the rewritten chain. Document this.
8. **Author the access matrix.** For each role, name the index-read permissions and the scope boundary. Write a Rego rule (optional) that enforces the matrix at the query layer.
9. **Write the legal-hold runbook.** Keep it to 300 words. Include how the hold is set (Object Lock legal-hold flag, equivalent elsewhere), who authorises, how it is lifted, how the hold event is itself recorded.

## Acceptance criteria

- `retention-matrix.yaml` covers every record class × jurisdiction × tier combination with a documented floor and its source.
- `storage-layout.md` names the specific cloud resources, their retention configuration, and their IAM policy.
- `append.py` produces chain-linked records with correct `record_hash`, `prev_hash`, `chain_hash`, and emits witnesses.
- `verify.py` passes the clean partition.
- Each of the four tamper scenarios is detected by the composite check (chain verify + witness verify); scenario 4 is detected *only* by the witness and this is explicitly documented.
- `access-matrix.yaml` names the auditor-of-audit role separately from operator roles and separates read from write.
- `legal-hold-runbook.md` is at most 300 words and covers set, lift, and audit of a hold.
- The README answers the three questions.

## Stretch goals

- Extend the chain to publish its witness to a *second* sink in a different trust zone (different cloud account, different region, different signing key). Demonstrate that the composite witness survives the loss of one sink.
- Produce a `retention-eviction.py` utility that enumerates records past their retention floor and performs the eviction (creating `aicg.retention.eviction` tombstones). Confirm the eviction is itself appended to the chain.
- Encode `access-matrix.yaml` as Rego rules against the query API from [chapter 6](../06-query-interfaces.md); test the rules against three sample read requests (an auditor aggregate, an engineer trace walk, a break-glass SOC read).

## How this fits the capstone

The retention matrix and storage layout are reusable across the capstone — the same substrate holds every agent's receipts. The chain-verify routine is the primitive the reproduction-bundle manifest in [exercise-04](exercise-04-reproduction-bundle-drill.md) references. The access matrix composes with [mod-306 chapter 7](../../mod-306-human-in-the-loop-and-delegation/07-override-hierarchy-and-post-hoc-review.md) and feeds the capstone's role-matrix section in project-303.
