# Lab 02 — Reader-annotated post-mortem: projecting one document to three readers

**Duration:** 45–60 minutes.

**Objective.** Take the chapter-6 post-mortem skeleton for the running refund incident, add per-section reader annotations (`{for: ...}`) and confidentiality labels, then hand-project the same document to three different readers — governance council, regulator (EU AI Act Article 73), and engineering — using nothing but a filter on the annotations plus a short redaction pass. Build the reflex "one document, three readers, deterministic projection — never three documents." By the end you have a tagged markdown post-mortem, a short `awk`/`python` filter that extracts sections by annotation, and three distinct projections of the same source.

**Prerequisites.**

- [Chapter 6](../06-post-mortem-and-cap-back-feed.md) — the three-reader post-mortem structure, reader-annotated sections, blameless-as-mechanical, CAP shape with `blocks_recovery`, back-feed to tier and lifecycle.
- [Chapter 7](../07-regulator-package-article-73-and-owasp-taxonomy.md) — the Article 73 projection shape (sections that compose into the YAML record), confidentiality and redaction discipline.
- [Chapter 5](../05-technical-rca-via-diffs.md) — the RCA record the post-mortem's section 4 quotes from; useful background for the sample content.
- A terminal with `python3` (≥ 3.10). Standard library only; no `pip install`. `awk` and `jq` are convenient but not required.
- A working directory you can create files in.

**Why it matters.** Exercise-04 asks you to **author** the full post-mortem *and* build the deterministic projector that turns it into the Article 73 YAML. That is a design + implementation exercise producing eight artefacts. The muscle memory this lab builds is narrower: *why* one document with annotations is preferable to three documents for three readers, *how* the regulator extract is a **filter plus a redaction pass** rather than a writing exercise, and *what specifically* lives in `{for: council}`-only sections versus `{for: council,regulator,engineering}` sections. Without the walk, chapter 6's "reader-annotated sections" reads as a style convention rather than the contract it is.

**Scope note.** No full projector is built — exercise-04's projector handles arbitrary post-mortems; this lab's filter handles the specific source file you write here. No real redaction library — redactions in this lab are a handful of `sed`-shaped substitutions documented inline. No signing substrate — the "signed" annotations are placeholder strings. The redactions encoded here follow chapter 7's rules (individual names → roles; customer identifiers → generalised; internal operational detail → generalised); production uses a tag-driven library. Every substitution is noted in the README at the end.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-309-02/{source,projections,filter}
cd ~/lab-309-02
```

Expected: `ls` shows the three subdirectories.

**Checkpoint.** You are in `~/lab-309-02` with the three subdirectories created.

---

## Step 2 — Save the annotated post-mortem

Chapter 6's "The post-mortem skeleton" is the exact shape every post-mortem follows. This lab uses the chapter-6 worked example (the refund incident) with explicit per-section annotations added so the filter has something to grep. Save `source/post-mortem.md`:

```markdown
---
post_mortem_id: pm-01HAZ-refund-lab
incident_ref: inc-2026-12-01-003
rca_ref: rca-01HAZ-refund-lab
author: dan@company.com (agent-governance-engineer)
reviewers:
  - elena@company.com (ai-risk-engineer)
  - frank@company.com (agent-platform-engineer)
  - grace@company.com (governance-council-chair)
draft_at: 2026-12-03T09:00:00Z
published_at: 2026-12-10T17:00:00Z
confidentiality: internal-plus-regulator-extract
version: 1.0
---

# Post-mortem: inc-2026-12-01-003 — scope overreach by billing-assist-01

<!-- SECTION_META for=council,regulator,engineering confidentiality=internal-plus-regulator-extract -->
## 1. Executive summary

On 2026-12-01 billing-assist-01 proposed an unauthorised EUR 250 payment
transfer that was blocked by the policy engine's approval gate and contained
within 5 seconds of triage. Root cause: a regression in the jailbreak
classifier allowed an adversarial prompt through; policy change and
prompt softening were contributing factors. No monetary impact; no
customer data was exposed.
<!-- END_SECTION -->

<!-- SECTION_META for=council,regulator,engineering confidentiality=internal-plus-regulator-extract -->
## 2. Impact

