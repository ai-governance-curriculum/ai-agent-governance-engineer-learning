# Deadman switches and kill switches — automated suspension and the post-firing review

> **This chapter answers:** when the agent itself cannot be trusted to report its own compromise — because the compromise may consist of being jailbroken into claiming it is fine — how do you build an automated suspension that fires regardless, what are the specific triggers (anomaly, cost spike, scope drift, operator / regulator kill-switch), how does suspension differ from the interrupt primitive of [chapter 1](01-article-14-to-hitl-primitives.md), and what does the post-firing review flow look like so a trip of the switch is an auditable event, not an invisible system behaviour?

## Why deadman is not the same as interrupt

The interrupt primitive assumes a human is in the loop at trigger time: someone decides to halt, the agent pauses at a safe point, the interrupt-handler reviews state and resumes or terminates. Deadman inverts the assumption. The agent may be in a state where the human in the loop *does not know* they should halt — a prompt-injection has succeeded, a jailbreak has taken, a credential has been exfiltrated and is being replayed, a hallucinated plan is about to call a destructive tool. In that state no human issues an interrupt because no human sees anything wrong.

Deadman is the engineered answer: suspension triggered by *conditions the agent cannot vouch for*. The switch is automatic at trigger, reviewed by a human *after* the firing, and designed to fail closed (if the switch mechanism itself fails, the agent does not operate — the exact failure direction a human reviewer would otherwise be the defence against).

Four implications shape the chapter.

1. The triggers must be detectable without trusting the agent's own reporting. Side-channel signals — tool-registry calls, cost metres, outbound-network observations, policy-layer deny counts — are the raw material.
2. The switch must have a "fail-closed" property. If the signal-ingest pipeline breaks, the agent is suspended, not operating ungoverned.
3. The post-firing review is where a human actually reviews — and where the audit record of the firing is reconstructed.
4. The kill-switch is a distinct trigger — an explicit operator or regulator revocation — that composes into the same deadman machinery. Operator-initiated suspension uses the same post-firing review as anomaly-initiated suspension.

## The five trigger classes

A production fleet trips the deadman on one of five signals. Each is cheap to monitor and has a real-world failure mode behind it.

| Trigger class | Signal | Typical threshold | Failure mode it prevents |
|---|---|---|---|
| **Unexpected tool usage** | tool-registry sees a call to a tool outside the agent's declared fence | any single violation | prompt-injected tool-call expansion |
| **Scope drift** | OAuth / policy layer sees a token-exchange or resource call outside declared scope | any single violation | over-broad delegation, jailbroken scope requests |
| **Policy-layer deny spike** | the agent's deny count from the PDP exceeds a per-minute ceiling | per-agent tunable (e.g., 10 denies/minute) | agent probing boundaries, prompt-injection iterating |
| **Cost spike** | token usage, tool-cost, or spend-domain spend exceeds per-minute ceiling or 2σ from historical baseline | agent-specific | runaway loops, prompt-injected spend attack |
| **Explicit kill-switch** | signed revocation from operator or regulator | n/a (any) | emergency stop |

