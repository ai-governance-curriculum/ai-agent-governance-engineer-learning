# EU AI Act Article 14 translated into human-in-the-loop primitives

> **This chapter answers:** what does the EU AI Act Article 14 obligation on "human oversight" actually require of a high-risk AI system, which concrete engineering primitives map to which paragraphs of the Article, why is "there is a human in the room" categorically insufficient as evidence, and what is the vocabulary — review gate, approval gate, override, interrupt, deadman switch — that the rest of this module will use to describe human-in-the-loop controls?

## Why Article 14 needs translation at all

The EU AI Act ([Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)) imposes an explicit obligation on providers of high-risk AI systems: that the system is designed and developed "in such a way … that [it] can be effectively overseen by natural persons during the period in which [it] is in use" ([Article 14(1)](https://artificialintelligenceact.eu/article/14/)). The subsequent paragraphs list the capabilities that oversight must afford — understanding the system's capacities and limitations, remaining aware of automation bias, correctly interpreting output, deciding not to use the output, and intervening on the system or interrupting it via a stop button or equivalent ([Article 14(4)](https://artificialintelligenceact.eu/article/14/)).

The temptation on first reading is to treat this as a procedural obligation that organisational process can satisfy — "we will put a human in the review queue." That reading is wrong on two counts. First, Article 14(4) is a list of *capabilities the system itself must afford* — the stop button and the intervention surface are product requirements, not SOPs. Second, [Article 72](https://artificialintelligenceact.eu/article/72/) (post-market monitoring) and [Article 73](https://artificialintelligenceact.eu/article/73/) (serious incident reporting) both presuppose that each oversight action is *logged* in a way that supports post-hoc review — an informal "we talked about it in Slack" is not an admissible oversight record.

The governance-engineer translation is therefore mechanical: every Article 14(4) obligation maps to a concrete primitive the engineering platform must offer, every primitive produces a signed receipt, and the receipts compose into the Article 72 post-market stream. This chapter fixes the primitives and that mapping. The rest of the module is how those primitives are built.

## The five primitives

Five primitives cover the human-oversight surface of an agent fleet. They are not framework-specific — LangGraph, OpenAI Agents SDK, Claude Agent SDK, and Google ADK each implement some or all of them under local names, which [chapter 6](06-framework-hitl-primitive-review.md) evaluates. Here we fix the governance vocabulary.

| Primitive | Trigger | Who acts | Blocks execution? | Produces |
|---|---|---|---|---|
| **Review gate** | The agent *proposes* an action (plan, draft) | A reviewer (human or senior agent) reads and comments | No — advisory | Review record |
| **Approval gate** | The agent *attempts* a specified action class | An authorised approver says yes/no | Yes — strict | Approval receipt |
| **Override** | A human reaches in *during or after* an action | An authorised operator rewrites the agent's output or state | Yes on current step | Override record with before/after state |
| **Interrupt** | Any time | Agent pauses at the next safe point and surfaces state | Yes — pauses | Interrupt record + resumable state snapshot |
| **Deadman switch** | Anomaly, cost spike, scope drift, explicit kill-switch | Automated — no human in the loop at trigger | Yes — suspends | Suspension record and reason code |

Three properties of this table matter and will be recurring. First, "blocks execution" is a design decision, not a comment on urgency: review gates are *advisory*, approval gates *gate*, and getting that wrong is one of the most common anti-patterns we see. Second, every primitive produces a record — the audit stream of [mod-308](../mod-308-audit-attribution-and-action-receipts) is downstream of these records, not upstream. Third, the deadman switch is the only primitive that fires *without a human at trigger time*; a human reviews the firing *after* the suspension, which is the inversion of every other primitive.

### Primitive 1 — the review gate

A review gate is *advisory*. The agent proposes an action (a plan, a draft email, a diff, a tool call); a reviewer reads it and comments; the agent proceeds. The reviewer's silence is *not* consent — it is absence, and the gate's semantics are "the reviewer *may* have read this." The gate exists to create a reading opportunity, not a decision point.

Review gates are the correct primitive when:

- The action is reversible and low blast radius.
- The cost of blocking on human attention is high.
- The value of a reviewer catching an early error justifies their attention cost.

They are the *wrong* primitive when the Article 14(4) obligation is to *decide not to use the output* ([Article 14(4)(d)](https://artificialintelligenceact.eu/article/14/)) — that is an approval gate, not a review gate, because the system must enforce the decision, not merely enable one.

The receipt from a review gate is a `review_record` — reviewer identity, timestamp, proposal hash, and either the review text or an explicit "no review before deadline" marker. The marker is important: an auditor must be able to distinguish "reviewed and approved" from "elapsed without review," and silence is semantically closer to the latter.

### Primitive 2 — the approval gate

An approval gate *blocks*. The agent attempts an action from a specified class; the gate suspends execution; an authorised approver's explicit yes/no decides whether the attempt proceeds. "Timeout" is a third decision — the gate rules specify whether elapsed approval becomes an automatic deny (the safe default) or an automatic allow (rarely correct; almost never correct for a high-blast-radius action).

Approval gates satisfy the Article 14(4)(d) "decide not to use the output" obligation directly, and they are the primitive [chapter 4](04-approval-gates-for-high-blast-radius-actions.md) is dedicated to. The specification must cover five parameters:

1. **Which action class triggers the gate.** "Sends an external email" is a class; "the email contains the word 'refund'" is not — ad-hoc content rules are a policy anti-pattern (they drift; they produce false negatives; they encourage prompt-level workarounds). Classes are enumerated against the agent's declared capability fence (see [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)).
2. **Who is authorised to approve.** Authority is a scoped grant, not a job title. [Chapter 7](07-override-hierarchy-and-post-hoc-review.md) details the override hierarchy.
3. **How many approvers are required.** Single-approver is the default for tier-3 / tier-4 agents. Dual-control is mandatory for tier-1 / tier-2 — two different people, two different surfaces, each independently.
4. **What the approver is shown.** The approval UI is a surface. [Chapter 2](02-consent-capture-architecture.md) covers scope narration — the discipline of describing the action in terms the approver can judge, not in terms the agent emits.
5. **What timeout does.** For tier-1 / tier-2 the only correct answer is *deny on timeout*. Tier-4 may allow *approve on timeout* if the risk analysis supports it, but the risk analysis must be documented.

The receipt is an `approval_receipt` — approver identity, decision, timestamp, action hash, scope narration shown, and a cryptographic binding to the preceding agent state so the approval cannot be replayed against a different action.

### Primitive 3 — the override

An override is the mechanism Article 14(4)(c) calls out: "correctly interpret the high-risk AI system's output, taking into account, for example, the interpretation tools and methods available." An override lets a human *rewrite* the agent's output or state — not merely refuse it — and resume execution from the rewritten state.

Three sub-shapes of override show up in practice:

- **Output override** — the human replaces the agent's proposed answer with their own, and the downstream flow proceeds using the human's answer. The agent did not produce the final output.
- **State override** — the human rewrites a specific state field (a slot value, a selected tool, a parameter). The agent proceeds with the rewritten state.
- **Trajectory override** — the human rejects the current branch and selects a different next step from a menu.

Overrides are the hardest primitive to audit well. The override receipt must capture the *before* state, the *after* state, the operator identity, and a reason code — without the before state, the override is indistinguishable from the agent having produced the after state itself, and attribution breaks ([mod-308](../mod-308-audit-attribution-and-action-receipts) covers the full attribution rules). An override receipt without before-state is a finding in post-hoc review.

### Primitive 4 — the interrupt

An interrupt is the Article 14(4)(e) "stop button or equivalent" obligation expressed as an engineering primitive. Any authorised actor — operator, regulator, deadman-switch logic, the user themselves — can raise an interrupt; the agent pauses at the next safe point; its state is snapshotted; the interrupt-handler decides whether to resume, modify-and-resume, or decommission.

"Next safe point" is a contract the framework must honour. A safe point is one where:

- All in-flight tool calls have completed or been cancelled with a documented side-effect record.
- The agent state is serialisable and resumable.
- No partially-committed write is left dangling.

LangGraph's `interrupt()` and `Command(resume=...)` ([covered in chapter 6](06-framework-hitl-primitive-review.md)) formalise this contract; other frameworks encode it differently. The *governance requirement* is that interruption cannot happen between non-atomic steps of a multi-step tool call — if the agent is halfway through a two-phase payment transfer, the interrupt waits for the commit or the compensating cancel. Otherwise the audit record is ambiguous and legal liability for a partially-completed action is unresolved.

The receipt is an `interrupt_record` — initiator identity, reason, timestamp, snapshot pointer. The snapshot pointer is the resumable state identifier; it is retention-governed under the same policy as the audit stream.

### Primitive 5 — the deadman switch

A deadman switch is an *automated* suspension that fires when a condition the agent itself cannot be trusted to detect becomes true. "Deadman" is literal: the switch assumes the agent cannot report its own compromise or drift, and it is engineered to fire regardless of what the agent says.

Three canonical triggers:

- **Anomaly** — the agent uses a tool outside its declared surface, the policy layer denies a request the agent should never have generated, the receipt stream shows a pattern that deviates from the certified baseline (unexpected calling site, unexpected sequence, unexpected rate).
- **Cost spike** — spend over a per-agent or per-fleet threshold, or spend rate exceeding a ceiling. Cost is a scalar that is trivially monitorable and strongly correlates with jailbreak outcomes in practice.
- **Explicit kill-switch** — an operator, a regulator, or a connected incident-response system issues a signed revocation. The agent is suspended regardless of its current execution state.

Deadman is the only primitive that fires *before* a human is in the loop. A human reviews the firing afterward — [chapter 5](05-deadman-switches-and-kill-switches.md) covers both the trigger design and the post-firing review.

## The Article 14 → primitive crosswalk

Article 14's paragraphs map onto the primitives field-by-field. The mapping below is the spine of exercise-01.

| Article 14 obligation | Short text | Satisfied by |
|---|---|---|
| **14(1)** general design for effective oversight | the system is designed so natural persons can oversee it | Review gates, approval gates, interrupts, and deadman switches are all *product* features, not SOPs; the fleet does not meet 14(1) unless these primitives exist. |
| **14(2)** proportionate to risks, autonomy, context | oversight is proportionate | The agent-tier and blast-radius fields from [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md) parameterise *which* primitives apply to a given agent. |
| **14(3)** measures by the provider or deployer | identified pre-market, built-in or implementable | Primitives are provider obligations; the fleet-owner wires them in. The boundary to `agentic-ai-engineer` (see below) is exactly here. |
| **14(4)(a)** understand capacities and limitations | oversight-persons can properly understand the system | Scope narration on review gates and approval gates ([chapter 2](02-consent-capture-architecture.md)). |
| **14(4)(b)** remain aware of automation bias | mitigate automation bias | Approval-gate design discourages rubber-stamp: dual-control, cooldowns, randomised-question tests of review attention ([chapter 4](04-approval-gates-for-high-blast-radius-actions.md)). |
| **14(4)(c)** correctly interpret the output | interpretation tools and methods | Overrides with before/after state records so the human's reinterpretation is auditable. |
| **14(4)(d)** decide not to use the output | disregard, override, or reverse | Approval gates (pre-action) and overrides (post-proposal) together. |
| **14(4)(e)** intervene or interrupt via stop button or equivalent | halt the system safely | Interrupts with the "safe point" contract, plus deadman for the automated case. |
| **14(5)** two-person principle for certain high-risk systems (biometric identification) | two separate persons verify / validate | Approval gates with `approvers_required ≥ 2` dual-control. |

Three observations. First, the mapping is many-to-many — an approval gate alone does not satisfy 14(4); you need interrupts and overrides too. Second, 14(5)'s two-person principle is explicitly limited by the Act to certain biometric-identification systems, but dual-control is the correct *governance default* for tier-1 / tier-2 agents more broadly. Third, nothing in Article 14 is satisfied by informal human presence. Every primitive is a product feature with a signed receipt.

### Automation bias is a product problem

Article 14(4)(b) "remain aware of automation bias" is the paragraph people most often read as "we will train reviewers to be careful." That training is good — and it is not what the Act is asking for. Automation bias is the documented tendency for human overseers to accept the system's recommendation *especially when they are busy, tired, or under-trained*. The product controls that reduce it:

- **Scope narration**: describe what the agent is about to do in the approver's language — "transfer €25,000 from the main operating account to vendor XYZ" — not in the agent's language — "call `banking.transfer()` with `{amount: 25000, cur: 'EUR', dest: 'ab12...'}`." See [chapter 2](02-consent-capture-architecture.md).
- **Cooldowns**: enforce a minimum reading time before the approve button is clickable. Three seconds is not enough; the lower bound is domain-specific but is always nonzero.
- **Randomised attention checks**: occasional mandatory confirmation steps ("confirm the vendor name: X / Y / Z") where the correct answer is not the most prominent.
- **Dual-control with different modalities**: one approver on web UI, one on a mobile push. Same-modality dual-control is largely theatre; two sets of eyes on the same screen tend to converge.

These are engineering features of the approval surface, not training modules. [Chapter 4](04-approval-gates-for-high-blast-radius-actions.md) gives the specific designs.

## Where consent sits

Consent — the user's authorisation to act on their behalf — is a special case of the approval gate but worth a separate vocabulary. In an agent context consent carries two distinct meanings that beginners frequently conflate:

- **OAuth consent** — the user grants the agent *scopes* on their account (e.g., "read your Gmail inbox", "post to this Slack channel") through an OAuth authorisation server's consent page. This is a one-time act whose scope narrates what the agent *may* do, not what it *will* do at any given step.
- **In-session consent** — mid-flow approval of a *specific* act ("about to send this specific email on your behalf — proceed?"). This is an approval gate whose authority chain reaches back to the OAuth consent record.

The two compose: OAuth consent is the frame; in-session consent is the point. [Chapter 2](02-consent-capture-architecture.md) covers both and the "consent receipt" that binds them.

The regulatory anchor is specifically [GDPR Article 22](https://gdpr-info.eu/art-22-gdpr/) — the right not to be subject to solely-automated decisions producing legal or similarly significant effects. Any agent action that sits inside the Article 22 perimeter requires either an approval gate with a signed receipt, or explicit opt-in to automated processing with an override channel. [Chapter 2](02-consent-capture-architecture.md) covers the opt-out signal propagation.

## The peer boundary with `agentic-ai-engineer`

This is the cleanest way to see the boundary of this role. It is the boundary this module exists in relation to.

- **This role (level 30)** writes the *governance contract*: which primitives must exist for a given tier, what each primitive's receipt must contain, which Article 14 obligation it is satisfying, which tiers may skip which primitive, what the approval surface must show, what the override record must capture, what counts as a safe interrupt point.
- **`agentic-ai-engineer` (level 30, peer)** writes the *product-side flow*: the LangGraph graph that calls `interrupt()` before the write, the Agents-SDK handoff that uses an approval guardrail, the Claude Agent SDK tool invocation whose permission callback blocks on the approver, the ADK agent whose human-feedback node pauses the flow.

Both roles are level 30. Neither reports to the other. If the governance contract says "tier-1 agents must have dual-control on external-communication tools," the agentic engineer wires the graph such that the write-to-Slack tool call interrupts and routes to the dual-approver surface. If the agentic engineer chooses a framework whose interrupt primitive cannot guarantee safe-point semantics, the governance engineer rejects that framework — [chapter 6](06-framework-hitl-primitive-review.md) is the rubric.

Neither role operates the approval queue day-to-day. The queue, the alerts, the on-call rota — that is the operator team for the agent, plus `ai-governance-analyst` (level 15) for the inventory-state side.

## A worked example — `billing-assist-01`

We continue the running example from [mod-305 chapter 1](../mod-305-agent-lifecycle-governance/01-lifecycle-as-governance-and-the-peer-boundary.md). `billing-assist-01` is a tier-2 customer-billing-support agent. Its HITL contract (expressed abstractly here; concrete YAML lands in exercise-01):

- **Review gate** on each proposed internal note to a Zendesk ticket. Advisory; silence proceeds; receipt stored.
- **Approval gate** on any outbound external communication (email, SMS). Dual-control: billing-ops lead and finance-oncall. Deny on 10-minute timeout. Scope narration must render the recipient, subject, and first 500 characters of body in human-readable form.
- **Approval gate** on any refund proposal above €200. Dual-control: refund-ops and finance-manager. Deny on 30-minute timeout.
- **Override** available to billing-ops-lead on any proposed internal note; override records before-and-after state and routes to audit.
- **Interrupt** from billing-ops-lead or finance-oncall at any time; safe point is between Zendesk operations or between refund steps (never mid-refund).
- **Deadman switch** fires on (a) more than 10 refunds proposed in 60 seconds, (b) daily spend over €10,000 proposed, (c) attempted call to a tool outside the certified surface, (d) explicit revocation via the Shared Signals / CAEP channel.

Each of those lines will be tightened into a concrete receipt schema or policy fragment in a later chapter. For now the point is that the mapping from Article 14 to the agent's runtime is *mechanical* — not a judgement call per agent, but an enumeration against the agent's tier and declared capability fence.

## Anti-patterns

- **"We have a human in the loop — they review the dashboard."** A dashboard is not a review gate. A gate halts and surfaces a specific proposal. A dashboard is an audit surface. Confusing the two is the single most common Article 14 compliance error we see.
- **"The approval gate times out to allow — nobody is available after hours."** If the correct behaviour is that the action can proceed without approval after hours, then there is no approval gate; the action is simply allowed, with an opportunity for someone to look at it. Call that what it is (a review gate) or adjust the staffing.
- **"The override just rewrites the agent's state; we don't need a receipt."** An override without a before/after record is indistinguishable in audit from an agent action, and when liability is contested the override is the deciding record. [Chapter 7](07-override-hierarchy-and-post-hoc-review.md) covers the post-hoc review that depends on this record being well-formed.
- **"We don't need an interrupt — the agent is fast; we can just kill the process."** Killing the process is deadman territory, and it does not produce a resumable state snapshot. Interrupts exist so oversight can pause-and-inspect; killing bypasses the inspection step.
- **"Deadman is paranoid; we trust the agent."** Deadman does not encode distrust of the agent — it encodes that the agent cannot be trusted to detect its own compromise. The threat model is prompt injection, data-exfiltration-via-tool, and the agent being asked to classify its own output as safe.

## What this chapter does NOT cover

- **How consent is captured, stored, revoked, and bound to specific acts** — [chapter 2](02-consent-capture-architecture.md).
- **How approval gates compose with OAuth Token Exchange, Step-Up, and CIBA for sync / async / long-running flows** — [chapter 3](03-token-exchange-plus-step-up-plus-ciba-flows.md).
- **The specific design of approval gates for high-blast-radius actions, with dual-control and override-logging** — [chapter 4](04-approval-gates-for-high-blast-radius-actions.md).
- **The deadman-switch trigger design and the post-firing review flow** — [chapter 5](05-deadman-switches-and-kill-switches.md).
- **How frameworks (LangGraph, OpenAI Agents SDK, Claude Agent SDK, Google ADK) implement these primitives, and the rubric for scoring them** — [chapter 6](06-framework-hitl-primitive-review.md).
- **The override hierarchy, escalation, approver rotation, and post-hoc review** — [chapter 7](07-override-hierarchy-and-post-hoc-review.md).

## Summary

- Article 14 is a product obligation, not a procedural one. "A human in the room" is not oversight; a halting primitive with a signed receipt is.
- Five primitives — review gate, approval gate, override, interrupt, deadman switch — cover the oversight surface. Each produces a specific record; the audit stream consumes those records.
- The Article 14 → primitive crosswalk is mechanical: 14(4)(a) → scope narration, 14(4)(b) → automation-bias controls on the approval surface, 14(4)(c) → overrides with before/after, 14(4)(d) → approval gates, 14(4)(e) → interrupts and deadman.
- Consent is a special case of the approval gate with its own receipt discipline; the GDPR Article 22 opt-out signal propagates through the same surface.
- This role writes the governance contract; `agentic-ai-engineer` (peer, level 30) wires the contract into the agent graph. Neither reports to the other.
- Automation bias is a product problem: scope narration, cooldowns, randomised attention checks, and cross-modal dual-control are the engineering controls, not training.

Continue to [chapter 2](02-consent-capture-architecture.md) for the consent-capture architecture — the surface where OAuth consent, in-session consent, agent fingerprint, and GDPR Article 22 opt-out meet.
