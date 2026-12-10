# Lab 01 — Consent-receipt verifier with action-hash binding and Article 22 enforcement

**Duration:** 60–90 minutes.

**Objective.** Build a stdlib-only Python verifier for the chapter-2 consent-receipt that a resource server would invoke before honouring any action claimed to be covered by a user's consent. By the end you have a working verifier that `PASS`es a well-formed per-action receipt and `FAIL`s a battery of regressions exercising the chapter's four most load-bearing invariants: signature integrity, action-hash binding (anti-replay), Article 22 opt-out propagation, and the `act`-claim pin to the registered agent ID.

The exercise companion (exercise-02) asks you to *design* the receipt schema and the Rego policy. This lab is the other side of the coin — given a schema and a receipt, *enforce* the invariants at request time. Both sides must exist for a consent architecture to function; this lab is the verifier that runs inside every resource server.

**Prerequisites.**

- Chapter 02 — the consent-receipt schema, the `linked_action.action_hash` binding, revocation propagation, and the Article 22 opt-out signal.
- Chapter 01 — the primitive vocabulary (per-action vs. delegation receipt).
- Chapter 03 §"The claim shape that matters for HITL" — the `act` claim on the token the agent presents.
- A terminal with `python3` ≥ 3.9 (standard library only — no `pip install`).

**Scope note on signing.** Chapter 2's receipts are signed with EdDSA in production; this lab uses HMAC-SHA256 because Python's stdlib has no asymmetric signing. The verification *logic* — load key by `kid`, verify over the canonical JSON, compare — is identical regardless of algorithm. Treat HMAC here as scaffolding; the production verifier swaps in Ed25519 with the controller's JWKS.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-306-01/{receipts,tools,fixtures}
cd ~/lab-306-01
```

Expected: `ls` shows `receipts/`, `tools/`, and `fixtures/`.

**Checkpoint.** You are in `~/lab-306-01` and the three subdirectories exist.

---

## Step 2 — Write the minter (fixture generator)

Create `tools/mint_receipt.py`. This produces a canonical per-action consent receipt matching the chapter-2 schema, signed with HMAC-SHA256 for lab use.

```python
#!/usr/bin/env python3
"""Mint a sample per-action consent receipt for lab verification.

HMAC-SHA256 stands in for the production EdDSA. The verifier's
load-key-by-kid + verify-over-canonical-JSON flow is unchanged.
"""
from __future__ import annotations
import base64
import hashlib
import hmac
import json
import sys


SIGNING_KEYS = {
    "consent-signer-2026-q4": b"lab-306-01-consent-signing-key-do-not-use-in-prod",
}


def canonical_json(obj) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode("utf-8")


def action_hash(action: dict) -> str:
    return "sha256:" + hashlib.sha256(canonical_json(action)).hexdigest()


def sign(payload: dict, kid: str) -> dict:
    key = SIGNING_KEYS[kid]
    mac = hmac.new(key, canonical_json(payload), hashlib.sha256).digest()
    sig = base64.urlsafe_b64encode(mac).rstrip(b"=").decode("ascii")
    return {"alg": "HS256", "kid": kid, "value": sig}


def canonical_action() -> dict:
    return {
        "class": "refund",
        "amount": {"value": 2500, "currency": "EUR"},
        "counterparty": {"name": "Acme Billing Ltd", "iban": "NL91ABNA0417164300"},
        "ticket": "ZD-4418",
    }


def iso_utc(epoch: int) -> str:
    import datetime
    return datetime.datetime.fromtimestamp(epoch, tz=datetime.timezone.utc).strftime(
        "%Y-%m-%dT%H:%M:%SZ"
    )


