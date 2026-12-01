# exercise-01: RBAC / ABAC / ReBAC / Capability model choice drill

**Estimated effort:** 2 hours

## Objective

Produce a defensible **authorization-model decision** — RBAC, ABAC, ReBAC, capability-only, or an explicit composition — for four heterogeneous agent fleets at *NimbusFinance*, and justify each choice against the composite agent principal from chapter 1. The output is a memo that a security-architect reviewer will accept or reject; the goal is to practise making the model choice early enough that the policy craft in chapters 3–5 has a stable foundation.

## Prerequisites

- Chapter 01 — *Choosing the authorization model for an agent*.
- Chapter 02 — *The PDP / PEP split for the agent authorization plane*.
- mod-302 chapter 03 — *Token exchange for on-behalf-of chains* (for the capability layer baseline).

## Problem statement

*NimbusFinance* runs four agent fleets in production. For each, decide the authorization model(s) and justify the choice. Assume the OAuth 2.1 capability substrate from mod-302 is already in place.

### Fleet A — `RateQuoteAgent` (10 instances, read-only)

- Reads from three pre-approved internal pricing APIs; returns a numeric quote.
- No writes; no PII; same behaviour regardless of who the calling user is.
- Operates in a single region; all agents are version-pinned.

### Fleet B — `UnderwritingAgent` (120 instances, read-write, tiered)

- Reads applicant documents stored in a document service.
- Writes an underwriting decision scoped to a (region, product line, tier) tuple.
- Agent version, deployment region, and operator tier all matter to each decision.
- Operates under a router agent that dispatches to it on behalf of a human underwriter.

### Fleet C — `ClientInboxAgent` (800 instances, read-write, graph-shaped)

- Triages a **shared team inbox** on behalf of the inbox owner.
- Replies to emails when authorised by the owner's delegation settings.
- Inboxes may be shared with a specific user, a team, or a role.
- A reply must inherit the original user's permission to read the message.

### Fleet D — `DataExportAgent` (20 instances, high-blast-radius)

- Exports a user-chosen subset of a data warehouse to an authorised sink.
- Per-request scope: the user names specific tables, columns, row filters, and a sink.
- Each export is a one-shot; no standing capability exists.
- Policy must forbid any export the user did not explicitly ask for this session.

## Requirements

Deliver one memo, `authorization-model-memo.md`, with the following sections.

### 1. Decision table

For each fleet, produce one row:

| Fleet | Primary model | Composition with | Why (one sentence each) |
|---|---|---|---|

For composition, name specifically whether the fleet uses a capability baseline plus one of {RBAC, ABAC, ReBAC}, or an explicit stack (e.g., `capability + ABAC + ReBAC`).

### 2. Per-fleet justification (1 page each)

For each fleet, answer:

- **What is the resource topology** (flat catalogue / attribute-rich catalogue / graph of shared resources / per-session-only capability)?
- **Does identity propagation across a chain matter**? If yes, how deep does the chain go?
- **Which attributes of the composite principal are load-bearing** for the decision (`user.roles`, `user.attrs.*`, `agent.version`, `agent.tier`, `session.acr`, `chain`, `purpose`)?
- **Why this model and not an alternative** — explicitly rule out at least one plausible alternative per fleet.
- **How does the capability layer narrow the authorization** (what does the token carry for this fleet)?

### 3. Anti-patterns refused

For each fleet, name one anti-pattern (from chapter 1's list or your own) that a naive design would reach for, and explain why you are refusing it.

### 4. Open questions for the risk owner

For each fleet, list one or two questions you would ask the risk owner before writing the actual policy. (These become inputs to the tier matrix for mod-307 and the step-up matrix for chapter 7.)

### 5. Fleet-level summary

Is one PDP enough to serve all four fleets, or do you recommend splitting the authorization plane? Justify. (Spoiler: one PDP is almost always the right answer; the exercise is to defend why.)

## Starter guidance

- The **resource topology** is often the deciding factor. If it is a graph, ReBAC is usually right regardless of what else is going on. If it is flat and the subject is the only variable, RBAC is enough.
- The **capability layer is always on**. The question is which decision model *the AS uses to decide which capabilities to mint*.
- A fleet whose authorizations are entirely per-session (Fleet D) rarely needs RBAC or ReBAC at all — the RAR catalogue + ABAC does it, with the capability layer carrying the narrow authorization.
- For Fleet C, think about how "the agent inherits the user's view on a shared doc" is modelled. The chapter-1 "pattern C" is the recommended path.

## Acceptance criteria

- The memo has four fleet decisions with explicit per-fleet justifications.
- Every decision names the **composition** (capability + what) — not just "ABAC" or "ReBAC" alone.
- Every justification cites which composite-principal attributes are load-bearing.
- Every per-fleet section names and refuses at least one anti-pattern.
- Every per-fleet section lists at least one open question for the risk owner.
- The fleet-level summary takes a position on one-PDP vs split and defends it.

## Stretch goals

- Add a **fifth fleet** of your own invention — an on-prem desktop agent for financial advisors — and apply the same framework.
- Extend the memo with the **PEP topology** for each fleet: where are the enforcement points, and does any of them need an additional authorization layer beyond the shared PDP?
- Draft the **first-cut RAR catalogue** for Fleet D — three or four `authorization_details.type` entries, with required fields.
- For Fleet C, sketch the ReBAC schema (types and relations) that models shared inboxes and message inheritance — this is the on-ramp to exercise 04.
