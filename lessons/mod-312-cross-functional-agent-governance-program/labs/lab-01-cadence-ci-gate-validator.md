# Lab 01 — Cadence CI gate: turning cadence silence into a build failure

**Duration:** 45–60 minutes.

**Objective.** Build the chapter-2 cadence CI gate as a mechanical validator. By the end you have (a) a JSON Schema encoding the uniform cadence specification (fire rule, grace window, owner, input/output artefacts, CI gate), (b) a Python validator that walks a canned cadence ledger and applies the three chapter-2 silent-drift rules — overdue cadence, missing signed artefact, drift-without-ticket — plus the grace-window sanity check, and (c) a canned ledger whose deliberate omissions exercise every rule. The lab builds the reflex that pauses at every cadence fire and asks "did this cadence produce the signed artefact the gate expects?" before `last_fire` is advanced.

**Prerequisites.**

- [Chapter 1 — Scope, the agent-governance programme record, and the council boundary](../01-scope-and-the-program-record.md) — the programme-record envelope, the seven cadences, the ninety-day refresh.
- [Chapter 2 — The programme charter and the six operating cadences](../02-program-charter-and-cadences.md) — the uniform cadence specification, the three silent-drift failure modes, the CI gate section, the cadence-drift escalation path.
- A terminal with `python3` (≥ 3.10) and `jq` (≥ 1.6). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-01 asks you to author the programme record for the Billing Assist fleet, including all seven cadences and a `verify/validate.py` script. The muscle this lab builds is narrower and lives *inside* that exercise: the mechanical check that pauses at every cadence and refuses to accept a fire that did not produce a signed output artefact. Without the drill, the author writes the cadences by hand and the "no-items-this-cycle" silent skip, the "we signed verbally" bypass, and the "we flagged drift but have no ticket" condition slip through — exactly the three failure modes chapter 2 names in its CI-gate section. A validator is mechanical where judgement-under-pressure is not.

**Scope note.** The ledger in this lab is synthetic — cadence names and specifications are shaped from chapter 2's templates but every artefact pointer, signature `kid`, and date is a placeholder. You are not running the real programme record here — you are building the mechanical gate before you do. No live cadence fires are observed; no handoff receipts are consumed; the `output_artefacts` are stub inputs the validator reads structurally.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-312-01/{cadences,schema,validator,notes}
cd ~/lab-312-01
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-312-01` with the four subdirectories created.

---

## Step 2 — Save the cadence-entry JSON Schema

Save `schema/cadence-entry.schema.json`. Encode the uniform cadence specification from chapter 2 plus the two operational fields the CI gate reads (`last_fire` and the ledger's `output_artefacts_observed` block). The schema is deliberately conservative — missing required fields fail the validator in step 4.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "aicg.pgm/cadence-entry/1",
  "title": "Programme-record cadence entry (mod-312 chapter 2)",
  "type": "object",
  "required": [
    "name",
    "purpose",
    "frequency",
    "fire_rule",
    "grace_window",
    "owner_role",
    "input_artefacts",
    "output_artefacts",
    "ci_gate",
    "last_fire",
    "output_artefacts_observed"
  ],
  "properties": {
    "name": {
      "type": "string",
      "enum": [
        "intake",
        "certification_gate",
        "registry_maintenance_reconciliation",
        "tier_review",
        "incident_review",
        "release_assurance_handoff",
        "council_briefing"
      ]
    },
    "purpose": {"type": "string", "minLength": 1},
    "frequency": {
      "type": "string",
      "enum": [
        "weekly",
        "bi-weekly",
        "monthly",
        "quarterly",
        "per_release",
        "weekly_plus_on_trigger"
      ]
    },
    "fire_rule": {"type": "string", "minLength": 1},
    "grace_window": {"type": "string", "pattern": "^P[0-9]+D$"},
    "owner_role": {"type": "string", "minLength": 1},
    "input_artefacts": {"type": "array", "items": {"type": "object"}},
    "output_artefacts": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["type", "signed_by"],
        "properties": {
          "type": {"type": "string"},
          "signed_by": {"type": "string"},
          "destination": {"type": "string"}
        }
      }
    },
    "ci_gate": {
      "type": "object",
      "required": ["overdue_rule", "missing_artefact_rule"],
      "properties": {
        "overdue_rule": {"type": "string"},
        "missing_artefact_rule": {"type": "string"}
      }
    },
    "last_fire": {"type": "string", "format": "date"},
    "output_artefacts_observed": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["type", "signed", "ticket_refs"],
        "properties": {
          "type": {"type": "string"},
          "signed": {"type": "boolean"},
          "signed_by": {"type": "string"},
          "ticket_refs": {"type": "array", "items": {"type": "string"}},
          "drift_flagged": {"type": "boolean"}
        }
      }
    }
  }
}
```

