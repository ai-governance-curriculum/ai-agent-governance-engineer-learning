# CAEP / Shared Signals for continuous access evaluation

> **This chapter answers:** once a token is minted, how do you *invalidate* authorization in-flight — a session revocation, a scope revocation, a role change, a device-posture degradation — and have the change propagate to every PEP in the fleet in under a second, so an incident does not survive the token lifetime?

## The problem the token lifetime cannot solve on its own

OAuth 2.1 recommends short-lived access tokens (5–15 minutes; mod-302 chapter 1). "Short-lived" is still a lot of damage if the token is in an attacker's hands. For agents, where the token is often minted for a specific tool call and then flows through a chain of PEPs, token-lifetime-only revocation leaves two bad windows open:

1. **In-flight tokens.** A compromised user's active sessions still have valid tokens. Even with 5-minute expiry, 5 minutes of mid-attack access can be devastating.
2. **Tokens-in-the-wild for resource scopes.** Scope revocation by itself (dropping `pii:export` from the user's grants) does nothing to tokens already minted with it.

The cure is **continuous access evaluation**: a push-based revocation channel that notifies every interested PEP (and the AS itself) within sub-second of a change, and a policy-decision contract that treats revocation events as first-class input to allow/deny.

[OpenID Shared Signals Framework (SSF)](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) is the IETF/OpenID transport. [Continuous Access Evaluation Profile (CAEP)](https://openid.net/specs/openid-caep-specification-1_0.html) is the event vocabulary for session and token state changes. [Risk Incident Sharing and Coordination (RISC)](https://openid.net/specs/openid-risc-profile-specification-1_0.html) is a sibling vocabulary for identity-lifecycle events. Together they form the revocation substrate for the Zero Trust tenets 3 and 4 from chapter 2.

## Shared Signals Framework in one page

SSF defines:

- **Transmitters** — sources of security events (your IdP, your SIEM, your CAEP-aware AS).
- **Receivers** — services that consume events (your PEPs, your PDP, your AS).
- **Streams** — authenticated channels from a transmitter to a receiver, configured out-of-band.
- **SET (Security Event Token)** — the on-the-wire format, a [JWT (RFC 8417)](https://www.rfc-editor.org/rfc/rfc8417).

A CAEP event is a SET whose `events` claim names a specific event type with per-type attributes.

## The CAEP event types that matter for agents

The [CAEP specification §4](https://openid.net/specs/openid-caep-specification-1_0.html) defines several event types. For agent authorization the load-bearing ones are:

| Event type | Semantics | Typical PDP/PEP action |
|---|---|---|
| **`session-revoked`** | A specific session is terminated | Mark the session dead; every subsequent request in it denies |
| **`token-claims-change`** | Claims on an in-flight token have changed (e.g., role was removed) | Re-evaluate every subsequent request against the new claim set |
| **`credential-change`** | The user's primary credential has changed | Force re-authentication at next request |
| **`assurance-level-change`** | The session's `acr` dropped | Require step-up per chapter 7 for actions that need the higher `acr` |
| **`device-compliance-change`** | The device posture became non-compliant | Deny for actions that require compliant posture |

RISC adds identity-lifecycle events (`account-disabled`, `account-purged`) that are near-synonyms for "revoke everything for this subject".

A worked `session-revoked` SET:

```json
{
  "iss":  "https://as.example.com",
  "jti":  "evt-01HXK…",
  "iat":  1733040000,
  "aud":  "https://pdp.example.com/caep/receiver",
  "events": {
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked": {
      "subject": {
        "format": "opaque",
        "id":     "s_01HXK3Z…"       // the session id
      },
      "event_timestamp": 1733039998,
      "reasons": ["ip-change", "manual-revoke-by-admin"],
      "initiating_entity": "admin"
    }
  }
}
```

## The revocation wire — transport and SLO

CAEP events travel over an SSF stream, which defines two delivery profiles:

- **Push (RFC 8935 — "HTTP push-based delivery for SET")** — the transmitter POSTs the SET to the receiver's endpoint. Low latency when the receiver is reachable; retry policy must be explicit.
- **Poll (RFC 8936 — "HTTP poll-based delivery for SET")** — the receiver polls for pending events. Simpler on the receiver, higher latency floor (seconds).

For agents the push profile is the default; the poll profile is a resilience fallback. The **one-second propagation SLO** (from the module's learning objective) is the push profile's target; the receiver side has to:

1. Accept the SET within ~10 ms,
2. Validate it (signature, `iss`, `aud`) within ~20 ms,
3. Update local state within ~100 ms (invalidate session cache, dirty-mark the token by `jti`, update CAEP data table the PDP reads),
4. Return acknowledgement.

Any PDP request arriving at the receiver more than ~900 ms after the SET lands sees the updated state. Across the fleet, with N receivers fanned-out to in parallel, the p99 fleet-wide propagation is dominated by the slowest receiver — multi-region adds network RTT but does not change the math.

## What the PDP does with the signal

Two shapes for integration.

### Shape 1 — CAEP data table consumed by every policy

The receiver maintains a CAEP data table — a map from session id, token jti, or user subject to a revocation record. The PDP reads it per request.

```json
// data/caep_revocations.json — live-updated by the SSF receiver
{
  "sessions": {
    "s_01HXK3Z…": { "event": "session-revoked", "at": 1733039998 }
  },
  "tokens":   {
    "jti-ab12…":  { "event": "token-claims-change", "at": 1733039920, "changed": ["roles"] }
  },
  "subjects": {
    "alice@example.com": { "event": "credential-change", "at": 1733039700 }
  }
}
```

Rego consumes it:

```rego
# helpers/caep.rego
import future.keywords.if

session_revoked if {
    data.caep_revocations.sessions[input.principal.session.id].event == "session-revoked"
}

token_dirty if {
    data.caep_revocations.tokens[input.principal.session.jti].event == "token-claims-change"
}

credential_dirty if {
    data.caep_revocations.subjects[input.principal.user.sub].event == "credential-change"
}
```

And every top-level decision conjoins:

```rego
decision := out if {
    not session_revoked
    not credential_dirty
    # ...existing allow logic
}

decision := out if {
    session_revoked
    out := {"allow": false,
            "reason": "session revoked via CAEP",
            "obligations": [{"type": "audit_attribute", "name": "deny_class",
                             "value": "caep_session_revoked"}]}
}
```

### Shape 2 — introspection on every request

[RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) at every call lets the resource server ask the AS "is this token still valid?". It works but it moves the bottleneck to the AS — every request becomes an AS round trip.

Introspection is a credible fallback for low-throughput, high-risk calls. For agent fleets at scale, CAEP + a local data table is the default.

## The flow for a session revocation

1. **Trigger.** An admin force-revokes Alice's session via the IdP console (or an automated signal — device-posture change detected by the EDR).
2. **IdP as transmitter** emits a `session-revoked` SET to every receiver stream.
3. **PDP receivers** accept the SET, validate it, update the CAEP data table.
4. **Next agent request** on Alice's session hits a PEP; the PEP calls the PDP; the PDP's `session_revoked` rule fires; the decision is `deny` with reason `caep_session_revoked`; the PEP returns 401 + a `WWW-Authenticate: Bearer error="invalid_token"` header.
5. **The agent** retries via the AS; the AS's SSF receiver has the same event; the AS refuses to re-mint and returns the appropriate error.
6. **The audit pipeline** (mod-308) records the full trail — original event, each PDP deny, the refused re-mint.

Elapsed time end-to-end: **sub-second**, assuming push transport and a healthy receiver fleet.

## RAR revocation — the fine-grained case

Chapter 6's RFC 9396 RAR mints narrow `authorization_details` entries into tokens. CAEP has no native event type for "revoke this specific RAR entry"; organisations typically either (a) extend CAEP with a custom event type (SETs are open-ended; the `events` claim is a URI-keyed map), or (b) use `token-claims-change` with an `authorization_details` diff.

A custom event example — your organisation publishes a schema URI and the SSF receivers agree to it:

```json
{
  "events": {
    "https://schemas.myorg.example.com/secevent/authz-details-revoked": {
      "subject": {"format": "opaque", "id": "s_01HXK3Z…"},
      "event_timestamp": 1733040000,
      "revoked_authorization_details_ids": ["ad_01HXK5B…"],
      "reasons": ["policy-change", "manual-revoke"]
    }
  }
}
```

The PDP's data table extends the same shape:

```json
{
  "rar_entries": {
    "ad_01HXK5B…": { "event": "revoked", "at": 1733040000 }
  }
}
```

And the Rego:

```rego
scope.rar_entry_live(entry) if {
    not data.caep_revocations.rar_entries[entry.id].event == "revoked"
}
```

The invariant: **the PDP is the single integration point between CAEP and policy**. Letting individual PEPs maintain their own revocation caches is how you get one PEP that accepts a revoked token because its own cache hasn't been updated.

## Streams, trust, and the peer boundary

Running the SSF receiver is a platform responsibility — `agent-platform-engineer` (level 40) territory. Specifically:

- **Stream provisioning** — authenticating the transmitter (IdP, EDR, workflow engine), configuring `aud` and signing keys.
- **Replay and backlog** — poll endpoints for recovery when push fails; SET `jti` deduplication.
- **Scale** — fan-out to the PDP replicas and ReBAC tuple stores; dropping events is not acceptable.
- **Monitoring** — receiver lag SLO (p99 ≤ 300 ms is a common target); alert on queue depth.

This role (`ai-agent-governance-engineer`) owns:

- **The event-type catalogue** — which event types does the fleet listen for, which does it emit, which schemas are extensions.
- **The PDP policy** — how each event type influences the decision, which obligations fire.
- **The authentication of transmitters** — out-of-band stream-configuration process.
- **The regression suite entries** (chapter 9) that prove new policy bundles honour each revocation path.

## Degraded modes

What if the receiver is unreachable?

- **Push with retry.** The transmitter retries with exponential backoff; events queue at the transmitter.
- **Receiver bootstrap.** When the receiver comes back up it polls for backlog via RFC 8936 poll delivery.
- **Policy under degradation.** If the receiver has been unreachable beyond a configurable window (e.g., 60 seconds), the PDP enters **CAEP-degraded mode**: deny any action in the step-up matrix (chapter 7), deny any PII-write action, warn on reads. The agent fleet keeps operating, but every high-risk action is suspended.

Degraded-mode policy is a chapter-9 regression artifact: must-deny tests verify that CAEP-degraded mode produces the expected denies.

## Composition recap

- **Chapter 6 (RAR)** minted a narrow authorization.
- **Chapter 7 (step-up)** elevated it just-in-time for high-risk actions.
- **Chapter 8 (CAEP)** revokes it, at session, token, scope, or RAR-entry granularity, in under a second.

Together they are the authorization lifecycle: mint small, elevate briefly, revoke fast.

## Anti-patterns

- **Polling the IdP from the PEP.** Every request now has an AS round trip; defeats the local PDP point. Use introspection as a fallback for the highest-risk actions only.
- **CAEP cache in the PEP.** The PEP must call the PDP. A CAEP cache in the PEP bypasses policy and causes drift.
- **Ignoring `token-claims-change`.** Role changes to the user that are not propagated into in-flight sessions are one of the most common "it passed audit but we got breached" patterns.
- **Trust-wall the stream.** Unsigned SETs, unauthenticated transmitters, missing `aud` checks — any of these turns the revocation channel into a denial-of-service channel and worse.
- **Fail-open under receiver outage.** Opposite of the right default. If CAEP is degraded, high-risk actions pause; they do not relax.

## What this chapter does NOT cover

- **How to run the SSF receiver and configure streams in production** — the `agent-platform-engineer` peer.
- **Incident response playbooks that produce revocation events** — mod-309.
- **The audit records emitted on revocation** — mod-308.
- **The user-facing experience around session kills** — mod-306.
- **How to test revocation paths in the regression suite** — chapter 9.

## Summary

- **Shared Signals Framework + CAEP** is the standard revocation substrate: push-based SET events over an authenticated stream from transmitter to receiver.
- CAEP event types for agents: **`session-revoked`**, **`token-claims-change`**, **`credential-change`**, **`assurance-level-change`**, **`device-compliance-change`**; RISC adds identity-lifecycle events.
- The PDP consumes CAEP state as **a data table**; every policy decision conjoins "not revoked". The PEP never maintains its own CAEP cache.
- RAR-entry revocation uses either `token-claims-change` with a diff or a **custom event type** (SETs are open-ended, keyed by URI).
- Target SLO: **sub-second fleet-wide propagation**. Push transport, local-PDP data table, light receiver processing.
- **Degraded mode** = deny high-risk and PII-write actions until the receiver recovers. Policy, not code.
- Peer boundary: platform runs the SSF receivers and streams; this role owns the event catalogue, the policy consumption, and the regression coverage.

Chapter 9 is the **regression suite** — the test harness that keeps policy, RAR, step-up, and CAEP behaving the same way after every bundle change, so drift does not sneak in between releases.
