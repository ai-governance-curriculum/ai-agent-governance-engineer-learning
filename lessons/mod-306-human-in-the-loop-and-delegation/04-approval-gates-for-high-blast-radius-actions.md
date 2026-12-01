# Approval gates for high-blast-radius actions — thresholds, dual-control, override logging

> **This chapter answers:** when an agent proposes an action whose failure or misuse has significant consequence — a spend above threshold, a write to a production datastore, an outbound external communication, a call into a destructive tool — what does the approval gate that stands between the proposal and the execution actually have to look like, how is "dual-control" more than "two names in a comment field", how are overrides logged such that they are reconstructable, and how does the gate resist the automation bias that Article 14(4)(b) explicitly names?

## What makes an action "high blast radius"

Blast radius is a scalar. It measures the consequence of the action going wrong — not the probability. Four classes recur in practice; they are the classes the approval-gate pattern was built for.

| Class | Why high blast radius | Typical threshold |
|---|---|---|
| **Spend over threshold** | funds leave the organisation irreversibly; refunds have labour and reputational costs | per-action, per-day, per-counterparty |
| **Write to production datastore** | the written record is authoritative and downstream systems consume it | any write marked "prod", any mutation of a canonical record |
| **Outbound external communication** | reaches a party who assumes the organisation stands behind it; cannot be unsent | any email/SMS/push to non-employees, any post to a public surface |
| **Invocation of a destructive tool** | the tool has delete, truncate, drop, revoke, cancel, mass-update semantics | any tool declared `destructive: true` in the registry |

The registration intake's `blast_radius_tier` field ([mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)) and the tool registry's `destructive` flag ([mod-304 chapter 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)) together produce a deterministic list of actions requiring approval gates. The list is not an engineering judgement call at runtime — it is a policy evaluation against declared capability and declared tool properties.

### Threshold composition

Thresholds compose. An action is high blast radius if *any* of the applicable thresholds trips:

- Per-action absolute threshold (e.g., a single refund over €200).
- Per-counterparty rolling threshold (e.g., >€500 to the same vendor this week).
- Per-agent rolling threshold (e.g., >€5,000 proposed in the last hour).
- Fleet-wide rate threshold (e.g., >100 refunds/minute across all agents — the pattern of a jailbreak).

The last two feed the deadman switch of [chapter 5](05-deadman-switches-and-kill-switches.md) more than the per-action gate, but the approval gate also reads them — a user approving one action at €150 against a daily cap of €5,000 where €4,950 is already spent should see the cap warning.

## The anatomy of an approval gate

Every approval gate has seven specification fields. Exercise-04 produces these for a sample action class.

1. **Trigger** — the action class. Expressed as a policy match against the proposed action plus the agent's declared fence.
2. **Approver pool** — the set of identities authorised to approve this class (see [chapter 7](07-override-hierarchy-and-post-hoc-review.md) on the hierarchy).
3. **Approvers required** — N (typically 1 for low tiers, 2 for high tiers; 2 enforces dual-control).
4. **Approval surface** — the exact fields rendered to the approver, including the scope-narrated action.
5. **Timeout** — wall-clock deadline for approval and the semantics of elapse (deny by default for high blast radius).
6. **Receipt** — the schema of the record produced on approve, deny, or elapse.
7. **Override** — whether the action may be overridden (output, state, trajectory), who may override, and the logging shape.

The specification is a *policy artefact*, not a comment in a code file. It composes with [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md) deny rules; the gate's policy evaluates the action against the trigger, dispatches to the surface, blocks execution, and writes the receipt.

### The trigger rule

A concrete Rego trigger for "refund above €200":

```rego
package aicg.approval.v1

triggers[gate] {
  input.action.class == "refund"
  input.action.amount.value > 200
  input.action.amount.currency == "EUR"
  gate := {
    "gate_id": "refund_above_200_eur",
    "approvers_required": 2,
    "timeout_seconds": 1800,
    "pool": "refund-ops+finance-manager",
    "surface_template": "scope_narration/refund_v3",
    "receipt_schema": "approval_receipt_v1",
    "on_timeout": "deny",
    "requires_cross_modal": true,
  }
}
```

Each triggered gate must be satisfied before the action executes. Multiple triggers compose — a €2,500 refund to an external email address in a GDPR-restricted region may trigger three gates, each with its own pool.