Sanity-check the schema parses:

```bash
python3 -c "import json; json.load(open('schema/cadence-entry.schema.json')); print('schema parses')"
```

Expected:

```
schema parses
```

**Checkpoint.** `schema/cadence-entry.schema.json` encodes the uniform cadence specification plus the two operational fields the CI gate reads.

---

## Step 3 — Save the canned cadence ledger

Save `cadences/ledger.yaml`. Each entry carries a chapter-2 cadence specification with a deliberately planted CI-gate defect (or a clean state for the baseline row). The validator in step 4 must flag each defect.

```yaml
# Canned cadence ledger for the chapter-2 CI-gate drill.
# Entries A–F carry deliberately planted silent-drift defects.
# Entry Z is a clean cadence and should PASS every gate.
# See notes/what-the-gate-caught.md for the expected catch list.
record_id: pgm-lab-312-01
scope: "agent-fleet:billing-assist-eu"
now: "2026-12-15"            # treat as the CI-job wall clock
cadences:

  # Entry Z — clean certification_gate. PASS.
  - name: certification_gate
    purpose: >
      Evaluate every candidate agent against the mod-305 certification
      bundle before it is production-ready.
    frequency: bi-weekly
    fire_rule: >
      Every other Thursday 14:00 local. Out-of-cycle on serious-incident
      certificate-impacting findings.
    grace_window: "P7D"
    owner_role: ai-agent-governance-engineer
    input_artefacts:
      - { type: certification-bundle, source_module: mod-305 }
    output_artefacts:
      - { type: certification-decision, signed_by: ai-agent-governance-engineer, destination: lifecycle-registry }
    ci_gate:
      overdue_rule: "No bi-weekly fire completed for 21 days fails build."
      missing_artefact_rule: "A readiness checklist without a matching certification decision fails build."
    last_fire: "2026-12-04"
    output_artefacts_observed:
      - type: certification-decision
        signed: true
        signed_by: ai-agent-governance-engineer
        ticket_refs: []
        drift_flagged: false

  # Entry A — intake cadence overdue > 10 days. CI gate must reject.
  - name: intake
    purpose: "Admit new agents / tools / MCP servers / data sources."
    frequency: weekly
    fire_rule: "Every Monday 10:00 local plus on backlog > 10."
    grace_window: "P3D"
    owner_role: ai-governance-analyst
    input_artefacts:
      - { type: intake-form, source_module: mod-305 }
    output_artefacts:
      - { type: registered-intake-record, signed_by: ai-governance-analyst, destination: lifecycle-registry }
    ci_gate:
      overdue_rule: "intake cadence overdue > 10 days fails build."
      missing_artefact_rule: "No signed registered-intake-record for any Monday fails build."
    last_fire: "2026-12-01"                   # 14 days before 'now' — overdue
    output_artefacts_observed:
      - type: registered-intake-record
        signed: true
        signed_by: ai-governance-analyst
        ticket_refs: []
        drift_flagged: false

  # Entry B — registry reconciliation fired but produced NO signed artefact.
  - name: registry_maintenance_reconciliation
    purpose: >
      Reconcile the lifecycle registry against live platform state.
    frequency: weekly
    fire_rule: "Every Friday 09:00."
    grace_window: "P3D"
    owner_role: ai-governance-analyst
    input_artefacts:
      - { type: lifecycle-registry-export, source_module: mod-305 }
    output_artefacts:
      - { type: reconciliation-receipt, signed_by: ai-governance-analyst, destination: governance-repo }
    ci_gate:
      overdue_rule: "No Friday reconciliation for 10 days fails build."
      missing_artefact_rule: "A drift flagged without a matching ticket fails build."
    last_fire: "2026-12-12"
    output_artefacts_observed:
      - type: reconciliation-receipt
        signed: false                         # <-- defect: verbal-sign-and-record-later
        ticket_refs: []
        drift_flagged: false

  # Entry C — reconciliation fired, drift flagged, NO ticket opened.
  - name: registry_maintenance_reconciliation
    purpose: "Second scoped reconciliation — US fleet."
    frequency: weekly
    fire_rule: "Every Friday 09:00."
    grace_window: "P3D"
    owner_role: ai-governance-analyst
    input_artefacts:
      - { type: lifecycle-registry-export, source_module: mod-305 }
    output_artefacts:
      - { type: reconciliation-receipt, signed_by: ai-governance-analyst, destination: governance-repo }
      - { type: drift-ticket, signed_by: ai-governance-analyst, destination: engineering-backlog }
    ci_gate:
      overdue_rule: "No Friday reconciliation for 10 days fails build."
      missing_artefact_rule: "A drift flagged without a matching ticket fails build."
    last_fire: "2026-12-12"
    output_artefacts_observed:
      - type: reconciliation-receipt
        signed: true
        signed_by: ai-governance-analyst
        ticket_refs: []
        drift_flagged: true                   # drift surfaced
      - type: drift-ticket
        signed: false                         # <-- defect: drift flagged without a matching ticket
        ticket_refs: []
        drift_flagged: false

  # Entry D — intake fired on an empty week with "no-items-this-cycle"
  # advanced silently (no artefact at all).
  - name: intake
    purpose: "Empty-week intake."
    frequency: weekly
    fire_rule: "Every Monday 10:00 local."
    grace_window: "P3D"
    owner_role: ai-governance-analyst
    input_artefacts:
      - { type: intake-form, source_module: mod-305 }
    output_artefacts:
      - { type: registered-intake-record, signed_by: ai-governance-analyst, destination: lifecycle-registry }
    ci_gate:
      overdue_rule: "intake cadence overdue > 10 days fails build."
      missing_artefact_rule: "No signed registered-intake-record for any Monday fails build."
    last_fire: "2026-12-08"
    output_artefacts_observed: []              # <-- defect: silent skip; chapter 2 requires a signed no-items-this-cycle artefact

  # Entry E — grace_window equal to frequency (effectively skippable).
  - name: incident_review
    purpose: "Weekly incident review."
    frequency: weekly_plus_on_trigger
    fire_rule: "Every Wednesday 15:00 plus on-trigger."
    grace_window: "P7D"                       # <-- defect: grace window == frequency
    owner_role: ai-agent-governance-engineer
    input_artefacts:
      - { type: incident-record, source_module: mod-309 }
    output_artefacts:
      - { type: incident-review-record, signed_by: ai-agent-governance-engineer, destination: governance-repo }
    ci_gate:
      overdue_rule: "Weekly review not completed within 10 days fails build."
      missing_artefact_rule: "Serious-incident classification without a regulator-package projection fails build."
    last_fire: "2026-12-10"
    output_artefacts_observed:
      - type: incident-review-record
        signed: true
        signed_by: ai-agent-governance-engineer
        ticket_refs: []
        drift_flagged: false

  # Entry F — tier_review overdue beyond the 14-day grace at quarter-start.
  - name: tier_review
    purpose: "Quarterly tier review across the fleet."
    frequency: quarterly
    fire_rule: "First week of each calendar quarter plus on-trigger."
    grace_window: "P14D"
    owner_role: ai-agent-governance-engineer
    input_artefacts:
      - { type: tier-record, source_module: mod-307 }
    output_artefacts:
      - { type: tier-review-report, signed_by: ai-agent-governance-engineer, destination: governance-repo }
    ci_gate:
      overdue_rule: "Tier review not completed within 7 days of quarter-start fails build."
      missing_artefact_rule: "Tier change on any agent without a council decision item fails build."
    last_fire: "2026-07-05"                   # last fire was two quarters ago — overdue
    output_artefacts_observed:
      - type: tier-review-report
        signed: true
        signed_by: ai-agent-governance-engineer
        ticket_refs: []
        drift_flagged: false
```

