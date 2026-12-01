# OAuth 2.1 as the agent identity baseline

> **This chapter answers:** why is OAuth 2.1 the floor rather than OAuth 2.0 for agent identity, which legacy flows does it ban, and what are the non-negotiable primitives (PKCE, redirect-URI exact match, short-lived tokens, rotated refresh tokens) that every agent-identity contract has to start from?

## Why a floor at all

Most engineers arrive at agent-identity work carrying an OAuth 2.0 mental model built for human-facing web apps and SaaS integrations: an authorization code flow with a client secret, a long-lived refresh token, a bearer access token, and a happy path through [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749). That mental model is a liability for agents. OAuth 2.0 is permissive — it allows the Implicit flow, it allows the Resource Owner Password Credentials (ROPC) grant, it allows plain bearer tokens with no sender-constraint, it allows public clients to skip PKCE, it allows loose redirect-URI matching. Each of those knobs is a known-exploited failure mode, and an agent — a non-human, long-lived, often headless principal — amplifies every one of them.

[OAuth 2.1](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) is the IETF OAuth Working Group's consolidation of a decade of security lessons into a single hardened profile. It is not a new protocol — it is OAuth 2.0 with the known-broken parts removed and the known-necessary extensions (PKCE, exact-match redirect URIs) rolled in as baseline requirements. This role treats OAuth 2.1 as the **floor for every agent-identity contract**, no exceptions. The rest of this module lives inside that floor. If a vendor's SDK or an identity provider's "AI feature" prompts you to turn a floor requirement off, that is a governance finding, not a configuration choice.

Three questions this chapter has to answer before anything else in the module makes sense:

1. **What exactly does OAuth 2.1 require that OAuth 2.0 did not?**
2. **Which legacy flows does OAuth 2.1 ban, and why does banning them matter more for agents than for humans?**
3. **Where does the OAuth 2.1 Security Best Current Practice ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)) extend the floor?**

## The OAuth 2.1 floor, in five clauses

