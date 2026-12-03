# Quiz 01 — Non-human identity and OAuth 2.1 for agents

**Format:** 12 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all nine chapters of mod-302.

---

## Question 1 — The OAuth 2.1 floor's five clauses

An AI team proposes an integration where "the backend service agent uses OAuth 2.0 Authorization Code (no PKCE because it's a confidential client), supports `grant_type=password` as a fallback for legacy headless CI, matches redirect URIs by prefix, and keeps a long-lived bearer refresh token for the native desktop client." Which **single** OAuth 2.1 non-negotiable clause does this proposal NOT violate?

- A. Clause 1 — PKCE mandatory for every authorization code flow, including confidential clients.
- B. Clause 2 — The Implicit grant is removed.
- C. Clause 3 — The Resource Owner Password Credentials (ROPC) grant is removed.
- D. Clause 4 — Redirect URIs must match exactly.

## Question 2 — Grant selection for a headless CI agent

A release-automation agent runs inside a GitHub Actions workflow with no human present and no browser reachable. Chapter 2 names a specific gold-path pattern as the correct answer and rules out two alternatives. Which best matches?

- A. Client Credentials with a long-lived private key baked into the CI secret store.
- B. Device Authorization Grant as the steady-state flow, re-run on each workflow invocation.
- C. JWT Bearer (RFC 7523) or Token Exchange (RFC 8693) using the workflow's short-lived GitHub OIDC token as the subject assertion.
- D. Authorization Code + PKCE with a loopback redirect to `http://127.0.0.1` on the runner.

## Question 3 — What `software_statement` buys in DCR

A platform engineer asks why the Dynamic Client Registration flow needs a signed `software_statement` JWT in addition to the normal DCR body. The best agent-governance answer is:

- A. It is a convenience field that lets the authorization server render a nicer admin UI; semantically it adds nothing.
- B. It is a signed statement from a governance authority that fences the registration — the AS extracts the fleet, approved scopes envelope, and build identity and refuses to register a client outside those constraints.
- C. It is the equivalent of a client secret for public clients, used to authenticate the DCR request itself.
- D. It is the client's own self-asserted description of what it intends to do; the AS trusts it on faith.

## Question 4 — The scope-narrowing invariant at token exchange

A specialist agent's subject token carries `scope = "mcp:catalog.read mcp:scheduling.read"`. The agent calls the token-exchange endpoint and requests `scope = "mcp:catalog.read mcp:scheduling.write"` for a downstream hop. What should the authorization server do, and why?

- A. Issue the requested token — the agent is the acting party and may upgrade its own scope.
- B. Issue the token but log a warning so an auditor can review later.
- C. Reject the exchange — `mcp:scheduling.write` is not a subset of the subject's granted scope, so the request violates the strict scope-narrowing invariant.
- D. Rewrite the scope to `"mcp:catalog.read mcp:scheduling.read"` silently and issue the resulting token without informing the agent.

## Question 5 — Delegation vs. impersonation — the tell in the claim set

Two access tokens are issued downstream from a token-exchange call where a user Alice delegated to a sales agent. Token X has `sub = "alice@example.com"` and no `act` claim. Token Y has `sub = "alice@example.com"` and `act = { "sub": "agent-fleet.sales.i-04d" }`. Which statement best matches chapters 3 and 5?

- A. Both tokens are delegation tokens; the `act` claim is cosmetic and either form is acceptable for agent flows.
- B. Token X is a delegation token and Token Y is an impersonation token.
- C. Token X is an impersonation token (the agent is invisible in the token; downstream services cannot see the agent in audit via the token); Token Y is a delegation token (the agent is explicit in `act`). Delegation is the default for agents; impersonation is an escalation of what the user granted.
- D. Token Y is malformed because an access token should never carry a nested principal identifier.

## Question 6 — DPoP vs. mTLS — the decision rule

An agent fleet runs in a browser extension that talks to a backend MCP server through a CDN and a service-mesh ingress that terminates TLS at the edge. The agent-governance engineer must pick a sender-constraint primitive. Which choice best matches the chapter 4 decision matrix?

- A. mTLS-bound tokens (RFC 8705), because transport-layer binding is strictly stronger than application-layer binding in all deployments.
- B. DPoP (RFC 9449), because the application-layer proof survives L7 TLS termination and the browser extension can hold a WebCrypto keypair that the browser cannot practically expose as a TLS client certificate.
- C. Neither — browser extensions are low enough risk that plain bearer tokens are the right default.
- D. Both DPoP and mTLS at once as a belt-and-braces measure, even though the browser cannot present a client certificate.

## Question 7 — `cnf` values distinguish the binding method

Chapter 4 specifies the confirmation claim shape for sender-constrained tokens. Which pairing is correct?

