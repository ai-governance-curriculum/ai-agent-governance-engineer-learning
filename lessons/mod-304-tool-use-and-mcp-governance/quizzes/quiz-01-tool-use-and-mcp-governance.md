# Quiz 01 — Tool-Use and Model Context Protocol (MCP) Governance

**Format:** 11 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all nine chapters of mod-304.

---

## Question 1 — Why MCP deserves a module of its own in an agent-governance curriculum

An architect pushes back: "An MCP server is just another HTTP API; we should govern it exactly the way we already govern APIs." Chapter 1 teaches a sharper answer. Which statement best captures the governance-relevant difference?

- A. MCP is faster than REST, so the latency budget forces new controls. Everything else is unchanged.
- B. MCP standardises an enumerable tool/resource surface, an explicit client-side consent point for side-effect tools, and an authenticable server identity — three primitives that promote "which tools can our agents call" from an implementation detail to a durable governance artifact (registry entry, signed manifest, scope allow-list, consent receipt) that an inventory, a registry, and an approval workflow can consume. An approved API produces a one-time ticket; an approved MCP server produces a durable contract.
- C. Only remote MCP servers over HTTP need governance; stdio MCP servers that ship with desktop installers are on-box and therefore out of scope for the registry.
- D. MCP governance can be deferred until production — pre-production servers are a developer concern, not a governance one.

## Question 2 — Governance decision points above the MCP Authorization protocol

A new MCP server's Protected Resource Metadata (step 4 of the chapter 2 trace) returns `authorization_servers: ["https://auth.badvendor.com"]`. The client library is happy to follow that URL and run Dynamic Client Registration against it; the resulting access token verifies correctly against the server's JWKS. The engineer on call says "the protocol executed flawlessly — the call should proceed." Which governance position from chapter 2 applies?

- A. The flow is clean on the wire, so the gateway must allow the call; any policy objection belongs in a later review.
- B. The PRM is the authoritative list of acceptable authorization servers — the spec says any AS the server advertises is acceptable.
- C. Decision point **D2** (authoritative AS list) applies: only authorization servers on the enterprise-approved list may issue tokens for our agents. The client refuses to follow a PRM to a third-party AS even though the protocol permits it; the governance decisions are orthogonal to the protocol and MUST reject the call if we have done our job. The registry entry freezes the trust anchor at approval time, not at PRM-fetch time.
- D. The right fix is to add `https://auth.badvendor.com` to the registry entry in real time so the gateway admits the call.

## Question 3 — Registry entry field semantics

Review this fragment of a chapter-3 registry entry:

```yaml
server_id: billing-mcp-stripe
risk_tier: 2
scopes:
  - name: invoices:read
    required_tier: 3
  - name: refunds:write
    required_tier: 1
    step_up_required: true
authoritative_authorization_servers:
  - https://as.corp.example.com
approval_record:
  approved_at: "2026-11-15T09:30:00Z"
  expires_at:  "2027-05-15T09:30:00Z"
```

Which claim about this entry matches chapter 3?

- A. Because the server is tier 2, every scope is also tier 2 — the gateway reads server-level tier when deciding step-up.
- B. The gateway reads **scope-level** `required_tier`, not server-level. `refunds:write` is tier 1 (even though the server is tier 2) and therefore triggers step-up; the six-month `expires_at` is a hard deny deadline rather than a soft reminder; and the `authoritative_authorization_servers` list is the authoritative trust anchor — if the PRM later advertises a new AS, the gateway rejects until the registry is updated and re-approved.
- C. Scope-level tier is cosmetic — the `approved_at` field is what matters for reclamation.
- D. `authoritative_authorization_servers` is informational — the live PRM wins at runtime.

## Question 4 — Classifying a scope delta

The billing MCP was previously approved with `{list_invoices, create_invoice}`. Between hourly manifest-diff runs the gateway observes that `tools/list` now also returns `issue_refund`. No OAuth scope definition changed; the data domain `customer_financials` the new tool touches was already approved for the server. Which chapter 4 delta classification fits, and what happens in the gateway in the meantime?

- A. Class A (new tool on an existing server). The registry entry's `tool_manifest_ref.digest` has changed, so the entry re-enters the chapter-3 approval workflow at the schema-review stage; the gateway continues to deny calls to `issue_refund` until the new approval lands and a new signed bundle is published.
- B. Class C (new data domain reached) — the new tool touches `customer_financials`, so a data-domain owner re-review is the only required path.
- C. No delta — the data domain was already approved, so the new tool is auto-approved under the existing receipt.
- D. Class B (new scope on an existing tool) — a new tool and a new scope are the same thing.

