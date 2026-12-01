# The MCP tool-call authorization contract

> **This chapter answers:** when a single MCP tool call travels from an agent through the enterprise gateway to a server, which invariants MUST hold for the call to proceed, how do those invariants map to concrete gateway-side checks that are independent of the agent SDK and the MCP server implementation, and what does each invariant turn into when the platform engineer's conformance harness runs against the gateway?

## What the contract is

The MCP spec, the OAuth 2.1 floor from [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents/), the authorization model choices from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents/), and the registry + receipts from [chapters 3](03-enterprise-mcp-server-registry.md) and [4](04-tool-scope-approval-and-consent-receipts.md) all come together at exactly one place: the moment a specific tool call lands on the gateway. The contract in this chapter is the set of invariants that must evaluate `true` for the call to proceed.

Three properties of the contract matter structurally.

- **SDK-independent.** No agent SDK's permission layer is the control surface. SDK permission modes ([chapter 8](08-agent-sdk-governance-rubric.md)) are defence in depth; the gateway is the authority.
- **Per-call.** No session-scoped allow caches, no "we checked this call last minute so skip". Every call runs the full invariant set — the PDP from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents/) is cheap enough and cached intelligently; incorrect answers are expensive.
- **Deny by default.** The absence of an explicit allow is a deny. Unknown tools, unknown schemas, unknown servers, unparseable tokens — all deny.

This role authors the contract. [`agent-platform-engineer`](../../CURRICULUM.md) implements the gateway that enforces it. The contract is the handoff.

## The seven invariants

Each invariant below has four parts: a one-sentence statement, the normative source, the specific gateway-side check, and at least one concrete anti-pattern it refutes.

### Invariant 1 — Token audience narrowing per MCP server

**Statement.** Every access token presented at the gateway for MCP server S must have `aud` containing S and no identifier outside the set approved for this fleet. No token is "for MCP in general"; every token is for one MCP server.

