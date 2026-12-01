# The override hierarchy and the post-hoc review of emergency access

> **This chapter answers:** when an approval gate, override, or deadman firing lands somewhere that has to decide, exactly *who* is authorised to decide what at which tier, how do escalations climb, how are approvers rotated so authority does not calcify to one on-call seat, and once an emergency-access decision has been taken under time pressure, what is the post-hoc review that makes the extraordinary act auditable rather than a durable norm?

## Why the hierarchy is a governance product

A fleet with the first six chapters' infrastructure in place — primitives mapped to Article 14, consent-receipts, Token Exchange + Step-Up + CIBA, approval gates, deadman switches, framework wrappers — is still one ambiguity away from failure. The ambiguity is the authority chain. If a €50,000 wire transfer approval shows up on five people's screens, three different seniorities, no documented primary, the gate's receipt is formally valid and operationally meaningless — the organisation has not actually decided who approves high-value wires.

The override hierarchy is the authority product. It specifies *who is in the approver pool for what action at what tier*, *who escalates to whom*, *how long an approver seat can remain in one person's hands before rotation*, and *how the post-hoc review of emergency access actually runs*. Like the schemas and gates in the rest of this module, it is a governance-engineer artefact, maintained in a signed file, versioned, re-approved at each certification cycle.

Four properties of a good hierarchy:

1. **Scoped.** Each approver-role grant specifies the action class, the tier bound, and the time window. "finance-manager approves refunds ≤ €5,000 for billing-assist-01 for 90 days" is scoped. "Carol is the approver" is not.
2. **Non-collapsing.** The hierarchy cannot degrade to "one on-call person decides everything" in failure modes. Degradation paths are themselves specified — if the primary is unreachable, what rule governs the fallback?
3. **Rotated.** Membership of each role changes on a schedule. A seat held by one person indefinitely becomes a single point of social failure.
4. **Reviewable.** Every emergency-access invocation (break-glass, override on a locked-down tier) produces a signed record that goes to a human reviewer *not* in the chain that authorised the emergency.

This chapter lays out the hierarchy, the escalation rules, the rotation discipline, and the post-hoc review.

## The role catalogue

Five roles cover the approver surface for most fleets. More can exist; these are the minimum set to carry the module's primitives.

| Role | Authority class | Typical tier scope | Who holds it |
|---|---|---|---|
| **Agent owner (business)** | Approves routine within the agent's declared fence | tier-3 / tier-4, non-high-blast | Business-side product owner |
| **Agent operator (technical)** | Approves technical actions (e.g., restart, deploy, re-register) | tier-2 / tier-3 | Agent's engineering oncall |
| **Governance reviewer** | Second slot on dual-control for tier-1 / tier-2; post-firing review | tier-1 / tier-2 | Governance function or delegated analyst |
| **Risk owner / director** | Approves high-blast-radius actions (large spend, cross-regional, external communication to vulnerable populations) | tier-1 | Named executive per domain |
| **Emergency-access authority (break-glass)** | Approves override of standard gate when standard path cannot run | all tiers | Named small group; one of them + one other |

The catalogue is per-fleet; some organisations split the governance reviewer into "governance engineer on-call" vs. "governance analyst on-duty" (see [mod-305 chapter 1](../mod-305-agent-lifecycle-governance/01-lifecycle-as-governance-and-the-peer-boundary.md) for the boundary). The important property is that each role is distinct, each has a documented authority citation, and no single individual holds more than one role simultaneously for the same agent.

### Authority as a scoped grant, not a job title

An authority grant is a signed artefact:

```json
{
  "grant_id": "auth-2026-11-01-0017",
  "role": "finance-manager",
  "scope": {
    "agents": ["spiffe://corp.example.com/billing-assist-01"],
    "action_classes": ["refund", "external_communication"],
    "tier_ceiling": 2,
    "amount_ceiling_eur": 5000,
    "jurisdictions": ["EU"]
  },
  "holder": "finance-lead@example.com",
  "effective_at": "2026-11-01T00:00:00Z",
  "expires_at": "2027-01-31T23:59:59Z",
  "authorised_by": "director-finance@example.com",
  "authority_citation": "ops/approver-grants-v4#refund-lead",
  "signature": {"alg": "EdDSA", "kid": "grant-signer-2026-q4", "value": "…"}
}
```

