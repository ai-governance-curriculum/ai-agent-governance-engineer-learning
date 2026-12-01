# Token exchange for on-behalf-of chains

> **This chapter answers:** when agent A acts for user U, and then calls agent B to do a sub-task on U's behalf, and then B reaches downstream service S — how does the identity of U, A, and B propagate end-to-end, with scope strictly narrowing instead of broadening, and audience strictly rewriting instead of accumulating?

## Why on-behalf-of is agent-specific

For a plain human-facing API, "on-behalf-of" is a solved problem at a single hop: the user signs in, the client gets a token for the user, the API trusts the token. Agents break the single-hop assumption. A production agent routinely looks like:

```
Human (U) ─authz code─▶ Agent A ─?─▶ MCP server M ─?─▶ Internal API S
                              └─?─▶ Agent B ─?─▶ MCP server N
```

Every `─?─▶` is a question this chapter has to answer. Each hop needs a token that:

1. **Preserves attribution** — a downstream auditor must be able to say "this was U's intent, running through A, who delegated to B, who reached S." If the chain collapses at any hop, audit reconstruction (mod-308) is broken.
2. **Narrows scope** — the token M receives must be narrower than the token U granted A. Scope broadening across hops is the classic confused-deputy failure.
3. **Rewrites audience** — the token M receives must be unusable at N or S. An audience-wide token is one agent compromise away from fleet compromise.
4. **Carries delegation chain** — the receiver must be able to see every hop (U → A → B → N) and refuse if any hop is unauthorised.

[RFC 8693 OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) is the IETF-standard substrate for this. It defines a token-endpoint grant type that takes an upstream token (the *subject*) plus, optionally, an actor token (*who is acting*) and mints a new, downstream-usable token with controllable scope, audience, and type.

## The RFC 8693 request / response in one page

