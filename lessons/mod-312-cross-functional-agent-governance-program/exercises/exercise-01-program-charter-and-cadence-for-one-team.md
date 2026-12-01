# exercise-01: Programme charter and cadence for one team

> Companion to [chapter 1 — Scope, the agent-governance programme record, and the council boundary](../01-scope-and-the-program-record.md) and [chapter 2 — The programme charter and the six operating cadences](../02-program-charter-and-cadences.md).

**Estimated effort:** 2 hours

## Objective

Author a signed **agent-governance programme record** — scoped to one agent fleet — containing the full programme charter (purpose, scope, owner, six-function RACI, success criteria, trigger set) and the six operating cadences (intake, certification gate, registry-maintenance reconciliation, tier review, incident review, release-assurance handoff) + the seventh council-briefing cadence. Deliver it such that a new engineer joining the team can onboard from the charter in under thirty minutes, and such that a CI gate fails the governance repository build when any cadence is overdue.

The output is the exact programme record the engineer would hand the AI governance council chair to countersign at a quarterly refresh — and nothing else is needed to anchor the programme.

## Scenario

The product line: **Billing Assist for Zendesk**, a tier-2 agent that drafts billing-adjustment response messages for human review before send. Deployment: EU customers across six Member States; US customers including Colorado residents. For the purpose of this exercise, counsel has classified the use case as **high-risk** under [EU AI Act Annex III.5(b)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) (essential private services — credit) and the organisation is the **provider** of the high-risk system.

State of the control plane (shared with [mod-311 exercise-01](../../mod-311-regulatory-mapping-for-agents/exercises/exercise-01-eu-ai-act-articles-10-14-15-to-deliverable-map.md)):

- Identity ([mod-302](../../mod-302-non-human-identity-and-oauth-21-for-agents)) — shipped.
- Authorisation ([mod-303](../../mod-303-authorization-and-policy-as-code-for-agents)) — shipped.
- Tool use ([mod-304](../../mod-304-tool-use-and-mcp-governance)) — enterprise MCP registry shipped.
- Lifecycle ([mod-305](../../mod-305-agent-lifecycle-governance)) — shipped; `preparation_steps` back-fill incomplete (known gap).
- Oversight ([mod-306](../../mod-306-human-in-the-loop-and-delegation)) — CIBA + step-up shipped; contestation UI in design.
- Audit ([mod-308](../../mod-308-audit-attribution-and-action-receipts)) — OTLP-GenAI pipeline shipped; action-receipts shipped.
- Incident ([mod-309](../../mod-309-agent-incident-response)) — taxonomy + revocation playbook shipped.

Team composition at exercise start:

- One `ai-agent-governance-engineer` (you) — programme owner.
- One `ai-governance-analyst` (half-time) — intake and registry.
- One `ai-risk-engineer` (shared with sibling fleet, 30% time) — safety-eval and red-team.
- The `agent-platform-engineer` function is shared across three fleets.
- The `agentic-ai-engineer` is dedicated to this fleet.
- The `ai-evaluation-engineer` is shared across three fleets.
- Council chair: organisation's Chief AI Officer or VP of Governance; convenes monthly.

## Prerequisites

