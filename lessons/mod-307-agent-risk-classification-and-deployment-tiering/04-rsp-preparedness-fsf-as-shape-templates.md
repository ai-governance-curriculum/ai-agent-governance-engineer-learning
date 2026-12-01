# Frontier-lab safety frameworks as shape templates

> **This chapter answers:** what is the shape — not the content — of Anthropic's Responsible Scaling Policy, OpenAI's Preparedness Framework, and Google DeepMind's Frontier Safety Framework, how does that shape translate into enterprise capability-fence tiers for agent deployments, and where is the hard boundary between the frontier-lab dangerous-capability thresholds those frameworks publish and the deployment-level tiers this role writes?

## Why the shape, not the thresholds

Three frontier research organisations have published governance frameworks that look superficially similar: a graded capability scale, a set of evaluations at each grade, a trigger condition that forces mitigations when the evaluations report a crossing, and a public commitment that the mitigations are implemented before or at the crossing. They are:

- [**Anthropic — Responsible Scaling Policy (RSP)**](https://www.anthropic.com/news/anthropics-responsible-scaling-policy) with its *AI Safety Levels* (ASL) scale. <!-- needs-research: the specific stable revision in force as of 2026, the current ASL thresholds, and the specific capability categories (e.g., biological, cyber, autonomy) in the latest version. -->
- [**OpenAI — Preparedness Framework**](https://openai.com/safety/preparedness/) with its Low / Medium / High / Critical categories across named risk categories. <!-- needs-research: specific 2026 revision, the exact category names (historically: cybersecurity, CBRN, persuasion, model autonomy), and the current threshold definitions. -->
- [**Google DeepMind — Frontier Safety Framework (FSF)**](https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/) with its *Critical Capability Levels* (CCLs) and the evaluation cadence that triggers mitigations. <!-- needs-research: the specific 2026 revision, the enumerated CCLs, and the evaluation protocol they define. -->

What is *not* in this role's scope: adopting the specific thresholds or the specific evaluation methodologies. The thresholds are frontier-model concerns owned by [`agentic-safety-engineer`](../../agentic-safety-engineer-learning) at level 40. Evaluating whether a model has crossed an RSP ASL-4 biological threshold is a specialised safety-science exercise; a governance engineer who claims to perform that evaluation is operating outside their scope.

What *is* in this role's scope: adopting the *shape* of the frameworks — the mechanical pattern of (graded scale, per-grade evaluation, trigger condition, mitigation package) — and applying it to enterprise *capability-fence tiers*. The shape is transferable even though the thresholds are not.

This chapter walks the shape, extracts the transferable pattern, and shows how it composes with the four-axis scheme from [chapter 2](02-four-axis-classification-scheme.md).

## The shape, abstracted

All three frameworks share a common skeleton. The common fields:

1. **A graded scale of capability or risk.** ASL-1 … ASL-4+ (Anthropic); Low / Medium / High / Critical (OpenAI, per category); CCL thresholds per capability domain (DeepMind). The scale is monotonic — higher grades represent more hazardous capability.
2. **Per-grade evaluations.** Each grade has a *specific evaluation suite* that decides whether the model has crossed into that grade. The evaluations are standardised, reproducible, and published (though specific prompt sets may be held back).
3. **Trigger conditions.** A rule of the form "if the evaluation shows the model at grade N, mitigation package N applies." The trigger is pre-commitment — the mitigation package is defined *before* the evaluation is run.
4. **Mitigation packages.** Each grade carries a defined mitigation set: training-data constraints, access controls, deployment restrictions, monitoring obligations, incident-response commitments.
5. **Pre-commitment to action.** The organisation commits publicly that the mitigations are implemented *before or at* the threshold. The public commitment is the discipline — it prevents sliding the threshold up after the fact.
6. **Independent review.** A governance mechanism that reviews the evaluations and the mitigation application. In the labs this is typically an independent safety committee or board sub-committee.

The shape is a *gating mechanism*: the scale defines the gates, the evaluations decide whether a gate has been passed, the trigger couples the gate to a mitigation, and the pre-commitment makes the coupling non-negotiable at the moment of the crossing.

## The enterprise translation — deployment tiers

The adaptation this module makes is mechanical. Each of the six shape fields maps to an enterprise construct:

| Frontier-lab shape field | Enterprise equivalent in this module |
|---|---|
| Graded capability / risk scale | Four-axis classification tier (chapter 2), rolled into a single tier 1–4 by the max rule |
| Per-grade evaluations | Classification evidence: intake record, fence list, retrieval sources, autonomy configuration — the *inputs* to the band scoring |
| Trigger condition | Tier-change gate (chapter 7) — the explicit mechanism by which a tier movement is recognised and acted on |
| Mitigation package | Tier-based control profile (chapter 5) — the seven-field default control profile the tier binds to |
| Pre-commitment to action | The signed classification record (chapter 2) + the signed control-profile template (chapter 5). Both are version-controlled artefacts that cannot be adjusted ad hoc |
| Independent review | The handoff to `ai-risk-engineer` (chapter 7), the audit stream emission (mod-308), and the incident tripwire (mod-309) — three independent review channels |

Four claims this translation rests on.

First, **the enterprise scale is not the lab scale**. The labs score the *model's* hazardous capabilities; the enterprise scores the *deployment's* risk-of-harm given the model's capabilities, the fence, the autonomy configuration, and the data in scope. These are different scales serving different control decisions. Confusing them is the module's central caution.

Second, **the lab scale constrains the enterprise scale from below**. If the frontier-safety evaluation of the underlying model has produced a high rating on a specific capability (e.g., cyber uplift at a defined level), the agent deployment inherits a capability-axis floor that reflects that rating. The deployment cannot be classified below the floor regardless of how narrow its fence is — because the fence is not the only variable: the model's inherent capability is still present, available via the right combination of inputs, and the enterprise's governance must assume it may surface. [The capability-floor rule is covered below](#the-capability-floor-rule).

Third, **the lab's evaluation methodology does not transfer**. The governance engineer does not run ASL / Preparedness / CCL evaluations at deployment classification time. The *inputs* the governance engineer reads are: (a) the model-card capability statement, (b) the frontier-safety evaluation output as published by the model vendor, and (c) the agent's configuration. These compose into the capability axis band; the lab's methodology stays with the lab.

Fourth, **the shape — not the content — generalises**. The pre-commitment discipline, the per-grade mitigation package, the independent review mechanism — these are the parts of the frontier-lab frameworks that are directly adoptable at the enterprise. The thresholds and the evaluations are not.

## Adapting each framework's distinct contribution

Though the shape is common, each framework emphasises a mechanic that is worth naming independently.

### From Anthropic's RSP — pre-commitment and the ASL ladder

The RSP's load-bearing discipline is *pre-commitment*: Anthropic publishes the ASL ladder and the mitigation packages *before* a model reaches the threshold, and then the policy's integrity depends on applying the mitigations when the threshold is crossed. <!-- needs-research: specific pre-commitment language in the 2026 RSP revision. -->

The enterprise lift: **the tier-based control profile (chapter 5) is pre-committed per tier, not per agent.** The organisation publishes the control profile for each tier; an agent dropped into that tier inherits the profile mechanically. The governance engineer does not re-negotiate the profile per agent. The discipline is identical in shape to the lab's.

What this means in practice: when an agent's classification moves into tier-2, the agent *immediately* inherits the tier-2 identity-assurance obligation, the tier-2 retention window, the tier-2 approval-gate requirements. The governance engineer does not say "let's see which controls fit"; the tier *is* the control profile.

### From OpenAI's Preparedness Framework — the category axis

OpenAI's Preparedness Framework separates risk into *categories* (historically: cybersecurity, CBRN, persuasion, model autonomy). <!-- needs-research: the current 2026 category set; the framework has been revised. --> Each category has its own Low / Medium / High / Critical scale. Mitigations differ by category.

The enterprise lift: **multiple axes rolled into a single tier is the correct generalisation.** The four-axis scheme from [chapter 2](02-four-axis-classification-scheme.md) is the enterprise equivalent of the Preparedness category axis — with the critical difference that at the enterprise layer we care about *deployment-level* axes (capability, blast radius, autonomy, data sensitivity) rather than *capability-category* axes (CBRN, cyber, etc.). The pattern that different categories can push the aggregate scale independently is the pattern we adopt; the specific categories are different because the question is different.

What this means in practice: an enterprise agent is not scored as "medium cyber risk" the way OpenAI scores a model. It is scored on (C2, B2, A3, D2) and tiered at min = 2. The *shape* — multiple independent dimensions rolling up to a tier — is what we borrow.

### From DeepMind's FSF — evaluation cadence and the CCL discipline

DeepMind's FSF publishes a set of *Critical Capability Levels* (CCLs) and an evaluation cadence — evaluations run before deployment and at regular model-training checkpoints. <!-- needs-research: 2026 revision; the CCL list and evaluation cadence; the specific published protocol. -->

The enterprise lift: **re-classification cadence is a first-class obligation.** The five re-classification triggers from [chapter 2](02-four-axis-classification-scheme.md) — fence change, scope change, autonomy change, calendar, incident — are the enterprise analogue of the FSF's evaluation cadence. The deployment is re-evaluated on specified triggers; the tier can change; the control profile re-binds.

What this means in practice: a tier-1 agent is not classified once and left. It is re-classified at least annually on the calendar trigger, and on every fence / scope / autonomy change in between. The classification record carries an `evaluated_at` timestamp precisely so that drift can be detected.

## The capability-floor rule

The specific mechanism by which the lab's dangerous-capability evaluation constrains the enterprise classification is a *capability-axis floor*.

> **If the frontier-safety evaluation of the underlying model places it at a documented capability threshold, the capability axis for any deployment of that model has a corresponding floor band, regardless of the fence.**

The floor is not an upgrade of the full tier — it is a floor on one axis, which may or may not be the strictest axis. The max rule then still determines the tier.

A worked example. Suppose an agent is built on Model X, which the frontier-safety evaluation has placed at a documented high threshold for autonomous-cyber uplift. The enterprise's capability-floor rule assigns any deployment of Model X a capability band of C2 at minimum (concrete thresholds depend on organisational policy; the floor is organisationally defined). The agent is deployed with:

- Capability: C2 floor from the model, C3 otherwise from the fence → final C2.
- Blast radius: B3 (internal-only, reversible).
- Autonomy: A3 (approval gates on all write actions).
- Data sensitivity: D3 (internal only).

Tier = min(2, 3, 3, 3) = 2. The floor from the model's capability pushed the tier from the otherwise-3 that the deployment would have scored to a 2. The governance engineer did not evaluate the model's capability; they *consumed* the evaluation and read the floor off the policy. That is the correct form of the shape translation.

The capability-floor rule is the single mechanism by which the frontier-lab frameworks compose with the enterprise classification. It is also the primary place a governance engineer might overreach: the governance engineer must not *set the floor* — the floor is set by the organisation's frontier-safety policy, drawing on the vendor's RSP / Preparedness / FSF outputs and the `agentic-safety-engineer`'s review of them. The governance engineer *reads* the floor.

## The hard boundary with `agentic-safety-engineer`

The peer boundary is the chapter's load-bearing fence.

- **`agentic-safety-engineer` (level 40, peer).** Owns dangerous-capability evaluation methodology. Reads the frontier-lab frameworks as *methodology*, runs equivalents internally if the organisation is a model-producer, and consumes vendor-published RSP / Preparedness / FSF outputs when the organisation is a model-consumer. Produces the capability-axis floor policy the enterprise uses.
- **This role — `ai-agent-governance-engineer` (level 30).** Reads the capability-axis floor as a policy input. Classifies deployments against the four-axis scheme. Writes the tier-based control profile. Does not run RSP / Preparedness / FSF evaluations. Does not decide whether a model has crossed a threshold.

The boundary is sharp and asymmetric. The governance engineer *consumes* the safety engineer's output; the safety engineer does not consume the governance engineer's output. The governance engineer's classification is downstream of the safety engineer's capability evaluation, not upstream.

Two consequences in practice:

- A governance engineer asked to tier an agent against a dangerous-capability threshold refuses the framing. The correct response is to identify the responsible `agentic-safety-engineer`, obtain the capability-floor policy, and classify against it.
- A governance engineer whose classification record cites a dangerous-capability threshold directly (as opposed to citing the capability-floor policy that references it) is producing a record outside their role. That record is a finding.

[Chapter 1's peer-boundaries section](01-classification-as-an-engineering-artefact.md#peer-boundaries) opened this boundary; this chapter closes it.

## Anti-patterns

- **Reproducing an RSP at the deployment layer.** The governance engineer writing enterprise ASL-equivalent thresholds for an agent fleet is producing content that is not theirs to produce and that is weaker than the vendor's methodology. Consume the vendor output; do not reproduce it.
- **"Our enterprise RSP."** The acronym belongs to Anthropic's framework; using it for the enterprise control profile confuses what is being produced. Call the enterprise artefact a *tier-based control profile* and preserve the boundary.
- **Treating the tier-based profile as a per-agent conversation.** Pre-commitment is what gives tier-based control its integrity. A profile re-negotiated per agent is a non-profile.
- **Ignoring the capability floor because the fence is narrow.** The floor exists because inherent model capability may surface via inputs the fence does not constrain. A narrow fence does not void the floor.
- **Evaluating the model directly.** Not this role's job. If the required capability-floor input is not available, escalate to `agentic-safety-engineer`; do not improvise an evaluation.

## What this chapter does NOT cover

- **The specific thresholds, evaluation suites, or mitigation packages of the three frontier-lab frameworks** — those are in the frameworks themselves (see [resources.md](resources.md)) and are owned by `agentic-safety-engineer`.
- **The seven-field control profile that tier-based deployment actually binds to** — [chapter 5](05-tier-based-control-profile.md).
- **The SAIF pillars encoded as tier defaults** — [chapter 6](06-saif-pillars-as-tier-defaults.md).
- **The tier-change gate and risk-register handoff** — [chapter 7](07-tier-change-gates-and-risk-register-handoff.md).

## Summary

- Anthropic's RSP, OpenAI's Preparedness Framework, and DeepMind's FSF share a common shape: graded scale, per-grade evaluation, trigger condition, mitigation package, pre-commitment, independent review.
- The *shape* is transferable to enterprise tiering; the *thresholds and evaluations* stay with `agentic-safety-engineer`.
- Each framework contributes a distinct discipline worth preserving: RSP's pre-commitment, Preparedness's multi-axis composition, FSF's re-evaluation cadence.
- The capability-floor rule is the mechanism by which the frontier-safety evaluation constrains the enterprise classification: a model placed at a specific threshold imposes a floor on the capability axis of any deployment of that model, regardless of fence.
- The governance engineer *consumes* the capability-floor policy produced upstream; they do not evaluate the model themselves. A classification record that cites a frontier-lab threshold directly rather than the floor policy is out of scope.

Continue to [chapter 5](05-tier-based-control-profile.md) for the seven-field control profile that each tier binds to.
