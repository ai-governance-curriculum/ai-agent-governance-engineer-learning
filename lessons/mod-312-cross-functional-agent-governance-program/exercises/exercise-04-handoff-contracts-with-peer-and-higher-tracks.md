# exercise-04: Handoff contracts with peer and higher tracks

> Companion to [chapter 5 — Handoff contracts with the ai-governance-analyst and the ai-risk-engineer](../05-handoff-contracts-with-analyst-and-risk-engineer.md) and [chapter 6 — Handoff contracts with the agentic-ai-engineer, agent-platform-engineer, ai-evaluation-engineer, and senior-ai-governance-architect](../06-handoff-contracts-with-platform-and-higher-tracks.md).

**Estimated effort:** 2 hours

## Objective

Author the full **six-contract handoff set** for the Billing Assist for Zendesk programme — one signed contract per adjacent role at the uniform schema shape from chapter 5. The output is the exact bundle the engineer hands each counter-role at contract-adoption time and refreshes quarterly.

The exercise builds the pattern-fluency across all six contracts; a programme that runs with five contracts has a silent handoff, and the sixth is where the next audit finding lands.

## Scenario

The programme from [exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md) is adopting the six handoff contracts formally for the first time. The adjacent roles (per chapter 5–6):

- `ai-governance-analyst` (level 15) — half-time on this programme; full-time on registry maintenance and intake processing across two sibling fleets as well.
- `ai-risk-engineer` (level 25) — shared across three fleets at 30% time; owns the safety-eval and red-team evidence for all three.
- `agentic-ai-engineer` (peer, level 30) — dedicated to this fleet; ships weekly releases with monthly major releases.
- `ai-evaluation-engineer` (peer / next-up, level 35) — shared across three fleets; owns release-assurance evidence shape.
- `agent-platform-engineer` (peer / next-up, level 40) — owns the enforcement platform for seven agent fleets across the organisation.
- `senior-ai-governance-architect` (level 50) — owns the control library for the entire organisation.

The programme's regulatory perimeter: EU (GDPR + EU AI Act high-risk) + US-Colorado (consequential-decision classification). The release cadence is weekly for minor changes; monthly for capability changes that require council approval.

Some fleet-specific items that should show up in specific contracts:

- The `ai-risk-engineer` is currently working from a harm model dated 2026-08; a refresh is in progress. Contract must capture harm-model versioning.
- The `agent-platform-engineer` has an upcoming migration: the organisation is moving from a vendor PDP to a Styra OPA control plane in Q1 2027. Contract must capture advance-notice discipline.
- The `ai-evaluation-engineer` is new to the role and is shipping their first release-assurance bundle shape; the contract's schema must be flexible enough to evolve in v1.1 after the first release.
- The `senior-ai-governance-architect` just published a control-library update that affects the tier record schema; the contract must capture the adoption flow.

## Prerequisites

