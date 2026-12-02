# Quiz 01 — Role scope and the agent governance control-plane landscape

**Format:** 10 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all seven chapters of mod-301.

---

## Question 1 — The clean boundary with `ai-risk-engineer`

A partner team asks: "The underlying model has a measured guardrail-evasion rate of 4% against prompt injection — can we still deploy the agent that wraps it?" Which answer best describes how this role should engage?

- A. This is a model-centric risk question — route it entirely to the `ai-risk-engineer` and wait for their recommendation before taking any action.
- B. This is a control-plane question — the `ai-risk-engineer` already answered the model-safety question with the 4% number, and this role now decides whether the control plane (policy, tool scoping, HITL thresholds, revocation path) can constrain blast radius enough to deploy the agent anyway.
- C. This is a legal question — forward it to counsel for an EU AI Act Article 15 opinion.
- D. This is a platform question — ask the `agent-platform-engineer` whether their PDP can enforce a rule that references the 4% guardrail-evasion rate.

## Question 2 — Localising an incident to a surface

An incident report lands: "Three weeks after a user left the company, the HR assistant agent was still drafting emails under their identity because the IdP revocation did not propagate to the agent's refresh-token store." Which **single** control-plane surface is the primary owner of the missing primitive?

- A. Surface 2 (Authorization) — the PDP should have denied the request.
- B. Surface 3 (Tool use) — the MCP server should not have accepted the stale credential.
- C. Surface 4 (Lifecycle) — decommission is explicit protocol: tokens revoked, SCIM entry retired, policy bundle removed, retention honoured.
- D. Surface 6 (Audit / incident) — the audit log should have detected the stale credential.

## Question 3 — The MEASURE subcategory for agent safety at runtime

Chapter 03 names one MEASURE subcategory whose non-agent reading is "run the adversarial-ML and red-team battery before each release," and whose agent-lens extension includes tool-catalog scanning, delegation-chain safety on production samples, and PDP decision-distribution drift monitoring. Which subcategory is it?

- A. `MEASURE-2.7` (Security and resilience).
- B. `MEASURE-2.8` (Human subject protection).
- C. `MEASURE-2.9` (Explanation / validation / documentation).
- D. `MEASURE-2.6` (Evaluated regularly for safety risks).

## Question 4 — What binds the atomic unit of attribution

Chapter 02 (Surface 6) and Chapter 03 (MEASURE-2.9) describe the "action receipt" as the atomic unit of attribution for mutating actions. Which combination of elements best matches the action-receipt specification the chapters give?

- A. Model version + prompt hash + tool-output chain + policy decision ID + human-approval ID (if any) + delegation chain (JWT `act` / `may_act`).
- B. Session cookie + user agent + IP address + timestamp.
- C. OAuth access token + refresh token + client ID.
- D. Model version + evaluation harness score + fairness metric + privacy audit result.

## Question 5 — Where the clause-structure habit pays off

Chapter 04 argues that **one specific ISO/IEC 42001 clause** is where the role's "artifact-header hygiene" habit pays off — every policy bundle, identity profile, MCP attestation, HITL runbook, audit schema, and incident playbook carries a YAML header with version, owner, scope, framework crosswalks. Which clause is it?

- A. Clause 8.4 — AI system impact assessment.
- B. Clause 9.2 — Internal audit.
- C. Clause 7.5 — Documented information.
- D. Clause 10.2 — Nonconformity and corrective action.

## Question 6 — The 42005 interop split with the analyst

Chapter 04 describes a specific split between the `ai-governance-analyst` and this role for the ISO/IEC 42005-shape AI system impact assessment. Which best describes the split?

- A. The analyst writes the whole 42005 assessment; this role reviews and signs off.
- B. The analyst produces a first-draft impact assessment from intake (context, data flows, stakeholders, affected rights); this role adds the technical sections (identity model, authorization envelope, tool surface, oversight profile, audit profile, incident profile, lifecycle profile).
- C. This role writes the whole 42005 assessment; the analyst files it in the GRC system.
- D. Both roles write independent 42005 drafts and a senior architect reconciles them.

## Question 7 — EU AI Act article for automatic logging

The agent-governance engineer's audit substrate — immutable storage of OpenTelemetry-GenAI events with agent-specific extensions — is the direct engineering translation of which EU AI Act article identified in chapter 05?

- A. Article 14 (Human oversight).
- B. Article 50 (Transparency obligations).
- C. Article 73 (Serious-incident reporting).
- D. Article 12 (Automatic logging).

## Question 8 — Colorado AI Act stacking on EU AI Act

Chapter 05 distinguishes the Colorado AI Act's consumer-rights obligations from the EU AI Act's human-oversight obligations. For an agent that makes a consequential decision (e.g., loan triage) under **both** regimes, which statement most accurately describes the overlap?

