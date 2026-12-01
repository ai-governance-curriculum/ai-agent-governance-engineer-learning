# Handoff contracts — with the ai-governance-analyst and the ai-risk-engineer

> **This chapter answers:** when the programme consumes evidence from the `ai-governance-analyst` (level 15) on registry maintenance and intake, and from the `ai-risk-engineer` (level 25) on risk-register updates and certification-gate evidence, what is the signed artefact contract each side produces and consumes, what is the cadence of exchange, and what is the escalation path when either side's evidence is late, incomplete, or disputes an assertion the other has made?

## Why a handoff contract, not a handoff process

A "process" is a wiki page describing how two people work together; a **contract** is a signed, versioned artefact that encodes the specific inputs each side produces, the schema each side consumes, the cadence of exchange, and the failure mode when either side defaults. The governance programme runs on contracts because process documents drift and contracts fail CI.

Each of the six cross-role handoffs in the programme record ([chapter 1](01-scope-and-the-program-record.md)) is a contract. This chapter writes the two most operationally dense contracts: the one with the level-15 analyst that keeps the operational cadence alive, and the one with the level-25 risk engineer that keeps the risk register and the certification gate honest. [Chapter 6](06-handoff-contracts-with-platform-and-higher-tracks.md) writes the remaining four.

The contract schema is uniform across handoffs:

```yaml
handoff_contract:
  contract_id: hcx-<role>-<version>
  with_role: <role>                              # the counter-role
  our_role: ai-agent-governance-engineer
  schema_version: "aicg.hcx/1"
  version: 1.3
  effective_from: 2026-10-01
  review_cadence: quarterly
  next_review_due: 2027-01-01

  cadence_of_exchange:                           # how often, what fires it
    - fires: <calendar | trigger | per-event>
      frequency: <ISO-8601-period>
      grace_window: <ISO-8601-period>

  we_produce:                                    # artefacts this role hands the counter-role
    - artefact_type: <name>
      schema: <ref>
      cadence: <ref to cadence above>
      destination: <where it lands>
      signed_by: ai-agent-governance-engineer

  we_consume:                                    # artefacts the counter-role hands us
    - artefact_type: <name>
      schema: <ref>
      cadence: <ref>
      source: <where it comes from>
      signed_by: <counter-role>

  disputes_and_escalation:                       # what happens when one side's evidence is wrong
    disagreement_recording: <path>
    escalation_path:
      - level: 1
        role: <>
        action: <>
      - level: 2
        role: <>
        action: <>

  ci_gate:                                       # how the contract fails loudly
    overdue_rule: <>
    schema_rule: <>
    signature_rule: <>

  review_triggers:                               # when the contract itself is refreshed
    - <trigger>
```

Every handoff contract follows this shape. The uniform shape matters: a reader (new engineer, auditor, architect) can read one contract and know how to read the other five.

## Handoff contract 1 — with `ai-governance-analyst` (level 15)

The analyst is the operational engine of the programme. They run the daily intake-form processing, the weekly registry-maintenance reconciliation, the inventory maintenance across the six lifecycle stages, the cadence operation (fire the Monday intake, run the Friday reconciliation), the exception flagging, the first-draft impact assessments. [Mod-305 ch 1](../mod-305-agent-lifecycle-governance/01-lifecycle-as-governance-and-the-peer-boundary.md) names this boundary as the single boundary early programmes most often get wrong.

The contract codifies what the analyst produces, what the engineer produces for the analyst to run against, and what the exception-escalation path looks like.

### The contract — operational template

