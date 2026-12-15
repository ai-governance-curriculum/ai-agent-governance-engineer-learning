# Lab 01 — Crosswalk row-schema validator: the sixteen-field CI gate

**Duration:** 45–60 minutes.

**Objective.** Build the chapter-9 crosswalk row validator as a mechanical CI gate. By the end you have (a) a JSON Schema encoding the sixteen required row fields from chapter 9, (b) a Python validator that applies the chapter-9 CI-gate rules (no `covered` without `evidence_streams`, no `partial`/`gap` without `gap_remediation`, no missing `source_version_date`, no `evidence-provided-pending-legal-review` older than 180 days, no artefact pointer without a `commit`), and (c) a canned row ledger whose deliberate omissions exercise every rule. The lab builds the reflex that pauses at every row and asks "will the CI gate accept this?" before it is composed into the record.

**Prerequisites.**

- [Chapter 1 — Scope, the crosswalk shape, and the legal-counsel boundary](../01-scope-and-the-legal-counsel-boundary.md) — the `regulatory_crosswalk_record` schema, the four coverage states, the two-signature model.
- [Chapter 9 — Authoring the crosswalk — composition, review, and refresh](../09-authoring-the-crosswalk-table.md) — the sixteen required row fields, the CI-gate rules, the refresh cadence.
- A terminal with `python3` (≥ 3.10) and `jq` (≥ 1.6). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-01 asks you to author a full row set for EU AI Act Articles 10, 14, 15 against a hypothetical fleet and run its `verify/validate.py` against it. The muscle this lab builds is narrower and lives *inside* that exercise: the mechanical check that pauses at every row and refuses the compose step until every row passes the CI gate. Without the drill, the reviewer writes the rows by hand and `covered`-without-evidence or `gap`-without-ticket slips through — the kind of row chapter 9 names in its "Anti-patterns" list as "Gaps with no tickets" and "`covered` without evidence streams." A validator is mechanical where judgement-under-pressure is not.

**Scope note.** The row ledger in this lab is synthetic — rows are shaped from chapter 2 (Articles 10, 14, 15), chapter 5 (NIST AI RMF), and chapter 8 (OMB M-25-21) examples but every URL, commit hash, and query string is a placeholder. You are not authoring a real crosswalk here — you are building the mechanical gate before you do. No live evidence stream is contacted; no counsel is on the handoff loop; the `legal_handoff` fields are stub inputs the validator reads structurally.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-311-01/{rows,schema,validator,notes}
cd ~/lab-311-01
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-311-01` with the four subdirectories created.

---

## Step 2 — Save the row-envelope JSON Schema

Save `schema/row-envelope.schema.json`. Encode the chapter-9 sixteen-field envelope with the explicit required-field set. The schema is deliberately conservative — anything missing fails the validator in step 4.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "aicg.rcx/row-envelope/1",
  "title": "Regulatory crosswalk row envelope (mod-311 chapter 9)",
  "type": "object",
  "required": [
    "row_id",
    "instrument",
    "instrument_citation",
    "source_version_date",
    "obligation_summary",
    "control_plane_surface",
    "track_module_refs",
    "artefact_pointers",
    "evidence_streams",
    "coverage",
    "coverage_rationale",
    "gaps",
    "gap_remediation",
    "shared_evidence_with",
    "legal_handoff",
    "review_triggers"
  ],
  "properties": {
    "row_id": {"type": "string", "pattern": "^[a-z0-9][a-z0-9-]+$"},
    "instrument": {
      "type": "string",
      "enum": [
        "eu-ai-act",
        "gpai-code-of-practice",
        "nist-ai-rmf-1.0",
        "nist-ai-rmf-genai-profile",
        "gdpr",
        "co-ai-act",
        "omb-m-25-21",
        "omb-m-25-22",
        "omb-m-24-10",
        "eo-14110",
        "eo-14179"
      ]
    },
    "instrument_citation": {"type": "string", "minLength": 1},
    "source_version_date": {"type": "string", "format": "date"},
    "obligation_summary": {"type": "string", "minLength": 1, "maxLength": 1200},
    "control_plane_surface": {
      "type": "string",
      "enum": [
        "identity",
        "authorization",
        "tool-use",
        "lifecycle",
        "oversight",
        "audit",
        "incident"
      ]
    },
    "track_module_refs": {
      "type": "array",
      "minItems": 1,
      "items": {"type": "string", "pattern": "^mod-[0-9]{3}:[0-9]{2}-"}
    },
    "artefact_pointers": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["type", "repo", "ref"],
        "properties": {
          "type": {"type": "string"},
          "repo": {"type": "string"},
          "ref": {"type": "string"},
          "commit": {"type": "string"}
        }
      }
    },
    "evidence_streams": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["stream", "query"],
        "properties": {
          "stream": {"type": "string"},
          "query": {"type": "string", "minLength": 1}
        }
      }
    },
    "coverage": {
      "type": "string",
      "enum": [
        "covered",
        "partial",
        "gap",
        "evidence-provided-pending-legal-review"
      ]
    },
    "coverage_rationale": {"type": "string"},
    "gaps": {"type": "array", "items": {"type": "string"}},
    "gap_remediation": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["owner", "due", "artefact"],
        "properties": {
          "owner": {"type": "string"},
          "due": {"type": "string", "format": "date"},
          "artefact": {"type": "string"}
        }
      }
    },
    "shared_evidence_with": {"type": "array", "items": {"type": "string"}},
    "legal_handoff": {
      "type": "object",
      "properties": {
        "counsel_question": {"type": "string"},
        "counsel_opinion_ref": {"type": ["string", "null"]},
        "counsel_opinion_date": {"type": ["string", "null"]},
        "entered_pending_review_on": {"type": ["string", "null"], "format": "date"}
      }
    },
    "review_triggers": {"type": "array", "items": {"type": "string"}}
  }
}
```