- A. The two regimes impose identical obligations — satisfying EU AI Act Article 14 automatically satisfies Colorado.
- B. The two regimes conflict irreconcilably — a deployer must choose one.
- C. The Colorado consumer-rights obligations (notice of the decision, right to correction, opportunity to appeal to a human, explanation of adverse decisions) overlap with but extend EU AI Act Article 14, so the control-plane artifacts that satisfy Article 14 may need extension to satisfy Colorado's notice + appeal path.
- D. Colorado applies only to developers and never to deployers, so a deployer of an in-house agent faces only the EU AI Act obligations.

## Question 9 — SAIF's three agent principles

Chapter 06 names three principles from Google's agent-security addendum to SAIF that map directly onto this curriculum's surfaces. Which set of three principles does the chapter cite?

- A. Expand foundations; extend detection; automate defenses.
- B. Agents must have well-defined human controllers; agents' powers must have limitations; agents' actions and planning must be observable.
- C. Confidentiality; integrity; availability.
- D. Prevent; detect; respond.

## Question 10 — The scope-defence redirect to counsel

Chapter 05 states a standing rule for this role on the regulatory surface. A product manager asks: "Is this specific use of the loan-triage agent a 'consequential decision' under Colorado AI Act §6-1-1702?" Which response best honours the standing rule?

- A. Issue a written opinion based on your own reading of the statute — this role has read the regulation and is accountable for the engineering contract.
- B. Package the question for counsel with the agent's design artifacts attached — this role reads the regulation and ships the engineering artifacts; counsel interprets.
- C. Defer entirely to the `senior-ai-governance-architect` — cross-jurisdiction interpretation is their scope.
- D. Add the question to the backlog for the `ai-governance-analyst` — regulatory tracking is their scope.

---

## Answer key

1. **B.** Chapter 01 draws the clean boundary: the risk engineer studies the model; the agent-governance engineer studies the control plane around a model-using agent. "Is the model safe enough" is a risk-engineer question; "can the control plane constrain blast radius enough to deploy anyway" is this role's question.

2. **C.** Chapter 02 explicitly uses the "agent kept acting with a credential 90 days after the original human left" example as a surface-4 (lifecycle) failure, and chapter 04 reinforces that decommission — tokens revoked, SCIM entry retired, policy bundle removed — is a lifecycle-surface responsibility. The audit surface would detect it but the missing primitive is lifecycle decommission.

3. **D.** Chapter 03's `MEASURE-2.6` section uses the exact framing — non-agent reading is pre-release red-team battery; agent-lens extension adds tool-call safety (tool catalog scan), delegation-chain safety on production samples, PDP decision-distribution drift, and context-hygiene prompt-injection probes.

4. **A.** Chapter 02 (Surface 6 — Audit / incident) specifies the receipt content as "signed receipt binding model version + prompt hash + tool-output chain + policy decision ID + human-approval ID (if any) + delegation chain (JWT `act` / `may_act`)"; chapter 03 (MEASURE-2.9) echoes this as the compose set for action-level explanation.

5. **C.** Chapter 04 §7.5 is titled "Documented information" and is explicitly where "every policy bundle, identity profile, MCP server attestation, HITL runbook, audit schema, incident playbook ships with structured metadata (version, owner, review date, approver, scope)." The YAML example in the chapter lives under this clause.

6. **B.** Chapter 04 §8.4 describes the interop: the `ai-governance-analyst` (level 15) produces a 42005-shape first draft from intake; this role adds the seven technical sections (identity model, authorization envelope, tool surface, oversight profile, audit profile, incident profile, lifecycle profile).

7. **D.** Chapter 05 maps Article 12 (Automatic logging) to "the OpenTelemetry-GenAI event schema with the agent-specific extensions, immutably stored, retained per Article 72" — the raw audit substrate. Article 72 governs the post-market monitoring *plan*; Article 12 is the logging substrate itself.

8. **C.** Chapter 05's Colorado section states the overlap explicitly: "the Colorado overlay often adds the *consumer-rights* obligation to the EU AI Act's *human-oversight* obligation. The two overlap but are not identical; the control-plane artifacts that satisfy Article 14 may need extension to satisfy Colorado's notice + appeal path."

9. **B.** Chapter 06 cites the three principles from "An Introduction to Google's Approach for Secure AI Agents" verbatim: well-defined human controllers; limited powers; observable actions and planning — and maps them to surfaces 1+5, 2+3, and 5+6 respectively.

10. **B.** Chapter 05 opens with the standing rule: "the agent-governance engineer reads the regulation; counsel interprets it; the engineer ships the technical artifacts." Chapter 07's out-of-scope list reinforces that legal opinion on AI regulation is always a counsel escalation.
