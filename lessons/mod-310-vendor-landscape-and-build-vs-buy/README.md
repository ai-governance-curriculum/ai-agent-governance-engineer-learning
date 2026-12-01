# mod-310-vendor-landscape-and-build-vs-buy: Vendor Landscape and Build-vs-Buy for the Agent-Governance Control Plane

> **Estimated effort:** 10 hours

## What this module teaches

The preceding nine modules in this track specified the **artefacts** of the agent-governance control plane — identity ([mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)), authorisation ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)), tool-use / MCP ([mod-304](../mod-304-tool-use-and-mcp-governance)), lifecycle ([mod-305](../mod-305-agent-lifecycle-governance)), oversight ([mod-306](../mod-306-human-in-the-loop-and-delegation)), tiering ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)), audit ([mod-308](../mod-308-audit-attribution-and-action-receipts)), incident ([mod-309](../mod-309-agent-incident-response)). Every chapter so far has described what the control must do; none has answered the question every organisation reaches: **which pieces of this do we build, and which pieces do we buy?**

This module writes the answer-shaping discipline. It does not pick vendors — vendors drift fast and any opinion would be stale on publication. It writes the rubric, the evidence tiers, the per-surface scoring method, the build-vs-buy decision tree, and the attestation templates such that the organisation can score the market as it stands at the time of the decision and produce a defensible record for the governance council, procurement, and (for federal customers) the OMB M-25-22-aligned reviewer.

The module's test oracle is the **signed vendor-positioning record** from [chapter 1](01-scope-and-the-procurement-legal-boundary.md) and the **per-surface build-vs-buy matrix** from [chapter 6](06-build-vs-buy-matrix-authoring.md) — a reader who has never seen the vendor's pitch should be able to reconstruct the decision from the signed artefacts and agree or disagree with the recommendation on specific cells. No vendor name alone carries the decision; the decision carries the cells.

The regulatory floor is [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) for federal procurement and the [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) provider / deployer flow-down for EU customers. [Mod-311](../mod-311-regulatory-mapping-for-agents) is where the regulatory crosswalk composes with the attestation; this module operationalises the attestation side specifically.

## Learning objectives

- Survey the identity-side agent-governance vendor landscape — Okta Agent IQ, Microsoft Entra Agent ID, SGNL (continuous access evaluation), Veza (NHI governance, now ServiceNow), Lumos (access governance), Astrix Security, Oasis Security, ConductorOne — producing a positioning rubric against the control plane taught in [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) / [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) / [mod-305](../mod-305-agent-lifecycle-governance).
- Survey the policy-plane vendor landscape — Permit.io (OPA/Cedar/OpenFGA overlay), AWS Verified Permissions (Cedar), Styra (OPA control plane) — and position against hand-rolled OPA / Cedar / OpenFGA baselines.
- Survey the AI-governance-platform vendor landscape — Credo AI (Governance Suite, Use Case Registry), Holistic AI, ModelOp, Monitaur, ServiceNow AI Control Tower, IBM watsonx.governance, Fairly, Enzai, Trustible — and position each product's agent-coverage honestly (what is marketed vs. shipped).
- Survey the tool-registry / agent-gateway landscape — Arcade.dev, Composio, Toolhouse, Cloudflare — and position against the registry design authored in [mod-304](../mod-304-tool-use-and-mcp-governance).
- Author a defensible build-vs-buy matrix — per control-plane surface (identity, authorisation, tool-use, lifecycle, oversight, audit, incident), score vendors against requirements and against hand-rolled baselines.
- Author vendor-attestation templates aligned to OMB M-25-22 government AI-acquisition expectations — data-handling claim, evaluation evidence, security-review outputs, incident-history disclosure, SBOM, change-management discipline.
- Cite the boundary to procurement / legal — this role evaluates technically and governance-wise; contract negotiation and legal review stay with those functions.

## Chapter index

1. [Scope, the control-plane recap, and the procurement / legal boundary](01-scope-and-the-procurement-legal-boundary.md) — why the module exists, the seven surfaces vendors are scored against, the evidence tiers, the vendor-positioning record, the refresh cadence, the boundary to procurement and legal.
2. [Identity-side vendor landscape — rubric vs. the mod-302 / 303 / 305 contract](02-identity-side-vendor-landscape.md) — Okta Agent IQ, Microsoft Entra Agent ID, SGNL, Veza (ServiceNow), Astrix, Oasis, ConductorOne, Lumos; three identity sub-surfaces and the per-cell rubric.
3. [Policy-plane vendor landscape — rubric vs. the mod-303 contract](03-policy-plane-vendor-landscape.md) — Permit.io, AWS Verified Permissions, Styra DAS; four authorisation sub-surfaces; what the vendor never replaces.
4. [AI-governance platforms — the marketed-vs-shipped honesty check](04-ai-governance-platform-honesty-check.md) — Credo AI, Holistic AI, ModelOp, Monitaur, ServiceNow AI Control Tower, IBM watsonx.governance, Fairly, Enzai, Trustible; the five-bin marketing taxonomy; the surfaces platforms do and do not cover.
5. [Tool-registry and agent-gateway landscape — rubric vs. the mod-304 contract](05-tool-registry-and-agent-gateway-landscape.md) — Arcade.dev, Composio, Toolhouse, Cloudflare; five tool-use sub-surfaces; the registry-authority invariant.
6. [Build-vs-buy matrix authoring — per control-plane surface](06-build-vs-buy-matrix-authoring.md) — the per-surface matrix shape; the five axes; the composite decision tree; the 3-year horizon and refresh cadence.
7. [Vendor-attestation templates aligned to OMB M-25-22](07-vendor-attestation-templates-m-25-22.md) — the six attestation sections; attestation-tier scaling; the attestation record schema; the OMB M-25-22 compliance mapping; the lifecycle from pre-contract to exit.

