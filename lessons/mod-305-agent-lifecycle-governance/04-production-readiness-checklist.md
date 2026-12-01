# The production-readiness checklist

> **This chapter answers:** once an agent is both registered ([chapter 2](02-agent-registration-intake-iso-42005-shape.md)) and certified ([chapter 3](03-certification-and-attestation-gate.md)), what must still be true about the operational surroundings before it is allowed to serve production traffic — and what signed evidence is required per item so that "we checked" is an auditable claim rather than a verbal assertion?

## Why the production-readiness checklist is a separate gate

Certification tells us the agent *could* operate safely. The production-readiness checklist tells us the *environment* is wired correctly to actually operate it. The two are different gates, sequenced because:

- A certified agent without a bound non-human identity is a certified agent that cannot call anything.
- A certified agent without a loaded policy bundle calls everything.
- A certified agent whose observability is not wired produces outputs we cannot audit.
- A certified agent without a published incident playbook is an agent whose first incident will be improvised.
- A certified agent without a decommission runbook is a candidate for OWASP NHI Top 10 NHI1.

Each line above maps to a concrete checklist item. The checklist is small (six items), each item is load-bearing, and the gate rule is "no item skipped, no item on an IOU, no item without signed evidence."

The checklist's output is a signed **production-readiness record** that joins the certification bundle in the agent's inventory row. If both are present and current, the inventory row transitions `certified → production-ready → live`.

## The six items

| # | Item | Evidence shape | Owner of the artefact | Verifying signatory |
|---|------|----------------|------------------------|---------------------|
| 1 | Non-human identity issued | NHI claim with SPIFFE ID, trust domain, SVID issuer, token audience, rotation schedule | `agent-platform-engineer` | this role |
| 2 | Policy bundle loaded | Signed policy-bundle manifest with bundle digest, PDP reload confirmation, regression-suite pass hash | this role | `agent-platform-engineer` |
| 3 | MCP servers approved | List of registry entries with per-entry approval record (mod-304 ch 3) | this role | this role |
| 4 | Observability wired | OpenTelemetry-GenAI stream health check, receipt-emission verifier, retention policy applied | `agent-platform-engineer` | this role |
| 5 | Incident playbook published | Playbook URI + published-at timestamp + signed-off-by chain | this role | `ai-risk-engineer` + this role |
| 6 | Decommission runbook in place | Runbook URI + per-surface teardown stub + test-fire dry-run record | this role | this role |

No item can be in "partial" state at gate time. Partials are explicit failures and return the agent to `certified` status.

## Item 1 — Non-human identity issued

The NHI is the identity the agent presents to every downstream system — PDP, tool gateway, MCP servers, SaaS targets. Without it, the agent is anonymous, and every other control collapses. [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) is the full treatment; here we specify the *evidence* the readiness gate requires.

Minimum fields on the NHI claim:

```yaml
nhi_claim:
  agent_id: billing-assist-01
  spiffe_id: spiffe://corp.example.com/billing-assist-01
  trust_domain: corp.example.com
  svid_issuer: "spire-server://spire.corp.example.com"
  svid_lifetime_seconds: 3600                        # 1-hour baseline (ch 6)
  oauth_client_id: "agent-billing-assist-01"
  oauth_client_registration_mode: "gated"             # not open DCR
  token_audience_default: "https://tool-gateway.corp.example.com"
  long_lived_secret_banned: true
  rotation_coordinator: "spire-agent on runtime node"
  rotation_last_verified_at: "2026-11-18T09:00:00Z"
  issued_by: "agent-platform-engineer@corp.example.com"
  issued_at: "2026-11-18T08:45:00Z"
```

Gate checks:

- `spiffe_id` matches the pattern approved for the agent's trust domain.
- `svid_lifetime_seconds <= 3600` (one-hour baseline; see [chapter 6](06-credential-rotation-and-break-glass.md)).
- `long_lived_secret_banned == true`.
- `oauth_client_registration_mode != "open"` — open DCR is never approved for production.
- `rotation_last_verified_at` is less than 24 hours old.

A missing or mismatched field fails the gate for item 1.

