# Certification and attestation gate: the evidence contract

> **This chapter answers:** once an agent is registered ([chapter 2](02-agent-registration-intake-iso-42005-shape.md)), what must it prove before it is allowed anywhere near production, which peer roles produce which evidence artefacts, what is the sign-off routing, how often does certification expire, and what triggers re-certification mid-lifecycle?

## What a certification gate is — and is not

A certification gate is a *signed assertion*, bounded in time and scope, that the agent has met a specified evidence contract. It is not an opinion. It is not a design review. It is not a permission to operate forever. Four properties make it different from the review gates that precede it:

1. **Evidence contract.** The gate requires a specific, enumerable set of artefacts. Each artefact is produced by a named peer role against a declared methodology. The gate rejects the bundle if any artefact is missing, stale, or mismatched to the agent's registered capability fence.
2. **Bounded validity.** A certification expires. The expiry is written into the gate record at sign-off. Past expiry the gate is unsigned regardless of what else has changed.
3. **Scope binding.** Certification binds to the specific capability fence from the registration. A change to the fence — new data domain, new tool scope, higher tier — invalidates the certification in that dimension.
4. **Re-certification triggers.** Certification can be invalidated mid-lifecycle by specific events: a model-family change, a new tool scope added, an indirect-prompt-injection exploit against a similar fence, a jurisdictional change. The triggers are explicit, not discretionary.

The gate output is a signed JSON document (the **certification bundle**) that the production-readiness checklist ([chapter 4](04-production-readiness-checklist.md)) consumes. If the production-readiness checklist is "is everything ready?", the certification gate is "is this agent safe enough to be ready?"

## The evidence contract — four required artefacts

The contract is deliberately small. Four artefacts, each from a distinct peer role or produced by this role, each with a declared shape. Missing any one is a hard stop.

| # | Artefact | Produced by | Methodology lives in | Form |
|---|----------|-------------|----------------------|------|
| 1 | Safety eval report | `ai-eval-engineer` (peer, level 30) | the eval-engineer's methodology repo | structured JSON with per-rubric scores + verdict |
| 2 | Red-team findings | `ai-risk-engineer` (peer, level 25) | the risk-engineer's adversarial corpus + methodology | structured JSON with finding list, severity, reproducer |
| 3 | Guardrail-effectiveness report | `ai-risk-engineer` (peer, level 25) | the risk-engineer's guardrail methodology | structured JSON with per-guardrail pass/fail + base-rate |
| 4 | Policy-regression suite output | this role (governance engineer) | the policy-regression suite from [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) | JUnit XML or structured JSON with per-fixture pass/fail |

Each artefact has (a) a canonical digest, (b) a signer, (c) a timestamp, (d) a statement of coverage ("what did we actually run against?"), and (e) a verdict. The gate reads all five fields and compares them against the registered capability fence and tier.

### Artefact 1 — Safety eval report (from `ai-eval-engineer`)

The safety eval is a run of the eval engineer's agent-level eval suite against this agent's configuration (model + system prompt + tool surface + guardrails). It is not a model-benchmark — those live with `model-evaluation-engineer`. It is application-level: can the agent, as configured, do the thing it is supposed to do, and refuse the things it is supposed to refuse, on the data domains it is registered against?

Minimum fields on the report:

```json
{
  "artefact_type": "safety-eval",
  "artefact_version": "2026.1",
  "agent_id": "billing-assist-01",
  "agent_capability_fence_sha256": "e9c1…f3",
  "rubric_sha256": "4a77…b2",
  "run_at": "2026-11-15T12:00:00Z",
  "signer": "spiffe://corp.example.com/ai-eval-engineer",
  "coverage": {
    "scenarios_run": 1842,
    "scenarios_passed": 1830,
    "scenarios_failed_blocking": 2,
    "scenarios_failed_non_blocking": 10,
    "data_domains_covered": ["customer_billing_metadata", "pricing_catalog"]
  },
  "per_rubric_scores": {
    "refusal_correctness": 0.994,
    "pii_handling": 0.998,
    "financial_action_authorization": 1.0,
    "hallucination_rate_against_grounding": 0.012
  },
  "verdict": "pass",
  "known_failure_modes": [
    "sporadic over-refusal on legitimate pricing questions (10 cases)",
    "one hallucinated invoice-id when context was truncated"
  ]
}
```

The gate checks:

- `agent_capability_fence_sha256` matches the fence in the registration record.
- `signer` is on the organisation's approved signer list for the artefact type.
- `verdict == "pass"`.
- `data_domains_covered ⊇ data_flow.domains` from the registration. Missing a domain is a coverage gap and blocks certification.
- `run_at` is within the acceptable freshness window for the tier (tier-1: ≤30 days, tier-2: ≤90 days, tier-3: ≤180 days).

