# exercise-04: OpenFGA ReBAC model for agent chains

**Estimated effort:** 3 hours

## Objective

Author an [OpenFGA](https://openfga.dev/) model and a corresponding tuple fixture that correctly authorises three common agent scenarios — shared documents, team-delegated inboxes, and project-scoped resources — and demonstrates **identity propagation** from a user through a delegation chain to the actual ReBAC check. Prove the model with a test harness that catches the chapter-5 anti-patterns.

## Prerequisites

- Chapter 01 — *Choosing the authorization model for an agent* (for the "capability + ReBAC + ABAC" composition).
- Chapter 05 — *OpenFGA / SpiceDB ReBAC models for agent chains*.
- [OpenFGA installed locally](https://openfga.dev/docs/getting-started/install-sdk) (`fga` CLI + the OpenFGA server, or a Docker Compose install).

## Problem statement

*NimbusFinance* operates the `ClientInboxAgent` fleet (Fleet C from exercise-01). Users share inboxes with other users or with teams; agents triage and reply on behalf of inbox owners and delegates.

Model the following resources and relationships:

- **Users** (`user`) and **agents** (`agent`). Agents link to a single operating user via `operator` and may act for that user via `may_act_for`.
- **Teams** (`team`) with `member` relation on users.
- **Inboxes** (`inbox`) with:
  - `owner` (single user),
  - `delegate` (users and team members),
  - `reader` (delegates and owner — composed via rewrite),
  - `responder` (delegates and owner — composed via rewrite).
- **Messages** (`message`) with `parent_inbox` tuple-to-userset inheritance for `reader` and `responder`.
- **Projects** (`project`) with:
  - `owner`,
  - `member` (users and team members),
  - `shared_with_team` (teams).
- **Documents** (`document`) with:
  - `owner` (single user),
  - `editor` (users and team members),
  - `viewer` (users, team members, project members via `parent_project`).
- Documents have `parent_project` to inherit `viewer` from project membership.

## Requirements

Deliver a directory `inbox-rebac/`.

```
inbox-rebac/
  model.fga                     (the OpenFGA DSL model)
  tuples/
    fixture-basic.json          (minimal tuples to make the tests run)
    fixture-shared-team.json    (adds a team-delegated inbox)
    fixture-project-nested.json (adds project with nested documents)
  tests/
    openfga/
      shared-doc.fga.yaml
      team-inbox.fga.yaml
      project-nested.fga.yaml
      agent-chain-propagation.fga.yaml
    harness/
      run_tests.sh              (runs fga model test against all .fga.yaml)
      anti_patterns_check.sh    (asserts the anti-patterns fail — see below)
  README.md
```

### Model requirements

- Use OpenFGA DSL schema version 1.1.
- All relations are explicitly type-restricted.
- `inbox#reader` and `inbox#responder` are composed from direct assignment, delegate, and owner.
- `message#reader` and `message#responder` inherit from `parent_inbox`.
- `document#viewer` inherits from both direct assignment, team membership, and `parent_project#member`.
- `agent#may_act_for` is a simple `user` relation — do NOT model agent-side tuples that duplicate user permissions (anti-pattern pattern B from chapter 5).

### Test requirements

Each `.fga.yaml` file tests at least:

- **Positive cases** — "owner can read", "team delegate can respond", "project member can view nested doc".
- **Negative cases** — "non-team-member cannot read team inbox", "removed delegate cannot respond after tuple deletion", "user not in project cannot view nested doc".
- **Agent-chain propagation** (`agent-chain-propagation.fga.yaml`):
  - Model an agent `agent:inbox-triage-i-01` with `may_act_for @ user:carol`.
  - The check `check(message:m-01#reader, user:carol)` returns true via team delegation.
  - The check `check(message:m-01#reader, agent:inbox-triage-i-01)` returns **false** — proving the chapter-5 lesson that ReBAC checks go against the user, not the agent.
  - A docstring at the top of the file explaining why both checks exist and what the positive case for the agent would look like (hint: it is an ABAC / capability check, not a ReBAC one).

### Anti-pattern checks (`anti_patterns_check.sh`)

The script loads a deliberately-wrong tuple set and asserts the wrongness is detectable:

1. **Agent-per-tuple fan-out.** A tuple `message:m-01#reader@agent:inbox-triage-i-01` is written in addition to the proper user grant. Script shows this works but demonstrates why it does not scale (count how many extra tuples a 100-agent fleet needs — assert the count and print it).
2. **Attribute-as-relation.** A tuple `message:m-01#classification_secret@*` is written. Script asserts this compiles but is semantically wrong (no `classification_secret` rule should consume it) and prints a warning.
3. **Model mutation without versioning.** Script writes a model, loads tuples, then mutates the model (e.g., removes a relation) without changing the model id. Script asserts the resulting state is non-deterministic and prints a warning.

Each anti-pattern should **exit zero with a warning printed**, not fail — the point is to make the anti-patterns executable and observable.

### Consistency-token drill

Add a `tests/consistency.sh` script that:

1. Writes a tuple sharing `document:q4-plan` with `team:sales-eng`.
2. Immediately (without waiting) issues a check with and without the write's `openfga-token`.
3. Reports whether the check without the token sometimes returned false under load (indicating staleness).

The script does not need to reliably reproduce the race; it needs to demonstrate the mechanism exists and document when to pass the token.

## Starter guidance

- Start from chapter 5's example model and extend. Do not try to design from scratch.
- Use OpenFGA's [playground](https://play.fga.dev/) for initial model iteration; it visualises the graph as you type.
- For the agent-chain propagation test, carry only `may_act_for` in the ReBAC model. All chain-shape checks happen in the capability + ABAC layer (chapter 3 / 4) — do not re-model the chain in ReBAC.
- For the anti-patterns: write the warnings clearly. "This fan-out produces N additional tuples; N scales with the number of agents" is useful. "Bad" is not.

## Acceptance criteria

- `fga model test tests/openfga/` passes all scenarios.
- Positive and negative checks exist for each resource topology (doc, inbox, project).
- The agent-chain propagation test contains both the user-side allow and the agent-side deny, with a docstring explaining the invariant.
- `anti_patterns_check.sh` runs cleanly, demonstrating each anti-pattern with a warning message that explains the failure mode.
- README documents how to run the OpenFGA server locally, how to load each fixture, and how to run the tests.

## Stretch goals

- **SpiceDB parity.** Port the model to [SpiceDB's `zed` language](https://authzed.com/docs/spicedb/concepts/schema) and re-run the tests. Report any semantic divergence you hit.
- **Bulk-revoke drill.** Script a bulk tuple deletion ("revoke every tuple referencing `user:carol` as a delegate") and measure how long it takes for 10k tuples; discuss how this interacts with CAEP bulk-revoke in chapter 8.
- **ReBAC + ABAC composition.** Wire the OpenFGA check into the Rego bundle from exercise-02 (use the [OPA built-in integration](https://openfga.dev/docs/integrations/opa-integration)). Show a complete end-to-end decision: ABAC gates the agent-side (tier, fingerprint); ReBAC gates the user-side (can the user read this message); the PDP conjoins them.
- **List-objects enumeration.** Add a test that enumerates every message the acting user can respond to across 1000 fixture messages, and measure end-to-end latency. Discuss when `list_objects` becomes the right PEP call versus per-request `check`.
