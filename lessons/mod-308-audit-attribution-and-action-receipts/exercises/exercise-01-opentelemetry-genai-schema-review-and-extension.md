# exercise-01: OpenTelemetry GenAI schema review and extension

> Companion to [chapter 1 — OpenTelemetry Semantic Conventions for Generative AI as the agent telemetry base schema](../01-opentelemetry-genai-semantic-conventions.md).

**Estimated effort:** 2 hours

## Objective

Produce the organisation's **pinned agent telemetry profile** — the document that names which revision of the [OpenTelemetry Semantic Conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) is in force, supplies the three organisation-local `aicg.*` events ([chapter 1](../01-opentelemetry-genai-semantic-conventions.md)), supplies the `agent.*` and `policy.decision.*` attribute vocabulary, and names the content-recording level per tier. Encode the profile as a machine-checkable JSON Schema and run that schema against both well-formed and malformed sample spans and events.

The deliverable is the schema document a platform engineer wires the collector against — not a draft, not a sketch.

## Scenario

You are writing the first revision of the audit profile for the `customer-ops` fleet. The agents in this fleet include the running example `billing-assist-01` (tier T2). The organisation has already pinned (in the mod-307 tier profile) that:

- Tier-1 agents record completion events verbatim; retention is 7 years.
- Tier-2 agents record completion events with content hashes; retention is 2 years.
- Tier-3 agents record completion events with hashes; retention is 1 year.
- Tier-4 agents record completion events with no content; retention is 90 days.

The organisation operates in the EU + US; the AS is already emitting agent JWTs per the [mod-302 chapter 5](../../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) profile.

## Prerequisites

