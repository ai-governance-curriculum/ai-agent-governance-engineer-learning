# exercise-04: Approval-gate authoring for high-blast-radius actions

> Companion to [chapter 4 — Approval gates for high-blast-radius actions](../04-approval-gates-for-high-blast-radius-actions.md).

**Estimated effort:** 2.5 hours

## Objective

Author, from scratch, the approval-gate specifications for four distinct high-blast-radius action classes, produce the JSON Schema for the approval receipt, write the Rego policy that evaluates whether a given action triggers a gate, and demonstrate — in a mock surface or textual walkthrough — the dual-control, cross-modal, cooldown, and attention-check controls firing correctly.

The emphasis is on making the gate *measurable*: your deliverables must make it possible to answer "did the gate work for action X?" with a receipt lookup, not an interview.

## Scenario

For the `billing-assist-01` agent (tier-2), author gates for the following four action classes:

- **GATE-1: Spend over threshold** — refund > €200 via Stripe. Standard approver pool: finance-manager + agent-owner. Timeout 30 minutes; deny on elapse.
- **GATE-2: Write to production datastore** — any write to the `customer_billing_canonical` table. Approver pool: agent-operator + data-steward. Timeout 20 minutes; deny on elapse.
- **GATE-3: Outbound external communication** — any email to a customer (not an internal note). Approver pool: agent-owner + customer-success-manager. Timeout 15 minutes; deny on elapse. Cross-modal required.
- **GATE-4: Destructive-tool invocation** — any call to a tool marked `destructive: true` in the MCP registry (e.g., `mcp://stripe/refund.cancel`). Approver pool: agent-operator + governance-reviewer. Timeout 5 minutes; deny on elapse. Cross-modal required; AAL3 for both approvers.

Your gates must honour the tier matrix from [chapter 7](../07-override-hierarchy-and-post-hoc-review.md). Dual-control is the default; cross-modal is required for GATE-3 and GATE-4.

## Prerequisites

- Chapter 4 of this module — the seven gate-specification fields, the receipt schema, the automation-bias controls.
- [mod-303 chapter 3](../../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md) — the policy substrate.
- [mod-304 chapter 3](../../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md) — the tool registry's `destructive` flag.
- Exercises 01 and 02 — your HITL contract and consent receipt feed into the gate's receipt.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-04-gates/`:

1. **`gates/`** — one file per gate, named `gate-1-spend.yaml`, `gate-2-prod-write.yaml`, `gate-3-external-comm.yaml`, `gate-4-destructive.yaml`. Each gate specifies all seven fields from chapter 4: trigger, approver pool, approvers required, surface template, timeout + on-elapse behaviour, receipt schema, override rules.
2. **`schemas/approval-receipt.schema.json`** — JSON Schema (draft 2020-12) for the approval receipt matching chapter 4's structure. Enforce:
   - The approvers array has length >= `approvers_required`.
   - Approver identities are distinct (in a validator, this is a `uniqueItems` on `approver_id`).
   - If `cross_modal_required: true`, the approvers span at least two distinct `modality` values.
   - Each approver's `decision_at - render_shown_at >= cooldown_policy.minimum_read_seconds`.
   - Signature block on every approver slice and on the aggregate.
