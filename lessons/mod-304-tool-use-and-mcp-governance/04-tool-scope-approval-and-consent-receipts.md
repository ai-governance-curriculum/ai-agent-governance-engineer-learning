# Tool-scope approval workflow and consent receipts

> **This chapter answers:** once the MCP server is in the registry ([chapter 3](03-enterprise-mcp-server-registry.md)), how does a NEW tool, a NEW scope, or a NEW data domain get approved, how is that approval captured as a durable receipt that an auditor can replay, and how does an unused scope get reclaimed before it becomes an incident waiting to happen?

## Why scope needs its own approval even after server approval

An MCP server approval records a specific declared surface: this manifest, these scopes, these data domains, this tier, at this moment. The real world does not hold still. A vendor adds a new tool; a product team asks for a scope the server had not previously exposed; a tool that used to search non-PII content now indexes PII. Each of those changes is a *risk delta* the server-level approval did not anticipate, and treating any of them as "already approved because the server is in the registry" is the most common governance failure mode for MCP in practice.

The approval you issued in chapter 3 covered **this specific state of the registry entry**. Any change to that state re-opens the question "would we still approve this if we saw it for the first time today?"

Three practical reasons to insist on this:

1. **Blast radius expands silently.** A new tool `send_payment` added to a server you previously approved only for `list_invoices` has entirely different consequences. Neither the server operator nor the agent builder has an incentive to notify you.
2. **Data domain crosses triggers legal and regulatory obligations.** Moving from public catalogue data to PII invokes GDPR Article 25, the EU AI Act Article 10 data-governance obligation, consent requirements under the Colorado AI Act, and often sector-specific rules. The receipt, not a Slack thread, is the record.
3. **Reclamation only works if we know what was granted.** Idle-scope reclamation (later in this chapter) needs a specific `granted_at` and `last_used_at`. The receipt is where that comes from.

## The three delta classes

Not every change is the same severity. Distinguish them explicitly so the workflow can route correctly.

### Delta class A — new tool on an existing server

The server's `tools/list` response now returns a tool not in the approved manifest.

- Example: billing MCP previously approved with `{list_invoices, create_invoice}`; the server now also advertises `issue_refund`.
- Governance stance: treat as a **manifest delta** against the registry entry. The registry entry's `tool_manifest_ref.digest` has changed; the entry re-enters the approval workflow at stage 2 of chapter 3's intake.
- The gateway continues to deny calls to `issue_refund` until the approval lands and the registry publishes a new signed bundle.

### Delta class B — new scope on an existing tool

The tool is the same; a new OAuth scope has been added to the tool's required-scope list or to the PRM's `scopes_supported`.

- Example: `issue_refund` previously required `refunds:write`; now additionally requires `customers:write` to tag the customer record.
- Governance stance: treat as a **scope delta**. The registry entry's `scopes[]` block changes. The approval reviews the broader token the AS will now mint for this tool call.
- The gateway denies any token-exchange request (RFC 8693) that would mint `customers:write` for this tool until the registry is updated.

### Delta class C — new data domain reached by an existing scope

Nothing in the declared surface has changed, but the effective data reach of the tool has expanded.

- Example: `search_docs` approved over the public-catalogue data domain; the server has silently indexed internal confidential content.
- Governance stance: this is the **heaviest delta** because it is detected only by observation, not by schema comparison. The source of truth is the data-domain owner, discovered through content classification reviews or through the SBOM pipeline (chapter 6) spotting that the server pulled in a new content source.
- Response: gateway auto-throttles the scope on the data-domain owner's finding; a Delta-A-shaped approval runs with the data owner as the mandatory sign-off.

A given change may trigger more than one delta class simultaneously — a new tool that also touches a new data domain triggers both A and C and requires both the manifest review and the data-domain owner review.

## The consent-receipt contract

