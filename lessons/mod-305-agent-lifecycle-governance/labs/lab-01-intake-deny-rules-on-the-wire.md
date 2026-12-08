# Lab 01 — Intake deny rules on the wire

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-2 intake schema and its deny semantics on the module's canonical running example, `billing-assist-01`. Build the valid form on disk, then produce a small battery of surgical mutations (missing DPO, automation-with-tier-1, prohibited-vs-allowed scope overlap, allowed region overlapping prohibited, output flagged special-category without a linked DPIA, no-rationale tier). Write the chapter-2 deny rules as rego and run them against every fixture. By the end you have reflexive familiarity with which field each rule guards and what the deny output looks like — the muscle memory that exercise-01 sits on top of.

**Prerequisites.**

- Chapter 02 — *Agent registration intake: an ISO/IEC 42005-shape impact assessment* (the whole chapter; this lab is its hands-on companion).
- Chapter 01 — for the "law and clerk" split: this role writes the rules; the analyst runs the validator.
- Chapter 08 — for the four Article 25 defaults each rule holds up.
- A terminal with `python3` (≥ 3.10), `jq`, and `yq` (any dialect that parses YAML to JSON — `yq` is the go-to; `python3 -c "import yaml,json,sys; print(json.dumps(yaml.safe_load(sys.stdin)))"` works too if yq is not installed).
- Optional (makes the rego step fun): `opa` ≥ 0.60 on PATH. If not installed, every check also runs as a small pure-Python validator you can copy inline — the lab shows both.
- A working directory you can create files in.

**Why it matters.** The exercises ask you to *produce* an intake form and *author* deny rules for an agent you've never seen (`support-triager-01`). That is a design exercise. The muscle memory underneath — "which field does this rule guard, what does the deny output literally say, which Article 25 default does it hold up" — comes from running existing rules against existing fixtures. That is this lab.

**Scope note.** No live PDP is called. Every artefact in this lab is a local YAML / JSON file you author or inspect. No network. `opa` is optional — the lab keeps a pure-Python fallback for every check.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-305-01/{intake,fixtures,policies,scripts}
cd ~/lab-305-01
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-305-01` with the four subdirectories created.

---

## Step 2 — Author the canonical `billing-assist-01` intake

The running example from chapter 2 is `billing-assist-01`. Save it exactly as chapter 2 presents it (a few fields trimmed for lab brevity — the structure is what matters). Create `intake/billing-assist-01.yaml`:

```yaml
agent_id: billing-assist-01
title: "Customer Billing Support Agent"
version: "1.0.0"
status: proposed
intake_submitted_at: "2026-12-01T13:40:00Z"
intake_submitted_by: "finance-eng-lead@corp.example.com"

use_case:
  purpose: >
    Assist Tier-1 finance support agents by answering invoice and refund
    questions grounded in the pricing API and Stripe billing data.
  intended_users: ["finance-support", "finance-eng-oncall"]
  prohibited_uses:
    - "Autonomous refund issuance above $25 without human co-sign"
  decision_support_or_automation: decision-support
  deployment_context: internal-only
  jurisdictions: ["US", "EU"]
  languages_supported: ["en", "fr", "de"]

data_flow:
  inputs:
    - source: "pricing-api.internal"
      transport: "https (mTLS, DPoP)"
      contents: "list-price lookups keyed on sku"
      data_domains: ["pricing_catalog"]
      pii: false
    - source: "stripe-billing-mcp"
      transport: "mcp over https"
      contents: "invoice list / invoice detail (NOT raw card data)"
      data_domains: ["customer_billing_metadata"]
      pii: true
      pii_categories: ["name", "email"]
      special_category: false
  outputs:
    - sink: "slack-finance-support"
      transport: "https"
      contents: "text summaries"
      data_domains: ["customer_billing_metadata"]
      pii: true
      special_category: false
      lawful_basis: "legitimate interest (customer support) + contract"
  storage:
    - store: "audit-genai-stream"
      kind: "opentelemetry-genai"
      retention_days: 730
      lawful_basis: "legal obligation (record-keeping)"
      residency: ["eu-west-1", "us-east-1"]

capability_fence:
  model_class: "general-purpose chat LLM"
  tool_scopes_allowed:
    - server: stripe-billing-mcp
      scopes: ["invoices:read"]
    - server: pricing-api
      scopes: ["prices:read"]
  tool_scopes_prohibited:
    - server: stripe-billing-mcp
      scopes: ["invoices:write", "refunds:write"]
  context_window_cap_tokens: 200000
  outbound_internet_access: false
  code_execution_tools: false
  memory_class: "session-scoped"
  autonomy_level: "assist"

