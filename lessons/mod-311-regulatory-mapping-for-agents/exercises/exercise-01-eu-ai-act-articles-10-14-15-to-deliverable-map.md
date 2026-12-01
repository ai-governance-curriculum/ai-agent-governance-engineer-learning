# exercise-01: EU AI Act Articles 10, 14, 15 — to deliverable map

> Companion to [chapter 2 — EU AI Act Articles 10, 14, 15](../02-eu-ai-act-articles-10-14-15.md).

**Estimated effort:** 2 hours

## Objective

Author signed **regulatory crosswalk rows** for [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) Articles 10 (data governance), 14 (human oversight), and 15 (accuracy, robustness, cybersecurity) against the hypothetical **Billing Assist for Zendesk** agent fleet introduced in chapter 2's worked examples (or your organisation's own agent fleet, if you prefer a concrete deployment). Decompose each article into one row per sub-paragraph and one row per control-plane surface, and produce the gap-remediation tickets that close the non-covered rows.

The output is the exact row set a regulator-adjacent auditor would read when asked "where does Billing Assist satisfy Articles 10 / 14 / 15?" — and nothing else is needed to answer the question.

## Scenario

The product line: **Billing Assist for Zendesk**, a tier-2 agent that drafts billing-adjustment responses, with human review before send. Deployment: EU customers across six Member States; US customers including Colorado residents. For the purpose of this exercise, counsel has classified the use case as **high-risk** under [Annex III.5(b)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) (essential private services — credit) and the organisation is the **provider** of the high-risk system (your organisation fine-tuned the underlying model and produces the agent). The GPAI supplier is vendor-supplied; your organisation added the agent layer.

The control-plane state as of the exercise start:

- Identity ([mod-302](../../mod-302-non-human-identity-and-oauth-21-for-agents)) — OAuth 2.1 AS + DPoP + token-exchange shipped.
- Authorisation ([mod-303](../../mod-303-authorization-and-policy-as-code-for-agents)) — OPA policy bundles shipped; step-up authorisation shipped; policy regression suite in place.
- Tool use ([mod-304](../../mod-304-tool-use-and-mcp-governance)) — enterprise MCP registry shipped; supply-chain pipeline in place.
- Lifecycle ([mod-305](../../mod-305-agent-lifecycle-governance)) — intake registry shipped; data-source registration schema shipped with a `preparation_steps` field but **back-fill from historical sources is incomplete**.
- Oversight ([mod-306](../../mod-306-human-in-the-loop-and-delegation)) — CIBA + step-up shipped; override + reversal receipts shipped; **contestation UI for the data-subject portal is in design, not shipped**.
- Audit ([mod-308](../../mod-308-audit-attribution-and-action-receipts)) — OTLP-GenAI pipeline shipped; action-receipt schema shipped.
- Incident ([mod-309](../../mod-309-agent-incident-response)) — taxonomy + revocation playbook shipped; Article-73 projection template shipped.

The purpose of calling out the known gaps is that the exercise is intended to produce an honest mix of `covered`, `partial`, `gap`, and `evidence-provided-pending-legal-review` rows.

## Prerequisites

