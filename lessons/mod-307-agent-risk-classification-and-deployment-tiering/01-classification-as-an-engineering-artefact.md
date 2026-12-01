# Risk classification as an engineering artefact

> **This chapter answers:** why is agent risk classification a product deliverable rather than a spreadsheet exercise, where does the classification record sit relative to the identity, policy, HITL, audit, and incident-response controls the rest of the track engineers, which peer role writes the risk register the classification feeds, and where is the hard boundary with frontier-model dangerous-capability evaluation?

## Why classification exists at all

Every chapter up to this point in the track engineered a *control*. [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) engineered the identity substrate; [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) engineered the policy layer; [mod-304](../mod-304-tool-use-and-mcp-governance) engineered the tool-registry and MCP boundary; [mod-305](../mod-305-agent-lifecycle-governance) engineered the lifecycle intake; [mod-306](../mod-306-human-in-the-loop-and-delegation) engineered the human-oversight primitives. Each module's exercises produced a specific artefact that an auditor could read — a token profile, a Rego bundle, an MCP server allow-list, an intake record, a HITL contract.

The problem this module solves: *none of those controls know, by themselves, how strict to be for a given agent*. The policy layer can deny any tool call; it does not know which tool calls to deny by default. The HITL contract can require dual-control; it does not know which agents' external-communication attempts require dual-control and which agents' do not. The retention policy can keep action receipts for a year or a day; it does not know which agents' receipts need to survive a regulatory look-back.

Risk classification is the upstream record that *parameterises* every one of those controls. It is the single artefact that answers:

- What capabilities does this agent have?
- How bad could the worst outcome of a single misuse be?
- How much human-in-the-loop is already in the shape of the deployment?
- What class of data is the agent allowed to see?

The output is a record — version-controlled, signed, keyed to the agent's lifecycle identifier — that every other control plane reads. When the record changes, the controls change. That is the whole mechanism this module engineers.

## The classification record is not a risk assessment

A frequent conflation this module exists to prevent: *classifying an agent is not the same as recording its risk*. The two are related but produced by two different roles.

- **Classification** (this role, level 30) is a description of the agent's *inherent configuration* against four axes — capability, blast radius, autonomy level, data sensitivity. It is a *fact about the agent*. The agent is tier-2, period. The classification is deterministic given the agent's configuration: a reviewer with the same intake record would reach the same tier.
- **Risk assessment** ([`ai-risk-engineer`](../../ai-risk-engineer-learning), peer, level 25) is a *rolled-up judgement* about the agent-in-context — inherent risk, residual risk after controls, control-defeated risk if a specific control were bypassed. It composes the classification with threat likelihood, control effectiveness, and residual exposure. The output lands in a risk register the risk engineer owns.

Classification is upstream. Risk assessment is downstream and depends on it. If the risk register holds a residual-risk score for an agent without a current classification record, that score is not auditable — the inherent-risk axis it rolled from is missing. [Chapter 7](07-tier-change-gates-and-risk-register-handoff.md) covers the handoff shape in detail.

The practical consequence: when the risk register says "residual risk: medium" for an agent you own, you can point at the classification record for the inherent-risk portion and at the policy / HITL / audit configurations for the control-effectiveness portion. The risk engineer composes those into the register row. You do not write the register row.

## The four axes, briefly

[Chapter 2](02-four-axis-classification-scheme.md) is the long treatment. The spine is:

| Axis | What it measures | Example end-points |
|---|---|---|
| **Capability** | What primitives the agent can invoke | *Reasoning-only* (prompt-reply, no tools) → *Autonomous* (tool use, code execution, network reach, multi-step planning without approval) |
| **Blast radius** | Worst-case impact of a single misuse | *Personal and reversible* → *Many-person, irreversible, safety-of-life* |
| **Autonomy level** | How independent of a human the action chain is | *Advisor* (human approves each action) → *Unsupervised* (scheduled, no human in loop) |
| **Data sensitivity** | Classification of data the agent touches | *Public* → *Regulated* (special-category personal data, PCI, PHI, export-controlled) |

Each axis produces a *band* (1–4 is the convention this module uses, with 1 as the most-constrained band). The agent's overall *tier* is derived from the four bands with explicit, documented aggregation rules — [chapter 2](02-four-axis-classification-scheme.md) is specific; in short, the tier is pinned by the *highest* band on any single axis because controls do not average.

