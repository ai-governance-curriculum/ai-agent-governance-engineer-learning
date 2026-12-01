# EU AI Act Articles 50, 72, 73 — transparency, post-market monitoring, serious-incident reporting

> **This chapter answers:** when the EU AI Act's three deployer-and-provider operational obligations — Article 50 (transparency for certain AI systems), Article 72 (post-market monitoring), and Article 73 (serious-incident reporting) — are read against an agent fleet, which artefacts emit the evidence a regulator would ask for, and how do those rows compose with the operational substrate from [mod-308](../mod-308-audit-attribution-and-action-receipts) and [mod-309](../mod-309-agent-incident-response)?

## The three articles together

[Articles 10, 14, 15](02-eu-ai-act-articles-10-14-15.md) from the previous chapter are *design-time* obligations — they attach to how the system is built. The three articles in this chapter are **operational** obligations — they attach to how the system is run after it is on the market:

- **Article 50 — Transparency obligations for providers and deployers of certain AI systems.** User-facing disclosures: AI-interaction notice, synthetic-content marking, emotion recognition and biometric categorisation notice, deep-fake disclosure. These are live-runtime obligations that attach to the UI / API surface of every end-user interaction.
- **Article 72 — Post-market monitoring by providers.** The provider establishes and documents a post-market monitoring system proportionate to the risks and the nature of the system; collects, documents, and analyses relevant data on the system's performance throughout its lifetime.
- **Article 73 — Reporting of serious incidents.** The provider reports serious incidents to the market surveillance authority of the Member State where the incident occurred, within the statutory windows (2 days / 10 days / 15 days depending on severity).

Articles 72 and 73 are a pair: the monitoring system of Article 72 is what detects incidents reportable under Article 73; the serious-incident process of Article 73 is what Article 72's monitoring is designed to catch. The engineering substrate for both lives in [mod-308](../mod-308-audit-attribution-and-action-receipts) (receipts and immutable log) and [mod-309](../mod-309-agent-incident-response) (triage, revocation, reporting projection).

<!-- needs-research: confirm the 2026-12 text of Articles 50, 72, 73 as consolidated in EUR-Lex. Article 73 has multiple reporting thresholds whose specific wording can be subtly different in the consolidated vs delegated-act text; the Commission is also expected to publish a harmonised Article-73 report template which, if issued by 2026-12, should be referenced here. -->

## Article 50 — Transparency obligations

### The obligation (summary)

Article 50 imposes transparency obligations on providers and deployers of specific categories of AI systems, independent of whether the system is classified as high-risk:

- **Article 50(1)** — Providers of AI systems that interact with natural persons must ensure that the natural persons concerned are informed they are interacting with an AI system, unless this is obvious from context.
- **Article 50(2)** — Providers of AI systems that generate synthetic audio, image, video, or text content must ensure the output is marked in a machine-readable format and detectable as artificially generated.
- **Article 50(3)** — Deployers of emotion-recognition or biometric-categorisation systems must inform the natural persons exposed to their operation.
- **Article 50(4)** — Deployers of AI systems that generate or manipulate image, audio, or video content constituting a deep fake must disclose that the content has been artificially generated or manipulated. For text content published to inform the public on matters of public interest, similar disclosure applies.

<!-- needs-research: confirm the 2026-12 sub-paragraphs of Article 50 and the Commission's Codes of Practice referenced by the Article for synthetic-content marking. The Article encourages Codes of Practice for detectable-marking schemes under Article 56. -->

### Routing to control-plane surfaces

Article 50 attaches primarily to **oversight (surface 5)** (via UX disclosure) and **audit (surface 6)** (via the record that the disclosure was made and the content marking is present):

- **Oversight (surface 5):** The UI / API-level AI-interaction disclosure, the emotion-recognition notice, the deep-fake disclosure. These are UX primitives registered in the lifecycle registry's `use_case` entity ([mod-305](../mod-305-agent-lifecycle-governance)) and inspected on release.
- **Audit (surface 6):** The receipt that each end-user session carried the disclosure; the receipt that each generated artefact carries the C2PA / machine-readable mark; the sampling cadence that confirms marking is present in production.
- **Tool use / MCP (surface 3):** If the agent's output includes content from a tool that itself is a generative service, the content-marking obligation flows through to the tool's output. The tool registry's schema is extended to carry a `generates_synthetic_content: bool` flag; outputs are marked accordingly.

