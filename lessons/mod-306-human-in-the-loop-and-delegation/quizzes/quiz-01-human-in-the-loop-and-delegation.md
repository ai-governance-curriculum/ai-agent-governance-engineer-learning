# Quiz 01 — Human-in-the-loop, consent, and delegation

**Format:** 12 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all seven chapters of mod-306.

---

## Question 1 — Which primitive actually blocks

A product team describes its Article 14 compliance as follows: "Every outbound customer email the agent writes is posted to the `#agent-emails` Slack channel; the on-call reviewer is notified and can click 'stop' if they object before the agent sends." Which primitive have they actually built, and why is it the wrong choice for a tier-2 agent sending customer-visible email?

- A. An approval gate — it halts execution and requires an explicit yes; Slack notification equals approval.
- B. A review gate — it is advisory, the reviewer's silence proceeds, and Article 14(4)(d) ("decide not to use the output") requires the system to enforce the decision rather than enable one. Outbound external communication at tier 2 needs an approval gate (blocks by default) not a review gate.
- C. A deadman switch — the agent suspends automatically if nobody clicks 'stop'.
- D. An interrupt — the reviewer's 'stop' click pauses the agent at the next safe point.

## Question 2 — Delegation consent vs. per-action consent

A compliance lead argues "the user accepted the OAuth consent at signup and agreed to the agent sending emails on their behalf — we don't need to ask them again before each send." Per chapter 2, the strongest reason this is inadequate for an agent inside the Article 22 perimeter is:

- A. OAuth consent is not a valid lawful basis under the GDPR; only an explicit DPA-signed agreement is.
- B. Delegation consent authorises the *class* of action; per-action consent authorises the *instance*. Without per-action consent there is no defence against prompt injection or agent drift producing an unauthorised action with the user's name attached, and Article 22 requires the user be able to intervene on the specific decision.
- C. OAuth tokens expire too quickly to cover a whole user session.
- D. Per-action consent is only required for financial actions; email does not qualify.

## Question 3 — Model digest on the consent surface

Chapter 2 makes the agent fingerprint block — including the pinned model digest — mandatory on the consent surface. A UX designer argues "users don't understand SHA-256 hashes, so we should remove the model digest." Per chapter 2, the correct answer is:

- A. Agree — hide the digest entirely; the user has no need to see it.
- B. The model digest is cryptographic material that *invalidates the grant when the model changes*. The display may be collapsed ("Model: Claude 4.6 — details") but the hash lives in the receipt verbatim. Swapping the model under the same name changes the fingerprint and revokes the grant — that is the point of the digest.
- C. Replace the digest with a free-text "model version" string the deployer can edit at will.
- D. The digest is UX-only decoration; it has no effect on whether a token is accepted.

## Question 4 — Article 22 opt-out propagation timing

A team stores the GDPR Article 22 opt-out as a boolean on the user's profile and checks it in the application layer *after* the agent has produced its recommendation, before showing it to the user. Chapter 2's position on this is:

- A. Fine — the opt-out is just a display preference; the automated decision has not been "used" if it is not shown.
- B. The opt-out is an *active policy-layer signal at tool-call time*, not a stored preference checked at the end. Checking "at the end" means the automated decision has already been taken; the opt-out would arrive too late. The policy fragment denies the solely-automated path *before* the tool call runs.
- C. Fine — storing it on the profile and reading it later is simpler than threading it through the policy layer.
- D. Only EU users need the opt-out checked at tool-call time; US users may have it checked at display time.

## Question 5 — Protocol selection from the chapter-3 decision tree

An agent runs as a scheduled batch job at 02:00 UTC; the user is asleep; the user has a pre-registered mobile authenticator. The agent needs the user's explicit per-action approval for an above-threshold refund that must land before an ACH cut-off at 08:00. Chapter 3's decision tree selects which protocol?

- A. Step-Up Authentication (RFC 9470) — raise the user's session assurance.
- B. Token Exchange (RFC 8693) alone — narrow the scope to the downstream service.
- C. OIDC CIBA in Ping mode — the user is out-of-band but reachable via the registered authenticator; the approval decision may legitimately take minutes; the agent waits for the Ping callback. Token Exchange composes to narrow scope for the downstream call.
- D. Skip the gate and proceed on the delegation consent alone; the ACH deadline justifies speed.

## Question 6 — CIBA `binding_message` construction

The product team wants the agent to populate the CIBA `binding_message` with a short natural-language description of the pending action generated by the LLM at inference time, because "the LLM has the full context and will write the clearest description." Chapter 3's governance rule is:

- A. Agree — LLM-authored binding messages are clearer than hand-crafted ones for arbitrary actions.
- B. Allow for low-stakes actions only; deny for mutating actions.
- C. For anything mutating, the `binding_message` must be constructed *from code, not from a model output* — an LLM-authored message is subject to prompt injection, and the authenticator-app approval is a user-visible contract that must be truthful.
- D. The `binding_message` may be empty; the authenticator decides what to display.

## Question 7 — The self-approval invariant on dual-control

A team implements dual-control by requiring two distinct user IDs on the approvers array of the receipt. The agent is owned by `sales-eng-lead@example.com`, who also holds a `finance-manager` approver grant. The team argues "they're legally two different roles, so they can approve their own agent's actions when wearing the finance-manager hat." Chapter 4's rule is:

- A. Fine — role separation is the only test; same person in two roles is acceptable.
- B. Fine as long as both slices are signed with different keys.
- C. The agent *owner* cannot be in the approver slice for their own agent's gate, regardless of what other role they hold. Self-approval turns the gate into a rubber stamp administered by the person most invested in the agent's success; the pool definition and the owner link must be disjoint. The deny rule is categorical.
- D. The rule only applies to tier-1 agents; tier-2 agents may self-approve.

## Question 8 — Cross-modal dual-control

A tier-1 approval surface presents the same request to two reviewers in the same Slack channel; both tap "approve" within 30 seconds. The gate records two distinct approver IDs and two signatures. Per chapter 4, this satisfies dual-control but fails which specific control, and why?

- A. Fails the cooldown — 30 seconds exceeds any sane minimum-read time.
- B. Fails cross-modal dual-control — two approvers on the same modality class (Slack) produce converging, high-conformity reads of the same screen; the control's independence property is weak. Tier-1 gates require approvers from distinct modality classes (e.g., one desktop web + one mobile push).
- C. Fails the self-approval rule — Slack is a shared channel.
- D. Nothing fails; two distinct humans clicked approve.

## Question 9 — Override re-gating

A finance director reviews a €2,500 refund proposal, rewrites it to €1,500 with a different memo, and approves the rewritten action. The approval receipt and override record are stored. Chapter 4's rule is:

- A. The override is final; execution proceeds on the rewritten €1,500 action without further review.
- B. The override replaces the agent's proposal and skips the gate entirely.
- C. The override produces a before/after record *and* the rewritten action re-enters the approval gate as a new action — the approver pool gets a say on the overridden state. Overrides do not short-circuit the gate; they re-start it with new state and a new receipt (linked via `re_gate_receipt`).
- D. The override requires only a reason field; before/after state capture is optional for small-amount changes.

## Question 10 — Deadman fail-closed vs. auto-resume

A team proposes two "efficiency improvements" to the deadman: (i) when the signal pipeline misses heartbeats, the deadman *stops firing* so it doesn't produce noise; (ii) after a suspension, if nothing bad happens for 5 minutes, the agent *auto-resumes*. Chapter 5 rejects both. Which option captures *both* failures correctly?

- A. (i) is correct; (ii) is correct — modern reliability work favours graceful degradation.
- B. (i) breaks the fail-closed design property — a broken pipeline must suspend agents by default, not silently stop firing, because "noticing after" is the exact failure the deadman was built to prevent. (ii) undoes the deadman — the whole point is that the agent cannot vouch for its own state; 5 minutes of silence is not vouching. *All resumes are human decisions* bound to a re-certification outcome.
- C. (i) is wrong but (ii) is a reasonable optimisation.
- D. (ii) is wrong but (i) is a reasonable optimisation.

## Question 11 — Why no framework scores 3 on receipt emission

Chapter 6's rubric scores LangGraph, OpenAI Agents SDK, Claude Agent SDK, and Google ADK. All four score 1 on dimension 5 ("receipt emission tied to the primitive"). Which best captures what the rubric is distinguishing?

- A. All four frameworks emit tracing/observability events that fully satisfy the receipt requirement; the chapter is being pedantic.
- B. No framework natively emits *signed, schema-stable receipts* bound to a decision — they emit tracing events which are observability, not receipts. The receipt layer is a fleet-level platform-library product owned by the governance function; the wrapper is required on every framework. Treating trace events as receipts fails on audit because they are not signed artefacts bound to a decision.
- C. Only LangGraph scores 1; the others score 3.
- D. Receipt emission is impossible in any framework; the dimension should be removed.

## Question 12 — Break-glass invariants

A fleet's break-glass invocation record shows the CFO as the break-glass holder and the finance-director as the co-signer, both of whom are also in the standard approval chain for finance actions. The post-hoc review is scheduled for "within 30 days." Chapter 7 identifies *multiple* problems with this. Which option captures the key defects?

