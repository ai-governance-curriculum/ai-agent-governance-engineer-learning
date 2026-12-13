# Lab 01 — Containment DAG walk: nodes, dependencies, and the half-contained agent

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the canonical containment DAG from [chapter 4](../04-containment-composition-and-dependencies.md) against the running refund incident, encode the per-class DAG profiles for all seven classes from [chapter 2](../02-agent-incident-triage-and-routing.md) as a single YAML matrix, and then *replay* the "half-contained agent" failure sequence to internalise why ordering is a hard dependency rather than a style preference. By the end you have (a) one signed containment-receipt stub matching the chapter-4 shape, (b) a seven-row profile matrix you can re-use on a real incident, and (c) a short reconciliation note that distinguishes `fully-contained` from `partial` from `intentionally-partial` on observed state — not on reported-completion state.

**Prerequisites.**

- [Chapter 2](../02-agent-incident-triage-and-routing.md) — the seven agent-incident classes (used in the profile matrix).
- [Chapter 3](../03-caep-ssf-revocation-playbooks.md) — the three revocation classes (session, scope, credential) that primitive 1 dispatches, and the sub-1000 ms end-to-end SLO the DAG's gate-node inherits.
- [Chapter 4](../04-containment-composition-and-dependencies.md) — the five primitives (revoke, scope-freeze, suspend, tier-lock, deadman); the canonical DAG; per-class profiles; the half-contained-agent failure mode; the containment receipt with mandatory reconciliation.
- [mod-305 ch 7](../../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md) — the lifecycle registry's `active → suspended` transition primitive 3 drives.
- [mod-307 ch 7](../../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md) — the tier-change gate primitive 4 calls.
- A terminal with `python3` (≥ 3.10) and `jq` (≥ 1.6). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-02 asks you to **author** revocation playbooks (primitive 1 only); the containment DAG itself — primitives 2–5 and the ordering across them — is not the subject of any exercise. The muscle memory this lab builds is narrower than the chapter: *why* reconciliation is observation rather than reported-completion, *what specifically* restarts a worker on a credential that is still valid, and *how* the per-class profile tells you which nodes to skip on a class-1 incident versus a class-6 incident. Without the walk, the DAG reads as a diagram rather than a contract.

**Scope note.** No orchestrator is wired. No lifecycle-registry endpoint is contacted. The DAG runner in this lab is a YAML description you walk by hand; reconciliation is a `jq` query against a stub audit view; signatures are placeholder strings. Every substitution is noted in the README at the end. The chapter-4 anti-patterns — "we log the DAG state in Jira," "the DAG is in the engineer's head" — are the failure modes this lab inoculates against by producing an explicit artefact.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-309-01/{dag,profiles,timeline,reconciliation}
cd ~/lab-309-01
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-309-01` with the four subdirectories created.

---

## Step 2 — Encode the canonical DAG as a dependency graph

The chapter-4 canonical DAG has five nodes; three of them fan out from node `1a` and converge on node `3`; node `4` is last. Save `dag/canonical-dag.yaml`:

```yaml
# Canonical containment DAG from chapter 4.
# Nodes are primitives; edges are hard dependencies.
# A node fires only when every dependency has reported `completed`.
dag_id: canonical-full-containment
description: |
  The full DAG fired on a credential-compromise-grade incident (chapter 4
  canonical). Per-class profiles select subsets; see profiles/by-class.yaml.
