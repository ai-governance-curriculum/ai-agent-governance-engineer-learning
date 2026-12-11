# Quiz 01 — Agent Risk Classification and Deployment Tiering

**Format:** 12 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all seven chapters of mod-307.

---

## Question 1 — Classification versus the risk register row

A newly hired governance engineer updates the classification YAML for `billing-assist-01` and, in the same PR, also updates the risk register row with a new "residual risk: medium" score they computed by combining the tier with their own view of the current threat landscape. A reviewer flags the PR. What is the chapter-1 position on why?

- A. Nothing is wrong — the governance engineer is the single owner of both artefacts and PR-coupling is a convenience.
- B. The risk register row should have been updated first; the classification is derived from it.
- C. Classification (this role) and the risk register row (`ai-risk-engineer`, level 25) are **different artefacts owned by different roles**. The classification is an inherent-configuration description of the agent against four axes; the register row composes that classification with threat likelihood, control effectiveness, and residual-exposure judgement. A governance engineer who writes both is operating outside their scope on one of them. The correct motion is to update the classification through its gate (chapter 7) and hand off to the risk engineer to update the register row.
- D. Residual risk belongs to the DPO, not the risk engineer; both edits were wrong.

## Question 2 — The hard boundary with `agentic-safety-engineer`

A governance engineer writes in a classification record: `tier_rationale: "The underlying model has crossed the biohazard-uplift threshold documented in the vendor's RSP, therefore tier-1."` Chapter 1's peer-boundaries section (and chapter 4's hard-boundary section) object. Which answer best captures the objection?

- A. The RSP is not a valid citation; the engineer should cite the OpenAI Preparedness Framework instead.
- B. The rationale is fine; the engineer correctly consumed the vendor's evaluation.
- C. The rationale reproduces a **frontier-model dangerous-capability evaluation** at the deployment layer — a methodology owned by `agentic-safety-engineer` (level 40). The governance engineer **does not** evaluate whether a model has crossed a threshold; they consume the organisation's capability-floor policy (produced by that peer) and read the floor off it. The correct form cites the floor policy, not the vendor threshold directly.
- D. The rationale is correct but should be moved to the risk register row rather than the classification record.

## Question 3 — The max rule, not the average

An agent scores (capability C2, blast-radius B1, autonomy A3, data-sensitivity D3). A team lead proposes "the average is ~2.25, so tier it at 2." Chapter 2's aggregation rule disagrees. Which answer is the chapter-2 position?

- A. 2.25 rounds to 2; the proposal is fine.
- B. Classification bands never aggregate numerically; the tier is a judgement call made by the risk engineer.
- C. The tier equals the **strictest (lowest-numbered) axis band**, not the average. The agent is **tier-1** because the B1 axis exists and controls **do not average** — the control profile the agent needs is the one that matches B1's blast radius. Averaging under-controls the single axis carrying the systemic risk. An exception down from the max rule is permissible only when a compensating control is named and the tier-change gate (chapter 7) records the downgrade.
- D. The lowest-strictness band wins (D3 pins the tier at 3) because less-strict bands "absorb" stricter ones.

## Question 4 — The fence is the ceiling, not current usage

An engineer argues that `payment-helper-01`'s capability axis should be scored C3 because "90 days of telemetry shows the agent only ever used its read-tools; its write tools (including `mcp://payments/transfer.execute`) sit idle." Chapter 2 names this move as wrong. Which answer applies?

- A. Current usage is the correct signal; score against telemetry.
- B. The telemetry point is irrelevant because the tier is set by the risk register, not the classification.
- C. Capability is scored against **what the agent can invoke**, not against what it typically invokes. The fence is the **ceiling**. An agent whose fence contains `mcp://payments/transfer.execute` carries the blast-radius and capability bands that tool implies, whether or not the tool has been invoked in the last 90 days. Capability-by-usage is a trap that retroactively discovers an agent was mis-tiered the moment it exercises its fence.
- D. Capability is scored by usage, but blast radius is scored by fence; the engineer is half-right.

## Question 5 — Why single-tier schemes systematically mis-classify

A product manager argues "a high / medium / low scheme is simpler and covers 90% of cases." Chapter 3 offers three worked cases that show this is wrong. Which of the following best captures the chapter-3 counter-argument?

