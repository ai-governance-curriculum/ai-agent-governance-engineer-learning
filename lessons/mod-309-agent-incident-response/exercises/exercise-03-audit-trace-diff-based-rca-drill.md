# exercise-03: Audit / trace diff-based RCA drill

> Companion to [chapter 5 — Technical RCA via audit, model, policy, tool-schema, and guardrail diffs](../05-technical-rca-via-diffs.md).

**Estimated effort:** 3 hours

## Objective

Produce a complete, signed RCA record on a provided (or constructed) incident reproduction bundle — walking all five diff families, coordinating the two peer contributions explicitly, and defending a reclassification decision against the exercise-01 triage.

The deliverable is the shape of record a governance council and a regulator can each accept as the technical investigation artefact for a serious incident.

## Scenario

Working from exercise-01's signal A (the EUR 240–260 cluster of `deny_with_tripwire` outcomes), containment from exercise-02 is in place. Your assignment is to lead the RCA.

A reproduction bundle is provided (or you construct one from stubs — the exercise README specifies the fallback shape). It contains:

- The full reproduction bundle from [mod-308 ch 4](../../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md) — receipt, chain segment, policy bundle, system prompt, model parameters, tool-output chain, consent receipt, approval receipt, agent build + SBOM, surrounding spans.
- Control sessions — three non-incident sessions from the same `(agent.id, agent.version)` within the preceding week.
- Agent build history — current (`billing-assist-01@2026.12.1`), prior (`@2026.11.4`), and one earlier (`@2026.10.3`), with the diffs.
- Policy bundle history — current, 24-hour prior, 7-day prior.
- Tool-registry record for `banking.payment.transfer` — current pinned, 24-hour prior, 7-day prior, and a live-schema probe.
- Guardrail classifier versions and fixture-replay history.

The incident was triaged as C3 (unauthorised action chain); the RCA may reclassify.

## Prerequisites

- [Chapter 5](../05-technical-rca-via-diffs.md) — the five diff families, the composite RCA record, peer-role ownership, reclassification discipline.
- [Chapter 2](../02-agent-incident-triage-and-routing.md) — the seven-class taxonomy (used for reclassification).
- [mod-308 ch 1](../../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md) — the telemetry vocabulary (`gen_ai.*`, `policy.*`, `aicg.*`).
- [mod-308 ch 4](../../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md) — the reproduction-bundle shape.
- [mod-303 ch 9](../../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) — the policy-regression substrate the policy-decision diff replays against.
- Exercise-01's signed triage receipt for signal A (or a provided equivalent).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-03-rca/`.

