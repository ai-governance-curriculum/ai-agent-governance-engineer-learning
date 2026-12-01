# exercise-06: Decommission and revocation runbook

> Companion to [chapter 7 — Decommission and revocation runbook](../07-decommission-and-revocation-runbook.md).

**Estimated effort:** 2 hours

## Objective

Produce a complete, testable decommission runbook for `support-triager-01` and execute a scripted end-to-end dry-run that simulates the owner-initiated retirement. The deliverable is (a) the runbook document with per-surface procedures and receipt templates, (b) the scripted dry-run that exercises every stage against a set of fictitious endpoints, (c) a signed decommission bundle that would pass the chapter-7 finalisation check, and (d) a short *incident-mode* delta describing what changes if the trigger is an incident instead of a voluntary retirement.

The point is to confront the full six-surface teardown before a real retirement forces the issue — and to confront the audit-retention-transfer step that is the usual silent failure.

## Scenario

`support-triager-01` has been running happily for four months. The product owner announces that the successor `support-triager-02` has shipped and `-01` is deprecated; a retirement is scheduled for 2027-03-15. You now author and dry-run the decommission.

Surfaces from the SoR state:

- OAuth client registered with the AS: `agent-support-triager-01`.
- SCIM targets from exercise-04: Zendesk, Snowflake, Slack-support (72h grace).
- MCP registry entries: `zendesk-mcp`, `product-catalog-api`.
- Policy bundle rules: `bundles/support-triager-01@v2` contains agent-specific rules.
- Audit stream: `otel://genai-stream-prod` + `s3://audit-receipts/support-triager-01/`, operational retention 30 days, audit retention 730 days.
- Model-garden assignment: Anthropic Opus 4.x family, dedicated throughput reservation of 30%.

For the incident-mode delta, construct a scenario where `support-triager-01` has been compromised via an indirect-prompt-injection path (constructed; do not implement). The incident commander orders emergency decommission.

## Prerequisites

- Chapter 7 read carefully — the six surfaces, the per-surface procedure, the teardown bundle shape, incident-mode deltas, failure modes to design against.
- Exercises 3, 4, 5 complete — the readiness record, the SCIM targets, and the credential policy are all referenced.
- Skim [RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009) for OAuth 2.0 token revocation and [mod-303 chapter 8](../../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) on CAEP.

## Deliverables

Place under `project-302/.../exercise-06/`:

1. **`runbooks/support-triager-01/decommission.md`** — the agent-specific runbook. Follow chapter 7's template exactly; populate the per-surface procedures with concrete values (AS endpoint, SCIM target base URLs, PDP endpoint, audit bucket). Include a `pre_flight` block and a `post_decom_review` block.
2. **`schemas/teardown-receipt-*.schema.json`** — one JSON Schema per receipt type (oauth, scim, mcp, policy, retention, model-garden). Each must include signer identity, timestamp, and the surface-specific fields from chapter 7.
3. **`sim/`** — the scripted dry-run in your language of choice. The simulation drives the six stages in order, producing one signed receipt per stage. Model the Slack 72h grace by advancing a simulated clock and producing a *second* follow-up receipt after the hard delete.
4. **`bundles/support-triager-01.decommission.json`** — the signed decommission bundle assembled from the receipts, matching chapter 7's bundle example. All three signatories.
5. **`drills/incident-mode-delta.md`** — a short write-up (≤ 1 page) describing:
   - What changes vs the happy-path runbook when the trigger is an incident.
   - Which specific invariants tighten: audit retention is frozen before anything else; SLOs tighten to tier-1 regardless of nominal tier; signatories expand with an incident commander.
   - The sequence of actions in the first fifteen minutes of an incident-mode decommission.
6. **`README.md`** — max 300 words — explain:
   - Which surface in your opinion is the hardest to prove is complete, and how your receipt format forecloses the ambiguity.
   - How your runbook handles a target refusing to delete (e.g., a vendor legal hold on Slack).
   - What post-decom-review question you would ask that is specific to agents (as opposed to generic microservice decommissions), and why.

## Steps

1. **Fill the runbook template first.** Every stage must have concrete endpoints and values; "TBD" anywhere is a failure.
2. **Author the six receipt schemas.** Each receipt is the only evidence that surface was actually torn down; schemas guard against omission.
3. **Write the simulation.** Advance a simulated clock; produce each receipt in order; the Slack grace must produce two receipts (soft-delete, then hard-delete 72h later).
4. **Assemble the bundle.** Collect all receipts, sign with three signatories, produce the chapter-7 bundle.
5. **Author the incident-mode delta.** Keep the stage list the same; change the clock and the signatories.

## Acceptance criteria

- The runbook has no `TBD` strings. Every value is concrete.
- Six schemas validate the six receipts; each schema encodes the chapter-7 required fields.
- Simulation produces six receipts in the correct order and the retention-transfer stage precedes the `decommissioned` status.
- Slack produces two receipts (soft-delete and hard-delete after 72h).
- The bundle has three signatories — governance engineer, governance analyst, DPO — and includes the `post_decom_review_scheduled_at` field.
- Incident-mode delta explicitly describes retention freeze, SLO tightening, and signatory expansion.
- Your `README.md` explicitly answers the three questions.

## Stretch goals

- Add a seventh surface specific to your org (secrets-manager binding; data-catalogue owner; CMDB CI; ServiceNow AI Control Tower row). Extend the runbook, the schemas, the simulation, and the bundle to carry it.
- Produce a *renewal-vs-decommission* gate: a small decision procedure that, given an agent approaching certification expiry and lacking a scheduled renewal, decides within 24 hours whether to escalate for renewal or auto-trigger decommission. Output includes the rationale.
- Produce an auditor-facing rendering of the decommission bundle as a one-page Markdown document with every digest printed and every receipt URL resolved. No handwriting; mechanical transform from the bundle.

## How this fits the capstone

This exercise completes the lifecycle slice of `project-302`. The six exercises together — intake, certification, readiness, SCIM provisioning, credential rotation + break-glass, decommission — compose into the `project-302` lifecycle submission for `support-triager-01` (and, with the schemas reused, the other project-302 agents).
