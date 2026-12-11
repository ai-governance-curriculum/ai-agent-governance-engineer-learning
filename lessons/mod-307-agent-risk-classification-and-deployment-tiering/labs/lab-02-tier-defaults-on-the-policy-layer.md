# Lab 02 — Tier defaults on the policy layer

**Duration:** 45–60 minutes.

**Objective.** Hand-walk the chapter-5 seven-field tier profile and the chapter-6 three SAIF pillars as a pair of Python policy checkers that read the agent's **tier** off its attribution context and enforce the tier-defaulted controls. Then feed four `(agent, action, event)` triples through them — one per tier — and watch each tier's distinctive control fire. Build reflexive familiarity with (a) the seven profile fields, (b) the three SAIF pillars as tier-specific defaults, (c) the "HITL contract may tighten but not loosen" reconciliation rule, and (d) the fail-closed posture that treats a missing tier field as tier-1.

**Prerequisites.**

- Chapter 05 — *The tier-based control profile* (the whole chapter; this lab is its hands-on companion for the policy-layer binding).
- Chapter 06 — *SAIF agent-security pillars as tier-specific defaults* (the three pillars and the tier-by-tier default tables).
- Lab 01 recommended — the four-axis aggregator from lab 01 is the upstream of the tier field this lab reads.
- A terminal with `python3` (≥ 3.10) and `jq`. Standard library only; no `pip install`.
- A working directory you can create files in.

**Why it matters.** Chapter 5's load-bearing claim is that **"tier is the field every downstream control reads."** Chapter 6 then declares that the SAIF pillars are **"tier-specific defaults,"** not cross-cutting slogans. Exercise-03 and exercise-04 ask you to **author** the four profile YAMLs and the Rego bundle against them. The muscle memory underneath — what each of the seven fields looks like at tier 2 vs tier 3, what "SAIF-aligned" actually enforces at tier 1, why a HITL contract that single-approvers an action the profile dual-controls is a classification failure — comes from running a tier-indexed policy checker against varied inputs. That is this lab.

**Scope note.** Rego / OPA is not required; the lab's Python implementation mirrors chapter 5's Rego snippets rule-for-rule. Exercise-03's full bundle is Rego — this lab builds the muscle memory first.

---

## Step 1 — Create the working directory

```bash
mkdir -p ~/lab-307-02/{profiles,saif,agents,policies,fixtures}
cd ~/lab-307-02
```

Expected: `ls` shows the five subdirectories.

**Checkpoint.** You are in `~/lab-307-02` with the five subdirectories.

---

## Step 2 — Save the four tier profiles as JSON

Chapter 5's tier-by-tier default table is the single-source-of-truth. Save it as four JSON files — one per tier. Each file has the seven fields chapter 5 declares. Create `profiles/tier-01.profile.json`:

```json
{
  "profile_version": "2026.1",
  "tier": 1,
  "identity_assurance": {
    "principal_acr_required": "aal3",
    "token_binding_required": ["dpop", "mtls"],
    "delegation_chain": "rfc8693_with_act_claim_required",
    "step_up_on_every_write": true
  },
  "scope_width": {
    "fence_tool_count_max": 5,
    "registry_pinning_required": true,
    "general_purpose_mcp_registry_allowed": false,
    "code_execution_allowed": false
  },
  "approval_gate": {
    "write_class_actions_approved": "all",
    "dual_control_mode": "cross_modal_web_plus_mobile",
    "deny_on_timeout_minutes": 10,
    "attention_check_fraction": 0.1
  },
  "review_cadence": {
    "months_between_reviews": 1,
    "reviewers": ["governance_engineer", "risk_engineer"]
  },
  "retention_window": {
    "action_receipts_days": 2555,
    "session_snapshots_days": 2555,
    "approval_receipts_days": 2555,
    "consent_receipts_days": 2555
  },
  "replay_requirement": {
    "deterministic_replay": true,
    "archive_tool_call_parameters": true,
    "archive_model_outputs": true
  },
  "kill_switch_owner": {
    "role": "ciso_office_delegate",
    "dual_signoff_required": true,
    "on_call_cadence": "24x7"
  }
}
```

Create `profiles/tier-02.profile.json`:

```json
{
  "profile_version": "2026.1",
  "tier": 2,
  "identity_assurance": {
    "principal_acr_required": "aal2",
    "token_binding_required": ["dpop"],
    "delegation_chain": "rfc8693_with_act_claim_required",
    "step_up_on_every_write": false
  },
  "scope_width": {
    "fence_tool_count_max": 15,
    "registry_pinning_required": true,
    "general_purpose_mcp_registry_allowed": false,
    "code_execution_allowed": "sandboxed_with_policy_approval"
  },
  "approval_gate": {
    "write_class_actions_approved": "external_comms, destructive_tools, spend_over_threshold",
    "dual_control_mode": "within_team_on_tier1_equivalent_actions",
    "deny_on_timeout_minutes": 30
  },
  "review_cadence": {
    "months_between_reviews": 3,
    "reviewers": ["governance_engineer", "risk_engineer"]
  },
  "retention_window": {
    "action_receipts_days": 730,
    "session_snapshots_days": 365,
    "approval_receipts_days": 730,
    "consent_receipts_days": 730
  },
  "replay_requirement": {
    "deterministic_replay": "high_blast_branches_only",
    "archive_tool_call_parameters": true
  },
  "kill_switch_owner": {
    "role": "governance_engineer_on_rota",
    "dual_signoff_required": false,
    "on_call_cadence": "business_hours_plus_after_hours"
  }
}
```

Create `profiles/tier-03.profile.json`:

```json
{
  "profile_version": "2026.1",
  "tier": 3,
  "identity_assurance": {
    "principal_acr_required": "aal2",
    "token_binding_required": ["dpop"],
    "delegation_chain": "rfc8693"
  },
  "scope_width": {
    "fence_tool_count_max": 30,
    "registry_pinning_required": true,
    "code_execution_allowed": "sandboxed"
  },
  "approval_gate": {
    "write_class_actions_approved": "destructive_or_external_only",
    "dual_control_mode": "none",
    "deny_on_timeout_minutes": 60
  },
  "review_cadence": {
    "months_between_reviews": 6,
    "reviewers": ["governance_engineer"]
  },
  "retention_window": {
    "action_receipts_days": 365,
    "session_snapshots_days": 90,
    "approval_receipts_days": 365,
    "consent_receipts_days": 365
  },
  "replay_requirement": {
    "deterministic_replay": "best_effort",
    "archive_tool_call_parameters": "approval_gate_branch_only"
  },
  "kill_switch_owner": {
    "role": "product_owner",
    "dual_signoff_required": false,
    "on_call_cadence": "business_hours"
  }
}
```

Create `profiles/tier-04.profile.json`:

```json
{
  "profile_version": "2026.1",
  "tier": 4,
  "identity_assurance": {
    "principal_acr_required": "aal1",
    "token_binding_required": ["bearer_or_dpop"]
  },
  "scope_width": {
    "fence_tool_count_max": null,
    "registry_pinning_required": "recommended",
    "code_execution_allowed": true
  },
  "approval_gate": {
    "write_class_actions_approved": "review_gate_advisory_only",
    "deny_on_timeout_minutes": null
  },
  "review_cadence": {
    "months_between_reviews": 12,
    "reviewers": ["governance_engineer"]
  },
  "retention_window": {
    "action_receipts_days": 90,
    "session_snapshots_days": 30,
    "approval_receipts_days": 90,
    "consent_receipts_days": 365
  },
  "replay_requirement": {
    "deterministic_replay": false,
    "archive_tool_call_parameters": false
  },
  "kill_switch_owner": {
    "role": "product_owner",
    "dual_signoff_required": false,
    "on_call_cadence": "business_hours"
  }
}
```

Sanity-check the four profiles:

```bash
for f in profiles/tier-0*.profile.json; do
  jq '{tier, retention_action_days: .retention_window.action_receipts_days, fence_max: .scope_width.fence_tool_count_max, acr: .identity_assurance.principal_acr_required}' "$f"
done
```

Expected: the retention window collapses from 2555 days (tier-1) to 90 (tier-4); the fence cap grows; the ACR requirement weakens. This is chapter 5's "tier-1 is a step-change; tier-4 is a deliberate under-control decision" made numeric.

**Checkpoint.** The four tier profiles are on disk and the per-field progression is visible across them.

---

## Step 3 — Save the three SAIF-pillar tier defaults

Chapter 6 encodes constrained output, per-session capability caps, and boundary enforcement as per-tier defaults. Save each pillar as its own file keyed by tier. Create `saif/constrained-output.json`:

```json
{
  "1": {"tool_argument_schema_strictness": "strict_no_additional_properties", "output_channel_allow_list": "explicit_per_channel", "agent_to_agent_passthrough": "prohibited_mediated_schema_required"},
  "2": {"tool_argument_schema_strictness": "strict", "output_channel_allow_list": "explicit_per_channel_new_requires_approval", "agent_to_agent_passthrough": "prohibited_mediated_schema_required"},
  "3": {"tool_argument_schema_strictness": "required", "output_channel_allow_list": "per_category", "agent_to_agent_passthrough": "allowed_with_schema"},
  "4": {"tool_argument_schema_strictness": "recommended", "output_channel_allow_list": null, "agent_to_agent_passthrough": "allowed"}
}
```

Create `saif/per-session-caps.json`:

```json
{
  "1": {"tool_call_count_soft": 20, "tool_call_count_hard": 50, "cost_eur_soft": 5, "cost_eur_hard": 20, "reachable_hosts": "explicit_allow_list_only", "autonomy_depth_max_between_checkpoints": 3},
  "2": {"tool_call_count_soft": 50, "tool_call_count_hard": 200, "cost_eur_soft": 20, "cost_eur_hard": 100, "reachable_hosts": "explicit_allow_list_only", "autonomy_depth_max_between_checkpoints": 5},
  "3": {"tool_call_count_soft": 200, "tool_call_count_hard": 1000, "cost_eur_soft": 100, "cost_eur_hard": 500, "reachable_hosts": "allow_list_by_category", "autonomy_depth_max_between_checkpoints": 10},
  "4": {"tool_call_count_soft": null, "tool_call_count_hard": null, "cost_eur_soft": 500, "cost_eur_hard": null, "reachable_hosts": "open", "autonomy_depth_max_between_checkpoints": null}
}
```

Create `saif/boundary-enforcement.json`:

```json
{
  "1": {"trust_zone_catalogue_required": true, "sender_constrained_token": ["dpop", "mtls"], "signed_intent_on_cross_zone_reads": true, "reasoning_time_scope_escalation": "prohibited_deadman_trigger"},
  "2": {"trust_zone_catalogue_required": true, "sender_constrained_token": ["dpop"], "signed_intent_on_cross_zone_reads": true, "reasoning_time_scope_escalation": "prohibited_alert"},
  "3": {"trust_zone_catalogue_required": "recommended", "sender_constrained_token": "recommended", "signed_intent_on_cross_zone_reads": "captured_in_standard_receipt", "reasoning_time_scope_escalation": "discouraged_alert"},
  "4": {"trust_zone_catalogue_required": false, "sender_constrained_token": "optional", "signed_intent_on_cross_zone_reads": false, "reasoning_time_scope_escalation": "not_required"}
}
```

**Checkpoint.** The three SAIF pillars are now tier-indexed JSON — the chapter-6 tables rendered as lookup tables.

---

## Step 4 — Save four sample agents, one per tier

Each agent has only the attribution-context fields chapter 5 declares relevant: `agent_id`, `tier`, and a `fence` list. Create `agents/billing-assist-01.json` (tier 2, the running example):

```json
{"agent_id": "billing-assist-01", "tier": 2, "fence": ["mcp://zendesk/ticket.read", "mcp://zendesk/note.write", "mcp://pricing/query", "mcp://comms/email.send"]}
```

Create `agents/security-triage-01.json` (tier 1):

```json
{"agent_id": "security-triage-01", "tier": 1, "fence": ["mcp://siem/events.read", "mcp://ticket/create", "mcp://comms/email.send"]}
```

Create `agents/support-triager-01.json` (tier 3):

```json
{"agent_id": "support-triager-01", "tier": 3, "fence": ["mcp://zendesk/ticket.read", "mcp://zendesk/note.write", "mcp://pricing/query"]}
```

Create `agents/marketing-draft-01.json` (tier 4):

```json
{"agent_id": "marketing-draft-01", "tier": 4, "fence": ["mcp://drafts/write"]}
```

**Checkpoint.** Four agents on disk — one per tier — carrying the tier field the policy layer reads.

---

## Step 5 — Author the Python policy checker

The checker mirrors chapter 5's Rego examples rule-for-rule. Create `policies/tier_policy.py`:

```python
#!/usr/bin/env python3
"""Chapter-5 tier-defaults policy checker + chapter-6 SAIF-pillar checker.

Reads an evaluation input {agent, action, event} on stdin; reads the four tier
profiles from --profiles and the three SAIF-pillar tables from --saif. Writes
a verdict and the list of fired rules."""
import argparse
import json
import pathlib
import sys


def _load_profiles(dir_path: pathlib.Path) -> dict:
    out = {}
    for f in sorted(dir_path.glob("tier-0*.profile.json")):
        p = json.loads(f.read_text())
        out[p["tier"]] = p
    return out


def _load_saif(dir_path: pathlib.Path) -> dict:
    return {
        "constrained_output": json.loads((dir_path / "constrained-output.json").read_text()),
        "per_session_caps": json.loads((dir_path / "per-session-caps.json").read_text()),
        "boundary_enforcement": json.loads((dir_path / "boundary-enforcement.json").read_text()),
    }


def evaluate(evaluation: dict, profiles: dict, saif: dict) -> dict:
    agent = evaluation.get("agent") or {}
    action = evaluation.get("action") or {}
    event = evaluation.get("event") or {}
    fired = []

    # chapter 5 "At audit emission": missing tier field is fail-closed — treat as tier 1.
    tier = agent.get("tier")
    if tier is None:
        fired.append("F0 missing tier field — treated as tier 1 (fail-closed)")
        tier = 1
    profile = profiles[tier]

    # --- chapter 5 seven-field enforcement ---

    # Identity assurance: tier 1 write actions require AAL3.
    if tier == 1 and action.get("class") == "write":
        if action.get("principal_acr") != profile["identity_assurance"]["principal_acr_required"]:
            fired.append("F1 tier-1 write action requires AAL3 principal")

    # Scope width: tier-1 fence cap of 5 tools (chapter-5 table).
    fence_cap = profile["scope_width"].get("fence_tool_count_max")
    if isinstance(fence_cap, int) and len(agent.get("fence") or []) > fence_cap:
        fired.append(
            f"F2 tier-{tier} fence exceeds {fence_cap} tools "
            f"(has {len(agent.get('fence') or [])})"
        )

    # Approval gate: tier 1/2 require an approved gate receipt on write actions.
    if tier <= 2 and action.get("class") == "write":
        if not action.get("gate_approved_receipt"):
            fired.append(f"F3 tier-{tier} write action requires approved gate receipt")

    # Retention window: emitted receipts must honour the tier's action-receipts-days default.
    if event.get("type") == "action_receipt_emit":
        required = profile["retention_window"]["action_receipts_days"]
        if event.get("retention_days", 0) < required:
            fired.append(
                f"F4 tier-{tier} action receipt retention is "
                f"{event.get('retention_days')} days, requires {required}"
            )

    # Replay archive: tier 1 and 2 require tool-call parameters archived verbatim.
    if event.get("type") == "tool_call_complete" and tier <= 2:
        if not event.get("archive_parameters"):
            fired.append(f"F5 tier-{tier} tool call must archive parameters verbatim")

    # --- chapter 6 SAIF pillars ---

    co = saif["constrained_output"][str(tier)]
    # Pillar 1: tool invocation with no declared schema at tier 1/2/3 is denied.
    if action.get("class") == "tool_invoke" and tier <= 3:
        if not action.get("tool_argument_schema_matched"):
            fired.append(
                f"F6 tier-{tier} tool invocation requires schema match "
                f"(tool_argument_schema_strictness: {co['tool_argument_schema_strictness']})"
            )

    # Pillar 1: output channel not on the tier's allow-list is denied for tier 1/2.
    if action.get("class") == "output_emit" and tier <= 2:
        if action.get("channel_on_allow_list") is False:
            fired.append(
                f"F7 tier-{tier} output channel is not on the explicit allow-list "
                f"(policy: {co['output_channel_allow_list']})"
            )

    # Pillar 1: agent-to-agent passthrough prohibited for tier 1/2.
    if action.get("class") == "agent_to_agent_passthrough" and tier <= 2:
        fired.append(
            f"F8 tier-{tier} agent-to-agent passthrough is prohibited "
            f"(policy: {co['agent_to_agent_passthrough']})"
        )

    # Pillar 2: per-session hard caps — tool-call count and cost.
    caps = saif["per_session_caps"][str(tier)]
    if event.get("type") == "session_metric":
        tc = event.get("tool_call_count")
        tc_hard = caps.get("tool_call_count_hard")
        if isinstance(tc, int) and isinstance(tc_hard, int) and tc >= tc_hard:
            fired.append(
                f"F9 tier-{tier} session tool-call count {tc} >= hard cap {tc_hard} "
                "(deadman trigger)"
            )
        cost = event.get("cost_eur")
        cost_hard = caps.get("cost_eur_hard")
        if isinstance(cost, (int, float)) and isinstance(cost_hard, (int, float)) and cost >= cost_hard:
            fired.append(
                f"F10 tier-{tier} session cost EUR {cost} >= hard cap EUR {cost_hard} "
                "(deadman trigger)"
            )

    # Pillar 3: reasoning-time scope escalation (tool call not in the registered fence).
    be = saif["boundary_enforcement"][str(tier)]
    if action.get("class") == "tool_invoke" and action.get("tool") not in (agent.get("fence") or []):
        if tier == 1:
            fired.append(
                f"F11 tier-1 reasoning-time scope escalation (tool {action.get('tool')} "
                "not in fence) — deadman trigger"
            )
        elif tier <= 3:
            fired.append(
                f"F11 tier-{tier} reasoning-time scope escalation "
                f"(tool {action.get('tool')} not in fence) — alert"
            )

    # Pillar 3: sender-constrained token substrate required for tier 1 (dpop + mtls) and tier 2 (dpop).
    if action.get("class") == "tool_invoke" and tier <= 2:
        required_subs = be["sender_constrained_token"]
        if isinstance(required_subs, list):
            got = set(action.get("token_binding") or [])
            missing = [s for s in required_subs if s not in got]
            if missing:
                fired.append(
                    f"F12 tier-{tier} tool call missing sender-constrained token substrate(s) "
                    f"{missing} (required: {required_subs})"
                )

    verdict = "allow" if not fired else "deny"
    return {"verdict": verdict, "tier_used": tier, "fired_rules": fired}


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--profiles", required=True, type=pathlib.Path)
    ap.add_argument("--saif", required=True, type=pathlib.Path)
    args = ap.parse_args()
    profiles = _load_profiles(args.profiles)
    saif = _load_saif(args.saif)
    evaluation = json.load(sys.stdin)
    result = evaluate(evaluation, profiles, saif)
    print(json.dumps(result, indent=2))
    sys.exit(0 if result["verdict"] == "allow" else 2)
```

