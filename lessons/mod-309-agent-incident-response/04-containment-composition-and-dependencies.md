# Containment composition and dependencies

> **This chapter answers:** when an incident is triaged and revocation has fired, what are the *other* containment primitives — suspend agent, freeze MCP scope, drop active sessions, raise tier lock, invoke deadman — how do they compose into a dependency graph, and in what sequence must they fire so that a half-contained agent does not recover automatically ten seconds later and continue the attack?

## Containment is a DAG, not a checklist

A checklist invites a subtle failure: fire action A, fire action B, fire action C — in any order, in parallel, whatever. For containment of a compromised agent this is wrong. The actions have *direction-sensitive* dependencies:

- Suspending the agent in the lifecycle registry without first revoking its session leaves running workers finishing their current turn.
- Freezing an MCP scope without revoking in-flight tokens leaves open sockets to the MCP server valid until the socket closes or the token expires.
- Raising a tier lock without first suspending the agent allows a graceful restart to re-enter the old tier before the lock takes effect.
- Firing the deadman without having revoked credentials allows the agent to re-authenticate and resume.

The right structure is a directed acyclic graph (DAG) whose nodes are primitives and whose edges are hard dependencies. Running the DAG is a single transaction: every node must complete before the next node that depends on it fires. A node that fails stalls everything downstream of it and raises a containment-degraded alarm.

This chapter specifies the DAG, its nodes, and the receipts each node produces.

## The five primitives

### Primitive 1 — Revoke (session / scope / credential)

**Owner.** This role, executing via the revocation playbooks from [chapter 3](03-caep-ssf-revocation-playbooks.md).

**Effect.** CAEP events propagated through SSF to IdP, PDP, MCP registry, agent runtime. End-to-end latency target sub-1000 ms.

**Produces.** A `aicg.revocation.receipt` ([chapter 3](03-caep-ssf-revocation-playbooks.md)).

**Hard dependency on.** None — this is almost always the first primitive. A session / scope / credential revocation is prerequisite for every other primitive in the DAG when identity is compromised.

**Inversion case.** For a tool-supply-chain incident (class 5) where the agent fleet is sound but the tool is not, scope revocation and MCP freeze can proceed in parallel; session and credential revocation are optional.

### Primitive 2 — Freeze MCP scope at the registry

**Owner.** This role, via the MCP registry from [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md).

**Effect.** The tool-registry entry is marked frozen for the affected agent, fleet, or globally. New grants referencing the scope are refused; existing grants are narrowed on next introspection. PDPs that cache the registry state receive a push update.

**Produces.** A `aicg.scope.freeze` record, signed by the registry.

**Hard dependency on.** None of the primitives below — but typically pairs with primitive 1 (scope revocation) to invalidate in-flight tokens. A freeze without revocation prevents *new* bindings but does not deny *existing* in-memory grants.

### Primitive 3 — Suspend agent in the lifecycle registry

**Owner.** This role, via the lifecycle registry from [mod-305](../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md).

**Effect.** The agent's lifecycle state transitions `active → suspended`. The registry ceases to issue new deployment certifications ([mod-305 ch 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md)); the platform engineer's orchestrator sees the state change and refuses to restart terminated workers; the operator dashboard shows the agent as suspended.

**Produces.** A `aicg.lifecycle.transition` record with `before=active`, `after=suspended`, `reason=incident-{incident_id}`, approvals.

**Hard dependency on.** Primitive 1 (credential revocation) — because suspension flips a state flag; the running agent processes do not themselves notice until they attempt to re-authenticate, and if the credential is still valid they will re-authenticate successfully. Suspension without credential revocation is a label change, not containment.

**Soft dependency on.** Primitive 5 (deadman) — if the agent has a deadman, the deadman may already have fired; suspension records the post-deadman state.

### Primitive 4 — Raise tier lock

**Owner.** This role, via the tier-change gate from [mod-307 ch 7](../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md).

**Effect.** The agent's tier classification record is **locked** — it cannot be revised (up or down) without a signed unlock from the governance council. Typical use: during an active incident, prevent an automated tier downgrade from taking effect and prevent an inappropriate re-certification from a well-meaning engineer.

**Produces.** A `aicg.tier.lock` record (distinct from `aicg.tier.change`; the lock is on the ability to change, not a change itself).

**Hard dependency on.** None directly — but typically fires alongside or after primitive 3. Without the lock, a re-certification could restore the agent to its prior tier mid-investigation.

**Soft dependency on.** Primitive 3 — a locked-but-unsuspended agent is a signal of an incomplete DAG.

### Primitive 5 — Invoke deadman switch

**Owner.** This role for the fleet-wide deadman; individual agent owners for per-agent deadmen. Specified in [mod-306 ch 5 — Deadman switches and kill switches](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md).

