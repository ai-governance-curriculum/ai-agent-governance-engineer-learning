# exercise-03: NIST AI RMF and GenAI Profile — MEASURE / MANAGE crosswalk

> Companion to [chapter 5 — NIST AI RMF 1.0 and the Generative AI Profile](../05-nist-ai-rmf-and-genai-profile.md).

**Estimated effort:** 2 hours

## Objective

Author **regulatory crosswalk rows** against the [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework) MEASURE and MANAGE functions and the [NIST AI 600-1 GenAI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) agent-relevant risks. Use the `shared_evidence_with` mechanism to compose every row with the statutory rows from exercises 1, 2, 4, 5, 6 so the organisation does not run a separate NIST-evidence pipeline.

The output is the NIST-vocabulary projection of the organisation's AI-governance posture — read by vendor attestations (M-25-22 section 2), the Colorado AI Act safe-harbour reviewer, and the internal-audit function that prefers a NIST-anchored vocabulary.

## Scenario

Continue with the **Billing Assist for Zendesk** fleet. For this exercise, the organisation has a mature audit plane:

- OpenTelemetry-GenAI semantic conventions are emitted on every agent span.
- Action receipts are signed and retained; the OTLP pipeline is live.
- The policy-regression suite runs daily on tier-1; weekly on tier-2.
- A red-team regression pipeline runs weekly against the agent fleet.
- Vendor attestations for ExampleAI are refreshed on a 12-month cadence and currently pass.
- Confabulation signal is emitted on tier-1 and tier-2 use cases; tier-3 sampling is below the GenAI Profile recommendation.

Your task: author the NIST rows that evidence this posture, avoid duplication via `shared_evidence_with`, and surface the tier-3 confabulation-sampling gap explicitly.

## Prerequisites

- [Chapter 5 — NIST AI RMF and GenAI Profile](../05-nist-ai-rmf-and-genai-profile.md).
- [NIST AI Risk Management Framework 1.0](https://www.nist.gov/itl/ai-risk-management-framework) and its reference playbook.
- [NIST AI 600-1 — GenAI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf).
- [mod-308 — Audit, attribution, and agent action receipts](../../mod-308-audit-attribution-and-action-receipts).
- [mod-310 ch 7 — vendor attestation templates](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-03-nist-ai-rmf-crosswalk/`:

1. **`rows/`** — crosswalk rows for at minimum:
   - **MEASURE 1.x** — two rows (approaches and metrics selected; risks that cannot be measured are documented).
   - **MEASURE 2.x** — three rows (trustworthy characteristics evaluated: validity / reliability; security / resilience; explainability / interpretability).
   - **MEASURE 3.x** — one row (ongoing risk tracking).
   - **MANAGE 1.x** — two rows (risk prioritisation; risk-response options).
   - **MANAGE 3.x** — one row (third-party-risk monitoring).
   - **MANAGE 4.x** — two rows (risk-treatment monitoring; incident communication).
   - **GenAI Profile** — at least three rows covering confabulation, information security, and value-chain-and-component-integration.
2. **`shared-evidence-matrix.md`** — a table showing every NIST row paired with the statutory row(s) it shares evidence with. The matrix is the proof that your NIST crosswalk is not a parallel programme.
3. **`crosswalk-record.yaml`** — composed record wrapping the rows.
4. **`verify/validate.py`** — extends exercise-01's validator with a check that every NIST row has at least one `shared_evidence_with` reference (except for NIST-only rows the engineer explicitly tags `nist_only_rationale`).

## Steps

1. **Read NIST AI RMF 1.0 sections on MEASURE and MANAGE.** Note the sub-category numbering. Identify the sub-categories most load-bearing for the agent fleet.
2. **For each sub-category, identify the primary evidence source already in the control plane.** The chapter gives examples; your task is to make them concrete against your fleet's commits, dashboards, or pipelines.
3. **For each row, author the `shared_evidence_with` references.** MEASURE 2.7 (security and resilience) shares with EU AI Act Article 15(5); MANAGE 4.3 (incident communication) shares with Article 73; MANAGE 3.1 (third-party monitoring) shares with M-25-22 vendor attestation.
4. **Walk the GenAI Profile.** Pick the three risks most load-bearing for Billing Assist (confabulation is a certain pick; information security is certain; value-chain-and-component-integration for the model-plus-tools composition).
5. **Surface the confabulation gap.** Author the tier-3 sampling gap as `partial` with a dated remediation.
6. **Validate and sign.**
7. **Self-review.** For every row, confirm the NIST sub-category reading is current (the framework's sub-category numbering has been stable, but confirm from the primary source). For every `shared_evidence_with`, confirm the statutory row-id will exist after exercises 1, 2, 4, 5, 6 are completed (forward-reference by row-id is acceptable).

## Acceptance criteria

- Record validates.
- At least 14 rows total across MEASURE, MANAGE, and the GenAI Profile.
- The `shared_evidence_with` matrix shows that ≥ 80% of NIST rows share with at least one statutory row.
- The confabulation-sampling gap is `partial` with an actionable remediation ticket.
- No NIST row cites "NIST RMF compliance" as the obligation; every row cites the specific sub-category and obligation summary.
- Every row has evidence streams; empty evidence streams are rejected.

## Stretch goals

- **Vendor-mapping composition.** For each MEASURE row, record the vendor's own NIST RMF mapping from the ExampleAI attestation; compare against your fleet's mapping; note any cell where the vendor claims coverage and the deployer's evidence contradicts.
- **GOVERN / MAP coverage overlay.** Author summary rows for GOVERN and MAP functions (which the chapter defers to [mod-312](../../mod-312-cross-functional-agent-governance-program)); record the governance-council cadence and the lifecycle-intake process as the GOVERN / MAP evidence.
- **ISO/IEC 42001 cross-reference.** Author a complementary mapping of the same rows into [ISO/IEC 42001:2023](https://www.iso.org/standard/42001) clauses; identify the clauses that have no NIST analogue and vice versa.
- **Framework-refresh plan.** Document the trigger set for a NIST AI RMF framework refresh (new 1.x minor revision, GenAI Profile 2.0, new sub-categories introduced). Specify the refresh walk-through step by step.

## How this fits the capstone

NIST AI RMF is the evidence-organisation vocabulary the capstone uses to compose the statutory crosswalk with vendor attestations and audit-review projections. The rows you author here become the shared-evidence anchors that let [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/)'s capstone crosswalk avoid duplication. A well-authored NIST slice is what makes the capstone crosswalk auditable rather than a 300-row wall of parallel evidence.
