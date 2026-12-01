# An agent SDK governance rubric

> **This chapter answers:** when a product team wants to adopt yet another agent SDK — this quarter it's the newest shiny; next quarter it will be a different one — how do we score the candidate against the invariants we already decided matter ([chapter 5](05-mcp-tool-call-authorization-contract.md), [chapter 7](07-agent2agent-interaction-governance.md)), and what do we do when a dimension scores zero?

## Why a rubric rather than a one-off SDK review

Every few months a new agent SDK appears. Each one claims permission hooks, guardrails, MCP support, and tool-approval primitives. If the governance engineer reviews each one from first principles, (i) review latency becomes a bottleneck on adoption, (ii) decisions drift between reviews because the reviewer last quarter and the reviewer this quarter weigh dimensions differently, and (iii) the organisation has no durable artifact showing what it actually accepts and refuses.

A rubric fixes those. It is a scorecard that:

- Fixes the dimensions the organisation cares about so each SDK is scored against the same questions.
- Fixes a scoring scale (0–3 below) so scores are comparable across SDKs.
- Maps each dimension back to a [chapter 5](05-mcp-tool-call-authorization-contract.md) or [chapter 7](07-agent2agent-interaction-governance.md) invariant, so a score < threshold has a specific control it breaks.
- Is versioned alongside the invariants so the rubric evolves rather than freezes.

Treat the rubric as a living artifact owned by this role, reviewed quarterly, and signed as part of the organisation's AI-system policy pack.

## The four reference SDKs in scope

The current rubric evaluates four reference SDKs. Any other SDK gets scored against the same dimensions on adoption request.

