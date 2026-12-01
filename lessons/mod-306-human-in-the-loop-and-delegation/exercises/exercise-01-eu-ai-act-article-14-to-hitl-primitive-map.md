# exercise-01: EU AI Act Article 14 → HITL-primitive map

> Companion to [chapter 1 — Article 14 translated into HITL primitives](../01-article-14-to-hitl-primitives.md).

**Estimated effort:** 2 hours

## Objective

Produce a rigorous, machine-readable mapping from each paragraph of [EU AI Act Article 14](https://artificialintelligenceact.eu/article/14/) to the specific human-in-the-loop primitives from chapter 1 (review gate, approval gate, override, interrupt, deadman switch), applied to a concrete agent, with evidence of what receipt each primitive emits and which Article 14 obligation that receipt discharges.

The deliverable is not a prose essay — it is a signed artefact an auditor could use to answer "where in your system is Article 14(4)(e) satisfied?" in one query.

## Scenario

Continue with `support-triager-01` from [mod-305 exercise-01](../../mod-305-agent-lifecycle-governance/exercises/exercise-01-iso-42005-shape-intake-form-for-an-agent.md) and its intake artefact. Treat the agent as:

- Tier-2 classification.
- Purpose: triage inbound Zendesk tickets.
- Fence: `mcp://zendesk/ticket.read`, `mcp://zendesk/note.write`, `mcp://pricing/query` (added after a scope discussion), `mcp://comms/email.send` (intentionally left in the fence for high-value escalations).
- Blast-radius notes: outbound email to customers is high-blast; internal notes are low-blast; pricing queries are read-only.
- Users in-scope: EU + US; one subject has elected an Article 22 opt-out two weeks ago.

If you did not complete [mod-305 exercise-01](../../mod-305-agent-lifecycle-governance/exercises/exercise-01-iso-42005-shape-intake-form-for-an-agent.md), stub an equivalent intake summary under `intake/support-triager-01-summary.yaml` — the mapping you produce here will reference it.

## Prerequisites

- Chapter 1 of this module — the five primitives and the table of which obligation each satisfies.
- Chapter 2 of mod-305 — the registration intake's `blast_radius`, `tier_requested`, and fence fields.
- Article 14 of the EU AI Act — read the whole article verbatim, not a summary. Pay attention to 14(4)(a)–(e) and 14(5)'s two-person principle.

## Deliverables

Place under `project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/exercise-01-hitl/` in your own repo or scratch directory:

1. **`map/article-14-to-primitives.yaml`** — the complete mapping, keyed by Article 14 paragraph and subpoint, with the primitive(s) that satisfy it, the receipt type the primitive emits, and the specific agent configuration that invokes it.
2. **`agents/support-triager-01.hitl.yaml`** — the HITL contract for the agent: the list of action classes → primitives, approver pools (role-scoped), timeouts, receipt schemas. One file per agent in the real fleet; this exercise does just one.
3. **`policies/primitive-coverage.rego`** — at least five rules that verify the mapping is complete for a given agent. Required rules:
   - Every tier-1 or tier-2 agent has at least one approval gate configured.
   - Every tier-1 or tier-2 agent has at least one deadman trigger configured.
   - Every agent whose fence contains a tool with `destructive: true` has an approval gate on that tool.
   - Every agent operating in the EU has an Article 22 opt-out propagation policy (enforced at the policy layer).
   - Every agent's HITL contract lists at least one interrupt-capable channel.
4. **`README.md`** — a 300-word maximum rationale explaining:
   - Which Article 14 paragraphs you treated as satisfied by product features vs. by organisational policy, and why. (Hint: 14(1), 14(4)(a)–(e) are overwhelmingly product; 14(3) is organisational.)
   - How your mapping handles the Article 22 opt-out subject — i.e., which primitive is responsible for recognising that subject and denying automated processing.
   - One ambiguous paragraph in Article 14 and how you resolved the ambiguity in your mapping.

## Steps

1. **Read Article 14 verbatim.** Make a list of every obligation phrase: "designed and developed in such a way …", "effectively overseen by natural persons …", "the measures shall be commensurate with …". Each phrase is a candidate row in your map.
2. **Draft the map paragraph-by-paragraph.** For each obligation, name the primitive(s). Use chapter 1's table as a starting point; expect to split or merge rows as you work.
3. **Write the agent-level HITL contract.** For `support-triager-01`, enumerate the action classes (internal-note write, pricing query, external email send), pick the primitive, pick the approver pool from the role catalogue (tier matrix in [chapter 7](../07-override-hierarchy-and-post-hoc-review.md) is forward reference), set the timeout per tier, point at the receipt schema.
4. **Encode the coverage rules in Rego.** Run them against the agent-level contract. Write deliberate failures — a contract missing the deadman trigger, a contract missing the Article 22 propagation — and verify each rule catches it.
5. **Red-team your map.** Pick the role of an auditor and ask: "where in this map is 14(4)(e) stop button satisfied?" Can you answer with a specific primitive + receipt type in one jump? If not, revise.

## Acceptance criteria

- The map covers Article 14(1)–(5) with no gaps. Every obligation has at least one primitive-or-policy row mapped to it, with a one-line evidence phrase.
- `agents/support-triager-01.hitl.yaml` lists every action class in the agent's fence; each action class has an assigned primitive; no action class is "no HITL."
- Each primitive row names the specific receipt schema it emits. Receipts match the schemas in chapters 2, 4, 5, and 7.
- The Article 22 opt-out subject is denied at the policy layer *before* the agent's reasoning, not at the gate. The policy rule is present and the map references it.
- All five Rego rules pass on your contract and fail on three deliberately-broken variants (one missing the approval gate, one missing the deadman trigger, one missing the Article 22 propagation).
- The rationale document explicitly addresses the three questions.

## Stretch goals

- Extend the map to include [Article 72](https://artificialintelligenceact.eu/article/72/) (post-market monitoring) and [Article 73](https://artificialintelligenceact.eu/article/73/) (serious incident reporting) — identify which receipts feed Article 72 logs and which primitive firings may constitute an Article 73 event.
- Cross-walk your map to [ISO/IEC 42001:2023](https://www.iso.org/standard/42001) Annex A clauses — specifically the operational-controls clauses — and flag any clauses your HITL contract does not yet satisfy.
- Produce a one-page dashboard spec that visualises, per agent, which Article 14 obligations are "green" (configured + tested in the last 30 days) vs. "yellow" (configured, untested) vs. "red" (not configured).

## How this fits the capstone

This exercise produces the HITL-contract artefact for one agent of `project-302`. The same schema is used for every subsequent agent. Exercises 2–6 extend this artefact with concrete fields: exercise-02 adds the consent receipt it references, exercise-04 adds the approval gate specifications it names, exercise-05 adds the deadman triggers, exercise-06 adds the framework the contract is deployed on. Keep your schema versioned.