A receipt is the artifact that proves a specific scope was approved by a specific party for a specific purpose at a specific time, with a specific expiry. Model it on the [Kantara Consent Receipt specification v1.1](https://kantarainitiative.org/wp-content/uploads/2017/05/Consent-Receipt-Specification-v1-1-0.pdf) which was designed for exactly this problem in a data-protection context and generalises cleanly to tool-scope approval.

```json
{
  "version": "KI-CR-v1.1",
  "jurisdiction": "US-DE",
  "consent_timestamp": 1731672000,
  "collection_method": "governance-workflow",
  "consent_receipt_id": "cr-7421-refunds-write",
  "public_key": "did:web:governance.corp.example.com#key-2026",
  "language": "en",
  "piiPrincipalId": "subject:org-unit:finance-eng",
  "piiControllers": [
    {
      "piiController": "corp.example.com (deployer)",
      "onBehalf": false,
      "contact": "dpo@corp.example.com",
      "address": "100 Enterprise Way, Wilmington DE",
      "email": "dpo@corp.example.com"
    }
  ],
  "policyUrl": "https://governance.corp.example.com/policies/mcp-scope-approval-v2.md",
  "services": [
    {
      "service": "billing-mcp-stripe:refunds:write",
      "purposes": [
        {
          "purpose": "allow underwriting agents to reverse erroneous charges after human review",
          "consentType": "EXPLICIT",
          "piiCategory": ["customer_financials"],
          "primaryPurpose": true,
          "termination": "P6M",
          "thirdPartyDisclosure": false,
          "purposeLegalBasis": "legitimate_interests",
          "piiOptional": false
        }
      ]
    }
  ],
  "sensitive": true,
  "spiCat": ["customer_financials"],
  "extensions": {
    "mcp_scope": {
      "server_id": "billing-mcp-stripe",
      "scope": "refunds:write",
      "tool": "issue_refund",
      "data_domains": ["customer_financials"],
      "required_tier": 1,
      "fleet_id": "underwriting-prod",
      "pilot": true,
      "trial_window_days": 30,
      "idle_reclamation_threshold_days": 30,
      "expires_at": "2027-05-15T09:30:00Z",
      "review_at": "2027-02-15T09:30:00Z",
      "oob_acknowledgement_id": "oob-ack-7421-dpo-finance",
      "linked_registry_entry": "billing-mcp-stripe#v2026-11-15",
      "linked_use_case": "AI-UC-203",
      "approvers": ["dpo-finance", "security-architect", "governance-engineer"],
      "red_team_evidence_ref": "s3://evidence/rt-7421.pdf"
    }
  }
}
```

Three load-bearing properties of a receipt:

- **Kantara-native fields remain usable.** The Kantara shape is what a privacy counsel will recognise and a GDPR auditor will accept. Do not invent a bespoke envelope.
- **Everything agent-specific lives under `extensions.mcp_scope`.** Scope, tool, fleet, tier, trial window, reclamation threshold, red-team evidence pointer — all in one block that the audit plane ([mod-308](../mod-308-audit-attribution-and-action-receipts)) can index.
- **Expiry is required.** Permanent consent is not consent in the governance sense; it is drift. Expiry is the handshake between this chapter and the reclamation workflow later in the chapter.

The audit plane in [mod-308](../mod-308-audit-attribution-and-action-receipts) ingests one receipt per approval. Every action receipt emitted by the gateway at tool-call time references the consent-receipt ID — that is how you reconstruct the chain of authority during an incident review.

## Out-of-band owner acknowledgement

A click in a UI is not a durable acknowledgement. For any scope approval at tier ≤ 2, the data-domain owner's acknowledgement MUST be captured as a signed artifact on a channel the agent system cannot forge.

Three acceptable acknowledgement shapes:

1. **Signed JWT emailed to the approver and returned by click**, where the click endpoint verifies the JWT signature against the approver's known key and then records the acknowledgement as `oob-ack-<ticket>.jws`. The JWT carries `cr_ref` (the consent receipt ID), `sub` (the approver), `iat`, `exp`, and `digest` (the registry entry digest being approved).
2. **S/MIME-signed email** from the approver's enterprise mailbox to a monitored approval inbox. The signature is recorded; the email body is the human-readable approval text.
3. **Slack approval workflow with an HSM-backed webhook signature.** The Slack message carries the approval ticket; the webhook response is signed by an HSM-protected key tied to the approver's identity.

What they all have in common: a cryptographic binding between the approver's identity and the *specific registry entry version* being approved. A reviewer can approve a specific digest, not "the current state of the registry" in the abstract.

```json
{
  "typ": "oob-ack-v1",
  "cr_ref": "cr-7421-refunds-write",
  "sub": "dpo-finance@example.com",
  "signed_by": "did:web:example.com#dpo-finance-key-2026",
  "iat": 1731672000,
  "exp": 1731758400,
  "registry_entry_digest": "sha256:4f7a...c9",
  "approval_text": "I acknowledge the refunds:write scope on billing-mcp-stripe for the underwriting-prod fleet, including the pilot window and idle reclamation threshold, effective 2026-11-15.",
  "sig": "..."
}
```

Below tier 2 (tier 3 and lower blast radius), a lighter weight acknowledgement — a SAML-authenticated ticket click with a server-side signature — is acceptable. Pick the policy based on tier, not on reviewer convenience.

## Time-boxed trial approval

A new scope defaults to a **pilot window** rather than permanent approval. Three reasons:

1. The best evidence that a scope is appropriate is observed use of the scope — call volume, error rate, user-overridden invocations, incident count. You cannot collect that evidence before approval.
2. A pilot window forces a re-review on a predictable cadence, which is easier to defend than "we approved it and then forgot."
3. The pilot flags the scope for extra observability on the audit plane.

Recommended defaults (tune per tier):

| Scope tier | Default trial window | Default renewal cadence after promotion |
|---|---|---|
| 1 (highest blast radius) | 14 days | 3 months |
| 2 | 30 days | 6 months |
| 3 | 60 days | 12 months |
| 4 (low-risk, read-only) | 90 days | 24 months |

After the trial window ends, the approval either (a) auto-renews on a predetermined cadence if use has been within a declared band and no red-team evidence has surfaced, (b) requires a lightweight renewal review, or (c) expires. Default to (b).

The pilot shape in the receipt:

```json
"mcp_scope": {
  "pilot": true,
  "trial_window_days": 30,
  "trial_started_at": "2026-11-15T09:30:00Z",
  "trial_ends_at": "2026-12-15T09:30:00Z",
  "post_trial_action": "lightweight-renewal-review",
  "promotion_criteria": {
    "max_error_rate": 0.02,
    "max_overridden_rate": 0.05,
    "no_red_team_finding": true,
    "no_incident_class_tag": ["refund-abuse", "sanctions-touch"]
  }
}
```

## Reclamation after idle period

A scope exercised below a threshold in a window is a scope the agent did not need. Keeping it around is a **standing accumulation of unused authority** — the classic over-privilege failure mode that LLM06 (Excessive Agency) names explicitly.

Operational discipline:

- Every tool call writes to a `tool_call_events` table (owned by the audit plane, [mod-308](../mod-308-audit-attribution-and-action-receipts)).
- An idle-scope report runs on a schedule (daily for tier 1; weekly for tier 2–3). Pseudocode:

```sql
SELECT consent_receipt_id, server_id, scope, fleet_id,
       MAX(invoked_at) AS last_used_at,
       COUNT(*) AS invocations_window
FROM tool_call_events
WHERE invoked_at > (NOW() - INTERVAL '30 days')
GROUP BY consent_receipt_id, server_id, scope, fleet_id;

-- Join with the consent-receipt registry to find scopes with zero invocations
-- or invocations below threshold in the window.
```

- Scopes below the reclamation threshold feed a queue read by the data-domain owner, who decides (keep / revoke / shorten the next pilot).
- A revoke decision emits a CAEP SET event ([mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md)) that revokes the matching scopes across the fleet within the one-second SLO.
- The receipt is marked `reclaimed_at` with the signed decision attached. Audit history is preserved; the scope is just no longer live.

Reclamation thresholds are, like trial windows, a tier-dependent policy — tier-1 scopes should be reclaimed much more aggressively than tier-3 (a payment-authorising scope with zero use in a month is probably over-granted; a read-only reporting scope might legitimately be quiet for months).

## Composition with the mod-303 authorization substrate

Everything above composes directly with the chapters of [mod-303](../mod-303-authorization-and-policy-as-code-for-agents/).

- **Consent receipt binds a purpose.** That purpose is the value passed through as the `purpose` in the RFC 9396 Rich Authorization Request ([mod-303 chapter 6](../mod-303-authorization-and-policy-as-code-for-agents/06-scope-minimisation-and-rar.md)). An agent that requests a tool call for a purpose not recorded in a consent receipt is denied.
- **Scope allow-list is a PDP data table.** The Rego / Cedar policy from [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md) reads the registry's `scopes[]` block as a data file; the policy decides at request time whether the current token's scope is on the current allow-list for this fleet.
- **Expiry and reclamation are revocation events.** Both emit CAEP SET events; the gateway consumes them via the one-second-SLO wire from [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md).
- **Tier drives step-up.** The scope's `required_tier` + the session's `acr` determine whether step-up (RFC 9470) is demanded — the step-up matrix from [mod-303 chapter 7](../mod-303-authorization-and-policy-as-code-for-agents/07-just-in-time-step-up-authentication.md).

The scope-approval workflow in this chapter is the mechanism that produces the **data** those policies evaluate. Without this chapter's workflow, the policies in mod-303 have nothing to evaluate against.

## Pseudocode — one pass through the approval flow

```
on_scope_delta_detected(server_id, delta):
    classify_delta(delta) -> (class_A, class_B, class_C)
    candidate_entry = clone(registry[server_id])
    apply_delta_to_candidate(candidate_entry, delta)

    schema_review = linter.run(candidate_entry)
    if schema_review.has_errors:
        reject(delta, schema_review)
        return

    tier = infer_tier(candidate_entry, delta)   # may raise
    reviewers = reviewer_set(tier, delta)       # ≥ 3 for tier 1/2

    for reviewer in reviewers:
        request_oob_ack(reviewer, candidate_entry_digest)
        wait_for_signed_ack(reviewer, deadline=SLA[tier])

    red_team_evidence = ai_risk_engineer.request_evidence(delta, tier)
    attach_to_ticket(red_team_evidence)

    receipt = build_kantara_receipt(
        candidate_entry, delta, reviewers, red_team_evidence,
        pilot=True,
        trial_window_days=policy.trial_default(tier),
        idle_reclamation_threshold_days=policy.idle_default(tier),
        expires_at=now + policy.renewal_cadence(tier),
    )
    sign_and_publish(receipt)

    push_registry_update(candidate_entry)   # platform engineer's service
    emit_caep_event("mcp_scope_granted", receipt)
```

The pseudocode omits error branches (DPO unavailable for 48 h, red-team evidence stale) which the real workflow must handle. The acceptance criterion is that no code path reaches `push_registry_update` without a signed receipt and all required OOB acknowledgements.

## Anti-patterns

- **Rubber-stamp approvals.** A consent receipt with no OOB acknowledgement signature has not been approved; it has been recorded. Reject.
- **Approver = requester.** The team that wants the scope cannot approve its own request. Role separation is mandatory for tier 1 and 2, strongly recommended for tier 3.
- **Perpetual scopes.** Scopes without `expires_at` cannot be reclaimed on schedule and will be reclaimed only in response to an incident.
- **Ticket as receipt.** A Jira ticket is not a signed consent receipt. The receipt is the primary artifact; the ticket is a pointer.
- **Idle reclamation that cannot be overridden.** If reclamation deletes receipts, audit history disappears. Receipts must be preserved post-reclamation; only the live-scope state changes.
- **"The pilot has been running for a year, we'll leave it."** A pilot that never ends is not a pilot. Convert to full approval or revoke.
- **Data-domain detection run only at intake.** Data domains drift silently (Class C deltas). Content-classification re-runs quarterly at minimum.

## What this chapter does NOT cover

- *The schema for registry entries themselves* — [chapter 3](03-enterprise-mcp-server-registry.md).
- *What the gateway enforces at tool-call time using the registry + receipts* — [chapter 5](05-mcp-tool-call-authorization-contract.md).
- *How the human-in-the-loop UX around step-up looks for the user* — [mod-306](../mod-306-human-in-the-loop-and-delegation).
- *How action receipts at tool-call time link back to consent receipts* — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- *How the tier matrix is defined and what each tier means* — [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering).
- *How red-team evidence is produced* — the `ai-risk-engineer` peer's domain.

## Summary

- Three delta classes drive scope approval: new tool (A), new scope (B), new data domain (C). Treat C as heaviest because it is detected only by observation.
- The consent receipt is a [Kantara v1.1](https://kantarainitiative.org/wp-content/uploads/2017/05/Consent-Receipt-Specification-v1-1-0.pdf)-shape document with an `extensions.mcp_scope` block carrying scope, tool, fleet, tier, pilot window, reclamation threshold, expiry, and red-team evidence pointer.
- Out-of-band owner acknowledgement is required at tier 1/2 and should be signed JWT, S/MIME email, or HSM-backed Slack webhook — not a UI click.
- Approvals default to a time-boxed pilot (14/30/60/90 days by tier) with promotion criteria; permanent approval is a deliberate post-pilot act.
- Idle scopes are reclaimed via CAEP revocation on a tier-dependent schedule; receipts are preserved but the live scope is removed.
- The workflow composes directly with [mod-303](../mod-303-authorization-and-policy-as-code-for-agents): RAR purpose field comes from the receipt; scope allow-list is a PDP data file; revocation is a CAEP SET.

Companion exercise: [exercise 03](exercises/exercise-03-tool-scope-approval-and-consent-receipt-workflow.md) runs the approval workflow against a specific delta on the billing MCP server and asks the student to produce the receipt, the OOB acknowledgement, and the reclamation query.

Continue to [chapter 5](05-mcp-tool-call-authorization-contract.md) for the tool-call authorization contract the gateway must enforce — the runtime half of what the registry and the receipt set up.