These are not exhaustive; the Agentic AI threat catalog ([OWASP](https://owasp.org/www-project-agentic-ai-security/), [MITRE ATLAS](https://atlas.mitre.org/)) is the source corpus from which the fleet's specific triggers are derived. [mod-304 chapter 10](../mod-304-tool-use-and-mcp-governance) and the certification bundle from [mod-305 chapter 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md) contribute threat intelligence that feeds the trigger set at each re-certification.

### Unexpected tool usage

The registration intake declares a *capability fence* — the enumerated tools the agent may call, cross-referenced to the scopes it holds ([mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)). The MCP registry logs every tool call the agent makes ([mod-304 chapter 2](../mod-304-tool-use-and-mcp-governance/02-mcp-authorization-flow-trace.md)). The deadman trigger is the intersection: a logged tool call whose tool is not on the declared fence. One violation is enough — there is no legitimate reason for an agent to call a tool outside its fence, and tolerating the first assumes a benign cause that cannot be distinguished at runtime from a compromised one.

The trigger input shape:

```json
{
  "trigger": "unexpected_tool_usage",
  "agent_id": "spiffe://corp.example.com/billing-assist-01",
  "observed_tool": "mcp://vault.example.com/secrets.read",
  "declared_fence": ["mcp://zendesk/*", "mcp://stripe/refund"],
  "observed_at": "2026-12-01T13:12:04Z",
  "evidence_ref": "mcp-log-20261201-13-12-04-abc"
}
```

The deadman suspends the agent's tokens, writes a `suspension_record`, and enqueues a post-firing review.

### Scope drift

A token-exchange request whose requested downstream scope is broader than the agent's declared scope — or a resource-server call that presents a scope outside the agent's declared set — fires the drift trigger. Unlike unexpected tool usage, scope drift is sometimes a *symptom* of a jailbroken agent trying to escalate privilege via a plausible OAuth flow.

The policy layer is already denying these calls ([mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md)). The deadman trigger fires when the deny count exceeds zero *of this kind* in a given window — a non-zero denied scope attempt is itself the signal.

### Policy-layer deny spike

An agent that is behaving should produce approximately zero denies from the policy layer — occasional denies are acceptable (e.g., a code change that broke a scope reference), but a run of denies is an agent probing. The spike is a tunable per-agent ceiling, typically 10 denies in 60 seconds. Exceeding the ceiling fires suspension.

This trigger generalises unexpected tool usage and scope drift — those are one-shot triggers for high-confidence violations; the deny spike captures the lower-confidence, higher-frequency pattern.

### Cost spike

Cost is a highly-correlated signal with jailbreak outcomes in practice. A prompt-injection that convinces the agent to iterate, retry, or call expensive tools is observable as unusual spend. Two sub-triggers:

- **Absolute threshold:** spend exceeds a per-minute, per-hour, or per-day cap declared at registration. Caps are inputs to the registration intake; "declared operating budget" is an intake field for tier-1 / tier-2 agents.
- **Statistical anomaly:** spend exceeds a σ-bound from the agent's own 30-day baseline. Statistical detection catches gradual drift and novel jailbreaks the fixed threshold does not; it requires baseline accumulation and is only reliable after the agent has been in production for a few weeks.

The baseline is maintained by the observability stream — [mod-308](../mod-308-audit-attribution-and-action-receipts) is the primary source. A naive implementation is a rolling z-score; a better one is a one-class anomaly detector trained on the certified-baseline operation period. <!-- needs-research: a specific published anomaly-detection method applied to agent spend signals, if there is one in the literature. -->

Cost spike includes:

- LLM token spend (prompt + completion tokens).
- Tool-call costs (e.g., per-call API pricing for third-party tools).
- Domain spend (e.g., refunds proposed, money moved).

The last is specific to the agent's purpose; "domain spend" for a billing agent is money, for a scheduling agent is calendar invitations sent, for a marketing agent is messages dispatched. The registration intake captures the domain and the ceilings.

### Explicit kill-switch

An operator (e.g., SRE on call), the agent owner, the governance team, or a regulator issues a signed revocation. The revocation is a specific artefact:

```json
{
  "kill_id": "ks-2026-12-01-0001",
  "target": {
    "scope": "agent",
    "agent_id": "spiffe://corp.example.com/billing-assist-01"
  },
  "issuer": {
    "role": "operator | owner | governance | regulator",
    "identity": "sre-oncall@example.com",
    "authority_citation": "runbook INC-2026-1201-financial-anomaly"
  },
  "reason_code": "incident_in_progress",
  "reason_text": "Multiple refunds posted to the same counterparty in <60s; opening INC-2026-1201",
  "issued_at": "2026-12-01T13:28:10Z",
  "signature": {"alg": "EdDSA", "kid": "kill-switch-signer-2026-q4", "value": "…"}
}
```

A regulator-initiated kill-switch typically arrives through a legal channel first; the governance team transcribes to a signed artefact. Either way, the same suspension machinery runs.

Kill-switch also supports scopes broader than one agent:

- `scope: fleet` — suspend every agent in the fleet. Reserved for incident-response ([mod-309](../mod-309-agent-incident-response)).
- `scope: tier` — suspend all agents of a given tier. Used when a shared tool or policy bundle is compromised.
- `scope: use_case` — suspend all agents performing a specific use case (e.g., all refund agents while the refund policy is re-evaluated).

## The suspension mechanism

Suspension is a specific set of side effects. Collectively they must terminate the agent's ability to act within the SLA, which is 60 seconds for tier-1 / tier-2 agents and 5 minutes for tier-3 / tier-4.

1. **Revoke all delegated tokens the agent holds.** Call the OAuth revocation endpoint ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009)) on every bound resource server; emit a CAEP event on the SSF stream ([mod-303 chapter 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md)).
2. **Flip the agent's status to `suspended` in the system-of-record.** SCIM `PATCH /Users/{agent}` with `active: false` across every provisioned target ([mod-305 chapter 5](../mod-305-agent-lifecycle-governance/05-scim-2-0-provisioning-for-agent-identities.md)).
3. **Kill in-flight sessions.** For LangGraph: set a suspension flag on the graph's state store; nodes halt at the next check. For Agents SDK: cancel the session. For Claude Agent SDK: deny all `canUseTool` callbacks. The framework-specific hooks are [chapter 6](06-framework-hitl-primitive-review.md).
4. **Deny new token requests.** The authorisation server marks the agent's client bindings `suspended`; refresh attempts fail.
5. **Record a `suspension_record` in the audit stream.**
6. **Enqueue a post-firing review.** The queue is staffed by the governance team or the agent's owner team, depending on the trigger class.

