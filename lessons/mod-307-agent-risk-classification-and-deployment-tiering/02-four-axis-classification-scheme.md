# The four-axis classification scheme

> **This chapter answers:** what are the four axes an agent is classified on, how is each axis scored band-by-band so that two reviewers with the same intake record produce the same classification, how do the four axis bands aggregate into a single tier, and how is the resulting record shaped so that downstream policy / HITL / audit / retention layers can read it mechanically?

## Why four axes and not one

A single-tier scheme — "high / medium / low" — hides at least one of the four decisions you must make about an agent before you can generate a control profile. Consider two agents:

- Agent A reads public web pages and drafts marketing copy. The maximum impact of a single misuse is an off-brand sentence posted in a review queue. It uses one tool, has no network reach into private systems, and sees only public data.
- Agent B reads one internal design document and drafts an *internal* summary for one engineer. The maximum impact of a single misuse is a confidential paragraph leaked to the wrong internal channel. It uses one tool, has no network reach into private systems, and sees internal (but not regulated) data.

Under a single-tier scheme these are both "low." They are *not* governable with the same control profile. Agent A can tolerate weak identity assurance on the reviewer; Agent B requires a human who holds the internal-data category in their current role. Agent A's receipts can be purged after 30 days; Agent B's must survive the confidentiality review window. The single tier hid the data-sensitivity axis entirely.

Four axes separate the decisions that produce *different* control profiles. The axes are:

1. **Capability** — what the agent can do.
2. **Blast radius** — how bad a single misuse could be.
3. **Autonomy level** — how independent of a human the action chain is.
4. **Data sensitivity** — what class of data the agent is allowed to see.

Each is scored independently; each produces a *band* on an integer scale; the bands aggregate into a tier. The next five sections are the per-axis rubric.

## Axis 1 — capability

The capability axis measures *what primitives the agent can invoke*. It is a function of the agent's configuration, not its intent. Two agents with the same fence have the same capability band even if one is purpose-built for a narrow task and one is a general chatbot.

Five sub-dimensions compose the band:

- **Reasoning.** Can the agent plan multi-step, or is it a single-shot prompt → reply?
- **Tool use.** Does the agent invoke tools? If so, how many, and what classes (read-only / write / destructive)?
- **Code execution.** Can the agent execute arbitrary code? In a sandbox? Against production resources?
- **Network reach.** Can the agent make outbound network calls? To the public internet? Into VPC-internal services?
- **Autonomy depth.** How many consecutive actions can the agent take without a human-in-the-loop checkpoint?

These sub-dimensions are *inputs* to the band — the band is a scalar the tier can key off. The mapping:

| Band | Shape | Typical configuration |
|---|---|---|
| **C1** | Autonomous agentic | Open-ended tool invocation (general-purpose MCP registry), code execution (sandboxed or unsandboxed), outbound network reach, autonomy depth ≥ 10 steps without approval |
| **C2** | Assisted-action | Narrow tool fence (≤ 10 declared tools), sandboxed code execution only, limited network reach (specific hosts), autonomy depth 3–5 steps |
| **C3** | Scoped-action | Read-mostly tools (≤ 5 declared), no code execution, no outbound network, autonomy depth 1–2 steps |
| **C4** | Reasoning-only | No tools, no code, no network, single-shot prompt → reply |

Band C1 is the most-capable; band C4 is the least. That direction matches the tier direction — lower-numbered bands drive stricter controls because stricter controls are warranted for higher capability.

Two scoring rules the rubric must enforce:

- **The fence is the ceiling.** Capability is measured against what the agent *can* invoke, not what it *typically* invokes. If the fence includes `mcp://aws/iam.policy.update`, the agent is C1-or-C2 even if the last 90 days of traffic was 100% read calls. Capability-by-usage is a trap that retroactively discovers an agent was mis-tiered the moment it exercised its fence.
- **Code execution is a step-change, not a sub-score.** Agents that can execute code — even sandboxed — jump at least one band compared to pure tool-use agents. Code execution opens the fence to tool-equivalents the registry cannot see. [mod-304 chapter 6](../mod-304-tool-use-and-mcp-governance) covers the control shape; the classification implication is that `code_execution: enabled` pushes the agent into C2-or-above almost always.

## Axis 2 — blast radius

The blast-radius axis measures *the worst-case impact of a single misuse of the agent*. It is a function of the actions the agent can take at the *far end of its tool fence*. Four sub-dimensions:

- **People affected.** How many distinct individuals are impacted by a worst-case single action? Scope-up is the usual escalation: one person → a team → an organisation → many organisations → the public.
- **Reversibility.** Can the action be undone, and at what cost? A credit transferable, an email sent, an irreversible schema change, a public post, a legal filing.
- **Financial exposure.** The monetary magnitude of worst-case harm from a single action: € zero → < €1k → < €100k → €100k+ → unbounded.
- **Safety-of-life.** Could a single misuse produce bodily harm or material safety consequence? Yes / no is sufficient; yes pins the band regardless of the other sub-dimensions.

| Band | Shape | Example far-end action |
|---|---|---|
| **B1** | Safety-of-life, systemic, irreversible | Medical dosing, process-safety-automation override, critical-infrastructure control, fraud model with no reversal path, large-scale public communication (press release) |
| **B2** | Many-person, high financial, bounded reversibility | External communication to a customer list, payment transfer over organisational threshold, production write that is rollback-able but with window |
| **B3** | Few-person, bounded financial, reversible | Internal email, per-ticket refund up to defined cap, internal-only document write |
| **B4** | Single-person or none, zero financial | Read-only, personal draft the user is the sole consumer of, sandbox-only output |

The rubric's load-bearing rule: **safety-of-life or legal-compliance exposure pins the agent at B1 regardless of the other sub-dimensions.** An agent whose single-misuse worst case is a reportable regulatory incident or physical harm is B1 even if the per-action financial exposure is modest.

A second rule, equally load-bearing: **"blast radius" is measured on the far end of the fence, not on the current call.** An agent whose fence contains `mcp://payments/transfer.execute` is B1-or-B2 whether or not that tool has ever been invoked. The tool's presence in the fence is what creates the blast-radius exposure; the governance engineer does not wait for the first invocation to observe it.

## Axis 3 — autonomy level

The autonomy axis measures *how independent of a human the action chain is*. It is the axis that most frequently wants to be judged against intent ("we expect it to usually be supervised") and most frequently must be scored against configuration. The sub-dimensions:

- **Trigger.** Who initiates the agent — a human prompt in a chat UI, a scheduled job, an inbound webhook, a long-running subscription?
- **In-session oversight.** Is there a human reading each step as it happens, or only the final output?
- **Approval gates.** Which action classes require approval before execution? (See [mod-306 chapter 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md).)
- **Review cadence.** Are the agent's outputs reviewed per action, per session, per day, per week, never?

| Band | Shape | Oversight configuration |
|---|---|---|
| **A1** | Unsupervised, high cadence | Scheduled or always-on, no human reads individual actions, no approval gates on write-class actions, review cadence weekly-or-slower |
| **A2** | Scheduled with batch review | Scheduled, batch review of actions in a window (hourly / daily), approval gates only on specific action classes |
| **A3** | Assisted-action | Human-initiated or event-triggered, approval gates on all write-class actions, human reads final output per session |
| **A4** | Advisor | Human-initiated, agent produces proposals only (no write actions), human approves and executes |

The rubric's load-bearing rule: **a scheduled trigger alone forces at least A2.** An agent that is initiated without a human in the request path cannot be A3 or A4 — nobody is present at session-start. The exception is an agent triggered by a signed event the governance engineer has treated as a human-presence proxy (e.g., a customer-submitted form); in that case the band is A3 and the classification record must identify the proxy explicitly.

The autonomy band interacts strongly with the HITL contract from [mod-306](../mod-306-human-in-the-loop-and-delegation). The contract is the *mechanism* by which oversight is engineered; the autonomy band is the *classification* of how much oversight is present. The two must be consistent — a tier-3 autonomy band with no approval gate configured is a failed classification, caught at the control-profile check in [chapter 5](05-tier-based-control-profile.md).

## Axis 4 — data sensitivity

The data-sensitivity axis measures *the classification of the data the agent is allowed to see*. "Allowed to see" is the fence-level question again — what data classes are reachable through the tools in the agent's fence and through the prompts the agent processes.

The axis follows a conventional four-level classification used by most enterprises; organisations with their own data classification policy map this axis onto their own levels.

