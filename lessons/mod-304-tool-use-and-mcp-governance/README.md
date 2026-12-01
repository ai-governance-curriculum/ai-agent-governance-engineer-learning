# mod-304-tool-use-and-mcp-governance: Tool-Use and Model Context Protocol (MCP) Governance

> Scaffolded by `aicg org execute-plan`. Lecture chapters and exercise content are authored on subsequent autonomous cycles.

**Estimated effort:** 18 hours

## Learning objectives

- Read the Model Context Protocol specification and the MCP Authorization flow as a governance engineer — tracing the OAuth 2.1 + Dynamic Client Registration + PKCE + Protected Resource Metadata (RFC 9728) interaction and identifying the governance decision points that sit above the protocol
- Design an enterprise MCP server registry — intake fields, schema review, risk tier, scope allow-list, data-residency flag, retention / consent policy, approval workflow, change-management discipline — and position it against Credo AI use-case-registry patterns and ServiceNow AI Control Tower
- Design a tool-scope approval workflow — delta review (new tool, new scope, new data domain), consent-receipt capture, out-of-band owner acknowledgement, time-boxed trial approval, reclamation after idle period
- Design the MCP tool-call authorisation contract — token audience narrowing per MCP server, scope-exchange rules, deny-by-default on unknown tool schemas, mandatory signing of tool definitions
- Govern the tool supply chain per NIST SP 800-204D — provenance of the MCP server binary, attestation of the tool-manifest author, signing / verification pipeline, SBOM for the tool server image, change-detection on manifest updates
- Govern Agent2Agent (A2A) interactions — identity propagation on delegation, trust-chain validation across tenants, revocation across A2A boundaries, auditable task-receipt
- Review commercial SDKs and framework hooks against the governance contract — Anthropic Claude Agent SDK permission modes and tool-permission rules, OpenAI Agents SDK guardrail hooks, Google ADK safety settings and A2A, LangGraph interrupt / human-in-the-loop primitives — producing a rubric that future SDK adoption can be scored against
- Review the vendor landscape for tool registries (Arcade.dev, Composio, Cloudflare) and the agent-side tool-approval surface — producing a build-vs-buy matrix that threads into mod-310
- Defend OWASP Top 10 for LLM Applications (LLM01 Prompt Injection, LLM06 Excessive Agency, LLM08 Vector / Embedding Weakness) and the OWASP Agentic AI threat catalog (tool misuse, memory poisoning, indirect-prompt-injection via tool output, cascading-failure, identity-spoofing) as the test oracle for MCP-governance policy
- Cite the boundary to `ai-risk-engineer` (level 25) — that peer owns the red-team and guardrail-effectiveness methodology this role consumes to validate MCP approvals; cite the boundary to `agent-platform-engineer` (level 40) — that peer implements the MCP registry service, the gateway, and the conformance test harness

## Structure

- `01-…md` … `0N-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs.
- `quizzes/`: knowledge checks.
- `resources.md`: external references.