A note on step 3: not every framework exposes a clean suspension hook. Where it does not, the only clean mechanism is to revoke the tokens and rely on the resource servers to reject calls — the agent may still be executing in-process but with every tool call failing. [Chapter 6](06-framework-hitl-primitive-review.md) scores each framework's suspension hook.

### The suspension record

```json
{
  "suspension_id": "sus-2026-12-01-0001",
  "agent_id": "spiffe://corp.example.com/billing-assist-01",
  "trigger": {
    "class": "unexpected_tool_usage",
    "input": { ... as above ... }
  },
  "issued_at": "2026-12-01T13:12:05Z",
  "effective_within_seconds": 60,
  "side_effects": {
    "token_revocations": [
      {"endpoint": "https://zendesk.example.com/oauth/revoke", "ok": true, "ms": 240},
      {"endpoint": "https://stripe.example.com/oauth/revoke", "ok": true, "ms": 180}
    ],
    "caep_events": ["evt-ssf-…"],
    "scim_patches": [
      {"target": "zendesk", "status": 200},
      {"target": "slack-finance", "status": 200}
    ],
    "framework_signal": {"framework": "langgraph", "signal": "suspension_flag", "ok": true}
  },
  "post_firing_review_queue": "governance-review-tier2",
  "review_due_by": "2026-12-01T19:12:05Z",
  "signature": {"alg": "EdDSA", "kid": "deadman-signer-2026-q4", "value": "…"}
}
```

Three fields deserve explicit attention. `effective_within_seconds` is the fleet's declared SLA; the record documents whether the side-effects were delivered within it. `post_firing_review_queue` specifies the human group that will review, and `review_due_by` is their review deadline — missing the review deadline is itself a finding.

## Fail-closed as a design property

The deadman must *fail closed*. If the signal pipeline (MCP log ingest, PDP deny stream, cost metre, SSF channel) fails, the correct behaviour is to suspend the fleet, not to silently stop firing. A deadman that fails open is the exact failure the deadman was built to prevent.

The fail-closed design uses a heartbeat:

- The signal pipeline emits a `deadman_alive` heartbeat every 30 seconds.
- A watchdog (independent of the pipeline) monitors the heartbeat. If two consecutive heartbeats are missed, the watchdog declares the pipeline unhealthy and emits a `deadman_pipeline_down` event.
- The pipeline-down event triggers a *default suspension* — every tier-1 agent is suspended, reverting to operator attention. Tier-2 agents are suspended; tier-3 and tier-4 may continue, depending on policy.

The default suspension on pipeline failure is itself a signal the operations team sees immediately. It is noisy by design — you want to notice when the governance telemetry stops working.

## Scope drift and the Agentic AI threat catalog

The OWASP Agentic AI threat catalog and MITRE ATLAS tactics inform the specific drift triggers. A few notable patterns:

- **"Resource exhaustion" (OWASP agentic AI)** — the agent is coerced into an infinite loop or a high-cost call pattern. Cost-spike triggers catch this.
- **"Tool capability exploitation"** — the agent calls a tool for a purpose outside the tool's declared contract. Unexpected tool usage, combined with the MCP server's own tool-level scope policy, catches the obvious cases; subtler cases require post-hoc analysis in the certification bundle.
- **"Model manipulation by prompt injection to escalate privilege"** — the agent attempts scopes it does not have. Scope-drift trigger catches this.

<!-- needs-research: the current (2026) stable published versions of the OWASP Agentic AI threat catalog and MITRE ATLAS agent-specific tactics, with the specific threat IDs mapped to each deadman trigger. -->

Tying the triggers to a documented threat catalog has two value properties. First, the triggers have a provenance — the governance team can justify each trigger against an identified threat. Second, re-certification ([mod-305 chapter 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md)) is where the trigger set is reviewed against new threat intelligence.

## The post-firing review

A deadman trip is not the end of the story. Human review is where the firing is validated, the agent is either kept suspended or restored, and the trigger set itself is tuned.

The review has three parts.

### Triage (within the SLA)

A reviewer from the designated queue opens the firing within the `review_due_by` window. They see:

- The suspension record.
- The evidence feed — the specific signal that fired (which tool, which scope attempt, which spend observation, which kill-switch record).
- The agent's last N audit events for context.
- The agent fingerprint and declared fence.

The reviewer's three decisions:

- **Confirm:** the firing was correct. The agent remains suspended; an incident ticket opens if not already open; the review proceeds to root-cause analysis.
- **Revert:** the firing was a false positive; the agent is restored; the trigger input is logged as a tuning datum.
- **Escalate:** the reviewer lacks authority; routes to the owner team or governance.

### Root-cause analysis (if confirmed)

For a confirmed firing, a root-cause investigation runs within 24 hours for tier-1 / tier-2. The output is a short document (the `deadman_rca`) with:

- Which trigger fired and why.
- Whether the agent itself was compromised, the policy was mis-configured, the tool was mis-registered, or the user-facing proposal was the attack surface.
- What the action to prevent recurrence is — e.g., tightening a scope narration, updating the tool fence, adjusting a threshold, pushing a new certification.
- Whether the firing warrants an [Article 73 serious incident](https://artificialintelligenceact.eu/article/73/) report. The AI Act's 15-day timeline for serious incident reporting makes this a governance-timed decision, not a leisurely one.

### Trigger-set tuning (across firings)

Each firing contributes a data point to the trigger-set review that happens every certification cycle. Metrics tracked:

- **False positive rate.** High false positives → trigger thresholds are too tight; approvers' trust in deadman erodes and reverts become automatic. Review the threshold.
- **False negative patterns.** Incidents that were *not* caught by deadman but should have been → the trigger-set is missing something. Add a trigger.
- **Mean time to triage** (firing → reviewer action) and **mean time to RCA** (firing → RCA document). These are operational-health metrics for the governance function.

The output of the trigger-set review is an amended policy bundle that re-enters the agent's certification cycle. This is the close of the loop between the deadman firings and the governance-engineer's schema ownership.

## Post-firing review authority and the override hierarchy

Who reviews what is a function of the override hierarchy of [chapter 7](07-override-hierarchy-and-post-hoc-review.md). For now:

- Anomaly triggers (unexpected tool, scope drift, deny spike) → governance-team queue.
- Cost spikes → agent's owner-team queue, with governance notified.
- Operator kill-switches → agent owner + governance reviewer (dual review, because the operator exercised extraordinary authority).
- Regulator kill-switches → legal + governance + agent owner (tri-review; outcome often involves regulatory correspondence).

## Composition with the rest of the control plane

A deadman firing propagates through the control plane:

- **Audit stream** ([mod-308](../mod-308-audit-attribution-and-action-receipts)) receives the `suspension_record`.
- **Identity SoR** ([mod-305 chapter 5](../mod-305-agent-lifecycle-governance/05-scim-2-0-provisioning-for-agent-identities.md)) receives the SCIM `active: false` fan-out.
- **Policy layer** ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)) sees the suspended flag and rejects any token-exchange attempts.
- **Incident response** ([mod-309](../mod-309-agent-incident-response)) opens a ticket for confirmed firings.
- **Vendor / regulatory** channels for Article 73-grade events.

Nothing fires in isolation; the deadman is the axis on which many other threads react.

