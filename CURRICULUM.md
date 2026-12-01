# AI Agent Governance Engineer Curriculum

<!-- aicg:orientation:start -->
> **Start here:** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md). Where this role sits relative to the model, what it owns, and who it works with across the sibling curricula.
<!-- aicg:orientation:end -->

> Curriculum plan authored 2026-12-01 under the WebSearch-unavailable bootstrap convention — see [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) and [`.aicg/job-requirements.json`](.aicg/job-requirements.json). The autonomous loop will populate lesson content, exercises, labs, quizzes, and project walkthroughs as modules ship.

## Overview

**Level 30, AI Governance family.** The AI Agent Governance Engineer owns the *engineering craft* of the control plane for autonomous and semi-autonomous AI agents. The role is not a model-risk engineer (that is [`ai-risk-engineer`](../ai-risk-engineer-learning) at level 25) and not a platform engineer (that is [`agent-platform-engineer`](../agent-platform-engineer-learning) at level 40); it sets the governance contract that the platform enforces and consumes the model-risk methodology the risk engineer ships. The curriculum spans six control-plane surfaces:

- **Identity** — non-human / agent identity with OAuth 2.1 (client credentials, token exchange, DPoP, mTLS, dynamic client registration, native / device / CIBA flows), SPIFFE / SPIRE workload attestation, JWT access-token profiles, NIST SP 800-63 assurance mapping, OWASP NHI Top 10 as the test oracle.
- **Authorization** — fine-grained RBAC / ABAC / ReBAC / capability-model authoring; policy-as-code with OPA / Rego, Cedar, OpenFGA / SpiceDB (Zanzibar); Rich Authorization Requests (RFC 9396); step-up challenges (RFC 9470); continuous access evaluation (CAEP); the NIST SP 800-207 zero-trust PDP / PEP split.
- **Tool use** — Model Context Protocol server registry + approval workflow + authorization flow; consent-receipt capture; A2A identity propagation; tool-supply-chain assurance per NIST SP 800-204D; agent-SDK governance review (Anthropic Claude Agent SDK, OpenAI Agents SDK, Google ADK, LangGraph).
- **Lifecycle** — ISO/IEC 42005-shape intake, certification / attestation gates, SCIM 2.0 provisioning, credential-rotation discipline, decommission / revocation runbooks, GDPR Article 25 privacy-by-design defaults.
- **Oversight** — EU AI Act Article 14 human-oversight primitives; consent architecture with OIDC CIBA; approval gates for high-blast-radius actions; dual control, override hierarchy, deadman / kill-switch design; framework interrupt primitives review.
- **Audit + incident** — OpenTelemetry-GenAI event schema; action-receipt and reproduction-bundle authoring; immutable audit logs aligned to EU AI Act Article 72 post-market monitoring; incident triage, CAEP revocation playbooks, Article 73 serious-incident packaging; regression-fixture back-feed.

Threading on top: an agent risk-classification and deployment-tiering scheme (Preparedness / RSP-shape adapted for enterprise capability-fences), the vendor-landscape and build-vs-buy matrix (Okta Agent IQ, Microsoft Entra Agent ID, SGNL, Veza, Lumos, Astrix, Oasis, ConductorOne; Credo AI, Holistic AI, ModelOp, Monitaur, ServiceNow AI Control Tower, IBM watsonx.governance; Arcade, Composio), the regulatory crosswalk (EU AI Act, GDPR Articles 22 / 25, Colorado AI Act, EO 14110 + OMB M-24-10 + M-25-22), and the cross-functional governance program at team scope.

## Ownership rule

Assign primary coverage to the lowest-level role that genuinely requires the skill. Higher-level tracks link to that owner unless additional depth, architectural context, or leadership scope is required.

This role owns the engineering craft of the agent-governance control plane. It defers:

- **Down** to [`ai-infra-junior-engineer`](../ai-infra-junior-engineer-learning) (level 10) for engineering-craft prerequisites (Linux, Git, Python, HTTP APIs, OAuth 2.0 basics), to [`ai-governance-analyst`](../ai-governance-analyst-learning) (level 15) for operational analyst legwork (AI-system-inventory including agents, framework crosswalks, first-draft impact assessments, regulatory tracking), to [`ml-engineer`](../ml-engineer-learning) (level 20) for classical ML fundamentals, to [`ai-risk-engineer`](../ai-risk-engineer-learning) (level 25) for model-centric AI risk engineering (harm-model authoring, LLM / agent red-team, adversarial-ML, fairness / privacy / guardrail-effectiveness methodology), to [`llm-application-developer`](../llm-application-developer-learning) (level 25) for LLM / prompt / tool-call / streaming fundamentals, and to [`rag-engineer`](../rag-engineer-learning) (level 25) for retrieval substrate.
- **Sideways** to [`agentic-ai-engineer`](../agentic-ai-engineer-learning) (peer, level 30) for build-altitude agent engineering (builds the agents this role governs), [`ai-eval-engineer`](../ai-eval-engineer-learning) (peer, level 30) for application-layer evaluation methodology, and [`model-evaluation-engineer`](../model-evaluation-engineer-learning) (peer, level 30) for statistical / benchmark / calibration methodology.
- **Up-sideways** to [`agent-platform-engineer`](../agent-platform-engineer-learning) (peer / next-up, level 40) for platform implementation of the enforcement surface (agent runtime, MCP registry, tool gateway, model gateway, safety plane), to [`ai-evaluation-engineer`](../ai-evaluation-engineer-learning) (peer / next-up, level 35) for release-assurance / audit-trail / regulator-facing methodology, and to [`security-learning`](../security-learning) / [`ai-infra-security`](../ai-infra-security-learning) (peer / next-up, level 35) for platform-scale ML/AI security and identity-platform depth.
- **Up** to [`agentic-safety-engineer`](../agentic-safety-engineer-learning) (level 40) for frontier-agent red-team methodology and dangerous-capability evaluation, to [`senior-ai-governance-architect`](../senior-ai-governance-architect-learning) (level 50) for control-library architecture and cross-jurisdiction reconciliation, to [`head-of-ai-governance`](../head-of-ai-governance-learning) (level 60) for program leadership and board reporting, and to [`chief-ai-officer`](../chief-ai-officer-learning) (level 70) for executive scope.
- **Out of scope** to legal / privacy / compliance counsel (this role packages regulatory obligations for counsel to interpret; it does not issue legal opinions) and to SecOps / DFIR (SOC-side incident handling; this role feeds agent-specific signal to SecOps).

## Module plan

Totals: **12 modules, 154 hours** + **3 projects, 120 hours** → **274 hours** (level-30 band is 260–300 hours).

| # | Module | Hours | Focus |
|---|---|---|---|
| mod-301 | [Role Scope and the Agent Governance Control-Plane Landscape](lessons/mod-301-role-scope-and-agent-governance-landscape) | 10 | Level-ladder position, six control-plane surfaces, NIST AI RMF + ISO/IEC 42001 + EU AI Act framing, engagement contract with peers |
| mod-302 | [Non-Human Identity and OAuth 2.1 for Agents](lessons/mod-302-non-human-identity-and-oauth-21-for-agents) | 18 | OAuth 2.1 flows, Dynamic Client Registration, Token Exchange, DPoP + mTLS, JWT claim profiles, SPIFFE / SPIRE, NIST SP 800-63 assurance, OWASP NHI Top 10 |
| mod-303 | [Authorization and Policy-as-Code for Agents](lessons/mod-303-authorization-and-policy-as-code-for-agents) | 16 | RBAC / ABAC / ReBAC / capability choice, OPA / Rego, Cedar, OpenFGA / SpiceDB (Zanzibar), RFC 9396 RAR, RFC 9470 step-up, CAEP, NIST SP 800-207 PDP / PEP, policy-regression suites |
| mod-304 | [Tool-Use and Model Context Protocol (MCP) Governance](lessons/mod-304-tool-use-and-mcp-governance) | 18 | MCP registry + approval workflow, MCP Authorization, consent-receipt capture, A2A identity propagation, NIST SP 800-204D supply chain, OWASP Agentic AI threats, SDK governance review |
| mod-305 | [Agent Lifecycle Governance](lessons/mod-305-agent-lifecycle-governance) | 12 | ISO 42005 intake, certification gates, SCIM 2.0, credential rotation, decommission runbooks, GDPR Article 25 defaults |
| mod-306 | [Human-in-the-Loop, Consent, and Delegation](lessons/mod-306-human-in-the-loop-and-delegation) | 12 | EU AI Act Article 14 primitives, consent capture, Token Exchange + Step-Up + CIBA composition, approval gates, deadman / kill switches, framework interrupts |
| mod-307 | [Agent Risk Classification and Deployment Tiering](lessons/mod-307-agent-risk-classification-and-deployment-tiering) | 12 | Four-axis classification (capability × blast-radius × autonomy × data), RSP / Preparedness / FSF as shape templates, tier-based control profiles, SAIF agent-security pillars, risk-register handoff |
| mod-308 | [Audit, Attribution, and Agent Action Receipts](lessons/mod-308-audit-attribution-and-action-receipts) | 12 | OpenTelemetry-GenAI schema + events, action-receipt authoring, immutable audit logs, reproduction bundles, JWT act / may_act claim flows, EU AI Act Article 72 logs |
| mod-309 | [Agent-Specific Incident Response](lessons/mod-309-agent-incident-response) | 10 | Triage for jailbreak-mediated tool abuse / exfil chain / unauthorised action chain, CAEP + SSF revocation, RCA via audit diffs, Article 73 packaging, regression-fixture back-feed |
| mod-310 | [Vendor Landscape and Build-vs-Buy](lessons/mod-310-vendor-landscape-and-build-vs-buy) | 10 | Identity vendors (Okta Agent IQ, Microsoft Entra Agent ID, SGNL, Veza, Lumos, Astrix, Oasis, ConductorOne), policy vendors (Permit.io, AWS Verified Permissions), AI-governance platforms (Credo AI, Holistic AI, ModelOp, Monitaur, ServiceNow AI Control Tower, IBM watsonx.governance), tool registries (Arcade, Composio), build-vs-buy matrix, OMB M-25-22 vendor attestation |
| mod-311 | [Regulatory Mapping for Agents](lessons/mod-311-regulatory-mapping-for-agents) | 12 | EU AI Act Articles 10 / 14 / 15 / 50 / 72 / 73, EU AI Office GPAI Code of Practice, NIST AI RMF GenAI Profile MEASURE / MANAGE, GDPR Articles 22 / 25, Colorado AI Act, EO 14110 + OMB M-24-10 + M-25-22 |
| mod-312 | [Cross-Functional Agent Governance Program](lessons/mod-312-cross-functional-agent-governance-program) | 12 | Program cadence, governance-council briefings, agent-governance slice of model / system / dataset cards, handoff contracts to peer and higher tracks, certifications portfolio (IAPP AIGP, CIPP, ForHumanity, ISO/IEC 42001 LI/LA) |

