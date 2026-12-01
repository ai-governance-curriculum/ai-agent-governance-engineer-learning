# OWASP Non-Human Identities Top 10 as the test oracle

> **This chapter answers:** given the primitives from chapters 1–8, how do you *prove* your agent-identity design actually defeats the dominant failure modes? The OWASP Non-Human Identities Top 10 is the per-failure-mode checklist that makes "we implemented OAuth 2.1" into "we tested that these ten attacks cannot land."

## Why NHI Top 10 is the test oracle

Specifications tell you what to build. Threat taxonomies tell you what to defend against. The [OWASP Non-Human Identities (NHI) Top 10](https://owasp.org/www-project-non-human-identities-top-10/) is the current industry consensus on the ten most consequential failure modes for machine identities — service accounts, API keys, OAuth clients, SPIFFE SVIDs, and the long tail of credentials that hold organisational trust without a human attached.

Unlike OWASP's Top 10 for web applications (which is already saturated with agent-specific extensions in OWASP's LLM and Agentic AI projects), the NHI Top 10 targets *exactly the surface this module covers*. Every chapter 1–8 primitive is a defence for one or more NHI Top 10 items; using them as a test oracle is the way to turn the primitives into evidence.

This chapter does three things:

1. Walks the ten items with agent-specific framing.
2. Maps each item to the module primitives that defeat it.
3. Writes the acceptance-test pattern — what you would actually do to verify the defence works.

Keep the NHI Top 10 in the same drawer you keep the control-library crosswalk. When a control reviewer asks "how do I know?" the answer is the NHI test cell.

## NHI1 — Improper offboarding

**The failure.** An agent, its OAuth client, its SPIFFE registration, or its API key continues to exist and have access long after the context that justified it has ended — the operator left, the fleet decommissioned, the pilot wrapped up, the vendor contract ended.

**Why agents amplify.** Agents are provisioned programmatically (DCR, SPIFFE registration) and rarely cleaned up programmatically. Ghost agents accumulate; every one is a long-lived credential with no owner to rotate it.

**Primitives that defeat it:**

