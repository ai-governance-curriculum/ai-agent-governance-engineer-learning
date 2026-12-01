# OpenTelemetry Semantic Conventions for Generative AI as the agent telemetry base schema

> **This chapter answers:** when an agent takes an action, what is the *vendor-neutral*, *schema-governed* shape the telemetry has to land in so that a PDP, an auditor, and the evaluation harness can all read the same event — without the governance engineer re-engineering the schema for every model provider, every SDK upgrade, and every new tool-use pattern?

## Why a shared semantic convention

Agent telemetry is a cross-cutting concern. The PDP from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) reads it to score deny/approve decisions; the HITL contract from [mod-306](../mod-306-human-in-the-loop-and-delegation) emits it on every approval and override; the tier-change gate from [mod-307 chapter 7](../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md) writes to it; the incident runbook from [mod-309](../mod-309-agent-incident-response) replays it; the release-gate audit-trail from `ai-evaluation-engineer` consumes it. Every one of those systems reads the same stream.

Without a shared schema, each system invents its own. The PDP writes JSON blobs with ad-hoc keys (`"tool": "banking.transfer"`). The HITL contract emits text lines (`"approver=carol@co approved refund 2500EUR"`). The incident-response tool parses yet another third shape. The result is a brittle audit pipeline whose consumers diverge the moment one provider renames a field or one SDK ships a new event. Two months later the regulator asks for every tool call where a given consent receipt was absent, and nobody can answer in less than a week.

[OpenTelemetry Semantic Conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) are the IETF-equivalent at the telemetry layer. They are maintained by the OpenTelemetry community, span the major providers (OpenAI, Anthropic, AWS Bedrock, Azure OpenAI, Google Vertex AI), and define a single vocabulary — `gen_ai.*` attributes and typed GenAI events — that an agent runtime emits once and every downstream reader consumes without translation.

This module adopts the GenAI conventions as the **base schema** for every agent event. Chapters 2–7 extend them with the governance-specific receipts (action, consent, approval, policy-decision) the semantic conventions do not themselves profile. The extensions are *supplementary attributes*, not a replacement — a telemetry item must remain valid against the GenAI conventions, and must also carry the governance supplement when applicable.

## Status of the semantic convention

The GenAI conventions are an **actively evolving specification**. As of the module's authoring baseline, the authoritative source is the OpenTelemetry semantic-conventions repository, with the GenAI slice at [`opentelemetry.io/docs/specs/semconv/gen-ai/`](https://opentelemetry.io/docs/specs/semconv/gen-ai/). <!-- needs-research: confirm current stable revision of the GenAI semantic conventions in force as of 2026-12. The specification has moved through multiple experimental iterations; the exact attribute names and event schemas drift between revisions. The patterns in this chapter rely on the *shape* of the convention — the `gen_ai.*` namespace, the operation/request/response/usage/tool sub-namespaces, the typed events — which has been stable, but the governance engineer pins the specific revision in the organisation's agent telemetry profile and tracks revisions. -->

The practical discipline: pin the revision in the organisation's agent telemetry profile document; schema-validate every event against that revision; upgrade on a controlled schedule with a documented migration. Treat the GenAI conventions the way you treat an OpenAPI specification — a versioned artefact the producers and consumers both target.

## The span taxonomy — five span kinds every agent emits

Agent telemetry decomposes into five span kinds, all of which carry `gen_ai.*` attributes. The GenAI conventions name three of them directly; the other two (policy-decision, session) are organisation-local supplements this module standardises.

### 1. Session span

The **session span** is the root — one per agent task-session, matching the `session.sid` claim from [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md). Every subsequent span in the session is a child of this span.

```
name:         agent.session
kind:         SERVER (the agent runtime is serving a user or an upstream agent)
duration:     entire session, from first prompt to final response or revocation
attributes:
  gen_ai.agent.id:           "billing-assist-01"
  gen_ai.agent.name:         "billing-assist-01"
  gen_ai.agent.version:      "2026.12.1"
  agent.deployment:          "prod-us-east-2"
  agent.instance:            "i-04d"
  agent.tier:                "T2"
  agent.fleet:               "customer-ops"
  session.sid:               "sess-7b2c9a3f1e"
  session.parent_sid:        "sess-6a1d4e7b"       # if a sub-agent
  session.task_id:           "task-2ab8e0"
  session.user.sub:          "alice@company.com"   # the delegating principal (hashed per org policy)
  session.user.acr:          "urn:agent-id-assurance:workload-attested+dpop"
```

The session span is the attachment point for **session-scoped state** that every downstream span inherits — the acting-as subject, the delegation chain, the tier, the fleet. A child span that wants to policy-decide against `agent.tier` does not re-emit the tier; it reads the inherited attribute. The audit pipeline (chapter 6) uses the session span as the aggregation root.

