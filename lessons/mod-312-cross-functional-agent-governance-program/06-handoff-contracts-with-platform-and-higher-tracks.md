# Handoff contracts — with the agentic-ai-engineer, agent-platform-engineer, ai-evaluation-engineer, and senior-ai-governance-architect

> **This chapter answers:** the programme sits between a build-altitude peer (`agentic-ai-engineer`, level 30), an enforcement-platform peer / next-up (`agent-platform-engineer`, level 40), a release-assurance peer / next-up (`ai-evaluation-engineer`, level 35), and the architecture altitude (`senior-ai-governance-architect`, level 50). What are the signed artefact contracts with each, how do release-assurance-shape work and control-library work hand off cleanly, and what does the engineer in this role write such that every handoff produces evidence instead of goodwill?

## Why four contracts, not one

[Chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) wrote the two down-track contracts (with the analyst at level 15 and the risk engineer at level 25). The four contracts in this chapter are differently shaped:

- **`agentic-ai-engineer` (peer, level 30)** is the build-side counterpart who ships the agents this role governs. The contract is product-wiring: the identity profile the agent must present, the policy bundle version the agent must run against, the action-receipt shape the agent must emit. The exchange runs every release.

- **`agent-platform-engineer` (peer / next-up, level 40)** is the platform-side counterpart who ships the enforcement surface the programme requires. The contract is platform-wiring: the enforcement guarantees per surface, the tier-gated feature flags, the SSF / CAEP integration, the observability pipeline. The exchange runs monthly and on platform change.

- **`ai-evaluation-engineer` (peer / next-up, level 35)** is the release-assurance counterpart who ships regulator-facing evidence bundles. The contract is release-shape: the evidence contract the programme authors at T−14 and the release-assurance bundle the evaluation engineer delivers at T−3.

- **`senior-ai-governance-architect` (level 50)** is the architecture-altitude counterpart who reconciles the programme across fleets and jurisdictions. The contract is architecture-review: the programme record, the aggregate gap findings, the cross-fleet coherence concerns.

The four contracts use the same uniform schema from [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md). What differs is the *content* — and the content differences are where a reader learns the role boundaries.

## Handoff contract 3 — with `agentic-ai-engineer` (peer, level 30)

The agentic-ai-engineer ships the product. They are the role that wires the model to the tools, authors the prompt scaffolding, implements the agent loop, writes the retry logic, decides when to call the planner vs. react-style loop. [Mod-306](../mod-306-human-in-the-loop-and-delegation) names the primitives this role hands them; [mod-308](../mod-308-audit-attribution-and-action-receipts) names the receipt schema the agent must emit; [mod-304](../mod-304-tool-use-and-mcp-governance) names the MCP fence the agent must honour.

The contract is per-release because the exchange is release-coupled. The agent ships a new capability; the governance envelope has to update with it.

### The contract

