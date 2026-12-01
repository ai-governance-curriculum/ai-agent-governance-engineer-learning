# CAEP and the Shared Signals Framework — revocation playbooks

> **This chapter answers:** when an incident fires and the containment DAG from [chapter 4](04-containment-composition-and-dependencies.md) calls for revocation, how does a session, a scope, or a credential get *simultaneously* revoked at the identity provider, every PDP, every tool registry, every MCP server, and every running agent runtime — inside a one-second target so the compromised principal cannot slip one more action in before the write hits?

## Why sub-second propagation is the discipline

A long-lived JWT bearer token is a license to act until it expires. [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) deliberately makes revocation *optional* for the token itself; a bearer token with an hour of life is honoured for an hour unless the system revokes it out-of-band.

Agents are especially sensitive to this. A compromised customer-service agent can issue hundreds of tool calls in the 60 seconds between "SOC confirms compromise" and "token's natural expiry." A payment agent can issue one that matters inside 500 ms. The only safe target is **propagation measured in the low hundreds of milliseconds**, end-to-end — from the decision to revoke, through the identity provider, through every policy decision point, through every tool registry, to the point where the next request arrives at any downstream service and is refused.

This is the problem [OpenID Shared Signals Framework (SSF) and Continuous Access Evaluation Profile (CAEP)](https://openid.net/wg/sse/) address. They define a standard transport (SSF) and a standard event vocabulary (CAEP) for pushing authorisation changes between identity providers, relying parties, and policy engines in near-real-time. This module adopts them as the revocation substrate.

> This chapter builds on [mod-303 chapter 8 — CAEP and continuous access evaluation](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) which introduced CAEP as a policy-layer construct. Here the lens is incident response: the playbooks that fire during containment.

## The SSF / CAEP specification shape

The three primary documents, pinned per organisation:

- [**OpenID Shared Signals Framework (SSF) 1.0**](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) — the transmitter / receiver / stream model, SET (Security Event Token, [RFC 8417](https://www.rfc-editor.org/rfc/rfc8417)) envelope, delivery methods (push and poll), stream management API. <!-- needs-research: confirm SSF 1.0 final-publication status and the version adopted by major IdPs as of 2026-12; the specification moved from implementer's draft through final adoption and vendor conformance is uneven. -->
- [**OpenID Continuous Access Evaluation Profile (CAEP) 1.0**](https://openid.net/specs/openid-caep-1_0.html) — the specific SSF event shapes relevant to continuous access: `session-revoked`, `token-claims-change`, `credential-change`, `assurance-level-change`, `device-compliance-change`. <!-- needs-research: confirm CAEP 1.0 final and the current event catalog. The event list has stabilised but subject-type specifics are still evolving. -->
- [**OpenID RISC Profile**](https://openid.net/specs/openid-risc-profile-1_0.html) — Risk and Incident Sharing and Coordination, the broader event family CAEP sits alongside; relevant for agent-impersonation cases where account-level compromise must be shared. <!-- needs-research: confirm the current RISC profile revision. -->

### Transmitter / receiver / stream

SSF models each participant as either a **transmitter** (publishes signals) or a **receiver** (consumes signals), or both. A revocation playbook works by establishing streams:

- **Identity Provider (transmitter) → PDPs, Tool Registries, Agent Runtimes (receivers).** The IdP publishes `session-revoked`, `token-claims-change`, `credential-change` events. Downstream receivers consume and act.
- **Tool Registry (transmitter) → Agent Runtimes, PDPs (receivers).** When an MCP scope is frozen, the registry publishes a scope-change event; runtimes and PDPs consume and deny.
- **This role's incident-response tooling (transmitter) → every other receiver.** When containment fires and the revocation playbook executes, the tooling publishes the event directly rather than waiting for the IdP; the IdP consumes as a receiver and synchronises.

Every receiver must acknowledge; the transmitter retries on failure. The acknowledgement latency per receiver is the organisation's SLO.

### SET envelope

Every CAEP event rides on an SET ([RFC 8417](https://www.rfc-editor.org/rfc/rfc8417)) envelope, which is itself a signed JWT with a specific claim set. Example of a session-revoked SET:

```json
{
  "iss": "https://idp.company.com",
  "jti": "set-01HAZC5N7QKR8X2M3Y4Z6B7D8E",
  "iat": 1764585782,
  "aud": [
    "https://pdp.company.com",
    "https://mcp-registry.company.com",
    "https://agent-runtime.company.com"
  ],
  "sub_id": {
    "format": "opaque",
    "id": "sess-7b2c9a3f1e"
  },
  "events": {
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked": {
      "event_timestamp": 1764585782,
      "initiating_entity": "admin",
      "reason_admin": {
        "en": "incident inc-2026-12-01-003: scope overreach"
      },
      "reason_user": {
        "en": "Your session has been ended by an administrator."
      }
    }
  }
}
```

The SET is signed by the transmitter's key (JWS per [RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)); receivers verify. <!-- needs-research: confirm 2026-12 best practice for the specific signing-algorithm set required by SSF conformance testing. The family is JOSE-standard but the mandatory-to-implement list has shifted. -->

### Delivery methods

- **Push (webhook).** Transmitter POSTs to a receiver endpoint. Lowest latency; requires receivers to be reachable. The primary path for incident-time revocation.
- **Poll.** Receivers fetch from the transmitter. Higher latency; survives receiver downtime better. The backup path.

Incident-time revocation uses push. The receiver-side acknowledgement is observed per receiver; a receiver that does not acknowledge within the SLO window (typically 200–500 ms) triggers a secondary action (take the receiver out of rotation, mark the fence as degraded).

## The three revocation classes

Containment reaches for one or more of three distinct revocation scopes. Each has its own CAEP event, its own propagation path, and its own dependency on the others.

### 1. Session revocation

The narrowest. Revokes a specific session identifier (`session.sid`) without affecting the agent's credential, the user's credential, or any other session the agent may have.

**CAEP event:** `session-revoked`.

**Subject:** the session ID.

**Effect at each receiver:**
- **IdP.** The session record is marked revoked; subsequent introspection returns `active=false`; subsequent refresh attempts are denied.
- **PDP.** The policy input's session ID is on a deny list; every evaluation for that session returns `deny` regardless of scope.
- **Tool registry.** No direct effect; the registry accepts the fact for logging.
- **Agent runtime.** The specific worker handling the session is signalled to terminate; any in-flight request is cancelled.

**When to use.** Class 1 (jailbreak tool abuse) when the credential is sound and only the compromised interaction needs to go. Class 4 (indirect prompt injection) when only one session ingested the poisoned content.

### 2. Scope revocation

Middle. Revokes one or more scopes (or `authorization_details` elements, [RFC 9396](https://www.rfc-editor.org/rfc/rfc9396)) from a token's grant without revoking the token itself.

**CAEP event:** `token-claims-change` (the token's effective scope set is narrowed; the claim-change announces the new set).

**Subject:** the token (`jti`) or the client (depending on whether this is a per-token narrowing or a fleet-wide policy change).

**Effect at each receiver:**
- **IdP.** The grant record is updated; new tokens from this grant will not include the revoked scope.
- **PDP.** The scope evaluation table is updated; actions requiring the revoked scope now fail.
- **Tool registry.** The MCP scope is marked frozen for this client / fleet.
- **Agent runtime.** The runtime's cached grant is invalidated; subsequent authorisation checks fetch fresh.

**When to use.** Class 2 (exfiltration via agent chain) — freeze the egress scope without killing the agent so the containment buys time for RCA. Class 5 (tool-supply-chain compromise) — freeze the compromised MCP scope fleet-wide.

### 3. Credential revocation

Broadest. Revokes the agent's credential entirely — the client registration, the signing key, the SPIFFE SVID, the DPoP key, or any combination.

**CAEP event:** `credential-change` (with sub-type "revoked"). A `session-revoked` typically follows automatically for every live session anchored to that credential.

**Subject:** the credential (`cnf.jkt` for DPoP; `client_id` for the client registration; `spiffe_id` for workload identity).

**Effect at each receiver:**
- **IdP.** The client/credential is disabled; no new tokens; no refresh.
- **PDP.** Every session under this credential is denied.
- **Tool registry.** All grants to this credential are frozen.
- **Agent runtime.** Every running instance of this agent is signalled to terminate; the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)) transitions the agent to `suspended`.

**When to use.** Class 5 and class 6 (impersonation) confirmed compromise. Class 7 (delegation abuse) at the compromised downstream hop. Class 2 when the agent itself (not just a scope) must stop.

### The containment dependency — why order matters

Revocation events race against the agent. An incorrect order half-contains:

- **Scope revocation before credential revocation.** The agent cannot call the frozen tool — but it can still *acquire new tokens* with different scopes if the credential is still valid. For class 6 (impersonation) this is fatal.
- **Session revocation before scope revocation.** The specific session ends — but the agent can open a new session and attempt the same flow with the same scope. Useful for class 1 (where the vulnerability is in the session's accumulated context), ineffective for class 5 (where the vulnerability is in the tool).
- **Credential revocation without session revocation.** Typically the IdP cascades, but if the cascade is not configured, the running session's in-memory access token continues to be honoured by downstream services until expiry. Verify the cascade. If it is not automatic, issue both events.

The containment DAG in [chapter 4](04-containment-composition-and-dependencies.md) is explicit about the order; this chapter supplies the primitive each DAG step dispatches.

## The revocation playbook shape

A revocation playbook is a signed, versioned artefact. Shape:

```yaml
playbook_id: revoke-session-and-fleet-scope
playbook_version: 2026.11.1
applies_to:
  incident_classes: [class-1, class-2, class-4]
  severities: [high, critical]
inputs:
  required:
    - session_sid
    - scope_to_freeze       # MCP URI
  optional:
    - fleet_pattern         # if freezing fleet-wide
steps:
  - id: step-1-emit-session-revoked
    action: ssf.transmit
    event_type: caep.session-revoked
    subject: { format: opaque, id: "{session_sid}" }
    aud: [idp, pdp, agent-runtime]
    reason_admin: "incident {incident_id}: {triage.reasoning}"
    slo_ms: 500
    on_receiver_failure: escalate
  - id: step-2-emit-scope-change
    action: ssf.transmit
    event_type: caep.token-claims-change
    subject: { format: urn, id: "urn:aicg:scope:{scope_to_freeze}" }
    aud: [idp, pdp, mcp-registry]
    detail:
      scopes_removed: ["{scope_to_freeze}"]
    slo_ms: 500
    depends_on: step-1-emit-session-revoked
  - id: step-3-await-ack
    action: ssf.await
    from: [idp, pdp, agent-runtime, mcp-registry]
    slo_ms: 1000
  - id: step-4-emit-receipt
    action: audit.emit
    event_type: aicg.revocation.receipt
    content:
      incident_ref: "{incident_id}"
      playbook_ref: revoke-session-and-fleet-scope@2026.11.1
      steps: [step-1-emit-session-revoked, step-2-emit-scope-change]
      acks: "{step-3-await-ack.acks}"
signature:
  alg: ES256
  kid: playbook-signing-2026-11
  value: ...
```

Playbooks are stored in version control, signed, and re-run via idempotent execution. Idempotency matters: on-call engineers sometimes re-fire during the chaos of an incident; re-firing a revocation event must be safe.

## The revocation receipt

Every playbook execution emits a receipt:

```yaml
record_type: aicg.revocation.receipt
revocation_id: rv-01HAZ...
incident_ref: inc-2026-12-01-003
playbook_ref: revoke-session-and-fleet-scope@2026.11.1
fired_at: 2026-12-01T10:48:17.284Z
fired_by:
  sub: carol@company.com
  role: on-call-agent-governance
inputs:
  session_sid: sess-7b2c9a3f1e
  scope_to_freeze: mcp://banking/payment.transfer
events_emitted:
  - jti: set-01HAZC5N7QKR8X2M3Y4Z6B7D8E
    type: caep.session-revoked
    emit_timestamp_ms: 1764585782284
  - jti: set-01HAZC5N8RKR8X2M3Y4Z6B7D8E
    type: caep.token-claims-change
    emit_timestamp_ms: 1764585782401
receivers:
  - endpoint: idp.company.com/ssf/receive
    ack_timestamp_ms: 1764585782341
    latency_ms: 57
  - endpoint: pdp.company.com/ssf/receive
    ack_timestamp_ms: 1764585782388
    latency_ms: 104
  - endpoint: mcp-registry.company.com/ssf/receive
    ack_timestamp_ms: 1764585782449
    latency_ms: 165
  - endpoint: agent-runtime.customer-ops.company.com/ssf/receive
    ack_timestamp_ms: 1764585782511
    latency_ms: 227
end_to_end_latency_ms: 227
slo_met: true    # target 1000 ms
signature:
  alg: ES256
  kid: revocation-signing-2026-11
  value: ...
```

Latency is per-receiver and end-to-end. End-to-end is the time between the first event emit and the last receiver's acknowledgement. The SLO target of this module is sub-1000 ms; the specific per-organisation target lives in the runbook.

### Failure modes and their handling

- **A receiver does not acknowledge within its SLO window.** Treat as degraded. The fence is partially open. Escalate: the on-call engineer manually flips the receiver's state (take out of rotation, revoke access). The incident severity may upgrade until the receiver is confirmed caught up.
- **The transmitter itself fails.** Fall back to the poll mode; every receiver polls on its own cadence. The latency grows to the poll interval (typically 15–60 s). This is a degraded mode; most incidents during a transmitter outage will fail SLO.
- **The SET signature fails verification.** The receiver drops the event and raises an alert. This is a security signal — someone or something is attempting to inject a revocation event.
- **Replay / out-of-order delivery.** The SET's `jti` is unique; receivers deduplicate on `jti`. The event timestamp orders the effect; a session already revoked stays revoked.

## Worked playbook — the refund incident revocation

Continuing the running example from [chapter 2](02-agent-incident-triage-and-routing.md). Incident `inc-2026-12-01-003` is classed as C3 (unauthorised action chain); the containment calls for session revocation + MCP scope freeze.

Timeline:

| T+ms | Action | Emitter | Receivers | Latency |
|---:|---|---|---|---:|
| 0 | Triage receipt signed; playbook fire authorised | On-call engineer | — | — |
| 17 | SET #1 emitted: `caep.session-revoked` on `sess-7b2c9a3f1e` | This role's revocation service | IdP, PDP, agent runtime | — |
| 74 | IdP ack | IdP | — | 57 ms |
| 121 | PDP ack | PDP | — | 104 ms |
| 134 | SET #2 emitted: `caep.token-claims-change` on `mcp://banking/payment.transfer` for `billing-assist-01` | This role | IdP, PDP, MCP registry | — |
| 170 | IdP ack #2 | IdP | — | 36 ms |
| 198 | MCP registry ack | MCP registry | — | 64 ms |
| 244 | Agent runtime ack #1 (session) + ack #2 (scope) | Agent runtime | — | 227 ms (slowest) |
| 260 | Revocation receipt emitted and signed | This role | — | — |

End-to-end latency: 227 ms. SLO (1000 ms) met. Containment-DAG step complete; downstream containment (chapter 4) may now proceed.

## Interactions with other identity substrates

The CAEP substrate composes with the other identity primitives from [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents):

- **DPoP ([RFC 9449](https://www.rfc-editor.org/rfc/rfc9449)).** The `cnf.jkt` on a token binds it to a private key. Credential revocation under DPoP is particularly fast — once the key is in the IdP's revoked-key list, every downstream service that validates DPoP proofs rejects the token immediately, independent of SSF propagation. SSF carries the *announcement*; the DPoP revocation is what actually denies.
- **SPIFFE / SPIRE.** The workload-attestation substrate ([mod-302 ch 7](../mod-302-non-human-identity-and-oauth-21-for-agents/07-spiffe-svids-as-workload-identity-substrate.md)) issues SVIDs with short lifetimes (minutes, not hours). Credential revocation here means refusing the next SVID issuance; the existing SVID expires naturally. SSF `credential-change` events are emitted for alignment with the broader fence.
- **Token exchange chains ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)).** Revoking a token mid-chain requires revoking every downstream token in the chain. The audit plane's `act` chain ([mod-308 ch 5](../mod-308-audit-attribution-and-action-receipts/05-jwt-act-may-act-claim-flow.md)) enumerates these; the revocation playbook walks the chain and emits a `session-revoked` per hop.

## Testing the playbook — the quarterly drill

A revocation playbook that has not been fired recently is a playbook that has decayed. Every SSF receiver endpoint drifts (version upgrade, configuration change, DNS move); the only way to know the playbook still meets SLO is to run it. This module requires:

- **Quarterly drill** against a staging fleet — fire each playbook; measure end-to-end latency; produce a drill receipt that enters the audit plane.
- **Receiver inventory audit** — the list of SSF receivers is a versioned artefact; adds and removes require a signed change. An incident fires playbooks against the *pinned* receiver list, not whatever happens to be registered at the moment.
- **Chaos drill** — occasional drills where one receiver is deliberately unavailable; the degraded-mode behaviour (escalation) should fire and be recorded.

Drill receipts feed the post-mortem baseline ([chapter 6](06-post-mortem-and-cap-back-feed.md)) — when a real incident's revocation latency exceeds the drill baseline, that is itself a signal worth examining.

## Anti-patterns

- **"We'll rely on token natural expiry."** A one-hour token issued ten minutes before an incident has fifty minutes of blast radius ahead of it. Expiry is a safety net, not a control.
- **"Revocation goes through the IdP admin console."** A human clicking through a console takes seconds-to-minutes. Automate the playbook; the console is break-glass only.
- **"One revocation event hits everything."** The IdP, the PDP, the MCP registry, and the agent runtime are distinct consumers. Emit a single SET with multiple `aud` entries (SSF supports this) or emit separate SETs; verify every receiver acks.
- **"We'll audit which tool calls fired after revocation and roll back."** Many tool calls are irreversible — a payment, an email, a data write to a downstream system. Revocation must precede the next call, not retroactively annul it.
- **"The receiver's own logs are sufficient; we don't need a revocation receipt."** The audit plane needs the event in a single referenceable record. Scraping receiver logs after the fact loses the latency signal and the ack chain.
- **"We can skip SSF signing; the webhook is inside the VPC."** The SET's signature is the integrity primitive; without it, a compromised receiver forgery is indistinguishable from the real transmitter. Sign.
- **"The playbook is a wiki page."** Playbooks are signed, versioned artefacts in CI. The wiki is at most a pointer.
- **"We skip the ack wait during a 'fast-moving' incident."** The ack is what tells you containment landed. Firing and moving on leaves the fence in an unknown state.

## What this chapter does NOT cover

- **Which containment actions call which revocation** — [chapter 4](04-containment-composition-and-dependencies.md).
- **The audit-plane projection of revocation receipts** — [mod-308 ch 6](../mod-308-audit-attribution-and-action-receipts/06-query-interfaces.md).
- **The CAEP-as-authorisation-signal design** (the continuous-access-evaluation side) — [mod-303 ch 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md).
- **Underlying OAuth revocation primitives ([RFC 7009](https://www.rfc-editor.org/rfc/rfc7009), [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662))** — [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents).
- **Lifecycle-registry suspension** (the agent state transition) — [mod-305 ch 7](../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md).

## Summary

- [SSF + CAEP](https://openid.net/wg/sse/) is the standard substrate for propagating revocation events across IdPs, PDPs, tool registries, and agent runtimes in near-real-time.
- Three revocation classes — session, scope, credential — map to CAEP events `session-revoked`, `token-claims-change`, and `credential-change`.
- Playbooks are signed, versioned artefacts; execution emits a revocation receipt with per-receiver acks and end-to-end latency.
- Target end-to-end latency is sub-1000 ms; drill quarterly to keep it that way.
- Order matters — scope revocation without credential revocation may be ineffective against impersonation; credential revocation without session revocation may leave live sessions running.
- DPoP and SPIFFE compose with CAEP as additional substrates that produce near-instant revocation at their own validation points.

Continue to [chapter 4](04-containment-composition-and-dependencies.md) for the containment DAG that composes revocation with the other primitives (agent suspension, MCP freeze, tier lock, deadman).
