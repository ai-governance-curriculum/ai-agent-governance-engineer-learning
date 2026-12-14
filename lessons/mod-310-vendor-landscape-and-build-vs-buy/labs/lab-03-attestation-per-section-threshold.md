# Lab 03 — Attestation per-section threshold: a strong section does not rescue a weak one

**Duration:** 30–45 minutes.

**Objective.** Hand-walk the chapter-7 per-section pass/fail discipline against a canned six-section attestation record. Compute the aggregate score, apply the **per-section threshold** per attestation tier (high / medium / low), and observe mechanically how a strong section does not rescue a weak one. By the end you have (a) a canned attestation record in the chapter-7 shape, (b) a tiny `score.py` that enforces the per-section rule rather than the aggregate rule, and (c) a short "why the aggregate lies" note that pins the chapter-7 "the scoring ensures a weak section is not hidden by strong ones" rule.

**Prerequisites.**

- [Chapter 1 — Scope and the procurement / legal boundary](../01-scope-and-the-procurement-legal-boundary.md) — the vendor-positioning-record envelope the attestation record cross-refs via `vpr_ref`.
- [Chapter 6 — Build-vs-buy matrix authoring](../06-build-vs-buy-matrix-authoring.md) — the attestation-tier assignment per row (high / medium / low) that feeds this lab.
- [Chapter 7 — Vendor attestation templates aligned to OMB M-25-22](../07-vendor-attestation-templates-m-25-22.md) — the six sections, the tier-aware required-sections table, the attestation-record schema, the per-section pass/fail rule.
- A terminal with `python3` (≥ 3.10). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-05 asks you to **author** a full attestation pack for a runtime-path vendor — all six sections, evidence references, gaps, remediation pathways. The muscle this lab builds is the one failure mode exercise-05 is written to prevent: a reviewer averaging the six section scores, landing above 2.0, and marking the pack `pass` when section 5 (SBOM / supply chain) is sitting at 1. Chapter-7 makes the per-section rule explicit — `pass_fail_against_tier` is not a mean. The lab drops the rule into a script so reviewers reach for the script rather than the calculator under deadline pressure.

**Scope note.** The attestation record in this lab is synthetic — scores are drawn from the chapter-7 worked example at the end of the chapter. No real vendor is contacted; no real evidence is fetched; the signature is a stub. The per-section pass/fail computation is the thing you are practising; the inputs would come from the vendor-supplied evidence pack in a real engagement.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-310-03/{records,scorer,notes}
cd ~/lab-310-03
```

Expected: `ls` shows the three subdirectories.

**Checkpoint.** You are in `~/lab-310-03` with the three subdirectories created.

---

## Step 2 — Save the canned attestation record

Save `records/var-vendor-x-2026-12.yaml`. The record follows the chapter-7 schema and carries one deliberately weak section (section 5 — SBOM / supply chain at score 1) so the per-section rule is exercised.

```yaml
# Canned vendor attestation record for a hypothetical tool-broker on the
# runtime path (attestation_tier: high). The vendor and every URL below
# are synthetic. See README at the end for the substitution table.
vendor_attestation_record:
  record_id: var-vendor-x-2026-12
  schema_version: aicg.var/1
  vpr_ref: vpr-vendor-x-2026-12
  attestation_tier: high
  reviewer: role:ai-agent-governance-engineer
  reviewer_name: lab-participant
  review_date: 2026-12-14
  next_review_due: 2027-12-14
  sections:
    - section: data_handling
      score: 2
      evidence_refs:
        - https://docs.vendor-x.example/dpa
        - https://docs.vendor-x.example/sub-processors
      gaps:
        - "Sub-processor change-notification SLA not documented"
      gap_remediation:
        - "Contractual clause requiring 30-day notice (handed to legal)"

    - section: evaluation_evidence
      score: 3
      evidence_refs:
        - https://docs.vendor-x.example/soc2-type-ii
        - https://docs.vendor-x.example/iso27001
        - https://docs.vendor-x.example/nist-ai-rmf-mapping
      gaps: []
      gap_remediation: []

    - section: security_review
      score: 2
      evidence_refs:
        - internal-ref:pentest-summary-2026-02
        - https://docs.vendor-x.example/vuln-mgmt-policy
      gaps:
        - "No vendor-side NHI inventory documented"
      gap_remediation:
        - "Flag to legal; the chapter-7 rubric notes a vendor that cannot govern its own NHI is not a credible overlay for ours"

    - section: incident_history
      score: 3
      evidence_refs:
        - https://docs.vendor-x.example/security-advisories
        - https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-XXXXX
      gaps: []
      gap_remediation: []

    - section: sbom_supply_chain
      score: 1            # DELIBERATELY WEAK — SLSA attestation absent
      evidence_refs:
        - "SBOM in CycloneDX available on request (no public URL)"
      gaps:
        - "No published SLSA attestation; chapter-7 rubric caps at score 1 when SBOM is on-request and no SLSA attestation accompanies releases"
        - "KEV coverage policy not published"
      gap_remediation:
        - "Vendor commits to SLSA 2 by Q3 2027 (contract clause — chapter-7 gap-remediation pathway)"
        - "Mod-304 ch 6 pipeline cannot verify what it does not have; do not place on runtime path for tier-1/2 agents without SBOM + SLSA"

    - section: change_management
      score: 3
      evidence_refs:
        - https://docs.vendor-x.example/changelog
        - https://docs.vendor-x.example/breaking-change-policy
      gaps: []
      gap_remediation: []
  signature:
    alg: ES256
    kid: lab-310-03-signing-stub
    value: "MEUCIQD-stub-not-verified-in-this-lab-var"
