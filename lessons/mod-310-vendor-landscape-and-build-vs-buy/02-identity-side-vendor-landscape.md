# Identity-side vendor landscape — rubric vs. the mod-302 / 303 / 305 contract

> **This chapter answers:** when a vendor says "we do agent identity", what do they actually mean, which of the artefacts from [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents), [mod-303](../mod-303-authorization-and-policy-as-code-for-agents), and [mod-305](../mod-305-agent-lifecycle-governance) do they replace, and what parts of the OAuth 2.1 / NHI / lifecycle contract still fall to us?

## The three sub-surfaces inside "identity"

The identity vendors clustered at this layer do not all sit at the same altitude. Before scoring any single vendor, decompose "identity" into three sub-surfaces the chapter rubric scores against separately:

1. **Agent identity provisioning + lifecycle.** The thing that gives an agent an identity, maintains the mapping agent↔credential↔owner↔tier↔lifecycle state, and off-boards the identity when the agent is decommissioned. Anchors: [mod-302](../mod-302-non-human-identity-and-oauth-21-for-agents), [mod-305](../mod-305-agent-lifecycle-governance). The hand-rolled baseline includes an agent-registry service plus the JWT claim profile and SCIM provisioning.
2. **Runtime token issuance, delegation, binding.** The OAuth 2.1 flows ([mod-302 ch 2](../mod-302-non-human-identity-and-oauth-21-for-agents/02-grant-flows-across-agent-topologies.md)), token exchange / `act` / `may_act` ([mod-302 ch 3](../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md)), DPoP / mTLS binding ([mod-302 ch 4](../mod-302-non-human-identity-and-oauth-21-for-agents/04-sender-constrained-tokens-dpop-and-mtls.md)). This is the runtime-path surface where blast radius on vendor compromise is highest.
3. **Continuous-access evaluation + NHI governance.** SSF / CAEP revocation ([mod-303 ch 8](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md), [mod-309 ch 3](../mod-309-agent-incident-response/03-caep-ssf-revocation-playbooks.md)), access reviews, secret-posture monitoring, drift detection — the "is this NHI still OK" discipline that composes with but is not the same as the issuance path.

A single vendor usually covers one or two of the three. Scoring them as if they covered "identity" as a monolith is how organisations end up with overlapping tools that still leave gaps.

## Vendor map — identity vendors by sub-surface

The vendors named in this module's objectives, clustered by which sub-surface they lead:

### Identity-provider native agent surfaces (sub-surface 1 + 2)

Vendors whose primary product is the identity provider itself and who have added an agent-specific surface to it.

#### Okta — Agent IQ / agent identity in Workforce Identity Cloud

Okta has introduced an agent-identity initiative — reported variously as "Agent IQ" or an "AI Agents" entity inside Okta Workforce Identity Cloud / Okta Identity Governance. The pitch is first-class representation of an agent as a governed identity in the same console as human employees, with lifecycle tied into Okta's existing IGA and access-review machinery. <!-- needs-research: confirm the 2026-12 product name, GA status, and the specific agent-identity entity schema. Okta announced the agent-identity surface at Oktane 2024/2025; the product may be under a different name in GA at 2026-12. See https://www.okta.com/ for the current positioning. -->

What to score vs the track contract:

- **Sub-surface 1 (provisioning + lifecycle).** Likely strong if Okta already hosts the organisation's IGA. The agent entity's `owner_person_id` and lifecycle state have a natural home. The gap: whether Okta's agent entity exposes the [mod-302 ch 5](../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) claim profile (`agent_version`, `tier`, `software_statement`) in the issued tokens. If the claim set is extensible, sub-surface 1 can be scored 2–3; if not, 1.
- **Sub-surface 2 (runtime issuance + delegation).** Okta is a credentialled OAuth 2.1 AS; score 2 as a baseline, with per-feature evidence for DPoP / mTLS / RFC 9396 RAR support. Token-exchange RFC 8693 is where many AS implementations lag; confirm at the evidence-tier bar. <!-- needs-research: confirm Okta's current support for RFC 8693 token exchange, RFC 9396 RAR, DPoP, and RFC 9068 JWT access-token profile in the issuer's GA offering. -->
- **Sub-surface 3 (continuous evaluation).** Okta is a founding participant in the [OpenID Shared Signals Framework](https://openid.net/wg/sse/) working group and has long published CAEP support in its transmitter / receiver roles. Score 2–3 against SSF event emission; score separately on **receiver** behaviour (whether Okta consumes CAEP from other IdPs) because an organisation with heterogeneous IdPs needs both roles. <!-- needs-research: confirm Okta's current SSF 1.0 and CAEP 1.0 conformance claims. -->

#### Microsoft — Entra Agent ID

Microsoft has shipped an agent-identity entity in Microsoft Entra ID, introduced publicly in 2025, exposing agents as a first-class directory object alongside users, groups, and service principals, with conditional-access and governance integration. The pitch is parity with Entra's human-identity controls — conditional access, access reviews, risk signals. <!-- needs-research: confirm 2026-12 product name (Entra Agent ID), the directory-object schema, the specific Conditional Access conditions that apply to agents, and the current GA vs preview status. See https://learn.microsoft.com/entra/ for the current docs. -->

What to score:

- **Sub-surface 1.** Natural for organisations already on Entra; Entra Agent ID inherits the Entra lifecycle and governance surfaces. Score the agent-entity schema against the mod-302 claim profile; the directory-object attributes need to carry the tier and lifecycle state or the organisation runs two inventories.
- **Sub-surface 2.** Entra is a mature OAuth 2.1 AS; evaluate per-feature (DPoP binding is relatively recent in major commercial IdPs — confirm GA, not preview). Note: Entra's token-issuance path for app identities historically used `client_credentials`; agent-identity flows that need token-exchange on behalf of a user need explicit evaluation. <!-- needs-research: confirm Entra's current support for RFC 8693 token exchange with agent-identity actor claims, DPoP, RFC 9396 RAR. -->
- **Sub-surface 3.** Entra participates in [Continuous Access Evaluation (CAE)](https://learn.microsoft.com/entra/identity/conditional-access/concept-continuous-access-evaluation) with a Microsoft-specific protocol that pre-dated the OpenID CAEP finalisation; whether 2026-12 Entra speaks the standards-track OpenID CAEP for agent identities (not just human users) is a specific thing to confirm. <!-- needs-research: confirm that Entra's CAE path covers Agent ID entities and that it interoperates with OpenID CAEP 1.0 for cross-IdP signals. -->

### Fine-grained-authorisation-adjacent revocation (sub-surface 3)

#### SGNL — Continuous access evaluation

SGNL's product focus is continuous access evaluation / just-in-time authorisation — making the access decision contextual per call rather than static per session. It sits adjacent to the PDP (overlap with chapter 3) but is scored under identity sub-surface 3 because its primary contribution is revocation / signal propagation to existing identity and authorisation systems. <!-- needs-research: confirm SGNL's 2026-12 product positioning and the specific SSF / CAEP events it emits and consumes; confirm its agent-identity-specific documentation if any. See https://sgnl.ai/ for current positioning. -->

What to score:

- **Sub-surface 3.** If the organisation lacks a native CAEP transmitter in its IdP, SGNL can stand in and emit `session-revoked`, `token-claims-change`, `credential-change` events. Score 2 if GA-documented against SSF 1.0 / CAEP 1.0; score the receiver list to confirm the organisation's AS and PDP can consume what SGNL emits.
- **Sub-surface 1 / 2.** Not SGNL's lane. Score 0 and do not expect it there.
- Overlap concern: SGNL's decisioning engine also does policy — evaluate it alongside the chapter 3 policy-plane vendors to avoid scoring it only on revocation when it also wants to be scored on authz.

### Non-human identity governance (sub-surface 1 modifier + sub-surface 3)

The NHI-governance category — vendors that discover, inventory, and lifecycle-manage non-human identities (service accounts, workload identities, agents, machine credentials) across the organisation. Primarily sub-surface 1 modifiers (they add the inventory and access-review workflow on top of whatever IdP issues the credentials) with some sub-surface 3 drift-detection behaviour.

#### Veza (now ServiceNow)

Veza is an access-graph platform for NHI and human-identity governance, [acquired by ServiceNow](https://www.servicenow.com/) and integrating into the ServiceNow platform. <!-- needs-research: confirm the 2026-12 state of the integration — whether Veza ships inside ServiceNow AI Control Tower / inside Identity-Security packaging, and whether the agent-identity entity model composes with ServiceNow's CMDB CI classes. See https://veza.com/ and https://www.servicenow.com/ for the current positioning. -->

What to score:

- **Sub-surface 1.** Strong for discovery, inventory, and access-graph queries against the agent fleet. Score against the ability to ingest the mod-302 claim profile and the mod-305 lifecycle state as first-class attributes of the entity.
- **Sub-surface 3.** Access-review workflows and drift detection score here. SSF / CAEP emission is the specific question.
- Integration seam: if the organisation already runs ServiceNow as its CMDB, Veza's acquisition reduces the two-inventory problem; if the organisation runs a different CMDB, the inventory import / export discipline is the hard part.

#### Astrix Security

Astrix focuses on third-party non-human identity security — scanning the OAuth tokens, API keys, and third-party integrations that service accounts and workloads hold, with special attention to supply-chain-adjacent token exposure. <!-- needs-research: confirm Astrix's 2026-12 product coverage of agent-identity-specific detections (vs the broader "third-party integrations" framing it launched with). See https://astrix.security/ for current docs. -->

What to score:

- **Sub-surface 3.** Strong for detecting over-scoped tokens, unused grants, stale secrets, and third-party OAuth app anomalies — the "is this NHI still OK" question. Score against the ability to detect agent-specific anomalies (a receipt chain that reaches outside the fence, an agent whose scope widens without an approved intake).
- **Sub-surface 1.** Astrix is an overlay, not an IdP; it depends on the IdP for provisioning. Score 0–1 unless Astrix offers a provisioning surface by 2026-12.

#### Oasis Security

Oasis Security is a non-human identity management platform — inventory, lifecycle, rotation, and policy for NHI across cloud providers. <!-- needs-research: confirm Oasis Security's 2026-12 product focus on agent identity specifically (vs the broader cloud NHI framing), and the specific integrations into Entra / Okta / AWS / GCP. See https://www.oasis.security/ for current docs. -->

What to score:

- **Sub-surface 1.** Discovery and lifecycle inventory score 1–2; the agent-identity-specific question is whether the platform models the `tier`, `owner`, and `software_statement` claims as first-class.
- **Sub-surface 3.** Credential rotation, secret-posture monitoring, and drift detection against the IdP state. Score against the ability to feed the audit plane ([mod-308](../mod-308-audit-attribution-and-action-receipts)).

#### ConductorOne

ConductorOne is a modern IGA focused on access reviews, just-in-time elevation, and identity-governance workflows for both human and non-human identities. <!-- needs-research: confirm ConductorOne's 2026-12 agent-identity-specific feature set and its integration with the mod-305 intake / certification gate. See https://www.conductorone.com/ for current docs. -->

What to score:

- **Sub-surface 1.** Access-review workflow, certification campaigns, provisioning-request handling — IGA primitives that complement an IdP. Score against the ability to attach ISO 42005-shape intake attestations to the agent entity's access reviews.
- **Sub-surface 3.** Access-review cadence and JIT elevation are controls, not revocation signals; scored here as a modifier.

#### Lumos

Lumos is an access-governance platform focused on SaaS-application access, often pitched for IT-ops automation and employee access workflows. Positioning for agent identity specifically is more recent. <!-- needs-research: confirm Lumos's 2026-12 agent-identity-specific positioning and the SaaS applications its catalog covers against the organisation's agent-fleet dependencies. See https://www.lumos.com/ for current positioning. -->

What to score:

- **Sub-surface 1.** Strong for employee SaaS access; map carefully to agent identity — not all employee-centric IGA features translate cleanly to NHI (e.g., line-manager approval workflows need an explicit `owner_person_id` substitute for agents).
- Scored carefully: organisations sometimes buy Lumos for human-SaaS and discover its NHI story was marketing rather than shipped — apply the evidence tiers strictly.

## The per-sub-surface rubric

Score each candidate vendor against each sub-surface on a 0–3 scale, with the evidence tier as the hard cap:

| Score | Meaning |
|---|---|
| 0 | Absent — the vendor does not cover this sub-surface (or claims only marketing-level) |
| 1 | Partial — covers some of the surface but material gaps against the track contract |
| 2 | Meets — covers the surface in GA documentation against the track contract |
| 3 | Exceeds — covers the surface and offers a documented primitive the hand-rolled baseline lacked |

For sub-surface 1 (provisioning + lifecycle), the rubric cells:

- `cell_1.a` — agent-entity schema carries `owner_person_id`, `tier`, `lifecycle_state`, `software_statement` attributes
- `cell_1.b` — SCIM 2.0 provisioning with agent-schema extensions
- `cell_1.c` — decommission / off-boarding workflow with signed termination receipt
- `cell_1.d` — access-review campaign shape accepts agent-entity attributes
- `cell_1.e` — audit-feed of lifecycle events to the mod-308 audit plane

For sub-surface 2 (runtime issuance + delegation):

- `cell_2.a` — OAuth 2.1 AS with [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) JWT access tokens
- `cell_2.b` — [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) metadata + [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) protected-resource metadata
- `cell_2.c` — [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591) dynamic client registration
- `cell_2.d` — [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) token exchange with `act` / `may_act` chain
- `cell_2.e` — [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449) DPoP or [RFC 8705](https://www.rfc-editor.org/rfc/rfc8705) mTLS sender-constrained tokens
- `cell_2.f` — [RFC 9396](https://www.rfc-editor.org/rfc/rfc9396) RAR for scope narrowing
- `cell_2.g` — custom-claim extensibility carrying the mod-302 ch 5 claim profile
- `cell_2.h` — [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470) step-up challenge for oversight gates

For sub-surface 3 (continuous access evaluation + NHI governance):

- `cell_3.a` — SSF 1.0 transmitter emitting `session-revoked` and friends
- `cell_3.b` — SSF 1.0 receiver consuming events from other IdPs
- `cell_3.c` — CAEP 1.0 event vocabulary (not a vendor-proprietary variant)
- `cell_3.d` — NHI inventory with drift detection against the IdP state
- `cell_3.e` — access-review cadence configured per tier
- `cell_3.f` — credential rotation and secret-posture monitoring
- `cell_3.g` — feed to the mod-308 audit plane with signed events

## Hand-rolled baseline — what to compare every vendor against

For each sub-surface, the hand-rolled baseline score the matrix in [chapter 6](06-build-vs-buy-matrix-authoring.md) will use:

- **Sub-surface 1** — Open-source IGA (e.g., [Apache Syncope](https://syncope.apache.org/)) or cloud-native IGA (Entra Identity Governance, Okta Identity Governance) with an agent-entity extension; SCIM provisioning authored. Score baseline at 2 on cells 1.a–1.e with real staffing effort.
- **Sub-surface 2** — [Keycloak](https://www.keycloak.org/) or [Ory Hydra](https://www.ory.sh/hydra/) as the AS, configured to emit the mod-302 ch 5 claim profile; DPoP and token exchange GA since Keycloak 24 and Ory 2.x. <!-- needs-research: confirm Keycloak's 2026-12 support for RFC 8693 token exchange, RFC 9396 RAR, and DPoP binding. --> Score baseline at 2–3 with real engineering effort.
- **Sub-surface 3** — Stand up an SSF transmitter / receiver service (open-source implementations exist); feed to the audit plane. Score baseline at 1–2 with significant on-call cost.

Scoring a vendor at 2 or 3 above the hand-rolled baseline is the signal to buy; scoring it at the same level with higher lock-in is the signal to build.

## A worked positioning exercise — hypothetical

A mid-size SaaS organisation, 800 employees, standardised on Okta for human identity, roughly 60 agents in production across 5 agent frameworks, no existing NHI-governance platform. The team scores:

- **Okta Agent IQ (sub-surface 1 + 2).** Sub-surface 1: cell_1.a GA-public (score 2); cell_1.b depends on SCIM extension — check docs. Sub-surface 2: well-established OAuth 2.1 AS; score 2–3 subject to RFC 8693 token-exchange confirmation. Sub-surface 3: Okta is an SSF transmitter; score 2. **Recommendation: buy sub-surface 1 and 2 with Okta; validate agent-entity schema fits the claim profile.** <!-- needs-research: confirm the specific attributes Okta's agent entity exposes in the token at 2026-12. -->
- **Astrix Security (sub-surface 3 modifier).** Adds drift detection and third-party-token exposure — things Okta does not natively report on agent identities. Score 2 on cell_3.d and cell_3.f subject to agent-identity-specific documentation. **Recommendation: buy as sub-surface 3 modifier on top of Okta.**
- **Veza (sub-surface 1 + 3 overlay).** Overlaps with Okta Identity Governance but adds access-graph queries Okta alone does not expose cleanly across tenants. **Recommendation: defer unless the organisation's access-graph query load is high enough to justify the overlay; re-score at next refresh after ServiceNow integration GA.**
- **SGNL (sub-surface 3 overlay).** Overlaps with Okta's SSF transmitter. **Recommendation: defer unless the organisation has heterogeneous IdPs and needs a cross-IdP CAEP broker.**

The output is a per-vendor vendor-positioning record (schema from [chapter 1](01-scope-and-the-procurement-legal-boundary.md)) with these scores, cited to the vendor's current public docs, with `<!-- needs-research -->` tags for every claim that could not be verified from public docs. The record is signed and handed to procurement with the attestation-requirements checklist attached.

## Anti-patterns specific to the identity layer

- **"We bought the IdP, we have agent identity."** The IdP is necessary; it is rarely sufficient. Agent identity composes IdP issuance with the mod-302 ch 5 claim profile, the mod-305 lifecycle state, the mod-308 audit feed, and the mod-309 revocation playbook. An IdP that does not carry the claim profile leaves the composition broken.
- **"NHI governance covers everything about agents."** NHI governance is a sub-surface 1 modifier + sub-surface 3 overlay. It does not replace the AS. Organisations occasionally buy NHI governance and discover they still need an IdP that issues the tokens — confusion that stalls programs.
- **"The IdP's CAE is OpenID CAEP."** Pre-standards continuous-access-evaluation implementations (Entra's CAE was first) pre-dated OpenID CAEP 1.0. Treat them as pre-standards unless a specific conformance claim against CAEP 1.0 is in GA docs. <!-- needs-research: confirm Entra's CAE and CAEP 1.0 crosswalk at 2026-12. -->
- **"Agent IQ / Entra Agent ID are feature-equivalent."** They are the same category of product but have different schema models, different conditional-access shapes, and different SSF conformance claims. Scoring them with one rubric row is lazy; score cell-by-cell.
- **"We'll turn on every identity vendor and let the best win."** Overlapping NHI inventories produce competing truth about the agent fleet. Pick one authoritative inventory per sub-surface; the vendor-positioning record names which.
- **Scoring on the demo.** A demo always looks good — the vendor's engineer has pre-staged the data. Score on the docs and on a PoC the organisation ran against its own fleet, not on the demo. The evidence tier from [chapter 1](01-scope-and-the-procurement-legal-boundary.md) is the enforcement.
- **Ignoring the regulatory flow-down.** An identity vendor touching every agent's credentials inherits a large chunk of the deployer's obligations under the EU AI Act, GDPR, and (for federal) OMB M-25-22. The attestation-requirements checklist from [chapter 7](07-vendor-attestation-templates-m-25-22.md) is not optional for runtime-path identity vendors.

## What this chapter does NOT cover

- **Policy-engine vendors** — [chapter 3](03-policy-plane-vendor-landscape.md).
- **AI-governance platforms that bundle an AI use-case inventory on top of identity** — [chapter 4](04-ai-governance-platform-honesty-check.md).
- **Tool-registry and agent-gateway vendors** — [chapter 5](05-tool-registry-and-agent-gateway-landscape.md).
- **How to assemble the per-vendor scores into the per-surface build-vs-buy matrix** — [chapter 6](06-build-vs-buy-matrix-authoring.md).
- **The attestation obligations that attach to an identity vendor** — [chapter 7](07-vendor-attestation-templates-m-25-22.md).

## Summary

- Identity decomposes into three sub-surfaces: provisioning + lifecycle, runtime issuance + delegation, continuous access evaluation + NHI governance. A single vendor almost never covers all three.
- The identity-provider-native agent surfaces (Okta Agent IQ, Microsoft Entra Agent ID) lead on sub-surfaces 1 + 2 for organisations already on those IdPs; the NHI-governance category (Veza, Astrix, Oasis, ConductorOne, Lumos) overlays sub-surfaces 1 and 3 on top of an existing IdP; SGNL focuses on sub-surface 3 as a cross-IdP overlay.
- Each vendor is scored on the cell-level rubric in this chapter, with evidence tier from [chapter 1](01-scope-and-the-procurement-legal-boundary.md) as a hard cap on the score.
- The hand-rolled baseline is scored on the same rubric so the decision is defensible.
- The output of this chapter is a per-vendor vendor-positioning record signed and handed to procurement — the actual decision whether to buy composes into the per-surface matrix in [chapter 6](06-build-vs-buy-matrix-authoring.md).

Continue to [chapter 3](03-policy-plane-vendor-landscape.md) for the policy-plane landscape — Permit.io, AWS Verified Permissions, Styra — and the comparison against hand-rolled OPA / Cedar / OpenFGA.
