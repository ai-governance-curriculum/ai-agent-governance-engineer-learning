# exercise-02: Governance council pre-read and decision-log drill

> Companion to [chapter 3 — The governance-council pre-read, the one-pager per agent system, and the decision-log template](../03-governance-council-pre-read-one-pager-decision-log.md).

**Estimated effort:** 2 hours

## Objective

Produce the full artefact set for **one AI governance council meeting**: a pre-read deck, one one-pager per open decision item, and the signed decision-log entries closing each item. The scenario carries at least one item per decision class on the taxonomy (tier escalation, MCP onboarding, vendor renewal, incident risk acceptance, gap-remediation prioritisation) so that the exercise builds pattern-fluency across the full taxonomy.

The output is the exact bundle an auditor five years from now could read to reconstruct what the council decided and why — pre-read + one-pager + log, with every signature where chapter 3 says a signature should be.

## Scenario

The council meets on **Thursday 2026-12-18 at 14:00**. The fleet is the **Billing Assist for Zendesk** fleet from [exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md). The open council items for this meeting (five items, one per non-decommission decision class):

1. **cnc-2026-12-003 — Tier-1 escalation for auto-refunds ≤ €5.** Product proposes letting the agent execute refunds autonomously when the amount is ≤ €5 to reduce ticket handling time. Current tier is 2; proposal is tier 1 with an explicit €5-per-action cap. Open counsel question: does this fall under GDPR Article 22 "legal or similarly significant effect"?
2. **cnc-2026-12-004 — Onboard the Stripe MCP server.** The agent currently reads Stripe via a REST wrapper; the proposal is to replace it with the official Stripe MCP server (tier-2 vendor attestation complete per mod-310 ch 7). Decision: approve onboarding, approve the tool fence, approve the `refund:draft` scope grant.
3. **cnc-2026-12-005 — Zendesk MCP vendor renewal.** The Zendesk MCP server has been live for 10 months at tier-2 attestation; renewal is due. Vendor's SOC 2 Type II refresh is current; a new incident-notification SLA clause has been added.
4. **cnc-2026-12-006 — Incident risk acceptance for inc-2026-11-004.** A non-serious incident (customer sent an email in response to a draft the agent produced; the draft had minor factual inaccuracy; human reviewer caught it and corrected before send). RCA references a mod-303 policy gap that was closed in v2.4. Decision: accept residual risk, close the incident.
5. **cnc-2026-12-007 — Gap-remediation prioritisation.** The mod-311 regulatory crosswalk has 15 `partial` / `gap` rows (per exercise-01); the proposal is a prioritisation order (which three close in Q1 2027, which five in Q2, which five in Q3, which two deferred to 2028 with risk-register acceptance).

The council's current membership: chair (VP Governance), counsel (CIPP/E), product (VP Product), platform engineering (VP Platform), security (CISO delegate), ML (VP ML), the governance engineer (you), and the risk engineer (joining for items 1 and 4).

Context the engineer brings in:

- Current state of each surface for the Billing Assist agent.
- The mod-311 crosswalk slice for the fleet.
- The incident record for inc-2026-11-004.
- The Stripe and Zendesk vendor-attestation packs.
- The programme record from exercise-01.

## Prerequisites

