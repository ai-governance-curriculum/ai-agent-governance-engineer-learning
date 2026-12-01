# Role scope on the AI Governance level ladder

> **This chapter answers:** where does the AI Agent Governance Engineer (level 30) sit on the AI Governance family ladder, what does the role own that no one else owns, and what does it defer to lower-level analysts, peer builders, and higher-level architects?

## Why scope matters before technique

Agent governance is a saturated phrase. Model-risk engineers, platform engineers, privacy counsel, SecOps, and application developers all have a legitimate claim to a slice of "governing AI agents." If you cannot state the slice that *this* role owns in one sentence, the first time an incident, audit finding, or regulator question lands on the queue, two things happen:

1. Work that belongs to a peer (adversarial-ML evaluation, runtime engineering, legal interpretation) gets pulled onto the agent-governance engineer's desk and the queue starves.
2. Work that genuinely belongs on this desk (identity architecture, policy-as-code bundles, lifecycle gates, audit-schema authorship, action receipts) gets dropped because another team "has it," without any evidence that they actually do.

The one-sentence scope for this role:

> **The AI Agent Governance Engineer owns the engineering craft of the control plane that governs autonomous and semi-autonomous AI agents — identity, authorization, tool-use, lifecycle, oversight, audit, and incident — translating AI-risk methodology and regulatory obligations into enforceable, testable artifacts that a platform team operates.**

Everything below is a disambiguation of that sentence against the roles above, below, and sideways on the level ladder.

## The ladder, at a glance

The AI Governance family maps roles to numeric **levels** (10 = entry engineering craft, 70 = executive). This role is **level 30 — a hands-on engineering specialist**, equivalent in seniority to a mid/senior software or security engineer. It is *not* a management role and it is *not* a research role.

| Level | Role | What they own | Relationship to this role |
|---|---|---|---|
| 10 | `ai-infra-junior-engineer` | Linux, Git, Python, HTTP, OAuth 2.0 basics | Prerequisite engineering craft. Not re-taught. |
| 15 | `ai-governance-analyst` | AI-system inventory, framework crosswalks, first-draft impact assessments, regulatory tracking | **Consumed as input.** Analyst work feeds this role's queue. |
| 20 | `ml-engineer` | Classical ML, PyTorch / sklearn / MLflow | Reading comprehension only — needed to parse model-risk deliverables. |
| 25 | `ai-risk-engineer` | Harm models, LLM / agent red-team, adversarial-ML, fairness / privacy / guardrail-effectiveness methodology | **Peer below.** This role *extends* that methodology to the agent control plane; it does not re-teach it. |
| 25 | `llm-application-developer` | Prompt / tool-call / streaming fundamentals | Reading comprehension only. |
| 25 | `rag-engineer` | Retrieval substrate fundamentals | Reading comprehension only. |
| **30** | **`ai-agent-governance-engineer` (this role)** | **Agent control-plane engineering — identity, authorization, tool-use, lifecycle, oversight, audit, incident** | **—** |
| 30 | `agentic-ai-engineer` (AI Engineering family) | Builds the agents | **Peer sideways.** They build, this role governs. |
| 30 | `ai-eval-engineer` (AI Engineering family) | Application-layer evaluation methodology | Peer sideways. |
| 30 | `model-evaluation-engineer` (ML Engineering family) | Statistical / benchmark / calibration methodology | Peer sideways. |
| 35 | `ai-evaluation-engineer` (Governance family) | Release-assurance / audit-trail / regulator-facing methodology depth | **Peer above.** Takes the audit-schema outputs this role ships and lands the regulator-facing evidence. |
| 35 | `ai-infra-security` / `security-learning` | Platform-scale ML/AI security, identity-platform engineering depth | Peer above. |
| 40 | `agent-platform-engineer` (AI Engineering family) | Agent runtime, MCP registry service, tool gateway, model gateway, safety plane | **Peer above.** They implement the enforcement surface this role writes the contract for. |
| 40 | `agentic-safety-engineer` (Governance family) | Frontier-agent red-team, dangerous-capability evaluation | Enterprise depth stays here; frontier depth escalates. |
| 50 | `senior-ai-governance-architect` | Control-library architecture, policy taxonomy, cross-jurisdiction reconciliation | Escalation path for architecture scope. |
| 60 | `head-of-ai-governance` | Program leadership, board reporting | Escalation path for program scope. |
| 70 | `chief-ai-officer` | Executive scope | Not reached from this role's queue. |

