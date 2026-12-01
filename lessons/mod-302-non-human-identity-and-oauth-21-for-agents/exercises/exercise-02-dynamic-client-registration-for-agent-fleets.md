# exercise-02: Dynamic Client Registration for agent fleets

**Estimated effort:** 2 hours

## Objective

Design the **Dynamic Client Registration (DCR) policy and `software_statement` schema** for an agent fleet, so that per-instance OAuth clients can be provisioned programmatically at fleet scale without violating the OAuth 2.1 floor or allowing clients to self-grant scopes outside a governance-approved envelope.

## Prerequisites

- Chapter 02 — *Grant flows across agent topologies* (DCR section).
- [RFC 7591 — Dynamic Client Registration](https://www.rfc-editor.org/rfc/rfc7591).
- [RFC 7592 — DCR Management Protocol](https://www.rfc-editor.org/rfc/rfc7592).

## Problem statement

Your organisation (pick a realistic one — a healthcare-provider network, a logistics platform, a SaaS company) is standing up two new agent fleets:

- **FulfilmentAgent** — a confidential service-agent fleet, up to 200 pods globally, running in Kubernetes with SPIFFE workload identity. Accesses the order-management MCP server. Classified T2.
- **SupportAssistant** — a native desktop-agent fleet, installed by individual support reps on their laptops (expected scale: ~5,000 installs within six months). Accesses the ticketing-system MCP server on each rep's behalf. Classified T1.

Both fleets need automatic provisioning of OAuth clients — manual registration is infeasible. Your task is to design the DCR policy that lets the agents self-register while keeping them inside an approved envelope.

## Requirements

Deliver two files.

### File 1 — `dcr-policy-{org}.md`

Sections:

#### A. Policy preamble

State the invariants the DCR policy upholds:

- OAuth 2.1 compliance (reference the five clauses from chapter 1).
- Per-instance clients (no fleet-wide shared client IDs).
- Scopes bounded by the `software_statement` envelope.
- Lifecycle tie-in — DCR Management Protocol (RFC 7592) DELETE endpoint is wired.

#### B. `software_statement` schema

Produce a JSON Schema (or a detailed Markdown-table equivalent) for the signed `software_statement` JWT that your governance authority issues to each fleet build. Must include at minimum:

- `iss` — the governance authority
- `sub` — the agent software identifier (`fulfilment-agent`, `support-assistant`)
- `exp` — the statement's expiry (bounded; rotate)
- `fleet` — the organisation-specific fleet label
- `version` — build version
- `build` — content-addressed build (image digest or binary SHA)
- `max_scopes` — array of scopes the client may request at DCR; the AS must reject DCR requests outside this list
- `allowed_grant_types` — array of grant types the fleet is permitted to register for
- `allowed_token_endpoint_auth_methods` — bounded list; which auth methods the fleet is allowed to register
- `max_redirect_uri_pattern` — a pattern the per-instance redirect URI must match (e.g., `http://127.0.0.1:[0-9]+/callback/[a-z0-9-]+` for native-desktop fleet)
- `max_token_lifetime_seconds` — the ceiling the AS applies
- `required_cnf_binding` — `none` / `dpop` / `mtls`
- `signing_key_requirement` — asymmetric or allowed set of algorithms

#### C. Per-fleet instantiation

For each of the two fleets, write a worked `software_statement` JWT payload example. Then show an example DCR request from one agent instance, including:

- `client_name` (naming convention: `<software-id>.<deployment>.<instance>`)
- `redirect_uris`
- `grant_types`
- `token_endpoint_auth_method`
- `jwks_uri` or `jwks`
- `scope`
- `software_statement` (the signed JWT)
- `software_id`, `software_version`

Show the AS response, including `client_id`, `registration_access_token`, and `registration_client_uri`.

#### D. Lifecycle wiring

Describe the RFC 7592 Management Protocol wiring:

- Who holds the `registration_access_token`?
- How is it rotated?
- When is the agent's DCR client deleted (on pod termination? on fleet decommission? on operator offboarding?)?
- How does deletion interact with the SPIFFE registration (chapter 7)?

#### E. Abuse cases this design blocks

For each of at least four abuse cases, state what the attacker would attempt and why the design blocks it:

- Attacker steals an installer and registers a self-made agent claiming to be `support-assistant`.
- A compromised in-fleet agent attempts to self-register at a higher tier than its `software_statement` allows.
- An operator attempts to register an agent with a wildcard redirect URI.
- A decommissioned agent's registration is not deleted (ghost client).

### File 2 — `dcr-register-example.http`

Produce a self-contained HTTP exchange file with:

- The DCR request (POST `/register`) with all headers and body.
- The DCR response (JSON body).
- A subsequent RFC 7592 GET `/register/<client_id>` request.
- An RFC 7592 DELETE `/register/<client_id>` request illustrating decommission.
- Comments explaining each header's purpose.

## Acceptance criteria

- The `software_statement` schema covers every bullet in the Requirements §B list.
- Each fleet has a worked example `software_statement` and a worked DCR request / response pair.
- The abuse-case section names at least four distinct attack attempts and the primitive that blocks each.
- The RFC 7592 wiring is specific enough that an engineer could implement the DELETE path (what triggers it, who is authorised, what collateral — SPIFFE, scope grants, JWT revocation list — is cleaned up).
- No part of the design violates the OAuth 2.1 floor (chapter 1).
- Redirect URIs in the examples use exact-match per chapter 1 Clause 4 — no wildcards.

## Stretch goals

- Define a **version-rollout policy**: how the `software_statement` schema is versioned, how old statements are deprecated, how agents with expired statements are handled.
- Add a **SPIFFE-federation variant**: what the `software_statement` looks like when the fleet is attested by a SPIFFE workload identity, and how the AS verifies the two sources are consistent.
- Produce a **policy-as-code expression** (Rego or Cedar) that enforces the envelope at the AS. Not mandatory to run; just produce the policy text.