- A. `cnf.jkt` for DPoP (SHA-256 thumbprint of the JWK); `cnf.x5t#S256` for mTLS (SHA-256 thumbprint of the DER-encoded certificate).
- B. `cnf.jkt` for mTLS; `cnf.x5t#S256` for DPoP.
- C. Both DPoP and mTLS use `cnf.jkt`; the difference is in the signing algorithm.
- D. Both DPoP and mTLS use `cnf.x5t#S256`; the difference is which endpoint it is presented on.

## Question 8 — RFC 9068 `typ` header on access tokens

A resource server receives a signed JWT. The header says `{"alg": "RS256", "typ": "JWT"}`. Per chapter 5 and RFC 9068, what should the resource server do?

- A. Accept it — `typ: JWT` is a valid JWT type declaration.
- B. Reject it — the RFC 9068 access-token profile requires `typ: at+jwt`; a bare `typ: JWT` fails the first check in the 12-step validation checklist and is the backstop against an ID token being passed off as an access token.
- C. Treat `typ: JWT` as equivalent to `typ: at+jwt` because they both end in "jwt".
- D. Ignore the `typ` header entirely; only the payload claims matter for access control.

## Question 9 — CIBA `binding_message`

The agent team wants to show the user a dynamic CIBA `binding_message` for mutating actions — e.g., "Authorise $4,300 transfer to Acme LLC." Chapter 6 gives one strict rule about how that message must be constructed for anything mutating. Which is it?

- A. The message may be generated by the LLM at inference time because the LLM has the full action context.
- B. The message must be constructed from code — never from an LLM output — because an LLM-authored message is subject to prompt injection and the user's visible consent must be a truthful contract.
- C. The message may be empty; the authenticator decides what to display.
- D. The message must be signed by the user's device before the authorization server accepts the CIBA request.

## Question 10 — RFC 8252 — native desktop agents and the system browser

A desktop agent application opens its authorization request in an embedded Chromium WebView bundled inside the installer, with an `https://` redirect URI pointing at an endpoint the agent itself hosts on localhost over HTTP. Chapter 6 flags this as violating RFC 8252 in two ways. Which pair of violations best matches the chapter?

- A. Embedded WebView instead of the system browser; `https://` redirect hosted by the agent itself instead of a loopback-IP redirect (`http://127.0.0.1:<port>/callback`) or a private-use URI scheme (`com.example.agent:/callback`).
- B. Use of PKCE on a public client; use of a redirect URI longer than 128 characters.
- C. The authorization request being over HTTPS instead of HTTP; the use of an `iss` parameter in the response.
- D. The lack of a client secret; the use of asymmetric signing for client authentication.

## Question 11 — SPIFFE SVID shapes and their OAuth integration

Chapter 7 defines two concrete SVID forms and names where each one plugs into the OAuth story from earlier chapters. Which mapping is correct?

- A. X.509-SVID is used only as the OAuth `subject_token` in Token Exchange; JWT-SVID is used only for TLS client authentication.
- B. X.509-SVID carries the SPIFFE ID in a SAN URI and is used for mTLS (chapter 4) — including as the `tls_client_auth` credential and the RFC 8705 token-binding certificate. JWT-SVID carries the SPIFFE ID as `sub` and is used as the subject token in RFC 7523 JWT Bearer or RFC 8693 Token Exchange flows (chapter 3).
- C. X.509-SVID and JWT-SVID are two names for the same credential encoded differently; they are interchangeable in every flow.
- D. Both SVID types are only usable inside the SPIFFE Workload API and cannot be presented to an authorization server or resource server outside the mesh.

## Question 12 — Common assurance-ladder mistakes

A team claims their agent is "AAL3 because we use OAuth 2.1 and rotate secrets every 90 days." Chapter 8 lists two specific confusions in this claim. Which is the best characterisation?

- A. The claim is correct — OAuth 2.1 compliance plus quarterly secret rotation is the industry definition of AAL3.
- B. OAuth 2.1 is the authorization substrate (floor) and says nothing about credential strength; a bearer token issued by a fully compliant OAuth 2.1 AS is still AAL1. Rotation is a lifetime control, orthogonal to AAL; AAL3 requires hardware-backed key protection and phishing-resistance regardless of rotation cadence.
- C. The claim is wrong only about OAuth 2.1 — quarterly rotation is enough to reach AAL3 on its own.
- D. The claim is wrong only about rotation — OAuth 2.1 compliance alone is sufficient for AAL3.

---

## Answer key

