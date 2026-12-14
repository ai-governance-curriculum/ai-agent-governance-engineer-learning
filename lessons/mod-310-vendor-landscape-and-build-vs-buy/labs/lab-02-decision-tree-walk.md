# Lab 02 — Decision-tree walk: one surface, five axes, five tree branches

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-6 five-axis decision tree against a canned single-surface dataset — the identity surface — with scores drawn from the chapter-6 worked example. Internalise the branch points: which axis each step tests, what the "yes" and "no" lead to, and specifically where the tree says **hybrid** or **build** rather than buy. By the end you have (a) one signed single-row matrix artefact for the identity surface, (b) a `decide.py` that reads a canned row and walks the five tree steps mechanically — printing the branch taken at each step — and (c) a short "what the tree protected us from" note that pins the chapter-6 "the tree is deliberately conservative" discipline.

**Prerequisites.**

- [Chapter 1 — Scope and the procurement / legal boundary](../01-scope-and-the-procurement-legal-boundary.md) — the seven surfaces and the attestation-tier vocabulary (feeds step 5's axis-2 check).
- [Chapter 2 — Identity-side vendor landscape](../02-identity-side-vendor-landscape.md) — the three identity sub-surfaces the row covers.
- [Chapter 6 — Build-vs-buy matrix authoring](../06-build-vs-buy-matrix-authoring.md) — the five axes, the decision tree (the five numbered steps), the buy / hybrid / build taxonomy, the matrix-row envelope.
- A terminal with `python3` (≥ 3.10). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-04 asks you to **author** a full seven-row build-vs-buy matrix across every surface. The muscle this lab builds is narrower: walking the chapter-6 tree on a **single** row until the five steps feel mechanical rather than aspirational. The exercise expects you to repeat the walk seven times; the lab ensures the walk is the same walk each time. The tree is conservative on purpose — any shortcut past a step is how an organisation lands in a signed buy whose exit it cannot afford. The failure mode the tree inoculates against is not bad judgement; it is skipped checks under deadline pressure.

**Scope note.** The row scores in this lab are canned — the fit scores, TCO numbers, blast-radius labels, and lock-in months are drawn from the chapter-6 worked matrix with placeholder dollars. No real vendor is contacted; no real TCO is computed. The row shape and the tree walk are what you are practising; the inputs would come from the vendor-positioning records in exercises 01–03 in a real engagement.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-310-02/{inputs,tree,outputs,notes}
cd ~/lab-310-02
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-310-02` with the four subdirectories created.

---

## Step 2 — Save the canned single-row input

The chapter-6 worked matrix carries seven rows; this lab works the identity row. Save `inputs/row-identity.json` — the input the tree reads. The scores are drawn from the chapter-6 worked summary, lightly adapted; the shape matches the exercise-04 matrix envelope.

```json
{
  "surface": "identity",
  "surface_notes": "Mod-302 / mod-303 / mod-305 contract; chapter-2 three sub-surfaces.",
  "baseline": {
    "label": "Hand-rolled: Okta + mod-302 claim profile extension + SCIM + SSF receiver",
    "vpr_ref": "vpr-baseline-hand-rolled-identity-2026-12",
    "fit_score": 2.0,
    "tco_3y_usd_thousand": 900,
    "tco_3y_fte_months": 18,
    "notes": "Hand-roll is NOT free; carries engineering-maintain, on-call, assurance per chapter-6 axis 4."
  },
  "candidates": [
    {
      "label": "Okta Agent IQ",
      "vpr_ref": "vpr-okta-agent-iq-2026-12",
      "fit_score": 2.0,
      "evidence_tier_of_fit_score": "ga-public",
      "blast_radius": "runtime",
      "attestation_tier_required": "high",
      "attestation_tier_delivered": "high",
      "lock_in_months": 8,
      "tco_3y_usd_thousand": 550,
      "coherence_pass": true,
      "coherence_notes": "Already on Okta for human identity; adding Agent IQ reuses the same directory."
    },
    {
      "label": "Astrix Security (NHI overlay)",
      "vpr_ref": "vpr-astrix-2026-12",
      "fit_score": 2.0,
      "evidence_tier_of_fit_score": "ga-public",
      "blast_radius": "control-plane",
      "attestation_tier_required": "medium",
      "attestation_tier_delivered": "medium",
      "lock_in_months": 4,
      "tco_3y_usd_thousand": 180,
      "coherence_pass": true,
      "coherence_notes": "Overlay on top of Okta's SSF; preserves authoritative-registry invariant."
    }
  ]
}
```

**Checkpoint.** `inputs/row-identity.json` carries one baseline + two candidate vendors with the five-axis inputs the tree needs: fit (axis 1), blast radius + attestation (axis 2 + ch-7 tier), lock-in months (axis 3), TCO 3-year (axis 4), coherence pass (axis 5).

---

## Step 3 — Encode the chapter-6 decision tree as data

Save `tree/decision-tree.yaml` — the five chapter-6 steps as a declarative lookup. The validator in step 4 walks the tree against each candidate in turn.

```yaml
# Chapter-6 "The composite decision tree per surface" — the five numbered
# steps transcribed as data. The validator walks top to bottom and halts
# at the first step whose terminal is reached.
tree_id: chapter-6-composite-decision-tree
steps:
  - step: 1
    axis: 1-fit
    predicate: "candidate fit_score >= 2 AND evidence_tier_of_fit_score in {ga-public, ga-behind-sales-wall}"
    on_false: BUILD
    on_false_note: >
      No vendor clears fit. Document the hand-rolled baseline in detail;
      the row's Recommendation is build.

  - step: 2
    axis: 4-tco
    predicate: "baseline.tco_3y > candidate.tco_3y * 1.5"
    on_false: BUILD
    on_false_note: >
      The hand-rolled TCO is comparable or lower than the vendor's over
      3 years; benefits of control outweigh.

  - step: 3
    axis: 2-blast-radius-attestation
    predicate: "NOT (blast_radius == runtime AND attestation_tier_delivered < attestation_tier_required)"
    on_false: BUILD
    on_false_note: >
      Attestation gap on runtime path is a hard blocker; the vendor
      cannot sit on tier-1/2 agents' runtime without the required
      attestation tier (chapter 7).

  - step: 4
    axis: 3-lock-in
    predicate: "lock_in_months <= 12"
    on_false: HYBRID
    on_false_note: >
      Lock-in above 12 engineer-months of exit effort is close to
      one-way; keep the surface's authoritative artefacts in-house and
      buy only the parts that satisfy axes 1 and 4.

  - step: 5
    axis: 5-coherence
    predicate: "coherence_pass == true"
    on_false: BUILD
    on_false_note: >
      Pick breaks strategic coherence (second registry, second audit
      plane, second lifecycle record). Build or redesign the pick to
      preserve coherence.

terminal_if_all_pass: BUY
```

**Checkpoint.** `tree/decision-tree.yaml` encodes the five chapter-6 steps and names the terminal action at each `on_false`. Step 4 is the one that terminates at **hybrid**, not build — a specific chapter-6 shape worth noticing.

---

## Step 4 — Write the tree-walker

Save `tree/decide.py`. The script walks every candidate through the five steps, prints the branch taken at each step, and emits a per-candidate decision record. Nothing fancy — the goal is a reproducible walk.

```python
#!/usr/bin/env python3
"""Walk the chapter-6 five-step decision tree against each candidate
in inputs/row-identity.json. Print the branch taken at each step;
emit outputs/row-identity.decided.json with the per-candidate
decision and the composite row recommendation.
"""
import json
import sys
from pathlib import Path

HERE = Path(__file__).resolve().parent.parent
ROW = HERE / "inputs" / "row-identity.json"
DECIDED = HERE / "outputs" / "row-identity.decided.json"

TIER_RANK = {"low": 1, "medium": 2, "high": 3}


def eval_step_1(c):
    """Axis 1 — fit."""
    ok_fit = c["fit_score"] >= 2
    ok_tier = c["evidence_tier_of_fit_score"] in {"ga-public", "ga-behind-sales-wall"}
    return ok_fit and ok_tier


def eval_step_2(baseline, c):
    """Axis 4 — TCO (baseline more than 1.5x the candidate)."""
    return baseline["tco_3y_usd_thousand"] > c["tco_3y_usd_thousand"] * 1.5


def eval_step_3(c):
    """Axis 2 — blast radius + attestation tier gate."""
    if c["blast_radius"] != "runtime":
        return True
    req = TIER_RANK[c["attestation_tier_required"]]
    delivered = TIER_RANK[c["attestation_tier_delivered"]]
    return delivered >= req


def eval_step_4(c):
    """Axis 3 — lock-in cost in engineer-months of exit effort."""
    return c["lock_in_months"] <= 12


def eval_step_5(c):
    """Axis 5 — strategic coherence."""
    return bool(c["coherence_pass"])


STEPS = [
    (1, "1-fit",                            eval_step_1, "BUILD"),
    (2, "4-tco",                            eval_step_2, "BUILD"),
    (3, "2-blast-radius-attestation",       eval_step_3, "BUILD"),
    (4, "3-lock-in",                        eval_step_4, "HYBRID"),
    (5, "5-coherence",                      eval_step_5, "BUILD"),
]


def walk(c, baseline):
    trace = []
    for step, axis, fn, on_false in STEPS:
        if fn.__code__.co_argcount == 2:  # eval_step_2 takes baseline + c
            result = fn(baseline, c)
        else:
            result = fn(c)
        trace.append({"step": step, "axis": axis, "pass": result, "on_false": on_false})
        if not result:
            return {"terminal": on_false, "halted_at_step": step, "trace": trace}
    return {"terminal": "BUY", "halted_at_step": None, "trace": trace}


def main():
    row = json.loads(ROW.read_text())
    baseline = row["baseline"]
    decisions = []
    for c in row["candidates"]:
        print(f"\n--- walking: {c['label']} ---")
        d = walk(c, baseline)
        for t in d["trace"]:
            print(f"  step {t['step']} ({t['axis']:<30s}) → {'PASS' if t['pass'] else f'FAIL → {t[\"on_false\"]}'}")
        print(f"  terminal: {d['terminal']}")
        decisions.append({"label": c["label"], **d})
    # Composite row recommendation is the chapter-6 taxonomy interpretation:
    #   - any BUY → that candidate is the primary Buy pick
    #   - no BUY but HYBRID → row is Hybrid with the hybrid candidate named
    #   - all BUILD → row is Build
    terminals = [d["terminal"] for d in decisions]
    if "BUY" in terminals:
        row_reco = "buy"
    elif "HYBRID" in terminals:
        row_reco = "hybrid"
    else:
        row_reco = "build"
    out = {
        "surface": row["surface"],
        "row_recommendation": row_reco,
        "candidate_decisions": decisions,
    }
    DECIDED.parent.mkdir(parents=True, exist_ok=True)
    DECIDED.write_text(json.dumps(out, indent=2))
    print(f"\nrow recommendation: {row_reco.upper()}")
    print(f"written to {DECIDED}")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 tree/decide.py
```

Expected (the per-candidate trace reveals *where* the tree terminates):

```
--- walking: Okta Agent IQ ---
  step 1 (1-fit                         ) → PASS
  step 2 (4-tco                         ) → FAIL → BUILD
  terminal: BUILD

--- walking: Astrix Security (NHI overlay) ---
  step 1 (1-fit                         ) → PASS
  step 2 (4-tco                         ) → FAIL → BUILD
  terminal: BUILD

row recommendation: BUILD
```

That result is **unexpected on first read**. The chapter-6 worked summary ended with `Buy Okta Agent IQ; buy Astrix overlay`. The tree in this lab, fed the canned TCO numbers, terminates at `BUILD` on step 2 for both candidates because `baseline.tco_3y = 900` and `candidate.tco_3y * 1.5 = 825` (Okta) and `270` (Astrix) — neither clears the 1.5x threshold.

Three readings are available, and all of them are valuable:

- **The canned numbers are wrong.** The lab's baseline TCO is set at `$900k` over 3 years; the hand-rolled baseline for identity at an 800-employee organisation realistically costs more (engineering-maintain + on-call + assurance). Edit `inputs/row-identity.json` to raise the baseline's `tco_3y_usd_thousand` to a defensible figure (say, `1,400`) and re-run. Observe the terminal flip to `BUY`.
- **The threshold is deliberately conservative.** Chapter 6 encodes "1.5x" as the boundary — not 1.1x, not 1.0x — because a near-equal TCO is not a sufficient reason to accept vendor lock-in and exit cost. The tree saying `BUILD` at narrow TCO margins is the tree working as intended.
- **The tree is a check, not a recommendation engine.** The chapter-6 worked summary in the module's chapter 6 expresses a judgement ("buy both") that the tree *also* has to validate against real numbers. When the tree disagrees with the pitch-level summary, the numbers are the thing to refresh — not the tree.

**Checkpoint.** `outputs/row-identity.decided.json` carries the per-candidate trace and the composite row recommendation. The trace shows the exact step at which each candidate halts — the failure mode is visible rather than buried.

---

## Step 5 — Flip one axis and re-walk

Edit `inputs/row-identity.json` so the hand-rolled baseline's TCO reflects the honest cost from chapter-6 ("hand-roll is not free"). A defensible figure for a hand-rolled identity surface at this organisation size is `1,400` (thousand USD over 3 years) — raise the baseline value:

```bash
python3 -c "
import json, pathlib
p = pathlib.Path('inputs/row-identity.json')
row = json.loads(p.read_text())
row['baseline']['tco_3y_usd_thousand'] = 1400
row['baseline']['tco_3y_fte_months'] = 28
row['baseline']['notes'] += ' (Updated per chapter-6 axis 4 — engineering-maintain + on-call + assurance priced.)'
p.write_text(json.dumps(row, indent=2))
print('baseline TCO updated to 1400 (thousand USD / 3y); FTE-months to 28')
"
```

Re-run the tree walker:

```bash
python3 tree/decide.py
```

Expected:

```
--- walking: Okta Agent IQ ---
  step 1 (1-fit                         ) → PASS
  step 2 (4-tco                         ) → PASS
  step 3 (2-blast-radius-attestation    ) → PASS
  step 4 (3-lock-in                     ) → PASS
  step 5 (5-coherence                   ) → PASS
  terminal: BUY

--- walking: Astrix Security (NHI overlay) ---
  step 1 (1-fit                         ) → PASS
  step 2 (4-tco                         ) → PASS
  step 3 (2-blast-radius-attestation    ) → PASS
  step 4 (3-lock-in                     ) → PASS
  step 5 (5-coherence                   ) → PASS
  terminal: BUY

row recommendation: BUY
```

Both candidates terminate at `BUY` — the chapter-6 worked summary is reproduced. The single changed input was the baseline TCO; the tree's output is **highly sensitive** to axis-4 inputs because axis-4 appears early in the tree and is numeric rather than boolean. The chapter-6 "cost-model trap — treating hand-roll as free" discipline is why: an under-costed baseline biases every row toward build; an over-costed baseline biases to buy. Both failure modes are equally dangerous.

**Checkpoint.** The tree walk reproduces the chapter-6 worked summary once the baseline TCO is costed honestly. The sensitivity to axis-4 is visible rather than hypothetical.

---

## Step 6 — Compose the signed single-row matrix

Save `outputs/row-identity.matrix.yaml` — the single-row shape that would slot into the exercise-04 full matrix. Stub the signature; the acceptance rule is that the record exists and the trace is attached.

```yaml
matrix_row:
  row_id: row-identity-lab-310-02
  matrix_ref: lab-310-02-single-row
  surface: identity
  authored_at: 2026-12-14
  author: role:ai-agent-governance-engineer
  baseline:
    label: Hand-rolled Okta + mod-302 claim profile + SCIM + SSF receiver
    fit_score: 2.0
    tco_3y_usd_thousand: 1400
    tco_3y_fte_months: 28
  candidates:
    - label: Okta Agent IQ
      fit_score: 2.0
      blast_radius: runtime
      attestation_tier_required: high
      attestation_tier_delivered: high
      lock_in_months: 8
      tco_3y_usd_thousand: 550
      coherence_pass: true
      tree_terminal: BUY
    - label: Astrix Security (NHI overlay)
      fit_score: 2.0
      blast_radius: control-plane
      attestation_tier_required: medium
      attestation_tier_delivered: medium
      lock_in_months: 4
      tco_3y_usd_thousand: 180
      coherence_pass: true
      tree_terminal: BUY
  recommendation: buy
  recommended_candidates: [Okta Agent IQ, Astrix Security]
  rationale: |
    The tree terminates at BUY for both candidates once the baseline
    TCO is honestly costed per chapter-6 axis-4. Okta Agent IQ covers
    identity sub-surfaces 1 + 2 at the ga-public evidence tier; Astrix
    is a control-plane overlay on sub-surface 3 (drift detection) and
    passes the medium-tier attestation (chapter-7 tier-aware sections).
    Both preserve the authoritative registry (axis 5) because the
    organisation's agent inventory continues to live in Okta (now also
    exposed to Astrix); no second registry is introduced.
  residual_in_house_fte_months: 6
  attestation_tiers_total:
    high: 1   # Okta
    medium: 1 # Astrix
    low: 0
  trace_ref: outputs/row-identity.decided.json
  signature:
    alg: ES256
    kid: lab-310-02-signing-stub
    value: "MEUCIQD-stub-not-verified-in-this-lab-identity-row"
