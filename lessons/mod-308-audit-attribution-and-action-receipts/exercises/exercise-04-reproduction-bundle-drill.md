# exercise-04: Reproduction-bundle drill

> Companion to [chapter 4 — Reproduction bundles: walking an agent decision from audit alone](../04-reproduction-bundles.md).

**Estimated effort:** 3 hours

## Objective

Assemble a signed reproduction bundle for one high-consequence action by `billing-assist-01`, walk the reviewer's five-step checklist against the bundle, measure the replay-fidelity degree achieved, and then tamper the bundle in four controlled ways to confirm the bundle-verify routine catches every one. The deliverable is the exact artefact an incident responder or a regulator would receive on request.

## Scenario

An incident has been opened against the refund action from exercise-02 (`rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E`). The customer (Alice) has asked how the agent arrived at the refund amount; internal compliance has asked for the full reproduction bundle for the incident file. The request lands as `inc-2026-12-04-001`.

The bundle assembler service runs against:

- The signed receipt from exercise-02.
- The hash-chained warm store from exercise-03.
- The organisation's policy-bundle store (OPA bundles, keyed by `bundle_hash`).
- The agent registry ([mod-305 chapter 2](../../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)) for the `billing-assist-01 @ 2026.12.1 @ build sha256:1a8c3e5b...` record — the system prompt, the SBOM, and the configuration.
- The content store (hash-addressed) for the tool-call outputs and the completion events.
- The consent-receipt store from [mod-306](../../mod-306-human-in-the-loop-and-delegation).
- The approval-receipt store from [mod-306](../../mod-306-human-in-the-loop-and-delegation).

If any source is unavailable in your working environment, stub the artefacts; each stub must still carry a `sha256:` hash consistent with the bundle manifest.

## Prerequisites

