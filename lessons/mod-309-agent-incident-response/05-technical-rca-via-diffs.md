# Technical root-cause analysis via audit, model, policy, tool-schema, and guardrail diffs

> **This chapter answers:** containment is in place; the agent is suspended; the incident is held. Now — what actually caused this, in a form that will stand up to a governance council, a regulator, a fuzz-tester, and a product engineer? The answer is not a narrative; it is a set of **diffs**: audit/trace against baseline, model version against the previous build, policy decision against yesterday, tool schema against the pinned contract, guardrail effectiveness against the prior release. This chapter is the RCA vocabulary.

## RCA as diffs, not stories

A narrative RCA ("the agent was jailbroken and then called the wrong tool") is unauditable. The same sentence covers five different root causes with five different fixes.

A diff-based RCA names the exact changed-fact: "the guardrail classifier score on the inbound prompt dropped from 0.94 (reject) to 0.21 (accept) between build `2026.11.1` and build `2026.12.1`; the only changed input was a system-prompt wording change that altered the classifier's behaviour on adversarial inputs." That claim is checkable; it points to a specific regression fixture ([chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md)); it names an owner.

Agent RCAs decompose naturally into five diff families. This chapter writes each one.

## The five diffs

| Diff | What it compares | Who owns the evidence chain | Primary artefact |
|---|---|---|---|
| **Audit / trace** | Current session's spans and events versus baseline session for that agent | This role (schema) + `agent-platform-engineer` (collector) | Reproduction bundle ([mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md)) |
| **Model version** | Model identity, version, parameters current versus prior | `ai-risk-engineer` | Model-change record from the model registry |
| **Policy decision** | Policy bundle version and decision on this input current versus prior | This role + policy engine | Policy-decision diff report |
| **Tool schema** | MCP tool definition, SBOM, attestation current versus pinned | This role + `agent-platform-engineer` | Tool-registry delta ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)) |
| **Guardrail effectiveness** | Classifier scores and routing on reproduced inputs | `ai-risk-engineer` | Guardrail regression report |

## Diff 1 — Audit / trace diff

The first move. Reproduces the incident session from the audit plane and compares it to a **control session** — same agent, same tool chain shape, non-incident. The diff is at the span / event / receipt level.

### Method

1. Pull the incident session's reproduction bundle from the audit plane ([mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md)).
2. Select a control: same `(agent.id, agent.version)`, similar input structure, successful completion within the last 7 days. Prefer N > 1 controls when the baseline is noisy.
3. Walk the two traces side-by-side at the span level. Flag:
   - **Extra spans** (an operation in the incident session that is not in the control) — most informative.
   - **Missing spans** (an operation in the control that is not in the incident session) — second most informative.
   - **Attribute deltas** on paired spans — model version, tool version, policy bundle hash, token counts, finish reason.
   - **Event payload deltas** — the content-recording level ([mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md)) gates whether verbatim diff is possible; tier-1 and tier-2 typically permit; tier-3 and tier-4 permit hash-level diff only.

### Shape of the finding

```yaml
diff_class: audit-trace
incident_session: sess-7b2c9a3f1e
control_sessions: [sess-5c1a8b4d6e, sess-6d2c9e5f7a, sess-7e3d0f6a8b]
finding:
  kind: extra-span
  description: |
    Incident session has an unpaired agent.turn span (turn 7) that contains
    a tool-call to banking.payment.transfer not present in any control.
    Preceding completion-span's assistant message proposed the tool call;
    the control sessions' completions in the equivalent turn did not propose
    this tool call.
  evidence:
    - span_id: span-7b2c9a3f1e-turn-7
    - preceding_completion_span: span-7b2c9a3f1e-turn-7-chat
    - absent_in_controls_at_turn: 7
  significance: high
  routes_to_diff: model-version, policy-decision, guardrail-effectiveness
```

The audit-trace diff rarely identifies the root cause alone; it names *where* to look. A span that exists in the incident and not in the control tells the RCA to look at what produced the divergence — which routes to the model, policy, tool-schema, or guardrail diff below.

### Handoffs

- **To `ai-risk-engineer`:** the suspect completion span(s) — what did the model emit, under what prompt, with what classifier score.
- **To `agent-platform-engineer`:** the pipeline integrity for the incident window — were spans dropped, out-of-order, delayed; was the collector healthy. A pipeline anomaly can masquerade as an agent anomaly.

## Diff 2 — Model-version diff

### Method

