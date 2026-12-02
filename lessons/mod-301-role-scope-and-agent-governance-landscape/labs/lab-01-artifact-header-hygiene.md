# Lab 01 — Artifact-header hygiene for ISO/IEC 42001 clause 7.5

**Duration:** 45–60 minutes.

**Objective.** Stand up a reusable YAML artifact-header template that satisfies ISO/IEC 42001 clause 7.5 (Documented information) for this role's outputs, then apply it to three representative artifact stubs (a policy-bundle metadata file, an MCP server attestation, an incident playbook) and validate the headers with a schema checker. By the end you have a working `artifact-header.schema.json` you can drop into any downstream mod-302 … mod-309 repo.

**Prerequisites.**

- Chapter 04 — *ISO/IEC 42001 clause structure for agents* read, especially §7.5 and §8.4 and the Annex A control-themes list.
- Chapter 02 — the six surfaces, enough to populate the `surface` field correctly.
- Chapter 03 — enough NIST AI RMF fluency to populate the `nist-ai-rmf` list with one real subcategory per artifact.
- A terminal with `python3` ≥ 3.9 (standard library only — no third-party installs required).
- A working directory you can create files in.

**Why it matters.** Chapter 04 states that clause 7.5 is "where the role's artifact-hygiene habit pays off" — the YAML header is what the internal auditor, the `ai-evaluation-engineer`, and the `ai-governance-analyst` all read first. If every artifact is self-describing, clause 9.2 (internal audit) is a readable traversal rather than an archaeology dig. This lab turns the chapter's example header into an enforceable schema.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-301-01/{artifacts,tools}
cd ~/lab-301-01
```

Expected: `ls` shows `artifacts/` and `tools/`.

**Checkpoint.** You are in `~/lab-301-01` and the two subdirectories exist.

---

## Step 2 — Author the artifact-header schema

Write `tools/artifact-header.schema.json` using the fields the chapter-04 example and the six-surface vocabulary require. Use your editor to create the file with this content:

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "title": "AI Agent Governance Engineer artifact header",
  "type": "object",
  "required": [
    "title",
    "artifact-type",
    "owner",
    "reviewer",
    "version",
    "approved-on",
    "next-review",
    "scope",
    "surface",
    "nist-ai-rmf",
    "iso-iec-42001-clauses"
  ],
  "properties": {
    "title": { "type": "string", "minLength": 3 },
    "artifact-type": {
      "type": "string",
      "enum": [
        "policy-bundle",
        "identity-profile",
        "mcp-server-attestation",
        "hitl-runbook",
        "audit-schema",
        "incident-playbook",
        "impact-assessment-technical-sections",
        "control-coverage-matrix"
      ]
    },
    "owner": { "type": "string" },
    "reviewer": { "type": "string" },
    "version": {
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "approved-on": { "type": "string", "format": "date" },
    "next-review": { "type": "string", "format": "date" },
    "scope": {
      "type": "object",
      "required": ["agent-fleet", "blast-radius-tier"],
      "properties": {
        "agent-fleet": { "type": "string" },
        "blast-radius-tier": {
          "type": "string",
          "enum": ["T0", "T1", "T2", "T3", "T4"]
        }
      }
    },
    "surface": {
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
    "nist-ai-rmf": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string",
        "pattern": "^(GOVERN|MAP|MEASURE|MANAGE)-[0-9]+(\\.[0-9]+)?$"
      }
    },
    "iso-iec-42001-clauses": {
      "type": "array",
      "minItems": 1,
      "items": { "type": "string" }
    },
    "regulatory": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

**Checkpoint.** The schema file exists and `python3 -c "import json; json.load(open('tools/artifact-header.schema.json'))"` runs without error.

---

## Step 3 — Author three artifact stubs with headers

Each stub is a Markdown file whose top block is YAML front-matter. The body can be a one-sentence placeholder — the lab is about the *header*, not the body.

### 3a. `artifacts/policy-bundle-hr-assistant.md` — a policy-bundle metadata artifact

```markdown
---
title: "Policy bundle — hr-assistant-prod"
artifact-type: policy-bundle
owner: ai-agent-governance-engineer
reviewer: ai-evaluation-engineer
version: 0.1.0
approved-on: 2026-12-02
next-review: 2027-06-02
scope:
  agent-fleet: hr-assistant-prod
  blast-radius-tier: T2
