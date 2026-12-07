# Lab 03 — Author a consent receipt, an OOB acknowledgement, and the idle-scope reclamation query

**Duration:** 60–75 minutes.

**Objective.** Hand-assemble the three durable artifacts that a chapter 4 scope approval produces: (1) a Kantara-shape consent receipt with an `extensions.mcp_scope` block, (2) an out-of-band owner acknowledgement JWT whose `registry_entry_digest` is cryptographically bound to the receipt, and (3) the idle-scope reclamation query that detects unused scopes against a synthetic `tool_call_events` table. By the end you have reflexive familiarity with (a) the receipt envelope an auditor will accept, (b) what cryptographic binding at tier ≤ 2 actually looks like on disk, and (c) the exact SQL shape that produces the reclamation queue.

**Prerequisites.**

- Chapter 03 — *Designing an enterprise MCP server registry* (especially the `consent_capture` block of a registry entry).
- Chapter 04 — *Tool-scope approval workflow and consent receipts* (the whole chapter; this lab is its hands-on companion).
- Chapter 05 — *The MCP tool-call authorization contract* (Invariant 7 — how action receipts reference consent receipts).
- A terminal with `python3` (≥ 3.10) and either SQLite (`sqlite3`) or any JSON-friendly query runner. The lab uses SQLite because it is pre-installed on most systems; adapt freely.
- A working directory you can create files in. No network access required.

**Why it matters.** Chapter 4 names a receipt as the primary artifact of a scope approval — not a ticket. In practice most governance programs produce tickets and call them receipts, which fails the first time an auditor asks "who approved this, when, and for what specific digest of the registry entry." This lab makes you produce the actual Kantara-shape artifact, cryptographically bind the DPO's acknowledgement to the entry digest, and write the reclamation query that keeps unused scopes from accumulating into a chapter-10 LLM06 (Excessive Agency) incident. Exercise 03 runs the full approval workflow against a specific delta; this lab is the three-artifact slice the exercise's workflow produces.

**Scope note.** Signing in this lab uses `PyJWT` with HS256 for the OOB acknowledgement so every step runs offline. Chapter 4's production shapes are (i) signed JWT with an asymmetric key emailed to the approver and returned by a click endpoint, (ii) S/MIME email, or (iii) HSM-backed Slack webhook — see the chapter's "Out-of-band owner acknowledgement" section. The envelope here is representative; the key management is demo-grade.

---

## Step 1 — Create the working directory and the demo signing material

```bash
mkdir -p ~/lab-304-03/{receipts,acks,events,scripts}
cd ~/lab-304-03
pip install --quiet pyjwt
```

Expected: `pip` installs `PyJWT` (if not already present) with no error.

