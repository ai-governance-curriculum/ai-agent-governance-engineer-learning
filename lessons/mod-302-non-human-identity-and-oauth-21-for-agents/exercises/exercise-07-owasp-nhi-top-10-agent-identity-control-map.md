# exercise-07: OWASP NHI Top 10 agent-identity control map

**Estimated effort:** 2 hours

## Objective

Produce the **NHI Top 10 attestation** for one specific agent — a per-agent control map listing, for each of the ten NHI failure modes, (a) the chapter-1-through-8 primitive that defeats it, (b) the concrete acceptance test that evidences the defence, and (c) the test's current status. The result is the one-page artifact a release-gate review (mod-307 / mod-305) reads to pass or block.

## Prerequisites

- Chapter 09 — *OWASP Non-Human Identities Top 10 as the test oracle*.
- [OWASP Non-Human Identities Top 10 (2025)](https://owasp.org/www-project-non-human-identities-top-10/).
- Working familiarity with chapters 1–8 primitives.

## Problem statement

You are the AI Agent Governance Engineer responsible for approving a specific agent for production:

- **InvoiceReviewAgent** — a confidential service agent running in Kubernetes, acting on behalf of finance-team users to triage incoming vendor invoices against an ERP MCP server. T2.
- Uses Authorization Code + PKCE at bootstrap (user signs in and delegates), then Token Exchange for subsequent calls.
- SPIFFE-attested (chapter 7) in the `finance-ops` namespace.
- DPoP-bound access tokens (chapter 4).
- RFC 9068 agent JWT profile from chapter 5.
- 10-minute access-token lifetime; rotated DPoP-bound refresh tokens.

The release gate requires a complete NHI Top 10 attestation before T2 production approval.

## Requirements

Deliver the NHI Top 10 attestation.

### File — `nhi-top-10-attestation-invoice-review-agent.md`

For each of the ten NHI Top 10 items, produce an entry in this shape:

```
### NHI<N> — <title>

- Failure mode (one sentence):
- Primitive that defeats it (chapter reference + specific RFC / design choice):
- Acceptance test (specific input, specific expected output, specific failure mode checked):
- Test implementation path (path to script / policy test / integration test):
- Current status: PASS / FAIL / PENDING
- If FAIL: specific remediation and owner.
- If PENDING: blocker and ETA.
```

The ten items:

1. NHI1 — Improper offboarding
2. NHI2 — Secret leakage
3. NHI3 — Overprivileged NHIs
4. NHI4 — Insecure authentication
5. NHI5 — Overused credentials
6. NHI6 — Insecure cloud deployment configurations
7. NHI7 — Long-lived secrets
8. NHI8 — Environment isolation failures
9. NHI9 — NHI reuse (identity drift)
10. NHI10 — Human use of NHI

Additional sections:

#### A. Summary line

Single line at the top: "Overall status: READY FOR T2 / BLOCKED (reasons)."

#### B. Cross-references to earlier module artifacts

- Chapter 2 DCR design for this agent.
- Chapter 4 DPoP / mTLS decision.
- Chapter 5 JWT profile.
- Chapter 7 SPIFFE setup.
- Chapter 8 assurance triple.

#### C. Operational wiring

How does this attestation get re-run?

- **On every deploy** — which CI steps re-run which test?
- **Periodically** — what cadence? (e.g., NHI1 offboarding test runs nightly; NHI7 long-lived-secret scan runs weekly.)
- **On change** — when the agent's DCR registration, SPIFFE registration, or JWT profile changes, which tests re-run?

#### D. Explicit non-coverage

State which failure modes are **not** addressed by this module's primitives alone and point at the module that closes the gap. For example:

- NHI6 (cloud config): *partially* addressed by SPIFFE workload attestation; the rest is CSPM tooling (out of scope for this role, handled by mod-310 vendor + platform team).
- NHI9 (identity drift): detection depends on audit queries (mod-308); this attestation records that the audit is in place.

## Acceptance criteria

- All ten NHI items have a full entry with no `TBD`.
- Each primitive cited references a specific chapter *and* the specific RFC / standard.
- Each acceptance test is executable in principle — a human engineer should be able to pick up the test and run it.
- Tests that cannot run today are marked PENDING with a specific ETA and blocker.
- The operational-wiring section is specific (CI step names, cadences, triggers).
- The non-coverage section is explicit — do not pretend NHI6 is fully addressed by this module.

## Stretch goals

- Implement at least three of the acceptance tests as runnable scripts (pytest / bash / Rego / curl + jq). Attach them.
- Build a **continuous-attestation dashboard** mock-up — what the attestation looks like at `t = -30 days` through `t = now` for the agent. Which tests tend to flap? Which are green-forever? Which drift silently?
- Extend the attestation to **cover a second agent** — a desktop-embedded agent — and show which NHI items change answer because the topology changes.
- Produce the **governance-council one-pager** summarising "we pass NHI 1–10 for this agent" in language a VP can read in 30 seconds. One table, no RFC numbers in the primary content.