- A. A single-tier scheme produces simpler audit evidence, so it is preferred where the audit burden is high.
- B. Three worked cases show the same failure mode in different shapes: **the chatty summariser** (data-sensitivity D2 hidden by modal "low" bands — retention and replay are then under-engineered), **the automated marketer** (autonomy A2 hidden by modal "medium" — no rate-anomaly deadman is fitted), and **the payment-aware helpdesk** (blast-radius B2 hidden by a small high-blast branch — the tier rolls to the modal "medium" rather than the branch's B2). In each case a single-tier scheme collapses to the modal band and loses the axis that actually drives the control profile. Four axes catch it because the max rule pins the tier at the strictest band regardless of mode.
- C. Single-tier schemes are defensible as long as the risk register compensates by recording the specific axis each incident hit.
- D. The three worked cases are illustrative but not reproducible; they do not generalise.

## Question 6 — Threats the axes do not directly cover

An auditor asks whether the four-axis scheme covers "every agentic-AI risk." Chapter 3 is careful to name three threat classes that sit **outside** the classification axes. Which answer best captures those boundaries?

- A. All agentic-AI risks reduce to one of the four axes; the scheme is self-contained.
- B. Three threat classes are explicitly out-of-scope and handed to adjacent roles: **model-level dangerous-capability thresholds** (CBRN / cyber uplift / autonomous replication / model-level persuasion — `agentic-safety-engineer`, level 40); **adversarial robustness of the underlying model** (jailbreak class coverage — `agentic-safety-engineer` for frontier models and `aiml-security-engineer` for standard models); **organisational risk tolerance** (whether a given residual-risk level is acceptable — `ai-risk-engineer`, level 25). The audit-defence package names the role for each; naming the gaps is part of the defence.
- C. Only frontier-model dangerous capabilities sit outside the scheme; adversarial robustness and risk tolerance are classification concerns.
- D. Axis sprawl is the correct remedy — if a threat does not fit, add a fifth axis.

## Question 7 — The capability-floor rule

An agent is built on a model that the `agentic-safety-engineer` has attested at a documented capability threshold; the organisation's capability-floor policy assigns that model a **C2 floor**. The agent's fence is narrow (one read tool, no code, no network) and would otherwise score C4 on capability. A governance engineer argues "the fence is narrow, so capability is C4 and the floor is overkill." Which chapter-4 position applies?

- A. The engineer is correct — the narrow fence voids the floor.
- B. The floor exists because the model's inherent capability may surface via inputs the fence does not constrain. The agent's capability axis is **the floor (C2) — or stricter if the fence warrants it — never weaker**. In this case `min(C2 floor, C4 from fence) = C2`. The max rule then composes C2 with the other axes to derive the tier. The governance engineer **reads** the floor from the policy; they do not set it, and they do not override it on fence narrowness.
- C. The floor applies only to agents at tier-1; this agent is lower-tier so the floor is advisory.
- D. The floor is a vendor concern; enterprise classification should ignore it until the vendor publishes a new version.

## Question 8 — What transfers from frontier-lab frameworks and what does not

A team lead asks why the module adopts the Anthropic RSP / OpenAI Preparedness / DeepMind FSF "shape" but refuses to adopt their thresholds or evaluations at the enterprise. Which chapter-4 answer best captures the position?

- A. The thresholds are proprietary and legally cannot be reproduced; the shape is public and can.
- B. The three frameworks share a common skeleton — graded scale, per-grade evaluations, trigger conditions, mitigation packages, pre-commitment, independent review — and **this shape is transferable** to enterprise *deployment* tiering. The **specific thresholds and evaluation methodologies** score the *model's* hazardous capabilities and are owned by `agentic-safety-engineer`. The enterprise scale scores a *deployment's* risk-of-harm given the model, the fence, the autonomy configuration, and the data in scope — a different question, a different scale. Reproducing the lab methodology at the deployment layer is out of scope and weaker than the lab's version.
- C. The shape is transferable but only when the organisation is itself a model producer.
- D. The shape and the thresholds are both transferable; the chapter's caution is about vocabulary, not substance.

## Question 9 — HITL-contract reconciliation: tighten, not loosen

A tier-2 agent's HITL contract specifies single-approver on external-communication actions — a loosening relative to the tier-2 profile's dual-control-within-team default on tier-1-equivalent actions. The engineering team argues "the contract is more specific to the agent's workflow; it should take precedence." Which chapter-5 answer applies?

- A. The contract takes precedence over the profile by specificity; the governance engineer should update the profile to match.
- B. The HITL contract **inherits the tier profile as its default** and may **tighten but not loosen**. A contract that single-approvers an action class the profile mandates dual-control for is a **classification-consistency failure**, caught at the control-profile check. The engineering team's options are to tighten the contract to match the profile, or to request a tier-change gate to move the agent to a tier whose profile permits single-approver. Per-agent negotiation of the profile is the opposite of tiering.
- C. The contract is advisory; only the profile is enforced.
- D. Both the contract and the profile are advisory until the risk register scores the residual risk.

## Question 10 — Constrained output is not content moderation

A new engineer configures a PII-redaction filter on an agent's outbound email and claims this satisfies the "constrained output" SAIF pillar. Chapter 6 refuses the framing. Which answer best captures the chapter-6 position?

- A. Content moderation and constrained output are the same discipline under different names.
- B. The engineer is right; PII redaction is a specific case of schema-bounded output.
- C. The two disciplines are **distinct**. Content moderation prevents toxic / PII output from reaching a human reader — a model-governance concern. **Constrained output** is the "no injection" discipline: it prevents the agent's output from being **interpreted as instructions by a downstream system** via schema-bounded tool invocation, allow-listed output channels, sanitisation at consumption sites, and mediated agent-to-agent passthrough. The MCP server-side schema (mod-304) is the primary enforcement point. An organisation with PII filters and no schema enforcement has the first discipline and lacks the second.
- D. Constrained output only applies to agent-to-agent flows; email is out of scope.

## Question 11 — Approver quorum for a downward tier change on a tier-1 agent

A product manager proposes downgrading `security-triage-01` from tier-1 to tier-2 on the grounds that "no dual-control was exercised in the last six months." The governance engineer reaches for the chapter-7 quorum table. Which answer applies?

- A. Downward moves are always single-approver because they relax controls, so the decision is simpler.
- B. The approver set is **governance engineer + risk engineer + kill-switch owner**. **Downward moves have the heaviest approval bar** because they **relax** controls — the organisation's exposure increases — so the quorum is heavier than for an equivalent upward move. The **kill-switch owner is in the loop for tier-1 or tier-2 downgrades** because they hold the operational revocation authority and are a party to any decision to weaken the controls the agent operates under.
- C. The move is valid as a self-attestation because six months of telemetry supports the change.
- D. The DPO must sign off because the agent handles security data; the risk engineer is not required.

## Question 12 — Record ownership across three roles

An auditor asks "what is this agent's inherent risk and is tier-2 sufficient control for its blast radius?" Chapter 7's record-ownership section argues the answer is a composition across three (or four) records. Which answer best captures the division?

- A. The governance engineer answers both questions from the classification record alone.
- B. The risk engineer owns both the classification and the register row and answers both questions from them.
- C. The answer composes four records and four owners: **classification record** and **tier control profile** (this role — `ai-agent-governance-engineer`, level 30); **risk register row** with inherent / residual / control-defeated risk (`ai-risk-engineer`, level 25, which **reads from** the classification and the profile); **control-effectiveness evidence** (shared — configuration view from this role, effectiveness-against-threats view from the risk engineer); **risk acceptance decision** (the organisation's designated risk-acceptance authority, often a senior leader or committee — not this role and not the risk engineer). The governance engineer produces the classification and the profile; they do **not** quote inherent risk and they do **not** make the acceptance decision.
- D. The agent self-reports its inherent risk via its own telemetry; the governance engineer confirms.

---

## Answer key

1. **C.** Chapter 1 "The classification record is not a risk assessment" is explicit that classification (level-30, this role) and risk assessment (level-25, `ai-risk-engineer`) are different artefacts owned by different roles; the register row **composes** classification with threat likelihood, control effectiveness, and residual exposure. Chapter 7 "The record-ownership division" names the division operationally. A single engineer writing both is operating outside scope on one of them.

2. **C.** Chapter 1 "Peer boundaries" and chapter 4 "The hard boundary with `agentic-safety-engineer`" are both explicit. Dangerous-capability evaluation stays with the safety engineer; the governance engineer consumes the **capability-floor policy** produced upstream. Chapter 1's anti-pattern "The agent crossed a biohazard-uplift threshold, so I escalated it to tier-1" is the exact failure mode in the question; chapter 4 "Evaluating the model directly" restates it as an anti-pattern.

3. **C.** Chapter 2 "Aggregation — the max rule" states the rule as the strictest (lowest-numbered) axis band, with a pseudocode `base = min(axes.capability, axes.blast_radius, axes.autonomy, axes.data_sensitivity)`. The chapter's load-bearing argument is that **controls do not average**: an agent with B1 needs the B1 control profile regardless of what the other axes score. "Averaging the axes" is explicitly named as the single most common mis-classification pattern.

4. **C.** Chapter 2 "The fence is the ceiling" is the direct rubric rule: capability is measured against what the agent *can* invoke, not what it *typically* invokes. The chapter's anti-pattern "Scoring on current usage, not fence" restates it. The rubric specifically names the trap of a fence containing a write-class tool with 90 days of idle telemetry — the fence is the ceiling.

5. **B.** Chapter 3 "Why 'high / medium / low' systematically mis-classifies" walks these three cases by name: chatty summariser (D), automated marketer (A), payment-aware helpdesk (B). In each case the single-tier scheme collapses to the modal band and loses the axis that drives the control profile; four axes catch the miss because the max rule pins the tier at the strictest band.

6. **B.** Chapter 3 "Threats the axes do *not* directly cover" names exactly three classes: model-level dangerous-capability thresholds (`agentic-safety-engineer`), adversarial robustness (`agentic-safety-engineer` for frontier models and `aiml-security-engineer` for standard), and organisational risk tolerance (`ai-risk-engineer`). Naming the gaps and the responsible role for each is the fourth-and-final part of the audit-defence package.

7. **B.** Chapter 4 "The capability-floor rule" is explicit: if the frontier-safety evaluation places the model at a documented threshold, the capability axis for any deployment of that model has a **corresponding floor band, regardless of the fence**. The worked example in the chapter is literally this question: the model imposes a C2 floor; the otherwise-C3 fence still lands at the C2 floor via `min(floor, fence-derived) = floor` when the floor is stricter. "Ignoring the capability floor because the fence is narrow" is listed as an explicit anti-pattern.

8. **B.** Chapter 4 "Why the shape, not the thresholds" and "The shape, abstracted" lay out the six common fields (graded scale, per-grade evaluations, trigger conditions, mitigation packages, pre-commitment, independent review) and claim those **generalise**. The thresholds and evaluations score the *model's* hazardous capabilities and stay with `agentic-safety-engineer`; the enterprise scale scores the *deployment's* risk. "Reproducing an RSP at the deployment layer" is the chapter's first anti-pattern.

9. **B.** Chapter 5 "The HITL-contract reconciliation" states the reconciliation rule verbatim: "The HITL contract for an agent inherits the tier's approval-gate field as its default. A HITL contract may **tighten** but not **loosen** the default." A single-approver contract for an action class the profile mandates dual-control for is a classification-consistency failure. The chapter's anti-pattern "Loosening in the HITL contract" names the failure mode explicitly.

10. **C.** Chapter 6 "Pillar 1 — constrained output" and the chapter's anti-pattern "Content moderation framed as constrained output" are the direct answers. Content moderation prevents toxic output reaching a human reader (a model-governance surface); constrained output prevents the agent's output from being interpreted as commands by a downstream system — schema-bounded tool invocation, allow-listed output channels, mediated agent-to-agent passthrough, sanitisation at consumption sites. The MCP server-side schema from mod-304 is the primary enforcement point.

11. **B.** Chapter 7 "Gate approvers" gives the quorum table directly: downward moves at tier-1 or tier-2 require **governance engineer + risk engineer + kill-switch owner**. The chapter's three "load-bearing observations" underline this: downward moves have the heaviest approval bar because they relax controls, and the kill-switch owner is in the loop for tier-1 or tier-2 downgrades because they hold operational revocation authority.

12. **C.** Chapter 7 "The record-ownership division" enumerates the four records and their four owners: classification record and control profile (this role), risk register row (`ai-risk-engineer`), control-effectiveness evidence (shared between the two), and risk-acceptance decision (the organisation's risk-acceptance authority — neither this role nor the risk engineer). "When an auditor asks 'is tier-2 sufficient control for this blast radius?' the answer is a composition" is the chapter's framing.
