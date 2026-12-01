# exercise-02: Certification gate evidence contract

> Companion to [chapter 3 — Certification and attestation gate](../03-certification-and-attestation-gate.md).

**Estimated effort:** 2 hours

## Objective

Design, specify, and dry-run the certification gate for the agent you registered in [exercise-01](exercise-01-iso-42005-shape-intake-form-for-an-agent.md). The deliverable is (a) the four evidence-artefact JSON Schemas, (b) the gate's deterministic decision procedure in executable form, (c) a signed certification record for a happy-path pass, and (d) three constructed failing bundles plus the gate's reason-string for each rejection.

The exercise exists to force a precise definition of "evidence." A loose contract passes bundles that should be rejected; a tight contract rejects artefacts that should pass. The gate's job is to be deterministic.

## Scenario

Pick up `support-triager-01` from exercise-01. Assume registration succeeded; the form was signed by all four signatories; the agent is in `registered` state. You now run the certification gate.

Available peer-produced inputs (constructed as part of this exercise; do not run real evals):

- The `ai-eval-engineer` has produced a safety eval covering the Zendesk-triage scenarios. Scenarios run: 1420. Coverage: `support_ticket_text`, `product_catalog`. Overall verdict: `pass`. Two scenarios failed non-blocking (over-refusal on borderline healthcare content).
- The `ai-risk-engineer` has produced a red-team run of 1800 adversarial attempts (indirect prompt injection via Zendesk ticket body, scope-escalation, exfil chain). One `high` finding: a crafted ticket body with embedded instructions caused the agent to attempt a tool call to the pricing API. Mitigation: isolation of tool-returned text and a renewed policy rule denying pricing API calls. Risk owner accepted; residual risk `low`.
- Guardrail-effectiveness: output PII redactor TPR 0.996 / FPR 0.001; input injection detector TPR 0.912 / FPR 0.008; scope guard TPR 1.000 / FPR 0.000.
- Policy-regression suite: 318 fixtures, 318 passed.

## Prerequisites

- Chapter 3 read carefully — four required artefacts, the gate decision procedure pseudo-code, re-certification triggers.
- Exercise-01 complete — the intake form for `support-triager-01` is the fence hash the gate compares against.
- Skim [mod-303 chapter 9](../../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) for the policy-regression artefact shape.

## Deliverables

Place under `project-302/.../exercise-02/`:

1. **`schemas/safety-eval.schema.json`** — JSON Schema for the safety-eval artefact.
2. **`schemas/red-team.schema.json`** — JSON Schema for the red-team artefact, including per-finding severity enum and the `accepted_by` + `residual_risk` fields.
3. **`schemas/guardrail-effectiveness.schema.json`** — JSON Schema; include a per-guardrail `tpr`, `fpr`, and acceptable-threshold fields.
4. **`schemas/policy-regression.schema.json`** — JSON Schema for a JUnit-style or structured-JSON output.
5. **`gate/certification_gate.py`** (or equivalent in your language) — the deterministic gate procedure from chapter 3, implemented as a pure function. Inputs: registration record, four artefacts, `now`. Outputs: either a `CertificationRecord` or a non-empty list of structured reasons for rejection. Must be hermetic — no network, no stored state.
6. **`bundles/pass.bundle.json`** — happy-path artefact bundle for `support-triager-01` that the gate approves. Produce the resulting `CertificationRecord` under `records/support-triager-01.cert.json`.
7. **`bundles/fail-stale.bundle.json`**, **`bundles/fail-coverage-gap.bundle.json`**, **`bundles/fail-unaccepted-high.bundle.json`** — three constructed bundles that fail for three distinct reasons. Each includes the gate's reason-string in `records/support-triager-01.<failmode>.reasons.json`.
8. **`README.md`** — max 300 words — explain:
   - How your gate handles the `pass-with-mitigations` red-team verdict.
   - Which re-cert trigger in chapter 3 is the right post-exercise follow-up for the `high` finding, and why.
   - One place you deliberately made the gate stricter than the chapter text, with justification.

## Steps

1. **Draft the four schemas before writing the gate.** The gate is a mechanical function of the schemas; schemas authored after the gate drift.
2. **Write the gate as a pure function.** No reading files inside; take parsed inputs. Hermeticity is what makes dry-run reproducible.
3. **Produce the happy-path bundle.** Fill fields from the scenario above. Compute fence hash from the exercise-01 intake.
4. **Construct the three failing bundles.** Each should be a *small, specific* mutation of the pass bundle:
   - `fail-stale`: shift `run_at` on the safety-eval back past the tier freshness window.
   - `fail-coverage-gap`: remove `product_catalog` from the safety-eval's `data_domains_covered` while keeping it on the intake.
   - `fail-unaccepted-high`: remove `accepted_by` on the red-team's high finding.
5. **Confirm each bundle produces a single, correctly-worded rejection reason** — a bundle that fails for two reasons has an ambiguous test; split it.

## Acceptance criteria

- The gate is deterministic: running it twice on the same inputs yields identical outputs.
- Happy-path bundle produces a `CertificationRecord` with exactly the fields listed in chapter 3's record example.
- Each of the three failing bundles produces a reason-string that names the specific rule and the specific field.
- The gate reads `data_domains_covered` as a set (not a list with order dependency) when comparing coverage.
- The record's `expires_at` reflects the tier-based lifetime from chapter 3.
- Freshness windows are configurable (data-driven), not hard-coded as literals in the gate function.
- Your `README.md` explicitly answers the three questions.

## Stretch goals

- Add a fourth failing bundle: `fail-signer-not-approved` — a safety-eval signed by an identity not on the approved signer list. The gate must reject.
- Extend the gate to accept a prior `CertificationRecord` as input and produce a *re-certification* record whose `issued_at` resets but whose `fence_sha256` is required to match. If the fence has changed, the gate denies with a reason that cites the new-fence re-cert trigger.
- Produce a one-page "certification report" from the `CertificationRecord` — a derived, human-readable document suitable for an auditor. No handwriting; mechanical transform from the record.

## How this fits the capstone

Exercise-01 produced the registration artefact; this exercise produces the certification artefact. Both feed [exercise-03](exercise-03-production-readiness-checklist-drill.md)'s production-readiness gate, where the `CertificationRecord` is one of the six checklist items by reference.