nodes:
  - id: 1a-revoke-credential
    primitive: revoke
    revocation_class: credential      # chapter 3
    owner: ai-agent-governance-engineer
    depends_on: []
    produces: aicg.revocation.receipt
    slo_ms: 1000                       # chapter 3 target
    notes: |
      The gate. Every subsequent primitive depends on this ack or runs in
      parallel with it. Without 1a a half-contained recovery is the usual
      outcome; see timeline/half-contained-timeline.yaml.
  - id: 1b-revoke-sessions
    primitive: revoke
    revocation_class: session
    owner: ai-agent-governance-engineer
    depends_on: [1a-revoke-credential]
    produces: aicg.revocation.receipt
    slo_ms: 1000
    notes: |
      Typically cascades automatically from 1a at the IdP. If the cascade
      is not configured the DAG emits both events explicitly (chapter 3
      "Credential revocation without session revocation").
  - id: 2-freeze-scope
    primitive: scope-freeze
    owner: ai-agent-governance-engineer
    depends_on: [1a-revoke-credential]
    produces: aicg.scope.freeze
    slo_ms: 1000
    notes: |
      Freezes the MCP registry entry for the affected agent / fleet /
      globally. Pairs with scope revocation on in-flight tokens; without
      pairing, existing grants are honoured until introspection refresh.
  - id: 5-invoke-deadman
    primitive: deadman
    owner: ai-agent-governance-engineer    # fleet-wide; per-agent is the agent owner
    depends_on: [1a-revoke-credential]
    produces: aicg.deadman.fired
    slo_ms: 500
    notes: |
      Autonomous by design; can be invoked manually in the DAG. Without
      1a the deadman is reversible on orchestrator restart.
  - id: 3-suspend-agent
    primitive: lifecycle-suspend
    owner: ai-agent-governance-engineer
    depends_on: [1b-revoke-sessions, 2-freeze-scope, 5-invoke-deadman]
    produces: aicg.lifecycle.transition
    slo_ms: 2000
    notes: |
      State flips `active -> suspended` in the registry. The orchestrator
      sees the state and refuses to restart terminated workers.
      Hard dependency on 1a: a suspension without credential revocation
      is a label change, not containment.
  - id: 4-tier-lock
    primitive: tier-lock
    owner: ai-agent-governance-engineer
    depends_on: [3-suspend-agent]
    produces: aicg.tier.lock
    slo_ms: 10000                      # ceremony-bounded, not primitive-bounded
    notes: |
      Prevents a well-meaning engineer's re-certification from mid-incident
      restoration. The lock is on ability-to-change, not on tier value.
```

Sanity-check the graph with `jq`:

```bash
jq -r '.nodes[] | "\(.id)\tdepends_on: \(.depends_on | join(","))"' \
  dag/canonical-dag.yaml 2>/dev/null \
  || python3 -c "import yaml,json,sys; print(json.dumps(yaml.safe_load(open('dag/canonical-dag.yaml')), indent=2))" \
     | jq -r '.nodes[] | "\(.id)\tdepends_on: \(.depends_on | join(","))"'
```

Expected (dependency fan-out from `1a`, convergence into `3`, `4` last):

```
1a-revoke-credential	depends_on:
1b-revoke-sessions	depends_on: 1a-revoke-credential
2-freeze-scope	depends_on: 1a-revoke-credential
5-invoke-deadman	depends_on: 1a-revoke-credential
3-suspend-agent	depends_on: 1b-revoke-sessions,2-freeze-scope,5-invoke-deadman
4-tier-lock	depends_on: 3-suspend-agent
```

(If your environment has no YAML CLI, the Python fallback is in the command above.)

**Checkpoint.** `dag/canonical-dag.yaml` enumerates the five primitives (nodes `1a`, `1b`, `2`, `3`, `4`, plus the optional `5`) with explicit dependencies and chapter-sourced notes per node.

---

## Step 3 — Hand-walk the refund-incident containment timeline

Chapter 4's worked DAG for the running refund incident completes in ~6 seconds. Transcribe the timeline as a machine-readable artefact so the reconciliation step has something to query. Save `timeline/ct-01HAZ-refund.yaml` — the containment receipt matching the chapter-4 shape:

```yaml
record_type: aicg.containment.receipt
containment_id: ct-01HAZ-refund-lab
incident_ref: inc-2026-12-01-003
dag_profile: class-3-unauthorised-action-chain
started_at: 2026-12-01T10:48:00.000Z
completed_at: 2026-12-01T10:48:04.317Z
total_latency_ms: 4317
authorized_by:
  sub: carol@company.com
  role: on-call-agent-governance
