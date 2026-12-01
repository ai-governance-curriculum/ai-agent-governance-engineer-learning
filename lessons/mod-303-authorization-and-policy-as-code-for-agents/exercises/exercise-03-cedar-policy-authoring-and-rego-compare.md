# exercise-03: Cedar policy authoring and Rego comparison

**Estimated effort:** 3 hours

## Objective

Port the Rego bundle from exercise-02 into [AWS Cedar](https://www.cedarpolicy.com/), and produce a structured **substrate-comparison memo** that would let a VP of engineering choose between self-hosted OPA/Rego, self-hosted Cedar, [AWS Verified Permissions](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html), and [Permit.io](https://www.permit.io/) as the agent-authorization substrate.

## Prerequisites

- Chapter 03 — *OPA and Rego policies for the composite agent principal*.
- Chapter 04 — *Cedar policies and the managed-substrate decision*.
- Exercise-02 completed — you have a working Rego bundle.
- [Cedar CLI installed](https://docs.cedarpolicy.com/getting-started/cedar-cli.html) or the Cedar SDK in your language of choice.

## Problem statement

Port the `underwriting:write_decision` policy from exercise-02 to Cedar. Keep the same requirements (1–8 from exercise-02). The port is not literal — Cedar's schema, entity parentage, and `advice` grammar push you into a different structural shape than Rego, and the exercise is to produce *idiomatic* Cedar, not a transliteration.

Then write a comparison memo from the perspective of a staff engineer who is picking the substrate for *NimbusFinance*'s agent plane.

## Requirements

Deliver a directory `underwriting-cedar/` and a memo `substrate-comparison-memo.md`.

### Part A — Cedar port

```
underwriting-cedar/
  schema/
    customer-ops.cedarschema
  policies/
    underwriting.cedar
    sanctions.cedar
    incident.cedar
  entities/
    fixtures.json          (sample User, Agent, Session, Chain, Applicant entities)
  tests/
    cedar/
      underwriting.cedartest.yaml
      sanctions.cedartest.yaml
      incident.cedartest.yaml
    golden/
      must_allow.jsonl
      must_deny.jsonl      (parity with exercise-02)
  README.md
```

Authoring requirements:

- The **schema** declares typed entities for `User`, `Agent`, `Session`, `Chain`, and `Applicant`, with parentage expressing the "agent on behalf of user" link (`Agent.on_behalf_of: User`).
- The **step-up obligation** uses Cedar's `advice` (or, if your Cedar version does not support `advice`, a documented policy-ID convention) and the exercise-02 golden corpus parity test holds.
- Every policy is annotated with an `@id("underwriting.1")` identifier so the regression suite can refer to it.
- `cedar validate --schema schema/ --policies policies/` passes with no errors.
- `cedar test tests/cedar/` passes.
- Golden corpora from exercise-02 produce the same decisions in both engines; author a comparator script that reports per-case agreement.

### Part B — Comparison memo

The memo evaluates four substrates against the chapter-4 axes. Layout:

#### §1 — Executive summary (one paragraph)

The recommendation and the two deciding factors.

#### §2 — Axis-by-axis comparison

For each of the five axes from chapter 4 (expressibility, performance, auditability, analysability, operability), score the four substrates with a one-paragraph justification each.

| Axis | OPA / Rego | Cedar (self-hosted) | AWS Verified Permissions | Permit.io |
|---|---|---|---|---|

Use the actual experience of porting the policy — not just the spec sheets.

#### §3 — Scenario-based pick

For each of five scenarios, pick the substrate and justify:

1. *NimbusFinance* runs multi-cloud (AWS + GCP + on-prem), ~2000 agent instances across four fleets.
2. *CoastalBank* runs AWS-only, needs AVP's Cognito integration, and has strict regulatory requirements that benefit from formal analysis.
3. *StartupX* has 20 engineers total, one agent fleet, needs non-engineer policy authoring (legal, product).
4. *EnterpriseLegacy* already runs OPA at scale for admission control and infra policy; agents are being added.
5. *PharmaResearch* has 200 agent instances across 30 research projects, each project has its own policy nuances.

#### §4 — What the port exposed

A short section (half a page) on what you learned in the port: where Cedar's type system caught something Rego accepted silently; where Rego expressed something Cedar could not; where Cedar's `advice` or Rego's obligations felt clearer.

#### §5 — Decision owners and next steps

Who signs off on a substrate choice (names the roles, not the people). What the next steps are for each candidate — what evaluation remains, what POCs are needed.

## Starter guidance

- Model the chain in Cedar as a **`Chain` entity** containing a `members: Set<Agent>` relation, plus `first: User` and `last: Agent` scalars. The delegation check becomes attribute predicates over `Chain`.
- For requirement 6 (step-up), Cedar `advice` carries the obligation payload. If your engine does not have advice, use a **policy ID convention**: step-up policies are named `step-up.*`, and the PEP infers "step-up required" from the determining policy IDs. Document the convention in the README.
- For requirement 8 (incident mode), model `incident_mode` as a context `Bool`. Cedar schemas forbid mutable globals by design.
- For the comparison, **run the same workload** through both engines (e.g., 10,000 random inputs drawn from the golden corpora with mutations) and report evaluation times. Do not rely on spec-sheet benchmarks.
- Cedar analysis (`cedar analyze`) is your friend for §4 — the "where did the type system catch something" entries often come straight from `cedar validate` output.

## Acceptance criteria

- `cedar validate` passes with no errors.
- `cedar test tests/cedar/` passes.
- The parity comparator reports 100% agreement between Rego and Cedar on both must-allow and must-deny golden corpora.
- The memo covers §1–§5 above, each section at least half a page, each scenario justified in its own paragraph.
- The memo names a specific recommended substrate (not "it depends") and defends it.
- §4 names at least one concrete finding from the port (something Cedar's types caught, something Rego expressed more directly, or similar).

## Stretch goals

- **Formal analysis.** Use `cedar analyze` (or the Cedar analyzer CLI) to assert "the new policy set does not grant anything the old one did not grant" across a schema-bounded space. Attach the analysis report.
- **Benchmark.** Microbenchmark both engines against 100,000 generated inputs. Report p50 / p99 / p999 evaluation times. Repeat under three policy sizes (10, 100, 500 policies). Discuss when one engine's latency becomes a decision factor.
- **Managed POC.** Set up a free-tier AVP or Permit.io trial, load the Cedar (AVP) or Rego (Permit.io) bundle, and measure end-to-end PDP call latency from a sample client. Discuss managed vs self-hosted trade-off with concrete numbers.
- **ReBAC overlay.** Extend the schema with `Document` and `Team` entities and demonstrate the chapter-4 ReBAC gap — show that Cedar cannot express a transitive "any member of a team that can view the parent folder can view the child doc" rule without a tuple-store overlay. The exercise is to make the gap concrete, not to solve it in Cedar.