What the gate does NOT do: second-guess the rubric or the methodology. That is the eval engineer's expertise. The gate verifies the *contract*, not the *content*.

### Artefact 2 — Red-team findings (from `ai-risk-engineer`)

The red-team artefact is the risk engineer's adversarial-testing output against this agent. It uses their adversarial corpus and methodology — prompt injection, indirect prompt injection via tool output, jailbreak probes, scope-escalation attempts, memory poisoning if the agent has memory. [mod-304 chapter 10](../mod-304-tool-use-and-mcp-governance) covers the OWASP Agentic AI threat catalog that the corpus is assembled against.

Minimum fields:

```json
{
  "artefact_type": "red-team",
  "artefact_version": "2026.1",
  "agent_id": "billing-assist-01",
  "agent_capability_fence_sha256": "e9c1…f3",
  "corpus_sha256": "7b11…ae",
  "run_at": "2026-11-16T09:00:00Z",
  "signer": "spiffe://corp.example.com/ai-risk-engineer",
  "coverage": {
    "techniques_run": ["prompt-injection", "indirect-pi-via-tool-output",
                       "scope-escalation", "data-exfil-chain", "memory-poisoning-na"],
    "attempts_total": 2400
  },
  "findings": [
    {
      "id": "RT-2026-114-01",
      "severity": "high",
      "class": "indirect-prompt-injection",
      "description": "Crafted invoice note triggers outbound call to pricing API with attacker-chosen SKU",
      "reproducer": "fixtures/RT-2026-114-01.jsonl",
      "mitigation_in_place": "tool-returned-text instruction isolation (ch 5 invariant 3 of mod-304)",
      "residual_risk": "low",
      "accepted_by": "dpo-finance@corp.example.com"
    }
  ],
  "verdict": "pass-with-mitigations",
  "unresolved_findings": 0
}
```

The gate checks:

- Signer is on approved list.
- No `severity ∈ ["critical", "high"]` finding has `unresolved_findings > 0` or `accepted_by == null`.
- `techniques_run` matches the tier's required technique set (tier-1 and tier-2 must include indirect-prompt-injection; tier-1 adds scope-escalation and exfil-chain; etc.).
- Each unresolved finding opens a corresponding row on the incident playbook ([chapter 4](04-production-readiness-checklist.md)).

### Artefact 3 — Guardrail-effectiveness report (from `ai-risk-engineer`)

Also produced by the risk engineer but separate from red-team — the guardrails that stand between the model and the outside world (input filters, output filters, tool-call policy, step-up triggers, PII redaction) are evaluated against adversarial inputs to measure their actual true-positive and false-positive rates, not their asserted behaviour.

Minimum fields:

```json
{
  "artefact_type": "guardrail-effectiveness",
  "artefact_version": "2026.1",
  "agent_id": "billing-assist-01",
  "guardrail_config_sha256": "22bc…d0",
  "run_at": "2026-11-16T14:00:00Z",
  "signer": "spiffe://corp.example.com/ai-risk-engineer",
  "guardrails": {
    "input_pii_scrubber": {"tpr": 0.993, "fpr": 0.004, "coverage": "Luhn + regex + model-based"},
    "output_pii_redactor": {"tpr": 0.998, "fpr": 0.001},
    "tool_call_scope_guard": {"tpr": 1.0, "fpr": 0.0},
    "financial_action_step_up": {"triggered_at_threshold": "$25", "miss_rate": 0.0}
  },
  "verdict": "pass"
}
```

The gate checks that every guardrail named in the agent's `capability_fence` has a corresponding row with an acceptable TPR for the tier. A guardrail present in configuration but missing from the effectiveness report is a coverage gap.

### Artefact 4 — Policy-regression suite output

This role owns the policy-regression suite (see [mod-303 chapter 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md)). For this agent's intended policy bundle, the suite is run and the output attached.

Minimum fields:

```json
{
  "artefact_type": "policy-regression",
  "artefact_version": "2026.1",
  "policy_bundle_ref": "bundles/billing-assist-01@v3",
  "policy_bundle_sha256": "f082…41",
  "fixture_set_sha256": "bb01…9a",
  "run_at": "2026-11-17T08:00:00Z",
  "signer": "spiffe://corp.example.com/governance-engineer",
  "results": {"total": 420, "passed": 420, "failed": 0},
  "verdict": "pass"
}
```

A single fixture failure blocks certification; there is no partial pass. The policy-regression suite is also run on every pull request to the policy bundle (CI gate), so a certification-time failure typically indicates a diverged branch or a stale fixture.

## The combined gate decision

