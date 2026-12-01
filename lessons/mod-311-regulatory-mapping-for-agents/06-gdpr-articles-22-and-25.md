# GDPR Articles 22 and 25 — automated individual decision-making and data protection by design

> **This chapter answers:** when the agent fleet processes personal data of EU residents — which is nearly inevitable at any consumer-facing deployment — [GDPR](https://gdpr-info.eu/) attaches two obligations that the agent architect cannot push onto a DPO after the fact. Article 22 constrains automated individual decision-making, and Article 25 requires data protection by design and by default. What does each mean in agent-fleet engineering terms, which control-plane surfaces do they bind to, and where is the boundary to the DPO?

## Why these two GDPR articles first

GDPR is a dense regulation and the full article count (99 articles plus recitals) is well beyond what a crosswalk chapter can cover without becoming a privacy primer. Two articles stand out for agent-fleet engineering:

- **Article 22 — Automated individual decision-making, including profiling** — the only GDPR article that is *specifically* about automated decisions, and the one that most directly constrains agent product design when decisions are made about data subjects.
- **Article 25 — Data protection by design and by default** — the article that pulls privacy into the architecture rather than letting it be a wrapper around a system already built.

Several other GDPR articles are load-bearing on the agent fleet and are referenced from this chapter but not re-enumerated:

- **Article 5** — principles (lawfulness, fairness, transparency, purpose limitation, data minimisation, accuracy, storage limitation, integrity and confidentiality, accountability).
- **Article 6** — lawfulness of processing (legal bases).
- **Article 7** — conditions for consent.
- **Article 13 / 14** — information to be provided to the data subject.
- **Article 15–21** — data-subject rights (access, rectification, erasure, restriction, portability, objection).
- **Article 24** — responsibility of the controller.
- **Article 28** — processor obligations and data-processing agreements.
- **Article 30** — records of processing activities.
- **Article 32** — security of processing.
- **Article 33 / 34** — personal-data-breach notification.
- **Article 35** — data protection impact assessment (DPIA).

The crosswalk includes rows for the full set the organisation is subject to; this chapter develops Articles 22 and 25 in depth because they are where the agent-engineering decisions attach.

<!-- needs-research: confirm the 2026-12 reading of [GDPR Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj) including any EDPB guidelines that materially interpret Articles 22 and 25 for AI systems. The EDPB has issued several opinions touching AI through 2024–2026; confirm their status. -->

## Article 22 — Automated individual decision-making

### The obligation (summary)

Article 22(1): The data subject shall have the right not to be subject to a **decision based solely on automated processing, including profiling**, which produces **legal effects concerning him or her** or **similarly significantly affects** him or her.

Article 22(2) names three exceptions — processing (a) necessary for a contract between the data subject and controller, (b) authorised by Union or Member State law, or (c) based on the data subject's explicit consent.

Article 22(3): In cases (a) and (c), the controller shall implement **suitable measures to safeguard the data subject's rights**, at least the right to **obtain human intervention**, to **express his or her point of view**, and to **contest the decision**.

Article 22(4): Decisions referred to in paragraph 2 shall not be based on special categories of personal data (Article 9), unless specific conditions are met.

The practical questions an agent architect faces:

- Is the agent's output a "decision"?
- Is the decision "based solely" on automated processing, or does human review break the "solely" criterion?
- Does the decision produce "legal or similarly significant effects"?
- If Article 22 applies, what are the "suitable measures" in engineering terms?

<!-- needs-research: confirm the 2026-12 EDPB guidance on Article 22 as applied to generative-AI agent systems; the EDPB has evolved its interpretation of "solely automated" through the 2020–2026 period. -->

### Routing to control-plane surfaces

Article 22 routes to **oversight (surface 5)** (the human-intervention right), **authorization (surface 2)** (the policy enforcement of the Article 22 regime), **audit (surface 6)** (the evidence that Article 22 was honoured per decision), and **lifecycle (surface 4)** (the classification of a use case as Article-22-triggering).

- **Oversight (surface 5):** CIBA, step-up, consent-receipt, and human-intervention substrate from [mod-306](../mod-306-human-in-the-loop-and-delegation). The human-intervention right is the oversight primitive specialised for the data subject's own request.
- **Authorization (surface 2):** The PDP enforces the Article-22 regime — tier-1 / tier-2 actions are routed through the oversight gate; decisions with "legal or similarly significant effects" cannot be completed solely by the agent for data subjects who have not given explicit consent.
- **Audit (surface 6):** Every affected decision emits a receipt with the Article-22 handling classification and the oversight outcome; the data subject's exercise of the human-intervention right is recorded.
- **Lifecycle (surface 4):** The use-case registry carries the Article-22 classification per use case (not-applicable / applies-with-exception-6a / applies-with-exception-6c / applies-without-exception); the classification is a counsel determination recorded against the use-case entity.

### Example crosswalk rows

Article 22 produces multiple rows: the base right not to be subject, the three exceptions, the suitable-measures requirement, and the special-category constraint.

```yaml
- row_id: gdpr-art-22-1-base-right
  instrument: gdpr
  instrument_citation: "Regulation (EU) 2016/679, Article 22(1)"
  source_version_date: "2016-05-04"
  obligation_summary: |
    Data subjects have the right not to be subject to a decision based
    solely on automated processing, including profiling, which produces
    legal effects or similarly significantly affects them.
  control_plane_surface: authorization
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-307:03-tier-classification
    - mod-303:05-step-up-and-conditional-authorisation
  artefact_pointers:
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/gdpr-article-22.rego"
      commit: "<sha>"
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/gdpr_art22_classification"
  evidence_streams:
    - stream: policy-decision-log
      query: |
        policy_id == 'gdpr-article-22' AND
        decision IN ['deny','escalate','consent-check-required']
    - stream: lifecycle-registry
      query: "entity_type == 'use_case' AND gdpr_art22_classification IS NOT NULL"
  coverage: covered
  coverage_rationale: |
    Every registered use case carries a gdpr_art22_classification set by
    counsel. Use cases flagged 'applies-without-exception' are refused
    at the PDP for solely-automated paths; the oversight gate is
    required for completion. See exercise-04 for the exception-classification
    worked examples.
  legal_handoff:
    counsel_question: |
      Per use case: is this a decision with 'legal or similarly
      significant effects' under Article 22(1)?
    counsel_opinion_ref: null
  review_triggers:
    - "EDPB guideline revision on Article 22"
    - "CJEU rulings interpreting 'solely automated'"
    - "New use case registration in the lifecycle registry"
- row_id: gdpr-art-22-3-suitable-measures
  instrument: gdpr
  instrument_citation: "Regulation (EU) 2016/679, Article 22(3)"
  source_version_date: "2016-05-04"
  obligation_summary: |
    Where Article 22(2)(a) or 22(2)(c) applies, the controller shall
    implement suitable measures to safeguard the data subject's rights
    and freedoms and legitimate interests, at least the right to obtain
    human intervention, to express the data subject's point of view,
    and to contest the decision.
  control_plane_surface: oversight
  track_module_refs:
    - mod-306:03-ciba-and-step-up-authentication
    - mod-306:04-override-and-reversal-receipts
    - mod-306:07-contestation-and-human-intervention-path
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: ui-path
      repo: data-subject-portal
      ref: "src/components/HumanInterventionRequest.tsx"
    - type: api-contract
      repo: data-subject-portal
      ref: "openapi/human-intervention.yaml"
    - type: runbook
      repo: runbooks
      ref: "article-22-intervention-runbook.md"
  evidence_streams:
    - stream: audit-log
      query: |
        event_type == 'human-intervention-request' OR
        event_type == 'contestation-request'
    - stream: ui-telemetry
      query: "contestation_path.reachable == true"
  coverage: covered
  coverage_rationale: |
    The data-subject portal exposes human-intervention and contestation
    paths. The policy bundle rejects any Article-22-scoped decision
    without an emitted intervention-reachable receipt. Response SLAs
    are tracked per mod-306 ch 7.
  review_triggers:
    - "EDPB guidance on suitable measures"
    - "National DPA guidance on contestation path"
- row_id: gdpr-art-22-4-special-category
  instrument: gdpr
  instrument_citation: "Regulation (EU) 2016/679, Article 22(4)"
  source_version_date: "2016-05-04"
  obligation_summary: |
    Decisions under Article 22(2) shall not be based on special
    categories of personal data (Article 9), unless point (a) or (g)
    of Article 9(2) applies and suitable measures are in place.
  control_plane_surface: authorization
  track_module_refs:
    - mod-303:04-policy-bundles-and-decision-logs
    - mod-304:03-enterprise-mcp-server-registry
    - mod-305:07-data-source-registration
  artefact_pointers:
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/special-category-ban.rego"
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/data-source-v1.schema.json#/properties/contains_special_category"
  evidence_streams:
    - stream: policy-decision-log
      query: |
        policy_id == 'special-category-ban' AND decision == 'deny'
    - stream: audit-log
      query: |
        event_type == action-receipt AND
        payload.data_sources[].contains_special_category == true AND
        payload.gdpr_art22_classification != 'not-applicable'
  coverage: covered
  coverage_rationale: |
    Data sources containing special-category personal data are flagged
    at registration; the special-category-ban policy rejects any
    Article-22-scoped action consuming those sources unless the
    use case is registered under Article 9(2)(a) or (g) with counsel's
    determination.
```

### Common gaps and remediation paths

- **"Human in the loop" that does not meet the "solely" standard.** A human who rubber-stamps every decision with no meaningful review does not break the "solely automated" characterisation. Remediation: the oversight gate requires *meaningful* review — reason-code capture on approval, sampling of approvals for quality, rotation of reviewers. EDPB guidance emphasises meaningfulness; a receipt showing "approved in 0.3 s with no reason" is a problem.
- **No contestation path.** The data subject cannot contest a decision; Article 22(3) is unmet. Remediation: wire the data-subject-portal contestation UI; emit intervention receipts; measure response-SLA compliance.
- **Special-category data in agent context without tracking.** The RAG corpus includes medical or biometric data without the `contains_special_category` flag. Remediation: run a data-category audit; back-fill the flag; enforce at the policy ban.
- **Use case classified as "not-applicable" without a counsel memo.** The engineer classified a use case out of Article 22 scope; the classification is engineering-side; counsel's memo is missing. Remediation: route to counsel; store the memo as evidence; re-classify if needed.

## Article 25 — Data protection by design and by default

### The obligation (summary)

Article 25(1): The controller shall, taking into account the state of the art, the cost of implementation, and the nature, scope, context and purposes of processing as well as the risks of varying likelihood and severity for rights and freedoms of natural persons posed by the processing, both at the time of the determination of the means for processing and at the time of the processing itself, **implement appropriate technical and organisational measures** which are designed to implement data-protection principles, such as data minimisation, in an effective manner, and to integrate the necessary safeguards into the processing.

Article 25(2): The controller shall implement appropriate technical and organisational measures for ensuring that, by default, only personal data which are necessary for each specific purpose of the processing are processed. That obligation applies to the amount of personal data collected, the extent of their processing, the period of their storage, and their accessibility.

The practical questions an agent architect faces:

- What data does the agent *actually need* for the purpose, and what does the current system collect / retain / expose beyond that?
- Where in the architecture are the data-minimisation enforcement points?
- How is purpose binding enforced at the authorisation layer so a tool / agent / downstream service cannot use the data outside its lawful purpose?
- How is retention enforced on action-receipts, agent memory, and tool-returned data?

### Routing to control-plane surfaces

Article 25 is the most architecturally pervasive GDPR article; it touches **identity (surface 1)** (purpose-binding on tokens), **authorization (surface 2)** (purpose-binding at the PDP), **tool use (surface 3)** (purpose-binding on tool access), **lifecycle (surface 4)** (retention schedules declared in the registry), **oversight (surface 5)** (consent-receipt binding), and **audit (surface 6)** (per-action purpose declaration and data-minimisation enforcement).

- **Identity (surface 1):** The agent's token carries a `purpose` claim under the [mod-302 ch 5 JWT claim profile](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md). The purpose is bound to the lawful basis under Article 6 and is enforced at every downstream check.
- **Authorization (surface 2):** The PDP enforces purpose-binding — an action is denied when the agent's token purpose does not match the data-source purpose or the tool's declared purpose. Data minimisation is a PDP input: fields beyond those the purpose justifies are masked or denied.
- **Tool use (surface 3):** Tools declare a purpose and a data-minimisation schema in the registry ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)); the gateway denies calls whose payload includes fields beyond the purpose.
- **Lifecycle (surface 4):** The use-case registry carries the retention schedule per data category; the retention schedule is enforced by scheduled jobs that purge expired data.
- **Oversight (surface 5):** Consent receipts record the purpose the data subject consented to; the purpose is bound into subsequent authorisation checks ([mod-306 ch 5](../mod-306-human-in-the-loop-and-delegation/05-consent-receipt-emission.md)).
- **Audit (surface 6):** Every action receipt carries the purpose, the data categories touched, the data minimisation applied; the retention of the receipt itself is subject to the retention schedule.

