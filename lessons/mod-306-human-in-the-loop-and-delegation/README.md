# mod-306-human-in-the-loop-and-delegation: Human-in-the-Loop, Consent, and Delegation

> **Estimated effort:** 12 hours

## What this module teaches

Every other module in this track lets you build the control plane for agents that act on their own. This module is where you decide, mechanically, which actions those agents *cannot* take without a human — and what "a human said yes" has to look like as a signed, inspectable artefact.

The regulatory anchor is [EU AI Act Article 14](https://artificialintelligenceact.eu/article/14/) ("Human oversight"), read strictly. The Act does not ask for an oversight *process*; it asks for oversight *affordances* in the system — a stop button, a way to understand the output, a way to decide not to use it, a way to intervene. Those are product features with signed receipts, not dashboards and training decks. The mistake this module exists to prevent is treating Article 14 as HR work. Under that mistake you ship agents whose "oversight" is a Slack channel where notifications accumulate unread; under the correct reading, you ship agents whose approval gates block execution and whose receipts compose into a post-market monitoring log you could hand to a regulator on demand.

The module delivered by this role is the **governance contract** every agent runtime binds against:

- Five primitives — review gate, approval gate, override, interrupt, deadman switch — mapped field-by-field to Article 14's obligations.
- A consent-capture architecture that enriches OAuth consent with the agent fingerprint, signs a per-grant consent receipt, exposes a revocation surface, and propagates the GDPR Article 22 opt-out to the policy layer at tool-call time.
- A composition of [RFC 8693 Token Exchange](https://datatracker.ietf.org/doc/rfc8693/), [RFC 9470 Step-Up Authentication](https://datatracker.ietf.org/doc/rfc9470/), and [OpenID CIBA](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) that covers sync-in-session, out-of-band interactive, and long-running approvals.
- An approval-gate specification for high-blast-radius actions — spend-threshold, write-to-prod, external-communication, destructive-tool — with dual-control, cross-modal, and cooldown controls against automation bias.
- A deadman-switch design that fires on anomaly, scope drift, cost spike, or explicit kill-switch, with the post-firing review that turns a suspension into an auditable event.
- A framework-scoring rubric that evaluates LangGraph, OpenAI Agents SDK, Anthropic Claude Agent SDK, and Google ADK against the governance contract — and makes framework choice a governance-engineer veto surface.
- An override hierarchy that specifies who approves what at what tier, how approvers rotate, and how emergency-access decisions are reviewed post-hoc.

The boundary to `agentic-ai-engineer` (peer, level 30) is the module's spine: that peer wires the interrupt, approval, and callback primitives into product-side agent flows; this role writes the contract they wire against.

## Learning objectives

- Translate EU AI Act Article 14 (human oversight) into concrete human-in-the-loop primitives — review gate, approval gate, override, interrupt, deadman switch — and know which obligation each primitive satisfies.
- Design a consent-capture architecture — OAuth consent prompts enriched with agent fingerprint and scope narration, consent-receipt storage, revocation surface, GDPR Article 22 opt-out signal propagation.
- Compose OAuth Token Exchange (RFC 8693) on-behalf-of + Step-Up Authentication (RFC 9470) + OIDC CIBA for async user approvals — knowing which primitive fits which scenario (sync in-session, out-of-band, long-running).
- Engineer approval gates for high-blast-radius actions — spend over threshold, write to production datastore, sending external communication, invoking a destructive tool — with dual-control and override-logging.
- Engineer deadman switches — automatic agent suspension on anomaly (unexpected tool usage, scope drift, policy violation), on cost spike, or on explicit kill-switch from an operator or regulator.
- Engineer LangGraph interrupt / human-in-the-loop primitives (and the equivalents in OpenAI Agents SDK, Anthropic Claude Agent SDK, Google ADK) as the production shape human-in-the-loop takes — reviewing each framework against the governance contract.
- Design the override hierarchy — who can approve what at which tier, who escalates to whom, how approvals are rotated, how emergency-access decisions are reviewed post-hoc.
- Cite the boundary to `agentic-ai-engineer` (peer, level 30) — that peer wires the interrupt primitives into product-side agent flows; this role writes the governance contract they wire against.

## Chapter index

1. [EU AI Act Article 14 translated into human-in-the-loop primitives](01-article-14-to-hitl-primitives.md) — the five primitives (review gate, approval gate, override, interrupt, deadman switch), the mechanical mapping from Article 14's obligations to each primitive, automation bias as a product problem, the peer boundary to `agentic-ai-engineer`.
2. [Consent-capture architecture](02-consent-capture-architecture.md) — delegation vs. per-action consent, the agent-fingerprint block on the consent screen, scope narration as a governance obligation, the consent-receipt schema, revocation propagation via OAuth + CAEP, and the GDPR Article 22 opt-out signal propagated to the policy layer at tool-call time.
3. [OAuth Token Exchange, Step-Up Authentication, and OIDC CIBA](03-token-exchange-plus-step-up-plus-ciba-flows.md) — the three approval protocols, the decision tree for which fits which scenario, the composition that covers sync-in-session, out-of-band, and long-running approvals.
4. [Approval gates for high-blast-radius actions](04-approval-gates-for-high-blast-radius-actions.md) — the seven specification fields of a gate, dual-control with cross-modal enforcement, scope narration on the approver surface, the cooldown and attention-check controls against automation bias, the approval-receipt schema, overrides with before/after records.
5. [Deadman switches and kill switches](05-deadman-switches-and-kill-switches.md) — the five trigger classes (unexpected tool usage, scope drift, policy-deny spike, cost spike, explicit kill-switch), the suspension mechanism, fail-closed design, and the three-part post-firing review.
6. [Framework HITL primitives](06-framework-hitl-primitive-review.md) — the six-dimension rubric, applied to LangGraph, OpenAI Agents SDK, Anthropic Claude Agent SDK, Google ADK; which frameworks pass tier-1 unconditional, which pass conditional with a governance wrapper, which do not.
7. [The override hierarchy and the post-hoc review of emergency access](07-override-hierarchy-and-post-hoc-review.md) — the five roles, authority as a scoped signed grant, the tier matrix, escalation vs. override, the rotation discipline, break-glass receipts and their mandatory post-hoc review.

## Structure

- `01-…md` … `07-…md`: lecture chapters.
- `exercises/`: one per objective — each produces an artefact (map, schema, policy pack, specification, receipt, rubric, hierarchy table) you can hand to an auditor.
- `labs/`: long-form hands-on labs (scaffolded).
- `quizzes/`: knowledge checks (scaffolded).
- `resources.md`: curated primary-source references.

## How to study this module

Read the chapters in order. Chapter 1 fixes the vocabulary — every later chapter uses "primitive," "receipt," "assurance level," and "safe point" in that chapter's sense. Chapter 2 is the consent architecture that every approval gate, token exchange, and CIBA flow in later chapters composes with. Chapter 3 adds the three OAuth-family protocols; chapter 4 the gate itself; chapter 5 the automated suspension; chapter 6 the framework scoring; chapter 7 the authority surface the gates route to.

After each chapter, run the matched exercise. The six exercises compose into the HITL slice of [project-302](../../projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/) and feed the end-to-end governance package of [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/).

The peer boundary is load-bearing: when a task reads as "produce or amend a schema, policy, receipt format, gate specification, rubric, or hierarchy," it belongs to this role. When it reads as "wire the gate into a specific LangGraph node" or "call `canUseTool` from the Claude Agent SDK," it belongs to `agentic-ai-engineer`. Confusing the two produces an agentic engineer pretending to write policy, or a governance engineer pretending to write a product.
