# Resources for mod-310-vendor-landscape-and-build-vs-buy

Curated, primary-source references for the module. Standards and primary documentation first; vendor canonical sites second (expect vendor URLs to drift; walk from the root site when specific paths break); secondary materials after. The module relies heavily on refresh discipline — vendor positions age quickly, so every `<!-- needs-research -->` tag flags a claim to verify against current docs at the refresh date.

## Federal AI-acquisition and software-supply-chain anchors (chapters 1, 7)

The regulatory floor on vendor acquisition, especially for federal and federally-adjacent customers.

- [**OMB M-25-22 — Driving Efficient Acquisitions of Artificial Intelligence in Government**](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) — the primary anchor for vendor-attestation templates in [chapter 7](07-vendor-attestation-templates-m-25-22.md). <!-- needs-research: confirm 2026-12 status, any Federal Acquisition Regulation (FAR) clauses promulgated under it, and any amending OMB memoranda. -->
- [**OMB M-25-21 — Accelerating Federal Use of AI through Innovation, Governance, and Public Trust**](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf) — companion memorandum; the governance baseline M-25-22 composes with. <!-- needs-research: confirm 2026-12 status. -->
- [**Executive Order 14179 — Removing Barriers to American Leadership in Artificial Intelligence**](https://www.whitehouse.gov/presidential-actions/2025/01/removing-barriers-to-american-leadership-in-artificial-intelligence/) — the January 2025 EO superseding EO 14110; shaped the M-25-22 posture. <!-- needs-research: confirm 2026-12 reading and any subsequent EOs or amendments. -->
- [**Executive Order 14028 — Improving the Nation's Cybersecurity**](https://www.whitehouse.gov/briefing-room/presidential-actions/2021/05/12/executive-order-on-improving-the-nations-cybersecurity/) — origin of the Secure Software Development Framework attestation requirement.
- [**CISA Secure Software Development Attestation Form**](https://www.cisa.gov/secure-software-attestation-form) — the vendor self-attestation form referenced in [chapter 7](07-vendor-attestation-templates-m-25-22.md) section 5. <!-- needs-research: confirm 2026-12 form status and FAR clause citation. -->
- [**NIST SP 800-218 — Secure Software Development Framework (SSDF)**](https://csrc.nist.gov/pubs/sp/800/218/final) — the practice framework the CISA attestation form attests to.
- [**NIST SP 800-204D — Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines**](https://csrc.nist.gov/pubs/sp/800/204/d/final) — supply-chain discipline referenced by section 5 of the attestation.
- [**CycloneDX**](https://cyclonedx.org/) and [**SPDX**](https://spdx.dev/) — SBOM formats for section 5.
- [**SLSA (Supply-chain Levels for Software Artifacts)**](https://slsa.dev/) — provenance framework for build-attestation evidence.
- [**in-toto**](https://in-toto.io/) — attestation framework for critical build steps.
- [**Sigstore**](https://www.sigstore.dev/) — artefact-signing infrastructure referenced for signed-container evidence.
- [**CISA Known Exploited Vulnerabilities (KEV) catalog**](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — vendor patch-cadence baseline for attestation section 3.
- [**NIST SP 800-161 Rev. 1 — Cybersecurity Supply Chain Risk Management Practices for Systems and Organisations**](https://csrc.nist.gov/pubs/sp/800/161/r1/final) — the broader C-SCRM framework; useful for vendor-risk integration.

## EU AI Act and other regulatory anchors (chapters 1, 7; threads to mod-311)

- [**Regulation (EU) 2024/1689 — EU AI Act**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — specifically Articles 25 (provider / deployer), 16 (obligations of providers), 72 (post-market monitoring), 73 (serious-incident reporting), 28 (definition of an importer), as they flow down to vendors in the agent-governance control plane. <!-- needs-research: confirm the 2026-12 consolidated text and any Commission implementing acts in force refining the provider / deployer flow-down. -->
- [**European Commission Delegated and Implementing Acts under the AI Act**](https://digital-strategy.ec.europa.eu/en/policies/ai-act) — the detailed implementing instruments attestation templates must map against. <!-- needs-research: confirm final published acts as of 2026-12. -->
- [**GDPR Article 28 — Processor**](https://gdpr-info.eu/art-28-gdpr/) — the data-processor relationship that attaches to any vendor processing personal data; the DPA is the operational instrument.
- [**GDPR Article 32 — Security of processing**](https://gdpr-info.eu/art-32-gdpr/) — the security baseline a processor must demonstrate.
- [**NIS2 Directive (EU) 2022/2555**](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) — incident-reporting obligations; relevant for vendor incident-notification SLAs.
- [**DORA — Regulation (EU) 2022/2554**](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) — ICT third-party risk management for EU financial customers; shapes vendor attestation for that sector.
- [**US SEC cybersecurity disclosure rules (Form 8-K Item 1.05)**](https://www.sec.gov/files/rules/final/2023/33-11216.pdf) — material-incident disclosure for publicly-listed vendors. <!-- needs-research: confirm 2026-12 status and any amendments. -->

## AI management, risk, and governance framework anchors (chapters 1, 4, 7)

- [**NIST AI Risk Management Framework 1.0**](https://www.nist.gov/itl/ai-risk-management-framework) — MANAGE / MEASURE functions referenced by AI-governance platforms' crosswalks.
- [**NIST AI 600-1 — AI RMF Generative AI Profile**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — the generative-AI specialisation, including agent-adjacent considerations.
- [**NIST AI 100-2 E2024 — Adversarial Machine Learning Taxonomy**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf) — vocabulary for evaluation evidence in attestation section 2. <!-- needs-research: confirm the 2026-12 revision in force. -->
- [**ISO/IEC 42001:2023 — AI management system**](https://www.iso.org/standard/42001) — AIMS clauses that AI-governance platforms certify against.
- [**ISO/IEC 42005:2025 — AI system impact assessment**](https://www.iso.org/standard/44545.html) — the intake shape referenced for use-case registry depth.
- [**ISO/IEC 27001:2022 — Information security management**](https://www.iso.org/standard/27001) — foundational certification referenced in section 2/3 attestation.
- [**AICPA SOC 2 Trust Services Criteria**](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services) — the most commonly cited vendor assurance report.
- [**FedRAMP Marketplace**](https://marketplace.fedramp.gov/) — federal authorisation baseline for cloud-service vendors.
- [**CSA STAR Registry**](https://cloudsecurityalliance.org/star/registry) — cloud-vendor security-posture self-assessment register.

## Identity substrates (chapter 2)

- [**OAuth 2.1 (draft)**](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) — the baseline specification mod-302 writes against. <!-- needs-research: confirm the 2026-12 draft / final status. -->
- [**RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens**](https://www.rfc-editor.org/rfc/rfc9068).
- [**RFC 8414 — OAuth 2.0 Authorization Server Metadata**](https://www.rfc-editor.org/rfc/rfc8414).
- [**RFC 9728 — OAuth 2.0 Protected Resource Metadata**](https://www.rfc-editor.org/rfc/rfc9728) — the PRM discovery mechanism MCP authorization composes with.
- [**RFC 7591 — OAuth 2.0 Dynamic Client Registration**](https://www.rfc-editor.org/rfc/rfc7591).
- [**RFC 8693 — OAuth 2.0 Token Exchange**](https://www.rfc-editor.org/rfc/rfc8693) — the `act` / `may_act` chain for delegation.
- [**RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)**](https://www.rfc-editor.org/rfc/rfc9449).
- [**RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication**](https://www.rfc-editor.org/rfc/rfc8705).
- [**RFC 9396 — OAuth 2.0 Rich Authorization Requests (RAR)**](https://www.rfc-editor.org/rfc/rfc9396).
- [**RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol**](https://www.rfc-editor.org/rfc/rfc9470).
- [**RFC 8707 — Resource Indicators for OAuth 2.0**](https://www.rfc-editor.org/rfc/rfc8707).
- [**OpenID Shared Signals Framework 1.0**](https://openid.net/specs/openid-sharedsignals-framework-1_0.html).
- [**OpenID CAEP 1.0**](https://openid.net/specs/openid-caep-1_0.html).
- [**NIST SP 800-63 — Digital Identity Guidelines**](https://pages.nist.gov/800-63-4/) — identity-assurance framework. <!-- needs-research: confirm the 2026-12 revision. -->
- [**SPIFFE / SPIRE**](https://spiffe.io/) — workload-identity substrate.
- [**OWASP Non-Human Identity Top 10**](https://owasp.org/www-project-non-human-identities-top-10/).

Identity vendors cited in [chapter 2](02-identity-side-vendor-landscape.md):

- [**Okta**](https://www.okta.com/) — Workforce Identity Cloud + Okta Identity Governance; the Agent IQ / agent-identity surface. <!-- needs-research: confirm the 2026-12 product name and GA status. -->
- [**Microsoft Entra**](https://www.microsoft.com/security/business/identity-access/microsoft-entra) and [Entra Agent ID documentation](https://learn.microsoft.com/entra/). <!-- needs-research: confirm the 2026-12 agent-entity product name and schema. -->
- [**SGNL**](https://sgnl.ai/) — continuous access evaluation.
- [**Veza**](https://veza.com/) — NHI governance, acquired by ServiceNow. <!-- needs-research: confirm 2026-12 integration status with ServiceNow. -->
- [**Astrix Security**](https://astrix.security/) — NHI security / third-party token.
- [**Oasis Security**](https://www.oasis.security/) — NHI management platform.
- [**ConductorOne**](https://www.conductorone.com/) — modern IGA.
- [**Lumos**](https://www.lumos.com/) — access governance.

## Policy substrates (chapter 3)

- [**Open Policy Agent (OPA)**](https://www.openpolicyagent.org/) — the Rego-based policy engine; foundation of the hand-rolled authorisation baseline.
- [**AWS Cedar**](https://www.cedarpolicy.com/en) — the Cedar policy language documentation.
- [**OpenFGA**](https://openfga.dev/) — Zanzibar-shape relationship-based authorisation.
- [**SpiceDB (Authzed)**](https://authzed.com/spicedb) — alternative Zanzibar-shape engine.
- [**NIST SP 800-207 — Zero Trust Architecture**](https://csrc.nist.gov/pubs/sp/800/207/final) — PDP / PEP split referenced by the sub-surface 2 scoring.

Policy vendors cited in [chapter 3](03-policy-plane-vendor-landscape.md):

- [**Permit.io**](https://permit.io/) and [docs](https://docs.permit.io/) — multi-back-end authorisation overlay.
- [**AWS Verified Permissions**](https://docs.aws.amazon.com/verifiedpermissions/) — managed Cedar.
- [**Styra**](https://www.styra.com/) — OPA commercial control plane (Styra DAS, Enterprise OPA).
- [**Authzed**](https://authzed.com/) — managed SpiceDB.

## AI-governance platforms (chapter 4)

- [**Credo AI**](https://www.credo.ai/) — Governance Suite, Use Case Registry.
- [**Holistic AI**](https://www.holisticai.com/) — AI governance, bias auditing, LLM risk assessment.
- [**ModelOp**](https://www.modelop.com/) — model lifecycle governance.
- [**Monitaur**](https://monitaur.ai/) — regulated-industry model governance.
- [**ServiceNow AI Control Tower**](https://www.servicenow.com/products/ai-control-tower.html) — AI inventory on the ServiceNow platform.
- [**IBM watsonx.governance**](https://www.ibm.com/products/watsonx-governance) — IBM model governance.
- [**Fairly**](https://fairly.ai/) — AI governance. <!-- needs-research: confirm the 2026-12 URL and positioning. -->
- [**Enzai**](https://www.enzai.ai/) — AI governance, EU-focused. <!-- needs-research: confirm 2026-12 URL. -->
- [**Trustible**](https://www.trustible.ai/) — AI governance. <!-- needs-research: confirm 2026-12 URL and positioning. -->

## Tool registries / agent gateways (chapter 5)

- [**Model Context Protocol**](https://modelcontextprotocol.io/) — the MCP specification referenced by the tool-use chapter.
- [**Arcade.dev**](https://arcade.dev/) and [docs](https://docs.arcade.dev/) — tool authorisation platform.
- [**Composio**](https://composio.dev/) — agent tool catalog.
- [**Toolhouse**](https://toolhouse.ai/) — agent tool infrastructure. <!-- needs-research: confirm 2026-12 URL. -->
- [**Cloudflare Workers + MCP**](https://developers.cloudflare.com/agents/model-context-protocol/) — hosted MCP + OAuth path.
- [**Auth0 FGA**](https://auth0.com/fine-grained-authorization) — managed-OpenFGA. <!-- needs-research: confirm 2026-12 branding (may be re-badged under Okta). -->
- [**Kantara Consent Receipt specification**](https://kantarainitiative.org/confluence/display/infosharing/Consent+Receipt+Specification) — the Kantara-shape consent receipt the chapter references.

## Agent-specific threat vocabularies (chapters 4, 7)

- [**OWASP Agentic AI Security project**](https://owasp.org/www-project-agentic-ai-security/).
- [**OWASP Top 10 for Large Language Model Applications**](https://owasp.org/www-project-top-10-for-large-language-model-applications/).
- [**MITRE ATLAS — Adversarial Threat Landscape for AI Systems**](https://atlas.mitre.org/).

## Observability and audit substrates (threads to mod-308)

- [**OpenTelemetry Semantic Conventions for Generative AI**](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — the audit-plane vocabulary vendor-produced logs should canonicalise to.
- [**OpenTelemetry Protocol (OTLP)**](https://opentelemetry.io/docs/specs/otlp/).
- [**RFC 8785 — JSON Canonicalization Scheme (JCS)**](https://www.rfc-editor.org/rfc/rfc8785) — the canonicalisation step before signing.

## Companion modules in this track

- [**mod-301 — Role, scope, and agent-governance landscape**](../mod-301-role-scope-and-agent-governance-landscape).
- [**mod-302 — Non-human identity and OAuth 2.1 for agents**](../mod-302-non-human-identity-and-oauth-21-for-agents) — the identity contract chapter 2 scores against.
- [**mod-303 — Authorization and policy as code**](../mod-303-authorization-and-policy-as-code-for-agents) — the authorisation contract chapter 3 scores against.
- [**mod-304 — Tool use and MCP governance**](../mod-304-tool-use-and-mcp-governance) — specifically [ch 9 (tool-registry vendor landscape and build-vs-buy)](../mod-304-tool-use-and-mcp-governance/09-tool-registry-vendor-landscape-and-build-vs-buy.md) which this module deepens at [chapter 5](05-tool-registry-and-agent-gateway-landscape.md).
- [**mod-305 — Agent lifecycle governance**](../mod-305-agent-lifecycle-governance) — lifecycle contract AI-gov platforms partially cover in [chapter 4](04-ai-governance-platform-honesty-check.md).
- [**mod-306 — Human-in-the-loop and delegation**](../mod-306-human-in-the-loop-and-delegation) — oversight surface.
- [**mod-307 — Agent risk classification and deployment tiering**](../mod-307-agent-risk-classification-and-deployment-tiering) — tiering layered on top of the per-surface matrix.
- [**mod-308 — Audit, attribution, and agent action receipts**](../mod-308-audit-attribution-and-action-receipts) — audit-plane contract.
- [**mod-309 — Agent incident response**](../mod-309-agent-incident-response) — incident surface and the SLA expectations for vendor section 3 / 4 attestation.
- [**mod-311 — Regulatory mapping for agents**](../mod-311-regulatory-mapping-for-agents) — the regulatory crosswalk that composes with the attestation.
- [**mod-312 — Cross-functional agent governance programme**](../mod-312-cross-functional-agent-governance-program) — the programme home for the refresh cadence.

## Peer-role references

- [**`agent-platform-engineer` learning track (level 40)**](../../../agent-platform-engineer-learning) — reviews build-side TCO estimates; owns the platform that would host hand-rolled baselines. <!-- needs-research: confirm track path when published. -->
- [**`ai-risk-engineer` learning track (level 25)**](../../../ai-risk-engineer-learning) — evaluates model-adjacent vendor claims (classifier, guardrail). <!-- needs-research: confirm track path when published. -->
- [**`senior-ai-governance-architect` learning track (level 50)**](../../../senior-ai-governance-architect-learning) — architecture-coherence review across the per-surface matrix. <!-- needs-research: confirm track path when published. -->

## Secondary materials

Practitioner writing useful for shape; prefer primary references above when they conflict.

- [**Gartner Magic Quadrant / Forrester Wave reports on AI governance platforms**](https://www.gartner.com/) — industry-analyst positioning. <!-- needs-research: cite specific 2026 editions; expect them to lag the vendor landscape. -->
- [**Cloud Security Alliance — AI Security & Trust guidance**](https://cloudsecurityalliance.org/research/topics/artificial-intelligence) — community practitioner material.
- [**ENISA AI threat landscape reports**](https://www.enisa.europa.eu/topics/iot-and-smart-infrastructures/artificial-intelligence).

## Templates and tooling

- [**OpenID SSF implementer guides**](https://openid.net/wg/sse/) — community implementer notes.
- [**OPA policy-testing documentation**](https://www.openpolicyagent.org/docs/latest/policy-testing/) — baseline for the hand-rolled authorisation.
- [**Cedar policy-testing documentation**](https://docs.cedarpolicy.com/).
- [**OpenFGA documentation**](https://openfga.dev/docs/) — including modelling and testing primitives.
- [**GitHub Actions / GitLab CI**](https://docs.github.com/en/actions) — CI substrates for the vendor-positioning-record CI gate.
