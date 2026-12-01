# Shared certifications vocabulary with `ai-risk-engineer` and the wider governance function

> **This chapter answers:** the `ai-risk-engineer` (level 25) holds a different certifications portfolio than this role — BABL AI Algorithm Bias Auditor and ISO/IEC 42001 instead of AIGP and CIPP — so how do the two portfolios share a working vocabulary at the handoff surface defined in [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md), and how does the programme compose that shared vocabulary with the wider governance function (GRC, internal audit, legal, DPO) so that an agent-governance engineer at enterprise scale speaks the same language as every adjacent track?

## Why this chapter exists at all

The six objectives of this module ended with one specifically about certifications-portfolio integration: *"Operate the program's integration with the `ai-risk-engineer` certifications portfolio (BABL AI Algorithm Bias Auditor, ISO/IEC 42001) so an agent-governance engineer at enterprise scale shares vocabulary with the broader governance function."* [Chapter 7](07-certifications-portfolio.md) positioned the four core credentials for this role; this chapter positions where the portfolio ends — at the boundary with roles whose portfolios are deliberately different, and how the boundary works in practice.

A single-role reading of certifications is incomplete. Governance happens as a function, not as an individual. A governance engineer whose team-mates do not share vocabulary is a governance engineer who spends every cross-role meeting translating. A shared vocabulary is what makes the six handoff contracts from [chapters 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) and [6](06-handoff-contracts-with-platform-and-higher-tracks.md) run at low friction.

Three audiences for this chapter: the engineer in this role planning the next certification, the engineer evaluating a team hire for vocabulary coverage, the engineer briefing a new council member on what the team collectively knows.

## The `ai-risk-engineer` portfolio — what differs and why

The `ai-risk-engineer` role at level 25 holds a different core portfolio aligned to the model-side risk-measurement craft. The two credentials that matter are:

### BABL AI Algorithm Bias Auditor

