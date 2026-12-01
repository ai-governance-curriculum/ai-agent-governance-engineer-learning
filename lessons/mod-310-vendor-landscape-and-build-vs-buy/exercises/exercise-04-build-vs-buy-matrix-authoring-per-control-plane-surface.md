# exercise-04: Build-vs-buy matrix authoring per control-plane surface

> Companion to [chapter 6 — Build-vs-buy matrix authoring](../06-build-vs-buy-matrix-authoring.md).

**Estimated effort:** 2 hours

## Objective

Author a signed **per-surface build-vs-buy matrix** for an agent-governance control plane, composing the per-vendor positioning records from exercises [01](exercise-01-identity-vendor-positioning-rubric.md), [02](exercise-02-policy-plane-vendor-positioning-rubric.md), and [03](exercise-03-ai-governance-platform-honesty-check-matrix.md) with a hand-rolled baseline for every surface. Walk the [chapter 6](../06-build-vs-buy-matrix-authoring.md) decision tree per surface, produce a per-surface recommendation (buy / hybrid / build) with rationale, and carry each buy decision forward to an attestation-tier assignment that feeds [exercise-05](exercise-05-vendor-attestation-template-drill.md).

The output is the artefact that goes to the governance council and procurement — the one document that answers "what parts of the agent-governance control plane are we buying, from whom, and what are we accepting responsibility for?".

## Scenario

Your organisation is the composite hypothetical built across chapters 1–6: 1,000–2,000 employees, 60–120 agents in production, a mix of first-party agents and vendor-shipped SaaS agents, an Entra (or Okta) IdP, an existing OPA-or-equivalent policy stack, and a regulated-industry compliance obligation (pick: insurance, financial services, healthcare, or government). The AI Council has given you four weeks to produce the matrix and the briefing.

You have in hand:

- The identity-side records from [exercise-01](exercise-01-identity-vendor-positioning-rubric.md).
- The policy-plane records from [exercise-02](exercise-02-policy-plane-vendor-positioning-rubric.md).
- The AI-governance-platform honesty-check matrices from [exercise-03](exercise-03-ai-governance-platform-honesty-check-matrix.md).
- The tool-registry / agent-gateway landscape from [chapter 5](../05-tool-registry-and-agent-gateway-landscape.md) — you do not need a separate vendor-positioning record per tool-registry vendor for this exercise, but the surface-3 recommendation must cite the chapter-5 cells.

## Prerequisites