```yaml
handoff_contract:
  contract_id: hcx-ai-governance-analyst-v1.3
  with_role: ai-governance-analyst                # level 15
  our_role: ai-agent-governance-engineer
  schema_version: "aicg.hcx/1"
  version: 1.3
  effective_from: 2026-10-01
  review_cadence: quarterly
  next_review_due: 2027-01-01

  cadence_of_exchange:
    - name: weekly_registry_reconciliation
      fires: calendar
      frequency: P7D
      grace_window: P3D
    - name: weekly_intake_processing
      fires: calendar
      frequency: P7D
      grace_window: P3D
    - name: exception_routing
      fires: trigger
      grace_window: P1D
    - name: contract_refresh
      fires: calendar
      frequency: P90D
      grace_window: P7D

  we_produce:                                     # what we hand the analyst
    - artefact_type: intake-schema
      schema: schemas/iso42005-intake-v1.3.json
      cadence: on-change
      destination: lifecycle-registry
      signed_by: ai-agent-governance-engineer
      description: |
        The JSON Schema the analyst validates incoming intake forms against.
        Changes to this schema always ship with a changelog the analyst can
        apply to open forms; silent schema changes break the analyst's queue.
    - artefact_type: cadence-specification
      schema: schemas/cadence-spec-v1.json
      cadence: on-change
      destination: programme-record.cadences
      signed_by: ai-agent-governance-engineer
      description: |
        The cadence definitions from ch 2. Updates here update the analyst's
        operational calendar.
    - artefact_type: exception-routing-rules
      schema: schemas/exception-routing-v1.json
      cadence: on-change
      destination: analyst-runbook
      signed_by: ai-agent-governance-engineer
      description: |
        What the analyst does with a form that fails the schema or raises a
        policy question. Covers: schema-fail → return to submitter; policy
        question → engineer queue; tier-escalation hint → programme queue.
    - artefact_type: certification-bundle-contract
      schema: schemas/certification-bundle-v1.json
      cadence: on-change
      destination: certification-gate-runbook
      signed_by: ai-agent-governance-engineer
      description: |
        What evidence a certification bundle must carry at the gate. The
        analyst uses this to check bundle completeness before escalation.

  we_consume:                                     # what the analyst hands us
    - artefact_type: weekly-reconciliation-receipt
      schema: schemas/reconciliation-receipt-v1.json
      cadence: weekly_registry_reconciliation
      source: analyst
      signed_by: ai-governance-analyst
      description: |
        The weekly reconciliation output: the live-agent set, the registry
        set, the diffs (orphans, stale attestations, missing teardown
        bundles), the drift tickets opened, the drift tickets closed.
    - artefact_type: weekly-intake-summary
      schema: schemas/intake-summary-v1.json
      cadence: weekly_intake_processing
      source: analyst
      signed_by: ai-governance-analyst
      description: |
        Per-week summary: forms in, forms accepted, forms rejected, forms
        in-engineer-queue, forms awaiting ai-risk-engineer / ai-evaluation-engineer.
    - artefact_type: exception-package
      schema: schemas/exception-package-v1.json
      cadence: exception_routing
      source: analyst
      signed_by: ai-governance-analyst
      description: |
        A specific intake or operation that the analyst cannot resolve
        within the current schema / cadence / rules. Carries the specific
        case, the question, the analyst's preliminary recommendation.
    - artefact_type: cadence-drift-note
      schema: schemas/cadence-drift-note-v1.json
      cadence: trigger
      source: analyst
      signed_by: ai-governance-analyst
      description: |
        Filed when a cadence misses its grace window. Carries cause,
        consequence, proposed corrective action.

  disputes_and_escalation:
    disagreement_recording: handoffs/disputes/ai-governance-analyst.yaml
    escalation_path:
      - level: 1
        role: ai-governance-analyst
        action: "Analyst files exception-package or cadence-drift-note."
      - level: 2
        role: ai-agent-governance-engineer
        action: "Engineer resolves schema / cadence / rules gap; signs updated artefact."
      - level: 3
        role: analyst-manager + engineering-manager
        action: "Co-escalation on sustained drift (>2 consecutive refreshes with unresolved exceptions)."
      - level: 4
        role: senior-ai-governance-architect
        action: "Cross-fleet pattern escalation (level 50)."

  ci_gate:
    overdue_rule: |
      Weekly cadences overdue > 10 days fail the programme CI build.
    schema_rule: |
      Any produced or consumed artefact that fails its schema fails
      the build and routes to the originating role.
    signature_rule: |
      Any artefact without the expected signature fails the build.

  review_triggers:
    - "Analyst role turnover."
    - "Schema version change for intake, cadence, exception, or certification."
    - "Change in the six operating cadences from programme record."
    - "Sustained drift at level 3 escalation."
    - "Audit finding on registry reconciliation or intake completeness."
```

### What this contract rules out

The uniform contract shape is the "do this, not that" artefact. In practice, for the analyst handoff specifically:

- **The analyst does not redesign the intake schema.** When the analyst finds a gap in the schema, they file an `exception-package`; the engineer signs the updated schema. Silent schema changes by the analyst break the engineer's audit-reproducibility test.
- **The engineer does not process intake forms day-to-day.** An engineer who becomes the daily intake-form reviewer is an engineer who has misdrawn the boundary. The `exception-package` is the escalation path for the forms that need an engineering decision.
- **No cadence runs without a signed artefact.** A reconciliation that produces no `weekly-reconciliation-receipt` is a reconciliation that did not happen for programme purposes, even if the analyst ran it.
- **The analyst does not sign the certification-gate decision.** They check bundle completeness; the engineer signs the gate.

### The dispute-recording shape

Disagreements between analyst and engineer get recorded in `handoffs/disputes/ai-governance-analyst.yaml`:

```yaml
dispute_record:
  dispute_id: disp-2026-11-004
  opened: 2026-11-14
  opened_by: ai-governance-analyst
  intake_or_operation_ref: intake-billing-assist-de-2026-11
  disagreement: |
    Analyst flagged intake with special-category data under GDPR Article 9
    (health-adjacent — medical-credit scenarios); engineer reviewed and
    classified as non-Article-9. Analyst disagrees on the grounds that the
    claim form data model includes diagnosis codes.
  analyst_position: |
    Diagnosis codes in claim data are special-category data under Article
    9(1); default-deny should apply and counsel should be consulted
    before intake acceptance.
  engineer_position: |
    Diagnosis codes in this specific context are present only as account
    numbers that happen to have medical reference; not substantively
    medical data. Non-Article-9.
  resolution: |
    Escalated to DPO at 2026-11-16. DPO ruled with the analyst; intake
    returned to submitter with Article-9 data-minimisation request.
  resolution_date: 2026-11-17
  reparation: |
    Intake schema updated to flag "diagnosis-code-like" fields explicitly;
    analyst runbook updated.
  status: closed
```

A dispute record is not a punishment — it is the artefact that proves the escalation path was followed. A programme that has zero dispute records in a year has probably suppressed disagreements, not avoided them. A healthy programme has dispute records with a mix of analyst-prevailed, engineer-prevailed, and DPO/counsel-prevailed outcomes.

### Illustrative Tuesday morning — what the analyst's inbox looks like

The analyst's week:

- **Monday 10:00** — intake cadence fires. Six new forms arrive. Analyst runs them through the schema validator; four pass, two are flagged for missing fields. Two returned to submitters with the specific missing fields. One passing form carries a policy question; analyst files `exception-package`.
- **Tuesday** — analyst picks up the engineer's response to yesterday's exception. Engineer has ruled the policy question is intake-schema-level and has shipped schema v1.3.1 with the clarified field. Analyst applies v1.3.1; the form now passes. Intake accepted.
- **Wednesday** — certification-gate cadence fires. Analyst walks each candidate's bundle against the `certification-bundle-contract`; three are complete, one is missing the ai-risk-engineer's safety-eval report. Analyst flags the missing evidence and chases ai-risk-engineer.
- **Thursday** — the three complete bundles go to the engineer for gate decision; the fourth is held for the safety-eval.
- **Friday 09:00** — registry-reconciliation cadence fires. Analyst runs the reconciliation: all agents in the registry are in the platform, all platform agents are in the registry, 2 OAuth clients are orphaned (service accounts whose agent_id resolves to a decommissioned agent). Analyst opens 2 drift tickets for the engineer and the platform engineer.

A week with no exceptions and no drift tickets is unusual; a week with many is a signal the schema or the platform's state is drifting.

## Handoff contract 2 — with `ai-risk-engineer` (level 25)

The `ai-risk-engineer` owns the model-side risk measurement: harm-model authoring, LLM / agent red-team, adversarial-ML, fairness / privacy / guardrail-effectiveness methodology. [Mod-307 ch 7](../mod-307-agent-risk-classification-and-deployment-tiering) names the risk-register handoff. This contract codifies the evidence the risk engineer produces for the programme and the evidence the programme hands them back.

The relationship is specifically *not* the same as the analyst relationship. The analyst is a down-track role whose work the engineer steers with schemas. The risk engineer is a down-track role whose *methodology* the engineer consumes — the governance engineer does not design harm-models or red-team methodology; the risk engineer does. The contract therefore runs more like a peer-contract-with-asymmetric-altitude than a direction-and-execution.

### The contract — risk-register and certification-evidence template

