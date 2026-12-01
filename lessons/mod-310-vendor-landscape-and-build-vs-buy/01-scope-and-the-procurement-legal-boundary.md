# Scope, the control-plane recap, and the procurement / legal boundary

> **This chapter answers:** when the organisation asks "do we build the control plane this track has been teaching, or do we buy it?", what is the shape of the answer this role is allowed to give, what is the shape of the answer the vendors are selling, and where does this role's technical / governance judgement end and procurement's / legal's contract work begin?

## Why a dedicated vendor-landscape module

The preceding nine modules have taught the **artefacts** of the control plane: the identity profile ([mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)), the policy bundles and PDP ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)), the MCP server registry + tool fence ([mod-304](../mod-304-tool-use-and-mcp-governance)), the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)), the human-oversight primitives ([mod-306](../mod-306-human-in-the-loop-and-delegation)), the tiering scheme ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)), the audit plane ([mod-308](../mod-308-audit-attribution-and-action-receipts)), and the incident plane ([mod-309](../mod-309-agent-incident-response)). Each chapter so far has described what the control must do and what receipts it must emit — it has *not* described which pieces the organisation should write itself versus buy from a commercial product.

That choice is a load-bearing one and it is unavoidable. Every organisation standing up agents today meets vendors who will offer to sell them "agent identity", "AI governance", "agent authorization", or "tool brokers" that each claim to cover the same surfaces this track has been teaching. Some of the claims are honest; some are marketing that shipped before the engineering did; some are mis-categorised (an inventory platform sold as a runtime gateway, or an IGA platform sold as a policy engine). The role evaluating these claims is this one: the AI Agent Governance Engineer sits where the technical contract from the preceding modules meets the procurement checklist.

The deliverable the module produces is not a league table. It is a **positioning rubric** — a per-surface scoring instrument that lets the organisation decide "which pieces of the control plane we buy, from whom, and under what attestation obligations" and defend that decision to a governance council, an auditor, and (for federal customers) an OMB M-25-22-aligned procurement reviewer.

The regulatory floor on the procurement side is twofold. For federal and federally-funded procurement, [OMB M-25-22 (Driving Efficient Acquisition of Artificial Intelligence in Government)](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) sets expectations on AI-system acquisition: vendor disclosure of data handling, evaluation evidence, risk-management posture, documentation and change-management. <!-- needs-research: confirm the 2026-12 reading of M-25-22 and any Federal Acquisition Regulation (FAR) clauses promulgated under it; a Federal Acquisition Circular may have added mandatory contract clauses by now. --> For EU customers, the [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) flows obligations from the AI-system *provider* to the *deployer* and to any supplier whose component materially affects a high-risk system — meaning a vendor whose product sits inside the fence inherits chunks of the deployer's regulatory burden. [Mod-311](../mod-311-regulatory-mapping-for-agents) is where the EU-side flow-down is mapped at full depth; this module operationalises its procurement-review implications.

## The seven control-plane surfaces to score against

Every vendor claim in this module is scored against the same seven surfaces, because the artefacts in the preceding modules decompose into exactly those surfaces and no single vendor covers them all:

| # | Surface | Primary track anchor | Shape of the artefact a vendor would replace |
|---|---|---|---|
| 1 | **Identity** — non-human / agent identity, token issuance, revocation, delegation | [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) | OAuth 2.1 AS + DCR + JWT claim profile + DPoP/mTLS + token-exchange |
| 2 | **Authorization** — PDPs, policy bundles, step-up, continuous evaluation | [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) | OPA / Cedar / OpenFGA bundles + decision logs + CAEP wire |
| 3 | **Tool use / MCP** — tool registry, approval flow, A2A trust | [mod-304](../mod-304-tool-use-and-mcp-governance) | Signed registry + approval workflow + tool-call gateway |
| 4 | **Lifecycle** — intake, certification, SCIM provisioning, decommission | [mod-305](../mod-305-agent-lifecycle-governance) | ISO 42005-shape intake + attestation gate + SCIM + decommission runbook |
| 5 | **Oversight** — HITL, CIBA / step-up, deadman, kill-switch | [mod-306](../mod-306-human-in-the-loop-and-delegation) | Approval-gate substrate + consent-receipt emission + kill-switch primitive |
| 6 | **Audit** — OpenTelemetry-GenAI pipeline, action-receipts, reproduction bundles | [mod-308](../mod-308-audit-attribution-and-action-receipts) | OTLP pipeline + receipt signer + immutable log substrate |
| 7 | **Incident** — triage, CAEP/SSF revocation, RCA, Article 73 packaging | [mod-309](../mod-309-agent-incident-response) | Taxonomy + revocation playbook + RCA skeleton + regulator projection |

