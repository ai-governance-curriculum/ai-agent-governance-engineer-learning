# exercise-06: SPIFFE SVID issuance and federation drill

**Estimated effort:** 2 hours

## Objective

Stand up the **SPIFFE identity design** for an agent fleet in Kubernetes, including the node attestor, the workload attestor, the SVID issuance policy, and a cross-trust-domain **federation drill** that demonstrates a peer organisation's agents can be trusted (and revoked) through published trust bundles alone.

## Prerequisites

- Chapter 07 — *SPIFFE SVIDs as the workload identity substrate*.
- [SPIFFE spec](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/).
- [SPIRE documentation](https://spiffe.io/docs/latest/spire-about/spire-concepts/).
- [SPIFFE Federation spec](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Federation.md).

## Problem statement

Your organisation runs a Kubernetes-hosted agent platform in two trust domains:

- **Primary trust domain** — `prod.example.com`, with SPIRE issuing SVIDs to all production workloads in the `prod-us-east-2` cluster.
- **Partner trust domain** — `partner.vendor.io`, run by a third-party AI-tool vendor whose MCP servers your agents will call federatedly.

Your agent fleet has:

- Three production agent workloads: `sales-agent`, `support-agent`, `release-agent`. Each runs under its own Kubernetes `ServiceAccount` in the `customer-ops` namespace with a specific container image.
- Each must receive an X.509-SVID for mTLS to in-mesh services and a JWT-SVID for RFC 8693 Token Exchange against the central authorization server.

## Requirements

Deliver two artifacts.

### Artifact 1 — `spiffe-design-prod-example-com.md`

Sections:

#### A. Trust-domain layout

- Full SPIFFE ID scheme for the three agents (`spiffe://prod.example.com/ns/customer-ops/sa/<name>`).
- JWKS and trust-bundle publishing URLs.
- SPIRE Server deployment topology (HA, backing store, CA rotation cadence).

#### B. Attestation policy

- **Node attestor** — which attestor (Kubernetes PSAT recommended; or AWS IID if applicable) and the registration selectors.
- **Workload attestors** — Kubernetes, with required selectors: service account, namespace, container image digest, pod labels.
- **Why each selector matters** — a short paragraph explaining what each selector defends against (a random pod cannot impersonate; a modified image cannot impersonate; a cross-namespace pod cannot impersonate).

#### C. SVID issuance policy

- X.509-SVID lifetime (minutes-scale, e.g., 15 min with rotation at 7.5 min).
- JWT-SVID lifetime (shorter — 5 min; fresh per audience).
- Audience allow-list per agent (which authorization servers / resource servers can be targets of the JWT-SVID `aud`).
- Rotation strategy for signing keys and root CA.

#### D. Integration with OAuth 2.1 token exchange

For `sales-agent`:

- Full example — the SPIFFE JWT-SVID shape (header + payload).
- The RFC 8693 token-exchange request to the AS presenting the JWT-SVID as `subject_token`.
- The resulting RFC 9068 access token with the agent-fingerprint claims (chapter 5) populated from the SPIFFE ID and selectors.

#### E. Lifecycle integration

- How is a new agent registration propagated (new ServiceAccount in `customer-ops` → new SPIRE registration entry → new SVIDs on first workload boot)?
- How is decommission propagated (SA deleted → SPIRE registration removed → outstanding SVIDs expire in minutes)?
- How does this interact with DCR Management Protocol deletion (chapter 2)?

#### F. Failure-mode review

For each of at least three realistic failure modes, state what breaks and how the design catches it:

- A developer `kubectl exec`-ing into a pod and attempting to steal credentials.
- An attacker deploying a malicious pod with the same ServiceAccount but a different image.
- A legitimate pod with a corrupted or expired trust bundle presenting an SVID.

### Artifact 2 — `spiffe-federation-drill.md`

A step-by-step drill showing federation with the partner trust domain. Sections:

#### A. Trust-bundle exchange

- The URL where your trust domain publishes its bundle.
- The URL where the partner publishes theirs.
- The TLS pinning / certificate posture required for each endpoint.
- Rotation cadence and the handling of overlap windows.

#### B. Federation policy

- Which partner SPIFFE IDs you accept.
- Which resources (MCP servers, APIs) the partner SVIDs are allowed to reach.
- The authorization pivot: how does your PDP (mod-303) distinguish native vs. federated identities?

#### C. End-to-end drill

Walk through one concrete scenario:

1. The partner organisation's agent `spiffe://partner.vendor.io/ns/analytics/sa/report-agent` wants to call your organisation's `https://mcp.example.com/catalog` MCP server.
2. The partner agent fetches its JWT-SVID from its SPIRE agent.
3. The partner agent presents the JWT-SVID to your AS via Token Exchange.
4. Your AS validates against the partner's federated trust bundle, confirms the partner's SPIFFE ID is in your federation allowlist, and issues a short-lived access token with `aud = https://mcp.example.com/catalog` and narrow scope.
5. The MCP server validates the access token and allows the specific operation.

Include the specific HTTP exchanges for each step with headers and payloads.

#### D. Revocation drill

- Scenario: the partner tells you a specific SPIFFE ID has been compromised.
- Action: how do you revoke access? (Options: remove from federation allowlist, add to PDP deny-list, revoke outstanding access tokens via RFC 7009.)
- Verification: how do you confirm the revocation took effect across all enforcement points?

## Acceptance criteria

- Artifact 1 §B names a specific node attestor and workload attestor with specific selectors per agent.
- SVID lifetimes are in the minutes range (consistent with chapter 7).
- Artifact 1 §D has a complete worked JWT-SVID and the resulting RFC 9068 access token with agent claims populated.
- Artifact 2 §C walks through all five steps with concrete HTTP requests / responses.
- Failure-mode review has at least three distinct scenarios, each with a specific defence named.
- Federation revocation drill names *every* enforcement point that must be updated.

## Stretch goals

- Stand up an actual SPIRE test environment (minikube + SPIRE Helm chart) and generate real X.509-SVID and JWT-SVID artifacts. Attach the actual files (redact as appropriate).
- Produce the **Rego policy** your PDP uses to pivot on native vs. federated SPIFFE IDs, with test cases.
- Design the **cross-cluster** variant (two production clusters in different regions, each with its own SPIRE Server, federated into one logical trust domain). What are the implications for CA rotation?
- Write the **operator runbook** for a compromised node attestor (if the node attestor is compromised, every SVID issued since that point is suspect — how do you handle it?).
