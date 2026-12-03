# Lab 02 — Token exchange chain walker

**Duration:** 45–60 minutes.

**Objective.** Simulate the authorization server's token-exchange logic for a two-hop delegation chain (Alice → Router Agent → Sales Agent → Catalog MCP) and prove — mechanically — that the chapter-3 invariants hold: scope strictly narrows at every hop, audience is rewritten per hop, `may_act` gates who can delegate, and the `act` chain reconstructs the full delegation bottom-up from the final token. By the end you have a minimal RFC-8693-shaped exchange engine that `ALLOW`s a well-formed chain and `DENY`s the three anti-patterns chapter 3 says to reject on sight.

**Prerequisites.**

- Chapter 03 — *Token exchange for on-behalf-of chains*, including the subject/actor token grammar, the `act`/`may_act` claims, the scope-narrowing invariant, and the "Common failure modes" list.
- Chapter 05 — *JWT claim profile*, especially the nested `act` shape and `may_act` list semantics.
- [RFC 8693 — OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) §§2.1, 4.1, 4.2 (`act`, `may_act`).
- A terminal with `python3` ≥ 3.9 (standard library only — no `pip install`).

**Why it matters.** Chapter 3's invariants read cleanly on paper and silently fail in production code because one of three mistakes creeps in: the AS unions scopes instead of intersecting them, the receiver accepts a token whose `aud` was never rewritten, or the AS forgets to check `may_act` before minting a delegation. This lab turns each invariant into a function and fires a regression test at it so the failure modes are visible.

**Scope note on signing.** The engine operates on in-memory JSON payloads — the point of the lab is the AS's *policy enforcement*, not the cryptography. Signing and wire encoding are deliberately left out; chapter-5 and lab-01 cover those.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-302-02/tools
cd ~/lab-302-02
```

**Checkpoint.** You are in `~/lab-302-02` and `tools/` exists.

---

## Step 2 — Write the exchange engine

Create `tools/exchange.py`. The engine implements three policy checks before minting a new token: scope narrowing, audience rewriting, and `may_act` enforcement.

```python
#!/usr/bin/env python3
"""Minimal RFC 8693 token-exchange engine for chapter-3 invariant drills.

Operates on in-memory dicts; no signing or wire encoding. The point is
the policy, not the crypto.
"""
from __future__ import annotations
import copy
import json
import sys


class ExchangeDenied(Exception):
    def __init__(self, code: str, detail: str):
        super().__init__(f"{code}: {detail}")
        self.code = code
        self.detail = detail


def _scopes(token: dict) -> set:
    return set((token.get("scope") or "").split())


def _may_act_subs(subject_token: dict) -> set:
    return {entry["sub"] for entry in subject_token.get("may_act") or []}


def exchange(
    subject_token: dict,
    actor_token: dict,
    *,
    requested_scope: str,
    requested_audience: str,
    now: int,
) -> dict:
    """Mint a new access token from (subject, actor) per RFC 8693.

    Enforces three invariants from chapter 3:

      1. Scope narrowing — requested scope MUST be a non-strict subset of
         the subject's granted scope.
      2. Audience rewriting — the new token's aud is the requested audience,
         distinct from the subject's aud (fat-token replay defence).
      3. may_act gate — the actor's `sub` MUST appear in the subject
         token's may_act list (if the list is present).
    """
    if subject_token.get("exp", now + 1) <= now:
        raise ExchangeDenied("invalid_token", "subject_token expired")
    if actor_token.get("exp", now + 1) <= now:
        raise ExchangeDenied("invalid_token", "actor_token expired")

    subject_scopes = _scopes(subject_token)
    requested = set(requested_scope.split())
    if not requested:
        raise ExchangeDenied("invalid_scope", "requested scope is empty")
    if not requested.issubset(subject_scopes):
        raise ExchangeDenied(
            "invalid_scope",
            f"requested {sorted(requested)} not a subset of subject {sorted(subject_scopes)}",
        )

    if not requested_audience:
        raise ExchangeDenied("invalid_target", "audience is required")
    if requested_audience == subject_token.get("aud"):
        raise ExchangeDenied(
            "invalid_target",
            f"audience '{requested_audience}' not rewritten from subject's aud",
        )

    may_act_list = _may_act_subs(subject_token)
    if may_act_list and actor_token["sub"] not in may_act_list:
        raise ExchangeDenied(
            "access_denied",
            f"actor {actor_token['sub']!r} not in subject may_act {sorted(may_act_list)}",
        )

    new_act = {"sub": actor_token["sub"]}
    if "agent" in actor_token:
        new_act["agent"] = copy.deepcopy(actor_token["agent"])
    inner_act = actor_token.get("act")
    if inner_act:
        new_act["act"] = copy.deepcopy(inner_act)

    minted = {
        "iss": "https://as.example.com",
        "sub": subject_token["sub"],
        "aud": requested_audience,
        "iat": now,
        "exp": now + 600,
        "jti": f"issued-{now}-{abs(hash((subject_token['sub'], actor_token['sub'], requested_audience)))}",
        "client_id": actor_token.get("client_id", actor_token["sub"]),
        "scope": " ".join(sorted(requested)),
        "act": new_act,
        "cnf": actor_token.get("cnf", {"jkt": "simulated-jkt"}),
    }
    return minted