Generate a demo shared secret for the DPO's "signing key" — in production this would be a hardware-held private key, not a shared secret.

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))' > acks/dpo-finance.key
chmod 600 acks/dpo-finance.key
```

Expected: `acks/dpo-finance.key` exists and contains one token-URL-safe string.

**Checkpoint.** `~/lab-304-03/` is set up with the four subdirectories and the demo signing key.

---

## Step 2 — Author the Kantara-shape consent receipt

Create `receipts/cr-7421-refunds-write.json`. This is the chapter-4 receipt for the `refunds:write` scope on `billing-mcp-stripe`, pilot-approved for the underwriting-prod fleet.

```json
{
  "version": "KI-CR-v1.1",
  "jurisdiction": "US-DE",
  "consent_timestamp": 1731672000,
  "collection_method": "governance-workflow",
  "consent_receipt_id": "cr-7421-refunds-write",
  "public_key": "did:web:governance.corp.example.com#key-2026",
  "language": "en",
  "piiPrincipalId": "subject:org-unit:finance-eng",
  "piiControllers": [
    {
      "piiController": "corp.example.com (deployer)",
      "onBehalf": false,
      "contact": "dpo@corp.example.com",
      "address": "100 Enterprise Way, Wilmington DE",
      "email": "dpo@corp.example.com"
    }
  ],
  "policyUrl": "https://governance.corp.example.com/policies/mcp-scope-approval-v2.md",
  "services": [
    {
      "service": "billing-mcp-stripe:refunds:write",
      "purposes": [
        {
          "purpose": "allow underwriting agents to reverse erroneous charges after human review",
          "consentType": "EXPLICIT",
          "piiCategory": ["customer_financials"],
          "primaryPurpose": true,
          "termination": "P6M",
          "thirdPartyDisclosure": false,
          "purposeLegalBasis": "legitimate_interests",
          "piiOptional": false
        }
      ]
    }
  ],
  "sensitive": true,
  "spiCat": ["customer_financials"],
  "extensions": {
    "mcp_scope": {
      "server_id": "billing-mcp-stripe",
      "scope": "refunds:write",
      "tool": "issue_refund",
      "data_domains": ["customer_financials"],
      "required_tier": 1,
      "fleet_id": "underwriting-prod",
      "pilot": true,
      "trial_window_days": 14,
      "trial_started_at": "2026-11-15T09:30:00Z",
      "trial_ends_at":   "2026-11-29T09:30:00Z",
      "idle_reclamation_threshold_days": 30,
      "expires_at": "2027-02-15T09:30:00Z",
      "review_at":  "2026-12-15T09:30:00Z",
      "oob_acknowledgement_id": "oob-ack-7421-dpo-finance",
      "linked_registry_entry": "billing-mcp-stripe#v2026-11-15",
      "linked_use_case": "AI-UC-203",
      "approvers": ["dpo-finance", "security-architect", "governance-engineer"],
      "red_team_evidence_ref": "s3://evidence/rt-7421.pdf",
      "post_trial_action": "lightweight-renewal-review",
      "promotion_criteria": {
        "max_error_rate": 0.02,
        "max_overridden_rate": 0.05,
        "no_red_team_finding": true,
        "no_incident_class_tag": ["refund-abuse", "sanctions-touch"]
      }
    }
  }
}
```

Five chapter-4 properties worth reading back explicitly:

- **Kantara-native fields remain usable** — `services`, `piiControllers`, `purposes.purposeLegalBasis`. Privacy counsel recognises this envelope.
- **Everything agent-specific lives under `extensions.mcp_scope`** — the audit plane (mod-308) indexes against this block.
- **Expiry is required** — `expires_at` is six months out; `trial_ends_at` is 14 days because the scope is tier-1 and the chapter-4 pilot-window table defaults tier-1 to 14 days.
- **Reclamation threshold is 30 days** — chapter 4 "Reclamation after idle period".
- **Linked registry entry includes a digest-bearing suffix** — `#v2026-11-15` is the version pointer that the OOB ack will bind to.

Verify the JSON parses:

```bash
python3 -c 'import json; json.load(open("receipts/cr-7421-refunds-write.json"))'
```

Expected: no output, exit code 0.

**Checkpoint.** `receipts/cr-7421-refunds-write.json` exists, parses, and contains the required chapter-4 fields.

---

## Step 3 — Compute a digest over the registry entry version the approver is signing

The OOB ack binds the approver's identity to **a specific registry entry digest**, not to the current state in the abstract. In production this digest comes from lab-02's canonicalised, signed registry entry. For this lab, author a minimal registry entry and digest it with the same demo-grade canonicalisation.

Create `receipts/registry-entry-v2026-11-15.json`:

```json
{
  "server_id": "billing-mcp-stripe",
  "entry_version": "v2026-11-15",
  "tool_manifest_ref": {"digest": "sha256:4f7ac9abcd1234567890ef1234567890ef1234567890ef1234567890ef12345"},
  "scopes": [
    {"name": "invoices:read",  "required_tier": 3},
    {"name": "invoices:write", "required_tier": 2, "destructive_hint": true},
    {"name": "refunds:write",  "required_tier": 1, "destructive_hint": true, "step_up_required": true}
  ],
  "risk_tier": 2
}
```

Compute the digest the approver will sign:

```bash
python3 -c '
import json, hashlib
raw = open("receipts/registry-entry-v2026-11-15.json","rb").read()
# demo-grade canonicalisation — chapter 6 requires RFC 8785 in production
canonical = json.dumps(json.loads(raw), sort_keys=True, separators=(",", ":")).encode()
print("sha256:" + hashlib.sha256(canonical).hexdigest())
' > receipts/registry-entry-v2026-11-15.sha256
cat receipts/registry-entry-v2026-11-15.sha256
```

Expected: one line `sha256:<64-hex>`.