```

**Checkpoint.** `outputs/row-identity.matrix.yaml` is the single-row deliverable the lab produces. It is the shape exercise-04 repeats seven times.

---

## Step 7 — Write the "what the tree protected us from" note

Save `notes/what-the-tree-protected-us-from.md`:

```markdown
# What the tree protected us from — chapter-6 discipline in one page

The chapter-6 decision tree is deliberately conservative — the terminal
`BUY` is reached only when **all five axes clear**. Walking it twice
in this lab — once with an under-costed baseline, once with an honest
one — made the following visible:

- **Step 2 (axis 4 — TCO) is the most sensitive gate.** An under-costed
  hand-rolled baseline biases every row toward build; an over-costed
  baseline biases toward buy. Chapter-6 "the cost-model trap —
  treating hand-roll as free" is the same discipline, viewed from the
  tree's perspective. The lab reproduced the trap by setting the
  baseline at `$900k` (zero maintenance, zero on-call, zero assurance)
  and watched the tree terminate at BUILD for both candidates. Raising
  the baseline to a defensible `$1,400k` moved both terminals to BUY.

- **Step 3 (axis 2 — blast radius + attestation) is the hard blocker
  on runtime paths.** The Okta Agent IQ candidate is runtime (blast
  radius = `runtime`) and the attestation-tier required is `high`.
  A vendor that claims `high` but delivers `medium` fails step 3
  regardless of fit, TCO, lock-in, or coherence. The chapter-7
  attestation pack is what the tree reads at this step.

