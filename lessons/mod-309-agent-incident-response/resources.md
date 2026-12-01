# Resources for mod-309-agent-incident-response

Curated, primary-source references for the module. Standards and primary documentation first; secondary materials after. Dates refer to the referenced publication revision; where a stable 2026 revision exists for a drifting specification, verify the revision in force at the time of reading and pin it in the organisation's incident playbook.

## Incident-handling baselines (chapter 1)

The general-incident-handling anchors this module writes an agent-specific adjunct to.

- [**NIST SP 800-61 Rev. 3 — Computer Security Incident Handling Guide**](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — the six-phase framework (preparation; detection and analysis; containment, eradication, and recovery; post-incident activity) this module composes with. <!-- needs-research: confirm Rev. 3 is the current publication in force as of 2026-12. -->
- [**NIST SP 800-184 — Guide for Cybersecurity Event Recovery**](https://csrc.nist.gov/pubs/sp/800/184/final) — complementary recovery-phase guidance; useful for the post-mortem and corrective-action framing.
- [**ISO/IEC 27035-1:2023 — Information security incident management — Part 1: Principles and process**](https://www.iso.org/standard/78973.html) — management-system framing composable with [ISO/IEC 27001](https://www.iso.org/standard/27001) Annex A.16.
- [**ISO/IEC 27035-2:2023 — Guidelines to plan and prepare for incident response**](https://www.iso.org/standard/78974.html) — the preparation discipline the drill cadence in chapters 3 and 4 operationalises.
- [**ENISA Guidelines on CSIRT maturity**](https://www.enisa.europa.eu/topics/incident-response) — the EU-side reference on incident-response-team practice. <!-- needs-research: confirm most recent 2026 maturity-framework revision. -->
- [**SANS Incident Handler's Handbook**](https://www.sans.org/white-papers/33901/) — secondary; useful for practitioner-level checklists complementing the NIST shape.

## Agent-specific threat vocabularies (chapters 2, 7)

The taxonomies this module cites for classification and regulator crosswalk.

- [**OWASP Agentic AI Security project**](https://owasp.org/www-project-agentic-ai-security/) — threat and mitigation catalog specific to agentic systems; the primary vocabulary for the chapter-7 regulator-package taxonomy entry. <!-- needs-research: confirm 2026-stable revision of the Agentic AI threat IDs and mitigation taxonomy. The project is actively publishing. -->
- [**OWASP Top 10 for Large Language Model Applications**](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — LLM01 (prompt injection), LLM06 (sensitive information disclosure), LLM08 (excessive agency) — the LLM-layer categories referenced across chapters 2 and 7.
- [**OWASP Non-Human Identity Top 10**](https://owasp.org/www-project-non-human-identities-top-10/) — NHI1 (improper offboarding), NHI7 (long-lived secrets) — the identity-layer categories referenced in impersonation (class 6) and delegation-abuse (class 7).
- [**MITRE ATLAS — Adversarial Threat Landscape for AI Systems**](https://atlas.mitre.org/) — attack-pattern reference; complements OWASP for TTP-level description.
- [**NIST AI 100-2 E2024 — Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf) — the formal taxonomy of ML attacks; useful for precise terminology in RCA records. <!-- needs-research: confirm the current published revision (the 2024 draft may have progressed to a 2025 or 2026 final). -->

## Continuous-access revocation substrate (chapter 3)

The near-real-time revocation primitives.

- [**OpenID Shared Signals Framework (SSF) 1.0**](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) — the transmitter/receiver/stream model, stream management API, delivery methods. <!-- needs-research: confirm 1.0 final publication status and specific receiver-conformance profiles in force at 2026-12. -->
- [**OpenID Continuous Access Evaluation Profile (CAEP) 1.0**](https://openid.net/specs/openid-caep-1_0.html) — `session-revoked`, `token-claims-change`, `credential-change`, `assurance-level-change`, `device-compliance-change` event shapes. <!-- needs-research: confirm 1.0 final status. -->
- [**OpenID RISC Profile 1.0**](https://openid.net/specs/openid-risc-profile-1_0.html) — Risk and Incident Sharing and Coordination events; parent family CAEP sits alongside. <!-- needs-research: confirm revision. -->
- [**RFC 8417 — Security Event Token (SET)**](https://www.rfc-editor.org/rfc/rfc8417) — the signed JWT envelope for every SSF / CAEP event.
- [**RFC 7515 — JSON Web Signature (JWS)**](https://www.rfc-editor.org/rfc/rfc7515) — the signing format SETs use.
- [**RFC 7519 — JSON Web Token (JWT)**](https://www.rfc-editor.org/rfc/rfc7519) and [**RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens**](https://www.rfc-editor.org/rfc/rfc9068) — the access-token shape SSF events revoke.
- [**RFC 7009 — OAuth 2.0 Token Revocation**](https://www.rfc-editor.org/rfc/rfc7009) and [**RFC 7662 — Token Introspection**](https://www.rfc-editor.org/rfc/rfc7662) — the OAuth-level revocation and introspection paths SSF sits on top of.
- [**RFC 8693 — OAuth 2.0 Token Exchange**](https://www.rfc-editor.org/rfc/rfc8693) — the `act` / `may_act` chain revocation must walk.
- [**RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)**](https://www.rfc-editor.org/rfc/rfc9449) — the `cnf.jkt` sender-constraint that makes DPoP-bound credential revocation effectively instant.
- [**RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens**](https://www.rfc-editor.org/rfc/rfc8705) — the mTLS-bound alternative to DPoP.
- [**RFC 9396 — OAuth 2.0 Rich Authorization Requests (RAR)**](https://www.rfc-editor.org/rfc/rfc9396) — `authorization_details` the scope-revocation events narrow.

## Policy and tool-fence substrates (chapters 4, 5, 8)

The primitives containment and fixture back-feed operate.

- [**Open Policy Agent (OPA) and Rego**](https://www.openpolicyagent.org/) — the policy substrate the policy-regression suite runs against. Chapter 8's Rego fixtures target this.
- [**AWS Cedar policy language**](https://www.cedarpolicy.com/en) — alternative policy substrate with similar fixture discipline.
- [**AWS Verified Permissions**](https://docs.aws.amazon.com/verifiedpermissions/) — managed Cedar-backed service.
- [**Model Context Protocol (MCP)**](https://modelcontextprotocol.io/) — the agent tool-call substrate the scope-freeze primitive targets. <!-- needs-research: confirm latest stable protocol version at 2026-12. -->
- [**SPIFFE and SPIRE**](https://spiffe.io/) — workload-identity substrate; SVID revocation complements the OAuth revocation path.
- [**NIST SP 800-204D — Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines**](https://csrc.nist.gov/pubs/sp/800/204/d/final) — the supply-chain discipline class-5 (tool-supply-chain compromise) incidents engage.
- [**CycloneDX**](https://cyclonedx.org/) and [**SPDX**](https://spdx.dev/) — SBOM formats referenced in the tool-schema diff for attestation gaps.
- [**in-toto**](https://in-toto.io/) and [**SLSA (Supply-chain Levels for Software Artifacts)**](https://slsa.dev/) — provenance frameworks for tool-attestation.

## EU AI Act and other regulatory anchors (chapters 1, 6, 7)

The regulatory floor the module satisfies.

- [**Regulation (EU) 2024/1689 — EU AI Act**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the risk-based regulation this module satisfies; specific articles referenced:
  - **Article 3(49)** — definition of serious incident.
  - **Article 12** — record-keeping requirement for high-risk systems.
  - **Article 19** — automatically generated logs retention floor.
  - **Article 49** — AI system registration and Unique Identification Code.
  - **Article 72** — post-market monitoring.
  - **Article 73** — serious incident reporting obligation and reporting windows.
  - **Article 79** — market surveillance measures against non-compliance.
  - <!-- needs-research: confirm 2026-12 consolidated text and any Commission implementing acts in force refining the Article 73 reporting template and windows. -->
- [**Commission Delegated and Implementing Acts under the AI Act**](https://digital-strategy.ec.europa.eu/en/policies/ai-act) — the detailed templates and procedural specifics the Article 73 projection targets. <!-- needs-research: confirm final published acts as of 2026-12. -->
- [**European AI Office**](https://digital-strategy.ec.europa.eu/en/policies/ai-office) — the Commission-level enforcement authority; relevant for general-purpose AI incidents escalating beyond national MSAs.
- [**GDPR — Regulation (EU) 2016/679**](https://gdpr-info.eu/) — specifically [**Article 33 (personal data breach notification)**](https://gdpr-info.eu/art-33-gdpr/) for the 72-hour reporting obligation when personal data is exposed; [**Article 34**](https://gdpr-info.eu/art-34-gdpr/) for data-subject notification.
- [**NIS2 Directive (EU) 2022/2555**](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) — incident-reporting obligations for essential and important entities; 24-hour early warning / 72-hour notification / 1-month final report cadence. <!-- needs-research: confirm the specific 2026-12 transposition status by Member State. -->
- [**DORA — Regulation (EU) 2022/2554 (Digital Operational Resilience Act)**](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) — financial-sector ICT incident reporting; relevant for tier-1 financial-services agents.
- [**HIPAA 45 CFR §164.308(a)(6) and §164.410**](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164) — US healthcare security-incident procedures and breach notification.
- [**MiFID II — Directive 2014/65/EU**](https://eur-lex.europa.eu/eli/dir/2014/65/oj) and sector-specific incident obligations.
- [**US SEC cybersecurity disclosure rules**](https://www.sec.gov/files/rules/final/2023/33-11216.pdf) — for publicly-listed providers, Item 1.05 of Form 8-K disclosure. <!-- needs-research: confirm 2026-12 reading of the final rule and its interaction with agent incidents. -->

## AI management, risk, and audit frameworks (chapters 1, 5, 6)

The management-system standards the incident response plugs into.

- [**ISO/IEC 42001:2023 — AI management system (AIMS)**](https://www.iso.org/standard/42001) — clauses 10 (nonconformity and corrective action) frame this module's CAP.
- [**ISO/IEC 42005:2025 — AI system impact assessment**](https://www.iso.org/standard/44545.html) — the intake shape the lifecycle-registry back-feed references; cross-cuts with [mod-305 ch 2](../mod-305-agent-lifecycle-governance/02-agent-registration-intake-iso-42005-shape.md).
- [**NIST AI Risk Management Framework (AI RMF 1.0)**](https://www.nist.gov/itl/ai-risk-management-framework) and the [**Generative AI Profile (NIST AI 600-1)**](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) — MANAGE cells are where incident-response and corrective-action artefacts land.
- [**NIST SP 800-53 Rev. 5 — Security and Privacy Controls**](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — specifically IR (Incident Response) family controls (IR-1 through IR-10) and AU (Audit and Accountability) which this module's receipts satisfy.
- [**ISO/IEC 27001:2022 — Information security management**](https://www.iso.org/standard/27001) — Annex A.5.24 to A.5.30 (incident management domain).
- [**AICPA SOC 2 Trust Services Criteria**](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services) — specifically CC7 (System operations) for incident detection and CC2 (Communication) for notification practices.

## Digital evidence and forensics (chapter 1 handoff)

The DFIR side of the SecOps boundary.

- [**ISO/IEC 27037:2012 — Guidelines for identification, collection, acquisition and preservation of digital evidence**](https://www.iso.org/standard/44381.html) — the evidence-handling discipline the reproduction bundle integrates with.
- [**ISO/IEC 27041:2015 — Investigative methods**](https://www.iso.org/standard/44405.html), [**27042:2015 — Analytical methods**](https://www.iso.org/standard/44406.html), [**27043:2015 — Investigation principles and processes**](https://www.iso.org/standard/44407.html) — the companion DFIR process standards.
- [**NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response**](https://csrc.nist.gov/pubs/sp/800/86/final) — practitioner-level DFIR integration; useful for understanding the SOC-side handoff.
- [**SWGDE (Scientific Working Group on Digital Evidence) Best Practices**](https://www.swgde.org/) — US-side evidence-handling practice.

## Observability and audit substrate (chapters 1, 5)

The audit-plane primitives the RCA and containment-receipt discipline operates on.

- [**OpenTelemetry Semantic Conventions for Generative AI**](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — the `gen_ai.*` vocabulary from [mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md) the audit-trace diff reads against.
- [**OpenTelemetry Protocol (OTLP)**](https://opentelemetry.io/docs/specs/otlp/) — the wire protocol for the trace stream.
- [**RFC 8785 — JSON Canonicalization Scheme (JCS)**](https://www.rfc-editor.org/rfc/rfc8785) — the canonicalisation discipline receipts and records use before signing.
- [**W3C Trace Context (Level 2)**](https://www.w3.org/TR/trace-context/) — `traceparent` and `tracestate` for cross-service correlation during RCA.
- [**sigstore / Rekor**](https://docs.sigstore.dev/logging/overview/) — the transparency-log substrate the audit-plane chain-head witness pattern composes with.

## Approval workflows and human-in-the-loop (chapters 4, 8)

The approval-gate substrate the approval-workflow fixture suite tests.

- [**EU AI Act Article 14 — Human oversight**](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the regulatory anchor for approval gates in high-risk systems.
- [**OAuth 2.0 Client-Initiated Backchannel Authentication (CIBA)**](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) — the backchannel-approval substrate for cross-modal approvals.
- [**RFC 9470 — OAuth 2.0 Step-Up Authentication Challenge Protocol**](https://www.rfc-editor.org/rfc/rfc9470) — the step-up primitive the approval gate leverages.

## Companion modules in this track

- [**mod-301 — Role, scope, and agent governance landscape**](../mod-301-role-scope-and-agent-governance-landscape).
- [**mod-302 — Non-human identity and OAuth 2.1 for agents**](../mod-302-non-human-identity-and-oauth-21-for-agents) — the identity substrate CAEP revocation propagates through.
- [**mod-303 — Authorization and policy as code**](../mod-303-authorization-and-policy-as-code-for-agents) — specifically [ch 8 (CAEP in policy)](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) and [ch 9 (policy-regression testing)](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md).
- [**mod-304 — Tool use and MCP governance**](../mod-304-tool-use-and-mcp-governance) — the MCP registry the scope-freeze primitive targets and the approval-workflow suite tests.
- [**mod-305 — Agent lifecycle governance**](../mod-305-agent-lifecycle-governance) — the registry the suspension and recovery flows run through.
- [**mod-306 — Human-in-the-loop and delegation**](../mod-306-human-in-the-loop-and-delegation) — the deadman switch and approval-gate primitives.
- [**mod-307 — Agent risk classification and deployment tiering**](../mod-307-agent-risk-classification-and-deployment-tiering) — the tier-lock primitive and the tier back-feed target.
- [**mod-308 — Audit, attribution, and agent action receipts**](../mod-308-audit-attribution-and-action-receipts) — the audit plane every receipt in this module lands in.
- [**mod-311 — Regulatory mapping for agents**](../mod-311-regulatory-mapping-for-agents) — the regulator-crosswalk the Article 73 projection sits inside.
- [**mod-312 — Cross-functional agent governance programme**](../mod-312-cross-functional-agent-governance-program) — the programmatic home of the joint on-call rotation.

## Peer-role references

- [**`agent-platform-engineer` learning track (level 40)**](../../../agent-platform-engineer-learning) — the peer running the runtime primitives (suspend, drain) and the pipeline integrity the audit-trace diff reads. <!-- needs-research: confirm track path when published. -->
- [**`ai-risk-engineer` learning track (level 25)**](../../../ai-risk-engineer-learning) — the peer running model-side evidence (classifier regressions, model-replay) and contributing diff 2 / diff 5. <!-- needs-research: confirm track path when published. -->
- [**`ai-infra-sre` learning track**](../../../ai-infra-sre-learning) — the peer operating the storage substrate that retains incident records. <!-- needs-research: confirm track path when published. -->

## Public post-incident writing and community material

Treat as secondary — practitioner writing and vendor post-incident reports useful for seeing the shape of the post-mortem in the wild. Prefer primary references above when they conflict.

- [**Google SRE Book — Managing Incidents**](https://sre.google/sre-book/managing-incidents/) and [**Postmortem Culture**](https://sre.google/sre-book/postmortem-culture/) — the blameless-post-mortem canon.
- [**Public LLM-incident writeups (industry)**](https://incidentdatabase.ai/) — the AI Incident Database as a community catalogue of agent-adjacent incidents. <!-- needs-research: confirm the current curator and coverage specifics as of 2026-12. -->
- [**Awesome-Postmortems**](https://github.com/danluu/post-mortems) — community collection; useful for comparing how different organisations shape timelines and lessons.
- [**OWASP LLM Applications Security Testing Guide**](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — practitioner-level testing patterns useful for the fixture back-feed. <!-- needs-research: confirm current revision. -->

## Templates and tooling

- [**OpenID SSF implementer guides**](https://openid.net/wg/sse/) — community implementer notes for standing up transmitters and receivers.
- [**Open Policy Agent — Policy testing**](https://www.openpolicyagent.org/docs/latest/policy-testing/) — the test framework the policy-regression fixtures run in.
- [**Cedar — Policy testing**](https://docs.cedarpolicy.com/) — the Cedar equivalent.
- [**GitHub Actions / GitLab CI**](https://docs.github.com/en/actions) — CI substrates for the fixture-runner in exercise-05.