Four axes is a design choice defended against the OWASP Agentic AI threat catalog in [chapter 3](03-defending-axes-against-owasp-agentic-threats.md). The claim this module makes is that fewer axes under-specify (every reduction to a single tier — "high / medium / low" — hides at least one misclassification) and more axes over-specify (axis sprawl collapses into subjective scoring and the tier's control implication becomes unreliable).

## Tiers are the control attach-point

The tier is the field every downstream control reads. [Chapter 5](05-tier-based-control-profile.md) fixes the seven-field *control profile* a tier declares:

1. **Identity assurance** — what AAL / ACR the agent's human user must satisfy for actions in-scope; whether the agent's own identity must be sender-constrained (DPoP / mTLS from [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)).
2. **Scope width** — how wide a tool fence is permitted; how wide the OAuth scope grants may be.
3. **Approval gate** — which action classes trigger an approval gate; dual-control thresholds (from [mod-306](../mod-306-human-in-the-loop-and-delegation) chapter 4).
4. **Review cadence** — how often the agent is re-reviewed on a calendar — monthly, quarterly, annually, event-driven.
5. **Retention window** — how long the action receipts, consent receipts, and approval receipts must survive ([mod-308](../mod-308-audit-attribution-and-action-receipts) is where retention semantics live).
6. **Replay requirement** — whether a session must be deterministically replayable for post-incident review (expensive at tier-1, often skipped at tier-4).
7. **Kill-switch owner** — the named role that holds the deadman revocation authority ([mod-306 chapter 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md)).

A tier-1 agent inherits the strictest default across all seven fields. A tier-4 agent inherits the most permissive. An agent dropped into tier-3 automatically inherits the tier-3 defaults; the governance engineer does not re-author them per agent.

That defaulting is the whole point of tiering. The engineering work is *writing the tier*, not *writing the per-agent policy*.

## Where classification sits in the control-plane spine

The record the module produces feeds three downstream surfaces:

- **Policy-as-code bundles** ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)) key off the tier. Rego rules of the shape `input.agent.tier <= 2 → require approval` work only because the tier field is present on the input. Tier is usually injected as part of the agent's attribution context (see [mod-308](../mod-308-audit-attribution-and-action-receipts)).
- **Runtime controls** — the HITL contract from [mod-306](../mod-306-human-in-the-loop-and-delegation), the tool-registry policies from [mod-304](../mod-304-tool-use-and-mcp-governance) — bind their defaults to the tier.
- **Risk register** ([`ai-risk-engineer`](../../ai-risk-engineer-learning), peer) composes the tier into an inherent-risk score. [Chapter 7](07-tier-change-gates-and-risk-register-handoff.md) is the handoff.

And two event streams:

- **Audit** ([mod-308](../mod-308-audit-attribution-and-action-receipts)) — every tier change is an audit event. The receipt names the agent, the before-tier, the after-tier, the triggering input (capability added, data category expanded, incident), the approver, and the effective timestamp.
- **Incident response** ([mod-309](../mod-309-agent-incident-response)) — specific tier-change triggers (unexpected capability detected, blast-radius expansion mid-flight, data-sensitivity escalation) are incident tripwires. [Chapter 7](07-tier-change-gates-and-risk-register-handoff.md) covers the tripwire wiring.

If any of those downstream reads fails, the fix is to repair the classification record and let the downstream reads re-fire. You do not patch each downstream control individually; the record is the single source of truth.

## Peer boundaries

Three roles touch the classification artefact at level-30 scope. Understanding the division is the difference between a clean record and a political one.

- **This role — `ai-agent-governance-engineer` (level 30).** Writes the classification; owns the tier definition; owns the per-tier control-profile defaults; owns the tier-change gate (the mechanism by which an agent moves between tiers). Does *not* own the residual-risk score, does *not* own the frontier-model dangerous-capability evaluation.
- **`ai-risk-engineer` (level 25, peer).** Reads the classification; composes it with threat intelligence and control-effectiveness evidence into the risk register. Owns the register row. The classification is an *input* to that register, not a substitute for it.
- **`agentic-safety-engineer` (level 40, peer).** Owns *dangerous-capability* evaluation for frontier models — the specific methodology Anthropic, OpenAI, and DeepMind publish for CBRN uplift, cyber uplift, model autonomy, and persuasion ([chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md) names the primary sources). This module borrows the *shape* of those frameworks but is scoped at the deployment level: an *agent* can hold a model at a given capability band, and this module tiers the deployment of that agent. The question "has a frontier-capability threshold been crossed?" is answered by that role, not this one.

The boundary with `agentic-safety-engineer` is load-bearing and the easiest to violate. A governance engineer who claims to tier an agent against a dangerous-capability threshold — "this agent crosses the biohazard uplift threshold, therefore tier-1" — has stepped outside their scope and into a methodology they are not qualified to administer. The correct form is to *consume* the frontier-safety evaluation as an input: if the model behind the agent has been evaluated as crossing a capability threshold, the agent's deployment inherits a corresponding tier floor. The evaluation stays with its owner.

[Chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md) is explicit about this. Read that chapter and the boundary becomes operational.

## A worked example — `billing-assist-01`

We continue the running example from [mod-305 chapter 1](../mod-305-agent-lifecycle-governance/01-lifecycle-as-governance-and-the-peer-boundary.md) and [mod-306 chapter 1](../mod-306-human-in-the-loop-and-delegation/01-article-14-to-hitl-primitives.md). `billing-assist-01` is a customer-billing-support agent. The classification record (expressed abstractly here; concrete YAML lands in exercise-01):