- [Chapter 1 — Scope, the agent-governance programme record, and the council boundary](../01-scope-and-the-program-record.md) — the record schema and the seven control-plane surfaces.
- [Chapter 2 — The programme charter and the six operating cadences](../02-program-charter-and-cadences.md) — charter template, cadence specification format, RACI structure.
- [mod-305](../../mod-305-agent-lifecycle-governance) — intake and certification cadence anchor.
- [mod-307](../../mod-307-agent-risk-classification-and-deployment-tiering) — tier record this programme references.
- [mod-309](../../mod-309-agent-incident-response) — incident taxonomy the incident-review cadence consumes.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-01-program-charter-and-cadence/`:

1. **`charter.yaml`** — the complete charter block (purpose, owner, scope, success criteria, trigger set) per chapter 2's template.
2. **`raci.yaml`** — the six-function RACI with at least the 13 load-bearing-activity rows from chapter 2's template, plus any fleet-specific rows (e.g., Zendesk-specific vendor renewal if your scenario version adds one). Every row has a version date.
3. **`cadences/`** — one YAML file per cadence:
   - `01-intake.yaml`
   - `02-certification-gate.yaml`
   - `03-registry-maintenance-reconciliation.yaml`
   - `04-tier-review.yaml`
   - `05-incident-review.yaml`
   - `06-release-assurance-handoff.yaml`
   - `07-council-briefing.yaml`
   Each file carries the uniform cadence specification: fire rule, grace window, owner, participants, input artefacts, output artefacts, CI-gate rule, review triggers.
4. **`cadence_drift_escalation.yaml`** — the four-level escalation path (programme owner → engineering manager → VP → council chair) with the specific named individuals or role placeholders for your scenario.
5. **`programme-record.yaml`** — the composed record wrapping the charter, RACI, cadences, and escalation, plus a `signature` block (engineer stub; key documented in README; council countersign left null).
6. **`verify/schema.json`** — JSON Schema for the programme-record envelope.
7. **`verify/validate.py`** — script that:
   - validates every file against the schema,
   - enforces the CI-gate rules from chapter 2 (overdue cadence fails; missing output artefact fails; RACI older than 180 days fails),
   - prints a "Tuesday morning" report showing which cadences fire this week.
8. **`onboarding-smoke-test.md`** — a one-page "if a new engineer reads the charter, can they answer these five questions" test, with the answers that should pop out.

## Steps

1. **Read chapters 1 and 2.** Note the required fields in the programme-record schema and the uniform cadence shape.
2. **Author the charter.** Keep the `program_purpose` to one sentence. Fill `scope.in_scope` and `scope.out_of_scope` so that `out_of_scope` names at least four adjacent-function responsibilities that are NOT this programme's writ (counsel's legal determinations, platform implementation, model-risk engineering, non-agent LLM features).
3. **Build the RACI.** For each row in chapter 2's template, decide an R / A / C / I value per function. Add fleet-specific rows if your scenario needs them. A row that reads R, A to governance and I to all others is probably mislabelled — governance alone rarely has no consult relationship on an activity worth RACI'ing.
4. **Specify each cadence.** For each cadence, write the full YAML. The input-artefact and output-artefact lists must point to real module chapters (use the format `mod-xxx:NN-chapter-slug`). The grace window must be meaningfully smaller than the cadence frequency; a weekly cadence with a 7-day grace window is effectively skippable.
5. **Author the drift-escalation path.** Name the four levels; give specific-role placeholders. Explicitly state the drift-record expiry (180-day default per chapter 2).
6. **Compose the programme record.** Wrap the charter, RACI, cadences, and escalation into `programme-record.yaml`. Populate `signature` with your dev-key stub.
7. **Write the CI-gate validator.** The script must fail-loud on overdue cadences; parse `next_fire + grace_window` against `now` (for the exercise, "now" can be a fixed `--now 2026-12-01` CLI flag). Emit human-readable error messages.
8. **Write the onboarding smoke test.** Five questions a new engineer should answer from the charter alone: "What is this programme for?", "When do I run intake?", "Who do I escalate to on drift?", "Where does a signed certification bundle go?", "What fires an out-of-cycle refresh?". For each, state the answer; confirm each is directly extractable from the charter + cadences.
9. **Run the validator.** Fix every rejection until the record validates cleanly.
10. **Self-review.** Ask: would a new engineer onboard from this charter in 30 minutes? Would a council chair know which cadences are healthy from this record? Would a CI pipeline catch three weeks of cert-gate drift automatically?

## Acceptance criteria

- `verify/validate.py` exits cleanly on `programme-record.yaml`.
- The charter is ≤ 2 pages when rendered to Markdown.
- The RACI has at least 13 rows and the version date on every row is within the last 90 days.
- Every cadence carries all six specification fields (fire rule, grace window, owner, participants, input artefacts, output artefacts, CI-gate rule, review triggers).
- Every cadence's grace window is strictly less than its frequency.
- At least four `out_of_scope` entries enumerate distinct adjacent functions.
- The onboarding smoke test's five answers are each directly extractable from the charter + cadences (not from implicit knowledge).
- The signature block is present with an ES256 stub; the key is documented in the README.
- The drift-escalation path names four distinct levels with role placeholders.

## Stretch goals

- **Tuesday-morning simulation.** Extend the validator to simulate a four-week walk of the cadences with synthetic events (intake forms arriving, certification bundles clearing, one incident, one platform-change advance notice). Confirm every CI-gate trigger fires correctly.
- **Second-fleet composition.** Author a second programme record for a sibling fleet (e.g., `Billing Assist for Intercom` at tier 3). Demonstrate that the RACI and cadences compose cleanly when both are owned by the same engineer; identify where the two programmes share surfaces.
- **Compose with mod-311 crosswalk.** Take the mod-311 exercise-01 crosswalk output and link each cadence's input / output artefacts to the crosswalk rows it feeds or consumes. The result is a two-way index (cadence ↔ crosswalk cell) that an auditor can walk from either direction.
- **Programme-health slide.** Author a Markdown template for the programme-health slide ([chapter 3](../03-governance-council-pre-read-one-pager-decision-log.md)) populated from the programme record's live state at any given refresh date. The slide is auto-generated from the record, not hand-written.
- **RACI heat-map.** Visualise the RACI as a function-by-activity grid; identify any function that is "I" (informed only) on a majority of rows — it is probably mis-scoped into the programme.

## How this fits the capstone

This exercise produces the programme-record anchor for [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/). The charter and cadences authored here are the control structure under which all later project-303 artefacts (the mod-311 crosswalk, the mod-310 vendor attestation pack, the mod-309 incident playbook, the agent cards from this module's exercise-03) operate. A capstone that does not land this exercise first has no programme to compose into.

A pattern this exercise explicitly builds in: CI-gated cadence enforcement is not optional. A capstone governance package that runs on a calendar instead of in CI is a capstone whose next audit will catch the drift. The validator script lands the control.
