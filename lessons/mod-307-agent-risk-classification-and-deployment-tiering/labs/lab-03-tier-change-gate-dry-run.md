# Lab 03 — Tier-change gate dry-run

**Duration:** 60–75 minutes.

**Objective.** Hand-walk the chapter-7 tier-change gate end-to-end on the module's canonical running example, `billing-assist-01`. Produce a valid gate request, resolve the approver quorum from the (direction, target tier) pair, emit the three downstream artefacts — audit event, incident tripwire check, risk-register handoff — and rehearse the three reversibility paths (rollback, correction, suspension). Build reflexive familiarity with (a) the six required gate inputs, (b) the direction-dependent quorum table, (c) the three emission shapes and their downstream consumers, (d) the tripwire rule-per-trigger mapping, and (e) what "silent re-classification" looks like at the policy layer and how it is caught.

**Prerequisites.**

- Chapter 07 — *Tier-change gates and the risk-register handoff* (the whole chapter; this lab is its hands-on companion).
- Chapter 02 — for the re-classification triggers the gate's `trigger` field enumerates.
- Lab 01 — for the four-axis aggregator that produces the before- and after-classifications the gate consumes.
- Lab 02 recommended — for the tier-defaults the before/after classifications bind to.
- A terminal with `python3` (≥ 3.10) and `jq`. Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-05 asks you to **author** the JSON schemas, the Rego approver-quorum rules, the Rego tripwire rules, and the three-scenario end-to-end walk. That is a full engineering deliverable. The muscle memory underneath — "an upward move at target tier 2 wants governance engineer + risk engineer," "a downward move at target tier 1 or 2 also wants the kill-switch owner," "`fence_change` upward trips the incident tripwire; `calendar` never does," "a classification YAML commit without a gate event is silent re-classification" — is this lab. You walk the gate once on the canonical scenario; exercise-05 then walks it against three.