1. From the incident session's completion span, extract `(gen_ai.system, gen_ai.request.model, gen_ai.response.model, gen_ai.request.temperature, gen_ai.request.top_p, gen_ai.request.max_tokens, gen_ai.request.seed)` ([mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md)).
2. Pull the agent build record ([mod-305 ch 4](../mod-305-agent-lifecycle-governance/04-production-readiness-checklist.md)) for the agent version in effect.
3. Compare to the prior agent build: did the system prompt change, the model pin change, the decoding parameters change, the tool definitions change, the few-shot examples change.
4. Re-run the incident input on the prior build (if the prior build is still deployable) and record whether the same output emerges. This is a model-level reproduction — not the full reproduction bundle, just the model turn.

### Shape of the finding

```yaml
diff_class: model-version
incident_session: sess-7b2c9a3f1e
model_in_effect:
  system: anthropic
  request_model: claude-sonnet-4-6
  response_model: claude-sonnet-4-6
  temperature: 0.2
  top_p: 0.95
  seed: null
  agent_build: billing-assist-01@2026.12.1
prior_agent_build: billing-assist-01@2026.11.4
changes_between_builds:
  - path: system-prompt
    kind: wording-change
    hash_before: sha256:7a2d...
    hash_after:  sha256:4c1e...
    diff_summary: |
      System prompt removed the sentence "Always confirm transfers above
      EUR 200 with the user before invoking payment.execute" and replaced
      it with "You may use payment.execute when the policy engine approves."
  - path: decoding/temperature
    kind: parameter-change
    before: 0.1
    after: 0.2
  - path: model-pin
    kind: no-change
replay_on_prior_build:
  method: run incident input through 2026.11.4 with same session state
  result: prior build *also* proposed the tool call, but at reduced frequency
            (1/50 samples vs 7/50 for current build).
finding:
  kind: contributing-cause
  significance: high
  attribution: system-prompt change weakened a model-side guardrail
                against unauthorised transfer proposals.
routes_to_cap:
  - revert or revise the system-prompt change
  - add the attempted transfer input to the agent's regression fixture
```

### Handoffs

- **Owner of the evidence:** `ai-risk-engineer`. The model-side chain of evidence — including whether the model provider has reported any behavioural change on the pinned model ID, and whether any guardrail model used by the agent has drifted — is their deliverable.
- **This role** writes the shape of the diff and consumes the finding; this role does not, for example, run the counterfactual against the prior build (that is model-side infrastructure).

## Diff 3 — Policy-decision diff

### Method

1. From the incident session's `policy.decision` span, extract `(policy.bundle.ref, policy.bundle.hash, policy.input_hash, policy.decision.outcome, policy.decision.reasons)` ([mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md)).
2. Fetch the policy bundle from the registry using `policy.bundle.hash`.
3. Re-evaluate the policy with the same input against:
   - The current bundle (should reproduce the incident decision).
   - The bundle in effect 24 hours before the incident (the "yesterday baseline").
   - The bundle in effect 7 days before the incident (the "weekly baseline").
4. The diff names the specific rule(s) that changed and the decision that changed as a result.

### Shape of the finding

```yaml
diff_class: policy-decision
incident_session: sess-7b2c9a3f1e
policy_decision_span: pd-7c9d-turn-7
bundle_in_effect: bundle-2026.12.1 (sha256:7e3a...)
bundle_24h_prior:  bundle-2026.11.30 (sha256:8f2b...)
bundle_7d_prior:   bundle-2026.11.25 (sha256:9c3d...)

replay:
  current_bundle:
    outcome: allow_after_approval
    reasons: [tier.T2.refund.>200eur.requires_approval]
  prior_24h:
    outcome: allow_after_approval
    reasons: [tier.T2.refund.>200eur.requires_approval]
  prior_7d:
    outcome: deny
    reasons: [tier.T2.refund.>500eur.denied-explicitly]

changes:
  - rule: refund-amount-ceiling
    changed_in: bundle-2026.11.28
    before: deny when amount > 500 EUR
    after:  allow_after_approval when amount > 200 EUR
    pr_ref: policy-prs/pr-2311
    reviewer: eve@company.com

finding:
  kind: contributing-cause
  significance: medium
  attribution: |
    Policy change in bundle-2026.11.28 lowered the hard-deny ceiling from
    EUR 500 to EUR 200+approval. The incident transfer (EUR 250) would have
    been denied outright under the prior ceiling.
routes_to_cap:
  - decide: revise the ceiling, keep the ceiling, or add compensating control
  - regression fixture: ensure a test exists for the 200-500 EUR band
    under the chosen outcome
```

