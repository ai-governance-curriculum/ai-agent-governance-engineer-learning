# Job Requirements — AI Agent Governance Engineer

**Role level:** 30 (hands-on engineering specialist — AI Governance family)
**Track:** `ai-agent-governance-engineer-learning`
**Research window:** 2026-09-04 → 2026-12-04 (last 90 days)
**Today:** 2026-12-04
**Live postings sampled this cycle:** 30 (26 in-window; 4 slightly older postings retained for cross-posting fingerprint continuity)

This file documents the requirements catalog used to maintain the AI Agent Governance Engineer curriculum. Raw normalised data lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json); the planned curriculum lives in [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json); this cycle's proposed additions live in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json).

## Status — first live-sample cycle (2026-12-04)

The 2026-12-01 bootstrap session had `WebSearch` / `WebFetch` permissions deferred; this cycle performed the first live sampling across the 18 equivalent titles catalogued in [`.aicg/job-requirements.json → research_status.equivalent_titles_to_search`](.aicg/job-requirements.json). 30 distinct postings were retrieved — 26 within the 90-day window (2026-09-04 → 2026-12-04) and 4 slightly older postings retained for continuity (Walmart, Comcast, Roche, Apex Systems).

**Headline findings:**

- The curriculum's 12-module / 3-project / 274-hour scope is validated by the sample. No requirement theme materially shifted versus the authoritative-reference scaffold.
- The **non-human / agent identity engineering** theme (mod-302) is the load-bearing requirement at **frequency 0.70** — it is cited explicitly in ~18 of 26 in-window postings.
- The **MCP governance** theme (mod-304) clears 0.40 and is now standard hiring vocabulary; **Salesforce Agentforce, JPMorgan, Lumos, Databricks, Okta Auth0** all require it at working depth.
- **OAuth 2.1 / Token Exchange / DPoP / SPIFFE / mTLS** substrate (mod-302) appears most explicitly in JPMorgan (names RFC 8693 by number), Baselayer (names JWK thumbprint, pairwise-sub, Signature-Input), and Comcast (names SPIFFE/SPIRE + Workload Identity Federation). OpenAI, Citizens, Wells Fargo, Walmart, Okta all cite OAuth 2.0 / OIDC verbatim.
- **Verifiable Credentials / Decentralized Identity** (SD-JWT-VC, OID4VC, DID) surfaced in 2 postings (JPMorgan, Baselayer) as `preferred` — below the 3-posting / 0.30 threshold. Tracked as **emerging-06**; not added to curriculum this cycle.
- **AWS Bedrock AgentCore** surfaced in 3 postings (EPAM, ComTec, Amazon). Vendor-specific and already covered within mod-310 vendor landscape (added to `authoritative_references`).
- **A2A protocol governance** appeared explicitly in 1 posting (Intellias Agent Gateway). Still below threshold — tracked as **emerging-01**.

**Delta decision:** [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) contains **zero net additions** (0 modules, 0 exercises, 0 projects). The continuity-bias gates in the research packet (≥ 3 distinct postings in the last 90 days, ≥ 0.30 posting-frequency, and not coverable by extending an existing module) are not cleared by any observed requirement that is not already covered.

## Methodology

1. Fanned WebSearch across the 18 equivalent-title variants listed in `research_status.equivalent_titles_to_search`, prioritised by the employer shortlist in the prior cycle's `needs_research_note`.
2. WebFetched each distinct hit, normalised `(employer, title, url, date_observed, location, seniority, salary_verbatim, summary_quotes, themes_hit)`. 30 postings retained after de-duplication and application of `title_disambiguation_guardrails`.
3. Recomputed per-requirement `frequency` as `postings-hitting-theme / in-window-postings` with the in-window-postings denominator set to 26 (the 2026-09-04 → 2026-12-04 slice).
4. Applied the **ownership rule** — assign primary coverage to the lowest-level role that genuinely requires the skill; higher-level tracks link back rather than duplicate.
5. Checked each emerging theme against the three continuity gates: ≥ 3 distinct in-window postings AND ≥ 0.30 frequency AND not coverable by extending an existing module. No theme cleared.
6. Authored the strictly-additive delta in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) as empty arrays with a documented rationale.

## Requirement themes → curriculum ownership

