# The six-surface agent control plane

> **This chapter answers:** when we say "agent control plane", what are the surfaces, where do they meet, and which module in this track goes deep on each?

## Why six surfaces, not three and not twenty

Pick a published agent-governance reference — [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/), [Google's "Introduction to Google's Approach for Secure AI Agents"](https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/), the EU AI Act Article 14 / 15 / 72 / 73 cluster, or a vendor whitepaper from Okta Agent IQ or Microsoft Entra Agent ID — and the same concepts show up under different section headings. The headings differ; the concepts converge. This chapter uses a six-surface decomposition that is both small enough to carry in one slide and large enough that no load-bearing concept gets collapsed.

Three surfaces is too few: it collapses identity into authorization (and you lose the OAuth 2.1 non-human flow work), or it collapses audit into incident (and you lose the OpenTelemetry-GenAI schema work). Twenty surfaces is too many: it fragments the engineering contract and nothing stays coherent at a team-sized scope. Six is a defensible middle — each surface corresponds to a cohesive engineering substrate and a cohesive set of deliverables, each is testable in isolation, and each maps cleanly to at least one mid-module in the rest of this track.

The six surfaces:

1. **Identity** — *who or what is acting, with what assurance*
2. **Authorization** — *what are they allowed to do, right now, under what conditions*
3. **Tool use** — *what external effects can they reach, and have we vetted them*
4. **Lifecycle** — *how do they come into existence, change, and leave*
5. **Oversight / human-in-the-loop** — *when and how does a human intervene*
6. **Audit / incident** — *what happened, can we reproduce it, how do we respond*

Each surface owns a distinct failure mode. If you hear a story about a production-agent incident, you can almost always localise it onto one or two of these surfaces. "The agent authenticated as a service user and bypassed the per-end-user policy" is a *1 / 2* failure. "The agent called a tool we never approved" is a *3*. "The agent kept acting with a credential 90 days after the original human left" is a *4*. "The high-risk action went straight through with no approval" is a *5*. "Three weeks later, we cannot reconstruct what the agent actually did" is a *6*. Rehearsing this mapping is one of the cheapest exercises a governance team can run.

## Surface 1 — Identity

**Core question:** *Who or what is acting, and with what assurance?*

Agents are a stress test on identity architecture because the historical "human user with a session" mental model collapses. An agent is a **non-human principal** that may act on its own behalf (autonomous, no session), on a specific human's behalf (delegated, with a session context attached), or on behalf of a tenant / organisation (multi-tenant agent, scoping by tenant claim). The identity surface has to represent all three.

Concretely, this surface owns:

- **OAuth 2.1 flow selection** for agents — Client Credentials when the agent acts for itself, Token Exchange ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)) when the agent acts on behalf of a human or another agent, Device Grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)) for headless bootstrap, OIDC CIBA for delegated backchannel consent.
- **Sender-constraint primitives** — [DPoP (RFC 9449)](https://www.rfc-editor.org/rfc/rfc9449) and [mTLS (RFC 8705)](https://www.rfc-editor.org/rfc/rfc8705) — because bearer-token theft is the dominant agent-identity failure mode once tokens start moving through tool chains.
- **Dynamic Client Registration** ([RFC 7591](https://www.rfc-editor.org/rfc/rfc7591)) — because agent fleets can be large and provisioning clients by hand does not scale.
- **Workload attestation** — [SPIFFE / SPIRE](https://spiffe.io/docs/) for issuing SVIDs to agent workloads independent of the identity provider's human-oriented primitives.
- **JWT claim profiles** — what the access token must carry: `sub`, `act` / `may_act` for delegation chains, `scope`, `aud`, `cnf` for sender-constraint, custom claims for tenant / agent-fleet / blast-radius tier.
- **Assurance mapping** — how an issued agent credential sits against the [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) IAL / AAL / FAL rails, re-interpreted for machine identity.

Downstream module: **mod-302 — Non-Human Identity and OAuth 2.1 for Agents**.

Load-bearing threat taxonomy: [OWASP Non-Human Identities Top 10 (2025)](https://owasp.org/www-project-non-human-identities-top-10/).

## Surface 2 — Authorization

**Core question:** *What are they allowed to do, right now, under what conditions?*

Identity establishes a principal; authorization decides whether the principal's current request is allowed. For agents, this surface is harder than it is for humans for three reasons: *(a)* the set of possible actions is large and dynamically expanding as tools are added, *(b)* the agent's context (what the LLM just read, what the user's intent is) is a legitimate input to the decision but is adversarially manipulable, and *(c)* permissions change mid-task because of delegation, step-up, and continuous evaluation.

Concretely, this surface owns:

- **Model choice** — RBAC vs. ABAC vs. ReBAC vs. capability-based, and when to compose them. For most agents, the right answer is "ReBAC for the relationship graph the agent reads over, plus ABAC-gated capability tokens for the actions the agent takes."
- **Policy-as-code authoring** — [OPA / Rego](https://www.openpolicyagent.org/docs/latest/), [Cedar](https://docs.cedarpolicy.com/), [OpenFGA](https://openfga.dev/docs) / [SpiceDB](https://authzed.com/docs) (the [Google Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) shape).
- **Request-time expressivity** — [Rich Authorization Requests (RFC 9396)](https://www.rfc-editor.org/rfc/rfc9396) so the agent can request narrow, action-specific authorization instead of static scopes.
- **Step-up challenges** — [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470) — because high-blast-radius actions should trigger a fresh authentication event even mid-task.
- **Continuous evaluation** — [CAEP](https://openid.net/specs/openid-caep-specification-1_0.html) and the broader [Shared Signals Framework](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) so that session risk changes mid-task feed back into the authorization decision.
- **Zero-trust PDP / PEP split** — [NIST SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf). The agent-governance engineer authors policy that runs on the PDP; the platform engineer builds the PDP and the PEPs.
- **Policy-regression suite** — because policies that cannot be tested cannot be trusted. Golden-request / golden-decision fixtures per policy change.

Downstream module: **mod-303 — Authorization and Policy-as-Code for Agents**.

## Surface 3 — Tool use

**Core question:** *What external effects can they reach, and have we vetted the tools they reach for?*

An agent that only talks is a chatbot. An agent that *does* — reads data, writes data, calls external APIs, pays invoices — has a *tool surface*. That tool surface is distinct from the identity and authorization surfaces: a given identity may be allowed to call a tool (authorization says yes), but the *tool itself* may not be safe to call (schema-manipulable, source-untrusted, unobservable). The governance craft at this surface is not "decide whether a call is allowed"; it is "decide whether the tool is allowed to exist in the catalog at all, and if so, under which constraints."

Concretely, this surface owns:

- **MCP server registry + approval workflow** — the [Model Context Protocol](https://modelcontextprotocol.io/specification) is the emerging standard for exposing tools to LLM-driven agents. The governance engineer authors the intake rubric (who publishes this server, what is its supply chain story, what does it mutate, what does it read, does it reach PII), the approval workflow, and the revocation protocol.
- **MCP authorization flow** — [MCP Authorization](https://modelcontextprotocol.io/specification/basic/authorization) layers OAuth over MCP; the governance engineer writes the per-server authorization profile and the consent-receipt format.
- **Consent-receipt capture** — a structured artifact that records "end user A consented to agent B calling MCP server C with scope D at time T"; used in audit reconstruction.
- **A2A identity propagation** — the [Google Agent2Agent (A2A)](https://github.com/a2aproject/A2A) protocol — when one agent calls another, the delegation chain has to be preserved end-to-end (which claims propagate, which do not, how the second agent proves the chain).
- **Tool supply-chain assurance** — [NIST SP 800-204D](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf) — SBOM, provenance attestation, build-step verification for MCP servers and other tool implementations.
- **Agent-SDK governance review** — the SDKs that stand up agents ([Anthropic Claude Agent SDK](https://docs.anthropic.com/en/api/agent-sdk/overview), [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), [Google ADK](https://google.github.io/adk-docs/), [LangGraph](https://langchain-ai.github.io/langgraph/)) have very different defaults for how tool calls are authorised, logged, and interrupted. Each has to be reviewed and pinned to a governance profile before it is used in production.

Downstream module: **mod-304 — Tool-Use and Model Context Protocol (MCP) Governance**.

## Surface 4 — Lifecycle

**Core question:** *How does an agent come into existence, change over time, and leave?*

Lifecycle is the surface that most failing programs under-invest in because the identity and authorization surfaces feel more technically dense. The consequence is that the governance program accumulates *drift* — long-lived agent credentials belonging to a human who left, approved MCP servers whose maintainer disappeared, policy bundles whose associated agent was decommissioned months ago but the policy is still enforced on live traffic. The lifecycle surface is the housekeeping that keeps the first three surfaces honest.

Concretely, this surface owns:

- **Intake** — the standardised form that any proposed agent must fill out before a credential or a policy is issued. Shaped by [ISO/IEC 42005:2025 (AI Impact Assessment)](https://www.iso.org/standard/44545.html) so the analyst's first-draft impact assessment can be plugged in.
- **Certification / attestation gates** — the agent is not deployed until a named reviewer signs off on identity, policy, audit, and incident readiness.
- **Provisioning** — [SCIM 2.0 (RFC 7643 / 7644)](https://datatracker.ietf.org/doc/html/rfc7644) for pushing / pulling agent principals in and out of the directory.
- **Rotation** — credentials rotate on a defined schedule; the agent handles rotation gracefully; the governance engineer writes the rotation runbook.
- **Decommission** — explicit protocol: tokens revoked, SCIM entry retired, policy bundle removed, audit retention honoured, MCP consent receipts carried through the retention window.
- **Privacy-by-design defaults** — [GDPR Article 25](https://gdpr-info.eu/art-25-gdpr/) — the default agent should ship with the narrowest viable data access, the shortest viable retention, and the smallest viable logged-payload surface.

Downstream module: **mod-305 — Agent Lifecycle Governance**.

Load-bearing threat taxonomy: OWASP NHI Top 10 items on improper offboarding and over-privileged service accounts.

## Surface 5 — Oversight and human-in-the-loop

**Core question:** *When, and how, does a human get to intervene?*

The oversight surface is the one with the strongest direct regulatory handle in the current regime: [EU AI Act Article 14 (Human oversight)](https://artificialintelligenceact.eu/article/14/) is explicit about design-time obligations to enable human oversight of high-risk systems. For agents, "human oversight" is not a single primitive; it is a composed set of primitives.

Concretely, this surface owns:

- **Approval gates** — mid-workflow pauses on actions above a blast-radius threshold. Composed from Token Exchange + Step-Up + CIBA so the human approval can originate on a different channel from the agent's own identity.
- **Dual control** — two humans required for the highest-tier actions (paying over $N, deleting production data, modifying a security policy).
- **Override hierarchy** — who can cancel the agent's in-flight task, who can force a response, who can quarantine the agent.
- **Deadman / kill-switch design** — automatic pause triggers (budget exceeded, anomaly detected, rate-limit tripped) and the manual kill switch, including how the kill switch propagates through the tool gateway to actually stop in-flight tool calls.
- **Framework interrupt primitives review** — most agent SDKs ship a primitive for pausing and resuming a long-running workflow. The governance engineer reviews the per-framework primitive, pins a profile, and writes the integration against the organisation's human-approval channels.
- **Consent architecture** — how an end-user's consent to delegate is captured, how long it is valid, how it is revoked.

Downstream module: **mod-306 — Human-in-the-Loop, Consent, and Delegation**.

## Surface 6 — Audit and incident

**Core question:** *What happened, can we reproduce it, and how do we respond when it was bad?*

The audit and incident surface has a dual character. In the steady state, it is an engineering substrate: structured events emitted from the agent runtime, immutably stored, queryable. In the incident state, it becomes the only artifact standing between the governance program and a serious-incident regulatory submission.

Concretely, this surface owns:

- **Event schema** — [OpenTelemetry Semantic Conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) + the [GenAI events](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-events/) spec. The governance engineer pins a version, writes the per-agent extension schema (blast-radius tier, policy decision ID, consent-receipt ID), and ships the runtime emission contract.
- **Action receipts** — every mutating action gets a signed receipt binding model version + prompt hash + tool-output chain + policy decision ID + human-approval ID (if any) + delegation chain (JWT `act` / `may_act`). Receipts are the atomic unit of attribution.
- **Reproduction bundles** — given a receipt, can we reproduce the LLM step that generated it? The bundle includes the model snapshot pointer, the prompt, the context, the tool outputs, the policy decision.
- **Immutable audit logs** — write-once storage aligned to [EU AI Act Article 72 (Post-market monitoring)](https://artificialintelligenceact.eu/article/72/) retention expectations.
- **Incident triage playbooks** — the common agent-specific patterns (jailbreak-mediated tool abuse, indirect-prompt-injection-driven exfiltration, unauthorised-action chain, tool-supply-chain compromise) each with a standard triage shape.
- **Near-real-time revocation** — using CAEP / SSF to push revocation signals to agent fleets before a scheduled token refresh would catch them.
- **Serious-incident packaging** — [EU AI Act Article 73](https://artificialintelligenceact.eu/article/73/) shape.
- **Regression-fixture back-feed** — a confirmed incident becomes a policy-regression fixture so the same failure cannot ship again.

Downstream modules: **mod-308 — Audit, Attribution, and Agent Action Receipts** and **mod-309 — Agent-Specific Incident Response**.

## How the surfaces compose

The six surfaces are not independent — they compose into a canonical request flow. For any agent request:

1. **Identity (surface 1)** — the agent presents a credential; its principal, delegation chain, and sender-constraint are validated.
2. **Authorization (surface 2)** — the PDP evaluates the policy against the principal, the requested action, the tool, the context, and current CAEP signals. It returns Allow / Deny / Step-Up / Human-Required.
3. **Tool use (surface 3)** — if Allow, the tool call proceeds against an approved MCP server with a scoped authorization and a consent receipt.
4. **Oversight (surface 5)** — if Human-Required, the request pauses at an approval gate; the chosen approval primitive fires.
5. **Audit (surface 6)** — every step above emits structured events; the final action receipt binds them together.
6. **Lifecycle (surface 4)** — around all of this, the agent's existence is governed by intake / certification / rotation / decommission; the audit retention, the consent-receipt retention, and the regression-fixture retention all honour the agent's lifecycle state.
7. **Incident (surface 6)** — if any of the above fail or produce signal, the incident path is entered; revocation, triage, RCA, Article 73 packaging, regression back-feed.

Drawing this request flow once — and putting a surface label on every step — is one of the first deliverables of this role onto a new team. It is also the artifact you reach for every time a peer asks "whose problem is this?"

## Mapping surfaces to NIST AI RMF and ISO/IEC 42001

The surface decomposition is an engineering-side organisation. Regulators and auditors come in with a different vocabulary: NIST AI RMF uses GOVERN / MAP / MEASURE / MANAGE; ISO/IEC 42001 uses clause numbers and Annex A controls. Part of this role's permanent work is maintaining the crosswalk.

A compact first-pass crosswalk (fuller treatment lives in chapters 03 and 04):

| Surface | Primary NIST AI RMF alignment | Primary ISO/IEC 42001 alignment |
|---|---|---|
| 1. Identity | `GOVERN-1`, `GOVERN-3`, `MANAGE-2.1` | Clause 8 (operation), Annex A controls on AI-system access |
| 2. Authorization | `MANAGE-2.3`, `MEASURE-2.6` | Clause 8, Annex A access-control controls |
| 3. Tool use | `MAP-4`, `MANAGE-3`, `MEASURE-2.6` | Clause 8, Annex A on third-party / external component management |
| 4. Lifecycle | `GOVERN-4`, `GOVERN-5`, `MANAGE-4` | Clauses 7 (support), 8 (operation), 10 (improvement) |
| 5. Oversight / HITL | `GOVERN-2`, `MANAGE-2.3`, `MANAGE-4.1` | Clause 8, Annex A on human oversight |
| 6. Audit / incident | `MEASURE-2`, `MANAGE-4.1`, `MANAGE-4.3` | Clause 9 (performance evaluation), Clause 10 (improvement) |

The alignment is approximate — individual controls land in multiple places, and both frameworks ship revisions — but the crosswalk is defensible as a *reading* of the frameworks against the engineering surfaces this role owns.

## Summary

- The agent control plane decomposes into **six surfaces**: identity, authorization, tool-use, lifecycle, oversight/HITL, audit/incident.
- Each surface owns a cohesive engineering substrate, a cohesive deliverable set, and a cohesive failure mode you can localise incidents to.
- Each surface maps to a downstream module in this track (mod-302 through mod-309) and to a GOVERN / MAP / MEASURE / MANAGE cluster in NIST AI RMF and a clause set in ISO/IEC 42001.
- The surfaces *compose* into a canonical request flow — drawing that flow and labelling every step by surface is this role's first team-onboarding artifact.

Chapters 03 and 04 go deeper on the NIST AI RMF and ISO/IEC 42001 reads. Chapters 05 and 06 land the regulatory and security-baseline overlays. Chapter 07 closes with the engagement contract against peer roles.