def pretty(token: dict) -> str:
    return json.dumps(token, indent=2, sort_keys=True)


if __name__ == "__main__":
    print("exchange engine — import and call exchange()", file=sys.stderr)
```

**Checkpoint.** The file exists and `python3 -c "from tools.exchange import exchange"` runs without error after `touch tools/__init__.py`.

Create the package marker:

```bash
touch tools/__init__.py
```

---

## Step 3 — The happy path: Alice → Router → Sales → Catalog

Create `tools/drill_happy_path.py`:

```python
#!/usr/bin/env python3
"""Walk the two-hop chain from chapter 3: Alice -> Router -> Sales -> Catalog.

Each hop goes through the AS's exchange() and the resulting act chain
reconstructs the full delegation bottom-up.
"""
import time
from exchange import exchange, pretty


def main():
    now = int(time.time())

    # Alice's upstream token — issued at authorization-code login to the router.
    # may_act pre-authorises the router AND the sales agent as downstream actors.
    alice_token = {
        "iss": "https://as.example.com",
        "sub": "alice@example.com",
        "aud": "https://router.example.com",
        "iat": now,
        "exp": now + 1800,
        "scope": "mcp:catalog.read mcp:scheduling.read",
        "may_act": [
            {"sub": "agent-fleet.router.r-21c.3e5e"},
            {"sub": "agent-fleet.sales.i-04d.9f3c2a"},
        ],
    }

    # Router's own client-credentials actor token.
    router_actor = {
        "iss": "https://as.example.com",
        "sub": "agent-fleet.router.r-21c.3e5e",
        "aud": "https://as.example.com",
        "iat": now,
        "exp": now + 600,
        "scope": "mcp:catalog.read mcp:scheduling.read",
        "client_id": "agent-fleet.router.r-21c.3e5e",
        "agent": {"id": "router-agent", "version": "2026.12.0", "instance": "r-21c"},
    }

    # Hop 1 — Router delegates to Sales. Audience rewrites to the sales agent host.
    token_router_to_sales = exchange(
        subject_token=alice_token,
        actor_token=router_actor,
        requested_scope="mcp:catalog.read",
        requested_audience="https://agents.example.com/sales",
        now=now,
    )
    print("=== Hop 1 token (Router -> Sales) ===")
    print(pretty(token_router_to_sales))

    # Sales's own actor token — carries the router hop in its act claim so
    # the next exchange nests correctly.
    sales_actor = {
        "iss": "https://as.example.com",
        "sub": "agent-fleet.sales.i-04d.9f3c2a",
        "aud": "https://as.example.com",
        "iat": now,
        "exp": now + 600,
        "scope": "mcp:catalog.read",
        "client_id": "agent-fleet.sales.i-04d.9f3c2a",
        "agent": {"id": "sales-agent", "version": "2026.12.1", "instance": "i-04d"},
        # Sales's upstream is the router; the act chain carries it.
        "act": {"sub": "agent-fleet.router.r-21c.3e5e",
                "agent": {"id": "router-agent", "version": "2026.12.0"}},
    }

    # Hop 2 — Sales calls the catalog MCP. Audience rewrites to the catalog host.
    token_sales_to_catalog = exchange(
        subject_token=alice_token,
        actor_token=sales_actor,
        requested_scope="mcp:catalog.read",
        requested_audience="https://mcp.example.com/catalog",
        now=now,
    )
    print("=== Hop 2 token (Sales -> Catalog MCP) ===")
    print(pretty(token_sales_to_catalog))

    # Walk the act chain bottom-up and print the delegation.
    print("=== Delegation chain reconstructed from the final token ===")
    print(f"principal: {token_sales_to_catalog['sub']}")
    act = token_sales_to_catalog.get("act")
    hop = 1
    while act:
        ident = act.get("sub")
        agent = act.get("agent", {})
        print(f"  actor hop {hop}: {ident} (agent={agent.get('id')} v{agent.get('version')})")
        act = act.get("act")
        hop += 1


