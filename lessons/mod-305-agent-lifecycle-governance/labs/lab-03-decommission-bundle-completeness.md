# Lab 03 — The decommission bundle: completeness, ordering, retention

**Duration:** 60–75 minutes.

**Objective.** Hand-build the chapter-7 six-surface teardown bundle for the module's canonical `billing-assist-01` retirement, then implement two small *auditor-side* checks: a **completeness check** that verifies every surface has a signed receipt (the exact "missing receipt means decommission did not complete" rule from chapter 7), and an **ordering check** that verifies the retention-transfer stage precedes the `decommissioned` status transition (chapter 7's "audit retention transfer precedes status" invariant). Finish by constructing an **incident-mode delta** — same six surfaces, tighter SLO, expanded signatories, retention frozen before anything else. By the end you have reflexive familiarity with (a) the six surfaces and their receipts, (b) the chapter-7 ordering constraints, (c) the three failure modes chapter 7 names (partial, phantom, retention drift), and (d) what incident-mode changes vs leaves alone.

**Prerequisites.**

- Chapter 07 — *Decommission and revocation runbook* (the whole chapter; this lab is its hands-on auditor-side companion).
- Chapter 05 — for SCIM target behaviour (grace hours, per-target receipts).
- Chapter 06 — for the OAuth / SPIFFE / rotation surfaces being torn down.
- Chapter 08 — for the D3 retention-cap default the retention-transfer stage enforces.
- Labs 01 and 02 recommended — the deny-rule and gate-function muscle memory transfers.
- A terminal with `python3` (≥ 3.10) and `jq`. Standard library only.
- A working directory you can create files in.

**Why it matters.** Chapter 7 is explicit: "A bundle with a missing receipt is a decommission that did not complete." Reading the chapter tells you the invariant exists. Building an auditor-side checker is the muscle memory for *catching* the invariant's violation when the bundle hits the inventory close-out step. Exercise 06 builds the runbook and simulation for `support-triager-01` from the operator's side; this lab is the inverse — the auditor reading a decommission bundle and refusing to close the inventory row until the six receipts and the ordering story are intact.

