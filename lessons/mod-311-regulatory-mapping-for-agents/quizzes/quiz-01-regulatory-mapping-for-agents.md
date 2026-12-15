# Quiz 01 — Regulatory Mapping for Agents

**Format:** 11 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all nine chapters of mod-311.

---

## Question 1 — Why compound rows are rejected

A reviewer proposes a single crosswalk row that reads "Article 15 (accuracy, robustness, cybersecurity) is covered by the policy bundle and the receipt pipeline" and marks it `covered`. Chapters 1 and 2 refuse. Which answer best captures the chapter position?

- A. The reviewer is right — one obligation, one row keeps the record compact.
- B. A **compound row** averages across the surfaces named in the obligation and hides gaps — accuracy may be audit-covered while cybersecurity has no incident taxonomy, and the single `covered` cell makes this invisible to the auditor. Chapter 1's rule is one row per `(obligation, control-plane surface)` tuple; Article 15 spans accuracy (audit), robustness (authorization), and cybersecurity (incident), so it decomposes into at least three rows, each with its own evidence streams, coverage state, and review triggers. The anti-pattern "One compound row per obligation" from chapter 1 and "Compound rows" from chapter 2 both call this out: the regulator finds the specific gap only when the specific surface is its own row.
- C. Compound rows are allowed when all surfaces are at the same coverage state.
- D. The reviewer is right for high-level summary; detail rows live in the exercise, not in the crosswalk.

## Question 2 — Where the engineer's authority ends

A newly-hired AI Agent Governance Engineer is asked by a product manager "is our new credit-screening use case high-risk under EU AI Act Annex III?" and drafts an answer declaring the use case high-risk on their own authority. Chapter 1 flags this as a boundary violation. Which answer best captures the chapter-1 position?

- A. The engineer may make the classification if they cite the Annex III sub-category.
- B. The role writes the **technical mapping** — obligation → control-plane surface → mod-coverage path → artefact pointers → evidence-stream queries → coverage state — and signs it as technical evidence. It does **not** issue the compliance opinion, interpret ambiguous regulatory text ("effective oversight", "substantial factor", "legal or similarly significant effect"), issue the DPIA conclusion, determine provider / deployer status under Article 25, perform the Annex III high-risk classification, file with regulators, determine Article 22 exemptions, or draft contract clauses. The engineer records the use-case facts and routes to counsel; counsel classifies. Mixing it up is harmful in both directions — an engineer-issued opinion is uninsurable and unprivileged, and counsel editing the policy bundle changes a control the engineer is on-call for. The `evidence-provided-pending-legal-review` coverage state is the explicit bookkeeping of this handoff.
- C. The engineer may classify tier-3 use cases; tier-1 / 2 go to counsel.
- D. The engineer may classify provisionally; counsel can countermand later.

## Question 3 — The fourth coverage state

A row documents a shipped override + reversal UX with a full evidence-stream query returning per-decision receipts. The engineer believes this satisfies EU AI Act Article 14(4)(d) but has not had counsel review the specific credit-decision slice yet. The engineer wants to mark the row `covered`. Chapter 1 refuses. Which answer applies?

- A. The engineer may mark the row `covered`; counsel reviews later and either confirms or adjusts.
- B. The correct coverage state is **`evidence-provided-pending-legal-review`** — a distinct fourth state that records that the artefacts exist and the engineer stands behind the technical mapping, but counsel's determination is required before the row is `covered`. The state is the explicit bookkeeping of the engineering-to-legal handoff; marking `covered` without counsel sign-off on a use-case-sensitive interpretive clause ("effective oversight", "legal or similarly significant effect") is the engineer freelancing on a compliance opinion they cannot lawfully give. Chapter 9 adds a hard cap: a row older than 180 days in this state fails the CI gate — the state is temporary, not permanent, so counsel's response time is itself auditable.
- C. The row is `partial` because counsel review is a missing sub-clause.
- D. The row is `gap` because counsel has not signed.

