# exercise-02: Policy-plane vendor positioning rubric

> Companion to [chapter 3 — Policy-plane vendor landscape](../03-policy-plane-vendor-landscape.md).

**Estimated effort:** 2 hours

## Objective

Author a signed vendor-positioning record for three policy-plane vendors against the [chapter 3](../03-policy-plane-vendor-landscape.md) rubric and the four policy sub-surfaces (authoring + bundle lifecycle, PDP runtime, ReBAC / graph, continuous authorisation). Produce a hand-rolled OPA / Cedar / OpenFGA baseline scored on the same rubric. Defend buy / hybrid / build per sub-surface.

The output is the artefact a procurement reviewer reads before approving a policy-plane vendor contract; it must also survive a design-review conversation with a platform engineer who thinks "we already have OPA" is a complete argument.

## Scenario

Your organisation is a 2,000-employee fintech with 120 agents in production across 4 agent frameworks. The current authorisation stack is a hand-rolled OPA deployment with ~400 Rego policies and a policy-regression test suite per [mod-303 ch 9](../../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md). AWS is the primary cloud. The CTO has asked whether to continue hand-rolling or to adopt a commercial policy-plane overlay.

You must evaluate three vendors:

1. **Styra DAS** (sub-surface 1 + 2 lead, OPA-native).
2. **Permit.io** (multi-back-end overlay).
3. **AWS Verified Permissions** (managed Cedar).

If you want to evaluate a managed-OpenFGA path (Auth0 FGA / Authzed) alongside, that's permitted — document the choice in the README.

## Prerequisites

- [Chapter 1 — Scope and the procurement / legal boundary](../01-scope-and-the-procurement-legal-boundary.md).
- [Chapter 3 — Policy-plane vendor landscape](../03-policy-plane-vendor-landscape.md).
- [mod-303](../../mod-303-authorization-and-policy-as-code-for-agents) — specifically [ch 2 (Rego)](../../mod-303-authorization-and-policy-as-code-for-agents), [ch 4 (ReBAC / OpenFGA)](../../mod-303-authorization-and-policy-as-code-for-agents), [ch 6 (PDP / PEP)](../../mod-303-authorization-and-policy-as-code-for-agents), [ch 8 (CAEP)](../../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md), [ch 9 (regression)](../../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-02-policy-vendors/`.

1. **`records/vpr-<vendor>-2026-12.yaml`** — one signed vendor-positioning record per vendor, matching the [chapter 1](../01-scope-and-the-procurement-legal-boundary.md) schema, with cell-level scores against the four sub-surfaces from [chapter 3](../03-policy-plane-vendor-landscape.md).
2. **`records/baseline-hand-rolled-authz.yaml`** — vendor-positioning record for the hand-rolled OPA / Cedar / OpenFGA baseline. Credit the organisation's existing 400-Rego-policy investment but score honestly against cell_1.e (impact analysis) and cell_4.a (CAEP receiver) — these are rarely free in a hand-rolled stack.
3. **`decision/pdp-exit-cost-analysis.md`** — ≤ 500 words on the specific exit cost for each vendor:
   - What policy-authoring artefacts leave the vendor cleanly (Rego files, Cedar files, OpenFGA tuples).
   - What authoring artefacts leave the vendor with lossy translation (vendor DSL → OSS engine, decision-log schema).
   - The engineer-months to exit each vendor after a 2-year engagement, including policy-port and audit-replay cost.
4. **`decision/RECOMMENDATION.md`** — ≤ 1,000 words with a per-sub-surface recommendation, the shadow-pipeline question (whether the organisation can author its own impact analysis on top of OPA), and the specific feature-GA deltas that would flip the decision at the next refresh.
5. **`verify/vpr-schema.json`** and **`verify/validate.py`** — reused from [exercise-01](exercise-01-identity-vendor-positioning-rubric.md) or extended with policy-plane-specific cross-field checks (e.g., a record scoring ≥ 2 on cell_1.e must either cite a shipped impact-analysis feature or name the hand-rolled shadow-pipeline capability).

## Steps

1. **Enumerate each vendor's public documentation.** Pull the Styra DAS, Permit.io, AWS Verified Permissions documentation URLs and build an evidence table before scoring.
2. **Fill cell grids per vendor** against the four sub-surfaces from [chapter 3](../03-policy-plane-vendor-landscape.md).
3. **Author the hand-rolled baseline** credit-fairly: the organisation already runs OPA + 400 Rego policies — score baseline cells accordingly but include the maintenance / on-call / standards-evolution cost.
4. **Walk the decision tree** from [chapter 6](../06-build-vs-buy-matrix-authoring.md) per sub-surface.
5. **Analyse exit cost** — specifically for Permit.io (does the multi-back-end abstraction survive an exit?) and AWS Verified Permissions (does Cedar portability hold if we leave AWS?).
6. **Sign, validate, self-review.**

## Acceptance criteria

- Three vendor records + hand-rolled baseline, all passing the schema validator.
- Every cell scored ≥ 2 carries a GA-public evidence URL.
- `records/baseline-hand-rolled-authz.yaml` includes a non-zero engineering-maintain hours per quarter.
- `pdp-exit-cost-analysis.md` names engineer-months per vendor with a defensible breakdown.
- `RECOMMENDATION.md` is explicit — buy / hybrid / build per sub-surface, with the single load-bearing fact per recommendation.

## Stretch goals

- Author a **minimal shadow-pipeline design** (≤ 300 words) — how the organisation could ship Styra-shape impact analysis against its existing OPA deployment using the decision log alone, and the specific feature of OPA / Rego the design requires.
- Produce a **cross-vendor policy-portability test** — pick one Rego policy that enforces an agent-specific decision (tier-based deny, scope narrow), translate it to Cedar and to an OpenFGA tuple set, and report which semantics translate cleanly and which drop.
- Score the **integration-cost delta** of Permit.io's multi-back-end claim on your organisation specifically — if you already write Rego natively, how much of Permit.io's added value is wasted on authoring abstraction you do not need, versus the decision-log and release-management value you do.

## How this fits the capstone

The policy-plane records from this exercise feed the per-surface matrix in [exercise-04](exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md) and the attestation-tier assignment in [exercise-05](exercise-05-vendor-attestation-template-drill.md). The exit-cost analysis is a load-bearing artefact for the matrix's lock-in axis.