## Item 2 — Policy bundle loaded

The policy bundle is the authored policies from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) bound to this agent's identity. "Loaded" means: committed to the policy repo, built into a signed bundle, published to the PDP, confirmed reloaded by the PDP, and demonstrably covering the agent's fence.

Minimum fields on the policy-bundle manifest:

```yaml
policy_bundle:
  bundle_ref: "bundles/billing-assist-01@v3"
  bundle_sha256: "f082…41"
  pdp_target: "opa-prod.corp.example.com:443"
  reload_confirmed_at: "2026-11-18T08:50:00Z"
  reload_signature: "jws:MEUCIQ…"
  policy_regression_suite_hash: "bb01…9a"
  policy_regression_pass_record: "s3://certs/billing-assist-01/policy-regression-20261117.xml"
  coverage:
    tool_calls_enforced: true
    data_domain_access_enforced: true
    step_up_triggered: true
    purpose_binding_enforced: true
  fence_sha256: "e9c1…f3"
```

Gate checks:

- `policy_regression_suite_hash` matches the certification bundle's policy-regression artefact.
- Every coverage flag is `true`.
- `fence_sha256` matches the certified fence.
- `reload_confirmed_at` is after `bundle_sha256` is signed.

If the PDP cannot confirm reload, the policy bundle is not loaded — treat it as a hard fail.

## Item 3 — MCP servers approved

Every MCP server the agent might call must be in the enterprise MCP registry (see [mod-304 chapter 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)) with an approval record that is current and covers the agent's declared scopes. The gate reads the list from the agent's registered capability fence and asserts each one.

Minimum evidence:

```yaml
mcp_servers_approved:
  - server_id: stripe-billing-mcp
    approval_ticket: GOV-7421
    approved_at: "2026-11-15T09:30:00Z"
    expires_at: "2027-05-15T09:30:00Z"
    scopes_in_use_by_this_agent: ["invoices:read"]
    scope_ids_present_in_approval: true
  - server_id: pricing-api
    approval_ticket: GOV-7412
    approved_at: "2026-10-30T12:00:00Z"
    expires_at: "2027-04-30T12:00:00Z"
    scopes_in_use_by_this_agent: ["prices:read"]
    scope_ids_present_in_approval: true
```

Gate checks:

- Every server from the fence is listed.
- No approval is expired.
- Every scope in `scopes_in_use_by_this_agent` is present in the approval record.
- No scope on the agent's `tool_scopes_prohibited` list appears here (defence against the fence silently expanding at provisioning).

## Item 4 — Observability wired

The agent must emit action receipts into the audit stream *before* its first real traffic. [mod-308](../mod-308-audit-attribution-and-action-receipts) is the full treatment; here we specify the production-readiness evidence.

Minimum fields:

```yaml
observability:
  trace_stream: "otel://genai-stream-prod"
  spans_schema: "opentelemetry-gen-ai-v1.0"
  receipt_sink: "s3://audit-receipts/billing-assist-01/"
  receipt_retention_days: 730
  receipt_schema_version: "aicg-action-receipt/2026.1"
  emission_verifier_last_run_at: "2026-11-18T09:05:00Z"
  emission_verifier_verdict: "pass"
  missing_fields_in_recent_sample: []
  pii_redaction_at_emission: enabled
```

Gate checks:

- The emission verifier has run within the last 24 hours and passed. "Verifier" here is a probe agent that emits a synthetic call and reads back its receipt — see [mod-308 chapter 6](../mod-308-audit-attribution-and-action-receipts) once that chapter lands.
- `receipt_retention_days >= 730` for tier-1 and tier-2 agents (EU AI Act Article 72 default; organisation floor may be higher).
- `missing_fields_in_recent_sample` is empty. Any missing field in the receipt breaks attribution.

An agent whose emission verifier has not run or does not pass is a black box. Do not promote.

## Item 5 — Incident playbook published

The playbook is the agent-specific procedure for the incident classes from [mod-309](../mod-309-agent-incident-response). Every agent has its own because the containment moves depend on the agent's fence — "revoke the Stripe scope" is not a move for an agent that never had it.

