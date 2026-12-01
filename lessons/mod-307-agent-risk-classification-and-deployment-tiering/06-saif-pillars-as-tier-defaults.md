# SAIF agent-security pillars as tier-specific defaults

> **This chapter answers:** which agent-security pillars from Google's Secure AI Framework (SAIF) map onto this module's tier-based profile, how are those pillars encoded as tier-specific defaults rather than cross-cutting slogans, and how does the governance engineer reconcile SAIF guidance with the policy, HITL, and audit substrates built in earlier modules?

## Why SAIF, and what to extract from it

Google's [Secure AI Framework (SAIF)](https://safety.google/cybersecurity-advancements/saif/) is a vendor-authored, publicly-available baseline that generalises secure-development practice to AI systems. Its central contribution for the governance engineer is a set of design guidelines that are concrete enough to translate directly into runtime defaults — the pillars this chapter picks out are specifically those that shape *agent* deployments, where the LLM is one component in a multi-tool, multi-session, often-autonomous pipeline. <!-- needs-research: the specific stable revision of SAIF in force as of 2026, the current SAIF six core elements, and the agent-specific guidance published alongside it. Google's "SAIF Risk Map" and the "Securing AI Agents" supplementary guidance are the specific references to anchor against; verify titles and URLs. -->

Three pillars from SAIF compose directly with this module's tier-based profile:

1. **Constrained output.** Agents' output is treated as untrusted content and bounded by schema / allow-list / sanitisation at each consumption site. The agent cannot inject commands into a downstream tool's control plane through its output.
2. **Per-session capability caps.** The agent's capability surface in a given session is bounded independently of its *maximum* capability. Session-scoped caps on tool-call count, cost, reachable hosts, and data-class exposure are first-class.
3. **Boundary enforcement.** Trust boundaries between the agent, its tools, its data sources, and its outputs are explicit, cryptographically enforced where possible, and never traversed implicitly by the agent's reasoning.

These three pillars are the module's "SAIF defaults" — the specific defaults the tier-based profile from [chapter 5](05-tier-based-control-profile.md) encodes. Other SAIF pillars (automated defence, incident monitoring, red-teaming, platform hardening) land in adjacent modules ([mod-309](../mod-309-agent-incident-response) for incident, [mod-308](../mod-308-audit-attribution-and-action-receipts) for monitoring, [mod-304](../mod-304-tool-use-and-mcp-governance) for platform). This chapter is the per-tier defaulting of the three agent-specific pillars.

## Pillar 1 — constrained output

The default: **every downstream consumer of the agent's output treats the output as untrusted content**. The agent's LLM core may hallucinate, may be prompt-injected, may be output-manipulated via its tool outputs. The system does not rely on the agent to produce "safe" output; the system constrains the output at each consumption site.

The engineering primitives:

- **Schema-bounded tool invocation.** Tool arguments are validated against a strict schema at the dispatch site. A tool declared as `transfer(amount: int, currency: enum[eur, usd], destination: iban)` rejects any agent invocation that does not match. The MCP server-side validation covered in [mod-304](../mod-304-tool-use-and-mcp-governance) is the primary enforcement point.
- **Allow-list output channels.** The agent's prose output is sent only to approved channels (a specific Slack thread, a specific Zendesk ticket field). The output never reaches a control plane (e.g., an eval'd expression, a shell command, a SQL query) directly.
- **Sanitisation at consumption.** When the agent's output is rendered to a user surface (web UI, email), the rendering escapes consistently — HTML-escape for HTML, markdown-safe for markdown. This is standard web-application discipline; its restatement here is because *agent* outputs are new consumption sites that frequently miss the discipline.
- **No prompt / output passthrough.** If agent A's output is agent B's input, there is a schema between them. Prompt-concatenation between agents is a primary jailbreak path and must be mediated.

### The tier-by-tier defaults

| Field | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|---|---|---|---|---|
| Tool argument schema | Mandatory, strictly-typed, no `additionalProperties` | Mandatory, strictly-typed | Mandatory | Recommended |
| Output channel allow-list | Explicit per-channel allow-list; writes to any non-listed channel denied | Per-channel allow-list; new channels require approval gate | Per-category allow-list (e.g., "customer-facing text" channels permitted broadly) | None required |
| Output sanitisation audit | Rendered output sampled and reviewed; sanitisation function pinned per surface | Sampled review quarterly | Annual review | None |
| Agent-to-agent passthrough | Prohibited; mediated schema required | Prohibited; mediated schema required | Allowed with schema; passthrough prohibited | Allowed |

Three implementation notes.

First, **constrained output is not content moderation.** Content moderation (toxicity filters, PII filters) is a different concern handled in the model-governance surface (see `agentic-safety-engineer` for frontier-model model-level controls). Constrained output is about preventing the agent's output from being *interpreted as instructions* by a downstream system — command injection, in effect.

Second, **the MCP server-side schema is the enforcement site**. [mod-304](../mod-304-tool-use-and-mcp-governance) covers the MCP tool-call shape. The agent cannot be trusted to self-constrain; the schema is enforced at the server receiving the call.