```yaml
handoff_contract:
  contract_id: hcx-agentic-ai-engineer-v1.1
  with_role: agentic-ai-engineer                    # peer, level 30
  our_role: ai-agent-governance-engineer
  schema_version: "aicg.hcx/1"
  version: 1.1
  effective_from: 2026-08-01
  review_cadence: per_release + quarterly
  next_review_due: 2027-01-15

  cadence_of_exchange:
    - name: pre-release_handoff
      fires: per-release
      fires_at: "T-14d before release"
      grace_window: P3D
    - name: per-release_acceptance
      fires: per-release
      fires_at: "T-3d before release"
      grace_window: P1D
    - name: on_capability_change
      fires: trigger
      grace_window: P7D
    - name: contract_refresh
      fires: calendar
      frequency: P90D
      grace_window: P14D

  we_produce:                                       # what we hand the agentic engineer
    - artefact_type: identity-profile
      schema: schemas/identity-profile-v1.json       # pointer to mod-302 profile
      cadence: on-identity-change
      destination: agentic-engineer-release-manifest
      signed_by: ai-agent-governance-engineer
    - artefact_type: policy-bundle-version
      schema: schemas/policy-bundle-version-v1.json  # pointer to mod-303 bundle
      cadence: on-policy-change
      destination: agentic-engineer-release-manifest
      signed_by: ai-agent-governance-engineer
    - artefact_type: mcp-registry-fence
      schema: schemas/mcp-fence-v1.json              # pointer to mod-304 fence
      cadence: on-fence-change
      destination: agentic-engineer-release-manifest
      signed_by: ai-agent-governance-engineer
    - artefact_type: oversight-primitives-contract
      schema: schemas/oversight-primitives-v1.json    # pointer to mod-306 primitives
      cadence: on-primitives-change
      destination: agentic-engineer-release-manifest
      signed_by: ai-agent-governance-engineer
    - artefact_type: action-receipt-schema
      schema: schemas/action-receipt-v1.3.json       # pointer to mod-308 schema
      cadence: on-schema-change
      destination: agentic-engineer-release-manifest
      signed_by: ai-agent-governance-engineer

  we_consume:                                       # what the agentic engineer hands us
    - artefact_type: pre-release-manifest
      schema: schemas/pre-release-manifest-v1.json
      cadence: pre-release_handoff
      source: agentic-ai-engineer
      signed_by: agentic-ai-engineer
      description: |
        Per-release manifest: new capabilities, changed capabilities,
        removed capabilities, identity-profile version in use, policy-
        bundle version in use, MCP fence version, HITL primitives
        version, action-receipt schema version. The "I am consuming
        these governance artefacts, confirm they are current" statement.
    - artefact_type: capability-change-log
      schema: schemas/capability-change-log-v1.json
      cadence: on_capability_change
      source: agentic-ai-engineer
      signed_by: agentic-ai-engineer
      description: |
        Running log of agent-capability changes: what changed, when,
        why, which tests verified the change is within the fence.
    - artefact_type: per-release-acceptance-request
      schema: schemas/per-release-acceptance-request-v1.json
      cadence: per-release_acceptance
      source: agentic-ai-engineer
      signed_by: agentic-ai-engineer
      description: |
        Ask for release sign-off: here is the manifest, here are the
        passing certification / evaluation signals, here is the tier
        record under which it runs. Signed by the agentic engineer; the
        governance engineer countersigns or rejects.

  disputes_and_escalation:
    disagreement_recording: handoffs/disputes/agentic-ai-engineer.yaml
    escalation_path:
      - level: 1
        role: either
        action: "File dispute; convene joint review."
      - level: 2
        role: engineering-manager
        action: "Both-sides-present meeting; may convene council if blocking release."
      - level: 3
        role: senior-ai-governance-architect
        action: "Architecture-altitude resolution."

  ci_gate:
    overdue_rule: |
      Pre-release manifest missing at T-14 blocks release.
      Acceptance request missing at T-3 blocks release.
    schema_rule: |
      Manifest that fails schema fails the release build.
    signature_rule: |
      Release without both signatures (agentic engineer + governance engineer
      countersign) does not deploy.

  review_triggers:
    - "Agent architecture change (planner pattern → react, memory module added, etc.)."
    - "New tool class added."
    - "Identity / policy / MCP / oversight primitive schema version change."
    - "Serious incident whose RCA requires product-side change."
```

### The release-manifest shape

The pre-release manifest is the one artefact every release lives or dies on. Shape:

```yaml
pre_release_manifest:
  release_id: rel-billing-assist-eu-2027-01-15
  release_date: 2027-01-15
  agentic_engineer_name: <name>

  identity_profile:
    version: "v1.3"
    ref: "profiles/billing-assist-eu-v1.3.yaml"
    delegation_chain_in_use: [self]

  policy_bundle:
    version: "v2.4"
    ref: "bundles/billing-assist-eu-v2.4.rego"
    diff_vs_previous: "+auto-refund-under-5-eur; +ciba-fallback-active-dispute"

  mcp_fence:
    version: "v1.2"
    allowed_servers: [zendesk-mcp-v2.1, stripe-mcp-v1.4]
    diff_vs_previous: "+stripe-mcp-v1.4 (new onboarding; approved cnc-2026-12-003)"

  oversight_primitives:
    version: "v1.1"
    ciba_triggers:
      - "action.type == refund && action.amount > 5"
      - "customer.active_dispute == true"
    step_up_triggers:
      - "action.type == subscription-write"
    deadman_cadence: "P1D"

  action_receipt_schema: "aicg.action-receipt/v1.3"

  capability_changes:
    - added:
        capability: auto-refund-under-5-eur
        tier_impact: "tier change pending cnc-2026-12-003"
        approved: 2026-12-18
    - unchanged:
        capability: draft-refund-up-to-200-eur
    - deprecated:
        capability: direct-subscription-modification
        decommission_target: rel-billing-assist-eu-2027-03

  certification_signals:
    certification_bundle_ref: cert-billing-assist-eu-v2.4-2027-01
    safety_eval_signed: 2027-01-10
    red_team_signed: 2027-01-11
    guardrail_effectiveness_signed: 2027-01-12
    policy_regression_suite_passing: true
    mcp_fixture_suite_passing: true

  agentic_engineer_signature:
    alg: ES256
    kid: agentic-eng-2026
    value: <sig>

  governance_engineer_countersignature: null        # populated at T-3
```

A manifest that does not match this shape fails the release CI gate. An agentic engineer who ships without an approved manifest ships without governance — a state the organisation must not let happen silently.

### The six-field countersign checklist

At T−3, the governance engineer walks the manifest against the sixth block of the programme record and the current regulatory crosswalk ([mod-311](../mod-311-regulatory-mapping-for-agents)) before countersigning. The six-check list:

1. **Identity profile version matches** the one in the programme record's current agent card.
2. **Policy bundle version has been certified** and the diff is within the council's approved scope.
3. **MCP fence version** matches the approved registry entries; no unapproved server is in use.
4. **Oversight primitives** cover every capability flagged tier-1 or tier-2 by the tier record.
5. **Action-receipt schema version** is the current one; the previous version is still accepted by the audit stream (for in-flight receipts).
6. **Capability changes** have each been to the council or are within the council's pre-approved capability-fence envelope.

A manifest that fails any of the six does not countersign; the dispute path applies.

## Handoff contract 4 — with `agent-platform-engineer` (peer / next-up, level 40)

The platform engineer owns the enforcement surface. Everything the governance programme writes is enforced on the platform; everything the platform guarantees is relied on by the programme. The contract carries both sides.

### The contract