```

Sanity-check:

```bash
python3 -c "import yaml, json; \
  d = yaml.safe_load(open('records/var-vendor-x-2026-12.yaml'))['vendor_attestation_record']; \
  print(json.dumps([{'section': s['section'], 'score': s['score']} for s in d['sections']], indent=2))"
```

Expected:

```json
[
  {"section": "data_handling",       "score": 2},
  {"section": "evaluation_evidence", "score": 3},
  {"section": "security_review",     "score": 2},
  {"section": "incident_history",    "score": 3},
  {"section": "sbom_supply_chain",   "score": 1},
  {"section": "change_management",   "score": 3}
]
```

The arithmetic mean is `14 / 6 = 2.33`. A naive aggregate-only reviewer would mark the record `pass` against the high tier on the strength of the mean. The script in step 4 refuses to.

**Checkpoint.** `records/var-vendor-x-2026-12.yaml` carries six section scores with one deliberately weak section (`sbom_supply_chain` at 1); the mean is 2.33.

---

## Step 3 — Encode the chapter-7 tier-aware section rules

Save `scorer/tier-rules.yaml`. This is the chapter-7 "The attestation tier (from the matrix in chapter 6) scales what the organisation requires" table transcribed as data: which sections are required per tier, and the per-section minimum score below which the attestation fails the tier.

```yaml
# Chapter-7 tier-aware rules — transcribed from the "Where it applies /
# Required sections / Review cadence" table and the per-section pass/fail
# rule from "The attestation record — one per vendor".
tier_rules:
  high:
    required_sections:
      - data_handling
      - evaluation_evidence
      - security_review
      - incident_history
      - sbom_supply_chain
      - change_management
    per_section_minimum_score: 2
    review_cadence_months: 12
    description: >
      Vendor on runtime path (identity AS, PDP, gateway, tool broker).
      All six sections required; independent assurance preferred;
      annual full refresh + out-of-cycle on any incident.

  medium:
    required_sections:
      - data_handling
      - evaluation_evidence
      - security_review
      - change_management
      # Section 4 (incident_history) if available; section 5 (sbom_supply_chain) if any code runs in-tenant — treat as conditional.
    conditional_sections:
      - incident_history
      - sbom_supply_chain
    per_section_minimum_score: 2
    review_cadence_months: 12
    description: >
      Vendor in control plane (use-case registry, IGA, workflow).
      Sections 1, 2, 3, 6; section 4 if available; section 5 if any
      code runs in-tenant.

  low:
    required_sections:
      - data_handling
      - security_review
      - change_management
    per_section_minimum_score: 2
    review_cadence_months: 24
    description: >
      Vendor in documentation plane (evidence store, static-attestation
      storage). Sections 1, 3, 6; biennial review, triggered on major
      version change.
```

**Checkpoint.** `scorer/tier-rules.yaml` encodes the chapter-7 per-tier required-sections lookup.

---

## Step 4 — Write the per-section scorer

Save `scorer/score.py`. The script computes both the aggregate score (for the record field) and the per-section pass/fail (for the tier gate), and prints the two side-by-side so the discrepancy is visible. Section 5's score of 1 should fail the high tier even though the mean is above 2.

```python
#!/usr/bin/env python3
"""Compute aggregate score + per-section pass/fail per chapter-7.

Reads records/var-vendor-x-2026-12.yaml and scorer/tier-rules.yaml.
Writes records/var-vendor-x-2026-12.scored.json with the aggregate
and the per-section pass/fail against the record's attestation_tier.
"""
import json
import sys
from pathlib import Path

