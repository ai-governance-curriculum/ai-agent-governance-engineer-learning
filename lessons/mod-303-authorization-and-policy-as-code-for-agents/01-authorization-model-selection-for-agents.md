# Choosing the authorization model for an agent

> **This chapter answers:** when the design question on the table is *"what authorization model do we use?"*, how do you choose between RBAC, ABAC, ReBAC (Zanzibar), and a capability-model baseline for an agent that acts on behalf of a user with scopes that must narrow at every hop of a chain?

## Why model choice matters earlier for agents than it did for SaaS

The four authorization models — role-based (RBAC), attribute-based (ABAC), relationship-based (ReBAC), and capability-based — were argued over for human-facing SaaS for a decade and most teams landed on "RBAC with a few attribute overrides, good enough." For agents, "good enough" is not good enough. Three properties of agent authorization make the model choice load-bearing:

1. **The principal is a composite.** A request comes from *this specific agent instance, this specific version, acting on behalf of this specific user, in this specific session, under this specific operational tier*. The authorization decision has to see all of that or it cannot produce the right answer.
2. **Scopes narrow across a chain.** An agent calls a sub-agent; the sub-agent calls an MCP tool; the tool reads a document shared with a team. Every hop should *strictly reduce* the permission envelope. A model that cannot express "this agent in this chain can only do a subset of what the user authorised" cannot support the pattern at all.
3. **Resources are frequently shared or scoped to relationships.** Documents shared with collaborators, team-delegated inboxes, project-scoped resources — the authorizations users expect agents to inherit are relational, not role-flat.

The model you choose is the data structure the rest of the module writes against. Choose wrong and the policies in chapters 3–5 become either unreadable or incorrect.

## Model 1 — RBAC (role-based access control)

