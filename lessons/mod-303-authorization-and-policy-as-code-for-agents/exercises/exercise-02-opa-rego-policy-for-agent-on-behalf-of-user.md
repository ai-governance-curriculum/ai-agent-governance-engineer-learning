# exercise-02: OPA / Rego policy for an agent acting on behalf of a user

**Estimated effort:** 3 hours

## Objective

Author a runnable **OPA / Rego policy bundle** that decides *"this agent, acting on behalf of this user, on this resource, for this purpose, in this session, under this tier"* against the chapter-2 canonical input contract. Prove it passes a must-allow and must-deny corpus you author yourself. The bundle should be the first draft of what you would hand to `agent-platform-engineer` in chapter 10's handoff.

## Prerequisites

- Chapter 02 — *The PDP / PEP split for the agent authorization plane*.
- Chapter 03 — *OPA and Rego policies for the composite agent principal*.
- [OPA installed](https://www.openpolicyagent.org/docs/latest/#1-download-opa) locally (`opa version` ≥ 0.70).

## Problem statement

Author the policy bundle `customer-ops` serving the `UnderwritingAgent` fleet from exercise-01 (Fleet B). The fleet's one supported action is:

- `underwriting:write_decision` — write an underwriting decision on an applicant.

Policy requirements (from the risk owner's sign-off, which you treat as given):

1. The acting agent's `agent.name` must be `underwriting-agent`.
2. The caller (`user.sub` at the front of the chain) must have role `underwriter` **and** be in the applicant's region (`user.attrs.region == resource.attrs.region`).
3. The agent's tier must satisfy `agent.tier <= required_tier[action]` where `data.customer_ops.tiers.underwriting_write_decision = 2`.
4. The delegation chain must be well-formed — first hop is the user, last hop is the agent, every intermediate hop is in the user's `may_act` list.
5. The scope / RAR must cover the action — if RAR is present, there must be an `mcp_action` entry with `actions ⊇ ["underwriting:write_decision"]` and `resources ⊇ [applicant_id]`.
6. If the resource's `applicant.pii_exposure_score > 75`, the session must have `acr >= webauthn` and `auth_time` fresh within 300 seconds — otherwise return an obligation `step_up_required` with `acr = "urn:myorg:mfa:webauthn"` and `within = 300`.
7. If the resource's `applicant.region` is in `data.customer_ops.sanctioned_regions`, deny unconditionally with reason `sanctioned_region`.
8. In `context.incident_mode == true`, deny all writes regardless.

## Requirements

Deliver a directory `customer-ops/` with the following structure.

```
customer-ops/
  manifest.json
  policies/
    main.rego
    delegation.rego
    scope.rego
    tier.rego
    helpers/
      stepup.rego
      incident.rego
    actions/
      underwriting.rego
  data/
    tiers.json
    may_act.json
    sanctioned_regions.json
  tests/
    rego/
      main_test.rego
      delegation_test.rego
      underwriting_test.rego
    golden/
      must_allow.jsonl      (≥ 6 cases)
      must_deny.jsonl       (≥ 10 cases, one per requirement that denies)
  README.md                  (how to build, test, and evaluate the bundle)
```

### Policy-authoring requirements

- `decision` at the root `customer_ops.main` package is a **complete rule** with a default-deny.
- Allow is **conjunctive** with cross-cutting invariants (delegation, scope, tier, incident-mode, sanctions).
- **Explicit deny with reason** for known deny classes: delegation failure, sanctions, scope mismatch, incident mode.
- Obligations are first-class: at least `step_up_required` and `audit_attribute`.
- Use `opa check --strict`. No warnings.
- No `http.send`. No evaluation-time PIP calls. All data is in `data/`.

### Test-authoring requirements

- Unit tests cover every rule in `delegation.rego`, `scope.rego`, `underwriting.rego` — one positive and one negative test minimum per rule.
- Golden corpora have at least six must-allow entries and ten must-deny entries, each with a `name`, `input`, and `expect` (with `allow`, `reason_contains` or `obligations_contain`).
- Every requirement (1–8 above) is represented by at least one must-deny entry.
- All tests pass with `opa test --strict -v tests/rego/`.
- A `make test` or `./run_tests.sh` target evaluates the golden corpora and reports pass/fail per entry.

### README

- How to build the bundle (`opa build`).
- How to run unit tests.
- How to evaluate the bundle against the golden corpora.
- One example `opa eval` invocation for a must-allow and a must-deny case.

## Starter guidance

- Start with the skeleton in chapter 3. Do not reinvent the package layout.
- Use `import future.keywords.in`, `.if`, `.every` throughout — Rego's new keyword forms are clearer than the older implicit syntax.
- Write the golden corpora **first**, then write the policy to satisfy them. This is TDD for policies.
- For requirement 6 (step-up obligation), the policy returns **`allow: false` with an obligation**, not an allow. The PEP's job is to translate the obligation into an RFC 9470 challenge; this chapter's test simply asserts the obligation is present.
- For requirement 8 (incident mode), do not hard-code the flag — put it in `data/incident_mode.json` or `context.incident_mode` on the input, so the regression suite can test both states without rebuilding the bundle.

## Acceptance criteria

- `opa check --strict policies/` emits no errors or warnings.
- `opa test --coverage --threshold 90 tests/rego/` passes with ≥ 90% coverage.
- Every golden-corpus entry evaluates to the expected decision.
- Every one of the eight requirements is testable and tested.
- `make test` (or equivalent) is one command and exits zero on success.
- The README contains working commands; a reviewer following it from scratch gets the suite running.

## Stretch goals

- **Partial evaluation.** Use `opa eval --partial` to produce a residual policy for a fixed `agent.name = "underwriting-agent"` principal; demonstrate the residual bundle is smaller and faster.
- **Policy diffing.** Author a second bundle `customer-ops-candidate/` that tightens the `pii_exposure_score` threshold from 75 to 60. Run both bundles against the same golden corpora and report which entries flipped. This is the on-ramp to chapter 9 and exercise 06's replay harness.
- **Cedar parallel.** Port the same policy into Cedar and compare line count, evaluation time (microbenchmark against 10,000 requests), and schema-check errors found. This is the on-ramp to exercise 03.
- **Fuzzer.** Write a small input fuzzer that varies `principal.chain` length and shape; assert that `delegation.chain_is_valid` never crashes and never allows a shape that violates the chapter-3 invariants.
