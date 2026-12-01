# exercise-04: Regulatory surface for agents — overview

**Estimated effort:** 2 hours

## Objective

Translate the regulatory surface for a specific agent into a concrete **engineering-obligations register** — a table where every cell is actionable, every article / section is tied to a module-owned deliverable, and the table is defensible to both legal counsel ("are the obligations correctly stated?") and to the agent-platform engineer ("can I build what this says?"). By the end you should be able to take any inbound regulatory claim ("the EU AI Act requires us to…") and either confirm it against the register or triage it as counsel-shaped rather than engineering-shaped.

## Prerequisites

- Chapter 05 — *The regulatory surface for agents*.
- Chapter 07 — *Engagement contract with peer and adjacent roles* for the handoff to counsel.
- Primary texts (read or skim as needed):
  - [EU AI Act (Regulation (EU) 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — at minimum Articles 12, 14, 15, 26, 50, 72, 73.
  - [Colorado AI Act (SB 24-205)](https://leg.colorado.gov/bills/sb24-205) — skim the deployer / developer section and the consumer-rights section.
  - [OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf) — skim the safety-impacting / rights-impacting definitions and minimum risk-management practices.
  - [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisition-of-Artificial-Intelligence-in-Government.pdf) — skim the vendor-attestation and acquisition-governance sections.
  - [GDPR Articles 22](https://gdpr-info.eu/art-22-gdpr/) and [25](https://gdpr-info.eu/art-25-gdpr/).

## Problem statement

You are the AI Agent Governance Engineer at a global enterprise. One of your business units wants to deploy a **loan-triage agent** that will:

- Pre-screen loan applications submitted through the bank's web portal, producing a recommendation (*recommend-approve / recommend-decline / human-review*) and a one-paragraph rationale.
- Call an internal credit-scoring API (a classical ML model operated by the risk team).
- Call an internal document-processing MCP server to parse uploaded financial statements.
- Pass the recommendation into a downstream human review queue for the *human-review* path; for *recommend-approve* and *recommend-decline*, a human loan officer must be able to review within the applicable regulatory timeline but the system otherwise proceeds.
- Serve applicants in the EU (primarily Ireland and Spain), in Colorado (physical branches + online), and offered to multiple US federal agency credit-advisory pilots as part of a GSA Schedule proposal.

The business unit is pushing to deploy in 90 days. Legal counsel has flagged "we need the EU AI Act, Colorado AI Act, OMB M-24-10, and GDPR Articles 22 / 25 all cleared." Your deliverable is the register that converts those flags into engineering-shaped obligations.

## Requirements

Deliver `loan-triage-regulatory-register-v1.md` with these sections:

### Part A — Scope assertion

A 150–250-word section that states:

- The agent's **regulatory classification** under each regime you will register against:
  - EU AI Act — is this a high-risk AI system per Annex III? Cite the specific Annex III area. Which articles directly apply?
  - Colorado AI Act — does this qualify as a "high-risk AI system" making a "consequential decision"? Which obligations apply?
  - OMB M-24-10 — if applicable, would this qualify as safety-impacting or rights-impacting?
  - GDPR — does Article 22 apply (solely automated decision with legal or similarly significant effect)? What is the status of the *recommend-approve* and *recommend-decline* paths with respect to "solely automated"?
- The **provider / deployer / developer / vendor** role your organisation plays under each regime.
- Any **assumption that counsel will need to confirm** — explicitly flagged as `[counsel-confirms]`.

### Part B — Obligations register

The core deliverable. A table with these columns:

| # | Regime | Article / section | Obligation (paraphrase) | Primary surface (1–6) | Engineering deliverable | Owning module | Status | Counsel-confirms? |
|---|---|---|---|---|---|---|---|---|

Populate **at least 20 rows** covering:

- EU AI Act Articles 12, 14, 15, 26, 50, 72, 73 (at least one row per article; multiple if an article imposes multiple obligations).
- At least three Colorado AI Act obligations (impact assessment, consumer notice, consumer appeal / explanation, etc.).
- At least two OMB M-24-10 obligations.
- GDPR Article 22 and Article 25.

For each row:

- **Obligation** should be a one-line paraphrase (not a verbatim quote) but should *faithfully* reflect the article.
- **Primary surface** is one of 1–6 (identity / authorization / tool-use / lifecycle / oversight / audit-incident).
- **Engineering deliverable** names the specific artifact (e.g., "FRIA technical sections per chapter 04", "OpenTelemetry-GenAI event emission at policy-decision and tool-call boundaries", "approval gate composed via Token Exchange + CIBA").
- **Owning module** is one of mod-301 through mod-312.
- **Status** is `missing` / `partial` / `present`.
- **Counsel-confirms?** is `Y` or `N` — `Y` marks the obligations that depend on a legal interpretation you have explicitly chosen *not* to make.

### Part C — Conflict and gap analysis

- Identify at least **two** obligations that *stack* across regimes (same engineering deliverable satisfies multiple regime obligations) and show the stacking in the register.
- Identify at least **one** potential *conflict* — an obligation that one regime arguably requires and another arguably forbids, or where the two regimes disagree on scope or on timing (e.g., GDPR Article 22's "solely automated" test interacts with the EU AI Act's "human oversight" expectations; Colorado AI Act's consumer-explanation obligation interacts with GDPR's limits on disclosing proprietary logic).
- For each conflict, name the surface that resolves it (e.g., "the HITL surface's approval-gate primitive resolves the GDPR / EU AI Act question by introducing human intervention, but only if the approval is not performative").
- Identify at least **one** obligation where the delivery is *entirely outside* this role's scope (e.g., published privacy notice, conformity-assessment submission, market-surveillance authority notification) — and name the actual owner (counsel / head-of-governance / specific business team).

### Part D — Counsel-handoff memo

A one-page memo (≤ 500 words) you would send to legal counsel with:

- The full Part B register attached.
- A bullet list of the rows marked `[counsel-confirms]` — specifically asking counsel to confirm the regulatory interpretation.
- A bullet list of items you believe **are not** engineering-shaped obligations that someone (business unit, vendor, counsel) has nevertheless been trying to route onto your queue — and the redirect.
- An explicit statement that this memo does **not** constitute a legal interpretation; you are packaging the obligations for counsel.

## Acceptance criteria

- Part A names the specific Annex III area (e.g., financial services / creditworthiness assessment) rather than a generic "high-risk" assertion.
- The Part B register has at least 20 rows, every row cites a real article / section, every row has a specific engineering deliverable, every row has a module assignment.
- No row conflates engineering obligations with legal interpretation — rows that depend on interpretation are flagged `[counsel-confirms]`.
- The Part C conflict is specific and localised (not "regulations differ" — rather "GDPR Article 22's limit on solely automated decisions interacts with…").
- The Part D memo is in a form you would actually send to counsel today — no placeholders, no TODOs.

## Stretch goals

- Extend the register to cover **EU AI Office GPAI Code of Practice** obligations for the foundation-model provider your bank sources from (if any) — and show how those propagate into your deployer-side evidence.
- Add a **GDPR DPIA (Data Protection Impact Assessment)** section and tie it to the 42005-shape impact assessment from chapter 04.
- Produce a one-page diagram showing how the loan-triage agent request flow intersects each regulatory touchpoint (useful for the counsel handoff).
- Run exercise-02's incident-localisation pattern on this agent: name three plausible failure modes and show which register rows become the regulatory touchpoint for each.
