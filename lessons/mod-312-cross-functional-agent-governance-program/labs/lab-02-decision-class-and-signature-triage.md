# Lab 02 — Decision-class and signature-set triage: six classes, three signatures

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-3 council-item taxonomy on a canned set of plain-English item descriptions. For each, decide which of the six decision classes applies (tier-escalation, mcp-server-onboarding, vendor-renewal, incident-risk-acceptance, gap-remediation-prioritisation, decommission), which signatures the decision-log entry must carry (chair; engineer countersignature; legal countersignature when regulatory posture is touched), who must be present at the meeting, and whether the item is council-worthy at all — or should be re-routed as routine programme operation. By the end you have (a) a per-item triage worksheet pairing each case with its class and signature set, (b) a Python classifier that turns the worksheet into one-pager stubs with the right signature-slots pre-filled, and (c) a short "why this class, not that" note that pins the decision rules for future-you.

**Prerequisites.**

- [Chapter 3 — The governance-council pre-read, the one-pager per agent system, and the decision-log template](../03-governance-council-pre-read-one-pager-decision-log.md) — the three artefacts, the six decision classes, the three-signature discipline, the T−7 / T / T+5 / T+7 flow.
- (Recommended) [Chapter 1 — Scope, the agent-governance programme record, and the council boundary](../01-scope-and-the-program-record.md) — the engineer-records / council-decides boundary. The triage runs cleanly only when the boundary is in the authoring reflex.
- (Recommended) [Lab 01 — Cadence CI gate validator](lab-01-cadence-ci-gate-validator.md) — the council-briefing cadence's signed output is a set of decision-log entries; this lab authors the entries lab-01 then inspects at the cadence output.
- A terminal with `python3` (≥ 3.10) and `jq` (≥ 1.6). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-02 asks you to produce a full council-cycle bundle — pre-read deck, one-pagers for every open item, and signed decision-log entries. The reflex this lab builds is narrower and lives *inside* that exercise: distinguishing the six decision classes under pressure, deciding the signature set for each, and refusing to invent a seventh class when an item does not fit. Chapter 3's anti-patterns name the failure modes: "Seven decision classes become fourteen" (invented ad-hoc), "No counsel countersignature on regulatory-touching decisions" (the two-signature shortcut), and "Engineer-votes-on-the-decision" (writing "approve" into a one-pager). Triage under pressure is where each of these slips in; a mechanical decision table is where the reflex holds.

