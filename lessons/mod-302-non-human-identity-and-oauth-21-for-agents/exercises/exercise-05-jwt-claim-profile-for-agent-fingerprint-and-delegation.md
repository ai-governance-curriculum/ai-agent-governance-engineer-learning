# exercise-05: JWT claim profile for agent fingerprint and delegation

**Estimated effort:** 2 hours

## Objective

Author your organisation's **agent JWT access-token profile** — an interoperability contract between the authorization server, the PDP, the resource servers, and the audit pipeline — that extends RFC 9068 with the agent-fingerprint, session-binding, delegation-chain, and sender-constraint claims required for agents.

## Prerequisites

- Chapter 05 — *JWT claim profile for agent fingerprint and delegation*.
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068).
- [RFC 8693 — Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) §4.1–§4.2 (`act` / `may_act`).

## Problem statement

Your organisation has three downstream consumers of agent JWTs, all currently receiving tokens with inconsistent claim sets from two different authorization servers:

1. **The PDP team** — needs claims to decide authorization at request time. Specifically needs `agent.id`, `agent.tier`, `agent.deployment`, `scope`, `authorization_details`, and the `act` chain.
2. **The audit pipeline team (mod-308)** — needs enough claims to reconstruct "which agent, which version, which deployment, running under which operator's delegation, at what instant." Needs the full fingerprint + `act` chain + `session` block.
3. **The incident-response team (mod-309)** — needs session-binding claims (`session.sid`, `session.task_id`) so that invalidating one bad task invalidates the right set of tokens without over-invalidating.

The two authorization servers currently emit:

- **AS-A**: RFC 9068 compliant; emits `iss`, `sub`, `aud`, `exp`, `iat`, `jti`, `client_id`, `scope`. Nothing else.
- **AS-B**: Not RFC 9068 compliant — `typ: JWT` (not `at+jwt`), emits `principal` instead of `sub`, puts the agent name in a custom `app_name` claim.

Your job is to author the organisation's **agent JWT profile** that both ASes must comply with within one quarter, and to produce migration guidance.

## Requirements

Deliver two files.

### File 1 — `agent-jwt-profile-v1.md`

Sections:

#### A. Profile identifier and scope

- Name the profile (e.g., `example-org/agent-jwt/1.0`).
- State which ASes, PDPs, resource servers, and audit systems must comply.
- State the versioning / deprecation policy.

#### B. Header

Specify the required JWT header:

- `typ` (must be `at+jwt` per RFC 9068).
- `alg` allowed set (asymmetric only).
- `kid` required.

#### C. Payload — RFC 9068 floor

List the mandatory floor claims with required values / formats:

- `iss`, `sub`, `aud`, `exp`, `iat`, `jti`, `client_id`, `scope`.
- Explicit format rules: `sub` must be the SPIFFE ID or `email` format; `aud` is a single URI; `jti` is UUIDv4 etc.

#### D. Payload — agent fingerprint block

Specify the `agent` object claim with sub-claims:

- `id`, `version`, `build`, `deployment`, `instance`, `operator`, `fleet`, `tier`, `sdk`.
- For each: required? format? allowed vocabulary? example.

#### E. Payload — session block

Specify the `session` object claim with sub-claims:

- `sid`, `parent_sid` (optional), `task_id`, `task_turn`.

#### F. Payload — delegation chain

Specify `act` and `may_act` shapes:

- Nested `act` with required `sub` and recommended `agent` sub-claim.
- `may_act` as an array of actor allowances.

#### G. Payload — sender-constraint

Specify `cnf` claim shape:

- `jkt` for DPoP (from chapter 4).
- `x5t#S256` for mTLS.

#### H. Payload — assurance

Specify `acr` and `amr`:

- Allowed `acr` vocabulary (list the organisation's `urn:agent-id-assurance:*` values).
- `amr` allowed values and when each applies.

#### I. Payload — rich authorization

Specify `authorization_details` (RFC 9396 RAR) shape:

- The `type`s your organisation uses (`mcp_tool_call`, `financial_transaction`, `pii_access`, etc.).
- The shape of each type.

#### J. Validation rules for consumers

The 12-step validation checklist from chapter 5 (every RS runs through it).

### File 2 — `jwt-sample-and-migration.md`

#### A. A fully worked JWT payload

Produce a single realistic JWT payload for a three-hop delegation (Alice → Router → Sales → MCP catalog) using your profile. Decoded claims only — no base64 required. Include every mandatory and recommended claim.

#### B. Migration guidance for AS-B

The non-compliant AS. For each gap:

- `typ: JWT` → `typ: at+jwt` — what the fix is at the AS.
- `principal` → `sub` — what the fix is; what breaks for existing consumers; how to roll forward.
- `app_name` → `agent.id` — what the fix is; what changes downstream.
- The missing fingerprint block — which fields can be derived from the DCR registration automatically and which require additional config.

Include a **transition plan** (dual-emit both claim sets during migration? hard cutover? feature flag?).

#### C. Validation reference implementation

Pseudocode (Python / Go / your preference) for the 12-step validation routine from chapter 5 §Validation. Include an actual rejection on each step with an expected error code.

## Acceptance criteria

- The profile covers every claim named in chapter 5.
- Every claim has: required/optional, format, example, consumer (which downstream team reads it).
- The `authorization_details` shapes are concrete enough that an RS could parse and enforce them.
- The migration plan for AS-B names every breaking change and gives a mitigation.
- The sample JWT in File 2 §A passes every rule in your profile and validates cleanly through the File 2 §C routine.
- The 12-step validation list is complete and in the right order.

## Stretch goals

- Add a **compact-mode profile variant**: a reduced-claim version for low-latency hot paths that lose `authorization_details` and session block; identify which consumers can live with the reduced profile.
- Produce a **JSON Schema** for the profile; validate your sample JWT payload against it with a schema library (`jsonschema` in Python, `ajv` in JS, etc.).
- Draft a **governance review rubric** the analyst (mod-301 level-15 peer) applies to any new agent, checking that the AS registration will result in profile-compliant tokens.
- Produce a **downstream impact matrix** — for each claim, which consumer breaks if it is missing or malformed. Use it as the "severity" input to incident triage (mod-309).