| # | Theme | Freq | Owner role | Coverage |
|---|---|---|---|---|
| 1 | Positioning the role on the ladder; mapping the agent-governance control plane (identity → authorization → tools → lifecycle → oversight → audit → incidents) to NIST AI RMF, ISO/IEC 42001, EU AI Act, CISA + NCSC Secure AI System Development baselines | 0.20 | `ai-agent-governance-engineer` (this) | [`mod-301-role-scope-and-agent-governance-landscape`](lessons/mod-301-role-scope-and-agent-governance-landscape) |
| 2 | Non-human / agent identity engineering — OAuth 2.1 client credentials + token exchange + DPoP + mTLS, dynamic client registration, SPIFFE / SPIRE workload attestation, JWT access tokens, NIST SP 800-63 assurance ladder for machine identity | **0.70** | `ai-agent-governance-engineer` | [`mod-302-non-human-identity-and-oauth-21-for-agents`](lessons/mod-302-non-human-identity-and-oauth-21-for-agents) |
| 3 | Fine-grained agent authorization — RBAC / ABAC / ReBAC / capability models, policy-as-code with OPA / Rego, Cedar, OpenFGA / SpiceDB, Rich Authorization Requests (RFC 9396), step-up (RFC 9470), CAEP, zero-trust PDP / PEP split (NIST SP 800-207) | 0.35 | `ai-agent-governance-engineer` | [`mod-303-authorization-and-policy-as-code-for-agents`](lessons/mod-303-authorization-and-policy-as-code-for-agents) |
| 4 | Tool-use and MCP governance — MCP server registry and approval workflow, MCP authorization flow, consent-receipt capture, tool supply-chain assurance (NIST SP 800-204D), A2A identity propagation, OWASP Agentic AI threats | 0.40 | `ai-agent-governance-engineer` | [`mod-304-tool-use-and-mcp-governance`](lessons/mod-304-tool-use-and-mcp-governance) |
| 5 | Agent lifecycle governance — registration (ISO 42005 impact-assessment-shape intake), certification / attestation, SCIM 2.0 provisioning, rotation, decommission (OWASP NHI Top 10 improper-offboarding control), privacy-by-design (GDPR Article 25) | 0.31 | `ai-agent-governance-engineer` | [`mod-305-agent-lifecycle-governance`](lessons/mod-305-agent-lifecycle-governance) |
| 6 | Human-in-the-loop and delegation architecture — consent flows, approval gates, override hierarchy, dual control, long-running-workflow interrupts, OAuth token exchange + step-up + OIDC CIBA, EU AI Act Article 14 obligations | 0.31 | `ai-agent-governance-engineer` | [`mod-306-human-in-the-loop-and-delegation`](lessons/mod-306-human-in-the-loop-and-delegation) |
| 7 | Agent risk classification and deployment tiering — capability × blast radius × autonomy × data sensitivity, Preparedness / RSP-style tiering adapted to agent fleets, link into ai-risk-engineer's register, OWASP Agentic AI threats | 0.23 | `ai-agent-governance-engineer` | [`mod-307-agent-risk-classification-and-deployment-tiering`](lessons/mod-307-agent-risk-classification-and-deployment-tiering) |
| 8 | Audit, attribution, and action receipts — OpenTelemetry-GenAI event schema, action receipts, immutable audit logs, reproduction bundles tying every mutating action back to model version + prompt + tool-output chain + policy decision | 0.35 | `ai-agent-governance-engineer` | [`mod-308-audit-attribution-and-action-receipts`](lessons/mod-308-audit-attribution-and-action-receipts) |
| 9 | Agent-specific incident response — triage for jailbreak-mediated tool abuse / exfil chain / unauthorised action chains, CAEP + SSF revocation, RCA via audit diffs, Article 73 packaging, regression-fixture back-feed | 0.19 | `ai-agent-governance-engineer` | [`mod-309-agent-incident-response`](lessons/mod-309-agent-incident-response) |
| 10 | Vendor landscape and build-vs-buy — identity (Okta Agent IQ, Microsoft Entra Agent ID, SGNL, Veza, Lumos, Astrix, Oasis, ConductorOne), policy (Permit.io, AWS Verified Permissions), AI-governance platforms (Credo AI, Holistic AI, ModelOp, Monitaur, ServiceNow AI Control Tower, IBM watsonx.governance), tool registries (Arcade, Composio), AWS Bedrock AgentCore, Salesforce Einstein Trust Layer / Agentforce | 0.23 | `ai-agent-governance-engineer` | [`mod-310-vendor-landscape-and-build-vs-buy`](lessons/mod-310-vendor-landscape-and-build-vs-buy) |
| 11 | Regulatory mapping for agents — EU AI Act Articles 10 / 14 / 15 / 50 / 72 / 73, EU AI Office GPAI Code of Practice, NIST AI RMF GenAI Profile MEASURE / MANAGE, GDPR Articles 22 / 25, Colorado AI Act, EO 14110 + OMB M-24-10 + M-25-22 | 0.23 | `ai-agent-governance-engineer` | [`mod-311-regulatory-mapping-for-agents`](lessons/mod-311-regulatory-mapping-for-agents) |
| 12 | Cross-functional agent-governance program at team scope — intake cadence, agent registry, governance-council briefings, release-assurance handoff to ai-evaluation-engineer, control-library escalation to senior-ai-governance-architect, certifications portfolio (IAPP AIGP, CIPP, ForHumanity, ISO/IEC 42001 LI/LA) | 0.23 | `ai-agent-governance-engineer` | [`mod-312-cross-functional-agent-governance-program`](lessons/mod-312-cross-functional-agent-governance-program) |
| 13 | Python / Go / HTTP / identity-protocol engineering fluency at the level required to implement OAuth 2.1 flows, SPIFFE SVID consumers, OPA / Rego / Cedar policies, OpenTelemetry instrumentation | 0.73 (prereq) | `ai-infra-junior-engineer` (level 10) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 14 | AI-governance-analyst legwork — AI-system-inventory maintenance (now including agents), framework crosswalks, first-draft impact assessments, regulatory tracking | 0.15 (lower-level) | `ai-governance-analyst` (level 15) | Linked out |
| 15 | Model-centric AI risk engineering methodology (harm-model authoring, LLM / agent red-team, adversarial-ML, fairness / privacy / guardrail-effectiveness) | 0.19 (lower-level) | `ai-risk-engineer` (level 25) | Consumed as familiarity; linked out |
| 16 | Agent-platform implementation — agent runtime, MCP registry, tool gateway, model gateway, safety plane that enforce this role's governance | 0.19 (peer / higher) | `agent-platform-engineer` (level 40) | mod-303, mod-304, mod-308 write the control contract; the platform-engineering implementation is linked out |
| 17 | Frontier-agent red-team methodology and dangerous-capability evaluation depth | 0.12 (higher) | `agentic-safety-engineer` (level 40) | Enterprise depth stays here; frontier depth linked out |
| 18 | Release-assurance / audit-trail / regulator-facing methodology depth | 0.12 (higher) | `ai-evaluation-engineer` (level 35) | Interface in mod-312; methodology linked out |
| 19 | Enterprise AI control-library architecture, policy taxonomy, cross-jurisdiction reconciliation | 0.08 (higher) | `senior-ai-governance-architect` (level 50) | Contributions in mod-312; architecture linked out |
| 20 | Program leadership, board reporting, regulator engagement | 0.04 (higher) | `head-of-ai-governance` (level 60) / `chief-ai-officer` (level 70) | Linked out |

