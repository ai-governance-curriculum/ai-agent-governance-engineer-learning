# exercise-04: Post-mortem and EU AI Act Article 73 package authoring

> Companion to [chapter 6 — Post-mortem authoring and the corrective-action plan back-feed](../06-post-mortem-and-cap-back-feed.md) and [chapter 7 — The regulator package — EU AI Act Article 73 and the OWASP Agentic AI taxonomy](../07-regulator-package-article-73-and-owasp-taxonomy.md).

**Estimated effort:** 3 hours

## Objective

Author a single blameless post-mortem for the exercise-03 RCA, reader-annotated so it serves the governance council, the regulator, and the engineering team from one source; produce the EU AI Act Article 73 projection as a deterministic transformation of the post-mortem; produce the OWASP Agentic AI taxonomy entry; produce the CAP with `blocks_recovery` flags that will drive exercise-05.

The deliverable is the exact packet a provider would file with a market-surveillance authority — plus the internal document it was projected from.

## Scenario

Working from the exercise-03 RCA record. Containment is in place from exercise-02; the RCA is signed; the agent is suspended in the lifecycle registry; the governance council expects publication in 10 business days and the regulator's statutory clock is running.

For this exercise, assume the Member State of relevance is Germany; the designated market-surveillance authority for AI Act enforcement is the one your organisation maps in compliance; <!-- needs-research: confirm the final German MSA designation as of 2026-12. --> record your assumption in the README. The incident's harm classification is at your discretion based on the exercise-03 facts.

## Prerequisites