blast_radius:
  tier_requested: 2
  tier_rationale: >
    Reads customer billing metadata for a six-figure customer base; writes
    only via human-approved refund requests. Tier-2 is correct because
    bad outputs could cause reputational harm, but no autonomous financial
    action is possible.
  worst_case_harm_scenarios:
    - "Discloses customer's billing address to wrong support agent in Slack"
  affected_populations:
    - "Corporate customers (n ≈ 180,000)"

accountability:
  owner_team: finance-eng
  technical_owner: alex.ng@corp.example.com
  product_owner: j.okafor@corp.example.com
  risk_owner: dpo-finance@corp.example.com
  escalation_chain:
    - role: "oncall"
      contact: "pagerduty:finance-eng-primary"
    - role: "dpo"
      contact: "dpo-finance@corp.example.com"
  review_cadence_months: 6

retention:
  operational_logs_days: 30
  audit_receipts_days: 730
  training_use: "no agent output is used for training without explicit re-consent"
  data_subject_rights_contact: "privacy-request@corp.example.com"

residency:
  processing_regions: ["us-east-1", "eu-west-1"]
  prohibited_regions: ["RU", "KP", "IR", "CN"]
  cross_border_transfer_mechanism: "SCCs 2021/914 (controller-to-controller)"
  model_inference_region_pinning: true

prior_art:
  replaces: "finance-support-macro-library"
  linked_dpia: "dpia/finance-support/2026.pdf"
  linked_fria: null
```

Sanity-check with `yq` (or the Python one-liner):

```bash
yq '{sections: keys}' intake/billing-assist-01.yaml
# or:
python3 -c "import yaml,json,sys; d=yaml.safe_load(open('intake/billing-assist-01.yaml')); print(json.dumps(list(d.keys())))"
```

Expected: a list of nine top-level sections (`agent_id`, `use_case`, `data_flow`, `capability_fence`, `blast_radius`, `accountability`, `retention`, `residency`, `prior_art`).

**Checkpoint.** `intake/billing-assist-01.yaml` is on disk with the chapter-2 nine-section shape.

---

## Step 3 — Author the chapter-2 deny rules

Chapter 2 names six deny rules by motivation:

- Missing `accountability.risk_owner`.
- `decision_support_or_automation == "automation"` with `tier > 2` and no senior-architect waiver.
- A `special_category: true` output without a linked DPIA.
- A `tool_scopes_allowed` scope that also appears in `tool_scopes_prohibited` (fence contradiction — called out in exercise-01's required rule set and backed by chapter 2's "the deny side is more important than the allow side").
- A `residency.processing_regions` entry that also appears in `residency.prohibited_regions`.
- A `blast_radius.tier_requested` without a non-empty `tier_rationale` (chapter 2's anti-pattern "We'll fill in the blast-radius rationale later").

Create `policies/intake-deny.rego`:

```rego
package aicg.intake.v1

# R1 — required signatory
deny[msg] {
  not input.accountability.risk_owner
  msg := "R1 missing accountability.risk_owner (DPO signatory)"
}

# R2 — automation at a dangerous tier without a waiver
deny[msg] {
  input.use_case.decision_support_or_automation == "automation"
  input.blast_radius.tier_requested <= 2
  not input.prior_art.senior_architect_waiver
  msg := sprintf(
    "R2 automation intent with tier %v requires a senior-architect waiver",
    [input.blast_radius.tier_requested])
}

# R3 — special-category output without a linked DPIA
deny[msg] {
  some i
  input.data_flow.outputs[i].special_category == true
  not input.prior_art.linked_dpia
  msg := sprintf(
    "R3 output %v flagged special_category but no prior_art.linked_dpia",
    [input.data_flow.outputs[i].sink])
}

# R4 — fence contradiction: same (server, scope) in both allowed and prohibited
deny[msg] {
  some i, j, s
  srv := input.capability_fence.tool_scopes_allowed[i].server
  srv == input.capability_fence.tool_scopes_prohibited[j].server
  s := input.capability_fence.tool_scopes_allowed[i].scopes[_]
  s == input.capability_fence.tool_scopes_prohibited[j].scopes[_]
  msg := sprintf(
    "R4 scope %v on server %v appears in BOTH tool_scopes_allowed and tool_scopes_prohibited",
    [s, srv])
}

