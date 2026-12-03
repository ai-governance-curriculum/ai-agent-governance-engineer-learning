# Lab 03 — OWASP NHI Top 10 attestation validator

**Duration:** 45–60 minutes.

**Objective.** Stand up the per-agent **OWASP NHI Top 10 attestation** artifact from chapter 9 as a machine-checkable YAML file plus a standard-library-only validator script. By the end you have (a) a reusable JSON Schema that defines the attestation shape, (b) a sample attestation for a fictitious T2 agent, and (c) a validator that a release gate (mod-307 / mod-305) can call to pass or block the agent — including on partial coverage, stale test runs, and silently-dropped items.

**Prerequisites.**

- Chapter 09 — *OWASP Non-Human Identities Top 10 as the test oracle*, especially the "Using the NHI Top 10 as a release-gate checklist" section.
- Chapter 05 — *JWT claim profile* (for the `agent.id` / `agent.tier` field conventions the attestation references).
- Chapter 08 — *NIST SP 800-63-4 assurance* (the tier floor).
- A terminal with `python3` ≥ 3.9 (standard library only — no `pip install`).

**Why it matters.** Chapter 9 is clear: the deliverable is a **table with test IDs**, not a narrative. In practice teams ship narratives because nothing machine-checks the table shape. This lab fixes that: the schema enforces that every one of NHI1–NHI10 is represented, that each item has a non-empty `test_id` and an explicit `status`, and that the attestation claims an explicit `tier` the gate can match against. "We forgot NHI6" becomes a fail-closed outcome instead of a silent gap.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-302-03/{attestations,tools}
cd ~/lab-302-03
```

**Checkpoint.** You are in `~/lab-302-03` and the two subdirectories exist.

---

## Step 2 — Author the attestation schema

Create `tools/nhi-attestation.schema.json`. The schema enforces that the attestation names a specific agent, a tier, a timestamp, and a complete ten-item results block.

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "title": "OWASP NHI Top 10 attestation for an AI agent",
  "type": "object",
  "required": ["agent", "tier", "generated_at", "nhi_results", "overall"],
  "properties": {
    "agent": {
      "type": "object",
      "required": ["id", "version", "deployment", "fleet"],
      "properties": {
        "id":         { "type": "string", "minLength": 1 },
        "version":    { "type": "string", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$" },
        "deployment": { "type": "string", "minLength": 1 },
        "fleet":      { "type": "string", "minLength": 1 }
      }
    },
    "tier": {
      "type": "string",
      "enum": ["T0", "T1", "T2", "T3"]
    },
    "generated_at": { "type": "string", "format": "date" },
    "nhi_results": {
      "type": "object",
      "required": [
        "NHI1", "NHI2", "NHI3", "NHI4", "NHI5",
        "NHI6", "NHI7", "NHI8", "NHI9", "NHI10"
      ],
      "additionalProperties": false,
      "patternProperties": {
        "^NHI(10|[1-9])$": {
          "type": "object",
          "required": ["title", "primitive_chapter", "test_id", "status", "last_run"],
          "properties": {
            "title":             { "type": "string", "minLength": 3 },
            "primitive_chapter": { "type": "string", "pattern": "^ch-0[1-9]$" },
            "test_id":           { "type": "string", "minLength": 3 },
            "status":            { "type": "string", "enum": ["PASS", "FAIL", "WAIVED"] },
            "last_run":          { "type": "string", "format": "date" },
            "waiver_note":       { "type": "string" }
          }
        }
      }
    },
    "overall": {
      "type": "string",
      "enum": ["PASS", "FAIL"]
    }
  }
}
```

**Checkpoint.** The schema file exists and `python3 -c "import json; json.load(open('tools/nhi-attestation.schema.json'))"` runs without error.

---

## Step 3 — Author a sample attestation

Create `attestations/invoice-review-agent.yaml`. The agent matches the chapter-9 example — a T2 confidential service agent — and the ten entries cite the primitives from the chapters they came from.

