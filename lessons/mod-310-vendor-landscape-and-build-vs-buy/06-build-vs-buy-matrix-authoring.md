# Build-vs-buy matrix authoring — per control-plane surface

> **This chapter answers:** given the per-vendor positioning records from [chapters 2–5](02-identity-side-vendor-landscape.md), how does the role compose them into a single, defensible per-surface build-vs-buy matrix that a governance council, an auditor, and procurement can each read, with a recommendation per surface and a cost model that treats the hand-rolled baseline as a real option rather than a free default?

## The shape of the matrix

The matrix is per surface, not per vendor. The decision the organisation must answer is "for *this* surface, what is the right mix of build, buy, and hybrid, and why?" — across all seven surfaces.

The canonical matrix row:

| Surface | Hand-rolled baseline score | Top vendor(s) + score | Recommendation | Residual in-house effort | Attestation tier required | Primary gap if we buy | Primary risk if we build |
|---|---|---|---|---|---|---|---|
| 1. Identity | `2` (Okta + mod-302 claim profile extension) | Okta Agent IQ `2`, Astrix `2` on sub-surface 3 | Buy | 0.5 FTE (registry ETL, claim-profile extensions) | High (runtime path) | Entity-schema fit for the mod-302 claim profile | Staffing an IdP-platform team |
| 2. Authorisation | `2` (hand-rolled OPA + mod-303 ch 9 suite) | Styra DAS `2–3` on cell_1.e (impact analysis) | Hybrid — build the engine, buy impact-analysis + decision-log pipeline if Styra GA | 2 FTE | High (runtime path) | Policy exit cost | Policy drift over time without impact-analysis tooling |
| 3. Tool use / MCP | `2` (mod-304 registry + gateway + supply-chain pipeline) | Arcade/Composio `1–2` on sub-surface 1 for SaaS slice | Hybrid — registry + gateway in-house; buy broker for commodity SaaS | 2 FTE | High (runtime path) | Registry-authority preservation | Build burden on tool pipeline |
| 4. Lifecycle | `1` (hand-rolled registry + SCIM) | ServiceNow AI Control Tower `2–3`, Credo AI `2–3` | Buy use-case registry; keep agent-registry schema customisation in-house | 0.5 FTE | Medium (documentation / workflow) | Schema extension depth | Building GRC-style workflow from scratch |
| 5. Oversight | `2` (CIBA + approval service + consent receipts from mod-306) | AI-governance platforms `2` (workflow), no agent-native oversight vendor | Build; buy workflow only if also buying the use-case registry | 1 FTE | Medium | — | — |
| 6. Audit | `2` (OTLP + receipt signer + immutable log from mod-308) | AI-gov platforms `1` (documentation side only) | Build; documentation side can lean on the AI-gov platform | 2 FTE | High (runtime + regulatory) | No vendor ships the runtime audit plane | Build burden on OTLP + chain operations |
| 7. Incident | `2` (mod-309 taxonomy + playbooks + receipts) | None at full coverage | Build | 0.5 FTE | High (regulatory) | — | — |

The row shape is the output of the chapter. The decision per surface is defensible because it names:

- The score of what we would have in-house without buying anything.
- The score of the strongest candidate vendor(s) with evidence citation.
- The recommendation with the per-surface rationale.
- The honest in-house residual effort regardless of pick.
- The attestation tier the pick drags in (from [chapter 7](07-vendor-attestation-templates-m-25-22.md)).
- The single biggest gap on buy and risk on build.

A row that cannot be filled completely signals missing work — an un-scored vendor, un-costed hand-roll, un-named attestation requirement.

## The five-axis per-row scoring method

Each row is filled by scoring both hand-rolled and candidate-vendor on five axes, with the vendor-positioning cell-level scores from [chapters 2–5](02-identity-side-vendor-landscape.md) as inputs. The axes (expanding on the five axes introduced in [mod-304 ch 9](../mod-304-tool-use-and-mcp-governance/09-tool-registry-vendor-landscape-and-build-vs-buy.md)):

### Axis 1 — fit against the track contract

Does the candidate (vendor or hand-rolled) actually cover the cells in the per-sub-surface rubric? Score as the mean of the covered cells' 0–3 scores, capped by evidence tier.

Rule: a candidate whose fit is below 1.5 across the sub-surface's cells is not actually in the running — it is a half-solution, and composing a half-solution with a build fills gaps at a cost usually higher than starting from the baseline.

### Axis 2 — blast radius on compromise

If the candidate is compromised, what happens to the agent fleet?

