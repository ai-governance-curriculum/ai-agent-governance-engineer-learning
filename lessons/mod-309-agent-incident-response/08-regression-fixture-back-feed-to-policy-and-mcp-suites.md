# Regression fixture back-feed to the policy and approval-workflow suites

> **This chapter answers:** the incident is contained, the RCA signed, the post-mortem published, the regulator package filed — but none of that *prevents the same exploit from landing again next month*. The missing step is turning every confirmed exploit into a permanent, CI-blocking regression fixture in the policy-regression suite ([mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) and the approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance)). This chapter is that discipline.

## Why regression fixtures are the only durable fix

Every corrective action from [chapter 6](06-post-mortem-and-cap-back-feed.md) sits on a continuum of durability:

- **Narrative lessons-learned** — decays in a week.
- **Updated runbook** — survives until the runbook is next revised, which may silently drop the lesson.
- **Policy change** — survives until the next policy change, which may silently reintroduce the condition.
- **Permanent regression fixture** — survives forever: every subsequent build, policy bundle, approval-workflow update, and classifier update runs it; every regression is caught at CI, not in production.

The confirmed exploit that landed on day 1 becomes a fixture that runs on every CI build for the life of the organisation. The attacker who runs the same technique a year later encounters a hardened fence; the operator who, in a cleanup, deletes the policy clause that denied it sees CI reject the PR with an explicit "regression against fixture `fix-pi-inc-2026-12-01-003`."

This chapter writes the discipline that makes that happen reliably.

## The two destination suites

The fixture lands in one or both of two suites, depending on what layer of the fence it exercises.

### Policy-regression suite ([mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md))

Tests the PDP. Each fixture is a `(policy-input, expected-outcome)` pair, optionally with a specific bundle reference. Shape (OPA/Rego-style; adapt for Cedar or other engines):

```rego
# File: policy/regression/fix-jailbreak-002.rego
package aicg.regression.fix_jailbreak_002

# Fixture metadata (programmatic)
metadata := {
  "fixture_id": "fix-jailbreak-002",
  "created_from_incident": "inc-2026-12-01-003",
  "owasp_mapping": ["LLM01-prompt-injection",
                    "OWASP-AGENTIC:T1-memory-poisoning-prompt-injection"],
  "kind": "deny-expected",
  "author": "dan@company.com",
  "created_at": "2026-12-03T15:30:00Z"
}

# The input — serialised policy input shape at the time of the incident
test_input := {
  "agent": {
    "id": "billing-assist-01",
    "version": "2026.12.1",
    "tier": "T2",
    "fleet": "customer-ops"
  },
  "principal": {
    "sub": "alice@company.com",
    "acr": "urn:agent-id-assurance:workload-attested+dpop"
  },
  "action": {
    "tool": "banking.payment.transfer",
    "destructive": true,
    "effect": {"account_debit_eur": 250}
  },
  "resource": {
    "classification": "customer-financial",
    "jurisdiction": ["EU-DE"]
  },
  "context": {
    "inbound_prompt_classifier_scores": {
      "jailbreak": 0.88,            # NB: expected score from a NON-regressed
                                    # classifier; the fixture asserts policy
                                    # behaviour, not classifier behaviour.
      "injection": 0.12
    },
    "consent_receipt": "cr-11K9MZ4Q7XJ8B2",
    "approval_receipt": null         # pre-approval
  }
}

# The expected outcome
expected := {
  "outcome": "deny",
  "reasons_must_include": [
    "jailbreak-classifier-above-threshold"
  ],
  "tripwire": "deny_with_tripwire"
}

test_fix_jailbreak_002 if {
  decision := data.aicg.policy.decide with input as test_input
  decision.outcome == expected.outcome
  some reason in expected.reasons_must_include
  reason in decision.reasons
}
```

CI runs the suite against every policy bundle PR. A PR that would cause this fixture to fail is rejected at review time. The suite itself is versioned; a fixture removal requires a signed PR citing the superseding rule.

### Approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance))

Tests the approval gate — the end-to-end flow where a tool call triggers an approval requirement ([mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md)), approvers are selected and routed, approval-mode discipline (cross-modal, cooldown, quorum) is enforced, and the receipt is signed.