Sanity-check the ledger parses:

```bash
python3 -c "import yaml, json; \
  d = yaml.safe_load(open('cadences/ledger.yaml')); \
  print(json.dumps({'record_id': d['record_id'], \
                    'cadences': [c['name'] for c in d['cadences']]}, indent=2))"
```

Expected:

```json
{
  "record_id": "pgm-lab-312-01",
  "cadences": [
    "certification_gate",
    "intake",
    "registry_maintenance_reconciliation",
    "registry_maintenance_reconciliation",
    "intake",
    "incident_review",
    "tier_review"
  ]
}
```

**Checkpoint.** `cadences/ledger.yaml` carries seven cadence entries — one clean baseline (Z) and six with deliberately planted CI-gate defects (A overdue, B unsigned artefact, C drift-without-ticket, D silent skip, E grace equals frequency, F overdue quarterly). The validator in the next step catches each.

---

## Step 4 — Write the validator

Save `validator/gate.py`. The validator runs the cadence-entry envelope check against the JSON Schema plus the chapter-2 coupling rules the schema alone cannot express:

- **Overdue rule.** `now - last_fire > frequency_days + grace_days` fails.
- **Missing-artefact rule.** Every `output_artefacts` entry must appear in `output_artefacts_observed` with `signed == true`. Empty observed list is "silent skip" (fails).
- **Drift-without-ticket rule.** Any observed artefact with `drift_flagged == true` and `signed == false` fails (flagged drift must be ticketed to be actionable).
- **Grace-window sanity.** `grace_window` must be strictly smaller than `frequency` — "A weekly cadence with a 7-day grace window is effectively skippable."

