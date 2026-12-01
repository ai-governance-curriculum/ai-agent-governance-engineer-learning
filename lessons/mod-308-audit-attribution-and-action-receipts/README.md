# mod-308-audit-attribution-and-action-receipts: Audit, Attribution, and Agent Action Receipts

> **Estimated effort:** 12 hours

## What this module teaches

Every previous module in this track produced an artefact that answered one governance question: identity ([mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)), authorisation ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)), tool-fence ([mod-304](../mod-304-tool-use-and-mcp-governance)), intake ([mod-305](../mod-305-agent-lifecycle-governance)), human oversight ([mod-306](../mod-306-human-in-the-loop-and-delegation)), classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)). This module is where those artefacts become *inspectable after the fact* — the audit plane that binds every one of them into a signed, hash-chained, retention-anchored record an auditor, a regulator, or an incident responder can walk.

The module's test oracle is harsh and simple: given one action receipt three months after the fact, can a reviewer who was not in the room walk the agent's decision from audit alone? If yes, this module has done its job. If no, the audit plane is paperwork, not a control.

The regulatory anchor is [EU AI Act Article 72](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) (post-market monitoring) composed with [Article 19](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) (automatically generated logs). The telemetry anchor is the [OpenTelemetry Semantic Conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — a vendor-neutral schema the whole industry is converging on. The identity anchor is [RFC 9068 (JWT access tokens)](https://www.rfc-editor.org/rfc/rfc9068) carrying [RFC 8693 `act` / `may_act` claims](https://www.rfc-editor.org/rfc/rfc8693). The retention substrate is WORM object storage (S3 Object Lock Compliance, GCS Bucket Lock, Azure Immutable Blob) with hash-chain integrity and externally-anchored witnesses.

The module delivered by this role is:

- A pinned OpenTelemetry GenAI semantic-conventions profile with the organisation's supplementary attributes and events (`agent.tier`, `policy.decision.*`, `aicg.consent.decision`, `aicg.approval.decision`, `aicg.action.receipt`).
- An eight-block action-receipt schema signed by the PEP at admission — intent, action, identity, scopes, resource, consent, policy_decision, tool_output_chain — carrying every attribution field a regulator could ask for in one artefact.
- An immutable-audit-log design — append-only storage substrate, SHA-256 hash chain per partition, externally-witnessed chain heads, retention windows anchored to the regulatory floor and the tier default, access controls enforced in the audit plane itself with every read landing an access record.
- A reproduction-bundle specification — on-demand assembly of the artefacts (receipt, chain segment + witness, policy bundle by hash, system prompt, model parameters + response, tool-output chain, consent receipt, approval receipt, agent build + SBOM, surrounding spans) a reviewer needs to walk a specific action with a four-degree replay-fidelity ladder.
- A JWT-claim-extraction specification — how the audit plane consumes RFC 9068 + RFC 8693 tokens, the three-hop delegation flow, the deterministic claim-to-receipt field mapping, and the specific refusals the audit plane makes when the claim set does not meet the profile.
- A query-interface design — aggregate (auditor, regulator), trace-level (engineer, incident responder), anomaly (SOC) — three readers, three indexes, one warm store, one role-based access matrix.
- A peer-coordination handoff — telemetry profile to `agent-platform-engineer`, retention matrix to `ai-infra-sre`, cohort-sampling query template from `ai-evaluation-engineer` — with the tier tie-in from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) and the tripwire tie-in to [mod-309](../mod-309-agent-incident-response) made explicit.

The boundary to `agent-platform-engineer` (peer, level 40) is the module's spine: that peer runs the collector; this role writes the schema the collector targets.

## Learning objectives

- Adopt OpenTelemetry Semantic Conventions for Generative AI (`gen_ai.*` attributes and typed GenAI events) as the base schema for agent telemetry — sessions, agent spans, tool-call spans, completion spans, policy-decision spans.
- Design an action-receipt schema — what the agent intended, what it did, under which identity, with which scopes, on which resource, with which consent / approval, under which policy decision, with which tool-output chain — and wire it into the telemetry pipeline.
- Design immutable audit logs — append-only storage, hash-chain integrity, retention windows aligned to EU AI Act Article 72 post-market monitoring requirements, access controls enforced in the audit plane itself.
- Design reproduction bundles — a mutating action should be reproducible from audit alone (model version, decoding parameters, system prompt, tool-output chain, policy decisions, consent receipts) so an incident reviewer can walk the agent's decision.
- Use JWT access tokens (RFC 9068) with `act` / `may_act` claims as the cross-service claim-carrying substrate — so a downstream service sees both the agent and the acting-as subject without a side-channel lookup.
- Design query interfaces an auditor, a regulator, and an engineer can each use — aggregate (what tier spent how much, how many approvals were denied), trace-level (walk one action), and anomaly (deviation-from-tier triggered which escalation).
- Coordinate with `agent-platform-engineer` (level 40, the trace-collection backbone), with `ai-infra-sre` (SRE substrate), and with `ai-evaluation-engineer` (level 35, the release-assurance audit-trail consumer).
- Tie action receipts to the agent-classification tier from [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) and to the incident-tripwire schema from [mod-309](../mod-309-agent-incident-response).

## Chapter index

1. [OpenTelemetry Semantic Conventions for Generative AI as the agent telemetry base schema](01-opentelemetry-genai-semantic-conventions.md) — the `gen_ai.*` attribute vocabulary, the typed GenAI events, the five span kinds (session, agent-turn, completion, tool-call, policy-decision), the three supplementary `aicg.*` events, and the peer-ownership split between this role (schema) and `agent-platform-engineer` (collector).
2. [The action-receipt schema](02-action-receipt-schema.md) — the eight-block receipt (intent, action, identity, scopes, resource, consent, policy_decision, tool_output_chain), the content-addressing discipline, the PEP as signer, the two-phase emission (admission + completion), and the tier-driven emission policy.
3. [Immutable audit logs — append-only, hash-chained, retention-bound, access-controlled](03-immutable-audit-logs.md) — the append-only substrate (S3 Object Lock Compliance and its equivalents), the SHA-256 hash chain per partition with externally-anchored witnesses, the retention matrix (`max(regulatory_floor, tier_default, incident_hold_remaining)`), and the self-auditing access model.
4. [Reproduction bundles — walking an agent decision from audit alone](04-reproduction-bundles.md) — the ten bundle artefacts (receipt, chain segment, policy bundle, system prompt, model parameters, tool-output chain, consent receipt, approval receipt, agent build + SBOM, trace spans), the signed manifest, the four-degree replay-fidelity ladder, and on-demand assembly with request-side audit.
5. [JWT `act` and `may_act` as the cross-service claim-carrying substrate](05-jwt-act-may-act-claim-flow.md) — the RFC 9068 + RFC 8693 shape, the three-hop worked example (user → router → sales → MCP), the deterministic claim-to-receipt field mapping, `may_act` consumption trails, and the audit-plane refusals that reject un-attributable tokens.
6. [Query interfaces — aggregate, trace-level, anomaly](06-query-interfaces.md) — three reader shapes (auditor/regulator aggregate, engineer/incident-responder trace, SOC anomaly), six derived indexes over the warm store, the role-based access matrix, the sample-query library, and the packaged-extract pattern for regulators.
7. [Peer coordination, tier tie-in, and incident-tripwire wiring](07-peer-coordination-and-tier-incident-tie-in.md) — the four roles at the audit plane (this role + platform + SRE + evaluation), artefact-ownership by directory tree, the three handoffs (telemetry profile → platform; retention matrix → SRE; cohort-sampling query template ← evaluation), the tier tie-in through `agent.tier`, and the tripwire flow into [mod-309](../mod-309-agent-incident-response).

## Structure

- `01-…md` … `07-…md`: lecture chapters.
- `exercises/`: one per objective — each produces an artefact (telemetry profile, signed receipt, retention + chain-verify tooling, signed reproduction bundle, three-hop claim trace) you can hand to an auditor.
- `labs/`: long-form hands-on labs (scaffolded).
- `quizzes/`: knowledge checks (scaffolded).
- `resources.md`: curated primary-source references.

## How to study this module

Read the chapters in order. Chapter 1 fixes the schema vocabulary — every later chapter uses `gen_ai.*`, `aicg.*`, `agent.tier`, `session.sid`, `policy.decision` in that chapter's sense. Chapter 2 builds the receipt on the span-and-event base; chapter 3 lands it in the immutable store; chapter 4 composes receipt + store into the reproduction bundle; chapter 5 is the identity substrate that threads through every record; chapter 6 is where the records become legible to the three readers; chapter 7 is the peer handoff and the module-boundary tie-ins.

Each chapter has a matched exercise:

- [exercise-01 — OpenTelemetry GenAI schema review and extension](exercises/exercise-01-opentelemetry-genai-schema-review-and-extension.md) produces the pinned telemetry profile with the organisation's `aicg.*` supplement, a JSON Schema validator, and sample spans and events for the running `billing-assist-01` scenario.
- [exercise-02 — action-receipt schema authoring](exercises/exercise-02-action-receipt-schema-authoring.md) produces a signed eight-block receipt for a single high-consequence action, validates it, and tampers it in four controlled ways to confirm every tamper is caught.
- [exercise-03 — immutable audit-log design and retention policy](exercises/exercise-03-immutable-audit-log-design-and-retention-policy.md) produces the retention matrix, enforces it at the storage substrate, and runs the chain-verify routine against four adversarial tampering scenarios.
- [exercise-04 — reproduction-bundle drill](exercises/exercise-04-reproduction-bundle-drill.md) assembles a signed reproduction bundle for one receipt, runs the reviewer's walkthrough, and explicitly records the replay fidelity achieved.
- [exercise-05 — JWT `act` / `may_act` cross-service claim flow](exercises/exercise-05-jwt-act-may-act-cross-service-claim-flow.md) walks the three-hop delegation example, produces the user token, the two exchange records, and the final receipt, and validates the claim-to-receipt field mapping deterministically.

The five exercises compose into the audit slice of [project-302](../../projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/) and feed the end-to-end governance package of [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/).

The peer boundary is load-bearing: when a task reads as "write the schema, name the retention, define the query shape, specify the receipt field," it belongs to this role. When it reads as "configure the OpenTelemetry collector, operate the storage substrate, run the hot index," it belongs to `agent-platform-engineer` or `ai-infra-sre`. When it reads as "sample a cohort of sessions against the release-gate threshold," it belongs to `ai-evaluation-engineer`. Mis-attributing produces an audit plane nobody owns in practice.
