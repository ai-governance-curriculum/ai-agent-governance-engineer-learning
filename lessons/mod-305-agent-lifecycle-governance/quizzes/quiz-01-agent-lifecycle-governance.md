# Quiz 01 — Agent Lifecycle Governance

**Format:** 11 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all eight chapters of mod-305.

---

## Question 1 — The peer boundary with the governance analyst

A newly promoted governance analyst notices that the intake schema has no field for "data-subject-rights contact that survives decommission." They open a PR to add the field to `schemas/intake.schema.json` and merge it after a teammate review. Chapter 1 names what is wrong with this motion. Which statement best captures the chapter-1 position?

- A. Nothing is wrong — the analyst saw a gap and closed it.
- B. The analyst edited the wrong file; the field belongs in the certification bundle, not the intake form.
- C. The analyst crossed into schema-owner territory. Chapter 1's "law and clerk" split is explicit: this role (level 30) owns the schemas, the gates, and the attestation shape; `ai-governance-analyst` (level 15) owns intake processing and inventory maintenance. The correct motion is to flag the gap with a concrete case so the governance engineer updates the schema — and so the change has the downstream-effect analysis (gate, enforcement, auditor-facing export) that a schema change requires.
- D. Schema changes should always come from legal, not engineering; both sides got this wrong.

## Question 2 — Deny semantics on an incomplete intake form

A product owner submits the intake form with every section filled *except* `data_flow.outputs[*].lawful_basis`, arguing "we can fill lawful basis in once we see which reviewers push back." Which chapter-2 position applies?

- A. Partial forms are routed for human review so reviewers can write the missing fields themselves — that is what review is for.
- B. Missing non-safety fields are acceptable at submission; only identity, use-case, and data-flow are required at submission.
- C. The form is **returned to the submitter** with a specific-rule output and does **not reach review**. Fields added after review are fields that were not reviewed; "partial form, we'll review while you fill in the rest" is a failure mode. The validator (rego / JSON Schema with custom keywords) encodes this at machine speed so the governance analyst doesn't become the first line of enforcement.
- D. A partial form is routed to legal privacy for a soft-hold until complete.

## Question 3 — Why `tool_scopes_prohibited` is load-bearing, not padding

An engineer proposes dropping `capability_fence.tool_scopes_prohibited` from the intake schema because "the capability fence is already a positive allow-list — anything not listed is denied by default, so the negative list is redundant." Chapter 2 names the specific reason this is wrong. Which answer best captures it?

- A. Removing prohibited scopes means the DPO cannot sign the form.
- B. Prohibited scopes are a backup in case the gateway allow-list is bypassed at runtime.
- C. `tool_scopes_prohibited` is the explicit statement of what this agent must NEVER be granted without a new intake and a new certification. The gateway (mod-304 ch 5) reads this list and denies; more importantly, it makes later scope creep an **auditable finding** rather than a procedural gap — "we never said no" and "we explicitly said no" read very differently to an auditor and to a post-incident review.
- D. The field is required by ISO/IEC 42005 clause 6.3 and cannot be removed.

## Question 4 — The certification evidence contract

A fleet-lead asks whether the certification gate could "just read the latest safety-eval score from the eval team's dashboard" instead of requiring a signed artefact. Chapter 3 names four required artefacts and the properties each must carry. Which answer is the chapter-3 position?

- A. A dashboard read is fine for tier-3 and tier-4; signed artefacts are only required for tier-1 and tier-2.
- B. Four signed artefacts are required: a safety-eval report (from `ai-eval-engineer`), red-team findings (from `ai-risk-engineer`), a guardrail-effectiveness report (from `ai-risk-engineer`), and the policy-regression suite output (from this role). Each must carry a canonical digest, a signer, a timestamp, a statement of **coverage**, and a verdict; the gate deterministically compares those to the registered capability fence and tier. A dashboard read has no signer, no coverage statement, no fence-hash binding — it fails the contract.
- C. One combined "certification summary" PDF is sufficient if all four peer roles co-sign it.
- D. The gate reads artefact content and re-grades the methodology; the signer and coverage statement are informational.

## Question 5 — Re-certification triggers between scheduled renewals

The eval team deploys a model-family change for `billing-assist-01` — the agent moves from Opus 4.7 to Opus 4.8 mid-certification-cycle. The on-call engineer argues "same vendor, same family, patch-bump-ish; let the scheduled quarterly re-cert pick it up." Chapter 3 names six events that invalidate certification between scheduled renewals. Which answer applies?