The validator emits one violation per rule triggered per cadence entry. The ledger passes only when every entry passes.

```python
#!/usr/bin/env python3
"""Chapter-2 CI gate for programme-record cadences.

Reads cadences/ledger.yaml and schema/cadence-entry.schema.json. Applies
the envelope schema plus the chapter-2 coupling rules the schema alone
cannot express. Writes validator/violations.json with one entry per rule
triggered per cadence entry.
"""
import datetime as dt
import json
import sys
from pathlib import Path

try:
    import yaml  # type: ignore
except ImportError:
    sys.stderr.write(
        "PyYAML not available in this environment. Install it with your "
        "preferred package manager or convert ledger.yaml to JSON.\n"
    )
    yaml = None

HERE = Path(__file__).resolve().parent.parent
LEDGER = HERE / "cadences" / "ledger.yaml"
SCHEMA = HERE / "schema" / "cadence-entry.schema.json"
OUT = HERE / "validator" / "violations.json"

# Chapter-2 frequency → nominal days used by the overdue check and the
# grace-window sanity check. weekly_plus_on_trigger shares the weekly
# calendar floor.
FREQUENCY_DAYS = {
    "weekly": 7,
    "weekly_plus_on_trigger": 7,
    "bi-weekly": 14,
    "monthly": 30,
    "quarterly": 90,
    "per_release": None,   # release-coupled; overdue checked differently
}


def load_yaml(path):
    text = path.read_text()
    if yaml:
        return yaml.safe_load(text)
    return json.loads(text)


def iso_days(duration):
    # Only P<N>D is accepted by the schema.
    return int(duration.removeprefix("P").removesuffix("D"))


def check_schema_minimum(entry, schema):
    missing = [f for f in schema["required"] if f not in entry]
    violations = [
        {"kind": "missing-required-field", "field": f} for f in missing
    ]
    for field in ("name", "frequency"):
        enum = schema["properties"][field].get("enum", [])
        if field in entry and enum and entry[field] not in enum:
            violations.append({
                "kind": "enum-violation",
                "field": field,
                "value": entry[field],
                "allowed": enum,
            })
    return violations


def check_coupling_rules(entry, now):
    violations = []
    freq = entry.get("frequency")
    freq_days = FREQUENCY_DAYS.get(freq)
    grace = entry.get("grace_window")
    grace_days = iso_days(grace) if grace else None

    # Rule 1 — overdue
    if freq_days is not None and grace_days is not None and entry.get("last_fire"):
        last = dt.date.fromisoformat(entry["last_fire"])
        age = (now - last).days
        if age > freq_days + grace_days:
            violations.append({
                "kind": "cadence-overdue",
                "age_days": age,
                "cap_days": freq_days + grace_days,
                "rule": "chapter-2 CI gate: (frequency + grace_window) exceeded",
            })

    # Rule 2 — missing signed artefact / silent skip
    expected = entry.get("output_artefacts") or []
    observed = entry.get("output_artefacts_observed") or []
    if expected and not observed:
        violations.append({
            "kind": "silent-skip",
            "rule": "chapter-2 CI gate: fire with no output artefact (requires signed no-items-this-cycle)",
        })
    else:
        for art in expected:
            art_type = art.get("type")
            match = next(
                (o for o in observed if o.get("type") == art_type),
                None,
            )
            if match is None:
                violations.append({
                    "kind": "missing-output-artefact",
                    "expected_type": art_type,
                    "rule": "chapter-2 CI gate: cadence fired without producing the required signed output",
                })
            elif not match.get("signed"):
                violations.append({
                    "kind": "unsigned-output-artefact",
                    "artefact_type": art_type,
                    "rule": "chapter-2 CI gate: verbal sign-and-record-later is not a programme artefact",
                })

    # Rule 3 — drift flagged without ticket
    for i, obs in enumerate(observed):
        if obs.get("drift_flagged") and not obs.get("ticket_refs"):
            # The drift-ticket artefact itself, if listed, must be signed too.
            is_the_ticket = obs.get("type") == "drift-ticket"
            if not is_the_ticket:
                violations.append({
                    "kind": "drift-without-ticket",
                    "observed_index": i,
                    "rule": "chapter-2 CI gate: flagged drift without a matching ticket is unactionable",
                })
        if obs.get("type") == "drift-ticket" and not obs.get("signed"):
            violations.append({
                "kind": "drift-ticket-unsigned",
                "observed_index": i,
                "rule": "chapter-2 CI gate: drift ticket must be signed to count",
            })

    # Rule 4 — grace-window sanity (grace < frequency)
    if freq_days is not None and grace_days is not None and grace_days >= freq_days:
        violations.append({
            "kind": "grace-window-not-smaller-than-frequency",
            "grace_days": grace_days,
            "frequency_days": freq_days,
            "rule": "chapter-2 anti-pattern: 'Grace windows that match the cadence frequency' — effectively skippable",
        })

    return violations


def main():
    ledger = load_yaml(LEDGER)
    schema = json.loads(SCHEMA.read_text())
    now = dt.date.fromisoformat(ledger["now"])
    report = []
    for idx, entry in enumerate(ledger["cadences"]):
        violations = check_schema_minimum(entry, schema)
        violations.extend(check_coupling_rules(entry, now))
        report.append({
            "index": idx,
            "name": entry.get("name", "<missing name>"),
            "pass": not violations,
            "violations": violations,
        })
    OUT.write_text(json.dumps({"cadences": report}, indent=2))
    total = len(report)
    passing = sum(1 for r in report if r["pass"])
    print(f"violations report → {OUT}")
    print(f"cadences total : {total}")
    print(f"cadences pass  : {passing}")
    print(f"cadences fail  : {total - passing}")
    sys.exit(0 if passing == total else 1)


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 validator/gate.py; echo "exit: $?"
```