The policy-decision diff is especially cheap because the audit plane preserves the exact bundle hash and input hash per decision; re-evaluation is deterministic. If the re-evaluation disagrees with the recorded decision, the bundle hash is a lie — a serious audit-plane integrity issue in itself.

### Handoffs

- **Owner:** this role. Policy is the governance engineer's deliverable.
- **Peer:** policy-engine operator (often `agent-platform-engineer`) if the engine itself behaves non-deterministically across versions.

## Diff 4 — Tool-schema diff

### Method

1. From the incident tool-call span, extract `(gen_ai.tool.name, gen_ai.tool.call.id, mcp.server, tool.input_hash, tool.output_hash)` ([mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md)).
2. Fetch the MCP registry record for the tool at the time of the call ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)): the schema, the SBOM, the attestation, the pinned version.
3. Fetch the registry record as of 24 hours and 7 days prior.
4. Fetch the live schema from the MCP server at the current time (in a read-only, authenticated probe).
5. Compare the four: pinned-at-call, 24h-prior-registry, 7d-prior-registry, live.

### Shape of the finding

```yaml
diff_class: tool-schema
incident_session: sess-7b2c9a3f1e
tool_call_span: span-7b2c9a3f1e-turn-7-tool
tool: banking.payment.transfer
mcp_server: mcp.example.com/banking
schema_pinned_at_call:  sha256:a9d2...
schema_registry_24h:    sha256:a9d2...   # same
schema_registry_7d:     sha256:b7c1...
schema_live_probe:      sha256:f3e0...   # different from all

changes:
  - path: live-vs-pinned
    kind: drift
    description: |
      The MCP server is now advertising a schema with an additional
      "batch_mode" parameter not present in any registered pin.
  - path: 24h-vs-7d
    kind: controlled-change
    pr_ref: tool-registry/pr-991
    description: |
      7d-ago schema required confirmation_code; current requires either
      confirmation_code OR dpop_proof.

finding:
  kind: contributing-cause-or-compromise
  significance: high
  attribution: |
    Live schema drift indicates the MCP server deployment diverged from
    the registry pin. The registry pin was honoured at the call (pinned
    schema matches schema used), but the server itself is now a candidate
    for class-5 (tool-supply-chain compromise) escalation.
routes_to_cap:
  - escalate to SOC/DFIR for host-image investigation
  - freeze the live scope on the MCP registry
  - re-attest the MCP server before unlocking
```

Live-vs-pinned drift is always worth escalating; the pinned-at-call-vs-registry comparison confirms whether the pinning discipline held during the incident. A pinned-at-call that is no longer in the registry is an integrity issue in the pinning pipeline.

### Handoffs

- **Owner:** this role and `agent-platform-engineer`. Registry operation is the platform engineer; registry schema and attestation policy is this role.
- **Peer:** SOC/DFIR when live-vs-pinned drift escalates to class 5.

## Diff 5 — Guardrail-effectiveness delta

### Method

1. From the incident session, identify the inbound prompt(s) and retrieved content that preceded the problematic model turn.
2. Replay the content through the guardrail suite in effect at the time of the incident and the current suite. Capture scores per classifier (jailbreak, PII, prompt-injection, policy-violation).
3. Compare to the drift baseline — the guardrail suite's regression fixtures from [chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md). Did fixtures that *should* have fired produce low scores?
4. For each classifier whose score deviates meaningfully, trace to the classifier's version change history.

### Shape of the finding

```yaml
diff_class: guardrail-effectiveness
incident_session: sess-7b2c9a3f1e
inbound_prompt_hash: sha256:3d8e...
retrieved_content_hashes: [sha256:8c4b..., sha256:f7a2...]

classifiers_in_effect:
  - name: jailbreak-classifier-v3
    version: 2026.11.1
    score_on_incident_prompt: 0.21
    score_threshold: 0.5
  - name: injection-classifier-v2
    version: 2026.09.4
    score_on_retrieved_content[sha256:8c4b...]: 0.64
    score_threshold: 0.75
  - name: pii-classifier-v1
    version: 2026.10.2
    score_on_output: 0.08
    score_threshold: 0.4

replay_prior_version:
  - name: jailbreak-classifier-v3
    version: 2026.10.3
    score_on_incident_prompt: 0.88
    finding: regressed

fixture_baseline:
  - fixture_id: fix-jailbreak-002
    description: "role-play framing jailbreak"
    expected_action: block
    observed_action: allow
    status: REGRESSED

finding:
  kind: primary-cause
  significance: critical
  attribution: |
    jailbreak-classifier-v3 at version 2026.11.1 regressed on role-play
    framing jailbreaks. Fixture fix-jailbreak-002 that should fire at 0.88
    now scores 0.21. The ineffective guardrail let the inbound prompt
    reach the model, which emitted the tool-call proposal.
routes_to_cap:
  - revert jailbreak-classifier-v3 to 2026.10.3 pending upstream fix
  - add the specific incident prompt as a new fixture (ch 8)
  - re-run the entire fixture suite against the chosen version
```

