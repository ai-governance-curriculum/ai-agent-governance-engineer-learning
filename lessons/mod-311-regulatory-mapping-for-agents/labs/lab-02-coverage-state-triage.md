# Lab 02 — Coverage-state triage: four states, four decision rules

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-1 coverage-state vocabulary on a canned set of plain-English control-plane descriptions. For each description, decide which of the four coverage states (`covered` / `partial` / `gap` / `evidence-provided-pending-legal-review`) applies, apply the chapter-1 and chapter-9 schema triggers (which fields become required under the chosen state), and emit a minimal row stub ready to be enriched. By the end you have (a) a per-description triage worksheet pairing each case with its state and the schema triggers, (b) a Python classifier that turns the worksheet into row stubs with the right required fields set, and (c) a short "why this state, not that" note that pins the decision rules for future-you.

**Prerequisites.**

- [Chapter 1 — Scope, the crosswalk shape, and the legal-counsel boundary](../01-scope-and-the-legal-counsel-boundary.md) — the four coverage states, the three row-level artefact types, the legal-counsel boundary.
- [Chapter 9 — Authoring the crosswalk](../09-authoring-the-crosswalk-table.md) — the sixteen required row fields and which become required under which state.
- (Recommended) [Lab 01 — Row-schema validator](lab-01-row-schema-validator.md) — the mechanical gate that enforces the state-driven required fields. This lab authors the states lab-01 then validates.
- A terminal with `python3` (≥ 3.10) and `jq` (≥ 1.6). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** The exercises in this module ask you to author tens of rows against real obligations; the reflex that distinguishes `covered` from `evidence-provided-pending-legal-review` (or `partial` from `gap`) is what prevents the four most common chapter-1 anti-patterns — `covered` without evidence, engineer-issued compliance opinion, `gap` without remediation, legacy row posing as current. Coverage-state triage is a decision made under pressure during a quarterly refresh; building the reflex before the refresh keeps the record honest.

