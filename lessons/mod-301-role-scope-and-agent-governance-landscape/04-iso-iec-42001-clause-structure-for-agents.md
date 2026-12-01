# ISO/IEC 42001 clause structure for agent governance

> **This chapter answers:** when the auditor shows up with [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) in hand, which clauses does the agent control plane need to be ready for, and where does [ISO/IEC 42005:2025](https://www.iso.org/standard/44545.html) slot in?

## Why ISO/IEC 42001 matters alongside NIST AI RMF

NIST AI RMF is a **risk-management framework**. ISO/IEC 42001 is an **auditable management-system standard**. The two are complementary:

- NIST AI RMF tells you *what risks to manage and how to think about management*. No certificate.
- ISO/IEC 42001 tells you *how to prove you have a working management system*. Certifiable.

If your organisation is pursuing ISO/IEC 42001 certification, this role will be asked to produce the engineering artifacts that line up against specific clauses. Even if certification is not the goal, the clause structure is a useful second coordinate system — it exposes failure modes (document control, nonconformity handling, continual improvement) that the NIST vocabulary leaves implicit.

Fuller mastery of clause-by-clause implementation is the `senior-ai-governance-architect` level 50 territory. For a level-30 engineering specialist, the goal in this chapter is to know *which clauses touch this role's deliverables* and *what evidence to pre-emptively ship.*

## ISO/IEC 42001 structure at a glance

42001 is a management-system standard, following the **high-level structure** shared by ISO 9001, ISO 27001, and others:

- **Clause 4** — Context of the organization
- **Clause 5** — Leadership
- **Clause 6** — Planning
- **Clause 7** — Support
- **Clause 8** — Operation
- **Clause 9** — Performance evaluation
- **Clause 10** — Improvement

Clauses 4–6 are strategic and owned above this role; clauses 7–10 are operational and *touch this role directly*. Annex A lists controls ("objectives and controls that may be used to address risks and opportunities") grouped into themes; many of them are directly instantiated by this role's deliverables.

Below, each operational clause is read against the six surfaces from chapter 02 and the NIST subcategories from chapter 03.

## Clause 7 — Support (competence, documentation, communication)

Clause 7 covers:

- **7.1 Resources** — the resources the AI management system needs.
- **7.2 Competence** — competencies required and how they are maintained.
- **7.3 Awareness** — stakeholders are aware of AI policy and their role.
- **7.4 Communication** — internal and external communication about the AI system.
- **7.5 Documented information** — control of documented information.

Direct touchpoints for this role:

- **7.2 Competence** — competence for operating the identity / policy / audit / incident surfaces. The role itself exists against this clause: level-30 engineering specialist in the agent control plane is the competence 42001 is asking for. The deliverable: a competence map that reads back against the six surfaces.
- **7.5 Documented information** — every policy bundle, identity profile, MCP server attestation, HITL runbook, audit schema, incident playbook ships with structured metadata (version, owner, review date, approver, scope). This is a direct hit for the role's **artifact hygiene**. Use a consistent header on every artifact; that header is what the auditor reads.

Example artifact header (apply to every policy / profile / runbook this role ships):

```yaml
---
title: "MCP server onboarding — HR / Workday"
artifact-type: mcp-server-attestation
owner: ai-agent-governance-engineer
reviewer: ai-evaluation-engineer
version: 1.3.0
approved-on: 2026-09-15
next-review: 2027-03-15
scope:
  agent-fleet: hr-assistant-prod
  blast-radius-tier: T2
nist-ai-rmf: [MAP-4.1, MEASURE-2.6, MANAGE-3.1]
iso-iec-42001-clauses: [8.1, 8.3, Annex-A-third-party]
regulatory: [eu-ai-act-article-15, gdpr-article-25]
---
```

## Clause 8 — Operation (planning and control, risk assessment, risk treatment)

Clause 8 is the operational heart of the standard and the clause that an agent-governance engineer spends the most audit energy against:

- **8.1 Operational planning and control** — plan, implement, and control the processes needed to meet AI-system requirements.
- **8.2 AI risk assessment** — perform AI risk assessments at planned intervals.
- **8.3 AI risk treatment** — treat identified AI risks.
- **8.4 AI system impact assessment** — assess potential impacts on individuals, groups, societies.

### 8.2 and 8.3 — risk assessment and treatment

For an agent, the risk assessment and treatment pipeline is:

1. Risk is identified upstream by the `ai-governance-analyst` (first-draft) and the `ai-risk-engineer` (model-level harm model).
2. This role **extends** the risk picture to the control-plane surfaces: for each identified risk, which of the six surfaces would catch it? Which control is instantiated?
3. The treatment is the control-plane artifact: a policy rule, an approval gate, a revocation primitive, an identity constraint, a tool-scope narrowing, a lifecycle gate.
4. Residual risk after treatment is documented and either accepted (by the named risk owner) or escalated.

Evidence this role ships for 8.2 / 8.3: the **control-coverage matrix** per agent — one row per identified risk, columns for primary surface, secondary surface, control, residual risk, owner. Crosswalked to NIST AI RMF subcategories.

### 8.4 — AI system impact assessment (ISO/IEC 42005 interop)

[ISO/IEC 42005:2025](https://www.iso.org/standard/44545.html) is a dedicated standard on **AI system impact assessments**, published in 2025 as a companion to 42001. It gives a structured shape for assessing impacts on individuals, groups, and society.

For an agent, the impact-assessment structure a 42005-conformant draft should carry:

- **Context** — purpose, stakeholders, deployment surface, autonomy level.
- **Data and model inputs** — where data comes from, model(s) used, provenance.
- **Potential impacts** — on affected individuals, on groups, on society.
- **Mitigations** — controls applied, residual impact, who signed off.
- **Review cadence** — when the assessment is revisited.

The `ai-governance-analyst` (level 15) produces a 42005-shape first draft from intake. This role adds the technical sections:

- **Identity model** — what principal identity does the agent carry, who is the delegating human (if any), what is the assurance level.
- **Authorization envelope** — what the policy bundle allows, what it denies, under what conditions.
- **Tool surface** — list of approved MCP servers / APIs, with the supply-chain attestation and consent-receipt format for each.
- **Oversight profile** — at what blast-radius threshold does a human approval gate fire, under which protocol, by whom.
- **Audit profile** — what events are emitted, how long they are retained, what action-receipt schema is in force.
- **Incident profile** — triage shapes relevant to this agent, kill-switch path, revocation path.
- **Lifecycle profile** — intake artifact, certification sign-off, rotation schedule, decommission trigger.

Shipping the technical sections against the analyst's 42005-shape draft *is* this role's contribution to 8.4.

## Clause 9 — Performance evaluation (monitoring, internal audit, management review)

Clause 9 covers:

- **9.1 Monitoring, measurement, analysis, evaluation** — the AMS is monitored.
- **9.2 Internal audit** — audits at planned intervals.
- **9.3 Management review** — top management reviews at planned intervals.

Direct touchpoints:

- **9.1** — the agent-governance telemetry (identity / authorization / tool-use / audit / incident metrics) is the operational monitoring data. This role contributes the schema and ensures the runtime emits it; the `ai-evaluation-engineer` (level 35) builds the evaluation surface on top. The evidence shape is the dashboard + the sampling / aggregation documentation.
- **9.2** — internal audit draws on the artifacts this role ships. The clean failure mode is an audit that cannot complete because the artifact inventory is incomplete. The counter is the artifact header from clause 7.5 above: if every artifact is self-describing, the internal audit is a readable traversal.
- **9.3** — management review is the head-of-governance layer, consuming aggregates. This role contributes the program-metrics inputs via mod-312.

## Clause 10 — Improvement (nonconformity, corrective action, continual improvement)

Clause 10 covers:

- **10.1 Continual improvement** — the AMS improves over time.
- **10.2 Nonconformity and corrective action** — nonconformities are identified, corrected, and documented.

Direct touchpoints:

- **10.2 Nonconformity and corrective action** — every agent incident is a nonconformity. The agent-specific incident playbook (mod-309) has to produce the three artifacts clause 10.2 asks for: the nonconformity record, the corrective action, and the evidence of effectiveness. The **regression-fixture back-feed** (mod-309) is the "evidence of effectiveness" step: confirmed incident → added to the policy-regression suite → re-run on every bundle commit → nonconformity cannot recur without CI seeing it.
- **10.1** — the evidence this role ships for continual improvement is the periodic re-authoring of the policy bundles, identity profiles, and audit schemas in response to the measured drift from clause 9.1.

## Annex A — control themes this role instantiates

Annex A of 42001 is informative, not normative — it lists control objectives organised into themes, and the organisation decides which controls apply.

The Annex A themes an agent control plane routinely instantiates (the exact clause numbering within Annex A has evolved across drafts; always read against the published version in force):

- **Policies related to AI** — the artifact hygiene from 7.5 is the instantiation.
- **Internal organization** — the engagement contract with peers (chapter 07).
- **Resources for AI systems** — the identity + policy + tool-registry + audit substrate.
- **Impact assessment of the AI system** — the 42005-shape impact assessment with the technical sections this role contributes.
- **Information for interested parties** — the artifacts in a readable form (per clause 7.4).
- **Use of AI systems** — the operational envelope: who is authorised, under what conditions, with what oversight.
- **Third-party and customer relationships** — the vendor-attestation contract (mod-310); the MCP server supply-chain attestation (mod-304).

The useful discipline is: whenever this role ships an artifact, note on the artifact *which Annex A control objective it instantiates*. Over 6–12 months, the artifact collection becomes a self-documenting control library with 42001 Annex A coverage as a side effect.

## A compact mapping: six surfaces × clauses × NIST subcategories

A dense but useful reference table:

| Surface | 42001 clauses most touched | NIST AI RMF most touched |
|---|---|---|
| 1. Identity | 7.5, 8.1, 8.3, Annex A (use of AI systems) | GOVERN-1, MANAGE-2.1 |
| 2. Authorization | 7.5, 8.1, 8.3, Annex A (use of AI systems) | MANAGE-2.3, MEASURE-2.6, MEASURE-2.7 |
| 3. Tool use | 7.5, 8.1, 8.2, 8.3, Annex A (third-party) | MAP-4, MANAGE-3.1, MEASURE-2.6 |
| 4. Lifecycle | 7.2, 7.5, 8.1, 8.4, 10.1 | GOVERN-4, GOVERN-5, MANAGE-4 |
| 5. Oversight / HITL | 7.4, 7.5, 8.1, 8.3 | GOVERN-2, MANAGE-2.3, MANAGE-4.1 |
| 6. Audit / incident | 7.5, 9.1, 9.2, 10.2 | MEASURE-2.6/2.7/2.8, MANAGE-4.1, MANAGE-4.3 |

Pinned to a team wiki, this table answers two recurring questions in one glance: "what clause does our policy-bundle work support?" and "what engineering artifact does clause 9.1 need from us?"

## Reading list for 42001 fluency at level 30

The role does not need to be an ISO lead implementer or lead auditor (those are 50 / 60 escalations), but it does need enough fluency to read a clause, recognise which surface it touches, and ship the evidence. The minimal reading set:

- ISO/IEC 42001:2023 — the standard itself (text behind a paywall; many organisations have institutional access via their quality / security team).
- ISO/IEC 42005:2025 — the AI impact-assessment companion.
- ISO/IEC 23894:2023 — AI risk management guidance; useful as a bridge between 42001 and the NIST framework vocabulary.
- One worked certification case study from your organisation's industry sector (vendor-published or published by the certifying body) to ground the generic clauses in a concrete audit.

## Summary

- ISO/IEC 42001 is the **auditable management-system standard**; it complements NIST AI RMF, which is risk-management but non-auditable.
- Clauses **7 (Support)**, **8 (Operation)**, **9 (Performance evaluation)**, **10 (Improvement)** are the ones that touch this role directly; 4–6 are strategic and owned above.
- **Clause 7.5 (Documented information)** is where the role's artifact-hygiene habit pays off: every policy / profile / runbook carries a self-describing header with version, owner, scope, framework crosswalks.
- **Clause 8.4 (AI system impact assessment)** interops with **ISO/IEC 42005:2025** — the analyst ships a first-draft 42005 impact assessment; this role adds the technical sections (identity, authorization, tool surface, oversight, audit, incident, lifecycle).
- **Clause 10.2 (Nonconformity)** is operationalised by the regression-fixture back-feed: every confirmed incident becomes a regression test.
- Annex A themes are instantiated organically by this role's artifacts; label them explicitly and the artifact collection becomes a self-documenting control library.

Chapter 05 overlays the regulatory surface on top of the NIST and ISO vocabularies — EU AI Act, Colorado AI Act, EO 14110 + OMB M-24-10 / M-25-22, EU AI Office GPAI Code of Practice.
