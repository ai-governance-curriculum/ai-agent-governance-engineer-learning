# Quiz 01 — Audit, Attribution, and Agent Action Receipts

**Format:** 12 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all seven chapters of mod-308.

---

## Question 1 — Where content lives in a GenAI span

A platform engineer proposes putting a completion's prompt and tool output directly on the `gen_ai.chat` span as a `gen_ai.prompt` attribute so queries can filter on prompt substrings without a secondary lookup. Chapter 1 objects. Which answer best captures the chapter-1 position?

- A. The proposal is fine; the span attribute is the natural home for the content.
- B. Span attributes are **structural metadata** — short, bounded, indexed. **Content** (prompts, tool outputs, assistant messages) rides on **events** (`gen_ai.user.message`, `gen_ai.assistant.message`, `gen_ai.tool.message`, `gen_ai.choice`) because events are large, variable, and retention-tiered. Putting content on attributes blows up indices and loses the tier-driven content-recording discipline (verbatim / hash / none). Filterable queries over prompt substrings belong on the hot search index projected from events, not on attributes.
- C. Prompts can go on attributes but tool outputs must stay on events.
- D. The GenAI conventions forbid events; attributes are the only carriers.

## Question 2 — Who runs the collector, who writes the schema

A newly-hired `ai-agent-governance-engineer` pushes a PR adjusting the OpenTelemetry collector's receiver configuration to drop a spammy span class at ingest. The `agent-platform-engineer` reviewer rejects it. Chapter 1's peer-boundaries section (and chapter 7) agree with the reviewer. Which answer applies?

- A. The reviewer is wrong — schema and pipeline are the same concern.
- B. Collector configuration — receivers, exporters, sampling at the collector — is the **`agent-platform-engineer`'s** artefact (level 40, peer). The governance engineer writes the **schema document the collector targets** (the pinned GenAI conventions revision, the `aicg.*` extension vocabulary, the content-recording matrix, the JSON Schema validator). Mixing the two destroys the test-oracle discipline: if the schema breaks the governance engineer owns it; if the collector drops events the platform engineer owns it. A governance engineer writing collector config has quietly become a platform engineer.
- C. The reviewer is correct but only because dropping spans needs a tier-change approval.
- D. The governance engineer may write collector config as long as the schema PR goes in the same commit.

## Question 3 — The agent does not sign the receipt

An engineer proposes that each agent runtime sign its own `aicg.action.receipt` event before emitting it, on the grounds that the agent has the richest context about the action. Chapter 2 refuses. Which answer best captures the chapter-2 position?

- A. The agent should sign; it is the principal actor.
- B. The receipt is signed by the **policy enforcement point (PEP) at admission time**, not by the agent runtime. The agent is the **subject** of audit, not the **producer** of audit. A compromised agent runtime that signs its own receipts has no audit integrity — the signature proves nothing about whether the action was admitted under a policy evaluation. The PEP's signing key lives in HSM/KMS; `kid` pins the rotation period. The two-phase emission (admission, completion) amends the receipt once the tool returns, but the signer is the PEP throughout.
- C. The agent and the PEP co-sign.
- D. The approver signs; the PEP is only a router.

## Question 4 — Why content is hash-pinned, not inlined

A reviewer asks why the action receipt stores tool-input and tool-output as `sha256:` references into a separate content store rather than inlining the content. Chapter 2 gives three reasons. Which answer best captures them?

- A. Hashing is a legal requirement under the EU AI Act.
- B. The three reasons are **size stability** (a receipt stays index-friendly and bounded — tool outputs can be tens of kilobytes; receipts stay stable), **content governance** (GDPR subject-request redaction and trade-secret review act on the content store without rewriting receipts), and **tier-driven retention** (receipt retention follows the regulatory floor; content retention follows the data classification — the two windows are different, so a receipt can survive the content it references, in which case the hash becomes a pointer with no payload, which is the intended behaviour).
- C. Hashing saves egress bandwidth; the content is inlined on request.
- D. Hashes are only required for tier-1 agents; lower tiers inline.

## Question 5 — Which tamper only the witness catches

An attacker with full write access to the audit partition re-signs every record in the chain from genesis with a valid-looking key, producing a chain in which every `record_hash`, `prev_hash`, and `chain_hash` are internally consistent. Chapter 3 says the chain-verify routine alone misses this. Which answer applies?

