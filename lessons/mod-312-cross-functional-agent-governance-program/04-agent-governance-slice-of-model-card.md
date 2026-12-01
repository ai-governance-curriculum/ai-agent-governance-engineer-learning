# Authoring the agent-governance slice of a model / system / dataset card

> **This chapter answers:** when the organisation publishes a model card, a system card, or a dataset card for an agent system — internally or externally through a format like the Hugging Face model card — what are the agent-governance-specific sections the engineer in this role is responsible for, how are they shaped so that they compose cleanly with the model-side and data-side sections other roles write, and what is the publication contract that lets a reader anywhere in the organisation or outside it find the information they need?

## Why the governance slice has to exist as its own thing

[Mitchell et al. — *Model Cards for Model Reporting* (2019)](https://arxiv.org/abs/1810.03677) established the model-card shape: intended use, factors, metrics, evaluation data, training data, quantitative analyses, ethical considerations, caveats and recommendations. That shape was built for a *model* — a static trained artefact. [Hugging Face's model-card format](https://huggingface.co/docs/hub/en/model-cards) made that shape canonical for the open-model ecosystem.

An **agent** is not a model. An agent is a composition of a model (one or more), a set of tools, an identity profile, an authorization contract, an oversight posture, an incident history, and a lifecycle state. A model card alone does not describe an agent. A system card ([Anthropic's Claude system card](https://www-cdn.anthropic.com/) family, [OpenAI's GPT-4 system card](https://cdn.openai.com/papers/gpt-4-system-card.pdf), [Google DeepMind's Gemini system card](https://deepmind.google/) family) extends the model card with system-level considerations, but each vendor's format is bespoke and does not carry the agent-governance primitives from the preceding modules of this track.

The agent-governance slice is the deliberately-named extension that packages the preceding modules' artefacts into the card format a non-engineer reader can consume. It is not a replacement for the Hugging Face model card; it is an additional named section that composes onto it. An organisation can publish an agent on Hugging Face's card format with the agent-governance slice inside the existing `Additional Information` block, or carry the slice in an internal card format whose structure matches. The slice is schema-neutral; the content is what this chapter specifies.

A durable observation about this work: **the governance slice is the single artefact external readers go to when they want to know how your organisation governs this agent**. A procurement reviewer at a prospective customer, a researcher writing a comparability paper, a regulator preparing a preliminary question, an acquiring organisation performing diligence, all land on the card first. The slice needs to carry enough honest detail that a careful reader can reconstruct the governance posture without further asking.

## The six governance-slice sections

The slice has six named sections. Each section is authored by this role and reviewed by one or more peer / adjacent roles before publication. The sections map directly to the six operating cadences from [chapter 2](02-program-charter-and-cadences.md) and the six control-plane surfaces from the preceding modules.

| # | Section | What it describes | Owner | Reviewers |
|---|---------|-------------------|-------|-----------|
| 1 | **Identity profile** | How this agent authenticates, its DPoP / mTLS posture, its SPIFFE identity, its delegation chain, its token-exchange profile | This role | agent-platform-engineer, security |
| 2 | **Scope and tier** | What the agent is deployed for, the explicit `in_scope` / `out_of_scope` capability fence, its tier under mod-307 | This role | product, ai-risk-engineer |
| 3 | **Approval workflow** | The intake, certification-gate, council-approval history that produced the current deployment state; current `approved_by` chain | This role | ai-governance-analyst, legal |
| 4 | **Audit retention** | The action-receipt schema, the retention duration, the regulator-facing evidence contract, the OTLP-GenAI stream pointer | This role | legal (retention), DPO |
| 5 | **Incident history** | Every incident involving this agent, classified per mod-309 taxonomy, with RCA references, regression-fixtures back-fed | This role | security-secops |
| 6 | **Decommission runbook** | The specific teardown bundle that would land at end-of-life, the credential-revocation plan, the retention disposition | This role | agent-platform-engineer, DPO |

Four cross-cutting fields apply to all six sections:

- **`last_reviewed`** — the date the section was last reviewed by its owner.
- **`next_review_due`** — refresh deadline (90 days max for live agents).
- **`signed_by`** — the engineer's ES256 signature covering the section.
- **`countersigned_by`** — reviewer signatures (one per listed reviewer).

A section without a signature block is a draft. A card with any draft section is a card that cannot be published externally.

## The card header — composition with the model card

Before the six governance sections, the card header carries the composition metadata that tells a reader which model card(s) this agent-governance card is composed on top of:

```yaml
# Agent governance card — <agent-id>

aicg_card_schema: "aicg-agent-governance-slice/1"
host_card_format: "huggingface-model-card/1.1"      # or internal-equivalent
host_card_ref: "cards/host/billing-assist-eu-model-card.md"
composed_on_model_cards:
  - name: "<upstream-model-name>"
    version: "<version>"
    source: "<upstream-url>"
    sha: "<content-hash of the card as consumed>"
  - name: "<fine-tune-name>"
    version: "<version>"
    source: "<internal-ref>"
    sha: "<content-hash>"
composed_on_dataset_cards:
  - name: "<dataset-name>"
    version: "<version>"
    source: "<ref>"
    sha: "<content-hash>"
regulatory_perimeter:
  - "EU AI Act — high-risk, provider, Annex III.5(b)"
  - "Colorado SB 24-205 — consequential-decision deployer"
```

The composition metadata matters. A council member or auditor who sees "composed on model X v2.3" can walk upstream to the model card and the dataset card the model was trained on. A card without composition metadata is a card whose foundations the reader cannot inspect.

## Section 1 — Identity profile

The identity-profile section is the smallest of the six by word count but carries the most control-plane-specific detail. It names the mod-302 artefacts the agent runs on:

```markdown
## 1. Identity profile

**Owning role:** ai-agent-governance-engineer
**Last reviewed:** 2026-11-20
**Next review due:** 2027-02-18

### Authentication

- **Client-credential profile:** OAuth 2.1 confidential client, client_id `cli-agt-billing-assist-eu`, registered via Dynamic Client Registration (RFC 7591) at <issuer URL>.
- **Proof of possession:** [DPoP (RFC 9449)](https://datatracker.ietf.org/doc/html/rfc9449) with ES256 key rotation on 30-day cadence; keys never exported from the HSM-backed key store.
- **mTLS:** Not applied at this tier. (If promoted to tier-1, mTLS layered per the capability fence in the open council item cnc-2026-12-003.)
- **SPIFFE identity:** `spiffe://example-corp/agents/billing-assist-eu` — workload-attested via SPIRE on the agent-platform cluster.
- **JWT access-token profile:** Follows [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068); `act` / `may_act` claims carry the delegation chain per [mod-302 ch 5](../mod-302-non-human-identity-and-oauth-21-for-agents/).

### Delegation and token exchange

- Delegation allowed: none at this tier. Agent operates as itself only.
- Token exchange ([RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693)) enabled for downstream SaaS targets listed in section 2; `act` claim records the end-user context.
- Impersonation disabled; `may_act` absent.

### NIST SP 800-63 assurance claim

- IAL: N/A (non-human identity).
- AAL: AAL2 equivalent via DPoP.
- FAL: FAL2 via signed assertions.

### Revocation

- Credential revocation on incident: CAEP ([OpenID CAEP](https://openid.net/specs/openid-caep-specification-1_0.html)) + SSF ([OpenID SSF](https://openid.net/wg/sharedsignals/)) wired per mod-309 ch 3.
- Kill-switch: see mod-306 ch — deadman / kill-switch design.
```

A reader who has never seen the agent can, from this section alone, reproduce the identity envelope and run against it — the `client_id`, the DPoP curve, the SPIFFE URI, the token-exchange target set. A reader who is a procurement reviewer sees enough to answer "does this agent's identity envelope satisfy our minimum standard?" without needing the engineer on a call.

## Section 2 — Scope and tier

```markdown
## 2. Scope and tier

**Owning role:** ai-agent-governance-engineer
**Last reviewed:** 2026-11-20
**Next review due:** 2027-02-18

### What this agent does (scope)

Billing Assist for Zendesk drafts billing-adjustment response messages for human review before send. Deployed for customer-support agents handling tier-2 (invoice-correction, subscription-change, refund-up-to-€200) tickets. Does **not** execute refunds autonomously; human review mandatory before send.

### Explicit capability fence

The agent is **approved** to:
- Read ticket content and ticket history.
- Read customer billing records (scopes `billing:read`, `invoice:read`).
- Draft outbound messages (scope `message:draft`).
- Draft refund actions up to €200 per transaction (scope `refund:draft`); execution remains human.

The agent is **not approved** to:
- Execute any refund directly (no `refund:execute` scope).
- Modify subscription state (no `subscription:write` scope).
- Read any dispute record where `active_dispute_at > T-30d` (data-minimisation default).
- Respond to tickets in US-Colorado jurisdiction when consequential-decision classification applies (routed to human-only queue per Colorado SB 24-205 posture).

### Tier

- **Current tier:** 2 (per [mod-307 tier record](../mod-307-agent-risk-classification-and-deployment-tiering)).
- **Tier change pending council:** cnc-2026-12-003 — proposed tier-1 for auto-refunds ≤ €5.
- **Last tier review:** 2026-10-04.

### Blast-radius estimate

- Per-action: up to €200 (upper bound of draft refund); zero autonomous execution means realised per-action blast radius is near-zero.
- Daily aggregate: bounded by ticket volume (median 400 draft actions / day across EU customers).
- Reputational: customer-facing tone and content error.

### Data domains touched

- Personal data categories under GDPR: names, contact info, billing addresses, transaction history.
- Special-category data (Article 9): **none** declared; default-deny on any Article-9 domain.
- Cross-border transfer: EU → EU only at this tier; US customer handling is on a separate agent (`agt-billing-assist-us`).
```

This section is also what a procurement reviewer at a regulated customer reads first. The explicit `not approved` list is the control that lets an external reader know the fence; without it, a scope list reads as a list of capabilities with unlimited boundaries.

## Section 3 — Approval workflow

```markdown
## 3. Approval workflow

**Owning role:** ai-agent-governance-engineer
**Last reviewed:** 2026-11-20
**Next review due:** 2027-02-18

### Intake

- **Intake record id:** `intake-billing-assist-eu-2026-03`
- **Intake date:** 2026-03-14
- **ISO/IEC 42005-shape form ref:** `lifecycle-registry/intake/billing-assist-eu.yaml`
- **Analyst processor:** <analyst name>
- **Engineer reviewer:** <engineer name>

### Certification gate

- **Current certification:** `cert-billing-assist-eu-v2.3-2026-10`
- **Pass date:** 2026-10-04
- **Evidence bundle components:**
  - Safety-eval report from ai-risk-engineer (ref)
  - Red-team findings from ai-risk-engineer (ref)
  - Guardrail-effectiveness report (ref)
  - Policy-regression suite output from mod-303 (ref)
  - MCP-fixture suite output from mod-304 (ref)
- **Conditions attached at pass:** CIBA fallback for active-dispute customers (met, 2026-10-11).

### Council approvals

| Decision log entry | Date | Decision | Conditions status |
|---|---|---|---|
| `dlg-2026-10-007` | 2026-10-18 | Approved tier-2 release | Closed |
| `dlg-2026-11-002` | 2026-11-13 | Approved Zendesk MCP server onboarding | Closed |
| `dlg-2026-12-003` | pending | Tier-1 escalation for auto-refunds ≤ €5 | 3 conditions open |

### Legal review

- **Counsel:** <counsel name>, external compliance opinion dated 2026-10-10.
- **DPO sign-off:** <DPO name>, 2026-09-22 (DPIA ref).
- **Pending counsel questions:** 2 — see decision log entry `dlg-2026-12-003`.

### Approval chain for current live state

1. Intake approved by analyst — 2026-03-20.
2. Certification bundle complete — 2026-09-30.
3. Certification-gate decision signed by engineer — 2026-10-04.
4. Council approval signed by chair — 2026-10-18.
5. Platform promoted to live — 2026-10-20.
```

The approval chain is the audit-reproducibility backbone for the agent. An auditor who asks "how was this agent approved?" reads this section from top to bottom; a gap in the chain is an immediate finding.

## Section 4 — Audit retention

```markdown
## 4. Audit retention

**Owning role:** ai-agent-governance-engineer
**Last reviewed:** 2026-11-20
**Next review due:** 2027-02-18

### What is logged

Per [mod-308](../mod-308-audit-attribution-and-action-receipts) schema, every tool invocation, every draft action, every CIBA-mediated oversight event emits:

- **Action receipt** (full payload) — immutable, written to the audit log.
- **OTLP-GenAI event** — attributes documented in [OTLP-GenAI schema](https://opentelemetry.io/docs/specs/semconv/gen-ai/) (GA as of 2025); custom attributes under the `aicg.*` prefix.
- **Decision receipt** — policy decision from mod-303.
- **Consent receipt** — CIBA / step-up outcome per mod-306.

### Schema versions in use

| Receipt type | Schema version | Schema ref |
|---|---|---|
| Action receipt | `aicg.action-receipt/v1.3` | `schemas/action-receipt-v1.3.json` |
| Decision receipt | `aicg.decision-receipt/v1.1` | `schemas/decision-receipt-v1.1.json` |
| Consent receipt | `kantara-crb/1.1 + aicg/v1` | `schemas/consent-receipt-v1.json` |

### Retention

- **Hot retention (searchable):** 90 days — audit-stream platform.
- **Warm retention (restorable):** 2 years — object storage with WORM.
- **Cold retention (regulator-request):** 10 years — tape / long-term archive, immutable.
- **EU AI Act Article 72 posture:** 10-year retention satisfies Article 72 record-keeping for high-risk systems.
- **Colorado SB 24-205 posture:** 3-year retention for consequential-decision records satisfied inside the 10-year window.
- **GDPR Article 5 posture:** retention limitation is applied at the personal-data layer — the receipt payload is pseudonymised on move from hot to warm; re-identification keys are held under the DPO's key-management policy.

### Evidence contracts outward

- **Internal audit:** queries the audit stream with attribute filters; receipts are reproducible via the mod-308 reproduction-bundle contract.
- **Regulator-adjacent:** counsel receives Article 73 projection per mod-309 ch 7.
- **Customer (procurement reviewer):** data-handling attestation per mod-310 ch 7.

### Tamper evidence

- Action-receipts are chained; each receipt carries the hash of the previous. A missing or altered receipt breaks the chain and is surfaced by the nightly chain-verification job.
```

## Section 5 — Incident history

```markdown
## 5. Incident history

**Owning role:** ai-agent-governance-engineer
**Last reviewed:** 2026-11-20
**Next review due:** 2027-02-18

### Serious incidents

None to date (as of refresh date).

### Non-serious incidents

| Incident id | Date | Class | Containment MTT | RCA ref | Regression fixture back-fed |
|---|---|---|---|---|---|
| `inc-2026-07-021` | 2026-07-15 | Prompt-injection via ticket attachment | 42m | `rca/inc-2026-07-021.md` | `fixtures/prompt-inj-ticket-attach.yaml` |
| `inc-2026-09-004` | 2026-09-03 | MCP-server rate-limit misread by agent | 18m | `rca/inc-2026-09-004.md` | `fixtures/mcp-rate-limit-backoff.yaml` |

### Classification taxonomy

Follows [mod-309 ch 2](../mod-309-agent-incident-response) agent-incident taxonomy; cross-references [OWASP LLM Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and [OWASP Agentic AI threats](https://genai.owasp.org/) taxonomies.

### Article 73 posture

- No incident to date has reached the Article 73 serious-incident threshold.
- The Article 73 projection template per mod-309 ch 7 is pre-authored; counsel can file within the 72-hour window if a threshold-crossing incident arrives.

### Regression fixture back-feed

Both non-serious incidents produced regression fixtures that are now in the mod-303 policy regression suite and the mod-304 MCP-fixture suite. The weekly incident-review cadence confirms the back-feed landed.
```

The honesty of this section is its primary value. An agent card with an empty incident history that is later found to have omitted incidents is an audit finding and an ethics finding. The section is pre-authored with the fields even when the incident count is zero; a zero-count section is as much evidence as a non-zero one.

## Section 6 — Decommission runbook

```markdown
## 6. Decommission runbook

**Owning role:** ai-agent-governance-engineer
**Last reviewed:** 2026-11-20
**Next review due:** 2027-02-18

### Trigger conditions for decommission

Decommission is initiated on any of:

- Product decision to retire the capability.
- Council decision to decommission on incident-risk-acceptance that prohibits further operation.
- Regulatory finding that prohibits the current deployment.
- Expiration of certification bundle without renewal.

### Teardown bundle — what has to exist to close

Per [mod-305 ch 7](../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md), the teardown bundle contains:

1. **OAuth credential revocation receipt** — client credentials revoked at the AS; CAEP push to subscribing services; verification query returns `revoked`.
2. **SPIFFE SVID revocation receipt** — SPIRE deregistration confirmed.
3. **SCIM downstream deprovisioning receipt** — one receipt per downstream SaaS target (currently 4: Zendesk, Stripe, Intercom, internal billing-service).
4. **MCP registry entry removal receipt** — registry's agent fence record removed; MCP servers no longer honour requests from the client id.
5. **Residual audit retention record** — the audit stream retention does not stop at decommission; the retention schedule from section 4 continues to apply to the already-emitted receipts, under the legal basis documented at intake.
6. **Model weight / artifact disposition** — for internally-fine-tuned models, the weights disposition (retained, archived, deleted) is documented.
7. **Inventory row closed** — analyst closes the lifecycle-registry entry per mod-305 ch 7.
8. **Final signed teardown record** — engineer signs over the full bundle.

### Retention disposition on decommission

Receipts remain under the 10-year retention from section 4. Pseudonymisation keys are retained under the DPO's key-management policy for the duration of retention + the organisation's legal-hold policy, after which keys are destroyed. The decommission does NOT shorten retention; retention is bound by regulation and legal basis, not by operational state.

### Decommission exercise history

- **Last tabletop exercise:** 2026-09-18. Full teardown bundle simulated end-to-end on a synthetic agent; receipts emitted correctly; MTT 2h 15m.
- **Next tabletop exercise:** 2027-03-18 (quarterly cadence).
```

The decommission section exists even when decommission is not planned. It is the artefact that proves the organisation can tear the agent down cleanly — a claim external reviewers need to see substantiated, not asserted.

## Publishing through Hugging Face model-card format (or internal equivalent)

The Hugging Face model-card format accepts arbitrary additional sections. The slice composes onto it in one of two ways:

### Option A — slice embedded inside the model card

The six sections above appear as a top-level `## Agent governance` section in the Markdown model card, with the six sub-sections directly under it. The YAML frontmatter is extended with:

```yaml
---
# standard model-card frontmatter fields...
tags:
  - agentic
  - agent-governance
  - aicg-card
aicg_card_schema: "aicg-agent-governance-slice/1"
aicg_card_regulatory_perimeter:
  - "EU AI Act — high-risk, provider, Annex III.5(b)"
  - "Colorado SB 24-205"
aicg_card_tier: 2
aicg_card_last_reviewed: 2026-11-20
---
```

### Option B — slice as a separate linked card

For organisations whose model card is already rich (or externally published where adding non-standard sections is not desired), the governance slice lives at a stable URL and is linked from the model card's `Additional Information` block:

```markdown
## Additional Information

Agent governance card: [agent-governance/billing-assist-eu](https://governance.example.com/cards/billing-assist-eu)

The agent governance card documents identity profile, scope and tier,
approval workflow, audit retention, incident history, and decommission
runbook, per the AICG agent-governance-slice schema v1.
```

Internal cards follow Option A by default; externally-published cards follow Option B to preserve the Hugging Face card's canonical shape.

### Internal-equivalent formats

Organisations that do not publish on Hugging Face still need a card format. Two common choices:

- **Credo AI Use Case Registry / Governance Suite** carries its own card shape; the slice's six sections map onto it.
- **ServiceNow AI Control Tower / Governance Suite** supports attribute extension; the slice's fields can be stored as custom attributes.
- **Internal wiki format** is acceptable if the wiki page carries the same six sections, schema version, signature block, and review-due metadata — the format is less important than the schema fidelity.

The slice is format-portable by design. What matters is the schema, not the rendering.

## Review discipline — who reviews each section

Publication is not solo. Each section is reviewed by at least one peer role before signature:

| Section | Reviewer role | Review focus |
|---|---|---|
| Identity profile | `agent-platform-engineer` + security | Technical correctness; threat-model sanity |
| Scope and tier | product + `ai-risk-engineer` | Capability-fence accuracy; blast-radius sanity |
| Approval workflow | `ai-governance-analyst` + legal | Chain completeness; legal-review completeness |
| Audit retention | legal + DPO | Retention legal basis; pseudonymisation adequacy |
| Incident history | security-secops | Classification accuracy; non-omission |
| Decommission runbook | `agent-platform-engineer` + DPO | Teardown completeness; retention disposition |

A section without a reviewer signature is a draft. A card that is published externally without all six reviewer signatures is a card whose governance claim is thin.

## The 90-day refresh

Every live agent's card is refreshed at least every 90 days. The refresh:

1. Walks every field marked `last_reviewed` and confirms the referenced upstream artefact (policy bundle version, tier record, certification bundle, incident list) is current.
2. Adds any new incident to section 5, even when non-serious.
3. Reviews the pending council items' effect on sections 2–3.
4. Re-signs the card.
5. Updates the programme record's `agent_cards.index` block.

A card older than 90 days is flagged on the programme-health slide ([chapter 3](03-governance-council-pre-read-one-pager-decision-log.md)) and in the CI gate. Silent card aging is the failure mode this cadence prevents.

## Honesty discipline — what not to omit

The card is only as good as its honesty. Specifically:

- **Do not omit incidents** — including non-serious ones. A card with a clean incident history that is later found to have omissions is an evidentiary failure.
- **Do not soften the capability fence.** The `not approved` list is the control a reader needs; a card with only "approved" scopes implies unlimited boundaries.
- **Do not paper over pending council items.** A card that says "tier 2" with no reference to the pending tier-1 escalation is a card that hides a known governance motion.
- **Do not claim retention that is not enforced.** A 10-year retention claim without the WORM contract and the chain-verification job is paper retention.
- **Do not claim counsel review that did not occur.** The approval-workflow section is the one most often found insufficient on audit; counsel review dates must be real.
- **Do not inherit upstream model-card claims without composition metadata.** A card that silently inherits an upstream model's claims about safety is a card that misrepresents its own composition. The `composed_on_model_cards` block is the control.
- **Do not publish before all six sections are signed.** A card with a draft section is not a card.

## Anti-patterns

- **Card is a marketing document.** A card that reads as positioning rather than evidence has missed the purpose. External readers see the marketing immediately; the credibility loss is immediate.
- **Governance slice collapsed into "ethics considerations."** The standard model-card ethics-considerations section is for *model-level* ethical concerns; it is not a place to hide the entire agent-governance envelope.
- **No tier on the card.** Tier is a cross-cutting field every external reader needs; omitting it to avoid the appearance of risk categorisation is itself a governance posture choice the organisation has to make deliberately, not by accident.
- **One card per model, not one per agent.** A single model card covering multiple agents composed on the same model fails the rule that the agent is the governed object. One card per agent; cards cross-reference the shared model card.
- **Composition metadata missing.** A card without upstream `composed_on_model_cards` refs is a card whose reader cannot walk to the model's own claims. Composition is the integrity line.
- **Internal-only card for an externally-shipped agent.** An agent whose customers can read its behaviour but whose governance card is not available for inspection fails the baseline transparency obligation.
- **Signature block absent.** An unsigned card is a draft. CI gates on this.

## What this chapter does NOT cover

- **The pre-read / one-pager / decision log that references the card** — [chapter 3](03-governance-council-pre-read-one-pager-decision-log.md).
- **The handoff contracts that feed card content from peer roles** — [chapters 5–6](05-handoff-contracts-with-analyst-and-risk-engineer.md).
- **The audit-retention engineering substrate** — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **The incident taxonomy** — [mod-309](../mod-309-agent-incident-response).

## Summary

- The agent-governance slice is the deliberately-named extension that packages the preceding modules' artefacts into a model / system / dataset card format a non-engineer can consume.
- Six sections compose the slice: identity profile, scope and tier, approval workflow, audit retention, incident history, decommission runbook.
- Composition metadata (`composed_on_model_cards`, `composed_on_dataset_cards`) is the integrity line that lets a reader walk to the upstream artefacts this agent runs on.
- Each section is authored by this role and reviewed by at least one peer role before signature; an unsigned section is a draft.
- The slice composes onto [Hugging Face model-card format](https://huggingface.co/docs/hub/en/model-cards) either as an embedded section (internal publication) or as a linked card (external publication); it is format-portable by design.
- The 90-day refresh cadence keeps every live agent's card current; silent aging is CI-gated.
- Honesty discipline covers: do not omit incidents, do not soften the fence, do not paper over council items, do not claim unenforced retention, do not claim un-performed counsel review.
- The card is the single artefact external readers go to when they want to know how your organisation governs this agent. Author with that reader in mind.

Continue to [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) for the handoff contracts with the `ai-governance-analyst` and the `ai-risk-engineer` — the two tracks whose operational and risk evidence feeds the card and the programme record.