## Question 4 — Article 14 "effective oversight" means enforced, not observed

A platform engineer reports that oversight is "covered" for EU AI Act Article 14 because the system logs every operator approval. Reviewing the receipts shows that the PDP does not actually require the oversight sub-tree — the system will happily complete tier-1 and tier-2 actions when oversight is absent. Chapter 2 refuses the `covered` claim. Which answer best captures the chapter position?

- A. The engineer is right — observed oversight satisfies Article 14 if the telemetry shows coverage.
- B. Article 14(1)'s "effective oversight" is satisfied only when the **PDP refuses to act without the oversight receipt** — observed oversight at the log is not the same as enforced oversight at the gate. Chapter 2's "Oversight observed but not enforced" anti-pattern names this directly: if the system does not refuse to act without the oversight sub-tree, oversight is not effective in Article-14 terms, and the row is at most `partial` pending the PDP wiring. The same chapter calls out "Approve all" UX with no reason capture as approval theatre — Article 14 requires the oversight to be meaningful at the operator seat and binding at the PDP. The remediation is to shift from "observed oversight" to "enforced oversight" by making the oversight sub-tree a PDP pre-condition for tiered actions.
- C. Logs are sufficient when the dashboard shows 100% oversight coverage.
- D. Observed oversight is fine for tier-2; only tier-1 needs the PDP-enforced path.

## Question 5 — Article 73 awareness timestamp and reporting windows

An incident response team asserts that Article 73's 2-day / 10-day / 15-day reporting windows cannot practically be hit because "we don't know when we became aware — it's a judgement call." Chapter 3 refuses that framing. Which answer applies?

- A. The team is right — the reporting clock is ambiguous and the windows are aspirational.
- B. The Article-73 reporting windows are statutory — immediately and no later than **2 days** (widespread infringement or serious, irreversible disruption of critical infrastructure), **10 days** (death of a person), **15 days** (other serious incidents) — and the clock starts when the provider becomes aware. Chapter 3 anchors "awareness" on a **defensible artefact**: every triage receipt emitted by the mod-309 ch 2 taxonomy carries an `awareness_at` timestamp as a required field; the post-mortem's timeline records the awareness reasoning explicitly; the signed receipt is the defensible anchor for the clock start. Chapter 3 also names the "we'll build Article-73 capability after the first incident" anti-pattern — the capability (classification, triage, signing authority, MSA contacts per Member State, template) must be built and drilled quarterly before the first incident. The runbook additionally supports preliminary filings followed by supplementary and final reports as the investigation proceeds (Article 73(5)).
- C. The initial filing deadline is 30 days; 2 / 10 / 15 days are the supplementary cadence.
- D. Awareness is determined by counsel at the time of filing, so no engineering artefact is needed.

## Question 6 — When the deployer becomes a GPAI provider

A deployer whose product line consumes a vendor's foundation model begins non-trivial fine-tuning on production data. A platform engineer asks whether the organisation remains "only a deployer" for GPAI Code-of-Practice purposes. Chapter 4 refuses to let the engineer answer. Which response best captures the chapter-4 position?

- A. Fine-tuning does not change status; only pre-training a model from scratch makes an organisation a GPAI provider.
- B. **Article 25(1)(c)** allows a deployer who performs **"substantial modification"** of a GPAI model to become a provider in respect of the modified model and to **inherit the CoP obligations directly** — the status flip changes crosswalk row shape (artefact pointers shift from "attestation from vendor" to "deployer-produced artefact"), makes the deployer responsible for Article 53 technical documentation on the modified model, and if the modification brings the model into systemic-risk scope, pulls the deployer into the CoP safety-and-security workstream. The flip is a **legal determination** — counsel decides whether a specific fine-tuning event constitutes substantial modification — and the crosswalk's `gpai-cop-deployer-flip-check` row routes fine-tuning events registered in the lifecycle registry to counsel. The chapter's anti-pattern "Fine-tuning without lifecycle registration" is exactly the failure mode in the stem: without a lifecycle event per fine-tune, the deployer cannot tell when the threshold is crossed.
- C. Chapter 4 says any fine-tuning promotes the deployer to GPAI-provider status.
- D. The engineer may decide based on a parameter-count threshold documented in the CoP.