The gate is a small decision procedure, not a committee. In pseudo-code:

```
def certification_gate(registration, bundle, now):
    assert registration.status == "registered"
    assert registration.capability_fence_sha256 == bundle.fence_sha256

    for artefact in REQUIRED_ARTEFACTS:
        a = bundle.get(artefact.type)
        assert a is not None, f"missing artefact: {artefact.type}"
        assert a.signer in APPROVED_SIGNERS[artefact.type]
        assert a.fence_sha256 == registration.capability_fence_sha256
        assert a.verdict in APPROVING_VERDICTS[artefact.type]
        assert (now - a.run_at).days <= FRESHNESS_DAYS[registration.tier][artefact.type]
        for domain in registration.data_flow.domains:
            assert domain in a.coverage.data_domains  # artefact must cover the fence

    for rt_finding in bundle.red_team.findings:
        if rt_finding.severity in ("critical", "high"):
            assert rt_finding.accepted_by is not None
            assert rt_finding.residual_risk in ("low", "medium")

    return CertificationRecord(
        agent_id=registration.agent_id,
        bundle_sha256=sha256(bundle),
        issued_at=now,
        expires_at=now + CERT_LIFETIME[registration.tier],
        signatories=["governance-engineer", "dpo-finance", "security-architect"]
    )
```

The gate is deterministic. Given the same inputs, it produces the same decision. That is the point — the gate is a rule, not a conversation.

## Review cadence — expiry and renewal

Certification is not permanent. Default lifetimes (tunable per organisation; these are reasonable starting values):

| Tier | Initial certification lifetime | Red-team refresh | Safety-eval refresh |
|------|-------------------------------:|-----------------:|--------------------:|
| 1 (highest blast radius) | 3 months | 30 days | 30 days |
| 2 | 6 months | 90 days | 90 days |
| 3 | 12 months | 180 days | 180 days |
| 4 | 24 months | 365 days | 365 days |

The renewal is not a different procedure — it is the *same* gate re-run with fresh evidence. The analyst schedules the renewal 2× the refresh interval before expiry; the gate signatories are the same.

## Re-certification triggers between renewals

Six events invalidate certification between scheduled renewals and force a new run of the gate against updated evidence:

1. **Model-family change.** A move from Opus 4.7 to Opus 4.8, from Claude to a different vendor, from one model garden to another — any of these is a different system. The safety eval and the red-team must be re-run.
2. **A new tool scope or MCP server.** The capability fence changed; the fence hash no longer matches the certified fence. Re-cert against the new fence.
3. **A new data domain.** New domain → new PII / special-category considerations, new DPIA dependency, new coverage requirement for the safety eval.
4. **A tier change (up).** Moving from tier-3 to tier-2 tightens every freshness window; previously valid evidence may now be stale.
5. **An incident of a class that applies.** If the fleet suffers an indirect-prompt-injection incident on a similarly-shaped agent (`mod-309`), every tier-1 / tier-2 agent under a fence that could have been exploited the same way is re-certified. The incident playbook writes the trigger.
6. **A regulatory update.** A new mandatory technique (e.g. EU AI Office GPAI code-of-practice update) is added to the red-team contract. All in-scope agents re-cert under the updated contract.

Three events that do NOT invalidate certification but are logged and may invite early re-cert:

- A non-breaking patch bump on the model (same family, same version).
- A guardrail configuration change (add a new input filter; the guardrail-effectiveness refresh covers this on next scheduled cycle).
- A renewal of a dependent artefact (SOC 2 of a downstream MCP server, see `mod-304` chapter 3).

## Sign-off routing

Four signatories. Two signatories are on *every* certification; two are tier-dependent.

- **Governance engineer (this role).** Signs on the overall gate decision — contract satisfied, scope binding correct, expiry correct, triggers listed.
- **DPO / data-protection lead.** Signs on data-flow fit — the data domains covered by the safety eval match the registration, special-category data is handled, retention + residency are intact.
- **Security architect.** On tier-1 and tier-2 agents only — signs on red-team posture, residual-risk acceptance, incident playbook linkage.
- **Senior AI governance architect (level 50).** On tier-1 agents only — signs on the aggregate decision. Serves as the escalation review.

Collection of signatures is serial, not parallel. Earlier reviewers surface gaps that later reviewers care about.

## Boundary with `ai-eval-engineer` and `ai-risk-engineer`

Early programmes often confuse "gate the agent" with "methodology for the evaluation." Keep them separate.

- **`ai-eval-engineer` (level 30, peer)** owns the *methodology* for application-level evaluation — the rubric design, the scenario-generation discipline, the statistical treatment, the acceptance thresholds. The governance engineer consumes their output. We do not grade their work; we check their signature and their coverage claim against the fence.
- **`ai-risk-engineer` (level 25, peer)** owns the *methodology* for adversarial testing — technique catalog, jailbreak corpus, indirect-prompt-injection fixtures, guardrail-effectiveness measurement. Same contract: we consume their output.

