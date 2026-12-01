# Resources for mod-308-audit-attribution-and-action-receipts

Curated, primary-source references for the module. Standards and vendor primary documentation first; secondary materials after. Dates refer to the referenced publication revision. Where a stable 2026 revision exists for a drifting specification, verify the revision in force at the time of reading and pin it in the organisation's agent telemetry profile.

## Telemetry schema (chapter 1)

The vocabulary the agent telemetry base schema is built on.

- [**OpenTelemetry Semantic Conventions for Generative AI**](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — the `gen_ai.*` attribute namespace, the typed GenAI events (`gen_ai.user.message`, `gen_ai.system.message`, `gen_ai.assistant.message`, `gen_ai.tool.message`, `gen_ai.choice`), the operation / request / response / usage / tool sub-namespaces. <!-- needs-research: confirm current stable revision of the GenAI semantic conventions as of 2026-12. The specification is evolving; the stable *shape* is in use across providers but attribute names drift between revisions. Pin the revision in the organisation profile. -->
- [**OpenTelemetry Specification**](https://opentelemetry.io/docs/specs/otel/) — the general tracing, metrics, logs, and events model the GenAI conventions build on.
- [**OpenTelemetry Protocol (OTLP)**](https://opentelemetry.io/docs/specs/otlp/) — the wire protocol collector configurations target.
- [**W3C Trace Context (Level 2)**](https://www.w3.org/TR/trace-context/) — the `traceparent` and `tracestate` headers the cross-service correlation depends on.
- [**W3C Baggage**](https://www.w3.org/TR/baggage/) — the cross-cutting attribute propagation mechanism agent runtimes use alongside Trace Context.
- [**CloudEvents (CNCF)**](https://cloudevents.io/) — the event-envelope shape useful for the `aicg.*` supplementary event binding when exporting outside OTLP.

## Receipt, signing, canonicalisation (chapters 2, 4)

The cryptographic primitives the action-receipt schema rests on.

- [**RFC 8785 — JSON Canonicalization Scheme (JCS)**](https://www.rfc-editor.org/rfc/rfc8785) — the deterministic JSON serialisation used for hashing and signing receipts.
- [**JOSE suite — RFC 7515 (JWS), RFC 7516 (JWE), RFC 7517 (JWK), RFC 7518 (JWA)**](https://datatracker.ietf.org/wg/jose/documents/) — the JWS signing format for receipts and witnesses; JWE for bundle egress encryption; JWK/JWKS for key distribution.
- [**RFC 7519 — JSON Web Token (JWT)**](https://www.rfc-editor.org/rfc/rfc7519) — the JWT envelope.
- [**RFC 7638 — JSON Web Key (JWK) Thumbprint**](https://www.rfc-editor.org/rfc/rfc7638) — the thumbprint computation the `cnf.jkt` field uses.
- [**NIST FIPS 180-4 — Secure Hash Standard**](https://csrc.nist.gov/pubs/fips/180-4/final) — SHA-256 as the hashing primitive for content addresses and chain integrity.
- [**NIST FIPS 186-5 — Digital Signature Standard**](https://csrc.nist.gov/pubs/fips/186-5/final) — ES256 / ES384 / EdDSA for receipt signing.

## Identity substrate (chapter 5)

Cross-service claim-carrying substrate.

- [**RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens**](https://www.rfc-editor.org/rfc/rfc9068) — the floor profile the agent telemetry carries. Primary treatment in [mod-302 chapter 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md).
- [**RFC 8693 — OAuth 2.0 Token Exchange**](https://www.rfc-editor.org/rfc/rfc8693) — the `act` and `may_act` claims; the token-exchange grant.
- [**RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)**](https://www.rfc-editor.org/rfc/rfc9449) — the sender-constraint via `cnf.jkt`.
- [**RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens**](https://www.rfc-editor.org/rfc/rfc8705) — the sender-constraint via `cnf.x5t#S256`.
- [**RFC 9396 — OAuth 2.0 Rich Authorization Requests (RAR)**](https://www.rfc-editor.org/rfc/rfc9396) — the `authorization_details` field the receipt's scopes block carries.
- [**RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol**](https://www.rfc-editor.org/rfc/rfc9470) — the step-up primitive for fresh consent inside a session.
- [**RFC 7009 — OAuth 2.0 Token Revocation**](https://www.rfc-editor.org/rfc/rfc7009) and [**RFC 7662 — Token Introspection**](https://www.rfc-editor.org/rfc/rfc7662) — the revocation and introspection paths the audit plane records.
- [**OpenID Connect Core 1.0**](https://openid.net/specs/openid-connect-core-1_0.html) — `acr` and `amr` claims, `auth_time`, consent capture.
- [**OpenID Shared Signals Framework (SSF) and CAEP**](https://openid.net/wg/sse/) — continuous access evaluation; the revocation signals the audit plane propagates.

## Storage substrates (chapter 3)

Immutable-storage primitives with the retention guarantees audit requires.

- [**AWS S3 Object Lock**](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) — Compliance vs. Governance mode; the retention guarantees of each.
- [**Google Cloud Storage Bucket Lock**](https://cloud.google.com/storage/docs/bucket-lock) — bucket-level retention policy.
- [**Azure Immutable Storage for Blobs**](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview) — time-based retention and legal-hold policy; VLR vs. CLR modes.
- [**AWS KMS**](https://docs.aws.amazon.com/kms/), [**Google Cloud KMS**](https://cloud.google.com/kms/docs), [**Azure Key Vault**](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) — the HSM-equivalent key stores for signing receipts and witnesses.
- [**sigstore / Rekor**](https://docs.sigstore.dev/logging/overview/) — the transparency-log substrate the chain-head witness pattern can plug into. <!-- needs-research: confirm current Rekor API shape for arbitrary audit-record anchoring as of 2026-12. The ecosystem has matured several options for non-build-artifact use cases. -->

## Regulatory anchors (chapters 3, 4, 7)

Retention, post-market monitoring, and record-keeping obligations.

- [**EU AI Act — Regulation (EU) 2024/1689**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the risk-based regulation this module's audit plane satisfies. Specific articles:
  - **Article 12 — Record-keeping** — the requirement that high-risk AI systems have automatic logging capability.
  - **Article 19 — Automatically generated logs** — the retention floor for logs within the provider's control. <!-- needs-research: confirm current consolidated text and the exact retention floor in force as of 2026-12. -->
  - **Article 72 — Post-market monitoring** — the ongoing monitoring obligation the audit plane feeds.
  - **Article 73 — Serious incident reporting** — the incident-reporting obligation tied to the tripwire design.
- [**GDPR — Regulation (EU) 2016/679**](https://gdpr-info.eu/) — specifically:
  - [**Article 15 — Right of access**](https://gdpr-info.eu/art-15-gdpr/) — the subject access request the query interface supports.
  - [**Article 17 — Right to erasure**](https://gdpr-info.eu/art-17-gdpr/) — the erasure right in tension with retention floors.
  - [**Article 22 — Automated individual decision-making**](https://gdpr-info.eu/art-22-gdpr/) — the opt-out carried on the consent block.
  - [**Article 30 — Records of processing activities**](https://gdpr-info.eu/art-30-gdpr/) — the provider-side record-keeping obligation.
- [**NIS2 Directive (EU) 2022/2555**](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) — incident-reporting obligations for essential and important services.
- [**HIPAA 45 CFR §164.316(b)(2)**](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164) — the 6-year record retention floor for US healthcare.
- [**MiFID II — Directive 2014/65/EU**](https://eur-lex.europa.eu/eli/dir/2014/65/oj) and [**Commission Delegated Regulation 2017/565**](https://eur-lex.europa.eu/eli/reg_del/2017/565/oj) — record-keeping for financial services, typically 5+ years.
- [**Dodd-Frank Act §1075 (Payment, clearing, and settlement supervision)**](https://www.congress.gov/bill/111th-congress/house-bill/4173) — US financial-services record-keeping relevant to tier-1 financial agents.

## AI management, risk, and audit frameworks (chapters 1, 3, 6, 7)

The management-system standards this module's artefacts feed.

- [**ISO/IEC 42001:2023 — AI management system (AIMS)**](https://www.iso.org/standard/42001) — clauses 8.3 (operational planning and control) and 8.4 (impact assessment) reference audit and monitoring capabilities.
- [**ISO/IEC 42005:2025 — AI system impact assessment**](https://www.iso.org/standard/44545.html) — the intake shape the receipt references; cross-cuts with [mod-305 chapter 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md).
- [**NIST AI Risk Management Framework (AI RMF 1.0)**](https://www.nist.gov/itl/ai-risk-management-framework) and the [**Generative AI Profile (NIST AI 600-1)**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — MEASURE cells are where audit and monitoring artefacts land.
- [**NIST SP 800-37 Rev. 2 — Risk Management Framework for Information Systems**](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — continuous-monitoring discipline the audit plane operationalises.
- [**NIST SP 800-92 — Guide to Computer Security Log Management**](https://csrc.nist.gov/pubs/sp/800/92/final) — the general log management discipline. <!-- needs-research: confirm whether a successor publication or 2026 revision has superseded SP 800-92; the original is from 2006 and some of its storage recommendations have been updated by newer NIST guidance. -->
- [**NIST SP 800-53 Rev. 5 — Security and Privacy Controls**](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — specifically AU (Audit and Accountability) family controls (AU-2 through AU-12) which name the audit event, content, retention, and integrity requirements the audit plane satisfies.
- [**ISO/IEC 27001:2022 — Information security management**](https://www.iso.org/standard/27001) — Annex A.12.4 (logging and monitoring) and A.18.1.3 (protection of records).
- [**ISO/IEC 27037:2012 — Guidelines for identification, collection, acquisition and preservation of digital evidence**](https://www.iso.org/standard/44381.html) — evidence-handling discipline the reproduction bundle draws on.
- [**AICPA SOC 2 Trust Services Criteria**](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services) — specifically CC7 (System operations) for change control and CC8 (Change management) for the audit plane's own change control.

## Policy engines (chapter 5, exercises)

Policy engines the audit plane re-evaluates against for degree-2 replay.

- [**Open Policy Agent (OPA)**](https://www.openpolicyagent.org/) and [**Rego language**](https://www.openpolicyagent.org/docs/latest/policy-language/) — the policy substrate the reproduction bundle re-runs. Primary treatment in [mod-303 chapter 3](../mod-303-authorization-and-policy-as-code-for-agents/03-opa-rego-policies-for-agents.md).
- [**AWS Cedar**](https://www.cedarpolicy.com/en) — alternative policy substrate with similar replay properties.
- [**AWS Verified Permissions**](https://docs.aws.amazon.com/verifiedpermissions/) — managed Cedar-backed service.

## Observability and analytics substrates (chapter 6)

The indexes the three reader shapes land in.

- [**Elasticsearch**](https://www.elastic.co/elasticsearch) / [**OpenSearch**](https://opensearch.org/) — hot trace index.
- [**ClickHouse**](https://clickhouse.com/) — column-store analytics projection.
- [**BigQuery**](https://cloud.google.com/bigquery), [**Snowflake**](https://docs.snowflake.com/), [**Databricks SQL**](https://docs.databricks.com/) — equivalent managed analytics projections.
- [**Grafana Tempo**](https://grafana.com/docs/tempo/latest/), [**Honeycomb**](https://docs.honeycomb.io/), [**Jaeger**](https://www.jaegertracing.io/docs/) — distributed trace back-ends.
- [**Apache Kafka**](https://kafka.apache.org/documentation/), [**Flink**](https://nightlies.apache.org/flink/flink-docs-stable/), [**Materialize**](https://materialize.com/docs/) — streaming projection substrates for anomaly detection.
- [**Prometheus**](https://prometheus.io/docs/), [**VictoriaMetrics**](https://docs.victoriametrics.com/) — time-series substrates for rate-based anomalies.

## Threat and attack catalogues (chapter 6 — anomaly baselines)

- [**OWASP Agentic AI Security project**](https://owasp.org/www-project-agentic-ai-security/) — threat shapes the anomaly detector baselines against. <!-- needs-research: specific 2026 stable revision of the threat catalog. -->
- [**OWASP Top 10 for Large Language Model Applications**](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — LLM01 (prompt injection), LLM06 (excessive agency), LLM08 (excessive agency).
- [**OWASP Non-Human Identity Top 10 (2025)**](https://owasp.org/www-project-non-human-identities-top-10/) — NHI1 (improper offboarding), NHI7 (long-lived secrets) — interact with the receipt's identity and `token_jti` fields.
- [**MITRE ATLAS — Adversarial Threat Landscape for AI Systems**](https://atlas.mitre.org/) — attack-pattern reference the anomaly rules draw on.

## Vendor telemetry documentation (chapter 1 — provider specifics)

Each provider's documentation of its OTel integration shape. Treat as secondary to the OpenTelemetry Semantic Conventions when they conflict.

- [**Anthropic — API reference**](https://docs.anthropic.com/en/api/) — request IDs, usage reporting, event shape. <!-- needs-research: confirm Anthropic's current OTel semantic-conventions coverage and any Claude-specific attributes the agent telemetry profile should surface. -->
- [**OpenAI — API reference**](https://platform.openai.com/docs/api-reference) — the Responses API, the Assistants API, tool-use shape.
- [**AWS Bedrock — Monitoring with CloudWatch and OpenTelemetry**](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring.html) — Bedrock-side telemetry integration.
- [**Google Cloud Vertex AI — Monitoring and logging**](https://cloud.google.com/vertex-ai/docs/general/logging) — Vertex-side telemetry integration.
- [**Azure OpenAI Service — Monitoring**](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/monitor-openai) — Azure-side telemetry integration.

## Companion modules in this track

- [**mod-301 — Role, scope, and agent governance landscape**](../mod-301-role-scope-and-agent-governance-landscape) — the role and scope the audit plane sits inside.
- [**mod-302 — Non-human identity and OAuth 2.1 for agents**](../mod-302-non-human-identity-and-oauth-21-for-agents) — the JWT claim set the audit plane consumes.
- [**mod-303 — Authorization and policy-as-code**](../mod-303-authorization-and-policy-as-code-for-agents) — the policy engine the audit plane replays for degree-2 fidelity.
- [**mod-304 — Tool use and MCP governance**](../mod-304-tool-use-and-mcp-governance) — the tool-registry source for `destructive`, `replay_safe`, and other tool-side attributes.
- [**mod-305 — Agent lifecycle governance**](../mod-305-agent-lifecycle-governance) — the agent registry the reproduction bundle references for system prompt, SBOM, build.
- [**mod-306 — Human-in-the-loop and delegation**](../mod-306-human-in-the-loop-and-delegation) — the consent-receipt and approval-receipt stores the action receipt references.
- [**mod-307 — Agent risk classification and deployment tiering**](../mod-307-agent-risk-classification-and-deployment-tiering) — the tier definitions and the per-tier control profile (retention, content-recording, replay).
- [**mod-309 — Agent incident response**](../mod-309-agent-incident-response) — the tripwire schema the audit plane feeds.
- [**mod-311 — Regulatory mapping for agents**](../mod-311-regulatory-mapping-for-agents) — the regulatory crosswalk that drives the retention matrix.
- [**mod-312 — Cross-functional agent governance programme**](../mod-312-cross-functional-agent-governance-program) — the organisational programme the audit plane plugs into.

## Peer-role references

- [**`agent-platform-engineer` learning track (level 40)**](../../../agent-platform-engineer-learning) — the peer running the OpenTelemetry collector, ingestion pipeline, and hot-index projection. <!-- needs-research: confirm track path when the agent-platform-engineer track is published. -->
- [**`ai-infra-sre` learning track**](../../../ai-infra-sre-learning) — the peer running the storage substrate, retention enforcement, and DR for the audit plane. <!-- needs-research: confirm track path. -->
- [**`ai-evaluation-engineer` learning track (level 35)**](../../../ai-evaluation-engineer-learning) — the peer consuming the audit stream for release-assurance audit trails. <!-- needs-research: confirm track path. -->

## Secondary and community material

Treat as secondary; prefer the primary specs above when they conflict.

- [**CNCF OpenTelemetry Blog — GenAI**](https://opentelemetry.io/blog/) — ongoing commentary on the conventions as they evolve. <!-- needs-research: specific posts referencing the 2026 stable revision. -->
- [**IEEE 2834 — Shareable Format for Expressing Privacy Considerations in AI Systems**](https://sagroups.ieee.org/2834/) — community work on privacy expressive formats that can inform the consent-receipt cross-walk. <!-- needs-research: confirm 2026 status. -->
- [**Trillian / Merkle-tree transparency-log primers**](https://transparency.dev/) — background on the chain-head anchoring pattern.
- [**OpenID Shared Signals Framework / CAEP implementer guide**](https://openid.net/wg/sse/) — the continuous-access-evaluation substrate referenced in revocation propagation.
- [**Linux Foundation — Keeping the Public Record**](https://www.linuxfoundation.org/research/keeping-public-record) — general treatment of public-record retention disciplines relevant to the audit plane's egress design. <!-- needs-research: confirm current revision, if any. -->
