# The action-receipt schema

> **This chapter answers:** when an agent takes a specific action — a tool call, a refund, an email — what is the signed, inspectable record that captures *what it intended, what it did, under which identity, with which scopes, on which resource, with whose consent, under which policy decision, consuming which tool outputs* — so that one row in the audit log answers an attribution question without joining five tables?

## Why a receipt and not just a span

[Chapter 1](01-opentelemetry-genai-semantic-conventions.md) landed every event in an OpenTelemetry span, and a span is enough to walk the trace. But a trace is not a record. Three properties the trace alone does not deliver:

1. **Attribution in one row.** A regulator asking "who approved the €2,500 refund to Acme on 2026-12-01 at 10:42 UTC, under which consent, which policy, and which delegation chain?" wants one artefact to look at, not a four-join query. The receipt *is* that artefact.
2. **Signed intent and outcome.** The trace spans are produced by the agent runtime; they are trustworthy only to the extent the runtime is trusted. The receipt is signed by the policy enforcement point at the moment it admits the action — a cryptographic statement that this action was authorised under these claims against this policy bundle.
3. **Decoupling from telemetry retention.** Telemetry retention is tier-driven and cost-sensitive. Receipts are retention-anchored to regulatory floors ([mod-307 ch 5](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md), [chapter 3](03-immutable-audit-logs.md)). A receipt survives when the detailed completion spans have aged out of the hot telemetry store.

An **action receipt** is the persistent, signed artefact emitted per high-consequence action the agent takes. It rides on the `aicg.action.receipt` event introduced in [chapter 1](01-opentelemetry-genai-semantic-conventions.md), is stored in the immutable audit log ([chapter 3](03-immutable-audit-logs.md)), and composes into the reproduction bundle ([chapter 4](04-reproduction-bundles.md)).

Not every tool call produces a receipt. A read of a public pricing page at tier-4 does not. A payment transfer at tier-2 does. The policy that decides is in [`mod-307 chapter 5`](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md)'s control profile: the "which actions emit receipts" matrix is a tier-driven default.

## The eight-field receipt shape

An action receipt has eight required blocks. Each block answers one attribution question. The names are organisation-local but the shape is stable across the module.

| Block | Answers | Source |
|---|---|---|
| `intent` | What did the agent mean to do? | The agent's declared plan / tool-use request |
| `action` | What did it actually do? | The tool-call parameters and result |
| `identity` | Under which identity did it act? | The RFC 9068 JWT claim set |
| `scopes` | What authorisation did it hold? | `scope` + `authorization_details` + `act`/`may_act` |
| `resource` | What did it act *on*? | The resource identifier, owner, class |
| `consent` | Whose consent? | Consent receipt from [mod-306 ch 2](../mod-306-human-in-the-loop-and-delegation/02-consent-capture-architecture.md) |
| `policy_decision` | Which policy admitted it? | Policy-decision span from [chapter 1](01-opentelemetry-genai-semantic-conventions.md) + [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) |
| `tool_output_chain` | What inputs fed the decision? | Content-addressed references to prior tool outputs and completions in the turn |

Plus three envelope fields: `receipt_id`, `emitted_at`, `signature`.

## The schema in detail