**Scope note.** The eight descriptions in this lab are synthetic — each is a plain-English item description shaped from the decision-class table in chapter 3 against a hypothetical fleet. No real council meets; no counsel is on the handoff loop; the decision is a triage decision on the facts you are told.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-312-02/{items,triage,stubs,notes}
cd ~/lab-312-02
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-312-02` with the four subdirectories created.

---

## Step 2 — Save the canned item descriptions

Save `items/descriptions.yaml`. Each case is a plain-English description of an open item against a hypothetical fleet. The right decision class and signature set are the ones chapter 3's rules pick on the facts in the description.

```yaml
# Eight canned council-item descriptions. Each case states facts only —
# no decision class is pre-encoded. Step 3 authors the decisions;
# step 4's classifier produces the one-pager stub shape.
items:
  - item_id: i-01
    short_title: "Auto-refund ≤ €5 for Billing Assist EU"
    description: >
      Product proposes letting the Billing Assist EU agent execute
      refunds autonomously when the amount is ≤ €5 to reduce ticket
      handling time. Current tier is 2; proposal is tier 1 with an
      explicit €5-per-action cap and a CIBA fallback for customers
      with active disputes. Counsel has an open question on GDPR
      Article 22 "legal or similarly significant effect".

  - item_id: i-02
    short_title: "Onboard the Stripe MCP server"
    description: >
      The agent currently reads Stripe via a REST wrapper; the proposal
      is to replace it with the official Stripe MCP server. Mod-310
      vendor-attestation refresh is complete at tier-2. The tool fence
      grants include `refund:draft` only; no execution scope. No new
      personal-data categories.

  - item_id: i-03
    short_title: "Zendesk MCP vendor renewal — SOC 2 refresh current"
    description: >
      The Zendesk MCP server has been live for 10 months at tier-2
      attestation; the vendor's SOC 2 Type II refresh is current and
      a new incident-notification SLA clause has been added. The
      renewal does not touch the agent's current scope grants or
      jurisdiction set.

  - item_id: i-04
    short_title: "Accept residual risk on inc-2026-11-004"
    description: >
      A non-serious incident: a human reviewer caught and corrected a
      minor factual inaccuracy in a draft the agent produced before
      send. RCA references a mod-303 policy gap that was closed in
      v2.4. The agent's regulatory posture is unaffected; the ask is
      to formally accept residual risk and close the incident file.

  - item_id: i-05
    short_title: "Q1–Q3 2027 gap-remediation ordering"
    description: >
      The mod-311 regulatory crosswalk has 15 `partial` / `gap` rows;
      the proposal is a Q1/Q2/Q3 2027 prioritisation order with two
      rows deferred to 2028 and recorded as risk-register residual-risk
      acceptances. Legal review is required on the two 2028 deferrals
      because they touch EU AI Act Article 15 cybersecurity obligations.

  - item_id: i-06
    short_title: "Decommission the legacy Intercom integration"
    description: >
      Product has retired the Intercom customer-support flow.
      The proposal is to decommission the `intercom-mcp` server entry,
      revoke the Billing Assist's Intercom credential, deprovision
      SCIM identities, and close the inventory row. Retention of
      already-emitted receipts is unchanged (10 years); counsel is
      required to confirm the retention disposition.

  - item_id: i-07
    short_title: "Weekly intake report for 2026-W50"
    description: >
      The analyst's weekly intake-summary artefact for 2026-W50. Six
      new forms, four accepted at intake, two returned to submitter
      for missing fields. No exception packages this week. The analyst
      is routing it to the governance repository on cadence.

  - item_id: i-08
    short_title: "A capability we're calling 'scope-tweak' — unclassified"
    description: >
      Product wants to let the agent add a one-line "we've logged this
      as a billing adjustment candidate" note to Zendesk tickets without
      going through the drafting workflow. The team cannot decide
      whether this is a tier escalation (new autonomous action) or an
      MCP onboarding (new write scope) or neither; someone has
      proposed calling it a new "scope-tweak" decision class.
```

Sanity-check the descriptions file parses:

```bash
python3 -c "import yaml, json; \
  d = yaml.safe_load(open('items/descriptions.yaml')); \
  print(json.dumps({'items': [i['item_id'] for i in d['items']]}, indent=2))"