- [Chapter 6 — Build-vs-buy matrix authoring](../06-build-vs-buy-matrix-authoring.md) — the five axes and the decision tree.
- [Chapter 7 — Vendor attestation templates](../07-vendor-attestation-templates-m-25-22.md) — the attestation-tier assignment.
- Completed records from exercises [01](exercise-01-identity-vendor-positioning-rubric.md), [02](exercise-02-policy-plane-vendor-positioning-rubric.md), [03](exercise-03-ai-governance-platform-honesty-check-matrix.md).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-04-build-vs-buy-matrix/`.

1. **`matrix/build-vs-buy-matrix.yaml`** — the signed matrix in a machine-readable shape. Schema:
   ```yaml
   matrix_id: m-2026-12
   schema_version: "aicg.bvb/1"
   authored_at: 2026-12-01
   author: role:ai-agent-governance-engineer
   organisation_profile:
     size: <count>
     agent_count: <count>
     regulatory_overlay: [hipaa, naic, eu-ai-act-high-risk]
   rows:
     - surface: identity
       baseline:
         vpr_ref: vpr-baseline-hand-rolled-identity-2026-12
         fit_score: 2
         tco_3y_usd: <figure>
         tco_3y_fte_months: <figure>
       candidates:
         - vpr_ref: vpr-okta-agent-iq-2026-12
           fit_score: 2
           blast_radius: runtime
           lock_in_months: 8
           tco_3y_usd: <figure>
           coherence_pass: true
       recommendation: buy
       recommended_vpr_refs: [vpr-okta-agent-iq-2026-12]
       rationale: |
         <≤ 300 words naming the single most load-bearing fact.>
       residual_in_house_fte: 0.5
       attestation_tier: high              # feeds exercise-05
       named_gap: "Claim profile extension required"
       named_risk: null
     # ... one row per surface 1–7 ...
   composite_summary_ref: SUMMARY.md
   signature:
     alg: ES256
     kid: aicg-bvb-2026-11
     value: <sig>
   ```
2. **`matrix/SUMMARY.md`** — ≤ 1,500 words covering:
   - The composite shape — surfaces bought, surfaces hybrid, surfaces built.
   - The aggregate residual in-house effort across surfaces.
   - The aggregate attestation-tier burden (how many high-tier attestations, how many medium, how many low).
   - The single surface where you are accepting the most known risk and its mitigation.
   - The refresh triggers that would cause an out-of-cycle matrix refresh.
3. **`matrix/cost-model.md`** — ≤ 500 words with the specific TCO breakdown per surface:
   - Build-side: engineering-build, engineering-maintain, on-call, assurance.
   - Buy-side: subscription, integration engineering, procurement + legal, renewal / exit.
   - Hand-rolled baseline must cost non-zero on all four build-side components.
4. **`matrix/governance-brief.md`** — ≤ 800 words written for the governance council audience — non-engineer-friendly, no jargon unless the chapter-1 glossary covers it, named outcomes per surface.
5. **`verify/matrix-schema.json`** and **`verify/validate.py`** — enforce:
   - Each of the 7 surfaces has exactly one row.
   - Each row has a `recommendation ∈ {buy, hybrid, build}`.
   - Each buy / hybrid row has an `attestation_tier ∈ {high, medium, low}`.
   - Each row's baseline has non-zero `tco_3y_fte_months`.
   - Cross-field: any row with blast_radius=runtime recommends attestation_tier=high (consistent with [chapter 7](../07-vendor-attestation-templates-m-25-22.md)).

## Steps

1. **Ingest the exercise-01 / 02 / 03 records.** Do not re-evaluate the vendors; this exercise composes the per-vendor scores into the per-surface matrix.
2. **Author the baseline record for each of the seven surfaces.** You wrote a baseline for identity (ex-01), authz (ex-02), AI-gov (ex-03). Write the baseline for the remaining four (tool use, lifecycle, oversight, audit, incident) — honest scoring of the hand-rolled path with real engineering and on-call costs.
3. **Walk the chapter-6 decision tree per surface.** Record the branch and the terminating step.
4. **Fill the matrix rows.** Each row names baseline + top candidate(s) + recommendation + residual effort + attestation tier.
5. **Compute composite effort and attestation-tier burden.** Sum the residual FTE; count attestation tiers.
6. **Author the governance brief.** Audience: the AI Council. Non-engineering language; the engineering detail lives in the matrix.
7. **Sign, validate, self-review.**

## Acceptance criteria

- All 7 rows present and signed.
- Each row has a non-"TBD" recommendation with a named rationale.
- Each buy / hybrid row has an attestation-tier assignment consistent with the chapter-6 axis-2 (blast radius) score.
- The hand-rolled baseline costs non-zero across all four build-side components.
- Composite summary is ≤ 1,500 words and does not re-litigate per-vendor scores.
- Governance brief is readable by a non-engineer council member.
- Validator passes.

## Stretch goals

- Author a **sensitivity analysis** — vary one axis (e.g., TCO on the hand-rolled baseline + 50%) across all seven rows and report which recommendations flip. The sensitivity analysis is a weak-point map; surfaces where small cost changes flip the recommendation are the surfaces to refresh first.
- Produce an **out-of-cycle-refresh playbook** — for each row's refresh triggers (vendor announcement, standards revision, organisation milestone), the specific actions the on-call governance engineer takes.
- Write a **procurement-kick-off packet** for each buy recommendation — the technical requirements extracted from the matrix row, the attestation-tier assignment from [chapter 7](../07-vendor-attestation-templates-m-25-22.md), and the handoff to procurement + legal with named contacts.

## How this fits the capstone

This matrix is the single artefact that composes mod-310's work into the project-303 capstone. The buy decisions feed the attestation drill in [exercise-05](exercise-05-vendor-attestation-template-drill.md); the hybrid decisions feed the registry-authority and audit-authority invariants in the project; the build decisions feed the staffing plan that the governance programme ([mod-312](../../mod-312-cross-functional-agent-governance-program)) operationalises.
