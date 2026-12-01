# The regulator package — EU AI Act Article 73 and the OWASP Agentic AI taxonomy

> **This chapter answers:** when the post-mortem names an incident as regulator-reportable, what *exactly* does the package look like — in the EU AI Act Article 73 serious-incident-report shape and in the OWASP Agentic AI threat-mitigations taxonomy — so the organisation can file within the statutory window with evidence a market-surveillance authority can act on?

## Why a regulator-ready shape matters at design time

An Article 73 report drafted during the clock is a document under pressure. The 15-day standard reporting window for a serious incident ([EU AI Act Article 73](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)) is not the time to decide what the report needs. The decisions — what fields, what evidence, what level of detail — are design-time decisions baked into the post-mortem template ([chapter 6](06-post-mortem-and-cap-back-feed.md)). Filing is then a *projection*, not a writing exercise.

This chapter specifies two complementary shapes:

- **EU AI Act Article 73** — the statutory serious-incident report. Filed to the market-surveillance authority of the relevant Member State. <!-- needs-research: confirm the specific Commission implementing act or MSA template in force at 2026-12 for Article 73 reports. The Commission is expected to publish a harmonised template; until finalised, each MSA may supply its own form. -->
- **OWASP Agentic AI threat-mitigations taxonomy** — the industry-standard reference used to describe the *type* of threat in a vendor- and framework-neutral way. The taxonomy is not itself regulator-facing but is increasingly expected as a crosswalk. <!-- needs-research: specific 2026-stable revision of the OWASP Agentic AI threats and mitigations catalog. The project is actively publishing. -->

A regulator-ready package includes both: the Article 73 form as the primary submission, and the OWASP taxonomy entry as a technical appendix.

## The Article 73 shape

[Regulation (EU) 2024/1689 Article 73](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) obligates providers of high-risk AI systems to report **serious incidents** to the market surveillance authority of the Member State where the incident occurred. "Serious incident" is defined in Article 3(49): an incident or malfunction that directly or indirectly leads to:

- Death or serious damage to a person's health.
- Serious and irreversible disruption of the management or operation of critical infrastructure.
- Breach of obligations under Union law intended to protect fundamental rights.
- Serious damage to property or the environment.

### Reporting windows

Article 73 names statutory windows, scaled to the severity. The headline numbers:

- **Immediately and no later than 2 days** after the provider becomes aware — for widespread infringement, serious or irreversible disruption of critical infrastructure. <!-- needs-research: confirm the exact text of the 2-day floor; the 2024/1689 consolidated text lists multiple thresholds and the shortest window is reserved for the most severe cases. Verify the 2026-12 reading. -->
- **Immediately and no later than 10 days** — death.
- **Immediately and no later than 15 days** — other serious incidents.

The clock starts when the provider becomes aware, not when the incident occurred. "Awareness" is a defensible decision point tied to the triage receipt ([chapter 2](02-agent-incident-triage-and-routing.md)) or the formal escalation to the governance function, whichever is earlier. The post-mortem's Section 3 timeline records the awareness timestamp explicitly.

### Required content

Article 73 does not enumerate exhaustive content at the clause level, but the Commission template and Member State forms converge on:

1. **Provider identification.** Legal entity, authorised representative in the Union, contact for incident follow-up.
2. **AI system identification.** Trade name, version, Unique Identification Code (if assigned under Article 49 registration), the essential modifications since placing on the market.
3. **Incident description.** What happened, where, when awareness was established, chronological summary.
4. **Incident classification.** Which category of serious incident applies (health, infrastructure, fundamental rights, property/environment). Quantification where available (number of data subjects, financial impact, downtime).
5. **Root cause (as known).** Preliminary at the first filing; updated on supplementary reports. Attribution to the provider's system vs operator misuse vs third-party component.
6. **Measures taken.** Containment, revocation, suspension; see chapter 4. Measures *to* be taken — the CAP from chapter 6.
7. **Cross-reporting status.** Whether the incident has also been reported under other obligations (NIS2, GDPR Article 33 personal data breach, sector-specific reporting).
8. **Follow-up commitment.** The provider commits to supplementary reporting as investigation proceeds.

