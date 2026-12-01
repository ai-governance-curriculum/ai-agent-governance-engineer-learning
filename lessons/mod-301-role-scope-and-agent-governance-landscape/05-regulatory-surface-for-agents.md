# The regulatory surface for agents

> **This chapter answers:** which pieces of regulation apply to agents, which articles land directly on the agent-governance engineer's desk, and which engineering deliverables translate those obligations into enforceable control-plane artifacts?

## Why this role has to read regulation (and where it stops)

A standing rule for this role: **the agent-governance engineer reads the regulation; counsel interprets it; the engineer ships the technical artifacts.** The role is not issuing legal opinions, and it is not substituting for the privacy / legal / compliance function. But it *is* responsible for packaging the regulatory obligations into engineering deliverables, because nobody else on the program has both the regulatory fluency and the engineering fluency to do so.

The four regulatory surfaces this chapter covers:

1. **EU AI Act** (Regulation (EU) 2024/1689) — primary binding regime in the EU, cross-border reach.
2. **Colorado AI Act (SB 24-205)** — US-state-level consumer-protection regime, template for other US states.
3. **EO 14110 + OMB M-24-10 and M-25-22** — US public-sector regime.
4. **EU AI Office GPAI Code of Practice** — voluntary code implementing EU AI Act obligations for providers of general-purpose AI.

The GDPR cross-cutting (Articles 22 and 25 in particular) is treated inline because it touches every one of the above. A deeper regulatory treatment lives in **mod-311 — Regulatory Mapping for Agents**; this chapter lands the overview.

## EU AI Act (Regulation (EU) 2024/1689) — the dominant surface

The [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) is the first comprehensive, binding, horizontal AI regulation. It entered into force in 2024 and phases in over 2024–2027. It uses a **risk-tiered** structure:

- **Unacceptable risk** — prohibited practices (social scoring, exploitation of vulnerabilities, certain biometric categorisation). Article 5.
- **High-risk** — systems in Annex III areas (employment, education, essential services, law enforcement, migration, administration of justice, democratic processes) or safety components of regulated products. Articles 6–49, plus Annex III.
- **Limited risk (transparency obligations)** — chatbots, synthetic media, emotion recognition, biometric categorisation. Article 50.
- **Minimal risk** — no specific obligations.
- **General-purpose AI (GPAI)** — a parallel cross-cutting regime for foundation-model providers. Articles 51–56 and Annex XI–XII.

An **agent** under the Act is typically an *AI system* (per Article 3) composed by a *deployer* — the Act uses "provider / deployer / distributor / importer" rather than "agent." The deployer is the organisation that puts the system into service under its own authority. For an enterprise agent-governance engineer, you are almost always on the deployer side (and sometimes on the provider side if your organisation publishes an agent-as-a-service product).

Below, the articles that most directly shape this role's deliverables.

### Article 14 — Human oversight (high-risk systems)

> *High-risk AI systems shall be designed and developed in such a way, including with appropriate human-machine interface tools, that they can be effectively overseen by natural persons during the period in which they are in use.*

Article 14 is the oversight surface's direct regulatory handle. It enumerates oversight *capabilities* the system must enable:

- Properly understand the capacities and limitations of the system.
- Remain aware of automation bias.
- Correctly interpret the system's output.
- Decide not to use, or disregard, reverse, or override the output.
- Intervene or interrupt the system through a "stop" button or similar.

**Engineering deliverables translated from Article 14:**

- Approval-gate primitives (Token Exchange + Step-Up + CIBA composition) — mod-306.
- Kill-switch + deadman designs, including propagation through the tool gateway — mod-306.
- Framework-interrupt review and pinned profiles — mod-306.
- Human-readable action receipt (lets the overseer *understand* what the agent did) — mod-308.
- Approval-gate telemetry (reviewer dwell time, override rate) — mod-306, mod-308.

### Article 15 — Accuracy, robustness, cybersecurity

> *High-risk AI systems shall be designed and developed in such a way that they achieve an appropriate level of accuracy, robustness and cybersecurity, and that they perform consistently in those respects throughout their lifecycle.*

Article 15 is where the identity / authorization / tool-use surfaces earn their regulatory keep.

**Engineering deliverables translated from Article 15:**