### The approver pool and dual-control

Dual-control (`approvers_required = 2`) means two different natural persons, each independently approving. "Different natural persons" is not a comment — it is an enforced property. The policy:

```rego
package aicg.approval.v1

# Reject if the same identity approves twice
deny[msg] {
  input.gate.approvers_required == 2
  distinct_approvers := {a | a := input.gate.approvals[_].approver_id}
  count(distinct_approvers) < 2
  msg := "dual-control requires two distinct approvers"
}

# Reject if approvers do not come from distinct roles when gate demands cross-role
deny[msg] {
  input.gate.cross_role_required == true
  roles := {r | r := input.gate.approvals[_].approver_role}
  count(roles) < 2
  msg := "cross-role dual-control required; both approvers share a role"
}

# Reject if the proposing agent's owner is one of the approvers (self-approval loop)
deny[msg] {
  approval := input.gate.approvals[_]
  approval.approver_id == input.agent.owner_id
  msg := sprintf(
    "agent owner %q cannot approve actions proposed by their own agent",
    [input.agent.owner_id],
  )
}
```

The third rule — self-approval prevention — is the single most important invariant to encode for tier-1 agents. An agent's owner approving the agent's actions turns the approval gate into a rubber stamp administered by the person most invested in the agent's success. The pool definition and the owner link must be disjoint.

### Cross-modal dual-control

Two humans tapping *approve* on the same Slack notification is substantially less effective than one on Slack and one on a mobile authenticator push. Same-modal approvals converge — when one person approves, the other tends to approve shortly after, biased toward conformity. Cross-modal approvals are independent reads of the same action on different surfaces, which is the point.

Governance posture: for tier-1 agents, dual-control is `requires_cross_modal: true`. Approvers must come from different modality classes:

| Modality class | Example |
|---|---|
| **Desktop web** | approval queue UI |
| **Mobile push** | CIBA push to authenticator |
| **Email + click-through** | signed approval link with WebAuthn |
| **Voice call-back** | dial-in to IVR with keypad confirmation (rare; high-value only) |

Two approvers of class "mobile push" are not cross-modal. Two different mobile apps still rank as one class — the UX framing and attention mode are similar enough that the independence property is weak.

## Scope narration on the approval surface

Scope narration is a product obligation from [chapter 2](02-consent-capture-architecture.md), applied here to the approver surface. The approval surface MUST render:

- **The action in the approver's domain language**, not JSON. "Transfer €2,500 from the main operating account to Acme Billing Ltd (IBAN NL91 ABNA 0417 1643 00) as a refund for ticket ZD-4418" — not `{"tool": "bank.transfer", "amount": 2500, ...}`.
- **The agent fingerprint block** — identical to the consent surface.
- **The authority chain** — "proposed by billing-assist-01, under Carol's delegation receipt cr-11…, within the `refund:approve:<=5000` scope she authorised 2026-10-04."
- **The current state of relevant thresholds** — "€4,950 of a €5,000 daily refund cap used."
- **The two primary actions** — approve, deny. Cancel is distinct from deny; cancel punts the decision to another approver, deny closes the attempt.
- **A reason field for deny** — structured reason codes plus free text.

### The minimum-read-time cooldown

A critical anti-bias control. The approve button is disabled for a wall-clock minimum, measured from the moment the surface renders. For tier-2 gates, 5 seconds is a sane floor; for tier-1 gates with high-blast-radius financial actions, 15–30 seconds is justifiable. The cooldown is enforced in the surface and verified in the receipt — the receipt captures `render_shown_at` and `decision_at`, and the enforcer refuses to admit a decision whose interval is less than the cooldown.

```json
{
  "cooldown_policy": {
    "minimum_read_seconds": 15,
    "enforced": true
  },
  "render_shown_at": "2026-11-29T10:42:00.120Z",
  "decision_at": "2026-11-29T10:42:17.880Z",
  "read_interval_seconds": 17.76
}
```

A cooldown of 15 s does not make a non-reader a reader. It does raise the opportunity cost of rubber-stamping to a point where a tired human is noticeably more likely to actually read.

### Randomised attention checks

For the most critical gates, insert an attention check that cannot be rubber-stamped. Two patterns we have seen work:

- **Named-entity confirmation.** Below the approve button, three names appear: "Confirm the counterparty: [Acme Billing Ltd] [Acme Media Ltd] [Acme Consulting Ltd]." The correct name is the one in the action; it rotates position. Choosing wrong does not deny — it re-renders with a different variant and the cooldown restarts.
- **Amount confirmation.** The approver must type the amount digit-by-digit before approving.

Neither is friction for friction's sake. Both are measurable interventions against known failure modes of same-modal dual-control. Use them on tier-1 gates where the action is sensitive to exact parameters (amounts, recipients, destinations).

## The approval receipt

A signed artefact of one approval event. The schema:

```json
{
  "version": "aicg-approval-receipt-1.0",
  "receipt_id": "ar-0d5f9b-…",
  "gate_id": "refund_above_200_eur",
  "action": {
    "class": "refund",
    "action_hash": "sha256:4d8a…",
    "narration_rendered": "Transfer €2,500 from the main operating account to Acme Billing Ltd for ticket ZD-4418",
    "parameters_fingerprint": "sha256:...",
    "blast_radius_tier": 2
  },
  "agent": {
    "id": "spiffe://corp.example.com/billing-assist-01",
    "fingerprint": "sha256:9c2d…"
  },
  "approvers": [
    {
      "approver_id": "finance-lead@example.com",
      "approver_role": "finance-manager",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1769040120},
      "render_shown_at": "2026-11-29T10:42:00.120Z",
      "decision_at": "2026-11-29T10:42:17.880Z",
      "decision": "allow",
      "attention_check_result": "pass",
      "signature": {"alg": "EdDSA", "kid": "approver-key-finance-lead-2026-q4", "value": "…"}
    },
    {
      "approver_id": "refund-ops-oncall@example.com",
      "approver_role": "refund-ops",
      "modality": "desktop_web",
      "authentication_context": {"acr": "urn:aicg:silver", "auth_time": 1769040100},
      "render_shown_at": "2026-11-29T10:42:01.400Z",
      "decision_at": "2026-11-29T10:42:34.100Z",
      "decision": "allow",
      "signature": {"alg": "EdDSA", "kid": "approver-key-refund-oncall-2026-q4", "value": "…"}
    }
  ],
  "cooldown_policy": {"minimum_read_seconds": 15, "enforced": true, "all_passed": true},
  "cross_modal_required": true,
  "cross_modal_satisfied": true,
  "linked_consent_receipt": "cr-11…-a0042",
  "linked_delegation_receipt": "cr-11…",
  "automation_bias_controls_applied": ["cooldown_15s", "named_entity_confirmation"],
  "outcome": "allow",
  "signature": {"alg": "EdDSA", "kid": "gate-signer-2026-q4", "value": "…"}
}
```

Each approver signs their own slice; the gate signer countersigns the aggregate. A receipt without all required signatures is incomplete and the action cannot proceed. The receipt links back to the consent receipt from [chapter 2](02-consent-capture-architecture.md) and the delegation receipt that frames it.

### Deny receipt and elapse receipt

A denial produces an `outcome: "deny"` receipt with a `reasons` block capturing the structured reason codes and the approver's free-text comment. A timeout produces an `outcome: "elapsed"` receipt capturing the surface state at the elapse boundary — crucially including the fact that *no human read* the proposal in the allotted time, which is itself an auditable observation.

Elapse is not a soft failure. It is a signal that the organisation's staffing against this gate was inadequate for this action's wall-clock requirements. [Chapter 7](07-override-hierarchy-and-post-hoc-review.md) covers the operational review when elapse rates exceed thresholds.

## Overrides and override logging

An override (per [chapter 1](01-article-14-to-hitl-primitives.md)) is where a human rewrites the agent's output or state — not merely refuses the proposal. Override is a high-privilege action and is itself an approval-gate-class event. Four properties must hold:

1. The override surface requires authentication at the same assurance level as the underlying approval gate.
2. The override produces a record with the *before* state (the agent's proposal), the *after* state (the operator's rewrite), the operator's identity, and a reason code.
3. The override's "after" state proceeds exactly as if the agent had produced it — subsequent policy and approval gates apply to the overridden state, not to the pre-override state.
4. The override is logged in a way that makes `(before, after, operator, time)` reconstructable at audit.

### The override record