try:
    import yaml  # type: ignore
except ImportError:
    sys.stderr.write("PyYAML not available; aborting.\n")
    sys.exit(1)

HERE = Path(__file__).resolve().parent.parent
RECORD = HERE / "records" / "var-vendor-x-2026-12.yaml"
RULES = HERE / "scorer" / "tier-rules.yaml"
OUT = HERE / "records" / "var-vendor-x-2026-12.scored.json"


def main():
    rec = yaml.safe_load(RECORD.read_text())["vendor_attestation_record"]
    rules_all = yaml.safe_load(RULES.read_text())["tier_rules"]
    tier = rec["attestation_tier"]
    if tier not in rules_all:
        sys.exit(f"unknown tier: {tier}")
    rules = rules_all[tier]
    required = set(rules["required_sections"])
    conditional = set(rules.get("conditional_sections", []))
    threshold = rules["per_section_minimum_score"]

    sections = {s["section"]: s["score"] for s in rec["sections"]}
    aggregate = sum(sections.values()) / len(sections)

    missing_required = sorted(required - sections.keys())
    weak_sections = sorted(
        s for s in sections
        if (s in required or s in conditional) and sections[s] < threshold
    )
    strong_sections = sorted(
        s for s in sections
        if sections[s] >= threshold
    )
    pass_fail = "fail" if missing_required or weak_sections else "pass"

    out = {
        "record_id": rec["record_id"],
        "attestation_tier": tier,
        "aggregate_score_mean": round(aggregate, 3),
        "per_section_threshold": threshold,
        "weak_sections": [{"section": s, "score": sections[s]} for s in weak_sections],
        "strong_sections": [{"section": s, "score": sections[s]} for s in strong_sections],
        "missing_required_sections": missing_required,
        "pass_fail_against_tier": pass_fail,
    }

    OUT.write_text(json.dumps(out, indent=2))
    print(json.dumps(out, indent=2))
    print("")
    print(f"aggregate (mean of {len(sections)} sections): {aggregate:.3f}")
    print(f"per-section threshold ({tier} tier): >= {threshold}")
    print(f"pass/fail against tier: {pass_fail.upper()}")
    if weak_sections:
        print("")
        print("weak-section detail:")
        for s in weak_sections:
            print(f"  {s}: score {sections[s]} < {threshold} → {tier} tier fails on this section")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 scorer/score.py
```

Expected:

```json
{
  "record_id": "var-vendor-x-2026-12",
  "attestation_tier": "high",
  "aggregate_score_mean": 2.333,
  "per_section_threshold": 2,
  "weak_sections": [
    {"section": "sbom_supply_chain", "score": 1}
  ],
  "strong_sections": [
    {"section": "change_management", "score": 3},
    {"section": "data_handling", "score": 2},
    {"section": "evaluation_evidence", "score": 3},
    {"section": "incident_history", "score": 3},
    {"section": "security_review", "score": 2}
  ],
  "missing_required_sections": [],
  "pass_fail_against_tier": "fail"
}

aggregate (mean of 6 sections): 2.333
per-section threshold (high tier): >= 2
pass/fail against tier: FAIL

weak-section detail:
  sbom_supply_chain: score 1 < 2 → high tier fails on this section