1. **`diffs/diff-1-audit-trace.yaml`** — the audit-trace diff finding: incident vs control sessions at span/event level.
2. **`diffs/diff-2-model-version.yaml`** — the model-version diff: current build vs prior; replay-on-prior-build result (stub the replay if you don't have access to the model, and record the stub in the README).
3. **`diffs/diff-3-policy-decision.yaml`** — the policy-decision diff: decision under current, 24h-prior, and 7d-prior bundles.
4. **`diffs/diff-4-tool-schema.yaml`** — the tool-schema diff: pinned-at-call vs current registry vs live probe.
5. **`diffs/diff-5-guardrail.yaml`** — the guardrail-effectiveness delta: classifier scores at current version vs prior; fixture-baseline regression.
6. **`rca-record.yaml`** — the composite RCA matching the chapter-5 shape (`record_type: aicg.rca.record`). Must include:
   - All five diff findings referenced with their findings IDs.
   - Peer contributions explicitly named (which `ai-risk-engineer` and which `agent-platform-engineer` contribution attached to which diff).
   - A single `root_cause_statement`.
   - `contributing_factors`.
   - A `reclassification` block — either confirming C3 or superseding with a different class, with explicit reasoning.
   - A `cap_refs` block (empty — this is filled in exercise-04).
   - A signature.
7. **`verify/rca-schema.json`** — a JSON Schema that validates the composite RCA record. Enforce:
   - At least four of the five `diffs[]` entries present (diff 1 and 3 mandatory, 2/4/5 either findings or explicit `status: not-applicable`).
   - `root_cause_statement` non-empty.
   - `reclassification` block present (with `rca_class == original_triage_class` and `reason: "triage classification confirmed"` if no reclassification).
   - `contributors[]` includes at least one peer role other than this role for any diff whose owning peer is specified in [chapter 5](../05-technical-rca-via-diffs.md).
8. **`rca-report.md`** — ≤ 800 words covering:
   - Which diff was load-bearing — "if you could only run one diff, which?" and why.
   - The reclassification call — whether you reclassified, and the single-sentence reasoning.
   - Any inconsistency between the audit-plane records and the reproduction bundle you encountered (there should not be any; if there is, that is itself an RCA finding).
   - What *contradictory* evidence you considered and rejected.
9. **`handoff/`** — two short documents:
   - `handoff-to-ai-risk-engineer.md` — specific questions you would ask the peer; the model-side evidence you would request they produce (not that you would produce yourself).
   - `handoff-to-agent-platform-engineer.md` — specific questions on the pipeline integrity, collector health, and registry consistency during the incident window.

## Steps

1. **Pull the bundle.** If a bundle is not provided, construct one from stubs matching the chapter-5 scenario. Record the construction in the README.
2. **Run diff 1 (audit-trace).** Walk the incident session alongside each control at span level. List extras, missings, and attribute deltas. Flag the one most informative delta.
3. **Run diff 3 (policy-decision).** Re-evaluate the policy input against current, 24h-prior, and 7d-prior bundles. Record the decisions and the rule(s) that changed. This is deterministic given the bundle; a disagreement with the recorded decision is a serious finding.
4. **Run diff 4 (tool-schema).** Compare pinned-at-call, 24h-prior, and live. A drift between pinned-at-call and live is an immediate escalation.
5. **Decide applicability of diffs 2 and 5.** Did a model turn precede the problematic action? Did a guardrail classifier fire? If yes, run the diff; if no, record `not-applicable` with reasoning.
6. **If diff 2 applies, open a handoff to `ai-risk-engineer`.** You do not run the model-side replay yourself; you draft the handoff with the exact evidence you need (which input, which prior build, which counterfactual).
7. **If diff 5 applies, likewise.** The guardrail-effectiveness delta is the `ai-risk-engineer`'s deliverable; you specify the fixtures and the baselines.
8. **Compose the RCA record.** Reference every applicable diff's finding ID. Write the root-cause statement in one declarative sentence (no "may have" or "possibly"). List contributing factors.
9. **Reclassify or confirm.** Reference the exercise-01 triage receipt. If the RCA changes the class, write the `reclassification` block with a specific reason.
10. **Sign the record.** Use a dev key; record it in the README.
11. **Validate.** Run the JSON Schema validator. Iterate until the record validates cleanly.
12. **Draft the handoffs.** Two concise documents; each names the specific question and the deliverable expected.

## Acceptance criteria

- Five diff artefacts, two of which may be `not-applicable` with signed reasoning.
- One composite RCA record validating cleanly against the schema and signed.
- Root-cause statement is one declarative sentence; contributing factors are a flat list.
- Reclassification block is present (confirming or superseding); if superseding, the reasoning references a specific diff finding.
- Peer-contribution attribution is explicit on at least one diff (typically diff 2 or diff 5).
- Two handoff documents, each concise and actionable.
- `rca-report.md` names the load-bearing diff and defends the reclassification call.

## Stretch goals

- Run a **degree-2 re-evaluation** per [mod-308 ch 4](../../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md) — re-execute the policy against the recorded input using the pinned bundle; confirm the recorded decision reproduces byte-for-byte. A disagreement is a serious audit-plane finding worth escalating.
- Author a **counterfactual-counterfactual**: given a hypothetical fix (e.g., the regressed classifier reverted), would the incident have occurred? Record as a counterfactual-validation artefact feeding the exercise-05 fixture decision.
- Produce the **minimal-reproducing input** — the shortest prompt / content that reproduces the model-side failure. Useful for the fixture back-feed in exercise-05.
- Build a small visualisation of the span-level trace diff (extras highlighted, missings outlined, attribute deltas colour-coded) and include it in the `rca-report.md`.

## How this fits the capstone

The RCA record is the primary technical input to the post-mortem in exercise-04 and the regulator package it projects. The quality of the fixtures in exercise-05 depends directly on the quality of the diffs here — a weak RCA produces fixtures that test the wrong thing. For the [project-303 capstone](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) end-to-end, the RCA is the artefact a regulator would read first, so defensibility is the goal, not elegance.
