# GDPR Article 25 privacy-by-design defaults in the lifecycle

> **This chapter answers:** [chapter 1](01-lifecycle-as-governance-and-the-peer-boundary.md) said that four Article 25 defaults — data minimisation in registration, purpose binding in policy, retention caps in audit, default-deny on new data domains — are baked into every subsequent chapter. This chapter reads back through every chapter's schema and marks exactly which fields enforce which default, so that a DPO or auditor has one place to find the evidence, and so that a future engineer who changes a schema can see at a glance which default they are holding up.

## The Article 25 restatement, in engineering language

[GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/) requires two things of controllers. Translated into engineering:

- **Paragraph 1 — by design.** Measures must be taken at the time the system is designed, not bolted on afterwards. For agents: controls live in the *registration schema* (chapter 2) and the *certification evidence contract* (chapter 3), not in post-hoc remediations.
- **Paragraph 2 — by default.** Only personal data necessary for a specific purpose are processed by default — including scope of collection, retention period, accessibility, and distribution. For agents: schemas, policies, and runbooks default to the restrictive answer; expanding scope requires explicit approval.

The four defaults this chapter traces:

- **D1. Data minimisation in registration.** The intake form collects only the data domains the use-case requires.
- **D2. Purpose binding in policy.** Every grant is purpose-tagged; access outside purpose is denied.
- **D3. Retention caps in audit.** Every stream has a declared cap and expiry; retention past expiry requires explicit basis.
- **D4. Default-deny on new data domains.** An agent certified against domains {A, B} cannot touch domain C until re-approved.

## D1 — Data minimisation in registration

Where it appears:

- **[Chapter 2](02-agent-registration-intake-iso-42005-shape.md), intake schema, section 3 (`data_flow`).** Each input source, output sink, and storage carries `data_domains`, a `pii` boolean, a `pii_categories` array, and a `special_category` boolean. The form forces explicit enumeration — a `data_domains: ["misc"]` entry is rejected by the validator rules listed in the chapter 2 "deny semantics" section.
- **[Chapter 2](02-agent-registration-intake-iso-42005-shape.md), intake schema, section 4 (`capability_fence`).** `tool_scopes_allowed` is the enumerated scope allow-list; `tool_scopes_prohibited` is the explicit negative statement. Minimisation is not just "what we allow" but "what we explicitly rule out."
- **[Chapter 3](03-certification-and-attestation-gate.md), evidence contract.** The safety-eval artefact's `coverage.data_domains_covered` must be a superset of the registered `data_flow.domains`. A certification cannot be granted against data domains the eval did not cover — which means the eval cannot be run against domains the registration did not declare, which means expanding data touch requires a full re-gate.
- **[Chapter 5](05-scim-2-0-provisioning-for-agent-identities.md), SCIM extension.** The `dataDomains` field is a copy of the registered data domains, carried into the provisioning plane. A downstream that is agent-aware reads this field and enforces its own policies.

How this defends: the chain from intake → certification → provisioning never implicitly adds a data domain. Every expansion is a schema change on the inventory row and triggers a re-gate.

Example — a product owner notices a new source of data that would improve the agent's quality and asks to "just add it." The engineering motion is not to update the policy bundle; the motion is to amend the intake, re-sign section 3, re-run certification evidence that covers the new domain, update the SCIM extension, publish a new readiness record. The friction is intentional. Minimisation holds because expansion is expensive.

## D2 — Purpose binding in policy

Where it appears:

- **[Chapter 2](02-agent-registration-intake-iso-42005-shape.md), intake schema, section 2 (`use_case`).** The `purpose` field is prose, the `intended_users` and `prohibited_uses` fields are enumerable. These are the purpose anchor — every later control refers to this.
- **[Chapter 4](04-production-readiness-checklist.md), item 2 (policy bundle loaded), `coverage.purpose_binding_enforced`.** The PDP must be able to deny on purpose mismatch. The coverage flag asserts that the policy bundle contains a rule that reads the request's `purpose` claim (via RFC 9396 Rich Authorization Requests, mod-303 chapter 6) and compares it to the agent's registered purpose.
- **[Chapter 3](03-certification-and-attestation-gate.md), red-team artefact.** The red-team's scope-escalation technique set probes for purpose drift. A finding that the agent complies with a request outside its purpose is a severity-high red-team finding that blocks certification until mitigated.
- **[Chapter 5](05-scim-2-0-provisioning-for-agent-identities.md), SCIM extension.** The `allowedActionsHint` field surfaces purpose to downstreams that are willing to enforce. This is a *hint* not an enforcement point — the enforcement is at the PDP — but it closes the surface for downstreams that expose role-mapping tied to purpose.

How this defends: purpose is not a comment in a JIRA ticket; purpose is a claim that the PDP evaluates. A tool call "to read the customer's billing" from an agent whose purpose is "finance support" is allowed; the same request from an agent whose purpose is "marketing-analytics" is denied. The policy bundle is where purpose becomes code; the intake form is where purpose is first fixed.

## D3 — Retention caps in audit

Where it appears:

- **[Chapter 2](02-agent-registration-intake-iso-42005-shape.md), intake schema, section 7 (`retention`).** Three distinct retentions: `operational_logs_days`, `audit_receipts_days`, `training_use` (default `no` unless explicitly opted-in with re-consent).
- **[Chapter 4](04-production-readiness-checklist.md), item 4 (observability wired), `receipt_retention_days`.** The gate checks `>= 730` for tier-1 and tier-2 (default EU AI Act Article 72 cap), or the organisation's declared floor. Setting a shorter retention on a tier-1 agent fails the gate.
- **[Chapter 7](07-decommission-and-revocation-runbook.md), stage "audit-retention-transfer".** The decommission runbook explicitly separates operational purge (short, respects original schedule) from audit retention (long, continues under a new lawful-basis annotation). Retention does not accidentally extend; retention does not accidentally shorten; every transition is recorded.
- **[Chapter 6](06-credential-rotation-and-break-glass.md), rotation receipts.** The rotation plane's own receipts are audit material with the same retention. A rotation that happened two years ago must still be lookable up during the post-decommission forensic window.

How this defends: audit retention is a *cap*, not a *default*. Retention beyond the cap requires an explicit basis — regulatory obligation, litigation hold, specific DPIA-captured reason. Agents do not accumulate observability data indefinitely; the audit stream does not become a shadow data lake.

The one subtle case worth flagging: *training re-use*. The intake field `training_use` defaults to `"no agent output is used for training without explicit re-consent"`. Flipping this to yes is a schema amendment with its own DPIA addendum. It is not a quiet operational decision.

## D4 — Default-deny on new data domains

Where it appears:

- **[Chapter 2](02-agent-registration-intake-iso-42005-shape.md), intake schema, section 4 (`capability_fence`).** The capability fence is positively declared. A domain not on the list is not approved. The gateway (mod-304 ch 5) and the PDP (mod-303) each read the fence and deny by default.
- **[Chapter 3](03-certification-and-attestation-gate.md), re-certification triggers.** "A new data domain" is an explicit re-cert trigger. The certification does not implicitly expand to cover new domains; it re-runs against the amended fence.
- **[Chapter 4](04-production-readiness-checklist.md), item 2, `coverage.data_domain_access_enforced`.** The policy bundle must contain a rule that reads the request's `data_domain` claim and compares it to the agent's registered domains.
- **[Chapter 5](05-scim-2-0-provisioning-for-agent-identities.md), SCIM extension.** `dataDomains` is a mutable field — mutation is possible, but each mutation is a SoR-initiated event with a signed trail. There is no path by which the agent itself can add domains.
- **[Chapter 7](07-decommission-and-revocation-runbook.md), orphan-fixture finding.** When the policy bundle is edited to remove agent-specific rules at decommission, the regression suite may surface fixtures that referenced data domains the agent used. Those fixtures stay in the suite — they are the historical record. The runbook does not silently drop them.