if __name__ == "__main__":
    main()
```

Run it:

```bash
cd tools && python3 drill_happy_path.py
```

Expected output: two token JSON blocks plus a final reconstruction of the form:

```
=== Delegation chain reconstructed from the final token ===
principal: alice@example.com
  actor hop 1: agent-fleet.sales.i-04d.9f3c2a (agent=sales-agent v2026.12.1)
  actor hop 2: agent-fleet.router.r-21c.3e5e (agent=router-agent v2026.12.0)
```

**Checkpoint.** The chain walks correctly: Alice is the principal; the catalog server sees Sales as the direct actor, with Router nested inside the `act` chain. This is the "receiver sees one token, walks the `act` chain to audit the full delegation" property from chapter 3.

---

## Step 4 — Anti-pattern 1: scope broadening

Chapter 3 is explicit that `mcp:catalog.write` is not a subset of `mcp:catalog.read`; a request for it must fail. Create `tools/drill_scope_broadening.py`:

```python
#!/usr/bin/env python3
"""The sales agent attempts to upgrade from read to write. The AS must deny."""
import time
from exchange import exchange, ExchangeDenied

now = int(time.time())
alice = {
    "sub": "alice@example.com",
    "aud": "https://router.example.com",
    "iat": now, "exp": now + 1800,
    "scope": "mcp:catalog.read",
    "may_act": [{"sub": "agent-fleet.sales.i-04d.9f3c2a"}],
}
sales = {
    "sub": "agent-fleet.sales.i-04d.9f3c2a",
    "iat": now, "exp": now + 600,
    "scope": "mcp:catalog.read",
}

try:
    exchange(
        subject_token=alice, actor_token=sales,
        requested_scope="mcp:catalog.write",
        requested_audience="https://mcp.example.com/catalog",
        now=now,
    )
    print("UNEXPECTED: exchange succeeded")
except ExchangeDenied as denied:
    print(f"DENIED (as expected): {denied}")
```

Run:

```bash
cd tools && python3 drill_scope_broadening.py
```

Expected:

```
DENIED (as expected): invalid_scope: requested ['mcp:catalog.write'] not a subset of subject ['mcp:catalog.read']
```

**Checkpoint.** You have observed the scope-narrowing invariant reject a broadening attempt. This is the "confused deputy" failure from chapter 3 caught at the AS.

---

## Step 5 — Anti-pattern 2: audience reuse (token not rewritten)

The sales agent tries to mint a new token whose `aud` is still the router's URL — the "fat token" pattern that makes a single compromise a fleet compromise.

Create `tools/drill_audience_reuse.py`:

```python
#!/usr/bin/env python3
"""The sales agent attempts an exchange that reuses Alice's token aud."""
import time
from exchange import exchange, ExchangeDenied

now = int(time.time())
alice = {
    "sub": "alice@example.com",
    "aud": "https://router.example.com",
    "iat": now, "exp": now + 1800,
    "scope": "mcp:catalog.read",
    "may_act": [{"sub": "agent-fleet.sales.i-04d.9f3c2a"}],
}
sales = {
    "sub": "agent-fleet.sales.i-04d.9f3c2a",
    "iat": now, "exp": now + 600,
    "scope": "mcp:catalog.read",
}

try:
    exchange(
        subject_token=alice, actor_token=sales,
        requested_scope="mcp:catalog.read",
        requested_audience="https://router.example.com",  # NOT rewritten
        now=now,
    )
    print("UNEXPECTED: exchange succeeded")
except ExchangeDenied as denied:
    print(f"DENIED (as expected): {denied}")
```

Run:

```bash
cd tools && python3 drill_audience_reuse.py
```

Expected:

```
DENIED (as expected): invalid_target: audience 'https://router.example.com' not rewritten from subject's aud
```

**Checkpoint.** You have observed the audience-rewrite invariant reject a non-rewritten target. This is the "agents acquire per-audience tokens on demand, not one fat token per hop" rule from chapter 3.

---

## Step 6 — Anti-pattern 3: unauthorised delegate (not in `may_act`)

An attacker-controlled agent `agent-fleet.rogue.evil-i-99` tries to use Alice's token even though Alice's `may_act` list does not include it.

Create `tools/drill_may_act_violation.py`:

```python
#!/usr/bin/env python3
"""An unlisted actor attempts to delegate Alice's token."""
import time
from exchange import exchange, ExchangeDenied

