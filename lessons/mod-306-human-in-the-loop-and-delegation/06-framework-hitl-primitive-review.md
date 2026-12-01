# Framework HITL primitives — LangGraph, OpenAI Agents SDK, Claude Agent SDK, Google ADK against the governance contract

> **This chapter answers:** given that [chapter 1](01-article-14-to-hitl-primitives.md) fixes the primitives the fleet needs and chapters 2–5 specify how each primitive must behave, which agent frameworks actually implement those primitives, under what names, with what properties, and how do you score a given framework against the governance contract so that "we chose framework X" is a defensible decision rather than a vendor preference?

## Why the choice matters

The governance contract is framework-agnostic: an approval gate must produce a receipt, a deadman must fail closed, an interrupt must resume from a safe point. What is *not* framework-agnostic is whether a given framework exposes the primitives at all, exposes them with the correct semantics (atomicity, resumability, receipt emission), and exposes them in a way the product-side team (`agentic-ai-engineer`, level 30) can wire without writing a wrapper the governance team then has to audit.

A fleet that chose a framework whose "interrupt" does not guarantee a safe point has a governance liability — every tier-1 agent on that framework carries a risk that the governance team either accepts or compensates for with scaffolding. Picking a framework is, therefore, a governance-engineer veto surface. [Chapter 6 of this module](06-framework-hitl-primitive-review.md) is the rubric for exercising that veto.

This chapter is intentionally cautious about *current* framework capabilities — framework APIs change faster than curriculum does. Every framework-specific claim below is tagged as of the referenced version; several come with explicit `needs-research` markers because the stable state at your time of reading may have moved.

## The scoring rubric

Six dimensions. Each dimension scores 0 (unsupported), 1 (partial / requires wrapper), 2 (supported with correct semantics), or 3 (supported with receipt emission built in). The framework's score is the sum. A score below 10 for a tier-1 agent is a veto; between 10 and 13, a conditional green with documented compensating controls; 14+, acceptable for tier-1.

| # | Dimension | What a 3 looks like |
|---|---|---|
| 1 | **Interrupt with safe-point semantics** | The framework guarantees interruption only at a point where in-flight tool calls have resolved and state is serializable. Replayable from the interrupt point. |
| 2 | **Approval-gate hook before a tool call** | The framework exposes a hook that fires *before* the tool call, blocks execution, and yields control to a reviewer. Supports arbitrary blocking (seconds to hours). |
| 3 | **Per-call permission callback** | A `canUseTool`-style callback that returns allow / deny / modified-parameters. The framework honours the callback result and does not degrade on "slow" callbacks. |
| 4 | **Structured state persistence across the pause** | The agent's state (messages, tool-call plan, intermediate variables) is checkpointed with a schema the governance surface can introspect, not an opaque blob. |
| 5 | **Receipt emission tied to the primitive** | Each primitive fires an event the audit stream can consume. The event schema is declared and stable. |
| 6 | **Suspension / cancellation hook for deadman** | The framework exposes a signal the deadman can set that terminates running sessions at the next safe point, including mid-reasoning. |

Dimensions 1 and 6 are the two highest-risk axes; a framework that scores low on either is harder to compensate for than one that scores low on 3 or 5. The next sections apply the rubric to four frameworks.

## LangGraph

