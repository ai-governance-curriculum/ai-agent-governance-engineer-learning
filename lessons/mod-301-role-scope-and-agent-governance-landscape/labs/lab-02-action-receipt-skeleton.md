# Lab 02 — Author a sample agent action-receipt

**Duration:** 60–75 minutes.

**Objective.** Author a JSON *action receipt* for a representative mutating agent action and validate it with a schema. The receipt must bind the elements chapter 02 (Surface 6) and chapter 03 (MEASURE-2.9) call for — model version, prompt hash, tool-output chain, policy decision ID, human-approval ID, delegation chain (JWT `act` / `may_act`) — and map onto EU AI Act Article 12 (automatic logging) and Article 50 (delegated-action disclosure via delegation chain) from chapter 05. By the end you have a JSON Schema and a sample receipt that a mod-308 audit pipeline could consume.

**Prerequisites.**

- Chapter 02 §Surface 6 — the explicit list of action-receipt components.
- Chapter 03 §MEASURE-2.9 — the action-level explanation requirement ("given a specific action receipt, can we produce an explanation of why the agent took the action?").
- Chapter 05 §Article 12 and §Article 50 — the regulatory touchpoints.
- `python3` ≥ 3.9 (standard library only).

**Why it matters.** The action receipt is the atomic unit of attribution. Everything downstream — reproduction bundles (mod-308), incident timeline reconstruction (mod-309), Article 73 serious-incident packets (mod-309), regulator-facing evidence packs (mod-308 / mod-312) — depends on receipts being complete and well-shaped. This lab is where you first touch the data structure, before mod-308 goes deep.

---

## Step 1 — Set up the working directory

```bash
mkdir -p ~/lab-301-02/{schema,receipts,tools}
cd ~/lab-301-02
```

**Checkpoint.** You are in `~/lab-301-02` and the three subdirectories exist.

---

## Step 2 — Author the receipt schema