## Emerging themes — below curriculum threshold this cycle

| # | Candidate theme | In-sample freq | Current coverage | Recommendation |
|---|---|---|---|---|
| E1 | A2A protocol governance as a named requirement — identity propagation, trust-chain validation, cross-tenant delegation, revocation across A2A boundaries | 0.04 (1 posting: Intellias Agent Gateway) | Working depth in [`mod-304`](lessons/mod-304-tool-use-and-mcp-governance) and [`mod-308`](lessons/mod-308-audit-attribution-and-action-receipts) | Watch — if frequency clears 0.30 next cycle, split out a dedicated exercise in mod-304 on A2A identity propagation |
| E2 | Cross-vendor Shared-Signals / CAEP integration for near-real-time revocation of agent access across identity + policy + tool-registry providers | 0.00 verbatim (adjacent signal from OpenAI, JPMorgan 'revocation' language) | Working depth in [`mod-303`](lessons/mod-303-authorization-and-policy-as-code-for-agents) and [`mod-309`](lessons/mod-309-agent-incident-response) | Watch — may deserve a dedicated exercise in mod-309 if fleet-wide revocation becomes a hiring gate |
| E3 | Enterprise agent use-case registry / inventory as a named requirement — Credo AI / ServiceNow AI Control Tower / Microsoft Entra Agent ID catalog patterns, intake automation, agent-system-of-record discipline | 0.08 (2 postings: Deloitte Cyber AI Governance, Amgen Responsible AI Manager) | Working depth in [`mod-305`](lessons/mod-305-agent-lifecycle-governance) and [`mod-312`](lessons/mod-312-cross-functional-agent-governance-program) | Watch — if hiring frequency clears 0.30, codify as a dedicated lab in mod-305 |
| E4 | Cost attribution and FinOps for agent workloads at governance scope — per-agent / per-session / per-tool cost accounting; budget ceilings tied to agent scope and tier | 0.00 | Threaded through [`mod-305`](lessons/mod-305-agent-lifecycle-governance) and [`mod-312`](lessons/mod-312-cross-functional-agent-governance-program) | Watch — no live-sample signal; revisit next cycle |
| E5 | Governance of third-party / partner / in-house model-garden choices for agents — vetting process, allowlist / blocklist, model-specific agent-tier constraints | 0.04 (1 posting: Salesforce 'decide which models it uses') | Threaded through [`mod-310`](lessons/mod-310-vendor-landscape-and-build-vs-buy) and [`mod-311`](lessons/mod-311-regulatory-mapping-for-agents) | Watch — if named explicitly, add an exercise in mod-310 on model-garden allowlist authoring |
| E6 | Verifiable Credentials / Decentralized Identity (SD-JWT-VC, OID4VC, W3C VC, DID) applied to machine-to-machine trust for agents | 0.08 (2 postings: JPMorgan preferred-qual, Baselayer preferred-qual) | Not covered. mod-302 teaches OAuth 2.1 / JWT (RFC 9068) / DPoP but does not teach SD-JWT-VC / OID4VC / W3C VC / DID. | Watch — 2 postings × 0.08 frequency does not clear the ≥3 / ≥0.30 gate. Both are `preferred`, not required. Do not add content this cycle. If next cycle sees ≥ 3 postings and ≥ 0.30, propose an **exercise in mod-302** titled "Verifiable-Credential and DID-based agent identity for machine-to-machine trust" rather than a new module |