Sanity-check the schema parses:

```bash
python3 -c "import json; json.load(open('schema/row-envelope.schema.json')); print('schema parses')"
```

Expected:

```
schema parses
```

**Checkpoint.** `schema/row-envelope.schema.json` encodes the chapter-9 sixteen-field envelope with explicit enums for `instrument`, `control_plane_surface`, and `coverage`.

---

## Step 3 — Save the canned row ledger

Save `rows/ledger.yaml`. Each row is a stub drawn from chapter 2, 5, and 8 examples with **deliberately planted defects** that exercise the chapter-9 CI-gate rules. The validator in step 4 must flag each defect.

```yaml
# Canned row ledger for the chapter-9 validator drill.
# Every row carries at least one deliberately planted CI-gate defect.
# See notes/what-the-gate-caught.md for the expected catch list.
record_id: rcx-lab-311-01
refresh_date: 2026-12-15
rows:
  # Row A — clean row. Should PASS every gate.
  - row_id: eu-ai-act-art-14-4-e-killswitch
    instrument: eu-ai-act
    instrument_citation: "Regulation (EU) 2024/1689, Article 14(4)(e)"
    source_version_date: "2024-07-12"
    obligation_summary: >
      The natural persons are enabled to intervene on the operation
      of the high-risk AI system or interrupt it through a 'stop'
      button or a similar procedure that allows the system to come
      to a halt in a safe state.
    control_plane_surface: oversight
    track_module_refs:
      - mod-306:06-kill-switch-and-deadman
      - mod-309:04-containment-composition-and-dependencies
    artefact_pointers:
      - type: primitive
        repo: agent-platform
        ref: "pkg/killswitch"
        commit: "stub-commit-hash-1"
      - type: runbook
        repo: runbooks
        ref: "kill-switch-invocation-runbook.md"
        commit: "stub-commit-hash-2"
    evidence_streams:
      - stream: ssf-events
        query: "event.type == 'agent.kill' OR event.type == 'agent.suspend'"
      - stream: audit-log
        query: "event_type == kill-switch-invocation"
    coverage: covered
    coverage_rationale: >
      Every agent exposes a kill primitive via the agent registry;
      quarterly drill cadence proves reachability.
    gaps: []
    gap_remediation: []
    shared_evidence_with:
      - omb-m-25-21-halt-and-waiver
    legal_handoff: {}
    review_triggers:
      - "Market surveillance authority guidance on 'safe-state halt'"

  # Row B — `covered` with NO evidence_streams. CI gate must reject.
  - row_id: eu-ai-act-art-10-2-c-preparation-steps
    instrument: eu-ai-act
    instrument_citation: "Regulation (EU) 2024/1689, Article 10(2)(c)"
    source_version_date: "2024-07-12"
    obligation_summary: >
      Data governance covers data preparation processing operations
      (annotation, labelling, cleaning, enrichment, aggregation) as
      applicable for the intended purpose.
    control_plane_surface: lifecycle
    track_module_refs:
      - mod-305:04-agent-intake-and-use-case-registration
      - mod-305:07-data-source-registration
    artefact_pointers:
      - type: schema
        repo: lifecycle-registry
        ref: "schemas/data-source-v1.schema.json"
        commit: "stub-commit-hash-3"
    evidence_streams: []                # <-- defect: covered must have >= 1
    coverage: covered
    coverage_rationale: >
      Data sources carry preparation_steps; receipts cite data_source_id.
    gaps: []
    gap_remediation: []
    shared_evidence_with: []
    legal_handoff: {}
    review_triggers:
      - "Commission implementing act under Article 10"

  # Row C — `partial` with NO gap_remediation. CI gate must reject.
  - row_id: eu-ai-act-art-15-accuracy-tier-3
    instrument: eu-ai-act
    instrument_citation: "Regulation (EU) 2024/1689, Article 15(1)(3)"
    source_version_date: "2024-07-12"
    obligation_summary: >
      Declared accuracy metrics and relevant accuracy levels
      appropriate to the intended purpose, with performance
      consistency across the lifecycle.
    control_plane_surface: audit
    track_module_refs:
      - mod-305:04-agent-intake-and-use-case-registration
      - mod-308:02-action-receipt-schema
    artefact_pointers:
      - type: schema
        repo: lifecycle-registry
        ref: "schemas/use-case-v1.schema.json#/properties/declared_accuracy"
        commit: "stub-commit-hash-4"
    evidence_streams:
      - stream: otlp-genai
        query: "metrics.accuracy BY use_case_id, window=rolling-30d"
    coverage: partial
    coverage_rationale: >
      Declared accuracy is recorded for registered use cases; per-action
      accuracy sampling is instrumented for tier-1 and tier-2 but not
      uniformly for tier-3.
    gaps:
      - "Tier-3 accuracy sampling cadence not standardised"
    gap_remediation: []                 # <-- defect: non-empty gaps require remediation
    shared_evidence_with: []
    legal_handoff: {}
    review_triggers:
      - "Harmonised standard on AI system accuracy metrics (CEN-CENELEC JTC 21)"

  # Row D — missing source_version_date. CI gate must reject.
  - row_id: nist-ai-rmf-measure-2-7
    instrument: nist-ai-rmf-1.0
    instrument_citation: "NIST AI RMF 1.0, MEASURE 2.7"
    # source_version_date intentionally omitted         <-- defect
    obligation_summary: >
      AI system security and resilience — as identified in the MAP
      function — are evaluated and documented.
    control_plane_surface: incident
    track_module_refs:
      - mod-302:04-oauth-2-1-authorization-server-for-agents
      - mod-304:06-tool-supply-chain-governance-sp-800-204d
      - mod-309:02-agent-incident-triage-and-routing
    artefact_pointers:
      - type: test-suite
        repo: policy-bundles
        ref: "tests/regression/"
        commit: "stub-commit-hash-5"
    evidence_streams:
      - stream: ci
        query: "pipeline == 'policy-regression' AND result == 'pass' BY commit"
    coverage: covered
    coverage_rationale: >
      Security and resilience evaluation runs continuously via the
      policy-regression suite.
    gaps: []
    gap_remediation: []
    shared_evidence_with:
      - eu-ai-act-art-15-cybersecurity
    legal_handoff: {}
    review_triggers:
      - "OWASP Agentic AI Top 10 revision"

  # Row E — `evidence-provided-pending-legal-review` stale > 180 days.
  # CI gate must reject on refresh_date = 2026-12-15.
  - row_id: eu-ai-act-art-14-1-effective-oversight
    instrument: eu-ai-act
    instrument_citation: "Regulation (EU) 2024/1689, Article 14(1)"
    source_version_date: "2024-07-12"
    obligation_summary: >
      High-risk AI systems shall be designed and developed such that
      they can be effectively overseen by natural persons during the
      period in which they are in use.
    control_plane_surface: oversight
    track_module_refs:
      - mod-306:03-ciba-and-step-up-authentication
      - mod-307:04-tier-gated-oversight
    artefact_pointers:
      - type: policy-rule
        repo: policy-bundles
        ref: "bundles/agent-oversight.rego"
        commit: "stub-commit-hash-6"
    evidence_streams:
      - stream: audit-log
        query: "event_type == action-receipt AND payload.oversight.state in ['approved','escalated']"
    coverage: evidence-provided-pending-legal-review
    coverage_rationale: >
      Artefacts exist; counsel is yet to determine whether the Billing
      Assist credit-decision slice meets 'effective oversight'.
    gaps: []
    gap_remediation: []
    shared_evidence_with: []
    legal_handoff:
      counsel_question: >
        Does this satisfy the Article 14(1) effective-oversight
        standard for our tier-1 use cases?
      counsel_opinion_ref: null
      counsel_opinion_date: null
      entered_pending_review_on: "2026-05-01"   # <-- > 180 days before refresh_date
    review_triggers:
      - "Market surveillance authority guidance on 'effective oversight'"

  # Row F — artefact pointer with NO commit. CI gate must reject.
  - row_id: omb-m-25-21-inventory
    instrument: omb-m-25-21
    instrument_citation: "OMB M-25-21, AI use case inventory"
    source_version_date: "2025-04-03"
    obligation_summary: >
      Agency maintains a public use-case inventory of AI applications
      the agency uses, with the required fields and a stated refresh
      cadence; submits inventory to OMB on the specified schedule.
    control_plane_surface: lifecycle
    track_module_refs:
      - mod-305:04-agent-intake-and-use-case-registration
      - mod-312:07-public-posting-of-governance-artefacts
    artefact_pointers:
      - type: export
        repo: lifecycle-registry
        ref: "exporters/omb-inventory-export.py"
        # commit intentionally omitted             <-- defect
    evidence_streams:
      - stream: lifecycle-registry
        query: "entity_type == 'use_case' AND omb_inventory_fields IS NOT NULL"
    coverage: covered
    coverage_rationale: >
      Inventory export automated; submission within last 12 months.
    gaps: []
    gap_remediation: []
    shared_evidence_with: []
    legal_handoff: {}
    review_triggers:
      - "OMB revision to M-25-21 inventory field set"
```