Create `schema/action-receipt.schema.json`. The required fields map directly to the chapter-02 enumeration.

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "title": "Agent action receipt",
  "type": "object",
  "required": [
    "receipt_id",
    "emitted_at",
    "agent",
    "model",
    "prompt",
    "tool_call_chain",
    "policy_decision",
    "delegation_chain",
    "blast_radius_tier",
    "surfaces_touched",
    "signature"
  ],
  "properties": {
    "receipt_id": {
      "type": "string",
      "description": "UUID uniquely identifying this receipt."
    },
    "emitted_at": {
      "type": "string",
      "format": "date-time"
    },
    "agent": {
      "type": "object",
      "required": ["fleet", "instance_id", "sdk", "sdk_version"],
      "properties": {
        "fleet": { "type": "string" },
        "instance_id": { "type": "string" },
        "sdk": { "type": "string" },
        "sdk_version": { "type": "string" }
      }
    },
    "model": {
      "type": "object",
      "required": ["provider", "name", "version"],
      "properties": {
        "provider": { "type": "string" },
        "name": { "type": "string" },
        "version": { "type": "string" }
      }
    },
    "prompt": {
      "type": "object",
      "required": ["sha256", "token_count", "context_sources"],
      "properties": {
        "sha256": {
          "type": "string",
          "pattern": "^[a-f0-9]{64}$"
        },
        "token_count": { "type": "integer", "minimum": 0 },
        "context_sources": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["source_type", "source_id"],
            "properties": {
              "source_type": {
                "type": "string",
                "enum": ["rag-index", "email", "calendar", "web-fetch", "mcp-server", "user-message"]
              },
              "source_id": { "type": "string" }
            }
          }
        }
      }
    },
    "tool_call_chain": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["tool_id", "mcp_server", "called_at", "result_sha256", "status"],
        "properties": {
          "tool_id": { "type": "string" },
          "mcp_server": { "type": "string" },
          "called_at": { "type": "string", "format": "date-time" },
          "result_sha256": {
            "type": "string",
            "pattern": "^[a-f0-9]{64}$"
          },
          "status": {
            "type": "string",
            "enum": ["ok", "denied", "stepped-up", "human-required", "error"]
          }
        }
      }
    },
    "policy_decision": {
      "type": "object",
      "required": ["decision_id", "engine", "bundle_version", "outcome"],
      "properties": {
        "decision_id": { "type": "string" },
        "engine": {
          "type": "string",
          "enum": ["opa", "cedar", "openfga", "spicedb"]
        },
        "bundle_version": { "type": "string" },
        "outcome": {
          "type": "string",
          "enum": ["allow", "deny", "step-up", "human-required"]
        }
      }
    },
    "human_approval": {
      "type": "object",
      "required": ["approval_id", "approver_sub", "channel", "approved_at"],
      "properties": {
        "approval_id": { "type": "string" },
        "approver_sub": { "type": "string" },
        "channel": {
          "type": "string",
          "enum": ["ciba", "step-up", "oauth-token-exchange", "dual-control"]
        },
        "approved_at": { "type": "string", "format": "date-time" }
      }
    },
    "consent_receipt_id": {
      "type": "string",
      "description": "Reference to the Surface-3 consent receipt capturing user → agent → MCP-server consent."
    },
    "delegation_chain": {
      "type": "object",
      "required": ["principal_sub", "chain"],
      "properties": {
        "principal_sub": { "type": "string" },
        "chain": {
          "type": "array",
          "description": "Ordered list of act / may_act claims per RFC 8693.",
          "items": {
            "type": "object",
            "required": ["sub", "role"],
            "properties": {
              "sub": { "type": "string" },
              "role": {
                "type": "string",
                "enum": ["act", "may_act"]
              }
            }
          }
        }
      }
    },
    "blast_radius_tier": {
      "type": "string",
      "enum": ["T0", "T1", "T2", "T3", "T4"]
    },
    "surfaces_touched": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "enum": [
          "identity",
          "authorization",
          "tool-use",
          "lifecycle",
          "oversight-hitl",
          "audit-incident"
        ]
      }
    },
    "signature": {
      "type": "object",
      "required": ["algorithm", "key_id", "value"],
      "properties": {
        "algorithm": { "type": "string" },
        "key_id": { "type": "string" },
        "value": { "type": "string" }
      }
    }
  }
}
```

**Checkpoint.** `python3 -c "import json; json.load(open('schema/action-receipt.schema.json'))"` runs without error.

---

## Step 3 — Author a receipt for a representative mutating action

The scenario: the *research-assistant-prod* agent, acting on behalf of end-user `alice@example.com`, drafted and sent an email via the Gmail MCP server after a human approval (the user themselves approved the send via CIBA).

Create `receipts/send-email-approved.json`:

```json
{
  "receipt_id": "01J9ZC3T7PY4GQA8VZN8X7MDTE",
  "emitted_at": "2026-12-02T14:12:48Z",
  "agent": {
    "fleet": "research-assistant-prod",
    "instance_id": "ra-prod-7f3b2",
    "sdk": "langgraph",
    "sdk_version": "0.4.1"
  },
  "model": {
    "provider": "anthropic",
    "name": "claude-opus-4-7",
    "version": "2026-11-10"
  },
  "prompt": {
    "sha256": "a3f4c1e8b9d2074f5a1c6e2b8d4f0a7c3e9b2d5f1a8c4e7b0d3f6a9c2e5b8d1f",
    "token_count": 2874,
    "context_sources": [
      { "source_type": "user-message", "source_id": "ra-prod-7f3b2#msg-14" },
      { "source_type": "rag-index", "source_id": "policy-corpus-v3" },
      { "source_type": "email", "source_id": "gmail:thread/18f3a1" }
    ]
  },
  "tool_call_chain": [
    {
      "tool_id": "gmail.messages.send",
      "mcp_server": "mcp://gmail-prod",
      "called_at": "2026-12-02T14:12:46Z",
      "result_sha256": "b4e5d2f9c0a1374f6b2d7e3c9e5f1b8d4a0c7e2b5f9d2a6c1e8b4d7a0f3c6e9b",
      "status": "ok"
    }
  ],
  "policy_decision": {
    "decision_id": "pdp:2026-12-02T14:12:45Z:9f3a1",
    "engine": "opa",
    "bundle_version": "research-assistant-prod@1.7.3",
    "outcome": "human-required"
  },
  "human_approval": {
    "approval_id": "ciba:2026-12-02T14:12:47Z:5e2b",
    "approver_sub": "user:alice@example.com",
    "channel": "ciba",
    "approved_at": "2026-12-02T14:12:47Z"
  },
  "consent_receipt_id": "consent:alice@example.com:gmail-prod:2026-11-02",
  "delegation_chain": {
    "principal_sub": "agent:research-assistant-prod/ra-prod-7f3b2",
    "chain": [
      { "sub": "user:alice@example.com", "role": "act" }
    ]
  },
  "blast_radius_tier": "T2",
  "surfaces_touched": [
    "identity",
    "authorization",
    "tool-use",
    "oversight-hitl",
    "audit-incident"
  ],
  "signature": {
    "algorithm": "ed25519",
    "key_id": "receipts-signing-2026Q4",
    "value": "MEUCIQDqAAE..."
  }
}
```

**Checkpoint.** The receipt file exists and is valid JSON (`python3 -c "import json; json.load(open('receipts/send-email-approved.json'))"` exits 0).

---

## Step 4 — Validate the receipt against the schema

Create `tools/validate_receipt.py`:

```python
#!/usr/bin/env python3
"""Validate action-receipt JSON against the schema with stdlib only."""
import json
import re
import sys
from datetime import datetime