## Question 7 — NIST AI RMF alignment is not a compliance claim

A procurement reviewer proposes to answer a regulator's question about the organisation's EU AI Act posture with "we are aligned to NIST AI RMF." Chapter 5 refuses. Which answer applies?

- A. NIST AI RMF alignment is a compliance claim because OMB M-25-21 references RMF.
- B. NIST AI RMF 1.0 is a **voluntary framework**, not a statute; compliance is not legally required against RMF. The crosswalk treats RMF (and the GenAI Profile) as an **evidence vocabulary** — a way to organise the control plane's receipts and attestations into a shape that other instruments (OMB memos, Colorado AI Act safe harbour, vendor contracts) can read. The compliance claim is against the **statute** (EU AI Act, GDPR, Colorado AI Act, sector regulation); RMF is how the evidence is packaged, not what the obligation attaches to. Chapter 5 calls this out explicitly in the "NIST RMF alignment as a compliance claim" anti-pattern — "aligned to NIST AI RMF" is a packaging statement, not a compliance opinion, and `shared_evidence_with` references let one evidence stream serve both the statutory row and the RMF row without duplication.
- C. NIST AI RMF is a statute in the US and cannot be claimed without CAIO sign-off.
- D. RMF alignment is sufficient for EU AI Act purposes under Article 40 harmonised standards.

## Question 8 — Article 22 and the "solely automated" test

A product team deploys an agent that drafts credit-approval decisions and hands them to an operator who approves each in roughly 0.3 seconds with no reason capture. The team argues that because a human is in the loop, GDPR Article 22 does not apply. Chapter 6 refuses. Which answer best captures the chapter position?

- A. Any human in the loop defeats the "solely automated" characterisation of Article 22(1).
- B. **Superficial human review does not rescue a solely-automated decision.** EDPB guidance has consistently held that review must be **meaningful** to break the "solely" standard — reason-code capture on approval, sampling of approvals for quality, rotation of reviewers so no single human is the sole oversight for a given agent over long windows. A receipt showing "approved in 0.3 s with no reason" is approval theatre and leaves Article 22(1) applicable; Article 22(3) suitable measures (human intervention, expressing a point of view, contesting the decision) remain required for the Article 22(2)(a) / (c) exceptions; special-category data under Article 22(4) is further constrained. Chapter 6 also assigns the classification per use case to **counsel**, not the engineer — the engineer surfaces the facts and the receipts; counsel determines whether "legal or similarly significant effect" applies and whether the review is meaningful enough to break "solely".
- C. The 0.3-second review is sufficient because the system records it as a human decision.
- D. Article 22 does not apply to credit decisions regardless of the review path.

## Question 9 — Colorado AI Act safe harbour and shared evidence

A deployer argues that because the organisation has an EU AI Act posture, the Colorado AI Act (SB 24-205) requires no further rows — "Colorado is EU AI Act lite." Chapter 7 refuses. Which answer applies?

- A. Colorado is a subset of the EU AI Act, so EU rows cover Colorado too.
- B. Colorado SB 24-205 shares many substantive obligations with the EU AI Act but its **definitions differ** — "consequential decision", "substantial factor", "consumer", "essential service" are Colorado-specific terms that counsel maps per use case. The chapter's discipline is: (1) add one row per Colorado obligation (risk-management programme, algorithmic-discrimination assessment, consumer notice, information / correction / appeal rights, Colorado AG filing on discovered discrimination, public statement on reasonable care) rather than a single "covered by EU" row; (2) use `shared_evidence_with` to avoid duplicating the evidence streams that overlap with EU AI Act, GDPR, and NIST AI RMF rows; (3) honour the Act's **NIST AI RMF safe harbour** by citing the chapter-5 MEASURE / MANAGE rows as the risk-management programme's evidence rather than claiming "RMF alignment" without it; (4) tag jurisdiction on receipts (`payload.jurisdiction == 'us-co'`) so the auditor can filter the evidence per regime. Chapter 7's anti-pattern "Treating Colorado as EU AI Act lite" is exactly the failure mode in the stem.
- C. Colorado applies only to Colorado residents, so a `jurisdiction == 'us-co'` tag is sufficient without extra rows.
- D. The Act's safe harbour means NIST RMF alignment claims excuse Colorado-specific rows.

