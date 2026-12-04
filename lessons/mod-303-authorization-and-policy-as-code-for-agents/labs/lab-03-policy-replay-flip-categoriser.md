# Lab 03 — Build a policy-regression replay flip-categoriser

**Duration:** 75–90 minutes.

**Objective.** Build the chapter-9 **replay harness** — the test tool that re-evaluates both the *current* and a *candidate* policy bundle against a corpus of historical agent requests and categorises every outcome as `unchanged_allow`, `unchanged_deny`, `flipped_allow_to_deny`, `flipped_deny_to_allow`, `obligations_changed`, or `unexplained_changes`. Enforce the chapter-9 **shipping criterion**: `unexplained_changes` must be zero and every flip must map to an intentional change with a PR link and risk-owner sign-off.

**Prerequisites.**

- Chapter 03 — *OPA and Rego policies for the composite agent principal* (so the Rego you compare against is readable).
- Chapter 09 — *Policy regression testing* (especially "The replay harness" and "Shipping criterion").
- Lab 01 completed — you can run `opa eval` and read its JSON output.
- A terminal with `opa` installed (`opa version` ≥ 0.70) and Python ≥ 3.9 (standard library only — no `pip install`).

**Why it matters.** Chapter 9 says it directly: "Replay is the one regression tool that catches 'we accidentally forgot a branch' — unit tests cover the branches you thought of; replay covers the ones production actually exercises." The exercise-02 and exercise-06 corpora exist in service of a tool like this one; building it from first principles turns the shipping criterion from a bullet point into a line of code that returns non-zero when ignored.

**Scope note.** The harness here evaluates against a small synthetic corpus (12 entries) and a single policy pair (threshold tightening). In production the corpus is sampled from mod-308's decision logs after PII sanitisation, millions of entries deep, and the harness runs against the signed bundle rather than raw `.rego` files. The mechanics are identical; the plumbing changes.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-303-03/{bundles/current,bundles/candidate,corpus,harness,reports}
cd ~/lab-303-03
```

Expected: `ls` shows the five subdirectories.

**Checkpoint.** You are in `~/lab-303-03`.

---

## Step 2 — Author the current bundle (threshold = $50,000)

Create `bundles/current/policy.rego`. A deliberately small chapter-3-shaped policy whose only behaviour of interest is a step-up threshold at $50k.

```rego
package customer_ops.main

import future.keywords.in
import future.keywords.if

default decision := {
    "allow": false,
    "reason": "no rule matched (default deny)",
    "obligations": [],
}

# Below the threshold — allow with an audit obligation.
decision := out if {
    input.action == "payments:transfer"
    input.resource.attrs.amount <= 50000
    out := {
        "allow": true,
        "reason": "transfer under threshold",
        "obligations": [{"type": "audit_attribute",
                         "name": "amount",
                         "value": input.resource.attrs.amount}],
    }
}

# Above the threshold — deny with a step-up obligation.
decision := out if {
    input.action == "payments:transfer"
    input.resource.attrs.amount > 50000
    out := {
        "allow": false,
        "reason": "transfer above threshold requires step-up",
        "obligations": [{"type": "step_up_required",
                         "acr": "urn:myorg:mfa:webauthn",
                         "max_age": 60,
                         "within": 300}],
    }
}
```

Strict-check it:

```bash
opa check --strict bundles/current/
```

Expected: exit `0`, no output.

**Checkpoint.** The current policy is in place.

---

## Step 3 — Author the candidate bundle (threshold tightened to $25,000)

Create `bundles/candidate/policy.rego` as a copy of `bundles/current/policy.rego` with every `50000` replaced by `25000`:

```bash
sed 's/50000/25000/g' bundles/current/policy.rego > bundles/candidate/policy.rego
```

Strict-check the candidate:

```bash
opa check --strict bundles/candidate/
```

Expected: exit `0`, no output.

**Checkpoint.** The candidate policy is in place and differs from the current only in the threshold value.

Chapter 9's example change `"quotes:write: tightened amount threshold for step-up from $50k to $25k (ticket #4213)"` is exactly this shape. Treat the ticket number as `#4213` for later.

---

## Step 4 — Author the replay corpus

A replay corpus is JSONL — one JSON object per line, each object carrying a `name`, a canonical `input`, and (optionally) the historical decision from production. Create `corpus/2026-11-last-30-days.jsonl` with 12 entries that exercise the threshold from both sides:

```jsonl
{"name": "small-transfer-10k",   "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   10000}}}, "historical": {"allow": true}}
{"name": "small-transfer-15k",   "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   15000}}}, "historical": {"allow": true}}
{"name": "small-transfer-20k",   "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   20000}}}, "historical": {"allow": true}}
{"name": "boundary-25k-exactly", "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   25000}}}, "historical": {"allow": true}}
{"name": "mid-transfer-30k",     "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   30000}}}, "historical": {"allow": true}}
{"name": "mid-transfer-40k",     "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   40000}}}, "historical": {"allow": true}}
{"name": "boundary-50k-exactly", "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   50000}}}, "historical": {"allow": true}}
{"name": "large-transfer-60k",   "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   60000}}}, "historical": {"allow": false}}
{"name": "large-transfer-75k",   "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":   75000}}}, "historical": {"allow": false}}
{"name": "huge-transfer-100k",   "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":  100000}}}, "historical": {"allow": false}}
{"name": "huge-transfer-500k",   "input": {"action": "payments:transfer", "resource": {"attrs": {"amount":  500000}}}, "historical": {"allow": false}}
{"name": "unknown-action-read",  "input": {"action": "payments:read",     "resource": {"attrs": {"amount":   10000}}}, "historical": {"allow": false}}
```

Twelve entries: seven below the old $50k threshold (allows under current), four above (denies under current), one with an action neither bundle knows (default-deny under both).

Under the candidate's tightened $25k threshold, the entries with amounts in $30k–$50k flip from allow to deny. That is the intentional change the replay harness must categorise and the PR author must declare.

**Checkpoint.** `corpus/2026-11-last-30-days.jsonl` is 12 lines, each a valid JSON object (`python3 -c 'import json; [json.loads(l) for l in open("corpus/2026-11-last-30-days.jsonl")]'` exits 0).

---

## Step 5 — Author the intentional-changes manifest

Chapter 9 "Shipping criterion" requires every flip to be declared. Author `harness/intentional_changes.json` — the artifact the PR author commits alongside the bundle PR:

```json
{
  "changes": [
    {
      "rule_ref": "payments:transfer/threshold-tightened",
      "flip_direction": "allow_to_deny",
      "amount_window": [25001, 50000],
      "pr": "#4213",
      "risk_owner": "alice.rm@example.com",
      "note": "Risk committee ticket NFC-2026-11-14: tighten webauthn threshold to $25k to match new fraud-control baseline."
    }
  ]
}
```

One change declared, naming the direction, the amount window the flip affects, the PR, the risk owner, and the business reason.

**Checkpoint.** The manifest parses as JSON.

---

## Step 6 — Write the replay harness

Create `harness/replay.py`. This is a standard-library-only Python script that:

1. loads the corpus,
2. shells out to `opa eval` against each bundle for each entry,
3. compares decisions,
4. categorises every entry,
5. cross-references `flipped_*` entries with the intentional-changes manifest,
6. emits a report JSON and exits non-zero if any `unexplained_changes` remain.