- A. The scheduled quarterly re-cert absorbs this; a mid-cycle re-run is wasted work.
- B. A **model-family change** is one of six explicit re-certification triggers — Opus 4.7 → Opus 4.8 is a different system; the safety eval and the red-team must be re-run against the new fence before the certification is valid again. The other five triggers are a new tool scope / MCP server, a new data domain, a tier upgrade, an incident of an applicable class, and a regulatory update. (A non-breaking *patch* bump on the same family and version is logged but does not invalidate the cert — this is a version change, not a patch.)
- C. Model-family change only triggers re-cert for tier-1 agents; tier-2 is exempt.
- D. The DPO's standing approval of the vendor covers all family-version moves.

## Question 6 — Why production-readiness is a separate gate from certification

A programme manager proposes fusing the production-readiness checklist into the certification gate ("one gate, one record, less overhead"). Which chapter-4 answer is correct?

- A. Fusion is fine as long as the signed bundle references both sets of evidence.
- B. Fusion loses the distinction between "agent *could* operate safely" (certification: evaluated against evidence) and "the *environment* is wired correctly to actually operate it" (readiness: NHI issued, policy bundle loaded, MCP servers approved, observability wired, incident playbook published, decommission runbook in place). Each of the six readiness items has its own evidence shape and its own gate checks; each item's absence is a specific future failure mode — a certified agent without an NHI calls nothing, without a loaded policy bundle calls everything, without observability is unauditable, without a decommission runbook is a candidate for OWASP NHI1 Improper Offboarding.
- C. Fusion is required by ISO/IEC 42001 clause 9.
- D. The checklist is advisory — items may be marked "will backfill" if signed off by the governance engineer.

## Question 7 — Keeping the agent system-of-record authoritative in SCIM

A Slack admin, troubleshooting a bot that was misbehaving in `#finance-support`, directly sets the agent's Slack account to `active: false` in Slack's admin console (not via the agent SoR). The hourly reconciler fires and notices the SoR still holds `active: true` for this agent. Which chapter-5 behaviour matches?

- A. The reconciler accepts the downstream state as a signal and flips the SoR to `active: false` so the downstream wins.
- B. The reconciler logs the divergence but takes no action — a downstream admin's discretion must be respected.
- C. The reconciler emits a **drift finding** and acts deterministically on the configured policy. The authoritativeness contract says every attribute update flows SoR → downstream, never the reverse; drift findings are the signal that someone bypassed the SoR. The governance engineer picks the direction per tier and target class: either reset the downstream to SoR ("SoR wins"), or — if the policy is "any mute is authoritative" — flip the SoR and re-fan-out. Either way the reconciler is deterministic and the drift is logged; drift budget is a real security signal, not noise.
- D. The reconciler calls PagerDuty; drift findings are always paging-level incidents.

## Question 8 — The SPIFFE SVID 1-hour baseline

A platform engineer proposes 24-hour SVID lifetimes for `billing-assist-01` "to reduce SPIRE load." The agent is tier-2. Which chapter-6 answer applies?

- A. 24 hours is fine for tier-2; the 1-hour baseline is a tier-1 requirement only.
- B. 24 hours is fine as long as DPoP sender-constraining is on.
- C. The 1-hour SPIFFE SVID lifetime is the **baseline for all tiers**; tier-1 is tightened to ≤ 15 minutes. Rotation is automatable (SPIRE re-attests the workload and re-mints before expiry); a stolen SVID is useful for at most the lifetime, so extending it widens the compromise window. The rego ceiling denies `lifetime_seconds > 3600`; a 24-hour lifetime fails that policy and converts a "fresh credential" story into a "long-lived secret" story — which closes NHI7 the wrong way.
- D. SPIFFE lifetimes are set by SPIRE's default and cannot be overridden at policy level.

## Question 9 — Break-glass discipline

An incident commander proposes a change to the break-glass workflow: "store the break-glass Stripe API key in the agent's own vault so the agent can grab it autonomously during an AS outage, re-sealed by the shared engineering vault — faster MTTR." Chapter 6 refuses this in several ways at once. Which answer best captures the chapter-6 position?