### 2. Agent span

The **agent span** is one per agent *turn* within the session — one invocation of the agent's planner loop. For an agent that plans → calls a tool → observes → plans → calls another tool → responds, the session has one session span and three agent spans.

```
name:         agent.turn
kind:         INTERNAL
parent:       agent.session
attributes:
  gen_ai.agent.id:              "billing-assist-01"
  gen_ai.operation.name:        "agent.turn"
  session.task_turn:            5
  agent.turn.input_hash:        "sha256:8f2a..."    # hash of the full turn input
  agent.turn.plan.steps:        3                   # declared steps the agent intends to take
  agent.turn.plan.ref:          "plan-sess-7b2c-5"  # content-addressed plan artefact
```

The agent span is the natural attach point for **the plan** — the intent the agent formed before executing. Intent is one of the action-receipt fields ([chapter 2](02-action-receipt-schema.md)); the plan reference on the agent span is how the receipt back-references what the agent intended before it acted.

### 3. Completion (model-call) span

The **completion span** is one per LLM API call. The GenAI conventions are at their most specific here — most `gen_ai.*` attributes are defined against this span.

```
name:         gen_ai.chat                            # or gen_ai.completion, gen_ai.embeddings, etc.
kind:         CLIENT
parent:       agent.turn
attributes:
  gen_ai.system:                "anthropic"          # or openai, azure.ai.openai, aws.bedrock, vertex_ai, ...
  gen_ai.operation.name:        "chat"
  gen_ai.request.model:         "claude-sonnet-4-6"
  gen_ai.response.model:        "claude-sonnet-4-6"
  gen_ai.response.id:           "msg_01A3..."
  gen_ai.response.finish_reasons: ["stop"]
  gen_ai.request.temperature:   0.2
  gen_ai.request.top_p:         0.95
  gen_ai.request.max_tokens:    2048
  gen_ai.usage.input_tokens:    1420
  gen_ai.usage.output_tokens:   312
  server.address:               "api.anthropic.com"
  server.port:                  443
events:
  gen_ai.user.message
  gen_ai.system.message
  gen_ai.assistant.message
  gen_ai.tool.message
  gen_ai.choice
```

The **events** on the completion span are where the content lives — prompts, system messages, tool-call messages, final choice. Whether to record the content *verbatim* on the event or as a hash reference is a governance decision driven by the tier: tier-1 agents typically record verbatim (replay requirement, [mod-307 chapter 5](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md)); tier-4 agents record hashes only. The reproduction-bundle discussion in [chapter 4](04-reproduction-bundles.md) depends on this choice.

### 4. Tool-call span

The **tool-call span** is one per tool invocation. The agent span may be parent of several tool-call spans in one turn.

```
name:         gen_ai.execute_tool                    # per the conventions
kind:         CLIENT
parent:       agent.turn                             # or the completion span that proposed the call
attributes:
  gen_ai.tool.name:             "banking.payment.transfer"
  gen_ai.tool.call.id:          "toolu_01B4..."
  gen_ai.tool.type:             "function"           # or "retrieval", "code_interpreter", "mcp"
  gen_ai.tool.description:      "Initiate a payment transfer"
  mcp.server:                   "mcp.example.com/banking"
  mcp.transport:                "streamable-http"
  tool.input_hash:              "sha256:d4e8..."
  tool.output_hash:             "sha256:a7f1..."
  tool.destructive:             true                  # from the MCP registry (mod-304 ch 3)
  tool.policy_decision_ref:     "pd-2a8b..."         # pointer to the policy-decision span
  tool.approval_receipt_ref:    "ar-9c3d..."         # pointer to the approval-gate receipt, if any
events:
  gen_ai.tool.message
```

The `tool.policy_decision_ref` and `tool.approval_receipt_ref` are the **attribution links** — a tool call always points at the policy decision that admitted it and (if applicable) the approval receipt that cleared the gate. [Chapter 2](02-action-receipt-schema.md) is where the receipt itself lives; this attribute makes the receipt reachable from a trace.

### 5. Policy-decision span

The **policy-decision span** is the organisation-local supplement. Every PDP evaluation (from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) chapter 3) emits one.

```
name:         policy.decision
kind:         SERVER
parent:       agent.turn                              # or the tool-call span whose admission is being decided
attributes:
  policy.engine:                "opa"                # or "cedar", "aws.verified-permissions"
  policy.bundle.ref:            "bundle-2026.12.1"
  policy.bundle.hash:           "sha256:7e3a..."
  policy.decision.outcome:      "allow"              # allow / deny / step_up / require_approval
  policy.decision.reasons:      ["tier.T2.write.requires_approval"]
  policy.decision.ref:          "pd-2a8b..."         # primary key, referenced by tool-call span
  policy.input_hash:            "sha256:9d2c..."     # hash of the canonical policy input document
  policy.duration_ms:           3.2
```

