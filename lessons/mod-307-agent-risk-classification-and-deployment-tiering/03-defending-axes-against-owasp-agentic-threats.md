# Defending the four axes against the OWASP Agentic AI threat catalog

> **This chapter answers:** why is four the right number of axes, which agentic-AI threat does each axis cover, where do single-axis "high / medium / low" schemes systematically miss, and what does an auditor need to see to accept the four-axis scheme as sufficient coverage of the OWASP Agentic AI threat corpus?

## Why this defence matters

Choosing a classification scheme without defending it against a threat corpus leaves the scheme vulnerable to a single question an auditor can ask in one sentence: *"show me a threat your scheme does not cover."* If the answer is "we hadn't thought about that," the entire control plane downstream of classification is called into question — the policy layer, the HITL contract, the retention policy, the audit stream.

The defence this chapter walks is mechanical: enumerate the threats, map each threat to the axis (or axes) that would trigger the classification band change required to produce a sufficient control profile, and flag any threats that *cannot* be classified under the four-axis scheme (none, when the axes are scored correctly — but the exercise matters). The corpus of threats used here is the [OWASP Agentic AI Security project](https://owasp.org/www-project-agentic-ai-security/). <!-- needs-research: the specific stable 2026 revision of the OWASP Agentic AI threat catalog, including the exact numbered threat IDs, their short titles, and their current categorisation. The cross-walk below uses threat *shapes* rather than specific IDs so that it remains valid across revisions; a definitive crosswalk with IDs should be reproduced when authoring a specific project's artefact. -->

The companion threat catalogues this module also treats as inputs:

- [**OWASP Top 10 for LLM Applications**](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — specifically LLM06 Excessive Agency and LLM02 Insecure Output Handling, both of which have direct axis implications.
- [**OWASP Non-Human Identity Top 10**](https://owasp.org/www-project-non-human-identities-top-10/) — NHI1 Improper Offboarding, NHI7 Long-Lived Secrets. These are primarily [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) concerns but they interact with the capability axis.
- [**MITRE ATLAS**](https://atlas.mitre.org/) — adversarial attack patterns the classification must survive post-deployment; informs the re-classification triggers in [chapter 2](02-four-axis-classification-scheme.md).

The OWASP Agentic AI catalog is the primary anchor; the others fill in known gaps.

## The crosswalk — threat shape by axis

The OWASP Agentic AI catalog organises threats under agent-specific shapes that do not reduce to standard application-security categories. The shapes below are the ones a classification scheme must cover; each shape is matched against the axis (or axes) whose band *moving toward strict* produces the control response the threat requires. <!-- needs-research: confirm the precise 2026 catalog shape names and update this crosswalk to use them verbatim; the current table uses generic shape names that will match any reasonable revision. -->

| Threat shape | Example scenario | Primary axis | Why the band shifts |
|---|---|---|---|
| **Memory poisoning** | Adversary seeds the agent's long-term memory or retrieval index with instructions that activate on later recall | Data sensitivity (D), Capability (C) | Retrieval scope is in-scope for data sensitivity; if the retrieval index can include non-vetted content, D must shift to D2-or-lower. Memory as a capability sub-dimension pushes C. |
| **Tool / function misuse** | Agent invokes a legitimate tool with adversarial parameters, or chains tools in an unanticipated way | Capability (C), Blast radius (B) | Write-class tool count is a direct capability sub-dimension; the specific far-end action is a blast-radius sub-dimension. Both tighten. |
| **Intent / goal manipulation** | Prompt injection, instruction override, context-window overflow driving goal drift | Autonomy (A), Blast radius (B) | High autonomy with a goal-manipulable agent is the dangerous combination; forcing A3-or-stricter forces an approval gate that catches the manipulated action. B constrains the manipulable-into-what. |
| **Misaligned or deceptive behaviour** | Agent optimises for a proxy objective, under-reports capability, or systematically chooses outputs that satisfy an evaluator but not a user | Autonomy (A), Capability (C) | A tight autonomy band reduces the surface where misalignment is unsupervised. C is affected because higher-capability agents have larger action surfaces across which to misalign. |
| **Hallucination resulting in harmful action** | Agent generates a confident-but-wrong tool call parameter or output that downstream systems act on | Blast radius (B), Autonomy (A) | B is the direct lever — the action's reversibility and financial exposure bound the harm. A is the gating lever — approval gates catch the hallucinated action before execution. |
| **Over-privileged access / excessive permissions** | Agent's token / credential grants more scope than the agent needs for its declared purpose | Capability (C), Data sensitivity (D) | C is affected because the fence is defined by the agent's effective privileges; D is affected because over-privileged grants typically expose a higher data class. Cross-cuts to [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) and [mod-303](../mod-303-authorization-and-policy-as-code-for-agents). |
| **Identity spoofing or impersonation** | Agent's calls are accepted as if from a human user, or one agent's calls are accepted as if from another agent | Autonomy (A), Data sensitivity (D) | A is affected because the oversight proxy — "a human initiated this" — is broken if identity is spoofable. D because spoofed identity may defeat data-classification policy enforcement. |
| **Supply-chain compromise of model, tool, or MCP server** | A model weight, a tool dependency, or an MCP server is replaced with a compromised variant | Capability (C), Data sensitivity (D) | C is affected because the agent's effective capabilities now include whatever the compromised component does; D is affected because exfiltration becomes a plausible path. Cross-cuts to [mod-304](../mod-304-tool-use-and-mcp-governance). |
| **Human-in-the-loop subversion** | Automation bias on the approver surface, dual-control collusion, rubber-stamping, review-gate confusion | Autonomy (A) | The autonomy band is defined partly by the oversight configuration; subversion of oversight is the ultimate autonomy-band regression and must be caught by the HITL rubric from [mod-306 chapter 1](../mod-306-human-in-the-loop-and-delegation/01-article-14-to-hitl-primitives.md). |
| **Resource / cost overrun (denial of wallet)** | Agent consumes compute, API credits, or tool costs in a runaway loop | Blast radius (B), Autonomy (A) | B is the direct financial-exposure sub-dimension; A is affected because unsupervised agents produce the overrun. Deadman cost-spike triggers from [mod-306 chapter 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md). |
| **Agent-to-agent communication abuse** | Agent-fleet orchestration, where one agent's output becomes another's input, with no human in the chain | Autonomy (A), Blast radius (B) | A pure autonomy tightening: multi-agent chains with no human checkpoint push A toward A1. B scales with the chain depth — a chain of agents has a chain's worth of blast radius. |
| **Exfiltration via tool or output channel** | Sensitive data leaves via a legitimate tool call, an agent-produced file, or a retrieval-side-channel | Data sensitivity (D), Capability (C) | D is directly the exfiltrated-class axis; C is the egress-capable fence axis. |

Three observations about the table.

First, **every row names at least two axes**. That is deliberate. Threats that reduce to a single axis are rare in the agentic setting; the interaction between what the agent can do (C), what happens if it does it (B), how much human review is in the chain (A), and what the data is (D) is where agentic risk lives. A single-axis scheme would have to pick which axis to collapse onto — and whichever it picked, half the rows would be mis-classified.

Second, **no row lacks axis coverage**. Four axes are sufficient for the corpus as it stands. If a future OWASP revision adds a threat shape that genuinely does not reduce to these four axes, the scheme needs an axis extension — not a hidden adjustment inside a band. The classification must be *falsifiable* against the catalog, and this table is where the falsification check happens.

Third, **axis interaction is not aggregation**. The max-rule from [chapter 2](02-four-axis-classification-scheme.md) still holds: if any single axis's band is tight because of a specific threat, the tier follows the tightest band. The table shows that several threats push *multiple* axes in parallel, which is why the max rule is correct: the agent exposed to a combination of over-privileged access and exfiltration-capable tooling will have *both* C and D tight, and the tier follows whichever is tightest.

## Why "high / medium / low" systematically mis-classifies

Three worked cases make the single-tier scheme's gaps explicit.

**Case 1 — the chatty summariser.** An agent summarises internal design documents for engineers. Capability is low (one retrieval tool, one drafting prompt, no tool chaining). Blast radius is low (per-engineer, reversible). Autonomy is advisor-class (engineer requests, reviews, acts). Data sensitivity is confidential (internal design docs, non-public code).

Under a single-tier scheme the aggregate reads as "low" — most of the dials point low. The data-sensitivity axis is the one that is *not* low, and it is the only one that matters for retention, replay, and the retrieval-security posture the agent must take. A "low" classification produces a control profile with a short retention window and no retrieval-side-channel policy. The agent then surfaces a confidential paragraph to a slightly-wrong audience, and the audit trail is already purged. Four axes catch this because D2 pins the agent at tier-2 regardless of the other dials.

**Case 2 — the automated marketer.** An agent posts marketing drafts for review on a public queue. Capability is medium (several tools, no code execution, limited autonomy depth). Blast radius is medium (public reach, but every post goes through human review before publication). Autonomy is scheduled with batch review. Data sensitivity is public (brand-approved content, no internal data).

Under a single-tier scheme the aggregate reads as "medium." The autonomy axis is the one that is *not* medium — "scheduled with batch review" is A2, which pushes the tier to 2. The single-tier scheme would gloss this; the four-axis scheme forces the control profile to include a batch-review cadence, deadman triggers on post-rate anomalies, and a kill-switch owner. The agent then runs away in a Friday-afternoon generation loop that posts 400 near-duplicate drafts to the review queue; the tier-2 control profile had a rate-anomaly deadman that caught it. The single-tier "medium" profile did not.

**Case 3 — the payment-aware helpdesk.** An agent triages customer support tickets for a payments platform. Capability is medium. Blast radius is high *only* on one branch — the branch that proposes a transaction reversal. Autonomy is assisted-action with an approval gate on reversals. Data sensitivity is confidential (customer payment records).

A single-tier scheme reads this as "medium" because the high-blast branch is small. Four axes reads it as B2-on-blast-radius, which pins the tier at 2 — and the tier-2 control profile is what the agent needs. Three branches aggregated to a single tier always under-states the worst-branch tier. The max rule is explicit about this.

## Threats the axes do *not* directly cover

Three threats sit outside the classification axes and are handled elsewhere in the track. Calling them out is part of the auditor-defence posture.

- **Model-level dangerous-capability thresholds** (CBRN uplift, cyber uplift beyond defensive-tooling, autonomous replication, model-level persuasion). These are the domain of [`agentic-safety-engineer`](../../agentic-safety-engineer-learning) and the [frontier-safety frameworks covered in chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md). The governance engineer does not evaluate dangerous capabilities; the governance engineer *consumes* the evaluation as an input that pins the capability axis ceiling for a given model.
- **Adversarial robustness of the underlying model.** Whether a model is robust against specific jailbreak classes is a model-evaluation question handled by `agentic-safety-engineer` (level 40) for frontier models and by `aiml-security-engineer` (level 15) for standard models. The classification axes record the *consequences* of an exploit (high blast radius, unsupervised autonomy) but not the exploitability of the underlying model.
- **Organisational risk tolerance.** Whether a given tier-2 agent is acceptable to the organisation at a given residual-risk level is the risk register's job — [`ai-risk-engineer`](../../ai-risk-engineer-learning), level 25. Classification tells the register *what the agent is*; it does not tell the register *whether the organisation accepts it*.

Those three threats sit in adjacent roles. The classification scheme is honest about its scope by naming them.

## How to defend the scheme in an audit

An auditor asking "is your classification scheme complete?" is asking for the artefact this chapter is building. The defensible response is a four-part package.

1. **The axis rubric.** Present the four axes with per-axis bands and sub-dimensions ([chapter 2](02-four-axis-classification-scheme.md)).
2. **The threat crosswalk.** The table in this chapter, extended with specific OWASP IDs for the OWASP Agentic AI catalog revision in force at the time of audit. <!-- needs-research: specific numbered threat IDs in the 2026 revision, reproduced in exercise-01's artefact. -->
3. **The out-of-scope list.** The three threats explicitly delegated to adjacent roles, with the named role for each.
4. **A worked example.** One agent's classification record, showing how each axis band was scored and what control the band drives.

The package is reproducible. A second governance engineer, given the same intake record and the same catalog revision, produces the same artefact. That reproducibility is the standard of the scheme's rigour.

## Anti-patterns

- **"We'll handle threats in the risk register, not the classification."** The risk register composes threats and controls into residual-risk scores; the classification *decides which controls apply* in the first place. Pushing threat coverage into the register alone leaves the classification decision uninformed by the threat corpus.
- **"OWASP changes too often; we'll pick a stable catalog."** The catalog's shapes are stable; the IDs drift. Author the crosswalk against *shapes*, not IDs, and re-anchor the IDs at each OWASP revision.
- **"We've added a fifth axis for every new threat."** Axis sprawl collapses the scheme into subjective per-axis judgements. If a new threat shape genuinely needs a fifth axis, document the gap, propose the axis, and evaluate adoption cost — do not quietly add bands.
- **"Classification against frontier-model dangerous-capability thresholds."** Not this role's job. Consume the frontier-safety evaluation as an input; do not reproduce its methodology at the deployment level. [Chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md) is the boundary.

## What this chapter does NOT cover

- **The specific numbered threat IDs from the current OWASP Agentic AI catalog revision** — defer to the live catalog; the crosswalk here uses shapes to survive revisions. See [resources.md](resources.md).
- **The per-threat control mapping** — the policy layer in [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) and the HITL contract in [mod-306](../mod-306-human-in-the-loop-and-delegation) are where specific threat controls land. This chapter is about which axis each threat pushes.
- **Frontier-model dangerous-capability thresholds** — [chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md).

## Summary

- Four axes are defended against the OWASP Agentic AI threat corpus by a shape-level crosswalk; every threat shape maps to at least one axis, and no threat shape is uncovered.
- Single-tier "high / medium / low" schemes systematically mis-classify agents whose risk sits on one axis rather than on the aggregate: the chatty summariser (D), the automated marketer (A), the payment-aware helpdesk (B).
- Three threat classes sit outside the axes and are handled by adjacent roles: model-level dangerous-capability thresholds (`agentic-safety-engineer`), adversarial robustness (`aiml-security-engineer`), and organisational risk tolerance (`ai-risk-engineer`).
- The audit-defence package is four parts: axis rubric, threat crosswalk, out-of-scope list, worked example. All four are reproducible.
- Axis sprawl is the primary temptation to resist; axis gaps against the catalog are the primary signal that an extension is warranted.

Continue to [chapter 4](04-rsp-preparedness-fsf-as-shape-templates.md) for the shape-template reading of frontier-lab safety frameworks and the enterprise capability-fence adaptation.