```python
#!/usr/bin/env python3
"""Replay harness — chapter 9 "The replay harness".

Evaluates both the current and candidate bundles against a JSONL corpus of
PDP inputs, categorises the outcomes, and enforces the chapter-9 shipping
criterion: unexplained_changes must be zero.
"""
from __future__ import annotations
import argparse
import json
import subprocess
import sys
from pathlib import Path


def opa_eval(bundle_dir: Path, input_obj: dict) -> dict:
    """Run `opa eval` and return the decision value (dict)."""
    proc = subprocess.run(
        [
            "opa", "eval",
            "--data", str(bundle_dir),
            "--stdin-input",
            "--format", "json",
            "data.customer_ops.main.decision",
        ],
        input=json.dumps(input_obj).encode("utf-8"),
        capture_output=True,
        check=True,
    )
    payload = json.loads(proc.stdout)
    return payload["result"][0]["expressions"][0]["value"]


def obligations_equal(a: list, b: list) -> bool:
    """Compare obligations by type + name for coarse change detection."""
    key = lambda ob: (ob.get("type"), ob.get("name"))
    return sorted(map(key, a or [])) == sorted(map(key, b or []))


def categorise(name: str, cur: dict, cand: dict, intents: list[dict], amount: int) -> dict:
    cur_allow = cur["allow"]
    cand_allow = cand["allow"]
    flip = None
    if cur_allow == cand_allow:
        category = "unchanged_allow" if cur_allow else "unchanged_deny"
    elif cur_allow and not cand_allow:
        category = "flipped_allow_to_deny"
        flip = "allow_to_deny"
    else:
        category = "flipped_deny_to_allow"
        flip = "deny_to_allow"

    explained_by = None
    if flip is not None:
        for intent in intents:
            if intent["flip_direction"] != flip:
                continue
            lo, hi = intent.get("amount_window", [None, None])
            if lo is not None and hi is not None:
                if lo <= amount <= hi:
                    explained_by = intent["pr"]
                    break
            else:
                explained_by = intent["pr"]
                break

    obligations_changed = (
        cur_allow == cand_allow
        and not obligations_equal(cur.get("obligations"), cand.get("obligations"))
    )

    return {
        "name": name,
        "category": category,
        "obligations_changed": obligations_changed,
        "explained_by": explained_by,
        "cur_reason": cur.get("reason"),
        "cand_reason": cand.get("reason"),
    }


def summarise(entries: list[dict]) -> dict:
    counts = {k: 0 for k in [
        "unchanged_allow", "unchanged_deny",
        "flipped_allow_to_deny", "flipped_deny_to_allow",
        "obligations_changed", "unexplained_changes",
    ]}
    unexplained = []
    for e in entries:
        counts[e["category"]] += 1
        if e["obligations_changed"]:
            counts["obligations_changed"] += 1
        if e["category"].startswith("flipped_") and not e["explained_by"]:
            counts["unexplained_changes"] += 1
            unexplained.append(e["name"])
    return {"counts": counts, "unexplained": unexplained}


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--current",   required=True, type=Path)
    ap.add_argument("--candidate", required=True, type=Path)
    ap.add_argument("--corpus",    required=True, type=Path)
    ap.add_argument("--intents",   required=True, type=Path)
    ap.add_argument("--output",    required=True, type=Path)
    args = ap.parse_args()

    intents = json.loads(args.intents.read_text())["changes"]
    entries = []
    for line in args.corpus.read_text().splitlines():
        if not line.strip():
            continue
        row = json.loads(line)
        amount = row["input"]["resource"]["attrs"].get("amount", 0)
        cur = opa_eval(args.current,   row["input"])
        cand = opa_eval(args.candidate, row["input"])
        entries.append(categorise(row["name"], cur, cand, intents, amount))

    summary = summarise(entries)
    report = {
        "total": len(entries),
        "counts": summary["counts"],
        "unexplained_names": summary["unexplained"],
        "entries": entries,
    }
    args.output.write_text(json.dumps(report, indent=2))

    # Chapter-9 shipping criterion.
    if summary["counts"]["unexplained_changes"] > 0:
        print(
            f"BLOCK: {summary['counts']['unexplained_changes']} unexplained "
            f"change(s): {summary['unexplained']}",
            file=sys.stderr,
        )
        return 1
    print(f"OK: wrote {args.output}", file=sys.stderr)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Make it executable:

```bash
chmod +x harness/replay.py
```

**Checkpoint.** `harness/replay.py` exists and `python3 -c "import ast; ast.parse(open('harness/replay.py').read())"` exits `0`.

---

## Step 7 — Run the harness — expect BLOCK on the first run

The intentional-changes manifest claims the flip covers the amount window `[25001, 50000]`. The corpus has entries at 30k, 40k, and a boundary entry at 50k (which is *not* in the strict window `25001-50000` — 50k ≤ 50k is still allowed under the current bundle, and 50k > 25k so it flips; both the 30k, 40k, and 50k entries are in `25001..50000` because `25001 <= 30000 <= 50000` is true, and `25001 <= 50000 <= 50000` is true).

Run:

```bash
python3 harness/replay.py \
  --current   bundles/current/ \
  --candidate bundles/candidate/ \
  --corpus    corpus/2026-11-last-30-days.jsonl \
  --intents   harness/intentional_changes.json \
  --output    reports/replay-v0.1.json
