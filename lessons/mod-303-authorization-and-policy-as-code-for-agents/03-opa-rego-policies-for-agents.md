# OPA and Rego policies for the composite agent principal

> **This chapter answers:** how do you write an [Open Policy Agent](https://www.openpolicyagent.org/) / [Rego](https://www.openpolicyagent.org/docs/latest/policy-language/) policy that expresses *"this agent, acting on behalf of this user, on this resource, for this purpose, in this session, under this tier"* against the canonical input contract from chapter 2 — and keep it readable, testable, and resistant to the failure modes Rego happily accommodates if you do not resist them?

## Why OPA / Rego

OPA is the de-facto open-source policy decision point for cloud-native systems; Rego is its declarative query language. Three properties make it a natural first ABAC substrate for the agent plane:

- **Policy-as-data.** Rules operate over JSON input and JSON data; the input contract from chapter 2 maps onto it directly.
- **Partial evaluation and bundles.** Rego's `partial` evaluation lets you pre-compile per-tenant slices; the [Bundle API](https://www.openpolicyagent.org/docs/latest/management-bundles/) is the standard distribution mechanism (chapter 10).
- **Rich ecosystem for testing.** `opa test`, `opa eval`, and the [Rego playground](https://play.openpolicyagent.org/) make the regression harness (chapter 9) buildable without building a custom runner.

OPA is also one of the few PDPs that has a well-documented pattern for **composite principals and chains**; the second half of this chapter leans into that.

## Package layout for an agent policy bundle

A policy bundle for one agent fleet looks like this:

```
bundles/customer-ops/
  manifest.json
  policies/
    main.rego                 # entry — routes to action-specific packages
    delegation.rego           # chain / may_act invariants
    scope.rego                # OAuth scope + RFC 9396 RAR narrowing
    tier.rego                 # tier matrix (agent tier vs action tier)
    actions/
      quotes.rego             # per-action policies, imported by main
      email.rego
      mcp_tools.rego
    helpers/
      time.rego               # business hours, incident mode
      posture.rego            # device posture, session step-up
  data/
    tiers.json                # action → min_tier
    fleet_versions.json       # approved versions per fleet
    rar_catalog.json          # RFC 9396 authorization_details type catalog
  tests/
    (chapter 9 lives here)
```

Rules that belong to this bundle are published under a single root package (e.g. `data.customer_ops.main`), and the PEP calls that root once per request. Spraying twelve top-level packages across unrelated contexts is how policy fragments; resist it.

## A minimal end-to-end policy

Here is a complete Rego policy that answers the composite question. Read the whole thing, then we will walk it clause by clause.

```rego
package customer_ops.main

import future.keywords.in
import future.keywords.if
import future.keywords.every

import data.customer_ops.delegation
import data.customer_ops.scope
import data.customer_ops.tier
import data.customer_ops.actions

# Default-deny is non-negotiable.
default decision := {"allow": false, "reason": "no rule matched (default deny)",
                     "obligations": []}

decision := out if {
    action_rule := action_decision
    action_rule.allow

    # Invariants that apply to every allow decision:
    delegation.chain_is_valid
    scope.token_covers_action
    tier.agent_tier_ge_required

    obligations := action_rule.obligations
    out := {"allow": true, "reason": action_rule.reason,
            "obligations": obligations,
            "policy_version": data.customer_ops.policy_version}
}

decision := out if {
    # Explicit deny with reason — preferred to falling through to default-deny
    # when a specific invariant failed, so the PEP and audit log see the cause.
    not delegation.chain_is_valid
    out := {"allow": false,
            "reason": sprintf("delegation chain invariant failed: %s",
                              [delegation.first_violation]),
            "obligations": [{"type": "audit_attribute",
                             "name": "deny_class",
                             "value": "delegation"}]}
}

# Route per action. Each action module exports `decision` for its action.
action_decision := actions.quotes.decision if input.action == "quotes:write"
action_decision := actions.quotes.decision if input.action == "quotes:read"
action_decision := actions.email.decision  if input.action == "email:send"
action_decision := actions.mcp_tools.decision if startswith(input.action, "mcp:")
```

```rego
package customer_ops.actions.quotes

import future.keywords.in
import future.keywords.if

default decision := {"allow": false, "reason": "no quote rule matched",
                     "obligations": []}

# Rule 1 — a sales agent may draft a quote for a customer in the user's region.
decision := out if {
    input.action == "quotes:write"

    # Principal: sales agent acting on behalf of a sales-managing human
    input.principal.agent.name == "sales-agent"
    "sales-manager" in input.principal.user.roles

    # Resource: same region
    input.principal.user.attrs.region == input.resource.attrs.region

    # Purpose must be the pre-approved RAR purpose
    input.principal.purpose == "draft_quote_for_requesting_user"

    out := {"allow": true,
            "reason": "sales agent drafting a quote for the requesting user, same region",
            "obligations": [{"type": "audit_attribute",
                             "name": "customer_id",
                             "value": input.resource.attrs.customer_id}]}
}

# Rule 2 — if the quote amount exceeds the tier-2 limit, require step-up.
decision := out if {
    input.action == "quotes:write"
    input.principal.agent.name == "sales-agent"
    "sales-manager" in input.principal.user.roles
    input.principal.user.attrs.region == input.resource.attrs.region
    input.principal.purpose == "draft_quote_for_requesting_user"

    input.resource.attrs.amount > data.customer_ops.limits.tier_2_quote_amount
    input.principal.session.step_up_status != "fresh_within_300s"

    out := {"allow": false,
            "reason": "quote exceeds tier-2 amount — step-up required",
            "obligations": [{"type": "step_up_required",
                             "acr": "urn:myorg:mfa:webauthn",
                             "within": 300}]}
}
```

```rego
package customer_ops.delegation

import future.keywords.if
import future.keywords.in
import future.keywords.every

# The chain input is the RFC 8693 `act` list, with element [0] = user, element [n] = current actor.
chain_is_valid if {
    count(input.principal.chain) >= 1

    # (a) The subject of chain[0] must match the user principal.
    input.principal.chain[0].sub == input.principal.user.sub

    # (b) The current actor (chain[n]) must match the agent principal.
    last := input.principal.chain[count(input.principal.chain) - 1]
    last.sub == input.principal.agent.id

    # (c) Every intermediate hop must be in the user's may_act list for this fleet.
    every i, hop in input.principal.chain {
        i > 0
        i < count(input.principal.chain) - 1
        hop.sub in data.customer_ops.may_act[input.principal.user.sub]
    }

    # (d) Monotonic timestamps — later hops cannot precede earlier ones.
    every i, hop in input.principal.chain {
        i > 0
        hop.iat >= input.principal.chain[i - 1].iat
    }
}

first_violation := "chain empty" if count(input.principal.chain) == 0
first_violation := "chain[0] subject does not match user" if {
    count(input.principal.chain) > 0
    input.principal.chain[0].sub != input.principal.user.sub
}
first_violation := "last chain hop does not match agent" if {
    count(input.principal.chain) > 0
    last := input.principal.chain[count(input.principal.chain) - 1]
    last.sub != input.principal.agent.id
}
# ...additional violation reasons omitted for brevity.
```

```rego
package customer_ops.scope

import future.keywords.if
import future.keywords.in

# The OAuth token scope must cover the requested action.
# RFC 9396 authorization_details (RAR) take precedence when present.

token_covers_action if {
    input.context.rar.authorization_details
    rar_entry := input.context.rar.authorization_details[_]
    rar_entry.type == "mcp_action"
    input.action in rar_entry.actions
    input.resource.id in rar_entry.locations
}

token_covers_action if {
    # Fall back to plain scope if no RAR entry is present
    not input.context.rar.authorization_details
    required := action_to_scope[input.action]
    required in split(input.principal.session.scope, " ")
}

action_to_scope := {
    "quotes:write": "quotes.write",
    "quotes:read":  "quotes.read",
    "email:send":   "email.send",
}
```

```rego
package customer_ops.tier

import future.keywords.if

# The agent's declared tier must be >= the action's required tier.
# Tier numbers are smaller-is-higher-risk:
#   tier 1 = read-only internal, tier 2 = writes with narrow scope,
#   tier 3 = cross-tenant / regulated writes.
agent_tier_ge_required if {
    required := data.customer_ops.tiers[input.action]
    input.principal.agent.tier <= required
}
```

That is ~120 lines for a complete, non-trivial agent authorization policy. Let us walk the reason each clause exists.

## Walkthrough — the five decisions this policy encodes

### Decision 1 — Default-deny

`default decision := {"allow": false, ...}` is non-negotiable. Rego's default rule returns when no other rule matches. If every rule in the bundle somehow fails to match, the answer must still be `deny` with a reason. "No rule matched" is a bug or a gap; the auditor needs to see it immediately.

### Decision 2 — Allow is conjunctive

An allow requires `action_decision.allow`, plus three cross-cutting invariants: **chain validity**, **scope coverage**, **tier sufficiency**. None of these can be elided for any action. Putting them in `main` rather than in each `actions/*.rego` guarantees the invariant is uniform across the bundle — exactly the fragmentation defence from chapter 2.

### Decision 3 — Explicit deny beats default-deny for *known* deny classes

The second `decision := out if { not delegation.chain_is_valid ... }` rule exists for audibility. When a chain invariant fails, the PDP response has `deny_class = delegation` and a specific reason string. Default-deny has `reason = "no rule matched"`. Auditors and incident responders should always see the specific cause when there is one.

### Decision 4 — Obligations are first-class

Rule 2 of `actions/quotes.rego` emits an obligation (`step_up_required`) when the amount exceeds a tier-2 limit. The PDP does not try to decide "is step-up OK?" — it simply says "proceed only after step-up within 300 s." The PEP is responsible for triggering the step-up and re-asking. Chapter 7 is the full treatment of this pattern; the point here is that the Rego expresses the obligation.

### Decision 5 — RAR before scope

`scope.token_covers_action` prefers RFC 9396 Rich Authorization Requests when present; it falls back to flat OAuth scopes. Chapter 6 is the full treatment; the point here is that policies written against a mixed RAR/scope world look exactly like this — RAR first, then fallback.

## The composite principal, rule-by-rule

Where does each component of the chapter-1 composite show up?

| Composite field | Rule / expression | What it enforces |
|---|---|---|
| `principal.user.sub` | `chain[0].sub == principal.user.sub` | The chain starts at the user. |
| `principal.user.roles` | `"sales-manager" in principal.user.roles` | User-side role gate. |
| `principal.user.attrs.region` | `== resource.attrs.region` | ABAC attribute match. |
| `principal.agent.id` | `== chain[n].sub` | The current actor at the end of the chain is this agent. |
| `principal.agent.name` | `== "sales-agent"` | Agent-identity gate. |
| `principal.agent.tier` | `<= required` in `tier.rego` | Tier floor for the action. |
| `principal.session.step_up_status` | obligations in rule 2 | Step-up gating. |
| `principal.chain` | `delegation.chain_is_valid` | Chain shape invariants. |
| `principal.purpose` | `== "draft_quote_for_requesting_user"` | Purpose narrowing from RAR. |
| `resource.attrs.*` | region, amount, classification checks | ABAC on resource. |
| `context.rar` | `scope.token_covers_action` | Request-time scope narrowing. |
| `context.now` | time helpers (not shown) | Business-hours, freshness. |

Every composite field has a home in the policy. If one does not, your policy has probably not caught up with the input contract — or your input contract has not caught up with the policy.

## Rego patterns worth muscle-memory

### Partial rules over complete rules

Rego rules can be **partial** (produce a set) or **complete** (produce one value). For allow/deny decisions, **use complete rules** with a default — as in `decision`. For enumeration (which actions is this agent allowed to perform?), use partial rules.

### `every` for universal quantification

Use `every` (via `import future.keywords.every`) for universal quantification over a collection. The `delegation.chain_is_valid` rule above is the canonical use case: "every intermediate hop must be in the may_act list." Without `every`, Rego's existential-by-default evaluation silently flips the meaning.

### `startswith` and set-of-strings dispatch

The `main.rego` rule `action_decision := actions.mcp_tools.decision if startswith(input.action, "mcp:")` is how you route a family of actions to one sub-package. Compared to `input.action in {"mcp:catalog.read", "mcp:catalog.write", ...}`, the prefix dispatch keeps the bundle open to new MCP tools without editing `main`.

### Never evaluate off data-plane time

Do not use `time.now_ns()` in agent policies except to compare against `input.context.now`. The PDP evaluation time and the PEP request time can differ by seconds under load; policies that depend on `time.now_ns()` are non-deterministic from the PEP's perspective. Chapter 9's regression suite gets angry at this.

### Type-check with `opa check --strict`

`opa check --strict` enforces type discipline, flags unused imports, and refuses references to undefined rules. **Make it a required step** in the policy CI. Many Rego failure modes are typos (`input.principle.user.sub`) that strict-mode catches immediately and non-strict mode silently returns `undefined` for.

## Anti-patterns to refuse at review

- **`default allow := false` in a sub-package but no explicit cross-cutting invariants in `main`.** Sub-packages each have their own default-deny; `main` forgets to enforce chain / scope / tier. The result is that an action-specific allow bypasses the invariants. Always structure as `main` conjoins sub-decision with cross-cutting invariants.
- **Policy reading from an HTTP endpoint at evaluation time.** `http.send` in Rego is a smell. Side-channel reads blow up latency, blow up auditability, and make evaluation non-deterministic. If the policy needs data, it belongs in the bundle's `data/` tree or on the request input.
- **Encoding the LLM's output as truth.** The PDP input has an `intent` field derived from LLM output. Policy may read it as a hint but must not treat it as a determinant of authorization — it is user-controllable through prompt injection. Use it for logging; do not use it in allow conditions.
- **Policies that cannot answer why.** Every deny branch should produce a human-readable `reason` string. If "why was this denied?" cannot be answered by reading the PDP response, your policy has an auditability hole.

## OPA deployment and the peer boundary

The policy you write lives in the **PAP** (Policy Administration Point) — a git repo, reviewed via PR, signed on build, published as an OPA bundle. The **`agent-platform-engineer`** (level 40) operates the OPA / PDP service, OPAL or equivalent bundle distribution, and hot-reload mechanics. You hand them:

- a signed bundle `customer-ops-v2026.12.1.tar.gz`,
- a changelog,
- the regression report (chapter 9) proving the bundle preserves must-allow and must-deny tests,
- an input-contract version number.

They hand you back:

- an availability SLO,
- a decision-latency SLO,
- a rollback contract,
- a per-region bundle-propagation p99 (how long it takes a new bundle to be live everywhere).

Chapter 10 is the detailed boundary; this is the preview.

## What this chapter does NOT cover

- **How Cedar does this and what it does differently** — chapter 4.
- **How OpenFGA models the shared-resource graph these rules presuppose** — chapter 5.
- **How `scope.token_covers_action` is populated by RAR** — chapter 6.
- **How `session.step_up_status` is driven by RFC 9470 step-up** — chapter 7.
- **How `session.step_up_status` can flip to `revoked` from a CAEP event** — chapter 8.
- **How to test the policy bundle before shipping** — chapter 9.

## Summary

- Start every bundle with **default-deny** at the root `decision`. Non-negotiable.
- Compose the decision as **action rule AND cross-cutting invariants** (delegation, scope, tier). The invariants live in `main`, not in each action.
- Model the composite principal `{user, agent, session, chain, purpose}` explicitly. Every field has a home in a Rego expression.
- Produce **obligations**, not just allow/deny. Step-up, mask, log, notify.
- Use **explicit deny with a reason** for known deny classes; default-deny is only for "no rule matched."
- Refuse `http.send` and mid-evaluation PIP calls. The input is the input; data is the bundle.
- Use `opa check --strict`. Strict mode catches typos that non-strict mode silently miscomputes.
- The policy bundle is the PAP artifact handed to `agent-platform-engineer`; the SLO around it is theirs.

Chapter 4 reauthors the same decision in [AWS Cedar](https://www.cedarpolicy.com/) and compares the two substrates on expressibility, performance, auditability, and tooling — plus when the right answer is a managed substrate like [AWS Verified Permissions](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html) or [Permit.io](https://www.permit.io/) rather than a self-run OPA cluster.