OAuth 2.1 is described formally in the Internet-Draft [`draft-ietf-oauth-v2-1`](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) and the companion [OAuth 2.0 Security Best Current Practice (RFC 9700)](https://www.rfc-editor.org/rfc/rfc9700) that most of its hardening clauses derive from. Reading those two documents cover-to-cover is a required engagement for this role. What follows is the five-clause summary this role carries into every design review.

### Clause 1 — PKCE is mandatory for every authorization code flow

[Proof Key for Code Exchange (PKCE, RFC 7636)](https://www.rfc-editor.org/rfc/rfc7636) was originally designed to defend native mobile apps against authorization-code interception. OAuth 2.1 makes PKCE mandatory for **every** authorization code flow, including confidential-client web apps — not just public clients. The code verifier / code challenge handshake is the only general-purpose defence against authorization-code injection that works regardless of client type.

Why this matters for agents: an agent whose authorization code can be intercepted or replayed is an agent whose access tokens can be minted by anyone with transient visibility into its redirect chain. PKCE collapses that attack class. If an agent-identity design review lands on your desk and the authorization code flow is used without PKCE, that is a finding — not a question, a finding.

### Clause 2 — The Implicit grant is removed

OAuth 2.0 defined an **Implicit grant** (`response_type=token`) that returned the access token directly in the browser URL fragment. It was designed for browser-only clients that could not keep a secret; it has been considered broken since 2019 because it leaks access tokens into browser history, referrer headers, server logs, and cross-origin scripts. OAuth 2.1 removes it entirely.

Why this matters for agents: in-browser extension agents and web-page-embedded agents often reach for Implicit as a path of least resistance. OAuth 2.1 says no: use Authorization Code + PKCE instead, even for public clients. The resulting ceremony is slightly longer; the security story is dramatically cleaner.

### Clause 3 — The Resource Owner Password Credentials (ROPC) grant is removed

The **ROPC grant** (`grant_type=password`) let a client collect a user's username and password directly and exchange them with the authorization server for tokens. It existed because some integrations in 2012 had no better option. In 2026 it is a liability: every ROPC-using client is a password-equivalent trust boundary, which defeats the entire point of delegated authorization. OAuth 2.1 removes it.

Why this matters for agents: this is the flow agent builders reach for when they want to let an agent "just log in as the user" — and it is exactly the flow this role must refuse. The correct substitute depends on topology: Authorization Code + PKCE (with the human present), Token Exchange (RFC 8693, when an upstream token already proves the user), or CIBA (OIDC backchannel consent, when the human must consent out-of-band). These all appear in later chapters. The reflex to carry into every review: *if the design uses ROPC, redesign the flow*.

### Clause 4 — Redirect URIs must match exactly

OAuth 2.0 allowed loose pattern matching on redirect URIs (prefix match, regex match, wildcard match). That flexibility is behind a long list of open-redirect, authorization-code-exfiltration, and account-takeover incidents. OAuth 2.1 requires **exact string match** on registered redirect URIs — no wildcards, no prefix matching, no query-string shenanigans.

Why this matters for agents: when an agent fleet is onboarded via Dynamic Client Registration (RFC 7591, chapter 2), each agent gets its own exact-match redirect URI. This is one of the reasons DCR matters so much for agents at scale — you cannot share one registered client with a wildcard redirect across a fleet and stay within the floor.

### Clause 5 — Refresh tokens for public clients must be sender-constrained or rotated

Bearer refresh tokens held by public clients (native desktop agents, browser-embedded agents, CLI-embedded agents) are one of the highest-value secrets in the system — a stolen refresh token mints access tokens indefinitely. OAuth 2.1 requires that refresh tokens for public clients be **either sender-constrained** (DPoP or mTLS, chapter 4) **or rotated** (the authorization server issues a new refresh token on each use and invalidates the previous one). Confidential clients get the same options plus the client secret as an additional binding.

Why this matters for agents: this clause is where most legacy agent scaffolds break. A headless CI agent issuing the same refresh token over and over for weeks violates it. A desktop-embedded agent storing a long-lived refresh token in plaintext in a config file violates it. The correct patterns — rotated refresh tokens for headless agents, DPoP-bound refresh tokens for in-browser or on-device agents — are not optional.

## Flows banned or deprecated under the OAuth 2.1 floor

The useful mental model for a governance-engineering review is a short banned-flows list and an equally short banned-practices list. Memorise both.

### Banned grant types

| Grant | OAuth 2.0 status | OAuth 2.1 status | Why banned (agent frame) |
|---|---|---|---|
| **Implicit** (`response_type=token`) | Allowed | **Removed** | Leaks access tokens into browser history / referrer / logs; no mitigation for an in-browser agent |
| **Resource Owner Password Credentials** (`grant_type=password`) | Allowed | **Removed** | Password-equivalent trust; every client that uses it is one phishing step from account takeover; agents are especially long-lived and cannot be rotated like human passwords |
| **Authorization Code without PKCE** | Allowed (for confidential clients) | **Banned** (PKCE mandatory for all) | Authorization-code injection class of attacks; cross-client abuse; no cost to adding PKCE |
| **Bearer refresh tokens for public clients without rotation or sender-constraint** | Allowed | **Banned** | Refresh-token theft = indefinite access-token minting |

### Deprecated or discouraged practices

| Practice | Status under OAuth 2.1 + RFC 9700 | Agent frame |
|---|---|---|
| Loose redirect-URI matching (wildcards / prefix / regex) | **Banned** (exact match required) | Prevents open-redirect-mediated code exfiltration from agent flows |
| Long-lived bearer access tokens (hours / days) | **Discouraged** | Any agent whose access token is stolen is compromised for the lifetime of that token; prefer short-lived (≤ 1 h, often 5–15 min) + rotation / DPoP / mTLS |
| Access tokens in URL query strings | **Banned** (Authorization header only) | Browser history, referrer, server access logs all leak query strings — agents in headless HTTP contexts still cross these logs |
| Client secrets embedded in public clients | **Banned** (public clients are by definition secretless) | A secret stored in a desktop agent's installer is not a secret |
| Password-based symmetric client authentication over plaintext | **Banned** | Use `client_secret_jwt`, `private_key_jwt`, mTLS, or no secret at all |

## How this intersects with sibling specifications

OAuth 2.1 is not a complete identity specification; it is an authorization-delegation substrate. Several sibling specifications extend it in ways that matter for agents:

- **[OpenID Connect Core (OIDC)](https://openid.net/specs/openid-connect-core-1_0.html)** — adds the identity layer (ID token) on top of OAuth 2.0 / 2.1. Used when there is an authenticating human on the far end. Chapter 6.
- **[FAPI 2.0 Security Profile](https://openid.net/specs/fapi-2_0-security-02.html)** — a hardened OAuth / OIDC profile originally for open banking; requires sender-constrained tokens (DPoP or mTLS), PAR, no symmetric client authentication. The pattern-template for high-blast-radius agents. Chapter 6.
- **[OAuth 2.0 for Native Apps (RFC 8252)](https://www.rfc-editor.org/rfc/rfc8252)** — the normative profile for native desktop and mobile apps; constrains how redirects are handled (loopback, private-use URI schemes, PKCE mandatory). Applies to desktop-embedded agents and on-device CLI agents. Chapter 6.
- **[OAuth 2.0 Pushed Authorization Requests (PAR, RFC 9126)](https://www.rfc-editor.org/rfc/rfc9126)** — authorization request parameters are POSTed to the AS before the browser redirect, which prevents parameter tampering; required by FAPI 2.0 and strongly recommended for high-risk agents.
- **[Rich Authorization Requests (RAR, RFC 9396)](https://www.rfc-editor.org/rfc/rfc9396)** — a structured `authorization_details` parameter that lets a client request narrow, action-specific authorization instead of static scopes. Agent-authorization depth lives in mod-303.

The relationships this chapter wants you to remember:

```
OAuth 2.0 — the original, permissive substrate (do not design against it for agents)
    │
    ├─ OAuth 2.1 — the hardened consolidation (THIS is the floor for agents)
    │     │
    │     ├─ FAPI 2.0 — the financial-grade hardened profile (ceiling for high-risk agents)
    │     ├─ RFC 8252 — native-app profile (desktop / mobile agents)
    │     └─ RFC 9700 — Security BCP (the reasoning behind 2.1's clauses)
    │
    ├─ OIDC Core — identity layer (humans on the far end)
    │     └─ CIBA — backchannel consent (humans approving an agent out of band)
    │
    └─ RFC 8693 Token Exchange — on-behalf-of substrate (chapter 3)
```

## Short-lived tokens and rotation as defaults

OAuth 2.1 does not explicitly set a maximum access-token lifetime — the spec deliberately leaves it to the deployment — but [RFC 9700 Section 4.1](https://www.rfc-editor.org/rfc/rfc9700#section-4.1) frames the trade-off clearly: access-token lifetime is the window during which a stolen token is usable. Most mature deployments land on 5–15 minutes for access tokens, with rotation on every use for refresh tokens. The agent-governance baseline this role should carry into reviews:

- **Access tokens**: ≤ 15 minutes for production agents. Shorter for high-blast-radius agents (mutating financial actions, PII writes). The lifetime should be short enough that the window of exposure is *shorter than your mean time to detect a compromise*.
- **Refresh tokens for confidential agents**: rotated on use, revocable, short absolute lifetime (hours to days) rather than months.
- **Refresh tokens for public agents** (native desktop, browser extension, device-grant bootstrap): rotated on use *and* ideally DPoP-bound or mTLS-bound. Chapter 4.
- **Workload-identity SVIDs for agents in orchestrated environments**: minutes, not hours; the SPIFFE conventions in chapter 7 push this down to 5 minutes or less.

The tension here is operational: a shorter access-token lifetime increases token-endpoint load and increases the surface area of rotation bugs. Every team you work with will try to push the lifetime up. The right counter-argument is not "short is good"; it is "the lifetime must be shorter than your detection window — tell me your detection window first." If detection is 24 hours, a 15-minute token means the attacker gets two or three hits before rotation catches them; a 24-hour token means the attacker gets the full dwell time. Make the trade-off explicit.

## Concrete example — hardening a legacy agent flow

Consider a legacy agent built against OAuth 2.0 in 2022:

```
# BEFORE — OAuth 2.0 scaffold, three findings
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=password        # Finding 1 — ROPC, banned
&username=alice@example.com
&password=hunter2
&client_id=agent-fleet     # Finding 2 — shared client across all agents (no DCR)
&scope=mcp.read mcp.write audit.read admin  # Finding 3 — overbroad static scopes
```

After the OAuth 2.1 floor is applied:

```
# AFTER — OAuth 2.1 compliant scaffold
# Step 1 — agent bootstraps a per-instance client via Dynamic Client Registration (chapter 2)
POST /register HTTP/1.1
Host: as.example.com
{
  "client_name": "sales-agent-prod-us-east-i-04d",
  "redirect_uris": ["https://agent-prod-us-east.example.com/callback/i-04d"],
  "grant_types": ["authorization_code", "refresh_token"],
  "token_endpoint_auth_method": "private_key_jwt",
  "software_statement": "<signed-JWT-from-governance-authority>",
  "software_id": "sales-agent",
  "software_version": "2026.12.1"
}

# Step 2 — human authorizes the agent via Authorization Code + PKCE
GET /authorize?
  response_type=code
  &client_id=<dcr-issued>
  &redirect_uri=https://agent-prod-us-east.example.com/callback/i-04d
  &code_challenge=<S256-hash>
  &code_challenge_method=S256
  &scope=mcp:catalog.read
  &state=<nonce>
  &resource=https://mcp.example.com/catalog

# Step 3 — agent redeems the code
POST /token HTTP/1.1
grant_type=authorization_code
&code=<one-time>
&code_verifier=<raw-verifier>
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<private-key-signed-jwt>

# Access token returned is short-lived (10 min), DPoP-bound, narrowly scoped,
# and audience-restricted to the specific MCP server (chapter 3 handles
# subsequent downstream exchanges).
```

Every one of the three original findings is now closed:

1. ROPC → Authorization Code + PKCE
2. Shared client → per-instance DCR-issued client with exact-match redirect
3. Overbroad static scope → narrow scope + audience restriction + short lifetime

## What this chapter does NOT cover

- **How to pick between the grants** — the agent-topology / grant-flow mapping lives in chapter 2.
- **How to do token exchange for on-behalf-of chains** — chapter 3.
- **How to sender-constrain the tokens with DPoP or mTLS** — chapter 4.
- **What claims the resulting JWT must carry** — chapter 5.
- **How to assurance-rate the whole flow against NIST SP 800-63-4** — chapter 8.

This chapter has one job: state the floor and make the banned flows automatic. The rest of the module lives inside the floor.

## Summary

- OAuth 2.1 is the floor for every agent-identity flow, not a target. Design above it, never below it.
- Five non-negotiable clauses: **PKCE mandatory**, **no Implicit grant**, **no ROPC**, **exact-match redirect URIs**, **rotated or sender-constrained refresh tokens for public clients**.
- Banned flows to carry in muscle memory: **Implicit**, **ROPC**, **Authorization Code without PKCE**, **unrotated public-client bearer refresh tokens**, **loose redirect-URI matching**, **access tokens in URL query strings**, **embedded client secrets in public clients**.
- Short-lived access tokens (≤ 15 min) and rotated refresh tokens are defaults, not optimisations. The specific lifetime is pinned by the mean time to detect a compromise.
- Read [RFC 9700 (OAuth 2.0 Security BCP)](https://www.rfc-editor.org/rfc/rfc9700) alongside the OAuth 2.1 draft — it is the reasoning behind every 2.1 clause.

Chapter 2 maps the surviving grants (Authorization Code + PKCE, Client Credentials, Device Authorization, Dynamic Client Registration) onto the four agent topologies this track cares about: confidential service agent, native desktop agent, headless CI agent, in-browser extension agent.
