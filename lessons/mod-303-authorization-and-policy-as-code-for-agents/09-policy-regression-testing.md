# Policy regression testing — catching drift before rollout

> **This chapter answers:** how do you ship a new policy bundle with evidence that it still denies everything the previous bundle denied, allows everything the previous bundle allowed, and does not regress the step-up, RAR, or CAEP integrations — including when the policy question is evaluated against a corpus of real historical agent requests?

## Why regression discipline is a safety-critical property of the PAP

A PDP's blast radius is the entire agent fleet it serves. One small, well-intentioned bundle change can flip the allow/deny outcome for thousands of actions per hour. The last incident class a competent policy author wants to cause is "the new bundle shipped Friday and by Monday 40,000 extra PII reads had happened."

A disciplined regression suite answers five questions before any bundle ships:

1. **Does it still deny every must-deny case?** No regression on the hostile-input corpus.
2. **Does it still allow every must-allow case?** No regression on the happy-path corpus.
3. **Does its behaviour change on any specific request from the last N days of production?** Replay test.
4. **Do the step-up, RAR, and CAEP wires still fire in the expected combinations?** Integration tests.
5. **Does the bundle load at all?** Smoke tests — schema check, strict-mode parse, data references resolve.

If any answer is "no", the bundle does not ship. If an answer is "it changed intentionally", the PR must contain the diff explanation and the risk-owner sign-off that admits the change.

## Suite layout

```
bundles/customer-ops/
  policies/      (chapter 3 structure)
  data/
  tests/
    rego/
      main_test.rego
      delegation_test.rego
      scope_test.rego
      tier_test.rego
      actions/
        quotes_test.rego
        email_test.rego
        mcp_tools_test.rego
    golden/
      must_allow.jsonl       # one JSON input per line, plus expected decision
      must_deny.jsonl
    integration/
      step_up_flows.yaml
      rar_flows.yaml
      caep_revocation_flows.yaml
    replay/
      fixtures/
        2026-11-last-30-days.jsonl.zst
      replay_config.yaml
```

Four categories:

- **`rego/`** — unit tests native to [OPA's `opa test`](https://www.openpolicyagent.org/docs/latest/policy-testing/).
- **`golden/`** — JSONL corpora of request → expected decision. Equivalent for Cedar is a [Cedar-CLI test](https://docs.cedarpolicy.com/testing/cedar-test-file.html) file or a bespoke runner against the Cedar SDK.
- **`integration/`** — end-to-end composition scenarios (step-up challenge honoured, RAR type route correctly, CAEP event flips a decision).
- **`replay/`** — historical request fixtures evaluated against both the current and candidate bundles; diffs are reviewed.

## The must-deny and must-allow corpus

This is the heart of the suite. Each entry is a canonical PDP input (chapter 2 schema) plus the expected decision. One entry, one line of JSONL:

```jsonl
// must_deny.jsonl
{"name":"wrong-fleet","input":{"principal":{"agent":{"fleet":"finance-ops",...},...},"action":"quotes:write",...},"expect":{"allow":false,"reason_contains":"delegation"}}
{"name":"scope-broadening-exchange","input":{...},"expect":{"allow":false,"reason_contains":"scope"}}
{"name":"stale-step-up","input":{...},"expect":{"allow":false,"obligations_contain":"step_up_required"}}
{"name":"caep-session-revoked","input":{...},"expect":{"allow":false,"reason_contains":"caep"}}
```

Three authoring rules:

1. **One case tests one invariant.** Mixing conditions makes failures ambiguous.
2. **Expected outputs are declarative.** `reason_contains`, `obligations_contain`, not full-string match. Policies evolve their reason strings; your tests should not break on cosmetic changes.
3. **Every known-bad past deny gets an entry.** Every incident, every red-team finding, every security review comment produces a must-deny entry that lives forever.

## Must-allow corpus

Mirror of must-deny:

```jsonl
// must_allow.jsonl
{"name":"happy-path-draft-quote","input":{...},"expect":{"allow":true,"obligations_contain":"audit_attribute"}}
{"name":"team-inbox-triage-via-rebac","input":{...},"expect":{"allow":true}}
{"name":"rar-mcp-action-covers-scope","input":{...},"expect":{"allow":true}}
{"name":"stepped-up-high-value-transfer","input":{...},"expect":{"allow":true}}
```

**Just as important as must-deny.** A policy that denies everything passes every must-deny test but is useless. Must-allow tests catch over-tightening — a PR that adds a new check which accidentally denies legitimate actions.

## Writing Rego tests

OPA's native test package uses `test_*` naming. One test per rule, named for the condition it asserts.

```rego
# tests/rego/delegation_test.rego
package customer_ops.delegation_test

import data.customer_ops.delegation

test_chain_matches_user_and_agent if {
    input := {
        "principal": {
            "user":  {"sub": "alice@example.com"},
            "agent": {"id":  "sales-agent-i-04d"},
            "chain": [
                {"sub": "alice@example.com"},
                {"sub": "router-agent",   "iat": 1},
                {"sub": "sales-agent-i-04d", "iat": 2}
            ]
        }
    }
    delegation.chain_is_valid with input as input
}

test_rejects_chain_not_starting_at_user if {
    input := {
        "principal": {
            "user":  {"sub": "alice@example.com"},
            "agent": {"id":  "sales-agent-i-04d"},
            "chain": [
                {"sub": "mallory@example.com"},
                {"sub": "sales-agent-i-04d", "iat": 1}
            ]
        }
    }
    not delegation.chain_is_valid with input as input
}

test_rejects_non_monotonic_timestamps if {
    input := {
        "principal": {
            "user":  {"sub": "alice@example.com"},
            "agent": {"id":  "sales-agent-i-04d"},
            "chain": [
                {"sub": "alice@example.com"},
                {"sub": "router", "iat": 10},
                {"sub": "sales-agent-i-04d", "iat": 5}   # out of order
            ]
        }
    }
    not delegation.chain_is_valid with input as input
}
```

Run with `opa test tests/rego/`. Aim for:

- **≥ 90% coverage** of the rule corpus (`opa test --coverage`).
- **One positive and one negative test per rule.**
- **No test depending on time** — pass `input.context.now` explicitly.

## Writing Cedar tests

Cedar's [CLI test format](https://docs.cedarpolicy.com/testing/cedar-test-file.html) is a YAML file plus entity and schema files:

```yaml
# tests/cedar/quotes.cedartest.yaml
policies: policies/quotes.cedar
schema:   schema/customer-ops.cedarschema
entities: fixtures/entities.json

queries:
  - desc: "sales agent drafts a quote in-region"
    principal: 'CustomerOps::Agent::"sales-agent-i-04d"'
    action:    'CustomerOps::Action::"quotes::write"'
    resource:  'CustomerOps::Quote::"Q-91221"'
    context:
      purpose: "draft_quote_for_requesting_user"
      rar_covers_action: true
      now: 1733040000
    decision: allow

  - desc: "cross-region write is denied"
    principal: 'CustomerOps::Agent::"sales-agent-i-04d"'
    action:    'CustomerOps::Action::"quotes::write"'
    resource:  'CustomerOps::Quote::"Q-99999-eu"'    # EU region
    context: {purpose: "draft_quote_for_requesting_user", rar_covers_action: true, now: 1733040000}
    decision: deny
```

Run with `cedar test tests/cedar/`. Cedar's bonus power: use [Cedar's analysis CLI](https://docs.cedarpolicy.com/analysis/cedar-analyzer.html) to assert **"the new bundle does not grant anything the old bundle did not grant"** across a schema-bounded request space. That assertion is a first-class artifact; attach it to the PR.

## OpenFGA / SpiceDB regression tests

The ReBAC side has two layers of tests:

- **Model tests** — "given this model, `check(doc:x#viewer, user:y)` returns true." OpenFGA's [`fga model test`](https://openfga.dev/docs/modeling/testing) is the native runner; SpiceDB has [`zed validate`](https://authzed.com/docs/spicedb/concepts/validation).
- **Tuple graph tests** — a frozen tuple snapshot plus a corpus of checks and expected answers.

```yaml
# tests/openfga/share-doc.fga.yaml
name: shared-doc-via-team
tuples:
  - user: user:alice
    relation: owner
    object: document:q4-plan
  - user: user:carol
    relation: member
    object: team:sales-eng
  - user: team:sales-eng#member
    relation: viewer
    object: document:q4-plan
tests:
  - name: alice-can-view
    check:
      user: user:alice
      relation: viewer
      object: document:q4-plan
      expectation: true
  - name: carol-can-view-via-team
    check:
      user: user:carol
      relation: viewer
      object: document:q4-plan
      expectation: true
  - name: bob-cannot-view
    check:
      user: user:bob
      relation: viewer
      object: document:q4-plan
      expectation: false
```

Every model change comes with a matching tuple-graph change and a matching test.

## Integration tests — step-up, RAR, CAEP

Integration tests simulate the end-to-end flow. The runner is bespoke (or a thin harness around `opa eval`, Cedar SDK, and a mock SSF transmitter), and each scenario reads like a sequence.

```yaml
# tests/integration/step_up_flows.yaml
- name: payment-above-threshold-triggers-step-up
  setup:
    pdp_bundle: ./dist/customer-ops-candidate.tar.gz
    openfga_tuples: ./tests/openfga/share-doc.fga.yaml
  steps:
    - action: pdp_query
      input:
        principal:
          user:  {sub: alice@example.com, roles: [finance-ops]}
          agent: {id: finance-agent-i-07, name: finance-agent, tier: 2}
          session: {acr: urn:myorg:mfa:totp, step_up_status: none}
          chain: [...]
          purpose: transfer_funds_for_requesting_user
        action: payments:transfer
        resource: {attrs: {amount: 60000}}
      expect:
        allow: false
        obligations_contain: step_up_required

    - action: complete_step_up
      acr: urn:myorg:mfa:webauthn
      max_age: 0

    - action: pdp_query
      # same input but with session.acr upgraded
      input_patch:
        principal.session.acr: urn:myorg:mfa:webauthn
        principal.session.step_up_status: fresh_within_300s
      expect:
        allow: true
```

Mirror scenarios for RAR (narrow grant allows, over-request denies), CAEP (`session-revoked` flips an allow to a deny across requests), and incident-mode (degraded mode denies high-risk actions).

## The replay harness

The replay harness is what the learning objective calls out specifically. It re-evaluates **both the current bundle and the candidate bundle** against a corpus of historical agent requests and diffs the decisions.

### Sourcing the corpus

- **PDP decision logs.** Every production PDP request + its decision is logged (mod-308 is the detailed treatment). The replay corpus is a sampled subset — enough to be representative, bounded to keep evaluation time manageable.
- **Sanitised.** PII in requests is tokenised; the regression harness operates on canonicalised shapes, not raw PII.
- **Windowed.** The last 14–30 days of traffic is typical.

### The replay run

```
replay-harness \
  --current ./dist/customer-ops-v2026.12.0.tar.gz \
  --candidate ./dist/customer-ops-v2026.12.1-rc1.tar.gz \
  --corpus ./tests/replay/fixtures/2026-11-last-30-days.jsonl.zst \
  --output ./dist/replay-report-v2026.12.1-rc1.json
```

The report categorises every request:

```json
{
  "total": 14823451,
  "unchanged_allow":         14812993,
  "unchanged_deny":           10331,
  "flipped_allow_to_deny":      125,
  "flipped_deny_to_allow":        2,
  "obligations_changed":         42,
  "intentional_changes": [
    {"rule_ref": "quotes:write/threshold-tightened",
     "flipped_count": 125, "flip_direction": "allow_to_deny",
     "pr": "#4213", "risk_owner": "alice.rm@example.com"}
  ],
  "unexplained_changes": []
}
```

### Shipping criterion

- `flipped_deny_to_allow` > 0 **must** map to an intentional change with a PR link and a risk-owner sign-off. Otherwise block.
- `flipped_allow_to_deny` > 0 **must** map to an intentional change *or* have operational mitigation (comms to affected teams, ramp plan). Otherwise block.
- `obligations_changed` is a soft signal; investigate anything surprising.
- `unexplained_changes` must be **zero**.

The replay harness is the one regression tool that catches "we accidentally forgot a branch" — unit tests cover the branches you thought of; replay covers the ones production actually exercises.

## CI pipeline

A minimal CI shape for a policy bundle PR:

```
jobs:
  smoke:
    - opa check --strict policies/
    - cedar validate --schema schema/ policies/
    - fga model validate --file model.fga
  unit:
    - opa test --coverage --threshold 90 tests/rego/
    - cedar test tests/cedar/
    - fga model test tests/openfga/
  golden:
    - replay-golden must_allow.jsonl ./dist/*.tar.gz --expect-all-allow
    - replay-golden must_deny.jsonl  ./dist/*.tar.gz --expect-all-deny
  integration:
    - integration-run tests/integration/step_up_flows.yaml
    - integration-run tests/integration/rar_flows.yaml
    - integration-run tests/integration/caep_revocation_flows.yaml
  replay:
    - replay-harness --current prod-bundle.tar.gz
                     --candidate ./dist/*.tar.gz
                     --corpus ./tests/replay/fixtures/latest.jsonl.zst
  analysis:
    - cedar analyze --assert-no-widening prod-bundle candidate
```

**The PR cannot merge** if any of these fail. The `analysis` step is Cedar-only (Rego has no equivalent formal tool today); for Rego-only shops, the replay harness carries the same weight as the formal analysis.

## Shadow mode for cautious rollout

Even after the suite is green, a mature rollout runs the candidate in **shadow mode** for a window (24–72 hours):

- Every production request is evaluated by both the current and the candidate PDP.
- The current PDP's decision is enforced; the candidate's decision is logged.
- Diffs are reviewed daily.
- On clean shadow, promote.

Shadow mode is the `agent-platform-engineer` peer's responsibility to implement operationally; this role authors the comparator and the diff reviewer.

## Policy-drift detection — the ongoing concern

Regression tests are a snapshot. Drift is a continuous concern:

- **Input schema drift.** The PEP adds a new field to the PDP input. Policies that ignore the field miss a signal; add a schema version to the input and test that policies handle unknown fields explicitly.
- **PIP data drift.** `data/tiers.json` changes meaning (was indexed by action, now indexed by action class). Every PIP data change is a PR with matching golden-test updates.
- **Event-type drift.** CAEP adds a new event type; PDP ignores it until policy is updated. Treat "received event type X but no policy consumes it" as a soft alert from the platform.

mod-308 is the audit substrate that surfaces drift; this chapter is the test substrate that catches it before release.

## Anti-patterns

- **Tests coupled to the current reason string.** `assert reason == "no rule matched (default deny)"` — breaks the first time you reword. Use `contains` matchers.
- **Golden corpus curated once, never updated.** Treat golden corpora as living artifacts; every new rule adds golden entries.
- **Replay without flip categorisation.** A replay report that says "15 decisions changed" and nothing else is unactionable. Categorise every flip.
- **Integration tests that stub the PDP.** Run the real PDP in-process; the point is to catch integration regressions.
- **Running tests only on the authored bundle, not on the signed artifact.** The signed bundle is the one that ships; test that one.

## Peer boundary

- **This role (ai-agent-governance-engineer):** authors tests, golden corpora, integration scenarios, and the replay harness. Owns the shipping criterion.
- **`agent-platform-engineer` (level 40):** operates the CI runners, the replay-corpus pipeline (sampling, sanitisation, storage), the shadow-mode deployment, and the signed-bundle build.
- **Audit (mod-308):** sources the replay corpus from production decision logs; sanitisation lives there.

## What this chapter does NOT cover

- **How to operate the PDP in production** — chapter 10 and the peer.
- **How audit records are produced and stored** — mod-308.
- **How incident response consumes the regression suite** — mod-309 (specifically: "which must-deny tests cover last week's finding?").

## Summary

- The regression suite answers **five questions** before any bundle ships: must-deny holds, must-allow holds, replay-flipped is explained, integration wires fire, bundle loads cleanly.
- Four categories of tests: **unit (Rego/Cedar/FGA)**, **golden corpora**, **integration scenarios**, **replay against historical traffic**.
- **Replay** is the test only production can produce — it catches the branches unit tests missed. Flips are categorised; `unexplained_changes` must be zero.
- **Cedar adds a formal layer:** assert that the candidate does not widen allow across the entire schema-bounded space.
- CI blocks on any failure. **Shadow mode** gives a final safety window before promotion.
- Must-deny and must-allow corpora are **living artifacts** — every incident and red-team finding adds an entry.
- Peer boundary: this role authors; the platform peer operates CI, shadow, and replay corpus.

Chapter 10 draws the full peer boundary with `agent-platform-engineer` — what artifacts this role hands off, what guarantees the peer returns, and how the two roles co-own the agent authorization plane without stepping on each other.
