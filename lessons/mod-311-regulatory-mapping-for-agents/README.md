# mod-311-regulatory-mapping-for-agents: Regulatory Mapping for Agents

> **Estimated effort:** 12 hours

## What this module teaches

Every preceding module in this track has produced an **engineering artefact** — the OAuth 2.1 agent-identity profile ([mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)), the policy bundle + decision log ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)), the MCP server registry + tool fence ([mod-304](../mod-304-tool-use-and-mcp-governance)), the intake / certification / decommission substrate ([mod-305](../mod-305-agent-lifecycle-governance)), the HITL and consent-receipt primitives ([mod-306](../mod-306-human-in-the-loop-and-delegation)), the tier classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)), the action-receipt + immutable audit plane ([mod-308](../mod-308-audit-attribution-and-action-receipts)), the incident response and Article 73 projection ([mod-309](../mod-309-agent-incident-response)), and the vendor-positioning record + attestation pack ([mod-310](../mod-310-vendor-landscape-and-build-vs-buy)). Those artefacts are the control plane this track builds.

This module answers a different question: **when a regulator, an auditor, a legal-counsel colleague, or a procurement reviewer asks "where do these artefacts satisfy *this specific obligation*?", can the organisation answer in one deterministic lookup?** The deliverable of this module is a signed **regulatory crosswalk** — a per-obligation row that names the article or sub-category of the instrument, the specific control-plane surface it binds to, and the chapters of this track where the artefact that satisfies it lives.

The module's test oracle is strict: an auditor given the crosswalk and the signed artefact set from the preceding nine modules should be able, without asking the engineering team further questions, to confirm or disprove coverage of any single cited obligation. Rows where the artefact set is silent are not hidden — they are flagged in the crosswalk with `coverage: gap` and a named remediation path. The crosswalk is engineering evidence packaged for non-engineering readers.

The regulatory floor is dense and evolving. This module writes the crosswalk against:

- [**EU AI Act (Regulation (EU) 2024/1689)**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — Articles 10, 14, 15, 50, 72, 73 — the high-risk-system obligations most directly load-bearing on agent governance.
- [**EU AI Office General-Purpose AI Code of Practice**](https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice) — the Article-56 instrument providers and deployers use to demonstrate GPAI-provision compliance.
- [**NIST AI Risk Management Framework 1.0**](https://www.nist.gov/itl/ai-risk-management-framework) and the [**AI RMF Generative AI Profile (NIST AI 600-1)**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — MEASURE and MANAGE sub-categories as the operational evidence anchor.
- [**GDPR Articles 22 and 25**](https://gdpr-info.eu/) — automated individual decision-making and data protection by design, translated into agent-specific product patterns.
- [**Colorado AI Act (Senate Bill 24-205)**](https://leg.colorado.gov/bills/sb24-205) — the first US state high-risk-AI statute, with the risk-management-program, algorithmic-discrimination-assessment, and consumer-notice obligations agent deployers inherit.
- [**Executive Order 14110**](https://www.federalregister.gov/documents/2023/11/01/2023-24283/safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence), [**OMB Memorandum M-24-10**](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf), and [**OMB Memorandum M-25-22**](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) — the US federal public-sector overlay, with the use-case inventory, rights-impacting / safety-impacting designation, agency waiver / halt processes, and vendor-attestation templates.

<!-- needs-research: confirm the 2026-12 reading of the regulatory stack. By late 2026 the EU AI Act's high-risk provisions are in application (Article 113 staggered dates), GPAI provisions have been in force since 2 August 2025, the Code of Practice has moved through its signatory process, Colorado SB 24-205 is operative (effective date 1 February 2026), EO 14110 was revoked and superseded by EO 14179 (January 2025), and OMB M-24-10 has been replaced by OMB M-25-21 (April 2025). The specific wording of each obligation and the status of each memorandum should be verified at the refresh date. -->

## Learning objectives

- Translate EU AI Act Articles 10 (data governance), 14 (human oversight), 15 (accuracy, robustness, cybersecurity), 50 (transparency), 72 (post-market monitoring), and 73 (serious-incident reporting) into agent-governance engineering deliverables — knowing which article routes to identity, policy, lifecycle, oversight, audit, or incident.
- Translate the EU AI Office General-Purpose AI Code of Practice obligations into agent-platform-deployment artefacts — model-safety assessment, serious-incident process, systemic-risk mitigation reporting.
- Translate NIST AI RMF 1.0 and the Generative AI Profile MEASURE / MANAGE sub-categories into agent-governance evidence artefacts — tying each to a telemetry stream, a policy check, or an attestation.
- Translate GDPR Articles 22 (automated individual decision-making) and 25 (data protection by design) into agent-specific product patterns — opt-out propagation, data-minimisation defaults, purpose-binding in authorisation.
- Translate Colorado AI Act (SB 24-205) high-risk AI obligations into agent-governance deliverables — risk-management programme, algorithmic-discrimination assessment, consumer-notice artefacts.
- Translate EO 14110 + OMB M-24-10 + OMB M-25-22 into US public-sector agent-governance obligations — AI use-case inventory submission, rights-impacting / safety-impacting designation, agency waiver / halt processes, vendor-attestation templates.
- Author a crosswalk table — obligation → control-plane surface → mod-coverage path — that an auditor or regulator can read against an actual deployment.
- Cite the boundary to legal counsel — this role packages regulatory obligations for counsel to interpret; it does not issue legal opinion.

## Chapter index

1. [Scope, the crosswalk shape, and the legal-counsel boundary](01-scope-and-the-legal-counsel-boundary.md) — why this module exists, the signed crosswalk record every subsequent chapter contributes to, the three artefact types (crosswalk row, evidence pointer, gap-remediation ticket), the boundary to legal counsel and the DPO.
2. [EU AI Act Articles 10, 14, 15 — data governance, human oversight, accuracy / robustness / cybersecurity](02-eu-ai-act-articles-10-14-15.md) — the three high-risk-provider obligations most heavily load-bearing on identity, oversight, and runtime integrity; the per-article routing to track modules.
3. [EU AI Act Articles 50, 72, 73 — transparency, post-market monitoring, serious-incident reporting](03-eu-ai-act-articles-50-72-73.md) — the three deployer / provider obligations that attach to user-facing receipts, operational telemetry, and the Article 73 projection authored in [mod-309](../mod-309-agent-incident-response).
4. [EU AI Office General-Purpose AI Code of Practice — mapping to agent-platform artefacts](04-eu-ai-office-gpai-code-of-practice.md) — the three CoP workstreams (transparency, copyright, safety & security), the systemic-risk-provider surface, and how the agent deployer's artefacts compose with GPAI-provider artefacts.
5. [NIST AI RMF 1.0 and the Generative AI Profile — MEASURE / MANAGE crosswalk](05-nist-ai-rmf-and-genai-profile.md) — tying MEASURE and MANAGE sub-categories to telemetry streams, policy checks, and attestations already emitted elsewhere in the track.
6. [GDPR Articles 22 and 25 — automated individual decision-making and data protection by design](06-gdpr-articles-22-and-25.md) — opt-out propagation, data-minimisation defaults, purpose-binding in authorisation, agent-specific DPIA additions.
7. [Colorado AI Act (SB 24-205) and the US state crosswalk](07-colorado-ai-act-and-us-state-crosswalk.md) — the Colorado risk-management-programme, algorithmic-discrimination assessment, consumer notice and the shape of the broader US-state landscape the crosswalk must be extensible to.
8. [EO 14110, OMB M-24-10, and OMB M-25-22 — public-sector overlay](08-eo-14110-and-omb-memos-for-public-sector.md) — use-case inventory submission, rights-impacting / safety-impacting designation, waiver / halt processes, vendor-attestation templates for federal procurement; the evolving EO / OMB posture through 2024–2026.
9. [Authoring the crosswalk — composition, review, and refresh](09-authoring-the-crosswalk-table.md) — the signed crosswalk record schema, the per-row filling discipline, the gap-remediation flow, the review cadence, and the handoff to the legal, programme, and audit functions.

## Structure

- `01-…md` … `09-…md`: lecture chapters.
- `exercises/`: one per objective — each produces a signed crosswalk slice, an evidence-pack, or a counsel-handoff memo.
- `labs/`: scaffolded; long-form hands-on labs (not populated in this content pass).
- `quizzes/`: scaffolded; knowledge checks (not populated in this content pass).
- `resources.md`: curated primary-source references.

## How to study this module

Read the chapters in order. [Chapter 1](01-scope-and-the-legal-counsel-boundary.md) names the crosswalk record every later chapter writes rows into — nothing after it stands alone; every per-instrument chapter fills a slice of the same artefact. [Chapters 2 and 3](02-eu-ai-act-articles-10-14-15.md) walk the EU AI Act article by article because the Act is the densest instrument in the stack. [Chapter 4](04-eu-ai-office-gpai-code-of-practice.md) layers the GPAI Code of Practice on top for organisations whose agents compose with in-house or vendor-supplied GPAI models. [Chapter 5](05-nist-ai-rmf-and-genai-profile.md) switches register from statute to framework; NIST AI RMF is non-regulatory but is referenced by most of the instruments and most of the vendor attestations the organisation will consume. [Chapter 6](06-gdpr-articles-22-and-25.md) covers the GDPR articles most load-bearing on agent product design. [Chapter 7](07-colorado-ai-act-and-us-state-crosswalk.md) covers the Colorado AI Act and the US state crosswalk pattern. [Chapter 8](08-eo-14110-and-omb-memos-for-public-sector.md) covers the US federal public-sector overlay. [Chapter 9](09-authoring-the-crosswalk-table.md) composes the per-instrument slices into one auditor-readable artefact.

Each chapter has a matched exercise:

- [exercise-01 — EU AI Act Articles 10, 14, 15 to deliverable map](exercises/exercise-01-eu-ai-act-articles-10-14-15-to-deliverable-map.md) — the identity / oversight / runtime-integrity obligations.
- [exercise-02 — EU AI Act Articles 50, 72, 73 and GPAI CoP map](exercises/exercise-02-eu-ai-act-articles-50-72-73-and-gpai-cop-map.md) — transparency, monitoring, serious-incident, and GPAI composition.
- [exercise-03 — NIST AI RMF and GenAI Profile MEASURE / MANAGE crosswalk](exercises/exercise-03-nist-ai-rmf-and-genai-profile-measure-manage-crosswalk.md).
- [exercise-04 — GDPR Articles 22 and 25 to agent pattern](exercises/exercise-04-gdpr-articles-22-and-25-to-agent-pattern.md).
- [exercise-05 — Colorado AI Act and US state crosswalk](exercises/exercise-05-colorado-ai-act-and-us-state-crosswalk.md).
- [exercise-06 — EO 14110 and OMB memos for public-sector agents](exercises/exercise-06-eo-14110-and-omb-memos-for-public-sector-agents.md).

The six exercises compose into the regulatory-mapping slice of [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) — the end-to-end agent-governance package for a regulated use case.

## Peer boundary — what belongs here, what belongs elsewhere

The division is strict because mixing it up is harmful in both directions. A governance engineer who issues a compliance opinion exposes the organisation to legal risk the engineer is not licensed to accept; a counsel colleague who edits the policy bundle or the telemetry pipeline changes a control the engineer is on-call for. The crosswalk record is the artefact that keeps both sides inside their lane: the engineer writes the obligation → surface → mod-coverage mapping and signs it as technical evidence; counsel reads it to form the compliance opinion.

- **This role writes:** the crosswalk record, the per-row artefact citations, the gap-remediation tickets, the evidence packs handed to counsel and to auditors. The role names *what artefact satisfies the obligation*; it does not name *whether that satisfaction is legally sufficient*.
- **Legal / privacy counsel:** issues the compliance opinion, the EU AI Act provider / deployer determination, the GDPR legal-basis determination, the automated-decision-making Article-22 exemption analysis, the Colorado-AI-Act high-risk determination. Consumes this role's crosswalk and evidence pack.
- **Data Protection Officer (DPO):** owns the DPIA sign-off, the Article-35 consultation, and the Article-36 prior consultation with supervisory authorities. Consumes this role's agent-specific DPIA additions (chapter 6).
- **Compliance / GRC:** owns the organisation's control-catalogue binding (ISO/IEC 27001, SOC 2, ISO/IEC 42001, sector catalogues). Consumes this role's crosswalk for the agent-control slice.
- **Government relations / regulatory affairs:** owns the direct relationship with the EU AI Office, NIST, national data-protection authorities, state attorneys general, OMB. Consumes this role's crosswalk when a filing or a response is required.
- **`agent-platform-engineer` (level 40):** owns the platform where the artefacts run. Consumes this role's crosswalk when asked to ensure a specific control surface emits a specific receipt.
- **`senior-ai-governance-architect` (level 50):** reviews the crosswalk's architecture-level coherence and the gap-remediation prioritisation.
- **`ai-risk-engineer` (level 25):** owns the model-side risk measurement the MEASURE sub-category maps attach to. Contributes evidence to chapter 5's crosswalk.

A failure mode this division prevents: an engineer freelancing on legal interpretation presents a crosswalk cell as "compliant" when the regulator's final interpretation is still open, and the organisation's posture inherits an unqualified opinion the engineer could not lawfully give. The crosswalk's `coverage: evidence-provided-pending-legal-review` state — introduced in [chapter 1](01-scope-and-the-scope-and-the-legal-counsel-boundary.md) — is the explicit bookkeeping of the handoff so this failure mode is not possible.

## Research hygiene

This module is a factual-claim-dense artefact. Every article citation, every effective date, every memorandum number is a claim that can age or change. The chapters use `<!-- needs-research: ... -->` tags for any claim that was not verifiable against the primary source at the time of writing, including:

- Specific implementing-act text under the EU AI Act (Commission acts are issued on a rolling basis).
- The 2026-12 status of the GPAI Code of Practice (initial text was published 2025; signatory process and revision cycle are ongoing).
- The 2026-12 status of US federal AI governance memoranda (EO 14179 replaced EO 14110 in January 2025; M-25-21 replaced M-24-10 in April 2025; the EO / OMB stack is actively changing).
- Specific state-level AI legislation effective dates and amendments (several states have followed or paralleled Colorado; the landscape moves quickly).

When a tag's claim is confirmed or disproven, replace the tag with the current fact + a dated citation; do not silently remove it. The tag blocks auto-merge until resolved.

All regulatory URLs in this module point to primary sources (EUR-Lex, NIST, the White House, state legislatures, the European Commission's digital-strategy site). When a URL breaks on refresh, walk from the primary source's root rather than guessing the new path.
