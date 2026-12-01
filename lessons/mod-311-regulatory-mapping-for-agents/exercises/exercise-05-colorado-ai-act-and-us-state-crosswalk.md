# exercise-05: Colorado AI Act and US state crosswalk

> Companion to [chapter 7 — Colorado AI Act and US state crosswalk](../07-colorado-ai-act-and-us-state-crosswalk.md).

**Estimated effort:** 2 hours

## Objective

Author **regulatory crosswalk rows** against the [Colorado Artificial Intelligence Act (SB 24-205)](https://leg.colorado.gov/bills/sb24-205) and extend the schema to carry a second US-state statute of your choice (default: Utah SB 149 or New York Local Law 144). Demonstrate the `shared_evidence_with` composition against the EU AI Act, GDPR, and NIST AI RMF rows from exercises 1–4. Produce the public-statement artefact and the AG-filing runbook.

The output is the Colorado slice of the crosswalk and proof that the schema generalises to the broader US-state landscape without architectural churn.

## Scenario

Continue with the **Billing Assist for Zendesk** fleet. New facts:

- Counsel has classified Billing Assist as making **consequential decisions** affecting Colorado residents' financial services (billing adjustments affect essential-service cost or terms).
- Your organisation is a **deployer** under SB 24-205 (not a developer; the fine-tuning does not meet Colorado's substantial-modification threshold per counsel).
- The lifecycle registry carries a `co_high_risk_classification` field; it is populated for the Colorado-serving use cases.
- The algorithmic-discrimination assessment (ADA) record was first completed 11 months ago; counsel plans to refresh within the 12-month cadence.
- The consumer-notice UI is live and includes the five Colorado-required disclosure elements.
- The appeal / correction path reuses the Article-22(3) suitable-measures substrate (shares with exercise-04).
- The AG-filing path and public statement exist on paper but have not been drilled.
- Second state: your organisation also has customers in Illinois, where HB 3773 (Illinois Human Rights Act amendments on AI in employment decisions) applies for a separate employment-screening agent fleet (out of this exercise's primary scope, but the schema must accommodate an Illinois row-set).

## Prerequisites

- [Chapter 7 — Colorado AI Act and US state crosswalk](../07-colorado-ai-act-and-us-state-crosswalk.md).
- [Colorado SB 24-205 text and amendments](https://leg.colorado.gov/bills/sb24-205).
- Your chosen second-state statute's primary text.
- Exercises 1–4 rows (for the `shared_evidence_with` composition).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-05-colorado-us-state/`:

1. **`rows/`** — crosswalk rows:
   - **Colorado SB 24-205** — at minimum six rows covering risk-management programme, algorithmic-discrimination assessment, consumer notice, information / correction / appeal rights, AG filing, public statement. Add a seventh row for the developer-documentation flow-down (even though the organisation is the deployer, it must record receipt of the developer documentation).
   - **Second-state statute** — at minimum three rows for the key obligations of the state you chose, with `shared_evidence_with` references where the obligations overlap with Colorado's.
2. **`ag-filing-runbook.md`** — runbook for the Colorado AG 90-day algorithmic-discrimination filing, parallel to the Article-73 runbook produced in exercise-02. Must integrate with the incident taxonomy and produce a signed filing record.
3. **`public-statement.md`** — the deployer's annual public statement per SB 24-205 Section 6-1-1703. Content: summary of high-risk AI systems, approach to algorithmic-discrimination risk, information collected and used. Minimum of 500 words; written for a non-expert audience; honest about risks and mitigations.
4. **`jurisdictional-composition.md`** — a document explaining how one policy bundle and one receipt stream can cover EU + Colorado + US-state jurisdictions. Specifically: the jurisdiction tag on receipts, the policy-rule parameterisation by jurisdiction, and the audit-query filter pattern.
5. **`crosswalk-record.yaml`** — composed record wrapping the rows above.
6. **`verify/validate.py`** — extends exercise-01's validator with Colorado-specific checks: every SB 24-205 row cites counsel's high-risk determination on the use case; the ADA row fails if the `last_completed` is older than 365 days; the AG-filing row requires a drill cadence.

## Steps

1. **Read SB 24-205 as currently in effect.** Note any 2025 amendments. The Act is referenced in-depth in chapter 7; the primary source is authoritative.
2. **Author the Colorado rows.** Each with evidence streams and `shared_evidence_with` to the EU AI Act / GDPR / NIST rows. Expect six to eight rows.
3. **Pick a second state and author its rows.** Utah SB 149 (regulated-occupation disclosure) is the simplest; Illinois HB 3773 is more interesting because it covers automated employment decisions distinct from the billing fleet. Author at least three rows.
4. **Produce the AG-filing runbook.** Mirrored on the Article-73 runbook; the filing content follows SB 24-205's content requirements for notification to the Attorney General.
5. **Produce the public statement.** Write the document; it goes to the public-governance repo for posting. Keep it honest; a public statement that oversells the controls is a liability.
6. **Produce the jurisdictional-composition document.** This is the architectural artefact that proves the schema generalises. Show the jurisdiction tag flowing from consent receipt through token to PDP to audit.
7. **Validate and sign.**
8. **Self-review.** For every Colorado row, confirm the counsel-determination reference is present. For the public statement, confirm it does not contradict the crosswalk's known gaps.

## Acceptance criteria

- Record validates.
- At least 9 rows total across Colorado and the second state.
- Every Colorado row has `shared_evidence_with` references to at least one EU AI Act, GDPR, or NIST row from exercises 1–4.
- Public statement is ≥ 500 words and consistent with the crosswalk's known gaps (does not claim `covered` where the crosswalk says `partial`).
- AG-filing runbook includes drill cadence, signatory, and content template.
- Jurisdictional-composition document shows the full stack — consent → token → PDP → receipt — with the jurisdiction tag flowing.

## Stretch goals

- **Third-state extension.** Pick a third state (California CPPA ADMT work, Texas HB 4, Virginia CDPA) and author its rows. Prove the schema's extensibility with no code change.
- **Developer-vs-deployer flip simulation.** Simulate counsel's determination that the organisation's fine-tuning now meets the substantial-modification threshold; re-author the rows under the developer-side obligations. What new artefacts does the organisation have to produce?
- **AG-filing drill tabletop.** Design a tabletop drill of the Colorado AG filing — synthetic incident, awareness timestamp, 90-day clock, filing packet, verification receipt from the AG.
- **Public-statement review cadence.** Propose a review cadence that keeps the public statement current with the crosswalk's quarterly refresh; automate the verification that the public statement does not contradict the crosswalk.

## How this fits the capstone

Colorado SB 24-205 is the most mature US-state AI statute as of the capstone's timeframe; its rows demonstrate the state-level depth [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) requires. The public statement is the capstone's most public-facing artefact — a reader of the organisation's public page should be able to reconstruct the governance posture from the statement plus the inventory. The jurisdictional-composition document is the architectural evidence that one crosswalk covers many jurisdictions, which is the capstone's single most load-bearing design claim.