```yaml
handoff_contract:
  contract_id: hcx-agent-platform-engineer-v1.4
  with_role: agent-platform-engineer                 # peer / next-up, level 40
  our_role: ai-agent-governance-engineer
  schema_version: "aicg.hcx/1"
  version: 1.4
  effective_from: 2026-09-01
  review_cadence: monthly + on-platform-change
  next_review_due: 2026-12-15

  cadence_of_exchange:
    - name: monthly_platform_sync
      fires: calendar
      frequency: P30D
      grace_window: P7D
    - name: on_platform_change
      fires: trigger
      grace_window: P14D
    - name: on_incident
      fires: trigger
      grace_window: P1D

  we_produce:                                        # what we hand the platform engineer
    - artefact_type: enforcement-requirements-matrix
      schema: schemas/enforcement-requirements-v1.json
      cadence: on-change
      destination: agent-platform-roadmap
      signed_by: ai-agent-governance-engineer
      description: |
        Per-surface (identity, authorization, tool-use, lifecycle,
        oversight, audit, incident) what the platform must enforce,
        with the minimum guarantee at each tier. Example cell:
        "At tier-1, every tool call must carry a DPoP nonce no older
        than 30 seconds and the PDP must respond within 50ms p95."
    - artefact_type: tier-gated-feature-flag-contract
      schema: schemas/feature-flag-contract-v1.json
      cadence: on-tier-change
      destination: agent-platform
      signed_by: ai-agent-governance-engineer
      description: |
        Which capabilities are gated per tier (auto-refund flag, auto-
        escalation flag, cross-tenant-write flag, etc.); who has the
        authority to flip each; the audit expected on each flip.
    - artefact_type: incident-response-integration-contract
      schema: schemas/incident-response-integration-v1.json
      cadence: on-change
      destination: agent-platform
      signed_by: ai-agent-governance-engineer
      description: |
        How mod-309's revocation playbooks integrate with the platform's
        kill-switch / rate-limit / rollback primitives.

  we_consume:                                        # what the platform engineer hands us
    - artefact_type: platform-technical-attestation
      schema: schemas/platform-tech-attestation-v1.json
      cadence: monthly_platform_sync
      source: agent-platform-engineer
      signed_by: agent-platform-engineer
      description: |
        "The platform enforces these requirements today, at these p95
        latencies, with these availability numbers, with these known
        gaps." Per-surface; signed.
    - artefact_type: enforcement-gate-telemetry
      schema: schemas/enforcement-gate-telemetry-v1.json
      cadence: continuous (streamed to OTLP-GenAI)
      source: agent-platform
      description: |
        Per-gate observability: how often each gate fired, how many
        times it allowed, denied, errored. Consumed by the governance
        engineer for the programme-health slide.
    - artefact_type: platform-change-advance-notice
      schema: schemas/platform-change-advance-notice-v1.json
      cadence: on-platform-change
      source: agent-platform-engineer
      signed_by: agent-platform-engineer
      description: |
        Advance notice (minimum 14 days for non-emergency, immediate
        for emergency) of any platform change that could affect
        enforcement guarantees. Programme record's trigger set fires
        an out-of-cycle refresh on this.
    - artefact_type: incident-handoff-receipt
      schema: schemas/incident-handoff-receipt-v1.json
      cadence: on_incident
      source: agent-platform-engineer
      signed_by: agent-platform-engineer
      description: |
        When the platform's kill-switch / rate-limit / rollback fires
        in response to a governance decision, the receipt that proves
        the action took effect with the expected scope.

  disputes_and_escalation:
    disagreement_recording: handoffs/disputes/agent-platform-engineer.yaml
    escalation_path:
      - level: 1
        role: either
        action: "File dispute; convene joint review."
      - level: 2
        role: engineering-manager + platform-manager
        action: "Both-sides-present; architecture-altitude call if required."
      - level: 3
        role: senior-ai-governance-architect
        action: "Architecture-altitude resolution; may trigger control-library refresh."

  ci_gate:
    overdue_rule: |
      Monthly sync overdue > 37 days fails build.
      Platform-change advance notice < 14 days (non-emergency) is a
      programme finding that blocks platform-side release.
    schema_rule: |
      Attestation or telemetry that fails schema fails the build.
    signature_rule: |
      Attestation without platform-engineer signature cannot be
      cited in the programme record.

  review_triggers:
    - "Platform-surface change (new OAuth AS, PDP replacement, MCP registry migration, SSF / CAEP version bump)."
    - "Enforcement-gate drift (latency, availability, correctness) past agreed threshold."
    - "Incident whose containment required platform change."
    - "Tier-gated feature-flag contract change."
```

### The enforcement-requirements matrix — the central artefact

The matrix is the single artefact that encodes everything the programme asks the platform to enforce. Shape:

```yaml
enforcement_requirements_matrix:
  version: v2.1
  effective_from: 2026-10-01
  surfaces:
    identity:
      tier_1:
        - requirement: "OAuth 2.1 confidential client with DPoP (RFC 9449) and mTLS"
          min_guarantee: "100% of tier-1 tool calls carry both DPoP proof and mTLS cert"
        - requirement: "Token-exchange (RFC 8693) for downstream SaaS targets"
          min_guarantee: "act claim always present on downstream call"
        - requirement: "SPIFFE SVID with workload attestation"
          min_guarantee: "SVID rotation ≤ 1h"
      tier_2:
        - requirement: "OAuth 2.1 with DPoP (mTLS optional)"
          min_guarantee: "100% of tool calls carry DPoP proof"
      tier_3:
        - requirement: "OAuth 2.1 with DPoP"
          min_guarantee: "same as tier_2"

    authorization:
      tier_1:
        - requirement: "PDP response p95 < 50ms"
          min_guarantee: "measured; monthly attested"
        - requirement: "100% of tool calls preceded by PDP decision"
          min_guarantee: "fail-closed; audit shows zero PDP-bypass events"
        - requirement: "Step-up for any scope not in tier-1 pre-approved set"
          min_guarantee: "RFC 9470-conformant"
      tier_2: <...>
      tier_3: <...>

    tool_use: <...>
    lifecycle: <...>
    oversight: <...>
    audit: <...>
    incident: <...>
```

A platform attestation that reads "yes we enforce identity" without pointing to specific cells of this matrix is an attestation that cannot be reproduced. The matrix is the control; the attestation is the measurement against it.

## Handoff contract 5 — with `ai-evaluation-engineer` (peer / next-up, level 35)

The evaluation engineer owns release-assurance methodology and the regulator-facing evidence bundle. This role hands them the shape of the evidence the regulator-adjacent reviewer expects; they hand back the bundle.

[Chapter 2](02-program-charter-and-cadences.md) names this cadence as the release-assurance handoff. The flow is tightly release-coupled: T−14 evidence contract out, T−3 release-assurance bundle in, T−3 to T−1 acceptance signed.

### The contract

```yaml
handoff_contract:
  contract_id: hcx-ai-evaluation-engineer-v1.0
  with_role: ai-evaluation-engineer                   # peer / next-up, level 35
  our_role: ai-agent-governance-engineer
  schema_version: "aicg.hcx/1"
  version: 1.0
  effective_from: 2026-11-01
  review_cadence: per_release + quarterly
  next_review_due: 2027-02-01

  cadence_of_exchange:
    - name: pre-release_evidence_contract
      fires: per-release
      fires_at: "T-14d"
      grace_window: P2D
    - name: release-assurance_bundle_delivery
      fires: per-release
      fires_at: "T-3d"
      grace_window: P1D
    - name: on_regulatory_perimeter_change
      fires: trigger
      grace_window: P14D

  we_produce:                                        # what we hand the evaluation engineer
    - artefact_type: release-assurance-evidence-contract
      schema: schemas/release-assurance-evidence-contract-v1.json
      cadence: pre-release_evidence_contract
      destination: ai-evaluation-engineer
      signed_by: ai-agent-governance-engineer
      description: |
        Per-release evidence contract: what regulatory-crosswalk rows
        the release touches, what evidence streams must be fresh, what
        the tier-gated oversight requirements are, what the pass
        threshold is per row.
    - artefact_type: regulatory-crosswalk-slice
      schema: schemas/regulatory-crosswalk-slice-v1.json  # from mod-311
      cadence: on-crosswalk-refresh
      destination: ai-evaluation-engineer
      signed_by: ai-agent-governance-engineer
      description: |
        The subset of the mod-311 crosswalk rows the release-assurance
        bundle must evidence. Row IDs; evidence-stream queries; coverage
        targets.
    - artefact_type: tier-gated-oversight-requirements
      schema: schemas/tier-gated-oversight-v1.json
      cadence: on-tier-change
      destination: ai-evaluation-engineer
      signed_by: ai-agent-governance-engineer

  we_consume:                                        # what the evaluation engineer hands us
    - artefact_type: release-assurance-bundle
      schema: schemas/release-assurance-bundle-v1.json
      cadence: release-assurance_bundle_delivery
      source: ai-evaluation-engineer
      signed_by: ai-evaluation-engineer
      description: |
        The bundle: per-row evidence (query output + narrative), cross-
        row consistency findings, pre-release attestation, residual
        gaps with remediation plan.
    - artefact_type: pre-release-attestation
      schema: schemas/pre-release-attestation-v1.json
      cadence: release-assurance_bundle_delivery
      source: ai-evaluation-engineer
      signed_by: ai-evaluation-engineer
      description: |
        The evaluation engineer's signed attestation that the release
        meets the evidence contract or does not. The programme signs
        acceptance against this.

  disputes_and_escalation:
    disagreement_recording: handoffs/disputes/ai-evaluation-engineer.yaml
    escalation_path:
      - level: 1
        role: either
        action: "File dispute; convene joint review at T-2d."
      - level: 2
        role: engineering-manager
        action: "Release-blocking decision at T-1d."
      - level: 3
        role: senior-ai-governance-architect + head-of-ai-evaluation
        action: "Senior-level resolution; may require release hold."

  ci_gate:
    overdue_rule: |
      Evidence contract not delivered at T-14 slips the release-shape
      cadence.
      Release-assurance bundle not delivered at T-3 blocks release.
    schema_rule: |
      Bundle that fails schema is not accepted.
    signature_rule: |
      Release acceptance without evaluation-engineer signature cannot
      proceed to deploy.

  review_triggers:
    - "Regulatory-crosswalk refresh (mod-311 ch 9)."
    - "Tier change that alters oversight requirements."
    - "New jurisdiction added to the regulatory perimeter."
    - "Serious incident whose RCA requires release-shape changes."
```