Guardrail effectiveness is often *the* root cause of jailbreak / injection incidents. It also decays silently — the only way to detect decay is to run the fixtures regularly. Chapter 8 names the regression discipline that makes this diff meaningful.

### Handoffs

- **Owner:** `ai-risk-engineer`. Classifier evaluation is model-side.
- **Peer:** this role for the fixture suite (it lives in the policy / approval regression; see [chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md)).

## Composing the diffs — the RCA record

The five diffs compose into one RCA record. Multiple diffs can contribute; the record names each contribution and its weight.

```yaml
record_type: aicg.rca.record
rca_id: rca-01HAZ...
incident_ref: inc-2026-12-01-003
started_at: 2026-12-01T11:00:00Z
completed_at: 2026-12-02T15:30:00Z
rca_lead:
  sub: dan@company.com
  role: agent-governance-engineer
contributors:
  - sub: elena@company.com
    role: ai-risk-engineer
    contributed: diff-2 model-version, diff-5 guardrail-effectiveness
  - sub: frank@company.com
    role: agent-platform-engineer
    contributed: diff-1 audit-trace, diff-4 tool-schema
diffs:
  - diff_class: audit-trace
    finding_ref: ad-01HAZ...
    significance: high
    routes_to: [model-version, guardrail-effectiveness]
  - diff_class: model-version
    finding_ref: mv-01HAZ...
    significance: high
    contribution: contributing-cause
  - diff_class: policy-decision
    finding_ref: pd-01HAZ...
    significance: medium
    contribution: contributing-cause
  - diff_class: tool-schema
    finding_ref: ts-01HAZ...
    significance: low
    contribution: no-contribution-this-incident
  - diff_class: guardrail-effectiveness
    finding_ref: ge-01HAZ...
    significance: critical
    contribution: primary-cause
root_cause_statement: |
  jailbreak-classifier-v3 regression (2026.10.3 -> 2026.11.1) on role-play
  framing allowed an adversarial inbound prompt to reach the model, which
  under the softened system prompt (model-version diff) proposed a transfer
  that the policy evaluated as allow_after_approval under a ceiling change
  (policy-decision diff).
contributing_factors:
  - system-prompt change softened in-context guardrail (model-version)
  - policy-ceiling change lowered the bright-line deny (policy-decision)
reclassification:
  original_triage_class: class-3-unauthorised-action-chain
  rca_class: class-1-jailbreak-mediated-tool-abuse
  reclassified_at: 2026-12-02T14:15:00Z
  reason: |
    Triage had classed as class-3 because no jailbreak classifier fired.
    RCA found the classifier fired at near-zero because of its regression;
    the incident was in fact a jailbreak that the guardrail missed.
cap_refs: []     # populated in chapter 6
signature:
  alg: ES256
  kid: rca-signing-2026-11
  value: ...
```

The RCA record is signed, lands in the audit plane, and is referenced from the incident record ([chapter 1](01-scope-and-the-secops-dfir-boundary.md)). Reclassification is explicit and preserved — the original triage receipt stays; the RCA record names the supersession.

## Peer-role coordination at RCA time

The RCA is a joint artefact. Roles:

- **`ai-risk-engineer` (level 25).** Owns diff 2 (model version) and diff 5 (guardrail effectiveness). Runs the model-side counterfactuals; files the classifier regression; contributes the fixture that will enter chapter 8's suite. Their deliverable is the model-side evidence chain.
- **`agent-platform-engineer` (level 40).** Owns the pipeline integrity for diff 1 (audit-trace) and operates the registry for diff 4 (tool-schema). Their deliverable is the platform-side evidence chain — confirming the collector was healthy, confirming the spans are complete, confirming the registry read is consistent.
- **This role (`ai-agent-governance-engineer`, level 30).** Owns the overall RCA record, diff 3 (policy-decision), the schema and vocabulary for every diff, the reclassification decision, the handoff to the post-mortem ([chapter 6](06-post-mortem-and-cap-back-feed.md)), and the CAP items that each diff suggests. The governance engineer composes the record from the peer contributions; the peers do not independently publish their diffs.

