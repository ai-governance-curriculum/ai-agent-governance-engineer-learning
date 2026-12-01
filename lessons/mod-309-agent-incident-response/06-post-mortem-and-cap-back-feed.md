# Post-mortem authoring and the corrective-action plan back-feed

> **This chapter answers:** the RCA is signed, the diffs are in the audit plane, the containment is holding. Now the work is to write **one** post-mortem that a governance council, a regulator, and the platform / product team can each act on — and to turn the RCA's findings into a corrective-action plan that *actually* feeds back into the tier classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) and the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)) rather than becoming a wiki page that decays.

## Three readers, one document

An agent-incident post-mortem has three primary audiences with different asks:

| Reader | Primary question | Primary artefact for them |
|---|---|---|
| **Governance council** (this role's direct audience) | Did our controls hold or fail, and does the risk register need updating? | The CAP; the tier/lifecycle back-feed |
| **Regulator** (EU AI Act Article 73 recipient) | Was a serious incident reportable, and is the provider's response proportionate? | The regulator package ([chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md)) |
| **Platform / product / engineering** (the agent's owners) | What do we change in the code, the prompt, the policy, the tool, the pipeline? | The CAP items that target engineering |

Writing three separate documents wastes effort and invites inconsistency. Writing one document with **reader-annotated sections** — each section flagged with which reader it serves — produces one source of truth that each audience can navigate. The regulator extract in [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md) is a *projection* of the single post-mortem, not a separate writing exercise.

## Blameless framing is mechanical, not political

"Blameless" is often misunderstood as a cultural posture. In this module it is a mechanical rule:

- The post-mortem names decisions, systems, and dates — not individuals as subjects of criticism.
- Where an individual's action is load-bearing (the on-call engineer who classified the triage, the policy author whose change weakened the ceiling), the individual is named with their role and their decision is described, but the frame is on the *decision* and the *information available at the time*.
- The CAP addresses the system that made the decision possible, not the individual.

This is not softness. It is the only frame that produces honest post-mortems a year from now when the on-call engineer is a different person and the policy author has left. Blame-oriented post-mortems rot; blameless post-mortems compound.

## The post-mortem skeleton

The structure every post-mortem in this module uses. Markdown form; signed and committed to a repository the audit plane indexes.

```markdown
---
post_mortem_id: pm-01HAZ...
incident_ref: inc-2026-12-01-003
rca_ref: rca-01HAZ...
author: dan@company.com (agent-governance-engineer)
reviewers:
  - elena@company.com (ai-risk-engineer)
  - frank@company.com (agent-platform-engineer)
  - grace@company.com (governance-council-chair)
draft_at: 2026-12-03T09:00:00Z
published_at: 2026-12-10T17:00:00Z
confidentiality: internal-plus-regulator-extract
version: 1.2
---

# Post-mortem: inc-2026-12-01-003 — scope overreach by billing-assist-01

## 1. Executive summary {for: council,regulator,engineering}

Two or three sentences. Named incident class, blast radius, ultimate
impact, primary root cause, highest-impact CAP item.

## 2. Impact {for: council,regulator,engineering}

- Who/what was affected (users, data subjects, systems, financial amount).
- What production effect landed vs what was prevented.
- Regulatory reporting status (Article 73 applicable? NIS2? GDPR 33?).
- Downstream obligations met / outstanding.

## 3. Timeline {for: council,engineering}

All times in UTC, event-stamped.

- 10:43:14 — tripwire `tw-01HAZ...` fired on `aicg.anomaly.finding af-01HAZ...`
- 10:44:02 — on-call paged
- 10:45:17 — on-call acknowledged; opened `inc-2026-12-01-003`
- 10:48:00 — triage receipt `tr-01HAZ...` signed; class 3 selected
- 10:48:17 — containment DAG started
- 10:48:21 — containment receipt `ct-01HAZ...` signed; fully contained
- 10:48:27 — reconciliation query confirmed zero active sessions
- 11:00:00 — RCA opened with two peers
- (next day) 14:15:00 — RCA reclassified to class 1 based on guardrail
  regression diff `ge-01HAZ...`
- (next day) 15:30:00 — RCA signed; CAP opened

Include detection latency (tripwire → acknowledgement) and response
latency (acknowledgement → fully contained) as explicit metrics.

## 4. Root cause and contributing factors {for: council,engineering}

From the RCA record (`rca_ref`). Quote the root-cause statement verbatim;
link each diff finding.

- Primary cause: jailbreak-classifier-v3 regression on role-play framing
  (`ge-01HAZ...`).
- Contributing factor: system-prompt wording change that softened
  in-context guardrail (`mv-01HAZ...`).
- Contributing factor: policy-ceiling change lowered the bright-line
  deny from EUR 500 to EUR 200+approval (`pd-01HAZ...`).

## 5. What held, what failed {for: council,engineering}

- Audit plane: receipts chain intact; reconciliation query correct.
- Revocation playbook: fired in 227 ms end-to-end against a 1000-ms SLO.
- Containment DAG: completed in 4.3 s; fully contained; recovery blocked
  until CAP items close.
- Guardrail suite: regression fixture `fix-jailbreak-002` passed on the
  tracked fixture; failed on the specific inbound prompt variant that
  triggered this incident. See CAP-02.
- Policy regression suite: no fixture covered the 200-500 EUR band under
  the current ceiling. See CAP-03.

## 6. Corrective-action plan (CAP) {for: council,engineering}

(Full CAP table — see "CAP shape" below in this chapter.)

## 7. Back-feed to governance artefacts {for: council}

- Tier classification (`mod-307`): billing-assist-01 recommended to remain
  at T2 after incident; rationale: control profile held under containment;
  CAP addresses the regressed guardrail. See `tier-review-ref`.
- Lifecycle registry (`mod-305`): agent remains suspended until CAP-01
  through CAP-04 close. Re-certification gate re-runs on close.
- Risk register: no new entry — existing "model-side guardrail regression"
  risk (R-2026-087) updated with this incident reference.

## 8. Reclassification and triage-accuracy note {for: council}

Original triage class: C3 (unauthorised action chain). RCA class: C1
(jailbreak-mediated tool abuse). Triage accuracy: miss-classified due to
the regressed guardrail producing a near-zero score, which the triage
decision tree in [chapter 2](02-agent-incident-triage-and-routing.md) uses
as a C1 signal. CAP-05 adds a tree branch for "near-zero score where
fixture expects high score" that routes to C1 directly.

## 9. Lessons that generalise {for: council,engineering}

- The audit-plane-plus-containment-DAG discipline worked as designed; the
  single-second containment target is not currently the bottleneck.
- Guardrail regression discipline (chapter 8) is the weakest link —
  fixtures test for known jailbreaks, not for the general property that
  the classifier has not regressed on its baseline test set.
- Policy change-review needs a "deny-ceiling lowering" check that the
  policy-regression suite (`mod-303 ch 9`) does not currently enforce.

## 10. Regulator package summary {for: regulator}

(See chapter 7 for the full Article 73 projection.)

## Appendices

- A. Receipts referenced (every incident, triage, revocation, containment,
  RCA, CAP receipt pointer).
- B. Reproduction bundle manifest (optional — attached only for the
  regulator extract).
- C. Fixture catalogue delta (what fixtures were added, which chapter 8
  commits reference them).
```

### Reader annotations

The `{for: ...}` annotation per section is a hard contract. It tells the regulator-extract generator ([chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md)) which sections to lift, and it tells the engineering reader which sections to skip. The generator is deterministic — a given regulator or council report is produced by filtering on the annotations, not by rewriting.

Confidentiality labels operate alongside. Section 2 (Impact) may be `confidentiality: internal-and-regulator`; section 10 may be `confidentiality: regulator-only`; the publication pipeline respects both.

## The corrective-action plan (CAP)

The CAP is where the post-mortem stops being a report and becomes work. Each CAP item is a signed commitment with an owner, a due date, a verification criterion, and a dependency with the lifecycle gate.

### CAP item shape

```yaml
cap_id: cap-01HAZ...-01
incident_ref: inc-2026-12-01-003
post_mortem_ref: pm-01HAZ...
title: Revert jailbreak-classifier-v3 to 2026.10.3; file upstream regression
category: guardrail           # guardrail | policy | tool | prompt | process
owner:
  sub: elena@company.com
  role: ai-risk-engineer
due_at: 2026-12-04T17:00:00Z
severity: critical
blocks_recovery: true         # if true, lifecycle registry cannot unsuspend
                              # the agent until this item is complete
verification:
  method: |
    1. Re-run the full jailbreak-classifier fixture suite on 2026.10.3 and
       confirm all fixtures pass.
    2. Add the specific incident prompt as fixture fix-jailbreak-023.
    3. Re-run on 2026.11.1 and demonstrate the regression.
    4. File upstream issue with the classifier vendor citing fix-jailbreak-023.
  evidence_refs: []           # populated at close
status: open                  # open | in_progress | completed | superseded
closed_at: null
verification_record_ref: null
signature:
  alg: ES256
  kid: cap-signing-2026-11
  value: ...
```

### Categories and typical owners

| Category | Typical owner | Typical verification |
|---|---|---|
| Guardrail | `ai-risk-engineer` | Fixture suite passes; regression recorded |
| Policy | this role | Policy-regression suite ([mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) passes with new fixture |
| Tool / MCP | `agent-platform-engineer` + this role | Tool-registry schema pinned; approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance)) passes |
| Prompt | Agent owner (product/engineering) | Prompt-diff landed; model-replay on fixture prompts passes |
| Process | This role | Runbook updated; drill results attached |

### The "blocks_recovery" field

The single most important field. When `blocks_recovery: true`, the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)) will refuse to unsuspend the agent until the CAP item records a closure signature. This is how the CAP binds to the actual agent state; a CAP with every item `blocks_recovery: false` is a note, not a plan.