### Example crosswalk rows

Article 50 produces one row per sub-paragraph applicable to the organisation:

```yaml
- row_id: eu-ai-act-art-50-1
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 50(1)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    Providers of AI systems that interact with natural persons shall
    ensure that those persons are informed of the AI interaction,
    unless this is obvious from the circumstances and context of use.
  control_plane_surface: oversight
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-306:05-consent-receipt-emission
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: ui-path
      repo: agent-ui
      ref: "src/components/AiInteractionBanner.tsx"
      commit: "<sha>"
    - type: api-contract
      repo: agent-api
      ref: "openapi/response-envelope.yaml#/components/schemas/AiDisclosure"
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/ai-interaction-disclosure.rego"
  evidence_streams:
    - stream: audit-log
      query: |
        event_type == session-open AND payload.disclosure.shown == true
    - stream: ui-telemetry
      query: "ai_interaction_banner_impression BY use_case_id"
  coverage: covered
  coverage_rationale: |
    Every public-facing agent response carries an AiDisclosure envelope
    (API) or a persistent banner (UI). The policy bundle rejects
    agent outputs whose envelope lacks the disclosure for use cases
    not listed in the 'obvious-from-context' allow-list.
  review_triggers:
    - "Commission Code of Practice on AI interaction disclosure"
    - "Harmonised standard on AI-system transparency"
- row_id: eu-ai-act-art-50-2
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 50(2)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    Providers of AI systems that generate synthetic audio, image,
    video, or text content shall ensure that the outputs are marked
    in a machine-readable format and detectable as artificially
    generated or manipulated.
  control_plane_surface: audit
  track_module_refs:
    - mod-304:03-enterprise-mcp-server-registry
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: schema
      repo: receipt-schemas
      ref: "schemas/action-receipt-v1.schema.json#/properties/generated_content"
    - type: library
      repo: agent-platform
      ref: "pkg/c2pa"
      commit: "<sha>"
  evidence_streams:
    - stream: audit-log
      query: |
        event_type == action-receipt AND
        payload.generated_content IS NOT NULL AND
        payload.generated_content.marking.standard == 'c2pa'
  coverage: partial
  coverage_rationale: |
    Image and video outputs are C2PA-signed. Text output marking is
    not yet implemented; the Commission is expected to publish a
    Code of Practice on text marking under Article 56.
  gaps:
    - "Text-output machine-readable marking (Commission CoP pending)"
  gap_remediation:
    - owner: role:agent-platform-engineer
      due: 2027-06-30
      artefact: "Text-output marking implementation aligned to Commission CoP"
  review_triggers:
    - "Commission Code of Practice on synthetic-content marking"
    - "C2PA specification revisions"
```

### Common gaps and remediation paths

- **Disclosure shown but not recorded.** The UI displays an AI-interaction banner; the audit log does not record that the banner was shown. Remediation: emit a session-open receipt capturing the disclosure state; sample against the UI telemetry for drift.
- **Text synthetic-content marking not implemented.** Image/video outputs are C2PA-signed; text outputs are not marked. Remediation: track the Commission's Code of Practice on text marking under [Article 56](https://eur-lex.europa.eu/eli/reg/2024/1689/oj); implement when the CoP stabilises; mark the row `partial` with a dated gap until then.
- **Tool-returned synthetic content not flagged.** The agent passes through a tool's generative output without the C2PA mark being preserved or added. Remediation: extend the tool registry with `generates_synthetic_content`; enforce at gateway that passed-through synthetic content carries the mark.
- **Deep-fake use with no disclosure path.** The deployer uses a generative image system but has no disclosure surface. Remediation: either register the use case with the disclosure UX, or restrict the use case; the Article-50(4) obligation is not optional.

## Article 72 — Post-market monitoring

### The obligation (summary)

Article 72 requires providers to establish and document a **post-market monitoring system** (PMMS) in a manner proportionate to the nature of the AI technology and the risks of the high-risk system. The PMMS actively and systematically collects, documents, and analyses relevant data on the performance of the high-risk AI system throughout its lifetime. The system:

- Allows the provider to evaluate continuous compliance with the Chapter III Section 2 requirements (Articles 8–15).
- Is based on a post-market monitoring plan (which is part of the technical documentation under Article 11 and Annex IV).
- Can use data provided by deployers or collected through other means (field data, incident reports, user feedback, performance telemetry).

<!-- needs-research: confirm the 2026-12 reading of Article 72, the Commission implementing act under Article 72(3) that specifies the detailed provisions for the post-market monitoring plan template, and the harmonised standard (CEN-CENELEC JTC 21) on post-market monitoring if published. -->

### Routing to control-plane surfaces

Article 72 is the operational twin of [mod-308 (audit)](../mod-308-audit-attribution-and-action-receipts) — the receipts the audit plane emits are the raw material of the PMMS — and routes through **lifecycle (surface 4)** (the PMM plan is a lifecycle document) and **incident (surface 7)** (the PMMS feeds the Article-73 reporting process):

- **Audit (surface 6):** The OpenTelemetry-GenAI stream from [mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md), the action-receipts from [mod-308 ch 2](../mod-308-audit-attribution-and-action-receipts/02-action-receipt-schema.md), the immutable log from [mod-308 ch 3](../mod-308-audit-attribution-and-action-receipts/03-immutable-audit-logs.md), the reproduction bundles from [mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md).
- **Lifecycle (surface 4):** The PMM plan is a lifecycle document under the use-case registry; changes to the plan are registered events with owner and date.
- **Incident (surface 7):** The PMMS is the source of Article-73 detections; the [mod-309 ch 2](../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md) triage decision tree is the operational implementation.

### Example crosswalk rows

Article 72 is itself a meta-obligation (have a PMM system) that decomposes into sub-rows for each capability the PMMS must have:

```yaml
- row_id: eu-ai-act-art-72-pmm-plan
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 72(2)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    The post-market monitoring system shall be based on a post-market
    monitoring plan proportionate to the risks of the high-risk AI
    system; the plan is part of the technical documentation under
    Annex IV.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:05-technical-documentation-and-annex-iv
    - mod-307:03-tier-classification
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: document
      repo: technical-docs
      ref: "annex-iv/post-market-monitoring-plan.md"
      commit: "<sha>"
  evidence_streams:
    - stream: lifecycle-registry
      query: "entity_type == 'pmm_plan' AND status == 'active'"
  coverage: covered
  review_triggers:
    - "Commission implementing act on PMM plan template under Article 72(3)"
    - "Harmonised standard on post-market monitoring"
- row_id: eu-ai-act-art-72-data-collection
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 72(1)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    The provider actively and systematically collects, documents, and
    analyses relevant data on the performance of the high-risk AI
    system throughout its lifetime.
  control_plane_surface: audit
  track_module_refs:
    - mod-308:01-opentelemetry-genai-semantic-conventions
    - mod-308:02-action-receipt-schema
    - mod-308:03-immutable-audit-logs
    - mod-308:06-query-interfaces
  artefact_pointers:
    - type: collector-config
      repo: observability
      ref: "otel-collector/genai.yaml"
    - type: query-interface
      repo: audit-query
      ref: "api/pmm.yaml"
  evidence_streams:
    - stream: otlp-genai
      query: "span.kind == 'agent' AND attrs.aicg.* BY use_case_id"
    - stream: audit-log
      query: "event_type == action-receipt BY use_case_id"
  coverage: covered
  coverage_rationale: |
    The OpenTelemetry-GenAI semantic conventions carry performance
    signal; action-receipts record per-action outcome; the immutable
    log preserves lineage. The PMM query interface aggregates per
    use case for the plan's review cadence.
  review_triggers:
    - "Revision of OpenTelemetry GenAI semantic conventions"
    - "Commission guidance on PMM data analysis depth"
- row_id: eu-ai-act-art-72-non-compliance-analysis
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 72(1)(a)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    The post-market monitoring enables the provider to evaluate the
    continuous compliance of the high-risk AI system with the
    requirements set out in Chapter III Section 2.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:08-recertification-cadence
    - mod-307:06-tier-recertification-triggers
    - mod-312:05-governance-council-cadence
  artefact_pointers:
    - type: pipeline
      repo: ci
      ref: "pipelines/compliance-regression.yaml"
    - type: dashboard
      repo: observability
      ref: "dashboards/article-15-robustness.json"
  evidence_streams:
    - stream: ci
      query: "pipeline == 'compliance-regression' BY commit"
    - stream: governance-council
      query: "agenda.item == 'quarterly-compliance-review'"
  coverage: covered
  review_triggers:
    - "Commission implementing act on PMM analysis cadence"
```