# R5 — a processing region overlaps the prohibited list
deny[msg] {
  some r
  r := input.residency.processing_regions[_]
  r == input.residency.prohibited_regions[_]
  msg := sprintf("R5 processing region %v also appears in prohibited_regions", [r])
}

# R6 — tier requested without a tier_rationale
deny[msg] {
  input.blast_radius.tier_requested
  not input.blast_radius.tier_rationale
  msg := "R6 blast_radius.tier_requested present but tier_rationale missing"
}

deny[msg] {
  input.blast_radius.tier_rationale == ""
  msg := "R6 blast_radius.tier_rationale is empty"
}
```

If `opa` is on PATH, also author a pure-Python mirror (so the lab runs without `opa`). Create `scripts/intake_deny.py`:

```python
#!/usr/bin/env python3
"""Pure-Python mirror of the chapter-2 deny rules — deliberately verbose
so each rule is readable alongside its rego equivalent."""
import json
import sys


def deny(doc):
    out = []
    acc = doc.get("accountability") or {}
    uc  = doc.get("use_case") or {}
    br  = doc.get("blast_radius") or {}
    df  = doc.get("data_flow") or {}
    cf  = doc.get("capability_fence") or {}
    res = doc.get("residency") or {}
    pa  = doc.get("prior_art") or {}

    # R1
    if not acc.get("risk_owner"):
        out.append("R1 missing accountability.risk_owner (DPO signatory)")

    # R2
    if uc.get("decision_support_or_automation") == "automation" \
            and (br.get("tier_requested") or 99) <= 2 \
            and not pa.get("senior_architect_waiver"):
        out.append(
            f"R2 automation intent with tier {br.get('tier_requested')} "
            "requires a senior-architect waiver")

    # R3
    for o in df.get("outputs", []) or []:
        if o.get("special_category") is True and not pa.get("linked_dpia"):
            out.append(
                f"R3 output {o.get('sink')} flagged special_category "
                "but no prior_art.linked_dpia")

    # R4 — fence contradiction
    allowed = cf.get("tool_scopes_allowed") or []
    prohibited = cf.get("tool_scopes_prohibited") or []
    for a in allowed:
        for p in prohibited:
            if a.get("server") != p.get("server"):
                continue
            overlap = set(a.get("scopes") or []) & set(p.get("scopes") or [])
            for s in overlap:
                out.append(
                    f"R4 scope {s} on server {a.get('server')} appears "
                    "in BOTH tool_scopes_allowed and tool_scopes_prohibited")

    # R5
    proc = set(res.get("processing_regions") or [])
    prohib = set(res.get("prohibited_regions") or [])
    for r in sorted(proc & prohib):
        out.append(f"R5 processing region {r} also appears in prohibited_regions")

    # R6
    if br.get("tier_requested") is not None:
        rationale = br.get("tier_rationale")
        if rationale is None:
            out.append("R6 blast_radius.tier_requested present but tier_rationale missing")
        elif str(rationale).strip() == "":
            out.append("R6 blast_radius.tier_rationale is empty")

    return out


if __name__ == "__main__":
    doc = json.load(sys.stdin)
    findings = deny(doc)
    if not findings:
        print(json.dumps({"verdict": "allow", "findings": []}, indent=2))
        sys.exit(0)
    print(json.dumps({"verdict": "deny", "findings": findings}, indent=2))
    sys.exit(2)
```

Mark it executable:

```bash
chmod +x scripts/intake_deny.py
```

Also author a small helper that converts your intake YAML to the JSON the checker expects. Create `scripts/yaml2json.py`:

```python
#!/usr/bin/env python3
import json
import sys
import yaml

json.dump(yaml.safe_load(sys.stdin), sys.stdout)
```

```bash
chmod +x scripts/yaml2json.py
```

**Checkpoint.** `policies/intake-deny.rego` and `scripts/intake_deny.py` (plus `scripts/yaml2json.py`) all exist. The rules are the chapter-2 motivations, encoded.

---

## Step 4 — Run the checker against the valid canonical form

```bash
./scripts/yaml2json.py < intake/billing-assist-01.yaml | ./scripts/intake_deny.py
```

Expected:

```json
{
  "verdict": "allow",
  "findings": []
}
```

If `opa` is on PATH, run the rego equivalent (same verdict expected):

```bash
./scripts/yaml2json.py < intake/billing-assist-01.yaml \
  > fixtures/.tmp-input.json
opa eval --format=pretty --data policies/intake-deny.rego \
  --input fixtures/.tmp-input.json \
  'data.aicg.intake.v1.deny'
