# Lab 01 — Evidence-tier cap walk: the hard cap on vendor claims

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-1 evidence-tier discipline on a canned vendor-claim ledger, classify each claim into its tier, apply the **hard cap** on the cell score, and surface the marketing-overreach callouts in a signed worksheet. By the end you have (a) a per-claim ledger YAML that pairs every claim with a source, a tier, and the ceiling-score it is allowed to earn, (b) a tiny validator that refuses any ledger row whose score exceeds its tier cap, and (c) a one-page "what the cap protected us from" note that pins the chapter-1 "the rubric uses the evidence tier as a hard cap" rule for future you.

**Prerequisites.**

- [Chapter 1 — Scope and the procurement / legal boundary](../01-scope-and-the-procurement-legal-boundary.md) — the five evidence tiers (`ga-public`, `ga-behind-sales-wall`, `preview`, `roadmap`, `marketing-only`), the per-tier score cap, and the vendor-positioning-record envelope.
- [Chapter 2 — Identity-side vendor landscape](../02-identity-side-vendor-landscape.md) — the per-cell rubric this lab's claims are scored into (specifically sub-surfaces 1 and 2 cells).
- [Chapter 4 — AI-governance platform honesty check](../04-ai-governance-platform-honesty-check.md) — the five marketing-vs-shipped bins and the `integration-adjacent` / `marketing-overreach` call-outs this lab exercises.
- A terminal with `python3` (≥ 3.10) and `jq` (≥ 1.6). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-01 asks you to **author** a full vendor-positioning record for three identity vendors — claims, scores, evidence, the lot. The muscle this lab builds is narrower and lives *inside* that exercise: the reflex that pauses at every claim and asks "what is this claim's evidence tier, and what is the ceiling score it may earn?". Without the drill, a reviewer scores from the pitch deck and the record does not survive an auditor's follow-up. The cap is mechanical; building a tiny validator around it forces the mechanics into a script rather than into judgement under pressure.

**Scope note.** The vendor-claim ledger in this lab is synthetic — the claims are drawn from the shape of the chapter-2 examples (Okta Agent IQ, Microsoft Entra Agent ID) but every URL, cadence, and version string is a placeholder. You are not scoring a real vendor here — you are building the mechanical reflex before you do. No vendor is contacted; no actual docs are fetched; no `evidence_refs` are verified. Each step names its substitution.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-310-01/{claims,validator,notes}
cd ~/lab-310-01
```

Expected: `ls` shows the three subdirectories.

**Checkpoint.** You are in `~/lab-310-01` with the three subdirectories created.

---

## Step 2 — Save the canned vendor-claim ledger

Save `claims/ledger.yaml`. Every row pairs a single vendor claim with the surface / sub-surface / cell it maps to, the evidence tier, the source reference, and the **reviewer-intended score** (what the reviewer scored it at before the cap is applied). The cap rule is enforced in step 4 by the validator; the ledger here records the reviewer's input exactly — including the inputs the cap will later reject.

```yaml
# Canned claim ledger for a hypothetical identity-side vendor review.
# The vendor and every URL below are synthetic. See README at the end
# for the substitution table.
ledger_id: ledger-lab-310-01
reviewer: role:ai-agent-governance-engineer
reviewer_name: lab-participant
review_date: 2026-12-14
vendor:
  name: Vendor-X (synthetic)
  product: Vendor-X Agent Identity
  review_scope: identity sub-surfaces 1 and 2 only
