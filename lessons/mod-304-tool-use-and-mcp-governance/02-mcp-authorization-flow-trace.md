# The MCP Authorization flow traced as a governance engineer

> **This chapter answers:** when an agent calls an MCP server for the first time and ends up holding a scoped, audience-bound access token, which specifications fire in which order, which failures the protocol handles for you, and — the whole point — which governance decisions sit above the protocol and remain yours to make?

## Where the authorization requirement lives in the specification

The MCP Authorization section was added in the [2025-03-26 revision](https://spec.modelcontextprotocol.io/) and hardened in the [2025-06-18 revision](https://spec.modelcontextprotocol.io/) that pinned [Protected Resource Metadata (RFC 9728)](https://datatracker.ietf.org/doc/rfc9728/) as the mandatory discovery path. Before reading further, carry two facts into the rest of this chapter.

1. The authorization profile applies to **HTTP-based transports** — HTTP + SSE and the newer streamable HTTP. Local **stdio** MCP servers, which communicate over pipes on the same host, are frequently deployed without OAuth 2.1 because the transport is not network-reachable. A governance engineer does not treat "stdio" as a reason to skip discipline — the server still needs a registry entry, a signed manifest, and supply-chain evidence (chapters [3](03-enterprise-mcp-server-registry.md) and [6](06-tool-supply-chain-governance-sp-800-204d.md)) — but the on-the-wire authorization handshake only applies when the transport is HTTP.
2. The MCP authorization profile layers on top of [OAuth 2.1](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) as taught in [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents/). It assumes the client is already running the OAuth 2.1 floor from [mod-302 chapter 1](../mod-302-non-human-identity-and-oauth-21-for-agents/01-oauth-21-as-the-agent-identity-baseline.md): PKCE, exact-match redirects, no Implicit grant, no ROPC, rotated / sender-constrained refresh tokens. If the client violates the OAuth 2.1 floor, the MCP profile cannot save it.

Everything else in this chapter is the step-by-step mechanical trace and the governance commentary above it.

## The full trace, step by step

Below is the canonical path for a brand-new MCP client that has no prior relationship with an MCP server. Every step cites the specification that normatively governs it. Steps are numbered so the governance decision-point tables later in the chapter can reference them by number.

```
┌────────────┐          ┌──────────────┐        ┌──────────────┐        ┌──────────────┐
│  Agent /   │          │  MCP Server  │        │ Authorization│        │  Human user  │
│ MCP client │          │  (resource)  │        │    server    │        │              │
└─────┬──────┘          └──────┬───────┘        └──────┬───────┘        └──────┬───────┘
      │ (1) tools/call (no token)                      │                       │
      ├──────────────────────▶                         │                       │
      │        (2) HTTP 401, WWW-Authenticate:         │                       │
      │            Bearer resource_metadata="..."      │                       │
      ◀──────────────────────┤                         │                       │
      │ (3) GET /.well-known/oauth-protected-resource  │                       │
      ├──────────────────────▶                         │                       │
      │                 (4) PRM JSON (authorization_servers, scopes_supported) │
      ◀──────────────────────┤                         │                       │
      │ (5) GET /.well-known/oauth-authorization-server                        │
      ├──────────────────────────────────────────────▶ │                       │
      │                              (6) AS metadata (RFC 8414) ──────────────▶│
      ◀──────────────────────────────────────────────┤                         │
      │ (7) POST /register (DCR, RFC 7591)             │                       │
      ├──────────────────────────────────────────────▶ │                       │
      │                 (8) client_id (and client_secret for confidential)     │
      ◀──────────────────────────────────────────────┤                         │
      │ (9) Authorization code flow + PKCE (RFC 7636)  │                       │
      ├──────────────────────────────────────────────▶ │     (10) user consent │
      │                                                ├──────────────────────▶│
      │                                                ◀──────────────────────┤
      │              (11) redirect back with code bound to code_challenge     │
      ◀──────────────────────────────────────────────┤                         │
      │ (12) POST /token (code + verifier + resource=<MCP server URL>)         │
      │                                       (RFC 8707 Resource Indicators)  │
      ├──────────────────────────────────────────────▶ │                       │
      │     (13) access_token (JWT, RFC 9068) with aud=<MCP server URL>        │
      ◀──────────────────────────────────────────────┤                         │
      │ (14) tools/call with Authorization: Bearer <access_token>              │
      ├──────────────────────▶                         │                       │
      │        (15) 200 result after audience/iss/exp/sig/scope validation     │
      ◀──────────────────────┤                         │                       │
```

### Step-by-step citation table

| Step | What happens | Normative source |
|---|---|---|
| 1 | Client attempts a tool call without a token. | MCP specification, Authorization section |
| 2 | Resource server returns HTTP 401 with `WWW-Authenticate: Bearer resource_metadata="<url>"`. | [RFC 9728 §5](https://datatracker.ietf.org/doc/rfc9728/) |
| 3-4 | Client fetches the Protected Resource Metadata document and reads `authorization_servers`, `scopes_supported`, `bearer_methods_supported`. | [RFC 9728](https://datatracker.ietf.org/doc/rfc9728/) |
| 5-6 | Client fetches the Authorization Server Metadata document at `<AS>/.well-known/oauth-authorization-server` and reads `authorization_endpoint`, `token_endpoint`, `registration_endpoint`, `scopes_supported`, `grant_types_supported`, `token_endpoint_auth_methods_supported`. | [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) |
| 7-8 | If the client is not already registered, it runs Dynamic Client Registration. | [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591) |
| 9-11 | Client initiates authorization code flow with PKCE. The `code_challenge` is bound to the code; the user authenticates and consents. | [RFC 6749 §4.1](https://www.rfc-editor.org/rfc/rfc6749) + [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) + [OAuth 2.1 draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) |
| 12 | Client exchanges code for token, supplying `code_verifier` AND a `resource` parameter equal to the MCP server URL. The AS narrows the token's `aud` accordingly. | [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707) |
| 13 | AS returns an access token — JSON Web Token per [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) is the recommended profile — with `aud` restricted to the specific MCP server. | [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) |
| 14-15 | Client retries the tool call with `Authorization: Bearer <token>`. Server validates `iss`, `aud`, `exp`, signature, and the scope required for the invoked tool. | OAuth 2.1 + [RFC 9068 §4](https://www.rfc-editor.org/rfc/rfc9068) |

### Example WWW-Authenticate challenge (step 2)

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="billing-mcp",
                  resource_metadata="https://billing-mcp.example.com/.well-known/oauth-protected-resource",
                  error="invalid_token"
```

### Example Protected Resource Metadata document (step 4)

```json
{
  "resource": "https://billing-mcp.example.com",
  "authorization_servers": [
    "https://as.corp.example.com"
  ],
  "scopes_supported": [
    "invoices:read",
    "invoices:write",
    "refunds:write"
  ],
  "bearer_methods_supported": ["header"],
  "resource_documentation": "https://billing-mcp.example.com/docs",
  "resource_signing_alg_values_supported": ["ES256"]
}
```

### Example access token payload (step 13)

```json
{
  "iss": "https://as.corp.example.com",
  "sub": "alice@example.com",
  "act": {"sub": "orchestrator-agent-prod-7a9f"},
  "aud": "https://billing-mcp.example.com",
  "scope": "invoices:read",
  "client_id": "mcp-client-billing-01",
  "iat": 1733040000,
  "exp": 1733043600,
  "jti": "9d7a-..."
}
```

Three features of that payload land the OAuth 2.1 floor: `aud` is narrowed to a single MCP server ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707)), `act` carries the composite agent principal from [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md), and the token is short-lived so a theft is bounded.

## Governance decision points above the protocol

The specifications above describe what the protocol does. They say almost nothing about **what the enterprise's policy is for each knob the protocol exposes**. The following table is the real content of this chapter — ten decision points this role must take a position on *before* the gateway in [chapter 5](05-mcp-tool-call-authorization-contract.md) is operational.

| # | Decision point | What the spec leaves open | The governance position |
|---|---|---|---|
| D1 | Is this MCP server in our registry at all? | The protocol will happily handshake with any server. | Gateway denies all calls to any server whose URL is not in the signed registry from [chapter 3](03-enterprise-mcp-server-registry.md). Pre-production registration is mandatory. |
| D2 | Which authorization servers are authoritative? | The server's PRM lists `authorization_servers`. The client can honour any of them. | Only the enterprise-approved AS list may issue tokens for our agents. Our client refuses to follow a PRM to a third-party AS. Document which ASs are authoritative per fleet. |
| D3 | Is Dynamic Client Registration allowed, or gated? | [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591) lets any party self-register. | For enterprise AS: DCR requires an initial access token (RFC 7591 §3) bound to a pre-approved client-template. "Open DCR" is a finding, not a configuration. |
| D4 | Is the token audience narrowed per MCP server? | RFC 8707 is optional unless mandated. | Mandatory. Every token request MUST include `resource=<MCP server URL>`. The AS MUST reject requests with ambiguous or missing `resource`. Enforced at AS and verified at gateway. |
| D5 | Which scopes are approved for which agents? | The AS will issue whatever scopes it is configured to. | Scope allow-list comes from the registry entry (chapter 3) cross-referenced against the agent's tier (mod-307). The AS consults a policy decision point (mod-303) at issuance time. |
| D6 | Is the tool manifest signed and verified? | Nothing in the MCP spec requires signing. | Mandatory signing with Sigstore/cosign over the canonicalised `tools/list` response ([chapter 6](06-tool-supply-chain-governance-sp-800-204d.md)). Gateway verifies on every manifest refresh. |
| D7 | What consent does a side-effect tool require? | The spec says clients "SHOULD" obtain user consent. | Side-effect tools (destructiveHint = true, or writes to tier >= N data domain) require a consent receipt ([chapter 4](04-tool-scope-approval-and-consent-receipts.md)) and, above tier T, a step-up (RFC 9470, mod-303 chapter 7). |
| D8 | What happens to tokens when the user's session is revoked? | OAuth tokens remain valid until `exp` by default. | CAEP SET events (mod-303 chapter 8) propagate revocation across the fleet; gateway consults a revocation table before every call. |
| D9 | What happens in incident mode? | Nothing in the spec changes behaviour under incident. | A per-fleet incident-mode flag (mod-309) tightens scope allow-lists, forces step-up on all tier >= 2 calls, or disables a server entirely. Gateway reads the flag on every call. |
| D10 | What is logged, and where? | The spec says nothing about telemetry. | Every successful and denied call emits an action receipt (mod-308) that references the consent receipt (chapter 4), the token `jti`, the agent chain, and the tool arguments digest. |

Every decision in the table is *orthogonal to the protocol*. The protocol can execute flawlessly and the governance decisions above can still reject the call — and they MUST, if this role has done its job.

## A worked failure-mode walk

A single trace never tells you much. Walk the same flow against a representative mistake class.

### Failure A — The MCP server points at a third-party AS we do not trust

Step 4 returns a PRM listing `authorization_servers: ["https://auth.badvendor.com"]`. The protocol says the client MAY follow that. **Governance position D2 says the client MUST NOT** — only ASs on the enterprise allow-list are acceptable. The client refuses, logs the finding, and the gateway holds the server at pre-production until the registry entry explicitly declares an acceptable AS.

### Failure B — Open DCR without a bootstrap trust anchor

Step 7 succeeds against an AS that allows any party to register a client. The protocol produces a valid `client_id`. **Governance position D3** says the AS is misconfigured; the client registration should require an initial access token tied to a pre-approved template. The finding goes to the AS operator, not the MCP server.

### Failure C — Token issued without resource narrowing

Step 12 is executed by a client that forgot to include `resource`. The AS returns a token with `aud` equal to the entire catalogue of registered resources. The protocol is silent on this. **Governance position D4** says both the client (must include `resource`) and the AS (must reject the request without it) are in violation. The gateway rejects the call because `aud` is too broad, the finding goes to both roles.

### Failure D — Tool not in the registry's approved manifest

Step 14 invokes a tool `send_payment` that the MCP server supports but that is not in the approved manifest for this fleet. The protocol permits the call; **governance position D1 + D6** says the gateway denies it (tool name not in signed manifest). Whether the gateway surfaces a specific denial reason to the agent is itself a design choice ([chapter 5](05-mcp-tool-call-authorization-contract.md)).

### Failure E — Human session revoked after token issuance

Between step 13 and step 14, the human user's session is revoked (laptop stolen, role change, OffBoarding). The access token has 55 minutes left. **Governance position D8** says the gateway consults the CAEP-fed revocation table on every call and rejects any call whose underlying session token has been revoked. One-second propagation SLO from mod-303 chapter 8 is the target.

### Failure F — Incident mode active

The tier-1 incident mode is flipped by the on-call. **Governance position D9** says tier >= 2 MCP calls are denied until the flag clears, regardless of valid tokens. The gateway reads the flag on every call.

Build the failure catalogue once; use it as the acceptance oracle for the gateway in [chapter 5](05-mcp-tool-call-authorization-contract.md) and the conformance harness the platform engineer owns.

## Threats the flow neutralises when done right

- **Confused-deputy and token reuse across resources** — audience narrowing per RFC 8707 (D4) prevents a token minted for `billing-mcp` from being replayed against `crm-mcp`.
- **Authorization-code injection** — PKCE (step 9) prevents a stolen code from being exchanged by anyone other than the client that initiated the flow.
- **Scope creep** — the token carries only the scope requested; the registry constrains which scopes are issuable at all (D5).
- **Bearer theft via long-lived tokens** — short-lived access tokens (OAuth 2.1 floor) + rotated / sender-constrained refresh tokens ([mod-302 chapter 4](../mod-302-non-human-identity-and-oauth-21-for-agents/04-sender-constrained-tokens-dpop-and-mtls.md)) bound the stolen-token blast radius.
- **Unknown-server impersonation** — only servers in the signed registry (D1) are reachable through the gateway, so an attacker cannot stand up a rogue MCP endpoint and get traffic routed to it.

## Threats the flow does NOT neutralise

- **Indirect prompt injection via tool OUTPUT** — the access token proves the caller was authorised; it says nothing about whether the content the tool returns is safe for the model to consume as text. Defence lives in [chapter 5](05-mcp-tool-call-authorization-contract.md) invariants (output-schema validation, isolation of tool-returned text from instruction channel) and the red-team methodology owned by `ai-risk-engineer`. See [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md) for the threat framing.
- **Supply-chain compromise of the MCP server itself** — the token is valid; the server is malicious. [Chapter 6](06-tool-supply-chain-governance-sp-800-204d.md) is the discipline that catches this.
- **Excessive agency once a tool is callable** — the token proves authorisation to call `transfer_funds`; it says nothing about whether the specific transfer the agent decided to execute is appropriate. Defence lives in the scope approval workflow ([chapter 4](04-tool-scope-approval-and-consent-receipts.md)), the step-up policy ([mod-303 chapter 7](../mod-303-authorization-and-policy-as-code-for-agents/07-just-in-time-step-up-authentication.md)), and the human-in-the-loop primitives ([mod-306](../mod-306-human-in-the-loop-and-delegation)).
- **Delegation chain abuse under A2A** — the trace above is single-hop. Chapter 7 extends every decision point across agent-to-agent delegation.

## Governance decision ownership map

Different peers own different decisions. Use this when assigning a finding.

| Decision | Primary owner | Supporting |
|---|---|---|
| D1 (registry membership) | this role | `agent-platform-engineer` operates the registry service |
| D2 (authoritative ASs) | this role | identity platform team |
| D3 (DCR gating) | identity platform team | this role reviews policy |
| D4 (audience narrowing) | this role (contract) + AS operator (enforcement) | `agent-platform-engineer` (gateway) |
| D5 (scope allow-list per agent) | this role + risk owner (via approval workflow) | `ai-risk-engineer` (effectiveness evidence) |
| D6 (signed manifest) | this role (contract) | `agent-platform-engineer` (verification pipeline) |
| D7 (consent for side-effect tools) | this role | mod-306 HITL designers |
| D8 (revocation propagation) | this role (SLO) | `agent-platform-engineer` (CAEP wire) |
| D9 (incident mode) | this role (policy) | mod-309 incident commander (toggle) |
| D10 (receipt logging) | this role (schema) | `agent-platform-engineer` (audit sink) |

## Anti-patterns

- **"We'll onboard the server now and fix the authorization later."** Any MCP server reachable without going through the ten decision points above is an un-governed tool surface. Pre-production servers must also be in the registry.
- **"We trust the vendor's AS, let's follow their PRM."** D2 exists for a reason. Vendor-operated ASs are vendors — they can be compromised, misconfigured, or captured. Enterprise agents consume vendor servers through the enterprise's own AS wrapper; ingestion patterns live in [chapter 9](09-tool-registry-vendor-landscape-and-build-vs-buy.md).
- **"Audience narrowing is a nice-to-have."** D4 is the entire reason the token is scoped. Without it the confused-deputy attack is open season.
- **"The SDK handles this, we don't need a gateway."** Many SDKs do not implement D4, D6, or D8 correctly, and even the ones that do are a defence-in-depth layer. The gateway is the per-call deny-by-default choke point. [Chapter 5](05-mcp-tool-call-authorization-contract.md) and [chapter 8](08-agent-sdk-governance-rubric.md) separate the two.

## Companion exercise

[Exercise 01](exercises/exercise-01-mcp-authorization-flow-trace-as-governance-engineer.md) asks the student to produce a governance-annotated trace for a specific onboarded MCP server — the same sequence as this chapter, but with the ten decision points filled in for the student's chosen fleet, and a failure-mode table that reflects their enterprise's AS policy.

## Summary

- The MCP Authorization flow composes OAuth 2.1 with Protected Resource Metadata ([RFC 9728](https://datatracker.ietf.org/doc/rfc9728/)), Authorization Server Metadata ([RFC 8414](https://www.rfc-editor.org/rfc/rfc8414)), Dynamic Client Registration ([RFC 7591](https://www.rfc-editor.org/rfc/rfc7591)), PKCE ([RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)), Resource Indicators ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707)), and the [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) JWT profile.
- Ten governance decision points sit above the protocol — registry membership, authoritative AS list, DCR gating, audience narrowing, scope allow-list, signed manifest, consent for side-effect tools, revocation propagation, incident mode, and audit receipts.
- The protocol neutralises token reuse, code injection, and scope creep; it does NOT neutralise indirect prompt injection, supply-chain compromise, excessive agency, or A2A delegation abuse — all of which get their own chapters.
- Decision ownership splits cleanly: this role authors contracts and policies; `agent-platform-engineer` operates the AS and gateway; `ai-risk-engineer` validates effectiveness; identity-platform peers run the AS platform itself.

The next chapter turns decision point D1 — *is this MCP server in the registry* — into a schema and an intake workflow. Continue to [chapter 3](03-enterprise-mcp-server-registry.md).
