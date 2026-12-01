# Resources for mod-303 — Authorization and Policy-as-Code for Agents

External references for this module. Every entry is a primary or official source; vendor and secondary materials are called out explicitly. Pin versions when citing in artifacts — specifications in this space evolve.

## Authorization model fundamentals

- **ANSI INCITS 359-2004 — Role Based Access Control** — <https://profsandhu.com/journals/tissec/ANSI+INCITS+359-2004.pdf>.
- **NIST SP 800-162 — Guide to Attribute Based Access Control (ABAC) Definition and Considerations** — <https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-162.pdf>.
- **Zanzibar: Google's Consistent, Global Authorization System** (USENIX ATC 2019) — <https://research.google/pubs/pub48190/>.
- **Capability-based computer systems** — Levy, H. M. (foundational text) — <https://homes.cs.washington.edu/~levy/capabook/>.
- **XACML 3.0 — eXtensible Access Control Markup Language** (OASIS) — <https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html>.

## Zero Trust and PDP / PEP architecture

- **NIST SP 800-207 — Zero Trust Architecture** — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf>.
- **NIST SP 800-207A — A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Location Environments** — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207A.pdf>.
- **CISA Zero Trust Maturity Model** — <https://www.cisa.gov/zero-trust-maturity-model>.

## OPA / Rego

- **Open Policy Agent documentation** — <https://www.openpolicyagent.org/docs/latest/>.
- **Rego language reference** — <https://www.openpolicyagent.org/docs/latest/policy-language/>.
- **Policy testing with `opa test`** — <https://www.openpolicyagent.org/docs/latest/policy-testing/>.
- **OPA Bundle API** — <https://www.openpolicyagent.org/docs/latest/management-bundles/>.
- **OPA Integration patterns** — <https://www.openpolicyagent.org/docs/latest/integration/>.
- **OPAL — Open Policy Administration Layer** — <https://docs.permit.io/opal/overview>.
- **Rego Playground** — <https://play.openpolicyagent.org/>.

## Cedar

- **Cedar language reference** — <https://docs.cedarpolicy.com/overview/overview.html>.
- **Cedar: A Fast and Analyzable Access Control Language** (PLDI 2023) — <https://dl.acm.org/doi/10.1145/3591221>.
- **Cedar CLI and tooling** — <https://docs.cedarpolicy.com/getting-started/cedar-cli.html>.
- **Cedar analysis (formal verification)** — <https://www.cedarpolicy.com/en/blog/formal-methods-cedar>.
- **Cedar test file format** — <https://docs.cedarpolicy.com/testing/cedar-test-file.html>.
- **Cedar RFCs (including advice)** — <https://github.com/cedar-policy/rfcs>.
- **AWS Verified Permissions** — <https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html>.
- **AWS blog — Announcing AWS Verified Permissions General Availability** — <https://aws.amazon.com/blogs/security/announcing-aws-verified-permissions-general-availability/>.

## OpenFGA / SpiceDB (ReBAC)

- **OpenFGA documentation** — <https://openfga.dev/docs/concepts>.
- **OpenFGA configuration language (DSL) reference** — <https://openfga.dev/docs/configuration-language>.
- **OpenFGA performance considerations** — <https://openfga.dev/docs/interacting/performance>.
- **OpenFGA testing (model + tuple tests)** — <https://openfga.dev/docs/modeling/testing>.
- **OpenFGA + OPA integration** — <https://openfga.dev/docs/integrations/opa-integration>.
- **OpenFGA Playground** — <https://play.fga.dev/>.
- **Okta FGA (managed OpenFGA)** — <https://docs.fga.dev/>.
- **SpiceDB documentation** — <https://authzed.com/docs/spicedb/getting-started/installing-spicedb>.
- **SpiceDB schema / concepts** — <https://authzed.com/docs/spicedb/concepts/datamodel>.
- **SpiceDB validation (`zed validate`)** — <https://authzed.com/docs/spicedb/concepts/validation>.
- **AuthZed blog archive (ReBAC design patterns)** — <https://authzed.com/blog>.

## Scope minimisation and request-time expressivity

- **RFC 9396 — OAuth 2.0 Rich Authorization Requests (RAR)** — <https://www.rfc-editor.org/rfc/rfc9396>.
- **RFC 9126 — OAuth 2.0 Pushed Authorization Requests (PAR)** — <https://www.rfc-editor.org/rfc/rfc9126>.
- **RFC 8707 — Resource Indicators for OAuth 2.0** — <https://www.rfc-editor.org/rfc/rfc8707>.
- **RFC 8693 — OAuth 2.0 Token Exchange** — <https://www.rfc-editor.org/rfc/rfc8693>.
- **RFC 9068 — JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens** — <https://www.rfc-editor.org/rfc/rfc9068>.

## Step-up authentication