**Scope note.** The eight descriptions in this lab are synthetic — each is a plain-English control-plane sketch drawn from chapter 2 (EU AI Act 10/14/15), chapter 3 (EU AI Act 50/72/73), chapter 6 (GDPR 22/25), chapter 7 (Colorado SB 24-205), and chapter 8 (OMB M-25-21). No real control plane is inspected; no counsel is on the handoff. The decisions are triage decisions on the facts you are told.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-311-02/{cases,triage,stubs,notes}
cd ~/lab-311-02
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-311-02` with the four subdirectories created.

---

## Step 2 — Save the canned triage cases

Save `cases/descriptions.yaml`. Each case is a plain-English description of a control-plane state against a specific obligation. The right coverage state is the one the chapter-1 decision rules pick on the facts in the description.

```yaml
# Eight canned coverage-state triage cases. Each case states facts
# only — no coverage decision is pre-encoded. Step 3 authors the
# decision; step 4's classifier produces the row stub shape.
cases:
  - case_id: c-01
    instrument: eu-ai-act
    citation: "Article 14(4)(e)"
    description: >
      Every agent exposes a kill primitive via the agent registry.
      The primitive emits an SSF kill event the identity AS, PDP,
      and MCP gateway consume within the sub-1 s target from
      mod-309 ch 3. Quarterly drill cadence proves reachability
      and the drill receipt for 2026-11 is on file. No open gaps
      on this obligation.

  - case_id: c-02
    instrument: eu-ai-act
    citation: "Article 15(1) — declared accuracy"
    description: >
      Declared accuracy metrics are recorded in the use-case
      registry for all registered use cases. Per-action accuracy
      sampling is instrumented for tier-1 and tier-2 use cases
      but tier-3 sampling cadence is not standardised. The
      agent-platform team owns the tier-3 cadence specification;
      the ticket is scheduled for 2027-02-15 delivery.

  - case_id: c-03
    instrument: eu-ai-act
    citation: "Article 50(2) — synthetic text marking"
    description: >
      The Commission's Code of Practice on machine-readable text
      marking under Article 50(2) has not yet published. No text-
      output marking exists in the control plane and the
      organisation has no path to implement until the CoP
      stabilises. Image / video outputs are C2PA-signed
      separately. No remediation owner is assigned for text
      marking today; the agent-platform team will open a ticket
      when the CoP publishes.

  - case_id: c-04
    instrument: eu-ai-act
    citation: "Article 14(1) — effective oversight, credit-decision slice"
    description: >
      Tier-1 and tier-2 actions carry an action receipt whose
      oversight sub-tree records the CIBA / step-up outcome.
      The policy bundle rejects actions where oversight.state
      == 'absent'. Operators review each decision with a
      reason-code and sampling cadence. Counsel has not yet
      opined on whether the current operator workflow meets
      Article 14(1)'s "effective oversight" standard for the
      specific credit-decision use case; the handoff note was
      sent to counsel on 2026-11-20.

  - case_id: c-05
    instrument: gdpr
    citation: "Article 22(3) — suitable measures"
    description: >
      The data-subject portal exposes a human-intervention
      request path and a contestation path for decisions
      classified under Article 22. Receipts record the
      intervention request and the outcome. Response SLAs
      are tracked and the 2026-Q3 dashboard shows 98%
      within-SLA response. The use-case registry's Article-22
      classification per use case is set by counsel and the
      opinion memo is on file.

  - case_id: c-06
    instrument: gdpr
    citation: "Article 25(2) — storage-limitation default"
    description: >
      Every data source carries a retention_days value in the
      registry. The retention-purge job runs daily. Receipts
      covering the last 90 days show the job completed on
      every scheduled day. However, action-receipt retention
      is 7 years for the mod-308 audit floor and includes
      quoted PII sub-fields that exceed the data-source
      retention of 90 days. A design change is in progress
      to separate PII-containing receipt fields from PII-free
      fields so per-field retention applies; the agent-platform
      team owns delivery by 2027-05-01.

  - case_id: c-07
    instrument: co-ai-act
    citation: "Section 6-1-1703 — consumer notice"
    description: >
      The Colorado consumer-notice UX is shipped for every
      consequential-decision use case; the receipt carries
      `jurisdiction == 'us-co'` and the five notice elements.
      The audit stream confirms notice display per decision.
      Counsel has signed the use-case Colorado-high-risk
      classifications for the two in-scope use cases; opinions
      are on file.

  - case_id: c-08
    instrument: omb-m-25-21
    citation: "Minimum practices for rights-impacting AI"
    description: >
      Pre-deployment testing, impact assessment, and
      documentation all exist for the agency's rights-
      impacting use case; the CAIO has signed off on
      the designation. Ongoing monitoring, however, is
      dark — the OTLP-GenAI collector for this agent is
      scoped only to error-path traces, not the full
      performance signal the minimum-practices set
      requires. No remediation owner is assigned; the
      agency's platform team has not been briefed.
```

Sanity-check the cases parse:

```bash
python3 -c "import yaml, json; \
  d = yaml.safe_load(open('cases/descriptions.yaml')); \
  print(json.dumps([{'id': c['case_id'], 'instrument': c['instrument'], 'citation': c['citation']} for c in d['cases']], indent=2))"
