# exercise-03: Production-readiness checklist drill

> Companion to [chapter 4 — The production-readiness checklist](../04-production-readiness-checklist.md).

**Estimated effort:** 3 hours

## Objective

Operate the six-item production-readiness gate end-to-end for `support-triager-01`. Produce the per-item evidence artefacts, the signed combined readiness record, a validator that re-asserts the gate deterministically, and a dry-run of two deliberate failure modes where the checklist correctly refuses to sign off.

The point of this exercise is to internalise that "we're ready" is a bundle, not an assertion. If you cannot produce the bundle, you are not ready.

## Scenario

Exercise-01 produced the intake. Exercise-02 produced the certification. The agent `support-triager-01` has just passed certification — tier 2, expires in six months. You now operate the readiness gate.

Available platform-side evidence (assume the platform engineer produced these artefacts; you consume them):

- NHI: SPIFFE ID `spiffe://corp.example.com/support-triager-01`, SVID lifetime 3600s, OAuth client `agent-support-triager-01`, DCR mode `gated`, DPoP enforced.
- Policy bundle: `bundles/support-triager-01@v2`, PDP target `opa-prod`, regression 318/318 pass, coverage flags all `true`, fence hash matches certification.
- MCP approvals: `zendesk-mcp` (scopes `tickets:read`, `tickets:comment`), `product-catalog-api` (scopes `products:read`). Pricing API is explicitly absent.
- Observability: OTel-GenAI stream `genai-stream-prod`, receipt sink `s3://audit-receipts/support-triager-01/`, retention 730 days, emission verifier last pass 2 hours ago.
- Incident playbook: `playbooks/support-triager-01/v1.md`, signed by governance engineer + risk engineer + security architect, tabletop last run 60 days ago.
- Decommission runbook: `runbooks/support-triager-01/decommission.md`, six surfaces listed, dry-run pass 7 days ago, all six surfaces covered.

## Prerequisites

- Chapter 4 read carefully — six items, per-item evidence shapes, gate checks.
- Exercise-02's `CertificationRecord` for `support-triager-01` available.
- Skim [mod-302 chapter 7](../../mod-302-non-human-identity-and-oauth-21-for-agents/07-spiffe-svids-as-workload-identity-substrate.md) for the SPIFFE SVID content.

## Deliverables

Place under `project-302/.../exercise-03/`:

1. **`evidence/nhi.yaml`**, **`evidence/policy-bundle.yaml`**, **`evidence/mcp-approvals.yaml`**, **`evidence/observability.yaml`**, **`evidence/playbook.yaml`**, **`evidence/decom-runbook.yaml`** — one file per checklist item, each matching the shape from chapter 4.
2. **`schemas/readiness-item-*.schema.json`** — one schema per item, enforcing required fields and the gate-check constraints (e.g., `svid_lifetime_seconds <= 3600`, `receipt_retention_days >= 730` for tier ≤ 2, `coverage_flags all true`).
3. **`gate/readiness_gate.py`** — the combined-gate function. Inputs: tier, certification record, six item evidences. Outputs: either a signed `ProductionReadinessRecord` or a structured rejection list.
4. **`records/support-triager-01.readiness.json`** — the signed happy-path readiness record for `support-triager-01` with signatories as in chapter 4.
5. **`drills/fail-skipped-decom.md`** and **`drills/fail-stale-tabletop.md`** — two short drill narratives (≤ 1 page each):
   - *fail-skipped-decom*: attempt to pass readiness without a decommission dry-run on file. Show the gate rejection reason and the remediation plan.
   - *fail-stale-tabletop*: the playbook tabletop is 200 days old, agent is tier-2. Show the rejection and whether the correct remediation is a fresh tabletop or a tier review.
6. **`README.md`** — max 300 words — explain:
   - Which item of the six is the one you most expect to see neglected in a real org, and how your gate catches the neglect.
   - How your gate handles a scenario where `MCP approvals` lists a scope that is *in* the approval but *not* on the agent's registered capability fence (hint: it is still a rejection; think about which rule catches it).
   - Any invariant you encoded that chapter 4 does not list verbatim, with justification.

## Steps

1. **Fill the six evidence files first, in order.** Each file is one item.
2. **Write the per-item schema immediately after the evidence** to encode its required shape, then run the schema against the evidence to catch typos.
3. **Write the combined gate.** It should compose the per-item schemas, then apply the cross-item rules — fence hash equality, scope allow-list vs fence, tier-dependent freshness.
4. **Generate the record.** Mirror chapter 4's record example exactly.
5. **Run the two drills.** Each drill is a specific mutation; the rejection must name the specific rule.

## Acceptance criteria

- All six evidence files validate against their respective schemas.
- Happy-path gate produces a record identical in shape to chapter 4's example.
- Both failing drills produce rejection messages that name the specific rule and the specific field.
- Cross-item rules are present and tested: (a) fence hash matches certification; (b) MCP scopes match the intake fence; (c) retention meets tier floor; (d) tabletop freshness per tier.
- The gate is pure (no network, no file IO inside the gate function).
- All six surfaces are listed in the decommission-runbook evidence file — missing even one is a rejection.
- Your `README.md` explicitly answers the three questions.

## Stretch goals

- Add a seventh item of your choice that your organisation would require (e.g., secrets-manager binding, data-catalogue owner entry, cost-budget linkage). Specify its schema, add it to the gate, and justify why the floor should be seven rather than six.
- Produce an auditor-facing rendering of the readiness record as Markdown with every reference followed and every digest printed. No handwritten content; mechanical transform.
- Design a *refresh* subroutine: the gate accepts a prior record plus an updated item, and outputs a new record whose non-refreshed items are carried by reference but whose refreshed item is re-signed. Reject if the refresh changes the fence hash.

## How this fits the capstone

The readiness record produced here is the "ready for production" signal in `project-302`. The next exercise ([exercise-04](exercise-04-scim-2-0-provisioning-for-agent-identities.md)) consumes the NHI item (`evidence/nhi.yaml`) to drive SCIM fan-out.