nodes:
  - id: 1b-revoke-sessions
    primitive: revoke
    status: completed
    receipt_ref: rv-01HAZ-refund-lab
    started_at: 2026-12-01T10:48:00.017Z
    completed_at: 2026-12-01T10:48:00.244Z
    depends_on: []           # class-3 profile skips 1a; see profiles/by-class.yaml
  - id: 2-freeze-scope
    primitive: scope-freeze
    status: completed
    receipt_ref: sf-01HAZ-refund-lab
    started_at: 2026-12-01T10:48:00.019Z
    completed_at: 2026-12-01T10:48:00.287Z
    depends_on: []
  - id: 3-suspend-agent
    primitive: lifecycle-suspend
    status: completed
    receipt_ref: lt-01HAZ-refund-lab
    started_at: 2026-12-01T10:48:00.400Z
    completed_at: 2026-12-01T10:48:01.244Z
    depends_on: [1b-revoke-sessions, 2-freeze-scope]
  - id: 4-tier-lock
    primitive: tier-lock
    status: completed
    receipt_ref: tl-01HAZ-refund-lab
    started_at: 2026-12-01T10:48:01.300Z
    completed_at: 2026-12-01T10:48:04.317Z
    depends_on: [3-suspend-agent]
dag_state: fully-contained
reconciliation:
  active_sessions_check:
    method: "audit-query (agent.id=billing-assist-01 AND session.active=true)"
    expected_count: 0
    observed_count: 0
    verified_at: 2026-12-01T10:48:06.001Z
  active_workers_check:
    method: "runtime-query agent=billing-assist-01"
    expected_count: 0
    observed_count: 0
    verified_at: 2026-12-01T10:48:06.001Z
signature:
  alg: ES256
  kid: containment-signing-2026-11
  value: "MEUCIQD-stub-not-verified-in-this-lab-c3"
```

Inspect the per-node latencies:

```bash
python3 -c "import yaml,json; r=yaml.safe_load(open('timeline/ct-01HAZ-refund.yaml')); \
  nodes=r['nodes']; \
  print(json.dumps([{'id': n['id'], \
                     'ms': (int(n['completed_at'].split('.')[-1].rstrip('Z')) \
                            - int(n['started_at'].split('.')[-1].rstrip('Z')))} \
                    for n in nodes], indent=2))"
```

Expected (approximate per-node ms — figures lifted from the chapter-4 worked DAG; the three fast primitives are sub-300 ms, the suspend is ~800 ms, the tier lock is ~3 s because of the council-signed step):

```json
[
  {"id": "1b-revoke-sessions", "ms": 227},
  {"id": "2-freeze-scope",     "ms": 268},
  {"id": "3-suspend-agent",    "ms": 844},
  {"id": "4-tier-lock",        "ms": 3017}
]
```

**Checkpoint.** `timeline/ct-01HAZ-refund.yaml` is a valid chapter-4-shaped containment receipt with per-node timestamps that sum to the ~4.3 s total chapter 4 reports. Note that the class-3 profile used here *skips* `1a` (credential revoke) and `5` (deadman) — the refund incident's credential is sound and no deadman is configured for this agent.

---

## Step 4 — Build the per-class DAG profile matrix

Chapter 4's "DAG per incident class" table enumerates which nodes fire per incident class. Encode it as a single YAML matrix you can re-use on a real incident. Save `profiles/by-class.yaml`:

```yaml
# Per-class DAG profiles — from chapter 4 "DAG per incident class" table.
# Each profile names the nodes to fire; nodes not listed are not fired.
# Escalation to a fuller DAG is on-call discretion and recorded as a signed
# decision (chapter 4 "The per-class profile is the starting point").
profiles:
  - class: 1-jailbreak-tool-abuse
    nodes: [1b-revoke-sessions, 2-freeze-scope]
    notes: |
      Credential typically sound; tier lock optional. Pair with the
      chapter-8 guardrail fixture for the specific jailbreak pattern.

  - class: 2-exfiltration-via-agent-chain
    nodes: [1a-revoke-credential, 1b-revoke-sessions, 2-freeze-scope,
            3-suspend-agent, 4-tier-lock, 5-invoke-deadman]
    notes: |
      Full DAG. Regulator notification likely (chapter 7 Article 73
      classification probable). Deadman fires if the chain is active.

  - class: 3-unauthorised-action-chain
    nodes: [1b-revoke-sessions, 2-freeze-scope,
            3-suspend-agent, 4-tier-lock]
    notes: |
      Credential typically sound; deadman optional. This is the refund
      incident's profile (timeline/ct-01HAZ-refund.yaml).

  - class: 4-indirect-prompt-injection
    nodes: [1b-revoke-sessions, 2-freeze-scope]   # on the retrieval tool
    notes: |
      Freeze the ingestion scope or the specific content source (external
      to the DAG). Session revoke for sessions that touched the content.

  - class: 5-tool-supply-chain-compromise
    nodes: [2-freeze-scope]                       # fleet-wide on the affected tool
    notes: |
      1a + 1b per agent only if an agent is itself compromised. 3 + 4
      reserved for confirmed agent compromise. SOC/DFIR runs the host
      investigation in parallel.

  - class: 6-agent-impersonation
    nodes: [1a-revoke-credential, 1b-revoke-sessions, 2-freeze-scope,
            3-suspend-agent, 4-tier-lock, 5-invoke-deadman]
    notes: |
      Full DAG with urgency. 1a is critical — the impersonator must lose
      the credential. Chapter 3 "Scope revocation before credential
      revocation" is the anti-pattern this profile prevents.

  - class: 7-delegation-abuse
    nodes: [1a-revoke-credential, 1b-revoke-sessions, 2-freeze-scope,
            3-suspend-agent, 4-tier-lock]
    notes: |
      Applied to the downstream agent. 1b covers every chain that passed
      through the compromised downstream hop.