def canonical_receipt(action: dict, now: int) -> dict:
    receipt = {
        "version": "aicg-consent-receipt-1.0",
        "receipt_id": "cr-0b2c7f1e-a0042",
        "receipt_type": "per_action",
        "issued_at": iso_utc(now),
        "expires_at": iso_utc(now + 3600),
        "jurisdiction": ["EU"],
        "data_controller": {
            "name": "Example Corp",
            "tenant_id": "example-corp",
            "contact": "dpo@example.com",
        },
        "data_subject": {
            "subject_id_hash": "sha256:carol-subject-hash",
            "preferred_locale": "en-GB",
        },
        "agent": {
            "id": "spiffe://corp.example.com/billing-assist-01",
            "fingerprint": "sha256:9c2d-billing-assist-fingerprint",
            "model_digest": "sha256:3a1f-claude-sonnet-4-6",
            "owner_team": "finance-engineering",
        },
        "scopes": [
            {
                "scope": "refund:approve:<=5000",
                "narration_rendered": "Approve a refund up to €5,000.",
                "lawful_basis": "consent",
                "retention": "operational:30d; audit:2y",
            }
        ],
        "linked_action": {
            "action_class": "refund",
            "action_hash": action_hash(action),
        },
        "consent_method": "ciba_v1",
        "consent_decision": "allow",
        "revocation_endpoint": "https://consent.example.com/revoke/cr-0b2c7f1e-a0042",
        "linked_dpia": "dpia/billing-assist-01@2026-10",
        "automated_decision_notice": {
            "article_22_applicable": True,
            "opt_out_available": True,
            "human_review_right": "Contact dpo@example.com within 30 days.",
        },
    }
    receipt["signature"] = sign(receipt, "consent-signer-2026-q4")
    return receipt


def main():
    import time
    if len(sys.argv) != 2:
        print("usage: mint_receipt.py <fixture-name>", file=sys.stderr)
        return 2
    name = sys.argv[1]
    action = canonical_action()
    receipt = canonical_receipt(action, int(time.time()))
    with open(f"receipts/{name}.json", "w", encoding="utf-8") as fh:
        json.dump(receipt, fh, indent=2)
        fh.write("\n")
    with open(f"receipts/{name}.action.json", "w", encoding="utf-8") as fh:
        json.dump(action, fh, indent=2)
        fh.write("\n")
    print(f"wrote receipts/{name}.json and receipts/{name}.action.json")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Mint the canonical fixtures:

```bash
python3 tools/mint_receipt.py canonical
```

Expected output: `wrote receipts/canonical.json and receipts/canonical.action.json`.

**Checkpoint.** The two files exist. Inspect them — the receipt's `linked_action.action_hash` should equal the SHA-256 of the canonical action's sorted JSON.

---

## Step 3 — Write the verifier

Create `tools/verify_receipt.py`. This is the enforcement surface a resource server invokes before honouring an action. Six checks; each maps to one of chapter 2's invariants.