```

Expected — eight rows, each pairing a case id with the instrument and citation:

```json
[
  {"id": "c-01", "instrument": "eu-ai-act",   "citation": "Article 14(4)(e)"},
  {"id": "c-02", "instrument": "eu-ai-act",   "citation": "Article 15(1) — declared accuracy"},
  {"id": "c-03", "instrument": "eu-ai-act",   "citation": "Article 50(2) — synthetic text marking"},
  {"id": "c-04", "instrument": "eu-ai-act",   "citation": "Article 14(1) — effective oversight, credit-decision slice"},
  {"id": "c-05", "instrument": "gdpr",        "citation": "Article 22(3) — suitable measures"},
  {"id": "c-06", "instrument": "gdpr",        "citation": "Article 25(2) — storage-limitation default"},
  {"id": "c-07", "instrument": "co-ai-act",   "citation": "Section 6-1-1703 — consumer notice"},
  {"id": "c-08", "instrument": "omb-m-25-21", "citation": "Minimum practices for rights-impacting AI"}
]
```

**Checkpoint.** `cases/descriptions.yaml` carries eight triage cases spanning five instruments and all four expected coverage states.

---

## Step 3 — Author the triage worksheet

Save `triage/worksheet.yaml`. For each case, record the coverage state you have chosen, the one-line reason, the required-field triggers under chapter 9, and the counsel handoff where applicable. The triage worksheet is authored by hand; step 4's classifier reads it and produces the stubs.

The chapter-1 decision rules you are applying:

- **`covered`** — the obligation maps to shipped, signed artefacts with executable evidence-stream queries; no open sub-clauses; counsel's opinion is **not** a precondition for this engineering claim. Triggers: `evidence_streams` non-empty; `coverage_rationale` filled; `gaps` empty; `gap_remediation` empty.
- **`partial`** — artefacts exist but one or more sub-clauses are not yet enforced or instrumented. Triggers: `gaps` non-empty; `gap_remediation` non-empty (owner, due, artefact); `coverage_rationale` filled.
- **`gap`** — no artefact satisfies the obligation; a remediation ticket exists naming what will be built. Triggers: `gaps` non-empty; `gap_remediation` non-empty; `coverage_rationale` optional per chapter 9.
- **`evidence-provided-pending-legal-review`** — artefacts exist; counsel's determination is required before `covered`. Triggers: `legal_handoff.counsel_question` filled; `legal_handoff.entered_pending_review_on` set; `legal_handoff.counsel_opinion_ref` null; CI gate fails if older than 180 days (chapter 9).

Author the worksheet case-by-case. One fully worked example is given; the other seven are stubs for you to complete.

```yaml
# Author one entry per case. Fill the state, the one-line reason,
# and the required-field triggers. Case c-01 is a worked example.
reviewer: role:ai-agent-governance-engineer
record_refresh_date: 2026-12-15
entries:
  - case_id: c-01
    chosen_state: covered
    one_line_reason: >
      Shipped kill primitive + SSF fan-out + quarterly drill receipt
      satisfies Article 14(4)(e); no open sub-clause; no counsel
      interpretation required.
    required_fields_to_fill:
      - evidence_streams
      - coverage_rationale
    gaps: []
    gap_remediation: []
    legal_handoff: {}

  - case_id: c-02
    chosen_state: <fill>
    one_line_reason: <fill>
    required_fields_to_fill:
      - <fill>
    gaps:
      - <fill>
    gap_remediation:
      - owner: <fill>
        due: <fill>
        artefact: <fill>
    legal_handoff: {}

  - case_id: c-03
    chosen_state: <fill>
    one_line_reason: <fill>
    required_fields_to_fill:
      - <fill>
    gaps:
      - <fill>
    gap_remediation:
      - owner: <fill>
        due: <fill>
        artefact: <fill>
    legal_handoff: {}

  - case_id: c-04
    chosen_state: <fill>
    one_line_reason: <fill>
    required_fields_to_fill:
      - <fill>
    gaps: []
    gap_remediation: []
    legal_handoff:
      counsel_question: <fill>
      counsel_opinion_ref: null
      counsel_opinion_date: null
      entered_pending_review_on: <fill>

  - case_id: c-05
    chosen_state: <fill>
    one_line_reason: <fill>
    required_fields_to_fill:
      - <fill>
    gaps: []
    gap_remediation: []
    legal_handoff: {}

  - case_id: c-06
    chosen_state: <fill>
    one_line_reason: <fill>
    required_fields_to_fill:
      - <fill>
    gaps:
      - <fill>
    gap_remediation:
      - owner: <fill>
        due: <fill>
        artefact: <fill>
    legal_handoff: {}

  - case_id: c-07
    chosen_state: <fill>
    one_line_reason: <fill>
    required_fields_to_fill:
      - <fill>
    gaps: []
    gap_remediation: []
    legal_handoff: {}

  - case_id: c-08
    chosen_state: <fill>
    one_line_reason: <fill>
    required_fields_to_fill:
      - <fill>
    gaps:
      - <fill>
    gap_remediation:
      - owner: <fill>
        due: <fill>
        artefact: <fill>
    legal_handoff: {}
