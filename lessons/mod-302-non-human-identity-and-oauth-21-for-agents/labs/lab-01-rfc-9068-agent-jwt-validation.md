# Lab 01 — RFC 9068 + agent-fingerprint JWT validation

**Duration:** 60–90 minutes.

**Objective.** Hand-build an RFC 9068 access token that also carries the chapter-5 agent-fingerprint, session-binding, `act` delegation chain, and DPoP confirmation claims, then implement the chapter-5 **12-step resource-server validation checklist** as a standard-library-only Python script. By the end you have a working validator that `PASS`es a well-formed agent token and `FAIL`s a small battery of regressions that exercise the floor rules from chapters 1, 3, 4, and 5.

**Prerequisites.**

- Chapter 01 — *OAuth 2.1 as the agent identity baseline* (banned flows, short-lived tokens).
- Chapter 03 — *Token exchange for on-behalf-of chains* (`act` / `may_act` semantics).
- Chapter 04 — *Sender-constrained tokens* (`cnf.jkt` for DPoP).
- Chapter 05 — *JWT claim profile for agent fingerprint and delegation*, especially the "Validation — the resource-server checklist" section.
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068).
- A terminal with `python3` ≥ 3.9 (standard library only — no `pip install`).
- A working directory you can create files in.

**Why it matters.** Chapter 5 states the 12-step checklist as the specification a platform engineer reads when they build the PEP. Reading the checklist is one thing; implementing it is the point where the subtle failures (a missing `typ: at+jwt`, a token whose `aud` is the client instead of the resource, a DPoP proof whose `jkt` does not match the token's `cnf.jkt`) stop being abstract. This lab builds the validator as a script you can commit alongside your resource servers, and uses it to catch the regressions the chapter warns about.

**Scope note on signing.** Chapter 5 is explicit that asymmetric signing (RS256, PS256, ES256, EdDSA) is required for anything crossing a trust boundary and HS256 is banned for cross-service use. This lab uses **HS256** purely because Python's standard library has no asymmetric signing (the `cryptography` package would be a third-party dependency). The validation *logic* — step 1 `typ`, step 2 `kid` lookup, step 3 signature verification, step 4 `iss`, step 5 `aud`, and so on — is identical regardless of the algorithm. Treat the HS256 use here as a scaffolding choice for the lab; your production validator must verify with the AS's public JWKS per chapter 5.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-302-01/{tokens,tools,fixtures}
cd ~/lab-302-01
```

Expected: `ls` shows `tokens/`, `tools/`, and `fixtures/`.

**Checkpoint.** You are in `~/lab-302-01` and the three subdirectories exist.

---

## Step 2 — Write the token minter

Create `tools/mint_token.py`. This emits a JWT with the full agent claim set from chapter 5, signed with HS256 for lab purposes.

```python
#!/usr/bin/env python3
"""Mint a sample RFC 9068 + agent-fingerprint JWT for lab validation.

HS256 is used here only because Python's stdlib does not ship asymmetric
signing. Per chapter 5, production access tokens MUST use asymmetric
signing (RS256, PS256, ES256, EdDSA). The validation logic in
validate_token.py is identical either way.
"""
from __future__ import annotations
import base64
import hashlib
import hmac
import json
import sys


SHARED_SECRET = b"lab-302-01-shared-secret-do-not-use-in-production"
SIGNING_KID = "lab-signing-key-2026"


def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")


def mint(payload: dict, header_overrides: dict | None = None) -> str:
    header = {
        "alg": "HS256",
        "typ": "at+jwt",
        "kid": SIGNING_KID,
    }
    if header_overrides:
        header.update(header_overrides)
    h = b64url(json.dumps(header, separators=(",", ":")).encode("utf-8"))
    p = b64url(json.dumps(payload, separators=(",", ":")).encode("utf-8"))
    signing_input = f"{h}.{p}".encode("ascii")
    sig = hmac.new(SHARED_SECRET, signing_input, hashlib.sha256).digest()
    return f"{h}.{p}.{b64url(sig)}"


def canonical_payload(now: int) -> dict:
    return {
        "iss": "https://as.example.com",
        "sub": "alice@example.com",
        "aud": "https://mcp.example.com/catalog",
        "exp": now + 600,
        "iat": now,
        "jti": "0f92a2c4-9ea1-4b7a-b2a1-8c0d9f2e2b3c",
        "client_id": "agent-fleet.sales.i-04d.9f3c2a",
        "scope": "mcp:catalog.read",
        "agent": {
            "id": "sales-agent",
            "version": "2026.12.1",
            "build": "sha256:1a8cdef",
            "deployment": "prod-us-east-2",
            "instance": "i-04d",
            "operator": "org:revops-team",
            "fleet": "customer-ops",
            "tier": "T2",
            "sdk": "anthropic-claude-agent-sdk@0.9.2",
        },
        "session": {
            "sid": "sess-7b2c9a3f1e",
            "parent_sid": "sess-6a1d4e7b",
            "task_id": "task-2ab8e0",
            "task_turn": 5,
        },
        "act": {
            "sub": "agent-fleet.router.r-21c.3e5e",
            "agent": {
                "id": "router-agent",
                "version": "2026.12.0",
                "instance": "r-21c",
            },
        },
        "cnf": {
            "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I",
        },
        "acr": "urn:agent-id-assurance:workload-attested",
        "amr": ["spiffe", "dpop"],
    }


def main():
    if len(sys.argv) != 3:
        print("usage: mint_token.py <fixture-name> <iat-seconds>", file=sys.stderr)
        return 2
    name, iat = sys.argv[1], int(sys.argv[2])
    payload = canonical_payload(iat)
    token = mint(payload)
    with open(f"tokens/{name}.jwt", "w", encoding="utf-8") as fh:
        fh.write(token)
    print(f"wrote tokens/{name}.jwt")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Now mint a well-formed token whose lifetime starts "now":

```bash
python3 tools/mint_token.py canonical "$(date +%s)"
```

Expected output: `wrote tokens/canonical.jwt`. Inspect the file — it is a single line with three dot-separated base64url segments.

**Checkpoint.** `tokens/canonical.jwt` exists and is a well-formed three-segment JWT.

---

## Step 3 — Write the validator

Create `tools/validate_token.py`. This implements the chapter-5 12-step checklist as a function that returns the list of failing checks (empty list = PASS).

```python
#!/usr/bin/env python3
"""Chapter-5 12-step validation of an RFC 9068 + agent-fingerprint JWT.

Standard library only. HS256 is verified against the shared secret; see
the lab's scope note on signing — production MUST use asymmetric with
the AS's JWKS.
"""
from __future__ import annotations
import base64
import hashlib
import hmac
import json
import sys
import time


SHARED_SECRET = b"lab-302-01-shared-secret-do-not-use-in-production"
KNOWN_KIDS = {"lab-signing-key-2026"}
EXPECTED_ISS = "https://as.example.com"
THIS_RS_AUDIENCE = "https://mcp.example.com/catalog"
REQUIRED_SCOPE = "mcp:catalog.read"
CLOCK_SKEW_SECONDS = 60
# Minimum assurance this resource server accepts (chapter 8).
MIN_ACR = "urn:agent-id-assurance:workload-attested"
# DPoP proof from the request, as a dict {"jkt": "..."} if DPoP was presented.
# In the lab we simulate a correct DPoP proof matching the canonical token.
SIMULATED_DPOP_PROOF_JKT = "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"


def b64url_decode(segment: str) -> bytes:
    padding = "=" * (-len(segment) % 4)
    return base64.urlsafe_b64decode(segment + padding)


def validate(token: str, now: int, dpop_jkt: str | None, seen_jti: set) -> list[str]:
    errors = []
    try:
        h_b64, p_b64, s_b64 = token.strip().split(".")
    except ValueError:
        return ["token is not a three-segment JWT"]

    try:
        header = json.loads(b64url_decode(h_b64))
        payload = json.loads(b64url_decode(p_b64))
    except Exception as exc:
        return [f"token header/payload is not valid JSON: {exc}"]

    # Step 1 — parse header; reject if typ != "at+jwt".
    if header.get("typ") != "at+jwt":
        errors.append(f"step-01: typ is {header.get('typ')!r}, expected 'at+jwt'")

    # Step 2 — pick signing key from JWKS by kid. Reject if unknown.
    if header.get("kid") not in KNOWN_KIDS:
        errors.append(f"step-02: kid {header.get('kid')!r} is not in known JWKS")

    # Step 3 — verify signature with the chosen alg. Reject on mismatch.
    if header.get("alg") != "HS256":
        errors.append(f"step-03: alg is {header.get('alg')!r}, expected 'HS256' in this lab")
    else:
        expected_sig = hmac.new(
            SHARED_SECRET, f"{h_b64}.{p_b64}".encode("ascii"), hashlib.sha256
        ).digest()
        if not hmac.compare_digest(expected_sig, b64url_decode(s_b64)):
            errors.append("step-03: signature verification failed")

    # Step 4 — validate iss against expected issuer.
    if payload.get("iss") != EXPECTED_ISS:
        errors.append(f"step-04: iss {payload.get('iss')!r} != {EXPECTED_ISS!r}")

    # Step 5 — validate aud includes this resource server.
    aud = payload.get("aud")
    aud_list = aud if isinstance(aud, list) else [aud] if aud else []
    if THIS_RS_AUDIENCE not in aud_list:
        errors.append(f"step-05: aud {aud!r} does not include {THIS_RS_AUDIENCE!r}")

    # Step 6 — validate exp not past, iat not future (with tolerance), nbf not future if present.
    if "exp" in payload and now > payload["exp"]:
        errors.append(f"step-06: token expired (exp={payload['exp']}, now={now})")
    if "iat" in payload and payload["iat"] > now + CLOCK_SKEW_SECONDS:
        errors.append(f"step-06: iat is in the future (iat={payload['iat']}, now={now})")
    if "nbf" in payload and payload["nbf"] > now + CLOCK_SKEW_SECONDS:
        errors.append(f"step-06: nbf is in the future (nbf={payload['nbf']}, now={now})")

    # Step 7 — validate jti not in local replay cache.
    jti = payload.get("jti")
    if not jti:
        errors.append("step-07: jti missing")
    elif jti in seen_jti:
        errors.append(f"step-07: jti {jti!r} already seen (replay)")
    else:
        seen_jti.add(jti)

    # Step 8 — validate cnf against sender proof (chapter 4).
    cnf = payload.get("cnf") or {}
    token_jkt = cnf.get("jkt")
    if not token_jkt:
        errors.append("step-08: cnf.jkt missing — token is not DPoP-bound")
    elif dpop_jkt is None:
        errors.append("step-08: no DPoP proof presented with the request")
    elif dpop_jkt != token_jkt:
        errors.append(
            f"step-08: DPoP proof jkt {dpop_jkt!r} does not match cnf.jkt {token_jkt!r}"
        )

    # Step 9 — validate scope against the required scope for the endpoint.
    scopes = set((payload.get("scope") or "").split())
    if REQUIRED_SCOPE not in scopes:
        errors.append(f"step-09: required scope {REQUIRED_SCOPE!r} not in {sorted(scopes)}")

    # Step 10 — evaluate authorization_details (RAR) against the specific action.
    # In this lab the RS does not require RAR; we only check well-formedness if present.
    if "authorization_details" in payload and not isinstance(
        payload["authorization_details"], list
    ):
        errors.append("step-10: authorization_details is not a JSON array")

    # Step 11 — walk the act chain and record it for audit (mod-308).
    act = payload.get("act")
    while isinstance(act, dict):
        if "sub" not in act:
            errors.append("step-11: act chain element missing sub")
            break
        act = act.get("act")

    # Step 12 — require minimum acr/amr for the endpoint.
    if payload.get("acr") != MIN_ACR:
        errors.append(f"step-12: acr {payload.get('acr')!r} below required {MIN_ACR!r}")

    return errors


def main():
    if len(sys.argv) < 2:
        print("usage: validate_token.py <token-file> [--no-dpop] [--now=<epoch>]", file=sys.stderr)
        return 2
    token_path = sys.argv[1]
    dpop_jkt = SIMULATED_DPOP_PROOF_JKT
    now = int(time.time())
    for arg in sys.argv[2:]:
        if arg == "--no-dpop":
            dpop_jkt = None
        elif arg.startswith("--now="):
            now = int(arg.split("=", 1)[1])
    with open(token_path, encoding="utf-8") as fh:
        token = fh.read()
    seen_jti: set = set()
    errors = validate(token, now, dpop_jkt, seen_jti)
    if errors:
        print(f"FAIL {token_path}")
        for e in errors:
            print(f"  - {e}")
        return 1
    print(f"PASS {token_path}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Checkpoint.** The file exists and `python3 -c "import tools.validate_token"` is not required — the script is standalone.

---

## Step 4 — PASS the canonical token

Run the validator against the token you minted in Step 2:

```bash
python3 tools/validate_token.py tokens/canonical.jwt
```

Expected output:

```
PASS tokens/canonical.jwt
```

**Checkpoint.** The canonical token passes all 12 steps.

---

## Step 5 — Break Step 1 (missing `typ: at+jwt`)

This is the RFC 9068 backstop against an ID token being passed off as an access token.

Mint a token with a wrong `typ` header. Add a small override script `fixtures/mint_wrong_typ.py`:

```python
#!/usr/bin/env python3
"""Mint a token whose typ header is 'JWT' instead of 'at+jwt'."""
import sys
sys.path.insert(0, "tools")
from mint_token import mint, canonical_payload

payload = canonical_payload(int(__import__("time").time()))
token = mint(payload, header_overrides={"typ": "JWT"})
with open("tokens/wrong_typ.jwt", "w", encoding="utf-8") as fh:
    fh.write(token)
print("wrote tokens/wrong_typ.jwt")
```

Run:

```bash
python3 fixtures/mint_wrong_typ.py
python3 tools/validate_token.py tokens/wrong_typ.jwt
```

Expected output includes:

```
FAIL tokens/wrong_typ.jwt
  - step-01: typ is 'JWT', expected 'at+jwt'
```

**Checkpoint.** You have observed the step-1 reject fire.

---

## Step 6 — Break Step 5 (wrong audience)

An attacker steals a token minted for the catalog MCP server and presents it at a scheduling MCP server. This is chapter-3's audience-rewrite primitive in action.

Mint a token whose `aud` points at the scheduling resource:

```python
# fixtures/mint_wrong_aud.py
#!/usr/bin/env python3
import sys, time
sys.path.insert(0, "tools")
from mint_token import mint, canonical_payload

p = canonical_payload(int(time.time()))
p["aud"] = "https://mcp.example.com/scheduling"
token = mint(p)
with open("tokens/wrong_aud.jwt", "w", encoding="utf-8") as fh:
    fh.write(token)
print("wrote tokens/wrong_aud.jwt")
```

Run:

```bash
python3 fixtures/mint_wrong_aud.py
python3 tools/validate_token.py tokens/wrong_aud.jwt
```

Expected output includes:

```
FAIL tokens/wrong_aud.jwt
  - step-05: aud 'https://mcp.example.com/scheduling' does not include 'https://mcp.example.com/catalog'
```

**Checkpoint.** You have observed the catalog resource server reject a token minted for the scheduling audience. This is the mechanic that makes chapter 3's "fat token = replay primitive" critique concrete.

---

## Step 7 — Break Step 8 (DPoP proof missing or mismatched)

The canonical token carries a `cnf.jkt`. Simulate a request that presents **no** DPoP proof (an attacker who stole the bearer form of the token):

```bash
python3 tools/validate_token.py tokens/canonical.jwt --no-dpop
```

Expected output includes:

```
FAIL tokens/canonical.jwt
  - step-08: no DPoP proof presented with the request
```

Now simulate a mismatched DPoP proof. Edit `validate_token.py` and temporarily change `SIMULATED_DPOP_PROOF_JKT` to a different 43-character base64url string (for example, `aAAAAORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I`). Re-run:

```bash
python3 tools/validate_token.py tokens/canonical.jwt
```

Expected output includes:

```
FAIL tokens/canonical.jwt
  - step-08: DPoP proof jkt '...' does not match cnf.jkt '0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I'
```

Restore `SIMULATED_DPOP_PROOF_JKT` to the original value.

**Checkpoint.** You have observed both DPoP failure modes — missing proof and mismatched thumbprint — rejected at step 8. This is the chapter-4 primitive turning the bearer-theft kill chain into a dead credential.

---

## Step 8 — Break Step 7 (replay via duplicate `jti`)

The canonical token carries a fixed `jti`. Simulating a second presentation of the same token within the acceptance window:

Add a short helper `fixtures/replay_check.py`:

```python
#!/usr/bin/env python3
"""Present the same token twice to the validator; the second must fail."""
import sys, time
sys.path.insert(0, "tools")
from validate_token import validate, SIMULATED_DPOP_PROOF_JKT

with open("tokens/canonical.jwt", encoding="utf-8") as fh:
    token = fh.read()
now = int(time.time())
seen: set = set()

first = validate(token, now, SIMULATED_DPOP_PROOF_JKT, seen)
second = validate(token, now, SIMULATED_DPOP_PROOF_JKT, seen)

print("first presentation:", "PASS" if not first else f"FAIL {first}")
print("second presentation:", "PASS" if not second else f"FAIL {second}")
```

Run:

```bash
python3 fixtures/replay_check.py
```

Expected:

```
first presentation: PASS
second presentation: FAIL ["step-07: jti '0f92a2c4-9ea1-4b7a-b2a1-8c0d9f2e2b3c' already seen (replay)"]
```

**Checkpoint.** You have observed the `jti` replay cache fire. In production this cache has to span at least the access-token lifetime; here it is the `seen_jti` set shared across validate() calls.

---

## Step 9 — Break Step 6 (expired token)

Mint a token whose `exp` is in the past:

```bash
python3 tools/mint_token.py expired "$(($(date +%s) - 3600))"
python3 tools/validate_token.py tokens/expired.jwt
```

Expected output includes:

```
FAIL tokens/expired.jwt
  - step-06: token expired (exp=..., now=...)
```

This is the reason chapter 1 pushes access-token lifetime to ≤ 15 minutes: expiry is the cheap, always-on, no-infrastructure-needed revocation mechanism. Short-lived tokens turn step-6 into the primary enforcement path.

**Checkpoint.** You have observed the expiry check reject a stale token.

---

## Step 10 — Break Step 12 (assurance below floor)

Mint a token whose `acr` is only `bootstrap-only`:

```python
# fixtures/mint_low_acr.py
#!/usr/bin/env python3
import sys, time
sys.path.insert(0, "tools")
from mint_token import mint, canonical_payload

p = canonical_payload(int(time.time()))
p["acr"] = "urn:agent-id-assurance:bootstrap-only"
token = mint(p)
with open("tokens/low_acr.jwt", "w", encoding="utf-8") as fh:
    fh.write(token)
print("wrote tokens/low_acr.jwt")
```

Run:

```bash
python3 fixtures/mint_low_acr.py
python3 tools/validate_token.py tokens/low_acr.jwt
```

Expected output includes:

```
FAIL tokens/low_acr.jwt
  - step-12: acr 'urn:agent-id-assurance:bootstrap-only' below required 'urn:agent-id-assurance:workload-attested'
```

**Checkpoint.** You have observed the assurance-floor check reject a token whose credential class is below the resource server's requirement — the hook that chapter 8's assurance ladder plugs into at request time.

---

## Final checkpoint

You now have:

1. A **token minter** (`tools/mint_token.py`) that emits a chapter-5-compliant agent JWT with fingerprint, session, `act`, and `cnf` claims.
2. A **standard-library validator** (`tools/validate_token.py`) that implements the chapter-5 12-step resource-server checklist.
3. A fixture battery that demonstrates each of the following failure modes rejects correctly:
   - Step 1 — `typ` is not `at+jwt` (defeats the ID-token-as-access-token confusion).
   - Step 5 — `aud` wrong (defeats fat-token cross-audience replay).
   - Step 6 — token expired (lifetime as cheap revocation).
   - Step 7 — `jti` already seen (replay cache).
   - Step 8 — DPoP proof missing or mismatched (sender-constraint).
   - Step 12 — `acr` below floor (assurance ladder).

**What to do with the output.** Commit the `tools/` directory into the organisation's `agent-identity-standards` repo. Every resource server that enforces the chapter-5 profile can depend on this validator as a reference implementation. The fixture scripts become the regression suite that catches the next generation of "we found a shortcut" findings.

**Stretch (optional, not evaluated).**

- Extend the validator to walk the `act` chain and emit a JSON audit record (chapter 3 §"Chaining") — mod-308 consumes exactly this shape.
- Add a Step 11 enforcement that rejects a token whose `act` chain is deeper than N hops (prevents an infinite delegation chain from exhausting the validator).
- Write a `fixtures/mint_broken_act.py` that produces a token with `act = { "agent": {...} }` (missing `sub` in a chain element) and confirm Step 11 rejects it.
- Replace HS256 with asymmetric signing via `openssl` subprocess: generate an RSA keypair with `openssl genpkey`, sign the token's signing input with `openssl dgst -sign`, and have the validator verify with `openssl dgst -verify`. The validation *logic* does not change; this exercises the chapter-5 "asymmetric for cross-boundary" rule end-to-end.
