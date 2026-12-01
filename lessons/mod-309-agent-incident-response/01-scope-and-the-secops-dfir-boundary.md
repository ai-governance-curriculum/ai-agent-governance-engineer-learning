# Scope and the SecOps / DFIR boundary

> **This chapter answers:** when a production agent misbehaves — a tool call that should not have fired, a payload that should not have left the tenant, a credential that is now in the wrong hands — what part of the response is *this role's* work, what part is the SOC's, and where is the handoff authoritative enough that neither side is quietly dropping evidence?

## Why a dedicated agent-incident plane

Agents fail in ways the general software / security incident process was not designed to detect. A traditional security operations centre (SOC) built on NIST SP 800-61 and ISO/IEC 27035 is organised around network intrusions, endpoint compromise, phishing, ransomware, insider threat — events that an EDR, a SIEM, and a DFIR team recognise. The SOC's tooling is excellent at these.

An agent incident looks different:

- The bytes on the wire are often legitimate. The MCP call is well-formed; the OAuth token is valid; the TLS is clean. The problem is that the *action is wrong for the context the agent should have inferred*.
- The compromising input is semantic, not syntactic. An indirect prompt injection in a retrieved document never trips a payload rule — it reads like a help article until the agent executes it.
- The attacker is sometimes the agent itself. A planner that drifts into an unauthorised sub-goal is not an intruder; it is a correctly-authenticated, correctly-authorised principal doing something nobody intended.
- The blast radius is a function of *delegation chain*, not network topology. A single compromised credential in a downstream agent can touch systems the original user never had access to.

Handing these to a SOC alone leaves half the response unowned. Handing them to a model-safety team alone leaves the identity, policy, and tool-fence response unowned. This module scopes the role of **agent-specific incident response** — the agent-governance plane that sits alongside the SOC, feeding the SOC agent-specific signal and owning the agent-governance artefacts (policy, tier, lifecycle, receipts, revocation) that the SOC does not touch.

The regulatory floor is not negotiable. Under [EU AI Act Article 73](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), the provider of a high-risk AI system must report serious incidents to the market-surveillance authority within statutory windows — immediately for widespread infringement, serious disruption of critical infrastructure, or death; 15 days for other serious incidents. <!-- needs-research: confirm the 2026-12 consolidated text of Article 73 reporting windows and the Commission implementing acts that may have adjusted the floor. The 15-day and shorter floors are the headline numbers; the exact triggers have been refined through implementing guidance. --> The organisation needs one function that can produce the report; this role is that function.

## The general incident-handling anchor

Agent incident response does not replace the organisation's incident process — it *plugs into it*. The anchor is [NIST SP 800-61 Rev. 3 (Computer Security Incident Handling Guide)](https://csrc.nist.gov/pubs/sp/800/61/r3/final) with the six-phase shape: **preparation → detection and analysis → containment, eradication, and recovery → post-incident activity**, iterated as needed. <!-- needs-research: confirm whether SP 800-61 Rev. 3 is the current revision in force as of 2026-12. The revision-3 draft was circulated; the final publication supersedes Rev. 2. --> [ISO/IEC 27035-1:2023](https://www.iso.org/standard/78973.html) provides the management-system equivalent (plan, detect, assess, respond, learn).

This module writes an **agent-specific adjunct** to that shape, not a replacement:

| Phase | General SOC/CSIRT work (SP 800-61 shape) | Agent-specific adjunct this role owns |
|---|---|---|
| Preparation | Runbooks, on-call, SIEM content, tabletop exercises | Tripwires from [mod-308](../mod-308-audit-attribution-and-action-receipts); revocation playbooks (ch 3); tier-locked containment DAG (ch 4); regression suites tied to [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) |
| Detection & analysis | EDR alerts, SIEM correlation, DFIR | Agent-incident taxonomy (ch 2); audit-trace / model / policy / tool-schema / guardrail diffs (ch 5); reproduction bundles from [mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md) |
| Containment / eradication / recovery | Network segmentation, endpoint quarantine, patch | Suspend agent, freeze MCP scope, drop sessions, raise tier lock, invoke deadman (ch 4); revocation propagation (ch 3) |
| Post-incident | Lessons-learned, SIEM content tuning | Post-mortem + CAP (ch 6); regulator package (ch 7); regression-fixture back-feed (ch 8); tier/lifecycle registry updates ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering), [mod-305](../mod-305-agent-lifecycle-governance)) |

