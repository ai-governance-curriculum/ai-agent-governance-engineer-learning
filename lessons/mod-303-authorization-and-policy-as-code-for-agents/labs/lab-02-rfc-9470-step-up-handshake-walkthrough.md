# Lab 02 — Walking the RFC 9470 step-up handshake end to end

**Duration:** 75–90 minutes.

**Objective.** Drive the chapter-7 six-step step-up handshake by hand against a locally-evaluated Rego policy: (1) the PDP decides the current `acr` is insufficient and emits a `step_up_required` **obligation**; (2) the PEP converts the obligation into an RFC 9470 `insufficient_user_authentication` **WWW-Authenticate** challenge; (3) the agent/user return through the authorization endpoint at the required `acr`; (4) a fresh token is minted with elevated `acr` + `auth_time`; (5) the retry PDP call is admitted. Then: observe how **incident mode** tightens the matrix without a code change.

**Prerequisites.**

- Chapter 03 — *OPA and Rego policies for the composite agent principal* (specifically the obligation grammar and the chapter-3 Rego skeleton).
- Chapter 07 — *Just-in-time elevation with RFC 9470 Step-Up Authentication*.
- Lab 01 completed — the `opa eval` loop and chapter-2 PDP input shape are familiar.
- A terminal with `opa` installed (`opa version` ≥ 0.70). No network required.
- Familiarity with reading JSON output; a text editor to patch JSON files.

**Why it matters.** Chapter 7 is dense with wire formats (`WWW-Authenticate`, `acr_values`, `max_age`, `authorize?acr_values=...&max_age=0`, the `acr`/`amr`/`auth_time` triple). Reading the chapter builds intuition; walking the handshake end to end turns it into muscle memory. By the end you will have constructed each wire artifact by hand and seen exactly where the PDP decision flips from `deny+obligation` to `allow`.

**Scope note.** There is no running AS or IdP in this lab. You simulate the AS's token mint by editing the session fields in the PDP input JSON — that is the point where a real AS would have put the elevated `acr` into a newly-minted JWT. The lab's focus is the policy-decision flip and the obligation→challenge translation; the AS side is tested in mod-302's labs.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-303-02/{policies,inputs,data}
cd ~/lab-303-02
```

Expected: `ls` shows `policies/`, `inputs/`, and `data/`.

**Checkpoint.** You are in `~/lab-303-02`.

---

## Step 2 — Author the step-up matrix as policy data

The step-up matrix is a per-fleet policy artifact (chapter 7 "Which actions require step-up — the matrix this role authors"). Keep it in `data/` so the chapter-9 regression suite can test both default and incident-mode states without rebuilding the bundle.

Create `data/data.json`:

```json
{
  "customer_ops": {
    "policy_version": "lab-02-v0.1",
    "acr_rank": {
      "urn:myorg:auth:password":     1,
      "urn:myorg:mfa:totp":          2,
      "urn:myorg:mfa:webauthn":      3,
      "urn:myorg:mfa:hardware_fido": 4
    },
    "stepup_matrix": {
      "payments:transfer": [
        {"when": {"amount_gt": 50000},
         "required_acr": "urn:myorg:mfa:webauthn", "max_age": 60},
        {"when": {"amount_gt": 0},
         "required_acr": "urn:myorg:mfa:totp",     "max_age": 300}
      ],
      "pii:export": [
        {"when": {}, "required_acr": "urn:myorg:mfa:webauthn", "max_age": 60}
      ]
    },
    "incident_overrides": {
      "payments:transfer": [
        {"when": {"amount_gt": 5000},
         "required_acr": "urn:myorg:mfa:webauthn", "max_age": 30},
        {"when": {"amount_gt": 0},
         "required_acr": "urn:myorg:mfa:totp",     "max_age": 60}
      ]
    }
  }
}
```

Four properties to notice:

- `acr_rank` is the enumerated vocabulary — chapter 7 "Four properties of a good matrix" names enumeration as non-negotiable.
- `stepup_matrix` is **ordered**: the first entry whose `when` clause matches wins. The $50k-first ordering is deliberate — the stricter entry comes first so the PDP never satisfies the matrix via the weaker rule when the stronger one applies.
- `incident_overrides` tightens, not relaxes (chapter 7 "Step-up under incident conditions" — "the matrix is tightened, not relaxed").
- No action is "unlisted and allowed" — a mature fleet puts an entry for every writing action.

**Checkpoint.** `data/data.json` is valid JSON.

---

## Step 3 — Author the step-up-aware policy

Create `policies/stepup.rego`. The policy encodes chapter 7's "Step 2 — the PDP decides insufficient `acr`, not the PEP" — the PDP evaluates the matrix, compares against the token's current `acr` and `auth_time`, and emits a `step_up_required` obligation when short.

```rego
package customer_ops.main