### What this contract does NOT do — the division between governance engineering and release-assurance engineering

The evaluation engineer's craft is release-assurance methodology: how to design an evidence bundle that holds up to an auditor, how to shape the attestation for a regulator-adjacent reviewer, how to produce the immutable evidence pack. The governance engineer in this role supplies the *content* (which rows, which evidence streams, which thresholds) and the *acceptance signature*; the evaluation engineer owns the *bundle shape* and the *methodology*.

A governance engineer who freelances on release-assurance methodology sidelines the evaluation engineer and the next audit is weaker for it. An evaluation engineer who freelances on which rows to evidence re-writes the regulatory crosswalk upstream; the governance engineer's crosswalk signature is undermined.

The contract keeps both in-lane. Specifically:

- **The governance engineer writes** the evidence contract against the crosswalk, reviews and signs the bundle's content, countersigns the release.
- **The evaluation engineer writes** the bundle shape, executes the evidence queries against the live streams, authors the pre-release attestation, signs the attestation.
- **Neither signs the other's artefact.** The acceptance is countersigned by the governance engineer against the evaluation engineer's attestation; the evaluation engineer does not touch the crosswalk, and the governance engineer does not touch the bundle-shape methodology.

## Handoff contract 6 — with `senior-ai-governance-architect` (level 50)

The senior architect reconciles the programme across fleets, across jurisdictions, across vendor contracts. [Mod-311 ch 1](../mod-311-regulatory-mapping-for-agents/01-scope-and-the-legal-counsel-boundary.md) and [mod-310 ch 1](../mod-310-vendor-landscape-and-build-vs-buy/01-scope-and-the-procurement-legal-boundary.md) both name this role as the architecture reviewer. The contract is lighter-weight than the platform / evaluation / agentic contracts because the exchange is less frequent (quarterly) and the artefacts are more strategic.

### The contract