The SOC stays in the left column. This role stays in the right column. The joint on-call rotation fires both when a tripwire opens an incident.

## Where SecOps / DFIR own the floor

The boundary this role respects — the SOC / CSIRT / DFIR peers own the following and this role does not re-own them:

- **Network and endpoint intrusion.** A compromised host that happens to run an MCP server is SOC/DFIR territory. This role owns the fence and the agent-side downstream propagation, not the host-image analysis.
- **Credential forensics.** Chain-of-custody for a stolen key, hash-matching against known-bad artefacts, binary analysis of a malicious implant. DFIR's standards ([ISO/IEC 27037](https://www.iso.org/standard/44381.html), [SWGDE](https://www.swgde.org/) best practices) are the authority. This role consumes the DFIR finding; it does not reproduce the finding.
- **Threat intelligence and attacker attribution.** CTI / IR analysts attribute campaigns, correlate TTPs, coordinate with law enforcement. This role contributes agent-side TTPs (OWASP Agentic AI taxonomy, [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md)); it does not do attacker attribution.
- **Business continuity and disaster recovery.** DR plans, RTOs/RPOs, major-incident coordination. The SRE / BCDR function owns these. This role contributes the agent-specific containment actions whose success/failure feeds DR status.
- **Executive and legal escalation under general cyber incident reporting.** [NIS2 Directive 2022/2555](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) incident reporting for essential / important services sits with the SOC and legal. This role contributes the agent-specific detail to that report.
- **Chain-of-custody preservation for law enforcement.** DFIR runs the evidence handling. This role produces the reproduction bundle ([mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md)) that can enter DFIR's custody chain; it does not run the custody chain.

## Where this role owns the floor

The agent-governance plane the SOC does not cover:

- **Agent-specific triage and routing** — recognising a jailbreak-mediated tool abuse versus a tool-supply-chain compromise versus a delegation-abuse case ([chapter 2](02-agent-incident-triage-and-routing.md)) and routing each to the right response path.
- **Identity revocation across the agent fence** — session, scope, and credential revocation propagated to IdPs, PDPs, and tool registries under the sub-1-second target ([chapter 3](03-caep-ssf-revocation-playbooks.md)). The SOC's SIEM does not know what "revoke scope on this MCP server" means; this role writes the playbook.
- **Agent-specific containment** — suspending an agent through the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)), freezing an MCP scope through the tool registry ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)), raising a tier lock ([mod-307 ch 7](../mod-307-agent-risk-classification-and-deployment-tiering/07-tier-change-gates-and-risk-register-handoff.md)), firing a deadman ([mod-306 ch 5](../mod-306-human-in-the-loop-and-delegation/05-deadman-switches-and-kill-switches.md)).
- **Root-cause analysis using agent-specific evidence** — audit/trace diffs, model-version diffs, policy-decision diffs, tool-schema diffs, guardrail-effectiveness deltas ([chapter 5](05-technical-rca-via-diffs.md)).
- **Agent-governance post-mortem and corrective-action plan** — the one document the governance council, the regulator, and the platform/product teams can each read ([chapter 6](06-post-mortem-and-cap-back-feed.md)), with back-feed to tier classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) and lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)).
- **Regulator-facing packaging under EU AI Act Article 73** and the OWASP Agentic AI threat-mitigations taxonomy ([chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md)).
- **Permanent regression fixtures** so the same exploit cannot re-land ([chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md)) — feeding the policy-regression suite ([mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) and the approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance)).

The deliverable discipline: everything in this column lands as a signed artefact in the audit plane from [mod-308](../mod-308-audit-attribution-and-action-receipts). An incident runbook that fires actions without producing receipts is a control gap, not a control.

## Two worked boundaries

### Boundary 1 — compromised MCP server

An MCP server (`mcp.example.com/banking`) is observed sending malformed TLS alerts and the DFIR team's initial analysis suggests a deployed binary has been tampered with.