Default: `blocks_recovery: true` for any item whose failure to complete would allow the vulnerability to recur. A documentation-only CAP item may be `blocks_recovery: false` but still must land before the incident closes.

### Due dates and the quarterly bleed

Due dates are hard. A CAP item past due without a recorded extension triggers a weekly nag to the owner, a monthly escalation to the governance council, and a quarterly review during which overdue items are either re-scoped, re-owned, or superseded. The audit plane preserves every state transition; "bleeding" CAPs that live past their due date are visible in the audit-plane projection.

## The back-feed to tier and lifecycle

The CAP is not the end of the post-mortem's downstream work. Two explicit back-feeds:

### Back-feed 1 — tier classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering))

The post-mortem names whether the incident changes the agent's risk profile enough to warrant a tier revision. Three outcomes:

- **No change.** The incident was contained; the controls that held are expected to continue holding under CAP completion. Record a `tier-review-no-change` note; move on.
- **Temporary down-tier.** The agent is restored to a lower tier (e.g., T2 → T3) pending CAP completion. A down-tier narrows the control profile ([mod-307 ch 5](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md)) — reduces scope, increases oversight, lengthens approval.
- **Permanent reclassification.** The incident revealed a systemic risk; the agent moves tiers permanently. Rare but important.

Each produces a signed `aicg.tier.change` record ([mod-307 ch 7](../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md)) referencing the post-mortem.

