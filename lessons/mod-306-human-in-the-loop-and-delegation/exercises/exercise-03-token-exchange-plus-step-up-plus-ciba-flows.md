# exercise-03: Token Exchange + Step-Up + CIBA — pick, compose, prove

> Companion to [chapter 3 — Token Exchange, Step-Up, and CIBA](../03-token-exchange-plus-step-up-plus-ciba-flows.md).

**Estimated effort:** 2 hours

## Objective

For each of four concrete approval scenarios, choose the right protocol (or combination), write the end-to-end wire-level flow, produce the per-action consent receipt that results, and encode the decision tree as OPA/Rego policy so a new scenario can be matched against the decision tree mechanically.

The emphasis is on the *decision* — you must justify why a given protocol is appropriate for each scenario, not just show that it works.

## Scenarios

For each of the following, produce (a) a protocol choice with justification, (b) a step-by-step wire-level flow, and (c) the resulting per-action consent receipt.

- **Scenario 1 (sync in-session, class-level step-up).** `billing-assist-01` is operating in Carol's browser Slack-plugin. Carol is at her desk. The agent proposes a refund of €150 (under the delegation ceiling, auto-executable) that will call Stripe. Stripe's policy requires `acr=urn:aicg:silver` for refund calls. Carol's upstream session carries `acr=urn:aicg:bronze`.
- **Scenario 2 (out-of-band interactive, per-action).** `billing-assist-01` is operating from a scheduled batch job at 03:00 UTC. It needs to propose a €2,500 refund for Carol's account. Carol is asleep but has a registered mobile authenticator. The refund must land before the ACH cut-off at 08:00 UTC.
- **Scenario 3 (long-running, multi-approver).** `billing-assist-01` proposes a €50,000 refund (a vendor overpayment correction). The gate's approver pool is risk-director + governance-reviewer. Both approvers are in different time zones; the action can wait up to 24 hours. Both approvers have mobile authenticators.
- **Scenario 4 (deny-by-construction).** `billing-assist-01` proposes a refund for a user who elected Article 22 opt-out two weeks ago. The scenario must end with the action blocked and the user *not* receiving any push notification about it.

## Prerequisites

- Chapter 3 of this module — the decision tree, the `acr` catalogue, the CIBA `binding_message` discipline.
- [RFC 8693 — OAuth 2.0 Token Exchange](https://datatracker.ietf.org/doc/rfc8693/) — the `act` claim and the subject/actor token request parameters.
- [RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol](https://datatracker.ietf.org/doc/rfc9470/) — the `WWW-Authenticate` header shape and `acr_values` / `max_age` parameters.
- [OpenID CIBA Core 1.0](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) — the backchannel auth request and Ping response.
- [mod-303 chapter 7](../../mod-303-authorization-and-policy-as-code-for-agents/07-just-in-time-step-up-authentication.md) for the `acr` policy enforcement at resource servers.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-03-flows/`:

1. **`scenarios/`** — one subdirectory per scenario (`scenario-1/`, `scenario-2/`, `scenario-3/`, `scenario-4/`), each containing:
   - `flow.md` — the wire-level sequence diagram (in text form, numbered steps). Include HTTP request/response fragments where protocol-specific headers matter (Step-Up `WWW-Authenticate`, CIBA `binding_message`, token-exchange `subject_token` / `actor_token`).
   - `receipt.json` — the resulting per-action consent receipt matching the schema from [exercise-02](exercise-02-consent-capture-architecture-with-receipts.md). For scenario 4, the "receipt" is a policy-deny record, not a consent receipt.
   - `rationale.md` — a 200-word justification of why this protocol combination fits.
2. **`policies/protocol-selection.rego`** — the OPA/Rego policy that encodes the decision tree from chapter 3. Given an action, an agent, and a user context (channel, enrolled devices, deadline), the policy returns the protocol combination to invoke. Include `deny` rules for the unsupported cases (unreachable user with no wait budget; Article 22 opt-out subject).
3. **`tests/`** — test inputs that run the policy against all four scenarios and three additional edge cases of your choice. Each edge case tests one specific branch of the decision tree (e.g., sync in-session but no mobile authenticator; out-of-band but not enrolled; user at AAL3 session but requested AAL2 scope).
4. **`README.md`** — a 300-word discussion of:
   - Which scenario(s) would fail if your AS did not support CIBA. (Hint: 2, 3, 4.)
   - How the `act` claim threads through all three successful scenarios.
   - How scenario 4's user is prevented from receiving even a *notification* that an attempt was made on their account.

## Steps

1. **For each scenario, walk the decision tree** (chapter 3). Identify the leaf node you end at. Validate your choice against the constraints stated in the scenario (channel, enrolment, deadline).
2. **Draft the wire flow.** Use the specific protocol fields — `WWW-Authenticate: Bearer error="insufficient_user_authentication"`, CIBA's `binding_message`, token-exchange's `subject_token_type` and `actor_token_type` URIs. Use valid URI values from the RFCs.
3. **Generate the receipt.** Use the schema from exercise-02. Verify that all fields a verifier would check are populated.
4. **Codify the decision tree in Rego.** Start with the four scenarios. Add the edge cases. Verify each scenario selects the expected protocol combination.
5. **Red-team scenario 4.** Trace exactly what the user experiences. If they would receive any notification (push, email, Slack), fix the flow. The expected outcome: the action is denied at the policy layer *before* any user-reachable surface renders.

## Acceptance criteria

- Each scenario's `flow.md` is complete, numbered, and includes the protocol-specific headers (Step-Up challenge, CIBA `binding_message`, token-exchange parameters).
- Each scenario's receipt validates against the exercise-02 schema (except scenario 4, which produces a policy-deny record that validates against its own schema).
- The Rego policy selects the correct protocol combination for all four scenarios and all three edge cases.
- Scenario 3 explicitly invokes dual CIBA (two separate `/ciba/auth` requests to two approvers) and the final receipt carries two approver slices.
- Scenario 4 produces NO user-facing notification. The policy denies at tool-call authorisation; the agent's receipt is a denial record with reason code referencing Article 22.
- The README answers the three questions with concrete receipt-field references.

## Stretch goals

- Implement a mock authorisation server that handles Token Exchange, Step-Up, and CIBA for these four scenarios. Open-source OAuth libraries make this a 1-day stretch.
- Produce a *performance budget* table — for each scenario, the expected latency breakdown (AS-call, user-tap, token-exchange, resource-call) with a reasonable estimate per step. Compare against the deadlines in each scenario.
- Add a scenario 5 of your own construction that uses all three protocols together (e.g., CIBA to raise `acr` for an out-of-band step-up, then Token Exchange to narrow the downstream scope, then a second CIBA for a dual-control second approver). Document the flow.

## How this fits the capstone

This exercise lands the protocol-selection policy for every agent in `project-302` and `project-303`. The receipts you produce here plug into exercise-02's consent-receipt storage. The policy you codify in Rego is the one that runs in production — you keep this file verbatim.