- Chapter 2 — DCR Management Protocol (RFC 7592) `DELETE` endpoint wired into lifecycle.
- Chapter 7 — SPIFFE registration entries managed in sync with workload lifetime; short-lived SVIDs expire quickly in absence of rotation.
- Chapter 5 — Session binding and short token lifetimes so stale credentials die on their own.
- [SCIM 2.0](https://datatracker.ietf.org/doc/rfc7644/) for operator-identity offboarding cascading into agent revocation (mod-305).

**Acceptance test.**

```
Given: an agent with a DCR client, a SPIFFE registration, and an active refresh token.
When:  the operator team is decommissioned / the agent is marked end-of-life.
Then:  within N minutes (define N by tier — 15 for T2, 5 for T3):
       (a) the DCR client is deleted via RFC 7592.
       (b) the SPIFFE registration is removed.
       (c) outstanding tokens are added to the revocation list.
       (d) new token requests for the agent fail with 401.
And:   the deprovisioning events appear in the audit stream with correct
       `agent.id`, `agent.deployment`, `agent.instance` from the JWT profile.
```

## NHI2 — Secret leakage

**The failure.** A long-lived credential (API key, client secret, private key, refresh token) is committed to a source repository, written to a log aggregator, sent to a tracing system, embedded in a tool response, or screenshotted into a shared document.

**Why agents amplify.** Agent prompts, tool responses, and trace spans are all plausible paths for a token to appear in text form. [OWASP LLM01 (Prompt Injection)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) and [LLM02 (Sensitive Information Disclosure)](https://genai.owasp.org/llmrisk/llm02-sensitive-information-disclosure/) are both token-leak vectors.

**Primitives that defeat it:**

- Chapter 4 — DPoP / mTLS sender-constraint. Even if the token leaks, replay without the key is non-productive.
- Chapter 7 — SPIFFE workload API; no credentials on disk; no secrets in env vars.
- Chapter 1 — Short-lived tokens narrow the exposure window.
- Chapter 5 — `cnf` claim-binding in the JWT so a leaked token references a key only the agent holds.
- Independent: secret-scanning (git-leaks, Trufflehog) and content inspection in logging / tracing pipelines to catch leaked tokens at ingress.

**Acceptance test.**

```
Given: an agent with DPoP-bound access tokens.
When:  an access token is extracted (simulate leak — for example, dump the
       agent's process memory or pull it from a trace sample) and
       presented from an attacker-controlled host.
Then:  the resource server rejects the request at the DPoP verification
       step because the attacker cannot produce a valid DPoP proof.
```

## NHI3 — Overprivileged NHIs

**The failure.** The agent has more scope / role / permission than the current task requires. A read agent has write scope. A single-tenant agent has fleet-wide scope. A per-user agent has admin scope.

**Why agents amplify.** Easy to add scope at design time; impossible to tell which scope is actually used at runtime without instrumentation. Scopes bloat naturally over an agent's lifetime.

**Primitives that defeat it:**

- Chapter 3 — Scope narrowing at every token-exchange hop.
- Chapter 5 — Scope + `authorization_details` (RFC 9396 RAR) for request-time narrowing.
- Chapter 2 — DCR `software_statement` carries a maximum scope envelope that the AS cannot exceed.
- Chapter 8 — Assurance claim table forces per-agent scope review.
- Policy-as-code regression suite (mod-303) that fails when an agent acquires a scope it never used in the last N days.

**Acceptance test.**

```
Given: a tier-T2 agent with the standard `mcp:catalog.read` scope.
When:  the agent attempts a token exchange requesting `mcp:catalog.write`.
Then:  the AS rejects with `invalid_scope` because write is not a subset
       of the subject's grant.
And:   every attempted-and-rejected scope upgrade is audited (mod-308).

Given: the same agent in production for 30 days.
When:  the periodic scope-usage review runs.
Then:  any scope present on the agent that has not been exercised in
       30 days is flagged for removal (least-privilege drift).
```

## NHI4 — Insecure authentication

**The failure.** The agent authenticates using a banned or weak method — shared secrets, passwords (ROPC), HMAC without rotation, implicit flow, bearer-only tokens.

**Why agents amplify.** Legacy SaaS integrations often ship with insecure defaults. Developers reach for ROPC because it "just works." Integration tutorials from vendors frequently recommend password-grant or static API keys.

**Primitives that defeat it:**

- Chapter 1 — OAuth 2.1 baseline bans Implicit, ROPC, PKCE-less code flow, public-client refresh without rotation.
- Chapter 2 — `private_key_jwt` or mTLS for client authentication.
- Chapter 7 — SPIFFE SVIDs replace API keys entirely for workload-origin agents.
- Chapter 8 — Assurance ladder makes "we use passwords" visibly AAL1 and visibly below floor for anything above T0.

**Acceptance test.**

```
Given: an agent's AS registration.
When:  the registration is audited.
Then:  `token_endpoint_auth_method` is one of
       {`private_key_jwt`, `tls_client_auth`, `self_signed_tls_client_auth`}.
And:   `grant_types` does NOT include `password` or `implicit`.
And:   `response_types` does NOT include `token` (implicit).
And:   if the agent is public, DCR enforces no client secret.

Given: an attempt to use `grant_type=password` with valid credentials.
When:  the token endpoint receives the request.
Then:  the AS rejects with `unsupported_grant_type`.
```

## NHI5 — Overused credentials (reuse across identities / purposes)

**The failure.** One credential is used for multiple distinct purposes, multiple distinct agents, or across multiple audiences. One leak compromises all of them.

**Why agents amplify.** It is tempting to give a fleet a single shared client ID or a single shared SPIFFE ID because provisioning per-instance seems expensive. See mod-301's ownership rule: "efficient but wrong" is the default drift.

**Primitives that defeat it:**

- Chapter 2 — DCR per instance; exact-match redirect URIs per instance.
- Chapter 3 — Audience rewriting at every hop; agents acquire per-audience tokens, not one fat token.
- Chapter 7 — SPIFFE IDs per workload selector (service account + namespace + labels).
- Chapter 5 — JWT `agent.instance` claim makes "this credential is for instance I" machine-checkable.

**Acceptance test.**

```
Given: an agent fleet with N instances.
When:  the DCR registry is listed.
Then:  there are exactly N registered clients, one per instance.

Given: a token minted for `aud=https://mcp.example.com/catalog`.
When:  the token is presented at `https://mcp.example.com/scheduling`.
Then:  the scheduling resource server rejects with 403 because
       `aud` does not match.
```

## NHI6 — Insecure cloud deployment configurations

**The failure.** The deployment itself exposes credentials through metadata-service misconfigurations (IMDS v1 that permits SSRF), wide-open cloud role trust policies, leaked instance profiles.

**Why agents amplify.** Agents often need both cloud-platform credentials (for infra access) and OAuth / SPIFFE credentials (for application access). Misconfigured trust policies on the cloud side can let an attacker pivot from an agent's host into the cloud's broader identity.

**Primitives that defeat it:**

- Chapter 7 — SPIFFE workload attestation using IMDS v2-equivalent (requiring session tokens) and session-authenticated node attestation; avoid unauthenticated metadata.
- Chapter 2 — Workload-identity federation (GitHub Actions OIDC, GCP WIF, AWS IAM OIDC) with narrow cloud role trust policies.
- Independent: cloud-security-posture-management (CSPM) finding integration into the governance artifact set.

**Acceptance test.**

```
Given: an agent host exposing a metadata service.
When:  a non-agent process on the same host (simulating SSRF / container
       escape) requests the agent's credentials.
Then:  the request fails because the metadata service requires a session
       token the attacker process does not hold, OR because the SPIFFE
       workload attestor refuses an SVID to a process without the agent's
       workload context.
```

## NHI7 — Long-lived secrets

**The failure.** Credentials with months-to-years lifetime. Every day that passes is another day for the credential to leak.

**Why agents amplify.** Static API keys routinely sit in agent configuration for a full product lifecycle. "We'll rotate it next quarter" is quarterly.

**Primitives that defeat it:**

- Chapter 1 — Short-lived tokens (≤ 15 min access; rotated refresh).
- Chapter 7 — Minutes-scale SVID lifetime; no durable credential on disk.
- Chapter 2 — Workload-identity federation — credential minted per run from an attested context.
- Chapter 8 — Assurance claim table documents expected lifetime per tier.

**Acceptance test.**

```
Given: an agent fleet in production.
When:  the credential-inventory scan runs.
Then:  no credential belonging to any agent has a lifetime > N days
       (N = 1 for T3; 7 for T2; 30 for T1; 90 for T0).

Given: an SVID or access token issued to an agent.
When:  the token's `exp - iat` is computed.
Then:  the value is <= the agent's tier's max lifetime.
```

## NHI8 — Environment isolation failures

**The failure.** Credentials from one environment (staging) work in another environment (production), or credentials from one tenant cross a tenant boundary.

**Why agents amplify.** Tenant and environment isolation often depends on configuration consistency across many services; an agent's permissions can cross-pollinate if any service in the chain mis-maps the credential.

**Primitives that defeat it:**

- Chapter 5 — `agent.deployment` claim gates per-environment acceptance; `agent.fleet` gates per-tenant.
- Chapter 3 — Audience rewriting per environment / per tenant.
- Chapter 7 — Trust-domain-per-environment (`spiffe://prod.example.com` vs. `spiffe://staging.example.com`); no federation between them by default.
- Authorization policy (mod-303) that reads `agent.deployment` and refuses cross-environment.

**Acceptance test.**

```
Given: a token issued in staging with `agent.deployment = "staging-us-east-2"`.
When:  the token is presented to a production resource server.
Then:  the production RS rejects the request because its PDP requires
       `agent.deployment` matches the expected production value.

Given: a staging SPIRE trust bundle.
When:  the production service checks federation.
Then:  the production service does not list staging as a trusted
       federated domain (and vice versa).
```

## NHI9 — NHI reuse (identity drift)

**The failure.** An identity initially designed for one purpose is "borrowed" for other purposes. The CI service account is also used by an on-call automation script; the agent's SPIFFE ID is also requested by a local troubleshooting pod.

**Why agents amplify.** Agent provisioning is an attractive target for cost-avoidance — teams reuse an existing agent's credential rather than registering a new one. Each reuse compromises attribution and inflates blast radius.

**Primitives that defeat it:**

- Chapter 7 — SPIFFE workload selectors are narrow enough that the CI pod cannot get the agent's SPIFFE ID.
- Chapter 2 — DCR per purpose, enforced by the `software_statement` envelope.
- Chapter 5 — `agent.id` + `agent.fleet` in the JWT; audit queries can show "this credential was used for operations outside its registered fleet" (mod-308).

**Acceptance test.**

```
Given: an agent's SPIFFE registration keyed on a specific service account
       + namespace + container image digest.
When:  a different workload tries to fetch the same SPIFFE ID.
Then:  the SPIRE workload attestor refuses (digest mismatch) and no SVID
       is issued.

Given: audit events from an agent over the past 30 days.
When:  the usage pattern is compared to the agent's `software_statement`
       envelope.
Then:  no operation falls outside the envelope; drift is flagged.
```

## NHI10 — Human use of NHI

**The failure.** A human developer / operator picks up an agent's credential ("let me just curl with the agent's token to test something") and either embeds it in their local tooling or uses it to bypass human-user policy.

**Why agents amplify.** Developers debug agents with the agent's credentials because the credentials "just work." Doing so erases the identity boundary between the agent and the developer.

**Primitives that defeat it:**

- Chapter 4 — Sender-constrained tokens bound to a specific DPoP key or mTLS certificate the developer does not have.
- Chapter 7 — SPIFFE SVIDs delivered only via Workload API; developer's laptop cannot attest as the agent.
- Chapter 5 — `agent` claim set in the JWT; audit (mod-308) can show "this credential appeared from source IP outside the agent's expected deployment context."
- Policy — the PDP rejects a request with an agent credential when the request's observed context (client IP, TLS session parameters) is incompatible with the agent's `agent.deployment`.

**Acceptance test.**

```
Given: an agent's DPoP-bound access token and the agent's DPoP private
       key (simulate credential borrow by a developer).
When:  the developer executes a request from their laptop's network
       context.
Then:  the PDP rejects because `agent.deployment` says prod-us-east-2 and
       the observed source does not match any node registered in that
       deployment's workload identity substrate (chapter 7).

And:   any direct human use of an agent's credential appears in audit with
       a dedicated "human-use-of-NHI" signal that triggers a mod-309
       incident.
```

## Using the NHI Top 10 as a release-gate checklist

For every production agent, build a per-agent NHI Top 10 attestation:

```
nhi-top-10-attestation.md
  Agent: sales-agent v2026.12.1
  Tier: T2
  NHI1 — Improper offboarding ................. PASS  (test-id: offboard-sales-agent-001)
  NHI2 — Secret leakage ........................ PASS  (test-id: leak-replay-defense-sales-002)
  NHI3 — Overprivileged NHIs .................. PASS  (test-id: scope-narrowing-sales-003)
  NHI4 — Insecure authentication .............. PASS  (test-id: auth-method-registration-sales-004)
  NHI5 — Overused credentials ................. PASS  (test-id: per-instance-dcr-sales-005)
  NHI6 — Insecure cloud deployment ............ PASS  (test-id: cspm-sales-006)
  NHI7 — Long-lived secrets ................... PASS  (test-id: lifetime-scan-sales-007)
  NHI8 — Environment isolation ................ PASS  (test-id: env-xover-sales-008)
  NHI9 — NHI reuse ............................ PASS  (test-id: drift-sales-009)
  NHI10 — Human use of NHI .................... PASS  (test-id: humanuse-defense-sales-010)
  Overall: PASS at tier T2.
```

Each test is a concrete artifact in the repo — a `pytest` case, a Rego policy test, a Kubernetes-integration test — that fails if the defence breaks. The NHI Top 10 attestation is the thing a release gate (mod-307 / mod-305) reads to decide whether the agent can advance tiers.

## Closing the module

With chapters 1–8's primitives and this chapter's test oracle, this role can:

- Walk into any agent-identity design review and state the floor (OAuth 2.1, chapter 1).
- Pick the right grant flow for any topology (chapter 2).
- Compose a safe on-behalf-of chain (chapter 3).
- Sender-constrain the resulting tokens (chapter 4).
- Write the JWT claim profile that audit and policy both consume (chapter 5).
- Layer in OIDC / FAPI / CIBA / RFC 8252 based on risk tier (chapter 6).
- Substrate the entire fleet on SPIFFE / SPIRE where applicable (chapter 7).
- Claim and defend a NIST SP 800-63-4 assurance triple (chapter 8).
- Demonstrate — not just claim — that each of the ten dominant NHI failure modes cannot land (chapter 9).

Mod-303 picks up the next surface — authorization and policy-as-code — and will read every claim defined in chapter 5 as input to decisions made by the PDP.

## What this chapter does NOT cover

- **Authorization policy decisions on top of identity** — mod-303.
- **Supply-chain assurance for agent code and tools** — mod-304 (NIST SP 800-204D, SLSA).
- **Lifecycle enforcement that keeps identity hygiene steady-state** — mod-305 (SCIM, decommission runbooks).
- **Incident-response flows when NHI defences are breached** — mod-309 (CAEP revocation, serious-incident packaging).

## Summary

- The **OWASP NHI Top 10** is the industry-consensus test oracle for machine-identity failure modes. Use it as the acceptance checklist for every agent-identity design.
- Every chapter 1–8 primitive is a defence for one or more NHI items; this chapter's job is to map and operationalise them into **concrete, named tests**.
- The deliverable is a **per-agent NHI Top 10 attestation** that a release gate reads — not a narrative, a table with test IDs.
- When a reviewer or regulator asks "how do you know your agent identity is defensible," the answer is "we pass NHI1 through NHI10 continuously; here are the tests."

Mod-302 ends here. The authorization surface (mod-303) takes the JWT claim profile this module produced and expresses the policy that reads it at the PDP.
