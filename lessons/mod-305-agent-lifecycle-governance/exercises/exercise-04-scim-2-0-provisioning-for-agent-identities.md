# exercise-04: SCIM 2.0 provisioning for agent identities

> Companion to [chapter 5 — SCIM 2.0 provisioning of agent identities](../05-scim-2-0-provisioning-for-agent-identities.md).

**Estimated effort:** 3 hours

## Objective

Design and dry-run the SCIM 2.0 provisioning plane for `support-triager-01` across a multi-target downstream set. The deliverables: the agent-extension schema, the agent's target set, a connector-neutral specification of the provisioning and reconciliation behaviours, and a scripted dry-run that simulates provisioning, drift detection, drift correction, and deprovisioning against three downstream SaaS targets.

The point is to keep the agent system-of-record authoritative and to make decommission propagation mechanical rather than hopeful.

## Scenario

`support-triager-01` has passed readiness (exercise-03). It must now provision into:

- **Zendesk** — the agent needs a service-agent account in a specific group with `tickets:read` and `tickets:comment` role.
- **Snowflake** — read-only access to the `PRODUCT_CATALOG` schema for enriched summaries.
- **Slack-support** — bot-user account in the `#support-triage-internal` channel for status output; 72-hour grace on decommission to allow in-flight messages to settle.

Platform state (constructed for the exercise; do not run real SCIM calls):

- A fictitious SoR exposes `POST/GET/PATCH/DELETE /Users` with the agent extension. Base URL `https://agent-sor.local/scim/v2/`.
- Each downstream speaks SCIM; dialect quirks (constructed):
  - Zendesk strips the `externalId` on returned resources. You must store the per-target `id` in your own mapping.
  - Snowflake returns 200 on soft-delete but requires a second `PATCH {active: false}` → `DELETE` sequence for hard delete.
  - Slack returns the agent account with `userType: "bot"` where SCIM expects `non-human`.

## Prerequisites

- Chapter 5 read carefully — extension schema, target-set model, propagation failure modes, reconciliation discipline.
- Exercise-03's NHI item available as the source of the SPIFFE ID.
- Skim [RFC 7643](https://datatracker.ietf.org/doc/html/rfc7643) sections 4.1 and 4.3 (User and Group resource), and [RFC 7644](https://datatracker.ietf.org/doc/html/rfc7644) sections 3.3–3.5 (CRUD).

## Deliverables

Place under `project-302/.../exercise-04/`:

1. **`schemas/agent-extension.scim.json`** — the SCIM 2.0 extension schema for the agent, following RFC 7643's schema-definition shape, with URI `urn:ietf:params:scim:schemas:extension:agent:2.0:Agent`. Fields: the mandatory set from chapter 5 plus any additions your organisation requires.
2. **`target-set/support-triager-01.yaml`** — the agent's target set with per-target endpoint, scope-granted-on-create, grace hours, and dialect notes.
3. **`connectors/`** — a connector-neutral specification (not real code against real APIs) for each of the three targets. Each specification is (a) the SCIM request-response shape for Create/Read/Update/Delete, (b) the dialect quirks and the shim behaviour, (c) the per-target reconciliation query (list-and-diff shape).
4. **`sim/`** — a scripted dry-run in your language of choice that simulates:
   - *Provision*: SoR issues `POST /Users` to all three targets; each returns the constructed shape; the connector stores the mapping; reconciliation confirms all three.
   - *Drift*: Slack admin flips the account to `active: false` out-of-band. The reconciler detects, resets, and logs a drift finding.
   - *Deprovision (owner-initiated)*: SoR issues `DELETE /Users/{id}` to all targets with per-target grace. Receipts collected. Slack delays per grace.
   - *Deprovision (incident-initiated)*: same, but grace is bypassed because the trigger is an incident. Audit retention is frozen (record the freeze, do not actually implement freezing).
5. **`drills/dialect-shim-snowflake.md`** — a short write-up (≤ 1 page) describing the Snowflake soft-delete-then-delete shim, the ordering invariants it depends on, and what fails if the shim is reversed.
6. **`README.md`** — max 300 words — explain:
   - How your reconciler decides between "reset downstream to SoR" and "accept drift back into SoR" for the Slack mute case, and why that choice is tier-appropriate.
   - One thing you would insist on from a future SaaS vendor's SCIM endpoint that would simplify the plane here.
   - Why the SoR is the authoritative source — stated in one sentence that would survive translation to a legal document.

## Steps

1. **Draft the extension schema and the target set first.** Every connector consumes both; drift in either rots the plane.
2. **Specify the dialect quirks per target before writing simulation code.** The quirks are what the shim defends against.
3. **Write the simulation.** Provision happy-path → inject drift → reconcile → deprovision happy-path → deprovision incident-path. Produce one JSONL log per target with Create/Read/Update/Delete records.
4. **Validate receipts.** Every operation must produce a receipt the chapter-7 decommission bundle would read.

## Acceptance criteria

- Extension schema conforms to RFC 7643 section 7 (schema definitions).
- Target set lists all three targets with grace rules; Slack's grace is 72h as specified.
- Simulation produces a reconciliation report that correctly surfaces the Slack drift and applies the configured action.
- Deprovision simulation produces one signed receipt per target with per-target timing.
- The incident-path deprovision records a retention freeze (even if the exercise does not implement freezing itself) and tightens the SLO to tier-1.
- Dialect shims correctly handle the three quirks listed; the Snowflake shim's order is documented.
- Your `README.md` explicitly answers the three questions.

## Stretch goals

- Add a fourth target that does NOT support SCIM (e.g., a legacy internal tool). Design a SCIM-shaped connector that produces receipt-equivalent output while using the vendor's bespoke provisioning API. Document the extra risk.
- Implement `/Bulk` for the SoR's provisioning operations: one `POST /Bulk` request fans out to all three targets. Produce a BulkResponse shape per RFC 7644 section 3.7.
- Design a per-target *drift budget* metric and surface it on a mock dashboard: drift findings per target per week, with a threshold that triggers a drift-RCA.

## How this fits the capstone

This exercise produces the provisioning plane for `support-triager-01` in `project-302`. The next exercise ([exercise-05](exercise-05-credential-rotation-and-break-glass-policy.md)) adds the credential-rotation underneath, and [exercise-06](exercise-06-decommission-and-revocation-runbook.md) consumes this exercise's deprovision receipts into the decommission bundle.