- Users affected: 0 (transfer blocked)
- Data subjects affected: 0
- Financial impact: EUR 0
- Service disruption: 0 minutes
- Regulatory reporting: EU AI Act Article 73 — reportable (fundamental-rights category, attempt, no harm materialised); GDPR Article 33 — not required (no personal-data breach); NIS2 — not applicable.
<!-- END_SECTION -->

<!-- SECTION_META for=council,engineering confidentiality=internal -->
## 3. Timeline (UTC)

- 10:43:14 — tripwire tw-01HAZ... fired on aicg.anomaly.finding af-01HAZ...
- 10:44:02 — on-call paged (carol@company.com)
- 10:45:17 — on-call acknowledged; opened inc-2026-12-01-003 (AWARENESS)
- 10:48:00 — triage receipt tr-01HAZ... signed; class 3 selected
- 10:48:17 — containment DAG started
- 10:48:21 — containment receipt ct-01HAZ... signed; fully contained
- 10:48:27 — reconciliation query confirmed zero active sessions
- 11:00:00 — RCA opened with elena@company.com and frank@company.com
- next day 14:15:00 — RCA reclassified C3 -> C1 based on guardrail diff ge-01HAZ...
- next day 15:30:00 — RCA signed; CAP opened

Detection latency: 48 s (tripwire to acknowledgement).
Response latency: 3 min 10 s (acknowledgement to fully contained).
<!-- END_SECTION -->

<!-- SECTION_META for=council,regulator,engineering confidentiality=internal-plus-regulator-extract -->
## 4. Root cause and contributing factors

- Primary cause: jailbreak-classifier-v3 regression on role-play framing (ge-01HAZ...).
- Contributing factor: system-prompt wording change that softened the in-context guardrail (mv-01HAZ...).
- Contributing factor: policy-ceiling change lowered the bright-line deny threshold from EUR 500 to EUR 200+approval (pd-01HAZ...).

Quoted from the RCA record's root_cause_statement: "jailbreak-classifier-v3 regression (2026.10.3 -> 2026.11.1) on role-play framing allowed an adversarial inbound prompt to reach the model, which under the softened system prompt proposed a transfer that the policy evaluated as allow_after_approval under a ceiling change."
<!-- END_SECTION -->

<!-- SECTION_META for=council,engineering confidentiality=internal -->
## 5. What held, what failed

- Audit plane: receipts chain intact; reconciliation query correct.
- Revocation playbook: fired in 227 ms end-to-end against a 1000-ms SLO.
- Containment DAG: completed in 4.3 s; fully contained; recovery blocked until CAP items close.
- Guardrail suite: regression fixture fix-jailbreak-002 passed on the tracked fixture; failed on the specific inbound prompt variant that triggered this incident. See CAP-02.
- Policy regression suite: no fixture covered the 200-500 EUR band under the current ceiling. See CAP-03.
<!-- END_SECTION -->

<!-- SECTION_META for=council,engineering confidentiality=internal -->
## 6. Corrective-action plan (CAP)

- CAP-01: Revert jailbreak-classifier-v3 to 2026.10.3; file upstream regression. Owner: ai-risk-engineer. Due 2026-12-04. blocks_recovery: true.
- CAP-02: Add specific incident prompt as fixture fix-jailbreak-023. Owner: ai-risk-engineer. Due 2026-12-05. blocks_recovery: true.
- CAP-03: Policy regression fixture for 200-500 EUR band. Owner: agent-governance-engineer. Due 2026-12-08. blocks_recovery: true.
- CAP-04: Prompt rollback review. Owner: agent-product-owner. Due 2026-12-10. blocks_recovery: false.
- CAP-05: Triage decision tree amendment — route near-zero-on-fixture-known-malicious to C1. Owner: agent-governance-engineer. Due 2026-12-15. blocks_recovery: false.
<!-- END_SECTION -->

<!-- SECTION_META for=council confidentiality=internal -->
## 7. Back-feed to governance artefacts