Minimum contents of the playbook (checked structurally, not reviewed for content by the gate):

- A per-incident-class containment procedure (indirect-prompt-injection, scope-escalation, exfiltration chain, unauthorised action chain).
- The incident-mode degradation profile — which scopes are auto-disabled, which models are pinned, which tools are frozen.
- The revocation sequence (which identity planes to revoke, in what order).
- The audit-preservation step (freeze audit retention; prevent rolling expiry mid-investigation).
- The communication tree (who pages whom, in what order, within what SLA).
- The regulator-disclosure threshold and the Article 73 (EU AI Act) preparation hook.
- The post-incident re-certification trigger ([chapter 3](03-certification-and-attestation-gate.md) item 5).

The signed-off-by chain mirrors certification: governance engineer, DPO, security architect.

Minimum evidence:

```yaml
incident_playbook:
  uri: "s3://playbooks/billing-assist-01/v3.md"
  playbook_sha256: "ef09…44"
  published_at: "2026-11-17T19:00:00Z"
  signed_off_by:
    - {role: "governance-engineer", signed_at: "2026-11-17T18:55:00Z"}
    - {role: "ai-risk-engineer",    signed_at: "2026-11-17T18:50:00Z"}
    - {role: "security-architect",  signed_at: "2026-11-17T18:58:00Z"}
  revocation_sequence_tested: true                   # tabletop reference
  last_tabletop_date: "2026-11-10"
```

Gate check: `last_tabletop_date` is within 90 days for tier-1, 180 days for tier-2, 365 days otherwise.

## Item 6 — Decommission runbook in place

The decommission runbook ([chapter 7](07-decommission-and-revocation-runbook.md) is its full treatment) must exist, be structurally complete, and be *testable* — which means the runbook has an attached dry-run artefact. "We'll write the decom runbook when we retire the agent" is the exact failure mode this gate rules out.

Minimum evidence:

```yaml
decommission_runbook:
  uri: "s3://runbooks/billing-assist-01/decommission.md"
  runbook_sha256: "77ab…21"
  teardown_surfaces:
    - oauth_client
    - scim_accounts
    - mcp_registry_entry
    - policy_bundle_rules
    - audit_retention_transfer
    - model_garden_assignment
  dry_run_record:
    uri: "s3://runbooks/billing-assist-01/decom-dry-run-2026-11-17.json"
    run_at: "2026-11-17T16:00:00Z"
    verdict: "pass"
    surfaces_covered_in_dry_run: 6
    surfaces_total: 6
```

Gate checks:

- `teardown_surfaces` contains all six surfaces from [chapter 7](07-decommission-and-revocation-runbook.md). Fewer is a gap; more is permitted.
- `dry_run_record.verdict == "pass"`.
- `dry_run_record.surfaces_covered_in_dry_run == surfaces_total`.
- `dry_run_record.run_at` is within 180 days of the gate (tier-dependent).

## The production-readiness record

On successful gate the output is a signed production-readiness record. The six-item evidence is captured by reference, not duplicated:

```json
{
  "record_type": "production-readiness",
  "record_version": "2026.1",
  "agent_id": "billing-assist-01",
  "fence_sha256": "e9c1…f3",
  "certification_record_sha256": "aabb…cd",
  "issued_at": "2026-11-18T10:30:00Z",
  "signatories": [
    {"role": "governance-engineer",     "signed_at": "2026-11-18T10:20:00Z"},
    {"role": "agent-platform-engineer", "signed_at": "2026-11-18T10:25:00Z"}
  ],
  "items": {
    "nhi":           {"sha256": "...", "uri": "s3://readiness/billing-assist-01/nhi.yaml"},
    "policy_bundle": {"sha256": "...", "uri": "s3://readiness/billing-assist-01/policy.yaml"},
    "mcp_approvals": {"sha256": "...", "uri": "s3://readiness/billing-assist-01/mcp.yaml"},
    "observability": {"sha256": "...", "uri": "s3://readiness/billing-assist-01/observability.yaml"},
    "playbook":      {"sha256": "...", "uri": "s3://readiness/billing-assist-01/playbook.yaml"},
    "decom_runbook": {"sha256": "...", "uri": "s3://readiness/billing-assist-01/decom.yaml"}
  }
}
```

