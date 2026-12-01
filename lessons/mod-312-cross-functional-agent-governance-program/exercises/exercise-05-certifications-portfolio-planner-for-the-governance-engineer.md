# exercise-05: Certifications portfolio planner for the governance engineer

> Companion to [chapter 7 — Positioning the certifications portfolio](../07-certifications-portfolio.md) and [chapter 8 — Shared certifications vocabulary with ai-risk-engineer and the wider governance function](../08-shared-vocabulary-with-risk-engineer-and-wider-governance.md).

**Estimated effort:** 1 hour

## Objective

Produce a defensible **certifications portfolio plan** — scoped to one team, one fleet, and a four-year horizon — that populates the `certifications_roster` block of the programme record from [exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md) and composes with the `ai-risk-engineer`'s portfolio and the wider governance function's credentials.

The deliverable is the exact artefact a governance engineer uses to defend the team's certification spend to an engineering manager (why these and not others), to a compliance officer (what credentials the team claims when responding to a procurement request), and to a council member (how the team's credential coverage maps to the fleet's regulatory exposure).

## Scenario

The team on the Billing Assist for Zendesk fleet from [exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md) is:

- You, the `ai-agent-governance-engineer` — new in role (3 months); holds no AI-governance credentials yet.
- The `ai-governance-analyst` — holds IAPP CIPP/E (awarded 2025-04-22).
- The shared `ai-risk-engineer` — holds IAPP AIGP (2025-11), BABL AI Algorithm Bias Auditor (2026-03), ISO/IEC 42001 Lead Implementer (2026-08).
- Counsel on this fleet — holds Bar admission + IAPP CIPP/E + IAPP CIPM.
- The DPO — holds IAPP CIPP/E + CIPM.
- The CISO delegate — holds CISSP + CRISC.
- Internal audit — holds CISA + CIA + ISO/IEC 27001 LA.

Fleet exposure:

- Primary regulatory perimeter: EU (GDPR + EU AI Act high-risk) and US-Colorado (SB 24-205 consequential-decision).
- Procurement pipeline includes two prospective customers that require **ISO/IEC 42001 certification of the AIMS by end of 2027**. Neither customer has an explicit AIGP requirement, but one explicitly weighs it in their vendor-eval scorecard.
- The organisation has a governance-council charter that requires at least one team member to hold ForHumanity Independent AI Auditor or equivalent audit-credential before 2028.
- Annual training budget per engineer: approximately 3,000 USD; organisation funds exam fees and up to 40 hours of work time per certification.

## Prerequisites

