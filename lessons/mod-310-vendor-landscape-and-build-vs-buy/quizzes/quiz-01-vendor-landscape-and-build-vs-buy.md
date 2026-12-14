# Quiz 01 — Vendor Landscape and Build-vs-Buy for the Agent-Governance Control Plane

**Format:** 11 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all seven chapters of mod-310.

---

## Question 1 — Why score against seven surfaces rather than against vendor categories

A procurement reviewer proposes building the organisation's RFP directly from the vendor's product-feature grid on the grounds that "the vendor knows their product best." Chapter 1 refuses. Which answer best captures the chapter-1 position?

- A. The reviewer is right — the vendor's grid is the most current source of truth.
- B. The module scores every vendor claim against **the seven control-plane surfaces** the preceding modules specified — identity, authorisation, tool-use, lifecycle, oversight, audit, incident — because those are the artefacts the organisation needs the control plane to deliver, not the features the vendor happens to ship. An RFP built from a vendor's feature list guarantees that vendor wins (every row maps to a feature only that vendor ships); an RFP built from the surface rubric lets the hand-rolled baseline and every vendor compete on the same cells. Tiering and regulatory crosswalk are modifiers on one of the seven, not an eighth surface, because they are only useful when they can gate or attach to the seven. A vendor whose offering the rubric can only describe in the vendor's own terminology ("Agent Mesh", "Identity Fabric") is scored 0 against fit until the mapping is forced into surface-by-surface shape.
- C. The seven surfaces are a didactic framing; in procurement, the vendor's grid is authoritative.
- D. The RFP uses the vendor's grid but the attestation uses the seven surfaces — one source of truth per phase.

## Question 2 — Evidence tiers as a hard cap on the score

A reviewer finishing a vendor positioning record scores a cell at `3 (exceeds)` based on a slide the vendor's AE presented in a 1:1 briefing. The slide describes an "agent-identity federation engine" with no corresponding public documentation. Chapter 1 refuses. Which answer applies?

- A. A slide from the vendor's AE is sufficient evidence for a score of `3` because it reflects current product state.
- B. The evidence tier is a **hard cap** on the score. A claim with "GA, publicly documented" docs can score 2–3; "GA, docs behind sales wall" caps at 1 with a `<!-- needs-research -->` naming the doc to request under NDA; "preview / beta" caps at 1 and carries an expiry; "roadmap" scores 0 against the current rubric; "marketing deck only" scores 0 and is flagged as marketing-overreach. The AE's slide with no public doc is at best `shipped-but-undocumented` (sub-surface 2 of the evidence-tier table) and caps at 1, not 3. Scoring any claim higher than its evidence tier justifies is the single most common failure mode in a vendor review that does not survive an auditor's follow-up.
- C. The slide is fine as long as the engineer notes the source as "AE briefing" in the record.
- D. Any slide from the vendor is sufficient to score up to 2; only 3 requires public docs.

## Question 3 — The procurement / legal boundary

A newly-hired AI Agent Governance Engineer, excited by an identity-vendor pitch, drafts a proposed indemnity cap in the vendor-positioning record and forwards it to the vendor's AE "to save the lawyers some time." Chapter 1 flags this as a boundary violation. Which answer best captures the chapter-1 position?

- A. Faster deals are worth it; procurement is a formality.
- B. This role evaluates **technical fit and governance posture** and produces the vendor-positioning record, the attestation-requirements checklist, and the gap list. It does **not** negotiate price or commercial terms (procurement), issue the DPA or SCCs (legal / privacy counsel), approve the AI Act compliance opinion (counsel), make the final buy decision above the organisation's spend threshold (procurement governance), negotiate security-incident-notification SLAs (SecOps leadership), or interpret SOC 2 / ISO 27001 legally (internal audit / TPRM). Mixing it up is harmful in both directions — a governance engineer freelancing on commercial terms slows deals and arrives with counter-offers legal cannot defend; a procurement team freelancing on technical fit arrives with signed contracts for products that do not meet the control-plane contract. The vendor-positioning record is the artefact that keeps both sides in-lane.
- C. The engineer is right because speed matters; legal can retro-fit the clause after signature.
- D. The engineer may draft commercial terms if they also hold a procurement certification.