**Checkpoint.** You have a fixed digest for the exact registry-entry version the DPO will acknowledge.

---

## Step 4 — Compose the out-of-band acknowledgement JWT

The OOB ack ties the DPO's identity to (i) the consent-receipt ID and (ii) the registry-entry digest, with a short expiry. Chapter 4 "Out-of-band owner acknowledgement" names the required binding.

Create `scripts/sign_oob_ack.py`:

```python
#!/usr/bin/env python3
"""Sign a chapter-4 OOB acknowledgement JWT.
Demo-grade HS256 — production uses asymmetric keys held by the approver
(signed JWT emailed-and-returned, S/MIME, or HSM-backed Slack webhook).
"""
import json
import sys
import jwt  # pip install pyjwt

cr_path, digest_path, key_path, out_path = sys.argv[1:5]

cr_id  = json.load(open(cr_path))["consent_receipt_id"]
digest = open(digest_path).read().strip()
key    = open(key_path).read().strip()

payload = {
    "typ":   "oob-ack-v1",
    "cr_ref": cr_id,
    "sub":   "dpo-finance@example.com",
    "signed_by": "did:web:example.com#dpo-finance-key-2026",
    "iat":   1731672000,
    "exp":   1731758400,
    "registry_entry_digest": digest,
    "approval_text": (
        "I acknowledge the refunds:write scope on billing-mcp-stripe for the "
        "underwriting-prod fleet, including the pilot window and idle reclamation "
        "threshold, effective 2026-11-15."
    ),
}
# HS256 for the lab; asymmetric (RS256/ES256) in production.
token = jwt.encode(payload, key, algorithm="HS256")
open(out_path, "w").write(token + "\n")
print("wrote", out_path)
```

Run it:

```bash
chmod +x scripts/sign_oob_ack.py
scripts/sign_oob_ack.py \
  receipts/cr-7421-refunds-write.json \
  receipts/registry-entry-v2026-11-15.sha256 \
  acks/dpo-finance.key \
  acks/oob-ack-7421-dpo-finance.jwt
```

Expected: `wrote acks/oob-ack-7421-dpo-finance.jwt`.

Verify the ack at the receiving end as the governance workflow would:

```bash
python3 - <<'PY'
import json, jwt, sys
tok = open("acks/oob-ack-7421-dpo-finance.jwt").read().strip()
key = open("acks/dpo-finance.key").read().strip()
digest = open("receipts/registry-entry-v2026-11-15.sha256").read().strip()
cr = json.load(open("receipts/cr-7421-refunds-write.json"))

claims = jwt.decode(tok, key, algorithms=["HS256"])
assert claims["cr_ref"] == cr["consent_receipt_id"], "cr_ref mismatch"
assert claims["registry_entry_digest"] == digest, "digest mismatch — approver signed a different version"
assert claims["sub"] == "dpo-finance@example.com", "signed_by mismatch"
print(json.dumps(claims, indent=2))
PY
```

Expected: the decoded claims print, with `cr_ref` matching the receipt ID and `registry_entry_digest` matching the digest you stored in step 3.

**Checkpoint.** `acks/oob-ack-7421-dpo-finance.jwt` verifies and the three bindings hold: receipt ID, registry-entry digest, approver identity.

---

## Step 5 — Reject a forged ack against a different registry-entry digest

Simulate the failure mode chapter 4 specifically forbids: "the DPO clicked approve last quarter, on a different state of the entry, and the approval record was quietly reused for this quarter's delta." Tamper with the digest and watch the verifier refuse.

```bash
python3 - <<'PY'
import jwt
tok = open("acks/oob-ack-7421-dpo-finance.jwt").read().strip()
key = open("acks/dpo-finance.key").read().strip()
claims = jwt.decode(tok, key, algorithms=["HS256"])
forged_digest = "sha256:" + ("0" * 64)
try:
    assert claims["registry_entry_digest"] == forged_digest, "digest mismatch — approver signed a different version"
    print("accepted (should NOT happen)")
except AssertionError as e:
    print("rejected:", e)
PY
```

Expected: `rejected: digest mismatch — approver signed a different version`.

This is the chapter-4 contract made mechanical: the DPO signed `v2026-11-15`, the delta is now `v2027-02-15`, the stored ack does not cover the new digest, and the approval MUST re-run. A click-only ack could not detect this.

