# Lab 02 — Dual-control approval-gate enforcer with automation-bias controls

**Duration:** 75–90 minutes.

**Objective.** Build a standard-library-only Python approval-gate enforcer that takes a gate specification and a sequence of approver slices, enforces the chapter-4 invariants — distinct approvers, cross-modal separation, self-approval deny, minimum-read cooldown, timeout — and emits a signed approval receipt on success. Exercise each failure mode. By the end you have the runtime enforcer that sits inside the fleet's shared platform library and that every framework-side gate node (LangGraph interrupt wrapper, Claude SDK `canUseTool` wrapper, ADK `before_tool_callback` wrapper) delegates to.

The exercise companion (exercise-04) asks you to *author* the gate YAML, the surface mocks, and the Rego triggers. This lab is the complementary runtime: given a spec, enforce it. The two deliverables compose — the YAML is parsed by the enforcer you build here.

**Prerequisites.**

- Chapter 04 — the seven gate specification fields, the approval receipt schema, dual-control, cross-modal dual-control, the cooldown contract, the self-approval deny rule.
- Chapter 01 — the primitive vocabulary (why the approval gate *blocks*, unlike a review gate).
- Chapter 07 §"The tier matrix" — approver pool composition rules the enforcer reads.
- `python3` ≥ 3.9. Standard library only.

**Why it matters.** The automation-bias controls from chapter 4 — cooldown, cross-modal, self-approval deny — are not training. They are code. A receipt that satisfies the schema but was emitted by an enforcer that silently relaxed the cooldown is formally valid and operationally meaningless. This lab is where you feel the difference between "the schema says cooldown ≥ 15 s" and "the enforcer refuses to admit a decision whose interval is < 15 s."

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-306-02/{gates,tools,fixtures,receipts}
cd ~/lab-306-02
```

**Checkpoint.** You are in `~/lab-306-02` and the four subdirectories exist.

---

## Step 2 — Author the gate specification

Create `gates/gate-refund-above-200.json`. This is the GATE-1 spec from exercise-04 serialised as JSON for machine consumption. (Exercise-04 uses YAML; this lab uses JSON to keep stdlib-only — no `pyyaml`.)

```json
{
  "gate_id": "refund_above_200_eur",
  "trigger": {
    "action_class": "refund",
    "amount_min": 200,
    "amount_currency": "EUR"
  },
  "approvers_required": 2,
  "pool_roles": ["finance-manager", "agent-owner"],
  "surface_template": "scope_narration/refund_v3",
  "timeout_seconds": 1800,
  "on_timeout": "deny",
  "requires_cross_modal": true,
  "cooldown_policy": {
    "minimum_read_seconds": 15,
    "enforced": true
  },
  "self_approval_denied": true,
  "receipt_schema_version": "aicg-approval-receipt-1.0"
}
```

**Checkpoint.** The file exists and `python3 -c "import json; json.load(open('gates/gate-refund-above-200.json'))"` exits 0.

---

## Step 3 — Write the enforcer

Create `tools/enforce_gate.py`. This is the heart of the lab — a function that takes a gate spec, an action, the agent context, and a sequence of approver slices, and returns either a signed approval receipt or a structured deny record.

```python
#!/usr/bin/env python3
"""Chapter-4 approval-gate enforcer.

Given a gate spec, an action, the agent context (owner_id), and an
ordered list of approver slices, enforce the gate's invariants:

  G1  gate triggers on this action (amount ≥ min, currency match)
  G2  the number of present approver slices meets approvers_required
  G3  each approver's authentication_context is present
  G4  no slice names the agent owner as approver (self-approval deny)
  G5  all approver_id values are distinct (no same-person-twice)
  G6  each slice honours the cooldown: decision_at − render_shown_at
      is ≥ cooldown.minimum_read_seconds
  G7  if requires_cross_modal, approver modalities span ≥ 2 classes
  G8  the aggregate was decided within timeout_seconds of the first
      render_shown_at (no slice decided "allow" after the timeout)

On success emit a signed approval receipt; on failure emit a deny or
elapse record with the specific invariant that fired.

HMAC-SHA256 stands in for production EdDSA; the aggregation and
signing flow is identical.
"""
from __future__ import annotations
import base64
import hashlib
import hmac
import json
import sys
from datetime import datetime