Third, **tier-1 agents should not use free-text tool arguments**. The tool fence for a tier-1 agent should decompose any free-text argument into typed fields (recipient IBAN, amount, currency, reason-code) so that the schema can enforce them. Free-text arguments defeat schema enforcement.

## Pillar 2 — per-session capability caps

The default: **the agent's capability surface in a given session is bounded independently of its maximum capability**. The fence is the agent's *maximum* capability; the per-session cap is the *active* capability. The distinction matters because many threats scale with activity-in-session, not with configuration-at-rest.

The engineering primitives:

- **Tool-call count caps.** A tier-1 agent may be fenced for 5 tools, but is limited to N tool calls per session; crossing N triggers a deadman or forces an approval.
- **Cost caps.** Per-session spend caps across inference, tool-call, and data-egress costs. The agent cannot run away.
- **Reachable-host caps.** Even within an allowed fence, per-session caps on the *hosts* the agent's tool calls may reach. A support agent that always reaches zendesk.com and never reaches elsewhere does not need an open-internet reach budget.
- **Data-class caps.** Per-session caps on the volume of data reached from a given classification tier. An agent that reads one customer record per session is a different threat from one that reads thousands.
- **Autonomy-depth caps.** Caps on the number of consecutive tool calls between oversight checkpoints (this is the autonomy sub-dimension from [chapter 2](02-four-axis-classification-scheme.md) expressed as a runtime cap).

Each cap has two parameters: a *soft* limit (log, warn, continue) and a *hard* limit (block, trigger deadman). The two are independent; tier-1 agents have tight hard limits and a near-equivalent soft limit for alerting.

### The tier-by-tier defaults

| Cap | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|---|---|---|---|---|
| Tool-call count per session (soft / hard) | 20 / 50 | 50 / 200 | 200 / 1000 | No session cap, daily budget only |
| Cost per session (EUR) | 5 / 20 | 20 / 100 | 100 / 500 | 500 / unlimited-with-alert |
| Reachable hosts per session | Explicit allow-list only | Explicit allow-list only | Allow-list by category | Open |
| Data-class volume cap | Per-record read cap on D1 data | Aggregate cap on D2 data | Monitored only | None |
| Autonomy depth before HITL checkpoint | 1–3 | 3–5 | 5–10 | No depth cap |

<!-- needs-research: the specific cap values are enterprise-generic; organisations should calibrate against observed traffic patterns and incident cost. The *existence* and *shape* of the caps are the tier defaults; the numbers are tunable. -->

The caps are runtime-enforced by the policy layer (tool-call count, host, data-class) and by the agent runtime (autonomy depth). The deadman triggers from [mod-306 chapter 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md) fire when a hard cap is crossed.

A subtle point: **the caps are per-session, not per-agent-per-day**. A per-day cap smooths over the single-session runaway that is the primary threat; a per-session cap catches the single session where something went wrong. Both caps can be in force simultaneously; the per-session cap is the tier default here.

## Pillar 3 — boundary enforcement

The default: **trust boundaries between the agent, its tools, its data sources, and its output surfaces are explicit, cryptographically enforced where possible, and never traversed implicitly**. The agent's reasoning is an *internal* trust zone; it does not have authority to cross boundaries on its own say-so.

The engineering primitives:

- **Explicit trust-zone catalogue.** The agent's deployment is modelled as a graph of trust zones — the agent core, each MCP server, each data source, each output surface. Each zone has a declared trust level; crossings are mediated.
- **Sender-constrained tokens between zones.** The agent-to-MCP-server call uses DPoP or mTLS; the agent cannot delegate credentials by passing them in a tool argument. The governance here is the [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) identity substrate; the pillar's contribution is requiring it at specific tiers.
- **Signed intent at boundary crossings.** When a boundary crossing has governance implications (the agent reads from a higher-trust zone into its context), the crossing is logged with an "intent" field — what the agent was attempting, what it was shown — so the receipt stream reflects the crossing.
- **No reasoning-time boundary decisions.** The agent cannot decide at reasoning time to escalate scope, cross a trust zone, or add a data source. Those decisions are configured out-of-band (via the fence, the retrieval source list, the policy layer) and bound to the agent's attribution context.

### The tier-by-tier defaults

| Boundary control | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|---|---|---|---|---|
| Trust-zone catalogue maintained | Mandatory, versioned, signed | Mandatory, versioned | Recommended | Not required |
| Sender-constrained tokens between agent and tool | Mandatory (DPoP + mTLS) | Mandatory (DPoP) | Recommended | Optional |
| Signed intent on cross-zone reads | Mandatory, in receipt | Mandatory, in receipt | Captured in standard receipt | Not required |
| Reasoning-time scope escalation | Prohibited; any attempt is a deadman trigger | Prohibited; any attempt is an alert | Discouraged; alert | Not required |
| Retrieval-source allow-list | Explicit, cryptographically-identified sources | Explicit, named sources | Named sources | Open |

Two patterns to internalise.