- A. The chain-verify routine catches it because the attacker cannot forge SHA-256.
- B. A full-history rewrite from genesis produces a chain that is **internally consistent** — the chain-verify routine passes. It is caught **only** by the **externally-anchored witness**: the audit plane periodically publishes the current chain-head hash to a separate trust boundary (transparency log, different-account object store, or a public anchor). The rewritten chain's head does not match the previously witnessed head. Partition deletion is caught the same way: a whole partition vanishing without a witness mismatch is detectable because the witness names the expected head. External anchoring is the only break of the closed-chain attack.
- C. The attacker is stopped by Object Lock Compliance mode.
- D. The attack is undetectable; the chain is a soft control.

## Question 6 — The retention window formula

An SRE drafts the retention configuration for a tier-2 agent's receipts: 2 years (the tier default). A governance engineer flags it. Chapter 3 names the correct formula. Which answer applies?

- A. 2 years is correct; tier default is the only input.
- B. The applied retention window per record is `max(regulatory_floor, tier_default, incident_hold_remaining)`. The three inputs compose: the **regulatory floor** from the jurisdiction's statutes (EU AI Act Article 19, GDPR, sectoral regimes — MiFID II, HIPAA, ITAR/EAR), the **tier default** from [mod-307 ch 5](../../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md), and any **incident-driven legal hold** that pauses eviction. The SRE's 2-year default silently ignores a possible 5-year financial record-keeping floor and any open-incident legal hold — both of which can raise the effective window. The audit plane enforces the max, not the tier default.
- C. The formula is `min(...)`; shorter retention is always safer.
- D. GDPR Article 17 always overrides the regulatory floor.

## Question 7 — Replay fidelity: what is required, what is best-effort

A reviewer opens a six-month-old reproduction bundle and finds the chain verifies and the manifest signature is valid, but re-calling the recorded model with the recorded prompt produces a different plan (same tool-use intent, different text). Chapter 4's fidelity ladder answers whether the bundle "replays." Which answer applies?

- A. The bundle is broken — replay must be byte-identical.
- B. Chapter 4 names **four degrees**: (1) **identity replay** — every signature verifies, every content hash matches, required of any intact bundle; (2) **policy replay** — re-running the deterministic policy engine on the recorded input yields the recorded decision, required; (3) **model-plan replay** — re-calling the model produces a semantically equivalent plan, **best-effort** because temperature > 0, provider batching, and model deprecation prevent byte-identity; (4) **full outcome replay** — re-running the agent + tool chain produces the recorded outcome, **rarely possible** because tools have state (a payment-transfer cannot be re-run). Degrees 1 and 2 are required and present here; degree 3's semantic match is exactly what the manifest records. The bundle is intact.
- C. The bundle requires sandbox replay to be valid.
- D. Model-plan replay must produce byte-identical outputs or the model is considered deprecated.

## Question 8 — Why the receipt derives identity from the JWT, not from a header

An engineer proposes enriching the receipt's `identity.subject` by having the PEP consult a sidecar directory service keyed off an `X-Acting-As` HTTP header the gateway sets. Chapter 5 refuses. Which answer applies?

- A. The proposal is fine as long as the sidecar is in-cluster.
- B. The receipt derives identity from **signed claims in the RFC 9068 JWT**, not from headers or side-channel lookups. Three reasons: **no signature** on a header (any intermediary can set it, the PEP has no way to verify it reflects the actual token-holding principal); **no sender constraint** (DPoP's `cnf.jkt` or mTLS `cnf.x5t#S256` binds the JWT to a specific key — a header is unbound); **no audit integrity** (the header is ephemeral, while the JWT's signature and `jti` are part of what the receipt binds via `identity.cnf.jkt` and `identity.token_jti`). Headers are supplementary at best, never primary. "Every claim the receipt needs must be in the token."
- C. The sidecar is acceptable if the directory lookup is itself logged.
- D. Headers are acceptable for the `subject` block but not for the `agent` block.

## Question 9 — Where `may_act_sub_consumed` comes from

A schema reviewer asks why `scopes.may_act_sub_consumed` cannot be computed from the downstream (billing) token alone, even though the chain and the agent are both in the token. Chapter 5 answers. Which answer applies?

- A. It can be — `may_act_sub_consumed` is derived directly from the innermost `act.sub`.
- B. `may_act` is carried on the **subject's (user's) token**, not on the downstream delegated tokens. When a token exchange consumes a `may_act` entry, the **authorisation server records the consumption** as an `aicg.token.exchange` audit event naming the original token, the matched `may_act` entry, and the issued token. The receipt's `scopes.may_act_sub_consumed` references this consumption. Without the AS exchange record the field is a claim with no referent — an unauditable grant. The AS is therefore an audit emitter in its own right. Deriving the field from the downstream token alone would omit which specific `may_act` entry authorised this agent out of the (potentially several) listed on the user's token.
- C. The field is derived from the HTTP request's `X-May-Act-Consumed` header at the PEP.
- D. The field is populated by the agent runtime from its session memory.

