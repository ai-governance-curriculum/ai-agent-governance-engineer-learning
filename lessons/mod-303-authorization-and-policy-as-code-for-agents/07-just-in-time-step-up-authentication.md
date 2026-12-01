# Just-in-time elevation with RFC 9470 Step-Up Authentication

> **This chapter answers:** how do you elevate an agent's authorization *just in time* for a high-blast-radius action — a cross-tenant write, a PII export, a financial transfer — without widening its day-to-day capability, and how does [RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol](https://www.rfc-editor.org/rfc/rfc9470) compose with the human-in-the-loop primitives taught in mod-306?

## The economic case for step-up

The alternative to just-in-time elevation is **standing elevation** — the agent holds the capability all the time, and the policy decides whether to use it. Standing elevation is cheap to implement (one token, one scope) and catastrophic to run: if the agent is compromised, the compromise period is also the elevation period.

Just-in-time elevation inverts the trade-off: the agent's default capability is narrow, and elevation is granted only when a specific action requires it, costs a few seconds of additional ceremony, and leaves an audit trail. Across a year, the ceremony cost is small; across a year, the ceiling on a worst-case incident is radically lower.

[RFC 9470](https://www.rfc-editor.org/rfc/rfc9470) is the IETF standard that formalises the mechanism. [NIST SP 800-63B-4 §6](https://pages.nist.gov/800-63-4/sp800-63b.html) describes the authenticator-strength ladder (AAL) that step-up climbs. mod-306 is the full treatment of human-in-the-loop *consent*; this chapter is the specific *authorization* wire protocol that composes with it.

## The step-up handshake

A step-up handshake has four actors and six steps.

```
     Agent                PEP (API/MCP server)        PDP           AS
       │                        │                      │             │
   ┌───┴──── (1) tool call with current token ─────────┤             │
   │                        │                          │             │
   │                   (2) PDP decides on              │             │
   │                   current acr — not enough        │             │
   │                   → 401 with step-up challenge    │             │
   │   ◄──── (3) 401 WWW-Authenticate: ────────────────┤             │
   │        Bearer error="insufficient_user_authentication"          │
   │        acr_values="urn:myorg:mfa:webauthn"                      │
   │        max_age=0                                                │
   │                        │                          │             │
   ├─── (4) back to AS with step-up request ───────────┼─────────────►
   │   authorize?acr_values=urn:myorg:mfa:webauthn     │             │
   │   max_age=0 + PKCE + resource + authorization_details           │
   │                                                                 │
   │                   (5) human completes step-up                   │
   │                                                                 │
   │   ◄──── fresh token with acr = urn:myorg:mfa:webauthn ──────────┤
   │        auth_time = now                                          │
   │                        │                          │             │
   ├──── (6) retry tool call with fresh token ─────────►             │
   │                        ├─── PDP decides: allow ──►             │
   │   ◄──── success ───────┤                                        │
```

Each step has a load-bearing fact.

### Step 2 — the PDP decides insufficient `acr`, not the PEP

The PEP does not inspect the token's `acr` claim. The PDP does, because the policy that defines "which actions require which `acr`" lives in the bundle. In Rego:

```rego
# actions/payments.rego — excerpt
decision := out if {
    input.action == "payments:transfer"
    input.resource.attrs.amount > 50000
    required_acr := "urn:myorg:mfa:webauthn"
    not acr_satisfies_required(input.principal.session.acr, required_acr)
    out := {"allow": false,
            "reason": sprintf("transfer above $50k requires acr=%s", [required_acr]),
            "obligations": [{"type": "step_up_required",
                             "acr": required_acr,
                             "max_age": 0,
                             "within": 300}]}
}
```

The obligation is what the PEP honours. The PEP does not need to understand *why* a given action requires a given `acr`; it just knows to translate `step_up_required` into the RFC 9470 challenge response.

### Step 3 — the challenge wire format

[RFC 9470 §3](https://www.rfc-editor.org/rfc/rfc9470) defines the HTTP challenge response:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="insufficient_user_authentication",
  error_description="A fresher webauthn authentication is required to perform this action.",
  acr_values="urn:myorg:mfa:webauthn",
  max_age="0"
```

The two load-bearing parameters:

- **`acr_values`** — the required authenticator-assurance class, drawn from [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/sp800-63.html)'s AAL ladder or the organisation's local vocabulary.
- **`max_age`** — the freshness window. `max_age=0` means "the authentication event must have just happened for this request"; a positive value means "the authentication event must be within the last N seconds." For agent elevation, this is usually small (30–300 s).

### Step 4 — the agent requests a fresh token

The agent (or its orchestrating user-interface) sends the user back through the authorization endpoint with the step-up parameters:

```
GET /authorize?
  response_type=code
  &client_id=<dcr-issued>
  &redirect_uri=<exact-match>
  &code_challenge=<S256>
  &code_challenge_method=S256
  &scope=
  &authorization_details=<original-RAR-blob>
  &resource=<original-audience>
  &acr_values=urn:myorg:mfa:webauthn
  &max_age=0
  &state=<nonce>
```

The RAR blob and `resource` are preserved — the step-up is only about raising assurance, not about rewriting the narrow authorization.

### Step 5 — the user completes the stronger authenticator

This is the mod-306 territory in detail. Possible mechanisms:

- WebAuthn / passkey on a registered device.
- Hardware token (FIDO2, PIV).
- Out-of-band push (OIDC [CIBA](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html)) — the AS pushes an approval prompt to the user's phone.
- For non-interactive agents (CI, scheduled), step-up may map to an escalation to a human operator per mod-306's delegation primitives.

### Step 6 — retry with the fresh token

The fresh token now carries `acr = "urn:myorg:mfa:webauthn"` and `auth_time = <just now>`. The PDP's `acr_satisfies_required` returns true and the action is allowed. The audit record (mod-308) notes both the original challenge and the successful elevated completion — the pair is the compliance evidence.

## Which actions require step-up — the matrix this role authors

The step-up matrix is a per-fleet policy artifact. It names, for each high-blast-radius action, the required `acr` and `max_age`. Example:

| Action | Required `acr` | `max_age` (s) | Reasoning |
|---|---|---|---|
| `payments:transfer` ≤ $50k | `urn:myorg:mfa:totp` | 300 | Below threshold; weak MFA suffices |
| `payments:transfer` > $50k | `urn:myorg:mfa:webauthn` | 60 | Above threshold; strong + fresh |
| `pii:export` | `urn:myorg:mfa:webauthn` | 60 | PII governance baseline |
| `admin:role_grant` | `urn:myorg:mfa:webauthn` + HR-system approval | 30 | Role changes get the strictest gate |
| `agents:fleet_deploy` | `urn:myorg:mfa:webauthn` | 60 | Fleet-wide blast radius |
| `email:send` (to external domain) | `urn:myorg:mfa:totp` | 900 | Lower-risk; longer freshness |

Four properties of a good matrix:

1. **The `acr` vocabulary is enumerated.** Not free text. Three or four tiers, named explicitly.
2. **The threshold logic is explicit.** "> $50k" is a condition the PDP evaluates. Do not hide it in the challenge response — it must be in policy.
3. **The matrix is reviewed by the risk owner.** Legal, finance, security — whoever owns the blast radius of the action class owns the entry.
4. **There is a default.** Any action not in the matrix is treated at the fleet's default `acr`; a mature fleet defaults to a non-trivial `acr` for every action that writes.

## `acr`, `amr`, `auth_time` — reading the token

The PDP's freshness check reads three claims from the session's current token:

```rego
# helpers/stepup.rego
acr_satisfies_required(current_acr, required) if {
    # current_acr is at or above the required level
    acr_rank[current_acr] >= acr_rank[required]
}

acr_rank := {
    "urn:myorg:auth:password":    1,
    "urn:myorg:mfa:totp":         2,
    "urn:myorg:mfa:webauthn":     3,
    "urn:myorg:mfa:hardware_fido": 4,
}
```

Add `auth_time` for freshness:

```rego
acr_is_fresh(auth_time, now, max_age) if {
    (now - auth_time) <= max_age
}
```

And `amr` for method evidence — "did the user actually complete webauthn, not just claim to?" The AS is the source of truth for `amr` (via [OIDC Core §2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken)); the PDP reads it.

## Composition with mod-306's human-in-the-loop primitives

Step-up is *the authorization-layer wire* for user elevation. mod-306 is *the human-experience design*: when do we interrupt the user, how do we present the request, what information do we show, how do we batch sequential elevations, how do we handle operator delegates?

Three composition points:

1. **Step-up challenge as the "ask" primitive.** mod-306's prompt-for-consent patterns ultimately drive a step-up handshake under the hood.
2. **CIBA as the backchannel.** When the user is not in front of a browser (agent running in a CI job, scheduled task), the AS triggers [OIDC CIBA](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) to push the approval to a registered device.
3. **Operator delegation.** For agents that may be approved by someone other than the acting user (a tenant-admin approves a user's agent's action), mod-306's delegation grammar routes the step-up to the operator's device, producing a token with `act.sub = <agent>, sub = <user>, operator = <admin>` and a joint `acr`.

The division of labour: this chapter wires the protocol; mod-306 designs the human experience.

## Operability concerns

### How often is step-up acceptable per user per day?

Above a certain rate, step-up becomes training a user to approve blindly. Rule of thumb: for interactive users, no more than 3–5 step-ups per day for routine work; for high-risk transactions, each one is justified independently.

If the matrix forces more step-ups than that, revisit the matrix, do not weaken it — most of the fatigue comes from miscalibrated thresholds, not from legitimate elevation needs.

### Batching

[RFC 9470 §3.3](https://www.rfc-editor.org/rfc/rfc9470) does not forbid batching; the AS can issue a token that satisfies several pending step-up challenges at once (same `acr`, same `max_age`). Batch when multiple pending actions share a step-up requirement and the user is already being interrupted — do not synthesise the batch after the fact.

### Non-interactive agents

An agent with no attached human (scheduled task, CI job) cannot complete step-up by definition. Two options:

- **Precompute elevation.** The user approves a time-boxed elevated capability ahead of time (e.g., "for the next 2 hours, this scheduled job may do the high-risk action"), and the token carries `acr` fresh for the window.
- **Escalate to a human operator.** The matrix row for the action names an operator role; the AS triggers CIBA against anyone in that role; the first approval mints the token. Precompute is simpler but approves the action class, not the specific action.

Both are mod-306 topics; the step-up substrate supports either.

## Step-up under incident conditions

mod-309 is the incident treatment. The step-up-specific hook: during a declared incident, the matrix is **tightened**, not relaxed. Default tier thresholds drop (e.g., payments threshold for `webauthn` drops from $50k to $5k); some actions move to "requires human approval regardless of `acr`". The PDP reads `context.incident_mode` and conditions the step-up requirement.

```rego
# helpers/stepup.rego — incident override
required_acr_for_action := "urn:myorg:mfa:webauthn" if {
    input.action == "payments:transfer"
    input.resource.attrs.amount > 5000
    input.context.incident_mode == true
}
```

The incident tightening is a first-class policy artifact — not a code change, not a hotfix. It ships as a feature-flag-style data file in the bundle; mod-309 details the activation path.

## Anti-patterns

- **Standing elevation ("admin tokens", "break-glass tokens").** If the agent holds a high-assurance token continuously, you have a high-assurance capability permanently exposed. Elevate on demand, not as default.
- **Step-up without `auth_time` freshness.** A token with `acr = webauthn` from six months ago is not fresh; the challenge must include `max_age`, and the PDP must check both.
- **Policy that silently downgrades.** "If step-up fails three times, allow at the lower `acr`" is a policy bug, not a usability feature. If step-up fails, the action does not proceed.
- **LLM-generated `acr`.** The agent cannot choose what `acr` it needs. The policy names it.
- **One `acr` for everything.** If every elevation requires `webauthn`, users develop automatic approval reflexes. Tiers are load-bearing.

## What this chapter does NOT cover

- **The user-experience design around step-up prompts, consent copy, and delegation routing** — mod-306.
- **The user-side authentication substrate (WebAuthn, passkeys, CIBA UX)** — mod-306.
- **The incident-mode activation path and playbook** — mod-309.
- **How the PDP evaluates `acr` and `auth_time` in Rego and Cedar** — covered briefly here; chapters 3 and 4 are the detailed treatment.
- **The audit record emitted on step-up grant** — mod-308.

## Summary

- **Just-in-time elevation** via [RFC 9470 step-up](https://www.rfc-editor.org/rfc/rfc9470) is the authorization-layer protocol for raising assurance for a specific action, then returning to default.
- The PDP decides the elevation is needed (via `acr` comparison in policy) and emits a **step-up obligation**; the PEP converts it to an RFC 9470 **`insufficient_user_authentication`** challenge; the agent / user re-authorises at the higher `acr`; the retry succeeds.
- The **step-up matrix** is a per-fleet policy artifact this role authors: action → required `acr` → `max_age`. Reviewed by risk owners. Enumerated `acr` vocabulary.
- The PDP reads **`acr`**, **`amr`**, and **`auth_time`** from the session token; freshness is `now - auth_time <= max_age`.
- Compose with **CIBA** for non-interactive agents and with **mod-306** for the human-experience design. Two options for non-interactive elevation: precompute or operator-escalate.
- **Incident mode tightens** the matrix; it does not relax it. Shipped as a data artifact, not a code hotfix.
- Refuse standing elevation, silent downgrades, and LLM-selected `acr`.

Chapter 8 treats **revocation**: how CAEP / Shared Signals Framework propagates session, scope, or role changes across the agent fleet within one second — the companion to step-up (elevate up) and the backbone of incident response (revoke down).
