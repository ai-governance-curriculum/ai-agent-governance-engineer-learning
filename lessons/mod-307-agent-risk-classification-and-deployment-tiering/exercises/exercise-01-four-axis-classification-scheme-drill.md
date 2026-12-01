# exercise-01: Four-axis classification scheme drill

> Companion to [chapter 2 — The four-axis classification scheme](../02-four-axis-classification-scheme.md) and [chapter 3 — Defending the four axes against the OWASP Agentic AI threat catalog](../03-defending-axes-against-owasp-agentic-threats.md).

**Estimated effort:** 2.5 hours

## Objective

Produce a signed, auditable classification record for one agent using the four-axis rubric from chapter 2, defend the per-axis scoring with written rationale, and cross-walk the record against the OWASP Agentic AI threat shapes from chapter 3. The deliverable is the exact record the downstream policy layer, HITL contract, and retention policy will consume — not a draft, not a sketch.

The record must be reproducible: a second governance engineer given the same intake artefact should derive the same four bands and the same tier.

## Scenario

Continue with `support-triager-01` from [mod-305 exercise-01](../../mod-305-agent-lifecycle-governance/exercises/) and its intake artefact; carry the HITL contract from [mod-306 exercise-01](../../mod-306-human-in-the-loop-and-delegation/exercises/exercise-01-eu-ai-act-article-14-to-hitl-primitive-map.md) as the current oversight configuration. Treat the agent as:

- Operating in the EU + US.
- Fence (confirmed in the HITL contract): `mcp://zendesk/ticket.read`, `mcp://zendesk/note.write`, `mcp://pricing/query`, `mcp://comms/email.send`.
- Underlying model: a current-generation provider model with a *published* RSP / Preparedness / FSF output. For this exercise assume the organisation's capability-floor policy assigns C3 as the floor for this model (no frontier-safety threshold has been crossed that would raise the floor). <!-- learner adjusts to their organisation's actual floor policy if available. -->
- Retrieval scope: Zendesk tickets from the last 90 days; the organisation's public pricing page; no PCI or health data in reach.
- One EU data subject has invoked a GDPR Article 22 opt-out two weeks ago.

If you did not complete the mod-305 or mod-306 exercises, stub equivalent intake and HITL artefacts under `intake/support-triager-01-summary.yaml` and `hitl/support-triager-01.contract.yaml`. The classification record you produce will reference both.

## Prerequisites

