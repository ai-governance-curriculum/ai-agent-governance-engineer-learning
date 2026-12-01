# Resources for mod-305-agent-lifecycle-governance

Curated, primary-source references for the module. Standards and specifications first; vendor and community materials after. Dates refer to the referenced publication revision.

## Standards and specifications

### AI governance and impact assessment

- [**ISO/IEC 42005:2025 — AI system impact assessment**](https://www.iso.org/standard/44545.html) — the shape of the registration intake form in [chapter 2](02-agent-registration-intake-iso-42005-shape.md). The published standard is required reading for an organisation adopting the shape at scale.
- [**ISO/IEC 42001:2023 — AI management system (AIMS)**](https://www.iso.org/standard/42001) — the management-system standard this module's artefacts feed. Covered in [mod-301 chapter 4](../mod-301-role-scope-and-agent-governance-landscape/04-iso-iec-42001-clause-structure-for-agents.md).
- [**NIST AI Risk Management Framework (AI RMF 1.0)**](https://www.nist.gov/itl/ai-risk-management-framework) and the [**Generative AI Profile (NIST AI 600-1)**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — MAP / MEASURE / MANAGE cells this module cross-references.
- [**NIST SP 800-204D — Strategies for the integration of software supply chain security in DevSecOps CI/CD pipelines**](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf) — supply-chain discipline that composes with the MCP chapter and the decommission chapter's model-garden and signing invariants.

### Privacy and data protection

- [**GDPR Article 25 — Data protection by design and by default**](https://gdpr-info.eu/art-25-gdpr/) — the cross-cutting posture captured in [chapter 8](08-gdpr-article-25-privacy-by-design-defaults.md).
- [**GDPR Article 35 — Data Protection Impact Assessment**](https://gdpr-info.eu/art-35-gdpr/) — the DPIA obligation that the intake form's data-flow, retention, residency sections support.
- [**GDPR Article 9 — Processing of special categories of personal data**](https://gdpr-info.eu/art-9-gdpr/) — triggers DPIA derogations and tightens intake deny semantics when special-category data is involved.
- [**GDPR Article 22 — Automated individual decision-making**](https://gdpr-info.eu/art-22-gdpr/) — the clause the intake form's `decision_support_or_automation` field exists to classify against.

### AI regulation

- [**EU AI Act (Regulation (EU) 2024/1689)**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the regulation whose Article 27 (FRIA), Article 72 (post-market monitoring logs), and Article 73 (serious incident reporting) this module's artefacts align to. See [mod-311](../mod-311-regulatory-mapping-for-agents) for the detailed crosswalk.
- [**EU AI Office**](https://digital-strategy.ec.europa.eu/en/policies/ai-office) — the enforcement authority whose guidance (including the General-Purpose AI Code of Practice) feeds re-certification triggers. <!-- needs-research: specific 2026 guidance updates to align re-cert triggers against. -->

### Identity and provisioning

- [**RFC 7643 — System for Cross-domain Identity Management: Core Schema (SCIM 2.0)**](https://datatracker.ietf.org/doc/html/rfc7643) — the schema this module's agent extension builds on, in [chapter 5](05-scim-2-0-provisioning-for-agent-identities.md).
- [**RFC 7644 — SCIM: Protocol**](https://datatracker.ietf.org/doc/html/rfc7644) — the REST + JSON protocol for the provisioning fan-out.
- [**RFC 7009 — OAuth 2.0 Token Revocation**](https://datatracker.ietf.org/doc/html/rfc7009) — the revocation mechanism invoked in [chapter 7's](07-decommission-and-revocation-runbook.md) OAuth client teardown.
- [**RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)**](https://datatracker.ietf.org/doc/rfc9449/) — the sender-constrained-token mechanism required for tier-1 / tier-2 agents in [chapter 6](06-credential-rotation-and-break-glass.md). Primary treatment in [mod-302 chapter 4](../mod-302-non-human-identity-and-oauth-21-for-agents/04-sender-constrained-tokens-dpop-and-mtls.md).
- [**RFC 8693 — OAuth 2.0 Token Exchange**](https://datatracker.ietf.org/doc/rfc8693/) — the on-behalf-of mechanism whose chain inherits the downstream audience's rotation discipline. Primary treatment in [mod-302 chapter 3](../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md).
- [**RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol**](https://datatracker.ietf.org/doc/rfc9470/) — the step-up mechanism high-tier scopes depend on. Primary treatment in [mod-303 chapter 7](../mod-303-authorization-and-policy-as-code-for-agents/07-just-in-time-step-up-authentication.md).
- [**SPIFFE Specification**](https://github.com/spiffe/spiffe/tree/main/standards) and the [**SPIFFE Concepts page**](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) — the SVID baseline anchoring [chapter 6](06-credential-rotation-and-break-glass.md). Primary treatment in [mod-302 chapter 7](../mod-302-non-human-identity-and-oauth-21-for-agents/07-spiffe-svids-as-workload-identity-substrate.md).
- [**NIST SP 800-63-4 (Digital Identity Guidelines, draft and successor publications)**](https://pages.nist.gov/800-63-4/) — the assurance framework for the NHI claim in the production-readiness checklist. Primary treatment in [mod-302 chapter 8](../mod-302-non-human-identity-and-oauth-21-for-agents/08-nist-sp-800-63-4-assurance-for-machine-identity.md).

### Threat and control catalogues

- [**OWASP Non-Human Identity Top 10 (2025)**](https://owasp.org/www-project-non-human-identities-top-10/) — the threat catalogue the credential-rotation + break-glass + decommission chapters defend against. NHI1 Improper Offboarding and NHI7 Long-Lived Secrets are directly addressed by this module.
- [**OWASP Top 10 for Large Language Model Applications (2025)**](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — LLM06 Excessive Agency and LLM02 Sensitive Information Disclosure are the model-level entries the certification evidence contract defends.
- [**OWASP Agentic AI threat catalog**](https://owasp.org/www-project-agentic-ai-security/) — covered as the certification evidence contract's input corpus, via `ai-risk-engineer`. Primary treatment in [mod-304 chapter 10](../mod-304-tool-use-and-mcp-governance).
- [**CISA / CSA Guidelines for Secure AI System Development**](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) and [**Google Secure AI Framework (SAIF)**](https://safety.google/cybersecurity-advancements/saif/) — baseline-security references for the incident-playbook authoring in [chapter 4](04-production-readiness-checklist.md) item 5.

## Protocol and tooling references

### Model Context Protocol

- [**modelcontextprotocol.io**](https://modelcontextprotocol.io/) — the protocol's home. The MCP server registry entry referenced in the readiness checklist is anchored to the MCP spec.
- [**MCP spec**](https://spec.modelcontextprotocol.io/) — 2025-03-26 and 2025-06-18 revisions include the Authorization profile and Protected Resource Metadata binding. Primary treatment in [mod-304 chapter 2](../mod-304-tool-use-and-mcp-governance/02-mcp-authorization-flow-trace.md).

### Policy-as-code

- [**Open Policy Agent (OPA)**](https://www.openpolicyagent.org/) and [**Rego language**](https://www.openpolicyagent.org/docs/latest/policy-language/) — the deny-rules in exercises 1 and 5 are written in Rego against OPA; primary treatment in [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md).
- [**AWS Cedar**](https://www.cedarpolicy.com/en) — alternative policy substrate; [mod-303 chapter 4](../mod-303-authorization-and-policy-as-code-for-agents/04-cedar-and-managed-substrates.md).

### Observability

- [**OpenTelemetry Semantic Conventions for Generative AI**](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — the receipt-emission schema that the readiness item 4 asserts. Primary treatment in [mod-308](../mod-308-audit-attribution-and-action-receipts) once that chapter lands.

## AI inventory platforms

The MCP registry and the agent inventory sit alongside — and often feed — a commercial AI inventory platform. The build-vs-buy matrix is covered in [mod-310](../mod-310-vendor-landscape-and-build-vs-buy).

- [**Credo AI**](https://www.credo.ai/) — AI use-case registry and policy catalog. <!-- needs-research: current use-case schema fields that map to the agent intake form. -->
- [**ServiceNow AI Control Tower**](https://www.servicenow.com/products/ai-control-tower.html) — AI inventory, lifecycle, risk oversight attached to CMDB. <!-- needs-research: current CMDB CI class mapping. -->
- [**IBM watsonx.governance**](https://www.ibm.com/products/watsonx-governance) — model-and-use-case inventory with policy and attestation attachments. <!-- needs-research: current object-model mapping. -->

## Standards tooling

- [**JSON Schema (draft 2020-12)**](https://json-schema.org/specification.html) — the format used by the intake, evidence, and receipt schemas across the exercises.
- [**JOSE (JWS / JWE)**](https://datatracker.ietf.org/wg/jose/documents/) — the signing format assumed for records in this module. Primary treatment in [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md).

## Further reading

- *Non-Human Identity Security Alliance* community materials (if accessible) for cross-organisation NHI governance patterns. <!-- needs-research: current NHI SA publications relevant to lifecycle offboarding. -->
- *Shared Signals Framework / CAEP* materials — the revocation-propagation substrate referenced by the OAuth-client teardown step and by [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md).
- EU AI Office *General-Purpose AI Code of Practice* — the vendor-side governance surface a certification evidence contract may need to consume. <!-- needs-research: current code-of-practice revision and relevant section cross-references. -->
