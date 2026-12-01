# exercise-01: Level ladder scope and deferral map

**Estimated effort:** 2 hours

## Objective

Produce a **one-page level-ladder scope + deferral artifact** for the AI Agent Governance Engineer role that you could paste onto a real team's wiki on your first week. By the end of this exercise you should be able to take any inbound request and route it — within 30 seconds — to this role, a peer, or a redirect, with a defensible justification grounded in the AI Governance family's level ladder.

## Prerequisites

- Read chapter 01 — *Role scope on the AI Governance level ladder*.
- Read chapter 07 — *Engagement contract with peer and adjacent roles* for the contract shape.
- Skim [`PREREQUISITES.md`](../../../PREREQUISITES.md) and [`CURRICULUM.md`](../../../CURRICULUM.md) for the ownership rule the track uses.

## Problem statement

You have just been hired as the first AI Agent Governance Engineer at *NimbusFinance*, a mid-size financial services company. NimbusFinance has:

- Three internal agents already in production built by the AI engineering team.
- A model-risk engineer (level 25) you share a reporting line with.
- An AI governance analyst (level 15) who was recently hired and is still learning the role.
- An AI platform team (level 40 adjacent) that owns the production AI infrastructure but has never been asked to operate an agent-specific control plane.
- No agentic-safety engineer (level 40), no senior AI governance architect (level 50), and no head of AI governance (level 60) — those escalations route to the Chief Risk Officer.
- A legal / privacy counsel organisation out-of-family.
- A SOC team that has never handled an agent incident.

Within your first week you must publish a **one-page scope + deferral artifact** that the rest of the organisation can route against.

## Requirements

Deliver `nimbusfinance-agent-governance-scope-v1.md` with these sections:

1. **One-sentence role scope** that any VP could read.
2. **Six-surface coverage statement** — for each of the six control-plane surfaces from chapter 02, a one-line statement of what this role ships in NimbusFinance's context.
3. **Ownership table** in the shape:

   | Topic / typical question | Owner | Notes |
   |---|---|---|

   Populate at least **15 rows** covering realistic inbound questions — e.g., *"The HR assistant agent is still issuing calendar invites on behalf of a developer who left last quarter — what do we do?"*, *"Legal just forwarded the Colorado AI Act — do we care?"*, *"Our model-risk engineer wants to know whether the agent extension of their red-team methodology is on our roadmap."*

4. **Deferral map** — four tables in the chapter-07 shape (**Delivers to**, **Consumes from**, **Defers to entirely**) for:
   - `ai-risk-engineer` (level 25)
   - The AI engineering team member who builds the agents (position equivalent to `agentic-ai-engineer` at level 30)
   - The AI platform team lead (equivalent to `agent-platform-engineer` at level 40)
   - The legal / privacy counsel organisation (out-of-family)

   Since NimbusFinance has no `ai-evaluation-engineer` (level 35) or `agentic-safety-engineer` (level 40) today, note explicitly for each of those roles: *the escalation path and what you will do in the interim*.

5. **A redirect-script section** — three sample scripts for redirects you expect to run often:
   - A Slack-grade redirect to the ML / model-risk engineer for a model-level question.
   - An email-grade redirect to SOC / DFIR for a potential forensic request.
   - A redirect to legal for a regulatory-interpretation question.

6. **Risk-of-scope-collapse section** — one or two paragraphs naming the top three ways this role's scope could collapse in the first 90 days at NimbusFinance (e.g., "being absorbed into the analyst role because there is no one else doing inventory", "being treated as the model-risk engineer because no one else reads NIST AI RMF", "being treated as legal counsel for the EU AI Act"), and the explicit countermeasure for each.

## Acceptance criteria

- The one-sentence scope is readable by someone who has never heard of this role.
- Every ownership-table row cites either the level-ladder position of the owner (15 / 25 / 30 peer / 40 / out-of-family) *or* names the specific out-of-family function.
- All four deferral tables are populated with at least three rows per column (Delivers / Consumes / Defers).
- The redirect scripts are short enough to paste into a Slack message or an email reply.
- The risk-of-scope-collapse section addresses specific NimbusFinance realities, not generic risks.
- The artifact fits on roughly one printed page (≈ 700–900 words) when all tables are rendered.

## Stretch goals

- Add a **90-day scope-defence backlog**: five concrete deliverables you will ship in the first 90 days whose visible existence prevents the scope collapses you named.
- Produce a second version of the artifact for a hypothetical employer where *every* peer role exists — contrast the two to see how much of this role's work is naturally shaped by peer availability.
- Translate the artifact into a diagram (level ladder on the vertical axis, surfaces on the horizontal, with ownership labels per cell) and attach it alongside the Markdown.