import future.keywords.in
import future.keywords.if
import future.keywords.every

# ---------------- Default-deny ----------------
default decision := {
    "allow": false,
    "reason": "no rule matched (default deny)",
    "obligations": [],
}

# ---------------- Allow — acr satisfies the matrix and is fresh ----------------
decision := out if {
    matrix_entry := applicable_entry(input.action, input.resource.attrs, input.context.incident_mode)
    acr_satisfies_required(input.principal.session.acr, matrix_entry.required_acr)
    acr_is_fresh(input.principal.session.auth_time, input.context.now_epoch, matrix_entry.max_age)
    out := {
        "allow": true,
        "reason": sprintf("acr %q meets %q, fresh within %ds",
            [input.principal.session.acr, matrix_entry.required_acr, matrix_entry.max_age]),
        "obligations": [{"type": "audit_attribute",
                         "name": "acr_at_decision",
                         "value": input.principal.session.acr}],
        "policy_version": data.customer_ops.policy_version,
    }
}

# ---------------- Deny — acr insufficient; emit the step-up obligation ----------------
decision := out if {
    matrix_entry := applicable_entry(input.action, input.resource.attrs, input.context.incident_mode)
    not acr_satisfies_required(input.principal.session.acr, matrix_entry.required_acr)
    out := {
        "allow": false,
        "reason": sprintf("action %q requires acr=%q; session has %q",
            [input.action, matrix_entry.required_acr, input.principal.session.acr]),
        "obligations": [{
            "type":     "step_up_required",
            "acr":      matrix_entry.required_acr,
            "max_age":  matrix_entry.max_age,
            "within":   300,
        }],
    }
}

# ---------------- Deny — acr strong enough, but stale ----------------
decision := out if {
    matrix_entry := applicable_entry(input.action, input.resource.attrs, input.context.incident_mode)
    acr_satisfies_required(input.principal.session.acr, matrix_entry.required_acr)
    not acr_is_fresh(input.principal.session.auth_time, input.context.now_epoch, matrix_entry.max_age)
    out := {
        "allow": false,
        "reason": sprintf("acr %q fresh window %ds exceeded (auth_time=%d, now=%d)",
            [input.principal.session.acr, matrix_entry.max_age,
             input.principal.session.auth_time, input.context.now_epoch]),
        "obligations": [{
            "type":     "step_up_required",
            "acr":      matrix_entry.required_acr,
            "max_age":  matrix_entry.max_age,
            "within":   300,
        }],
    }
}

# ---------------- Matrix lookup ----------------
# applicable_entry picks the first matching row, honouring incident-mode override.
applicable_entry(action, attrs, incident) := entry if {
    incident == true
    rows := data.customer_ops.incident_overrides[action]
    entry := first_matching(rows, attrs)
}

applicable_entry(action, attrs, incident) := entry if {
    incident == false
    rows := data.customer_ops.stepup_matrix[action]
    entry := first_matching(rows, attrs)
}

# first_matching walks rows in order and picks the first that matches.
first_matching(rows, attrs) := rows[i] if {
    some i
    row_matches(rows[i].when, attrs)
    every j in numbers.range(0, i - 1) {
        not row_matches(rows[j].when, attrs)
    }
}

row_matches(when, attrs) if {
    not when.amount_gt
}

row_matches(when, attrs) if {
    attrs.amount > when.amount_gt
}

# ---------------- acr / auth_time helpers ----------------
acr_satisfies_required(current, required) if {
    data.customer_ops.acr_rank[current] >= data.customer_ops.acr_rank[required]
}

