# Lab 01 — The MCP Authorization handshake on the wire

**Duration:** 60–75 minutes.

**Objective.** Hand-walk the chapter 2 MCP Authorization trace one HTTP interaction at a time — parse a real `WWW-Authenticate` challenge, read a Protected Resource Metadata document, read an Authorization Server Metadata document, hand-construct a token-exchange request body, and decode a three-hop `act` chain inside a sample access token. Finish by checking the same token against chapter 5 Invariant 1 (audience narrowing) and Invariant 2 (scope narrowing on delegation). By the end you have reflexive familiarity with (a) which RFC each step of the trace pins, (b) what each document looks like on the wire, and (c) how the chapter-5 gateway invariants map back to specific fields in the token.

**Prerequisites.**

- Chapter 01 — *MCP as a governance substrate and the role boundary* (for the governance-decision vocabulary).
- Chapter 02 — *The MCP Authorization flow traced as a governance engineer* (the whole chapter; this lab is its hands-on companion).
- Chapter 05 — *The MCP tool-call authorization contract* (invariants 1 and 2).
- A terminal with `python3` (≥ 3.10), `jq`, and `curl` installed. No network access required — everything in this lab is hand-crafted.
- A working directory you can create files in.

**Why it matters.** Chapter 2 names ten governance decision points above the protocol. Reading the chapter tells you they exist; this lab makes you look at the exact field on the wire where each one lands — the `authorization_servers` list in the PRM (D2), the `resource` parameter in the token request (D4), the `aud` claim in the issued JWT (D4 enforcement), the `act` chain for delegation (ch 5 I2). The exercise prompts in `exercises/` ask you to produce governance artifacts for a specific fleet; this lab is the muscle memory those prompts sit on top of.

**Scope note.** No live MCP server is called. Every document in this lab is a local JSON file you author or inspect. The point is to see the shape, not to run a real handshake — exercise 01 covers that for a server from your own fleet.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-304-01/{challenges,metadata,tokens,scripts}
cd ~/lab-304-01
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-304-01` with the four subdirectories created.

---

## Step 2 — Parse the `WWW-Authenticate` challenge (trace step 2)

The first thing the client sees from the MCP server is an HTTP 401 carrying an [RFC 9728](https://datatracker.ietf.org/doc/rfc9728/) `resource_metadata` parameter. Save a representative challenge to disk:

Create `challenges/step-2.http`:

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="billing-mcp",
                  resource_metadata="https://billing-mcp.example.com/.well-known/oauth-protected-resource",
                  error="invalid_token"
Content-Type: application/json
Content-Length: 61

{"jsonrpc":"2.0","id":1,"error":{"code":-32001,"message":"unauthorized"}}
```

Now extract the `resource_metadata` URL the way a client's authorization code would. Create `scripts/parse_challenge.py`:

```python
#!/usr/bin/env python3
"""Parse a WWW-Authenticate: Bearer header and extract resource_metadata."""
import re
import sys

header = sys.stdin.read()
m = re.search(r'resource_metadata\s*=\s*"([^"]+)"', header)
if not m:
    sys.exit("no resource_metadata parameter")
print(m.group(1))
```

Run it:

```bash
chmod +x scripts/parse_challenge.py
grep -i "^WWW-Authenticate:" challenges/step-2.http \
  | ./scripts/parse_challenge.py
```

Expected: `https://billing-mcp.example.com/.well-known/oauth-protected-resource`

**Checkpoint.** You recovered the PRM URL from the challenge. This is trace step 2 → step 3 on the chapter-2 diagram.

---

## Step 3 — Read the Protected Resource Metadata document (trace step 4)

Save a representative PRM document the client would fetch at step 3. Create `metadata/prm.json`:

```json
{
  "resource": "https://billing-mcp.example.com",
  "authorization_servers": [
    "https://as.corp.example.com"
  ],
  "scopes_supported": [
    "invoices:read",
    "invoices:write",
    "refunds:write"
  ],
  "bearer_methods_supported": ["header"],
  "resource_documentation": "https://billing-mcp.example.com/docs",
  "resource_signing_alg_values_supported": ["ES256"]
}
```

Now read it as the chapter-2 decision points D1 and D2 would ask. Run:

```bash
jq '{resource, authorization_servers, scopes_supported}' metadata/prm.json
```

Expected (one AS; three scopes):

