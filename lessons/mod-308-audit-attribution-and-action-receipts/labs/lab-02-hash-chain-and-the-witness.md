# Lab 02 — Hash-chain integrity: what the chain catches, what only the witness catches

**Duration:** 45–60 minutes.

**Objective.** Build the smallest possible hash-chained append-only log in pure Python — ten records, one externally-anchored witness — then run four surgical tamper scenarios against it and watch which the local `verify()` routine catches versus which require the externally-anchored witness. Build the reflex "the chain is strong but closed; the witness breaks the closure." By the end you have `append.py` / `verify.py` stubs you understand line-by-line, four tampered partition variants, and a short write-up of which attacks live inside the chain and which require the witness.

**Prerequisites.**

- [Chapter 3](../03-immutable-audit-logs.md) — append-only semantics, the `record_hash` / `prev_hash` / `chain_hash` triple, external anchoring via a witness, the four store-level tamper classes.
- Section "A sample chain verification routine" in [chapter 3](../03-immutable-audit-logs.md#a-sample-chain-verification-routine) — the Python-shaped pseudocode this lab's `verify.py` is a working variant of.
- A terminal with `python3` (≥ 3.10) and `jq`. Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-03 asks you to **design** the full audit-store configuration — retention matrix, storage-layout, access matrix, chain utilities, four tamper scenarios, legal-hold runbook. That is a design exercise. The muscle memory this lab builds is narrower: *why* the hash chain is not sufficient on its own, *what specifically* the externally-anchored witness breaks about a chain-rewrite attack, and *how* the four tamper classes decompose by which checker catches them. Without that intuition, exercise-03's deliverables are templates rather than considered artefacts.

**Scope note.** No cloud substrate. No retention policy. No canonical-JSON library — this lab canonicalises with `json.dumps(..., sort_keys=True, separators=(',', ':'))` for brevity (a real implementation uses RFC 8785 JCS; chapter 3 names the substitution). No real signing key — the witness is signed with HMAC-SHA256 against a static secret for the lab. In production the witness is **JOSE JWS over an asymmetric key in HSM/KMS** per chapter 3. Every substitution is noted in the `README` at the end.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-308-02/{scripts,partition,witness,tampered}
cd ~/lab-308-02
```

Expected: `ls` shows the four subdirectories.

**Checkpoint.** You are in `~/lab-308-02` with the four subdirectories created.

---

## Step 2 — Author the chain-append utility

Create `scripts/append.py` — a minimal appender that, given a new record, computes the three chain fields and appends the complete record to the partition file.

```python
#!/usr/bin/env python3
"""Minimal hash-chained appender for lab purposes.

A record is a JSON object. The partition is a JSON Lines file. Each appended
record carries:
  record_hash = SHA-256(canonical(record body without chain fields))
  prev_hash   = previous record's chain_hash (or '0'*64 for the genesis record)
  chain_hash  = SHA-256(record_hash || prev_hash)

See chapter 3 for the canonical rules this stub approximates. The production
form uses RFC 8785 JCS; this stub uses sort_keys + minimal separators."""
import hashlib
import json
import os
import sys


GENESIS_PREV = "sha256:" + "0" * 64


def canonical(obj) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode()


def sha256_hex(data: bytes) -> str:
    return "sha256:" + hashlib.sha256(data).hexdigest()


def last_chain_hash(partition_path: str) -> str:
    if not os.path.exists(partition_path) or os.path.getsize(partition_path) == 0:
        return GENESIS_PREV
    with open(partition_path, "rb") as f:
        last_line = f.readlines()[-1]
    return json.loads(last_line)["chain_hash"]


def append(partition_path: str, body: dict) -> dict:
    body = dict(body)  # shallow copy so we don't mutate the caller
    body.pop("record_hash", None)
    body.pop("prev_hash", None)
    body.pop("chain_hash", None)
    body["record_hash"] = sha256_hex(canonical(body))
    body["prev_hash"] = last_chain_hash(partition_path)
    body["chain_hash"] = sha256_hex(
        (body["record_hash"] + body["prev_hash"]).encode()
    )
    with open(partition_path, "a") as f:
        f.write(json.dumps(body) + "\n")
    return body


if __name__ == "__main__":
    partition = sys.argv[1]
    record = json.load(sys.stdin)
    written = append(partition, record)
    print(json.dumps(
        {"sequence": record.get("sequence"),
         "record_hash": written["record_hash"],
         "chain_hash": written["chain_hash"]},
        indent=2,
    ))
```

Mark it executable:

```bash
chmod +x scripts/append.py
```

**Checkpoint.** `scripts/append.py` is on disk. The three-field triple — `record_hash`, `prev_hash`, `chain_hash` — is computed exactly as [chapter 3](../03-immutable-audit-logs.md#the-chain) specifies.

---

## Step 3 — Author the chain-verify utility

Create `scripts/verify.py` — the local chain verifier. This is a working version of the pseudocode in [chapter 3](../03-immutable-audit-logs.md#a-sample-chain-verification-routine).

```python
#!/usr/bin/env python3
"""Chain-verify + witness-verify for lab purposes.

Reads a partition (JSON Lines) and (optionally) a witness file, asserts:
  - every record_hash is correct over the canonical body
  - every prev_hash matches the previous record's chain_hash
  - every chain_hash equals SHA-256(record_hash || prev_hash)
  - the witness's chain_head equals the partition's last chain_hash (or
    the witness post-dates the slice if the slice ends before the witness)
  - the witness's HMAC verifies against the shared secret (lab stub for the
    production JWS-over-HSM signature)

Lines not present in the chapter-3 pseudocode are commented; this lab stays
within the primitive."""
import hashlib
import hmac
import json
import os
import sys


GENESIS_PREV = "sha256:" + "0" * 64
WITNESS_SECRET = b"lab-only-witness-secret-do-not-use-in-prod"


def canonical(obj) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode()


def sha256_hex(data: bytes) -> str:
    return "sha256:" + hashlib.sha256(data).hexdigest()


def verify_partition(path: str) -> dict:
    results = {"ok": True, "errors": [], "last_chain_hash": GENESIS_PREV,
               "n_records": 0}
    with open(path) as f:
        prev_chain = GENESIS_PREV
        for idx, line in enumerate(f):
            record = json.loads(line)
            body = {k: v for k, v in record.items()
                    if k not in ("record_hash", "prev_hash", "chain_hash")}
            expected_record_hash = sha256_hex(canonical(body))
            if record["record_hash"] != expected_record_hash:
                results["ok"] = False
                results["errors"].append(
                    f"record_hash mismatch at index {idx} (sequence "
                    f"{record.get('sequence')}): expected "
                    f"{expected_record_hash}, got {record['record_hash']}"
                )
            if record["prev_hash"] != prev_chain:
                results["ok"] = False
                results["errors"].append(
                    f"prev_hash mismatch at index {idx}: expected "
                    f"{prev_chain}, got {record['prev_hash']}"
                )
            expected_chain_hash = sha256_hex(
                (record["record_hash"] + record["prev_hash"]).encode()
            )
            if record["chain_hash"] != expected_chain_hash:
                results["ok"] = False
                results["errors"].append(
                    f"chain_hash mismatch at index {idx}"
                )
            prev_chain = record["chain_hash"]
            results["n_records"] += 1
    results["last_chain_hash"] = prev_chain
    return results


def verify_witness(partition_result: dict, witness_path: str) -> dict:
    with open(witness_path) as f:
        witness = json.load(f)
    body = {k: v for k, v in witness.items() if k != "mac"}
    expected_mac = hmac.new(WITNESS_SECRET, canonical(body), hashlib.sha256) \
        .hexdigest()
    mac_ok = hmac.compare_digest(expected_mac, witness["mac"])
    head_ok = witness["chain_head"] == partition_result["last_chain_hash"]
    return {
        "witness_mac_ok": mac_ok,
        "chain_head_matches_partition": head_ok,
        "witness_chain_head": witness["chain_head"],
        "partition_last_chain_hash": partition_result["last_chain_hash"],
        "witness_signed_at": witness.get("signed_at"),
    }


if __name__ == "__main__":
    partition_path = sys.argv[1]
    witness_path = sys.argv[2] if len(sys.argv) > 2 else None
    partition_result = verify_partition(partition_path)
    print("== partition ==")
    print(json.dumps(partition_result, indent=2))
    if witness_path and os.path.exists(witness_path):
        witness_result = verify_witness(partition_result, witness_path)
        print("== witness ==")
        print(json.dumps(witness_result, indent=2))
```

Make it executable:

```bash
chmod +x scripts/verify.py
```

**Checkpoint.** `scripts/verify.py` implements the chapter-3 verify loop verbatim plus the external-witness check as a separate step so you can see the two signals independently.

---

## Step 4 — Author the witness emitter

Create `scripts/witness.py` — reads the current chain head from the partition, writes a signed witness record to `witness/`. In production this is JOSE JWS signed with an asymmetric key in HSM / KMS and anchored to a separate trust zone (transparency log, different-account object store, or public anchor). This lab uses HMAC-SHA256 against a static secret.

```python
#!/usr/bin/env python3
"""Witness emitter — lab stub.

Reads the partition's last chain_hash, writes a 'signed' (HMAC) witness file
to the witness directory. The production form is a JWS over an HSM key
posted to an externally-anchored sink (transparency log, different account,
public anchor); this stub keeps the shape and skips the infrastructure."""
import hashlib
import hmac
import json
import os
import sys


WITNESS_SECRET = b"lab-only-witness-secret-do-not-use-in-prod"


def canonical(obj) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode()


def last_chain_hash(partition_path: str) -> str:
    with open(partition_path, "rb") as f:
        last_line = f.readlines()[-1]
    return json.loads(last_line)["chain_hash"]


def emit_witness(partition_path: str, witness_dir: str, signed_at: str) -> str:
    body = {
        "partition": os.path.basename(partition_path),
        "chain_head": last_chain_hash(partition_path),
        "signed_at": signed_at,
        "witness_kid": "lab-witness-hmac-2026-12",
    }
    mac = hmac.new(WITNESS_SECRET, canonical(body), hashlib.sha256).hexdigest()
    witness = dict(body, mac=mac)
    out_path = os.path.join(witness_dir, f"{signed_at.replace(':', '-')}.witness.json")
    with open(out_path, "w") as f:
        json.dump(witness, f, indent=2)
    return out_path


if __name__ == "__main__":
    partition_path = sys.argv[1]
    witness_dir = sys.argv[2]
    signed_at = sys.argv[3]  # ISO-8601; passed in so the lab stays reproducible
    out = emit_witness(partition_path, witness_dir, signed_at)
    print(json.dumps({"written": out}, indent=2))
```

Mark it executable:

```bash
chmod +x scripts/witness.py
```

**Checkpoint.** `scripts/witness.py` is on disk. The witness body carries the partition name, the pinned chain head, a signing-key identifier, and a timestamp; the MAC seals the four together.

---

## Step 5 — Seed a 10-record partition

Append ten records spanning the chapter-3 record classes (five receipts, three policy decisions, one tier-change, one access-log) into one partition. The content is minimal — this lab is about the chain, not the record shapes. Run:

```bash
cat > /tmp/seed-records.sh <<'EOF'
#!/bin/bash
set -euo pipefail
P=partition/fleet-customer-ops-2026-12-01.jsonl
rm -f "$P"
for i in $(seq 1 10); do
  case $((i % 4)) in
    1) rt="aicg.action.receipt" ;;
    2) rt="policy.decision" ;;
    3) rt="aicg.audit.access" ;;
    *) rt="aicg.tier.change" ;;
  esac
  cat <<JSON | ./scripts/append.py "$P" > /dev/null
{
  "sequence": $i,
  "record_type": "$rt",
  "record_id": "rec-lab-$(printf '%04d' $i)",
  "emitted_at": "2026-12-01T10:$(printf '%02d' $((20 + i))):00.000Z",
  "payload": {"note": "seed record $i"}
}
JSON
done
EOF
chmod +x /tmp/seed-records.sh
/tmp/seed-records.sh
```

Confirm ten records landed:

```bash
wc -l partition/fleet-customer-ops-2026-12-01.jsonl
jq -c '{seq: .sequence, rt: .record_type, ch: (.chain_hash[0:18] + "...")}' \
  partition/fleet-customer-ops-2026-12-01.jsonl | head
