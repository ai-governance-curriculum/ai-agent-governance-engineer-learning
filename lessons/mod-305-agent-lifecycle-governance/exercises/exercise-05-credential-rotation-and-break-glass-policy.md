# exercise-05: Credential rotation and break-glass policy

> Companion to [chapter 6 — Credential-rotation discipline and the break-glass policy](../06-credential-rotation-and-break-glass.md).

**Estimated effort:** 2 hours

## Objective

Produce the governance artefacts that make `support-triager-01`'s credential surface auditable: a written rotation policy for each credential tier, the policy-as-code that enforces lifetime ceilings, a specification of the break-glass vault and workflow, a signed break-glass issuance record for a constructed incident, and a post-event review template with the specific questions your organisation will ask after every break-glass event.

The point is to prove that "short-lived credentials" and "break-glass" are both operational and auditable — not aspirational.

## Scenario

`support-triager-01` is tier-2. Its credentials:

- SPIFFE SVID: issued by SPIRE, 1-hour lifetime default.
- OAuth access token: short-lived, with DPoP sender-constraint.
- Zendesk: SCIM-provisioned with short-lived OAuth; Zendesk supports rotation.
- Snowflake: JWT-based key-pair with 24-hour rotation.
- Slack: bot OAuth token, rotation-capable.
- Pricing API: internal; mTLS with short-lived certificates minted by SPIRE.

Constructed incident for the break-glass drill: on 2026-12-29 at 02:37 UTC the SPIRE server in us-east-1 lost its signing key during a failed rotation. All SVIDs in the region began failing attestation. The on-call operator (invented: `alex.ng@corp.example.com`) requested break-glass for a Zendesk restricted token to restore the agent's ability to post status updates while the SPIRE outage is resolved.

## Prerequisites

- Chapter 6 read carefully — three-tier credential model, SPIFFE SVID baseline, break-glass record and vault, post-event review.
- Exercise-03's NHI item available.
- Skim [OWASP NHI Top 10](https://owasp.org/www-project-non-human-identities-top-10/) entries NHI1 and NHI7.

## Deliverables

Place under `project-302/.../exercise-05/`:

1. **`policy/credential-policy.md`** — the governance policy document for the agent fleet. Minimum contents:
   - The three credential tiers with lifetimes for each and the tier-dependent ceilings from chapter 6.
   - The ban on long-lived secrets stated as a rule, with the 24-hour threshold and the "no rotation hook" clause.
   - The break-glass policy in prose, including when break-glass is for and when it is not.
   - The rotation infrastructure's own governance invariants (identity, receipts, SLOs).
2. **`policy/credential-lifetime.rego`** — rego rules enforcing:
   - SPIFFE SVID lifetime ≤ 3600s for all agents; ≤ 900s for tier-1.
   - OAuth access-token lifetime ≤ tier-table caps.
   - Refresh-token lifetime ≤ tier-table caps; banned for tier-1.
   - Sender-constraining (DPoP or mTLS) required for tier-1 and tier-2.
   - `credential.kind in {long-lived-apikey, static-service-account-json, pinned-cert-over-24h}` → deny, unless `break_glass_issuance_id` is present and current.
3. **`vault/break-glass-vault.yaml`** — the break-glass vault specification. Minimum fields: sealing HSM key reference, dual-approver requirement, auto-destruct enforcement, independent audit configuration, approval-signatory roles, forensic-access break-glass sub-policy.
4. **`incident/bg-issuance-2026-12-29.json`** — the signed break-glass issuance record for the constructed scenario, matching chapter 6's record shape. Lifetime must be ≤ 4 hours; signatories must be two on different reporting lines; auto-destruct timestamp present.
5. **`review/post-event-review.md`** — the post-event review template with your organisation's specific questions. Minimum question coverage:
   - Was break-glass actually required?
   - Did the narrowed scope hold through the window?
   - Did the credential auto-destruct on time? If not, why?
   - What tooling gap would remove the need for break-glass in this class of incident?
   - What follow-up actions are opened and who owns them?
6. **`README.md`** — max 300 words — explain:
   - Where the "25th hour" problem bites — what the policy does if a credential needs 25 hours to complete a legitimate task.
   - Why the break-glass credential is issued to a human rather than directly to the agent — stated in one sentence that would survive to a board briefing.
   - One scenario you can imagine that would require tightening tier-2 OAuth access-token lifetime below the chapter-6 default; how your policy change would be reviewed.

## Steps

1. **Write the policy document first, in prose.** The rego codifies the prose; writing prose first forces decisions the code would hide.
2. **Encode the lifetime ceilings in rego.** Each rule cites the policy document clause by name/anchor.
3. **Specify the vault.** No code — just the invariants and the required discipline.
4. **Produce the break-glass record.** Fill every field from chapter 6's record template; do not elide any.
5. **Draft the review template.** Write questions as if conducting a real review; reject vague prompts.

## Acceptance criteria

- The credential policy document covers all three tiers and the break-glass policy.
- Rego rules compile and reject constructed violating inputs — produce at least five test inputs, three violating and two conforming, with expected outputs.
- The break-glass vault specification lists all invariants from chapter 6.
- The break-glass issuance record has two signatories on different reporting lines, an explicit `auto_destruct_at` within 4 hours of `issued_at`, and a scheduled post-event review.
- The post-event review template's questions are specific, not generic.
- Your `README.md` explicitly answers the three questions.

## Stretch goals

- Author a *rotation-receipts* schema (one entry per rotation event) and show how the chapter-4 observability item would consume these receipts.
- Add a rule that correlates break-glass issuances per month per agent — above a threshold, the rule flags the agent for a policy review (break-glass has become routine, which is the failure mode).
- Specify a *forensic-access* break-glass sub-policy for reading decommissioned agents' retained audit — distinct from the operational break-glass vault, with its own signatories and vault.

## How this fits the capstone

The policy and the vault specification from this exercise are referenced by every other lifecycle artefact in `project-302`. The break-glass record format shows up again in [exercise-06](exercise-06-decommission-and-revocation-runbook.md) if any residual break-glass credential needs to be accounted for at decommission.
