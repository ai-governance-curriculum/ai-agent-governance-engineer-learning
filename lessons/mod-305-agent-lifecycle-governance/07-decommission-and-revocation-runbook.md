# Decommission and revocation runbook

> **This chapter answers:** when an agent is retired — voluntarily, through expiry without renewal, or through incident-mode escalation — what exactly must be torn down, in what order, with what evidence per surface, and what retention of records survives the teardown so that the agent remains forensically reconstructable years after decommission?

## Why decommission has its own chapter

Decommission is where the entire preceding lifecycle is tested. Every short-lived credential, every SCIM target, every policy rule, every audit stream, every model-garden assignment has to be *closed* — and the closure has to be *evidenced*, because an inventory row closed without evidence is exactly the ghost account the lifecycle was designed to prevent.

Three things make decommission harder than people expect:

1. **Surface sprawl.** A modern agent touches six or more administrative surfaces. Missing one leaves a residual credential or attribute that outlives the agent.
2. **Vendor lag.** Downstream SaaS deletes are not instantaneous; some are soft-delete-then-purge; some require admin confirmation; some are governed by the vendor's own retention policy. The decommission is not complete just because the `DELETE` returned 204.
3. **Evidence retention.** The decommission removes credentials but must *preserve* the audit trail. Residual audit retention requires a lawful basis that is distinct from the operational lawful basis the agent carried.

The decommission runbook is the enumeration of surfaces, the per-surface procedure, the per-surface evidence, and the retention transfer story that carries the record forward.

## The six surfaces

Six administrative surfaces must be torn down on retirement. Each produces a signed teardown receipt. Fewer surfaces may apply to a given agent; more may apply in specific contexts. The *six listed here are the floor*.

| # | Surface | What gets torn down | Evidence of teardown |
|---|---------|---------------------|-----------------------|
| 1 | **OAuth client** | OAuth client registration with the AS; all issued tokens revoked | `revocation_receipt` from AS with client_id and timestamp |
| 2 | **SCIM accounts** | `DELETE /Users/{id}` on every target in the target set (chapter 5) | per-target `scim_delete_receipt` with target name and HTTP status |
| 3 | **MCP registry entry** | registry entry archived, gateway allow-list for the agent cleared | signed `registry_archive_receipt` |
| 4 | **Policy bundle rules** | agent-specific rules removed from the policy bundle, PDP reloaded | `policy_bundle_version` with the removal commit + PDP reload confirmation |
| 5 | **Audit retention transfer** | operational logs scheduled for purge; audit receipts transferred under residual-retention lawful basis | `retention_transfer_record` with retention clock and lawful-basis annotation |
| 6 | **Model-garden assignment** | model-garden entry removed; model-provider-side quota and key material revoked | `model_garden_removal_receipt` |

Some organisations will have additional surfaces — a secrets-manager binding, a data-catalogue asset-owner entry, an MLOps artefact repo, a ServiceNow CMDB CI, a dashboard owner. Each extra surface is added to the runbook; each gets a receipt.

## Decommission triggers

Three kinds of event start a decommission:

1. **Owner-initiated retirement.** The agent's technical owner, product owner, or risk owner requests retirement via the SoR UI. The reason is recorded (e.g., "deprecated by billing-assist-02", "no longer needed", "cost").
2. **Expiry without renewal.** The agent's certification (chapter 3) or readiness record (chapter 4) expires without a scheduled renewal. The SoR auto-opens a decommission ticket; the governance analyst reviews.
3. **Incident-mode escalation.** An incident triggers emergency retirement — the agent is a container for a compromised tool or model configuration that cannot be remediated. [mod-309](../mod-309-agent-incident-response) owns this path; this chapter owns the teardown mechanics.

Three triggers that *do not* start a decommission:

- A failed CI build for the agent's code. That is a dev issue, not a lifecycle event.
- A single red-team finding. Re-cert addresses it (chapter 3).
- A reorg. Owner changes are SCIM `PATCH` events, not decommission events.

