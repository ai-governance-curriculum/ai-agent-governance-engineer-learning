# exercise-03: NIST AI RMF and GenAI Profile — agent-lens read

**Estimated effort:** 2 hours

## Objective

Produce an **engineering-facing annotation** of NIST AI RMF 1.0 (AI 100-1) and the GenAI Profile (AI 600-1) that identifies which MEASURE and MANAGE subcategories become load-bearing when the system is an autonomous or semi-autonomous agent, specifies the control-plane primitive that satisfies each, and names the gap between what the framework says and what a deployer must additionally ship.

## Prerequisites

- Chapter 03 — *NIST AI RMF through the agent lens*.
- [NIST AI RMF 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) — read at least sections on the four functions and skim the categories / subcategories under MEASURE and MANAGE.
- [NIST AI RMF Generative AI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile) — read the GenAI risk list and skim the suggested actions.

## Problem statement

You work on an enterprise deployer-side agent-governance program and have been asked to produce a reference annotation for how NIST AI RMF 1.0 and the GenAI Profile map to the agent control plane. The annotation will be used by:

- New agent-governance engineers onboarding onto the team as an orientation document.
- The `ai-governance-analyst` who maintains the framework crosswalk, to understand which subcategories to flag as "needs agent-specific extension" in the crosswalk tool.
- The `ai-evaluation-engineer` who authors release-gate specifications, to understand which runtime signals the agent-governance engineer is responsible for emitting.

## Requirements

Deliver `nist-ai-rmf-agent-lens.md` with these sections:

### Part A — MEASURE subcategories annotated

For **each** of the following MEASURE subcategories, produce an entry:

- `MEASURE-2.6` — AI system is evaluated regularly for safety risks.
- `MEASURE-2.7` — AI system security and resilience.
- `MEASURE-2.8` — Human subject protection.
- `MEASURE-2.9` — AI model is explained, validated, and documented.
- `MEASURE-2.11` — Fairness and bias are evaluated.

Each entry contains:

- **Agent-specific extension** — 2–3 sentences on what this subcategory means specifically for an agent (over and above a non-agentic model).
- **Runtime signal(s) to emit** — specific signals the agent runtime or control plane must emit to satisfy this subcategory. Reference OpenTelemetry-GenAI semantic conventions where applicable.
- **Owner** — this role, `ai-risk-engineer`, `ai-evaluation-engineer`, or shared.
- **Framework gap** — one sentence naming what AI 100-1 does *not* say about the agent version, and which module in this track closes the gap.

### Part B — MANAGE subcategories annotated

For **each** of the following MANAGE subcategories, produce an entry in the same shape as Part A, with "Runtime signal" replaced by **Control-plane primitive invoked**:

- `MANAGE-2.1` — Treatment is planned and executed.
- `MANAGE-2.3` — Mechanisms are in place to supersede, disengage, or deactivate.
- `MANAGE-2.4` — Procedures are followed to respond to and recover from a previously unknown risk.
- `MANAGE-3.1` — AI risks and benefits from third-party resources are regularly monitored.
- `MANAGE-4.1` — Post-deployment AI system monitoring plans are implemented.
- `MANAGE-4.3` — Incidents and errors are communicated to relevant stakeholders.

### Part C — GenAI Profile risks: agent amplification matrix

From the AI 600-1 list of GenAI risks (Confabulation, Dangerous content, Data privacy, Harmful bias and homogenization, Human-AI configuration, Information integrity, Information security, IP, Obscene/abusive content, Value chain and component integration, Environmental impacts, CBRN), produce a matrix with these columns:

| GenAI risk | Does the agent extend this risk into an action? (Y/N) | Primary surface that catches the action-extended version | Primary control-plane primitive | Primary NIST subcategory |
|---|---|---|---|---|

Populate at least **eight rows** (pick the ones most load-bearing for enterprise agents).

### Part D — Reading-rule statement

Close with a short section (≤ 250 words) answering, in your own words:

- When is a non-agent-specific NIST subcategory "inherited unchanged" from the risk-engineer's work?
- When does it require an agent-specific extension authored by this role?
- Which specific runtime signal or control-plane primitive makes that extension testable?

## Acceptance criteria

- All five MEASURE entries and all six MANAGE entries are populated.
- The matrix in Part C has at least eight rows and every row names a *specific* control-plane primitive (not "security" — rather "the MCP server attestation under NIST SP 800-204D" or similar).
- Every cited subcategory uses the correct identifier format (`MEASURE-2.x`, `MANAGE-x.y`) and the content for each matches the AI 100-1 definition.
- The reading-rule statement is engineering-actionable — someone reading it should know how to decide the inherit-vs-extend question for a subcategory you did not cover in Parts A / B.

## Stretch goals

- Extend Part A and Part B to cover **all** MEASURE and MANAGE subcategories (not just the agent-load-bearing subset).
- Pair with exercise-02 by linking each annotated subcategory to a concrete AgentRA runtime signal or control-plane primitive from that exercise.
- Produce a one-page "**agent extension cheatsheet**" that collapses Parts A, B, and C into a wall-poster-grade reference.