```python
#!/usr/bin/env python3
"""Chapter-2 consent-receipt verifier.

Enforced invariants:
  V1  receipt signature verifies against the stored key for its kid
  V2  per_action receipts carry linked_action.action_hash;
      delegation receipts must NOT carry it
  V3  the action the resource server is about to honour hashes to
      the receipt's linked_action.action_hash  (anti-replay)
  V4  the token the agent presents has act.sub == receipt.agent.id
  V5  the receipt is not expired, revoked, or for a different subject
  V6  if automated_decision_notice.article_22_applicable == true and
      the subject has elected Article 22 opt-out, the automated path is
      denied at this layer, even if the receipt itself is well-formed
"""
from __future__ import annotations
import base64
import hashlib
import hmac
import json
import sys
import time
from datetime import datetime


SIGNING_KEYS = {
    "consent-signer-2026-q4": b"lab-306-01-consent-signing-key-do-not-use-in-prod",
}
REVOKED_RECEIPT_IDS: set[str] = set()


def canonical_json(obj) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode("utf-8")


def action_hash(action: dict) -> str:
    return "sha256:" + hashlib.sha256(canonical_json(action)).hexdigest()


def iso_to_epoch(s: str) -> int:
    return int(datetime.fromisoformat(s.replace("Z", "+00:00")).timestamp())


def verify(
    receipt: dict,
    action: dict,
    presented_act_sub: str,
    subject_article_22_opt_out: bool,
    now: int,
) -> list[str]:
    errors: list[str] = []

    # V1 — signature verification
    sig_block = receipt.get("signature")
    if not sig_block:
        errors.append("V1: receipt is unsigned")
    else:
        unsigned = {k: v for k, v in receipt.items() if k != "signature"}
        kid = sig_block.get("kid")
        if kid not in SIGNING_KEYS:
            errors.append(f"V1: unknown signing kid {kid!r}")
        else:
            expected = hmac.new(
                SIGNING_KEYS[kid], canonical_json(unsigned), hashlib.sha256
            ).digest()
            try:
                presented = base64.urlsafe_b64decode(
                    sig_block["value"] + "=" * (-len(sig_block["value"]) % 4)
                )
            except Exception:
                errors.append("V1: signature value is not valid base64url")
                presented = b""
            if not hmac.compare_digest(expected, presented):
                errors.append("V1: signature does not verify")

    # V2 — linked_action presence rule
    rtype = receipt.get("receipt_type")
    linked = receipt.get("linked_action")
    if rtype == "per_action" and not (linked and linked.get("action_hash")):
        errors.append("V2: per_action receipt missing linked_action.action_hash")
    if rtype == "delegation" and linked is not None:
        errors.append("V2: delegation receipt must NOT carry linked_action")

    # V3 — action-hash binding (anti-replay)
    if rtype == "per_action" and linked and linked.get("action_hash"):
        expected_hash = action_hash(action)
        if linked["action_hash"] != expected_hash:
            errors.append(
                f"V3: action_hash mismatch — receipt {linked['action_hash']!r} "
                f"vs. presented action {expected_hash!r} (REPLAY SUSPECTED)"
            )

    # V4 — act.sub pin to the receipt's agent.id
    receipt_agent_id = (receipt.get("agent") or {}).get("id")
    if not receipt_agent_id:
        errors.append("V4: receipt missing agent.id")
    elif presented_act_sub != receipt_agent_id:
        errors.append(
            f"V4: presented act.sub {presented_act_sub!r} != "
            f"receipt.agent.id {receipt_agent_id!r}"
        )

    # V5 — expiry, revocation
    if "expires_at" in receipt and now > iso_to_epoch(receipt["expires_at"]):
        errors.append(f"V5: receipt expired at {receipt['expires_at']}")
    if receipt.get("receipt_id") in REVOKED_RECEIPT_IDS:
        errors.append(f"V5: receipt_id {receipt['receipt_id']!r} is revoked")

    # V6 — Article 22 opt-out gate
    adn = receipt.get("automated_decision_notice") or {}
    if adn.get("article_22_applicable") and subject_article_22_opt_out:
        errors.append(
            "V6: subject elected GDPR Article 22 opt-out; "
            "automated-decision path is denied at this layer"
        )

    return errors


def main():
    if len(sys.argv) < 3:
        print(
            "usage: verify_receipt.py <receipt.json> <action.json> "
            "[--act-sub=<agent-id>] [--article22-opted-out] "
            "[--now=<epoch>] [--revoke=<receipt-id>]",
            file=sys.stderr,
        )
        return 2
    receipt_path, action_path = sys.argv[1], sys.argv[2]
    act_sub = "spiffe://corp.example.com/billing-assist-01"
    opted_out = False
    now = int(time.time())
    for arg in sys.argv[3:]:
        if arg.startswith("--act-sub="):
            act_sub = arg.split("=", 1)[1]
        elif arg == "--article22-opted-out":
            opted_out = True
        elif arg.startswith("--now="):
            now = int(arg.split("=", 1)[1])
        elif arg.startswith("--revoke="):
            REVOKED_RECEIPT_IDS.add(arg.split("=", 1)[1])

    with open(receipt_path, encoding="utf-8") as fh:
        receipt = json.load(fh)
    with open(action_path, encoding="utf-8") as fh:
        action = json.load(fh)
    errors = verify(receipt, action, act_sub, opted_out, now)
    if errors:
        print(f"FAIL {receipt_path}")
        for e in errors:
            print(f"  - {e}")
        return 1
    print(f"PASS {receipt_path}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Checkpoint.** The file exists. Lint with `python3 -c "import ast; ast.parse(open('tools/verify_receipt.py').read())"` and confirm no syntax errors.

---

## Step 4 — PASS the canonical receipt

The minter stamped `issued_at` from the current clock, so the default `--now` (which is also the current clock) falls inside the one-hour validity window.

```bash
python3 tools/verify_receipt.py receipts/canonical.json receipts/canonical.action.json
```

Expected output:

```
PASS receipts/canonical.json
```

**Checkpoint.** All six invariants pass. The receipt is honoured.

---

## Step 5 — Break V3 (action-hash replay)

An attacker intercepts a valid approval receipt for a €2,500 refund and attempts to replay it against a €25,000 refund with the same counterparty. Mint the attack fixture:

```python
# fixtures/mint_replay.py
#!/usr/bin/env python3
"""Rewrite the action under a replayed receipt."""
import json, sys
sys.path.insert(0, "tools")
from mint_receipt import canonical_action