### Common gaps and remediation paths

- **PMM plan exists on paper, no live pipeline.** The organisation has a PMM plan document but no live data collection. Remediation: tie the plan's data-elements list to concrete OpenTelemetry-GenAI spans and action-receipt fields; dashboard + alert on data-presence.
- **Monitoring collects data but does not analyse for compliance.** Metrics are collected; nobody reads them against the Chapter III Section 2 requirements. Remediation: add quarterly compliance-regression pipeline runs that score the receipts against each applicable article; feed into [mod-312](../mod-312-cross-functional-agent-governance-program) governance-council cadence.
- **PMMS does not detect what Article-73 requires.** The monitoring does not surface the signal classes Article 73 requires reporting on. Remediation: compose the PMMS with the [mod-309 ch 2](../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md) taxonomy as detection classes.

## Article 73 — Serious-incident reporting

### The obligation (summary)

Article 73 obligates providers of high-risk AI systems to report **serious incidents** to the market surveillance authority of the Member State where the incident occurred, as soon as the provider has established a causal link between the AI system and the incident or a reasonable likelihood of such a link. "Serious incident" is defined in Article 3(49): an incident or malfunctioning of an AI system that directly or indirectly leads to:

- The death of a person or serious harm to a person's health.
- A serious and irreversible disruption of the management or operation of critical infrastructure.
- Infringement of obligations under Union law intended to protect fundamental rights.
- Serious harm to property or the environment.

Reporting windows (Article 73(2)–(4)), scaled by severity:

- **Immediately and no later than 2 days** — for widespread infringements or serious and irreversible disruption of critical infrastructure.
- **Immediately and no later than 10 days** — for the death of a person.
- **Immediately and no later than 15 days** — for other serious incidents.

The clock starts when the provider establishes awareness; the initial filing may be preliminary and must be followed by supplementary and final reports as the investigation proceeds.

<!-- needs-research: confirm the exact 2026-12 reading of Article 73(2)–(4). The 2-day, 10-day, 15-day windows are stated in the Act but the Commission is expected to publish a harmonised report template and implementing act that specifies the content of the initial, supplementary, and final reports. If published by 2026-12, reference the specific template here. -->

### Routing to control-plane surfaces