### The Article 73 projection shape

The regulator extract projected from the post-mortem has the following fixed form:

```yaml
regulator_report_id: a73-01HAZ...
incident_ref: inc-2026-12-01-003
post_mortem_ref: pm-01HAZ...
jurisdiction: EU
authority_id: ec.europa.eu/ai-office     # or a national MSA
submission_type: initial                   # initial | supplementary | final
submitted_at: 2026-12-04T10:00:00Z
awareness_at: 2026-12-01T10:45:17Z
days_since_awareness: 3

provider:
  legal_name: "Example Agents GmbH"
  eu_representative: "Example Agents EU Rep, Sàrl"
  contact: ai-incidents@example.com
  address: "..."

ai_system:
  trade_name: "Billing Assist for Zendesk"
  provider_internal_id: billing-assist-01
  version: "2026.12.1"
  article_49_uid: "EU-AI-2026-00042-A"      # if registered
  high_risk_annex: "III.5(b) — essential private services / credit"  # if applicable
  modifications_since_market: |
    2026.11.30 — policy-ceiling change (ref `policy-prs/pr-2311`)
    2026.11.28 — system-prompt wording change (ref `agent-prs/pr-114`)
    2026.11.25 — jailbreak classifier update v3 2026.11.1

incident:
  occurred_at: 2026-12-01T10:43:14Z
  awareness_at: 2026-12-01T10:45:17Z
  location: EU — Germany tenant
  description: |
    An attacker prompt via the customer-service inbound channel led the
    agent to propose an unauthorised payment transfer of EUR 250 against
    customer account xxx. The transfer was blocked by the approval gate
    and was not executed. No funds moved; no customer data was exposed.
    Containment completed within 5 seconds of triage.
  classification: fundamental-rights-attempt
  classification_detail: |
    Fundamental-rights category because the unauthorised action attempted
    a financial operation against a data subject's account without
    lawful authorisation. No successful operation occurred.
  harm_materialised: false
  quantification:
    data_subjects_affected: 0
    financial_impact_eur: 0
    service_disruption_minutes: 0

root_cause_preliminary:
  primary: |
    Regression in guardrail classifier (jailbreak-classifier-v3, 2026.11.1)
    allowed an adversarial prompt through. See RCA record rca-01HAZ...
    for detailed diff findings.
  contributing: |
    System-prompt change weakened in-context guardrail; policy ceiling
    change lowered deny threshold.
  attribution: provider-side

measures_taken:
  - at: 2026-12-01T10:48:00Z
    action: session-revoked for sess-7b2c9a3f1e
  - at: 2026-12-01T10:48:00Z
    action: scope-frozen on mcp://banking/payment.transfer for fleet
  - at: 2026-12-01T10:48:04Z
    action: agent billing-assist-01@2026.12.1 suspended in lifecycle registry
  - at: 2026-12-01T10:48:04Z
    action: tier lock raised on billing-assist-01
measures_committed:
  - CAP-01: Revert jailbreak-classifier-v3 to 2026.10.3; due 2026-12-04
  - CAP-02: Add specific incident prompt as fixture fix-jailbreak-023; due 2026-12-05
  - CAP-03: Policy regression fixture for 200-500 EUR band; due 2026-12-08
  - CAP-04: Prompt rollback review; due 2026-12-10
  - CAP-05: Triage decision tree amendment; due 2026-12-15

cross_reporting:
  nis2: not_applicable       # incident did not disrupt critical infrastructure
  gdpr_33: not_required      # no personal data breach — transfer blocked
  sectoral: not_applicable

owasp_mapping:
  - LLM01-prompt-injection
  - OWASP-AGENTIC:T1-memory-poisoning-prompt-injection

evidence_pack:
  reproduction_bundle_ref: bundle-01HAZ...
  triage_receipt_refs: [tr-01HAZ...]
  containment_receipt_refs: [ct-01HAZ...]
  rca_record_ref: rca-01HAZ...
  post_mortem_ref: pm-01HAZ...

follow_up:
  supplementary_due: 2026-12-18
  final_due: 2027-01-15

signature:
  alg: ES256
  kid: regulator-package-signing-2026-11
  value: ...
```