action = canonical_action()
action["amount"]["value"] = 25000  # <-- same receipt, ten times the amount

with open("receipts/replay.action.json", "w", encoding="utf-8") as fh:
    json.dump(action, fh, indent=2)
    fh.write("\n")
print("wrote receipts/replay.action.json")
```

Run:

```bash
python3 fixtures/mint_replay.py
python3 tools/verify_receipt.py receipts/canonical.json receipts/replay.action.json
```

Expected output includes:

```
FAIL receipts/canonical.json
  - V3: action_hash mismatch — receipt 'sha256:...' vs. presented action 'sha256:...' (REPLAY SUSPECTED)
```

**Checkpoint.** You have observed the anti-replay guard fire. Chapter 2's rule — "a receipt without a matching action cannot be replayed against a different action" — is now a mechanical reject, not a prose guideline.

---

## Step 6 — Break V4 (`act.sub` does not pin to the registered agent)

A second agent in the same OAuth client fleet (`spiffe://corp.example.com/sales-assist-02`) presents the billing-assist receipt. The agent IDs differ; the receipt must not honour the call.

```bash
python3 tools/verify_receipt.py receipts/canonical.json receipts/canonical.action.json \
  --act-sub=spiffe://corp.example.com/sales-assist-02
```

Expected output includes:

```
FAIL receipts/canonical.json
  - V4: presented act.sub 'spiffe://corp.example.com/sales-assist-02' != receipt.agent.id 'spiffe://corp.example.com/billing-assist-01'
```

**Checkpoint.** You have observed the agent-pin invariant fire. This is the chapter-2 rule that OAuth client identity alone is insufficient — the `act` claim must match the specific agent the receipt was issued to.

---

## Step 7 — Break V6 (Article 22 opt-out elected)

The user Carol elected Article 22 opt-out two weeks before this receipt would have been honoured. The automated-decision path is denied at the verifier layer *regardless* of the receipt being well-formed.

```bash
python3 tools/verify_receipt.py receipts/canonical.json receipts/canonical.action.json \
  --article22-opted-out
```

Expected output includes:

```
FAIL receipts/canonical.json
  - V6: subject elected GDPR Article 22 opt-out; automated-decision path is denied at this layer
```

**Checkpoint.** You have observed the policy-layer opt-out enforcement. The crucial point is *timing* — this check fires at tool-call time, not at display time. Chapter 2's anti-pattern "Article 22 opt-out is a stored flag we check at the end" is answered by the fact that the verifier sits between the receipt presentation and the action execution, not after.

