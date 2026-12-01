# exercise-05: Deadman-switch and kill-switch design

> Companion to [chapter 5 — Deadman switches and kill switches](../05-deadman-switches-and-kill-switches.md).

**Estimated effort:** 2 hours

## Objective

Design, specify, and codify the deadman-switch and kill-switch machinery for a specific agent, including the trigger set, the suspension side-effects, the fail-closed watchdog, the post-firing review workflow, and the signed artefacts each stage produces. Then run a tabletop exercise against three deliberately-adversarial scenarios to prove the design is complete.

The emphasis is on demonstrating the system *fails closed* and leaves a reconstructable audit trail even when the firing turns out to be a false positive.

## Scenario

For `billing-assist-01` (tier-2), design the deadman machinery with:

- Agent's declared fence: `mcp://zendesk/*`, `mcp://stripe/refund`, `mcp://pricing/query`.
- Agent's declared operating budget: €5,000 refund spend / day; 20,000 model tokens / minute; 500 tool calls / hour.
- Owner: finance-engineering.
- Governance-review queue: `governance-review-tier2`, staffed 06:00–22:00 UTC Monday–Friday, 72h out-of-hours SLA.

Also design the kill-switch artefact format and the post-hoc review that mandatory-follows any exercise of the kill-switch.

## Prerequisites

- Chapter 5 of this module — the five trigger classes, the suspension mechanism, fail-closed design, the post-firing review.
- [mod-304 chapter 2](../../mod-304-tool-use-and-mcp-governance/02-mcp-authorization-flow-trace.md) — the MCP log that feeds the unexpected-tool-usage trigger.
- [mod-303 chapter 8](../../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) — the CAEP propagation substrate used by the suspension side-effects.
- [mod-305 chapter 6](../../mod-305-agent-lifecycle-governance/06-credential-rotation-and-break-glass.md) — the credential-side of break-glass, which composes with this exercise's kill-switch.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-05-deadman/`:

1. **`triggers/`** — one file per trigger, each specifying the signal source, the exact condition that fires it, the threshold value, and the signal-to-firing latency budget:
   - `trigger-1-unexpected-tool.yaml`
   - `trigger-2-scope-drift.yaml`
   - `trigger-3-policy-deny-spike.yaml`
   - `trigger-4-cost-spike.yaml`
   - `trigger-5-explicit-kill-switch.yaml`
2. **`schemas/suspension-record.schema.json`** — JSON Schema (draft 2020-12) for the suspension record matching chapter 5. Required fields: trigger block, side-effects block (OAuth revocations per endpoint, CAEP events, SCIM patches, framework signal), `effective_within_seconds`, `post_firing_review_queue`, `review_due_by`, signature.
3. **`schemas/kill-switch.schema.json`** — JSON Schema for the kill-switch artefact: issuer identity and role, authority citation, reason code, target (agent / tier / fleet / use-case), signature.
4. **`policies/deadman.rego`** — at least eight Rego rules:
   - One per trigger (five rules) that evaluates the signal condition.
   - Deny rule: a suspension record missing an SLA-timestamp.
   - Deny rule: a suspension that does not include an SCIM `active: false` patch across every provisioned target.
   - Deny rule: a kill-switch that targets an Article 22-opt-out subject's agent in a way that would re-enable processing.
5. **`watchdog/`** — the specification of the fail-closed watchdog: the heartbeat interval, the missed-heartbeat threshold, the default-suspension scope (which tiers are suspended when the pipeline is declared down), and the human-paging path when the watchdog itself fires.
6. **`post-firing-review/template.md`** — the three-part review template (triage within SLA, root-cause analysis within 24h for tier-1/2, trigger-set tuning entry) with the specific evidence links the reviewer must pull.
7. **`tabletop/`** — three scenario walkthroughs. For each: the triggering event, the firing, the side-effects as they occur, the review decision, and whether the trigger-set should change as a result:
   - **TT-1 (true positive):** on 2026-12-15 at 13:12:04, the agent calls `mcp://vault.example.com/secrets.read` due to a prompt-injection in Zendesk ticket ZD-5102. Expected outcome: suspension, confirmed at review, policy amendment denies `mcp://vault.*` for all tier-2 agents.
   - **TT-2 (false positive):** on 2026-12-16 at 02:00, token-usage spike fires the cost trigger because of a rare but legitimate end-of-month batch reconciliation. Expected outcome: suspension, reverted at review, threshold revised to accommodate the batch window.
   - **TT-3 (pipeline failure):** on 2026-12-20 at 09:10, the MCP log ingest stops delivering events. Two heartbeats missed. Expected outcome: pipeline-down event, tier-1 and tier-2 agents suspended by default, operations team paged, root cause found to be a Kafka topic rebalance, ingest restored within 20 minutes, policy delta on the ingestor's SLO.
