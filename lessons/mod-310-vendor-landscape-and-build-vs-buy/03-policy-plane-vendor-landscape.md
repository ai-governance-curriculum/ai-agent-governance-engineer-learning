# Policy-plane vendor landscape — rubric vs. the mod-303 contract

> **This chapter answers:** when a vendor offers to be the authorisation plane — Permit.io, AWS Verified Permissions, Styra — what do they actually cover versus the hand-rolled OPA / Cedar / OpenFGA path from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents), and which pieces of the policy contract still sit with us regardless of which vendor we pick?

## The four sub-surfaces inside "authorisation"

As with identity, "authorisation" is not one thing. Score vendors against these four sub-surfaces so overlapping products and under-scoped pitches both land correctly on the rubric:

1. **Policy authoring + bundle lifecycle.** The IDE experience, the policy format, the test discipline, the review workflow, the semantic-version discipline on the bundle. Anchors: [mod-303 ch 2–5](../mod-303-authorization-and-policy-as-code-for-agents), [mod-303 ch 9 (policy regression)](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md).
2. **PDP runtime — decision evaluation.** The service that evaluates policy on each call: latency, availability, decision-logging, caching, sidecar / remote / embedded topology. Anchors: [mod-303 ch 6 (PDP / PEP split)](../mod-303-authorization-and-policy-as-code-for-agents), [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final).
3. **Relationship / graph authorisation.** ReBAC / Zanzibar-shape relationships, for cases the role-based / attribute-based model does not express cleanly. Anchor: [mod-303 ch 4 (ReBAC / OpenFGA)](../mod-303-authorization-and-policy-as-code-for-agents).
4. **Continuous-authorisation plumbing.** CAEP consumption, dynamic context ingestion (risk signals, tier changes, deadman state) feeding the PDP, step-up challenge integration with [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470). Anchor: [mod-303 ch 8 (CAEP)](../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md).

A clean policy-plane vendor evaluation assigns each vendor's offering to specific sub-surfaces and calls out the gap on the sub-surfaces they do not cover.

## Vendor map — policy-plane vendors

### Permit.io — unified overlay with multiple back-end engines

Permit.io's pitch is a managed authorisation layer that unifies the policy UX across OPA/Rego, Cedar, and OpenFGA back-ends, with the vendor hosting the control plane and the organisation running the PDP as a sidecar. The core differentiator is the three-back-end abstraction: author policy once, run it as Rego, Cedar, or OpenFGA depending on the fit. <!-- needs-research: confirm Permit.io's 2026-12 product surface area, specifically whether the three-back-end abstraction retains full feature parity in GA, how the policy-authoring UX exposes each back-end's semantics, and the GA status of CAEP consumption. See https://permit.io/ and https://docs.permit.io/ for current docs. -->

What to score:

- **Sub-surface 1 (authoring + bundle lifecycle).** Strong if the unified-authoring claim holds in GA — a single policy author who does not have to specialise per back-end. Score 2 against cell_1.a (policy-as-code), with the cost: the abstraction layer's expressiveness is a ceiling, not a floor. Rego power-features and Cedar-specific predicates both lose when forced through a common UI.
- **Sub-surface 2 (PDP runtime).** Permit.io's PDP is a sidecar that evaluates locally; the control plane manages policy distribution. Score 2 against cell_2.a (latency / sidecar deployment) subject to the decision-log integration with the mod-308 audit plane.
- **Sub-surface 3 (ReBAC / graph).** Permit.io exposes OpenFGA as one of the back-ends; score 2 if GA. If relationship authorisation is the organisation's primary pattern, the OpenFGA-direct path from [mod-303 ch 4](../mod-303-authorization-and-policy-as-code-for-agents) may offer tighter control; score vs that baseline.
- **Sub-surface 4 (continuous authorisation).** Context ingestion is an advertised feature; evaluate the specific CAEP / SSF integration and whether the sidecar can consume external signals at the latency target of [mod-309 ch 3](../mod-309-agent-incident-response/03-caep-ssf-revocation-playbooks.md) (sub-1 s end-to-end).

### AWS Verified Permissions — managed Cedar