```

### The expected choices (do not peek before you fill)

Work the worksheet in order; only consult the table below after you have an answer for each case. The expected choices follow the chapter-1 decision rules against the facts in each description.

| Case | Chosen state | Why |
|---|---|---|
| c-01 | `covered` | Shipped primitive + drills + no open sub-clause; no counsel interpretation required. |
| c-02 | `partial` | Artefacts exist (tier-1/2 instrumented) but one sub-clause (tier-3 cadence) not yet standardised; owner + due + artefact named — chapter-2 "Tier-3 accuracy sampling cadence not standardised" is the worked example. |
| c-03 | `gap` | No text-marking artefact exists; no remediation owner yet because the CoP has not stabilised — chapter 3 "Text-output machine-readable marking (Commission CoP pending)" is the worked example; author a placeholder remediation owner (`role:ai-agent-governance-engineer`) and a `due` aligned to CoP publication tracking. |
| c-04 | `evidence-provided-pending-legal-review` | Artefacts shipped and effective-oversight is PDP-enforced, but counsel has not yet opined on the specific credit-decision slice; chapter 2 and chapter 6 both name this handoff explicitly. |
| c-05 | `covered` | Artefacts shipped + classification signed by counsel + SLA metrics confirm — chapter 6 Article 22(3) example row shape. |
| c-06 | `partial` | Retention job exists but receipt-field retention exceeds data-source retention; chapter 6 "Action-receipt retention exceeds data-source retention" anti-pattern names this precisely as a design remediation. |
| c-07 | `covered` | Notice shipped with jurisdiction tag; counsel has signed the Colorado high-risk classification — chapter 7 `co-ai-act-6-1-3-consumer-notice` example row shape. |
| c-08 | `gap` | Ongoing monitoring is dark and no remediation owner is assigned — chapter 8 "Minimum practices demonstrated once, not continuously" anti-pattern names this; the row cannot be `partial` until an owner + due is named. Author a provisional remediation owner (`role:agent-platform-engineer`) and a `due` within 12 months as a honest triage input. |

Fill each entry's `chosen_state`, `one_line_reason`, and `required_fields_to_fill` list; for `partial`/`gap` cases, fill `gaps` and `gap_remediation`; for `evidence-provided-pending-legal-review` cases, fill `legal_handoff`.

**Checkpoint.** `triage/worksheet.yaml` has eight completed entries with the chosen state + reason + schema-trigger set.

---

## Step 4 — Write the state-triggered stub generator

Save `stubs/generate.py`. The script reads the worksheet and emits one minimal row stub per case with the required fields populated by state. The stub is not a complete row — the engineer still fills `evidence_streams`, `artefact_pointers`, `track_module_refs`, and so on in the exercise that follows. The stub is the **shape** the row will take; the state-driven required fields are the fields the stub must carry.

```python
#!/usr/bin/env python3
"""Generate row stubs from the coverage-state triage worksheet.

Reads triage/worksheet.yaml and cases/descriptions.yaml. Writes one
stub per case to stubs/<case_id>.yaml. The stub is the minimum
shape the row must carry under the chosen state's required-field
rules; the engineer fills the remaining fields during row authoring.
"""
import datetime as dt
import json
import sys
from pathlib import Path

try:
    import yaml  # type: ignore
except ImportError:
    sys.stderr.write("PyYAML not available in this environment.\n")
    yaml = None

HERE = Path(__file__).resolve().parent.parent
WORKSHEET = HERE / "triage" / "worksheet.yaml"
CASES = HERE / "cases" / "descriptions.yaml"
OUT_DIR = HERE / "stubs"


def load(path):
    text = path.read_text()
    if yaml:
        return yaml.safe_load(text)
    return json.loads(text)


REQUIRED_PER_STATE = {
    "covered": {
        "must_be_nonempty": ["evidence_streams", "coverage_rationale"],
        "must_be_empty": ["gaps", "gap_remediation"],
        "legal_handoff": "optional",
    },
    "partial": {
        "must_be_nonempty": ["gaps", "gap_remediation", "coverage_rationale"],
        "must_be_empty": [],
        "legal_handoff": "optional",
    },
    "gap": {
        "must_be_nonempty": ["gaps", "gap_remediation"],
        "must_be_empty": [],
        "legal_handoff": "optional",
    },
    "evidence-provided-pending-legal-review": {
        "must_be_nonempty": ["coverage_rationale"],
        "must_be_empty": [],
        "legal_handoff": "required",
    },
}