### Example crosswalk rows

```yaml
- row_id: gdpr-art-25-1-purpose-binding
  instrument: gdpr
  instrument_citation: "Regulation (EU) 2016/679, Article 25(1)"
  source_version_date: "2016-05-04"
  obligation_summary: |
    The controller implements appropriate technical and organisational
    measures designed to implement data-protection principles such as
    purpose limitation and data minimisation in an effective manner.
    For agents, purpose is bound end-to-end from the agent token
    through the PDP and the tool-call authorisation to the data source.
  control_plane_surface: authorization
  track_module_refs:
    - mod-302:05-jwt-claim-profile-for-agent-fingerprint-and-delegation
    - mod-303:03-attribute-based-access-control-for-agents
    - mod-303:04-policy-bundles-and-decision-logs
    - mod-304:03-enterprise-mcp-server-registry
  artefact_pointers:
    - type: claim-profile
      repo: agent-identity
      ref: "specs/jwt-claim-profile.md#/claims/purpose"
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/purpose-binding.rego"
    - type: schema
      repo: mcp-registry
      ref: "schemas/tool-manifest-v1.schema.json#/properties/declared_purposes"
  evidence_streams:
    - stream: policy-decision-log
      query: |
        policy_id == 'purpose-binding' AND decision IN ['deny','mask']
    - stream: audit-log
      query: |
        event_type == action-receipt AND
        payload.token_purpose IS NOT NULL AND
        payload.token_purpose IN payload.tool.declared_purposes
  coverage: covered
  coverage_rationale: |
    Agent tokens carry a `purpose` claim; the PDP rejects actions
    where the token purpose is not in the tool's declared_purposes
    list. The data-source registration also carries declared_purposes
    and the policy enforces the join.
  review_triggers:
    - "EDPB guidance on purpose limitation in AI systems"
    - "Expansion of lawful bases in the use case registry"
- row_id: gdpr-art-25-1-data-minimisation
  instrument: gdpr
  instrument_citation: "Regulation (EU) 2016/679, Article 25(1)"
  source_version_date: "2016-05-04"
  obligation_summary: |
    Data-minimisation is implemented in an effective manner such that
    data collected and processed are limited to what is necessary for
    the purpose.
  control_plane_surface: tool-use
  track_module_refs:
    - mod-303:04-policy-bundles-and-decision-logs
    - mod-304:03-enterprise-mcp-server-registry
    - mod-304:05-mcp-tool-call-authorization-contract
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/data-minimisation.rego"
    - type: schema
      repo: mcp-registry
      ref: "schemas/tool-manifest-v1.schema.json#/properties/minimal_fields_per_purpose"
  evidence_streams:
    - stream: policy-decision-log
      query: |
        policy_id == 'data-minimisation' AND decision IN ['mask','deny']
    - stream: audit-log
      query: |
        event_type == action-receipt AND
        payload.data_minimisation.fields_masked IS NOT NULL
  coverage: covered
  coverage_rationale: |
    Tool manifests declare minimal_fields_per_purpose; the PDP masks
    fields not in the minimal set before the tool call is forwarded.
    The receipt records the masked fields for audit.
- row_id: gdpr-art-25-2-by-default
  instrument: gdpr
  instrument_citation: "Regulation (EU) 2016/679, Article 25(2)"
  source_version_date: "2016-05-04"
  obligation_summary: |
    By default, only personal data necessary for each specific purpose
    are processed. The default applies to the amount of data collected,
    the extent of processing, the storage period, and accessibility.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:07-data-source-registration
    - mod-305:09-retention-schedules
    - mod-308:03-immutable-audit-logs
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/data-source-v1.schema.json#/properties/retention_days"
    - type: job
      repo: data-ops
      ref: "jobs/retention-purge.py"
  evidence_streams:
    - stream: lifecycle-registry
      query: "entity_type == 'data_source' AND retention_days IS NOT NULL"
    - stream: retention-jobs
      query: "job == 'retention-purge' AND status == 'complete' BY day"
  coverage: covered
  coverage_rationale: |
    Every data source carries a retention_days value; the retention-
    purge job runs daily and emits a receipt. Receipts themselves are
    subject to a retention schedule proportionate to the regulatory
    retention floor (e.g., six years under mod-308 ch 3 for Article
    15 record-keeping).
  review_triggers:
    - "EDPB guidance on storage-limitation defaults"
    - "National DPA guidance on retention in AI systems"
```

