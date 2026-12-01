# The PDP / PEP split for the agent authorization plane

> **This chapter answers:** where in the agent stack does the authorization *decision* actually live, where does the *enforcement* happen, and how does [NIST SP 800-207 Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) name the pieces so that the rest of this module can refer to them without ambiguity?

## Why this split matters before any policy is written

In 2026 it is still surprisingly common to find agent codebases where the authorization decision is inlined — a conditional in the tool-dispatch handler, a check in the MCP server, an LLM-generated "is this allowed?" string. Each of those is a policy decision made at an enforcement point, which is the definition of **policy fragmentation**. Fragmentation produces two guaranteed failures:

1. **Drift** — two call-sites that should answer the same policy question answer it differently because they evolved separately.
2. **Unauditability** — "why was this action allowed?" has no single source of truth; the auditor has to reconstruct the decision from logs that may or may not have recorded the inputs.

[NIST SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) is the Zero Trust Architecture standard that names the split that fixes both failures. Every chapter that follows — Rego in chapter 3, Cedar in chapter 4, OpenFGA in chapter 5, RAR in chapter 6, step-up in chapter 7, CAEP in chapter 8 — presupposes the roles defined here.

## The reference architecture

NIST SP 800-207 §3.2 defines the logical components of a Zero Trust access decision. Three are load-bearing for this module:

- **PDP (Policy Decision Point)** — the component that evaluates policy and returns `allow` or `deny` with obligations. In NIST's diagram this is split further into **Policy Engine** (makes the decision) and **Policy Administrator** (executes the decision by, e.g., issuing a session token). For this module we fold both into "PDP".
- **PEP (Policy Enforcement Point)** — the component that stands in front of the resource. It receives a request, calls the PDP, and either forwards the request or returns a denial. The PEP is a dumb bouncer; it must not embed policy logic.
- **PIP (Policy Information Point)** — the sources of signal the PDP consults — identity provider, threat intel, device posture, CAEP stream, RAR server, data classification service. Every attribute the policy depends on has to come from somewhere; the PIP is that somewhere, plural.

A fourth component, **PAP (Policy Administration Point)**, is where humans (this role!) author and manage policies before the PDP loads them. Chapters 3–4 are about what you do at the PAP; chapter 9 is about the regression suite you ship with every PAP change.

```
                     ┌──────────────────────────────────┐
  ┌───────┐          │              PDP                 │
  │ Agent │          │  (Rego / Cedar / OpenFGA engine) │
  │       │          │                                  │
  │       │          │  policy-bundle (from PAP)        │
  │       │          │  data from PIPs                  │
  └───┬───┘          └──────────────┬───────────────────┘
      │                             ▲
      │                             │ query (principal, action, resource, context)
      ▼                             │
  ┌───────────────────────────┐ ────┘
  │           PEP             │
  │ (API gateway / MCP server │
  │  / tool sidecar)          │ ─── allow/deny + obligations
  └──────────┬────────────────┘
             │
             ▼
     ┌───────────────┐
     │   Resource    │
     │ (API, data,   │
     │  workflow)    │
     └───────────────┘

  PIPs (feeding the PDP):
   - IdP / token introspection
   - RAR server (chapter 6)
   - CAEP stream / SSF (chapter 8)
   - Device posture / attestation
   - Data classification service
```

## What the PDP must be able to see

To evaluate a policy for an agent request, the PDP needs five inputs:

1. **Principal** — the composite from chapter 1: `{user, agent, session, chain, purpose}`. Mostly reconstructed from the incoming JWT and the mod-302 chapter 5 claim profile.
2. **Action** — the operation the agent is attempting (`quotes:write`, `email:send`, `tool:execute`). Usually derived from the HTTP method and path by the PEP, or from the MCP tool name.
3. **Resource** — the object of the action (`doc:q4-plan`, `inbox:sales-us-east`, `customer:C-12345`). Shape depends on the action — sometimes identified by ID, sometimes by selector.
4. **Context** — environment attributes (time, IP, device posture, session step-up status, deployment tier, incident mode).
5. **Policy bundle** — the Rego / Cedar / OpenFGA policy currently in effect, versioned and signed (chapter 10).

