# mod-303 — Authorization and Policy-as-Code for Agents

> Third module of the AI Agent Governance Engineer track. Builds on the identity substrate established in mod-302 and establishes the authorization plane: model selection, PDP / PEP split from NIST Zero Trust, OPA / Rego and AWS Cedar policy authoring, OpenFGA / SpiceDB ReBAC for the graph of shared resources, request-time scope minimisation with RFC 9396 RAR, just-in-time elevation with RFC 9470 step-up, continuous revocation with CAEP / Shared Signals, a policy-regression suite that catches drift before rollout, and the peer boundary with `agent-platform-engineer` who operates the PDP service.

**Estimated effort:** 16 hours

## Learning objectives

By the end of this module you should be able to:

- Choose between RBAC, ABAC, ReBAC (Zanzibar), and a capability-model baseline for an agent's action-authorization surface — reasoning about which fits an agent that acts on behalf of a user with narrowing scopes across a chain.
- Author OPA / Rego policies that express 'this agent, acting on behalf of this user, on this resource, for this purpose, in this session, under this tier' — using the policy decision point / policy enforcement point split from NIST SP 800-207 Zero Trust Architecture.
- Author Cedar policies for the same decisions and compare with Rego on expressibility, performance, and auditability — knowing when AWS Verified Permissions or Permit.io is the right managed substrate.
- Author OpenFGA / SpiceDB (Zanzibar-inspired) models for ReBAC scenarios that agents frequently produce — shared documents, team-delegated inboxes, project-scoped resources — and model identity propagation across an agent chain.
- Engineer scope minimisation at request time — RFC 9396 Rich Authorization Requests encoding the smallest sufficient set of permissions, token audience narrowing per downstream call, drop-unused-scope reclamation.
- Engineer just-in-time elevation with RFC 9470 Step-Up Authentication for high-blast-radius actions — composing with the human-in-the-loop primitives taught in mod-306.
- Engineer continuous access evaluation (CAEP) signals into the authorisation plane — session revocation, scope revocation, role change propagating under one second across the agent fleet.
- Author a policy-regression test suite that catches policy drift — golden tests, must-deny tests, must-allow tests, and a replay harness that re-evaluates policy against a corpus of historical agent requests before rollout.
- Cite the boundary to `agent-platform-engineer` (level 40) — this role writes the policy bundle and regression suite; that peer operates the PDP service, hot-reloading, and multi-region replication.

## Chapters