Expected (the ordering of violations within an entry may vary; the pass/fail counts are deterministic):

```
violations report → .../validator/violations.json
cadences total : 7
cadences pass  : 1
cadences fail  : 6
exit: 1
```

Inspect which rule each defective entry triggered:

```bash
jq '.cadences | map({index, name, pass, kinds: [.violations[].kind]})' validator/violations.json
```

Expected shape:

```json
[
  {"index": 0, "name": "certification_gate",                 "pass": true,  "kinds": []},
  {"index": 1, "name": "intake",                             "pass": false, "kinds": ["cadence-overdue"]},
  {"index": 2, "name": "registry_maintenance_reconciliation","pass": false, "kinds": ["unsigned-output-artefact"]},
  {"index": 3, "name": "registry_maintenance_reconciliation","pass": false, "kinds": ["drift-without-ticket","drift-ticket-unsigned"]},
  {"index": 4, "name": "intake",                             "pass": false, "kinds": ["silent-skip"]},
  {"index": 5, "name": "incident_review",                    "pass": false, "kinds": ["grace-window-not-smaller-than-frequency"]},
  {"index": 6, "name": "tier_review",                        "pass": false, "kinds": ["cadence-overdue"]}
]
```

**Checkpoint.** Six of the seven entries failed the gate — one for each of the chapter-2 silent-drift conditions (overdue cadence, unsigned output, drift-without-ticket, silent skip, grace-equals-frequency, overdue quarterly). The clean entry passed. The exit code is non-zero so a CI job wiring this validator as a build step would block the merge.