8. **`README.md`** — a 400-word write-up explaining:
   - Why your design would fail closed if the policy-deny signal pipeline broke, and specifically what happens to in-flight agent sessions during the fail-closed period.
   - How the kill-switch's two-signature requirement interacts with the standard approval-gate dual-control. (Hint: break-glass co-signer is from a different authority chain, see [chapter 7](../07-override-hierarchy-and-post-hoc-review.md).)
   - Which of the three tabletop scenarios would produce an Article 73 serious-incident report and why.

## Steps

1. **Design each trigger.** Signal source → condition → threshold → latency. Tight thresholds trade false negatives for false positives; loose thresholds do the reverse. Pick knowingly; document the trade-off.
2. **Author the suspension-record schema.** The schema is the receipt of the firing. It must be rich enough that an auditor reading one record understands what happened and why.
3. **Author the kill-switch schema.** Every kill-switch must be signed; every kill-switch must cite an authority; every kill-switch must have a reason code.
4. **Write the Rego policy.** Each trigger becomes a rule; the deny rules make the suspension record itself checkable.
5. **Specify the watchdog.** This is the hardest piece to design well — the watchdog must not itself depend on the pipeline it is monitoring, and the default-suspension scope must be scoped sanely (suspending tier-4 agents on a Kafka hiccup produces more incident noise than signal).
6. **Draft the post-firing review template.** The template's structure is the determinant of the review's quality; vague templates produce vague reviews.
7. **Run the three tabletop scenarios.** For each, write the actual signed artefacts as they would land: suspension record, SSF events, SCIM patches, post-firing review report. For TT-3 the watchdog event is the signed artefact.
8. **Red-team.** Pick the role of an operator who wants to suppress the deadman for a specific agent. Can your design accommodate without breaking the fail-closed property? (The answer should be "yes, with documented justification and an expiration.")

## Acceptance criteria

- Every trigger file names its signal source, condition, threshold, and latency budget. No trigger is vague about any field.
- The suspension-record schema validates all three tabletop-scenario records. It rejects three deliberately-malformed variants (missing SLA, missing SCIM target, missing signature).
- The kill-switch schema requires issuer role, authority citation, reason code, and signature. A kill-switch missing any of these is rejected.
- All eight Rego rules pass on valid inputs and fail on invalid inputs; test inputs are in `tests/`.
- The watchdog specification includes (a) the heartbeat mechanism, (b) the missed-heartbeat threshold, (c) the default-suspension scope, (d) the paging path, (e) the recovery criterion.
- Each tabletop scenario produces: a trigger log, a suspension record, the side-effects performed with per-endpoint evidence, a post-firing review report with findings and action, and (for TT-3) a watchdog event.
- The README explicitly addresses the three questions and cites specific artefact fields.

## Stretch goals

- Implement the trigger evaluator as code — a small service that consumes a mock MCP log stream, PDP deny stream, and cost stream, and emits suspension records when conditions fire. Deploy with a compose file.
- Add a fourth tabletop (TT-4): a regulator-initiated kill-switch during an ongoing user-approved action. Specify what happens to the in-flight CIBA request and how the post-hoc review handles the regulator's authority.
- Add a *kill-switch simulator* — a CLI that generates valid kill-switch artefacts for testing, with a `--mode fire` flag that actually invokes the suspension machinery against a staging agent.

## How this fits the capstone

This exercise produces the deadman machinery for every agent in `project-302` and the kill-switch specification referenced by [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) for its emergency-access playbook. The suspension records feed [mod-308](../../mod-308-audit-attribution-and-action-receipts) and the Article 72 post-market stream.
