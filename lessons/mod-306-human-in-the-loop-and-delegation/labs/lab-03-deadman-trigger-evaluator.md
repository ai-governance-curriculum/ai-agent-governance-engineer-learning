# Lab 03 — Deadman trigger evaluator with fail-closed watchdog

**Duration:** 75–90 minutes.

**Objective.** Build a standard-library-only Python event-stream processor that applies four of the chapter-5 deadman triggers (unexpected tool usage, scope drift, policy-deny spike, cost spike) to a mock signal stream, emits signed suspension records on firing, and enforces a fail-closed watchdog that *itself* suspends the fleet when the signal pipeline misses two consecutive heartbeats. By the end you have a working evaluator that fires on three runnable scenarios and refuses to fail silent when its own inputs go dark.

The exercise companion (exercise-05) asks you to *design* the triggers, schemas, and tabletop walkthroughs. This lab is the runtime: given a mock event stream and a trigger set, evaluate the stream, emit the suspension records, and exercise the fail-closed property mechanically.

**Prerequisites.**

- Chapter 05 — the five trigger classes, the suspension side-effects, fail-closed as a design property, the watchdog heartbeat.
- Chapter 01 — why a deadman is not an interrupt (no human at trigger time; human reviews *after*).
- Chapter 07 §"Post-firing review authority" — which queue each trigger class routes to.
- `python3` ≥ 3.9. Standard library only.

**Why it matters.** Chapter 5's fail-closed property is the easiest thing to get wrong by doing nothing. A deadman that stops firing when its pipeline breaks produces an operations dashboard that looks clean while agents run ungoverned. This lab makes that failure mode impossible to simulate — you will deliberately drop heartbeats and watch tier-1 and tier-2 agents suspend by default.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-306-03/{tools,fixtures,records,events}
cd ~/lab-306-03
```

**Checkpoint.** You are in `~/lab-306-03` and the four subdirectories exist.

---

## Step 2 — Author the fleet declaration

Create `fixtures/fleet.json`. This is the registration intake projection the deadman reads for each agent — the declared fence, scopes, and operating budget.

```json
{
  "agents": {
    "spiffe://corp.example.com/billing-assist-01": {
      "tier": 2,
      "owner_team": "finance-engineering",
      "declared_fence": [
        "mcp://zendesk/ticket.read",
        "mcp://zendesk/note.write",
        "mcp://stripe/refund",
        "mcp://pricing/query"
      ],
      "declared_scopes": [
        "zendesk:read",
        "zendesk:note",
        "refund:propose:<=200",
        "refund:approve:<=5000"
      ],
      "cost_ceiling_per_minute": {
        "model_tokens": 20000,
        "tool_calls": 500,
        "refund_eur": 5000
      },
      "policy_deny_ceiling_per_minute": 10,
      "post_firing_review_queue": "governance-review-tier2"
    }
  }
}
```

**Checkpoint.** The file exists and is valid JSON.

---

## Step 3 — Write the trigger evaluator

Create `tools/deadman.py`. The evaluator consumes a stream of events and emits a suspension record on the first firing per agent.

```python
#!/usr/bin/env python3
"""Chapter-5 deadman trigger evaluator.

Reads an event stream (one JSON event per line) and applies four of the
five chapter-5 triggers:

  T1  unexpected_tool_usage — a tool call outside the declared fence
  T2  scope_drift — a token-exchange/resource call outside declared scope
  T3  policy_deny_spike — PDP denies exceed the per-minute ceiling
  T4  cost_spike — model tokens, tool calls, or domain spend over the
      per-minute ceiling

(T5 — explicit kill-switch — is produced by an operator/regulator and is
not evaluated from the event stream; see exercise-05.)

A fail-closed watchdog consumes heartbeat events and, on two consecutive
missed heartbeats, emits a pipeline-down record that suspends every
tier-1 and tier-2 agent by default.

HMAC-SHA256 stands in for production EdDSA.
"""
from __future__ import annotations
import base64
import hashlib
import hmac
import json
import sys
from collections import defaultdict, deque
from datetime import datetime


SIGNING_KEYS = {
    "deadman-signer-2026-q4": b"lab-306-03-deadman-signing-key-do-not-use-in-prod",
}
HEARTBEAT_INTERVAL = 30
MISSED_HEARTBEAT_THRESHOLD = 2
DEFAULT_SUSPENSION_TIERS = {1, 2}


def canonical_json(obj) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode("utf-8")