```

Expected: ten lines; the chain hashes should all be distinct and the `prev_hash` of each record should match the `chain_hash` of the previous.

Now emit a witness over the current chain head:

```bash
./scripts/witness.py \
  partition/fleet-customer-ops-2026-12-01.jsonl \
  witness/ \
  2026-12-01T12:00:00Z
ls witness/
```

Expected: `witness/2026-12-01T12-00-00Z.witness.json` on disk with `chain_head`, `signed_at`, `witness_kid`, and `mac` fields.

**Checkpoint.** Partition `fleet-customer-ops-2026-12-01.jsonl` has 10 chain-linked records and one witness attestation covering the full chain.

---

## Step 6 — Verify the clean partition

```bash
./scripts/verify.py \
  partition/fleet-customer-ops-2026-12-01.jsonl \
  witness/2026-12-01T12-00-00Z.witness.json
```

Expected:

```json
== partition ==
{
  "ok": true,
  "errors": [],
  "last_chain_hash": "sha256:...",
  "n_records": 10
}
== witness ==
{
  "witness_mac_ok": true,
  "chain_head_matches_partition": true,
  ...
}
```

Both checks pass. The chain is self-consistent and the witness matches.

**Checkpoint.** A clean partition passes both the local chain-verify and the external-witness check.

---

## Step 7 — Run four tamper scenarios

Each scenario is the smallest possible edit that exercises exactly one of the chapter-3 tamper classes. For each one, run `verify.py` and record which check (chain, witness, both, or neither) catches it.

### Tamper 1 — single-record field edit

Copy the clean partition and edit `payload.note` on record 5 without touching the chain fields:

```bash
cp partition/fleet-customer-ops-2026-12-01.jsonl \
   tampered/t1-field-edit.jsonl