## Project plan

| # | Project | Hours | Focus |
|---|---|---|---|
| project-301 | [Non-Human Identity and Policy Pack for One Agent Fleet](projects/project-301-non-human-identity-and-policy-pack-for-one-agent-fleet) | 35 | Identity + policy half of an agent-governance pack: OAuth 2.1 / DCR / Token Exchange / DPoP / SPIFFE / JWT claim profile; OPA + Cedar + OpenFGA bundles with policy-regression suite; CAEP wire; NIST SP 800-63 assurance claim. Integrates mod-301, mod-302, mod-303. |
| project-302 | [MCP Governance and Lifecycle Stack for One Agent Fleet](projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet) | 35 | Tool-use + lifecycle + oversight half: MCP server registry with three onboarded servers; SDK governance rubric; ISO 42005 intake + certification gate + decommission runbook; HITL pack with CIBA + step-up + dual control. Integrates mod-304, mod-305, mod-306. |
| project-303 | [End-to-End Agent Governance Package for One Regulated Use Case](projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case) | 50 | Composite capstone: tiering, audit + action receipts, mock indirect-prompt-injection incident end-to-end, vendor build-vs-buy with OMB M-25-22 attestation, regulatory crosswalk, mock governance council. Integrates mod-307, mod-308, mod-309, mod-310, mod-311, mod-312 on top of projects 301 and 302. |

## How to study this curriculum

1. Read [`PREREQUISITES.md`](PREREQUISITES.md) and confirm the entry-skill checklist — this is a level-30 engineering specialist track and assumes solid Python / HTTP / OAuth 2.0 and working familiarity with model-centric AI risk engineering.
2. Work through the modules in order — mod-301 sets the control-plane framing; mod-302 and mod-303 land the identity + authorization substrate the rest of the curriculum builds on; mod-304 adds the tool-use governance surface; mod-305–mod-309 extend the lifecycle, oversight, tiering, audit, and incident surfaces; mod-310–mod-312 sit at the integration / program layer.
3. Projects 301 and 302 land the engineering pack for one chosen agent fleet; project 303 is the capstone that composes both into a regulated-use-case deliverable and exercises the handoffs to peer and higher-level tracks.

## Research status

This curriculum was authored under the WebSearch-unavailable bootstrap convention — the `postings[]` array in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) is empty by design and all per-requirement frequencies are recorded as `"needs-research"`. The first autonomous research cycle should fan out against the title variants and employer shortlist in `research_status.equivalent_titles_to_search` and `needs_research_note`, rebuild per-requirement frequencies, and prune any requirement that stays below 0.10 across two consecutive cycles.
