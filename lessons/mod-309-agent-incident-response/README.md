# mod-309-agent-incident-response: Agent-Specific Incident Response

> **Estimated effort:** 10 hours

## What this module teaches

Every preceding module in this track delivered a *standing* control — identity ([mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents)), authorisation ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)), tool fence ([mod-304](../mod-304-tool-use-and-mcp-governance)), intake ([mod-305](../mod-305-agent-lifecycle-governance)), human oversight ([mod-306](../mod-306-human-in-the-loop-and-delegation)), classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)), audit ([mod-308](../mod-308-audit-attribution-and-action-receipts)). This module is where those controls meet a **live incident** — a tripwire fires, a user reports an impossible action, an SOC alert names an agent, a regulator asks what happened — and where the role's remit shifts from writing policy to walking a response that an auditor, a regulator, and a product team can each act on.

The module's test oracle is harsh and simple: given a confirmed agent incident at 10:43 UTC, can the organisation (a) prove full containment by 10:50; (b) file the initial Article 73 projection by day 2 for critical infrastructure impact or day 10 / day 15 for lesser severities; (c) publish a post-mortem that reclassifies into the final OWASP Agentic AI taxonomy entry by day 14; and (d) produce regression fixtures that make the same exploit un-landable by CI build N+1? If yes, the role has delivered. If no, the preceding six modules were paperwork.

The regulatory anchor is [EU AI Act Article 73](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) (serious-incident reporting) composed with [Article 72](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) (post-market monitoring). The standards anchor is [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) (Computer Security Incident Handling) and [ISO/IEC 27035-1:2023](https://www.iso.org/standard/78973.html) — this module writes the *agent-specific adjunct* to those shapes, not a replacement. The near-real-time revocation substrate is [OpenID Shared Signals Framework and CAEP](https://openid.net/wg/sse/). The industry threat vocabulary is the [OWASP Agentic AI Security project](https://owasp.org/www-project-agentic-ai-security/) catalog.

The module delivered by this role is:

- A boundary document that names what SOC / CSIRT / DFIR own, what this role owns, and how the joint on-call routes.
- An agent-incident taxonomy — seven classes (jailbreak-mediated tool abuse, exfiltration via agent chain, unauthorised action chain, indirect prompt injection, tool-supply-chain compromise, agent impersonation, delegation abuse) — with a triage decision tree and routing matrix.
- A revocation-playbook pack — CAEP / SSF events, three revocation classes (session, scope, credential), end-to-end latency target sub-1 s, signed receipts, quarterly drill cadence.
- A containment DAG — five primitives (revoke, scope-freeze, suspend, tier-lock, deadman), dependency ordering, reconciliation query, explicit handling of partial containment.
- An RCA vocabulary — five diffs (audit/trace, model-version, policy-decision, tool-schema, guardrail-effectiveness) with peer-role ownership, one signed RCA record composing all applicable diffs.
- A post-mortem template with reader-annotated sections (council, regulator, engineering), CAP with `blocks_recovery` binding to the lifecycle registry, explicit back-feed to tier classification and lifecycle registry.
- A regulator package — EU AI Act Article 73 projection shape, OWASP Agentic AI taxonomy entry, chain-of-evidence from triage to final package.
- A regression-fixture back-feed — every confirmed exploit becomes a permanent, CI-blocking fixture in the policy-regression suite ([mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)) and the approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance)).

The peer boundaries are load-bearing: `agent-platform-engineer` (level 40) owns the platform-side evidence chain and the runtime containment primitives; `ai-risk-engineer` (level 25) owns the model-side evidence chain and the classifier regression; SOC / CSIRT / DFIR own the network, endpoint, credential-forensics, CTI, and BCDR response. This role owns the agent-governance artefacts and the joint accountability for the whole response producing one coherent, auditable record.

## Learning objectives

