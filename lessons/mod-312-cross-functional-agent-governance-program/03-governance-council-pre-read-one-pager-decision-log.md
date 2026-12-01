# The governance-council pre-read, the one-pager per agent system, and the decision-log template

> **This chapter answers:** when the AI governance council meets, what is the pre-read deck the engineer hands them, what is the one-pager per agent system under review, and what is the decision-log entry that captures what the council actually decided — formatted so that a council member can prepare in twenty minutes, a counsel colleague can pattern-match to the regulatory posture, and an auditor five years later can reconstruct the decision without asking anyone?

## Why these three artefacts have to exist as-named

The charter in [chapter 2](02-program-charter-and-cadences.md) names the monthly council-briefing cadence. That cadence is only operational if the engineer can hand three specific artefacts to the council's chair the week before:

1. **A pre-read deck** — the 10-to-15-slide pack that frames every open decision in the context of the fleet, the risk posture, and the last council's outcomes.
2. **One one-pager per agent system under review** — the two-sided single-page document a council member can read on their phone the evening before the meeting.
3. **A decision-log template** — pre-filled for every open item, waiting for the chair's sign-off to be closed.

The three artefacts correspond to the three jobs the council does: *orient* (pre-read), *decide specific items* (one-pagers), *bind the decision durably* (log).

A programme that produces the first two and not the third has made decisions nobody can reproduce. A programme that produces the third but not the first two has a log of decisions made without prepared evidence. A programme that produces only the pre-read is running council theatre, not a decision body. All three must exist.

## The pre-read deck — the fleet-wide orientation artefact

The pre-read deck is the engineer's one chance each month to show the council the state of the fleet in the vocabulary the council can act on. It is not a status report; it is a decision-framing artefact. Good pre-reads provoke the right questions; status-report pre-reads provoke no questions, because they have told the reader nothing they can decide on.

### Structure — the eleven-slide spine

A council pre-read deck lands at 10–15 slides, not 40. The spine:

1. **Cover** — meeting date, fleet in scope, chair, engineer, legal present, previous-meeting-minutes reference.
2. **Fleet snapshot** — agent count by tier, open council items, cadence-health summary (did every cadence fire since last meeting?), open incidents, open gaps from mod-311 crosswalk.
3. **The last meeting's conditions** — any decision the previous council made with a condition (e.g., "approved pending counsel review of Article 22 exemption") — are the conditions met? Table format.
4. **Open council items — index** — one row per item, with the one-pager reference and the decision class (tier escalation, MCP onboarding, vendor renewal, incident risk acceptance, gap-remediation prioritisation).
5. **Open council item 1** — one slide, not a verbatim copy of the one-pager; the slide names the decision, the ask, the key tradeoff, the two or three alternatives, the engineer's recommendation (if any), the counsel question still open (if any).
6. **Open council item 2** — same.
7. **Open council item N** — same, for up to roughly five items per meeting; a meeting with more than five decision items has been poorly managed and should spill to an out-of-cycle meeting.
8. **Serious incidents since last briefing** — one slide per incident, tying to the mod-309 record, the Article 73 projection state, the root cause, the regression fixtures back-fed.
9. **Changes to the control plane** — new policies shipped, new MCP servers onboarded, new vendor attestations, new tier records, regulatory crosswalk cell changes. One slide, bulleted.
10. **Programme health** — cadence drift, RACI drift, certifications roster changes, upcoming regulatory deadlines. One slide.
11. **Next meeting preview** — what will land next month. One slide.

Slide 2 and slide 10 are the **programme-health frame**; they are what let the council read the rest of the deck in context. A pre-read that skips the fleet snapshot assumes shared context that may not exist.

### The programme-health slide — standard frame

Every pre-read includes a programme-health slide formatted identically month over month, so the council can diff it from memory:

```markdown
## Programme health — <month> <year>

| Measure | This month | Last month | Target |
|---|---|---|---|
| Agents in scope (total) | 23 | 23 | — |
| Tier-1 agents | 2 | 2 | — |
| Tier-2 agents | 15 | 14 | — |
| Tier-3 agents | 6 | 7 | — |
| Cadences fired on schedule | 6 / 7 | 7 / 7 | 7 / 7 |
| Cadences in drift | 1 (release-assurance) | 0 | 0 |
| Open council items | 4 | 5 | — |
| Decisions closed last cycle | 3 | 4 | — |
| Serious incidents last 30 days | 1 | 0 | — |
| Agent cards current (< 90d) | 20 / 23 | 22 / 23 | all < 90d |
| Regulatory-crosswalk cells covered | 58 / 73 | 56 / 73 | 73 / 73 |
| Regulatory-crosswalk cells with partial / gap | 15 | 17 | 0 |
| Certification-gate pass rate (quarter) | 82% (14/17) | 76% | — |
| Certification-gate avg time to decision | 8 days | 7 days | ≤ 10 days |

**Narrative — one short paragraph.** Release-assurance drift this month is attributable to the unplanned Billing Assist tier-2.5 hotfix; corrective-action plan filed; expected back on cadence by next meeting. All other cadences on schedule.
```

The standard format matters because the council's mental model of "is the programme healthy" is built across months, not within a single month.

### What the pre-read deck must NOT be

- **Not a status report.** The council does not need a happy summary of the engineer's work; they need the state of the fleet at the altitude they can act on.
- **Not a one-way narrative.** Every decision slide names the ask explicitly. "FYI, we might change the tier of Billing Assist" is not a decision ask; "we propose tier 1 escalation; decision requested" is.
- **Not a document long enough to require reading in the meeting.** A pre-read that shows up as the slide-deck-run-during-the-meeting defeats the pre-read's purpose; the council is supposed to arrive already informed.
- **Not a channel for engineer-side dissent.** If the engineer disagrees with a decision the council is likely to make, the dissent is captured in the decision log as context, not embedded in the pre-read. The pre-read is neutral evidence.

## The one-pager per agent system — the per-item decision artefact

Every open council item has a one-pager. The one-pager is the dense evidence record a council member reads in 10 minutes and a counsel colleague reads for the Article-27 / Annex-III / Article-22 implications. A good one-pager is read standalone — a counsel colleague who has never seen the pre-read deck should still be able to pattern-match the one-pager to the organisation's regulatory posture.

### The one-pager template

```markdown
# Council one-pager — <item id> — <item title>

**Decision class:** tier-escalation | mcp-server-onboarding | vendor-renewal | incident-risk-acceptance | gap-remediation-prioritisation | decommission | <other>

**Fleet / agent:** <agent id> — <fleet> — <tier at time of writing>
**Prepared by:** <engineer name>, <role> — <date>
**Prepared for:** AI governance council, <meeting date>
**Decision requested by:** <date, usually the meeting date>

## The ask (one sentence)

"We propose <specific action>; decision requested."

## Why now

Two or three sentences stating what triggered this item (business driver, regulatory trigger, incident finding, gap-remediation deadline). Honest, not aspirational.

## Current state (as evidence)

| Surface | State today | Reference |
|---|---|---|
| Identity | <current OAuth client profile, DPoP posture> | mod-302 artefact pointer |
| Authorization | <current policy bundle version, scope set> | mod-303 artefact pointer |
| Tool use | <current MCP registry entries, tool fence> | mod-304 artefact pointer |
| Oversight | <current HITL posture, CIBA triggers, deadman cadence> | mod-306 artefact pointer |
| Audit | <current action-receipt schema, retention> | mod-308 artefact pointer |
| Incident | <open incidents, last incident, mean time to containment> | mod-309 artefact pointer |

## Proposed change

What changes in each of the surfaces above, with reference commits / version-bumps.

## Tradeoff and alternatives

- **Alternative A** — <most-conservative option>. Pro / con.
- **Alternative B** — <proposed>. Pro / con.
- **Alternative C** — <most-aggressive option>. Pro / con.

Explicitly note which alternative the engineer recommends, or `no-engineer-recommendation` if the choice is purely business / legal.

## Regulatory posture

Which cells of the mod-311 crosswalk the decision touches:

- `eu-ai-act-art-14-1` — this decision changes <state> from <x> to <y>.
- `colorado-sb-24-205-consequential-decision` — <implication>.
- Etc.

Any state that requires counsel review is flagged `evidence-provided-pending-legal-review`.

## Legal questions open

- <counsel question 1 — in a form counsel can answer in one pass>
- <counsel question 2 — same>

## Risk register impact

- <risk-register row id> — <status change requested>

## Decision-log entry stub

```yaml
decision_log_entry:
  item_id: <id>
  status: pending
  decision: null
  conditions: []
  dissenting_voices: []
  countersignature: null