- [Chapter 6](../06-post-mortem-and-cap-back-feed.md) — the three-reader post-mortem structure, reader annotations, CAP shape with `blocks_recovery`, back-feed to tier and lifecycle.
- [Chapter 7](../07-regulator-package-article-73-and-owasp-taxonomy.md) — the Article 73 projection shape, OWASP Agentic AI taxonomy entry, chain-of-evidence, confidentiality and redaction.
- [EU AI Act Article 73](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — primary source.
- [OWASP Agentic AI Security project](https://owasp.org/www-project-agentic-ai-security/) — threat and mitigation catalogue.
- The exercise-03 RCA record and the triage receipt from exercise-01.
- [mod-307 ch 7](../../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md) — the tier-change gate the post-mortem's back-feed may call.
- [mod-305 ch 7](../../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md) — the lifecycle registry's recovery flow.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-04-post-mortem/`.

1. **`post-mortem.md`** — the full internal post-mortem following the chapter-6 skeleton. Every section tagged with reader annotations `{for: council,regulator,engineering}` and `confidentiality: ...` as applicable. Include:
   - Executive summary, impact, timeline, root cause, what held / what failed.
   - CAP table with at least five items.
   - Explicit back-feed to tier classification and lifecycle registry.
   - Reclassification note citing the exercise-03 RCA record.
   - Lessons that generalise.
   - Regulator-summary section — the pre-projection text.
   - Appendices with receipt pointers.
2. **`cap/cap-items.yaml`** — the CAP as a machine-readable manifest. Each item matches the chapter-6 shape: ID, title, category, owner, due date, severity, `blocks_recovery`, verification method. At least two items must have `blocks_recovery: true`.
3. **`regulator/a73-initial.yaml`** — the Article 73 initial projection following the chapter-7 shape. Produced by the projector (deliverable 4), not hand-written.
4. **`projector/project.py`** (or language equivalent) — a deterministic projector that:
   - Reads `post-mortem.md` with its reader-annotation and confidentiality tags.
   - Produces `a73-initial.yaml` by filtering for `for: regulator` and `for: council,regulator` sections and applying confidentiality redactions.
   - Produces `a73-supplementary.yaml` and `a73-final.yaml` from updated versions of the post-mortem (stub these with a future state — "assume CAP-01 closes on day 5"; show the projection would produce the supplementary with that closure receipt referenced).
5. **`regulator/owasp-taxonomy-entry.yaml`** — the OWASP Agentic AI taxonomy entry matching the chapter-7 shape. Include `primary_threat_id`, `secondary_threat_ids`, LLM Top 10 mapping, attack vector / surface, preconditions, successful and failed mitigations, contributing control gaps, recommended mitigations, evidence refs, disclosure decision.
6. **`backfeed/tier-review.yaml`** — the tier-change-gate record ([mod-307 ch 7](../../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md)) with the no-change / temporary-down-tier / permanent-reclassification decision explicit and signed.
7. **`backfeed/lifecycle-gate.yaml`** — the lifecycle-registry gate with the `blocks_recovery` CAP items referenced, defining what must close before the agent unsuspends.
8. **`verify/pm-schema.json`**, **`verify/cap-schema.json`**, **`verify/a73-schema.json`**, **`verify/owasp-entry-schema.json`** — JSON Schemas for each structured artefact plus a `validate.py` runner.
9. **`README.md`** — ≤ 600 words covering:
   - Which section of the post-mortem was hardest to write for three readers at once and how you resolved it.
   - The redaction decision for the Article 73 projection — what you redacted and why.
   - Whether the incident triggered any of GDPR Art 33, NIS2, or sectoral obligations and your reasoning.
   - The specific decision to down-tier or hold the tier.

## Steps

1. **Draft the skeleton.** Start with the chapter-6 skeleton verbatim. Fill each section with facts from the exercise-03 RCA and the exercise-02 containment receipts.
2. **Annotate as you write.** Every heading carries `{for: ...}` and `{confidentiality: ...}`. Do not leave annotations as a "to-do" step — they are the projector's primary input.
3. **CAP first.** Before polishing the prose, draft the CAP. Each item should name an owner, a due date, a verification method, and a `blocks_recovery` flag. At least two items must block recovery; those items drive exercise-05's fixture back-feed.
4. **Back-feed decisions explicit.** The tier-review and lifecycle-gate records are written as deliberate decisions — confirm `no_change` if that's your call, or recommend a temporary down-tier. The council-review record (no change vs recommended change) is itself a signed artefact.
5. **Build the projector.** The transform is deterministic: parse the markdown headings, select by `{for: regulator}` or `{for: council,regulator}`, apply confidentiality rules (replace individual names with roles, redact customer-specific identifiers), compose into the YAML shape. The projector is a few hundred lines in most languages.
6. **Generate the Article 73 initial.** Run the projector. Inspect the output — does it stand alone? Can a regulator reader navigate from it to the evidence pack?
7. **Project the supplementary and final (stubs).** Write a future state ("CAP-01 closed on day 5") and re-run the projector. Confirm the supplementary references the closure receipt.
8. **Write the OWASP taxonomy entry.** Follow the chapter-7 shape. Include the attack vector, preconditions, mitigations, and the submission-upstream decision.
9. **Validate everything.** Run the JSON Schema validator over every artefact. A rejection means the shape is off — fix before moving on.
10. **Sign and bind to the incident record.** The post-mortem is referenced from the incident record ([chapter 1](../01-scope-and-the-secops-dfir-boundary.md)); the regulator package likewise.

## Acceptance criteria

- Post-mortem with every section annotated for one or more readers; no un-annotated section.
- CAP with at least five items; at least two with `blocks_recovery: true`; each item names an owner, due date, severity, verification method.
- Projector deterministically produces the Article 73 projection from the post-mortem; the same post-mortem yields the same projection byte-for-byte on re-run.
- Article 73 projection shape passes the schema validator; includes awareness timestamp, measures taken/committed, OWASP crosswalk, evidence refs, follow-up commitment.
- OWASP taxonomy entry includes primary + secondary threat IDs, LLM Top 10 mapping, mitigation lists, and the submit-upstream decision.
- Tier-review and lifecycle-gate back-feed records are signed; the lifecycle gate names the specific `blocks_recovery` CAP items.
- README defends the three-reader-conflict resolution, the redaction choices, and the sectoral-obligation analysis.

## Stretch goals

- Author a **GDPR Article 33 projection** (72-hour reporting) and discuss its field-level overlap and divergence from the Article 73 projection. The exercise does not require the incident to have triggered Article 33; you may produce the projection for a hypothetical variant where personal data was exposed.
- Add a **public-communication draft** — a short (<200 word) customer-facing notification derived from the post-mortem's `for: regulator,engineering` sections. Confirm the projector can produce it with a different filter without changing the post-mortem.
- Produce the **supplementary Article 73** with the actual CAP closure receipts from exercise-05 attached — if you run exercise-05 first and loop back, the chain of supplementary filings should compose cleanly.
- Author the **publication workflow** — the signed decision record to publish (who approved, what review rounds, what reviewers raised objections and how resolved). This is the chapter-6 "reviewers" block made concrete.

## How this fits the capstone

Exercise-04 is the governance artefact layer of the capstone. The projector you build becomes reusable for every subsequent incident — the next real incident's Article 73 filing is a filter, not a writing project. The CAP items here *are* exercise-05's work-list — the `blocks_recovery: true` items become permanent fixtures in that exercise. The tier-review and lifecycle-gate records are the explicit interface to [mod-307](../../mod-307-agent-risk-classification-and-deployment-tiering) and [mod-305](../../mod-305-agent-lifecycle-governance) in the capstone, closing the governance loop end-to-end.
