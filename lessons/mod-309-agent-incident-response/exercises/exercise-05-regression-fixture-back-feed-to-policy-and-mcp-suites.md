# exercise-05: Regression fixture back-feed to policy and approval-workflow suites

> Companion to [chapter 8 — Regression fixture back-feed to the policy and approval-workflow suites](../08-regression-fixture-back-feed-to-policy-and-mcp-suites.md).

**Estimated effort:** 2 hours

## Objective

Turn the exercise-04 CAP (specifically every CAP item with `blocks_recovery: true`) into permanent, CI-blocking regression fixtures in the policy-regression suite ([mod-303 ch 9](../../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) and the approval-workflow test suite ([mod-304](../../mod-304-tool-use-and-mcp-governance)); demonstrate that the suite catches the exploit on a staged re-attempt; close the lifecycle-registry gate on the relevant CAP items and record the agent's path to unsuspension.

The deliverable is the concrete evidence that the incident cannot land again by the same exploit.

## Scenario

Working from the exercise-04 CAP. At least two CAP items are `blocks_recovery: true`. Your task is to author the fixtures that close each, run them against a current state that reproduces the exploit, apply the fix, re-run to confirm the fixtures pass, and record the chain of PRs and closure receipts.

For this exercise, your policy-regression suite can be stubbed against an OPA / Rego test runner (recommended for simplicity — adapt if the organisation uses Cedar or OpenFGA); the approval-workflow suite can be a lightweight harness simulating the gate from [mod-306 ch 4](../../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md). You do not need production integrations; you need the fixture, the CI gate, and the closure chain.

## Prerequisites

- [Chapter 8](../08-regression-fixture-back-feed-to-policy-and-mcp-suites.md) — the two destination suites, fixture shape and metadata, fixture-authoring process, CI integration, shadow replay, meta-fixtures.
- [Chapter 6](../06-post-mortem-and-cap-back-feed.md) — the CAP shape with `blocks_recovery` and verification method.
- [mod-303 ch 9](../../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) — the policy-regression substrate.
- [mod-304](../../mod-304-tool-use-and-mcp-governance) — the approval-workflow test shape.
- [mod-305 ch 3](../../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md) — the recovery / re-certification flow the lifecycle registry runs.
- The exercise-04 CAP items and the exercise-03 RCA finding.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-05-fixtures/`.

1. **`policy/regression/fix-<slug>.rego`** (or equivalent for Cedar / OpenFGA) — one policy-regression fixture per applicable CAP item. Each fixture:
   - Carries the metadata block required by [chapter 8](../08-regression-fixture-back-feed-to-policy-and-mcp-suites.md) — `fixture_id`, `created_from_incident`, `owasp_mapping`, `kind`, `author`, `created_at`.
   - Defines the test input and expected outcome from the exercise-03 incident scenario.
   - Is deterministic and self-contained (no network dependencies).
2. **`approval-workflow/regression/fix-<slug>.yaml`** — one approval-workflow fixture per applicable CAP item that involves the approval gate. Each fixture:
   - Carries the metadata block.
   - Defines the scenario (agent, tool call, expected gate behaviour).
   - Defines the step-by-step simulation (inject, approve, observe, assert).
3. **`policy/regression/INDEX.md`** and **`approval-workflow/regression/INDEX.md`** — fixture catalogues with one row per fixture, matching the chapter-8 table shape.
4. **`ci/regression.yml`** (or framework equivalent) — a CI workflow file that runs both suites on every PR; fails the check if any fixture fails. Include:
   - The nightly shadow-replay trigger against a "production bundle" stub.
   - A policy-bundle-rollout gate that runs the policy suite before rolling out a new bundle.
5. **`exploit-replay/`** — a staged re-exploit:
   - `pre-fix/` — the scenario files and policy-bundle stub reproducing the exploit as of exercise-03. The regression suite runs here; confirm every new fixture *fails* (the exploit lands). Record the output.
   - `post-fix/` — the same scenario files against the fixed policy bundle. The regression suite runs here; confirm every new fixture *passes*. Record the output.
6. **`closure/`** — CAP closure receipts for every `blocks_recovery: true` item fixed in this exercise. Each receipt matches the chapter-6 CAP item's `verification` block with evidence pointers (fixture commit hash, CI run ID, pre-fix/post-fix evidence).
7. **`lifecycle/unsuspend-request.yaml`** — the lifecycle-registry record that, given the closure receipts, requests the agent's unsuspension from [mod-305 ch 7](../../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md). Record what the lifecycle gate would check and whether it would pass.
8. **`verify/fixture-metadata-schema.json`** — a schema that validates the metadata block on every fixture; `validate.py` runs it over the fixture directory.
9. **`README.md`** — ≤ 500 words covering:
   - Which CAP items you closed with fixtures and which you closed otherwise (if any).
   - The decision for each: policy-suite only, approval-suite only, or both.
   - Any tautology or coverage check you added as meta-fixtures.
   - The remaining `blocks_recovery` CAP items (if any) and what gates them from closure.

## Steps

1. **Reconcile with the CAP.** Pull the exercise-04 CAP. Enumerate every `blocks_recovery: true` item. Decide for each whether a policy fixture, an approval fixture, both, or neither applies.
2. **Draft the policy fixtures.** For each item, write the Rego test (or equivalent). Start from the exercise-03 policy-decision diff: the input is the recorded incident input; the expected outcome is the desired fixed-policy behaviour.
3. **Reproduce the exploit (pre-fix).** Point the suite at the exercise-03 policy bundle (the one in effect at incident time). Confirm each fixture fails — this is important: a fixture that passes on the pre-fix bundle is testing the wrong thing.
4. **Apply the fix.** Produce the policy diff that closes the vulnerability. In practice this is the PR that lands the chapter-8 `fix-policy-ceiling-200-500` rule and similar.
5. **Confirm pass (post-fix).** Point the suite at the fixed bundle. Every fixture should now pass.
6. **Draft the approval-workflow fixtures.** Where the CAP involves approval-gate discipline (cross-modal, cooldown, quorum, cross-check), write the scenario YAML. Drive it through the harness.
7. **Draft the meta-fixtures.** At least one tautology check and one coverage check. The meta-fixture is itself a fixture; catalog it with `kind: meta`.
8. **Wire the CI gate.** Configure your runner so a PR that reverts the fix fails CI explicitly citing the fixture. Simulate this: produce the revert diff, run CI locally, confirm the failure, record the output.
9. **Write the closure receipts.** For each closed CAP item, assemble the verification evidence: fixture commit SHA, pre-fix and post-fix CI output, the specific PR that closed the vulnerability.
10. **Request unsuspension.** Compose the lifecycle-registry unsuspend-request record. It references every closure receipt. The gate's answer (approved / rejected / needs-more-evidence) is itself a signed artefact in the capstone.
11. **Validate.** Run the metadata validator over the fixture directory; iterate until clean.

## Acceptance criteria

- At least one policy-regression fixture per `blocks_recovery: true` CAP item that touches the policy layer.
- At least one approval-workflow fixture per CAP item that touches the approval gate.
- All fixtures include complete metadata; the metadata validator passes.
- Pre-fix evidence demonstrates the fixture *fails* on the exploit bundle; post-fix evidence demonstrates the fixture *passes*.
- At least one meta-fixture (tautology, coverage, or drift) is present.
- CI configuration runs the suite on PR and the nightly shadow replay.
- CAP closure receipts carry concrete evidence (commit SHA, CI run output, fixture ID).
- Lifecycle-registry unsuspend-request is signed and references every closure receipt.

## Stretch goals

- Author the **superseded-fixture record**: assume one of your new fixtures will be superseded in a future quarter when the rule it tests is itself revised. Produce the record shape that preserves history (per chapter 8's "fixtures are not deleted on cleanup").
- Add a **classifier-regression fixture handoff** to the `ai-risk-engineer` peer — a short specification document (not the fixture itself) describing the content-classifier test the guardrail suite should add, derived from the exercise-03 guardrail-effectiveness diff finding.
- Build the **shadow-replay harness** — run every fixture against a nightly snapshot of the "deployed" policy bundle (use the post-fix bundle as a stand-in). Produce the daily shadow-replay receipt format. Demonstrate how the replay catches a scenario where the deployed bundle silently drifts from the fixture suite.
- Author a **public-disclosure summary** of the fixtures suitable for submitting the OWASP Agentic AI taxonomy entry upstream — a short document that names the pattern without revealing organisation-specific detail.

## How this fits the capstone

Exercise-05 closes the loop. The capstone's end-to-end story is only credible if the same exploit cannot re-land — the fixtures here are the concrete evidence. The lifecycle-registry unsuspend-request is the final signal that the governance process worked: the agent was suspended on incident, the CAP was authored and executed, the fixtures landed, CI gates are in place, and the agent can safely return to production. Any CAP item still blocking recovery at the end of exercise-05 is a live obligation the capstone names explicitly as a continuing deliverable.