acr_is_fresh(auth_time, now, max_age) if {
    (now - auth_time) <= max_age
}
```

Strict-check it:

```bash
opa check --strict policies/
```

Expected: no output, exit code `0`.

**Checkpoint.** The policy parses and strict-checks clean. If you get a complaint, re-read the error — common first-pass issues are a missing `import future.keywords.in` or a missing key in `acr_rank`.

---

## Step 4 — Author the initial PDP input — stale `totp`, high-value transfer

Create `inputs/01-initial-request.json`. The agent requests `payments:transfer` for $60,000 on a session whose `acr` is `urn:myorg:mfa:totp` with `auth_time` 20 minutes ago — exactly the chapter-7 scenario.

```json
{
  "principal": {
    "user":  {"sub": "alice@example.com"},
    "agent": {"id": "finance-agent-prod-i-07", "name": "finance-agent", "tier": 2},
    "session": {
      "id": "s_01HXK",
      "acr": "urn:myorg:mfa:totp",
      "auth_time": 1733040000,
      "step_up_status": "none"
    },
    "chain": [
      {"sub": "alice@example.com",            "iat": 1733040010},
      {"sub": "finance-agent-prod-i-07",      "iat": 1733040012}
    ],
    "purpose": "transfer_funds_for_requesting_user"
  },
  "action":   "payments:transfer",
  "resource": {"type": "transfer", "attrs": {"amount": 60000}},
  "context":  {"now_epoch": 1733041200, "incident_mode": false}
}
```

Note: `auth_time = 1733040000`, `now_epoch = 1733041200` — that is 20 minutes (1200 s) ago.

**Checkpoint.** The JSON parses.

---

## Step 5 — Evaluate — observe the step-up obligation

```bash
opa eval \
  --data policies/ \
  --data data/data.json \
  --input inputs/01-initial-request.json \
  'data.customer_ops.main.decision'
```

Expected `value`:

```json
{
  "allow": false,
  "reason": "action \"payments:transfer\" requires acr=\"urn:myorg:mfa:webauthn\"; session has \"urn:myorg:mfa:totp\"",
  "obligations": [{
    "type":    "step_up_required",
    "acr":     "urn:myorg:mfa:webauthn",
    "max_age": 60,
    "within":  300
  }]
}
```

The PDP has emitted the obligation. Read it as chapter 7 reads it: *the PDP does not know how to step the user up; it only names what is required. The PEP's job is to translate the obligation into an RFC 9470 challenge.*

**Checkpoint.** You have a deny with an `obligations[0].type == "step_up_required"` naming `acr=urn:myorg:mfa:webauthn` and `max_age=60`.

---

## Step 6 — Translate the obligation into an RFC 9470 WWW-Authenticate header

Chapter 7 "Step 3 — the challenge wire format" and [RFC 9470 §3](https://www.rfc-editor.org/rfc/rfc9470) give the exact shape. Author it by hand into `inputs/02-www-authenticate.http`:

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="insufficient_user_authentication",
  error_description="A fresher webauthn authentication is required to perform this action.",
  acr_values="urn:myorg:mfa:webauthn",
  max_age="0"
```

A real PEP would construct this header programmatically from the obligation:

- `error="insufficient_user_authentication"` is the RFC 9470 error code — this specific string, not `invalid_token` and not `insufficient_scope`.
- `acr_values` ← `obligation.acr`.
- `max_age="0"` ← for the initial elevation; a positive value would mean "must have been within the last N seconds." Chapter 7 "`max_age` — the freshness window" names 30–300 s as the usual range for the subsequent re-check; the initial challenge is `max_age="0"` so the authentication event must have just happened.

**Checkpoint.** You have the file and can read each parameter back to its obligation field.

---

## Step 7 — Construct the authorize request the agent sends back to the AS

Chapter 7 "Step 4 — the agent requests a fresh token" gives the URL shape. Author it into `inputs/03-authorize-request.txt`:

```
GET /authorize?
  response_type=code
  &client_id=finance-agent-prod-i-07
  &redirect_uri=https%3A%2F%2Fagent.example.com%2Fcb%2Fi-07
  &code_challenge=<S256-of-verifier>
  &code_challenge_method=S256
  &scope=
  &resource=https%3A%2F%2Fmcp.example.com%2Fpayments
  &acr_values=urn%3Amyorg%3Amfa%3Awebauthn
  &max_age=0
  &state=<nonce>
```

Three things to notice:

- `acr_values` and `max_age` are **reflected** from the WWW-Authenticate challenge, not re-derived by the agent. The agent treats the challenge as a contract to echo back.
- `resource=...` carries the chapter-6 RFC 8707 resource indicator — this is the "token audience narrowing per downstream call" invariant. The re-mint stays narrow.
- `scope=` is empty because the authorization is RFC 9396-RAR-shaped in a real flow (chapter 6); a static-scope deployment would carry the original scope string here instead.

