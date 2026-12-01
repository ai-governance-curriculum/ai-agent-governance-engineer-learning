# exercise-02: Action-receipt schema authoring

> Companion to [chapter 2 — The action-receipt schema](../02-action-receipt-schema.md).

**Estimated effort:** 3 hours

## Objective

Author the full action-receipt schema (JSON Schema plus a sample signed instance), produce a signed receipt for one high-consequence action by the running `billing-assist-01` example, and tamper the receipt in four controlled ways to confirm every tamper is caught by the integrity checks from [chapter 2](../02-action-receipt-schema.md) and the chain-verify routine from [chapter 3](../03-immutable-audit-logs.md).

The deliverable is the exact receipt shape a PEP writes at admission — not a sketch.

## Scenario

Continue with `billing-assist-01` (tier T2) from the running example. The agent has proposed a €250 refund to Acme Billing Ltd for ticket ZD-4418. Two approvers (Carol — refund-ops-lead, desktop web; Dan — finance-manager, mobile push) approved under cross-modal discipline with a 15-second minimum-read cooldown ([mod-306 ch 4](../../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md)). The policy bundle version in force is `bundle-2026.12.1`; the policy decision was `allow_after_approval` with the rule `tier.T2.refund.>200eur.requires_approval` matched.

Alice (`alice@company.com`) had granted delegated action consent on 2026-11-18 to the billing-assist fleet (consent receipt `cr-11K9MZ4Q7XJ8B2`); no GDPR Article 22 opt-out is in place for her. The DPoP key thumbprint at admission matched the token's `cnf.jkt`. The signing key is `pep-signing-2026-11` held in KMS.

If prior exercises or module artefacts are unavailable, stub the referenced records (consent receipt, approval receipt, policy decision span) and record the stubs in the README.

## Prerequisites