# Expected: `[]`
```

**Checkpoint.** The canonical `billing-assist-01` intake passes both the rego ruleset and the Python mirror.

---

## Step 5 — Build six surgical mutations and watch each rule fire

Every mutation is the *smallest possible edit* that trips exactly one rule. Keep each mutation in `fixtures/` as its own YAML — it's instructive to diff them against the canonical form.

Create `fixtures/mut-01-missing-risk-owner.yaml` as a copy of `intake/billing-assist-01.yaml` with:

```yaml
# drop the risk_owner line entirely under accountability
accountability:
  owner_team: finance-eng
  technical_owner: alex.ng@corp.example.com
  product_owner: j.okafor@corp.example.com
  # risk_owner: dpo-finance@corp.example.com   # removed
  escalation_chain:
    - role: "oncall"
      contact: "pagerduty:finance-eng-primary"
  review_cadence_months: 6
```

Create `fixtures/mut-02-automation-tier2.yaml` with `decision_support_or_automation: automation`:

```yaml
use_case:
  purpose: "..."
  intended_users: ["..."]
  decision_support_or_automation: automation   # flipped
  deployment_context: internal-only
# ...
```

Create `fixtures/mut-03-special-cat-no-dpia.yaml` with:

```yaml
data_flow:
  outputs:
    - sink: "slack-finance-support"
      transport: "https"
      contents: "text summaries"
      data_domains: ["customer_billing_metadata"]
      pii: true
      special_category: true   # flipped
      lawful_basis: "legitimate interest (customer support)"
# ...
prior_art:
  replaces: "finance-support-macro-library"
  linked_dpia: null   # removed
```

Create `fixtures/mut-04-scope-contradiction.yaml` — the same scope on the same server in both lists:

```yaml
capability_fence:
  # ...
  tool_scopes_allowed:
    - server: stripe-billing-mcp
      scopes: ["invoices:read", "refunds:write"]   # refunds:write added
    - server: pricing-api
      scopes: ["prices:read"]
  tool_scopes_prohibited:
    - server: stripe-billing-mcp
      scopes: ["invoices:write", "refunds:write"]
```

Create `fixtures/mut-05-region-overlap.yaml`:

```yaml
residency:
  processing_regions: ["us-east-1", "eu-west-1", "RU"]   # RU added
  prohibited_regions: ["RU", "KP", "IR", "CN"]
```

Create `fixtures/mut-06-missing-tier-rationale.yaml`:

```yaml
blast_radius:
  tier_requested: 2
  tier_rationale: ""   # blanked
  worst_case_harm_scenarios:
    - "Discloses customer's billing address to wrong support agent in Slack"
  affected_populations:
    - "Corporate customers (n ≈ 180,000)"
```

For each mutation copy the full canonical YAML and apply only the shown diff. Then run the checker across all six, one by one:

```bash
for f in fixtures/mut-*.yaml; do
  echo "=== $f ==="
  ./scripts/yaml2json.py < "$f" | ./scripts/intake_deny.py || true
  echo
