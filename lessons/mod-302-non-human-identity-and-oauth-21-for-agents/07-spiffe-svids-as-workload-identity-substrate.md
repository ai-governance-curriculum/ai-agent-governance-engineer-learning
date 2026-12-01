# SPIFFE SVIDs as the workload identity substrate

> **This chapter answers:** when the agent runs inside an orchestrator — Kubernetes, ECS, Nomad, a service mesh — how do you give it a cryptographic identity whose provenance is *attested* (not just configured), rotated every few minutes, and federatable across trust domains? The answer is SPIFFE: a workload-identity standard built around short-lived, attested certificates and JWTs that plug cleanly into every other primitive in this module.

## Why workload identity, specifically

Chapters 1–6 solved the "how does an agent authenticate to an authorization server" question using OAuth clients, assertions, and keypairs. Every one of those patterns asks: *where does the agent's initial credential come from?*

The weak answers you see in practice:

- **Long-lived API keys** bundled into an agent's image, config map, or CI secret. OWASP NHI Top 10 §4 (insecure authentication) and §2 (secret leakage) at the same time.
- **Shared service accounts** across all agents in a fleet. Blows up audit attribution; a compromise of one agent is a compromise of the fleet.
- **Human-created client secrets** rotated on a quarterly cadence. By the time rotation happens, the secret has leaked into three tracing systems and two log aggregators.

