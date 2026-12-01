# exercise-02: RSP, Preparedness, and FSF as shape templates — comparative read

> Companion to [chapter 4 — Frontier-lab safety frameworks as shape templates](../04-rsp-preparedness-fsf-as-shape-templates.md).

**Estimated effort:** 3 hours

## Objective

Read Anthropic's Responsible Scaling Policy, OpenAI's Preparedness Framework, and Google DeepMind's Frontier Safety Framework at their current stable revisions. Extract the mechanical shape common to all three, map each framework's distinct discipline to an enterprise equivalent, and produce the organisation's *capability-floor policy* — the artefact a governance engineer reads to determine the capability-axis floor for an agent built on a specific model.

The deliverable is not a summary of the three frameworks. The deliverable is the organisation's capability-floor policy *and* an audit-ready crosswalk justifying its derivation.

Critical scoping call-out: this exercise stays firmly inside the governance-engineer boundary. You do not evaluate whether a model has crossed a dangerous-capability threshold. You consume the vendor's published evaluation (or the organisation's internal `agentic-safety-engineer` output when the organisation is a model-producer) and read the floor off the policy you are producing.

## Scenario

Your organisation deploys agents built on a small number of third-party frontier models. The vendors publish RSP / Preparedness / FSF-style evaluations for those models. The organisation's `agentic-safety-engineer` (level 40) reviews the vendor outputs and attests whether a given model's evaluation places it at or above a documented capability threshold. The governance engineering team now needs a *capability-floor policy* that, given a model identifier, returns a capability-axis floor (C1–C4) that every agent built on that model must honour.

For this exercise, use three illustrative models:

- Model P-vendor (vendor publishes an RSP-style ladder; current ASL rating published; no high dangerous-capability threshold crossed).
- Model O-vendor (vendor publishes a Preparedness-style categorical scorecard; one category — cybersecurity — rated Medium; others Low).
- Model G-vendor (vendor publishes an FSF-style evaluation; a specific CCL has not been crossed; evaluation cadence stated).

Treat these as representative stand-ins; the exercise is reproducible against the specific vendors / models the learner's organisation actually uses. <!-- needs-research: the specific 2026 published ratings for widely-adopted vendor models; learners update the scenario to their organisation's current vendor mix. -->

## Prerequisites