### Common gaps and remediation paths

- **Purpose binding exists at the API, not at the PDP.** The agent's API accepts a `purpose` parameter; the PDP does not enforce. Remediation: shift purpose to the JWT claim; enforce at PDP.
- **Tool manifests do not declare minimal fields.** Tools return / accept more than the purpose requires. Remediation: extend the tool manifest schema; back-fill tool registrations; enforce at gateway.
- **Retention policy exists on paper; no purge job.** Policy says 90 days; the data persists forever. Remediation: implement the purge job; emit per-run receipts; alert on missed runs.
- **Action-receipt retention exceeds data-source retention.** The data source expires in 90 days but the receipt (which may contain quotes of the data) is retained for seven years. Remediation: separate PII-containing receipt fields from PII-free fields; apply retention per-field or hash sensitive content; counsel reviews the retention classification.
- **Consent receipt purpose and token purpose drift.** The data subject consented to purpose X; the agent's token later carries purpose Y. Remediation: bind the token purpose to the consent-receipt purpose at issuance; fail issuance on mismatch.

## The agent-specific DPIA addendum

[Article 35](https://gdpr-info.eu/art-35-gdpr/) requires a data protection impact assessment (DPIA) where processing is likely to result in a high risk. For an agent fleet, the DPIA almost always applies. The DPO owns the DPIA sign-off; this role supplies an **agent-specific addendum** to the DPIA with:

- The list of agent entities covered by the DPIA scope (names from the lifecycle registry).
- Per-use-case declared accuracy, tier classification, Article-22 classification.
- The policy bundle commit, the tool-registry commit, the receipt-schema commit active at DPIA time.
- The Article-22 contestation path demonstration.
- The oversight substrate demonstration (CIBA, step-up, consent receipts).
- The incident taxonomy and the Article-73 reporting commitment.
- The vendor-attestation summary for every runtime-path vendor ([mod-310](../mod-310-vendor-landscape-and-build-vs-buy)).

The addendum is a signed artefact in the crosswalk record's `legal_handoff` set; the DPO's DPIA conclusion is a separate record this role does not author.

```yaml
- row_id: gdpr-art-35-agent-dpia-addendum
  instrument: gdpr
  instrument_citation: "Regulation (EU) 2016/679, Article 35"
  source_version_date: "2016-05-04"
  obligation_summary: |
    Controller carries out a data-protection impact assessment where
    processing is likely to result in high risk; AI / agent fleets
    typically require a DPIA. Engineer supplies the agent-specific
    addendum to the DPIA on which the DPO's sign-off relies.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-305:05-technical-documentation-and-annex-iv
    - mod-312:04-governance-council-cadence
  artefact_pointers:
    - type: template
      repo: governance
      ref: "templates/agent-dpia-addendum-v1.md"
  legal_handoff:
    counsel_question: |
      Is a new DPIA required for this use case, or does the
      existing DPIA cover? What is the Article 36 prior-consultation
      exposure?
```

## Threading to GDPR beyond Articles 22 and 25

The crosswalk includes rows for the broader GDPR articles the agent fleet is subject to. Highlights:

- **Article 6 (lawful basis)** → identity surface (lawful basis as a JWT claim), lifecycle (use-case registration).
- **Article 7 (conditions for consent)** → oversight (consent receipts from [mod-306 ch 5](../mod-306-human-in-the-loop-and-delegation/05-consent-receipt-emission.md)).
- **Article 13 / 14 (information to data subjects)** → oversight (UX disclosure) — composes with [EU AI Act Article 50(1)](03-eu-ai-act-articles-50-72-73.md#article-50--transparency-obligations).
- **Article 15–21 (data-subject rights)** → oversight (data-subject portal), audit (receipt lookup by data-subject-ID), lifecycle (right-to-erasure propagation to agent memory).
- **Article 28 (processor / DPA)** → vendor attestation section 1 ([mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md)).
- **Article 30 (records of processing)** → audit (the action-receipt stream is a de-facto Article-30 record for the agent slice).
- **Article 32 (security of processing)** → identity, authorization, incident surfaces.
- **Article 33 (breach notification)** → incident surface — composes with [EU AI Act Article 73](03-eu-ai-act-articles-50-72-73.md#article-73--serious-incident-reporting). The cross-reporting row in the Article-73 chapter cites this row.

## Anti-patterns

- **"Human oversight means Article 22 does not apply."** EDPB has consistently held that superficial human review does not rescue a solely-automated decision. The oversight substrate must enable meaningful human intervention; the receipt records the meaningfulness.
- **Data minimisation as a UI form.** Minimisation is enforced at the PDP and the tool gateway; a UI that lets the user submit anything is not minimisation.
- **Purpose binding declared in docs, not in tokens.** Purpose written in a wiki is not a technical measure; purpose carried in the token and enforced at the PDP is.
- **Retention policy per-datastore but not per-field.** Receipts may contain PII sub-fields with different retention requirements than non-PII fields. Design the receipt schema and retention jobs to respect per-field retention.
- **DPIA as a one-off document.** DPIAs refresh on material changes to processing; the addendum refreshes on the same cadence as the crosswalk. Material changes (new use case, new tier, new data source) trigger an addendum update.
- **GDPR rows entirely outside the EU AI Act rows.** The two regulations share evidence streams (consent receipts, oversight receipts, action receipts). Use `shared_evidence_with` on the GDPR rows that overlap with EU AI Act rows.
- **Engineer determines Article 22 "legal or similarly significant" scope.** This is counsel's determination; the engineer surfaces the facts. The Article-22 classification per use case is counsel's and is recorded as a counsel-opinion artefact against the use-case entity.

## What this chapter does NOT cover

- **The legal determination of controller / processor status** — counsel's.
- **The DPIA sign-off** — the DPO's.
- **The Article 36 prior-consultation decision** — counsel's with the DPO.
- **The classification of a specific use case under Article 22(1)** — counsel's.
- **The Colorado AI Act parallel provisions** — [chapter 7](07-colorado-ai-act-and-us-state-crosswalk.md).
- **Breach-notification cross-reporting with EU AI Act Article 73** — the row-level cross-reference lives in [chapter 3](03-eu-ai-act-articles-50-72-73.md#article-73--serious-incident-reporting).

## Summary

- **Article 22** routes to authorization (policy that enforces the Article-22 regime), oversight (human intervention and contestation substrate), audit (per-decision receipts), and lifecycle (per-use-case Article-22 classification by counsel).
- **Article 25** is architecturally pervasive — identity (purpose claim), authorization (purpose binding + minimisation), tool use (tool manifest minimal fields), lifecycle (retention schedules), oversight (consent-purpose binding), audit (per-action purpose + minimisation evidence).
- The agent-specific DPIA addendum is a signed artefact the DPO's Article-35 sign-off relies on; this role supplies the addendum, not the sign-off.
- GDPR rows share evidence streams with EU AI Act rows; `shared_evidence_with` references prevent duplication.
- Article 33 breach-notification cross-reports with EU AI Act Article 73 at the incident record.
- Determinations of controller / processor status, Article-22 scope, DPIA scope, and lawful basis are counsel's; the engineer supplies the technical facts and the artefact pointers.

Continue to [chapter 7](07-colorado-ai-act-and-us-state-crosswalk.md) for the Colorado AI Act and the broader US-state crosswalk pattern.