```json
{
  "resource": "https://billing-mcp.example.com",
  "authorization_servers": [
    "https://as.corp.example.com"
  ],
  "scopes_supported": [
    "invoices:read",
    "invoices:write",
    "refunds:write"
  ]
}
```

Now do the decision-point check this role would do before even continuing the flow. Create `metadata/approved_as_list.json` with the enterprise-approved AS allow-list:

```json
{
  "approved_authorization_servers": [
    "https://as.corp.example.com",
    "https://as.dr.corp.example.com"
  ]
}
```

Run:

```bash
jq -n --slurpfile prm metadata/prm.json --slurpfile approved metadata/approved_as_list.json '
  $prm[0].authorization_servers
  | map(select(. as $a | $approved[0].approved_authorization_servers | index($a) | not))
  | if length == 0 then "D2 pass: all advertised ASs are approved"
    else "D2 FAIL: unapproved AS(s): " + (.|tojson) end'
```

Expected: `"D2 pass: all advertised ASs are approved"`

Change `metadata/prm.json` temporarily to point at `https://auth.badvendor.com` and re-run — the output flips to a specific `D2 FAIL:` message. Revert before the next step.

**Checkpoint.** You executed decision point **D2** in code: the PRM is read, the advertised AS is diffed against the enterprise allow-list, and divergence produces a specific finding rather than silently proceeding.

---

## Step 4 — Read the Authorization Server Metadata document (trace step 6)

Save a representative [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) AS metadata document. Create `metadata/as-metadata.json`:

```json
{
  "issuer": "https://as.corp.example.com",
  "authorization_endpoint": "https://as.corp.example.com/oauth/authorize",
  "token_endpoint": "https://as.corp.example.com/oauth/token",
  "registration_endpoint": "https://as.corp.example.com/oauth/register",
  "jwks_uri": "https://as.corp.example.com/.well-known/jwks.json",
  "scopes_supported": ["invoices:read", "invoices:write", "refunds:write"],
  "grant_types_supported": [
    "authorization_code",
    "refresh_token",
    "urn:ietf:params:oauth:grant-type:token-exchange"
  ],
  "token_endpoint_auth_methods_supported": [
    "private_key_jwt",
    "tls_client_auth"
  ],
  "code_challenge_methods_supported": ["S256"],
  "dpop_signing_alg_values_supported": ["ES256"],
  "response_types_supported": ["code"],
  "require_pushed_authorization_requests": true
}
```

Four fields are governance-relevant on this document; read them with `jq`:

```bash
jq '{
  dcr_available: (.registration_endpoint != null),
  pkce_methods: .code_challenge_methods_supported,
  token_exchange_supported: (.grant_types_supported | index("urn:ietf:params:oauth:grant-type:token-exchange") != null),
  pushed_authz_required: .require_pushed_authorization_requests
}' metadata/as-metadata.json
```

Expected:

```json
{
  "dcr_available": true,
  "pkce_methods": ["S256"],
  "token_exchange_supported": true,
  "pushed_authz_required": true
}
```

Three of these correspond directly to decision points from chapter 2:

- `registration_endpoint` presence → **D3** (DCR gating). The decision point says DCR MUST require an initial access token bound to a pre-approved client template; the AS's advertising the endpoint is not sufficient — the client-template gating lives outside the metadata.
- `code_challenge_methods_supported` containing `S256` → the OAuth 2.1 floor (PKCE) is available (trace step 9).
- `token_exchange_supported` → **chapter 5 Invariant 2** is enforceable at this AS (ch 5 scope-exchange rules on delegation).

**Checkpoint.** You inspected the AS metadata and named which chapter-2 decision point each load-bearing field corresponds to.

---

## Step 5 — Hand-construct the token-exchange request (trace step 12)

Decision point **D4** (audience narrowing per RFC 8707) is the step where governance either holds or fails. Build the exact POST body the client sends at trace step 12 — including the mandatory `resource` parameter.

Create `tokens/token-request.form`:

```
grant_type=authorization_code
&code=<the-code-from-step-11>
&code_verifier=<the-PKCE-verifier>
&redirect_uri=https%3A%2F%2Fclient.corp.example.com%2Fcb
&client_id=mcp-client-billing-01
&resource=https%3A%2F%2Fbilling-mcp.example.com
&scope=invoices%3Aread
```

