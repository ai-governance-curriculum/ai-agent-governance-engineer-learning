# Resources for mod-302 — Non-Human Identity and OAuth 2.1 for Agents

External references for this module. Every reference is a primary or official source; vendor and secondary materials are called out explicitly. Pin versions when citing in artifacts — specifications in this space evolve.

## OAuth 2.1 baseline

- **OAuth 2.1 Authorization Framework** (Internet-Draft, IETF OAuth WG) — <https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/>.
- **RFC 9700 — OAuth 2.0 Security Best Current Practice** — <https://www.rfc-editor.org/rfc/rfc9700>.
- **RFC 6749 — OAuth 2.0 Authorization Framework** (legacy, for comparison) — <https://www.rfc-editor.org/rfc/rfc6749>.
- **RFC 6750 — OAuth 2.0 Bearer Token Usage** — <https://www.rfc-editor.org/rfc/rfc6750>.
- **RFC 7636 — Proof Key for Code Exchange (PKCE)** — <https://www.rfc-editor.org/rfc/rfc7636>.

## Dynamic Client Registration

- **RFC 7591 — OAuth 2.0 Dynamic Client Registration Protocol** — <https://www.rfc-editor.org/rfc/rfc7591>.
- **RFC 7592 — OAuth 2.0 Dynamic Client Registration Management Protocol** — <https://www.rfc-editor.org/rfc/rfc7592>.

## Device Authorization and native-app grants

- **RFC 8628 — OAuth 2.0 Device Authorization Grant** — <https://www.rfc-editor.org/rfc/rfc8628>.
- **RFC 8252 — OAuth 2.0 for Native Apps** — <https://www.rfc-editor.org/rfc/rfc8252>.

## Token exchange and client authentication

- **RFC 8693 — OAuth 2.0 Token Exchange** — <https://www.rfc-editor.org/rfc/rfc8693>.
- **RFC 7523 — JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants** — <https://www.rfc-editor.org/rfc/rfc7523>.
- **RFC 8707 — Resource Indicators for OAuth 2.0** — <https://www.rfc-editor.org/rfc/rfc8707>.

## Sender-constrained tokens

- **RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)** — <https://www.rfc-editor.org/rfc/rfc9449>.
- **RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens** — <https://www.rfc-editor.org/rfc/rfc8705>.
- **RFC 7800 — Proof-of-Possession Key Semantics for JSON Web Tokens** — <https://www.rfc-editor.org/rfc/rfc7800>.

## JWT access-token profile

- **RFC 9068 — JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens** — <https://www.rfc-editor.org/rfc/rfc9068>.
- **RFC 7519 — JSON Web Token (JWT)** — <https://www.rfc-editor.org/rfc/rfc7519>.
- **RFC 7638 — JSON Web Key (JWK) Thumbprint** — <https://www.rfc-editor.org/rfc/rfc7638>.
- **RFC 7515 — JSON Web Signature (JWS)** — <https://www.rfc-editor.org/rfc/rfc7515>.
- **RFC 7517 — JSON Web Key (JWK)** — <https://www.rfc-editor.org/rfc/rfc7517>.

## Request-time expressivity

- **RFC 9396 — OAuth 2.0 Rich Authorization Requests** — <https://www.rfc-editor.org/rfc/rfc9396>. (Covered in depth in mod-303.)
- **RFC 9126 — OAuth 2.0 Pushed Authorization Requests** — <https://www.rfc-editor.org/rfc/rfc9126>.

## Token management

- **RFC 7009 — OAuth 2.0 Token Revocation** — <https://www.rfc-editor.org/rfc/rfc7009>.
- **RFC 7662 — OAuth 2.0 Token Introspection** — <https://www.rfc-editor.org/rfc/rfc7662>.

## OpenID Connect and hardened profiles

- **OpenID Connect Core 1.0** — <https://openid.net/specs/openid-connect-core-1_0.html>.
- **OpenID Connect Discovery 1.0** — <https://openid.net/specs/openid-connect-discovery-1_0.html>.
- **OpenID Connect Client-Initiated Backchannel Authentication (CIBA) Core 1.0** — <https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html>.
- **FAPI 2.0 Security Profile** — <https://openid.net/specs/fapi-2_0-security-02.html>. (Pin version when citing.)
- **FAPI 2.0 Message Signing** — <https://openid.net/specs/fapi-2_0-message-signing.html>.

## SPIFFE / SPIRE