```yaml
agent_id: billing-assist-01
classification:
  axes:
    capability: 2        # tool use + limited code execution, no network
    blast_radius: 2      # per-customer financial impact, bounded, reversible
    autonomy: 3          # assisted-action with approval gates on refunds
    data_sensitivity: 2  # internal + customer PII, no special-category
  tier: 2                # pinned by the max axis band; see chapter 2 aggregation rules
  evaluated_at: 2026-03-15T00:00:00Z
  evaluator: ai-agent-governance-engineer@company
  signature: ...
```

The downstream reads that record wires up:

- The HITL contract from [mod-306 exercise-01](../mod-306-human-in-the-loop-and-delegation/exercises/exercise-01-eu-ai-act-article-14-to-hitl-primitive-map.md) inherits tier-2 defaults: dual-control on external email, deny-on-timeout at 10 minutes, review gate on internal notes.
- The Rego policy bundle inherits tier-2 defaults: no outbound tool call without an approved scope, no code-execution outside the fenced environment, deadman triggers at 10 refunds / 60 seconds.
- The retention policy inherits tier-2: 2-year receipt retention, session replay required on refund-related flows.
- The risk register reads the record and produces an inherent-risk score the `ai-risk-engineer` composes with current threat and control-effectiveness signals.

If the billing team adds the `mcp://banking/payment.transfer` tool to the fence — a different capability shape, a different blast-radius profile — the classification is re-evaluated. The tier can only change through the gate in [chapter 7](07-tier-change-gates-and-risk-register-handoff.md). The gate produces an audit event. The audit event may trigger an incident-response tripwire if the move is upward.

## Anti-patterns

- **"We'll classify it when we deploy it."** Classification is upstream of deployment, not after. The policy layer, HITL contract, and retention policy need the tier before they can enforce anything. Classifying post-hoc is classifying nothing.
- **"The agent is a tool, so the tool's risk classification is fine."** The agent *uses* tools; the agent's risk is a function of the *composition* of the tools in its fence, the autonomy with which it chains them, and the data it holds in between. Reusing the tool's standalone classification systematically under-tiers the agent.
- **"The tier is a judgement call, I'll just mark it tier-2 and we'll see."** A classification without a defended axis-by-axis record is a political number, not an engineering one. [Chapter 2](02-four-axis-classification-scheme.md) is the per-axis rubric; use it.
- **"The agent crossed a biohazard-uplift threshold, so I escalated it to tier-1."** That is a frontier-safety evaluation masquerading as classification, performed by the wrong role. The correct form is: the `agentic-safety-engineer` evaluates the model against the threshold; if the threshold is crossed, the agent deployment inherits a tier floor because the model's capability axis scores higher. The evaluation is not in this module's scope.
- **"We'll let the agent self-classify."** The agent cannot be trusted to report its own capability or blast-radius truthfully — it does not see its own tool fence from outside, and its reasoning is upstream of the tool layer. Classification is produced by the governance engineer from the *configuration* of the agent, not from the agent's self-report.

## What this chapter does NOT cover

- **The specific per-axis scoring rubric** — [chapter 2](02-four-axis-classification-scheme.md).
- **How the four axes map to the OWASP Agentic AI threat catalog, and why fewer axes undercover** — [chapter 3](03-defending-axes-against-owasp-agentic-threats.md).
- **The shape of frontier-lab frameworks adapted to enterprise capability-fence tiers** — [chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md).
- **The seven-field control profile per tier** — [chapter 5](05-tier-based-control-profile.md).
- **SAIF agent-security pillars encoded as tier defaults** — [chapter 6](06-saif-pillars-as-tier-defaults.md).
- **The tier-change gate, audit emission, incident tripwire, and risk-register handoff** — [chapter 7](07-tier-change-gates-and-risk-register-handoff.md).

## Summary

- Risk classification is the upstream record that parameterises every downstream control — policy, HITL contract, retention, replay, kill-switch. Without it, no downstream control knows how strict to be.
- Classification (this role) describes the agent's inherent configuration on four axes. Risk assessment (`ai-risk-engineer`, level 25) rolls that into a risk register. The two are different artefacts owned by different roles.
- The tier is the field every downstream control reads. Tiering is the mechanism by which an agent inherits a consistent control profile.
- Three peers touch this artefact: this role writes the classification, `ai-risk-engineer` composes the register row, `agentic-safety-engineer` (level 40) owns frontier-model dangerous-capability evaluation. The last boundary is the easiest to violate.
- Every tier change is an audit event (feeds [mod-308](../mod-308-audit-attribution-and-action-receipts)) and specific tier-change triggers are incident tripwires (feed [mod-309](../mod-309-agent-incident-response)).

Continue to [chapter 2](02-four-axis-classification-scheme.md) for the four-axis scheme and the per-axis scoring rubric.