Three design choices in this grant:

- **Expiration is mandatory.** A grant without an expiration date is a grant that no one will ever remove. 90 days is a sane ceiling for operational roles; shorter for emergency-access authority.
- **The grant is tied to specific agents.** A finance-manager grant that applies to *every* agent in the fleet is impossibly broad — most grants are agent-or-fleet-slice scoped.
- **The grant is signed by a higher authority.** The authority chain terminates at a named executive whose authority is grounded in corporate governance documentation. This is the lift that keeps the grant from being a hand-waved assertion.

Grants are stored in the same registry as agent identities (SCIM-adjacent), reviewed by the governance team at each quarter, and audited against actual approver activity (if a grant has not been exercised in 90 days, question whether it is still needed).

## Who approves what — the tier matrix

The decision surface a gate consults is a tier matrix. Exercise-04's gate specification references this table; the matrix is the fleet's one-page authority product.

| Tier | Action class | Approvers required | Pool | Modality requirement | Timeout (deny on elapse) |
|---|---|:---:|---|---|---|
| **1** | External communication | 2 | risk-owner + governance reviewer | cross-modal | 15 min |
| **1** | Spend > €5,000 or local equivalent | 2 | risk-owner (finance-director) + governance reviewer | cross-modal | 10 min |
| **1** | Destructive tool invocation | 2 | agent operator + governance reviewer | cross-modal | 5 min |
| **1** | Any action on a subject who elected Article 22 opt-out | 0 — forbidden, denied at policy layer | — | — | — |
| **2** | External communication | 2 | agent operator + agent owner | cross-modal optional | 10 min |
| **2** | Spend €200 < x ≤ €5,000 | 2 | finance-manager + agent owner | cross-modal | 30 min |
| **2** | Write to production datastore | 2 | agent operator + agent owner | cross-modal | 20 min |
| **3** | Spend €50 < x ≤ €200 | 1 | agent owner | n/a | 60 min |
| **3** | External communication | 1 | agent owner | n/a | 60 min |
| **4** | Anything inside declared fence | 0 — review gate only; advisory | — | — | n/a |

Five observations on this table.

- **Approvers required column defaults to 2 for tier-1 and tier-2.** Dual-control by default for high-blast actions is the baseline; single-approver happens only at tier-3 / tier-4 where blast radius is bounded and velocity matters.
- **Cross-modal is required for tier-1, optional for tier-2.** [Chapter 4](04-approval-gates-for-high-blast-radius-actions.md) is the justification.
- **The Article 22 opt-out is not an approver choice.** It is a policy-layer deny before the gate renders. This is the most important row in the table — no approver has authority to override an elected opt-out.
- **Timeouts are shorter for higher tiers.** Tier-1 actions are typically time-sensitive (e.g., stopping an in-flight transaction); a 30-minute wait is operationally unacceptable, and if the staffing cannot support it, the action should not be in production.
- **Tier 4 is advisory only.** No blocking. The receipt is a review record ([chapter 1](01-article-14-to-hitl-primitives.md)), not an approval.

This table is the fleet's one-page product, maintained in version control, reviewed every quarter, re-signed on every change.

## Escalation

An escalation is an approver's handoff upward — "I cannot decide this at my seat; route to a higher authority." Three escalation triggers:

1. **Approver uncertain.** The approver reads the action, is not confident the authority grant covers it. They escalate; the surface routes to the next level.
2. **Approver conflict of interest.** The approver is the beneficiary, counterparty, or owner of the action's subject. Escalation is mandatory; the approver cannot self-authorise.
3. **Approver unreachable.** The approver's seat has not responded within half the timeout; the surface routes to a defined backup.

The escalation chain for each role is documented in the authority grant:

```json
{
  "escalation_chain": [
    "finance-manager (primary)",
    "finance-director",
    "cfo (break-glass only)"
  ],
  "escalation_latency_budget_seconds": 300
}
```