- [Chapter 2](../02-four-axis-classification-scheme.md) — the per-axis rubric, the max-rule, the record schema, and the five re-classification triggers.
- [Chapter 3](../03-defending-axes-against-owasp-agentic-threats.md) — the threat-shape crosswalk and the audit-defence package.
- [mod-305 chapter 2](../../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md) — the intake record this exercise's classification references.
- The current stable revision of the [OWASP Agentic AI threat catalog](https://owasp.org/www-project-agentic-ai-security/). Verify revision in force at the time of the exercise and record the revision identifier in your artefact.

## Deliverables

Place under `project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/exercise-01-classification/` in your scratch directory.

1. **`classification/support-triager-01.classification.yaml`** — the full classification record in the shape of chapter 2's schema. Every axis has a `band`, a `sub_dimensions` block, and a `rationale` string. The record includes the `tier`, a `tier_rationale`, the `evaluated_at` timestamp, the `evaluator` identifier, and a signature block (an ES256-style signature slot; the real signing is out of scope but the slot and the hash must be present).
2. **`defence/owasp-agentic-threat-crosswalk.md`** — a markdown table with one row per OWASP Agentic AI threat shape (use the live catalog's current shapes), each row naming:
   - The axis (or axes) whose band responds to the threat.
   - The sub-dimension on that axis that scored the band for `support-triager-01`.
   - A one-line statement of what would need to change about `support-triager-01` to shift the band in the direction the threat argues for.
3. **`defence/single-tier-counterfactual.md`** — a 500-word maximum argument, picking one axis and showing specifically that reducing the scheme to a single tier would mis-classify `support-triager-01` on that axis. Use the pattern from the three worked cases in [chapter 3](../03-defending-axes-against-owasp-agentic-threats.md): name the band that is *not* the modal band, name the control the band's tier-level drives, and show what would be lost if the agent were tiered off the modal band alone.
4. **`policies/classification-schema.rego`** — at least six Rego rules that validate a classification record is well-formed. Required rules:
   - Every axis has a band, a sub_dimensions block, and a non-empty rationale.
   - The tier equals `min(axes.capability.band_number, axes.blast_radius.band_number, axes.autonomy.band_number, axes.data_sensitivity.band_number)` *unless* a `tier_rationale` names a documented exception.
   - `evaluated_at` is present, ISO-8601, and no older than the re-classification-cadence floor for the derived tier (tier 1 = 30 days, tier 2 = 90 days, tier 3 = 180 days, tier 4 = 365 days).
   - If any axis's band is 1, the HITL contract referenced by the record must declare the matching strict primitive (approval gate on all write actions for C1-or-B1, retention window ≥ 7 years for D1).
   - The `signature` block contains `alg` and `value` fields.
   - The record references a fence identifier that matches the intake artefact's fence identifier byte-for-byte.
5. **`README.md`** — a 400-word maximum rationale explaining:
   - Which axis's band was the *tier-pinning* axis for `support-triager-01` and why.
   - Which axis was closest to a band shift (one step toward stricter) and what configuration change would trigger it.
   - How the GDPR Article 22 opt-out subject affects the record — specifically, which axis records the reachability of that subject and how the control profile responds.

## Steps

1. **Read the intake artefact for `support-triager-01` in full.** Make a list of every input the classification needs — fence, retrieval sources, autonomy configuration, data categories, users-in-scope, HITL contract. If any input is missing, stub it and record the stub in the README.
2. **Score each axis independently.** Do not aggregate before scoring. For each axis, write the sub-dimensions down, score the band, and draft the rationale in one or two sentences. Score against the fence, not against current usage.
3. **Aggregate using the max-rule.** Write the derived tier. If you reach for an exception, document the compensating control or the regulatory citation; a tier without a derivation is an invalid record.
4. **Cross-walk against OWASP Agentic AI.** For each threat shape in the current catalog revision, find the axis (or axes) whose band responds. If a threat shape does not reduce to any of the four axes, note it — this is the signal that an axis extension may be warranted.
5. **Write the single-tier counterfactual.** Pick the one axis on which collapsing to a single tier would produce the wrong control profile for `support-triager-01`; argue it in 500 words or less.
6. **Encode the validation rules in Rego.** Run them against your record. Deliberately break the record in three ways — a missing rationale, a tier that does not match the max-rule derivation, an `evaluated_at` older than the cadence floor — and verify each rule catches the break.
7. **Sign the record.** Use any ES256-equivalent signing approach you have available (or stub the signature slot with a deterministic SHA-256 of the canonical JSON representation of the record and the string `SIGNATURE_STUB` for the signing material; name the stub in the README).

## Acceptance criteria

- The classification record is complete: every axis has a band (C1–C4, B1–B4, A1–A4, D1–D4), a sub-dimensions block populated against the rubric from [chapter 2](../02-four-axis-classification-scheme.md), and a rationale that another engineer could read and reproduce.
- The tier matches the max-rule derivation OR a `tier_rationale` names an exception with a compensating control or regulatory citation.
- The OWASP crosswalk covers every threat shape in the current catalog revision; no row is "not applicable" without a reason.
- The single-tier counterfactual is defensible against a reader who has read chapter 3; it identifies the specific axis and the specific control that collapsing would lose.
- All six Rego rules pass on your record and fail on the three deliberately-broken variants.
- The record's signature slot is populated (real signature or named stub).
- The README explicitly answers the three questions.

## Stretch goals

- Extend the record with a `capability_floor` block that references the organisation's frontier-safety capability-floor policy ([chapter 4](../04-rsp-preparedness-fsf-as-shape-templates.md)) and shows how, if the floor were to shift to C2 for the underlying model, the tier would move upward.
- Produce a second classification record for a hypothetical `support-triager-01-eu-only` variant that removes US users from scope. Analyse which axes shift and whether the tier changes.
- Add a rule to `classification-schema.rego` that enforces consistency between the record's fence and the HITL-contract's approval-gate configuration (an approval gate must exist for every write-class tool in the fence if the agent's tier ≤ 2).

## How this fits the capstone

This exercise produces the classification artefact for one agent in `project-301`. Every agent registered into the project's inventory must have a signed classification record in this shape. The subsequent exercises build on this record: exercise-03 writes the tier profile this record binds to; exercise-04 encodes the SAIF defaults inside it; exercise-05 wires the tier-change gate that governs its movement. Version the record; treat each change as a new artefact.