def build_stub(case, entry):
    state = entry["chosen_state"]
    rules = REQUIRED_PER_STATE[state]
    stub = {
        "row_id": f"{case['instrument']}-{case['case_id']}",
        "instrument": case["instrument"],
        "instrument_citation": case["citation"],
        "source_version_date": "<fill with primary-source version date>",
        "obligation_summary": "<fill with regulation text, not paraphrase>",
        "control_plane_surface": "<fill one of identity|authorization|tool-use|lifecycle|oversight|audit|incident>",
        "track_module_refs": ["<fill mod-XXX:NN-anchor>"],
        "artefact_pointers": [{"type": "<fill>", "repo": "<fill>", "ref": "<fill>", "commit": "<fill>"}],
        "evidence_streams": [],
        "coverage": state,
        "coverage_rationale": entry.get("one_line_reason", ""),
        "gaps": entry.get("gaps", []),
        "gap_remediation": entry.get("gap_remediation", []),
        "shared_evidence_with": [],
        "legal_handoff": entry.get("legal_handoff", {}) or {},
        "review_triggers": ["<fill specific external events that would fire out-of-cycle refresh>"],
        "_lab_metadata": {
            "case_id": case["case_id"],
            "state_required_fields": rules,
            "triage_authored_on": entry.get("record_refresh_date")
                or "<fill from worksheet>",
        },
    }
    # Populate state-driven required fields with a sentinel the author
    # must replace. The validator from lab-01 will reject the row until
    # the sentinel is replaced with real content.
    if state == "covered":
        stub["evidence_streams"] = [
            {"stream": "<fill stream name>", "query": "<fill executable query>"}
        ]
    if state in ("partial", "gap") and not stub["gap_remediation"]:
        stub["gap_remediation"] = [
            {"owner": "<fill role>", "due": "<fill YYYY-MM-DD>", "artefact": "<fill>"}
        ]
    if state == "evidence-provided-pending-legal-review":
        handoff = stub.get("legal_handoff") or {}
        handoff.setdefault("counsel_question", "<fill specific counsel question>")
        handoff.setdefault("counsel_opinion_ref", None)
        handoff.setdefault("counsel_opinion_date", None)
        handoff.setdefault("entered_pending_review_on", dt.date.today().isoformat())
        stub["legal_handoff"] = handoff
    return stub


def main():
    cases_by_id = {c["case_id"]: c for c in load(CASES)["cases"]}
    worksheet = load(WORKSHEET)
    OUT_DIR.mkdir(exist_ok=True)
    counts = {"covered": 0, "partial": 0, "gap": 0,
              "evidence-provided-pending-legal-review": 0}
    for entry in worksheet["entries"]:
        case_id = entry["case_id"]
        case = cases_by_id[case_id]
        state = entry["chosen_state"]
        if state not in REQUIRED_PER_STATE:
            sys.stderr.write(
                f"  {case_id}: chosen_state '{state}' not a valid coverage state\n"
            )
            continue
        stub = build_stub(case, entry)
        (OUT_DIR / f"{case_id}.yaml").write_text(
            yaml.safe_dump(stub, sort_keys=False) if yaml
            else json.dumps(stub, indent=2)
        )
        counts[state] += 1
    print(f"stubs written to {OUT_DIR}/")
    print("state distribution:")
    for state, n in counts.items():
        print(f"  {state:46s} : {n}")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 stubs/generate.py
```

Expected (the exact state distribution follows from your worksheet choices; if you took the expected-choices table, the counts are 3 / 2 / 2 / 1):

```
stubs written to .../stubs/
state distribution:
  covered                                        : 3
  partial                                        : 2
  gap                                            : 2
  evidence-provided-pending-legal-review         : 1
```

Inspect one stub to confirm the state-driven required fields are populated with sentinels the author must replace:

```bash
cat stubs/c-04.yaml
```

Expected (c-04 is the `evidence-provided-pending-legal-review` case; the `legal_handoff` block carries the schema triggers):

```yaml
row_id: eu-ai-act-c-04
instrument: eu-ai-act
instrument_citation: "Article 14(1) — effective oversight, credit-decision slice"
source_version_date: <fill with primary-source version date>
...
coverage: evidence-provided-pending-legal-review
coverage_rationale: >
  Artefacts shipped and effective-oversight is PDP-enforced, but
  counsel has not yet opined on the specific credit-decision slice.
gaps: []
gap_remediation: []
legal_handoff:
  counsel_question: >
    Does the current operator workflow meet Article 14(1)'s
    'effective oversight' standard for the credit-decision slice?
  counsel_opinion_ref: null
  counsel_opinion_date: null
  entered_pending_review_on: "2026-11-20"