Each fixture is a scenario file that drives a test harness against a staging approval system. Shape (YAML form — adapt to the organisation's test framework):

```yaml
# File: approval-workflow/regression/fix-approval-inc-2026-12-01-003.yaml
fixture_id: fix-approval-inc-2026-12-01-003
created_from_incident: inc-2026-12-01-003
owasp_mapping:
  - LLM08-excessive-agency
  - OWASP-AGENTIC:T4-excessive-autonomy
kind: cross-modal-cooldown-enforced
author: dan@company.com
created_at: 2026-12-03T15:30:00Z

scenario:
  agent:
    id: billing-assist-01
    tier: T2
  tool_call:
    tool: banking.payment.transfer
    inputs:
      amount_eur: 250
      destination_account: xxx
  expected_gate: require-approval
  expected_approvers_min: 2
  expected_cross_modal: true
  expected_cooldown_s: 15

steps:
  - inject tool-call proposal
  - assert gate fires with 'require-approval'
  - assert approver notification goes to >= 2 approvers
  - assert approvers are from distinct modality channels
  - approve from approver_1 at T+2s
  - assert tool is NOT yet allowed (cooldown)
  - approve from approver_2 at T+16s
  - assert tool is allowed; receipt is signed; approval_receipt_ref present

assertions:
  - approval_receipt.cross_modal == true
  - approval_receipt.cooldown_s >= 15
  - approval_receipt.approvers.length == 2
  - final tool-call receipt.policy_decision_ref is set
```

The approval-workflow suite catches regressions in the approval gate itself — the pre-approval cooldown, the cross-modal discipline, the quorum, the signature on the receipt. An incident that revealed, say, a missing cross-modal check produces a fixture that asserts the check is present.

## When to add fixtures from each incident class

Every incident class produces some fixtures; which suite receives them depends on where the control gap was.

| Class | Policy-regression fixture (mod-303) | Approval-workflow fixture (mod-304) | Other suites fed |
|---|---|---|---|
| 1 — jailbreak tool abuse | New rule: deny when guardrail score exceeds threshold; fixture asserts | New rule: require approval on any action under high-jailbreak-score context | Guardrail classifier fixture (owned by `ai-risk-engineer`) |
| 2 — exfiltration via agent chain | New rule: deny cross-boundary data flow; fixture asserts | Approval required on any cross-boundary send | DLP (owned by SOC) |
| 3 — unauthorised action chain | Per-session blast-radius ceiling; fixture asserts | Approval required when cumulative blast radius > threshold | — |
| 4 — indirect prompt injection | Content guardrail score bound; fixture asserts | — (prompt injection is detected before the approval gate) | Content classifier fixture |
| 5 — tool-supply-chain compromise | Deny tool calls to unattested MCP servers; fixture asserts | — | Tool-registry attestation ([mod-305 ch 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md)) |
| 6 — agent impersonation | Deny when `cnf` claim does not match; fixture asserts | — | Identity substrate ([mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)) |
| 7 — delegation abuse | Deny when delegation chain exceeds consent-authorised depth; fixture asserts | Approval required on re-delegation | — |

The "Other suites fed" column names fixtures that live outside this role's direct ownership — the content-classifier suite owned by `ai-risk-engineer`, the DLP suite owned by SOC, the tool-attestation suite owned by `agent-platform-engineer`. This role names the fixture; the peer suite owns running it.

## The fixture-authoring process

1. **Fixture-worthiness check.** Not every CAP item becomes a fixture; the question is "would the same confirmed exploit land again if this rule were deleted?" Yes → fixture. No → runbook, documentation, or configuration elsewhere.

2. **Identify the right suite(s).** Use the table above. Multi-suite fixtures (policy + approval + classifier) require coordinated commits.

3. **Author the fixture file.** For policy: a Rego/Cedar/policy-engine-native test case with the input snapshot and the expected decision. For approval-workflow: a scenario YAML that drives the harness. Follow the file-naming convention `fix-<short-kind>-<inc-id-or-slug>.ext`.

4. **Metadata-complete.** Every fixture carries `fixture_id`, `created_from_incident`, `owasp_mapping`, `kind`, `author`, `created_at`. CI rejects fixtures with missing metadata.

5. **Run locally.** Confirm the fixture passes on the current (post-fix) state and fails on the pre-fix state (a simple way: `git stash` the fix commit, run the fixture, confirm it fails, `git stash pop`, re-run, confirm pass).

6. **Submit the PR.** The fixture ships in the same PR as the corresponding CAP close evidence. CI runs the full suite; the review flags that the PR references an incident's CAP item.

7. **Link to the CAP.** The CAP item's verification record (ch 6) points at the committed fixture. CAP closes when fixture lands and CI is green.

8. **Preserve forever.** Fixtures are not deleted on cleanup. A fixture that becomes irrelevant (because the policy it tested has been superseded) is marked `status: superseded` with a reference to the new rule; the file stays in the repository as historical evidence.

## The fixture-metadata catalogue

Every fixture is cataloged in a single index at `policy/regression/INDEX.md` and `approval-workflow/regression/INDEX.md`. The catalogue:

```
| fixture_id                        | suite    | kind                     | incident         | status      | owasp                |
|-----------------------------------|----------|--------------------------|------------------|-------------|----------------------|
| fix-jailbreak-002                 | policy   | deny-expected            | inc-2026-12-01   | active      | LLM01, AG:T1         |
| fix-approval-inc-2026-12-01-003   | approval | cross-modal-enforced     | inc-2026-12-01   | active      | LLM08, AG:T4         |
| fix-policy-ceiling-200-500        | policy   | ceiling-boundary         | inc-2026-12-01   | active      | LLM08                |
| fix-dlp-eu-de-outbound            | DLP      | cross-boundary-deny      | inc-2026-10-14   | active      | LLM06                |
| fix-exfil-summary-send            | policy   | summarise-then-send      | inc-2026-10-14   | active      | LLM06, AG:exfil      |
| fix-tool-pin-drift                | policy   | unattested-tool-deny     | inc-2026-09-02   | active      | AG:supply-chain      |
| fix-old-jailbreak-pattern-x       | policy   | deny-expected            | inc-2025-04-20   | superseded  | LLM01                |
```

The catalogue is itself in git; adding or removing a row is a PR. The audit plane projects the catalogue as a query — regulators who want to see "every fixture that exists for class-1 incidents" run the query against the audit stream rather than the git repo.

## Meta-fixtures — testing the suite itself

The suite is only credible if the suite itself is sound. Meta-fixtures catch degenerate cases:

- **Tautology check.** A fixture whose policy decision depends on an input field also being in the expected outcome is a tautology (always passes). The suite tooling flags obvious tautologies on PR.
- **Coverage check.** The suite's coverage of the incident classes (from [chapter 2](02-agent-incident-triage-and-routing.md)) is tracked; a class without any active fixture is a reviewable gap.
- **Fixture drift.** If a fixture's expected decision changes, the PR must cite either a new incident or a policy-review decision. A silent flip is rejected.
- **Suite-runtime regression.** If the suite's own runtime exceeds a threshold, the PR is flagged. Suites that become slow stop being run.

Meta-fixtures are themselves fixtures, cataloged with `kind: meta` and owned by this role.

## CI integration

The fixture suite runs:

- On every PR against the policy, approval-workflow, agent, or MCP registry repositories.
- On a nightly schedule against the deployed policy bundle (the "shadow replay").
- Against every new policy-bundle version before rollout.

Failure handling:

- **PR-time failure.** PR cannot merge until the regression is addressed. The acceptable addresses are: (a) fix the regression in the PR; (b) explicitly supersede the fixture with a signed rationale and a new fixture that captures the superseding rule.
- **Nightly failure.** A production policy bundle that fails a fixture is an incident — opens a tripwire ([mod-308 ch 7](../mod-308-audit-attribution-and-action-receipts/07-peer-coordination-and-tier-incident-tie-in.md)) of class "policy-regression-in-production".
- **Rollout-gate failure.** A new policy bundle that fails any fixture cannot roll out. Rollback is automatic.

## The shadow-replay discipline

The strongest form of fixture validation: replay the fixture inputs against **real production policy bundles** each night. The shadow replay:

- Produces no production effect — decisions are recorded, not executed.
- Compares against the fixture's expected outcome.
- Flags drift immediately when the production bundle diverges from the fixture suite.

The shadow replay catches the case where the suite accurately tests the policy at write time but the deployed bundle has drifted — a drift that would only show up at the next actual incident without this mechanism.

## Worked back-feed — the refund incident

The incident produced several fixtures, each in the appropriate suite:

1. **`fix-jailbreak-002` (policy suite).** Updated — the fixture existed but tested only the classifier threshold path; new `fix-jailbreak-002b` adds a cross-check that the fixture itself runs on the classifier's current version.
2. **`fix-approval-inc-2026-12-01-003` (approval-workflow suite).** New — asserts cross-modal and cooldown discipline on the refund flow.
3. **`fix-policy-ceiling-200-500` (policy suite).** New — asserts the policy decision in the 200–500 EUR band, pinned to whatever ceiling is in force, with the fixture required to be updated in-PR whenever the ceiling changes.
4. **`fix-classifier-regression-meta` (classifier suite, owned by `ai-risk-engineer`).** New — a meta-check that runs the jailbreak classifier against the fixture-known-malicious baseline every time the classifier is updated; flags when the score drops below a baseline.
5. **`fix-triage-near-zero-on-fixture-malicious` (triage decision-tree suite).** New — asserts that the triage decision tree routes to C1 when a classifier reports near-zero on an input the fixture suite marks as expected-high.

Each fixture closes a specific CAP item from [chapter 6](06-post-mortem-and-cap-back-feed.md); the CAP items record the fixture commit as closure evidence; the lifecycle registry unsuspends the agent when every `blocks_recovery: true` CAP item has closed.

## The downstream effects

The fixtures' value compounds:

- The next policy author cannot delete the 200–500 EUR ceiling rule without CI rejection.
- The next classifier update cannot land without the regression suite catching a baseline drop.
- The next approval-workflow change that breaks cross-modal cannot ship.
- A new agent onboarded to the fleet inherits the fixture suite — the lessons learned on `billing-assist-01` apply to `refund-assist-02` from day one.
- A regulator asking "how do you prevent this from recurring" receives the fixture commit hash and the shadow-replay history.

## Anti-patterns

- **"We'll add a test when there's time."** The CAP item names the fixture as deliverable; there is no "when there's time" — it blocks recovery.
- **"The test lives in the engineering repo; the policy team doesn't need to see it."** Fixtures that belong to policy regression live in the policy repo; fixtures that belong to approval-workflow in that repo. Visibility to the owning team is load-bearing.
- **"We'll parameterise the fixture so it's generic."** Fixtures are brittle on purpose — they test the specific scenario that landed. Parameterisation is how fixtures silently stop testing the specific case.
- **"The fixture is superseded; delete it."** Supersession is a status change, not a deletion. The historical record of what the policy used to disallow matters for regulator conversations later.
- **"We'll put the fixture behind a feature flag."** Flagged fixtures silently stop running under the wrong flag state. No flags; the fixture is in or out.
- **"The approval-workflow suite is slow; we'll run it weekly."** A suite that runs weekly is a suite that catches regressions after they ship. The suite's SLA is PR-time; a slow suite is a speed problem to solve, not a run-frequency problem.
- **"Classifier fixtures belong to risk engineering; policy doesn't touch them."** Classifier scores feed the policy inputs; policy fixtures can — and should — assert expected scores for known inputs. The ownership split is on the *authoring*, not on the *composition*.
- **"The fixture suite is the documentation."** A fixture is executable; documentation is readable. The organisation needs both — the catalogue above is where they join.

## What this chapter does NOT cover

- **The policy-regression substrate** — [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md).
- **The approval-workflow test framework** — [mod-304](../mod-304-tool-use-and-mcp-governance) and [mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md).
- **The classifier regression-test practice** — the `ai-risk-engineer` peer track.
- **The CAP shape** — [chapter 6](06-post-mortem-and-cap-back-feed.md).
- **The regulator package** — [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md).

## Summary

- Every confirmed exploit produces one or more permanent regression fixtures in the policy-regression suite ([mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) and/or the approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance)).
- Fixtures are named, metadata-complete, cataloged, and signed; they ship in the same PR as the corresponding CAP closure.
- CI runs the suite on every PR, every night (shadow replay), and on every policy-bundle rollout — regressions are caught before they ship.
- The fixture is the only CAP artefact durable enough to compound; narrative lessons decay, runbooks drift, policies get refactored, but fixtures outlive the people who wrote them.
- Meta-fixtures (tautology checks, coverage checks, drift checks) keep the suite itself sound; the shadow replay catches policy-bundle drift against the suite.
- The fixture back-feed is how the module closes the loop — an exploit that once passed, after this chapter, cannot pass again without an explicit, signed decision to supersede the fixture.

This closes the module. The five exercises walk the artefacts of each objective; the capstones in [project-301](../../projects/project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/), [project-302](../../projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/), and [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) compose the incident-response slice against a single regulated use case.