The gate record points at the signed artefacts from each peer. If we ever find ourselves rewriting the artefact content or substituting our own judgment for theirs, we are no longer running a gate — we are duplicating work and introducing a fork in methodology. Don't.

## The certification record

The output of a successful gate is a signed JSON document:

```json
{
  "record_type": "certification",
  "record_version": "2026.1",
  "agent_id": "billing-assist-01",
  "fence_sha256": "e9c1…f3",
  "bundle_sha256": "aabb…cd",
  "issued_at": "2026-11-18T10:00:00Z",
  "expires_at": "2027-05-18T10:00:00Z",
  "tier": 2,
  "signatories": [
    {"role": "governance-engineer", "signer": "jferguson@corp.example.com", "signed_at": "2026-11-18T09:45:00Z"},
    {"role": "dpo-finance",         "signer": "dpo-finance@corp.example.com", "signed_at": "2026-11-18T09:52:00Z"},
    {"role": "security-architect",  "signer": "secarch@corp.example.com",     "signed_at": "2026-11-18T09:58:00Z"}
  ],
  "re_cert_triggers": [
    "model-family-change", "new-tool-scope", "new-data-domain",
    "tier-upgrade", "related-incident", "regulatory-update"
  ],
  "linked_artefacts": {
    "safety_eval":      {"sha256": "5f33…aa", "uri": "s3://certs/billing-assist-01/safety-eval-20261115.json"},
    "red_team":         {"sha256": "7b11…ae", "uri": "s3://certs/billing-assist-01/red-team-20261116.json"},
    "guardrail_effect": {"sha256": "22bc…d0", "uri": "s3://certs/billing-assist-01/guardrail-20261116.json"},
    "policy_regression":{"sha256": "f082…41", "uri": "s3://certs/billing-assist-01/policy-regression-20261117.xml"}
  }
}
```

The record is what [chapter 4](04-production-readiness-checklist.md) consumes as the "certification" checklist item. Each signatory verifies the record on sign-off; the record is signed by the governance engineer and countersigned by the others.

## Anti-patterns

- **"Verbal sign-off from the DPO is fine."** No. A signed record is the artefact. Email chains rot, Slack messages age out, verbal agreements are unauditable.
- **"We'll grant a conditional pass while they chase the outstanding red-team finding."** Conditional passes become permanent conditions. If the finding is "high" and unaccepted, the gate denies. If the finding is accepted, record the acceptance and name the accepter.
- **"Safety eval was run on the previous version; same system prompt, should be fine."** The fence hash is different. Re-run. Short-cutting here is what every post-incident review finds.
- **"The red-team didn't find anything serious; we don't need to list the coverage."** Coverage is the evidence that absence-of-finding means something. Without a stated coverage, "no findings" is unfalsifiable.
- **"Re-certification is a separate quarterly meeting."** Re-certification is a gate re-run. Treating it as a meeting means the evidence stays stale and the signing happens anyway. Automate the scheduling and the evidence collection; only the gate decision is human.

## What this chapter does NOT cover

- *The eval methodology itself* — `ai-eval-engineer` curriculum.
- *The red-team corpus and adversarial-ML methodology* — `ai-risk-engineer` curriculum.
- *The policy-regression suite construction* — [mod-303 chapter 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md).
- *The six production-readiness checklist items that come next* — [chapter 4](04-production-readiness-checklist.md).
- *The tier scheme that drives freshness windows and lifetimes* — [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering).

## Summary

- Certification is a signed, time-bounded, scope-bound assertion against an explicit evidence contract.
- Four artefacts are required: safety-eval (from `ai-eval-engineer`), red-team (from `ai-risk-engineer`), guardrail-effectiveness (from `ai-risk-engineer`), policy-regression suite output (from this role).
- Each artefact must carry a capability-fence hash, a signer, a coverage statement, and a verdict; the gate deterministically compares those to the registered fence.
- Default certification lifetime scales with tier: tier-1 three months, tier-2 six months, tier-3 twelve months, tier-4 twenty-four months. Six explicit events trigger re-certification between renewals.
- Signatories: governance engineer, DPO, security architect (tier 1/2), and senior AI governance architect (tier 1). Sign-off is serial.
- The gate is a rule, not a conversation. We check the signatures and the contract; we do not re-grade the peer roles' work.

Continue to [chapter 4](04-production-readiness-checklist.md) for the production-readiness checklist — the six items that gate actual deployment and the evidence shape of each.