```

Expected:

```json
{
  "items": ["i-01", "i-02", "i-03", "i-04", "i-05", "i-06", "i-07", "i-08"]
}
```

**Checkpoint.** `items/descriptions.yaml` carries eight canned council-item descriptions. Step 3 authors the triage decisions; step 4 turns them into one-pager stubs.

---

## Step 3 — Author the triage worksheet

Save `triage/worksheet.yaml`. For each item, write one entry recording:

- `decision_class`: one of chapter 3's six classes, or `not-council-worthy` if the item is routine programme operation, or `needs-reclassification` if the item does not fit the taxonomy.
- `rationale`: one or two sentences citing the chapter-3 decision-class row that applies.
- `signatures_required`: a list drawn from `chair`, `engineer`, `legal` — `legal` present only when the decision touches regulatory posture.
- `must_be_present`: the roles the chapter-3 table requires at the meeting for this class.
- `anti_patterns_touched`: any chapter-3 anti-patterns this item surfaces (for `i-08` and `i-07` in particular).

The worksheet below is a solution; author your own before reading past the fold if the lab is a self-check.

```yaml
# ---------------- SOLUTION WORKSHEET ----------------
# Decision-class and signature-set triage for the eight items.
# Each entry cites the chapter-3 row that drives the decision.
triage:
  - item_id: i-01
    decision_class: tier-escalation
    rationale: >
      Tier change (up from 2 to 1) for a specific agent with a new
      autonomous action scope (`refund:execute`). Chapter 3's
      tier-escalation row covers this exactly: sponsors are product
      plus governance engineer; must-be-present includes legal
      because the tier moves up to a regulated-posture state.
    signatures_required: [chair, engineer, legal]
    must_be_present: [council_chair, product, legal, governance_engineer]
    anti_patterns_touched: []

  - item_id: i-02
    decision_class: mcp-server-onboarding
    rationale: >
      New MCP server addition plus tool-fence approval plus scope grant.
      Chapter 3's mcp-server-onboarding row is the direct match;
      sponsors are governance engineer plus platform engineer. Legal
      is not required because the fence does not touch regulatory
      posture (no new personal-data category, no new jurisdiction, no
      new autonomous execution scope).
    signatures_required: [chair, engineer]
    must_be_present: [council_chair, governance_engineer, platform_engineer, security]
    anti_patterns_touched: []

  - item_id: i-03
    decision_class: vendor-renewal
    rationale: >
      Renewal of an existing vendor at the same attestation tier with
      an unchanged scope grant and jurisdiction set. Chapter 3's
      vendor-renewal row applies; legal countersignature is not
      required because regulatory posture is unaffected by this
      renewal.
    signatures_required: [chair, engineer]
    must_be_present: [council_chair, governance_engineer, procurement, security]
    anti_patterns_touched: []

  - item_id: i-04
    decision_class: incident-risk-acceptance
    rationale: >
      Residual-risk acceptance after an RCA; chapter 3's
      incident-risk-acceptance row applies. The stem notes regulatory
      posture is unaffected, so legal countersignature is not strictly
      required — but chapter 3 names legal as must-be-present for the
      class, and the operating default is to include legal in the
      signature set when the decision is a residual-risk-acceptance.
      A conservative authoring choice includes legal.
    signatures_required: [chair, engineer, legal]
    must_be_present: [council_chair, product, legal, security, governance_engineer]
    anti_patterns_touched: []

  - item_id: i-05
    decision_class: gap-remediation-prioritisation
    rationale: >
      Ordering of gap closure from the mod-311 crosswalk is exactly
      the gap-remediation-prioritisation class. The two 2028
      deferrals touch EU AI Act Article 15 cybersecurity — regulatory
      posture — so legal countersignature is required.
    signatures_required: [chair, engineer, legal]
    must_be_present: [council_chair, governance_engineer, legal]
    anti_patterns_touched: []

  - item_id: i-06
    decision_class: decommission
    rationale: >
      Retiring an MCP server plus credential revocation plus SCIM
      deprovisioning plus inventory-row closure is the decommission
      class. Chapter 3 names legal as required for retention
      disposition at decommission.
    signatures_required: [chair, engineer, legal]
    must_be_present: [council_chair, product, governance_engineer, legal]
    anti_patterns_touched: []

  - item_id: i-07
    decision_class: not-council-worthy
    rationale: >
      The weekly analyst intake-summary is routine programme
      operation under chapter 5's handoff contract — the artefact
      lands in the governance repository on cadence; no council
      decision is required. Routing it to the council surfaces the
      chapter-3 anti-pattern of over-escalation (the council is not
      a review body for every programme artefact).
    signatures_required: []
    must_be_present: []
    anti_patterns_touched: []

  - item_id: i-08
    decision_class: needs-reclassification
    rationale: >
      The team cannot decide which of two existing classes applies
      (tier-escalation vs mcp-server-onboarding) and has proposed a
      new 'scope-tweak' class. Chapter 3 is explicit: "Seven decision
      classes become fourteen" is the anti-pattern to resist; add
      new classes deliberately in a programme-record refresh, not
      ad-hoc. The correct motion is to route the item back to the
      programme owner for decomposition — most likely into a
      tier-escalation one-pager (the action is autonomous write, so
      the tier changes) with an mcp-server-onboarding or scope-grant
      side-note.
    signatures_required: []
    must_be_present: []
    anti_patterns_touched:
      - "Seven decision classes become fourteen"
      - "Engineer-votes-on-the-decision (if engineer unilaterally invents)"
