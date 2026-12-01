# Lifecycle as a governance object and the peer boundary

> **This chapter answers:** why does the agent lifecycle deserve its own module when every other module in this track already covers one surface of the control plane, what are the stages the lifecycle is actually made of, where does the governance-engineer line end and the governance-analyst (level 15) line begin, and which cross-cutting posture — GDPR Article 25 privacy-by-design — the rest of the module hangs from?

## Why lifecycle is its own governance object

The other modules in this track each govern one surface of an agent frozen at a point in time. [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents) governs the identity an agent *has*. [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) governs the authorization decisions an agent *receives*. [mod-304](../mod-304-tool-use-and-mcp-governance) governs the tool surface an agent *reaches for*. All three are important, and all three are static views.

An agent in a real fleet is not static. It is proposed, impact-assessed, certified, provisioned, deployed, operated for weeks or months with scopes changing and secrets rotating underneath it, eventually retired and (one hopes) actually torn down. The staleness of that last clause is the problem. Agents that are no longer operated but whose credentials still live — OAuth clients still issued, service accounts still provisioned to downstream SaaS, MCP registry entries still enabling tool calls, SPIFFE SVIDs still being minted — are the single most common finding when any serious audit arrives, and they are the first entry on the [OWASP Non-Human Identity Top 10](https://owasp.org/www-project-non-human-identities-top-10/) (`NHI1 Improper Offboarding`). An orphan identity that no engineer still owns is an identity nobody will notice getting misused.

The lifecycle module exists to make that failure mode impossible. It does so by promoting the lifecycle itself into a governance artefact — a schema with required stages, each stage producing evidence the next stage consumes, each stage with explicit entry and exit criteria, each stage reconciled against the register of live agents. Under this regime, "we offboarded the agent" is not an assertion; it is a bundle of signed teardown receipts whose absence blocks the lifecycle state transition.

## The six lifecycle stages

The entire module is organised against six stages. Learn the stages first; the chapters are each one stage viewed through the governance-engineer lens.

| # | Stage | Chapter | Artefact produced | Artefact consumed by next stage |
|---|-------|---------|-------------------|---------------------------------|
| 1 | **Registration** | [ch 2](02-agent-registration-intake-iso-42005-shape.md) | Signed ISO/IEC 42005-shape intake form with use-case, data-flow map, capability fence, blast-radius estimate, owner / escalation chain, retention, residency | Certification gate reads intake to pick its evidence contract |
| 2 | **Certification** | [ch 3](03-certification-and-attestation-gate.md) | Signed certification bundle: safety-eval report, red-team findings, guardrail-effectiveness report, policy-regression suite output | Production-readiness checklist reads certification bundle as evidence |
| 3 | **Production readiness** | [ch 4](04-production-readiness-checklist.md) | Checklist with six attached evidence items: NHI issued, policy bundle loaded, MCP servers approved, observability wired, incident playbook published, decommission runbook in place | SCIM provisioning reads the NHI claim and routes it to downstream SaaS |
| 4 | **Provisioning** | [ch 5](05-scim-2-0-provisioning-for-agent-identities.md) | SCIM push to every downstream SaaS target, plus a reconciliation receipt per target | Credential rotation schedule and audit stream read provisioning state |
| 5 | **Operation** (with rotation + break-glass) | [ch 6](06-credential-rotation-and-break-glass.md) | Running stream of short-lived credentials, the break-glass log, the rotation-SLA conformance report | Decommission reads the full set of credential surfaces to tear down |
| 6 | **Decommission** | [ch 7](07-decommission-and-revocation-runbook.md) | Teardown bundle: receipt per surface + residual audit retention record | Governance-analyst closes the inventory row |

Chapter 8 is not another stage — it is the privacy-by-design posture that cross-cuts every stage.

Three properties of this table matter. First, each stage produces evidence — a signed bundle, a receipt, a reconciliation — and each later stage consumes that evidence. Second, the transitions are gates: if the evidence is missing or stale, the next stage cannot start. Third, decommission's evidence is itself an artefact; it is not sufficient that an agent "stopped being deployed." A signed teardown bundle must land before an inventory row is closed.

## The peer boundary with `ai-governance-analyst` (level 15)

This is the single boundary that early agent-governance programmes get wrong most often. Confusing it means either (a) the governance engineer drowns in operational work the analyst should own, or (b) the analyst is given a schema they cannot shape and the inventory decays. Both are common; both are avoidable.

### The one-line division

- **This role (level 30) owns the schemas, the gates, and the attestation shape.** We decide what a registration record MUST carry, what a certification bundle MUST include, what a decommission receipt MUST sign over. We author the JSON Schema, the policy that encodes the gate, the test oracle that proves the gate works, and the rubric reviewers use. We update these artefacts when regulations, threats, or peer methodologies change.
- **`ai-governance-analyst` (level 15) owns the day-to-day intake processing and the inventory maintenance.** They take new intake forms, process them against the schemas we write, track status across the six stages, maintain the inventory row, flag drift (an agent operating past expiry, a credential past rotation SLA, a decommission that never produced its teardown bundle), and hand exceptions back to us or to peer roles.

The analogy is a law and a court clerk: the law says what a complete case file must contain; the clerk takes files all day, enforces completeness, flags anomalies, maintains the docket. Neither replaces the other.

### What belongs to each side — a concrete matrix

| Artefact or activity | Owner | Why |
|---|---|---|
| JSON Schema for the registration form | **Governance engineer (this role)** | Schema change has downstream effects on gates, enforcement, and auditor-facing exports. |
| Running the intake form through validation and routing it for review | **Governance analyst** | Repetitive; procedural; needs scale that a specialist-engineer role cannot provide. |
| Deciding what evidence a certification bundle must include | **Governance engineer** | Requires judgement about peer-role methodologies (ai-eval-engineer, ai-risk-engineer) and the threat model. |
| Chasing the ai-eval-engineer and ai-risk-engineer for the evidence | **Governance analyst** | Operational follow-up. |
| Signing the production-readiness checklist | **Governance engineer** | Accountability for the gate decision. |
| Running the status board that shows which agents are in which stage | **Governance analyst** | Inventory maintenance is their craft. |
| Authoring the decommission runbook template | **Governance engineer** | Schema and gate. |
| Executing the decommission runbook for a specific agent | **Governance analyst or the agent's operator team** | Instance-level execution against a known template. |
| Reviewing the teardown receipts and closing the inventory row | **Governance analyst** | Inventory maintenance. |
| Investigating when a teardown receipt is missing | **Both — analyst escalates to engineer** | Analyst flags; engineer decides if the schema needs tightening or the incident needs to open. |

If a given task reads as "produce or update a rule, a schema, a policy, a test oracle, or a cross-role contract," it belongs to this role. If it reads as "apply the existing schema to a specific agent and update the inventory accordingly," it belongs to the analyst. Instance-level exceptions escalate up; schema-level changes come down with a change log.

### What this boundary rules out

- A governance engineer should **not** be the daily intake-form reviewer. That is instance-level work the analyst owns. A governance engineer who becomes the bottleneck for intake has misdrawn the boundary.
- A governance analyst should **not** redesign the registration schema when they find a gap. That is schema-level work. The correct motion is to flag the gap to the governance engineer with a concrete case, and update the schema together.
- Neither role owns running the registry service or the SCIM connector — those are `agent-platform-engineer` (level 40) territory. We specify; they implement; the analyst operates against what they build.

## GDPR Article 25 as the underlying posture

Every chapter from here on makes design decisions. Those decisions are not ad-hoc. They sit on top of one durable regulatory anchor: [GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/), "Data protection by design and by default." Its two obligations shape the lifecycle:

- **Paragraph 1 (by design):** controllers must implement appropriate technical and organisational measures (data minimisation is specifically named) *at the time of determining the means of processing* — i.e., before the system is built — and continuously. In the lifecycle, this is why *registration* is the first governance gate rather than deployment: we fix minimisation and purpose binding before engineering code exists.
- **Paragraph 2 (by default):** controllers must ensure that *only personal data necessary for each specific purpose are processed by default*. The scope of collection, retention, accessibility, and distribution are all defaulted to the minimum. In the lifecycle, this is why every schema default is restrictive: new data domains are default-deny, retention has caps at the top of the file, broader scopes require explicit approval.

In lifecycle terms, Article 25 shows up as four recurring design defaults:

1. **Data minimisation in registration** — the intake form captures only the data domains the use-case requires, and a request to touch a new domain opens a new approval ([chapter 2](02-agent-registration-intake-iso-42005-shape.md), [chapter 8](08-gdpr-article-25-privacy-by-design-defaults.md)).
2. **Purpose binding in policy** — policy bundles encode purpose on every tool/scope grant, and a call outside purpose is denied at the PEP ([chapter 4](04-production-readiness-checklist.md) and the [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) policies it consumes).
3. **Retention caps in audit** — every audit stream has a declared retention and an expiry, and the decommission runbook explicitly transfers residual retention under a documented legal basis ([chapter 7](07-decommission-and-revocation-runbook.md)).
4. **Default-deny on new data domains** — an agent certified against data domains {A, B} cannot touch domain C until the intake form is re-approved and the policy reloaded ([chapter 3](03-certification-and-attestation-gate.md), [chapter 8](08-gdpr-article-25-privacy-by-design-defaults.md)).

Those four defaults are not recapitulated in every subsequent chapter — they are baked in. Chapter 8 reads back through every chapter's schema and marks the specific fields that satisfy each default, so that a DPO or auditor can read one chapter to find the evidence they need.

A note on adjacent instruments: GDPR Article 35 (Data Protection Impact Assessment) is the specific risk-assessment document for high-risk processing; EU AI Act Article 27 specifies a Fundamental Rights Impact Assessment for certain high-risk AI systems; [ISO/IEC 42005](https://www.iso.org/standard/44545.html) specifies an AI impact assessment shape that composes neatly with both. The intake form in [chapter 2](02-agent-registration-intake-iso-42005-shape.md) is deliberately a *shape* that can satisfy all three, because the shortest path to compliance for an organisation subject to multiple regimes is a single assessment that is field-by-field crosswalked, not parallel assessments that drift.

## The lifecycle status model

Operationally the six stages are reflected in a status-machine on each inventory row. A minimal status model — the governance analyst maintains it; the governance engineer defines it:

```
    proposed  --->  registered  --->  certified  --->  production-ready
                                                         |
                                                         v
                                   decommissioning <--- live
                                             |
                                             v
                                   decommissioned (archived)
```

Mandatory invariants on this graph:

- `proposed → registered` requires a complete, signed intake form (chapter 2).
- `registered → certified` requires the four evidence artefacts and the sign-offs (chapter 3). Certification carries an explicit expiry.
- `certified → production-ready` requires the six checklist items (chapter 4). No item may be skipped; "will backfill" is not an accepted state.
- `production-ready → live` requires completed SCIM reconciliation across all targets (chapter 5) and the first rotation window to have completed without finding (chapter 6).
- `live → decommissioning` is triggered by owner request, expiry without renewal, or incident-mode escalation (mod-309).
- `decommissioning → decommissioned` requires the teardown bundle with a receipt per surface (chapter 7).

A state transition without its signed evidence is a finding, not a status change. The analyst detects the finding; the engineer decides whether to tighten the schema.

## A worked lifecycle — in one sentence per stage

Take one running example to carry into every later chapter — a fictional customer-billing-assistant agent, `billing-assist-01`, owned by the finance-engineering team, calling an internal pricing API and the Stripe MCP server governed in [mod-304 chapter 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md).

1. **Registration.** Finance-eng files the ISO/IEC 42005-shape intake; purpose `customer-billing-support`; data domains `customer_billing_metadata`; blast-radius estimate `tier-2`; escalation chain `finance-eng-oncall → director-finance-eng → DPO`; retention `30 days operational, 2 years audit`; residency `US + EEA`.
2. **Certification.** ai-eval-engineer delivers `evals/billing-assist-01/safety-20261115.json`; ai-risk-engineer delivers `redteam/billing-assist-01/20261116.json`; guardrail-effectiveness report `guardrails/billing-assist-01.json`; policy-regression output `policy-regression/billing-assist-01.xml`.
3. **Production readiness.** SPIFFE SVID `spiffe://corp.example.com/billing-assist-01`, policy bundle `bundles/billing-assist-01@v3`, MCP approvals `stripe-billing-mcp`, OTel-GenAI stream → `audit-genai-stream`, playbook `playbooks/billing-assist-01.md`, decommission runbook `decommission/billing-assist-01.md`.
4. **Provisioning.** SCIM push to `Snowflake`, `Looker`, `Slack-finance`, `Zendesk-finance`; reconciliation receipt per target.
5. **Operation.** SVIDs rotating every 1 hour; ChaCha-Poly token-exchange audience bound; policy bundle hot-reloaded on scope diff; break-glass used once (emergency refund on 2026-12-11) with full `break-glass.jsonl` entry and post-event review.
6. **Decommission (hypothetical).** On retirement: OAuth client deleted, SCIM `DELETE /Users/{agent}` to each target with receipts, MCP registry entry archived, policy bundle rules removed, audit retention transferred with lawful-basis annotation, model-garden assignment released.

We will refer back to `billing-assist-01` in every later chapter.

## Anti-patterns

- **"We'll onboard agents the same way we onboard microservices."** Microservices rarely need an impact assessment, purpose binding, or a certified safety-eval before deployment. Agents do. A microservice intake form does not have fields for `data_domains`, `blast_radius_tier`, `escalation_chain` — an agent intake form must.
- **"Decommission is just deleting the OAuth client."** The OAuth client is one surface. SCIM accounts, MCP registry entries, policy rules, audit retention records, and model-garden assignments are each separate surfaces. Each requires its own teardown receipt. [Chapter 7](07-decommission-and-revocation-runbook.md) is the complete list.
- **"The governance analyst wrote the registration schema."** If the analyst is writing or changing the schema, they are doing the engineer's job and the inventory will drift the next time regulations change. Analysts flag gaps; engineers change schemas.
- **"GDPR Article 25 is legal's problem."** Article 25 is specifically "appropriate technical and organisational measures" — that is engineering language. Legal interprets the outcome; this role designs the controls that satisfy it.
- **"We'll do SCIM when we scale."** Without SCIM at onboarding you cannot propagate a decommission at offboarding. You will miss accounts. See OWASP NHI Top 10 NHI1 `Improper Offboarding`.

## What this chapter does NOT cover

- *The intake form itself* — [chapter 2](02-agent-registration-intake-iso-42005-shape.md).
- *What evidence a certification bundle must contain* — [chapter 3](03-certification-and-attestation-gate.md).
- *The six items on the pre-production checklist* — [chapter 4](04-production-readiness-checklist.md).
- *How SCIM propagates and how reconciliation works* — [chapter 5](05-scim-2-0-provisioning-for-agent-identities.md).
- *Credential rotation, the SPIFFE SVID baseline, and break-glass storage* — [chapter 6](06-credential-rotation-and-break-glass.md).
- *The teardown runbook surface-by-surface* — [chapter 7](07-decommission-and-revocation-runbook.md).
- *Every place GDPR Article 25 is load-bearing in the artefacts above* — [chapter 8](08-gdpr-article-25-privacy-by-design-defaults.md).

## Summary

- The lifecycle is itself a governance object. Treating it as an informal handoff produces orphan identities, overpermissioned agents, and the OWASP NHI Top 10 NHI1 improper-offboarding failure.
- Six stages — registration, certification, production-readiness, provisioning, operation, decommission — each produce evidence the next stage consumes. State transitions without evidence are findings, not progress.
- This role (level 30) owns the schemas, gates, and attestation shape. `ai-governance-analyst` (level 15) owns intake processing and inventory maintenance. The split is "law and clerk," not "architect and junior engineer."
- GDPR Article 25 is the cross-cutting posture. Four defaults — data minimisation in registration, purpose binding in policy, retention caps in audit, default-deny on new data domains — are baked into every chapter's schema, and chapter 8 reads them back explicitly.
- `billing-assist-01` is the running example carried through chapters 2–7.

Continue to [chapter 2](02-agent-registration-intake-iso-42005-shape.md) for the registration intake form — the first gate.