- A. No problems — two signatures are present, authentication context is captured, review is scheduled.
- B. The co-signer must come from a *different authority chain* (e.g., legal or a different executive), not the same standard approval chain — the whole point of break-glass is a *different authority*, not merely a higher-ranking seat in the same chain. And the post-hoc review is *mandatory within 24 hours* for operational break-glass — "within 30 days" turns extraordinary access into ordinary access with retrospective rubber-stamping.
- C. The CFO should not be a break-glass holder at all.
- D. The receipt is only invalid if it lacks a WebAuthn attestation.

---

## Answer key

1. **B.** Chapter 01 "Primitive 1 — the review gate" is explicit that a review gate is *advisory*; silence proceeds; it creates a reading opportunity, not a decision point. The chapter names this as the single most common Article 14 compliance error — confusing a dashboard/notification with a gate. Article 14(4)(d) "decide not to use the output" requires the *system* to enforce the decision, which is an approval gate (blocks by default) — not a review gate (notifies and proceeds). Outbound external communication is high blast radius; the tier matrix in chapter 7 requires dual-control at tier 2.

2. **B.** Chapter 02 "The two meanings of consent" states this directly: delegation consent is the frame authorising the *class*; per-action consent is the point authorising the *instance*. A fleet that captures only delegation consent "is one prompt-injection away from an unauthorised action with a user name attached to it." GDPR Article 22 requires that even under an exception, the subject can obtain human intervention and contest the specific decision — which presupposes the specific decision be presented.

3. **B.** Chapter 02 "The agent fingerprint block" names the model digest as cryptographic material and the consent-surface anti-pattern ("The model digest is UX clutter; users won't understand it") is answered directly: "The model digest is cryptographic material that invalidates the grant when the model changes. That is the point." The display may be collapsed; the hash lives in the receipt verbatim.

4. **B.** Chapter 02 "Part 3 — propagation at tool-call time" names the exact anti-pattern: "Article 22 opt-out is a stored flag we check at the end — It is a policy-layer signal checked at tool-call time. Checking 'at the end' means the automated decision has already been taken; the opt-out would arrive too late." The Rego fragment denies the automated-decision tool call before it runs.

5. **C.** Chapter 03's decision tree: user off-channel + user has registered authenticator + approval may wait minutes → CIBA Ping. The chapter also prescribes Ping over Push because Push puts raw tokens on a webhook. Token Exchange composes to narrow scope for the downstream (Stripe) audience; the two protocols compose cleanly per the worked billing-assist-01 example.

6. **C.** Chapter 03 "CIBA caveats" states it directly: "The binding_message must be truthful. If the agent generates it from an LLM output, prompt injection can manipulate it. Treat the binding_message as a user-visible contract — construct it from code, not from a model, for anything mutating." The AS stores the string hash; the subsequent audit event references it.

7. **C.** Chapter 04 "The approver pool and dual-control" names the third Rego rule as "the single most important invariant to encode for tier-1 agents": the agent owner cannot approve actions proposed by their own agent. The pool definition and the owner link must be disjoint — holding multiple roles does not relieve the owner from the self-approval deny.

8. **B.** Chapter 04 "Cross-modal dual-control" is explicit: same-modal approvals converge — "when one person approves, the other tends to approve shortly after, biased toward conformity." Two Slack approvers rank as one modality class; the independence property is weak. Tier-1 gates set `requires_cross_modal: true` and the approvers must span distinct modality classes.

9. **C.** Chapter 04 "Overrides and override logging" fixes the four invariants; the critical one here is #3 and the explicit `re_gated` field on the override record — the overridden state proceeds exactly as if the agent had produced it, and subsequent policy and approval gates apply to the overridden state. "Overrides do not short-circuit gates; they re-start them with new state."

10. **B.** Chapter 05 "Fail-closed as a design property" states that a broken signal pipeline must *suspend* tier-1 agents by default — a deadman that fails open is the exact failure the deadman was built to prevent. The chapter's first anti-pattern is "auto-resume undoes the deadman … a 5-minute silence is not vouching. All resumes are human decisions."

11. **B.** Chapter 06 summary and the scoring table: "No framework scores a 3 on receipt emission. Every framework requires the governance team to supply the receipt layer." Dimension 5 distinguishes trace/observability events (which the frameworks do emit) from signed, schema-stable receipts bound to decisions (which they do not). The anti-pattern "The framework emits its own trace events; the receipt is covered" is called out directly: "Trace events are not receipts. They are observability; they are not signed artefacts bound to a decision."

12. **B.** Chapter 07 "Break-glass invocation" lists the invariants: two signatures from *different authority chains* (the co-signer is typically legal or a different executive — "specifically to make break-glass a *different authority* than the standard one, not merely a higher-ranking one"). The post-hoc review is mandatory and "convened within 24 hours of the receipt for operational break-glass." The chapter's anti-pattern "Executives can hold multiple roles because they understand the whole thing" names the structural failure when one person holds both finance-director (standard chain) and break-glass holder.
