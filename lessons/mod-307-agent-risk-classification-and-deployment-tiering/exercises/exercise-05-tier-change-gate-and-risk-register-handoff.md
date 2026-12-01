# exercise-05: Tier-change gate and risk-register handoff

> Companion to [chapter 7 — Tier-change gates and the risk-register handoff](../07-tier-change-gates-and-risk-register-handoff.md).

**Estimated effort:** 3 hours

## Objective

Implement the tier-change gate as an operational artefact: the request schema, the approver-quorum resolution rules, the three downstream emissions (audit event, incident tripwire, risk-register handoff message), and the reversibility mechanics (rollback, correction, suspension). Then drive three worked scenarios through the gate end-to-end and verify that the downstream consumers receive what they expect.

The deliverable is the mechanism by which an agent's tier moves. Nothing about the record is allowed to change outside this mechanism.

## Scenario

Continue with the three sample agents (`billing-assist-01` tier-2, `security-triage-01` tier-1, `marketing-draft-01` tier-4) and the tier profiles from exercise-03 and exercise-04. Three concrete tier-change scenarios drive the exercise:

- **Scenario A (upward).** The billing team proposes adding `mcp://comms/email.send` to `billing-assist-01`'s fence. Classification shifts from tier-3-with-stuck-old-fence to tier-2. (The exercise-01 record is already at tier-2 after the fence add; treat the scenario as if the fence add is proposed now and the gate must fire.)
- **Scenario B (downward).** A product manager proposes downgrading `security-triage-01` from tier-1 to tier-2 on grounds that the SIEM events have not required dual-control responses in the last six months. The governance engineer must gate this decision against the risk engineer.
- **Scenario C (incident-triggered).** `marketing-draft-01` produced 400 near-duplicate drafts in a Friday generation loop (the per-session caps from exercise-04 fired and the agent was deadman-suspended). The incident review forces re-classification. The scenario is: the autonomy axis moves from A3 to A2 (scheduled with batch review becomes assisted-action with per-session human initiation), and the tier moves from 4 to 3.

Each scenario must drive the gate, produce the three downstream emissions, and in Scenario B specifically produce the dual-sign requirement that includes the kill-switch owner.

## Prerequisites

- [Chapter 7](../07-tier-change-gates-and-risk-register-handoff.md) — the gate inputs, approver quorum, downstream emissions, reversibility.
- Exercises 01, 03, and 04 — the records and profiles the gate operates against.
- [mod-306 chapter 4](../../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md) — the approval-gate design the tier-change gate inherits.
- [mod-308](../../mod-308-audit-attribution-and-action-receipts) — the receipt-stream substrate the audit emission targets.
- [mod-309](../../mod-309-agent-incident-response) — the incident-response lifecycle the tripwire opens into.

## Deliverables

Place under `project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/exercise-05-tier-change-gate/`.

1. **`schemas/tier-change-request.schema.json`** — JSON Schema (draft 2020-12) for the gate request. Required fields from [chapter 7](../07-tier-change-gates-and-risk-register-handoff.md): `agent_id`, `before_classification_hash`, `after_classification`, `trigger`, `evidence`, `effective_at`. Validation errors on missing fields, invalid triggers, past effective dates.
2. **`schemas/tier-change-event.schema.json`** — JSON Schema for the audit event emitted by the gate. Required fields: `event_type`, `event_id`, `emitted_at`, `agent_id`, `before_classification_hash`, `after_classification_hash`, `before_tier`, `after_tier`, `trigger`, `direction`, `approver_receipt_ids`, `effective_at`, `signature`.
3. **`schemas/classification-handoff.schema.json`** — JSON Schema for the handoff message sent to `ai-risk-engineer`. Required fields: `handoff_type`, `handoff_id`, `emitted_at`, `agent_id`, `new_classification_hash`, `tier_change_event_id`, `narrative_summary`.
4. **`policies/approver-quorum.rego`** — Rego rules that, given a request, resolve the required approver quorum from the tier-change direction and target tier. Required behaviour:
   - Upward move to tier-1 or tier-2 → governance engineer + risk engineer.
   - Downward move at tier-1 or tier-2 → governance engineer + risk engineer + kill-switch owner.
   - Same-tier axis shift at tier-1 or tier-2 → governance engineer + risk engineer.
   - No-tier axis shift (calendar re-review with no change) → governance engineer self-attestation.
   - Upward move at tier-3 or tier-4 → governance engineer.
   - Downward move at tier-3 or tier-4 → governance engineer + risk engineer.
