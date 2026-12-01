# Resources for mod-301 — Role Scope and the Agent Governance Control-Plane Landscape

External references for this module. Every reference is a primary or official source; dates are included where version-pinning matters. Secondary and vendor materials are called out explicitly.

## Framework canon

- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> (January 2023).
- **NIST AI RMF Knowledge Base** (landing page for AI RMF resources, including the Playbook and the GenAI Profile) — <https://airc.nist.gov/AI_RMF_Knowledge_Base/>.
- **NIST AI RMF Generative AI Profile (AI 600-1)** — <https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile> (July 2024).
- **NIST AI 100-2 e2025 — Adversarial Machine Learning: A Taxonomy and Terminology** — <https://csrc.nist.gov/publications/detail/nistir/8269/draft>.
- **ISO/IEC 42001:2023 — AI management system (AIMS)** — <https://www.iso.org/standard/81230.html>.
- **ISO/IEC 42005:2025 — AI system impact assessment** — <https://www.iso.org/standard/44545.html>.
- **ISO/IEC 23894:2023 — AI risk management guidance** — <https://www.iso.org/standard/77304.html>.

## Security baselines

- **CISA + NCSC Guidelines for Secure AI System Development** — <https://www.cisa.gov/resources-tools/resources/guidelines-secure-ai-system-development>.
- **Google Secure AI Framework (SAIF)** — <https://safety.google/cybersecurity-advancements/saif/>.
- **Google — An Introduction to Google's Approach for Secure AI Agents** — <https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/>.

## Agent-specific threat taxonomies

- **OWASP Top 10 for LLM Applications (2025)** — <https://owasp.org/www-project-top-10-for-large-language-model-applications/>.
- **OWASP Agentic AI Threats and Mitigations** — <https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/>.
- **OWASP Multi-Agentic Systems Threat Modeling Guide** — <https://genai.owasp.org/resource/multi-agentic-system-threat-modeling-guide/>.
- **OWASP Non-Human Identities Top 10 (2025)** — <https://owasp.org/www-project-non-human-identities-top-10/>.
- **MITRE ATLAS** — <https://atlas.mitre.org/>.

## Regulatory primary texts

- **EU AI Act (Regulation (EU) 2024/1689)** — <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.
  - Article 12 (automatic logging) — <https://artificialintelligenceact.eu/article/12/>.
  - Article 14 (human oversight) — <https://artificialintelligenceact.eu/article/14/>.
  - Article 15 (accuracy, robustness, cybersecurity) — <https://artificialintelligenceact.eu/article/15/>.
  - Article 26 (deployer obligations) — <https://artificialintelligenceact.eu/article/26/>.
  - Article 50 (transparency) — <https://artificialintelligenceact.eu/article/50/>.
  - Article 72 (post-market monitoring) — <https://artificialintelligenceact.eu/article/72/>.
  - Article 73 (serious-incident reporting) — <https://artificialintelligenceact.eu/article/73/>.
- **EU AI Office — General-Purpose AI Code of Practice** — <https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice>. (Evolving document — pin version in force when citing.)
- **Colorado AI Act (SB 24-205)** — <https://leg.colorado.gov/bills/sb24-205>.
- **Executive Order 14110 on the Safe, Secure, and Trustworthy Development and Use of Artificial Intelligence** — <https://www.whitehouse.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/>. (EOs can be rescinded / superseded — verify current status.)
- **OMB M-24-10 — Advancing Governance, Innovation, and Risk Management for Agency Use of Artificial Intelligence** — <https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf>.
- **OMB M-25-22 — Driving Efficient Acquisition of Artificial Intelligence in Government** — <https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisition-of-Artificial-Intelligence-in-Government.pdf>.
- **GDPR Article 22 (automated individual decision-making)** — <https://gdpr-info.eu/art-22-gdpr/>.
- **GDPR Article 25 (data protection by design and by default)** — <https://gdpr-info.eu/art-25-gdpr/>.

## Identity / authorization substrate (overview — depth lives in mod-302 and mod-303)

- **NIST SP 800-63-4 — Digital Identity Guidelines** — <https://pages.nist.gov/800-63-4/>.
- **NIST SP 800-207 — Zero Trust Architecture** — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf>.
- **NIST SP 800-204D — Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines** — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf>.

## Observability

- **OpenTelemetry Semantic Conventions for Generative AI** — <https://opentelemetry.io/docs/specs/semconv/gen-ai/>.
- **OpenTelemetry Semantic Conventions — GenAI events** — <https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-events/>.

## Frontier-lab deployment-tiering shape templates (shape reference only — mod-307 extends)

- **Anthropic Responsible Scaling Policy (RSP)** — <https://www.anthropic.com/rsp>.
- **OpenAI Preparedness Framework** — <https://openai.com/safety/preparedness/>.
- **Google DeepMind Frontier Safety Framework** — <https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/>.
- **UK AI Safety Institute** — <https://www.gov.uk/government/organisations/ai-safety-institute>.
- **US AI Safety Institute (NIST)** — <https://www.nist.gov/aisi>.

## Within-track links

- Role framing documents: [`../../../CURRICULUM.md`](../../../CURRICULUM.md), [`../../../PREREQUISITES.md`](../../../PREREQUISITES.md), [`../../../JOB_REQUIREMENTS.md`](../../../JOB_REQUIREMENTS.md).
- Downstream modules the six surfaces cash into: mod-302 (identity), mod-303 (authorization), mod-304 (tool-use), mod-305 (lifecycle), mod-306 (oversight / HITL), mod-307 (risk classification), mod-308 (audit), mod-309 (incident), mod-310 (vendor), mod-311 (regulatory), mod-312 (program).
