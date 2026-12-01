# SCIM 2.0 provisioning of agent identities

> **This chapter answers:** once an agent has a non-human identity and is approved for production (chapter 4), how does that identity reach every downstream SaaS or internal system the agent actually needs to show up in — using [SCIM 2.0](https://datatracker.ietf.org/doc/rfc7644/) (RFC 7643 schema + RFC 7644 protocol) — and how do we keep the agent system-of-record authoritative so that a decommission there propagates everywhere, with no ghost accounts left behind?

## Why SCIM, and why *agent* SCIM

Agents do not operate inside a single system. A finance-support agent calls Stripe, writes to Slack, reads Snowflake, updates Zendesk, consumes a Looker dashboard. Each of those systems has its own identity model. Without a propagation story:

- The provisioning workflow for each downstream is bespoke — a connector per system, often manual, always divergent.
- Deprovisioning is the inverse of creation: if we had no standard way to create the account, we have no standard way to remove it. That is the origin of the ghost account.
- The agent system-of-record (SoR) is not authoritative; each downstream owns a fragment of truth and the aggregate is incoherent.

[SCIM 2.0](https://datatracker.ietf.org/doc/html/rfc7644) — System for Cross-domain Identity Management — is the IETF standard for exactly this problem. SCIM provisioning for *human* identities has been the norm in IAM for a decade. The thesis of this chapter is that **the same discipline applies to agent identities**, with a short list of adaptations that this role is responsible for specifying.

The three governance claims we are making about SCIM for agents are:

1. **The agent system-of-record (agent-SoR) is the SCIM source of truth.** Every downstream reflects the SoR; the SoR never reflects a downstream. Any downstream change is a drift finding.
2. **The agent's canonical identifier in SCIM is derived from the SPIFFE ID.** That links the audit plane (chapter 6, mod-302) to the provisioning plane. One identity, one chain of custody.
3. **Decommission begins in the SoR.** A SCIM `DELETE /Users/{id}` to the SoR is the authoritative event that fans out to every downstream. No side-channel offboarding.

## SCIM 2.0 in one page

SCIM is a REST + JSON protocol on top of a small, extensible schema.

- **Core schema** — [RFC 7643](https://datatracker.ietf.org/doc/html/rfc7643). Defines resource types `User` and `Group`, plus attribute types (string, boolean, decimal, integer, dateTime, binary, reference, complex, multi-valued). `User` has a standard set of attributes (userName, name, emails, phoneNumbers, active, etc.); `Group` has members.
- **Protocol** — [RFC 7644](https://datatracker.ietf.org/doc/html/rfc7644). Defines the endpoints: `GET /Users`, `POST /Users`, `GET /Users/{id}`, `PUT /Users/{id}`, `PATCH /Users/{id}`, `DELETE /Users/{id}`, plus `/Groups/*`, `/Me`, `/ServiceProviderConfig`, `/Schemas`, `/ResourceTypes`, and the `/Bulk` endpoint for batched operations.
- **Extensibility** — resources are extended with new schemas via the `schemas` array on the resource and by publishing schema definitions under `/Schemas`.

For human provisioning, the standard `User` is adequate. For agent provisioning, we extend.

## The agent SCIM schema

We extend the `User` resource with an agent-specific schema. The `schemas` array carries both URIs; downstream SCIM servers see a `User` with agent extensions. Downstreams that do not understand the extension still get a basic `User` and will provision an account; downstreams that understand it can apply agent-aware policy.

Schema URI (example): `urn:ietf:params:scim:schemas:extension:agent:2.0:Agent`

An example `POST /Users` payload for `billing-assist-01`:

```json
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:User",
    "urn:ietf:params:scim:schemas:extension:agent:2.0:Agent"
  ],
  "userName": "agent-billing-assist-01@corp.example.com",
  "externalId": "spiffe://corp.example.com/billing-assist-01",
  "name": {
    "formatted": "Billing Assist 01 (agent)"
  },
  "displayName": "Billing Assist 01 (agent)",
  "active": true,
  "userType": "non-human",
  "emails": [
    {"value": "billing-assist-01-alerts@corp.example.com", "primary": true}
  ],
  "urn:ietf:params:scim:schemas:extension:agent:2.0:Agent": {
    "agentId": "billing-assist-01",
    "agentVersion": "1.0.0",
    "nonHumanIdentityKind": "ai-agent",
    "spiffeId": "spiffe://corp.example.com/billing-assist-01",
    "agentSoRRef": "https://agent-sor.corp.example.com/agents/billing-assist-01",
    "ownerTeam": "finance-eng",
    "technicalOwner": "alex.ng@corp.example.com",
    "productOwner": "j.okafor@corp.example.com",
    "riskOwner": "dpo-finance@corp.example.com",
    "tier": 2,
    "intakeRef": "intake/billing-assist-01@v1",
    "certificationRef": "cert/billing-assist-01@v1",
    "certificationExpiresAt": "2027-05-18T10:00:00Z",
    "dataDomains": ["customer_billing_metadata", "pricing_catalog"],
    "residency": {"regions": ["US", "EEA"], "prohibited": ["RU", "KP", "IR"]},
    "productionReadinessRef": "readiness/billing-assist-01@v1",
    "allowedActionsHint": "read-only in billing; summarise in slack",
    "escalationChain": [
      "pagerduty:finance-eng-primary",
      "director-finance-eng@corp.example.com",
      "dpo-finance@corp.example.com"
    ],
    "decommissionRunbookRef": "runbooks/billing-assist-01/decommission@v1"
  }
}
```

A few conventions make this concrete.

- **`externalId`** is the SPIFFE ID. That is the link between the audit plane and the provisioning plane. A downstream SaaS that returns `externalId` on list / get operations lets us reconcile without ambiguity.
- **`userType: "non-human"`** is the canonical SCIM signal that this is not a human user. SaaS targets with agent-aware policy (bot-facing access policies, non-interactive MFA bypass, specialised audit classes) read this attribute.
- **`active: true`** is a boolean that the SoR writes. Setting `active: false` is the soft-decommission trigger; `DELETE` is the hard-decommission trigger. [Chapter 7](07-decommission-and-revocation-runbook.md) covers both.
- **`agentSoRRef`** is the back-pointer so that any downstream — whether a human IAM reviewer or an automated reconciler — can click through to the authoritative record.
- **`certificationExpiresAt`** is stamped by the SoR when the SCIM `POST` is issued; downstreams with agent-aware policy can enforce auto-disable past this date. Downstreams without agent-aware policy do not look at it, but the reconciler we author (below) does.

## Designing the SCIM extension schema — what we specify

As the governance engineer, we author the SCIM extension schema. Fields we consider load-bearing enough to be mandatory in the extension:

| Attribute | Required | Mutability | Reason |
|---|---|---|---|
| `agentId` | yes | immutable | links back to the registration record |
| `nonHumanIdentityKind` | yes | readOnly | discriminator — `ai-agent`, `service-account`, `workload`, etc. |
| `spiffeId` | yes | immutable | binds audit and provisioning planes |
| `agentSoRRef` | yes | readOnly | back-pointer |
| `ownerTeam` | yes | readWrite | owner changes over the agent's life |
| `technicalOwner` | yes | readWrite | personal owner |
| `riskOwner` | yes | readWrite | DPO or equivalent |
| `tier` | yes | readWrite | gated change — tier upgrade triggers re-cert |
| `intakeRef` | yes | immutable (per version) | registration pointer |
| `certificationRef` | yes | readWrite | re-cert updates this |
| `certificationExpiresAt` | yes | readWrite | enforces expiry |
| `dataDomains` | yes | readWrite | gated change |
| `residency.regions` | yes | readWrite | gated change |
| `productionReadinessRef` | yes | readWrite | updates on refresh |
| `decommissionRunbookRef` | yes | readWrite | — |

Publishing this under `/Schemas` on the SoR's SCIM endpoint is the mechanism that lets agent-aware downstreams discover and validate the extension.

<!-- needs-research: current SCIM working-group draft on non-human identity extension schemas (e.g. the IETF scim working group's SCIM for machine identities drafts) — align the extension URI naming to whatever stabilises. -->

## Keeping the agent-SoR authoritative

Authoritativeness is not a slogan; it is a set of specific behaviours. The SoR is authoritative when:

1. **Every provisioning event originates in the SoR.** A `POST /Users` to a downstream is initiated by the SoR's connector, not by the downstream's admin console. An account created out-of-band in a downstream is a finding; the reconciler surfaces it.
2. **Every attribute update is pushed from SoR → downstream.** No `PATCH` goes the other way. If a downstream's local attribute drifts (e.g., a human admin changed `active` to `true` in a downstream), the reconciler resets it.
3. **Decommission is a `DELETE` in the SoR, not in a downstream.** The SoR fans out `DELETE /Users/{id}` to every target with a confirmation per target.
4. **The SoR's record is the signed, retained artefact.** Downstreams can log provisioning; the SoR retains the canonical truth.

The three mechanisms that implement authoritativeness:

### A — push connectors

For each downstream SaaS, a connector authored by the platform engineer talks SCIM to that SaaS. The connector is a function of the SoR record; it does not accept writes from the SaaS. Many commercial SaaS targets (Okta, Microsoft Entra, AWS IAM Identity Center, Snowflake, Slack, Zendesk, Zoom, Looker, Databricks) expose SCIM endpoints natively.

### B — the reconciler

A reconciler job (hourly or more frequent for tier-1) iterates every downstream, lists accounts matching the SoR's agent namespace, and diffs against the SoR. Three classes of finding:

- **Orphan downstream account** — the account exists downstream but has no match in the SoR. Candidate for deletion.
- **Drifted attribute** — the attribute in the downstream differs from the SoR. Push the SoR's value; log the drift.
- **Orphan SoR record** — the SoR has an active record that one or more downstreams don't have an account for. Push `POST /Users` to the missing downstream(s).

The reconciler emits a reconciliation receipt per target per cycle. These receipts are the evidence we audit against when a question is "did the SoR actually propagate?"

### C — the decommission fan-out

Covered in detail in [chapter 7](07-decommission-and-revocation-runbook.md). Headline: the SoR's `DELETE` cascades to every target, with a signed receipt per target. A target that cannot delete (vendor refusal, legal hold) enters an escalation path; the decommission does not complete until the exception is resolved.

## Target-set model

Each agent carries a declared **target set** — the ordered list of SaaS and internal systems to provision into. It is stored on the SoR record and is separate from the SCIM payload (though you could put it in the extension; keeping it alongside the readiness record is cleaner).

Example target set for `billing-assist-01`:

```yaml
scim_target_set:
  agent_id: billing-assist-01
  targets:
    - name: snowflake
      scim_endpoint: https://corp-prod.snowflakecomputing.com/scim/v2/
      scope_granted_on_create: "role=BILLING_READ"
      decom_grace_hours: 0
    - name: looker
      scim_endpoint: https://looker.corp.example.com/api/4.0/scim/v2/
      scope_granted_on_create: "group=finance-read"
      decom_grace_hours: 0
    - name: slack-finance
      scim_endpoint: https://api.slack.com/scim/v2/
      scope_granted_on_create: "workspace=finance; channels=#finance-support"
      decom_grace_hours: 72                             # allow in-flight messages to settle
    - name: zendesk-finance
      scim_endpoint: https://corp.zendesk.com/api/v2/scim/
      scope_granted_on_create: "role=light_agent; group=finance-support"
      decom_grace_hours: 24
```

The target set is reviewed at readiness-gate time (an additional sub-item of checklist item 4 would be perfectly reasonable). Adding a target later is a lifecycle event — it may trigger re-certification if it changes the data flow.

## Propagation failure modes

Propagation is a distributed-systems problem. Expect failures. The modes to design for:

1. **Downstream returns 429 / 5xx.** Retry with backoff; after a bound, escalate. The SoR state remains "pending-provision" for that target; the agent is not promoted to `live` until all targets are green.
2. **Downstream's SCIM dialect is non-compliant.** Some vendors return `id` in the URL path but not in the body; some use `displayName` where SCIM expects `name.formatted`; some reject `userType: non-human` because they hard-code `User` or `Service Account` classes. The connector handles dialect quirks; the governance record notes them in a per-target `dialect_notes` field so a successor engineer knows.
3. **Downstream has no SCIM.** Some targets don't expose SCIM at all. Options: (a) use the vendor's provisioning API with a connector that produces SCIM-shaped receipts (so the audit trail is uniform); (b) manual provisioning with a signed manual-provisioning record (carefully — manual is where offboarding fails). Prefer (a) and push vendors toward native SCIM support.
4. **Downstream strips the `externalId` on return.** Without `externalId` the reconciler cannot map downstream accounts back to SoR records. Insist on `externalId` retention; if the vendor refuses, store a `displayName` convention (e.g., `agent-<agentId>`) that the reconciler parses — but recognise the fragility.
5. **Downstream enforces its own decommission policy** (e.g., "we'll delete the account after 90 days of inactivity"). This can create ghosts if the SoR's `DELETE` is "accepted" but the actual deletion is delayed. The reconciler re-asserts `DELETE` on the retention period; the exception is logged.

## Monitoring + SLOs

For the readiness record (chapter 4 item 4 on observability, extended) the SCIM plane needs:

- **Provisioning SLO.** Time from SoR record creation to all-targets green. Tier-1: 15 minutes. Tier-2: 1 hour. Lower tiers: 24 hours.
- **Reconciliation cadence.** Hourly for tier-1 and tier-2; daily otherwise.
- **Decommission SLO.** Time from SoR `DELETE` to all-targets receipted `DELETE` complete. Tier-1: 15 minutes. Tier-2: 1 hour. Lower: 24 hours. Tier-1 breach is a tabletop-worthy drill.
- **Drift budget.** The reconciler's drift findings per week per agent. A sudden spike is a misconfiguration or a malicious human admin touching downstream directly.

## Group management

SCIM `Groups` are the right model for role-based membership. An agent's downstream role is typically "add to this group" rather than "assign this permission set directly." Groups are also the surface where human-and-agent access can be side-by-side audited — the finance-support team's `Group` has humans and this agent as members. Membership changes are SCIM `PATCH /Groups/{id}` operations.

Governance point: an agent's group memberships should track the SoR's declared target set. If a downstream human admin adds the agent to additional groups, the reconciler surfaces the drift and resets.

## The running example — `billing-assist-01`

`billing-assist-01`'s SCIM lifecycle from the chapter-1 example:

- **Provision (readiness → live).** SoR issues `POST /Users` to Snowflake, Looker, Slack, Zendesk. Each returns `201 Created` with an `id`; the connector stores the per-target `id`. The reconciler confirms all four within 15 minutes; the state transitions `production-ready → live`.
- **Mid-lifecycle attribute change.** `riskOwner` changes from `dpo-finance@corp.example.com` to `dpo-finance-emea@corp.example.com` as team structure changes. SoR issues `PATCH /Users/{id}` with the new value to each target that includes `riskOwner` in its downstream policy. Receipts collected.
- **Mid-lifecycle drift.** A Slack admin mutes the agent's account in Slack directly (not via SoR). The reconciler sees the drift (`active: false` in Slack vs `active: true` in SoR) and either (a) resets Slack to SoR, if the policy is "SoR wins," or (b) flips the SoR to `active: false` and re-fans-out, if the policy is "any mute is authoritative." The governance engineer chooses per tier and target class; whichever direction, the reconciler acts deterministically.
- **Decommission.** SoR issues `DELETE /Users/{id}` to each target with grace hours per target. Receipts collected within the decommission SLO. [Chapter 7](07-decommission-and-revocation-runbook.md) is the full runbook.

## The peer boundary

- **`agent-platform-engineer` (level 40)** implements the SoR, the connectors, and the reconciler. They choose libraries (e.g., a SCIM server library per language), handle retries, implement the per-target dialect quirks. Their SLOs are our contract.
- **`ai-governance-analyst` (level 15)** runs the inventory view of this, flags drift findings, maintains the per-target `dialect_notes` log, and chases exceptions.
- **This role (level 30)** authors the schema extension, the target-set model, the drift-handling policy, the decommission-cascade rule, and the SLOs.

## Anti-patterns

- **"We'll use the platform's native connector per SaaS and skip SCIM."** Native connectors are fine *as implementations of* SCIM. Native connectors as *replacements for* SCIM lose the uniform receipt shape and let decommission drift per target.
- **"The agent is a workload, not a user."** Correct in concept; wrong for SCIM. Many downstreams only speak `User` on SCIM. Represent as a `User` with `userType: non-human` until the downstream adopts a dedicated workload class. `urn:ietf:params:scim:schemas:core:2.0:User` is where the ecosystem is.
- **"Open DCR for downstream SaaS is fine for agents."** No. Dynamic client registration with `open` mode on a downstream turns the agent's compromise into an ability to register arbitrary new clients. Gate the registration.
- **"We'll let the downstream's auto-delete-inactive policy handle offboarding."** The downstream's policy is not our policy. The SoR drives offboarding explicitly with a receipt.
- **"The reconciler's drift findings are noise."** No — the drift finding is the signal that someone bypassed the SoR. Drift budget is a real security signal.

## What this chapter does NOT cover

- *The authoring of the NHI itself* — [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents).
- *The credential rotation underneath the identity* — [chapter 6](06-credential-rotation-and-break-glass.md).
- *The decommission fan-out — surface by surface* — [chapter 7](07-decommission-and-revocation-runbook.md).
- *The vendor landscape for SCIM-aware agent identity platforms (Okta Agent IQ, Microsoft Entra Agent ID, SGNL, Veza, Lumos, Astrix, Oasis, ConductorOne)* — [mod-310](../mod-310-vendor-landscape-and-build-vs-buy).

## Summary

- SCIM 2.0 is the right discipline for provisioning agent identities to every downstream SaaS or internal system. RFC 7643 for schema, RFC 7644 for protocol.
- We extend the `User` resource with an agent-specific schema URI carrying the fields a governance plane needs — `agentId`, `spiffeId`, owners, tier, intake and certification refs, data domains, residency, decommission runbook pointer.
- The agent system-of-record is authoritative. The SoR issues every provisioning event; the reconciler resets drift; every attribute update flows SoR → downstream, never the reverse.
- Decommission is a SoR-initiated `DELETE` that fans out to every target with a signed receipt per target. Downstreams whose SCIM dialect is non-compliant get a shim; downstreams without SCIM get a receipt-shaped connector.
- Monitoring: provisioning SLO, reconciliation cadence, decommission SLO, drift budget. Tier-1 agents get the tightest values on each.
- Peer boundary: `agent-platform-engineer` implements; `ai-governance-analyst` operates the inventory view; this role authors the schema extension, drift policy, and SLOs.

Continue to [chapter 6](06-credential-rotation-and-break-glass.md) for credential rotation discipline — the SPIFFE SVID one-hour baseline, long-lived-secret ban, and break-glass policy.
