# OAuth Token Exchange, Step-Up Authentication, and OIDC CIBA — the three approval protocols

> **This chapter answers:** when an agent needs a user's authorisation at tool-call time, which of the three OAuth-family protocols — RFC 8693 Token Exchange, RFC 9470 Step-Up Authentication, and OIDC Client-Initiated Backchannel Authentication (CIBA) — fits which scenario, how do you decide between them, how do they compose into a single end-to-end flow, and what does each produce in receipt terms that the previous chapter's consent-receipt architecture consumes?

## Why three protocols, not one

The user is in one of three temporal relationships with the agent at the moment approval is needed:

- **Sync in-session** — the user is at a browser, the agent is running in a tab or an adjacent chat window, and we can suspend the agent, raise the user's session's assurance level, and resume — all within the same interactive session. This is the Step-Up scenario.
- **Out-of-band interactive** — the user is not at the same channel as the agent (the agent is a back-office process, a chat bot, a workflow runner), but a mobile authenticator or similar device can reach them. The approval is interactive but *decoupled* from the agent's execution channel. This is CIBA.
- **Delegated across services** — the agent itself needs a *different* token to call a downstream service on behalf of the user, where the user's upstream consent already exists but the downstream service wants a token with a different audience and a smaller scope. This is Token Exchange.

A production agent fleet uses all three. They compose cleanly: Token Exchange narrows the scope at every delegation hop; Step-Up raises assurance when a specific scope demands it; CIBA interrupts the flow and routes approval to an out-of-band channel when no sync channel is available.

This chapter is the decision tree, the wire-level shape of each protocol in the agent context, and the composition.

## RFC 8693 — OAuth 2.0 Token Exchange, re-introduced for agents

