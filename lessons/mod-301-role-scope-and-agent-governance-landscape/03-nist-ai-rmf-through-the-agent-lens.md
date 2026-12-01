# NIST AI RMF through the agent lens

> **This chapter answers:** when I read [NIST AI RMF 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) and the [Generative AI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile) with autonomous and semi-autonomous agents in mind, which subcategories are load-bearing, which collapse into "same as any AI system", and which open up genuinely new engineering work?

## Why NIST AI RMF is the right starting frame

The NIST AI Risk Management Framework is a **voluntary**, **non-regulatory** publication from the US National Institute of Standards and Technology. It is also, for engineering purposes, the most *read* reference in the AI-governance space because:

1. It is public, in plain English, and small enough that an engineer can hold the structure in their head.
2. It is explicitly framed as risk management rather than compliance — the audience it addresses is builders, not auditors.
3. Downstream standards and regulations borrow from it: ISO/IEC 42001's clauses echo the function structure, EO 14110 and OMB M-24-10 reference it explicitly, the EU AI Office GPAI Code of Practice mirrors a lot of its vocabulary.

For agents, the framework is useful *as a vocabulary* — "we are weak on MEASURE-2.6 for this fleet" is a sentence every peer on the governance program can parse. It is not sufficient *as a methodology* — AI 100-1 was authored before the agent surface area took its current shape, so the gaps between what the framework says and what an agent-governance engineer actually ships have to be filled from other sources. This chapter walks both the structure and the gaps.

## AI 100-1 at a glance

The core framework (AI 100-1, January 2023) organises AI risk management into four **functions**:

- **GOVERN** — cross-cutting culture, policies, roles, accountabilities, lifecycle discipline.
- **MAP** — contextualise the AI system; identify who is affected, what the goals are, what the risks are.
- **MEASURE** — quantify the risks; test, evaluate, verify, validate.
- **MANAGE** — act on the measured risks; prioritise, respond, communicate, document.

Each function decomposes into **categories** (e.g., `GOVERN-1`, `GOVERN-2`, ... `MANAGE-4`), and each category decomposes into **subcategories** (e.g., `MANAGE-2.3`, `MEASURE-2.6`). Subcategories are the atomic unit — they are the thing you cite in a crosswalk and the thing you can honestly assess readiness against.

The framework intentionally does **not** prescribe implementations. It says "you should MEASURE 2.6: evaluate AI-system performance in deployment context"; it does not say "run this test with these metrics." That is the gap this role operates in.

## AI 600-1 — the Generative AI Profile

[AI 600-1](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile) (July 2024) is a **profile** overlaid on AI 100-1 that enumerates risks that are unique to or amplified by generative AI, and maps suggested actions to the framework's subcategories.

The risks the profile calls out that are load-bearing for agents:

- **CBRN information or capabilities** — generative AI can lower the barrier to CBRN uplift.
- **Confabulation** — generated content that is confidently incorrect.
- **Dangerous, violent, or hateful content** — generative AI can produce it on demand.
- **Data privacy** — training-data leakage, inference-time disclosure, membership inference.
- **Environmental impacts** — large-scale compute footprint.
- **Harmful bias and homogenization** — generative AI can concentrate or amplify bias.
- **Human-AI configuration** — poorly designed human / AI interaction surfaces.
- **Information integrity** — synthetic media and misinformation.
- **Information security** — new attack surfaces (prompt injection, model exfiltration).
- **Intellectual property** — training-data copyright, generation copyright.
- **Obscene, degrading, and/or abusive content** — including CSAM.
- **Value chain and component integration** — opaque supply chains for models, data, components.

For an agent, several of these *amplify*. The agent extends generative outputs into *actions*, so:

- Confabulation → a confabulated tool call that still executes.
- Information security → prompt injection that reaches an outbound tool with real-world side effects.
- Human-AI configuration → an approval gate that habituates the human into rubber-stamping.
- Value chain → an MCP server in the supply chain whose provenance is unverified.

When you read AI 600-1 as an agent-governance engineer, read it with the implicit question: *what control-plane surface would catch this when the generative system becomes an agent?*

## MEASURE subcategories that become load-bearing for agents

The MEASURE function is where the agent lens produces the most *new* work. For a non-agentic generative system, "MEASURE" is largely offline eval. For an agent, MEASURE has to extend to the runtime behaviour of the agent *in the control plane*.

### MEASURE-2.6 — AI system is evaluated regularly for safety risks

For a non-agent, MEASURE-2.6 is "run the adversarial-ML and red-team battery before each release." For an agent, it has to additionally cover:

- **Tool-call safety** — the agent's current runtime tool catalog has been scanned for risk and the scan is current to the last catalog change.
- **Delegation chain safety** — on a representative sample of production delegation chains, the JWT `act` / `may_act` chain is well-formed and does not carry stale claims.
- **Policy decision distribution** — the distribution of PDP decisions (Allow / Deny / Step-Up / Human-Required) is monitored for drift; a sudden shift in the Allow rate is a signal to investigate.
- **Context hygiene** — prompt-injection probes against the live context-ingestion surface (RAG, email, calendar, web) at a defined cadence.

Deliverable for this role: a **runtime safety-measurement contract** that the platform engineer instruments. mod-307 and mod-308 land it.

### MEASURE-2.7 — AI system security and resilience

Agents extend MEASURE-2.7 into *identity and credential* territory. The specific additions:

- **Credential hygiene** — mean age of active agent credentials; percentage sender-constrained (DPoP / mTLS); percentage with refresh-token rotation on use.
- **Revocation latency** — from decision-to-revoke to effective-revocation-at-PEP. CAEP wire measured end-to-end.
- **Session-risk signal coverage** — the fraction of PDP decisions that incorporate current CAEP signals vs. stale session state.

Deliverable: an **identity-telemetry schema** that augments the OpenTelemetry-GenAI event stream with identity / credential / revocation events. mod-302 and mod-308 land it.

### MEASURE-2.8 — Human subject protection

For agents acting on behalf of a human (delegated agents) or affecting third parties:

- **Consent-receipt completeness** — fraction of delegated actions that have a valid consent receipt tied to a currently-valid consent record.
- **Approval-gate efficacy** — reviewer dwell time, approval rate, override rate; monitored for rubber-stamping drift.
- **Rights-honouring infrastructure** — can the subject rights handling pipeline (GDPR Article 15 / 17 / 21 requests) reach into the agent audit trail?

Deliverable: a **consent and approval telemetry surface**. mod-306 and mod-308 land it.

### MEASURE-2.9 — AI model is explained, validated, and documented

For agents, "explanation" is not just model-level interpretability — it is **action-level explanation**: given a specific action receipt, can we produce an explanation of why the agent took the action? The explanation has to compose:

- Which prompt and which context led the model to the tool call.
- Which policy decision allowed it.
- Which human approval (if any) authorised it.
- Which delegation chain carried the authorisation.

Deliverable: the **action-receipt schema** and the **reproduction-bundle format**. mod-308 lands it.

### MEASURE-2.11 — Fairness and bias are evaluated

Mostly inherited from the model-level work the `ai-risk-engineer` ships. The agent-specific addition: **per-tool fairness** — a tool that applies a model-driven decision (loan triage, resume screening) inherits the model's fairness profile; the agent's policy has to encode that inheritance so an unfair tool cannot be called in a way that bypasses the model's fairness evaluation.

### MEASURE-2.12 — Environmental impact

Rarely load-bearing for an enterprise agent-governance engineer at level 30, but worth a line in the control contract: agent runtimes can escalate compute use (long tool-call chains, multi-model orchestration), so a cost / compute ceiling should be a policy input on the agent.

## MANAGE subcategories that become load-bearing for agents

If MEASURE is "what is the current state of the risk", MANAGE is "what did we do about it." For agents, the MANAGE function is where this role's *incident and lifecycle* work lives.

### MANAGE-2.1 — Treatment is planned and executed

The agent-specific treatments this role plans:

- Capability fence per risk tier — mod-307 shapes this against RSP / Preparedness / FSF.
- Narrowed tool scope — the policy bundle enforces it.
- Human-approval gate at a specific blast-radius threshold — the HITL surface lands it.
- Rate-limit or budget ceiling — the runtime enforces it.

### MANAGE-2.3 — Mechanisms are in place to supersede, disengage, or deactivate

Direct hit. For agents, "deactivate" is:

- The **kill switch** — framework-level interrupt + PEP-level revocation + credential revocation + MCP registry revocation of the tool the agent uses to misbehave.
- The **override hierarchy** — who can press the kill switch, under what authority.
- The **deadman** — the automatic disengage on timeout, budget, or anomaly.

Deliverable: the kill-switch runbook, exercised quarterly. mod-306 and mod-309.

### MANAGE-2.4 — Procedures are followed to respond to and recover from a previously unknown risk

Direct hit on incident response. For agents, the incident shapes you have to have runbooks for:

- Indirect prompt injection via a retrieved document.
- Jailbreak-mediated tool abuse.
- Unauthorised action chain (policy drift).
- Tool-supply-chain compromise (approved MCP server begins behaving differently).
- Over-privileged delegation (a token carries a claim it should not).

mod-309 lands all five triage shapes.

### MANAGE-3.1 — AI risks and benefits from third-party resources are regularly monitored

Direct hit on tool / model supply chain. For agents, the third-party resources are:

- Models (foundation-model providers).
- MCP servers and other tools.
- Vendor control-plane components (the identity vendor, the policy vendor, the audit vendor).

