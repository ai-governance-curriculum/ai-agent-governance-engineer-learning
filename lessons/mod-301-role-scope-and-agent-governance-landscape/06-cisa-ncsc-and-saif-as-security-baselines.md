# CISA/NCSC and SAIF as security baselines — and where the agent-governance gap sits

> **This chapter answers:** when the AI-security team hands you [CISA + NCSC Guidelines for Secure AI System Development](https://www.cisa.gov/resources-tools/resources/guidelines-secure-ai-system-development) and [Google SAIF](https://safety.google/cybersecurity-advancements/saif/) and says "this is our baseline," what does that baseline cover, what does it *not* cover, and where does the agent-governance-specific work close the gap?

## Why security baselines are a necessary but not sufficient input

NIST AI RMF is risk management. ISO/IEC 42001 is management-system compliance. Regulation is externally imposed obligation. **Security baselines** are the fourth coordinate — the opinionated, practitioner-authored, cross-industry consensus on what "building and operating AI safely from a security perspective" looks like.

For an agent control-plane engineer, two baselines are canonical reading:

1. **CISA + NCSC Guidelines for Secure AI System Development** (joint publication by the US Cybersecurity and Infrastructure Security Agency and the UK National Cyber Security Centre, co-signed by security agencies of ~20 countries).
2. **Google SAIF (Secure AI Framework)** and its agent-security extension ([An Introduction to Google's Approach for Secure AI Agents](https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/)).

Both are opinionated, actionable, practitioner-first, and intersect with the control-plane surfaces from chapter 02. Both also have gaps when the system is autonomous — gaps the agent-governance engineer closes. This chapter walks both and names the gaps.

## CISA + NCSC Guidelines for Secure AI System Development

The [CISA + NCSC Guidelines](https://www.cisa.gov/resources-tools/resources/guidelines-secure-ai-system-development) are a short, public document (co-published 2023-11) organised around the AI system lifecycle:

- **Secure design** — threat modelling, security trade-offs in system design, personnel.
- **Secure development** — supply chain security, secure development environments, documentation, technical debt.
- **Secure deployment** — infrastructure protection, continuous model protection, release responsibility.
- **Secure operation and maintenance** — logging and monitoring, update management, information sharing.

### Where it maps to the six surfaces cleanly

- **Secure design → Surfaces 1 and 2.** Threat model the identity + authorization surfaces, document security trade-offs (e.g., "we chose client-credentials over mTLS for internal-only agents because the mTLS platform is not yet available; mitigation is network-level segmentation").
- **Secure development → Surface 3.** Supply chain security for the tools the agent reaches for; NIST SP 800-204D is directly compatible.
- **Secure deployment → Surfaces 1 and 4.** Credential handling, lifecycle at deployment, release responsibility.
- **Secure operation → Surfaces 5 and 6.** Logging, monitoring, oversight, incident, update management.

### Where it is thin for agents

The Guidelines are **model-centric**. They treat the "AI system" as largely a model and its data pipelines. Agents extend the system into:

- **A dynamic tool catalog** — the tool set can grow and shrink, with each addition being a potential supply-chain entry point. The Guidelines' supply-chain treatment assumes a slower-moving dependency set.
- **A delegation chain** — when agent A calls agent B, the identity of the originating user has to propagate. The Guidelines' identity treatment assumes service-to-service calls with static identity.
- **A context-ingestion surface** — the agent's context (retrieved documents, email, calendar, web) is itself an attack surface via indirect prompt injection. The Guidelines touch on prompt injection but do not elaborate the context-ingestion surface as a first-class attack surface.
- **An approval-gate layer** — the Guidelines do not prescribe oversight primitives; the "human-in-the-loop" idea is referenced but not operationalised.
- **An action-receipt and reproduction-bundle layer** — the Guidelines' logging treatment is standard-grade (log the important things), not action-receipt-grade (bind every mutating action to its causal chain).

Each of these gaps is a module in this curriculum (mod-302, mod-303, mod-304, mod-306, mod-308). The Guidelines are a **good baseline** — not a sufficient one.

### A compact reading rule

When you read a CISA + NCSC recommendation, ask:

- Which of the six surfaces does this recommendation primarily address?
- Does the recommendation still hold when the system is autonomous (agent) rather than semi-static (model + pipelines)?
- If yes, adopt as-is.
- If partially, extend the recommendation into an agent-specific variant and ship the variant as the artifact.

## Google SAIF

The [Secure AI Framework (SAIF)](https://safety.google/cybersecurity-advancements/saif/) is Google's opinionated framework for securing AI systems. SAIF organises the problem into **six core elements** (framing paraphrased from the public SAIF materials; the exact naming has evolved across published iterations):

- Expand strong security foundations to the AI ecosystem.
- Extend detection and response to bring AI into an organisation's threat universe.
- Automate defenses to keep pace with existing and new threats.
- Harmonise platform-level controls to ensure consistent security across the organisation.
- Adapt controls to adjust mitigations and create faster feedback loops for AI deployment.
- Contextualise AI system risks in surrounding business processes.

### Where it maps to the six surfaces

- **Strong security foundations** → surface 1 (identity).
- **Detection and response in AI** → surface 6 (audit / incident).
- **Automate defenses** → surface 2 (authorization — policy-as-code is the direct instantiation) and surface 3 (tool gateway denies).
- **Harmonise platform-level controls** → surface 4 (lifecycle, platform-engineer boundary).
- **Adapt controls** → surface 6 (regression-fixture back-feed; feedback loop into policy).
- **Contextualise AI system risks** → surfaces 4 and 5 (impact-assessment and oversight).

SAIF is particularly useful because it explicitly frames AI security as a **platform problem**: controls should be harmonised across the AI deployments, not re-invented per agent. That framing supports the agent-governance engineer's instinct to ship *reusable* artifacts (policy bundles, identity profiles, audit schemas) rather than one-off agent-specific configurations.

### SAIF's agent-security addendum

Google's [An Introduction to Google's Approach for Secure AI Agents](https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/) extends the SAIF framing to agents specifically. The paper articulates a **defence-in-depth** model for agents built around three principles (as framed in the paper):

1. **Agents must have well-defined human controllers.**
2. **Agents' powers must have limitations.**
3. **Agents' actions and planning must be observable.**

These three principles map directly onto this curriculum:

- *Well-defined human controllers* → surfaces 1 and 5 (identity attribution and oversight) — mod-302, mod-306.
- *Limited powers* → surfaces 2 and 3 (authorization and tool-use scope) — mod-303, mod-304.
- *Observable actions and planning* → surfaces 5 and 6 (oversight and audit) — mod-306, mod-308.

The paper also articulates a **hybrid defence** combining:

- **Deterministic controls** (policy enforcement, tool allow-lists, action schemas) — this role's authoring territory.
- **Reasoning-based defences** (LLM-judge reviewers, chain-of-thought inspection) — the `ai-risk-engineer` and `ai-eval-engineer` territory, consumed by this role via the policy decision inputs.

The useful discipline: **deterministic controls carry the regulator-facing load**; reasoning-based defences are *valuable but probabilistic* and should not be the only control for a high-blast-radius action.

### Where SAIF is thin for a deployer-side agent-governance engineer

SAIF is authored from a **frontier-provider** perspective — Google trains models, builds the agent frameworks, and ships them to third parties. A deployer-side agent-governance engineer at a non-frontier enterprise operates from a different vantage:

- The SAIF emphasis on model security (guarding weights, model inversion) is often not actionable at the deployer altitude; the model is consumed via API.
- The SAIF emphasis on cross-deployment harmonisation assumes a mature AI platform; the deployer may be at an earlier maturity stage.
- The "strong security foundations" element assumes an identity platform with workload attestation and non-human identity support; many deployer environments are still catching up on NHI.

This does not undermine SAIF as a baseline — it is still the right reference. It does mean the deployer-side agent-governance engineer has to **interpret** SAIF for their own altitude, rather than copy-adopt it wholesale.

## Composing the two baselines with the control plane

A compact, composable reading:

- Start with **SAIF's three agent principles** (controller, limits, observability) as the one-sentence frame.
- Use **CISA + NCSC** as the lifecycle backbone (design → develop → deploy → operate) for your program plan.
- For each lifecycle stage, identify which of the six surfaces are load-bearing.
- For each surface, write the engineering deliverable that satisfies both the baseline *and* the agent-specific extension.
- Cross-walk to NIST AI RMF (chapter 03) and ISO/IEC 42001 (chapter 04) subcategories so the artifact lands against the auditable frames too.

## The agent-specific control gaps the baselines do not fully close

Explicitly enumerated, the gaps this role closes on top of CISA + NCSC and SAIF:

### Gap 1 — Non-human identity assurance for autonomous agents

Neither baseline prescribes:

- OAuth 2.1 flow selection per agent autonomy mode.
- Sender-constraint (DPoP / mTLS) as a default for agent credentials.
- Dynamic Client Registration to scale agent fleets.
- SPIFFE / SPIRE workload attestation as a complement to IdP identity.
- NIST SP 800-63 assurance mapping for agent credentials.

Closed by: mod-302.

### Gap 2 — Fine-grained, policy-as-code authorization with regression

Baselines reference least privilege and tool allow-lists. They do not prescribe:

- OPA / Cedar / OpenFGA policy-engine selection.
- RBAC vs. ABAC vs. ReBAC vs. capability model.
- Request-time expressivity via RFC 9396 Rich Authorization Requests.
- Step-up (RFC 9470) and continuous evaluation (CAEP / SSF).
- A regression suite for policy changes.

Closed by: mod-303.

### Gap 3 — MCP server lifecycle and A2A identity propagation

Baselines touch on supply chain but not:

- MCP server approval workflow and registry.
- MCP authorization profile per server.
- Consent-receipt capture.
- A2A agent-to-agent identity-chain propagation.
- Agent-SDK governance review per framework.

Closed by: mod-304.

### Gap 4 — Agent lifecycle discipline

Baselines cover release and update management. They do not fully specify:

- ISO/IEC 42005-shape intake with technical sections.
- Certification / attestation gates with named sign-off.
- SCIM 2.0 provisioning for agent principals.
- Credential rotation discipline specific to non-human identity.
- Decommission runbooks that honour audit and consent retention.

Closed by: mod-305.

### Gap 5 — Operationalised HITL / consent / delegation

Baselines reference human-in-the-loop in principle. They do not specify:

- Token Exchange + Step-Up + CIBA composition for approval gates.
- Dual-control and override-hierarchy design.
- Deadman and kill-switch design with tool-gateway propagation.
- Framework-interrupt review and profile.

Closed by: mod-306.

### Gap 6 — Risk classification and deployment tiering

Baselines reference "risk" broadly. They do not prescribe:

- A four-axis (capability × blast-radius × autonomy × data) classification.
- RSP / Preparedness / FSF-shape tiering adapted to enterprise.
- Tier-based control profiles.

Closed by: mod-307.

### Gap 7 — Action-receipt and reproduction-bundle authoring

Baselines reference logging and monitoring. They do not prescribe:

- OpenTelemetry-GenAI event schema + agent-specific extensions.
- Action-receipt authoring (model version + prompt hash + tool-output chain + policy decision ID + consent-receipt ID + delegation chain).
- Reproduction-bundle format.
- Immutable audit log alignment with EU AI Act Article 72.

Closed by: mod-308.

### Gap 8 — Agent-specific incident playbooks and regression back-feed

Baselines reference incident handling. They do not specify:

- Agent-specific triage shapes (jailbreak-mediated tool abuse, exfiltration via chain, unauthorised action chain, tool-supply-chain compromise).
- Near-real-time revocation via CAEP / SSF.
- RCA via audit-receipt diff.
- EU AI Act Article 73 packaging.
- Regression-fixture back-feed into the policy regression suite.

Closed by: mod-309.

## OWASP as the complementary threat taxonomy

A security-baseline chapter should not close without naming OWASP. The baselines above tell you what to *build*; OWASP tells you what to *defend against*. Three OWASP projects are load-bearing for agents:

- [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — prompt injection, insecure output handling, training-data poisoning, model DoS, supply chain, sensitive information disclosure, insecure plugin design, excessive agency, overreliance, model theft. "Excessive agency" (LLM08 in the 2025 iteration, numbering can shift across versions) is the explicit agent entry.
- [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) — specifically agent-shaped threats.
- [OWASP Non-Human Identities Top 10 (2025)](https://owasp.org/www-project-non-human-identities-top-10/) — covers the identity surface's dominant failure modes (improper offboarding, over-privileged service accounts, long-lived credentials, etc.).

These are *test oracles* — when you ship an agent control-plane artifact, the OWASP taxonomies are the things you probe it against. mod-302, mod-303, mod-304, and mod-307 each use the relevant OWASP list as the acceptance taxonomy.

## Summary

- **CISA + NCSC Guidelines** give a lifecycle-organised security baseline (design → develop → deploy → operate). They are model-centric and thin on agent-specific surfaces.
- **Google SAIF** gives a platform-organised security baseline with six elements. Its **agent-security addendum** articulates three principles: well-defined human controllers, limited powers, observable actions and planning.
- Both baselines map onto the six control-plane surfaces from chapter 02 but do not fully specify them.
- The **eight agent-specific gaps** this role closes correspond to mod-302 through mod-309.
- **OWASP** (Top 10 for LLM Applications, Agentic AI Threats and Mitigations, Non-Human Identities Top 10) is the complementary threat taxonomy — baselines tell you what to *build*, OWASP tells you what to *defend against*.
- The clean mental frame: *SAIF three principles → CISA + NCSC lifecycle backbone → six surfaces → agent-specific module deliverables → OWASP as the test oracle.*

Chapter 07 closes the module by making all of the above operational — the engagement contract between this role and the specific peer roles on the ladder.
