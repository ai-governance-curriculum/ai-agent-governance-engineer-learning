# Vendor-attestation templates aligned to OMB M-25-22

> **This chapter answers:** when the build-vs-buy matrix from [chapter 6](06-build-vs-buy-matrix-authoring.md) says buy, what does the organisation ask the vendor to attest to, in what shape, with what evidence, and how does the request map to the [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) expectations for AI acquisition in government — scaled sensibly for non-federal procurement?

## Why OMB M-25-22 is the anchor

[OMB M-25-22 (Driving Efficient Acquisition of Artificial Intelligence in Government)](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf), issued in April 2025 under Executive Order 14179 and supplemented by associated [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf) guidance, sets expectations for how federal agencies acquire AI systems — including the information agencies must obtain from vendors about the AI systems they offer. <!-- needs-research: confirm the 2026-12 reading of M-25-22 and whether specific Federal Acquisition Regulation (FAR) clauses or GSA templates have been promulgated under it; also confirm the status of OMB M-24-10 (Advancing Governance, Innovation, and Risk Management for Agency Use of Artificial Intelligence) which M-25-22 was intended to supplement / update. The regulatory surface in this space has been actively evolving through 2025-2026. -->

The memorandum is the single most useful anchor for a vendor-attestation template because:

- It is written specifically for AI-system acquisition (the use case this chapter addresses).
- It names concrete categories of information agencies should obtain (data handling, evaluation evidence, documentation, risk-management practices, incident history, change management) in explicit enough shape to translate into attestation requests.
- It is designed to compose with existing software-assurance obligations (FedRAMP, SBOM, SSDF) rather than replace them.
- It flows down into vendor behaviour that organisations outside the federal sector can and should emulate.

Even outside federal procurement, M-25-22 is a defensible baseline for what to ask any vendor on the agent-governance control plane. The organisation's own regulatory crosswalk ([mod-311](../mod-311-regulatory-mapping-for-agents)) will add EU AI Act, GDPR, and sector-specific layers on top.

## The attestation-pack structure

Every vendor attestation is a signed artefact in the vendor-positioning record. The pack has six sections aligned to the categories the module objective enumerates:

1. **Data-handling claim.** How the vendor processes, stores, retains, and transmits the organisation's data.
2. **Evaluation evidence.** What internal and third-party evaluation / testing has been performed on the vendor's product and against which standards.
3. **Security-review outputs.** External security audits, penetration tests, vulnerability-management posture, incident-response capability.
4. **Incident-history disclosure.** Prior security and AI-specific incidents, affected customers, resolution evidence.
5. **SBOM + software-supply-chain assurance.** NIST SP 800-204D-aligned pipeline evidence.
6. **Change-management discipline.** How product changes are versioned, communicated, rolled back.

Each section has a template request (what the organisation asks), an expected-evidence list (what the vendor returns), a scoring rubric (how this role scores the returned evidence), and a gap-remediation pathway (what to do when evidence falls short).

The attestation tier (from the matrix in [chapter 6](06-build-vs-buy-matrix-authoring.md)) scales what the organisation requires:

| Tier | Where it applies | Required sections | Review cadence |
|---|---|---|---|
| **High** | Vendor on runtime path (identity AS, PDP, gateway, tool broker) | All 6 sections, independent assurance preferred | Annual full refresh + out-of-cycle on any incident |
| **Medium** | Vendor in control plane (use-case registry, IGA, workflow) | Sections 1, 2, 3, 6; section 4 if available; section 5 if any code runs in-tenant | Annual review |
| **Low** | Vendor in documentation plane (evidence store, static-attestation storage) | Sections 1, 3, 6 | Biennial review, triggered on major version change |

## Section 1 — Data-handling claim

### Template request