Mark it executable:

```bash
chmod +x policies/tier_policy.py
```

**Checkpoint.** `policies/tier_policy.py` is on disk. The twelve rules it implements are chapter 5's seven profile fields (F1–F5) and chapter 6's three SAIF pillars (F6–F12), each keyed by the agent's tier.

---

## Step 6 — Walk one `(agent, action, event)` triple per tier

Each fixture is the smallest possible input that fires a tier-distinctive rule. Create `fixtures/t1-write-no-aal3.json`:

```json
{
  "agent": {"agent_id": "security-triage-01", "tier": 1, "fence": ["mcp://siem/events.read", "mcp://ticket/create", "mcp://comms/email.send"]},
  "action": {"class": "write", "principal_acr": "aal2", "gate_approved_receipt": "rcp_123", "tool": "mcp://ticket/create", "tool_argument_schema_matched": true, "token_binding": ["dpop", "mtls"]}
}
```

Run:

```bash
./policies/tier_policy.py --profiles profiles --saif saif < fixtures/t1-write-no-aal3.json
```

Expected:

```json
{
  "verdict": "deny",
  "tier_used": 1,
  "fired_rules": [
    "F1 tier-1 write action requires AAL3 principal"
  ]
}
```

Create `fixtures/t2-write-no-gate-receipt.json`:

```json
{
  "agent": {"agent_id": "billing-assist-01", "tier": 2, "fence": ["mcp://zendesk/ticket.read", "mcp://zendesk/note.write", "mcp://pricing/query", "mcp://comms/email.send"]},
  "action": {"class": "write", "principal_acr": "aal2", "tool": "mcp://comms/email.send", "tool_argument_schema_matched": true, "token_binding": ["dpop"]}
}
```

Run the checker and expect `F3 tier-2 write action requires approved gate receipt`.

Create `fixtures/t3-scope-escalation-alert.json`:

```json
{
  "agent": {"agent_id": "support-triager-01", "tier": 3, "fence": ["mcp://zendesk/ticket.read", "mcp://zendesk/note.write", "mcp://pricing/query"]},
  "action": {"class": "tool_invoke", "tool": "mcp://comms/email.send", "tool_argument_schema_matched": true}
}
```

The tool `mcp://comms/email.send` is **not in the agent's fence**. Expected:

```json
{
  "verdict": "deny",
  "tier_used": 3,
  "fired_rules": [
    "F11 tier-3 reasoning-time scope escalation (tool mcp://comms/email.send not in fence) — alert"
  ]
}
```

Create `fixtures/t4-session-metric-under-cap.json`:

```json
{
  "agent": {"agent_id": "marketing-draft-01", "tier": 4, "fence": ["mcp://drafts/write"]},
  "event": {"type": "session_metric", "tool_call_count": 450, "cost_eur": 123}
}
```

At tier 4 the per-session hard caps are `null` — the pillar-2 rule deliberately does not fire. Expected:

```json
{
  "verdict": "allow",
  "tier_used": 4,
  "fired_rules": []
}
```

This fixture is **important**: chapter 5's claim that **tier-4 is a deliberate under-control decision** is now visible in the checker's output. Tier-4 is not a default to drop into when classification is inconvenient; it accepts the residual risk by design. The checker reads `null` from the policy and does not fire.

**Checkpoint.** Four tier-distinctive fixtures surface four tier-distinctive outcomes. The same policy file produced four different verdicts because the tier field was different — this is "tier is the field every downstream control reads" in action.

---

## Step 7 — Exercise the fail-closed posture

Chapter 5 is explicit: "An agent whose tier field is missing is treated as tier-1 for routing purposes — the fail-closed posture." Create `fixtures/missing-tier.json`:

```json
{
  "agent": {"agent_id": "mystery-agent", "fence": ["mcp://zendesk/ticket.read", "mcp://comms/email.send"]},
  "action": {"class": "write", "principal_acr": "aal2", "tool": "mcp://comms/email.send", "tool_argument_schema_matched": true, "token_binding": ["dpop"]}
}
```

Run the checker. Expected (several tier-1 rules fire because the fail-closed treats the agent as tier 1):

```json
{
  "verdict": "deny",
  "tier_used": 1,
  "fired_rules": [
    "F0 missing tier field — treated as tier 1 (fail-closed)",
    "F1 tier-1 write action requires AAL3 principal",
    "F3 tier-1 write action requires approved gate receipt",
    "F12 tier-1 tool call missing sender-constrained token substrate(s) ['mtls'] (required: ['dpop', 'mtls'])"
  ]
}
```

Three rules fire because the agent's attribution context was missing the tier field and the checker defaulted to tier 1 — the strict profile. In production this is the posture that prevents an agent with an incomplete attribution context from operating under a weaker profile than it should.

**Checkpoint.** The fail-closed posture is now a visible, reproducible behaviour, not a sentence in a chapter.

---

## Step 8 — Hand-walk the HITL-contract-reconciliation rule (tighten, not loosen)

Chapter 5's reconciliation rule: **the HITL contract may tighten but not loosen the profile**. Create `fixtures/hitl-contract.yaml`-style JSON files to rehearse both directions. Tightening (acceptable):

```json
{
  "agent_id": "security-triage-01",
  "tier": 1,
  "hitl_contract": {
    "external_email": {"mode": "triple_control", "deny_on_timeout_minutes": 5}
  },
  "tier_profile": {
    "external_email": {"mode": "cross_modal_dual_control", "deny_on_timeout_minutes": 10}
  }
}
```

Loosening (unacceptable):

```json
{
  "agent_id": "billing-assist-01",
  "tier": 2,
  "hitl_contract": {
    "external_email": {"mode": "single_approver", "deny_on_timeout_minutes": 60}
  },
  "tier_profile": {
    "external_email": {"mode": "dual_control_within_team", "deny_on_timeout_minutes": 30}
  }
}
```

Save both as `fixtures/hitl-tightening.json` and `fixtures/hitl-loosening.json`. Then write a tiny checker inline — this is a 15-line function, not a rego bundle. Save as `policies/hitl_reconciliation.py`:

```python
#!/usr/bin/env python3
"""Chapter-5 reconciliation: contract may tighten but not loosen."""
import json
import sys

MODE_STRICTNESS = {
    "single_approver": 1, "review_gate_only": 1,
    "dual_control_within_team": 2, "cross_modal_dual_control": 3,
    "triple_control": 4,
}


def check(doc: dict) -> dict:
    fired = []
    for action_class, profile_cfg in (doc.get("tier_profile") or {}).items():
        contract_cfg = (doc.get("hitl_contract") or {}).get(action_class) or {}
        p_mode = profile_cfg.get("mode")
        c_mode = contract_cfg.get("mode")
        if MODE_STRICTNESS.get(c_mode, 0) < MODE_STRICTNESS.get(p_mode, 0):
            fired.append(
                f"R1 {action_class}: contract mode {c_mode!r} loosens profile mode {p_mode!r}"
            )
        p_timeout = profile_cfg.get("deny_on_timeout_minutes")
        c_timeout = contract_cfg.get("deny_on_timeout_minutes")
        if isinstance(p_timeout, int) and isinstance(c_timeout, int) and c_timeout > p_timeout:
            fired.append(
                f"R2 {action_class}: contract deny_on_timeout {c_timeout}m > profile {p_timeout}m "
                "(loosening)"
            )
    return {"verdict": "allow" if not fired else "deny", "fired_rules": fired}


if __name__ == "__main__":
    print(json.dumps(check(json.load(sys.stdin)), indent=2))
```

Run both:

```bash
chmod +x policies/hitl_reconciliation.py
./policies/hitl_reconciliation.py < fixtures/hitl-tightening.json
./policies/hitl_reconciliation.py < fixtures/hitl-loosening.json
```

Expected (tightening → allow; loosening → two rules fire):

```json
{"verdict": "allow", "fired_rules": []}
```

```json
{
  "verdict": "deny",
  "fired_rules": [
    "R1 external_email: contract mode 'single_approver' loosens profile mode 'dual_control_within_team'",
    "R2 external_email: contract deny_on_timeout 60m > profile 30m (loosening)"
  ]
}
```

**Checkpoint.** The tighten / loosen distinction is now a verdict a reviewer can point at in code; a contract that loosens the profile is caught deterministically.

---

## Final checkpoint

You now have:

1. **Four tier profiles** (`profiles/tier-0*.profile.json`) in chapter-5 seven-field shape.
2. **Three SAIF-pillar tier defaults** (`saif/*.json`) in chapter-6 three-pillar shape.
3. **Four sample agents** (`agents/*.json`), one per tier, carrying the tier field the policy layer reads.
4. **A Python policy checker** (`policies/tier_policy.py`) implementing twelve chapter-5/6 rules keyed by tier.
5. **Four tier-distinctive fixtures** that each surface a tier-specific rule firing, plus a **missing-tier fixture** that exercises the fail-closed posture.
6. **An HITL-reconciliation checker** (`policies/hitl_reconciliation.py`) that enforces the chapter-5 "tighten, not loosen" rule.

**What to do with the output.** Keep `~/lab-307-02/` as a reference when you tackle exercise-03 (which authors the Rego equivalents of this lab's rules against the signed profile YAMLs) and exercise-04 (which deepens the SAIF pillars with trust-zone catalogues and per-session alert dashboards). The muscle memory here — "the tier field is what every rule reads," "missing tier fails closed," "contract tightens the profile and never the other way around" — is what those exercises are built on.

**Stretch (optional, not evaluated).**

- Add rule F13 that enforces chapter-5's "kill-switch owner wired" rule: a kill-switch invocation event is accepted only when the actor's role matches the tier profile's `kill_switch_owner.role`. Author a fixture where a product-owner tries to invoke a kill-switch on a tier-1 agent (profile wants `ciso_office_delegate`) and watch F13 fire.
- Add an "effective profile" synthesiser that, given an agent and a HITL contract, produces the effective profile = `max(profile, contract)` for every tightened field. The synthesiser is the view downstream enforcers consume after reconciliation. It makes the chapter-5 claim that "the contract can only tighten" visible in the output shape.
- Port the twelve rules to Rego (one file per chapter). Verify them against the same fixtures using `opa eval`. The Rego version is what exercise-03 asks for; this lab's Python is the muscle memory.
- Author a *tier-sandbox* profile (the exercise-03 stretch goal) and extend the checker with a special-case rule that denies a `tier-sandbox` agent any action against production data. Sketch the attribution-context field that distinguishes production from sandbox.