## Question 10 — Three readers, three indexes

A new platform engineer proposes a single Grafana dashboard combining aggregate roll-ups, trace walks, and anomaly stream findings so every audit-plane user has a single surface. Chapter 6 refuses. Which answer applies?

- A. The unified dashboard is fine; one surface reduces training burden.
- B. Three readers — **auditor/regulator** (aggregate roll-ups, columnar analytics projection), **engineer/incident responder** (trace walks on a search/trace index by `session.sid` or `trace_id`), and **anomaly detector / SOC** (streaming or short-window deltas against a tier-level baseline) — have **non-overlapping question shapes** and **different retention, scope, and access-control profiles**. Three distinct derived indexes over the one warm store serve them. Regulators specifically do **not** get interactive access to the production index — their surface is **packaged, signed, scoped extracts** delivered through the egress-controlled channel. Collapsing the three into one dashboard produces one wall of mostly-irrelevant data and defeats the access-scope separation.
- C. Two surfaces are enough — aggregate and anomaly can share one.
- D. A regulator surface and an engineer surface are the same thing because both read receipts.

## Question 11 — The audit-of-audit role

A startup's two-person audit-plane team proposes that one engineer both writes receipts into the warm store and reads the `aicg.audit.access` log to monitor who else has read the audit plane. Chapters 3 and 6 reject this. Which answer applies?

- A. The arrangement is fine; small teams must consolidate.
- B. Three load-bearing properties apply. **Every read of the audit plane emits an `aicg.audit.access` record into the audit plane itself** — reading the log is an event. **The access log sits in its own index with its own role** so the role overseeing readers is independent from the role operating the plane. **The write principal and the read principal are distinct** — a compromised PEP (writer) cannot read history; a compromised reader cannot forge writes. The **audit-of-audit officer** (compliance officer, internal audit, or an independent governance board member) is explicitly **not the audit-plane operator team**. Small-team is not an exemption from the mechanism — it is a reason for the mechanism to be lightweight (automated anomaly detection on access patterns + periodic — monthly at minimum — manual review).
- C. The arrangement is fine as long as Slack alerts fire on anomalous reads.
- D. The arrangement is fine if the engineer rotates monthly between roles.

## Question 12 — Tier mismatch at the PEP

A token arrives at the PEP carrying `act.agent.tier=T2`, but the current classification record for the referenced `(agent.id, agent.version, agent.deployment)` is T1. Chapter 5 and chapter 7 are specific about what the audit plane does. Which answer applies?

- A. The PEP admits the action using the token's `agent.tier` and lets the classification record update later.
- B. The PEP **refuses to emit the receipt** and lands an `aicg.audit.refusal` record with reason code `tier_mismatch_with_registry`. Tier is **in the JWT**, derived from the classification record keyed off `(agent.id, agent.version, agent.deployment)`; a header-carried tier is forgeable. A refusal is itself an audit event — the attempt is recorded even when the action is not admitted. A single refusal is a configuration event (AS is issuing stale tier claims — drift between AS, registry, and classification); a rising rate of refusals is a potential compromise and fires the tripwire into [mod-309](../../mod-309-agent-incident-response).
- C. The PEP admits with the stricter of the two tiers and emits a warning event.
- D. The PEP admits with the token's tier if the token signature is valid, regardless of the registry.

---

## Answer key

1. **B.** Chapter 1 "The span taxonomy" and the anti-pattern "Content on the span attribute, not an event" are the direct answers: attributes are structural metadata (short, bounded, indexed); content lives on `gen_ai.*` events, and the content-recording level (verbatim / hash / none) is a tier-driven governance decision from [mod-307 ch 5](../../mod-307-agent-risk-classification-and-deployment-tiering/05-tier-based-control-profile.md). Putting content on attributes blows up indices and loses the content-level discipline.

2. **B.** Chapter 1's "peer boundary this module respects" explicitly divides schema (this role) from collector (`agent-platform-engineer`, level 40). Chapter 7's "who writes what" restates the division and encodes it by artefact ownership — `audit-plane/schema/`, `audit-plane/policy/`, `audit-plane/queries/` for this role; `audit-plane/pipeline/` for the platform engineer. A governance engineer writing collector config loses the oracle discipline.

