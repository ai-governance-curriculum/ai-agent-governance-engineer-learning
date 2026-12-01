# Scope minimisation at request time with RFC 9396 RAR

> **This chapter answers:** how do you narrow the authorization the agent requests to the **smallest sufficient set of permissions for this specific action**, so the PDP in chapters 3–5 has the smallest possible envelope to decide over — and how do you reclaim unused scope back from an agent that was authorised broader than it needed at the time?

## Why static scopes are not enough for agents

OAuth 2.0 scopes are strings granted at consent and stamped into the access token: `quotes.write`, `documents.read`, `email.send`. They were designed for human-granted apps that do the same thing every session. Agents do not. A single agent's next request might be "read this doc", then "summarise it", then "post the summary to a specific Slack channel for a specific user at a specific time."

Static scopes have two failure modes for agents:

1. **Over-grant.** The agent holds `documents.read` and can therefore read *every* document the user can read — not just the one they asked about. The user has no way to constrain the read to that one document at the capability layer.
2. **Under-grant.** The agent needs `quotes.write` but only when the quote amount is below a threshold. Static scopes cannot express "write quotes up to $1M"; the policy layer has to patch around the over-permission the scope grants.

[RFC 9396 — OAuth 2.0 Rich Authorization Requests (RAR)](https://www.rfc-editor.org/rfc/rfc9396) closes both failure modes by letting the client submit a **structured JSON authorization request** — `authorization_details` — that encodes exactly which actions, on which resources, for which purpose, under which constraints. The AS validates it and binds it into the issued token; the PDP (chapters 3–5) reads it as context.

## RFC 9396 in one page

A RAR request is a `POST` to the authorization endpoint (or through [RFC 9126 Pushed Authorization Request](https://www.rfc-editor.org/rfc/rfc9126)) carrying an `authorization_details` parameter — a JSON array of `authorization_details` objects. Each object has a required `type` field; the rest is defined per type.

```http
POST /par HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded

client_id=sales-agent-prod-i-04d&
response_type=code&
code_challenge=<S256>&
code_challenge_method=S256&
redirect_uri=https://agent.example.com/cb/i-04d&
authorization_details=%5B%7B%22type%22%3A%22mcp_action%22%2C%22actions%22%3A%5B%22quotes%3Awrite%22%5D%2C%22locations%22%3A%5B%22https%3A%2F%2Fmcp.example.com%2Fquotes%22%5D%2C%22resources%22%3A%5B%22customer%3AC-12345%22%5D%2C%22purpose%22%3A%22draft_quote_for_requesting_user%22%2C%22constraints%22%3A%7B%22max_amount%22%3A1000000%7D%7D%5D
```

Decoded, `authorization_details` is:

```json
[
  {
    "type": "mcp_action",
    "actions":  ["quotes:write"],
    "locations":["https://mcp.example.com/quotes"],
    "resources":["customer:C-12345"],
    "purpose":  "draft_quote_for_requesting_user",
    "constraints": { "max_amount": 1000000 }
  }
]
```

The AS validates:

- that each entry's `type` is in the **AS's RAR-type catalogue** (what this role authors — see "Authoring RAR types" below),
- that the user actually has the underlying permission the entry requests (subject to the normal authorization checks),
- that the `locations` and `resources` are within the authorised audience and resource set.

On success the AS:

- stores `authorization_details` in the session,
- emits an access token whose claim set includes `authorization_details` (the same JSON, possibly simplified to the granted subset),
- may fail parts and grant others (parsed: [RFC 9396 §9](https://www.rfc-editor.org/rfc/rfc9396#section-9) — the client can detect reduced grants via the `authorization_details` claim in the token response).

The issued token now looks (in part) like:

```json
{
  "iss":  "https://as.example.com",
  "sub":  "alice@example.com",
  "act":  {"sub": "sales-agent-prod-i-04d"},
  "aud":  "https://mcp.example.com/quotes",
  "scope":"",  // RAR replaces static scope for this grant
  "authorization_details": [
    {
      "type": "mcp_action",
      "actions":  ["quotes:write"],
      "locations":["https://mcp.example.com/quotes"],
      "resources":["customer:C-12345"],
      "purpose":  "draft_quote_for_requesting_user",
      "constraints": { "max_amount": 1000000 }
    }
  ],
  "cnf":  { "jkt": "<DPoP thumbprint>" },
  "exp":  1733040600
}
```

That token carries its own narrow authorization. The PDP's `scope.token_covers_action` rule (chapter 3) and the Cedar `context.rar_covers_action` flag (chapter 4) are populated from this claim.

## Authoring the RAR type catalogue

Each `authorization_details.type` is a **scheme the AS understands**. The AS owns the catalogue; this role authors the entries. A catalogue entry defines:

- the `type` string (e.g. `mcp_action`),
- the required fields (`actions`, `locations`, `resources`, `purpose`),
- optional fields (`constraints` map of scalars),
- validation rules the AS applies before granting,
- the mapping into the PDP input (how the PDP sees the type, chapter 3 / 4).

A minimal `mcp_action` type definition:

```jsonc
{
  "type": "mcp_action",
  "description": "Request authorisation to execute a specific MCP tool call",
  "required_fields": ["actions", "locations", "resources", "purpose"],
  "optional_fields": ["constraints"],
  "field_schema": {
    "actions":   { "type": "array", "items": {"type": "string", "pattern": "^[a-z_]+:[a-z_]+$"} },
    "locations": { "type": "array", "items": {"type": "string", "format": "uri"} },
    "resources": { "type": "array", "items": {"type": "string"} },
    "purpose":   { "type": "string", "enum": [
        "draft_quote_for_requesting_user",
        "summarise_document_for_requesting_user",
        "triage_shared_inbox",
        "send_email_on_behalf_of_user"
      ] },
    "constraints": { "type": "object" }
  },
  "ast_validation": [
    "every action in actions MUST be a known action in the PEP's action catalogue",
    "locations MUST be a subset of the requested audience set",
    "resources MUST be addressable by the PDP ReBAC model (chapter 5) or ABAC predicates (chapter 3)"
  ]
}
```

Three facts about the catalogue:

1. **`purpose` is an enum.** Free-text purpose is not useful — the PDP cannot condition on a free-text field. An enum of ~5–20 purposes per domain is what the PDP matches against in chapter 3's `principal.purpose == "draft_quote_for_requesting_user"` rule. Humans sign off on the enum at design time.
2. **`constraints` is the escape hatch.** `max_amount`, `time_window`, `max_recipients` — domain-specific constraints the PDP reads as attributes. Keep them typed and documented; do not let it drift into "whatever the client wanted".
3. **The catalogue is the input-contract version boundary.** Adding a new type is a backwards-compatible change; removing or changing a required field is a breaking change the PDP regression suite (chapter 9) must catch.

## Scope minimisation — a worked example

Consider a sales agent that must do three things on behalf of Alice today:

1. Read catalogue items for customer `C-12345`.
2. Write a quote for that customer.
3. Email the quote PDF to the customer.

### The wrong way — static scopes

```
scope = "catalog:read quotes:write email:send"
```

Problems:

- The token lets the agent read **any** catalogue, not just entries for C-12345.
- The token lets the agent write **any** quote, not just for C-12345 and not just under $1M.
- The token lets the agent email anyone, not just the customer, and not just one time.

### The right way — RAR

```json
[
  {
    "type": "mcp_action",
    "actions":  ["catalog:read"],
    "locations":["https://mcp.example.com/catalog"],
    "resources":["customer:C-12345"],
    "purpose":  "draft_quote_for_requesting_user"
  },
  {
    "type": "mcp_action",
    "actions":  ["quotes:write"],
    "locations":["https://mcp.example.com/quotes"],
    "resources":["customer:C-12345"],
    "purpose":  "draft_quote_for_requesting_user",
    "constraints": { "max_amount": 1000000 }
  },
  {
    "type": "email_send",
    "to":       ["customer-C-12345@example.com"],
    "subject_template": "quote_pdf_delivery",
    "purpose":  "deliver_quote_to_customer",
    "constraints": { "max_sends": 1, "window_seconds": 3600 }
  }
]
```

Three narrow authorizations, each bound to the specific customer, the specific action, the specific purpose. If the agent's LLM hallucinates "email this quote to a competitor", the AS does not hold a capability that permits it; the PDP cannot allow what no capability exists for.

## Token audience narrowing per downstream call

RAR composes with [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707): the client includes a `resource` parameter naming the exact audience. The resulting token has `aud = <that audience>` and is accepted only there. For an agent making three calls to three MCP servers:

- Call 1: AS mints token for `aud = https://mcp.example.com/catalog`.
- Call 2: AS mints token for `aud = https://mcp.example.com/quotes`.
- Call 3: AS mints token for `aud = https://mcp.example.com/email`.

Every token has exactly one audience; stealing one yields no leverage on another. This is the "capability narrowing per hop" from chapter 1's capability-model section, operationalised.

When combined with [RFC 8693 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) (mod-302 chapter 3), the chain is:

1. User grants Alice-scope RAR + resource-indicator for the router agent's initial token.
2. Router agent exchanges that for a token for the specialist agent with a **strict subset** of the RAR entries.
3. Specialist agent exchanges that for a token for each downstream MCP server, each with the single relevant RAR entry and single `aud`.

Every exchange **strictly narrows** the `authorization_details` set. Broader-than-input exchanges are rejected by the AS.

## Drop-unused-scope reclamation

A well-governed fleet reclaims scope that is never used. The telemetry needed:

- Per agent fleet, per RAR type, per action — observed invocations over a trailing window (14–30 days).
- For each granted `authorization_details` entry, the ratio of grants to uses.

If an agent fleet has `authorization_details` entries that have been granted for 30 days without a single invocation, those entries are candidates for removal from the fleet's RAR-request template. The reclamation path:

1. **Observe.** Audit log of granted RAR entries over 30 days (mod-308's audit pipeline is the source).
2. **Propose.** This role authors a PR against the fleet's RAR request template that removes the unused entry.
3. **Shadow-mode.** The fleet runs with the new template but the AS logs attempted grants of the removed entry as warnings for an observation window (7–14 days).
4. **Enforce.** After clean observation, the AS removes the type from the fleet's allowed templates.
5. **Audit.** The removal is a permanent entry in the fleet's authorization-change log.

Reclamation is cheap insurance against the "we granted this three years ago and now the agent uses it in an unauthorised way" pattern. It is not optional for a mature governance posture.

## RAR under step-up (chapter 7 preview)

When the AS receives a RAR request for an action whose policy requires step-up (chapter 7), it does not fail the request — it responds with a **step-up challenge** (RFC 9470). The client re-authenticates at the requested ACR, resubmits the RAR request, and the AS mints a token carrying both the RAR entries and a fresh `acr`. The PDP (chapter 3's `session.step_up_status == "fresh_within_300s"`) then admits the action.

The two specifications were designed to compose; chapter 7 details the end-to-end flow.

## RAR under CAEP (chapter 8 preview)

CAEP revocation can target individual RAR entries. The Shared Signals event may carry `authorization_details_ids` indicating which specific grants are revoked; the AS invalidates those entries without invalidating the whole session. Chapter 8 teaches the wire format.

## Anti-patterns

- **Free-text `purpose`.** The PDP cannot condition on it; the LLM can forge it. Enum.
- **Omitting `resources` when the action is write-shaped.** Writes without resource narrowing are the original problem RAR exists to solve. A write RAR entry with no `resources` is a scope-overgrant masquerading as RAR.
- **`locations` wider than the PEP's audience.** The AS should reject this at request time. If it does not, the PDP must; the invariant is `rar.locations ⊆ requested_audience_set`.
- **Granting RAR entries the agent fleet never uses.** Grants are promises; promises accumulate. Treat ungranted RAR entries as a permission reserve, not a default.
- **Static scopes mixed with RAR in the same token.** The token should carry one or the other; if it carries both, the PDP's precedence rule (RAR wins when present, chapter 3) must be unambiguous — but it is cleaner to pick one.

## What this chapter does NOT cover

- **How the AS implements RAR type validation internally** — that is the AS maintainer's concern. This role authors the catalogue; the AS enforces it.
- **How step-up challenges interleave with RAR** — chapter 7.
- **How CAEP revokes individual RAR entries** — chapter 8.
- **How the PDP reads RAR in Rego / Cedar** — chapter 3 / 4.
- **How to test the RAR catalogue + PDP policy together** — chapter 9.

## Summary

- **RFC 9396 Rich Authorization Requests** let a client encode `authorization_details` — a structured, per-request, narrow authorization payload — in place of static scopes.
- Each RAR entry carries `type`, `actions`, `locations`, `resources`, `purpose`, and optional typed `constraints`.
- **The AS owns a RAR type catalogue; this role authors the catalogue.** Types are versioned; `purpose` is an enum.
- RAR composes with **RFC 8707 resource indicators** for per-hop audience narrowing and with **RFC 8693 token exchange** for strict narrowing across the delegation chain.
- **Drop-unused-scope reclamation** is a 30-day observation → shadow → enforce path; not optional at scale.
- RAR composes naturally with **RFC 9470 step-up** (chapter 7) and **CAEP** (chapter 8). Each solves a different composition point.
- The PDP reads the RAR entries as input context; the Rego rule in chapter 3 and the Cedar flag in chapter 4 are the enforcement surface.

Chapter 7 teaches the **step-up** pattern: how to defer the just-in-time authorization for high-blast-radius actions to an interactive, higher-assurance re-authentication without widening the agent's day-to-day capability.
