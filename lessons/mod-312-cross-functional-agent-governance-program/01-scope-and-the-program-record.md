# Scope, the agent-governance program record, and the council boundary

> **This chapter answers:** the first eleven modules of this track delivered individual control-plane artefacts; what is the *program* that runs on top of them at team scope, what is the durable record a governance engineer signs in this role, and where does this role's authority end relative to the AI governance council, GRC, product management, and the PMO?

## Why a cross-functional program module

Modules 302–311 of this track each specified an **artefact** of the agent-governance control plane:

- the OAuth 2.1 agent-identity profile ([mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents))
- the policy bundle + decision log ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents))
- the MCP server registry + tool fence ([mod-304](../mod-304-tool-use-and-mcp-governance))
- the lifecycle intake + certification + decommission substrate ([mod-305](../mod-305-agent-lifecycle-governance))
- the human-in-the-loop and consent-receipt primitives ([mod-306](../mod-306-human-in-the-loop-and-delegation))
- the tier classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering))
- the action-receipt + immutable audit plane ([mod-308](../mod-308-audit-attribution-and-action-receipts))
- the incident-response and Article 73 projection ([mod-309](../mod-309-agent-incident-response))
- the vendor-positioning record + attestation pack ([mod-310](../mod-310-vendor-landscape-and-build-vs-buy))
- the signed regulatory crosswalk ([mod-311](../mod-311-regulatory-mapping-for-agents))

Each of those artefacts has a technical contract and is defensible on its own terms. None of them, individually, answers the question this module is about: **on a given Tuesday morning, who inside the organisation is accountable for running the agent-governance programme — for taking in new intake requests, scheduling the next certification gate, chasing the open risk-register items, convening the governance council, maintaining the agent registry, running the tier-review cadence, and routing serious incidents to the right regulator-facing filing pipeline — and what is the durable record they hand over at the next quarterly review?**

The answer is a *programme*, not an artefact. A programme is the cadence, the RACI, the review rhythm, and the handoff contracts that cause the artefacts to stay alive. A policy bundle that stops getting reviewed ages into a liability. A registry that stops getting reconciled becomes a fiction. A crosswalk that stops getting refreshed falsifies the organisation's compliance posture. The programme is the discipline that prevents each of those failure modes.

This module writes that discipline. The deliverable is a signed **agent-governance programme record** — one per team or per regulatory perimeter, refreshed on a named cadence, consumed by the AI governance council, the GRC function, the audit function, and the peer / up-stream engineering tracks. A durable observation about this work: **the programme record is read by non-engineers more often than by engineers**. It needs to carry engineering-grade precision (every cadence has a next-fire date, every handoff has an artefact contract, every role has a named owner) while reading cleanly for a legal counsel, a chief risk officer, or a council chair who has fifteen minutes.

## The agent-governance programme record — the central artefact

Every chapter in this module writes into a single durable artefact: the **agent-governance programme record**. One per team scope (an "agent-fleet" or a regulated product line), versioned, refreshed on a named cadence. The record is what a new team-member reads on day one to understand how the programme runs, what the council reads before signing off, what internal audit maps to the organisation's control catalogue, and what the senior architect reviews for coherence across fleets.

The schema (abbreviated — later chapters elaborate each block):

