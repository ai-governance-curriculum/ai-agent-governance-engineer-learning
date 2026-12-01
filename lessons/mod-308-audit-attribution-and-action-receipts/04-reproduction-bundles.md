# Reproduction bundles — walking an agent decision from audit alone

> **This chapter answers:** when an incident reviewer picks up a single action receipt three months after the fact, what does the audit plane have to hand them so they can *walk the agent's decision* — the model it used, the prompt it saw, the tools it called, the policy that admitted it, the consent that authorised it — without requiring the agent, the model provider, or the original on-call engineer to still be reachable?

## Why reproducibility is a product property

The audit record from [chapter 2](02-action-receipt-schema.md) and the immutable store from [chapter 3](03-immutable-audit-logs.md) answer the attribution question. They do not, by themselves, answer the *reproduction* question. The incident reviewer's actual task is often:

- "Given this bad refund, show me what the agent *saw* at the moment it decided to refund."
- "Given this public post that shouldn't have shipped, show me the plan the agent produced and the policy decision that admitted it."
- "Given this unexpected tool call, show me the full tool-output chain that led the agent to it, and the model version that generated the plan."

Each of these is a *replayable decision*. The reviewer should be able to step through the decision, read the inputs, inspect the policy evaluation, and — if desired — re-run the model call with the same parameters to compare behaviour. That property is **reproducibility from audit alone**.

Reproducibility is not a bonus — it is the *concrete form* of the EU AI Act Article 72 post-market monitoring obligation and of GDPR Article 22's obligation to explain an automated decision. An audit log the reviewer cannot walk is not a compliance artefact; it is a cost centre.

This chapter defines the **reproduction bundle** — the set of artefacts the audit plane assembles on request so a reviewer can reproduce a specific action.

## What goes into a reproduction bundle

A reproduction bundle for one action receipt contains the following artefacts. Every one is addressable from the receipt by `receipt_id` and the audit chain.

### 1. The action receipt itself

The signed receipt from [chapter 2](02-action-receipt-schema.md), with the full eight blocks. Reproduction starts here; everything else is addressable from this record.

### 2. The chain segment proving the receipt's integrity

A slice of the hash chain from [chapter 3](03-immutable-audit-logs.md) covering the receipt and the surrounding records, plus the **witness** attestation whose signed chain-head either contains or post-dates the receipt. Without this, the reviewer cannot prove the receipt is as it was when emitted — and a signed-but-mutable receipt is of limited evidentiary value.

### 3. The policy bundle, by hash

The policy bundle version named in `policy_decision.bundle_ref` and pinned by `policy_decision.bundle_hash`. The bundle is retrieved from the content-addressed policy-bundle store (owned jointly with [mod-303](../mod-303-authorization-and-policy-as-code-for-agents)). The bundle hash is the proof: the bundle the reviewer retrieves is byte-identical to the bundle the PDP evaluated.

Replay step: run the policy engine (OPA, Cedar, Verified Permissions) against the recorded `policy.input_hash` input and verify the resulting decision matches `policy_decision.outcome`. If it doesn't, either the receipt is tampered (and the chain will show the tamper) or the engine is non-deterministic in a way the governance engineer must fix.

### 4. The system prompt, verbatim

The agent-turn's system prompt is content-addressable. Either:

- **Inline**: the system prompt for the specific agent-version-and-build is kept in the agent registry ([mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)) keyed by `agent.build`. The build hash pins the prompt.
- **Event-recorded**: for tier-1 and tier-2 agents, the `gen_ai.system.message` event on the completion span records the prompt verbatim; the reviewer retrieves it from the span store.

The two must match. A mismatch is an incident signal — the agent build claims one system prompt and the runtime emitted another. [Exercise-04](exercises/exercise-04-reproduction-bundle-drill.md) is where you cross-check these.

### 5. The model version, decoding parameters, and (optionally) the response

- **Model version**: `gen_ai.request.model` and `gen_ai.response.model` from the completion span. The two may differ when the provider auto-routes; both are pinned. For reproduction, the request.model is what to call.
- **Decoding parameters**: `gen_ai.request.temperature`, `gen_ai.request.top_p`, `gen_ai.request.max_tokens`, plus any provider-specific sampling parameters recorded as supplementary attributes.
- **Full user and assistant messages**: `gen_ai.user.message` and `gen_ai.assistant.message` events on the completion span — verbatim at tier-1/2, hash-only at lower tiers.
- **The response, if recorded**: on tier-1 the full assistant choice; for lower tiers a reproducible API call is sometimes substituted (see "Replay fidelity" below).

### 6. The tool-output chain