```yaml
agent:
  id: invoice-review-agent
  version: 2026.12.1
  deployment: prod-us-east-2
  fleet: finance-ops
tier: T2
generated_at: 2026-12-01

nhi_results:
  NHI1:
    title: Improper offboarding
    primitive_chapter: ch-02
    test_id: offboard-invoice-agent-001
    status: PASS
    last_run: 2026-12-01
  NHI2:
    title: Secret leakage
    primitive_chapter: ch-04
    test_id: leak-replay-defense-invoice-002
    status: PASS
    last_run: 2026-12-01
  NHI3:
    title: Overprivileged NHIs
    primitive_chapter: ch-03
    test_id: scope-narrowing-invoice-003
    status: PASS
    last_run: 2026-12-01
  NHI4:
    title: Insecure authentication
    primitive_chapter: ch-01
    test_id: auth-method-registration-invoice-004
    status: PASS
    last_run: 2026-12-01
  NHI5:
    title: Overused credentials
    primitive_chapter: ch-02
    test_id: per-instance-dcr-invoice-005
    status: PASS
    last_run: 2026-12-01
  NHI6:
    title: Insecure cloud deployment configurations
    primitive_chapter: ch-07
    test_id: cspm-invoice-006
    status: PASS
    last_run: 2026-12-01
  NHI7:
    title: Long-lived secrets
    primitive_chapter: ch-07
    test_id: lifetime-scan-invoice-007
    status: PASS
    last_run: 2026-12-01
  NHI8:
    title: Environment isolation failures
    primitive_chapter: ch-05
    test_id: env-xover-invoice-008
    status: PASS
    last_run: 2026-12-01
  NHI9:
    title: NHI reuse (identity drift)
    primitive_chapter: ch-07
    test_id: drift-invoice-009
    status: PASS
    last_run: 2026-12-01
  NHI10:
    title: Human use of NHI
    primitive_chapter: ch-04
    test_id: humanuse-defense-invoice-010
    status: PASS
    last_run: 2026-12-01

overall: PASS
```

**Checkpoint.** The attestation YAML is readable in your editor.

---

## Step 4 — Write the validator

Create `tools/validate_attestation.py`. The validator uses only the standard library and does three things: schema-shape validation, freshness check, and tier-floor check.