[BABL AI](https://babl.ai/) offers a professional certification programme focused on algorithmic bias auditing. Scope:

- Bias measurement methodology (statistical parity, equalised odds, calibration, intersectional fairness).
- Auditing frameworks: [NIST SP 1270](https://www.nist.gov/publications/towards-standard-identifying-and-managing-bias-artificial-intelligence), regulatory shapes (NYC Local Law 144, EU AI Act Article 15, Colorado SB 24-205).
- Data provenance and representativeness for bias assessment.
- Bias-testing protocols specific to generative and agentic AI.
- Reporting shape expected by regulators, procurement, and civil-society readers.

**What it signals.** Depth in a specific methodology — algorithmic fairness / bias assessment — that is specifically where the model-side and the governance-engineering-side meet for one class of risk. The credential signals "I can design, run, and defend a bias audit that holds up to NYC LL 144 expectations and composes with the EU AI Act Article 15 'accuracy, robustness, cybersecurity' envelope."

**Why this role does not hold it by default.** Bias-audit methodology is `ai-risk-engineer` craft. An agent-governance engineer who tries to author bias audits sidelines the risk engineer and loses the handoff. Instead, this role **consumes** BABL-AI-shape output from the risk engineer through the [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) contract and composes the output into the regulatory crosswalk ([mod-311](../mod-311-regulatory-mapping-for-agents)) and the agent-governance card's `Section 5 — Incident history` where bias-finding-driven incidents land.

### ISO/IEC 42001 — the overlap credential

This is the one credential that sits on **both** portfolios. Both roles hold ISO/IEC 42001 Lead Implementer at the practitioner level; both may hold Lead Auditor at the architecture altitude. The reason: ISO/IEC 42001 is the AI Management System standard that both the model-side and the governance-engineering-side map their work into. The management-system vocabulary (Context of the Organization, Leadership, Planning, Support, Operation, Performance Evaluation, Improvement — clauses 4 through 10) is where the two roles meet.

Both credentials on both portfolios is not redundancy; it is the shared backbone that makes the handoff contract actually work. A risk-engineer-side safety-eval mapped against ISO/IEC 42001 clause 8.3 (design and development) composes directly with a governance-engineer-side certification bundle mapped against ISO/IEC 42001 clause 7.5 (documented information). Without a shared ISO/IEC 42001 reading, the two sides translate.

## The two-portfolio diagram

Mapping the credentials against the two portfolios:

| Credential | `ai-agent-governance-engineer` (this role) | `ai-risk-engineer` |
|------------|-------------------------------------------|---------------------|
| IAPP AIGP | **core** | **shared — often held** |
| IAPP CIPP/E or CIPP/US | **core** | occasional (risk engineers with privacy-adjacent domains) |
| ForHumanity IIAA | **core** | occasional (risk engineers moving toward audit altitude) |
| ISO/IEC 42001 Lead Implementer | **core** | **core** |
| ISO/IEC 42001 Lead Auditor | depth / advancement | depth / advancement |
| BABL AI Algorithm Bias Auditor | occasional (depth for bias-heavy fleets) | **core** |
| NIST AI RMF practitioner (vendor-neutral training) | **shared — baseline** | **shared — baseline** |
| OECD / ISO 23894 (AI risk management) | **shared — reading-level** | **shared — reading-level** |

Three shared credentials and two shared "reading-level" frameworks are what the two portfolios overlap on. The overlap is exactly the vocabulary the six handoff contracts rely on.

### What this means for hiring and team composition

For a team of two (governance engineer + risk engineer), the recommended overlap:

- Both hold AIGP (shared generalist vocabulary).
- Both hold ISO/IEC 42001 LI (shared management-system backbone).
- Governance engineer holds CIPP/E or CIPP/US and ForHumanity IIAA; risk engineer holds BABL AI.
- Both read-level NIST AI RMF and ISO/IEC 23894 (not necessarily credentialled, but expected to converse against the framework).

For a solo governance engineer without a risk-engineer team-mate, the portfolio has to compensate — either the engineer accepts a gap on bias-audit depth and relies on external methodology (vendor-side safety-eval, external auditor), or the engineer invests in BABL AI themselves at the cost of under-investing in CIPP or IIAA. The honest choice depends on fleet exposure.

## Where the handoff contract consumes BABL-shape output

The risk-engineer handoff from [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) names four reports the risk engineer produces: safety-eval, red-team, guardrail-effectiveness, harm-model. BABL AI methodology shape appears specifically in:

- **Safety-eval report.** Bias measurement against protected classes relevant to the fleet (age, gender, race, disability, etc.) with the statistical tests BABL AI methodology spells out. The governance engineer consumes the output; they do not re-run the tests.
- **Harm-model.** Where the harm model names a bias-mediated harm pathway, the BABL methodology's approach to representativeness and intersectional analysis anchors the measurement.
- **Risk-register row.** A bias finding that the risk engineer proposes to add to the enterprise risk register is authored in BABL-shape vocabulary (fairness metric, protected class, measurement, residual risk).

The governance engineer's job at the handoff is NOT to validate the methodology — that is risk-engineer craft. The governance engineer's job is to:

1. **Confirm the report is signed** by someone with the appropriate credential (the risk engineer themselves, or an external BABL-certified auditor the risk engineer delegated to).
2. **Confirm the report maps to the regulatory posture** — specifically to the mod-311 crosswalk cells that attach (EU AI Act Article 10 "data governance" where representativeness matters; Article 15 where accuracy / robustness composes; Colorado SB 24-205 algorithmic-discrimination assessment; NYC LL 144 bias-audit disclosure where it applies).
3. **Compose the findings into the programme artefacts** — specifically the agent card's Section 2 (scope and tier — a bias finding may re-tier), Section 3 (approval workflow — a condition may land), Section 5 (incident history — a finding may open an incident).
4. **Route unresolved methodology questions back to the risk engineer** rather than resolving them unilaterally.

An agent-governance engineer who holds BABL AI themselves can read the methodology faster, which lowers handoff friction — but they must not author bias audits from this role. The line between "read fluently" and "author" is the line between vocabulary-sharing and role-collision.

## The wider governance function — three audiences beyond the risk engineer

Beyond the risk-engineer handoff, the programme composes with three wider-function audiences whose portfolios include credentials this role does NOT hold but must *read*:

### GRC and internal audit

GRC colleagues often hold:

- **[ISACA CISA (Certified Information Systems Auditor)](https://www.isaca.org/credentialing/cisa)** — the classical IT-audit credential.
- **[ISACA CRISC (Certified in Risk and Information Systems Control)](https://www.isaca.org/credentialing/crisc)** — IT-risk management.
- **[IIA CIA (Certified Internal Auditor)](https://www.theiia.org/en/certifications/cia/)** — the global internal-audit credential.
- **ISO/IEC 27001 Lead Implementer / Auditor** — the information-security management-system sibling of ISO/IEC 42001.

**What this role must read.** The GRC vocabulary of *controls, control testing, control-effectiveness evidence, control deficiencies, management-letter comments*. The governance engineer's artefacts — the programme record, the regulatory crosswalk, the certification bundle — are consumed by GRC as controls-mapped-to-evidence. A governance engineer who cannot speak the CISA / CIA vocabulary with internal audit loses credibility at the altitude where it is most needed. AIGP and ISO/IEC 42001 LI cover most of the terminology overlap; the rest comes from reading.

**The specific overlap** is the ISO/IEC 27001 ↔ ISO/IEC 42001 mapping. The two standards share a structure (Annex SL high-level structure), so an auditor credentialled on ISO/IEC 27001 can audit ISO/IEC 42001 with modest re-training. The programme can lean on this overlap when onboarding internal audit into AI-specific auditing.

### Legal, privacy counsel, DPO

Counsel colleagues often hold:

- Their jurisdictional **Bar admission** (not a "certification" in the training-and-exam sense, but the credential that underwrites the legal-opinion authority).
- **IAPP CIPP** and **CIPM** (Certified Information Privacy Manager) and / or **CIPT** (Certified Information Privacy Technologist) — IAPP's triangle.
- **DPO-focused certifications** in jurisdictions with specific DPO regimes.
- **Sector-specific legal credentials** (financial-services, healthcare, employment).

**What this role must read.** Legal-opinion shape: the *regulatory finding* posture, the *legal privilege* envelope, the *compliance opinion* vs. *compliance claim* distinction. [Mod-311 ch 1](../mod-311-regulatory-mapping-for-agents/01-scope-and-the-legal-counsel-boundary.md) names this boundary precisely — the engineer writes the crosswalk; counsel issues the opinion. The CIPP / AIGP vocabulary overlap is deep enough that the regulatory-crosswalk handoff runs on it; the Bar-admission authority is what the crosswalk defers to on the opinion row.

**The specific overlap with the DPO** is GDPR Article 35 (DPIA) and Article 36 (prior consultation). The governance engineer contributes agent-specific DPIA additions ([mod-305 ch 8](../mod-305-agent-lifecycle-governance/08-gdpr-article-25-privacy-by-design-defaults.md)); the DPO signs. CIPP/E is the credential that makes this collaboration natural.

### Security — SecOps, DFIR, CISO organisation

Security colleagues often hold:

- **[(ISC)² CISSP](https://www.isc2.org/certifications/cissp)** — the flagship information-security credential.
- **SANS / GIAC certifications** — role-specific (GSEC, GCIH for incident handling, GCFA for forensics).
- **Cloud-security credentials** — CCSP, cloud-provider-specific.
- **Agent-specific security content is still emerging** — no equivalent flagship credential has yet established.

**What this role must read.** Incident-handling vocabulary: classification, containment, eradication, recovery, post-incident. The governance engineer's incident-response handoff from [mod-309](../mod-309-agent-incident-response) composes with SecOps' standard incident-response process at the classification and containment boundary — the agent-specific signal feeds SecOps, SecOps' containment receipts feed the programme. A CISSP-level security team-mate uses the same NIST SP 800-61 vocabulary the governance engineer learned in mod-309.

**The specific overlap with the CISO organisation** is the control-catalogue mapping. If the organisation's control catalogue is ISO/IEC 27001-based (common) or NIST SP 800-53-based (common in US federal), the governance engineer's artefacts attach to specific controls. ISO/IEC 42001 LI / LA gives the engineer the vocabulary to speak catalogue-level with the CISO office.

## The composite — a team-wide vocabulary map

A healthy team at enterprise scale has the vocabulary map laid out:

```yaml
vocabulary_coverage:
  team_members:
    - person: <engineer-name>
      role: ai-agent-governance-engineer
      vocabulary_zones:
        - AIGP (generalist AI governance)
        - CIPP/E (EU privacy law)
        - ISO/IEC 42001 LI (AI management system)
        - ForHumanity IIAA (in progress; audit methodology)
        - NIST AI RMF (reading-level)
        - OWASP LLM Top 10 / Agentic AI (practice-level)
    - person: <risk-engineer-name>
      role: ai-risk-engineer
      vocabulary_zones:
        - AIGP
        - BABL AI (bias-audit methodology)
        - ISO/IEC 42001 LI
        - NIST AI RMF (practice-level — MEASURE / MANAGE focus)
    - person: <analyst-name>
      role: ai-governance-analyst
      vocabulary_zones:
        - CIPP/E
        - NIST AI RMF (reading-level)
        - OWASP NHI Top 10 (practice-level — registry maintenance)
    - person: <legal-counsel-name>
      role: legal / privacy
      vocabulary_zones:
        - Bar admission (jurisdictional)
        - IAPP CIPP/E + CIPM
        - DPO-track (where applicable)
    - person: <internal-audit-name>
      role: internal-audit
      vocabulary_zones:
        - CISA
        - CIA
        - ISO/IEC 27001 LA (crossover to 42001)
    - person: <secops-name>
      role: security-secops
      vocabulary_zones:
        - CISSP
        - GCIH / GCFA
  coverage_summary:
    frameworks_covered_by_at_least_two:
      - NIST AI RMF
      - ISO/IEC 42001
      - OWASP LLM Top 10
    frameworks_with_single-point-of-knowledge:
      - BABL AI (risk engineer only)
      - ForHumanity IIAA (governance engineer only, in progress)
    frameworks_absent:
      - GIAC / GCFA (no in-house incident-forensics depth; handled by shared SecOps)
```

Frameworks covered by at least two team members are frameworks the team can operate without single-point-of-failure. Frameworks with single-point-of-knowledge are operational risks — if that person is unavailable, the vocabulary is unavailable. The programme-health slide ([chapter 3](03-governance-council-pre-read-one-pager-decision-log.md)) can call out single-point frameworks with planned redundancy.

## When vocabulary shortfall shows up as programme-level friction

Specific friction modes tied to vocabulary gaps:

- **GRC calls the programme's crosswalk "evidence," not "controls,"** and conversations run past each other. Vocabulary fix: both sides adopt the controls-with-evidence framing from ISO/IEC 42001 clause 8 + CISA control-testing vocabulary.
- **Counsel asks for "the DPIA" and the engineer hands the mod-311 crosswalk.** Vocabulary fix: the DPIA sits in a specific place in the lifecycle (mod-305 ch 2 intake includes DPIA-adjacent fields; mod-305 ch 8 privacy-by-design defaults), not in the crosswalk. CIPP/E on both sides makes this obvious.
- **The risk engineer's safety-eval report arrives in a shape the governance engineer cannot unpack to the crosswalk.** Vocabulary fix: the per-agent evidence contract from [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) specifies the shape BABL / NIST AI RMF MEASURE vocabulary should land in.
- **SecOps triages an incident without flagging the agent-specific signal.** Vocabulary fix: mod-309 taxonomy is shared with SecOps; incident-response integration from the agent-platform-engineer handoff ([chapter 6](06-handoff-contracts-with-platform-and-higher-tracks.md)) is where the taxonomy lands in SecOps' tooling.
- **Internal audit cannot map the programme record to their control catalogue.** Vocabulary fix: ISO/IEC 42001 LI + ISO/IEC 27001 LA overlap on both sides; the crosswalk explicitly includes the catalogue column.
- **The council's privacy-adjacent member asks a GDPR Article 22 question that the engineer handles without counsel.** Vocabulary fix: AIGP + CIPP/E on the engineer's side catches the question but the answer is escalated to counsel per the mod-311 ch 1 boundary. Shared AIGP vocabulary lets the engineer frame the escalation precisely.

## The ISO/IEC 42001 clause map — the single most load-bearing shared document

Because ISO/IEC 42001 is the one credential every adjacent role either holds or reads, the standard's clause structure is the most useful shared reference. A rough map of the clauses to this programme's artefacts:

| ISO/IEC 42001 clause | What it covers | Programme artefact it maps to |
|----------------------|----------------|-------------------------------|
| 4 Context of the Organization | Organisational context, interested parties, scope of AIMS | [Chapter 1](01-scope-and-the-program-record.md) charter scope and stakeholder RACI |
| 5 Leadership | Leadership commitment, AI policy, roles | [Chapter 2](02-program-charter-and-cadences.md) charter + RACI |
| 6 Planning | AI-risk assessment, AI objectives, planning changes | [mod-307](../mod-307-agent-risk-classification-and-deployment-tiering) tiering + risk register |
| 7 Support | Resources, competence, awareness, communication, documented information | [Chapter 7](07-certifications-portfolio.md) + [chapter 4](04-agent-governance-slice-of-model-card.md) cards |
| 8 Operation | Operational planning / control, AI-risk treatment, lifecycle | [mod-305](../mod-305-agent-lifecycle-governance) lifecycle + cadences |
| 9 Performance Evaluation | Monitoring, internal audit, management review | [mod-308](../mod-308-audit-attribution-and-action-receipts) + monthly council briefing |
| 10 Improvement | Nonconformity, continual improvement | [mod-309](../mod-309-agent-incident-response) incident + fixture back-feed |

When counsel, internal audit, GRC, or an external assessor arrives, this table is the artefact to lead with. "Clause 7.5 is covered by the agent-governance card schema from mod-312 ch 4" — one sentence that lets a credentialled reader orient instantly.

## The 12-month vocabulary-health check

The programme record has one more operational control for vocabulary: a 12-month vocabulary-health check where the roster and the team's recent cross-function friction are reviewed together. The question: "did any cross-role conversation in the last year stall on vocabulary we could have resolved with a credential or a training?" Specific signals:

- An audit finding whose remediation explicitly referenced a credential gap on the team.
- A procurement blocker whose fix included "add [credential] to the team."
- A counsel-handoff dispute that required re-translation on both sides.
- A council decision that was delayed by vocabulary mismatch.
- A hire that was declined because the team collectively could not verify the candidate's credential-shape claims.

A team with zero signals is operating cleanly; a team with multiple signals in a year has a vocabulary gap that the next refresh of [chapter 7](07-certifications-portfolio.md)'s portfolio should close. The check is annual; it appears as a programme-record review item.

## Anti-patterns

- **Portfolio defined in isolation.** A portfolio that is designed around the engineer's personal credential plans without regard to team coverage, adjacent-role vocabulary, or fleet exposure is a portfolio that is operationally miscalibrated.
- **One-credential-per-framework thinking.** "We hold ISO/IEC 42001 LI, so we're covered on ISO/IEC 42001" is dangerous — LI covers implementation; LA covers audit-side; the organisation's audit posture needs both when the ISO/IEC 42001 certification audit arrives.
- **Translating in meetings instead of credentialing.** Every cross-role meeting that ends with "I'll explain the methodology next time" is a credentialing gap the team is subsidising with time.
- **Chasing a comprehensive personal portfolio.** An engineer with eight credentials is probably under-invested in engineering craft or in the specific depth any one credential represents. [Chapter 7](07-certifications-portfolio.md)'s "four plus one overlap" is a healthy ceiling for an active engineer at this role.
- **Treating "reading-level" and "credentialled" the same on the roster.** They are different operational states. Reading-level is sufficient to converse; credentialled is sufficient to author or sign. Conflating the two over-claims capability.
- **Ignoring the ISO/IEC 42001 overlap.** It is the one credential every adjacent role either holds or reads; a programme that under-invests in 42001 vocabulary leaves cross-function friction unaddressed.
- **No vocabulary-health check.** A programme that never asks "did vocabulary gaps cost us this year" is a programme whose portfolio drifts out of alignment with the fleet's actual exposure.

## What this chapter does NOT cover

- **The four core credentials for this role** — [chapter 7](07-certifications-portfolio.md).
- **The specific handoff artefact contract with the `ai-risk-engineer`** — [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md).
- **The regulatory posture the handoff composes against** — [mod-311](../mod-311-regulatory-mapping-for-agents).

## Summary

- The `ai-risk-engineer` portfolio differs from this role's: BABL AI Algorithm Bias Auditor and ISO/IEC 42001 are its core credentials.
- ISO/IEC 42001 Lead Implementer is the one credential both roles hold — the shared management-system backbone.
- The programme consumes BABL-AI-shape output from the risk engineer through the [chapter 5](05-handoff-contracts-with-analyst-and-risk-engineer.md) contract; the governance engineer does not author bias audits.
- Three wider-function audiences beyond the risk engineer — GRC / internal audit, legal / DPO, security — each hold distinct portfolios this role must read fluently: CISA / CIA / ISO/IEC 27001 for audit, CIPP / CIPM for legal, CISSP / GIAC for security.
- The team-wide vocabulary map is an operational artefact: coverage summary, single-point-of-knowledge frameworks, planned redundancy.
- ISO/IEC 42001's clause structure is the single most load-bearing shared reference across all adjacent roles.
- A 12-month vocabulary-health check anchors the portfolio refresh against actual cross-function friction, not personal credential plans.
- The programme's integration with the wider governance function is a vocabulary problem as much as a process problem; a team that shares vocabulary at the credential level runs its six handoff contracts at low friction.

The module concludes here. The eight chapters compose into the agent-governance programme a level-30 engineer owns at team scope. Return to the [module index](README.md) to see the exercises that build the artefacts described in these chapters, and to [project-303](../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) for the capstone where this module's deliverables integrate with modules 307–311 into one regulated-use-case package.