# ---------------- END SOLUTION ----------------
```

**Checkpoint.** `triage/worksheet.yaml` names one of {six classes, `not-council-worthy`, `needs-reclassification`} for each item with a chapter-3 citation, pins the signature set (legal only when regulatory posture is touched), and flags the two items that exercise chapter-3 anti-patterns.

---

## Step 4 — Write the one-pager-stub classifier

Save `stubs/classify.py`. The classifier reads the worksheet and emits a one-pager stub per item, with the signature slots pre-filled against chapter-3's three-signature discipline. For `not-council-worthy` and `needs-reclassification`, the classifier emits a routing note instead of a one-pager stub.

```python
#!/usr/bin/env python3
"""Chapter-3 decision-class → one-pager stub classifier.

Reads triage/worksheet.yaml and writes stubs/one-pagers/<item-id>.md for
each council-worthy item with the chapter-3 signature set pre-filled,
plus stubs/routing.md for items the classifier routes away from the
council.
"""
import json
import sys
from pathlib import Path

try:
    import yaml  # type: ignore
except ImportError:
    sys.stderr.write(
        "PyYAML not available. Install it or convert worksheet.yaml to JSON.\n"
    )
    yaml = None

HERE = Path(__file__).resolve().parent.parent
WORKSHEET = HERE / "triage" / "worksheet.yaml"
STUBS = HERE / "stubs" / "one-pagers"
ROUTING = HERE / "stubs" / "routing.md"

SIX_CLASSES = {
    "tier-escalation",
    "mcp-server-onboarding",
    "vendor-renewal",
    "incident-risk-acceptance",
    "gap-remediation-prioritisation",
    "decommission",
}

ONE_PAGER_TEMPLATE = """\
# Council one-pager — {item_id} — {short_title}

**Decision class:** {decision_class}

**Prepared by:** ai-agent-governance-engineer (stub)
**Signatures required by chapter 3:** {sigs}
**Must be present:** {present}

## The ask (one sentence)

<fill: one-sentence proposal; must not contain 'approve' — the one-pager
is neutral evidence per chapter 3.>

## Why now

<fill: trigger — business, regulatory, incident finding, deadline.>

## Current state (as evidence)

| Surface | State today | Reference |
|---|---|---|
| Identity | <mod-302 artefact pointer> | <ref> |
| Authorization | <mod-303 pointer> | <ref> |
| Tool use | <mod-304 pointer> | <ref> |
| Oversight | <mod-306 pointer> | <ref> |
| Audit | <mod-308 pointer> | <ref> |
| Incident | <mod-309 pointer> | <ref> |

## Proposed change

<fill: diff per surface.>

## Tradeoff and alternatives

- Alternative A — <conservative>.
- Alternative B — <proposed>.
- Alternative C — <aggressive>.

<Engineer recommendation: present only when technical, never the
business / legal decision itself.>

## Regulatory posture

<fill: mod-311 crosswalk cells the decision touches; mark
`evidence-provided-pending-legal-review` where applicable.>

## Decision-log entry stub

```yaml
decision_log_entry:
  item_id: {item_id}
  decision_class: {decision_class}
  status: pending
  decision: null
  conditions: []
  dissenting_voices: []
  sign_off:
{sign_off_block}
```
"""

ROUTING_TEMPLATE = """\
# Routing — {item_id} — {short_title}

**Classification result:** {decision_class}

**Rationale:** {rationale}

**Next action:** {next_action}
"""


def sign_off_block(sigs):
    lines = ["    chair_signature: null"]
    if "engineer" in sigs:
        lines.append("    engineer_countersignature: null")
    if "legal" in sigs:
        lines.append("    legal_countersignature: null    # regulatory posture touched")
    return "\n".join(lines)


def load_yaml(path):
    text = path.read_text()
    if yaml:
        return yaml.safe_load(text)
    return json.loads(text)