## What `ai-governance-analyst` (level 15) already owns

The analyst below this role is *not* a diminutive. They are the operational spine of the governance program. When their work is strong, this role's queue is tractable. When it is weak, this role spends half its time doing analyst work and misses its actual deliverables.

The analyst owns:

- **AI-system inventory** — including the agent inventory. Who deployed what agent, in which environment, pointing at which model and which tools. The analyst keeps the inventory *current*; the engineer *consumes it* when authoring identity, policy, and lifecycle artifacts for a specific agent.
- **Framework crosswalks** — the spreadsheet (or policy-ops tool) that maps "control C-073" to NIST AI RMF `MANAGE-2.3`, ISO/IEC 42001 `9.1`, EU AI Act Article 14, and SOC 2 CC7.2. The engineer consumes the crosswalk to know *which* obligations attach to the agent in front of them; they do not re-maintain the crosswalk.
- **First-draft impact assessments** — the analyst takes the ISO/IEC 42005 template (or the EU AI Act Annex III fit-for-purpose shape) and fills in the sections that are determinable from the intake form (purpose, data flows, stakeholders, affected rights). The engineer takes the first draft and adds the technical sections (identity model, policy bundle, audit instrumentation, revocation path).
- **Regulatory tracking** — the analyst is the role that notices "the EU AI Office just released a new iteration of the GPAI Code of Practice; here are the three obligations that changed." The engineer takes that signal and re-plans the policy / audit backlog; they do not read the Official Journal cover-to-cover on a weekly cadence.
- **Control tracking and evidence filing** — the analyst files the artifacts the engineer produces into the governance system of record (the GRC platform, the control library, the audit repository).

If you are a strong engineer joining a team without a strong analyst, the tactical move is *not* to absorb the analyst work permanently. The tactical move is to time-box the analyst work you do personally (≤20% of your week), ship a visible analyst-shaped backlog (inventory gaps, missing crosswalks, impact-assessment drafts), and use that visibility to lobby for an analyst hire. Permanently absorbing the analyst work compresses the engineering output this role is actually billed for.

## What `ai-risk-engineer` (level 25) already owns

The risk engineer below this role owns **model-centric risk engineering**: everything that happens inside or against the *model* surface — before the model is wrapped into an agent with tools, memory, and autonomy.

They own:

- **Harm-model authoring** — structured enumeration of "what harm could this model cause, to whom, under which conditions." The engineer consumes the harm model to know *which* blast-radius buckets the agent sits in; they do not re-author the harm model from scratch.
- **LLM and agent red-team engineering** — prompt-injection, jailbreak, data-exfiltration, adversarial-example, poisoning. Methodology-level work: how do you design the test, select the surface, measure the result. This role *extends* the methodology to the agent control plane (e.g., "does the agent still exfiltrate when the tool gateway denies the write? Prove it with a red-team run against the gateway, not the model") but does not re-teach how to design an adversarial test.
- **Adversarial-ML evaluation** — NIST AI 100-2 e2025 (Adversarial ML Taxonomy) territory. Membership inference, model inversion, backdoors.
- **Fairness, privacy, and guardrail-effectiveness methodology** — statistical tests, differential-privacy audits, guardrail-evasion rates. Numbers come from this peer; the governance engineer uses those numbers in policy decisions ("block this tool call if the guardrail-evasion rate against prompt-injection exceeds 2%").

The clean boundary: **the risk engineer studies the model; the agent-governance engineer studies the control plane that surrounds a model-using agent.** If the question is "is the model safe enough to use in this agent", that is a risk-engineer question. If the question is "the model is unsafe — can the control plane constrain its blast radius enough to deploy anyway", that is an agent-governance-engineer question.

