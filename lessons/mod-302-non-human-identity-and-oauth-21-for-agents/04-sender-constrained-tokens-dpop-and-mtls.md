# Sender-constrained access tokens — DPoP and mTLS

> **This chapter answers:** when an agent's bearer token leaks — through log capture, through a memory read, through an intermediary proxy misconfiguration, through a compromised sub-tool — how do you make that stolen token non-productive for the attacker? The answer is to bind the token to a cryptographic key the attacker did not get.

## Bearer tokens are the problem

An access token with `token_type: "Bearer"` is a password. Anyone who presents it is treated as the legitimate client. That worked well enough in the OAuth 2.0 world of short-lived web sessions and tightly-scoped SaaS APIs. It is the wrong default for agents.

Agents amplify bearer-token risk for structural reasons:

- **Long-lived, often headless process** — the token lives in process memory, in refresh caches, in audit logs, in distributed tracing spans, and in tool-call arguments. Every one of those is a leak surface.
- **Tool-chain propagation** — the agent hands tokens to sub-tools, MCP servers, and A2A delegate agents. Every hop adds a trust surface that the agent did not design.
- **Prompt-injection surface** — a malicious tool response or a poisoned document can trick an agent into echoing a token back to a tool whose output goes to the attacker. [OWASP LLM01 (Prompt Injection)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) is a token-leak risk once tool use is in play.
- **Shared deployment context** — agents often share host memory with other workloads; container escape and sidecar compromise are realistic.

