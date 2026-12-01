# Vendor landscape for tool registries and the build-vs-buy decision

> **This chapter answers:** when the organisation asks whether to build the MCP-governance stack from the schema in [chapter 3](03-enterprise-mcp-server-registry.md), the contract in [chapter 5](05-mcp-tool-call-authorization-contract.md), and the supply-chain pipeline in [chapter 6](06-tool-supply-chain-governance-sp-800-204d.md), or to buy something that claims to do it, what are the vendor categories, what do they actually cover versus leave to you, and how do we score a candidate against the chapter 3–8 contract without wishful thinking?

## The four vendor categories in scope

MCP governance crosses at least four categories of commercial product. Each category sits on a different part of the control plane and no single category covers the whole chapter 3–8 contract. The build-vs-buy decision is almost always *which parts we buy* and *which parts we build* rather than a single all-or-nothing switch.

### Category 1 — Tool-call brokers and tool registries

Products that stand between an agent and a collection of tools, often providing OAuth to downstream services, a tool catalog, and a single-SDK integration surface for agents. Representative:

- **[Arcade.dev](https://arcade.dev/)** — tool authorization platform, [documentation on handling OAuth for tools](https://docs.arcade.dev/) that provides managed user-consented auth to a catalog of tools.
  <!-- needs-research: confirm Arcade.dev's current support for signed tool manifests and OIDC-bound signer identities -->
- **[Composio](https://composio.dev/)** — tool catalog with managed authentication for third-party SaaS tools; agents connect once and inherit a managed-tool surface.
  <!-- needs-research: confirm Composio's current coverage of SBOM, SLSA provenance, and signed-manifest attestation per their tool catalog entries -->

What these cover natively (typically): tool catalogs, OAuth brokering to downstream SaaS, per-user consent capture at the tool-call layer, SDK integration bindings.

What they leave to you (typically): the enterprise registry schema ([chapter 3](03-enterprise-mcp-server-registry.md)) in its full form, the deny-by-default gateway ([chapter 5](05-mcp-tool-call-authorization-contract.md)), the signed tool manifest, SLSA provenance of the broker's own tools, A2A trust registry, OpenTelemetry-GenAI action-receipt emission in your own audit sink.

### Category 2 — MCP hosts with managed authorization

Platforms that host MCP servers and the authorization machinery around them.

- **[Cloudflare remote MCP + Workers OAuth](https://developers.cloudflare.com/agents/model-context-protocol/)** — a remote MCP hosting path with Workers OAuth Provider for authorization.
  <!-- needs-research: confirm Cloudflare Workers OAuth Provider support for Protected Resource Metadata (RFC 9728) discovery and Resource Indicators (RFC 8707) at release time -->

What they cover natively: managed authorization server pieces, hosting of the MCP server itself, often PKCE / DCR / PRM out of the box.

What they leave to you: the enterprise registry that decides whether the hosted server is approved, the enterprise-specific scope allow-list, the A2A trust registry, the supply-chain evidence for any custom code running inside the host.

### Category 3 — Agent-side tool-approval surfaces

The UX that fires in the agent client when a tool needs user approval — IDEs, coding assistants, agent apps.

- **Anthropic Claude Code** and other IDE-style agents expose permission prompts for tool use and MCP support inside the client ([Claude Code docs](https://docs.claude.com/en/docs/claude-code/)).
  <!-- needs-research: confirm current enterprise-managed configuration surfaces for agent-side permissions in Claude Code and comparable IDEs (Cursor, Windsurf) -->
- **Cursor** and **Windsurf** are competing IDE-centric agent surfaces with their own approval UX.

What they cover natively: per-user, per-call interactive approval; often a per-workspace allow-list.

What they leave to you: enterprise approval policy (the user's allow-list is not the enterprise's allow-list), OOB owner acknowledgement ([chapter 4](04-tool-scope-approval-and-consent-receipts.md)), the signed registry, audit receipts into the enterprise bucket.

### Category 4 — AI-governance platforms with tool-registry modules

The broader AI-inventory / policy-management platforms that host the AI use-case registry the MCP server entries are children of ([chapter 3](03-enterprise-mcp-server-registry.md)):

- **[Credo AI](https://www.credo.ai/)** — AI use-case registry, policy mapping, assessment workflows.
  <!-- needs-research: confirm Credo AI's native MCP-server entity support, or whether the MCP server is modelled as a sub-component of an AI use-case -->
- **[ServiceNow AI Control Tower](https://www.servicenow.com/products/ai-control-tower.html)** — AI inventory, lifecycle, and risk oversight attached to the CMDB.
  <!-- needs-research: confirm ServiceNow AI Control Tower's CMDB CI class for MCP-server-shaped entities at release time -->
- **[IBM watsonx.governance](https://www.ibm.com/products/watsonx-governance)** — model-and-use-case inventory with policy and attestation attachments.
  <!-- needs-research: confirm watsonx.governance object model for MCP-server-shaped entities at release time -->

What they cover natively: AI use-case registry, policy library, review workflow, assessment questionnaires, regulatory crosswalks (see [mod-311](../mod-311-regulatory-mapping-for-agents)).

What they leave to you: the operational tool-call gateway, the signed tool manifest, the supply-chain evidence pipeline, the per-call action receipts, the A2A trust registry.

## Feature matrix

Rate each category / vendor against the chapter 3–8 contract. This is the shape of the matrix you build; concrete scores are the student's job in [exercise 06-adjacent work](exercises/exercise-06-agent-sdk-governance-rubric-authoring.md) and the organisation's own procurement review.

| Dimension | Category 1 (Arcade, Composio) | Category 2 (Cloudflare) | Category 3 (IDE surfaces) | Category 4 (Credo AI, SN ACT, IBM) |
|---|---|---|---|---|
| Registry schema matches ch 3 | partial | mostly out-of-scope | out-of-scope | partial (use-case level, not tool level) |
| OAuth 2.1 with PRM discovery | partial | yes | partial | out-of-scope |
| Token audience narrowing (RFC 8707) | partial | partial | out-of-scope | out-of-scope |
| Signed tool manifest + verify on refresh | partial | out-of-scope | out-of-scope | out-of-scope |
| SBOM + SLSA provenance of served tools | partial | out-of-scope | out-of-scope | out-of-scope |
| A2A support with cross-tenant trust | out-of-scope | partial | out-of-scope | out-of-scope |
| Consent-receipt emission (Kantara-shape) | partial | out-of-scope | partial | partial (use-case level) |
| Idle-scope reclamation | out-of-scope | out-of-scope | out-of-scope | partial (via policy-attached assessment cadence) |
| Action-receipt emission to enterprise audit sink | partial | out-of-scope | out-of-scope | partial |

Every "partial" in the table is a signal to read the vendor's documentation carefully, score the actual GA support, and either refine the row score or insert a `<!-- needs-research -->` tag to resolve on the next refresh.

## Build-vs-buy decision axes

Five questions decide the build-vs-buy answer for a given category.

### 1. Fit

Does the vendor's model map cleanly onto the chapter 3 registry schema and the chapter 5 contract? If adopting the vendor forces the organisation to rewrite the contract to fit the product, the apparent cost saving evaporates on the next policy change. Fit is the first-order filter.

### 2. Blast radius on vendor compromise

If the vendor is breached, what happens to your agent fleet? For a Category 1 vendor sitting inside the tool-call path, breach is a gateway bypass across every agent using it. For a Category 4 vendor hosting the inventory, breach exposes the AI-system catalog but not the runtime. The acceptable blast radius is lower for vendors on the runtime path.

### 3. Lock-in

Can the organisation export the registry entries, the consent receipts, and the audit events in an open format at any time? Vendors that do not export in machine-readable, specification-aligned formats (JSON Schema, CycloneDX, Kantara CR, OpenTelemetry-GenAI) impose exit cost that scales with time.

### 4. Vendor's own assurance posture

Does the vendor publish SOC 2 Type II, ISO 27001, FedRAMP (if applicable), and SLSA provenance for its own service? A vendor that cannot satisfy the chapter 6 supply-chain contract itself cannot be on the runtime path for tier-1/2 agents.

### 5. Data residency and tenancy

Does the vendor's architecture meet the organisation's data-residency requirements ([chapter 3](03-enterprise-mcp-server-registry.md) `data_residency`)? Does it offer single-tenant or dedicated-infrastructure options for the classes of data that require them? For EEA customers the GDPR Article 28 processor / sub-processor flow-down is a hard constraint ([mod-311](../mod-311-regulatory-mapping-for-agents)).

## A worked decision — hypothetical

Consider a mid-size enterprise: 2000 employees, 50 agents in production across 6 MCP servers, already standardised on Microsoft Entra ID for human identity, already running ServiceNow as the CMDB.

Apply the five axes to each category:

- **Category 4 (ServiceNow AI Control Tower)** — the AI use-case registry already lives naturally where the CMDB is. Fit is high for the use-case entry; the MCP-server entry becomes a child CI class. Lock-in is moderate (ServiceNow is deeply embedded anyway). Blast radius is low (inventory layer). Buy this.
- **Category 1 (Arcade / Composio)** — some of the tools we call are commodity SaaS that would be a pain to wrap in in-house MCP servers. Fit is partial — our chapter 3 schema wants fields the vendor does not natively model. Blast radius is high (runtime path). Likely **buy for a specific subset of tool integrations** with a clear understanding that the registry entry still lives in Category 4 and the gateway still mediates calls to the Category 1 broker.
- **Category 2 (Cloudflare remote MCP + Workers OAuth)** — useful for hosting vendor-shipped MCP servers. Depends on whether the organisation wants a cross-cloud dependency. Fit is partial (OAuth is strong; registry mapping requires work). Possibly **buy as hosting for specific MCP servers**; in-house for others.
- **Category 3 (IDE approval surfaces)** — necessary for developer-facing agents (Claude Code, Cursor, Windsurf). Fit is partial — per-user allow-list does not substitute for enterprise policy. **Use as-shipped for the per-user prompt; the enterprise gateway remains authoritative**; enforce via network policy that forces the IDE's MCP connections through the enterprise gateway.

In this profile, the gateway itself, the signed registry service, the supply-chain verification pipeline, and the A2A trust registry are almost certainly **built in-house**. The AI use-case registry is bought. Specific tool integrations and MCP hosting are bought where the fit is good and built where it is not. The decision is never a single buy-or-build switch.

## Threading into mod-310

This chapter is an MCP-specific slice of the broader build-vs-buy exercise that [mod-310](../mod-310-vendor-landscape-and-build-vs-buy) treats at full scope: identity vendors (Okta Agent IQ, Microsoft Entra Agent ID, SGNL, Veza, Lumos, Astrix, Oasis, ConductorOne), policy vendors (Permit.io, AWS Verified Permissions, Styra), AI-governance platforms (as above), and tool registries (as above). The categories, axes, and anti-patterns in this chapter transfer directly; the dimensions change with the category.

## Regulatory thread into mod-311

Any purchased vendor becomes a data-processor / sub-processor under GDPR Article 28, a provider under the EU AI Act whose obligations flow down to the deployer, and (for federal customers) a vendor whose attestation must satisfy OMB M-25-22. The contract must carry:

- Processing-purpose scoping aligned to the data domains in the registry.
- Sub-processor list with notification of change.
- Data-residency commitments.
- Security-incident notification within a specified window.
- Right-to-audit clauses (walk-through or SOC 2 report).
- EU AI Act provider disclosure obligations if the vendor supplies model-adjacent capability.

[mod-311](../mod-311-regulatory-mapping-for-agents) is where these obligations are mapped in full; call them out in the procurement cover letter so legal and privacy counsel do not have to reconstruct them.

## Anti-patterns

- **"We bought the platform, we have governance."** The AI-inventory platform is not the gateway; the broker is not the registry. Buying one category does not satisfy the chapters 3–8 contract in the other categories.
- **Score vendors on roadmap, not GA.** Most vendors have announced MCP, A2A, or receipt support. Score what ships today, re-score each refresh.
- **Accept vendor's own threat model.** Vendors publish threat models that cover what their product can do. Your organisation's threat model is the [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md) OWASP crosswalk; apply it to the vendor.
- **No exit plan.** A vendor without a documented export path for registry entries, consent receipts, and audit events is a one-way door.
- **Trust the vendor's SLA as a substitute for assurance.** Availability SLA does not cover supply-chain breach, data-residency breach, or downstream-notification failure. Insist on independent assurance.
- **Build what you could buy; buy what you should build.** The gateway invariants in [chapter 5](05-mcp-tool-call-authorization-contract.md) are so tightly coupled to your policy evolution that an external gateway that updates on vendor time will drift. Conversely, the AI use-case registry rarely benefits from being bespoke — buy an inventory platform if you do not already have one.

## What this chapter does NOT cover

- *The full build-vs-buy exercise across identity, policy, AI-governance, and tool registry at once* — [mod-310](../mod-310-vendor-landscape-and-build-vs-buy).
- *The regulatory flow-down to any purchased vendor* — [mod-311](../mod-311-regulatory-mapping-for-agents).
- *The gateway invariants the vendor substitute must honour* — [chapter 5](05-mcp-tool-call-authorization-contract.md).
- *The rubric that evaluates the SDK used against the vendor* — [chapter 8](08-agent-sdk-governance-rubric.md).
- *Which threats the vendor substitute must demonstrate it blocks* — [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md).

## Summary

- Four vendor categories touch MCP governance: tool-call brokers / registries, MCP hosts with managed authorization, agent-side approval surfaces, and AI-governance platforms with tool-registry modules.
- No category alone covers the chapters 3–8 contract; most decisions are "buy here, build there" with explicit integration.
- Five decision axes: fit with the chapter 3 schema, blast radius on vendor compromise, lock-in and exit cost, vendor's own assurance posture (SLSA / SOC 2), data-residency and tenancy.
- In a representative mid-size profile, the AI use-case registry is bought (Category 4), specific tool integrations and MCP hosting are bought selectively, and the runtime gateway + registry + supply-chain pipeline + A2A trust registry are built in-house.
- Every purchased vendor becomes a data processor / sub-processor / EU AI Act provider; [mod-311](../mod-311-regulatory-mapping-for-agents) covers the flow-down.
- This chapter is the MCP slice of the broader build-vs-buy exercise in [mod-310](../mod-310-vendor-landscape-and-build-vs-buy).

Continue to [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md), where OWASP Agentic AI threats become the test oracle that proves this chapter's controls are load-bearing rather than theatrical.