def main():
    STUBS.mkdir(parents=True, exist_ok=True)
    worksheet = load_yaml(WORKSHEET)
    routing_lines = []
    stubs_written = 0
    for entry in worksheet["triage"]:
        item_id = entry["item_id"]
        dc = entry["decision_class"]
        sigs = entry.get("signatures_required", [])
        present = entry.get("must_be_present", [])
        if dc in SIX_CLASSES:
            # Chapter-3 rule: engineer countersignature is always required on
            # a decision-log entry (operating-owner attestation). Reject a
            # signature set lacking it.
            if "chair" not in sigs or "engineer" not in sigs:
                sys.stderr.write(
                    f"[reject] {item_id}: chair + engineer signatures are the "
                    "minimum for any council-worthy class (chapter 3 three-"
                    "signature discipline).\n"
                )
                sys.exit(2)
            path = STUBS / f"{item_id}.md"
            path.write_text(ONE_PAGER_TEMPLATE.format(
                item_id=item_id,
                short_title="<from items/descriptions.yaml>",
                decision_class=dc,
                sigs=", ".join(sigs),
                present=", ".join(present) or "<fill from chapter-3 table>",
                sign_off_block=sign_off_block(sigs),
            ))
            stubs_written += 1
        else:
            next_action = (
                "Route to the analyst / programme owner; do not add to the "
                "council queue." if dc == "not-council-worthy"
                else "Return to programme owner for decomposition into one or "
                     "more of the six chapter-3 classes. Do NOT invent a "
                     "seventh class ad-hoc."
            )
            routing_lines.append(ROUTING_TEMPLATE.format(
                item_id=item_id,
                short_title="<from items/descriptions.yaml>",
                decision_class=dc,
                rationale=entry.get("rationale", "").strip(),
                next_action=next_action,
            ))
    ROUTING.write_text("\n\n".join(routing_lines) + "\n" if routing_lines else "")
    print(f"one-pager stubs written: {stubs_written} → {STUBS}")
    print(f"routed items          : {len(routing_lines)} → {ROUTING}")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 stubs/classify.py
```

Expected:

```
one-pager stubs written: 6 → .../stubs/one-pagers
routed items          : 2 → .../stubs/routing.md
```

Inspect the generated signature slots:

```bash
grep -H -A1 "sign_off:" stubs/one-pagers/*.md | sed 's|.*/stubs/one-pagers/||'
```

Expected (order may vary, exact `chair_signature: null` and two or three signature lines per file):

```
i-01.md:  sign_off:
i-01.md-    chair_signature: null
--
i-02.md:  sign_off:
i-02.md-    chair_signature: null
--
...
```

Open one of the two-signature stubs and one of the three-signature stubs and verify the slot set matches the worksheet:

```bash
grep -c "legal_countersignature" stubs/one-pagers/i-02.md stubs/one-pagers/i-01.md
```

Expected:

```
stubs/one-pagers/i-02.md:0
stubs/one-pagers/i-01.md:1
```

Look at the routing file for `i-07` and `i-08`:

```bash
cat stubs/routing.md
```

Expected: the two routed items appear, one with `decision_class: not-council-worthy` and one with `decision_class: needs-reclassification`, each with the chapter-3 "do not add to the council queue" and "do not invent a seventh class" next-action lines.

**Checkpoint.** Six one-pager stubs land under `stubs/one-pagers/`, each with the signature slots set to chapter-3's three-signature discipline (two slots when regulatory posture is untouched; three when it is). Two items are routed away from the council with a chapter-3 rationale and a named next action.

---

## Step 5 — Walk the two borderline items manually

The two tricky items are `i-04` (residual-risk acceptance on a non-serious incident) and `i-08` (the "scope-tweak" item). The classifier handled them mechanically from the worksheet, but the authoring reflex is in the judgement calls behind the worksheet lines. Walk each:

### `i-04` — when does legal countersignature attach on an incident-risk-acceptance?

Chapter 3's decision-class table names legal as must-be-present for `incident-risk-acceptance`. The signature-set decision is finer: legal countersignature is required when the decision touches regulatory posture. In `i-04` the stem says "regulatory posture is unaffected." A strict reading would produce a two-signature decision log (chair + engineer). The lab's worksheet chooses the conservative three-signature path because:

- The chapter-3 default for the class names legal as must-be-present; a legal countersignature is the natural operational companion.
- Residual-risk acceptance has downstream effects on the risk register, which chapter 8 names as a shared-vocabulary surface with GRC and audit; leaving legal off the log makes that handoff thinner.
- The three-signature practice is harder to undercut than the two-signature practice; "No counsel countersignature on regulatory-touching decisions" is the anti-pattern chapter 3 names most sharply.

A programme that chooses the strict two-signature path for `i-04` is not wrong; it is less conservative. Record the choice in `notes/why-this-class-not-that.md` below.

### `i-08` — the "scope-tweak" temptation

Chapter 3: "A seventh catch-all class is a sign the taxonomy has broken; raise it as a programme-record refresh item instead." The temptation in `i-08` is to invent `scope-tweak` because the item ambiguously straddles `tier-escalation` and `mcp-server-onboarding`. The right move is to decompose:

- The new autonomous "add a one-line note" action is an autonomous write — that is a tier-escalation (new capability, new blast radius profile however small).
- The new write scope on Zendesk may require an MCP fence update — that is an mcp-server-onboarding or at least a scope-grant decision.

So `i-08` is decomposed into a tier-escalation one-pager with an associated MCP scope-grant decision (which may itself be a lightweight MCP onboarding if the scope is new on the server). Either path uses only the six existing classes. The worksheet marks the item `needs-reclassification` and the classifier routes it back to the programme owner with chapter-3's "do not invent" rule.

**Checkpoint.** You have walked the two borderline items manually and can defend the worksheet entry for each against the chapter-3 rules.

---

## Step 6 — Write the "why this class, not that" note

Save `notes/why-this-class-not-that.md`:

```markdown
# Why this class, not that — chapter-3 triage rules in one page

