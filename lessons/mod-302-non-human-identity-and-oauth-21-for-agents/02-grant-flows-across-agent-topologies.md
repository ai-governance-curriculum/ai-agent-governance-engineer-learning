# Grant flows across agent topologies

> **This chapter answers:** given the OAuth 2.1 floor from chapter 1, how do you pick the right grant flow for an agent — and, at fleet scale, how do you provision the per-agent clients those flows require without hand-registering every one?

## Four agent topologies, four decision points

Grant-flow selection is the first design decision in agent identity. It is also the one most teams get wrong, usually by reaching for whatever flow their SaaS integrations used and extending it to agents by inertia. The correct approach is to classify the agent against four **topologies** and then choose the grant that satisfies each topology's security and operational constraints.

The four topologies this role carries into every review:

1. **Confidential service agent** — runs in a server-side environment you control (Kubernetes pod, ECS task, managed cloud function). Can hold a private key. Has no end-user context during its typical work (it acts for itself or for a tenant), though it may initially bootstrap off a human-granted delegation.
2. **Native desktop agent** — runs on an end-user workstation inside a user-installed binary (think a Claude Desktop-style app, an IDE plugin, a MacOS utility). Cannot keep a client secret. Often has a human sitting at the keyboard but acts headlessly between interactions.
3. **Headless CI / infrastructure agent** — runs on a build machine, deploy runner, or orchestrator with no human present at bootstrap. Cannot complete a browser-based authorization step. Must be able to acquire credentials from a process environment (workload identity, CI OIDC token, cloud metadata).
4. **In-browser extension agent** — runs inside a browser extension, a web-app iframe, or a user-script sandbox. Public client. Has an active human session but limited secure storage.

Each topology has a different answer to four questions:

- **Can the agent keep a secret?**
- **Is a human present for the initial authorization?**
- **Can the agent reach a browser redirect endpoint?**
- **What is the credential's expected lifetime?**

Answering those four questions chooses the grant flow. The rest of this chapter walks the grants and anchors each to the topology that owns it.

## The grants that survive OAuth 2.1

After chapter 1's cull, the surviving grants are:

| Grant | RFC | Primary agent topology |
|---|---|---|
| **Authorization Code + PKCE** | [OAuth 2.1 §4.1](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) | Native desktop, in-browser extension — any agent whose human authorises it in a browser |
| **Client Credentials** | [OAuth 2.1 §4.2](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) | Confidential service agent acting for itself |
| **Device Authorization** | [RFC 8628](https://www.rfc-editor.org/rfc/rfc8628) | CLI-embedded agent, IoT-embedded agent, any agent on a device without a local browser |
| **Refresh Token** | [OAuth 2.1 §4.3](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) | Any grant above; refresh to extend lifetime under rotation (chapter 1 §Clause 5) |
| **Token Exchange** | [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) | Any agent in an on-behalf-of chain; covered in chapter 3 |
| **JWT Bearer** | [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523) | Trusted workload with an asserter (CI OIDC → cloud; SPIFFE SVID → gateway); covered in chapter 7 |

Three operational extensions are in the same breath:

- **[Dynamic Client Registration (RFC 7591)](https://www.rfc-editor.org/rfc/rfc7591)** — registers a new OAuth client without an admin UI; essential at fleet scale.
- **[Dynamic Client Registration Management Protocol (RFC 7592)](https://www.rfc-editor.org/rfc/rfc7592)** — rotates, updates, and deletes the DCR-issued clients.
- **[OAuth 2.0 for Native Apps (RFC 8252)](https://www.rfc-editor.org/rfc/rfc8252)** — the normative profile for how native agents receive redirects (loopback / private-use URI).

## Topology 1 — Confidential service agent

**Example:** a scheduling agent that runs as a Kubernetes deployment inside your production cluster and acts for the tenant to call MCP servers and internal APIs.

**Primary grant: Client Credentials** (`grant_type=client_credentials`).

The agent authenticates to the authorization server as *itself* and receives an access token scoped to the tenant / fleet it belongs to. Because it is a confidential client, it can and must use strong client authentication:

- `private_key_jwt` — the agent signs a client assertion JWT with a private key never shared with the AS. The AS verifies with the registered public key. This is the baseline for most production agents.
- `tls_client_auth` / `self_signed_tls_client_auth` ([RFC 8705](https://www.rfc-editor.org/rfc/rfc8705)) — the agent presents a client certificate on the TLS handshake. Required for the mTLS-bound access-token story in chapter 4.
- `client_secret_jwt` — HMAC-signed assertion with a shared secret. Acceptable but weaker; prefer the asymmetric options for anything crossing a trust boundary.

The symmetric `client_secret_post` / `client_secret_basic` methods survive in the OAuth 2.1 draft but are discouraged for high-risk clients; [FAPI 2.0](https://openid.net/specs/fapi-2_0-security-02.html) bans them.

**Token minted:** short-lived access token (≤ 15 min) with a narrow scope and an explicit `aud` claim restricting it to one downstream resource. No refresh token is issued — the agent re-runs the client-credentials flow when the access token expires, because the client's identity *is* its credential.

**Where delegation enters:** the agent above is acting for itself — for example, reading its own queue, calling its own health endpoint. The moment it needs to do something *on behalf of a specific end-user*, Client Credentials is wrong. Switch to Token Exchange (chapter 3) with a subject token that identifies the user.

**Sample flow:**

```
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=eyJhbGciOiJSUzI1NiIsImtpZCI6IjIwMjYtMTEta2V5In0...
&scope=mcp:scheduling.write
&resource=https://mcp.example.com/scheduling
```

## Topology 2 — Native desktop agent

**Example:** a desktop agent app that the user installs on their laptop and that calls their calendar, their email, and an internal MCP tool server on their behalf.

**Primary grant: Authorization Code + PKCE** (RFC 8252 profile).

The agent cannot keep a client secret — anything bundled in the installer is extractable by any user who installs it. So it is a *public client*: no symmetric secret, PKCE mandatory. The browser-redirect ceremony is the strong point in the design, because the human is actively present at bootstrap and can make a meaningful authorization decision.

The native-app profile (RFC 8252) is strict about *how* the redirect happens:

- The browser must be the **system browser** (not an embedded `WebView`). Embedded browsers both leak credentials to the hosting app and defeat the user's trust signals (lock icon, URL bar).
- The redirect URI must be either a **loopback IP** (`http://127.0.0.1:<random-port>/callback`) or a **private-use URI scheme** registered to the app (`com.example.agent:/callback`). No `https` URIs — the agent cannot host an HTTPS endpoint — and the redirect URI must still be registered exactly with the AS.
- **PKCE is mandatory**; the native app generates the code verifier in-process and never persists it.

**Refresh story:** the agent receives an access token and a refresh token. The refresh token must be rotated on use (the AS returns a new refresh token with each refresh and invalidates the previous one). Where the platform supports it, the refresh token should be DPoP-bound (chapter 4) so stealing it from the local store does not yield usable tokens without the private key held by the agent.

**Where DCR enters:** at install time, the agent registers itself as a distinct OAuth client via DCR so that it gets an individual exact-match redirect URI (`http://127.0.0.1:<port>/callback/<install-id>` or `com.example.agent:/callback/<install-id>`). A shared OAuth client across every install of the app is a step backwards from the OAuth 2.1 floor.

## Topology 3 — Headless CI or infrastructure agent

**Example:** a release-automation agent that runs inside a GitHub Actions workflow or a Kubernetes Job and calls a release-manager MCP server. No human is present. No browser is reachable.

**Primary grant: JWT Bearer with federated identity — or Client Credentials with a workload-identity assertion.**

A headless agent cannot complete Authorization Code (no browser) and should not use Client Credentials with a static private key bundled in a CI secret (the static key is a long-lived centralised credential — the thing OWASP NHI Top 10 §1 and §4 both treat as the dominant failure mode).

The correct pattern is **workload identity federation**:

1. The CI runner or orchestrator mints a short-lived OIDC token asserting the workload's identity. Examples: [GitHub Actions OIDC tokens](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect), [Google Cloud workload identity federation](https://cloud.google.com/iam/docs/workload-identity-federation), [AWS IAM Roles Anywhere / IAM OIDC provider for GitHub](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html), a [SPIFFE JWT-SVID](https://github.com/spiffe/spiffe/blob/main/standards/JWT-SVID.md) (chapter 7).
2. The agent presents that token to the OAuth 2.1 authorization server using either:
   - [RFC 7523 JWT Bearer grant](https://www.rfc-editor.org/rfc/rfc7523) — `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer` with the OIDC token as `assertion`, or
   - [RFC 8693 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — with the OIDC token as `subject_token` and `subject_token_type` = `urn:ietf:params:oauth:token-type:id_token`.

Either way, the authorization server validates the asserter's signature against the federation's JWKS, confirms the claims (repo, workflow, branch, environment), and mints a short-lived access token bound to the agent's intended audience. The agent never holds a long-lived credential — the credential is minted per run from a verifiable workload assertion.

**Fallback — Device Authorization**:

If the headless agent is truly on a machine without workload identity (an old on-prem CI runner, an edge device), the Device Authorization Grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)) handles the bootstrap:

```
# Step 1 — device requests
POST /device_authorization HTTP/1.1
Host: as.example.com
client_id=<dcr-issued>
&scope=mcp:catalog.read

# Response
{
  "device_code": "GmRhmhcxhwAzkoEqiMEg_DnyEysNkuNhszIySk9eS",
  "user_code": "WDJB-MJHT",
  "verification_uri_complete": "https://example.com/device?user_code=WDJB-MJHT",
  "expires_in": 600,
  "interval": 5
}

# Step 2 — human operator takes the user_code to a browser on another device,
# signs in, and approves the device. Device polls:
POST /token
grant_type=urn:ietf:params:oauth:grant-type:device_code
&device_code=GmRhmhcxhwAzkoEqiMEg_DnyEysNkuNhszIySk9eS
&client_id=<dcr-issued>

# Response once the human approves:
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6...",
  "token_type": "Bearer",   # DPoP or mTLS is better — chapter 4
  "expires_in": 600,
  "refresh_token": "...",
  "scope": "mcp:catalog.read"
}
```

Device Grant is a **bootstrap mechanism**, not a steady-state grant. The agent should use the received refresh token (rotated) or a workload-identity assertion for subsequent lifetime management. Also: Device Grant has specific phishing failure modes — see [RFC 9700 §4.5](https://www.rfc-editor.org/rfc/rfc9700#section-4.5) — rate-limit the `user_code` space, bind the `verification_uri` to the display, and show the user the requesting client's human-readable `client_name` on the approval page.

## Topology 4 — In-browser extension agent

**Example:** a browser-extension agent that watches the current tab, synthesises actions, and calls a backend MCP server.

**Primary grant: Authorization Code + PKCE** (public client).

The in-browser agent is a public client (no secret), just like the native desktop agent. The difference is the redirect substrate — the agent *is* already in a browser, so the authorization code lands in a tab the agent controls, and the extension can use its background-service worker to redeem the code.

Specific constraints:

- **Storage story is weak.** Extensions can store secrets in `chrome.storage.session` (cleared on browser restart) or `chrome.storage.local` (persisted but extractable by anyone with filesystem access). Refresh tokens held in extensions should be DPoP-bound (chapter 4) and rotated on use so that stealing the stored token without the DPoP key is non-productive.
- **Scope should be per-tab or per-task**, not per-install. RAR (RFC 9396, mod-303) narrows the authorization at request time, so the extension does not accumulate a fat long-lived scope set.
- **The extension's OAuth client identifier should be DCR-issued per install**, not shared across every installation. A shared client ID across every user of an extension loses accountability in the audit trail and makes revocation blast-radius-wide.

## Dynamic Client Registration — the fleet-scale enabler

Every topology above arrives at the same operational problem: **you need a distinct OAuth client per agent instance, and you cannot afford to pre-register every one by hand.** [Dynamic Client Registration (RFC 7591)](https://www.rfc-editor.org/rfc/rfc7591) is the IETF-standard answer. It lets an agent (or the provisioning system that stands it up) register itself as an OAuth client programmatically at bootstrap.

A minimal DCR request:

```
POST /register HTTP/1.1
Host: as.example.com
Content-Type: application/json
Authorization: Bearer <initial-access-token>

{
  "client_name": "sales-agent-prod-us-east-2-i-04d",
  "redirect_uris": ["https://agents.example.com/callback/i-04d"],
  "grant_types": ["authorization_code", "refresh_token"],
  "token_endpoint_auth_method": "private_key_jwt",
  "jwks_uri": "https://agents.example.com/agents/i-04d/jwks.json",
  "scope": "mcp:catalog.read mcp:scheduling.write",
  "software_id": "sales-agent",
  "software_version": "2026.12.1",
  "software_statement": "<signed-JWT-from-governance-authority>"
}
```

Response:

```json
{
  "client_id": "agent-fleet.i-04d.9f3c2a",
  "client_id_issued_at": 1764633600,
  "registration_access_token": "...",
  "registration_client_uri": "https://as.example.com/register/agent-fleet.i-04d.9f3c2a",
  "redirect_uris": ["https://agents.example.com/callback/i-04d"],
  "grant_types": ["authorization_code", "refresh_token"],
  "token_endpoint_auth_method": "private_key_jwt",
  "scope": "mcp:catalog.read mcp:scheduling.write"
}
```

The pieces that matter for agent fleets:

- **`software_statement`** ([RFC 7591 §2.3](https://www.rfc-editor.org/rfc/rfc7591#section-2.3)) — a signed JWT issued by a governance authority (your own) that encodes the fleet an agent instance belongs to, the approved software identity, the maximum allowed scopes, and any policy constraints. The AS verifies the statement, extracts the constraints, and *limits the DCR* to what the statement asserts. This is the chokepoint that stops a self-registering agent from requesting scopes outside its fleet's envelope.
- **`software_id` / `software_version`** — identify the agent build. These flow into the JWT claim profile in chapter 5 and into the audit record in mod-308.
- **`redirect_uris`** — exact-match URIs that are *unique per instance* (note the `/i-04d` suffix). This keeps chapter 1's exact-match rule compatible with fleet scale.
- **`registration_access_token`** — returned to the agent so it can later update or delete its own registration via the [DCR Management Protocol (RFC 7592)](https://www.rfc-editor.org/rfc/rfc7592).
- **`jwks_uri`** — the URL where the AS can fetch the agent's public key. Short-lived SPIFFE-style rotation can be modelled as JWKS rollover; chapter 7.

Three operational anti-patterns to flag in reviews:

1. **"We give all agents one OAuth client."** This defeats accountability, blows up audit attribution, and makes revocation fleet-wide.
2. **"We let agents register with arbitrary scopes."** No — the `software_statement` is the fence that keeps the DCR-issued client inside a pre-approved envelope.
3. **"We never delete DCR-registered clients."** Without the RFC 7592 delete path wired into lifecycle (mod-305), the AS accumulates ghost clients — exactly the OWASP NHI Top 10 §1 (improper offboarding) failure.

## Device Authorization Grant — the CLI and IoT bootstrap

The Device Grant deserves its own section because it is the correct answer for *CLI-embedded agents* and because the industry has systematically misused it. The canonical reading: [RFC 8628](https://www.rfc-editor.org/rfc/rfc8628) and [RFC 9700 §4.5](https://www.rfc-editor.org/rfc/rfc9700#section-4.5).

Appropriate uses:

- A CLI-embedded agent (think `gh auth login`-style flow adapted for an agent) that needs to bootstrap credentials on a machine with no local browser. The CLI prints the `user_code` and `verification_uri`; the operator visits the URL on their laptop / phone, signs in, approves.
- An IoT or edge agent that runs on a device with no keyboard.

Inappropriate uses:

- *Any case where Authorization Code + PKCE would work*. Device Grant has weaker phishing resistance — a social-engineered user who is told to "visit this URL and type this code" can approve an attacker's device as easily as their own. Use Device Grant only when Authorization Code is *structurally* impossible.
- *Steady-state credential refresh*. Once bootstrapped, the agent uses refresh tokens or workload identity federation, not re-runs of the Device Grant.

Hardening the Device Grant per RFC 9700 §4.5:

- Rate-limit the `user_code` endpoint aggressively; `user_code` should be from a high-entropy, human-readable alphabet (`WDJB-MJHT` not `0000`).
- The approval page must display the human-readable `client_name` (the DCR-registered friendly name) and the requesting agent's `software_id`, so a user who is being phished can notice "this does not look like my CI agent."
- Bind the `verification_uri_complete` to the specific `user_code` and require a user confirmation step (not auto-approve).
- Audit every device-grant approval in the OpenTelemetry-GenAI pipeline (mod-308).

## Grant / topology mapping — the one-table summary

| Topology | Primary grant | Secondary | Client auth | Fleet-scale provisioning | Refresh story |
|---|---|---|---|---|---|
| Confidential service agent | Client Credentials | JWT Bearer (workload federation), Token Exchange (on-behalf-of) | `private_key_jwt` / mTLS | DCR with `software_statement` | None — re-run grant on expiry |
| Native desktop agent | Authorization Code + PKCE (RFC 8252 profile) | Device Grant only if no local browser | None (public client) | DCR per install, loopback or `private-use` redirect | Rotated refresh token, DPoP-bound |
| Headless CI / infra agent | JWT Bearer / Token Exchange on workload-federation OIDC token | Device Grant (bootstrap only) | Workload identity assertion | DCR scoped to the workload-identity envelope | Mint fresh from assertion per run |
| In-browser extension agent | Authorization Code + PKCE | — | None (public client) | DCR per install; narrow per-task RAR | Rotated refresh token, DPoP-bound |

Keep this table on a wiki page for your team. It is the single artifact that answers "which flow does this agent use" in under 30 seconds.

## What this chapter does NOT cover

- **On-behalf-of chains** (one agent delegating to another, or an agent acting for a specific user whose authorization did not pass through its own Authorization Code flow): chapter 3.
- **Sender-constrained access and refresh tokens** (DPoP, mTLS): chapter 4.
- **JWT claims that identify which agent, which version, which deployment**: chapter 5.
- **OIDC / CIBA for user-consent surfaces**: chapter 6.
- **SPIFFE SVIDs as the workload-identity substrate** that feeds the JWT Bearer / Token Exchange pattern in topology 3: chapter 7.

## Summary

- Classify every agent against four topologies: **confidential service**, **native desktop**, **headless CI / infra**, **in-browser extension**.
- Pick the grant from the topology: **Client Credentials** for confidential service agents; **Authorization Code + PKCE** (RFC 8252 for native) for desktop / extension agents; **JWT Bearer / Token Exchange on workload-federation OIDC** for headless agents; **Device Grant** as a bootstrap-only fallback where no local browser exists.
- Use **Dynamic Client Registration (RFC 7591)** with a signed `software_statement` to keep per-instance clients cheap and inside a governance envelope.
- Use the **DCR Management Protocol (RFC 7592)** to wire client deletion into lifecycle (mod-305), or you grow a ghost-client population that violates OWASP NHI Top 10 §1 (improper offboarding).
- **Device Grant is a bootstrap primitive, not a steady-state flow.** Harden it per RFC 9700 §4.5 and route to workload identity for ongoing lifetime management.

Chapter 3 moves to the on-behalf-of substrate — Token Exchange (RFC 8693) — which is how an agent acts for a user or for another agent without broadening privileges along the chain.
