# exercise-05: Vendor attestation template drill

> Companion to [chapter 7 — Vendor attestation templates aligned to OMB M-25-22](../07-vendor-attestation-templates-m-25-22.md).

**Estimated effort:** 1 hour

## Objective

Author a signed **vendor-attestation record** for a runtime-path vendor selected in [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md), covering all six attestation sections from [chapter 7](../07-vendor-attestation-templates-m-25-22.md) (data handling, evaluation evidence, security-review outputs, incident history, SBOM + supply chain, change management) with cell-level scoring, gap identification, and remediation pathway per gap. Compose the pack with an OMB M-25-22 compliance mapping for the cover letter, and identify which gaps need to be routed to legal / procurement for contract-clause negotiation.

The output is the exact artefact that becomes a contract annex — the organisation's record of what the vendor attested to and the gaps the contract clauses close.

## Scenario

From the matrix in [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md), pick **one buy recommendation on a runtime-path surface** (identity AS, PDP, tool broker, MCP host) — the attestation tier will be high. You will author the full attestation pack against the vendor's current GA documentation. If the vendor's public evidence is thin, this is the exercise's teaching moment: record the gap honestly, author the request to the vendor, and identify what procurement would need to contract for.

You may author attestation records for multiple vendors; the acceptance criteria require one complete record end-to-end.

## Prerequisites

- [Chapter 7 — Vendor attestation templates aligned to OMB M-25-22](../07-vendor-attestation-templates-m-25-22.md).
- Completed matrix row from [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md) — the attestation-tier assignment feeds this exercise.
- [mod-304 ch 6 — Tool supply chain governance SP 800-204D](../../mod-304-tool-use-and-mcp-governance/06-tool-supply-chain-governance-sp-800-204d.md) — the supply-chain discipline for section 5.
- [mod-309 ch 7 — Regulator package](../../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md) — the incident-reporting shape that sets the SLA expectation for section 3 / 4.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-05-vendor-attestation/`.

1. **`records/var-<vendor>-2026-12.yaml`** — one signed vendor-attestation record matching the [chapter 7](../07-vendor-attestation-templates-m-25-22.md) schema. Six sections, each with:
   - `score ∈ {0, 1, 2, 3}`.
   - `evidence_refs` — URLs or NDA-gated identifiers.
   - `gaps` — specific items not covered by the evidence.
   - `gap_remediation` — the specific pathway (contract clause, follow-up request, operational mitigation).
   - `pass_fail_against_tier` — the tier-aware pass/fail.
2. **`cover-letter.md`** — the OMB M-25-22 compliance-mapping cover letter — ≤ 1,000 words — that will travel with the attestation record to procurement, with the explicit mapping table from [chapter 7](../07-vendor-attestation-templates-m-25-22.md) populated for this vendor.
3. **`requests/vendor-request-letter.md`** — the actual request letter you would send to the vendor's sales / security team. Clear, specific, scoped to the evidence the attestation requires. Treat this as a template you can reuse for the next vendor.
4. **`handoff/legal-handoff.md`** — ≤ 500 words — the specific gap-remediation items that are now in procurement / legal's lane. Explicitly named:
   - Contract clauses to be negotiated (sub-processor notification SLA, model-training exclusion, data-residency guarantee, incident-notification SLA, SLSA target commitment).
   - Operational mitigations you will own in the meantime.
   - The follow-up refresh date for each item.
5. **`verify/var-schema.json`** and **`verify/validate.py`** — enforce:
   - Six sections present.
   - Per-section score ∈ {0–3}.
   - `pass_fail_against_tier = fail` if any high-tier section < 2.
   - `aggregate_score` = mean of six sections.
   - Every gap has a matching remediation entry.

## Steps

1. **Pick one vendor from the matrix in [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md).** Runtime-path → high tier, which makes this exercise comprehensive.
2. **For each of the six sections**, gather the vendor's current public evidence:
   - Section 1: DPA, sub-processor list, data-residency statement, model-training exclusion.
   - Section 2: SOC 2 Type II / ISO 27001 / FedRAMP / NIST AI RMF mapping / OWASP coverage.
   - Section 3: penetration-test summary, vulnerability-management policy, CSIRT capability, crypto posture.
   - Section 4: CVE list, incident disclosures, post-incident reports.
   - Section 5: SBOM, SLSA attestation, signed-container evidence, CISA attestation form (if applicable).
   - Section 6: SemVer policy, changelog, breaking-change SLA, in-tenant-update policy.
3. **Score each section** per the chapter-7 rubric. Apply the evidence-tier cap from [chapter 1](../01-scope-and-the-procurement-legal-boundary.md).
4. **Record gaps and remediation pathways.** Every gap must have a pathway — do not leave gaps un-addressed.
5. **Compute pass/fail against tier.** For high tier, any section below 2 is a fail — flag these aggressively.
6. **Author the OMB M-25-22 cover letter.** Populate the mapping table from [chapter 7](../07-vendor-attestation-templates-m-25-22.md) with the specific vendor evidence or the explicit "not applicable" label.
7. **Author the vendor-request letter.** Scope the ask to the specific gaps you identified. Avoid shotgun requests that require the vendor to prepare a bespoke packet — ask for what their security / compliance team can realistically deliver in under two weeks.
8. **Author the legal handoff.** Specific clauses, not generic "add SLA language". Legal needs the technical detail to draft the clause.
9. **Sign, validate, self-review.**

## Acceptance criteria

- One signed attestation record for a high-tier (runtime-path) vendor, validator passing.
- All six sections scored with GA-public evidence references.
- Pass/fail against tier is correctly computed (any high-tier section < 2 fails).
- Every gap has a specific remediation pathway (contract clause, follow-up, mitigation).
- Cover letter populates the OMB M-25-22 mapping table per [chapter 7](../07-vendor-attestation-templates-m-25-22.md).
- Vendor-request letter is specific and scoped.
- Legal handoff names specific contract clauses, not generic requests.

## Stretch goals

- Author attestation records for **two additional vendors** from the matrix — one medium-tier (control-plane) and one low-tier (documentation-plane) — demonstrating how the tier-aware required sections and review cadence shrink appropriately.
- Produce an **attestation-refresh calendar** for the organisation's full vendor stack from [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md). Which vendors get a full refresh when; what refresh triggers are watched; what the on-call governance engineer does each quarter.
- Write a **post-attestation integration-test plan** — for the vendor you attested, the specific operational tests you will run at month 1, 3, 6, 12 of the engagement to confirm the attestation holds. Example: has the vendor's SBOM-publication cadence held? Has the sub-processor list been updated with notification? Has the SLSA target commitment moved from year-1 to year-2?

## How this fits the capstone

This attestation record is attached to the contract annex in the project-303 capstone; the gap-remediation items feed the procurement workflow; the OMB M-25-22 cover letter becomes the procurement-approval record for federal-adjacent customers. The attestation-record authoring is the final discipline mod-310 teaches — once mastered, every vendor contract in the organisation carries the same shape of record, and the governance programme ([mod-312](../../mod-312-cross-functional-agent-governance-program)) can operate the refresh calendar on top.