- [Chapter 1](../01-opentelemetry-genai-semantic-conventions.md) — the span taxonomy, the `gen_ai.*` vocabulary, the three supplementary `aicg.*` events, and the peer-ownership boundary.
- The current stable revision of the [OpenTelemetry Semantic Conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/). Record the exact revision identifier in your profile document.
- [mod-307 chapter 5](../../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md) — the per-tier content-recording and retention defaults.
- [mod-302 chapter 5](../../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) — the JWT claim set the attributes derive from.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-01-telemetry-profile/`.

1. **`profile/agent-telemetry-profile.md`** — the pinned profile document. Includes:
   - The exact revision of the GenAI semantic conventions in force.
   - Each of the five span kinds (session, agent-turn, completion, tool-call, policy-decision) with its name, kind, parent rule, mandatory attributes, and content-recording policy.
   - The three `aicg.*` events (`consent.decision`, `approval.decision`, `action.receipt`) with their attribute vocabulary.
   - The content-recording matrix — tier × event type → verbatim / hash / none.
   - A documented upgrade path for revisions of the GenAI conventions.
2. **`schema/agent-telemetry.schema.json`** — a JSON Schema (draft 2020-12) that validates one serialised span or event. The schema must enforce:
   - `span.kind` is one of the five allowed kinds; attribute sub-schema is chosen conditionally.
   - Mandatory `gen_ai.*` attributes per span kind.
   - Mandatory `agent.*` attributes on the session span (`agent.id`, `agent.version`, `agent.build`, `agent.deployment`, `agent.tier`, `agent.fleet`).
   - Mandatory `session.*` attributes on the session span (`session.sid`, `session.task_id`).
   - For `policy.decision` spans: `policy.engine`, `policy.bundle.ref`, `policy.bundle.hash`, `policy.decision.outcome`, `policy.decision.ref`, `policy.input_hash`.
   - For `aicg.action.receipt` events: the eight blocks from [chapter 2](../02-action-receipt-schema.md) are each required; the signature block is required.
   - Content-level enforcement: if `agent.tier == "T1"`, `gen_ai.*.message` events require `content.body`; if `T4`, they require only `content.role` and `content.hash`.
3. **`samples/`** — at least six sample serialised telemetry items:
   - One well-formed session span for `billing-assist-01`.
   - One well-formed agent-turn span.
   - One well-formed completion span with `gen_ai.user.message`, `gen_ai.system.message`, `gen_ai.assistant.message` events.
   - One well-formed tool-call span for `banking.payment.transfer`, including `aicg.action.receipt` event.
   - One well-formed policy-decision span.
   - Three deliberately malformed samples — one missing `gen_ai.system`, one with `agent.tier == "T1"` but a `gen_ai.user.message` without `content.body`, one with a `policy.decision` span missing `policy.bundle.hash`.
4. **`validate.sh`** — a script (shell, Python, Node — whichever your organisation uses) that runs the schema against every file in `samples/` and prints a pass/fail + reason per file.
5. **`README.md`** — a 400-word maximum rationale explaining:
   - The one `aicg.*` event vocabulary extension most likely to need revision within the first six months of use, and why.
   - The one tier whose content-recording policy carries the highest storage-cost risk and how the profile mitigates it.
   - Which three of the six sample files you would hand to a platform engineer as fixture data for collector testing.

## Steps

1. **Pull the current GenAI conventions revision.** Record the revision identifier (commit SHA, published date, version tag — whichever the spec uses). This is the pinned revision; every tool consumes it by name.
2. **Enumerate the span kinds and their required attributes.** For each of the five kinds from [chapter 1](../01-opentelemetry-genai-semantic-conventions.md), write the attribute vocabulary down. Separate conventions-defined attributes (`gen_ai.*`) from org-local attributes (`agent.*`, `session.*`, `policy.*`).
3. **Author the three `aicg.*` events.** For each, define: the span on which it fires, the required attributes, the optional attributes, the back-references (e.g., `aicg.approval.decision` references the approval receipt ID; `aicg.action.receipt` references the receipt ID and the signature).
4. **Author the content-recording matrix.** Tier × event → verbatim / hash / none. Make sure the matrix is encodable as a schema conditional (JSON Schema `if`/`then`/`else`).
5. **Write the JSON Schema.** Use `anyOf` or `oneOf` for span-kind variants; `if`/`then` for the tier × content-level conditionals.
6. **Generate the sample fixtures.** Hand-author the well-formed samples; then produce the three malformed ones by targeted field edits.
7. **Run `validate.sh`.** Confirm the well-formed samples pass; confirm each malformed sample fails on the specific rule you targeted. If any malformed sample passes, the schema has a gap — fix the schema, not the sample.
8. **Document the upgrade path.** When the GenAI conventions revision moves, how do existing records remain legible, how is the schema version noted in each record, and how do readers filter by profile revision?

## Acceptance criteria

- `agent-telemetry-profile.md` names the pinned revision of the GenAI conventions and treats it as a versioned document.
- `agent-telemetry.schema.json` is a valid JSON Schema (draft 2020-12), passes self-validation, and distinguishes the five span kinds.
- The three `aicg.*` events are defined with their complete attribute vocabulary and their back-references.
- The tier × content-recording matrix is encoded as schema conditionals and matches the mod-307 tier defaults.
- Every well-formed sample passes schema validation; every malformed sample fails on the specific rule it was crafted to break.
- `validate.sh` is runnable and emits a per-file pass/fail with the failing rule identifier.
- The README answers the three questions.

## Stretch goals

- Extend the schema to enforce the two-phase emission of `aicg.action.receipt`: an initial record at admission with `action.effect` empty, a follow-up record with the same `receipt_id` and non-empty `action.effect`, bound by the same signature over the final canonical form.
- Author a profile upgrade — bump the pinned GenAI conventions revision to a hypothetical later revision that renames one attribute. Produce a migration note explaining how in-flight and stored records remain readable and how the schema version is recorded on each record.
- Produce sample fixtures for a *tier-1* agent (hypothetical `security-triage-01`) and verify the verbatim-content rule fires for every completion event.

## How this fits the capstone

This profile is the schema that every subsequent exercise in this module validates against. Exercise-02's receipt must satisfy this schema. Exercise-03's chain records are schema-anchored. Exercise-04's bundle manifest references schema versions. Exercise-05's claim-to-receipt mapping lands in receipts that pass this schema. Treat this file as the single source of truth for every later artefact.