- **SOC/DFIR owns:** host image forensics; binary analysis; attacker attribution; lateral-movement hypothesis; preservation of disk artefacts for evidence; remediation of the compromised host.
- **This role owns:** immediate scope freeze on the server's registry entry ([mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md)); session revocation for every agent holding a token with that MCP scope (ch 3); audit-query to enumerate the agent fleet calling that server over the exposure window ([mod-308 ch 6](../mod-308-audit-attribution-and-action-receipts/06-query-interfaces.md)); reproduction bundles for the agent sessions that interacted post-compromise; policy-regression fixture that denies calls to that MCP server pending re-attestation ([mod-305 ch 3](../mod-305-agent-lifecycle-governance/03-certification-and-attestation-gate.md)).
- **Handoff:** DFIR produces the compromise window (start, end, confidence). This role produces the agent-side exposure matrix (which agents, which sessions, which receipts) and the containment receipts. The joint report attaches both.

### Boundary 2 — prompt injection via retrieved document

A customer-service agent is observed executing a tool call that the user who initiated the session had no business authorising. Trace review shows an attacker-controlled document was retrieved into the agent's context window and contained an instruction that mimicked the agent's system prompt.

- **SOC/DFIR owns:** whether the document source itself is compromised; whether the user account has been phished; any lateral indicators.
- **This role owns:** the triage classification (indirect prompt injection via retrieved context, [chapter 2](02-agent-incident-triage-and-routing.md)); session revocation for the affected user and fleet; audit-trace diff showing the injection payload survived the content-input guardrail with a specific confidence score ([chapter 5](05-technical-rca-via-diffs.md)); the post-mortem; the OWASP crosswalk entry (LLM01); the regression fixture that adds the specific injection pattern to the guardrail suite and the policy fixture that denies the tool class the attacker reached ([chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md)).
- **Handoff:** DFIR provides whatever is known about the document's origin; this role owns everything downstream of the retrieval step.

In both cases the test oracle is simple: if the SOC's post-incident report can be filed without this role's artefacts, the agent-governance plane is paperwork. If it cannot, the plane is a control.

## Peer roles this module composes with

- **`ai-risk-engineer`** (peer, level 25). Owns the model-side evidence chain — the completion-span payloads ([mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md)), the jailbreak-classifier scores, the guardrail model deltas, the model-version drift analysis. This role writes the RCA skeleton; the risk engineer fills the model-side cells ([chapter 5](05-technical-rca-via-diffs.md)).
- **`agent-platform-engineer`** (peer, level 40). Owns the platform-side evidence chain — collector health, OTLP integrity, pipeline backpressure, deployment-rollout history, the actual runtime containment primitives (suspend agent, drop session) at the infrastructure layer. This role writes what containment the incident needs; the platform engineer runs the containment ([chapter 4](04-containment-composition-and-dependencies.md)).
- **SOC / CSIRT** (peers). As above. Joint on-call; shared ticket; agent-specific signal flows into the SOC's SIEM per the audit-plane handoff ([mod-308 ch 7](../mod-308-audit-attribution-and-action-receipts/07-peer-coordination-and-tier-incident-tie-in.md)).
- **Governance council / legal / compliance.** The audience for the post-mortem and the regulator package ([chapter 6](06-post-mortem-and-cap-back-feed.md), [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md)).
- **Product / engineering owners of the affected agent.** The audience for the CAP and the engineering actions that back-feed into the agent build.

## The incident record shape — one reference per incident

Everything downstream in this module hangs off a single incident record. The schema:

```yaml
incident_id: inc-2026-12-01-003
schema_version: "aicg.incident/1"
opened_at: 2026-12-01T10:43:14Z
opened_by: tripwire   # or user, soc, external-notice
severity: high        # low | medium | high | critical
incident_class: fence_excursion   # from ch 2 taxonomy
affected_agents:
  - id: billing-assist-01
    version: 2026.12.1
    tier_at_open: T2
affected_sessions:
  - sid: sess-7b2c9a3f1e
tripwire_refs:
  - tw-01HAZ...
source_record_refs:
  - pd-7c9d...              # policy-decision span
  - af-01HAZ...             # anomaly finding
  - rec-01HAZ...            # action receipt
boundary:
  soc_ticket: INC-2026-11021   # SOC SIEM ticket
  this_role_ticket: AICG-INC-2026-12-01-003
containment_refs: []        # populated as actions land, ch 4
rca_ref: null               # populated at ch 5
post_mortem_ref: null       # populated at ch 6
regulator_package_ref: null # populated at ch 7 if applicable
regression_fixture_refs: [] # populated at ch 8
closed_at: null
signature:
  alg: ES256
  kid: incident-mgmt-2026-11
  value: ...
```

