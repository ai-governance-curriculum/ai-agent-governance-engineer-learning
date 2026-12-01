# OpenFGA / SpiceDB ReBAC models for agent chains

> **This chapter answers:** when the resource topology is a graph of shared documents, team-delegated inboxes, and project-scoped folders — the exact topology agents are forever asked to summarise, triage, and act on — how do you model it in [OpenFGA](https://openfga.dev/) or [SpiceDB](https://authzed.com/spicedb) (both Zanzibar-inspired), and how does the identity of an agent *acting on behalf of* a user propagate across a delegation chain so the ReBAC decision stays correct hop by hop?

## Why ReBAC, specifically for agent resources

Humans create and share resources in graphs. Alice owns the Q4 planning doc; she shares it with the Sales Eng team; Bob is in Sales Eng; the agent summarises the doc for Bob. None of that is a role; all of it is a relationship. A pure ABAC policy would require Alice's share to be re-encoded as an attribute on the doc every time the share topology changes, and every policy that reads the doc would need to reason over that attribute manually.

[Google's Zanzibar paper (USENIX ATC 2019)](https://research.google/pubs/pub48190/) is the canonical ReBAC design: authorization is a graph of **tuples** (`object#relation@subject`), composed with **userset rewrites** that let one relation imply another. [OpenFGA](https://openfga.dev/docs/concepts) and [SpiceDB](https://authzed.com/docs/spicedb/concepts/datamodel) are the two production-grade open-source implementations; they differ in syntax but share the model.

For agents, ReBAC answers three questions ABAC does not answer well:

1. **"Can this agent read this specific resource, inheriting permissions from its user's relationships?"** — fast, one check.
2. **"Which resources can this agent act on?"** — fast enumeration (list-objects).
3. **"Who else has access to this resource that my action would be visible to?"** — fast reverse enumeration (expand), useful for notification and PII-leakage checks.

## Anatomy of a ReBAC model

A model has four parts.

- **Object types** — nouns (`user`, `agent`, `team`, `document`, `inbox`, `message`, `project`).
- **Relations** — verbs over nouns (`owner`, `editor`, `viewer`, `member`, `shared_with`, `may_act_for`).
- **Userset rewrites** — rules that compose relations (`editor` implies `viewer`; `member` of a team that `viewer` a doc implies `viewer` on the doc).
- **Tuples** — concrete facts (`document:q4-plan#viewer@user:alice`).

The **model** is static and changes slowly (PR-reviewed); **tuples** are dynamic and change every time a user shares, assigns, or revokes.

## A worked OpenFGA model — shared docs, team inboxes, agent delegation

Here is an [OpenFGA DSL](https://openfga.dev/docs/configuration-language) model that covers three agent resource topologies at once.

```fga
model
  schema 1.1

type user

type agent
  relations
    define may_act_for: [user]
    define operator: [user]

# A team: users are members; members inherit team-level grants.
type team
  relations
    define member: [user]

# A document owner can share with individual users, with a team, or with a public link.
type document
  relations
    define owner:    [user]
    define editor:   [user, team#member] or owner
    define viewer:   [user, team#member] or editor
    define commenter:[user, team#member] or viewer

# A folder contains documents; viewers of the folder inherit viewer on contents.
type folder
  relations
    define owner:    [user]
    define viewer:   [user, team#member] or owner
    define contains: [document]

# A shared inbox has owners and delegates; delegates can read/reply.
type inbox
  relations
    define owner:    [user]
    define delegate: [user, team#member]
    define reader:   [user, team#member] or delegate or owner
    define responder:[user, team#member] or delegate or owner

# A message in an inbox inherits reader / responder from its inbox.
type message
  relations
    define parent_inbox: [inbox]
    define reader:    reader from parent_inbox
    define responder: responder from parent_inbox
```

This is ~30 lines of model that covers four agent resource patterns:

1. **Shared documents** — owner, editor, viewer with team expansion.
2. **Folder-inherited document access** — a folder's viewer sees the docs it contains.
3. **Team-delegated inboxes** — a user shares inbox access with a team; delegates can read and reply.
4. **Messages inheriting from their inbox** — the policy that lets an agent read mail it is authorised to answer.

### Relation-rewrite syntax notes

- `define viewer: [user, team#member] or editor` — "viewer can be assigned directly as a user, or as any member of an assigned team, or implicitly by being an editor." This is the classic Zanzibar "editor implies viewer" composition.
- `define reader: reader from parent_inbox` — the **tuple-to-userset** rewrite that gives a child object its parent's relation.
- `[user, team#member]` — a **type-restricted userset**: the relation can hold either a direct user tuple or a "member of a team" tuple.

## Tuples — the dynamic state

Tuples are small, write-heavy, and the source of truth for who can see what. A snapshot:

```
# Alice owns the Q4 plan doc; she shared it with the Sales Eng team.
document:q4-plan#owner@user:alice
document:q4-plan#viewer@team:sales-eng#member

# Carol is in Sales Eng.
team:sales-eng#member@user:carol

# The sales-eng team has a shared inbox; the whole team can read it.
inbox:sales-eng-mail#owner@user:alice
inbox:sales-eng-mail#delegate@team:sales-eng#member

# Carol has an agent; that agent can act for her.
agent:sales-agent-i-04d#operator@user:carol
agent:sales-agent-i-04d#may_act_for@user:carol
```

After these writes:

- `check(document:q4-plan#viewer, user:carol)` → **allow** (via team expansion).
- `check(inbox:sales-eng-mail#reader, user:carol)` → **allow** (via team delegation).
- `list_objects(user:carol, "viewer", document)` → `[q4-plan, ...]` for enumeration.

## How agents inherit user access — the identity propagation question

**ABAC answers "is this agent allowed to do this?" by inspecting attributes on the request.** ReBAC answers it by inspecting *relationships*. For an agent to inherit its user's view on a doc, one of three patterns:

### Pattern A — The agent "is" the user (impersonation, almost never right)

The check is issued as `check(document:q4-plan#viewer, user:carol)`. The policy decision point does not see the agent at all. This is the simplest model and the most dangerous one — it loses all agent-side evidence, which is exactly the evidence mod-308 audit needs.

**Use when.** Never, for governed agent fleets. The capability substrate (OAuth 2.1, mod-302) already prevents the raw impersonation grant (ROPC). ReBAC should not reintroduce it.

### Pattern B — The agent has its own identity and is granted the same relationships as its user (fan-out, scaling nightmare)

Every time a user is granted a relationship, a corresponding tuple is written for every agent that acts for that user: `document:q4-plan#viewer@agent:sales-agent-i-04d`. The check becomes `check(document:q4-plan#viewer, agent:sales-agent-i-04d)`.

**Use when.** Never — the tuple fan-out is unbounded and inconsistent with mutating user relationships.

### Pattern C — The agent inherits via a `may_act_for` or `operator` relation (recommended)

The model expresses the agent↔user link as a relation. The ReBAC decision function checks the resource on behalf of the user, and the capability layer (OAuth token) is what proved the agent is entitled to act for the user. In practice:

1. The OAuth token proves `agent → may_act_for → user` (via the chapter-5 JWT `act` chain, mod-302).
2. The PEP calls the ReBAC check as `check(document:q4-plan#viewer, user:<token.sub>)` — not against the agent.
3. The ABAC engine (chapter 3 / 4) adds the agent-side predicates (fleet version, tier, purpose) on top.

This is the division of labour the chapter-2 PDP / PIP split presupposes: **capability layer proves "may act for this user", ReBAC layer answers "does this user have this relationship", ABAC layer answers "is the agent currently allowed to use that authority"**.

## The chain — identity propagation across hops

Patterns A–C are for a single agent. The chain case — router → specialist → MCP server — adds a wrinkle: the ReBAC check is not "does this agent have access", it is "does the *delegation at the end of the chain* have access on behalf of the original user", with the intermediate hops serving as evidence.

Two invariants to carry:

1. **The ReBAC check's subject is always the original user**, not any agent in the chain. The chain is capability-layer evidence; it does not change the relationship graph.
2. **The chain must be validated as narrowing or equal at every hop.** The specialist cannot read a doc the router could not — this is enforced by chapter 3 / 4's ABAC (scope narrowing invariant), not by ReBAC. ReBAC is relational; it does not know about scopes.

In the model above, `agent#may_act_for` is a flat relation — one hop. If your delegation chain is deeper than user → agent, you can either (a) express each hop as a separate `may_act_for` relation and traverse the chain in the capability check, or (b) treat the chain as metadata validated by ABAC and keep ReBAC flat. The curriculum recommends **(b)** — ReBAC models relations between people and resources; the agent chain is best modelled as capability + ABAC.

## OpenFGA vs SpiceDB — the practical differences

Both are Zanzibar-inspired and production-grade. They differ in packaging more than semantics.

| Axis | OpenFGA | SpiceDB |
|---|---|---|
| Maintainer | CNCF sandbox (Auth0 origin) | AuthZed |
| Model DSL | OpenFGA DSL, JSON | Zed language, proto-based |
| Consistency primitive | `openfga-token` (optional) | `zedtoken` (first-class) |
| List-objects | Supported | Supported |
| Managed offering | [Okta FGA](https://docs.fga.dev/) | AuthZed managed service |
| SDKs | Go, Node, Python, Java, .NET | Go, Node, Python, Java, Ruby |
| Benchmarks | Depends on store; see [OpenFGA performance docs](https://openfga.dev/docs/interacting/performance) | Depends on store; see [SpiceDB performance docs](https://authzed.com/docs/spicedb/concepts/datastores) |

Pick on operability, SDK fit, and whether you want the managed offering. For teaching ReBAC the two are interchangeable; the OpenFGA DSL is slightly easier for new readers and this chapter uses it.

## Consistency — why `zedtoken` / `openfga-token` matters for agents

Zanzibar's lemma: an authorization check can be stale if the client does not demand freshness. The **consistency token** returned on a write (`zedtoken` / `openfga-token`) can be passed back on a check to require "at least as fresh as this write". For agents this matters at two moments:

1. **Share → read, same actor.** Alice shares the doc and immediately sends an agent in to summarise it. If the share tuple has not propagated, the check fails. Use the write's token on the read.
2. **Revoke → act, racing actors.** Alice revokes the share; an in-flight agent hop has an in-memory token predating the revoke. Chapter 8 (CAEP) handles session-level revocation; for ReBAC-level revocation, require the check to be at-least-as-fresh-as the revoke tuple.

The tenet: if freshness matters for the decision, always pass the token. Default to passing it for writes-then-reads in the same session.

## A policy decision path — from PEP to answer

Consider the PEP (MCP server) receiving a request from the sales agent to read `document:q4-plan` on behalf of Carol.

```
1. PEP → PDP (OPA/Cedar)
   Input: principal.user.sub = carol, principal.agent.id = sales-agent-i-04d,
          principal.chain = [carol, router, sales-agent-i-04d],
          action = "document:read", resource.id = "q4-plan", purpose = "summarise_for_user"

2. PDP calls OpenFGA via a built-in or sidecar:
   check(document:q4-plan#viewer, user:carol, consistency=at-least-as-fresh-as=<zedtoken>)
   → allow (via team expansion)

3. PDP then evaluates its own ABAC on top:
   - delegation.chain_is_valid                   ← chapter 3
   - scope.token_covers_action                   ← chapters 3, 6
   - tier.agent_tier_ge_required                 ← chapter 3
   - principal.agent.fingerprint in approved     ← chapter 3

4. PDP returns: allow + obligations = [audit_attribute: doc_id = q4-plan]
```

ReBAC answered step 2; ABAC answered step 3. Neither alone is enough.

## When to use OpenFGA/SpiceDB *inside* OPA or Cedar

Both OPA and Cedar can be given ReBAC evaluation as a built-in or as a pre-resolved context input:

- **OPA built-in.** [OpenFGA has an OPA built-in integration](https://openfga.dev/docs/integrations/opa-integration); the Rego rule calls `openfga.check(...)` and gets a boolean back.
- **Cedar context resolution.** The PEP calls OpenFGA first and passes the resolved result as `context.user_can_view_doc`; Cedar reads the boolean.

Either shape keeps the ABAC engine focused on attributes and the ReBAC engine focused on relationships. The only real failure is to try to express the share graph in Rego or Cedar directly — it technically compiles, but every share operation becomes a Rego data write and the enumeration queries (`list_objects`) become slow table scans.

## Tuples under incident conditions

mod-309 is the detailed incident response treatment; the ReBAC-specific hook is: **during an incident the responder may need to issue mass-revokes** ("revoke every tuple naming this compromised agent" or "revoke every delegate relation on this inbox"). OpenFGA and SpiceDB both support bulk writes and deletes; the operational boundary (what rate, what ordering guarantee, what audit trail) is the `agent-platform-engineer` peer's territory. This chapter calls out the capability so mod-309's playbook can assume it.

## Anti-patterns specific to ReBAC

- **Modelling attributes as relations.** Do not create `document#classification_secret@*`. Classification is an attribute, not a relation. Put it in the ABAC layer.
- **Encoding step-up status as a relation.** `session#stepped_up@user:alice` turns a transient session fact into a tuple that will leak forever if the revoke write fails. Step-up is a session context (chapter 7), not a tuple.
- **Agent-per-tuple fan-out.** As in pattern B above — every user tuple has an agent twin — makes writes inconsistent and does not scale.
- **Mutating the model without versioning.** The model is a schema; schemas have versions. OpenFGA supports model versions explicitly; use them.
- **Reading the tuple store directly from application code.** The PEP must go through the PDP, not around it. Direct reads bypass the obligation grammar and the audit path.

## Operability and the peer boundary

ReBAC introduces a stateful service in front of the policy engine: the **tuple store**. Running it reliably — HA, replication, tuple-cache coherence, `zedtoken` / `openfga-token` propagation across regions, incident-mode bulk operations — is the `agent-platform-engineer` (level 40) peer's job. This role (ai-agent-governance-engineer) owns:

- the **model** (schema) — authored in a git repo, reviewed via PR,
- the **regression suite** that tests must-allow and must-deny tuple graphs (chapter 9),
- the **tuple-write contract** at the application layer (which service writes which tuples, when).

The peer owns:

- tuple-store deployment and replication,
- consistency SLOs (`zedtoken` propagation p99),
- backup and restore,
- bulk-revoke tooling under incident mode.

Chapter 10 details the handoff artifacts.

## What this chapter does NOT cover

- **How to express agent attributes (version, tier, fingerprint) that the ABAC layer reads** — chapter 3 (Rego) / 4 (Cedar).
- **How RAR narrows the specific operation inside the already-allowed relationship** — chapter 6.
- **How to revoke a tuple stream in under one second during an incident** — chapter 8, with the peer's playbook in mod-309.
- **How to test the model and the tuple graph before shipping** — chapter 9.

## Summary

- **ReBAC (Zanzibar / OpenFGA / SpiceDB)** is the right substrate for graph-shaped agent resources — shared documents, team-delegated inboxes, project folders.
- A ReBAC model has **types, relations, userset rewrites**, and (dynamic) **tuples**. The model lives in version control; tuples live in the store.
- **Agents do not get their own tuples.** The capability layer proves "agent may act for user"; the ReBAC check is issued against the user; the ABAC layer adds the agent-side predicates on top.
- Delegation chains are **capability + ABAC concerns**, not ReBAC concerns. Keep the relation graph flat (one hop: user ↔ agent) unless a specific domain genuinely requires more.
- Use consistency tokens (`zedtoken` / `openfga-token`) for writes-then-reads in the same session. For agents this is the default.
- ReBAC composes with ABAC — either as an OPA built-in or via pre-resolved context into Cedar. Do not try to encode the share graph in Rego or Cedar directly.
- Operating the tuple store (replication, bulk-revoke, SLOs) is the `agent-platform-engineer` peer's territory.

Chapter 6 shifts from "what the PDP decides" to "what the client requested in the first place" — RFC 9396 Rich Authorization Requests as the mechanism for narrowing the authorization at request time, so the whole policy evaluation above operates on the smallest sufficient set of permissions.