**Effect.** All matching agents enter a safe state — they complete no new high-consequence actions, they drop inbound requests, they emit their last receipt, they stop. The deadman is designed to fire *autonomously* under preconfigured conditions; in an incident, this role can invoke it manually.

**Produces.** A `aicg.deadman.fired` record with the configured scope, the invocation reason, the pre-fire state, the post-fire acknowledgements.

**Hard dependency on.** None — the deadman is explicitly designed to be fire-first-ask-questions-later. However, a deadman without credential revocation is reversible — if the agent process is restarted by an orchestrator, it will re-acquire credentials and resume. Pair with primitive 1 to make irreversibility explicit.

**Soft dependency on.** Primitive 3 — the suspension state is what prevents the deadman from being reset by a well-meaning operator before the incident is resolved.

## The canonical containment DAG

For a full containment (credential compromise or equivalent severity), the DAG:

```
                      ┌────────────────────────┐
                      │  1a. revoke credential │
                      │   (chapter 3)          │
                      └────────┬───────────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
            ▼                  ▼                  ▼
┌────────────────────┐ ┌────────────────────┐ ┌────────────────────┐
│ 1b. revoke every   │ │ 2. freeze MCP scope│ │ 5. invoke deadman  │
│     live session   │ │    at registry     │ │    (if configured) │
│  (chapter 3)       │ │  (mod-304 ch 3)    │ │ (mod-306 ch 5)     │
└──────────┬─────────┘ └──────────┬─────────┘ └──────────┬─────────┘
           │                      │                      │
           └──────────┬───────────┴──────────────────────┘
                      ▼
            ┌────────────────────────┐
            │ 3. suspend agent in    │
            │    lifecycle registry  │
            │  (mod-305)             │
            └──────────┬─────────────┘
                       ▼
            ┌────────────────────────┐
            │ 4. raise tier lock     │
            │  (mod-307 ch 7)        │
            └────────────────────────┘
```

Reading the DAG: `1a` is the gate (every other primitive depends on it or runs in parallel with it). `1b`, `2`, and `5` fan out in parallel once `1a` is confirmed acknowledged. `3` waits for all three to complete — the lifecycle transition is recorded after the identity, scope, and deadman states are known. `4` is last — the tier lock is applied to a known-suspended agent.

### DAG per incident class

Not every incident requires the full DAG. The per-class profiles:

| Class | Nodes to fire |
|---|---|
| 1 — jailbreak tool abuse | `1b` (session revoke), `2` (scope freeze on affected tool class). Credential typically sound; agent typically not suspended; tier lock optional. |
| 2 — exfiltration via agent chain | Full DAG. Likely regulator notification. |
| 3 — unauthorised action chain | `1b`, `2`, `3`, `4`. Credential typically sound; deadman optional. |
| 4 — indirect prompt injection | `1b` for the affected session(s); content-source freeze (external to the DAG); ingestion scope narrowing (`2` on the retrieval tool). |
| 5 — tool-supply-chain compromise | `2` fleet-wide on the affected tool; `1a`+`1b` per agent only if an agent is itself compromised; `3`+`4` reserved for confirmed agent compromise. |
| 6 — agent impersonation | Full DAG with urgency; `1a` is critical — the impersonator must lose the credential. |
| 7 — delegation abuse | `1a` on the downstream agent; `1b` on every chain that passed through it; `2` on the downstream agent's scopes; `3` + `4` on the downstream agent. |

The per-class profile is the starting point; on-call engineers can escalate to a fuller DAG at their discretion, which the audit plane records.

## The half-contained agent — the recovery failure mode

The reason the DAG exists: there is a specific, recurring failure mode in which an operator fires some but not all of the primitives, and the agent *recovers automatically* on an infrastructure heartbeat.

### Failure sequence

1. Operator notices scope excursion. Fires `1b` (session revoke) and `2` (scope freeze). Does not fire `1a` (credential revoke) because "the credential is fine, it is just this session."
2. The specific session ends; the affected tool is frozen. Monitoring returns to green.
3. The agent's orchestrator notices the worker handling the terminated session died. Per its configured policy, it restarts a new worker.
4. The new worker re-authenticates with the intact credential; the IdP issues a fresh token; the PDP sees no deny rule on the session SID (the SID is new) and allows.
5. The agent has effectively "un-contained" itself. The specific frozen tool scope is still unavailable, but every other tool is live, and if the original vulnerability permits using a different tool for the same outcome (very common), the attack resumes on the restart.

### Why the DAG prevents this