## Question 5 — Out-of-band owner acknowledgement discipline

A product manager proposes: "For tier-1 and tier-2 scope approvals, capture the Data Protection Officer's ack with a click on an approval page; we'll save the click to our approval database." Which objection does chapter 4 raise most directly?

- A. A UI click is fine; the click record is the receipt.
- B. A click in a UI is not a durable acknowledgement — at tier ≤ 2 the acknowledgement MUST be captured as a signed artifact (signed JWT emailed to the approver, S/MIME-signed email, or HSM-backed Slack webhook signature) that cryptographically binds the approver's identity to the **specific registry entry digest** being approved. The database write is forgeable by the agent system; the signed OOB ack is not.
- C. The objection is about latency — clicks are too slow — rather than about forgeability.
- D. Clicks are acceptable up to tier-1; only tier-0 requires a signed artifact.

## Question 6 — Which chapter-5 invariant a failure violates

An underwriting agent presents a token at the gateway. Its `aud` is `["billing-mcp-stripe", "crm-mcp", "docs-mcp"]` and the target of this specific call is `billing-mcp-stripe`. Both `crm-mcp` and `docs-mcp` are in the enterprise's approved resource set for *other* fleets but not for underwriting. Which invariant does the broad `aud` violate, and what does the gateway do?

- A. Invariant 2 (scope exchange rules on delegation) — the call is denied because the token lacks an `act` chain.
- B. Invariant 1 (token audience narrowing per MCP server). Although `billing-mcp-stripe` is in `aud`, the extra identifiers `crm-mcp` and `docs-mcp` lie outside the set approved for this fleet, so the gateway denies with reason `aud_too_broad`. The ideal state is one token per MCP server per fleet, not one master token the agent re-uses across servers.
- C. Invariant 4 (mandatory signing) — the extra audiences indicate the manifest is unsigned.
- D. No invariant is violated — the target `billing-mcp-stripe` appears in `aud`, so the call proceeds.

## Question 7 — Caching the PDP decision between calls

An engineer proposes: "To cut latency, the gateway will cache a successful PDP allow for 60 seconds per `(user, agent, tool_name)` tuple and skip re-evaluation on subsequent calls that match." Chapter 5 names this proposal explicitly. Which answer best captures the chapter's position?

- A. Caching for 60 seconds is fine — the PDP is expensive and the call shape is the same.
- B. Invariant 5 — **Fresh authorization check per tool call** — forbids session-level allow caches. The composite principal input to the PDP includes `purpose`, `arguments_digest`, and the `chain` with per-hop `act`; caching on `(user, agent, tool_name)` erases exactly the fields that distinguish a benign call from a dangerous one. The conformance harness asserts `PDP call count == gateway call count` for this reason. Caches may optimise sub-components (JWKS, policy bundles) but not the decision itself.
- C. Caching the allow is allowed; caching the deny is forbidden.
- D. Only tier-1 calls skip the cache; tier-2 and below may cache for up to 300 seconds.

## Question 8 — Supply-chain discipline and canonicalisation

A supply-chain reviewer notes that the gateway sometimes flags `manifest_divergence` on the billing MCP after a routine server restart, even though the tool list is semantically unchanged. Investigation shows dev and prod use different JSON serialisers — dev sorts keys alphabetically in Python; prod uses the server's native object order; both produce different SHA-256 digests over the same `tools/list` semantic content. Which chapter-6 position applies?

- A. Accept the false positives — periodic divergence noise is unavoidable.
- B. Replace SHA-256 with a weaker hash so collisions mask small reorderings.
- C. Pin the whole pipeline to a single canonicalisation standard — [RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785) or equivalent — across every stage (CI signer, gateway verifier, change-detection daemon). Two systems with different canonicalisers will compute different digests for the same input; that's a pipeline bug, not a signal. The anti-pattern "we canonicalise JSON by sorting keys in Python" is called out explicitly.
- D. Disable the change-detection daemon between restarts to suppress the noise.

## Question 9 — A2A revocation across tenants