> Describe, in GA-documented detail, how the vendor processes, stores, retains, and transmits data provided by the organisation. Include at a minimum: (a) the categories of organisation data the product processes; (b) the geographic locations where data is stored at rest and transits in flight; (c) the retention periods, including any temporary retention for diagnostics, telemetry, or model training; (d) whether any organisation data is used to train or fine-tune the vendor's models or shared with downstream providers; (e) the sub-processor / sub-service list with notification-of-change policy; (f) the data-deletion commitment on contract termination, including the deletion time window and verification method.

### Expected evidence

- A public or NDA-gated **data-processing documentation** matching the organisation's categories.
- A **sub-processor list** with URLs or an NDA-gated equivalent.
- A **data-residency statement** for each region the organisation requires.
- A **model-training exclusion statement** if the product has an ML / generative component. The organisation's agent is downstream of foundation models; vendor use of organisation data for upstream training is a material risk.
- A **data-processing agreement (DPA)** or Standard Contractual Clauses (SCCs) for EU customers — handed to legal; this role confirms the technical mapping.

### Scoring rubric

- `3`: All categories answered with current public docs or an NDA packet; sub-processor list available; model-training exclusion for generative products; DPA ships with the vendor contract.
- `2`: All categories answered but with gaps in sub-processor notification cadence, retention windows, or deletion verification.
- `1`: Partial answer; one or more categories ambiguous.
- `0`: No answer or marketing-overreach ("we respect your data" with no specifics).

### Gap-remediation pathway

- Gaps on sub-processor list → require vendor to add the organisation to a change-notification list; document the SLA.
- Gaps on model-training exclusion → require contractual carve-out; escalate to legal.
- Gaps on deletion verification → require verification evidence (deletion certificate, independent audit) at contract exit.

## Section 2 — Evaluation evidence

### Template request

> Provide evidence of internal and independent evaluation of the product against industry standards and against the product's own operating claims. Include at a minimum: (a) the product's own evaluation harness and typical evaluation cadence; (b) independent red-team evaluations if any; (c) third-party assurance reports relevant to the product's category (SOC 2 Type II, ISO 27001, FedRAMP, StateRAMP, CSA STAR, FedRAMP High for federal procurement); (d) NIST AI RMF alignment claims with the specific NIST AI RMF 1.0 / GenAI Profile functions covered and the evidence mapping; (e) any EU AI Act conformity-assessment outputs if the vendor operates as a provider in the Union; (f) the testing regime against OWASP Agentic AI, OWASP LLM Top 10, and MITRE ATLAS threat classes applicable to the vendor's surface.

### Expected evidence

- **Assurance reports**: SOC 2 Type II, ISO 27001, FedRAMP ATO (if applicable), DORA ICT third-party-risk evidence (for EU financial), dated and current.
- **AI-specific evaluation**: red-team report, adversarial-robustness testing results, if applicable (for a product that embeds models or guardrails).
- **Standards-mapping documents**: NIST AI RMF cell-by-cell mapping, EU AI Act article mapping (if provider), ISO/IEC 42001 clause mapping.
- **OWASP / ATLAS coverage statement**: specific threats mitigated at the vendor's layer, specific threats the vendor explicitly leaves to the organisation.

### Scoring rubric

- `3`: Current (within 12 months) third-party assurance; detailed AI-specific red-team and testing evidence; standards-mapping documents at cell / clause level; OWASP coverage explicit.
- `2`: Current assurance + partial AI-specific evidence + high-level standards mapping.
- `1`: Assurance only, AI-specific evaluation ambiguous.
- `0`: No current assurance or marketing-only ("industry-leading security").

### Gap-remediation pathway

- Lapsed SOC 2 → require commitment to renewal within 6 months; conditional contract.
- Missing AI-specific evaluation → require vendor-supplied test plan and schedule for a first-year red-team; make renewal conditional on results.
- Missing standards mapping → the organisation authors the mapping and shares with the vendor for confirmation; the vendor-signed confirmation becomes the attestation.

## Section 3 — Security-review outputs

### Template request

