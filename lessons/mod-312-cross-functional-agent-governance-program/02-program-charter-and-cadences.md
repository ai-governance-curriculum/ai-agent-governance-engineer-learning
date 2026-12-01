# The programme charter and the six operating cadences

> **This chapter answers:** what does the programme charter actually say, who are the stakeholders and what are each of their accountabilities (a six-function RACI covering product / agent-platform / ML / security / governance / legal), and how is each of the six operating cadences — intake, certification gate, registry maintenance, tier review, incident review, release-assurance handoff — specified in a way that a CI gate can enforce and a new team member can onboard into?

## The charter — the contract the programme is operated against

The charter is the first block of the programme record from [chapter 1](01-scope-and-the-program-record.md) and the first artefact any new team-member reads. Its job is to answer six questions:

1. **What is this programme for?** The purpose, in one sentence, stated in operational terms.
2. **What agents / fleets / products are in scope?** With explicit `out_of_scope` so neighbouring functions know where this programme's writ ends.
3. **Who runs it?** The programme owner, a named individual in a named role.
4. **Who else is accountable, consulted, or informed?** The six-function RACI.
5. **What does "operating correctly" mean?** The named cadences and their next-fire dates.
6. **What fires an out-of-cycle review?** The explicit trigger set.

A charter that is longer than two pages is a charter nobody reads. A charter shorter than one page is a charter that leaves gaps where the RACI should be. The goal is one or two pages of durable prose + a RACI table + a trigger list — the operational equivalent of a team-contract.

### Template

```yaml
charter:
  program_purpose: |
    Operate the agent-governance control plane for the Billing Assist
    agent fleet to the standard required for EU AI Act Articles 14 / 15
    and Colorado SB 24-205 consequential-decision deployments, and
    hand regulator-adjacent evidence to counsel on request.
  program_owner:
    role: ai-agent-governance-engineer
    name: <engineer-name>
    escalation_manager: <engineering-manager-name>
    escalation_vp: <vp-name>
  scope:
    in_scope:
      - "Agents in the billing-assist product line (eu, us-colorado, us-non-colorado)."
      - "Tools and MCP servers reached by these agents."
      - "Vendor-attestation state consumed by these agents."
      - "Incidents whose agent-id resolves to this fleet."
    out_of_scope:
      - "Non-agent LLM features in other product lines (see llm-application-developer)."
      - "Model-risk engineering (see ai-risk-engineer)."
      - "Counsel's legal determinations and DPO sign-off (see mod-311)."
      - "Platform implementation (see agent-platform-engineer)."
  success_criteria:
    - "All six cadences fire within grace window for six consecutive refreshes."
    - "Council-item mean-time-to-decision below 30 days."
    - "Agent cards all refreshed within 90 days."
    - "Zero silent cadence drifts in the governance repository CI log."
  trigger_set:                                  # out-of-cycle refresh triggers
    - "Any serious incident whose RCA changes the policy contract or tier record."
    - "Any regulatory-crosswalk cell state change (covered → partial, partial → gap)."
    - "Any vendor renewal that changes a vendor-attestation tier."
    - "Any platform change that alters an enforcement-surface guarantee."
    - "Any role turnover on the programme-owner line."
    - "Any council decision whose implementation requires a cadence change."
```

The template is deliberately short. The RACI (next section) carries the organisational detail; the trigger set carries the exception discipline.

## The six-function RACI

The programme sits across six functions. Each function is a distinct organisational muscle; conflating any two produces silent drift. A RACI (Responsible / Accountable / Consulted / Informed) at the function level is the instrument that keeps all six in-lane.

The six functions — and why each needs to be in the RACI:

