# Lab 01 — Attribution tracing: one receipt, four auditor questions

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-2 action receipt for the running `billing-assist-01` refund example and prove, by extraction scripts, that every attribution question a regulator or incident reviewer can ask is answerable **from the receipt alone** without joining five tables. Build the reflex "one receipt, one artefact, every attribution question." By the end you have four short `jq` or Python extractors — one per auditor question — and a cross-reference map linking each receipt block to the reader (chapter 6) that consumes it.

**Prerequisites.**

- [Chapter 2](../02-action-receipt-schema.md) — the eight-block receipt (`intent`, `action`, `identity`, `scopes`, `resource`, `consent`, `policy_decision`, `tool_output_chain`) and the envelope (`receipt_id`, `emitted_at`, `signature`).
- [Chapter 5](../05-jwt-act-may-act-claim-flow.md) — the claim-to-field mapping; this lab reads the identity and scopes blocks the way the audit plane populates them.
- [Chapter 6](../06-query-interfaces.md) — the three reader shapes and the sample query library; this lab's four questions are drawn from the aggregate and trace-level readers.
- A terminal with `python3` (≥ 3.10) and `jq` (≥ 1.6). Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Exercise-02 asks you to **author** the receipt schema and a signed instance from scratch. That is a design exercise. This lab works the other way: you are handed a receipt three months after the fact and asked to **answer the questions the receipt was designed to answer**. The chapter-2 claim — "one artefact to look at, not a four-join query" — only lands when you have tried to answer the questions on the artefact in your hands.

