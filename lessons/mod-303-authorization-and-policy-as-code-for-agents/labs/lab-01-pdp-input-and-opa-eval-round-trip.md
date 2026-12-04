# Lab 01 — PDP input contract and `opa eval` round-trip

**Duration:** 60–75 minutes.

**Objective.** Hand-assemble a canonical chapter-2 PDP input for an agent request, write a minimal chapter-3-shaped Rego policy that answers it (default-deny, conjunctive allow across delegation/scope/tier invariants, obligation on the deny branch), and drive it with `opa eval` end to end. By the end you have reflexive familiarity with (a) the input shape every subsequent policy in this module consumes, (b) what an allow vs an explicit deny vs a default-deny actually looks like on the wire, and (c) why `opa check --strict` is non-negotiable in the policy CI from chapter 9.

**Prerequisites.**

- Chapter 01 — *Choosing the authorization model for an agent* (for the composite-principal shape).
- Chapter 02 — *The PDP / PEP split for the agent authorization plane* (especially "The input contract").
- Chapter 03 — *OPA and Rego policies for the composite agent principal* (especially the "A minimal end-to-end policy" walkthrough).
- A terminal with `opa` installed (`opa version` ≥ 0.70 — see [the OPA install page](https://www.openpolicyagent.org/docs/latest/#1-download-opa)).
- A working directory you can create files in. No network access required after OPA is installed.

**Why it matters.** The exercises in this module ask you to *author* bundles. This lab is one step upstream: it makes the canonical PDP input and the `opa eval` invocation muscle memory so that when exercise-02 asks for a non-trivial bundle, you are not simultaneously learning the input shape, the CLI, and the policy structure for the first time.

**Scope note.** The policy here is intentionally thinner than exercise-02's bundle — one action, one allow rule, a handful of invariants. The lab is about the loop (write → eval → observe → tweak), not about producing a shipping bundle.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-303-01/{policies,inputs,data}
cd ~/lab-303-01
```

Expected: `ls` shows `policies/`, `inputs/`, and `data/`.

**Checkpoint.** You are in `~/lab-303-01` with the three subdirectories created.

---

## Step 2 — Write the canonical PDP input

Create `inputs/canonical.json`. This is the chapter-2 "input contract" for a sales agent attempting to write a quote on behalf of Alice.

```json
{
  "principal": {
    "user": {
      "sub": "alice@example.com",
      "roles": ["sales-manager"],
      "attrs": {"region": "us-east", "department": "sales"},
      "tier": 2
    },
    "agent": {
      "id": "sales-agent-prod-i-04d",
      "name": "sales-agent",
      "version": "2026.12.1",
      "deployment": "prod-us-east",
      "fleet": "customer-ops",
      "tier": 2,
      "fingerprint": "sha256:cafebabe"
    },
    "session": {
      "id": "s_01HXK",
      "started_at": "2026-12-01T14:03:22Z",
      "acr": "urn:myorg:mfa:webauthn",
      "step_up_status": "fresh_within_300s",
      "ip": "203.0.113.17",
      "device_posture": "compliant",
      "scope": "quotes.write"
    },
    "chain": [
      {"sub": "alice@example.com",            "iat": 1733040010},
      {"sub": "router-agent-prod-i-07a",      "iat": 1733040012},
      {"sub": "sales-agent-prod-i-04d",       "iat": 1733040015}
    ],
    "purpose": "draft_quote_for_requesting_user"
  },
  "action": "quotes:write",
  "resource": {
    "type": "quote",
    "id": "Q-91221",
    "attrs": {
      "region": "us-east",
      "customer_id": "C-12345",
      "classification": "internal",
      "amount": 450000
    }
  },
  "context": {
    "now": "2026-12-01T14:05:00Z",
    "deployment_tier": 2,
    "incident_mode": false
  }
}
```

**Checkpoint.** `inputs/canonical.json` parses as JSON (`python3 -c 'import json; json.load(open("inputs/canonical.json"))'` exits 0).

Every field in this input appears somewhere in the policy you are about to write. The `principal.chain` is the chapter-3 delegation chain — element [0] is the user, element [n] is the acting agent, intermediates are the delegation path.

---

## Step 3 — Write the bundle data

Create `data/data.json`. OPA merges this into `data.*` namespaces alongside the policy's `data.*` references.

```json
{
  "customer_ops": {
    "policy_version": "lab-01-v0.1",
    "tiers": {
      "quotes:write": 2,
      "quotes:read":  3,
      "email:send":   2
    },
    "may_act": {
      "alice@example.com": ["router-agent-prod-i-07a"]
    }
  }
}
```

Three facts about this `data/` tree:

- `tiers["quotes:write"] = 2` — the minimum tier an acting agent must satisfy for this action (smaller is higher-privilege; the agent's tier must be `<=` required).
- `may_act["alice@example.com"]` names the intermediate agents in Alice's delegation path. The chapter-3 chain invariant walks this.
- `policy_version` is the chapter-10 "signed-bundle" handoff field; here we just put it in the returned decision so you can see where it comes from.

**Checkpoint.** `data/data.json` is valid JSON.

---

## Step 4 — Write the policy

Create `policies/main.rego`. This is a thinned version of the chapter-3 "A minimal end-to-end policy" walkthrough — one action (`quotes:write`), three cross-cutting invariants (delegation / scope / tier), one obligation on the explicit-deny branch.

```rego
package customer_ops.main

import future.keywords.in
import future.keywords.if
import future.keywords.every

# ---------------- Chapter 3: default-deny is non-negotiable ----------------
default decision := {
    "allow": false,
    "reason": "no rule matched (default deny)",
    "obligations": [],
}

# ---------------- Allow branch — conjunctive across invariants ----------------
decision := out if {
    input.action == "quotes:write"

    # Action-specific: a sales agent drafting a quote for the requesting user,
    # same region, pre-approved RAR purpose.
    input.principal.agent.name == "sales-agent"
    "sales-manager" in input.principal.user.roles
    input.principal.user.attrs.region == input.resource.attrs.region
    input.principal.purpose == "draft_quote_for_requesting_user"

    # Cross-cutting invariants — chapter 3's "allow is conjunctive"
    chain_is_valid
    scope_covers_action
    agent_tier_ge_required

    out := {
        "allow": true,
        "reason": "sales agent drafting a quote for the requesting user, same region",
        "obligations": [{
            "type": "audit_attribute",
            "name": "customer_id",
            "value": input.resource.attrs.customer_id,
        }],
        "policy_version": data.customer_ops.policy_version,
    }
}

# ---------------- Explicit deny — chain invariant failed ----------------
decision := out if {
    input.action == "quotes:write"
    not chain_is_valid
    out := {
        "allow": false,
        "reason": "delegation chain invariant failed",
        "obligations": [{
            "type": "audit_attribute",
            "name": "deny_class",
            "value": "delegation",
        }],
    }
}

# ---------------- Explicit deny — agent tier below required ----------------
decision := out if {
    input.action == "quotes:write"
    chain_is_valid
    not agent_tier_ge_required
    required := data.customer_ops.tiers[input.action]
    out := {
        "allow": false,
        "reason": sprintf("agent tier %d below required %d", [input.principal.agent.tier, required]),
        "obligations": [{
            "type": "audit_attribute",
            "name": "deny_class",
            "value": "tier",
        }],
    }
}

# ---------------- Invariants (chapter 3) ----------------

chain_is_valid if {
    count(input.principal.chain) >= 1

    # (a) The subject of chain[0] is the user.
    input.principal.chain[0].sub == input.principal.user.sub

    # (b) The last hop is the acting agent.
    last := input.principal.chain[count(input.principal.chain) - 1]
    last.sub == input.principal.agent.id

    # (c) Every intermediate hop is in the user's may_act list.
    every i, hop in input.principal.chain {
        intermediate(i, count(input.principal.chain))
        hop.sub in data.customer_ops.may_act[input.principal.user.sub]
    }

    # (d) Monotonic iat.
    every i, hop in input.principal.chain {
        i > 0
        hop.iat >= input.principal.chain[i - 1].iat
    }
}

intermediate(i, n) if {
    i > 0
    i < n - 1
}

scope_covers_action if {
    required := action_to_scope[input.action]
    required in split(input.principal.session.scope, " ")
}

action_to_scope := {
    "quotes:write": "quotes.write",
    "quotes:read":  "quotes.read",
    "email:send":   "email.send",
}

agent_tier_ge_required if {
    required := data.customer_ops.tiers[input.action]
    input.principal.agent.tier <= required
}
```

**Checkpoint.** `policies/main.rego` exists and is ~70 lines. Every chapter-3 pattern appears at least once — default-deny, conjunctive allow, explicit-deny-with-reason, obligations, `every` for universal quantification over the chain, and a `data`-backed tier table.

---

## Step 5 — Strict-check the policy

Run the type and reference checker. Chapter 3 names this as "a required step in the policy CI."

```bash
opa check --strict policies/
```

Expected output: no output, exit code `0`. If you get a complaint, re-read the error — strict mode is pedantic about unused imports, undefined references, and unreachable rules; every complaint is worth investigating before moving on.

**Checkpoint.** `echo $?` after `opa check` prints `0`.

---

## Step 6 — Evaluate the canonical input — observe the allow

Invoke `opa eval` with the policy, the data, and the input.

```bash
opa eval \
  --data policies/ \
  --data data/data.json \
  --input inputs/canonical.json \
  'data.customer_ops.main.decision'
```

Expected (reformatted):

```json
{
  "result": [{
    "expressions": [{
      "value": {
        "allow": true,
        "reason": "sales agent drafting a quote for the requesting user, same region",
        "obligations": [
          {"type": "audit_attribute", "name": "customer_id", "value": "C-12345"}
        ],
        "policy_version": "lab-01-v0.1"
      },
      "text": "data.customer_ops.main.decision",
      "location": {"row": 1, "col": 1}
    }]
  }]
}
```

Read every field once:

- `allow: true` — the conjunctive allow branch fired.
- `reason` — the human-readable explanation; auditors read this first (chapter 3 "Policies that cannot answer why").
- `obligations` — a list of first-class obligations the PEP must honour (chapter 2 "Obligations"); here, a single `audit_attribute` that emits the customer_id onto the audit log.
- `policy_version` — comes from `data.customer_ops.policy_version`, the chapter-10 signed-bundle tag.

**Checkpoint.** You have an allow with the expected obligation and policy_version in the output.

---

## Step 7 — Break the chain — observe explicit deny (delegation)

Chapter 3's "Explicit deny beats default-deny" rule says a known deny class should surface its cause on the wire. Break the chain and watch it fire.

Create `inputs/bad-chain.json` as a copy of `inputs/canonical.json` with `principal.chain[0].sub` changed from `alice@example.com` to `mallory@example.com`:

```bash
sed 's/"alice@example.com",            "iat": 1733040010/"mallory@example.com",         "iat": 1733040010/' \
  inputs/canonical.json > inputs/bad-chain.json
```

(If the `sed` feels brittle, just open `inputs/canonical.json` in your editor, copy to `inputs/bad-chain.json`, and edit the first `chain[0].sub`.)

Evaluate:

```bash
opa eval \
  --data policies/ \
  --data data/data.json \
  --input inputs/bad-chain.json \
  'data.customer_ops.main.decision'
```

Expected:

```json
{
  "allow": false,
  "reason": "delegation chain invariant failed",
  "obligations": [{
    "type": "audit_attribute",
    "name": "deny_class",
    "value": "delegation"
  }]
}
```

Specifically notice `obligations[0].value == "delegation"`. In production this `deny_class` is what mod-308's audit pipeline buckets on — it is how an incident responder knows which invariant failed at a glance without having to re-evaluate the policy.

**Checkpoint.** You have an explicit deny with `reason == "delegation chain invariant failed"` and `deny_class == "delegation"`.

---

## Step 8 — Break the tier — observe explicit deny (tier)

Copy `inputs/canonical.json` to `inputs/bad-tier.json` and set `principal.agent.tier` to `3` (bigger number = lower-privilege; the required is `2`, so the agent's tier is now *below* the floor).

```bash
sed 's/"tier": 2,\n      "fingerprint"/"tier": 3,\n      "fingerprint"/' \
  inputs/canonical.json > inputs/bad-tier.json
```

(If multi-line `sed` is awkward on your platform, just edit the file in place — change `agent.tier` from `2` to `3`, leaving `user.tier` at `2`.)

Evaluate:

```bash
opa eval \
  --data policies/ \
  --data data/data.json \
  --input inputs/bad-tier.json \
  'data.customer_ops.main.decision'
```

Expected:

```json
{
  "allow": false,
  "reason": "agent tier 3 below required 2",
  "obligations": [{
    "type": "audit_attribute",
    "name": "deny_class",
    "value": "tier"
  }]
}
```

The explicit deny carries the specific offence — "tier 3 below required 2" — rather than a generic "deny". Chapter 3's auditability discipline in action.

**Checkpoint.** You have an explicit deny with `reason` naming the tier mismatch and `deny_class == "tier"`.

---

## Step 9 — Fall through to default-deny — observe "no rule matched"

Now make a request the bundle has no action rule for. Copy `inputs/canonical.json` to `inputs/unknown-action.json` and change `"action": "quotes:write"` to `"action": "payments:transfer"` (the bundle only knows `quotes:write`; there is no matching allow branch and no matching explicit-deny branch).

Evaluate:

```bash
opa eval \
  --data policies/ \
  --data data/data.json \
  --input inputs/unknown-action.json \
  'data.customer_ops.main.decision'
```

Expected:

```json
{
  "allow": false,
  "reason": "no rule matched (default deny)",
  "obligations": []
}
```

The `default decision := ...` rule fired. Chapter 3 names this: "no rule matched" is a bug or a gap; the auditor needs to see it immediately, distinct from a specific-cause deny.

**Checkpoint.** You have the default-deny with `reason == "no rule matched (default deny)"` — a visibly different response from the explicit-deny branches in steps 7 and 8.

---

## Step 10 — Catch a typo with `opa check --strict`

Chapter 3's "Type-check with `opa check --strict`" names the failure mode: non-strict mode silently treats `input.principle.user.sub` (typo) as `undefined` — the rule then quietly fails to match and the request falls through to default-deny. In production that looks identical to a correct deny; in audit it looks identical; the typo lives on forever.

Open `policies/main.rego` and introduce a typo in the allow branch — change:

```rego
"sales-manager" in input.principal.user.roles
```

to:

```rego
"sales-manager" in input.principle.user.roles
```

Now run strict check:

```bash
opa check --strict policies/
```

Expected (approximately — your exact wording may differ):

```
policies/main.rego:17: rego_unsafe_var_error: var principle is unsafe
```

Strict mode catches it. Fix the typo back to `principal`, re-run `opa check --strict`, and confirm it passes again. Re-run the canonical eval from step 6 and confirm you still get the allow.

**Checkpoint.** You observed `opa check --strict` reject the typo, fixed it, and the canonical eval still returns the allow.

---

## Final checkpoint

You now have:

1. A **canonical PDP input** (`inputs/canonical.json`) that is the chapter-2 input-contract shape — the one every policy in this module consumes.
2. A **minimal chapter-3-shaped policy** (`policies/main.rego`) with default-deny, conjunctive allow across invariants, explicit deny with reason for known deny classes, and first-class obligations.
3. Four fixture inputs (`canonical`, `bad-chain`, `bad-tier`, `unknown-action`) that exercise the three deny paths and the happy path.
4. Hands-on experience with `opa eval` and `opa check --strict` — the two commands the chapter-9 CI pipeline runs on every bundle.

**What to do with the output.** Keep the `~/lab-303-01/` directory as a scratchpad. Exercise-02 asks you to author a full `customer-ops` bundle with eight requirements and a golden-corpus test suite — the muscle memory from this lab (input shape, data references, `opa eval` and `opa check --strict`) is the baseline the exercise builds on. Treat this lab's output as the "hello world" you came back to whenever a policy question becomes "wait, what does `opa eval` actually print for this case?"

**Stretch (optional, not evaluated).**

- Add a step-up obligation path: a fifth branch that denies with `step_up_required` when `resource.attrs.amount > 1000000` and `session.step_up_status != "fresh_within_300s"`. Verify it fires by editing `canonical.json` to raise the amount and drop the step-up status. (This is the chapter-7 wire; lab-02 covers the full handshake.)
- Add a `quotes:read` allow branch using the same invariants but with a weaker tier (tier 3 required). Verify the tier rule routes the allow correctly.
- Convert `inputs/bad-tier.json` into a `must_deny.jsonl` entry in the chapter-9 golden-corpus format (`{"name": ..., "input": ..., "expect": {"allow": false, "reason_contains": "tier"}}`). You now have the shape of the corpus exercise-02 expects.
- Pipe the eval output through `jq '.result[0].expressions[0].value'` to get just the decision JSON — useful for scripting the chapter-9 replay harness in lab-03.