- **Product** — owns the customer-facing agent and the business outcomes it is deployed for. Must be consulted on any decision that changes agent capability or latency and informed of every tier and incident decision.
- **Agent-platform engineering** — owns the enforcement platform (OAuth AS, PDP, MCP registry, audit pipeline, SSF / CAEP, observability). Must be responsible for every surface the programme requires; must be consulted on any cadence change that depends on platform instrumentation.
- **ML / modelling** — owns the model being embedded in the agent, the fine-tunes, the evaluation methodology at the model layer (feeds `ai-risk-engineer` output). Must be consulted on any decision that depends on model behaviour and informed of every certification-gate outcome.
- **Security** (SecOps / DFIR / CISO) — owns incident containment, credential forensics, detection engineering. Must be responsible for the incident surface (feeds mod-309); must be consulted on any tier decision that changes the attack surface.
- **Governance** (this role + `ai-governance-analyst`) — responsible and accountable for the programme itself; responsible for the programme record.
- **Legal / privacy counsel / DPO / compliance** — owns the legal determinations, the compliance opinions, the regulator filings, the DPIA sign-off. Must be consulted on every tier escalation, every new data domain, every regulator-adjacent decision; must be accountable for legal-determination rows in the regulatory crosswalk ([mod-311](../mod-311-regulatory-mapping-for-agents)).

### Template RACI — one row per load-bearing activity

| Activity | Product | Platform | ML | Security | Governance | Legal |
|----------|---------|----------|----|----------|------------|-------|
| Agent intake acceptance | C | C | C | C | **R, A** | C |
| Certification-gate decision | C | R | R | R | **R, A** | C |
| Tier escalation (council item) | C | C | C | C | **R (prepare)** | **A (classification)** |
| Decision — tier change | **A (sponsor)** | C | C | C | **R (record)** | **A (legal sufficiency)** |
| Registry maintenance reconciliation | I | C | I | I | **R, A** | I |
| Serious-incident projection to regulator | I | C | C | **R (containment)** | **R (packaging)** | **A (filing)** |
| Release-assurance handoff | **A (sponsor)** | C | C | I | **R, A** | I |
| Vendor onboarding (new MCP server) | C | **R** | C | **R** | **R, A** | C |
| Vendor renewal attestation refresh | I | C | I | C | **R, A** | C |
| Decommission | **A (sponsor)** | **R (platform tearddown)** | I | **R (credential revocation)** | **R (bundle + inventory close)** | I |
| Model-card publication | **C (customer-facing)** | C | **R (model layer)** | C | **R, A (agent slice)** | **C (legal review)** |
| Programme-record refresh | I | C | I | I | **R, A** | I |
| Council briefing | **C (sponsor presence)** | C | C | C | **R (prepare + run)** | **C (attend high-risk items)** |

Two notes on this RACI:

- **Where two cells hold "R, A" in the same row, the activity has two accountable owners by design** — e.g., the decision-log entry for a tier change carries accountability on both the sponsoring product owner (business decision) and counsel (legal sufficiency). A row with multiple As is a row that explicitly requires joint sign-off.
- **The engineer is "R, A" on the programme itself** but is only "C" on business decisions (tier escalation sponsor, release sponsor). This is the instrument that keeps the engineer from freelancing on product strategy or legal opinion.

### The RACI is a living document

Role changes, organisational re-shuffles, and acquired teams all change the RACI. The charter stores a version date on each RACI cell; a RACI older than 180 days without a review is flagged on the governance dashboard. A RACI that silently ages becomes a programme whose next escalation goes to the wrong person.

## The six operating cadences — detail per cadence

Each cadence has the same six-field specification: what fires it, who runs it, what it consumes, what it produces, what the grace window is, and where the CI gate enforces it. The template:

```yaml
cadence:
  name: <cadence-name>
  purpose: |
    One-sentence statement of what this cadence delivers.
  frequency: <weekly | bi-weekly | monthly | quarterly | per_release | on_trigger>
  fire_rule: |
    When this cadence fires. Combination of calendar + trigger set.
  grace_window: <ISO-8601 duration>
  owner_role: <role>
  owner_name: <person>
  participants:
    - role: <role>
      participation: <responsible | accountable | consulted | informed>
  input_artefacts:                  # what this cadence consumes from upstream
    - type: <artefact-type>
      source_module: <mod-xxx>
      source_field: <path>
  output_artefacts:                 # what this cadence produces
    - type: <artefact-type>
      destination: <where-it-lands>
      signed_by: <role>
  ci_gate:
    overdue_rule: |
      Build fails if this cadence's last_fire is older than
      (frequency + grace_window).
    missing_artefact_rule: |
      Build fails if a scheduled fire produced no signed output.
```

### Cadence 1 — Intake