An escalation is a receipt-emitting event — the original approver's decision is recorded as "escalated," the next approver's decision is linked to the escalation. At post-hoc review, the full chain is inspectable.

### Escalation vs. override

An escalation is upward routing of the *same* decision. The action is unchanged; the authority rendering the decision is higher. An override (per [chapter 1](01-article-14-to-hitl-primitives.md)) is the human rewriting the *action itself*. They are different and produce different receipts.

A common conflation at fleet-founding is that "the director will override the agent's proposal." This is actually two primitives — the director rewrites the action (override), and then the rewritten action re-enters the approval gate (which may or may not need the director again, depending on the tier matrix). [Chapter 4](04-approval-gates-for-high-blast-radius-actions.md) covers the override's re-gating requirement.

## Rotation

Approver seats rotate. Rotation is a governance control against three failure modes:

- **Social-pressure capture.** An approver who always sees requests from the same agent or the same team develops a tacit expectation and stops reading closely.
- **Single point of social failure.** One person always on-call for a critical seat is a resignation or burnout away from a gap.
- **Attestation drift.** A long-held seat accumulates informal exceptions the written policy does not reflect.

The rotation discipline:

- **Primary seats rotate on a quarterly cadence.** One quarter is long enough for competence, short enough that one person's view does not become the role's view.
- **Secondary (backup) seats rotate out of phase with primary.** Primary rotates in Q1; secondary rotates in Q3. Continuity is preserved.
- **Rotation is scheduled, not reactive.** The calendar of "who holds which seat when" is published for the next four quarters at minimum.
- **Rotation produces an attestation receipt.** The incoming holder signs an acknowledgement of the grant; the outgoing holder signs a handover note; the governance team countersigns.

### Rotation schedule example

```
                 Q1-2027     Q2-2027     Q3-2027     Q4-2027
finance-manager  Alice       Bob         Bob         Carol
  (primary)
finance-manager  Bob         Carol       Alice       Alice
  (secondary)

governance       Dan         Erin        Erin        Dan
  (primary)
governance       Erin        Fay         Dan         Fay
  (secondary)
```

The table is itself a signed artefact. Changes to it (someone leaves; someone changes team) require a signed amendment.

### Rotation for the break-glass seat

The emergency-access authority (break-glass) rotates on the same cadence but with a stricter rule: *every exercise* of break-glass triggers consideration of rotating the holder out, specifically to prevent break-glass from becoming the normal path for a particular person. [Chapter 6 of mod-305](../mod-305-agent-lifecycle-governance/06-credential-rotation-and-break-glass.md) covers the credential-side of break-glass; this chapter covers the authority-side.

## Emergency access — the break-glass path

The approval machinery is designed around the standard path. Occasionally the standard path cannot run — the primary approver is unreachable, the secondary is unreachable, the timeout cannot be met, a system outage prevents the surface from rendering. The break-glass path exists for these cases, and its existence is itself a governance control: declaring the break-glass path explicitly is how the organisation avoids ad-hoc shortcuts that are never reviewed.

### Break-glass invocation

A break-glass invocation requires:

- Two signatures: the break-glass holder + one other approver from a documented backup list.
- A citation of why the standard path failed (e.g., "primary approver unreachable for 20 minutes against a 15-minute timeout; incident INC-2026-12-01-0093").
- An action-specific scope — the break-glass authorises *this specific action*, not the class.
- An expiry — the break-glass receipt is single-use.

### Break-glass receipt

```json
{
  "receipt_id": "bg-2026-12-01-0017",
  "action": { ... as in an approval receipt ... },
  "standard_path_failure": {
    "reason_code": "primary_unreachable | surface_outage | regulatory_order | incident_in_progress",
    "narrative": "Primary approver unreachable from 10:14 to 10:38; wire deadline at 11:00.",
    "evidence_refs": ["pagerduty-alert-…", "incident-ticket-…"]
  },
  "break_glass_holder": {
    "id": "cfo@example.com",
    "role": "emergency-access-authority",
    "authentication_context": {"acr": "urn:aicg:platinum", "auth_time": 1769040400}
  },
  "co_signer": {
    "id": "general-counsel@example.com",
    "role": "legal-backup",
    "authentication_context": {"acr": "urn:aicg:gold", "auth_time": 1769040410}
  },
  "scope": "single_action",
  "expires_at": "2026-12-01T11:30:00Z",
  "post_hoc_review_due_by": "2026-12-02T18:00:00Z",
  "signature": {"alg": "EdDSA", "kid": "break-glass-signer-2026-q4", "value": "…"}
}
```