```
```

A one-pager that violates the single-page constraint has either included content that belongs in the referenced module's artefact or has not been sharpened enough. Two sides is the ceiling.

### The six decision classes

A council cannot operate on an open-ended taxonomy of decisions. The programme recognises six decision classes:

| Class | What it decides | Who sponsors | Who must be present |
|---|---|---|---|
| **tier-escalation** | Tier change for a specific agent (up or down) | Product + governance engineer | Council chair, product, legal (if tier up to regulated), governance engineer |
| **mcp-server-onboarding** | Approve a new MCP server + its tool fence | Governance engineer + platform engineer | Council chair, governance engineer, platform engineer, security |
| **vendor-renewal** | Approve or re-approve a vendor at a given attestation tier | Governance engineer + procurement | Council chair, governance engineer, procurement, security |
| **incident-risk-acceptance** | Accept residual risk from a post-RCA finding, or require further remediation | Governance engineer + security + product | Council chair, product, legal, security, governance engineer |
| **gap-remediation-prioritisation** | Order of gap closure from mod-311 crosswalk | Governance engineer | Council chair, governance engineer |
| **decommission** | Approve decommission of an agent | Product + governance engineer | Council chair, product, governance engineer, legal (for retention disposition) |

An item that does not fit any of the six classes is either a routine programme operation (and does not need the council) or is miscategorised (and needs re-routing). A seventh catch-all class is a sign the taxonomy has broken; raise it as a programme-record refresh item instead.

## The decision log — the durable binding record

Every council decision writes a decision-log entry. The entry's job is three-fold: it binds the decision, it records the context (who dissented, which conditions were attached), and it is the evidence an auditor reads five years from now when asking "why did this organisation approve this?".

### The decision-log schema