```yaml
cadence:
  name: intake
  purpose: |
    Admit new agents, new tools, new MCP servers, new data sources into
    the registered state so that nothing reaches the platform without a
    registered intake record.
  frequency: weekly
  fire_rule: |
    Fires every Monday 10:00 local, plus on an intake-request trigger
    when the backlog exceeds 10 open items.
  grace_window: P3D                               # three-day grace
  owner_role: ai-governance-analyst               # delegated operational owner
  participants:
    - { role: ai-agent-governance-engineer, participation: accountable }
    - { role: agentic-ai-engineer, participation: consulted }
    - { role: ai-risk-engineer, participation: consulted }
    - { role: agent-platform-engineer, participation: consulted }
  input_artefacts:
    - type: intake-form
      source_module: mod-305:02-agent-registration-intake-iso-42005-shape
      source_field: iso42005_intake_schema
  output_artefacts:
    - type: registered-intake-record
      destination: lifecycle-registry
      signed_by: ai-governance-analyst
    - type: exception-package
      destination: ai-agent-governance-engineer
      signed_by: ai-governance-analyst
      when: form-fails-schema-or-raises-policy-question
  ci_gate:
    overdue_rule: "intake cadence overdue > 10 days fails build."
    missing_artefact_rule: "no signed registered-intake-record for any Monday fails build."
```

The intake cadence is where the governance-analyst handoff ([chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md)) does most of its work. The engineer's accountability is schema-level and exception-level; the analyst's responsibility is operational.

### Cadence 2 — Certification gate

```yaml
cadence:
  name: certification_gate
  purpose: |
    Evaluate every candidate agent against the certification bundle defined
    in mod-305 ch 3 before it is production-ready; sign the pass / fail /
    conditional-pass decision.
  frequency: bi-weekly
  fire_rule: |
    Every other Thursday 14:00 local. Out-of-cycle fire on serious-incident
    certificate-impacting findings.
  grace_window: P7D
  owner_role: ai-agent-governance-engineer
  participants:
    - { role: ai-risk-engineer, participation: responsible }       # evaluation evidence
    - { role: ai-evaluation-engineer, participation: responsible } # release-assurance evidence (when applicable)
    - { role: agentic-ai-engineer, participation: consulted }
    - { role: agent-platform-engineer, participation: consulted }
    - { role: ai-governance-analyst, participation: informed }
  input_artefacts:
    - type: certification-bundle
      source_module: mod-305:03-certification-and-attestation-gate
    - type: safety-eval-report
      source_module: ai-risk-engineer deliverable
    - type: tier-record
      source_module: mod-307
  output_artefacts:
    - type: certification-decision
      destination: lifecycle-registry
      signed_by: ai-agent-governance-engineer
    - type: remediation-ticket
      destination: engineering-backlog
      when: pass-conditional-or-fail
  ci_gate:
    overdue_rule: "No bi-weekly fire completed for 21 days fails build."
    missing_artefact_rule: "A production-readiness checklist without a matching certification decision fails build."
```

The certification cadence is the primary load-bearing gate before production. It is also the cadence most prone to slip under release pressure; the three-week ceiling on `overdue_rule` is tight on purpose.

### Cadence 3 — Registry maintenance reconciliation

```yaml
cadence:
  name: registry_maintenance_reconciliation
  purpose: |
    Reconcile the lifecycle registry against the actual platform state —
    OAuth clients, SCIM-provisioned downstream identities, MCP registry
    entries, SPIFFE SVIDs in circulation — surface orphans and stale state.
  frequency: weekly
  fire_rule: |
    Every Friday 09:00. Automated reconciliation report lands in the
    governance channel; analyst walks the exceptions.
  grace_window: P3D
  owner_role: ai-governance-analyst
  participants:
    - { role: ai-agent-governance-engineer, participation: accountable }
    - { role: agent-platform-engineer, participation: consulted }
  input_artefacts:
    - type: lifecycle-registry-export
      source_module: mod-305
    - type: oauth-client-inventory
      source_module: mod-302
    - type: mcp-registry-inventory
      source_module: mod-304
    - type: scim-downstream-state
      source_module: mod-305:05-scim-2-0-provisioning-for-agent-identities
  output_artefacts:
    - type: reconciliation-receipt
      destination: governance-repo
      signed_by: ai-governance-analyst
    - type: drift-ticket
      destination: engineering-backlog
      when: orphan-identity-or-stale-attestation-found
  ci_gate:
    overdue_rule: "No Friday reconciliation for 10 days fails build."
    missing_artefact_rule: "A drift flagged without a matching ticket fails build."
```