1. [`01-authorization-model-selection-for-agents.md`](01-authorization-model-selection-for-agents.md) — RBAC / ABAC / ReBAC / capability choice framework; the composite agent principal; a worked example that lands three agents in three different models over one capability floor.
2. [`02-pdp-pep-split-for-the-agent-plane.md`](02-pdp-pep-split-for-the-agent-plane.md) — NIST SP 800-207's PDP / PEP / PIP / PAP roles; the canonical PDP input schema; obligations grammar; multiple PEPs, one PDP; fail-closed discipline.
3. [`03-opa-rego-policies-for-agents.md`](03-opa-rego-policies-for-agents.md) — package layout for an agent policy bundle; a complete Rego policy that encodes the composite principal; delegation-chain invariants; the explicit-deny vs default-deny pattern; the `opa check --strict` discipline.
4. [`04-cedar-and-managed-substrates.md`](04-cedar-and-managed-substrates.md) — Cedar schema, entity parentage, `advice`; side-by-side with Rego on expressibility, performance, auditability, analysability, operability; when AWS Verified Permissions or Permit.io is the right substrate; the Cedar ReBAC gap.
5. [`05-openfga-and-rebac-for-agent-chains.md`](05-openfga-and-rebac-for-agent-chains.md) — Zanzibar model (types, relations, userset rewrites, tuples); worked OpenFGA DSL for docs, team inboxes, and projects; identity propagation patterns A/B/C with pattern C recommended; ReBAC + ABAC composition.
6. [`06-scope-minimisation-and-rar.md`](06-scope-minimisation-and-rar.md) — RFC 9396 Rich Authorization Requests; authoring the RAR type catalogue; static-scope vs RAR side-by-side; composition with RFC 8707 resource indicators and RFC 8693 token exchange; drop-unused-scope reclamation pipeline.
7. [`07-just-in-time-step-up-authentication.md`](07-just-in-time-step-up-authentication.md) — RFC 9470 step-up handshake and WWW-Authenticate challenge; the step-up matrix as a per-fleet policy artifact; `acr` / `amr` / `auth_time` reading; composition with CIBA, mod-306 human-in-the-loop, and incident-mode tightening.
8. [`08-caep-and-continuous-access-evaluation.md`](08-caep-and-continuous-access-evaluation.md) — Shared Signals Framework and CAEP event catalogue; SET on the wire; the PDP data-table integration; one-second propagation SLO; degraded-mode policy; RAR-entry revocation with custom event types.
9. [`09-policy-regression-testing.md`](09-policy-regression-testing.md) — unit tests (Rego, Cedar, OpenFGA), golden must-allow / must-deny corpora, integration scenarios for step-up / RAR / CAEP, replay against historical traffic with flip categorisation, formal analysis in Cedar, CI pipeline shape, shadow-mode rollout.
10. [`10-peer-boundary-with-agent-platform-engineer.md`](10-peer-boundary-with-agent-platform-engineer.md) — the RACI matrix across the authorization plane; the five handoff artifacts (signed bundle, changelog, regression report, input-contract declaration, obligation vocabulary); the four SLOs the peer returns; shared concerns around incident, data-tables, observability.

## Exercises

- [`exercises/exercise-01-rbac-abac-rebac-capability-model-choice-drill.md`](exercises/exercise-01-rbac-abac-rebac-capability-model-choice-drill.md) — pick the authorization model for four heterogeneous agent fleets at *NimbusFinance*, with a per-fleet justification memo; 2 h.
- [`exercises/exercise-02-opa-rego-policy-for-agent-on-behalf-of-user.md`](exercises/exercise-02-opa-rego-policy-for-agent-on-behalf-of-user.md) — author a runnable OPA / Rego bundle for `underwriting:write_decision` with a must-allow / must-deny corpus; 3 h.
- [`exercises/exercise-03-cedar-policy-authoring-and-rego-compare.md`](exercises/exercise-03-cedar-policy-authoring-and-rego-compare.md) — port the Rego bundle to Cedar; write a substrate-comparison memo across Rego / Cedar / AVP / Permit.io; 3 h.
- [`exercises/exercise-04-openfga-rebac-model-for-agent-chains.md`](exercises/exercise-04-openfga-rebac-model-for-agent-chains.md) — author an OpenFGA model for docs, team inboxes, and projects with a test harness that catches the chapter-5 anti-patterns; 3 h.
- [`exercises/exercise-05-rfc-9396-rich-authorization-requests-drill.md`](exercises/exercise-05-rfc-9396-rich-authorization-requests-drill.md) — author the RAR type catalogue and the end-to-end narrow-authorization flow with a side-by-side vs static scopes; include the reclamation pipeline; 2 h.
- [`exercises/exercise-06-caep-shared-signals-revocation-wire.md`](exercises/exercise-06-caep-shared-signals-revocation-wire.md) — wire a thin SSF receiver into the Rego bundle; measure end-to-end revocation latency against the one-second SLO; author the integration-test entries for chapter 9's regression suite; 3 h.

## Resources

External references — primary standards first, vendor materials called out explicitly — are curated in [`resources.md`](resources.md).

## Structure

- `01-…md` … `10-…md`: lecture chapters.
- `exercises/`: per-exercise prompts (solutions live in the paired solutions repo).
- `labs/`: long-form hands-on labs (populated by subsequent autonomous cycles).
- `quizzes/`: knowledge checks (populated by subsequent autonomous cycles).
- `resources.md`: external references.