## Question 4 — Three sub-surfaces inside "identity"

A platform engineer argues that because the organisation already runs Okta, "identity is covered" and no further vendor evaluation is needed on the identity side. Chapter 2 refuses. Which answer best captures the chapter-2 position?

- A. The engineer is right — the IdP is sufficient for agent identity.
- B. Identity decomposes into **three sub-surfaces** — (1) agent-identity provisioning + lifecycle, (2) runtime token issuance, delegation, binding, (3) continuous-access evaluation + NHI governance. A single vendor almost never covers all three. The identity-provider-native agent surfaces (Okta Agent IQ, Microsoft Entra Agent ID) lead on sub-surfaces 1 and 2 for organisations already on those IdPs; the NHI-governance category (Veza, Astrix, Oasis, ConductorOne, Lumos) overlays sub-surfaces 1 and 3 on top of an existing IdP; SGNL focuses on sub-surface 3 as a cross-IdP overlay. "We bought the IdP, we have agent identity" is a chapter-2 anti-pattern — the IdP is necessary, rarely sufficient. Agent identity composes IdP issuance with the mod-302 ch 5 claim profile, the mod-305 lifecycle state, the mod-308 audit feed, and the mod-309 revocation playbook; an IdP that does not carry the claim profile leaves the composition broken.
- C. Running Okta covers sub-surfaces 1 and 2; sub-surface 3 (CAEP) is a nice-to-have.
- D. The engineer is right for runtime but wrong for inventory; score only sub-surface 1.

## Question 5 — Five policy-plane responsibilities the vendor does not replace

A platform engineer presents an authorisation-vendor proposal with the summary line: "The vendor runs the PDP, so the organisation is free of authorisation engineering." Chapter 3 refuses. Which answer applies?

- A. The engineer is right — managed authorisation shifts the work to the vendor.
- B. Chapter 3 enumerates **five pieces of the authorisation contract that never leave the organisation regardless of vendor pick**: (1) the policy content — the agent-specific tier-based deny rules, scope narrowing, delegation chain checks, step-up triggers are authored by the organisation (vendor sample policies are starting points, not finished work); (2) the regression-fixture suite from mod-303 ch 9, where every incident becomes a permanent CI-blocking fixture — the engine runs against them, the fixtures are the organisation's; (3) the step-up / CIBA integration — the PDP returns a challenge, the PEP + oversight substrate implements the response, and vendors rarely ship the oversight-side integration; (4) the decision-log → audit-plane bridge (vendors produce logs in their own shape, the mod-308 audit plane consumes via a canonicalising ETL, which is the organisation's); (5) the CAEP / SSF receiver integration unless the vendor is a GA CAEP 1.0 receiver. Those five responsibilities set the floor cost of running the authorisation surface. A build-vs-buy exercise that treats them as "vendor takes care of it" under-estimates the actual commitment.
- C. The engineer is right for an OPA-based vendor but wrong for Cedar-based vendors.
- D. The engineer is right — the five responsibilities apply only when the organisation chooses hybrid, not when it chooses buy.

## Question 6 — The marketing-vs-shipped bin for AI-governance platforms

An AI-governance platform's homepage asserts "full agent governance across identity, policy, and tool use." The vendor's AE confirms privately that identity and policy claims mean "we integrate via webhook with Okta and OPA" and that tool use "will be in a preview next quarter." Chapter 4's honesty-check rubric asks how to score each claim. Which answer applies?

