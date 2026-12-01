# exercise-03: AI governance platform honesty-check matrix

> Companion to [chapter 4 — AI-governance platforms honesty check](../04-ai-governance-platform-honesty-check.md).

**Estimated effort:** 2 hours

## Objective

Produce a signed **honesty-check matrix** for three AI-governance platforms from the [chapter 4](../04-ai-governance-platform-honesty-check.md) landscape, binning every marketing claim they make about agent coverage into the five evidence bins (shipped-and-documented / shipped-but-undocumented / preview / integration-adjacent / marketing-overreach). For each platform, map the shipped-and-documented claims onto the seven control-plane surfaces from [chapter 1](../01-scope-and-the-procurement-legal-boundary.md). Defend a per-platform surface-4 / 5 / 6-docs / 7-regulator-package scoring and expose any cross-surface overclaim.

The output is the artefact a governance council reads before committing to an AI-governance platform; the discipline here is specifically about separating what the vendor ships from what the vendor says.

## Scenario

Your organisation is a 1,500-employee health-insurance company with 70 agents in production. You already run ServiceNow for ITSM and CMDB; you do not yet run an AI-governance platform. The regulatory environment includes HIPAA, state-level insurance AI regulation (such as the NAIC Model Bulletin on AI in Insurance), and — for your European subsidiary — EU AI Act high-risk obligations.

Evaluate three platforms from the [chapter 4](../04-ai-governance-platform-honesty-check.md) list:

1. **ServiceNow AI Control Tower** (natural CMDB fit).
2. **Credo AI** (strong AI-specific crosswalks).
3. **Monitaur** (regulated-industry focus — relevant to insurance).

If your organisation's sector pulls different vendors to the top (financial services → Monitaur / ModelOp; EU regulated → Enzai; enterprise IBM shop → IBM watsonx.governance; healthcare → ModelOp / Holistic AI), swap in the sector-aligned vendor and document the choice in the README.

## Prerequisites

- [Chapter 1 — Scope and the procurement / legal boundary](../01-scope-and-the-procurement-legal-boundary.md) — specifically the evidence-tier discipline.
- [Chapter 4 — AI-governance platforms honesty check](../04-ai-governance-platform-honesty-check.md) — the five evidence bins.
- [mod-305](../../mod-305-agent-lifecycle-governance) — the lifecycle contract surface 4 maps to.
- [mod-307](../../mod-307-agent-risk-classification-and-deployment-tiering) — tiering primitives platforms sometimes bundle.
- [mod-311](../../mod-311-regulatory-mapping-for-agents) (even if not yet published at time of exercise) — the regulatory crosswalk the platforms claim.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-03-ai-gov-platforms/`.

1. **`matrices/<vendor>-honesty-check.md`** — one per platform. Each must include:
   - A **claims table** — every claim the vendor makes about agent coverage, source URL / document, and the evidence bin.
   - A **surface-mapping table** — for each shipped-and-documented claim, which of the seven surfaces from [chapter 1](../01-scope-and-the-procurement-legal-boundary.md) it maps to; claims that span multiple surfaces are listed on each.
   - A **crosswalk-currency check** — for any claim that "the platform maps to EU AI Act / NIST AI RMF / ISO 42001", the date the vendor's crosswalk was last refreshed and the specific regulation / revision it maps to.
   - A **marketing-overreach callout list** — the claims scored 0 and why.
2. **`matrices/baseline-in-house-grc.md`** — the hand-rolled baseline in the same shape: what the organisation already has in ServiceNow + a bespoke spreadsheet + a document repo. Scored honestly — including the maintenance cost of keeping the crosswalk current on EU AI Act implementing acts.
3. **`decision/RECOMMENDATION.md`** — ≤ 1,000 words:
   - Per-platform surface 4 / 5 / 6-docs / 7-regulator-package score with a single load-bearing fact per score.
   - The cross-surface overclaim you found that is most likely to mislead the governance council (e.g., "full agent governance" claims on surfaces 1-3).
   - Your recommendation (buy one, hybrid two, build) with rationale.
   - The specific regulatory crosswalk gap you expect to still own regardless of vendor (see [mod-311](../../mod-311-regulatory-mapping-for-agents)).
4. **`verify/honesty-check-schema.json`** and **`verify/validate.py`** — enforce:
   - Every claim has an evidence-bin field.
   - Every surface-mapping entry cites the specific sub-surface or sub-component (not just "surface 4").
   - Every crosswalk claim carries a last-refreshed date; absent date → bin at most "shipped-but-undocumented".

## Steps

1. **Harvest every agent-coverage claim** from each platform's website, pitch deck (if provided), and current GA docs. Build the raw claim list before scoring.
2. **Bin each claim** against the chapter-4 five-bin taxonomy. A claim without a current doc URL cannot be scored higher than "shipped-but-undocumented".
3. **Map shipped-and-documented claims** onto the seven surfaces. Watch for claims that cross surfaces — the chapter-4 chapter's observation is that AI-gov platforms shine on surfaces 4 / 5 / 6-docs / 7-regulator-package and overreach on 1 / 2 / 3 / 6-runtime.
4. **Check crosswalk currency.** EU AI Act implementing acts have been actively published through 2025–2026; a 2024 crosswalk is old news. Date each crosswalk.
5. **Call out marketing overreach** — not to disparage the vendor but to make sure the governance council reads the record honestly.
6. **Score surfaces 4 / 5 / 6-docs / 7-regulator-package per platform** on the [chapter 1](../01-scope-and-the-procurement-legal-boundary.md) 0–3 scale. Any claim on surfaces 1 / 2 / 3 / 6-runtime is scored against the respective per-vendor rubrics from [chapters 2 / 3 / 5](../02-identity-side-vendor-landscape.md).
7. **Write the recommendation.** The recommendation is per surface, not per vendor; a single vendor may win surface 4 and lose surface 7.
8. **Sign, validate, self-review.**

## Acceptance criteria

- Three vendor matrices + one baseline, all passing the schema validator.
- Every claim is binned with a documented reason for its bin.
- Every surface-mapping is specific (which sub-surface / sub-component).
- Every crosswalk claim carries a refresh date.
- `RECOMMENDATION.md` names at least one marketing-overreach callout and its implication for the governance council.
- The recommendation is per surface, not per vendor; no "pick one vendor for everything".

## Stretch goals

- Author a **crosswalk-maintenance plan** — if the organisation buys a platform, how will you audit the vendor's crosswalk-refresh cadence against EU AI Act / NIST AI RMF revisions? What is the organisation's own back-up crosswalk in the event the vendor's is stale?
- Produce a **model-entity-vs-agent-entity gap analysis** — for whichever platform you scored highest, where its model-registry entity schema falls short of the agent-registry schema from [mod-305 ch 2](../../mod-305-agent-lifecycle-governance). Specifically: delegation chain, tool fence, tier, scope narrowing, deadman state.
- Build a **regulatory-mapping dashboard mock-up** — a one-page visualisation showing per-regulation (EU AI Act, NIST AI RMF, ISO 42001, HIPAA, NAIC) which cells the platform claims to cover and the organisation's gap-to-production confidence per cell.

## How this fits the capstone

This exercise produces the surface-4 / 5 / 6-docs / 7-regulator-package input to the matrix in [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md). The honesty-check discipline — binning before scoring — is the single most important habit this module teaches; apply it to every subsequent vendor engagement.