```yaml
decision_log_entry:
  entry_id: dlg-2026-12-003
  item_id: cnc-2026-12-003                    # matches the pre-read / one-pager id
  decision_class: tier-escalation
  decision_date: 2026-12-18
  meeting_id: cnc-meeting-2026-12
  agent_or_fleet: agt-billing-assist-eu

  context_refs:
    pre_read_deck: "pre-read/2026-12.pdf"
    one_pager: "one-pagers/cnc-2026-12-003.md"
    programme_record: "programme-records/pgm-example-corp-billing-assist-2026-12.yaml"

  ask_summary: |
    Approve tier-1 escalation for Billing Assist EU, with capability fence
    limiting auto-refunds to €5 or less per customer per calendar quarter.

  decision: approved-with-conditions         # approved | approved-with-conditions | rejected | deferred

  conditions:
    - id: cnd-001
      text: "Counsel to confirm Article 22 'legal or similarly significant effect' analysis within 10 business days."
      owner_role: legal
      due: 2027-01-05
      status: open
    - id: cnd-002
      text: "Mod-306 CIBA fallback wired for any customer with outstanding disputes; evidence on OTLP-GenAI stream before go-live."
      owner_role: agent-platform-engineer
      due: 2027-01-15
      status: open
    - id: cnd-003
      text: "Monthly incident-review to include a tier-1 action-receipt audit sample for the first quarter."
      owner_role: ai-agent-governance-engineer
      due: recurring
      status: active

  rationale: |
    The council accepts the engineer's analysis that the €5 capability
    fence limits per-action blast radius to an amount where the harm
    to a wrongly-charged customer is an inconvenience rather than
    a financial injury. The CIBA fallback addresses the case of a
    customer actively disputing; the action-receipt audit sample provides
    independent verification that the fence holds. Counsel's Article 22
    analysis is the gating condition for go-live.

  dissenting_voices:
    - role: security-secops
      summary: |
        Noted concern that credential-rotation SLA for the Zendesk MCP
        server is at the maximum of the policy window (90 days); asks
        that rotation be tightened to 30 days before next tier review.
      recorded_but_not_blocking: true

  engineer_dissent: null                       # null if engineer did not dissent; filled if they did

  sign_off:
    chair_name: <council chair>
    chair_signature:
      alg: ES256
      kid: council-chair-2026
      value: <sig>
    engineer_countersignature:
      alg: ES256
      kid: aicg-pgm-2026-11
      value: <sig>
    legal_countersignature:
      alg: ES256
      kid: legal-2026
      value: <sig>                             # required when decision affects regulatory posture

  effect_on_programme_record: |
    Billing Assist EU tier record (mod-307) is updated to tier-1 pending
    counsel's condition cnd-001. Policy bundle v2.4 is prepared but not
    loaded until counsel confirms. Decision item is closed in the
    programme record on 2026-12-19.

  review_triggers:
    - "Counsel determination on cnd-001 arrives — move tier record to tier-1 live."
    - "If counsel determination negative — re-open decision at next council."
    - "Any serious incident involving an auto-refund — immediate re-review."
```

### Three-signature discipline

The log carries three signatures when the decision affects regulatory posture:

- **Chair signature** — the council's authority that the decision was made in-meeting.
- **Engineer countersignature** — the operating owner's attestation that the artefact accurately records what the council decided.
- **Legal countersignature** — present when the decision touches a regulatory cell; absent when the decision is purely operational.

The three signatures correspond to the three accountabilities. A log with only one signature is a record the organisation cannot defend.

### What the decision log is NOT

- **It is not meeting minutes.** Minutes record the conversation; the log records the decision. The two artefacts are complementary; the log is the durable control.
- **It is not a post-hoc rationalisation.** The rationale is written in the week after the meeting, with the council chair's review, not retrofit a year later for an audit. A rationale authored for an audit reads obviously post-hoc and loses evidentiary weight.
- **It is not a place to re-argue the decision.** Dissent is recorded once, in the `dissenting_voices` block, not elaborated into a position paper. The log is a binding record, not a debate thread.

## The pre-read-to-log flow — the week-by-week rhythm

The council-briefing cadence is monthly; the artefact flow around it is weekly:

- **Week before meeting (T−7 days).** One-pagers finalised, pre-read deck landed in the governance repository, meeting invite confirmed, pre-read link distributed to council members.
- **T−3 days.** Council chair's open questions aggregated; any item that needs a conversation before the meeting (e.g., counsel has a clarifying question) is addressed.
- **Meeting day (T).** Meeting runs against the one-pagers. Engineer takes real-time notes in the decision-log stubs — not polished prose, just the decisions and conditions as spoken.
- **T+1 day.** Engineer cleans up the decision-log entries; routes each to the chair for signature and to legal (where required) for countersignature.
- **T+5 days.** All decision-log entries signed and countersigned. Engineer updates the programme record: closes the decision items in the `council_items.closed` block, propagates condition tickets to the engineering backlog, updates the tier / policy / registry artefacts the decisions affect.
- **T+7 days.** Next meeting's open-item slate is updated with any item deferred from this meeting, plus new items that landed since.

A decision that is still unsigned at T+5 is a decision that is drifting toward the next meeting's open-item list — the CI gate flags it.

## The audit-reproducibility test

The test oracle for the whole chapter's artefact set is a single question: an auditor five years from now asks "why did your organisation approve tier-1 escalation of Billing Assist in December 2026?". The engineer (or the engineer's successor) should be able to answer by handing over:

- The decision-log entry (the binding record).
- The one-pager referenced by that entry (the evidence at the time).
- The pre-read deck context (the fleet state at the time).
- The programme record from that quarter (the operating state).
- The mod-311 crosswalk row (the regulatory posture at the time).

Any missing artefact breaks the chain. A decision-log entry pointing to a pre-read deck that no longer exists is an audit finding. The governance repository's retention policy keeps all four artefacts for the lifetime of the organisation's AI-governance programme + the applicable statute-of-limitations window from the relevant regulator — in practice, at minimum 10 years for EU AI Act post-market monitoring evidence.

## Anti-patterns

- **Pre-read lands the morning of the meeting.** A pre-read that is not actually pre-read defeats its purpose. The cadence fires at T−7 days; a pre-read that lands at T−1 is already drift.
- **One-pagers longer than two sides.** A one-pager that spills to three pages is either carrying content that belongs in a referenced artefact (the policy bundle, the tier record, the incident record) or has not been sharpened. The two-side ceiling is the discipline.
- **Decision-log entries written weeks later.** An entry written at T+30 days has lost the fidelity of the meeting; the "rationale" block reads post-hoc and the "dissenting voices" block is reconstructed from memory. The T+5 ceiling is the control.
- **No counsel countersignature on regulatory-touching decisions.** A tier-escalation decision that affects the organisation's EU AI Act posture but has no legal countersignature is a decision whose legal defensibility is not recorded. The three-signature discipline is specifically engineered to prevent this.
- **Seven decision classes become fourteen.** When a team starts inventing new decision classes for every new kind of item, the taxonomy has lost cohesion. Add new classes deliberately in a programme-record refresh, not ad-hoc.
- **Engineer-votes-on-the-decision.** The engineer records the decision; the engineer does not vote. If the engineer's view on a decision matters, it goes in `engineer_dissent` as context — but the decision is the council's.
- **Pre-read is a decision-making document.** The pre-read orients and frames; the one-pager is the decision-supporting evidence; the log is the binding record. Collapsing the three roles into one deck is the most common failure mode.
- **Dissent is unrecorded or re-argued forever.** A dissent recorded once in `dissenting_voices` is operationally correct; a dissent that becomes a running position paper is the symptom of a decision the council never properly closed.

## What this chapter does NOT cover

- **The agent-governance card referenced by the one-pager's `Current state` table** — [chapter 4](04-agent-governance-slice-of-model-card.md).
- **The handoff contracts that feed one-pager evidence from peer roles** — [chapters 5–6](05-handoff-contracts-with-analyst-and-risk-engineer.md).
- **The certifications roster shown in the programme-health slide** — [chapter 7](07-certifications-portfolio.md).

## Summary

- Three artefacts anchor every council cycle: the **pre-read deck** (fleet-wide orientation), the **one-pager** (per-decision evidence), the **decision log** (binding record).
- The pre-read deck follows an eleven-slide spine and carries a standard programme-health slide the council can diff month over month.
- The one-pager fits on two sides and follows a fixed template: ask, current state by surface, proposed change, alternatives, regulatory posture, legal questions, decision-log stub.
- The council operates against six decision classes (tier-escalation, mcp-server-onboarding, vendor-renewal, incident-risk-acceptance, gap-remediation-prioritisation, decommission). A seventh is a sign the taxonomy needs explicit extension, not silent drift.
- The decision log carries up to three signatures (chair, engineer, legal) and records rationale, conditions with owners and due dates, and dissenting voices.
- The pre-read-to-log flow runs on a weekly rhythm around a monthly briefing: T−7 pre-read lands, T meeting, T+5 log signed, T+7 open-item slate updated.
- The audit-reproducibility test is the artefact set's oracle: five-year-later reconstruction without asking anyone.
- The engineer records; the council decides. The engineer does not vote.

Continue to [chapter 4](04-agent-governance-slice-of-model-card.md) for the agent-governance slice of a model / system / dataset card — the per-agent artefact the one-pager's `Current state` table references.
