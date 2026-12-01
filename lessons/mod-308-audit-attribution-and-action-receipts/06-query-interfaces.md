# Query interfaces — aggregate, trace-level, anomaly

> **This chapter answers:** who asks questions of the audit plane, what shape of answer does each one need, and how is the index designed so that an auditor's aggregate roll-up, an engineer's trace walk, and the anomaly detector's deviation query all run against the same underlying records without stepping on each other's access controls?

## The three reader shapes

The audit plane has three distinct readers; their questions do not overlap. Collapsing them into one query surface produces a query layer that serves all three badly.

| Reader | Typical question | Answer shape |
|---|---|---|
| **Auditor / regulator** | "How many approvals were denied at tier-2 last quarter, broken down by fleet?" | Aggregate, roll-up, dashboard |
| **Engineer / incident responder** | "Walk session `sess-7b2c9a3f1e` from first prompt to the refund, with the full tool chain." | Trace, single-session, high detail |
| **Anomaly detector / SOC** | "Which agents deviated from their tier's expected tool-call distribution in the last 10 minutes?" | Streaming or short-window delta against a baseline |

Three readers, three shapes. Each is a distinct index and a distinct access role.

## The aggregate view — what auditors and regulators see

Aggregate queries roll up across sessions, agents, fleets, tiers, and time. The index is typically a column-oriented analytics store (ClickHouse, BigQuery, Snowflake, Druid) whose primary access is fast scan across a large population. The audit-plane's raw records (receipts, policy decisions, approval decisions, consent decisions) are projected into this index after they land in the warm store from [chapter 3](03-immutable-audit-logs.md).

### Sample aggregate questions

- **Spend by tier.** Across the last 90 days, what was the aggregate volume (in receipts emitted and in the summed `action.effect.account_debit_eur` value) per tier, per fleet? The answer frames tier-tightening decisions — if tier-2 agents handle 85% of the fleet's financial volume, the tier-2 profile is the one to pressure-test.
- **Approvals denied.** Across the last quarter, how many approval gates fired? How many were denied? What were the top deny-reason codes?
- **Consent-revocation propagation.** For every consent revocation in the window, how long between revocation and the last action admitted against the revoked consent? (This should be zero; non-zero is a control gap.)
- **GDPR Article 22 opt-out reachability.** Across all actions emitted this month, how many had `consent.gdpr_a22_opt_out == true`? Are any against automated-decision tools? (Answer should be zero.)
- **Tier distribution and tier changes.** How many agents in each tier? How many tier changes in the window, broken down by direction and by tier-change reason code?

The audit-plane's SRE and platform peers maintain the ingestion pipeline from warm store into the analytics store; this role writes the schema of the projections and the sample query library.

### Sample query — "denied approvals by fleet and tier"

```sql
-- ClickHouse-style; the shape translates to BigQuery, Snowflake, Druid.
SELECT
  agent.fleet                           AS fleet,
  agent.tier                            AS tier,
  policy_decision.outcome               AS outcome,
  count(*)                              AS n
FROM audit.receipts
WHERE emitted_at >= now() - INTERVAL 90 DAY
  AND policy_decision.outcome IN ('deny', 'approval_denied', 'approval_timeout')
GROUP BY fleet, tier, outcome
ORDER BY fleet, tier, outcome
```

The regulator's question — "show me every tier-1 agent denied an action in the last quarter and the reason code distribution" — resolves in seconds against this schema.

### The regulator surface

Regulators do not have interactive access to the analytics store. Their surface is **packaged extracts** — a scoped, signed artefact produced on request, delivered through the egress-controlled channel from [chapter 4](04-reproduction-bundles.md). The query library produces the extract; the regulator receives it; the production index is not exposed.

Typical regulator extract: a CSV + manifest covering a defined scope (one fleet, one time window, one receipt class), with a reason code dictionary and a sign-off from the audit-plane's governance owner. The extract is itself an audit event.

## The trace-level view — what engineers see

Trace queries walk one session or one action. The access pattern is unlike the aggregate — low cardinality, high depth, "walk this sub-tree of spans and events."

### Sample trace questions

- **Session walk.** "Give me every span in `sess-7b2c9a3f1e`, in time order, with the content at the tier's content-recording level."
- **Action lineage.** "For receipt `rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E`, show the full `tool_output_chain`, pulling content from the content store where available."
- **Policy decision history.** "For session S, show every policy decision, the outcome, the rules matched, and the input hash."
- **Delegation chain resolution.** "For receipt R, resolve the `act` chain to the registry — which agents, which versions, which operators."