- **RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol** — <https://www.rfc-editor.org/rfc/rfc9470>.
- **OpenID Connect Core 1.0** (for `acr`, `amr`, `auth_time`) — <https://openid.net/specs/openid-connect-core-1_0.html>.
- **OpenID Connect Client-Initiated Backchannel Authentication (CIBA) Core 1.0** — <https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html>.
- **NIST SP 800-63B-4 — Authentication and Authenticator Management** — <https://pages.nist.gov/800-63-4/sp800-63b.html>.

## Continuous access evaluation

- **OpenID Shared Signals Framework (SSF) 1.0** — <https://openid.net/specs/openid-sharedsignals-framework-1_0.html>.
- **OpenID Continuous Access Evaluation Profile (CAEP) 1.0** — <https://openid.net/specs/openid-caep-specification-1_0.html>.
- **OpenID Risk Incident Sharing and Coordination (RISC) 1.0** — <https://openid.net/specs/openid-risc-profile-specification-1_0.html>.
- **RFC 8417 — Security Event Token (SET)** — <https://www.rfc-editor.org/rfc/rfc8417>.
- **RFC 8935 — Push-Based Delivery of SETs** — <https://www.rfc-editor.org/rfc/rfc8935>.
- **RFC 8936 — Poll-Based Delivery of SETs** — <https://www.rfc-editor.org/rfc/rfc8936>.
- **RFC 7662 — OAuth 2.0 Token Introspection** (fallback for revocation checks) — <https://www.rfc-editor.org/rfc/rfc7662>.
- **RFC 7009 — OAuth 2.0 Token Revocation** — <https://www.rfc-editor.org/rfc/rfc7009>.

## Related OAuth / OIDC baseline

- **OAuth 2.1 Authorization Framework** (Internet-Draft) — <https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/>.
- **RFC 9700 — OAuth 2.0 Security Best Current Practice** — <https://www.rfc-editor.org/rfc/rfc9700>.
- **FAPI 2.0 Security Profile** — <https://openid.net/specs/fapi-2_0-security-02.html>.

## Managed policy / authorization substrates

- **AWS Verified Permissions documentation** — <https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html>.
- **Permit.io documentation** — <https://docs.permit.io/>.
- **Styra DAS (OPA at scale)** — <https://docs.styra.com/das>.
- **AuthZed managed SpiceDB** — <https://authzed.com/docs/authzed/concepts/overview>.

## Supply-chain, provenance, and signing (bundle shipping)

- **SLSA — Supply-chain Levels for Software Artifacts v1.0** — <https://slsa.dev/spec/v1.0/>.
- **in-toto Attestation Framework** — <https://in-toto.io/>.
- **Sigstore / cosign** — <https://docs.sigstore.dev/signing/overview/>.

## Threat and framework references

- **OWASP Agentic AI Threats and Mitigations** — <https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/>.
- **OWASP Top 10 for LLM Applications** — <https://owasp.org/www-project-top-10-for-large-language-model-applications/>.
- **OWASP Non-Human Identities (NHI) Top 10** — <https://owasp.org/www-project-non-human-identities-top-10/>.
- **NIST AI Risk Management Framework (AI RMF 1.0)** — <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>.
- **NIST AI RMF Generative AI Profile (NIST AI 600-1)** — <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>.
- **ISO/IEC 42001 — AI management system standard** — <https://www.iso.org/standard/81230.html>.

## Within-track links

- Role framing documents: [`../../CURRICULUM.md`](../../CURRICULUM.md), [`../../PREREQUISITES.md`](../../PREREQUISITES.md), [`../../JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md).
- Previous module: [mod-302 — Non-Human Identity and OAuth 2.1 for Agents](../mod-302-non-human-identity-and-oauth-21-for-agents).
- Next module: [mod-304 — Tool Use and MCP Governance](../mod-304-tool-use-and-mcp-governance) — consumes the PDP decision contract and the RAR / step-up / CAEP wires from this module.
- Related modules downstream of this one:
  - [mod-305](../mod-305-agent-lifecycle-governance) — lifecycle events feed CAEP signals; the DCR-decommission path revokes tuples and tokens the policy in this module authorised.
  - [mod-306](../mod-306-human-in-the-loop-and-delegation) — the UX layer over the RFC 9470 step-up wire from chapter 7.
  - [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) — tier is an input to policy; the step-up matrix is a function of tier.
  - [mod-308](../mod-308-audit-attribution-and-action-receipts) — the decision log and the replay corpus from chapter 9 land there.
  - [mod-309](../mod-309-agent-incident-response) — incident mode data file from chapter 7 / 10, bulk-revoke playbook from chapter 8.
  - [mod-310](../mod-310-vendor-landscape-and-build-vs-buy) — crosswalks chapter 4's managed-substrate decision across vendors.
  - [mod-311](../mod-311-regulatory-mapping-for-agents) — maps chapter 7's assurance choices to regulatory obligations.
  - [mod-312](../mod-312-cross-functional-agent-governance-program) — productionises the PAP, regression suite, and PDP SLOs from chapters 9–10 into a program.