- `1a` revokes the credential; subsequent re-auth attempts fail. The orchestrator's restart fails; the lifecycle registry's suspension records the final state.
- `3` transitions the agent to suspended; the orchestrator refuses to restart suspended agents (the orchestrator's state-machine respects the registry).
- `4` locks the tier; a well-meaning engineer trying to "re-enable" the agent via re-certification is blocked until the lock is released.

The DAG's redundancy is deliberate. Containment must survive a single operator's mistake.

### How the DAG makes this legible

The containment receipt (next section) records the DAG state: every primitive, its outcome, its dependencies. A half-contained agent shows as a DAG with primitives in state `fired` for some nodes and `not-fired` for others. The post-mortem ([chapter 6](06-post-mortem-and-cap-back-feed.md)) can walk straight to the missing nodes.

## The containment receipt

Every DAG execution emits one containment receipt summarising the full execution. Shape:

```yaml
record_type: aicg.containment.receipt
containment_id: ct-01HAZ...
incident_ref: inc-2026-12-01-003
dag_profile: class-3-unauthorised-action-chain
started_at: 2026-12-01T10:48:00.000Z
completed_at: 2026-12-01T10:48:04.317Z
total_latency_ms: 4317
authorized_by:
  sub: carol@company.com
  role: on-call-agent-governance
nodes:
  - id: 1b-revoke-session
    primitive: revoke
    status: completed
    receipt_ref: rv-01HAZ...                 # ch 3 revocation receipt
    started_at: 2026-12-01T10:48:00.017Z
    completed_at: 2026-12-01T10:48:00.244Z
    depends_on: []
  - id: 2-freeze-scope
    primitive: scope-freeze
    status: completed
    receipt_ref: sf-01HAZ...
    started_at: 2026-12-01T10:48:00.019Z
    completed_at: 2026-12-01T10:48:00.287Z
    depends_on: []
  - id: 3-suspend-agent
    primitive: lifecycle-suspend
    status: completed
    receipt_ref: lt-01HAZ...                 # mod-305 lifecycle transition record
    started_at: 2026-12-01T10:48:00.400Z
    completed_at: 2026-12-01T10:48:01.244Z
    depends_on: [1b-revoke-session, 2-freeze-scope]
  - id: 4-tier-lock
    primitive: tier-lock
    status: completed
    receipt_ref: tl-01HAZ...                 # mod-307 ch 7 tier-change record
    started_at: 2026-12-01T10:48:01.300Z
    completed_at: 2026-12-01T10:48:04.317Z
    depends_on: [3-suspend-agent]
dag_state: fully-contained
reconciliation:                              # verification the containment actually held
  active_sessions_check:
    method: audit-query `(agent.id=billing-assist-01 AND session.active=true)`
    expected_count: 0
    observed_count: 0
    verified_at: 2026-12-01T10:48:06.001Z
  active_workers_check:
    method: runtime-query `agent=billing-assist-01`
    expected_count: 0
    observed_count: 0
    verified_at: 2026-12-01T10:48:06.001Z
signature:
  alg: ES256
  kid: containment-signing-2026-11
  value: ...
```

The **reconciliation** block is mandatory. The DAG's success is not just "every node reported completed"; it is "the observable world matches the intended containment state." Running an audit query that reports zero active sessions and zero active workers after the DAG completes is the only honest confirmation.

## Idempotency and re-firing

Containment DAGs are idempotent. Re-firing a completed node has no effect; re-firing a partially completed node resumes from the failed step. The containment-execution engine deduplicates on `(incident_id, node_id)`.

This matters because during a chaotic incident, two operators may trigger the same containment within seconds of each other. Both should see success; only one set of receipts should land; the audit record names both triggering operators.

## Partial containment — when the DAG stalls

Not every DAG runs to completion first-try. The stall modes:

- **A node fails.** Example: lifecycle-registry is down; suspension cannot land. The DAG pauses with `3-suspend-agent` in state `pending`. The reconciliation block will report the active-worker count — if it is non-zero, the DAG state is `partial`, not `fully-contained`. Escalation: a manual action (platform engineer takes the workers out of rotation at the infrastructure layer; SRE force-terminates) with a signed record that the DAG is partially contained via manual bypass.
- **A node's dependency fails.** Example: revocation ack from the agent runtime times out. Suspension cannot start because the orchestrator cannot confirm the workers are terminating. The DAG stalls at `1b` with a degraded ack; escalation same as above.
- **The on-call engineer deliberately skips a node.** Occasionally justified — a tier lock during a widespread incident might block coordinated re-tiering. The skip is a signed decision; the DAG state is `intentionally-partial` with the skip reason recorded.

Partial containment is honest and recorded; silent partial containment is the failure.

## Recovery — re-opening the agent

Containment is reversed deliberately, not implicitly. The recovery sequence:

1. Incident fully investigated; RCA complete ([chapter 5](05-technical-rca-via-diffs.md)); regression fixtures land ([chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md)).
2. Post-mortem written; CAP items that gate recovery are marked complete ([chapter 6](06-post-mortem-and-cap-back-feed.md)).
3. **Re-certification** of the agent ([mod-305 ch 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md)) — attestation, SBOM re-verified, policy bundle verified against the regression suite.
4. Tier-lock release (signed by the governance council; records the CAP completion as evidence).
5. Lifecycle transition `suspended → active` (recorded).
6. Fresh credentials issued; MCP scopes unfrozen ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)) or re-granted with narrowed scope.
7. Reconciliation query confirms the agent is active with the expected tier and scope set.