## What `ai-evaluation-engineer` (level 35) inherits

The evaluation engineer above this role owns **release assurance and regulator-facing evidence depth** — the methodology for landing audit trails that an external auditor or regulator will accept as sufficient.

They inherit:

- The **audit schema** this role authors in mod-308. The agent-governance engineer writes the OpenTelemetry-GenAI event emission contract for the agent runtime; the evaluation engineer reviews it for regulator-facing adequacy, writes the sampling strategy, builds the evidence-pack generator, and interfaces with external auditors.
- The **action receipts** this role designs. The agent-governance engineer specifies what an action receipt must contain (JWT act / may_act claims, model version, prompt hash, tool-output chain, policy decision ID, blast-radius bucket). The evaluation engineer defines the retention schedule, the replay harness, the aggregation that answers "across our whole fleet, what fraction of mutating actions had a complete receipt chain this quarter".
- The **revocation and incident evidence** this role produces in mod-309. The agent-governance engineer generates the EU AI Act Article 73 serious-incident packet; the evaluation engineer owns the methodology for timing, completeness, and consistency with the broader post-market monitoring regime.

The clean boundary: **this role writes the governance contract and the engineering artifacts that fulfil it; the evaluation engineer takes those artifacts and operationalises them for release gates, auditor reviews, and regulator submissions.** If the question is "what event does the runtime need to emit", that is this role. If the question is "is the evidence base sufficient to clear a conformity assessment under EU AI Act Article 43", that is the evaluation engineer.

## What `agent-platform-engineer` (level 40) inherits

The platform engineer above this role owns **implementation of the enforcement surface**: the agent runtime, the MCP server registry service, the tool gateway, the model gateway, the safety plane. They are a *builder* role — they write production services. This role is also a builder role, but at a different altitude: it writes the control contract and the policy / identity / audit bundles that the platform enforces.

They inherit:

- The **policy bundle shape** this role ships in mod-303. The agent-governance engineer writes OPA, Cedar, and OpenFGA bundles with a regression suite. The platform engineer takes those bundles, wires them into the authorization service (the PDP), and operates the service at 99.9% availability with p99 < 10ms decision latency.
- The **MCP server approval workflow** this role designs in mod-304. The agent-governance engineer writes the intake form, the rubric, the attestation contract, the revocation protocol. The platform engineer builds the registry service that stores approved servers, serves discovery, and enforces the revocation.
- The **identity / assurance contract** this role writes in mod-302. The agent-governance engineer specifies which flows an agent is allowed to use (client credentials, token exchange, DPoP-bound) and what claims a valid JWT must carry. The platform engineer builds the identity service that mints the tokens and the PEPs that validate them.

The clean boundary: **this role is contract-first; the platform engineer is service-first.** If the question is "what should the policy look like", that is this role. If the question is "can the authorization service handle 5k decisions per second at p99 under 15ms", that is the platform engineer. The failure mode this boundary prevents is an agent-governance engineer who writes beautiful policy bundles that cannot be enforced because the platform cannot fit them, and a platform engineer who ships a perfectly-engineered PDP that enforces the wrong decisions.

## What `agentic-safety-engineer` (level 40) inherits

The agentic-safety engineer above this role owns **frontier-agent red-team methodology and dangerous-capability evaluation**: the Anthropic / OpenAI / DeepMind frontier-lab-shape work. Capability-elicitation evaluations, dangerous-capability thresholds, Responsible Scaling Policy / Preparedness / Frontier Safety Framework operation.

They inherit:

- The **enterprise deployment-tiering scheme** this role writes in mod-307 as a *shape template* when they do frontier work. Enterprise tiering (capability × blast-radius × autonomy × data sensitivity) is a down-scoped adaptation of the frontier-lab shape; this role writes enterprise-grade tiering, and when an enterprise agent crosses into frontier-capability territory, escalation to this peer is part of the contract.
- The **revocation and interrupt primitives** this role writes in mod-306 and mod-309. The agentic-safety engineer uses them as the baseline kill-switch set when operating frontier agents; they add dangerous-capability-triggered interrupts on top.