**Normative source.** [RFC 8707 Resource Indicators](https://www.rfc-editor.org/rfc/rfc8707) at issuance; [RFC 9068 §4](https://www.rfc-editor.org/rfc/rfc9068) at verification.

**Gateway-side check.**

```python
# pseudocode — runs on every tool call
claims = jwt.decode_and_verify(token, trusted_jwks[iss])
if server_id not in claims["aud"]:
    deny(reason="aud_mismatch", detail={"token_aud": claims["aud"], "target": server_id})

broad_aud = [a for a in claims["aud"] if a not in registry.approved_resources_for(fleet_id)]
if broad_aud:
    deny(reason="aud_too_broad", detail={"extra": broad_aud})
```

**Anti-pattern this refutes.** "One master token per fleet that works against all MCP servers" — the classic confused-deputy setup where a token for the low-risk doc-search server is replayed against the high-risk billing server.

### Invariant 2 — Scope exchange rules on delegation

**Statement.** When the caller is a downstream agent in a chain (agent A → agent B → MCP server), the token presented at the gateway MUST have been minted via [RFC 8693 token exchange](https://www.rfc-editor.org/rfc/rfc8693), with `aud = {MCP server}` and `scope ⊆ upstream_scope ∩ required_scope_for_tool`. Narrowing is monotonic.

**Normative source.** [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693); [mod-302 chapter 3](../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md).

**Gateway-side check.** The `act` chain in the token claims must terminate at the agent actually calling, and each link's scope must be a strict subset of the previous. The AS enforces this at mint time; the gateway re-verifies.

Example token-exchange request:

```http
POST /oauth/token HTTP/1.1
Host: as.corp.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&resource=https://billing-mcp.stripe.example.com
&audience=https://billing-mcp.stripe.example.com
&scope=invoices:read
&subject_token=<upstream_token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<agent_B_identity_token>
&actor_token_type=urn:ietf:params:oauth:token-type:access_token
```

Example minted claims:

```json
{
  "iss": "https://as.corp.example.com",
  "sub": "alice@example.com",
  "act": {
    "sub": "orchestrator-agent-prod-7a9f",
    "act": {"sub": "underwriting-agent-prod-04d"}
  },
  "aud": "https://billing-mcp.stripe.example.com",
  "scope": "invoices:read",
  "iat": 1731672000,
  "exp": 1731675600
}
```

**Anti-pattern this refutes.** "Pass the upstream token straight through" — the delegated agent ends up with the human's full authorization envelope rather than a narrowed capability. See [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) for the delegation grammar.

### Invariant 3 — Deny-by-default on unknown tool schemas

**Statement.** The gateway consults the signed tool manifest from the registry ([chapter 3](03-enterprise-mcp-server-registry.md)) for the target server. If the invoked tool name is not in the manifest, DENY. If the tool arguments fail JSON-schema validation against the manifest-declared input schema, DENY. Starting from the 2025-06-18 revision, when the tool declares an output schema, the gateway also validates the response and DENIES on mismatch before returning the result to the agent.

**Normative source.** MCP specification (`tools/list` input/output schemas); JSON Schema 2020-12.

**Gateway-side check.**

```python
manifest = registry.signed_manifest(server_id)      # loaded from signed bundle
if not manifest.verify_signature():
    disable_server(server_id, reason="signature_invalid")

tool = manifest.tool_by_name(tool_name)
if tool is None:
    deny(reason="unknown_tool", detail={"server_id": server_id, "tool": tool_name})

errs = jsonschema.validate(arguments, tool.input_schema)
if errs:
    deny(reason="argument_schema_violation", detail=errs)

# proceed with the call; on response:
if tool.output_schema is not None:
    out_errs = jsonschema.validate(response, tool.output_schema)
    if out_errs:
        drop_response_and_alert(reason="output_schema_violation", detail=out_errs)
```

**Anti-pattern this refutes.** "The server advertises new tools between refreshes and we trust it to know what it's doing." The signed manifest, not the live `tools/list`, is the truth.

### Invariant 4 — Mandatory signing of tool definitions

**Statement.** The `tool_manifest_ref` in the registry points to a canonicalised, signed artifact (Sigstore/cosign over the JSON). On every manifest refresh the gateway re-verifies the signature against the registered signer identity. Signature failure disables the server for all calls until the manifest is re-approved.

**Normative source.** [Sigstore / cosign](https://docs.sigstore.dev/); [in-toto Attestation Framework](https://in-toto.io/); [chapter 6](06-tool-supply-chain-governance-sp-800-204d.md) details the broader supply-chain context.

**Gateway-side check.** On startup and on scheduled refresh:

```bash
cosign verify-blob \
  --certificate-identity "spiffe://corp.example.com/release-bot" \
  --certificate-oidc-issuer "https://as.corp.example.com" \
  --bundle billing-mcp-stripe-tools.json.sig \
  billing-mcp-stripe-tools.json
```

If verification succeeds, the manifest digest is compared against the registry's declared digest; a divergence disables the server pending re-approval. If the latest canonicalised `tools/list` response differs from the signed manifest, the live state has drifted and the server is disabled until the registry entry absorbs the change ([chapter 4](04-tool-scope-approval-and-consent-receipts.md) Class A delta).

**Anti-pattern this refutes.** "The vendor tells us when their manifest changes." Vendors forget or are compromised. Signatures and digest diffing catch both.

### Invariant 5 — Fresh authorization check per tool call

**Statement.** The gateway evaluates the PDP ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents/)) on every call with the composite principal `{user, agent, session, chain, purpose}` and the resource `{server_id, tool_name, arguments_digest}`. No session-level cached allow.

**Normative source.** [mod-303 chapter 2](../mod-303-authorization-and-policy-as-code-for-agents/02-pdp-pep-split-for-the-agent-plane.md) PDP/PEP split; [NIST SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf).

**Gateway-side check.** The gateway is a PEP; the PDP decision input looks like:

```json
{
  "principal": {
    "user": {"sub": "alice@example.com", "roles": ["underwriter"], "tier": 2},
    "agent": {"name": "underwriting-agent", "version": "v2.4.1", "fleet_id": "underwriting-prod", "tier": 2},
    "session": {"acr": "urn:myorg:mfa:webauthn", "auth_time": 1731671700, "step_up_fresh": true},
    "chain": [
      {"sub": "alice@example.com"},
      {"sub": "orchestrator-agent-prod-7a9f"},
      {"sub": "underwriting-agent-prod-04d"}
    ],
    "purpose": "urn:example:rar:tool_call:issue_refund_for_dispute"
  },
  "action": "mcp:invoke",
  "resource": {
    "server_id": "billing-mcp-stripe",
    "tool_name": "issue_refund",
    "arguments_digest": "sha256:9d7a...",
    "scope": "refunds:write"
  },
  "context": {
    "incident_mode": false,
    "tenant": "prod-us-east",
    "now": 1731672300
  }
}
```

The PDP response carries `allow: true|false`, `obligations: [...]`, `advice: [...]`. The gateway honours obligations (Invariant 6) before the call proceeds.

**Anti-pattern this refutes.** "Once we've allowed the first call this session, further calls to the same tool are automatic." Session caching erases purpose, chain, and tier; it defeats the entire premise of the chain-aware policies in [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md).

### Invariant 6 — Obligation evaluation before the call proceeds

**Statement.** When the PDP returns `allow: true` plus obligations (`step_up_required`, `human_in_the_loop`, `record_to_audit_bucket`, `rate_limit`), the gateway MUST satisfy the obligations before the call proceeds, or deny.

**Normative source.** Obligation grammar from [mod-303 chapter 2](../mod-303-authorization-and-policy-as-code-for-agents/02-pdp-pep-split-for-the-agent-plane.md).

**Gateway-side check.** Each obligation type has a specific handler:

- `step_up_required` — gateway returns HTTP 401 with [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470) challenge; agent / orchestrator re-authenticates; gateway re-evaluates.
- `human_in_the_loop` — gateway opens an approval request to the human via the HITL plane (mod-306); waits for signed approval; proceeds.
- `record_to_audit_bucket` — gateway writes an extra audit event to the designated bucket before proceeding (mod-308).
- `rate_limit` — gateway asserts the per-principal-per-tool budget is not exhausted.

**Anti-pattern this refutes.** "The PDP said allow, so the call proceeds immediately." Obligations are preconditions, not suggestions.

### Invariant 7 — Receipt emission on every call

**Statement.** Every allowed and denied call emits an action receipt to the audit plane ([mod-308](../mod-308-audit-attribution-and-action-receipts)). The action receipt references (i) the consent receipt from the approval that authorised this scope ([chapter 4](04-tool-scope-approval-and-consent-receipts.md)), (ii) the token `jti`, (iii) the full `act` chain, (iv) the arguments and (where present) response digests, (v) the PDP decision ID, (vi) any obligation satisfaction evidence.

**Normative source.** Action receipt schema is defined in [mod-308](../mod-308-audit-attribution-and-action-receipts); OpenTelemetry-GenAI event conventions.

**Gateway-side check.** The receipt-emission call is in the gateway's commit path — writing the receipt is part of the transaction, not an after-thought. If the audit sink is unavailable, the gateway's degraded-mode policy decides (fail-closed for tier 1/2; fail-open-with-queue for tier 3+).

Example action receipt:

```json
{
  "receipt_id": "ar-2026-11-15T09:30:00Z-01",
  "pdp_decision_id": "pdp-74c2...",
  "consent_receipt_id": "cr-7421-refunds-write",
  "fleet_id": "underwriting-prod",
  "server_id": "billing-mcp-stripe",
  "tool_name": "issue_refund",
  "scope": "refunds:write",
  "token_jti": "9d7a-...",
  "chain": ["alice@example.com", "orchestrator-agent-prod-7a9f", "underwriting-agent-prod-04d"],
  "purpose": "urn:example:rar:tool_call:issue_refund_for_dispute",
  "arguments_digest": "sha256:9d7a...",
  "response_digest": "sha256:a38f...",
  "decision": "allow",
  "obligations_satisfied": ["step_up_required@acr=webauthn, at=1731671700"],
  "issued_at": 1731672301
}
```

**Anti-pattern this refutes.** "We log tool calls to the service log and call it audit." Service logs are rotated, sampled, and queryable only by SRE. Receipts are immutable, tamper-evident, and queryable by compliance.

## The contract as a test oracle

Every invariant turns into one or more conformance fixtures the platform engineer's harness runs on every gateway change.

| Invariant | Test oracle | Must-pass fixture (one representative) |
|---|---|---|
| I1 | Token with `aud=["crm-mcp"]` MUST be denied when calling `billing-mcp` | HTTP 403; reason = `aud_mismatch`; receipt emitted with decision=deny |
| I2 | Chained call with non-narrowed scope MUST be denied | AS refuses token-exchange; gateway separately denies if an unexchanged token is presented |
| I3a | Call to an un-approved tool name MUST be denied | HTTP 403; reason = `unknown_tool` |
| I3b | Call whose arguments fail input-schema validation MUST be denied | HTTP 400; reason = `argument_schema_violation` |
| I3c | Response that fails output-schema validation MUST not reach the agent | gateway drops response; alert fires |
| I4 | Manifest whose signature does not verify MUST disable the server for all calls | all calls return 503; reason = `manifest_signature_invalid` |
| I5 | PDP is invoked on every call (no caching) | load-test: call count to PDP == call count to gateway |
| I6a | `step_up_required` obligation MUST return 401 with [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470) challenge | HTTP 401; `insufficient_user_authentication` + required `acr_values` |
| I6b | `human_in_the_loop` obligation MUST pause the call until approval returns | fixture asserts call does not reach server until HITL approval |
| I7 | Every allow and every deny MUST emit an action receipt | receipt count = decision count; fail if any missing |

Hand this table to the platform engineer at the same time you hand them the registry schema. Their harness is the mechanical validation of your contract; your contract is the semantic ground truth for their harness.

## Example end-to-end evaluation

The underwriting agent, chain `alice → orchestrator-agent → underwriting-agent`, attempts to invoke `issue_refund` on `billing-mcp-stripe` with arguments `{invoice_id: "in_01HV", amount_cents: 12000}`. The gateway receives:

```http
POST /mcp/billing-mcp-stripe HTTP/1.1
Host: gateway.corp.example.com
Authorization: Bearer <JWT with aud=billing-mcp-stripe, scope=refunds:write, act=...>
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "tools/call",
  "params": {
    "name": "issue_refund",
    "arguments": {"invoice_id": "in_01HV", "amount_cents": 12000}
  }
}
```

The gateway runs the invariants in order:

1. **I1** — `aud` includes `billing-mcp-stripe` and nothing else outside the approved resource set. Pass.
2. **I2** — `act` chain depth is 3 (alice → orchestrator → underwriting-agent). Token was minted via token exchange at each hop with scope narrowing confirmed by the AS; the gateway accepts.
3. **I3** — `issue_refund` is in the signed manifest; arguments validate against the input schema; the server's forthcoming response will also be validated against the output schema. Pass.
4. **I4** — Manifest signature was verified at last refresh (within the refresh window). Pass.
5. **I5** — PDP is invoked with the full principal. Pass.
6. **I6** — PDP returns `allow: true`, `obligations: ["step_up_required@acr=webauthn,within=300"]`. The current session's `acr` is `webauthn` and `auth_time` is 300 seconds fresh. Obligation satisfied.
7. **I7** — Receipt is drafted with the pending outcome. Gateway proxies the JSON-RPC envelope to the server, waits for the response, validates I3c against the output schema, completes the receipt (`response_digest`, `latency_ms`), and emits.

If any invariant fails, the call does not proceed. The receipt records the denial.

## Anti-patterns

- **"Allow once per session."** Caches erase purpose, chain, and tier. Every call is a fresh PDP evaluation.
- **"Trusted server bypass."** No server is trusted enough to bypass the gateway. Trust is expressed by what's in the registry, not by routing around the enforcement surface.
- **"Deny only in prod."** Dev / staging gateways deny-default too, otherwise a scope approved only for prod leaks through staging. Mirror production discipline across environments.
- **"Tool arguments are freeform."** A tool with a `cmd: string` input is a shell — bound it or refuse the registry entry ([chapter 3](03-enterprise-mcp-server-registry.md)).
- **"The SDK validates schemas, the gateway doesn't need to."** The SDK may validate; the gateway MUST validate. These are independent defence-in-depth layers.
- **"Audit will catch it."** Audit is post-hoc. Prevention is per-call enforcement. Both matter; neither substitutes for the other.
- **"Obligations are advisory."** The PDP response with an unsatisfied obligation is a deny; treating it as an allow nullifies [mod-303 chapter 7](../mod-303-authorization-and-policy-as-code-for-agents/07-just-in-time-step-up-authentication.md).

## What this chapter does NOT cover

- *How the signed manifest is produced and verified end to end* — [chapter 6](06-tool-supply-chain-governance-sp-800-204d.md).
- *How the chain propagates through A2A boundaries* — [chapter 7](07-agent2agent-interaction-governance.md).
- *Which SDKs support the invariants out of the box and which need shims* — [chapter 8](08-agent-sdk-governance-rubric.md).
- *How the receipt turns into a reproduction bundle during an incident* — [mod-308](../mod-308-audit-attribution-and-action-receipts) and [mod-309](../mod-309-agent-incident-response).
- *How the step-up challenge surfaces to the user* — [mod-306](../mod-306-human-in-the-loop-and-delegation).

## Summary

- The tool-call contract is seven invariants the gateway MUST enforce: audience narrowing (I1), scope exchange on delegation (I2), unknown-schema deny (I3), manifest signing (I4), fresh PDP evaluation (I5), obligation evaluation (I6), and receipt emission (I7).
- The contract is SDK-independent, per-call, and deny-by-default.
- Every invariant has a specific gateway-side check and at least one conformance fixture; hand the fixture table to `agent-platform-engineer` with the contract.
- The gateway is the authority; the SDK permission layer is defence in depth.
- Obligations from the PDP are preconditions — step-up, HITL, extra audit — not advice.
- Every allow and every deny produces an immutable action receipt referencing the consent receipt from [chapter 4](04-tool-scope-approval-and-consent-receipts.md).

The next chapter asks what we need to know about the thing on the other end of the gateway — the MCP server binary and its tool manifest — before any of these invariants mean anything. Continue to [chapter 6](06-tool-supply-chain-governance-sp-800-204d.md).
