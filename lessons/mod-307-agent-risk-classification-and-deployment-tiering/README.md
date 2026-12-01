# mod-307-agent-risk-classification-and-deployment-tiering: Agent Risk Classification and Deployment Tiering

> **Estimated effort:** 12 hours

## What this module teaches

Every other module in this track engineers a control — identity, policy, tool registration, HITL, audit, incident response. This module engineers the *parameter* those controls read: the agent's classification and the tier that classification binds to. Without a classification, no downstream control knows how strict to be. With it, an agent dropped into tier 2 inherits the correct identity-assurance level, retention window, approval-gate thresholds, replay requirement, and kill-switch owner — mechanically, without per-agent negotiation.

The record this role produces is *not* a risk assessment. Classification is an *inherent-configuration* description: four independently-scored axes (capability, blast radius, autonomy, data sensitivity), signed, version-controlled, keyed to the agent's lifecycle identifier. The register row that composes classification + control-effectiveness + residual risk is owned by [`ai-risk-engineer`](../../ai-risk-engineer-learning) (level 25, peer). This module makes that division of labour operational.

The hard peer boundary this module respects: frontier-model dangerous-capability evaluation belongs to [`agentic-safety-engineer`](../../agentic-safety-engineer-learning) (level 40, peer). This role consumes the capability-floor policy they produce — it does not run RSP / Preparedness / FSF evaluations itself. Chapter 4 is explicit.

The module delivered by this role is:

- A four-axis classification scheme — capability, blast radius, autonomy, data sensitivity — with per-axis sub-dimensions and band rubrics that two reviewers with the same intake record would score identically.
- A defence of the four axes against the OWASP Agentic AI threat catalog that an auditor can falsify in one question.
- A translation of the Anthropic RSP / OpenAI Preparedness / DeepMind FSF *shape* (graded scale, per-grade evaluation, pre-committed mitigation package) into enterprise capability-fence tiers.
- A seven-field tier-based control profile — identity assurance, scope width, approval gate, review cadence, retention window, replay requirement, kill-switch owner — pre-committed per tier at the organisation level.
- An encoding of Google SAIF's three agent-specific pillars (constrained output, per-session capability caps, boundary enforcement) as tier-specific defaults inside that profile.
- A tier-change gate that produces audit events for [mod-308](../mod-308-audit-attribution-and-action-receipts), tripwires for [mod-309](../mod-309-agent-incident-response), and a handoff to the risk engineer's register — with reversibility via rollback, correction, and suspension.

## Learning objectives

- Design a four-axis classification scheme for agents — (1) capability (reasoning / tool-use / code-execution / network / autonomy depth), (2) blast radius (people affected, reversibility, financial exposure, safety-of-life), (3) autonomy level (advisor → assisted-action → scheduled → unsupervised), (4) data sensitivity (public / internal / confidential / regulated) — and defend the choice of axes against the OWASP Agentic AI threat catalog.
- Adapt Anthropic's Responsible Scaling Policy, OpenAI's Preparedness Framework, and Google DeepMind's Frontier Safety Framework as shape templates — deriving enterprise capability-fence tiers rather than frontier-lab dangerous-capability thresholds.
- Compose a tier-based control profile — per tier, declare (identity assurance, scope width, approval gate, review cadence, retention window, replay requirement, kill-switch owner) — so an agent dropped into Tier 3 automatically inherits the correct controls.
- Encode Google SAIF's agent-security pillars (constrained output, per-session capability caps, boundary enforcement) as tier-specific defaults.
- Route the classification output to the `ai-risk-engineer` (level 25) risk register — this role classifies the agent system; that peer updates the inherent / residual / control-defeated risk record.
- Map every tier change gate to an audit event in [mod-308](../mod-308-audit-attribution-and-action-receipts) and to an incident-response tripwire in [mod-309](../mod-309-agent-incident-response) so reclassification is visible and reversible.
- Cite the boundary to `agentic-safety-engineer` (level 40) — frontier-model dangerous-capability evaluation methodology stays with that peer; this role's tiering is bounded at enterprise capability-fences.

## Chapter index