**Scope note.** No signing substrate is wired. The receipt is a static JSON file; this lab does not re-sign or re-canonicalise. Signature verification is the subject of exercise-02, not this lab. Access controls are not enforced; this lab reads the record locally.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-308-01/{receipt,scripts,answers}
cd ~/lab-308-01
```

Expected: `ls` shows the three subdirectories.

**Checkpoint.** You are in `~/lab-308-01` with the three subdirectories created.

---

## Step 2 — Save the chapter-2 sample receipt

Save the receipt verbatim from [chapter 2](../02-action-receipt-schema.md) — this is the one signed artefact the rest of the lab reads. Create `receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json`:

```json
{
  "receipt_id": "rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E",
  "schema_version": "aicg.action_receipt/2026-12-01",
  "emitted_at": "2026-12-01T10:42:18.112Z",
  "intent": {
    "plan_ref": "plan-sess-7b2c-5",
    "intended_action_class": "refund",
    "natural_language": "Issue a 250 EUR refund to Acme Billing Ltd for ticket ZD-4418, per customer request confirmed in the ticket thread.",
    "risk_class": "tier-2.refund.external_counterparty",
    "predicted_outcome": {
      "account_debit_eur": 250,
      "counterparty": "acme-billing-ltd"
    }
  },
  "action": {
    "tool.name": "banking.payment.transfer",
    "tool.call.id": "toolu_01B4Q2P5HKX7FDJGA2J0V9S1",
    "tool.type": "mcp",
    "mcp.server": "mcp.example.com/banking",
    "input_hash": "sha256:d4e8c0a2e7f8b1e3f2a9b4d2e7e5a1f4c9d2b7e4a0f1c3d5e7a9b1c3d5e7f9b1",
    "output_hash": "sha256:a7f1b3e5d7c9b1a3f5d7e9c1b3a5f7d9e1c3b5a7f9d1e3c5b7a9f1d3e5c7b9a1",
    "effect": {
      "account_debit_eur": 250,
      "counterparty_credited": true,
      "ledger_entry_id": "led-20261201-1942"
    },
    "destructive": true,
    "reversible": true,
    "reversal_path": "banking.payment.reverse (within 7 days)"
  },
  "identity": {
    "agent": {
      "id": "billing-assist-01",
      "version": "2026.12.1",
      "build": "sha256:1a8c3e5b7f9d1e3c5b7a9f1d3e5c7b9a1f3d5e7c9b1a3f5d7e9c1b3a5f7d9e1c",
      "deployment": "prod-us-east-2",
      "instance": "i-04d",
      "operator": "org:revops-team",
      "fleet": "customer-ops",
      "tier": "T2"
    },
    "subject": {
      "sub": "alice@company.com",
      "acr": "urn:agent-id-assurance:workload-attested+dpop",
      "auth_time": "2026-12-01T10:30:04Z"
    },
    "delegation_chain": [
      "agent-fleet.router.r-21c",
      "agent-fleet.billing.i-04d"
    ],
    "cnf": {
      "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
    },
    "token_jti": "0f92a2c4-9ea1-4b7a-b2a1-8c0d9f2e2b3c"
  },
  "scopes": {
    "oauth_scope": ["mcp:banking.payment.transfer"],
    "authorization_details": [
      {
        "type": "mcp_tool_call",
        "server": "mcp.example.com/banking",
        "tool": "payment.transfer",
        "max_amount_eur": 500
      }
    ],
    "may_act_sub_consumed": "agent-fleet.billing.i-04d",
    "scope_check_ref": "pd-7c9d"
  },
  "resource": {
    "id": "counterparty:acme-billing-ltd",
    "class": "external_vendor",
    "owner": "org:billing-ops",
    "data_category": "internal + counterparty-pii",
    "jurisdiction": "EU + NL",
    "record": {
      "ledger": "live-prod",
      "account": "op-main-eur"
    }
  },
  "consent": {
    "receipt_id": "cr-11K9MZ4Q7XJ8B2",
    "consent_type": "delegated_action_consent",
    "consent_capture_ts": "2026-11-18T14:22:33Z",
    "consent_mode": "oauth_consent_with_agent_fingerprint",
    "revocation_surface": "https://consent.company.com/subject/alice/revoke",
    "gdpr_a22_opt_out": false
  },
  "policy_decision": {
    "decision_ref": "pd-7c9d",
    "outcome": "allow_after_approval",
    "engine": "opa",
    "bundle_ref": "bundle-2026.12.1",
    "bundle_hash": "sha256:7e3a2c5e9b1f3a5d7c9e1b3f5a7d9c1e3b5f7a9d1c3e5b7f9a1d3c5e7b9f1a3d",
    "rules_matched": ["tier.T2.refund.>200eur.requires_approval"],
    "approval": {
      "receipt_id": "ar-9c3d",
      "approvers": [
        {
          "sub": "carol@company.com",
          "role": "refund-ops-lead",
          "modality": "desktop-web",
          "decided_at": "2026-12-01T10:41:59.420Z"
        },
        {
          "sub": "dan@company.com",
          "role": "finance-manager",
          "modality": "mobile-push",
          "decided_at": "2026-12-01T10:42:14.108Z"
        }
      ],
      "cross_modal": true,
      "cooldown_s": 17.76,
      "approval_surface_narration_ref": "scope_narration/refund_v3"
    }
  },
  "tool_output_chain": [
    {
      "step": 1,
      "span": "gen_ai.chat",
      "completion_id": "msg_01A3",
      "output_hash": "sha256:9d2c6f8a1e3b5c7d9f1a3b5c7d9e1f3a5c7d9e1f3b5c7d9e1f3a5c7d9e1f3b5c"
    },
    {
      "step": 2,
      "span": "gen_ai.execute_tool",
      "tool.name": "zendesk.ticket.read",
      "tool.call.id": "toolu_01B4P2",
      "output_hash": "sha256:f2a4b6c8d0e2f4a6b8c0d2e4f6a8b0c2d4e6f8a0b2c4d6e8f0a2b4c6d8e0f2a4"
    },
    {
      "step": 3,
      "span": "gen_ai.chat",
      "completion_id": "msg_01A3Z",
      "output_hash": "sha256:3c5e7a9b1d3f5a7c9e1b3d5f7a9c1e3b5d7f9a1c3e5b7d9f1a3c5e7b9d1f3a5c"
    }
  ],
  "session": {
    "sid": "sess-7b2c9a3f1e",
    "parent_sid": "sess-6a1d4e7b",
    "task_id": "task-refund-review-4418",
    "task_turn": 5
  },
  "signature": {
    "alg": "ES256",
    "kid": "pep-signing-2026-11",
    "value": "MEUCIQD-stub-signature-not-verified-in-this-lab-9o"
  }
}
```

Sanity-check:

```bash
jq '{receipt_id, agent: .identity.agent.id, tier: .identity.agent.tier, outcome: .policy_decision.outcome, amount: .action.effect.account_debit_eur}' \
  receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json