The strong answer: *the orchestrator attests what workload is running, and the attestation produces a short-lived identity document that no attacker can forge without compromising the orchestrator itself.* That is [SPIFFE (Secure Production Identity Framework for Everyone)](https://spiffe.io/).

SPIFFE is an open standard governed by the CNCF. Its reference implementation is [SPIRE](https://spiffe.io/docs/latest/spire-about/spire-concepts/). This chapter covers both — the standard and the practical operating story.

## The SPIFFE primitives

Four concepts carry 90% of the surface:

1. **SPIFFE ID** — a URI that identifies a workload. Example: `spiffe://prod.example.com/ns/customer-ops/sa/sales-agent`.
2. **Trust domain** — the issuing authority. In the ID above, `prod.example.com` is the trust domain. One SPIRE deployment typically owns one trust domain.
3. **SVID (SPIFFE Verifiable Identity Document)** — the signed credential that carries a SPIFFE ID. Two concrete forms:
   - **X.509-SVID** — an X.509 certificate whose SAN URI is the SPIFFE ID. Used for mTLS (chapter 4).
   - **JWT-SVID** — a JWT whose `sub` is the SPIFFE ID. Used for OAuth/OIDC flows (RFC 7523 JWT Bearer, RFC 8693 Token Exchange — chapters 2 and 3).
4. **Workload API** — a local Unix socket the SPIRE agent exposes to running workloads (`/tmp/spire-agent/public/api.sock` or a configured path). The workload fetches its current SVID by connecting to this socket; no credentials are ever written to disk or env vars.

The canonical reading list:

- **[SPIFFE ID spec](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md)** — the ID URI format.
- **[X.509-SVID spec](https://github.com/spiffe/spiffe/blob/main/standards/X509-SVID.md)** — X.509 encoding.
- **[JWT-SVID spec](https://github.com/spiffe/spiffe/blob/main/standards/JWT-SVID.md)** — JWT encoding.
- **[SPIFFE Workload API](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Workload_API.md)** — the local socket.
- **[SPIFFE Federation](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Federation.md)** — multi-trust-domain operation.

## Attestation — the primitive that makes it work

Every SPIFFE ID is only as trustworthy as the *attestation* that proved to the issuing authority that this workload is who it says it is. Two layers of attestation:

- **Node attestation** — the SPIRE Agent running on a node proves to the SPIRE Server that it is running on a specific legitimate node. Node attestors include AWS IID (instance identity document), GCP instance identity, Azure managed identity, Kubernetes PSAT (projected service account tokens), TPM-based attestation, hardware-security-module attestation.
- **Workload attestation** — the SPIRE Agent proves that a specific process on the node is the specific workload. Workload attestors include Kubernetes (pod UID + service account + namespace + container image + labels), systemd unit, process UID / GID / argv, Docker.

The combined proof chain reads: *this Kubernetes node is actually our prod-us-east-2 node; the process asking for an SVID over the workload socket is actually the pod with these labels, this service account, and this image digest.* The SPIRE Server hands the agent a short-lived SVID carrying the SPIFFE ID derived from that proof.

Why this matters for agent governance:

- **No credentials on disk.** The agent never stores a secret anywhere on durable storage. The private key for its X.509-SVID lives in SPIRE Agent memory and is handed over the workload API at use time.
- **Tamper-evident provenance.** If someone modifies the agent image, the Kubernetes workload attestor sees the new image digest and either refuses to issue, or issues an SVID with a different SPIFFE ID — which the policy tier can refuse.
- **Fleet-granularity identity.** The SPIFFE ID is derived from the workload's identity (service account + namespace + labels), not from manual registration. New pod → new SVID at bootstrap; retired pod → SVID expires in minutes.

## Short-lived credentials — the operating property that buys you the most

SPIFFE SVIDs are designed to be **short-lived**. Typical SPIRE deployments issue SVIDs with a 1-hour lifetime, rotated every 50 minutes. The SPIFFE project recommends reducing this to the minutes range for highly dynamic workloads. Reasonable defaults for agent workloads:

- **X.509-SVIDs**: 5 to 60 minutes; rotated at 50% of the lifetime.
- **JWT-SVIDs**: 5 minutes typical; freshly minted for each resource target.

Short lifetimes change the security story qualitatively:

- A **stolen SVID expires fast enough that compromise windows are measured in minutes**.
- A workload that stops attesting (e.g., someone exec'd into its pod and tried to steal credentials without the workload process context) **stops getting rotated SVIDs — the credential naturally dies**.
- **Revocation is eventual-consistency free**: you do not need a CRL / OCSP infrastructure because old credentials expire in minutes anyway. You revoke by changing what the SPIRE Server is willing to issue; existing credentials expire on their own.

Compare to a quarterly-rotated API key: six orders of magnitude difference in exposure window.

## SPIFFE ↔ OAuth 2.1 — the integration patterns

SPIFFE does not replace OAuth; it feeds OAuth. Three concrete patterns:

### Pattern A — JWT-SVID as subject assertion (RFC 7523 / RFC 8693)

The agent fetches a JWT-SVID from the Workload API, presents it to the authorization server as a `subject_token` (Token Exchange) or `assertion` (RFC 7523 JWT Bearer), and receives an access token scoped to the specific resource and audience.

```
# Step 1 — fetch JWT-SVID from local SPIRE Workload API
# (via SPIFFE Workload API over Unix socket)
{
  "spiffe_id": "spiffe://prod.example.com/ns/customer-ops/sa/sales-agent",
  "jwt_svid":  "eyJhbGciOiJSUzI1NiI...",
  "expires_at": 1764633900
}

# Step 2 — exchange at the AS
POST /token HTTP/1.1
Host: as.example.com

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=eyJhbGciOiJSUzI1NiI...
&subject_token_type=urn:ietf:params:oauth:token-type:jwt
&audience=https://mcp.example.com/catalog
&scope=mcp:catalog.read
&resource=https://mcp.example.com/catalog
```

The AS:

1. Validates the JWT-SVID against the SPIFFE trust-domain JWKS.
2. Maps the SPIFFE ID to an authorized agent client (via the organisation's registry — the agent-governance analyst's inventory).
3. Checks scope-narrowing and audience-rewriting rules.
4. Mints the access token — DPoP-bound (chapter 4) with the agent-fingerprint claims (chapter 5) populated from the SPIFFE ID and the registry.

### Pattern B — X.509-SVID as mTLS client authentication

The agent presents its X.509-SVID on the TLS connection to the AS (or directly to the resource server). The counterpart validates:

- Certificate chain terminates in the trust domain's SPIFFE trust bundle.
- SAN URI matches the SPIFFE ID the policy expects.
- Certificate is unexpired (minutes-granularity freshness).

This pattern composes with `tls_client_auth` for OAuth client authentication (chapter 2) and with RFC 8705 mTLS-bound access tokens (chapter 4). The resulting access token carries `cnf.x5t#S256` bound to the SVID's certificate thumbprint, which is itself rotated every few minutes — so the binding naturally refreshes.

### Pattern C — Agent-to-agent mTLS (A2A on SPIFFE)

Two agents in the same trust domain (or in federated trust domains — next section) can mTLS to each other using their X.509-SVIDs. The identity each sees is the other's SPIFFE ID, which maps back to a specific service account / workload in the trusted orchestrator. This is the identity substrate for Agent-to-Agent (A2A) protocols — the SPIFFE ID is what the receiving agent reads to decide "am I talking to the orchestrator agent I expect, or an impostor sidecar?"

Mod-304 (MCP and tool-use governance) and mod-306 (delegation) cover the A2A protocol expression; this chapter guarantees the identity substrate those protocols need.

## SPIFFE Federation — crossing trust domains

[SPIFFE Federation](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Federation.md) is the mechanism for two trust domains to interoperate. The core idea: each trust domain publishes a **trust bundle** (its root public keys) at a well-known URL; peer trust domains fetch the bundle and use it to validate SVIDs issued by the peer.

Example:

```
Trust Domain A — "prod.example.com"
Trust bundle at https://prod.example.com/.well-known/spiffe-trust-bundle

Trust Domain B — "partner.vendor.com"
Trust bundle at https://partner.vendor.com/.well-known/spiffe-trust-bundle
```

If A and B federate:

- A fetches B's bundle (periodically, with signature validation if available).
- Workloads in A can receive SVIDs for peers in B (e.g., the partner.vendor.com SPIRE Server-signed SVIDs) and validate them.
- A's policy decides *which* peer SPIFFE IDs to trust and *for which operations*.

Federation is the primitive you reach for when:

- A partner organisation runs agents that call into your APIs. Federated identity is strictly better than issuing them an API key.
- An agent fleet spans multiple cloud providers / regions, each with its own SPIRE deployment.
- A multi-vendor MCP registry (mod-304) needs workload identities issued by different authorities.

Hardening notes:

- **Bundle endpoints must be served over TLS with a known, pinnable certificate.** A spoofed bundle is a trust-domain takeover.
- **Audit every federated acceptance.** A new peer's workloads suddenly appearing in your audit stream is the first signal of a federation-config mistake.
- **Namespace policy** — your authorization policy must treat federated SPIFFE IDs differently from your own trust domain's IDs by default.

## Mapping SPIFFE claims onto the agent JWT profile

From chapter 5, the agent JWT carries an `agent` claim set. Map SPIFFE context into it:

| JWT profile claim | Source from SPIFFE |
|---|---|
| `agent.id` | Governance-registry ID looked up from SPIFFE ID (e.g., `sales-agent` from `spiffe://prod.example.com/ns/customer-ops/sa/sales-agent`) |
| `agent.deployment` | Trust domain + path segment (`prod.example.com/ns/customer-ops`) |
| `agent.instance` | Kubernetes workload attestor selectors (pod UID, container digest) |
| `agent.build` | Image digest from the workload attestor |
| `agent.operator` | Service account mapping |
| `agent.fleet` | Namespace or labels |
| `acr` | `urn:agent-id-assurance:workload-attested` |
| `amr` | `["spiffe"]` plus `"dpop"` / `"mtls"` if composed |
| `cnf.x5t#S256` | SVID certificate thumbprint (for mTLS-bound tokens) |

The AS does this translation at exchange time — the resulting RFC 9068 access token is a *first-class agent credential* that has the full fingerprint and the attested identity.

## Rotation operations

Day-two SPIRE operations that affect agent governance directly:

- **Certificate authority rotation.** The trust-domain root CA is rotated periodically (SPIFFE recommends yearly; SPIRE supports continuous rotation). Workloads automatically pick up new trust bundles over the Workload API; downstream resource servers must trust *both* the old and new roots during the overlap window.
- **Signing key rotation for JWT-SVIDs.** Published in the trust domain's JWKS; resource servers fetch via discovery. Rotation should overlap-window for the longest SVID lifetime (so no SVID issued under the old key is ever presented after the key is removed).
- **Registration entry drift.** Every workload has a registration entry on the SPIRE Server mapping selectors (Kubernetes namespace / service account / labels) to a SPIFFE ID. As workloads are added, moved, or decommissioned, these entries must stay in sync — the mod-305 lifecycle module owns this.

## Failure modes to catch in review

- **Shared SPIFFE ID across the fleet.** Defeats attribution; fails OWASP NHI Top 10 §3. Each agent fleet / role should have its own ID, with per-instance selectors.
- **Long-lived SVIDs (hours+).** Defeats the "short-lived credentials" advantage. Push rotation to the minutes-scale default.
- **SVIDs persisted to disk or logs.** The credential should live only in process memory, fetched over the Workload API when needed.
- **Federation without a policy pivot.** Simply accepting federated SVIDs without an authorization pivot means peer workloads get the same permissions as native ones. Mod-303 policies must distinguish.
- **No workload-attestor coverage for AI-specific metadata.** When your agent image carries build-provenance metadata (SBOM, signed attestations from mod-304's supply chain story), the workload attestor should surface that to policy — don't let the governance signal stop at the pod level.
- **SPIRE Server as a single point of failure with no HA story.** The SPIRE Server is the trust-domain root; treat it with the same discipline as any PKI CA.

## Composing SPIFFE with the earlier chapters

Pull the thread back through the module:

- Chapter 1 — OAuth 2.1 floor. SPIFFE SVIDs **exceed** the OAuth 2.1 requirements (no long-lived secrets, attested origin). You can describe a SPIFFE-attested agent as "OAuth 2.1 AAL2+ by construction."
- Chapter 2 — Grant flows. SPIFFE JWT-SVID → RFC 7523 / RFC 8693 is the gold path for **headless agents** and replaces most Client Credentials usage.
- Chapter 3 — Token exchange. SPIFFE JWT-SVID is a **subject token** (for workload identity) or **actor token** (for agent delegation chains).
- Chapter 4 — Sender-constrained tokens. X.509-SVID → RFC 8705 mTLS binding is **the strongest form of sender-constraint** for mesh-resident agents.
- Chapter 5 — JWT profile. SPIFFE ID populates `agent.id`, `agent.deployment`, `agent.instance`, and `cnf.x5t#S256`.
- Chapter 6 — Compose with OIDC / FAPI 2.0 / CIBA. SPIFFE is the **workload substrate**; OIDC provides the user identity on top; FAPI 2.0 is the hardened profile; CIBA is the user consent primitive.

## What this chapter does NOT cover

- **The SPIRE operational depth** — scaling, HA, backup — that is platform-engineer territory (mod-310 for vendor evaluation).
- **Mapping SPIFFE registrations to SCIM 2.0 lifecycle** — mod-305.
- **Policy expression that reads SPIFFE IDs on the PDP** — mod-303.
- **How SPIFFE identities appear in audit** — mod-308.

## Summary

- **SPIFFE** is the open workload-identity standard: `spiffe://<trust-domain>/<path>` as the stable identifier, X.509-SVID and JWT-SVID as the credentials, Workload API as the local fetch endpoint, Federation API as the cross-domain mechanism.
- **SPIRE** is the reference implementation: node attestors + workload attestors + SPIRE Server + SPIRE Agent.
- **Short-lived, attested credentials** — minutes-scale lifetime, no persistence to disk, provenance tied to the orchestrator's view of the workload — change the security story qualitatively compared to API keys or long-lived client secrets.
- **Integration with OAuth 2.1** — SPIFFE JWT-SVID as subject token in Token Exchange / RFC 7523 JWT Bearer; SPIFFE X.509-SVID as the mTLS credential in RFC 8705 token binding.
- **Federation** across trust domains uses published trust bundles; policies must pivot on federated vs. native IDs.
- **Operational discipline** — rotate the CA, rotate signing keys, keep registration entries in sync with lifecycle, treat SPIRE Server as PKI-grade infrastructure.

Chapter 8 moves to the regulatory assurance angle — mapping these primitives onto NIST SP 800-63-4 IAL / AAL / FAL ladders so that you can answer "is this agent's identity at the assurance level the regulator expects?"