1. [Risk classification as an engineering artefact](01-classification-as-an-engineering-artefact.md) — why the classification record is upstream of every control, the distinction between classification (this role) and risk assessment (`ai-risk-engineer`), the four-axis sketch, the seven-field control profile sketch, and the peer boundaries this module operates against.
2. [The four-axis classification scheme](02-four-axis-classification-scheme.md) — per-axis sub-dimensions, four bands per axis, the max-rule for aggregation, the record schema with per-axis rationale, and the five re-classification triggers.
3. [Defending the four axes against the OWASP Agentic AI threat catalog](03-defending-axes-against-owasp-agentic-threats.md) — shape-level crosswalk from agentic threats to axes, three worked cases where single-tier schemes mis-classify, the three threat classes handled by adjacent roles, and the four-part audit-defence package.
4. [Frontier-lab safety frameworks as shape templates](04-rsp-preparedness-fsf-as-shape-templates.md) — the six-field common shape of RSP / Preparedness / FSF, the mechanical translation to enterprise deployment tiers, the capability-floor rule that lets the frontier-safety evaluation constrain the enterprise classification, and the hard boundary with `agentic-safety-engineer`.
5. [The tier-based control profile](05-tier-based-control-profile.md) — seven fields per tier (identity assurance, scope width, approval gate, review cadence, retention window, replay requirement, kill-switch owner), the tier-by-tier default table, how the profile binds at attribution / HITL load / audit emission, and the reconciliation rule that lets the HITL contract only tighten the profile.
6. [SAIF agent-security pillars as tier-specific defaults](06-saif-pillars-as-tier-defaults.md) — constrained output ("no injection"), per-session capability caps ("no runaway"), boundary enforcement ("no scope creep"), tier-by-tier defaults for each pillar, and the SAIF compliance claim composed from the artefacts of this and adjacent modules.
7. [Tier-change gates and the risk-register handoff](07-tier-change-gates-and-risk-register-handoff.md) — the six-field gate input, direction-dependent approver quorum, three downstream emissions (audit event, incident tripwire, risk-engineer handoff), record-ownership division across the three level-25-to-40 roles, and reversibility via rollback / correction / suspension.

## Structure

- `01-…md` … `07-…md`: lecture chapters.
- `exercises/`: one per objective — each produces an artefact (schema, crosswalk, profile template, SAIF-default YAML, gate specification + handoff message) you can hand to an auditor.
- `labs/`: long-form hands-on labs (scaffolded).
- `quizzes/`: knowledge checks (scaffolded).
- `resources.md`: curated primary-source references.

## How to study this module

Read the chapters in order. Chapter 1 fixes the vocabulary — "classification," "tier," "control profile," "record ownership" are used in subsequent chapters in that chapter's sense. Chapter 2 is the per-axis rubric every later chapter and exercise references. Chapter 3 is where the scheme is defended; read the OWASP Agentic AI catalog revision in force at the time of reading before working this chapter's crosswalk. Chapter 4 is the boundary chapter — do not cross it. Chapter 5 is where the controls become specific per-tier defaults; chapter 6 layers SAIF discipline on top; chapter 7 closes the loop with the gate and the handoff.

Each chapter has a matched exercise:

- [exercise-01 — four-axis classification scheme drill](exercises/exercise-01-four-axis-classification-scheme-drill.md) applies chapter 2's rubric to the running `billing-assist-01` agent, produces the signed classification record, and defends it against chapter 3's crosswalk.
- [exercise-02 — RSP / Preparedness / FSF as template comparative read](exercises/exercise-02-rsp-preparedness-fsf-as-template-comparative-read.md) walks the three frameworks for their shape and produces the enterprise capability-floor policy.
- [exercise-03 — tier-based control profile authoring](exercises/exercise-03-tier-based-control-profile-authoring.md) writes the four tier profiles with Rego enforcement rules against the seven fields.
- [exercise-04 — SAIF agent-security pillars tier mapping](exercises/exercise-04-saif-agent-security-pillars-tier-mapping.md) encodes the three SAIF pillars into the profile as tier-specific defaults.
- [exercise-05 — tier-change gate and risk-register handoff](exercises/exercise-05-tier-change-gate-and-risk-register-handoff.md) implements the gate against the seven-field profile and routes the three downstream emissions.

The five exercises compose into the classification slice of [project-301](../../projects/project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/) and feed the end-to-end governance package of [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/).

The peer boundary is load-bearing: when a task reads as "classify, score, set defaults, gate a reclassification," it belongs to this role. When it reads as "roll inherent-and-residual risk into the register row," it belongs to `ai-risk-engineer`. When it reads as "evaluate whether the underlying model has crossed a dangerous-capability threshold," it belongs to `agentic-safety-engineer`. Mis-attributing the three produces classification records that reach beyond their scope or risk registers written by the wrong role.