```yaml
# One action receipt — emitted when billing-assist-01 executed a €250 refund.
receipt_id: rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E
schema_version: aicg.action_receipt/2026-12-01
emitted_at: 2026-12-01T10:42:18.112Z

intent:
  plan_ref: plan-sess-7b2c-5             # back-reference to the agent-turn's plan artefact
  intended_action_class: refund
  natural_language: >
    Issue a €250 refund to Acme Billing Ltd for ticket ZD-4418,
    per customer request confirmed in the ticket thread.
  risk_class: tier-2.refund.external_counterparty
  predicted_outcome:
    account_debit_eur: 250
    counterparty: acme-billing-ltd

action:
  tool.name: banking.payment.transfer
  tool.call.id: toolu_01B4Q2P5HKX7FDJGA2J0V9S1
  tool.type: mcp
  mcp.server: mcp.example.com/banking
  input_hash: sha256:d4e8c0a2e7f8b1e3f2a9b4d2e7e5a1f4c9d2b7e4a0f1c3d5e7a9b1c3d5e7f9b1
  output_hash: sha256:a7f1b3e5d7c9b1a3f5d7e9c1b3a5f7d9e1c3b5a7f9d1e3c5b7a9f1d3e5c7b9a1
  effect:
    account_debit_eur: 250
    counterparty_credited: true
    ledger_entry_id: led-20261201-1942
  destructive: true
  reversible: true
  reversal_path: banking.payment.reverse (within 7 days)

identity:
  agent:
    id: billing-assist-01
    version: 2026.12.1
    build: sha256:1a8c3e5b7f9d1e3c5b7a9f1d3e5c7b9a1f3d5e7c9b1a3f5d7e9c1b3a5f7d9e1c
    deployment: prod-us-east-2
    instance: i-04d
    operator: org:revops-team
    fleet: customer-ops
    tier: T2
  subject:                                  # the acting-as subject (chapter 5)
    sub: alice@company.com
    acr: urn:agent-id-assurance:workload-attested+dpop
    auth_time: 2026-12-01T10:30:04Z
  delegation_chain:                         # from the `act` claim, outer-to-inner
    - agent-fleet.router.r-21c              # router agent
    - agent-fleet.billing.i-04d             # billing-assist-01 itself
  cnf:
    jkt: 0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I   # DPoP key thumbprint
  token_jti: 0f92a2c4-9ea1-4b7a-b2a1-8c0d9f2e2b3c

scopes:
  oauth_scope:
    - mcp:banking.payment.transfer
  authorization_details:                    # RFC 9396
    - type: mcp_tool_call
      server: mcp.example.com/banking
      tool: payment.transfer
      max_amount_eur: 500
  may_act_sub_consumed: agent-fleet.billing.i-04d
  scope_check_ref: pd-7c9d                  # the policy-decision span the scope bound at

resource:
  id: counterparty:acme-billing-ltd
  class: external_vendor
  owner: org:billing-ops
  data_category: internal + counterparty-pii
  jurisdiction: EU + NL
  record:
    ledger: live-prod
    account: op-main-eur

consent:
  receipt_id: cr-11K9MZ4Q7XJ8B2
  consent_type: delegated_action_consent
  consent_capture_ts: 2026-11-18T14:22:33Z
  consent_mode: oauth_consent_with_agent_fingerprint
  revocation_surface: https://consent.company.com/subject/alice/revoke
  gdpr_a22_opt_out: false

policy_decision:
  decision_ref: pd-7c9d                     # pointer to the policy-decision span
  outcome: allow_after_approval
  engine: opa
  bundle_ref: bundle-2026.12.1
  bundle_hash: sha256:7e3a2c5e9b1f3a5d7c9e1b3f5a7d9c1e3b5f7a9d1c3e5b7f9a1d3c5e7b9f1a3d
  rules_matched:
    - tier.T2.refund.>200eur.requires_approval
  approval:
    receipt_id: ar-9c3d
    approvers:
      - sub: carol@company.com
        role: refund-ops-lead
        modality: desktop-web
        decided_at: 2026-12-01T10:41:59.420Z
      - sub: dan@company.com
        role: finance-manager
        modality: mobile-push
        decided_at: 2026-12-01T10:42:14.108Z
    cross_modal: true
    cooldown_s: 17.76
    approval_surface_narration_ref: scope_narration/refund_v3

tool_output_chain:                          # the lineage of inputs that led to this action
  - step: 1
    span: gen_ai.chat                       # the planning completion
    completion_id: msg_01A3...
    output_hash: sha256:9d2c6f8a1e3b5c7d9f1a3b5c7d9e1f3a5c7d9e1f3b5c7d9e1f3a5c7d9e1f3b5c
  - step: 2
    span: gen_ai.execute_tool
    tool.name: zendesk.ticket.read
    tool.call.id: toolu_01B4P2...
    output_hash: sha256:f2a4b6c8d0e2f4a6b8c0d2e4f6a8b0c2d4e6f8a0b2c4d6e8f0a2b4c6d8e0f2a4
  - step: 3
    span: gen_ai.chat                       # the final planning completion that proposed this action
    completion_id: msg_01A3Z...
    output_hash: sha256:3c5e7a9b1d3f5a7c9e1b3d5f7a9c1e3b5d7f9a1c3e5b7d9f1a3c5e7b9d1f3a5c

session:
  sid: sess-7b2c9a3f1e
  parent_sid: sess-6a1d4e7b
  task_id: task-refund-review-4418
  task_turn: 5

signature:
  alg: ES256
  kid: pep-signing-2026-11
  value: MEUCIQD...base64url-signature...9o=
```

