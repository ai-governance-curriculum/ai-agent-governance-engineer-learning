# exercise-03: Tier-based control profile authoring

> Companion to [chapter 5 — The tier-based control profile](../05-tier-based-control-profile.md).

**Estimated effort:** 3 hours

## Objective

Author the four tier profiles (tier-1, tier-2, tier-3, tier-4) that the organisation pre-commits to. Each profile declares the seven fields from [chapter 5](../05-tier-based-control-profile.md): identity assurance, scope width, approval gate, review cadence, retention window, replay requirement, kill-switch owner. Author them at the organisation level — not per team, not per agent — and encode Rego enforcement so that a non-compliant agent classification is rejected at policy-evaluation time.

The deliverable is the artefact a new agent reads *before* it starts operating. A tier-2 agent entering production reads the tier-2 profile and inherits every control; nothing per-agent is negotiated.

## Scenario

Your organisation has agreed in principle to tier-based control. The governance engineering team is now writing the first revision of the tier profiles. The organisation operates in the EU + US and Hong Kong; most agents are deployed against third-party frontier models. The retention floor imposed by the organisation's legal counsel is 7 years for records referencing EU data subjects and 5 years for US / Hong Kong (in jurisdictions where no higher floor applies). Identity assurance is anchored to NIST SP 800-63 AAL.

Three sample agents the profiles must be reconcilable with:

- `billing-assist-01` from the running example — tier-2.
- `security-triage-01`, a tier-1 security-operations agent that reads SIEM events and proposes actions requiring dual-approval.
- `marketing-draft-01`, a tier-4 agent that drafts internal-only marketing copy for a human to review.

The profiles must bind cleanly to the HITL contracts the mod-306 exercises produced for these agents.

## Prerequisites

- [Chapter 5](../05-tier-based-control-profile.md) — the seven fields, the tier-by-tier default table, the HITL-reconciliation rule.
- [mod-306](../../mod-306-human-in-the-loop-and-delegation) chapter 1 — the five HITL primitives the approval-gate field binds.
- [mod-303](../../mod-303-authorization-and-policy-as-code-for-agents) chapter 3 — the Rego substrate the policy rules target.
- [mod-308](../../mod-308-audit-attribution-and-action-receipts) — the retention substrate the retention-window and replay fields target.
- [mod-302](../../mod-302-non-human-identity-and-oauth-21-for-agents) chapter 4 — the DPoP / mTLS substrate the identity-assurance field references.

## Deliverables

Place under `project-301-non-human-identity-and-policy-pack-for-one-agent-fleet/exercise-03-tier-profiles/`.