claims:
  - claim_id: c-01
    surface: identity
    sub_surface: 1-provisioning-lifecycle
    cell: 1.a-agent-entity-schema
    claim_text: >
      "Agent entity carries owner_person_id, tier, lifecycle_state,
      software_statement attributes" — stated on a public doc page.
    source_type: public-doc
    source_ref: https://docs.vendor-x.example/identity/agent-schema
    evidence_tier: ga-public
    reviewer_intended_score: 2

  - claim_id: c-02
    surface: identity
    sub_surface: 1-provisioning-lifecycle
    cell: 1.b-scim-provisioning
    claim_text: >
      "SCIM 2.0 provisioning with agent-schema extensions" — stated
      on a doc page gated behind the vendor's sales-portal login.
    source_type: nda-gated-doc
    source_ref: internal-ref:sales-portal-note-2026-11-17
    evidence_tier: ga-behind-sales-wall
    reviewer_intended_score: 2        # SHOULD cap to 1 — input exceeds tier

  - claim_id: c-03
    surface: identity
    sub_surface: 2-runtime-issuance
    cell: 2.d-rfc-8693-token-exchange
    claim_text: >
      "Token exchange with act / may_act chain in private preview;
      private-preview docs available." — vendor preview doc.
    source_type: preview-doc
    source_ref: https://preview.vendor-x.example/token-exchange
    evidence_tier: preview
    reviewer_intended_score: 2        # SHOULD cap to 1 — input exceeds tier
    preview_expires_on: 2027-03-01    # tier-aware required field

  - claim_id: c-04
    surface: identity
    sub_surface: 2-runtime-issuance
    cell: 2.e-dpop-binding
    claim_text: >
      "DPoP binding GA" — committed on a public roadmap page for
      the next release.
    source_type: public-roadmap
    source_ref: https://roadmap.vendor-x.example/dpop
    evidence_tier: roadmap
    reviewer_intended_score: 1        # SHOULD cap to 0 — roadmap scores 0
    roadmap_commit_date: 2027-06-01

  - claim_id: c-05
    surface: identity
    sub_surface: 1-provisioning-lifecycle
    cell: 1.c-decommission-receipt
    claim_text: >
      "Zero-trust offboarding" — slide headline on the vendor's
      product-marketing deck; no doc, no demo, no roadmap date.
    source_type: marketing-deck
    source_ref: deck-ref:vendor-x-product-marketing-2026-11
    evidence_tier: marketing-only
    reviewer_intended_score: 2        # SHOULD cap to 0 + flag overreach

  - claim_id: c-06
    surface: identity
    sub_surface: 2-runtime-issuance
    cell: 2.a-rfc-9068-jwt-at
    claim_text: >
      "RFC 9068 JWT access tokens emitted by default" — stated on the
      vendor's current GA token-profile reference.
    source_type: public-doc
    source_ref: https://docs.vendor-x.example/tokens/jwt-profile
    evidence_tier: ga-public
    reviewer_intended_score: 3

  - claim_id: c-07
    surface: identity
    sub_surface: 2-runtime-issuance
    cell: 2.g-claim-profile-extensibility
    claim_text: >
      "Custom-claim extensibility for the mod-302 ch 5 claim profile
      (agent_version, tier, software_statement)" — stated privately
      by the vendor's AE in a 1:1 briefing; no doc URL supplied.
    source_type: ae-briefing-note
    source_ref: internal-ref:ae-briefing-2026-11-24
    evidence_tier: ga-behind-sales-wall
    reviewer_intended_score: 3        # SHOULD cap to 1
```

Sanity-check the ledger:

```bash
python3 -c "import yaml, json; \
  d = yaml.safe_load(open('claims/ledger.yaml')); \
  print(json.dumps([{'id': c['claim_id'], \
                     'cell': c['cell'], \
                     'tier': c['evidence_tier'], \
                     'intended': c['reviewer_intended_score']} \
                    for c in d['claims']], indent=2))"
