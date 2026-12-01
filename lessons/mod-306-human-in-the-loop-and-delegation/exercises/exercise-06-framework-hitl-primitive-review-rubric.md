# exercise-06: Framework HITL primitive review rubric

> Companion to [chapter 6 — Framework HITL primitives](../06-framework-hitl-primitive-review.md).

**Estimated effort:** 1.5 hours

## Objective

Produce a defensible, signed framework-review artefact that scores a specific agent framework against the six-dimension rubric from chapter 6, documents the evidence per dimension, lists the compensating controls required, and makes a specific recommendation — `approve for tier-X`, `conditional approve with wrapper`, or `veto`.

This is the artefact you produce whenever a product team proposes using a new framework for a new agent. The deliverable must be rigorous enough that a change in framework version triggers a re-review with the previous review as a baseline.

## Scenario

Pick ONE framework from the list in chapter 6 (LangGraph, OpenAI Agents SDK, Anthropic Claude Agent SDK, Google ADK). You will:

- Install (or at minimum read the official documentation of) the framework.
- Build a minimal proof-of-concept that demonstrates each of the six dimensions, or demonstrates where it falls short.
- Score the framework against the rubric with evidence.
- Author the review artefact.
- Recommend the specific compensating controls required for tier-1 use, if any.

If you have time, repeat for a second framework and produce a comparison table.

## Prerequisites

- Chapter 6 of this module — the six-dimension rubric and the chapter's scoring of each framework.
- Chapters 1, 4, 5 — the primitives you are evaluating the framework against.
- Access to the framework's official documentation:
  - [LangGraph](https://langchain-ai.github.io/langgraph/)
  - [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
  - [Anthropic Claude Agent SDK](https://docs.anthropic.com/en/api/agent-sdk/overview)
  - [Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/)

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-06-framework-review/`:

1. **`review/framework-<name>-v<version>.md`** — the signed review artefact. Required sections:
   - **Framework identification**: name, version evaluated, source URL, commit hash if applicable.
   - **Rubric scoring**: one row per dimension (6 rows) with the score (0–3), two to three sentences of evidence, and a citation to the framework's documentation or your proof-of-concept.
   - **Total score**: sum of the six dimensions.
   - **Recommendation**: approve-for-tier-X, conditional-approve, or veto. Justification keyed to the total and to specific low-scoring dimensions.
   - **Compensating controls required**: the specific wrapper code, policy, or operational control required for tier-1 use on this framework. One entry per low-scoring dimension.
   - **Re-review trigger**: the specific condition that triggers a re-review (framework version bump, CVE affecting the HITL path, policy change).
   - **Signature block**: reviewer identity, date, signing key reference.
2. **`poc/`** — the proof-of-concept code demonstrating the dimensions. Required:
   - A minimal agent that pauses before executing a tool call (dimension 2).
   - The pause carries a structured payload (dimension 4).
   - On resume, an event is emitted (dimension 5 — or evidence this requires wrapping).
   - A suspension flag the agent checks (dimension 6).
3. **`compensating-controls/`** — if your recommendation is conditional-approve, the specifications of the wrappers the fleet must supply:
   - `receipt-wrapper.md` — the shape of the receipt layer that the framework does not emit natively.
   - `suspension-wrapper.md` — the shape of the deadman-check wrapper around the framework's pre-tool hook.
   - `safe-point-guideline.md` — the developer discipline that prevents interruptable-at-unsafe-point failures.
4. **`README.md`** — a 200-word summary that would go to the governance director for sign-off. Must include: framework + version, score, recommendation, top compensating-control requirement, re-review trigger.

## Steps

1. **Read the framework's HITL documentation front-to-back.** Make a note of every primitive the framework claims to support.
2. **Build the proof-of-concept.** For each dimension, either (a) demonstrate the primitive working, or (b) demonstrate the primitive does not exist natively and must be wrapped. Keep the PoC small — a single agent with 1–2 tools is enough.
3. **Score each dimension honestly.** The temptation is to score higher than the framework deserves to simplify the recommendation; resist. A 1 that honestly captures a gap is more valuable than an aspirational 2.
4. **Write the review artefact.** Cite the documentation page for every claim. Quote the specific function signature or configuration that supports each score.
5. **Author the compensating controls.** For every dimension below 3, name the wrapper, the policy, or the discipline that compensates. If a dimension cannot be compensated for (e.g., a framework that cannot persist state at all), document that and recommend against the framework.
6. **Sign and date.** This is a governance artefact; the signature is not optional.

## Acceptance criteria

- The review artefact includes all seven required sections.
- Every dimension score is accompanied by two-to-three sentences of evidence with a source citation.
- The total matches the sum of the dimension scores.
- The recommendation is consistent with the total: < 10 → veto; 10–13 → conditional approve; 14+ → approve. Deviations require explicit justification.
- The compensating-controls directory contains a file per low-scoring dimension with concrete content, not placeholders.
- The proof-of-concept actually runs. A reviewer following the `poc/README.md` can reproduce.
- The README summary is 200 words or fewer and includes the five required fields.

## Stretch goals

- Repeat for a second framework and produce a `comparison.md` with the two frameworks side-by-side, dimension-by-dimension. Which framework wins on which dimension? Is the winner clear, or is the choice workload-specific?
- Add a *drift-tracking* appendix: look at the last three minor version releases of the framework. For each release, identify whether any HITL-relevant surface changed. Project the likely cadence of re-reviews.
- Contribute an improvement upstream — file an issue or PR on the framework's repo for one of the low-scoring dimensions, with a proposed primitive that would raise the score. Attach the issue link to the review.

## How this fits the capstone

This exercise produces the framework-review artefact that governs which framework `project-302` and `project-303` deploy their agents on. The artefact is referenced from the registration intake of [mod-305 chapter 2](../../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md) — an agent's intake must cite a framework review current within the certification period.
