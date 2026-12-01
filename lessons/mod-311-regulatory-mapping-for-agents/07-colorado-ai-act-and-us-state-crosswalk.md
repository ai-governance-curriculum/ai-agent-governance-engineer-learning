# Colorado AI Act (SB 24-205) and the US-state crosswalk

> **This chapter answers:** when an agent fleet touches Colorado residents in a "consequential decision" context, the [Colorado Artificial Intelligence Act (Senate Bill 24-205)](https://leg.colorado.gov/bills/sb24-205) becomes directly binding on both developers and deployers of high-risk AI systems. What does the Act actually require in engineering terms, which track artefacts carry the evidence, and how is the crosswalk shape designed so additional US-state statutes (New York, Illinois, Utah, California, Virginia, Texas — the landscape is moving quickly) plug in without re-architecting?

## Why Colorado matters (and why it shapes the US-state pattern)

Colorado SB 24-205, signed into law in May 2024 with an effective date of **1 February 2026**, is the first comprehensive US-state statute specifically regulating high-risk AI. The Act binds **developers** (entities that develop or substantially modify a high-risk AI system) and **deployers** (entities that deploy a high-risk AI system) and imposes obligations materially parallel to the EU AI Act's high-risk regime:

- Risk-management programme (developer and deployer).
- Impact / algorithmic-discrimination assessment.
- Consumer notice (disclosure of AI, the purpose, the nature of the decision).
- Right to information, correction, appeal.
- Statement of commitments on reasonable care to avoid algorithmic discrimination.
- Attorney-general reporting obligations.

<!-- needs-research: confirm the 2026-12 status of SB 24-205. The effective date was 1 February 2026 but the Act was amended during 2025 by the Colorado General Assembly's AI task force; confirm the 2026-12 operative text and any Colorado AG rulemakings in force. Multiple other US-state statutes (e.g., Utah AI Policy Act, Illinois HB 3773, California automated-decision-tools work at the CPPA, Texas Data Privacy and Security Act with AI amendments, New York Local Law 144 on automated employment decisions) are at various stages of effect and should be verified in the 2026-12 window. -->

For the agent-governance engineer, the Colorado Act is important beyond its own jurisdictional reach because:

- It is the pattern state legislatures are following. Rows written against Colorado's obligations translate with small changes into the next statute.
- It explicitly creates a safe harbour for deployers whose risk-management programme aligns with NIST AI RMF or a comparable framework — tying the state regime to the vocabulary from [chapter 5](05-nist-ai-rmf-and-genai-profile.md).
- It composes with [EU AI Act Article 14](02-eu-ai-act-articles-10-14-15.md#article-14--human-oversight) and [GDPR Article 22](06-gdpr-articles-22-and-25.md#article-22--automated-individual-decision-making) so one oversight substrate covers multiple regimes.

## The key definitions

The Act hinges on two terms the engineer must understand (while remembering that **the legal determination of whether each applies is counsel's**):

- **High-risk AI system** — an AI system that, when deployed, makes or is a substantial factor in making a **consequential decision**. Specific consumer-facing exemptions apply (e.g., calculators, databases, generic text generators).
- **Consequential decision** — a decision that has a material legal or similarly significant effect on the provision or denial to any consumer of, or the cost or terms of, education, employment, financial or lending service, essential government service, health-care service, housing, insurance, or legal service.

"Substantial factor" and "material effect" are legal interpretive terms; the engineer records the facts and routes to counsel for determination.

<!-- needs-research: confirm the 2026-12 reading of the definitions, including any Colorado AG rulemakings interpreting "substantial factor" or the consequential-decision scope. -->

## Core obligations and routing to control-plane surfaces

The Colorado Act's core obligations map onto the agent-fleet control plane as follows:

| Obligation | Subject | Primary surface | Track modules |
|---|---|---|---|
| Risk-management programme (NIST RMF-aligned acceptable) | Developer + deployer | Lifecycle | [mod-305](../mod-305-agent-lifecycle-governance), [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering), [mod-312](../mod-312-cross-functional-agent-governance-program), composed with [chapter 5](05-nist-ai-rmf-and-genai-profile.md) |
| Impact / algorithmic-discrimination assessment | Deployer | Lifecycle + audit | [mod-305](../mod-305-agent-lifecycle-governance), [mod-308](../mod-308-audit-attribution-and-action-receipts) |
| Consumer notice (pre-decision) | Deployer | Oversight | [mod-306](../mod-306-human-in-the-loop-and-delegation) |
| Right to information, correction, appeal | Deployer | Oversight + audit | [mod-306](../mod-306-human-in-the-loop-and-delegation), [mod-308](../mod-308-audit-attribution-and-action-receipts) |
| Developer-to-deployer documentation flow-down | Developer | Lifecycle + vendor attestation | [mod-305](../mod-305-agent-lifecycle-governance), [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) |
| Notice to Colorado AG on algorithmic discrimination | Deployer | Incident | [mod-309](../mod-309-agent-incident-response) |
| Public statement on reasonable care | Deployer | Lifecycle | [mod-305](../mod-305-agent-lifecycle-governance), [mod-312](../mod-312-cross-functional-agent-governance-program) |

Every row below produces one or more crosswalk entries. The engineer records artefact pointers and evidence streams; counsel determines whether the use case is high-risk under the Act and whether the deployer / developer status fits.

## Example crosswalk rows

```yaml
- row_id: co-ai-act-6-1-3-rmp
  instrument: co-ai-act
  instrument_citation: "Colorado SB 24-205, Section 6-1-1703 (deployer risk-management programme)"
  source_version_date: "2024-05-17"              # <!-- needs-research: confirm 2026-12 operative version -->
  obligation_summary: |
    A deployer of a high-risk AI system implements a risk-management
    programme reasonably designed to govern deployer use of the
    system; the programme may be based on NIST AI RMF, ISO/IEC 42001,
    or comparable framework.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-307:03-tier-classification
    - mod-311:05-nist-ai-rmf-and-genai-profile
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: document
      repo: governance
      ref: "programmes/risk-management-programme-v1.md"
    - type: cadence
      repo: governance-council
      ref: "cadences/quarterly-risk-review.md"
  evidence_streams:
    - stream: lifecycle-registry
      query: "entity_type == 'use_case' AND co_high_risk_classification IS NOT NULL"
    - stream: governance-council
      query: "agenda.item == 'quarterly-risk-review' AND status == 'completed'"
  coverage: covered
  coverage_rationale: |
    Deployer risk-management programme documented and aligned to NIST
    AI RMF (chapter 5 shared evidence); use cases classified under
    Colorado's high-risk scope at intake; governance-council cadence
    satisfies the periodic review requirement.
  shared_evidence_with:
    - nist-ai-rmf-manage-1-3
    - eu-ai-act-art-9-rms
  review_triggers:
    - "Colorado AG rulemaking on risk-management-programme content"
    - "NIST AI RMF revision"
    - "New use case registered as potentially high-risk under Colorado"
- row_id: co-ai-act-6-1-3-ada
  instrument: co-ai-act
  instrument_citation: "Colorado SB 24-205, Section 6-1-1703 (algorithmic-discrimination assessment)"
  source_version_date: "2024-05-17"
  obligation_summary: |
    A deployer completes an impact assessment for each high-risk AI
    system covering purpose, intended use, risks of algorithmic
    discrimination, data used, performance monitoring, oversight,
    and transparency measures. Assessment refreshed annually and on
    material change.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:05-technical-documentation-and-annex-iv
    - mod-305:08-recertification-cadence
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: template
      repo: governance
      ref: "templates/algorithmic-discrimination-assessment-v1.md"
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/ada_record"
  evidence_streams:
    - stream: lifecycle-registry
      query: |
        entity_type == 'use_case' AND
        ada_record.last_completed <= today - 365d
  coverage: covered
  coverage_rationale: |
    Every use case classified as high-risk under Colorado carries an
    ada_record with the last-completed date; the re-certification
    cadence enforces annual refresh; material-change triggers from
    the registry force out-of-cycle refresh.
  shared_evidence_with:
    - eu-ai-act-art-9-rms
    - eu-ai-act-art-10-2-c
  review_triggers:
    - "Colorado AG rulemaking on ADA content"
    - "Deployer-side material change event in the lifecycle registry"
- row_id: co-ai-act-6-1-3-consumer-notice
  instrument: co-ai-act
  instrument_citation: "Colorado SB 24-205, Section 6-1-1703 (consumer notice)"
  source_version_date: "2024-05-17"
  obligation_summary: |
    Deployer provides, before deployment of a high-risk AI system
    to make a consequential decision concerning a consumer, notice
    of: the fact of AI use, the purpose of the AI system, the nature
    of the consequential decision, contact information, and a plain-
    language description of the AI system.
  control_plane_surface: oversight
  track_module_refs:
    - mod-306:05-consent-receipt-emission
    - mod-306:07-contestation-and-human-intervention-path
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: ui-path
      repo: agent-ui
      ref: "src/components/ConsequentialDecisionNotice.tsx"
    - type: api-contract
      repo: agent-api
      ref: "openapi/response-envelope.yaml#/components/schemas/CoDisclosure"
  evidence_streams:
    - stream: audit-log
      query: |
        event_type == 'consumer-notice-shown' AND
        payload.jurisdiction == 'us-co' AND
        payload.notice_elements IS NOT NULL
  coverage: covered
  shared_evidence_with:
    - eu-ai-act-art-50-1
    - gdpr-art-13-information-to-data-subject
- row_id: co-ai-act-6-1-3-information-correction-appeal
  instrument: co-ai-act
  instrument_citation: "Colorado SB 24-205, Section 6-1-1703 (consumer rights)"
  source_version_date: "2024-05-17"
  obligation_summary: |
    If a consequential decision is adverse to the consumer, the
    deployer discloses principal reasons, the data categories used,
    the opportunity to correct inaccurate personal data, and the
    opportunity to appeal the decision (including human review).
  control_plane_surface: oversight
  track_module_refs:
    - mod-306:07-contestation-and-human-intervention-path
    - mod-306:04-override-and-reversal-receipts
    - mod-308:02-action-receipt-schema
    - mod-308:06-query-interfaces
  artefact_pointers:
    - type: ui-path
      repo: consumer-portal
      ref: "src/components/AdverseDecisionAppeal.tsx"
    - type: api-contract
      repo: consumer-portal
      ref: "openapi/adverse-decision-rights.yaml"
    - type: runbook
      repo: runbooks
      ref: "co-adverse-decision-runbook.md"
  evidence_streams:
    - stream: audit-log
      query: |
        event_type == 'appeal-request' AND payload.jurisdiction == 'us-co'
    - stream: audit-log
      query: |
        event_type == 'principal-reasons-disclosed' AND
        payload.jurisdiction == 'us-co' AND
        payload.decision_outcome == 'adverse'
  coverage: covered
  shared_evidence_with:
    - gdpr-art-22-3-suitable-measures
  review_triggers:
    - "Colorado AG rulemaking on appeal / correction path"
- row_id: co-ai-act-6-1-3-ag-notice
  instrument: co-ai-act
  instrument_citation: "Colorado SB 24-205, Section 6-1-1703 (notification to the Attorney General)"
  source_version_date: "2024-05-17"
  obligation_summary: |
    A deployer shall, without unreasonable delay and no later than 90
    days after the discovery that the high-risk AI system has caused
    algorithmic discrimination, disclose to the Colorado Attorney
    General the nature of the algorithmic discrimination; attestation
    content aligned to the statute.
  control_plane_surface: incident
  track_module_refs:
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:07-regulator-package-article-73-and-owasp-taxonomy
  artefact_pointers:
    - type: template
      repo: incident-response
      ref: "templates/co-ag-disclosure-v1.yaml"
    - type: runbook
      repo: runbooks
      ref: "co-ag-disclosure-runbook.md"
  evidence_streams:
    - stream: incident-log
      query: |
        event_type == 'co-ag-filing' AND
        time_to_filing_days <= 90
  coverage: covered
  coverage_rationale: |
    Incident taxonomy includes an 'algorithmic-discrimination' class
    with the Colorado AG filing step. The clock anchor is the discovery-
    timestamp on the incident record, parallel to the Article 73
    awareness timestamp.
  shared_evidence_with:
    - eu-ai-act-art-73-reporting-window-2d
    - gdpr-art-33-breach-notification
  review_triggers:
    - "Colorado AG rulemaking on filing content"
    - "Discovery of an algorithmic-discrimination event"
- row_id: co-ai-act-6-1-3-public-statement
  instrument: co-ai-act
  instrument_citation: "Colorado SB 24-205, Section 6-1-1703 (public statement on reasonable care)"
  source_version_date: "2024-05-17"
  obligation_summary: |
    Deployer makes a public statement, updated annually or on material
    change, summarising the deployer's high-risk AI systems, how the
    deployer manages the risks of algorithmic discrimination, and the
    nature, source, and extent of information collected and used.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-312:04-governance-council-cadence
    - mod-312:07-public-posting-of-governance-artefacts
  artefact_pointers:
    - type: document
      repo: public-governance
      ref: "statements/co-public-statement-v<n>.md"
  evidence_streams:
    - stream: public-governance
      query: "entity == 'co-public-statement' AND version_date >= today - 365d"
  coverage: covered
```

## The developer flow-down

Section 6-1-1702 (developers) obligates developers to supply deployers with the documentation deployers need to meet their obligations. For an organisation that *is* a developer under the Act (an agent-platform provider, a model-fine-tuner, an in-house developer of high-risk AI), the crosswalk includes corresponding rows on the developer side; those mirror the EU AI Act Article-13 provider-to-deployer documentation obligation.

The deployer's crosswalk includes a row evidencing that it has **received and applied** the developer's documentation:

```yaml
- row_id: co-ai-act-6-1-2-developer-doc-received
  instrument: co-ai-act
  instrument_citation: "Colorado SB 24-205, Section 6-1-1702 (developer documentation)"
  source_version_date: "2024-05-17"
  obligation_summary: |
    Developer supplies deployer with documentation of the system's
    purpose, intended uses and limitations, data used, performance
    evaluations, known risks of algorithmic discrimination, and
    mitigation measures. Deployer records receipt and application.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-310:07-vendor-attestation-templates-m-25-22
  artefact_pointers:
    - type: attestation
      repo: vendor-attestation
      ref: "records/<developer-name>-co-ai-act-doc.yaml"
  evidence_streams:
    - stream: vendor-attestation
      query: "section == 2 AND claim == 'co-ai-act-developer-documentation'"
  coverage: covered
  shared_evidence_with:
    - eu-ai-act-art-13-transparency-to-deployer
```

## Shared evidence across EU AI Act, GDPR, and Colorado

Because the three regimes share many substantive obligations, most Colorado rows have `shared_evidence_with` references:

- Consumer notice → EU AI Act Article 50(1) + GDPR Article 13 / 14.
- Information, correction, appeal → GDPR Article 22(3) suitable-measures + EU AI Act Article 14 override.
- Algorithmic-discrimination assessment → EU AI Act Article 9 (risk-management) + Article 10 (data governance) + NIST AI RMF MEASURE 2.
- Attorney-General filing → EU AI Act Article 73 + GDPR Article 33.
- Risk-management programme → EU AI Act Articles 9 and 17 + NIST AI RMF GOVERN / MANAGE.

The `shared_evidence_with` reference is how the crosswalk avoids running three parallel compliance programmes for substantively the same control. One evidence stream, three regulatory readers.

## Extending the pattern — other US-state statutes

The Colorado schema generalises. Each new US-state statute the organisation becomes subject to adds rows, not surfaces:

- **[Utah AI Policy Act (SB 149, 2024)](https://le.utah.gov/~2024/bills/static/SB0149.html)** — regulated-occupation disclosure, Division of Consumer Protection enforcement. Routes to oversight (disclosure UX) and lifecycle (regulated-occupation flag on use cases).
- **[Illinois HB 3773 (2024)](https://www.ilga.gov/legislation/BillStatus.asp?DocNum=3773&GAID=17&DocTypeID=HB&SessionID=112&GA=103)** — employment-decision AI disclosure amendments to the Illinois Human Rights Act. Routes to oversight (candidate disclosure) and audit (employment-decision receipts).
- **[New York Local Law 144 (2021)](https://rules.cityofnewyork.us/wp-content/uploads/2023/04/DCWP-NOA-for-Use-of-Automated-Employment-Decisionmaking-Tools-2.pdf)** — automated employment-decision-tool bias audit and candidate notice. Routes to lifecycle (bias-audit record), oversight (candidate notice).
- **[California CCPA / CPRA automated-decisionmaking regulations](https://cppa.ca.gov/)** — the California Privacy Protection Agency's ADMT rulemaking (final status depends on 2026 rulemaking cycle). Routes similarly to GDPR Article 22. <!-- needs-research: confirm the 2026-12 status of the CPPA's automated-decisionmaking regulations and any related state statutes. -->
- **[Texas Data Privacy and Security Act (HB 4)](https://capitol.texas.gov/BillLookup/History.aspx?LegSess=88R&Bill=HB4)** — automated-decision-making provisions. Routes to oversight and lifecycle.
- **[Virginia Consumer Data Protection Act](https://law.lis.virginia.gov/vacodefull/title59.1/chapter53/)** — automated-decision-making provisions. Routes to oversight and lifecycle.

<!-- needs-research: confirm the 2026-12 status of each of the above and any further state statutes that have come into effect — the US state-AI landscape evolved rapidly in 2024–2026. -->

The crosswalk schema's `instrument` field is the discriminator per statute; adding a state is a matter of adding rows with the appropriate `instrument` value. The surfaces and the artefact pointers rarely change because the state statutes reuse the same engineering substrate.

### Jurisdictional composition — one agent, many regimes

An agent serving customers across jurisdictions is subject to multiple regimes simultaneously. The crosswalk does *not* require per-jurisdiction duplication of artefacts; it requires per-jurisdiction rows. The policy bundle can carry jurisdiction-aware rules — e.g., `if subject.jurisdiction == 'us-co' and use_case.consequential_decision then require(co_consumer_notice)` — and the audit stream's `jurisdiction` tag lets the evidence be filtered by regime.

## Common gaps and remediation paths

- **"Colorado does not apply to us" with no counsel memo.** The engineer or product manager asserts the Act does not apply because the fleet is not targeted at Colorado residents. The determination belongs to counsel; the Act's jurisdictional reach is not obviously limited to "targeting." Remediation: route determinations to counsel; record a memo against the use case.
- **Consumer notice is provided but not recorded.** The UI shows the notice; the audit log does not capture the display per decision. Remediation: emit a receipt on each consequential-decision interaction with the notice elements present.
- **No principal-reasons disclosure for adverse decisions.** The adverse-decision path explains "sorry, no"; it does not explain why. Remediation: generate principal-reasons text from the policy-decision log; surface in the adverse-decision UI; emit a disclosure receipt.
- **90-day AG clock has no owner.** The organisation does not have a path to file with the Colorado AG within the window. Remediation: register the filing path in [mod-312](../mod-312-cross-functional-agent-governance-program); drill it; test contact information quarterly.
- **ADA record older than 12 months.** The Act requires annual refresh; the record has not been refreshed. Remediation: enforce via the lifecycle re-certification cadence; CI gate fails on stale ADA records.

## Anti-patterns

- **Per-jurisdiction compliance silos.** Three parallel programmes for EU AI Act, GDPR, Colorado — each maintaining the same evidence separately. Use `shared_evidence_with` and keep one source of truth.
- **Treating Colorado as EU AI Act lite.** The Act's definitions (consequential decision, substantial factor, consumer, essential service) differ from the EU AI Act's Annex III scope. Counsel maps per-use-case; the engineer does not assume equivalence.
- **Public statement that is a marketing document.** Section 6-1-1703's public-statement requirement is a compliance artefact, not a marketing page. The content follows the statute's enumeration (deployer's high-risk systems, risk-management approach, information collected and used).
- **"NIST AI RMF alignment" without evidence.** The Act's safe harbour requires a programme actually aligned to NIST RMF, not a claim that it is. Chapter 5's MEASURE / MANAGE rows carry the evidence.
- **One row per state covering all obligations.** Each obligation is a separate row because the engineering surface is different. Risk-management programme, ADA, consumer notice, appeal, AG filing, public statement — six rows per state at minimum.
- **"Our global oversight substrate covers Colorado too" without the jurisdiction tag.** The substrate may cover Colorado, but without the jurisdiction tag on the receipts, the auditor cannot filter the evidence. Emit the tag.

## What this chapter does NOT cover

- **The legal determination of high-risk-AI-system status under the Colorado Act** — counsel's.
- **The legal determination of "substantial factor" or "consequential decision"** — counsel's.
- **The negotiation of developer-to-deployer flow-down terms** — procurement and legal's.
- **The Colorado AG rulemaking status or specific AG opinions** — government relations / counsel's.
- **The US-federal public-sector overlay** — [chapter 8](08-eo-14110-and-omb-memos-for-public-sector.md).

## Summary

- The Colorado AI Act (SB 24-205) binds developers and deployers of high-risk AI; the deployer's obligations attach to lifecycle, oversight, audit, and incident surfaces.
- Key deployer obligations are the risk-management programme, the algorithmic-discrimination assessment, the consumer notice, the information / correction / appeal rights, the Attorney-General filing on discovered discrimination, and the public statement.
- The Act's NIST AI RMF safe harbour ties the state regime to the vocabulary from [chapter 5](05-nist-ai-rmf-and-genai-profile.md); evidence is shared via `shared_evidence_with` references.
- The Colorado row shape generalises to other US-state statutes (Utah, Illinois, New York, California, Texas, Virginia). Adding a state is adding rows, not re-architecting.
- Jurisdictional composition is handled at the policy bundle (jurisdiction-aware rules) and the receipt stream (jurisdiction tag); not by per-jurisdiction duplication of artefacts.
- Classification of specific use cases under the Act's definitions, and the AG filing itself, are counsel's; the engineer supplies the technical facts and the signed artefacts.

Continue to [chapter 8](08-eo-14110-and-omb-memos-for-public-sector.md) for the US-federal public-sector overlay — EO 14110 and the OMB memoranda.