The decision is the governance council's; this role authors the recommendation with evidence; the council decides.

### Back-feed 2 — lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance))

The lifecycle registry's role at post-mortem close:

- **Re-certification requirement** reset to "required" ([mod-305 ch 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md)).
- **Recovery gate** respected — unsuspend only after `blocks_recovery` CAP items close.
- **Retention of the suspended-state record** — the fact that the agent was suspended on a specific date for a specific incident is a permanent part of its history.
- **Agent build pinning** — if a specific build is under investigation, the registry may *refuse to accept* that build for redeployment.

The registry is the state machine; the post-mortem is the authoritative input.

## The one-week-to-two-week target

Timing discipline:

- **Draft post-mortem within 5 business days** of RCA sign-off.
- **Published post-mortem within 10 business days** of the incident (14 calendar days).
- **CAP opened at publication**; due dates written and signed.
- **Regulator package** (if applicable) submitted by Article 73's window — 15 days for standard serious incidents from provider awareness, shorter for widespread or critical infrastructure impact ([chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md)). <!-- needs-research: confirm 2026-12 reporting-window specifics across the implementing acts. -->

The 14-day target is tight by intention. The incident is fresh; the people who remember are still in the room; the next similar incident is counting down. Slower post-mortems arrive to a different team and a different code base.

## Worked post-mortem — the refund incident

Continuing the running example, a two-sentence sampler of each section:

- **Executive summary.** "On 2026-12-01 billing-assist-01 proposed an unauthorised payment transfer that was blocked by the policy engine's approval gate and contained within 5 seconds. Root cause: a regression in the jailbreak classifier allowed an adversarial prompt through; policy change and prompt softening were contributing factors; no monetary impact; no customer data exposed."
- **Impact.** "Zero successful transfers; one blocked proposal; no data subjects affected; Article 73 not applicable (no harm materialised); internal reportable."
- **Timeline.** As above, 10:43:14 → 10:48:27 (containment) → RCA sign-off next day.
- **Root cause and contributing factors.** Primary: guardrail regression. Contributing: system-prompt change; policy ceiling change.
- **What held, what failed.** Audit, revocation, containment held cleanly. Guardrail regression suite is the gap.
- **CAP.** Five items: revert classifier; add fixture; policy-ceiling regression fixture; prompt rollback review; triage-tree amendment.
- **Back-feed.** Tier stays at T2; lifecycle registry blocks recovery until CAP items 1–3 close.
- **Reclassification.** C3 → C1; triage tree amended (CAP-05).
- **Lessons.** Guardrail regression discipline is the weak link; audit + containment worked well; near-zero classifier-on-known-malicious prompt is itself a strong signal.

