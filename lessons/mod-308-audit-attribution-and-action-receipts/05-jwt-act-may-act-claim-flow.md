# JWT `act` and `may_act` as the cross-service claim-carrying substrate

> **This chapter answers:** when the agent's work crosses three services — the gateway, the policy enforcement point, the downstream MCP server — how does each hop see *both* the agent and the acting-as subject without a side-channel lookup, so the receipt the PEP writes at hop 2 can name the delegation chain with the same force as the PDP's decision at hop 1?

## The attribution substrate

Audit records compose from claims. Chapter 2's receipt names:

- **`identity.agent`** — the agent fingerprint.
- **`identity.subject`** — the acting-as principal.
- **`identity.delegation_chain`** — the full `act` chain.
- **`scopes.may_act_sub_consumed`** — which `may_act` grant admitted this agent.

Every one of those fields derives from a claim in the JWT the PEP received. If the JWT does not carry the claim, the receipt derives it from somewhere else — an HTTP header, a side-channel lookup, a middleware inference — and *that is where audit integrity is lost*. A claim in a JWT is signed by the authorisation server; a claim in an HTTP header is signed by nothing and forgeable by any intermediary.

This chapter is the authoring companion to [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md), which engineered the claim set. This chapter is where you consume it in the audit plane — the exact inverse of chapter 5 of mod-302. You do not re-engineer the profile here; you specify what the audit plane *extracts* from it and what it refuses to proceed without.

## The RFC 9068 + RFC 8693 shape, briefly

Two IETF specifications are load-bearing:

- **[RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)**: the interoperable JWT access-token profile. `typ=at+jwt`, mandatory floor claims (`iss`, `sub`, `aud`, `exp`, `iat`, `jti`, `client_id`, `scope`), asymmetric signing.
- **[RFC 8693 — OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693)**: the token-exchange grant and the `act` / `may_act` claims. `act` records the actor in a delegation; `may_act` pre-authorises future actors.

For agents, the governance profile from mod-302 chapter 5 adds:

- The **agent fingerprint** block (`agent.{id, version, build, deployment, instance, operator, fleet, tier, sdk}`).
- The **session binding** (`session.{sid, parent_sid, task_id, task_turn}`).
- The **sender-constraint** (`cnf.jkt` for DPoP per [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449), `cnf.x5t#S256` for mTLS per [RFC 8705](https://www.rfc-editor.org/rfc/rfc8705)).
- The **authorization_details** (RFC 9396 RAR) when fine-grained per-request authorization applies.

The audit plane's claim extraction depends on every one of these. Its policy is: **if the claim set does not meet the profile, refuse to emit a receipt**. The agent does not proceed with an un-attributable identity.

## The three-hop example — Alice → Router → Sales → MCP

A worked scenario that exercises every claim in the profile.

1. **Alice** signs in on the agent fleet UI. The AS issues a user access token keyed to `sub=alice@company.com` with `may_act` listing the router agents she has authorised.
2. **Router agent** (`router-agent@r-21c`) receives Alice's request. It performs an RFC 8693 token exchange, presenting Alice's token as the `subject_token`. The AS consults the `may_act` on Alice's token, confirms the router is authorised, and issues a new token with `sub=alice@company.com` and `act.sub=agent-fleet.router.r-21c` (plus `act.agent.*` fingerprint fields).
3. **Router dispatches** to the sales agent (`sales-agent@i-04d`). A second token exchange produces a token with nested `act`: `sub=alice`, `act.sub=sales`, `act.act.sub=router`. The chain is self-describing.
4. **Sales agent** calls the **MCP banking server**. The PEP in front of the MCP server validates the token, consults the PDP, and — on admission — emits the action receipt. The receipt's `identity.delegation_chain` flattens the nested `act` into an ordered list: `[router, sales]`. The receipt's `identity.subject` is Alice. The receipt's `scopes.may_act_sub_consumed` pins the exact `may_act` entry on Alice's original token.

The token at each hop:

### Hop 1 — Alice's user token

```json
{
  "iss": "https://as.company.com",
  "sub": "alice@company.com",
  "aud": "https://fleet-gateway.company.com",
  "exp": 1764634200,
  "iat": 1764633600,
  "jti": "u-01HAZ...",
  "client_id": "agent-fleet.gateway",
  "scope": "agent.invoke",
  "auth_time": 1764633500,
  "acr": "urn:nist:800-63:aal2",
  "amr": ["pwd", "webauthn"],
  "may_act": [
    { "sub": "agent-fleet.router.r-21c" },
    { "sub": "agent-fleet.router.r-21d" }
  ]
}
```

### Hop 2 — router's delegated token

```json
{
  "iss": "https://as.company.com",
  "sub": "alice@company.com",
  "aud": "https://fleet-dispatch.company.com",
  "exp": 1764634400,
  "iat": 1764633800,
  "jti": "r-01HAZ...",
  "client_id": "agent-fleet.router.r-21c",
  "scope": "agent.dispatch",
  "act": {
    "sub": "agent-fleet.router.r-21c",
    "agent": {
      "id": "router-agent",
      "version": "2026.12.0",
      "build": "sha256:5e7c9b1a...",
      "instance": "r-21c"
    }
  },
  "session": { "sid": "sess-6a1d4e7b", "task_id": "task-refund-review-4418" },
  "cnf": { "jkt": "7a9f1d3e5c7b9a1f3d5e7c9b1a3f5d7e9c1b3a5f7d9e1c3b5a7f9d1e3c5b7a9f" }
}
```

### Hop 3 — sales's downstream token to the MCP server

```json
{
  "iss": "https://as.company.com",
  "sub": "alice@company.com",
  "aud": "https://mcp.example.com/banking",
  "exp": 1764634500,
  "iat": 1764633900,
  "jti": "s-01HAZ...",
  "client_id": "agent-fleet.billing.i-04d",
  "scope": "mcp:banking.payment.transfer",
  "authorization_details": [
    {
      "type": "mcp_tool_call",
      "server": "mcp.example.com/banking",
      "tool": "payment.transfer",
      "max_amount_eur": 500
    }
  ],
  "act": {
    "sub": "agent-fleet.billing.i-04d",
    "agent": {
      "id": "billing-assist-01",
      "version": "2026.12.1",
      "build": "sha256:1a8c3e5b...",
      "instance": "i-04d",
      "tier": "T2"
    },
    "act": {
      "sub": "agent-fleet.router.r-21c",
      "agent": {
        "id": "router-agent",
        "version": "2026.12.0",
        "instance": "r-21c"
      }
    }
  },
  "session": { "sid": "sess-7b2c9a3f1e", "parent_sid": "sess-6a1d4e7b", "task_id": "task-refund-review-4418", "task_turn": 5 },
  "cnf": { "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I" }
}
```

The PEP at the MCP server sees everything:

- The **principal**: Alice (`sub`).
- The **actor chain**: sales → router → alice (bottom-up read of `act`).
- The **agent fingerprint** for every actor in the chain.
- The **narrow authorisation**: the specific tool call, with the amount cap.
- The **session binding**: parent session, this session, task, turn.
- The **sender constraint**: DPoP thumbprint.

The receipt in [chapter 2](02-action-receipt-schema.md) populates every one of its identity-and-scopes fields from this token *without a side-channel lookup*.

## Extraction into the receipt

The claim-to-receipt mapping is deterministic. Below is the specification an auditor can reconstruct — and that the schema-validator in exercise-05 enforces.

| Receipt field | Source claim | Notes |
|---|---|---|
| `identity.agent.*` | `act.agent.*` (innermost) | The first actor in the chain is the immediate caller |
| `identity.subject.sub` | `sub` | The acting-as principal |
| `identity.subject.acr` | `acr` | May be propagated from the user's original token via the AS |
| `identity.subject.auth_time` | `auth_time` | Age of the user's authentication |
| `identity.delegation_chain` | ordered walk of `act` | Outer to inner; the walk yields a list of subjects / agent-ids |
| `identity.cnf.jkt` | `cnf.jkt` (or `cnf.x5t#S256`) | Proof of sender |
| `identity.token_jti` | `jti` | Revocation lookup key |
| `scopes.oauth_scope` | `scope` | Space-separated → list |
| `scopes.authorization_details` | `authorization_details` | RFC 9396 RAR, if present |
| `scopes.may_act_sub_consumed` | AS-recorded (not in token) | See "may_act consumption trail" below |
| `session.sid`, `session.task_*` | `session.*` | Direct carry |

The claim-to-receipt mapping is one of the module's test oracles. Exercise-05 encodes it in a validator; a mismatch between a token and the receipt it produced is an immediate red flag.

## `may_act` — consumption and its audit trail

`may_act` is carried on the **subject's** token, listing agents pre-authorised to delegate on the subject's behalf. When a token exchange consumes a `may_act` entry, the AS records the consumption:

- The original user token (`subject_token`) presented.
- The `may_act` entry matched.
- The new token (`access_token`) issued.
- The exchange's grant request parameters.

This record is itself an audit event — `aicg.token.exchange` or equivalent, landed in the audit plane by the AS. The receipt at the PEP references the consumption by `may_act_sub_consumed` so the auditor can walk: receipt → `may_act_sub_consumed` → AS exchange record → original user token's `may_act` list → grant history.

Two governance implications:

1. **The AS is an audit emitter.** The AS sits inside the audit plane — it writes `aicg.token.exchange` records on each grant that produced a token. Shared operationally with [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents); the schema here.
2. **A `may_act` list without consumption records is unauditable.** If the AS issues delegated tokens without recording which `may_act` entry authorised them, the receipt's `may_act_sub_consumed` is a claim without a referent. This is a governance failure at the AS layer, not at the PEP.

## Why claims and not headers

An alternative design would propagate the principal and the agent in HTTP headers — `X-Acting-As: alice@…`, `X-Agent: billing-assist-01@…`. Three reasons this fails:

1. **No signature.** Any intermediary can set the header. The PEP has no way to verify the header reflects the actual token-holding principal.
2. **No sender constraint.** DPoP binds the JWT to a key. A header is unbound.
3. **No audit integrity.** The header is ephemeral; the token signature is part of the signed receipt's `identity.cnf.jkt` and `identity.token_jti`.

The header pattern is acceptable only inside a trust boundary — an in-cluster service mesh with mutual authentication — and even there the headers are supplementary, not primary. Audit records derive from the signed JWT, full stop.

## Sender constraint — the `cnf` claim and what it proves

[RFC 9449 (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) and [RFC 8705 (mTLS)](https://www.rfc-editor.org/rfc/rfc8705) define `cnf` — Confirmation. The claim binds the token to a specific key the holder must prove possession of at use time.

For the audit plane:

- `cnf.jkt` is the SHA-256 thumbprint of the public key the token-holder must present at the DPoP proof. A receipt's `identity.cnf.jkt` is the bind; an incident responder can revoke by `jkt` to invalidate every token issued against that key, and an attacker stealing the token cannot present it elsewhere without the key.
- `cnf.x5t#S256` is the client-certificate thumbprint for mTLS-bound tokens. Same discipline.

The receipt records `jkt` (or `x5t#S256`); the PEP verifies the DPoP proof (or mTLS) at admission; the receipt that lands in the audit log is only emitted on a passing verification. A receipt with `cnf.jkt` set and no DPoP proof recorded in the transport metadata is a tamper signal.

## Validation at the audit plane — what to refuse

The audit plane's PEP (which emits the receipt) refuses to proceed if the token:

- Fails signature verification against the AS's JWKS.
- Carries `typ != at+jwt`.
- Is past `exp` or more than 60 seconds future-stamped on `iat`.
- Has an `aud` that does not include this PEP's audience URI.
- Carries a `jti` present in the local replay cache (within DPoP's nonce window).
- Has a `cnf` claim without a matching DPoP proof (or mTLS termination) on the transport.
- Carries `act` nesting that does not resolve — an actor in the chain whose identifier is not registered in the agent registry.
- Carries an `authorization_details` block that exceeds the holder's `scope`.
- Has `agent.tier` that does not match the tier recorded in the classification record for `agent.id` + `agent.version` + `agent.deployment`.

Each of these is a refusal with a reason code emitted as an `aicg.audit.refusal` record. Refusals are themselves audit events — the agent's attempt to act is recorded, even when the attempt fails admission.

## Extracted claims as inputs to the PDP

The PDP from [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md) reads the claim set as policy input. The `act` chain is one of the most-consulted inputs:

```rego
package aicg.authz.v1

# Reject a token-exchange chain that spans tiers downward without consent step-up
deny[msg] {
  outermost := input.token.act.act                              # the user-facing agent
  innermost := input.token.act                                  # the immediate caller
  outermost.agent.tier == "T2"
  innermost.agent.tier == "T1"
  input.token.acr != "urn:agent-id-assurance:ciba-fresh-consent"
  msg := "tier-widening in the delegation chain requires fresh user consent (CIBA)"
}

# Reject an authorization_details with max_amount exceeding the matched may_act grant
deny[msg] {
  entry := input.token.authorization_details[_]
  entry.type == "mcp_tool_call"
  entry.max_amount_eur > input.may_act_grant.max_amount_eur
  msg := sprintf(
    "authorization_details amount (%d) exceeds may_act grant (%d)",
    [entry.max_amount_eur, input.may_act_grant.max_amount_eur],
  )
}
```

These rules read claims; they produce decisions; the decisions land on policy-decision spans; the spans end up in the receipt. The flow is linear: AS mints → PEP validates → PDP decides → PEP emits receipt.

## Short lifetimes and the audit window

Tokens are short-lived by discipline — typically minutes for agent tokens, seconds for FAPI 2.0-profile tokens for high-risk flows. The receipt survives the token. The audit plane's problem is not "the token is still valid" — it is "the token *was* valid at the moment of admission." The receipt pins this with `iat`, `exp`, and the jti.

Revocation is still required even with short lifetimes:

- **Compromise**: a stolen token with 180 seconds remaining is still dangerous; revoke immediately.
- **Operator offboarding**: the agent's operator team changes; revoke in-flight tokens.
- **Policy change**: a tightening of a `may_act` grant invalidates pre-issued tokens that consumed the older shape.

Revocation lists are the AS's responsibility; introspection ([RFC 7662](https://www.rfc-editor.org/rfc/rfc7662)) is the fallback. The audit plane records the revocation events as `aicg.token.revocation`; the receipt is unaffected by later revocation (it names what was true at the moment of admission).

## Anti-patterns

- **"The PEP looks up the agent in a sidecar database to enrich the receipt."** Side-channel lookups are forgeable, slow, and can diverge from the token. Every claim the receipt needs must be in the token.
- **"We trim `act` to save token size."** Trimming the delegation chain destroys the record. If the token is too big, switch to RFC 7662 introspection for latency-sensitive paths; never strip `act`.
- **"`may_act` is a role, like 'trusted-agent'."** `may_act` entries name *specific agents* (by `sub` or by fleet identifier). A role-named `may_act` is a blanket grant — reclassify as a role-based authorisation at the AS layer, do not bake it into `may_act`.
- **"The user's `acr` is `aal2`; that's enough for every agent downstream."** `acr` is not automatically inherited across token exchanges. The AS's policy on `acr` propagation is a governance decision — chapter 2 of mod-306 and the tier-change rules from mod-307 should name when fresh consent is required.
- **"Impersonation tokens instead of delegation tokens — downstream only sees the user."** Impersonation strips the agent from the chain; the audit record loses the agent fingerprint. Default to delegation. Impersonation is an escalation ([mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md)).
- **"The audit plane is downstream of the AS; it doesn't care about the exchange events."** The AS's exchange events are part of the audit substrate. A receipt that references a `may_act` consumption has no provenance without the matching `aicg.token.exchange` record. Treat the AS as an audit emitter.

## What this chapter does NOT cover

- **The authorisation server's own configuration** for issuing these tokens — [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents).
- **The PDP policy language that reads the claims** — [mod-303](../mod-303-authorization-and-policy-as-code-for-agents).
- **The consent-capture pipeline that produces `may_act` grants** — [mod-306 chapter 2](../mod-306-human-in-the-loop-and-delegation/02-consent-capture-architecture.md).
- **The query interfaces that index receipts by subject / agent / act chain** — [chapter 6](06-query-interfaces.md).

## Summary

- Attribution in the audit plane derives from RFC 9068 JWT access tokens carrying RFC 8693 `act` / `may_act` claims; the receipt maps claim-to-field deterministically with no side-channel lookups.
- A three-hop example (user → router → sales → MCP) shows the full chain: user's `may_act`, router's `act`, sales's nested `act.act`, PEP's receipt assembling identity, delegation chain, `may_act_sub_consumed`, scopes, session binding, and sender constraint.
- The AS participates in the audit plane — every `may_act` consumption emits an exchange record; the receipt references it by `may_act_sub_consumed`.
- Validation at the audit plane refuses to emit a receipt on signature failure, `typ` mismatch, `cnf` without matching proof, unresolved `act` chain, authorization_details exceeding scope, or tier mismatch with the classification record.
- Short-lived tokens, hard-signed claims, and content-addressed receipts together give the audit plane a self-describing attribution substrate that survives the lifetime of the token itself.
- Exercise-05 walks the three-hop flow, produces the full set of records (user token, two exchange events, the receipt), and runs the claim-to-receipt validator against the resulting shape.

Continue to [chapter 6](06-query-interfaces.md) for the query surfaces that let auditors, regulators, and engineers each walk this attribution substrate from a different angle.