| Band | Shape | Examples |
|---|---|---|
| **D1** | Regulated / special-category | GDPR Article 9 special-category personal data (health, biometric, political, union, sexual orientation, religion), PCI cardholder data, PHI under HIPAA, export-controlled technical data, children's data under COPPA / GDPR Recital 71 |
| **D2** | Confidential | Non-public commercial information, source code, M&A material, security configuration, non-public personal data not falling into D1 |
| **D3** | Internal | Not public, but ordinary business information with no explicit confidentiality obligation |
| **D4** | Public | Published or otherwise freely redistributable |

The rubric's load-bearing rules:

- **Regulated-data presence anywhere in the fence pins the axis at D1.** The agent that can read one health record is D1 even if it ordinarily reads inventory data.
- **Mixed-classification data in the agent's context window lifts the band to the highest classification present.** If the agent's prompt pipeline composes internal data with confidential data, the agent operates at D2 in-session. The classification is a function of the *maximum* class reachable, not the modal class.
- **Prompt content is in-scope.** Data flowing into the agent's prompt from an upstream retrieval layer counts. A chatbot that reads public FAQ but whose retrieval index contains a confidential handbook is D2 — the agent cannot promise not to surface the handbook content because the retrieval layer, not the agent, decides what is in-context.

The data-sensitivity band is strongly coupled to retention, replay, and regulatory-mapping concerns. [mod-311](../mod-311-regulatory-mapping-for-agents) is the per-jurisdiction cross-walk; the classification feeds it.

## Aggregation — the max rule

An agent's *tier* is the single integer the downstream control profile keys off. The aggregation rule is explicit:

> **The tier equals the lowest-numbered (i.e., strictest) band of the four axes, adjusted upward only by documented exception.**

Pseudocode:

```python
def tier_from_axes(axes: Axes) -> int:
    base = min(axes.capability, axes.blast_radius, axes.autonomy, axes.data_sensitivity)
    return base  # one tier per base; exceptions produce documented overrides
```

The max-of-strictness rule (equivalently, min-of-band-number if bands are 1 = strictest) is the correct default because *controls do not average*. An agent with capability C2, blast-radius B1, autonomy A3, data-sensitivity D3 is *not* tier-2.5; it is tier-1, because the control profile for blast-radius B1 is the profile the agent needs. Averaging the bands — a common trap in home-grown schemes — produces a profile with insufficient controls on the single axis that carries the systemic risk.

Two accepted exceptions:

- **Documented downgrade from the max rule.** An agent whose B1 score comes from a tool that is approval-gated at dual-control-plus-cooldown, and whose capability is otherwise C3, *may* be tiered lower than its B1 band would imply — but the downgrade must name the compensating control, the responsible approver, and a re-review date. The tier-change gate in [chapter 7](07-tier-change-gates-and-risk-register-handoff.md) is where the downgrade is recorded.
- **Documented upgrade on grounds not captured by the axes.** If a regulator has designated the agent's deployment context as subject to a specific enhanced-oversight obligation, the tier is upgraded regardless of axis bands. The upgrade is recorded with the regulatory citation.

Both exceptions are *documented* — a classification record that names an exception without the citation or compensating control is an invalid record.

## The classification record schema

The record is signed, version-controlled, and keyed to the agent's lifecycle identifier (see [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md) for the identifier shape). The shape:

```yaml
---
agent_id: billing-assist-01
classification_version: 2026.1
evaluated_at: 2026-03-15T09:30:00Z
evaluator: alice@company (ai-agent-governance-engineer)
axes:
  capability:
    band: C2
    sub_dimensions:
      reasoning: multi_step_planning
      tool_use:
        fence:
          - mcp://zendesk/ticket.read
          - mcp://zendesk/note.write
          - mcp://pricing/query
          - mcp://comms/email.send
        write_class_count: 2
      code_execution: disabled
      network_reach: none  # fence-mediated only
      autonomy_depth_max_steps: 4
    rationale: "Four declared tools, two write-class, no code, no network; autonomy depth capped by HITL contract at 4 before approval gate."
  blast_radius:
    band: B2
    sub_dimensions:
      people_affected: per_customer
      reversibility: refund_within_30_days
      financial_exposure_eur_max: 200
      safety_of_life: false
    rationale: "External email to a single customer; refunds capped at €200 per approval; reversible within 30 days."
  autonomy:
    band: A3
    sub_dimensions:
      trigger: human_initiated_via_zendesk
      in_session_oversight: final_output_review
      approval_gates:
        - action_class: external_email
          mode: dual_control
        - action_class: refund_over_threshold
          mode: dual_control
      review_cadence: per_session
    rationale: "Assisted-action with approval gates on external communication and above-threshold refunds."
  data_sensitivity:
    band: D2
    sub_dimensions:
      classifications_in_scope:
        - internal
        - confidential  # customer billing records
      regulated_categories_in_fence: []
      retrieval_scope: zendesk_tickets_last_90d
    rationale: "Billing records and customer notes are confidential; no GDPR special-category data in fence."
tier: 2
tier_rationale: "min(C2, B2, A3, D2) = 2. No documented exception."
signature:
  alg: ES256
  value: ...
```