Request (sent to the authorization server's token endpoint):

```
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<token-representing-who-the-action-is-for>
&subject_token_type=<type-of-subject-token>
&actor_token=<token-representing-who-is-acting>              # optional
&actor_token_type=<type-of-actor-token>                       # optional
&audience=<intended-downstream-service>
&scope=<narrower-scope-than-subject-token>
&resource=<explicit-target-resource>                          # optional (RFC 8707)
&requested_token_type=urn:ietf:params:oauth:token-type:access_token
```

The receiving authorization server:

1. **Validates** the `subject_token` (signature, issuer, lifetime, revocation).
2. **Validates** the `actor_token` if present.
3. **Checks policy** — does the acting client (the agent making the token-exchange call) have permission to act on the subject's behalf? Is the requested scope within the subject's grant? Is the requested audience allowed? (The policy layer is the PDP — mod-303.)
4. **Mints** a new access token with a fresh audience (`aud` = the downstream service), a narrowed scope, and — crucially — an `act` claim chain that records the actor(s) on top of the subject. The [RFC 8693 §4.1](https://www.rfc-editor.org/rfc/rfc8693#section-4.1) `act` claim is the delegation-chain carrier that mod-308 relies on.

Response:

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsI...",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "DPoP",   // sender-constrained, chapter 4
  "expires_in": 600,
  "scope": "mcp:catalog.read"
}
```

## Subject token vs. actor token — the delegation grammar

Two token slots in one request. The grammar that this role needs to hold in muscle memory:

- **`subject_token`** = *the party on whose behalf the action is taken*. Usually a token (JWT, SAML, ID token) representing the end user U — so downstream services bill action `S` to `U`, not to the agent. Can also be an upstream service's token when the action is a service-to-service relay.
- **`actor_token`** = *the party that is currently acting*. For a pure impersonation flow, this is omitted — the subject's token is simply exchanged for a downstream-scoped version. For delegation (the normal agent case), the actor token represents the agent (and transitively the agent's chain), and the issued token's `act` claim is populated from it.

Two canonical patterns:

### Pattern 1 — Impersonation ("act *as* U")

The receiver cannot distinguish the agent from U. The agent is invisible to the downstream service; audit attribution relies on external (pre-token-exchange) audit records to know the agent was involved.

```
subject_token = <U's token>
actor_token   = (omitted)
→ new token's sub = U, no act claim
```

**Appropriate for:** very narrow cases where the downstream service must not be told an agent is involved (legacy integrations that cannot parse the `act` chain, or regulatory environments where the attribution must appear to be the user's directly). **The default should not be impersonation — delegation is almost always correct for agents.**

### Pattern 2 — Delegation ("act *on behalf of* U, as agent A")

The receiver sees U as the principal *and* sees A as the actor. The downstream service can audit the agent while treating the authorization as flowing from U.

```
subject_token = <U's token>
actor_token   = <A's token>
→ new token's sub = U, act = { sub: A, [may_act: ...], [act: {...}] }
```

The `act` claim is itself a JSON object with a `sub` for the actor, and nested `act` claims when the chain is deeper than one hop. The [RFC 8693 §4.1 example](https://www.rfc-editor.org/rfc/rfc8693#section-4.1) shows exactly this nesting:

```json
{
  "aud": "https://mcp.example.com/catalog",
  "iss": "https://as.example.com",
  "exp": 1764634200,
  "nbf": 1764633600,
  "sub": "alice@example.com",
  "act": {
    "sub": "agent-fleet.sales.i-04d.9f3c2a",
    "act": {
      "sub": "agent-fleet.router.r-21c.3e5e"
    }
  },
  "scope": "mcp:catalog.read",
  "cnf": { "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I" }
}
```

Read bottom-up: the router agent `r-21c` delegated to the sales agent `i-04d`, which is acting on behalf of Alice at the catalog MCP server. The chain is explicit in the token. Mod-308 reads the `act` chain to build the audit event tree.

## `may_act` — pre-authorising future actors

[RFC 8693 §4.2](https://www.rfc-editor.org/rfc/rfc8693#section-4.2) defines a complementary claim: `may_act`. The subject's token can carry a `may_act` claim listing which actors are permitted to later invoke token-exchange on the subject's behalf. Example on U's upstream token:

```json
{
  "iss": "https://as.example.com",
  "sub": "alice@example.com",
  "aud": "https://api.example.com/sales",
  "exp": 1764655200,
  "may_act": [
    { "sub": "agent-fleet.sales.i-04d.9f3c2a" },
    { "sub": "agent-fleet.sales.i-07e.1a2b" }
  ]
}
```

When agent `i-04d` arrives at the token endpoint with Alice's token as `subject_token` and itself as `actor_token`, the AS checks: is `i-04d` in `may_act`? Yes → exchange succeeds. If an attacker who stole Alice's token tried to exchange it through an unlisted agent, the exchange fails.

`may_act` is the delegation-pre-authorisation primitive. For high-blast-radius agents, pair it with:

- **Narrow `may_act` scope** — list only the specific agent fleet, deployment, or instance that is allowed to delegate.
- **Short subject-token lifetime** — a long-lived subject token with a `may_act` list is a long-lived delegation license. Keep both lifetimes short.
- **Explicit `may_act` opt-in** — never populate `may_act` by default on human-issued tokens; it is a grant, not an inference.

## Scope narrowing — the invariant

The single most important rule across a token-exchange chain: **scope strictly narrows**. Formally:

> At every token-exchange hop, the requested scope must be a non-strict subset of the subject token's scope, and the new access token's scope must equal that non-strict subset — never a superset, never a lateral-shifted scope set.

Violations of the narrowing invariant are the "confused deputy" failure. Examples that should fail every design review:

- Subject token has `mcp:catalog.read`; agent requests `mcp:catalog.write` — **reject** (write is not a subset of read).
- Subject token has `mcp:catalog.read`; agent requests `mcp:catalog.read mcp:scheduling.write` — **reject** (scheduling is not a subset of catalog).
- Subject token has `mcp:catalog.read`; agent requests `mcp:catalog.read` — ✅ (equal is a non-strict subset).
- Subject token has `mcp:catalog.read mcp:scheduling.read`; agent requests `mcp:catalog.read` — ✅ (narrower).

Narrowing is enforced in two places:

1. **At the authorization server** — the AS computes `effective_scope = intersect(requested_scope, subject_token.scope, actor_token.may_act_scope)`. If the intersection is empty, the exchange fails.
2. **At the receiver** — the receiving resource server independently validates that the scope in the received token is sufficient for the operation. Defense in depth.

Mod-303 goes deep on the policy-as-code expression of narrowing rules; for identity purposes in this chapter, the invariant is non-negotiable.

## Audience rewriting — the anti-replay primitive

The `aud` claim on an access token names the resource server that is allowed to accept it. Token exchange rewrites `aud` at every hop so that the token minted for the catalog MCP server is unusable at the scheduling MCP server, even if the scope set overlaps.

The `audience` request parameter (and the related `resource` parameter from [RFC 8707 Resource Indicators](https://www.rfc-editor.org/rfc/rfc8707)) drives the rewrite. Example flow:

```
# Agent A acts on Alice's token. Needs to call catalog AND scheduling. Must
# acquire TWO separate downstream tokens — one per audience.

POST /token
grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<alice-token>
&subject_token_type=urn:ietf:params:oauth:token-type:jwt
&actor_token=<agent-a-client-credentials-token>
&actor_token_type=urn:ietf:params:oauth:token-type:access_token
&audience=https://mcp.example.com/catalog
&resource=https://mcp.example.com/catalog
&scope=mcp:catalog.read

→ receives token_1 with aud=catalog

POST /token
...
&audience=https://mcp.example.com/scheduling
&resource=https://mcp.example.com/scheduling
&scope=mcp:scheduling.read

→ receives token_2 with aud=scheduling
```

Two tokens, two audiences. token_1 presented to scheduling is rejected (wrong `aud`). token_2 presented to catalog is rejected. A compromise of either token is a single-service compromise, not a fleet compromise.

The design rule: **agents acquire per-audience tokens on demand, not one fat token per hop**. A fat token is a replay primitive the first time it crosses a trust boundary.

## Token-type negotiation

RFC 8693 lets the exchanger request a specific *type* of token in response via `requested_token_type`:

| URI | Meaning |
|---|---|
| `urn:ietf:params:oauth:token-type:access_token` | Opaque or JWT access token (most common) |
| `urn:ietf:params:oauth:token-type:refresh_token` | Refresh token |
| `urn:ietf:params:oauth:token-type:id_token` | OIDC ID token |
| `urn:ietf:params:oauth:token-type:saml2` | SAML 2.0 assertion |
| `urn:ietf:params:oauth:token-type:jwt` | Generic JWT |

The most common agent exchange is `access_token` → `access_token` (narrowed scope, rewritten audience, DPoP-bound). Three less common but load-bearing cases:

- **`id_token` → `access_token`** — the headless-CI pattern from chapter 2. The workload-identity OIDC token is a subject token; the AS exchanges it for a resource access token.
- **`jwt` → `access_token`** — a SPIFFE JWT-SVID is the subject token; the AS validates it against the SPIFFE trust-domain JWKS and exchanges it for a resource-specific access token. Chapter 7.
- **`access_token` → `refresh_token`** — rarely correct for agents, because it broadens the lifetime of the chain. Reject by default; only allow for specific confidential-service-agent cases where a long-running batch needs continuity.

## Mapping token exchange to agent topologies

From chapter 2's four topologies:

- **Confidential service agent** (chapter 2 topology 1) acting on behalf of a user — pure RFC 8693 delegation. Subject = U's JWT from Authorization Code + PKCE at bootstrap. Actor = agent's Client Credentials token. New token audience = downstream MCP / resource.
- **Native desktop agent** (chapter 2 topology 2) calling a backend service that itself calls another service on the user's behalf — the backend is the exchanger. Desktop agent sends its own user-bound access token to the backend; backend exchanges it with its own actor token for a downstream-scoped token.
- **Headless CI agent** (chapter 2 topology 3) acting for a service account or a pipeline-triggering user — the subject token is either the workload-identity OIDC token (for pure service-to-service) or the triggering user's token (for user-attributed CI jobs).
- **In-browser extension agent** (chapter 2 topology 4) — the extension calls its backend; the backend does the exchange. Never put the token-exchange call in the browser — it requires presenting an actor credential the browser cannot hold safely.

## Chaining — the N-hop case

Every hop re-invokes token exchange with the previous hop's token as the `actor_token` (and the original user's token still as the `subject_token`). The resulting `act` claim nests, so the chain is reconstructible from the deepest token alone.

A three-hop example: Alice → Router Agent R → Sales Agent A → Catalog MCP M.

```
# Hop 1: R calls A, exchange at AS
subject_token = <alice-token>
actor_token   = <R-token>
audience      = https://agents.example.com/sales
→ token_R→A with sub=alice, act={ sub: R }

# Hop 2: A calls M, exchange at AS
subject_token = <alice-token>                  # original subject preserved
actor_token   = token_R→A                       # carries the R hop
audience      = https://mcp.example.com/catalog
→ token_A→M with sub=alice, act={ sub: A, act: { sub: R } }
```

Two properties that this pattern buys you:

1. **The downstream receiver only sees one token** but can walk the `act` chain to audit the full delegation. No separate out-of-band chain claim required.
2. **Scope narrows at every hop** independently — R may have been authorised for `mcp:*`, A for `mcp:catalog.read mcp:scheduling.read`, the resulting token for `mcp:catalog.read` only. The intersection is enforced by the AS at every hop against *all* prior tokens plus any `may_act` grants.

## Common failure modes

The three patterns this role should be ready to reject on sight:

1. **"Agent A keeps U's access token and re-uses it against every downstream."** Rejected because (a) token audience is not rewritten, (b) the agent's identity does not appear in audit, (c) one token theft = fleet access.
2. **"Agent A exchanges U's token for a bigger scope."** Rejected because scope narrowing is an invariant, not a guideline.
3. **"Agents in the chain omit the `act` claim."** Rejected because audit attribution (mod-308) depends on the `act` chain; delegation without `act` is impersonation, which is an escalation of what U actually granted.

These three failures are what OWASP NHI Top 10 §3 (overprivileged NHIs) and §4 (insecure authentication) look like in practice at the token layer. Chapter 9 maps them back onto the control oracle.

## What this chapter does NOT cover

- **How to sender-constrain the issued tokens so their theft is non-productive** — chapter 4 (DPoP, mTLS).
- **The exact JWT claim profile — issuer, subject format, agent-fingerprint claims, `act` chain shape** — chapter 5 (RFC 9068 and the local profile on top).
- **The authorization-policy expression of the narrowing and the may_act check** — mod-303.
- **The audit-event structure that consumes the act chain** — mod-308.

## Summary

- **Token exchange (RFC 8693)** is the standard on-behalf-of substrate for agents. Use it whenever an agent needs to act for a user or for another agent.
- **Subject token** identifies the principal; **actor token** identifies the agent. Together they produce an issued token with `sub = principal` and `act = { sub: agent, [act: {...}] }`.
- **`may_act`** is the delegation pre-authorisation primitive on the subject token — list the specific agents allowed to delegate; refuse all others.
- **Scope strictly narrows at every hop**; **audience is rewritten at every hop**. Both invariants are enforced at the AS and re-enforced at the receiver.
- The N-hop case produces nested `act` claims that reconstruct the delegation chain from the deepest token alone.
- Three anti-patterns to reject on sight: token re-use across audiences, scope broadening, missing `act` chain.

Chapter 4 moves to the sender-constraint primitives (DPoP, mTLS) that keep a stolen token from being replayable by an attacker who got it off the wire — closing the last part of the token-theft kill chain.