- A. Score all three claims at 2 — the vendor confirms coverage verbally.
- B. Each claim is binned against the chapter-4 five-bin taxonomy, and the **bin is a hard cap** on the vendor-positioning-record score. The identity and policy claims are **integration-adjacent** — the integration is a webhook; the underlying capability belongs to Okta / OPA and is scored *there*, not here (score 1 for the integration, 0 for the underlying capability). The tool-use claim is **preview / beta** — caps at 1 with an expiry date and drops to 0 if still preview at next refresh. The homepage framing "full agent governance" is **marketing-overreach** — caps at 0 against surfaces 1–3 and flagged in the vendor-positioning record. Scoring the platform for Okta's identity capability is double-counting. A platform's contribution is scored on the surfaces it ships natively (4 lifecycle, 5 oversight, 6-docs, 7-regulator-package), with any claim on surfaces 1–3 or 6-runtime treated at the hard evidence-tier cap.
- C. Score identity and policy at 2 (the vendor integrates), tool use at 1 (preview).
- D. The claims cannot be scored until the vendor's next doc refresh.

## Question 7 — Agents are not models

A ModelOp-based AI-governance platform models every agent as a type of model in its existing model registry. A reviewer proposes scoring the platform at 3 on surface 4 (lifecycle) because the registry is mature. Chapter 4 objects. Which answer best captures the chapter-4 position?

- A. The reviewer is right — a mature model registry is a mature agent registry.
- B. **Agents have delegation, tool use, planning, and multi-step state that models do not.** A platform that models an agent as a type of model loses the delegation / tool-fence / tier / scope-narrowing / deadman-state semantics the mod-305 ch 2 agent-registry schema requires. The platform is a **half-fit** on surface 4 — score cell-by-cell against the agent-entity schema, not against the model-registry maturity. In practice this means the organisation extends the registry schema to represent agents correctly (an in-house commitment the platform does not free them from), or the mapping is lossy and surface 4 scores 1–2, not 3. The same caveat applies to ModelOp, Monitaur, and IBM watsonx.governance which all grew from model-governance framings; score 2 with an explicit note on the model-vs-agent entity mismatch, not 3.
- C. The reviewer is right if the model registry supports a `type: agent` field.
- D. The platform scores 3 on surface 4 by default; the agent-specific gap is a surface-5 concern.

## Question 8 — The registry-authority invariant

A tool-broker vendor pitches that "every tool call flows through our catalog — you don't need to run your own registry anymore." The organisation's platform engineer is about to accept the pitch. Chapter 5 refuses. Which answer best captures the chapter-5 position?

- A. The pitch is correct — a single registry is cleaner than two.
- B. The invariant is **exactly one authoritative registry per tool identifier** regardless of vendor pick. The organisation's own registry is authoritative for the organisation's tools; a vendor's catalog is authoritative for the vendor's catalog entries **imported** into the organisation's registry; the organisation's gateway enforces the imported entries against the vendor's catalog at call time; when the vendor's entry diverges from the imported state (new version, new scope), the gateway denies the call and the registry is updated through the organisation's normal change-management. The invariant protects against **shadow fence construction** — a vendor's catalog running alongside the organisation's registry, with calls flowing through the vendor's path but not the organisation's gateway. The anti-pattern "The broker is our registry" is a chapter-5 call-out; so is "Vendor-version-locked tools" — the vendor silently upgrades, the gateway cannot reject, the signed-manifest discipline from mod-304 ch 3 is broken. A broker is bought for delivery convenience on commodity SaaS; it does not substitute for the registry.
- C. The pitch is fine as long as the vendor publishes a catalog API.
- D. The organisation retains its registry only for high-risk tools; the vendor's catalog is authoritative for commodity SaaS.

## Question 9 — The decision tree and its conservative shape

A matrix author writes a surface-6 (audit) row with recommendation `buy` on the strength of a vendor whose fit axis scores 2.5 and whose TCO is 60% of the hand-rolled baseline. The chapter-6 decision tree stops them. Which answer applies?

