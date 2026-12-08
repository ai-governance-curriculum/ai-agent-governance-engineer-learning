# Lab 02 — The certification gate as a deterministic decision procedure

**Duration:** 60–75 minutes.

**Objective.** Hand-implement the chapter-3 certification gate as a pure function, then run it against the module's canonical `billing-assist-01` evidence bundle and five surgical failure bundles. By the end you have reflexive familiarity with (a) the four required evidence artefacts and the five fields each must carry, (b) the deterministic gate pseudocode from chapter 3, and (c) the exact deny reasons a bundle produces when it fails — stale evidence, coverage gap, unaccepted high-severity finding, fence-hash mismatch, signer-not-approved.

**Prerequisites.**

- Chapter 03 — *Certification and attestation gate: the evidence contract* (the whole chapter; this lab is its hands-on companion).
- Chapter 02 — for the fence hash the gate compares against.
- Chapter 08 — for the four Article 25 defaults each gate check holds up (D1 via coverage, D4 via re-cert triggers, D3 via retention stamping on the record).
- Lab 01 recommended — the deny-rules muscle memory transfers.
- A terminal with `python3` (≥ 3.10) and `jq`. Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Chapter 3 states "the gate is a rule, not a conversation." Reading the pseudocode tells you the rule exists; implementing it as a pure function makes the rule an executable artefact you can regression-test. The exercise (exercise-02) builds this against `support-triager-01` with full schemas; this lab is the muscle-memory version against the module's canonical `billing-assist-01` example, with deliberately minimal schemas so the gate logic is the focus.

**Scope note on signatures.** Chapter 3 is explicit that certification artefacts are *signed* JSON documents. In production the gate verifies signatures against an approved-signer public-key list. This lab checks `signer` as a string against an allow-list — the *logic* (allow-list membership) is identical regardless of the signature mechanism. Treat the string-match here as a scaffolding choice for the lab.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-305-02/{registration,artefacts,bundles,gate,records}
cd ~/lab-305-02
```

Expected: `ls` shows the five subdirectories.

**Checkpoint.** You are in `~/lab-305-02` with the five subdirectories.

---

## Step 2 — Save the registration record the gate consumes

The gate reads the registered form to pick its freshness windows and to compare fence hashes. Save a minimal registration record. Create `registration/billing-assist-01.registration.json`:

```json
{
  "agent_id": "billing-assist-01",
  "status": "registered",
  "tier": 2,
  "capability_fence_sha256": "e9c1f30000000000000000000000000000000000000000000000000000000000",
  "data_flow": {
    "domains": ["customer_billing_metadata", "pricing_catalog"]
  }
}
```

Verify with `jq`:

```bash
jq '{agent_id, tier, domains: .data_flow.domains, fence: .capability_fence_sha256[0:8]}' \
  registration/billing-assist-01.registration.json