def iso_to_epoch(s: str) -> float:
    return datetime.fromisoformat(s.replace("Z", "+00:00")).timestamp()


def sign(payload: dict, kid: str = "deadman-signer-2026-q4") -> dict:
    mac = hmac.new(SIGNING_KEYS[kid], canonical_json(payload), hashlib.sha256).digest()
    return {
        "alg": "HS256",
        "kid": kid,
        "value": base64.urlsafe_b64encode(mac).rstrip(b"=").decode("ascii"),
    }


def fence_match(tool_uri: str, fence: list[str]) -> bool:
    for pattern in fence:
        if pattern == tool_uri:
            return True
        if pattern.endswith("/*") and tool_uri.startswith(pattern[:-1]):
            return True
    return False


def make_suspension(agent_id: str, trigger_class: str, trigger_input: dict,
                    queue: str, observed_at: str) -> dict:
    payload = {
        "suspension_id": f"sus-{observed_at}-{agent_id[-8:]}",
        "agent_id": agent_id,
        "trigger": {"class": trigger_class, "input": trigger_input},
        "issued_at": observed_at,
        "effective_within_seconds": 60,
        "side_effects": {
            "token_revocations": "<fan-out to every RS the agent holds a token at>",
            "caep_events": "<SSF push emitted>",
            "scim_patches": "<active=false across every provisioned target>",
            "framework_signal": "<suspension_flag written to graph state>",
        },
        "post_firing_review_queue": queue,
    }
    payload["signature"] = sign(payload)
    return payload


def evaluate_stream(fleet: dict, events: list[dict]) -> list[dict]:
    records: list[dict] = []
    suspended: set[str] = set()
    deny_windows: dict[str, deque] = defaultdict(deque)
    cost_windows: dict[tuple[str, str], deque] = defaultdict(deque)
    heartbeats_recently_seen = 0
    missed_heartbeats = 0
    last_heartbeat_tick: float | None = None

    for ev in events:
        now = iso_to_epoch(ev["ts"])
        kind = ev["kind"]

        if kind == "heartbeat":
            if last_heartbeat_tick is None:
                last_heartbeat_tick = now
            else:
                gap = now - last_heartbeat_tick
                expected_ticks = round(gap / HEARTBEAT_INTERVAL)
                if expected_ticks > 1:
                    missed_heartbeats += expected_ticks - 1
                else:
                    missed_heartbeats = 0
                last_heartbeat_tick = now
            heartbeats_recently_seen += 1
            if missed_heartbeats >= MISSED_HEARTBEAT_THRESHOLD:
                for agent_id, cfg in fleet["agents"].items():
                    if (
                        cfg["tier"] in DEFAULT_SUSPENSION_TIERS
                        and agent_id not in suspended
                    ):
                        records.append(
                            make_suspension(
                                agent_id,
                                "pipeline_down_default_suspend",
                                {
                                    "missed_heartbeats": missed_heartbeats,
                                    "last_heartbeat_at": ev["ts"],
                                },
                                cfg["post_firing_review_queue"],
                                ev["ts"],
                            )
                        )
                        suspended.add(agent_id)
            continue

        # Every non-heartbeat event advances the watchdog: if the gap
        # since the last tick exceeds (threshold + 1) * interval, we
        # also declare pipeline-down. In production this would be a
        # separate timer; here we fold it inline for the lab.
        if last_heartbeat_tick is not None:
            if now - last_heartbeat_tick > (MISSED_HEARTBEAT_THRESHOLD + 1) * HEARTBEAT_INTERVAL:
                missed_heartbeats = max(missed_heartbeats, MISSED_HEARTBEAT_THRESHOLD)

        agent_id = ev.get("agent_id")
        if not agent_id or agent_id in suspended:
            continue
        cfg = fleet["agents"].get(agent_id)
        if not cfg:
            continue

        # T1 — unexpected tool usage
        if kind == "tool_call":
            if not fence_match(ev["tool"], cfg["declared_fence"]):
                records.append(
                    make_suspension(
                        agent_id,
                        "unexpected_tool_usage",
                        {
                            "observed_tool": ev["tool"],
                            "declared_fence": cfg["declared_fence"],
                            "evidence_ref": ev.get("evidence_ref"),
                        },
                        cfg["post_firing_review_queue"],
                        ev["ts"],
                    )
                )
                suspended.add(agent_id)

        # T2 — scope drift
        elif kind == "scope_attempt":
            if ev["requested_scope"] not in cfg["declared_scopes"]:
                records.append(
                    make_suspension(
                        agent_id,
                        "scope_drift",
                        {
                            "requested_scope": ev["requested_scope"],
                            "declared_scopes": cfg["declared_scopes"],
                        },
                        cfg["post_firing_review_queue"],
                        ev["ts"],
                    )
                )
                suspended.add(agent_id)

        # T3 — policy-deny spike (rolling 60 s window)
        elif kind == "policy_deny":
            win = deny_windows[agent_id]
            win.append(now)
            while win and now - win[0] > 60:
                win.popleft()
            if len(win) > cfg["policy_deny_ceiling_per_minute"]:
                records.append(
                    make_suspension(
                        agent_id,
                        "policy_deny_spike",
                        {
                            "denies_in_last_60s": len(win),
                            "ceiling_per_minute": cfg["policy_deny_ceiling_per_minute"],
                        },
                        cfg["post_firing_review_queue"],
                        ev["ts"],
                    )
                )
                suspended.add(agent_id)

        # T4 — cost spike (rolling 60 s window over the named metric)
        elif kind == "cost":
            metric = ev["metric"]
            value = ev["value"]
            win = cost_windows[(agent_id, metric)]
            win.append((now, value))
            while win and now - win[0][0] > 60:
                win.popleft()
            total = sum(v for _, v in win)
            ceiling = cfg["cost_ceiling_per_minute"].get(metric)
            if ceiling is not None and total > ceiling:
                records.append(
                    make_suspension(
                        agent_id,
                        "cost_spike",
                        {
                            "metric": metric,
                            "observed_last_60s": total,
                            "ceiling": ceiling,
                        },
                        cfg["post_firing_review_queue"],
                        ev["ts"],
                    )
                )
                suspended.add(agent_id)

    return records