```yaml
agent_governance_program_record:
  record_id: pgm-example-corp-billing-assist-2026-12
  schema_version: "aicg.pgm/1"
  scope: "agent-fleet:billing-assist-eu"
  refresh_date: 2026-12-01
  next_refresh_due: 2027-03-01                        # quarterly default
  reviewer: role:ai-agent-governance-engineer
  reviewer_name: <engineer-name>
  council_chair_name: <council-chair-name>
  council_sign_off_status: pending                    # pending | signed | conditioned

  charter:                                            # see chapter 2
    program_purpose: |
      Operate the agent-governance control plane for the Billing Assist
      agent fleet to the standard required for EU AI Act Article 14/15
      and Colorado SB 24-205 consequential-decision deployments, and
      hand regulator-adjacent evidence to counsel on request.
    program_owner: role:ai-agent-governance-engineer
    program_owner_name: <engineer-name>
    scope_boundaries:
      in_scope:
        - "Agents in the billing-assist product line, all tiers."
        - "Vendor-side attestations consumed by this fleet."
      out_of_scope:
        - "Non-agent LLM features (see llm-application-developer track)."
        - "Model-risk engineering (see ai-risk-engineer)."
    stakeholder_raci: <chapter 2 RACI>

  cadences:                                           # see chapter 2
    - name: intake
      frequency: weekly                               # per-cadence specifics in ch 2
      next_fire: 2026-12-08
    - name: certification_gate
      frequency: bi-weekly
      next_fire: 2026-12-10
    - name: registry_maintenance_reconciliation
      frequency: weekly
      next_fire: 2026-12-05
    - name: tier_review
      frequency: quarterly
      next_fire: 2027-01-15
    - name: incident_review
      frequency: weekly_plus_on_trigger
      next_fire: 2026-12-04
    - name: release_assurance_handoff
      frequency: per_release
      next_fire: on-next-release
    - name: council_briefing
      frequency: monthly
      next_fire: 2026-12-18

  council_items:                                      # see chapter 3
    pending:
      - item_id: cnc-2026-12-003
        title: "Tier-1 escalation request: Billing Assist auto-refunds under €5"
        decision_class: tier_escalation
        one_pager_ref: "one-pagers/cnc-2026-12-003.md"
        decision_log_ref: null
    closed:
      - item_id: cnc-2026-11-012
        title: "Approve Zendesk MCP server addition (vendor-side attestation tier-2)"
        decision_class: mcp_server_onboarding
        decision_log_ref: "decision-log/cnc-2026-11-012.yaml"

  agent_cards:                                        # see chapter 4
    index:
      - agent_id: agt-billing-assist-eu
        card_ref: "cards/agt-billing-assist-eu.md"
        card_schema: "huggingface-model-card + aicg-agent-governance-slice/1"
        tier: 2
        last_reviewed: 2026-11-20
      - agent_id: agt-billing-assist-us
        card_ref: "cards/agt-billing-assist-us.md"
        card_schema: "huggingface-model-card + aicg-agent-governance-slice/1"
        tier: 2
        last_reviewed: 2026-11-20

  handoff_contracts:                                  # see chapters 5-6
    - with_role: ai-governance-analyst                # level 15
      cadence: weekly
      contract_ref: "handoffs/ai-governance-analyst.yaml"
    - with_role: ai-risk-engineer                     # level 25
      cadence: bi-weekly
      contract_ref: "handoffs/ai-risk-engineer.yaml"
    - with_role: agentic-ai-engineer                  # peer, level 30
      cadence: per_release
      contract_ref: "handoffs/agentic-ai-engineer.yaml"
    - with_role: agent-platform-engineer              # peer / next-up, level 40
      cadence: monthly_plus_on_platform_change
      contract_ref: "handoffs/agent-platform-engineer.yaml"
    - with_role: ai-evaluation-engineer               # peer / next-up, level 35
      cadence: per_release
      contract_ref: "handoffs/ai-evaluation-engineer.yaml"
    - with_role: senior-ai-governance-architect       # level 50
      cadence: quarterly
      contract_ref: "handoffs/senior-ai-governance-architect.yaml"

  certifications_roster:                              # see chapter 7
    - person: <engineer-name>
      role: ai-agent-governance-engineer
      held:
        - iapp-aigp:              { awarded: 2025-09, renewal_due: 2027-09 }
        - iso-42001-lead-implementer: { awarded: 2026-03, renewal_due: 2029-03 }
      in_progress:
        - forhumanity-iiaa:       { enrolled: 2026-11, expected_award: 2027-05 }

  signature:
    alg: ES256
    kid: aicg-pgm-2026-11
    value: <sig>
```

