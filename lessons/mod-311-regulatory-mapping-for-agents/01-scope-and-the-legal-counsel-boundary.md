# Scope, the crosswalk shape, and the legal-counsel boundary

> **This chapter answers:** when a regulator, an auditor, or a legal-counsel colleague asks "where does your agent fleet satisfy *this specific obligation*?", what is the deterministic artefact this role hands over, how is it shaped so it survives being read by a non-engineer, and where does this role's authority end and counsel's begin?

## Why a dedicated regulatory-mapping module

The preceding nine modules in this track delivered control-plane *artefacts*: the OAuth 2.1 agent-identity profile, the policy bundle + decision log, the MCP server registry + tool fence, the lifecycle registry, the HITL primitives, the tier classification, the action-receipt + immutable audit plane, the incident-response and Article-73 projection, and the vendor-positioning record + attestation pack. Each of those artefacts has a technical contract and is defensible on its own terms.

The problem this module solves is that an obligation in a regulation is **not** written in those terms. [EU AI Act Article 14](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) says "high-risk AI systems shall be designed and developed in such a way, including with appropriate human-machine interface tools, that they can be effectively overseen by natural persons during the period in which they are in use." An auditor reads that clause and then asks the organisation: *where is that oversight demonstrated?* The organisation's answer is "the step-up + CIBA + consent-receipt substrate from [mod-306](../mod-306-human-in-the-loop-and-delegation), surfaced in the UI per the tier policy from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering), with the action-receipts from [mod-308](../mod-308-audit-attribution-and-action-receipts) proving per-action oversight occurred." Without a crosswalk, that lookup is tacit knowledge in one engineer's head; with a crosswalk, it is a signed record an auditor can walk cell by cell.

The module is therefore not a legal primer. It is an **engineering indexing exercise** — the obligation set from the regulation becomes the rows of a durable table, and the artefact set from the preceding nine modules becomes the cell contents. The table is what counsel, auditors, and regulators actually consume.

A durable observation about this work: **the crosswalk ages at the speed of regulation, not of code**. By the time chapter 2 is written, the EU AI Act's post-market monitoring implementing act may have been published, a FAR clause under OMB M-25-22 may have been promulgated, Colorado may have amended SB 24-205, or the European Commission may have issued guidance interpreting Article 50. The crosswalk schema in this chapter is designed so refresh is mechanical — each row has a `source_version_date`, a `next_review_due`, and a trigger set that fires an out-of-cycle refresh when primary sources move.

## The crosswalk record — one artefact, many rows

Every chapter in this module writes rows into a single durable artefact: the **regulatory crosswalk record**. One per organisation (or per regulated product line), versioned and refreshed on a cadence. The record is what the governance council reads before signing off on a release, what legal counsel reads before issuing the compliance opinion, what internal audit maps to the organisation's control catalogue, and what a market surveillance authority or state attorney general reconstructs the organisation's compliance posture from.

The schema:

```yaml
regulatory_crosswalk_record:
  record_id: rcx-example-corp-2026-12
  schema_version: "aicg.rcx/1"
  product_line: "agent-fleet-eu-high-risk"       # scope of this crosswalk
  refresh_date: 2026-12-01
  next_refresh_due: 2027-03-01                   # quarterly default
  reviewer: role:ai-agent-governance-engineer
  reviewer_name: <engineer-name>
  legal_reviewer_name: <counsel-name>            # populated when counsel has reviewed
  legal_review_status: pending                   # pending | reviewed | opinion-issued
  rows:
    - row_id: eu-ai-act-art-14-1
      instrument: eu-ai-act                      # see chapter list below
      instrument_citation: "Regulation (EU) 2024/1689, Article 14(1)"
      source_version_date: "2024-07-12"          # the primary-source version this row maps against
      obligation_summary: |
        High-risk AI systems shall be designed and developed such
        that they can be effectively overseen by natural persons
        during the period in which they are in use.
      control_plane_surface: oversight           # one of the seven surfaces from mod-310
      track_module_refs:
        - mod-306:03-ciba-and-step-up-authentication
        - mod-306:05-consent-receipt-emission
        - mod-307:04-tier-gated-oversight
        - mod-308:02-action-receipt-schema
      artefact_pointers:
        - type: policy-rule
          repo: policy-bundles
          ref: "bundles/agent-oversight.rego"
          commit: "<sha>"
        - type: receipt-schema
          repo: receipt-schemas
          ref: "schemas/action-receipt-v1.schema.json"
          commit: "<sha>"
        - type: runbook
          repo: runbooks
          ref: "oversight-escalation-runbook.md"
          commit: "<sha>"
      evidence_streams:
        - stream: otlp-genai
          query: "attributes.aicg.oversight.step_up_required == true"
        - stream: audit-log
          query: "event_type == action-receipt AND payload.oversight.state in ['approved','escalated']"
      coverage: covered                          # covered | partial | gap | evidence-provided-pending-legal-review
      coverage_rationale: |
        Every tier-1 or tier-2 action requires an action receipt whose
        oversight sub-tree carries the CIBA / step-up outcome. The
        policy bundle rejects actions where oversight.state == 'absent'.
        The receipts are immutable and queryable per mod-308.
      gaps: []
      gap_remediation: []
      legal_handoff:
        counsel_question: |
          Does this satisfy the Article 14(1) "effective oversight"
          standard for our tier-1 use cases, or is additional pre-action
          human review required for the specific credit-decision slice?
        counsel_opinion_ref: null                # populated by counsel
        counsel_opinion_date: null
      review_triggers:
        - "Commission implementing act under Article 14"
        - "Delegated act amending Annex III use-cases"
        - "Market surveillance authority guidance on 'effective oversight'"
    - row_id: eu-ai-act-art-10-2-f
      ...
  gaps_summary:
    total_rows: 73
    covered: 58
    partial: 9
    gap: 4
    evidence_provided_pending_legal_review: 2
  signature:
    alg: ES256
    kid: aicg-rcx-2026-11
    value: <sig>
```