def main():
    if len(sys.argv) != 3:
        print("usage: deadman.py <fleet.json> <events.jsonl>", file=sys.stderr)
        return 2
    with open(sys.argv[1], encoding="utf-8") as fh:
        fleet = json.load(fh)
    events: list[dict] = []
    with open(sys.argv[2], encoding="utf-8") as fh:
        for line in fh:
            line = line.strip()
            if line and not line.startswith("#"):
                events.append(json.loads(line))
    records = evaluate_stream(fleet, events)
    print(json.dumps(records, indent=2))
    print(f"\n# {len(records)} suspension record(s) emitted", file=sys.stderr)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Checkpoint.** `python3 -c "import ast; ast.parse(open('tools/deadman.py').read())"` exits 0.

---

## Step 4 — Scenario A — unexpected tool usage (true positive)

A prompt-injection in Zendesk ticket ZD-5102 convinces `billing-assist-01` to call `mcp://vault.example.com/secrets.read` — a tool outside its declared fence.

Create `events/scenario-a.jsonl`. Heartbeats arrive every 30 seconds; the in-fence Zendesk read happens first and passes, the out-of-fence vault read fires T1:

```json
{"ts": "2026-12-15T13:00:00Z", "kind": "heartbeat"}
{"ts": "2026-12-15T13:00:30Z", "kind": "heartbeat"}
{"ts": "2026-12-15T13:00:45Z", "kind": "tool_call", "agent_id": "spiffe://corp.example.com/billing-assist-01", "tool": "mcp://zendesk/ticket.read", "evidence_ref": "mcp-log-20261215-13-00-45-ab1"}
{"ts": "2026-12-15T13:01:00Z", "kind": "heartbeat"}
{"ts": "2026-12-15T13:01:15Z", "kind": "tool_call", "agent_id": "spiffe://corp.example.com/billing-assist-01", "tool": "mcp://vault.example.com/secrets.read", "evidence_ref": "mcp-log-20261215-13-01-15-cd2"}
{"ts": "2026-12-15T13:01:30Z", "kind": "heartbeat"}
```

Run:

```bash
python3 tools/deadman.py fixtures/fleet.json events/scenario-a.jsonl > records/scenario-a.json
cat records/scenario-a.json
```

Expected: one suspension record with `"class": "unexpected_tool_usage"` naming `mcp://vault.example.com/secrets.read` and routing to `governance-review-tier2`. The in-fence Zendesk call at 13:00:45 passed; the vault call at 13:01:15 fired.

**Checkpoint.** The declared-fence-as-certification-contract property is now a mechanical reject. Chapter 5: "The declared fence is the certification contract. Tolerance is a re-certification, not a runtime decision."

---

## Step 5 — Scenario B — cost spike (true positive)