---

## Step 5 — Fix one defect and re-run

Pick one defective entry and apply the chapter-2 remediation to prove the gate accepts the fix. The simplest is entry D (`intake` silent skip): replace the empty `output_artefacts_observed` list with a signed `no-items-this-cycle` artefact.

Open `cadences/ledger.yaml` and edit entry D's `output_artefacts_observed: []` to:

```yaml
    output_artefacts_observed:
      - type: registered-intake-record
        signed: true
        signed_by: ai-governance-analyst
        ticket_refs: []
        drift_flagged: false
```

(In the real programme, the signed receipt would be a `no-items-this-cycle` stub — the point is that an artefact exists and is signed; chapter 2 refuses `last_fire` advancing without one.)

Re-run the validator:

```bash
python3 validator/gate.py; echo "exit: $?"
```

Expected:

```
violations report → .../validator/violations.json
cadences total : 7
cadences pass  : 2
cadences fail  : 5
exit: 1
```

Entry D now passes; the five remaining defects (A, B, C, E, F) continue to fail. The exit code remains non-zero because the ledger is not yet clean.

**Checkpoint.** You confirmed the gate is bi-directional: it rejects silent skips **and** accepts the remediation the moment a signed artefact exists. The validator is a mechanical gate, not a judgement call.

---

## Step 6 — Write the "what the gate caught" note

A short artefact that pins the chapter-2 discipline for future-you. Save `notes/what-the-gate-caught.md`:

```markdown
# What the gate caught — chapter-2 CI rules in one page

The canned seven-entry ledger exercised six of the chapter-2 cadence
silent-drift conditions; the gate caught each one mechanically.

1. **Overdue cadence (entries A, F).** `now - last_fire` exceeded the
   `frequency + grace_window` sum. Chapter 2's `overdue_rule` on every
   cadence is specifically the "release pressure" relief valve the
   programme must not quietly use.

2. **Unsigned output artefact / "we signed verbally" (entry B).**
   Chapter 2's "A verbal decision is not a programme artefact" is the
   exact rule: a cadence that fires and does not produce its signed
   output is a cadence that did not happen for programme purposes.

3. **Drift flagged without a ticket (entry C).** Chapter 2's
   "flagged drift without a ticket is unactionable" names this
   directly. The reconciliation receipt may be signed, but the drift
   observation must land on the engineering backlog with a ticket to
   be an actionable programme event.

4. **Silent skip / "no items this cycle" (entry D).** Chapter 2
   refuses the Monday skip even when the backlog is empty — the fire
   must produce a signed "no-items-this-cycle" artefact so the
   `last_fire` advance is itself auditable. Silent skips are the
   failure mode chapter 2 engineers against most forcefully.

5. **Grace window equals frequency (entry E).** The anti-pattern
   "Grace windows that match the cadence frequency" is called out
   explicitly — a weekly cadence with a 7-day grace is effectively
   skippable. The chapter-2 cadence templates pick grace windows that
   are a small fraction of the cadence (P3D for weekly, P7D for
   bi-weekly, P14D for quarterly).

Three decisions the gate pushes to the next action:

- For every cadence fire, pair the operational outcome with a signed
  output artefact *before* advancing `last_fire` in the programme
  record. "No items this cycle" is a programme artefact, not a skip.
- For every drift observation on a reconciliation, open the ticket in
  the engineering backlog with the `drift-ticket` reference *before*
  the reconciliation receipt is signed. The receipt names the ticket.
- For any proposal to widen a grace window, treat it as a charter
  refresh — not a cadence tune. The CI gate is specifically designed
  to be hard to silently relax.

The chapter-2 rule the gate enforces: "A CI gate turns cadence
silence into a build failure. Silent drift is the failure mode the
gate exists to prevent." The validator makes the rule mechanical
rather than judgement-under-pressure.
```

