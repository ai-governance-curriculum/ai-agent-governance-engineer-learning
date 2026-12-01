# AI-governance platforms — the marketed-vs-shipped honesty check

> **This chapter answers:** when a vendor positions itself as an "AI governance platform" and asserts agent coverage, how do we honestly map what their product ships against the seven surfaces from [chapter 1](01-scope-and-the-procurement-legal-boundary.md), separating the inventory / policy-management layer they actually deliver from the agent-runtime-plane marketing they attach to it?

## The AI-governance-platform category and its agent-coverage story

AI-governance platforms predate the agent wave by several years. Their primary category was built around **model governance** — use-case inventory, model-risk workflow, policy-and-control library, assessment questionnaires, regulatory crosswalks, model cards and documentation, assurance-report storage. [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [ISO/IEC 42001:2023](https://www.iso.org/standard/42001), [EU AI Act Articles 9–17](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), and [ISO/IEC 42005:2025](https://www.iso.org/standard/44545.html) each shape the category's feature grid.

As organisations started deploying agents, every platform in the category added "agent support" to its marketing. Some added genuine shipped capability — an agent-specific entity type on the inventory, an intake template tailored to an ISO 42005-shape agent registration, assessment questionnaires drawn from OWASP agentic risks. Many added it as a narrative — agents are a sub-type of "AI use case" in the existing inventory, with no shipped primitive specific to agent governance. The honesty check in this chapter is distinguishing the two.

The surfaces where an AI-governance platform *can* add genuine value against the agent-governance control plane:

- **Surface 4 (lifecycle)** — the AI use-case registry from [mod-305 ch 2 (ISO 42005)](../mod-305-agent-lifecycle-governance). This is the AI-governance platform's native home; they ship a GRC-style inventory that can hold the agent-registration record.
- **Surface 5 (oversight)** — the human-approval workflow and assessment-questionnaire primitives that drive the certification gate from [mod-305 ch 3 (certification)](../mod-305-agent-lifecycle-governance). An AI-governance platform ships review workflow out of the box.
- **Surface 6 (audit) — document / attestation store side.** The platform typically stores assurance reports, model cards, impact assessments, policy mappings — the *documentation* layer of the audit plane. It does not store the runtime action-receipts from [mod-308](../mod-308-audit-attribution-and-action-receipts); a separate OTLP-fed immutable log does.
- **Surface 7 (incident) — regulator-package side.** Some platforms store regulator correspondence, incident-disclosure records, Article 73 projections. They do not run the containment, revocation, or RCA.

The surfaces where an AI-governance platform *rarely* adds genuine value — and where marketing most often overclaims:

- **Surface 1 (identity).** Platforms occasionally ship a "connector" to Okta / Entra; they do not issue tokens, do not revoke sessions, do not carry the claim profile.
- **Surface 2 (authorisation).** Platforms sometimes ship a "policy engine", which on inspection is a GRC-style policy mapping (cite a policy statement, link controls to it), not a PDP.
- **Surface 3 (tool use / MCP).** Platforms sometimes add a tool-catalog entry, but not a signed registry, not a tool-call gateway, not a consent-receipt emitter.
- **Surface 6 (audit) — runtime side.** Platforms do not ship the OTLP pipeline, the receipt signer, the Merkle-chain append-only store, the reproduction-bundle authoring.

A clean AI-governance-platform evaluation scores the platform on **surfaces 4, 5, and 6 (documentation side), 7 (regulator-package side)** as the native scope, and treats all other surface claims with the evidence-tier discipline from [chapter 1](01-scope-and-the-procurement-legal-boundary.md).

## The honesty-check rubric

Each platform is scored against a 2-column rubric:

| Marketed capability | Shipped capability |
|---|---|
| What the vendor's website / collateral asserts about agent governance | What the current GA docs describe, with URLs |

For each platform, enumerate every claim about agent governance from the vendor's marketing surface. For each claim, determine evidence tier from [chapter 1](01-scope-and-the-procurement-legal-boundary.md). The output is a per-platform honesty-check matrix that goes into the vendor-positioning record.

## Vendor map — AI-governance platforms

### Credo AI — Governance Suite, Use Case Registry

[Credo AI's Governance Suite](https://www.credo.ai/) ships an AI use-case registry, policy library, assessment workflows, and regulatory crosswalks. The Use Case Registry is the primary surface — a GRC-shape inventory of AI systems with risk classification, approvals, and policy mapping. Credo AI has positioned agent governance as an extension of the existing registry. <!-- needs-research: confirm Credo AI's 2026-12 product-feature coverage of agent-specific primitives — specifically whether the Use Case Registry entity supports agent sub-types (orchestrator, worker, tool-user) and whether the platform ships an MCP-server-shaped sub-component. See https://www.credo.ai/ for current positioning. -->

What to score:

- **Surface 4 (lifecycle).** Strong — native AI use-case registry. Score 2–3 on the use-case entry; score separately on whether an agent is a first-class entity or a sub-component.
- **Surface 5 (oversight).** Review workflow and assessment questionnaires ship as primitives. Score 2 subject to the questionnaire content being agent-appropriate (vs. generic model-risk).
- **Surface 6 (documentation side).** Attestation and policy-mapping storage; score 2.
- **Surface 7 (regulator package).** Crosswalks to EU AI Act, NIST AI RMF, ISO 42001 ship as primitives. Score 2 subject to the agent-specific Article 73 projection mapping.
- **Other surfaces.** Not Credo AI's lane. Score 0 unless a specific GA claim can be cited.

### Holistic AI — AI Governance platform

[Holistic AI](https://www.holisticai.com/) covers AI governance, bias auditing, LLM risk assessment, and an audit platform. The pitch spans governance workflow and technical risk-assessment tooling in one platform. <!-- needs-research: confirm Holistic AI's 2026-12 product scope on agent-specific primitives — specifically the agent-risk-assessment vocabulary and whether it maps to OWASP Agentic AI threats. See https://www.holisticai.com/ for current positioning. -->

What to score:

- **Surface 4 (lifecycle).** Use-case inventory and lifecycle tracking. Score 2.
- **Surface 5 (oversight).** Review workflow + risk-assessment questionnaires. Score 2.
- **Surface 6 (documentation side).** Report storage, audit-artefact management. Score 2.
- **Surface 7.** Regulatory mapping with vendor-maintained crosswalks. Score 2 subject to the specific crosswalk being current to the 2026-12 EU AI Act implementing acts.

### ModelOp — Model lifecycle governance

[ModelOp](https://www.modelop.com/) grew from classical ML / predictive-model lifecycle governance with focus on model-risk management, model inventory, and model-monitoring. Agent coverage is an extension of the model-lifecycle framing. <!-- needs-research: confirm ModelOp's 2026-12 agent-specific coverage — specifically whether the model entity has been extended to agent orchestration semantics (delegation chains, tool fences) or whether agents are still modelled as a type of model. See https://www.modelop.com/ for current positioning. -->

What to score:

- **Surface 4.** Model-inventory is strong; agent-inventory is strong-adjacent. Score 2 with the caveat that modelling an agent as a model loses the delegation / tool-fence semantics; the organisation must extend the inventory schema to represent agents correctly.
- **Surface 5 / 6 / 7.** Review workflow, documentation storage, crosswalks. Score 2.

### Monitaur — regulated-industry model governance

[Monitaur](https://monitaur.ai/) focuses on regulated-industry (insurance, financial services, healthcare) model governance with strong model-monitoring and auditing. Agent coverage is reported as an extension. <!-- needs-research: confirm Monitaur's 2026-12 coverage of agent-specific primitives and the regulated-industry crosswalks (NAIC Model Bulletin on AI in insurance, SR 11-7 model risk guidance, HIPAA agent-adjacent). See https://monitaur.ai/ for current positioning. -->

What to score:

- **Surface 4 / 5 / 6.** Model-governance primitives apply; score 2 with the same caveat as ModelOp on the model-vs-agent entity mismatch.
- **Surface 7.** Sector-specific crosswalks are the differentiator — valuable for regulated-industry deployers.

### ServiceNow — AI Control Tower

[ServiceNow AI Control Tower](https://www.servicenow.com/products/ai-control-tower.html) is a comparatively newer entrant anchored on the ServiceNow CMDB and workflow platform. The pitch is bringing AI use-case governance into the same system the organisation already uses for ITSM. <!-- needs-research: confirm ServiceNow AI Control Tower's 2026-12 shipped feature set — specifically CMDB CI classes for agent / MCP-server entities, approval-flow templates aligned to ISO 42005, and the integration surface with Veza (acquired) for NHI governance. See https://www.servicenow.com/products/ai-control-tower.html for current docs. -->

What to score:

- **Surface 4.** Natural home for the AI-use-case registry inside the CMDB. Score 2–3 for organisations already on ServiceNow; the Veza acquisition (chapter 2) makes the NHI-governance integration a selling point.
- **Surface 5.** ServiceNow workflow is the strength; score 2–3.
- **Surface 6.** Document store and attestation-ticket shape; score 2.
- **Surface 7.** Integration with the organisation's broader compliance surface is the differentiator.
- **Surface 1 (via Veza integration).** Score separately against the identity rubric from [chapter 2](02-identity-side-vendor-landscape.md); the ServiceNow + Veza combination claims coverage of sub-surfaces 1 and 3 on the identity side.

### IBM — watsonx.governance

[IBM watsonx.governance](https://www.ibm.com/products/watsonx-governance) is IBM's model-governance platform integrated with watsonx.ai and the broader IBM stack. Agent coverage is positioned as an extension. <!-- needs-research: confirm watsonx.governance's 2026-12 agent-specific feature set, specifically the integration with the Model Context Protocol if any, the agent-entity schema, and the regulatory crosswalks shipped out of the box. See https://www.ibm.com/products/watsonx-governance for current docs. -->

What to score:

- **Surface 4 / 5 / 6 / 7.** Mature on the model-governance primitives. Score 2 with the model-vs-agent entity caveat and a specific check on whether IBM has shipped an agent sub-entity by 2026-12.
- **Enterprise-context value.** Organisations on IBM stacks can get integrated inventory + model-registry + policy; the integration cost in heterogeneous stacks is the counter-weight.

### Fairly — AI governance

[Fairly AI](https://fairly.ai/) <!-- needs-research: confirm the 2026-12 product name and URL — "Fairly" is a common name and the company has previously positioned under variants. --> is an AI governance SaaS covering model inventory, risk assessment, and regulatory compliance tooling. <!-- needs-research: confirm Fairly's 2026-12 agent-specific feature set and whether it ships OWASP agentic-risk assessment templates. -->

What to score: standard AI-governance-platform rubric; score 2 on surfaces 4–7 subject to evidence tier.

### Enzai — AI governance

[Enzai](https://www.enzai.ai/) <!-- needs-research: confirm the 2026-12 product URL — Enzai has been a UK-based AI governance vendor. --> is an AI governance platform positioned for regulated industries, with EU AI Act mapping as a prominent differentiator. <!-- needs-research: confirm Enzai's 2026-12 agent-specific coverage and the specific EU AI Act implementing-act crosswalks that ship. -->

What to score: standard AI-governance-platform rubric; score 2 on surfaces 4–7 with specific attention to whether the EU AI Act crosswalk is current to the 2026-12 consolidated text and implementing acts.

### Trustible — AI governance

[Trustible](https://www.trustible.ai/) <!-- needs-research: confirm the 2026-12 product URL and positioning. --> is an AI governance platform covering risk assessment, inventory, and policy management. <!-- needs-research: confirm Trustible's 2026-12 agent-specific feature set. -->

What to score: standard AI-governance-platform rubric; score 2 on surfaces 4–7 subject to evidence tier.

## The marketing-vs-shipped vocabulary

Write every marketing claim into one of five bins. The bin is a hard cap on the vendor-positioning-record score:

| Bin | Example of a claim that falls here | Score cap |
|---|---|---|
| **Shipped-and-documented** | "The Use Case Registry supports an `agent` sub-type with fields `owner_person_id`, `tier`, `software_statement`. See docs.credo.ai/..." | 2–3 |
| **Shipped-but-undocumented** | "Our customers tell us they use the registry for agents" — vendor confirms privately | 1, with a `<!-- needs-research -->` naming the doc to request under NDA |
| **Preview / beta** | "Agent-Specific Risk Assessment is in private preview" | 1 max, with an expiry date |
| **Integration-adjacent** | "Our platform integrates with Okta Agent IQ" — the integration is a webhook that forwards events | 1 for the integration, 0 for the underlying capability (that belongs to Okta Agent IQ, score it there) |
| **Marketing-overreach** | "Full agent governance" with no documented primitive | 0, flagged as marketing-overreach |

The bin assignment, once made, becomes part of the vendor-positioning record and is re-evaluated each refresh.

## Where the platform does *not* replace the agent-governance control plane

Independent of vendor pick, the following pieces of the control plane remain this role's and the organisation's:

- **The agent-registry schema from [mod-305 ch 2](../mod-305-agent-lifecycle-governance).** Even when the platform ships a use-case registry, extending it to the agent schema with `tier`, `software_statement`, `owner`, `delegation_scope`, lifecycle state is on the organisation. Vendors ship the structure; the semantic content is bespoke.
- **The MCP registry from [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md).** Platforms model MCP servers as sub-components at best; the signed, gateway-enforcing registry is a separate artefact.
- **The policy-regression suite from [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md).** Platforms model *governance policy statements*, not *authorisation policy code*. The regression fixtures are code fixtures, not GRC records.
- **The OTLP pipeline + signed action receipts from [mod-308](../mod-308-audit-attribution-and-action-receipts).** Platforms store artefacts; they do not emit or sign runtime receipts.
- **The CAEP / SSF revocation playbooks from [mod-309 ch 3](../mod-309-agent-incident-response/03-caep-ssf-revocation-playbooks.md).** Platforms do not run revocation; they store incident records post-hoc.
- **The containment DAG from [mod-309 ch 4](../mod-309-agent-incident-response/04-containment-composition-and-dependencies.md).** Platforms are not in the runtime path.

Treating a platform as a substitute for any of the above is the single most common misreading of this vendor category and the one that lands in an auditor's finding.

## A worked positioning exercise — hypothetical

The same mid-size organisation from earlier chapters. The AI Council has asked for a recommendation among AI-governance platforms. Scoring:

- **ServiceNow AI Control Tower.** Already on ServiceNow for ITSM; the CMDB integration is a natural seam for surfaces 4 and 5. Score 2–3 on surfaces 4, 5, 6, 7 subject to the specific CI-class availability. **Recommendation: buy as the use-case registry and the review-workflow substrate; cross-reference the Veza integration against the identity recommendation from [chapter 2](02-identity-side-vendor-landscape.md).**
- **Credo AI.** Native agent-specific framing in the Use Case Registry; strong on the EU AI Act / NIST crosswalks. Score 2 on the four surfaces. **Recommendation: evaluate in parallel to ServiceNow; the decision rests on whether the ServiceNow-native embedding outweighs Credo AI's more AI-specific vocabulary.**
- **IBM watsonx.governance.** Appealing if the organisation already runs IBM stacks. **Recommendation: skip in this profile unless the model inventory already lives in IBM.**
- **Monitaur, ModelOp, Holistic AI, Fairly, Enzai, Trustible.** Evaluate per sector relevance — Monitaur for insurance / finance, Enzai for EU regulated use cases, the others on their per-feature strengths.

The output is a signed vendor-positioning record per platform. The build-vs-buy matrix in [chapter 6](06-build-vs-buy-matrix-authoring.md) composes these onto surfaces 4–7 and treats any claim on surfaces 1–3 or 6 (runtime) with the hard evidence tier cap.

## Anti-patterns specific to AI-governance platforms

- **"We bought the AI governance platform, we have agent governance."** The use-case registry is one surface. The platform does not ship the gateway, the AS, the PDP, the OTLP pipeline, or the containment DAG. Treat the platform purchase as a surface-4/5/6-documentation/7-regulator-package investment, not an end-to-end answer.
- **"Agents are a type of model."** Agents have delegation, tool use, planning, and multi-step state that models do not. A platform that cannot represent those is a half-fit; score cell-by-cell against the agent-entity schema from [mod-305 ch 2](../mod-305-agent-lifecycle-governance).
- **"Regulatory crosswalks shipped by the vendor are authoritative."** Crosswalks drift as regulators publish implementing acts. The vendor's 2024 crosswalk to the EU AI Act is old news by late 2026. Score the crosswalk's version date, not its existence.
- **"The platform stores our model cards and impact assessments, so the audit plane is covered."** The audit plane in [mod-308](../mod-308-audit-attribution-and-action-receipts) stores *runtime* receipts with chain-of-evidence, not *documentation* artefacts. Both are needed; neither replaces the other.
- **"Policy in the platform is the same as policy-as-code."** A platform's "policy" is usually a GRC-style control narrative; the policy that evaluates a tool-call decision in [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) is executable code. Scoring the two together is category confusion.
- **"The platform's connector to Okta Agent IQ gives us identity."** The connector is an integration seam. The underlying identity capability is Okta's; score it in [chapter 2](02-identity-side-vendor-landscape.md). Scoring the platform for *Okta's* capability is double-counting.
- **"The platform's workflow is Article 73."** [Mod-309 ch 7](../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md) is the Article 73 projection shape; a platform stores the projection but does not produce it. Producing it is this role's work.

## What this chapter does NOT cover

- **The identity vendors** that platforms integrate with — [chapter 2](02-identity-side-vendor-landscape.md).
- **The policy engines** that platforms sometimes claim to ship — [chapter 3](03-policy-plane-vendor-landscape.md).
- **The tool-registry / agent-gateway vendors** that platforms sometimes fold in via connectors — [chapter 5](05-tool-registry-and-agent-gateway-landscape.md).
- **The per-surface build-vs-buy matrix** that composes these per-vendor scores — [chapter 6](06-build-vs-buy-matrix-authoring.md).
- **The attestation obligations** an AI-governance platform inherits, especially the OMB M-25-22 shape — [chapter 7](07-vendor-attestation-templates-m-25-22.md).

## Summary

- AI-governance platforms are strongest on surfaces 4 (lifecycle / registry), 5 (oversight workflow), 6 (documentation storage), and 7 (regulator-package storage). They are weakest on identity, authorisation, tool use, and runtime-side audit.
- The honesty check is binning every marketing claim into *shipped-and-documented*, *shipped-but-undocumented*, *preview*, *integration-adjacent*, or *marketing-overreach*, with the bin as a hard cap on the score.
- Credo AI, Holistic AI, ModelOp, Monitaur, ServiceNow AI Control Tower, IBM watsonx.governance, Fairly, Enzai, Trustible sit in the same category with different surface strengths; pick by organisational fit (CMDB alignment, regulated-industry crosswalk, existing stack).
- Six pieces of the control plane never leave the organisation regardless of platform pick: the agent-registry schema, the MCP registry, the policy-regression suite, the OTLP pipeline + receipts, the CAEP revocation playbooks, the containment DAG.
- Vendor-shipped regulatory crosswalks age fast; score the crosswalk's version date, not its existence.

Continue to [chapter 5](05-tool-registry-and-agent-gateway-landscape.md) for the tool-registry / agent-gateway landscape and the rubric against the mod-304 registry contract.