```

Expected stderr:

```
OK: wrote reports/replay-v0.1.json
```

Expected `reports/replay-v0.1.json` counts (reformatted):

```json
{
  "total": 12,
  "counts": {
    "unchanged_allow":        4,
    "unchanged_deny":         5,
    "flipped_allow_to_deny":  3,
    "flipped_deny_to_allow":  0,
    "obligations_changed":    0,
    "unexplained_changes":    0
  }
}
```

Walk the counts:

- `unchanged_allow: 4` — entries at 10k, 15k, 20k, 25k (all ≤ 25k, still allowed under candidate).
- `unchanged_deny: 5` — entries at 60k, 75k, 100k, 500k (above both thresholds) plus `unknown-action-read` (default-deny under both).
- `flipped_allow_to_deny: 3` — entries at 30k, 40k, 50k (above 25k, under 50k).
- `flipped_deny_to_allow: 0`.
- `unexplained_changes: 0` — every flip's amount lies inside `[25001, 50000]` per the intentional-changes manifest.

**Checkpoint.** You have an `OK` exit, a report with counts matching the above, and `unexplained_names` is empty.

---

## Step 8 — Introduce an unexplained flip — observe the BLOCK

Chapter 9 names the shipping criterion: any `flipped_deny_to_allow` not declared in the manifest, or any `flipped_allow_to_deny` beyond the declared window, must block the merge.

Introduce a regression: edit `bundles/candidate/policy.rego` and make a small, undeclared change. Change the allow rule's upper bound from `25000` to `25001`:

Open `bundles/candidate/policy.rego` and change:

```rego
    input.resource.attrs.amount <= 25000
```

to:

```rego
    input.resource.attrs.amount <= 25001
```

This nudges the boundary. Now re-run:

```bash
python3 harness/replay.py \
  --current   bundles/current/ \
  --candidate bundles/candidate/ \
  --corpus    corpus/2026-11-last-30-days.jsonl \
  --intents   harness/intentional_changes.json \
  --output    reports/replay-v0.2.json
```

The $25k entry is now `25000 <= 25001`, so it still allows under both — nothing flips there. The regression you need is a `flipped_deny_to_allow`. Revert the above change and introduce a real deny-to-allow regression instead: change the deny rule to only fire above `100000`:

Revert the first change, then change:

```rego
    input.resource.attrs.amount > 25000
```

to:

```rego
    input.resource.attrs.amount > 100000
```

Now entries at 30k, 40k, 50k, 60k, 75k all allow under the candidate (nothing between 25k and 100k is denied), and only 100k+ denies. Many flipped-allow-to-deny entries disappear (30k, 40k, 50k are back to allow under candidate — but the current bundle also allows them, so they are `unchanged_allow`) and entries at 60k and 75k become `flipped_deny_to_allow`.

Re-run:

```bash
python3 harness/replay.py \
  --current   bundles/current/ \
  --candidate bundles/candidate/ \
  --corpus    corpus/2026-11-last-30-days.jsonl \
  --intents   harness/intentional_changes.json \
  --output    reports/replay-v0.2.json
```

Expected stderr:

```
BLOCK: 2 unexplained change(s): ['large-transfer-60k', 'large-transfer-75k']
```

Exit code: `1`.

Look at `reports/replay-v0.2.json`:

```json
{
  "counts": {
    "unchanged_allow":         7,
    "unchanged_deny":          3,
    "flipped_allow_to_deny":   0,
    "flipped_deny_to_allow":   2,
    "obligations_changed":     0,
    "unexplained_changes":     2
  },
  "unexplained_names": ["large-transfer-60k", "large-transfer-75k"]
}
```

Chapter 9 "Shipping criterion": `flipped_deny_to_allow > 0` without a matching intent in the manifest blocks the merge. This is the test that catches "we accidentally widened".

**Checkpoint.** You observed BLOCK, exit code 1, and the specific entries that regressed named in the report. Revert the regression — change `100000` back to `25000` in `bundles/candidate/policy.rego`.

---

## Step 9 — Declare the deny-to-allow intent explicitly — observe the pass

Suppose, hypothetically, the risk committee *intended* to widen the threshold (e.g., for a specific compliance exemption). The PR author's job is to amend the intentional-changes manifest.

First, re-introduce the regression — change `> 25000` back to `> 100000`. Then add a second entry to `harness/intentional_changes.json`:

```json
{
  "changes": [
    {
      "rule_ref": "payments:transfer/threshold-tightened",
      "flip_direction": "allow_to_deny",
      "amount_window": [25001, 50000],
      "pr": "#4213",
      "risk_owner": "alice.rm@example.com",
      "note": "Risk committee ticket NFC-2026-11-14: tighten webauthn threshold to $25k."
    },
    {
      "rule_ref": "payments:transfer/compliance-exemption-window",
      "flip_direction": "deny_to_allow",
      "amount_window": [25001, 100000],
      "pr": "#4219",
      "risk_owner": "carol.sec@example.com",
      "note": "FinCEN interpretive guidance 2026-11-22 — temporary compliance exemption window; expires 2027-02-01."
    }
  ]
}
```

Re-run:

```bash
python3 harness/replay.py \
  --current   bundles/current/ \
  --candidate bundles/candidate/ \
  --corpus    corpus/2026-11-last-30-days.jsonl \
  --intents   harness/intentional_changes.json \
  --output    reports/replay-v0.3.json