- A. 2.5 fit + 60% TCO is unambiguously buy; the tree is a formality.
- B. The chapter-6 tree terminates at **buy only when all five axes clear**: (1) a vendor scores ≥ 2 on fit in the ≥ 2 evidence tier; (2) the hand-rolled TCO on axis 4 exceeds the vendor's TCO over 3 years by more than 1.5x; (3) blast radius on runtime is not a tier-3 surface that the vendor fails to attest at the required tier (step 3 — attestation gap on runtime path is a hard blocker); (4) the lock-in cost (axis 3) is ≤ 12 engineer-months of exit effort — above 12, the tree says **hybrid**, not buy; (5) the pick does not break strategic coherence (axis 5) — a buy that forces a second registry, a second audit plane, or a second lifecycle record fails even when fit and TCO look strong. For surface 6 specifically, chapter-4 observes that no vendor ships the runtime audit plane — the AI-governance platforms store documentation only, scoring 1 on the runtime side. A `buy` decision on surface 6 runtime likely fails step 1 (fit); if the author is counting the docs side, that is a hybrid, not a buy. The tree is deliberately conservative because the organisation's exit options cost real engineer-months.
- C. The tree applies only when the fit axis is below 2; above 2 the matrix author has discretion.
- D. The tree applies to control-plane surfaces only; runtime surfaces are decided on TCO alone.

## Question 10 — Hand-rolled baselines are not free

A build-vs-buy matrix is presented with the hand-rolled baseline for each surface costed at zero FTE-months "because the engineers are already there." Chapter 6 refuses. Which answer best captures the chapter-6 position?