```

Expected — seven rows, each pairing a cell with its evidence tier and the reviewer's intended score:

```json
[
  {"id": "c-01", "cell": "1.a-agent-entity-schema",          "tier": "ga-public",              "intended": 2},
  {"id": "c-02", "cell": "1.b-scim-provisioning",            "tier": "ga-behind-sales-wall",   "intended": 2},
  {"id": "c-03", "cell": "2.d-rfc-8693-token-exchange",      "tier": "preview",                "intended": 2},
  {"id": "c-04", "cell": "2.e-dpop-binding",                 "tier": "roadmap",                "intended": 1},
  {"id": "c-05", "cell": "1.c-decommission-receipt",         "tier": "marketing-only",         "intended": 2},
  {"id": "c-06", "cell": "2.a-rfc-9068-jwt-at",              "tier": "ga-public",              "intended": 3},
  {"id": "c-07", "cell": "2.g-claim-profile-extensibility",  "tier": "ga-behind-sales-wall",   "intended": 3}
]
```

**Checkpoint.** `claims/ledger.yaml` contains seven claim rows, five of which (c-02, c-03, c-04, c-05, c-07) carry a reviewer-intended score that exceeds the chapter-1 per-tier cap. The validator in the next step is the thing that catches them.

---

## Step 3 — Encode the chapter-1 evidence-tier cap table as data

Save `validator/tier-caps.yaml` — the chapter-1 "evidence tier" table as a machine-readable lookup. The cap is the maximum score the tier is allowed to earn; the validator enforces it mechanically in step 4.

```yaml
# Chapter-1 evidence-tier table transcribed as a cap lookup.
# Score higher than the tier's cap is a review error, not a judgement call.
tier_caps:
  ga-public:
    max_score: 3
    description: Feature named in the vendor's current GA docs with a concrete API or configuration surface described.
    requires_fields: [source_ref]
  ga-behind-sales-wall:
    max_score: 1
    description: Feature claimed in a demo or a sales conversation but not in public docs; partial credit only.
    requires_fields: [source_ref]
    required_annotation: "needs-research naming the doc to request under NDA"
  preview:
    max_score: 1
    description: Feature in a public preview or a private beta; must carry an expiry date.
    requires_fields: [source_ref, preview_expires_on]
  roadmap:
    max_score: 0
    description: Feature committed on a roadmap with a date; scores zero against the current rubric; roadmap-tracking column records the date.
    requires_fields: [source_ref, roadmap_commit_date]
  marketing-only:
    max_score: 0
    description: Named on a slide or a web headline with no doc, no demo, no roadmap date; flag as marketing-overreach.
    requires_fields: [source_ref]
    required_annotation: "marketing-overreach callout in the vendor-positioning record"
```

**Checkpoint.** `validator/tier-caps.yaml` encodes the chapter-1 evidence-tier table as a lookup the validator reads.

---

## Step 4 — Write the cap validator

Save `validator/apply-caps.py`. This script walks every claim, applies the tier cap, flags violations, computes the **effective score** (`min(reviewer_intended_score, tier_cap)`), and emits two outputs: a capped ledger and a cap-violation report. Nothing fancy — the goal is mechanical enforcement.

```python
#!/usr/bin/env python3
"""Apply the chapter-1 evidence-tier cap to a claim ledger.

Reads claims/ledger.yaml and validator/tier-caps.yaml. Writes a
capped ledger with effective_score = min(reviewer_intended_score,
tier_cap) and a cap-violation report listing every claim whose
intended score exceeded the cap.
"""
import json
import sys
from pathlib import Path

try:
    import yaml  # type: ignore
except ImportError:
    sys.stderr.write(
        "PyYAML not available in this environment; installing is outside "
        "this lab's scope. Falling back to JSON ledger input.\n"
    )
    yaml = None

HERE = Path(__file__).resolve().parent.parent
LEDGER = HERE / "claims" / "ledger.yaml"
TIER_CAPS = HERE / "validator" / "tier-caps.yaml"
CAPPED_LEDGER = HERE / "claims" / "ledger.capped.json"
VIOLATIONS = HERE / "validator" / "violations.json"


def load(path):
    text = path.read_text()
    if yaml:
        return yaml.safe_load(text)
    return json.loads(text)