This cadence addresses the single most common audit finding — orphan identities — by making reconciliation a scheduled motion rather than an on-audit scramble. The OWASP Non-Human Identities Top 10's `NHI1 Improper Offboarding` is the failure mode this cadence exists to prevent.

### Cadence 4 — Tier review

```yaml
cadence:
  name: tier_review
  purpose: |
    Walk the tier record from mod-307 for every live agent; surface any
    change (capability expansion, blast-radius expansion, new data domain,
    jurisdiction expansion) that argues for a tier up or tier down; package
    any proposed change as a council decision item.
  frequency: quarterly
  fire_rule: |
    First week of each calendar quarter + on-trigger (new capability
    granted, blast-radius expansion, jurisdiction expansion).
  grace_window: P14D
  owner_role: ai-agent-governance-engineer
  participants:
    - { role: ai-risk-engineer, participation: consulted }
    - { role: agentic-ai-engineer, participation: consulted }
    - { role: product, participation: consulted }
    - { role: ai-evaluation-engineer, participation: informed }
  input_artefacts:
    - type: tier-record
      source_module: mod-307
    - type: incident-history
      source_module: mod-309
    - type: capability-change-log
      source_module: agentic-ai-engineer-manifest
  output_artefacts:
    - type: tier-review-report
      destination: governance-repo
      signed_by: ai-agent-governance-engineer
    - type: council-decision-item
      destination: council-queue
      when: tier-change-proposed
  ci_gate:
    overdue_rule: "Tier review not completed within 7 days of quarter-start fails build."
    missing_artefact_rule: "Tier change on any agent without a council decision item fails build."
```

### Cadence 5 — Incident review

```yaml
cadence:
  name: incident_review
  purpose: |
    Walk every open and recently-closed agent incident from mod-309; route
    any serious-incident projection to counsel for Article 73 filing;
    confirm regression fixtures are back-fed into the policy regression
    suite from mod-303 and the MCP-fixture suite from mod-304.
  frequency: weekly_plus_on_trigger
  fire_rule: |
    Every Wednesday 15:00 + immediate on any serious-incident classification.
  grace_window: P3D
  owner_role: ai-agent-governance-engineer
  participants:
    - { role: security-secops, participation: responsible }       # containment + forensics
    - { role: ai-risk-engineer, participation: consulted }        # harm-model impact
    - { role: legal, participation: accountable }                 # filing determination
    - { role: product, participation: informed }
    - { role: ai-evaluation-engineer, participation: consulted }  # regression back-feed
  input_artefacts:
    - type: incident-record
      source_module: mod-309
    - type: action-receipt-stream
      source_module: mod-308
    - type: regression-fixture
      source_module: mod-309:08-regression-fixture-back-feed-to-policy-and-mcp-suites
  output_artefacts:
    - type: incident-review-record
      destination: governance-repo
      signed_by: ai-agent-governance-engineer
    - type: regulator-package-projection
      destination: counsel-queue
      when: serious-incident-classified
      signed_by: ai-agent-governance-engineer
    - type: fixture-back-feed-pr
      destination: policy-regression-suite + mcp-fixture-suite
      when: rca-produces-fixture
  ci_gate:
    overdue_rule: "Weekly review not completed within 10 days fails build."
    missing_artefact_rule: "Serious-incident classification without a matching regulator-package projection fails build."
```

### Cadence 6 — Release-assurance handoff

