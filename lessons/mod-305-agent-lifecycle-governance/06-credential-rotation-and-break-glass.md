# Credential-rotation discipline and the break-glass policy

> **This chapter answers:** once an agent is identified and provisioned, how do we keep its credentials short-lived enough that compromise windows are bounded, how do we ban long-lived secrets without strangling legitimate operations, and when the inevitable break-glass moment arrives — a system-down event where a short-lived credential path is not available — what storage, approval, audit, and expiry discipline makes the exception auditable rather than a durable backdoor?

## Why rotation is a governance control, not just an engineering one

Every long-lived secret is a hypothesis: "this secret will not leak before we rotate it next." Every short-lived credential replaces that hypothesis with a mechanism. The mechanism is rotation — mint credentials with a short lifetime, replace them on a schedule, and the window during which a leaked credential is useful shrinks from "indefinitely" to "the time until the next rotation."

For agents the calculus is worse than for humans or microservices. Agents can be jailbroken via prompt injection; agent-returned credentials live in log streams that get siphoned; agents can be made to request credentials they should not have. The two consistent mitigations are (a) to deny the request at the policy layer (mod-303) and (b) to make the credential short-lived enough that even a successful theft is a bounded window.

Rotation is governance because:

1. **It is a contract, not a feature.** We specify the lifetime; the platform engineer builds the issuer. If the contract drifts, we have *decided* to accept a longer compromise window.
2. **It couples to offboarding.** Rotation discipline is the only way to make decommission *final*. Short-lived credentials expire; long-lived credentials outlive their owners. `NHI1 Improper Offboarding` on the [OWASP Non-Human Identity Top 10](https://owasp.org/www-project-non-human-identities-top-10/) is the exact failure this chapter prevents.
3. **It encodes a privacy-by-design default.** [GDPR Article 25(2)](https://gdpr-info.eu/art-25-gdpr/) requires that only the data necessary for a specific purpose be processed *by default*. A credential that can still unlock data after the purpose has ended processes data that is no longer necessary.

## The three-tier credential policy

Three tiers cover almost every real credential an agent touches. The governance stance on each is explicit.

| Credential tier | Example | Target lifetime | Who mints | Storage shape |
|---|---|---:|---|---|
| **Workload identity (baseline)** | [SPIFFE SVID](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) X.509 or JWT | **1 hour** (SPIFFE default; configurable shorter) | SPIRE agent | memory-resident, never on disk |
| **Delegated access token** | OAuth 2.1 access token (chapter mod-302) | **≤ 1 hour**, often minutes | authorization server | memory-resident; audited on issue |
| **Vendor-issued API key or signing key** | Stripe API key, GCP service-account JSON | **24 hours maximum** rotated via vendor API, or **banned if vendor does not support rotation** | vendor + rotator job | sealed-secret store with rotation hook |

Rows 1 and 2 cover the overwhelming majority of agent credentials. Row 3 is where governance has to fight hardest — many vendors still ship long-lived API keys as the default, and rotation needs to be an explicit project.

## The SPIFFE SVID 1-hour baseline

[SPIFFE](https://spiffe.io/) specifies the SPIFFE Verifiable Identity Document (SVID) in two forms: X.509 (a certificate with a SPIFFE ID in the URI SAN) and JWT. The SPIRE reference implementation defaults SVID lifetimes to one hour; rotation is automatic — the SPIRE agent re-attests the workload and re-mints before expiry.

This is our baseline. Three reasons:

- **Short enough to bound compromise.** A stolen SVID is useful for at most one hour in the absolute worst case. In practice, less — compromise detection usually triggers a re-attestation that invalidates the stolen SVID sooner.
- **Automatable at scale.** SPIRE handles rotation without human intervention. Agents do not see rotation; they see a fresh SVID each time they open a connection.
- **Standard.** The SPIFFE ID in the SVID is the same identifier used in SCIM (`externalId`), audit (receipts), and incident response (the identity we revoke). One identity, one chain.

Policy expressed as a short rego fragment:

```rego
package aicg.credentials.v1

# SVIDs must be <= 1 hour
deny[msg] {
  input.credential.kind == "spiffe-svid"
  input.credential.lifetime_seconds > 3600
  msg := sprintf("SPIFFE SVID lifetime %v exceeds 1-hour baseline", [input.credential.lifetime_seconds])
}

# Tier-1 agents must be <= 15 minutes
deny[msg] {
  input.agent.tier == 1
  input.credential.kind == "spiffe-svid"
  input.credential.lifetime_seconds > 900
  msg := "tier-1 agents must use SVID lifetime <= 900 seconds"
}
```

The SPIRE server's trust-domain configuration encodes the per-agent lifetime; this policy enforces the ceiling when the configuration is reviewed.

## Access-token lifetimes

OAuth 2.1 access tokens issued to agents follow the same discipline. Lifetimes are bounded:

| Tier | Access-token lifetime | Refresh-token lifetime | Notes |
|------|-----------------------:|-----------------------:|-------|
| 1 | 5 minutes | banned | force re-attestation each call for the highest blast radius |
| 2 | 15 minutes | ≤ 1 hour | refresh allowed with sender-constraint (DPoP) |
| 3 | 1 hour | ≤ 8 hours | — |
| 4 | 1 hour | ≤ 24 hours | — |

Sender constraining is mandatory for tier-1 and tier-2: DPoP ([RFC 9449](https://datatracker.ietf.org/doc/rfc9449/)) or mTLS. [mod-302 chapter 4](../mod-302-non-human-identity-and-oauth-21-for-agents/04-sender-constrained-tokens-dpop-and-mtls.md) is the full treatment; here we specify the *governance requirement* that sender-constraining be present.

Token-exchange chains ([RFC 8693](https://datatracker.ietf.org/doc/rfc8693/)) — the on-behalf-of mechanism from mod-302 chapter 3 — follow the lifetime rules of the *downstream* audience, not the upstream. An agent that exchanges its SVID for a Snowflake-audience token gets a Snowflake-audience lifetime, not a SVID-audience lifetime.

## Long-lived secrets are banned

A long-lived secret is anything whose intended lifetime exceeds 24 hours without a documented rotation hook. The ban is categorical in the governance policy:

```
RULE: Agents MUST NOT hold long-lived secrets.
  "Long-lived" means: no automatic rotation, OR a lifetime > 24 hours.
  Exceptions: must be approved via the break-glass workflow below,
    time-boxed to the exception window, and logged.
```

This closes the common patterns:

- A `.env` file with a Stripe API key committed into a repo. **Banned.** Use the vendor's rotation API or a secrets broker that mints short-lived tokens.
- A long-lived GCP service-account JSON mounted into a container. **Banned.** Use workload-identity federation.
- A Slack bot token that lives for the life of the agent. **Banned.** Use OAuth with rotation, or the workspace's rotation endpoint.
- A certificate pinned for 1 year. **Banned.** Use SPIFFE SVIDs, re-minted on schedule.

When a vendor does not support rotation, the governance decision is binary: either (a) accept the break-glass exception path for that vendor, with its storage, audit, and expiry discipline, or (b) do not integrate. "We'll figure it out later" is where orphan secrets come from.

## The break-glass policy

Break-glass is the controlled exception. Something will eventually require it — an outage of the authorization server, a vendor whose rotation API is itself down, an incident-mode scenario where the standard rotation path is itself what's broken. Done well, break-glass is auditable and bounded. Done poorly, break-glass is the long-lived credentials policy pretending to be something else.

### What break-glass is for

- Restoring service during an outage of the credential-issuance infrastructure (SPIRE, AS, vendor rotator).
- Incident response that specifically requires a credential that cannot be minted by the normal path — e.g., a credential that pre-dates a compromise in the AS.
- Legitimate operations against vendors that do not support rotation at all.

### What break-glass is NOT for

- Routine access.
- Convenience during initial development.
- Bypass of the normal approval path.
- Use by any identity other than the one the break-glass credential was minted for.

### The break-glass credential record

Every break-glass credential issuance produces a signed record:

```json
{
  "record_type": "break-glass-issuance",
  "record_version": "2026.1",
  "issuance_id": "bg-2026-12-11-7421",
  "agent_id": "billing-assist-01",
  "purpose": "service restoration — SPIRE agent partition in us-east-1",
  "triggering_incident_id": "INC-2026-443",
  "justification_narrative": "The SPIRE agent could not re-attest due to a trust-domain root rotation gone wrong. Restoration required a temporary long-lived vendor credential to reach Stripe.",
  "credential": {
    "kind": "stripe-api-key",
    "audience": "stripe-restricted-key-billing",
    "capabilities_narrowed_to": ["invoices:read"],
    "lifetime_hours": 4,
    "issued_by": "break-glass-ops@corp.example.com",
    "issued_to_human": "alex.ng@corp.example.com",
    "approval_signatures": [
      {"role": "director-finance-eng", "signed_at": "2026-12-11T02:40:00Z"},
      {"role": "security-incident-commander", "signed_at": "2026-12-11T02:42:00Z"}
    ]
  },
  "storage": {
    "store": "break-glass-vault.corp.example.com",
    "sealed_by": "hsm-key://break-glass-hsm/2026",
    "readable_by": ["alex.ng@corp.example.com", "director-finance-eng@corp.example.com"],
    "auto_destruct_at": "2026-12-11T06:42:00Z"
  },
  "post_event_review": {
    "scheduled_for": "2026-12-12T15:00:00Z",
    "attendees": ["governance-engineer", "ai-risk-engineer", "director-finance-eng", "dpo-finance"]
  }
}
```

Points to internalise:

- **Human-held.** The break-glass credential is issued *to a named human*, not to the agent. The human mediates. An agent that can mint break-glass credentials autonomously has defeated the policy.
- **Time-boxed.** `lifetime_hours` is small, and `auto_destruct_at` is enforced by the break-glass vault. The lifetime is measured in hours, not days.
- **Narrowed scope.** `capabilities_narrowed_to` restricts the credential to the smallest surface that resolves the incident. A break-glass credential for "service restoration" does not come with full admin.
- **Dual-signed.** Two signatories on a different reporting line. One signature is procedurally insufficient.
- **Post-event review scheduled at issuance.** Not after — at issuance. A break-glass credential issued today has a review on the calendar for tomorrow.

### The break-glass vault

Operationally, break-glass credentials live in a vault that is:

- **Air-gapped from the normal credential plane.** Compromise of the main secrets plane must not compromise break-glass.
- **Sealed by HSM.** Material is not extractable from the HSM except with dual-attested access.
- **Audited independently.** The break-glass vault's access log is reviewed on a schedule even in the absence of an incident. "We opened the break-glass vault" is always a signal worth looking at.
- **Auto-destruct enforced.** Credentials expire at `auto_destruct_at`. The vault zeroises them; the vendor credential is also revoked by the rotator job at the same instant.

The platform engineer implements the vault; this role specifies the invariants (dual signature, auto-destruct, independent audit).

### The post-event review

Every break-glass issuance ends with a review. The review's job:

- Was the break-glass actually required, or could the normal path have been restored? If the latter, the tooling has a gap — surface it.
- Did the narrowed scope hold? Did the credential's actual use stay within the declared scope?
- Did the credential auto-destruct on time? If not, how did it extend?
- Is there a durable remediation that removes the need for break-glass in this class of incident? If yes, scope and prioritise.

The review output is signed. It feeds back into the policy — a repeated break-glass pattern is a policy failure mode to design out, not a steady state to accept.

## Coordination with OWASP NHI Top 10

The [OWASP Non-Human Identity Top 10](https://owasp.org/www-project-non-human-identities-top-10/) names ten failure modes. The two most relevant to this chapter:

- **NHI1 Improper Offboarding.** An NHI that outlives its need — a service account still holding valid credentials after the system it served was retired. Short-lived credentials + rotation discipline + SCIM-driven decommission (chapter 5) + runbook execution (chapter 7) compose to defeat this.
- **NHI7 Long-Lived Secrets.** A credential with a long lifetime, often mounted in a config file. The ban in this chapter is the direct countermeasure.

Other NHI Top 10 entries intersect the lifecycle elsewhere (NHI2 Secret Leakage is partly audit — mod-308; NHI5 Overprivileged NHI is policy — mod-303; NHI4 Insecure Authentication is identity — mod-302). This chapter owns the "lifetime" dimension.

## Governance of the rotation infrastructure itself

Rotation infrastructure is itself a governance subject. Three invariants:

1. **The rotator has an identity, and that identity follows the same discipline.** The rotator's own credentials are short-lived; the rotator is attested; the rotator's actions are receipted.
2. **Rotation receipts are audit material.** Every rotation event emits a receipt — agent identity, credential kind, old-key-fingerprint, new-key-fingerprint, rotator identity, timestamp. The receipts are retained with the same retention as action receipts.
3. **Rotation SLOs are measured and reported.** Target: 99% of rotations complete within the credential's lifetime (so no agent is ever running with an expired credential). Breaches are tracked; repeated breaches trigger a readiness-record refresh for affected agents.

## The running example — `billing-assist-01`

Credential rotation for `billing-assist-01`:

- SPIFFE SVID: `spiffe://corp.example.com/billing-assist-01`, rotated every 3600 seconds by the SPIRE agent on the runtime node. Two-week audit shows rotation success rate 100%; no gap exceeds 10 seconds.
- OAuth tokens: issued at tier-2 — 15 minutes access, 1 hour refresh, DPoP sender-constrained. Average token-exchange chain depth: 2 (SVID → tool-gateway-audience, tool-gateway-audience → Stripe-audience).
- Vendor keys: Stripe is on rotation via Stripe's restricted-key rotation API, 24-hour lifetime. Snowflake is on JWT-based key-pair rotation with 24-hour JWT lifetime.
- Break-glass: issued once (2026-12-11, `bg-2026-12-11-7421`). SPIRE outage in us-east-1; 4-hour Stripe restricted key issued to Alex Ng, scope narrowed to `invoices:read`, auto-destructed on schedule, post-event review 2026-12-12 identified a SPIRE partition replica misconfiguration that was fixed.

That is the governance footprint we expect.

## Anti-patterns

- **"We'll rotate quarterly."** 90 days is not short. A compromise window of 90 days is effectively indefinite. Rotate every hour unless there is a specific documented reason not to.
- **"Break-glass is held in the shared engineering vault."** A shared vault is a normal vault. Break-glass is separate, HSM-sealed, independently audited, auto-destructing.
- **"We'll give the agent the break-glass credential."** No. Break-glass is held by a human. If the agent can ask for it, the agent can leak it.
- **"The rotation receipts are debug logs."** They are audit material. Retain them accordingly. Rotation receipts are the only way to answer "when did this credential actually change?" in a post-incident review.
- **"Vendor X doesn't support rotation; we'll live with it."** Not a governance answer. Either break-glass with the full discipline, or do not integrate, or push the vendor. "Live with it" is how NHI7 wins.

## What this chapter does NOT cover

- *How OAuth 2.1 tokens are actually minted and sender-constrained* — [mod-302 chapter 4](../mod-302-non-human-identity-and-oauth-21-for-agents/04-sender-constrained-tokens-dpop-and-mtls.md).
- *How SPIFFE SVIDs are attested and issued at the platform layer* — [mod-302 chapter 7](../mod-302-non-human-identity-and-oauth-21-for-agents/07-spiffe-svids-as-workload-identity-substrate.md).
- *The policy that denies a request for a credential outside purpose* — [mod-303](../mod-303-authorization-and-policy-as-code-for-agents).
- *The decommission fan-out that revokes everything on retirement* — [chapter 7](07-decommission-and-revocation-runbook.md).

## Summary

- Short-lived credentials are the default: SPIFFE SVID 1-hour baseline, OAuth access tokens ≤ 1 hour and tier-dependent, sender-constrained for tier-1 / tier-2.
- Long-lived secrets are categorically banned — > 24 hours lifetime without rotation is a rule violation, not a convenience.
- Break-glass is the controlled exception. Human-held, time-boxed, scope-narrowed, dual-signed, stored in an independent HSM-sealed vault with auto-destruct, reviewed within 24 hours.
- The rotation infrastructure is itself governed: rotator identity, rotation receipts, rotation SLOs. Receipts are audit material with full retention.
- This closes two OWASP NHI Top 10 entries directly: NHI1 Improper Offboarding (covered also by chapters 5 and 7) and NHI7 Long-Lived Secrets.

Continue to [chapter 7](07-decommission-and-revocation-runbook.md) for the decommission and revocation runbook — what gets torn down when an agent retires, and what evidence proves it.
