# Tool-registry and agent-gateway landscape — rubric vs. the mod-304 contract

> **This chapter answers:** when a vendor offers to be the agent's tool-call substrate — Arcade.dev, Composio, Toolhouse, Cloudflare — what parts of the [mod-304 ch 3–8](../mod-304-tool-use-and-mcp-governance) registry and gateway contract do they cover versus leave for us, and how do we score them so the organisation does not build a shadow fence on top of a vendor one?

## Relationship to mod-304 ch 9

[Mod-304 ch 9 (Tool-registry vendor landscape and build-vs-buy)](../mod-304-tool-use-and-mcp-governance/09-tool-registry-vendor-landscape-and-build-vs-buy.md) introduced the four vendor categories (tool brokers, MCP hosts with managed auth, agent-side approval surfaces, AI-governance platforms with tool-registry modules) and a worked build-vs-buy decision. **This chapter deepens that treatment** — it fits into the mod-310 per-surface scoring rubric, adds Toolhouse and the full set of tool-broker vendors, and pushes the analysis into the specific MCP primitives (RFC 9728 Protected Resource Metadata, RFC 8707 Resource Indicators, signed manifest, A2A trust) that distinguish a mature vendor from a prototype.

The mod-304 ch 9 categorisation and axes continue to apply; this chapter extends them with the per-cell scoring rubric and the vendor map at the altitude of a full mod-310 vendor-positioning record.

## The five sub-surfaces inside tool use

To score cleanly, decompose tool use into five sub-surfaces:

1. **Tool catalog + registry.** The canonical list of allowed tools, with signed manifests, SBOM, SLSA provenance, data-handling classification. Anchor: [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md).
2. **Authorisation at the MCP / tool-call boundary.** OAuth 2.1 with RFC 9728 PRM discovery, RFC 8707 RAR, scope narrowing, DPoP binding. Anchor: [mod-304 ch 5 (MCP tool-call authorization contract)](../mod-304-tool-use-and-mcp-governance/05-mcp-tool-call-authorization-contract.md).
3. **Approval workflow + consent receipts.** User approval of tool-call classes, consent-receipt emission in a Kantara-shape, step-up challenges. Anchors: [mod-304 ch 4 (approval + consent receipts)](../mod-304-tool-use-and-mcp-governance/04-tool-scope-approval-and-consent-receipts.md), [mod-306 (HITL)](../mod-306-human-in-the-loop-and-delegation).
4. **Supply-chain assurance of the tool itself.** NIST SP 800-204D-aligned pipeline, SBOM (CycloneDX / SPDX), SLSA attestation, in-toto provenance. Anchor: [mod-304 ch 6 (tool supply chain)](../mod-304-tool-use-and-mcp-governance/06-tool-supply-chain-governance-sp-800-204d.md).
5. **A2A interaction governance.** Cross-tenant and cross-agent trust registry, signed A2A exchange, identity-chain propagation. Anchor: [mod-304 ch 7 (A2A governance)](../mod-304-tool-use-and-mcp-governance/07-agent2agent-interaction-governance.md).

## Vendor map

### Arcade.dev — tool-authorisation platform

