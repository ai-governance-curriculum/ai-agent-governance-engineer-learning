# NIST AI RMF 1.0 and the Generative AI Profile — MEASURE / MANAGE crosswalk

> **This chapter answers:** when the crosswalk needs to produce evidence that ties the agent fleet's operational state to a widely-cited AI risk-management vocabulary — the one most vendor attestations, most sector audit frameworks, and most US regulatory references ride on — how are the [NIST AI Risk Management Framework 1.0](https://www.nist.gov/itl/ai-risk-management-framework) MEASURE and MANAGE sub-categories mapped to artefacts already emitted elsewhere in the track, and how does the [NIST AI 600-1 Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) layer agent-adjacent considerations on top?

## Why NIST AI RMF is in the crosswalk

NIST AI RMF 1.0 is **voluntary** in the US — it is not a statute and compliance is not legally required. Yet it appears in nearly every regulatory and procurement conversation this role will have:

- [OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf) and its successor [M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf) reference NIST AI RMF as the federal-use risk-management anchor.
- The [Colorado AI Act](https://leg.colorado.gov/bills/sb24-205) creates a safe harbour for deployers whose risk-management programme aligns with NIST AI RMF or a comparable framework.
- Most AI-governance platforms ([mod-310 ch 4](../mod-310-vendor-landscape-and-build-vs-buy/04-ai-governance-platform-honesty-check.md)) sell their product as NIST-RMF-aligned.
- Vendor attestations ([mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) section 2) request NIST RMF cell-by-cell mapping.
- Internal audit and compliance teams often prefer a NIST-anchored vocabulary because it composes well with the organisation's existing NIST SP 800-53 / 800-171 control catalogue.

The crosswalk therefore treats NIST AI RMF as an **evidence vocabulary** — the organisation uses it to organise the control plane's receipts and attestations into a shape that other instruments (OMB memos, state laws, vendor contracts) can read. The crosswalk does *not* treat NIST AI RMF as a source of obligation in its own right; the obligation lives in the statute (EU AI Act, GDPR, Colorado AI Act), and NIST is one way the evidence is packaged.

<!-- needs-research: confirm the 2026-12 revision of NIST AI RMF (1.0 was published January 2023; a 1.1 revision or a 2.0 may be in draft or published by 2026-12). Also confirm the 2026-12 version of NIST AI 600-1 (the GenAI Profile, published July 2024) and any related NIST drafts relevant to agent governance, including NIST SP 800-39 adjacencies for AI-specific risk management. -->

## The RMF structure in one page

NIST AI RMF 1.0 has four high-level **functions**:

- **GOVERN** — cultures, processes, structures that build and maintain the risk-management approach.
- **MAP** — context, categorisation, use-case understanding.
- **MEASURE** — identify risks and measure trustworthiness.
- **MANAGE** — prioritise and respond to risks on an ongoing basis.

Each function has several **categories** (e.g., MEASURE 1, MEASURE 2) and each category has several **sub-categories** (e.g., MEASURE 1.1, MEASURE 1.2). The sub-category is the granular unit the crosswalk maps against.

The module objective calls out MEASURE and MANAGE because those are where the operational artefacts the track already produces attach most densely. GOVERN and MAP attach to the programme and lifecycle layers covered in [mod-312](../mod-312-cross-functional-agent-governance-program) and [mod-305](../mod-305-agent-lifecycle-governance); they are referenced here but not re-tabulated.

<!-- needs-research: confirm the specific sub-category numbering in the 2026-12 edition of the framework. Sub-category numbering has been stable, but a 1.1 or 2.0 revision could re-number. -->

## The GenAI Profile overlay

[NIST AI 600-1 — AI RMF Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) (published July 2024) layers generative-AI-specific considerations on top of the base RMF. It identifies twelve generative-AI-specific risks (including confabulation, data privacy, intellectual-property, information integrity, information security, harmful bias, and dangerous or violent recommendations) and names actions across GOVERN, MAP, MEASURE, and MANAGE that address each.

For an agent fleet built on generative-AI models, several of the profile's actions bind directly to the track's artefacts. The crosswalk includes profile-action rows alongside the base-RMF rows; both compose into the same evidence-vocabulary artefact.

## MEASURE — the evidence-production function

MEASURE is where the agent fleet's operational signal becomes evidence. The RMF's MEASURE categories (abbreviated):

- **MEASURE 1** — appropriate methods and metrics are identified and applied.
- **MEASURE 2** — AI systems are evaluated for trustworthy characteristics.
- **MEASURE 3** — mechanisms for tracking identified risks over time are in place.
- **MEASURE 4** — feedback about efficacy of measurement is gathered and assessed.

<!-- needs-research: confirm the 2026-12 category count and short-name wording. -->

### Routing to control-plane surfaces

MEASURE binds primarily to **audit (surface 6)** and **lifecycle (surface 4)**, with hooks into **incident (surface 7)** (because measurement reveals incidents) and **authorization (surface 2)** (because measurement includes policy-regression test results):

- **Audit (surface 6):** The OpenTelemetry-GenAI semantic conventions from [mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md) are the measurement wire. The action-receipt schema is the measurement unit. The immutable log is the measurement store. The query interfaces are the measurement read path.
- **Lifecycle (surface 4):** Measurement cadence and methodology are declared in the use-case registry; MEASURE 1 sub-categories are evidenced by the declared methodology.
- **Incident (surface 7):** Measurement that detects a threshold crossing routes to the triage flow from [mod-309 ch 2](../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md).
- **Authorization (surface 2):** MEASURE 2's trustworthy-characteristics evaluation includes the policy-regression suite from [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) and the approval-workflow test suite from [mod-304](../mod-304-tool-use-and-mcp-governance).

### Example MEASURE crosswalk rows

```yaml
- row_id: nist-ai-rmf-measure-1-1
  instrument: nist-ai-rmf-1.0
  instrument_citation: "NIST AI RMF 1.0, MEASURE 1.1"
  source_version_date: "2023-01-26"              # <!-- needs-research: confirm 2026-12 revision -->
  obligation_summary: |
    Approaches and metrics for measurement of AI risks enumerated
    during the MAP function are selected for implementation starting
    with the most significant AI risks. The risks or trustworthy
    characteristics that will not — or cannot — be measured are
    properly documented.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-307:03-tier-classification
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/measurement_plan"
  evidence_streams:
    - stream: lifecycle-registry
      query: |
        entity_type == 'use_case' AND
        measurement_plan.declared_metrics IS NOT NULL
  coverage: covered
  review_triggers:
    - "Revision of NIST AI RMF MEASURE sub-category"
    - "Vendor attestation revision requesting updated mapping"
- row_id: nist-ai-rmf-measure-2-7
  instrument: nist-ai-rmf-1.0
  instrument_citation: "NIST AI RMF 1.0, MEASURE 2.7"
  source_version_date: "2023-01-26"
  obligation_summary: |
    AI system security and resilience — as identified in the MAP
    function — are evaluated and documented.
  control_plane_surface: incident
  track_module_refs:
    - mod-302:04-oauth-2-1-authorization-server-for-agents
    - mod-304:06-tool-supply-chain-governance-sp-800-204d
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:03-caep-ssf-revocation-playbooks
  artefact_pointers:
    - type: test-suite
      repo: policy-bundles
      ref: "tests/regression/"
    - type: pipeline
      repo: ci
      ref: "pipelines/red-team-regression.yaml"
    - type: taxonomy
      repo: incident-response
      ref: "taxonomy/agent-threat-classes-v1.yaml"
  evidence_streams:
    - stream: ci
      query: |
        pipeline IN ['policy-regression','red-team-regression'] AND
        result == 'pass' BY commit
    - stream: incident-log
      query: "severity >= 'medium' BY threat_class, window=rolling-90d"
  coverage: covered
  coverage_rationale: |
    Security and resilience evaluation runs continuously via the
    policy-regression suite and the red-team-regression pipeline.
    The incident log aggregates confirmed incidents by threat class
    per mod-309 ch 2. The composition is evidenced per commit.
  review_triggers:
    - "OWASP Agentic AI Top 10 revision"
    - "MITRE ATLAS update"
    - "NIST AI RMF revision"
- row_id: nist-ai-rmf-measure-3-1
  instrument: nist-ai-rmf-1.0
  instrument_citation: "NIST AI RMF 1.0, MEASURE 3.1"
  source_version_date: "2023-01-26"
  obligation_summary: |
    Approaches, personnel, and documentation are in place to regularly
    identify and track existing, unanticipated, and emergent AI risks
    based on factors such as intended and actual performance in
    deployed contexts.
  control_plane_surface: audit
  track_module_refs:
    - mod-308:01-opentelemetry-genai-semantic-conventions
    - mod-308:06-query-interfaces
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: dashboard
      repo: observability
      ref: "dashboards/risk-register.json"
    - type: cadence
      repo: governance-council
      ref: "cadences/quarterly-risk-review.md"
  evidence_streams:
    - stream: governance-council
      query: "agenda.item == 'quarterly-risk-review' AND status == 'completed'"
    - stream: otlp-genai
      query: "metrics.risk_indicator BY use_case_id, window=rolling-30d"
  coverage: covered
```

## MANAGE — the operational-response function

MANAGE is where measurement becomes action. The RMF's MANAGE categories (abbreviated):

- **MANAGE 1** — AI risks based on assessments and other analytical output from the MAP and MEASURE functions are prioritised, responded to, and managed.
- **MANAGE 2** — strategies to maximise AI benefits and minimise negative impacts are planned, prepared, implemented, documented, and informed by input from relevant AI actors.
- **MANAGE 3** — AI risks and benefits from third-party resources are regularly monitored, and risk controls are applied and documented.
- **MANAGE 4** — risk treatments, including response and recovery, and communication plans for the identified and measured AI risks are documented and monitored regularly.

### Routing to control-plane surfaces

MANAGE binds primarily to **authorization (surface 2)**, **incident (surface 7)**, and **lifecycle (surface 4)**:

- **Authorization (surface 2):** MANAGE 1's prioritisation and response includes the policy ceiling and step-up requirements enforced at the PDP.
- **Incident (surface 7):** MANAGE 4's response and recovery is the incident response substrate from [mod-309](../mod-309-agent-incident-response).
- **Lifecycle (surface 4):** MANAGE 1's risk-prioritisation is a tier-classification and re-certification output from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) and [mod-305](../mod-305-agent-lifecycle-governance).
- **Vendor attestation** (cross-cutting): MANAGE 3's third-party monitoring is the attestation refresh cadence from [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).

### Example MANAGE crosswalk rows

```yaml
- row_id: nist-ai-rmf-manage-1-3
  instrument: nist-ai-rmf-1.0
  instrument_citation: "NIST AI RMF 1.0, MANAGE 1.3"
  source_version_date: "2023-01-26"
  obligation_summary: |
    Responses to identified high-priority AI risks, as identified by
    the MAP function, are developed, planned, and documented.
    Risk-response options can include mitigating, transferring,
    avoiding, or accepting.
  control_plane_surface: authorization
  track_module_refs:
    - mod-303:04-policy-bundles-and-decision-logs
    - mod-307:03-tier-classification
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/high-risk-mitigation.rego"
    - type: register
      repo: governance-council
      ref: "registers/risk-response-register.yaml"
  evidence_streams:
    - stream: policy-decision-log
      query: "decision == 'deny' AND policy_id == 'high-risk-mitigation'"
    - stream: governance-council
      query: "agenda.item == 'risk-response-review'"
  coverage: covered
- row_id: nist-ai-rmf-manage-3-1
  instrument: nist-ai-rmf-1.0
  instrument_citation: "NIST AI RMF 1.0, MANAGE 3.1"
  source_version_date: "2023-01-26"
  obligation_summary: |
    AI risks and benefits from third-party resources are regularly
    monitored, and risk controls are applied and documented.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-310:01-scope-and-the-procurement-legal-boundary
    - mod-310:07-vendor-attestation-templates-m-25-22
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: schema
      repo: vendor-attestation
      ref: "schemas/attestation-record-v1.schema.json"
    - type: cadence
      repo: vendor-attestation
      ref: "cadences/refresh-cadence.md"
  evidence_streams:
    - stream: vendor-attestation
      query: "record.next_review_due > today - 90d"
  coverage: covered
  coverage_rationale: |
    Vendor attestation records refresh on tier cadence; the CI gate
    flags any stale record. Third-party monitoring is the attestation
    refresh + the vendor-positioning-record trigger-driven refresh.
- row_id: nist-ai-rmf-manage-4-3
  instrument: nist-ai-rmf-1.0
  instrument_citation: "NIST AI RMF 1.0, MANAGE 4.3"
  source_version_date: "2023-01-26"
  obligation_summary: |
    Incidents and errors are communicated to relevant AI actors,
    including affected communities. Processes for tracking, responding
    to, and recovering from incidents and errors are followed and
    documented.
  control_plane_surface: incident
  track_module_refs:
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:06-post-mortem-and-cap-back-feed
    - mod-309:07-regulator-package-article-73-and-owasp-taxonomy
  artefact_pointers:
    - type: template
      repo: incident-response
      ref: "templates/post-mortem-v1.md"
    - type: template
      repo: incident-response
      ref: "templates/article-73-projection-v1.yaml"
  evidence_streams:
    - stream: incident-log
      query: "event_type == 'post-mortem-finalised'"
  coverage: covered
```

## GenAI Profile — the agent-relevant overlay

The [NIST AI 600-1 GenAI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) layers twelve GenAI risks on top of the base RMF. For an agent fleet, the risks most load-bearing are:

- **Confabulation** → MEASURE 2 and MANAGE 4 — detection (OTLP-GenAI confabulation signal) and response (action-receipt rollback plus incident back-feed).
- **Data privacy** → MEASURE 2 and MANAGE 1 — privacy evaluation of inputs and outputs, with the GDPR Article-25-driven controls from [chapter 6](06-gdpr-articles-22-and-25.md).
- **Information integrity** → MEASURE 2 and MANAGE 4 — synthetic-content marking (composing with [chapter 3 Article 50(2)](03-eu-ai-act-articles-50-72-73.md#article-50--transparency-obligations)).
- **Information security** → MEASURE 2 and MANAGE 1 — the agent-specific threat taxonomy from [mod-309 ch 2](../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md).
- **Value chain and component integration** → MANAGE 3 — the tool-supply-chain governance from [mod-304 ch 6](../mod-304-tool-use-and-mcp-governance/06-tool-supply-chain-governance-sp-800-204d.md) and the vendor-attestation cadence.

<!-- needs-research: confirm the 2026-12 reading of the twelve risks and the specific Profile-level actions NIST has formalised. -->

### Example GenAI-Profile row

```yaml
- row_id: nist-ai-600-1-confabulation-measure
  instrument: nist-ai-rmf-genai-profile
  instrument_citation: "NIST AI 600-1, Confabulation risk — MEASURE actions"
  source_version_date: "2024-07-26"
  obligation_summary: |
    Measure confabulation (generation of plausible but false content)
    through evaluations that approximate real-world usage; document
    confabulation incidents against baseline.
  control_plane_surface: audit
  track_module_refs:
    - mod-308:01-opentelemetry-genai-semantic-conventions
    - mod-308:02-action-receipt-schema
    - mod-309:02-agent-incident-triage-and-routing
  artefact_pointers:
    - type: receipt-field
      repo: receipt-schemas
      ref: "schemas/action-receipt-v1.schema.json#/properties/confabulation_signals"
    - type: pipeline
      repo: ci
      ref: "pipelines/confabulation-eval.yaml"
  evidence_streams:
    - stream: otlp-genai
      query: "attrs.aicg.confabulation.score > threshold BY use_case_id"
    - stream: audit-log
      query: |
        event_type == action-receipt AND
        payload.confabulation_signals.detected == true
  coverage: partial
  coverage_rationale: |
    Confabulation signals are emitted on tier-1 and tier-2 use cases
    via the OTLP-GenAI semantic conventions. Confabulation-evaluation
    pipeline runs daily on tier-1; weekly on tier-2. Tier-3 has
    sampling only.
  gaps:
    - "Tier-3 confabulation sampling cadence below profile recommendation"
  gap_remediation:
    - owner: role:ai-risk-engineer
      due: 2027-03-31
      artefact: "Tier-3 confabulation sampling at 1-per-100-action cadence"
```

## How RMF rows compose with statutory rows

The RMF-and-Profile rows do not create new obligations; they organise evidence that **also appears under statutory rows**:

- The MEASURE 2.7 security-and-resilience row shares its evidence streams with the [EU AI Act Article 15(5) cybersecurity row](02-eu-ai-act-articles-10-14-15.md#article-15--accuracy-robustness-cybersecurity).
- The MANAGE 3.1 third-party row shares its evidence with the [EU AI Act Article 72 post-market-monitoring row](03-eu-ai-act-articles-50-72-73.md#article-72--post-market-monitoring) (on the vendor-monitoring slice).
- The MANAGE 4.3 incident-communication row shares its evidence with the [EU AI Act Article 73 serious-incident row](03-eu-ai-act-articles-50-72-73.md#article-73--serious-incident-reporting).
- The GenAI Profile confabulation row shares evidence with the OpenTelemetry-GenAI stream used by many EU AI Act and GDPR rows.

The crosswalk's row IDs carry `shared_evidence_with` fields so the same evidence stream is reused without duplication. One stream, many obligations, consistent interpretation.

## Threading to vendor attestation

The vendor-attestation template from [mod-310 ch 7 section 2](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) requests the vendor's own NIST AI RMF mapping. The crosswalk's MEASURE / MANAGE rows cite the vendor's mapping where the control is partially performed by the vendor (the vendor's PDP contributes to MEASURE 2, the vendor's lifecycle contributes to MANAGE 3). The deployer's crosswalk and the vendor's mapping are two sides of the same RMF cell — the deployer uses the vendor's mapping as evidence for the vendor-provided slice.

## Anti-patterns

- **"NIST RMF alignment" as a compliance claim.** NIST AI RMF is a framework, not a statute. "Aligned to NIST AI RMF" is a packaging statement; the compliance claim is against the EU AI Act / GDPR / Colorado AI Act / sector regulation. The crosswalk cites RMF to organise evidence; it does not substitute RMF for the obligation source.
- **Cell-by-cell checkbox exercise.** Filling every sub-category with a boilerplate "yes" and no evidence stream produces a document, not a crosswalk. Every row cites evidence.
- **MEASURE without MANAGE.** The organisation measures confabulation / drift / regression but does nothing with the measurement. The MANAGE 4 row would reveal the silence; populate both.
- **Vendor's mapping consumed uncritically.** A vendor's RMF mapping is the vendor's self-assessment; the deployer reviews it against actual attestation evidence. Section 2 of the vendor-attestation checks the mapping.
- **Separate RMF spreadsheet, divorced from the crosswalk record.** The MEASURE / MANAGE rows live inside the same crosswalk artefact as the statutory rows. Separate spreadsheets drift from each other; one record keeps them synchronised.
- **GenAI Profile treated as optional overlay.** For a generative-AI-powered agent fleet, the Profile's risks are the agent-specific risks. The Profile is not optional for agent deployers.

## What this chapter does NOT cover

- **The statutory obligation the RMF evidence feeds** — chapters 2, 3, 4, 6, 7, 8.
- **The vendor's own NIST RMF mapping** — [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).
- **The ISO/IEC 42001 cross-reference** — ISO/IEC 42001 is an AI-management-system standard; it composes with the crosswalk at the programme level in [mod-312](../mod-312-cross-functional-agent-governance-program).
- **The RMF Playbook as prescriptive guidance** — the Playbook is reference material; the crosswalk uses RMF cells, not the Playbook text.

## Summary

- NIST AI RMF 1.0 is the evidence-organisation vocabulary the crosswalk uses to compose statutory rows with vendor attestations and sector audit frameworks.
- MEASURE rows attach to the OpenTelemetry-GenAI stream, the action-receipt schema, the policy-regression suite, and the lifecycle registry's declared measurement plan.
- MANAGE rows attach to the policy ceiling, the tier classification, the vendor-attestation cadence, and the incident response substrate.
- The GenAI Profile adds generative-AI-specific risks (confabulation, data privacy, information integrity, information security, value chain) that bind to agent-specific signals already in the audit plane.
- RMF rows do not create obligations; they organise evidence that also appears under statutory rows via `shared_evidence_with` references.
- "NIST RMF alignment" is not a compliance claim; the compliance claim is against the statute, with RMF as one way the evidence is packaged.

Continue to [chapter 6](06-gdpr-articles-22-and-25.md) for the GDPR Article-22 and Article-25 mapping.
