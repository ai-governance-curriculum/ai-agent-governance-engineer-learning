# exercise-02: Consent-capture architecture with receipts

> Companion to [chapter 2 — Consent-capture architecture](../02-consent-capture-architecture.md).

**Estimated effort:** 2 hours

## Objective

Design, from scratch, the consent-capture surface for a specific agent, and produce the JSON Schema for the delegation and per-action consent receipts, the OPA/Rego policy that enforces the Article 22 opt-out at tool-call time, and a worked walk-through of the full flow — delegation, per-action approval, revocation — with signed receipts at each step.

The deliverable is authoring-oriented: every field in the receipt schema is a design decision you must justify, not a field to copy.

## Scenario

Continue with `billing-assist-01` from chapters 1, 2, and 4 — a tier-2 customer-billing-support agent that proposes refunds, writes internal notes to Zendesk, and sends occasional emails to customers.

User-facing facts:

- Agent acts on behalf of customers (data subjects) and on behalf of the billing-ops team (operators).
- Users authorise the agent via an OAuth consent screen at onboarding.
- Scopes exposed: `zendesk:read`, `zendesk:note`, `refund:propose:<=200`, `refund:approve:<=5000`, `communications:send:email`.
- "Refund" is classified as a solely-automated decision with significant financial effect — GDPR Article 22 applies.
- A subset of users have elected Article 22 opt-out (via a toggle on the consent surface); their records must not be processed on the automated path.
- Users may be in the EU or the US; locale and jurisdiction propagate to the receipt.

## Prerequisites

- Chapter 2 of this module — the consent receipt schema, agent-fingerprint rendering, revocation propagation, Article 22 opt-out mechanics.
- [mod-302 chapter 5](../../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) — the JWT claim profile for the agent fingerprint and the `act` claim shape.
- [mod-303 chapter 3](../../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md) — the policy-as-code substrate used by the Article 22 opt-out rule.
- Skim [Kantara Consent Receipt Specification v1.1](https://kantarainitiative.org/download/consent-receipt-specification-v1-1/) for the field vocabulary it uses.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-02-consent/` in your repo or scratch directory:

1. **`schemas/consent-receipt.schema.json`** — JSON Schema (draft 2020-12) covering both `delegation` and `per_action` receipt types. Enforce:
   - Required fields per chapter 2's schema.
   - Oneof / discriminator on `receipt_type` so the `linked_action.action_hash` field is required for `per_action` and forbidden for `delegation`.
   - `automated_decision_notice.article_22_applicable: true` implies the full opt-out block is present.
   - Signature block structure (alg, kid, value).
2. **`surface/delegation-consent-screen.md`** — a marked-up mock of the OAuth consent screen the user sees. Must include the agent fingerprint block (agent ID, model digest, owner team, purpose), scope narration for each scope, the capability fence summary, the Article 22 opt-out toggle, and the revocation URL. Render in Markdown or a mock image.
3. **`policies/consent.rego`** — at least six rules covering:
   - Deny if a scope on the consent screen has no narration string.
   - Deny if a scope is special-category (Article 9) data and the narration does not call it out.
   - Deny an automated-decision tool call if the subject has elected Article 22 opt-out.
   - Deny an in-flight automated-decision action that is not classified against Article 22.
   - Deny if the `act` claim on the exchanged token does not match the registered agent ID.
   - Deny a per-action receipt whose `action_hash` does not match the hash of the action currently being authorised.
4. **`walkthrough/scenario-flow.md`** — a step-by-step trace of the three scenarios below, each producing the signed artefacts at the correct steps:
   - Scenario A: user grants delegation consent; agent later proposes an under-threshold refund; auto-executes with receipt.
   - Scenario B: user grants delegation consent; agent proposes an over-threshold refund; per-action approval surfaces; user approves.
   - Scenario C: user revokes delegation consent while agent has a live Zendesk action in progress.
5. **`README.md`** — a 300-word rationale explaining:
   - How your receipt schema makes it impossible to replay a per-action receipt against a different action.
   - How revocation propagates to Zendesk and Stripe within the declared SLA, specifying the mechanism and the fallbacks when the push fails.
   - How the Article 22 opt-out signal reaches the policy layer at tool-call time, not merely at consent time.

## Steps

1. **Draft the receipt schema first.** Begin with chapter 2's schema and refine. Add the `oneOf` for delegation vs. per_action. Add the `automated_decision_notice` as a conditional `allOf`.
2. **Design the consent surface.** Literally draft the words. Scope narration is a product of policy; write the narration strings you would ship.
3. **Write the Rego rules.** Test them against three sample inputs — a valid delegation, an invalid per-action replay, an Article 22-opt-out subject whose delegation was granted before they opted out.
4. **Trace Scenario A → B → C.** Enumerate the artefacts produced at every step. Draw the signature chain — which key signs which record and how the auditor would traverse it.
5. **Red-team.** Pick the role of a user who revoked their consent. Does your flow continue processing for any longer than the declared SLA? Pick the role of an auditor of an Article 22-opt-out user. Can you prove their automated-processing attempts were denied, not just not-executed?

## Acceptance criteria

- `consent-receipt.schema.json` validates against JSON Schema draft 2020-12.
- The delegation surface mock contains all seven mandatory elements (agent ID, model digest, owner team, purpose, scope narration per scope, capability fence summary, Article 22 opt-out toggle, revocation URL).
- All six Rego rules pass on the valid variants and fail on the invalid variants from your test set. You include the test inputs in `policies/tests/`.
- The scenario walkthrough produces all required signed artefacts, with a complete signature chain from delegation → per-action → revocation.
- The Scenario C flow explicitly shows the agent's in-flight action halting within the SLA. The halting mechanism (SSF push + resource-server rejection) is named.
- The rationale document answers the three README questions with concrete reference to artefact fields.

## Stretch goals

- Implement an in-memory consent-receipt verifier in your language of choice — reads a receipt, validates the JSON Schema, verifies the signature, and emits a short human-readable summary. Refuses to "verify" when the signature is bad or the schema is violated.
- Add a `receipts/history/` view that lets a user see every receipt issued under their consent (delegation + per-action), with a one-click revoke on each. Mock the UI.
- Produce a GDPR Article 22 → HITL-primitive crosswalk appendix showing where in your flow each paragraph of Article 22 is satisfied. Compare to the Article 14 map from exercise-01.

## How this fits the capstone

This exercise lands the consent architecture for one agent of `project-303`. The consent receipt from this exercise feeds the audit trail of [mod-308](../../mod-308-audit-attribution-and-action-receipts) when that module lands, and the revocation propagation composes with [mod-303 chapter 8 CAEP](../../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md).
