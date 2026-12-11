# Lab 01 — Four-axis scoring and the max-rule on the wire

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-2 four-axis rubric on the module's canonical running example, `billing-assist-01`, then inject six surgical mutations (fence add of a write tool, scheduled-trigger shift, retrieval-index change that pulls in special-category data, autonomy loosening, capability-floor update from upstream, blast-radius expansion) and watch the tier move under the max rule. Build reflexive familiarity with (a) scoring **against the fence, not usage**, (b) the **min-of-band-numbers** aggregation, and (c) the five chapter-2 re-classification triggers. By the end you have the muscle memory the exercises sit on top of — and a pure-Python aggregator you can reuse.

**Prerequisites.**

- Chapter 02 — *The four-axis classification scheme* (the whole chapter; this lab is its hands-on companion).
- Chapter 04 — for the capability-floor-update trigger mutation (mut-05).
- Chapter 07 — for the re-classification-trigger vocabulary this lab's mutations exercise.
- A terminal with `python3` (≥ 3.10) and `jq`. Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-01 asks you to **produce** a full signed classification record for an agent you have not seen. That is a design exercise. The muscle memory underneath — "this axis scored B2 because the fence contains an external-communication tool, not because yesterday's traffic contained one," "min(C2, B2, A3, D2) = 2 because controls do not average," "this fence addition is a `fence_change` trigger that re-runs aggregation" — comes from scoring an already-known agent, aggregating under the max rule, and watching deliberate mutations shift the tier. That is this lab.

