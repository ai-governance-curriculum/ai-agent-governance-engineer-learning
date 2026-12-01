# exercise-04: SAIF agent-security pillars — tier mapping

> Companion to [chapter 6 — SAIF agent-security pillars as tier-specific defaults](../06-saif-pillars-as-tier-defaults.md).

**Estimated effort:** 2.5 hours

## Objective

Extend the tier profiles from exercise-03 with the three SAIF-pillar sections — constrained output, per-session capability caps, boundary enforcement — encoded as tier-specific defaults. Produce the per-tier SAIF-defaults YAML, the Rego rules that enforce the hard caps and the boundary-crossing policies at runtime, and the compliance claim document that composes this module's artefacts with those of adjacent modules.

The deliverable is the organisation's SAIF-aligned agent-security posture, written as *defaults a tier inherits*, not as a cross-cutting policy.

## Scenario

Continue the tier profiles from exercise-03. The organisation has adopted SAIF at a strategic level; the governance engineering team is now operationalising the three agent-specific pillars. The three sample agents from exercise-03 (`billing-assist-01` at tier-2, `security-triage-01` at tier-1, `marketing-draft-01` at tier-4) remain the reconciliation targets.

Three observed incidents in the last year motivate specific caps in the profile (treat these as illustrative; adapt to your organisation's incidents as applicable):

- A tier-3 agent's retrieval index was briefly contaminated by a scraping job that pulled non-vetted content; the agent surfaced an untrusted instruction. Constrained-output defaults must guard against this.
- A tier-2 agent produced 400 near-duplicate outbound drafts in a Friday generation loop; per-session caps must catch this.
- A tier-2 agent's reasoning requested an undocumented MCP server mid-session; boundary-enforcement defaults must deny this.

## Prerequisites

- [Chapter 6](../06-saif-pillars-as-tier-defaults.md) — the three pillars, the tier-by-tier default tables, the cross-pillar interactions.
- [Chapter 5](../05-tier-based-control-profile.md) and exercise-03 — the tier profile these defaults compose with.
- [mod-304](../../mod-304-tool-use-and-mcp-governance) — the MCP server-side schema and tool-registry pinning.
- [mod-302](../../mod-302-non-human-identity-and-oauth-21-for-agents) chapters 4–5 — DPoP / mTLS and the agent-fingerprint claim.
- [Google SAIF](https://safety.google/cybersecurity-advancements/saif/) — the current stable revision. <!-- needs-research: verify current 2026 revision and the specific agent-security guidance published alongside it. -->

## Deliverables

Place under `project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/exercise-04-saif-defaults/`.

1. **`profiles/saif-defaults.tier-01.yaml`** … **`profiles/saif-defaults.tier-04.yaml`** — one YAML per tier, each with three top-level sections (`constrained_output`, `per_session_caps`, `boundary_enforcement`). Fields per section:
   - `constrained_output`: `tool_argument_schema_strictness`, `output_channel_allow_list`, `output_sanitisation_cadence`, `agent_to_agent_passthrough_policy`.
   - `per_session_caps`: `tool_call_count_soft`, `tool_call_count_hard`, `cost_eur_soft`, `cost_eur_hard`, `reachable_hosts_policy`, `data_class_volume_caps`, `autonomy_depth_max_between_checkpoints`.
   - `boundary_enforcement`: `trust_zone_catalogue_required`, `sender_constrained_token_substrates`, `signed_intent_on_cross_zone_reads`, `reasoning_time_scope_escalation_policy`, `retrieval_source_allow_list`.
2. **`policies/constrained-output.rego`** — Rego rules that:
   - Reject tool invocations whose arguments do not match the tool's declared schema (tier 1–3 required; tier-4 recommended).
   - Reject agent outputs destined for a channel not on the tier's allow-list.
   - Reject agent-to-agent passthrough (one agent's raw output used as another agent's prompt) for tier-1 and tier-2.
3. **`policies/per-session-caps.rego`** — Rego rules that:
   - Emit an alert when the session's `tool_call_count` crosses the soft cap and the deadman trigger when it crosses the hard cap.
   - Emit an alert when per-session cost crosses the soft cap; trigger deadman at the hard cap.
   - Deny tool calls to hosts outside the session's `reachable_hosts` allow-list.
   - Deny data reads that would exceed the session's `data_class_volume_caps`.
4. **`policies/boundary-enforcement.rego`** — Rego rules that:
   - Require `token_binding` to be `dpop` or `mtls` for agent-to-tool calls per the tier's substrate list.
   - Require `signed_intent` fields on cross-zone-read receipts for tier-1 and tier-2.
   - Deny reasoning-time scope-escalation attempts (tool calls to tools not in the agent's registered fence); emit a deadman trigger for tier-1.
   - Reject a retrieval source not on the tier's `retrieval_source_allow_list`.
5. **`trust-zones/catalogue.yaml`** — a trust-zone catalogue for the sample agents: zones for the agent core, each MCP server in the fence, each retrieval source, each output surface. Each zone has a declared trust level and the mediation at each boundary. Tier-1 and tier-2 agents require the catalogue; tier-3 recommended; tier-4 optional.
6. **`reconciliation/sample-agent-saif-posture/`** — three sub-directories, one per sample agent, each with:
   - The SAIF-defaults the agent inherits from its tier.
   - Any tightening the agent's own configuration imposes beyond the defaults (and the rationale).
   - The output of running the four `.rego` policies against three runtime scenarios: a normal session, a session that attempts a scope-escalation, and a session that approaches the hard cost cap.
7. **`compliance-claim/saif-posture.md`** — a 1-page document that composes the artefacts from this module (profile, SAIF defaults, tier-change gate) with the adjacent modules (MCP schema from mod-304, DPoP from mod-302, deadman wiring from mod-306, receipt schema from mod-308) into a SAIF-aligned posture claim. The claim is reproducible: an auditor given the claim can traverse to the underlying artefacts and verify each row.
8. **`README.md`** — a 300-word maximum rationale explaining:
   - Which of the three pillars was the hardest to cap defensibly, and what domain-specific calibration the hard-cap values depended on (expect this to be per-session caps, where the specific numbers depend on observed traffic patterns).
   - How the defaults interact with the HITL contract's deadman triggers from [mod-306 chapter 5](../../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md) — specifically which cap-crossings are also deadman triggers.
   - Which pillar is weakest in your current organisation (hypothesise if unknown) and the compensating control strategy.

## Steps

1. **Draft the per-tier SAIF defaults.** Use chapter 6's default tables as the starting point. Calibrate the hard cap numbers for your organisation; where you cannot calibrate, record the chapter-6 generic values and note the calibration as a future task.
2. **Extend the trust-zone catalogue.** Enumerate the trust zones for `billing-assist-01` — agent core, Zendesk MCP, pricing MCP, comms MCP, retrieval index, email output surface. Draw the boundaries.
3. **Encode the Rego rules.** Each `.rego` file targets one pillar; keep them independent so profile changes per pillar are localised. Verify each rule against one compliant and one non-compliant input.
4. **Reconcile the three sample agents.** For each, fetch the tier profile from exercise-03, layer the SAIF defaults from this exercise, run the three runtime scenarios, and record the output.
5. **Trace a worked incident.** Write a short narrative in `compliance-claim/saif-posture.md` that shows how the three illustrative incidents would be caught by the new defaults — which rule fires, which deadman triggers, which audit event emits.

## Acceptance criteria

- Four tier YAMLs with three populated pillar sections each; no `null` fields unless explicitly justified.
- The four `.rego` files enforce each tier's defaults; verified against compliant and non-compliant inputs for every rule.
- The trust-zone catalogue covers the sample agents, with explicit mediation at every boundary.
- Each sample agent's reconciliation shows the inherited defaults and any tightening; the three runtime scenarios produce the expected policy outputs.
- The compliance-claim document composes the module's artefacts with adjacent module artefacts; every row points at a specific file.
- The README explicitly answers the three questions.

## Stretch goals

- Author a *per-session cap alerting dashboard* specification — which metrics are emitted, what thresholds trigger alerts, who the alert routes to by tier.
- Extend the constrained-output policy to include a *lint* step on tool output schemas — the tool registry rejects a tool whose declared schema has `additionalProperties: true` for tier-1 and tier-2 agents.
- Produce a one-page briefing for the `agentic-ai-engineer` peer that explains which SAIF defaults the governance engineer expects them to realise in product-side agent flows (specifically: schema enforcement on tool dispatch, per-session cost tracking, scope-escalation denial callbacks).

## How this fits the capstone

The SAIF defaults layer onto the tier profile from exercise-03. Every agent's runtime stack reads the combined profile at load time. Exercise-05's tier-change gate must emit events when the SAIF defaults change (a revision to a cap, a new trust-zone requirement), and every agent at the affected tier is re-evaluated against the new defaults. SAIF revisions are themselves classification-affecting events.
