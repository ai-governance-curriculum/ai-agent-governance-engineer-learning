# Tier-change gates and the risk-register handoff

> **This chapter answers:** how is a tier change initiated, approved, and recorded as a first-class event, how does the gate emit the audit event that mod-308 consumes and the tripwire that mod-309 consumes, and how is the final classification handed off to the `ai-risk-engineer` (level 25) for the risk-register entry — with the division of record ownership made precise?

## Why reclassification is a gate, not a ticket

An agent's classification changes. The fence grows; the autonomy band loosens; the data categories in scope shift; a frontier-safety evaluation updates the capability-floor policy; an incident forces a re-review. Each of these is a *classification event* — a before-state, an after-state, and a decision that the move is warranted.

The temptation is to treat these moves as ticketed work: a governance engineer updates the classification YAML, commits to a repo, and continues. That is the wrong shape for two reasons.

First, **the classification is the parameter of every downstream control**. A silent change to the classification is a silent change to the identity-assurance floor, the retention window, the kill-switch owner, the Rego policy bundle. Downstream enforcement infers the new value from the committed record; if the record has moved without a formal decision event, the enforcement has shifted without an auditable moment.

Second, **tier changes are the specific events that invoke mod-308 audit obligations and mod-309 incident-response tripwires**. Those downstream obligations depend on an *event stream*, not on diffing a config repo. If the tier changes without an event, the audit stream is incomplete and the incident tripwire never fires.

The mechanism this chapter engineers is therefore a *gate*: a controlled event with pre-defined inputs, approvers, outputs, and downstream emissions. The gate is the only mechanism by which an agent's tier moves.

## Gate inputs

A tier-change-gate request has six required fields:

1. **Agent identifier.** The lifecycle identifier from [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md).
2. **Before-classification.** The current signed classification record, by hash, including the per-axis bands and the derived tier.
3. **After-classification.** The proposed signed classification record. Full record, including per-axis rationale and tier derivation.
4. **Trigger.** One of the five re-classification triggers from [chapter 2](02-four-axis-classification-scheme.md): `fence_change`, `scope_change`, `autonomy_change`, `calendar`, `incident`, plus a sixth for `capability_floor_update` when the upstream frontier-safety policy has changed.
5. **Evidence.** The specific evidence supporting the change — e.g., for a `fence_change`, the diff of the tool fence; for a `scope_change`, the new retrieval-source enumeration; for a `calendar`, the review notes from the periodic review.
6. **Target effective timestamp.** When the new classification takes effect — immediate, or scheduled for a specific maintenance window.

The gate rejects requests missing any of the six fields. Fields 2 and 3 together let the gate compute the *direction* of the change (upward-tier, downward-tier, same-tier-axis-shift, or no-tier-change-axis-shift); the direction determines approver quorum.

## Gate approvers

Approver quorum depends on the direction of the change and the target tier.

| Direction | Target tier 1 or 2 | Target tier 3 or 4 |
|---|---|---|
| **Upward** (stricter — e.g., 3 → 2) | Governance engineer + Risk engineer | Governance engineer |
| **Downward** (weaker — e.g., 2 → 3) | Governance engineer + Risk engineer + Kill-switch owner | Governance engineer + Risk engineer |
| **Same-tier axis shift** (bands change, tier stable) | Governance engineer + Risk engineer | Governance engineer |
| **No-tier axis shift** (e.g., calendar re-review with no change) | Governance engineer (self-review with signed attestation) | Governance engineer (self-review with signed attestation) |

<!-- needs-research: the specific quorum choices should be ratified against the organisation's governance charter. The pattern is: downward tier changes carry heavier approval than upward because the control relaxation is the more consequential direction; target-tier-1 moves always require the risk engineer as a second signer because tier-1 is the regulated-blast-radius band. -->

Three load-bearing observations.

First, **downward moves have the highest approval bar**. A downward move *relaxes controls*. The organisation's exposure increases. The approver set is heavier than for the upward move that would increase controls.