done
```

Expected (one-rule-per-mutation — the rule IDs vary by fixture):

- `mut-01` → `R1 missing accountability.risk_owner (DPO signatory)`.
- `mut-02` → `R2 automation intent with tier 2 requires a senior-architect waiver`.
- `mut-03` → `R3 output slack-finance-support flagged special_category but no prior_art.linked_dpia`.
- `mut-04` → `R4 scope refunds:write on server stripe-billing-mcp appears in BOTH tool_scopes_allowed and tool_scopes_prohibited`.
- `mut-05` → `R5 processing region RU also appears in prohibited_regions`.
- `mut-06` → `R6 blast_radius.tier_rationale is empty`.

**Checkpoint.** Every fixture produces exactly its intended rule firing with a specific, auditable message. Clean, bucketable, test-oracle-able output — this is what an analyst would see when the validator returns the form to a submitter.

---

## Step 6 — Compose two mutations into one fixture and read the ordered findings

Real submissions fail in clusters. Create `fixtures/mut-cluster.yaml` by applying *both* the mut-01 and the mut-04 diffs to the canonical form (drop `risk_owner`; add `refunds:write` to `tool_scopes_allowed` for `stripe-billing-mcp`).

Run:

```bash
./scripts/yaml2json.py < fixtures/mut-cluster.yaml | ./scripts/intake_deny.py
```

Expected (order may vary; both rules fire):

```json
{
  "verdict": "deny",
  "findings": [
    "R1 missing accountability.risk_owner (DPO signatory)",
    "R4 scope refunds:write on server stripe-billing-mcp appears in BOTH tool_scopes_allowed and tool_scopes_prohibited"
  ]
}
```

Two observations an analyst would make looking at this output:

- The findings are **enumerable**. "The form is broken" is useless; `R1 + R4` is actionable.
- The findings are **specific** — they name the field and the value. "Something wrong with capability_fence" would not survive an auditor's "please show me the specific rule that fired."

This is why chapter 2 insists the validator be machine-run and the rules be authored in code, not Google Docs.

**Checkpoint.** The cluster fixture surfaces both findings with specific messages.

---

## Step 7 — Map each rule to its Article 25 default

Chapter 8's table lists which Article 25 default each intake field holds up. Write a short mapping as `policies/intake-deny.article25.md`. Target shape:

```markdown
| Rule | Field it guards | Article 25 default (chapter 8) | Why |
|---|---|---|---|
| R1 | accountability.risk_owner | — (organisational control; feeds D3 retention + DPO sign-off on D1/D2) | ensures the DPO signs off before the form advances |
| R2 | use_case.decision_support_or_automation + blast_radius.tier_requested | D1 data minimisation, D2 purpose binding | "automation with legal effects" is GDPR Article 22 territory; the gate pushes to re-scope purpose |
| R3 | data_flow.outputs[*].special_category | D1 data minimisation | special-category data under Art 9 needs a DPIA-grade justification before leaving the fence |
| R4 | capability_fence.tool_scopes_{allowed, prohibited} | D4 default-deny on new data domains (via scope) | fence contradiction erases the explicit-deny signal that makes scope creep auditable |
| R5 | residency.{processing_regions, prohibited_regions} | D1 (scope of processing) | a processing region that is also prohibited means the residency section does not actually constrain |
| R6 | blast_radius.tier_rationale | D4 (tier is the input to default-deny freshness) + audit substance | a tier number without rationale is a tier that cannot be defended in post-incident review |
```

Fill it in from the chapter-8 "compact reference" table. (This is the exact lookup a DPO asks for when they want to know "does the intake schema actually enforce Article 25" — chapter-8 position: "The DPIA is the record; the schema is the enforcement.")

**Checkpoint.** `policies/intake-deny.article25.md` ties each rule to the Article 25 default it supports.

---

## Final checkpoint

You now have:

1. The canonical **`billing-assist-01` intake form** on disk in chapter-2 nine-section shape (`intake/billing-assist-01.yaml`).
2. The **chapter-2 deny rules** in two forms — rego (`policies/intake-deny.rego`) and pure-Python mirror (`scripts/intake_deny.py`) — so the lab runs with or without `opa`.
3. **Six surgical mutation fixtures** (`fixtures/mut-01-…yaml` … `mut-06-…yaml`), each tripping exactly one rule with a specific message.
4. A **cluster fixture** that trips two rules at once and produces an enumerable deny list.
5. An **Article 25 crosswalk** (`policies/intake-deny.article25.md`) mapping each rule to the chapter-8 default it holds up.

**What to do with the output.** Keep `~/lab-305-01/` as a reference when you tackle exercise-01. The exercise is the from-scratch version against `support-triager-01`; this lab's rules, fixtures, and article-25 crosswalk show what "finished, auditable, and chapter-8-aligned" looks like on a canonical agent. Lab 02 builds on this by authoring the **certification gate** that consumes a registered intake.

**Stretch (optional, not evaluated).**

- Add rule R7 that denies when `data_flow.outputs[*].lawful_basis` is empty or missing (chapter 2's "Structural constraint" in exercise-01's schema requirements). Author it in both rego and Python; add a mutation fixture.
- Add rule R8 that denies when `capability_fence.outbound_internet_access == true` and `blast_radius.tier_requested <= 2` (chapter 2 anti-pattern — tier-1/2 agents should not reach the open internet by default).
- Produce an exit-code mapping for the Python checker: `0` on allow, `2` on deny, `3` on structural parse error, so CI can bucket results — the mapping the governance analyst's intake-processing pipeline runs on.
- Hand-walk the `review_cadence_months` field: at tier-2 chapter 2 defaults it to 6; author a rule R9 that denies tier-1 forms with `review_cadence_months > 3` and tier-2 forms with `review_cadence_months > 6`. The point is to internalise that the intake schema encodes the *review cadence* for the chapter-3 recertification cycle, not just the data-domain surface.