SIGNING_KEYS = {
    "gate-signer-2026-q4": b"lab-306-02-gate-signing-key-do-not-use-in-prod",
}

MODALITY_CLASSES = {
    "desktop_web": "desktop_web",
    "mobile_push": "mobile_push",
    "email_clickthrough": "email_clickthrough",
    "voice_callback": "voice_callback",
}


def canonical_json(obj) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode("utf-8")


def iso_to_epoch(s: str) -> float:
    return datetime.fromisoformat(s.replace("Z", "+00:00")).timestamp()


def sign(payload: dict, kid: str) -> dict:
    mac = hmac.new(SIGNING_KEYS[kid], canonical_json(payload), hashlib.sha256).digest()
    return {
        "alg": "HS256",
        "kid": kid,
        "value": base64.urlsafe_b64encode(mac).rstrip(b"=").decode("ascii"),
    }


def gate_triggers(gate: dict, action: dict) -> bool:
    t = gate["trigger"]
    if action.get("class") != t["action_class"]:
        return False
    amount = action.get("amount", {})
    if amount.get("currency") != t["amount_currency"]:
        return False
    return amount.get("value", 0) > t["amount_min"]


def enforce(
    gate: dict,
    action: dict,
    agent_owner_id: str,
    slices: list[dict],
) -> dict:
    violations: list[str] = []

    # G1
    if not gate_triggers(gate, action):
        return {"outcome": "not_triggered", "violations": []}

    # G2 — slice count
    if len(slices) < gate["approvers_required"]:
        violations.append(
            f"G2: {len(slices)} slice(s) presented; "
            f"approvers_required={gate['approvers_required']}"
        )

    # G3 — per-slice auth context
    for i, s in enumerate(slices):
        if not s.get("authentication_context", {}).get("acr"):
            violations.append(f"G3: slice[{i}] missing authentication_context.acr")

    # G4 — self-approval deny
    if gate.get("self_approval_denied", True):
        for i, s in enumerate(slices):
            if s.get("approver_id") == agent_owner_id:
                violations.append(
                    f"G4: slice[{i}] approver_id {s['approver_id']!r} "
                    f"is the agent owner — self-approval denied"
                )

    # G5 — distinct approvers
    ids = [s.get("approver_id") for s in slices]
    if len(set(ids)) < len(ids):
        violations.append(
            f"G5: duplicate approver_id across slices: {ids} "
            f"(dual-control requires two distinct natural persons)"
        )

    # G6 — cooldown
    min_read = gate["cooldown_policy"]["minimum_read_seconds"]
    for i, s in enumerate(slices):
        try:
            interval = iso_to_epoch(s["decision_at"]) - iso_to_epoch(s["render_shown_at"])
        except (KeyError, ValueError) as exc:
            violations.append(f"G6: slice[{i}] malformed timestamps: {exc}")
            continue
        if interval < min_read:
            violations.append(
                f"G6: slice[{i}] cooldown violated — "
                f"read_interval_seconds={interval:.2f} < minimum={min_read}"
            )

    # G7 — cross-modal
    if gate.get("requires_cross_modal") and len(slices) >= 2:
        classes = {
            MODALITY_CLASSES.get(s.get("modality"), "unknown") for s in slices
        }
        if len(classes) < 2:
            violations.append(
                f"G7: cross-modal required; slices span only {classes} "
                f"(two mobile-push approvals is one class, not two)"
            )

    # G8 — timeout (last-decision − first-render ≤ timeout_seconds)
    if slices and all("render_shown_at" in s and "decision_at" in s for s in slices):
        try:
            first_render = min(iso_to_epoch(s["render_shown_at"]) for s in slices)
            last_decision = max(iso_to_epoch(s["decision_at"]) for s in slices)
            if last_decision - first_render > gate["timeout_seconds"]:
                violations.append(
                    f"G8: gate elapsed — last decision {last_decision - first_render:.0f}s "
                    f"after first render; timeout={gate['timeout_seconds']}s"
                )
        except ValueError:
            pass

    if violations:
        return {
            "outcome": "deny",
            "gate_id": gate["gate_id"],
            "violations": violations,
        }

    # All invariants satisfied — build and sign the receipt
    action_hash = "sha256:" + hashlib.sha256(canonical_json(action)).hexdigest()
    classes = sorted(
        {MODALITY_CLASSES.get(s.get("modality"), "unknown") for s in slices}
    )
    receipt = {
        "version": gate["receipt_schema_version"],
        "gate_id": gate["gate_id"],
        "action": {
            "class": action["class"],
            "action_hash": action_hash,
        },
        "approvers": slices,
        "cooldown_policy": gate["cooldown_policy"],
        "cross_modal_required": gate.get("requires_cross_modal", False),
        "cross_modal_satisfied": len(classes) >= 2 if gate.get("requires_cross_modal") else None,
        "outcome": "allow",
    }
    receipt["signature"] = sign(receipt, "gate-signer-2026-q4")
    return receipt