Sanity-check the ledger parses:

```bash
python3 -c "import yaml, json; \
  d = yaml.safe_load(open('rows/ledger.yaml')); \
  print(json.dumps({'record_id': d['record_id'], \
                    'rows': [r['row_id'] for r in d['rows']]}, indent=2))"
```

Expected:

```json
{
  "record_id": "rcx-lab-311-01",
  "rows": [
    "eu-ai-act-art-14-4-e-killswitch",
    "eu-ai-act-art-10-2-c-preparation-steps",
    "eu-ai-act-art-15-accuracy-tier-3",
    "nist-ai-rmf-measure-2-7",
    "eu-ai-act-art-14-1-effective-oversight",
    "omb-m-25-21-inventory"
  ]
}
```

**Checkpoint.** `rows/ledger.yaml` carries six rows — one clean row (A) and five with deliberately planted CI-gate defects (B, C, D, E, F). The validator in the next step catches each.

---

## Step 4 — Write the validator

Save `validator/gate.py`. The validator runs the sixteen-field envelope check against the JSON Schema plus the chapter-9 coupling rules the schema alone cannot express:

- `coverage == 'covered'` → `evidence_streams` non-empty.
- `coverage in ('partial', 'gap')` → `gap_remediation` non-empty.
- `coverage == 'evidence-provided-pending-legal-review'` → `legal_handoff.entered_pending_review_on` set and within 180 days of `record_refresh_date`.
- Every `artefact_pointer` has `commit`.
- `source_version_date` is present and parses as ISO date.