Deliverable: the vendor-attestation contract and the periodic re-attestation cadence. mod-310 lands it.

### MANAGE-4.1 — Post-deployment AI system monitoring plans are implemented

For agents: the runtime telemetry contract (identity, authorization, tool-use, audit) is instrumented and operated; monitoring is live.

### MANAGE-4.3 — Incidents and errors are communicated to relevant stakeholders

For agents: the incident packet (internal post-mortem shape + external regulator-shape — EU AI Act Article 73 for serious incidents, GPAI Code of Practice obligations for GPAI model providers). mod-309 and mod-311.

## MAP subcategories — mostly inherited, two load-bearing additions

For an enterprise agent-governance engineer, the MAP function is largely **consumed from the `ai-governance-analyst`'s work**: the analyst completes MAP 1 (context), MAP 2 (categorisation), and most of MAP 3 (AI capability expectations) as first-draft output. Two subcategories are directly extended by this role:

### MAP-4 — Risks and benefits are mapped for third-party software and data

For agents, "third-party software and data" expands to **tools** (MCP servers, API integrations) and **context sources** (RAG indices, calendars, mailboxes, web fetch results). The MAP-4 completion for an agent has to enumerate every tool and every context source and tie each to a supply-chain story.

### MAP-5 — Impacts to individuals, groups, communities, organizations, and society are characterized

The agent-specific addition: **autonomy amplification** — the same action, taken by a human user versus by an autonomous agent at the same per-decision risk, has a *different* aggregate impact because the agent can execute the action thousands of times in an hour. The MAP-5 characterisation has to account for the autonomy-rate axis.

## GOVERN subcategories — mostly inherited from upstream

The GOVERN function is largely owned by the `senior-ai-governance-architect` (level 50) and the `head-of-ai-governance` (level 60), with the `ai-governance-analyst` (15) operating the day-to-day. This role contributes to GOVERN through:

- Making sure the engineering contracts it ships are *named* in the governance documentation that GOVERN-1 and GOVERN-3 require.
- Making sure the role / responsibility assignments GOVERN-2 defines align with the actual engineering boundaries this role operates on.
- Making sure the GOVERN-4 (workforce diversity and expertise) and GOVERN-5 (stakeholder engagement) layers have an *engineering onramp* — i.e., the artifacts this role ships are readable by the non-engineering stakeholders GOVERN-5 enumerates.

## A compact "agent-lens" reading checklist for AI 100-1

When you are reading AI 100-1 the next time:

- [ ] For each MEASURE subcategory, ask: *what runtime signal would the control plane need to emit for me to know this is operating?*
- [ ] For each MANAGE subcategory, ask: *what is the control-plane primitive that executes this action? Which of the six surfaces owns it?*
- [ ] For each MAP subcategory, ask: *is this content the analyst ships (inherit), the risk engineer ships (consume), or extended by me (author)?*
- [ ] For each GOVERN subcategory, ask: *where in the architect / head-of layer does this live, and what artifact of mine supports it?*

If the answer to any of these is "I don't know," that is the research backlog for this role.

## A compact "agent-lens" reading checklist for AI 600-1

When you are reading AI 600-1 next:

- [ ] For each GenAI risk, ask: *does the agent extend it into an action (tool call, data write, external communication)?*
- [ ] If yes: *which control-plane surface would catch the action-extended version?*
- [ ] If no: *is this risk fully absorbed by the model-centric `ai-risk-engineer` work, or do I still carry a contract with them to receive the risk evidence?*

The suggested actions in AI 600-1 are keyed back to AI 100-1 subcategories, so following the chain lands you in the engineering-contract space.

## Summary

- **NIST AI RMF (AI 100-1)** is the right starting vocabulary: GOVERN / MAP / MEASURE / MANAGE, decomposed to subcategories. It is a *vocabulary*, not a methodology — the gap is where this role's engineering work lives.
- **AI 600-1 (Generative AI Profile)** enumerates GenAI-specific risks. Read it with the question "does the agent extend this risk into an *action*?" — that is where control-plane surface work lands.
- The **MEASURE subcategories** that become most load-bearing for agents are `MEASURE-2.6` (safety), `2.7` (security / resilience), `2.8` (human subject protection), and `2.9` (explanation / documentation).
- The **MANAGE subcategories** that become most load-bearing are `MANAGE-2.1` (treatment), `2.3` (deactivate), `2.4` (incident response), `3.1` (third-party monitoring), `4.1` (post-deployment monitoring), `4.3` (incident communication).
- **MAP** is largely inherited from the analyst and extended through `MAP-4` (tool / data supply chain) and `MAP-5` (autonomy amplification). **GOVERN** is largely inherited from the architect and head-of-governance layers.

Chapter 04 translates this NIST reading into the ISO/IEC 42001 clause structure so the agent control plane can also be read against an auditable management-system standard.
