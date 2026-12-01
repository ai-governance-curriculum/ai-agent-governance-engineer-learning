# mod-302 — Non-Human Identity and OAuth 2.1 for Agents

> Second module of the AI Agent Governance Engineer track. Lands the identity substrate the rest of the curriculum builds on: the OAuth 2.1 floor and banned legacy flows, grant-flow selection by agent topology, token exchange for on-behalf-of chains, sender-constrained tokens (DPoP, mTLS), the agent JWT claim profile, OIDC / FAPI 2.0 / CIBA / native-app companion profiles, SPIFFE workload identity, NIST SP 800-63-4 assurance adaptation for machine identity, and the OWASP Non-Human Identities Top 10 as the test oracle.

**Estimated effort:** 18 hours

## Learning objectives

By the end of this module you should be able to:

- Adopt OAuth 2.1 as the baseline for all agent / non-human-identity flows — mandatory PKCE, no implicit grant, no ROPC — and know which legacy flows are banned and why.
- Engineer the client-credentials grant, Dynamic Client Registration (RFC 7591), and the device-authorization grant (RFC 8628) for CLI-embedded agents at fleet scale; map each flow to the right agent topology (confidential service agent, native desktop agent, headless CI agent, in-browser extension agent).
- Engineer token exchange (RFC 8693) as the on-behalf-of substrate — subject tokens vs. actor tokens, token-type negotiation, scope narrowing, audience rewriting — to support agent chains without privilege broadening.
- Engineer sender-constrained access tokens with DPoP (RFC 9449) and mTLS-bound tokens (RFC 8705) — knowing when either is required to make token theft from an agent non-productive for a lateral-movement attacker.
- Standardise JWT access tokens (RFC 9068) with claim profiles that encode agent fingerprint (which agent, which version, which deployment, which operator), act / may_act delegation semantics, and session binding.
- Position OIDC Core (user authentication layer), FAPI 2.0 (financial-grade hardened profile), CIBA (backchannel consent), and RFC 8252 (native-app profile) relative to the agent topologies above.
- Issue SPIFFE SVIDs as the workload-identity substrate when the agent runs in an orchestrator — reasoning about identity attestation, short-lived credentials, and the SPIFFE Federation API.
- Map machine-identity assurance to NIST SP 800-63-4 IAL / AAL / FAL ladders — knowing where regulators expect which tier for an autonomous agent acting under a human's delegated authority.
- Defend OWASP Non-Human Identities Top 10 (improper offboarding, secret leakage, overprivileged NHIs, insecure authentication, improper decommission) as the test oracle for agent-identity policy.

## Chapters