> Describe the vendor's security-review and vulnerability-management posture: (a) threat model for the product; (b) penetration-test results from the most recent 24 months (summary and remediation status for critical / high findings); (c) vulnerability-management policy including mean-time-to-patch targets by severity; (d) product-security incident response plan including notification windows; (e) cryptographic-material management (KMS, HSM, key rotation); (f) identity-and-access-management posture within the vendor's own operations (NHI inventory, access-review cadence, separation of duties on production access).

### Expected evidence

- **Penetration-test summary** (independent testers; NDA-gated detail).
- **Vulnerability-management policy** with MTTR targets by severity.
- **Vendor's internal CSIRT capability**: documented IR plan, 24/7 coverage statement, PagerDuty / ServiceNow / equivalent.
- **Cryptographic-material statement**: KMS used, HSM deployment (if applicable), key-rotation cadence, FIPS 140-2 / 140-3 validation if applicable.
- **Vendor's NHI posture**: a vendor that governs other organisations' agents should have its own NHI inventory in order.

### Scoring rubric

- `3`: Recent (12 months) penetration-test with remediation evidence; MTTR data; mature CSIRT; FIPS-validated crypto if claimed; vendor-side NHI governance documented.
- `2`: Penetration-test and vuln-management mature; some evidence gaps.
- `1`: Policies exist; evidence sparse.
- `0`: No current penetration-test or no policy.

### Gap-remediation pathway

- Missing penetration-test → require commitment + date; conditional contract.
- No CSIRT → require 24/7 contact + notification SLA aligned to the organisation's incident SLAs ([mod-309](../mod-309-agent-incident-response)).
- No vendor-side NHI posture → raise as a flag; a vendor that cannot govern its own NHI is not a credible overlay for yours.

## Section 4 — Incident-history disclosure

### Template request

> Disclose prior security and AI-specific incidents involving the product in the past 36 months. Include at a minimum: (a) incident summary, affected customers, data categories exposed; (b) detection and notification timeline; (c) root cause and remediation evidence; (d) regulator notifications filed (CISA, EU national CSIRTs, state attorneys general, EU AI Office, data-protection authorities); (e) AI-specific incidents including prompt-injection, agent hijack, model-extraction, or supply-chain compromise if the product has an AI surface.

### Expected evidence

- **CVE list** for the product.
- **Material-incident disclosure** per the vendor's own policy (publicly-traded vendors have SEC Item 1.05 of Form 8-K disclosure obligations <!-- needs-research: confirm 2026-12 Form 8-K Item 1.05 rule-making state; the SEC cybersecurity-disclosure rule may have been updated. -->).
- **Post-incident report** samples where available.
- **Regulatory-notification record** where applicable.

### Scoring rubric

- `3`: Honest disclosure with incident records and remediation evidence.
- `2`: Discloses CVEs; material incidents disclosed in general shape.
- `1`: Only the public CVE list; no narrative on incidents.
- `0`: Refuses to disclose or claims "no incidents" (near-impossible for any vendor of scale over 36 months — refusal is usually ignorance or evasion).

### Gap-remediation pathway

- Refusal to disclose → cold water on the buy decision; escalate.
- Material undisclosed incident surfaces later → contract-termination trigger; the attestation is load-bearing.

## Section 5 — SBOM and software-supply-chain assurance

### Template request