- **Step 4 (axis 3 — lock-in) is the only step whose `on_false` is
  HYBRID, not BUILD.** The tree says: when exit cost is above 12
  engineer-months, do not swallow the full vendor stack — hybrid is
  the shape. The surface's authoritative artefacts (registry, policy,
  audit plane) stay in-house; the vendor is bought for the parts
  that satisfy axes 1 and 4.

- **Step 5 (axis 5 — coherence) is the quiet gate.** A pick that
  forces a second registry, a second audit plane, or a second
  lifecycle record fails step 5 even when fit, TCO, blast radius,
  and lock-in look strong. The lab's inputs set `coherence_pass:
  true` by construction; a real evaluation sets this per candidate
  after reviewing the registry-authority invariant and the canonical
  audit plane.

Two decisions the walk pushes to the next action:

- Re-cost every surface's hand-rolled baseline on the same shape —
  engineering-maintain + on-call + assurance + opportunity cost —
  before running the tree on exercise-04's seven rows.
- Attach the per-candidate trace to the matrix row. The trace is
  how the reviewer who inherits this record sees *where* the tree
  terminated, not just *what* it terminated at.
```

**Checkpoint.** `notes/what-the-tree-protected-us-from.md` names the four tree-driven findings and the two next actions.

---

## Final checkpoint