```

Cross-check the matrix against the chapter — print one row per class with its node count:

```bash
python3 -c "import yaml; d=yaml.safe_load(open('profiles/by-class.yaml')); \
  [print(f\"{p['class']}: {len(p['nodes'])} node(s) — {','.join(p['nodes'])}\") for p in d['profiles']]"
```

Expected (note the shape — minimum nodes for classes 1, 4, 5; full DAG for classes 2 and 6; nearly-full for classes 3 and 7):

```
1-jailbreak-tool-abuse: 2 node(s) — 1b-revoke-sessions,2-freeze-scope
2-exfiltration-via-agent-chain: 6 node(s) — 1a-revoke-credential,1b-revoke-sessions,2-freeze-scope,3-suspend-agent,4-tier-lock,5-invoke-deadman
3-unauthorised-action-chain: 4 node(s) — 1b-revoke-sessions,2-freeze-scope,3-suspend-agent,4-tier-lock
4-indirect-prompt-injection: 2 node(s) — 1b-revoke-sessions,2-freeze-scope
5-tool-supply-chain-compromise: 1 node(s) — 2-freeze-scope
6-agent-impersonation: 6 node(s) — 1a-revoke-credential,1b-revoke-sessions,2-freeze-scope,3-suspend-agent,4-tier-lock,5-invoke-deadman
7-delegation-abuse: 5 node(s) — 1a-revoke-credential,1b-revoke-sessions,2-freeze-scope,3-suspend-agent,4-tier-lock
```

Two observations the matrix surfaces:

- **Class 5 fires the fewest nodes.** The agents are typically not themselves compromised; the tool is. Freezing the scope fleet-wide is sufficient on the agent side while SOC/DFIR handles the host. An on-call engineer reaching for `1a` on a class-5 incident is misreading which plane owns the response (chapter 1 "Boundary 1 — compromised MCP server").
- **Classes 2 and 6 fire the full DAG.** Class 2 (exfiltration) likely crosses the Article 73 notification threshold; class 6 (impersonation) is where the "scope-before-credential" anti-pattern is fatal. The urgency differs — class 2 may already have moved data; class 6 may still be acquiring tokens — but the DAG shape is the same because both require every gate.

**Checkpoint.** `profiles/by-class.yaml` enumerates the seven per-class profiles with chapter-sourced notes; the node-count distribution matches the chapter-4 table (classes 1/4 lowest; classes 2/6 highest).

---

## Step 5 — Simulate the half-contained agent failure

Chapter 4's "half-contained agent — the recovery failure mode" walks a five-step sequence an operator can land in by firing some-but-not-all primitives. Replay the sequence as a YAML timeline so you can *see* where the restart happens. Save `timeline/half-contained-timeline.yaml`:

```yaml
# Anti-pattern walkthrough: operator skips 1a and 3 on a class-6
# (impersonation) incident, fires only 1b and 2. Chapter 4 "Failure sequence."
scenario: "class-6 incident: operator skips 1a (credential revoke) and 3 (suspend)"
authorised_by:
  sub: operator-under-stress@company.com
  role: on-call-agent-governance