First, **the pillar restates and binds patterns from earlier modules**. [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) specifies DPoP / mTLS; the pillar binds it to specific tiers. [mod-304](../mod-304-tool-use-and-mcp-governance) specifies tool-registry pinning; the pillar binds it to specific tiers. The chapter is where the organisation commits to *which agents must use what*.

Second, **reasoning-time scope escalation is the subtle one**. An agent that, mid-reasoning, decides it needs an additional retrieval source or an additional tool and attempts to invoke it is, by definition, exceeding its configured fence. The trust-boundary posture requires that this attempt is denied at the policy layer *and* flagged — in tier-1 it is a deadman trigger, not merely a denial.

## Cross-pillar interactions

The three pillars are not independent in runtime. Three interactions to call out explicitly.

- **Constrained output enables per-session caps.** If an agent's output were free-form and could trigger arbitrary downstream actions, a session-scoped tool-call cap would not protect against downstream amplification. Schema-bounded outputs are what makes per-session caps meaningful.
- **Per-session caps enforce boundary enforcement.** A session that crosses a hard cap on reachable hosts is, by that fact, attempting a trust-boundary traversal. The cap-crossing event is the same event as the boundary-traversal attempt.
- **Boundary enforcement grounds constrained output.** If the output's downstream consumer has an unclear trust relationship to the agent, "constrain the output" is ambiguous. The trust-zone catalogue is what names the consumers whose constraints matter.

A useful mental model: constrained output is the "no injection" discipline, per-session caps are the "no runaway" discipline, boundary enforcement is the "no scope creep" discipline. All three fail together on the same incident class; all three succeed together on the same robust deployment.

## The SAIF compliance claim

An organisation claiming SAIF-aligned agent security against an auditor can point at:

- The tier-based profile from [chapter 5](05-tier-based-control-profile.md) with the three SAIF-pillar sections populated by this chapter.
- The MCP server-side schema enforcement from [mod-304](../mod-304-tool-use-and-mcp-governance).
- The DPoP / mTLS identity substrate from [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents).
- The deadman triggers wired to the hard caps from [mod-306 chapter 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md).
- The receipt stream from [mod-308](../mod-308-audit-attribution-and-action-receipts) carrying the boundary-crossing and cap-crossing events.

The claim is: SAIF's agent-security guidance is realised in enterprise defaults through the tier-based profile. The claim is reproducible: a second organisation adopting this profile on this substrate reaches the same posture.

## Anti-patterns

- **"SAIF is a guideline; we'll follow the spirit."** Guidelines without operational defaults drift. The tier-based profile in this chapter *is* the operational default; the organisation commits to it or it does not.
- **Content moderation framed as constrained output.** The two are different. Content moderation prevents toxic output reaching a human reader; constrained output prevents the agent's output being interpreted as commands by a downstream system. An organisation that confuses them typically has the first and lacks the second.
- **Per-day caps only, no per-session caps.** Per-day caps smooth over single-session runaways. The per-session cap is the one that catches the incident; the per-day cap is background accounting.
- **Reasoning-time scope negotiation.** Agents that "notice" they need a tool and try to fetch it are exceeding their fence; this must be a hard denial with alerting, not a soft nudge.
- **Omitting the trust-zone catalogue.** Without an enumerated catalogue, the organisation cannot say which boundaries it enforces; boundary enforcement becomes informal.

## What this chapter does NOT cover

- **The specific MCP server-side validation implementation** — [mod-304](../mod-304-tool-use-and-mcp-governance).
- **The specific DPoP / mTLS wiring** — [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents).
- **The specific deadman-trigger wiring for cap-crossings** — [mod-306 chapter 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md).
- **The audit-receipt schema for boundary crossings** — [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **The tier-change gate and risk-register handoff** — [chapter 7](07-tier-change-gates-and-risk-register-handoff.md).

## Summary

- SAIF's three agent-specific pillars — constrained output, per-session capability caps, boundary enforcement — compose directly with this module's tier-based profile.
- Constrained output is the "no injection" discipline: tool arguments schema-validated, output channels allow-listed, agent-to-agent passthrough mediated.
- Per-session capability caps are the "no runaway" discipline: tool-call count, cost, reachable hosts, data-class volume, autonomy depth — each capped per session, with soft and hard limits.
- Boundary enforcement is the "no scope creep" discipline: explicit trust-zone catalogue, sender-constrained tokens between zones, signed intent at boundary crossings, no reasoning-time scope escalation.
- The three pillars are tier-defaulted: tier-1 is strict on all three; tier-4 relaxes most defaults deliberately.
- The pillars restate and bind controls specified in [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents), [mod-304](../mod-304-tool-use-and-mcp-governance), [mod-306](../mod-306-human-in-the-loop-and-delegation), and [mod-308](../mod-308-audit-attribution-and-action-receipts); this chapter is where they become commitments per tier.

Continue to [chapter 7](07-tier-change-gates-and-risk-register-handoff.md) for the tier-change gate that enforces re-classification and the handoff to the `ai-risk-engineer`'s risk register.