Now render it as `curl` would send it. From the working directory:

```bash
# shown for reading; do not execute — this would fail without a real AS
cat <<'EOF'
POST /oauth/token HTTP/1.1
Host: as.corp.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=<the-code>&code_verifier=<verifier>&redirect_uri=https%3A%2F%2Fclient.corp.example.com%2Fcb&client_id=mcp-client-billing-01&resource=https%3A%2F%2Fbilling-mcp.example.com&scope=invoices%3Aread
EOF
```

Three fields from this body are the entire D4 contract:

- `resource` MUST equal the exact MCP server URL (from `metadata/prm.json` field `resource`). Omit it and D4 fails on the client side; the AS MUST reject a request missing or ambiguous `resource` (D4 enforcement on the AS side).
- `scope` is the minimum capability needed for the planned call. Not "everything the server supports."
- `code_verifier` closes the PKCE loop from trace step 9 — [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636).

**Checkpoint.** You authored a token request in which D4 holds (single `resource` equal to the MCP server URL; narrow `scope`).

---

## Step 6 — Decode a representative three-hop `act` chain (trace step 13, ch 5 I2)

The AS returns an access token. Chapter 2 shows the single-hop payload; chapter 5 and chapter 7 add the delegation case. Save a three-hop sample token payload — this is the token that would be presented at the gateway after an orchestrator agent delegates underwriting to a specialist and the specialist calls `billing-mcp-stripe`.

Create `tokens/sample-jwt-payload.json`:

```json
{
  "iss": "https://as.corp.example.com",
  "sub": "alice@example.com",
  "act": {
    "sub": "specialist-agent-vendor-ab@vendor.example.net",
    "act": {"sub": "orchestrator-agent-prod-7a9f@corp.example.com"}
  },
  "aud": "https://billing-mcp.stripe.example.com",
  "scope": "refunds:write",
  "upstream_iss": "https://as.vendor.example.net",
  "upstream_jti": "t2-aa14-...",
  "iat": 1731672010,
  "exp": 1731672310,
  "jti": "t3-bb25-..."
}
```

Walk the `act` chain from innermost to outermost:

```bash
jq -n --slurpfile t tokens/sample-jwt-payload.json '
  def walk($x; $depth):
    if $x | type == "object" and has("sub") then
      "hop " + ($depth|tostring) + ": " + $x.sub,
      ($x.act // null | if . == null then empty else walk(.; $depth + 1) end)
    else empty end;
  [walk($t[0]; 0)] | .[]'
```

Expected (reading outward through `act` from the current caller back to the human):

```
hop 0: alice@example.com
hop 1: specialist-agent-vendor-ab@vendor.example.net
hop 2: orchestrator-agent-prod-7a9f@corp.example.com
```

Four observations to internalise about what you just printed:

- **`sub` stays the human** on every hop. The human is the principal; each agent appears in `act`.
- `act[0]` is the current actor; `act[n]` is the topmost caller. This is the [RFC 8693 §4.1](https://www.rfc-editor.org/rfc/rfc8693) convention — the one chapter 7 inherits.
- `upstream_iss` + `upstream_jti` record the token this one was exchanged from — the audit plane walks these backward to assemble the full provenance graph.
- `aud` has exactly one value — chapter 5 Invariant 1. More than one, or a value outside the fleet's approved resource set, would be an `aud_too_broad` deny.

**Checkpoint.** You have a `tokens/sample-jwt-payload.json` whose `act` chain decodes to the expected three hops, and you named which chapter-5 / chapter-7 invariant each cross-cutting field supports.

---

## Step 7 — Run the chapter-5 Invariant 1 check against the sample token

Hand-author the gateway-side check from chapter 5 as a short Python script so you see the exact deny reasons in the receipt. Create `scripts/invariant_1.py`:

```python
#!/usr/bin/env python3
"""Evaluate chapter-5 Invariant 1 (audience narrowing) against a JWT payload."""
import json
import sys

APPROVED_RESOURCES = {
    "billing-mcp-stripe":  "https://billing-mcp.stripe.example.com",
    "crm-mcp":             "https://crm-mcp.example.com",
    "docs-mcp":            "https://docs-mcp.example.com",
}
APPROVED_FOR_FLEET = {
    "underwriting-prod": {"billing-mcp-stripe"},
    "sales-prod":        {"crm-mcp", "docs-mcp"},
}

def evaluate(payload, target_server_id, fleet_id):
    token_aud = payload.get("aud")
    token_aud = token_aud if isinstance(token_aud, list) else [token_aud]
    target_url = APPROVED_RESOURCES[target_server_id]
    if target_url not in token_aud:
        return {"decision": "deny", "reason": "aud_mismatch",
                "detail": {"token_aud": token_aud, "target": target_url}}
    approved_urls = {APPROVED_RESOURCES[s] for s in APPROVED_FOR_FLEET[fleet_id]}
    broad = [u for u in token_aud if u not in approved_urls]
    if broad:
        return {"decision": "deny", "reason": "aud_too_broad",
                "detail": {"extra": broad}}
    return {"decision": "allow"}

if __name__ == "__main__":
    payload = json.load(open(sys.argv[1]))
    target = sys.argv[2]
    fleet  = sys.argv[3]
    print(json.dumps(evaluate(payload, target, fleet), indent=2))
```

Run it against the sample token for the `billing-mcp-stripe` target and the `underwriting-prod` fleet:

```bash
python3 scripts/invariant_1.py tokens/sample-jwt-payload.json billing-mcp-stripe underwriting-prod
```

Expected:

```json
{"decision": "allow"}
```

Now break the token's audience deliberately. Create `tokens/broad-aud.json` as a copy of `sample-jwt-payload.json` with `"aud"` changed to a list:

```json
"aud": [
  "https://billing-mcp.stripe.example.com",
  "https://crm-mcp.example.com",
  "https://docs-mcp.example.com"
]
```

Run the check again:

```bash
python3 scripts/invariant_1.py tokens/broad-aud.json billing-mcp-stripe underwriting-prod
```

Expected:

```json
{
  "decision": "deny",
  "reason": "aud_too_broad",
  "detail": {
    "extra": [
      "https://crm-mcp.example.com",
      "https://docs-mcp.example.com"
    ]
  }
}
```

The target URL is in `aud`, so the first check passes; the extras are both outside the `underwriting-prod` fleet's approved resource set, so the second check denies with `aud_too_broad`. This is the exact deny-reason surface chapter 5 Invariant 1's pseudocode emits.

**Checkpoint.** You observed Invariant 1 accept the narrowed audience and reject the broad audience with a specific reason that an auditor can bucket on.

---

## Step 8 — Map each step of your trace to a governance decision point

Open a scratch `trace-annotations.md` in the working directory. For each step you walked, write one line linking the step to the decision point it exercises. The target shape:

```markdown
| Step | On-the-wire artifact (file) | Decision point / invariant | What a failure looks like |
|---|---|---|---|
| 2 | challenges/step-2.http | — (just the challenge) | missing resource_metadata parameter — client cannot discover PRM |
| 3-4 | metadata/prm.json | D1 (registry membership), D2 (authoritative AS) | PRM advertises an AS not on approved_authorization_servers list |
| 5-6 | metadata/as-metadata.json | D3 (DCR gating), D4 (audience narrowing path) | registration_endpoint exists with no client-template gating |
| 7-8 | — (DCR response) | D3 enforcement | AS returns a client_id without initial-access-token gating |
| 9-11 | — (authorization code + PKCE) | — (OAuth 2.1 floor) | missing code_challenge → authorization-code injection |
| 12 | tokens/token-request.form | D4 (RFC 8707 Resource Indicators) | missing resource param → broad aud at mint time |
| 13 | tokens/sample-jwt-payload.json | ch 5 I1 (audience), ch 5 I2 (act chain) | aud array includes resources outside fleet |
| 14-15 | — (gateway admission) | ch 5 I1–I7 all evaluated per-call | invariant breaks → deny with specific reason |
```

Fill it in from your own files. This is the artifact exercise-01 asks you to produce in full for a server from your own fleet; here you have the skeleton populated against the canonical scenario.

**Checkpoint.** `trace-annotations.md` names a specific decision point (D1–D10, or a chapter-5 invariant) for each step of the trace, pointing at the file you have on disk for that step.

---

## Step 9 — Simulate the confused-deputy attack and watch D4 refuse it

Chapter 2's "Failure C — Token issued without resource narrowing" is the confused-deputy setup. Reproduce it in your check.

Edit `tokens/token-request.form` to delete the `&resource=https%3A%2F%2Fbilling-mcp.example.com` line. Run through the mental check at the AS side:

> "The spec allows this if resource is optional for the deployment. D4 says the AS MUST reject it."

Now simulate what happens if that misconfigured AS does issue a token with a broad `aud`. Create `tokens/missing-resource.json` with `aud` listing every registered resource:

```json
{
  "iss": "https://as.corp.example.com",
  "sub": "alice@example.com",
  "aud": [
    "https://billing-mcp.stripe.example.com",
    "https://crm-mcp.example.com",
    "https://docs-mcp.example.com",
    "https://internal-admin.example.com"
  ],
  "scope": "invoices:read",
  "iat": 1731672010,
  "exp": 1731672310,
  "jti": "bad-01"
}
```

Run the Invariant 1 check:

```bash
python3 scripts/invariant_1.py tokens/missing-resource.json billing-mcp-stripe underwriting-prod
```

Expected:

```json
{
  "decision": "deny",
  "reason": "aud_too_broad",
  "detail": {
    "extra": [
      "https://crm-mcp.example.com",
      "https://docs-mcp.example.com",
      "https://internal-admin.example.com"
    ]
  }
}
```

Observations:

- The token verifies against the AS's JWKS. The signature is fine.
- The protocol executed flawlessly.
- The governance position (D4 at the AS, plus Invariant 1 at the gateway) is what blocks the call. Chapter 2's whole point: the protocol and the governance plane are orthogonal — and the gateway must reject even when the protocol says "sure."

**Checkpoint.** You reproduced the confused-deputy failure mode end-to-end on paper and watched the gateway invariant catch it.

---

## Final checkpoint

You now have:

1. A **challenge document** (`challenges/step-2.http`) and a script that extracts the PRM URL from it (`scripts/parse_challenge.py`).
2. A **PRM document** (`metadata/prm.json`), an **AS metadata document** (`metadata/as-metadata.json`), and a **jq check** that runs decision point **D2** against them.
3. A **token-exchange request body** (`tokens/token-request.form`) that holds decision point **D4** (`resource` parameter present and equal to the MCP server URL).
4. A **three-hop sample JWT payload** (`tokens/sample-jwt-payload.json`) and a **jq walker** that prints the `act` chain in the order the chapter-7 audit plane reads it.
5. A **Python check for chapter-5 Invariant 1** (`scripts/invariant_1.py`) and two fixtures (`sample-jwt-payload.json`, `broad-aud.json`, `missing-resource.json`) that exercise the allow path, the `aud_too_broad` deny, and the confused-deputy deny.
6. A **trace-annotation table** (`trace-annotations.md`) that maps each step of the trace to a specific decision point or invariant and the file on disk that represents it.

**What to do with the output.** Keep `~/lab-304-01/` as a reference. Exercise 01 asks you to produce the same trace + decision-point table for a specific onboarded MCP server from your own fleet — the artifacts here are the canonical scenario the exercise's custom version should mirror. Lab 02 builds on this by signing a tool manifest and running the chapter-5 Invariant 4 check against it.

**Stretch (optional, not evaluated).**

- Add a `scripts/invariant_2.py` that walks the `act` chain and asserts (i) depth ≤ 5, (ii) each hop's `sub` is unique (no loops — chapter 7 "Delegation loop" defence), (iii) `upstream_iss` matches what the inter-tenant trust registry allows.
- Swap `metadata/prm.json`'s `authorization_servers` for an unapproved URL and confirm your D2 jq check fails with a specific unapproved AS listed in the output — exactly how a registry-linter finding would read.
- Use `python3 -c 'import jwt, json; print(jwt.encode(json.load(open("tokens/sample-jwt-payload.json")), "demo-key", algorithm="HS256"))'` to produce an actual JWT string (install `PyJWT` with `pip install pyjwt`); `python3 -c 'import jwt, sys; print(jwt.decode(sys.stdin.read().strip(), "demo-key", algorithms=["HS256"]))'` to decode. The signature is demo-grade; the point is the envelope.
- Extend `trace-annotations.md` with a "deny reason surface" column that lists the specific string the gateway would emit for each failure (`aud_mismatch`, `aud_too_broad`, `scope_not_narrowed`, `manifest_signature_invalid`, `unknown_tool`, …). This is the vocabulary the chapter-10 OWASP-crosswalk tests will cite when they assert what a given threat's deny reason should be.
