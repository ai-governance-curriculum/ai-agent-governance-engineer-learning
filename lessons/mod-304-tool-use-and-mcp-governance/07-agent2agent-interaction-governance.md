# Governing Agent2Agent (A2A) interactions

> **This chapter answers:** when one agent delegates a task to another agent — inside the same tenant or across organisational boundaries — how does the identity chain propagate, how do two tenants validate each other's trust anchors, how do we revoke a human session across every downstream tenant with outstanding delegated work, and how does an auditor reconstruct the full provenance of a task that was handled by three agents in two companies?

## Why A2A multiplies the governance surface

The chapters so far have governed the **tool plane** — the gateway that sits between an agent and an MCP server. An MCP server is a passive surface: it exposes a tool, it is called, it returns a result. A2A introduces the **agent plane** — one agent sending a task to another agent, where the receiving agent is itself an active principal that will plan, call tools, maybe delegate again, maybe come back several minutes later with a final artifact.

Four properties of agent-to-agent delegation make it harder than tool-to-tool.

1. **The receiver is a planner.** Calling a tool is a single bounded operation; delegating a task is a request for an open-ended behaviour. The receiving agent decides which tools to call and in what order. Governance must constrain the receiver without being able to predict what the receiver will do.
2. **The receiver is often in a different trust domain.** Cross-team, cross-tenant, cross-organisation delegation is common even in the first wave of enterprise agents. The receiving domain's authorization server, policy engine, and audit plane are not the sender's.
3. **The receiver may delegate again.** Agent A delegates to agent B, which delegates to agent C. Delegation chains accumulate authority if not explicitly narrowed at each hop — this is the A2A analogue of the [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) delegation grammar for tools, but one level more complex.
4. **Latency is open-ended.** An A2A task can take seconds, minutes, or hours. The authorization that was valid when the task was handed off may not be valid when the receiving agent reaches for its next tool call.