The record is signed by the engineer and *separately* annotated by counsel. The engineer's signature attests that the artefact citations and evidence-stream queries are technically accurate; counsel's annotation attests that the mapping is a reasonable basis for a compliance opinion. The two signatures are distinct because the two responsibilities are distinct — the engineer cannot sign counsel's opinion, and counsel cannot sign the engineer's technical accuracy.

## The three row-level artefact types

Every crosswalk row produces three kinds of artefact, each with a specific reader:

1. **The row itself** — the obligation summary, control-plane surface, module refs, artefact pointers, coverage state. Read by: counsel, audit, the regulator package author.
2. **The evidence pointer set** — the query against the OTLP-GenAI stream, the immutable audit log, the policy decision log, the lifecycle registry. Read by: audit, the regulator package author, the engineer during incident response. The pointer is a *query*, not a snapshot — the evidence is reproduced live from the receipts emitted under [mod-308](../mod-308-audit-attribution-and-action-receipts).
3. **The gap-remediation ticket** — when a row is `partial` or `gap`, a tracked ticket with owner, due date, and the specific module-level artefact that would close it. Read by: the governance programme owner from [mod-312](../mod-312-cross-functional-agent-governance-program).

A row without all three pieces is a half-authored row. Cells that read `covered` without an evidence pointer are self-assertions; cells that read `gap` without a remediation ticket are unactionable.

## The seven control-plane surfaces — the stable vocabulary

Every row is mapped to one of the seven control-plane surfaces introduced in [mod-310 ch 1](../mod-310-vendor-landscape-and-build-vs-buy/01-scope-and-the-procurement-legal-boundary.md). The surfaces are the stable vocabulary this module uses to classify obligations — not the regulator's phrasing, not the vendor's phrasing, but the same vocabulary the control plane itself speaks:

| # | Surface | Primary track anchor | Shape of obligation it absorbs |
|---|---|---|---|
| 1 | **Identity** | [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) | Agent identification, authentication, delegation, revocation |
| 2 | **Authorization** | [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) | Policy, authorisation, step-up, continuous evaluation |
| 3 | **Tool use / MCP** | [mod-304](../mod-304-tool-use-and-mcp-governance) | Tool fence, approval, supply-chain, A2A trust |
| 4 | **Lifecycle** | [mod-305](../mod-305-agent-lifecycle-governance) | Intake, certification, decommission, change management |
| 5 | **Oversight** | [mod-306](../mod-306-human-in-the-loop-and-delegation) | Human oversight, consent, CIBA, deadman, kill switch |
| 6 | **Audit** | [mod-308](../mod-308-audit-attribution-and-action-receipts) | Logging, action-receipts, immutability, retention |
| 7 | **Incident** | [mod-309](../mod-309-agent-incident-response) | Triage, revocation, RCA, regulator reporting |

Cross-cutting threads:

- **Tiering** from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) sits across all seven and is where "high-risk" determinations attach.
- **Vendor attestation** from [mod-310](../mod-310-vendor-landscape-and-build-vs-buy) sits across all seven and is where component-level obligations (SSDF, SBOM, FedRAMP, SOC 2) attach.
- **Programme** from [mod-312](../mod-312-cross-functional-agent-governance-program) is where the gap-remediation flow lives.