## The runbook template

Every agent has an instantiated runbook as a sub-item of chapter 4's readiness checklist. The *template* lives here; the *instantiation* lives on the agent. A template extract:

```yaml
# decommission-runbook.yaml (template)
agent_id: __AGENT_ID__
runbook_version: "2026.1"
pre_flight:
  - verify: "agent status is 'live' or 'decommissioning' (not already 'decommissioned')"
  - verify: "triggering event recorded (owner request | expiry | incident)"
  - verify: "incident-mode frozen audit retention if this is incident-triggered"
  - notify:
      channel: "pagerduty:finance-eng-primary"
      message: "decommission starting for __AGENT_ID__"
stages:
  - stage: "halt-operations"
    actions:
      - action: "SoR sets status=decommissioning"
      - action: "runtime pauses new conversations; existing sessions allowed to drain within grace window"
      - action: "gateway blocks new scope grants to agent (deny-by-default on absence)"
  - stage: "revoke-oauth-client"
    owner: "agent-platform-engineer"
    actions:
      - action: "AS: revoke all tokens for client_id"
      - action: "AS: DELETE client_id registration"
      - produces: "oauth_revocation_receipt"
  - stage: "scim-fan-out-delete"
    owner: "agent-platform-engineer"
    actions:
      - action: "SoR DELETE /Users/{id} to each target per grace rules"
      - action: "reconciler confirms per-target 404"
      - produces: "per_target_scim_delete_receipts"
  - stage: "mcp-registry-archive"
    owner: "governance-engineer"
    actions:
      - action: "registry entry for agent-specific tool scopes archived"
      - action: "gateway allow-list reloaded"
      - produces: "mcp_registry_archive_receipt"
  - stage: "policy-bundle-removal"
    owner: "governance-engineer"
    actions:
      - action: "PR to policy repo removing agent-specific rules"
      - action: "policy-regression suite re-runs clean"
      - action: "PDP reload confirmed"
      - produces: "policy_bundle_version + pdp_reload_confirmation"
  - stage: "audit-retention-transfer"
    owner: "governance-analyst"
    actions:
      - action: "operational logs purged on their declared schedule (do not shorten)"
      - action: "audit receipts moved to residual-retention tier with lawful-basis annotation"
      - action: "data-subject-rights contact updated to the post-decommission owner"
      - produces: "retention_transfer_record"
  - stage: "model-garden-removal"
    owner: "agent-platform-engineer"
    actions:
      - action: "model-garden entry for agent removed"
      - action: "any agent-specific provider-side keys revoked"
      - produces: "model_garden_removal_receipt"
  - stage: "finalise"
    owner: "governance-analyst"
    actions:
      - action: "SoR verifies six receipts present and signed"
      - action: "SoR transitions status=decommissioned"
      - action: "inventory row closed with pointer to teardown bundle"
      - produces: "decommission_bundle"
post_decom_review:
  schedule_at: "+72h"
  attendees: ["governance-engineer", "governance-analyst", "technical-owner"]
```

The runbook is operational — a step-by-step script. The dry-run from chapter 4 exercises every stage with synthetic data; the real decommission runs the same script against real state.

## Surface-by-surface detail

### Surface 1 — OAuth client

The OAuth client is the agent's identity in the OAuth authorization layer. Revocation has two parts:

- **Revoke all existing tokens** — the AS issues a revocation for every active access and refresh token bound to this client. [RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009) is the protocol. For high-value systems, use CAEP ([mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md)) to push a revocation event to downstream resource servers that might have cached tokens.
- **Delete the client registration** — `DELETE` the client record from the AS so no new tokens can be issued even if the agent were restarted.

Receipt: a signed record from the AS with `client_id`, `revoked_at`, `tokens_revoked_count`, `remaining_cached_tokens_notified_via_caep`.

### Surface 2 — SCIM accounts