- A. The proposal is fine because the key has a short lifetime and an auto-destruct.
- B. The proposal violates several invariants at once. Break-glass credentials are **human-held**, not agent-held — if the agent can ask for it, the agent can leak it. The storage is the dedicated **break-glass vault** (HSM-sealed, air-gapped from the normal credential plane, independently audited, auto-destructing) — not the shared engineering vault; compromise of the normal plane must not compromise break-glass. The record requires **dual signatures on different reporting lines**, a narrowed scope, a short lifetime measured in hours, and a post-event review scheduled **at issuance**. Routine or convenience use is explicitly excluded.
- C. Only the HSM sealing requirement applies; agent-held is fine if the key auto-destructs.
- D. Break-glass is only for vendor-outage cases; AS outages are handled by the normal path and need no break-glass at all.

## Question 10 — Decommission surfaces and ordering

A platform team retires `billing-assist-01`. They revoke the OAuth client, delete the SCIM accounts on every downstream target, archive the MCP registry entry, and remove the agent-specific rules from the policy bundle. They mark the inventory row `decommissioned`. Three days later the DPO asks "where did the audit receipts for this agent go, and under what lawful basis are we still holding them?" Which chapter-7 position applies?

- A. The decommission is complete; audit retention is governed by the general audit policy and was correctly ignored at retirement.
- B. The decommission is **incomplete**. Six surfaces must be torn down with a signed receipt each — OAuth client, SCIM accounts, MCP registry entry, policy bundle rules, **audit retention transfer**, model-garden assignment. Two of the six were missed: the audit retention transfer (operational logs purge on their declared schedule but audit receipts move to a residual-retention tier with a distinct lawful-basis annotation — typically "legal obligation" and/or "legitimate interest in post-market monitoring" — and a data-subject-rights contact that stays reachable) and the model-garden assignment. The inventory row should still be in `decommissioning` until both receipts are present; this is one of the three named failure modes (audit retention drift).
- C. The DPO can backfill the retention basis later; the inventory transition was correct.
- D. Audit receipts are purged at decommission by default — that is what "decommissioned" means.

## Question 11 — The four Article 25 defaults, and where each is enforced

A new engineer asks where in the lifecycle schemas the organisation actually encodes GDPR Article 25 privacy-by-design. A principal architect answers "it's handled by the DPO; the engineering records are compliance by proxy." Chapter 8 argues this is backwards. Which answer best captures chapter 8's position?

- A. Article 25 is a legal interpretation; it does not have enforceable engineering counterparts.
- B. Article 25 is enforced through four engineering defaults, each visible in specific schema fields across multiple chapters. **D1 data minimisation in registration** (intake `data_flow.data_domains`, `capability_fence.tool_scopes_allowed/prohibited`, safety-eval `coverage.data_domains_covered`, SCIM extension `dataDomains`). **D2 purpose binding in policy** (intake `use_case.purpose`, readiness item 2 `coverage.purpose_binding_enforced`, red-team scope-escalation findings, SCIM extension `allowedActionsHint`). **D3 retention caps in audit** (intake `retention.operational_logs_days`/`audit_receipts_days`, readiness item 4 `receipt_retention_days` with the EU AI Act Article 72 default floor, decommission `retention_transfer_record`). **D4 default-deny on new data domains** (`capability_fence`, re-cert trigger "new data domain", readiness `coverage.data_domain_access_enforced`, SCIM `dataDomains`). The DPIA is the record; the schema is the enforcement — a DPIA without schema enforcement is a paper claim that cannot survive an incident.
- C. Article 25 is covered by the certification gate and does not need to appear elsewhere.
- D. Only D3 (retention caps) has an engineering counterpart; D1, D2, D4 are policy wording.

---

## Answer key

1. **C.** Chapter 1 "The peer boundary with `ai-governance-analyst`" is explicit: this role owns the schemas, gates, and attestation shape; the analyst owns intake processing and inventory maintenance. The "What this boundary rules out" section names "A governance analyst should not redesign the registration schema when they find a gap" directly — the correct motion is "flag the gap to the governance engineer with a concrete case, and update the schema together." The chapter 1 analogy is "law and court clerk," not "architect and junior engineer."

2. **C.** Chapter 2 "Deny semantics on an incomplete form" states this verbatim: "A form that is missing any required field is **not routed for review**. It is returned to the submitter with a specific-rule output. 'Partial form, we'll review while you fill in the rest' is a failure mode — fields added after review are fields that were not reviewed." The chapter gives an example rego rule (`deny["missing accountability.dpo"]`) and notes that the validator is operated by `agent-platform-engineer` while the rules are authored by this role.