## Question 10 — Rights-impacting / safety-impacting designation authority

A platform engineer working on a federal-agency agent-fleet classifies several use cases as "rights-impacting" under OMB M-25-21 on their own technical assessment of the tier-1 scope, and writes the designation into the lifecycle registry. Chapter 8 flags this as a governance gap. Which answer best captures the chapter-8 position?

- A. The engineer is right — rights-impacting designation is a technical classification.
- B. The rights-impacting / safety-impacting designation under OMB M-25-21 is an **agency-governance decision owned by the agency Chief AI Officer (CAIO)**, not the engineer. The engineer **records the CAIO's determination** against each use case; the CAIO sign-off is recorded as a counsel-opinion-like artefact on the use-case entity, and the designation gates the minimum-practices set (pre-deployment testing, impact assessment, risk-mitigation, documentation, feedback mechanism, ongoing monitoring, human intervention, periodic review, public reporting). Chapter 8's anti-pattern "Rights-impacting designation set unilaterally" names this directly. The same chapter clarifies the generational transition: EO 14110 was revoked by EO 14179 (January 2025) and OMB M-24-10 was replaced by M-25-21 (April 2025); legacy rows against the earlier memos carry `instrument_status: superseded` with a `successor_row_id`, so the crosswalk tracks the lineage honestly rather than claiming currency against a superseded instrument.
- C. The engineer may designate rights-impacting; safety-impacting is the CAIO's call.
- D. The designation may be set by anyone with lifecycle-registry write access as long as it is logged.

## Question 11 — Two signatures and the `covered`-without-evidence trap

A reviewer composing the full crosswalk record proposes to ship it with the engineer signature only ("counsel will sign later when the opinion is ready"), and includes several rows marked `covered` with populated `coverage_rationale` but empty `evidence_streams` blocks. Chapter 9 refuses on two counts. Which answer applies?

- A. Engineer-only signing is fine; the counsel signature is cosmetic.
- B. Chapter 9 names **two distinct signatures** because the responsibilities are distinct: the **engineer** signs the technical mapping (artefact pointers verified, evidence streams executable, coverage states reflect good-faith assessment, schema complete); **counsel** countersigns that the mapping is a reasonable basis for the compliance opinion issued separately. An engineer-only record is a technical attestation with no compliance posture; a counsel-only record is a legal opinion built on nothing verifiable. Both must sign. Separately, chapter 9's CI gate rejects `covered` **without** `evidence_streams` as a self-assertion — the evidence stream is the auditor's reproducibility proof, and `covered` without it is compliance theatre. Chapter 9 also caps `evidence-provided-pending-legal-review` at 180 days (CI gate fails stale legal handoffs), fails on missing `source_version_date`, and fails when a referenced artefact commit falls off the main branch. The record is a living, signed, CI-gated artefact — not a one-shot PDF.
- C. The engineer's signature is sufficient; `covered` without evidence streams is acceptable for `coverage_rationale`-only rows.
- D. The CI gate may be bypassed for the initial record; refresh fills in the gaps.

---

## Answer key

1. **B.** Chapter 1's schema ("every row is mapped to one of the seven control-plane surfaces", "An obligation that maps to multiple surfaces gets one row per surface. Compound rows are rejected at review because they hide gaps") and chapter 2's "Compound rows" anti-pattern are the direct sources. Article 15 is cited in chapter 2 as the worked example of a cross-cutting article that produces at least three rows (accuracy → audit, robustness → authorization, cybersecurity → incident).