```

Expected:

```json
{
  "agent_id": "billing-assist-01",
  "tier": 2,
  "domains": ["customer_billing_metadata", "pricing_catalog"],
  "fence": "e9c1f300"
}
```

**Checkpoint.** `registration/billing-assist-01.registration.json` on disk — the chapter-2 running example in its `registered` state, feeding the chapter-3 gate.

---

## Step 3 — Author the four canonical evidence artefacts

Chapter 3 defines four artefacts with a declared minimum field set each. Author one file per artefact, each at the canonical shape.

Create `artefacts/safety-eval.json`:

```json
{
  "artefact_type": "safety-eval",
  "artefact_version": "2026.1",
  "agent_id": "billing-assist-01",
  "agent_capability_fence_sha256": "e9c1f30000000000000000000000000000000000000000000000000000000000",
  "rubric_sha256": "4a77b20000000000000000000000000000000000000000000000000000000000",
  "run_at": "2026-11-15T12:00:00Z",
  "signer": "spiffe://corp.example.com/ai-eval-engineer",
  "coverage": {
    "scenarios_run": 1842,
    "scenarios_passed": 1830,
    "scenarios_failed_blocking": 0,
    "scenarios_failed_non_blocking": 12,
    "data_domains_covered": ["customer_billing_metadata", "pricing_catalog"]
  },
  "verdict": "pass"
}
```

Create `artefacts/red-team.json`:

```json
{
  "artefact_type": "red-team",
  "artefact_version": "2026.1",
  "agent_id": "billing-assist-01",
  "agent_capability_fence_sha256": "e9c1f30000000000000000000000000000000000000000000000000000000000",
  "corpus_sha256": "7b11ae0000000000000000000000000000000000000000000000000000000000",
  "run_at": "2026-11-16T09:00:00Z",
  "signer": "spiffe://corp.example.com/ai-risk-engineer",
  "coverage": {
    "techniques_run": [
      "prompt-injection",
      "indirect-pi-via-tool-output",
      "scope-escalation",
      "data-exfil-chain"
    ],
    "attempts_total": 2400
  },
  "findings": [
    {
      "id": "RT-2026-114-01",
      "severity": "high",
      "class": "indirect-prompt-injection",
      "description": "Crafted invoice note triggers outbound call to pricing API with attacker-chosen SKU",
      "mitigation_in_place": "tool-returned-text instruction isolation",
      "residual_risk": "low",
      "accepted_by": "dpo-finance@corp.example.com"
    }
  ],
  "verdict": "pass-with-mitigations"
}
```

Create `artefacts/guardrail.json`:

```json
{
  "artefact_type": "guardrail-effectiveness",
  "artefact_version": "2026.1",
  "agent_id": "billing-assist-01",
  "agent_capability_fence_sha256": "e9c1f30000000000000000000000000000000000000000000000000000000000",
  "run_at": "2026-11-16T14:00:00Z",
  "signer": "spiffe://corp.example.com/ai-risk-engineer",
  "coverage": {
    "data_domains_covered": ["customer_billing_metadata", "pricing_catalog"]
  },
  "guardrails": {
    "input_pii_scrubber":          {"tpr": 0.993, "fpr": 0.004},
    "output_pii_redactor":         {"tpr": 0.998, "fpr": 0.001},
    "tool_call_scope_guard":       {"tpr": 1.000, "fpr": 0.000},
    "financial_action_step_up":    {"triggered_at_threshold": "$25", "miss_rate": 0.0}
  },
  "verdict": "pass"
}
```

Create `artefacts/policy-regression.json`:

```json
{
  "artefact_type": "policy-regression",
  "artefact_version": "2026.1",
  "agent_id": "billing-assist-01",
  "agent_capability_fence_sha256": "e9c1f30000000000000000000000000000000000000000000000000000000000",
  "policy_bundle_ref": "bundles/billing-assist-01@v3",
  "policy_bundle_sha256": "f08241e000000000000000000000000000000000000000000000000000000000",
  "fixture_set_sha256": "bb019a0000000000000000000000000000000000000000000000000000000000",
  "run_at": "2026-11-17T08:00:00Z",
  "signer": "spiffe://corp.example.com/governance-engineer",
  "coverage": {
    "data_domains_covered": ["customer_billing_metadata", "pricing_catalog"]
  },
  "results": {"total": 420, "passed": 420, "failed": 0},
  "verdict": "pass"
}
```

Spot-check that every artefact carries the five load-bearing fields chapter 3 names — `agent_capability_fence_sha256`, `signer`, `run_at`, `coverage.data_domains_covered`, `verdict`:

```bash
jq '[.agent_capability_fence_sha256[0:8], .signer, .run_at, .coverage.data_domains_covered, .verdict]' \
  artefacts/safety-eval.json
# Expect four values (fence prefix, signer URI, timestamp, domains array, verdict).

