# EU AI Office General-Purpose AI Code of Practice — mapping to agent-platform artefacts

> **This chapter answers:** when an agent fleet is built on top of general-purpose AI models — either in-house trained or vendor-supplied — the GPAI providers are subject to [EU AI Act Chapter V](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) obligations under Articles 51–55, and they typically demonstrate compliance via the [EU AI Office's General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice) authored under Article 56. What does that CoP ask providers to do, which of those obligations flow down into the deployer's agent-governance control plane, and how does the agent-deployer's crosswalk compose with the GPAI-provider's compliance posture?

## Why the CoP matters for an agent-deployer

The agent-deployer's organisation is almost never the GPAI provider. The GPAI provider is whoever trained the foundation model the agent calls — an OpenAI, an Anthropic, a Google, a Mistral, a Meta, or an in-house model-training function if the organisation operates one. The GPAI provider carries the [EU AI Act Chapter V](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) obligations directly.

The CoP matters for the agent-deployer for three reasons:

1. **Contract flow-down.** The deployer's contract with the GPAI provider typically flows down a share of the GPAI provider's obligations as warranties, representations, and attestations. Mapping the CoP against the vendor-attestation pack from [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) tells the deployer what to ask the provider for in writing.
2. **Deployer-share of safety obligations.** Several of the CoP safety-and-security measures are joint — the provider tests the model, the deployer tests the model-in-context (the agent). The deployer's artefact set covers the deployer's share.
3. **Systemic-risk-provider classification.** If the deployer's own fine-tuning or substantial modification promotes the deployer into GPAI-provider status under Article 25(1)(c) (the "substantial modification" clause), the deployer inherits the CoP obligations directly. The crosswalk must be ready for that classification flip.

<!-- needs-research: confirm the 2026-12 status of the GPAI Code of Practice. The initial version was prepared under Article 56 through a multi-stakeholder process led by the EU AI Office and published in July 2025, with signatory adherence throughout 2025–2026. Confirm the specific revision in force at 2026-12, the list of signatories, and any Commission implementing acts formally approving or supplementing the Code. Also confirm the related Guidelines on Article 53 (transparency), Article 54 (copyright), and Article 55 (systemic risk) that the Code operationalises. -->

## The three CoP workstreams

The Code of Practice is organised into three workstreams, each mapping to a cluster of Chapter V articles:

1. **Transparency workstream** — operationalising [Article 53](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) obligations on documentation, model-card information to downstream deployers, and the Article 53(1)(d) summary of training content.
2. **Copyright workstream** — operationalising Article 53(1)(c) on the policy to comply with Union copyright law, including a policy on training-data licensing and opt-outs under Article 4(3) of Directive 2019/790.
3. **Safety and security workstream** — operationalising Articles 55 obligations for providers of GPAI models with systemic risk: systemic-risk assessment, mitigation, serious-incident reporting, cybersecurity protection, and model-safety reporting.

<!-- needs-research: confirm the 2026-12 CoP structure. The published Code may have slightly different chapter / commitment naming than the three-workstream summary; the Commission's Article 56 approval or endorsement process may also have changed the wording. -->

The agent-deployer's crosswalk has rows against all three workstreams — the deployer does not escape the obligations by pointing to the provider; the deployer inherits a share of each.

## Transparency workstream mapping

### GPAI-provider obligation (summary)

Under Article 53 the GPAI provider must:

- Draw up and keep up to date the model's technical documentation (including training and testing information and evaluation results).
- Make available information and documentation for downstream providers (deployers) that plan to integrate the GPAI model, including capabilities and limitations.
- Publish a sufficiently detailed summary of the content used for training the model, following a template provided by the AI Office.

### Agent-deployer's share

The deployer consumes the Article-53 documentation and binds it into the lifecycle registry's use-case record. The deployer's crosswalk rows cover:

- Receiving, versioning, and surfacing the provider's model-card information in the use-case registry ([mod-305](../mod-305-agent-lifecycle-governance)).
- Composing the provider's declared capabilities and limitations with the deployer's own declared accuracy from [Article 15](02-eu-ai-act-articles-10-14-15.md).
- Tracking the training-content summary through the lifecycle so the deployer can answer end-user questions on provenance.

### Example crosswalk row

```yaml
- row_id: gpai-cop-transparency-model-card
  instrument: gpai-code-of-practice
  instrument_citation: "GPAI CoP, Transparency workstream — model documentation commitment"
  source_version_date: "2025-07-10"              # <!-- needs-research: confirm 2026-12 published version date -->
  obligation_summary: |
    GPAI providers make available model-card-shape documentation to
    downstream providers / deployers including intended use,
    capabilities and limitations, evaluation methodology, and
    training-content summary. Deployers integrate this
    documentation into the use-case record.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-305:05-technical-documentation-and-annex-iv
    - mod-310:07-vendor-attestation-templates-m-25-22
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/gpai_model_card"
    - type: ingestion
      repo: model-registry
      ref: "pipelines/import-gpai-model-card.py"
      commit: "<sha>"
  evidence_streams:
    - stream: lifecycle-registry
      query: |
        entity_type == 'use_case' AND
        gpai_model_card.version IS NOT NULL AND
        gpai_model_card.received_at <= model_in_production_at
  coverage: covered
  coverage_rationale: |
    Every registered use case cites its GPAI model with the provider's
    model-card version ID; the registry rejects use-case registration
    where the model card is missing. The vendor-attestation pack
    section 2 captures the model card as evidence under the CoP.
  review_triggers:
    - "Revision of GPAI CoP transparency workstream"
    - "AI Office template update on training-content summary"
    - "Commission guidance on Article 53 documentation"
```

### Common gaps and remediation paths

- **Model card received once, never refreshed.** Providers revise model cards; the deployer's registry holds stale information. Remediation: subscribe to the provider's model-card version feed; pipeline the import; fail use-case re-certification when the version is too stale.
- **Training-content summary is a provider PDF with no link to the use-case record.** The deployer cannot produce it on demand. Remediation: pipeline the ingestion into a durable artefact store; cite the artefact from the use-case record.
- **Model card does not match the deployed model version.** The deployer's inference endpoint resolves to a model version the model card does not describe. Remediation: pin the model version at the gateway ([mod-304](../mod-304-tool-use-and-mcp-governance)) and enforce model-card-version equality per inference.

## Copyright workstream mapping

### GPAI-provider obligation (summary)

Under Article 53(1)(c) the GPAI provider must put in place a policy to comply with Union law on copyright and related rights, in particular to identify and comply with reservations of rights expressed pursuant to Article 4(3) of [Directive (EU) 2019/790](https://eur-lex.europa.eu/eli/dir/2019/790/oj) on copyright in the Digital Single Market (the text-and-data-mining exception).

### Agent-deployer's share

The deployer's share is thinner than the transparency workstream — the deployer does not re-train the model and therefore does not do text-and-data mining — but the deployer must:

- Record the provider's copyright policy as evidence on file (attestation section 1 / 2 from [mod-310](../mod-310-vendor-landscape-and-build-vs-buy)).
- If the deployer fine-tunes, apply the copyright policy to the fine-tuning data (which routes to [chapter 2's Article 10 row](02-eu-ai-act-articles-10-14-15.md#article-10--data-and-data-governance)).
- If the agent generates output that reproduces copyrighted material, surface the provenance in the action receipt ([mod-308](../mod-308-audit-attribution-and-action-receipts)) so the deployer can address a rights-holder complaint.

### Example crosswalk row

```yaml
- row_id: gpai-cop-copyright-policy-evidence
  instrument: gpai-code-of-practice
  instrument_citation: "GPAI CoP, Copyright workstream — policy commitment"
  source_version_date: "2025-07-10"
  obligation_summary: |
    Providers put in place a copyright-compliance policy including
    identification of Article 4(3) opt-outs. Deployers record the
    provider's policy as evidence and apply it to fine-tuning data
    if applicable.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-310:07-vendor-attestation-templates-m-25-22
  artefact_pointers:
    - type: attestation
      repo: vendor-attestation
      ref: "records/gpai-provider-<name>-copyright-policy.yaml"
  evidence_streams:
    - stream: vendor-attestation
      query: "section == 1 AND claim == 'copyright-policy' AND score >= 2"
  coverage: covered
  review_triggers:
    - "Revision of GPAI CoP copyright workstream"
    - "CJEU rulings on Article 4(3) opt-outs"
    - "Commission guidance on copyright compliance for GPAI"
```

### Common gaps and remediation paths

- **Vendor attestation silent on copyright.** The organisation's vendor-attestation template does not request the copyright-compliance evidence. Remediation: update [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) section 1 to request it; back-fill existing vendor attestations.
- **Agent-generated output reproduces copyrighted material with no provenance.** The deployer has no evidence to respond to a rights-holder complaint. Remediation: add generation-provenance to the action-receipt schema; sample outputs for substantial-similarity signals; route detected cases to the incident taxonomy.

## Safety and security workstream mapping — the systemic-risk slice

The safety-and-security workstream of the CoP operationalises [Article 55](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) obligations that apply to providers of **GPAI models with systemic risk** — the subset of GPAI models above the compute threshold or otherwise designated. The obligations include:

- Perform systemic-risk assessment and mitigation.
- Document and publish a safety and security framework.
- Report serious incidents (and corrective measures) to the AI Office.
- Ensure an adequate level of cybersecurity protection for the model and its physical infrastructure.
- Report sufficient information on model-safety evaluations.

<!-- needs-research: confirm the 2026-12 CoP safety-and-security commitments and their specific numbering. The published Code uses a commitment-level numbering (e.g., "Commitment 1.1") that should be reproduced accurately. -->

### Agent-deployer's share

For a deployer who is *not* a systemic-risk GPAI provider, the safety-and-security workstream mostly flows down as vendor-attestation requirements and as joint-signal commitments:

- Receive and store the provider's safety and security framework as attestation evidence.
- Participate in the provider's serious-incident reporting process — specifically, when the deployer's agent surfaces a serious-incident class the provider needs to know about (prompt-injection pattern successful against the model, novel jailbreak, exfiltration via the agent's tool chain). The reporting signal flows provider-ward via the vendor's incident channel.
- Compose the Article-55 cybersecurity requirement with the deployer's own identity / authorisation / tool-fence cybersecurity from [chapter 2](02-eu-ai-act-articles-10-14-15.md).

For a deployer whose own fine-tuning or substantial modification promotes the deployer to GPAI-provider status under Article 25(1)(c), the deployer **inherits the CoP directly**. The crosswalk rows then flip from "attestation received from provider" to "deployer produces the artefact itself."

### Example crosswalk rows

```yaml
- row_id: gpai-cop-safety-framework-attested
  instrument: gpai-code-of-practice
  instrument_citation: "GPAI CoP, Safety and security workstream — framework commitment"
  source_version_date: "2025-07-10"
  obligation_summary: |
    Providers of GPAI models with systemic risk document a safety and
    security framework and make it available to downstream parties
    including deployers. Deployers maintain the framework as evidence
    and align their own control plane with its assumptions.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-310:07-vendor-attestation-templates-m-25-22
    - mod-307:03-tier-classification
  artefact_pointers:
    - type: attestation
      repo: vendor-attestation
      ref: "records/gpai-provider-<name>-safety-framework.pdf"
    - type: lifecycle
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/gpai_safety_framework"
  evidence_streams:
    - stream: vendor-attestation
      query: "section == 2 AND claim == 'safety-security-framework' AND score >= 2"
  coverage: covered
  review_triggers:
    - "Revision of GPAI CoP safety-and-security workstream"
    - "Provider publishes revised safety framework"
    - "AI Office opens serious-incident investigation touching the provider"
- row_id: gpai-cop-serious-incident-upchain-reporting
  instrument: gpai-code-of-practice
  instrument_citation: "GPAI CoP, Safety and security workstream — serious-incident commitment"
  source_version_date: "2025-07-10"
  obligation_summary: |
    Providers report serious incidents involving their GPAI model to
    the AI Office, including corrective measures and any information
    on the mitigations taken. Deployers surface agent-level incidents
    affecting the model to the provider on an agreed timeline so the
    provider's reporting chain is complete.
  control_plane_surface: incident
  track_module_refs:
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:06-post-mortem-and-cap-back-feed
    - mod-309:07-regulator-package-article-73-and-owasp-taxonomy
  artefact_pointers:
    - type: template
      repo: incident-response
      ref: "templates/gpai-provider-upchain-report-v1.yaml"
    - type: runbook
      repo: runbooks
      ref: "gpai-provider-notification-runbook.md"
  evidence_streams:
    - stream: incident-log
      query: |
        event_type == 'gpai-provider-notification' AND
        classification IN ['novel-jailbreak','model-extraction','systemic-risk-indicator']
  coverage: partial
  coverage_rationale: |
    Agent-level incident taxonomy covers novel-jailbreak and
    model-extraction as triage classes. The up-chain notification
    runbook exists but the specific SLA with each provider depends
    on contract; several contracts are pending renewal.
  gaps:
    - "Up-chain notification SLA for GPAI provider X pending contract renewal"
  gap_remediation:
    - owner: role:ai-agent-governance-engineer
      due: 2027-03-31
      artefact: "Up-chain SLA negotiated by procurement + legal, flow-down signed by vendor"
  review_triggers:
    - "Revision of GPAI CoP serious-incident workstream"
    - "Provider renews contract with revised up-chain SLA"
```

### Common gaps and remediation paths

- **Safety framework received as PDF, never reviewed.** The deployer has a PDF on file but has not integrated its assumptions into the deployer's own control plane. Remediation: translate the provider's framework claims into deployer-side checks (e.g., provider claims the model refuses to generate code for specific CBRN categories → deployer samples agent outputs for the same categories and alerts on drift).
- **No up-chain notification path.** When the deployer's agent surfaces a novel jailbreak against the provider's model, nothing flows to the provider. Remediation: establish the provider's incident contact; register the contact in the runbook; test the path.
- **Deployer fine-tunes past the "substantial modification" threshold without re-classifying.** The deployer may be a GPAI provider itself and not know. Remediation: register fine-tuning events in the lifecycle registry; route substantial-modification determinations to counsel.

## When the deployer becomes a GPAI provider

Article 25(1)(c) of the EU AI Act allows a deployer to become a GPAI provider through "substantial modification" of a GPAI model. The practical triggers are domain-specific; counsel determines classification. The crosswalk must be ready for the flip:

- Every GPAI-CoP row has a `deployer_is_gpai_provider: bool` modifier. When flipped, the row's artefact pointers shift from "attestation from vendor" to "deployer-produced artefact."
- The deployer's technical documentation under Article 53 becomes the deployer's responsibility. The lifecycle registry's `gpai_model_card` entry is now produced by the deployer, not consumed.
- The deployer's safety-and-security workstream commitments (if systemic risk applies) become deployer-produced artefacts. The deployer joins the CoP signatory process — a counsel-and-government-relations-driven decision.

<!-- needs-research: confirm the 2026-12 Commission guidance on Article 25(1)(c) "substantial modification." The guidance is particularly relevant for organisations doing non-trivial fine-tuning. -->

### Example crosswalk row for the flip condition

```yaml
- row_id: gpai-cop-deployer-flip-check
  instrument: gpai-code-of-practice
  instrument_citation: "EU AI Act, Article 25(1)(c) — substantial modification"
  source_version_date: "2024-07-12"
  obligation_summary: |
    When a deployer performs a substantial modification of a GPAI
    model, the deployer may become a provider in respect of the
    modified model and inherits the CoP obligations.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-305:08-recertification-cadence
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/fine_tuning"
    - type: policy
      repo: policy-bundles
      ref: "bundles/substantial-modification-flag.rego"
  evidence_streams:
    - stream: lifecycle-registry
      query: |
        entity_type == 'use_case' AND
        fine_tuning.substantial_modification_flag == 'flagged_for_legal_review'
  coverage: covered
  coverage_rationale: |
    Every fine-tuning event registered in the lifecycle registry is
    scored against a substantial-modification trigger (compute,
    parameter change, dataset novelty). Flagged events route to
    counsel; counsel's determination is written back as the
    gpai_provider_status on the use case.
  legal_handoff:
    counsel_question: |
      Does this fine-tuning event constitute a substantial modification
      that promotes us to GPAI-provider status in respect of the
      modified model?
```

## Threading to the EU AI Act and to vendor attestation

The GPAI CoP crosswalk rows thread with:

- **EU AI Act Articles 51–55** (GPAI-provider obligations) — the CoP is the Article-56 instrument providers use to demonstrate compliance; the Act is the underlying obligation.
- **EU AI Act Article 25** (provider / deployer classification) — the classification that determines who holds which obligations.
- **Vendor attestation** ([mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md)) — most CoP commitments flow down into the attestation pack sections 2 (evaluation evidence) and 4 (incident disclosure).
- **Agent incident response** ([mod-309 ch 7](../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md)) — the up-chain notification to GPAI providers composes with the Article-73 projection.

## Anti-patterns

- **Treating the CoP as "the vendor's problem."** The deployer inherits a share of each commitment as an evidence-collection and process-alignment obligation.
- **No deployer-side check against the provider's safety framework.** The deployer has the PDF but has not translated it into deployer-side signals. The provider's claims are nothing the deployer can verify or defend without local checks.
- **Fine-tuning without lifecycle registration.** The deployer fine-tunes production models without a lifecycle event; the deployer cannot tell when the substantial-modification threshold is crossed. Every fine-tuning event registers.
- **No up-chain notification path.** The deployer's agent-level incident response has no way to tell the GPAI provider about a novel exploit. The provider's CoP depends on downstream signal; the deployer has an obligation to supply it through contract.
- **CoP compliance claim without signatory status.** If the deployer is not a signatory to the CoP (rare — mostly only GPAI providers sign), the deployer cannot claim "CoP-compliant" in the deployer's own right. The deployer's claim is "our GPAI providers are CoP signatories and we hold their evidence."
- **Static copyright-policy evidence.** Policies change; the deployer's evidence pack ages. Set a refresh trigger on provider policy changes.

## What this chapter does NOT cover

- **The determination of GPAI-provider status for the deployer** — counsel's.
- **The direct signatory process for the CoP** — government-relations / counsel's.
- **The EU AI Act Articles 51–55 provider-level obligations when the deployer is not a GPAI provider** — the direct obligation lives with the provider; the deployer sees them as attestation flow-downs here.
- **The NIST AI RMF crosswalk** — [chapter 5](05-nist-ai-rmf-and-genai-profile.md).
- **The crosswalk composition process** — [chapter 9](09-authoring-the-crosswalk-table.md).

## Summary

- The GPAI CoP is the Article-56 instrument GPAI providers use to demonstrate compliance with EU AI Act Articles 51–55; agent-deployers inherit a share of each workstream as evidence and process-alignment obligations.
- **Transparency workstream** → model-card ingestion into the lifecycle registry; model-version pinning at the gateway.
- **Copyright workstream** → vendor-attestation evidence; fine-tuning data treatment; action-receipt provenance for generated content.
- **Safety and security workstream** → safety-framework attestation evidence; up-chain serious-incident notification to the provider; substantial-modification flag for deployer-to-provider status flip.
- A deployer who substantially modifies a GPAI model may become a provider themselves under Article 25(1)(c); the crosswalk includes the flip-check row and routes determinations to counsel.
- Most CoP commitments compose with [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) (attestation) and [mod-309 ch 7](../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md) (incident regulator package).

Continue to [chapter 5](05-nist-ai-rmf-and-genai-profile.md) for the NIST AI RMF 1.0 and GenAI Profile MEASURE / MANAGE crosswalk.