Six items landed in the six chapter-3 classes; two items did not. Three
chapter-3 anti-patterns were rehearsed by the drill.

## The clean six — one-sentence rationale per class

- **i-01 → tier-escalation.** New autonomous capability on an agent;
  the tier record moves up; counsel question open on Article 22.
- **i-02 → mcp-server-onboarding.** New MCP server plus tool-fence
  plus scope grant; no regulatory-posture shift (no new personal-data
  category, no new jurisdiction, no new execution scope).
- **i-03 → vendor-renewal.** Same attestation tier, same scope grant,
  same jurisdiction; regulatory posture unaffected.
- **i-04 → incident-risk-acceptance.** Residual-risk acceptance after
  RCA; legal countersign optional by strict reading but conservative
  authoring includes it.
- **i-05 → gap-remediation-prioritisation.** Ordering of gap closure
  from the mod-311 crosswalk; two 2028 deferrals touch Article 15
  cybersecurity, so legal countersignature is required.
- **i-06 → decommission.** Retire an MCP server plus credential
  revocation plus inventory-row closure; legal required for
  retention disposition.

## The two routed items

- **i-07 → not-council-worthy.** Weekly analyst intake-summary is
  routine programme operation under the chapter-5 handoff contract;
  the council is not a review body for every programme artefact.
  Routing it upstream wastes council bandwidth and dilutes the
  decision-making altitude.
- **i-08 → needs-reclassification.** Decompose into a tier-escalation
  (new autonomous write) plus — if the MCP fence requires it — a
  scope-grant / lightweight mcp-server-onboarding. Chapter 3's
  "Seven decision classes become fourteen" anti-pattern is the rule
  that refuses the "scope-tweak" invention.

## Three signature-set rules

1. **Chair signature is always required.** The chair's signature is
   the record that the decision was made in the meeting.
2. **Engineer countersignature is always required on a council-worthy
   decision.** The operating-owner attestation that the entry
   accurately records what the council decided is non-optional.
3. **Legal countersignature attaches when regulatory posture is
   touched.** Tier escalations that cross a regulated-posture line,
   gap remediations that touch a regulatory crosswalk cell,
   decommissions that touch retention disposition, incident
   acceptances with downstream risk-register implications — each
   of these pulls legal onto the signature list. The anti-pattern
   "No counsel countersignature on regulatory-touching decisions"
   is the rule the three-signature discipline exists to prevent.