Fan out a `DELETE /Users/{id}` to every target in the agent's SCIM target set (chapter 5). The reconciler confirms per-target `404 Not Found` on subsequent `GET`. Grace hours per target (from chapter 5) are respected — a Slack target with a 72-hour grace keeps the account `active: false` for 72 hours before hard delete, to allow in-flight messages to settle.

Receipt: per-target `scim_delete_receipt { target, http_status, deleted_at }`. A target that cannot delete (vendor refusal, legal hold) opens an exception; the decommission does not finalise until the exception is resolved or the hold is lifted.

### Surface 3 — MCP registry entry

The agent-specific portion of the MCP registry is the agent's declared scope allowances per MCP server (mod-304 chapter 3). Teardown archives the entry — not deletes, to preserve the historical record — and clears the gateway's allow-list cache for the agent. Future requests from the agent (if any somehow arrive) deny by default.

Receipt: `mcp_registry_archive_receipt { agent_id, archived_at, previous_scopes[], gateway_cache_cleared_at }`.

### Surface 4 — Policy bundle rules

Policies specific to the agent are removed from the policy repo. The policy-regression suite re-runs to confirm no fixture that referenced the agent now fails erroneously (orphan fixtures are themselves a finding — see chapter 8 on default-deny). The PDP reloads with a new bundle version; the reload is confirmed.

Receipt: `policy_bundle_removal_receipt { bundle_version_before, bundle_version_after, commit_sha, pdp_reload_confirmed_at }`.

### Surface 5 — Audit retention transfer

This is where the decommission is subtle. We are tearing down the *operational* identity but *retaining* the audit trail. Two retention clocks run simultaneously:

- **Operational logs** — short retention (per the intake form, e.g., 30 days). These continue to purge on their existing schedule. Do not shorten.
- **Audit receipts** — long retention (e.g., 24 months per EU AI Act Article 72 default, or longer per organisation policy). These are *not* purged at decommission. They transfer to a residual-retention tier with:
  - A lawful-basis annotation (typically "legal obligation" and / or "legitimate interest in post-market monitoring") distinct from the operational lawful basis the agent carried.
  - A data-subject-rights contact that remains reachable after the agent is gone.
  - A transfer-document showing the receipts' chain of custody.

Receipt: `retention_transfer_record { operational_purge_schedule, audit_retention_floor, lawful_basis, dsr_contact, custody_notes }`.

Decommission without an explicit retention-transfer step is the common source of post-decommission disputes — the operational owner thought the audit retention ended; the DPO thought it continued; neither can produce the record a regulator asks for.

### Surface 6 — Model-garden assignment

The agent's assignment in the organisation's model garden ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) touches tiering per model family) is removed. Any provider-side keys specific to the agent are revoked (e.g., a dedicated Anthropic API key, a provisioned throughput assignment, a per-agent quota). Model-provider-side audit continues per the provider contract.

Receipt: `model_garden_removal_receipt { model_family, keys_revoked[], provider_notified_at }`.

## Timings and ordering

Order matters. Some operations must precede others:

- **Halt operations first.** Without pausing new traffic, the fan-out races against the agent's own activity.
- **OAuth revocation before SCIM delete.** Revoking at the AS invalidates tokens that might still be in flight; the downstream `DELETE` then operates on a quiet target.
- **MCP registry archive before policy bundle removal.** Keep the gateway denying while policy rules are being removed so there is no ordering gap where an agent could call a tool with stale policy.
- **Audit retention transfer before status transitions to decommissioned.** The retention story must be in place before the inventory row is closed — reopening to fix retention later is painful.
- **Model-garden removal can parallelise the SCIM fan-out.** Independent surfaces.

Timings target SLOs by tier:

| Tier | Full decommission SLO | Owner |
|------|-----------------------:|-------|
| 1 | 15 minutes | governance-analyst + agent-platform-engineer |
| 2 | 1 hour | governance-analyst |
| 3 | 24 hours | governance-analyst |
| 4 | 72 hours | governance-analyst |