The record is signed by the engineer at the quarterly refresh and separately countersigned by the AI governance council chair. The engineer's signature attests that the cadences fire, the artefact pointers resolve, the handoffs are current, and the certifications roster is accurate. The council's countersignature attests that the programme is operating at the standard the organisation has set — the strategic equivalent of the engineer's operational attestation.

## The seven surfaces, the sixth role: the programme

[Mod-311 chapter 1](../mod-311-regulatory-mapping-for-agents/01-scope-and-the-legal-counsel-boundary.md) named seven control-plane surfaces (identity, authorization, tool-use, lifecycle, oversight, audit, incident) and three cross-cutting threads (tiering, vendor attestation, programme). Modules 302–309 own the seven surfaces one by one. [Mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) owns tiering. [Mod-310](../mod-310-vendor-landscape-and-build-vs-buy) owns vendor attestation. This module owns the third cross-cutting thread — **programme** — the engineering motion that keeps all seven surfaces alive.

That phrasing matters. A module that reads as "the human-process one" sounds like non-engineering soft-skills content; this module is not that. Programme craft at a governance-engineer level is as technical as policy-as-code: it is schema design for the record above, CI-gated refresh enforcement, cross-role artefact contracts, and operational cadence instrumentation. The programme record is the control the governance council enforces; its CI gate is what fails the next release when a cadence is overdue.

## The three programme-level artefact types

Every chapter in this module produces artefacts that fall into one of three categories, each with a specific reader:

1. **The programme record itself** — the YAML above, versioned in the governance repository. Read by: the engineer, the council, the architect, internal audit.
2. **Per-item decision artefacts** — the council one-pagers ([chapter 3](03-governance-council-pre-read-one-pager-decision-log.md)) and their matched decision-log entries. Read by: the council at the moment of decision; counsel, audit, and regulator-facing filing authors afterwards.
3. **Per-agent governance cards** — the agent-governance slice of a model / system / dataset card ([chapter 4](04-agent-governance-slice-of-model-card.md)). Read by: internal and external reviewers who want to see one agent from end to end — a council member who wants to prepare for a decision, an auditor reproducing coverage, a procurement reviewer evaluating one specific agent for a new customer, a researcher reading a published card for comparability.

A programme that produces only (1) is an inventory with no evidence trail; a programme that produces only (2) is a decision-log with no operating cadence; a programme that produces only (3) is a documentation set with no control plane. All three are required.

## The AI governance council boundary

This is the single boundary that a team-scope governance engineer most often draws badly. Confusing it means either (a) the engineer becomes a decision-maker on questions the council was convened to decide, exposing the organisation to risk the engineer is not accountable for, or (b) the council is given raw operational data it cannot act on, becomes a rubber stamp, and the risk decisions it was convened for drift back onto the engineer by default. Both are common.

The division:

- **This role writes the operating evidence; the council makes the risk decisions.** The engineer hands the council a pre-read deck ([chapter 3](03-governance-council-pre-read-one-pager-decision-log.md)) and a one-pager per agent system under review. The council consumes the operating evidence and decides: approve / condition / reject the tier escalation, approve / condition / reject the new MCP server, approve / condition / reject the vendor renewal, accept / reject the gap-remediation prioritisation. Those decisions are captured in the decision log whose template chapter 3 specifies.

- **The engineer does NOT vote on the council's decisions.** The engineer attends to answer questions and to record the decision accurately. The engineer's accountability is the accuracy of the operating evidence and the fidelity of the decision log, not the direction of the decision. If the council approves something the engineer personally disagreed with, the engineer records the decision and operates to it; the engineer's dissent is recorded in the decision log as context, not as a veto.

- **Conversely, the council does NOT edit the schema of the programme record or the control plane.** The council is a decision body; it is not a control-plane author. If the council disagrees with the programme's cadence or RACI, the correct motion is to raise the concern as a decision item for the engineer to action in the next refresh — not to directly edit the YAML.

### Where the council's authority ends