Three invariants of this receipt:

- The break-glass holder's assurance level is the highest tier in the catalogue (`urn:aicg:platinum` — WebAuthn attested device, recent `auth_time`).
- The co-signer is not in the standard approver chain. The co-signer is typically legal or a different executive — specifically to make break-glass a *different authority* than the standard one, not merely a higher-ranking one.
- The receipt specifies a post-hoc review deadline and the review is *mandatory*. Break-glass without a post-hoc review is a backdoor.

### When break-glass is forbidden

Two cases:

- **Article 22-opt-out subject.** No break-glass may authorise action against a subject who has elected the Article 22 opt-out. The legal position is categorical; no emergency is legally sufficient to override.
- **Decommissioned agent.** A decommissioned agent cannot be reanimated via break-glass. Decommission is terminal; the reanimation path is re-registration ([mod-305 chapter 7](../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md)).

These cases are enforced at the policy layer. The break-glass surface shows "break-glass unavailable for this action class" and routes the user to a different workflow.

## The post-hoc review of emergency access

Break-glass receipts land in a dedicated review queue. The review is:

- **Convened within 24 hours of the receipt** for operational break-glass.
- **Not conducted by anyone in the break-glass chain itself** — the reviewer is a third party.
- **Documented in a `post_hoc_review_report`** — see schema below.
- **Capable of amending policy.** If the review finds the standard path's failure mode is systemic (e.g., staffing is routinely inadequate for the timeout), the output is an amended tier matrix or staffing rotation, not just a retrospective comment.

### The post-hoc review report

```json
{
  "report_id": "phrr-2026-12-02-0003",
  "linked_break_glass_receipt": "bg-2026-12-01-0017",
  "convened_at": "2026-12-02T14:00:00Z",
  "panel": [
    {"id": "governance-director@example.com", "role": "governance-director"},
    {"id": "audit-head@example.com", "role": "internal-audit"}
  ],
  "findings": [
    {
      "category": "standard_path_root_cause",
      "finding": "Primary approver was on EU holiday 2026-12-01 without a declared backup; policy required one",
      "action": "amend_rotation_schedule_to_require_declared_backup_during_eu_holidays"
    },
    {
      "category": "break_glass_appropriateness",
      "finding": "Break-glass invocation was proportionate; wire deadline was real and documented",
      "action": "no_action_required"
    },
    {
      "category": "narrative_accuracy",
      "finding": "Evidence refs resolve correctly; PagerDuty alert matches stated time window",
      "action": "no_action_required"
    }
  ],
  "policy_amendments_recommended": [
    {"policy": "ops/approver-grants-v4", "change": "require_explicit_backup_during_holiday", "priority": "within_7d"}
  ],
  "article_73_consideration": "not_applicable_no_significant_harm",
  "signature": {"alg": "EdDSA", "kid": "post-hoc-review-signer-2026-q4", "value": "…"}
}
```

Three design choices in this report:

- **Findings are categorised.** Standard-path root cause (why did the normal path fail?), break-glass appropriateness (was the invocation warranted?), narrative accuracy (do the evidence refs check out?). Three categories, every break-glass review covers all three.
- **Actions are not just "note the event."** A review that produces no policy delta when systemic issues are visible is itself a finding. Reviewers push back.
- **Article 73 is explicitly considered.** EU AI Act Article 73 requires serious-incident reporting on a 15-day timeline. The review is where that determination is made; "not applicable" is a defensible answer only with reasoning.

## Recurring break-glass is a design failure

