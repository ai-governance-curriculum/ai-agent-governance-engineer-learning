# exercise-05: JWT `act` / `may_act` cross-service claim flow

> Companion to [chapter 5 — JWT `act` and `may_act` as the cross-service claim-carrying substrate](../05-jwt-act-may-act-claim-flow.md).

**Estimated effort:** 2.5 hours

## Objective

Walk the three-hop delegation flow (user → router → sales → MCP) from [chapter 5](../05-jwt-act-may-act-claim-flow.md) end-to-end: emit the user's token with `may_act`; produce the two token-exchange events and their resulting delegated tokens; populate the resulting receipt's identity, scopes, delegation chain, and `may_act_sub_consumed` fields from the tokens *alone*; and run the claim-to-receipt validator to confirm the mapping is deterministic. Produce two refusal cases that the audit plane must reject.

## Scenario

Alice (`alice@company.com`) initiates a refund workflow. The AS (`as.company.com`) issues her access token with `may_act` listing two specific router agents. The router (`router-agent@r-21c`) receives Alice's request, performs an RFC 8693 token exchange, and delegates to the billing agent (`billing-assist-01@i-04d`). Billing calls the MCP banking server (`mcp.example.com/banking`). The downstream PEP admits the action and emits the receipt.

Every token is DPoP-bound ([RFC 9449](https://www.rfc-editor.org/rfc/rfc9449)); the sender-constraint claim `cnf.jkt` carries the holder's DPoP thumbprint. The AS is operating per the [mod-302 chapter 5](../../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) profile.

## Prerequisites

- [Chapter 5](../05-jwt-act-may-act-claim-flow.md) — the three-hop shape, the claim-to-receipt mapping, the `may_act` consumption trail, the audit-plane refusals.
- [mod-302 chapter 3](../../mod-302-non-human-identity-and-oauth-21-for-agents/03-token-exchange-for-on-behalf-of-chains.md) and [chapter 5](../../mod-302-non-human-identity-and-oauth-21-for-agents/05-jwt-claim-profile-for-agent-fingerprint-and-delegation.md) — token exchange and the full claim profile.
- [Exercise-02](exercise-02-action-receipt-schema-authoring.md) — the receipt schema the resulting record satisfies.
- The current revisions of [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) (JWT Profile for OAuth 2.0 Access Tokens) and [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) (OAuth 2.0 Token Exchange).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-05-claim-flow/`.

1. **`tokens/user-token.jwt.json`** — the decoded payload of Alice's user access token. Includes: RFC 9068 floor claims, `may_act` with two entries (the two router agents), `acr`, `amr`, `auth_time`, `cnf.jkt`.
2. **`tokens/exchange-1-router.json`** — the token-exchange request + response for hop 2. Request: `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, `subject_token=<alice-token-jti>`, `actor_token=<router-client-assertion>`, `requested_token_type=urn:ietf:params:oauth:token-type:access_token`. Response: the router's delegated token (decoded payload shown).
3. **`tokens/router-token.jwt.json`** — the decoded router's token: `sub=alice@...`, `act.sub=agent-fleet.router.r-21c`, nested `act.agent.*` fingerprint, `session.sid`, `cnf.jkt` matching the router's DPoP key.
4. **`tokens/exchange-2-billing.json`** — the second token-exchange request + response for hop 3. Request uses the router's token as `subject_token`. Response produces the billing agent's token with nested `act.act`.
5. **`tokens/billing-token.jwt.json`** — the decoded billing token: `sub=alice@...`, `act.sub=agent-fleet.billing.i-04d`, `act.act.sub=agent-fleet.router.r-21c`, `authorization_details` narrowed to the specific `payment.transfer` call with `max_amount_eur: 500`, `cnf.jkt` matching the billing agent's DPoP key, `session.sid`, `session.parent_sid`, `session.task_id`, `session.task_turn`.
6. **`receipts/rec-01HAZ-receipt.json`** — the resulting action receipt (schema from [exercise-02](exercise-02-action-receipt-schema-authoring.md)). Every identity, scopes, delegation-chain, and `may_act_sub_consumed` field is derived from the billing token above; no side-channel lookups.
7. **`validate/claim-to-receipt.py`** — a deterministic validator that:
   - Takes the billing token and the user token.
   - Produces the receipt's `identity.*`, `scopes.*`, `session.*` blocks.
   - Compares to the receipt-as-written and asserts byte-equality (over the canonical form of those blocks).
8. **`refusals/`** — two refusal cases, each producing an `aicg.audit.refusal` record and demonstrating the audit plane rejects the token:
   - `refusal-1-may_act-mismatch` — billing agent presents its token with an `act.act.sub` naming a router not in Alice's `may_act` list. The audit plane refuses.
   - `refusal-2-cnf-without-dpop-proof` — billing agent presents a token with `cnf.jkt` set but the HTTP request carries no matching DPoP proof. The audit plane refuses.
9. **`README.md`** — a 400-word maximum rationale explaining:
   - Which claim in the billing token is most likely to drift from the user token across the two exchanges, and why `act` chaining prevents it.
   - Why `may_act_sub_consumed` cannot be derived from the billing token alone (it requires the AS exchange record), and how the audit plane threads the reference.
   - One operational cost of the DPoP sender-constraint discipline in this flow and how it is mitigated.

## Steps

1. **Draft the user token.** Use the chapter 5 example as the template. Record `may_act` entries by *instance* identifier for high-blast-radius flows; this scenario names two router instances.
2. **Author the first exchange.** The AS's exchange record is itself an audit event — `aicg.token.exchange` — with the specific `may_act` entry matched. Write both the exchange record and the resulting token.
3. **Author the second exchange.** The router's token becomes `subject_token`; the billing agent's client assertion is the `actor_token`. The resulting token has nested `act.act`.
4. **Derive the receipt blocks.** From the billing token, populate the receipt's `identity.*`, `scopes.*`, `session.*` fields. Record which claim fed each field.
5. **Implement `claim-to-receipt.py`.** Compare the derived blocks to the receipt-as-written; expect byte-equality.
6. **Produce the two refusals.** For `refusal-1`, the `act.act.sub` in the billing token names a router not in Alice's `may_act`. The audit plane PEP's validator should reject — `authorization_details` (or any subsequent check) is bypassed; the refusal lands as `aicg.audit.refusal` with reason code `may_act_mismatch`.
7. **For `refusal-2`,** omit the DPoP proof from the request. The PEP validates: token has `cnf.jkt`; request has no `DPoP:` header or has a header whose jkt does not match. Reason code `cnf_without_matching_proof`.
8. **Write up the three README answers.**

## Acceptance criteria

- The three tokens (user, router, billing) are RFC 9068-compliant (`typ=at+jwt`, mandatory claims present, asymmetric alg).
- The `act` chain in the billing token is correctly nested, outer-to-inner, with the agent fingerprint at each level.
- The two exchange records conform to RFC 8693.
- The receipt's `identity.*`, `scopes.*`, and `session.*` blocks match what `claim-to-receipt.py` derives from the tokens — byte-equality over the canonical form.
- The receipt's `scopes.may_act_sub_consumed` references the matched entry from Alice's `may_act` list and is supported by the first exchange record.
- Both refusals emit `aicg.audit.refusal` records with the specific reason code; the PEP rejects the request before admitting the action.
- The README answers the three questions.

## Stretch goals

- Add a third refusal case: `refusal-3-tier-mismatch`. The billing token carries `act.agent.tier=T1` but the current classification record for `billing-assist-01@2026.12.1@prod-us-east-2` is `T2`. The audit plane PEP cross-references the registry and refuses — reason code `tier_mismatch_with_registry`.
- Implement step-up: if the billing agent requested an authorization_details amount exceeding the matched `may_act` grant's `max_amount_eur`, the PEP triggers RFC 9470 step-up and the flow re-authenticates. Produce the step-up request + response and the resulting receipt showing fresh `auth_time`.
- Walk an *impersonation* variant: the billing agent presents a token with `sub=alice@...` but no `act` chain at all. Document how this flattens the audit record (no agent attribution in the identity block) and why the audit plane should refuse or at least flag it as an escalation. Produce the refusal.

## How this fits the capstone

The three-hop flow is the baseline the capstone references for its specific regulated use case. Project-303's governance package includes the full token-to-receipt threading as proof that the attribution substrate is self-describing and side-channel-free. This exercise is the proof artefact for that claim.