```

The aggregate (`2.333`) and the pass/fail (`FAIL`) disagree — this is chapter-7 "the aggregate_score is the mean of the six sections, but **pass/fail** for the attestation tier is not a mean — it is a per-section threshold." Section 5 at score 1 means no SLSA attestation and SBOM on request only; mod-304 ch 6 pipeline cannot verify what it does not have; the vendor cannot sit on the runtime path for tier-1/2 agents.

**Checkpoint.** `records/var-vendor-x-2026-12.scored.json` carries the aggregate + the per-section pass/fail. The mean looks passing; the per-section rule fails the tier.

---

## Step 5 — Flip the tier to confirm the rule is tier-aware

The same record, if the vendor sat on the **control plane** instead of the runtime path, would be scored against the medium tier rules. Chapter 7's medium-tier required-sections list omits `sbom_supply_chain` from strict-required and treats it as *conditional* ("section 5 if any code runs in-tenant"). Edit the record to flip the tier and re-run:

```bash
python3 -c "
import yaml, pathlib
p = pathlib.Path('records/var-vendor-x-2026-12.yaml')
d = yaml.safe_load(p.read_text())
d['vendor_attestation_record']['attestation_tier'] = 'medium'
p.write_text(yaml.safe_dump(d, sort_keys=False))
print('attestation_tier flipped to: medium')
"
python3 scorer/score.py
```

Expected (section 5 is still weak, but the scorer's medium-tier rules treat it as *conditional* — the lab scorer above treats both required and conditional sections as score-gated, so the fail still carries; a strict reading of chapter-7 would allow the review to accept conditional absence with an operational mitigation; adapt if your interpretation of the chapter differs):

```
aggregate (mean of 6 sections): 2.333
per-section threshold (medium tier): >= 2
pass/fail against tier: FAIL

weak-section detail:
  sbom_supply_chain: score 1 < 2 → medium tier fails on this section
```

Now flip to the **low** tier — documentation plane. Chapter 7's low-tier required-sections list is `data_handling`, `security_review`, `change_management` only; sections 2, 4, 5 are not required. The record should pass:

```bash
python3 -c "
import yaml, pathlib
p = pathlib.Path('records/var-vendor-x-2026-12.yaml')
d = yaml.safe_load(p.read_text())
d['vendor_attestation_record']['attestation_tier'] = 'low'
p.write_text(yaml.safe_dump(d, sort_keys=False))
print('attestation_tier flipped to: low')
"
python3 scorer/score.py
```

Expected:

```
aggregate (mean of 6 sections): 2.333
per-section threshold (low tier): >= 2
pass/fail against tier: PASS
```

The same six scores produce `FAIL` on high, `FAIL` on medium, `PASS` on low — the chapter-7 "tier-aware required-sections" discipline in a single pipeline. A vendor whose attestation would be insufficient for runtime-path use is perfectly acceptable for documentation-plane use.

Flip the record back to high for the final checkpoint:

```bash
python3 -c "
import yaml, pathlib
p = pathlib.Path('records/var-vendor-x-2026-12.yaml')
d = yaml.safe_load(p.read_text())
d['vendor_attestation_record']['attestation_tier'] = 'high'
p.write_text(yaml.safe_dump(d, sort_keys=False))
print('attestation_tier restored to: high')
"
```

**Checkpoint.** The scorer produces different pass/fail outcomes on the same six scores depending on the record's `attestation_tier`. The chapter-7 tier-scaled required-sections rule is mechanical, not advisory.

---

## Step 6 — Write the "why the aggregate lies" note

Save `notes/why-the-aggregate-lies.md`:

```markdown
# Why the aggregate lies — chapter-7 per-section rule in one page

A six-section attestation with scores `2, 3, 2, 3, 1, 3` has an
arithmetic mean of `2.33`. The aggregate reads "pass" against a
threshold of 2.0. The chapter-7 per-section rule reads "fail"
against the high tier because section 5 (SBOM / supply chain)
is at 1 — a strong section (incident_history at 3) does not
rescue a weak one.

The chapter-7 wording is specific: "the aggregate_score is the
mean of the six sections, but pass/fail for the attestation tier
is not a mean — it is a per-section threshold. A high-tier vendor
failing section 5 (SBOM / supply chain) fails the attestation
overall, even if the mean is passing."

Three readings the mechanical rule enforces:

1. **A weak section is a specific operational risk.** Section 5
   at score 1 means the mod-304 ch 6 supply-chain pipeline cannot
   verify what it does not have. Letting the vendor onto the
   runtime path on the strength of a passing mean puts tier-1/2
   agents behind a supply chain the organisation cannot attest.
   The chapter-7 gap-remediation pathway for section 5 names the
   contract commitment (SLSA 2/3 with a timeline) — the remediation
   is explicit, not implicit.

2. **The anti-pattern "Collecting SOC 2 and calling it done" is
   precisely what per-section prevents.** SOC 2 is section 3 and
   part of section 5; it does not cover section 2 (AI-specific
   evaluation) or section 4 (incident disclosure). An aggregate-
   only reviewer treats a strong SOC 2 as rescuing a missing
   SLSA attestation. The per-section rule refuses to.