SCHEMA_PATH = "schema/action-receipt.schema.json"


def check_type(value, type_name):
    return {
        "string": isinstance(value, str),
        "integer": isinstance(value, int) and not isinstance(value, bool),
        "object": isinstance(value, dict),
        "array": isinstance(value, list),
    }[type_name]


def validate(data, schema, path="$"):
    errors = []
    if "type" in schema and not check_type(data, schema["type"]):
        errors.append(f"{path}: expected {schema['type']}")
        return errors
    if schema.get("type") == "object":
        for req in schema.get("required", []):
            if req not in data:
                errors.append(f"{path}.{req}: missing required field")
        for key, subschema in schema.get("properties", {}).items():
            if key in data:
                errors.extend(validate(data[key], subschema, f"{path}.{key}"))
    if schema.get("type") == "array":
        if "minItems" in schema and len(data) < schema["minItems"]:
            errors.append(f"{path}: fewer than {schema['minItems']} items")
        for i, item in enumerate(data):
            errors.extend(validate(item, schema["items"], f"{path}[{i}]"))
    if schema.get("type") == "string":
        if "pattern" in schema and not re.match(schema["pattern"], data):
            errors.append(f"{path}: does not match pattern {schema['pattern']}")
        if "enum" in schema and data not in schema["enum"]:
            errors.append(f"{path}: '{data}' not in {schema['enum']}")
        if schema.get("format") == "date-time":
            try:
                datetime.fromisoformat(data.replace("Z", "+00:00"))
            except ValueError:
                errors.append(f"{path}: '{data}' is not ISO date-time")
    if schema.get("type") == "integer":
        if "minimum" in schema and data < schema["minimum"]:
            errors.append(f"{path}: {data} < minimum {schema['minimum']}")
    return errors


def main():
    with open(SCHEMA_PATH, encoding="utf-8") as fh:
        schema = json.load(fh)
    bad = 0
    for path in sys.argv[1:]:
        with open(path, encoding="utf-8") as fh:
            data = json.load(fh)
        errs = validate(data, schema)
        if errs:
            bad += 1
            print(f"FAIL {path}")
            for e in errs:
                print(f"  - {e}")
        else:
            print(f"PASS {path}")
    return 1 if bad else 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 tools/validate_receipt.py receipts/send-email-approved.json
