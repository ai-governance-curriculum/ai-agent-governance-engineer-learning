# exercise-03: Token exchange as on-behalf-of substrate

**Estimated effort:** 3 hours

## Objective

Produce the **token-exchange design** for a three-hop delegation chain — user → router agent → specialist agent → MCP server — with scope strictly narrowing, audience strictly rewriting, and the delegation chain reconstructible from the final token alone. Ship the design as a sequence diagram, a worked JWT payload per hop, and a policy-regression test suite that fails the known anti-patterns.

## Prerequisites

- Chapter 03 — *Token exchange for on-behalf-of chains*.
- Chapter 05 — *JWT claim profile* (for the `act` / `may_act` claim shape).
- [RFC 8693 — OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693).

## Problem statement

Your organisation runs a two-agent architecture for customer operations:

- **RouterAgent** — a front-door orchestrator that receives the user's request and dispatches a sub-task to the correct specialist agent.
- **SalesAgent** — a specialist that reads the sales catalog, drafts a quote, and writes it back.

Workflow:

1. End user Alice signs in via Authorization Code + PKCE and authorises RouterAgent to act on her behalf.
2. RouterAgent decides the task should be handled by SalesAgent and delegates to it, preserving Alice's intent.
3. SalesAgent reaches the catalog MCP server to look up items (read-only), then reaches the quotes MCP server to draft a quote (write).

Four tokens are in play across the chain:

- `T_alice` — Alice's initial access token; `aud = https://router.example.com`.
- `T_router→sales` — token Alice's intent flowing through Router into Sales; `aud = https://sales.example.com`.
- `T_sales→catalog` — token for the catalog MCP server; `aud = https://mcp.example.com/catalog`.
- `T_sales→quotes` — token for the quotes MCP server; `aud = https://mcp.example.com/quotes`.

## Requirements

Deliver three artifacts.

### Artifact 1 — `token-exchange-chain.md`

Sections:

#### A. Sequence diagram

A text-based sequence diagram (ASCII or Mermaid) showing every actor and every HTTP request / response in the four-token chain. Each arrow labeled with the token name and the critical claims it carries (`sub`, `act`, `aud`, `scope`).

#### B. Per-hop token-exchange request

For each of the three exchange hops (Alice → Router→Sales; Router→Sales → Sales→Catalog; Router→Sales → Sales→Quotes), produce:

- The full `POST /token` request body with every parameter (`grant_type`, `subject_token`, `subject_token_type`, `actor_token`, `actor_token_type`, `audience`, `scope`, `resource`, `requested_token_type`).
- A paragraph explaining why each parameter has the value it has.
- The full issued-token JWT payload (claims only; no base64 encoding needed) including the nested `act` chain.

#### C. Narrowing and audience invariants

For each hop, state:

- The subject token's `scope` and the requested `scope`; prove the request is a non-strict subset.
- The subject token's `aud` and the new token's `aud`; prove rewriting occurred.
- The `may_act` claim on Alice's original token: what agents does it list, and why?

#### D. Policy decisions at the AS

Describe what the authorization server checks on each exchange request:

- Signature validity of `subject_token` and `actor_token`.
- `may_act` match between subject token and the acting client.
- Scope narrowing enforcement.
- Audience allowlist.
- DPoP binding (chapter 4) if applicable.
- Any additional `authorization_details` (RAR, mod-303) validation.

### Artifact 2 — `token-chain-examples/*.json`

Four JSON files: `t_alice.json`, `t_router_sales.json`, `t_sales_catalog.json`, `t_sales_quotes.json`.

Each contains the token's decoded JWT payload (header + claims) with:

- Full RFC 9068 mandatory claims.
- Full agent-fingerprint claim set from chapter 5 for both subject and actor.
- Nested `act` chain, correctly reconstructing the delegation.
- `cnf` claim (from chapter 4).

### Artifact 3 — `token-exchange-regression-suite.md`

A test suite (pseudocode or runnable, your choice) that covers at minimum:

1. **Positive case** — the correct flow succeeds at every hop.
2. **Scope broadening** — Sales attempts to acquire `mcp:catalog.write` when Alice only granted `mcp:catalog.read`. Must fail with `invalid_scope`.
3. **Audience replay** — Sales presents `T_sales→catalog` to the quotes MCP server. Must fail with 401 (`aud` mismatch).
4. **Missing `may_act`** — an unlisted agent attempts to exchange Alice's token. Must fail with `invalid_grant`.
5. **Missing `act` claim** — SalesAgent configures itself to use impersonation (drop `actor_token`). Policy must detect and flag.
6. **Long-lived subject token** — Alice's token is 30 days old. Policy must refuse exchange (freshness).
7. **Chain reconstruction** — given `T_sales→catalog` alone, the audit pipeline reconstructs the full three-hop chain (Alice → Router → Sales → Catalog).
8. **Cross-tenant leak** — a token with `agent.fleet = "customer-ops"` is presented to an endpoint reserved for `agent.fleet = "finance-ops"`. Policy must refuse.

Each test entry has: setup, action, expected outcome (specific error code or specific audit record), and the chapter / RFC section it corresponds to.

## Acceptance criteria

- Sequence diagram has all four tokens and all three exchange steps.
- Per-hop requests are complete — no `TBD` or placeholder parameter values.
- Each issued-token payload has the correct `act` chain nesting and the correct audience rewrite.
- Scope narrowing is explicit — every exchange shows the subject-token scope set, the requested scope set, and the intersection.
- Regression suite covers all eight cases with specific expected errors.
- Every token example also carries the sender-constraint `cnf` claim (DPoP or mTLS).

## Stretch goals

- Extend to a **four-hop chain**: Alice → Router → Sales → Underwriting → Risk MCP server. Add the `may_act` chain propagation rules (does Underwriting need to appear in Alice's original `may_act`, or only in Sales's?).
- Write the **Rego or Cedar policy** that the AS applies to enforce scope narrowing and `may_act` matching. Make it executable against a test fixture if you have OPA or Cedar installed.
- Add an **adversarial variant**: a prompt-injection scenario where SalesAgent's LLM is tricked into attempting a scope upgrade via its token-exchange request. Show the defence-in-depth that catches it at (a) the AS, (b) the receiving resource server, and (c) the audit pipeline.