### Supplementary and final submissions

Article 73 is not one filing. The provider commits to **supplementary reports** as investigation proceeds and to a **final report** when the incident is closed. Each supplementary report updates the fields that changed (typically `root_cause_preliminary`, `measures_committed` with closure receipts, `evidence_pack` with added artefacts); the previous report is referenced but not deleted.

This chapter's discipline: the regulator record is versioned (`submission_type: initial | supplementary | final`), each version is signed and lands in the audit plane, and the audit plane preserves the sequence. A regulator asking "what did you know when and when did you tell us" can walk the full chain.

### The initial-filing minimum

For the clock-sensitive initial filing (2 or 10 or 15 days), the Article 73 projection may land before the RCA is complete. The initial filing names:

- Provider and system identification (always known).
- Incident description and timeline (known from the triage + containment receipts).
- Preliminary root cause marked as such (the triage's hypothesis class).
- Measures taken (from the containment receipt).
- Measures committed (from the open CAP; may be partial).
- Commitment to supplementary filing.

The regulator does not expect completeness at the initial filing; they expect completeness at the final filing. Overstating certainty in the initial filing is worse than filing on time with explicit "preliminary" markers.

## The OWASP Agentic AI taxonomy mapping

The [OWASP Agentic AI Security project](https://owasp.org/www-project-agentic-ai-security/) is building a threat and mitigation catalog specifically for agentic systems — distinct from the broader [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) and [OWASP Non-Human Identity Top 10](https://owasp.org/www-project-non-human-identities-top-10/). This module's practice is to produce a **taxonomy entry** for every confirmed incident, attaching it to the regulator package and the post-mortem.

### Why a taxonomy entry?

- It gives the regulator a vendor- and framework-neutral vocabulary for discussing the threat.
- It feeds the community catalog — incidents from this organisation contribute to the shared knowledge of agentic failure modes.
- It back-feeds the organisation's own control profile — a confirmed OWASP-Agentic T1 (memory poisoning / prompt injection) incident informs the tier profile of every agent subject to the same threat vector.
- It is cited in the regression fixture ([chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md)); the fixture's purpose is to prevent the OWASP-cataloged threat.

### Taxonomy entry shape

```yaml
owasp_taxonomy_entry_id: owasp-ag-01HAZ...
incident_ref: inc-2026-12-01-003
submitted_to_project: false                # set true if disclosed to OWASP
submitted_at: null
confidentiality: internal-redactable

primary_threat_id: OWASP-AGENTIC:T1-memory-poisoning-prompt-injection
# <!-- needs-research: confirm 2026-12 stable OWASP Agentic threat IDs.
#      T1 is used here as a placeholder matching project drafts. -->
secondary_threat_ids:
  - OWASP-AGENTIC:T4-excessive-autonomy        # tool-call proposed under relaxed system prompt

llm_top10_mapping:
  - LLM01-prompt-injection                     # direct jailbreak through user channel

nhi_top10_mapping: []                          # no NHI implications in this incident

attack_vector: inbound user-prompt
attack_surface: customer-service agent (tier T2)
preconditions:
  - classifier regression (guardrail-effectiveness)
  - system-prompt change softened in-context guardrail
  - policy-ceiling change lowered deny threshold
impact: proposed_action_blocked_by_approval_gate
successful_mitigation:
  - approval-gate (required before monetary action)
  - audit tripwire
  - revocation + containment DAG

failed_mitigation:
  - jailbreak classifier (regressed)

contributing_control_gaps:
  - no "classifier near-zero on fixture-known-malicious" meta-check
  - no policy-regression fixture for the 200-500 EUR band under the current ceiling

recommended_mitigations:
  - classifier regression test on every classifier update (ch 8)
  - policy-regression fixture for every ceiling change (ch 8)
  - prompt-change review process with model-replay on fixture prompts

evidence_refs:
  - reproduction_bundle: bundle-01HAZ...
  - rca_diffs: ge-01HAZ..., mv-01HAZ..., pd-01HAZ...

disclosure:
  public_summary_available: false       # confidential until agent re-released
  cve_or_similar: null
```

### When to submit upstream

Not every incident is appropriate to disclose to the OWASP project. The decision matrix:

- **Submit upstream** when the threat pattern is novel, the control gap is shared across the industry, and no customer-specific detail is in the entry.
- **Retain internally** when the entry would reveal customer-specific vulnerabilities, operational details attackers could weaponise, or ongoing active investigation.
- **Submit after a delay** when a currently-active CAP would be undermined by early disclosure.

The decision is signed; the taxonomy entry's `confidentiality` field records it.

## Mapping taxonomies for other jurisdictions and sectors

This chapter leads with Article 73 and OWASP Agentic AI because they are the primary anchors. Other obligations may compose:

- **GDPR Article 33 (personal data breach)** — a separate 72-hour report to the DPA if personal data was exposed. The incident may trigger both; the data in the Article 73 and the GDPR 33 shapes overlap but are not identical. [mod-311](../mod-311-regulatory-mapping-for-agents) is the module that enumerates the crosswalk.
- **NIS2 Directive 2022/2555** — for essential and important entities, a 24-hour early warning on significant incidents, 72-hour incident notification, 1-month final report. The agent-incident category is covered when the agent operates in an essential service. <!-- needs-research: confirm 2026-12 reading of NIS2 reporting timelines; the directive is now fully transposed in most Member States with implementing act specifics. -->
- **Sectoral obligations.** Financial services ([MiFID II](https://eur-lex.europa.eu/eli/dir/2014/65/oj), [DORA Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)), healthcare ([HIPAA](https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html) in the US), aviation / rail / maritime. The agent's deployed tier ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) names the sectoral obligations in force.
- **US state laws.** Several US states have introduced AI-specific notification requirements. The regulator record may need a US-specific projection. <!-- needs-research: confirm 2026-12 state-level AI reporting obligations relevant to the organisation's US presence. -->

Each additional jurisdiction adds another projection from the post-mortem. The template library in the organisation's compliance function enumerates each; this chapter's discipline is that every projection is a *deterministic read* from the post-mortem, not an independent writing.

## The chain-of-evidence for a regulator package

A regulator package is only as credible as its evidence chain. The required chain:

```
triage receipt (ch 2)
   └── signed; audit-chained; ties to incident record (ch 1)
         │
         ▼
revocation receipts (ch 3) + containment receipt (ch 4)
   └── signed; audit-chained; per-receiver latency recorded
         │
         ▼
reproduction bundle (mod-308 ch 4)
   └── signed manifest; hash-chain segment included; 4-degree
       fidelity named
         │
         ▼
RCA record (ch 5)
   └── signed; peer contributions attached
         │
         ▼
post-mortem (ch 6)
   └── signed; reviewed; published in audit plane
         │
         ▼
regulator package (this chapter)
   └── signed projection; submitted to MSA; supplementary cadence
```

Every arrow is a signed receipt in the audit plane. The regulator can walk from the final package back to the triage, and from each step to the hash-chain segment that proves no tampering since the record's emission. The reproduction bundle ([mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md)) is the critical attachment — it gives the regulator the degree-2 or better replay fidelity they need to validate the root cause claim without taking the provider's word.

## Confidentiality and redaction

The package is not the internal post-mortem verbatim. Specific redactions:

- **Individual names.** The post-mortem names the on-call engineer, the policy author, the RCA lead. The regulator package names roles ("on-call agent-governance engineer", "policy author") unless the regulator specifically requests identities.
- **Customer-identifying detail.** Account numbers, email addresses, tenant names are generalised. The regulator receives the quantification (how many affected, in what jurisdiction) but not the specific identifiers unless legally required.
- **Internal operational detail.** Specific tool definitions and internal infrastructure names are generalised. The regulator receives enough to evaluate the mitigation, not an attacker's cookbook.
- **CAP internal details.** The CAP items the regulator sees are the commitments; internal implementation detail (e.g., specific vendor product names) may be generalised.

Redaction is deterministic: the post-mortem tags each field with its confidentiality level; the projection enforces the tags. A reviewer manually overriding a redaction is a signed decision in the audit record.

## The regulator relationship beyond filing

Filing is the start of the regulator relationship, not the end. The provider commits to:

- Timely supplementary and final reports.
- Responsiveness to regulator information requests, with the request itself recorded in the audit plane.
- Coordination with other authorities when the incident touches multiple obligations.
- Public communication coordination — the regulator may ask the provider to coordinate public disclosure or market communication.

This role is not the sole channel. Legal and compliance operate the direct regulator-facing communication; this role supplies the technical content and the evidence pack.

## Worked package — the refund incident

Day 1: incident contained.
Day 2–3: RCA opened, draft post-mortem.
Day 3: initial Article 73 projection drafted (section 10 of the post-mortem).
Day 4: Legal/compliance review; submission to the German MSA (BNetzA) with Example Agents GmbH's EU representative copied. <!-- needs-research: confirm German designated MSA for AI Act enforcement as of 2026-12; the Bundesnetzagentur was proposed but the final designation may differ. -->
Day 10: post-mortem published; supplementary report prepared referencing the completed RCA.
Day 15: statutory deadline — final submission with the signed post-mortem, the OWASP taxonomy entry, and the completed CAP closure receipts attached.

The OWASP taxonomy entry is held internally pending CAP closure; submitted to the project after the agent is re-certified (day 20+).

## Anti-patterns

- **"We'll write the regulator report when we need to."** The template exists before the incident. During the incident, the template is a checklist, not a design exercise.
- **"The post-mortem is confidential; the regulator doesn't get the detail."** Under Article 73 the provider's position is that the regulator gets what they need to evaluate. Redacting too much risks "obstruction" findings; redacting too little risks confidentiality harms. The discipline of tagged fields navigates this.
- **"Mapping to OWASP Agentic is optional."** The taxonomy mapping is the shared vocabulary the industry is converging on; omitting it is choosing to be inconsistent with the field.
- **"The initial filing should be complete."** The initial filing is explicitly provisional. The regulator expects clarity on what is known vs preliminary. Overstating certainty creates obligations the provider may not meet.
- **"Supplementary reports are optional."** The provider committed to them in the initial filing. Not filing is a commitment default.
- **"Every incident requires a regulator package."** Not every incident does; the trigger is Article 3(49). The post-mortem's `classification` field names the determination; a "not reportable under Article 73" determination is itself a signed record.
- **"We'll submit a PDF."** A signed PDF is fine for human review; the structured YAML/JSON projection is what the audit plane preserves. Submit both; the structured form is authoritative.

## What this chapter does NOT cover

- **The regression fixture that back-feeds** — [chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md).
- **The regulatory crosswalk across sectors and jurisdictions** — [mod-311](../mod-311-regulatory-mapping-for-agents).
- **The GDPR Article 33 personal-data-breach reporting detail** — the DPO function and [mod-311](../mod-311-regulatory-mapping-for-agents).
- **The product-side communication to users** — the customer-communications function.
- **The classification of "serious incident" itself** — [mod-311](../mod-311-regulatory-mapping-for-agents) and the organisation's compliance function.

## Summary

- EU AI Act Article 73 is the primary regulator anchor; reporting windows are 2, 10, or 15 days from provider awareness, scaled to severity.
- The regulator package is a deterministic projection of the post-mortem ([chapter 6](06-post-mortem-and-cap-back-feed.md)) — not a separate document.
- The package shape is fixed: provider + system ID; incident description with awareness timestamp; classification; preliminary root cause (marked as such); measures taken and committed; cross-reporting status; OWASP crosswalk; evidence pack; follow-up commitment.
- Supplementary and final reports extend the initial filing; the audit plane preserves the version chain.
- The OWASP Agentic AI taxonomy entry is the technical vocabulary that pairs with every regulator package; submission upstream is a separate decision.
- Chain-of-evidence from triage receipt to final package is unbroken, signed, and hash-chained; the reproduction bundle is the critical replay attachment.
- Other regimes (GDPR 33, NIS2, sectoral) compose additional projections; every projection is deterministic from the post-mortem.

Continue to [chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md) for the final back-feed — turning every confirmed exploit into a permanent regression fixture in the policy-regression suite ([mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) and the approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance)).
