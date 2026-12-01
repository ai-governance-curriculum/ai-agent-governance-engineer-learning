# The peer boundary with `agent-platform-engineer`

> **This chapter answers:** where does this role's responsibility end and the level-40 `agent-platform-engineer` peer's begin — specifically for the authorization plane — and what artifacts, SLOs, and change-control conventions govern the handoff?

## Why this boundary has to be drawn explicitly

Every chapter so far has mentioned "the peer" at the spot where authorship ends and operation begins. Across the module, the split is consistent:

- **This role authors the policy.** Bundles, Rego, Cedar, OpenFGA models, RAR catalogue, step-up matrix, CAEP event catalogue, regression suite.
- **The peer operates the PDP, PIPs, streams, and distribution.** PDP service, OPA Bundle API / OPAL, SSF receivers, OpenFGA / SpiceDB cluster, multi-region replication, hot reload, availability.

Drawing the boundary explicitly matters because the two roles' failure modes are different:

- **Authorship failures** are *policy incorrectness* — the wrong decision for a given request. Caught by the regression suite (chapter 9); risk owner is this role.
- **Operational failures** are *decision-service unavailability* — the PDP cannot answer or answers stale. Caught by the SLO monitors; risk owner is the peer.

Leaving the boundary ambiguous is how both roles end up writing regression tests, neither role owns the replay corpus, and no one owns the incident when a stale bundle survives a failed deploy.

## The RACI matrix

For every artifact in the authorization plane, one row of the matrix tells the whole story. R = responsible, A = accountable, C = consulted, I = informed.

| Artifact / responsibility | This role | `agent-platform-engineer` | Audit (mod-308) | Risk owner (mod-307) |
|---|---|---|---|---|
| Policy bundle (Rego / Cedar source) | **R / A** | C | I | I |
| OpenFGA / SpiceDB model | **R / A** | C | I | C |
| RAR type catalogue | **R / A** | C | I | C |
| Step-up matrix | **R** | C | I | **A** |
| CAEP event catalogue | **R / A** | C | I | I |
| Regression suite (unit, golden, integration, replay) | **R / A** | C | C | I |
| Signed bundle build (CI) | C | **R / A** | I | I |
| Bundle distribution (OPAL / Bundle API) | I | **R / A** | I | I |
| PDP service operation | I | **R / A** | I | I |
| OpenFGA / SpiceDB cluster operation | I | **R / A** | I | I |
| SSF receiver fleet | I | **R / A** | I | I |
| Hot-reload mechanics | C | **R / A** | I | I |
| Multi-region replication | I | **R / A** | I | I |
| Shadow-mode comparator | **R** | C | C | I |
| Replay-corpus sampling and sanitisation | C | **R / A** | C | I |
| Decision-log sink (audit input) | C | **R** | **A** | I |
| Incident-mode activation path | C | **R** | I | **A** |
| Incident-mode policy data | **R / A** | C | I | C |
| PDP availability SLO | I | **R / A** | I | C |
| PDP decision-latency SLO | I | **R / A** | I | C |
| Bundle-propagation p99 SLO | I | **R / A** | I | I |

If an artifact is not on this list, add it. The RACI being complete is part of the role's engagement contract (mod-301).

## Handoff artifacts

When this role ships a new bundle, five artifacts cross the boundary.

### 1. The signed bundle

```
customer-ops-v2026.12.1.tar.gz
customer-ops-v2026.12.1.tar.gz.sig       (detached cosign signature)
customer-ops-v2026.12.1.tar.gz.sbom.json (in-toto attestation)
```

Signed by the policy repo's CI key; attested with [SLSA provenance](https://slsa.dev/spec/v1.0/) that names the git ref, the test results, the regression report, and the human approvers.

### 2. The changelog

A diff-level description of what the bundle changes. Not "updated policies". Exhaustive:

```
v2026.12.1 — 2026-12-01
  - quotes:write: tightened amount threshold for step-up from $50k to $25k (ticket #4213)
  - email:send: added RAR type email_send_external with constraint max_recipients=5 (ticket #4219)
  - CAEP: added consumption of device-compliance-change event (platform wire ready in v2026.11)
  - delegation: added test for non-monotonic chain timestamps (regression #4220)
  Risk owners signed off: alice.rm@ (finance), carol.sec@ (security)
  Replay report: dist/replay-report-v2026.12.1.json
  Formal analysis (Cedar): dist/cedar-analysis-v2026.12.1.json — "no widening across schema"
```

### 3. The regression report