**Scope note.** No live AS, SCIM target, PDP, or vault is called. Every receipt in this lab is a local JSON file you author.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-305-03/{receipts,bundles,gate,records}
cd ~/lab-305-03
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-305-03`.

---

## Step 2 — Author the six canonical teardown receipts

Chapter 7's six surfaces, each with a canonical receipt shape. Author one file per surface; the content mirrors chapter 7's running `billing-assist-01` retirement example.

Create `receipts/oauth.json`:

```json
{
  "surface": "oauth_client",
  "agent_id": "billing-assist-01",
  "client_id": "agent-billing-assist-01",
  "tokens_revoked_count": 142,
  "remaining_cached_tokens_notified_via_caep": true,
  "revoked_at": "2026-12-20T08:12:00Z",
  "signer": "spiffe://corp.example.com/agent-platform-engineer"
}
```

Create `receipts/scim.json` — one entry per target, Slack with the 72h grace from chapter 5:

```json
{
  "surface": "scim_targets",
  "agent_id": "billing-assist-01",
  "targets": [
    {"target": "snowflake",      "http_status": 204, "deleted_at": "2026-12-20T08:15:00Z"},
    {"target": "looker",         "http_status": 204, "deleted_at": "2026-12-20T08:15:30Z"},
    {"target": "zendesk-finance","http_status": 204, "deleted_at": "2026-12-21T08:15:00Z", "grace_hours": 24},
    {"target": "slack-finance",  "http_status": 204, "deleted_at": "2026-12-23T08:15:00Z", "grace_hours": 72}
  ],
  "signer": "spiffe://corp.example.com/agent-platform-engineer"
}
```

Create `receipts/mcp.json`:

```json
{
  "surface": "mcp_registry",
  "agent_id": "billing-assist-01",
  "archived_at": "2026-12-20T08:20:00Z",
  "previous_scopes": [
    {"server": "stripe-billing-mcp", "scopes": ["invoices:read"]},
    {"server": "pricing-api",        "scopes": ["prices:read"]}
  ],
  "gateway_cache_cleared_at": "2026-12-20T08:20:10Z",
  "signer": "spiffe://corp.example.com/governance-engineer"
}
```

Create `receipts/policy.json`:

```json
{
  "surface": "policy_bundle",
  "agent_id": "billing-assist-01",
  "bundle_version_before": "bundles/billing-assist-01@v3",
  "bundle_version_after":  "bundles/billing-assist-01@v4",
  "commit_sha": "0f1a2b3c4d5e6f70d1e2f3a4b5c6d7e8f9a0b1c2",
  "regression_results": {"total": 420, "passed": 420, "failed": 0},
  "pdp_reload_confirmed_at": "2026-12-20T08:30:00Z",
  "signer": "spiffe://corp.example.com/governance-engineer"
}
```

Create `receipts/retention.json` — chapter 7's quiet-but-load-bearing surface:

```json
{
  "surface": "retention_transfer",
  "agent_id": "billing-assist-01",
  "operational_purge_schedule": "30-day rolling (unchanged)",
  "audit_retention_floor_days": 730,
  "lawful_basis": "legal obligation — EU AI Act Art 72",
  "dsr_contact": "privacy-request@corp.example.com",
  "custody_notes": "receipts transferred from s3://audit-receipts/billing-assist-01/ to s3://audit-residual/billing-assist-01/",
  "transferred_at": "2026-12-20T08:45:00Z",
  "signer": "spiffe://corp.example.com/ai-governance-analyst"
}
```

Create `receipts/model-garden.json`:

```json
{
  "surface": "model_garden",
  "agent_id": "billing-assist-01",
  "model_family": "claude-opus-4",
  "keys_revoked": ["anthropic-bk-billing-assist-01"],
  "provider_notified_at": "2026-12-20T08:50:00Z",
  "signer": "spiffe://corp.example.com/agent-platform-engineer"
}
```

Spot-check that every receipt names its surface and carries a signer + timestamp:

```bash
for f in receipts/*.json; do
  jq '{surface, signer: .signer[0:40]+"…",
       ts: (.revoked_at // .archived_at // .pdp_reload_confirmed_at // .transferred_at // .provider_notified_at // .targets[0].deleted_at)}' "$f"
done
```

**Checkpoint.** Six receipt files on disk, each with a `surface` discriminator and a signer. The signer varies by surface — chapter 7 assigns owners per stage; the chapter-7 "stages" table in the runbook template is the source of truth.

---

## Step 3 — Assemble the decommission bundle

Chapter 7 names the bundle shape explicitly. Create `bundles/decommission.bundle.json`:

```json
{
  "record_type": "decommission-bundle",
  "record_version": "2026.1",
  "agent_id": "billing-assist-01",
  "nominal_tier": 2,
  "triggering_event": "owner-initiated-retirement",
  "started_at": "2026-12-20T08:00:00Z",
  "completed_at": "2026-12-20T08:52:00Z",
  "status_transition_at": "2026-12-20T08:55:00Z",
  "receipts": {
    "oauth_client":        "receipts/oauth.json",
    "scim_targets":        "receipts/scim.json",
    "mcp_registry":        "receipts/mcp.json",
    "policy_bundle":       "receipts/policy.json",
    "retention_transfer":  "receipts/retention.json",
    "model_garden":        "receipts/model-garden.json"
  },
  "signatories": [
    {"role": "governance-engineer", "signed_at": "2026-12-20T08:55:00Z"},
    {"role": "governance-analyst",  "signed_at": "2026-12-20T08:54:00Z"},
    {"role": "dpo-finance",         "signed_at": "2026-12-20T08:53:00Z"}
  ],
  "post_decom_review_scheduled_at": "2026-12-23T15:00:00Z"
}
```

Three fields worth reading off:

- **`receipts.retention_transfer` is present.** Its absence is the "audit retention drift" failure mode chapter 7 names. The checker in step 4 refuses the bundle without it.
- **`status_transition_at` is after the retention receipt's `transferred_at`.** Chapter 7's ordering invariant is explicit: "Audit retention transfer before status transitions to decommissioned."
- **Three signatories** on an owner-initiated bundle. Chapter 7's incident-mode delta adds a fourth (incident commander) — step 7 exercises that.

**Checkpoint.** `bundles/decommission.bundle.json` on disk — the manifest the auditor reads.

---

## Step 4 — Implement the auditor-side completeness + ordering check

Create `gate/bundle_check.py`:

```python
#!/usr/bin/env python3
"""Chapter-7 auditor-side checker: completeness, ordering, SLO.

Pure function: takes a loaded bundle dict and a dict of loaded receipts
keyed by surface. Returns (ok, reasons)."""
from __future__ import annotations
import datetime as dt
import json


REQUIRED_SURFACES = (
    "oauth_client",
    "scim_targets",
    "mcp_registry",
    "policy_bundle",
    "retention_transfer",
    "model_garden",
)

# Tier-driven decommission SLOs. Chapter 7 "Timings and ordering".
SLO_MINUTES = {1: 15, 2: 60, 3: 24 * 60, 4: 72 * 60}

APPROVING_SIGNERS = {
    "oauth_client":       {"spiffe://corp.example.com/agent-platform-engineer"},
    "scim_targets":       {"spiffe://corp.example.com/agent-platform-engineer"},
    "mcp_registry":       {"spiffe://corp.example.com/governance-engineer"},
    "policy_bundle":      {"spiffe://corp.example.com/governance-engineer"},
    "retention_transfer": {"spiffe://corp.example.com/ai-governance-analyst",
                           "spiffe://corp.example.com/governance-analyst"},
    "model_garden":       {"spiffe://corp.example.com/agent-platform-engineer"},
}


def _parse(ts: str) -> dt.datetime:
    return dt.datetime.fromisoformat(ts.replace("Z", "+00:00"))


def _receipt_timestamp(r: dict) -> dt.datetime | None:
    for k in ("revoked_at", "archived_at", "pdp_reload_confirmed_at",
              "transferred_at", "provider_notified_at"):
        if k in r:
            return _parse(r[k])
    # SCIM: last per-target deleted_at
    if r.get("surface") == "scim_targets":
        ts = max(_parse(t["deleted_at"]) for t in r["targets"])
        return ts
    return None


def check_bundle(bundle: dict, receipts: dict) -> list[str]:
    reasons: list[str] = []

    # C1 — every required surface has a receipt key
    for s in REQUIRED_SURFACES:
        if s not in bundle.get("receipts", {}):
            reasons.append(f"C1 missing receipt for surface: {s}")

    # C2 — every receipt loads and claims its surface
    for s, r in receipts.items():
        if r.get("surface") != s:
            reasons.append(
                f"C2 receipt for {s} does not self-identify as surface={s} "
                f"(got {r.get('surface')!r})")

    # C3 — every receipt is signed by an approving signer for that surface
    for s, r in receipts.items():
        signer = r.get("signer")
        allowed = APPROVING_SIGNERS.get(s, set())
        if signer not in allowed:
            reasons.append(f"C3 {s}.signer {signer!r} not on approved list for this surface")

    # C4 — retention transfer precedes status_transition_at
    rt = receipts.get("retention_transfer")
    stx_raw = bundle.get("status_transition_at")
    if rt and stx_raw:
        rt_ts = _parse(rt["transferred_at"])
        stx_ts = _parse(stx_raw)
        if not (rt_ts < stx_ts):
            reasons.append(
                f"C4 retention_transfer at {rt_ts.isoformat()} is NOT before "
                f"status_transition_at {stx_ts.isoformat()}")
    elif stx_raw and not rt:
        reasons.append("C4 cannot verify ordering: retention_transfer receipt missing")

    # C5 — OAuth revocation precedes SCIM delete (chapter 7 ordering)
    oauth = receipts.get("oauth_client")
    scim  = receipts.get("scim_targets")
    if oauth and scim:
        oauth_ts = _parse(oauth["revoked_at"])
        scim_first = min(_parse(t["deleted_at"]) for t in scim["targets"])
        if not (oauth_ts < scim_first):
            reasons.append(
                f"C5 oauth_client.revoked_at {oauth_ts.isoformat()} not before "
                f"earliest SCIM delete {scim_first.isoformat()}")

    # C6 — immediate (grace=0 / grace absent) SCIM deletes complete within SLO
    #       for the nominal tier
    tier = bundle.get("nominal_tier")
    started = bundle.get("started_at")
    if scim and tier in SLO_MINUTES and started:
        started_ts = _parse(started)
        slo_minutes = SLO_MINUTES[tier]
        for t in scim["targets"]:
            if (t.get("grace_hours") or 0) == 0:
                dt_minutes = (_parse(t["deleted_at"]) - started_ts).total_seconds() / 60
                if dt_minutes > slo_minutes:
                    reasons.append(
                        f"C6 SCIM target {t['target']} (grace=0) completed in "
                        f"{dt_minutes:.0f} min > tier-{tier} SLO {slo_minutes} min")

    # C7 — incident-triggered bundles require an incident-commander signatory
    #       and a frozen-retention marker
    if bundle.get("triggering_event") == "incident-mode-escalation":
        roles = {s["role"] for s in bundle.get("signatories", [])}
        if "incident-commander" not in roles:
            reasons.append("C7 incident-mode bundle missing incident-commander signatory")
        if not bundle.get("audit_retention_frozen_at"):
            reasons.append("C7 incident-mode bundle missing audit_retention_frozen_at marker")

    return reasons


def _load(bundle_path: str) -> tuple[dict, dict]:
    with open(bundle_path) as fh:
        bundle = json.load(fh)
    receipts: dict[str, dict] = {}
    for s, path in bundle["receipts"].items():
        with open(path) as fh:
            receipts[s] = json.load(fh)
    return bundle, receipts


if __name__ == "__main__":
    import sys
    bundle, receipts = _load(sys.argv[1])
    reasons = check_bundle(bundle, receipts)
    if not reasons:
        print(json.dumps({"verdict": "allow"}, indent=2))
        sys.exit(0)
    print(json.dumps({"verdict": "deny", "reasons": reasons}, indent=2))
    sys.exit(2)
```

```bash
chmod +x gate/bundle_check.py
```

Two choices to internalise while reading:

- **`REQUIRED_SURFACES` is the chapter-7 floor.** Chapter 7: "Fewer surfaces may apply to a given agent; more may apply in specific contexts. The six listed here are the floor." Your checker rejects *fewer*; *more* is fine (the loop iterates `REQUIRED_SURFACES`, not `receipts.keys()`).
- **Grace hours are not an SLO breach.** C6 only tests `grace_hours == 0` targets against the nominal-tier SLO; the Slack 72h grace is deliberate, not drift. Chapter 5 and chapter 7 treat grace as a target-level attribute that modifies the SLO envelope per target.

**Checkpoint.** The auditor-side checker is on disk; its rules are chapter-7 invariants in executable form.

---

## Step 5 — Run the checker on the canonical bundle

```bash
./gate/bundle_check.py bundles/decommission.bundle.json
```

Expected:

```json
{
  "verdict": "allow"
}
```

**Checkpoint.** The canonical bundle passes every check.

---

## Step 6 — Construct three failure modes and watch each rule fire

Chapter 7 names three decommission failure modes to design against: **partial decommission**, **phantom receipt**, **audit retention drift**. Build one bundle for each; the checker should surface each.

### Failure A — partial decommission (C1)

Create `bundles/fail-partial.bundle.json` by copying the canonical bundle and removing the `"model_garden"` key from the `receipts` map.

```bash
./gate/bundle_check.py bundles/fail-partial.bundle.json
```

Expected:

```json
{
  "verdict": "deny",
  "reasons": ["C1 missing receipt for surface: model_garden"]
}
```

### Failure B — audit retention drift (C1 + C4)

Create `bundles/fail-retention-drift.bundle.json` by removing `"retention_transfer"` from the `receipts` map.

```bash
./gate/bundle_check.py bundles/fail-retention-drift.bundle.json
```

Expected (two reasons — missing and ordering-unverifiable):

```json
{
  "verdict": "deny",
  "reasons": [
    "C1 missing receipt for surface: retention_transfer",
    "C4 cannot verify ordering: retention_transfer receipt missing"
  ]
}
```

This is the exact "discovered only when a regulator asks" chapter-7 failure mode, caught at bundle-sign time instead of a year later.

### Failure C — ordering violation (C4)

Create `receipts/retention-late.json` as a copy of `receipts/retention.json` with `transferred_at` shifted to `"2026-12-20T09:00:00Z"` (five minutes after the bundle's `status_transition_at`). Create `bundles/fail-ordering.bundle.json` pointing `retention_transfer` at this file.

```bash
./gate/bundle_check.py bundles/fail-ordering.bundle.json
```

Expected:

```json
{
  "verdict": "deny",
  "reasons": [
    "C4 retention_transfer at 2026-12-20T09:00:00+00:00 is NOT before status_transition_at 2026-12-20T08:55:00+00:00"
  ]
}
```

**Checkpoint.** Three failure bundles, each caught by the specific chapter-7 invariant it violates.

---

## Step 7 — Build the incident-mode bundle and verify the delta

Chapter 7's incident-mode delta: **audit retention is frozen before anything else**, **SLOs tighten to tier-1 regardless of nominal tier**, **signatories expand with an incident commander**.

Create `bundles/incident-mode.bundle.json` as a copy of the canonical bundle with:

- `"triggering_event": "incident-mode-escalation"`.
- `"started_at": "2026-12-21T02:00:00Z"`.
- `"audit_retention_frozen_at": "2026-12-21T02:00:30Z"` — marker that retention was frozen as the first act.
- A fourth signatory: `{"role": "incident-commander", "signed_at": "2026-12-21T02:14:30Z"}`.
- SCIM `deleted_at` times tightened to fit the tier-1 15-minute SLO: `snowflake` at `2026-12-21T02:10:00Z`, `looker` at `2026-12-21T02:10:30Z`, `zendesk-finance` and `slack-finance` keep their grace windows but reference the new `started_at`.

Author `receipts/oauth-incident.json`, `receipts/scim-incident.json`, `receipts/mcp-incident.json`, `receipts/policy-incident.json`, `receipts/retention-incident.json`, `receipts/model-garden-incident.json` as copies with the tightened timestamps, and point `bundles/incident-mode.bundle.json` at them.

Patch `gate/bundle_check.py` for the tier-1 SLO at line C6 by overriding `nominal_tier` for incident bundles. You can do this inside the checker:

```python
# at the top of check_bundle, after loading bundle:
if bundle.get("triggering_event") == "incident-mode-escalation":
    tier_for_slo = 1
else:
    tier_for_slo = bundle.get("nominal_tier")
```

Replace the `tier = bundle.get("nominal_tier")` line in the C6 block with `tier = tier_for_slo`.

Run:

```bash
./gate/bundle_check.py bundles/incident-mode.bundle.json
```

Expected:

```json
{
  "verdict": "allow"
}
```

Now confirm the delta is enforced: author `bundles/incident-mode-no-ic.bundle.json` as a copy of the incident bundle with the `incident-commander` signatory removed. Run:

```bash
./gate/bundle_check.py bundles/incident-mode-no-ic.bundle.json
```

Expected:

```json
{
  "verdict": "deny",
  "reasons": ["C7 incident-mode bundle missing incident-commander signatory"]
}
```

Author `bundles/incident-mode-no-freeze.bundle.json` as a copy with `audit_retention_frozen_at` removed. Expected single-reason deny:

```json
{
  "verdict": "deny",
  "reasons": ["C7 incident-mode bundle missing audit_retention_frozen_at marker"]
}
```

**Checkpoint.** The incident-mode bundle shape passes; removing either the freeze marker or the incident commander produces a specific deny. "Incident decommission is faster because we skip steps" (chapter 7 anti-pattern) is refuted in code — the surface list is identical; only the clock and the signatories change.

---

## Step 8 — Map each check to the chapter-7 invariant it enforces

Author `records/invariant-catalog.md`. Target shape:

```markdown
| Check | Chapter 7 invariant | Failure mode (chapter 7 "three failure modes") |
|---|---|---|
| C1 | every surface in `REQUIRED_SURFACES` has a receipt | partial decommission |
| C2 | each receipt self-identifies with its surface | partial decommission (wrong artefact for a slot) |
| C3 | receipts signed by the per-surface approved signer | partial decommission (unverifiable ownership) |
| C4 | retention_transfer precedes status_transition_at | audit retention drift |
| C5 | OAuth revocation precedes SCIM delete | partial (ordering) |
| C6 | grace=0 SCIM deletes within nominal-tier SLO | partial (phantom-receipt via SLO breach) |
| C7 | incident-mode: incident-commander + audit_retention_frozen_at | incident-mode delta failure |
```

Add two lines on failure modes the lab does *not* catch and why:

- **Phantom receipt** — "a receipt returned 204 No Content but a subsequent reconciliation finds the account still active." The reconciler surfaces this; the bundle checker cannot, because the checker trusts the receipts' self-reported state. The reconciler is a complementary control, not a substitute.
- **Target refusal / legal hold** — a target that cannot delete (vendor refusal, legal hold) opens an exception; the decommission does not finalise. The bundle checker catches this indirectly via C1 (if the target's receipt is missing) but the actual exception workflow is outside the checker.

**Checkpoint.** `records/invariant-catalog.md` ties each check to the invariant and the failure mode.

---

## Final checkpoint

You now have:

1. The **six canonical teardown receipts** (`receipts/oauth.json`, `scim.json`, `mcp.json`, `policy.json`, `retention.json`, `model-garden.json`) in chapter-7 shape.
2. The **decommission bundle** manifest (`bundles/decommission.bundle.json`) with three signatories and a scheduled post-decom review.
3. The **auditor-side checker** (`gate/bundle_check.py`) — a pure function that enforces the chapter-7 completeness, ordering, and SLO invariants.
4. **Three failure bundles** — partial, retention drift, ordering — each producing a single-reason deny.
5. The **incident-mode bundle** with its two deltas (tighter SLO, incident commander, frozen-retention marker), and two surgical variants that trip C7.
6. The **invariant catalog** (`records/invariant-catalog.md`) tying each check to chapter 7's three failure-mode designations.

**What to do with the output.** Keep `~/lab-305-03/` as the reference when you tackle exercise-06 (runbook + simulation for `support-triager-01`). The lab produces muscle memory for the chapter-7 completeness and ordering invariants on the module's canonical example; the exercise builds the operator-side runbook that *produces* the receipts your checker *consumes*. Operator and auditor sides compose into the lifecycle slice of project-302.

**Stretch (optional, not evaluated).**

- Add C8: each SCIM target with `grace_hours > 0` must have **two receipts** — a soft-delete (`active: false`) at `started_at + <small>`, and a hard-delete at `started_at + grace_hours`. Chapter 7 names this split for the Slack-finance 72h grace example. Model it with per-target `soft_deleted_at` and `hard_deleted_at` fields.
- Add C9: the bundle's `completed_at` must be after the latest receipt timestamp across every surface — otherwise the bundle was sealed before the work was done.
- Extend the checker to produce a short *decommission report* in Markdown (digests printed, receipts linked, invariants listed, deny reasons bucketed). Mechanical transform from the bundle; no handwritten content. This is the chapter-7 "auditor-facing export" shape.
- Introduce a seventh surface for your org (e.g., `secrets_manager_binding`, `data_catalogue_owner`). Add it to `REQUIRED_SURFACES`; confirm the canonical bundle now fails C1 until a receipt is added. Chapter 7: "fewer surfaces may apply; more may apply in specific contexts. The six listed here are the floor."
