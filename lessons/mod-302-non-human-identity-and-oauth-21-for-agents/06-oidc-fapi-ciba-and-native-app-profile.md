# OIDC Core, FAPI 2.0, CIBA, and the native-app profile

> **This chapter answers:** OAuth 2.1 is the baseline, but it is not the only specification governing agent identity. OIDC Core adds a user-authentication layer. FAPI 2.0 adds hardened primitives for high-risk deployments. CIBA adds backchannel consent. RFC 8252 adds native-app discipline. Which agent topology picks up which profile, and why?

## Why OAuth 2.1 alone is not enough

OAuth 2.1 is an *authorization-delegation* framework — it says how a client gets permission to act on a resource. It does not authenticate end users (that is OIDC), it does not harden high-risk flows (that is FAPI), it does not solve asynchronous consent (that is CIBA), and it does not solve the redirect-return story for native binaries (that is RFC 8252).

Each of these sibling specifications targets a specific agent topology from chapter 2:

| Topology | Companion profile |
|---|---|
| Any agent that authenticates a human user as part of its flow | **OIDC Core** |
| High-blast-radius agent — payments, admin, regulated writes | **FAPI 2.0** |
| Agent acting while the user is offline / asynchronously | **CIBA** |
| Native desktop or mobile-embedded agent | **RFC 8252** |

A single agent commonly sits in more than one profile — a desktop agent (RFC 8252) that calls a financial MCP server (FAPI 2.0) on behalf of a user it signed in with OIDC. The profiles compose; this chapter walks them one at a time and ends with the composition rules.

## OpenID Connect Core — the identity layer

[OpenID Connect (OIDC) Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) is a thin identity layer on top of OAuth 2.0 / 2.1. Where OAuth gives the client an **access token** to call an API, OIDC adds an **ID token** that *authenticates the end user* to the client.

For agents, OIDC is in play whenever:

- A human is signing in and the agent needs to know *who they are*, not just that they authorised the agent.
- A federated identity assertion (workload identity → IdP) crosses a trust boundary (chapter 2's headless-agent topology).
- The delegated flow needs the end user's claims (`email`, `name`, `preferred_username`, `sub`) to attribute an action in audit.

### The ID token

An OIDC ID token is a signed JWT with mandatory claims:

```json
{
  "iss":       "https://as.example.com",
  "sub":       "alice@example.com",
  "aud":       "agent-fleet.sales.i-04d.9f3c2a",    # the client, NOT a resource server
  "exp":       1764634200,
  "iat":       1764633600,
  "nonce":     "6f1a9d3b-0e58-4eaa-9c48-...",
  "auth_time": 1764633540,
  "acr":       "urn:agent-id-assurance:workload-attested",
  "amr":       ["pwd", "mfa"]
}
```

Agent-governance guidance:

- **ID token and access token are structurally distinct.** ID token `aud` is the client; access token `aud` is the resource. Never cross them — the RFC 9068 `typ=at+jwt` check (chapter 5) is the backstop.
- **`nonce` binding** — the client supplied a `nonce` in the authorization request; the ID token must echo it. Prevents token replay into the client.
- **`auth_time` as freshness** — RFC 9470 step-up (mod-303) reads `auth_time` to decide whether to re-challenge before a sensitive action.
- **`acr` / `amr` as assurance** — chapter 8's assurance ladder reads these directly.
- **Treat the ID token as a user identity assertion, not a tool-call authorizer.** Access tokens authorize tool calls; the ID token authenticates the user on whose behalf.

### UserInfo endpoint and discovery

- [OIDC Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) — the AS publishes a `/.well-known/openid-configuration` document. Agents and PEPs should pin their known-good discovery endpoint and refuse to accept configuration from unknown issuers.
- [OIDC UserInfo endpoint](https://openid.net/specs/openid-connect-core-1_0.html#UserInfo) — the client can fetch additional claims about the user with the access token. For agent governance, prefer claims in the ID token where possible; UserInfo is an extra round-trip and an extra attack surface.

### OIDC vs. the agent JWT profile in chapter 5

Both the OIDC ID token and the RFC 9068 access token are JWTs with overlapping claim sets (`iss`, `sub`, `aud`, `exp`, `iat`). They serve different purposes:

- **ID token (OIDC)** → *the user authenticated at time T with method M and class C.* Lives with the agent client. Short-lived (minutes).
- **Access token (RFC 9068, chapter 5)** → *authorises calls to this resource server with this scope.* Travels on the wire, binds to a sender (chapter 4), carries delegation chain.

The two tokens end up at different consumers and must not be substituted for each other.

## FAPI 2.0 — the hardened profile

[OpenID Financial-grade API (FAPI) 2.0 Security Profile](https://openid.net/specs/fapi-2_0-security-02.html) is a hardened OAuth 2.1 / OIDC profile originally commissioned by financial-services groups for open-banking APIs. Its hardening scope is broader than its name — any high-blast-radius agent benefits from treating FAPI 2.0 as the ceiling.

FAPI 2.0's non-negotiables (the short version):

1. **Sender-constrained access tokens** — DPoP (RFC 9449) or mTLS (RFC 8705) required. No bearer tokens.
2. **PAR (Pushed Authorization Request, RFC 9126) required** — authorization-request parameters are POSTed to the AS before the browser redirect, which prevents URL-parameter tampering.
3. **PKCE required** on authorization code flows (consistent with OAuth 2.1 chapter 1).
4. **Private-key client authentication** — `private_key_jwt` or mTLS client authentication. No `client_secret_basic` / `client_secret_post`.
5. **`iss` parameter in authorization responses** — the AS includes `iss` in the response so the client confirms which AS it is talking to; defends against mix-up attacks in multi-AS deployments.
6. **No access tokens in the authorization response** — Authorization Code flow only (consistent with OAuth 2.1 §Implicit removed).
7. **Short lifetimes** — access tokens ≤ 10 min; refresh tokens with aggressive rotation.
8. **No wildcard redirect URIs; one exact `redirect_uri` per request.**
9. **Strong cryptography** — asymmetric signing (PS256, ES256, EdDSA); HMAC banned for cross-boundary.

For agents, FAPI 2.0 as a reference profile:

- **Any T3 (high-blast-radius) agent per mod-307 should be deployed against FAPI 2.0 or an equivalent hardened profile.**
- Write the organisation's agent-identity profile *as a delta against FAPI 2.0* — if you can describe your profile as "FAPI 2.0 plus these three agent-specific claims," interoperability with regulated environments is near-automatic.
- Where the AS does not support FAPI 2.0, document the delta as a finding — reviewers of regulated deployments will ask.

FAPI also has a **Message Signing** profile ([FAPI 2.0 Message Signing](https://openid.net/specs/fapi-2_0-message-signing.html)) that adds signing of specific payloads (detached JWS) for environments where non-repudiation of API requests is required (open-banking initiation, high-value payments). Treat it as the ceiling for agents making mutating financial actions.

## CIBA — backchannel consent

[OpenID Connect Client-Initiated Backchannel Authentication (CIBA)](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) is the IETF/OpenID answer to one specific agent problem: *the agent wants to act on a user's behalf, but the user is not at a browser — they are on their phone, in a conversation, or asleep.*

### The CIBA flow

```
# Step 1 — the agent's backend requests backchannel authentication
POST /bc-authorize HTTP/1.1
Host: as.example.com

client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=...
&scope=mcp:payments.initiate
&audience=https://mcp.example.com/payments
&login_hint=alice@example.com
&binding_message=Authorise $4,300 transfer to Acme LLC
&acr_values=urn:agent-id-assurance:ciba-fresh-consent

# Step 2 — AS returns an auth_req_id and starts a push to the user's
# authenticator (mobile app, hardware token, dedicated consent surface)
{
  "auth_req_id": "a1b2c3...",
  "expires_in": 600,
  "interval": 5
}

# Step 3 — the user sees a push notification: "Authorise $4,300 transfer
# to Acme LLC." and approves (or denies). The user's device is authenticating
# them (biometric, PIN) before the approval, so this is both consent AND
# a fresh authentication event.

# Step 4 — the agent polls the token endpoint (Poll mode) or waits for a
# callback (Push mode) or watches a push (Ping mode) and eventually
# collects a token

POST /token
grant_type=urn:openid:params:grant-type:ciba
&auth_req_id=a1b2c3...

# Response
{
  "access_token": "...",
  "token_type": "DPoP",
  "id_token": "...",     # carries auth_time, acr, amr
  "expires_in": 600
}
```

### What CIBA buys for agents

- **Asynchronous user consent for specific actions.** The agent proposes an action; the user approves or denies on a trusted device. This is the primitive mod-306 (HITL / delegation) builds on for high-blast-radius approvals.
- **Binding message as consent receipt.** The `binding_message` is what the user actually sees; it belongs in the audit event (mod-308) alongside the signed approval.
- **Fresh `auth_time`.** The user authenticated as part of the approval — so the issued token has a fresh `auth_time` the PDP can require.
- **Phishing resistance stronger than Device Grant.** The push lands on the user's registered authenticator, not on a URL the user is told to type.

### CIBA caveats

- The **binding_message** must be truthful. If the agent generates it from an LLM output, prompt injection can manipulate it. Treat the `binding_message` as a user-visible contract — construct it from code, not from a model, for anything mutating.
- **CIBA is an approval primitive, not a session-continuity primitive.** Each high-risk action gets a fresh CIBA — do not cache CIBA approvals for later unrelated actions.
- **Three delivery modes** (poll, ping, push). Poll is simplest and fine for most agents; ping / push save latency when the user approves quickly.

## RFC 8252 — OAuth 2.0 for Native Apps

[RFC 8252](https://www.rfc-editor.org/rfc/rfc8252) is the normative profile for OAuth flows that originate in a native desktop or mobile application. Chapter 2 topology 2 (native desktop agent) and the IDE-plugin agent topology sit squarely in its scope.

Key normative requirements:

### Use the system browser, not an embedded WebView

- **Required.** The authorization request must open in the device's default browser (SFSafariViewController on iOS, Chrome Custom Tabs on Android, system default on Linux / macOS / Windows).
- **Why it matters for agents.** Embedded WebViews (a) can be instrumented by the hosting app to steal credentials, (b) do not share session state with the user's existing browser (so the user is asked to re-enter credentials), (c) defeat the lock-icon / URL trust signals. All three are governance failures.

### Redirect URI options (exactly three)

| Scheme | Shape | Appropriate when |
|---|---|---|
| Loopback IP | `http://127.0.0.1:<random-port>/callback` | Desktop apps that can bind a local port |
| Private-use URI scheme | `com.example.agent:/callback` | Mobile apps with OS-registered custom schemes |
| Claimed HTTPS (universal link / app link) | `https://agents.example.com/callback` | Mobile apps with claimed-origin association (Android App Links, iOS Universal Links) |

Each is registered *exactly* with the AS — chapter 1 Clause 4.

### PKCE mandatory

- Public client; no secret; PKCE S256.

### Refresh token discipline

- Refresh tokens stored in OS keychain where available, DPoP-bound where supported, rotated on use.

### Agent-specific extensions of RFC 8252

Beyond the RFC's text, three additions this role carries:

- **Per-install DCR** — each install of a native agent registers as its own OAuth client (chapter 2), so the exact-match redirect URI is per-instance.
- **Attestation of the native app** — on platforms that support it, use the platform's app attestation (Apple App Attest, Android Play Integrity) as part of the `software_statement` in DCR, so the AS can refuse registration of tampered binaries.
- **IPC discipline** — if the native agent communicates with the browser or with a local credential manager via inter-process channels, those channels must use the OS's authenticated IPC primitives (Unix sockets with uid check, Windows named pipes with ACL, etc.) — not plain loopback HTTP without authentication.

## Composing the profiles — the topology map

Combining this chapter's four profiles with chapter 2's four topologies gives the composition matrix:

| Agent topology | OAuth 2.1 | OIDC | RFC 8252 | FAPI 2.0 | CIBA | Notes |
|---|---|---|---|---|---|---|
| Confidential service agent, acting for itself | ✅ (Client Credentials) | — | — | ⚠️ (if T3) | — | No user; FAPI applies when the resource server requires it |
| Confidential service agent, on-behalf-of a user | ✅ (Token Exchange, chapter 3) | ✅ (ID token as subject assertion) | — | ⚠️ (if T3) | ✅ (for step-up on high-risk actions) | OIDC provides the user's identity; CIBA handles asynchronous consent |
| Native desktop agent | ✅ (Authorization Code + PKCE) | ✅ (ID token) | ✅ required | ⚠️ (if T3 — hard; see below) | ✅ (for actions the user is away from the desktop for) | RFC 8252 governs the redirect and WebView ban |
| Headless CI / infra agent | ✅ (JWT Bearer / Token Exchange) | ✅ (workload-identity OIDC token as subject) | — | ⚠️ (if T3) | ⚠️ (for CI jobs that need operator approval before continuing) | Workload identity is the subject; chapter 7 |
| In-browser extension agent | ✅ (Authorization Code + PKCE) | ✅ (ID token) | — | ⚠️ (if T3) | ⚠️ | Browser substrate limits options; DPoP-bound tokens |

Observations:

- **FAPI 2.0 applies above the baseline.** It is a tier-driven ceiling, not a default.
- **CIBA composes with every topology.** Any time the agent must get fresh consent from a user who is not currently driving a browser, CIBA is the correct primitive.
- **RFC 8252 is topology-specific** — ignore it everywhere except native desktop and mobile.
- **OIDC's ID token is the user-identity substrate** across most topologies; only the self-acting confidential-service agent omits it.

## Tier-driven profile selection

The default picks, by mod-307 tier:

| Tier | Profile floor | Profile ceiling |
|---|---|---|
| **T0** — Read-only, low-value | OAuth 2.1 + RFC 9068 + chapter 5 agent-fingerprint profile | DPoP-bound tokens (chapter 4) |
| **T1** — Mutating, limited blast radius | T0 + DPoP or mTLS binding + OIDC ID token for user flows | — |
| **T2** — Mutating, significant blast radius, regulated data in scope | T1 + CIBA for user approval on specific actions + PAR + stricter lifetimes | — |
| **T3** — High blast radius, regulated writes, financial actions | T2 + **FAPI 2.0** (full profile) + FAPI Message Signing for non-repudiation on mutating calls | — |

This is a default — tie it to your organisation's own mod-307 tiering. The key move is: **document which profile applies at which tier**, and include that as a line item in every agent's risk-classification artifact.

## What this chapter does NOT cover

- **The specific claims in each JWT** — chapter 5 (claim profile) and chapter 7 (SPIFFE SVIDs).
- **How CIBA composes with step-up and dual-control policies** — mod-306.
- **Where FAPI 2.0 appears in the regulatory crosswalk (PSD2 / Open Banking derivation)** — mod-311.
- **Vendor support matrix for these profiles** — mod-310.

## Summary

- **OIDC Core** is the user-authentication layer on top of OAuth 2.1; carried in a distinct **ID token** separate from the access token. Required whenever the agent flow authenticates a human.
- **FAPI 2.0** is the hardened profile for high-blast-radius agents — sender-constrained tokens, PAR, PKCE, private-key client authentication, strong cryptography, short lifetimes. Treat it as the ceiling for T3 agents.
- **CIBA** is the backchannel consent primitive — asynchronous user approval of specific actions, with a `binding_message` that becomes the consent receipt.
- **RFC 8252** is the native-app profile — system browser, loopback or private-use URI redirects, PKCE mandatory. Required for native desktop / mobile agents.
- **Compose the profiles by topology and by tier** — a native desktop agent handling financial writes is RFC 8252 + OIDC + FAPI 2.0 + CIBA all at once.

Chapter 7 moves to the workload-identity substrate — SPIFFE / SPIRE — that feeds the JWT Bearer / Token Exchange and mTLS-binding patterns for agents in orchestrated environments.