[RFC 8693](https://datatracker.ietf.org/doc/rfc8693/) specifies a mechanism for a client to present a *subject token* (representing a user) and optionally an *actor token* (representing the client/agent) to an authorisation server and receive a new token whose claims express the delegation chain. The canonical use is service-to-service "on-behalf-of" calls.

The full treatment lives in [mod-302 chapter 3](../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md). Here we restrict ourselves to how it interacts with HITL.

### The claim shape that matters for HITL

A token-exchange result for an agent acting on a user's behalf has this shape:

```json
{
  "iss": "https://auth.example.com/",
  "aud": "https://stripe.example.com/",
  "sub": "user:carol@example.com",
  "client_id": "example-corp-agents",
  "scope": "refund:execute:<=200",
  "act": {
    "sub": "spiffe://corp.example.com/billing-assist-01",
    "fingerprint": "sha256:9c2d…",
    "model_digest": "sha256:3a1f…"
  },
  "may_act": null,
  "exp": 1769040000,
  "iat": 1769036400,
  "acr": "urn:mace:incommon:iap:silver"
}
```

Four properties matter for the HITL contract.

- **`act` is populated with the agent fingerprint.** The downstream resource server can refuse the call if it does not recognise the agent, if the agent is on a block-list, or if the fingerprint does not match the one registered in the AI inventory.
- **`scope` is narrowed at the exchange.** The agent's upstream scope might be `refund:propose:<=200`; the exchange narrows it to `refund:execute:<=200` for the Stripe audience. Narrowing is an *invariant of the exchange*: tokens can only become narrower, never broader.
- **`acr` carries the Authentication Context Class Reference.** This is the hook for Step-Up (below). If the downstream audience requires a higher `acr` than this token carries, the resource server replies with an `insufficient_user_authentication` error and the agent must raise the user's assurance level before retrying.
- **`exp` is short.** The exchanged token is minted for this specific downstream call, not for repeated use.

### The governance contract on token exchange

The governance-engineer contract for token exchange (per [mod-302 chapter 3](../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md)):

1. Every exchange must narrow scope. No lateral or upward scope change is permitted.
2. Every exchange must carry the agent fingerprint in `act`. A missing `act` is a deny at the AS.
3. Every exchange must honour the upstream `acr`. If the downstream requires higher, Step-Up is triggered; it is never silently downgraded.
4. Every exchange is logged as a provenance event on the audit stream.

These are not Step-Up / CIBA concerns per se, but they are the frame inside which Step-Up and CIBA are composed.

## RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge

[RFC 9470](https://datatracker.ietf.org/doc/rfc9470/) specifies what a resource server returns when the presented token's assurance level (`acr`) is lower than the resource server requires, and how the client raises that assurance. It is a *sync in-session* protocol — the user is expected to be reachable at the same channel as the client.

### The wire shape

The resource server replies with an HTTP 401 and a `WWW-Authenticate` header carrying a challenge:

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="insufficient_user_authentication",
                  error_description="High assurance required for this scope",
                  acr_values="urn:mace:incommon:iap:gold",
                  max_age="300"
```

The client — here, the agent — uses this information to request a re-authentication of the user at the required `acr_values` and `max_age`. The authorisation server performs the step-up (e.g., re-prompt for TOTP, WebAuthn passkey, biometric), issues a new ID token with the elevated `acr`, and the client exchanges that for an access token with the new `acr`, or (combined with Token Exchange) exchanges for a downstream audience-bound token at the required assurance.

The agent then retries the resource call with the stepped-up token.

### When Step-Up is the right choice

Step-Up fits when:

- The user is at a channel the client can drive directly (a browser tab, an integrated chat window).
- The approval is for a specific downstream *capability tier*, not for a specific action — "touching tier-1 scopes requires AAL2 within the last 5 minutes."
- The delay introduced (one re-auth prompt, a few seconds) is tolerable at the action's wall-clock budget.

Step-Up is the *wrong* choice when:

- The user is unreachable at the agent's channel. The agent runs out-of-band; the user is on their phone. That's CIBA.
- The decision is per-action, with a per-action narration ("approve this specific refund"). Step-Up raises assurance, not authorises an action — a stepped-up token is still a *class-level* scope grant. Per-action authorisation is the approval-gate's job (chapter 4), possibly composed with CIBA.

### The `acr` catalogue

A production agent fleet declares an `acr` catalogue mapping values to concrete authenticator classes:

| `acr` value | Minimum authenticator | Max age | Typical binding |
|---|---|---:|---|
| `urn:aicg:bronze` | password + session cookie | 24h | session-bound reads |
| `urn:aicg:silver` | password + TOTP or push | 1h | session-bound writes |
| `urn:aicg:gold` | WebAuthn passkey (synced) | 15 min | high-value transfers |
| `urn:aicg:platinum` | WebAuthn attested device-bound + AAL3 verifier | 5 min | break-glass, policy edits |

The catalogue aligns to [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) AAL levels. The resource server MUST reject tokens whose `acr` or `auth_time` fails the policy; the catalogue is enforced at the resource server, not merely advertised. See [mod-303 chapter 7](../mod-303-authorization-and-policy-as-code-for-agents/07-just-in-time-step-up-authentication.md) for the full policy.

### Step-Up composed with Token Exchange

The common combined flow — the agent wants to call Stripe on the user's behalf for a €1,000 refund:

1. Agent exchanges its SPIFFE SVID + user's upstream access token → downstream Stripe-audience token with scope `refund:execute:<=1000` and `acr=urn:aicg:silver` (what the upstream had).
2. Agent calls Stripe. Stripe rejects: `insufficient_user_authentication; acr_values="urn:aicg:gold"; max_age=900`.
3. Agent surfaces a Step-Up prompt to the user (if the user is on a browser alongside). User completes WebAuthn.
4. Agent re-exchanges with the new upstream ID token (now `acr=urn:aicg:gold`, `auth_time` within 900s) → new Stripe-audience token with `acr=urn:aicg:gold`.
5. Agent retries. Stripe honours the call.

Receipts produced:

- One token-exchange audit event per exchange.
- One re-authentication receipt from the authorisation server, carrying the elevated `acr` and `auth_time`.
- One Stripe API call receipt bound to the exchanged token.

If this is *also* subject to per-action approval (because €1,000 is above the agent's class threshold), the per-action approval gate fires between step 4 and step 5. Step-Up and approval gates are orthogonal — Step-Up raises assurance, approval gates confirm the specific act. They can both apply.

## OIDC CIBA — Client-Initiated Backchannel Authentication

[OpenID Client-Initiated Backchannel Authentication Flow — Core 1.0](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) (CIBA) is an OIDC extension that lets a client request authentication of a user *without the user being on the same channel as the client*. The authorisation server reaches the user on a pre-registered authentication device (typically a mobile app) and returns the result to the client's backchannel.

CIBA was built for the exact shape agents produce: a workflow running in a data centre needs explicit authorisation from a user who is somewhere else. It is the primary async-approval primitive.

### The three CIBA modes

CIBA specifies three modes for delivering the result to the client:

- **Poll** — client polls a `token_endpoint` with the `auth_req_id`; receives `authorization_pending` until the user acts; then receives tokens or an error.
- **Ping** — authorisation server calls a client-registered callback when the user has acted; client then calls `token_endpoint` with the `auth_req_id`.
- **Push** — authorisation server pushes the tokens directly to a client-registered callback.

For agent HITL, **Ping** is the recommended default. Poll wastes AS and client resources; Push requires the client to receive raw tokens on a webhook, which complicates sender-constraining and key management. Ping decouples timing without exposing tokens to a webhook body.

### The wire shape

Client (the agent's control plane) submits a signed JWT request to the backchannel authentication endpoint:

```
POST /ciba/auth HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

client_id=example-corp-agents
&scope=openid+refund:approve:<=5000
&login_hint_token=<JWT identifying the user>
&binding_message=Approve refund of €2500 to Acme Billing Ltd from billing-assist-01
&request=<signed JWT carrying acr_values, requested_expiry, etc>
```

The important fields:

- **`binding_message`** is a short human-readable string displayed to the user on the authenticator device. Agent governance requires that this string be *scope-narrated* (per [chapter 2](02-consent-capture-architecture.md)) and include the agent fingerprint reference. "Approve X" is insufficient; "Approve refund of €2500 to Acme Billing Ltd from billing-assist-01" is the minimum. The binding is cryptographic — the AS stores the string hash; the subsequent audit event references it.
- **`login_hint_token`** is a signed assertion identifying which user to prompt. For agents acting on a user's behalf, the agent's control plane constructs this from the delegation receipt.
- **`request`** is a signed JWT carrying policy parameters — `acr_values` (which authenticator class is required), `requested_expiry` (how long the user has to respond), and the resource/audience.

Response:

```json
{
  "auth_req_id": "1c266114-a1be-4252-8ad1-04986c5b9ac1",
  "expires_in": 3600,
  "interval": 2
}
```

The agent now waits for the Ping callback or (if in Poll mode) polls at the specified interval.

On the user's device, the authenticator app presents the `binding_message` and the requested scopes, prompts for the required `acr` (passkey tap, biometric), and the user approves or denies.

On approval, the AS Pings the client's registered callback with the `auth_req_id`. The client exchanges `auth_req_id` at the token endpoint for the access token + ID token.

### When CIBA is the right choice

CIBA fits when:

- The agent runs out-of-band — scheduled, batch, chat-mediated.
- The user is unreachable at the agent's channel but has a registered authenticator device.
- The per-action approval requires an interactive consent, not merely a raised assurance level.
- The approval decision may legitimately take minutes to hours (the agent waits).

CIBA is the *wrong* choice when:

- The user is in the same session as the agent (that's Step-Up).
- No registered authenticator device exists for the user. CIBA presupposes enrolment.
- The action must complete faster than the user's typical response time. If the agent can't wait, the gate rejects by default; "we skipped the gate because we needed speed" is not an acceptable governance posture.

### The CIBA / consent-receipt binding

The per-action consent receipt from [chapter 2](02-consent-capture-architecture.md) is populated from the CIBA result. The fields that come from CIBA:

- `consent_method`: `"ciba_v1"`
- `agent.id`: taken from the agent's exchanged token's `act.sub`.
- `linked_action.action_hash`: hash of the full action parameters, which must equal the hash the AS stored from the `binding_message` payload.
- `agent.model_digest`: taken from the agent fingerprint block the AS re-rendered before prompting the user.
- `consent_decision`: `allow` or `deny`.
- `authentication_context`: `{ "acr": <acr>, "auth_time": <epoch> }`.

The signature on the receipt is produced by the consent authorisation server after the CIBA result. The receipt is then stored and the agent's gate consumes it.

## The decision tree

Given a scenario, which protocol applies? This is the decision tree you should internalise. Exercise-03 extends it.

```
                       is user on the same channel as the agent?
                                   /                \
                                yes                  no
                                 |                    |
             is it a per-action approval,     is user reachable via a pre-registered
             or a class-level step-up?          authenticator device?
                /           \                     /                   \
       per-action       class-level           yes                      no
         gate            Step-Up (9470)        |                        |
         |                                     |                   can approval wait
         |                                  CIBA Ping            until user returns?
       is the action also crossing                                   /           \
       audience / downstream service?                              yes             no
                /        \                                          |              |
              yes          no                                queue approval;   deny by default;
          + Token            just the                       user returns →   log; surface in
          Exchange          per-action                       sync Step-Up    operator review
          (8693)            gate alone                       path on return
          + Step-Up?
```

Three edge cases this tree flattens:

- **Agent acts on *no* user's behalf** (fully autonomous, operator-owned). Then there is no user-side approval; the approval is operator-side, which is simply a signed approval over the operator's identity ([mod-302 chapter 2](../mod-302-non-human-identity-and-oauth-21-for-agents/02-oauth-2-1-baseline-for-agent-clients.md)) + the approval gate from chapter 4.
- **Agent acts on multiple users' behalf in one action** (e.g., broadcasting to a mailing list owned by a team). Each user whose consent is required gets a CIBA prompt; the agent proceeds only if all approvals land (or on a quorum, if the governance policy specifies so).
- **Agent acts on a legal person's behalf** (e.g., acting for a company, not a natural person). The approval chain is the delegated-authority chain inside the legal person — typically this collapses to an operator identity with a documented authority (e.g., a signed CEO delegation). CIBA still applies if the ultimate authoriser is a natural person.

## End-to-end: a worked composition

A concrete billing-assist-01 scenario — the user, Carol, is in a Slack thread with the bot; the agent proposes a €2,500 refund.

**Setup.** Carol delegated at signup; delegation receipt `cr-11…` is active with scopes `zendesk:read, zendesk:note, refund:propose:<=200, refund:approve:<=5000`. Carol has a mobile authenticator enrolled.

**Flow.**

1. Agent decides to propose a refund of €2,500 from a Zendesk ticket. Amount exceeds the auto-approve ceiling of €200.
2. Agent requests an exchange for a Stripe-audience token with scope `refund:execute:<=2500`. The AS checks the delegation receipt — scope `refund:approve:<=5000` covers this — and finds the Stripe RS's policy requires `acr=urn:aicg:gold` for amounts > €1,000.
3. The agent's upstream token has `acr=urn:aicg:silver`. The AS refuses the exchange with an error indicating step-up required.
4. The agent cannot reach Carol on the browser (she's in Slack), so the agent falls back to CIBA. Agent calls `/ciba/auth` with `binding_message = "Approve refund of €2,500 to Acme Billing Ltd (ticket ZD-4418) proposed by billing-assist-01"`, `acr_values=urn:aicg:gold`, `requested_expiry=900`.
5. AS pushes a push-notification to Carol's authenticator. Carol reads the binding message, taps her passkey.
6. AS pings the agent's callback. Agent calls `/token` with the `auth_req_id` and receives an ID token with `acr=urn:aicg:gold` and the corresponding access token.
7. Agent re-exchanges for the Stripe-audience token at `acr=urn:aicg:gold`, scope `refund:execute:<=2500`, 60-second lifetime.
8. Agent calls Stripe. Stripe honours the call. Receipt emitted on the audit stream.
9. Per-action consent receipt `cr-11…-a0042` is written and linked to the delegation receipt. Zendesk ticket gets an internal note with a reference to the approval receipt ID.

Six artefacts produced, all signed, all linked:

- Delegation receipt `cr-11…` (pre-existing).
- CIBA authentication request + response (AS internal).
- Per-action consent receipt `cr-11…-a0042`.
- Two token-exchange audit events (steps 2 and 7).
- Stripe action receipt.
- Zendesk internal note (user-visible).

Any auditor can trace from the Stripe charge back to the Carol-tap in under a minute, with signatures at every hop. That is what "effective oversight" (Article 14) looks like in engineering terms.

## Implementation notes for the three protocols

### Authorisation server support

Not every commercial AS supports all three. At time of writing:

- **Ping Identity** (PingFederate / PingOne) — Token Exchange, Step-Up, CIBA all supported. CIBA is a licensed add-on. <!-- needs-research: current 2026 licensing shape for PingOne CIBA. -->
- **Auth0 / Okta** — Token Exchange supported; Step-Up supported via custom authentication actions; CIBA supported on Okta Workforce / CIAM tiers. <!-- needs-research: current 2026 Okta plan with CIBA included. -->
- **ForgeRock / PingAM** — all three. CIBA is a mature feature. <!-- needs-research: current 2026 feature-flag names. -->
- **Microsoft Entra ID** — Token Exchange via on-behalf-of (not the pure RFC 8693 shape); Step-Up via Conditional Access; CIBA not standard — Microsoft positions push-notification approvals through its Authenticator app as an equivalent, which is *not spec-conformant CIBA*. <!-- needs-research: the 2026 status of Entra's CIBA position. -->
- **Keycloak** — Token Exchange, Step-Up, CIBA; all open-source. CIBA requires the `preview` features flag in older versions. Verify the current stable release.
- **Auth.js / open-source stacks** — typically Step-Up via custom callbacks; neither Token Exchange nor CIBA are first-class. If this is your stack, the governance contract is probably "we are not using agents in regulated contexts."

The *governance posture* is that the fleet declares which authorisation server it uses, verifies that all three protocols are available, and does not deploy agents inside the Article 22 perimeter unless the AS can demonstrate CIBA conformance.

### Policy-as-code for the composition

The Rego policy for the composition — "use Step-Up when sync, CIBA when async, add Token Exchange when crossing audience" — can be codified:

```rego
package aicg.hitl.v1

# Decide which protocol to use for a required approval
approval_protocol[result] {
  input.approval.required == true
  input.user.channel == input.agent.channel
  input.approval.kind == "class_level"
  result := "step_up"
}

approval_protocol[result] {
  input.approval.required == true
  input.user.channel == input.agent.channel
  input.approval.kind == "per_action"
  result := "in_session_gate"
}

approval_protocol[result] {
  input.approval.required == true
  input.user.channel != input.agent.channel
  input.user.ciba_enrolled == true
  result := "ciba"
}

approval_protocol[result] {
  input.approval.required == true
  input.user.channel != input.agent.channel
  not input.user.ciba_enrolled
  input.approval.may_wait_for_user_return == true
  result := "queue_until_user_returns"
}

# No path — deny
deny[msg] {
  input.approval.required == true
  count(approval_protocol) == 0
  msg := "no approval path available for this user/action; deny by default"
}
```

This rule set is exercised in exercise-03.

### Audit stream contributions

Each protocol contributes specific event types to the audit stream (see [mod-308](../mod-308-audit-attribution-and-action-receipts)):

- **Token Exchange** → `token_exchange_v1`: upstream token hash, downstream `aud`, downstream `scope`, `act.sub`, `exp`.
- **Step-Up** → `authentication_elevation_v1`: `sub`, `acr` before, `acr` after, `auth_time`, authenticator class.
- **CIBA** → `backchannel_approval_v1`: `sub`, `binding_message_hash`, `acr`, result, response time, authenticator class.

Each event links to the consent receipt it supports; the receipt links back to the events that produced it. Bidirectional; verifiable in either direction.

## Anti-patterns

- **"We just use long-lived scoped tokens and skip the per-call authorisation."** That is the "agent as a service account" anti-pattern. A compromised long-lived token has an open-ended compromise window and no per-action gate. The agent fleet described by this module uses short-lived tokens exchanged per call.
- **"Step-Up and CIBA are mutually exclusive — pick one."** They are not; they are different scenarios. A mature fleet uses both. The Step-Up path is the fast path; the CIBA path is the out-of-band path.
- **"The CIBA `binding_message` can be the raw tool-call JSON."** It cannot. The authenticator app's user will not read JSON; the approval is not consentful if the user cannot understand what they are approving. Scope-narrated plain text, every time.
- **"Use Push mode so we get the tokens immediately."** Push mode puts raw tokens on a public webhook. Ping mode is almost always the right trade-off; the slight additional round-trip to `/token` is a small price for not having tokens traverse the webhook surface.
- **"Our AS doesn't do CIBA but we have push notifications — close enough."** Push-notification approvals that do not follow the CIBA request/response shape produce audit records that do not compose with standards-aware verifiers. "Close enough" fails on audit. Either use conformant CIBA or declare the Article 22 scope out of reach.

## What this chapter does NOT cover

- **The in-session per-action approval gate shape and the automation-bias controls on it** — [chapter 4](04-approval-gates-for-high-blast-radius-actions.md).
- **The deadman switch, which can suspend the agent even in the middle of a CIBA wait** — [chapter 5](05-deadman-switches-and-kill-switches.md).
- **Which framework exposes these three protocols cleanly and which require wrappers** — [chapter 6](06-framework-hitl-primitive-review.md).
- **Who may approve at each tier and how approvers are rotated** — [chapter 7](07-override-hierarchy-and-post-hoc-review.md).

## Summary

- Three OAuth-family protocols cover the HITL approval surface: Token Exchange (RFC 8693) for narrowing scope across audience hops, Step-Up Authentication (RFC 9470) for raising assurance inside a sync in-session channel, and CIBA (OpenID) for out-of-band interactive approval.
- The decision tree is: same-channel → Step-Up or in-session gate; out-of-band + enrolled authenticator → CIBA; out-of-band + no enrolment → queue-until-return or deny.
- Token Exchange composes with Step-Up and CIBA — the exchange narrows scope and binds to the agent; Step-Up or CIBA raises assurance at the user hop.
- CIBA's `binding_message` is scope-narrated plain text, not JSON. Ping mode is the default; Push mode exposes tokens on a webhook and is almost never justified.
- Each protocol contributes a specific event type to the audit stream and a specific field to the per-action consent receipt. The chain is verifiable end-to-end.
- A fleet whose AS does not support all three cannot carry agents inside the Article 22 perimeter. That is a governance-engineer veto.

Continue to [chapter 4](04-approval-gates-for-high-blast-radius-actions.md) for the design of the per-action approval gate itself — the dual-control, scope narration, cooldown, and override-logging discipline.
