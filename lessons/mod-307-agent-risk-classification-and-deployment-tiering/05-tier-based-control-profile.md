# The tier-based control profile

> **This chapter answers:** what are the seven fields that a tier declares, how do the defaults for each field shift across tiers 1–4, how is the per-tier profile composed so that an agent dropped into a tier inherits the full control shape without per-agent re-authoring, and how is the profile reconciled with the HITL contract from mod-306 and the policy bundle from mod-303?

## The pre-commitment discipline

[Chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md) ended on pre-commitment as the discipline the enterprise borrows from the frontier-lab frameworks. The mechanism of pre-commitment at the enterprise is this chapter's deliverable: a *tier-based control profile* that is authored once per tier, signed, version-controlled, and binds every agent classified into that tier.

The profile is the answer to the question "what control shape does an agent at this tier get?" If the answer varies per agent, the organisation is not tiering — it is negotiating controls per agent, which is the opposite of tiering. If the answer is identical across tiers, there is no tiering value. The seven fields below are the minimum set that distinguishes tiers and the maximum set that can be pre-committed without descending into per-agent minutiae.

## The seven fields

The profile has exactly seven fields. Each is independent, mechanically evaluable, and keyed off the tier.

1. **Identity assurance** — what AAL / ACR the agent's human user (or principal) must satisfy to initiate in-scope actions; whether the agent's own identity must be sender-constrained; whether delegation chains must use Token Exchange with the `act` claim.
2. **Scope width** — the width of the tool fence the agent is permitted; the width of OAuth scope grants; whether general-purpose MCP registries are permitted.
3. **Approval gate** — which action classes require an approval gate; dual-control thresholds; timeout defaults; cross-modal requirements.
4. **Review cadence** — how often the agent is re-reviewed on calendar triggers; who reviews.
5. **Retention window** — how long action receipts, consent receipts, approval receipts, and session snapshots must survive.
6. **Replay requirement** — whether a session must be deterministically replayable for post-hoc review; whether model outputs are archived verbatim.
7. **Kill-switch owner** — the named role (not a specific person) that holds the deadman revocation authority; the escalation path if that owner is unavailable.

The seven fields were chosen because each one is a tier-distinguishing lever. A profile that differs only on review cadence is not a profile; it is a calendar. A profile that differs on all seven is a profile.

## The tier-by-tier table

The defaults below are the generic enterprise defaults this track recommends. An organisation with its own identity-assurance framework, data-classification policy, or regulatory context will customise — but the *structure* is the same, and the customisation should be documented against this baseline.

| Field | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|---|---|---|---|---|
| **Identity assurance** | AAL3 principal, agent token sender-constrained (DPoP + mTLS), delegation chains use RFC 8693 Token Exchange with `act` claim required, step-up on every write action | AAL2 principal, agent token DPoP-bound, delegation chains use RFC 8693 with `act` claim required, step-up on specified high-blast actions | AAL2 principal, agent token DPoP-bound, delegation chains use RFC 8693, no step-up required beyond session start | AAL1 principal, agent token bearer or DPoP, delegation chains optional |
| **Scope width** | ≤ 5 tools in fence, every tool registry-pinned by cryptographic identifier, no general-purpose MCP registry, no code execution | ≤ 15 tools in fence, every tool registry-pinned, no general-purpose MCP registry, sandboxed code execution only with policy approval | ≤ 30 tools in fence, registry-pinned, sandboxed code execution permitted | No hard fence limit, registry-pinned recommended, code execution permitted |
| **Approval gate** | Every write-class action approved, dual-control cross-modal (web + mobile), deny-on-timeout at 10 min, scope narration mandatory, randomised attention check on 10% of approvals | Specified action classes approved (external communication, destructive tools, spend over threshold), dual-control within team on tier-1-equivalent actions, deny-on-timeout at 30 min | Approval on destructive or external-communication actions only, single-approver, deny-on-timeout at 60 min | Review gate (advisory) on write-class actions; approval gate not required |
| **Review cadence** | Monthly re-review by governance engineer + risk engineer, plus every incident, fence change, scope change | Quarterly re-review, plus every fence / scope / autonomy change and every incident | Semi-annual re-review, plus every fence / scope change and every incident | Annual re-review, plus every fence change and every incident |
| **Retention window** | Action receipts + session snapshots: 7 years (or regulatory minimum, whichever is longer); approval receipts: 7 years; consent receipts: 7 years | Action receipts: 2 years; session snapshots: 1 year; approval receipts: 2 years; consent receipts: 2 years | Action receipts: 1 year; session snapshots: 90 days; approval receipts: 1 year; consent receipts: 1 year | Action receipts: 90 days; session snapshots: 30 days; approval receipts: 90 days; consent receipts: 1 year |
| **Replay requirement** | Deterministic replay required; model inputs, outputs, tool-call parameters, and retrieval context archived verbatim | Replay required on flagged flows (high-blast-action branches); full archive of tool-call parameters | Replay best-effort; archive tool-call parameters only on the approval-gate branch | No replay requirement beyond retention of action receipts |
| **Kill-switch owner** | Deadman authority held by named CISO-office role; dual signoff (CISO delegate + DPO or equivalent) required for scope-wide revocation; 24×7 on-call rota | Deadman authority held by named governance engineer on rota; single signoff; business-hours + after-hours on-call | Deadman authority held by named product-owner role; single signoff; business-hours on-call | Deadman authority held by named product-owner role; business-hours only |