```yaml
handoff_contract:
  contract_id: hcx-ai-risk-engineer-v1.2
  with_role: ai-risk-engineer                      # level 25
  our_role: ai-agent-governance-engineer
  schema_version: "aicg.hcx/1"
  version: 1.2
  effective_from: 2026-09-15
  review_cadence: quarterly
  next_review_due: 2026-12-15

  cadence_of_exchange:
    - name: bi-weekly_risk_register_sync
      fires: calendar
      frequency: P14D
      grace_window: P5D
    - name: certification_evidence_handoff
      fires: per-agent-certification
      grace_window: P14D
    - name: tier_review_consultation
      fires: calendar + trigger
      frequency: P90D
      grace_window: P14D
    - name: incident_rca_support
      fires: trigger
      grace_window: P7D

  we_produce:                                     # what we hand the risk engineer
    - artefact_type: agent-specific-evidence-contract
      schema: schemas/agent-evidence-contract-v1.json
      cadence: certification_evidence_handoff
      destination: ai-risk-engineer
      signed_by: ai-agent-governance-engineer
      description: |
        Per-agent evidence contract: what must the safety-eval report
        cover, what must the red-team report cover, what guardrail-
        effectiveness metrics must be attested, what the pass thresholds
        are. Tied to the agent's tier.
    - artefact_type: tier-record
      schema: schemas/tier-record-v1.json          # from mod-307
      cadence: on-tier-change
      destination: ai-risk-engineer
      signed_by: ai-agent-governance-engineer
      description: |
        The current tier record (from mod-307) — tier value, capability
        fence, blast-radius estimate, data domains. The risk engineer
        scopes methodology to tier.
    - artefact_type: incident-record-pointer
      schema: schemas/incident-record-pointer-v1.json
      cadence: incident_rca_support
      destination: ai-risk-engineer
      signed_by: ai-agent-governance-engineer
      description: |
        When an incident has a model-layer root-cause hypothesis, point
        the risk engineer to the mod-309 record with the specific
        behavioural signal.

  we_consume:                                     # what the risk engineer hands us
    - artefact_type: safety-eval-report
      schema: schemas/safety-eval-report-v1.json
      cadence: certification_evidence_handoff
      source: ai-risk-engineer
      signed_by: ai-risk-engineer
      description: |
        The pre-certification safety-eval: harm-model-driven evaluation,
        measured against the agent-specific-evidence-contract we handed
        them. Includes methodology, data, results, pass/fail-against-
        threshold, residual-risk statement.
    - artefact_type: red-team-report
      schema: schemas/red-team-report-v1.json
      cadence: certification_evidence_handoff + incident_rca_support
      source: ai-risk-engineer
      signed_by: ai-risk-engineer
      description: |
        Adversarial testing results: prompt-injection, jailbreak,
        agent-specific vectors (tool abuse, exfil chains, unauthorised-
        action chains). Covers the tier-appropriate scope.
    - artefact_type: guardrail-effectiveness-report
      schema: schemas/guardrail-effectiveness-report-v1.json
      cadence: certification_evidence_handoff
      source: ai-risk-engineer
      signed_by: ai-risk-engineer
      description: |
        For any guardrail (input / output classifier, safety-filter,
        content-moderation) in the agent's pipeline, measured
        effectiveness with a documented methodology.
    - artefact_type: harm-model
      schema: schemas/harm-model-v1.json
      cadence: on-change
      source: ai-risk-engineer
      signed_by: ai-risk-engineer
      description: |
        The harm model the risk engineer is using for this agent /
        capability. Lives alongside the tier record; used in tier
        reviews.
    - artefact_type: risk-register-row
      schema: schemas/risk-register-row-v1.json
      cadence: bi-weekly_risk_register_sync
      source: ai-risk-engineer
      signed_by: ai-risk-engineer
      description: |
        Rows the risk engineer is proposing to add, update, or close
        on the enterprise risk register. We consume to confirm the row
        composes with the programme's gap list; discrepancies trigger
        discussion.

  disputes_and_escalation:
    disagreement_recording: handoffs/disputes/ai-risk-engineer.yaml
    escalation_path:
      - level: 1
        role: either
        action: "File disagreement in disputes/ai-risk-engineer.yaml."
      - level: 2
        role: engineering-manager + risk-manager
        action: "Co-manager review; convene both-sides-present meeting."
      - level: 3
        role: senior-ai-governance-architect + head-of-ai-risk
        action: "Senior-level resolution; may require harm-model or evidence-contract refresh."

  ci_gate:
    overdue_rule: |
      Bi-weekly sync overdue > 19 days fails build.
      Certification evidence not delivered within 14 days of contract
      hand-off fails build.
    schema_rule: |
      Any report that fails the agreed schema fails the build.
    signature_rule: |
      A report without the risk-engineer's signature is draft; cannot
      close the certification gate.

  review_triggers:
    - "Harm-model revision."
    - "Tier-record change."
    - "New vector added to red-team methodology (e.g., new OWASP LLM Top 10 category)."
    - "Incident whose RCA requires a new methodology."
    - "ai-risk-engineer role turnover."
```