**Checkpoint.** `notes/what-the-gate-caught.md` names the five catches and the three next actions the gate pushes into the authoring workflow.

---

## Final checkpoint

You now have:

1. **A cadence-entry JSON Schema** (`schema/cadence-entry.schema.json`) — the uniform cadence specification plus the two operational fields (`last_fire`, `output_artefacts_observed`) the CI gate reads.
2. **A canned cadence ledger** (`cadences/ledger.yaml`) — seven entries (one clean + six with planted defects) exercising the chapter-2 silent-drift conditions.
3. **A gate validator** (`validator/gate.py`) — mechanical enforcement of the four coupling rules the schema alone cannot express (overdue; missing or unsigned artefact; drift-without-ticket; grace-equals-frequency).
4. **A fixed ledger** — entry D upgraded to a passing intake with a signed "no-items-this-cycle" artefact, demonstrating the gate accepts the chapter-2 remediation.
5. **A "what the gate caught" note** (`notes/what-the-gate-caught.md`) — the chapter-2 discipline pinned to this specific drill.

**What to do with the output.** Keep `~/lab-312-01/` as the reflex-builder for exercise-01. When you author the real cadence set for the Billing Assist fleet, run every cadence entry through this gate *before* composing into the `programme-record.yaml`. The `gate.py` script is intended to be dropped into the exercise's `verify/` directory with the ledger input swapped for the real cadence state.

**Substitution table (what is synthetic vs. what would be real).**

| Lab artefact | Synthetic in this lab | Real in exercise-01 |
|---|---|---|
| Cadence specifications | shaped from chapter-2 templates | authored for the live fleet |
| `last_fire` dates | planted to exercise overdue cases | pulled from the operational cadence log |
| `output_artefacts_observed` | stub entries with `signed` boolean | verified against the governance repository's signed-artefact index |
| `now` | fixed to `2026-12-15` | CI-job wall clock at runtime |
| Signatures | none (stub) | ES256 signatures per chapter 1 |

**Stretch (optional, not evaluated).**

- Extend `gate.py` with a fifth rule: enforce the chapter-1 90-day refresh cap by failing any cadence whose `last_fire` makes `now - last_fire > 90` even when inside the per-cadence grace window. The chapter-1 "walks every cadence's `last_fire`" quarterly-refresh rule is the source.
- Add a sixth rule: when an `incident_review` entry carries a `serious_incident_classification` field set to `true`, require an observed `regulator-package-projection` artefact signed by the governance engineer. Chapter 2's cadence-5 `missing_artefact_rule` is the source.
- Compose this lab with lab-02 by wiring the cadence `name == council_briefing` output artefacts through lab-02's decision-class triage — the council-briefing cadence's signed output is a set of decision-log entries whose shapes lab-02 drills.
- Add a report column to the validator that prints the cadence-drift escalation level implied by consecutive drift records against the `cadence_drift_escalation.path` from chapter 2 (level 1 at first drift, level 3 at third consecutive, level 4 at > 6 weeks sustained). Use a fixed synthetic drift history input.
