# Immutable audit logs — append-only, hash-chained, retention-bound, access-controlled

> **This chapter answers:** once a signed receipt or decision span exists, what does the storage layer have to look like so that an insider cannot silently edit history, so that an auditor can prove a specific record is as it was when emitted, so that the retention window matches the regulatory floor — and so that access to the audit plane itself is itself audited?

## Why the storage layer is where audit integrity lives or dies

The receipt from [chapter 2](02-action-receipt-schema.md) is signed by the PEP. That signature is necessary but not sufficient. Three failure modes the signature alone does not cover:

1. **Deletion.** A signed record can be removed. The signature does not prove continued presence.
2. **Reordering.** A signed record carries `emitted_at`, but there is nothing in the signature that forbids an administrator from re-ordering records in the log.
3. **Insertion.** A signed record is one record. A corrupted admin with a stolen signing key can insert a *new* record "after the fact" and date-stamp it in the past.

The audit plane's job is to make all three impossible — or, more precisely, to make them *detectable with cryptographic certainty*. The mechanism is **append-only storage + hash-chain integrity + sealed access controls + retention-window enforcement**. Each is a property; this chapter walks each.

The EU AI Act Article 72 — post-market monitoring — anchors the retention requirement. The Act obliges providers of high-risk AI systems to maintain logs for a defined period (Article 72 cross-references Article 19 on automatically generated logs). <!-- needs-research: confirm the exact retention window named in the current consolidated text of Article 72 and Article 19 as of 2026-12. The authoritative source is [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj). As of initial publication the Article 19 logging retention floor is six months for the automatically generated logs within the provider's control; downstream contractual floors (deployer-side, operator-side, incident-response-driven) typically exceed this. The organisation's regulatory crosswalk (mod-311) owns the current numbers. --> Chapter 5 of [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md) names the tier-based retention default; this chapter is where the storage layer enforces it.

## Append-only semantics — writes, not updates

The audit log is *append-only*: a record is written once and never modified in place. Specifically:

- **No `UPDATE`.** A conventional relational store supports `UPDATE` by design; that is incompatible with audit. The audit store exposes `APPEND` and `READ` only.
- **No `DELETE` for the retention window.** Deletion is permitted only after the retention window elapses and only through a documented retention-enforcement pipeline. Interactive deletion is off; the store does not expose `DELETE` to operators or applications.
- **Corrections append, they do not overwrite.** When a record is wrong (misclassified, missing a field, discovered to reference a stale resource), the correction is a new record of type `aicg.correction` that references the original `receipt_id`. The original stays in place. Chapter 6's query layer masks a corrected record only when the reader explicitly asks for the current-view.

Common substrates that provide append-only semantics with the necessary guarantees:

| Substrate | How it enforces append-only | Relevant notes |
|---|---|---|
| [**AWS S3 Object Lock (WORM)**](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) in **Compliance mode** | object-level Write-Once-Read-Many; no deletion/overwrite until retention elapses, even by the root account | sized for bulk object storage; use for sealed snapshots and content store |
| [**Google Cloud Storage retention locks (Bucket Lock)**](https://cloud.google.com/storage/docs/bucket-lock) | bucket-level retention policy that cannot be reduced or removed while locked | equivalent to S3 Object Lock Compliance |
| [**Azure Immutable Storage for Blobs (time-based or legal-hold)**](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview) | WORM policy with time-based or legal-hold variants | same discipline; different legal-hold ergonomics |
| **Kafka with log-compaction disabled + retention set to the floor** | partition log is append-only by construction; no in-place updates | strong write throughput; weaker random-access query shape — pair with an indexed sink |
| **PostgreSQL append-only table + revoked UPDATE/DELETE privileges + trigger-enforced immutability** | approximates WORM; the integrity is as strong as the DBA permission boundary | acceptable for lower tiers; not sufficient for tier-1 without an external WORM mirror |

The choice is driven by tier. Tier-1 agents' receipts land in compliance-mode WORM storage with retention-locked buckets. Tier-4 agents' receipts may land in the PostgreSQL-with-triggers configuration with a lower retention window. The tier profile pins the choice; the governance engineer does not negotiate per agent.

## Hash-chain integrity — making history tamper-evident

Append-only storage forbids updates. **Hash-chain integrity** makes a *consistent view* of history provable — so that after an insider has worked around the append-only guarantee (stolen signing key, corrupted root account, physical access), the tampering is still detectable by any reader with a prior checkpoint.

### The chain

Every record in the audit log is linked to its predecessor by a hash. One record:

```yaml
sequence: 10482957
record_type: aicg.action.receipt
record_id: rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E
emitted_at: 2026-12-01T10:42:18.112Z
record_hash: sha256:f4e8c0a2e7f8b1e3f2a9b4d2e7e5a1f4c9d2b7e4a0f1c3d5e7a9b1c3d5e7f9b1
prev_hash:   sha256:a7f1b3e5d7c9b1a3f5d7e9c1b3a5f7d9e1c3b5a7f9d1e3c5b7a9f1d3e5c7b9a1
chain_hash:  sha256:9e2c4a6b8d0e2f4a6b8c0d2e4f6a8b0c2d4e6f8a0b2c4d6e8f0a2b4c6d8e0f2a
```

- **`record_hash`** = SHA-256 of the canonical JSON of the record *excluding* `chain_hash`.
- **`prev_hash`** = `chain_hash` of the previous record in the partition.
- **`chain_hash`** = SHA-256(record_hash || prev_hash).

Tampering with any record changes its `record_hash`; changing `record_hash` changes `chain_hash`; changing `chain_hash` breaks every subsequent `prev_hash`. The tamper propagates: to hide an edit, the tamperer must rewrite every subsequent record, which still leaves the *most recent* chain_hash inconsistent with the externally-anchored checkpoint.

### External anchoring — the "witness"

A hash chain alone is strong but closed — an attacker with full write access could rewrite the entire chain from genesis. The audit plane breaks the closure by **publishing the current chain-head hash externally** on a schedule:

- To a **transparency log** (e.g., sigstore's Rekor, or a per-organisation Merkle-tree witness service).
- To an **external attestation surface** (hourly or daily post of the chain head signed by the audit plane's key to a separate key-governed object store, ideally in a different cloud account / tenant).
- Optionally to a **public anchor** (a transaction on a public chain, a timestamped signed record filed with a notary service) for the highest-consequence audit streams. <!-- needs-research: confirm current OpenTelemetry Transparency or sigstore-based recipes for anchoring arbitrary audit streams as of 2026-12; the ecosystem has several maturing options. -->

The witness schedule is the *temporal* commitment: records older than the last witnessed chain head cannot be edited without the edit being detectable. Chapter 4's reproduction bundle depends on this — the bundle includes the chain segment plus the witness record proving the segment is as it was when published.

### Per-partition chains

A single global chain creates throughput contention and single-partition brittleness. Partition by `(fleet, date)` or `(tier, date)` and witness each partition's head independently. The partition key is bookkeeping, not security — tampering with any partition is still detectable by its own chain.

### Canonical form matters

The `record_hash` is computed over a canonical serialisation of the record. Deviations in canonicalisation produce different hashes for semantically identical records — breaking the chain by accident. [RFC 8785 JSON Canonicalization Scheme (JCS)](https://www.rfc-editor.org/rfc/rfc8785) is the baseline; the telemetry profile document names the exact canonicalisation per record type and the exact SHA-256 input format.

## Retention windows — regulatory floors and tier defaults

Retention is a policy. The policy has three inputs:

1. **The regulatory floor.** The EU AI Act Article 19 logging floor (six-month minimum for high-risk systems' automatically generated logs within the provider's control; subject to confirmation of the current consolidated text). <!-- needs-research: as above, confirm the exact numbers. --> Overlapping regimes may extend this: GDPR records-of-processing minimums, financial-services record-keeping (MiFID II, Dodd-Frank §1075), healthcare (HIPAA 6-year minimum for the US), export-controlled records (ITAR/EAR frequently 5 years).
2. **The tier default.** [mod-307 chapter 5](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md) names tier-level windows; tier-1 is typically 7+ years, tier-4 is often 90 days. The default is a baseline.
3. **The incident override.** An open incident ([mod-309](../mod-309-agent-incident-response)) places a **legal hold** on records in scope — retention is paused for records relevant to the investigation, preventing eviction even when the default window elapses.

The rule the audit plane enforces: `retention_window = max(regulatory_floor, tier_default, incident_hold_remaining)`.

### Enforcing retention at the store

Retention must be enforced at the storage substrate, not by an application-layer cron job. An application that forgets to delete produces an *over-retention* problem (legally awkward); a store that cannot delete during the window produces an *under-retention* protection. The latter is strictly stronger.

- S3 Object Lock Compliance mode: retention is a property of the object, not the access policy. Deletion is refused until the retention timestamp elapses. Compliance mode cannot be bypassed by the root account, by contrast with Governance mode.
- GCS Bucket Lock: bucket-level retention policy, cannot be reduced while locked.
- Azure Immutable Blob with time-based retention: same discipline.

### Deletion after the window

When the retention window elapses *and* no legal hold applies *and* no user-initiated subject request (GDPR Article 17) overrides, the record is eligible for deletion. The deletion itself is auditable — the audit plane emits an `aicg.retention.eviction` record referencing the evicted record IDs and the chain segment. A tombstone persists; the record body does not.

This matters because GDPR Article 17 (right to erasure) can conflict with the Article 19 retention floor. The resolution is documented per-jurisdiction in the organisation's [mod-311](../mod-311-regulatory-mapping-for-agents) crosswalk; the audit plane enforces the result, not the policy debate.

## Access controls in the audit plane — the audit-of-audit problem

A log that an administrator can silently read undermines the control it is supposed to provide. Access to the audit plane is:

1. **Least-privilege by role.** An auditor reads aggregated or filtered projections ([chapter 6](06-query-interfaces.md)); an incident responder reads a scoped slice; a regulator reads an externally-mediated extract. No role has "read everything always."
2. **Self-auditing.** Every read against the audit plane *emits a record into the audit plane*. `aicg.audit.access` records carry the reader's identity, the query, the result-row count, and the reason code. Reading the audit log is an event.
3. **Break-glass logged twice.** Emergency-access reads (incident responder accessing records across their normal scope) emit a break-glass audit record *and* a separate out-of-band alert to the audit-of-audit officer ([mod-306 ch 7](../mod-306-human-in-the-loop-and-delegation/07-override-hierarchy-and-post-hoc-review.md)). A break-glass read that is not reviewed post-hoc is a control gap.
4. **No one role can both write and read.** The PEP writes; the audit plane holds; auditors read through the query layer. The write principal and the read principal are distinct — a compromised PEP cannot read history; a compromised reader cannot forge writes.
5. **The signing-key boundary.** The audit plane's own signing key — used to sign chain-head witness records — is held in HSM / KMS with dual-control on rotation ([mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md)). Operators have no direct access.

### The audit-of-audit role

Someone must read the `aicg.audit.access` records. The role is explicit: typically a compliance officer, an internal audit function, or an independent governance board member — *never* the same team that operates the audit plane. [mod-306 chapter 7](../mod-306-human-in-the-loop-and-delegation/07-override-hierarchy-and-post-hoc-review.md) covers the override hierarchy this role sits inside.

The audit-of-audit cadence: automated anomaly detection on the access pattern (large unscheduled reads, scope expansions by a single reader, access to records outside a reader's named scope) alerts the audit-of-audit officer in-band; a periodic — monthly at minimum — manual review of the access log checks what the anomaly detector missed.

## Storage tier separation

A single storage tier typically cannot serve all three audit workloads:

1. **Hot — query path.** Receipts and spans indexed for interactive query (the engineer's trace walk, the SRE's anomaly scan). Indexed store (Elasticsearch, ClickHouse, BigQuery, Snowflake).
2. **Warm — raw record store.** Chain-anchored, append-only, not indexed. The source of truth from which the hot indices are rebuilt.
3. **Cold — long-term retention.** Compliance-mode WORM object storage; content store for the hash-referenced payloads; witness snapshots.

The hot tier is derived from the warm tier. If the hot tier is lost, it rebuilds from warm. The warm tier is the record; the hot tier is a view. Loss of a hot index is an outage; loss of a warm record is a compliance incident.

The `ai-infra-sre` peer owns the reliability of the storage substrate. [Chapter 7](07-peer-coordination-and-tier-incident-tie-in.md) covers the handoff.

## A worked storage layout

```
audit-plane/
├── warm/                                    # append-only, hash-chained
│   ├── partitions/
│   │   ├── fleet=customer-ops/date=2026-12-01/
│   │   │   ├── chunk-0001.jsonl.gz
│   │   │   └── chunk-0001.chain-head.json   # chain head snapshot
│   │   └── fleet=security-ops/date=2026-12-01/
│   └── witness/
│       └── 2026-12-01T12:00:00Z.witness.json   # hourly chain-head attestation
├── cold/                                    # WORM, compliance mode, retention-locked
│   ├── snapshots/                           # warm-to-cold tier transition (post-close-of-day)
│   │   └── fleet=customer-ops/date=2026-12-01/
│   └── content/                             # content-store, hash-addressed
│       └── sha256/d4/e8/c0a2e7f8b1e3f2a9b4d2e7e5a1f4c9d2b7e4a0f1c3d5e7a9b1c3d5e7f9b1
├── hot/                                     # indexed, query-only mirror; rebuilable
│   └── indices/
│       ├── receipts/
│       ├── policy_decisions/
│       └── sessions/
└── keys/                                    # HSM/KMS references
    ├── pep-signing-2026-11.kms-ref
    └── audit-chain-signing-2026-11.kms-ref
```

Every one of these components is a shared concern with the platform engineer and SRE peers. The governance engineer writes the layout spec, the retention policy per path, and the access matrix; the peers run the infrastructure.

## A sample chain verification routine

An auditor given a chain segment and the witness for the day:

```python
def verify_chain_segment(segment, witness):
    expected_prev = segment[0]["prev_hash"]
    prev_chain = None
    for i, record in enumerate(segment):
        body = {k: v for k, v in record.items() if k != "chain_hash"}
        record_hash = sha256(jcs_canonicalize(body))
        assert record["record_hash"] == record_hash, f"record_hash mismatch at {i}"
        if prev_chain is not None:
            assert record["prev_hash"] == prev_chain, f"prev_hash mismatch at {i}"
        chain_hash = sha256(record_hash + record["prev_hash"])
        assert record["chain_hash"] == chain_hash, f"chain_hash mismatch at {i}"
        prev_chain = chain_hash
    # The last chain_hash must be at or before the witnessed head
    assert witness["chain_head"] == prev_chain or \
           witness["signed_at"] >= segment[-1]["emitted_at"], \
           "segment extends past the witness; fetch a newer witness"
    assert verify_jws(witness["signature"], audit_chain_public_key())
```

Any single-record edit makes the local hash fail; any insertion breaks the subsequent `prev_hash`; any reordering breaks the hash chain; any history-rewrite from genesis is caught by the externally-anchored witness. Exercise-03 exercises this routine against four adversarial scenarios.

## Anti-patterns

- **"The receipts go in an S3 bucket; retention is 90 days by lifecycle policy."** A lifecycle policy that can be edited by the bucket owner is not a retention floor; it is a retention default. Use Object Lock Compliance mode with a retention policy that cannot be reduced. The `ai-infra-sre` peer confirms the mode.
- **"We'll turn on object lock later when we need it."** Compliance-mode retention is set at object write. Objects written without it can never be retroactively protected; only new objects inherit the configuration. Flip the switch before you start writing receipts.
- **"The DB has a WORM table, that's enough."** A relational WORM is only as strong as the admin boundary. A DBA with `DROP TABLE` defeats it. WORM at the storage substrate (S3 Object Lock, GCS Bucket Lock) is stronger. Pair the DB with an external mirror.
- **"We hash-chain inside a single partition; that's the integrity property."** A single-partition chain is strong against individual-record tampering but weak against *partition deletion* (a whole partition vanishes with no witness). Anchor the chain-head externally on a schedule.
- **"Only infrastructure engineers have audit-plane access; it's small-team, so no self-auditing."** The audit plane is where the records of "who read the audit plane" must land. Every read emits an access record. Small-team is not a reason to skip the mechanism; it is a reason for the mechanism to be lightweight.
- **"Legal hold is a spreadsheet of record IDs an engineer updates."** Legal hold must be a property of records at the storage layer (Object Lock legal-hold flag, equivalent elsewhere). Spreadsheet-held retention can be bypassed by a cron job that doesn't read the spreadsheet.
- **"We'll keep every receipt forever — storage is cheap."** Over-retention is a control failure in two directions: GDPR Article 17 compliance exposure, and incident-response blast radius (the data breach of a 20-year audit archive is larger than the data breach of a 5-year archive). Retain to the regulatory floor; evict after, with the eviction itself audited.

## What this chapter does NOT cover

- **How a receipt plus a chain segment plus the policy bundle reconstruct a specific decision** — [chapter 4](04-reproduction-bundles.md).
- **How RFC 9068 `act`/`may_act` claims are the cross-service substrate the receipt pulls identity from** — [chapter 5](05-jwt-act-may-act-claim-flow.md).
- **The query interfaces that read from the hot index** — [chapter 6](06-query-interfaces.md).
- **The peer handoff with `ai-infra-sre` for storage reliability and with `agent-platform-engineer` for the collector pipeline** — [chapter 7](07-peer-coordination-and-tier-incident-tie-in.md).

## Summary

- The audit plane is append-only at the storage substrate, hash-chained within each partition, externally anchored on a schedule, retention-bound to the regulatory floor, and access-controlled with every read itself emitting an access record.
- The EU AI Act Article 19 (automatically generated logs) and Article 72 (post-market monitoring) anchor the retention floor; GDPR, sectoral regimes, and incident-driven legal holds compose on top. The applied window is `max(regulatory_floor, tier_default, incident_hold_remaining)`.
- Append-only is enforced at the store (S3 Object Lock Compliance, GCS Bucket Lock, Azure Immutable Blob); the DB-with-triggers pattern is acceptable for lower tiers but must be mirrored to a WORM substrate.
- Hash chains link records by `prev_hash` and `chain_hash`; chain heads are witnessed externally so tampering across the full chain is still detectable. RFC 8785 JCS canonicalisation is the baseline for hash input.
- Access controls are least-privilege, self-auditing, break-glass-twice-logged, write-read-separated, and dual-control on key rotation. The audit-of-audit role is not held by the audit-plane operator team.
- Exercise-03 produces the retention matrix, enforces it in a store-level configuration, and walks the four adversarial tampering scenarios against the chain-verification routine.

Continue to [chapter 4](04-reproduction-bundles.md) for how the audit records compose into an incident-reviewer's reproduction bundle.
