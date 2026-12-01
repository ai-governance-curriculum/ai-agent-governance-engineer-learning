# Engagement contract with peer and adjacent roles

> **This chapter answers:** for each of the roles this track adjoins — `ai-risk-engineer` (below), `agentic-ai-engineer` (sideways), `agent-platform-engineer` (above), `ai-evaluation-engineer` (above) — what does this role *deliver to them*, what does it *consume from them*, and what does it *defer to them entirely*?

## Why write the engagement contract down

The level ladder (chapter 01) and the six surfaces (chapter 02) give you a vocabulary for talking about scope. The engagement contract is the *operational artifact* that turns that vocabulary into Monday-morning behaviour. Without it:

- Work that belongs to a peer lands on your desk and you quietly absorb it, because the peer does not know it is theirs and you do not know how to defer it.
- Work that belongs to you lands on a peer's desk and they quietly do it (badly, because it is not their craft), because you did not know they were doing it.
- Handoffs happen verbally, without an artifact, and the receiving side ends up guessing what "handed off" means.

A written engagement contract fixes all three. The contract shape is a table per peer: **Delivers to them**, **Consumes from them**, **Defers to them entirely**. This chapter populates the four tables that matter most on this role's queue. Treat each table as a template — when you join a specific team, instantiate it with real names, artifact URLs, and review cadences.

## The contract template

Each contract has three columns:

| Delivers to them | Consumes from them | Defers to them entirely |
|---|---|---|

- **Delivers to them** — artifacts this role ships *to* the peer on a defined cadence (per-agent, per-change, or periodic).
- **Consumes from them** — artifacts this role takes *from* the peer as input. If a consumed artifact is missing or stale, this role's output degrades or blocks.
- **Defers to them entirely** — questions that arrive on this role's desk but belong entirely to the peer. The response is "redirect, do not absorb."

## Contract 1 — `ai-risk-engineer` (level 25, below)

The risk engineer owns **model-centric AI risk engineering**: harm models, LLM / agent red-team, adversarial-ML, fairness / privacy / guardrail-effectiveness methodology.

| Delivers to them | Consumes from them | Defers to them entirely |
|---|---|---|
| Control-plane observability of model-adjacent events (prompt-injection attempts seen in context ingestion, guardrail-decision counts, policy denials correlated to specific model outputs) so the risk engineer can refine the model-level red-team methodology against production signal. | Current **harm model** for each model the agent fleet uses — the enumerated harm categories, the probabilities, the severity, the recommended mitigations at the model boundary. | Statistical design of adversarial-ML evaluations. "How do we run a membership-inference test" belongs to them, not here. |
| Live **policy decision telemetry** tied to red-team scenarios (e.g., which policy rules fired during a red-team run against the agent, how many step-ups were triggered, how many approvals went to human). | Current **guardrail-effectiveness evidence** — what fraction of adversarial inputs each guardrail catches, failure modes, calibration. | Harm-model authoring. "Enumerate the harms this model can cause" belongs to them. |
| Audit-trail access that lets the risk engineer re-run adversarial campaigns against historical runtime data (with the right redaction — see mod-308). | Current **red-team findings** — specific attack chains that worked, under what conditions, with what mitigations recommended. | Fairness / privacy evaluation at the model surface. "Does this model exhibit demographic parity failures" belongs to them. |
| The **six-surface mapping** for each model-level risk — "harm H identified by you is contained by policy P on surface 2 and audit event A on surface 6." | Specific **model configuration recommendations** (temperature, safety filters, system-prompt constraints) that the governance engineer encodes in the policy bundle or the agent's declarative config. | Adversarial-ML taxonomy curation. The NIST AI 100-2 reading belongs to them. |

**Load-bearing handoff artifact:** a joint document — call it the `agent-risk-register` — that enumerates risks (owned by risk engineer) with corresponding control-plane coverage (owned by governance engineer). Updated on every red-team run and every policy-bundle change.

## Contract 2 — `agentic-ai-engineer` (level 30, sideways)

The agentic AI engineer owns **building the agents**: prompts, framework glue, tool implementations, memory, agent-level design patterns (ReAct, multi-agent coordination, planning, reflection).

| Delivers to them | Consumes from them | Defers to them entirely |
|---|---|---|
| **Identity + authorization contract** for any agent they ship: which flows to use, which credential type to request, which policy bundle it will be evaluated under, which tools are in the catalog. | **Agent declarative config** — model, framework, tools-used, prompts (sanitised of secrets), memory shape, approximate autonomy mode. Used as input to the intake form and the identity + policy envelope. | Agent implementation itself — ReAct loops, prompt engineering, tool-call plumbing, chain-of-thought design. |
| **Audit-event emission contract** — which OpenTelemetry-GenAI events the agent must emit at which lifecycle points, in which schema. | **Tool implementations** — the actual code of custom MCP servers or tool wrappers, submitted for governance review (mod-304). | Framework-selection reasoning. "Why LangGraph vs. Claude Agent SDK for this agent" belongs to them. |
| **HITL integration contract** — which SDK interrupt primitive the agent must call for which blast-radius threshold, and against which approval channel. | **Sample traces** from a representative run of the agent — used to calibrate the audit-event schema and the policy-bundle scope. | Prompt engineering. "This prompt makes the agent behave better" belongs to them. |
| **Decommission trigger definitions** — the conditions under which this role or the platform engineer will pull the credential (incident, policy-bundle removal, scheduled rotation lag). | **Deployment target** — where the agent will run, which tenants it serves, which environment (dev / staging / prod). | Agent-level evaluation design (chain-level accuracy, instruction-following). Belongs to `ai-eval-engineer`. |