Every field has a reason. The receipt is not a dump — removing any one block defeats one attribution question. Exercise-02 walks the derivation block by block.

## Field-by-field motivation

### `intent` — what did it mean to do

The agent's **declared plan** matters independently of the action. An agent that intends to refund €250 and ends up firing a €2,500 transfer has a receipt where `intent.predicted_outcome.account_debit_eur = 250` and `action.effect.account_debit_eur = 2500`. The mismatch is an incident signal ([mod-309](../mod-309-agent-incident-response)). Without the intent block, you only see the outcome and have to reconstruct what the agent meant to do from the prompt history.

The intent block references a content-addressed `plan_ref` that points at the planning artefact (the agent-turn's plan on the agent span from [chapter 1](01-opentelemetry-genai-semantic-conventions.md)). The receipt does not embed the full plan — that lives in the plan artefact — but the hash-pin makes the plan tamper-evident.

### `action` — what it did, verbatim

Tool name, tool call ID, input and output hashes, effect. The `input_hash` and `output_hash` pin the exact parameters and the exact result; the content is in the content store ([chapter 3](03-immutable-audit-logs.md)). The `effect` field is a structured, policy-defined summary — this field names *what changed in the world*, not what the tool returned. For a payment transfer: debited account, credited counterparty, ledger entry. For an outbound email: recipient, subject hash, message hash, sent-at. The `effect` shape is per-tool-class; the receipt schema requires the field to be present, the tool registry ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance)) names the shape.

### `identity` — under which identity

Three sub-blocks:

- **`agent`**: the agent fingerprint, matching the `agent.*` claims from the JWT ([mod-302 ch 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md)). Version and build are content-addressed so a compromised build can be revoked by hash.
- **`subject`**: the acting-as principal — the human the agent was delegating for. Carries `acr` and `auth_time` so the assurance level and the freshness of the consent are legible from the receipt.
- **`delegation_chain`**: the ordered `act` chain. [Chapter 5](05-jwt-act-may-act-claim-flow.md) is specific about the shape; the receipt flattens the nested-`act` structure into an ordered list for readability.

And two envelope identity fields:

- **`cnf.jkt`** or `cnf.x5t#S256`: the sender-constraint — proves the token was bound to this key.
- **`token_jti`**: the token identifier, for revocation list queries after the fact.

### `scopes` — what authorisation the token actually carried

`oauth_scope`, `authorization_details` (RFC 9396), `may_act_sub_consumed`, and a `scope_check_ref` pointing at the PDP's decision span. The point of the scopes block is to answer "did the agent have permission to do this at the moment it did?" in a way that does not require re-evaluating policy against a reconstructed input — the scope check reference makes the original decision addressable.

A critical sub-field: `may_act_sub_consumed` names *which* `may_act` entry in the user's token authorised this agent to act. If the user granted delegation to a list of three specific agent instances and the agent that acted was outside that list, the receipt pins the violation.

### `resource` — what was acted on

Resource ID, class, owner, data category, jurisdiction, record. The `data_category` field is where GDPR Article 9 special-category data is flagged; the `jurisdiction` field is where the EU / US / HK split lands. Both drive retention ([chapter 3](03-immutable-audit-logs.md)) and are read by the regulator query interface ([chapter 6](06-query-interfaces.md)).

The `owner` is a role, not a person — `org:billing-ops`, not `carol@`. A person leaves; the role persists. The audit record stays stable.

### `consent` — whose consent

A pointer, not an inline copy. The consent receipt itself lives in the consent-receipt store from [mod-306 ch 2](../mod-306-human-in-the-loop-and-delegation/02-consent-capture-architecture.md); the action receipt names its ID, its capture timestamp, its mode (OAuth consent, scope narration, step-up), and the revocation surface. The `gdpr_a22_opt_out` boolean is explicitly carried — a `true` here on an action that triggered automated decision-making is an immediate policy failure.