Alice's human session in tenant A is revoked at `T=0` (laptop stolen; immediate offboarding). At `T=0` a specialist agent in tenant B is in the middle of a long-running task delegated from tenant A's orchestrator two minutes earlier; its access token for `billing-mcp-stripe` has 55 minutes left. Under chapter 7, what does the governance plane do at `T=0.5s`?

- A. Nothing — the specialist's token is valid until `exp`; revocation only prevents new token mint.
- B. Tenant A emits a CAEP [session-revoked](https://openid.net/specs/openid-caep-specification-1_0.html) Security Event Token to tenant B's AS (a trust-registered consumer). Tenant B's AS updates its revocation table: every active token whose `sub == alice@example.com` and `upstream_iss == tenant A's AS` is marked revoked. Each gateway consults the revocation table on every call per the one-second SLO from mod-303 chapter 8. The specialist's next tool call is denied with reason `session_revoked` within that window, even though the token's `exp` is 55 minutes away.
- C. Tenant B must be manually paged to kill the token; cross-tenant CAEP is not a thing.
- D. The specialist's token is replaced in place by a re-issue — the AS updates the existing JWT.

## Question 10 — Interpreting SDK-rubric scores

A product team proposes adopting a new agent SDK. The rubric-score roll-up is 17/30 across the ten dimensions in chapter 8, with a single `0` on dimension 3 (scope narrowing on delegation / sub-agent) because the SDK propagates the parent's full token to any spawned sub-agent. Which chapter-8 reading matches?

- A. 17/30 is below the ≥ 20 full-adopt threshold, and a `0` on a load-bearing invariant (dimension 3 supports chapter 5 invariant 2 and the chapter-7 A2A chain) is specifically the "any single 0 at tier 1" branch — adopt only if a named gateway-level shim mints a narrower token via RFC 8693 for every sub-agent spawn and the shim's owner, implementation, and test are documented; otherwise the risk-exception process in mod-312 applies with an explicit expiration. Score against current GA docs, not roadmap.
- B. 17/30 is below 20, so refuse adoption outright regardless of the shim story.
- C. A single 0 is tolerable because the other nine dimensions average 1.9.
- D. Dimension 3 is secondary — the SDK's permission mode on dimension 1 is the real control.

## Question 11 — Build-vs-buy for the runtime gateway

A procurement team argues that the organisation should buy a Category 1 tool-call broker (Arcade.dev or Composio) to replace the in-house gateway entirely. Chapter 9 names a specific reason this is the wrong direction for the runtime gateway (while correctly recommending "buy" for other parts of the stack). Which best captures the argument?

- A. The in-house gateway is cheaper on infrastructure, so always build.
- B. The chapter-5 invariants are tightly coupled to the organisation's policy evolution — scope allow-list, PDP input shape, obligation grammar, incident-mode toggles. A Category 1 broker updates on vendor time and will drift from the contract; it also sits on the runtime path, so breach is a gateway-bypass across every agent using it, and lock-in on the runtime surface is harder to reverse than on the inventory surface. The chapter's "build what you could buy; buy what you should build" anti-pattern names the gateway as the canonical build-in-house decision, while recommending "buy" for the AI use-case registry (Category 4) and selective "buy" for specific tool integrations (Category 1) and MCP hosting (Category 2).
- C. All four categories should be built in-house for consistency.
- D. Arcade.dev and Composio are banned by the EU AI Act, so the decision is regulatory rather than governance.

---

## Answer key

1. **B.** Chapter 01 "Why MCP changes the governance surface" and "The three governance primitives MCP exposes" state this explicitly: enumerable tool/resource surfaces, client-side consent interposition, and authenticable server identity are the three primitives that turn "which tools can our agents call" into a durable governance artifact. The anti-pattern list explicitly refuses "we'll approve MCP servers the same way we approve APIs" (one-time ticket vs durable contract) and "local stdio MCP servers don't need governance" (transport is a distraction).

2. **C.** Chapter 02's ten-decision-point table names **D2 (authoritative AS list)** as the governance position that overrides what the PRM advertises: only enterprise-approved ASs are acceptable; the client refuses to follow a PRM to a third-party AS. The chapter's "A worked failure-mode walk — Failure A" is exactly this scenario, and the "Governance decision points above the protocol" opener emphasises that every decision in the table is orthogonal to the protocol — the protocol can execute flawlessly and governance MUST still reject the call.

3. **B.** Chapter 03 "The registry object schema" calls out that the `refunds:write` scope has `required_tier: 1` even on a tier-2 server, that the **gateway reads scope-level tier** when deciding step-up, that `approval_record.expires_at` is a hard deny deadline (reclamation workflow, chapter 4), and that `authoritative_authorization_servers` is the authoritative trust anchor — if the PRM later advertises a new AS, the gateway rejects until the registry is updated.

4. **A.** Chapter 04 "Delta class A — new tool on an existing server" is exactly this case: the manifest digest has changed, the entry re-enters the chapter-3 workflow at stage 2 (automated schema review), and the gateway continues to deny calls to the new tool until a fresh signed bundle lands. Class C is reserved for the heavier "existing surface silently reaches a new data domain" case; Class B is a new OAuth scope on an existing tool.

5. **B.** Chapter 04 "Out-of-band owner acknowledgement" is explicit: a click in a UI is not a durable acknowledgement; at tier ≤ 2 the ack must be a signed JWT emailed-and-returned, S/MIME-signed email, or HSM-backed Slack webhook signature; and the cryptographic binding is to the **specific registry entry version/digest** being approved, not to "the current state of the registry" in the abstract.

6. **B.** Chapter 05 Invariant 1 ("Token audience narrowing per MCP server") states the rule: every access token for MCP server S must have `aud` containing S *and no identifier outside the set approved for this fleet*. The gateway's pseudocode has an explicit `aud_too_broad` branch that fires when extra identifiers lie outside `registry.approved_resources_for(fleet_id)`. The refuted anti-pattern is "one master token per fleet that works against all MCP servers" (classic confused deputy).

7. **B.** Chapter 05 Invariant 5 ("Fresh authorization check per tool call") is explicit: no session-level cached allow. The PDP input carries `purpose`, `arguments_digest`, and the `act`-nested `chain` — exactly the fields a `(user, agent, tool_name)` cache would erase. The conformance-fixture table lists "PDP is invoked on every call (no caching) — call count to PDP == call count to gateway" as the load-test oracle. The refuted anti-pattern "Allow once per session" names this failure mode directly.

8. **C.** Chapter 06 "Change-detection on manifest updates" states: "Canonicalisation matters. Two JSON documents that differ only in key order should produce the same digest. Use [JSON Canonicalization Scheme (RFC 8785)](https://www.rfc-editor.org/rfc/rfc8785) or an equivalent consistent serialiser." The anti-pattern list explicitly names "We canonicalise JSON by sorting keys in Python" as the failure mode: if dev and prod use different canonicalisers, two systems will compute different digests for the same input — pin the whole pipeline to one standard.

9. **B.** Chapter 07 "Revocation across A2A boundaries" states it precisely: tenant A emits a CAEP session-revoked SET to tenant B's AS (trust-registered consumer); tenant B's AS updates its revocation table to mark every token whose `sub == alice@example.com` AND `upstream_iss == tenant A's AS` revoked; each gateway consults the revocation table on every call per mod-303 chapter 8's one-second SLO. The refuted anti-pattern "Revocation at mint time only" names the opposite as the wrong default.

10. **A.** Chapter 08 "Interpreting scores" lists three decisions: ≥ 20 with no 0s → full adopt; 10–19 or any single 0 at tier 1 → adopt with named gateway-level shim; < 10 or multiple 0s on load-bearing invariants → refuse. Dimension 3 (scope narrowing on delegation / sub-agent) supports chapter 5 invariant 2 and the chapter-7 A2A chain — a load-bearing invariant. The shim pattern described in dimension 3 is exactly "mint a narrower token via the enterprise AS (RFC 8693) and inject it into the sub-agent's context". The chapter's "Rubber-stamp shims" anti-pattern requires a named owner, implementation, and test.

11. **B.** Chapter 09 "Build-vs-buy decision axes" and the "A worked decision — hypothetical" section are explicit: the gateway + registry service + supply-chain pipeline + A2A trust registry are almost certainly built in-house; the AI use-case registry (Category 4) is bought; Category 1 and Category 2 are bought selectively. The anti-pattern "Build what you could buy; buy what you should build" names the chapter-5 invariants' tight coupling to policy evolution as the reason an external gateway drifts, and blast-radius-on-vendor-compromise (axis 2) is higher for runtime-path vendors than for inventory-layer vendors.