- [Chapter 2](../02-action-receipt-schema.md) — the eight-block shape, the content-addressing discipline, the PEP-as-signer rule, two-phase emission.
- [Chapter 3](../03-immutable-audit-logs.md) — the hash-chain and the canonical-JSON rule for signature input.
- [Chapter 5](../05-jwt-act-may-act-claim-flow.md) — the claim-to-field mapping; this exercise consumes the receipt's identity and scopes blocks from the hypothetical JWT.
- The telemetry profile from [exercise-01](exercise-01-opentelemetry-genai-schema-review-and-extension.md). This exercise's receipt must satisfy that profile.
- [Chapter 2 of mod-306](../../mod-306-human-in-the-loop-and-delegation/02-consent-capture-architecture.md) and [chapter 4 of mod-306](../../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md) — consent and approval receipt shapes.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-02-action-receipt/`.

1. **`schema/action-receipt.schema.json`** — a JSON Schema (draft 2020-12) that validates one action receipt. Enforce:
   - All eight blocks present (`intent`, `action`, `identity`, `scopes`, `resource`, `consent`, `policy_decision`, `tool_output_chain`) plus envelope (`receipt_id`, `schema_version`, `emitted_at`, `signature`).
   - `receipt_id` is a ULID or UUIDv7.
   - `action.input_hash` and `action.output_hash` match the pattern `^sha256:[0-9a-f]{64}$`.
   - `identity.delegation_chain` is a non-empty array of agent subject identifiers; for a tier ≤ 2 receipt it contains at least one element.
   - `identity.cnf.jkt` is a base64url string of length 43 (SHA-256 thumbprint).
   - `policy_decision.bundle_hash` is a `sha256:` hash; if `policy_decision.outcome == "allow_after_approval"`, the `approval` sub-block is required with at least two approvers if `cross_modal == true`.
   - `consent.gdpr_a22_opt_out` is boolean; if `true` and `action.tool.type` is in the automated-decision-making class list, the receipt is rejected at schema time.
   - `signature.alg` is an asymmetric algorithm (ES256, PS256, EdDSA); HMAC / `none` are rejected.
2. **`receipts/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json`** — the full signed receipt for the €250 refund. All eight blocks populated with content consistent with the scenario above.
3. **`signing/canonicalise.py`** (or an equivalent in your tooling language) — a small utility that:
   - Reads a receipt JSON.
   - Produces the RFC 8785 JCS canonical form.
   - Returns the SHA-256 hash of the canonical form.
   - Signs the hash with an ES256 KMS reference or a local stub key, producing the `signature.value` field.
4. **`tamper/`** — four tampered variants of the receipt plus a `tamper-report.md` describing each:
   - `receipt-tamper-1-amount.json` — change `action.effect.account_debit_eur` from 250 to 500.
   - `receipt-tamper-2-approver-identity.json` — swap one approver's `sub` to a distinct identity.
   - `receipt-tamper-3-bundle-hash.json` — replace `policy_decision.bundle_hash` with a different value.
   - `receipt-tamper-4-chain-reordering.json` — resequence the records inside the `tool_output_chain` so step 3 appears before step 1.
5. **`verify.py`** — a script that:
   - Validates each receipt against `action-receipt.schema.json`.
   - Re-canonicalises each receipt and verifies the `signature.value` using the recorded public key.
   - Prints a pass/fail per receipt with the specific property that failed.
6. **`README.md`** — a 400-word maximum rationale explaining:
   - Which block's absence would be the most damaging to downstream regulator queries, and why.
   - Which of the four tampers is the hardest to catch *without* the signature, and what structural check alone could catch it.
   - How the `tool_output_chain` block protects reproducibility (chapter 4) — specifically for the running refund example.

## Steps

1. **Draft the schema.** Start from the eight-block spec in [chapter 2](../02-action-receipt-schema.md); enumerate required and optional sub-fields per block.
2. **Author the sample receipt.** Fill in the fields for the running `billing-assist-01` refund scenario. Hash and content-hash discipline matters — use consistent `sha256:` prefixes; populate `effect` as a structured summary, not a free-form string.
3. **Canonicalise and sign.** Build or import a JCS canonicalisation helper. Sign the SHA-256 of the canonical bytes with an ES256 KMS reference or stub key. Record the `kid` and the public key next to the exercise.
4. **Validate the well-formed receipt.** Run `verify.py receipts/rec-01HAZ...json`. Expect pass. If it fails, correct the receipt before proceeding — do not relax the schema.
5. **Produce the four tampers.** Apply each tamper to the well-formed receipt without re-signing. The signatures should now mismatch; the schema should still accept the amount, identity, and bundle-hash tampers (because the schema doesn't know what the "right" values are) but the signature verification should fail on every tamper.
6. **Enhance the schema to catch tamper-4 structurally if possible.** The chain-reorder tamper does not change any field's shape; the signature catches it only via the canonical form's byte-sequence change. Add a cross-check rule that requires `tool_output_chain[*].step` to be strictly increasing and starting at 1. Confirm the enhanced schema rejects tamper-4 *before* signature verification.
7. **Document the tamper report.** For each tamper: which checker caught it (schema, signature, both); what the detection latency would be in production; what the remediation would look like.

## Acceptance criteria

- `action-receipt.schema.json` is a valid JSON Schema and enforces every rule listed.
- `rec-01HAZ...json` validates clean and its signature verifies.
- Each of the four tampered variants fails the composite check — signature mismatch on all four; schema mismatch on at least tamper-3 and tamper-4 (after the schema enhancement).
- `verify.py` prints the specific property that failed per receipt, not just a boolean.
- `tamper-report.md` names the detection mechanism and the mitigation per tamper.
- The README answers the three questions.

## Stretch goals

- Implement the two-phase receipt emission: write the admission-time receipt with `action.effect` empty, then write the completion-time receipt with `action.effect` populated and a new signature. Store both; have the verify script accept the two-record-per-action pattern and confirm they reference the same `receipt_id`.
- Add a schema rule that enforces jurisdictional restrictions — for a receipt whose `resource.jurisdiction` includes `EU`, require the `consent.consent_type` to be one of the GDPR-compliant consent-mode enumerations.
- Produce a receipt for a *failed* action (the tool admitted but the bank API returned an error). Confirm the schema admits the shape with `action.effect.failure_reason` populated and `action.output_hash` pointing at the error payload.

## How this fits the capstone

The receipt is the attribution artefact every subsequent chapter composes with. Exercise-03 stores it in the hash-chained log and tests tamper detection across the chain; exercise-04 includes it in the reproduction bundle; exercise-05 populates its identity and scopes blocks from a worked three-hop JWT flow. The receipt schema here is the single contract downstream consumers target.