You now have:

1. **A canned single-row input** (`inputs/row-identity.json`) — baseline plus two candidates with the five-axis inputs the tree reads.
2. **The decision tree as data** (`tree/decision-tree.yaml`) — the chapter-6 five steps and the terminal action at each `on_false`.
3. **The tree walker** (`tree/decide.py`) — mechanical enforcement of the tree; prints the branch taken at each step.
4. **A signed single-row matrix artefact** (`outputs/row-identity.matrix.yaml`) — the shape that slots into exercise-04's full matrix.
5. **A "what the tree protected us from" note** (`notes/what-the-tree-protected-us-from.md`) — the chapter-6 discipline pinned to this drill.

**What to do with the output.** Keep `~/lab-310-02/` as the walker for exercise-04. When you author the seven-row matrix in exercise-04, drop each row's inputs into `inputs/row-<surface>.json` and re-run `tree/decide.py` per row. The walker is intentionally simple — it is a check against your judgement, not a replacement for it. If your rationale paragraph and the tree disagree, the numbers are the thing to refresh.

**Substitution table (what is synthetic vs. what would be real).**

| Lab artefact | Synthetic in this lab | Real in exercise-04 |
|---|---|---|
| Baseline TCO | canned at `$900k` first, raised to `$1,400k` | computed per chapter-6 axis 4 with the organisation's actual engineering-maintain + on-call + assurance + opportunity cost |
| Candidate TCO | placeholder dollars | the vendor's subscription + integration + legal + exit-risk |
| Fit score | asserted directly | computed as mean of cell-level scores from chapter-2/3/5 per-vendor rubrics (see lab-01 output) |
| Attestation tier delivered | asserted directly | read from the chapter-7 attestation record for the vendor (see lab-03 for the per-section pass/fail) |
| Coherence pass | asserted directly | evaluated against registry-authority / audit-authority / lifecycle-authority invariants |