3. **C.** Chapter 2 "Capability fence — the deny side is more important than the allow side" is explicit: `tool_scopes_prohibited` is not padding; it is the explicit statement of what this agent must NEVER be granted without a new intake and a new certification. The gateway denies based on it, but the auditability argument is the load-bearing one — "an explicit deny makes the intention auditable and makes later scope creep an auditable finding, not a procedural gap."

4. **B.** Chapter 3 "The evidence contract — four required artefacts" names the four artefacts and their producers; the "Minimum fields" subsections on each artefact enumerate digest, signer, timestamp, coverage, verdict; the gate pseudocode compares `fence_sha256`, signer, verdict, freshness window, and coverage set against the registered fence deterministically. The chapter closes with "The gate is a rule, not a conversation. Given the same inputs, it produces the same decision." Option D inverts the chapter's "we do not grade the peer roles' work" rule.

5. **B.** Chapter 3 "Re-certification triggers between renewals" lists the six exactly: model-family change, new tool scope or MCP server, new data domain, tier change (up), applicable incident, regulatory update. The chapter contrasts a model-family change (invalidates certification — re-run safety eval and red-team) with a non-breaking patch bump on the same family and version (logged but does not invalidate). Opus 4.7 → Opus 4.8 is a version change within a family; the chapter text treats "Opus 4.7 to Opus 4.8" as the canonical example of the trigger.

6. **B.** Chapter 4 "Why the production-readiness checklist is a separate gate" opens with exactly this framing: certification tells us the agent *could* operate safely; readiness tells us the environment is wired correctly to actually operate it. The chapter enumerates the six items with per-item evidence shapes and gate checks, and the "Interaction with subsequent chapters" section traces how each item is consumed by every later lifecycle stage. The anti-pattern list names "will backfill" as not an accepted state and names fusing/short-cutting the checklist as a prior failure mode.

7. **C.** Chapter 5 "Keeping the agent-SoR authoritative" states authoritativeness as a set of specific behaviours: provisioning events originate in the SoR; attribute updates flow SoR → downstream, never the reverse; decommission is a SoR-initiated `DELETE`; the SoR's record is the signed, retained artefact. The "Mid-lifecycle drift" paragraph in the running example is exactly this Slack-admin scenario — the reconciler sees the drift, acts deterministically on the configured policy (reset downstream, or flip SoR and re-fan-out), and surfaces the finding. "The reconciler's drift findings are noise" is called out in the anti-pattern list as wrong.

8. **C.** Chapter 6 "The SPIFFE SVID 1-hour baseline" is explicit: SPIRE defaults SVIDs to one hour; the rego ceiling denies `lifetime_seconds > 3600` for all agents and tightens to `> 900` for tier-1. The three reasons ("short enough to bound compromise," "automatable at scale," "standard — one identity, one chain across audit/provisioning/incident") are listed. 24-hour SVIDs convert a short-lived-credential story into a long-lived-secret story and fail NHI7 by exactly the mechanism the chapter is designed to prevent.

9. **B.** Chapter 6 "The break-glass policy" lays out all the invariants in that answer: human-held ("the break-glass credential is issued *to a named human*, not to the agent. The human mediates. An agent that can mint break-glass credentials autonomously has defeated the policy"); dedicated vault ("air-gapped from the normal credential plane. Compromise of the main secrets plane must not compromise break-glass"); HSM-sealed with auto-destruct; dual-signed on different reporting lines; post-event review scheduled at issuance. "What break-glass is NOT for" explicitly lists routine access and convenience.

10. **B.** Chapter 7 "The six surfaces" and "Surface 5 — Audit retention transfer" are the direct answers. The chapter names "Audit retention drift" as one of three decommission failure modes to design against: "operational logs purged, audit receipts also purged, no retention-transfer record. Discovered only when a regulator asks." The retention-transfer step must precede the `decommissioned` status transition; the record includes a distinct lawful-basis annotation ("legal obligation" and/or "legitimate interest in post-market monitoring"), the operational purge schedule (kept as-is, not shortened), and a data-subject-rights contact that remains reachable. Missing model-garden assignment is also a surface miss.

11. **B.** Chapter 8 "Reading schemas in chapter order — a compact reference" is literally this table — each of D1/D2/D3/D4 is mapped to specific schema fields across chapters 2, 3, 4, 5, 6, 7. The chapter's thesis — "The DPIA is the record; the schema is the enforcement. A DPIA without schema enforcement is a paper claim that cannot survive an incident" — is the direct refutation of "compliance by proxy." Chapter 8's posture drill and the derived `article_25_crosswalk` artefact are the operationalisation.