Every chapter produces a specific field on this record. [Chapter 2](02-agent-incident-triage-and-routing.md) fills `incident_class` and `severity`. [Chapter 3](03-caep-ssf-revocation-playbooks.md) and [chapter 4](04-containment-composition-and-dependencies.md) fill `containment_refs`. [Chapter 5](05-technical-rca-via-diffs.md) fills `rca_ref`. [Chapter 6](06-post-mortem-and-cap-back-feed.md) fills `post_mortem_ref`. [Chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md) fills `regulator_package_ref`. [Chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md) fills `regression_fixture_refs`.

The record itself lives in the audit plane and participates in the hash chain from [mod-308 ch 3](../mod-308-audit-attribution-and-action-receipts/03-immutable-audit-logs.md). An incident whose record has not been signed-off by closure has an open CAP somewhere.

## Anti-patterns

- **"The SOC will deal with it."** The SOC does not read `gen_ai.*` spans, does not understand MCP scope, does not know what a tier is, and does not have authority over the lifecycle registry. Handing the whole response to the SOC produces a report that names the agent in passing and recommends "increase monitoring."
- **"The model-safety team will deal with it."** A model-safety team without identity, policy, and tool-fence authority can analyse the jailbreak but cannot stop its re-use. Containment requires this role's primitives.
- **"We'll stand up an agent SOC separate from the main SOC."** Two SOCs with overlapping scope produce boundary disputes and dropped incidents. One SOC, one agent-governance adjunct, one joint on-call.
- **"Agent incidents are rare; we'll handle each ad hoc."** Rare now, predictable soon. The regulatory floor (Article 73) and the OWASP Agentic AI threat catalogue assume you have a function. Standing one up during an incident is too late.
- **"The incident record lives in the ticketing system."** Tickets rotate, close, archive. The incident record lives in the audit plane with the receipts, bundles, and signatures. The ticket is a projection, not the source.
- **"Chain-of-custody is DFIR's problem; we don't need to preserve anything."** DFIR's evidence standards apply to the reproduction bundle the moment DFIR is in the loop. This role produces the bundle in the shape DFIR can consume ([mod-308 ch 4](../mod-308-audit-attribution-and-action-receipts/04-reproduction-bundles.md)).

## What this chapter does NOT cover

- **The specific agent-incident classes and how to triage them** — [chapter 2](02-agent-incident-triage-and-routing.md).
- **The revocation primitives themselves** — [chapter 3](03-caep-ssf-revocation-playbooks.md).
- **The containment DAG** — [chapter 4](04-containment-composition-and-dependencies.md).
- **The RCA diff vocabulary** — [chapter 5](05-technical-rca-via-diffs.md).
- **Post-mortem and CAP shape** — [chapter 6](06-post-mortem-and-cap-back-feed.md).
- **The regulator package** — [chapter 7](07-regulator-package-article-73-and-owasp-taxonomy.md).
- **Regression fixture back-feed** — [chapter 8](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md).

## Summary

- Agent incidents fail in ways the traditional SOC's tooling and training do not catch; a dedicated agent-governance incident response plane sits alongside the SOC, not instead of it.
- The anchor is [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) / [ISO/IEC 27035](https://www.iso.org/standard/78973.html); this module writes the agent-specific adjunct to each phase.
- The SOC retains network, endpoint, credential-forensics, CTI, BCDR, and law-enforcement handling. This role retains triage, revocation, containment, agent-specific RCA, post-mortem, regulator packaging, and regression back-feed.
- Every incident produces a single signed incident record in the audit plane; every chapter of this module fills a specific field on that record.
- The regulatory floor is [EU AI Act Article 73](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the provider must be able to produce a serious-incident report within statutory windows. This module is how.

Continue to [chapter 2](02-agent-incident-triage-and-routing.md) for the agent-incident taxonomy and the triage routing matrix.