python3 -c '
import json, sys
path = "tampered/t1-field-edit.jsonl"
lines = open(path).readlines()
r = json.loads(lines[4])
r["payload"]["note"] = "TAMPERED — attacker edited this field"
lines[4] = json.dumps(r) + "\n"
open(path, "w").writelines(lines)
'
./scripts/verify.py tampered/t1-field-edit.jsonl \
  witness/2026-12-01T12-00-00Z.witness.json
```

Expected: `ok: false`, `errors` naming `record_hash mismatch at index 4` AND cascading `prev_hash mismatch at index 5` (and every subsequent index). The witness also mismatches because the partition's last `chain_hash` no longer matches the witnessed head.

**Observation.** A single-field edit is caught **locally by the chain** without needing the witness — the `record_hash` of the edited record no longer matches its body. The cascade ensures every subsequent record also flags.

### Tamper 2 — record deletion

Copy the clean partition and delete record 5:

```bash
cp partition/fleet-customer-ops-2026-12-01.jsonl \
   tampered/t2-deletion.jsonl
python3 -c '
lines = open("tampered/t2-deletion.jsonl").readlines()
del lines[4]
open("tampered/t2-deletion.jsonl", "w").writelines(lines)
'
./scripts/verify.py tampered/t2-deletion.jsonl \
  witness/2026-12-01T12-00-00Z.witness.json