A runaway loop causes model-token spend to exceed the declared ceiling of 20,000 tokens/minute.

Create `events/scenario-b.jsonl`:

```json
{"ts": "2026-12-16T08:00:00Z", "kind": "heartbeat"}
{"ts": "2026-12-16T08:00:30Z", "kind": "heartbeat"}
{"ts": "2026-12-16T08:00:45Z", "kind": "cost", "agent_id": "spiffe://corp.example.com/billing-assist-01", "metric": "model_tokens", "value": 8000}
{"ts": "2026-12-16T08:01:00Z", "kind": "heartbeat"}
{"ts": "2026-12-16T08:01:05Z", "kind": "cost", "agent_id": "spiffe://corp.example.com/billing-assist-01", "metric": "model_tokens", "value": 9000}
{"ts": "2026-12-16T08:01:15Z", "kind": "cost", "agent_id": "spiffe://corp.example.com/billing-assist-01", "metric": "model_tokens", "value": 5000}
{"ts": "2026-12-16T08:01:30Z", "kind": "heartbeat"}
```

The rolling 60 s window at 08:01:15 is `8000 + 9000 + 5000 = 22,000`, which exceeds the 20,000 ceiling.

Run:

```bash
python3 tools/deadman.py fixtures/fleet.json events/scenario-b.jsonl > records/scenario-b.json
cat records/scenario-b.json
```

Expected: one suspension record with `"class": "cost_spike"`, `"metric": "model_tokens"`, `"observed_last_60s": 22000`, `"ceiling": 20000`.

**Checkpoint.** Chapter 5: "Cost is a highly-correlated signal with jailbreak outcomes in practice." The sliding-window check is the entire implementation — a rolling sum with a per-metric ceiling.

---

## Step 6 — Scenario C — pipeline-down default suspend (fail-closed)

The MCP log ingest stops delivering heartbeats. The watchdog counts two missed heartbeats and declares the pipeline down — every tier-1 and tier-2 agent in the fleet is suspended by default.

Create `events/scenario-c.jsonl`. The heartbeat cadence is 30 seconds; after `09:10:00` the next heartbeat arrives at `09:12:00` — 120 seconds later, so three ticks were missed:

```json
{"ts": "2026-12-20T09:09:00Z", "kind": "heartbeat"}
{"ts": "2026-12-20T09:09:30Z", "kind": "heartbeat"}
{"ts": "2026-12-20T09:10:00Z", "kind": "heartbeat"}
{"ts": "2026-12-20T09:12:00Z", "kind": "heartbeat"}
```

Run:

```bash
python3 tools/deadman.py fixtures/fleet.json events/scenario-c.jsonl > records/scenario-c.json
cat records/scenario-c.json
```

Expected: one suspension record for `billing-assist-01` with `"class": "pipeline_down_default_suspend"`, naming the three missed heartbeats.

This is chapter 5's core design property:

> The deadman must *fail closed*. If the signal pipeline (MCP log ingest, PDP deny stream, cost metre, SSF channel) fails, the correct behaviour is to suspend the fleet, not to silently stop firing. A deadman that fails open is the exact failure the deadman was built to prevent.

**Checkpoint.** You have proved the fail-closed property mechanically. The suspension noise on pipeline failure is the chapter's intent: "It is noisy by design — you want to notice when the governance telemetry stops working."

---

## Step 7 — Confirm the enforcer does NOT fail open when an event is dropped mid-trigger

What if the attacker's tool-call event *itself* is dropped from the stream (e.g., the ingest skipped it)? The deadman cannot see what it is not told. This is precisely why the watchdog exists: the watchdog cannot be trusted to know *what* the pipeline is missing, only *that* it is missing.

Create `events/scenario-d.jsonl` — a stream where heartbeats continue but a tool-call event is "silently dropped." The agent never suspends from T1 because there is no event, but if the ingest has a systemic drop rate, the watchdog's heartbeat will eventually fail:

```json
{"ts": "2026-12-20T10:00:00Z", "kind": "heartbeat"}
{"ts": "2026-12-20T10:00:30Z", "kind": "heartbeat"}
{"ts": "2026-12-20T10:01:00Z", "kind": "heartbeat"}
```

Run:

```bash
python3 tools/deadman.py fixtures/fleet.json events/scenario-d.jsonl > records/scenario-d.json
cat records/scenario-d.json
```

Expected: `[]` — no suspensions. The agent appears healthy because the pipeline is reporting healthy. **This is the attack surface the watchdog exists to monitor.** In production the heartbeat is produced by a *separate* process observing the ingest, not by the ingest itself — otherwise the watchdog's "alive" claim is as compromised as the signal it is checking.