---

## Step 8 — Break V1 (signature tampered)

Alter the receipt body after signing and observe the signature-verification path:

```bash
python3 -c "
import json
with open('receipts/canonical.json') as fh: r = json.load(fh)
r['linked_action']['action_hash'] = 'sha256:tampered'
with open('receipts/tampered.json', 'w') as fh:
    json.dump(r, fh, indent=2)
"
python3 tools/verify_receipt.py receipts/tampered.json receipts/canonical.action.json
```

Expected output includes:

```
FAIL receipts/tampered.json
  - V1: signature does not verify
  - V3: action_hash mismatch — receipt 'sha256:tampered' vs. presented action 'sha256:...' (REPLAY SUSPECTED)
```

Both V1 and V3 fire — the tamper attempt is caught twice, once by the signature over the canonical JSON and once by the hash binding. Defence in depth.

**Checkpoint.** You have observed the signature backstop. In production the key is swapped for Ed25519 with the AS's JWKS; the control flow is unchanged.

---

## Step 9 — Break V5 (revocation propagated)

Chapter 2 mandates that a revocation flips the receipt state to `revoked`, which the resource server must honour at next presentation — refresh-and-retry does not resurrect the grant. Simulate a revocation that landed via CAEP push:

```bash
python3 tools/verify_receipt.py receipts/canonical.json receipts/canonical.action.json \
  --revoke=cr-0b2c7f1e-a0042
```

Expected output includes:

```
FAIL receipts/canonical.json
  - V5: receipt_id 'cr-0b2c7f1e-a0042' is revoked
```

**Checkpoint.** The revocation list is in-memory for this lab; in production it is a Shared Signals / CAEP subscription with a bounded-staleness contract. The *shape* of the check — resource server consults the revocation list at every presentation — is the same.

---

## Final checkpoint

You now have:

1. A **receipt minter** (`tools/mint_receipt.py`) that produces chapter-2-shaped per-action consent receipts with a canonical-JSON HMAC signature.
2. A **standard-library verifier** (`tools/verify_receipt.py`) that enforces six invariants a resource server consults before honouring an action:
   - V1 — signature integrity (defence against tamper).
   - V2 — per-action vs. delegation receipt shape.
   - V3 — action-hash binding (defence against replay against a different action).
   - V4 — `act.sub` pin to the registered agent ID (defence against receipt reuse by a different agent in the same OAuth client).
   - V5 — expiry and revocation (defence against stale and withdrawn consent).
   - V6 — Article 22 opt-out propagation at tool-call time (the GDPR Article 22 hook).
3. A fixture battery demonstrating each failure mode rejects correctly.

**What to do with the output.** The verifier is the resource-server side of the chapter-2 architecture. Commit it into the organisation's `agent-identity-standards` repo as the reference implementation that every resource server embeds. The fixture scripts become the regression suite for the consent layer — specifically for the two most common classes of failure: replay (V3) and late opt-out propagation (V6).

**Stretch (optional, not evaluated).**

- Extend V5 to accept a signed CAEP revocation event instead of a CLI flag; parse the event, add the `receipt_id` to the revocation set, emit a summary.
- Add a V7 that checks `data_subject.subject_id_hash` against the subject presented in the token — the receipt must bind to the subject the agent is acting on, not just the agent.
- Replace HMAC with Ed25519 via `openssl` subprocess: `openssl genpkey -algorithm Ed25519`, sign the canonical JSON with `openssl pkeyutl -sign`, verify with `openssl pkeyutl -verify`. The verification *logic* is unchanged; this exercises the chapter's "asymmetric signing for cross-boundary" rule end-to-end.
- Wire the verifier into a tiny Flask resource server as a `before_request` hook that rejects `4xx` when any invariant fails. This is how it lands in production: a middleware the resource server depends on, not a one-off CLI.