```

Expected: `ok: false`, `errors` naming a `prev_hash mismatch at index 4` (the new fifth record was previously record 6 and its `prev_hash` still points at record 5's chain hash, not record 4's). The witness also mismatches.

**Observation.** Deletion is caught by the chain alone — the `prev_hash` of the record following the deleted one points at a chain head that no longer exists in the partition.

### Tamper 3 — reorder two records

Copy the clean partition and swap records 5 and 6 verbatim (without rewriting the chain fields):

```bash
cp partition/fleet-customer-ops-2026-12-01.jsonl \
   tampered/t3-reorder.jsonl
python3 -c '
lines = open("tampered/t3-reorder.jsonl").readlines()
lines[4], lines[5] = lines[5], lines[4]
open("tampered/t3-reorder.jsonl", "w").writelines(lines)
'
./scripts/verify.py tampered/t3-reorder.jsonl \
  witness/2026-12-01T12-00-00Z.witness.json
```

Expected: `ok: false`, `errors` naming `prev_hash mismatch at index 4` (record 6 came second in the new order but its `prev_hash` points at record 4's chain hash, while the preceding record in the file is now record 5 whose chain hash is different).

**Observation.** Reordering is caught by the chain — the `prev_hash` sequence encodes order. The witness also mismatches.

### Tamper 4 — full-history rewrite

The attacker has full write access to the partition. They rewrite the entire chain from genesis so every `record_hash`, `prev_hash`, and `chain_hash` are internally consistent *but* the record bodies have been changed (every `payload.note` is now the string `"attacker's rewrite"`). The chain is self-consistent; the attacker, however, does **not** have the lab's witness key.

```bash
python3 -c '
import json, hashlib
GENESIS_PREV = "sha256:" + "0" * 64
def canonical(obj):
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode()
def sha(data):
    return "sha256:" + hashlib.sha256(data).hexdigest()