## Structure

- `01-…md` … `07-…md`: lecture chapters.
- `exercises/`: per-objective exercises — identity rubric, policy rubric, AI-governance honesty check, build-vs-buy matrix authoring, vendor attestation drill.
- `labs/`: scaffolded; long-form hands-on labs (not populated in this content pass).
- `quizzes/`: scaffolded; knowledge checks (not populated in this content pass).
- `resources.md`: curated primary-source references.

## How to study this module

Read the chapters in order. [Chapter 1](01-scope-and-the-procurement-legal-boundary.md) names the seven surfaces, the evidence tiers, and the vendor-positioning record shape — everything that follows is written against that structure. [Chapters 2–5](02-identity-side-vendor-landscape.md) are the per-category vendor surveys with per-sub-surface cell-level rubrics; each is followed by its exercise. [Chapter 6](06-build-vs-buy-matrix-authoring.md) composes the per-vendor scores into the per-surface matrix. [Chapter 7](07-vendor-attestation-templates-m-25-22.md) carries each buy decision forward to the attestation pack the contract annex will attach.

Each chapter has a matched exercise:

- [exercise-01 — identity vendor positioning rubric](exercises/exercise-01-identity-vendor-positioning-rubric.md) — produce signed per-vendor records for three identity vendors + a hand-rolled baseline; defend buy / hybrid / build per sub-surface.
- [exercise-02 — policy-plane vendor positioning rubric](exercises/exercise-02-policy-plane-vendor-positioning-rubric.md) — three policy-plane vendors + OPA baseline; defend recommendations; analyse exit cost.
- [exercise-03 — AI governance platform honesty-check matrix](exercises/exercise-03-ai-governance-platform-honesty-check-matrix.md) — three AI-governance platforms; bin every marketing claim; map shipped claims onto surfaces.
- [exercise-04 — build-vs-buy matrix authoring per control-plane surface](exercises/exercise-04-build-vs-buy-matrix-authoring-per-control-plane-surface.md) — compose the previous exercises' records into the per-surface matrix; governance-council brief.
- [exercise-05 — vendor attestation template drill](exercises/exercise-05-vendor-attestation-template-drill.md) — full attestation pack for one high-tier runtime-path vendor; OMB M-25-22 cover letter; legal handoff.

The five exercises compose into the vendor / build-vs-buy slice of [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/).

## Peer boundary — what belongs here, what belongs elsewhere

- **This role writes:** the per-surface rubric, the vendor-positioning record, the honesty-check bins, the build-vs-buy matrix, the attestation templates, the gap-remediation pathways.
- **Procurement:** owns commercial negotiation, the contract instrument, vendor-committee approval, spend authority. Consumes this role's technical-requirements statement and attestation pack.
- **Legal / privacy counsel:** issues the DPA, the SCCs, the compliance opinion (EU AI Act, GDPR, sector-specific). Consumes this role's data-handling attestation and regulatory-gap findings.
- **Internal audit / third-party risk management:** interprets vendor assurance reports (SOC 2, ISO 27001, FedRAMP) at the enterprise level. This role maps the report's scope to surfaces and flags gaps.
- **SecOps / CISO organisation:** negotiates security-incident-notification SLAs. Consumes this role's agent-specific-signal requirements from [mod-309](../mod-309-agent-incident-response).
- **`agent-platform-engineer` (level 40):** owns the operational platform the hand-rolled baseline would run on; reviews the TCO estimate for build recommendations.
- **`ai-risk-engineer` (level 25):** owns the model-side evaluation the vendor-provided classifier / guardrail claims are scored against.
- **`senior-ai-governance-architect` (level 50):** reviews the architecture coherence across surfaces and the aggregate matrix.

A failure mode this division prevents: a governance engineer freelancing on commercial terms slows deals and arrives with counter-offers legal cannot defend; a procurement team freelancing on technical fit arrives with signed contracts for products that do not meet the control-plane contract. The vendor-positioning record and the attestation record keep both sides in-lane.

## Research hygiene

Vendor-landscape content ages fast. This module's chapters use `<!-- needs-research: ... -->` tags for any claim the author could not verify against GA-public documentation at the time of writing. The tags are deliberate — they signal "verify this against the vendor's current docs at your refresh date" and they block auto-merge until resolved. When a tag's claim is confirmed or disproven, replace the tag with the current fact + a dated citation, do not silently remove it.

All vendor URLs in this module point to the vendor's canonical site at the root; specific product documentation paths change often. When a URL breaks on future refresh, walk from the vendor's root site rather than guessing the new path.