surface:
  - authorization
nist-ai-rmf:
  - MANAGE-2.3
  - MEASURE-2.6
iso-iec-42001-clauses:
  - "8.1"
  - "8.3"
regulatory:
  - eu-ai-act-article-15
---

Placeholder body — see mod-303 for the OPA / Cedar / OpenFGA bundle contents.
```

### 3b. `artifacts/mcp-attestation-workday.md` — an MCP server attestation

```markdown
---
title: "MCP server attestation — HR / Workday"
artifact-type: mcp-server-attestation
owner: ai-agent-governance-engineer
reviewer: ai-evaluation-engineer
version: 1.3.0
approved-on: 2026-09-15
next-review: 2027-03-15
scope:
  agent-fleet: hr-assistant-prod
  blast-radius-tier: T2
surface:
  - tool-use
nist-ai-rmf:
  - MAP-4
  - MEASURE-2.6
  - MANAGE-3.1
iso-iec-42001-clauses:
  - "8.1"
  - "8.3"
  - "Annex-A-third-party"
regulatory:
  - eu-ai-act-article-15
  - gdpr-article-25
---

Placeholder body — see mod-304 for the attestation detail.
```

### 3c. `artifacts/incident-playbook-indirect-prompt-injection.md` — an incident playbook

```markdown
---
title: "Incident playbook — indirect prompt injection via retrieved document"
artifact-type: incident-playbook
owner: ai-agent-governance-engineer
reviewer: ai-evaluation-engineer
version: 0.2.0
approved-on: 2026-11-18
next-review: 2027-05-18
scope:
  agent-fleet: research-assistant-prod
  blast-radius-tier: T3
surface:
  - audit-incident
  - oversight-hitl
nist-ai-rmf:
  - MANAGE-2.4
  - MANAGE-4.3
iso-iec-42001-clauses:
  - "10.2"
regulatory:
  - eu-ai-act-article-73
---

Placeholder body — triage shape per mod-309.
```

**Checkpoint.** All three Markdown files exist under `artifacts/` and open cleanly in your editor.

---

## Step 4 — Build the header validator

Create `tools/validate_headers.py`:

```python
#!/usr/bin/env python3
"""Validate YAML front-matter headers against the artifact-header schema.

Uses only the Python standard library — no third-party installs.
"""
import glob
import json
import re
import sys
from datetime import date


SCHEMA_PATH = "tools/artifact-header.schema.json"
VERSION_RE = re.compile(r"^[0-9]+\.[0-9]+\.[0-9]+$")
NIST_RE = re.compile(r"^(GOVERN|MAP|MEASURE|MANAGE)-[0-9]+(\.[0-9]+)?$")


def extract_frontmatter(path):
    with open(path, encoding="utf-8") as fh:
        text = fh.read()
    if not text.startswith("---\n"):
        raise ValueError(f"{path}: missing opening '---' front-matter delimiter")
    rest = text[4:]
    end = rest.find("\n---\n")
    if end == -1:
        raise ValueError(f"{path}: missing closing '---' front-matter delimiter")
    return rest[:end]


def tiny_yaml(block):
    """Stdlib-only mini parser for the subset of YAML this lab uses."""
    out, stack = {}, [(0, out)]
    pending_list_key = None
    for raw in block.splitlines():
        if not raw.strip() or raw.lstrip().startswith("#"):
            continue
        indent = len(raw) - len(raw.lstrip(" "))
        while stack and indent < stack[-1][0]:
            stack.pop()
        line = raw.strip()
        if line.startswith("- "):
            parent_key, parent_container = pending_list_key
            parent_container.setdefault(parent_key, []).append(_scalar(line[2:]))
            continue
        key, _, value = line.partition(":")
        key = key.strip()
        value = value.strip()
        current = stack[-1][1]
        if value == "":
            child = {}
            current[key] = child
            stack.append((indent + 2, child))
            pending_list_key = (key, current)
        elif value.startswith('"') and value.endswith('"'):
            current[key] = value[1:-1]
        else:
            current[key] = _scalar(value)
    return out