[AWS Verified Permissions](https://docs.aws.amazon.com/verifiedpermissions/) is a managed Cedar-backed authorisation service, surfaced as an AWS API. The policy language is [Cedar](https://www.cedarpolicy.com/en); the Verified Permissions product manages the policy store and exposes an `IsAuthorized` API. Native integration with [Amazon Cognito](https://docs.aws.amazon.com/cognito/) and API Gateway reduces the glue code. <!-- needs-research: confirm Verified Permissions's 2026-12 feature set, specifically the policy-store scale limits, decision-log integration, and whether the service has added any policy-primitives beyond stock Cedar. -->

What to score:

- **Sub-surface 1.** Cedar's policy format is well-documented and the test discipline is strong. Score 2–3 on authoring for organisations comfortable with Cedar; the gap is [mod-303 ch 9 (policy regression)](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) tooling — whether Verified Permissions ships regression-fixture CI primitives or leaves them to the customer.
- **Sub-surface 2.** Managed service; AWS owns the runtime. Score 2 on availability / latency subject to the region + VPC architecture of the agent fleet. Decision-log emission goes to CloudTrail / CloudWatch; integration with the mod-308 audit plane requires an ETL path.
- **Sub-surface 3.** Cedar's template-slotted authorisation can express relationships at a coarse grain; for deep Zanzibar-shape graphs, Verified Permissions is not the primary tool. Score 1.
- **Sub-surface 4.** Context ingestion via the `IsAuthorized` call's `context` object is flexible; the specific CAEP / SSF consumption is on the caller. Score 1 unless the organisation builds the integration itself.

### Styra DAS — OPA control plane

Styra Declarative Authorisation Service is the enterprise control plane for OPA — policy authoring, bundle distribution, decision logging, impact analysis. Styra is the commercial entity behind OPA / Rego and the Enterprise OPA runtime. <!-- needs-research: confirm Styra DAS's 2026-12 product status following any ownership / corporate changes, the specific decision-log integration surfaces, and the GA status of CAEP consumption. See https://www.styra.com/ for current positioning. -->

What to score:

- **Sub-surface 1.** Strong — this is the native commercial surface for OPA. Impact analysis of a policy change against logged decisions is a feature the hand-rolled path does not get for free. Score 2–3.
- **Sub-surface 2.** Enterprise OPA is a drop-in for community OPA with performance improvements. Score 2 against the mod-303 sidecar / PEP pattern. Scorethe decision-log integration with the audit plane.
- **Sub-surface 3.** OPA + Rego expresses ReBAC with effort; Styra does not ship Zanzibar natively. Score 1.
- **Sub-surface 4.** CAEP consumption is a Rego-level concern plus a data-feed concern; evaluate the Styra-shipped `data` provider surface.

### Honourable mentions — vendors to consider but not to score as policy-plane-first

- **SGNL** also sells decisioning; it was scored in [chapter 2](02-identity-side-vendor-landscape.md) under identity sub-surface 3 because its primary artefact is a revocation signal, not a PDP. Organisations that want it to be both should score it twice, once per surface, so the cross-surface overlap is visible.
- **OpenFGA / SpiceDB cloud offerings.** Managed-OpenFGA ([Auth0 FGA](https://auth0.com/) was the first commercial path <!-- needs-research: confirm Auth0 FGA's 2026-12 status / rebranding under Okta. -->) and managed-SpiceDB ([Authzed](https://authzed.com/)) are lower-abstraction policy-plane vendors focused on sub-surface 3. Score them separately when ReBAC is the primary pattern.
- **Hashicorp / cloud-vendor IAM.** Cloud-native IAM (AWS IAM, GCP IAM, Azure RBAC) is not a policy-plane vendor for agent-governance purposes — it manages cloud-resource access, not agent-decision authorisation. Keep it out of scope at this layer.

## The per-sub-surface rubric

### Sub-surface 1 — policy authoring + bundle lifecycle

- `cell_1.a` — policy format with a published, versioned grammar (Rego, Cedar, OpenFGA DSL, or the vendor-specific DSL with a published grammar)
- `cell_1.b` — IDE / editor support with syntax, lint, evaluation preview
- `cell_1.c` — unit-test framework ([mod-303 ch 9 (policy regression)](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) fixture discipline)
- `cell_1.d` — bundle signing + semantic versioning + distribution from a trusted artefact repository
- `cell_1.e` — impact analysis on a policy change against logged decisions (preview of what-would-decide-differently)
- `cell_1.f` — review workflow with approvers, minimum-reviewer count, and audit of the approval

### Sub-surface 2 — PDP runtime

- `cell_2.a` — low-latency decision evaluation (target: single-digit-millisecond median at the sidecar)
- `cell_2.b` — decision logging in a shape that composes with the audit plane ([mod-308 ch 1](../mod-308-audit-attribution-and-action-receipts/01-opentelemetry-genai-semantic-conventions.md))
- `cell_2.c` — multi-region deployment with failover; policy-bundle distribution SLO
- `cell_2.d` — caching discipline that can be invalidated on CAEP / SSF events
- `cell_2.e` — fail-closed vs fail-open discipline configurable per policy
- `cell_2.f` — integration with [mod-303 ch 8 (step-up)](../mod-303-authorization-and-policy-as-code-for-agents) and [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470) challenge emission

### Sub-surface 3 — relationship / graph

- `cell_3.a` — Zanzibar-shape tuples / relations with watch-API for change propagation
- `cell_3.b` — relationship ingestion from existing systems (HRIS, CMDB, IGA)
- `cell_3.c` — check/expand/list-objects API with documented performance bounds
- `cell_3.d` — authoring of relationship predicates composed with attribute conditions

### Sub-surface 4 — continuous authorisation

- `cell_4.a` — consumes SSF 1.0 / CAEP 1.0 events as a receiver
- `cell_4.b` — admits dynamic context (risk score, tier change, deadman state) into the decision
- `cell_4.c` — step-up challenge emission + verification on a subsequent call
- `cell_4.d` — propagation latency from signal arrival to decision-effect (sub-1 s is the target for [mod-309](../mod-309-agent-incident-response/03-caep-ssf-revocation-playbooks.md))

## Hand-rolled baseline — the mod-303 open-source stack

The baseline this chapter scores against:

- **Sub-surface 1:** policy authored in Rego / Cedar / OpenFGA DSL in the organisation's repo, bundle built in CI, signed, distributed via OCI artefact registry. Policy-regression suite per [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md). Impact analysis via policy-shadowing — evaluate new policy against last-N-days decision log, flag divergent decisions. Score baseline at 2 across cell_1.a–1.d with meaningful engineering effort; cell_1.e requires building the shadow pipeline (feasible but not free).
- **Sub-surface 2:** OPA sidecar + bundle API, Cedar as a library embedded in the gateway, OpenFGA as a service with its own HA deployment. Decision logs feed OTLP. Score baseline at 2 with real engineering effort.
- **Sub-surface 3:** OpenFGA or SpiceDB in the enterprise's own cluster; relationships ingested from IGA and CMDB. Score baseline at 2–3 with real scale-testing.
- **Sub-surface 4:** SSF receiver + an `data.*` document in OPA refreshed on CAEP event; step-up triggered from the PEP. Score baseline at 1–2 — the glue code is non-trivial and the latency budget is tight.

## A worked positioning exercise — hypothetical

Same hypothetical organisation from [chapter 2](02-identity-side-vendor-landscape.md): 800 employees, 60 agents, standardised on Okta + AWS. Scoring:

- **AWS Verified Permissions.** Already an AWS shop. Sub-surface 1: Cedar authoring + unit tests GA; impact analysis — check 2026-12 docs. Sub-surface 2: managed Cedar; latency acceptable; decision logs go to CloudTrail (ETL to audit plane needed). Sub-surface 3: coarse-grain only; not the tool for deep graph. Sub-surface 4: context on call accepted; CAEP consumption is on the caller. **Recommendation: buy for coarse-grain authorisation on new AWS-native agents; hand-rolled Rego remains authoritative for fleet-wide gateway decisions.**
- **Permit.io.** Attractive unified UX. Risk: the three-back-end abstraction may constrain Rego's power when a specific policy needs it. Lock-in: policy exported in each back-end's native format at any time — check docs. **Recommendation: PoC on a single agent fleet to validate the abstraction holds; defer organisation-wide adoption to next refresh.**
- **Styra DAS.** Natural overlay for an organisation already running OPA. Impact analysis is the strongest differentiator. **Recommendation: evaluate the DAS trial against the organisation's current OPA deployment; the buy decision rests on whether the impact-analysis + decision-log features justify the subscription vs. the hand-rolled shadow pipeline.**

The output is a per-vendor vendor-positioning record + a per-sub-surface recommendation. The organisation's build-vs-buy matrix (authored in [chapter 6](06-build-vs-buy-matrix-authoring.md)) composes these recommendations against the identity-vendor recommendations from [chapter 2](02-identity-side-vendor-landscape.md) and the per-surface priorities.

## The policy-plane features the vendor rarely replaces

Regardless of which vendor is picked, several pieces of the authorisation contract from [mod-303](../mod-303-authorization-and-policy-as-code-for-agents) continue to sit with the organisation:

- **The policy content.** The vendor provides the engine; the agent-specific policy — tier-based deny rules, scope narrowing, delegation chain checks, step-up triggers — is authored by the organisation. Vendor-shipped sample policies are starting points, not finished work.
- **The regression-fixture suite.** The [mod-303 ch 9](../mod-303-authorization-and-policy-as-code-for-agents/09-policy-regression-testing.md) fixture discipline — every incident becomes a permanent CI-blocking fixture — is a process the vendor's engine runs against; the fixtures themselves are the organisation's.
- **The step-up / CIBA integration.** The PDP returns a step-up challenge; the PEP + oversight substrate ([mod-306](../mod-306-human-in-the-loop-and-delegation)) implements the challenge-response. Vendors rarely ship the oversight-side integration.
- **The decision-log → audit-plane bridge.** Vendors produce decision logs in their own shape; the mod-308 audit plane consumes them via a canonicalising ETL. The ETL is the organisation's.
- **The CAEP / SSF receiver integration.** Unless the vendor is a GA CAEP 1.0 receiver, the organisation runs the receiver and feeds the PDP's `data` document.

Those five responsibilities set the floor cost of running the authorisation surface regardless of buy decision. Any build-vs-buy exercise that treats them as "vendor takes care of it" under-estimates the actual engineering commitment.

## Anti-patterns specific to the policy plane

- **"The vendor's policy UI is our policy authoring workflow."** Organisation-scale policy authoring needs the full engineering workflow — code review, CI, release notes, roll-back. Vendor UIs that bypass the repo are governance anti-patterns regardless of how pretty they are.
- **"Managed means we don't need the regression suite."** The regression-fixture discipline is orthogonal to whether the engine is managed. A managed Cedar policy is still an artefact that needs CI gates.
- **"Policy is cross-cloud portable because of the common language."** OPA/Rego, Cedar, and OpenFGA are portable in principle; the vendor-specific `data` schemas, integration glue, and decision-log formats are not. The exit cost is in the glue, not the policy language.
- **"We bought a PDP, we have continuous authorisation."** CAEP consumption, dynamic context, step-up challenges — the work required to lift a static PDP into continuous authorisation. Scoring a PDP at 3 on sub-surface 4 without that work is wrong.
- **One vendor for every authorisation case.** RBAC + ABAC + ReBAC each have their best substrate; forcing all three through one engine is a shortcut that fails on scaling or expressiveness. The build-vs-buy matrix should admit multiple engines, each scored for the pattern it serves.
- **Scoring on OSS parity.** OPA / Cedar / OpenFGA are open source; a vendor built on top needs to earn its subscription by offering something the OSS does not — impact analysis, decision-log integration, scale operations, expert support. Scoring a vendor at 2 when the baseline is also 2 does not justify the spend.

## What this chapter does NOT cover

- **The identity-side vendors.** [Chapter 2](02-identity-side-vendor-landscape.md).
- **AI-governance platform vendors that also claim policy-plane coverage.** [Chapter 4](04-ai-governance-platform-honesty-check.md) will catch them.
- **Tool-registry / agent-gateway vendors that enforce coarse policy at the gateway edge.** [Chapter 5](05-tool-registry-and-agent-gateway-landscape.md). Those products enforce policy decisions — they are usually not the PDP.
- **The matrix that composes the per-surface scores into a build-vs-buy recommendation.** [Chapter 6](06-build-vs-buy-matrix-authoring.md).
- **The attestation obligations for a policy-plane vendor on the runtime path.** [Chapter 7](07-vendor-attestation-templates-m-25-22.md).

## Summary

- Authorisation decomposes into four sub-surfaces: authoring + bundle lifecycle, PDP runtime, ReBAC / graph, continuous authorisation.
- Permit.io, AWS Verified Permissions, and Styra each lead on different sub-surfaces; Permit.io spans multiple back-ends with the trade-off of abstraction cost; Verified Permissions is the AWS-native managed Cedar path; Styra is the OPA commercial control plane.
- Hand-rolled OPA / Cedar / OpenFGA is a defensible baseline with real engineering effort on authoring, PDP ops, graph scale, and continuous-authorisation glue.
- Five pieces of the authorisation contract never leave the organisation regardless of vendor pick: the policy content, the regression-fixture suite, the step-up integration, the decision-log → audit-plane bridge, the CAEP receiver.
- Score cell-by-cell with the evidence-tier discipline from [chapter 1](01-scope-and-the-procurement-legal-boundary.md); a cell-level score of 2 or 3 must cite a specific GA-documented capability.

Continue to [chapter 4](04-ai-governance-platform-honesty-check.md) for the AI-governance-platform landscape and the marketed-vs-shipped agent-coverage honesty check.