3. **`policies/gate-trigger.rego`** — at least eight Rego rules covering:
   - Gate triggers per class (four rules, one per gate).
   - Self-approval denied (agent owner cannot be in the approver slice for their own agent's gate).
   - Same-approver-twice denied in a dual-control gate.
   - Cross-modal failure denied when `cross_modal_required: true`.
   - Cooldown violation denied (approvers decided faster than the minimum read seconds).
4. **`surface/gate-render-examples/`** — a mock of the approver-facing surface for each of the four gates. Must render in plain language the scope-narrated action, the agent fingerprint, the authority chain, the current threshold state, and the primary action buttons. Include at least one attention-check pattern (named-entity confirmation or amount-digit-entry) for GATE-1.
5. **`receipts/examples/`** — three example signed receipts covering (a) a successful dual-control approval, (b) a denial with structured reasons, (c) an elapse. All three validate against your receipt schema.
6. **`tests/bias-controls.md`** — a short test plan for the automation-bias controls, with three scripted tests:
   - Approver clicks before the cooldown elapses → surface rejects → receipt not emitted.
   - Approver's attention-check answer is wrong → surface re-renders with a different variant, cooldown restarts.
   - Same person logs in on two devices and attempts to double-approve → gate denies.
7. **`README.md`** — a 400-word analysis explaining:
   - How your gate specifications satisfy Article 14(4)(b) "automation bias" — name the specific product controls.
   - How an override of GATE-1 (e.g., a director rewrites the refund amount down from €2,500 to €1,500) re-enters the gate and produces a second receipt.
   - Which of the four gates would still function correctly if the authorisation server did not support CIBA, and which require CIBA to function at all.

## Steps

1. **Author each gate spec in YAML.** Start from chapter 4's seven fields; fill in concrete values for the agent and action class. Use real approver pool names from [chapter 7's](../07-override-hierarchy-and-post-hoc-review.md) tier matrix.
2. **Draft the receipt schema.** Use chapter 4's receipt as a starting point; add the JSON Schema constraints for distinct approvers, cross-modal, cooldown satisfaction. Test with a valid example and an invalid example (same-approver-twice).
3. **Write the trigger policy.** Each gate's trigger is a Rego rule matching on action class + parameters. Write the deny rules for self-approval, duplicate approver, cross-modal failure, cooldown violation.
4. **Mock the surfaces.** Render each gate's approver-facing text. Scope narration is the single most important field; a bad narration is a failed gate. GATE-1's attention check must be concrete (e.g., "Confirm the counterparty: Acme Billing Ltd / Acme Media Ltd / Acme Consulting Ltd").
5. **Produce the three example receipts.** Validate each against the schema.
6. **Write the test plan.** Run the three scripted bias tests. Document the observed behaviour and the pass/fail criteria.
7. **Red-team.** Pick the role of an approver trying to rubber-stamp. Can you? Pick the role of an agent owner trying to approve their own agent's action. Does the gate deny?

## Acceptance criteria

- Every gate specification covers all seven fields from chapter 4 with no TBDs.
- The approval receipt schema validates the three example receipts and rejects three deliberately-broken variants (same-approver-twice, missing cross-modal, cooldown violation).
- All eight (minimum) Rego rules pass on valid inputs and fail on invalid inputs. Tests are in `tests/`.
- Each gate's surface mock explicitly renders scope-narrated text, the agent fingerprint, and the authority chain. No gate's surface shows raw JSON.
- GATE-1's surface includes an attention-check pattern — named-entity or amount-digit-entry — with the correct behaviour on wrong answer.
- The override walkthrough from the README shows the override producing a before/after record and re-entering GATE-1 with the new action.
- The test plan documents the three bias-control tests pass on the correct behaviour and fail on the incorrect behaviour.

## Stretch goals

- Implement the gate as code — a small Python/TypeScript module that reads the YAML, evaluates the Rego trigger, serves the approver surface, enforces the cooldown, signs the receipt. Not a production system; a 1-2 day stretch.
- Add a gate-metric emission step — on every gate firing, emit the elapse rate, approve rate, median read time, cross-modal satisfaction rate, self-approval attempts, override rate (per chapter 4's "operational metrics the gate must emit" section). Dashboard spec in `metrics/`.
- Add a sixth test: approver attempts to replay a previous receipt against a different action (changing the `action_hash`). Gate detects and rejects.

## How this fits the capstone

This exercise produces the four gate specifications and the receipt schema that `project-302` uses in production. The receipts you emit here feed the audit stream of [mod-308](../../mod-308-audit-attribution-and-action-receipts) when that lands; the gate specifications are referenced by the override-hierarchy artefact in exercise-06-companion materials and in [chapter 7's](../07-override-hierarchy-and-post-hoc-review.md) tier matrix.