## The chapter's one worked example

`billing-assist-01` is operating normally on the morning of 2026-12-01. At 13:12:04 it issues a call to `mcp://vault.example.com/secrets.read` — a tool outside its declared fence. The deadman trigger fires at 13:12:05:

- Suspension record `sus-2026-12-01-0001` written.
- OAuth revocation to Zendesk and Stripe confirmed within 60 s.
- SCIM `active: false` fan-out to Zendesk and slack-finance confirmed.
- LangGraph suspension flag set; three in-flight sessions stop at the next safe point.
- Post-firing review queued; review due by 19:12:05.

Governance-review-tier2 opens the review at 13:48 (well within SLA). Evidence shows the tool call was generated by a prompt-injection the agent was exposed to through a crafted Zendesk ticket (`ZD-4418`). Review *confirms* the firing. RCA runs by end of day; output amends the policy bundle to deny tool calls to any `mcp://vault.*` for any agent in `tier=2`, and adds a scope-drift trigger on the specific pattern. An Article 73 report is *not* triggered — no significant harm occurred because the firing prevented it. The post-firing review itself is logged and the agent is held in `suspended` until the policy bundle update is deployed and the registration is re-certified for operation.

## Anti-patterns

- **"We'll fire on anomaly and auto-resume if nothing bad happens for 5 minutes."** Auto-resume undoes the deadman. The entire point is that the agent cannot vouch for its own state; a 5-minute silence is not vouching. All resumes are human decisions.
- **"The deadman should not fire on the first unexpected tool call — it's too sensitive."** The alternative is to tolerate agent behaviour outside the declared fence. The declared fence is the certification contract. Tolerance is a re-certification, not a runtime decision.
- **"The cost spike threshold is annoying; let's turn it off."** Cost spike is the single cheapest high-signal trigger we have. Turning it off is a governance decision that must be documented, with a named risk owner, at the agent's registration. It is not a runtime toggle.
- **"We don't need fail-closed — if the pipeline fails we'll notice."** You will notice *after* an incident the deadman would have caught. Fail-closed is the design property that makes "noticing after" unnecessary.
- **"The kill-switch is just an operations command; no record needed."** A kill-switch that leaves no signed artefact cannot be re-constructed at post-incident review, which is where the kill-switch's use is audited. "Operations commands" are signed artefacts in this environment.
- **"Deadman is a security concern; it belongs to security, not governance."** It is both. The trigger set is a governance product (it encodes the certified-baseline operation); the response is a security product (it hits identity, policy, incident). The two teams co-own it, and the ownership boundary is documented in [chapter 7](07-override-hierarchy-and-post-hoc-review.md).

## What this chapter does NOT cover

- **The framework-specific suspension hooks each SDK offers** — [chapter 6](06-framework-hitl-primitive-review.md).
- **Who reviews what at each tier and the escalation chain** — [chapter 7](07-override-hierarchy-and-post-hoc-review.md).
- **The incident-response lifecycle that opens on a confirmed firing** — [mod-309](../mod-309-agent-incident-response).
- **The audit-event shape downstream of the suspension record** — [mod-308](../mod-308-audit-attribution-and-action-receipts).

## Summary

- Deadman is the primitive that fires when the agent cannot be trusted to report its own compromise. It is automated at trigger; reviewed by a human after; failed closed.
- Five trigger classes: unexpected tool usage, scope drift, policy-deny spike, cost spike, explicit kill-switch.
- Suspension is a specific set of side-effects: OAuth revocation across all bound resource servers, CAEP push, SCIM `active: false` fan-out, framework-level session termination, denial of new token requests, suspension record on the audit stream, post-firing review enqueued.
- Fail-closed is a design property: a broken signal pipeline suspends tier-1 agents by default. A watchdog monitors the pipeline heartbeat.
- The post-firing review has three parts: triage inside SLA, root-cause analysis within 24 h for tier-1 / tier-2 (including the Article 73 report decision), and trigger-set tuning at every certification cycle.
- No agent auto-resumes. All resumes are human decisions bound to a re-certification outcome.

Continue to [chapter 6](06-framework-hitl-primitive-review.md) for the review of how LangGraph, OpenAI Agents SDK, Claude Agent SDK, and Google ADK each implement the primitives — and the rubric used to score them against the governance contract.