- **SPIFFE project home** — <https://spiffe.io/>.
- **SPIFFE ID specification** — <https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md>.
- **X.509-SVID specification** — <https://github.com/spiffe/spiffe/blob/main/standards/X509-SVID.md>.
- **JWT-SVID specification** — <https://github.com/spiffe/spiffe/blob/main/standards/JWT-SVID.md>.
- **SPIFFE Workload API specification** — <https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Workload_API.md>.
- **SPIFFE Federation specification** — <https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Federation.md>.
- **SPIRE documentation** — <https://spiffe.io/docs/latest/spire-about/spire-concepts/>.

## Workload-identity federation (cloud)

- **GitHub Actions — About security hardening with OpenID Connect** — <https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect>.
- **Google Cloud — Workload Identity Federation** — <https://cloud.google.com/iam/docs/workload-identity-federation>.
- **AWS — Create a role for an OIDC provider** — <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html>.
- **AWS — IAM Roles Anywhere** — <https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html>.

## Build-provenance assurance (for AIL3 adaptation in chapter 8)

- **SLSA — Supply-chain Levels for Software Artifacts** — <https://slsa.dev/spec/v1.0/>.
- **in-toto Attestation Framework** — <https://in-toto.io/>.
- **NIST SP 800-204D — Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines** — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf>.

## Assurance framework

- **NIST SP 800-63-4 — Digital Identity Guidelines** — <https://pages.nist.gov/800-63-4/sp800-63.html>.
- **NIST SP 800-63A-4 — Enrollment and Identity Proofing** — <https://pages.nist.gov/800-63-4/sp800-63a.html>.
- **NIST SP 800-63B-4 — Authentication and Authenticator Management** — <https://pages.nist.gov/800-63-4/sp800-63b.html>.
- **NIST SP 800-63C-4 — Federation and Assertions** — <https://pages.nist.gov/800-63-4/sp800-63c.html>.
- **NIST SP 800-207 — Zero Trust Architecture** — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf>.

## Threat taxonomies

- **OWASP Non-Human Identities (NHI) Top 10 (2025)** — <https://owasp.org/www-project-non-human-identities-top-10/>.
- **OWASP Top 10 for LLM Applications (2025)** — <https://owasp.org/www-project-top-10-for-large-language-model-applications/>.
- **OWASP Agentic AI Threats and Mitigations** — <https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/>.

## Related protocols and specifications referenced by this module

- **Model Context Protocol (MCP) — Authorization** — <https://modelcontextprotocol.io/specification/basic/authorization>. (Covered in mod-304.)
- **System for Cross-domain Identity Management (SCIM) 2.0** — <https://datatracker.ietf.org/doc/html/rfc7644>. (Covered in mod-305.)
- **OpenID Shared Signals Framework (SSF) / Continuous Access Evaluation Profile (CAEP)** — <https://openid.net/specs/openid-sharedsignals-framework-1_0.html>, <https://openid.net/specs/openid-caep-specification-1_0.html>. (Covered in mod-303.)
- **RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol** — <https://www.rfc-editor.org/rfc/rfc9470>. (Covered in mod-303.)

## Within-track links

- Role framing documents: [`../../CURRICULUM.md`](../../CURRICULUM.md), [`../../PREREQUISITES.md`](../../PREREQUISITES.md), [`../../JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md).
- Previous module: [mod-301 — Role Scope and the Agent Governance Control-Plane Landscape](../mod-301-role-scope-and-agent-governance-landscape).
- Next module: [mod-303 — Authorization and Policy-as-Code for Agents](../mod-303-authorization-and-policy-as-code-for-agents) — consumes the JWT claim profile from chapter 5.
- Related modules downstream of this one:
  - [mod-304](../mod-304-tool-use-and-mcp-governance) — MCP authorization wires chapter 3's token-exchange patterns into tool calls.
  - [mod-305](../mod-305-agent-lifecycle-governance) — lifecycle wires the DCR Management Protocol (RFC 7592) deletion path, SPIFFE registration lifecycle, and SCIM.
  - [mod-306](../mod-306-human-in-the-loop-and-delegation) — composes CIBA (chapter 6) with step-up challenges for user consent flows.
  - [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) — ties assurance tier (chapter 8) to deployment tier.
  - [mod-308](../mod-308-audit-attribution-and-action-receipts) — consumes the `act` chain and session-binding claims from chapter 5.
  - [mod-309](../mod-309-agent-incident-response) — exercises revocation (RFC 7009) and CAEP under incident conditions.
  - [mod-311](../mod-311-regulatory-mapping-for-agents) — crosswalks the assurance claims (chapter 8) to regulatory obligations.