The ordered list in `tool_output_chain` on the receipt. The reviewer retrieves each referenced output from the content store by hash. A content-store miss is a retention event — the content aged out but the receipt survives (deliberately, [chapter 3](03-immutable-audit-logs.md)) — and the reviewer notes which steps are hash-only versus content-recoverable.

### 7. The consent receipt

The consent receipt from [mod-306 ch 2](../mod-306-human-in-the-loop-and-delegation/02-consent-capture-architecture.md), retrieved by `consent.receipt_id`. The reviewer confirms: the consent covered this action class at this time; the GDPR Article 22 opt-out status; the revocation status at `emitted_at`. A revocation that occurred *before* `emitted_at` and was not propagated is a control failure the bundle makes legible.

### 8. The approval receipt, if any

The approval receipt from [mod-306 ch 4](../mod-306-human-in-the-loop-and-delegation/04-approval-gates-for-high-blast-radius-actions.md), retrieved by `policy_decision.approval.receipt_id`. The reviewer inspects: which approvers, in which modality, with what cooldown, over what rendered narration. Scope-narration text is the key field — the reviewer wants to read what the approver read.

### 9. The agent build and its SBOM

- **The build**: identified by `agent.build` (content-addressed container digest or binary SHA). The reviewer retrieves the build from the content store or the registry.
- **The SBOM**: the Software Bill of Materials for this build, identified by `agent.build`. The reviewer confirms the SDK version (`agent.sdk`), the tool-client versions (relevant for [mod-304](../mod-304-tool-use-and-mcp-governance) governance checks), and any dependency flagged in a later security advisory.
- **The configuration**: the agent's configuration-at-the-time — fence, declared capabilities, deadman thresholds. The agent registry ([mod-305 ch 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md)) keyed by `(agent.id, agent.version, agent.deployment, emitted_at)`.

### 10. The surrounding spans

The session span, the agent-turn spans leading up to this action, and any policy-decision or approval-decision spans referenced from the receipt. The W3C `traceparent` from the span store makes retrieval straightforward if the hot index is available; otherwise the warm store's partitioned layout serves it.

## The bundle manifest

The bundle is delivered as a signed manifest plus the referenced artefacts. A sample manifest shape:

```yaml
bundle_id: bundle-01HAZC5N7QKR8X2M3Y4Z6B7D8E
bundle_version: aicg.reproduction_bundle/2026-12-01
reproduced_for_receipt_id: rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E
assembled_at: 2026-12-04T09:12:00Z
assembler: audit-plane-service@company.com

artefacts:
  receipt:
    path: artefacts/receipt.json
    hash: sha256:f4e8c0a2...
  chain_segment:
    path: artefacts/chain-segment.jsonl
    hash: sha256:7e3a2c5e...
    coverage:
      from_sequence: 10482940
      to_sequence:   10482970
      witness_ref:   witness/2026-12-01T12:00:00Z.witness.json
  policy_bundle:
    path: artefacts/policy-bundle-2026.12.1.tar.gz
    hash: sha256:7e3a2c5e9b1f3a5d7c9e1b3f5a7d9c1e3b5f7a9d1c3e5b7f9a1d3c5e7b9f1a3d
    engine: opa
    engine_version: 0.74.0
  system_prompt:
    path: artefacts/system-prompt.txt
    hash: sha256:4d2b7e4a...
    source: agent_registry (keyed by agent.build=sha256:1a8c3e5b...)
  completion_events:
    path: artefacts/completion-events.jsonl
    hash: sha256:9d2c6f8a...
    coverage: 3 completion spans across turns 1..3
  tool_output_chain:
    - step: 1
      path: artefacts/tool/toolu_01B4P2.jsonl
      hash: sha256:f2a4b6c8...
      content_recovery: full
    - step: 2
      path: artefacts/tool/toolu_01B4Q2.jsonl
      hash: sha256:a7f1b3e5...
      content_recovery: hash_only          # content aged out
  consent_receipt:
    path: artefacts/consent-receipt-cr-11K9MZ4Q7XJ8B2.json
    hash: sha256:3c5e7a9b...
  approval_receipt:
    path: artefacts/approval-receipt-ar-9c3d.json
    hash: sha256:f9a2c3d4...
  agent_build:
    path: artefacts/agent-build/billing-assist-01@2026.12.1.tar.gz
    hash: sha256:1a8c3e5b...
    sbom_path: artefacts/agent-build/sbom.spdx.json
  trace_spans:
    path: artefacts/trace-spans.jsonl
    hash: sha256:5d7e9c1b...

replay:
  policy_replay_outcome: allow_after_approval      # matches receipt.policy_decision.outcome
  policy_replay_verified_at: 2026-12-04T09:12:00Z
  model_replay_attempted: true
  model_replay_outcome: mismatched_sampling        # see "Replay fidelity" below
  model_replay_notes: >
    temperature=0.2 top_p=0.95 non-deterministic across calls; the plan diverges
    on the 3rd token but the tool-use request is semantically equivalent. Receipt's
    content hash does not match replay's content hash but the plan shape matches.

signature:
  alg: ES256
  kid: audit-chain-signing-2026-11
  value: MEUCIQDc...base64url...QE4=
```