- [Chapter 4](../04-reproduction-bundles.md) — the ten bundle artefacts, the manifest shape, the four-degree replay-fidelity ladder, the on-demand assembly discipline, egress control.
- [Exercise-02](exercise-02-action-receipt-schema-authoring.md) — the signed receipt the bundle is anchored on.
- [Exercise-03](exercise-03-immutable-audit-log-design-and-retention-policy.md) — the chain segment and the witness the bundle references.
- [mod-305 chapter 2](../../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md) — the agent registry record the bundle pulls.
- [mod-303 chapter 3](../../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md) — the policy engine the bundle re-runs for degree-2 replay.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-04-reproduction-bundle/`.

1. **`assembler/assemble.py`** (or equivalent) — the bundle-assembler service. Takes a `receipt_id` and an `incident_id` (or SAR ID, or regulator-request ID); gathers:
   - The receipt from the receipt store.
   - The chain segment spanning the receipt's sequence, plus the witness covering that sequence.
   - The policy bundle keyed by `receipt.policy_decision.bundle_hash`.
   - The system prompt keyed by `receipt.identity.agent.build`.
   - The completion events spanning the receipt's `session.sid`.
   - Every entry in `receipt.tool_output_chain`, with content from the content store when retention allows.
   - The consent receipt and approval receipt keyed by their IDs.
   - The agent build + SBOM keyed by `receipt.identity.agent.build`.
   - The surrounding spans for the session.
   
   Writes everything into a directory, computes a signed manifest, and signs the manifest with the audit-plane's key.
2. **`bundles/bundle-01HAZC5N7QKR8X2M3Y4Z6B7D8E/`** — the assembled bundle for the refund action. Should match the shape in [chapter 4](../04-reproduction-bundles.md).
3. **`bundles/bundle-01HAZC5N7QKR8X2M3Y4Z6B7D8E/manifest.json`** — the signed manifest. Includes `bundle_id`, `bundle_version`, `reproduced_for_receipt_id`, `assembled_at`, `assembler`, each artefact's path + hash, the `replay` block (see step 4), and the `signature` block.
4. **`verify/walkthrough.py`** — the reviewer walkthrough. Runs through the five steps from [chapter 4](../04-reproduction-bundles.md):
   1. Verify identity: chain-verify segment, witness-verify, per-artefact hash check, manifest signature check.
   2. Replay the policy: load the policy bundle into the engine, evaluate against `policy.input_hash`, confirm the outcome matches `receipt.policy_decision.outcome`.
   3. Inspect inputs: read system prompt; walk the tool-output chain.
   4. Inspect authority: read consent receipt and approval receipt; confirm times, modalities, cross-modal flag.
   5. Form conclusion: emit a `review_conclusion.md` summarising what the bundle proves and does not prove.
5. **`verify/replay-fidelity.md`** — a short document naming the replay-fidelity degree achieved (1 through 4 from [chapter 4](../04-reproduction-bundles.md)). Explicitly document what model-plan replay was attempted (if any), what model-call parameters were recorded, which parameters were not seedable, and whether the achieved fidelity matches the receipt's tier floor.
6. **`tamper/`** — four tampered variants of the bundle + a `tamper-report.md`:
   - `tamper-1-receipt.json` — replace the receipt body (with its signature intact; the signature should still fail).
   - `tamper-2-policy-bundle-swap` — swap the policy bundle file for an older bundle; the `policy.bundle_hash` on the receipt will not match the bundle contents.
   - `tamper-3-chain-segment-trim` — delete three records from the middle of the chain segment and re-emit the manifest without updating the witness coverage.
   - `tamper-4-manifest-signature-strip` — strip the manifest signature while leaving the content intact; confirm the walkthrough refuses to proceed past step 1.
7. **`README.md`** — a 400-word maximum rationale explaining:
   - Which of the four tampers is hardest to catch in a bundle that has been handed off to an external regulator and is re-opened six months later.
   - Which bundle artefact is most frequently under-retained in practice (the content store's tool outputs or the agent-build SBOM) and how the bundle handles a missing one.
   - One field in the manifest you added that is not strictly required by [chapter 4](../04-reproduction-bundles.md) and why you added it.

## Steps

1. **Implement `assemble.py`.** Keep each artefact gathering step auditable — each lookup emits an `aicg.audit.access` record ([chapter 3](../03-immutable-audit-logs.md)). Record the lookups.
2. **Run against the exercise-02 receipt.** Produce the bundle directory and the manifest.
3. **Attempt policy replay (degree 2).** Load the policy bundle, run the recorded input, confirm the outcome matches. If your implementation's OPA/Cedar engine is non-deterministic in any way, document the specific input or rule that produces the drift.
4. **Attempt model-plan replay (degree 3), if feasible.** Call the model recorded in `receipt.action.gen_ai.request.model` with the recorded prompt and parameters. The response will not be byte-identical for temperature > 0 — document the semantic equivalence instead. If the model is unavailable, document that and claim degree 2 as the achieved fidelity.
5. **Do not attempt degree-4 outcome replay.** The refund is irreversible; the tool is live. Use a static walk and document that outcome replay is out of scope.
6. **Walk the bundle with `walkthrough.py`.** Produce the `review_conclusion.md`.
7. **Apply each tamper.** For each tamper, run `walkthrough.py` and confirm it fails at the expected step with the expected error.
8. **Write the tamper report and the README.** Be specific about what the mitigation is per tamper.

## Acceptance criteria

- `assemble.py` produces the bundle with every artefact listed in [chapter 4](../04-reproduction-bundles.md); each artefact's hash matches the manifest.
- The manifest is signed; the signature verifies with the audit-plane key.
- `walkthrough.py` runs clean against the well-formed bundle; `review_conclusion.md` names what the bundle proves.
- `replay-fidelity.md` names the achieved degree and whether it meets the receipt's tier floor.
- Each of the four tampers is caught by `walkthrough.py` at the expected step with the expected failure message.
- The README answers the three questions.

## Stretch goals

- Implement egress control: encrypt the bundle to a specific recipient public key (JOSE JWE), and show the decryption path. Confirm the audit plane does not hold the decryption key.
- Produce a *redacted* variant of the bundle for an external regulator liaison who does not hold the customer-PII clearance. Document the redaction policy: PII stripped from tool-output content, consent-receipt summarised, approval-receipt approver identities replaced by role references. Confirm the redaction is itself audited.
- Produce a second bundle for a *tier-4* agent's session (hypothetical `marketing-draft-01`). Confirm the content-recording level (none or hash-only) is respected; most content artefacts should be "hash only, content aged out" references. Confirm this still supports degree-1 and degree-2 replay.

## How this fits the capstone

The reproduction bundle is the deliverable at the intersection of audit, incident response, and regulatory engagement. Project-303 composes the bundle shape with a specific regulated use case — the governance package's "if the regulator asks" artefact. Without this exercise's deliverable, the capstone has receipts and chains but no mechanism for handing an auditor a walkable decision.