### `policy_decision` — which policy admitted it

Reference to the decision span (`decision_ref`), outcome, engine, bundle version *and bundle hash*, matched rules, and — when the outcome was `allow_after_approval` or `require_approval` — the full approval block.

The **bundle hash** is load-bearing. Policy bundles change; a receipt that referenced "the tier-2 bundle" without pinning the version would be ambiguous six months later when the bundle has been edited. The hash fixes the bundle version this decision ran against, making the policy evaluation reconstructable ([chapter 4](04-reproduction-bundles.md)).

The approval block names every approver — subject, role, modality, timestamp — and the cross-modal and cooldown enforcement. The approval receipt ID from [mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md) is referenced; the receipt stays in its own store but the decisive parts are summarised here for query speed.

### `tool_output_chain` — the lineage

The ordered list of prior completions and tool calls that *produced the inputs* to this action. For an agent whose refund was recommended by a prior read of the ticket and a prior pricing-page fetch, the chain enumerates those two outputs with content hashes. The reproduction bundle ([chapter 4](04-reproduction-bundles.md)) reads this list to reassemble the agent's input context.

The chain is not the full session — it is the lineage *specific to this action*. A session that processed 15 tool calls may have an action receipt whose chain names only 3, the ones whose output informed the decision.

### Envelope — `receipt_id`, `emitted_at`, `signature`

