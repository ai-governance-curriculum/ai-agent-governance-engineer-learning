# EU AI Act Articles 10, 14, 15 — data governance, human oversight, accuracy / robustness / cybersecurity

> **This chapter answers:** when the EU AI Act's three most engineering-heavy high-risk obligations — data governance (Article 10), human oversight (Article 14), and accuracy, robustness, and cybersecurity (Article 15) — are read against an agent fleet, which control-plane surfaces do they bind to, which track modules carry the artefacts, and what does the crosswalk row look like for each?

## Why these three articles first

[Regulation (EU) 2024/1689 — the EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) obligates **providers** of high-risk AI systems (Articles 16 and onward) and, through Article 26 and the deployer obligations, extends part of the obligation set to **deployers**. Among the Chapter III Section 2 requirements that attach to high-risk systems, three articles do the heaviest engineering work on an agent fleet:

- **Article 10 — Data and data governance.** The training, validation, and testing data sets of high-risk AI systems shall be subject to data-governance and management practices appropriate for the intended purpose. For a deployer whose agents use in-house retrieval-augmented generation (RAG) data, this article flows down into the retrieval substrate and the lifecycle registry.
- **Article 14 — Human oversight.** High-risk AI systems shall be designed and developed such that they can be effectively overseen by natural persons during the period in which they are in use. For an agent fleet, this article binds to the HITL, CIBA, step-up, and consent-receipt primitives from [mod-306](../mod-306-human-in-the-loop-and-delegation) and the kill-switch and deadman substrate.
- **Article 15 — Accuracy, robustness, and cybersecurity.** High-risk AI systems shall be designed and developed such that they achieve, in the light of their intended purpose, an appropriate level of accuracy, robustness, and cybersecurity, and that they perform consistently throughout their lifecycle. For agents, this article is the most control-plane-cross-cutting of the three — it binds to policy, tool-use, audit, and incident surfaces at once.

<!-- needs-research: confirm the 2026-12 text of Articles 10, 14, 15 as consolidated in EUR-Lex, and the specific Commission implementing or delegated acts in force under each. The EU AI Act's Article 97 empowers the Commission to issue implementing acts specifying technical detail for several provisions; those acts may be published on a rolling basis post-entry-into-force. -->

The three together are where an engineering team's agent-architecture decisions most directly carry regulatory weight. Mapping each to a crosswalk row is the operational mechanism this chapter produces.

## Article 10 — Data and data governance

### The obligation (summary)

Article 10 requires that, for high-risk AI systems that are developed with techniques involving the training of AI models, the training, validation, and testing data sets meet quality criteria. For deployers composing with vendor-provided models, Article 10 primarily attaches to the **data the deployer itself provides** — fine-tuning data, retrieval-augmented-generation (RAG) corpora, prompt contexts, tool-returned data that becomes part of the agent's operational memory. The obligation covers:

- Design choices on data: relevance, representativeness, accuracy, completeness.
- Data preparation, labelling, cleaning, enrichment, aggregation processes.
- Data governance procedures including provenance.
- Examination of possible biases and measures to mitigate them.
- Identification of data gaps and mitigation of those gaps.

<!-- needs-research: confirm the exact 2026-12 text of Article 10 sub-paragraphs 1–6. The Article was amended during trilogue; the consolidated text is authoritative. -->

### Routing to control-plane surfaces

Article 10 touches surfaces **4 (lifecycle)**, **3 (tool use / MCP)**, and **6 (audit)**:

- **Lifecycle (surface 4):** The agent's RAG corpus, fine-tuning data, and retrieval sources are registered in the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)) with provenance records, versioning, and change-management events.
- **Tool use / MCP (surface 3):** When tools return data that enters the agent's context, the tool-registry entry ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)) carries the data-category metadata needed to show lineage. The supply-chain pipeline ([mod-304 ch 6](../mod-304-tool-use-and-mcp-governance/06-tool-supply-chain-governance-sp-800-204d.md)) shows that the data-returning component is trusted.
- **Audit (surface 6):** The action-receipt schema ([mod-308 ch 2](../mod-308-audit-attribution-and-action-receipts/02-action-receipt-schema.md)) records the data source IDs each action consumed, so a later audit can trace the data lineage per action.