- Triage agent-specific incidents — jailbreak-mediated tool abuse, exfiltration via agent chain, unauthorised action chain, indirect-prompt-injection via retrieved context or tool output, tool-supply-chain compromise, agent impersonation, delegation-abuse by a downstream agent — and route them correctly against the general software / security incident process.
- Author near-real-time revocation playbooks using CAEP and the Shared Signals Framework — propagating session revocation, scope revocation, and credential revocation across identity providers, policy engines, and tool registries in under one second.
- Compose containment actions — suspend agent, freeze MCP scope, drop active sessions, raise tier lock, invoke deadman switch — and know the dependencies among them so a half-contained agent does not recover automatically.
- Conduct technical root-cause analysis using audit / trace diffs, model-version diffs, policy-decision diffs, tool-schema diffs, guardrail-effectiveness deltas — coordinating with `ai-risk-engineer` (level 25) on the model-side evidence chain and with `agent-platform-engineer` (level 40) on the platform-side chain.
- Write a post-mortem that a governance council, a regulator, and the agent-platform / product teams can each act on — feed the incident back into the tier classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) and the lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)) with a corrective-action-plan.
- Package the regulator-facing incident summary in the EU AI Act Article 73 serious-incident-report shape and in the OWASP Agentic AI threat-mitigations taxonomy.
- Turn every confirmed exploit into a permanent regression fixture in the policy-regression suite ([mod-303](../mod-303-authorization-and-policy-as-code-for-agents)) and the approval-workflow test suite ([mod-304](../mod-304-tool-use-and-mcp-governance)).
- Cite the boundary to SecOps / DFIR — SOC-side incident handling and forensics stay with that team; this role feeds agent-specific signal and owns the agent-governance artefacts.

## Chapter index

1. [Scope and the SecOps / DFIR boundary](01-scope-and-the-secops-dfir-boundary.md) — why agent incidents need a dedicated response plane; the NIST SP 800-61 Rev. 3 / ISO 27035 anchor; what SOC / CSIRT / DFIR own, what this role owns; the per-incident signed record every subsequent chapter fills.
2. [Agent-incident triage and routing](02-agent-incident-triage-and-routing.md) — the seven agent-incident classes with signal source, confirming evidence, OWASP mapping, and primary peer; the triage decision tree; the routing matrix; the signed triage receipt; re-classification discipline.
3. [CAEP and the Shared Signals Framework — revocation playbooks](03-caep-ssf-revocation-playbooks.md) — SSF / CAEP specification; three revocation classes (session, scope, credential); playbook shape; sub-1 s end-to-end latency; revocation receipts with per-receiver acks; quarterly drill cadence.
4. [Containment composition and dependencies](04-containment-composition-and-dependencies.md) — five primitives (revoke, scope-freeze, suspend, tier-lock, deadman); the canonical DAG; per-class profiles; the half-contained-agent failure mode and why order matters; the signed containment receipt with mandatory reconciliation.
5. [Technical RCA via audit, model, policy, tool-schema, and guardrail diffs](05-technical-rca-via-diffs.md) — five diff families; peer-role ownership (`ai-risk-engineer` model-side, `agent-platform-engineer` platform-side); the composite RCA record; reclassification; latency and quality targets.
6. [Post-mortem authoring and the corrective-action plan back-feed](06-post-mortem-and-cap-back-feed.md) — three readers in one document with reader-annotated sections; blameless framing as mechanical rule; CAP with `blocks_recovery` binding to the lifecycle registry; explicit back-feed to tier classification ([mod-307](../mod-307-agent-risk-classification-and-deployment-tiering)) and lifecycle registry ([mod-305](../mod-305-agent-lifecycle-governance)); timing targets.
7. [The regulator package — EU AI Act Article 73 and the OWASP Agentic AI taxonomy](07-regulator-package-article-73-and-owasp-taxonomy.md) — Article 73 statutory windows and content; the regulator-projection shape; supplementary and final reports; the OWASP Agentic AI taxonomy entry; chain-of-evidence from triage to final package; confidentiality and redaction.
8. [Regression fixture back-feed to the policy and approval-workflow suites](08-regression-fixture-back-feed-to-policy-and-mcp-suites.md) — why fixtures are the only durable fix; the two destination suites; per-class fixture mapping; fixture-authoring process; meta-fixtures; CI integration; shadow replay against production bundles.