The council owns risk decisions at *its* altitude — tier escalations, use-case greenlights for high-risk deployments, acceptance of residual risk documented in the risk register, prioritisation of gap remediation, go / no-go on new regulatory jurisdictions. It does NOT own:

- **Legal determinations.** Whether the organisation is a *provider* or a *deployer* under EU AI Act Article 25, whether a specific use-case falls under Annex III, whether a given processing qualifies for a GDPR Article 22(2) exemption — these are counsel's calls. The council consumes counsel's determination.
- **Policy-source edits.** If the oversight policy is wrong, the council does not edit Rego. It raises the gap as a decision item; the engineer makes the change; the council re-reviews.
- **Platform implementation choices.** How the OAuth AS or the MCP registry is implemented at the enforcement layer is `agent-platform-engineer` (level 40) territory. The council's decision is "we require this surface"; the implementation is engineering's.
- **Incident operational handling.** Live incident response is SecOps / DFIR; the council is briefed on serious incidents at the incident-review cadence after containment, and owns the post-incident risk acceptance or risk re-assessment.

### Two worked boundaries

**Boundary 1 — "should we deploy the auto-refund capability to Billing Assist tier-1?"** The engineer's answer is to produce the one-pager with the current tier-2 evidence, the capability-fence proposal that would make tier-1 operation defensible (reduced blast radius via the €5-per-action cap, explicit mod-306 CIBA fallback for any customer with outstanding disputes, additional mod-308 action-receipt detail), the open gaps (the Zendesk MCP vendor-side attestation is still tier-2 per mod-310), and the handoff recommendation to the council. The engineer does **not** write "approve" in the pre-read. The council decides; the decision-log entry captures the outcome and any conditions.

**Boundary 2 — "the Thursday certification-gate cadence slipped three weeks in a row because of release pressure; what do we do?"** The engineer's answer is to escalate to the programme owner's manager via the programme record's `cadence_drift_escalation` entry (an escalation path the charter in [chapter 2](02-program-charter-and-cadences.md) defines), to open a decision item for the council — "accept the drift and document the expanded risk window, or re-stagger the cadence against release cadence" — and to update the programme record once the council decides. The engineer does **not** silently absorb three weeks of certification debt without surfacing it; a silent drift that the council never sees becomes a governance failure the engineer owns alone.

## What this role writes, what other roles write — the full map

The boundary with the council is the headline boundary, but the module also sits across six adjacent role boundaries. The full map (expanded in [chapters 5–6](05-handoff-contracts-with-analyst-and-risk-engineer.md)):

| Role | Level | What they own | What this role hands them | What they hand back |
|------|-------|---------------|---------------------------|---------------------|
| [`ai-governance-analyst`](../../../ai-governance-analyst-learning) | 15 | Daily intake processing, registry maintenance, cadence operation, inventory reconciliation, first-draft impact assessments | Schema updates, cadence updates, exception routing rules, escalation criteria | Weekly reconciliation receipts, drift reports, exception packages requesting schema or policy change |
| [`ai-risk-engineer`](../../../ai-risk-engineer-learning) | 25 | Model-side risk measurement, red-team, harm-model, guardrail-effectiveness reports | Agent-specific evidence contract for the risk register, the per-tier evaluation requirements, the harm-model shape expected at the certification gate | Risk-register updates, safety-eval reports, guardrail-effectiveness evidence feeding into the mod-305 certification bundle |
| [`agentic-ai-engineer`](../../../agentic-ai-engineer-learning) | 30 peer | Agent implementation, product wiring, tool-call glue, prompt scaffolding | Identity profile, policy contract, MCP registry, HITL primitives, action-receipt schema the agent must emit | Agent configuration, per-release manifest pointing to the identity profile and policy bundle versions in use |
| [`ai-evaluation-engineer`](../../../ai-evaluation-engineer-learning) | 35 peer / next-up | Release-assurance methodology, regulator-facing evidence shape, immutable evidence bundles | Agent-specific evidence contract, the tier-gated oversight requirements, the regulatory-crosswalk rows the release-assurance bundle must satisfy | The release-assurance bundle, the evidence pack format, the pre-release attestation |
| [`agent-platform-engineer`](../../../agent-platform-engineer-learning) | 40 peer / next-up | Platform implementation of all seven surfaces (OAuth AS, PDP, MCP registry, audit pipeline) | Policy contract, enforcement requirements per surface, tier-gated feature flags, incident-response integration points | The platform's technical attestation, enforcement-gate telemetry, the platform-change advance-notice feed |
| [`senior-ai-governance-architect`](../../../senior-ai-governance-architect-learning) | 50 | Control-library architecture across fleets, cross-jurisdiction reconciliation, programme-coherence review | Programme record, aggregate gap findings across fleets, cross-fleet architecture concerns raised by this programme | Architecture guidance, cross-fleet control-library updates, programme-coherence findings |