### Where this contract sits in the certification-gate flow

The certification-gate cadence from [chapter 2](02-program-charter-and-cadences.md) is the point where this contract does its heaviest work. The flow:

1. Agent enters certification queue after intake acceptance (analyst → engineer handoff).
2. Engineer hands the risk engineer the agent-specific evidence contract (what the safety-eval / red-team / guardrail-effectiveness must cover).
3. Risk engineer executes the evaluation against the contract; produces the four reports (safety-eval, red-team, guardrail-effectiveness, harm-model-current-state).
4. Analyst validates bundle completeness against the `certification-bundle-contract`; chases risk engineer for any missing evidence.
5. Engineer runs the gate decision; signs pass / fail / conditional-pass.
6. If pass-conditional, the conditions include risk-engineer-side items that the risk engineer owns closure of.

The risk engineer is not the gate signatory — the governance engineer is. But a gate signature without the risk engineer's signed evidence is a signature the governance engineer should not emit. The evidence contract makes this explicit.

### Risk-register synchronisation — the bi-weekly ritual

The enterprise risk register lives at a higher altitude than any single agent — it carries the organisation's residual risk posture across model behaviour, data handling, cybersecurity, regulatory exposure, vendor concentration, etc. The programme's gap list (from the mod-311 crosswalk and the cadence-level drift tickets) must compose with the risk register, not run parallel to it.

The bi-weekly risk-register sync is where both sides walk their rows together:

- The risk engineer walks the model-side rows (red-team-identified residual risk, harm-model updates, evaluation-threshold drift).
- The governance engineer walks the control-plane rows (open gap-remediation tickets, open council items, cadence drift, vendor-attestation gaps).
- Both sides confirm the register's rows are consistent with both the model-side and the control-plane posture.
- A row that one side proposes and the other disputes goes into the dispute record for escalation.

A register that silently reflects only one side's view is a register that misrepresents the organisation's risk posture to the enterprise. The sync is the control that prevents this.

### Where the two contracts interact

The analyst handoff and the risk-engineer handoff touch at one specific point: the certification-gate bundle. The analyst validates bundle completeness, which requires reading the risk engineer's reports (does the bundle contain a safety-eval report, is it signed, does it map to the current agent-evidence-contract). An analyst who cannot read the risk engineer's report shape cannot do bundle validation. The contract therefore implies the analyst is trained to read — not author — safety-eval, red-team, and guardrail-effectiveness reports at the completeness level.

A programme that does not invest in this analyst literacy ends up with the engineer running bundle completeness, which is operational work the engineer should not own.

## Where these contracts land in the programme record

Both contracts appear in the programme record's `handoff_contracts` block ([chapter 1](01-scope-and-the-program-record.md)):

```yaml
handoff_contracts:
  - with_role: ai-governance-analyst
    cadence: weekly
    contract_ref: "handoffs/ai-governance-analyst.yaml"
    current_version: 1.3
    last_dispute: disp-2026-11-004                   # most recent, closed
    dispute_count_last_90d: 2
  - with_role: ai-risk-engineer
    cadence: bi-weekly
    contract_ref: "handoffs/ai-risk-engineer.yaml"
    current_version: 1.2
    last_dispute: disp-2026-10-008
    dispute_count_last_90d: 1
```

The `dispute_count_last_90d` appears on the programme-health slide from [chapter 3](03-governance-council-pre-read-one-pager-decision-log.md). A rising dispute count is a signal to refresh the contract; a zero count is a signal to check that disputes are actually being surfaced, not suppressed.