```yaml
handoff_contract:
  contract_id: hcx-senior-ai-governance-architect-v1.0
  with_role: senior-ai-governance-architect           # level 50
  our_role: ai-agent-governance-engineer
  schema_version: "aicg.hcx/1"
  version: 1.0
  effective_from: 2026-10-01
  review_cadence: quarterly
  next_review_due: 2027-01-01

  cadence_of_exchange:
    - name: quarterly_program_review
      fires: calendar
      frequency: P90D
      grace_window: P14D
    - name: aggregate_gap_findings
      fires: calendar + trigger
      frequency: P90D
      grace_window: P14D
    - name: cross_fleet_coherence_review
      fires: calendar + trigger
      frequency: P90D
      grace_window: P14D

  we_produce:                                         # what we hand the architect
    - artefact_type: programme-record
      schema: schemas/programme-record-v1.json         # from ch 1
      cadence: quarterly_program_review
      destination: senior-ai-governance-architect
      signed_by: ai-agent-governance-engineer
    - artefact_type: aggregate-gap-findings
      schema: schemas/aggregate-gap-findings-v1.json
      cadence: aggregate_gap_findings
      destination: senior-ai-governance-architect
      signed_by: ai-agent-governance-engineer
      description: |
        The programme's view of what cross-fleet structural gaps have
        emerged in the quarter: control-library gaps, cross-jurisdiction
        inconsistencies, vendor-concentration risks, cadence patterns
        that are failing across fleets. The architect uses this to
        prioritise control-library changes.
    - artefact_type: cross-fleet-coherence-concerns
      schema: schemas/cross-fleet-concerns-v1.json
      cadence: cross_fleet_coherence_review
      destination: senior-ai-governance-architect
      signed_by: ai-agent-governance-engineer
      description: |
        Where this fleet's programme is in tension with sibling fleets
        — tier definitions drifting, retention schedules differing,
        policy-bundle conventions diverging. The architect reconciles.

  we_consume:                                         # what the architect hands us
    - artefact_type: architecture-guidance
      schema: schemas/architecture-guidance-v1.json
      cadence: quarterly_program_review
      source: senior-ai-governance-architect
      signed_by: senior-ai-governance-architect
      description: |
        Architecture-altitude recommendations: control-library updates,
        cross-jurisdiction reconciliation patterns, cross-fleet
        standardisations, deprecations. Programme adopts or files
        dispute.
    - artefact_type: control-library-update
      schema: schemas/control-library-update-v1.json
      cadence: on-change
      source: senior-ai-governance-architect
      signed_by: senior-ai-governance-architect
      description: |
        New or revised controls at the architecture altitude. The
        programme adopts into cadences, schemas, and contracts.
    - artefact_type: programme-coherence-findings
      schema: schemas/programme-coherence-findings-v1.json
      cadence: quarterly_program_review
      source: senior-ai-governance-architect
      signed_by: senior-ai-governance-architect
      description: |
        Findings on the programme itself: schema design critique,
        cadence-shape critique, handoff-contract critique.

  disputes_and_escalation:
    disagreement_recording: handoffs/disputes/senior-ai-governance-architect.yaml
    escalation_path:
      - level: 1
        role: either
        action: "File dispute; convene joint review."
      - level: 2
        role: head-of-ai-governance + architect
        action: "Head-of-governance-altitude resolution."
      - level: 3
        role: chief-ai-officer
        action: "Executive-altitude resolution; rare."

  ci_gate:
    overdue_rule: |
      Quarterly review overdue > 14 days flags the programme-health slide.
    schema_rule: |
      Aggregate-gap-findings that fail schema fail build.

  review_triggers:
    - "New fleet onboarded (expands cross-fleet coherence surface)."
    - "New jurisdiction added to the regulatory perimeter."
    - "Control-library release at the architect altitude."
    - "Role turnover on either side."
```

### The role-ladder — this contract is the one that keeps the programme architecture-aware

The architect at level 50 is the role that catches the pattern this programme — alone — cannot see. A tier definition drifting between the Billing Assist fleet and a sibling fleet is not visible from inside Billing Assist's programme record; the architect reads both and surfaces the drift. A control-library gap that this programme has silently worked around is not visible to this role; the architect's control-library update is where the gap becomes explicit.