timeline:
  - t: T+0ms
    actor: operator
    action: notices scope excursion; decides credential is "fine"
  - t: T+17ms
    actor: operator
    action: fires 1b (session revoke) on affected session
    receipt_ref: rv-half-contained-1b
  - t: T+19ms
    actor: operator
    action: fires 2 (scope freeze) on the affected MCP scope
    receipt_ref: sf-half-contained-2
  - t: T+280ms
    actor: ssf-receivers
    action: all four receivers ack both SETs; latency met
    end_to_end_latency_ms: 280
  - t: T+400ms
    actor: monitoring
    action: scope-excursion alert clears; dashboard returns to green
  - t: T+1500ms
    actor: orchestrator
    action: |
      notices the worker handling the terminated session died; per
      configured policy, restarts a new worker on a fresh pod
  - t: T+1800ms
    actor: new-worker
    action: |
      re-authenticates with the (still-valid) credential; IdP issues
      a fresh token; PDP has no deny rule on the new session SID
  - t: T+2100ms
    actor: new-worker
    action: |
      resumes the attack via a DIFFERENT tool class (the frozen scope
      is unavailable, but the vulnerability routes through an adjacent
      tool). Alert does NOT re-fire because the new SID is not on the
      watchlist.
  - t: T+2200ms
    actor: ""
    action: "agent has effectively un-contained itself; incident is live"
dag_state: PARTIAL (operator-reported-complete; observable state diverges)
what_the_dag_would_have_done:
  - "1a (credential revoke) at T+0 would have caused the T+1800 re-auth to fail"
  - "3 (lifecycle suspend) would have caused the orchestrator at T+1500 to refuse the restart"
  - "4 (tier lock) would have prevented a well-meaning engineer from unsuspending before CAP closure"
```

Run the reconciliation check the DAG would have run — with the stub observations the half-contained scenario implies (one active session, one active worker, both introduced by the restart):

Save `reconciliation/observations.json`:

```json
{
  "active_sessions_for_billing_assist_01": [
    {"sid": "sess-7b2c9a3f1e", "active": false, "note": "revoked at T+17ms"},
    {"sid": "sess-9f1e8d7c5b", "active": true,  "note": "orchestrator restart at T+1800ms"}
  ],
  "active_workers_for_billing_assist_01": [
    {"instance": "i-04d", "active": false, "note": "terminated with session"},
    {"instance": "i-11a", "active": true,  "note": "restarted on fresh pod"}
  ]
}
```

Query the observation for active state:

```bash
jq '{active_session_count: ([.active_sessions_for_billing_assist_01[] | select(.active)] | length),
     active_worker_count:  ([.active_workers_for_billing_assist_01[]  | select(.active)] | length)}' \
  reconciliation/observations.json
```

Expected:

```json
{
  "active_session_count": 1,
  "active_worker_count": 1
}
```

Both counts should be **zero** for `dag_state: fully-contained` per chapter 4. The observations show **one each** — the DAG state is therefore `partial`, not `fully-contained`, even though the operator fired every node they intended to fire. This is the chapter-4 "node success is intent; reconciliation is observation" discipline in one query.

**Checkpoint.** `timeline/half-contained-timeline.yaml` walks the chapter-4 recovery failure mode step-by-step; `reconciliation/observations.json` plus the `jq` query produce non-zero counts that make the partial state observable rather than reported-complete.

---

## Step 6 — Write the reconciliation-vs-intent summary

A terse artefact that pins the chapter-4 discipline for future-you. Save `reconciliation/intent-vs-observation.md`:

```markdown
# Reconciliation — what the DAG means by `fully-contained`

A DAG is `fully-contained` when **both** hold:

1. Every applicable node reports `status: completed` with a signed
   receipt pointer.
2. The reconciliation query returns the expected observed state
   — typically: zero active sessions for the agent and zero active
   workers for the agent.

The two conditions are independent. Node completion is **intent**: the
primitive was dispatched, the SSF ack returned, the receipt was signed.
Reconciliation is **observation**: the audit plane and the runtime
report the world as the DAG intended it.