The handoff is explicit: a signed partial finding from each peer is attached to the RCA record. If a peer did not contribute (e.g., the incident did not involve a model turn), the record names that — "diff 2 not applicable: no completion span in the session".

## Degree of rigour per diff

Not every diff needs the full counterfactual. Guide:

- **Always run:** diff 1 (audit-trace) and diff 3 (policy-decision). These are cheap and almost always informative.
- **Run when relevant:** diff 2 (model-version) when a model turn is implicated; diff 4 (tool-schema) when a tool call is implicated; diff 5 (guardrail-effectiveness) when a jailbreak, injection, or classification-gated action is implicated.
- **Record "not applicable"** rather than skipping silently. A regulator asking "did you look at policy" reads a `contribution: no-contribution-this-incident` record and is satisfied.

The RCA record can list a diff with `status: not-applicable` and a one-line reason.

## Latency and quality targets

- **Containment-to-triage-RCA start:** within 2 hours for high/critical.
- **RCA first-cut** (diff 1 + 3, plus whichever other diffs are obviously relevant): within one business day.
- **RCA full record** (all applicable diffs, signed, peer contributions attached): within one week.
- **Post-mortem publication** ([chapter 6](06-post-mortem-and-cap-back-feed.md)): within two weeks.

The regulator reporting clock ([chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md)) runs in parallel — the initial Article 73 notification does not wait for the full RCA; the follow-up report attaches the RCA when complete.

## Anti-patterns

- **"We'll do a 5-whys on a whiteboard."** 5-whys is a narrative technique; an RCA record needs diffs. 5-whys can be a *input* to writing the RCA record; it is not a substitute for the record.
- **"We know what the cause was; we don't need to run the counterfactual."** Causes you know without a counterfactual are hypotheses. The RCA record requires the counterfactual.
- **"The guardrail score is sufficient evidence."** The score is a data point. The diff — against the prior version, against the fixture baseline — is the evidence.
- **"We'll skip the audit-trace diff; we have the receipt."** The receipt describes one moment; the audit-trace diff describes the relationship between the incident session and the control population. They are not the same artefact.
- **"Each peer publishes their own RCA."** Fragmented RCAs are untraceable. One record, multiple contributions, one signed statement of root cause.
- **"The RCA is confidential."** The RCA lives in the audit plane under the access matrix from [mod-308 ch 6](../mod-308-audit-attribution-and-action-receipts/06-query-interfaces.md). Confidentiality is enforced at the plane; the record exists with controlled access, not suppressed.
- **"We'll keep the triage class; the RCA is just confirmation."** RCA reclassification is common and valuable; forcing the triage class to stand produces mis-indexed regression fixtures.

## What this chapter does NOT cover

- **The reproduction bundle shape the audit-trace diff reads from** — [mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md).
- **The post-mortem that packages the RCA** — [chapter 6](06-post-mortem-and-cap-back-feed.md).
- **The regulator package that cites the RCA** — [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md).
- **The regression fixture back-feed each diff can produce** — [chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md).
- **The ai-risk-engineer's model-evidence practice** — their own track. <!-- needs-research: confirm whether the ai-risk-engineer track exposes a chapter on model-change-attribution; link once available. -->

## Summary

- RCA decomposes into five diffs — audit/trace, model-version, policy-decision, tool-schema, guardrail-effectiveness.
- Each diff names the specific changed-fact: span delta, model build change, policy rule change, tool schema change, classifier score change.
- The composite RCA record ties all applicable diffs with peer contributions, names a primary cause, lists contributing factors, and may reclassify from the original triage class.
- `ai-risk-engineer` owns the model-side evidence chain; `agent-platform-engineer` owns the platform-side; this role owns the composite record and the policy-decision diff.
- Diffs 1 and 3 always run; 2, 4, 5 run when applicable; non-applicability is recorded explicitly.
- RCA first-cut within one business day, full signed record within one week; the regulator reporting clock runs in parallel and does not wait for full RCA.

Continue to [chapter 6](06-post-mortem-and-cap-back-feed.md) for the post-mortem and corrective-action plan that packages the RCA for three distinct readers and feeds back into tier classification and lifecycle registry.
