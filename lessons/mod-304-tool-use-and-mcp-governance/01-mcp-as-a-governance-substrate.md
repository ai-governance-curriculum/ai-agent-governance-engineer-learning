# MCP as a governance substrate and the role boundary

> **This chapter answers:** why does the Model Context Protocol deserve its own module in an agent-governance curriculum, what new governance object does it put on the table, and where does the governance engineer's work end and the platform engineer's begin?

## Why MCP changes the governance surface

Before late 2024 the tool plane for every agent fleet was bespoke. Each framework shipped its own tool-definition format, each agent embedded its own tool list, and "may this agent call that API" was answered by whoever happened to be writing the agent code that week. There was no standard envelope, no uniform way to enumerate what an agent could do, no stable identity for the surface being called. Governance of tools meant governance of implementation details.

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — announced by Anthropic in November 2024 and now specified at [spec.modelcontextprotocol.io](https://spec.modelcontextprotocol.io/) — removes that particular excuse. MCP standardises the client / server interface between an LLM-powered agent (the client) and any external capability provider (the server) using JSON-RPC 2.0. A server exposes some combination of three primitives — **tools** (model-invoked callable functions), **resources** (readable content), and **prompts** (parameterised templates) — over one of three transports (stdio, HTTP + SSE, or the newer streamable HTTP introduced in the 2025-03-26 revision). The 2025-03-26 revision added an OAuth 2.1 authorization profile; the [2025-06-18 revision](https://spec.modelcontextprotocol.io/) hardened it by pinning Protected Resource Metadata ([RFC 9728](https://datatracker.ietf.org/doc/rfc9728/)) as the discovery path. Every chapter after this one assumes those two revisions.

The material fact for governance is simpler than the protocol: **an MCP server is now a first-class governance artifact**. It has a name, an endpoint, a declared tool list, a declared scope catalogue, a declared authorization server, a version, and (if we insist on it) a signature. Those are exactly the fields an inventory, a registry, an approval workflow, and a supply-chain pipeline want to consume. Before MCP you could not meaningfully say "we have approved the following list of agent tool providers for this quarter." After MCP you can.

## The three governance primitives MCP exposes

Three properties of the protocol are what make the rest of this module possible. Internalise them before anything else.

### 1. Enumerable tool / resource surfaces

Every MCP session begins with the client calling `tools/list`, `resources/list`, and `prompts/list` on the server. The server returns the declared surface — names, titles, input schemas, output schemas (from 2025-06-18), and annotations like `destructiveHint`, `readOnlyHint`, `openWorldHint`. This means a governance plane can:

- Fetch the surface at onboarding time and treat it as the approved allow-list ([chapter 3](03-enterprise-mcp-server-registry.md)).
- Diff the live surface against the approved one on every refresh and raise a finding on divergence ([chapter 6](06-tool-supply-chain-governance-sp-800-204d.md)).
- Reject calls whose tool name or arguments are not in the approved surface ([chapter 5](05-mcp-tool-call-authorization-contract.md)).

A representative `tools/list` response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "list_invoices",
        "title": "List Invoices",
        "description": "List invoices for a customer.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "customer_id": {"type": "string"},
            "limit": {"type": "integer", "maximum": 100}
          },
          "required": ["customer_id"]
        },
        "annotations": {"readOnlyHint": true, "destructiveHint": false}
      }
    ]
  }
}
```

And a representative `tools/call` envelope:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "list_invoices",
    "arguments": {"customer_id": "cus_01HV", "limit": 25}
  }
}
```

Both envelopes are stable. The approval workflow in [chapter 4](04-tool-scope-approval-and-consent-receipts.md) treats the manifest as the artifact being approved; the gateway in [chapter 5](05-mcp-tool-call-authorization-contract.md) treats the envelope as the thing being authorized.

### 2. Explicit client-side consent for tool invocation

The MCP specification is explicit that clients SHOULD obtain user consent before invoking tools with side effects, and that hosts MAY surface tool invocation for approval regardless of the server's own annotations. The protocol does not mandate a particular consent-capture format — that is where this module's [consent-receipt contract](04-tool-scope-approval-and-consent-receipts.md) lives. What the protocol does is reserve the governance decision point: the client is expected to interpose.

### 3. A server identity that can be authenticated