- A. The engineers are a sunk cost; zero is the correct baseline.
- B. The most common failure mode in build-vs-buy matrices is a **hand-rolled baseline costed at zero**. The matrix is dishonest unless the hand-rolled TCO carries engineering-maintain hours per quarter against evolving standards (OAuth 2.1 drafts, OpenID CAEP revisions, EU AI Act implementing acts), on-call rotation hours per month, assurance-cost hours per year (SOC 2 scope expansion when the component is in-scope for the organisation's own attestation), and opportunity cost of those engineers against higher-priority work. A matrix that costs hand-roll at zero biases every row to build and produces decisions the organisation cannot staff. The **conversely-dishonest shape** is costing vendor subscriptions as the whole cost of buy (ignoring integration, legal, exit, renewal risk). Both failure modes are equally dangerous. Score the baseline on the same vendor-positioning-record shape as every vendor; the "vendor" is `role:ai-agent-governance-engineer` / `team:in-house-platform` and the scores are what the organisation can build and maintain with its *current* staffing plan — not what it could do with 10 FTE it does not have.
- C. The zero-cost baseline is acceptable for surfaces 5–7 (oversight, audit, incident); runtime surfaces need a real cost.
- D. The zero-cost baseline is acceptable at the first matrix authoring; honest costs are added at the first refresh.

## Question 11 — Per-section pass/fail against attestation tier

A high-tier vendor attestation record returns scores of `3, 3, 3, 3, 1, 3` across the six chapter-7 sections — SBOM / supply chain scored 1. The aggregate mean is 2.67. The reviewer proposes passing the vendor against the high tier on the strength of the aggregate. Chapter 7 refuses. Which answer best captures the chapter-7 position?

- A. 2.67 is above the 2.0 pass threshold; the vendor passes.
- B. `pass_fail_against_tier` is **not** the aggregate — it is a **per-section threshold**. For a high-tier vendor (runtime-path), any section below 2 fails the attestation overall even if the mean is passing. A section-5 score of 1 means no SBOM / no SLSA attestation — the mod-304 ch 6 pipeline cannot verify what it does not have, and the vendor cannot be placed on the runtime path for tier-1/2 agents. The gap-remediation pathway is specific: require commitment to SLSA 2 / 3 with a timeline (conditional contract). The scoring discipline ensures a weak section is not hidden by strong ones — the anti-pattern "Collecting SOC 2 and calling it done" is exactly what the per-section rule prevents (SOC 2 is section 3, part of section 5, and not sufficient for AI-specific evaluation in section 2 or incident disclosure in section 4). Chapter 7's attestation lifecycle also makes the pass/fail load-bearing: the attestation is a contract-approval precondition, becomes an annex at signature, drives the operational-refresh cadence, and is the evidence base for data-deletion verification at exit.
- C. The vendor passes conditionally on an SBOM delivery within 90 days of signature; the attestation stands as-is in the meantime.
- D. The per-section rule applies to medium / low tiers; high-tier uses the aggregate.

---

## Answer key

1. **B.** Chapter 1 "The seven control-plane surfaces to score against" and "What marketing shipped vs what the product shipped" are the direct sources; the anti-patterns "The vendor's category name becomes our surface" and "The RFP is the rubric" name exactly the failure mode in the stem. Chapter 1's working rule ("every vendor claim is mapped to one or more of those seven surfaces before it is scored; claims that resist mapping are flagged with `<!-- needs-research -->` or scored zero") encodes the discipline.

2. **B.** Chapter 1 "What marketing shipped vs what the product shipped" is the direct source — the evidence-tier table and the explicit rule that "the rubric uses the evidence tier as a hard cap on the score." Scoring any claim higher than its evidence tier justifies is called out as the single most common failure mode of a vendor review that does not survive an auditor's follow-up.

3. **B.** Chapter 1 "Where this role's authority ends — the procurement / legal boundary" enumerates the six specific things this role does not do and names the bidirectional failure mode. The vendor-positioning record is the artefact that keeps both sides in-lane — it specifies the technical requirements and attestation obligations; procurement and legal negotiate the terms that deliver them.

4. **B.** Chapter 2 "The three sub-surfaces inside 'identity'" is the direct source — provisioning + lifecycle, runtime issuance + delegation, continuous access evaluation + NHI governance. The anti-pattern "We bought the IdP, we have agent identity" names exactly the stem's failure mode. Agent identity composes IdP issuance with the mod-302 ch 5 claim profile, the mod-305 lifecycle state, the mod-308 audit feed, and the mod-309 revocation playbook.

5. **B.** Chapter 3 "The policy-plane features the vendor rarely replaces" is the direct source — the five responsibilities (policy content, regression-fixture suite, step-up/CIBA integration, decision-log → audit-plane bridge, CAEP receiver integration) that set the floor cost of running the authorisation surface regardless of vendor pick.

6. **B.** Chapter 4 "The marketing-vs-shipped vocabulary" is the direct source — the five bins (shipped-and-documented, shipped-but-undocumented, preview/beta, integration-adjacent, marketing-overreach) and the score-cap rule per bin. The anti-pattern "The platform's connector to Okta Agent IQ gives us identity" names the double-counting specifically: the connector is scored here as integration-adjacent (1), the underlying identity capability is Okta's and is scored in chapter 2.

7. **B.** Chapter 4 "Agents are a type of model" anti-pattern and the per-vendor scoring note on ModelOp are the direct sources — agents have delegation / tool use / planning / multi-step state that models do not. Scoring cell-by-cell against the mod-305 ch 2 agent-entity schema is the discipline that surfaces the half-fit.

8. **B.** Chapter 5 "The registry-authority invariant" is the direct source — exactly one authoritative registry per tool identifier, vendor catalogs import into the registry, the gateway enforces imported entries at call time. The anti-patterns "The broker is our registry" and "Vendor-version-locked tools" bracket the failure modes.

9. **B.** Chapter 6 "The composite decision tree per surface" is the direct source — the five numbered steps and the terminal-at-buy discipline. Chapter 4's observation that AI-governance platforms do not ship the runtime audit plane (surface 6) is the specific source for the half-of-surface-6 failure mode the stem hints at.

10. **B.** Chapter 6 "The cost-model trap — treating hand-roll as free" is the direct source — the four hand-roll cost components (engineering-maintain, on-call, assurance, opportunity cost) and the reciprocal failure mode on the buy side (subscription at face value ignoring integration, legal, exit, renewal risk). The matrix-authoring workflow step 2 ("Author hand-rolled baseline records ... Be honest — a baseline that assumes 10 FTE the organisation does not have is not a baseline") names the discipline directly.

11. **B.** Chapter 7 "The attestation record — one per vendor" is the direct source — `pass_fail_against_tier` is explicitly "fail if any high-tier section < 2", and the scoring narrative "the aggregate_score is the mean of the six sections, but pass/fail for the attestation tier is not a mean — it is a per-section threshold. A high-tier vendor failing section 5 (SBOM / supply chain) fails the attestation overall, even if the mean is passing." The gap-remediation pathway in section 5 names the specific contract commitment (SLSA 2/3 with a timeline).