```yaml
cadence:
  name: release_assurance_handoff
  purpose: |
    Produce the evidence contract the ai-evaluation-engineer consumes
    for each release of each agent, and sign the acceptance of their
    release-assurance bundle.
  frequency: per_release
  fire_rule: |
    T-14 days before release: hand over evidence contract.
    T-3 days before release: consume release-assurance bundle, sign acceptance.
  grace_window: P1D                               # tight — release-blocking if slipped
  owner_role: ai-agent-governance-engineer
  participants:
    - { role: ai-evaluation-engineer, participation: responsible }
    - { role: agentic-ai-engineer, participation: consulted }
    - { role: product, participation: informed }
  input_artefacts:
    - type: regulatory-crosswalk
      source_module: mod-311
    - type: tier-record
      source_module: mod-307
    - type: certification-decision
      source_module: mod-305
  output_artefacts:
    - type: release-assurance-evidence-contract
      destination: ai-evaluation-engineer
      signed_by: ai-agent-governance-engineer
    - type: release-acceptance-signature
      destination: release-manifest
      signed_by: ai-agent-governance-engineer
      when: evaluation-engineer-bundle-accepted
  ci_gate:
    overdue_rule: "Release without a signed release-acceptance blocks deploy."
    missing_artefact_rule: "An accepted release-assurance bundle without a matching crosswalk refresh fails build."
```

This is the cadence most tightly coupled to release pressure. The grace window is deliberately short — one day — because a release that ships without a signed acceptance either shipped under a counsel-approved exception (recorded in the decision log) or shipped out of the programme.

### The seventh — Council briefing

```yaml
cadence:
  name: council_briefing
  purpose: |
    Convene the AI governance council to decide on open council items;
    deliver a pre-read deck and one-pager per agent system under review;
    record every decision in the decision log.
  frequency: monthly
  fire_rule: |
    Third Thursday of each calendar month 14:00 local, plus on an
    out-of-cycle trigger (serious incident, regulator query, major tier
    escalation).
  grace_window: P7D
  owner_role: ai-agent-governance-engineer
  participants:
    - { role: council-chair, participation: accountable }
    - { role: product, participation: consulted }           # sponsor presence
    - { role: legal, participation: consulted }
    - { role: ai-risk-engineer, participation: consulted }
    - { role: security-secops, participation: consulted }
  input_artefacts:
    - type: pre-read-deck
      source_module: mod-312:03-governance-council-pre-read-one-pager-decision-log
    - type: one-pager
      source_module: mod-312:03-governance-council-pre-read-one-pager-decision-log
  output_artefacts:
    - type: decision-log-entry
      destination: governance-repo
      signed_by: council-chair
      countersigned_by: ai-agent-governance-engineer
  ci_gate:
    overdue_rule: "Monthly briefing not held within grace window + out-of-cycle trigger missed fails build."
    missing_artefact_rule: "A decision without a matching decision-log entry fails build."
```

[Chapter 3](03-governance-council-pre-read-one-pager-decision-log.md) elaborates the pre-read, one-pager, and decision-log template.

## The CI gate — making cadence silence a build failure

A cadence-set that lives only in a calendar is a cadence-set that drifts the moment release pressure rises. The programme repository runs a scheduled CI job (default: nightly) that:

1. Loads the programme record's `cadences:` block.
2. For each cadence, computes `now - last_fire` and compares against `frequency + grace_window`.
3. Fails the build if any cadence is overdue.
4. For each cadence's `output_artefacts`, verifies the artefact exists and is signed.
5. Fails the build if any cadence fired without producing its required output.
6. Posts the failing cadence to the governance channel for the programme owner to action.

Three failure modes the gate does not hide:

- **"We decided not to run intake this week because the backlog was empty."** The gate fails because the Monday fire did not occur. The programme record's `last_fire` can be moved forward only by a signed "no-items-this-cycle" artefact; silent skips are not allowed.
- **"The certification gate ran, but we signed verbally and will record it later."** The gate fails because no signed artefact landed. A verbal decision is not a programme artefact.
- **"The reconciliation ran, found orphans, but no drift tickets are open because we are planning to triage them next week."** The gate fails because flagged drift without a ticket is unactionable.

The CI gate is therefore the engineer's primary operational control over their own programme. Without it, the cadences are intentions; with it, they are commitments.

## Cadence-drift escalation path

When a cadence slips past its grace window, the programme has to have a named escalation path. The charter stores it:

```yaml
cadence_drift_escalation:
  path:
    - level: 1
      role: programme-owner
      action: "Fix within grace window; file a drift-explanation note."
    - level: 2
      role: engineering-manager
      action: "Notified on second consecutive drift; action plan within 5 days."
    - level: 3
      role: vp-engineering
      action: "Notified on three consecutive drifts; corrective action owned at VP level."
    - level: 4
      role: council-chair
      action: "Notified on sustained drift (> 6 weeks); council decides whether to re-staff the programme."
  drift_record_expiry: P180D       # a drift record older than six months without resolution auto-escalates
```