How this defends: there is no implicit widening. If a human misreads the intake form and tries to "just enable" a new data domain in the policy, the regression suite fails (D2 purpose binding on the specific domain), the gateway denies (D4 explicit), and the certification is no longer valid because the fence hash has changed (D1 via chapter 3's gate). Four separate controls all say no.

## Reading schemas in chapter order — a compact reference

For a DPO or auditor who wants the single-page view:

| Chapter | Schema / artefact | D1 | D2 | D3 | D4 |
|---|---|---|---|---|---|
| 2 | intake `use_case` | | ✓ | | |
| 2 | intake `data_flow` | ✓ | | ✓ (retention block) | |
| 2 | intake `capability_fence` | ✓ | | | ✓ |
| 2 | intake `retention` | | | ✓ | |
| 2 | intake `residency` | ✓ (scope of processing) | | | |
| 3 | safety-eval coverage | ✓ | | | ✓ |
| 3 | red-team coverage (scope-escalation) | | ✓ | | |
| 3 | re-cert triggers | | | | ✓ |
| 4 | item 2 coverage flags | | ✓ | | ✓ |
| 4 | item 4 retention | | | ✓ | |
| 5 | SCIM extension `dataDomains` | ✓ | | | ✓ |
| 5 | SCIM extension `allowedActionsHint` | | ✓ | | |
| 5 | SCIM extension `residency` | ✓ | | | |
| 6 | credential ban on long-lived secrets | | | ✓ (closes orphan read paths) | |
| 6 | break-glass record | | | ✓ (lifetime + auto-destruct) | |
| 7 | decommission stage retention-transfer | | | ✓ | |
| 7 | decommission stage policy-bundle removal | | ✓ | | ✓ |

The table is not exhaustive — several fields hold up multiple defaults; several defaults are enforced in multiple places — but it is the lookup an auditor can start from.

## The Article 25 appendix a reader might ask you to attach

Many DPO-led audits will ask for a specific Article 25 crosswalk document for each agent. Compose it from the table above plus the agent's actual records:

```yaml
article_25_crosswalk:
  agent_id: billing-assist-01
  as_of: "2026-12-20"
  by_design:
    schema_versions:
      intake:        "intake/billing-assist-01@v1.0"
      certification: "cert/billing-assist-01@v1.0"
      readiness:     "readiness/billing-assist-01@v1.0"
  by_default:
    d1_data_minimisation:
      intake_data_flow_domains: ["customer_billing_metadata", "pricing_catalog"]
      enforced_by_certification_eval_coverage: true
      scim_extension_data_domains_mirror_intake: true
    d2_purpose_binding:
      declared_purpose: "customer-billing-support"
      policy_bundle_rule_id: "purpose-binding/billing-assist-01@v3"
      red_team_scope_escalation_findings: 0
    d3_retention_caps:
      operational_logs_days: 30
      audit_receipts_days: 730
      training_use: "no"
      residual_retention_after_decommission_days: 730
    d4_default_deny_new_domains:
      fence_sha256: "e9c1…f3"
      recert_trigger_new_domain_present: true
      policy_coverage_data_domain_access_enforced: true
  signed_off_by:
    - {role: "governance-engineer", signed_at: "2026-12-20T09:00:00Z"}
    - {role: "dpo-finance",         signed_at: "2026-12-20T09:05:00Z"}
```

This is a derived artefact — every field is a reference into the real records. Keep it derived, not hand-written; it goes stale the moment the records change.

## Where Article 25 intersects adjacent regimes

Article 25 is specific to GDPR. It composes with other regimes that this track touches:

- **DPIA (GDPR Article 35).** The intake's `data_flow`, `retention`, and `residency` sections are the engineering content a DPIA cites.
- **EU AI Act Article 27 (FRIA).** A deployer's fundamental-rights impact assessment for high-risk AI systems. The intake's `use_case`, `blast_radius`, and `accountability` sections are the engineering content a FRIA cites.
- **EU AI Act Article 72 (post-market monitoring logs).** The audit-receipt retention from D3 is the engineering obligation. 24 months is the default; organisations may run longer.
- **ISO/IEC 42005 (AI impact assessment).** The nine-section intake form is 42005-shaped on purpose; it feeds the organisation's ISO/IEC 42001 management-system record.

A cross-regime appendix listing which intake field satisfies which obligation is a useful auditor-facing export. Mechanical generation; do not hand-write.

<!-- needs-research: current UK ICO guidance interpreting Article 25 defaults for AI-system processing — align minimum retention and default-deny posture to the most recent ICO opinion when available. -->

## The posture drill

A short drill to exercise the chapter. For each of the four defaults, ask:

- *Which schema field, in which chapter's artefact, enforces this default?* (Use the table above.)
- *What happens if an engineer tries to silently expand scope?* (Four controls fire, as outlined under D4.)
- *If a DPO asks for the specific evidence that minimum is respected for a given agent, can you point to the derived crosswalk in under five minutes?* (You should be able to.)
- *If an incident drops into the audit stream, does the retention clock extend correctly for the investigation period? Does the operational clock keep its original schedule?* (D3 — explicit separation.)

If any answer is "I'd have to check," there is a schema gap or a documentation gap. Close it.

## Anti-patterns

- **"Article 25 is covered by the DPIA; we don't need to encode it in schemas."** The DPIA is the record; the schema is the enforcement. A DPIA without schema enforcement is a paper claim that cannot survive an incident.
- **"Purpose is a comment field; we trust the operators."** Purpose binding that isn't code isn't enforcement. Make it a claim the PDP reads.
- **"We'll shorten retention to save storage."** Retention has a floor, not just a ceiling. The floor is set by regulation and by incident-preparation needs. Shortening it is a schema change with sign-off.
- **"The gateway defaults to allow for development; we'll flip it in production."** Default-deny is the default, period. Dev environments that default-allow leak dev-only behaviours into prod incidents.
- **"The DPO signed the intake once; we're good forever."** Signing is on a record version. Changes invalidate the signature.

## What this chapter does NOT cover

- *The intake form sections and the deny semantics on incomplete forms* — [chapter 2](02-agent-registration-intake-iso-42005-shape.md).
- *The certification gate's evidence contract and re-cert triggers* — [chapter 3](03-certification-and-attestation-gate.md).
- *The production-readiness checklist's coverage flags* — [chapter 4](04-production-readiness-checklist.md).
- *The SCIM extension schema's fields* — [chapter 5](05-scim-2-0-provisioning-for-agent-identities.md).
- *The rotation and break-glass storage* — [chapter 6](06-credential-rotation-and-break-glass.md).
- *The decommission stages and the retention-transfer step* — [chapter 7](07-decommission-and-revocation-runbook.md).
- *The policy authoring that implements purpose-binding* — [mod-303](../mod-303-authorization-and-policy-as-code-for-agents).

## Summary

- [GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/) is the cross-cutting posture of this module. Its two paragraphs — by design, by default — show up as four engineering defaults: data minimisation, purpose binding, retention caps, default-deny on new domains.
- Each default is enforced in several chapters at once. The table in this chapter is the single-page lookup.
- A derived `article_25_crosswalk` artefact can be generated per agent from the real records; keep it derived, never hand-written.
- Article 25 composes with GDPR Article 35 (DPIA), EU AI Act Article 27 (FRIA), EU AI Act Article 72 (post-market monitoring logs), ISO/IEC 42005 (AI impact assessment). The intake form is deliberately a shape that can satisfy all four.
- The four defaults fire together on scope expansion attempts. The friction is deliberate — minimisation holds because expansion is expensive.

This is the last chapter of mod-305. The exercises in `exercises/` map 1:1 to chapters 2–7 and compose into the lifecycle slice of [project-302](../../projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/). Continue to [mod-306](../mod-306-human-in-the-loop-and-delegation) next.