def _scalar(v):
    v = v.strip()
    if v.startswith('"') and v.endswith('"'):
        return v[1:-1]
    return v


def validate(path, schema):
    header = tiny_yaml(extract_frontmatter(path))
    errors = []
    for req in schema["required"]:
        if req not in header:
            errors.append(f"missing required field: {req}")
    if "version" in header and not VERSION_RE.match(str(header["version"])):
        errors.append(f"version '{header['version']}' is not semver x.y.z")
    for key in ("approved-on", "next-review"):
        if key in header:
            try:
                date.fromisoformat(str(header[key]))
            except ValueError:
                errors.append(f"{key} '{header[key]}' is not ISO date YYYY-MM-DD")
    if "approved-on" in header and "next-review" in header:
        try:
            if date.fromisoformat(str(header["next-review"])) <= date.fromisoformat(
                str(header["approved-on"])
            ):
                errors.append("next-review must be strictly after approved-on")
        except ValueError:
            pass
    allowed_surfaces = set(
        schema["properties"]["surface"]["items"]["enum"]
    )
    for s in header.get("surface", []) or []:
        if s not in allowed_surfaces:
            errors.append(f"surface '{s}' is not an allowed value")
    for n in header.get("nist-ai-rmf", []) or []:
        if not NIST_RE.match(str(n)):
            errors.append(f"nist-ai-rmf '{n}' does not match expected pattern")
    return errors


def main():
    with open(SCHEMA_PATH, encoding="utf-8") as fh:
        schema = json.load(fh)
    paths = sorted(glob.glob("artifacts/*.md"))
    if not paths:
        print("no artifacts found under artifacts/", file=sys.stderr)
        return 2
    bad = 0
    for path in paths:
        errs = validate(path, schema)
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

**Checkpoint.** `python3 tools/validate_headers.py` exits with code 0 and prints a `PASS` line for each of the three artifacts.

---

## Step 5 — Break a header on purpose and watch validation fail

Edit `artifacts/policy-bundle-hr-assistant.md` and change the `version` field from `0.1.0` to `v0.1`. Re-run the validator:

```bash
python3 tools/validate_headers.py
```

Expected output includes:

```
FAIL artifacts/policy-bundle-hr-assistant.md
  - version 'v0.1' is not semver x.y.z
```

Restore the version to `0.1.0`. Re-run — it should return to all `PASS`.

**Checkpoint.** You have observed the validator catching a regression and have restored the file.

---

## Step 6 — Extend one artifact with a missing crosswalk and re-validate

Open `artifacts/mcp-attestation-workday.md` and *remove* the `nist-ai-rmf` list entirely. Re-run the validator. It should report:

```
FAIL artifacts/mcp-attestation-workday.md
  - missing required field: nist-ai-rmf
```

Reinstate the list. This step demonstrates that the schema enforces the crosswalk discipline chapter 04 asks for — you cannot ship an artifact without pointing it at the framework coordinates that make internal audit tractable.

**Checkpoint.** You have observed a required-field failure and have restored the file to passing.

---

## Final checkpoint

You now have:

1. A reusable `tools/artifact-header.schema.json` you can commit into any downstream module repo.
2. A standard-library-only validator script you can wire into a pre-commit hook or CI step.
3. Three correctly-headered sample artifacts spanning three different `artifact-type` values and three different surfaces.

**What to do with the output.** Commit the `tools/` directory into a shared `governance-standards` repo on your team. Every downstream module (mod-302 identity profiles, mod-303 policy bundles, mod-304 MCP attestations, mod-306 HITL runbooks, mod-308 audit schemas, mod-309 incident playbooks) can depend on this validator so the clause-7.5 header hygiene is never optional.

**Stretch (optional, not evaluated).** Add a CI workflow (GitHub Actions or equivalent) that fails a PR if any `artifacts/*.md` file fails `tools/validate_headers.py`. That is the smallest change that turns artifact-header hygiene from a convention into an enforced control.
