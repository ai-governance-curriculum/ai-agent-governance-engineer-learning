# Consent-capture architecture — agent fingerprint, scope narration, receipts, and the Article 22 opt-out

> **This chapter answers:** when an agent acts on a user's behalf, what does the user actually need to see at the consent surface for that consent to be lawful and auditable, how does the consent record bind to the agent that was named in the prompt rather than only to the application, what does a "consent receipt" look like as an engineering artefact, how does revocation propagate, and how does the GDPR Article 22 opt-out signal reach the agent at tool-call time?

## The two meanings of consent, and why engineers conflate them

In classical web authorization, "consent" means one thing: the user clicks *allow* on an OAuth consent screen, scopes are bound to a client, and an access token is issued. From that moment forward, every API call the client makes on the user's behalf is covered by that single consent act.

With agents that model is wrong — not partially wrong, categorically wrong. Two acts of consent are in play:

- **Delegation consent** — the user grants an agent the authority to act on their behalf within a declared scope. This is the OAuth-like step and is near-permanent; it may live for weeks or months. The question is *"am I willing to let this software act for me on these matters?"*
- **Per-action consent** — the user approves a specific action the agent is about to take. This is ephemeral; it lives for seconds. The question is *"am I willing for this specific thing to happen to me, right now?"*

Both are required for actions inside the [GDPR Article 22](https://gdpr-info.eu/art-22-gdpr/) perimeter — solely-automated decisions with legal or similarly significant effect. Both are required for actions above the agent's tier threshold. Delegation consent is the frame; per-action consent is the point. A fleet that captures only the first is one prompt-injection away from an unauthorised action with a user name attached to it.

The rest of this chapter lays out the architecture that captures both, binds them to a specific agent, produces receipts that compose, and offers a revocation surface that actually works.

## Delegation consent: the OAuth surface, enriched

Delegation consent reuses the OAuth 2.1 authorisation code flow ([OAuth 2.1 draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/); [mod-302 chapter 2](../mod-302-non-human-identity-and-oauth-21-for-agents/02-oauth-2-1-baseline-for-agent-clients.md)). The novelty for agents is that three fields the classical consent page does not display become mandatory:

- **The agent fingerprint.** A hash of the agent identity card: its SPIFFE ID, its declared model family, its intended purpose, its registered owner. This is the primary-key answer to *which entity is actually being authorised*. See the fingerprint construction in [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md).
- **Scope narration.** Each OAuth scope rendered in the user's language with concrete examples of what the agent may do with it. "Read your Gmail" is not scope narration; "Read your Gmail messages, including sender, recipient, subject, and body text, to summarise or search on your instruction" is scope narration.
- **Capability fence.** The declared classes of action the agent will *perform*, cross-referenced to the scopes it is requesting. This is the [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md) registration intake's purpose + data-flow section rendered to the user.

Without these three additions, the OAuth consent screen does not meet Article 14(4)(a) "understand capacities and limitations" for the user, and the resulting authorisation is not a defensible grant.

### The agent fingerprint block

An example block the consent screen must render:

```
You are about to authorise:

  Agent:         billing-assist-01
  Model:         claude-sonnet-4-6 (frozen version digest sha256:3a1f…)
  Owner team:    finance-engineering (owner: alice@example.com)
  Deployed by:   Example Corp (tenant: example-corp)
  Agent ID:      spiffe://corp.example.com/billing-assist-01

To act on your behalf regarding:
  • Reading your Zendesk tickets you have assigned to this agent
  • Writing internal notes back to those tickets
  • Proposing refunds up to €200 (above this, we will ask you each time)
```

Three properties matter. First, the agent ID is cryptographically material — the subsequent token binds to that ID and any attempt to substitute a different agent invalidates the chain. Second, the model digest is pinned; if the deployer swaps the model under the same agent name, the fingerprint changes and the grant is invalidated (see "revocation" below). Third, the capability fence is written in the user's domain terms, not the API's.

### Scope narration as a product requirement

Scope narration is a *governance obligation*, not a copywriting tweak. The requirements are:

- **Verb-prefixed.** Every scope rendered as "`<verb>` your `<noun>`" with the agent's purpose attached — "Read your Zendesk tickets *to triage inbound customer support*."
- **Data-domain explicit.** If the scope touches a GDPR Article 9 special category, the narration names it: "Read your medical documents (health data)." The fleet's registration intake flags this (see [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)).
- **Bounded examples.** One line of what the agent will do; one line of what it will *not* do. "Read your Gmail subject lines to summarise them. Does not retain content after the summary is produced."
- **Translation-ready.** Narration strings live in a lookup keyed by scope + locale. Trans­lation is a schema field, not a monkey-patched bundle.

The policy rule that ties this together — scope-level narration must be present before the consent screen renders — is enforceable at the authorisation server:

```rego
package aicg.consent.v1

deny[msg] {
  scope := input.consent.scopes[_]
  not input.consent.narration[scope]
  msg := sprintf("scope %q has no narration string; consent surface cannot render", [scope])
}

deny[msg] {
  scope := input.consent.scopes[_]
  input.consent.data_domains[scope].special_category == true
  not contains(input.consent.narration[scope], "(")
  msg := sprintf("scope %q touches special-category data; narration must call it out", [scope])
}
```

### Binding the consent to the agent, not only the client

In classical OAuth, the resulting access token has an `aud` claim for the resource server and a `client_id` claim for the application. In the agent case we need both of those *and* a binding to the specific agent, because many agents may share one OAuth client (think a LangGraph application with twenty graphs, each running under a distinct SPIFFE ID).

The binding is a claim in the issued token, specified in [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md):

```json
{
  "iss": "https://auth.example.com/",
  "aud": "https://zendesk.example.com/",
  "sub": "user:carol@example.com",
  "client_id": "example-corp-agents",
  "agent": {
    "id": "spiffe://corp.example.com/billing-assist-01",
    "fingerprint": "sha256:9c2d…",
    "model_digest": "sha256:3a1f…"
  },
  "scope": "zendesk:read zendesk:note refund:propose:<=200",
  "act": {
    "sub": "spiffe://corp.example.com/billing-assist-01"
  }
}
```

The `act` claim (RFC 8693 token-exchange `actor`) says "this token is user carol delegating to agent billing-assist-01." The resource server MUST pin to the agent ID when enforcing the grant — a token with the right scopes but a different `act.sub` is a different delegation.

## Per-action consent: the in-session approval gate

Delegation consent authorises the *class* of action. Per-action consent authorises the *instance*. It is an approval gate (per [chapter 1](01-article-14-to-hitl-primitives.md)) whose authority chain reaches back to the delegation record.

Four fields are mandatory on the per-action surface:

1. **The specific action**, rendered in the user's language (not the tool's JSON). "Transfer €2,500 from your main account to Acme Billing Ltd at IBAN NL91 ABNA 0417 1643 00." See [chapter 1](01-article-14-to-hitl-primitives.md) on scope narration.
2. **The agent that proposes it** — same fingerprint block as the delegation surface.
3. **The authority chain** — "You delegated this agent authority to propose refunds up to €200 on 2026-10-04." The user sees the frame they previously authorised.
4. **The two decisions** — approve, deny. Timeout rules are stated on the surface.

