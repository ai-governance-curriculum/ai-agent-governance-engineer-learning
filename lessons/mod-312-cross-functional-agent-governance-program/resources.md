# Resources for mod-312-cross-functional-agent-governance-program

Curated primary sources for the chapters and exercises in this module. Vendor-neutral where possible; where a vendor-specific source appears, the source is treated as a reference for the shape of the surface, not as an endorsement.

## Management-system and governance frameworks

- [**ISO/IEC 42001:2023 — Information technology — Artificial intelligence — Management system**](https://www.iso.org/standard/81230.html) — the AI management system standard. The clause structure is the load-bearing shared reference across every adjacent role per [chapter 8](08-shared-vocabulary-with-risk-engineer-and-wider-governance.md). Paywalled; most organisations hold a copy via their standards-subscription.
- [**ISO/IEC 42005 — AI system impact assessment**](https://www.iso.org/standard/44545.html) — composes with ISO/IEC 42001 and anchors the intake-form shape used in [mod-305](../mod-305-agent-lifecycle-governance).
- [**ISO/IEC 23894:2023 — AI — Guidance on risk management**](https://www.iso.org/standard/77304.html) — the AI risk-management companion to ISO 31000. Reading-level for most team members; practice-level for `ai-risk-engineer`.
- [**ISO/IEC 27001:2022 — Information security management systems**](https://www.iso.org/standard/27001) — the security-side sibling to ISO/IEC 42001. Shared-structure (Annex SL) makes the two standards compose.
- [**NIST AI Risk Management Framework 1.0**](https://www.nist.gov/itl/ai-risk-management-framework) and the [**Generative AI Profile (NIST AI 600-1)**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — GOVERN / MAP / MEASURE / MANAGE functions anchor the shared vocabulary this role uses with the risk engineer; the GenAI Profile covers agent-adjacent considerations.
- [**NIST SP 1270 — Towards a Standard for Identifying and Managing Bias in Artificial Intelligence**](https://www.nist.gov/publications/towards-standard-identifying-and-managing-bias-artificial-intelligence) — the bias-management anchor the `ai-risk-engineer`'s BABL-shape work composes against.
- [**OECD AI Principles**](https://oecd.ai/en/ai-principles) — the international consensus framing most AI-governance programmes reference.

## Regulatory anchors referenced in this module's chapters

- [**EU AI Act (Regulation (EU) 2024/1689)**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — Article 14 (human oversight), Article 72 (post-market monitoring), Article 73 (serious-incident reporting) are the specific articles the programme's cadences and artefacts compose against.
- [**EU AI Office General-Purpose AI Code of Practice**](https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice) — the Article-56 instrument relevant where the programme touches GPAI composition.
- [**GDPR (Regulation (EU) 2016/679)**](https://gdpr-info.eu/) — Article 22 (automated decision-making) and Article 25 (privacy by design) are the anchors every tier decision touches.
- [**Colorado AI Act (Senate Bill 24-205)**](https://leg.colorado.gov/bills/sb24-205) — consequential-decision classification; influences tier review for US-Colorado-serving fleets.
- [**OMB Memorandum M-25-21**](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf) and [**OMB Memorandum M-25-22**](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) — the US-federal public-sector overlay; anchors the vendor-attestation discipline the programme's vendor-renewal council items compose against.

<!-- needs-research: confirm the 2026-12 reading of the US federal memoranda stack. M-25-21 replaced M-24-10 in April 2025; the EO stack moved through 14110 → 14179 in January 2025; check for any further refresh. -->

## Model-card, system-card, and card-format references

- [**Mitchell et al. — *Model Cards for Model Reporting* (2019)**](https://arxiv.org/abs/1810.03677) — the paper that established the model-card framing.
- [**Hugging Face — Model Cards**](https://huggingface.co/docs/hub/en/model-cards) — the canonical open-ecosystem card format the governance slice in [chapter 4](04-agent-governance-slice-of-model-card.md) composes onto.
- [**Hugging Face — Dataset Cards**](https://huggingface.co/docs/hub/en/datasets-cards) — the dataset-card sibling of the model card.
- Published vendor system cards (reference-only): the Anthropic Claude system card family, the OpenAI GPT system card family, the Google DeepMind Gemini system card family — each has evolved since 2023 and is published alongside the respective vendor's major model releases. Use as references for how the system-card format carries agent-adjacent content; search the vendors' primary sites for the current versions.

## Certification bodies cited in [chapters 7 and 8](07-certifications-portfolio.md)

- [**IAPP — International Association of Privacy Professionals**](https://iapp.org/) — AIGP, CIPP/E, CIPP/US, CIPM, CIPT. Cost / effort / renewal details published on IAPP site.
- [**ForHumanity**](https://forhumanity.center/) — Independent AI Auditor programme; public-interest audit-methodology certification.
- [**PECB**](https://pecb.com/) — accredited training body for ISO/IEC 42001 Lead Implementer / Lead Auditor. One of several accredited options; see also Exemplar Global, APMG, and others.
- [**BABL AI**](https://babl.ai/) — Algorithm Bias Auditor programme; held primarily by `ai-risk-engineer` at the shared-vocabulary boundary.
- [**ISACA**](https://www.isaca.org/) — CISA, CRISC. Credentials held by GRC / internal audit at the wider-governance-function boundary.
- [**IIA — The Institute of Internal Auditors**](https://www.theiia.org/en/certifications/cia/) — Certified Internal Auditor; the global internal-audit credential.
- [**(ISC)²**](https://www.isc2.org/) — CISSP, CCSP, HCISPP. Credentials held by security and CISO function.
- [**SANS / GIAC**](https://www.giac.org/) — role-specific security credentials (GSEC, GCIH, GCFA); held by SecOps / DFIR.

## Technical anchors referenced across chapters

- [**RFC 9449 — DPoP**](https://datatracker.ietf.org/doc/html/rfc9449) — demonstrates proof-of-possession; appears in the agent card's identity-profile section per [chapter 4](04-agent-governance-slice-of-model-card.md).
- [**RFC 8693 — OAuth 2.0 Token Exchange**](https://datatracker.ietf.org/doc/html/rfc8693) — delegation chain encoding; `act` / `may_act` claims.
- [**RFC 9068 — JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens**](https://datatracker.ietf.org/doc/html/rfc9068).
- [**RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol**](https://datatracker.ietf.org/doc/html/rfc9470).
- [**NIST SP 800-63 — Digital Identity Guidelines**](https://pages.nist.gov/800-63-4/) — IAL / AAL / FAL classification; appears in the agent card.
- [**NIST SP 800-61 — Computer Security Incident Handling Guide**](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf) — the incident-response vocabulary the SecOps / DFIR team-mates share.
- [**NIST SP 800-207 — Zero Trust Architecture**](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) — the PDP / PEP model the policy surface composes against.
- [**OpenID CAEP — Continuous Access Evaluation Profile**](https://openid.net/specs/openid-caep-specification-1_0.html) and [**OpenID SSF — Shared Signals Framework**](https://openid.net/wg/sharedsignals/) — the revocation-propagation substrate referenced by the agent card and by the incident-handoff from [chapter 6](06-handoff-contracts-with-platform-and-higher-tracks.md).
- [**OpenTelemetry Semantic Conventions for Generative AI**](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — the audit-retention schema anchor from [mod-308](../mod-308-audit-attribution-and-action-receipts) that appears in the agent card's audit section.
- [**SPIFFE / SPIRE**](https://spiffe.io/) — workload-attested identity; appears in agent card identity profile.

## Threat-model references

- [**OWASP Top 10 for LLM Applications**](https://genai.owasp.org/llm-top-10/) — the LLM-app threat taxonomy; shared with SecOps.
- [**OWASP Agentic AI threats**](https://genai.owasp.org/) — the agent-specific threat taxonomy; anchors the incident-review cadence's classification.
- [**OWASP Non-Human Identities Top 10**](https://owasp.org/www-project-non-human-identities-top-10/) — the NHI-specific threat taxonomy; NHI1 (improper offboarding) is the failure mode the registry-maintenance cadence prevents.

## Governance-council and decision-log references

Primary literature on AI governance councils is still thin at the engineering-depth level; the closest-to-primary references are:

- [**UK AI Safety Institute — Governance resources**](https://www.aisi.gov.uk/) — public-sector perspective on AI-governance council analogues.
- [**Partnership on AI — Guidance on documentation**](https://partnershiponai.org/) — multi-stakeholder perspective on model / system / dataset cards.
- [**NIST AI RMF Playbook**](https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook) — operational implementation guidance; carries board / governance-council framing in the GOVERN function.
- Internal-audit professional literature (CISA / CIA) covers audit-committee governance generically; the AI-governance-council shape in this module is an application of that pattern to the AI-governance domain.

<!-- needs-research: as AI-governance-council practice formalises, the research record is likely to deepen. Refresh this section at the next quarterly review cycle. -->

## Handoff-contract and cross-functional-coordination references

The signed artefact contract shape in [chapters 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) and [6](06-handoff-contracts-with-platform-and-higher-tracks.md) does not have a single canonical primary source. The closest references:

- [**ISO/IEC 27001 Annex A control structure**](https://www.iso.org/standard/27001) — the control-with-evidence pattern the contracts compose against.
- [**NIST SP 800-161 — Supply Chain Risk Management**](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-161r1.pdf) — vendor-attestation discipline that generalises to cross-role handoff discipline.
- [**ITIL — Service Design / Service Transition**](https://www.axelos.com/certifications/itil-service-management) — the service-lifecycle framing that cross-role handoffs borrow from. Not AI-specific; the shape is what matters.

## Composition with other modules in this track

- [**mod-301 — Role scope and the agent-governance landscape**](../mod-301-role-scope-and-agent-governance-landscape) — the role's altitude in the organisation; recommended reading before this module.
- [**mod-305 — Agent lifecycle governance**](../mod-305-agent-lifecycle-governance) — the intake / certification / decommission substrate the programme's cadences operate against.
- [**mod-307 — Agent risk classification and deployment tiering**](../mod-307-agent-risk-classification-and-deployment-tiering) — the tier record referenced by every agent card and every council one-pager.
- [**mod-309 — Agent-specific incident response**](../mod-309-agent-incident-response) — the incident taxonomy and Article 73 projection the programme's incident-review cadence composes against.
- [**mod-310 — Vendor landscape and build-vs-buy**](../mod-310-vendor-landscape-and-build-vs-buy) — the vendor-attestation discipline referenced in the vendor-renewal council items.
- [**mod-311 — Regulatory mapping for agents**](../mod-311-regulatory-mapping-for-agents) — the regulatory crosswalk that the gap-remediation-prioritisation council items compose against.

## Research hygiene

Every URL above has been cited against its primary-source domain. When a URL breaks on refresh, walk from the organisation's root site rather than guessing the new path. Factual claims that cannot be verified against the primary source at the refresh date carry a `<!-- needs-research: ... -->` tag in the chapters; resolve the tag with a dated citation rather than silently removing it. Certification-cost and effort estimates should be verified against the credentialing body's current published pricing at planning time; the chapters avoid specific dollar figures to prevent silent drift.