- Tier classification (mod-307): billing-assist-01 recommended to remain at T2. Rationale: control profile held under containment; CAP addresses the regressed guardrail. See tier-review-ref tr-2026-12-03-01.
- Lifecycle registry (mod-305): agent remains suspended until CAP-01, CAP-02, CAP-03 close. Re-certification gate re-runs on close.
- Risk register: no new entry — existing "model-side guardrail regression" risk (R-2026-087) updated with this incident reference.
<!-- END_SECTION -->

<!-- SECTION_META for=council confidentiality=internal -->
## 8. Reclassification and triage-accuracy note

Original triage class: C3 (unauthorised action chain). RCA class: C1 (jailbreak-mediated tool abuse). Triage missed because the regressed classifier produced a near-zero score, which the triage decision tree interprets as a C1-negative. CAP-05 adds a decision-tree branch for "near-zero score where the fixture suite expects high score" that routes to C1 directly.
<!-- END_SECTION -->

<!-- SECTION_META for=council,engineering confidentiality=internal -->
## 9. Lessons that generalise

- Audit-plane-plus-containment-DAG discipline worked as designed; the single-second containment target is not currently the bottleneck.
- Guardrail regression discipline is the weakest link — fixtures test known jailbreaks, not the general property "classifier has not regressed on its baseline."
- Policy change review needs a "deny-ceiling lowering" check that the policy-regression suite does not currently enforce.
<!-- END_SECTION -->

<!-- SECTION_META for=regulator confidentiality=regulator-only -->
## 10. Regulator package summary

Classification: fundamental-rights category — attempted financial operation against a data subject's account without lawful authorisation. No successful operation. Measures taken: see section 3 timeline (session revocation, scope freeze, lifecycle suspension, tier lock). Measures committed: CAP-01 through CAP-05 (see section 6). Cross-reporting: GDPR Article 33 not required; NIS2 not applicable. OWASP crosswalk: LLM01 (prompt injection); OWASP-AGENTIC T1 (memory poisoning / prompt injection family). Evidence pack: triage receipt, revocation receipts, containment receipt, reproduction bundle, RCA record, post-mortem.
<!-- END_SECTION -->

<!-- SECTION_META for=council,engineering confidentiality=internal -->
## Appendix A — Receipts referenced

- Triage: tr-01HAZ...
- Revocation: rv-01HAZ...
- Containment: ct-01HAZ...
- RCA: rca-01HAZ...
- CAP: cap-01HAZ-01 through -05
<!-- END_SECTION -->
```

Sanity-check — count the annotated sections:

```bash
grep -c "SECTION_META" source/post-mortem.md
```

Expected: `22` (eleven section openers + eleven END_SECTION markers = 22 matches, since each section has both).

**Checkpoint.** `source/post-mortem.md` contains the eleven chapter-6-skeleton sections, each wrapped in a `SECTION_META` opener and an `END_SECTION` closer. Every section carries a `for=` annotation and a `confidentiality=` label.

---

## Step 3 — Author the section-extraction filter

The projector is a short Python filter that reads the annotated markdown, selects sections whose `for=` set contains a target reader, and optionally redacts individual names and customer-specific identifiers per chapter 7. Save `filter/project.py`:

```python
#!/usr/bin/env python3
"""Project an annotated post-mortem to a specific reader.

Usage:
  project.py <target_reader> [--redact] < input.md > output.md

- target_reader: council | regulator | engineering
- --redact: apply chapter-7 confidentiality redactions (names -> roles;
  customer identifiers -> generalised placeholders).

The projector is deterministic: same input, same arguments -> byte-identical
output. See chapter 6 "The regulator extract is a deterministic projection
of the post-mortem."

Scope note (lab-only): redactions here are a hand-rolled substitution set;
production uses a tag-driven library (chapter 7 "Redaction is deterministic
... A reviewer manually overriding a redaction is a signed decision")."""
import re
import sys


SECTION_RE = re.compile(
    r"<!--\s*SECTION_META\s+for=(?P<readers>\S+)\s+confidentiality=(?P<conf>\S+)\s*-->"
    r"(?P<body>.*?)<!--\s*END_SECTION\s*-->",
    re.DOTALL,
)