5. **`policies/tripwire-rules.rego`** — Rego rules that, given a tier-change event, decide whether it is an incident-response tripwire. Replicate the table from [chapter 7](../07-tier-change-gates-and-risk-register-handoff.md) (Emission 2). The output is a boolean + a reason code; the reason code is used when opening the incident-response review ticket.
6. **`policies/cooldown.rego`** — a Rego rule that, given the history of tier-change events for an agent, enforces the cooldown: a tier change within 24 hours of a prior change requires one additional approver beyond the standard quorum.
7. **`scenarios/`** — three sub-directories, one per scenario (`A-upward-billing-assist`, `B-downward-security-triage`, `C-incident-marketing-draft`). Each contains:
   - The before-classification record (signed, hashed).
   - The after-classification record (signed, hashed).
   - The tier-change request (valid against the schema).
   - The approver-quorum resolution output.
   - The three downstream emission documents: audit event, tripwire check output, handoff message.
   - For Scenario C specifically: the incident-response ticket content that the tripwire opens (shape only; the full ticket is a mod-309 concern).
8. **`reversibility/`** — one sub-directory per reversibility path (`rollback`, `correction`, `suspension`). For each, a narrative of the trigger, the gate firing, the resulting audit event, and whether the tripwire fires. Rollback and correction produce new `tier_change_event`s; suspension produces a deadman firing and does not change the tier.
9. **`README.md`** — a 400-word maximum rationale explaining:
   - Why Scenario B (the downward move) requires the kill-switch owner as an approver and what an argument for a weaker quorum would miss.
   - How the gate prevents silent re-classification — the specific repo / branch / signing mechanism that enforces "every classification change goes through the gate."
   - How a gate denial routes. Specifically: an auto-deny on timeout produces what artefact, flows to whom, and prevents what next step.

## Steps

1. **Author the three JSON schemas.** Validate them against the chapter-7 shape. Each schema should reject a malformed input with a specific error.
2. **Encode the approver-quorum rules.** Test against the three scenarios; verify the expected quorum for each.
3. **Encode the tripwire rules.** Test against the three scenarios; verify Scenario A (upward `fence_change`) and Scenario C (`incident`) trip, and if you want full coverage, exercise a Scenario D counterfactual (calendar re-review with no change — does not trip).
4. **Encode the cooldown rule.** Verify that a second tier change for the same agent within 24 hours requires an extra approver.
5. **Walk each scenario end-to-end.** Produce every artefact: request, quorum resolution, downstream emissions. Where an approver's signature is required, stub the signature slot with a deterministic hash and name the stub.
6. **Produce the reversibility artefacts.** For rollback, show the gate firing in reverse — before- and after- hashes swap. For correction, show the gate firing with `trigger: correction` and the before-classification being the record that was wrong. For suspension, show the deadman firing and the gate being re-opened for a fresh decision.
7. **Red-team a silent re-classification attempt.** Demonstrate that a direct edit to a classification YAML without a gate firing fails at the policy-layer check (`classification-schema.rego` from exercise-01 extended with a gate-provenance check, or an equivalent signature-provenance check).

## Acceptance criteria

- Three schemas validate; invalid inputs are rejected with specific errors.
- Approver-quorum rules resolve correctly for all three scenarios plus the no-change calendar case.
- Tripwire rules fire for the expected scenarios and do not fire for the calendar case.
- Cooldown rule enforces the extra-approver requirement for rapid successive changes.
- Each scenario's directory contains all artefacts: request, quorum, audit event, tripwire output, handoff. Scenario C also contains the incident-response ticket shape.
- Three reversibility narratives are present with the corresponding artefacts.
- The silent re-classification attempt is caught at policy-layer check and documented.
- The README explicitly answers the three questions.

## Stretch goals

- Author a *gate observability* dashboard spec that visualises, per agent, the full history of tier-change events: direction, trigger, approvers, time between changes. Flag agents with high churn (>3 tier changes in a year).
- Model the tier-change-gate integration with [mod-309](../../mod-309-agent-incident-response) explicitly: produce the incident-review-ticket template and show what fields the tripwire-opened ticket inherits from the tier-change event.
- Produce a bridge document for `ai-risk-engineer`: how the handoff message maps into the fields their register row expects. The document is written from this role to that role — "when you receive a `classification_handoff`, you will see these fields; here is how they compose into inherent-risk, residual-risk, and control-defeated-risk."

## How this fits the capstone

The tier-change gate is the mechanism by which `project-301`'s classification machinery stays correct over time. Every agent in the project's inventory emits tier-change events through this gate; every tier change produces audit events, tripwires, and handoffs. This is the exercise that closes the classification loop and hands off cleanly to the three adjacent modules (mod-308, mod-309) and the three adjacent roles (`ai-risk-engineer`, `agentic-safety-engineer`, `ai-governance-analyst`).