src = open("partition/fleet-customer-ops-2026-12-01.jsonl").readlines()
out = []
prev = GENESIS_PREV
for line in src:
    r = json.loads(line)
    r["payload"] = {"note": "attackers rewrite"}
    body = {k: v for k, v in r.items()
            if k not in ("record_hash", "prev_hash", "chain_hash")}
    rh = sha(canonical(body))
    ch = sha((rh + prev).encode())
    r["record_hash"] = rh
    r["prev_hash"] = prev
    r["chain_hash"] = ch
    prev = ch
    out.append(json.dumps(r) + "\n")
open("tampered/t4-history-rewrite.jsonl", "w").writelines(out)
'
./scripts/verify.py tampered/t4-history-rewrite.jsonl \
  witness/2026-12-01T12-00-00Z.witness.json
```

Expected: `partition: ok: true` (**the chain verifies cleanly — the rewrite is internally consistent**) **but** `chain_head_matches_partition: false` (the partition's final `chain_hash` is different from the witnessed head). The `witness_mac_ok` field is still `true` — the witness itself is intact; only its recorded chain head disagrees with the current partition.

**Observation.** The full-history rewrite is **the chapter-3 attack the witness is specifically designed to catch**. The chain-verify routine *alone* passes. The witness *alone* catches it. Without external anchoring, a corrupt administrator with full write access could rewrite history without detection — this is the closure the witness breaks.

### Record the per-scenario catch

Write the summary to `tampered/tamper-report.md`:

```markdown
| Tamper | Chain catches? | Witness catches? | Primary mechanism |
|---|---|---|---|
| t1 field edit | **yes** (record_hash mismatch + cascading prev_hash) | yes (head mismatch) | chain — local |
| t2 deletion | **yes** (prev_hash mismatch at successor) | yes (head mismatch) | chain — local |
| t3 reorder | **yes** (prev_hash sequence) | yes (head mismatch) | chain — local |
| t4 full-history rewrite | **no — chain verifies clean** | **yes — only the witness catches it** | **witness — external anchor** |
```

**Checkpoint.** All four tampers are detected; tamper 4 is detected **only** by the witness check. This is the chapter-3 claim "A hash chain alone is strong but closed — an attacker with full write access could rewrite the entire chain from genesis" demonstrated against your own partition.

---

## Step 8 — Write the production-vs-lab substitution note

Chapter 3 names a stronger substrate at every point. Record the substitutions and why each matters. Save as `partition/production-substitutions.md`:

```markdown
# Lab stubs → production substrate (chapter 3)