An incident-triggered decommission is always tier-1 SLO regardless of the agent's nominal tier.

## The teardown bundle

Collect the six receipts (plus any extras) into a single signed bundle:

```json
{
  "record_type": "decommission-bundle",
  "record_version": "2026.1",
  "agent_id": "billing-assist-01",
  "triggering_event": "owner-initiated-retirement",
  "started_at": "2026-12-20T08:00:00Z",
  "completed_at": "2026-12-20T08:52:00Z",
  "receipts": {
    "oauth_client":        {"sha256": "...", "uri": "s3://decom/billing-assist-01/oauth.json"},
    "scim_targets":        {"sha256": "...", "uri": "s3://decom/billing-assist-01/scim.json"},
    "mcp_registry":        {"sha256": "...", "uri": "s3://decom/billing-assist-01/mcp.json"},
    "policy_bundle":       {"sha256": "...", "uri": "s3://decom/billing-assist-01/policy.json"},
    "retention_transfer":  {"sha256": "...", "uri": "s3://decom/billing-assist-01/retention.json"},
    "model_garden":        {"sha256": "...", "uri": "s3://decom/billing-assist-01/model-garden.json"}
  },
  "signatories": [
    {"role": "governance-engineer", "signed_at": "2026-12-20T08:55:00Z"},
    {"role": "governance-analyst",  "signed_at": "2026-12-20T08:54:00Z"},
    {"role": "dpo-finance",         "signed_at": "2026-12-20T08:53:00Z"}
  ],
  "post_decom_review_scheduled_at": "2026-12-23T15:00:00Z"
}
```

The bundle is the artefact an auditor reads to answer "was this agent actually retired?" A bundle with a missing receipt is a decommission that did not complete.

## Post-decommission state

After the bundle lands and the status transitions to `decommissioned`:

- The inventory row is closed — but not deleted. The row remains visible to the analyst and the DPO. Historical lookups ("what did this agent do between dates X and Y?") must still succeed.
- The audit trail continues on its retention schedule. Access to historical receipts is governed by a specific break-glass policy for forensic access.
- Re-use of the `agent_id` is prohibited for a cooling-off period (e.g., 12 months) — a new agent with the same name creates confusion in audit queries.
- The post-decommission review happens on schedule. Its output is a short retrospective: did decommission complete within SLO, were any surfaces exceptional, is there a runbook improvement.

## The three decommission failure modes to design against

1. **Partial decommission.** Five surfaces receipted, one missing. The decommission does not complete. The inventory row stays in `decommissioning`. The analyst escalates; the engineer decides whether the missing surface is a runbook gap or an operational failure.
2. **Phantom receipt.** A receipt returned `204 No Content` but a subsequent reconciliation finds the account still active (vendor soft-delete that failed to purge). The reconciler surfaces it; the surface re-runs; the receipt is re-signed.
3. **Audit retention drift.** Operational logs purged, audit receipts also purged, no retention-transfer record. Discovered only when a regulator asks. The avoidance is the explicit retention-transfer stage in the runbook.

## Incident-mode decommission

When decommission is incident-triggered ([mod-309](../mod-309-agent-incident-response)), two deltas apply:

- **Audit retention is frozen before anything else.** No rolling expiry while an investigation is open.
- **SLOs are tightened to tier-1** regardless of the agent's nominal tier.
- **The signatories expand** — an incident commander countersigns the bundle in addition to the usual three.

Incident-mode decommission does not skip any surface — the surface list is identical; the clock and the signatories are different.

## The running example — `billing-assist-01` retirement

A hypothetical retirement of `billing-assist-01` (replaced by a successor `billing-assist-02`):