1. [`01-oauth-21-as-the-agent-identity-baseline.md`](01-oauth-21-as-the-agent-identity-baseline.md) — the OAuth 2.1 floor; the five non-negotiable clauses (PKCE mandatory, no Implicit, no ROPC, exact-match redirect URIs, rotated / sender-constrained refresh tokens); banned legacy flows and why each matters more for agents than for humans.
2. [`02-grant-flows-across-agent-topologies.md`](02-grant-flows-across-agent-topologies.md) — the four agent topologies (confidential service, native desktop, headless CI, in-browser extension); Client Credentials, Authorization Code + PKCE, Device Authorization, JWT Bearer / workload identity federation; Dynamic Client Registration (RFC 7591) and the DCR Management Protocol (RFC 7592) for fleet-scale provisioning.
3. [`03-token-exchange-for-on-behalf-of-chains.md`](03-token-exchange-for-on-behalf-of-chains.md) — RFC 8693 token exchange as the on-behalf-of substrate; subject vs. actor tokens; the `act` / `may_act` delegation grammar; scope narrowing as invariant; audience rewriting as the anti-replay primitive; N-hop chain reconstruction.
4. [`04-sender-constrained-tokens-dpop-and-mtls.md`](04-sender-constrained-tokens-dpop-and-mtls.md) — DPoP (RFC 9449) at the application layer; mTLS-bound tokens (RFC 8705) at the transport layer; the decision matrix between them; replay-defence patterns; mapping to the four agent topologies.
5. [`05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md`](05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) — RFC 9068 as the floor; the agent-fingerprint claim set (which agent, which version, which deployment, which operator, which tier); `act` chain nesting; `may_act` as delegation pre-authorisation; session binding; sender-constraint `cnf`; assurance `acr` / `amr`; the 12-step validation checklist for resource servers.
6. [`06-oidc-fapi-ciba-and-native-app-profile.md`](06-oidc-fapi-ciba-and-native-app-profile.md) — OIDC Core as user-authentication; FAPI 2.0 as the hardened profile for T3 agents; CIBA as the backchannel-consent primitive; RFC 8252 as the native-app profile; the composition matrix by topology and tier.
7. [`07-spiffe-svids-as-workload-identity-substrate.md`](07-spiffe-svids-as-workload-identity-substrate.md) — SPIFFE IDs and SVIDs; node attestation and workload attestation; short-lived credentials; the Workload API; SPIFFE Federation across trust domains; integration patterns with OAuth 2.1 (JWT-SVID as subject in Token Exchange; X.509-SVID as mTLS binding).
8. [`08-nist-sp-800-63-4-assurance-for-machine-identity.md`](08-nist-sp-800-63-4-assurance-for-machine-identity.md) — adapting the IAL / AAL / FAL ladders to non-human identity; the AIL / AAL / FAL claim triple for each tier; mapping regulatory anchors (EU AI Act Article 15, GDPR Article 32, OMB M-24-10, PSD2 / FAPI 2.0) to the assurance claim.
9. [`09-owasp-nhi-top-10-as-test-oracle.md`](09-owasp-nhi-top-10-as-test-oracle.md) — OWASP NHI Top 10 as the acceptance checklist; per-item primitive mapping; per-item concrete acceptance tests; the per-agent NHI Top 10 attestation artifact that release gates read.

## Exercises

- [`exercises/exercise-01-oauth-21-flow-selection-for-agent-topologies.md`](exercises/exercise-01-oauth-21-flow-selection-for-agent-topologies.md) — select the correct OAuth 2.1 grant for four heterogenous agent topologies at *NimbusFinance*; reject the AI team's banned-flow proposals and justify the corrected design; 2 h.
- [`exercises/exercise-02-dynamic-client-registration-for-agent-fleets.md`](exercises/exercise-02-dynamic-client-registration-for-agent-fleets.md) — design the DCR policy and `software_statement` schema for two agent fleets (confidential service + native desktop); wire the RFC 7592 lifecycle path; 2 h.
- [`exercises/exercise-03-token-exchange-as-on-behalf-of-substrate.md`](exercises/exercise-03-token-exchange-as-on-behalf-of-substrate.md) — produce a three-hop delegation chain with worked token payloads, scope narrowing proofs, and a regression suite that fails the known anti-patterns; 3 h.
- [`exercises/exercise-04-dpop-and-mtls-bound-access-tokens.md`](exercises/exercise-04-dpop-and-mtls-bound-access-tokens.md) — decide DPoP vs. mTLS for three fleets (mesh-resident / native desktop / browser extension); run a token-theft replay drill per fleet; 3 h.
- [`exercises/exercise-05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md`](exercises/exercise-05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) — author the organisation's agent JWT profile that extends RFC 9068; write a migration plan for a non-compliant AS; 2 h.
- [`exercises/exercise-06-spiffe-svid-issuance-and-federation-drill.md`](exercises/exercise-06-spiffe-svid-issuance-and-federation-drill.md) — design the SPIFFE trust-domain layout and attestation policy; run a federation acceptance + revocation drill; 2 h.
- [`exercises/exercise-07-owasp-nhi-top-10-agent-identity-control-map.md`](exercises/exercise-07-owasp-nhi-top-10-agent-identity-control-map.md) — produce the NHI Top 10 attestation for one specific agent as the release-gate artifact; 2 h.

## Resources

External references — primary standards first, vendor materials called out explicitly — are curated in [`resources.md`](resources.md).

## Structure

- `01-…md` … `09-…md`: lecture chapters.
- `exercises/`: per-exercise prompts (solutions live in the paired solutions repo).
- `labs/`: long-form hands-on labs (populated by subsequent autonomous cycles).
- `quizzes/`: knowledge checks (populated by subsequent autonomous cycles).
- `resources.md`: external references.