The output of chapter 9's suite, signed and attached. Must contain:

- Unit test pass counts (Rego, Cedar, OpenFGA).
- Golden corpus results (must-allow, must-deny).
- Integration scenario results (step-up, RAR, CAEP).
- Replay report categorisation (`flipped_allow_to_deny`, `flipped_deny_to_allow`, `obligations_changed`, `unexplained_changes` — the last must be 0).

### 4. The input-contract declaration

```yaml
input_contract:
  version: 2.1
  compatibility: backwards_compatible_with_2.0  # or: breaking
  required_fields:
    - principal.user.sub
    - principal.agent.id
    - principal.agent.tier
    - principal.session.acr
    - principal.chain
    - action
    - resource.type
    - context.now
  new_fields:
    - principal.session.device_posture   # consumed by step-up matrix
```

If `compatibility` is `breaking`, the peer must coordinate a PEP upgrade before loading the bundle. The compatibility statement is the contract.

### 5. The obligation vocabulary declaration

```yaml
obligations:
  - type: step_up_required
    params: [acr, max_age, within]
    pep_requirement: must honour RFC 9470 WWW-Authenticate response
  - type: mask_columns
    params: [columns]
  - type: audit_attribute
    params: [name, value]
  - type: notify
    params: [channel, level]
```

PEPs that do not implement every obligation in the manifest must **fail closed** when they encounter one. A bundle that adds a new obligation type the PEP fleet does not yet speak is a breaking change — same coordination path as an input-contract break.

## The guarantees this role receives back

For every bundle this role ships, the peer owes:

### Availability SLO

Example floor: **99.99% availability** (≤ 52 minutes of unavailability per year, ~4 minutes per month). Define what "unavailable" means — the PDP returning errors, or returning denies-with-cause `pdp_unavailable`, or taking longer than the latency SLO.

### Decision-latency SLO

Example floor: **p99 ≤ 10 ms, p999 ≤ 50 ms** for local-PDP sidecar mode; **p99 ≤ 30 ms** for remote PDP. Measured end-to-end PEP → PDP → PEP, not just inside the PDP.

### Bundle-propagation SLO

Example floor: **p99 ≤ 30 seconds** from signed-bundle publish to every node loaded. During this window, old and new bundles coexist; the regression suite and shadow mode protect against divergence.

### CAEP end-to-end SLO