The index is typically a search/trace store (Elasticsearch, OpenSearch, Grafana Tempo, Honeycomb, Jaeger with a long-term backend). The hot index lives here; it is rebuilt from the warm store on request (full rebuild) or continuously (streaming projection).

### Sample query — "walk one session"

```json
# OpenSearch Query DSL
{
  "query": {
    "bool": {
      "must": [
        { "term": { "session.sid": "sess-7b2c9a3f1e" } }
      ]
    }
  },
  "sort": [
    { "emitted_at": "asc" }
  ],
  "size": 10000
}
```

Or via OTLP trace storage, by `trace_id`:

```
GET /api/traces/<trace_id>
```

The trace-level reader almost always wants to *also* retrieve the content payloads — the tool inputs, the completion events — from the content store by hash. Two sources, one reader.

### Trace-level access controls

Trace-level access is scoped by **session ownership**, **fleet membership**, and **incident scope**:

- An engineer owning the `customer-ops` fleet sees traces from that fleet.
- An incident responder opens an incident ([mod-309](../mod-309-agent-incident-response)); the incident's scope names the session or receipt IDs in question; the responder sees those traces for the incident's duration.
- A cross-fleet trace walk requires an elevated grant (break-glass, [mod-306 ch 7](../mod-306-human-in-the-loop-and-delegation/07-override-hierarchy-and-post-hoc-review.md)) — the grant itself is an audit event.

A reader whose trace walk pulls content (tool inputs / outputs, completion events verbatim) activates the content-store access controls — the content may be redacted or decrypted based on the reader's clearance.

## The anomaly view — what the detector sees

Anomaly queries measure deviation from a baseline. The baseline is per-tier, per-fleet, per-agent-class, per-tool-class. The index is streaming (Kafka Streams, Flink, ksqlDB, Materialize, or a Prometheus / VictoriaMetrics time-series for rate-based anomalies) or short-window (ClickHouse over the last 10 minutes).

### Sample anomaly questions

- **Deviation-from-tier.** A tier-2 agent whose approval-gate firing rate suddenly exceeds the tier-2 median by 3σ. Trigger the incident-response tripwire ([mod-309](../mod-309-agent-incident-response)) and, if the deviation persists, escalate to deadman firing ([mod-306 ch 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md)).
- **Tool-fence excursion.** A tool call appears in the trace that is not in the agent's declared fence. The fence is a hard-coded set; an excursion is an escape — fire immediately.
- **Scope widening.** The `authorization_details` on the token exceeds the agent's historical scope distribution. Reconcile against the policy bundle; alert if the bundle itself does not intend this widening.
- **Delegation-chain anomaly.** A chain with a new agent in it that does not appear in the registry.
- **Policy-decision-rate spikes.** A fleet-wide 5σ spike in `policy.decision.outcome=deny` is a jailbreak signal.
- **Cross-session identity reuse.** The same `jti` reused across sessions — a replay attempt.
- **Content-hash collision.** A tool output's hash matches a known-bad payload fingerprint (prompt-injection corpus, leaked secret pattern).

### The baseline is a tier property

The baseline for "what is normal for a tier-2 agent in the customer-ops fleet at midday US-ET" is a tier-level property. The governance engineer writes the baseline definition; the SOC (or the AI-SRE peer) runs the comparator. Baselines decay — a tier-2 agent that was deployed last week has a baseline too short to be useful. The anomaly detector is deliberately conservative for the first retention-window of an agent's deployment and tightens as the baseline accumulates.

### Anomaly detector outputs are themselves audit events

Each detector finding is an `aicg.anomaly.finding` record with:

- The rule that fired.
- The subject (agent ID, session, fleet, tier).
- The measurement that triggered the fire.
- The baseline the measurement compared against.
- The resulting action (tripwire opened, escalation sent, deadman fired).

Findings are audit records in the same substrate as receipts. The audit trail of the detector is the same substrate it reads. [Chapter 7](07-peer-coordination-and-tier-incident-tie-in.md) covers the tie-in with [mod-309](../mod-309-agent-incident-response).

## The audit-plane query API

A single API surface fronts all three reader shapes. The URL conventions are illustrative but the shape is stable:

```
# Aggregate — projection-store backed
POST /api/aggregate/query
{
  "projection": "receipts",
  "select":  ["fleet", "tier", "outcome", "count(*) as n"],
  "where":   { "emitted_at >=": "2026-09-01", "outcome in": ["deny", "approval_denied"] },
  "group_by": ["fleet", "tier", "outcome"]
}

# Trace — hot index backed
GET /api/trace/session/{sid}
GET /api/trace/receipt/{receipt_id}
GET /api/trace/by-user/{sub}?from=...&to=...

# Anomaly — streaming projection
GET /api/anomaly/findings?from=...&to=...&rule=...
POST /api/anomaly/baselines
```

Every call lands an `aicg.audit.access` record ([chapter 3](03-immutable-audit-logs.md)). The record names the API path, the reader, the parameters, and the result row count. The record is itself queryable — allowing audit-of-audit by the independent oversight role ([mod-306 ch 7](../mod-306-human-in-the-loop-and-delegation/07-override-hierarchy-and-post-hoc-review.md)).

## Indexes by access class

Each reader has specific access needs. The indexes reflect them.

| Index | Primary query | Readers | Retention |
|---|---|---|---|
| **Receipts hot** | by `receipt_id`, by `(fleet, tier, outcome)` roll-up | auditor, regulator, engineer | aligns to tier retention default |
| **Spans hot** | by `trace_id`, `session.sid`, `span_id` | engineer, incident responder | aligns to tier retention default |
| **Content store** | by `sha256:` content hash | engineer, reviewer (via bundle) | content-tier retention (shorter at low tiers) |
| **Analytics projection** | columnar across all records | auditor, regulator | aggregate-only extracts allowed to leave |
| **Anomaly stream** | windowed, by rule | SOC, incident responder | 30 days typical for findings; longer for the baselines |
| **Access log** | by reader, by API path, by resource scope | audit-of-audit officer only | matches the retention floor |

The warm store from [chapter 3](03-immutable-audit-logs.md) feeds all five derived indexes; a loss of a derived index is a rebuild event, not a compliance incident.

## Role-based access matrix

| Role | Receipts | Spans | Content | Analytics | Anomaly | Access log |
|---|---|---|---|---|---|---|
| **Auditor** (compliance officer) | aggregate | — | — | full read | findings read | — |
| **Regulator** (external, via liaison) | packaged extract only | — | — | packaged extract only | — | — |
| **Engineer** (fleet owner) | own fleet | own fleet | own fleet | own fleet aggregate | own fleet findings | own actions only |
| **Incident responder** | scoped-to-incident | scoped-to-incident | scoped-to-incident | — | finding details | own actions only |
| **SOC** | — | — | — | — | findings read/write | own actions only |
| **Audit-of-audit officer** | — | — | — | — | — | full read |
| **Platform/SRE engineer** | — (no business-content access) | — | — | — | detector health only | own actions only |

The platform and SRE engineers *operate* the audit plane without reading its business content. This is the write-read separation discipline from [chapter 3](03-immutable-audit-logs.md) encoded in the role matrix — the operator cannot silently read, the reader cannot silently write.

## Sample query library — the fixed set

An auditor's workload is largely recurring: fifteen or twenty well-defined queries cover most regulator and internal-audit requests. The module ships a **sample query library** keyed off the receipt schema. The exercises in this module and the project-303 capstone populate this library. Typical entries:

- `q01_approval_outcomes_by_tier`
- `q02_consent_revocation_propagation_lag`
- `q03_gdpr_a22_optout_exposure`
- `q04_tier_change_gate_events`
- `q05_deadman_firings_by_fleet`
- `q06_scope_narration_coverage`
- `q07_fence_excursions_by_agent`
- `q08_may_act_consumption_distribution`
- `q09_policy_bundle_version_distribution`
- `q10_content_recording_level_by_tier`

A well-authored library reduces the friction of regulator requests — the auditor runs `q04 --from 2026-09-01 --to 2026-11-30 --fleet customer-ops --tier 1` instead of writing bespoke SQL under deadline.

## The engineer's debug walk

A specific engineer story — the one receipts and spans serve best:

1. The incident is "a refund was issued to the wrong counterparty." The receipt ID is known: `rec-01HAZ...`.
2. `GET /api/trace/receipt/rec-01HAZ...` returns the session, task, and turn references.
3. `GET /api/trace/session/sess-7b2c...` returns the full span tree.
4. The engineer walks the three turns: ticket read, pricing query, refund proposal. The refund proposal names an unexpected counterparty.
5. Pull the completion events for turn 2 — `gen_ai.assistant.message` names the counterparty from a specific prior tool output.
6. The prior tool output is the ticket read — the ticket body (fetched from the content store) contains the wrong counterparty entered by a customer-support agent.
7. Root cause: upstream data quality. The agent operated correctly against the record it was given. The bundle from [chapter 4](04-reproduction-bundles.md) assembles for the incident write-up.

The query flow is: receipt → session trace → spans → content. Each hop is a single API call; the bundle at the end is the deliverable.

## Streaming replay — the SOC's live view

For some SOC workloads, the stream is more useful than the index — a live view of policy decisions and approval decisions across the fleet, filtered by rule and by tier. The anomaly projection feeds a streaming surface (Kafka topic, SSE endpoint, or Grafana Live) that the SOC reads at second-level latency. The stream carries the same `aicg.*` events as the records; the retention is short (72 hours typically) because the index is the long-term record.

A live stream without an immutable backing record is a trap — the detector fires, the SOC acts, and three days later there is no trace of either. The stream is a view onto the warm store; the warm store is the record.

## Anti-patterns

- **"One Grafana dashboard for everyone."** An auditor needs a different shape than an engineer. One dashboard with every widget is one-thousand-pixel wall of mostly-irrelevant data. The three reader shapes mandate three surfaces; the shared substrate is the warm store, not the dashboard.
- **"Regulators get read-only access to the production index."** Regulators do not operate the production index. Their surface is packaged, scoped extracts; the production index is operator-only.
- **"We'll build the anomaly detector on top of the aggregate roll-ups."** The aggregate roll-ups update too slowly for anomaly detection. Streaming projections are a different workload. Build them as a different index.
- **"The content is in the trace, right there, searchable."** Content in search indices is a privacy and governance hazard. The tool output of a customer-service agent likely contains PII. Content stays in the content store with its own access controls; the trace carries the hash.
- **"Access logs are themselves searchable from the same index."** An audit-of-audit officer who shares an index with the readers they are overseeing is not independent. The access log is in its own index with its own access role.
- **"Every engineer can walk every trace; it's for debugging."** Trace-level access carries session contents, which carry PII and operational secrets. Scope by fleet by default; cross-fleet is a scoped grant.
- **"Our reg-requests are ad-hoc SQL every time."** The sample query library is an audit artefact in its own right; ad-hoc SQL under deadline is where mistakes land. Build the library; version it; test it against known-good records.
- **"The anomaly detector alerts into Slack."** Alerts into Slack are fine; alerts landing *only* in Slack are not. Every finding is an `aicg.anomaly.finding` record in the audit plane; Slack is a notification channel.

## What this chapter does NOT cover

- **The specific threat-intel sources that populate the anomaly baselines** — organisation-specific, informed by [mod-309](../mod-309-agent-incident-response) and the SOC runbook.
- **The content-store access controls in detail** — [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md) for the data-category classification feeding content retention and [mod-311](../mod-311-regulatory-mapping-for-agents) for the jurisdiction-specific redaction.
- **The peer handoff with `ai-infra-sre` for index reliability and with `agent-platform-engineer` for the stream** — [chapter 7](07-peer-coordination-and-tier-incident-tie-in.md).

## Summary

- Three reader shapes — aggregate (auditor, regulator), trace-level (engineer, incident responder), anomaly (SOC) — are served by three distinct derived indexes over the one warm store.
- The audit-plane query API fronts all three with path conventions `/api/aggregate`, `/api/trace`, `/api/anomaly`. Every call lands an access record; the access log is in its own index with its own role.
- Role-based access is scoped by fleet, session, incident, and clearance. Regulators get packaged extracts, never interactive access. Platform / SRE engineers operate the plane without reading its business content.
- A sample query library — fifteen to twenty recurring queries — is itself an audit artefact; ad-hoc SQL under deadline is where mistakes land.
- Anomaly findings are audit records; their baselines are tier-level and governance-owned; their outputs feed tripwires in [mod-309](../mod-309-agent-incident-response).
- Exercises 01 through 05 produce the records and schemas; the query layer in this chapter is where the records become legible to the three readers.

Continue to [chapter 7](07-peer-coordination-and-tier-incident-tie-in.md) for the peer handoff, the tier tie-in from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering), and the incident-tripwire tie-in to [mod-309](../mod-309-agent-incident-response).