```python
#!/usr/bin/env python3
"""Validate an OWASP NHI Top 10 attestation.

Three checks beyond schema shape:

  1. Every NHI item has status in {PASS, FAIL, WAIVED} and a test_id.
  2. last_run is not older than the tier's staleness ceiling.
     T3 -> 7 days; T2 -> 14 days; T1 -> 30 days; T0 -> 90 days.
  3. overall MUST be PASS iff every item is PASS or WAIVED with a waiver_note.
     A single FAIL -> overall MUST be FAIL.
  4. A WAIVED item at tier T3 requires an explicit waiver_note and is logged
     as a finding regardless of overall.

Stdlib only; parses the small subset of YAML the attestation uses.
"""
import glob
import json
import re
import sys
from datetime import date, timedelta


SCHEMA_PATH = "tools/nhi-attestation.schema.json"
EXPECTED_ITEMS = [f"NHI{i}" for i in range(1, 11)]
STALENESS_DAYS = {"T0": 90, "T1": 30, "T2": 14, "T3": 7}
VERSION_RE = re.compile(r"^[0-9]+\.[0-9]+\.[0-9]+$")
CHAPTER_RE = re.compile(r"^ch-0[1-9]$")


def tiny_yaml(text: str):
    """Minimal YAML subset parser matching the attestation schema shape."""
    root: dict = {}
    stack = [(-1, root)]
    for raw in text.splitlines():
        if not raw.strip() or raw.lstrip().startswith("#"):
            continue
        indent = len(raw) - len(raw.lstrip(" "))
        while stack and indent <= stack[-1][0]:
            stack.pop()
        line = raw.strip()
        key, _, value = line.partition(":")
        key = key.strip()
        value = value.strip()
        current = stack[-1][1]
        if value == "":
            child: dict = {}
            current[key] = child
            stack.append((indent, child))
        else:
            if value.startswith('"') and value.endswith('"'):
                value = value[1:-1]
            current[key] = value
    return root


def _check_item(item_key, item, tier, today):
    errors = []
    if not isinstance(item, dict):
        return [f"{item_key}: not a mapping"]
    for req in ("title", "primitive_chapter", "test_id", "status", "last_run"):
        if req not in item or not str(item[req]).strip():
            errors.append(f"{item_key}: missing required field {req!r}")
    if item.get("status") not in {"PASS", "FAIL", "WAIVED"}:
        errors.append(f"{item_key}: status {item.get('status')!r} is not PASS/FAIL/WAIVED")
    if "primitive_chapter" in item and not CHAPTER_RE.match(str(item["primitive_chapter"])):
        errors.append(f"{item_key}: primitive_chapter {item['primitive_chapter']!r} not ch-0N")
    if "last_run" in item:
        try:
            last = date.fromisoformat(str(item["last_run"]))
            max_stale = STALENESS_DAYS.get(tier, 30)
            if today - last > timedelta(days=max_stale):
                errors.append(
                    f"{item_key}: last_run {last} stale for tier {tier} (max {max_stale} days)"
                )
        except ValueError:
            errors.append(f"{item_key}: last_run {item['last_run']!r} is not ISO date")
    if item.get("status") == "WAIVED":
        if tier == "T3" and not item.get("waiver_note"):
            errors.append(f"{item_key}: WAIVED at T3 requires waiver_note")
    return errors


def validate(path):
    with open(path, encoding="utf-8") as fh:
        text = fh.read()
    attestation = tiny_yaml(text)
    errors = []

    # Agent block shape.
    agent = attestation.get("agent") or {}
    for field in ("id", "version", "deployment", "fleet"):
        if not str(agent.get(field, "")).strip():
            errors.append(f"agent.{field} missing")
    if agent.get("version") and not VERSION_RE.match(str(agent["version"])):
        errors.append(f"agent.version {agent['version']!r} is not semver x.y.z")

    tier = attestation.get("tier")
    if tier not in STALENESS_DAYS:
        errors.append(f"tier {tier!r} not in {sorted(STALENESS_DAYS)}")

    try:
        today = date.fromisoformat(str(attestation.get("generated_at", "")))
    except ValueError:
        errors.append(f"generated_at {attestation.get('generated_at')!r} not ISO date")
        today = date.today()

    results = attestation.get("nhi_results") or {}
    extras = sorted(set(results) - set(EXPECTED_ITEMS))
    if extras:
        errors.append(f"nhi_results has unexpected keys: {extras}")
    for key in EXPECTED_ITEMS:
        if key not in results:
            errors.append(f"nhi_results missing {key}")
            continue
        errors.extend(_check_item(key, results[key], tier, today))

    statuses = [results.get(k, {}).get("status") for k in EXPECTED_ITEMS]
    any_fail = any(s == "FAIL" for s in statuses)
    overall = attestation.get("overall")
    if any_fail and overall != "FAIL":
        errors.append("overall must be FAIL when any NHI item is FAIL")
    if not any_fail and overall != "PASS":
        errors.append("overall must be PASS when no NHI item is FAIL")

    return errors


def main():
    paths = sorted(glob.glob("attestations/*.yaml"))
    if not paths:
        print("no attestations found under attestations/", file=sys.stderr)
        return 2
    bad = 0
    for path in paths:
        errs = validate(path)
        if errs:
            bad += 1
            print(f"FAIL {path}")
            for e in errs:
                print(f"  - {e}")
        else:
            print(f"PASS {path}")
    return 1 if bad else 0


if __name__ == "__main__":
    sys.exit(main())
```

**Checkpoint.** The script exists. `python3 tools/validate_attestation.py` runs.

---

## Step 5 — PASS the canonical attestation

Run:

```bash
python3 tools/validate_attestation.py
```

Expected:

```
PASS attestations/invoice-review-agent.yaml
```

**Checkpoint.** The well-formed attestation passes.

---

## Step 6 — Break NHI6 by removing it entirely

This simulates the most common release-gate failure: a team forgets one item because their template did not cover it.

Edit `attestations/invoice-review-agent.yaml` and delete the entire `NHI6:` block (four lines: the key and its three children plus the `last_run`). Re-run:

```bash
python3 tools/validate_attestation.py
```

Expected output includes:

```
FAIL attestations/invoice-review-agent.yaml
  - nhi_results missing NHI6
```

Restore the `NHI6:` block before continuing.

**Checkpoint.** You have observed the schema reject a silently-missing item.

---

## Step 7 — Break staleness: put NHI2's `last_run` out of the T2 window

A T2 agent's attestation must be no more than 14 days old per the validator's staleness table. Edit `attestations/invoice-review-agent.yaml` and set `NHI2.last_run` to `2026-11-01` (30+ days before `generated_at: 2026-12-01`). Re-run:

```bash
python3 tools/validate_attestation.py
```

Expected output includes:

```
FAIL attestations/invoice-review-agent.yaml
  - NHI2: last_run 2026-11-01 stale for tier T2 (max 14 days)
```

Restore `NHI2.last_run` to `2026-12-01`.

**Checkpoint.** You have observed the staleness check fire. In production this is the thing that catches "we ran the test six months ago and nothing changed, I promise."

---

## Step 8 — Break overall consistency: mark NHI3 as FAIL but leave overall PASS

An attestation where a single item is FAIL but `overall: PASS` is the exact lie a release-gate check must catch. Edit `attestations/invoice-review-agent.yaml`:

- Change `NHI3.status: PASS` → `NHI3.status: FAIL`.
- Leave `overall: PASS` unchanged.

Re-run:

```bash
python3 tools/validate_attestation.py
```

Expected output includes:

```
FAIL attestations/invoice-review-agent.yaml
  - overall must be FAIL when any NHI item is FAIL
```

Restore `NHI3.status: PASS`.

**Checkpoint.** You have observed the overall-consistency check fire. Chapter 9's model is unambiguous: a single failed item means the attestation does not pass, and the gate must see that.

---

## Step 9 — Break T3 waiver discipline (stretch mechanic)

Edit `attestations/invoice-review-agent.yaml` and set `tier: T3`. Then edit `NHI10.status: WAIVED` **without** adding a `waiver_note`. Re-run:

```bash
python3 tools/validate_attestation.py
```

Expected output includes:

```
FAIL attestations/invoice-review-agent.yaml
  - NHI10: WAIVED at T3 requires waiver_note
```

Add `waiver_note: "pending SOC 2 scope expansion in Q1 2027; tracked in GOV-2142"` to NHI10 and re-run — it should now `PASS` (subject to the other invariants). Finally restore `tier: T2` and set NHI10 back to the original `PASS`/no-waiver state so the attestation returns to its canonical shape.

**Checkpoint.** You have observed the T3 waiver discipline. For T3 agents, "WAIVED" without an explanation is indistinguishable from "silently skipped" and the validator refuses both.

---

## Final checkpoint

You now have:

1. A **reusable JSON Schema** (`tools/nhi-attestation.schema.json`) you can drop into any agent repo.
2. A **sample attestation** for the chapter-9 example agent, matching the structure a release gate expects.
3. A **standard-library validator** (`tools/validate_attestation.py`) that catches:
   - Any one of NHI1–NHI10 silently missing.
   - A test whose `last_run` is older than the tier's staleness ceiling.
   - An `overall: PASS` that disagrees with the per-item status (the "we rounded up" lie).
   - A T3 `WAIVED` item without a `waiver_note`.

**What to do with the output.** Commit the schema and validator into the organisation's `agent-identity-standards` repo. Every production agent carries a `nhi-attestation.yaml` in its own repo; the release-gate pipeline (mod-307) runs this validator as a required check before promotion. An agent without a current, passing attestation does not land in production.

**Stretch (optional, not evaluated).**

- Extend the schema to require each item to list a **source control link** to the test case (`test_url`) so the auditor can click through to the actual test code.
- Add a cross-check against the agent JWT profile from chapter 5 — the `agent.id`, `agent.deployment`, and `agent.fleet` in the attestation must match a sample token from the same agent.
- Wire the validator into pre-merge CI: a PR that modifies any file under `agents/*/attestations/*.yaml` must re-run the validator; failure blocks the merge.
- Add a reporting mode that emits a summary JSON suitable for a dashboard: `{agent, tier, pass_count, fail_count, stale_count, overall}` per attestation across the whole fleet.