The [Agent2Agent (A2A) protocol](https://a2aproject.github.io/A2A/) — originated at Google in 2025 and maintained as an open specification under the [Linux Foundation A2A project](https://a2aproject.github.io/A2A/) — gives a standardised shape for this delegation. Core objects: **AgentCard** (the capability descriptor served at `/.well-known/agent.json`, including `securitySchemes` and `url`), **Task** (the unit of delegated work, with lifecycle), **Message** (user / agent / artifact exchange within a task), **Artifact** (structured outputs). Transport is HTTPS with JSON-RPC 2.0 (optionally streaming via Server-Sent Events). Authorization layers on OAuth 2.1 compatible with the same [RFC 9728](https://datatracker.ietf.org/doc/rfc9728/) Protected Resource Metadata discovery used by MCP.
<!-- needs-research: confirm final A2A spec revision and exact AgentCard securitySchemes field conventions at time of module release -->

## Identity propagation on delegation

The invariant is the same as [chapter 5](05-mcp-tool-call-authorization-contract.md) invariant 2: every delegation hop MUST produce a new token via [RFC 8693 token exchange](https://www.rfc-editor.org/rfc/rfc8693), with `aud` narrowed to the receiving agent and scope ⊆ what the sender was itself holding ∩ what the task requires.

Three-hop example: a human calls an orchestrator agent in tenant A; the orchestrator delegates underwriting to a specialist agent in tenant B; the specialist calls back into a billing MCP server in tenant A.

Hop 1 token (human → orchestrator):

```json
{
  "iss": "https://as.corp.example.com",
  "sub": "alice@example.com",
  "aud": "https://orchestrator.corp.example.com",
  "scope": "task:create task:read",
  "iat": 1731672000,
  "exp": 1731675600,
  "jti": "t1-9d7a-..."
}
```

Hop 2 token (orchestrator → specialist in tenant B, obtained via token exchange at tenant B's AS, with tenant A as trust anchor):

```json
{
  "iss": "https://as.vendor.example.net",
  "sub": "alice@example.com",
  "act": {"sub": "orchestrator-agent-prod-7a9f@corp.example.com"},
  "aud": "https://specialist.vendor.example.net",
  "scope": "task:create task:read underwriting:score",
  "upstream_iss": "https://as.corp.example.com",
  "upstream_jti": "t1-9d7a-...",
  "iat": 1731672005,
  "exp": 1731675605,
  "jti": "t2-aa14-..."
}
```

Hop 3 token (specialist → billing-mcp in tenant A, obtained via another token exchange back into tenant A's AS):

```json
{
  "iss": "https://as.corp.example.com",
  "sub": "alice@example.com",
  "act": {
    "sub": "specialist-agent-vendor-ab@vendor.example.net",
    "act": {"sub": "orchestrator-agent-prod-7a9f@corp.example.com"}
  },
  "aud": "https://billing-mcp.stripe.example.com",
  "scope": "refunds:write",
  "upstream_iss": "https://as.vendor.example.net",
  "upstream_jti": "t2-aa14-...",
  "iat": 1731672010,
  "exp": 1731672310,
  "jti": "t3-bb25-..."
}
```

Four things to internalise about the chain:

- **`sub` stays the human** on every hop. The human is the principal; the agents are acting on their behalf and appear in `act`.
- **`act` is nested** such that `act[0]` is the agent currently calling and `act[n]` is the topmost agent in the chain. This is the [RFC 8693 §4.1](https://www.rfc-editor.org/rfc/rfc8693) convention.
- **Each hop records its upstream.** `upstream_iss` and `upstream_jti` (or an equivalent custom claim pair — the convention here is enterprise policy, not standard yet) let any verifier walk the chain backward through the audit plane.
- **Scopes narrow monotonically** across hops. Hop 2 has a superset of hop 1's scope because the specialist genuinely needs more permission than the orchestrator — but hop 3's scope is strictly narrower than hop 2's. Any hop whose scope is broader than the intersection of its upstream and its target's requirement fails Invariant 2.

The gateway in [chapter 5](05-mcp-tool-call-authorization-contract.md) verifies the final hop; the A2A broker in each tenant verifies hops within its scope.

## Trust-chain validation across tenants

Hops 1 → 2 and 2 → 3 in the example above cross tenant boundaries. Each crossing is a trust decision.

### Pattern A — federated trust

Each tenant's AS exposes its JWKS at a well-known URL and advertises its `iss`. Both tenants explicitly configure the other as a federated issuer in an inter-tenant trust registry.

- Tenant A's registry entry for tenant B: `iss = https://as.vendor.example.net`, `allowed_sub_prefix = vendor.example.net`, `jwks_uri = …/jwks.json`, `allowed_audiences_minted_for_corp = [orchestrator-task-api]`.
- Tenant B does the equivalent for tenant A.
- Each AS honours token-exchange requests whose `subject_token` is signed by the trusted peer's JWKS, within the scopes the peer is allowed to delegate.

This is the direct analogue of [SPIFFE federation](https://spiffe.io/docs/latest/architecture/federation/) applied to OAuth-based agent identity. SPIFFE's cross-trust-domain bundle exchange and the federated-trust pattern here are isomorphic: in both cases a trust-domain-level artifact (JWKS / SPIFFE trust bundle) is exchanged on an out-of-band path, and runtime verification uses that cached artifact to validate the peer.

```yaml
# inter-tenant trust registry entry — tenant A's view of tenant B
tenant_id: vendor.example.net
iss: https://as.vendor.example.net
jwks_uri: https://as.vendor.example.net/.well-known/jwks.json
jwks_cache_ttl_seconds: 3600
allowed_issuer_cert_sans: ["spiffe://vendor.example.net/as/*"]
allowed_scopes_from_this_tenant:
  - task:create
  - task:read
  - underwriting:score
allowed_audiences_minted_for_corp:
  - orchestrator-task-api
  - billing-mcp-stripe
prohibited_scopes_from_this_tenant:
  - "*:write"   # tenant B never permitted to write in our tenant via A2A
caep_endpoint: https://as.vendor.example.net/caep/transmit
caep_subscription_token_ref: vault/corp/tenant-b-caep-sub-token
mutual_trust_registry_id: corp.example.com   # tenant B's reciprocal entry
verified_contact: dpo@vendor.example.net
```

### Pattern B — brokered trust

Instead of pairwise federation, both tenants trust a third authorization server (a broker). The broker issues tokens that both tenants honour. Useful when the number of peers is large, less useful for a small handful of partners because it introduces a dependency on the broker's availability and security posture.

Pick federated when the partner graph is small and relationships are deliberate; pick brokered when a marketplace-of-agents dynamic emerges and pairwise trust registration does not scale.

## Revocation across A2A boundaries

A human session revoked in tenant A must stop tenant B's specialist from making further billing calls on behalf of that human, even if the specialist still holds valid tokens.

The mechanism is the same as [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) but extended across trust boundaries.

- Tenant A emits a CAEP [session-revoked](https://openid.net/specs/openid-caep-specification-1_0.html) Security Event Token ([RFC 8417](https://www.rfc-editor.org/rfc/rfc8417)) on its SSF transmitter.
- Tenant B's AS (as a trust-registered consumer) is subscribed to tenant A's transmitter and ingests the SET.
- Tenant B's AS updates its revocation table — every active token whose `sub == alice@example.com` AND `upstream_iss == tenant A's AS` is marked revoked.
- The gateway (both tenants') consults the revocation table on every call per [mod-303](../mod-303-authorization-and-policy-as-code-for-agents/) chapter 8's one-second SLO.

Representative SET event:

```json
{
  "iss": "https://as.corp.example.com",
  "jti": "evt-01",
  "iat": 1731673200,
  "aud": "https://as.vendor.example.net",
  "events": {
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked": {
      "subject": {
        "format": "email",
        "email": "alice@example.com"
      },
      "event_timestamp": 1731673199,
      "reason_admin": "user_offboarded"
    }
  }
}
```

A per-fleet scope-revoked event — "revoke the `refunds:write` scope for underwriting-prod across all tenants" — uses a custom event type under an enterprise URI; [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) covers the authoring of custom events.

## Auditable task receipts

Every A2A delegation produces a **task receipt** that mirrors the action receipt in [chapter 5](05-mcp-tool-call-authorization-contract.md) but at the delegation layer. The receipt's purpose is to let an auditor reconstruct who asked for what, who did what, and with what outcome, across tenants.

```json
{
  "receipt_id": "tr-2026-11-15T09:30:00Z-01",
  "task_id": "task-aa14",
  "delegating_agent": "orchestrator-agent-prod-7a9f@corp.example.com",
  "receiving_agent": "specialist-agent-vendor-ab@vendor.example.net",
  "requesting_principal": {
    "sub": "alice@example.com",
    "chain": ["alice@example.com", "orchestrator-agent-prod-7a9f@corp.example.com"]
  },
  "task_type": "urn:corp:example:task:underwrite_application",
  "scope": "underwriting:score",
  "purpose": "urn:corp:example:rar:tool_call:score_for_eligibility",
  "token_jti": "t2-aa14-...",
  "upstream_token_jti": "t1-9d7a-...",
  "issued_at": 1731672005,
  "accepted_at": 1731672006,
  "completed_at": 1731672180,
  "status": "completed",
  "artifacts": [
    {"artifact_id": "art-1", "digest": "sha256:...", "destination": "s3://evidence/task-aa14/art-1.json"}
  ],
  "sub_task_receipts": ["tr-2026-11-15T09:30:00Z-02"],
  "signatures": [
    {"signer": "as.corp.example.com", "sig": "..."},
    {"signer": "as.vendor.example.net", "sig": "..."}
  ]
}
```

Properties:

- **Signed by each AS that participated.** The receipt is a joint artifact; both tenants sign it so neither can later deny that the delegation happened.
- **Points back to upstream tokens.** The receipt is the hinge between the audit planes of the two tenants.
- **Links to sub-task receipts.** If the specialist agent in turn delegated further, the sub-task receipt IDs are enumerated. Walking the graph reconstructs the full tree.
- **References artifacts by digest.** The artifact payloads live in a storage bucket; the receipt pins the specific digest the receiving agent produced.

The [mod-308](../mod-308-audit-attribution-and-action-receipts) audit plane ingests both action receipts and task receipts; the combined stream is the complete provenance graph.

## Threats specific to A2A

Five threats this governance posture must defend against — each gets a column in the [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md) crosswalk.

### Identity spoofing

A rogue agent claims to be a trusted internal agent to the receiving tenant. Defence: tokens are signed by a trust-registered issuer only; the AgentCard's `url` must resolve to a host whose TLS certificate matches the registered identity; token `act[0]` must match the actor presenting the token at the agent-facing endpoint.

### Cascading failure

One compromised agent in the chain poisons every downstream. Defence: strict monotonic scope narrowing (Invariant 2 reapplied across A2A), per-hop PDP evaluation (Invariant 5), and incident-mode denial (`chapter 2 D9`) that disables outbound delegation to tier-1 tasks on signal.

### Delegation loop

A → B → A → ... If not detected, each loop iteration consumes resources and widens authority. Defence: the `act` chain carries the full depth; the AS at each hop enforces a maximum chain depth (e.g., 5) and rejects a token-exchange request whose `act` chain already contains the receiving agent.

### Replay across tenants

Token minted for tenant B's agent is replayed against tenant A's agent. Defence: audience narrowing (Invariant 1) is the primary control; combined with per-tenant `iss` pinning in the trust registry, the replay is trivially detectable.

### Stale authorization

A task runs for an hour; the authorization that was valid at hand-off is stale by the time the receiving agent calls its first tool. Defence: short-lived tokens with per-hop refresh at the specialist's AS; CAEP revocation propagation; a maximum task SLA after which the receiving agent must re-establish authorisation rather than proceed.

## The peer boundary

Where this role ends and the next begins:

- **This role** authors the trust-registry schema, the token-exchange discipline across hops, the task-receipt schema, the revocation propagation contract, and the maximum-chain-depth policy.
- **`agent-platform-engineer` (level 40)** implements the inter-tenant broker / federation plumbing, the shared trust-registry service, the CAEP transmitter/receiver fabric, and the receipt store.
- **`ai-risk-engineer` (level 25)** red-teams the specific chains — can they construct a payload that makes the specialist delegate back to a hostile agent? can they exploit the artifact format?
- Identity-platform team (parent organisation) runs the authorization servers themselves.

## Anti-patterns

- **Pass-through tokens across tenants.** Giving tenant B tenant A's original token is the simplest way to lose control over scope. Token exchange exists so the receiving tenant mints its own token with its own policy applied.
- **"We only trust within our tenant, A2A can wait."** Even same-tenant delegation needs the token exchange + task receipt discipline. Not doing it now means retrofitting it later after an incident.
- **No maximum chain depth.** Delegation cycles can go indefinitely; without a hard depth cap the chain can be weaponised into a resource-exhaustion attack.
- **Trust-on-first-use for peer tenants.** A new peer tenant requires an out-of-band trust-registration step with a verified contact. The runtime cannot bootstrap trust from the first TLS handshake.
- **Revocation at mint time only.** A token minted an hour ago is still valid an hour ago. Revocation propagation (CAEP) is what makes revocation take effect across the fleet including downstream.
- **Receipts in each tenant's private silo.** The joint receipt — signed by both tenants — is the artifact. Private per-tenant receipts without cross-reference let one tenant rewrite history unilaterally.

## What this chapter does NOT cover

- *The lower-level OAuth 2.1 primitives for agent delegation* — [mod-302 chapter 3](../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md) and [chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md).
- *The per-request PDP decision contract* — [mod-303 chapter 2](../mod-303-authorization-and-policy-as-code-for-agents/02-pdp-pep-split-for-the-agent-plane.md).
- *The audit-plane ingestion and reproduction-bundle construction* — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- *The human-in-the-loop UX for approving a delegation* — [mod-306](../mod-306-human-in-the-loop-and-delegation).
- *How to incident-respond to a cross-tenant breach* — [mod-309](../mod-309-agent-incident-response).

## Summary

- A2A extends MCP's governance surface to the agent plane: one agent delegating a task to another agent, often across tenants, with the receiving agent itself a planner that may delegate further.
- Identity propagation uses RFC 8693 token exchange per hop, with the `sub` fixed on the human, `act` nested backward through the chain, and scope narrowing monotonically.
- Trust between tenants is either federated (pairwise JWKS + trust-registry entries, directly analogous to [SPIFFE federation](https://spiffe.io/docs/latest/architecture/federation/)) or brokered (a shared third-party AS).
- Revocation propagates across trust boundaries via [CAEP](https://openid.net/specs/openid-caep-specification-1_0.html) over the Shared Signals Framework; the one-second SLO from [mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) applies.
- Task receipts are jointly signed by both tenants' ASs, pin the upstream token, and reference sub-task receipts and artifact digests — the reconstruction primitive for cross-tenant audit.
- Five A2A-specific threats — identity spoofing, cascading failure, delegation loop, replay across tenants, stale authorization — each map to a concrete defensive control.
- This role writes the trust-registry schema, task-receipt schema, and chain-depth policy; `agent-platform-engineer` implements the federation and the receipt store.

Companion exercise: [exercise 05](exercises/exercise-05-a2a-identity-propagation-and-trust-chain-drill.md) runs the three-hop scenario end to end and asks the student to produce the trust-registry entry, the token chain, the task receipts, and the revocation-propagation trace.

Continue to [chapter 8](08-agent-sdk-governance-rubric.md), where the invariants from chapters 5 and 7 become a scoring rubric against which any agent SDK can be evaluated for enterprise adoption.