- [Chapter 5 — Handoff contracts with the ai-governance-analyst and the ai-risk-engineer](../05-handoff-contracts-with-analyst-and-risk-engineer.md).
- [Chapter 6 — Handoff contracts with the agentic-ai-engineer, agent-platform-engineer, ai-evaluation-engineer, and senior-ai-governance-architect](../06-handoff-contracts-with-platform-and-higher-tracks.md).
- [Exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md) programme record (for cadence references).
- Awareness of each counter-role's scope from the respective learning tracks:
  - [ai-governance-analyst-learning](../../../../ai-governance-analyst-learning/)
  - [ai-risk-engineer-learning](../../../../ai-risk-engineer-learning/)
  - [agentic-ai-engineer-learning](../../../../agentic-ai-engineer-learning/)
  - [ai-evaluation-engineer-learning](../../../../ai-evaluation-engineer-learning/)
  - [agent-platform-engineer-learning](../../../../agent-platform-engineer-learning/)
  - [senior-ai-governance-architect-learning](../../../../senior-ai-governance-architect-learning/)

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-04-handoff-contracts/`:

1. **`handoffs/`** — one YAML file per contract, following the uniform schema from chapter 5:
   - `ai-governance-analyst.yaml`
   - `ai-risk-engineer.yaml`
   - `agentic-ai-engineer.yaml`
   - `ai-evaluation-engineer.yaml`
   - `agent-platform-engineer.yaml`
   - `senior-ai-governance-architect.yaml`
   Each contract carries: contract id, version, effective date, next review due, cadence of exchange, we-produce artefact list, we-consume artefact list, disputes-and-escalation path, CI gate rules, review triggers.
2. **`schemas/`** — JSON Schema files for each distinct artefact type referenced in the contracts (at least 20 — intake-schema, cadence-spec, exception-package, reconciliation-receipt, pre-release-manifest, enforcement-requirements-matrix, release-assurance-bundle, programme-record, etc.). Not all need full detail; stubs with required fields are acceptable.
3. **`handoff-matrix.yaml`** — a cross-contract matrix listing every artefact: which contract produces it, which contract consumes it, at what cadence. The matrix surfaces artefacts that appear in two contracts (e.g., the `tier-record` appears in both the risk-engineer contract and the evaluation-engineer contract) and lets you confirm that both sides of the two-sided artefact are consistent.
4. **`disputes/`** — one empty dispute-recording file per contract, with the schema header and the rule that the file is append-only.
5. **`contract-ci.py`** — script that:
   - validates each contract against the uniform schema,
   - cross-checks the handoff matrix (artefact referenced as produced by contract A → is consumed by contract B → appears in both),
   - confirms every contract has at least one review trigger,
   - confirms every contract's CI-gate rules compile to actionable checks,
   - fails loud on artefacts that appear only on the we-produce side (nobody consumes them — wasted work) or only on the we-consume side (nobody produces them — vaporware contract).
6. **`programme-record-handoffs-block.yaml`** — the `handoff_contracts` block of the programme record populated with references to all six contract files (per chapter 1's record schema).

## Steps

1. **Read chapters 5 and 6.** Note the uniform contract schema and the altitude-specific content differences.
2. **Start with the analyst contract.** It is the most operational and has the most dense artefact exchange. Follow chapter 5's template; fill in the four we-produce artefacts and the four we-consume artefacts.
3. **Author the risk-engineer contract.** Capture the harm-model versioning scenario from the exercise scenario; the harm-model artefact's `cadence: on-change` must reference the 2026-08 → in-progress refresh.
4. **Author the agentic-engineer contract.** The pre-release-manifest shape from chapter 6 is the central artefact; make sure the countersign-checklist (six fields) is explicit.
5. **Author the platform-engineer contract.** Capture the upcoming PDP migration via the `platform-change-advance-notice` artefact; the advance-notice window (14-day non-emergency minimum) is a CI-gate rule.
6. **Author the evaluation-engineer contract.** Note that this is a v1.0 contract with a scheduled v1.1 refresh after the first release; `review_triggers` include "first release-assurance bundle delivered and assessed."
7. **Author the senior-architect contract.** Capture the control-library update from the scenario; the `control-library-update` artefact's adoption flow (architect ships → programme adopts into cadences/schemas/contracts) is the specific pattern.
8. **Fill out the schemas.** Each referenced artefact gets a minimum schema with required fields. Stubs are acceptable; complete schemas are the stretch goal.
9. **Produce the handoff matrix.** Walk every produced / consumed artefact across all six contracts; populate the matrix. Identify any artefact that appears on only one side.
10. **Write `contract-ci.py`.** Validate, cross-check, fail loud on inconsistencies.
11. **Produce the programme-record block.** Write the `handoff_contracts:` block that would land in the exercise-01 programme record.
12. **Self-review.** Three test readings:
    - **New-hire test.** A new ai-governance-analyst joins; can they read their contract and understand what they produce, what they consume, and what fires an exception? (Should be yes.)
    - **Audit test.** Can an internal audit engagement walk every signed artefact in the programme against the contract that governs it? (Should be yes — the matrix is the pivot.)
    - **Drift test.** If the platform-engineer ships an unannounced PDP migration, does the CI gate fire? (Should be yes — advance-notice is a CI-gated rule.)

## Acceptance criteria

- All six contracts validate against the uniform schema.
- The handoff matrix has at least 30 rows (we-produce + we-consume artefacts across all six contracts).
- Every artefact in the matrix appears on both a produce side and a consume side (`contract-ci.py` fails loud if not).
- Every contract has at least one review trigger and at least two cadence entries.
- The analyst contract has four we-produce + four we-consume artefacts (per chapter 5's template).
- The risk-engineer contract captures the harm-model versioning scenario.
- The platform-engineer contract includes a CI-gate rule enforcing 14-day advance notice (non-emergency).
- The evaluation-engineer contract is marked v1.0 with a v1.1 refresh trigger.
- The architect contract captures the control-library-update adoption flow.
- `programme-record-handoffs-block.yaml` references all six contract files.
- Each `disputes/<role>.yaml` file exists with the append-only schema header.

## Stretch goals

- **Walk a release through the contracts.** Author a `release-walkthrough.md` that takes a hypothetical release (`rel-billing-assist-eu-2027-01-15`) and walks the per-contract artefact exchange end-to-end: analyst validates bundle completeness at T−21, risk engineer delivers safety-eval at T−18, platform engineer attests gate telemetry at T−10, agentic engineer delivers pre-release manifest at T−14, evaluation engineer delivers release-assurance bundle at T−3, engineer countersigns at T−1. Show how each artefact ties to the matching contract's cadence.
- **Dispute-resolution tabletop.** Pick one contract (e.g., the risk-engineer contract) and run a synthetic dispute: imagine the risk engineer and the governance engineer disagree on whether a specific harm-model finding is tier-1 or tier-2 relevant. Walk the three-level escalation path. Capture the dispute record and its resolution artefact.
- **Compose with the mod-311 crosswalk.** For each contract, name the mod-311 crosswalk rows it serves (the evaluation-engineer contract serves crosswalk rows that attach to release-assurance; the analyst contract serves registry-maintenance-adjacent rows). Produces a cross-reference that a regulator can read.
- **Build the matrix as a renderable report.** Author a tool that reads `handoff-matrix.yaml` and renders a Markdown or HTML report showing every artefact with its produce / consume side, and a change-log comparing versions. Internal audit uses this as the artefact index.
- **Shadow second-fleet matrix.** Imagine a sibling fleet (`Billing Assist for Intercom`) shares three of the six counter-roles (same analyst, same risk engineer, same platform engineer). Produce a shared-handoff-notes.md identifying where the contracts could be shared across fleets and where they must be fleet-specific. The shared-handoff pattern reduces maintenance cost at scale.
- **Contract-refresh drill.** Imagine the architect ships a control-library update that requires a schema change to the pre-release-manifest. Walk the end-to-end refresh: architect → programme adoption (contract update) → agentic engineer notified → new manifest template → next release.

## How this fits the capstone

The six contracts are the operational tissue of [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/). Every per-module technical deliverable in the capstone (the mod-308 audit stream, the mod-309 incident revocation playbook, the mod-310 vendor attestation, the mod-311 crosswalk) is produced or consumed through one of these contracts. A capstone that reads as a collection of artefacts rather than a running programme has skipped this exercise.

Pattern this exercise builds: a cross-functional programme is not the sum of six per-role processes; it is the sum of six per-role *contracts* with uniform shape. The shape is the engineering control; without it, every handoff is renegotiated per-event.