A programme that does not execute this contract runs blind at the architecture altitude. A programme that executes it well is a programme the architect can rely on when reconciling cross-fleet decisions at the council level.

## The six handoffs — composite anti-patterns

- **Contracts not versioned.** A contract without `version` and `effective_from` is a contract whose refresh triggers do not fire. The schema is strict on this.
- **Contracts without CI gates.** A contract whose overdue / schema / signature rules are not in CI is a contract whose silence nobody notices. The gate is the control.
- **Handoff by email.** Any contract-governed artefact that lives in an inbox has failed the audit-reproducibility test.
- **One combined handoff doc.** A single wiki page that covers "all our cross-role work" collapses the altitude differences and hides specific drift. Six contracts, one shape, is the discipline.
- **Role creep in disputes.** A dispute that is routed through the wrong escalation path (engineer-to-engineer when the dispute is actually about role authority) burns capital and resolves nothing. The escalation paths are role-specific on purpose.
- **Contract that only one side signs.** Signatures are on every contract-governed artefact; a single-side-signed artefact is an assertion, not a contract.
- **Contract review skipped during role turnover.** New engineer / new architect / new platform lead inherits the contract silently; both sides' assumptions drift. Role turnover is on every contract's `review_triggers` list.
- **Contract treated as adversarial.** The contract is the instrument that lets collaborative work happen without role confusion; it is not a weapon. A contract-first approach that reads as hostile has usually been authored without input from the counter-role.

## Where the six contracts land

Every contract appears in the programme record's `handoff_contracts` block. Summary:

| With role | Level | Cadence | Contract chapter |
|-----------|-------|---------|------------------|
| ai-governance-analyst | 15 | weekly | [ch 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) |
| ai-risk-engineer | 25 | bi-weekly | [ch 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) |
| agentic-ai-engineer | 30 (peer) | per-release | this chapter |
| ai-evaluation-engineer | 35 (peer / next-up) | per-release | this chapter |
| agent-platform-engineer | 40 (peer / next-up) | monthly + on-change | this chapter |
| senior-ai-governance-architect | 50 | quarterly | this chapter |

Six role boundaries, six contracts. A programme with fewer is a programme that has silent handoffs; a programme with more is a programme that has split what should be one contract.

## What this chapter does NOT cover

- **The certifications portfolio** — [chapter 7](07-certifications-portfolio.md).
- **Shared certifications vocabulary with the risk engineer and the wider governance function** — [chapter 8](08-shared-vocabulary-with-risk-engineer-and-wider-governance.md).

## Summary

- Four contracts cover the peer and up-stream handoffs: agentic engineer (peer, per-release), platform engineer (peer / next-up, monthly), evaluation engineer (peer / next-up, per-release), senior architect (level 50, quarterly).
- The agentic-engineer contract is release-coupled: identity / policy / MCP / oversight / receipt schemas go down, pre-release manifest and acceptance request come up. The six-field countersign checklist gates every release.
- The platform-engineer contract is enforcement-coupled: an `enforcement-requirements-matrix` goes down, per-surface attestations and gate telemetry come up. Platform changes advance-notice by minimum 14 days.
- The evaluation-engineer contract is release-assurance-shape: a per-release evidence contract goes down, a release-assurance bundle and pre-release attestation come up. The two roles do not cross — the governance engineer does not edit methodology; the evaluation engineer does not edit the crosswalk.
- The senior-architect contract is strategy-coupled: programme record and aggregate gaps go up; architecture guidance and control-library updates come down. Quarterly cadence.
- Combined with the two down-track contracts from [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md), the programme has exactly six handoff contracts. Uniform shape, altitude-specific content.

Continue to [chapter 7](07-certifications-portfolio.md) for the certifications portfolio — AIGP, CIPP, ForHumanity IIAA, ISO/IEC 42001 LI/LA — and the employer-segment signal map.