- [Chapter 4](../04-rsp-preparedness-fsf-as-shape-templates.md) — the six-field common shape, the capability-floor rule, the peer-boundary with `agentic-safety-engineer`.
- The currently-published revisions of:
  - [Anthropic Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy). <!-- needs-research: current revision. -->
  - [OpenAI Preparedness Framework](https://openai.com/safety/preparedness/). <!-- needs-research: current revision. -->
  - [Google DeepMind Frontier Safety Framework](https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/). <!-- needs-research: current revision. -->
- Any public evaluation outputs for the specific models your organisation deploys (from the vendor's model card or safety report).
- An understanding of the hard boundary with `agentic-safety-engineer` — you do not evaluate models in this exercise.

## Deliverables

Place under `project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/exercise-02-capability-floor/`.

1. **`shape/common-shape.md`** — a 2-page maximum extract of the six common fields from [chapter 4](../04-rsp-preparedness-fsf-as-shape-templates.md), each field with one-sentence quotes-or-paraphrases from each of the three frameworks showing how that framework instantiates the field. Cite the framework section or page number.
2. **`shape/framework-distinct-contributions.md`** — a one-page summary identifying, for each of the three frameworks, the single mechanic you have chosen to borrow at the enterprise and why. Use the chapter-4 picks (RSP = pre-commitment, Preparedness = multi-axis composition, FSF = re-evaluation cadence) as a starting point; argue for substitutions if your organisation's priorities warrant them.
3. **`policy/capability-floor-policy.yaml`** — the organisation's capability-floor policy, with:
   - A list of vendor models in scope.
   - For each model, the vendor's current public rating (as captured from their model card or safety report; name the source).
   - The `agentic-safety-engineer`'s attestation of whether the rating places the model above a documented organisational threshold (stub the attestation with "pending" where you do not have access to the live attestation).
   - The resulting capability-axis floor the model imposes on any agent built on it.
   - An effective date and a re-review date (not more than 6 months out for any model with an active rating).
4. **`policy/capability-floor-policy.rego`** — Rego rules that:
   - Given an agent's `model_id`, return the floor band for that model.
   - Reject a classification record whose capability axis is weaker than the floor imposed by its model.
   - Reject a capability-floor policy whose `effective_date` is older than its `re_review_date`, or whose `re_review_date` is past.
5. **`crosswalk/enterprise-translation.md`** — a 800-word maximum artefact that walks each of the six common-shape fields and names the enterprise equivalent that the organisation's governance plane realises it in. Example rows:
   - Pre-commitment → the versioned tier-based profile (chapter 5) and the signed classification record (chapter 2).
   - Independent review → the risk-engineer handoff (chapter 7) + audit-stream emission (mod-308) + incident tripwire (mod-309).
   The crosswalk makes explicit that the enterprise realisation is *not* a reproduction of the vendor's evaluation methodology.
6. **`README.md`** — a 300-word maximum rationale explaining:
   - The single highest-value mechanic you believe the organisation should borrow from the three frameworks, and which of the three you would prioritise if budget permitted only one.
   - The one thing you explicitly refuse to borrow (the methodology that belongs to `agentic-safety-engineer`) and the signpost in your artefacts where that refusal is visible.
   - How a vendor's new release of a frontier model is onboarded into the capability-floor policy — the steps, the approvers, and the downstream re-classification implications.

## Steps

1. **Read each framework once through.** Note the shape, not the thresholds. Do not try to memorise specific ASL / Preparedness-category / CCL values; they are not your artefact.
2. **Extract the six common shape fields.** For each field, quote or paraphrase the framework-specific instantiation. The common-shape document is a side-by-side comparison, not a narrative.
3. **Identify the framework-distinct contribution each framework offers.** The chapter-4 picks are a default; defend your choices.
4. **Enumerate your organisation's in-scope models.** For each, find the vendor's current public rating.
5. **Compose the capability-floor policy.** Each model maps to a floor band; attestation status is tracked. If any model lacks a current vendor rating, the policy records that as "pending attestation" and the attestation becomes the open item for `agentic-safety-engineer`.
6. **Encode the Rego rules.** Verify them against two cases: an agent on a model with a documented floor, and an agent on a model whose rating is pending attestation.
7. **Write the enterprise-translation crosswalk.** Include the audit-defence shape from chapter 3 — a reader asking "where in your artefacts is X" can resolve to a specific file-and-line.
8. **Red-team your policy.** Pretend the vendor has released a new model with a higher rating. What changes in your policy? Which agents' classifications must be re-run? Which gates must fire?

## Acceptance criteria

- The common-shape document covers all six fields for all three frameworks; no cell reads "N/A" without a justification.
- The framework-distinct-contributions document names one mechanic per framework and defends the choice.
- The capability-floor policy covers every vendor model your organisation deploys; each row has a vendor rating source, an attestation status, a floor band, and a re-review date.
- The Rego rules pass against a well-formed policy and reject a policy missing effective/re-review dates or containing an agent record whose capability axis is weaker than the model's floor.
- The enterprise-translation crosswalk explicitly maps each of the six shape fields to a named enterprise artefact; nothing is "various" or "the governance process."
- The README names the boundary-with-`agentic-safety-engineer` refusal explicitly and shows where the artefacts make that refusal visible.

## Stretch goals

- Extend the capability-floor policy with a *staleness* rule: when a vendor's rating is older than the vendor-published cadence (e.g., FSF's evaluation cadence), the model's floor temporarily reverts to a stricter default until a fresh evaluation is published or the organisation's `agentic-safety-engineer` runs an internal equivalent.
- Produce a one-page onboarding checklist for a new vendor model: what artefacts the governance engineer needs from the vendor and the safety engineer before the model can be used in production.
- Model the interaction with [mod-310](../../mod-310-vendor-landscape-and-build-vs-buy) — argue which of the three frameworks' disciplines should become a *vendor selection criterion* at procurement time.

## How this fits the capstone

The capability-floor policy is a shared artefact across the fleet. Every agent's classification record (exercise-01) reads it to establish its capability axis floor. Every tier-change gate (exercise-05) consults it when a `capability_floor_update` trigger fires. Treat the policy as versioned; each revision is itself a classification-affecting event for every agent in scope.