[LangGraph](https://langchain-ai.github.io/langgraph/) is a graph-based orchestration framework built by LangChain for agent flows. Its human-in-the-loop (HITL) support is among the most mature in the ecosystem; the framework's documentation treats HITL as a first-class concern rather than an aftermarket addition.

### Primitives offered

- **`interrupt(payload)`** — a function callable inside a node that pauses the graph, stores state via the configured checkpointer, and surfaces the `payload` to the client. The client receives the interrupt and either `Command(resume=...)` resumes the node (re-executing it from the top with the resume value in scope) or `Command(goto=...)` jumps to a different node.
- **Checkpointers** (`InMemorySaver`, `SqliteSaver`, `PostgresSaver`) — persist graph state keyed by a `thread_id`. The checkpointer is where resumability and introspection are grounded.
- **Static breakpoints** — `interrupt_before=[...]` and `interrupt_after=[...]` on `compile()` pause before or after a named node. Useful for always-review patterns on specific nodes.
- **`Command(update=..., resume=...)`** — on resume, the client can update graph state and provide the resume value atomically.

See the [LangGraph HITL tutorial](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/) for the authoritative treatment.

### Rubric scoring (as of LangGraph 0.3.x — verify against the current release)

| # | Dimension | Score | Notes |
|---|---|:---:|---|
| 1 | Interrupt with safe-point semantics | 2 | `interrupt()` is called from inside a node; the node re-executes on resume. Safe-point is "between nodes" by default. In-flight tool calls inside a node are not atomic across interrupt unless the node is structured as a single tool call. The pattern is well-documented but *the developer* is responsible for structuring nodes correctly. |
| 2 | Approval-gate hook before a tool call | 3 | A pre-tool-call node that `interrupt()`s is the canonical pattern. The pause is arbitrary-duration via the checkpointer. |
| 3 | Per-call permission callback | 2 | Implemented via the pre-tool-call node pattern rather than a dedicated callback. Flexibility is a benefit; conformity to a standard shape across frameworks is weaker. |
| 4 | Structured state persistence | 3 | Graph state is a typed `TypedDict` or Pydantic model; the checkpointer stores it with a schema. Introspectable. |
| 5 | Receipt emission tied to the primitive | 1 | No native receipt emission. The developer emits events via logging or the configured tracer (LangSmith, OpenTelemetry). Governance has to standardise the emission shape. |
| 6 | Suspension hook for deadman | 2 | Suspension signal is read via the checkpointer — a flag in the state. Nodes check the flag at entry; a compliant node pattern halts. Not a framework-level hook; depends on developer discipline. |

**Total: 13/18.** Conditional green for tier-1 with the following compensating controls:

- A pre-tool-call interrupt wrapper that the governance team supplies and the product team uses verbatim. The wrapper emits the receipt, checks the suspension flag, and enforces the scope-narration contract on the interrupt payload.
- A node-structure guideline mandating one tool call per node for tool calls that trigger approval gates. Multi-tool-call nodes are allowed only when the tool calls are provably compensatable.
- A standard interrupt-payload schema the surface team consumes.

### Code sketch (illustrative, not production)

```python
# Pattern expected by the governance contract on LangGraph
from langgraph.graph import StateGraph
from langgraph.types import interrupt, Command

def refund_execute_node(state: RefundState) -> RefundState:
    # Deadman check at entry
    if state.suspension_flag:
        return state.with_event({"type": "halted_for_suspension"})

    action = propose_refund(state)
    if gate_triggers(action, state.agent):
        payload = {
            "kind": "approval_gate",
            "gate_id": gate_for(action),
            "action_hash": hash_action(action),
            "narration": narrate(action, state.locale),
            "agent_fingerprint": state.agent.fingerprint,
            "authority_chain": state.delegation_receipt_id,
        }
        decision = interrupt(payload)          # blocks; client resumes via Command(resume=...)

        emit_approval_receipt(payload, decision)    # <-- compensating control, not native

        if decision["outcome"] != "allow":
            return state.with_event({"type": "gate_denied", "receipt": decision["receipt_id"]})

        state = state.with_approval_receipt(decision["receipt_id"])

    receipt = execute_refund(action, state)
    return state.with_execution_receipt(receipt)
```

Note the `emit_approval_receipt` call is scaffolding the governance team provides. LangGraph does not emit this natively; the wrapper is part of the fleet's platform library.

## OpenAI Agents SDK

The [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) (released 2025) is OpenAI's framework for building multi-agent flows. Its model is agents + handoffs + guardrails, with a built-in event loop.

### Primitives offered

- **Guardrails** — pre-tool-call and pre-response callbacks. The `InputGuardrail` and `OutputGuardrail` abstractions can inspect the model's intended tool call and short-circuit the invocation.
- **Handoffs** — agent-to-agent routing; a human-review node can be modelled as an "agent" the orchestrator hands off to.
- **Session memory** — persistent across interactions keyed by a session identifier.
- **Tool approval patterns** — documented recipes using guardrails to gate specific tools. There is no built-in `interrupt()` with arbitrary pause duration; the recipe is to raise a specific exception, catch it at the application layer, hold state, and re-enter the agent later.

<!-- needs-research: the current (late 2026) state of the OpenAI Agents SDK HITL support, including whether native pause/resume with a checkpointer has been added since the initial release. -->

### Rubric scoring (as of OpenAI Agents SDK ~1.0 — verify against current release)

| # | Dimension | Score | Notes |
|---|---|:---:|---|
| 1 | Interrupt with safe-point semantics | 1 | No native `interrupt()` with checkpointer. Pause is implemented via exception + application-level state capture. Safe-point semantics are the developer's responsibility. |
| 2 | Approval-gate hook before a tool call | 2 | Guardrail runs pre-call; can block. Blocking is bounded by the application's event loop; long waits require re-entry patterns. |
| 3 | Per-call permission callback | 2 | Via guardrails. Shape differs from `canUseTool` — richer inspection, less standard. |
| 4 | Structured state persistence | 1 | Session memory is message-oriented. Structured graph-state is not native; the application layer reconstructs from history. |
| 5 | Receipt emission tied to the primitive | 1 | Tracing is built-in but not receipt-shaped. Governance supplies the receipt schema. |
| 6 | Suspension hook for deadman | 1 | Session-level cancellation available. Not a framework-level suspension signal checked at every step. |

**Total: 8/18.** Below the tier-1 veto threshold. Usable for tier-3 / tier-4 with wrapper discipline; the fleet owner should not deploy tier-1 agents on this SDK without substantial compensating controls — typically a wrapper layer over the SDK that implements LangGraph-equivalent primitives.

The SDK's strengths lie elsewhere (multi-agent handoffs, model routing). For the HITL contract specifically, a LangGraph-flavoured wrapper on top is the pattern most teams converge on.

## Anthropic Claude Agent SDK

The [Claude Agent SDK](https://docs.anthropic.com/en/api/agent-sdk/overview) (introduced late 2024, maturing through 2025–2026) gives first-class access to the agent loop that powers Claude Code and related products. HITL is centred on the `canUseTool` permission callback.

### Primitives offered

- **`canUseTool(tool_name, inputs, context)`** — a callback the SDK invokes before any tool call. Return values include `allow`, `deny`, `ask_user`, or modified parameters.
- **System-prompt oversight framing** — the SDK supports operator-authored system prompts that describe oversight requirements; tool calls that violate them can be caught via `canUseTool`.
- **Session state** — persistent across turns; introspectable.
- **Subagents** — delegated sub-tasks with their own oversight context.
- **Hooks for tool call lifecycle** — pre-tool, post-tool, on-error.

### Rubric scoring (as of Claude Agent SDK ~1.x — verify against current release)

| # | Dimension | Score | Notes |
|---|---|:---:|---|
| 1 | Interrupt with safe-point semantics | 2 | `canUseTool` fires pre-call with the tool call parameters fully resolved. Return `deny` or `ask_user` effectively pauses. Arbitrary-duration pause supported via the callback blocking. |
| 2 | Approval-gate hook before a tool call | 3 | The entire SDK is organised around this hook. First-class support. |
| 3 | Per-call permission callback | 3 | `canUseTool` is the exemplar of this dimension — the callback can allow, deny, modify, or route to a user. |
| 4 | Structured state persistence | 2 | Session is introspectable; state is messages-plus-metadata. Not as structured as a typed graph-state but richer than opaque. |
| 5 | Receipt emission tied to the primitive | 1 | No native receipt. Governance supplies the schema; the callback wrapper emits it. |
| 6 | Suspension hook for deadman | 2 | Returning `deny` from `canUseTool` for all tool calls effectively suspends the agent. There is no framework-level `cancel_session()` with revocation side-effects; the suspension is at the callback boundary. |

**Total: 13/18.** Conditional green for tier-1, with compensating controls similar to LangGraph:

- The `canUseTool` callback is implemented as a *governance-supplied wrapper* that evaluates the policy, emits the receipt, checks the suspension flag, and only then calls the product-team's business logic.
- Scope narration is enforced in the wrapper — the callback's `ask_user` surface shows narrated text, not raw parameters.
- A deadman-check in the wrapper short-circuits to `deny` when the suspension flag is set, with the suspension record emitted on the audit stream.

### Code sketch (illustrative)

```python
# Governance-supplied wrapper around canUseTool
async def governed_can_use_tool(tool_name, inputs, context):
    if await is_suspended(context.agent_id):
        await emit_deadman_denied(context, tool_name, inputs)
        return {"decision": "deny", "reason": "agent_suspended"}

    gate = gate_triggers_for(tool_name, inputs, context)
    if gate:
        narration = narrate(tool_name, inputs, context.locale)
        decision = await enqueue_approval_gate(
            gate, tool_name, inputs, context, narration
        )
        await emit_approval_receipt(decision)
        if decision.outcome != "allow":
            return {"decision": "deny", "reason": decision.reasons}
        return {"decision": "allow", "modified_inputs": decision.modified_inputs}

    return {"decision": "allow"}
```

This wrapper is the point where the product team and the governance team meet — the wrapper is a governance product, the business policy inside it is the policy bundle, the enqueue surface is the shared approval queue.

## Google ADK (Agent Development Kit)

The [Agent Development Kit](https://google.github.io/adk-docs/) (Google, 2025) is Google's open-source framework for building agents with a callback-centric model. ADK's HITL story is organised around before/after-model and before/after-tool callbacks, plus a "long-running tools" pattern for async approvals.

### Primitives offered

- **`before_tool_callback(tool, args, tool_context)`** — fires before a tool invocation; returning a dictionary short-circuits the call with the returned value.
- **`after_tool_callback`**, **`before_model_callback`**, **`after_model_callback`** — the broader callback suite.
- **Long-running tools** — a `long_running=True` flag on a tool function marks it as async-approval-capable; the agent's loop can suspend waiting on the external result.
- **Session services** — persistent across invocations.
- **Explicit human-approval samples** in the ADK documentation show the end-to-end pattern.

<!-- needs-research: the stable (2026) state of ADK's HITL documentation and whether a dedicated `interrupt()`-equivalent primitive has been added. -->

### Rubric scoring (as of ADK ~0.5 / 1.x — verify against current release)

| # | Dimension | Score | Notes |
|---|---|:---:|---|
| 1 | Interrupt with safe-point semantics | 2 | `before_tool_callback` + long-running tools model arbitrary-duration pause. Safe-point semantics are between tool invocations by default. |
| 2 | Approval-gate hook before a tool call | 3 | `before_tool_callback` is the canonical pattern. |
| 3 | Per-call permission callback | 3 | The callback suite fits the dimension cleanly. |
| 4 | Structured state persistence | 2 | Session service persists state; shape depends on the session service implementation. |
| 5 | Receipt emission tied to the primitive | 1 | No native receipt; developer emits. |
| 6 | Suspension hook for deadman | 2 | Suspension check is in the callback; effect is at the callback boundary. |

**Total: 13/18.** Conditional green for tier-1 with the same class of wrapper discipline as LangGraph and the Claude Agent SDK.

ADK's strength is the clean callback contract; its weakness, for HITL purposes, is the same as every framework in this list — no native receipt emission.

## Summary scoring table

| Dimension | LangGraph | OpenAI Agents SDK | Claude Agent SDK | Google ADK |
|---|:---:|:---:|:---:|:---:|
| 1. Interrupt + safe-point | 2 | 1 | 2 | 2 |
| 2. Pre-tool-call approval hook | 3 | 2 | 3 | 3 |
| 3. Per-call permission callback | 2 | 2 | 3 | 3 |
| 4. Structured state persistence | 3 | 1 | 2 | 2 |
| 5. Receipt emission tied to primitive | 1 | 1 | 1 | 1 |
| 6. Suspension hook for deadman | 2 | 1 | 2 | 2 |
| **Total** | **13** | **8** | **13** | **13** |

Three observations.

- **No framework scores a 3 on receipt emission.** Every framework requires the governance team to supply the receipt layer. Treat this as the *fleet's shared platform library*, not as per-agent engineering.
- **LangGraph and Claude Agent SDK are roughly peer for HITL.** They approach the primitive differently (graph nodes vs. per-call callback) but the semantic coverage is comparable.
- **OpenAI Agents SDK is a tier-3-or-below HITL fit on its own.** Teams using it for tier-1 agents typically wrap it with a LangGraph-flavoured layer.

## The framework-review deliverable

When the governance team evaluates a framework for tier-1 use, the deliverable is a signed artefact with:

- The rubric scores with concrete evidence per dimension.
- A list of the compensating controls required (receipt wrapper, suspension checks, node-structure guidelines).
- A specific version of the framework the score applies to.
- A re-review trigger — typically every two minor versions or on any CVE affecting the HITL path.

Exercise-06 asks you to produce this artefact for a framework of your choice.

## The role boundary: who evaluates, who integrates

- **Governance engineer (this role)** owns the rubric, the scoring, the receipt-wrapper specification, and the veto. If the framework scores below threshold the role declines to approve agents on it for the implicated tier.
- **Agentic AI engineer (peer, level 30)** wires the framework into the product. They implement the agent, choose the nodes, call the callbacks, and use the receipt-wrapper library. They do not negotiate the rubric.
- **Platform engineer (level 40)** operates the framework (version pinning, CVE patching) and the shared receipt library.

The negotiation between governance and product on framework choice is a recurring one — the right framework for the product's ergonomics is not always the one with the highest HITL rubric score. The usual resolution is a *hybrid*: use the preferred framework and supply a governance-authored wrapper that raises its effective score. The wrapper is itself a durable artefact; it is maintained across framework versions and re-reviewed at each version bump.

## Drift: the framework changed under you

Framework APIs move. LangGraph has rewritten its HITL API across minor versions; the Claude Agent SDK's `canUseTool` signature has evolved; ADK is pre-1.0 and in flux. The governance contract must therefore pin to specific versions and re-review on upgrade.

The specific drift risks:

- **New primitive, same name.** A function named `interrupt` that used to be safe-point-clean may become mid-call interruptible in a new version. Re-review the dimension-1 score every upgrade.
- **Removed primitive.** A framework may remove a HITL function that was deprecated. The wrapper library's references break; the agents built on the wrapper fail silently.
- **Changed semantics in checkpointing.** A new checkpointer backend may lose fields in a serialisation round-trip. The resumability property degrades silently.

Each of these is a reason to pin framework versions in the agent's registration intake and gate the upgrade through re-certification ([mod-305 chapter 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md)).

## Anti-patterns

- **"The framework's documentation says HITL is supported — ship it."** The dimensions are specific. "Supported" could mean dimension 2 is covered; it rarely covers dimensions 4–6. Score formally.
- **"We'll pick the framework the product team prefers and figure out HITL later."** Later = never. The wrapper library's design feeds back into the product team's ergonomics; building it after the agent is deployed is almost always more painful than the governance team expected.
- **"The score is 11; we can live with it."** 11 means two or three dimensions are at 1 or 0. Document which ones. If dimension 1 or 6 is at 1 or 0, a single failure mode defeats the control; that is the specific case the veto exists for.
- **"The framework emits its own trace events; the receipt is covered."** Trace events are not receipts. They are observability; they are not signed artefacts bound to a decision. The receipt wrapper is still required.
- **"Different agents on different frameworks is fine — they're isolated."** The governance team's receipt library, approval queue, deadman machinery, and audit stream must accept events from every framework in the fleet. Multiple frameworks = multiple wrappers = multiple drift risks. Do it only when the ergonomics gain justifies the cost.

## What this chapter does NOT cover

- **The specific wrapper-library implementation details for each framework** — those are a product of this chapter's rubric but live in the fleet's platform repo, not the curriculum.
- **The override hierarchy that staffs the approval queue the wrapper routes to** — [chapter 7](07-override-hierarchy-and-post-hoc-review.md).
- **The incident-response flow for a framework-level CVE** — [mod-309](../mod-309-agent-incident-response).

## Summary

- Six-dimension rubric: interrupt + safe-point, pre-tool approval hook, per-call permission callback, structured state persistence, receipt emission, suspension hook.
- LangGraph (13/18), Claude Agent SDK (13/18), and Google ADK (13/18) are peer at conditional-green for tier-1 with a governance-supplied wrapper. OpenAI Agents SDK (8/18) is a tier-3-or-below HITL fit without substantial wrapping.
- No framework scores a 3 on receipt emission — the receipt wrapper is a fleet-level platform-library product owned by the governance function.
- Framework version drift is a governance concern. Pin versions in the registration intake and re-review on each minor upgrade.
- Framework choice is a governance-engineer veto surface. Scoring is the artefact that makes the veto defensible.

Continue to [chapter 7](07-override-hierarchy-and-post-hoc-review.md) for the override hierarchy — who approves what at which tier, how approvers rotate, and how emergency-access decisions are reviewed post-hoc.