1. **B.** The proposal's no-PKCE Authorization Code violates Clause 1, its ROPC fallback violates Clause 3, its prefix-match redirect URIs violate Clause 4 (exact match required), and its long-lived bearer refresh token for a native desktop (public) client violates Clause 5. Clause 2 (Implicit removed) is the only one the proposal does not touch — it never uses `response_type=token`. Chapter 01 "The OAuth 2.1 floor, in five clauses."

2. **C.** Chapter 02 "Topology 3 — Headless CI or infrastructure agent" names JWT Bearer (RFC 7523) or Token Exchange (RFC 8693) with the workload's short-lived OIDC token (GitHub Actions / GCP WIF / SPIFFE JWT-SVID) as the correct substrate. Static private keys in CI secrets reproduce the OWASP NHI Top 10 §1/§4 failures; Device Grant is a bootstrap-only fallback; Authorization Code is structurally impossible without a browser.

3. **B.** Chapter 02 "Dynamic Client Registration — the fleet-scale enabler" is explicit: the `software_statement` is a signed JWT issued by a governance authority that encodes the fleet, approved software identity, maximum allowed scopes, and policy constraints. The AS verifies the statement and limits the DCR to what the statement asserts — the chokepoint that stops a self-registering agent from requesting scopes outside its fleet's envelope.

4. **C.** Chapter 03 "Scope narrowing — the invariant" states the rule: "At every token-exchange hop, the requested scope must be a non-strict subset of the subject token's scope." `mcp:scheduling.write` is not a subset of `mcp:scheduling.read`, so the exchange must be rejected — `invalid_scope` under RFC 8693 semantics. Silent rewrites hide the attempted broadening from audit.

5. **C.** Chapter 03 "Subject token vs. actor token" and chapter 05 "Impersonation vs. delegation — the tell in the claim set" both state the rule: impersonation = `sub = user`, no `act`; delegation = `sub = user`, `act = { sub: agent }`. The chapters recommend delegation as the default because impersonation erases the agent from token-visible audit and escalates what the user granted.

6. **B.** Chapter 04's decision matrix lists DPoP's advantage as "works through L7 proxies that terminate TLS" and "works in a browser extension / in-browser agent (WebCrypto keypair in extension)," while mTLS has a strict ❌ in both rows. Browsers do not expose client certs to extension content securely, so DPoP is the correct primary binding here. Bearer-only is not acceptable above the trivial tier per chapter 04.

7. **A.** Chapter 04 specifies that DPoP produces `cnf.jkt` (SHA-256 thumbprint of the JWK, per RFC 7638) and mTLS produces `cnf.x5t#S256` (SHA-256 thumbprint of the DER-encoded client certificate). Both are confirmation claims per RFC 7800 but the binding method is encoded in the key name.

8. **B.** Chapter 05 makes the rule normative: "A JWT without `typ=at+jwt` is not an RFC 9068 access token and must be rejected if your resource server expects the profile." It is the first step of the 12-step validation checklist and is the backstop against an ID token being presented as an access token — ID tokens' `aud` is the client, access tokens' `aud` is the resource, and conflating them bypasses audience checks.

9. **B.** Chapter 06 "CIBA caveats" states it directly: "The binding_message must be truthful. If the agent generates it from an LLM output, prompt injection can manipulate it. Treat the binding_message as a user-visible contract — construct it from code, not from a model, for anything mutating."

10. **A.** Chapter 06 "RFC 8252" lists both constraints normatively: "the authorization request must open in the device's default browser … not an embedded WebView" (embedded WebViews defeat the lock icon, URL bar, and can be instrumented by the hosting app) and "the redirect URI must be either a loopback IP (`http://127.0.0.1:<random-port>/callback`) or a private-use URI scheme (`com.example.agent:/callback`). No `https` URIs — the agent cannot host an HTTPS endpoint."

11. **B.** Chapter 07 "The SPIFFE primitives" defines X.509-SVID as "an X.509 certificate whose SAN URI is the SPIFFE ID. Used for mTLS (chapter 4)" and JWT-SVID as "a JWT whose `sub` is the SPIFFE ID. Used for OAuth/OIDC flows (RFC 7523 JWT Bearer, RFC 8693 Token Exchange — chapters 2 and 3)." The "Integration patterns" section names X.509-SVID → `tls_client_auth` + RFC 8705 token binding, and JWT-SVID → subject assertion in Token Exchange.

12. **B.** Chapter 08 "Common mistakes" lists both confusions back-to-back: "Our OAuth is 2.1 so we're AAL2 — No; OAuth 2.1 is the authorization substrate; AAL is about the strength of the credential. A bearer access token issued by an OAuth 2.1-compliant AS is still AAL1," and "We rotate secrets every 90 days so we're AAL3 — Rotation does not change assurance level. AAL3 requires hardware key protection or equivalent." Both confusions appear in the same claim.
