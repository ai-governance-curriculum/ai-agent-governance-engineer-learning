# exercise-04: GDPR Articles 22 and 25 to agent pattern

> Companion to [chapter 6 — GDPR Articles 22 and 25](../06-gdpr-articles-22-and-25.md).

**Estimated effort:** 2 hours

## Objective

Author **regulatory crosswalk rows** against [GDPR](https://gdpr-info.eu/) Articles 22 (automated individual decision-making) and 25 (data protection by design and by default), plus the **agent-specific DPIA addendum** the DPO's Article-35 sign-off will rely on. Demonstrate purpose binding end-to-end from the agent token through the PDP and the tool-call authorisation to the data source, and demonstrate the data-subject contestation path that satisfies Article 22(3).

The output is the slice of the crosswalk the DPO reads and that counsel's Article-35 sign-off rests on.

## Scenario

Continue with the **Billing Assist for Zendesk** fleet. New facts for this exercise:

- The use case is classified by counsel as **in-scope** for Article 22 under the "legal or similarly significant effect" test (a billing-adjustment decision materially affects the customer's financial relationship with the organisation; the use case processes personal data).
- Exception path: processing is under Article 22(2)(a) — necessary for the contract between the data subject and the organisation. Article 22(3) "suitable measures" therefore apply.
- The agent's RAG corpus includes support-case transcripts; one small sub-corpus includes medical-adjacent narratives that counsel has flagged as potential special-category data under Article 9.
- The data-subject portal exists but the contestation UI described in chapter 6 is in design, not shipped.
- Token-level `purpose` claim is live under the mod-302 claim profile; the PDP enforces purpose binding; tool manifests declare `declared_purposes` for ~80% of tools (back-fill for the remainder is in progress).
- Retention schedules are declared per data source; the retention-purge job is live.
- Consent-receipt emission is live; the purpose in the consent-receipt is cross-checked against the token purpose at issuance.

## Prerequisites

- [Chapter 6 — GDPR Articles 22 and 25](../06-gdpr-articles-22-and-25.md).
- [Chapter 1 — Scope, the crosswalk shape, and the legal-counsel boundary](../01-scope-and-the-legal-counsel-boundary.md).
- [GDPR consolidated text](https://gdpr-info.eu/).
- [mod-302 ch 5 — JWT claim profile](../../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md).
- [mod-303 ch 3 — ABAC for agents](../../mod-303-authorization-and-policy-as-code-for-agents/03-attribute-based-access-control-for-agents.md).
- [mod-306 — Human-in-the-loop and delegation](../../mod-306-human-in-the-loop-and-delegation).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-04-gdpr-22-25/`:

1. **`rows/`** — crosswalk rows:
   - **Article 22(1)** base right — one row.
   - **Article 22(2)** exception (contract) — one row documenting the counsel determination.
   - **Article 22(3)** suitable measures — at least three rows (human intervention, point-of-view expression, contestation).
   - **Article 22(4)** special-category constraint — one row.
   - **Article 25(1)** purpose binding — one row.
   - **Article 25(1)** data minimisation — one row.
   - **Article 25(2)** storage limitation — one row.
   - **Article 25(2)** accessibility default — one row.
   - **Article 35** DPIA agent-addendum — one row.
   - Related rows for Articles 6 (lawful basis), 7 (consent), 13/14 (information), 32 (security), 33 (breach notification linking to Article-73 via `shared_evidence_with`) — at minimum one row per.
2. **`dpia-addendum.md`** — the agent-specific DPIA addendum per [chapter 6](../06-gdpr-articles-22-and-25.md#the-agent-specific-dpia-addendum). Content: agent entities covered, per-use-case classification table, policy / tool-registry / receipt-schema commits, Article-22 contestation demonstration, oversight substrate demonstration, incident taxonomy summary, vendor-attestation summary.
3. **`purpose-binding-trace.md`** — an end-to-end trace of a single hypothetical action from token issuance through policy evaluation through tool call to data return, with the purpose claim shown at every hop. This is the evidence an auditor would ask for.
4. **`crosswalk-record.yaml`** — composed record wrapping the rows above.
5. **`verify/validate.py`** — extends exercise-01's validator with GDPR-specific checks: every Article-22 row has a `legal_handoff` entry; every Article-25 row's evidence stream includes a purpose claim or a retention cadence; the Article-35 addendum row cites the DPO as the sign-off owner.

## Steps

1. **Read Articles 22, 25, and Article 35 in the consolidated text.** Note the exact wording of "legal or similarly significant effect" and the Article 22(3) "at least" clause.
2. **Author the Article-22 rows.** The base right, the exception, the three suitable-measures sub-rows, the special-category constraint. Every row cites the counsel determination recorded against the use case.
3. **Author the Article-25 rows.** Each sub-paragraph of (1) and (2) gets a row with the specific surface it attaches to (identity for purpose claim; authorisation for enforcement; tool-use for declared purposes; lifecycle for retention).
4. **Produce the DPIA addendum.** This is the DPO's single-source-of-truth document for the agent portion of the Article-35 sign-off. Content follows chapter 6; be precise.
5. **Author the purpose-binding trace.** Walk through a hypothetical "process a refund" action, showing the token's `purpose` claim, the PDP's purpose-matching rule, the tool manifest's `declared_purposes`, the data source's declared purpose, and the final receipt with the purpose recorded.
6. **Surface the contestation-UI gap.** Article 22(3) suitable-measures row for contestation is `gap`; the remediation ticket names the owner and the due date.
7. **Surface the special-category data risk.** Author the Article 22(4) row with the specific mitigation (special-category-ban policy) and the medical-adjacent-sub-corpus-remediation ticket.
8. **Compose cross-references.** Article 33 breach-notification row shares with EU AI Act Article 73 row from exercise-02; Article 22(3) suitable-measures shares with EU AI Act Article 14 and Colorado SB 24-205 information / correction / appeal rows from exercise-05.
9. **Validate and sign.**
10. **Self-review.** For each Article-22 row, confirm the counsel-handoff memo is actionable. For the Article-25 purpose-binding row, confirm the trace is complete — a missing hop is a row-level gap.

## Acceptance criteria

- Record validates.
- At least 15 rows total across Articles 22, 25, 35 and the related articles (6, 7, 13/14, 32, 33).
- The Article-22(3) contestation row is `gap` with a dated remediation.
- The Article-22(4) special-category row is `covered` with the ban-policy evidence plus the back-fill remediation for the medical-adjacent sub-corpus.
- The DPIA addendum includes every control-plane surface and names the specific artefact per surface.
- The purpose-binding trace shows the purpose claim at every hop (token issuance, policy evaluation, tool call, data return, receipt).
- `shared_evidence_with` references compose with the EU AI Act Article 14 and Article 73 rows from exercises 1 and 2.

## Stretch goals

- **Automation-bias study plan.** For Article 22(3) "suitable measures" composed with Article 14's automation-bias sub-paragraph, author a plan for measuring automation-bias on the operator pool (sampling the override / disregard / reverse rate and the override reason-code distribution).
- **Contestation-UI spec.** Draft the UI spec for the contestation path (wireframe / API contract), ready for the engineering team to implement; include the SLA on response and the audit-receipt shape per contestation.
- **Retention-per-field schema extension.** Propose the receipt-schema extension that allows per-field retention (PII fields expire with the data; metadata persists) and the migration path from the current receipt-level retention.
- **Cross-regime shared-evidence audit.** For the Article-25 purpose-binding row, enumerate every row across all instruments (EU AI Act, Colorado, OMB) that shares the same evidence; argue for the correct `shared_evidence_with` membership.

## How this fits the capstone

GDPR is pervasive across the capstone's crosswalk — most non-trivial EU-operating agent fleets have more GDPR rows than EU AI Act rows. The DPIA addendum you produce here is a direct input to [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/)'s DPO sign-off. A weak purpose-binding trace or a silent special-category risk propagates through the capstone as an unmet Article-25 obligation.
