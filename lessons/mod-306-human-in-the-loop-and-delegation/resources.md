# Resources for mod-306-human-in-the-loop-and-delegation

Curated, primary-source references for the module. Standards and specifications first; vendor and community materials after. Dates refer to the referenced publication revision.

## Standards and specifications

### AI regulation and human oversight

- [**EU AI Act — Regulation (EU) 2024/1689**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the source regulation. Read Articles 14, 22(1)(d), 27, 72, and 73 directly, not summaries.
- [**EU AI Act Article 14 — Human oversight**](https://artificialintelligenceact.eu/article/14/) — the obligation the module's primitives are derived from.
- [**EU AI Act Article 72 — Post-market monitoring**](https://artificialintelligenceact.eu/article/72/) — the log stream the module's receipts feed.
- [**EU AI Act Article 73 — Serious incident reporting**](https://artificialintelligenceact.eu/article/73/) — the 15-day timeline the deadman post-firing review decision references.
- [**EU AI Office**](https://digital-strategy.ec.europa.eu/en/policies/ai-office) — the enforcement authority publishing guidance that informs re-certification of HITL primitives. <!-- needs-research: specific 2026 AI Office guidance on Article 14 implementation at the provider level. -->

### Privacy and data protection

- [**GDPR Article 22 — Automated individual decision-making, including profiling**](https://gdpr-info.eu/art-22-gdpr/) — the right-to-human-intervention obligation driving the opt-out propagation design in [chapter 2](02-consent-capture-architecture.md).
- [**GDPR Article 25 — Data protection by design and by default**](https://gdpr-info.eu/art-25-gdpr/) — the privacy-by-design posture underlying consent minimisation. Covered fully in [mod-305 chapter 8](../mod-305-agent-lifecycle-governance/08-gdpr-article-25-privacy-by-design-defaults.md).
- [**GDPR Recital 71**](https://gdpr-info.eu/recitals/no-71/) — the measure concerning children, referenced in [chapter 2](02-consent-capture-architecture.md) on minors.
- *EDPB Guidelines on Article 22 (and the earlier Article 29 Working Party WP29 Guidelines)* — the operational interpretation of "legal or similarly significant effect." <!-- needs-research: current 2026 EDPB guideline revision on Article 22 and whether an agent-specific annex has been issued. -->

### Identity, authentication, and delegation

- [**RFC 6749 — The OAuth 2.0 Authorization Framework**](https://datatracker.ietf.org/doc/rfc6749/) — the baseline underlying all three HITL protocols. [OAuth 2.1 draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) in [mod-302 chapter 2](../mod-302-non-human-identity-and-oauth-21-for-agents/02-oauth-2-1-baseline-for-agent-clients.md).
- [**RFC 7009 — OAuth 2.0 Token Revocation**](https://datatracker.ietf.org/doc/html/rfc7009) — the revocation mechanism invoked by the consent-revocation and deadman-switch flows.
- [**RFC 8693 — OAuth 2.0 Token Exchange**](https://datatracker.ietf.org/doc/rfc8693/) — the on-behalf-of mechanism with the `act` claim threading the agent fingerprint through delegation chains. Primary treatment in [mod-302 chapter 3](../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md).
- [**RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol**](https://datatracker.ietf.org/doc/rfc9470/) — the challenge-response for raising assurance mid-session. Primary treatment in [mod-303 chapter 7](../mod-303-authorization-and-policy-as-code-for-agents/07-just-in-time-step-up-authentication.md).
- [**OpenID Client-Initiated Backchannel Authentication (CIBA) — Core 1.0**](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) — the out-of-band approval flow backing async consent in [chapter 3](03-token-exchange-plus-step-up-plus-ciba-flows.md).
- [**OpenID Shared Signals Framework (SSF)**](https://openid.net/wg/sse/) and [**OpenID Continuous Access Evaluation Profile (CAEP)**](https://openid.net/wg/sse/) — the revocation and suspension propagation substrate. Primary treatment in [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md).
- [**RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)**](https://datatracker.ietf.org/doc/rfc9449/) — sender-constrained-token mechanism required for tier-1 / tier-2 tokens that gate flows reference. Primary treatment in [mod-302 chapter 4](../mod-302-non-human-identity-and-oauth-21-for-agents/04-sender-constrained-tokens-dpop-and-mtls.md).
- [**NIST SP 800-63-4 (Digital Identity Guidelines, drafts and successor publications)**](https://pages.nist.gov/800-63-4/) — the AAL framework the `acr` catalogue in [chapter 3](03-token-exchange-plus-step-up-plus-ciba-flows.md) aligns to.

### Consent receipts

- [**Kantara Initiative Consent Receipt Specification v1.1**](https://kantarainitiative.org/download/consent-receipt-specification-v1-1/) — the receipt-vocabulary this module's consent receipt extends. <!-- needs-research: v2 or successor revisions targeting AI-specific consent, if any have been published by 2026. -->
- [**ISO/IEC 29184:2020 — Online privacy notices and consent**](https://www.iso.org/standard/70331.html) — the international standard for online consent notices; informs the surface requirements in [chapter 2](02-consent-capture-architecture.md).
- [**W3C Data Privacy Vocabulary (DPV)**](https://www.w3.org/community/dpvcg/) — machine-readable purpose / processing / data-category vocabulary that the scope-narration layer can bind against for crosswalk. <!-- needs-research: the current 2026 stable version of the W3C DPV and whether it has formal AI-processing categories. -->

### Governance frameworks and AI management systems

- [**ISO/IEC 42001:2023 — AI management system (AIMS)**](https://www.iso.org/standard/42001) — the management-system standard this module's artefacts feed. Covered in [mod-301 chapter 4](../mod-301-role-scope-and-agent-governance-landscape/04-iso-iec-42001-clause-structure-for-agents.md).
- [**ISO/IEC 42005:2025 — AI system impact assessment**](https://www.iso.org/standard/44545.html) — the intake shape the agent's HITL contract is bound to; primary treatment in [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md).
- [**NIST AI Risk Management Framework (AI RMF 1.0)**](https://www.nist.gov/itl/ai-risk-management-framework) and the [**Generative AI Profile (NIST AI 600-1)**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — MAP / MEASURE / MANAGE cells that reference the oversight controls in this module.

### Threat and control catalogues

- [**OWASP Top 10 for Large Language Model Applications**](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — LLM06 Excessive Agency is the model-level entry the approval gate and deadman switch defend against.
- [**OWASP Agentic AI threat catalog**](https://owasp.org/www-project-agentic-ai-security/) — the threat corpus the deadman trigger set is derived from. <!-- needs-research: the current 2026 stable version and the specific agent-oriented threats mapped to each trigger. -->
- [**OWASP Non-Human Identity Top 10 (2025)**](https://owasp.org/www-project-non-human-identities-top-10/) — NHI1 Improper Offboarding and NHI7 Long-Lived Secrets interact with the credential-revocation side-effects of the deadman switch.
- [**MITRE ATLAS — Adversarial Threat Landscape for AI Systems**](https://atlas.mitre.org/) — attack-pattern references that inform the scope-drift and unexpected-tool-usage triggers.
- [**CISA / NCSC Guidelines for Secure AI System Development**](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) — the baseline-security references informing the incident-response linkage of deadman firings.
- [**Google Secure AI Framework (SAIF)**](https://safety.google/cybersecurity-advancements/saif/) — adjacent baseline referenced for HITL defences against prompt injection.

## Policy-as-code substrates

- [**Open Policy Agent (OPA)**](https://www.openpolicyagent.org/) and [**Rego language**](https://www.openpolicyagent.org/docs/latest/policy-language/) — the policy language used for the consent, gate-trigger, protocol-selection, and deadman-trigger rules in exercises 1–5. Primary treatment in [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md).
- [**AWS Cedar**](https://www.cedarpolicy.com/en) — alternative policy substrate; the module's rules translate cleanly to Cedar. [mod-303 chapter 4](../mod-303-authorization-and-policy-as-code-for-agents/04-cedar-and-managed-substrates.md).

## Agent frameworks evaluated in chapter 6

- [**LangGraph (LangChain)**](https://langchain-ai.github.io/langgraph/) — graph-based orchestration with first-class HITL support. Specifically the [human-in-the-loop concept page](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/). <!-- needs-research: current 2026 stable release and whether the interrupt API has changed. -->
- [**OpenAI Agents SDK**](https://openai.github.io/openai-agents-python/) — guardrails + handoffs + session memory. <!-- needs-research: current state of native pause/resume primitives at the 2026 stable release. -->
- [**Anthropic Claude Agent SDK**](https://docs.anthropic.com/en/api/agent-sdk/overview) — `canUseTool`-centred permission callback model; first-class HITL hook. <!-- needs-research: current stable release and signature of canUseTool as of 2026. -->
- [**Google Agent Development Kit (ADK)**](https://google.github.io/adk-docs/) — before/after callback model, long-running tools pattern. <!-- needs-research: ADK stable release state in 2026; whether a dedicated interrupt primitive has been added. -->

## Receipt and audit substrate

- [**OpenTelemetry Semantic Conventions for Generative AI**](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — the receipt-emission schema that the module's receipts bind to. Primary treatment in [mod-308](../mod-308-audit-attribution-and-action-receipts) when that chapter lands.
- [**JOSE (JWS / JWE)**](https://datatracker.ietf.org/wg/jose/documents/) — the signing format assumed for all receipts. Primary treatment in [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md).
- [**JSON Schema (draft 2020-12)**](https://json-schema.org/specification.html) — the schema format used for consent, approval, suspension, and kill-switch receipts across the exercises.

## Approval-queue and workflow platforms

The approval surface and queue the gate routes to is a product surface. Build-vs-buy is covered in [mod-310](../mod-310-vendor-landscape-and-build-vs-buy); the following are commercially-available substrates. <!-- needs-research: current 2026 feature coverage and licensing for each. -->

- [**Opal**](https://opal.dev/) — access-request and approval workflow platform with programmable approvers.
- [**Entitle**](https://entitle.io/) — just-in-time access with multi-step approval.
- [**ConductorOne**](https://www.conductorone.com/) — identity governance with programmable approval workflows.
- [**AWS Step Functions**](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-human-approval.html) / [**Temporal.io**](https://temporal.io/) — generic workflow-orchestration substrates on which approval surfaces can be built when a dedicated platform is not warranted.
- [**Sliplane / incident.io / PagerDuty**](https://incident.io/) — out-of-band notification substrates that can carry approval routing when CIBA is not available at the AS layer. <!-- needs-research: specific current 2026 integrations for CIBA-equivalent approval routing. -->

## Authorisation servers that back the HITL flows

See [chapter 3](03-token-exchange-plus-step-up-plus-ciba-flows.md) for the specific support matrix. Primary references:

- [**Keycloak**](https://www.keycloak.org/) — open-source IAM with Token Exchange, Step-Up, and CIBA support.
- [**Ping Identity — PingFederate / PingOne**](https://www.pingidentity.com/) — commercial AS with full-stack HITL support. <!-- needs-research: current 2026 licensing for CIBA. -->
- [**Okta / Auth0**](https://auth0.com/) — commercial AS; Token Exchange supported, CIBA on specific tiers. <!-- needs-research: current 2026 plans with CIBA. -->
- [**ForgeRock / Ping Access Manager**](https://www.pingidentity.com/en/platform/capabilities/access-management.html) — enterprise AS with mature CIBA. <!-- needs-research: specific product-line names post-2024 Ping merger. -->
- [**Microsoft Entra ID**](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id) — Token Exchange via on-behalf-of (non-spec); Conditional Access for step-up; CIBA not spec-conformant. <!-- needs-research: current Entra position on CIBA in 2026. -->

## Further reading

- *Non-Human Identity Security Alliance* community materials (if accessible) — cross-organisation NHI governance patterns composing with the deadman side-effects. <!-- needs-research: specific NHI-SA publications on agent HITL. -->
- *Shared Signals and Events Interoperability Profile* — the specific push-event formats referenced by the CAEP revocation flow in the chapter-2 revocation section. <!-- needs-research: current 2026 stable Interop profile versions. -->
- *EU AI Office General-Purpose AI Code of Practice* — vendor-side governance surface that informs the framework-review re-certification in exercise-06. <!-- needs-research: current revision and relevant section cross-references. -->
- *The IEEE Human-in-the-Loop AI standards working group (P7014 series)* — standards in flight at time of writing relevant to the framework rubric. <!-- needs-research: specific P7014 publications that have reached stable status by 2026. -->

## Companion modules in this track

- [**mod-302 — Non-human identity and OAuth 2.1 for agents**](../mod-302-non-human-identity-and-oauth-21-for-agents) — the identity substrate the HITL protocols operate against.
- [**mod-303 — Authorization and policy-as-code**](../mod-303-authorization-and-policy-as-code-for-agents) — where the Rego policies land; where CAEP and step-up enforcement live.
- [**mod-304 — Tool use and MCP governance**](../mod-304-tool-use-and-mcp-governance) — the tool registry and MCP flow that feeds the unexpected-tool-usage trigger.
- [**mod-305 — Agent lifecycle governance**](../mod-305-agent-lifecycle-governance) — the registration intake, certification gate, and decommission flow the HITL contract composes with.
- [**mod-308 — Audit, attribution, and action receipts**](../mod-308-audit-attribution-and-action-receipts) — the downstream audit stream the receipts in this module feed.
- [**mod-309 — Agent incident response**](../mod-309-agent-incident-response) — the incident lifecycle that opens on confirmed deadman firings and break-glass exercises.
- [**mod-311 — Regulatory mapping for agents**](../mod-311-regulatory-mapping-for-agents) — the full regulatory crosswalk this module's Article 14 / Article 22 / Article 72 anchors are part of.