## Cross-reference — the risk engineer's certifications portfolio

The risk engineer's certifications portfolio (BABL AI Algorithm Bias Auditor, ISO/IEC 42001 lead-implementer / lead-auditor) is specifically different from this role's (IAPP AIGP, CIPP, ForHumanity IIAA, ISO/IEC 42001 LI / LA). [Chapter 8](08-shared-vocabulary-with-risk-engineer-and-wider-governance.md) covers how the two portfolios share vocabulary (ISO 42001 is the overlap) and where they diverge (BABL AI is risk-engineer-specific; AIGP is governance-engineer-specific). The shared vocabulary is what makes these two handoffs cost the programme less than they would otherwise.

## Anti-patterns

- **Analyst as "junior engineer."** The analyst is a specialist role, not a trainee. Treating them as a backlog for engineering work creates both an unhappy analyst and a schema the engineer keeps close instead of shipping. The contract instrument codifies the specialist division.
- **Risk engineer as "the red-team function."** The risk engineer does red-team work, but the role is model-side risk measurement broadly — harm-models, methodology, residual-risk statements. A contract that requests only red-team outputs collapses the role.
- **Silent schema changes.** An intake-schema version bump that lands without an announcement to the analyst breaks the analyst's queue. The contract requires `on-change` publication of the new schema with a changelog.
- **No dispute records.** A programme with zero disputes in a year has either perfectly aligned humans (unlikely) or has suppressed disagreement (common). The contract makes disputes an artefact; the programme-health slide tracks the count.
- **Handoff by email.** A reconciliation receipt that lives in an inbox is a receipt that fails the audit-reproducibility test. The governance repository is the durable store.
- **Risk-register rows that only the risk engineer touches.** The register is enterprise-level; the control-plane rows must appear alongside the model-side rows. The bi-weekly sync prevents the two from drifting.
- **Analyst asked to validate a risk engineer's methodology.** The analyst validates completeness (is the report present, signed, against the current evidence contract) — not methodology. A contract that puts the analyst in the methodology-validation seat has misdrawn the altitude.
- **No contract versioning.** A contract that is not versioned is a contract whose refresh triggers do not fire. The schema's `version` and `effective_from` fields are the control.

## What this chapter does NOT cover

- **The handoff contracts with `agentic-ai-engineer`, `agent-platform-engineer`, `ai-evaluation-engineer`, and `senior-ai-governance-architect`** — [chapter 6](06-handoff-contracts-with-platform-and-higher-tracks.md).
- **The certifications portfolio for this role** — [chapter 7](07-certifications-portfolio.md).
- **The shared vocabulary with the risk engineer's certifications portfolio** — [chapter 8](08-shared-vocabulary-with-risk-engineer-and-wider-governance.md).

## Summary

- Every cross-role handoff is a signed artefact contract, not a process document.
- The contract schema is uniform across all six handoffs: cadence of exchange, what we produce, what we consume, disputes and escalation, CI gate, review triggers.
- The analyst handoff carries operational cadence weight: schema, cadence-spec, exception-routing-rules, certification-bundle-contract flow down; reconciliation receipts, intake summaries, exception packages, cadence-drift notes flow up.
- The risk-engineer handoff carries certification-evidence weight: agent-specific-evidence-contract flows down; safety-eval, red-team, guardrail-effectiveness, harm-model, and risk-register rows flow up.
- Disputes between either side are recorded, escalated, and resolved as artefacts — not suppressed. A dispute-count metric is on the programme-health slide.
- CI gates make overdue, schema-fail, and missing-signature failures loud; silent handoff drift is the failure mode the gates exist to prevent.
- The analyst and risk-engineer handoffs touch at the certification-gate bundle; the analyst must be literate enough to read the risk engineer's report shape without authoring it.
- The risk engineer's certifications portfolio differs from this role's but shares vocabulary at the ISO/IEC 42001 line — [chapter 8](08-shared-vocabulary-with-risk-engineer-and-wider-governance.md) walks the overlap.

Continue to [chapter 6](06-handoff-contracts-with-platform-and-higher-tracks.md) for the handoff contracts with the agentic-ai-engineer (peer), the agent-platform-engineer (peer / next-up, level 40), the ai-evaluation-engineer (peer / next-up, level 35), and the senior-ai-governance-architect (level 50).