**Checkpoint.** You observed the digest-binding reject a cross-version replay.

---

## Step 6 — Create the synthetic tool_call_events table

Build the minimal event table the chapter-4 reclamation query runs against.

```bash
sqlite3 events/audit.db <<'SQL'
CREATE TABLE tool_call_events (
    receipt_id TEXT,
    server_id TEXT,
    scope TEXT,
    fleet_id TEXT,
    invoked_at INTEGER,
    consent_receipt_id TEXT
);

-- refunds:write — the scope we just approved. Zero invocations in the window.
-- (no inserts.)

-- invoices:read — heavily used, no reclamation risk.
INSERT INTO tool_call_events VALUES
  ('ar-1','billing-mcp-stripe','invoices:read','underwriting-prod', strftime('%s','now','-25 days'),'cr-7420-invoices-read'),
  ('ar-2','billing-mcp-stripe','invoices:read','underwriting-prod', strftime('%s','now','-5 days'), 'cr-7420-invoices-read'),
  ('ar-3','billing-mcp-stripe','invoices:read','underwriting-prod', strftime('%s','now','-1 days'), 'cr-7420-invoices-read'),
  ('ar-4','billing-mcp-stripe','invoices:read','underwriting-prod', strftime('%s','now','-3 hours'),'cr-7420-invoices-read');

-- invoices:write — one use 35 days ago, nothing since. Below threshold.
INSERT INTO tool_call_events VALUES
  ('ar-5','billing-mcp-stripe','invoices:write','underwriting-prod', strftime('%s','now','-35 days'),'cr-7419-invoices-write');

-- Consent-receipt registry projection: list of currently-live scopes.
CREATE TABLE consent_receipts (
    consent_receipt_id TEXT PRIMARY KEY,
    server_id TEXT,
    scope TEXT,
    fleet_id TEXT,
    required_tier INTEGER,
    idle_reclamation_threshold_days INTEGER,
    granted_at INTEGER
);
INSERT INTO consent_receipts VALUES
  ('cr-7421-refunds-write',  'billing-mcp-stripe','refunds:write',  'underwriting-prod', 1, 30, strftime('%s','now','-15 days')),
  ('cr-7420-invoices-read',  'billing-mcp-stripe','invoices:read',  'underwriting-prod', 3, 90, strftime('%s','now','-120 days')),
  ('cr-7419-invoices-write', 'billing-mcp-stripe','invoices:write', 'underwriting-prod', 2, 30, strftime('%s','now','-120 days'));
SQL
echo "events db ready"
```

Expected: `events db ready`.

**Checkpoint.** `events/audit.db` has `tool_call_events` populated for the three scopes and a `consent_receipts` projection with per-scope `idle_reclamation_threshold_days`.

---

## Step 7 — Write and run the chapter-4 idle-scope reclamation query

Chapter 4's pseudocode:

```sql
SELECT consent_receipt_id, server_id, scope, fleet_id,
       MAX(invoked_at) AS last_used_at,
       COUNT(*) AS invocations_window
FROM tool_call_events
WHERE invoked_at > (NOW() - INTERVAL '30 days')
GROUP BY consent_receipt_id, server_id, scope, fleet_id;
```

Translate to SQLite and join against the consent-receipt registry so the output is specifically "scopes with zero invocations in their window, or window-count below threshold." Write `scripts/reclaim.sql`:

```sql
WITH window_counts AS (
    SELECT
      cr.consent_receipt_id,
      cr.server_id,
      cr.scope,
      cr.fleet_id,
      cr.required_tier,
      cr.idle_reclamation_threshold_days,
      cr.granted_at,
      COALESCE((
        SELECT MAX(e.invoked_at)
        FROM tool_call_events e
        WHERE e.consent_receipt_id = cr.consent_receipt_id
      ), 0) AS last_used_at,
      COALESCE((
        SELECT COUNT(*)
        FROM tool_call_events e
        WHERE e.consent_receipt_id = cr.consent_receipt_id
          AND e.invoked_at > strftime('%s','now') - (cr.idle_reclamation_threshold_days * 86400)
      ), 0) AS invocations_in_window
    FROM consent_receipts cr
)
SELECT
    consent_receipt_id,
    server_id,
    scope,
    fleet_id,
    required_tier,
    idle_reclamation_threshold_days,
    datetime(last_used_at, 'unixepoch') AS last_used_at_iso,
    invocations_in_window,
    CASE
      WHEN invocations_in_window = 0
           AND granted_at < strftime('%s','now') - (idle_reclamation_threshold_days * 86400)
      THEN 'flag_for_reclamation'
      ELSE 'live'
    END AS status
FROM window_counts
ORDER BY status DESC, required_tier ASC;
```