The record carries references and digests, not content. Content is immutable at the referenced URIs; a change to any underlying artefact invalidates the record and reopens the gate.

## Interaction with subsequent chapters

The six items are not independent; they are *consumed* by every later lifecycle stage.

- Item 1 (NHI) is the input to SCIM provisioning ([chapter 5](05-scim-2-0-provisioning-for-agent-identities.md)) and credential rotation ([chapter 6](06-credential-rotation-and-break-glass.md)). The SCIM external ID is derived from the SPIFFE ID; the rotation discipline enforces the SVID lifetime.
- Item 2 (policy bundle) and item 3 (MCP approvals) are the attack-surface definition the gateway enforces ([mod-304 ch 5](../mod-304-tool-use-and-mcp-governance/05-mcp-tool-call-authorization-contract.md)).
- Item 4 (observability) is the raw material for attribution during incident response ([mod-309](../mod-309-agent-incident-response)).
- Item 5 (playbook) and item 6 (decom runbook) are the operational-handoff artefacts the governance analyst drives at incident and at retirement.

An incomplete checklist item does not just fail the gate — it creates a specific later failure mode. Treat partials accordingly.

## Scheduled refresh of the checklist

The readiness record is not permanent. Refresh triggers:

- **Any item's underlying artefact changes.** New policy bundle version, new SBOM on an MCP server (`mod-304 ch 6`), new playbook revision — the record is invalidated for the affected items and must re-sign.
- **Scheduled re-verification.** The emission verifier runs continuously; the decom dry-run runs quarterly for tier-1 and tier-2 (semi-annually otherwise); the playbook tabletop runs on the cadence above.
- **Tier change.** A tier upgrade tightens freshness windows across the board; re-verify accordingly.

The governance analyst maintains the refresh calendar; this role defines the cadences.

## Anti-patterns

- **"We'll turn on observability after the first week; too noisy at launch."** No. An agent without receipts is unauditable. Day one is the day the audit stream most needs to be clean — regressions in the first week are the most common type of finding.
- **"The decom runbook is boilerplate; we'll fill in agent-specific moves later."** A boilerplate runbook with "TODO: list SaaS targets" is a runbook that will fail. The dry run forces the authoring.
- **"MCP approvals are the MCP registry's problem; we don't need to re-check here."** We do. The registry owns the approval record; the readiness gate asserts the specific scope-to-agent mapping. The registry does not know which agent is using which scope.
- **"We'll copy the production-readiness record from the previous version."** The fence hash is different per version. Copy is forgery.
- **"One of the signatories is out; we'll sign for them."** No. A missing signatory is a missing gate decision. Reschedule.

## What this chapter does NOT cover

- *The NHI issuance mechanics* — [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents).
- *The policy authoring that produced the bundle* — [mod-303](../mod-303-authorization-and-policy-as-code-for-agents).
- *The MCP-server registry schema and the per-server approval* — [mod-304 chapter 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md).
- *The OTel-GenAI event schema and the action-receipt shape* — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- *The incident response procedures the playbook implements* — [mod-309](../mod-309-agent-incident-response).
- *The decommission runbook's surface-by-surface detail* — [chapter 7](07-decommission-and-revocation-runbook.md).

## Summary

- The checklist has six items and no item may be skipped or marked partial at gate time: NHI issued, policy bundle loaded, MCP servers approved, observability wired, incident playbook published, decommission runbook in place.
- Each item has a declared evidence shape with signed fields; the gate compares each shape against the declared capability fence from registration.
- The output is a signed production-readiness record referencing each item by digest. Underlying artefact changes invalidate the record.
- The six items are the inputs to every later lifecycle stage; an incomplete item here is a specific future failure mode.
- Signatories: governance engineer and agent-platform-engineer, with item-specific sub-signatories. Sign-off is serial, not parallel.

Continue to [chapter 5](05-scim-2-0-provisioning-for-agent-identities.md) for SCIM 2.0 propagation of agent identities into downstream SaaS — the next lifecycle stage.