- [Chapter 3 — The governance-council pre-read, the one-pager per agent system, and the decision-log template](../03-governance-council-pre-read-one-pager-decision-log.md).
- [exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md) programme record (for the council cadence context).
- [mod-311 exercise-01](../../mod-311-regulatory-mapping-for-agents/exercises/exercise-01-eu-ai-act-articles-10-14-15-to-deliverable-map.md) crosswalk rows (for item 1 and item 7).
- [mod-310 ch 7 — vendor attestation templates](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) (for items 2 and 3).
- [mod-309 ch 6 — post-mortem + CAP back-feed](../../mod-309-agent-incident-response/06-post-mortem-and-cap-back-feed.md) (for item 4).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-02-council-cycle-2026-12/`:

1. **`pre-read/cnc-meeting-2026-12.md`** — the pre-read deck following chapter 3's eleven-slide spine. Markdown with one H2 per slide. Includes the programme-health slide with the standard table format.
2. **`one-pagers/`** — one file per open item:
   - `cnc-2026-12-003-tier-1-escalation.md`
   - `cnc-2026-12-004-stripe-mcp-onboarding.md`
   - `cnc-2026-12-005-zendesk-mcp-renewal.md`
   - `cnc-2026-12-006-incident-risk-acceptance.md`
   - `cnc-2026-12-007-gap-remediation-prioritisation.md`
   Each follows chapter 3's one-pager template; each fits on ≤ two sides when rendered.
3. **`decision-log/`** — one signed entry per item. Each entry follows chapter 3's decision-log schema:
   - `dlg-2026-12-003.yaml` (approved-with-conditions — three conditions open)
   - `dlg-2026-12-004.yaml` (approved)
   - `dlg-2026-12-005.yaml` (approved-with-conditions — one condition)
   - `dlg-2026-12-006.yaml` (approved — accepted residual risk)
   - `dlg-2026-12-007.yaml` (approved-with-conditions — Q2 2027 re-review condition)
   Each entry carries the chair signature (stub), engineer countersignature (stub), and legal countersignature (stub for items 1, 3, and 7 where regulatory posture is touched).
4. **`meeting-notes.md`** — the in-meeting notes the engineer took real-time. Not polished prose; the raw decision + condition text as spoken, time-stamped. Lands at T+1 per chapter 3's flow.
5. **`programme-record-delta.yaml`** — the diff that would land on the programme record after the meeting: open items closed, condition tickets opened, agent-card refresh triggers, tier-record change proposals.
6. **`verify/validate.py`** — script that:
   - validates the pre-read deck has all eleven slide sections,
   - validates each one-pager fits in ≤ 2 sides when rendered,
   - validates each decision-log entry against the schema,
   - confirms legal countersignature is present on every regulatory-touching item,
   - rejects any decision-log entry where the rationale appears to be post-hoc (signal: timestamp on the rationale > T+5 days).

## Steps

1. **Read chapter 3.** Note the three artefact types (pre-read, one-pager, log), the eleven-slide spine, the six decision classes, the three-signature discipline.
2. **Draft the programme-health slide first.** The slide anchors the whole pre-read; without it, the rest reads out of context. Populate every cell against the exercise-01 programme record's state; it is OK to synthesise plausible values for the "this month vs. last month" columns.
3. **Author the five one-pagers.** Start with item 1 (the tier escalation) — it is the most complex and will pattern-check the template. For each one-pager:
   - The ask in one sentence.
   - The current state table against all six surfaces.
   - Two to three alternatives.
   - The regulatory posture (which crosswalk cells touch).
   - Legal questions open (for the items where counsel's review is gating).
4. **Assemble the pre-read.** Follow the eleven-slide spine. Slide 2 is the fleet snapshot; slides 5–9 are the five open items; slide 10 is programme health.
5. **Run the meeting-notes drill.** Imagine the meeting runs. Write `meeting-notes.md` as the engineer's raw real-time notes: for each item, what the chair said, what counsel asked, what conditions landed. Keep the notes under 300 words per item.
6. **Convert notes into decision-log entries.** Each entry has: ask summary, decision, conditions with owners and due dates, rationale (the "why the council said yes with these conditions"), dissenting voices (item 1 should have a security-SecOps dissent recorded as non-blocking, per chapter 3's example), chair signature (stub), engineer countersignature, legal countersignature where required.
7. **Produce the programme-record delta.** The diff: close the five items in `council_items.closed`; add condition tickets to the engineering backlog; update the tier-record proposal for Billing Assist; schedule the next council briefing.
8. **Validate.** Run the validator. Fix every rejection.
9. **Self-review.** For each decision-log entry, ask: would a reader five years later understand why the council decided as it did? For each one-pager, ask: would a council member arrive informed and ready to decide after a 10-minute read?

## Acceptance criteria

- The pre-read has all eleven slide sections.
- Every one-pager fits on ≤ 2 sides when rendered to PDF or printed Markdown.
- Each one-pager carries all seven required fields (ask, current state, proposed change, alternatives, regulatory posture, legal questions, decision-log stub).
- Each decision-log entry carries the required signatures per chapter 3's three-signature discipline (chair always; engineer always; legal when regulatory posture is touched).
- Item 1's log entry includes at least one dissenting voice recorded as non-blocking.
- Item 7's prioritisation decision names each of the 15 gap rows explicitly with an assigned quarter.
- The `programme-record-delta.yaml` is applicable without manual editing to the exercise-01 programme record.
- Validator passes with no errors.

## Stretch goals

- **The denied-decision variant.** Author an alternative version of item 1 where the council *rejects* the tier-1 escalation. The rejection must be defensible (what was the pivotal objection), the rationale must preserve the council's reasoning, and the dissenting voices must now be the engineer's recorded dissent (the engineer felt the €5 cap was sufficient). Shows the artefact template works in both directions.
- **The out-of-cycle meeting.** Imagine a serious incident lands on 2026-12-24 (post-meeting) and triggers an out-of-cycle council meeting on 2026-12-30. Author the pre-read (short — one item, incident-risk-acceptance), the one-pager, the log. Argue how the out-of-cycle run differs operationally from the monthly rhythm.
- **The decision-log diff viewer.** Write a tool that takes two decision-log entries for the same agent (e.g., item 1 in this cycle and a hypothetical item from Q2 2027) and shows the cumulative set of conditions on that agent, their closure state, and which ones remain open. This is what internal audit uses when asked "what has the council decided on this agent?"
- **Counsel-handoff memo.** For item 1's open counsel question (GDPR Article 22 interpretation), author the ≤ 200-word memo to counsel that is specific enough for counsel to answer in one pass. Follow the mod-311 ch 1 "boundary 1" shape.
- **Cycle-over-cycle regression.** Compare this pre-read's programme-health slide to a hypothetical previous month's. Highlight: which measures improved, which degraded, which stayed flat. The regression view is what a council member reads during the fleet-snapshot slide.

## How this fits the capstone

The one-pagers and decision-log entries from this exercise are the bridging artefacts in [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) between the per-module technical deliverables and the capstone's governance-package narrative. A capstone that does not run this exercise has no council-facing representation of the artefact set the engineering modules produced.

Pattern this exercise builds: engineers who have never sat in a council meeting underestimate how much work goes into *authoring the decision context*. The one-pager that fits on two sides is not shorter because it is less important; it is shorter because it has been sharpened. The sharpening is the craft.