def main():
    ledger = load(LEDGER)
    caps = load(TIER_CAPS)["tier_caps"]
    capped = []
    violations = []
    for claim in ledger["claims"]:
        tier = claim["evidence_tier"]
        if tier not in caps:
            violations.append({
                "claim_id": claim["claim_id"],
                "kind": "unknown-tier",
                "tier": tier,
            })
            continue
        tier_cap = caps[tier]["max_score"]
        intended = claim["reviewer_intended_score"]
        effective = min(intended, tier_cap)
        row = dict(claim)
        row["tier_cap"] = tier_cap
        row["effective_score"] = effective
        row["capped"] = intended > tier_cap
        if row["capped"]:
            violations.append({
                "claim_id": claim["claim_id"],
                "kind": "cap-exceeded",
                "tier": tier,
                "tier_cap": tier_cap,
                "intended": intended,
                "effective": effective,
                "cell": claim["cell"],
            })
        # tier-specific required field check
        for field in caps[tier].get("requires_fields", []):
            if field not in claim or not claim[field]:
                violations.append({
                    "claim_id": claim["claim_id"],
                    "kind": "missing-required-field",
                    "tier": tier,
                    "field": field,
                })
        capped.append(row)
    CAPPED_LEDGER.write_text(json.dumps({"claims": capped}, indent=2))
    VIOLATIONS.write_text(json.dumps({"violations": violations}, indent=2))
    print(f"capped ledger  → {CAPPED_LEDGER}")
    print(f"violations     → {VIOLATIONS}")
    print(f"claims total   : {len(capped)}")
    print(f"claims capped  : {sum(1 for c in capped if c['capped'])}")
    print(f"violations     : {len(violations)}")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 validator/apply-caps.py
```

Expected (summary line counts; the exact numbers follow from the ledger in step 2):

```
capped ledger  → .../claims/ledger.capped.json
violations     → .../validator/violations.json
claims total   : 7
claims capped  : 5
violations     : 5
```

Inspect which claims were capped:

```bash
jq '.claims | map(select(.capped)) | map({id: .claim_id, cell: .cell, tier: .evidence_tier, intended: .reviewer_intended_score, effective: .effective_score})' \
  claims/ledger.capped.json
```

Expected:

```json
[
  {"id": "c-02", "cell": "1.b-scim-provisioning",           "tier": "ga-behind-sales-wall", "intended": 2, "effective": 1},
  {"id": "c-03", "cell": "2.d-rfc-8693-token-exchange",     "tier": "preview",              "intended": 2, "effective": 1},
  {"id": "c-04", "cell": "2.e-dpop-binding",                "tier": "roadmap",              "intended": 1, "effective": 0},
  {"id": "c-05", "cell": "1.c-decommission-receipt",        "tier": "marketing-only",       "intended": 2, "effective": 0},
  {"id": "c-07", "cell": "2.g-claim-profile-extensibility", "tier": "ga-behind-sales-wall", "intended": 3, "effective": 1}
]
```

**Checkpoint.** Five of the seven claims were capped — the mechanical rule caught every row whose reviewer-intended score exceeded the chapter-1 tier ceiling. Claims `c-01` (public-doc GA, intended 2 ≤ cap 3) and `c-06` (public-doc GA, intended 3 ≤ cap 3) pass through unchanged; the other five land at their tier ceiling.

---

## Step 5 — Compute the per-cell effective score

The claim ledger has one row per claim, but the vendor-positioning record scores **per cell**. When two or more claims map to the same cell, the cell's effective score is the maximum of the capped claim scores (chapter-1 "evidence tier is a hard cap on the score" — the best-evidenced claim wins; it is not an average). Compute the per-cell roll-up:

```bash
jq '.claims
  | group_by(.cell)
  | map({cell: .[0].cell,
         best_tier: (max_by(.effective_score).evidence_tier),
         best_source: (max_by(.effective_score).source_ref),
         effective_score: ([.[].effective_score] | max)})' \
  claims/ledger.capped.json