A cross-cutting *threading* layer — **tiering** ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) and **regulatory crosswalk** ([mod-311](../mod-311-regulatory-mapping-for-agents)) — sits on top of all seven. Vendors sometimes bundle tiering or crosswalk; the scoring rubric scores them as a *modifier* on one of the seven surfaces rather than as an eighth surface, because tiering is only useful when it can gate one of (1)–(7) and crosswalks are only useful when they attach to receipts emitted on one of (1)–(7).

The working rule for the rest of the module: every vendor claim is mapped to one or more of those seven surfaces before it is scored. Claims that resist mapping (a feature called "AI trust" with no artefact behind it) are flagged with `<!-- needs-research -->` or scored zero.

## What marketing shipped vs what the product shipped

A durable finding from the first wave of agent-governance vendors: **the slide deck ships before the product does**. Any vendor evaluation written in 2025–2026 that treats a roadmap commitment as a current capability will drift fast. The module imposes a strict evidence discipline — inspired by the audit receipts of [mod-308](../mod-308-audit-attribution-and-action-receipts) — on vendor claims:

| Evidence tier | What it is | What it is worth in the scoring rubric |
|---|---|---|
| **GA, publicly documented** | Feature named in the vendor's current GA docs, with a concrete API or configuration surface described | Full credit — can score 2 (meets) or 3 (exceeds) against the surface rubric |
| **GA, docs behind sales wall** | Feature claimed in a demo or a sales conversation but not in public docs | Partial credit — score 1 (partial), with a `<!-- needs-research -->` tag naming the specific documentation to request under NDA |
| **Preview / Beta** | Feature in a public preview or a private beta | Score 1 maximum; must carry an expiry date in the rubric; drops to 0 if still preview at next refresh |
| **Roadmap** | Feature committed on a public or private roadmap with a date | Score 0 against the current rubric; separate "roadmap-tracking" column records the committed date |
| **Marketing deck only** | Named on a slide or a web headline with no doc, no demo, no roadmap date | Score 0 and flag as **marketing-overreach** in the vendor-positioning record |

Scoring any claim higher than its evidence tier justifies is the single most common failure mode in a vendor review that does not survive an auditor's follow-up question. The rubric uses the evidence tier as a hard cap on the score.

## The vendor-positioning record — one per vendor, per refresh

Everything in this module hangs off a single durable artefact: the **vendor-positioning record**. One per vendor, versioned and refreshed on a cadence (quarterly is the default; tier-1 vendors warrant monthly refresh at least during the first year of production use). The record is what the governance council reads, what procurement attaches to the contract-approval packet, and what an auditor reconstructs the decision from.

The schema:

```yaml
vendor_positioning_record:
  record_id: vpr-okta-agent-iq-2026-12
  schema_version: "aicg.vpr/1"
  refresh_date: 2026-12-01
  next_refresh_due: 2027-03-01
  reviewer: role:ai-agent-governance-engineer
  reviewer_name: <engineer-name>
  vendor:
    name: <vendor-name>
    product: <product-name>
    version_or_ga_date_reviewed: <string>
    url_primary_docs: <uri>
  surface_coverage:
    - surface: identity                    # one of the 7 surfaces
      scope_within_surface:
        - "OAuth 2.1 AS with DCR"          # from the mod-302 artefact list
        - "DPoP binding"
      score: 2                             # 0=absent / 1=partial / 2=meets / 3=exceeds
      evidence_tier: ga-public             # from the table above
      evidence_refs:
        - "https://docs.vendor.example.com/agent-identity"
        - "sales-call-note-2026-11-17"     # internal ref
      notes: |
        Vendor supports DCR but not the fine-grained software_statement
        claims this track requires. Scope narrowing OK.
      gap_against_track_contract:
        - "No software_statement claim set (mod-302 ch 5)"
        - "No CAEP receiver (mod-303 ch 8) — we remain the receiver"
    - surface: authorization
      ...
  overall_fit:
    recommended_buy_surfaces: [identity]
    recommended_build_surfaces: [authorization, audit, incident]
    recommended_hybrid_surfaces: [tool-use, lifecycle, oversight]
    rationale: |
      <≤ 300 words explaining the recommended split, the single most
      load-bearing fact driving it, and the specific gap the organisation
      would still have to fill in-house.>
  attestation_requirements:                # from ch 7
    data_handling: required
    evaluation_evidence: required
    security_review_outputs: required
    incident_history: required
    sbom: required_for_runtime_path
    change_management: required
  handoff:
    procurement_contact: <name>
    legal_contact: <name>
    procurement_ticket: <ticket-ref>       # populated when handed off
  signature:
    alg: ES256
    kid: aicg-vpr-2026-11
    value: <sig>
```

The record is what the **role authors** and what gets handed to procurement and legal for the pieces of the decision that are not the role's to make. The signature ties the record to the specific engineer and date — if the record ages and a vendor ships a material capability, the record is **refreshed and re-signed**, not silently edited. Every chapter from here on tells you how to fill specific fields.

## Where this role's authority ends — the procurement / legal boundary

The role evaluates the *technical fit* and the *governance posture* of a vendor against the control plane and the attestation requirements. It does **not**:

- **Negotiate price or commercial terms.** Procurement owns commercial negotiation; this role supplies the technical-requirements statement procurement negotiates around.
- **Issue the data-processing agreement (DPA) or standard contractual clauses (SCCs).** Legal / privacy counsel owns the DPA; this role supplies the data-handling surface of the attestation ([ch 7](07-vendor-attestation-templates-m-25-22.md)) and flags processor / sub-processor flow-downs to counsel.
- **Approve the AI Act compliance opinion.** For high-risk EU uses, counsel issues the compliance opinion that the system remains compliant with a bought component in the control plane. This role supplies the technical-mapping that opinion is grounded in ([mod-311](../mod-311-regulatory-mapping-for-agents)).
- **Make the final buy decision above a threshold.** Spend thresholds, vendor-approval committees, and board-level approvals belong to the organisation's procurement governance; this role's recommendation feeds the committee.
- **Negotiate security-incident notification SLAs with the vendor's CISO.** SecOps leadership negotiates incident-notification terms; this role supplies the shape of the agent-specific signal the SLA must include ([mod-309](../mod-309-agent-incident-response)).
- **Interpret a vendor's SOC 2 report or ISO 27001 certificate legally.** Internal audit / third-party-risk management interprets the assurance reports; this role maps the report's scope to the attestation surfaces and flags gaps.

The division is strict because mixing it up is harmful in both directions. A governance engineer freelancing on commercial terms slows deals and arrives with counter-offers legal cannot defend; a procurement team freelancing on technical fit arrives with signed contracts for products that do not meet the control-plane contract. The vendor-positioning record is the artefact that keeps both sides inside their lane — it specifies the technical requirements and attestation obligations, procurement and legal negotiate the terms that deliver them, and the signed record is the trace back to "what the engineer required at time of decision".

An explicit anti-pattern worth naming now: the **vendor-pitch-driven architecture** failure. A vendor pitch introduces a term ("Agent Mesh", "AI Control Plane", "Identity Fabric"), the organisation adopts the term before the contract is signed, and the architecture rewrites itself to match. This module's rubric is written against the *track contract* — the artefacts the preceding modules specified — not the vendor's terminology. Any vendor whose offering the rubric can only describe in the vendor's own terminology is scored 0 against fit until the mapping is forced into surface-by-surface shape.

## Hand-rolled baselines are in scope for scoring

A vendor evaluation that treats "buy" as the only option on the table is a procurement exercise, not a governance evaluation. This module scores every vendor **against the hand-rolled baseline** — the open-source and in-house implementation path the previous modules taught — so the build-vs-buy matrix is defensible.