now = int(time.time())
alice = {
    "sub": "alice@example.com",
    "aud": "https://router.example.com",
    "iat": now, "exp": now + 1800,
    "scope": "mcp:catalog.read",
    "may_act": [
        {"sub": "agent-fleet.router.r-21c.3e5e"},
        {"sub": "agent-fleet.sales.i-04d.9f3c2a"},
    ],
}
rogue = {
    "sub": "agent-fleet.rogue.evil-i-99",
    "iat": now, "exp": now + 600,
    "scope": "mcp:catalog.read",
}

try:
    exchange(
        subject_token=alice, actor_token=rogue,
        requested_scope="mcp:catalog.read",
        requested_audience="https://mcp.example.com/catalog",
        now=now,
    )
    print("UNEXPECTED: exchange succeeded")
except ExchangeDenied as denied:
    print(f"DENIED (as expected): {denied}")
```

Run:

```bash
cd tools && python3 drill_may_act_violation.py
```

Expected:

```
DENIED (as expected): access_denied: actor 'agent-fleet.rogue.evil-i-99' not in subject may_act [...]
```

**Checkpoint.** You have observed `may_act` doing its job as the delegation pre-authorisation primitive (chapter 3 §"`may_act` — pre-authorising future actors").

---

## Step 7 — Assemble a regression suite that fails loudly

Create `tools/regression.py` that runs all four drills and exits non-zero if any happy path breaks or any anti-pattern unexpectedly succeeds.

```python
#!/usr/bin/env python3
"""Regression suite: happy path PASSes; three anti-patterns DENY."""
import subprocess
import sys

CASES = [
    ("drill_happy_path.py", True),         # expect success
    ("drill_scope_broadening.py", False),  # expect denial
    ("drill_audience_reuse.py", False),
    ("drill_may_act_violation.py", False),
]


def main():
    bad = 0
    for script, expect_success in CASES:
        result = subprocess.run(
            [sys.executable, script], capture_output=True, text=True
        )
        if expect_success:
            if result.returncode != 0 or "UNEXPECTED" in result.stdout:
                bad += 1
                print(f"FAIL {script} — happy path broke")
                print(result.stdout)
                print(result.stderr)
            else:
                print(f"PASS {script}")
        else:
            if "DENIED" not in result.stdout:
                bad += 1
                print(f"FAIL {script} — anti-pattern was NOT denied")
                print(result.stdout)
            else:
                print(f"PASS {script} (correctly denied)")
    return 1 if bad else 0


if __name__ == "__main__":
    sys.exit(main())
```

Run it:

```bash
cd tools && python3 regression.py
```

Expected: four `PASS` lines; exit code 0.

**Checkpoint.** You have a working regression suite that would fire a CI alarm if any of the three invariants were silently relaxed in a future AS change.

---

## Final checkpoint

You now have:

1. A **minimal RFC 8693 exchange engine** (`tools/exchange.py`) that enforces the three chapter-3 invariants.
2. A **happy-path chain walker** (`drill_happy_path.py`) that walks Alice → Router → Sales → Catalog and prints the reconstructed delegation from the final token's `act` chain.
3. Three **anti-pattern drills** that each prove one invariant catches one chapter-3 "reject on sight" pattern:
   - Scope broadening → `invalid_scope`.
   - Audience not rewritten → `invalid_target`.
   - Unlisted actor via `may_act` → `access_denied`.
4. A **regression runner** (`regression.py`) you can run from CI to keep these invariants true as the engine grows.

**What to do with the output.** The engine is intentionally small so it reads as the normative specification of what the AS does at token exchange. Commit it into your organisation's `agent-identity-standards` repo as a reference. Any real AS (Keycloak, Authelia, Authentik, cloud IdP) must — when configured for token exchange — produce the same `DENIED` outcomes for the same inputs; the drills become a conformance suite.

**Stretch (optional, not evaluated).**

- Add a **three-hop chain** on top of the current two-hop by adding a `pricing-agent` between Sales and the Catalog MCP, and extend the regression suite to verify the `act` chain nests three levels deep.
- Tighten the engine so `may_act` lists can specify per-fleet (e.g., `{"sub": "agent-fleet.sales.*"}`) and verify that an instance inside the fleet passes while an instance outside fails.
- Add an **id_token → access_token** exchange path per chapter 3 §"Token-type negotiation" — the subject token carries `subject_token_type: id_token` and the engine validates differently (nonce, azp).
- Thread the `cnf.jkt` from chapter 4 through the exchange: require the acting token to present a DPoP proof whose thumbprint matches the actor token's `cnf.jkt`, and copy that thumbprint onto the minted token.
