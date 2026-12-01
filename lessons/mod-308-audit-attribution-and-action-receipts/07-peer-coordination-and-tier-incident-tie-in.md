# Peer coordination, tier tie-in, and incident-tripwire wiring

> **This chapter answers:** the audit plane spans this role, the platform engineer's collector pipeline, the SRE's storage substrate, and the evaluation engineer's release-assurance consumer — where exactly does each peer's work meet, which decisions belong to this role, which do not, and how do the tier from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) and the tripwire from [mod-309](../mod-309-agent-incident-response) bind onto the audit records this module produces?

## The four roles at the audit plane

The audit plane is a shared substrate. Four roles operate on it; each role owns a distinct artefact. Mistaking the boundary produces an audit plane that nobody owns in practice — the compliance officer thinks the SRE has the retention, the SRE thinks the platform engineer wrote the schema, the platform engineer thinks the governance engineer should configure the collector.

The explicit division:

| Role | Level | Owns | Does NOT own |
|---|---|---|---|
| **`ai-agent-governance-engineer`** (this role) | 30 | Schema, retention policy, access matrix, sample query library, receipt shape, extension events, chain-head anchoring policy, egress controls | Collector configuration, storage substrate, index operation, baseline operation |
| **`agent-platform-engineer`** (peer) | 40 | OpenTelemetry collector, ingestion pipeline, stream routing, hot-index projection, OTLP exporters, stream backpressure | Schema, retention floor, access policy, chain integrity semantics |
| **`ai-infra-sre`** (peer) | 35 | Storage reliability (WORM enforcement, object lock), retention enforcement at the substrate, index availability, backup/restore, DR | Business content access, retention policy choice, access role matrix |
| **`ai-evaluation-engineer`** (peer, consumer) | 35 | Release-assurance audit trail (sampled sessions across one release candidate), gating evidence, long-term evaluation history | Receipt schema, retention policy, audit emission at runtime |

### Who writes what

The split is deliberate and legible:

- **Schema and policy are stationary.** They are versioned documents. They change on a controlled cadence; the governance engineer owns them.
- **Infrastructure and pipeline are operational.** They respond to traffic, availability, cost. The platform engineer and SRE own them.
- **Consumption is downstream.** The evaluation engineer consumes without writing back.

A governance engineer who writes the collector configuration has quietly become a platform engineer and lost the oracle discipline — when the audit stream drops events, the responsibility is unclear. A platform engineer who writes the retention floor has similarly stepped outside their scope; retention is a regulatory question answered by the governance engineer's crosswalk to [mod-311](../mod-311-regulatory-mapping-for-agents).

The division is enforced by **artefact ownership** — each role's PRs touch a specific tree of files. This role writes under `audit-plane/policy/`, `audit-plane/schema/`, `audit-plane/queries/`; the platform engineer under `audit-plane/pipeline/`; the SRE under `audit-plane/infra/`.

## The handoff shape

Three handoffs matter day-to-day.

### To the platform engineer — the pipeline receipt

The governance engineer delivers the pinned **telemetry profile** document to the platform engineer. The profile names:

- The pinned revision of the OpenTelemetry GenAI semantic conventions ([chapter 1](01-opentelemetry-genai-semantic-conventions.md)).
- The supplementary attributes (`agent.*`, `policy.decision.*`, `aicg.*` events).
- The content-recording level per event per tier.
- The schema-validator configuration (the JSON Schema against which the collector validates receipts).
- The partition key convention (`(fleet, date)` or `(tier, date)`).
- The witness emission cadence and the signing key for chain-head attestations.
- The egress-control matrix — which exports to which sinks under which conditions.

The platform engineer wires the collector against the profile, implements the schema validation at ingest, and posts chain-head witnesses on the cadence. The platform engineer does **not** choose the retention windows, the access roles, or the schema itself.

A failure in the pipeline — dropped events, broken exporters, late witnesses — is the platform engineer's incident. A failure in the schema — a new field needed, a renaming, a validation-rejecting known-good receipt — is the governance engineer's revision.

### To the SRE — the retention policy

The governance engineer delivers the **retention matrix** to the SRE:

- The regulatory floor per jurisdiction and per record class (from [mod-311](../mod-311-regulatory-mapping-for-agents)).
- The tier default per tier (from [mod-307 ch 5](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md)).
- The incident-hold protocol — which record IDs enter legal hold, which unflag it, who authorises.
- The eviction policy — when the retention window elapses, what the eviction record looks like, where tombstones land.

The SRE wires the substrate — S3 Object Lock Compliance / GCS Bucket Lock / Azure Immutable Blob — against the matrix. The SRE is responsible for *the storage behaving correctly*; the governance engineer is responsible for *the matrix being correct*.

A failure in enforcement — an eviction that should not have fired, a legal hold that did not propagate, an object written without Compliance mode — is the SRE's incident. A failure in policy — the matrix doesn't reflect a new jurisdictional obligation — is the governance engineer's revision.

### From the evaluation engineer — the release-gate query shape

The evaluation engineer consumes the audit stream for release-assurance audit trails. Their asks:

- **Sample a cohort of sessions** scoped to one release candidate — typically by `agent.version` or `agent.build`.
- **Pull the receipts and associated spans** for the cohort.
- **Correlate the release candidate's receipts with the baseline from the prior release** — did approval denial rates change, did policy-decision distributions shift, did tool-fence excursions appear?

The query shape is the trace-level / aggregate projection from [chapter 6](06-query-interfaces.md), scoped to the cohort's build hashes. The governance engineer's artefact is the **cohort-sampling query template** — the evaluation engineer parameterises it with the release candidate's build hash.

The boundary: the evaluation engineer is a *read consumer*. They do not write to the audit plane. Their own release decisions produce their own records in their own tracking system; the audit plane sees them as a reader, not as an emitter.

## Tier tie-in — how the classification record binds to audit

Every receipt and span carries `agent.tier` from the JWT claim set ([chapter 5](05-jwt-act-may-act-claim-flow.md), [mod-302 ch 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md)). The claim derives from the classification record ([mod-307 ch 2](../mod-307-agent-risk-classification-and-deployment-tiering/02-four-axis-classification-scheme.md)), which keys off `(agent.id, agent.version, agent.deployment)`.

The tier is the **primary knob** by which the audit plane configures itself per agent:

- **Content-recording level** (verbatim / hash / none) — tier-driven per the tier profile ([mod-307 ch 5](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md)).
- **Retention window** — tier default + regulatory floor.
- **Receipt emission policy** — which action classes emit receipts versus pass through un-receipted.
- **Replay requirement** — which tiers require model-plan replay capability.
- **Anomaly baseline** — the deviation baseline is tier-specific.
- **Query access** — a regulator asking "tier-1 agents" is an index query, not an organisational discussion.

### Tier changes land as audit events

[mod-307 chapter 7](../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md) names the tier-change gate; one of its three downstream emissions is the audit event. The shape:

```yaml
record_type: aicg.tier.change
record_id: tc-01HAZ...
agent:
  id: billing-assist-01
  version: 2026.12.1
  deployment: prod-us-east-2
before:
  tier: T2
  classification_ref: cls-2026-10-01-a
after:
  tier: T1
  classification_ref: cls-2026-12-01-b
trigger:
  kind: capability_expansion
  detail: "mcp://banking/payment.transfer added to fence"
approvers:
  - sub: carol@company.com
    role: refund-ops-lead
    decided_at: 2026-12-01T09:00:00Z
  - sub: dan@company.com
    role: finance-manager
    decided_at: 2026-12-01T09:01:30Z
effective_at: 2026-12-01T09:05:00Z
risk_register_handoff_ref: rrh-01HAZ...
signature:
  alg: ES256
  kid: tier-change-gate-2026-11
  value: MEUCIQD...
```

The tier-change record enters the audit plane like any other — hash-chained, retained, witnessed. The downstream propagation — new tokens carrying the new `agent.tier` claim, new policy bundles compiled against the new tier, new retention and content-recording policy applied to future records — happens outside this module; the audit plane simply records that the change occurred and when.

### Reconciling tier mismatches