The manifest is signed by the audit plane service with the same discipline as the chain-head witness ([chapter 3](03-immutable-audit-logs.md)). A signed manifest is itself an audit artefact — the assembly event lands as `aicg.reproduction_bundle.assembled` in the log.

## Replay fidelity — four degrees

Not every decision replays perfectly. The bundle names the fidelity it achieved:

| Degree | What replays | Caveats |
|---|---|---|
| **1. Identity replay** | Every signed record verifies, every content hash matches | The default — any bundle should reach this. Failure here is a tamper signal. |
| **2. Policy replay** | Re-running the engine on the recorded input yields the recorded decision | Deterministic engines (OPA, Cedar) always succeed here if the bundle is intact. |
| **3. Model-plan replay** | Re-calling the model with the recorded inputs produces a semantically equivalent plan | Non-determinism (temperature > 0, non-seedable providers) prevents byte-identity but can preserve tool-use intent. The bundle records what matched. |
| **4. Full outcome replay** | Re-running the full agent + tool chain produces the recorded outcome | Rarely possible — tools have state; a payment-transfer tool call cannot be "re-run" — but a sandbox-replay against a replay-mode tool can verify the shape. |

Degrees 1 and 2 are required. Degrees 3 and 4 are best-effort and the manifest records what was attempted.

### Why model-plan replay is hard

LLM calls are not byte-reproducible in general:

- **Temperature > 0** produces different outputs across calls.
- **Provider-side batching and sampling** introduce non-determinism even at temperature = 0.
- **Model deprecation** — the model version named in the receipt may no longer be callable six months later. Providers publish deprecation schedules; the bundle's agent build carries the SDK version so the migration path is traceable.

Governance posture for model-plan replay:

- **Record seeds** where the provider supports them. Anthropic, OpenAI, and Vertex AI differ in which parameters are seedable; the telemetry profile names what is recorded.
- **Record the full response** at tier-1 for high-consequence action classes. The response is the ground truth; byte-reproduction of the request is not required when the response is kept.
- **Record `gen_ai.response.id`** (provider-side request identifier) when available. Some providers retain request bodies for a bounded window and can be asked for a reproduction by ID.

### Why full outcome replay is usually impossible

A tool that writes to the real world cannot be replayed in production. The audit plane does not try — "we re-ran the refund" is not an acceptable incident-response step. Two alternatives:

- **Sandbox replay**: tools declared `replay_safe: true` in the tool registry ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance)) can be invoked in a sandbox against the recorded input; the sandbox returns the recorded output; the agent's reaction to the output is observed. This replays the agent's reasoning, not the tool's effect.
- **Static walk**: the reviewer walks the recorded decision without re-execution. The tool-output-chain has the recorded outputs; the model's recorded response shows the reasoning; the policy decision shows the admission. This is the default.

## Assembly on demand — when and by whom

Reproduction bundles are **assembled on demand**, not written per action. Assembling every action's bundle pre-emptively multiplies storage by a large factor for records most of which are never requested. The assembler runs when:

- An incident is opened against a session or receipt ([mod-309](../mod-309-agent-incident-response)).
- A regulator request names a specific action class or time window.
- A subject-access-request (GDPR Article 15 / 22) names an individual and a time window.
- A release-gate audit from [`ai-evaluation-engineer`](../../ai-evaluation-engineer-learning) samples a cohort of sessions for one release candidate.

Each request is itself audited. The assembly request records the requester, the scope (which receipt / session / range), the justification (incident ID, regulator ticket, SAR ID), and the delivered bundle manifest. A bundle delivered without a requesting record is a control gap — the audit plane refuses to assemble without a recorded request.

### Retention of assembled bundles

Assembled bundles inherit the retention of the records they reference *or* the retention of the request that produced them, whichever is longer. A bundle produced for an open incident is held for the incident's retention window ([mod-309](../mod-309-agent-incident-response)); a bundle for a SAR inherits the SAR's statutory retention.

### Egress control

A reproduction bundle leaving the audit plane is a sensitive egress event. The bundle may contain customer PII, system prompts, policy rules. Egress is controlled:

- **Channel**: delivery to a scoped reviewer-side object store with its own access controls.
- **Encryption**: the bundle is encrypted to the requester's public key (JOSE JWE or equivalent). The audit plane does not hold the decryption key.
- **Redaction**: by default, the bundle is unredacted. If the regulator request is scoped to a non-authorised reader (external auditor, regulator liaison not holding the full data category), a redaction pass is applied — PII stripped from content, consent receipts summarised, policy rules kept. The redaction itself is audited.

## The reviewer's walkthrough

Given a bundle, the reviewer's path:

1. **Verify identity.** `verify_chain_segment(bundle.chain_segment, bundle.witness)` passes. Every artefact hash matches the manifest. Signatures verify against the pinned public keys.
2. **Replay the policy.** Load `policy_bundle` into the engine; evaluate against `policy.input_hash`'s input; confirm the outcome matches `policy_decision.outcome`. If it does not — and the chain verifies — file an engine-determinism defect.
3. **Inspect the inputs.** Read the system prompt; walk the `tool_output_chain` outputs the agent saw before deciding; read the final planning completion.
4. **Inspect the authority.** The consent receipt covers this action class at this time; the GDPR opt-out is `false`; the approval receipt names two cross-modal approvers inside the cooldown; the delegation chain is present with a consumed `may_act` grant.
5. **Form the conclusion.** The action admitted was within scope / outside scope. The receipt records what happened; the bundle records *why*. The reviewer's write-up is itself an audit record.

[Exercise-04](exercises/exercise-04-reproduction-bundle-drill.md) is the drill — you are handed the receipt three months after the fact and asked to produce the full reproduction bundle, confirm the reviewer's walkthrough runs clean, and then — with the module author's permission — tamper the bundle in four specific ways and confirm the chain-verify catches every one.

## Anti-patterns

- **"We'll assemble the bundle manually when someone asks."** Manual assembly is slow and inconsistent; different engineers gather different things. The assembler is an audit-plane service with a fixed manifest shape; manual bundles have no single-point tamper-evidence.
- **"The bundle includes a database dump."** The bundle is a set of content-addressed artefacts, not a dump. A dump is not legible to a reviewer and has no hash discipline.
- **"We skip the agent build because it's large."** The agent build is the referent of `agent.build`. Without it, the SBOM, the configuration, and the system prompt are claims — not verifiable. Content-addressing keeps it tractable; dedupe across bundles that reference the same build.
- **"We record the model response but not the seed / stop sequences / provider-side request ID."** Record what the provider offers. Model-plan replay is best-effort; missing parameters make a best-effort attempt impossible, which is worse than a successful partial replay.
- **"We re-run the tool to reproduce."** No — tool execution is side-effectful. Static walk is the default; sandbox replay is the exception, only for `replay_safe` tools.
- **"The reproduction bundle is for the incident responder's eyes only."** The bundle may be the regulator's deliverable — Article 72 obligations include handing logs to authorities. Design the bundle as if an external reader will walk it, because sometimes they will.

## What this chapter does NOT cover

- **The JWT claim substrate the identity, scope, and delegation blocks derive from** — [chapter 5](05-jwt-act-may-act-claim-flow.md).
- **The query interfaces the reviewer and regulator use to *find* the receipts worth bundling** — [chapter 6](06-query-interfaces.md).
- **How the bundle feeds the incident-response runbook** — [chapter 7](07-peer-coordination-and-tier-incident-tie-in.md) and [mod-309](../mod-309-agent-incident-response).
- **How the evaluation engineer samples a cohort of sessions for release-gate audit** — out-of-scope for this module; see the [`ai-evaluation-engineer`](../../ai-evaluation-engineer-learning) peer track.

## Summary

- A reproduction bundle is the on-demand, signed, content-addressed assembly of the artefacts a reviewer needs to walk a specific agent action — receipt, chain segment, policy bundle, system prompt, model parameters, tool-output chain, consent receipt, approval receipt, agent build + SBOM, surrounding spans.
- Replay fidelity has four degrees. Identity replay (every signature, every hash) and policy replay (deterministic engine re-evaluation) are required. Model-plan and full-outcome replay are best-effort and the manifest records what was achieved.
- Bundles are assembled on demand, each assembly request is itself audited, delivery is egress-controlled and encryption-to-recipient, retention follows the longer of the request or the referenced records.
- The reviewer's walkthrough is identity → policy → inputs → authority → conclusion. Every step is addressable from the receipt; every artefact has a hash in the manifest.
- Exercise-04 walks the bundle end-to-end on the running example, including four tampering scenarios the chain-verify routine catches.

Continue to [chapter 5](05-jwt-act-may-act-claim-flow.md) for the JWT claim substrate that threads identity, delegation, and consent across every receipt and bundle in this module.