[RFC 9700 §3](https://www.rfc-editor.org/rfc/rfc9700#section-3) is explicit: *access tokens should be sender-constrained in deployments where leaked tokens would cause harm*. For agents handling anything above a trivial blast radius, "sender-constrained" is the floor.

Two IETF-standard primitives give you that:

- **[DPoP (RFC 9449)](https://www.rfc-editor.org/rfc/rfc9449)** — application-layer proof-of-possession using an asymmetric key the client holds.
- **[mTLS-bound access tokens (RFC 8705)](https://www.rfc-editor.org/rfc/rfc8705)** — transport-layer proof-of-possession using the client's TLS certificate.

They are not alternatives for every situation — each is correct in different topologies.

## DPoP in one page

[OAuth 2.0 Demonstrating Proof of Possession (DPoP, RFC 9449)](https://www.rfc-editor.org/rfc/rfc9449) is an application-layer scheme. The client generates an asymmetric keypair, keeps the private key, and includes a short-lived signed JWT — the *DPoP proof* — in a `DPoP` HTTP header on every request. The authorization server binds the issued access token to the public key by embedding the key's JWK thumbprint in the token's `cnf` claim.

A request to an RS looks like:

```
GET /mcp/catalog/items HTTP/1.1
Host: mcp.example.com
Authorization: DPoP eyJhbGciOiJSUzI1NiIsI... (access token with cnf.jkt)
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsI...               (fresh DPoP proof JWT)
```

The DPoP proof JWT:

- `typ`: `dpop+jwt`
- `alg`: asymmetric signing algorithm (ES256, RS256, EdDSA; **never** `none`, never HMAC)
- `jwk`: the client's public key, embedded in the header
- Payload claims:
  - `jti` — unique identifier (resource server MUST reject replays)
  - `htm` — HTTP method of the request (`GET`)
  - `htu` — target URI (`https://mcp.example.com/mcp/catalog/items`)
  - `iat` — issued-at timestamp (RS enforces a short acceptance window, typically 60 s)
  - `ath` — hash of the access token (binds the proof to that specific token — prevents cross-token replay)
  - `nonce` — optional; the RS can challenge for a nonce to defeat offline-pre-generated proofs

The access token's `cnf` (confirmation) claim per [RFC 7800](https://www.rfc-editor.org/rfc/rfc7800):

```json
{
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  }
}
```

`jkt` is the SHA-256 thumbprint of the JWK per [RFC 7638](https://www.rfc-editor.org/rfc/rfc7638). The resource server verifies that the DPoP proof's `jwk` hashes to the `cnf.jkt` value. If it does not, the request is rejected regardless of the access token's validity.

The security story:

1. **Stealing the access token alone is non-productive** — the attacker also needs the private key.
2. **The private key never travels the wire** — the client signs the DPoP proof in process; only the public key (in the proof's header) is sent.
3. **Each proof is single-use-per-resource** — different `htm` / `htu` / `ath` for each request; `jti` prevents replay.
4. **Proofs are short-lived** — the 60-second acceptance window means stolen proofs are nearly instantly stale.

### Refresh-token binding

DPoP also binds *refresh tokens* for public clients. The authorization server returns `token_type: "DPoP"` on the token-endpoint response; refreshes require a DPoP proof. This is one of the two acceptable patterns under the OAuth 2.1 Clause 5 (chapter 1) rule for public-client refresh tokens.

## mTLS-bound tokens in one page

[OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens (RFC 8705)](https://www.rfc-editor.org/rfc/rfc8705) is the transport-layer alternative. The client authenticates to the authorization server via mTLS — presenting its own X.509 certificate during the TLS handshake. The AS binds the issued access token to the SHA-256 hash of the certificate.

The confirmation claim:

```json
{
  "cnf": {
    "x5t#S256": "bwcK0esc3ACC3DB2Y5_lESsXE8o9ltc05O89jdN-dg2"
  }
}
```

`x5t#S256` is the SHA-256 thumbprint of the DER-encoded client certificate. The resource server:

1. Requires a client certificate on the TLS connection (standard mTLS termination).
2. Computes the certificate's SHA-256 thumbprint.
3. Rejects the request unless that thumbprint matches the access token's `cnf.x5t#S256`.

The security story is identical in shape to DPoP — the token is useless without the private key corresponding to the bound certificate — but implemented at the transport layer instead of the application layer.

Two flavours of mTLS client authentication (both normatively defined in RFC 8705):

- **PKI-based (`tls_client_auth`)** — the client's certificate is issued by a CA the AS trusts; the AS validates the chain and matches a registered DN / SAN.
- **Self-signed (`self_signed_tls_client_auth`)** — the client's public key is registered with the AS directly (via `jwks_uri` or an inline `jwks`); the AS matches the presented certificate's public key against the registration.

Either flavour produces the same `x5t#S256` binding on the issued access token.

## DPoP vs. mTLS — the decision matrix

| Dimension | DPoP (RFC 9449) | mTLS (RFC 8705) |
|---|---|---|
| **Layer** | Application (HTTP header) | Transport (TLS handshake) |
| **Infrastructure cost** | Low — no CA, no cert rotation | High — client CA, cert enrollment, rotation, OCSP / CRL |
| **Works through L7 proxies that terminate TLS** | ✅ (headers pass through) | ❌ (TLS terminated at proxy loses client cert unless specifically forwarded) |
| **Works in a browser extension / in-browser agent** | ✅ (WebCrypto keypair in extension) | ❌ (browsers do not expose client certs to extension content securely) |
| **Works in a native desktop agent** | ✅ (OS keychain for keypair) | ⚠️ (possible but OS integration is heavier) |
| **Works in a confidential service agent on a service mesh** | ✅ | ✅ (and the mesh often already does mTLS, so cost is zero marginal) |
| **Primitive for the FAPI 2.0 financial-grade profile** | ✅ | ✅ (either is required) |
| **Replay window (if proof / cert is intercepted)** | Short — proof is single-request with `jti` | Session-lifetime — the cert is reusable within TLS session |
| **Key-management surface** | Per-client JWK in local store | Per-client cert with chain / expiry / revocation lifecycle |

The 80% rule this role carries into reviews:

- **DPoP first** when the agent speaks ordinary HTTPS through gateways, CDNs, service meshes, or browser substrates.
- **mTLS first** when the agent already runs inside a mutual-TLS service mesh (Istio, Linkerd, Consul Connect, SPIRE-attested mesh). The marginal cost of binding the OAuth token to the mesh cert is near zero; the payoff is uniform policy across workloads and tokens.
- **Both are acceptable** for high-blast-radius agents; FAPI 2.0 requires at least one.

**Never ship a bearer-token-only agent above a trivial tier.** Chapter 8's assurance mapping will show that regulated deployments expect AAL2 or AAL3, which bearer tokens cannot reach.

## Mapping to agent topologies

From chapter 2's four topologies:

| Topology | Primary binding | Rationale |
|---|---|---|
| Confidential service agent (service mesh present) | **mTLS** | Mesh already terminates mTLS; one trust-domain certificate authorizes both the service-to-service hop and the token |
| Confidential service agent (no mesh) | **DPoP** | Avoids standing up a client CA for a few workloads; keypair stored in cloud KMS or the agent's own HSM |
| Native desktop agent | **DPoP** | OS keychain holds the keypair; survives install reboot; cert distribution to end-user machines is infeasible |
| Headless CI agent (workload-identity federation) | **DPoP** on the exchanged token; mTLS optional | The workload-identity assertion gets exchanged for a DPoP-bound token; CI runners are ephemeral and client-cert enrollment doesn't match their lifetime |
| In-browser extension agent | **DPoP** | WebCrypto keypair in `chrome.storage.session`; browser cannot present client certs to extension origin without user prompts |
| Agent inside a SPIRE-attested mesh | **mTLS** (via SVID) | The SPIFFE workload cert is already short-lived, rotated, and attested; chapter 7 |

## DPoP nonces and the proof-reuse window

A specific attack DPoP must defend against: the attacker intercepts a legitimate DPoP proof (e.g., by compromising a proxy mid-request) and replays it within the acceptance window to piggyback on an action that has not yet executed.

Two layers of defence:

1. **Server-issued DPoP nonces.** RFC 9449 §8 lets the resource server respond with `WWW-Authenticate: DPoP error="use_dpop_nonce", nonce="..."` and require that subsequent DPoP proofs include the server's `nonce` in the proof's payload. The server rotates nonces and tracks issuance, so replayed proofs with a stale nonce are rejected.
2. **`jti` cache.** The resource server caches every `jti` it accepts within the acceptance window and rejects duplicates. This is cheap: a 60-second LRU per client is a few MB in the worst case.

Both defences should be enabled for mid-to-high-tier agents. For low-tier read-only agents, nonce enforcement adds latency without much marginal benefit; `jti` cache is still mandatory.

## Sample DPoP flow — agent calling MCP server

### Step 1 — client-credentials grant, requesting DPoP binding

```
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6I...

grant_type=client_credentials
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=eyJhbGciOiJSUzI1NiIsImtpZCI6IjIwMjYtMTEta2V5In0...
&scope=mcp:catalog.read
&resource=https://mcp.example.com/catalog
```

The DPoP header on the *token* request binds the token the AS mints to this specific client key. The AS:

- Validates the DPoP proof (`htm=POST`, `htu=https://as.example.com/token`, `iat` fresh, `jti` unique).
- Validates the client assertion.
- Mints an access token with `token_type: "DPoP"` and `cnf.jkt` set to the DPoP proof's JWK thumbprint.

### Step 2 — presenting the token to the MCP server

```
GET /mcp/catalog/items HTTP/1.1
Host: mcp.example.com
Authorization: DPoP eyJhbGciOiJSUzI1NiIsI...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2In0.eyJodG0iOiJHRVQi...
```

The MCP server:

- Parses the access token, extracts `cnf.jkt`.
- Parses the DPoP proof, extracts the JWK, computes the thumbprint, compares to `cnf.jkt`. Match → continue.
- Validates `htm` = `GET`, `htu` = `https://mcp.example.com/mcp/catalog/items`, `iat` within window, `jti` unused (cache for 60 s), `ath` = SHA-256(access token).
- If nonce enforcement is on, validates the nonce.
- Grants access.

### Step 3 — refresh flow

If the access token was a short-lived access token issued alongside a refresh token (authorization code flow), the refresh also binds to DPoP:

```
POST /token HTTP/1.1
Host: as.example.com
DPoP: <fresh proof>

grant_type=refresh_token
&refresh_token=<...>
```

If the refresh token was issued DPoP-bound, this flow is required to produce new tokens — a stolen refresh token without the keypair cannot mint anything.

## Common pitfalls

Patterns to catch in review:

- **The agent's DPoP keypair is persisted unencrypted on disk.** Then stealing the file equals stealing the capability. Store keypairs in OS keychains (macOS Keychain, Linux Secret Service, Windows DPAPI) or cloud KMS; if the host is HSM-capable, use it.
- **The agent reuses one DPoP keypair across all tenants / all operators.** Fleet-wide key = fleet-wide blast radius. Rotate per instance, ideally per short time window (SPIFFE pushes this to 5 minutes).
- **The resource server does not enforce `jti` replay cache.** Then DPoP proofs can be captured and re-used within the 60-second window — one of the two concrete attacks DPoP was designed to stop.
- **The resource server treats DPoP as optional** (accepts both `Bearer` and `DPoP` schemes on the same endpoint). Then an attacker who stole a legacy bearer token bypasses DPoP entirely. Make endpoints DPoP-only for any agent-callable resource above the trivial tier.
- **Terminating mTLS at an L7 load balancer and forwarding the client cert in a header** without forwarding the *actual verified-by-TLS state*. Attackers can inject the header. Use the specific LB conventions that pass cert fingerprints as verified-by-the-LB signals (`X-Amzn-Mtls-Clientcert`, AWS ALB mTLS passthrough, etc.) and reject any request where the header was not set by the LB.
- **Short clock skew window** — RFC 9449 recommends a 60-second window for DPoP `iat`. If your deployment has clock skew above 10–15 seconds, the window gets painful. Fix the clock before you widen the window; widening the window is widening the replay window.

## Where DPoP and mTLS fit on the control plane

DPoP and mTLS answer one specific question: *is this particular principal the same one the AS bound the token to?* They do not answer:

- *Is the principal authorised to do this action?* — authorization (mod-303).
- *Did a human consent?* — oversight / CIBA / step-up (mod-306).
- *Was the tool call vetted?* — tool-use governance (mod-304).
- *Did we audit it?* — audit (mod-308).

The failure mode this chapter closes is *bearer-token theft turning into lateral movement*. With sender-constrained tokens, a stolen token is a dead credential — the attacker now has to steal the private key *and* the token, and the private key does not travel the wire.

## What this chapter does NOT cover

- **The specific JWT claim set — including `cnf`, `act`, scope, agent fingerprint** — chapter 5.
- **How SPIFFE SVIDs feed mTLS binding in a workload-identity substrate** — chapter 7.
- **Policy expression that reads the `cnf` claim to make authorization decisions** — mod-303.

## Summary

- **Sender-constrain every agent token above a trivial blast radius.** Bearer-token-only agents are not a defensible choice at AAL2+.
- **DPoP (RFC 9449)** is application-layer binding via a client-held asymmetric keypair and a short-lived DPoP proof JWT. Works everywhere HTTPS flows, including through L7 proxies and in-browser extensions.
- **mTLS (RFC 8705)** is transport-layer binding via the client's TLS certificate. Right when a service mesh or SPIFFE substrate already provides the certificates; heavy otherwise.
- Both add a `cnf` claim to the access token — `jkt` for DPoP, `x5t#S256` for mTLS — that the resource server validates on every request.
- **Decision rule:** DPoP by default; mTLS when the mesh already does mTLS; both when FAPI 2.0 or an equivalent hardened profile is required.
- Enforce `jti` replay cache on the RS; consider server-issued DPoP nonces for mid-to-high-tier agents.
- Store keypairs and certificates in OS keychains / KMS / HSM — never bare on disk, never shared across the fleet.

Chapter 5 defines the JWT claim profile that carries agent fingerprint, delegation chain, session binding, and the `cnf` claims this chapter produces.