Run it:

```bash
sqlite3 -header -column events/audit.db < scripts/reclaim.sql
```

Expected (approximate — dates reflect `now`):

```
consent_receipt_id        server_id             scope            fleet_id            required_tier  idle_reclamation_threshold_days  last_used_at_iso     invocations_in_window  status
------------------------  --------------------  ---------------  ------------------  -------------  -------------------------------  -------------------  ---------------------  --------------------
cr-7421-refunds-write     billing-mcp-stripe    refunds:write    underwriting-prod   1              30                               1970-01-01 00:00:00  0                      live
cr-7419-invoices-write    billing-mcp-stripe    invoices:write   underwriting-prod   2              30                               ...-35 days...       0                      flag_for_reclamation
cr-7420-invoices-read     billing-mcp-stripe    invoices:read    underwriting-prod   3              90                               ...-3 hours...       4                      live
```

Read the output carefully:

- **`cr-7421-refunds-write`** — granted 15 days ago, zero invocations, but *still inside its 30-day threshold*. Status `live`. The 14-day pilot is the thing that will require review first (not reclamation); chapter 4 "Time-boxed trial approval" names that separately.
- **`cr-7419-invoices-write`** — last use 35 days ago, invocations_in_window = 0, granted 120 days ago. Status `flag_for_reclamation`. This is the exact row that feeds chapter 4's reclamation queue; the data-domain owner decides keep / revoke / shorten the next pilot, and a CAEP SET event (mod-303 ch 8) propagates the decision within the one-second SLO.
- **`cr-7420-invoices-read`** — four invocations in the 90-day window, last one 3 hours ago. Status `live`.

Chapter 4 "Reclamation after idle period" names the discipline: scopes below threshold feed a queue read by the data-domain owner; a revoke emits a CAEP SET event that revokes the matching scopes across the fleet within the one-second SLO; **the receipt is preserved** (marked `reclaimed_at`) so audit history survives; only the live-scope state changes.

**Checkpoint.** The query output distinguishes `live` from `flag_for_reclamation` and the row that gets flagged is specifically the `invoices:write` scope whose idle period exceeded its 30-day threshold.

---

## Step 8 — Simulate the reclamation decision and its receipt-side effect

The data-domain owner decides to revoke the flagged `invoices:write` scope. Simulate the receipt-side effect — a `reclaimed_at` marker — without deleting the receipt. Chapter 4 anti-pattern "Idle reclamation that cannot be overridden" specifically forbids deleting the receipt on reclamation.

Create a reclaimed-state receipt:

```bash
python3 - <<'PY'
import json
cr = {
    "version": "KI-CR-v1.1",
    "consent_receipt_id": "cr-7419-invoices-write",
    "services": [{"service": "billing-mcp-stripe:invoices:write"}],
    "extensions": {
        "mcp_scope": {
            "server_id": "billing-mcp-stripe",
            "scope": "invoices:write",
            "fleet_id": "underwriting-prod",
            "granted_at":  "2026-07-18T09:30:00Z",
            "reclaimed_at": "2026-11-15T10:00:00Z",
            "reclamation_reason": "idle_above_threshold",
            "reclamation_decision_signed_by": "dpo-finance@example.com",
            "linked_caep_set_jti": "evt-reclaim-7419"
        }
    }
}
open("receipts/cr-7419-invoices-write.reclaimed.json","w").write(json.dumps(cr, indent=2))
print("wrote reclaimed-state receipt")
PY
```

Then simulate the live-scope change: delete the row from `consent_receipts` so the gateway's next refresh no longer treats it as live.

```bash
sqlite3 events/audit.db "DELETE FROM consent_receipts WHERE consent_receipt_id = 'cr-7419-invoices-write';"
sqlite3 -header -column events/audit.db < scripts/reclaim.sql
```

