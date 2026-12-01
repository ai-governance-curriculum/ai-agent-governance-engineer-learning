# exercise-01: OAuth 2.1 flow selection for agent topologies

**Estimated effort:** 2 hours

## Objective

Given a realistic agent fleet with four heterogenous agent topologies, select the correct OAuth 2.1 grant flow for each, justify the choice against the OAuth 2.1 floor from chapter 1, and produce a one-page **flow-selection design memo** that a platform engineer could use to configure the authorization server.

## Prerequisites

- Chapter 01 — *OAuth 2.1 as the agent identity baseline*.
- Chapter 02 — *Grant flows across agent topologies*.
- Skim [OAuth 2.1 draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) and [RFC 9700 (OAuth 2.0 Security BCP)](https://www.rfc-editor.org/rfc/rfc9700).

## Problem statement

You are the AI Agent Governance Engineer at *NimbusFinance* (a mid-size financial services firm). The AI engineering team has shipped four agents into limited pilot and is asking your team to approve each for production. The authorization server is a managed identity provider that supports the OAuth 2.1-aligned grants (Authorization Code + PKCE, Client Credentials, Device Authorization, Refresh, JWT Bearer, Token Exchange) and the Dynamic Client Registration / Management protocols. Your production baseline requires OAuth 2.1 compliance for every agent.

The four agents:

1. **TreasuryOpsAgent** — runs as a Kubernetes Deployment in prod-us-east-1. Acts on behalf of the treasury automation service account to call a cash-sweep MCP server. No end-user context; a daily batch orchestrator triggers it; it moves money between internal accounts. Classified T3 (high blast radius).
2. **ClaimsCopilot** — a native desktop app installed on claims agents' Windows laptops. Lets an individual claims agent (human) delegate claim-triage sub-tasks to the AI. The agent calls the claims-backend API on the human's behalf. T2.
3. **InsightsExtension** — a browser extension installed by NimbusFinance employees that reads the current tab (CRM screen), summarises for the user, and calls the sales-notes MCP server. Public client. T1.
4. **ReleaseBot** — a CI job running in the enterprise GitHub Actions deployment. Mints a GitHub OIDC token per workflow run. Must be able to call the release-manager MCP server to push approved release notes. T2.

The AI team has proposed:

- TreasuryOpsAgent: **ROPC** with a dedicated service-account password rotated quarterly.
- ClaimsCopilot: **Implicit grant** opening the authorization in a Chromium WebView embedded in the desktop app.
- InsightsExtension: **Authorization Code without PKCE** (public client) using `chrome.identity.launchWebAuthFlow`.
- ReleaseBot: **Client Credentials** with a GitHub-Actions-secret-stored client secret.

## Requirements

Produce `oauth-flow-selection-nimbusfinance-v1.md` with these sections:

### Part A — Findings on the AI team's proposal

For each of the four proposals, state: (a) which OAuth 2.1 clause / RFC 9700 clause it violates (specific section number), (b) what the agent-amplified consequence is, (c) the finding severity (blocking / high / medium).

### Part B — Corrected design

For each agent, specify:

1. **Topology classification** — which of the four topologies from chapter 2.
2. **Grant flow** — the specific OAuth 2.1 grant to use.
3. **Client authentication method** — `private_key_jwt`, `tls_client_auth`, `self_signed_tls_client_auth`, or "public client (no secret)."
4. **Token lifetime** — explicit access-token and refresh-token lifetimes.
5. **Refresh story** — rotation-on-use, DPoP-bound, mTLS-bound, or "no refresh token issued."
6. **Fleet provisioning** — if DCR is used, describe the `software_statement` contents (fleet, scopes envelope, software_id, software_version).
7. **Explicit mapping to OAuth 2.1 Clause 1–5** — tick each one and state how your design satisfies it.

### Part C — The authorization-server configuration delta

For each agent, list the specific AS configuration changes the platform engineer needs to make. Shape:

```
TreasuryOpsAgent
  - Register client_id ...
  - token_endpoint_auth_method: ...
  - grant_types: [...]
  - allowed scopes: [...]
  - access_token_lifetime_seconds: ...
  - refresh_token_rotation: on-use
  - DPoP required: yes / no (with reason)
  - ...
```

### Part D — Rejected alternatives

For each of the four AI-team-proposed flows, write one paragraph explaining why your corrected design is strictly better. This goes into the AI team's design-review response and into the governance program's teaching-moment archive.

## Acceptance criteria

- Part A cites the specific OAuth 2.1 clauses (e.g., "OAuth 2.1 §9.2.1 (Implicit grant removed)") and RFC 9700 sections (e.g., "RFC 9700 §4.1.1") for each finding.
- Part B has all seven sub-items filled in for each of the four agents.
- Part C configuration deltas are concrete enough that a platform engineer could execute them without additional clarification.
- Part D paragraphs name the specific attack class the AI team's proposal was vulnerable to and the primitive from the corrected design that defeats it.
- No agent in Part B uses a flow banned under OAuth 2.1 (Implicit, ROPC, PKCE-less code flow, unrotated public-client bearer refresh tokens).
- Total length fits in a one-page design memo when rendered (≈ 900–1200 words plus tables).

## Stretch goals

- Add **Part E — Edge cases** covering: what happens when ClaimsCopilot runs in a Citrix session (no ability to spawn a system browser)? What happens when InsightsExtension is used by a contractor whose IdP is federated via SPIFFE Federation? Pick the right grant and justify.
- Attach a **sequence diagram** for the TreasuryOpsAgent flow from bootstrap to first token-exchange call. Include the DPoP proof step from chapter 4.
- Produce a **"deprecated-flow catcher" checklist**: a short page an AI engineer can run their new agent against *before* review to self-detect banned flows.