Since the 2025-03-26 Authorization revision, MCP servers exposed over HTTP MUST support an OAuth 2.1 bearer-token authorization profile with discovery via Protected Resource Metadata. The server has a URL identity; a token has an audience claim; the server's authorization server is discoverable from the server itself. This is what lets [chapter 2](02-mcp-authorization-flow-trace.md) trace a single uninterrupted flow from the agent's first unauthenticated call to a scoped, audience-bound access token. Without that identity we would be back in the pre-2024 world of "trust whichever endpoint the agent code points at."

## The governance engineer lens vs the implementer lens

Two different jobs touch MCP. Keep them separate.

- **The implementer lens** — "how do I write an MCP server for my internal billing API." This belongs to whoever owns the API being wrapped. Their concerns: tool schema design, idempotency, error shapes, pagination, output size limits.
- **The governance engineer lens** — "which servers may our agents connect to, under what scopes, with what receipts, on what tier, for how long, with what supply-chain evidence, and what happens when any of that changes." This is what this module teaches.

A governance engineer does not write MCP servers. A governance engineer writes the contract that the servers must satisfy to be reachable from inside our agent fleet, and the evidence that must exist for a particular server to be in that fleet this quarter.

## The six questions this module answers

The nine chapters that follow are organised against six questions that an auditor, a risk owner, or a peer platform engineer will ask on any given day.

1. *How does a specific tool call become authorised?* — the end-to-end protocol trace, with every governance decision point surfaced above it. [Chapter 2](02-mcp-authorization-flow-trace.md).
2. *Which MCP servers are approved, and what do we know about each?* — the enterprise registry schema and the intake workflow. [Chapter 3](03-enterprise-mcp-server-registry.md).
3. *How does a new tool, a new scope, or a new data domain get added or removed?* — the scope-approval workflow and the consent-receipt contract. [Chapter 4](04-tool-scope-approval-and-consent-receipts.md).
4. *What must be true at every tool call, regardless of which SDK the agent uses?* — the tool-call authorization contract the gateway enforces. [Chapter 5](05-mcp-tool-call-authorization-contract.md).
5. *What do we know about the thing we're trusting to produce the tool output?* — supply-chain discipline (provenance, SBOM, signed manifest, change detection) per [NIST SP 800-204D](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf). [Chapter 6](06-tool-supply-chain-governance-sp-800-204d.md).
6. *How does the same discipline extend when one agent delegates to another?* — Agent2Agent (A2A) identity propagation and task receipts. [Chapter 7](07-agent2agent-interaction-governance.md).

Three closing chapters then make the governance posture durable: a rubric for scoring any agent SDK against the invariants from chapters 4–5 ([chapter 8](08-agent-sdk-governance-rubric.md)); a vendor landscape and build-vs-buy matrix for tool registries ([chapter 9](09-tool-registry-vendor-landscape-and-build-vs-buy.md)); and the OWASP Agentic AI threat catalog as the test oracle that proves the controls above are load-bearing ([chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md)).

## The peer boundaries

Two peer roles sit immediately adjacent to this one for the MCP surface. Confusing their responsibilities is the most common failure mode in early agent-governance programmes.

### `agent-platform-engineer` (level 40) — implements the enforcement surface

The platform engineer owns the services that enforce what this role decides. For MCP specifically that means: the **registry service** (persistence, versioning, change-detection daemon), the **tool gateway** (the deny-by-default proxy that sits between agents and MCP servers), the **conformance harness** (the test suite that exercises every gateway invariant in CI). This role authors the registry schema the service implements, the policies the gateway evaluates, and the test oracle the harness uses to decide pass or fail. We write the contract; they operate the enforcement.

Division of labour in one line:

- *We say "the gateway MUST reject tool calls whose audience is not {server_id}."*
- *They say "here is the service that does so, at this SLO, with this failure mode, and here is the dashboard that proves it."*

### `ai-risk-engineer` (level 25) — owns the red-team methodology that validates approvals

The AI risk engineer owns the *empirical* side of model and agent risk — adversarial prompt corpora, indirect-prompt-injection fixtures, jailbreak taxonomies, guardrail-effectiveness evaluations. When we approve an MCP server for tier 2 use (chapter 4), part of the evidence we demand is a red-team result from this peer. When [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md) says "indirect prompt injection via tool output is what we are defending against," the technique catalogue and the test corpus are theirs. We consume their findings; they consume our scope.

Division of labour in one line:

- *They say "here is the indirect-prompt-injection corpus that reliably bypasses naive guardrails on this tool shape."*
- *We say "therefore the registry requires that `tools/list` descriptions be reviewed for injection payloads before approval, and the gateway MUST isolate tool-returned text from the instruction channel."*

Boundaries to the rest of the stack — `ai-governance-analyst` (operational inventory legwork), `llm-application-developer` (LLM / tool-call fundamentals), `agentic-ai-engineer` (builds the agents we govern), `agentic-safety-engineer` (frontier-agent red-team) — live in [`CURRICULUM.md`](../../CURRICULUM.md) and get picked up again in [mod-312](../mod-312-cross-functional-agent-governance-program).

## Anti-patterns

- **"We'll approve MCP servers the same way we approve APIs."** Approving APIs produces a one-time ticket; approving an MCP server produces a durable contract that binds the live tool manifest, a scope allow-list, a tier, a consent receipt, a supply-chain evidence bundle, and an idle-reclamation schedule. Chapters 3 and 4 make this concrete.
- **"The agent SDK handles tool permissions, so the gateway can be thin."** No. The gateway is the deny-by-default, SDK-independent choke point. The SDK's permission layer is a defence in depth; it is not the control. [Chapter 5](05-mcp-tool-call-authorization-contract.md) and [chapter 8](08-agent-sdk-governance-rubric.md) separate the two.
- **"MCP is a dev tool, we'll govern it when we see it in production."** The tool-definition manifest is the attack surface — even an internal-only MCP server can smuggle instructions into a model through tool descriptions ([chapter 10's](10-owasp-agentic-threats-as-mcp-governance-oracle.md) indirect-prompt-injection class). Pre-production MCP servers must be in the registry too.
- **"Local stdio MCP servers don't need governance, they're on-box."** Many enterprise desktop agents today run stdio MCP servers that ship with the installer. Those servers have the same ability to read the user's files, call network services, and emit instruction-shaped text as any remote server. They need the same registry entry, the same signed manifest, and the same supply-chain discipline. The transport is a distraction.

## What this chapter does NOT cover

- *How the authorization handshake actually executes on the wire* — [chapter 2](02-mcp-authorization-flow-trace.md).
- *What goes into a registry entry* — [chapter 3](03-enterprise-mcp-server-registry.md).
- *How a scope delta gets approved* — [chapter 4](04-tool-scope-approval-and-consent-receipts.md).
- *What the gateway must enforce per call* — [chapter 5](05-mcp-tool-call-authorization-contract.md).
- *What supply-chain evidence we require* — [chapter 6](06-tool-supply-chain-governance-sp-800-204d.md).
- *How this extends to agent-to-agent delegation* — [chapter 7](07-agent2agent-interaction-governance.md).
- *How we score an SDK against our contract* — [chapter 8](08-agent-sdk-governance-rubric.md).
- *When to build vs buy* — [chapter 9](09-tool-registry-vendor-landscape-and-build-vs-buy.md).
- *Which threats we are testing against* — [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md).

This chapter sets the vocabulary. Every subsequent chapter is a load-bearing layer on top of it.

## Summary

- MCP standardises the tool-plane envelope: JSON-RPC 2.0 with three primitives (tools, resources, prompts), three transports (stdio, HTTP + SSE, streamable HTTP), and — since 2025-03-26 — an OAuth 2.1 authorization profile with [RFC 9728](https://datatracker.ietf.org/doc/rfc9728/) Protected Resource Metadata discovery.
- The arrival of a stable, enumerable server identity promotes "which tools can our agents call" from an implementation detail to a durable governance artifact that an inventory, a registry, and an approval workflow can consume.
- The three protocol-level governance primitives this module leans on are (i) `tools/list` / `resources/list` enumeration, (ii) the client's responsibility to interpose on side-effect tools, and (iii) authenticable server identity.
- The governance engineer writes the registry schema, the approval workflow, the tool-call contract, the supply-chain evidence contract, the A2A trust model, the SDK rubric, the vendor matrix, and the OWASP-threat crosswalk.
- `agent-platform-engineer` (level 40) implements the registry service, the gateway, and the conformance harness that enforces what this role writes. `ai-risk-engineer` (level 25) owns the red-team methodology whose findings this role consumes as approval evidence.

The next chapter traces the MCP Authorization handshake end to end and surfaces the ten governance decision points that sit above the protocol — the scaffolding every other chapter in this module hangs from. Continue to [chapter 2](02-mcp-authorization-flow-trace.md).