- [Chapter 1 — Scope, the crosswalk shape, and the legal-counsel boundary](../01-scope-and-the-legal-counsel-boundary.md) — the record schema, the sixteen required fields, the coverage states.
- [Chapter 2 — EU AI Act Articles 10, 14, 15](../02-eu-ai-act-articles-10-14-15.md) — per-article routing.
- [mod-305](../../mod-305-agent-lifecycle-governance), [mod-306](../../mod-306-human-in-the-loop-and-delegation), [mod-308](../../mod-308-audit-attribution-and-action-receipts), [mod-309](../../mod-309-agent-incident-response) — the control-plane modules the rows cite.
- Access to the [consolidated text of Regulation (EU) 2024/1689 on EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-01-eu-ai-act-10-14-15/`:

1. **`rows/`** — one YAML file per crosswalk row, named `<row_id>.yaml`. At minimum:
   - **Article 10:** one row per sub-paragraph relevant to the deployer (data provenance, preparation steps, bias examination, data gaps, retention). Expect ~5 rows.
   - **Article 14:** one row per sub-paragraph (operator understanding, automation-bias awareness, correct interpretation, override / disregard / reverse, interrupt / stop button). Expect ~5 rows.
   - **Article 15:** one row per surface (accuracy to audit, robustness to authorisation, cybersecurity to incident, with sub-rows where appropriate). Expect ~4–6 rows.
2. **`gap-remediation-tickets.yaml`** — one tracked ticket per non-covered row. Each ticket carries an owner from the role set, a due date, and the specific artefact that would close the gap.
3. **`crosswalk-record.yaml`** — the composed record wrapping the rows above, with `scope`, `refresh_date`, `next_refresh_due`, `reviewer`, two-signature block (engineer stub signed with a dev key documented in the README; counsel countersign left null).
4. **`verify/schema.json`** — JSON Schema for the sixteen-field row envelope.
5. **`verify/validate.py`** — script validating every row against the schema and enforcing the CI gate rules from chapter 9 (no `covered` without `evidence_streams`; no `gap` without `gap_remediation`; no missing `source_version_date`; no `evidence-provided-pending-legal-review` without `legal_handoff`).

## Steps

1. **Read the consolidated text of Articles 10, 14, 15 on EUR-Lex.** Do not paraphrase from the chapter; quote the regulation for the `obligation_summary`. The chapter's phrasings are study aids; the row's text is the regulator's.
2. **Decompose by sub-paragraph.** Split rows at sub-paragraph granularity (10(2)(a) separate from 10(2)(b), etc.). Compound rows hide gaps.
3. **Decompose by surface.** When an obligation spans multiple surfaces (Article 15 does), produce one row per surface. Each row cites the appropriate module.
4. **Author artefact pointers against actual commits.** Use real commit hashes if you have the repositories; use `stub-commit-hash-<n>` otherwise and note in the README that the validator skips commit-existence checks.
5. **Author evidence streams.** The queries must be plausible against the stream shapes defined in [mod-308](../../mod-308-audit-attribution-and-action-receipts). A query that cannot resolve is a dead row.
6. **Honest coverage states.** The back-fill gap on `preparation_steps` is a `partial`. The contestation UI gap is a `gap` with a dated remediation. Any row where you need counsel (e.g., whether a specific Article 14(4) sub-paragraph is fully honoured by your UX) is `evidence-provided-pending-legal-review`.
7. **Produce the remediation tickets.** Each ticket names an owner role, a due date within the next 12 months, and the specific artefact.
8. **Compose the record.** Wrap the rows; populate the `gaps_summary` with correct counts; sign the record with your dev key.
9. **Validate.** Run `verify/validate.py`; fix every rejection.
10. **Self-review.** For each `covered` row, confirm you could hand the row to an auditor and defend the mapping without further explanation. For each `partial` / `gap` row, confirm the remediation ticket is actionable.

## Acceptance criteria

- The record validates against the schema.
- The row count across the three articles is at least 14 (5 + 5 + 4 as a minimum).
- Every `covered` row has at least one `evidence_streams` query.
- Every `partial` or `gap` row has at least one entry in `gap_remediation`.
- No row has `coverage: covered` where the chapter 2 "common gaps" table flags an obvious gap (back-fill incomplete on preparation steps, contestation UI not shipped).
- The `shared_evidence_with` field is populated on at least four rows (Articles 14 and 15 overlap with mod-306 and mod-309 artefacts used by other rows).
- Every row's `obligation_summary` quotes the regulation substantively — paraphrases that soften the obligation are rejected.
- The record is signed with an ES256 stub; the key is documented in the README.

## Stretch goals

- **Shared-evidence audit.** Produce a report listing every evidence stream referenced by at least two rows; argue that the stream is the right level of granularity (stream broken at the right boundary — too broad is noise; too narrow is duplicated receipts).
- **Legal-handoff memo.** For each `evidence-provided-pending-legal-review` row, write a ≤ 200-word counsel-question memo explicit enough that counsel can answer in one pass.
- **Review-trigger set.** Enumerate the review triggers across all rows; de-duplicate to a global trigger list; define the detection path for each trigger (RSS feed, mailing list, manual check).
- **Regulator-packet projection.** Author the projection (a YAML or Markdown artefact) that would be handed to a market surveillance authority asking "where does this fleet satisfy Article 15(5) cybersecurity?" — a single evidence-complete narrative from your rows.

## How this fits the capstone

This exercise produces roughly a third of the rows in the full [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) crosswalk. The rows you author here compose with the rows from exercises 2–6 into the full crosswalk authored under chapter 9's discipline. A poorly-authored row here propagates into capstone gaps; the validator catches the obvious failures, but the subtle ones (paraphrasing-that-softens, `covered`-without-honesty, `shared_evidence_with` omissions) survive the validator and reach the counsel review. Engineer carefully.