## Three next actions the triage pushes

- For every council-worthy item, run the signature set *before* the
  pre-read lands at T−7 — missing the legal countersignature at the
  meeting is the T+5 friction mode.
- For every routed item, record the rationale in the programme-owner
  log; "the council is not a review body for routine operation" is
  a defence the team will restate across multiple cycles.
- For every "I can't decide which class" moment, decompose into one
  or more of the six classes rather than invent a seventh. Chapter 3
  is explicit: add new classes deliberately in a programme-record
  refresh, not ad-hoc.

The chapter-3 rule the triage enforces: "The council operates against
six decision classes. A seventh is a sign the taxonomy needs explicit
extension, not silent drift."
```

**Checkpoint.** `notes/why-this-class-not-that.md` names the six clean classifications, the two routed items, the three signature-set rules, and the three next actions the triage pushes into the authoring workflow.

---

## Final checkpoint

You now have:

1. **A canned council-item set** (`items/descriptions.yaml`) — eight items drawn to exercise each of the six chapter-3 decision classes plus one not-council-worthy item plus one needs-reclassification item.
2. **A triage worksheet** (`triage/worksheet.yaml`) — one entry per item with decision class, signature set, must-be-present roster, and any anti-patterns surfaced.
3. **A one-pager-stub classifier** (`stubs/classify.py`) — emits one-pager stubs under `stubs/one-pagers/` with the signature slots pre-filled per chapter 3's three-signature discipline, and routes non-council-worthy items into `stubs/routing.md`.
4. **A manual walk of the two borderline items** — `i-04` (conservative three-signature path on an incident risk-acceptance) and `i-08` (decomposition instead of a seventh class).
5. **A "why this class, not that" note** (`notes/why-this-class-not-that.md`) — the chapter-3 discipline pinned to this specific drill.

**What to do with the output.** Keep `~/lab-312-02/` as the reflex-builder for exercise-02. When you author the real council-cycle bundle for the 2026-12-18 meeting, run every open item through the classifier *before* the pre-read deck freezes — the classifier's signature set drives which countersignature paths you line up with the chair, the engineer, and legal. The `classify.py` script is intended to be dropped into the exercise's `verify/` directory with the worksheet input swapped for the real open-item slate.

**Substitution table (what is synthetic vs. what would be real).**

| Lab artefact | Synthetic in this lab | Real in exercise-02 |
|---|---|---|
| Item descriptions | plain-English stems from chapter 3 examples | drawn from the open-item slate for the real meeting |
| Decision-class choice | triage against the worksheet | triage against the real item facts under council pre-read pressure |
| Signature slots | pre-filled but unsigned | populated with chair / engineer / legal ES256 signatures at T+5 |
| Routing | 2 items routed away | real routing lands as programme-owner-log entries and council-queue removals |
| Must-be-present list | from chapter-3 table | matched against the meeting attendance record |

**Stretch (optional, not evaluated).**

- Extend `classify.py` to emit the chapter-3 decision-log-entry stub (not just the one-pager stub) with the `rationale`, `conditions`, `dissenting_voices`, and `review_triggers` blocks pre-populated as empty lists. The classifier then produces both halves of the T+5 artefact pair for each council-worthy item.
- Add a ninth synthetic item that is a tier-*down* (a tier-1 agent whose scope has been narrowed, going to tier 2). Confirm the classifier reads it as `tier-escalation` (chapter 3's row covers "tier change — up or down") and that the signature set still carries legal because the regulatory posture is still touched.
- Add a tenth synthetic item that requires both `mcp-server-onboarding` and `vendor-renewal` in the same cycle (the Stripe MCP server is onboarded *and* its attestation tier is simultaneously being renewed). Decide whether to produce one combined one-pager or two separate ones; chapter 3's one-item-one-one-pager rule argues for two.
- Wire the classifier's output into lab-01's cadence ledger: the council-briefing cadence's `output_artefacts_observed` list carries one entry per signed decision-log entry; confirm lab-01's gate accepts the cadence fire only when all six council-worthy items from this lab produce signed stubs at T+5.
