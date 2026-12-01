# mod-305-agent-lifecycle-governance: Agent Lifecycle Governance

> **Estimated effort:** 12 hours

## What this module teaches

Every other module in this track touches one surface of the agent control plane — identity (mod-302), authorization (mod-303), tool-use (mod-304), oversight (mod-306), tiering (mod-307), audit (mod-308), incident (mod-309). This module joins them on the time axis. From the moment someone requests a new agent to the moment that agent is retired and its last audit record is sealed, there is a lifecycle — a sequence of controlled gates each of which produces an artifact the next gate consumes.

The mistake this module exists to prevent is treating that lifecycle as an informal handoff — "someone wrote a design doc, someone opened a JIRA ticket, someone pushed the agent, someone forgot about it." Under that regime agents accumulate, overpermissioned identities outlive their creators, long-lived secrets sit in vaults, and decommission is a verbal assertion rather than a receipt-backed claim. The result is exactly the [OWASP Non-Human Identity Top 10 NHI1 Improper Offboarding](https://owasp.org/www-project-non-human-identities-top-10/) risk — and it is the single most common finding in post-incident reviews of agent fleets.

The module landed by this role is the **schema and gate contract** that makes the lifecycle inspectable: a registration form shaped like an [ISO/IEC 42005](https://www.iso.org/standard/44545.html) impact assessment, a certification gate with an explicit evidence contract, a production-readiness checklist with per-item teardown evidence, a [SCIM 2.0](https://datatracker.ietf.org/doc/rfc7644/)-backed propagation story that keeps the agent system-of-record authoritative, a credential-rotation discipline anchored on the [SPIFFE SVID](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/#spiffe-verifiable-identity-document-svid) 1-hour baseline, a decommission runbook whose evidence of teardown is auditable, and a privacy-by-design posture derived from [GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/).

## Learning objectives

- Design an agent-registration intake that lands on an ISO/IEC 42005-shape impact assessment — use-case description, data-flow map, capability-fence declaration, blast-radius estimate, operator / owner / escalation chain, retention policy, residency constraints.
- Design a certification / attestation gate — required evidence (safety eval from `ai-eval-engineer` at level 30, red-team findings from `ai-risk-engineer` at level 25, guardrail-effectiveness report, policy-regression suite output), review cadence, sign-off routing.
- Design the production-readiness checklist that gates deployment — non-human identity issued, policy bundle loaded, MCP servers approved, observability wired, incident playbook published, decommission runbook in place.
- Design SCIM 2.0 provisioning (RFC 7643 / RFC 7644) of agent identities into downstream SaaS — keeping the agent system-of-record authoritative so a decommission in the SoR propagates everywhere.
- Design credential-rotation discipline — short-lived tokens by default (SPIFFE SVID 1-hour lifetime as the baseline), long-lived secrets banned, break-glass credential storage policy; coordinate with OWASP NHI Top 10 improper-offboarding control.
- Design decommission / revocation — what to tear down when an agent is retired (OAuth client, SCIM accounts, MCP registry entry, policy bundle rules, audit retention transfer, model-garden assignment), with evidence of successful teardown.
- Encode GDPR Article 25 privacy-by-design defaults — data-minimisation in registration, purpose-binding in policy, retention caps in audit, default-deny on new data domains.
- Cite the boundary to `ai-governance-analyst` (level 15) — that peer owns the day-to-day intake processing and inventory maintenance; this role owns the schemas, gates, and attestation shape.

## Chapter index

1. [Lifecycle as a governance object and the peer boundary](01-lifecycle-as-governance-and-the-peer-boundary.md) — why lifecycle deserves its own module, the six lifecycle stages, where the governance-engineer line ends and the governance-analyst (level 15) line begins, GDPR Article 25 as the underlying posture.
2. [Agent registration intake: an ISO/IEC 42005-shape impact assessment](02-agent-registration-intake-iso-42005-shape.md) — the intake schema (use-case, data-flow map, capability-fence declaration, blast-radius estimate, operator / owner / escalation chain, retention, residency), the deny semantics on incomplete registration, the DPIA / AIA linkage.
3. [Certification and attestation gate: the evidence contract](03-certification-and-attestation-gate.md) — the four evidence artefacts (safety eval, red-team, guardrail-effectiveness, policy-regression), review cadence, sign-off routing, re-certification triggers.
4. [The production-readiness checklist](04-production-readiness-checklist.md) — the six items and their per-item evidence shape, the pre-production gate, the "nothing is ever skipped" discipline.
5. [SCIM 2.0 provisioning of agent identities](05-scim-2-0-provisioning-for-agent-identities.md) — RFC 7643 schema + RFC 7644 protocol for agents, the agent system-of-record as authoritative, propagation and failure modes, decommission propagation.
6. [Credential-rotation discipline and the break-glass policy](06-credential-rotation-and-break-glass.md) — short-lived tokens by default, SPIFFE SVID 1-hour baseline, long-lived-secret ban, break-glass storage and audit, OWASP NHI Top 10 improper-offboarding (NHI1).
7. [Decommission and revocation runbook](07-decommission-and-revocation-runbook.md) — the teardown contract (OAuth client, SCIM accounts, MCP registry entry, policy bundle rules, audit retention transfer, model-garden assignment), evidence of successful teardown, post-decommission audit retention.
8. [GDPR Article 25 privacy-by-design defaults in the lifecycle](08-gdpr-article-25-privacy-by-design-defaults.md) — data-minimisation in registration, purpose-binding in policy, retention caps in audit, default-deny on new data domains, how each lifecycle schema encodes the defaults.

## Structure

- `01-…md` … `08-…md`: lecture chapters.
- `exercises/`: per-objective exercise prompts.
- `labs/`: long-form hands-on labs (scaffolded).
- `quizzes/`: knowledge checks (scaffolded).
- `resources.md`: curated external references.

## How to study this module

Read the chapters in order. Chapter 1 fixes the vocabulary and the peer boundary — skipping it makes every later chapter read as prescription without context. Chapters 2 → 7 trace one agent from the day the use-case is proposed to the day the last log is sealed; each chapter's artefact feeds the next chapter's gate. Chapter 8 then reads back through those artefacts and marks every place GDPR Article 25 and the associated defaults are load-bearing.

After each chapter, run the matched exercise — exercise-01 against chapter 2, exercise-02 against chapter 3, exercise-03 against chapter 4, exercise-04 against chapter 5, exercise-05 against chapter 6, exercise-06 against chapter 7. The six exercises compose into the lifecycle slice of [project-302](../../projects/project-302-mcp-governance-and-lifecycle-stack-for-one-agent-fleet/).