A failure mode the audit plane catches: a token carrying `agent.tier=T2` arriving at the PEP for an agent whose current classification record is `T1`. The PEP refuses to emit the receipt and lands an `aicg.audit.refusal` with a tier-mismatch reason code. This is one of the specific refusals named in [chapter 5](05-jwt-act-may-act-claim-flow.md); it indicates the AS is issuing stale tier claims — a configuration drift between the AS, the registry, and the classification record.

## Incident-tripwire tie-in — how the audit plane feeds mod-309

The audit plane is the source of truth that incident response draws from. Four record types fire tripwires in [mod-309](../mod-309-agent-incident-response):

### 1. `aicg.audit.refusal` records

Any refusal — tier mismatch, signature failure, `cnf` without matching DPoP proof, unresolved `act` chain — is a tripwire input. A single refusal is a configuration event; a rising rate of refusals is a potential compromise.

### 2. `aicg.anomaly.finding` records

Every anomaly finding from [chapter 6](06-query-interfaces.md) is a candidate tripwire. The tripwire policy (owned by this role in [mod-309](../mod-309-agent-incident-response) chapter alignment) names which finding rules open incidents automatically and which merely alert.

### 3. `policy.decision` records with `deny_with_tripwire` outcomes

The policy layer can mark a specific deny as a tripwire-worthy event. Example rule: "tier-1 agent attempting an action outside its fence → deny AND open incident." The outcome on the decision span carries the tripwire flag; the audit plane propagates to [mod-309](../mod-309-agent-incident-response).

### 4. `aicg.tier.change` records

Tier-upward changes (T2 → T1) fire tripwires because they indicate an elevated-risk condition even when approved. The tripwire opens an incident of class "tier-expansion review" with the audit record as the primary artefact. Tier-downward changes (T1 → T2) do not; they are informational.

### The tripwire record shape

A tripwire firing lands as:

```yaml
record_type: aicg.tripwire.fired
tripwire_id: tw-01HAZ...
source_record_type: aicg.anomaly.finding
source_record_id: af-01HAZ...
incident_class: fence_excursion
severity: high
fired_at: 2026-12-01T10:43:00Z
incident_opened_ref: inc-2026-12-01-003
signature: ...
```

The incident response runbook from [mod-309](../mod-309-agent-incident-response) reads the tripwire record, walks back to the source record, assembles the reproduction bundle ([chapter 4](04-reproduction-bundles.md)), and proceeds with its runbook steps. The audit plane sees everything the incident responder does as access records.

## The receipt → tripwire → bundle flow

A worked flow across the module-boundary:

1. Billing-assist-01 proposes a payment transfer. The PDP evaluates; the agent's token carries `authorization_details.max_amount_eur = 500`; the proposed transfer is €750. The PDP denies with reason `authorization_details.exceeded`.
2. The denial lands as a `policy.decision` record with `outcome=deny_with_tripwire`.
3. The audit plane propagates to [mod-309](../mod-309-agent-incident-response) — an `aicg.tripwire.fired` record opens incident `inc-2026-12-01-003` of class `scope_overreach`.
4. The SOC's anomaly detector additionally notices a 5σ spike in `deny_with_tripwire` outcomes for the `customer-ops` fleet over the last 10 minutes (seven agents, similar pattern). An `aicg.anomaly.finding` opens a second tripwire — `coordinated_scope_overreach` — and escalates to a fleet-wide deadman ([mod-306 ch 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md)).
5. The deadman firing lands as another audit record.
6. The incident responder opens the bundle for `inc-2026-12-01-003`; the assembler produces the full reproduction bundle for each of the seven agents' triggering sessions.
7. Investigation finds a prompt-injection attempt in a common upstream data source. The fix is applied; the tripwire closure lands as `aicg.tripwire.closed` records; the deadman is reset after review.
8. Every record above is hash-chained into the audit stream; every reader of every bundle emits an `aicg.audit.access` record.

The audit plane is the spine of the whole response. Every module referenced above — 303, 304, 305, 306, 307, 309 — contributes a record; this module is where they land and compose.

## Evaluation-engineer tie-in — release-gate shape

The evaluation engineer reads the audit stream to produce the release-gate decision for a new agent build. Their questions:

- Across a sample of production sessions on the candidate build, how do the approval-denial rate, fence-excursion rate, and deadman-firing rate compare to the prior build's baseline?
- Among the sample, are any `aicg.audit.refusal` records of a class not seen in the prior build?
- What is the distribution of model-plan-replay fidelity on the candidate build versus the prior build (a shift toward lower fidelity is a signal the candidate's outputs are becoming less reproducible)?

The audit plane serves these as scoped aggregate queries against `(agent.build, emitted_at)`. The evaluation engineer publishes the release-gate decision in their own system; the governance engineer's audit plane *supplies the evidence* without having to know the release-gate ruleset.

## The project-303 end-to-end composition

The capstone in [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) is where this chapter's handoffs become one end-to-end deliverable. The audit-plane slice of the capstone:

- The agent fleet emits spans and events per the GenAI conventions + organisation extension.
- Every high-consequence action emits a signed receipt.
- Every receipt lands in the hash-chained, retention-bound, WORM-backed audit store.
- Every receipt is addressable by API; three reader surfaces are served.
- Every tier change emits an audit record; every tripwire fires through the audit plane.
- Every regulator or incident request produces a signed reproduction bundle with the fidelity ladder from [chapter 4](04-reproduction-bundles.md).

That composition is the governance deliverable. It is auditable as a whole: a regulator given a single receipt can walk the full chain, the bundle, the delegation, the policy decision, the consent, the approval, and arrive at a decision about compliance without further information from the organisation.

## Anti-patterns

- **"The platform engineer configures the retention."** Retention is a governance decision (regulatory floor + tier default + incident hold). The platform engineer configures the pipeline to respect the retention; they do not choose it.
- **"The SRE chooses the storage substrate."** The SRE operates the substrate. The *class* of substrate (WORM / append-only / indexed) is dictated by the receipt's retention and integrity properties, which this role writes.
- **"The evaluation engineer writes receipts for their release gates."** The evaluation engineer is a reader, not an emitter. Their release-gate output is their own record; the audit plane sees them read.
- **"The tier field is carried in a header for performance."** Tier is in the JWT. A header is forgeable; the receipt derived from a header is not trustworthy.
- **"Tier-change records land in an HR spreadsheet."** Tier-change is an audit event. It lands in the audit plane with the same discipline as every other record.
- **"The tripwire opens the incident in Slack."** The tripwire opens the incident in the audit plane *and* notifies Slack. The audit record is the source of truth; Slack is the channel.
- **"The reproduction bundle is the incident deliverable; the audit plane doesn't need an audit of bundle assembly."** The assembly request is itself an access event. A reproduction bundle delivered without a request record is a control gap.

## What this chapter does NOT cover

- **The specific tier definitions** — [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering).
- **The specific incident runbooks** — [mod-309](../mod-309-agent-incident-response).
- **The regulatory crosswalk (EU AI Act, GDPR, sectoral)** — [mod-311](../mod-311-regulatory-mapping-for-agents).
- **The cross-functional programme design** — [mod-312](../mod-312-cross-functional-agent-governance-program).
- **The evaluation-engineer's gate design** — the [`ai-evaluation-engineer`](../../ai-evaluation-engineer-learning) peer track.

## Summary

- Four roles meet at the audit plane: this role (schema, policy, access matrix), `agent-platform-engineer` (collector, pipeline), `ai-infra-sre` (storage substrate, retention enforcement), `ai-evaluation-engineer` (release-gate reader).
- Artefact ownership is encoded by directory trees — `audit-plane/policy/`, `audit-plane/schema/`, `audit-plane/queries/` are this role's; `pipeline/` and `infra/` are the peers'.
- Three handoffs: telemetry profile → platform engineer; retention matrix → SRE; cohort-sampling query template ← evaluation engineer.
- Tier ties in through `agent.tier` on every record; tier changes land as audit events; the audit plane catches tier mismatches as refusals.
- Tripwires fire from `aicg.audit.refusal`, `aicg.anomaly.finding`, `policy.decision` with `deny_with_tripwire`, and `aicg.tier.change` records into [mod-309](../mod-309-agent-incident-response).
- The end-to-end composition — receipt → chain → bundle → incident — is the capstone of [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/).

This closes the module. The five exercises walk the artefacts; the capstone composes them against a single regulated use case.