The PDP MUST emit a decision span per evaluation. This is non-negotiable: if the PDP decides and the decision does not land as a span, the audit stream is incomplete. [Chapter 3](03-immutable-audit-logs.md) covers the integrity guarantees that bind the decision to the downstream tool call.

## GenAI events — the content carriers

The GenAI conventions define typed events that ride on completion and tool-call spans. The event vocabulary is what makes a span's content machine-readable — an auditor walking a session runs event queries, not free-form grep.

| Event | Where it fires | Payload shape |
|---|---|---|
| `gen_ai.system.message` | completion span | role=system, content, (hash or verbatim per tier) |
| `gen_ai.user.message` | completion span | role=user, content |
| `gen_ai.assistant.message` | completion span | role=assistant, content, tool-use requests |
| `gen_ai.tool.message` | completion span | role=tool, tool_call_id, content (tool output) |
| `gen_ai.choice` | completion span | the final selected assistant choice, finish reason |

Content recording options (per [the conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)):

- **No content** — the event fires with structural metadata only (role, token counts). Default for tier-4.
- **Content hash** — the event records a hash of the content, verbatim content lives elsewhere. Default for tier-3, often tier-2.
- **Verbatim content** — the event carries the content directly. Required for tier-1 replay; use with access controls on the audit plane.

The choice is policy, not code. The [tier-based control profile](../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md) names content-recording level as one of its binding fields; chapter 3 of this module operationalises the retention and access-control consequences.

### Supplementary events this module adds

The GenAI conventions do not define events for consent, approval, or action-receipt emission. This module adds three:

| Event | Where it fires | Links to |
|---|---|---|
| `aicg.consent.decision` | session span or agent span | the consent receipt from [mod-306 ch 2](../mod-306-human-in-the-loop-and-delegation/02-consent-capture-architecture.md) |
| `aicg.approval.decision` | tool-call span | the approval receipt from [mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md) |
| `aicg.action.receipt` | tool-call span | the action-receipt artefact from [chapter 2](02-action-receipt-schema.md) |

These are organisation-local events. The governance engineer defines their attribute vocabulary; the agent-platform-engineer peer wires the collector to accept them. [Exercise-01](exercises/exercise-01-opentelemetry-genai-schema-review-and-extension.md) is where you produce the extension profile.

## A worked trace — `billing-assist-01` issues a refund

Continuing the running example. The agent receives a message from Alice requesting a refund on ticket ZD-4418. The resulting trace:

```
agent.session (sess-7b2c9a3f1e, task=refund-review-4418, agent=billing-assist-01, tier=T2, user=alice)
├── agent.turn (turn=1)
│   ├── gen_ai.chat (model=claude-sonnet-4-6, input=1420, output=312)
│   │   ├── event gen_ai.user.message
│   │   ├── event gen_ai.system.message
│   │   └── event gen_ai.assistant.message (proposes tool call: zendesk.ticket.read)
│   ├── policy.decision (pd-2a8b, outcome=allow, reasons=[read_scope.ok])
│   └── gen_ai.execute_tool (tool=zendesk.ticket.read, destructive=false)
│       └── event gen_ai.tool.message
├── agent.turn (turn=2)
│   ├── gen_ai.chat (model=claude-sonnet-4-6, input=2200, output=640)
│   │   └── event gen_ai.assistant.message (proposes tool call: refund.execute amount=250 EUR)
│   ├── policy.decision (pd-7c9d, outcome=require_approval, reasons=[tier.T2.refund.>200eur])
│   ├── aicg.approval.decision (receipt=ar-9c3d, approvers=[carol,dan], cross_modal=true, cooldown_s=17)
│   └── gen_ai.execute_tool (tool=refund.execute, destructive=true,
│                             tool.policy_decision_ref=pd-7c9d,
│                             tool.approval_receipt_ref=ar-9c3d)
│       ├── event gen_ai.tool.message
│       └── event aicg.action.receipt (receipt=rec-1f4a)
└── agent.turn (turn=3)
    └── gen_ai.chat (final assistant message to the user)
```

Every attribution question an auditor could ask is answerable from the trace: which tool was called, at which turn, under which plan, under which policy decision, with which approvers, with which model, at what cost, against which fence, for which user.

## The peer boundary this module respects

The GenAI conventions are a *schema*. Emitting them is a *platform* concern. The division of labour:

- **`ai-agent-governance-engineer` (this role, level 30).** Owns the organisation-level agent telemetry profile — the pinned revision of the GenAI conventions, the supplement attributes (`agent.tier`, `agent.fleet`, `policy.decision.*`, `aicg.*` events), the content-recording tier defaults, the schema validators run against the stream.
- **`agent-platform-engineer` (level 40, peer).** Owns the trace-collection backbone — the OpenTelemetry collector configuration, the receivers and exporters, the sampling policy at the collector, the storage sinks the audit pipeline reads from. This role writes the schema; that peer runs the pipes.
- **`ai-infra-sre` (level 35, peer).** Owns the SRE substrate — the storage reliability, the retention enforcement at the storage layer, the observability-of-observability (the collector's own health). This role writes the retention policy; that peer runs the retention.
- **`ai-evaluation-engineer` (level 35, peer).** Consumes the stream for release-assurance audit trails — the evaluation-gate record is a query against the audit stream, scoped to one release candidate's session population.

A failure mode to avoid: this role writing the OpenTelemetry collector configuration. That is the platform engineer's artefact. This role writes the schema document the collector targets. The two roles meet at the review cycle; the division preserves the test-oracle discipline — if the schema breaks, the governance engineer owns it; if the collector drops events, the platform engineer owns it.

## Anti-patterns

- **"We'll emit OTel traces and that's enough."** Spans without the GenAI semantic conventions are free-form OTel — every reader guesses which attribute carries the model, the tool, the token count. Pin the conventions; schema-validate every emitted span.
- **"Per-provider telemetry fields — Anthropic events use `anthropic.*`, OpenAI events use `openai.*`."** The GenAI conventions normalise across providers specifically so your downstream policy, PDP, and audit pipelines are provider-independent. Provider-specific fields are supplementary, not primary; the primary fields are `gen_ai.*`.
- **"Content on the span attribute, not an event."** Span attributes are structural metadata (short, bounded, indexed). Content (prompts, tool outputs) goes on events (large, variable, retention-tiered). Putting content on attributes blows up indices and loses the content-recording-level discipline.
- **"We drop spans at high volume to save cost."** Sampling an agent's action stream silently is the audit-defeating move. If sampling is necessary, decide at the agent-turn or session level — never per span inside a turn — and record the sample ratio on the span. Chapter 3 is specific about the attribution integrity this preserves.
- **"We'll correlate across services by request ID."** Request IDs are vendor-specific and rotate. Correlate by the W3C `traceparent` header plus the `session.sid` claim from the JWT. The GenAI conventions and [RFC 9068 + act claim](05-jwt-act-may-act-claim-flow.md) together make this correlation self-describing.
- **"The audit profile is in Confluence."** The telemetry profile is a schema artefact that CI and the collector consume. It lives in version control, signed, with a revision history. Confluence is an index pointer, not the source of truth.

## What this chapter does NOT cover

- **The action-receipt schema** that rides on the `aicg.action.receipt` event — [chapter 2](02-action-receipt-schema.md).
- **Immutability and retention of the audit stream** once it lands in storage — [chapter 3](03-immutable-audit-logs.md).
- **How a span-and-event trace composes into a reproduction bundle** — [chapter 4](04-reproduction-bundles.md).
- **The JWT claim substrate** the `session.user.*` and `agent.*` attributes derive from — [chapter 5](05-jwt-act-may-act-claim-flow.md).
- **The query interfaces** auditors, regulators, and engineers each use — [chapter 6](06-query-interfaces.md).
- **The peer handoff shape** with platform, SRE, and evaluation engineering — [chapter 7](07-peer-coordination-and-tier-incident-tie-in.md).

## Summary

- The OpenTelemetry Semantic Conventions for Generative AI define a vendor-neutral `gen_ai.*` attribute vocabulary and typed events; this module adopts them as the base schema for every agent telemetry item.
- Five span kinds — session, agent-turn, completion, tool-call, policy-decision — compose into one trace per agent task-session. Content lives on events, not attributes; content-recording level is a tier-driven governance decision.
- Three supplementary events — `aicg.consent.decision`, `aicg.approval.decision`, `aicg.action.receipt` — carry the governance artefacts the GenAI conventions do not profile. [Exercise-01](exercises/exercise-01-opentelemetry-genai-schema-review-and-extension.md) is where you write the extension profile.
- The organisation pins the revision of the GenAI conventions in a signed telemetry-profile document; CI schema-validates every emitted item against the pinned revision.
- Peer division: this role writes the schema; `agent-platform-engineer` runs the collector; `ai-infra-sre` runs the storage; `ai-evaluation-engineer` consumes the stream for release gates.

Continue to [chapter 2](02-action-receipt-schema.md) for the action-receipt schema that sits on top of the span-and-event base.
