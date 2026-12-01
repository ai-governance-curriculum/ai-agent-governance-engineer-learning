# JWT claim profile for agent fingerprint and delegation

> **This chapter answers:** when you crack open an agent's access token, what claims MUST it carry so that an auditor, a PDP, or an incident responder three weeks later can answer "which agent, which version, which deployment, running under which operator's delegation, with what confirmation of the sender, at what instant" — without additional out-of-band lookups?

## Why a profile instead of raw JWT

[JSON Web Token (JWT, RFC 7519)](https://www.rfc-editor.org/rfc/rfc7519) is a flexible envelope — too flexible. Two different authorization servers can both issue "a JWT access token" and produce payloads that overlap on only a couple of claims. For agent governance, the ambiguity is fatal: if your PDP's policy depends on a claim that your AS does not emit, or your auditor needs a claim that one AS emits as `agent_id` and another as `client_name`, your control plane breaks the moment you add a second identity provider.

[RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068) is the IETF-standard answer at the OAuth layer. It defines a mandatory claim set, a mandatory `typ` header, and a signing-algorithm profile that interoperates across servers. It is the **floor** the rest of this chapter extends.

The deliverable from this chapter is a per-organisation **agent JWT claim profile** — the local supplement on top of RFC 9068 that says "every agent token at this organisation MUST carry *this* set of claims with *these* shapes." The profile is the artifact the authorization server team configures against, the PDP team policies against, and the audit pipeline (mod-308) schema-validates against.

## The RFC 9068 floor

An RFC 9068-compliant access token:

### Header

```
{
  "alg": "RS256",                       # or ES256 / PS256 / EdDSA; no HMAC for cross-boundary; no "none"
  "typ": "at+jwt",                      # MUST — distinguishes an access token from an ID token
  "kid": "2026-11-signing-key"          # key id for JWKS rotation
}
```

The `typ` of `at+jwt` is normative. A JWT without `typ=at+jwt` is not an RFC 9068 access token and must be rejected if your resource server expects the profile. (This stops a stolen ID token from being presented as an access token — the two are structurally distinct.)

### Payload — mandatory claims

| Claim | Meaning |
|---|---|
| `iss` | Issuer — the authorization server's URL |
| `sub` | Subject — the principal the token is for (the user in delegation; the agent's client ID in client-credentials; the workload's SPIFFE ID in federation) |
| `aud` | Audience — one or more resource servers the token is valid at (chapter 3 — rewritten per hop) |
| `exp` | Expiration time (Unix seconds) |
| `iat` | Issued-at time |
| `jti` | Unique token identifier — primary key for revocation lists |
| `client_id` | The OAuth client that requested the token |
| `scope` | Space-separated scopes — what the token authorises |

### Payload — recommended claims (RFC 9068 §2.2.3)

| Claim | Purpose |
|---|---|
| `auth_time` | Time of end-user authentication (for freshness) |
| `acr` / `amr` | Assurance / methods of authentication (chapter 8) |
| `cnf` | Confirmation (chapter 4 — `jkt` for DPoP, `x5t#S256` for mTLS) |
| `act` | Actor claim (chapter 3 — delegation chain) |
| `may_act` | Future-delegation allowance (chapter 3) |

The floor above is non-negotiable. Everything in the rest of this chapter supplements it.

## The agent fingerprint — who, what version, which deployment

The RFC 9068 floor answers "who is the principal and which client did they come from." It does not answer the agent-governance-specific question: *which specific agent build, version, deployment, and operator issued this request?* That is the **agent fingerprint**, and it has to be carried in the token.

### Why the fingerprint belongs in the token and not a side-channel

Three reasons:

1. **Audit integrity** — the token is signed by the AS. Every claim in it is part of an authenticated statement. Fingerprint carried in a side-channel (HTTP header, trace context) can be forged by anyone with access to the hop.
2. **Policy decisions** — the PDP needs the fingerprint at decision time. A fingerprint fetched from a sidecar database at decision time adds latency and a failure mode.
3. **Delegation preservation** — when token exchange produces a new token at hop 2, the fingerprint of the hop-1 agent is already in the `act` claim's own claims set. Chain preserved.

### The claim set this role authors as the floor

Below is the claim set you should put in the organisation's agent JWT profile as *the* standard. Every claim name here is a convention — the IETF does not profile them — so pin them in your written profile and treat them as an interoperability-equivalent of the RFC 9068 floor.

```json
{
  "iss":        "https://as.example.com",
  "sub":        "alice@example.com",
  "aud":        "https://mcp.example.com/catalog",
  "exp":        1764634200,
  "iat":        1764633600,
  "jti":        "0f92a2c4-9ea1-4b7a-b2a1-8c0d9f2e2b3c",
  "client_id":  "agent-fleet.sales.i-04d.9f3c2a",
  "scope":      "mcp:catalog.read",

  "agent": {
    "id":          "sales-agent",
    "version":     "2026.12.1",
    "build":       "sha256:1a8c...def",
    "deployment":  "prod-us-east-2",
    "instance":    "i-04d",
    "operator":    "org:revops-team",
    "fleet":       "customer-ops",
    "tier":        "T2",
    "sdk":         "anthropic-claude-agent-sdk@0.9.2"
  },

  "session": {
    "sid":           "sess-7b2c9a3f1e",
    "parent_sid":    "sess-6a1d4e7b",
    "task_id":       "task-2ab8e0",
    "task_turn":     5
  },

  "act": {
    "sub": "agent-fleet.router.r-21c.3e5e",
    "agent": {
      "id":         "router-agent",
      "version":    "2026.12.0",
      "instance":   "r-21c"
    }
  },

  "cnf": { "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I" },

  "acr": "urn:agent-id-assurance:workload-attested",
  "amr": ["spiffe", "dpop"],

  "authorization_details": [
    {
      "type": "mcp_tool_call",
      "server": "mcp.example.com/catalog",
      "tools": ["get_item", "list_items"]
    }
  ]
}
```

Reading top-down:

- The **RFC 9068 floor** fields are intact (`iss`, `sub`, `aud`, etc.).
- **`agent`** is the fingerprint. Every field here is load-bearing and should be enumerable (fixed vocabulary where possible):
  - `id` — the *governance registry* identifier of the agent (not the client ID — the client ID is per-instance from DCR; the agent id is the stable governance identity).
  - `version` — semantic version of the build.
  - `build` — content-addressed build identifier (image digest, binary SHA). Lets an incident responder say "every token from build sha256:1a8c... is revoked" without ambiguity.
  - `deployment` — where it is running (prod / staging / dev; region).
  - `instance` — the specific instance / pod / process.
  - `operator` — the team or human responsible for this agent's operation (not the end-user; the operator).
  - `fleet` — the logical cohort this agent belongs to.
  - `tier` — the deployment-tier identifier from mod-307 (T0 / T1 / T2 / T3). Used by the PDP to gate high-risk actions.
  - `sdk` — the agent SDK and its version. Different SDKs have different default safety behaviours; this lets reviewers filter audit by SDK (mod-304).
- **`session`** carries agent-task session binding. `sid` is this specific agent task's session; `parent_sid` is the orchestrator's session (when this agent is a child of a router). `task_id` groups actions by task; `task_turn` is the 0-indexed turn within the task.
- **`act`** is the RFC 8693 delegation chain. The actor's own fingerprint is embedded inside the actor's claim set so that the chain is self-describing.
- **`cnf`** is the sender-constraint claim from chapter 4.
- **`acr` / `amr`** express assurance (chapter 8).
- **`authorization_details`** is RFC 9396 RAR — narrow, request-time authorization (mod-303).

## Act / may_act — the delegation semantics in detail

Chapter 3 introduced the shape. Here is the operational detail.

### `act` claim nesting

Nested `act` claims reconstruct the delegation chain. Three-hop example (Alice → Router → Sales → MCP):

```json
{
  "sub": "alice@example.com",
  "act": {
    "sub": "agent-fleet.sales.i-04d",
    "agent": { "id": "sales-agent", "version": "2026.12.1" },
    "act": {
      "sub": "agent-fleet.router.r-21c",
      "agent": { "id": "router-agent", "version": "2026.12.0" }
    }
  }
}
```

The audit pipeline reads bottom-up: router delegated to sales, sales acted on behalf of Alice.

### `may_act` — pre-authorised future actors

[RFC 8693 §4.2](https://www.rfc-editor.org/rfc/rfc8693#section-4.2). Carried on the *subject's* token to pre-approve specific agents as delegates.

```json
{
  "sub": "alice@example.com",
  "may_act": [
    { "sub": "agent-fleet.sales.i-04d" },
    { "sub": "agent-fleet.sales.i-07e" },
    { "sub": "agent-fleet.scheduling.s-19a" }
  ]
}
```

Agent governance guidance:

- Populate `may_act` **explicitly**, never by default. Treat it as a user-granted scope.
- Enumerate agents by **instance** for high-blast-radius actions, by **fleet** for lower-tier reads.
- **Short lifetime** on any token that carries `may_act` — a long-lived `may_act` list is a long-lived delegation license.
- **Audit every `may_act` grant and every token-exchange that consumed one** (mod-308).

### Impersonation vs. delegation — the tell in the claim set

- Pure impersonation: new token has `sub = user`, no `act`. The downstream sees the user; the agent is invisible in the token. Audit outside the token is the only trail.
- Delegation: new token has `sub = user`, `act = { sub: agent }`. The downstream sees the user and the chain.

Default to delegation. Impersonation is an escalation of what the user granted.

## Session binding — why session is in the token

Agent sessions are a governance primitive, not just an LLM-application convenience. Consider three incidents:

1. The agent is manipulated by prompt injection in session S. You need to invalidate every token issued *within* S, without invalidating other sessions the same user is running.
2. A tool-call chain in session S writes to a resource. You later need to reconstruct the chain. Every token in the chain should share a session identifier.
3. A high-blast-radius action requires a fresh user consent (step-up, mod-306). You need the token to say "yes, consent was captured within session S at `auth_time=T`."

Session binding in the JWT answers all three:

- `session.sid` — unique per agent task-session. Revocable independently of the user session.
- `session.parent_sid` — when this agent is spawned by an orchestrator, carries the orchestrator's session. Lets revocation cascade.
- `session.task_id` — a `task_id` groups actions that collectively accomplish one user ask. Audit (mod-308) uses it as the primary grouping key for reproduction bundles.
- `session.task_turn` — turn index within the task. Combined with `jti` and `iat` produces a total ordering of the agent's actions within a task.

Together: `(sid, task_id, task_turn, jti, iat)` is the composite key that an audit pipeline uses to reconstruct the agent's work.

## Assurance claims — `acr` and `amr`

[OpenID Connect Core §3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation) defines `acr` (Authentication Context Class Reference) and `amr` (Authentication Methods References). Both apply to access tokens in RFC 9068.

For agents, this role writes an organisation-level `acr` vocabulary that maps to the assurance ladders in chapter 8:

| `acr` value | Meaning |
|---|---|
| `urn:agent-id-assurance:bootstrap-only` | Agent used a short-lived bootstrap credential; not acceptable above T0 |
| `urn:agent-id-assurance:workload-attested` | SPIFFE workload attestation or equivalent (chapter 7) |
| `urn:agent-id-assurance:workload-attested+dpop` | Workload-attested *and* DPoP-bound |
| `urn:agent-id-assurance:fapi-2-0-profile` | Full FAPI 2.0 compliance (chapter 6) |
| `urn:agent-id-assurance:ciba-fresh-consent` | Backchannel consent within the past N seconds (mod-306) |

`amr` is a list of specific methods — `spiffe`, `dpop`, `mtls`, `hwk`, `swk`, `ciba`. The PDP (mod-303) can require specific `amr` values before authorising a high-blast-radius action. The step-up primitive (RFC 9470, mod-303) uses `acr` and `auth_time` to force re-authentication when a stale token is presented for a sensitive action.

## Scopes vs. authorization_details — the correct boundary

- **`scope`** is coarse and static. Suitable for endpoints that handle bulk authorization at the resource-server level.
- **`authorization_details` (RAR, RFC 9396)** is fine-grained and request-specific. The agent declares *exactly* which tool / resource / operation it intends to call; the AS mints a token scoped to that intent.

For agents, the right blend is:

- **Scope** names the resource server tenancy / tier — `mcp:catalog.read`, `internal:api.v1.read`.
- **`authorization_details`** narrows to the specific operation inside that scope — `{"type": "mcp_tool_call", "server": "mcp.example.com/catalog", "tools": ["get_item"]}`.

Mod-303 goes deep on RAR shape for agent policy; chapter 5 only claims that *the JWT must carry it when RAR was used*, and that the AS must reject requests that attempt to use broader scopes than the RAR allowed.

## Token size and encoding discipline

Agent JWTs get big fast. A token with the above claim set, PEM-encoded, often exceeds 2 KB. That is fine until an HTTP header length limit — or a proxy's `max_header_size` default — rejects the request.

Mitigations:

- **Keep the `agent` claim set terse** — enumerated values, no free-form descriptions.
- **Omit redundant claims per audience** — if the resource server does not need `authorization_details`, strip it in the exchange.
- **Consider token introspection ([RFC 7662](https://www.rfc-editor.org/rfc/rfc7662)) for very small latency-sensitive paths** — the token is an opaque ID, the RS asks the AS for the claims. Trade latency for header size.
- **Compressed JWT** via the `zip` header is possible but implementation-spotty; avoid unless all parties support it.
- **Never put PII in the JWT** — the token can land in logs, trace spans, and client-side storage. The `sub` should be a stable identifier, not a human-readable email where possible.

## Signing, rotation, and key management

- **Asymmetric signing only** for anything crossing a trust boundary. `RS256`, `PS256`, `ES256`, or `EdDSA`. Never `HS256` for cross-service. Never `none`.
- **JWKS endpoint at a stable URL** (`https://as.example.com/.well-known/jwks.json`) with well-behaved caching.
- **Key rotation on a published schedule** — the `kid` header on tokens points at the specific key; the RS picks the key from JWKS by `kid`. Rotation should be ≤ 90 days; FAPI pushes it to ≤ 30.
- **Compromise rotation** — a documented runbook for rotating a key out of JWKS, re-issuing tokens, and revoking in-flight tokens (mod-309).
- **Signing key storage** — HSM / cloud KMS, never a flat file. Follow the authentication-provider vendor's guidance.

## Validation — the resource-server checklist

A resource server validating an agent JWT runs through this list every request:

1. Parse header. Reject if `typ != "at+jwt"`.
2. Pick signing key from JWKS by `kid`. Reject if unknown.
3. Verify signature with the chosen `alg`. Reject on mismatch.
4. Validate `iss` against expected issuer.
5. Validate `aud` includes this resource server.
6. Validate `exp` not past, `iat` not future (with 60-second tolerance), `nbf` not future if present.
7. Validate `jti` not in local replay cache (chapter 4 for DPoP; mod-303 for revocation).
8. Validate `cnf` against sender proof (chapter 4).
9. Validate `scope` against the required scope for the endpoint.
10. Evaluate `authorization_details` (RAR) against the specific action.
11. Walk the `act` chain and record it for audit (mod-308).
12. Require minimum `acr` / `amr` for the endpoint; step up (mod-303) if below the required assurance.

This is the specification a platform engineer reads when they build the PEP. Mod-303 operationalises it.

## Revocation — the opposite of long-lived

Even with short-lived tokens, revocation is required for:

- **Compromise response** — stop in-flight tokens from a compromised agent (mod-309).
- **Operator offboarding** — revoke an agent whose operator team is reassigned (mod-305).
- **Policy change** — invalidate tokens that no longer meet a new policy floor.

Two standards in play:

- **[RFC 7009 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)** — the agent or an admin calls the AS's `/revoke` endpoint with a token; the AS adds it to the revocation list.
- **[RFC 7662 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)** — the RS asks the AS whether a token is currently active; the AS checks revocation on each query.

For agents, the hard requirement:

- Token lifetime short enough that revocation plus expiry are the primary enforcement — don't rely on revocation alone.
- Revocation list populated by `jti` and by `cnf.jkt` (so a compromised key invalidates all its tokens).
- RS-side revocation checks on high-blast-radius actions (introspection) and best-effort on low-tier reads.

Continuous evaluation and revocation at the authorization-service layer is CAEP territory — mod-303 covers it.

## What this chapter does NOT cover

- **The policy that reads these claims and decides allow/deny** — mod-303.
- **How the `act` chain is consumed in the audit pipeline** — mod-308.
- **OIDC-specific profile for the ID token** — chapter 6.
- **SPIFFE SVID claims and their mapping to the agent fingerprint** — chapter 7.

## Summary

- Start from **RFC 9068 (JWT Profile for OAuth 2.0 Access Tokens)** — `typ=at+jwt`, mandatory floor claim set, asymmetric signing.
- Add an **agent fingerprint claim** (`agent.{id, version, build, deployment, instance, operator, fleet, tier, sdk}`) so audit and policy can answer "which exact agent did this" from the token alone.
- Add **session binding** (`session.{sid, parent_sid, task_id, task_turn}`) so revocation and reconstruction happen at session granularity.
- Carry the delegation chain in **`act`** (RFC 8693) with the actor's own fingerprint nested inside; pre-authorise future actors with **`may_act`**.
- Carry **sender-constraint** in **`cnf`** (`jkt` for DPoP, `x5t#S256` for mTLS); chapter 4 produced these.
- Use **`acr` / `amr`** to express assurance in a vocabulary the PDP can require against.
- Use **`scope`** for coarse tenancy, **`authorization_details`** (RFC 9396 RAR) for narrow per-request authorization.
- Write the organisation-level agent JWT profile **as a document** — it is the interoperability contract between AS, PDP, PEP, and the audit pipeline.

Chapter 6 positions this JWT profile against the OIDC, FAPI 2.0, CIBA, and native-app specifications — which parts bind at which tier of risk.