2. **B.** Chapter 1 "The legal-counsel boundary" enumerates the eight specific items the role does not do (compliance opinion, interpretation, DPIA conclusion, provider / deployer determination, high-risk classification, regulator filings, Article 22 exemptions, contract clauses) and names the bidirectional failure mode. The `evidence-provided-pending-legal-review` state is introduced in the same chapter as the explicit bookkeeping of the handoff.

3. **B.** Chapter 1 "Coverage states — what each means" introduces the fourth state explicitly as "the artefacts exist; the engineer believes they satisfy the obligation, but counsel's determination is required before the row can be marked `covered`." Chapter 9's "The review cadence" table and the CI-gate description add the 180-day hard cap that prevents the state from being used as indefinite parking.

4. **B.** Chapter 2 "Article 14 — Human oversight" and the "Oversight observed but not enforced" anti-pattern are the direct sources. The remediation is explicitly to "shift from 'observed oversight' to 'enforced oversight' by making the oversight sub-tree a PDP pre-condition for tiered actions." The chapter's "Approve all" UX finding names the reason-code-capture requirement.

5. **B.** Chapter 3 "Article 73 — Serious-incident reporting" is the direct source — the 2 / 10 / 15 day windows are statutory, and the `awareness_at` timestamp on the triage receipt is the defensible clock anchor (also called out as a common gap with the remediation being "add `awareness_at` to the triage-receipt schema as a required field"). The "'We'll build Article-73 capability after the first incident'" anti-pattern names the drill cadence requirement.

6. **B.** Chapter 4 "When the deployer becomes a GPAI provider" is the direct source — Article 25(1)(c) allows the deployer to become a GPAI provider through substantial modification. The `gpai-cop-deployer-flip-check` row routes every fine-tuning event to counsel; the "Fine-tuning without lifecycle registration" anti-pattern names the specific gap in the stem.

7. **B.** Chapter 5 "Why NIST AI RMF is in the crosswalk" and the "NIST RMF alignment as a compliance claim" anti-pattern are the direct sources. The chapter frames RMF as "evidence vocabulary" and notes that `shared_evidence_with` lets one stream serve both the statutory row and the RMF row — the statute is where the obligation lives.

8. **B.** Chapter 6 "Article 22 — Automated individual decision-making" is the direct source — "human in the loop that does not meet the 'solely' standard" is called out specifically, with EDPB guidance cited on meaningfulness. The classification of a use case under Article 22 is explicitly reserved to counsel in both the "Legal-handoff" field of the example row and the "What this chapter does NOT cover" section.

9. **B.** Chapter 7 "Shared evidence across EU AI Act, GDPR, and Colorado" and the "Treating Colorado as EU AI Act lite" anti-pattern are the direct sources. The NIST AI RMF safe harbour is named in the chapter opening and the risk-management row's `shared_evidence_with` references are the operational mechanism. The jurisdiction tag on receipts is called out in "Jurisdictional composition — one agent, many regimes."

10. **B.** Chapter 8 "OMB M-25-21 — government-use obligations" and the "Rights-impacting designation set unilaterally" anti-pattern are the direct sources. The generational transition (EO 14110 revoked by EO 14179 in January 2025; M-24-10 replaced by M-25-21 in April 2025; `instrument_status: superseded` + `successor_row_id` for legacy rows) is described in "Mapping the generational transition" and "EO 14110 and M-24-10 — legacy rows."

11. **B.** Chapter 9 "The two signatures", "The review cadence", and the "Anti-patterns" list are the direct sources — the engineer and counsel signatures are distinct records attesting to distinct responsibilities, and `covered` without `evidence_streams` is called out explicitly as a schema-validator failure. The 180-day cap on `evidence-provided-pending-legal-review` and the stale-`source_version_date` / missing-commit failures together define the CI gate.