## Posting evidence

| # | Employer | Title | Location | Posted | Seniority | Salary (verbatim) |
|---|---|---|---|---|---|---|
| P001 | OpenAI | Software Engineer, Agent Identity | San Francisco, CA | 2026-11-18 | Senior | $350,000-$405,000 USD |
| P002 | Anthropic | Security Risk & Compliance, Agent Security | San Francisco, CA / New York | 2026-10-05 | Senior (8+ yrs) | $255,000-$345,000 USD |
| P003 | Citizens Financial Group | Distinguished Engineer - Non Human & Agentic Identity | 11 US cities | 2026-09-04 | Distinguished (10+ yrs) | $175,000-$250,000 + incentive |
| P004 | NVIDIA | Staff Security Engineer - PAM and Agentic Identity | Santa Clara, CA | 2026-09-11 | Staff (8+ yrs) | $168,000-$270,250 + equity |
| P005 | Adobe | Senior AI Engineer, Agentic Governance | Bucharest, Romania | 2026-10-27 | Senior (5+ yrs) | not disclosed |
| P006 | EPAM Systems | AI Engineer - MCP Platform Governance | Colombia (Remote) | 2026-10-28 | Mid (2+ yrs) | not disclosed |
| P007 | Salesforce | Applied AI Architect, Governance & Trust | United Kingdom | 2026-11-28 | Architect (5+ yrs) | not disclosed |
| P008 | ServiceNow (Veza) | Sr Software Engineer - Agent Identity Security - Veza | Santa Clara, CA | 2026-10-19 | Senior (3+ yrs) | $143,200-$243,400 + equity |
| P009 | Google DeepMind | Research Engineer, Agentic Security for Gemini | Mountain View, CA | 2026-11-21 | Research Engineer | $174,000-$252,000 |
| P010 | Google DeepMind | Research Engineer, Gemini Agent Safety Post Training | Mountain View, CA | 2026-10-15 | Research Engineer | not disclosed |
| P011 | Databricks | Staff Security Software Engineer, Agentic Security Engineering | Remote - US (CA) | 2026-10-06 | Staff (7+ yrs) | $231,400-$397,650 USD |
| P012 | Lumos | Software Engineer, AI Agent Governance | Remote US (+/- 4h PT) | 2026-10-27 | Mid (1+ yrs) | $133,500-$150,000 + equity |
| P013 | Amazon | Agentic Engineer - Security, US Amazon Dedicated Cloud Security | Jessup, MD (TS/SCI) | 2026-09-16 | Engineer | not disclosed |
| P014 | Wells Fargo | Principal Engineer - Agentic Identity Security | Charlotte, NC; Columbus, OH; Irving, TX | 2026-10-14 | Principal | not disclosed |
| P015 | JPMorgan Chase | Lead Software Engineer - Agentic Identity | Plano, TX | 2026-11-23 (first seen 2026-08-18) | Lead (5+ yrs) | not disclosed (est. ~$130K-$155K) |
| P016 | Cisco | Senior Staff Engineer - Agentic Identity | California | 2026-10-29 | Senior Staff | not disclosed in snapshot |
| P017 | Baselayer | Senior Engineer, Agentic Identity | San Francisco, CA (hybrid) | 2026-11-25 | Senior | $200,000-$340,000 + equity |
| P018 | Deloitte | Manager, AI Risk & Validation | 26 US cities | 2026-11-15 (closes 2026-12-15) | Manager (7+ yrs) | $141,200-$278,300 |
| P019 | Deloitte | Cyber AI Governance and Privacy Consultant | Richmond, VA (multi-city) | 2026-11-10 | Consultant (2+ yrs) | not disclosed |
| P020 | Intellias | Security & Governance Engineer - MCP Protocol | Remote (EU) | 2026-11-05 | Engineer | not disclosed |
| P021 | Intellias | Senior Platform Engineer (Agent Gateway) | Remote (EU) | 2026-10-30 | Senior | not disclosed |
| P022 | Okta | Senior Software Engineer, AI Agentic Experience (Auth0) | United States | 2026-10-08 | Senior | $159,000-$239,000 |
| P023 | Okta | Staff Software Engineer, AI Agentic Experience (Auth0) | United States | 2026-11-05 | Staff | not disclosed in snapshot |
| P024 | Okta | Principal Forward Deployed Engineer - Okta for AI Agents | United States (field) | 2026-10-12 | Principal | not disclosed |
| P025 | ServiceNow (Veza) | Sr Staff AI Engineer - Veza | Minneapolis, MN / Remote | 2026-08-29 | Sr Staff (8+ yrs) | $171,900-$300,800 + equity |
| P026 | Amgen | Responsible AI Manager - Agentic AI Governance | Washington, D.C. / Remote | 2026-08-31 | Manager | $126,510.60-$171,161.40 |
| P027 | Walmart | Staff SE, NHI / Agentic Identity *(outside 90-day window; still open)* | Sunnyvale, CA | 2026-03-29 | Staff (8+ yrs) | $143,000-$286,000 + equity |
| P028 | Comcast | Security Engineer, Agentic AI & Identity *(outside 90-day window)* | Mount Laurel, NJ | 2026-07-21 | Engineer | not disclosed |
| P029 | F. Hoffmann-La Roche AG | Senior Agentic AI Engineer for Regulated Clinical Data *(outside 90-day window)* | Mississauga, Canada | 2026-08-15 | Senior | not disclosed |
| P030 | Apex Systems | Agent Identity Engineer *(outside 90-day window)* | United States (12mo contract) | 2026-06-09 | Engineer | $75-$82/hr W2 |