Example floor: **p99 ≤ 1 second** from SET emission to PDP data-table update (the module's learning-objective target). Measured per receiver.

### Change-control protocol

- Bundle promotion requires two-person approval: this role + the peer.
- Rollback is one click (the peer owns the mechanism; this role owns the decision).
- Breaking input-contract or obligation changes require a documented migration plan before merge.

## Shared concerns — where both roles live

Three concerns cross the boundary and need joint ownership.

### Incident response

When an incident fires, the authorization plane is one of the levers. mod-309 details the playbook; the authorization-specific moves:

- **Incident-mode data file** — this role authors; the peer activates it via the bundle distribution path. Activation is an **admin operation on the PDP service**, not a bundle publish — faster than a normal promotion, with its own audit trail.
- **Bulk revocation** — this role authors the Rego / Cedar rule that denies the suspect condition; the peer operates the ReBAC bulk-tuple-delete and the CAEP bulk-emit.
- **Degraded mode** — a joint runbook. When degraded, who declares it, who clears it, what observability is in place.

### Data-table ownership

The PDP reads from several data tables that evolve at their own cadence:

- `data/tiers.json`, `data/approved_versions.json`, `data/may_act.json` — **this role owns schema**, the peer runs the sync job from the system of record.
- `data/caep_revocations.json` — the peer owns, updated by the SSF receiver.
- `data/incident_mode.json` — this role owns the schema; the peer owns the flip.

The pattern: **schema is a policy artifact, data is an operational artifact**. Bundles ship the schema; the peer ships the data pipelines.

### Observability

What signal is in which role's dashboard?

| Signal | This role | Peer |
|---|---|---|
| PDP availability | I | monitor |
| PDP latency | I | monitor |
| Bundle propagation p99 | I | monitor |
| Decision rate (allows/denies per action) | monitor | I |
| Deny reason distribution | monitor | I |
| Obligation fire rates (step-up, mask, notify) | monitor | I |
| CAEP event rates by type | both | both |
| Policy evaluation errors | both | both |
| New input-field occurrences | monitor | I |

The peer monitors infrastructure; this role monitors policy semantics. CAEP and errors are joint — both ends want to see them.

## When to break the boundary — and when not to

Three legitimate reasons this role touches operational territory:

1. **Local dev.** Running OPA or Cedar locally for policy authoring is the whole point; the peer does not operate dev.
2. **Shadow-mode comparator authorship.** Comparing old and new bundle decisions is a policy-correctness concern; the comparator is this role's tool even if the peer runs it in production.
3. **Incident participation.** During an incident the two roles work from the same runbook; the boundary blurs by design.

Three places this role must *not* touch:

1. **Operating the production PDP.** Hot-reloading a bundle out of band, SSH-ing into a PDP node, editing data tables in prod — all peer territory.
2. **Running the tuple store.** Writes go through the application layer; schema goes through the policy repo; the peer runs the cluster.
3. **Carrying the pager for PDP availability.** The SLO is the peer's; the pager follows the SLO.

## The lifecycle of a bundle, end-to-end

```
┌────────────────────────┐
│  This role (author)    │
│  - edit policies/      │
│  - edit tests/         │
│  - opa test / cedar test / fga test   │
│  - open PR in policy repo             │
└────────┬───────────────┘
         │  PR review (this role + peer + risk owner)
         ▼
┌────────────────────────┐
│  CI (peer-owned)       │
│  - smoke, unit, golden │
│  - integration         │
│  - replay vs prod bundle              │
│  - Cedar analysis (if applicable)     │
│  - build signed bundle                │
│  - emit SLSA provenance               │
└────────┬───────────────┘
         │ merge
         ▼
┌────────────────────────┐
│  Peer (operator)       │
│  - publish bundle to distribution     │
│  - shadow mode in prod for 24-72 h    │
│  - diff review (this role's tool)     │
│  - promote                             │
└────────┬───────────────┘
         │ promote
         ▼
┌────────────────────────┐
│  Production PDP        │
│  - every node loads new bundle         │
│  - old bundle drains                   │
│  - bundle-propagation SLO applies      │
└────────────────────────┘
```

Rollback is: the peer flips a pointer to the previous bundle; the propagation SLO applies again. The decision to rollback is this role's, triggered by monitoring policy-semantics signals.

## Anti-patterns

- **Role compression.** One person writes the policy, operates the PDP, and signs the bundle. Fine at a 5-person startup; a landmine at scale. The RACI and the two-person approval are what keep a bad night from becoming a bad week.
- **Peer authoring policy.** The platform team adds a quick rule to the bundle to stabilise an incident. The policy diverges from the regression suite; must-deny tests may silently fail. Recovery is painful.
- **This role bypassing CI.** "I know this policy is right; promote without the replay." Never. The regression suite is the shield.
- **No input-contract version.** The PEP adds a field; the PDP ignores it; one day a policy depends on it and silently miscomputes on older PEPs. Version the contract.

## What this chapter does NOT cover

- **The engagement contract more generally** — mod-301 chapter 7 (role scope and peers).
- **Build-vs-buy decisions on the PDP substrate itself** — mod-310.
- **Incident response playbooks** — mod-309.
- **Audit-log capture and chain-of-custody** — mod-308.
- **How to decide the right tier for an agent and thus the right policies** — mod-307.

## Summary

- The division of labour is **author (this role) vs operate (peer)**. The RACI matrix makes every artifact's owner explicit.
- Five handoff artifacts cross the boundary on every bundle: **signed bundle**, **changelog**, **regression report**, **input-contract declaration**, **obligation vocabulary declaration**.
- The peer returns four SLOs: **availability**, **decision latency**, **bundle propagation**, **CAEP end-to-end**.
- Three concerns are shared explicitly: **incident response**, **data-table ownership** (schema vs data), **observability**.
- The lifecycle is **author → CI (peer) → shadow (peer) → promote (joint) → monitor (both)**. Rollback is joint-decision, peer-mechanism.
- Role compression is a scale anti-pattern. Hold the boundary.

That closes mod-303. Carry the composite principal from chapter 1, the PDP/PEP split from chapter 2, the Rego/Cedar/OpenFGA policy craft from chapters 3–5, and the RAR/step-up/CAEP lifecycle from chapters 6–8 as the core of your agent-authorization competence. Chapter 9's regression discipline keeps the whole thing honest. Chapter 10's peer boundary keeps the roles that own each part of it coordinated. Everything downstream — tool use (mod-304), lifecycle (mod-305), human-in-the-loop (mod-306), tiering (mod-307), audit (mod-308), incident (mod-309), vendor (mod-310), regulatory (mod-311), and cross-functional program (mod-312) — builds on this plane.