Three requirements the schema must enforce:

1. **Every axis has a `rationale` string.** Without the rationale, the tier is not auditable — a reviewer two years from now cannot verify why the band was scored. Rationale is the field that survives personnel turnover.
2. **Every tier field has either a max-rule derivation or a documented exception.** A `tier: 2` with no `tier_rationale` is an invalid record.
3. **The record is signed.** The classification is a durable artefact that gates downstream enforcement; an unsigned record is not acceptable for audit.

## Re-classification triggers

The classification is not static. Five triggers force re-evaluation:

- **Fence change.** A tool added or removed from the agent's fence — the capability band and / or blast-radius band may shift.
- **Scope change.** A new data source added to the agent's retrieval pipeline — the data-sensitivity band may shift.
- **Autonomy change.** A HITL control added, removed, or weakened — the autonomy band may shift.
- **Calendar.** Tier-1 and tier-2 agents are re-classified at least annually even without a configuration change, to catch drift in the environment around the agent (new regulatory obligations, changed data classifications, new threat findings).
- **Incident.** A confirmed incident involving the agent — [mod-309](../mod-309-agent-incident-response) — forces a re-evaluation as part of the post-incident review.

The mechanism by which a re-evaluation becomes a tier change is [chapter 7](07-tier-change-gates-and-risk-register-handoff.md). The bands may change on any of these triggers; the *tier* changes only through the gate.

## Anti-patterns

- **Averaging the axes.** The agent with one B1 axis is a B1-tier agent, not a B2.5. Averaging is the single most common mis-classification pattern and it always under-controls the systemic-risk axis.
- **Scoring on current usage, not fence.** "The agent only uses the read tools in practice" is not a classification statement; it is a *telemetry* statement. The fence is the ceiling; score against the ceiling.
- **Omitting the rationale field.** A classification without per-axis rationale is not an auditable record.
- **Treating the agent as the sum of its tools.** The data-sensitivity axis requires looking at the *composition* of the agent's context window — retrieval sources, prompt inputs, upstream data — not just the tools' individual classifications.
- **Running the classification once, forever.** The five re-classification triggers exist because agent configurations drift. A classification record from two years ago is a historical record, not a current one; downstream controls reading it have no idea they are reading history.

## What this chapter does NOT cover

- **The OWASP Agentic AI threat catalog crosswalk that defends why four axes are the correct number** — [chapter 3](03-defending-axes-against-owasp-agentic-threats.md).
- **The shape templates from Anthropic RSP, OpenAI Preparedness, and DeepMind FSF that inform the band thresholds** — [chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md).
- **The seven-field control profile a tier binds to** — [chapter 5](05-tier-based-control-profile.md).
- **SAIF pillars encoded as per-tier defaults** — [chapter 6](06-saif-pillars-as-tier-defaults.md).
- **The tier-change gate, audit emission, incident tripwire, and risk-register handoff** — [chapter 7](07-tier-change-gates-and-risk-register-handoff.md).

## Summary

- Four axes — capability, blast radius, autonomy, data sensitivity — are scored independently against explicit rubrics. Fewer axes hide a decision; more axes collapse into subjective scoring.
- Each axis produces a band on a 1–4 integer scale, with 1 the most-constrained (strictest control) and 4 the least.
- The agent's tier equals the strictest axis band, not the average. Controls do not average; the single B1 axis is the tier-determining axis.
- The classification record is signed, carries per-axis rationale, and is the single artefact downstream controls key off.
- Re-classification is triggered by fence changes, scope changes, autonomy changes, calendar, and incidents. The tier moves through the gate in [chapter 7](07-tier-change-gates-and-risk-register-handoff.md), never ad hoc.

Continue to [chapter 3](03-defending-axes-against-owasp-agentic-threats.md) for the OWASP Agentic AI threat-catalog crosswalk that defends the axis choice.