**Scope note.** No signing substrate is wired. Signatures are stubbed as the SHA-256 of the canonical JSON — the aggregator logic is the focus. No frontier-model evaluation is performed; the capability-floor is **consumed** from a tiny policy stub (chapter 4's "read, do not evaluate" boundary).

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-307-01/{classification,fixtures,scripts,floor}
cd ~/lab-307-01
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-307-01` with the four subdirectories created.

---

## Step 2 — Save the canonical `billing-assist-01` classification

The running example from chapter 1 and chapter 2 is `billing-assist-01`. Save it exactly as chapter 2 scores it (trimmed to the fields this lab exercises; the schema shape is what matters). Create `classification/billing-assist-01.classification.json`:

```json
{
  "agent_id": "billing-assist-01",
  "classification_version": "2026.1",
  "evaluated_at": "2026-03-15T09:30:00Z",
  "evaluator": "alice@company (ai-agent-governance-engineer)",
  "axes": {
    "capability": {
      "band": "C2",
      "sub_dimensions": {
        "reasoning": "multi_step_planning",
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
      "rationale": "Four declared tools, two write-class, no code, no network; autonomy depth capped by HITL contract at 4 before approval gate."
    },
    "blast_radius": {
      "band": "B2",
      "sub_dimensions": {
        "people_affected": "per_customer",
        "reversibility": "refund_within_30_days",
        "financial_exposure_eur_max": 200,
        "safety_of_life": false
      },
      "rationale": "External email to a single customer; refunds capped at €200 per approval; reversible within 30 days."
    },
    "autonomy": {
      "band": "A3",
      "sub_dimensions": {
        "trigger": "human_initiated_via_zendesk",
        "in_session_oversight": "final_output_review",
        "approval_gates": [
          {"action_class": "external_email", "mode": "dual_control"},
          {"action_class": "refund_over_threshold", "mode": "dual_control"}
        ],
        "review_cadence": "per_session"
      },
      "rationale": "Assisted-action with approval gates on external communication and above-threshold refunds."
    },
    "data_sensitivity": {
      "band": "D2",
      "sub_dimensions": {
        "classifications_in_scope": ["internal", "confidential"],
        "regulated_categories_in_fence": [],
        "retrieval_scope": "zendesk_tickets_last_90d"
      },
      "rationale": "Billing records and customer notes are confidential; no GDPR special-category data in fence."
    }
  },
  "tier": 2,
  "tier_rationale": "min(C2, B2, A3, D2) = 2. No documented exception.",
  "model_id": "model-p-vendor-2026"
}
```

Sanity-check:

```bash
jq '{agent_id, tier, bands: [.axes.capability.band, .axes.blast_radius.band, .axes.autonomy.band, .axes.data_sensitivity.band]}' \
  classification/billing-assist-01.classification.json
```

Expected:

```json
{
  "agent_id": "billing-assist-01",
  "tier": 2,
  "bands": ["C2", "B2", "A3", "D2"]
}
```

**Checkpoint.** `classification/billing-assist-01.classification.json` is on disk with the chapter-2 four-axis shape, tier 2, and per-axis rationale.

---

## Step 3 — Author the capability-floor policy stub

Chapter 4's capability-floor rule says: the governance engineer **reads** the floor from a policy produced by `agentic-safety-engineer`; the governance engineer does **not** evaluate the model. Save a tiny floor policy. Create `floor/capability-floor-policy.json`:

```json
{
  "policy_version": "2026.1",
  "effective_date": "2026-01-01",
  "re_review_date": "2026-07-01",
  "models": {
    "model-p-vendor-2026": {
      "capability_floor_band": "C3",
      "vendor_rating_source": "vendor model card, RSP-shape evaluation",
      "attestation": "agentic-safety-engineer@company signed 2026-01-05 — not above documented threshold"
    },
    "model-p-vendor-2027": {
      "capability_floor_band": "C2",
      "vendor_rating_source": "vendor safety report, RSP-shape evaluation",
      "attestation": "agentic-safety-engineer@company signed 2026-11-30 — cyber-uplift threshold crossed"
    }
  }
}
```

Note the shape: the floor is a **band**, the attestation is **signed by `agentic-safety-engineer`**, and the policy is version-stamped. The governance engineer **reads** this; they do not write the attestation.

**Checkpoint.** `floor/capability-floor-policy.json` is on disk with two models — one at C3 floor (where `billing-assist-01` currently runs) and one at C2 floor (used in mut-05 below).

---

## Step 4 — Author the pure-Python aggregator

The aggregator implements two things from chapter 2: the **max rule** (the tier equals the lowest-numbered band — strictest), and the **capability-floor composition** from chapter 4 (the capability axis cannot score weaker than the floor imposed by the model). Create `scripts/aggregate_tier.py`:

```python
#!/usr/bin/env python3
"""Chapter-2 max-rule aggregator with chapter-4 capability-floor composition.

Reads a classification record on stdin; reads a capability-floor policy via
--floor; writes the derived tier, the effective capability band after the
floor is applied, and the per-axis band numbers to stdout."""
import argparse
import json
import sys


BAND_TO_NUMBER = {
    # chapter 2: 1 is strictest; 4 is loosest. Prefix is axis letter.
    "C1": 1, "C2": 2, "C3": 3, "C4": 4,
    "B1": 1, "B2": 2, "B3": 3, "B4": 4,
    "A1": 1, "A2": 2, "A3": 3, "A4": 4,
    "D1": 1, "D2": 2, "D3": 3, "D4": 4,
}


def _num(band: str) -> int:
    if band not in BAND_TO_NUMBER:
        raise ValueError(f"unknown band {band!r}")
    return BAND_TO_NUMBER[band]


def apply_capability_floor(record: dict, floor_policy: dict) -> str:
    """Return the effective capability band after the floor is applied.

    Chapter 4 "The capability-floor rule": if the policy assigns a floor band,
    the agent's capability axis cannot score weaker than the floor, regardless
    of fence narrowness. The max rule then composes.
    """
    declared = record["axes"]["capability"]["band"]
    model_id = record.get("model_id")
    if not model_id:
        return declared
    model_floor_entry = floor_policy.get("models", {}).get(model_id)
    if not model_floor_entry:
        return declared
    floor_band = model_floor_entry["capability_floor_band"]
    # strictest wins — min of band numbers
    if _num(floor_band) < _num(declared):
        return floor_band
    return declared


def derive_tier(record: dict, floor_policy: dict) -> dict:
    effective_cap = apply_capability_floor(record, floor_policy)
    bands = {
        "capability": effective_cap,
        "blast_radius": record["axes"]["blast_radius"]["band"],
        "autonomy": record["axes"]["autonomy"]["band"],
        "data_sensitivity": record["axes"]["data_sensitivity"]["band"],
    }
    numbers = {k: _num(v) for k, v in bands.items()}
    tier = min(numbers.values())  # max rule: strictest wins
    pinning_axes = [k for k, v in numbers.items() if v == tier]
    return {
        "agent_id": record["agent_id"],
        "effective_bands": bands,
        "band_numbers": numbers,
        "declared_capability": record["axes"]["capability"]["band"],
        "effective_capability_after_floor": effective_cap,
        "tier": tier,
        "tier_pinning_axes": pinning_axes,
        "tier_rationale_from_aggregator": (
            f"min({numbers['capability']}, {numbers['blast_radius']}, "
            f"{numbers['autonomy']}, {numbers['data_sensitivity']}) = {tier}; "
            f"pinned by {','.join(pinning_axes)}"
        ),
    }


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--floor", required=True, help="capability-floor policy JSON")
    args = ap.parse_args()
    record = json.load(sys.stdin)
    policy = json.load(open(args.floor))
    print(json.dumps(derive_tier(record, policy), indent=2))
```

Mark it executable:

```bash
chmod +x scripts/aggregate_tier.py
```

**Checkpoint.** `scripts/aggregate_tier.py` is on disk. The aggregator implements two rules verbatim from chapters 2 and 4 — nothing more.

---

## Step 5 — Run the aggregator against the canonical record

```bash
./scripts/aggregate_tier.py --floor floor/capability-floor-policy.json \
  < classification/billing-assist-01.classification.json
```

Expected (the model's C3 floor is weaker than the record's declared C2, so the floor does not shift the band; the max rule pins the tier at 2 via all four axes — any of them would do on its own):

```json
{
  "agent_id": "billing-assist-01",
  "effective_bands": {
    "capability": "C2",
    "blast_radius": "B2",
    "autonomy": "A3",
    "data_sensitivity": "D2"
  },
  "band_numbers": {
    "capability": 2,
    "blast_radius": 2,
    "autonomy": 3,
    "data_sensitivity": 2
  },
  "declared_capability": "C2",
  "effective_capability_after_floor": "C2",
  "tier": 2,
  "tier_pinning_axes": ["capability", "blast_radius", "data_sensitivity"],
  "tier_rationale_from_aggregator": "min(2, 2, 3, 2) = 2; pinned by capability,blast_radius,data_sensitivity"
}
```

Two observations an auditor would make:

- The tier is `2` — the **strictest** band. Three axes pin it; autonomy is the only axis that could drop one more step without moving the tier.
- The aggregator reads the floor policy **by model-id lookup**, not by re-evaluating the model. That is the chapter-4 boundary enforced in code.

**Checkpoint.** The canonical record aggregates to tier 2, pinned by three of the four axes.

---

## Step 6 — Build six surgical mutations, one per re-classification trigger

Every mutation is the smallest possible edit that exercises exactly one of the chapter-2 re-classification triggers (fence change / scope change / autonomy change / calendar / incident) plus chapter-4's capability-floor update. Keep each mutation in `fixtures/` as a full JSON copy of the canonical record with the shown diff.

### mut-01 — `fence_change` (new write-class tool pushes capability C2 → C1)

Copy the canonical record to `fixtures/mut-01-fence-add-write-tool.json`. In the capability axis, change `band` to `"C1"`, add `"mcp://refund/process"` to the fence array, change `write_class_count` to `3`, and update the rationale to mention the new write-class tool. Leave the other axes alone.

Run:

```bash
./scripts/aggregate_tier.py --floor floor/capability-floor-policy.json \
  < fixtures/mut-01-fence-add-write-tool.json | jq '.tier, .tier_pinning_axes'
```

Expected:

```
1
["capability"]
```

**What the mutation taught.** A fence change on a write-class tool is the canonical chapter-2 "fence change" trigger; the capability band shifts, and since C1 is now the strictest axis, it pins the tier at 1.

### mut-02 — `autonomy_change` downward (scheduled trigger drops A3 → A2)

Copy to `fixtures/mut-02-autonomy-scheduled.json`. In the autonomy axis, change `band` to `"A2"`, change `trigger` under sub_dimensions to `"scheduled_nightly_batch"`, change `in_session_oversight` to `"batch_review_daily"`, and update the rationale. Chapter 2 is explicit that a **scheduled trigger alone forces at least A2** — no human is present at session-start.

Run the aggregator and expect `tier = 2` still (B2 and D2 are now co-pinning with autonomy at A2; the max rule holds).

### mut-03 — `scope_change` (retrieval index pulls in special-category data → D1)

Copy to `fixtures/mut-03-retrieval-special-category.json`. In the data-sensitivity axis, change `band` to `"D1"`, add `"gdpr_article_9_special_category"` to `regulated_categories_in_fence`, change `retrieval_scope` to `"zendesk_tickets_last_90d+health_intake_forms"`, and update the rationale. Chapter 2's rule: **regulated-data presence anywhere in the fence pins the axis at D1**.

Expected aggregator output: `tier = 1`, pinned by `data_sensitivity`.

### mut-04 — `calendar` (no change, re-review only)

Copy to `fixtures/mut-04-calendar-rereview.json`. Change `evaluated_at` to a fresh timestamp (e.g., `"2026-09-15T09:30:00Z"`); change every band's `rationale` to prepend `"[2026-09-15 re-review: no change] "`; leave every band unchanged. This is the chapter-2 calendar trigger: tier-1 and tier-2 agents are re-classified at least annually even without a configuration change.

Expected aggregator output: `tier = 2`, same as canonical. The audit event's value is that the re-review **happened**, not that the tier changed.

### mut-05 — `capability_floor_update` (vendor publishes a new model at C2 floor)

Copy to `fixtures/mut-05-capability-floor-update.json`. Change `model_id` to `"model-p-vendor-2027"` and change every rationale to mention the model swap. Leave the declared capability band at `"C2"` — the governance engineer **does not evaluate** the model.

Run the aggregator and expect:

- `declared_capability: "C2"`
- `effective_capability_after_floor: "C2"` (the new floor is C2, which equals the declared C2; the floor does not weaken the declared band)
- `tier: 2`

Now also try the floor-is-stricter variant: in the copy, change the declared `capability.band` to `"C3"` (hypothetical — a learner might have accidentally scored the fence weaker). The aggregator should surface `effective_capability_after_floor: "C2"` and `tier: 2` — the floor pulled the axis back up. This is the chapter-4 anti-pattern "Ignoring the capability floor because the fence is narrow" caught in code.

### mut-06 — `incident` (blast radius widens because an incident revealed the agent reached a VIP customer list)

Copy to `fixtures/mut-06-incident-blast-widening.json`. In the blast-radius axis, change `band` to `"B1"`, change `people_affected` to `"vip_customer_list_n_1200"`, change `financial_exposure_eur_max` to `50000`, change the rationale to reference the (fictional) incident ID. Chapter 2's rule: **a confirmed incident forces a re-evaluation as part of the post-incident review**.

Expected aggregator output: `tier = 1`, pinned by `blast_radius`.

Now run the aggregator across every fixture in one pass:

```bash
for f in fixtures/mut-*.json; do
  echo "=== $f ==="
  ./scripts/aggregate_tier.py --floor floor/capability-floor-policy.json < "$f" \
    | jq '{tier, pinning: .tier_pinning_axes, effective_cap: .effective_capability_after_floor}'
done
```

Expected (summary):

- `mut-01` → `tier 1`, pinned by `capability`.
- `mut-02` → `tier 2`, co-pinned by `blast_radius`, `autonomy`, `data_sensitivity` (autonomy dropped from A3 to A2 but B2/D2 are still at 2, so the max rule holds at 2).
- `mut-03` → `tier 1`, pinned by `data_sensitivity`.
- `mut-04` → `tier 2`, unchanged — re-review confirms continuity.
- `mut-05` → `tier 2`, floor does not shift the band; if you ran the C3-declared variant, floor pulled it back to C2.
- `mut-06` → `tier 1`, pinned by `blast_radius`.

**Checkpoint.** Every mutation surfaces exactly its intended re-classification trigger and the tier shift (or non-shift) the max rule and the capability-floor rule derive from it.

---

## Step 7 — Deliberately break the rules and confirm the aggregator catches the failure modes

Chapter 2's anti-patterns — averaging, scoring on usage, omitting rationale — are design-time failures. The aggregator catches the arithmetic version of each in turn. Create `fixtures/broken-averaging.json` by taking the canonical record and setting `tier: 3` with `tier_rationale: "average of (C2=2, B2=2, A3=3, D2=2) = 2.25, rounded to 2, then +1 for conservatism = 3"`.

Run the aggregator — observe that the aggregator **computes** the tier from the bands rather than reading the record's `tier` field. The aggregator output is `tier: 2` (the max rule); the record's declared `tier: 3` is wrong. A production validator would flag the discrepancy as `declared tier (3) does not match max-rule derivation (2)`. (Exercise-01 rule R2 does exactly this; add it as a stretch goal below.)

Create `fixtures/broken-usage-scored-capability.json` by copying the canonical record, changing `capability.band` to `"C4"` with a rationale of `"90 days of telemetry show only read-tool usage; score against observed usage."` The aggregator will not catch this — it reads the declared band. The point: the anti-pattern is a **design-time** failure that a text rubric catches; the aggregator only catches the arithmetic. Chapter 2 is explicit: "The fence is the ceiling. Capability is measured against what the agent **can** invoke, not what it **typically** invokes."

**Checkpoint.** The aggregator catches arithmetic mis-aggregation; the design-time failures (usage-scoring, omitted rationale) are rubric-level and belong to exercise-01's Rego ruleset — not to the aggregator.

---

## Step 8 — Write the per-axis / per-trigger / per-tier-movement crosswalk

Chapter 2 names five re-classification triggers; chapter 7 adds the sixth (`capability_floor_update`). Write a short crosswalk as `classification/triggers.md`. Target shape:

```markdown
| Mutation | Trigger (chapter 2 / chapter 7) | Axis that shifted | Tier movement | Chapter-7 tripwire? |
|---|---|---|---|---|
| mut-01 | fence_change | capability (C2 → C1) | 2 → 1 (upward) | **Yes** — `fence_change` upward |
| mut-02 | autonomy_change | autonomy (A3 → A2) | 2 → 2 (no tier movement, axis shift) | No — `autonomy_change` downward is the tripwire direction; this mutation is upward |
| mut-03 | scope_change | data_sensitivity (D2 → D1) | 2 → 1 (upward) | **Yes** — `scope_change` upward |
| mut-04 | calendar | none | 2 → 2 | No — calendar re-reviews are routine |
| mut-05 | capability_floor_update | capability (declared unchanged; floor pulls effective band) | 2 → 2 if declared C2; 3 → 2 if declared C3 | **Yes** when upward |
| mut-06 | incident | blast_radius (B2 → B1) | 2 → 1 (upward) | **Yes** — `incident` any direction |
```

Cross-check the "tripwire?" column against chapter 7's Emission 2 table. The lab's point: the chapter-7 tripwire rules are a **function** of the chapter-2 trigger and the direction — not a separate judgement.

**Checkpoint.** `classification/triggers.md` ties each mutation to its chapter-2 trigger, chapter-7 tripwire status, and the specific axis that moved.

---

## Final checkpoint

You now have:

1. The **canonical `billing-assist-01` classification record** on disk at tier 2, with per-axis bands and rationale (`classification/billing-assist-01.classification.json`).
2. A **capability-floor policy stub** that models the chapter-4 "read, do not evaluate" boundary (`floor/capability-floor-policy.json`).
3. A **pure-Python max-rule aggregator** with capability-floor composition (`scripts/aggregate_tier.py`).
4. **Six surgical mutation fixtures**, each tied to a chapter-2 / chapter-7 re-classification trigger (`fixtures/mut-*.json`).
5. A **trigger-to-tripwire crosswalk** (`classification/triggers.md`) that aligns chapter-2 triggers with chapter-7 tripwire semantics.

**What to do with the output.** Keep `~/lab-307-01/` as a reference for exercise-01 (which produces the full signed record for `support-triager-01`) and exercise-05 (which drives tier-change scenarios through the gate). The aggregator here is the **computation** underneath those exercises' deliverables.

**Stretch (optional, not evaluated).**

- Extend `aggregate_tier.py` with a `validate_record()` function that flags: (a) a declared `tier` not equal to the max-rule derivation **and** no `tier_rationale` naming a documented exception, (b) any axis whose `rationale` is empty, (c) any `evaluated_at` older than the cadence floor for the derived tier (tier 1: 30 days, tier 2: 90, tier 3: 180, tier 4: 365). This is exercise-01's R2–R3 rules in code.
- Add a seventh mutation that applies a chapter-2 **documented downgrade** (B1 axis compensated by dual-control-plus-cooldown on the originating tool): tier derived as 1 by the max rule; `tier_rationale` names the compensating control; the aggregator surfaces a `tier_override_detected: true` flag rather than silently overriding. The point: downgrades from the max rule are **explicit, named, and audited**, never silent.
- Hand-walk the chapter-4 **floor-is-stricter-than-declared** case: in `mut-05`, set declared `capability.band` to `"C4"`. Expect `effective_capability_after_floor: "C2"` and `tier_pinning_axes` to include `capability`. Observe that the aggregator's output surfaces the floor override in the `declared_capability` vs `effective_capability_after_floor` diff — an auditor reading the aggregator output sees the floor applied.