The validator emits one violation per rule triggered per row. The record passes if every row passes.

```python
#!/usr/bin/env python3
"""Chapter-9 CI gate for crosswalk rows.

Reads rows/ledger.yaml and schema/row-envelope.schema.json. Applies the
envelope schema plus the chapter-9 coupling rules the schema alone
cannot express. Writes validator/violations.json with one entry per
rule triggered per row.
"""
import datetime as dt
import json
import sys
from pathlib import Path

try:
    import yaml  # type: ignore
except ImportError:
    sys.stderr.write(
        "PyYAML not available in this environment. Install with your "
        "preferred package manager, or convert ledger.yaml to JSON.\n"
    )
    yaml = None

HERE = Path(__file__).resolve().parent.parent
LEDGER = HERE / "rows" / "ledger.yaml"
SCHEMA = HERE / "schema" / "row-envelope.schema.json"
OUT = HERE / "validator" / "violations.json"

PENDING_REVIEW_CAP_DAYS = 180


def load_yaml(path):
    text = path.read_text()
    if yaml:
        return yaml.safe_load(text)
    return json.loads(text)


def check_schema_minimum(row, schema):
    """Lightweight required-field check (not full JSON Schema).

    The full draft-2020-12 validator is outside the standard library;
    the lab's gate is the chapter-9 required-set, enums, and the
    coupling rules below.
    """
    missing = [f for f in schema["required"] if f not in row]
    violations = [
        {"kind": "missing-required-field", "field": f} for f in missing
    ]
    for field, spec in (
        ("instrument", schema["properties"]["instrument"]["enum"]),
        ("control_plane_surface",
         schema["properties"]["control_plane_surface"]["enum"]),
        ("coverage", schema["properties"]["coverage"]["enum"]),
    ):
        if field in row and row[field] not in spec:
            violations.append({
                "kind": "enum-violation",
                "field": field,
                "value": row[field],
                "allowed": spec,
            })
    return violations


def check_coupling_rules(row, refresh_date):
    violations = []
    coverage = row.get("coverage")

    # Rule 1 — covered must carry evidence_streams
    if coverage == "covered":
        streams = row.get("evidence_streams") or []
        if not streams:
            violations.append({
                "kind": "covered-without-evidence-streams",
                "rule": "chapter-9 CI gate: covered requires >= 1 evidence stream",
            })

    # Rule 2 — partial / gap must carry gap_remediation
    if coverage in ("partial", "gap"):
        remediation = row.get("gap_remediation") or []
        if not remediation:
            violations.append({
                "kind": "shortfall-without-remediation",
                "rule": "chapter-9 CI gate: partial/gap requires >= 1 gap_remediation entry",
            })

    # Rule 3 — pending-legal-review older than 180 days fails
    if coverage == "evidence-provided-pending-legal-review":
        handoff = row.get("legal_handoff") or {}
        entered = handoff.get("entered_pending_review_on")
        if not entered:
            violations.append({
                "kind": "pending-review-missing-entry-date",
                "rule": "chapter-9 CI gate: evidence-provided-pending-legal-review requires entered_pending_review_on",
            })
        else:
            age = (refresh_date - dt.date.fromisoformat(entered)).days
            if age > PENDING_REVIEW_CAP_DAYS:
                violations.append({
                    "kind": "pending-review-stale",
                    "age_days": age,
                    "cap_days": PENDING_REVIEW_CAP_DAYS,
                    "rule": "chapter-9 CI gate: evidence-provided-pending-legal-review > 180 days fails",
                })

    # Rule 4 — every artefact_pointer must carry commit
    for i, pointer in enumerate(row.get("artefact_pointers") or []):
        if not pointer.get("commit"):
            violations.append({
                "kind": "artefact-pointer-missing-commit",
                "index": i,
                "repo": pointer.get("repo"),
                "ref": pointer.get("ref"),
                "rule": "chapter-9 CI gate: every artefact pointer requires a commit",
            })

    # Rule 5 — source_version_date must parse as ISO date
    svd = row.get("source_version_date")
    if svd:
        try:
            dt.date.fromisoformat(svd)
        except ValueError:
            violations.append({
                "kind": "source-version-date-malformed",
                "value": svd,
            })

    return violations


def main():
    ledger = load_yaml(LEDGER)
    schema = json.loads(SCHEMA.read_text())
    refresh_date = dt.date.fromisoformat(ledger["refresh_date"])
    report = []
    for row in ledger["rows"]:
        violations = check_schema_minimum(row, schema)
        violations.extend(check_coupling_rules(row, refresh_date))
        report.append({
            "row_id": row.get("row_id", "<missing row_id>"),
            "pass": not violations,
            "violations": violations,
        })
    OUT.write_text(json.dumps({"rows": report}, indent=2))
    total = len(report)
    passing = sum(1 for r in report if r["pass"])
    print(f"violations report → {OUT}")
    print(f"rows total : {total}")
    print(f"rows pass  : {passing}")
    print(f"rows fail  : {total - passing}")
    # Exit non-zero on any failure — mirrors the CI gate.
    sys.exit(0 if passing == total else 1)


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 validator/gate.py; echo "exit: $?"
```