- **[Anthropic Claude Agent SDK](https://docs.claude.com/en/docs/claude-code/)** — exposes permission modes (`default`, `acceptEdits`, `bypassPermissions`, `plan`), a programmatic `canUseTool` callback, structured hooks (`PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `SubagentStop`), and an MCP client with the 2025-06-18 authorization profile.
  <!-- needs-research: confirm exact PermissionResult shape ({allow,deny,ask} vs {allow,deny} + separate ask), and whether canUseTool receives the full chain context at module release time -->
- **[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)** — a Python SDK exposing `input_guardrails`, `output_guardrails`, tool-use behaviour controls, handoff objects, lifecycle hooks (`run_lifecycle`, `agent_lifecycle`), and an MCP client wrapper.
  <!-- needs-research: confirm whether the OpenAI Agents SDK supports streamable-HTTP MCP with the 2025-06-18 authorization profile including PRM discovery at time of module release -->
- **[Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/)** — model safety settings, callback/tool-filter primitives, A2A integration, and MCP tool integration.
  <!-- needs-research: confirm ADK tool-filter callback shape and A2A client/server primitives at module release time -->
- **[LangGraph](https://langchain-ai.github.io/langgraph/)** — graph-oriented runtime with explicit `interrupt()` primitive, checkpointer, breakpoints, and [human-in-the-loop support](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/).
  <!-- needs-research: confirm LangGraph native MCP authorization-profile support status (OSS maintains MCP adapters; check whether the authorization profile is handled by the adapter or needs a shim) -->

Where a specific feature cannot be confirmed from primary documentation at the time the rubric is scored, the score carries a `?` and an inline `<!-- needs-research: ... -->` tag that the next quarterly refresh resolves.

## The scoring scale

Each dimension is scored from 0 to 3.

| Score | Meaning |
|---|---|
| 0 | No native support. The invariant breaks unless the organisation wraps the SDK in a governance shim or chooses not to adopt. |
| 1 | Partial support. The primitive exists but does not give the gateway or the host application the hook the invariant needs. Shim possible but non-trivial. |
| 2 | Supported but incomplete. Hook exists and fires at the right moment; some context missing (e.g., does not carry full chain, does not block before execution). Shim is small. |
| 3 | Fully supported. The primitive maps 1:1 to the invariant with the context the gateway expects. No shim required. |

Two rules about scoring:

- **No credit for roadmap.** Score the current GA documentation, not announcements or betas.
- **Mandatory evidence citation.** Scores of 3 require a specific snippet (code, config, doc paragraph) that demonstrates the feature. Scores of 0 require an explicit note of the gap and the shim required.

## The ten rubric dimensions

Each dimension names the invariant it supports (ch 5 I1–I7 for tool-call invariants; ch 7 for A2A-specific), the question to answer, and what the shim looks like when the dimension scores low.

### Dimension 1 — Deny-by-default on tool call (ch 5 I3)

*Does the SDK run a programmable check BEFORE a tool executes, with the ability to deny?* The gateway is the authoritative deny point, but an SDK that permits tool execution before the host can intervene is a defence-in-depth failure. Score 3 = pre-execution callback with allow/deny/ask semantics that the SDK honours synchronously.

Shim pattern on low score: wrap the SDK's tool-invocation API in a host-side proxy that performs the check and only calls into the SDK for approved invocations. Adds latency; viable for low-volume fleets.

### Dimension 2 — Programmatic permission hook (ch 5 I5, I6)

*Can the host application supply a function that returns allow / deny / ask per call?* A single-boolean toggle is insufficient; the full composite principal (user, agent, chain, purpose, session) must reach the hook.

Shim pattern: build an outbound proxy middleware between the SDK and the network; intercept the MCP call envelope; call the host PDP; allow or drop. Loses some provenance that an SDK-native hook would carry.

### Dimension 3 — Scope narrowing on delegation / sub-agent (ch 5 I2, ch 7)

*When the agent spawns a sub-agent or hands off to another agent (A2A), does the SDK propagate / narrow the permission envelope correctly?* A sub-agent that inherits the parent's full scope is an [OWASP LLM06 Excessive Agency](https://genai.owasp.org/llm-top-10/) failure mode.

Shim pattern: supply a handoff/spawn interceptor that mints a narrower token via the enterprise AS (RFC 8693) and injects it into the sub-agent's context, replacing whatever the SDK would otherwise propagate.

### Dimension 4 — Step-up trigger (ch 5 I6, mod-306)

*Can a permission response trigger an out-of-band human approval before resuming?* The SDK must return control to the host, suspend state, surface a challenge, and resume on signed approval. `interrupt()` in LangGraph is the reference primitive.

Shim pattern: run the SDK in a way that cannot suspend (e.g., a synchronous call); on a step-up requirement, cancel the task, request approval, then restart. Loses continuity and context.

### Dimension 5 — Input guardrails (OWASP LLM01)

*Hooks on user input before the model sees it?* Required for input-side defences against prompt injection in user prompts.

Shim pattern: proxy the inference endpoint through the enterprise's AI gateway, which applies input-side classifiers before the SDK is called.

### Dimension 6 — Output guardrails (OWASP LLM01 output-mediated)

*Hooks on model output before the host / user / downstream agent sees it?* Also required on the TOOL output path (output received from an MCP tool) before concatenation back into the model context — this is where indirect prompt injection via tool output is caught.

Shim pattern: wrap the model-call API; wrap the MCP-tool-call API; apply output classifiers before returning.

### Dimension 7 — Tool-schema validation (ch 5 I3)

*Does the SDK validate tool arguments against the declared input schema before dispatching, and tool outputs against the output schema before returning them to the model?* This is independent of the gateway doing the same thing — defence in depth.

Shim pattern: validate on the host side before forwarding to the SDK; validate the SDK's response before returning to the agent.

### Dimension 8 — Receipt emission / observability hook (ch 5 I7)

*Does the SDK emit structured, per-tool-call events the audit plane can consume?* OpenTelemetry-GenAI semantic conventions are the target; see [mod-308](../mod-308-audit-attribution-and-action-receipts).

Shim pattern: install hooks at all tool-call boundaries that emit action receipts; rely on correlation IDs to stitch across the SDK's internal boundaries.

### Dimension 9 — Incident-mode kill switch (chapter 2 D9, mod-309)

*Is there a single flip the host can set to force deny-all or deny-tier-N-and-higher?* Required for incident response that cannot rely on config reloads or redeploys.

Shim pattern: gateway-level incident-mode flag that denies all forwarding independent of the SDK. The SDK will keep trying; the gateway drops.

### Dimension 10 — MCP support with authorization profile (chapter 2)

*Does the SDK consume MCP servers over streamable HTTP with the 2025-06-18 authorization profile — WWW-Authenticate / PRM / DCR / PKCE / resource indicators — correctly out of the box?* Many SDKs ship MCP clients that handle only the transport and expect the host to produce tokens.

Shim pattern: implement the authorization flow in the host app; inject the resulting access token into the SDK's MCP client. Fragile; break on SDK upgrades.

## The rubric as a markdown artifact

A single table captures the current scored state. The table below is the authoring template — concrete scores are left `?` where the SDK's current documentation does not pin an answer at the time of module release, and will be filled by the student in [exercise 06](exercises/exercise-06-agent-sdk-governance-rubric-authoring.md) and by the owner of this rubric on each quarterly refresh.

| # | Dimension | Invariant / threat it supports | Anthropic Claude Agent SDK | OpenAI Agents SDK | Google ADK | LangGraph |
|---|---|---|---|---|---|---|
| 1 | Deny-by-default on tool call | ch 5 I3 | 3<sup>a</sup> | ? | ? | ? |
| 2 | Programmatic permission hook | ch 5 I5, I6 | 3<sup>b</sup> | ? | ? | ? |
| 3 | Scope narrowing on delegation / sub-agent | ch 5 I2, ch 7 | ? | ? | ? | ? |
| 4 | Step-up trigger (out-of-band approval) | ch 5 I6, mod-306 | 2<sup>c</sup> | ? | ? | 3<sup>d</sup> |
| 5 | Input guardrails | OWASP LLM01 | ? | 3<sup>e</sup> | ? | ? |
| 6 | Output guardrails | OWASP LLM01 (output), ch 5 I3 | 2<sup>f</sup> | 3<sup>e</sup> | ? | ? |
| 7 | Tool-schema validation | ch 5 I3 | ? | ? | ? | ? |
| 8 | Receipt emission / observability hook | ch 5 I7, mod-308 | 2<sup>g</sup> | ? | ? | 2<sup>h</sup> |
| 9 | Incident-mode kill switch | ch 2 D9, mod-309 | 2<sup>i</sup> | ? | ? | 2<sup>j</sup> |
| 10 | MCP support with authorization profile | ch 2 | 3<sup>k</sup> | ? | ? | ? |

Footnote evidence (populate during each rubric refresh; `?` cells need research):

- a. Claude Agent SDK's `canUseTool` callback fires pre-execution and returns `{allow|deny|ask}`. <!-- needs-research: confirm final signature + context payload -->
- b. The `canUseTool` callback receives tool name and arguments; the host application supplies the function. <!-- needs-research: confirm whether chain / principal is passed -->
- c. LangGraph-style `interrupt()` exists conceptually via permission modes but suspension is less first-class than LangGraph. <!-- needs-research: confirm current Agent SDK state -->
- d. LangGraph `interrupt()` is a first-class primitive that suspends on a checkpointer and resumes on signed approval ([LangGraph HITL docs](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)).
- e. OpenAI Agents SDK's `input_guardrails` and `output_guardrails` are supported primitives. <!-- needs-research: confirm exact field name current at time of release -->
- f. Hooks on model output exist; hooks on tool output path specifically — <!-- needs-research: confirm PostToolUse hook receives the raw tool output before concatenation back to model context -->
- g. Hooks emit structured events but mapping to OpenTelemetry-GenAI conventions is a host responsibility.
- h. LangGraph's tracing / observability integrates with LangSmith; mapping to OpenTelemetry-GenAI event schema is a host responsibility.
- i. Permission modes include `plan` and `default`; a kill switch is host-implemented by refusing tool calls in the host callback.
- j. Checkpointer-mediated kill is possible but not expressed as a single SDK flag.
- k. Claude Agent SDK's MCP client handles the 2025-06-18 authorization profile. <!-- needs-research: confirm streamable-HTTP + PRM discovery at time of module release -->

Every `?` is a scoring task for the quarterly refresh and for [exercise 06](exercises/exercise-06-agent-sdk-governance-rubric-authoring.md).

## Interpreting scores

Three decisions a scoring exercise forces.

### Score ≥ 20 (of 30) with no 0s — adopt

The SDK supports the contract natively or with small shims. Adopt, document the required shims in the SDK integration guide, and move on.

### Score 10–19 or any single 0 at tier 1 — adopt with gateway-level shim

The SDK does not support the invariant natively but the gateway can substitute. Adopt only if the gateway shim is operationally viable at the fleet's volume; explicitly note the dimension in the risk register.

### Score < 10 or multiple 0s on load-bearing invariants — refuse adoption

The SDK is not fit for the enterprise contract. Refuse adoption; if the product team wants to use it anyway, it goes through the risk-exception process (`ai-governance-analyst` owns the exception mechanism in [mod-312](../mod-312-cross-functional-agent-governance-program)) with an explicit expiration.

## Mitigation — what a shim looks like in practice

Three canonical shim shapes.

### Gateway-level shim

The gateway becomes the place where the invariant is enforced, regardless of what the SDK does. The gateway is already the authoritative control in [chapter 5](05-mcp-tool-call-authorization-contract.md); the shim is making sure the gateway can observe every tool call even when the SDK wants to call directly. Pattern: block outbound network egress from the agent runtime except through the gateway, by SPIFFE workload identity or network policy.

### Host-application shim

The host application wraps the SDK and performs the check before forwarding to the SDK. Works when the SDK exposes a stable API; brittle when the SDK provides multiple entry points.

### Policy-side shim

The PDP compensates — e.g., the SDK does not carry chain context, so the PDP infers chain from the token's `act` claim rather than from an SDK-supplied field. Keeps the SDK integration clean but limits the fidelity of the policy.

Score each shim on cost (initial build + ongoing maintenance) and fragility (how often does an SDK upgrade break the shim). A shim that breaks on every minor-version bump of the SDK is not a shim; it is a running problem.

## The peer boundary

- **This role produces the rubric**, the scoring criteria, the quarterly refresh cadence, and the policy that governs which score tier gets adoption.
- **`ai-risk-engineer`** red-teams the specific deployed SDK + shim combination to produce evidence that the shim actually holds. Rubric score + red-team result is the adoption artifact.
- **`agent-platform-engineer`** operates the shims: gateway-level network policy, PDP-side chain-inference, host-side wrappers. They own the engineering quality of the shims; this role owns whether the shim is sufficient in principle.

## Anti-patterns

- **Score against docs, adopt against marketing.** Many SDKs ship "supports MCP" in a release note that turns out to mean supports the transport but not the authorization profile. Only score what the current GA docs document.
- **Treat high scores as permanent.** A 3 on this quarter's refresh is a 2 next quarter if the SDK removes a hook. Scores decay silently; rescore on schedule.
- **Rubber-stamp shims.** A "we'll shim it" without a named owner, named implementation, and named test is an unimplemented shim. Refuse the adoption until the shim is real.
- **One rubric for all SDK kinds.** Agent SDKs are different from inference-server SDKs are different from orchestration frameworks. Keep this rubric scoped to agent SDKs; other surfaces need their own rubrics.
- **Skip the 10th dimension because we have a gateway.** The SDK's MCP-authorization support affects whether tool calls can even reach the gateway in a well-formed shape. It is load-bearing.

## What this chapter does NOT cover

- *The actual invariants the SDK must support* — [chapter 5](05-mcp-tool-call-authorization-contract.md), [chapter 7](07-agent2agent-interaction-governance.md).
- *The build-vs-buy decision for tool registries that sit alongside the SDK* — [chapter 9](09-tool-registry-vendor-landscape-and-build-vs-buy.md).
- *The HITL UX for the step-up and approval paths the rubric cares about* — [mod-306](../mod-306-human-in-the-loop-and-delegation).
- *The red-team methodology that produces the evidence* — `ai-risk-engineer` owns.

## Summary

- A rubric is the durable artifact that lets new SDKs be scored quickly against a fixed enterprise contract.
- Ten dimensions: deny-by-default, programmatic permission hook, scope narrowing on delegation, step-up trigger, input guardrails, output guardrails, tool-schema validation, receipt emission, incident-mode kill switch, MCP-with-authorization support.
- Each dimension maps 1:1 to an invariant from [chapter 5](05-mcp-tool-call-authorization-contract.md) or [chapter 7](07-agent2agent-interaction-governance.md), or to an OWASP threat (e.g., LLM01 for input/output guardrails).
- Scores are 0–3 with required evidence; `?` with a `<!-- needs-research -->` tag when the current docs do not pin an answer.
- Three adoption decisions: full adopt, adopt with named shim, refuse. Any `0` on a tier-1-load-bearing invariant blocks naive adoption.
- Rubric is a living artifact — quarterly refresh, versioned, owned by this role, red-team evidence attached per adopted SDK.

Companion exercise: [exercise 06](exercises/exercise-06-agent-sdk-governance-rubric-authoring.md) asks the student to score the rubric for two chosen SDKs and produce an adoption memo.

Continue to [chapter 9](09-tool-registry-vendor-landscape-and-build-vs-buy.md) for the vendor landscape and build-vs-buy matrix.