- [Chapter 7 — Positioning the certifications portfolio](../07-certifications-portfolio.md) — the four core credentials, the decision matrix, the defensible sequencing.
- [Chapter 8 — Shared certifications vocabulary with ai-risk-engineer and the wider governance function](../08-shared-vocabulary-with-risk-engineer-and-wider-governance.md) — vocabulary overlap patterns, team-wide coverage map.
- Publicly available cost / effort / renewal information from:
  - [IAPP](https://iapp.org/) for AIGP, CIPP/E, CIPP/US, CIPM.
  - [ForHumanity](https://forhumanity.center/) for Independent AI Auditor.
  - [PECB](https://pecb.com/) or another accredited training body for ISO/IEC 42001 LI/LA.
  - [BABL AI](https://babl.ai/) for Algorithm Bias Auditor context.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-05-certifications-plan/`:

1. **`certifications-roster.yaml`** — the full roster block populated against the scenario. Carries every team member named above, their current credentials, their in-progress enrolments, and the gap list.
2. **`portfolio-plan.md`** — the four-year plan for the engineer specifically. Sections:
   - **Year-by-year sequencing** — which certification each year, which half of the year, estimated cost, estimated effort, expected impact on the programme's coverage.
   - **Why these and not others** — one paragraph per credential explaining the fleet-exposure rationale (why ISO/IEC 42001 LI matters for this team's 2027 procurement pipeline, why CIPP/E is non-negotiable given the GDPR exposure, etc.).
   - **Alternative scenarios** — one paragraph each for three alternative fleet-exposure cases that would change the plan (public-sector pivot, de-emphasise EU, acquire by a US regulated-finance parent).
3. **`vocabulary-coverage-map.yaml`** — the team-wide vocabulary coverage map per chapter 8's template, populated against the scenario. Lists every team member's vocabulary zones, surfaces single-point-of-knowledge frameworks, and names the planned redundancy strategy.
4. **`budget-defence.md`** — a one-page memo defending the four-year certification spend (≤ 12,000 USD total for the engineer; ≤ 5,000 USD/year for the team). Audience: the engineering manager and the VP of engineering. Must be specific about ROI: which procurement blockers close, which audit findings are pre-empted, which cross-function friction is reduced.
5. **`twelve-month-vocabulary-health-check.md`** — the chapter 8 annual vocabulary-health check artefact. For the hypothetical first year, enumerate any cross-role friction signals and whether they argue for credential changes to the plan.
6. **`verify/validate.py`** — script that:
   - validates the roster against chapter 7's schema,
   - confirms every held credential has a renewal date,
   - confirms every in-progress enrolment has an expected-award date,
   - confirms the gap list has at least one entry with an explicit remediation plan,
   - rejects a plan that proposes more than two certifications in a single year (chapter 7's reasonable-pace discipline),
   - confirms the engineer's four-year plan includes at minimum one credential each from the generalist / privacy / audit / management-system quadrants (per chapter 7's "the four certifications" structure).

## Steps

1. **Read chapters 7 and 8.** Note the four core credentials, the decision matrix, the vocabulary-overlap patterns.
2. **Build the roster-as-is.** Populate every current team member's credentials against the scenario. Do not add aspirational credentials to the as-is roster; this is a point-in-time record.
3. **Identify the team-wide gaps.** Against the fleet's exposure (EU + Colorado + 2027 ISO/IEC 42001 certification pipeline), name the gaps on the team today. Expected gaps: nobody holds AIGP; no engineer (as opposed to risk engineer) holds ISO/IEC 42001 LI; no team member holds ForHumanity IIAA.
4. **Author the engineer's four-year plan.** Default to chapter 7's defensible sequence (AIGP Y1 H1, CIPP/E Y1 H2, ISO/IEC 42001 LI Y2, ForHumanity IIAA Y3, ISO/IEC 42001 LA Y4). Adjust for scenario-specific drivers:
   - The 2027 ISO/IEC 42001 certification procurement pipeline argues for accelerating ISO/IEC 42001 LI to Y1 H2 (shifting CIPP/E to Y2).
   - The council-charter requirement of ForHumanity IIAA by 2028 is satisfied by the default sequence.
5. **Write the per-credential rationale.** For each credential, one paragraph explaining why it is on the plan — tied to fleet exposure, procurement pipeline, team coverage. Avoid generic "it is useful" phrasing.
6. **Enumerate alternative scenarios.** Three scenarios in which the plan changes substantially. Each scenario: what trigger, what re-sequencing.
7. **Produce the vocabulary-coverage map.** Walk every team member; list their vocabulary zones. Identify: which frameworks have ≥ 2 team members, which have single-point-of-knowledge, which are absent. Name a planned-redundancy strategy for the single-point-of-knowledge frameworks (either a credential plan or a documented-handoff plan).
8. **Write the budget defence.** One page. Three concrete ROI claims:
   - One procurement blocker that closes (the 2027 ISO/IEC 42001 certification pipeline).
   - One audit finding pre-empted (e.g., the audit team's expected finding on "team cannot speak to Article 22 obligations" is pre-empted by CIPP/E coverage).
   - One cross-function friction mode reduced (the engineer no longer needs counsel escalation on every DPIA-adjacent discussion).
9. **Draft the vocabulary-health check.** Even for the hypothetical first year, project the friction signals that might argue for plan change (e.g., if the mod-311 exercise-01 crosswalk surfaces a Colorado-specific gap, the plan might add CIPP/US).
10. **Validate.** Run the validator. Fix every rejection.
11. **Self-review.** Three test readings:
    - **Manager test.** Can the engineering manager defend this spend in a budget conversation? (Should be yes — the budget-defence memo is their artefact.)
    - **Procurement test.** Can a prospective customer's vendor-evaluation reviewer confirm the team's credential claims from the roster? (Should be yes — renewal dates, credentialing bodies, in-progress enrolments all explicit.)
    - **Honesty test.** Does the gap list name real gaps, or does it paper over them? (A "no gaps" roster is almost certainly dishonest.)

## Acceptance criteria

- `certifications-roster.yaml` has all seven team members from the scenario, each with at least one credential.
- The engineer's four-year plan covers all four quadrants (generalist AI governance, privacy law, audit methodology, management system) per chapter 7.
- The plan does not propose more than two certifications in any single year.
- Every planned credential has an estimated cost and effort.
- The vocabulary-coverage map lists at least three framework-with-≥2-coverage entries and at least one single-point-of-knowledge entry.
- The budget-defence memo fits on one page and makes three concrete ROI claims.
- The gap list names at least three real gaps with remediation plans.
- The alternative-scenarios section names three scenarios, each with a specific re-sequencing.
- Validator passes.

## Stretch goals

- **Team composition variant.** Author an alternative plan for a team of five (two governance engineers, one analyst, one risk engineer, one senior architect contributing part-time). Show how the distribution of credentials changes with more team members.
- **Second-portfolio: the public-sector pivot.** If the organisation adds a US public-sector customer segment, re-author the plan: ForHumanity IIAA accelerates to Y2, CIPP/US becomes core, a FAC-P/PM may enter the reading list. Show the diff.
- **Portfolio-ROI quantification.** For each credential, attempt a quantitative ROI estimate: expected procurement-pipeline impact (which contracts does this unblock, estimated value), expected audit-finding avoidance (what finding would land without it, remediation cost), expected cross-function friction reduction (time-save per month). Even rough estimates are worth having; the exercise is numeracy as much as governance.
- **Credentialing-body-selection analysis.** For ISO/IEC 42001 LI/LA, several accredited bodies offer training (PECB, Exemplar Global, APMG, others). Author a short comparison of two or three bodies on: cost, syllabus depth, exam pass rate (where published), CPD requirements, mutual-recognition. Justify your pick.
- **Reading-list for the "reading-level" frameworks.** Chapter 8 notes NIST AI RMF and ISO/IEC 23894 are "reading-level" for most team members without full credentialing. Author a short reading-list PDF with recommended primary sources for each framework: official documents, authoritative guides, short-courses that give practical fluency without a credential.
- **The "what to do if budget is cut in half" variant.** The plan assumes ~3,000 USD/year per engineer; produce a plan that must fit in ~1,500 USD/year. What stays, what gets dropped, what gets deferred.

## How this fits the capstone

The certifications roster is the operational artefact in [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) that a procurement reviewer or auditor consumes when asking "does this team have the vocabulary to sustain the programme you are showing me?" A capstone governance package without a credentials roster assumes the team's vocabulary is whatever the artefacts need; the exercise makes that vocabulary explicit.

Pattern this exercise builds: certifications are part of the control plane, not the HR plane. A team's credential coverage is a programme artefact — subject to refresh, review, and gap-remediation — exactly like the mod-311 crosswalk or the mod-310 vendor-attestation pack. Author with that framing.
