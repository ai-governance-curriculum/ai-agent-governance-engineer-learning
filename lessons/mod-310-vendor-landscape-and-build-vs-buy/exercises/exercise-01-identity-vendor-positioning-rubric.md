# exercise-01: Identity vendor positioning rubric

> Companion to [chapter 2 — Identity-side vendor landscape](../02-identity-side-vendor-landscape.md).

**Estimated effort:** 2 hours

## Objective

Author a signed **vendor-positioning record** for three identity-side vendors against the [chapter 2](../02-identity-side-vendor-landscape.md) rubric and the three identity sub-surfaces (provisioning + lifecycle, runtime issuance + delegation, continuous access evaluation + NHI governance). Produce per-vendor cell-level scores grounded in GA documentation, flag every unverifiable claim with a `<!-- needs-research -->` tag, and defend a buy / hybrid / build recommendation per sub-surface.

The output is the exact artefact a procurement reviewer would read before approving an identity-side vendor contract.

## Scenario

Your organisation is a 1,200-employee SaaS company with 90 agents across 7 agent-framework deployments. The current identity stack is Microsoft Entra ID for human identity, with no dedicated non-human-identity governance platform. The agent fleet has grown fast; the AI Council has asked you to recommend whether to add an identity-side vendor for agent governance specifically.

You must evaluate three vendors drawn from the [chapter 2](../02-identity-side-vendor-landscape.md) landscape:

1. **Microsoft Entra Agent ID** (sub-surface 1 + 2 lead).
2. **One non-human-identity governance vendor** — choose one of Veza (now ServiceNow), Astrix Security, Oasis Security, or ConductorOne (sub-surface 1 modifier + sub-surface 3 overlay).
3. **SGNL** (sub-surface 3 overlay).

If you choose to evaluate Okta Agent IQ alongside or instead of Entra, that is permitted — but you must state why in the deliverable README.

## Prerequisites