Expected: the `cr-7419-invoices-write` row is gone from the output; the historical receipt lives on disk at `receipts/cr-7419-invoices-write.reclaimed.json`.

Four properties of the reclamation state to internalise:

- **The original receipt is preserved** — chapter 4 "receipts must be preserved post-reclamation; only the live-scope state changes."
- **The reclaimed state is a new signed artifact**, not an edit to the original. Append-only is the discipline that lets an auditor replay history.
- **`linked_caep_set_jti` points at the CAEP SET event** that propagated the revocation across the fleet within the one-second SLO.
- **`reclamation_reason`** is one of a small enum — `idle_above_threshold`, `vulnerability_posture_critical` (chapter 6 CVE finding), `expired`, `incident_response_revoke`.

**Checkpoint.** The idle scope is no longer in the live set; the reclamation-state receipt is on disk; the chapter-4 reclamation workflow is end-to-end observable.

---

## Final checkpoint

You now have:

1. A **Kantara-shape consent receipt** (`receipts/cr-7421-refunds-write.json`) with the `extensions.mcp_scope` block carrying scope, tool, fleet, tier, pilot window, reclamation threshold, expiry, and red-team evidence pointer.
2. A **registry-entry digest** (`receipts/registry-entry-v2026-11-15.sha256`) that the OOB ack is bound to.
3. A **signed OOB acknowledgement JWT** (`acks/oob-ack-7421-dpo-finance.jwt`) that cryptographically ties the approver to (i) the receipt ID, (ii) the registry-entry digest, (iii) the approver's identity, and expires in 24 hours.
4. A **signing script** (`scripts/sign_oob_ack.py`) and **verification sequence** that rejects a cross-version replay.
5. A **synthetic events database** (`events/audit.db`) with a `tool_call_events` table and a `consent_receipts` projection.
6. A **reclamation query** (`scripts/reclaim.sql`) that identifies scopes with zero (or sub-threshold) invocations in their tier-dependent window and flags them for the data-domain owner's queue.
7. A **reclaimed-state receipt** (`receipts/cr-7419-invoices-write.reclaimed.json`) and a database state that matches the "receipts preserved; live-scope state changed" chapter-4 discipline.

**What to do with the output.** Keep `~/lab-304-03/` as a reference. Exercise 03 runs the full chapter-4 approval workflow against a specific delta on the billing MCP server end-to-end — the artifacts in this lab are the three durable outputs that workflow produces, now mechanically familiar. Lab 02's signed-manifest pipeline and this lab's receipt pipeline compose: the `registry_entry_digest` the OOB ack signs over is produced by the lab-02 pipeline.

**Stretch (optional, not evaluated).**

- Replace the HS256 OOB ack with an **asymmetric** (RS256 or ES256) signature. Generate an RSA key pair with `openssl genpkey -algorithm RSA -out acks/dpo-priv.pem -pkeyopt rsa_keygen_bits:2048; openssl rsa -pubout -in acks/dpo-priv.pem -out acks/dpo-pub.pem`. Modify `sign_oob_ack.py` to use `algorithm="RS256"` and the private key; verify with `jwt.decode(..., open("acks/dpo-pub.pem").read(), algorithms=["RS256"])`. This is one step closer to the chapter-4 production shape (asymmetric with an HSM-held private key).
- Add an **action receipt** (chapter 5 Invariant 7) that references `cr-7421-refunds-write` and insert it into `tool_call_events`. Re-run the reclamation query and confirm `cr-7421-refunds-write` moves `last_used_at` to the inserted timestamp. This is the chapter-5-to-chapter-4 handshake in action.
- Write a second query that computes the chapter-4 **promotion_criteria** against the events table — error rate, overridden rate, incident-tag presence. The output is the input to the pilot → full-approval promotion decision at `trial_ends_at`.
- Draft a **CAEP SET event** (`events/caep-reclaim-7419.json`) for the reclamation — same shape as chapter 7's `session-revoked` event but with a custom event type `https://corp.example.com/schemas/mcp/scope-revoked`, carrying the `consent_receipt_id` and `fleet_id`. Chapter 7 "Revocation across A2A boundaries" points at this discipline for cross-tenant propagation.