The in-session surface produces a per-action consent receipt. The receipt's JSON — one of the central artefacts of this chapter — is specified below.

## The consent receipt

A consent receipt is a signed record of one consent event — delegation or per-action. The schema borrows from the Kantara Initiative Consent Receipt specification ([Kantara CR 1.1](https://kantarainitiative.org/download/consent-receipt-specification-v1-1/)) but extends it with the agent fingerprint block. The minimum schema:

```json
{
  "version": "aicg-consent-receipt-1.0",
  "receipt_id": "cr-0b2c7f1e-…",
  "receipt_type": "delegation | per_action",
  "issued_at": "2026-11-18T09:14:00Z",
  "expires_at": "2026-12-18T09:14:00Z",
  "jurisdiction": ["EU", "US"],
  "data_controller": {
    "name": "Example Corp",
    "tenant_id": "example-corp",
    "contact": "dpo@example.com"
  },
  "data_subject": {
    "subject_id_hash": "sha256:…",
    "preferred_locale": "en-GB"
  },
  "agent": {
    "id": "spiffe://corp.example.com/billing-assist-01",
    "fingerprint": "sha256:9c2d…",
    "model_digest": "sha256:3a1f…",
    "owner_team": "finance-engineering"
  },
  "scopes": [
    {
      "scope": "zendesk:read",
      "narration_rendered": "Read your Zendesk tickets you have assigned to this agent.",
      "lawful_basis": "consent",
      "retention": "operational:30d; audit:2y"
    },
    {
      "scope": "refund:propose:<=200",
      "narration_rendered": "Propose refunds up to €200.",
      "lawful_basis": "consent",
      "retention": "operational:30d; audit:2y"
    }
  ],
  "linked_action": {
    "action_class": "refund",
    "action_hash": "sha256:4d8a…"
  },
  "consent_method": "web_consent_screen_v3",
  "consent_decision": "allow",
  "revocation_endpoint": "https://consent.example.com/revoke/{receipt_id}",
  "linked_dpia": "dpia/billing-assist-01@2026-10",
  "automated_decision_notice": {
    "article_22_applicable": true,
    "opt_out_available": true,
    "human_review_right": "Contact dpo@example.com within 30 days."
  },
  "signature": {
    "alg": "EdDSA",
    "kid": "consent-signer-2026-q4",
    "value": "…"
  }
}
```

Three fields deserve specific attention.

- **`linked_action`** is present on per-action receipts and absent on delegation receipts. Its `action_hash` is a cryptographic binding to the exact action being authorised. The resource server verifies the hash when it enforces the receipt — a receipt without a matching action cannot be replayed against a different action.
- **`automated_decision_notice`** is the GDPR Article 22 hook. If the action is a solely-automated decision with a legal or significant effect, this block MUST be present and MUST contain a non-trivial `human_review_right` statement. This is covered in detail below.
- **`revocation_endpoint`** is an explicit URL the user can invoke to withdraw the consent. Burying this in a privacy policy is not conformant.

### The receipt storage contract

Receipts are stored in an append-only log with these guarantees:

- Receipts are signed with the controller's current signing key; the key rotation schedule is part of the audit retention policy.
- Receipts are addressable by `receipt_id`, by `data_subject.subject_id_hash`, and by `agent.id`.
- Receipts are retrieval-enforced at the resource server — a resource server MUST fetch and verify the receipt (or an equivalent verifiable credential) before honouring an action that claims to be covered by consent.
- Receipts are linked back to the registration intake ([mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)) via the agent fingerprint.
- Receipt retention follows the controller's audit retention policy — typically the longer of (i) the receipt lifetime + 1 year, (ii) 6 years for financial contexts, (iii) the local statute-of-limitations floor.

### The receipt / audit-stream relationship

Receipts are not the audit stream — they are inputs to it. Every action the agent takes under a receipt produces an audit event that references the `receipt_id`. Two artefacts, one for authorisation and one for provenance:

- The receipt says "the user consented to this class of action at this moment, under this narration, with this expiration."
- The audit event says "at this moment, the agent took this specific action under this receipt."

A receipt without matching audit events is suspicious (consent granted but never used, perhaps a probe). An audit event without a referenced receipt is a finding (action without authorisation). [mod-308](../mod-308-audit-attribution-and-action-receipts) is the full audit treatment.

## Revocation

Revocation is where most consent architectures fail. The two failure modes are (a) no revocation surface at all ("email legal") and (b) revocation that updates the authorisation server but does not propagate to the resource servers already holding tokens.

The architecture must support three revocation flows:

1. **User-initiated revocation.** The user invokes the `revocation_endpoint` URL from the receipt. The authorisation server flips the receipt state to `revoked`, revokes the OAuth tokens associated with it ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009)), and pushes a Shared Signals Framework / CAEP revocation event to every resource server that holds a bound token ([OpenID SSF](https://openid.net/wg/sse/)). The resource server MUST honour the revocation at next token presentation — refresh-and-retry does not resurrect the grant.
2. **Operator-initiated revocation.** The agent owner or the governance team can revoke all receipts for a given agent fingerprint (e.g., model-digest change, policy breach, decommission). Same mechanism; different initiator identity on the revocation record.
3. **Regulator-initiated revocation.** A DPA, an industry regulator, or a court order revokes a specific user's consent to all agents of a certain class. The mechanism is the same Shared-Signals push; the initiator is recorded as the regulator with the legal citation.

A revocation record itself is a signed artefact:

```json
{
  "revocation_id": "rv-…",
  "receipt_id": "cr-0b2c7f1e-…",
  "revoked_at": "2026-12-01T15:02:00Z",
  "revoked_by": {
    "role": "data_subject | operator | regulator",
    "identity": "user:carol@example.com"
  },
  "reason_code": "subject_withdrew | model_digest_changed | policy_breach | regulatory_order",
  "propagation": {
    "oauth_revoke_endpoints_called": ["https://zendesk.example.com/oauth/revoke", "..."],
    "ssf_events_emitted": ["evt-…"]
  },
  "signature": {"alg": "EdDSA", "kid": "consent-signer-2026-q4", "value": "…"}
}
```

### Propagation discipline

When a revocation lands, the following MUST happen within a declared SLA (typical: 60 seconds for tier-1 / tier-2, 5 minutes for tier-3 / tier-4):

- The authorisation server marks the receipt and associated grants `revoked`.
- The authorisation server calls the OAuth revocation endpoint on every resource server that has been issued a token under the receipt.
- A CAEP revocation event is emitted on the SSF stream subscribed to by resource servers that opted into push-based revocation.
- The agent's running session, if any, receives an in-band signal to drop the token and halt the action in progress. Framework-specific: LangGraph nodes should check a revocation flag on the state; Agents SDK sessions call `cancel()`; this is [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) territory.
- The next audit event for the agent records the revocation.

The failure mode to prevent is a short-lived token that was already issued continuing to work until its own expiry. Short-lived tokens are the mitigation ([mod-305 chapter 6](../mod-305-agent-lifecycle-governance/06-credential-rotation-and-break-glass.md)), but the resource server must still refuse presentation once CAEP has fired — the token's cryptographic validity is irrelevant if the grant has been revoked.

## GDPR Article 22 and the opt-out signal

[GDPR Article 22(1)](https://gdpr-info.eu/art-22-gdpr/) gives data subjects the right not to be subject to a decision based *solely* on automated processing — including profiling — which produces legal effects or similarly significantly affects them. Article 22(2) names three exceptions: necessary for a contract, authorised by Union or Member State law, or based on explicit consent. Article 22(3) requires that even under the exceptions, suitable safeguards must include at least the right to obtain human intervention, express a point of view, and contest the decision.

Translated into agent governance this is a three-part obligation.

### Part 1 — classification

Every agent in the fleet is classified at registration against the Article 22 perimeter. The registration intake has a `decision_support_or_automation` field ([mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)). An agent that performs *solely-automated decisions with legal or significant effects* is in-scope. "Legal or significant effect" is a defined term — read [EDPB Guidelines 1/2024 on the right to object](https://www.edpb.europa.eu/) (and the earlier WP29 Guidelines on Article 22) before deciding. <!-- needs-research: the specific 2026 EDPB guideline on Article 22 in the agent context, if published. -->

### Part 2 — opt-out surface

For every in-scope agent, the consent surface exposes an *opt-out* to the solely-automated pathway. The opt-out is not "stop processing my data"; it is specifically "route my case to a human reviewer." The schema:

```json
{
  "article_22_opt_out": {
    "offered_at": "2026-11-18T09:14:00Z",
    "state": "offered | elected | not_available | legally_overridden",
    "elected_at": "2026-11-19T08:22:00Z",
    "human_review_route": "support-escalation-queue-eu",
    "SLA_hours": 72,
    "legal_basis_if_unavailable": "contract_necessity | member_state_law | explicit_consent"
  }
}
```

If the user elects opt-out, the signal MUST propagate to the agent *at tool-call time* — the agent cannot proceed with the solely-automated path. [Chapter 4](04-approval-gates-for-high-blast-radius-actions.md) covers how the in-session gate reads the opt-out signal.

### Part 3 — propagation at tool-call time

The opt-out is not merely a stored preference. It is an active signal on the authorisation decision at tool-call time. The policy fragment:

```rego
package aicg.consent.v1

# Deny an automated-decision tool call if the subject has elected Article 22 opt-out
deny[msg] {
  input.action.article_22_applicable == true
  input.subject.article_22_opt_out == "elected"
  msg := sprintf(
    "GDPR Article 22 opt-out elected by subject %q; this action class is blocked from the automated path",
    [input.subject.id],
  )
}

# Require that the automated-decision class be classified before enforcement
deny[msg] {
  input.action.may_have_legal_effect == true
  not input.action.article_22_classified
  msg := "action may have legal effect but is not classified against Article 22; registration intake is incomplete"
}
```

The second rule is deliberately paranoid — an unclassified action in-flight is blocked by the policy layer, which forces the registration intake to be completed before the agent reaches production. This composes with the default-deny posture of [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md).

### The human-review route is a product obligation

Article 22(3) requires that even inside an exception, the data subject can obtain human intervention. In the agent context, the human-review route is a staffed queue — not a mailbox. The SLA, routing, and the reviewer's own authority chain are specified by the deployer (and [chapter 7](07-override-hierarchy-and-post-hoc-review.md) describes the override hierarchy). The receipt's `automated_decision_notice.human_review_right` field is the user-facing promise; the queue is the implementation.

## Minors, vulnerable populations, and recital 71

Recital 71 of the GDPR is specifically *"such measure should not concern a child."* The agent fleet's consent architecture must either (a) prove the agent is never engaging with a minor (practically rare), or (b) have minor-detection and route-to-human-intervention logic before any Article 22-scope decision proceeds. Age-gating at delegation-consent time is one mechanism; integration with the deployer's existing age-verification signal is another. Either way, this is a surface the governance contract specifies and the engineering platform builds.

Analogous considerations apply to other vulnerable populations defined in sectoral law (e.g., financial-distress protections, medical-frailty considerations). The registration intake should list the vulnerable populations the agent's purpose may encounter and the consent surface must offer human-intervention routing for each.

## A worked example — `billing-assist-01`

Returning to our running example, the agent's consent architecture is:

- **Delegation consent screen** at authorisation time renders the agent fingerprint, four narrated scopes, the data-flow summary, and the Article 22 opt-out toggle (because the "refund decision" is an automated decision with financial effect).
- **Delegation receipt** issued with `expires_at = issued_at + 30d`, `article_22_opt_out.state = offered` or `elected` depending on the toggle.
- **Per-action approval gate** fires for every refund proposal above €200 and for every outbound email. The gate renders a scope narration constructed from the action parameters, shows the active delegation receipt as the authority chain, and produces a per-action consent receipt on approval.
- **Revocation endpoint** at `https://consent.example.com/revoke/{receipt_id}` is reachable from the receipt and from the user's account settings. Revocation emits a CAEP event; Zendesk (the resource server) drops the bound token within 60 s.
- **Article 22 opt-out** path on election routes the user to the `support-escalation-queue-eu` queue with 72 h SLA; policy layer blocks the solely-automated path at tool-call time for that user.

Exercise-02 is this worked example as a JSON Schema + policy pack.

## Anti-patterns

- **"We don't need per-action consent — the user consented to the agent at onboarding."** That is delegation consent; it authorises the class, not the instance. Per-action consent is the defence against prompt injection and agent drift. The threat model of modern agents makes delegation-only consent inadequate.
- **"Scope narration is marketing copy; the UX team owns it."** Scope narration is a product-of-policy — the rule set governs what must appear, UX implements. Leaving it entirely to the UX team produces narration that is pleasant to read and inadequate to Article 14(4)(a).
- **"Revocation is a button on the privacy page."** Revocation is a signed artefact with SSF propagation. The button on the privacy page is an entry point; it must emit the revocation record and verify propagation.
- **"Article 22 opt-out is a stored flag we check at the end."** It is a policy-layer signal checked at tool-call time. Checking "at the end" means the automated decision has already been taken; the opt-out would arrive too late.
- **"The model digest is UX clutter; users won't understand it."** The model digest is cryptographic material that invalidates the grant when the model changes. That is the point. The consent surface may collapse the display ("Model: Claude 4.6 — details"), but the hash lives in the receipt verbatim.

## What this chapter does NOT cover

- **How OAuth Token Exchange, Step-Up, and CIBA compose with the consent surface for async and long-running flows** — [chapter 3](03-token-exchange-plus-step-up-plus-ciba-flows.md).
- **The automation-bias controls that make the per-action gate actually read** — [chapter 4](04-approval-gates-for-high-blast-radius-actions.md).
- **How a deadman-switch firing interacts with existing consent (the consent is still valid; the agent is just suspended)** — [chapter 5](05-deadman-switches-and-kill-switches.md).
- **Which frameworks render scope narration natively and which require a wrapper** — [chapter 6](06-framework-hitl-primitive-review.md).
- **Who is authorised to approve and revoke at each tier, and how reviewers rotate** — [chapter 7](07-override-hierarchy-and-post-hoc-review.md).

## Summary

- Delegation consent and per-action consent are both required. Delegation authorises the class; per-action authorises the instance. The receipts compose.
- The consent surface MUST render the agent fingerprint (SPIFFE ID, model digest, owner team, purpose), scope narration in the user's language, and the capability fence. These are governance obligations, not UX taste.
- The delegation token binds to the agent via an `act` claim; resource servers pin to the agent ID.
- A consent receipt is a signed artefact with specified fields: data controller, data subject hash, agent fingerprint, scopes with narration, retention, linked action hash (for per-action), revocation endpoint, automated-decision notice, signature.
- Revocation is a signed record propagated via OAuth revocation and CAEP; resource servers honour it within the declared SLA.
- GDPR Article 22 opt-out is a live policy signal at tool-call time, not a stored preference. The opt-out routes the user to a staffed human-review queue, not a mailbox. Minors receive the same route by default.

Continue to [chapter 3](03-token-exchange-plus-step-up-plus-ciba-flows.md) for how Token Exchange, Step-Up, and CIBA compose for the sync, async, and long-running approval scenarios.
