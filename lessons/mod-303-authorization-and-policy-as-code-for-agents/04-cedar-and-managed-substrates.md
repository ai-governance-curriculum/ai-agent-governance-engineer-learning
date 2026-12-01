# Cedar policies and the managed-substrate decision

> **This chapter answers:** how do you express the same agent authorization decisions in [AWS Cedar](https://www.cedarpolicy.com/) that chapter 3 wrote in Rego, how do the two compare on expressibility, performance, and auditability, and when is the right substrate a managed service — [AWS Verified Permissions](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html) or [Permit.io](https://www.permit.io/) — rather than a self-operated OPA cluster?

## Why Cedar exists alongside Rego

Rego is a general-purpose policy query language. That generality is a strength (you can model anything) and a risk (you can write unintended things). Cedar, developed by AWS and open-sourced in 2023 (see the [Cedar language reference](https://docs.cedarpolicy.com/overview/overview.html)), takes the opposite trade-off: a **domain-specific language for authorization** with a static type system, formal semantics ([PLDI 2023 paper](https://dl.acm.org/doi/10.1145/3591221)), and SMT-backed policy analysis. In exchange for less generality, you get:

- **Decidable policy equivalence.** Cedar's [analysis tooling](https://www.cedarpolicy.com/en/blog/formal-methods-cedar) can prove that two policy sets authorise the same requests — the regression suite from chapter 9 has a formal backbone when written against Cedar.
- **A schema.** Entities, actions, and attributes are typed; the schema is loadable alongside the policies and type-checked at compile time.
- **Fast evaluation by construction.** Cedar's grammar admits no loops, no side-effects, no unbounded recursion. Decision time is a function of the number of policies that match the request, not of the policy content.

Cedar does not replace Rego universally — Rego's generality is the right pick for many non-authorization policy decisions (admission control, build-time guards, data pipeline gates). For agent *authorization* specifically, Cedar is a credible peer; this chapter teaches when it is the better pick and how to port the chapter-3 policy into it.

## Cedar vocabulary

Cedar expresses policies as `permit` / `forbid` statements over a four-tuple:

```
permit(principal, action, resource) when { ... };
forbid(principal, action, resource) when { ... };
```

- **Principal** — the entity requesting access (user, agent, service).
- **Action** — a named operation (`Action::"quotes::write"`).
- **Resource** — the object acted on.
- **`when` / `unless` clauses** — attribute predicates that must evaluate to true (`when`) or false (`unless`).

Entities, actions, and resources are all typed by a **schema** that the engine type-checks the policies against.

## Minimal Cedar schema for agents

```cedar-schema
namespace CustomerOps {

  entity User = {
    "sub":        String,
    "roles":      Set<String>,
    "attrs":      { "region": String, "department": String },
    "tier":       Long,
  };

  entity Agent = {
    "id":          String,
    "name":        String,
    "version":     String,
    "deployment":  String,
    "fleet":       String,
    "tier":        Long,
    "fingerprint": String,
  };

  entity Session = {
    "id":              String,
    "started_at":      Long,                 // seconds since epoch
    "acr":             String,
    "step_up_status":  String,               // "none" | "fresh_within_300s" | ...
    "ip":              String,
    "device_posture":  String,
  };

  entity Chain = {
    "members": Set<Agent>,
    "last":    Agent,
    "first":   User,
  };

  // Resources
  entity Quote = {
    "region":        String,
    "customer_id":   String,
    "amount":        Long,
    "classification":String,
  };

  action "quotes::write" appliesTo {
    principal: [User, Agent],
    resource:  Quote,
    context: {
      "purpose":           String,
      "rar_present":       Bool,
      "rar_covers_action": Bool,
      "incident_mode":     Bool,
      "now":               Long,
    }
  };
}
```

Three things worth noting about the schema:

1. **The composite principal does not get one entity.** Cedar's entity model is single-entity; chains and sessions are **context**, carried as attributes on the entity graph or on the request context. For agents, we model this as parent-child entities (a `Session` has an `Agent` and a `Chain`; the `Chain` has an ordered list of `Agent`s).
2. **Primitive types are typed strictly.** `tier` is a `Long`; comparing it with a `String` fails at compile time, not at evaluation time.
3. **Actions constrain their principal and resource types.** `quotes::write` says the resource must be a `Quote`; trying to write a policy that applies the action to a `User` fails the schema check.

## The same decision in Cedar

Here is the chapter-3 "draft a quote" decision rewritten in Cedar.

```cedar
// policies/quotes.cedar

permit(
  principal in Agent,
  action    == Action::"quotes::write",
  resource  in Quote
)
when {
  // Agent identity gate
  principal.name == "sales-agent"

  // The current actor (on behalf of a sales manager)
  && "sales-manager" in principal.on_behalf_of.roles

  // Region match
  && principal.on_behalf_of.attrs.region == resource.region

  // Purpose from RAR
  && context.purpose == "draft_quote_for_requesting_user"

  // Scope / RAR coverage
  && context.rar_covers_action == true

  // Tier ladder — agent tier must be at or below the action's required tier
  && principal.tier <= resource.action_tier

  // Freshness: delegation session is less than 1 hour old
  && (context.now - principal.session.started_at) <= 3600
};

// Step-up obligation branch
forbid(
  principal in Agent,
  action    == Action::"quotes::write",
  resource  in Quote
)
when {
  principal.name == "sales-agent"
  && "sales-manager" in principal.on_behalf_of.roles
  && principal.on_behalf_of.attrs.region == resource.region
  && context.purpose == "draft_quote_for_requesting_user"
  && resource.amount > 1000000
  && principal.session.step_up_status != "fresh_within_300s"
}
advice {
  "step_up_required": {"acr": "urn:myorg:mfa:webauthn", "within": 300}
};
```

Two comments on the port:

- **"On behalf of" is modelled as a parent-entity link** — `principal.on_behalf_of.roles` walks from the acting `Agent` to its `User`. In Cedar's type system, the `Agent` entity declares a parent of type `User`; the engine resolves `.on_behalf_of` at request time from the entity graph the client submits with the authorization request.
- **Obligations are expressed as `advice`.** In Cedar 3.x the `advice` extension (see the [Cedar advice RFC](https://github.com/cedar-policy/rfcs/blob/main/text/0009-advice.md)) is the explicit obligation grammar. In older Cedar, obligations are expressed by tagging policies and letting the PEP read the policy IDs that applied — less ergonomic but equivalent semantically.

## Side-by-side — Rego vs Cedar

Both engines produce the same decision on the same request. Where they differ is on five axes.

### 1 — Expressibility

| Need | Rego | Cedar |
|---|---|---|
| Boolean conditions over flat attributes | ✅ | ✅ |
| Set membership | ✅ | ✅ |
| Arithmetic comparison | ✅ | ✅ (Long only) |
| Nested entity attributes | ✅ | ✅ (via schema parentage) |
| **Loops / unbounded iteration** | ✅ (`every`, comprehensions) | ❌ by design |
| **Recursion** | ✅ (partial) | ❌ by design |
| **External data fetch** | ⚠️ `http.send` (discouraged) | ❌ |
| **Transitive relationship queries** | 🟡 (verbose) | 🟡 (`in` over parentage; limited depth) |
| **Graph traversal across a ReBAC schema** | 🟡 | ❌ (ReBAC belongs in OpenFGA / SpiceDB — chapter 5) |

Rego covers a wider surface; Cedar covers less and refuses the rest at compile time. For agent authorization specifically — attribute predicates over a typed composite principal — both are expressive enough. If the policy routinely wants a loop, that is either a smell (collapse it to a set operation) or a signal that the resource model is a graph (lift it to ReBAC).

### 2 — Performance

Rego evaluations are typically **1–5 ms** per request for a modest bundle, dominated by rule traversal. Partial evaluation helps.

Cedar evaluations are typically **sub-millisecond** per request. The static schema admits precompiled policy indexing; the bounded grammar admits [formal cost analysis](https://aws.amazon.com/blogs/security/how-we-designed-cedar-to-be-intuitive-to-use-fast-and-safe/).

In practice, both are fast enough that **network round-trip to a remote PDP dominates** either engine's evaluation cost. Pick on other axes.

### 3 — Auditability

- **Rego** — the audit record is the request input, the response, the policy bundle version, and the rule path that produced the allow. OPA's decision logging emits all of this but it is per-engine configuration.
- **Cedar** — the response natively includes **"determining policies"** (which `permit` and `forbid` statements fired). The policy IDs land in the audit record as first-class citizens.

Cedar is a step ahead here, but a well-built Rego pipeline reaches the same place.

### 4 — Analysability

- **Rego** — you test against a corpus. Equivalence between two bundles is tested empirically.
- **Cedar** — you can **prove** equivalence, subsumption, and reachability of allow between two policy sets using [Cedar's analysis tooling](https://github.com/cedar-policy/cedar/tree/main/cedar-policy-cli) (backed by an SMT solver). For high-blast-radius agents, this is a genuine differentiator — "we can prove this new bundle does not grant anything the old bundle did not grant" is a real audit artifact.

### 5 — Operability

| Operational need | Rego (self-run) | Cedar (self-run) | Managed (AVP / Permit.io) |
|---|---|---|---|
| Bundle distribution | OPAL, OPA's Bundle API | Build your own | Managed |
| Hot reload | Supported via bundles | Supported in SDK | Managed |
| Multi-region replication | Your job | Your job | Managed |
| Testing harness | `opa test`, mature | Cedar CLI, newer but good | Vendor-provided |
| Audit log | Decision logs, your sinks | Decision logs, your sinks | Centralised, with UI |
| Policy authoring UX for non-engineers | None | None | Vendor UI (Permit.io especially) |

### Which to pick, by scenario

- **Self-run, generality needed, Kubernetes-native:** OPA + Rego.
- **Self-run, agent authorization only, want formal equivalence proofs:** Cedar.
- **Managed, AWS-native, formal guarantees:** AWS Verified Permissions.
- **Managed, vendor-neutral, non-engineer authoring + ReBAC:** Permit.io (Rego engine + its own tuple store on top).
- **Already running OPA for admission control / infra policy:** keep OPA; add a dedicated agent bundle rather than a second PDP. One PDP is better than two for consistency and operability.

## When the managed substrate is right

[AWS Verified Permissions](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html) and [Permit.io](https://www.permit.io/) solve a different problem than OPA or self-hosted Cedar: they externalise the PDP service entirely, including operations, replication, UI, SDKs, and audit storage. Pick a managed substrate when:

- **Your team's blast-radius budget is spent elsewhere.** Operating a reliable, replicated, hot-reload-capable PDP is a load-bearing platform role. If you do not have an `agent-platform-engineer` (level 40) ready to own it, buy the PDP.
- **You need policy UIs for non-engineers.** Compliance, legal, or product-security teams who need to inspect or propose policy changes can do so in Permit.io's or AVP's UIs; they cannot do so in raw Rego or Cedar.
- **You are locked to a single cloud and that cloud offers the service.** AVP's integration with Cognito, Lambda authorisers, and IAM is tight enough that for AWS-only agent stacks it is often the right answer.

Pick self-hosted (OPA or Cedar SDK) when:

- You run multi-cloud or on-prem and vendor lock-in is a serious cost.
- You need policy decisions below 2 ms p99 — remote managed PDPs usually cannot meet this.
- You have tight coupling with other infrastructure policy (admission, build gates, data policy) that already lives in the same PDP.

## Cedar for ABAC, OpenFGA for ReBAC — the Cedar ReBAC gap

Cedar has first-class support for **hierarchical entity parentage** — `principal in Group` — which covers single-dimensional RBAC and simple grouping. It does **not** have the general ReBAC tuple model from Zanzibar. [AWS's own guidance](https://aws.amazon.com/blogs/security/announcing-aws-verified-permissions-general-availability/) is that for arbitrary user-to-resource relationships (shared documents, team-delegated inboxes), you overlay a tuple store ([OpenFGA](https://openfga.dev/), [SpiceDB](https://authzed.com/docs/spicedb/getting-started/installing-spicedb)) and pass the already-resolved relationship as context into Cedar.

The division of labour this chapter wants you to carry:

- **Rego or Cedar** — attribute predicates over the composite principal.
- **OpenFGA / SpiceDB** — relationship resolution ("does Alice have viewer-or-above on doc:q4-plan via any path?").
- The ABAC engine calls the ReBAC engine (or receives its result as context) and combines.

Chapter 5 teaches the ReBAC side. Treat Cedar's ReBAC gap as a feature: it keeps the typed ABAC engine focused on attributes and the tuple store focused on relationships, each doing what it is good at.

## Anti-patterns specific to Cedar

- **Encoding the delegation chain as a single `String` attribute.** Cedar's type system wants structure. Put the chain in the entity graph (`Session.chain` as `Set<Agent>` with parent links), not in a comma-joined string.
- **Using `forbid` for business denies.** `forbid` is for exceptions that must always win. For the ordinary "no matching allow → deny" pattern, Cedar's default is deny; you do not need a `forbid`.
- **Advice without a PEP that implements it.** Cedar `advice` is only load-bearing if the PEP honours it. If you emit `"step_up_required"` and no PEP knows what to do with it, you have a silent fail.

## Where this leaves us

The policy language is the smallest part of the design. Both Rego and Cedar are credible; the input contract (chapter 2), the obligation grammar (chapter 2), and the regression suite (chapter 9) are the artifacts that actually make the system auditable and safe. Pick the engine on operability and team skill; port the chapter-3 policy; keep the input contract stable.

## What this chapter does NOT cover

- **How OpenFGA models the shared-resource graph Cedar deliberately does not** — chapter 5.
- **How RAR shapes the `context.rar_covers_action` flag** — chapter 6.
- **How RFC 9470 step-up produces `session.step_up_status = "fresh_within_300s"`** — chapter 7.
- **How CAEP can invalidate a running session** — chapter 8.
- **How to test the Cedar bundle before shipping** — chapter 9.

## Summary

- **Cedar** is a domain-specific authorization language with a static schema, bounded grammar, and formally verifiable semantics. It is a peer of Rego for agent authorization and a step ahead on analysability and auditability.
- The composite principal is modelled with **parentage** (`Agent.on_behalf_of: User`, `Session.chain: Set<Agent>`) and the rest lives in **context**.
- Compared to Rego: **less expressive by design, more analysable, faster by construction, newer ecosystem**.
- **Managed substrates** (AVP, Permit.io) externalise the PDP operation. Choose them when you have no platform team to own the PDP or need non-engineer policy UIs.
- **Cedar has a ReBAC gap by design.** Overlay OpenFGA / SpiceDB (chapter 5) for relationships; keep Cedar for attribute predicates.
- One PDP is better than two. If OPA is already in place for admission or infra policy, add an agent bundle there rather than introducing a second engine.

Chapter 5 teaches OpenFGA / SpiceDB and the Zanzibar model that handles the graph of shared documents, delegated inboxes, and project-scoped resources agents frequently act on.