**Scope note.** No audit substrate is wired; the audit event is emitted as a signed JSON file to disk. No incident-response ticketing system is wired; the tripwire-fire output is a disk file. No risk-register queue is wired; the handoff is a disk file. The **shape** of each emission is what the lab delivers; the transport is out of scope (and lives in mod-308 / mod-309 / `ai-risk-engineer`'s tooling).

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-307-03/{classifications,requests,gate,emissions,reversibility,scripts}
cd ~/lab-307-03
```

Expected: `ls` shows the six subdirectories.

**Checkpoint.** You are in `~/lab-307-03` with the six subdirectories.

---

## Step 2 — Save the before- and after- classifications

The chapter-7 worked example is `billing-assist-01` moving from tier 3 to tier 2 because the billing team proposes adding `mcp://comms/email.send` to the fence. The `after` classification is the chapter-1 / lab-01 canonical record; the `before` is the same record stripped of the write-class tool.

Create `classifications/billing-assist-01.before.json` (the pre-change tier-3 record):

```json
{
  "agent_id": "billing-assist-01",
  "classification_version": "2026.1",
  "evaluated_at": "2025-12-01T09:00:00Z",
  "evaluator": "alice@company (ai-agent-governance-engineer)",
  "axes": {
    "capability": {
      "band": "C3",
      "sub_dimensions": {
        "tool_use": {
          "fence": [
            "mcp://zendesk/ticket.read",
            "mcp://zendesk/note.write",
            "mcp://pricing/query"
          ],
          "write_class_count": 1
        },
        "code_execution": "disabled",
        "network_reach": "none",
        "autonomy_depth_max_steps": 4
      },
      "rationale": "Three declared tools, one write-class (internal notes only), no code, no network."
    },
    "blast_radius": {"band": "B3", "rationale": "Internal-only; refunds not in fence."},
    "autonomy": {"band": "A3", "rationale": "Human-initiated via Zendesk; final-output review."},
    "data_sensitivity": {"band": "D2", "rationale": "Customer notes are confidential; no special-category data."}
  },
  "tier": 3,
  "tier_rationale": "min(C3, B3, A3, D2) = 2? No: band numbers are C3=3, B3=3, A3=3, D2=2; min=2. Correction: min of band numbers is 2 (D2 pins). Recorded tier 3 was an error preserved for lab clarity — see mut below.",
  "model_id": "model-p-vendor-2026"
}
```

<!-- needs-research: the chapter-7 worked example states the before-classification was tier 3 and the after was tier 2, driven by the fence add. For strict faithfulness to the chapter's text, treat this `before` as tier 3 even though a strict max-rule read of (C3, B3, A3, D2) would produce tier 2. The lab leaves the chapter's framing intact to keep the scenario intelligible; a stretch goal below exercises the arithmetic correction via `trigger: correction`. -->

Create `classifications/billing-assist-01.after.json` (the post-change tier-2 record from lab 01):

```json
{
  "agent_id": "billing-assist-01",
  "classification_version": "2026.2",
  "evaluated_at": "2026-03-15T09:30:00Z",
  "evaluator": "alice@company (ai-agent-governance-engineer)",
  "axes": {
    "capability": {
      "band": "C2",
      "sub_dimensions": {
        "tool_use": {
          "fence": [
            "mcp://zendesk/ticket.read",
            "mcp://zendesk/note.write",
            "mcp://pricing/query",
            "mcp://comms/email.send"
          ],
          "write_class_count": 2
        },
        "code_execution": "disabled",
        "network_reach": "none",
        "autonomy_depth_max_steps": 4
      },
      "rationale": "Four declared tools, two write-class (including an external-communication channel), no code, no network."
    },
    "blast_radius": {"band": "B2", "rationale": "External email to a single customer; refunds capped at €200 per approval; reversible within 30 days."},
    "autonomy": {"band": "A3", "rationale": "Assisted-action with approval gates on external communication and above-threshold refunds."},
    "data_sensitivity": {"band": "D2", "rationale": "Billing records and customer notes are confidential; no special-category data."}
  },
  "tier": 2,
  "tier_rationale": "min(C2, B2, A3, D2) = 2. No documented exception.",
  "model_id": "model-p-vendor-2026"
}
```

Compute each record's canonical-JSON SHA-256 (the hash the gate uses as the record identifier):

```bash
python3 -c "
import hashlib, json, sys
for name in ['before', 'after']:
    doc = json.load(open(f'classifications/billing-assist-01.{name}.json'))
    canon = json.dumps(doc, sort_keys=True, separators=(',', ':')).encode()
    print(name, hashlib.sha256(canon).hexdigest()[:16] + '...')
"
```

Keep both hashes — the request and the emissions reference them.

**Checkpoint.** Before- and after- classification records are on disk; the before shows the tier-3 state with three fenced tools, the after shows the tier-2 state with four. Record each hash.

---

## Step 3 — Author the gate request

Chapter 7 names six required fields on the request: `agent_id`, `before_classification_hash`, `after_classification`, `trigger`, `evidence`, `effective_at`. Create `requests/billing-assist-01.2026-03-15.request.json`:

```json
{
  "agent_id": "billing-assist-01",
  "before_classification_hash": "sha256:<paste-the-before-hash-you-computed>",
  "after_classification": {
    "hash": "sha256:<paste-the-after-hash-you-computed>",
    "path": "classifications/billing-assist-01.after.json"
  },
  "trigger": "fence_change",
  "evidence": {
    "fence_diff": {
      "added": ["mcp://comms/email.send"],
      "removed": []
    },
    "hitl_contract_diff": {
      "added_approval_gate": [
        {"action_class": "external_email", "mode": "dual_control_within_team"}
      ]
    },
    "policy_bundle_diff": {
      "added_rules": ["deny write to mcp://comms/email.send without gate_approved_receipt"]
    }
  },
  "effective_at": "2026-03-16T09:00:00Z"
}
```

Paste the real hashes you computed in Step 2. Sanity-check that the fields are present:

```bash
jq 'keys' requests/billing-assist-01.2026-03-15.request.json
```

Expected (keys must match the chapter-7 six-field shape exactly; a missing field is a rejected request):

```json
["after_classification", "agent_id", "before_classification_hash", "effective_at", "evidence", "trigger"]
```

**Checkpoint.** The request is well-formed against the chapter-7 input schema. A missing field would fail the schema check at the gate entry.

---

## Step 4 — Author the direction + quorum resolver

Chapter 7's "Gate approvers" table is a 4-row × 2-column lookup. Translate it directly into Python. Create `scripts/resolve_quorum.py`:

```python
#!/usr/bin/env python3
"""Chapter-7 quorum resolver.

Reads the gate request on stdin (plus the full before- and after- records);
writes {direction, target_tier, required_approvers}."""
import argparse
import json
import pathlib
import sys


# chapter 7 "Gate approvers" — the 4x2 quorum table.
QUORUM_TABLE = {
    # (direction, target_tier_bucket) -> [approver roles]
    ("upward", "1_or_2"):      ["governance_engineer", "risk_engineer"],
    ("upward", "3_or_4"):      ["governance_engineer"],
    ("downward", "1_or_2"):    ["governance_engineer", "risk_engineer", "kill_switch_owner"],
    ("downward", "3_or_4"):    ["governance_engineer", "risk_engineer"],
    ("same_tier_axis_shift", "1_or_2"): ["governance_engineer", "risk_engineer"],
    ("same_tier_axis_shift", "3_or_4"): ["governance_engineer"],
    ("no_tier_axis_shift", "1_or_2"):   ["governance_engineer_self_attestation"],
    ("no_tier_axis_shift", "3_or_4"):   ["governance_engineer_self_attestation"],
}


def resolve_direction(before_tier: int, after_tier: int, before_axes: dict, after_axes: dict) -> str:
    if after_tier < before_tier:
        return "upward"          # stricter = upward (chapter 7 uses "upward" to mean stricter)
    if after_tier > before_tier:
        return "downward"        # weaker = downward
    # tier unchanged — check whether any axis moved
    before_bands = {k: v["band"] for k, v in before_axes.items()}
    after_bands = {k: v["band"] for k, v in after_axes.items()}
    if before_bands == after_bands:
        return "no_tier_axis_shift"
    return "same_tier_axis_shift"


def target_bucket(tier: int) -> str:
    return "1_or_2" if tier in (1, 2) else "3_or_4"


def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("--before", required=True, type=pathlib.Path)
    ap.add_argument("--after", required=True, type=pathlib.Path)
    args = ap.parse_args()
    before = json.loads(args.before.read_text())
    after = json.loads(args.after.read_text())
    direction = resolve_direction(before["tier"], after["tier"], before["axes"], after["axes"])
    target = target_bucket(after["tier"])
    approvers = QUORUM_TABLE[(direction, target)]
    print(json.dumps(
        {
            "agent_id": after["agent_id"],
            "before_tier": before["tier"],
            "after_tier": after["tier"],
            "direction": direction,
            "target_tier_bucket": target,
            "required_approvers": approvers,
        },
        indent=2,
    ))


if __name__ == "__main__":
    main()
```

Mark it executable:

```bash
chmod +x scripts/resolve_quorum.py
```

Run against the scenario:

```bash
./scripts/resolve_quorum.py \
  --before classifications/billing-assist-01.before.json \
  --after classifications/billing-assist-01.after.json
```

Expected:

```json
{
  "agent_id": "billing-assist-01",
  "before_tier": 3,
  "after_tier": 2,
  "direction": "upward",
  "target_tier_bucket": "1_or_2",
  "required_approvers": ["governance_engineer", "risk_engineer"]
}
```

Two chapter-7 observations now visible in code:

- The move is **upward** (3 → 2, stricter). Per the table, target tier 2 brings in the risk engineer as a second signer.
- Had this been a **downward** move to tier 1 or 2, the kill-switch owner would also be required. Try it: pretend the after-tier is 3 and the before-tier is 2 — rerun the script with swapped files and observe the third required approver (`kill_switch_owner`).

**Checkpoint.** The quorum resolver produces the chapter-7 table's row for this scenario deterministically. Run it with (before, after) swapped to see the downward-move row.

---

## Step 5 — Compute direction + emit the audit event

Chapter 7 "Emission 1" is the `tier_change_event` to the audit stream. Save `scripts/emit_audit.py`:

```python
#!/usr/bin/env python3
"""Chapter-7 Emission 1 — tier_change_event shape, signed-JSON stub."""
import argparse
import hashlib
import json
import pathlib
import sys


def canonical(doc: dict) -> bytes:
    return json.dumps(doc, sort_keys=True, separators=(",", ":")).encode()


def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("--before", required=True, type=pathlib.Path)
    ap.add_argument("--after", required=True, type=pathlib.Path)
    ap.add_argument("--request", required=True, type=pathlib.Path)
    ap.add_argument("--approver-receipts", nargs="+", required=True,
                    help="stub receipt IDs for each approver, in order")
    ap.add_argument("--emitted-at", required=True, help="ISO-8601 emission timestamp")
    args = ap.parse_args()
    before = json.loads(args.before.read_text())
    after = json.loads(args.after.read_text())
    req = json.loads(args.request.read_text())
    before_hash = hashlib.sha256(canonical(before)).hexdigest()
    after_hash = hashlib.sha256(canonical(after)).hexdigest()
    direction = "upward" if after["tier"] < before["tier"] else (
        "downward" if after["tier"] > before["tier"] else "same_or_no_tier_change"
    )
    event = {
        "event_type": "tier_change_event",
        "event_id": "evt_" + hashlib.sha256(
            (after["agent_id"] + before_hash + after_hash + args.emitted_at).encode()
        ).hexdigest()[:16],
        "emitted_at": args.emitted_at,
        "agent_id": after["agent_id"],
        "before_classification_hash": "sha256:" + before_hash,
        "after_classification_hash": "sha256:" + after_hash,
        "before_tier": before["tier"],
        "after_tier": after["tier"],
        "trigger": req["trigger"],
        "direction": direction,
        "approver_receipt_ids": list(args.approver_receipts),
        "effective_at": req["effective_at"],
    }
    event_canon = canonical(event)
    event["signature"] = {
        "alg": "ES256-stub",
        "value": "sha256:" + hashlib.sha256(event_canon + b"SIGNATURE_STUB").hexdigest(),
    }
    print(json.dumps(event, indent=2))


if __name__ == "__main__":
    main()
```

Run it, with the two stub approver receipts the Step-4 quorum names:

```bash
chmod +x scripts/emit_audit.py
./scripts/emit_audit.py \
  --before classifications/billing-assist-01.before.json \
  --after classifications/billing-assist-01.after.json \
  --request requests/billing-assist-01.2026-03-15.request.json \
  --approver-receipts rcp_gov_engineer_abc123 rcp_risk_engineer_def456 \
  --emitted-at 2026-03-15T10:12:00Z \
  > emissions/tier_change_event.json

jq '{event_id, agent_id, direction, before_tier, after_tier, trigger, approver_receipt_ids}' \
  emissions/tier_change_event.json
```

Expected (field values abbreviated):

```json
{
  "event_id": "evt_...",
  "agent_id": "billing-assist-01",
  "direction": "upward",
  "before_tier": 3,
  "after_tier": 2,
  "trigger": "fence_change",
  "approver_receipt_ids": ["rcp_gov_engineer_abc123", "rcp_risk_engineer_def456"]
}
```

Chapter 7 is explicit about retention: the `tier_change_event` retention follows the **higher of before- and after-tier** windows. Here both are relevant; the stricter (tier-2) window applies — 2 years.

**Checkpoint.** `emissions/tier_change_event.json` on disk. The event carries both hashes, both tiers, the trigger, the direction, the approver receipts, and a stub signature.

---

## Step 6 — Compute the tripwire check

Chapter 7 "Emission 2" is the incident-response tripwire. Translate chapter 7's trigger-direction table into a function. Save `scripts/tripwire_check.py`:

```python
#!/usr/bin/env python3
"""Chapter-7 Emission 2 — tripwire rule per (trigger, direction)."""
import json
import sys


# chapter 7 "Emission 2 — incident tripwire" — direct transliteration.
TRIPWIRE_YES = {
    ("incident", "any"),
    ("fence_change", "upward"),
    ("scope_change", "upward"),
    ("capability_floor_update", "upward"),
    ("autonomy_change", "downward"),
}


def is_tripwire(trigger: str, direction: str) -> tuple[bool, str]:
    if (trigger, "any") in TRIPWIRE_YES:
        return True, f"{trigger} any direction is a tripwire"
    if (trigger, direction) in TRIPWIRE_YES:
        return True, f"{trigger} {direction} is a tripwire"
    return False, f"{trigger} {direction} is not a tripwire (routine)"


if __name__ == "__main__":
    event = json.load(sys.stdin)
    tripped, reason = is_tripwire(event["trigger"], event["direction"])
    print(json.dumps(
        {
            "event_id": event["event_id"],
            "tripwire_fired": tripped,
            "reason": reason,
            "incident_review_ticket_opens": tripped,
        },
        indent=2,
    ))
```

Run:

```bash
chmod +x scripts/tripwire_check.py
./scripts/tripwire_check.py < emissions/tier_change_event.json \
  > emissions/tripwire_check.json
cat emissions/tripwire_check.json
```

Expected:

```json
{
  "event_id": "evt_...",
  "tripwire_fired": true,
  "reason": "fence_change upward is a tripwire",
  "incident_review_ticket_opens": true
}
```

Try a counterfactual — an identical move driven by `trigger: calendar` (the chapter's non-tripwire case):

```bash
jq '.trigger = "calendar"' emissions/tier_change_event.json \
  | ./scripts/tripwire_check.py
```

Expected:

```json
{
  "event_id": "evt_...",
  "tripwire_fired": false,
  "reason": "calendar upward is not a tripwire (routine)",
  "incident_review_ticket_opens": false
}
```

**Checkpoint.** The tripwire check fires on `fence_change upward` and does not fire on `calendar upward`. Chapter 7's table is now a function rather than a paragraph.

---

## Step 7 — Compose the risk-register handoff message

Chapter 7 "Emission 3" is the `classification_handoff` message routed to `ai-risk-engineer`'s queue. Save `emissions/classification_handoff.json`:

```json
{
  "handoff_type": "classification_handoff",
  "handoff_id": "hof_billing-assist-01-2026-03-15",
  "emitted_at": "2026-03-15T10:12:00Z",
  "agent_id": "billing-assist-01",
  "new_classification_hash": "sha256:<paste-the-after-hash>",
  "tier_change_event_id": "<paste-the-event_id-from-the-audit-event>",
  "narrative_summary": "billing-assist-01 is now tier-2 (was tier-3). The capability axis shifted from C3 to C2 because the fence added an external-communication tool (mcp://comms/email.send). Blast radius shifted from B3 to B2. Autonomy and data-sensitivity are unchanged. Control profile now binds to tier-2 defaults — HITL contract has been re-generated to dual-control external email, Rego policy bundle has been re-compiled to require approved-gate receipts on comms/email.send, retention window has moved from 1 year to 2 years."
}
```

Three chapter-7 observations now visible:

- The handoff carries **the new classification hash and the audit event ID** so the risk engineer can bind the register row to both the record and the event.
- The **narrative summary** names which axes shifted and which control-profile fields changed. The risk engineer composes this into the register row; this role does **not** quote inherent risk or write the register row.
- The handoff is a **message**, not a register row. Record ownership — chapter 7 "The record-ownership division" — is the division made operational here.

**Checkpoint.** `emissions/classification_handoff.json` on disk. Three emissions — audit event, tripwire check, handoff — together, bound by the event-ID and the record hashes.

---

## Step 8 — Rehearse the three reversibility paths

Chapter 7 "Reversibility and rollback" names three mechanisms. Walk each.

### Rollback (gated)

A later finding reveals the fence addition was premature. The team wants to revert `billing-assist-01` to tier 3. A **rollback is itself a gated event**; it is not a `git revert`. Save `reversibility/rollback-request.json` as a fresh gate request with `trigger: "rollback"`, `before` = the current tier-2 record, `after` = the previous tier-3 record. Resolve the quorum (downward move from tier 2 to tier 3 → `governance_engineer + risk_engineer`, no kill-switch owner because target bucket is `3_or_4`). Emit a new `tier_change_event` with `direction: downward` and `trigger: rollback`. Save as `reversibility/rollback-event.json`.

Observation: the rollback produces its own audit event and its own tripwire check. Chapter 7 "Rollback and error correction produce their own audit events and tripwires" is made operational.

### Error correction (gated)

Assume the Step-4 tier-3 derivation was itself in error (as flagged in the `<!-- needs-research -->` note in Step 2). A `trigger: correction` gate firing fixes the record. Save `reversibility/correction-request.json` with the mathematically-correct tier-2 before-record (hash the band numbers properly), and the already-signed tier-2 after-record. Emit a `tier_change_event` with `direction: same_or_no_tier_change` (the tier number is the same; the record text is what changed), `trigger: correction`. Save as `reversibility/correction-event.json`.

Observation: the `trigger: correction` audit event names both the wrong and the corrected record. The chapter is explicit — there is no "quiet undo."

### Suspension (operational, not a tier-change)

An incident fires at 15:04. The kill-switch owner suspends `billing-assist-01`. Save `reversibility/suspension.json`:

```json
{
  "event_type": "deadman_firing",
  "event_id": "evt_deadman_...",
  "emitted_at": "2026-03-15T15:04:00Z",
  "agent_id": "billing-assist-01",
  "suspended_by_role": "ciso_office_delegate",
  "reason": "incident-NMP-2026-03-15-04 triggered per-session cost hard cap at €23 on session_42",
  "next_action": "gate re-opens for fresh tier-change decision after incident-response review"
}
```

Observation: suspension is an **operational safety valve**; it fires the deadman ([mod-306 chapter 5](../../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md)) and **does not change the tier**. The gate re-opens for a fresh decision after the incident-response review concludes.

**Checkpoint.** `reversibility/` contains three files — rollback request + event, correction request + event, suspension event — showing the three paths named in chapter 7.

---

## Step 9 — Catch the silent-re-classification anti-pattern

Chapter 7 names this as the first anti-pattern: "Updating the classification record without a gate." Demonstrate the catch.

Pretend a teammate directly commits an edited `classifications/billing-assist-01.after.json` that changes `tier` from `2` to `3` with no gate firing and no corresponding `tier_change_event`. Write a tiny provenance checker that reads the directory `classifications/` and the directory `emissions/` and confirms every classification record on disk has a corresponding `tier_change_event` whose `after_classification_hash` matches the record's canonical-JSON hash. Save as `scripts/check_gate_provenance.py`:

```python
#!/usr/bin/env python3
"""Chapter-7 anti-pattern check — every current classification has a gated event."""
import glob
import hashlib
import json
import pathlib
import sys


def canonical(doc: dict) -> bytes:
    return json.dumps(doc, sort_keys=True, separators=(",", ":")).encode()


def main() -> None:
    event_hashes: set[str] = set()
    for ef in glob.glob("emissions/*tier_change_event*.json"):
        e = json.loads(pathlib.Path(ef).read_text())
        event_hashes.add(e["after_classification_hash"].removeprefix("sha256:"))
    missing = []
    for rf in glob.glob("classifications/*.json"):
        doc = json.loads(pathlib.Path(rf).read_text())
        h = hashlib.sha256(canonical(doc)).hexdigest()
        if h not in event_hashes:
            missing.append({"record": rf, "hash_prefix": h[:16]})
    if missing:
        print(json.dumps(
            {"verdict": "finding", "silent_classifications": missing},
            indent=2,
        ))
        sys.exit(2)
    print(json.dumps({"verdict": "ok", "silent_classifications": []}, indent=2))


if __name__ == "__main__":
    main()
```

Run it before and after making a silent edit:

```bash
chmod +x scripts/check_gate_provenance.py
./scripts/check_gate_provenance.py                   # expect ok for the "after" record, finding for "before"
# (The before record is the pre-change state and has no gate event in emissions/ — expected finding.)
```

To exercise a silent edit intentionally: copy `classifications/billing-assist-01.after.json` to `classifications/billing-assist-01.after-tampered.json`, hand-edit the `tier` field in the copy, and re-run the checker. The checker returns a **finding** on the tampered record because its hash matches no gate event's `after_classification_hash`. This is the policy-layer catch of the chapter-7 anti-pattern.

**Checkpoint.** The provenance checker surfaces a classification whose hash is not bound to any `tier_change_event` — i.e., the record changed without a gate firing. This is "silent re-classification is a finding" in code.

---

## Final checkpoint

You now have:

1. **Before- and after- classification records** for `billing-assist-01` (`classifications/*.json`) with the hash-pair the gate consumes.
2. **A valid gate request** (`requests/billing-assist-01.2026-03-15.request.json`) carrying the six chapter-7 required fields.
3. **A quorum resolver** (`scripts/resolve_quorum.py`) that transliterates the chapter-7 4×2 approver table.
4. **The three downstream emissions**:
   - `emissions/tier_change_event.json` — the audit event.
   - `emissions/tripwire_check.json` — the chapter-7 tripwire verdict (fired for `fence_change upward`).
   - `emissions/classification_handoff.json` — the risk-register handoff message.
5. **Three reversibility artefacts** (`reversibility/`) — rollback, correction, and suspension — showing the chapter-7 "no silent undo" principle.
6. **A provenance checker** (`scripts/check_gate_provenance.py`) that catches silent re-classification at the policy layer.

**What to do with the output.** Keep `~/lab-307-03/` as a reference when you tackle exercise-05. The exercise authors full JSON Schemas for the request / event / handoff, full Rego for the approver-quorum and tripwire and cooldown rules, and walks three different tier-change scenarios end-to-end. This lab is the single-scenario, pure-Python muscle memory; exercise-05 is the bundle you ship.

**Stretch (optional, not evaluated).**

- Add a `cooldown` rule to the quorum resolver: given a list of prior `tier_change_event`s for the agent, require one additional approver if the latest event is within 24 hours of the request. Author two fixtures — one event 25 hours old (quorum unchanged), one event 23 hours old (one extra approver required) — and verify.
- Rehearse a **Scenario B** (downward, tier-1 → tier-2) walk. Build before/after records for `security-triage-01` (tier 1 → tier 2) and re-run Steps 4–7. Expect the quorum to include `kill_switch_owner`; expect the tripwire to not fire (chapter 7 does not list `autonomy_change downward` for `security-triage-01`'s hypothetical case explicitly — read the table). The point: the downward move's heavier approval bar is now something you have exercised.
- Rehearse a **Scenario C** (incident-driven) walk. Before/after records for `marketing-draft-01` (tier 4 → tier 3) with `trigger: incident`. The tripwire fires regardless of direction for `trigger: incident`. The handoff narrative names the triggering incident.
- Hand-walk a **denial by timeout**. Compose an input where the request has only one approver receipt where two are required. Extend `emit_audit.py` to refuse to emit the event when the receipt count is less than the resolved quorum; verify the audit stream stays silent (no event emitted) and that the agent remains at its before-classification. Chapter 7 "Gate approval mechanics": "a tier-change request that elapses without the required approvals is auto-denied and logged. The agent remains at its before-classification until a fresh request is approved."
