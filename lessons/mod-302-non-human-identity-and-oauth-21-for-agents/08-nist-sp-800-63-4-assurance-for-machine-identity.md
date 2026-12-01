# NIST SP 800-63-4 assurance for machine identity

> **This chapter answers:** when a regulator or auditor asks "at what assurance level does your agent prove its identity, authenticate, and federate," what framework do you answer in — and how do you adapt that framework (originally written for human identity) to a non-human principal acting under delegated authority?

## The problem the chapter solves

A production agent incident gets a regulator's attention. The regulator asks, in order:

- "Who did this action?"
- "What was the assurance that it was that principal and not an impostor?"
- "What was the assurance that the human they claim to be acting for actually authorised this?"

Chapters 1–7 built the engineering primitives that answer those questions. This chapter gives you the **vocabulary** regulators use to ask them: the NIST SP 800-63 digital-identity assurance model, which every US federal regulator (and, by reference, many enterprise auditors) treats as the common reference.

The current revision is [NIST SP 800-63-4 (Digital Identity Guidelines)](https://pages.nist.gov/800-63-4/), covering four companion volumes:

- **[SP 800-63-4 (main)](https://pages.nist.gov/800-63-4/sp800-63.html)** — overall framework and assurance ladders.
- **[SP 800-63A-4](https://pages.nist.gov/800-63-4/sp800-63a.html)** — identity proofing and enrollment (IAL).
- **[SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)** — authentication and authenticator management (AAL).
- **[SP 800-63C-4](https://pages.nist.gov/800-63-4/sp800-63c.html)** — federation and assertions (FAL).

Read 800-63-4 cover-to-cover once; thereafter work from the three sub-volumes as reference.

## The three assurance ladders, briefly

NIST SP 800-63-4 defines three independent assurance ladders:

### IAL (Identity Assurance Level) — "how do we know who you are?"

- **IAL1** — Self-asserted. No proofing; the identity is just whatever the subject claimed.
- **IAL2** — Remote or in-person identity proofing. One strong piece of evidence (passport, driver's license) validated and confirmed through records.
- **IAL3** — In-person or supervised remote proofing with cryptographic verification of evidence.

### AAL (Authentication Assurance Level) — "how strongly did you prove you are that principal just now?"

- **AAL1** — Single-factor authentication (something you know, OR have, OR are). Password alone is AAL1.
- **AAL2** — Two-factor authentication with cryptographic authenticator; replay-resistant.
- **AAL3** — Hardware-based cryptographic authenticator, verifier-impersonation resistance, phishing-resistance.

### FAL (Federation Assurance Level) — "how strongly do we trust the assertion a third party made about you?"

- **FAL1** — Bearer assertion (e.g., a signed SAML or OIDC token).
- **FAL2** — Assertion protected by a cryptographic key the RP (relying party) can verify; audience-restricted; tamper-resistant.
- **FAL3** — Assertion is sender-constrained (holder-of-key), so only the party holding the correct private key can present it.

The three ladders compose — a system's assurance claim is a triple like "IAL2 / AAL2 / FAL2."

## Why human-identity assurance doesn't map cleanly to agents

Agents are *not humans*. They have:

- **No face to proof.** IAL is originally about linking a claimed identity to a real-world person through identity evidence. Agents do not have driver's licenses.
- **No "something you are."** AAL biometric factors are meaningless.
- **Potentially no fixed "subject" over time.** An agent instance's SPIFFE ID is bound to a workload selector, not a durable human identity.

Three ways to adapt the ladders to non-human principals, each with specific caveats.

## Adapting IAL to non-human identity

IAL for a human is "identity proofing": establishing with evidence that the claimed identity corresponds to a real person. For an agent, the analogous question is: *what is the quality of the enrollment process that bound this agent's governance identity to its cryptographic credential?*

A practical IAL-equivalent ladder for agents, proposed by this role:

| Agent IAL | What it means | Typical implementation |
|---|---|---|
| **AIL1** — self-asserted | The agent self-registered (DCR) with no attestation; the AS accepted on first use | Not acceptable above T0 agents |
| **AIL2** — attested enrollment | DCR with a signed `software_statement` from a known governance authority, verifying fleet / version / scope envelope | Standard for T1–T2 agents (chapter 2) |
| **AIL3** — attested-with-provenance | AIL2 + build-provenance attestation ([SLSA level 3](https://slsa.dev/spec/v1.0/levels#build-l3), [NIST SP 800-204D](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf)) + workload attestation (chapter 7 SPIFFE) | T3 agents; auditable chain from source to issued SVID |

Published mappings for this don't yet exist as formal NIST profiles — SP 800-63-4 is mostly silent on machine identity. OWASP, SPIFFE, and CNCF are actively working in the space, but at authoring time, this is a profile you write with `<!-- needs-research: formal NIST machine-identity assurance profile adoption -->` noted where the adaptation is not yet standard.

The take-home for governance engineering: **document which rung you claim and what evidence supports it**. An auditor will accept a well-documented adaptation; they will not accept hand-waving.

## Adapting AAL to non-human authentication

AAL for a human is "authentication strength": how strongly you proved you are the enrolled identity right now. For an agent, the analogous question is: *how strong is the cryptographic proof that this is the agent the AS enrolled?*

Direct mapping of the primitives in this module:

| Agent AAL | Primitive | Chapter |
|---|---|---|
| **AAL1** — single factor, bearer | Bearer access token, no sender-constraint | Floor (banned above T0 — chapter 4) |
| **AAL2** — two-factor, cryptographic | DPoP-bound token with key in software, OR mTLS with cert in software, OR SPIFFE JWT-SVID with software-attested workload | Chapters 2, 4, 7 |
| **AAL3** — hardware-backed, phishing-resistant | mTLS with cert key in HSM or TPM, OR SPIFFE SVID with HW-attested node attestor (TPM, SGX, Nitro), OR FAPI 2.0 profile with hardware-keyed client auth | Chapter 6 (FAPI 2.0), chapter 7 (hardware node attestors) |

What makes a primitive AAL3 vs. AAL2:

- **Key in hardware** — the private key cannot be exfiltrated because it is in an HSM, TPM, or equivalent.
- **Verifier-impersonation resistance** — the agent's authentication exchange is bound to the specific verifier's identity (achieved by TLS to the verifier with pinned trust).
- **Phishing resistance** — cryptographic binding, not a code-based bootstrap. Device Grant (chapter 2) is AAL1–2 territory; Authorization Code + PKCE is AAL2; SPIFFE with hardware attestation is AAL3.

## Adapting FAL to agent federation

FAL is federation-specific — how strong is a third party's assertion?

For agents:

- **FAL1** — Workload identity federation via OIDC token. E.g., a GitHub Actions OIDC token exchanged at the AS for an access token. The assertion is a signed JWT with no sender-constraint.
- **FAL2** — Same but **audience-restricted** at the AS-of-the-partner and **cryptographically-signed** by a trust bundle the RP validates. Plus token exchange that rewrites `aud` on the issued access token.
- **FAL3** — Sender-constrained assertion: the assertion itself is proof-of-possession (e.g., a SPIFFE JWT-SVID with holder-of-key binding, or a FAPI 2.0 PAR-based assertion with DPoP binding). The attacker cannot replay the assertion without the key.

## The level the regulator expects

The current regulatory surface rarely names an AAL / IAL / FAL directly for autonomous agents — the regulations predate autonomous agents at scale and aim at human-facing identity. The useful move for governance engineering is **mapping from regulatory language to the assurance triple**.

Approximate mappings, pending further regulatory guidance ([mod-311](../../lessons/mod-311-regulatory-mapping-for-agents) carries the current state):

| Regulatory anchor | Implied assurance for agent identity | Source |
|---|---|---|
| **EU AI Act Article 15** (cybersecurity for high-risk AI) | AAL2 minimum; AAL3 for safety-critical | [Article 15](https://artificialintelligenceact.eu/article/15/) |
| **EU AI Act Article 14** (effective human oversight) | FAL2 minimum on delegation; CIBA at CIBA-fresh-consent for mutating actions | [Article 14](https://artificialintelligenceact.eu/article/14/) |
| **GDPR Article 32** (security of processing) | AAL2 implied by "appropriate" for PII | [GDPR Article 32](https://gdpr-info.eu/art-32-gdpr/) |
| **OMB M-24-10** (federal AI safety requirements) | AAL2+ for rights- and safety-impacting AI; AAL3 for presidential-level | [OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf) |
| **PSD2 / Open Banking** (financial — via FAPI 2.0 derivation) | AAL3 / FAL3 (FAPI 2.0 compliance) | [FAPI 2.0](https://openid.net/specs/fapi-2_0-security-02.html) |
| **SOX / internal financial controls** | AAL2 minimum on any agent touching financial records | Varies by program |

Treat the above as this role's **working crosswalk**, not a definitive legal mapping — any specific regulatory interpretation is counsel's call (chapter 07 of mod-301 — Delivers / Defers).

## A worked example — a T2 scheduling agent at a healthcare provider

Agent: *CarePortal Scheduling Agent, T2 (mutating, PII in scope, HIPAA regulated).*

Assurance claim this role should defend:

- **AIL2** (attested enrollment) — DCR with signed `software_statement` from governance authority; `software_statement` carries the fleet (`customer-ops`), the build digest, the approved scope envelope. Mapped to NIST SP 800-63A-4 as "attested enrollment through strong evidence (the software statement) validated against a trusted source (the governance authority's JWKS)." Gap: formal IAL mapping for non-human identity is still a profile — declare the mapping explicitly.
- **AAL2** — DPoP-bound access tokens (RFC 9449), client authenticated via `private_key_jwt` with keys in cloud KMS. For sensitive endpoints (write-PHI), step up to AAL3 via mTLS with TPM-held certificates.
- **FAL2** — Token Exchange (RFC 8693) with subject tokens audience-restricted, signatures validated against pinned issuer JWKS. Scope narrowed at every hop. For specific cross-partner integrations, upgrade to FAL3 via SPIFFE Federation with X.509-SVID holder-of-key.

Documented alongside each claim:

- The specific mod-302 primitive in use (chapter 2 for enrollment, chapter 4 for binding, chapter 7 for attestation).
- The specific audit event in mod-308 that evidences the claim.
- The specific regulatory anchor (e.g., EU AI Act Article 15 → AAL2 floor; HIPAA Security Rule → AAL2 for ePHI access).

## Common mistakes

Patterns to catch when a team hands you an assurance claim:

- **"Our OAuth is 2.1 so we're AAL2."** No — OAuth 2.1 is the authorization substrate; AAL is about the strength of the credential. A bearer access token issued by an OAuth 2.1-compliant AS is still AAL1.
- **"We rotate secrets every 90 days so we're AAL3."** Rotation does not change assurance level. AAL3 requires hardware key protection or equivalent; rotation is a lifetime control, orthogonal.
- **"Our federation uses OIDC so it's FAL3."** OIDC bearer ID tokens are FAL1. FAL3 requires sender-constraint on the assertion itself — SPIFFE JWT-SVID holder-of-key, or FAPI 2.0 message signing.
- **"The regulator didn't ask for AAL; we don't need to document it."** The regulator did not ask for AAL in those words; they asked for "appropriate" or "effective" security. Documenting your AAL claim explicitly is how you show you thought about "appropriate."
- **"IAL is for humans; agents don't have it."** This is partially true — but documenting the equivalent (attested enrollment with evidence) is what makes an auditor's job possible. Treat IAL-equivalent as a required column in the claim table.

## What to deliver

For every production agent, this role's assurance artifact includes:

1. **Assurance triple claim** — `(AIL_x, AAL_y, FAL_z)`.
2. **Evidence** for each — which primitive (chapter / RFC) backs it, what the configuration is.
3. **Regulatory crosswalk** — which obligations the claim satisfies, and where there is a gap.
4. **Gap analysis** — any case where the claim is below the regulator's implied floor, with remediation plan and timeline.
5. **Testing plan** — specific red-team exercises that validate the claim (e.g., for AAL3 phishing-resistance: a documented attempt to phish the agent's credential that must fail).

Mod-307 (deployment tiering) consumes this artifact to compose the final deployment-tier approval. Mod-308 (audit) emits the assurance triple in every action-receipt. Mod-310 (vendor) uses it as part of OMB M-25-22 vendor attestation.

## What this chapter does NOT cover

- **How to measure the assurance of a human end user** acting with the agent — SP 800-63-4 directly (not adapted).
- **Full regulatory crosswalks** — mod-311.
- **Deployment-tier gating on assurance** — mod-307.

## Summary

- **NIST SP 800-63-4** gives three independent assurance ladders: **IAL** (identity proofing), **AAL** (authentication strength), **FAL** (federation assertion strength).
- Each ladder originally targets human identity. Adapt by substituting primitives from this module: **DCR + software statement** for IAL-equivalent, **DPoP / mTLS / SPIFFE** for AAL, **Token Exchange + SPIFFE Federation** for FAL.
- Match the assurance tier to the agent's risk tier (mod-307) and to the regulatory anchors in mod-311.
- Document the triple explicitly for every production agent; evidence each rung; close gaps with a plan.
- Common mistakes: confusing OAuth version with AAL, confusing rotation with hardware-backing, confusing OIDC federation with FAL3.
- `<!-- needs-research: formal NIST machine-identity assurance profile adoption and any updates the AI 100 family publishes to normatively map non-human assurance -->`

Chapter 9 closes the module with the **OWASP Non-Human Identities Top 10** as the test oracle — the concrete checklist every one of these chapters' primitives must defeat.