- **Runtime path.** Vendor sits on the critical path (an AS issuing tokens, a PDP evaluating decisions, a gateway evaluating calls, a tool broker). Compromise = agent-fleet-wide outage or policy bypass. Score 3 for the attestation tier.
- **Control plane.** Vendor manages configuration but does not evaluate per-call (a use-case registry, an IGA). Compromise = inventory exposure and config drift, but not immediate run-time bypass. Score 2 for the attestation tier.
- **Documentation plane.** Vendor stores artefacts (model cards, attestations). Compromise = disclosure. Score 1 for the attestation tier.

The blast-radius score maps directly to the attestation tier in [chapter 7](07-vendor-attestation-templates-m-25-22.md). High blast-radius = high attestation requirement is the invariant.

### Axis 3 — lock-in cost

Can the organisation exit in machine-readable, specification-aligned format? Evaluate:

- Export of entities (agent entities, policy bundles, consent receipts, decision logs) in open formats (JSON Schema, CycloneDX, Kantara CR, OpenTelemetry-GenAI, SET events).
- Export of configuration (workflows, approval chains, access-review campaigns).
- Export of the vendor-maintained-content (crosswalks, questionnaires) — some vendors retain IP in their crosswalks and the exit is messy.

Score exit cost in **months of equivalent engineering effort** and in **percentage of audit-evidence continuity lost**. A vendor whose exit costs 6 engineer-months is a durable buy; one whose exit costs 24 engineer-months is close to one-way.

### Axis 4 — total cost of ownership per surface

Build-side cost:

- **Engineering build** — one-off effort.
- **Engineering maintain** — annual effort to keep the component current with evolving standards (OAuth 2.1 drafts, OpenID CAEP revisions, EU AI Act implementing acts).
- **On-call cost** — the component is on the agent-fleet critical path and generates pages; SRE / platform-ops carries it.
- **Assurance cost** — SOC 2 scope expansion when the component is in-scope for the organisation's attestation.

Buy-side cost:

- **Subscription** — per-seat, per-agent, per-call, per-GB.
- **Integration engineering** — the ETL to canonicalise vendor logs, the schema-extension work to fit the organisation's claim profile.
- **Procurement + legal** — real one-off cost; pay it once per vendor.
- **Renewal risk** — a vendor that must be replaced at renewal is an exit cost at the renewal date.

TCO per surface in dollars + FTE-months over a 3-year horizon. Below 1x of the baseline usually means buy; above 1.5x usually means build; between 1x–1.5x is a judgement call.

### Axis 5 — strategic coherence with the control-plane architecture

Does the pick preserve the architecture from the preceding modules? Specifically:

- Does the pick preserve the **registry-authority invariant** from [chapter 5](05-tool-registry-and-agent-gateway-landscape.md)?
- Does the pick preserve the **canonical audit plane** from [mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md)?
- Does the pick preserve the **single-source lifecycle registry** from [mod-305 ch 2](../mod-305-agent-lifecycle-governance)?
- Does the pick preserve the **tier scheme** from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)?

A buy that forces a second registry, a second audit plane, or a second lifecycle record fails axis 5 even if it scores well on axes 1–4. The matrix must call this out.

## The composite decision tree per surface

Per surface, walk this tree. Record the branch in the matrix row's Recommendation and Residual columns:

```
1. Does any vendor score ≥ 2 on axis 1 (fit) in the ≥ 2 evidence tier?
   - No → BUILD. Document the hand-rolled baseline in detail.
   - Yes → continue.

2. Does the hand-rolled baseline cost on axis 4 exceed the vendor's TCO over 3 years by more than 1.5x?
   - No → BUILD. The hand-rolled cost is comparable or lower; benefits of control outweigh.
   - Yes → continue.

3. Is the blast radius (axis 2) tier-3 (runtime) and does the vendor fail to deliver attestation tier (chapter 7)?
   - Yes → BUILD. Attestation gap on runtime path is a hard blocker.
   - No → continue.

4. Does the lock-in cost (axis 3) exceed 12 engineer-months of exit effort?
   - Yes → HYBRID. Buy the part that satisfies axis 1 and 4; keep the surface's authoritative artefacts (registry, policy, audit plane) in-house.
   - No → continue.

5. Does the pick break axis 5 (strategic coherence)?
   - Yes → BUILD or redesign the pick to preserve coherence.
   - No → BUY.
```

The tree is deliberately conservative — buy is only the terminal choice when the vendor clears fit, cost, attestation, lock-in, and coherence tests. Any vendor evaluation that goes to buy without walking the tree carries the risk of a half-contained procurement.

## The buy / hybrid / build taxonomy — what each means