```

Expected stderr:

```
OK: wrote reports/replay-v0.3.json
```

Exit code: `0`. The flips are now explained by the manifest; the `explained_by` field on each flipped entry points at the corresponding PR number.

Chapter 9 "Shipping criterion" again: flips are allowed *if and only if* the intent is declared with PR + risk-owner. The harness enforces this at exit time — the CI pipeline sees the exit code.

**Checkpoint.** Exit `0`; the report's entries for 60k and 75k carry `"explained_by": "#4219"`.

---

## Step 10 — Observe an obligation change (soft signal)

Chapter 9 names `obligations_changed` as a *soft* signal — investigate anything surprising, but it does not block on its own.

Edit `bundles/candidate/policy.rego` to add a second obligation on the allow branch:

```rego
        "obligations": [
            {"type": "audit_attribute", "name": "amount",  "value": input.resource.attrs.amount},
            {"type": "notify",          "channel": "slack://finance-trades", "level": "info"}
        ],
```

Re-run (first revert the deny-rule threshold to `> 25000` so you are not mixing two changes; keep the intentional-changes manifest with both entries from step 9 — the extra entry is harmless when there are no corresponding flips):

```bash
python3 harness/replay.py \
  --current   bundles/current/ \
  --candidate bundles/candidate/ \
  --corpus    corpus/2026-11-last-30-days.jsonl \
  --intents   harness/intentional_changes.json \
  --output    reports/replay-v0.4.json
```

Expected: exit `0`. Report's `counts.obligations_changed` is `> 0` (the allow entries now return a different obligation set), but `unexplained_changes` is `0`.

**Checkpoint.** You observed the soft signal fire without blocking, and `reports/replay-v0.4.json` names which entries changed obligations.

---

## Final checkpoint

You now have:

1. A **current and candidate Rego bundle** (`bundles/current/`, `bundles/candidate/`) that differ in one intentional policy change (threshold tightening).
2. A **replay corpus** (`corpus/2026-11-last-30-days.jsonl`) that exercises the change from both sides of the threshold.
3. A **replay harness** (`harness/replay.py`) that shells out to `opa eval`, categorises outcomes, cross-references the intentional-changes manifest, and enforces the chapter-9 shipping criterion at exit time.
4. An **intentional-changes manifest** (`harness/intentional_changes.json`) that declares every planned flip with a PR link and risk-owner, in the exact shape chapter 9 "Shipping criterion" names.
5. Four **replay reports** (`reports/replay-v0.1.json` … `reports/replay-v0.4.json`) documenting the sequence: baseline OK → regression BLOCK → intent-declared OK → obligation soft signal.

**What to do with the output.** The harness is a serviceable starting point for a real replay stage in CI. Two obvious upgrades for production — chapter 9 names both — are: (a) source the corpus from mod-308's decision logs after PII sanitisation, not from a hand-written JSONL; (b) run against the **signed, built** bundle (`opa build -b`) rather than the raw policy directory, since the signed bundle is the artifact that ships. Save `harness/replay.py` as the seed of your organisation's replay stage.

**Stretch (optional, not evaluated).**

- Add a **shadow-mode comparator** mode (`--shadow`): the harness takes a live request stream (one JSONL per line, read from stdin) and emits the per-request categorisation in real time. This is the chapter-9 "Shadow mode for cautious rollout" mechanic.
- Extend the harness to run against **three bundles** — current, candidate, and a rollback-target — and categorise flips into "candidate fixes rollback regression" vs "candidate introduces new regression." Useful when a prior rollout was partially reverted.
- Add **Cedar support**: a `--engine cedar` flag that shells out to `cedar authorize` instead of `opa eval`. Chapter 9 CI pipeline runs both engines; the replay harness should be engine-agnostic.
- Add a **flip-rate SLO**: fail the build if `flipped_allow_to_deny > N` even when explained, since large-scale explained flips still need an operational ramp. Chapter 9 "Shipping criterion" calls out this operational-mitigation requirement.
- Wire the exit code into a mock CI step (`echo "FAIL" if [ $? -ne 0 ]`). This is the chapter-9 "The PR cannot merge if any of these fail" line, turned into a shell script.