**Checkpoint.** You have the authorize-request URL with `acr_values` and `max_age` reflected from the challenge.

---

## Step 8 — Simulate the re-authenticated token

In a real flow, the user completes webauthn, the AS mints a new token with `acr=urn:myorg:mfa:webauthn` and `auth_time=<just now>`, and the agent re-attempts the tool call. Simulate this by copying the initial input and updating the session fields.

Create `inputs/04-elevated-request.json` as a copy of `inputs/01-initial-request.json` with these changes:

```json
"session": {
  "id": "s_01HXK",
  "acr": "urn:myorg:mfa:webauthn",
  "auth_time": 1733041190,
  "step_up_status": "fresh_within_300s"
},
...
"context":  {"now_epoch": 1733041200, "incident_mode": false}
```

(Keep `now_epoch` at `1733041200`; the new `auth_time = 1733041190` is 10 s old — well within the matrix's `max_age=60`.)

Everything else — chain, action, resource amount — is unchanged. The AS's job was to raise the `acr` and refresh the `auth_time`; the request itself does not widen.

**Checkpoint.** `inputs/04-elevated-request.json` parses and differs from `inputs/01-initial-request.json` only in `session.acr`, `session.auth_time`, and `session.step_up_status`.

---

## Step 9 — Re-evaluate — observe the allow

```bash
opa eval \
  --data policies/ \
  --data data/data.json \
  --input inputs/04-elevated-request.json \
  'data.customer_ops.main.decision'
```

Expected `value`:

```json
{
  "allow": true,
  "reason": "acr \"urn:myorg:mfa:webauthn\" meets \"urn:myorg:mfa:webauthn\", fresh within 60s",
  "obligations": [{
    "type":  "audit_attribute",
    "name":  "acr_at_decision",
    "value": "urn:myorg:mfa:webauthn"
  }],
  "policy_version": "lab-02-v0.1"
}
```

The chapter-7 six-step handshake is complete: deny-with-obligation → WWW-Authenticate challenge → authorize re-request → fresh token → allow. The audit record now has both the original challenge (step 5) and the elevated completion (step 9) — chapter 7 calls out this pair as the compliance evidence mod-308 captures.

**Checkpoint.** You have an allow. The whole lifecycle is now readable in your `~/lab-303-02/inputs/` directory.

---

## Step 10 — Observe the stale-elevated-acr branch

Chapter 7 "Step-up without `auth_time` freshness" names the trap: a token with `acr = webauthn` from six months ago is not fresh. Confirm the policy denies it.

Create `inputs/05-stale-elevated.json` — a copy of `inputs/04-elevated-request.json` with `session.auth_time` set to `1733040000` (20 minutes ago, same as the initial request) but keeping `acr = urn:myorg:mfa:webauthn`.

Evaluate:

```bash
opa eval \
  --data policies/ \
  --data data/data.json \
  --input inputs/05-stale-elevated.json \
  'data.customer_ops.main.decision'
```

Expected `value`:

```json
{
  "allow": false,
  "reason": "acr \"urn:myorg:mfa:webauthn\" fresh window 60s exceeded (auth_time=1733040000, now=1733041200)",
  "obligations": [{
    "type":    "step_up_required",
    "acr":     "urn:myorg:mfa:webauthn",
    "max_age": 60,
    "within":  300
  }]
}
```

Strong authenticator, stale session. The PDP still emits a `step_up_required` obligation — the agent must re-authenticate even though the authenticator class is already satisfied. This is the chapter-7 "freshness is a second check beyond strength" fact in action.

**Checkpoint.** You have observed the stale-but-strong deny.

---

## Step 11 — Observe the incident-mode tightening

Chapter 7 "Step-up under incident conditions" names the policy pattern: during a declared incident, the matrix tightens — the $50k threshold for `webauthn` drops to $5k. A $7,000 transfer that would allow at `totp` outside incident mode should deny in incident mode.

Create `inputs/06-incident-mode.json` with `resource.attrs.amount` reduced to `7000`, `session.acr` kept at `urn:myorg:mfa:totp`, `session.auth_time` set fresh (e.g. `1733041100` = 100 s ago — well under the default `max_age=300`), and `context.incident_mode` set to `true`:

```json
"session": {
  "id": "s_01HXK",
  "acr": "urn:myorg:mfa:totp",
  "auth_time": 1733041100,
  "step_up_status": "fresh_within_300s"
},
...
"resource": {"type": "transfer", "attrs": {"amount": 7000}},
"context":  {"now_epoch": 1733041200, "incident_mode": true}
```

First, confirm the pre-incident baseline. Create a sibling `inputs/06a-baseline.json` with the same `session` and `resource` but `context.incident_mode: false`. Evaluate:

```bash
opa eval --data policies/ --data data/data.json --input inputs/06a-baseline.json 'data.customer_ops.main.decision'
```

Expected: `allow: true` with `reason` naming `totp` (the default matrix's `amount_gt: 0` row admits $7k at totp freshness).

Now evaluate the incident-mode variant:

```bash
opa eval --data policies/ --data data/data.json --input inputs/06-incident-mode.json 'data.customer_ops.main.decision'
```

Expected `value`:

```json
{
  "allow": false,
  "reason": "action \"payments:transfer\" requires acr=\"urn:myorg:mfa:webauthn\"; session has \"urn:myorg:mfa:totp\"",
  "obligations": [{
    "type":    "step_up_required",
    "acr":     "urn:myorg:mfa:webauthn",
    "max_age": 30,
    "within":  300
  }]
}
```

Two chapter-7 facts just fired together:

- **Incident mode tightens, not relaxes** — the $5k threshold for `webauthn` now applies at $7k; the policy jumped from `totp` to `webauthn`.
- **It is a data flip, not a code change** — `context.incident_mode: true` is the only thing that changed; the same bundle produces both decisions. Chapter 7 "The incident tightening is a first-class policy artifact — not a code change, not a hotfix."

**Checkpoint.** You have the baseline allow and the incident-mode deny on the same `acr` and `amount`.

---

## Final checkpoint

You have, as artifacts:

1. A **step-up matrix** encoded as policy data (`data/data.json`) — enumerated `acr_rank`, threshold-ordered rows, incident overrides as a separate table.
2. A **step-up-aware Rego policy** (`policies/stepup.rego`) that reads the matrix and emits `step_up_required` obligations when the current session falls short.
3. A **wire-format WWW-Authenticate header** (`inputs/02-www-authenticate.http`) and the follow-up **authorize request** (`inputs/03-authorize-request.txt`) you authored by hand from the obligation payload.
4. Six fixture inputs exercising:
   - initial stale-totp deny (`01-initial-request.json`),
   - elevated-webauthn allow (`04-elevated-request.json`),
   - stale-elevated deny (`05-stale-elevated.json`),
   - incident-mode baseline allow (`06a-baseline.json`),
   - incident-mode tightened deny (`06-incident-mode.json`).

The six steps of chapter 7's handshake are now an executable thing in your workspace.

**What to do with the output.** The fixture inputs are a starter for a chapter-9 integration-test corpus around step-up (chapter 9 names `step_up_flows.yaml` as the canonical file). Exercise-02 and exercise-05 both ask for `step_up_required` obligations; this lab's policy is the shape they inherit. The `inputs/02-www-authenticate.http` artifact is what a PEP's RFC 9470 encoder emits — keep it as a reference when wiring one.

**Stretch (optional, not evaluated).**

- Add a `pii:export` scenario — a request whose `action` is `pii:export`, whose session is `webauthn` but with `auth_time` 120 s old (outside the 60 s `max_age`). Verify the stale-elevated deny fires.
- Add a CIBA-style path for a non-interactive agent (chapter 7 "Non-interactive agents"): a request whose `session.step_up_status == "pre_approved_window_until=<epoch>"` and the policy admits actions while the pre-approval window is live. (This is a mod-306 composition point; the policy mechanics are the same.)
- Compose with lab-01's chain validation: assemble a single `main.rego` that conjoins the lab-01 chain/scope/tier invariants with this lab's step-up matrix. Confirm the two deny classes (chain vs step-up) surface distinct `reason` strings and obligation payloads.
- Turn `inputs/01-initial-request.json` and `inputs/04-elevated-request.json` into a two-line golden corpus (`must_deny.jsonl` and `must_allow.jsonl`) in the chapter-9 shape. You now have two entries toward the regression suite.