The escalation path is explicit so that nobody is surprised at level 3 or 4. A programme that silently absorbs drift until an audit produces the surprise has failed at this specific line.

## Onboarding a new team member — the charter's secondary test

A charter that is operationally correct for an auditor but unreadable for a new engineer joining the team has failed at its second job. The charter should answer, in under thirty minutes of reading:

- "What am I supposed to do?" — the programme purpose + the RACI row for the new person's role.
- "When am I supposed to do it?" — the cadence(s) they participate in.
- "Where does my work go?" — the output artefact destinations.
- "Who tells me when I am behind?" — the CI gate and the drift escalation path.
- "Who do I go to when something is unclear?" — the programme owner + escalation manager.

A new hire who cannot answer these five questions after reading the charter is not a hire problem; it is a charter problem.

## Anti-patterns

- **A charter that lists seven cadences but names none of them.** "We run a weekly governance review" is not a cadence. Cadence 1 is intake, cadence 2 is certification gate, cadence 5 is incident review — each with a distinct consumer, a distinct artefact, and a distinct grace window.
- **A RACI with no As on legal rows.** If counsel is "C" or "I" on every tier escalation row, the programme has quietly re-absorbed legal determinations into engineering. The row structure forces the issue.
- **Out-of-cycle triggers listed in Slack, not in the charter.** A trigger set that lives in an engineer's head is a trigger set that disappears with that engineer. The charter's `trigger_set` list is the durable record.
- **Grace windows that match the cadence frequency.** A weekly cadence with a 7-day grace window is a cadence that can effectively be skipped. Grace windows are tight on purpose — a small fraction of the cadence length.
- **Monthly briefings with no pre-read.** A council briefing where the pre-read is the slide-deck-running-during-the-meeting is a briefing where the council is making decisions without preparation. [Chapter 3](03-governance-council-pre-read-one-pager-decision-log.md) specifies the pre-read discipline.
- **Cadences that produce no signed artefact.** A cadence that fires and produces only an "I ran it" message is not a programme control; the output-artefact requirement is the control.
- **Drift absorbed silently.** The CI gate exists specifically to prevent this. Disabling the gate for "release pressure" is the control failure the gate was engineered to prevent.
- **RACI that ages past 180 days without review.** Organisational re-shuffles happen; the RACI must refresh with them.

## What this chapter does NOT cover

- **The pre-read deck, one-pager, and decision-log template** for the council-briefing cadence — [chapter 3](03-governance-council-pre-read-one-pager-decision-log.md).
- **The agent-governance card produced by the intake-through-decommission motion** — [chapter 4](04-agent-governance-slice-of-model-card.md).
- **The handoff contracts with the analyst, risk engineer, agentic engineer, platform engineer, evaluation engineer, senior architect** — [chapters 5–6](05-handoff-contracts-with-analyst-and-risk-engineer.md).
- **The certifications roster** maintained in the programme record — [chapters 7–8](07-certifications-portfolio.md).

## Summary

- The charter is a two-page record that names the programme's purpose, scope (in and out), owner, RACI across six functions (product / platform / ML / security / governance / legal), success criteria, and out-of-cycle trigger set.
- The six operating cadences are intake, certification gate, registry-maintenance reconciliation, tier review, incident review, release-assurance handoff; the seventh, council briefing, composes decisions from the first six.
- Each cadence has a uniform specification: fire rule, grace window, owner, participants, input and output artefacts, CI gate rule.
- A CI gate turns cadence silence into a build failure. Silent drift is the failure mode the gate exists to prevent.
- A named drift-escalation path (programme owner → engineering manager → VP → council chair) is explicit so that sustained drift surfaces at the right altitude without surprise.
- The charter has two readers: the operational auditor who will look at it in five years, and the new hire who reads it in their first week. Both tests matter.

Continue to [chapter 3](03-governance-council-pre-read-one-pager-decision-log.md) for the governance-council pre-read, the one-pager per agent system, and the decision-log template.