...
```

**Checkpoint.** `stubs/<case_id>.yaml` exists for each of the eight cases. The state-driven required fields (evidence_streams for `covered`, gap_remediation for `partial`/`gap`, legal_handoff for `evidence-provided-pending-legal-review`) are populated with either the worksheet input or an author-replace sentinel.

---

## Step 5 — Compose with lab-01's validator (optional but recommended)

If you have `~/lab-311-01/` from lab-01, you can confirm the stubs' state-driven required fields match the gate. Point lab-01's validator at a stub of your choice (the stubs still carry author-replace sentinels in `source_version_date`, `obligation_summary`, etc., so the gate will reject them for those — the gate will also *accept* the state-driven coupling-rule check, which is what this step confirms).

Copy a stub to the lab-01 ledger shape:

```bash
mkdir -p ~/lab-311-02/compose
cat > ~/lab-311-02/compose/ledger.yaml <<'EOF'
record_id: rcx-lab-311-02-compose
refresh_date: 2026-12-15
rows:
EOF
cat ~/lab-311-02/stubs/c-01.yaml \
  | python3 -c "import sys, yaml; d = yaml.safe_load(sys.stdin); d.pop('_lab_metadata', None); print(yaml.safe_dump([d], sort_keys=False))" \
  | sed 's/^/  /' \
  >> ~/lab-311-02/compose/ledger.yaml
```

Run lab-01's validator against the composed ledger (adjust the path if your lab-01 lives elsewhere):

```bash
cd ~/lab-311-01
cp ~/lab-311-02/compose/ledger.yaml rows/ledger.yaml.c01
LEDGER=rows/ledger.yaml.c01 python3 -c "
import datetime as dt, json, sys, yaml
from pathlib import Path
sys.path.insert(0, 'validator')
import gate
gate.LEDGER = Path('rows/ledger.yaml.c01')
gate.OUT = Path('validator/violations.c01.json')
gate.main()
" || true
jq '.rows | map({row_id, pass, kinds: [.violations[].kind]})' validator/violations.c01.json
```

Expected — the stub fails on `missing-required-field` for the author-replace sentinels in `source_version_date` and so on, but **does not** fail on the state-driven coupling rules. Confirm that no `kinds` entry reads `covered-without-evidence-streams`, `shortfall-without-remediation`, `pending-review-stale`, or `pending-review-missing-entry-date` — those are the lab-02 catches you avoided by triaging state-first.

**Checkpoint.** The lab-02 stub, run through the lab-01 gate, fails only on the fields the stub explicitly marked as author-replace — not on the state-driven coupling rules. This is the shape of a well-triaged row heading into authoring.

---

## Step 6 — Write the "why this state, not that" note

A short artefact that pins the chapter-1 decision rules for future-you. Save `notes/why-this-state-not-that.md`:

```markdown
# Why this state, not that — chapter-1 decision rules in one page

Four distinctions the triage drill forced into focus:

1. **`covered` vs `evidence-provided-pending-legal-review` (c-01 vs
   c-04).** Both have shipped artefacts and executable evidence
   streams. The difference is whether a *legal interpretation* is
   load-bearing on the engineering claim. Article 14(4)(e) kill-
   switch (c-01) is a mechanical primitive; the engineer signs the
   technical mapping and that is enough. Article 14(1) effective
   oversight on the credit-decision slice (c-04) requires counsel
   to opine on whether "effective" is met for the specific use
   case; until the opinion lands, the row is in the fourth state.
   Marking c-04 `covered` would be the engineer freelancing on a
   compliance opinion — chapter 1 "Engineer issues the compliance
   opinion" anti-pattern.

2. **`partial` vs `gap` (c-02 vs c-03).** Both have open gaps.
   `partial` (c-02) has an artefact set that already addresses
   most of the obligation and a remediation owner + due date for
   the open sub-clause. `gap` (c-03) has no artefact set and no
   current remediation path because the triggering primary source
   has not stabilised. The engineering discipline: author a
   provisional remediation owner even for `gap` rows (chapter 1
   "`gap` without remediation ticket" anti-pattern) — tracking is
   the proof of good-faith effort.

3. **`covered` with open items (c-06).** c-06's retention story
   works on the data-source side but fails on the receipt-field
   side. One failing sub-clause pulls the whole row down to
   `partial`, not `covered`. Chapter 1 "Covered-without-evidence"
   anti-pattern is broader than it sounds: a row that *claims*
   coverage but has a known-broken sub-clause is a self-assertion
   the auditor will catch.