Each of these handoffs has a formal **artefact contract** — a YAML schema defining what each side produces, what each side consumes, and what the cadence of exchange is. [Chapters 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) and [6](06-handoff-contracts-with-platform-and-higher-tracks.md) write those contracts.

## The six cadences — a preview

[Chapter 2](02-program-charter-and-cadences.md) specifies each cadence in detail. The preview:

1. **Intake cadence** — new agent / new tool / new MCP server / new data source. Default weekly. Produces a registered intake record per [mod-305 ch 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md).
2. **Certification-gate cadence** — the gate from [mod-305 ch 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md). Default bi-weekly. Produces a signed certification bundle or a rejection with remediation path.
3. **Registry-maintenance cadence** — reconciling live agents against the registry, flagging orphans, flagging stale attestations. Default weekly. Produces a reconciliation receipt and drift tickets.
4. **Tier-review cadence** — the tier-record review from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering). Default quarterly, plus on-trigger. Produces tier-change proposals for the council.
5. **Incident-review cadence** — review open / recent incidents from [mod-309](../mod-309-agent-incident-response), route serious-incident projections to counsel, back-feed regression fixtures. Default weekly, plus on-trigger.
6. **Release-assurance handoff cadence** — handoff to [`ai-evaluation-engineer`](../../../ai-evaluation-engineer-learning) ahead of each release. Produces the evidence contract and consumes the release-assurance bundle.

Plus, as a composition surface, a seventh:

7. **Council-briefing cadence** — default monthly, convened out-of-cycle on trigger (serious incident, regulator query, major tier escalation).

The CI gate fails the governance repository build if any cadence is overdue past its `next_fire + grace_window`. Silent drift is the failure mode this gate exists to prevent.

## Programme refresh — the quarterly rhythm and the trigger set

The programme record refreshes on a 90-day default cadence. Each refresh:

1. Walks every cadence's `last_fire` and confirms it matches the running operational log.
2. Walks every handoff contract and confirms both sides' artefacts are current.
3. Walks every agent card's `last_reviewed` field; any card older than 90 days is flagged for re-review.
4. Walks every open council item older than 60 days and flags it as aging.
5. Re-signs the record; routes the countersignature request to the council chair.

Out-of-cycle refresh triggers:

- Any serious incident whose RCA changes the policy contract or the tier record.
- Any regulatory-crosswalk refresh ([mod-311 ch 9](../mod-311-regulatory-mapping-for-agents/09-authoring-the-crosswalk-table.md)) that changes a `covered` cell to a `partial` or `gap`.
- Any vendor renewal that changes a vendor-attestation tier ([mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md)).
- Any platform change that alters an enforcement-surface guarantee.
- Any role turnover on the programme-owner line.

A programme that does not refresh on trigger ages into a fiction; the CI gate enforces the 90-day cap, and the trigger list is explicit in the charter so that the engineer and the council know what fires it.

## Anti-patterns