- OAuth 2.1 + sender-constraint + DCR + Token Exchange profile for non-human identity — mod-302.
- Policy-as-code bundles with regression suite — mod-303.
- MCP server supply-chain attestation per NIST SP 800-204D — mod-304.
- Resilience evaluations against prompt injection, jailbreaks, tool-call abuse (methodology inherited from the `ai-risk-engineer`, extended by this role to the agent control plane) — mod-307.

### Article 16 — Obligations of providers of high-risk AI systems

Article 16 lists obligations of *providers* (the organisation that places the system on the market under its own name). For agents, these are the obligations that drive the **technical documentation** (Annex IV), the **quality management system** (Article 17, which is where ISO/IEC 42001 lines up most clearly), the **automatic logging** (Article 12), and the **conformity assessment** (Article 43).

**Engineering deliverables:**

- Technical-documentation package (lives mostly at the evaluation-engineer altitude, with inputs from this role).
- Automatic logging per Article 12 — the OpenTelemetry-GenAI event schema with the agent-specific extensions, immutably stored, retained per Article 72 — mod-308.

### Article 26 — Obligations of deployers of high-risk AI systems

Article 26 is the deployer equivalent of Article 16. For an in-house agent that your organisation deploys on its own staff or customers, you are the deployer, and Article 26 obligations apply to you directly:

- Use the system in accordance with instructions.
- Ensure **human oversight** is assigned to persons with the necessary competence, training, and authority — maps to Article 14.
- Keep **logs** automatically generated by the system — maps to Article 12 and mod-308.
- Perform **fundamental rights impact assessment (FRIA)** where required — maps to the 42005-shape impact assessment with the technical sections from chapter 04.
- Monitor and inform the provider of **serious incidents** — maps to Article 73 and mod-309.

For an agent-governance engineer at a deployer, Article 26 is often the article you are most directly accountable to.

### Article 50 — Transparency obligations

Article 50 attaches transparency obligations to AI systems regardless of the Annex III classification:

- Systems interacting with natural persons must disclose the AI interaction (chatbot label).
- Generators of synthetic content must label it.
- Emotion-recognition and biometric-categorisation systems must disclose.
- Deepfake content must be labelled.

For agents, the obvious one is the AI-interaction disclosure. But the less obvious one is **delegated action disclosure**: when an agent acts on behalf of a human, the *receiving* party should be able to tell. That translates to action receipts that include the delegation chain (JWT `act` / `may_act`) — mod-308.

### Article 72 — Post-market monitoring

> *Providers shall establish and document a post-market monitoring system in a manner that is proportionate to the nature of the AI technologies and the risks of the high-risk AI system.*

Article 72 is the regulatory anchor for the audit surface's *continuous* side. The deliverable is the post-market monitoring plan — what is instrumented, at what cadence it is reviewed, how signals are fed into corrective action.

**Engineering deliverables:**

- The logging substrate (Article 12) is the raw material.
- The sampling and aggregation plan — co-owned with the `ai-evaluation-engineer`.
- The feedback loop into mod-309's incident response and mod-305's lifecycle gates.

### Article 73 — Serious-incident reporting

> *Providers of high-risk AI systems placed on the Union market shall report any serious incident to the market surveillance authorities of the Member States where that incident occurred.*

Article 73 is the regulatory anchor for the incident surface. A **serious incident** has a specific definition in the Act (death, serious harm to health, serious and irreversible disruption of critical infrastructure, serious infringement of EU fundamental rights, serious harm to property or environment). The reporting is time-bound: within 15 days of awareness for most serious incidents; shorter deadlines for the most severe categories.

**Engineering deliverables:**

- The Article 73-shape serious-incident packet — mod-309.
- The timeline-reconstruction artifact (from audit receipts and reproduction bundles) — mod-308 and mod-309.

### GPAI regime — Articles 51–56

Agents are usually not themselves GPAI models, but they *run on* GPAI models. The provider of the underlying GPAI model has obligations under 51–56; a sophisticated deployer tracks those obligations because they constrain what evidence the provider will share and what obligations the deployer inherits downstream.

The [EU AI Office General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice) is the voluntary instrument implementing these obligations in practice. Treat it as an evolving document — pin the version you are reviewing against, and re-check periodically.