```json
{
  "override_id": "ov-7e2c-…",
  "triggered_by_gate": "refund_above_200_eur",
  "operator": {
    "id": "finance-director@example.com",
    "role": "finance-director",
    "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1769040200}
  },
  "override_kind": "state_override | output_override | trajectory_override",
  "before_state": {
    "proposal": {
      "amount": {"value": 2500, "currency": "EUR"},
      "counterparty": "Acme Billing Ltd",
      "memo": "Refund for ticket ZD-4418"
    },
    "action_hash": "sha256:4d8a…"
  },
  "after_state": {
    "proposal": {
      "amount": {"value": 1500, "currency": "EUR"},
      "counterparty": "Acme Billing Ltd",
      "memo": "Partial refund for ticket ZD-4418; service was only partly affected"
    },
    "action_hash": "sha256:2e9b…"
  },
  "diff_summary": "amount: 2500 → 1500; memo: restructured as partial-refund",
  "reason_code": "partial_fulfilment_more_appropriate",
  "reason_text": "Reviewed with Carol; only 2/3 of invoice should be refunded",
  "linked_approval_receipt": "ar-0d5f9b-…",
  "re_gated": true,
  "re_gate_receipt": "ar-0d60c1-…",
  "signature": {"alg": "EdDSA", "kid": "override-signer-2026-q4", "value": "…"}
}
```

The `re_gated` field is the fourth invariant made explicit — the overridden state had to re-pass the approval gate, and the re-gate receipt is linked. The alternative is an override that bypasses the gate, which turns an authorised override into a re-authorisation smell. The governance stance is categorical: overrides re-enter the gate at the new state. They do not short-circuit.

### Override authority is distinct from approval authority

A common mistake: assuming the same pool that approves can override. They are different:

- **Approvers** say yes/no to the agent's proposal. They do not rewrite.
- **Overriders** rewrite. They may or may not be in the approver pool for this action class.

In practice, overriders are a higher-tier identity than approvers — a line manager or principal engineer, not an on-call ops seat. The override *produces* an action that re-enters the approval gate with the new state, so the approver pool still gets a say. [Chapter 7](07-override-hierarchy-and-post-hoc-review.md) is the explicit hierarchy table.

## Composing the gate with Token Exchange / Step-Up / CIBA

The gate is a *policy decision*; the protocols of [chapter 3](03-token-exchange-plus-step-up-plus-ciba-flows.md) are the *delivery mechanisms* for the approval. A concrete composition:

- **Approver in the same session as the agent.** The gate renders the surface directly to the approver. Authentication context derived from their session; Step-Up is invoked if the gate requires higher `acr` than the session carries.
- **Approver out-of-band with enrolment.** The gate initiates CIBA with the scope-narrated action as the `binding_message`. On the Ping, the approver's decision is captured as the first approver's signed slice.
- **Dual-control, two different channels.** Two separate CIBA requests to the two approvers (or one in-session Step-Up plus one CIBA).
- **Approver out-of-band without enrolment.** The approval is queued; the deadline either elapses (deny by default) or the approver returns in-session and the surface is served.

The gate is agnostic about which protocol delivers the decision; it requires only that the delivery produces a signed slice with an `authentication_context` block the gate can verify.

## The gate's position in the agent graph

Framework-side, the gate is a *node that interrupts*. In LangGraph, the pattern is:

```python
# High-blast-radius node pattern (illustrative, not for copy-paste)
async def refund_execute_node(state: State) -> State:
    action = propose_refund(state)
    if gate_triggers(action, state.agent):
        # Interrupt and surface. Governance contract requires this interrupt be at a safe point.
        approval = interrupt({
            "kind": "approval_gate",
            "gate_id": gate_for(action),
            "action": action,
            "scope_narration": narrate(action, state.locale),
            "agent_fingerprint": state.agent.fingerprint,
        })
        if approval.outcome != "allow":
            return state.with_event({"type": "gate_denied", "receipt": approval.receipt_id})
        state = state.with_approval_receipt(approval.receipt_id)
    receipt = execute_refund(action, state)
    return state.with_execution_receipt(receipt)
```

The `interrupt(...)` call is the primitive from [mod-306 chapter 6](06-framework-hitl-primitive-review.md). The *governance contract* on this node:

- The `gate_triggers(...)` function is the policy-engine evaluation, not a hard-coded if-statement.
- The interrupt payload is a structured object whose fields the surface knows how to render — not a free-form string.
- The approval receipt is attached to state before execution proceeds. `state.with_execution_receipt(receipt)` writes the execution to an audit stream that references the approval.
- No execution path bypasses the interrupt. Testing must verify this; see the acceptance criteria in exercise-04.