> Provide the software bill of materials (SBOM) for the product in [CycloneDX](https://cyclonedx.org/) or [SPDX](https://spdx.dev/) format. Describe the software-supply-chain assurance posture aligned to [NIST SP 800-204D](https://csrc.nist.gov/pubs/sp/800/204/d/final) and the [Secure Software Development Framework (SSDF, NIST SP 800-218)](https://csrc.nist.gov/pubs/sp/800/218/final). Include at a minimum: (a) SBOM per release; (b) SLSA build-provenance attestation (target SLSA level); (c) in-toto attestation for critical build steps; (d) container-image signing (Sigstore / Notary / equivalent); (e) third-party-component vulnerability tracking and patch cadence; (f) [Executive Order 14028](https://www.whitehouse.gov/briefing-room/presidential-actions/2021/05/12/executive-order-on-improving-the-nations-cybersecurity/)-aligned self-attestation under the [Secure Software Development Attestation Form](https://www.cisa.gov/secure-software-attestation-form).

### Expected evidence

- SBOM in CycloneDX or SPDX for the GA-reviewed version, with refresh cadence.
- SLSA attestation at a documented level (SLSA 2 is a floor for runtime-path vendors; SLSA 3 for critical surfaces).
- Signed containers verifiable against a public key or public transparency log.
- Vulnerability-tracking policy + current KEV coverage ([CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)).
- Completed CISA Secure Software Development Attestation Form, if applicable (US federal baseline). <!-- needs-research: confirm 2026-12 status of the CISA attestation form and the specific EO / FAR clauses driving its use. -->

### Scoring rubric

- `3`: SBOM shipped with release; SLSA 3+ attestation; signed containers; KEV coverage current; attestation form complete.
- `2`: SBOM shipped; SLSA 2; signed containers; KEV coverage current.
- `1`: SBOM on request; no SLSA attestation.
- `0`: No SBOM, no provenance.

### Gap-remediation pathway

- Missing SBOM → do not place the product on the runtime path for tier-1/2 agents. The [mod-304 ch 6](../mod-304-tool-use-and-mcp-governance/06-tool-supply-chain-governance-sp-800-204d.md) pipeline cannot verify what it does not have.
- SLSA level below floor → require commitment to SLSA 2 / 3 with timeline.

## Section 6 — Change-management discipline

### Template request

> Describe product change-management: (a) semantic versioning policy; (b) release cadence; (c) breaking-change communication SLA; (d) deprecation policy for removed features; (e) rollback capability; (f) customer-facing changelog and version-pinning options; (g) back-port policy for security fixes to prior supported versions; (h) approval workflow for in-tenant updates (does the organisation get to approve the version?).

### Expected evidence

- A **changelog** with SemVer history.
- A **release-cadence document** and the breaking-change notice SLA.
- A **version-pinning** mechanism (contractually and technically) — organisations on the runtime path need to know the exact version serving a given tier.
- An **in-tenant-update policy** — critical for runtime-path products where silent vendor-side updates break the mod-304 signed-manifest discipline.

### Scoring rubric

- `3`: SemVer + changelog + breaking-change SLA ≥ 90 days + version pinning available + in-tenant updates require customer approval.
- `2`: SemVer + changelog + breaking-change SLA; in-tenant updates on vendor schedule with notice.
- `1`: Changelog exists; vendor controls update cadence unilaterally.
- `0`: Silent updates, no breaking-change notice, no pinning.

### Gap-remediation pathway

- Silent updates on runtime path → hard stop. The [mod-304 ch 3](../mod-304-tool-use-and-mcp-governance/03-enterprise-mcp-server-registry.md) signed-manifest discipline requires the pinned version to be the enforced version. A vendor that updates silently bypasses this control.

## The attestation record — one per vendor

The output artefact:

```yaml
vendor_attestation_record:
  record_id: var-okta-agent-iq-2026-12
  schema_version: "aicg.var/1"
  vpr_ref: vpr-okta-agent-iq-2026-12         # back-ref to the vendor-positioning record
  attestation_tier: high                      # high | medium | low
  reviewer: role:ai-agent-governance-engineer
  reviewer_name: <engineer-name>
  review_date: 2026-12-01
  next_review_due: 2027-12-01
  sections:
    - section: data_handling
      score: 2
      evidence_refs:
        - <url to vendor DPA>
        - <url to sub-processor list>
      gaps:
        - "Model-training exclusion missing for generative features"
      gap_remediation:
        - "Contractual carve-out drafted by legal, under negotiation"
    - section: evaluation_evidence
      score: 3
      evidence_refs:
        - <url to SOC 2 Type II report>
        - <url to vendor NIST AI RMF mapping>
      gaps: []
      gap_remediation: []
    # ...sections 3–6...
  aggregate_score: 2.5
  pass_fail_against_tier: pass                # fail if any high-tier section < 2
  signature:
    alg: ES256
    kid: aicg-var-2026-11
    value: <sig>
```

The aggregate_score is the mean of the six sections, but **pass/fail** for the attestation tier is not a mean — it is a per-section threshold. A high-tier vendor failing section 5 (SBOM / supply chain) fails the attestation overall, even if the mean is passing. The scoring ensures a weak section is not hidden by strong ones.

## OMB M-25-22 compliance mapping (federal context)

For federal procurement under M-25-22, the attestation pack maps to the memorandum's AI-acquisition requirements. The specific mapping that should be present in the attestation cover letter:

<!-- needs-research: confirm the 2026-12 reading of M-25-22's section-by-section AI-acquisition requirements. A 2025 draft outlined the following cluster; confirm the finalised memo and any FAR clauses promulgated under it. -->

| M-25-22 expectation (summary) | Covered by |
|---|---|
| Vendor discloses intended uses and known limitations of the AI system | Section 2 — evaluation evidence (coverage statement) |
| Vendor provides evaluation evidence relevant to the government use case | Section 2 — evaluation evidence |
| Vendor provides documentation sufficient for the agency to understand the AI system (model cards, data sheets, system cards) | Section 2 + section 6 (change-management + documentation) |
| Vendor discloses data-handling, including training-data provenance where applicable | Section 1 — data handling |
| Vendor provides risk-management posture aligned to NIST AI RMF | Section 2 — NIST AI RMF cell mapping |
| Vendor discloses prior incidents affecting the product | Section 4 — incident history |
| Vendor meets federal software-supply-chain requirements including SBOM and secure-software-development attestation | Section 5 — SBOM + supply chain |
| Vendor maintains change-management discipline that supports federal operational requirements | Section 6 — change management |

Federal procurement composes this attestation pack with FedRAMP authorisation, ATO workflow, and agency-specific SELC gates. Non-federal customers compose the pack with their own regulatory crosswalk from [mod-311](../mod-311-regulatory-mapping-for-agents).

## The attestation lifecycle

- **Pre-contract.** The attestation request goes out with the RFP; vendor responses populate the sections. The signed attestation record is a contract-approval precondition.
- **At contract signature.** The attestation becomes an annex to the contract; material changes to the attestation require vendor notification (the contract's notification clause is where legal operationalises this).
- **During operation.** The attestation is refreshed on tier cadence; vendor announcements (new SOC 2, lapsed cert, incident, SLSA level change) trigger out-of-cycle review.
- **At renewal.** The attestation is refreshed in full; renewal is conditional on the pack still passing.
- **At termination / exit.** The attestation's section 1 (data handling) is the evidence for the organisation's data-deletion verification at exit.

A vendor whose attestation record is not maintained is effectively running the organisation's agent-governance on expired evidence. The CI gate on vendor-positioning records ([chapter 1](01-scope-and-the-procurement-legal-boundary.md)) extends to attestation records; a stale attestation fails the governance dashboard.

## Anti-patterns specific to attestation

- **Collecting SOC 2 and calling it done.** SOC 2 is section 3, part of section 5, and not sufficient for the AI-specific evaluation (section 2) or the incident disclosure (section 4). Treat SOC 2 as one input, not the whole attestation.
- **Accepting vendor-authored NIST AI RMF mapping at face value.** The mapping is the vendor's self-assessment; the organisation reviews it against actual evidence. A vendor mapping with no cell-level evidence is a document, not an attestation.
- **Skipping section 4 (incident history) to avoid awkward conversations.** The absence of a vendor incident over 36 months is far more suspicious than a disclosed-and-remediated incident. The attestation surfaces incidents; the governance decision incorporates them.
- **No gap-remediation pathway.** An attestation review that identifies gaps but names no remediation pathway is a record of concern, not a control. Every section's gaps list has a pathway or an explicit acceptance.
- **High-tier attestation on marketing evidence.** A vendor with no SOC 2 and no SBOM scoring high because of the vendor's own confidence is a procurement failure. The evidence tier from [chapter 1](01-scope-and-the-procurement-legal-boundary.md) caps section scores.
- **No change-trigger refresh.** An attestation signed in year 1 and never refreshed is a stale record. Vendor announcements (new product tier, new sub-processor, new incident) trigger out-of-cycle refresh.
- **Technical review bleeding into contract terms.** The attestation record documents gaps; contract clauses (indemnity cap, SLA credits, exit windows) are negotiated by legal and procurement from the gaps. This role does not negotiate the clauses; it hands over the gaps.

## A worked attestation — hypothetical

Vendor: a tool-broker on the runtime path (tier: high). The attestation pack returns:

- **Section 1 (data handling).** Score 2. Sub-processor list public but no change-notification SLA; model-training exclusion documented. Gap: SLA. Pathway: contractual clause requiring 30-day notice.
- **Section 2 (evaluation).** Score 3. Current SOC 2 Type II, ISO 27001; NIST AI RMF mapping at cell level; OWASP coverage statement explicit.
- **Section 3 (security review).** Score 2. Penetration test from 10 months ago with remediation evidence; MTTR data; CSIRT 24/7; crypto FIPS 140-3 validated. Gap: no vendor-side NHI inventory documented — flag.
- **Section 4 (incident history).** Score 3. Two CVEs disclosed and remediated in last 36 months, both with post-incident reports.
- **Section 5 (SBOM / supply chain).** Score 2. SBOM in CycloneDX per release; SLSA 2 (not yet SLSA 3). Gap: SLSA target. Pathway: vendor commits to SLSA 3 by year 2.
- **Section 6 (change management).** Score 3. SemVer + changelog + 180-day breaking-change notice + customer-approved in-tenant updates.

Aggregate score 2.5; pass against high tier (no section below 2). The attestation annex to the contract carries: the sub-processor change SLA, the SLSA 3 commitment, the NHI-inventory remediation (flagged to legal).

The attestation record is signed, handed to procurement, attached to the contract. At the 12-month review, SLSA 3 and NHI inventory are re-scored.

## What this chapter does NOT cover

- **The vendor evaluation that produced the attestation-tier assignment** — [chapters 2–5](02-identity-side-vendor-landscape.md).
- **The matrix that drives the attestation requirement per surface** — [chapter 6](06-build-vs-buy-matrix-authoring.md).
- **The regulatory crosswalk that composes with the attestation** (GDPR Article 28 flow-down, EU AI Act provider obligations, sector-specific overlays) — [mod-311](../mod-311-regulatory-mapping-for-agents).
- **The programme cadence that runs attestation refresh** — [mod-312](../mod-312-cross-functional-agent-governance-program).
- **Legal clauses negotiated from the attestation gaps** — procurement + legal territory.

## Summary

- Every buy decision from [chapter 6](06-build-vs-buy-matrix-authoring.md) produces an attestation record in a six-section shape: data handling, evaluation evidence, security review, incident history, SBOM / supply chain, change management.
- Attestation tier (high / medium / low) scales the required sections, the required evidence depth, and the review cadence.
- [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf) is the anchor for federal procurement; non-federal customers use it as a baseline and compose sector regulation on top.
- The pass/fail against tier is per-section (minimum threshold), not aggregate — a strong section does not rescue a weak one.
- Attestation lifecycle: pre-contract review, contract annex, operational refresh on cadence + trigger, renewal gate, exit verification.
- The role authors the attestation pack and names the gaps; legal negotiates the contract clauses that close them.

Continue to the [exercises](exercises/) — particularly [exercise-05 (vendor attestation template drill)](exercises/exercise-05-vendor-attestation-template-drill.md) — to practise authoring a full attestation pack against a candidate vendor.