Article 73 is **incident (surface 7)** entirely, with hooks into **audit (surface 6)** (the evidence pack comes from receipts and reproduction bundles) and **lifecycle (surface 4)** (containment actions register against the agent's lifecycle entry):

- **Incident (surface 7):** The triage, the containment DAG, the RCA, the post-mortem, and the Article-73 projection shape from [mod-309](../mod-309-agent-incident-response) — specifically [mod-309 ch 7](../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md), which is the operational implementation.
- **Audit (surface 6):** The receipts, reproduction bundles, and immutable-log snapshots are the evidence the Article-73 pack attaches.
- **Lifecycle (surface 4):** The agent's lifecycle status reflects the containment (suspended, tier-locked, decommissioned) throughout the Article-73 reporting lifecycle.

### Example crosswalk rows

Article 73 produces rows for the detection capability, the reporting-window discipline, the content shape, and the follow-up commitment:

```yaml
- row_id: eu-ai-act-art-73-reporting-window-2d
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 73(2)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    Serious incidents involving widespread infringement or serious
    and irreversible disruption of critical infrastructure shall be
    reported to the relevant market surveillance authority
    immediately and no later than 2 days from awareness.
  control_plane_surface: incident
  track_module_refs:
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:07-regulator-package-article-73-and-owasp-taxonomy
    - mod-312:06-regulator-package-signing-authority
  artefact_pointers:
    - type: runbook
      repo: runbooks
      ref: "article-73-filing-runbook.md"
      commit: "<sha>"
    - type: template
      repo: incident-response
      ref: "templates/article-73-projection-v1.yaml"
      commit: "<sha>"
  evidence_streams:
    - stream: incident-log
      query: |
        event_type == 'incident-finalised' AND
        severity == 'art-73-2d' AND
        time_to_filing_hours <= 48
  coverage: covered
  coverage_rationale: |
    The mod-309 ch 2 triage decision tree includes the Article-73
    classification question with the 2-day / 10-day / 15-day branch.
    The filing runbook enumerates the authorised signatory, the MSA
    contact per Member State, and the backup path.
  review_triggers:
    - "Commission implementing act on Article 73 report template"
    - "MSA guidance on Member State-specific filing procedures"
- row_id: eu-ai-act-art-73-awareness-timestamp
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 73(1)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    The reporting clock starts when the provider becomes aware of
    the serious incident. 'Awareness' is a defensible decision point
    tied to the triage or escalation record.
  control_plane_surface: incident
  track_module_refs:
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:06-post-mortem-and-cap-back-feed
  artefact_pointers:
    - type: schema
      repo: receipt-schemas
      ref: "schemas/triage-receipt-v1.schema.json#/properties/awareness_at"
  evidence_streams:
    - stream: audit-log
      query: |
        event_type == 'triage-receipt' AND
        payload.awareness_at IS NOT NULL
  coverage: covered
  coverage_rationale: |
    Every triage receipt carries an awareness_at timestamp; the
    post-mortem's Section 3 timeline records the awareness
    reasoning explicitly. The signed receipt is the defensible
    anchor for the clock start.
- row_id: eu-ai-act-art-73-supplementary-reports
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 73(5)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    The provider provides supplementary reports to the market
    surveillance authority as the investigation develops, until the
    final report closes the record.
  control_plane_surface: incident
  track_module_refs:
    - mod-309:06-post-mortem-and-cap-back-feed
    - mod-309:07-regulator-package-article-73-and-owasp-taxonomy
  artefact_pointers:
    - type: template
      repo: incident-response
      ref: "templates/article-73-supplementary-v1.yaml"
  evidence_streams:
    - stream: incident-log
      query: |
        event_type == 'article-73-filing' AND
        submission_type IN ['supplementary','final']
  coverage: covered
  coverage_rationale: |
    The Article-73 projection template supports initial, supplementary,
    and final submission types. The incident record tracks all
    submissions with the MSA acknowledgement.
```

### Cross-reporting composition

Article 73 is one of several incident-reporting obligations an organisation may be subject to; the crosswalk must carry cross-reporting rows so the incident lifecycle does not duplicate or omit filings:

- **GDPR Article 33** — personal-data-breach notification (72 hours to the supervisory authority). Cross-reporting row in the GDPR chapter ([chapter 6](06-gdpr-articles-22-and-25.md)).
- **NIS2 Article 23** — incident notification for essential and important entities (early warning within 24 hours; incident notification within 72 hours). <!-- needs-research: confirm the 2026-12 NIS2 reading and the national-law transpositions. -->
- **DORA Article 19** — major ICT-related incident reporting for financial entities. <!-- needs-research: confirm DORA alignment in 2026-12. -->
- **SEC Form 8-K Item 1.05** — material cybersecurity incident disclosure for US public companies. <!-- needs-research: confirm 2026-12 SEC rule status. -->
- **Sector-specific** — medical device vigilance (EU MDR Article 87), payment services (PSD2), critical infrastructure (CER Directive), etc.

The Article-73 row includes a `cross_reporting_refs` field citing the parallel row IDs. The incident record ([mod-309](../mod-309-agent-incident-response)) carries the cross-reporting status at the incident level.

### Common gaps and remediation paths

- **No triage-receipt awareness timestamp.** The organisation cannot defend the clock start. Remediation: add `awareness_at` to the triage-receipt schema in [mod-309 ch 2](../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md) as a required field; enforce at receipt-validation.
- **No signing authority mapped.** The filing path exists but the authorised signatory is not identified; filings are delayed waiting for sign-off. Remediation: register the authorised-signatory rotation in [mod-312](../mod-312-cross-functional-agent-governance-program); the runbook names the current signatory and the backup.
- **Member-State contact list stale.** The organisation has outdated MSA email / portal URLs. Remediation: the runbook lists the current MSA contact per Member State with a quarterly re-verification trigger.
- **"We have not had a serious incident so Article 73 is not applicable."** Article 73 is not merely a reporting obligation; it includes the capability to classify, triage, and file within statutory windows. The capability must be in place before the first incident. Remediation: drill the Article-73 path quarterly as part of the [mod-309 ch 3](../mod-309-agent-incident-response/03-caep-ssf-revocation-playbooks.md) drill cadence.

## Threading to the EU AI Act lifecycle

Articles 50, 72, 73 compose with:

- **Article 26** (deployer obligations) — many of the Article-50 transparency obligations fall on deployers rather than providers; the crosswalk row names the applicable subject.
- **Article 11 and Annex IV** (technical documentation) — the PMM plan is part of the technical documentation.
- **Article 20** (automatic recording) — the logs that feed both the PMMS and the Article-73 evidence pack. Routes to [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **Article 21** (cooperation with competent authorities) — the responsiveness obligation an Article-73 filing operationalises.
- **Article 97 and 98** (implementing / delegated acts) — the Commission's power to issue specific templates and technical guidance under the above articles. The crosswalk's `review_triggers` list each applicable act.

## Anti-patterns

- **One Article-50 row for "disclosure."** Each Article-50 sub-paragraph is a distinct obligation with distinct UI / API / audit surfaces. Split per sub-paragraph.
- **PMMS = dashboard.** A Grafana dashboard is not a PMMS; the PMMS is the plan + data collection + analysis + feedback loop. The dashboard is one artefact in a larger system.
- **Article-73 filing as a legal exercise only.** The filing's content is largely engineering evidence from receipts and the post-mortem. The engineer supplies the technical content; counsel reviews and files. Treating Article-73 as counsel's alone slows the filing and risks missing the 2-day or 10-day window.
- **"We'll build Article-73 capability after the first incident."** The first incident is the worst time to be building capability. Drill the path cold; the drill is cheap, the first live filing is not.
- **No cross-reporting composition.** Article-73 filing without checking GDPR Article-33, NIS2, DORA, SEC or sectoral triggers means either duplicating work or missing a parallel obligation. The incident record composes all applicable reports.
- **Synthetic-content marking in the demo, not in production.** Article 50(2) attaches to production output; a C2PA-signing path in the demo that is disabled behind a feature flag in prod is not evidence. Sample production outputs for marking presence.

## What this chapter does NOT cover

- **EU AI Act Articles 10, 14, 15 — design-time obligations** — [chapter 2](02-eu-ai-act-articles-10-14-15.md).
- **The EU AI Office GPAI Code of Practice** — [chapter 4](04-eu-ai-office-gpai-code-of-practice.md).
- **The detailed Article-73 regulator package schema** — [mod-309 ch 7](../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md).
- **The technical substrate for PMM data collection** — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **The determination of provider vs deployer status** — counsel's.
- **The classification of a specific incident as a "serious incident"** — a determination made jointly with counsel on the facts.

## Summary

- **Article 50** routes to oversight (UX disclosure) and audit (receipts the disclosure was shown and that generated content carries machine-readable marking). Split per sub-paragraph.
- **Article 72** is the operational twin of [mod-308 (audit)](../mod-308-audit-attribution-and-action-receipts) and routes through lifecycle (the PMM plan) and incident (the PMMS feeds Article-73 detection).
- **Article 73** is incident-surface entirely, with the statutory 2-day / 10-day / 15-day windows anchored on the awareness-timestamp in the triage receipt. The Article-73 projection template lives in [mod-309 ch 7](../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md).
- Cross-reporting with GDPR Article 33, NIS2, DORA, SEC, sectoral obligations is composed at the incident record; the Article-73 row cites the parallel row IDs.
- The engineer supplies the technical content of the filing; the authorised signatory under counsel's direction files.
- Article-73 capability is drilled quarterly; it cannot be built during the first incident.

Continue to [chapter 4](04-eu-ai-office-gpai-code-of-practice.md) for the EU AI Office General-Purpose AI Code of Practice and its mapping to the agent-deployer artefact set.