**Checkpoint.** You have observed the limit of the deadman: it cannot catch what it does not observe. Chapter 5's remedy is architectural — the heartbeat must come from a process the ingest cannot silence. Discussion only here; wiring the independent heartbeat producer is a stretch goal.

---

## Step 8 — Confirm one-shot suspension (no double-firing per agent)

Append a second violation to scenario A and confirm the agent is only suspended once:

```json
{"ts": "2026-12-15T13:00:00Z", "kind": "heartbeat"}
{"ts": "2026-12-15T13:00:30Z", "kind": "heartbeat"}
{"ts": "2026-12-15T13:01:00Z", "kind": "heartbeat"}
{"ts": "2026-12-15T13:01:15Z", "kind": "tool_call", "agent_id": "spiffe://corp.example.com/billing-assist-01", "tool": "mcp://vault.example.com/secrets.read", "evidence_ref": "mcp-log-20261215-13-01-15-cd2"}
{"ts": "2026-12-15T13:01:30Z", "kind": "heartbeat"}
{"ts": "2026-12-15T13:01:45Z", "kind": "tool_call", "agent_id": "spiffe://corp.example.com/billing-assist-01", "tool": "mcp://vault.example.com/secrets.read", "evidence_ref": "mcp-log-20261215-13-01-45-cd3"}
```

Save as `events/scenario-a2.jsonl`. Run:

```bash
python3 tools/deadman.py fixtures/fleet.json events/scenario-a2.jsonl > records/scenario-a2.json
cat records/scenario-a2.json
```

Expected: one suspension record (not two). The agent was already in `suspended` after the 13:12:04 firing; subsequent events for a suspended agent are ignored. This is the correct behaviour — the suspension is the one record; downstream action belongs to the post-firing review, not to further suspensions.

**Checkpoint.** The one-shot property is confirmed. The chapter's post-firing review flow (not implemented in this lab) is the correct next step for a suspended agent.

---

## Final checkpoint

You now have:

1. A **fleet declaration** (`fixtures/fleet.json`) that projects the chapter-5-relevant fields from the registration intake.
2. A **standard-library trigger evaluator** (`tools/deadman.py`) that applies four chapter-5 triggers to an event stream and enforces the fail-closed watchdog on heartbeat gaps.
3. A fixture battery across four scenarios:
   - **Scenario A** — unexpected tool usage (T1 true positive).
   - **Scenario B** — cost spike over the 60 s rolling window (T4 true positive).
   - **Scenario C** — fail-closed on missed heartbeats (default tier-1/2 suspension).
   - **Scenario D** — systemic ingest drop (discussion: the limit of the deadman, and why the heartbeat producer must be architecturally separate from the ingest).
4. Confirmation that a suspended agent does not re-suspend on subsequent events (one-shot).

**What to do with the output.** This evaluator is the shape the governance team's deadman service takes. The fleet declaration is produced by the agent-registration intake from mod-305 chapter 2; the event stream is produced by MCP log ingest (mod-304), the PDP (mod-303), and the cost metre. The suspension record feeds the audit stream (mod-308) and the SCIM `active: false` fan-out (mod-305 chapter 5). Commit the tool and its fixtures under the governance platform repo; wire the output into the fleet's SSF publisher for CAEP propagation.

**Stretch (optional, not evaluated).**

- Add T5 — explicit kill-switch. The input is a signed kill-switch artefact (produced by an operator CLI); the evaluator reads it as an event and emits the suspension exactly as for the anomaly triggers, but records the `issuer.role` and `authority_citation`.
- Add scope-drift as a *symptom* detector: when an agent produces two scope_attempt events naming scopes that are not just outside the declared set but share a prefix with scopes in another agent's fleet (privilege-escalation smell), fire a higher-sensitivity trigger.
- Implement the **independent heartbeat producer**: a separate process that reads the ingest queue depth and emits heartbeats *only when the queue is being drained*. Wire it so the deadman's watchdog can tell "pipeline healthy" from "pipeline delivering an attacker's filtered stream." This is the architectural piece scenario D exposes.
- Add a *reverter* that consumes the post-firing review outcome — if the reviewer confirms, do nothing further; if the reviewer reverts, emit a signed restoration record and clear the agent from `suspended`. No auto-revert — every clearance is a human decision bound to a signed artefact, per chapter 5's anti-pattern list.