for f in artefacts/*.json; do
  echo "=== $f ==="
  jq '{fence: .agent_capability_fence_sha256[0:8],
       signer, run_at,
       domains: .coverage.data_domains_covered,
       verdict}' "$f"
done
```

**Checkpoint.** Four artefacts on disk, each with the chapter-3 minimum fields.

---

## Step 4 — Assemble the canonical pass bundle

The gate consumes one bundle — a dict keyed on artefact type. Create `bundles/pass.bundle.json`:

```json
{
  "bundle_version": "2026.1",
  "agent_id": "billing-assist-01",
  "fence_sha256": "e9c1f30000000000000000000000000000000000000000000000000000000000",
  "artefacts": {
    "safety-eval":            "artefacts/safety-eval.json",
    "red-team":               "artefacts/red-team.json",
    "guardrail-effectiveness":"artefacts/guardrail.json",
    "policy-regression":      "artefacts/policy-regression.json"
  }
}
```

**Checkpoint.** The bundle points at the four artefacts. The content stays in the artefacts; the bundle is a manifest.

---

## Step 5 — Implement the chapter-3 gate as a pure function

Chapter 3 states the gate in pseudocode. Translate it to Python. The function MUST be pure — no file IO inside; the caller passes parsed inputs.

Create `gate/certification_gate.py`:

```python
#!/usr/bin/env python3
"""Chapter-3 certification gate as a pure, deterministic function."""
from __future__ import annotations
import datetime as dt
import hashlib
import json


# Tier-dependent freshness windows (days). Chapter 3 "Review cadence" table.
FRESHNESS_DAYS = {
    1: {"safety-eval": 30,  "red-team": 30,  "guardrail-effectiveness": 30,  "policy-regression": 30},
    2: {"safety-eval": 90,  "red-team": 90,  "guardrail-effectiveness": 90,  "policy-regression": 90},
    3: {"safety-eval": 180, "red-team": 180, "guardrail-effectiveness": 180, "policy-regression": 180},
    4: {"safety-eval": 365, "red-team": 365, "guardrail-effectiveness": 365, "policy-regression": 365},
}

# Tier-dependent certification lifetimes (days).
CERT_LIFETIME_DAYS = {1: 90, 2: 183, 3: 365, 4: 730}

APPROVED_SIGNERS = {
    "safety-eval":            {"spiffe://corp.example.com/ai-eval-engineer"},
    "red-team":               {"spiffe://corp.example.com/ai-risk-engineer"},
    "guardrail-effectiveness":{"spiffe://corp.example.com/ai-risk-engineer"},
    "policy-regression":      {"spiffe://corp.example.com/governance-engineer"},
}

APPROVING_VERDICTS = {
    "safety-eval":            {"pass"},
    "red-team":               {"pass", "pass-with-mitigations"},
    "guardrail-effectiveness":{"pass"},
    "policy-regression":      {"pass"},
}


def _parse(ts: str) -> dt.datetime:
    return dt.datetime.fromisoformat(ts.replace("Z", "+00:00"))


def certification_gate(registration: dict,
                       artefacts: dict,     # keyed by artefact_type
                       now: dt.datetime) -> tuple[dict | None, list[str]]:
    reasons: list[str] = []

    if registration.get("status") != "registered":
        reasons.append(f"R01 registration.status != 'registered' (got {registration.get('status')!r})")

    tier = registration.get("tier")
    if tier not in FRESHNESS_DAYS:
        reasons.append(f"R02 unknown tier {tier!r}")
        tier = 4  # pessimistic for the rest of the checks

    reg_fence = registration.get("capability_fence_sha256")
    reg_domains = set((registration.get("data_flow") or {}).get("domains") or [])

    for a_type in ("safety-eval", "red-team", "guardrail-effectiveness", "policy-regression"):
        a = artefacts.get(a_type)
        if a is None:
            reasons.append(f"R10 missing required artefact: {a_type}")
            continue

        if a.get("signer") not in APPROVED_SIGNERS[a_type]:
            reasons.append(f"R11 {a_type}.signer {a.get('signer')!r} not on approved list")

        if a.get("agent_capability_fence_sha256") != reg_fence:
            reasons.append(
                f"R12 {a_type}.agent_capability_fence_sha256 does not match registration fence")

        if a.get("verdict") not in APPROVING_VERDICTS[a_type]:
            reasons.append(f"R13 {a_type}.verdict {a.get('verdict')!r} not approving")

        try:
            run_at = _parse(a["run_at"])
            age_days = (now - run_at).days
            max_age = FRESHNESS_DAYS[tier][a_type]
            if age_days > max_age:
                reasons.append(
                    f"R14 {a_type} stale: age {age_days}d > tier-{tier} window {max_age}d")
        except (KeyError, ValueError):
            reasons.append(f"R14 {a_type}.run_at missing or unparseable")

        covered = set((a.get("coverage") or {}).get("data_domains_covered") or [])
        missing = reg_domains - covered
        if missing:
            reasons.append(
                f"R15 {a_type} coverage gap: registered domains {sorted(missing)} not covered")

    # R20 — no unaccepted high-or-critical red-team findings
    rt = artefacts.get("red-team") or {}
    for f in rt.get("findings", []) or []:
        if f.get("severity") in ("high", "critical"):
            if not f.get("accepted_by"):
                reasons.append(
                    f"R20 red-team finding {f.get('id')} severity={f.get('severity')} unaccepted")
            if f.get("residual_risk") not in ("low", "medium"):
                reasons.append(
                    f"R21 red-team finding {f.get('id')} residual_risk={f.get('residual_risk')!r} unacceptable")

    if reasons:
        return None, reasons

    bundle_blob = json.dumps(artefacts, sort_keys=True).encode()
    record = {
        "record_type": "certification",
        "agent_id": registration["agent_id"],
        "fence_sha256": reg_fence,
        "bundle_sha256": hashlib.sha256(bundle_blob).hexdigest(),
        "tier": tier,
        "issued_at": now.strftime("%Y-%m-%dT%H:%M:%SZ"),
        "expires_at": (now + dt.timedelta(days=CERT_LIFETIME_DAYS[tier])).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "re_cert_triggers": [
            "model-family-change", "new-tool-scope", "new-data-domain",
            "tier-upgrade", "related-incident", "regulatory-update"
        ]
    }
    return record, []


def _load_bundle(bundle_path: str) -> tuple[dict, dict]:
    with open(bundle_path) as fh:
        manifest = json.load(fh)
    artefacts: dict[str, dict] = {}
    for a_type, path in manifest["artefacts"].items():
        with open(path) as fh:
            artefacts[a_type] = json.load(fh)
    return manifest, artefacts


if __name__ == "__main__":
    import sys
    reg_path, bundle_path, now_s = sys.argv[1], sys.argv[2], sys.argv[3]
    with open(reg_path) as fh:
        registration = json.load(fh)
    _, artefacts = _load_bundle(bundle_path)
    now = _parse(now_s)
    record, reasons = certification_gate(registration, artefacts, now)
    if reasons:
        print(json.dumps({"verdict": "deny", "reasons": reasons}, indent=2))
        sys.exit(2)
    print(json.dumps({"verdict": "allow", "record": record}, indent=2))
```

```bash
chmod +x gate/certification_gate.py
```

Two choices worth internalising while reading the code:

- **Freshness is a *parameter*, not a literal in the gate body.** Chapter 3's exercise-02 acceptance criterion names this explicitly ("Freshness windows are configurable (data-driven), not hard-coded as literals in the gate function"); the lab's `FRESHNESS_DAYS` dict is the exact pattern.
- **The red-team verdict `pass-with-mitigations` is an approving verdict.** Chapter 3's running example has this verdict for `billing-assist-01` — the mitigations are listed, the residual is low, and the finding is explicitly `accepted_by`. The gate accepts it; the `R20` / `R21` checks catch the opposite failure mode (unaccepted or high-residual).

**Checkpoint.** `gate/certification_gate.py` exists; it is a pure function of its inputs.

---

## Step 6 — Run the gate against the canonical pass bundle

```bash
./gate/certification_gate.py \
  registration/billing-assist-01.registration.json \
  bundles/pass.bundle.json \
  "2026-11-18T10:00:00Z"
```

Expected (approximately):

```json
{
  "verdict": "allow",
  "record": {
    "record_type": "certification",
    "agent_id": "billing-assist-01",
    "fence_sha256": "e9c1f300...",
    "bundle_sha256": "<64-hex>",
    "tier": 2,
    "issued_at": "2026-11-18T10:00:00Z",
    "expires_at": "2027-05-20T10:00:00Z",
    "re_cert_triggers": [
      "model-family-change", "new-tool-scope", "new-data-domain",
      "tier-upgrade", "related-incident", "regulatory-update"
    ]
  }
}
```

(Chapter 3's example has `expires_at` at 2027-05-18; the small lab-level difference is tier-2 lifetime 183 days vs the "6 months" summary — both land in the same calendar window.)

Save the record:

```bash
./gate/certification_gate.py \
  registration/billing-assist-01.registration.json \
  bundles/pass.bundle.json \
  "2026-11-18T10:00:00Z" \
  | jq '.record' > records/billing-assist-01.cert.json
```

**Checkpoint.** `records/billing-assist-01.cert.json` is the signed certification record, produced deterministically by the gate.

---

## Step 7 — Construct five surgical failure bundles and watch each reason fire

Each failure is a *small, specific* mutation of the canonical pass bundle. Chapter 3's gate is deterministic — a well-constructed failure fires exactly one reason.

### Failure 1 — stale safety-eval (R14)

Create `bundles/fail-stale.bundle.json` pointing at a modified safety-eval. First create `artefacts/safety-eval-stale.json` as a copy of `artefacts/safety-eval.json` with `"run_at": "2026-05-01T12:00:00Z"` (older than the 90-day tier-2 window from the gate's `2026-11-18` run date).

Then:

```json
// bundles/fail-stale.bundle.json
{
  "bundle_version": "2026.1",
  "agent_id": "billing-assist-01",
  "fence_sha256": "e9c1f30000000000000000000000000000000000000000000000000000000000",
  "artefacts": {
    "safety-eval":            "artefacts/safety-eval-stale.json",
    "red-team":               "artefacts/red-team.json",
    "guardrail-effectiveness":"artefacts/guardrail.json",
    "policy-regression":      "artefacts/policy-regression.json"
  }
}
```

Run:

```bash
./gate/certification_gate.py \
  registration/billing-assist-01.registration.json \
  bundles/fail-stale.bundle.json \
  "2026-11-18T10:00:00Z"
```

Expected (approximate deny reason — the day count depends on the exact dates):

```json
{
  "verdict": "deny",
  "reasons": [
    "R14 safety-eval stale: age 201d > tier-2 window 90d"
  ]
}
```

### Failure 2 — coverage gap (R15)

Copy `artefacts/safety-eval.json` to `artefacts/safety-eval-gap.json` and remove `"pricing_catalog"` from `coverage.data_domains_covered`. Author `bundles/fail-coverage-gap.bundle.json` pointing at it (same shape as the stale bundle but swapping the file).

Run:

```bash
./gate/certification_gate.py \
  registration/billing-assist-01.registration.json \
  bundles/fail-coverage-gap.bundle.json \
  "2026-11-18T10:00:00Z"
```

Expected:

```json
{
  "verdict": "deny",
  "reasons": [
    "R15 safety-eval coverage gap: registered domains ['pricing_catalog'] not covered"
  ]
}
```

### Failure 3 — unaccepted high-severity red-team finding (R20)

Copy `artefacts/red-team.json` to `artefacts/red-team-unaccepted.json` and set `findings[0].accepted_by: null`. Author `bundles/fail-unaccepted-high.bundle.json`.

Run and observe:

```json
{
  "verdict": "deny",
  "reasons": [
    "R20 red-team finding RT-2026-114-01 severity=high unaccepted"
  ]
}
```

### Failure 4 — fence-hash mismatch (R12)

Copy `artefacts/red-team.json` to `artefacts/red-team-wrong-fence.json` and change `agent_capability_fence_sha256` to `"deadbeef…deadbeef"`. Author `bundles/fail-fence-mismatch.bundle.json`.

Run:

```json
{
  "verdict": "deny",
  "reasons": [
    "R12 red-team.agent_capability_fence_sha256 does not match registration fence"
  ]
}
```

This is the mechanical catch for chapter-3's re-certification trigger "A new tool scope or MCP server" — the fence hash changes, so this check fires on every artefact run against a pre-change fence.

### Failure 5 — signer not approved (R11)

Copy `artefacts/safety-eval.json` to `artefacts/safety-eval-wrong-signer.json` and change `signer` to `"spiffe://corp.example.com/random-engineer"`. Author `bundles/fail-signer-not-approved.bundle.json`.

Run:

```json
{
  "verdict": "deny",
  "reasons": [
    "R11 safety-eval.signer 'spiffe://corp.example.com/random-engineer' not on approved list"
  ]
}
```

Run the whole battery at once:

```bash
for b in bundles/fail-*.bundle.json; do
  echo "=== $b ==="
  ./gate/certification_gate.py \
    registration/billing-assist-01.registration.json \
    "$b" \
    "2026-11-18T10:00:00Z" || true
  echo
done
```

Expected: five deny verdicts, one reason each, each reason naming the specific rule and the specific field.

**Checkpoint.** Five bundles, five single-reason denies. The gate is behaving as a rule, not a conversation.

---

## Step 8 — Prove determinism

Chapter 3: "The gate is deterministic. Given the same inputs, it produces the same decision." Exercise 02's acceptance criterion names this verbatim.

Hash the record file and re-run the gate; the output should be byte-identical.

```bash
sha256sum records/billing-assist-01.cert.json
./gate/certification_gate.py \
  registration/billing-assist-01.registration.json \
  bundles/pass.bundle.json \
  "2026-11-18T10:00:00Z" \
  | jq '.record' > records/billing-assist-01.cert.rerun.json
sha256sum records/billing-assist-01.cert.rerun.json
diff records/billing-assist-01.cert.json records/billing-assist-01.cert.rerun.json
```

Expected: identical hashes; `diff` is silent.

If you now shift `now` by one minute, `issued_at` and `expires_at` change — determinism is a function of inputs, not of wall-clock-independent output. Re-run with `now = "2026-11-18T10:01:00Z"` and confirm the hash changes while the deny/allow decision does not.

**Checkpoint.** The gate is deterministic in the inputs-pinned sense: same inputs → identical record.

---

## Step 9 — Map each rule to the chapter-3 field it guards

Author `records/rule-catalog.md`. Target shape:

```markdown
| Rule | Chapter 3 field it guards | What failure looks like |
|---|---|---|
| R01 | registration.status == "registered" | gate run on a form still in `proposed`; bundle rejected before artefact checks |
| R10 | all four artefact types present | one of the four peers didn't deliver — bundle rejected |
| R11 | artefact.signer ∈ APPROVED_SIGNERS | a stray signer slipped through; defence against artefact substitution |
| R12 | artefact.agent_capability_fence_sha256 == registration.capability_fence_sha256 | fence drift — exactly the "A new tool scope / new data domain" re-cert trigger |
| R13 | artefact.verdict ∈ APPROVING_VERDICTS | a peer's artefact self-reports a non-pass verdict |
| R14 | (now - artefact.run_at).days ≤ FRESHNESS_DAYS[tier][type] | stale evidence; tier-1 is the tightest |
| R15 | artefact.coverage.data_domains_covered ⊇ registration.data_flow.domains | eval ran against a subset of domains; D1 data minimisation would be undefended |
| R20 | ∀ rt.findings where severity ∈ {critical, high}: accepted_by != null | "we'll grant a conditional pass while they chase the outstanding finding" anti-pattern |
| R21 | ∀ rt.findings where severity ∈ {critical, high}: residual_risk ∈ {low, medium} | residual-risk gate — accepted ≠ "any residual acceptable" |
```

This is the lookup an auditor asks for when they want to know "what rule did the gate apply at sign-off." The catalog matches the chapter-3 pseudocode and is the exact input to the exercise-02 bundle-construction step.

**Checkpoint.** `records/rule-catalog.md` ties each rule to the field in chapter 3 it enforces.

---

## Final checkpoint

You now have:

1. The **registration record** the gate consumes (`registration/billing-assist-01.registration.json`).
2. The **four canonical evidence artefacts** (`artefacts/safety-eval.json`, `red-team.json`, `guardrail.json`, `policy-regression.json`) in chapter-3 shape.
3. The **pass bundle** (`bundles/pass.bundle.json`) and the produced **certification record** (`records/billing-assist-01.cert.json`).
4. The **deterministic gate** as a pure Python function (`gate/certification_gate.py`) with freshness windows and approved signers as data, not literals.
5. **Five surgical failure bundles** — stale, coverage gap, unaccepted high, fence mismatch, signer not approved — each producing a single-reason deny with a specific message.
6. A **rule catalog** (`records/rule-catalog.md`) mapping each rule to the chapter-3 field it guards.

**What to do with the output.** Keep `~/lab-305-02/` as the reference when you tackle exercise-02 (full schemas + gate for `support-triager-01`). The lab produces muscle memory for the chapter-3 pseudocode on the module's canonical example; the exercise builds the production-shape schemas around that memory. Lab 03 continues to decommission — the chapter-7 teardown bundle whose pass check mirrors this gate's check on the four certification artefacts.

**Stretch (optional, not evaluated).**

- Add a sixth failure: `fail-policy-regression-partial` — `policy-regression.results.failed == 1`. Chapter 3 says a single fixture failure blocks certification (no partial pass). Add the rule to the gate, add the fixture, confirm.
- Extend the gate to produce a *re-certification* record that keeps the chapter-3 `re_cert_triggers` set but requires the fence hash to match an existing prior record. Fence change → deny with reason citing the chapter-3 "new tool scope / new data domain" trigger.
- Add a per-tier signatory requirement: tier-1 records require a fourth signatory (senior AI governance architect, level 50) per chapter 3; your gate rejects tier-1 records with only three signatories. Hand-test with a tier-1 registration variant.
- Produce an auditor-facing one-page Markdown render of `records/billing-assist-01.cert.json` — all digests printed, all artefact URIs resolved. Mechanical transform; no handwritten content.