[Arcade.dev](https://arcade.dev/) is a tool authorisation platform providing managed, user-consented OAuth to a catalog of third-party tools. The product's pitch is that agents call Arcade as a single SDK and inherit a per-user authorised tool surface, with Arcade brokering the downstream OAuth. <!-- needs-research: confirm Arcade.dev's 2026-12 product scope — specifically the MCP-protocol support surface, signed tool manifests, RFC 9728 PRM / RFC 8707 Resource Indicators conformance, and the consent-receipt output shape. See https://docs.arcade.dev/ for current docs. -->

What to score:

- **Sub-surface 1 (catalog + registry).** Strong on managed catalog for commodity SaaS; score 2 on cell_1.a (catalog existence). The gap: whether Arcade's manifest carries the organisation's registry-schema fields (data-residency class, tier-allowance) or leaves them to the organisation to track separately.
- **Sub-surface 2 (MCP boundary authorisation).** Arcade's OAuth brokering is strong for the agent→Arcade step and the Arcade→third-party step; the specific MCP primitives (PRM discovery, token-audience narrowing) depend on Arcade's role in the stack. If Arcade acts as an MCP host, score higher; if an API gateway, score as an OAuth broker not an MCP-native component.
- **Sub-surface 3 (approval + consent).** User-consent capture is Arcade's core feature; score 2 subject to consent-receipt export format (Kantara-aligned or vendor-proprietary).
- **Sub-surface 4 (supply chain).** Arcade runs the tool-call path; its own SBOM / SLSA posture matters more than most vendors. Score the vendor's attestation surface in [chapter 7](07-vendor-attestation-templates-m-25-22.md); score the shipped-tool attestations separately.
- **Sub-surface 5 (A2A).** Not Arcade's primary scope; score 0–1.

### Composio — agent tool catalog

[Composio](https://composio.dev/) is a tool catalog with managed authentication for third-party SaaS tools. The pitch is similar in shape to Arcade — a single integration surface for agents to connect once and inherit the managed tool catalog. <!-- needs-research: confirm Composio's 2026-12 product scope — the tool count, the MCP-protocol conformance, signed manifest surface, and whether the catalog is MCP-first or REST-first. See https://composio.dev/ for current docs. -->

What to score: same five sub-surfaces as Arcade, with vendor-specific differences in catalog breadth, MCP-first vs REST-first positioning, and consent-receipt export. Score each sub-surface against GA-doc evidence.

### Toolhouse — agent tool infrastructure

[Toolhouse](https://toolhouse.ai/) <!-- needs-research: confirm Toolhouse's 2026-12 product URL and the shipped feature set — the catalog, the authentication model, and the MCP support. --> is an agent-tooling vendor offering a tool catalog and managed runtime for tool invocations.

What to score: same five sub-surfaces, with specific attention to whether Toolhouse's runtime adds a sandboxing layer (an advantage) and how its consent / audit emission composes with the organisation's audit plane.

### Cloudflare — remote MCP + Workers OAuth Provider

[Cloudflare Workers + MCP support](https://developers.cloudflare.com/agents/model-context-protocol/) is an MCP-host path with Workers OAuth Provider. Cloudflare hosts the MCP server and the authorization server; the organisation writes the MCP tools. This is category 2 from [mod-304 ch 9](../mod-304-tool-use-and-mcp-governance/09-tool-registry-vendor-landscape-and-build-vs-buy.md) — managed hosting with OAuth. <!-- needs-research: confirm Cloudflare Workers OAuth Provider's 2026-12 conformance claims: RFC 9728 PRM, RFC 8707 Resource Indicators, DPoP support, and agent-identity-specific claim-set support. See https://developers.cloudflare.com/agents/model-context-protocol/ for current docs. -->

What to score:

- **Sub-surface 1.** Not Cloudflare's lane; the registry entry for a hosted MCP server lives in the organisation's own registry. Score 0.
- **Sub-surface 2.** Cloudflare's OAuth Provider handles the AS / PDP seam for MCP; score 2 on PRM / DCR subject to specific GA claims.
- **Sub-surface 3.** Approval UX is on the agent side (host-dependent) or on a bespoke consent surface. Score 1.
- **Sub-surface 4.** Supply-chain assurance for Cloudflare's own runtime is a vendor-attestation concern (chapter 7); for the tools running on top, the organisation retains the pipeline. Score mixed.
- **Sub-surface 5.** Not Cloudflare's lane. Score 0.

## The per-sub-surface rubric

### Sub-surface 1 — Tool catalog + registry

- `cell_1.a` — Tool entry exists with versioned schema
- `cell_1.b` — Entry carries signed manifest (hash + signature + signer identity)
- `cell_1.c` — Entry carries SBOM (CycloneDX / SPDX)
- `cell_1.d` — Entry carries SLSA attestation + in-toto provenance
- `cell_1.e` — Entry carries data-handling classification (residency, PII, PHI)
- `cell_1.f` — Entry carries tier-allowance rules (which tiers may call the tool)
- `cell_1.g` — Entry carries owner + attestation + review cadence

### Sub-surface 2 — MCP boundary authorisation

- `cell_2.a` — RFC 9728 Protected Resource Metadata discovery
- `cell_2.b` — RFC 8414 AS metadata
- `cell_2.c` — RFC 7591 Dynamic Client Registration
- `cell_2.d` — RFC 9396 Rich Authorization Requests for scope narrowing
- `cell_2.e` — RFC 8707 Resource Indicators for token-audience narrowing
- `cell_2.f` — RFC 9449 DPoP or RFC 8705 mTLS sender-constrained tokens
- `cell_2.g` — Token audience + scope validated at the resource server
- `cell_2.h` — Decision log emitted in the mod-308 schema

### Sub-surface 3 — Approval + consent

- `cell_3.a` — User-approval UX for first-call-of-class
- `cell_3.b` — Consent receipt in Kantara-aligned shape with export
- `cell_3.c` — OOB owner acknowledgement for cross-user agent delegation
- `cell_3.d` — Step-up challenge integration ([RFC 9470](https://www.rfc-editor.org/rfc/rfc9470))
- `cell_3.e` — Deadman / kill-switch primitive exposed

### Sub-surface 4 — Supply-chain assurance

- `cell_4.a` — Vendor publishes SOC 2 Type II + ISO 27001
- `cell_4.b` — Vendor's own runtime has SBOM + SLSA attestation at a declared level
- `cell_4.c` — Shipped tools in catalog carry attestation
- `cell_4.d` — NIST SP 800-204D crosswalk mapping documented

### Sub-surface 5 — A2A governance

- `cell_5.a` — Cross-tenant trust registry
- `cell_5.b` — Agent-to-agent signed exchange
- `cell_5.c` — Identity-chain propagation through the exchange
- `cell_5.d` — A2A policy hooks into the sub-surface 2 PDP

## The hand-rolled baseline

For each sub-surface, the hand-rolled baseline from [mod-304](../mod-304-tool-use-and-mcp-governance):

- **Sub-surface 1:** the enterprise MCP registry service with signed JSON manifests, SBOM / SLSA / in-toto on each entry, residency and tier metadata, and a CI gate on entry changes. Score baseline 2–3 with real engineering effort. Vendor advantage on this sub-surface: the shipped catalog saves the organisation from authoring tool manifests for commodity SaaS; vendor disadvantage: the manifest schema may not carry the organisation's residency / tier metadata without custom extension.
- **Sub-surface 2:** OAuth 2.1 AS + MCP-native resource server with PRM, RAR, RI, DPoP. Score baseline 2 with real engineering effort.
- **Sub-surface 3:** CIBA + approval service + consent-receipt signer + Kantara-aligned export. Score baseline 2.
- **Sub-surface 4:** SP 800-204D pipeline. Score baseline 2.
- **Sub-surface 5:** signed A2A trust registry with the mod-304 ch 7 schema. Score baseline 2.

## A worked positioning exercise — hypothetical

The same mid-size organisation. 60 agents, six MCP servers, 20 downstream SaaS integrations. Scoring:

- **Arcade.dev or Composio for the "wrap-commodity-SaaS" slice.** For the 20 SaaS tools that are not worth building bespoke MCP servers for, a tool broker saves effort. Score 1–2 on sub-surface 1 (catalog), 2 on sub-surface 2 (if MCP-conformant by 2026-12), 2 on sub-surface 3 (consent capture), with a specific plan for how the vendor's catalog entries compose into the organisation's authoritative registry. **Recommendation: buy for the SaaS slice; keep the organisation's registry authoritative — the vendor's entries are *imported* into the registry, not substituted for it.**
- **Cloudflare for hosting specific MCP servers.** Reasonable for servers the organisation does not want to host; evaluate against data-residency and the attestation chapter. **Recommendation: evaluate per MCP server; organisation retains the registry; hosting choice is per-tool.**
- **The gateway invariants.** The deny-by-default tool-call gateway from [mod-304 ch 5](../mod-304-tool-use-and-mcp-governance/05-mcp-tool-call-authorization-contract.md) is **built in-house** because it must evolve with the organisation's policy. No vendor on the list ships the gateway shape the contract requires.
- **A2A.** Built in-house because the cross-tenant trust requirements are organisation-specific. Score vendors as sub-surface 5 contributors only when the cross-tenant model matches.

The output is per-vendor vendor-positioning records with cell-level scores and, critically, a **registry-authority decision** — which registry is authoritative for which tools. Any organisation that cannot answer "which registry is authoritative for tool `mcp://banking/payment.transfer`" has a governance gap.

## The registry-authority invariant

A specific rule the tool-registry vendor decision must preserve: **there is exactly one authoritative registry per tool identifier**. Multiple registries covering the same tool produce ambiguity about which manifest governs the call, which approval was captured, and which decision log is the canonical one. The invariant applies regardless of vendor pick:

- The organisation's own registry is authoritative for the organisation's tools.
- A vendor's catalog is authoritative for the vendor's catalog entries *imported* into the organisation's registry.
- The organisation's gateway enforces the imported entries against the vendor's catalog at call time.
- When a vendor's entry diverges from the imported state (new version, new scope), the gateway denies the call and the registry is updated through the organisation's normal change-management.

The invariant is a protection against shadow fence construction: a vendor's catalog running alongside the organisation's registry, with calls flowing through the vendor's path but not the organisation's gateway. The vendor-positioning record must name which path is authoritative for which calls.

## Anti-patterns specific to the tool-registry layer

- **"The broker is our registry."** A vendor catalog is a managed list of tools, but it is not the organisation's authoritative registry. The organisation's registry imports vendor entries; it is not replaced by them. See the registry-authority invariant above.
- **"The hosted MCP server has OAuth, so authorisation is done."** OAuth is one of eight cells on sub-surface 2. PRM discovery, RAR, Resource Indicators, DPoP, audience validation, and decision logging each need to be scored separately.
- **"Every call goes through the vendor, so audit is done."** The vendor's decision log is in the vendor's shape; the mod-308 audit plane needs canonical OpenTelemetry-GenAI spans. The ETL to canonicalise vendor logs into the audit plane is the organisation's.
- **"The broker handles supply chain."** The broker handles delivery; the attestation of each shipped tool is a separate artefact. A vendor without SBOM / SLSA on its shipped tools can still be used — but only for the tools, not as a substitute for the attestation.
- **"The IDE's approval UI is the approval workflow."** Per-user IDE approval is one surface; enterprise OOB owner acknowledgement, step-up, and the consent-receipt chain are others. See [mod-304 ch 4](../mod-304-tool-use-and-mcp-governance/04-tool-scope-approval-and-consent-receipts.md) and [mod-304 ch 9](../mod-304-tool-use-and-mcp-governance/09-tool-registry-vendor-landscape-and-build-vs-buy.md).
- **"We picked a broker, we don't need the fence."** The deny-by-default gateway is the enforcement; the broker is a delivery mechanism. A broker without the fence is a convenience, not a control.
- **Vendor-version-locked tools.** The vendor bundles tool versions the organisation does not pin, and the gateway cannot reject calls when the vendor silently upgrades. The signed-manifest discipline from [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md) must be preserved — the imported entry is version-pinned.

## What this chapter does NOT cover

- **The identity substrate** that issues the tokens tools consume — [chapter 2](02-identity-side-vendor-landscape.md).
- **The PDP** that decides whether the tool call is allowed — [chapter 3](03-policy-plane-vendor-landscape.md).
- **The AI-governance-platform layer** that stores tool-catalog documentation — [chapter 4](04-ai-governance-platform-honesty-check.md).
- **The per-surface build-vs-buy matrix** that composes these per-vendor scores — [chapter 6](06-build-vs-buy-matrix-authoring.md).
- **The attestation obligations** that attach to a tool-registry / broker vendor on the runtime path — [chapter 7](07-vendor-attestation-templates-m-25-22.md).

## Summary

- Tool use decomposes into five sub-surfaces: catalog + registry, MCP boundary authorisation, approval + consent, supply-chain assurance, A2A governance.
- Arcade.dev and Composio lead on sub-surface 1 for commodity SaaS integrations and on sub-surface 3 (consent capture); Toolhouse covers similar ground with its own differentiators; Cloudflare's MCP + Workers OAuth path leads on sub-surface 2 for hosted MCP servers.
- The registry-authority invariant — one authoritative registry per tool — survives every vendor pick; vendors import into the registry, they do not replace it.
- The hand-rolled gateway from [mod-304 ch 5](../mod-304-tool-use-and-mcp-governance/05-mcp-tool-call-authorization-contract.md) is almost always built in-house; the registry is almost always built in-house; the broker is bought for the delivery convenience on commodity SaaS.
- Score cell-by-cell against the five sub-surfaces with evidence-tier discipline from [chapter 1](01-scope-and-the-procurement-legal-boundary.md).

Continue to [chapter 6](06-build-vs-buy-matrix-authoring.md) for the per-surface build-vs-buy scoring matrix authoring process.