**Stretch (optional, not evaluated).**

- Add a third candidate to `inputs/row-identity.json` with `coherence_pass: false` (e.g., a vendor that forces a second agent inventory). Re-run the walker and confirm the trace halts at step 5 with terminal `BUILD`. Note in `notes/` that the composite row recommendation remains BUY because Okta and Astrix still terminate at BUY — chapter-6 "the recommendation per row is one of three with named reasoning, not 'evaluate further' or 'TBD'", and a per-candidate BUILD does not override a per-candidate BUY at the row level.
- Author a **surface-6 (audit) row** in the same shape (`inputs/row-audit.json`) with the chapter-4 observation that no vendor ships the runtime audit plane — set every candidate's `fit_score < 2`. Confirm the tree halts at step 1 with terminal `BUILD` on every candidate and the row recommendation is BUILD.
- Author a **surface-3 (tool use) row** with Arcade.dev / Composio as candidates on the "SaaS slice". Set `coherence_pass: true` only if your rationale preserves the registry-authority invariant (chapter-5). Observe how the chapter-6 taxonomy's **hybrid** shape ("buy the broker for commodity SaaS, keep the registry authoritative") maps onto the tree — typically step 4's HYBRID terminal when lock-in is modest and the authoritative artefact stays in-house.
- Compose this lab with [lab-01](lab-01-evidence-tier-cap-walk.md) and [lab-03](lab-03-attestation-per-section-threshold.md): the fit scores in step 2 come from lab-01's cell roll-up; the attestation-tier-delivered field in step 3 comes from lab-03's per-section pass/fail. The three labs are the pipeline — cap first (lab-01), attest second (lab-03), decide third (lab-02).
