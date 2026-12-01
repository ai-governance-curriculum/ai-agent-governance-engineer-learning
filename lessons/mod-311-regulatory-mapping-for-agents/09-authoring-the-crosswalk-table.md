# Authoring the crosswalk — composition, review, and refresh

> **This chapter answers:** when the per-instrument slices from chapters 2–8 are composed into a single auditor-readable artefact, what is the authoring discipline — row-by-row filling, cross-row deduplication via `shared_evidence_with`, gap-remediation back-feed, counsel handoff, and refresh cadence — that keeps the crosswalk live rather than letting it decay into a stale compliance document?

## The composition the whole module has been building

The chapters are a spiral. [Chapter 1](01-scope-and-the-legal-counsel-boundary.md) wrote the schema; [chapters 2–8](02-eu-ai-act-articles-10-14-15.md) wrote per-instrument slices against the same schema. This chapter writes the discipline that turns the slices into a single artefact an auditor, counsel, procurement, or a regulator can read without further explanation.

The deliverable at the end of this module is one signed `regulatory_crosswalk_record` per product line, holding rows across all applicable instruments, with evidence-stream references that reproduce evidence on query, and gap-remediation tickets tied to real owners and real dates. That artefact is the operational answer to the question the whole module began with: "where does your agent fleet satisfy *this specific obligation*?"

## The authoring process — a repeatable workflow

Authoring a fresh crosswalk or refreshing an existing one follows the same seven-step workflow:

1. **Scope the product line.** Name which agents, which deployments, which jurisdictions, which contract perimeters the crosswalk covers. One crosswalk record per product line prevents explosion; the scope statement is what procurement, counsel, and audit each read first.
2. **Enumerate the applicable instruments.** Counsel and compliance identify the instruments the product line is subject to. The engineer records; the engineer does not determine.
3. **Walk each per-instrument chapter.** For each instrument in scope (EU AI Act, GPAI CoP, NIST AI RMF, GDPR, Colorado, OMB memos, sector-specific overlays), walk the chapter's obligations and author one row per obligation / per surface combination.
4. **Deduplicate via `shared_evidence_with`.** Where multiple rows reference the same evidence stream, add `shared_evidence_with` references. A duplicated evidence stream across rows is a maintenance burden; one stream, many readers is the pattern.
5. **Fill coverage states honestly.** Each row is `covered | partial | gap | evidence-provided-pending-legal-review`. A silent assumption that a stream exists without verification is a failure of the authoring discipline.
6. **Produce the gap-remediation tickets.** Every non-covered row has a ticket with owner, due date, named artefact. Tickets integrate with the organisation's issue tracker ([mod-312](../mod-312-cross-functional-agent-governance-program)).
7. **Sign and route.** The engineer signs the technical mapping; the record goes to counsel for the legal-review slice; the DPO reviews GDPR-driven rows; procurement reviews M-25-22 / attestation-driven rows; the governance council reviews aggregates.

The workflow is the same whether the crosswalk is being authored for the first time or refreshed at a quarterly cadence.

## Per-row filling discipline

Each row has sixteen required fields when complete; a row missing any of them fails the schema validator. The authoring discipline checks each in order:

- `row_id` — stable identifier; typically `<instrument>-<article>-<specifier>`. Never re-used; a replaced row supersedes the predecessor with `supersedes_row_id`.
- `instrument` — the enumerated instrument tag (`eu-ai-act`, `gpai-code-of-practice`, `nist-ai-rmf-1.0`, `nist-ai-rmf-genai-profile`, `gdpr`, `co-ai-act`, `omb-m-25-21`, `omb-m-25-22`, `omb-m-24-10`, `eo-14110`, `eo-14179`, ...).
- `instrument_citation` — the specific article, section, or sub-category citation.
- `source_version_date` — the primary-source version this row was mapped against. If the primary source publishes a revision, the row's expiry is immediate.
- `obligation_summary` — plain-language summary ≤ 100 words. Never paraphrase in a way that softens the obligation; the regulator's wording is the floor.
- `control_plane_surface` — one of the seven ([mod-310 ch 1](../mod-310-vendor-landscape-and-build-vs-buy/01-scope-and-the-procurement-legal-boundary.md)): identity, authorization, tool-use, lifecycle, oversight, audit, incident. Compound obligations get one row per surface.
- `track_module_refs` — list of track chapter anchors (e.g., `mod-306:03-ciba-and-step-up-authentication`). Specific chapters, not "mod-306" alone.
- `artefact_pointers` — repo + ref + commit for each artefact. A ref without a commit is unversioned; the CI gate fails rows with unversioned refs on the main-branch commit.
- `evidence_streams` — live queries against OTLP-GenAI, the immutable audit log, the policy decision log, the lifecycle registry, the vendor-attestation registry, the governance-council agenda, the incident log. The query must execute today; a query that returns a schema error is a dead row.
- `coverage` — one of the four states.
- `coverage_rationale` — ≤ 200 words explaining the cell; required for `covered`, `partial`, `evidence-provided-pending-legal-review`; optional for `gap`.
- `gaps` — list of named gaps; required if `coverage == partial | gap`.
- `gap_remediation` — list of (owner, due date, artefact) tuples; required if `gaps` non-empty.
- `shared_evidence_with` — list of row-ids that share one or more evidence streams.
- `legal_handoff` — the counsel question and the counsel opinion ref; required for rows where a legal interpretation is load-bearing.
- `review_triggers` — list of named external events that would fire an out-of-cycle refresh.

The engineer's signature at the record level attests that every row in the record passes these filling checks.

## The two signatures

The crosswalk carries two signatures:

- **Engineer signature.** Signed with the engineer's ES256 key per [mod-308 ch 2](../mod-308-audit-attribution-and-action-receipts/02-action-receipt-schema.md); attests that the artefact pointers are correct, the evidence streams exist and execute, the coverage states reflect the engineer's good-faith assessment, and the row schema is complete.
- **Counsel signature.** Countersigned by the authorised legal reviewer for the compliance opinion the crosswalk is evidence for. Attests that the mapping is a reasonable basis for the counsel opinion issued separately.

The two signatures are distinct records because the two responsibilities are distinct. The engineer cannot sign the compliance opinion; counsel cannot sign the technical accuracy. Both signatures are stored with the record; either can be re-issued independently.

```yaml
signatures:
  engineer:
    name: <engineer-name>
    date: 2026-12-01
    alg: ES256
    kid: aicg-rcx-2026-11
    value: <sig>
    attests:
      - "Artefact pointers verified against repository commits on signature date."
      - "Evidence streams verified executable against the production observability stack."
      - "Coverage states reflect best-effort engineering assessment on signature date."
  counsel:
    name: <counsel-name>
    date: 2026-12-02
    alg: ES256
    kid: counsel-opinion-key-2026-11
    value: <sig>
    attests:
      - "Mapping reviewed and accepted as reasonable basis for compliance opinion <ref>."
      - "Legal interpretation inputs (Article 22 classifications, provider / deployer status, high-risk classifications) recorded in counsel opinion <ref>."
```

## The review cadence

The crosswalk is a living artefact; its cadence is the operational heartbeat of the regulatory-mapping function.

| Review | Owner | Cadence | Scope |
|---|---|---|---|
| **Engineering refresh** | Role | Quarterly (90 days) | Every row — verify `source_version_date`, re-run evidence streams, re-check artefact commits |
| **Counsel refresh** | Legal | Annually or on trigger | `legal_handoff` fields, `evidence-provided-pending-legal-review` states, new rows since last counsel review |
| **DPO refresh** | DPO | Annually or on trigger | GDPR-driven rows, DPIA addendum |
| **Procurement refresh** | Procurement | Annually or on vendor change | M-25-22-driven rows, attestation summaries |
| **Governance-council review** | Council | Quarterly | Aggregate coverage, gap-remediation progress, counsel handoffs outstanding |
| **Audit review** | Internal audit | Annually or on scope | Full record, including CI-gate status |

The default cadence is 90 days; triggers compress the cadence per [chapter 1](01-scope-and-the-legal-counsel-boundary.md). The CI gate on the crosswalk repository fails the build if any row is past its `next_refresh_due`, carries a stale `source_version_date` (older than the current primary-source revision), or holds an `evidence-provided-pending-legal-review` state older than 180 days.

## Gap-remediation back-feed to the programme

Gap-remediation tickets do not belong only to the crosswalk; they are consumed by the organisation's governance-programme cadence from [mod-312](../mod-312-cross-functional-agent-governance-program). Each ticket flows:

- From the crosswalk row's `gap_remediation` entry (named owner, due date, artefact).
- Into the organisation's issue tracker as a tracked work item with a `label:regulatory-gap` and the row-id reference.
- Through the governance-council's quarterly review for prioritisation and owner-sign-off.
- Back to the crosswalk row when the artefact lands — the coverage state flips, the ticket closes, and the row's `supersedes_row_id` or `version` increments.

This back-feed prevents the common failure mode where a gap is identified in the crosswalk but never remediated because the ticket lives only in the crosswalk file and nobody reads the crosswalk between quarterly refreshes.

## The handoff packet to each consumer

The crosswalk is read by several audiences; each gets a tailored packet projected from the signed record, not a separate artefact:

- **Counsel packet.** The full record + the counsel-handoff entries; typically delivered via an internal portal with the counsel's countersign workflow.
- **DPO packet.** The GDPR rows + the DPIA addendum.
- **Procurement packet.** The M-25-22 rows + the vendor-attestation summaries.
- **Audit packet.** The full record + evidence-stream query outputs as of a specified date; typically delivered as an evidence bundle per [mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md).
- **Regulator packet.** Projected rows for the specific regulator's instrument — the EU AI Act MSA receives the Article 10/14/15/50/72/73 rows; the Colorado AG receives the SB 24-205 rows; OMB receives the M-25-21 / M-25-22 rows.
- **Governance-council packet.** The aggregate summary (coverage counts, gap-remediation progress, outstanding counsel handoffs, upcoming refresh triggers).

Every packet is a projection; every packet is signed with the record's signatures intact. Consumers can verify independently that the packet's rows match the signed record.

## A worked crosswalk — the hypothetical "Billing Assist" fleet

Consider a hypothetical product line: a credit-bureau-adjacent agent that drafts billing-dispute responses, with human review before send. Scope: EU customers (including Germany and France) + US customers (including Colorado residents) + no US federal deployment.

The applicable instruments:

- EU AI Act (likely high-risk under Annex III.5(b) if the decision materially affects credit terms).
- GPAI CoP (deployer-side rows; the underlying model is vendor-supplied).
- NIST AI RMF 1.0 + GenAI Profile (evidence-vocabulary rows).
- GDPR (processing of EU customers' personal data).
- Colorado AI Act (consequential-decision scope for essential service).
- *Not* OMB M-25-21 / M-25-22 (no federal use).
- Sector-specific: FDBPA, FCRA may apply via financial regulator — counsel adds rows if applicable.

Expected row counts (indicative, not prescriptive):

- EU AI Act: ~25 rows (Articles 9, 10, 11, 12, 13, 14, 15, 17, 26, 50, 72, 73 with per-surface decomposition).
- GPAI CoP: ~6 rows.
- NIST AI RMF: ~15 rows spread across MEASURE + MANAGE.
- GDPR: ~20 rows (Articles 5, 6, 7, 13, 22, 25, 28, 30, 32, 33, 35 with per-surface decomposition).
- Colorado AI Act: ~8 rows.

Total: ~75 rows. Approximately 60% of rows will have `shared_evidence_with` references across instruments; without this, the organisation would be running three nearly-parallel evidence programmes.

A healthy first-draft coverage distribution:

- `covered`: ~60%
- `partial`: ~20%
- `gap`: ~10%
- `evidence-provided-pending-legal-review`: ~10%

These proportions are indicative. A fresh crosswalk against a mature control plane may surface fewer gaps; a crosswalk authored early in a regulatory-mapping effort will surface more. The important discipline is honest reporting of the distribution — a crosswalk returning 95% `covered` on first draft is likely under-authored, not well-authored.

## The crosswalk as the input to project-303

[project-303 — end-to-end agent-governance package for one regulated use case](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) is the capstone that composes the full track's artefacts for a specific regulated use case. The crosswalk this module produces is a direct input to project-303:

- The project selects a regulated use case (credit decisions, employment screening, healthcare triage).
- Applicable instruments are enumerated per this chapter.
- The crosswalk is authored from the per-instrument chapters.
- Gaps become project work items.
- The signed crosswalk, with all `covered` rows, is the deliverable.

A reader of project-303 who has never seen the control plane should be able to reconstruct the deployer's posture from the signed crosswalk alone — that is the module's test oracle.

## Anti-patterns

- **"We'll compose the crosswalk later."** The crosswalk cannot be composed later; it must be authored while the control plane is being built, because the review triggers and gap-remediation tickets are the mechanism that drives the control-plane roadmap. Deferring the crosswalk is equivalent to flying blind through the regulatory landscape.
- **One crosswalk per team / per agent.** Crosswalks are per product line or per regulatory perimeter; per-team crosswalks fragment evidence and dilute accountability.
- **Static YAML with no evidence-stream execution.** The evidence streams must execute at the refresh date; a crosswalk whose streams return "stream not found" is a document, not a control.
- **Counsel-signed-only, never engineer-signed.** The two signatures are distinct; the counsel signature on a record without an engineer signature is a legal opinion built on nothing verifiable. Sign both.
- **`covered` without evidence streams.** `covered` without a live query is a self-assertion; the auditor cannot reproduce. Fail the schema validator on `covered` without evidence.
- **Gaps with no tickets.** Gaps without remediation tickets are compliance theatre. The ticket's existence is the proof of good-faith remediation effort.
- **Ignoring `shared_evidence_with`.** Three parallel instrument programmes running the same evidence stream three times produce three readings of the same thing. One stream, many consumers.
- **Refreshing one instrument slice at a time.** The refresh cadence refreshes the entire record; partial refresh produces an inconsistent artefact where one chapter's dates lead another's.
- **Sealing the crosswalk at release and never touching it.** The crosswalk ages at the speed of regulation. A sealed crosswalk is a stale compliance claim within one quarter.
- **"Our auditor doesn't read this format."** The crosswalk is the evidence; the audit packet is the projection the auditor reads. If the auditor needs a different format, the projection changes, not the source.

## Composing with the broader governance programme

The crosswalk is one artefact in a broader governance programme covered in [mod-312](../mod-312-cross-functional-agent-governance-program). The composition:

- The crosswalk's gap-remediation tickets feed the programme's roadmap.
- The programme's quarterly governance-council cadence reviews the crosswalk's aggregate state and signs off on refresh.
- The programme's annual external review consumes the crosswalk packet alongside the attestation-pack packet.
- The programme's public reporting (Colorado's public statement, OMB's public inventory, the EU AI Act's registration entries) projects specific crosswalk rows for publication.

A crosswalk disconnected from the programme is an orphan artefact. A programme without a crosswalk is a flying-blind programme. The two together are the operational AI-governance posture.

## What this chapter does NOT cover

- **The per-instrument per-article mapping** — [chapters 2–8](02-eu-ai-act-articles-10-14-15.md).
- **The governance-council cadence** — [mod-312](../mod-312-cross-functional-agent-governance-program).
- **The issue-tracker integration for gap-remediation tickets** — organisation-specific, programme-level.
- **The signing-authority and key-management for the two signatures** — [mod-308 ch 2](../mod-308-audit-attribution-and-action-receipts/02-action-receipt-schema.md) for the key profile; [mod-312](../mod-312-cross-functional-agent-governance-program) for the authority assignment.
- **Legal opinion drafting** — counsel's.

## Summary

- The crosswalk is composed per product line by walking chapters 2–8 and filling rows against the chapter-1 schema; deduplication is via `shared_evidence_with` across instruments.
- Each row has sixteen required fields; the CI gate fails the build on missing fields, stale `source_version_date`, or missing commits.
- The record carries two distinct signatures — engineer (technical mapping) and counsel (compliance opinion); both are preserved independently.
- Refresh cadence is quarterly by default plus trigger-driven out-of-cycle refreshes; stale records fail the CI gate; `evidence-provided-pending-legal-review` states older than 180 days fail the gate too.
- Gap-remediation tickets feed the governance-programme roadmap from [mod-312](../mod-312-cross-functional-agent-governance-program); the crosswalk and the programme are mutually load-bearing.
- Consumers (counsel, DPO, procurement, audit, regulators, governance council) each get a projection of the signed record — the record itself is the source of truth.
- The crosswalk is the module's test oracle — an auditor given the signed record should be able to reconstruct the deployer's compliance posture without further explanation.

That is the module's complete answer to "where does your agent fleet satisfy *this specific obligation*?" The crosswalk is the lookup; the chapters have taught how to author it.