An obligation that maps to *multiple* surfaces (e.g., EU AI Act Article 15 — accuracy, robustness, cybersecurity — spans policy, tool-use, audit, incident) gets one row per surface. Compound rows are rejected at review because they hide gaps: one surface can be covered while another is silent, and a compound row averages the two.

## The per-instrument scope

Each chapter 2–8 walks exactly one instrument. The organisation's full crosswalk composes the per-instrument slices. The scope per chapter:

- **[Chapter 2](02-eu-ai-act-articles-10-14-15.md)** — [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) Articles 10 (data governance), 14 (human oversight), 15 (accuracy, robustness, cybersecurity). The high-risk-provider obligations most directly agent-engineering-relevant.
- **[Chapter 3](03-eu-ai-act-articles-50-72-73.md)** — EU AI Act Articles 50 (transparency), 72 (post-market monitoring), 73 (serious-incident reporting). The deployer / provider operational obligations.
- **[Chapter 4](04-eu-ai-office-gpai-code-of-practice.md)** — the [EU AI Office General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice). The Article-56 instrument providers and deployers use to demonstrate GPAI-provision compliance.
- **[Chapter 5](05-nist-ai-rmf-and-genai-profile.md)** — [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework) + [GenAI Profile (NIST AI 600-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) MEASURE / MANAGE sub-categories.
- **[Chapter 6](06-gdpr-articles-22-and-25.md)** — [GDPR](https://gdpr-info.eu/) Articles 22 (automated individual decision-making) and 25 (data protection by design).
- **[Chapter 7](07-colorado-ai-act-and-us-state-crosswalk.md)** — [Colorado SB 24-205](https://leg.colorado.gov/bills/sb24-205) and the extensibility shape for the broader US-state landscape.
- **[Chapter 8](08-eo-14110-and-omb-memos-for-public-sector.md)** — US federal public-sector overlay: [EO 14110](https://www.federalregister.gov/documents/2023/11/01/2023-24283/safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence) + [OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf) + [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf), with the EO 14179 / M-25-21 succession noted.

Organisations outside the EU, the US federal sector, or Colorado jurisdiction use the schema and add rows for their own instruments — UK AI Safety Institute guidance, Canada's AIDA, Singapore's Model AI Governance Framework, Brazil's AI Bill, Japanese AI Act, ISO/IEC 42001 clauses, sector-specific regulation (financial, medical, employment). The schema is instrument-neutral; the per-instrument chapters are starters, not an exhaustive list.

## Coverage states — what each means

The `coverage` field on every row is one of four values. The distinction is operational, not rhetorical:

- **`covered`** — the obligation maps to artefacts the organisation has signed and shipped, with evidence streams that answer the obligation on demand. The engineer stands behind the technical mapping; counsel's opinion is not a precondition for this engineering claim.
- **`partial`** — the obligation maps to artefacts, but one or more sub-clauses (a specific list, a specific threshold, a specific retention window) is not yet enforced or not yet instrumented. A gap-remediation ticket is open with a named owner and due date.
- **`gap`** — no artefact satisfies the obligation; a remediation ticket exists with a named module-level artefact to build, buy, or configure. The organisation's risk register knows about this gap.
- **`evidence-provided-pending-legal-review`** — the artefacts exist; the engineer believes they satisfy the obligation, but counsel's determination is required before the row can be marked `covered`. This state is the explicit bookkeeping of the legal-engineering handoff.

A compliance programme that runs dark with silent gaps is a programme whose next audit is a surprise. The four-state coverage vocabulary refuses to hide gaps and refuses to let the engineer sign off on what only counsel can.

## The legal-counsel boundary

The role evaluates the *technical mapping* of an obligation to an artefact and signs a crosswalk record attesting that the mapping is accurate. It does **not**:

- **Issue the compliance opinion.** Whether a given artefact set legally satisfies an obligation is counsel's call. The engineer's attestation is "artefacts X, Y, Z exist and emit evidence streams E1, E2"; the opinion that this constitutes compliance with the obligation is a lawyer's.
- **Interpret ambiguous regulatory text.** The EU AI Act's "effective oversight," the Colorado AI Act's "substantial factor," GDPR Article 22's "legal or similarly significant effect" — these are interpretive questions. The engineer records the current interpretation counsel has supplied; the engineer does not supply the interpretation.
- **Issue the DPIA conclusion.** The DPIA under [GDPR Article 35](https://gdpr-info.eu/art-35-gdpr/) is the DPO's sign-off. This role supplies the agent-specific additions to the DPIA (chapter 6); the DPO signs.
- **Determine provider / deployer status under the EU AI Act.** Whether the organisation is a provider, deployer, importer, or distributor (Articles 2 and 25) is a legal determination with product-liability and conformity-assessment implications. The engineer flags the question; counsel answers.
- **Perform the EU AI Act high-risk classification.** Whether a use case falls under Annex III is a legal determination. The engineer supplies the technical facts; counsel classifies.
- **File filings with regulators.** The regulator-facing filing (Article 73 report, Article 49 registration entry, state AG notification, SEC Form 8-K Item 1.05) is signed by an authorised signatory under counsel's direction. The engineer supplies the technical content; counsel files.
- **Determine automated-decision-making exemptions.** GDPR Article 22(2) exemptions and Colorado AI Act consequential-decision carve-outs require legal determination with the specific deployment facts. The engineer supplies the facts; counsel determines.
- **Draft contract clauses.** Data-processing agreements, standard contractual clauses, EU AI Act provider / deployer flow-down terms, OMB M-25-22-aligned vendor attestations — the engineer supplies the technical requirements and the attestation gaps ([mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md)); counsel drafts the clauses.

The division is strict because mixing it up is harmful in both directions. If an engineer issues a compliance opinion, the organisation inherits an unqualified opinion the engineer could not lawfully give; the opinion is not insurable, is not privileged, and does not protect the organisation. If counsel starts editing the policy bundle to "make the regulation fit," the engineer loses the on-call contract they signed up for and the change is not reviewed by anyone qualified. The crosswalk record's `evidence-provided-pending-legal-review` state is the explicit bookkeeping that keeps the two sides in-lane: the engineer hands counsel a signed artefact; counsel's opinion is a separate, countersigned record.

### Two worked boundaries

**Boundary 1 — "does this cover Article 14?"** An internal audit engagement asks whether the agent fleet's oversight substrate covers EU AI Act Article 14. The engineer's answer: hand audit the row `eu-ai-act-art-14-1` from the crosswalk, with the evidence-stream query that returns every oversight receipt in the last audit period, and the policy-bundle commit that enforces the oversight requirement. Audit reads the row and either agrees the mapping is correct or asks a follow-up. What the engineer does *not* do: write "this satisfies Article 14" in a compliance report. That claim is counsel's.

**Boundary 2 — "is this a high-risk use case under Annex III?"** A product manager asks whether a new agent use case is high-risk under [EU AI Act Annex III](https://eur-lex.europa.eu/eli/reg/2024/1689/oj). The engineer's answer: supply the use-case facts (data categories, deployment context, decision scope, user populations) in the shape of a crosswalk-adjacent fact pack and route to counsel. Counsel determines the classification; the determination is written back to the use-case registry ([mod-305](../mod-305-agent-lifecycle-governance)) as an input the tiering engine ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) consumes. What the engineer does *not* do: unilaterally classify the use case.

## Refresh cadence and the aging-record problem

Crosswalk rows age at the speed of regulation. Three anchors fix the refresh cadence:

- **Default quarterly.** Any crosswalk record older than 90 days is stale for operational purposes and flagged on the governance dashboard. The engineering re-review is mechanical — walk the primary-source URLs, confirm the `source_version_date` is current, re-run the evidence-stream queries, re-sign.
- **Trigger-driven out-of-cycle refresh.** Commission implementing acts under the EU AI Act, NIST AI RMF revisions, OMB memorandum updates, state-AG guidance publications, EDPB opinions on GDPR Article 22, Commission Code-of-Practice-adherence announcements — any of these fires an out-of-cycle refresh of the affected rows. Each row's `review_triggers` list enumerates the triggers it is sensitive to.
- **Instrument-version expiry.** Every row carries the `source_version_date` of the primary source it was mapped against. If the primary source publishes a revision, the row's expiry is immediate.

Expiry is enforced mechanically: the crosswalk repository's CI job fails the build if any live row is past its `next_refresh_due`, is missing a `source_version_date`, or carries an `evidence-provided-pending-legal-review` state older than 180 days (the cap on unresolved counsel handoffs). A row that silently ages becomes a compliance claim no-one is accountable for; the CI gate forbids it.

## Anti-patterns

- **The crosswalk is a snapshot PDF.** A once-a-year PDF handed to the audit function is a document, not a control. The crosswalk is a signed, versioned, CI-gated record that regenerates its evidence streams on query. If the crosswalk is not a living artefact, the regulatory reality has already drifted past it.
- **One compound row per obligation.** EU AI Act Article 15 spans policy, tool-use, audit, incident. One row averages across all four; separate rows per surface are what let a regulator find the specific gap. Separate the surfaces, even if the obligation text names them in one sentence.
- **Covered-without-evidence.** A row that reads `covered` with no `evidence_streams` block is a self-assertion. The evidence stream is the auditor's reproducibility proof. No evidence, no `covered`.
- **Legal reviews the policy bundle.** Counsel's remit is the compliance opinion; it is not to edit Rego or Cedar. If a policy change is needed to close a gap, the engineer makes the change and the row is re-signed. Counsel reviews the resulting crosswalk, not the policy source.
- **Engineer issues the compliance opinion.** The crosswalk is engineering evidence; the opinion built from it is counsel's. The `evidence-provided-pending-legal-review` state is the explicit handoff; skipping it exposes the organisation.
- **Instrument-specific jargon leaks into the crosswalk.** A row that uses the regulation's wording ("conformity assessment," "quality management system") but does not map it to the track's surfaces hands the reader a vocabulary they cannot cross-reference to the artefacts. Always map to the seven surfaces, then cite the instrument text as the obligation summary.
- **No gap-remediation ticket for `partial` or `gap`.** A row that acknowledges a shortfall without a tracked remediation is an admission with no action. Every non-covered row has an owner, a due date, and the module the artefact will come from.
- **The crosswalk does not version with the policy bundles.** The crosswalk refers to policy commits and schema commits; if those drift without the crosswalk being refreshed, the row's citations are already stale. CI must fail when a referenced commit falls off the main branch.
- **"We cite NIST AI RMF so we comply."** NIST AI RMF is a voluntary framework. The crosswalk cites the sub-category for *evidence vocabulary*; the compliance claim is against the relevant statute (EU AI Act, GDPR, Colorado AI Act). NIST is how the organisation organises the evidence; it is not what the obligation attaches to.
- **One-crosswalk-per-use-case or one-crosswalk-per-agent.** The crosswalk is scoped per product line or per regulatory perimeter (EU high-risk agents, US federal agents, consumer agents). Per-agent crosswalks explode the maintenance cost and hide the shared surfaces.

## What this chapter does NOT cover

- **The EU AI Act Article-10 / 14 / 15 per-article mapping** — [chapter 2](02-eu-ai-act-articles-10-14-15.md).
- **The EU AI Act Article-50 / 72 / 73 per-article mapping** — [chapter 3](03-eu-ai-act-articles-50-72-73.md).
- **The GPAI Code of Practice mapping** — [chapter 4](04-eu-ai-office-gpai-code-of-practice.md).
- **The NIST AI RMF MEASURE / MANAGE crosswalk** — [chapter 5](05-nist-ai-rmf-and-genai-profile.md).
- **The GDPR Article-22 / 25 mapping** — [chapter 6](06-gdpr-articles-22-and-25.md).
- **The Colorado AI Act mapping and US-state extensibility** — [chapter 7](07-colorado-ai-act-and-us-state-crosswalk.md).
- **The US federal public-sector overlay (EO 14110, OMB memos)** — [chapter 8](08-eo-14110-and-omb-memos-for-public-sector.md).
- **The composition, review, and refresh of the full crosswalk** — [chapter 9](09-authoring-the-crosswalk-table.md).

## Summary

- The deliverable of this module is a signed, versioned **regulatory crosswalk record** — one per product line or regulatory perimeter — composed of per-obligation rows with four coverage states.
- Every row maps to one of seven stable control-plane surfaces (identity, authorization, tool-use, lifecycle, oversight, audit, incident), one or more track modules, one or more artefact pointers (policy, schema, runbook), and one or more live evidence-stream queries.
- The crosswalk's coverage states are operational, not rhetorical: `covered`, `partial`, `gap`, `evidence-provided-pending-legal-review`. The last state is the explicit bookkeeping of the engineering-to-legal handoff.
- The engineer signs the technical mapping; counsel countersigns the compliance opinion. The two signatures are distinct because the two responsibilities are distinct.
- Refresh is quarterly by default plus trigger-driven out-of-cycle refreshes on primary-source changes; a CI gate fails stale records.
- The role packages the obligation into a crosswalk cell; the role does not issue legal opinion, does not classify use cases, does not file with regulators, and does not draft contract clauses. Those remain counsel's, procurement's, and the DPO's.

Continue to [chapter 2](02-eu-ai-act-articles-10-14-15.md) for the first per-instrument slice — EU AI Act Articles 10, 14, 15.