```

Expected (one row per cell; cells that had only one claim carry that claim's score; cells with no claim do not appear):

```json
[
  {"cell": "1.a-agent-entity-schema",          "best_tier": "ga-public",            "best_source": "https://docs.vendor-x.example/identity/agent-schema", "effective_score": 2},
  {"cell": "1.b-scim-provisioning",            "best_tier": "ga-behind-sales-wall", "best_source": "internal-ref:sales-portal-note-2026-11-17",           "effective_score": 1},
  {"cell": "1.c-decommission-receipt",         "best_tier": "marketing-only",       "best_source": "deck-ref:vendor-x-product-marketing-2026-11",         "effective_score": 0},
  {"cell": "2.a-rfc-9068-jwt-at",              "best_tier": "ga-public",            "best_source": "https://docs.vendor-x.example/tokens/jwt-profile",    "effective_score": 3},
  {"cell": "2.d-rfc-8693-token-exchange",      "best_tier": "preview",              "best_source": "https://preview.vendor-x.example/token-exchange",     "effective_score": 1},
  {"cell": "2.e-dpop-binding",                 "best_tier": "roadmap",              "best_source": "https://roadmap.vendor-x.example/dpop",               "effective_score": 0},
  {"cell": "2.g-claim-profile-extensibility",  "best_tier": "ga-behind-sales-wall", "best_source": "internal-ref:ae-briefing-2026-11-24",                 "effective_score": 1}
]
```

A few observations the roll-up surfaces:

- Cell `2.a` (RFC 9068 JWT AT) is the only cell scoring 3 — the one claim for the cell is GA-public and the reviewer's intended score matched. This is what a defensible `3` looks like.
- Cell `2.e` (DPoP binding) scores 0 even though the vendor has a roadmap commit date. The organisation does not hire vendors on their roadmap; the record carries the committed date in a separate roadmap-tracking column (chapter-1 "the roadmap column is tracked separately").
- Cell `1.c` (decommission receipt) scores 0 and the lab's next step flags it as marketing-overreach — the vendor's "Zero-trust offboarding" slide carries no artefact.

Save the roll-up:

```bash
jq '.claims
  | group_by(.cell)
  | map({cell: .[0].cell,
         best_tier: (max_by(.effective_score).evidence_tier),
         best_source: (max_by(.effective_score).source_ref),
         effective_score: ([.[].effective_score] | max)})' \
  claims/ledger.capped.json \
  > claims/cell-rollup.json
```

**Checkpoint.** `claims/cell-rollup.json` carries one row per cell with the capped, best-evidenced score. This is the shape the vendor-positioning record's `surface_coverage[].score` field consumes.

---

## Step 6 — Write the "what the cap protected us from" note

A short artefact that pins the chapter-1 discipline for future-you. Save `notes/what-the-cap-protected-us-from.md`:

```markdown
# What the cap protected us from — chapter-1 evidence tier in one page

The reviewer's **intended** scores for Vendor-X totalled `15` across
seven claims. After the chapter-1 evidence-tier cap was applied,
**effective** scores totalled `8` — the cap took `7` points off the
record. Four observations the cap made visible:

1. **Two claims were scored on the AE's word alone** (c-02 and c-07 —
   both `ga-behind-sales-wall`). Each was intended at 2 or 3; each
   caps at 1 pending a doc URL. The vendor-positioning record's
   `needs-research` annotation names the specific doc to request
   under NDA. Without the cap, two cells would have advertised an
   unverifiable claim to procurement.

2. **One claim was scored on a preview** (c-03 — `preview`). Caps
   at 1 and carries `preview_expires_on: 2027-03-01`. If the claim
   does not reach GA by that date, the next refresh demotes it to 0.
   The organisation does not deploy on previews indefinitely —
   chapter-1 "any claim scored as preview / beta has a hard expiry
   date; the record either promotes to GA at that date or demotes
   to 0."

3. **One claim was a roadmap commit** (c-04 — `roadmap`). Scores 0
   against the current rubric regardless of the committed date.
   The roadmap-tracking column carries `2027-06-01` so a future
   refresh picks it up. The organisation does not hire the vendor
   on the roadmap; it hires them on what ships.

4. **One claim was marketing-overreach** (c-05 — `marketing-only`).
   "Zero-trust offboarding" with no artefact scored 0 and is flagged
   in the vendor-positioning record under the chapter-1 "marketing-
   overreach" call-out. A pattern across many claims is a signal
   about the vendor's go-to-market discipline, not just about one
   feature.