3. **B.** Chapter 2 "Who emits the receipt" is explicit: the **PEP** signs at admission; the agent runtime is the subject of audit, not the producer of audit. The anti-pattern "The agent signs the receipt" names the failure mode directly — a compromised agent runtime signing its own receipts has no audit integrity. The signing key is in HSM/KMS with `kid` rotation.

4. **B.** Chapter 2 "Content-addressing discipline" enumerates exactly these three reasons: receipt size (index-friendly, bounded shape), content governance (GDPR / trade-secret redaction), and tier-driven retention (receipt retention floor vs content classification-driven retention — the two windows are different, so a receipt may legitimately survive the content it references with the hash becoming a pointer-with-no-payload).

5. **B.** Chapter 3 "External anchoring — the 'witness'" is the direct answer: a hash chain alone is strong but closed, so a full-history rewrite from genesis produces an internally consistent (but wrong) chain. The chain-verify routine misses it; the externally-anchored witness catches it because the rewritten chain-head does not match the previously witnessed head. Partition deletion is caught by the same mechanism (the witness names the expected head). The chapter-3 sample verification routine's final assertion is exactly this witness check.

6. **B.** Chapter 3 "Retention windows — regulatory floors and tier defaults" states the formula verbatim: `retention_window = max(regulatory_floor, tier_default, incident_hold_remaining)`. The chapter walks the three inputs (EU AI Act Article 19 floor, GDPR and sectoral — MiFID II, HIPAA, ITAR/EAR — regimes, tier defaults from mod-307, incident-driven legal hold from mod-309). The chapter's anti-pattern "A lifecycle policy that can be edited" and "We'll keep every receipt forever" bracket the two failure modes an SRE reaching only for the tier default misses.

7. **B.** Chapter 4 "Replay fidelity — four degrees" is the direct answer. Degrees 1 (identity) and 2 (policy) are required; degrees 3 (model-plan) and 4 (full outcome) are best-effort with the manifest recording what was achieved. Temperature > 0, provider batching, and model deprecation are the chapter's named reasons byte-identity is not expected at degree 3; semantic equivalence of tool-use intent is the achievable outcome. The scenario matches "semantically equivalent plan" with identity and policy replay intact — the bundle is sound.

8. **B.** Chapter 5 "Why claims and not headers" gives the three reasons verbatim: no signature on headers, no sender constraint, no audit integrity. The chapter's anti-pattern "The PEP looks up the agent in a sidecar database to enrich the receipt" directly names this failure mode. The receipt derives identity from the signed JWT; headers are acceptable only inside a trust boundary and only as supplementary, never primary.

9. **B.** Chapter 5 "`may_act` — consumption and its audit trail" is the direct answer: `may_act` lives on the subject's token; consumption is recorded by the AS as an `aicg.token.exchange` event; the receipt references the consumption by `may_act_sub_consumed`. The chapter calls out explicitly that "a `may_act` list without consumption records is unauditable" and that the AS is an audit emitter, not an external party to the audit plane.

10. **B.** Chapter 6 "The three reader shapes" and the anti-pattern "One Grafana dashboard for everyone" are the direct answers. Three readers → three questions → three indexes over the one warm store. The regulator surface is **packaged extracts** delivered through the egress-controlled channel from [chapter 4](../04-reproduction-bundles.md), never interactive access; the anti-pattern "Regulators get read-only access to the production index" names this failure mode. The role-based access matrix in chapter 6 encodes the separation.

11. **B.** Chapter 3 "Access controls in the audit plane — the audit-of-audit problem" and chapter 6 "The audit-plane query API" together enumerate the four load-bearing properties: self-auditing (reads emit `aicg.audit.access`), write-read separation, audit-of-audit officer independence from the operator team, and lightweight-but-present mechanism for small teams (anomaly detection + periodic manual review). The chapter-3 anti-pattern "Only infrastructure engineers have audit-plane access; it's small-team, so no self-auditing" names this exact failure mode.

12. **B.** Chapter 5 "Validation at the audit plane — what to refuse" lists tier mismatch with the classification record as one of the specific refusals, and chapter 7 "Reconciling tier mismatches" is the direct walkthrough. The refusal lands as `aicg.audit.refusal` with reason `tier_mismatch_with_registry`; a refusal is itself an audit event. A single refusal is a configuration event (AS issuing stale tier claims — drift between AS, registry, and classification record); a rising rate is a potential compromise and feeds the tripwire into [mod-309](../../mod-309-agent-incident-response).
