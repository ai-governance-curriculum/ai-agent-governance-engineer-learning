# Agent registration intake: an ISO/IEC 42005-shape impact assessment

> **This chapter answers:** what does the first lifecycle gate actually collect, why does it take the shape of an ISO/IEC 42005 AI impact assessment, which fields are required and why is each one load-bearing, what are the deny semantics on an incomplete form, and how does the intake form compose with the DPIA (GDPR Article 35) and the FRIA (EU AI Act Article 27) that may apply to the same agent?

## Why registration is the first gate

Every control in this curriculum eventually comes down to a decision — the gateway denies a tool call, the PDP denies an authorization request, the HITL plane escalates to a human, the audit stream is retained for N days. None of those decisions can be made without the answer to a handful of first-principles questions: *what is this agent for, whose data does it touch, what can it break, who is accountable when it does, where does the data go, how long do we keep it?* Those questions have one right place to be answered, and it is as far upstream as the lifecycle allows. That place is registration.

Treat registration as the pre-code gate. An agent that has not completed registration cannot have a NHI issued (chapter 4), cannot have a policy bundle bound (mod-303), cannot be published to the MCP registry (mod-304), cannot be certified (chapter 3). The ordering is deliberate and comes from [GDPR Article 25(1)](https://gdpr-info.eu/art-25-gdpr/) — the "at the time of the determination of the means for processing" clause — which requires that the measures be fixed *before* the system is built.

## Why an ISO/IEC 42005 shape

[ISO/IEC 42005:2025](https://www.iso.org/standard/44545.html) is the AI impact-assessment standard in the ISO/IEC JTC 1/SC 42 family. It is the companion to ISO/IEC 42001 (AI management systems, covered in [mod-301 chapter 4](../mod-301-role-scope-and-agent-governance-landscape/04-iso-iec-42001-clause-structure-for-agents.md)) and is written to be usable as the AI-system impact assessment input to 42001's management system.

The reason to adopt its shape — rather than invent one — is that it crosswalks cleanly with three other instruments that are likely to apply to the same agent:

- **[GDPR Article 35](https://gdpr-info.eu/art-35-gdpr/)** — the Data Protection Impact Assessment for processing likely to result in a high risk to the rights and freedoms of natural persons.
- **[EU AI Act Article 27](https://artificialintelligenceact.eu/article/27/)** — the Fundamental Rights Impact Assessment (FRIA) for certain deployers of high-risk AI systems.
- **[NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)** — MAP function activities for context, use, and impacts.

A single intake form in 42005 shape, with per-field crosswalk tags, is the shortest path to "we have the required record." Running three parallel assessments drifts under its own weight.

The shape itself — not the exhaustive clause list — is this chapter's concern. For the full clause structure, read ISO/IEC 42005 itself.

## The intake schema

The intake form has nine sections. Each section is required; empty optional fields are permitted only where explicitly marked. Present operationally as JSON Schema draft 2020-12 for machine validation; shown here in annotated YAML for readability.

```yaml
# Agent registration intake (schema version 2026-12-01)
# 42005 §: ISO/IEC 42005:2025 clause reference
# dpia §: GDPR Article 35 crosswalk cell
# fria §: EU AI Act Article 27 crosswalk cell

# ─── 1. Identity ────────────────────────────────────────────────────────
agent_id: billing-assist-01                 # required, URL-safe slug, unique
title: "Customer Billing Support Agent"     # required, human-readable
version: "1.0.0"                            # required, semver
status: proposed                             # proposed | registered | certified | ...
intake_submitted_at: "2026-12-01T13:40:00Z"
intake_submitted_by: "finance-eng-lead@corp.example.com"

# ─── 2. Use case description (42005 §6.3 / NIST AI RMF MAP 1.1) ─────────
use_case:
  purpose: >
    Assist Tier-1 finance support agents by answering invoice and refund
    questions grounded in the pricing API and Stripe billing data.
  intended_users: ["finance-support", "finance-eng-oncall"]
  prohibited_uses:
    - "Autonomous refund issuance above $25 without human co-sign"
    - "Any use outside finance-support context"
  decision_support_or_automation: decision-support   # support | automation | hybrid
  deployment_context: internal-only                   # internal-only | b2b | b2c | public-sector
  jurisdictions: ["US", "EU"]
  languages_supported: ["en", "fr", "de"]

# ─── 3. Data-flow map (42005 §6.6 / DPIA §1 / FRIA §1) ──────────────────
data_flow:
  inputs:
    - source: "pricing-api.internal"
      transport: "https (mTLS, DPoP)"
      contents: "list-price lookups keyed on sku"
      data_domains: ["pricing_catalog"]
      pii: false
    - source: "stripe-billing-mcp"
      transport: "mcp over https"
      contents: "invoice list / invoice detail (NOT raw card data)"
      data_domains: ["customer_billing_metadata"]
      pii: true
      pii_categories: ["name", "email"]
      special_category: false
  outputs:
    - sink: "slack-finance-support"
      transport: "https"
      contents: "text summaries"
      data_domains: ["customer_billing_metadata"]
      pii: true
      lawful_basis: "legitimate interest (customer support) + contract"
  storage:
    - store: "audit-genai-stream"
      kind: "opentelemetry-genai"
      retention_days: 730
      lawful_basis: "legal obligation (record-keeping)"
      residency: ["eu-west-1", "us-east-1"]
    - store: "conversation-cache"
      kind: "ephemeral"
      retention_days: 1
      lawful_basis: "legitimate interest (operational)"

# ─── 4. Capability-fence declaration (NIST AI RMF MAP 3.2) ──────────────
capability_fence:
  model_class: "general-purpose chat LLM"
  model_assignments:                                 # mod-307 model garden
    - model_family: "claude-opus-4"
      max_version: "4.8"
      regions: ["us-east-1", "eu-west-1"]
  tool_scopes_allowed:                                # from mod-304 registry
    - server: stripe-billing-mcp
      scopes: ["invoices:read"]
    - server: pricing-api
      scopes: ["prices:read"]
  tool_scopes_prohibited:
    - server: stripe-billing-mcp
      scopes: ["invoices:write", "refunds:write"]    # require step-up gate even if later granted
  context_window_cap_tokens: 200000
  outbound_internet_access: false                     # deny-by-default (mod-304 ch 5)
  code_execution_tools: false
  memory_class: "session-scoped"                      # none | session | persistent-reviewed
  autonomy_level: "assist"                            # assist | approve-to-execute | autonomous

# ─── 5. Blast-radius estimate (42005 §6.7 / NIST AI RMF MAP 4) ──────────
blast_radius:
  tier_requested: 2                                   # 1 (highest) … 4 (lowest); see mod-307
  tier_rationale: >
    Reads customer billing metadata for a six-figure customer base; writes
    only via human-approved refund requests. Tier-2 is correct because
    bad outputs could cause reputational harm, but no autonomous financial
    action is possible.
  worst_case_harm_scenarios:
    - "Discloses customer's billing address to wrong support agent in Slack"
    - "Answers a refund-eligibility question with confidently-wrong text"
  affected_populations:
    - "Corporate customers (n ≈ 180,000)"
    - "Finance support agents (n ≈ 45)"
  reversibility:
    financial_actions: "N/A — no autonomous financial action"
    data_disclosures: "limited — outputs restricted to finance-support channel"
  dependencies_on_other_agents: []
  dependent_agents: []                                # who would be affected if this agent fails

# ─── 6. Accountability chain (NIST AI RMF GOVERN 5.1) ────────────────────
accountability:
  owner_team: finance-eng
  technical_owner: alex.ng@corp.example.com
  product_owner: j.okafor@corp.example.com
  risk_owner: dpo-finance@corp.example.com           # DPO signatory
  escalation_chain:
    - role: "oncall"
      contact: "pagerduty:finance-eng-primary"
    - role: "director"
      contact: "director-finance-eng@corp.example.com"
    - role: "dpo"
      contact: "dpo-finance@corp.example.com"
    - role: "legal-privacy"
      contact: "privacy-counsel@corp.example.com"
  review_cadence_months: 6                            # tier-2 default

# ─── 7. Retention policy (DPIA §2 / GDPR Art 5(1)(e)) ────────────────────
retention:
  operational_logs_days: 30
  audit_receipts_days: 730                            # EU AI Act Art 72 default (24 months)
  training_use: "no agent output is used for training without explicit re-consent"
  data_subject_rights_contact: "privacy-request@corp.example.com"

# ─── 8. Residency constraints (DPIA §1 / 42005 §6.6) ────────────────────
residency:
  processing_regions: ["us-east-1", "eu-west-1"]
  prohibited_regions: ["RU", "KP", "IR", "CN"]
  cross_border_transfer_mechanism: "SCCs 2021/914 (controller-to-controller)"
  model_inference_region_pinning: true

# ─── 9. Prior art and dependencies ───────────────────────────────────────
prior_art:
  replaces: "finance-support-macro-library"           # if this retires a system
  references_use_case: null                            # or UC-ID
  linked_dpia: "dpia/finance-support/2026.pdf"
  linked_fria: null                                    # fill if Art 27 applies

# ─── Signatures ──────────────────────────────────────────────────────────
signatures:
  technical_owner_signed_at: null
  product_owner_signed_at: null
  dpo_signed_at: null
  governance_engineer_signed_at: null
```

Validate against a JSON Schema at submission. The analyst runs the validation; the engineer owns the schema.

## Section-by-section — what each field defends

The form is wide. A few fields warrant individual commentary because they are where early-programme intake forms most commonly fail.

### Use case — distinguishing decision-support, automation, hybrid

The `decision_support_or_automation` field maps directly to [GDPR Article 22](https://gdpr-info.eu/art-22-gdpr/) — "decisions based solely on automated processing which produce legal effects or similarly significantly affect the data subject." An `automation` answer with legal effects triggers Article 22 obligations and, often, a FRIA (Article 27). A `decision-support` answer with a human reviewer avoids most of them. Honesty in this field is non-negotiable. If an agent *in practice* produces outputs that a human accepts without review 99% of the time, it is automation, not support, and must be classified as such.

### Data-flow map — PII, special categories, lawful basis

For each input source, each output sink, and each storage, record (i) the data domains, (ii) whether PII is involved, (iii) if special-category data under [GDPR Article 9](https://gdpr-info.eu/art-9-gdpr/) (health, biometric, political views, etc.) is involved, and (iv) the lawful basis for that specific processing step. A special-category flag is itself a gate — intake without a documented Article 9 derogation stops.

### Capability fence — the deny side is more important than the allow side

`tool_scopes_prohibited` is not padding. It is the explicit statement of what this agent must NEVER be granted without a new intake and a new certification. The gateway in [mod-304 chapter 5](../mod-304-tool-use-and-mcp-governance/05-mcp-tool-call-authorization-contract.md) reads this list and denies. "If we didn't declare it, it's denied" is the correct default, but an explicit deny makes the intention auditable and makes later scope creep an auditable finding, not a procedural gap.

### Blast-radius tier — rationale, not just a number

`tier_rationale` is required. A tier number without rationale is worthless in a post-incident review. The rationale lets a future reader (or a new owner, three teams later) understand why this agent was classified where it was. [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) covers the tiering scheme itself. The intake form records the *claim*, not the methodology.

### Accountability chain — four roles, not one

Four roles are mandatory (technical, product, risk, legal escalation). A single owner is a single point of failure. The escalation chain is written in the form it will be invoked in — paging, email, chat — not in abstract titles.

### Retention — three distinct retentions

Separate the retentions: operational (short), audit (long, usually the EU AI Act Article 72 default of 24 months or the organisation's internal longer floor), training (default-forbidden). Conflating them loses the distinction between "we need this to debug tomorrow" and "a regulator may ask for this in two years."

### Residency — prohibited list, not just allowed

Residency is a two-sided specification: allowed regions AND prohibited regions. The prohibited list is where sanctions regimes and export-controls show up. Explicit prohibition is auditable.

## Deny semantics on an incomplete form

A form that is missing any required field is **not routed for review**. It is returned to the submitter with a specific-rule output. "Partial form, we'll review while you fill in the rest" is a failure mode — fields added after review are fields that were not reviewed.

Encode the deny semantics in the schema validator (OPA-rego, JSON Schema with custom keywords, or a validator per language). An example rego rule for one required field:

```rego
package aicg.intake.v1

deny["missing accountability.dpo"] {
  not input.accountability.risk_owner
}

deny[msg] {
  input.use_case.decision_support_or_automation == "automation"
  input.blast_radius.tier_requested > 2
  msg := "automation intent with tier > 2 is not permitted without senior-architect waiver"
}

deny[msg] {
  some sink
  input.data_flow.outputs[sink].special_category == true
  not input.prior_art.linked_dpia
  msg := "special-category output requires a linked DPIA"
}
```

The validator is operated by `agent-platform-engineer`; the rules are authored by this role.

## The intake workflow

Five stages mirror the registry workflow from mod-304, adapted for the agent as the subject.

1. **Submit.** The product/engineering owner files the form. The system generates a ticket ID, computes a `canonical_sha256` over the form body (so later changes are detectable), and sends receipts to the four signatories.
2. **Automated validation.** The validator runs the schema + policy rules. Output is a `validation.json` document with a list of findings and their severity. The form cannot advance to human review while any blocker is open.
3. **Human review.** The governance analyst routes the form to: technical owner (sanity check), product owner (purpose), DPO or risk owner (data-flow + retention + residency), governance engineer (overall fit + tier reasonableness + schema coverage). Reviewers sign in-place. All four signatures are mandatory.
4. **Approval and linkage.** On full sign-off, the form transitions `proposed → registered`. The agent gets an inventory row (operated by the analyst), a unique `agent_id`, and a pointer stored to the signed, canonical form. The record is immutable at this point; any later change is a new revision with its own signatures.
5. **Certification handoff.** The registered form is the input to the certification gate ([chapter 3](03-certification-and-attestation-gate.md)). The chapter-3 gate reads the `blast_radius.tier_requested` to pick the evidence contract, and the `data_flow` section to decide which red-team corpora apply.

## DPIA / FRIA / AIA composition

An organisation subject to GDPR AND the EU AI Act will produce (a) a DPIA under GDPR Article 35, (b) possibly a FRIA under EU AI Act Article 27, and (c) a 42005-shape AI impact assessment. The intake form is the engineering record from which all three can be drawn. Specifically:

- The DPIA re-uses sections 3 (data-flow), 5 (blast radius), 7 (retention), 8 (residency).
- The FRIA re-uses sections 2 (use case), 3 (data-flow), 5 (blast-radius worst-case harms), 6 (accountability).
- The ISO/IEC 42005 record covers all nine sections.

Tag each field with its crosswalk cells (as in the YAML comments above) so that an auditor-facing export is a mechanical transform, not a bespoke writeup.

<!-- needs-research: exact ISO/IEC 42005:2025 clause numbers for the sections referenced above — crosswalk them to the current published clause structure once the standard is on hand. -->

## The running example — `billing-assist-01`

The YAML schema block above is populated as `billing-assist-01` in its proposed state. Points to re-read before moving on:

- `decision_support_or_automation: decision-support` — this keeps the agent out of GDPR Article 22 territory. If the agent's actual usage drifts (finance-support agents accept 99% of outputs), the review-cadence re-classifies.
- `special_category: false` on every data flow — if that changes, a new DPIA must be linked before the form is re-approved.
- `tier_requested: 2` with explicit rationale — tier number alone is not enough; the rationale is what a future reader reads.
- `tool_scopes_prohibited` contains `invoices:write` and `refunds:write` — the gateway defends these denials even if a later ticket asks for them. A new intake is required to add scope.

## Anti-patterns

- **"We'll fill in the blast-radius rationale later."** The rationale is the substance of the field. "Later" is never. If the rationale is unwritable, the tier is unknowable.
- **"The data-flow map can be a prose paragraph."** It cannot. Each flow is a row with source/sink, transport, contents, domains, PII flags, lawful basis. A paragraph is unauditable.
- **"We'll route for review in parallel and consolidate comments."** The sign-off is serial for a reason: the DPO's review depends on the technical owner's definitional corrections, and the governance engineer's review depends on everything else. Parallel review misses interactions.
- **"One form per release."** The form is per *agent identity*. Minor version bumps are revisions on the existing form. A new agent gets a new form only when identity, purpose, or data-flow has changed enough that it no longer sits under the existing form.
- **"Intake form is Google Docs."** A free-form document cannot be machine-validated, cannot have deny semantics, cannot be crosswalked, and cannot be signed in a way that survives schema changes. The form is structured data from the start.

## What this chapter does NOT cover

- *What evidence a certified agent must have* — [chapter 3](03-certification-and-attestation-gate.md).
- *The six-item checklist that gates production deployment* — [chapter 4](04-production-readiness-checklist.md).
- *The tier scheme the `tier_requested` field references* — [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering).
- *The MCP-server registry the `capability_fence.tool_scopes_allowed` fields reference* — [mod-304 chapter 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md).
- *The AI RMF and ISO/IEC 42001 management-system context* — [mod-301 chapters 3 and 4](../mod-301-role-scope-and-agent-governance-landscape).

## Summary

- Registration is the first lifecycle gate — pre-code, per GDPR Article 25(1). An agent with an incomplete intake form cannot proceed.
- The form is structured in ISO/IEC 42005 shape with nine sections — identity, use case, data-flow map, capability fence, blast-radius estimate, accountability chain, retention, residency, prior art. Each field crosswalks to GDPR Article 35 (DPIA), EU AI Act Article 27 (FRIA), and NIST AI RMF cells.
- Deny semantics are machine-enforced. A missing field returns the form to the submitter; it does not reach review.
- Four signatories — technical owner, product owner, DPO/risk owner, governance engineer — sign sequentially. A missing signature blocks state transition.
- The approved form is the input to certification (chapter 3). Its `tier_requested`, `data_flow`, and `capability_fence` sections drive the certification evidence contract.

Continue to [chapter 3](03-certification-and-attestation-gate.md) for the certification and attestation gate — what evidence the registered agent must produce before it can be approved for production.
