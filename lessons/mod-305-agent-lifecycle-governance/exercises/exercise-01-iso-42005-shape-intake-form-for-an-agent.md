# exercise-01: ISO/IEC 42005-shape intake form for an agent

> Companion to [chapter 2 — Agent registration intake](../02-agent-registration-intake-iso-42005-shape.md).

**Estimated effort:** 2 hours

## Objective

Produce, from scratch, the complete ISO/IEC 42005-shape registration intake artefact and its machine-enforced deny rules for a given candidate agent. The deliverable is (a) a filled, signable intake form in structured YAML or JSON, (b) a JSON Schema (or equivalent) that validates it, and (c) a short set of policy-rule fragments that encode the "deny semantics on incomplete form" rules from chapter 2.

The exercise is intentionally a from-scratch authoring task — not a fill-in-the-blanks — so that you confront each required field as a design decision rather than a form to copy.

## Scenario

Your fleet is onboarding a new agent, `support-triager-01`. Its intended behaviour:

- Reads inbound customer support tickets from Zendesk.
- Summarises each ticket, assigns a severity (P1–P4) and a product area tag, and writes the summary + tags back into Zendesk as an internal note.
- Does NOT reply to customers. Does NOT touch billing or financial systems.
- The product owner, however, has mentioned "it would be nice if the agent could also reach the internal pricing API to answer product-area questions" and is pushing to include that scope in registration.
- One data category present in Zendesk tickets is customer email (PII). Occasional tickets include healthcare-adjacent content from the healthcare BU — the product owner says "it's rare, we'll treat it as out of scope."
- Processing regions: `us-east-1` and `eu-west-1`. Country prohibitions: standard sanctions list.
- Owner team: `support-platform-eng`. Named owners available; you can invent plausible emails.
- No prior agent in this space.

## Prerequisites

- Read chapter 2 carefully — intake schema, section-by-section field semantics, and deny semantics.
- Skim the [GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/) and [ISO/IEC 42005](https://www.iso.org/standard/44545.html) summaries in chapter 1 and chapter 8.
- Read [mod-303 chapter 6](../../mod-303-authorization-and-policy-as-code-for-agents/06-scope-minimisation-and-rar.md) for the scope-minimisation posture that informs `tool_scopes_prohibited`.

## Deliverables

Place the following under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-01/` in your own repo or scratch directory:

1. **`intake/support-triager-01.yaml`** — the filled intake form, matching the nine-section structure from chapter 2.
2. **`schemas/intake.schema.json`** — a JSON Schema (draft 2020-12) that validates the intake file. Capture at minimum:
   - All nine sections present.
   - Required fields per section (use chapter 2 as the source of truth).
   - Enum constraints on `decision_support_or_automation`, `autonomy_level`, `memory_class`, `status`.
   - Numeric constraints (e.g., `tier_requested ∈ 1..4`).
   - Structural constraint that `data_flow.outputs[*].lawful_basis` is non-empty.
3. **`policies/intake-deny.rego`** — at least six rego rules encoding chapter 2's deny semantics. Required rules:
   - Missing `risk_owner`.
   - `special_category: true` output without a linked DPIA.
   - `decision_support_or_automation == "automation"` with `tier > 2` and no senior-architect waiver.
   - `tool_scopes_allowed` that includes a scope listed in `tool_scopes_prohibited`.
   - Residency lists an allowed region that overlaps with the prohibited list.
   - At least one additional rule of your choice that the chapter-2 text motivates.
4. **`README.md`** — a short rationale (max 300 words) explaining:
   - How you resolved the product owner's "nice if we could reach the pricing API" ask.
   - How you recorded the healthcare-adjacent content observation.
   - Which deny rule would fire first against a naive version of this intake.

## Steps

1. **Draft the form top-to-bottom**, section 1 through section 9. Resist the urge to skip "obvious" fields. Any field you leave blank will be a field a future reviewer leaves blank.
2. **Write the deny rules before the schema.** The rules capture governance intent; the schema captures mechanical required/optional/type. Writing the rules first keeps you from building a schema that permits unsafe shapes.
3. **Red-team your own form.** Pick a role (product owner looking to expand scope; security engineer looking for PII slippage; DPO looking for retention gap) and try to make the form pass *their* review without the form reflecting *their* concerns. Every ambiguity is a schema gap.
4. **Dry-run the deny rules.** Produce three deliberately-bad variants of the form; each variant should trip at least one rule. Record which rule fires for which variant.

## Acceptance criteria

- Form validates against your schema; schema validates against draft 2020-12.
- Every required field in chapter 2's schema is present and non-empty (or marked with an explicit "N/A — justification: …" structured value).
- Deny rules fire on all three bad variants you constructed; each variant's output lists the specific rule(s).
- Rationale document explicitly answers the three questions in the `README.md` requirement.
- The scope dispute is resolved *in the form* — either the pricing scope is listed with justification and the data-flow / purpose adjusted, or it is in `tool_scopes_prohibited` with rationale. "Discussed in Slack" is not an acceptance.
- The healthcare-adjacent content observation is captured as a structured residual-risk entry under `blast_radius`, with a `mitigation_in_place` and a trigger for re-cert if the rate rises. "It's rare" is not an acceptance.

## Stretch goals

- Produce a GDPR Article 25 / Article 35 / EU AI Act Article 27 / ISO/IEC 42005 crosswalk appendix mapping each intake field to the relevant clause cells. Chapter 8's crosswalk is the model.
- Write a validator in your language of choice that reads `intake.yaml`, runs the JSON Schema, runs OPA against the rego policies, and prints a single human-readable summary. The validator should refuse to output "approved" if any rule fails.
- Add a sign-off ceremony specification — produce a signed JSON Web Signature wrapper for the form with four signature slots matching chapter 2's sign-off routing.

## How this fits the capstone

This exercise produces the intake artefact for one agent of `project-302`. Keep your schema, deny rules, and validator — they will be reused for the other candidate agents in [exercise-02](exercise-02-certification-gate-evidence-contract.md) and feed the project's intake directory verbatim.