The agent-authorization PDP sees more than the human-authorization PDP: the `chain` is specifically agent-shaped, the `agent.fingerprint` drives version-and-tier decisions, `purpose` drives narrow authorization. The input schema is part of the PAP → PDP contract; chapter 9 treats changes to it as policy-breaking.

## What the PEP must *not* do

The PEP is a bouncer, not a lawyer. Three hard rules:

1. **No policy logic in the PEP.** The PEP decides *where to send the decision request* and *what to do with the answer*, nothing more. If the PEP contains an `if subject.role == "admin"`, you have policy fragmentation.
2. **No partial evaluation in the PEP.** If the PDP replies "allow with obligations" — step-up required, log an extra field, mask these columns — the PEP enforces the obligations. It does not decide whether the obligations are "necessary enough" to honour.
3. **No cached allow decisions beyond the TTL.** Policy may have changed; CAEP (chapter 8) may have fired; the next request must re-check. Cache windows for `allow` are tight (seconds), for `deny` even tighter.

## Modes of coupling between PEP and PDP

The PDP can be deployed in three shapes. Each has latency, consistency, and blast-radius trade-offs.

### Sidecar PDP (library mode)

The PDP runs **in-process** with the PEP — the same container, the same binary. OPA supports this as [OPA as a library](https://www.openpolicyagent.org/docs/latest/integration/#integrating-with-the-go-api). Cedar's [Rust / Java / TypeScript SDKs](https://docs.cedarpolicy.com/) are designed for this.

**Pros.** Sub-millisecond decisions. No network dependency on the PDP service.

**Cons.** Policy reload is per-replica. If you have 300 agent replicas, hot-reloading a new policy requires 300 bundle pulls.

### Local PDP (sidecar, out-of-process)

The PDP runs **on the same node / pod** as the PEP, as a separate process. Communication over localhost. [OPA as a sidecar](https://www.openpolicyagent.org/docs/latest/deployments/) is the canonical pattern; so is [OPAL](https://docs.permit.io/opal/overview) for bundle distribution.

**Pros.** Low latency (localhost). Independent lifecycle from the PEP.

**Cons.** Each node needs its own bundle. Still per-replica reload.

### Remote PDP (service mode)

The PDP runs as a **shared service** that many PEPs call over the network. [AWS Verified Permissions](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html), [Permit.io](https://www.permit.io/), [SpiceDB](https://authzed.com/docs/spicedb/getting-started/installing-spicedb), and [OpenFGA](https://openfga.dev/docs/getting-started) all operate here.

**Pros.** Single policy source of truth. One place to reload; one place to read the audit log.

**Cons.** Network latency (usually 5–20 ms). PDP availability is on the critical path of every request — needs replication (chapter 10 calls out the peer boundary here).

### Which mode for agents?

The default for this role is **local PDP** — a sidecar that pulls bundles from a central PAP. It gets you one source of truth for policy, independent lifecycle from the PEP, and sub-10-ms decisions. Reach for the remote PDP mode when you need centralised data (ReBAC tuples in OpenFGA / SpiceDB cannot reasonably be replicated per-node for a real fleet). Reach for library mode only when latency is pathological and the policy surface is small.

## Where the PEPs live in an agent stack

For an agent, the PEP is not one component — it is a chain of enforcement points, each guarding a different resource class. For a typical agent request, every one of these is a PEP that must consult the PDP:

1. **The authorization server itself.** When the agent requests a token (or exchanges one), the AS is a PEP enforcing policy about whether this agent in this chain can hold this scope. Chapter 6 is about this.
2. **The orchestrator / router agent.** When the router dispatches to a sub-agent, the router is a PEP enforcing "is this sub-agent allowed to be invoked for this user for this purpose?"
3. **The MCP server (or other tool-exposing gateway).** Every tool call is a PEP decision. Chapter 4 of mod-304 teaches the MCP governance pattern; this module's chapter 3 teaches the policy that MCP's PEP calls.
4. **The resource API itself.** The final API behind the MCP server is a PEP too — it enforces attribute policies (region, tier, classification) that the MCP server cannot see on its own.
5. **The data layer.** Row-level and column-level security, if present, is a PEP downstream of the API. Policy may constrain the SQL predicate the API is allowed to issue, or mask columns at result time.

Five PEPs. **One** PDP decision per logical request, ideally — but in practice, several decision requests across the five, because each PEP sees different context. The invariant: every PEP consults the same PDP, loaded from the same PAP bundle, so the decisions are consistent.

## Obligations — the PDP speaks richer than yes/no

A mature PDP response is not just `allow | deny`. It is:

```
{
  "decision": "allow",
  "obligations": [
    {"type": "step_up_required", "acr": "urn:myorg:mfa:webauthn", "within": 300},
    {"type": "mask_columns", "columns": ["ssn", "dob"]},
    {"type": "audit_attribute", "name": "purpose", "value": "<RAR purpose>"},
    {"type": "notify", "channel": "slack://secops-alerts", "level": "info"}
  ],
  "reason": "PII access under tier 2 — mask + log",
  "policy_version": "v2026.12.1@sha256:ab12…",
  "evaluation_ms": 2.4
}
```

Obligations let the PDP delegate *how* to the PEP while retaining *what* in policy. A mature PEP implements a small set of obligations (log, mask, notify, step-up, delay) and refuses to proceed if it sees an obligation it does not understand — "fail closed on unknown obligation" is a floor requirement.

## The input contract

Every Rego / Cedar policy in the next chapters assumes the same input shape. Fix it here.

```jsonc
// PDP input — canonical schema for agent authorization requests
{
  "principal": {
    "user":   { "sub": "alice@example.com", "roles": ["sales-manager"],
                "attrs": {"region": "us-east", "department": "sales"},
                "tier": 2 },
    "agent":  { "id": "sales-agent-prod-i-04d",
                "name": "sales-agent",
                "version": "2026.12.1",
                "deployment": "prod-us-east",
                "fleet": "customer-ops",
                "tier": 2,
                "fingerprint": "sha256:cafebabe…" },
    "session":{ "id": "s_01HXK…",
                "started_at": "2026-12-01T14:03:22Z",
                "acr": "urn:mace:incommon:iap:silver",
                "step_up_status": "none",
                "ip": "203.0.113.17",
                "device_posture": "compliant" },
    "chain":  [
      { "sub": "alice@example.com" },
      { "sub": "router-agent-prod-i-07a", "iat": 1733040012 },
      { "sub": "sales-agent-prod-i-04d",   "iat": 1733040015 }
    ],
    "purpose": "draft_quote_for_requesting_user"
  },
  "action":   "quotes:write",
  "resource": { "type": "quote", "id": "Q-91221",
                "attrs": {"region": "us-east", "customer_id": "C-12345",
                          "classification": "internal"} },
  "context":  { "now": "2026-12-01T14:05:00Z",
                "deployment_tier": 2,
                "incident_mode": false,
                "rar": { "authorization_details": [/* RFC 9396 blob */] } }
}
```

Three facts about this contract:

1. **It is versioned.** The schema has a version; changes are backwards-compatible by default and require a PAP migration otherwise.
2. **It is denormalised at request time.** The PEP assembles everything. Policies should not themselves fan out to PIPs mid-evaluation — that destroys latency and auditability.
3. **It is the single contract across Rego, Cedar, and OpenFGA.** Chapter 3's Rego and chapter 4's Cedar read the same shape; chapter 5's OpenFGA check consumes a subset.

## Zero Trust tenets that pin this architecture

[NIST SP 800-207 §2.1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) lists seven tenets. Four are directly load-bearing for the agent plane:

- **Tenet 3** — "Access to individual enterprise resources is granted on a per-session basis." Every agent action is a session-scoped decision; a ten-minute-old allow is not a current allow.
- **Tenet 4** — "Access is determined by dynamic policy — including observable client identity, application / service, and other behavioural and environmental attributes." This is the ABAC pitch. Policy is *dynamic*, not table-lookup.
- **Tenet 5** — "The enterprise monitors and measures the integrity and security posture of all owned and associated assets." Device posture, agent fingerprint, recent anomalies — all inputs to the PDP.
- **Tenet 7** — "The enterprise collects as much information as possible about the current state of assets, network infrastructure and communications and uses it to improve its security posture." The audit output of the PDP feeds back into both the policy-regression suite (chapter 9) and the incident response pipeline (mod-309).

Memorise these four.

## Failure-mode discipline

Three failure modes a mature agent-authorization plane has to answer explicitly:

- **PDP unreachable.** Fail **closed**. The PEP returns `deny` with reason "PDP unreachable" and surfaces an alert. Fail-open PDPs are how agents escape their scope mid-incident.
- **Policy evaluation error.** Fail **closed**. If the Rego throws, the Cedar fails type-check at evaluation time, or OpenFGA times out — deny.
- **Obligation unknown.** The PEP refuses to proceed. An unknown obligation means the policy was written against a newer PEP contract than this PEP implements; silently dropping it would allow actions the policy intended to constrain.

The equivalent for the AS as PEP (chapter 6): if the token-exchange request cannot be evaluated, deny. If a CAEP revocation stream is in a degraded mode (chapter 8), deny new high-risk tokens until it is healthy again.

## The peer boundary with `agent-platform-engineer`

This role owns *what* the PDP decides — the policy bundle, the input contract, the obligations grammar, the regression suite. The level-40 **`agent-platform-engineer`** peer owns *how* the PDP serves — the PDP service deployment, multi-region replication, bundle distribution (OPAL or equivalent), CAEP transport (chapter 8), hot-reload mechanics, availability SLO. Chapter 10 of this module is dedicated to drawing that boundary and the handoff artifacts across it.

## What this chapter does NOT cover

- **How to write the Rego policy for the composite principal** — chapter 3.
- **How Cedar does the same thing and where it beats / loses to Rego** — chapter 4.
- **How OpenFGA / SpiceDB models graph resources** — chapter 5.
- **How RAR shapes the authorization request so the PDP has something narrow to evaluate** — chapter 6.
- **How step-up changes the PDP decision mid-session** — chapter 7.
- **How CAEP revokes already-minted authorizations within one second** — chapter 8.

## Summary

- NIST SP 800-207 names the roles — **PDP** (decide), **PEP** (enforce), **PIP** (signal), **PAP** (author). Every chapter in this module presupposes the split.
- The PDP must see the full composite principal (`user`, `agent`, `session`, `chain`, `purpose`), the action, the resource, and the context. The input contract is versioned and canonical.
- The PEP is a bouncer. No policy logic. No partial evaluation. No cached allows past the TTL.
- An agent stack has **multiple PEPs** (AS, orchestrator, MCP server, resource API, data layer) that all consult **one PDP** (logically — physically it is a replicated service).
- PDP decisions carry **obligations**, not just allow/deny — step-up, mask, log, notify. PEPs that see unknown obligations fail closed.
- Four Zero Trust tenets are load-bearing: **per-session decisions**, **dynamic policy**, **posture matters**, **collect everything**.
- **Fail closed** on PDP unreachability, evaluation errors, and unknown obligations.
- The peer boundary with `agent-platform-engineer` is drawn in chapter 10.

Chapter 3 writes the first real policy — an OPA / Rego module that answers *"this agent, acting on behalf of this user, on this resource, for this purpose, in this session, under this tier"* against the canonical input contract.