## Structure

- `01-…md` … `08-…md`: lecture chapters.
- `exercises/`: one per objective — each produces an artefact (triage receipt, revocation playbook + drill receipt, containment-DAG runner, RCA record, regulator package projection, fixture PR) you can hand to an auditor.
- `labs/`: long-form hands-on labs (scaffolded).
- `quizzes/`: knowledge checks (scaffolded).
- `resources.md`: curated primary-source references.

## How to study this module

Read the chapters in order. Chapter 1 fixes the boundary so every later chapter can be about "what this role does" without re-litigating "what the SOC does." Chapter 2 names the taxonomy every subsequent chapter composes with. Chapters 3 and 4 are the acute-response pair — revocation plus containment DAG — and are the most time-sensitive artefacts. Chapter 5 is the technical investigation; chapter 6 packages it for three readers; chapter 7 projects the regulator-facing extract; chapter 8 closes the loop with the permanent fixture back-feed.

Each chapter has a matched exercise:

- [exercise-01 — agent incident triage and routing drill](exercises/exercise-01-agent-incident-triage-and-routing-drill.md) — classify a set of mixed-signal scenarios against the taxonomy, author the triage receipts, defend the routing decisions.
- [exercise-02 — CAEP and SSF revocation playbook authoring](exercises/exercise-02-caep-and-ssf-revocation-playbook-authoring.md) — author the three class-specific playbooks, run them against a staging SSF fleet, produce signed revocation receipts.
- [exercise-03 — audit / trace diff-based RCA drill](exercises/exercise-03-audit-trace-diff-based-rca-drill.md) — walk the five diffs on a provided incident reproduction bundle, produce the composite RCA record with peer contributions.
- [exercise-04 — post-mortem and EU AI Act Article 73 package authoring](exercises/exercise-04-post-mortem-and-eu-ai-act-article-73-package-authoring.md) — author the multi-reader post-mortem from the exercise-03 RCA, project the regulator package, produce the OWASP taxonomy entry.
- [exercise-05 — regression fixture back-feed to policy and MCP suites](exercises/exercise-05-regression-fixture-back-feed-to-policy-and-mcp-suites.md) — turn the exercise-04 CAP into permanent fixtures in the policy-regression suite and the approval-workflow suite; run CI; close the loop against a staged re-exploit attempt.

The five exercises compose into the incident-response slice of [project-301](../../projects/project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/), [project-302](../../projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/), and [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) end-to-end governance package.

## Peer boundary — what belongs here, what belongs elsewhere

The division is strict and encoded by artefact ownership:

- **This role writes:** the taxonomy, the triage decision tree, the revocation playbook, the containment DAG, the RCA vocabulary, the post-mortem template, the regulator projection, the fixture catalogue.
- **`agent-platform-engineer` (level 40) runs:** the OpenTelemetry collector, the orchestrator's suspend/drain primitives, the MCP registry's freeze primitive, the runtime that terminates sessions, the pipeline health that makes the RCA possible.
- **`ai-risk-engineer` (level 25) runs:** the classifier suite, the model-replay infrastructure, the model-side counterfactuals, the classifier-regression fixtures.
- **SOC / CSIRT / DFIR:** network and endpoint response, credential forensics, CTI, BCDR, chain-of-custody preservation, coordination with law enforcement.
- **Legal / compliance / DPO:** the regulator-facing legal relationship; GDPR Article 33 breach reporting; sectoral and jurisdictional crosswalks.

A failure mode this division prevents: a governance engineer writing orchestrator primitives (that is platform engineering); a platform engineer writing policy fixtures (those belong here); a risk engineer filing the Article 73 (that belongs here with legal review). The test: when something in this module reads as "write the shape, name the receipt, define the gate," it is this role's. When it reads as "configure the runtime, operate the pipeline, run the classifier," it is a peer's.