**Shape.** Subjects are assigned **roles**; roles are granted **permissions**; access is granted when a subject holds a role with the permission. Standardised in [ANSI INCITS 359-2004 (RBAC)](https://profsandhu.com/journals/tissec/ANSI+INCITS+359-2004.pdf) and NIST's work on the model.

**Example.**

```
alice has role "sales-manager"
role "sales-manager" has permission "quotes:write"
→ alice can write quotes
```

**Strengths.**

- **Readable.** A role is a noun you can put on an HR org chart. Humans understand "manager", "admin", "read-only analyst".
- **Enumerable.** You can list all subjects with a role and audit them.
- **Cheap at decision time.** One lookup: does this subject have a role with this permission?

**Weaknesses that matter for agents.**

- **Role explosion.** The moment permissions depend on more than the subject — resource owner, time of day, operational tier, agent fleet — you either invent a new role per combination ("sales-manager-us-east-tier-2-business-hours") or you leave RBAC behind.
- **No native concept of a composite principal.** RBAC says "subject X has role Y." Agents want "this agent on behalf of this user acting under this tier." You can shoehorn delegation into RBAC by introducing roles like "may-act-for-alice" but this is a hack, not a model.
- **No native concept of relationships.** "The document owner" is not a role; it is a relationship between a user and a document. RBAC has no vocabulary for that.

**When RBAC is the right answer for agents.** Low-stakes, static authorization surfaces where all the variability lives in *who the subject is* and nothing else. A read-only reporting agent that selects from a catalogue of pre-approved SQL views can live comfortably in RBAC. The moment anything about the resource, the session, or the delegation chain matters to the decision, RBAC is no longer load-bearing.

## Model 2 — ABAC (attribute-based access control)

**Shape.** Access is a function `decide(subject_attrs, action, resource_attrs, environment_attrs) → allow | deny`. Standardised in [NIST SP 800-162 (Guide to ABAC)](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-162.pdf). XACML is the original formal language for the model; [OPA / Rego](https://www.openpolicyagent.org/) is the modern pragmatic one; [AWS Cedar](https://www.cedarpolicy.com/) is the newer formally-verified one.

**Example.**

```
ALLOW action="quotes:write" IF
  subject.role == "sales-manager"
  AND subject.region == resource.owner_region
  AND environment.tier <= 2
  AND agent.fingerprint.version in approved_versions
```

**Strengths.**

- **Expressive.** Can encode "this agent, acting on behalf of this user, on this resource owned by this region, under this tier, during this session" in one rule.
- **Composable.** New attributes can be added without reshaping the rule corpus.
- **Native home for the composite agent principal.** `subject` becomes `{user, agent, session, tier, chain}` and every attribute is available to policy.

**Weaknesses.**

- **Query enumeration is hard.** "Which resources can Alice write?" is a question ABAC answers slowly (evaluate the policy over all resources) — ReBAC answers it fast.
- **Auditability depends on discipline.** Rego is a general-purpose language; it is easy to write policies that pass but do unexpected things in corner cases. This chapter's chapters 3 and 4 are about writing Rego and Cedar that resist that failure mode.
- **Attribute freshness is a hard problem.** Every attribute you depend on is a side-channel data commitment. If `subject.region` is cached, the policy is only as fresh as that cache.

**When ABAC is the right answer for agents.** Most of the time. Agent authorization decisions almost always depend on more than "who is the subject"; ABAC is the model that admits the full composite without contortion. **This module teaches Rego and Cedar as the two concrete ABAC substrates.**

## Model 3 — ReBAC (relationship-based access control, "Zanzibar")

**Shape.** Access is answered by graph queries over relationships: `user U has relationship R with object O`. Composition rules let `editor` imply `viewer`, `team:eng member` imply "has view access to any doc in team:eng", etc. Introduced by [Google's Zanzibar paper (USENIX ATC 2019)](https://research.google/pubs/pub48190/); open-source implementations include [OpenFGA](https://openfga.dev/) and [SpiceDB](https://authzed.com/spicedb).

**Example.**

```
# Relationships
user:alice     is owner    of document:q4-plan
user:bob       is viewer   of document:q4-plan
user:carol     is member   of team:eng
team:eng       is viewer   of document:q4-plan

# Composition
owner  implies editor
editor implies viewer
member of a team that is viewer   implies viewer
```

**Strengths.**

- **Natural fit for shared-resource authorization.** "Share this doc with that team", "the folder owner implies access to the files it contains", "this agent inherits view on everything its user's team can see" — these are relationships, not attributes.
- **Fast enumeration in both directions.** "Which users can read doc X?" and "Which docs can user Y read?" are first-class queries.
- **Scales to planet-scale.** Zanzibar's design target. OpenFGA and SpiceDB inherit the architecture.

**Weaknesses.**

- **The model is a graph, not a predicate.** Facts like "the current session is in step-up" or "the agent fleet version is approved" are not relationships; they are attributes. ReBAC typically composes with an attribute policy layer on top.
- **Writes are interesting.** Every "share" operation is a graph write that has to be consistent with the authorization tuples the system has already read (Zanzibar's `zookie` is the consistency primitive).
- **Identity propagation across an agent chain needs explicit modelling.** "This agent acts on behalf of this user" is a relationship you have to add to the model — it does not fall out of the usual document / team / folder vocabulary.

**When ReBAC is the right answer for agents.** When the resource topology is a graph — shared documents, collaborative projects, team-delegated inboxes, nested folders — and the authorization question is dominated by *which users / agents are related to this resource in what way*. Chapter 5 teaches the OpenFGA / SpiceDB model.

## Model 4 — capability-based access control

**Shape.** Access is granted by holding an unforgeable **capability** — a token that names an object and the operations permitted on it. There is no ambient authority: if you do not hold a capability for an object, you cannot act on it, regardless of your identity. Classic references: Dennis & Van Horn (1966), [Jonathan Shapiro's EROS work](https://srl.cs.jhu.edu/pubs/SRL2003-05.pdf), the SPKI / SDSI line.

**Example for agents.**

```
# RFC 8693 token-exchange result:
{
  "sub": "alice",
  "act": {"sub": "sales-agent-prod-i-04d"},
  "aud": "https://mcp.example.com/catalog",
  "scope": "catalog:read",
  "exp": 1733040000
}
```

That token is itself the capability. It names the object (`aud`), the operations (`scope`), and the holder (`act`); holding it is sufficient; the resource server does not consult an identity directory, only verifies the token.

**Strengths.**

- **No ambient authority.** The agent cannot "accidentally" do something — it can only do what its current capabilities say it can do.
- **Natural fit for narrowing across a chain.** Each hop mints a strictly narrower capability for the next hop. This is the OAuth 2.1 Token Exchange story from mod-302 chapter 3.
- **Revocable cleanly.** Revoke the capability; action becomes impossible.

**Weaknesses.**

- **Enumeration is harder.** "What can Alice do?" requires inspecting all her live capabilities — which may be distributed across many token stores.
- **Diffusion of authority if capabilities are passable.** A capability given to agent A that then passes it to agent B widens the effective authority unless the model also constrains passing. (Delegation grammar from mod-302 chapter 5 constrains this.)
- **Requires a trustworthy minting authority.** The AS has to be hardened to the OAuth 2.1 floor from mod-302.

**When the capability model is the right answer for agents.** As a **baseline** under everything else. OAuth 2.1 + token exchange is a capability system; the access token *is* a scoped, audience-bound, time-limited capability. The RBAC / ABAC / ReBAC decisions above are then decisions about *how the AS decides which capability to mint*, not about whether the capability substrate exists. Treat the capability layer as always-on and choose RBAC / ABAC / ReBAC *within it*.

## The composite agent principal

Every chapter in this module assumes the policy decision point can see a principal shaped like this:

```
principal := {
  user:    { sub, roles, attrs, tier, region },
  agent:   { id, name, version, deployment, fleet, fingerprint, tier },
  session: { id, started_at, step_up_status, ip, device_posture },
  chain:   [ act_hop_1, act_hop_2, ..., act_hop_n ],   # from RFC 8693 `act`
  purpose: "<RAR authorization_details purpose field>"  # from RFC 9396
}
```

Three load-bearing properties follow:

1. **The tier is a first-class dimension.** mod-307 introduces agent risk tiers; many policies in this module compare the agent's declared tier against the action's required tier. This is not an afterthought.
2. **The chain is a list, not a flat delegate.** `act[0]` is the user; `act[n]` is the current actor; everything between is the delegation path. Policies routinely test invariants on the chain (chapter 3).
3. **The purpose is explicit.** RFC 9396 Rich Authorization Requests (chapter 6) let the client declare *why* this request is being made. Purpose matters for narrow authorization — "read this document to summarise it for the user who owns it" is a different purpose from "read this document to post it to a Slack channel."

## Decision framework

Walk the question three times.

### Step 1 — Is the capability layer in place?

If OAuth 2.1 + Token Exchange + RFC 9068 JWT profile are not in place, nothing else works. This is the floor from mod-302. No model choice below helps if the capability layer is broken.

### Step 2 — What is the resource topology?

- **Flat catalogue** — a fixed set of named APIs or endpoints, few resources, little sharing. **RBAC is sufficient.** Example: "this agent can call three pre-approved read-only internal APIs."
- **Attribute-rich catalogue** — resources carry attributes the decision depends on (owner, region, classification, PII flag). **ABAC is the floor.** Example: "this agent can write quotes whose region matches the user's region, during business hours, under tier 2."
- **Graph of shared resources** — documents, folders, teams, inboxes, projects with inheritance and sharing. **ReBAC is the natural fit, overlaid with ABAC.** Example: "this agent can summarise any document that its user can view, including documents shared via a team."

### Step 3 — Is identity propagation across a chain meaningful?

If the agent can call sub-agents, you need a model that expresses "the sub-agent acting on behalf of the user". This is where **capability + ABAC** or **capability + ReBAC** become mandatory and pure RBAC breaks. The `act` chain from mod-302 chapter 5 is the data; the policy that reads it is the logic (chapter 3).

## Worked example — three authorization problems for one fleet

Consider *NimbusFinance* has three agents in production:

| Agent | What it does | Resource topology | Chain? | Chosen model |
|---|---|---|---|---|
| **RateQuoteAgent** | Reads from three pre-approved pricing APIs and returns a quote | Flat catalogue | No | **RBAC**: role `rate-quote-reader` → permissions `rates:read`, `products:read`. Over OAuth 2.1 capability substrate. |
| **UnderwritingAgent** | Reads the applicant's documents and scores risk; writes a decision scoped to the applicant's region and tier | Attribute-rich | Yes (receives a scoped token from the orchestrator) | **ABAC with capability baseline**: Rego policy reads `principal.user.region`, `resource.region`, `principal.chain`, `principal.agent.tier`. |
| **ClientInboxAgent** | Triages a shared team inbox; replies to emails when authorised by the inbox owner | Graph (users ↔ team ↔ inbox ↔ message) | Yes | **ReBAC with capability baseline**: OpenFGA model with `user`, `team`, `inbox`, `message`. ABAC overlay for tier/time. |

The right model is **not fleet-wide**. Three agents, three models, all over the same OAuth 2.1 capability floor. This is normal.

## Anti-patterns

- **"We'll just use RBAC and add attributes later."** You will discover the day before launch that you cannot express the policy the business signed off on. Pick ABAC or ReBAC the moment your decision depends on more than the subject.
- **"We'll put all the agent delegation into a role called `agent-acting-for-user`."** You are encoding a relationship (actor ↔ subject) as a role. The model will collapse the first time you have two sub-agents in a chain.
- **"The LLM will decide access at runtime."** No. The authorization decision has to come from a deterministic policy evaluated by a PDP. LLM output can be an *input* to the policy — a classified intent, a suggested purpose — but it must not be the decision. Chapter 2 (PDP / PEP split) makes this concrete.
- **"We'll use a different authorization system than our humans use."** Divergence between the human and non-human authorization substrates is the single most reliable source of over-permission incidents. The agent authorization model should live in the same PDP, with the same regression harness, as the human authorization model. Chapter 9 enforces this at the test-suite level.

## What this chapter does NOT cover

- **How to split PDP and PEP responsibilities (NIST SP 800-207)** — chapter 2.
- **How to write the Rego, Cedar, or OpenFGA that makes the choice concrete** — chapters 3, 4, 5.
- **How to minimise scope at request time (RAR)** — chapter 6.
- **How to elevate just-in-time for high-blast-radius actions** — chapter 7.
- **How to revoke under one second across the fleet (CAEP)** — chapter 8.

This chapter sets the vocabulary. Every subsequent chapter is a load-bearing layer built on top of it.

## Summary

- Four authorization models to carry into every agent design: **RBAC**, **ABAC**, **ReBAC (Zanzibar)**, and **capability**.
- The capability model (OAuth 2.1 + Token Exchange from mod-302) is the **baseline substrate** for every agent authorization decision — not an alternative to the others, a layer under them.
- Choose **RBAC** only for flat, static catalogues where the subject is the only variable.
- Choose **ABAC** when the decision depends on attributes of resource, session, chain, tier, purpose — the default for most non-trivial agents.
- Choose **ReBAC** when the resource topology is a graph (shared documents, teams, nested projects) — overlay with ABAC for session and tier.
- The composite agent principal is `{user, agent, session, chain, purpose}` — every model has to admit it, directly or through capability narrowing.
- Three agents in one fleet often land in three different models. This is normal.

Chapter 2 maps these choices onto the [NIST SP 800-207 Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) policy decision point / policy enforcement point split — the deployment shape that lets any of the four models be hot-reloadable, auditable, and fleet-wide.