The chapter-1 rule the cap enforced: "scoring any claim higher
than its evidence tier justifies is the single most common failure
mode in a vendor review that does not survive an auditor's follow-up
question." The validator makes the rule mechanical rather than
judgement-under-pressure.

Two decisions the cap pushes to the next action:

- For each `ga-behind-sales-wall` claim, draft a specific doc
  request to the vendor (name the API surface, the config field,
  the cell the doc must evidence).
- For each `preview` claim, calendar the `preview_expires_on`
  date into the vendor-positioning repository's CI gate so the
  record is auto-flagged for refresh at the expiry.
```

**Checkpoint.** `notes/what-the-cap-protected-us-from.md` names the four cap-driven findings and the two next actions.

---

## Final checkpoint

You now have:

1. **A canned claim ledger** (`claims/ledger.yaml`) — seven claims across identity sub-surfaces 1 and 2, each paired with a source, an evidence tier, and the reviewer's intended score (including five that exceed the tier cap).
2. **A tier-cap lookup** (`validator/tier-caps.yaml`) — the chapter-1 evidence-tier table transcribed as data the validator reads.
3. **A cap validator** (`validator/apply-caps.py`) — mechanical enforcement of the cap, producing a capped ledger and a cap-violation report.
4. **A per-cell roll-up** (`claims/cell-rollup.json`) — the shape the vendor-positioning record's `surface_coverage[].score` field consumes.
5. **A "what the cap protected us from" note** (`notes/what-the-cap-protected-us-from.md`) — the chapter-1 discipline pinned to this specific drill.

**What to do with the output.** Keep `~/lab-310-01/` as the reflex-builder for exercise-01. When you score a real vendor in exercise-01, run every claim through this ledger shape *before* writing the `surface_coverage[].score` field in the vendor-positioning record. The `apply-caps.py` script is intended to be dropped into `exercises/exercise-01-identity-vendor-positioning-rubric.md`'s `verify/` directory with the ledger input swapped for the real vendor's.

**Substitution table (what is synthetic vs. what would be real).**

| Lab artefact | Synthetic in this lab | Real in exercise-01 |
|---|---|---|
| Vendor name + URL | `Vendor-X` / `vendor-x.example` | the vendor you are scoring |
| Evidence tier | reviewer-assigned from the ledger | reviewer-assigned from the actual doc |
| Source reference | placeholder URL / internal-ref string | actual GA-doc URL or NDA-gated internal reference |
| Reviewer-intended score | demonstration inputs that deliberately exceed the cap | reviewer's score before the cap, written honestly |
| Signature | none (stub) | signed per chapter-1 schema with a dev key documented in the exercise README |

**Stretch (optional, not evaluated).**

- Extend the ledger with a `c-08` and `c-09` that score two separate claims against the **same** cell (e.g., two different GA-doc URLs for `2.a-rfc-9068-jwt-at`). Re-run step 5 and confirm the cell roll-up picks the higher-evidence-tier claim — not the higher-intended score.
- Add an `integration-adjacent` tier to `tier-caps.yaml` (the chapter-4 fifth bin) with `max_score: 1` and `required_annotation: "integration partner's capability scored separately against its native rubric"`. Add one ledger row under the new tier and re-run the validator. Observe that the integration tier is a cap on the *integration seam*, not on the underlying capability — the capability is scored in the vendor-positioning record of the integration partner.
- Author a **second pass** of the ledger where the reviewer has upgraded claim `c-02` from `ga-behind-sales-wall` to `ga-public` after receiving the doc URL. The effective score should promote from 1 to the reviewer's original intended score of 2. Note which field had to change in the ledger and confirm the validator records the promotion rather than silently editing.
- Compose this lab's output with [lab-02](lab-02-decision-tree-walk.md): take `cell-rollup.json` for a single surface, feed it into the lab-02 decision-tree input (`candidates[].fit_score`), and walk the chapter-6 tree on the cap-aware fit score. The two labs are a pipeline — cap first, then decide.