### Example crosswalk rows

Article 10 produces multiple rows (data provenance, data bias examination, data gap mitigation, data retention). A pattern row:

```yaml
- row_id: eu-ai-act-art-10-2-c
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 10(2)(c)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    Data governance covers data preparation processing operations
    (annotation, labelling, cleaning, enrichment, aggregation) as
    applicable for the intended purpose.
  control_plane_surface: lifecycle
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-305:07-data-source-registration
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/data-source-v1.schema.json"
      commit: "<sha>"
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/data-source-provenance.rego"
      commit: "<sha>"
  evidence_streams:
    - stream: lifecycle-registry
      query: "entity_type == 'data_source' AND preparation_steps IS NOT NULL"
    - stream: audit-log
      query: "event_type == action-receipt AND payload.data_sources[].preparation_steps_ref IS NOT NULL"
  coverage: covered
  coverage_rationale: |
    Every registered data source carries a preparation_steps array
    enumerating the applied operations (annotate, label, clean,
    enrich, aggregate) with timestamps and commit refs. Action
    receipts cite the data_source_id used; the receipt-to-source
    join yields the preparation lineage per action.
  gaps: []
  gap_remediation: []
  review_triggers:
    - "Commission implementing act under Article 10"
    - "EDPB guidance on training-data provenance"
    - "Harmonised standard for data governance (CEN-CENELEC JTC 21)"
```

### Common gaps and remediation paths

- **RAG corpus with no preparation lineage.** Most organisations' first RAG systems ingest documents with no labelling / cleaning record. Remediation: extend the lifecycle registry's `data_source` schema with `preparation_steps`; back-fill from the ingestion-pipeline run log; commit to no-new-sources-without-preparation-record from a named date.
- **Tool outputs that become operational memory without source records.** When a tool returns data the agent stores or re-uses, the action receipt must record the tool's URN + the data's provenance. Remediation: extend the MCP tool-schema in [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md) with `returns_provenance_ref` metadata and enforce on gateway.
- **Biases examination performed but not evidenced.** The team ran a bias audit but did not emit a receipt. Remediation: codify the bias-audit as an [mod-305](../mod-305-agent-lifecycle-governance) certification gate with a signed receipt; cite the receipt from the crosswalk row.

## Article 14 — Human oversight

### The obligation (summary)

Article 14 requires that high-risk AI systems be designed and developed such that they can be **effectively overseen by natural persons** during the period in which they are in use. The oversight must be proportionate to the risk, the level of autonomy, and the context. The provisions include:

- Measures that enable the natural persons to understand the capacities and limitations of the system.
- Measures that enable them to remain aware of automation bias.
- Measures that enable them to correctly interpret the system's output.
- Measures that enable them to decide not to use the system or to override, reverse, or disregard the output.
- Measures that enable them to interrupt the system or stop it via a "stop" button or similar.

<!-- needs-research: confirm the 2026-12 reading of Article 14(1–5), especially the four-eyes and biometrics-specific sub-paragraphs under 14(5). -->

### Routing to control-plane surfaces

Article 14 is predominantly **oversight (surface 5)**, with hooks into **authorization (surface 2)** (because the oversight gate is a policy gate), **audit (surface 6)** (because the oversight event must emit a receipt), and **lifecycle (surface 4)** (because the "stop" capability must be registered and must persist across restarts).

- **Oversight (surface 5):** CIBA for asynchronous approval, step-up authentication for in-session approval, consent receipts for the resulting decision record ([mod-306](../mod-306-human-in-the-loop-and-delegation)). The kill-switch and deadman from the same module cover the Article 14(4)(e) "interrupt the system" capability.
- **Authorization (surface 2):** The oversight requirement is enforced at the PDP — a policy rule rejects actions in tier-1 / tier-2 scope whose receipt lacks an approved oversight sub-tree ([mod-303 ch 5](../mod-303-authorization-and-policy-as-code-for-agents/05-step-up-and-conditional-authorisation.md), [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)).
- **Audit (surface 6):** The oversight event (approval, override, interrupt) is a sub-tree of the action receipt from [mod-308 ch 2](../mod-308-audit-attribution-and-action-receipts/02-action-receipt-schema.md).
- **Lifecycle (surface 4):** The kill-switch is a registered capability on every agent; the lifecycle registry carries the current kill-switch state and the owner on-call rotation.