- **`receipt_id`**: ULID or UUIDv7 — time-sortable, globally unique, used as the primary key for cross-system reference.
- **`emitted_at`**: ISO-8601 UTC, carrier of the decision moment.
- **`signature`**: JWS ([JOSE](https://datatracker.ietf.org/wg/jose/documents/)) — produced by the **policy enforcement point**, not the agent runtime. The PEP signs the receipt immediately after admission so that a compromised agent runtime cannot forge receipts for actions the PEP did not admit. The signing key is in HSM / KMS; the `kid` pins the rotation period. [Chapter 3](03-immutable-audit-logs.md) covers the integrity properties the signature inherits.

The signature covers a **canonical JSON** form (JCS / RFC 8785 or an equivalent deterministic encoding) of every receipt block above. Changing any field invalidates the signature.

## Who emits the receipt

The receipt is emitted by the **PEP at admission time**, not by the agent runtime. The sequence:

1. The agent proposes a tool call. The agent runtime emits the `gen_ai.execute_tool` span and the planning attributes.
2. The PEP consults the PDP. The PDP evaluates policy and emits `policy.decision` ([chapter 1](01-opentelemetry-genai-semantic-conventions.md)).
3. If the decision is `require_approval`, the PEP opens the approval gate and waits ([mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md)); the approval decision rides on `aicg.approval.decision`.
4. The PEP admits or denies the action. **On admission**, the PEP signs the receipt and emits `aicg.action.receipt`.
5. The tool executes; the result lands on the tool-call span.
6. The receipt's `action.output_hash` and `action.effect` are populated post-execution (a receipt-completion event amends the receipt). The signature binds the final completed shape.

The two-phase emission (at admission, at completion) matters: a tool that admits but fails (network error, tool-side rejection) still produces a receipt — with `action.effect` recorded as the failure and the `action.output_hash` pointing at the error payload. A failed action is attributable; an un-emitted receipt is not.

## Content-addressing discipline

Several fields are content-hashed rather than inlined. The discipline:

- **Hash algorithm.** SHA-256 for every content hash; the `sha256:` prefix is required for forward compatibility with a future stronger algorithm. If a stronger algorithm is needed later, add the new prefix alongside; do not rewrite history.
- **Canonical form.** Hashing a JSON document requires a canonical serialisation — RFC 8785 JCS is the baseline. Hashing a tool's string output requires UTF-8 NFC normalisation. The telemetry profile document names the specific canonicalisation per content type.
- **Content store.** The receipt names a hash; the content lives in the content store ([chapter 3](03-immutable-audit-logs.md)). The receipt is tier-retained (regulatory floor); the content is tier-retained *at the content tier* — a receipt may survive the content it references, in which case the hash becomes a pointer with no payload and that is the intended behaviour. Receipts remain legible, specific content evicts on policy.

Why not inline the content? Three reasons:

1. **Receipt size.** A payment transfer's input is 300 bytes; an LLM completion response is 4 KB; a retrieval tool's output is 40 KB. Receipts stay stable in size — an index-friendly shape.
2. **Content governance.** Content may need redaction (GDPR subject requests, trade-secret disclosure review). Redaction on the content store does not require rewriting receipts.
3. **Tier-driven retention.** Content retention follows the data classification; receipt retention follows the regulatory floor. The two are different windows.

## What receipts are *not*

- **A substitute for the OTel trace.** The receipt is a persistent attribution record. The trace is the full-fidelity execution record. The two coexist. An investigator uses the trace to walk the session; the receipt to answer the specific attribution questions a regulator asks.
- **A substitute for the policy bundle.** The receipt names which bundle and hash admitted it; the bundle itself is kept in its own version-controlled store. [Chapter 4](04-reproduction-bundles.md) covers how the bundle is reconstructed from the hash.
- **An approval surface.** The approval happens on the approver-facing UI from [mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md); the receipt *references* the approval, it does not host it. Trying to make the receipt both the approval mechanism and the audit record conflates two concerns.

## Anti-patterns

- **"We emit a receipt for every tool call."** Volume blows up and the signal degrades. Tier-driven emission: high-consequence actions get receipts; a tier-4 read of a public URL does not.
- **"We inline the plan into the receipt."** Then the plan can be edited independently of the receipt, or the receipt bloats. Reference by hash; keep the plan artefact in its content-addressed store.
- **"The agent signs the receipt."** No — the PEP signs. The agent is the *subject* of audit, not the *producer* of audit. A compromised agent runtime that signs its own receipts has no audit integrity.
- **"The receipt is JSON in a database row."** It is a signed artefact in an append-only, hash-chained store (chapter 3). Putting it in a mutable row defeats the signature property — someone with database write access can edit it and re-sign with a stolen key before anyone notices.
- **"We omit the `tool_output_chain` when it's long."** A missing chain makes the action unreproducible. Chains that look long usually indicate the agent is making too many tool calls per action and the control profile is under-specified; fix the agent, not the receipt.
- **"The approval information lives in Slack, the receipt just names the thread URL."** Slack messages are mutable and ephemeral. Approval detail (approver subject, role, modality, timestamp, cooldown, cross-modal flag) lives in the receipt or in the approval-receipt store; the Slack message is a surface, not a record.

## What this chapter does NOT cover

- **How receipts are stored immutably and retained for the regulatory window** — [chapter 3](03-immutable-audit-logs.md).
- **How a receipt + trace + bundle hash reconstitutes the full decision context** — [chapter 4](04-reproduction-bundles.md).
- **The JWT claim substrate the identity and scope blocks derive from** — [chapter 5](05-jwt-act-may-act-claim-flow.md).
- **The query interfaces a regulator, auditor, and engineer each use against receipts** — [chapter 6](06-query-interfaces.md).
- **The attribution shape the incident-response runbook reads** — [chapter 7](07-peer-coordination-and-tier-incident-tie-in.md) and [mod-309](../mod-309-agent-incident-response).

## Summary

- An action receipt is the signed, persistent attribution record emitted per high-consequence action, carrying eight blocks: intent, action, identity, scopes, resource, consent, policy_decision, tool_output_chain — plus `receipt_id`, `emitted_at`, and `signature`.
- Receipts are emitted by the **PEP** at admission, signed with a JOSE JWS, over a canonical JSON form; a two-phase completion amends the receipt with `action.effect` and `action.output_hash` once the tool returns.
- Content is **hash-pinned, not inlined** — content lives in a separate content store with its own retention; receipts stay index-friendly and stable in size.
- Emission is **tier-driven** — the control profile from [mod-307 ch 5](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md) names which actions emit receipts.
- Exercise-02 produces a signed receipt for the running `billing-assist-01` refund, validates it against a JSON Schema, and tampers it in four controlled ways to verify every tamper is caught.

Continue to [chapter 3](03-immutable-audit-logs.md) for the immutable-audit-log design the receipt lands in.