If the review queue sees the same break-glass holder exercising emergency access more than twice a quarter, the problem is the standard path. The reviewer's output in that case is a *standard-path redesign* — tightening timeouts, expanding the pool, revising the rotation schedule, re-tiering the action class — not a comment in the specific incident's report.

Treat break-glass count as an operational metric alongside the gate metrics from [chapter 4](04-approval-gates-for-high-blast-radius-actions.md). Low is good; zero is better; nonzero-and-flat is acceptable only with a known rationale.

## Role boundary — again

- **Governance engineer (this role)** owns the tier matrix, the authority-grant schema, the rotation schedule's structure, the break-glass receipt schema, the post-hoc review template.
- **Governance analyst (`ai-governance-analyst`, level 15)** maintains the grants, runs the rotation schedule, operates the review queue.
- **Executives (named in the hierarchy)** hold specific grants; they are the authorising principals, not the schema-designers.
- **Agentic AI engineer (peer, level 30)** wires the surface the approvers use; the UX of the approval queue is a product they build.

The canonical governance-analyst activity in this chapter is *running* the rotation schedule — tracking who held what, pulling the handover evidence, flagging grants that expired without renewal. The engineer's canonical activity is *redesigning* the schedule when the review of break-glass firings reveals systemic staffing or timeout issues.

## Anti-patterns

- **"The approver list is a DL (distribution list); whoever grabs the request first decides."** DLs are not authority grants. Grants are scoped, expired, signed artefacts bound to natural persons by identity.
- **"The director approves everything above €5,000."** Without expiration this is an open-ended grant. Without scoping to a specific agent or action class it is an unbounded authority. The grant schema exists to make this concrete and time-bounded.
- **"Break-glass is for emergencies; we don't need to review every one."** Every exercise of break-glass is reviewed. Not reviewing is how extraordinary access becomes ordinary access.
- **"We don't rotate — Alice knows the system best."** Rotation is a defence against Alice's cognitive capture by the system, not an expression of distrust in Alice. Rotation is universal.
- **"The post-hoc review is a formality — we sign and file."** A review that produces no policy delta when systemic causes are evident is a review that has failed. Reviewers push back; the review's signature is on a report with findings, not on a no-change rubber-stamp.
- **"Executives can hold multiple roles because they understand the whole thing."** Multiple role holders at one person undoes the separation-of-authority property. A CFO who is both finance-director and emergency-access-authority can authorise break-glass over their own routine approval — the structural check is broken.

## What this chapter does NOT cover

- **The incident-response lifecycle that kicks off when a confirmed deadman firing or a break-glass exercise is linked to a security event** — [mod-309](../mod-309-agent-incident-response).
- **The audit-stream schema the approval receipts, override records, break-glass receipts, and post-hoc review reports all contribute to** — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **The regulator-facing export of these receipts and reports, especially under EU AI Act Article 72 post-market monitoring** — [mod-311](../mod-311-regulatory-mapping-for-agents) where that module lands.

## Summary

- The override hierarchy is the authority product that makes the module's primitives actually operate. Without it, receipts are formally valid and operationally meaningless.
- Five roles cover the approver surface: agent owner, agent operator, governance reviewer, risk owner, emergency-access authority. Authority is a scoped, time-bounded, signed grant — not a job title.
- The tier matrix is the fleet's one-page authority product. It specifies who approves what action at what tier, with what modality, under what timeout. Article 22 opt-outs are not approver choices; they are policy-layer denies.
- Escalations route upward; overrides rewrite the action and re-enter the gate. They are different primitives.
- Rotation is universal: primary seats rotate quarterly; secondary seats rotate out of phase; break-glass holders rotate on every exercise.
- Break-glass is specified: two signatures, action-specific scope, expiry, mandatory post-hoc review. Article 22 opt-outs and decommissioned agents are forbidden break-glass targets.
- Post-hoc reviews categorise findings and often produce policy amendments. A review with zero policy delta on a systemic failure is a review that has failed.

You have finished the chapter sequence of this module. The six exercises each produce an artefact whose shape is specified in one chapter; together they compose into the HITL slice of [project-302](../../projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/) and [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/).