The order is reverse of the containment DAG. Every step emits a receipt; the complete recovery trace lives in the audit plane and ties to the incident record ([chapter 1](01-scope-and-the-secops-dfir-boundary.md)).

## Worked DAG — the refund incident containment

From the running example, continuing the chapter 3 revocation.

```
T+0ms    Triage signed; DAG profile class-3 selected
T+17ms   1b (revoke session sess-7b2c9a3f1e) initiated
T+19ms   2 (freeze scope mcp://banking/payment.transfer) initiated in parallel
T+244ms  1b completes; revocation receipt rv-01HAZ...
T+287ms  2 completes; scope-freeze receipt sf-01HAZ...
T+400ms  3 (suspend agent billing-assist-01) initiated — waited for 1b and 2
T+1244ms 3 completes; lifecycle transition record lt-01HAZ...
T+1300ms 4 (raise tier lock on billing-assist-01 @ T2) initiated — waited for 3
T+4317ms 4 completes; tier-lock record tl-01HAZ...
T+4318ms Containment receipt ct-01HAZ... signed and emitted
T+6001ms Reconciliation query runs; zero active sessions; zero active workers
         DAG state: fully-contained
```

Total wall-clock: ~6 seconds. Target: under 10 seconds for a high-severity class-3 incident with a routine runtime. The slower node (tier lock) involves a governance-council-signed step; its latency is the ceremony, not the primitive.

## Anti-patterns

- **"We'll run the DAG in parallel to be fast."** Parallelism is only safe along edges with no dependency. Revoke-then-suspend is *not* parallel; parallelising creates the half-contained state.
- **"We'll suspend the agent first; it's the simplest."** Suspension is a label change. The agent's running workers don't notice until they try to re-auth. Revoke first.
- **"The deadman is overkill; one session is enough to stop."** The deadman exists for cases where an operator is not available or the attack is faster than a human can respond. Firing the deadman early in a high-severity DAG is cheaper than regret.
- **"We'll skip the reconciliation; the nodes reported success."** Node success is intent; reconciliation is observation. Firing without observing is where the quiet recoveries live.
- **"Recovery is just suspend-plus-unsuspend."** Recovery requires re-certification, CAP completion, tier-lock release — every step a signed record. "Just unsuspend" is how the fixed vulnerability makes it back into production.
- **"We log the DAG state in Jira."** The containment receipt is in the audit plane. Jira is the ticket; the receipt is the source.
- **"The DAG is in the engineer's head; everyone knows the steps."** DAGs are documents; the ones in people's heads diverge inside of a week and under stress they diverge further.

## What this chapter does NOT cover

- **The revocation primitive itself** — [chapter 3](03-caep-ssf-revocation-playbooks.md).
- **The lifecycle registry's suspension / revocation primitives** — [mod-305 ch 7](../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md).
- **The tier-change gate's lock mechanics** — [mod-307 ch 7](../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md).
- **The deadman specification** — [mod-306 ch 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md).
- **The MCP registry's freeze primitive** — [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md).
- **RCA that follows containment** — [chapter 5](05-technical-rca-via-diffs.md).

## Summary

- Containment composes five primitives — revoke, scope-freeze, suspend, tier-lock, deadman — into a dependency DAG; running the DAG is a single transaction with a mandatory reconciliation step.
- The DAG prevents the half-contained failure mode where an agent recovers automatically on an infrastructure heartbeat; credential revocation and lifecycle suspension are the gates that prevent recovery.
- Each incident class has a DAG profile; on-call engineers can escalate but not de-escalate without a signed record.
- The containment receipt names every node, its receipt pointer, its dependencies, and the reconciliation result — fully-contained, partial, or intentionally-partial.
- Recovery is a deliberate reverse walk through the DAG — re-certification, CAP completion, tier-lock release, lifecycle unsuspend, fresh credentials.
- Idempotency and audit of partial states turn stress-driven re-fires and mid-incident coordination failures into observable, correctable events rather than silent gaps.

Continue to [chapter 5](05-technical-rca-via-diffs.md) for the technical root-cause analysis via audit, model, policy, tool-schema, and guardrail diffs.