Expected (the ordering of violations within a row may vary; the pass/fail counts are deterministic):

```
violations report → .../validator/violations.json
rows total : 6
rows pass  : 1
rows fail  : 5
exit: 1
```

Inspect which rule each defective row triggered:

```bash
jq '.rows | map({row_id, pass, kinds: [.violations[].kind]})' validator/violations.json
```

Expected shape:

```json
[
  {"row_id": "eu-ai-act-art-14-4-e-killswitch",           "pass": true,  "kinds": []},
  {"row_id": "eu-ai-act-art-10-2-c-preparation-steps",    "pass": false, "kinds": ["covered-without-evidence-streams"]},
  {"row_id": "eu-ai-act-art-15-accuracy-tier-3",          "pass": false, "kinds": ["shortfall-without-remediation"]},
  {"row_id": "nist-ai-rmf-measure-2-7",                   "pass": false, "kinds": ["missing-required-field"]},
  {"row_id": "eu-ai-act-art-14-1-effective-oversight",    "pass": false, "kinds": ["pending-review-stale"]},
  {"row_id": "omb-m-25-21-inventory",                     "pass": false, "kinds": ["artefact-pointer-missing-commit"]}
]
```

**Checkpoint.** Five of the six rows failed the gate — one for each planted defect. The one clean row passed. The exit code is non-zero so a CI job wiring this validator as a build step would block the merge.