## Colorado AI Act (SB 24-205)

[Colorado SB 24-205](https://leg.colorado.gov/bills/sb24-205) was signed in 2024 and (as of its enacted effective date) takes effect 2026-02-01. It is the first comprehensive state-level AI act in the US and is likely to template similar acts in other states.

The Colorado Act applies to:

- **Developers** (those who develop a high-risk AI system) and **deployers** (those who deploy one) of **high-risk AI systems** — systems that make a *consequential decision* (education, employment, financial / lending, essential services, healthcare, housing, insurance, legal services) or are a substantial factor therein.

Core obligations:

- **Reasonable care** to protect consumers from known or reasonably foreseeable risks of algorithmic discrimination.
- **Risk management program** for deployers.
- **Impact assessments** for deployers, at least annually.
- **Consumer rights** — notice when a high-risk system makes a consequential decision; correction; opportunity to appeal to a human; explanation of adverse decisions.
- **Reporting** of algorithmic-discrimination findings to the Colorado Attorney General.

**Engineering deliverables translated from Colorado:**

- Impact-assessment technical sections — same 42005-shape artifact as the EU work, now double-mapped.
- Consumer-rights infrastructure — when an agent makes a consequential decision, the audit trail has to support (a) the notice (which decision, what factors), (b) the appeal-to-human path (through the HITL surface), and (c) the explanation output.
- Algorithmic-discrimination monitoring — bias evaluation for the model is inherited from the `ai-risk-engineer`; the governance-engineering contribution is the policy / audit infrastructure that ensures the evaluation signal reaches the deployer and the consumer-rights path.

For an agent making a consequential decision (loan triage, resume screen, tenant screening), the Colorado overlay often adds the *consumer-rights* obligation to the EU AI Act's *human-oversight* obligation. The two overlap but are not identical; the control-plane artifacts that satisfy Article 14 may need extension to satisfy Colorado's notice + appeal path.

## EO 14110 + OMB M-24-10 + OMB M-25-22 — US public sector

[Executive Order 14110](https://www.whitehouse.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/) was issued 2023-10-30 and establishes a federal agency AI governance regime. The implementing OMB memos:

- **[OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf)** — "Advancing Governance, Innovation, and Risk Management for Agency Use of Artificial Intelligence." Defines **safety-impacting** and **rights-impacting** AI, requires AI impact assessments for those categories, creates the agency Chief AI Officer role, and establishes minimum risk-management practices.
- **[OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisition-of-Artificial-Intelligence-in-Government.pdf)** — "Driving Efficient Acquisition of AI in Government." Sets **vendor-attestation** and **acquisition-governance** requirements.

> *Note:* Executive Orders can be rescinded or superseded by subsequent administrations. Pin the version in force and verify current status when the regulatory crosswalk is next reviewed.

For an agent-governance engineer whose organisation sells agents to the US federal government, or whose organisation itself is a federal agency, M-24-10 and M-25-22 land as:

**Engineering deliverables translated from M-24-10:**

- AI impact assessments for safety-impacting and rights-impacting agents (technical sections same as the 42005 shape).
- Documented minimum risk-management practices — identity, policy, oversight, audit, incident.
- Pre-deployment testing evidence — co-owned with the `ai-risk-engineer` and `ai-evaluation-engineer`.

**Engineering deliverables translated from M-25-22:**

- Vendor-attestation packet — identity / policy / audit / incident evidence packaged for federal acquisition — mod-310.
- Supply-chain documentation — NIST SP 800-204D-shape for the agent and its tool components — mod-304, mod-310.

## EU AI Office GPAI Code of Practice

The [EU AI Office General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice) is a voluntary instrument that providers of GPAI models may sign up to in order to demonstrate compliance with the EU AI Act GPAI obligations. It evolves — iterative drafts have been published through 2025 and 2026, with the code expected to continue evolving as providers and regulators gain experience.

For a deployer-side agent-governance engineer, the Code is mostly consumed as a *constraint on the provider's evidence*: if the underlying model's provider has signed the Code, they will produce specific evidence artifacts that the deployer can rely on; if they have not, the deployer may need to compensate with their own evaluation and documentation.

For a provider-side agent-governance engineer (i.e., your organisation ships an agent-as-a-product built on a GPAI model you train or substantially fine-tune), the Code is more directly binding, and this role contributes the control-plane sections to the Code evidence package. Deep treatment lives in mod-311.

## GDPR Articles 22 and 25 — cross-cutting

[GDPR Article 22](https://gdpr-info.eu/art-22-gdpr/) grants a data subject the right **not to be subject to a decision based solely on automated processing**, including profiling, which produces legal or similarly significant effects. Exceptions exist (necessary for contract performance, authorised by law with safeguards, explicit consent), but when Article 22 is in scope, specific safeguards are required — including the right to obtain human intervention, express a point of view, and contest the decision.

For an agent that produces decisions with legal or similarly significant effect, Article 22 maps to:

- The HITL surface — "right to human intervention" is the approval-gate / appeal-to-human path.
- The explainability surface — "contest the decision" requires action-receipt + reproduction-bundle infrastructure.

[GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/) requires **data protection by design and by default**. For agents:

- The lifecycle surface — privacy-by-design defaults are the intake template's defaults for data access, retention, and logged-payload surface.
- The identity surface — scope narrowing (least privilege) is a direct Article 25 instantiation.

## A deliverable-mapping table

Collapsing the chapter into a single reference:

| Regulatory surface | Article / section | Direct engineering deliverable | Owning module |
|---|---|---|---|
| EU AI Act | Art. 12 (automatic logging) | OpenTelemetry-GenAI event emission with agent extensions | mod-308 |
| EU AI Act | Art. 14 (human oversight) | Approval-gate primitives, kill-switch, deadman | mod-306 |
| EU AI Act | Art. 15 (accuracy, robustness, cybersecurity) | OAuth 2.1 identity profile, policy-as-code, tool-chain attestation | mod-302, mod-303, mod-304 |
| EU AI Act | Art. 26 (deployer obligations) | FRIA technical sections, log retention, serious-incident path | mod-305, mod-308, mod-309 |
| EU AI Act | Art. 50 (transparency) | AI-interaction disclosure wiring, delegation chain in receipts | mod-308 |
| EU AI Act | Art. 72 (post-market monitoring) | Monitoring plan, sampling, aggregation | mod-308 (with mod-312) |
| EU AI Act | Art. 73 (serious-incident reporting) | Article 73 incident packet, timeline reconstruction | mod-309 |
| Colorado AI Act | Risk management program, impact assessments, consumer rights | Impact-assessment extensions, consumer notice / appeal infra | mod-305, mod-306, mod-311 |
| OMB M-24-10 | AI impact assessments, minimum risk-mgmt practices | 42005-shape assessment, control-plane evidence | mod-305, mod-311 |
| OMB M-25-22 | Vendor attestation, acquisition governance | Vendor-attestation packet, supply-chain documentation | mod-304, mod-310 |
| GPAI Code of Practice | Provider evidence shape | Control-plane sections of the Code package (provider-side) | mod-311 |
| GDPR Art. 22 | Right against solely automated decisions | Human-intervention path, explainability infra | mod-306, mod-308 |
| GDPR Art. 25 | Data protection by design and by default | Intake defaults, least-privilege identity profile | mod-302, mod-305 |

## Summary

- **EU AI Act Articles 12, 14, 15, 26, 50, 72, 73** are the articles most directly translated by this role into engineering deliverables.
- **Colorado AI Act** adds consumer-rights infrastructure obligations (notice / explanation / appeal) on top of the EU human-oversight obligations for consequential decisions.
- **EO 14110 + OMB M-24-10 + M-25-22** add impact-assessment, risk-management-practice, and vendor-attestation obligations for US federal deployment and acquisition.
- **EU AI Office GPAI Code of Practice** is the evolving voluntary instrument implementing EU AI Act GPAI obligations; track the version in force.
- **GDPR Articles 22 and 25** are cross-cutting — Article 22 maps to the HITL and explainability surfaces, Article 25 maps to lifecycle defaults and identity least-privilege.
- The role's job is **packaging regulatory obligations into engineering artifacts, not interpreting the regulation.** Interpretation belongs to counsel.

Chapter 06 lands the security-baseline overlay — CISA + NCSC Guidelines for Secure AI System Development and Google SAIF with its agent-security addendum.