```

Expected:

```json
{
  "receipt_id": "rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E",
  "agent": "billing-assist-01",
  "tier": "T2",
  "outcome": "allow_after_approval",
  "amount": 250
}
```

**Checkpoint.** `receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json` is on disk and parses to the expected summary.

---

## Step 3 — Author the four auditor questions

The receipt is designed so that four recurring regulator or incident-responder questions are answerable from this one artefact. Save them as `answers/questions.md`:

```markdown
# Four attribution questions this receipt is designed to answer

- Q1 (**regulator — "who approved what, when, under what rule?"**) —
  "Who approved the 250 EUR refund to Acme Billing on 2026-12-01 at 10:42 UTC,
  under which policy rule, with what cooldown, and across which modalities?"
  Chapter-6 reader shape: **aggregate** for roll-ups + **trace-level** for the walk.
- Q2 (**incident responder — "under whose consent and delegation did this fire?"**) —
  "Under which consent receipt did `billing-assist-01` act on Alice's behalf,
  which `may_act` entry on her token admitted the billing agent to act, and
  what was the full delegation chain from Alice down to the MCP banking call?"
  Chapter-6 reader shape: **trace-level**.
- Q3 (**governance engineer — "which policy bundle version admitted this?"**) —
  "Which exact version and hash of the policy bundle produced the
  `allow_after_approval` outcome? If the bundle is edited tomorrow, can the
  reviewer still reproduce the original decision?"
  Chapter-6 reader shape: **trace-level**, feeding the chapter-4 reproduction-bundle
  policy-replay step.