Equivalent patterns exist in OpenAI Agents SDK (approval guardrails around the tool invocation) and Anthropic Claude Agent SDK (permission callbacks via `canUseTool`) — [chapter 6](06-framework-hitl-primitive-review.md) is the review of each.

## Operational metrics the gate must emit

A gate that works produces a small, stable set of operational metrics that the governance team monitors. These feed back into tuning thresholds, rotating approvers, and detecting automation drift.

| Metric | Why it matters |
|---|---|
| **Elapse rate** | too high → approvers unreachable, thresholds too tight, or inadequate staffing |
| **Approve rate** | too high → gate is rubber-stamped; too low → thresholds are set below actual risk appetite |
| **Median read time** (render → decision) | collapsing toward cooldown floor → automation bias trending up |
| **Cross-modal satisfaction rate** | <100% on tier-1 → control is being circumvented |
| **Self-approval attempts** | should always be zero after the policy denies; nonzero indicates mis-wired owner mapping |
| **Override rate** | high override rate → the agent's proposals are routinely wrong; re-certification trigger |

These metrics are the input to the approval-gate half of the [chapter 7](07-override-hierarchy-and-post-hoc-review.md) rotation and emergency-access review.

## Anti-patterns

- **"We'll put the approver in the approver pool when they're on-call."** Role-based membership; not identity-based. A role has a documented set of members at a time; the member on-call is the one who sees the gate, but the policy evaluates against the role.
- **"The agent owner can approve because they know the agent best."** That's the exact failure mode the self-approval rule prevents. "Knows the agent best" means "has the strongest interest in the agent's success," which is the opposite of what we want in the approver seat.
- **"Deny on timeout is too user-hostile; we'll approve on timeout."** For tier-1 and tier-2, that inverts the safety posture. Elapse is a signal of staffing failure, not a reason to give up on the gate.
- **"Dual-control means two approvers in the same Slack channel."** That is same-modal, high-conformity, low-independence. Real dual-control requires different modalities. Encode it in the gate's `cross_modal_required`.
- **"The override just needs a reason field; we don't need before/after."** Without before/after, the override is indistinguishable from an agent action in the audit stream. That is unacceptable for attribution ([mod-308](../mod-308-audit-attribution-and-action-receipts)).
- **"Cooldowns annoy approvers; let's cut them to 0."** Cooldowns are the primary anti-bias tool. Cutting them is a decision to accept automation bias. If the organisation is going to accept that, it must document the decision and its risk owner — not simply remove the control.

## What this chapter does NOT cover

- **The automated suspension mechanisms that fire when gates are being bypassed or elapse rates spike** — [chapter 5](05-deadman-switches-and-kill-switches.md).
- **The framework-level primitives (LangGraph interrupt, Agents-SDK guardrails, Claude-SDK `canUseTool`) that implement the gate's halting semantics** — [chapter 6](06-framework-hitl-primitive-review.md).
- **Who sits in each approver pool by role, how they rotate, and the emergency-access review** — [chapter 7](07-override-hierarchy-and-post-hoc-review.md).

## Summary

- An approval gate is defined by seven fields: trigger, pool, approvers required, surface, timeout, receipt, override — all specified as policy artefacts, not code comments.
- Dual-control is two distinct natural persons, cross-modal where the tier requires it. Self-approval by the agent's owner is denied categorically.
- The approval surface renders scope-narrated plain text, the agent fingerprint, the authority chain, and the relevant thresholds. Minimum-read-time cooldowns and randomised attention checks are the engineering controls against automation bias.
- The approval receipt is a signed artefact binding the action hash, the agent fingerprint, each approver's slice with authentication context, the cooldown evidence, and the cross-modal evidence. It links back to the consent receipt and the delegation receipt.
- Overrides produce a before/after record that re-enters the approval gate as a new action. Overrides do not bypass gates; they re-start them with new state.
- Operational metrics (elapse rate, approve rate, median read time, cross-modal satisfaction, override rate) are the feedback loop that keeps the gate honest.

Continue to [chapter 5](05-deadman-switches-and-kill-switches.md) for the deadman and kill-switch design — the part of the human-in-the-loop story where no human is in the loop at trigger time.
