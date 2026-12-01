# exercise-02: EU AI Act Articles 50, 72, 73 and GPAI Code of Practice map

> Companion to [chapter 3 — EU AI Act Articles 50, 72, 73](../03-eu-ai-act-articles-50-72-73.md) and [chapter 4 — EU AI Office GPAI Code of Practice](../04-eu-ai-office-gpai-code-of-practice.md).

**Estimated effort:** 2 hours

## Objective

Author signed **regulatory crosswalk rows** covering the operational EU AI Act obligations (transparency, post-market monitoring, serious-incident reporting) composed with the GPAI Code-of-Practice flow-down the deployer inherits from a GPAI model vendor. Produce the complete up-chain-notification path to the GPAI provider and demonstrate that the deployer's incident taxonomy composes with Article 73 and the GPAI CoP serious-incident reporting.

The output is the slice of the crosswalk a market surveillance authority would read when asking "when something happens in production, how do you detect it, report it, and compose your report with the GPAI provider's?"

## Scenario

Continue with the **Billing Assist for Zendesk** fleet from exercise-01. New facts for this exercise:

- The underlying GPAI model is vendor-supplied by **ExampleAI** (a hypothetical frontier-model provider based in the EU).
- ExampleAI is a **signatory to the GPAI Code of Practice** and has published a safety-and-security framework in PDF form.
- Your organisation **does not fine-tune** the model (the fine-tuning previously described in exercise-01 was limited to prompt-engineering, not weights — counsel's determination). Therefore the organisation is **not** a GPAI provider under Article 25(1)(c).
- Your organisation **is** the provider of the high-risk AI system (Billing Assist) that incorporates the GPAI model.

The state of the control plane for this exercise:

- The post-market-monitoring (PMM) plan exists in the technical documentation; data collection is live for tier-1 and tier-2 metrics.
- The Article-73 projection template exists per [mod-309 ch 7](../../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md).
- The authorised signatory for Article-73 filings is designated.
- The up-chain notification path to ExampleAI is not yet documented.
- Synthetic-content marking: image / video outputs are C2PA-signed; text-marking is pending the Commission's Code of Practice.
- An AI-interaction disclosure banner is in production for all consumer-facing responses.

## Prerequisites

- [Chapter 3 — EU AI Act Articles 50, 72, 73](../03-eu-ai-act-articles-50-72-73.md).
- [Chapter 4 — EU AI Office GPAI Code of Practice](../04-eu-ai-office-gpai-code-of-practice.md).
- [Chapter 1 — Scope, the crosswalk shape, and the legal-counsel boundary](../01-scope-and-the-legal-counsel-boundary.md).
- [mod-309 ch 7 — the regulator package and OWASP Agentic AI taxonomy](../../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md).
- [mod-310 ch 7 — vendor attestation templates](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-02-eu-ai-act-50-72-73-gpai/`:

1. **`rows/`** — crosswalk rows, named `<row_id>.yaml`:
   - **Article 50:** one row per applicable sub-paragraph (1 — AI interaction; 2 — synthetic content marking; 3 — emotion recognition / biometric categorisation if applicable; 4 — deep fake if applicable). Expect ~3–4 rows for this use case.
   - **Article 72:** at least three rows — the PMM plan existence, the data collection, the continuous-compliance analysis.
   - **Article 73:** at least four rows — the 2-day / 10-day / 15-day reporting windows, the awareness-timestamp anchor, the supplementary-report capability, the cross-reporting composition.
   - **GPAI CoP:** at least four rows — transparency model-card attestation, copyright-policy evidence, safety-framework attestation, up-chain serious-incident notification.
2. **`up-chain-runbook.md`** — the up-chain notification runbook for the ExampleAI relationship: who notifies, under what conditions, on what SLA, with what content, via what channel. Must reference the deployer's own Article-73 and incident records so an incident surfaces to both the MSA and the GPAI provider in a consistent record.
3. **`cross-reporting-matrix.yaml`** — a matrix mapping incident classes (from [mod-309 ch 2](../../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md)) to the applicable filing obligations: EU AI Act Article 73, GDPR Article 33 (if personal data), NIS2 (if critical-infrastructure impact), SEC Form 8-K Item 1.05 (if deployer is publicly listed), sectoral.
4. **`crosswalk-record.yaml`** — the composed record wrapping the rows above.
5. **`verify/validate.py`** — extends exercise-01's validator with GPAI-CoP-specific checks (every GPAI row carries a `deployer_is_gpai_provider: false` modifier unless counsel has flipped it; up-chain-notification SLA cannot be empty when the deployer is not a signatory).

## Steps

1. **Read Article 50 sub-paragraphs 1 through 4 in EUR-Lex.** Determine which apply for the fleet (AI interaction applies; synthetic content applies for text and image; emotion recognition and deep-fake may not apply for this use case). Author rows only for the applicable sub-paragraphs.
2. **Author the three Article-72 rows.** PMM plan existence (lifecycle), data collection (audit), continuous-compliance analysis (lifecycle + audit cross).
3. **Author the four Article-73 rows.** Each reporting window gets its own row with the specific severity classes it applies to. The awareness-timestamp anchor is its own row.
4. **Compose the GPAI CoP rows.** The vendor-attestation pack for ExampleAI must record the safety-and-security framework; the up-chain notification path is the operational element the deployer owns.
5. **Produce the up-chain runbook.** The specific channel (email, portal, vendor incident-handler) and the SLA must be concrete; reference ExampleAI's documented process if applicable, or flag `<!-- needs-research -->` if unknown.
6. **Produce the cross-reporting matrix.** Every row in the matrix maps an incident class to the applicable filings; the matrix becomes an input to the incident-response runbook from [mod-309](../../mod-309-agent-incident-response).
7. **Enforce `shared_evidence_with`.** Article-73 rows share evidence with GDPR Article-33 breach-notification rows (authored in exercise-04). Author the shared-with references now so the cross-exercise composition is correct.
8. **Validate and sign.**
9. **Self-review.** For the Article-73 2-day window, verify that your awareness-timestamp evidence stream can produce a defensible timestamp from the triage receipt. For the GPAI CoP up-chain row, verify the runbook is drillable and that an incident surfaces to ExampleAI within the defined SLA.

## Acceptance criteria

- Record validates.
- At least 15 rows total across Articles 50, 72, 73 and GPAI CoP.
- Article 50 rows are honest about the `partial` state of text-content marking (dependent on Commission CoP).
- The cross-reporting matrix covers at minimum: EU AI Act Article 73, GDPR Article 33, NIS2 Article 23, SEC 8-K Item 1.05, one sectoral reference.
- Up-chain runbook names a channel, an SLA, and a drill cadence.
- `shared_evidence_with` references are in place for Article 73 ↔ GDPR 33 even if the GDPR rows are authored in exercise-04 (forward-reference by `row_id` is acceptable).
- Every `covered` row has at least one evidence stream.
- The Article-73 rows cite [mod-309 ch 7](../../mod-309-agent-incident-response/07-regulator-package-article-73-and-owasp-taxonomy.md) explicitly.

## Stretch goals

- **GPAI-provider flip simulation.** Simulate the counsel determination that your organisation has crossed the Article 25(1)(c) substantial-modification threshold. Walk every GPAI CoP row; re-author under the flip — artefact pointers shift from attestation-received to deployer-produced. What new artefacts would the organisation have to produce?
- **MSA-specific contact matrix.** Enumerate the market surveillance authorities for at least three EU Member States your fleet serves; for each, record the current filing channel (portal, email, dual-filing for Commission + national MSA). Flag anything uncertain with `<!-- needs-research -->`.
- **Up-chain-drill plan.** Produce a tabletop plan for exercising the up-chain notification quarterly, including the synthetic incident shape (what is reported to ExampleAI), the SLA target, the measurement.
- **Composition brief for counsel.** A one-page memo for counsel describing the engineer's concerns on the Article-73 / GDPR Article-33 / NIS2 composition — specifically where overlap might cause double-filing or under-filing.

## How this fits the capstone

The rows you author here are the operational-side of the crosswalk slice assembled in exercise-01. Together they cover the EU-AI-Act surface area for [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/)'s regulatory crosswalk. The cross-reporting matrix becomes the hub artefact for the project's incident-response runbook — when the capstone's hypothetical incident fires, the runbook branches into Article-73 + GDPR Article-33 + NIS2 filings with the matrix as the guide.