The hand-rolled baselines, per surface, are:

- **Identity:** open-source AS (Keycloak, Ory Hydra) or cloud-native AS (AWS Cognito, Azure AD B2C) plus the JWT claim profile from [mod-302 ch 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md); SPIFFE/SPIRE from [mod-302 ch 7](../mod-302-non-human-identity-and-oauth-21-for-agents/07-spiffe-svids-as-workload-identity-substrate.md).
- **Authorization:** OPA + Rego, Cedar as a library, or OpenFGA / SpiceDB (Zanzibar-shape) deployed in the enterprise's own infrastructure with the policy-regression suite from [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md).
- **Tool use / MCP:** the enterprise registry from [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md) and the gateway from [mod-304 ch 5](../mod-304-tool-use-and-mcp-governance/05-mcp-tool-call-authorization-contract.md).
- **Lifecycle:** the intake registry from [mod-305 ch 2](../mod-305-agent-lifecycle-governance) composed with SCIM from an existing IGA.
- **Oversight:** CIBA + step-up + consent-receipt emission from [mod-306](../mod-306-human-in-the-loop-and-delegation).
- **Audit:** OpenTelemetry collector + OTLP sink + receipt-signing service + an append-only store (Merkle-chain or sigstore-backed) from [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **Incident:** the receipt-driven incident record and revocation playbooks from [mod-309](../mod-309-agent-incident-response).

The hand-rolled baseline is scored on the same 0–3 scale as every vendor, on the same evidence-tier discipline, so the matrix produced in [chapter 6](06-build-vs-buy-matrix-authoring.md) is comparable.

## Two worked boundaries

### Boundary 1 — vendor pitch arrives with "agent identity + policy + registry in one platform"

A category-4 AI-governance vendor's AE pitches a bundle. The request: evaluate and procure. The role's work:

- Decompose the pitch against the seven surfaces. Document which surfaces the vendor claims coverage of and which they explicitly do not (lifecycle, audit, and incident are the usual silences).
- Pull the vendor's public docs; confirm each claimed surface against the evidence tiers above. Note which claims are GA, which are preview, which are marketing.
- Score the vendor-positioning record. Recommend buy / hybrid / build per surface.
- Hand to procurement with the attestation-requirements checklist from [ch 7](07-vendor-attestation-templates-m-25-22.md) attached. Hand to legal with the regulatory flow-downs from [mod-311](../mod-311-regulatory-mapping-for-agents) attached.

What the role does *not* do: fly to the vendor's HQ and renegotiate the licence terms; approve the contract; issue the privacy opinion.

### Boundary 2 — "let's just build it in-house"

A platform-engineering leader proposes to build every surface in-house. The role's work:

- Score the hand-rolled baselines against the same rubric. Not every surface is a good in-house build — identity-platform work carries security burdens the organisation may be under-equipped to run, audit substrate carries retention burdens the compliance team has not signed up for, and the AI use-case registry is almost always better bought at inventory level.
- Produce the matrix that shows **per surface** where the hand-rolled baseline meets the contract and where it falls short.
- Flag the ownership question to leadership — "we can build this; are we staffing the on-call for it?" is a leadership decision, not an engineering one.

Again: the role does not make the staffing decision; it produces the evidence the staffing decision reads from.

## Refresh cadence and the aging-record problem

Vendor-positioning records age on vendor time, not on the organisation's time. Three anchors fix the refresh cadence:

- **Default quarterly.** Any record older than 90 days is considered stale for operational purposes and is flagged on the vendor-positioning dashboard.
- **Trigger-driven refresh.** Vendor announces a new GA release, acquires or is acquired, publishes an incident, loses a certification, or an organisation's own tier change (an agent moves from T3 to T2 and pulls the vendor into a tier-1-adjacent position) — any of these triggers an out-of-cycle refresh.
- **Evidence expiry.** Any claim scored as preview / beta has a hard expiry date; the record either promotes to GA at that date (based on new evidence) or demotes to 0.

Expiry is enforced mechanically: the vendor-positioning repository's CI job fails the build if any live record is past its `next_refresh_due` or holds a preview claim past the preview expiry. A record that silently ages becomes a decision no-one is accountable for; the CI gate forbids it.

## Anti-patterns

- **"The vendor's category name becomes our surface."** The organisation adopts the vendor's naming ("agent identity fabric", "AI trust plane") and the surface rubric degrades into a vendor-specific checklist. Score in the track's seven-surface vocabulary; map vendor terms onto that vocabulary, not the reverse.
- **"The RFP is the rubric."** An RFP built from a vendor's own feature list guarantees that vendor wins — every row maps to a feature only that vendor ships. Authored rubric first ([ch 6](06-build-vs-buy-matrix-authoring.md)), RFP derived from the rubric.
- **"Our customer-success manager says they'll ship it next quarter."** Roadmap commitments score 0 against the current rubric; the roadmap column is tracked separately. The organisation does not hire vendors on their roadmap; they hire them on what ships.
- **Treating hand-rolled as free.** An in-house path carries on-call, staffing, upgrade, and incident burdens that must be scored on the same rubric as the vendor. "Build" is not the no-cost default any more than "buy" is.
- **One vendor to do it all.** A single vendor covering all seven surfaces has not shipped. The scoring that treats a multi-surface pitch as a single buy decision destroys the organisation's exit options. Evaluate per surface; recommend per surface.
- **Procurement-driven governance.** Procurement runs an RFP, picks the lowest bidder, and asks the governance engineer to make it work. The role's job is to be in the loop *before* the RFP, not to retrofit governance onto a signed contract. Push upstream in the procurement workflow or own the RFP's technical appendix.
- **Legal reviews commercial terms, this role reviews the attestation.** Mixed up: this role reviews the attestation against the control plane and hands the *attestation findings* to legal; legal does not debug SAML claim sets and this role does not negotiate indemnity caps.
- **Vendor pitch drives the regulatory interpretation.** A vendor's compliance slide says the product is "AI-Act-ready"; the organisation's compliance posture inherits the vendor's self-assessment. The regulatory crosswalk ([mod-311](../mod-311-regulatory-mapping-for-agents)) is authored against the regulation text, not against vendor collateral.

## What this chapter does NOT cover

- **The identity-side vendor landscape** — [chapter 2](02-identity-side-vendor-landscape.md).
- **The policy-plane vendor landscape** — [chapter 3](03-policy-plane-vendor-landscape.md).
- **AI-governance-platform landscape and the marketed-vs-shipped honesty check** — [chapter 4](04-ai-governance-platform-honesty-check.md).
- **Tool-registry / agent-gateway landscape** — [chapter 5](05-tool-registry-and-agent-gateway-landscape.md).
- **The per-surface build-vs-buy scoring matrix authoring process** — [chapter 6](06-build-vs-buy-matrix-authoring.md).
- **The OMB M-25-22-aligned vendor attestation templates** — [chapter 7](07-vendor-attestation-templates-m-25-22.md).

## Summary

- The control plane this track teaches decomposes into seven scoring surfaces (identity, authorization, tool-use, lifecycle, oversight, audit, incident) plus tiering and regulatory crosswalk as cross-cutting modifiers.
- The deliverable of this module is a **vendor-positioning record per vendor** — one signed artefact that captures per-surface coverage, evidence tier, gap against the track contract, build-vs-buy recommendation, and attestation requirements.
- Evidence tiers are a hard cap on vendor scores — marketing and roadmap claims score 0 against the current rubric; GA public docs are the top tier.
- Hand-rolled baselines are scored against the same rubric so the build-vs-buy matrix is comparable.
- This role evaluates technical fit and governance posture; procurement negotiates commercial terms and legal issues the compliance opinion. The record keeps both sides in-lane.
- Refresh cadence is quarterly by default, with trigger-driven out-of-cycle refreshes; stale records fail the CI gate.
- The regulatory floor is [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) for federal procurement and the [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) provider / deployer flow-down for EU customers.

Continue to [chapter 2](02-identity-side-vendor-landscape.md) for the identity-side vendor landscape and the first per-surface rubric.