The clean boundary: **enterprise / production-agent depth lives here; frontier-lab depth escalates.** If the agent is a sales assistant that reads CRM and writes emails, it is this role. If the agent is a research agent that proposes novel attack chains and the risk register has biosecurity / cyber-offensive capability flags, escalate to the agentic-safety engineer.

## What `senior-ai-governance-architect` (level 50) and `head-of-ai-governance` (level 60) inherit

The architect above this role owns **control-library architecture** — the set of reusable controls, their ownership, their mapping across frameworks and jurisdictions. This role contributes controls to the library (every policy bundle, identity profile, and audit event this role ships is a candidate control-library entry); the architect decides whether a given control belongs in the central library or stays local to one agent, and reconciles conflicts between jurisdictions ("this control satisfies EU AI Act Article 14 but violates Colorado AI Act §6-1-1702(3) — what is the reconciled control?").

The head of AI governance above the architect owns **program leadership** — budget, headcount, cross-functional commitments, board / regulator engagement. They do not consume this role's engineering artifacts directly; they consume the program metrics the architect aggregates.

The clean boundary: **this role writes controls; the architect curates the library; the head runs the program.** The failure mode this boundary prevents is an architect who writes a control library that cannot be instantiated because no engineer ever shipped a reference implementation, and a governance engineer who ships one-off controls that never get reused because there is no architect to generalise them.

## Where the agent-governance engineering craft begins and ends

Pulling all of the above together, here is a short bullet list that should live in the first slide of the role's intro deck:

**Begins at:**

- The moment an agent (or a proposed agent) exists on the inventory and the risk-engineer harm model indicates "model is safe enough to wrap in an agent, but the agent's tool access and autonomy introduce residual control-plane risk."
- The moment the analyst's first-draft impact assessment flags the need for identity / policy / lifecycle / audit / incident artifacts.
- The moment a peer (agentic-ai engineer, LLM application developer, RAG engineer) ships an agent that needs a production control plane around it.

**Ends at (defers to):**

- **Down to analyst**: inventory maintenance, crosswalk upkeep, generic regulatory tracking.
- **Down to risk engineer**: model-level evaluation, adversarial-ML, harm-model authoring.
- **Sideways to agentic-ai engineer**: the agent code itself (prompts, framework glue, tool implementations).
- **Sideways to platform engineer**: the enforcement services (runtime, PDP, gateways, registry).
- **Up to evaluation engineer**: regulator-grade evidence packaging, release-gate adequacy.
- **Up to agentic-safety engineer**: frontier-capability or dangerous-capability territory.
- **Up to architect**: cross-agent / cross-jurisdiction control-library work.
- **Out to counsel**: any regulatory *interpretation* question — this role packages obligations for counsel to interpret, not interprets them.
- **Out to SecOps / DFIR**: SOC-side incident handling, forensics, chain-of-custody evidentiary handling.

If you keep that list current — in writing — on the team page, the queue hygiene problem solves itself. The rest of this module gives you the vocabulary you need to make each of the "ends at" boundaries defensible.

## Summary

- The role is a **level-30 engineering specialist** that owns the engineering craft of the agent control plane.
- Below it, the `ai-governance-analyst` (15) and `ai-risk-engineer` (25) ship inputs this role consumes — inventory, crosswalks, harm models, model-level risk evidence.
- Sideways, the `agentic-ai-engineer` (30) builds the agents and the `ai-eval-engineer` (30) handles application-layer evaluation.
- Above it, the `ai-evaluation-engineer` (35), `agent-platform-engineer` (40), `agentic-safety-engineer` (40), `senior-ai-governance-architect` (50), and `head-of-ai-governance` (60) inherit the regulator-facing, platform-implementation, frontier-safety, architecture, and program-leadership extensions of this role's work.
- The engineering craft begins at "an agent exists that needs a control plane" and ends at the deferral list above. Keep the deferral list in writing; it is the cheapest queue-hygiene tool you have.

Chapter 02 maps the control plane this role actually owns into six surfaces, each with its own module downstream.