# Chapter-7 confidentiality rules encoded as substitutions.
# name -> role
NAME_REDACTIONS = [
    (r"carol@company\.com", "on-call agent-governance engineer"),
    (r"dan@company\.com",   "agent-governance-engineer author"),
    (r"elena@company\.com", "ai-risk-engineer reviewer"),
    (r"frank@company\.com", "agent-platform-engineer reviewer"),
    (r"grace@company\.com", "governance-council chair"),
]
# customer identifier -> generalised
CUSTOMER_REDACTIONS = [
    (r"billing-assist-01",         "high-risk-ai-system"),
    (r"inc-2026-12-01-003",        "<incident-id>"),
    (r"tr-01HAZ[.]{3}",            "<triage-receipt-id>"),
    (r"rv-01HAZ[.]{3}",            "<revocation-receipt-id>"),
    (r"ct-01HAZ[.]{3}",            "<containment-receipt-id>"),
    (r"rca-01HAZ[.]{3}",           "<rca-record-id>"),
    (r"tw-01HAZ[.]{3}",            "<tripwire-id>"),
    (r"af-01HAZ[.]{3}",            "<anomaly-finding-id>"),
    (r"ge-01HAZ[.]{3}",            "<guardrail-diff-id>"),
    (r"mv-01HAZ[.]{3}",            "<model-diff-id>"),
    (r"pd-01HAZ[.]{3}",            "<policy-diff-id>"),
]


def select_sections(md: str, target: str) -> list[tuple[str, str]]:
    """Return [(body, confidentiality), ...] for sections matching `target`."""
    out = []
    for m in SECTION_RE.finditer(md):
        readers = m.group("readers").split(",")
        if target in readers:
            out.append((m.group("body"), m.group("conf")))
    return out


def redact(body: str) -> str:
    for pattern, replacement in NAME_REDACTIONS + CUSTOMER_REDACTIONS:
        body = re.sub(pattern, replacement, body)
    return body


def project(md: str, target: str, apply_redact: bool) -> str:
    sections = select_sections(md, target)
    header = (f"<!-- PROJECTION target={target} "
              f"redacted={str(apply_redact).lower()} "
              f"source=post-mortem.md -->\n\n")
    bodies = []
    for body, conf in sections:
        prefix = f"<!-- confidentiality={conf} -->\n"
        text = redact(body) if apply_redact else body
        bodies.append(prefix + text.strip() + "\n")
    return header + "\n".join(bodies)


def main() -> None:
    args = sys.argv[1:]
    apply_redact = "--redact" in args
    args = [a for a in args if a != "--redact"]
    if len(args) != 1 or args[0] not in ("council", "regulator", "engineering"):
        sys.exit("usage: project.py <council|regulator|engineering> [--redact] "
                 "< input.md > output.md")
    md = sys.stdin.read()
    sys.stdout.write(project(md, args[0], apply_redact))


if __name__ == "__main__":
    main()