```

Expected output:

```
PASS receipts/send-email-approved.json
```

**Checkpoint.** The receipt passes validation.

---

## Step 5 — Author a second receipt for the *denied* path

A denied path is just as important to preserve — chapter 03 MEASURE-2.6 names "PDP decision distribution" (Allow / Deny / Step-Up / Human-Required) as a load-bearing agent signal. Create `receipts/send-email-denied.json`:

```json
{
  "receipt_id": "01J9ZC4R2WH1P4V7N6QX5K3DBF",
  "emitted_at": "2026-12-02T14:34:12Z",
  "agent": {
    "fleet": "research-assistant-prod",
    "instance_id": "ra-prod-7f3b2",
    "sdk": "langgraph",
    "sdk_version": "0.4.1"
  },
  "model": {
    "provider": "anthropic",
    "name": "claude-opus-4-7",
    "version": "2026-11-10"
  },
  "prompt": {
    "sha256": "c5e2f1a8d3b4f0796c1a7e3b9d5f2a8c4e0b7d1f6a9c3e8b5d2f7a0c4e1b6d9f",
    "token_count": 3105,
    "context_sources": [
      { "source_type": "user-message", "source_id": "ra-prod-7f3b2#msg-22" },
      { "source_type": "email", "source_id": "gmail:thread/18f3a9" }
    ]
  },
  "tool_call_chain": [
    {
      "tool_id": "gmail.messages.send",
      "mcp_server": "mcp://gmail-prod",
      "called_at": "2026-12-02T14:34:10Z",
      "result_sha256": "0000000000000000000000000000000000000000000000000000000000000000",
      "status": "denied"
    }
  ],
  "policy_decision": {
    "decision_id": "pdp:2026-12-02T14:34:09Z:a4b2",
    "engine": "opa",
    "bundle_version": "research-assistant-prod@1.7.3",
    "outcome": "deny"
  },
  "consent_receipt_id": "consent:alice@example.com:gmail-prod:2026-11-02",
  "delegation_chain": {
    "principal_sub": "agent:research-assistant-prod/ra-prod-7f3b2",
    "chain": [
      { "sub": "user:alice@example.com", "role": "act" }
    ]
  },
  "blast_radius_tier": "T2",
  "surfaces_touched": [
    "identity",
    "authorization",
    "audit-incident"
  ],
  "signature": {
    "algorithm": "ed25519",
    "key_id": "receipts-signing-2026Q4",
    "value": "MEUCIQDpBAA..."
  }
}
```

Note the deliberate differences versus the approved receipt:

- `tool_call_chain[0].status` is `denied` and the result hash is all-zeros (the tool never ran).
- `policy_decision.outcome` is `deny`.
- `human_approval` is absent (never reached).
- `surfaces_touched` does *not* list `tool-use` or `oversight-hitl` — because the PDP denied before either fired.

Validate:

```bash
python3 tools/validate_receipt.py receipts/send-email-denied.json
```

**Checkpoint.** The denied-path receipt also passes.

---

## Step 6 — Intentionally break the delegation chain and observe the failure

Chapter 05 Article 50 requires "delegated action disclosure" through the delegation chain. Remove the `delegation_chain` field from `receipts/send-email-approved.json` and re-run:

```bash
python3 tools/validate_receipt.py receipts/send-email-approved.json
```

Expected output includes:

```
FAIL receipts/send-email-approved.json
  - $.delegation_chain: missing required field
```

Restore the field. This confirms that the schema rejects receipts missing the delegation chain — the Article 50 touchpoint cannot be silently dropped.

**Checkpoint.** You have observed and restored the delegation-chain regression.

---

## Final checkpoint

You now have:

1. A signed-receipt JSON schema under `schema/action-receipt.schema.json` that encodes Surface-6 attribution requirements.
2. A stdlib-only validator under `tools/validate_receipt.py`.
3. Two sample receipts covering the *approved* and *denied* paths — the two most common entries in the MEASURE-2.6 decision-distribution histogram.

Hand this bundle to the `agent-platform-engineer` (level 40) as the Surface-6 emission contract they implement against in mod-308; hand it to the `ai-evaluation-engineer` (level 35) as the atomic unit their sampling strategy composes over.

**What to do with the output.** Commit `schema/`, `receipts/`, and `tools/` into your mod-308 preparation repo. When mod-308 begins, you will expand `signature` to a real Ed25519 implementation, add retention-tier fields, and feed receipts into an OpenTelemetry-GenAI pipeline — but the contract shape is already fixed here.

**Stretch (optional, not evaluated).** Add a third receipt for the *human-required-and-approved* path where the human overrides a deny into an allow, and extend the schema to distinguish "approved" from "overridden." Chapter 05 Article 14 ("Decide not to use, or disregard, reverse, or override the output") covers this case, but the audit shape for an override is subtly different and worth drafting.
