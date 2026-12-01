# Resources for mod-307-agent-risk-classification-and-deployment-tiering

Curated, primary-source references for the module. Standards and vendor primary documentation first; secondary materials after. Dates refer to the referenced publication revision.

## Frontier-lab safety frameworks (chapter 4)

The three frameworks whose *shape* this module adapts. The thresholds, evaluation suites, and mitigation packages remain with their authors and with the `agentic-safety-engineer` peer; this module borrows only the shape.

- [**Anthropic Responsible Scaling Policy (RSP)**](https://www.anthropic.com/news/anthropics-responsible-scaling-policy) — the AI Safety Levels (ASL) ladder, the per-level evaluation and mitigation commitments, and the pre-commitment discipline the enterprise lift adopts. <!-- needs-research: specific 2026 stable revision of the RSP, the current ASL thresholds, and any supplementary policy documents published since the baseline. -->
- [**OpenAI Preparedness Framework**](https://openai.com/safety/preparedness/) — the Low / Medium / High / Critical category scale, the enumerated capability categories (historically cybersecurity, CBRN, persuasion, model autonomy), and the Scorecard mechanism the enterprise multi-axis composition rhymes with. <!-- needs-research: current stable revision of the framework; the 2026 category set has evolved since the initial publication. -->
- [**Google DeepMind Frontier Safety Framework (FSF)**](https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/) — the Critical Capability Levels (CCLs) and the evaluation-cadence commitments the enterprise re-classification-cadence rule mirrors. <!-- needs-research: current stable revision; specific CCL enumerations and evaluation protocols. -->

## Threat and control catalogues (chapter 3)

- [**OWASP Agentic AI Security project**](https://owasp.org/www-project-agentic-ai-security/) — the primary threat corpus the four-axis scheme is defended against. <!-- needs-research: specific 2026 stable revision of the threat catalog; the numbered threat IDs and their current titles. The crosswalk in chapter 3 uses shapes rather than IDs to survive revisions. -->
- [**OWASP Top 10 for Large Language Model Applications**](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — specifically LLM06 Excessive Agency (direct capability-axis implication) and LLM02 Insecure Output Handling (constrained-output pillar from chapter 6).
- [**OWASP Non-Human Identity Top 10 (2025)**](https://owasp.org/www-project-non-human-identities-top-10/) — NHI1 Improper Offboarding and NHI7 Long-Lived Secrets interact with the capability-axis fence and the kill-switch field.
- [**MITRE ATLAS — Adversarial Threat Landscape for AI Systems**](https://atlas.mitre.org/) — attack-pattern reference for the re-classification-trigger design in chapter 2.
- [**CISA / NCSC Guidelines for Secure AI System Development**](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) — baseline-security reference informing the tier-change gate's incident-response linkage in chapter 7.

## Google SAIF (chapter 6)

- [**Google Secure AI Framework (SAIF)**](https://safety.google/cybersecurity-advancements/saif/) — the three agent-security pillars (constrained output, per-session capability caps, boundary enforcement) encoded as tier-specific defaults in chapter 6. <!-- needs-research: current stable 2026 revision; the full SAIF six core elements; the "Securing AI Agents" supplementary guidance if published. -->
- [**Google SAIF Risk Map**](https://safety.google/cybersecurity-advancements/saif/) — the threat-to-control mapping that complements the OWASP crosswalk; useful for the compliance-claim document in exercise-04. <!-- needs-research: specific URL and revision of the Risk Map resource. -->

## AI management systems and risk management (chapters 1, 5, 7)

- [**ISO/IEC 42001:2023 — AI management system (AIMS)**](https://www.iso.org/standard/42001) — the management-system standard this module's artefacts feed. Clause 6 (planning) and Clause 8 (operation) are the specific clauses tier-based control satisfies.
- [**ISO/IEC 42005:2025 — AI system impact assessment**](https://www.iso.org/standard/44545.html) — the intake shape referenced by the classification record; cross-cuts with [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md).
- [**ISO/IEC 23894:2023 — AI risk management**](https://www.iso.org/standard/77304.html) — the risk-management methodology the `ai-risk-engineer` peer composes with. The register row this module hands off to is scaffolded against this standard. <!-- needs-research: confirm current ISO 23894 revision as of 2026. -->
- [**NIST AI Risk Management Framework (AI RMF 1.0)**](https://www.nist.gov/itl/ai-risk-management-framework) and the [**Generative AI Profile (NIST AI 600-1)**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — MAP / MEASURE / MANAGE cells that reference the control-profile fields in chapter 5.
- [**NIST SP 800-37 Rev. 2 (Risk Management Framework for Information Systems)**](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — the authorisation-boundary and continuous-monitoring disciplines that inform the review-cadence and tier-change gate design.

## Identity, policy, retention substrates (chapters 5, 6)

The tier profile and the SAIF pillars reference these substrates; the primary treatments live in the companion modules.

- [**NIST SP 800-63-4 Digital Identity Guidelines**](https://pages.nist.gov/800-63-4/) — the AAL framework the identity-assurance field in chapter 5 aligns to. Primary treatment in [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents).
- [**RFC 8693 — OAuth 2.0 Token Exchange**](https://datatracker.ietf.org/doc/rfc8693/) — the `act` claim threading referenced by the delegation-chain requirement.
- [**RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)**](https://datatracker.ietf.org/doc/rfc9449/) — the sender-constrained-token substrate referenced in the identity-assurance field and in the SAIF boundary-enforcement pillar.
- [**Open Policy Agent (OPA)**](https://www.openpolicyagent.org/) and [**Rego language**](https://www.openpolicyagent.org/docs/latest/policy-language/) — the policy substrate used for all policy artefacts in the module's exercises. Primary treatment in [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md).
- [**AWS Cedar**](https://www.cedarpolicy.com/en) — alternative policy substrate; this module's rules translate cleanly to Cedar. [mod-303 chapter 4](../mod-303-authorization-and-policy-as-code-for-agents/04-cedar-and-managed-substrates.md).
- [**OpenID Shared Signals Framework (SSF)**](https://openid.net/wg/sse/) and [**Continuous Access Evaluation Profile (CAEP)**](https://openid.net/wg/sse/) — the substrate carrying the kill-switch revocation referenced in chapter 5. Primary treatment in [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md).

## Regulatory anchors (chapters 1, 7)

- [**EU AI Act — Regulation (EU) 2024/1689**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the risk-based regulatory shape the four-axis scheme is designed to render auditable against. Articles 9 (risk management), 10 (data governance), 12 (record-keeping), 14 (human oversight), 72 (post-market monitoring), 73 (serious-incident reporting) all interact with the classification record. Primary cross-walk in [mod-311](../mod-311-regulatory-mapping-for-agents).
- [**GDPR Article 9**](https://gdpr-info.eu/art-9-gdpr/) — special-category personal data, directly referenced by the data-sensitivity axis D1 band in chapter 2.
- [**GDPR Article 22**](https://gdpr-info.eu/art-22-gdpr/) — automated-decision-making obligations that constrain which agents can operate in which autonomy band. Primary treatment in [mod-306 chapter 2](../mod-306-human-in-the-loop-and-delegation/02-consent-capture-architecture.md).
- [**Colorado Privacy Act — Rules for Profiling**](https://coag.gov/office-sections/consumer-protection/consumer-privacy-act/) — a US-state analogue to GDPR Article 22 that similarly constrains autonomy-band choices. <!-- needs-research: current 2026 rule revisions. -->
- [**NIS2 Directive (EU) 2022/2555**](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) — incident-reporting obligations that bind the tier-change gate's tripwire design in chapter 7 for agents operating in essential or important services.

## Retention and audit (chapter 5, 7)

- [**ISO/IEC 27001:2022 — Information security management**](https://www.iso.org/standard/27001) — Annex A controls referenced in retention-window determination.
- [**ISO/IEC 27037:2012 — Guidelines for identification, collection, acquisition and preservation of digital evidence**](https://www.iso.org/standard/44381.html) — the evidence-handling discipline the replay-requirement field draws on.
- [**OpenTelemetry Semantic Conventions for Generative AI**](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — the receipt-emission schema that the module's events bind to. Primary treatment in [mod-308](../mod-308-audit-attribution-and-action-receipts).
- [**JSON Schema (draft 2020-12)**](https://json-schema.org/specification.html) — the schema format used for the classification record, the tier-change request, the tier-change event, and the handoff message.
- [**JOSE (JWS / JWE)**](https://datatracker.ietf.org/wg/jose/documents/) — the signing format assumed for signed records. Primary treatment in [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md).

## Vendor and community material

Treat these as secondary; prefer the primary specs above when they conflict.

- [**Center for AI Safety — AI Safety Classification papers**](https://www.safe.ai/) — academic treatments of agent-level risk classification; useful for the chapter-3 counterfactual argument. <!-- needs-research: specific 2025–2026 papers on agentic risk tiering. -->
- [**MIT AI Risk Repository**](https://airisk.mit.edu/) — a crowd-curated catalogue of AI risks that provides counterfactual coverage for the OWASP crosswalk; useful to stress-test an organisation's four-axis scheme against a broader threat corpus.
- [**Anthropic — Usage Policies**](https://www.anthropic.com/legal/usage-policy) — the deployment-time use-case restrictions that constrain the blast-radius axis for agents built on Anthropic's models. <!-- needs-research: current revision. -->
- [**OpenAI — Usage Policies**](https://openai.com/policies/usage-policies) — the equivalent deployment-time constraints for OpenAI-model-backed agents. <!-- needs-research: current revision. -->
- [**Google Cloud AI Principles and Responsibility documentation**](https://cloud.google.com/responsible-ai) — equivalent for Google-model-backed agents.

## Companion modules in this track

- [**mod-302 — Non-human identity and OAuth 2.1 for agents**](../mod-302-non-human-identity-and-oauth-21-for-agents) — the identity substrate the tier's identity-assurance field binds to.
- [**mod-303 — Authorization and policy-as-code**](../mod-303-authorization-and-policy-as-code-for-agents) — where the Rego rules for tier-based enforcement land.
- [**mod-304 — Tool use and MCP governance**](../mod-304-tool-use-and-mcp-governance) — the tool-fence substrate the capability axis is scored against.
- [**mod-305 — Agent lifecycle governance**](../mod-305-agent-lifecycle-governance) — the intake record this module's classification record references.
- [**mod-306 — Human-in-the-loop and delegation**](../mod-306-human-in-the-loop-and-delegation) — the HITL contract the tier profile's approval-gate field composes with.
- [**mod-308 — Audit, attribution, and action receipts**](../mod-308-audit-attribution-and-action-receipts) — the audit-stream substrate the tier-change gate emits into.
- [**mod-309 — Agent incident response**](../mod-309-agent-incident-response) — the incident-response lifecycle the tripwires open into.
- [**mod-310 — Vendor landscape and build-vs-buy**](../mod-310-vendor-landscape-and-build-vs-buy) — vendor selection using tier-based control as a differentiator.
- [**mod-311 — Regulatory mapping for agents**](../mod-311-regulatory-mapping-for-agents) — the regulatory crosswalk the classification feeds.

## Peer-role references

- [**`ai-risk-engineer` learning track (level 25)**](../../../ai-risk-engineer-learning) — the peer whose risk register row consumes this module's classification handoff. <!-- needs-research: confirm track path when the ai-risk-engineer track is published. -->
- [**`agentic-safety-engineer` learning track (level 40)**](../../../agentic-safety-engineer-learning) — the peer owning frontier-model dangerous-capability evaluation and the capability-floor policy this module reads. <!-- needs-research: confirm track path when the agentic-safety-engineer track is published. -->
- [**`ai-governance-analyst` learning track (level 15)**](../../../ai-governance-analyst-learning) — the role maintaining the inventory and the fleet-wide tier distribution dashboard. <!-- needs-research: confirm track path when the ai-governance-analyst track is published. -->
