# EO 14110, OMB M-24-10, and OMB M-25-22 — US public-sector overlay

> **This chapter answers:** when an agent fleet is deployed by a US federal agency, supplied by a federal contractor, or integrated into a federally-funded programme, the public-sector AI governance stack attaches obligations beyond the common-sector controls of chapters 2–7. [Executive Order 14110](https://www.federalregister.gov/documents/2023/11/01/2023-24283/safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence) introduced the baseline; [OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf) specified agency obligations for AI use; [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) specified the procurement side. The 2025 EO 14179 revoked EO 14110 and M-25-21 superseded M-24-10. What does the current state of this stack ask of an agent-fleet deployer, and how does the crosswalk carry the obligations across the two generations of the memos?

## Why the public-sector overlay matters even outside federal procurement

The federal-sector AI governance stack carries weight for three reasons beyond direct federal applicability:

1. **Contract flow-down.** Federal contracts under the FAR flow down specific AI-acquisition requirements to prime contractors and, by extension, to subcontractors. An agent-fleet vendor supplying a federal agency inherits a share of the memos' obligations through the contract vehicle.
2. **Template effect.** State governments, foreign governments, and private-sector regulated-industry customers (financial, medical, defence) often reference the federal AI governance stack as a procurement template. The vendor-attestation pack from [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) is anchored on OMB M-25-22 for precisely this reason.
3. **Operational maturity floor.** The memos' concrete process requirements (AI use-case inventory submission, rights-impacting / safety-impacting designation, agency waiver / halt processes) are operational practices that generalise beyond federal use.

<!-- needs-research: confirm the 2026-12 status of the US federal AI governance stack. Key facts to re-verify at refresh:
     - EO 14110 was revoked by EO 14179 in January 2025. OMB M-24-10 was replaced by OMB M-25-21 in April 2025. OMB M-25-22 remains the acquisition memo under the 2025 posture.
     - Whether specific FAR clauses have been promulgated under OMB M-25-22 by 2026-12.
     - Whether M-25-21 retained the rights-impacting / safety-impacting concept or re-named / re-scoped it.
     - Whether the agency AI use-case inventory submission continues on the same cadence and shape.
     - Any further Executive Orders issued after EO 14179 that supersede or amend it. -->

## Mapping the generational transition

The EO / OMB posture changed materially between 2024 and 2025. The crosswalk must carry rows against both generations in a way that is honest about what is current. The approach:

- **Current-generation rows** — the operative memos as of the crosswalk's `refresh_date`. For a 2026-12 refresh, these are EO 14179 + M-25-21 (government use) + M-25-22 (acquisition). These rows carry `coverage: covered | partial | gap` as usual.
- **Legacy rows** — rows against EO 14110 + M-24-10 retained *only* where the organisation still has artefacts produced under those memos that are evidence for the current generation (an inventory that was first submitted under M-24-10 and refreshed under M-25-21, a rights-impacting designation that persists). Legacy rows carry `instrument_status: superseded` and `successor_row_id` pointing to the current-generation row.
- **Transitional rows** — rows against obligations that were explicit in one generation and are implied in the other. Each carries `interpretation_source: counsel` with the opinion ref.

This treatment keeps the crosswalk accurate over time: an auditor in 2027 reading the crosswalk sees the live stack; an auditor researching a 2024 filing can trace the lineage.

## The obligations — a per-memo walkthrough

### OMB M-25-21 — government-use obligations (successor to M-24-10)

OMB M-25-21 (and in its M-24-10 predecessor form) specifies agency obligations for the use of AI, including:

- **AI use-case inventory submission.** Agencies maintain and submit an inventory of AI use cases to OMB on a defined cadence.
- **Rights-impacting AI designation.** Specific agency AI use cases that materially affect legal rights or access to government benefits are designated and subject to heightened controls (impact assessment, testing, pre-deployment review, ongoing monitoring, human intervention).
- **Safety-impacting AI designation.** Specific agency AI use cases affecting human safety are designated and subject to heightened controls similar to rights-impacting but oriented to safety.
- **Agency Chief AI Officer (CAIO).** An agency-level role accountable for the AI governance programme.
- **Minimum practices.** Pre-deployment testing, impact assessment, risk-mitigation, documentation, feedback mechanism, ongoing monitoring, human intervention, periodic review, public reporting of uses.
- **Waiver / halt processes.** An agency can waive specific requirements in defined circumstances with written justification; a CAIO can halt an AI use case that fails minimum practices.

<!-- needs-research: confirm the 2026-12 reading of M-25-21, especially the specific "rights-impacting" and "safety-impacting" definitions (which were revised from M-24-10) and the minimum-practices set in effect. -->

### Routing to control-plane surfaces

Public-sector agency obligations route primarily to **lifecycle (surface 4)** and **oversight (surface 5)**, with hooks into **audit (surface 6)** and **incident (surface 7)**:

- **Lifecycle (surface 4):** The agency AI use-case inventory, the rights-impacting / safety-impacting designation, the pre-deployment review, the periodic review, the CAIO sign-off, and the public reporting all live in the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)) with specific agency-side extensions (CAIO owner, agency-code, inventory-id).
- **Oversight (surface 5):** Human-intervention requirements for rights-impacting / safety-impacting systems route to the HITL / CIBA / step-up substrate from [mod-306](../mod-306-human-in-the-loop-and-delegation).
- **Audit (surface 6):** Ongoing monitoring routes to the OpenTelemetry-GenAI stream and the action-receipt plane from [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **Incident (surface 7):** The halt process routes to the containment DAG and revocation playbooks from [mod-309](../mod-309-agent-incident-response).

### Example crosswalk rows

```yaml
- row_id: omb-m-25-21-inventory
  instrument: omb-m-25-21
  instrument_citation: "OMB M-25-21, AI use case inventory"
  source_version_date: "2025-04-03"              # <!-- needs-research: confirm 2026-12 operative date -->
  obligation_summary: |
    Agency maintains a public use-case inventory of AI applications
    the agency uses, with the required fields and a stated refresh
    cadence; submits inventory to OMB on the specified schedule.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-312:07-public-posting-of-governance-artefacts
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/omb_inventory_fields"
    - type: export
      repo: lifecycle-registry
      ref: "exporters/omb-inventory-export.py"
  evidence_streams:
    - stream: lifecycle-registry
      query: "entity_type == 'use_case' AND omb_inventory_fields IS NOT NULL"
    - stream: inventory-submission
      query: "submission.destination == 'omb' AND submission.date >= today - 365d"
  coverage: covered
  review_triggers:
    - "OMB revision to M-25-21 inventory field set"
    - "Annual inventory submission date"
- row_id: omb-m-25-21-rights-impacting
  instrument: omb-m-25-21
  instrument_citation: "OMB M-25-21, rights-impacting AI designation"
  source_version_date: "2025-04-03"
  obligation_summary: |
    Agency designates use cases that materially affect legal rights
    or access to government benefits as rights-impacting; applies
    heightened minimum practices.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-307:03-tier-classification
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/omb_designation"
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/omb-rights-impacting.rego"
  evidence_streams:
    - stream: lifecycle-registry
      query: |
        entity_type == 'use_case' AND
        omb_designation IN ['rights-impacting','safety-impacting']
    - stream: policy-decision-log
      query: |
        policy_id == 'omb-rights-impacting' AND
        decision IN ['require-minimum-practices','block']
  coverage: covered
  coverage_rationale: |
    Each use case carries an omb_designation set by the agency CAIO
    (recorded as counsel-opinion-like artefact). The policy enforces
    the minimum-practices set at the PDP for rights-impacting /
    safety-impacting designations.
  legal_handoff:
    counsel_question: |
      Per use case: is this rights-impacting or safety-impacting
      under M-25-21's current definitions?
- row_id: omb-m-25-21-minimum-practices
  instrument: omb-m-25-21
  instrument_citation: "OMB M-25-21, minimum practices for rights-impacting / safety-impacting AI"
  source_version_date: "2025-04-03"
  obligation_summary: |
    Pre-deployment testing, impact assessment, risk-mitigation,
    documentation, feedback mechanism, ongoing monitoring, human
    intervention, periodic review, public reporting.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-305:08-recertification-cadence
    - mod-306:03-ciba-and-step-up-authentication
    - mod-307:03-tier-classification
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: document
      repo: governance
      ref: "programmes/omb-minimum-practices-v1.md"
    - type: pipeline
      repo: ci
      ref: "pipelines/pre-deployment-testing.yaml"
    - type: cadence
      repo: governance-council
      ref: "cadences/periodic-review-rights-impacting.md"
  evidence_streams:
    - stream: lifecycle-registry
      query: |
        entity_type == 'use_case' AND
        omb_minimum_practices_checklist.all_satisfied == true
    - stream: ci
      query: "pipeline == 'pre-deployment-testing' AND result == 'pass'"
  coverage: covered
  shared_evidence_with:
    - eu-ai-act-art-9-rms
    - eu-ai-act-art-14-4-d
    - nist-ai-rmf-manage-1-3
    - co-ai-act-6-1-3-rmp
- row_id: omb-m-25-21-halt-and-waiver
  instrument: omb-m-25-21
  instrument_citation: "OMB M-25-21, waiver / halt processes"
  source_version_date: "2025-04-03"
  obligation_summary: |
    Agency CAIO may halt a use case that fails to meet minimum
    practices; agency may waive specific requirements under defined
    circumstances with written justification.
  control_plane_surface: incident
  track_module_refs:
    - mod-306:06-kill-switch-and-deadman
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:04-containment-composition-and-dependencies
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: runbook
      repo: runbooks
      ref: "omb-halt-runbook.md"
    - type: register
      repo: governance
      ref: "registers/omb-waiver-register.yaml"
  evidence_streams:
    - stream: ssf-events
      query: "event.type IN ['agent.halt','agent.suspend'] AND reason == 'omb-halt'"
    - stream: governance
      query: "register == 'omb-waiver-register' AND status == 'active'"
  coverage: covered
  shared_evidence_with:
    - eu-ai-act-art-14-4-e
```

### Common gaps and remediation paths

- **Inventory exists in the lifecycle registry but is not submitted to OMB.** The registry has the data; the export to OMB has not run. Remediation: automate the export; alert on missed submission date.
- **Rights-impacting designation set by the engineer, not the CAIO.** The designation is agency-level governance; the engineer records the CAIO's determination. Remediation: register the CAIO's determination against each use case; flag registry entries with missing CAIO sign-off.
- **Minimum practices demonstrated once, not continuously.** Pre-deployment testing passed; ongoing monitoring is dark. Remediation: tie the minimum-practices checklist to live evidence streams; fail re-certification when the checklist drifts.
- **Halt capability exists but is not tested.** The CAIO has authority to halt; the technical path has not been drilled. Remediation: drill the halt path quarterly; emit a drill receipt; test the chain to the SSF receivers.

## OMB M-25-22 — acquisition obligations

OMB M-25-22 specifies obligations for the acquisition of AI by federal agencies. The memorandum largely composes with the vendor-attestation pack from [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) — that module authors the attestation shape M-25-22 drives. This chapter supplies the crosswalk rows that evidence the agency-side consumption of those attestations.

### Example crosswalk rows

```yaml
- row_id: omb-m-25-22-vendor-attestation-consumed
  instrument: omb-m-25-22
  instrument_citation: "OMB M-25-22, vendor acquisition information requirements"
  source_version_date: "2025-04-03"
  obligation_summary: |
    Agency obtains from vendors the information required by M-25-22
    for AI acquisition: data-handling disclosure, evaluation evidence,
    documentation, risk-management posture, incident history, SBOM,
    change-management.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-310:01-scope-and-the-procurement-legal-boundary
    - mod-310:07-vendor-attestation-templates-m-25-22
  artefact_pointers:
    - type: schema
      repo: vendor-attestation
      ref: "schemas/attestation-record-v1.schema.json"
    - type: checklist
      repo: procurement
      ref: "checklists/omb-m-25-22-vendor-acquisition.md"
  evidence_streams:
    - stream: vendor-attestation
      query: "record.pass_fail_against_tier == 'pass'"
  coverage: covered
  shared_evidence_with:
    - nist-ai-rmf-manage-3-1
- row_id: omb-m-25-22-contract-clauses
  instrument: omb-m-25-22
  instrument_citation: "OMB M-25-22, contract clauses / FAR-aligned requirements"
  source_version_date: "2025-04-03"
  obligation_summary: |
    Agency contracts incorporate the required AI-acquisition clauses
    (data handling, intellectual property, security, incident
    notification, change management, exit / data deletion).
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-310:07-vendor-attestation-templates-m-25-22
  artefact_pointers:
    - type: contract-template
      repo: procurement
      ref: "templates/ai-contract-annex-v1.md"
  evidence_streams:
    - stream: contract-register
      query: "contract.ai_clauses.version >= 'v1' AND contract.status == 'active'"
  coverage: partial
  coverage_rationale: |
    Contract-template annex exists; coverage across the active
    contract portfolio is pending the renewal cadence. Specific
    FAR clauses promulgated under M-25-22 are pending.
  gaps:
    - "Portfolio contract retrofitting on renewal"
  gap_remediation:
    - owner: role:procurement
      due: 2027-12-31
      artefact: "Contract annex applied to all tier-1 AI vendor contracts at next renewal"
  review_triggers:
    - "FAR clause promulgation under M-25-22"
    - "OMB revision to acquisition memorandum"
```

### Common gaps and remediation paths

- **Attestation pack collected pre-contract but not refreshed.** The initial attestation is in file; vendor has shipped a new version; the attestation is stale. Remediation: enforce attestation refresh cadence from [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).
- **FAR clauses pending.** Specific FAR clauses under M-25-22 have not been promulgated at the crosswalk refresh date. Remediation: the row sits at `partial` with the gap-remediation pointing to the contract-renewal cycle; refresh on FAR publication.
- **Data-deletion verification not captured.** The attestation covers data handling in operation; it does not have verification evidence on contract termination. Remediation: codify the exit evidence per attestation section 1.

## EO 14110 and M-24-10 — legacy rows

EO 14110 was revoked by EO 14179 in January 2025; OMB M-24-10 was superseded by OMB M-25-21 in April 2025. The crosswalk retains legacy rows only for continuity with artefacts first produced under the earlier memos.

<!-- needs-research: confirm the 2026-12 reading of EO 14179 and whether any sector-specific EO 14110 provisions were preserved (e.g., the AI Safety Institute Consortium charter at NIST, specific CISA directives). -->

### Example legacy row

```yaml
- row_id: omb-m-24-10-inventory-legacy
  instrument: omb-m-24-10
  instrument_status: superseded
  successor_row_id: omb-m-25-21-inventory
  instrument_citation: "OMB M-24-10, AI use case inventory (superseded)"
  source_version_date: "2024-03-28"
  obligation_summary: |
    Agency inventory shape under M-24-10. Retained for continuity
    of artefacts first submitted under this memorandum.
  control_plane_surface: lifecycle
  coverage: covered-superseded
  notes: |
    Inventory submitted under M-24-10 in 2024-09-30; refreshed under
    M-25-21 cadence from 2025-10-01. See successor row for current
    obligation.
```

The legacy row prevents loss of institutional memory on the earlier submission cycle and documents the transition.

## Threading to NIST AI RMF, SSDF, and FedRAMP

The federal overlay composes extensively with other federal frameworks the crosswalk references:

- **NIST AI RMF** ([chapter 5](05-nist-ai-rmf-and-genai-profile.md)) — the minimum-practices set under M-25-21 maps substantially onto NIST AI RMF MANAGE and MEASURE.
- **NIST SSDF (SP 800-218)** — the software-supply-chain attestation from [mod-310 ch 7 section 5](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) composes with M-25-22.
- **FedRAMP** — the FedRAMP authorisation remains the cloud-security floor; the AI-specific attestation under M-25-22 sits alongside the FedRAMP authorisation.
- **NIST SP 800-53 (Revision 5)** and the AI-specific overlay — the federal control catalogue the agency's SSP composes with.
- **CISA Secure Software Development Attestation Form** — the attestation vendors supply alongside the M-25-22 pack.

The crosswalk's `shared_evidence_with` references prevent duplicate rows across the federal stack.

## Anti-patterns

- **Running M-24-10 artefacts as current.** The memorandum is superseded; evidence produced under it is legacy. Legacy rows carry the `instrument_status: superseded` tag and point to the successor row.
- **Treating M-25-22 as "another SOC 2."** M-25-22 overlaps SOC 2 and FedRAMP but is not substituted by them; the AI-specific attestation sections (NIST AI RMF mapping, incident-history for AI-specific incidents) are not in a generic SOC 2 report.
- **Rights-impacting designation set unilaterally.** The designation is the CAIO's; the engineer records it. Setting the designation without the CAIO's sign-off is a governance gap.
- **Waivers with no end date.** Waivers under M-25-21 are specific-circumstance exceptions, not permanent exemptions. The waiver register carries an expiry per waiver.
- **Halt capability without a drill cadence.** The halt path must be exercised; the first live halt is the wrong time to debug the chain.
- **Contract annex not applied to in-flight contracts.** M-25-22 affects new contracts; without a portfolio retrofit on renewal, a large share of the agency's AI exposure remains outside the annex. The portfolio retrofit is the remediation.
- **Assuming non-federal exposure is zero.** A private-sector agent vendor with no federal customers may still be subject to M-25-22 indirectly through a subcontract. Check the contract vehicles before declaring the stack inapplicable.

## What this chapter does NOT cover

- **The specific EO 14179 executive order text and its sector-specific provisions** — counsel's / government-relations' tracking.
- **Specific agency SELC (system-lifecycle) processes** — the agency's internal process documentation.
- **FedRAMP authorisation process** — a separate specialty governed by GSA / the FedRAMP PMO.
- **Negotiation of FAR clauses** — procurement and legal's.
- **State public-sector obligations (e.g., state AI governance executive orders)** — composable with the US-state crosswalk pattern in [chapter 7](07-colorado-ai-act-and-us-state-crosswalk.md).

## Summary

- The US federal AI governance stack binds the agent-fleet deployer in federal use, federal procurement, and often by contract flow-down beyond the federal perimeter.
- The current-generation memos are OMB M-25-21 (government use, replacing M-24-10) and OMB M-25-22 (acquisition). EO 14179 superseded EO 14110 in January 2025.
- Public-sector obligations route to lifecycle (inventory, designation, minimum practices, CAIO sign-off), oversight (human intervention for rights-impacting / safety-impacting), audit (ongoing monitoring), and incident (halt / waiver).
- M-25-22 maps directly onto the [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) attestation pack; the crosswalk rows evidence consumption of the attestation.
- Legacy rows against EO 14110 and M-24-10 carry `instrument_status: superseded` and `successor_row_id` so the generational transition is honest.
- `shared_evidence_with` references the EU AI Act, GDPR, Colorado AI Act, and NIST AI RMF rows to avoid duplicate evidence programmes.
- Rights-impacting / safety-impacting designations and waiver / halt authority are agency-governance decisions (CAIO / counsel); the engineer records and enforces.

Continue to [chapter 9](09-authoring-the-crosswalk-table.md) for the composition, review, and refresh of the full crosswalk.