- **The programme is a Slack channel, not a record.** A programme whose only durable artefact is a chat log is a programme no new team-member can onboard into, no auditor can read, and no council member can prepare for. The programme record is the control; the chat is operational texture.
- **One compound cadence.** "We review things when they come up" is not a cadence. Each of the six cadences has a distinct consumer (council, counsel, platform, evaluation engineer, analyst) and a distinct artefact; merging them averages out when any one is slipping.
- **Engineer-votes-on-decisions.** An engineer who signs decisions the council was convened to make exposes the organisation to a risk the engineer cannot carry. The council decides; the engineer records.
- **Council-edits-the-schema.** A council that edits the programme YAML is a council that is doing the engineer's job and simultaneously losing its own; the division is strict in both directions.
- **One card per model, no card per agent.** A model-card inherited from upstream does not describe the agent that wraps it. The agent-governance card ([chapter 4](04-agent-governance-slice-of-model-card.md)) is the artefact for the agent; the model card is one of its inputs.
- **Handoff by goodwill.** A handoff that relies on the receiving role remembering to look at the governance repository is an un-contract. Every handoff has a contract, a cadence, and an artefact exchange.
- **Certifications as vanity.** The certifications roster is operational — it is how the organisation demonstrates competency to counsel, to procurement, and to regulated customers. A certifications portfolio sized for personal CV value instead of the portfolio the role actually requires wastes team budget; [chapter 7](07-certifications-portfolio.md) is about picking the right four or five, not the longest list.
- **Programme runs orthogonal to the risk register.** If the programme's gap list and the enterprise risk register tell different stories, one of them is wrong. [Chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) specifies the artefact exchange with the ai-risk-engineer that keeps the two synchronised.
- **No programme-level CI.** A programme whose cadences are tracked in a calendar instead of in a CI-gated repository will drift at exactly the moment release pressure is highest. The gate is the control.

## What this chapter does NOT cover

- **The charter template and the six cadences in detail** — [chapter 2](02-program-charter-and-cadences.md).
- **The council pre-read, one-pager, and decision-log template** — [chapter 3](03-governance-council-pre-read-one-pager-decision-log.md).
- **The agent-governance slice of a model / system / dataset card** — [chapter 4](04-agent-governance-slice-of-model-card.md).
- **Handoff contracts with the ai-governance-analyst and ai-risk-engineer** — [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md).
- **Handoff contracts with the agentic-ai-engineer, ai-evaluation-engineer, agent-platform-engineer, and senior-ai-governance-architect** — [chapter 6](06-handoff-contracts-with-platform-and-higher-tracks.md).
- **Certifications portfolio — AIGP, CIPP, ForHumanity IIAA, ISO/IEC 42001 LI/LA — and the employer-segment signal map** — [chapter 7](07-certifications-portfolio.md).
- **Shared certifications vocabulary with ai-risk-engineer (BABL AI, ISO/IEC 42001) and the wider governance function** — [chapter 8](08-shared-vocabulary-with-risk-engineer-and-wider-governance.md).

## Summary

- The deliverable of this module is a signed, versioned **agent-governance programme record** — one per team or regulated product line — composed of a charter, six operating cadences, a council-item index, an agent-card index, a handoff-contract set, and a certifications roster.
- The record is signed by the engineer and countersigned by the AI governance council chair. The two signatures are distinct because the two responsibilities are distinct — the engineer attests to operating accuracy; the council attests to strategic acceptance.
- The engineer writes the operating evidence; the council makes the risk decisions. The engineer does not vote on the council's decisions, and the council does not edit the programme's schema.
- Six operating cadences compose the programme: intake, certification gate, registry maintenance, tier review, incident review, release-assurance handoff; a seventh council-briefing cadence sits on top.
- Six formal handoff contracts sit across role boundaries: analyst (level 15), risk engineer (level 25), agentic engineer (peer), evaluation engineer (peer / next-up), platform engineer (peer / next-up), senior architect (level 50).
- The programme record refreshes quarterly by default plus on a named trigger set; CI gates the repository build on cadence overdue.
- The programme is the sixth role of the control plane — the engineering motion that keeps the other seven surfaces alive.

Continue to [chapter 2](02-program-charter-and-cadences.md) for the programme charter template and the six operating cadences in detail.
