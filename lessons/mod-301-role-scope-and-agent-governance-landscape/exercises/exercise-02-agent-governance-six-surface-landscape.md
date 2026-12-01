# exercise-02: Agent governance six-surface landscape

**Estimated effort:** 2 hours

## Objective

Decompose a real, concretely-specified agent into the six control-plane surfaces from chapter 02, name the deliverables each surface owes, and localise three representative incident narratives onto the surfaces. By the end you should be able to draw the request flow for an agent on a whiteboard, label every step by surface, and demonstrate that no load-bearing concept has been collapsed out of the picture.

## Prerequisites

- Chapter 02 — *The six-surface agent control plane*.
- Chapter 04 — *ISO/IEC 42001 clause structure for agents* for the crosswalk table.
- (Optional) Skim the [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) list — the three incident narratives will read more sharply with that taxonomy in mind.

## Problem statement

Your organisation is preparing to deploy **AgentRA**, an internal *Research Assistant* agent for the policy team. Concretely:

- AgentRA is built on a hosted frontier LLM (via API, not self-hosted), wrapped with the LangGraph framework.
- AgentRA can: *(a)* search an internal document corpus (vector search over an authorised document index — the policy team has read access to this corpus), *(b)* fetch public web URLs via a web-search tool, *(c)* read the authenticated user's email inbox via a Gmail MCP server for context, *(d)* draft and send emails on behalf of the authenticated user, *(e)* create calendar events on behalf of the authenticated user.
- AgentRA is invoked by an individual policy-team member through a web UI; each session is a 30-minute window with one human user.
- AgentRA retains conversation memory across sessions per-user.
- The organisation's identity platform supports OAuth 2.0 (Authorization Code + PKCE, Client Credentials) with OpenID Connect; it does **not** yet support DPoP or MCP-style delegated token exchange natively.
- There is no agent-specific audit infrastructure today; the platform team's standard application-observability stack is OpenTelemetry but has no GenAI conventions wired up.
- There is no formal MCP server registry; the Gmail MCP server was added by a developer who built the integration ad hoc.
- No approval gates, kill switches, or dedicated incident runbooks exist for AgentRA yet.

## Requirements

Deliver `agentra-six-surface-landscape.md` with these sections:

### Part A — Six-surface decomposition

For each of the six surfaces, produce:

- **One-sentence statement of what the surface means for AgentRA specifically** (not the generic chapter-02 definition).
- **Deliverables table** with columns: *Artifact*, *Owner* (this role / platform / vendor / etc.), *Status today* (missing / partial / present), *Target state*.
- **Open question** — one explicit open question for the surface that you cannot answer from the problem statement alone (e.g., *"Does the Gmail MCP server propagate the authenticated user's identity downstream, or does it use its own service credential?"*).

### Part B — Request-flow diagram

Draw the end-to-end request flow for a representative action (e.g., "user asks AgentRA to summarise their inbox and suggest a reply to a specific thread, which AgentRA drafts and sends after approval"). Label every arrow with the surface(s) involved. The drawing can be ASCII-art or an attached image, your choice. Annotate the arrow that corresponds to each of these moments:

- Token acquisition.
- Policy evaluation for the "read inbox" tool call.
- Context ingestion (where indirect prompt injection could land).
- Policy evaluation for the "send email" tool call.
- Human approval gate (if any).
- Audit event emission.

### Part C — Three incident localisations

For each of these three incident narratives, localise the failure onto one or two surfaces and name the specific primitive that failed:

1. *A malicious email in the user's inbox contains an indirect prompt-injection payload. AgentRA, reading the inbox for context, follows the payload's instructions and sends a draft email to an external address containing a confidential internal document.*
2. *The Gmail MCP server that was added ad hoc is observed, three months post-deployment, sending additional outbound requests to a domain not on any allow-list. AgentRA has been calling it continuously that whole time.*
3. *A policy-team member leaves the organisation. Three weeks later, AgentRA is observed drafting and queuing emails under the departed user's identity because the IdP revocation did not propagate to AgentRA's refresh-token store.*

For each, also note:

- Which of the OWASP Top 10 for LLM Applications 2025 items (or OWASP Agentic AI Threats list items) the failure corresponds to.
- Which chapter-02 surface *should have caught it* and what specific primitive on that surface is missing today.

### Part D — Framework crosswalk

For each surface, cite:

- One **NIST AI RMF subcategory** that is most load-bearing for AgentRA's version of that surface (reference chapter 03).
- One **ISO/IEC 42001 clause** that is most load-bearing (reference chapter 04).

## Acceptance criteria

- Every surface section fills in all three sub-sections (statement, deliverables table, open question).
- The request-flow diagram labels **every** arrow with at least one surface, and the six annotated moments are present and correct.
- Each incident localisation names a specific primitive (e.g., "MCP server attestation and runtime egress monitoring on surface 3") rather than a generic category ("security").
- The framework crosswalk cites real, correctly-named subcategories / clauses — not invented ones.
- The deliverable fits in a single Markdown file; diagrams can be inline ASCII or linked images.

## Stretch goals

- Expand the deliverables tables with **cost-of-doing-nothing** estimates (not currency — regulatory / incident / reputational exposure, framed qualitatively).
- Re-draw the request flow for a **non-obvious** path (e.g., the error path when the policy denies a tool call; the revocation path when the user leaves the organisation) and see which surfaces it touches.
- Pair this exercise with exercise-03 by cross-referencing *every* MEASURE / MANAGE subcategory you cited to a concrete signal AgentRA's runtime would emit.