See [`.aicg/job-requirements.json → postings[]`](.aicg/job-requirements.json) for the full normalised record including verbatim requirement quotes and `themes_hit` for each posting.

## Ownership map — quick reference

- **AI Governance Analyst** (level 15, [`ai-governance-analyst-learning`](../ai-governance-analyst-learning)) — owns operational analyst work: intake, inventory, framework crosswalks, first-draft impact assessments, control tracking, regulatory tracking, reading eval / red-team evidence and filing it. This agent-governance engineer consumes those analyst artifacts (now including an *agent* use-case inventory) and adds engineering depth on top.
- **AI Risk Engineer** (lower / adjacent peer, level 25, [`ai-risk-engineer-learning`](../ai-risk-engineer-learning)) — owns the engineering craft of model-centric AI risk. This agent-governance engineer extends that peer's methodology to the agent control plane; harm models and red-team findings for agents remain owned by that peer and consumed here.
- **LLM Application Developer / RAG Engineer** (peers, level 25) — build the LLM applications and retrieval substrate this role governs.
- **Agentic AI Engineer** (peer, level 30, AI Engineering family, [`agentic-ai-engineer-learning`](../agentic-ai-engineer-learning)) — builds the agents this role governs; peer handoff is bidirectional (this role sets the governance contract, that peer ships agents under it).
- **AI Eval Engineer** (peer, level 30, AI Engineering family, [`ai-eval-engineer-learning`](../ai-eval-engineer-learning)) — owns application-layer evaluation methodology (traces, judges, RAG eval, eval-gated CI/CD). This role consumes agent-safety eval results from that peer as governance evidence.
- **AI Evaluation Engineer** (peer / next-up, level 35, Governance family, [`ai-evaluation-engineer-learning`](../ai-evaluation-engineer-learning)) — owns release-assurance / audit-trail / regulator-facing methodology depth. This role produces the agent-governance evidence that peer packages into release-assurance reviews.
- **AI Infra Security / Security** (peer / next-up, level 35) — owns deep ML/AI security at platform scale and enterprise identity-platform depth. This role covers agent identity / authorisation at working depth; platform-scale identity engineering is linked out.
- **Agent Platform Engineer** (peer / next-up, level 40, AI Engineering family, [`agent-platform-engineer-learning`](../agent-platform-engineer-learning)) — builds the internal agent platform (runtime, MCP registry, tool gateway, model gateway, safety plane). This role writes the governance contract that platform enforces; that peer implements and operates the enforcement surface. The two roles iterate against each other continuously. (Validated by Intellias Agent Gateway + EPAM MCP Platform Governance postings in the live sample.)
- **Agentic Safety Engineer** (higher, level 40, Governance family, [`agentic-safety-engineer-learning`](../agentic-safety-engineer-learning)) — owns frontier-agent red-team methodology and dangerous-capability evaluation depth. This role's agent-governance depth is bounded at enterprise / production-agent scope; frontier-lab depth is linked out. (Validated by DeepMind + Databricks postings.)
- **Senior AI Governance / Risk Architect** (next-up architecture, level 50, [`senior-ai-governance-architect-learning`](../senior-ai-governance-architect-learning)) — owns control-library architecture, policy taxonomy, cross-jurisdiction reconciliation. This role contributes agent-specific control content to the enterprise catalog. (Validated by Wells Fargo 'reference architectures, engineering standards' language.)
- **Head of AI Governance** (level 60) / **Chief AI Officer** (level 70) — leadership scope. (Validated by Salesforce 'AI governance and risk work with C-suite stakeholders' at the upper edge of this IC role.)