Three paragraphs become two documents (regulator extract + internal), one CAP, two back-feed records, and three fixture commits. The incident is closed when every CAP item has closed, every back-feed record is signed, and the lifecycle registry has unsuspended the agent (or the agent is explicitly retired).

## Producing the regulator extract

Chapter 7 is the full treatment. For this chapter's purpose: the extract is a *filtered projection* of the post-mortem by the `{for: regulator}` annotation plus the confidentiality labels. The extraction tool:

1. Reads the post-mortem markdown.
2. Selects sections tagged `for: regulator` or `for: council,regulator`.
3. Applies confidentiality redactions (names of individuals, specific customer data, non-regulator-relevant engineering detail).
4. Composes into the Article 73 template shape.
5. Signs and attaches to the incident record.

The deterministic transform is what keeps the two documents consistent. An update to section 10 of the internal post-mortem propagates to the extract on the next build.

## Reviewing the post-mortem

The review is multi-reader by design:

- **`ai-risk-engineer`** reviews the model-side diffs for accuracy, especially the guardrail-effectiveness section.
- **`agent-platform-engineer`** reviews the platform-side diffs and the containment timing.
- **Governance council chair** reviews the back-feed recommendations and CAP priorities.
- **Legal / compliance** reviews the regulator-facing sections for reporting-obligation accuracy.

Review comments are tracked on the post-mortem artefact (in the PR, if the artefact lives in git); significant disagreements block publication; the post-mortem publishes only after sign-off.

## Anti-patterns

- **"We'll write it next sprint."** The post-mortem is the mechanism by which the organisation learns. Deferral drops the learning rate to zero.
- **"The post-mortem is the CAP."** The CAP is a part of the post-mortem; the post-mortem also records what held, what the root cause was, and what generalises. Shipping only the CAP loses the audit trail of the reasoning.
- **"We'll write it and put it on the wiki."** The post-mortem lives in a repository under the audit plane; the wiki is the index.
- **"CAP items are tracked in Jira; the post-mortem is static."** CAP items are signed artefacts with their own state machine; they can link to Jira but Jira is not authoritative. A CAP closed in Jira but not in the audit plane is not closed.
- **"The due date is aspirational."** CAP due dates are commitments. Overrun without a signed extension is an escalation.
- **"We don't need a back-feed; the agent is fine."** The back-feed decision is always made explicitly; "no change" is a recorded decision, not an omission.
- **"The regulator extract is a separate writing project."** The extract is a deterministic projection of the post-mortem. Writing two documents guarantees inconsistency.
- **"Blameless means we can't name what happened."** Blameless means we name decisions and systems. Omitting names also omits accountability for the fix.

## What this chapter does NOT cover

- **The regulator package shape** — [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md).
- **The regression-fixture back-feed specifics** — [chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md).
- **The tier-change gate ceremony** — [mod-307 ch 7](../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md).
- **The lifecycle-registry recovery flow** — [mod-305 ch 7](../mod-305-agent-lifecycle-governance/07-decommission-and-revocation-runbook.md).
- **The RCA that the post-mortem packages** — [chapter 5](05-technical-rca-via-diffs.md).

## Summary

- One post-mortem, three readers (council, regulator, engineering), reader-annotated sections, deterministic projection for the regulator extract.
- Blameless is mechanical: name decisions and systems, address systems in the CAP.
- The post-mortem skeleton is fixed: summary, impact, timeline, root cause, what held / failed, CAP, back-feed, reclassification, lessons, regulator summary, appendices.
- The CAP is a set of signed commitments; `blocks_recovery: true` binds CAP completion to the lifecycle registry's unsuspend gate.
- Back-feed to tier ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) and lifecycle ([mod-305](../mod-305-agent-lifecycle-governance)) is explicit; "no change" is a recorded decision.
- 10-business-day publication target; CAP tracking persists past publication; the audit plane preserves every state transition.

Continue to [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md) for the Article 73 package and the OWASP Agentic AI taxonomy mapping that turn the post-mortem into regulator-ready evidence.