### Example crosswalk rows

Article 14 produces one row per sub-paragraph. Two example rows:

```yaml
- row_id: eu-ai-act-art-14-4-d
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 14(4)(d)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    The natural persons to whom human oversight is assigned are enabled
    to decide, in any particular situation, not to use the high-risk AI
    system or to otherwise disregard, override or reverse the output.
  control_plane_surface: oversight
  track_module_refs:
    - mod-306:03-ciba-and-step-up-authentication
    - mod-306:04-override-and-reversal-receipts
    - mod-307:04-tier-gated-oversight
    - mod-308:02-action-receipt-schema
  artefact_pointers:
    - type: policy-rule
      repo: policy-bundles
      ref: "bundles/oversight-override.rego"
      commit: "<sha>"
    - type: ui-path
      repo: agent-ui
      ref: "src/components/OverrideBanner.tsx"
      commit: "<sha>"
    - type: runbook
      repo: runbooks
      ref: "oversight-override-runbook.md"
      commit: "<sha>"
  evidence_streams:
    - stream: audit-log
      query: |
        event_type == action-receipt AND
        payload.oversight.state IN ['overridden','disregarded','reversed']
  coverage: covered
  coverage_rationale: |
    Tier-1 and tier-2 actions surface an override banner with override,
    disregard, and reverse controls. The resulting receipt records the
    operator identity, the control chosen, and the reason code. The
    reverse control invokes a compensating action with its own receipt.
  review_triggers:
    - "Market surveillance authority guidance on 'effective override'"
    - "Harmonised standard on human-AI interface"
- row_id: eu-ai-act-art-14-4-e
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 14(4)(e)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    The natural persons are enabled to intervene on the operation of
    the high-risk AI system or interrupt it through a 'stop' button
    or a similar procedure that allows the system to come to a halt
    in a safe state.
  control_plane_surface: oversight
  track_module_refs:
    - mod-306:06-kill-switch-and-deadman
    - mod-309:04-containment-composition-and-dependencies
  artefact_pointers:
    - type: primitive
      repo: agent-platform
      ref: "pkg/killswitch"
      commit: "<sha>"
    - type: runbook
      repo: runbooks
      ref: "kill-switch-invocation-runbook.md"
      commit: "<sha>"
  evidence_streams:
    - stream: ssf-events
      query: "event.type == 'agent.kill' OR event.type == 'agent.suspend'"
    - stream: audit-log
      query: "event_type == kill-switch-invocation"
  coverage: covered
  coverage_rationale: |
    Every agent exposes a kill primitive via the agent registry. The
    primitive emits an SSF kill event that the identity AS, PDP, and
    MCP gateway consume within the sub-1 s target from mod-309 ch 3.
    Quarterly drill cadence proves reachability.
  review_triggers:
    - "Market surveillance authority guidance on 'safe-state halt'"
```

### Common gaps and remediation paths

- **"Approve all" UX that does not meet "effective oversight."** An override banner that is dismissed in one click with no reason capture is approval theatre. Remediation: require a reason code from a controlled list for each override; fail PDP on reasonless override.
- **Kill-switch exists but is one-button, no fan-out.** The switch terminates the local agent process but does not revoke credentials, drop sessions, or freeze scope. Remediation: wire the kill primitive to the CAEP / SSF substrate from [mod-309 ch 3](../mod-309-agent-incident-response/03-caep-ssf-revocation-playbooks.md); drill quarterly.
- **Oversight is logged but not enforced.** The telemetry shows an operator reviewed; the PDP did not require the review. Remediation: shift from "observed oversight" to "enforced oversight" by making the oversight sub-tree a PDP pre-condition for tiered actions.
- **Automation bias not addressed.** Article 14(4)(b) requires measures that enable the operator to remain aware of automation bias. Remediation: add an automation-bias banner on tier-1 UX; rotate the operator pool so no single human is the sole oversight for a given agent for > N days.

## Article 15 — Accuracy, robustness, cybersecurity

### The obligation (summary)