- [Chapter 1 — Scope and the procurement / legal boundary](../01-scope-and-the-procurement-legal-boundary.md) — the vendor-positioning-record schema, evidence tiers, surface rubric.
- [Chapter 2 — Identity-side vendor landscape](../02-identity-side-vendor-landscape.md) — the three sub-surfaces and the cell-level rubric.
- [mod-302](../../mod-302-non-human-identity-and-oauth-21-for-agents) — the OAuth 2.1 / NHI contract the rubric scores against.
- [mod-305](../../mod-305-agent-lifecycle-governance) — the lifecycle contract the provisioning sub-surface maps to.
- [mod-303 ch 8](../../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) — CAEP for the continuous-evaluation sub-surface.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-01-identity-vendors/`.

1. **`records/vpr-<vendor>-2026-12.yaml`** — one signed vendor-positioning record per vendor, matching the [chapter 1](../01-scope-and-the-procurement-legal-boundary.md) schema. Each record must include:
   - `surface_coverage` entries for each identity sub-surface the vendor covers, with cell-level scores and `evidence_tier` per claim.
   - At least one `evidence_refs` URL per scored cell (a GA-public doc, or an NDA-gated note).
   - A `gap_against_track_contract` list naming the specific [mod-302 / mod-303 / mod-305](../../mod-302-non-human-identity-and-oauth-21-for-agents) primitives the vendor does not cover.
   - An `overall_fit` block with per-sub-surface recommendation.
   - A `signature` block (stub a dev key if KMS not configured; record the key in the README).
2. **`records/baseline-hand-rolled-identity.yaml`** — a vendor-positioning record for the **hand-rolled baseline** (Keycloak / Ory Hydra + the mod-302 claim profile + SCIM provisioning + SSF transmitter) scored on the same rubric. The TCO estimate must be honest (see [chapter 6](../06-build-vs-buy-matrix-authoring.md) — hand-roll is not free).
3. **`RECOMMENDATION.md`** — ≤ 1,000 words covering:
   - Per-sub-surface recommendation (buy / hybrid / build) with the single most load-bearing fact driving each.
   - The surfaces where your organisation's Entra stance makes buying particularly cheap or expensive.
   - The two cells across the three vendors where you were least certain and the specific documentation you would need to raise certainty.
   - If you recommended hybrid: the registry-authority / audit-authority invariants you are preserving (the organisation's agent registry stays authoritative regardless of vendor pick).
4. **`verify/vpr-schema.json`** — a JSON Schema validating the vendor-positioning-record envelope and the required cell-level fields.
5. **`verify/validate.py`** — script validating every record, printing per-field failures. Must reject a record where any cell scores ≥ 2 without a GA-public evidence tier + URL.

## Steps

1. **Read chapter 1 and chapter 2 once, with the hypothetical organisation in mind.** Note which sub-surfaces matter most for a 90-agent Entra-centric organisation.
2. **Enumerate each vendor's public documentation.** Build an evidence table — URL, feature claimed, evidence tier — before you score. Resist the temptation to score from marketing pages.
3. **Fill the cell grid per vendor.** For each sub-surface (1, 2, 3) and each cell (1.a–1.e, 2.a–2.h, 3.a–3.g from [chapter 2](../02-identity-side-vendor-landscape.md)), score 0–3. Attach an `evidence_ref`. Apply the evidence tier as the hard cap.
4. **Flag every unverifiable claim.** Use `<!-- needs-research: ... -->` in the record's `notes`. The CI gate rejects records with more than 20 such tags — the goal is honest scoring, not exhaustive hedging.
5. **Author the hand-rolled baseline.** Cost the engineering build, engineering maintain, on-call, assurance per [chapter 6 axis 4](../06-build-vs-buy-matrix-authoring.md). Score the same cells.
6. **Compute per-sub-surface recommendation.** Walk the [chapter 6](../06-build-vs-buy-matrix-authoring.md) decision tree for each sub-surface. Write the recommendation into the `overall_fit` block.
7. **Sign each record** with a dev key documented in the README.
8. **Validate.** Run the validator. Fix any rejected record.
9. **Self-review.** For each sub-surface where you recommended buy, write one sentence on the single thing you would check 90 days post-contract to confirm the recommendation.

## Acceptance criteria

- Three vendor records + one hand-rolled-baseline record, all passing the schema validator.
- Every cell scored ≥ 2 cites a GA-public evidence URL.
- Every cell carries an evidence-tier label.
- `gap_against_track_contract` is populated with specific [mod-302 / mod-305](../../mod-302-non-human-identity-and-oauth-21-for-agents) primitive names, not generic hand-waving.
- `overall_fit` has one of `buy | hybrid | build` per sub-surface with a named rationale.
- Hand-rolled baseline costs non-zero engineering and on-call effort.
- `RECOMMENDATION.md` reaches a defensible composite stance and names the two least-certain cells.

## Stretch goals

- Author a **refresh-trigger plan** per vendor — what vendor announcements would force an out-of-cycle refresh before the standard 90-day cadence.
- For whichever NHI-governance vendor you chose, write a **conflict-with-Entra** analysis: which capabilities would overlap with Entra Agent ID's native surface and how you would de-duplicate (which product is authoritative for which entity attribute).
- Add a **composite-cost table** combining the three vendor subscriptions with the integration engineering, and compare against the hand-rolled baseline over a 3-year horizon.
- Produce a **PoC plan** for the top-recommended vendor — the specific test cases, the agent entities to enrol, the measurements to capture, that would raise your lowest-certainty cell score to a defensible 2 or 3.

## How this fits the capstone

This exercise produces the identity-side input to the per-surface matrix authored in [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md). The vendor-positioning records you sign here become rows in the chapter-6 matrix and feed the attestation-tier assignment in [exercise-05](exercise-05-vendor-attestation-template-drill.md). A weak record here propagates downstream; the schema validator is tight so downstream exercises inherit clean inputs.