Second, **the kill-switch owner is in the loop for tier-1 or tier-2 downgrades**. The owner carries the operational authority to revoke the agent; they are a party to the decision to weaken the controls under which the agent operates.

Third, **self-review on no-change is explicit**. The governance engineer formally attests, on a signed artefact, that the re-review found no change. This creates the audit trail that the review *happened* even when the outcome was continuity.

## Gate approval mechanics

The gate inherits the HITL approval-gate discipline from [mod-306 chapter 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md):

- Scope narration on the approver surface: the before-tier, the after-tier, the specific axes that changed, and the specific control-profile fields that will change as a result.
- Cross-modal dual-control where quorum is ≥ 2: one approver on a web console, one on a mobile out-of-band surface.
- Deny on timeout: a tier-change request that elapses without the required approvals is auto-denied and logged. The agent remains at its before-classification until a fresh request is approved.
- Cooldown: a tier-change request for the same agent within the cooldown window (default 24 hours) requires an additional approver on top of the standard quorum. This prevents churning the classification.

The gate emits an approval receipt in the shape specified in [mod-306 chapter 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md). The receipt is bound to the before- and after-classification hashes so the decision cannot be replayed against a different pair of records.

## Downstream emissions

A gate firing — approved or denied — produces three downstream emissions.

### Emission 1 — audit event ([mod-308](../mod-308-audit-attribution-and-action-receipts))

The gate emits a `tier_change_event` to the audit stream. The event's shape:

```yaml
---
event_type: tier_change_event
event_id: evt_...
emitted_at: 2026-03-15T10:12:00Z
agent_id: billing-assist-01
before_classification_hash: sha256:...
after_classification_hash: sha256:...
before_tier: 3
after_tier: 2
trigger: fence_change
direction: upward
approver_receipt_ids:
  - rcp_gov_engineer_...
  - rcp_risk_engineer_...
effective_at: 2026-03-15T10:12:00Z
signature:
  alg: ES256
  value: ...
```

[mod-308](../mod-308-audit-attribution-and-action-receipts) owns the receipt-stream substrate; this chapter's contribution is the event schema. The retention of a `tier_change_event` follows the retention-window field of the *higher* of before- and after-tier — a downgrade from tier-2 to tier-3 still retains the event under the tier-2 retention window.

### Emission 2 — incident tripwire ([mod-309](../mod-309-agent-incident-response))

Specific `tier_change_event`s are classification-change *tripwires* for incident response. The mapping:

| Trigger | Direction | Is it a tripwire? |
|---|---|---|
| `incident` | any | **Yes** — an incident-driven re-classification is by definition an incident-response artefact; it feeds the incident's record |
| `fence_change` | upward | **Yes** — unexpected capability detected, blast-radius expansion mid-flight |
| `scope_change` | upward | **Yes** — data-sensitivity escalation detected mid-flight |
| `capability_floor_update` | upward | **Yes** — the frontier-safety policy pushed this agent into a stricter band; incident-response may need to review the deployment's control profile against the new floor |
| `autonomy_change` | downward | **Yes** — autonomy relaxation is reviewed as an incident-response exercise because it widens the un-overseen surface |
| `calendar` | any | No — calendar re-reviews are routine; the audit event is sufficient |
| All others | any | No |

[mod-309](../mod-309-agent-incident-response) consumes the tripwire. A tripped `tier_change_event` opens an incident-response review ticket; the review ticket's resolution notes the compensating action and attestation.

### Emission 3 — handoff to risk register ([`ai-risk-engineer`](../../ai-risk-engineer-learning))

The gate's third emission is the handoff to the risk register. The `tier_change_event` is routed to the risk engineer's queue; the risk engineer composes the updated classification with current threat intelligence, control-effectiveness evidence, and residual-risk tolerance into the register row.

The handoff shape is a `classification_handoff` message:

```yaml
---
handoff_type: classification_handoff
handoff_id: hof_...
emitted_at: 2026-03-15T10:12:00Z
agent_id: billing-assist-01
new_classification_hash: sha256:...
tier_change_event_id: evt_...
narrative_summary: |
  billing-assist-01 is now tier-2 (was tier-3). The capability axis shifted from C3 to C2
  because the fence added two write-class tools (mcp://comms/email.send, mcp://refund/process).
  Blast radius remained B2. Autonomy remained A3. Data sensitivity remained D2.
  Control profile now binds to tier-2 defaults — HITL contract has been re-generated,
  Rego policy bundle has been re-compiled, retention window has moved from 1 year to 2 years.
```

The risk engineer's output is a *risk register row update*, which this role does not own. The handoff fields are what the risk engineer needs; the register row is theirs to write.

## The record-ownership division

This chapter is the cleanest place to make the three roles' artefact ownership precise.

- **Classification record (owned by this role — `ai-agent-governance-engineer`, level 30).** Signed per-axis bands, tier derivation, rationale, effective dates. This is the inherent-configuration record.
- **Control profile (owned by this role).** Per-tier defaults (seven fields from [chapter 5](05-tier-based-control-profile.md) plus SAIF pillars from [chapter 6](06-saif-pillars-as-tier-defaults.md)). Pre-committed at the organisation level; applied per agent via the tier field.
- **Risk register row (owned by `ai-risk-engineer`, level 25).** Inherent risk, residual risk after controls, control-defeated risk if a specific control were bypassed, likelihood-adjusted exposure, risk tolerance determination. The row *reads from* the classification record and the control profile.
- **Control-effectiveness evidence (shared — governance engineer provides the configuration view; risk engineer provides the effectiveness-against-threats view).** The governance engineer attests that tier-2 controls are configured and active; the risk engineer attests whether tier-2 controls are *effective* against the relevant threat corpus.
- **Risk acceptance decision (owned by the organisation's risk-acceptance authority — not this role, not the risk engineer).** The decision to operate an agent at residual-risk-level X is a business decision made by the designated risk-acceptance authority (typically a senior leader or committee). The governance engineer and risk engineer *inform* that decision; they do not make it.

Two consequences in practice:

- When an auditor asks "what is this agent's inherent risk?" the answer comes from the risk-engineer-owned register row, which reads the classification record. The governance engineer does not quote inherent-risk; they quote the classification.
- When an auditor asks "is tier-2 sufficient control for this blast radius?" the answer is a composition: the governance engineer produces the classification and the control profile; the risk engineer produces the control-effectiveness and residual-risk analysis; the risk-acceptance authority produces the acceptance decision.

The three outputs compose. None is a substitute for the others.

## Reversibility and rollback

A tier change may be wrong. Three mechanisms for reversibility:

- **Explicit rollback.** A `tier_change_event` with `trigger: rollback` moves the agent back to a previous classification. The rollback is itself a gated event with its own approver quorum; it does not bypass the gate.
- **Error correction.** If the record's input evidence was wrong (e.g., the fence diff was incorrect), the correction is a new gate firing with `trigger: correction`. The before-classification is the record that was wrong; the after-classification is the corrected record. The audit event names both.
- **Suspension.** If a tier change produces an immediately-unsafe configuration, the kill-switch owner may suspend the agent (fire the deadman, [mod-306 chapter 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md)) and re-open the gate for a fresh decision. Suspension is the operational safety valve; it is not a tier-change mechanism itself.

Rollback and error correction produce their own audit events and tripwires. There is no "quiet undo" for a tier change.

## A worked example — upward tier change on `billing-assist-01`

The scenario: the billing team proposes to add `mcp://comms/email.send` to `billing-assist-01`'s fence. The governance engineer evaluates:

- Capability axis: moves from C3 to C2 (adding a write-class tool, specifically an external-communication channel).
- Blast radius axis: moves from B3 to B2 (external email broadens the people-affected sub-dimension).
- Autonomy, data sensitivity: unchanged.
- Resulting tier: min(2, 2, 3, 2) = 2. Was tier-3.

The gate inputs:

- Agent: billing-assist-01.
- Before: hash of the tier-3 record.
- After: full tier-2 record with per-axis rationale.
- Trigger: `fence_change`.
- Evidence: PR diff adding the tool; HITL-contract diff adding the approval gate; policy-bundle diff adding the new Rego rule.
- Effective timestamp: 24 hours from approval, to give operations time to prepare.

The approver quorum: governance engineer + risk engineer (upward move to tier-2 or tier-1). Both sign.

The emissions:

- `tier_change_event` emitted to the audit stream with retention under the new tier-2 window (2 years).
- Tripwire check: `fence_change` upward — yes, incident-response tripwire fires. A review ticket is opened to confirm the blast-radius-expansion and the compensating approval gate are both in place.
- Handoff message sent to `ai-risk-engineer` queue. The risk engineer composes the new classification into the register row; residual risk is re-scored.

Three days later, `billing-assist-01` is operating under tier-2 defaults. The HITL contract now dual-controls external email; the Rego bundle rejects `comms/email.send` without an approved gate receipt; the retention window has stepped up to 2 years.

If, two months later, the risk engineer's register row shows residual risk higher than tolerance, the risk-acceptance authority may require a further control upgrade or a scope reduction. That decision is composed from the classification (this role's record), the control profile (this role's record), the register row (the risk engineer's record), and the acceptance determination (the authority's record). No single role closes the loop.

## Anti-patterns

- **Updating the classification record without a gate.** A classification change without a gate firing is a silent control shift. The record repo must enforce — via branch protection, PR requirements, or signing rules — that classification changes are gated.
- **Treating the risk register row as the same artefact as the classification.** They are different records owned by different roles. The register row *reads* the classification; it is not the classification. A role that writes both is operating outside their scope on one of them.
- **Omitting the tripwire check.** If `fence_change` upward does not open an incident-response review, the organisation has decoupled its classification machinery from its incident machinery. Each tripwire-required event must be routed.
- **Rolling back without a gate.** The rollback is itself a tier change. Mechanisms that let the classification record revert without an event produce silent re-weakening.
- **Risk-acceptance decisions by the governance engineer.** The risk-acceptance authority is a defined role (often a committee); it is not the governance engineer. Pretending it is collapses an organisational checkpoint.

## What this chapter does NOT cover

- **The audit-receipt substrate itself** — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **The incident-response lifecycle that tripwires feed into** — [mod-309](../mod-309-agent-incident-response).
- **The risk register's schema, likelihood model, and residual-risk formulas** — [`ai-risk-engineer`](../../ai-risk-engineer-learning).
- **The organisation's risk-acceptance governance** — business-level governance, not in this track's scope.

## Summary

- Tier changes are gated events with required inputs (agent, before, after, trigger, evidence, effective timestamp) and direction-dependent approver quorums.
- Downward moves have the heaviest approval bar because they relax controls; target-tier-1 moves always require the risk engineer.
- A gate firing produces three emissions: an audit event ([mod-308](../mod-308-audit-attribution-and-action-receipts)), an incident tripwire for specific trigger / direction combinations ([mod-309](../mod-309-agent-incident-response)), and a handoff message to the risk engineer.
- Record ownership is divided: classification + control profile are this role; risk register row is `ai-risk-engineer` (level 25); risk-acceptance decision is the business risk-acceptance authority.
- Reversibility exists through rollback (gated), error correction (gated), and suspension (operational). There is no silent undo.
- The gate is the single mechanism by which an agent's tier moves. Silent classification changes are a finding.

This is the final chapter of the module. Return to the [module README](README.md) for the chapter index and the exercise sequence, or continue to [mod-308](../mod-308-audit-attribution-and-action-receipts) for the audit substrate that consumes the events emitted here.