3. **Tier shapes the pass/fail — the same record does not fail
   every tier.** The lab confirmed this mechanically: high tier
   FAILs on the same scores that low tier PASSes on. Chapter-7
   tiering comes from the chapter-6 matrix — the attestation-tier
   assignment is the bridge between surface placement (runtime vs
   control plane vs documentation) and the required rigour.

Two decisions the per-section rule pushes to the next action:

- Author the gap-remediation pathway for section 5 as a contract
  clause (chapter-7 "require commitment to SLSA 2 / 3 with timeline;
  conditional contract") before the vendor is placed on the runtime
  path. The contract clause is legal's and procurement's to
  negotiate; this role writes the technical requirement.
- Flag the vendor as **do-not-place-on-runtime** on the vendor-
  positioning dashboard until section 5 clears. The attestation
  record's `pass_fail_against_tier: fail` is the signal the
  governance CI gate reads.
```

**Checkpoint.** `notes/why-the-aggregate-lies.md` names the three per-section-rule findings and the two next actions.

---

## Final checkpoint

You now have:

1. **A canned attestation record** (`records/var-vendor-x-2026-12.yaml`) — six sections, one deliberately weak (section 5 at 1), aggregate mean 2.33.
2. **The chapter-7 tier rules as data** (`scorer/tier-rules.yaml`) — the tier-aware required-sections lookup.
3. **The per-section scorer** (`scorer/score.py`) — mechanical enforcement of the per-section rule; prints the aggregate + the pass/fail side-by-side so the discrepancy is visible.
4. **A pass/fail computation** (`records/var-vendor-x-2026-12.scored.json`) — the record's authoritative pass/fail against its tier.
5. **A "why the aggregate lies" note** (`notes/why-the-aggregate-lies.md`) — the chapter-7 discipline pinned to this drill.

**What to do with the output.** Keep `~/lab-310-03/` as the scorer for exercise-05. When you author the six-section attestation in exercise-05, drop the sections' scores into a record in this shape and re-run `score.py`. The scorer is the exercise-05 `verify/validate.py` in miniature — specifically the chapter-7 rule "pass_fail_against_tier = fail if any high-tier section < 2". The validator in exercise-05 extends this with evidence-tier checks per section; the per-section rule here is the floor.

**Substitution table (what is synthetic vs. what would be real).**

| Lab artefact | Synthetic in this lab | Real in exercise-05 |
|---|---|---|
| Vendor name + URLs | `Vendor-X` / `vendor-x.example` | the specific runtime-path vendor from exercise-04 |
| Section scores | asserted directly for drill purposes | scored per chapter-7 rubric with GA-public evidence references |
| Evidence references | placeholder URLs | actual DPA / SOC 2 / SBOM URLs or NDA-gated internal references |
| Gap-remediation pathways | one-liner stubs | the actual contract clause / follow-up request / operational mitigation |
| Signature | stub | signed with a dev key documented in the exercise README |

**Stretch (optional, not evaluated).**

- Author a **tier-mismatch variant** — set `attestation_tier: high` in the record but reviewer_delivered attestation evidence only up to the medium tier's required sections (omit sections 4 and 5 entirely). Observe the scorer's `missing_required_sections` list populate — the chapter-7 required-sections check and the per-section threshold are *two* gates, not one.
- Add a **conditional-section mitigation**. For the medium-tier flip, if the vendor does not run any code in-tenant, section 5 (SBOM / supply chain) is not strictly required. Extend `score.py` to accept a `--vendor-runs-code-in-tenant=false` CLI flag that drops section 5 from the required set at the medium tier only. Confirm the pass/fail flips to PASS with that flag and FAIL without.
- Compose this lab with [lab-02](lab-02-decision-tree-walk.md): take the `pass_fail_against_tier` field out of `records/var-vendor-x-2026-12.scored.json` and feed it into lab-02's step-3 (axis-2 — blast radius + attestation) check. A vendor whose attestation fails the required tier should fail lab-02's step 3 regardless of fit, TCO, lock-in, or coherence — the two labs are the chapter-6 + chapter-7 pipeline.
- Author a **second record** for a documentation-plane vendor (low tier) with scores `3, 1, 3, 1, 0, 3` — section 2 weak, section 4 weak, section 5 absent. Run the scorer with `attestation_tier: low`. Confirm the record PASSES because low tier does not require sections 2, 4, 5. Note how the same six scores would FAIL at the high tier; the tier assignment from chapter-6 is load-bearing for the pass/fail, not just for the review cadence.