Article 15 requires that high-risk AI systems achieve an appropriate level of **accuracy**, **robustness**, and **cybersecurity** in light of their intended purpose, and that they perform consistently throughout their lifecycle. The declared accuracy metrics and relevant accuracy levels must be stated in the instructions for use. The obligation covers:

- **Accuracy:** Metrics appropriate to the system's intended purpose; declared accuracy levels; performance consistency across the lifecycle.
- **Robustness:** Resilience to errors, faults, inconsistencies that may occur within the system or in its environment, including interaction with natural persons or other systems. Where high-risk AI systems continue to learn after being placed on the market, the risk of biased outputs from feedback loops must be mitigated.
- **Cybersecurity:** Resilience against attempts by unauthorised third parties to alter use, outputs, or performance by exploiting vulnerabilities. Technical solutions appropriate to the relevant circumstances and risks shall aim to mitigate AI-specific vulnerabilities including data poisoning, model poisoning, model evasion, confidentiality attacks on the model, and adversarial examples.

<!-- needs-research: confirm the 2026-12 reading of Article 15, especially the sub-paragraphs on continuous learning and the specific AI-specific vulnerability classes enumerated. -->

### Routing to control-plane surfaces

Article 15 is the most cross-cutting of the three. It touches **authorization (surface 2)**, **tool use / MCP (surface 3)**, **audit (surface 6)**, **incident (surface 7)**, and lightly touches **identity (surface 1)** (because authentication substrate robustness is a cybersecurity concern):