- Owner files retirement in SoR; triggering event recorded as "deprecated by billing-assist-02".
- Halt: SoR sets `status=decommissioning`; runtime pauses new conversations; existing sessions drain within 30 minutes.
- OAuth: AS revokes 142 active tokens, deletes client `agent-billing-assist-01`. Receipt signed at 2026-12-20T08:12Z.
- SCIM: `DELETE` fans out to Snowflake (immediate), Looker (immediate), Zendesk (grace 24h → scheduled hard delete), Slack-finance (grace 72h → scheduled hard delete). Immediate receipts signed; delayed receipts signed when the vendor confirms purge.
- MCP registry: entry archived; gateway cache cleared. Receipt signed at 2026-12-20T08:20Z.
- Policy bundle: PR merged removing agent-specific rules; regression 420/420 pass; PDP reloads bundle v4. Receipt signed at 2026-12-20T08:30Z.
- Retention: operational logs purge on 30-day schedule as before; audit receipts transferred to residual-retention tier with lawful-basis `legal obligation — EU AI Act Art 72`; DSR contact updated to `privacy-request@corp.example.com`. Record signed at 2026-12-20T08:45Z.
- Model-garden: entry removed; the agent's dedicated throughput allocation returns to the pool. Receipt signed at 2026-12-20T08:50Z.
- Finalise: bundle assembled, three signatories sign at 2026-12-20T08:55Z. SoR transitions `decommissioning → decommissioned`.
- Post-decom review on 2026-12-23: decommission within tier-2 SLO (52 minutes vs 60-minute target), one observation — Zendesk's grace-period delete took 28 hours (4-hour overrun) because the vendor's purge job runs daily — runbook updated to document the vendor's purge window.

## Anti-patterns

- **"We'll clean up the orphan accounts later."** "Later" is when the OWASP NHI1 finding writes itself. The runbook is the concurrent close-out.
- **"Decommission is deleting the OAuth client."** The OAuth client is one of six surfaces.
- **"We purged all logs on decommission."** You purged the audit trail. If a regulator asks for evidence, you can't produce it. Operational logs and audit receipts have different retentions and the decommission respects both.
- **"The receipt is a Slack message."** A signed JSON record. Not a message.
- **"Incident decommission is faster because we skip steps."** No — incident decommission is faster because the clock is tighter and the signatories expand. Every surface still runs.
- **"We'll re-use the `agent_id` for the successor to keep links clean."** Links are not clean; the audit history of two agents merges. Cooling-off period for IDs.

## What this chapter does NOT cover

- *The SCIM provisioning that set up the target set in the first place* — [chapter 5](05-scim-2-0-provisioning-for-agent-identities.md).
- *The audit stream and action-receipt schema the retention transfer references* — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- *The incident-response procedures that may trigger an emergency decommission* — [mod-309](../mod-309-agent-incident-response).
- *The authoring of the policy rules that are removed in surface 4* — [mod-303](../mod-303-authorization-and-policy-as-code-for-agents).

## Summary

- Decommission tears down six administrative surfaces at minimum — OAuth client, SCIM accounts, MCP registry entry, policy bundle rules, audit retention transfer, model-garden assignment — each with a signed receipt.
- Order matters: halt first, then OAuth revocation, then SCIM delete, then MCP registry, then policy bundle, then retention transfer, then model garden. Audit transfer precedes `decommissioned` status.
- Tier-driven SLOs: tier-1 15 min, tier-2 1 h, tier-3 24 h, tier-4 72 h. Incident-triggered decommission always runs at tier-1 SLO.
- The output is a signed decommission bundle with the six receipts. A missing receipt means the decommission is not complete.
- Retention of audit records survives decommission under an explicit lawful-basis annotation. The inventory row is closed but not deleted; the `agent_id` cools off for 12 months.
- Design against three failure modes: partial decommission, phantom receipts, audit retention drift.

Continue to [chapter 8](08-gdpr-article-25-privacy-by-design-defaults.md) for the GDPR Article 25 privacy-by-design posture — reading back through every chapter's schema to mark the specific fields that satisfy data minimisation, purpose binding, retention caps, and default-deny.