---

## Step 5 — Fix one defect and re-run

Pick one defective row and apply the chapter-9 remediation to prove the gate accepts the fix. The simplest is row B (`eu-ai-act-art-10-2-c-preparation-steps`): add one `evidence_streams` entry that satisfies the `covered` state.

Open `rows/ledger.yaml` and edit row B's `evidence_streams: []` to:

```yaml
    evidence_streams:
      - stream: lifecycle-registry
        query: "entity_type == 'data_source' AND preparation_steps IS NOT NULL"
      - stream: audit-log
        query: "event_type == action-receipt AND payload.data_sources[].preparation_steps_ref IS NOT NULL"
```

Re-run the validator:

```bash
python3 validator/gate.py; echo "exit: $?"
```

Expected:

```
violations report → .../validator/violations.json
rows total : 6
rows pass  : 2
rows fail  : 4
exit: 1
```

Row B now passes; the four remaining defects (C, D, E, F) continue to fail. The exit code remains non-zero because the record is not yet clean.

**Checkpoint.** You confirmed the gate is bi-directional: it rejects defective rows **and** accepts the remediation when the row is brought into compliance. The validator is a mechanical gate, not a judgement call.

---

## Step 6 — Write the "what the gate caught" note

A short artefact that pins the chapter-9 discipline for future-you. Save `notes/what-the-gate-caught.md`:

```markdown
# What the gate caught — chapter-9 CI rules in one page

The canned six-row ledger exercised five of the chapter-9 CI-gate
rules; the gate caught each one mechanically.

1. **`covered` without `evidence_streams` (row B).** Chapter 9's
   anti-pattern "`covered` without evidence streams" is exactly this
   shape. The `coverage_rationale` is plausible prose but the
   auditor cannot reproduce the claim from a query. Fix: add the
   query, re-sign.

2. **`partial`/`gap` without `gap_remediation` (row C).** A row that
   acknowledges a shortfall without a tracked ticket is an admission
   with no action. The remediation tuple (owner, due date, specific
   artefact) is how the gap feeds the [mod-312] governance programme
   roadmap.

3. **Missing `source_version_date` (row D).** Every row cites the
   primary-source version it was mapped against. Without the date,
   the refresh cadence has no anchor and the row ages silently.

4. **`evidence-provided-pending-legal-review` stale > 180 days
   (row E).** Chapter 9 caps this state at 180 days — the handoff
   is temporary bookkeeping, not permanent parking. Counsel's
   response time is auditable; the gate makes it mechanical.

5. **Artefact pointer missing `commit` (row F).** A `ref` without
   a `commit` is unversioned. The CI gate fails rows with
   unversioned refs on the main-branch commit because a referenced
   commit falling off main leaves the citation stale.

Three decisions the gate pushes to the next action:

- For every `covered` cell, pair the `coverage_rationale` prose
  with at least one executable query *before* the engineer signs.
- For every `partial` / `gap` cell, open the remediation ticket in
  the organisation's issue tracker with `label:regulatory-gap` and
  the row-id reference (chapter 9 "Gap-remediation back-feed").
- For every `evidence-provided-pending-legal-review` cell, calendar
  the 180-day expiry on the counsel-handoff tracking channel; if
  counsel cannot opine inside the window, the row demotes to
  `partial` with a named remediation path.

The chapter-9 rule the gate enforces: "The crosswalk is a signed,
versioned, CI-gated record that regenerates its evidence streams on
query." The validator makes the rule mechanical rather than
judgement-under-pressure.
```

**Checkpoint.** `notes/what-the-gate-caught.md` names the five catches and the three next actions the gate pushes into the authoring workflow.

---

## Final checkpoint

You now have:

1. **A row-envelope JSON Schema** (`schema/row-envelope.schema.json`) — the sixteen required fields plus enums for `instrument`, `control_plane_surface`, and `coverage` from chapter 9.
2. **A canned row ledger** (`rows/ledger.yaml`) — six rows (one clean + five with planted defects) exercising the chapter-9 CI-gate rules.
3. **A gate validator** (`validator/gate.py`) — mechanical enforcement of the five coupling rules the schema alone cannot express.
4. **A fixed ledger** — row B upgraded to a passing `covered` row, demonstrating the gate accepts remediation.
5. **A "what the gate caught" note** (`notes/what-the-gate-caught.md`) — the chapter-9 discipline pinned to this specific drill.

**What to do with the output.** Keep `~/lab-311-01/` as the reflex-builder for exercises 01–06. When you author a real row set for the Billing Assist fleet in exercise-01, run every row through this gate *before* composing into the `crosswalk-record.yaml`. The `gate.py` script is intended to be dropped into each exercise's `verify/` directory with the ledger input swapped for the real row set.

**Substitution table (what is synthetic vs. what would be real).**

| Lab artefact | Synthetic in this lab | Real in exercises 01–06 |
|---|---|---|
| Row content | shaped from chapter 2 / 5 / 8 examples | authored against the live control plane |
| Commit hashes | `stub-commit-hash-<n>` | actual repo commits pinned to main |
| Evidence-stream queries | plausible shape, not executed | executed against the production observability stack |
| `source_version_date` | the chapter's cited date | the primary-source version at author time |
| Signature | none (stub) | ES256 engineer-sig + counsel countersign per chapter 9 |

**Stretch (optional, not evaluated).**

- Extend `gate.py` with a sixth rule: fail any row whose `source_version_date` is older than two years from `refresh_date` (chapter 9 names the stale-`source_version_date` failure explicitly). Add a row with a 2023 date to exercise the rule.
- Add a seventh rule: fail any row whose `coverage == 'gap'` has a `gap_remediation.due` more than 12 months after `refresh_date` (mirrors the `co-ai-act-6-1-3-ada` 12-month cadence in chapter 7). Choose a cap that fits your organisation's risk appetite.
- Extend the schema to encode `supersedes_row_id` and `instrument_status` (chapter 8's legacy-row pattern). Add a legacy row with `instrument: omb-m-24-10`, `instrument_status: superseded`, and a `successor_row_id`; confirm the gate accepts it as a non-live row.
- Compose this lab's output with a future lab or exercise: take the clean row from this ledger, add two more clean rows from chapter 3 and chapter 6, and compute the `shared_evidence_with` references the three rows share. The composition is the shape exercise-04 (`gdpr-articles-22-and-25`) asks for.