1. **`profiles/tier-01.profile.yaml`**, **`profiles/tier-02.profile.yaml`**, **`profiles/tier-03.profile.yaml`**, **`profiles/tier-04.profile.yaml`** — one YAML file per tier. Each file declares all seven fields; each field names the specific enforcement mechanism (e.g., for identity-assurance: `acr_required: aal3`, `token_binding_required: [dpop, mtls]`, `delegation_chain: rfc8693_with_act_claim`). Each file carries a `profile_version` and a `signature` block.
2. **`profiles/profile-registry.yaml`** — a top-level registry naming each tier's current profile version, the signed hash of the profile, the effective date, and the next re-review date. The registry is the single source of truth for which profile version is active.
3. **`policies/tier-defaults.rego`** — Rego rules that enforce each tier's seven fields at runtime. At minimum:
   - Identity assurance per tier (e.g., `deny if agent.tier == 1 and principal.acr != "aal3"` for write actions).
   - Scope width per tier (e.g., `deny if agent.tier == 1 and count(agent.fence) > 5`).
   - Approval gate per tier (e.g., `deny if agent.tier <= 2 and action.class == "write" and not action.gate_approved_receipt`).
   - Retention window per tier (enforced against outgoing receipt metadata at emission time).
   - Replay requirement per tier (enforced against tool-call completion: verbatim parameter archive required for tier-1 and tier-2).
   - Kill-switch owner per tier (kill-switch invocations only accepted from the named owner role at the tier's level).
4. **`reconciliation/hitl-contract-check.rego`** — Rego rules that verify a given agent's HITL contract (from [mod-306](../../mod-306-human-in-the-loop-and-delegation)) is consistent with the agent's tier profile. The contract may *tighten* but not *loosen* the profile. Required rules:
   - Every write-class action in the fence has an approval gate configured if the profile mandates one.
   - The contract's named kill-switch owner matches the profile's kill-switch owner role.
   - The contract's timeout-on-approval is no longer than the profile's deny-on-timeout default.
5. **`reconciliation/sample-reconciliations/`** — three sub-directories, one per sample agent (`billing-assist-01`, `security-triage-01`, `marketing-draft-01`). Each contains:
   - The sample agent's classification record (reuse exercise-01 for `billing-assist-01`; stub the other two).
   - The sample agent's HITL contract (reuse mod-306 exercise artefacts where available; stub otherwise).
   - The reconciliation output (which Rego rules pass / fail; narrative for any failure).
6. **`README.md`** — a 400-word maximum rationale explaining:
   - Which of the seven fields was hardest to commit to a fixed per-tier default, and why (identity assurance, retention, and kill-switch ownership are the usual candidates).
   - How the profiles compose with jurisdiction-specific regulatory floors (e.g., when the EU retention floor exceeds the tier's default, which wins).
   - Which of the three sample agents' reconciliations required you to notice a tightening in the HITL contract versus a loosening (which must be rejected).

## Steps

1. **Draft each tier profile against the chapter-5 defaults.** Use the chapter-5 table as the starting point; where your organisation's context justifies a different number, record the rationale inline.
2. **Reconcile the retention fields against the regulatory floor.** If the legal counsel's 7-year EU floor exceeds the tier-2 default, document the regulatory-floor override (the organisation-wide retention policy wins over the tier default for agents in scope).
3. **Author the `profile-registry.yaml`.** Each tier has a version pointer; a signed hash binds the version to the profile file. The registry is the record the policy layer reads at load time.
4. **Encode the Rego rules.** The rules key off the tier field in the agent's attribution context; the profile is loaded from the registry. Test each rule against two inputs: a compliant case and a deliberately non-compliant case.
5. **Reconcile each sample agent's HITL contract against its tier profile.** Run `hitl-contract-check.rego` for each. For `security-triage-01` (tier-1), expect to find at least one axis where the HITL contract tightens the profile (e.g., contract-level dual-control on an action class the profile would allow single-approver on); keep the tightening, confirm the profile accepts it.
6. **Produce a deliberate loosening in one sample contract and verify the Rego rejects it.** For `marketing-draft-01` (tier-4), inject a simulated loosening — e.g., a contract that tries to remove the kill-switch owner entirely — and confirm the rule rejects.
7. **Sign each profile.** As with exercise-01, a deterministic stub signature is acceptable; the signature slot and the hash must be present.

## Acceptance criteria

- Four profile YAMLs exist, each with all seven fields populated, a `profile_version`, and a `signature` block.
- The profile registry points at the four profile versions with signed hashes and valid effective-and-re-review dates.
- `tier-defaults.rego` enforces each tier's seven fields; rules pass on compliant inputs and reject non-compliant inputs for every field.
- `hitl-contract-check.rego` verifies the tightening-only rule; the three sample reconciliations show it running against three real contracts.
- At least one tightening and one deliberate loosening appear in the sample reconciliations, with the loosening rejected by the rule.
- The README explicitly answers the three questions.

## Stretch goals

- Author a fifth profile — "tier-sandbox" — for pre-production agents with the strictest-possible fence and the shortest-possible retention. Tier-sandbox agents cannot operate against production data. Test the profile against a sample pre-production agent.
- Extend `tier-defaults.rego` to emit a *telemetry event* (not a deny) when an agent's current configuration drifts within the profile's allowed range (e.g., tier-2 agent's fence grows from 5 to 10 tools within the ≤ 15 allowance — still compliant, but worth watching).
- Produce a one-page "profile diff" tool that compares two profile versions and highlights the fields that changed. Hand-walk the diff from the current tier-2 profile to a hypothetical revision in which the retention window moves from 2 years to 3 years, and enumerate which agents' records require re-emission to pick up the new retention.

## How this fits the capstone

These profiles are the single-source-of-truth for every agent's control baseline in `project-301`. Every agent's Rego bundle (from mod-303 exercises) consults them; every agent's HITL contract (from mod-306 exercises) is reconciled against them; every agent's audit retention (mod-308) is parameterised by them. A revision to any profile ripples through every agent at that tier — exercise-05's tier-change-gate mechanics apply.