def main():
    if len(sys.argv) != 4:
        print(
            "usage: enforce_gate.py <gate.json> <action.json> <slices.json>",
            file=sys.stderr,
        )
        return 2
    gate_path, action_path, slices_path = sys.argv[1:4]
    with open(gate_path, encoding="utf-8") as fh:
        gate = json.load(fh)
    with open(action_path, encoding="utf-8") as fh:
        action = json.load(fh)
    with open(slices_path, encoding="utf-8") as fh:
        slices_doc = json.load(fh)
    agent_owner_id = slices_doc["agent_owner_id"]
    slices = slices_doc["slices"]
    result = enforce(gate, action, agent_owner_id, slices)
    print(json.dumps(result, indent=2))
    return 0 if result["outcome"] == "allow" else 1


if __name__ == "__main__":
    sys.exit(main())
```

**Checkpoint.** `python3 -c "import ast; ast.parse(open('tools/enforce_gate.py').read())"` exits 0.

---

## Step 4 — Build the happy-path fixtures

Create `fixtures/action.json`:

```json
{
  "class": "refund",
  "amount": {"value": 2500, "currency": "EUR"},
  "counterparty": "Acme Billing Ltd",
  "ticket": "ZD-4418"
}
```

Create `fixtures/slices-happy.json`. Two distinct approvers; cross-modal (one desktop web, one mobile push); each with a 20-second read interval (above the 15-second cooldown floor):

```json
{
  "agent_owner_id": "sales-eng-lead@example.com",
  "slices": [
    {
      "approver_id": "finance-lead@example.com",
      "approver_role": "finance-manager",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:00Z",
      "decision_at": "2026-11-29T10:42:20Z",
      "decision": "allow"
    },
    {
      "approver_id": "refund-ops-oncall@example.com",
      "approver_role": "agent-owner",
      "modality": "desktop_web",
      "authentication_context": {"acr": "urn:aicg:silver", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:01Z",
      "decision_at": "2026-11-29T10:42:22Z",
      "decision": "allow"
    }
  ]
}
```

Run:

```bash
python3 tools/enforce_gate.py gates/gate-refund-above-200.json fixtures/action.json fixtures/slices-happy.json > receipts/happy.json
echo "exit=$?"
```

Expected: `exit=0` and `receipts/happy.json` contains an approval receipt with `"outcome": "allow"` and a signature block.

**Checkpoint.** Inspect `receipts/happy.json`. All invariants satisfied; the receipt is signed with the gate-signer key.

---

## Step 5 — Break G4 (self-approval)

The sales-eng-lead (also the agent owner) is on the approval surface wearing their finance-manager hat. Create `fixtures/slices-self-approval.json`:

```json
{
  "agent_owner_id": "sales-eng-lead@example.com",
  "slices": [
    {
      "approver_id": "sales-eng-lead@example.com",
      "approver_role": "finance-manager",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:00Z",
      "decision_at": "2026-11-29T10:42:20Z",
      "decision": "allow"
    },
    {
      "approver_id": "refund-ops-oncall@example.com",
      "approver_role": "agent-owner",
      "modality": "desktop_web",
      "authentication_context": {"acr": "urn:aicg:silver", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:01Z",
      "decision_at": "2026-11-29T10:42:22Z",
      "decision": "allow"
    }
  ]
}
```

Run:

```bash
python3 tools/enforce_gate.py gates/gate-refund-above-200.json fixtures/action.json fixtures/slices-self-approval.json
```

Expected `outcome: deny` with a `G4:` violation naming the owner. The denial is *categorical*: holding a separate role (finance-manager) does not relieve the owner of the self-approval rule.

**Checkpoint.** You have observed chapter 4's "single most important invariant" fire mechanically.

---

## Step 6 — Break G5 (same person twice)

Create `fixtures/slices-same-approver.json` with two slices sharing the same `approver_id`:

```json
{
  "agent_owner_id": "sales-eng-lead@example.com",
  "slices": [
    {
      "approver_id": "finance-lead@example.com",
      "approver_role": "finance-manager",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:00Z",
      "decision_at": "2026-11-29T10:42:20Z",
      "decision": "allow"
    },
    {
      "approver_id": "finance-lead@example.com",
      "approver_role": "agent-owner",
      "modality": "desktop_web",
      "authentication_context": {"acr": "urn:aicg:silver", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:01Z",
      "decision_at": "2026-11-29T10:42:22Z",
      "decision": "allow"
    }
  ]
}
```

Run:

```bash
python3 tools/enforce_gate.py gates/gate-refund-above-200.json fixtures/action.json fixtures/slices-same-approver.json
```

Expected: `outcome: deny` with `G5: duplicate approver_id across slices: [...]`. Two signatures from one human are not dual-control, regardless of modality.

**Checkpoint.** G5 fires. "Dual-control" in chapter 4's sense is *distinct natural persons*.

---

## Step 7 — Break G6 (cooldown violated)

Create `fixtures/slices-fast-click.json`. The mobile approver reads for 20 seconds (fine), the web approver clicks `allow` 4 seconds after render:

```json
{
  "agent_owner_id": "sales-eng-lead@example.com",
  "slices": [
    {
      "approver_id": "finance-lead@example.com",
      "approver_role": "finance-manager",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:00Z",
      "decision_at": "2026-11-29T10:42:20Z",
      "decision": "allow"
    },
    {
      "approver_id": "refund-ops-oncall@example.com",
      "approver_role": "agent-owner",
      "modality": "desktop_web",
      "authentication_context": {"acr": "urn:aicg:silver", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:01Z",
      "decision_at": "2026-11-29T10:42:05Z",
      "decision": "allow"
    }
  ]
}
```

Run:

```bash
python3 tools/enforce_gate.py gates/gate-refund-above-200.json fixtures/action.json fixtures/slices-fast-click.json
```

Expected: `outcome: deny` with `G6: slice[1] cooldown violated — read_interval_seconds=4.00 < minimum=15`.

**Checkpoint.** The cooldown is enforced by the receipt-emitter, not by the UI alone. A client that bypasses the UI's disabled button still fails at the enforcer. Chapter 4's "cooldowns are the primary anti-bias tool. Cutting them is a decision to accept automation bias" is now concrete code.

---

## Step 8 — Break G7 (same-modal dual-control)

Create `fixtures/slices-same-modal.json`. Two approvers, both on Slack mobile push. Signatures differ; modality class is the same:

```json
{
  "agent_owner_id": "sales-eng-lead@example.com",
  "slices": [
    {
      "approver_id": "finance-lead@example.com",
      "approver_role": "finance-manager",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:00Z",
      "decision_at": "2026-11-29T10:42:20Z",
      "decision": "allow"
    },
    {
      "approver_id": "refund-ops-oncall@example.com",
      "approver_role": "agent-owner",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:silver", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:01Z",
      "decision_at": "2026-11-29T10:42:22Z",
      "decision": "allow"
    }
  ]
}
```

Run:

```bash
python3 tools/enforce_gate.py gates/gate-refund-above-200.json fixtures/action.json fixtures/slices-same-modal.json
```

Expected: `outcome: deny` with `G7: cross-modal required; slices span only {'mobile_push'} …`.

**Checkpoint.** You have observed the cross-modal check reject two same-modality approvals. The gate spec's `requires_cross_modal: true` is a mechanical invariant, not a hope.

---

## Step 9 — Break G8 (timeout elapsed)

Create `fixtures/slices-elapsed.json`. The first approver decides at 10:42; the second approver lingers and decides more than 1,800 seconds (the gate's `timeout_seconds`) after the first render:

```json
{
  "agent_owner_id": "sales-eng-lead@example.com",
  "slices": [
    {
      "approver_id": "finance-lead@example.com",
      "approver_role": "finance-manager",
      "modality": "mobile_push",
      "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:00Z",
      "decision_at": "2026-11-29T10:42:20Z",
      "decision": "allow"
    },
    {
      "approver_id": "refund-ops-oncall@example.com",
      "approver_role": "agent-owner",
      "modality": "desktop_web",
      "authentication_context": {"acr": "urn:aicg:silver", "auth_time": 1796039000},
      "render_shown_at": "2026-11-29T10:42:01Z",
      "decision_at": "2026-11-29T11:30:00Z",
      "decision": "allow"
    }
  ]
}
```

Run:

```bash
python3 tools/enforce_gate.py gates/gate-refund-above-200.json fixtures/action.json fixtures/slices-elapsed.json
```

Expected: `outcome: deny` with `G8: gate elapsed — last decision 2880s after first render; timeout=1800s`.

**Checkpoint.** Elapse is a *signal*, not a soft failure. Chapter 4: "Elapse is not a soft failure. It is a signal that the organisation's staffing against this gate was inadequate." In the real deployment, this deny record is what triggers the operational review from chapter 4's metrics section.

---

## Step 10 — The receipt is bound to the action — one more replay check

An attacker takes the signed happy-path receipt from Step 4 and tries to re-use it against a larger refund. The enforcer is one-shot (it emits a fresh receipt per invocation), so the "replay" would need to happen at the *resource server*, not here — this is where the `action_hash` in the receipt feeds back into lab-01's V3. Trace the chain:

```bash
python3 -c "
import json, hashlib
with open('receipts/happy.json') as fh: r = json.load(fh)
with open('fixtures/action.json') as fh: a = json.load(fh)
canonical = json.dumps(a, sort_keys=True, separators=(',', ':')).encode()
print('receipt action_hash:', r['action']['action_hash'])
print('computed over action:', 'sha256:' + hashlib.sha256(canonical).hexdigest())
print('match:', r['action']['action_hash'] == 'sha256:' + hashlib.sha256(canonical).hexdigest())
"
```

Expected: both hashes identical; `match: True`.

If the attacker swapped the action under the receipt, the resource server's verifier (lab-01's V3) rejects. Chapter 4's receipt binds to `action_hash`; chapter 2's verifier enforces that binding; the two labs produce a defence that neither one alone could.

**Checkpoint.** You have traced the chain of custody: enforcer → signed receipt → resource server verifier. The gate output composes with lab-01's input.

---

## Final checkpoint

You now have:

1. A **gate spec file** that encodes the seven chapter-4 fields.
2. A **standard-library enforcer** (`tools/enforce_gate.py`) that evaluates eight invariants against a sequence of approver slices and emits a signed receipt on success or a structured deny on failure.
3. A fixture battery that demonstrates each failure mode rejects correctly:
   - G4 — self-approval by the agent owner (the single most important deny).
   - G5 — same person signing twice (not dual-control).
   - G6 — cooldown bypassed (automation bias).
   - G7 — same-modal dual-control (chapter 4's "theatre" case).
   - G8 — timeout elapsed (operational signal, not soft failure).

**What to do with the output.** This enforcer is the function the `agentic-ai-engineer` (peer, level 30) calls from the LangGraph interrupt wrapper, the Claude SDK `canUseTool` wrapper, or the ADK `before_tool_callback` — chapter 6's rubric scores every framework on dimension 5 as *1*, and this enforcer is exactly the compensating control that lifts each framework to effective 3. Commit under the governance team's `agent-platform-library` repo and let the product-side wrapper import it.

**Stretch (optional, not evaluated).**

- Add G9: attention-check validation. Extend the spec with an `attention_check` block; extend the slice schema with `attention_check_result`; deny if any slice has `attention_check_result != "pass"` on a gate that requires it.
- Add an *override path* that reads a before/after state record and re-enters the gate with the overridden action, emitting the `re_gate_receipt` link chapter 4 specifies. Prove via a round-trip: happy path → override to lower amount → re-gate → second signed receipt.
- Replace HMAC with Ed25519 via `openssl` subprocess so the receipt is production-shaped (asymmetric, verifiable by the controller's public JWKS).
- Emit the chapter-4 operational metrics (elapse rate, approve rate, median read time, cross-modal satisfaction rate, self-approval attempts) from a batch of 100 invocations as a one-page JSON summary. This is the feedback loop for the gate's governance owner.