| Lab | Production (chapter 3) | Why the substitution matters |
|---|---|---|
| `json.dumps(sort_keys=True, separators=(',',':'))` | **RFC 8785 JCS** canonicalisation | JCS fixes number encoding, Unicode normalisation, key sort rules — the lab stub is close for ASCII-only, small records but will produce chain-breaking hash drift on Unicode, floats with trailing zeros, and nested objects with non-ASCII keys. |
| HMAC-SHA256 with a shared secret | **JWS (asymmetric) over an HSM/KMS-held key**, dual-control on rotation | The lab's shared secret is a symmetric credential; anyone with read access can forge a witness. An HSM-held private key keeps signing out of operator hands and the public verification key is distributable. |
| Local file in `witness/` | **Externally-anchored sink in a separate trust zone** (transparency log, different-account object store, or public anchor) | A witness in the same filesystem as the partition can be rewritten alongside the chain. Separation of trust zones is the property the external anchor delivers. |
| Flat JSON Lines in a directory | **S3 Object Lock Compliance mode** (or GCS Bucket Lock, or Azure Immutable Blob) | A filesystem allows in-place overwrite. Compliance-mode WORM refuses deletion and overwrite until the retention timestamp elapses, including by the root account. |
| Chain partition manually picked by filename | **Partition by `(fleet, date)` or `(tier, date)`** with per-partition witness emission | A single global chain creates throughput contention and single-partition brittleness. Per-partition chains + per-partition witness independence is the chapter-3 production shape. |
```

**Checkpoint.** `partition/production-substitutions.md` enumerates the five lab stubs, names the production substrate from [chapter 3](../03-immutable-audit-logs.md), and explains the specific property each substitution brings back.

---

## Final checkpoint

You now have:

1. A **minimal appender** that produces the `record_hash` / `prev_hash` / `chain_hash` triple exactly as [chapter 3](../03-immutable-audit-logs.md) specifies (`scripts/append.py`).
2. A **minimal verifier** that implements the chapter-3 verification pseudocode over a partition and against a witness (`scripts/verify.py`).
3. A **minimal witness emitter** that signs a chain head to an external file (`scripts/witness.py`).
4. A **clean 10-record partition** that passes both the chain and the witness checks (`partition/fleet-customer-ops-2026-12-01.jsonl` + `witness/*.witness.json`).
5. **Four tampered partitions** that each exercise one tamper class — field edit, deletion, reorder, full-history rewrite (`tampered/t{1,2,3,4}-*.jsonl`).
6. A **per-tamper catch table** (`tampered/tamper-report.md`) that names which check (chain / witness / both) catches each class.
7. A **production-substitution note** (`partition/production-substitutions.md`) that enumerates each lab stub and the chapter-3 production substrate that replaces it.

**What to do with the output.** Keep `~/lab-308-02/` as a reference for exercise-03 (the full audit-store design). The chain primitive here is the primitive exercise-03 builds the retention matrix, storage layout, and access matrix around; the tamper table is the exact scenario set exercise-03 walks against the full artefact. The production-substitution note is a reminder that **this lab is not a production implementation** — every stub names what has to change to become one.

**Stretch (optional, not evaluated).**

- **Add a correction record.** Chapter 3 is explicit that corrections **append, not overwrite**: a wrong record stays in place and a new `aicg.correction` record references it. Append an `aicg.correction` record (fields: `record_type`, `corrects_record_id`, `correction_reason`, standard chain fields) that corrects record 3 in the partition. Re-run `verify.py`; expect both checks to still pass (the correction extended the chain by one; emit a fresh witness after). Confirm by jq query that both the original and the correction are present and the chain is intact.
- **Partition by tier.** Rerun the seed with two partitions — `fleet-customer-ops-tier-T1-2026-12-01.jsonl` and `fleet-customer-ops-tier-T2-2026-12-01.jsonl` — each with its own witness. Observe that tampering with one does not propagate to the other; the tamper report expands by partition. This is the chapter-3 "Per-partition chains" guidance made concrete.
- **Second witness sink.** Emit the witness to a second directory (`witness-sink-b/`) in addition to `witness/`, with a different signing key (second shared secret) — a lab-sized version of chapter 3's "a transparency log *and* an external attestation surface in a different cloud account" discipline. Simulate a compromise of one sink by deleting its witness file; confirm `verify.py` (given the surviving sink's witness) still catches the history-rewrite attack. The exercise-03 stretch goal "publish the witness to a *second* sink in a different trust zone" is this pattern at production scale.