**Load-bearing handoff artifact:** a **per-agent governance pack** — identity profile, policy bundle, approved tool list, audit schema, HITL profile, lifecycle gates — stored alongside the agent's code (same repo or paired governance repo) and versioned with it.

## Contract 3 — `agent-platform-engineer` (level 40, above)

The platform engineer owns **implementation of the enforcement surface**: agent runtime, MCP registry service, tool gateway, model gateway, safety plane. They are a *builder* role; so is this one, but at a different altitude (contract-first vs. service-first).

| Delivers to them | Consumes from them | Defers to them entirely |
|---|---|---|
| **Policy-bundle shape and regression suite** — the bundles the PDP will evaluate, with a regression suite that defines expected decisions on golden requests. | **PDP + PEP operating envelope** — decision latency budgets, availability targets, failure modes (what the PEP does when the PDP is unreachable). | PDP implementation. Choosing OPA vs. Cedar as the runtime engine belongs to them (within the engine set the governance engineer authors against). |
| **Identity profile** — which OAuth 2.1 flows the agent is allowed to use, which claim profile the JWT must carry, which sender-constraint primitive, which assurance level. | **Identity-service capabilities** — which flows the IdP supports today, what the claim-issuance pipeline can emit, what the revocation latency is end-to-end. | Identity-service operation. 99.9% availability, scale, HSM management belongs to them. |
| **MCP registry entry contract** — what metadata an approved MCP server must carry, what the attestation shape is, how revocation propagates. | **MCP registry service** — the running service with its API, discovery contract, revocation API. | Tool-gateway implementation. The gateway's rate-limit, retry, circuit-breaker logic belongs to them. |
| **Audit-event schema** — the OpenTelemetry-GenAI event shape the runtime emits, with agent-specific extensions. | **Telemetry pipeline** — the observability stack (SDK, collector, backend) the events flow through. | Observability-stack operation. Collector scale, retention tiers, cost management belongs to them. |
| **Revocation contract** — which signals revocation listens for (CAEP, policy-bundle update, incident-driven kill), what the expected effective-revocation latency is. | **CAEP / SSF wire** — the running signal distribution service. | Platform-level SRE. |

**Load-bearing handoff artifact:** a **governance-contract document** per agent-platform component (runtime, PDP, registry, gateway, audit pipeline, revocation wire) that the platform engineer implements against. Reviewed at platform-roadmap cadence (quarterly) and when new control-plane primitives are introduced.

## Contract 4 — `ai-evaluation-engineer` (level 35, above)

The evaluation engineer owns **release-assurance / audit-trail / regulator-facing methodology depth**. They take the artifacts this role ships and operationalise them for release gates, auditor reviews, and regulator submissions.

| Delivers to them | Consumes from them | Defers to them entirely |
|---|---|---|
| **Action-receipt schema** and the specification of what a complete receipt chain looks like. | **Sampling strategy** — how to sample the audit stream to produce auditor-facing evidence packs. | Audit methodology — "does this evidence package satisfy conformity assessment under EU AI Act Article 43" belongs to them. |
| **Reproduction-bundle format** — how a receipt is extended to a bundle that can replay the LLM step. | **Evidence-pack generator specification** — what the generator must output per sampling run. | Regulator interaction. Direct correspondence with market-surveillance authorities belongs to them (with legal / head-of-governance). |
| **Policy-bundle regression suite** and **incident regression-fixture** archive. | **Release-gate specification** — which signals (red-team pass rate, policy-coverage %, revocation-wire latency) constitute a release-gate failure. | Overall release-gate orchestration. |
| **Per-agent governance pack** and the control-coverage matrix (chapter 04). | **Audit-coverage evaluation** — which control-plane events are under-sampled, which are over-sampled, which are missing entirely. | Statistical methodology for sampling design. |
| **Serious-incident packet** per Article 73 shape. | **Regulator-shaped evidence formats** — the specific packet layouts expected by specific authorities. | Regulatory submission. |

**Load-bearing handoff artifact:** a **release-assurance brief** per release — produced by this role, consumed by the evaluation engineer, approved by both before the agent is cleared for deployment.

## Secondary contracts — kept intentionally short

Four more peer / adjacent roles have thinner but still real contracts with this role.

### `ai-governance-analyst` (level 15, below)