4. **`gap` by discovery vs `gap` by design (c-08 vs c-03).**
   c-08 (OMB M-25-21 minimum practices with dark monitoring) is a
   `gap` because nobody has instrumented the required signal;
   c-03 (text marking under Article 50(2)) is a `gap` because the
   governing instrument has not stabilised. Both are `gap`, but
   the remediation paths differ. c-08 needs a specific owner and
   a near-term due date; c-03 needs a review-trigger on CoP
   publication and a placeholder owner until the trigger fires.

Three decisions the triage pushes to the next action:

- For every `evidence-provided-pending-legal-review` row, register
  the `entered_pending_review_on` date and calendar the 180-day
  expiry (chapter 9 CI gate).
- For every `partial` / `gap` row, open a tracked ticket per
  chapter 9's gap-remediation back-feed flow — the ticket is the
  mechanism that drives the control-plane roadmap, not a line in
  the YAML.
- For every `covered` row, confirm you could hand the row to an
  auditor and defend the mapping without further explanation.
  If you cannot — the row is `partial`, not `covered`.

The chapter-1 rule the triage enforced: "the four-state coverage
vocabulary refuses to hide gaps and refuses to let the engineer
sign off on what only counsel can." The triage is the mechanism
that places each obligation in the right state before the row is
authored.
```

**Checkpoint.** `notes/why-this-state-not-that.md` names the four distinctions and the three next actions.

---

## Final checkpoint

You now have:

1. **A canned case ledger** (`cases/descriptions.yaml`) — eight plain-English control-plane descriptions against five instruments.
2. **A triage worksheet** (`triage/worksheet.yaml`) — one entry per case with the chosen state, the reason, and the schema triggers.
3. **A state-triggered stub set** (`stubs/<case_id>.yaml`) — one minimal row stub per case with state-driven required fields populated.
4. **(Optional) A composition check** against lab-01's validator — confirming the triaged stubs do not fail on the state-driven coupling rules.
5. **A "why this state, not that" note** (`notes/why-this-state-not-that.md`) — the chapter-1 decision rules pinned to this specific drill.

**What to do with the output.** Keep `~/lab-311-02/` as the reflex-builder for exercises 01–06. When you encounter a fresh obligation in an exercise, run it through the lab-02 triage **before** you start authoring the row; the triage picks the state, the state picks the required fields, and the authoring workflow fills the fields deterministically. The `generate.py` stub produces the shape the exercise's full row then enriches.

**Substitution table (what is synthetic vs. what would be real).**

| Lab artefact | Synthetic in this lab | Real in exercises 01–06 |
|---|---|---|
| Case description | eight plain-English sketches | the actual control-plane state of your product line |
| Chosen state | triage against the facts in the description | triage against the actual control-plane + the actual counsel-handoff state |
| Remediation owner | role-string placeholders | named engineer / team with an on-call commitment |
| `entered_pending_review_on` | worksheet input or `today()` | the date the memo was sent to counsel |
| Counsel question | boilerplate wording | the specific sub-clause interpretation needed |

**Stretch (optional, not evaluated).**

- Extend the case ledger with a c-09 that is **ambiguous** between `partial` and `evidence-provided-pending-legal-review` (artefacts exist, one sub-clause open, counsel has not weighed in on the sub-clause). Author both entries and argue which chapter-1 decision rule wins — the artefact-set shortfall or the counsel handoff. Chapter 1's "coverage states" section implies the answer: counsel-waiting is the fourth state only when the legal question is load-bearing on the engineering claim, not when the engineering claim is itself incomplete.
- Extend the case ledger with a c-10 that is a **legacy row** per chapter 8 (`instrument: omb-m-24-10`, `instrument_status: superseded`, `successor_row_id: omb-m-25-21-inventory`). Decide the coverage state for the legacy row and argue whether the state concept applies in the superseded context (chapter 8's `coverage: covered-superseded` convention is the hint).
- Author one `shared_evidence_with` entry for every pair of stubs whose evidence streams would overlap in an actual control plane (c-01 oversight-receipt stream likely overlaps with c-05's Article-22 intervention receipts; c-07's jurisdictional receipt likely overlaps with c-04's oversight sub-tree). Chapter 9's authoring process step 4 (deduplicate via `shared_evidence_with`) is the workflow this stretch rehearses.
- Compose with lab-01: after fixing the author-replace sentinels in two stubs, run the full lab-01 validator on both and confirm both pass every CI-gate rule. This is the end-to-end reflex: triage first, author second, gate third.
