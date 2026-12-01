# exercise-05: RFC 9396 Rich Authorization Requests drill

**Estimated effort:** 2 hours

## Objective

Author the **RAR type catalogue** and the end-to-end **narrow-authorization flow** for two agent actions, and demonstrate that the resulting tokens carry a strictly narrower envelope than what static OAuth scopes would have granted. Produce the chapter-6 "wrong way vs right way" side-by-side as a concrete, inspectable artifact.

## Prerequisites

- Chapter 06 — *Scope minimisation at request time with RFC 9396 RAR*.
- mod-302 chapter 03 — *Token exchange for on-behalf-of chains* (for audience narrowing with RFC 8707 resource indicators).
- [RFC 9396](https://www.rfc-editor.org/rfc/rfc9396), [RFC 9126 (PAR)](https://www.rfc-editor.org/rfc/rfc9126), [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707) handy.

## Problem statement

*NimbusFinance*'s `SalesAgent` fleet needs to perform two actions per typical session on behalf of the acting user:

- **Action A — `catalog:read`** — read catalogue entries for a specific customer.
- **Action B — `quotes:write`** — write a quote for the same customer, with amount ceiling and purpose constrained.

Design the RAR catalogue, the PAR request, and the issued-token shape. Also design the drop-unused-scope reclamation pipeline for the fleet.

## Requirements

Deliver a directory `rar-drill/`.

```
rar-drill/
  catalog/
    rar-types.md             (the RAR type catalogue — human-readable)
    rar-types.schema.json    (JSON Schema for each type's field_schema)
  flow/
    01-par-request.http      (an HTTP file with the PAR request)
    02-par-response.json
    03-authorize-request.txt (the redirect URL after PAR)
    04-token-request.http
    05-token-response.json   (the issued token's full decoded payload)
  comparison/
    without-rar.md           (the chapter-6 "wrong way" — static scopes)
    with-rar.md              (the chapter-6 "right way" — narrow authorization_details)
    diff-analysis.md         (what the agent can and cannot do under each)
  reclamation/
    telemetry-sample.jsonl   (sample observation log of RAR grants and uses)
    reclamation-proposal.md  (which RAR types to deprecate and the path)
  pdp-integration/
    rar-reader.rego          (the Rego from chapter 3's scope.rego, adapted to this catalogue)
    tests/
      rar_tests.rego
  README.md
```

### Catalogue requirements

Two RAR types, fully specified:

#### Type `mcp_action`

- Required fields: `actions`, `locations`, `resources`, `purpose`.
- Optional: `constraints` (map of scalars).
- `purpose` is enum: `{ "draft_quote_for_requesting_user", "research_customer_for_quote", "summarise_catalog_for_user" }`.
- Validation rules documented: each action must be in the PEP catalogue; each location must be in the requested `aud`; `resources` must be addressable in the PDP.

#### Type `email_send`

- Required fields: `to`, `subject_template`, `purpose`.
- Optional: `constraints` (map: `max_sends`, `window_seconds`).
- `purpose` enum: `{ "deliver_quote_to_customer", "confirm_quote_receipt", "notify_internal_approver" }`.
- The `to` field is a list of recipient addresses; policy enforces each recipient is in the customer or internal-approver allowlist.

### Flow requirements

The `flow/` directory walks the end-to-end RAR flow for one session doing both actions:

1. **PAR request** (`01-par-request.http`) — POST to `/par` with `authorization_details` covering both actions, PKCE, `resource` indicators per action.
2. **PAR response** (`02-par-response.json`) — the AS's `request_uri` response, with `expires_in`.
3. **Authorize** (`03-authorize-request.txt`) — the user-agent redirect URL referencing the `request_uri`.
4. **Token request** (`04-token-request.http`) — authorization-code redemption with the PKCE verifier.
5. **Token response** (`05-token-response.json`) — the fully decoded access-token payload, including:
  - `authorization_details` claim (the AS's grant),
  - `aud` (narrow to the quotes server for the write-token; a second token might have `aud = catalog server`),
  - `scope` (empty or minimal — RAR replaces static scope),
  - `cnf` (DPoP thumbprint from mod-302 chapter 4),
  - `act` chain (mod-302 chapter 5).

### Comparison requirements

- `without-rar.md` — what the token would look like with static scopes (`scope = "catalog.read quotes.write"`, no `authorization_details`). Then enumerate everything the agent could do with such a token that it was not meant to.
- `with-rar.md` — the token with RAR, from `05-token-response.json`. Enumerate what the agent can do.
- `diff-analysis.md` — side-by-side table of "attacker-controllable actions" vs "narrow-authorization actions".

### Reclamation requirements

- `telemetry-sample.jsonl` is a synthetic 30-day observation log: one line per issued `authorization_details` entry with fields `fleet`, `type`, `actions`, `resources`, `issued_at`, `uses_within_window`. Include at least one entry type that was granted but never used.
- `reclamation-proposal.md` reads the telemetry and proposes the deprecation path per chapter 6 — observe → propose → shadow-mode → enforce. Name a specific entry type to remove and the shadow-mode duration (7–14 days) with your reasoning.

### PDP integration

- `rar-reader.rego` extends the chapter-3 `scope.rego` to read your catalogue's `mcp_action` and `email_send` entries.
- Tests cover at minimum:
  - RAR entry with matching action, location, resource, purpose → allow.
  - RAR entry with wider scope than requested → still only authorises the narrow subset.
  - Request for an action not in any RAR entry → deny.
  - Request for an `email_send` with a recipient not in `to` → deny.
  - Request exceeding `constraints.max_sends` → deny.

## Starter guidance

- Keep the catalogue **enum-first**. Free-text `purpose` is a persistent design regret.
- The PAR response should be minimal — RFC 9126 says `request_uri` + `expires_in` are enough.
- For the comparison, be specific. "The agent could email anyone" is not specific; "the agent holds `email.send` with no recipient constraint, so an LLM confused by a prompt injection could send the quote to an arbitrary address" is.
- Model the audit records your reclamation pipeline reads — one entry per grant, one per use, keyed by RAR entry ID (synthetic UUIDs are fine).

## Acceptance criteria

- Two RAR types fully defined (required fields, optional fields, enum domains, validation rules).
- The HTTP flow files are **complete and runnable** — a reviewer can `curl` the PAR request against a mock AS and the structure holds.
- Token payload includes the full `authorization_details`, narrow `aud`, DPoP `cnf`, and `act` chain.
- Comparison enumerates at least five specific "extra" actions a static-scope token would permit that the RAR token denies.
- Reclamation proposal names a specific RAR entry to deprecate, cites the telemetry, and names the observation / shadow / enforce timeline.
- PDP tests all pass against the authored `rar-reader.rego`.

## Stretch goals

- **Chain of narrows.** Extend the flow with an RFC 8693 token exchange — the sales agent exchanges its initial token for a token for the catalog MCP server with only the `mcp_action` entry for `catalog:read`. Show the `authorization_details` strictly narrowing.
- **RAR parse fuzzer.** Author a fuzzer that submits malformed `authorization_details` payloads and verifies the AS rejects them per RFC 9396 §4 error responses.
- **Catalogue versioning.** Add a `v2` of the `mcp_action` type that introduces a new optional field. Document the migration path — existing clients submitting v1 payloads must keep working; new clients can use v2.
- **AS implementation dry-run.** Write a 100-line Python mock that implements RAR validation against your schema and emits the issued-token payload. Not production-grade — enough to show the shape.