They diverge in two shapes, each a chapter-4 failure mode:

- **Half-contained** (step 5 of this lab). The operator fires a subset
  of the per-class profile. Every fired node reports `completed`; the
  orchestrator restarts a worker on the still-valid credential; the
  reconciliation observes one or more active sessions / workers. The
  DAG state is `partial`, not `fully-contained`. Escalation: fire the
  missing nodes (ideally `1a` and `3`), or explicitly record an
  `intentionally-partial` state with a signed skip reason.

- **Node-reports-success-but-infrastructure-disagrees** (chapter 4
  "A node fails" / "A node's dependency fails"). The lifecycle
  registry is down and `3-suspend-agent` returns `completed` from a
  cached state; the reconciliation query still observes active workers.
  Escalation: platform engineer takes workers out of rotation at the
  infrastructure layer; SRE force-terminates; the DAG state is
  recorded as `partial` with a manual-bypass annotation.

A DAG that skips reconciliation is a DAG that cannot tell the two apart.
```

**Checkpoint.** `reconciliation/intent-vs-observation.md` names the two DAG-vs-world divergence shapes and the chapter-4 escalation for each.

---

## Final checkpoint

You now have:

1. **The canonical DAG as a dependency graph** (`dag/canonical-dag.yaml`) — five primitives with explicit dependencies, each annotated with its chapter-4 note.
2. **A signed containment-receipt stub for the refund incident** (`timeline/ct-01HAZ-refund.yaml`) — the class-3 profile, four nodes, `fully-contained` with the mandatory reconciliation block populated.
3. **A seven-row per-class profile matrix** (`profiles/by-class.yaml`) — class 1 and class 4 fire the fewest nodes; classes 2 and 6 fire the full DAG; class 5 fires the fewest overall because the response plane boundary (SOC/DFIR for the host) absorbs most of the work.
4. **A half-contained anti-pattern timeline** (`timeline/half-contained-timeline.yaml`) — the five-step chapter-4 sequence from "operator skips `1a` and `3`" to "agent un-contains itself" with the reconciliation query that catches it.
5. **A reconciliation-vs-intent summary** (`reconciliation/intent-vs-observation.md`) — the chapter-4 discipline in one page.

**What to do with the output.** Keep `~/lab-309-01/` as a reference for the real incident. The canonical DAG and the per-class profile matrix are directly re-usable; the containment receipt shape is what your real `aicg.containment.receipt` emitter populates. Exercise-02's revocation playbooks are the dispatcher for node `1a` / `1b`; this lab's matrix is what you compose them with. Exercise-04's post-mortem "What held, what failed" section reads directly from a containment receipt in this shape — a receipt that records `fully-contained` only when reconciliation agrees makes the post-mortem's claim defensible.

**Stretch (optional, not evaluated).**

- Author a **class-2 timeline** — the full DAG with all six nodes for an exfiltration incident. Observe that `5-invoke-deadman` runs in parallel with `1b` and `2`; the lower SLO on node 5 (500 ms) is the chapter-4 "fire-first-ask-questions-later" discipline. Note in your README whether your timeline keeps the deadman's receipt pointer independent of the credential-revocation receipt (the DAG treats them as siblings fanning out from `1a`).
- Produce an **`intentionally-partial` containment receipt** for a widespread incident where the on-call engineer deliberately skips `4-tier-lock` because a coordinated re-tiering is in flight. Write the signed skip-reason block (chapter 4 "The on-call engineer deliberately skips a node") and confirm the DAG state records `intentionally-partial` with the skip receipt referenced.
- Walk the **recovery sequence** — the reverse DAG from chapter 4 "Recovery — re-opening the agent." Produce a YAML timeline of the seven steps (CAP closure → re-certification → tier-lock release → unsuspend → fresh credentials → scope unfreeze or narrow re-grant → reconciliation). The anti-pattern "Recovery is just suspend-plus-unsuspend" is what the full walk inoculates against.
- Extend `reconciliation/observations.json` with a **`chapter-4 "A node fails"` variant**: the lifecycle registry is down; `3-suspend-agent` returns from cached state; one worker remains active because the orchestrator cannot see the suspension. Re-run the `jq` query and confirm the DAG state is `partial` with a manual-bypass escalation needed.