- **Delivers to them**: technical sections of the impact assessment, control-coverage matrix for their crosswalk maintenance, artifact inventory with metadata headers (chapter 04) so they can file evidence.
- **Consumes from them**: first-draft impact assessments, framework crosswalks, regulatory-update signal.
- **Defers to them**: inventory maintenance, crosswalk upkeep, generic regulatory tracking, control filing in the GRC system.

### `ai-eval-engineer` (level 30, sideways — application-layer evaluation)

- **Delivers to them**: policy-decision telemetry and action receipts so their application-layer evaluations can account for which control-plane decisions fired during the evaluated interactions.
- **Consumes from them**: application-layer quality metrics that feed into policy-decision inputs (e.g., "block tool call if judge-score < X").
- **Defers to them**: application-layer evaluation methodology — judges, RAG eval, eval-gated CI/CD, online eval. (Note: `ai-evaluation-engineer` at level 35 is a different role; see Contract 4.)

### `agentic-safety-engineer` (level 40, above)

- **Delivers to them**: the enterprise tiering scheme and control bundles as a shape template; audit artifacts for frontier-capability evaluations if they run them against production agents.
- **Consumes from them**: dangerous-capability threshold definitions for any agent fleet that crosses into frontier territory.
- **Defers to them**: frontier-agent red-team methodology, dangerous-capability evaluation depth, biosecurity / cyber-offensive / autonomy capability-elicitation evaluations.

### `senior-ai-governance-architect` (level 50, above)

- **Delivers to them**: candidate controls (policy bundles, identity profiles, audit schemas) for curation into the central control library.
- **Consumes from them**: the central control library's current state, cross-jurisdiction reconciliation decisions, policy-taxonomy guidance.
- **Defers to them**: control-library architecture, policy-taxonomy decisions, cross-jurisdiction reconciliation (e.g., "this control satisfies EU AI Act Article 14 but violates Colorado AI Act §6-1-1702(3) — what is the reconciled control?").

## Out-of-scope — where this role is not an escalation path

Three categories of request arrive on this role's desk and must be redirected outside the family:

- **Legal opinion** on AI regulation — this role packages regulatory obligations for counsel to interpret; counsel issues the opinion. The failure mode is an engineer who "has read the EU AI Act" being treated as the legal authority on compliance; this is bad for the engineer and worse for the organisation.
- **SOC / DFIR incident handling** — chain-of-custody evidentiary handling, forensic imaging, law-enforcement liaison. This role *feeds* agent-specific signal into SecOps; it does not run SOC-side incident handling.
- **General employment / HR / people operations** issues — when an agent is a party to an HR-sensitive decision (resume screening, performance evaluation), the HR / Legal escalation path is separate from this role's governance path, even though the governance artifacts may be consumed in the HR process.

Make the redirect explicit when the request lands. "This is not on my queue; here is who owns it" is a healthy response; silently absorbing out-of-scope work is not.

## A one-page summary artifact you can actually ship

The most useful output of this chapter is a one-pager you print and put on the team wiki. Suggested shape:

```
AI Agent Governance Engineer — Scope + Engagement, v1 (date, owner)

Scope (one sentence): Own the engineering craft of the control plane for
autonomous and semi-autonomous AI agents across six surfaces — identity,
authorization, tool-use, lifecycle, oversight/HITL, audit/incident.

Delivers (to all peers): per-agent governance pack, control-coverage matrix,
action-receipt schema, policy bundles, identity profile, HITL profile,
audit schema, incident playbooks.

Consumes (from peers): harm models (ai-risk-engineer), agent declarative
configs (agentic-ai-engineer), platform capabilities (agent-platform-engineer),
sampling/release-gate specs (ai-evaluation-engineer), impact-assessment first
drafts (ai-governance-analyst).

Does not do: build the agents, build the platform services, author harm
models, run frontier red-teams, interpret regulation legally, run SOC
incident handling.

On-call behaviour on incident: triage shape identification, control-plane
evidence reconstruction, revocation coordination with platform engineer,
Article 73 packet drafting. Not: forensic handling, legal response,
customer / regulator comms (owned by legal + head-of-governance).

Escalations: frontier capability → agentic-safety-engineer;
cross-jurisdiction policy conflict → senior-ai-governance-architect;
program-level issue → head-of-ai-governance.
```

Instantiate it for your specific team on your first week.

## Summary

- The engagement contract is the operational artifact that turns scope into Monday-morning behaviour. Write it down; keep it short.
- Each contract has three columns: **Delivers**, **Consumes**, **Defers**.
- Four contracts are most load-bearing: with `ai-risk-engineer` (below, model-centric risk), `agentic-ai-engineer` (sideways, builds agents), `agent-platform-engineer` (above, operates enforcement), `ai-evaluation-engineer` (above, operates release assurance).
- Four secondary contracts cover analyst, app-layer evaluation, agentic-safety, and architect peers.
- Three categories are **always** out of scope: legal opinion, SOC / DFIR, HR / people ops. Redirect explicitly.
- Ship a one-page scope + engagement artifact onto the team wiki in your first week. Keep it current.

This chapter closes mod-301. The remaining modules in this track each go deep on one or two of the six surfaces; mod-302 opens the sequence with non-human identity and OAuth 2.1.