- **Accuracy** → audit (metrics per action) + lifecycle (declared accuracy in the use-case registry).
- **Robustness** → authorization (policy regression suite from [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) + lifecycle (change-management cadence from [mod-305](../mod-305-agent-lifecycle-governance)) + incident (regression fixture back-feed from [mod-309 ch 8](../mod-309-agent-incident-response/08-regression-fixture-back-feed-to-policy-and-mcp-suites.md)).
- **Cybersecurity** → authorization (OAuth 2.1, DPoP, token-binding from [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)) + tool use (supply-chain pipeline from [mod-304 ch 6](../mod-304-tool-use-and-mcp-governance/06-tool-supply-chain-governance-sp-800-204d.md)) + incident (revocation playbooks from [mod-309 ch 3](../mod-309-agent-incident-response/03-caep-ssf-revocation-playbooks.md)) + audit (immutable log from [mod-308 ch 3](../mod-308-audit-attribution-and-action-receipts/03-immutable-audit-logs.md)).

### Example crosswalk rows

Article 15 decomposes into many rows; the three most load-bearing:

```yaml
- row_id: eu-ai-act-art-15-accuracy
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 15(1)(3)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    Declared accuracy metrics and relevant accuracy levels appropriate
    to the intended purpose, with performance consistency across the
    lifecycle.
  control_plane_surface: audit
  track_module_refs:
    - mod-305:04-agent-intake-and-use-case-registration
    - mod-308:02-action-receipt-schema
    - mod-308:06-query-interfaces
  artefact_pointers:
    - type: schema
      repo: lifecycle-registry
      ref: "schemas/use-case-v1.schema.json#/properties/declared_accuracy"
    - type: dashboard
      repo: observability
      ref: "dashboards/accuracy-by-use-case.json"
  evidence_streams:
    - stream: otlp-genai
      query: "metrics.accuracy BY use_case_id, window=rolling-30d"
  coverage: partial
  coverage_rationale: |
    Declared accuracy is recorded for registered use cases;
    per-action accuracy sampling is instrumented for tier-1 and
    tier-2 uses but not uniformly for tier-3.
  gaps:
    - "Tier-3 accuracy sampling cadence not standardised"
  gap_remediation:
    - owner: role:agent-platform-engineer
      due: 2027-02-15
      artefact: "Tier-3 accuracy sampling specification + collector change"
  review_triggers:
    - "Harmonised standard on AI system accuracy metrics (CEN-CENELEC JTC 21)"
- row_id: eu-ai-act-art-15-robustness
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 15(4)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    Resilience against errors, faults, inconsistencies that may occur
    within the system or in its environment, including risks of biased
    feedback loops when the system continues to learn after placing on
    the market.
  control_plane_surface: authorization
  track_module_refs:
    - mod-303:09-policy-regression-testing
    - mod-304:07-approval-workflow-test-suite
    - mod-309:08-regression-fixture-back-feed-to-policy-and-mcp-suites
  artefact_pointers:
    - type: test-suite
      repo: policy-bundles
      ref: "tests/regression/"
    - type: test-suite
      repo: mcp-gateway
      ref: "tests/approval-workflow/"
  evidence_streams:
    - stream: ci
      query: "pipeline == 'policy-regression' AND result == 'pass' BY commit"
  coverage: covered
  review_triggers:
    - "Market surveillance guidance on feedback-loop risk"
- row_id: eu-ai-act-art-15-cybersecurity
  instrument: eu-ai-act
  instrument_citation: "Regulation (EU) 2024/1689, Article 15(5)"
  source_version_date: "2024-07-12"
  obligation_summary: |
    Resilience against attempts by unauthorised third parties to alter
    use, outputs, or performance by exploiting system vulnerabilities,
    including mitigations for data poisoning, model poisoning, model
    evasion, confidentiality attacks, and adversarial examples.
  control_plane_surface: incident
  track_module_refs:
    - mod-302:04-oauth-2-1-authorization-server-for-agents
    - mod-304:06-tool-supply-chain-governance-sp-800-204d
    - mod-309:02-agent-incident-triage-and-routing
    - mod-309:03-caep-ssf-revocation-playbooks
  artefact_pointers:
    - type: spec
      repo: agent-identity
      ref: "specs/oauth-2-1-profile.md"
    - type: pipeline
      repo: mcp-registry
      ref: "pipelines/supply-chain.yaml"
    - type: taxonomy
      repo: incident-response
      ref: "taxonomy/agent-threat-classes-v1.yaml"
  evidence_streams:
    - stream: audit-log
      query: "event_type IN ['token-revocation','scope-freeze','supply-chain-reject']"
    - stream: ssf-events
      query: "event.type == 'caep.credential-revoked'"
  coverage: covered
  coverage_rationale: |
    OAuth 2.1 + DPoP + mTLS cover identity cybersecurity; signed MCP
    tool manifests + SLSA pipeline cover tool supply chain; the
    incident taxonomy from mod-309 ch 2 covers prompt-injection,
    model-extraction, and agent-impersonation classes with named
    triage and revocation playbooks.
  review_triggers:
    - "ENISA guidance on AI cybersecurity"
    - "Harmonised standard on AI cybersecurity (CEN-CENELEC JTC 21)"
    - "Updates to OWASP Agentic AI threat catalog"
```

### Common gaps and remediation paths

- **"Declared accuracy" is a one-line entry in the use-case registry with no evidence stream.** Remediation: tie the declared accuracy metric to a live sampling of production actions emitted as receipts; dashboard + alert on drift.
- **Regression suite does not cover the agent-specific attack classes.** The policy-regression suite tests permission rules but not prompt-injection fixtures. Remediation: migrate confirmed exploits into permanent fixtures per [mod-309 ch 8](../mod-309-agent-incident-response/08-regression-fixture-back-feed-to-policy-and-mcp-suites.md); CI-block regressions.
- **Cybersecurity claim with no incident-class coverage.** The organisation says "we are secure" without naming prompt-injection, model-extraction, agent-impersonation. Remediation: adopt the [mod-309 ch 2](../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md) taxonomy; author the playbook per class; drill quarterly.
- **Continuous-learning agents with no feedback-loop monitoring.** The agent fine-tunes on production feedback without feedback-quality monitoring. Remediation: freeze on-production learning until the feedback-loop monitoring is instrumented, or re-scope to tier-3 only.

## Threading to the EU AI Act lifecycle obligations

Articles 10, 14, 15 compose with several other EU AI Act articles the module covers elsewhere:

- **Article 9 (risk-management system)** — the organisation's internal risk-management process consumes the crosswalk's `gap` and `partial` rows as risks. Routes to [mod-305](../mod-305-agent-lifecycle-governance) and [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering).
- **Article 11 (technical documentation)** — the crosswalk's artefact pointers are a sub-set of the technical-documentation set the provider must maintain. Routes to [mod-305](../mod-305-agent-lifecycle-governance).
- **Article 12 (record-keeping)** — automatic logs for the system. Routes to [mod-308](../mod-308-audit-attribution-and-action-receipts).
- **Article 13 (transparency and provision of information to deployers)** — the information the provider owes the deployer. Routes to [mod-310 ch 7](../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).
- **Article 17 (quality management system)** — the provider's QMS, which the crosswalk feeds. Routes to [mod-312](../mod-312-cross-functional-agent-governance-program).
- **Article 26 (deployer obligations)** — the deployer's share of the burden. The oversight Article 14 obligation flows down to the deployer under Article 26.

The crosswalk rows for Articles 10, 14, 15 are therefore not isolated; they share evidence streams with rows for Articles 11, 12, 13, 17, 26. The `track_module_refs` list is how the overlap is made explicit.

## Anti-patterns

- **Compound rows.** "Article 15 is covered by the policy bundle" is one row averaging across accuracy, robustness, and cybersecurity. Split the row — accuracy is audit, robustness is policy, cybersecurity is incident.
- **Treating Article 10 as "RAG is secure."** Article 10 is a data-governance obligation; a locked-down RAG store with no provenance records does not satisfy it. The provenance records are the artefact.
- **Oversight observed but not enforced.** Article 14 "effective oversight" is enforced at the PDP, not observed at the log. If the system does not refuse to act without the oversight receipt, oversight is not effective in Article-14 terms.
- **Cybersecurity claim with no incident posture.** Article 15(5) names specific AI-specific vulnerability classes; the crosswalk row's `track_module_refs` must cite the incident taxonomy from [mod-309 ch 2](../mod-309-agent-incident-response/02-agent-incident-triage-and-routing.md), not a generic SOC 2 reference.
- **"Our vendor covers Article 15."** A vendor-hosted model may cover model-side cybersecurity; the deployer is still responsible for identity, authorization, tool-fence, audit, and incident at the agent layer. The vendor-positioning record ([mod-310](../mod-310-vendor-landscape-and-build-vs-buy)) carries the vendor's contribution; the deployer's crosswalk still covers the deployer's surfaces.
- **Human oversight for tier-3 only.** Tiering is a modifier on the oversight requirement; it is not a licence to omit oversight entirely. The policy must still honour Article 14 appropriately for the tier.
- **One policy change to close Article 15 robustness.** Robustness is a process, not a one-time fix. Every confirmed incident is a fixture; the fixture catalogue is the evidence.

## What this chapter does NOT cover

- **EU AI Act Articles 50, 72, 73 — transparency, post-market monitoring, serious incident reporting** — [chapter 3](03-eu-ai-act-articles-50-72-73.md).
- **The EU AI Office GPAI Code of Practice** — [chapter 4](04-eu-ai-office-gpai-code-of-practice.md).
- **The crosswalk composition and refresh discipline** — [chapter 9](09-authoring-the-crosswalk-table.md).
- **The legal determination of high-risk status under Annex III** — counsel's.
- **The provider / deployer determination under Article 25** — counsel's.

## Summary

- Articles 10, 14, 15 are the three EU AI Act high-risk-system obligations most directly engineering-weighted for an agent fleet.
- **Article 10** routes to lifecycle, tool-use, and audit — data provenance, data preparation records, action-receipt data-source citations.
- **Article 14** routes principally to oversight, with hooks into authorisation, audit, and lifecycle — CIBA, step-up, override + reversal receipts, kill-switch wired to CAEP / SSF.
- **Article 15** is cross-cutting — accuracy to audit, robustness to authorisation and policy regression, cybersecurity to identity, tool-use, incident, and audit.
- The crosswalk row is the deterministic lookup: obligation citation, control-plane surface, track module refs, artefact pointers, live evidence-stream queries, coverage state, and review triggers.
- Compound rows hide gaps; split one row per surface.
- The engineer signs the technical mapping; the legal determination of provider / deployer status and high-risk classification remains counsel's.

Continue to [chapter 3](03-eu-ai-act-articles-50-72-73.md) for the deployer / provider operational obligations — transparency, post-market monitoring, and serious-incident reporting.