- **Buy.** The vendor is on the critical path for this surface; the organisation's residual effort is the integration glue (claim profile extension, ETL to the audit plane, registry-import discipline). The in-house team maintains the integration, not the engine.
- **Hybrid.** The vendor covers part of the surface; the organisation builds / retains the rest. Common shapes: buy the inventory, build the gateway; buy the broker for commodity SaaS, build the bespoke MCP servers; buy the PDP, build the policy; buy the AS, build the claim profile and the SSF receiver.
- **Build.** No vendor clears the tree; the organisation runs the surface in-house with the mod-302–309 artefacts. The matrix row names the staffing commitment required.

For every row, the recommendation should be **one of the three with named reasoning**, not "evaluate further" or "TBD". A matrix row that cannot be recommended today is a signal to refresh the underlying vendor-positioning records or to accept a provisional build with a re-evaluation date.

## The matrix-authoring workflow

A reproducible workflow that produces the matrix:

1. **Collect per-vendor positioning records.** From chapters 2–5, ensure every vendor has a current, signed record. Any record older than 90 days is refreshed.
2. **Author hand-rolled baseline records.** For each of the seven surfaces, write a hand-rolled baseline record in the same vendor-positioning-record shape. The "vendor" is `role:ai-agent-governance-engineer` / `team:in-house-platform`; the scores are what the organisation can build and maintain with its current staffing plan. Be honest — a baseline that assumes 10 FTE the organisation does not have is not a baseline.
3. **Fill each surface row.** Score fit, blast radius, lock-in, TCO, strategic coherence for the baseline and for each top candidate. Walk the decision tree; record the branch in the Recommendation column.
4. **Author the rationale narrative.** For each row, a 150–300-word rationale naming the single most load-bearing fact. The narrative is the auditor's reading material.
5. **Author the composite view.** A ≤ 1,500-word summary of the seven rows and the overall shape. Called out: the surfaces where hybrid is the answer (usually most of them), the attestation-tier total across surfaces, the aggregate residual in-house effort, the surfaces where the organisation is accepting known risk and the mitigation.
6. **Review with peers.** [`agent-platform-engineer` (level 40)](../mod-301-role-scope-and-agent-governance-landscape) reviews the platform-side TCO estimate; [`ai-risk-engineer` (level 25)](../mod-301-role-scope-and-agent-governance-landscape) reviews the model-adjacent surfaces (classifiers, guardrails that some vendors claim to ship); [`senior-ai-governance-architect` (level 50)](../mod-301-role-scope-and-agent-governance-landscape) reviews the architecture coherence across surfaces.
7. **Sign and hand off.** The signed matrix is attached to the governance-council briefing and the procurement packet.

A worked matrix template is distributed in the repo (see [exercise-04](exercises/exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md)); the authoring workflow above operationalises it.

## The cost-model trap — treating hand-roll as free

The most common failure mode in build-vs-buy matrices is a hand-rolled baseline costed at zero because the engineers are "already there". The matrix is dishonest unless the hand-rolled TCO carries:

- Engineering-maintain hours per quarter against evolving standards.
- On-call rotation hours per month.
- Assurance-cost hours per year.
- Opportunity cost of those engineers against higher-priority work.

A matrix that costs hand-roll at zero biases every row to build and produces decisions the organisation cannot staff. Conversely, a matrix that costs vendor subscriptions as the whole cost of buy (ignoring integration, legal, exit) biases to buy on unrealistically favourable terms. Both failure modes are equally dishonest and equally dangerous.

## The 3-year horizon and the refresh cadence

The matrix is a 3-year view at point-in-time; vendor positions shift inside that horizon. Three anchor refresh triggers:

- **Annual contract-renewal milestones.** 6 months before each vendor renewal, the matrix is refreshed with current per-vendor positioning records. The decision to renew is the decision to re-buy.
- **Standards-track milestones.** When OpenID CAEP 1.0 reaches final (or a successor profile ships), when EU AI Act implementing acts re-shape the regulatory crosswalk, when MCP protocol increments — the affected rows are re-scored.
- **Organisation-side milestones.** When the agent fleet crosses a size threshold (100 agents, 1000 agents), when a new tier is added, when the organisation enters a new jurisdiction — the matrix is refreshed.

A matrix past 12 months without refresh is stale and flagged on the governance dashboard.

## A worked matrix — hypothetical

Same 800-employee organisation. The matrix after walking the method:

| Surface | Baseline | Top vendor(s) | Decision | Rationale (one-sentence) |
|---|---|---|---|---|
| 1. Identity | Okta in-house registry extension = `2`; TCO 1.0x | Okta Agent IQ `2`; Astrix `2` | **Buy Okta Agent IQ; buy Astrix overlay** | Already on Okta; tree terminates at step 5 on both; attestation tier met |
| 2. Authorisation | OPA + mod-303 ch 9 suite `2`; TCO 1.0x | Styra DAS `2–3` on impact analysis | **Hybrid — keep OPA, buy Styra DAS for impact analysis** | Axis 1 fit good; axis 3 lock-in tolerable; axis 5 coherence preserved |
| 3. Tool use / MCP | mod-304 registry + gateway `2`; TCO 1.1x | Arcade / Composio `1–2` on SaaS; Cloudflare `2` on sub-surface 2 for hosted MCP | **Hybrid — registry + gateway in-house, buy broker for SaaS slice** | Registry-authority invariant preserved; broker saves effort on the long tail |
| 4. Lifecycle | In-house registry `1`; TCO 1.3x (because workflow is thin) | SN AI Control Tower `2–3`; Credo AI `2–3` | **Buy SN AI Control Tower** | Already on ServiceNow; CMDB alignment makes axis 5 strong |
| 5. Oversight | mod-306 primitives `2`; TCO 1.0x | AI-gov platforms `1–2` (workflow only) | **Build; adopt SN workflow only where it overlaps with the use-case registry** | No oversight-specific vendor clears fit |
| 6. Audit | mod-308 pipeline `2`; TCO 1.2x | AI-gov platforms `1` (docs-side) | **Build runtime-side; SN holds docs-side artefacts** | No vendor ships the runtime audit plane |
| 7. Incident | mod-309 playbooks `2`; TCO 1.0x | No full-surface vendor | **Build** | No vendor clears fit |

Composite summary: the organisation buys identity, buys the use-case registry, hybrids authorisation and tool-use, builds oversight / audit / incident. The attestation-tier requirement is high for identity, authorisation, tool-use (runtime surfaces) and medium for lifecycle and oversight (control-plane surfaces). The aggregate residual in-house effort is on the order of 6 FTE across surfaces; half of that is on surfaces 3, 6, 7 (tool-use, audit, incident). The governance council reads the composite, the procurement packet attaches the matrix, and the next refresh is in 12 months or sooner on any trigger.

## Anti-patterns specific to matrix authoring

- **One cell, one decision.** "We buy everything from vendor X" or "We build everything in-house" are matrices with one row and seven columns of the same answer. They fail because the surfaces have different costs, blast radii, and vendor availability.
- **Score from the pitch deck.** The per-vendor scores must come from GA docs; pitch decks are out. Enforce via the evidence-tier discipline from [chapter 1](01-scope-and-the-procurement-legal-boundary.md).
- **Hand-roll at zero cost.** The baseline carries real staffing, on-call, and assurance costs. Price it honestly or bias the decision.
- **Vendor subscription at face value.** The actual cost is subscription + integration + legal + exit / renewal risk. Price all four.
- **Ignore the architecture coherence axis.** Buys that force a second registry or second audit plane fail even when they score well on fit — the organisation ends up running two of everything and reconciling.
- **No refresh cadence.** A matrix without refresh triggers ages into irrelevance. The CI gate from [chapter 1](01-scope-and-the-procurement-legal-boundary.md) applies at the matrix level too — stale matrix fails the governance dashboard.
- **Hide the attestation-tier cost.** Buy decisions on runtime surfaces drag attestation tier into procurement. A matrix that does not surface the tier for each row leaves procurement blind to the compliance burden.

## What this chapter does NOT cover

- **The per-vendor scoring that feeds the matrix** — [chapters 2–5](02-identity-side-vendor-landscape.md).
- **The attestation templates that each row's attestation-tier column points to** — [chapter 7](07-vendor-attestation-templates-m-25-22.md).
- **The regulatory crosswalk that the attestation templates sit inside** — [mod-311](../mod-311-regulatory-mapping-for-agents).
- **The programme cadence that runs the matrix as part of the governance operating model** — [mod-312](../mod-312-cross-functional-agent-governance-program).

## Summary

- The matrix is per surface, not per vendor; each row names baseline + top vendor + recommendation + residual effort + attestation tier + gap + risk.
- Five axes per row: fit, blast radius, lock-in, TCO, strategic coherence. A composite decision tree terminates at buy only when all five clear.
- Buy / hybrid / build taxonomy with an explicit recommendation per row; no "TBD".
- The hand-rolled baseline must be scored honestly — maintenance, on-call, assurance all priced.
- Matrix refresh cadence: annual, trigger-driven on standards + organisation-side milestones; stale matrices fail the governance CI gate.
- The signed matrix is the artefact attached to the governance-council briefing and the procurement packet.

Continue to [chapter 7](07-vendor-attestation-templates-m-25-22.md) for the vendor-attestation templates aligned to OMB M-25-22.