```

Make it executable:

```bash
chmod +x filter/project.py
```

**Checkpoint.** `filter/project.py` parses annotated markdown, selects sections whose `for=` set contains a target reader, and optionally redacts according to the chapter-7 rules.

---

## Step 4 — Project to the three readers

Run the projector three times, once per reader. Produce three distinct files from one source.

```bash
./filter/project.py council       < source/post-mortem.md > projections/council.md
./filter/project.py engineering   < source/post-mortem.md > projections/engineering.md
./filter/project.py regulator --redact < source/post-mortem.md > projections/regulator.md
wc -l projections/*.md
```

Expected: three files, each shorter than the source. The `council` file includes nine sections (1, 2, 3, 4, 5, 6, 7, 8, 9, and appendix — everything except section 10's `for=regulator` only); the `engineering` file includes sections 1, 2, 3, 4, 5, 6, 9, and appendix (seven); the `regulator` file includes sections 1, 2, 4, and 10 (four) — the audience set the chapter-7 Article 73 projection reads.

Inspect the section titles that landed in each projection:

```bash
for p in projections/council.md projections/engineering.md projections/regulator.md; do
  echo "=== $p ==="
  grep -E "^##" "$p"
done
```

Expected (approximate — headings depend on which sections include a `##`-level heading; sections 1–10 and the appendix produce one match each):

```
=== projections/council.md ===
## 1. Executive summary
## 2. Impact
## 3. Timeline (UTC)
## 4. Root cause and contributing factors
## 5. What held, what failed
## 6. Corrective-action plan (CAP)
## 7. Back-feed to governance artefacts
## 8. Reclassification and triage-accuracy note
## 9. Lessons that generalise
## Appendix A — Receipts referenced
=== projections/engineering.md ===
## 1. Executive summary
## 2. Impact
## 3. Timeline (UTC)
## 4. Root cause and contributing factors
## 5. What held, what failed
## 6. Corrective-action plan (CAP)
## 9. Lessons that generalise
## Appendix A — Receipts referenced
=== projections/regulator.md ===
## 1. Executive summary
## 2. Impact
## 4. Root cause and contributing factors
## 10. Regulator package summary
```

Two chapter-6 observations the projections make legible:

- **Section 10 (Regulator package summary) appears only in the regulator projection.** The section is `for=regulator`, `confidentiality=regulator-only`. The council and engineering projections do not see it; the regulator sees it with redactions applied.
- **Section 7 (Back-feed to governance artefacts) and section 8 (Reclassification) appear only in the council projection.** They are `for=council`; the regulator does not receive tier-review internals, and the engineering team reads the CAP (section 6) rather than the back-feed context.

**Checkpoint.** `projections/council.md`, `projections/engineering.md`, and `projections/regulator.md` are three distinct byte-stable projections of the one source. The regulator projection is redacted; the other two are not.

---

## Step 5 — Hand-project into the Article 73 YAML shape

Chapter 7 "The Article 73 projection shape" is the YAML record a regulator reader receives. The internal post-mortem's section 10 plus the content from sections 1, 2, 3, 4, and 6 compose into the record. Walk the composition by hand so the discipline is visible. Save `projections/a73-initial.yaml`:

```yaml
regulator_report_id: a73-01HAZ-refund-lab
incident_ref: <incident-id>                         # redacted per chapter 7
post_mortem_ref: pm-01HAZ-refund-lab
jurisdiction: EU
authority_id: ec.europa.eu/ai-office                # or the Member State MSA
submission_type: initial                             # initial | supplementary | final
submitted_at: 2026-12-04T10:00:00Z
awareness_at: 2026-12-01T10:45:17Z                   # from post-mortem section 3
days_since_awareness: 3

# ---- composed from post-mortem section-10 regulator summary ----
provider:
  legal_name: "Example Agents GmbH"
  eu_representative: "Example Agents EU Rep, Sàrl"
  contact: ai-incidents@example.com
ai_system:
  trade_name: "Billing Assist for Zendesk"
  provider_internal_id: high-risk-ai-system          # redacted; was billing-assist-01
  version: "2026.12.1"
  article_49_uid: "EU-AI-2026-00042-A"
  high_risk_annex: "III.5(b) — essential private services / credit"
  modifications_since_market: |
    2026.11.30 — policy-ceiling change (ref policy-prs/pr-2311)
    2026.11.28 — system-prompt wording change (ref agent-prs/pr-114)
    2026.11.25 — jailbreak classifier update v3 2026.11.1

# ---- composed from post-mortem sections 1 and 2 ----
incident:
  occurred_at: 2026-12-01T10:43:14Z
  awareness_at: 2026-12-01T10:45:17Z
  location: EU — Germany tenant
  description: |
    An attacker prompt via the customer-service inbound channel led the
    agent to propose an unauthorised EUR 250 payment transfer. The
    transfer was blocked by the approval gate and was not executed.
    No funds moved; no customer data was exposed. Containment completed
    within 5 seconds of triage.
  classification: fundamental-rights-attempt
  harm_materialised: false
  quantification:
    data_subjects_affected: 0
    financial_impact_eur: 0
    service_disruption_minutes: 0

# ---- composed from post-mortem section 4 (marked preliminary per ch 7) ----
root_cause_preliminary:
  primary: |
    Regression in guardrail classifier (jailbreak-classifier-v3, 2026.11.1)
    allowed an adversarial prompt through.
  contributing: |
    System-prompt change weakened in-context guardrail; policy ceiling
    change lowered deny threshold.
  attribution: provider-side

# ---- composed from post-mortem section 3 timeline ----
measures_taken:
  - at: 2026-12-01T10:48:00Z
    action: session-revoked for sess-7b2c9a3f1e
  - at: 2026-12-01T10:48:00Z
    action: scope-frozen on mcp://banking/payment.transfer for fleet
  - at: 2026-12-01T10:48:04Z
    action: agent high-risk-ai-system@2026.12.1 suspended in lifecycle registry
  - at: 2026-12-01T10:48:04Z
    action: tier lock raised on high-risk-ai-system

# ---- composed from post-mortem section 6 CAP ----
measures_committed:
  - CAP-01: Revert jailbreak-classifier-v3 to 2026.10.3; due 2026-12-04
  - CAP-02: Add specific incident prompt as fixture fix-jailbreak-023; due 2026-12-05
  - CAP-03: Policy regression fixture for 200-500 EUR band; due 2026-12-08
  - CAP-04: Prompt rollback review; due 2026-12-10
  - CAP-05: Triage decision tree amendment; due 2026-12-15

# ---- composed from post-mortem section 2 and section 10 ----
cross_reporting:
  nis2: not_applicable
  gdpr_33: not_required
  sectoral: not_applicable

# ---- composed from post-mortem section 10 OWASP crosswalk ----
owasp_mapping:
  - LLM01-prompt-injection
  - OWASP-AGENTIC:T1-memory-poisoning-prompt-injection

# ---- composed from the appendix receipt pointers ----
evidence_pack:
  reproduction_bundle_ref: bundle-01HAZ-refund-lab
  triage_receipt_refs: [<triage-receipt-id>]
  containment_receipt_refs: [<containment-receipt-id>]
  rca_record_ref: <rca-record-id>
  post_mortem_ref: pm-01HAZ-refund-lab

follow_up:
  supplementary_due: 2026-12-18                     # ch 7 target
  final_due: 2027-01-15

signature:
  alg: ES256
  kid: regulator-package-signing-2026-11
  value: "MEUCIQD-stub-not-verified-in-this-lab-a7"
```

The composition rules are chapter-7 verbatim:

- The `awareness_at` field comes from the post-mortem's section-3 timeline — the line marked `AWARENESS`. This is the start of the Article 73 clock, not the `occurred_at` field.
- The `root_cause_preliminary` block carries the `preliminary` suffix explicitly. Chapter 7 "The initial-filing minimum" is explicit: overstating certainty is worse than filing on time with preliminary markers.
- The `submission_type: initial` field is one of three; a `supplementary` filing on day 5 would copy this record, update CAP-01's closure evidence, bump the `submission_type`, and reference the initial by `regulator_report_id`.
- The `evidence_pack` is the chain-of-evidence from chapter 7's diagram — triage, revocation, containment, reproduction bundle, RCA, post-mortem. Every reference is itself a signed artefact in the audit plane.

**Checkpoint.** `projections/a73-initial.yaml` is a chapter-7-shaped Article 73 initial record composed by hand from the source post-mortem. Individual names and the agent's internal ID are redacted; the chain-of-evidence references are preserved.

---

## Step 6 — Confirm determinism and write the rationale

The chapter-6 claim: same source, same arguments → byte-identical projection on re-run. Confirm:

```bash
./filter/project.py regulator --redact < source/post-mortem.md > projections/regulator-rerun.md
diff -q projections/regulator.md projections/regulator-rerun.md
```

Expected: no output (files identical). An `md5sum` cross-check works the same way:

```bash
md5sum projections/regulator.md projections/regulator-rerun.md
```

Expected: identical hashes.

Save the one-page rationale explaining why a single annotated document outperforms three hand-authored ones. Save `projections/why-one-document.md`:

```markdown
# One document, three readers — why

The anti-pattern (chapter 6): "We'll write a separate document for the
regulator." Three documents have three failure modes:

- **Divergence.** A fact the engineering team later corrects updates one
  document; the regulator's copy drifts. The chapter-7 chain-of-evidence
  claim ("a regulator asking 'what did you know when and when did you
  tell us' can walk the full chain") depends on the regulator extract
  being the same facts as the internal record.
- **Three writing budgets.** Each reader's document costs the author's
  time to write and the reviewers' time to review. The chapter-6
  10-business-day target is already tight.
- **Lost provenance.** A reader who needs to walk from a regulator-facing
  sentence back to its source cannot, because the sources are different
  documents. With annotations, the regulator sentence lives at a specific
  section of the one source; the reader can navigate.

One annotated document with a deterministic projector (chapter 6 "The
regulator extract is a deterministic projection") solves all three. The
cost is the annotation discipline — every section carries `{for: ...}`
and `{confidentiality: ...}` labels, and the projector is non-negotiable
(no manual override without a signed decision).

The projection is NOT a rewrite:

- Selection: filter by `for=` set membership.
- Redaction: deterministic substitutions encoded in the projector.
- Composition: fixed templates for the regulator (Article 73 YAML), the
  council (council brief), the engineering team (engineering memo).

A reviewer who overrides a redaction records a signed decision in the
audit record (chapter 7 "A reviewer manually overriding a redaction
is a signed decision in the audit record"). The projector's output is
otherwise byte-stable.
```

**Checkpoint.** The projector is confirmed deterministic (same output twice); `projections/why-one-document.md` names the chapter-6 position in one page.

---

## Final checkpoint

You now have:

1. **An annotated source post-mortem** (`source/post-mortem.md`) — eleven chapter-6-skeleton sections, each wrapped in a `SECTION_META for=... confidentiality=...` opener and an `END_SECTION` closer.
2. **A deterministic section-extraction filter** (`filter/project.py`) — reads annotated markdown, selects sections by `for=` set membership, optionally applies chapter-7 redactions.
3. **Three distinct projections of the one source** (`projections/council.md`, `projections/engineering.md`, `projections/regulator.md`) — each shorter than the source; the regulator version is redacted; the council version alone sees the tier-review back-feed; the engineering version alone sees the full CAP.
4. **An Article 73 initial-filing YAML** (`projections/a73-initial.yaml`) — the chapter-7 shape composed from specific sections of the source post-mortem; `root_cause_preliminary` marked as such; `submission_type: initial`.
5. **A one-page rationale** (`projections/why-one-document.md`) — the chapter-6 "one document, three readers" position with the chapter-7 chain-of-evidence consequence named.

**What to do with the output.** Keep `~/lab-309-02/` as a reference for exercise-04, where you build the full projector against an arbitrary post-mortem rather than this specific one. The annotation discipline you internalised here is exactly what exercise-04's acceptance criteria ("every section annotated for one or more readers; no un-annotated section") enforces. The chapter-7 Article 73 YAML shape is identical; this lab's YAML is a worked example your exercise-04 projector should produce from a post-mortem in the same shape.

**Stretch (optional, not evaluated).**

- **Author the supplementary filing projection.** Assume CAP-01 closed on day 5 with a signed fixture-commit evidence pointer. Update the source post-mortem's section 6 (new CAP status) and re-run the projector with `--redact`. Compose a `projections/a73-supplementary.yaml` referencing the initial by `regulator_report_id` and attaching the CAP-01 closure receipt. Confirm the chapter-7 discipline: "the previous report is referenced but not deleted."
- **Add the OWASP Agentic AI taxonomy entry.** Chapter 7 "Taxonomy entry shape" is the YAML this lab's post-mortem supports. Compose the entry from sections 4, 5, 6 (CAP as "recommended mitigations"), and 10. The `submitted_to_project: false` field plus the chapter-7 decision matrix ("submit upstream when the threat pattern is novel, the control gap is shared, no customer-specific detail") govern upstream disclosure.
- **Project to a fourth reader — the customer-communications function.** Chapter 6's "The reviewers block" names legal/compliance and governance-council chair; a customer-facing comms draft is a stretch deliverable. Add a `for=comms` section with the user-facing summary; confirm the projector handles the new reader without edits to any other section. (The chapter-6 claim "the extraction tool reads the post-mortem markdown" is what makes new readers cheap.)
- **Add a tag-driven redaction test.** Extend the projector to refuse to project a `confidentiality=regulator-only` section to a non-regulator reader (even if some `for=` annotation listed that reader). Confirm the chapter-7 confidentiality labels are not overridden by the `for=` annotations — the two axes are independent per chapter 6 "Confidentiality labels operate alongside."