- Q4 (**privacy counsel — "did this touch GDPR Article 22 opt-out territory,
  and across which jurisdiction?"**) —
  "Is the GDPR Article 22 opt-out flag set on this action, what jurisdiction
  is the resource in, and what data category applies? If the subject later
  revokes consent, which audit field evidences the opt-out status at the
  moment of admission?"
  Chapter-6 reader shape: **aggregate** (q03 in the chapter-6 sample query
  library: `q03_gdpr_a22_optout_exposure`).
```

**Checkpoint.** `answers/questions.md` names four distinct auditor questions and the chapter-6 reader shape each one maps to.

---

## Step 4 — Write the four `jq` extractors

Each question resolves to a small `jq` script. Each extractor pulls **only** from the receipt — no joins, no side-channel lookups. Create `scripts/q1-approval.jq`:

```jq
# Q1 — Who approved what, when, under what rule?
{
  action: .action["tool.name"],
  amount_eur: .action.effect.account_debit_eur,
  emitted_at: .emitted_at,
  rule_matched: .policy_decision.rules_matched[0],
  outcome: .policy_decision.outcome,
  cross_modal: .policy_decision.approval.cross_modal,
  cooldown_s: .policy_decision.approval.cooldown_s,
  approvers: [
    .policy_decision.approval.approvers[]
    | {sub, role, modality, decided_at}
  ]
}
```

Run it:

```bash
jq -f scripts/q1-approval.jq receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json \
  > answers/q1-approval.json
cat answers/q1-approval.json
```

Expected (two approvers, cross-modal, 17.76 s cooldown, one rule matched):

```json
{
  "action": "banking.payment.transfer",
  "amount_eur": 250,
  "emitted_at": "2026-12-01T10:42:18.112Z",
  "rule_matched": "tier.T2.refund.>200eur.requires_approval",
  "outcome": "allow_after_approval",
  "cross_modal": true,
  "cooldown_s": 17.76,
  "approvers": [
    {"sub": "carol@company.com", "role": "refund-ops-lead", "modality": "desktop-web", "decided_at": "2026-12-01T10:41:59.420Z"},
    {"sub": "dan@company.com", "role": "finance-manager", "modality": "mobile-push", "decided_at": "2026-12-01T10:42:14.108Z"}
  ]
}
```

Create `scripts/q2-consent-and-delegation.jq`:

```jq
# Q2 — Under whose consent and delegation chain did this fire?
{
  subject: .identity.subject.sub,
  acr: .identity.subject.acr,
  auth_time: .identity.subject.auth_time,
  consent_receipt_id: .consent.receipt_id,
  consent_capture_ts: .consent.consent_capture_ts,
  consent_mode: .consent.consent_mode,
  revocation_surface: .consent.revocation_surface,
  delegation_chain: .identity.delegation_chain,
  may_act_sub_consumed: .scopes.may_act_sub_consumed,
  token_jti: .identity.token_jti,
  cnf_jkt: .identity.cnf.jkt
}
```

Run it:

```bash
jq -f scripts/q2-consent-and-delegation.jq receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json \
  > answers/q2-consent-and-delegation.json
cat answers/q2-consent-and-delegation.json
```

Expected: Alice as `subject.sub`; the router → billing chain as `delegation_chain`; `may_act_sub_consumed` pinning which entry on Alice's token admitted the billing agent; the DPoP thumbprint and `token_jti` for revocation-list queries after the fact.

Create `scripts/q3-policy-bundle.jq`:

```jq
# Q3 — Which policy bundle version admitted this, and is it reconstructable?
{
  decision_ref: .policy_decision.decision_ref,
  engine: .policy_decision.engine,
  bundle_ref: .policy_decision.bundle_ref,
  bundle_hash: .policy_decision.bundle_hash,
  rules_matched: .policy_decision.rules_matched,
  outcome: .policy_decision.outcome,
  reproducible_from_hash: (
    (.policy_decision.bundle_hash | startswith("sha256:")) and
    ((.policy_decision.bundle_hash | length) == 71)
  )
}
```

Run it:

```bash
jq -f scripts/q3-policy-bundle.jq receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json \
  > answers/q3-policy-bundle.json
cat answers/q3-policy-bundle.json
```

Expected: `bundle_ref: "bundle-2026.12.1"`, a `sha256:`-prefixed 64-hex `bundle_hash`, and `reproducible_from_hash: true`. The chapter-2 claim "The bundle hash is load-bearing" lands here — without the hash, the bundle version is a label that can drift.

Create `scripts/q4-gdpr-jurisdiction.jq`:

```jq
# Q4 — GDPR A22 opt-out status and jurisdiction at moment of admission.
{
  resource_id: .resource.id,
  jurisdiction: .resource.jurisdiction,
  data_category: .resource.data_category,
  gdpr_a22_opt_out_at_admission: .consent.gdpr_a22_opt_out,
  tool_type: .action["tool.type"],
  a22_exposure: (
    if .consent.gdpr_a22_opt_out == true
       and (.action["tool.type"] == "mcp" or .action.destructive == true)
    then "EXPOSURE — automated decision against a subject with A22 opt-out"
    else "none"
    end
  )
}
```

Run it:

```bash
jq -f scripts/q4-gdpr-jurisdiction.jq receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json \
  > answers/q4-gdpr-jurisdiction.json
cat answers/q4-gdpr-jurisdiction.json
```

Expected: `jurisdiction: "EU + NL"`, `gdpr_a22_opt_out_at_admission: false`, `a22_exposure: "none"`. If the receipt had carried `gdpr_a22_opt_out: true` with a destructive MCP tool call the extractor would surface the exposure — an immediate policy failure per chapter 2's description of the `gdpr_a22_opt_out` field.

**Checkpoint.** All four `answers/qN-*.json` files exist and contain the expected shapes. Each was answered **from the receipt alone** — no HTTP header, no sidecar lookup, no database join. The chapter-2 claim "one artefact to look at, not a four-join query" is now a property you have observed.

---

## Step 5 — Trace every back-reference out of the receipt

The receipt is not the whole audit plane; it is the **anchor**. Chapter 4's reproduction bundle assembles additional artefacts from the receipt's back-references. Walk every back-reference and note which chapter / module owns the referenced artefact. Create `scripts/back-references.py`:

```python
#!/usr/bin/env python3
"""Enumerate every back-reference on the receipt and name its owner.

Reads a receipt on stdin; writes a markdown table on stdout."""
import json
import sys


REFS = [
    # (dotted-path, kind, owner-chapter-or-module, used-by-bundle-chapter)
    ("intent.plan_ref",
     "agent-turn plan artefact",
     "chapter 1 (gen_ai agent.turn span)",
     "chapter 4 (bundle: system prompt / plan)"),
    ("action.input_hash",
     "tool-input content-store entry",
     "chapter 3 (content store, sha256-addressed)",
     "chapter 4 (bundle: tool_output_chain content)"),
    ("action.output_hash",
     "tool-output content-store entry",
     "chapter 3 (content store, sha256-addressed)",
     "chapter 4 (bundle: tool_output_chain content)"),
    ("identity.agent.build",
     "agent build + SBOM",
     "mod-305 ch 2 agent registry",
     "chapter 4 (bundle: agent_build + SBOM)"),
    ("identity.token_jti",
     "token revocation list",
     "mod-302 (AS revocation)",
     "chapter 5 (audit plane records revocation separately)"),
    ("scopes.may_act_sub_consumed",
     "AS token-exchange record",
     "chapter 5 (AS as audit emitter)",
     "chapter 5 (audit trail; NOT derivable from downstream token alone)"),
    ("scopes.scope_check_ref",
     "policy-decision span",
     "chapter 1 (policy.decision span) + chapter 3 (store)",
     "chapter 4 (bundle: policy decision + input hash)"),
    ("consent.receipt_id",
     "consent receipt",
     "mod-306 ch 2 consent-capture",
     "chapter 4 (bundle: consent_receipt)"),
    ("policy_decision.decision_ref",
     "policy-decision span",
     "chapter 1 (policy.decision span)",
     "chapter 4 (bundle: trace_spans)"),
    ("policy_decision.bundle_ref",
     "policy-bundle version label",
     "mod-303 (policy bundle store)",
     "chapter 4 (bundle: policy_bundle)"),
    ("policy_decision.bundle_hash",
     "policy-bundle content hash",
     "mod-303 (content-addressed policy store)",
     "chapter 4 (bundle: policy_bundle, pinned by hash)"),
    ("policy_decision.approval.receipt_id",
     "approval receipt",
     "mod-306 ch 4 approval gates",
     "chapter 4 (bundle: approval_receipt)"),
    ("policy_decision.approval.approval_surface_narration_ref",
     "scope-narration template",
     "mod-306 ch 4 scope narration",
     "chapter 4 (bundle: approval_receipt narration)"),
    ("tool_output_chain[*].output_hash",
     "content-store entries",
     "chapter 3 (content store, sha256-addressed)",
     "chapter 4 (bundle: tool_output_chain content)"),
    ("session.sid",
     "session span tree (root)",
     "chapter 1 (agent.session span) + chapter 3 (span store)",
     "chapter 4 (bundle: trace_spans)"),
    ("session.parent_sid",
     "parent session (if a sub-agent)",
     "chapter 1 (agent.session span)",
     "chapter 4 (bundle: trace_spans — parent)"),
    ("signature.kid",
     "PEP signing key reference",
     "chapter 2 (PEP as signer) + chapter 3 (HSM/KMS)",
     "chapter 4 (bundle: manifest signature verification)"),
]


def main():
    _ = json.load(sys.stdin)  # parsed to confirm the receipt is valid JSON
    print("| Back-reference field | Points at | Owned by | Bundle artefact (ch 4) |")
    print("|---|---|---|---|")
    for path, kind, owner, bundle in REFS:
        print(f"| `{path}` | {kind} | {owner} | {bundle} |")


if __name__ == "__main__":
    main()
```

Make it executable and run it:

```bash
chmod +x scripts/back-references.py
./scripts/back-references.py < receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json \
  > answers/back-references.md
head -20 answers/back-references.md
```

Expected: a markdown table listing every back-reference on the receipt alongside the chapter or module that owns the referenced artefact and which chapter-4 bundle artefact consumes it.

Two auditor observations the table surfaces:

- The receipt is a **hub**. Every one of the chapter-4 reproduction bundle's ten artefacts is addressable from one of these back-references.
- **`may_act_sub_consumed`** is the exception to "every claim the receipt needs must be in the token." It is **not** derivable from the downstream (billing) token alone — it names which entry on the user's token was consumed, a fact only the AS witnesses. The reference threads the AS exchange record ([chapter 5](../05-jwt-act-may-act-claim-flow.md)). This is the chapter-5 observation "the AS is an audit emitter" encoded in the extractor.

**Checkpoint.** `answers/back-references.md` enumerates every back-reference on the receipt, names the owner of each referenced artefact, and names the chapter-4 bundle artefact that consumes it.

---

## Step 6 — Catch what the receipt alone cannot answer

The receipt is one artefact. Some attribution questions still require **other** records. Chapter 4 lists ten bundle artefacts; the receipt is one of them. Write `answers/not-from-receipt-alone.md` — list three questions the receipt **cannot** answer on its own, and name the companion artefact:

```markdown
# Questions the receipt alone cannot answer

- **"Is the receipt as-emitted or has it been edited?"**
  The receipt's `signature.value` would catch field edits — but the signature
  is over the receipt. A reviewer must also pull the **hash-chain segment
  and the witness** ([chapter 3](../03-immutable-audit-logs.md)) to prove
  the receipt was present and in order at the witnessed time; a signed
  record that has been deleted is still signed in its stolen copy.
- **"Was the model response what led to this plan?"**
  The receipt pins `tool_output_chain` step hashes. The verbatim completion
  content lives on **`gen_ai.*.message` events** on the completion span
  ([chapter 1](../01-opentelemetry-genai-semantic-conventions.md)) at the
  content-recording level the tier mandates. Tier-2 is hash-only by default,
  so the model response is reachable **only via the content store** keyed by
  the receipt's hashes — and only within the content store's retention
  window.
- **"Which `may_act` entry on Alice's token admitted the billing agent?"**
  `scopes.may_act_sub_consumed` **names** the entry — but the AS's
  `aicg.token.exchange` record is where the match was made. Chapter 5
  "`may_act` consumption and its audit trail" is the direct dependency:
  without the AS record, `may_act_sub_consumed` is a claim with no
  referent.
```

**Checkpoint.** `answers/not-from-receipt-alone.md` names three questions the receipt alone cannot answer and the chapter / module that holds the missing artefact.

---

## Final checkpoint

You now have:

1. **The chapter-2 sample receipt** on disk (`receipt/rec-01HAZC5N7QKR8X2M3Y4Z6B7D8E.json`).
2. **Four `jq` extractors** — one per recurring auditor question — producing structured answers from the receipt alone (`scripts/q1..q4.jq` + `answers/qN-*.json`).
3. **A back-reference crosswalk** naming every outbound pointer on the receipt, its owner, and the chapter-4 bundle artefact that consumes it (`scripts/back-references.py` + `answers/back-references.md`).
4. **A boundary note** listing the three attribution questions the receipt alone cannot answer and the companion record needed in each case (`answers/not-from-receipt-alone.md`).

**What to do with the output.** Keep `~/lab-308-01/` as a reference when authoring exercise-02 (the receipt schema) and exercise-04 (the reproduction bundle). The four questions are the specification the schema must satisfy; the back-reference crosswalk is the specification the bundle assembler walks. This lab is the **consumer's** view of the receipt; the exercises are the **producer's** view.

**Stretch (optional, not evaluated).**

- Author a **fifth question** from chapter 6's sample query library — pick `q07_fence_excursions_by_agent` (which requires a **cohort** of receipts, not one). Note in writing why this question is **aggregate-scope** and not answerable from one receipt, and sketch the ClickHouse-shaped query from chapter 6 you would run against the warm-store projection instead. The boundary — "one receipt answers trace-level questions; a cohort answers aggregate questions" — is chapter 6's three-reader principle encoded in your query plan.
- Add a **sixth extractor** that checks the chapter-2 anti-pattern "the agent signs the receipt": assert that `signature.kid` references a PEP key, not an agent-fleet key. In the receipt here, `signature.kid == "pep-signing-2026-11"`; the extractor should fail (and explain why) on any `kid` matching `^agent-fleet\.`. The muscle memory is "the agent is the subject of audit, not the producer of audit."
- Produce a **tampered receipt** (`receipt/rec-tampered.json`) with the approver `role` changed from `"refund-ops-lead"` to `"refund-ops-trainee"`. Rerun the four extractors. Observe that Q1's output changes (the role field is reflected), **but the receipt still answers the question coherently** — the tamper is caught only by the signature verification from [chapter 2](../02-action-receipt-schema.md), not by any of the extractors here. This is why the `signature` block is load-bearing — the four extractors read **content**; integrity is a **separate check** downstream.