## Salary summary

Live salary data across the in-window sample validates the earlier scaffold band.

- **Hyperscaler / frontier-lab band ($230K–$405K):** OpenAI `Software Engineer, Agent Identity` $350K–$405K; Databricks `Staff Security Software Engineer, Agentic Security Engineering` $231K–$397K; Anthropic `Security Risk & Compliance, Agent Security` $255K–$345K; NVIDIA `Staff Security Engineer, PAM and Agentic Identity` $168K–$270K; Google DeepMind `Research Engineer, Agentic Security for Gemini` $174K–$252K; Baselayer `Senior Engineer, Agentic Identity` $200K–$340K.
- **Enterprise / identity-vendor band ($140K–$290K):** ServiceNow/Veza `Sr SE, Agent Identity Security` $143K–$243K; ServiceNow/Veza `Sr Staff AI Engineer` $171K–$300K; Okta `Senior SE, AI Agentic Experience (Auth0)` $159K–$239K; Citizens Bank `Distinguished Engineer, NHI & Agentic Identity` $175K–$250K; Walmart `Staff SE, NHI / Agentic Identity` $143K–$286K; Deloitte `Manager, AI Risk & Validation` $141K–$278K.
- **Entry / mid / contract band ($130K–$170K and hourly):** Amgen `Responsible AI Manager, Agentic AI Governance` $126K–$171K; Lumos `SE, AI Agent Governance` $133K–$150K; Apex Systems contract `Agent Identity Engineer` $75–$82/hr W2; JPMorgan Chase `Lead SE, Agentic Identity` external-estimate ~$130K–$155K.

**Overall:** US totals $130K–$405K across titles; the "Agent Identity / Agentic Identity engineer" title cluster anchors the $150K–$250K enterprise band and the $230K–$400K hyperscaler / frontier-lab band.