<!-- needs-research: the specific AAL values, retention windows, and on-call cadence choices here are enterprise-generic baselines. A specific organisation adopting this profile should ratify them against: (1) the regulatory floor applicable to their jurisdiction and data categories, (2) their identity-assurance framework if different from NIST SP 800-63 AAL, and (3) their incident-response rota structure. -->

Three load-bearing patterns to notice.

First, **tier 1 is a step-change, not a gradient**. Between tier 2 and tier 1 the identity-assurance jumps a level, the retention window multiplies by several years, replay becomes mandatory, and the kill-switch owner moves out of the engineering org and into a dedicated security / compliance role. Tier-1 agents are the organisation's regulated-blast-radius agents and they are controlled commensurately.

Second, **tier 4 is a deliberate under-control decision**. Tier-4 agents exist because controls have cost, and a tier-4 profile accepts the modest residual risk in exchange for not encumbering low-stakes experimentation and prototyping. Tier 4 is *not* a default to drop into when classification is inconvenient; it is a decision with a residual-risk tradeoff that the risk register records.

Third, **the fields are not fully independent in practice** — retention cannot be shorter than the regulatory minimum applicable to the data classification axis; replay cannot be absent if the retention window demands it; approval-gate cadence cannot be lower than the HITL contract from [mod-306](../mod-306-human-in-the-loop-and-delegation) requires. The tier-based profile is the *default*; downstream consistency checks (summarised below) catch mis-alignments.

## How the profile binds to an agent

Three binding mechanisms make the profile operate at runtime rather than sit as a document.

**At attribution time.** Every agent's attribution context (see [mod-308](../mod-308-audit-attribution-and-action-receipts)) carries the tier field as an immutable attribute of the agent for the duration of the session. Policy evaluations read it:

```rego
package agents.tier_defaults

# Deny any write action from a tier 1 or 2 agent without a gate configured
deny[msg] {
  input.action.class == "write"
  input.agent.tier <= 2
  not input.action.gate_configured
  msg := sprintf("tier %d agent requires approval gate on write actions", [input.agent.tier])
}
```

**At HITL contract load.** The HITL contract from [mod-306 exercise-01](../mod-306-human-in-the-loop-and-delegation/exercises/exercise-01-eu-ai-act-article-14-to-hitl-primitive-map.md) is a template; the per-agent realisation reads the tier-based profile's approval-gate and kill-switch fields and generates the HITL contract shape from them. The governance engineer authors the HITL *shape* against the profile; they do not re-author the HITL contract per agent.

**At audit emission.** Every receipt the agent emits (action receipt, approval receipt, consent receipt) carries the tier field. Downstream retention and replay-archive routing key off the tier. An agent whose tier field is missing is treated as tier-1 for routing purposes — the fail-closed posture.

## The HITL-contract reconciliation

The HITL contract from [mod-306 chapter 1](../mod-306-human-in-the-loop-and-delegation/01-article-14-to-hitl-primitives.md) specifies, per action class, which primitive (review gate, approval gate, override, interrupt, deadman) applies. The tier-based control profile specifies defaults for *how strict* those primitives are. The two must be consistent, and the reconciliation rule is:

> **The HITL contract for an agent inherits the tier's approval-gate field as its default. A HITL contract may tighten but not loosen the default.**

An agent's HITL contract may specify dual-control on an action class that the tier profile would permit single-approver on (tightening); it may not specify single-approver on an action class the tier profile mandates dual-control for (loosening).

Three consistency rules the profile template enforces:

1. **Approval-gate coverage.** If the tier profile specifies that write-class actions require an approval gate, every write-class action in the agent's fence must have a gate configured in the HITL contract. A missing gate is a classification-consistency failure.
2. **Kill-switch wiring.** The kill-switch owner named in the profile must have a configured entrypoint in the agent's deadman wiring ([mod-306 chapter 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md)). A named owner with no mechanism to exercise authority is a failure.
3. **Retention / replay consistency.** If the profile requires replay, the retention window must accommodate the replay archive; if the profile specifies a retention window, the audit-stream substrate ([mod-308](../mod-308-audit-attribution-and-action-receipts)) must be configured to honour it.

The reconciliation is run at classification time and at every re-classification. [Chapter 7](07-tier-change-gates-and-risk-register-handoff.md) covers the gate that enforces it.

## Reading the profile at the policy layer

The policy bundle from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) is where the profile's fields become runtime enforcement. A representative rule set:

```rego
package agents.tier_profile

import future.keywords

# Identity assurance — tier 1 requires AAL3 on the principal for write actions
deny[msg] {
  input.agent.tier == 1
  input.action.class == "write"
  not input.principal.acr == "aal3"
  msg := "tier 1 write action requires AAL3 principal"
}

# Scope width — tier 1 caps the fence at 5 tools
deny[msg] {
  input.agent.tier == 1
  count(input.agent.fence) > 5
  msg := sprintf("tier 1 fence exceeds 5 tools (has %d)", [count(input.agent.fence)])
}

# Approval gate — tier 1 or 2 require a gate on every write
deny[msg] {
  input.agent.tier <= 2
  input.action.class == "write"
  not input.action.gate_approved_receipt
  msg := "tier 1/2 write action requires approved gate receipt"
}

# Retention window — reject an action receipt whose retention label is shorter than the tier requires
deny[msg] {
  input.event.type == "action_receipt_emit"
  input.agent.tier == 1
  input.event.retention_days < 2555  # ~ 7 years
  msg := "tier 1 action receipt requires 7-year retention"
}

# Replay archive — tier 1 and 2 require tool-call parameters archived verbatim
deny[msg] {
  input.event.type == "tool_call_complete"
  input.agent.tier <= 2
  not input.event.archive_parameters
  msg := "tier 1/2 tool call must archive parameters verbatim"
}
```

The Rego is illustrative; the same shape applies to Cedar and other substrates. [Exercise-03](exercises/exercise-03-tier-based-control-profile-authoring.md) walks the full bundle.

## Profile authoring discipline

Three practices the organisation commits to when adopting tier-based control:

- **Author profiles at the organisation level, not per team.** A tier-2 agent in the billing org inherits the same profile as a tier-2 agent in the support org. Localised profiles defeat tiering.
- **Version the profile.** Tier-2 version 2026.1 is a specific artefact with a signed hash. When the profile revises, every agent previously classified against the earlier version is re-reviewed against the new one. [Chapter 7](07-tier-change-gates-and-risk-register-handoff.md) covers the re-review mechanism.
- **Propose, review, ratify.** Profile changes go through a review that includes `ai-risk-engineer` (level 25) for the residual-risk implication, `ai-governance-analyst` (level 15) for the inventory implication, and the kill-switch owner for the operational implication. The change is logged as a governance event and emitted to [mod-308](../mod-308-audit-attribution-and-action-receipts).

## Anti-patterns

- **Per-agent control negotiation.** If the engineering team's intake conversation reads "what controls would this agent need?" the organisation is not tiering. The intake should read "classify the agent, inherit the tier's profile, and identify any axis that forces an exception."
- **Soft profiles ("usually we do dual-control").** A profile is a hard default. Soft profiles drift toward the weakest actual practice.
- **Omitting the kill-switch owner.** A profile without a named kill-switch owner is a profile that cannot enforce a deadman firing. The owner is a role name; a specific person on rota holds it on any given day, but the role name is the profile field.
- **Retention windows shorter than the regulatory floor.** Tier-4 defaults are enterprise-generic; the regulatory floor (e.g., for financial transaction records, health data, children's data) may force a longer retention window regardless of tier. The profile reconciles upward.
- **Loosening in the HITL contract.** The HITL contract can only tighten the profile's defaults. A contract that single-approvers an action class the profile dual-controls is a classification failure.

## What this chapter does NOT cover

- **The SAIF pillars that encode specific agent-security defaults inside the tier profile** — [chapter 6](06-saif-pillars-as-tier-defaults.md).
- **The tier-change gate that enforces the consistency rules in this chapter** — [chapter 7](07-tier-change-gates-and-risk-register-handoff.md).
- **The HITL contract's primitive mapping** — [mod-306 chapter 1](../mod-306-human-in-the-loop-and-delegation/01-article-14-to-hitl-primitives.md).
- **The policy substrate's semantics** — [mod-303](../mod-303-authorization-and-policy-as-code-for-agents).
- **The audit stream's receipt schema** — [mod-308](../mod-308-audit-attribution-and-action-receipts).

## Summary

- The tier-based control profile has seven fields: identity assurance, scope width, approval gate, review cadence, retention window, replay requirement, kill-switch owner.
- Each tier declares a set of defaults for those seven fields. An agent dropped into a tier inherits the full profile without per-agent re-authoring.
- Tier-1 is a step-change above tier-2 — identity assurance level, retention window length, replay mandate, and ownership of the kill-switch all shift. Tier-4 is a deliberate under-control decision with recorded residual risk.
- The profile binds at three runtime points: attribution context (policy reads the tier field), HITL contract load (contract inherits the profile's defaults), and audit emission (receipts carry the tier field).
- The HITL contract can tighten the profile but cannot loosen it. The policy bundle reads the profile's fields as Rego / Cedar rules.
- Profiles are authored at the organisation level, versioned, and changed through a review that includes the risk engineer, the governance analyst, and the kill-switch owner.

Continue to [chapter 6](06-saif-pillars-as-tier-defaults.md) for the Google SAIF agent-security pillars encoded as tier-specific defaults inside this profile.
