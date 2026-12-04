# Quiz 01 — Authorization and Policy-as-Code for Agents

**Format:** 10 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all ten chapters of mod-303.

---

## Question 1 — Choosing the authorization model for three heterogeneous fleets

*NimbusFinance* runs three agent fleets: (a) a `RateQuoteAgent` that reads three pre-approved pricing APIs and returns a quote, (b) an `UnderwritingAgent` that writes decisions scoped to the applicant's region and tier through a router, and (c) a `ClientInboxAgent` that triages a shared team inbox, replying only when the inbox owner's delegation permits. An architect proposes "use the same single model for all three — ABAC — because it's the most expressive." Chapter 1 teaches a different answer. Which best matches?

- A. Fleet (a) RBAC; fleet (b) ABAC with capability baseline; fleet (c) ReBAC with ABAC overlay and capability baseline. Three fleets, three models, all over the same OAuth 2.1 capability floor is normal.
- B. All three fleets should use RBAC with a "may-act-for-<user>" role to encode delegation, because role explosion is manageable at three fleets.
- C. All three fleets should use ReBAC, because every agent resource is ultimately a graph.
- D. All three fleets should use pure capability (OAuth tokens with narrow scopes), because the capability layer alone is sufficient and the other models are vestigial.

## Question 2 — What the PEP must NOT do

An engineer proposes: "To cut PDP round-trips, the MCP server will inline the simple role-check (`if subject.role == 'admin'`) locally and skip the PDP for those requests; it will also cache 10-minute allow decisions in memory; and if it sees an obligation it does not recognise, it will silently honour the allow and drop the unknown obligation so the request still goes through." Chapter 2 flags three specific rules this proposal violates. Which pairing is correct?

- A. Policy logic in the PEP; cached allows past the TTL; silent drop of unknown obligations instead of failing closed. Three of the chapter's three hard rules for the PEP, violated in one proposal.
- B. The PEP must never terminate TLS; must never speak HTTP/2; must always log the request body — none of which this proposal violates.
- C. The proposal is fine on all three counts — the PEP is encouraged to act autonomously when the PDP response is ambiguous.
- D. Only the caching is a problem; inlining role checks and silently dropping unknown obligations are acceptable optimisations.

## Question 3 — Rego: default-deny, invariants, and `opa check --strict`

Review this Rego snippet from a candidate PDP bundle:

```rego
package customer_ops.main
import future.keywords.in

# No default rule at this package level.
decision := {"allow": true, "reason": "quotes allowed"} if {
    input.action == "quotes:write"
    "sales-manager" in input.principle.user.roles   # typo: principle
}
```

Which of the following best captures the chapter-3 problems?

- A. The snippet is fine — Rego's existential evaluation and lazy references mean the typo is benign, and omitting the default rule is idiomatic.
- B. Three problems: (i) no `default decision := {"allow": false, ...}` — "no rule matched" would return `undefined` instead of an explicit deny; (ii) the cross-cutting invariants (delegation chain validity, scope coverage, tier sufficiency) are not conjoined, so an allow bypasses them; (iii) `input.principle` is a typo for `input.principal` which non-strict mode silently treats as `undefined` — `opa check --strict` is the required line of defence.
- C. The only problem is cosmetic: the `reason` field should be longer.
- D. The snippet needs `http.send` to call the IdP and look up roles at evaluation time, to avoid stale attribute data.

## Question 4 — Cedar's analysability advantage over Rego

A platform team is choosing between self-hosted OPA/Rego and self-hosted Cedar for a high-blast-radius financial-agents PDP. The compliance lead asks: "Can we prove the new policy bundle does not grant anything the previous bundle did not grant, across the whole schema-bounded request space?" Which answer best matches chapter 4?

- A. Both engines support this natively via a `prove-no-widening` command built into the standard CLI.
- B. Rego does, Cedar does not — because Rego's generality admits SMT-backed analysis and Cedar's restricted grammar does not.
- C. Cedar does (its restricted grammar with no loops / no `http.send` / no recursion admits [SMT-backed analysis](https://github.com/cedar-policy/cedar), and the analyser can assert non-widening across the schema-bounded space). Rego has no equivalent formal tool today; Rego-only shops get the same safety from the chapter-9 replay harness, which is empirical rather than formal.
- D. Neither — formal equivalence analysis is only available in commercial managed substrates (AVP, Permit.io).

## Question 5 — OpenFGA: how agents inherit a user's relationships

A new engineer models agent authorization over shared docs by writing a tuple `document:q4-plan#viewer@agent:sales-agent-i-04d` for every doc the agent's user can see, so the ReBAC check can be issued as `check(document:q4-plan#viewer, agent:sales-agent-i-04d)`. Chapter 5 names this pattern and rejects it. Which best characterises why, and what the recommended pattern is?

- A. This is **Pattern B — agent-per-tuple fan-out**. It is rejected because the tuple fan-out is unbounded and goes inconsistent the moment a user's relationships mutate. The recommended **Pattern C** keeps a flat `agent#may_act_for@user` relation in the ReBAC model; the OAuth token proves the delegation; the ReBAC check is issued **against the user, not the agent**; the ABAC layer (chapter 3/4) adds the agent-side predicates (fleet version, tier, purpose) on top.
- B. This is Pattern A — impersonation — and is in fact the recommended pattern for governed agent fleets because it is simplest.
- C. The approach is fine, but should also write a `viewer` tuple for every user on the agent's `operator` team to cover indirect cases.
- D. ReBAC cannot model agent-user delegation at all; use RBAC.

## Question 6 — Why `purpose` in a RAR entry must be an enum, not free text

A product manager asks whether the RAR `purpose` field can accept a free-text string chosen by the agent at runtime so the PDP has rich context. Chapter 6 gives two load-bearing reasons to refuse. Which best matches?

- A. The PDP cannot condition policy on a free-text field (the chapter-3 rule `principal.purpose == "draft_quote_for_requesting_user"` requires a stable enum domain), and an LLM-authored purpose string is subject to prompt injection — so a free-text purpose is both unmatchable by policy and forgeable by an attacker. The catalogue defines `purpose` as a closed enum signed off at design time.
- B. Free-text is fine; the PDP should pattern-match the string with regular expressions at evaluation time.
- C. Free-text purposes are only disallowed in `email_send` RAR types; `mcp_action` types may use free text.
- D. Free-text is required by RFC 9396; the chapter overrides the RFC.

## Question 7 — Which actor decides that step-up is needed, and how the challenge is wired

In an RFC 9470 step-up flow, a sales agent requests `payments:transfer` for $60,000 over a session whose `acr` is `urn:myorg:mfa:totp`. Which description best matches chapter 7?

- A. The PEP (MCP server) inspects the token's `acr` claim, decides the acr is insufficient, and issues a 401 with the `WWW-Authenticate: Bearer error="insufficient_user_authentication"` header. The PDP is not consulted.
- B. The PDP evaluates the policy (which names `payments:transfer` with amount > $50k as requiring `acr >= urn:myorg:mfa:webauthn`), emits a `deny` with an obligation `step_up_required` naming the required `acr` and `max_age`. The PEP translates the obligation into the RFC 9470 WWW-Authenticate challenge; the user re-authenticates at the higher assurance; the retry presents a fresh token with elevated `acr` and `auth_time`, and the PDP admits it. The step-up matrix (action → required `acr` → `max_age`) is a per-fleet policy artifact reviewed by the risk owner.
- C. The agent's LLM decides at runtime which `acr` it needs and submits the authorize request accordingly.
- D. If step-up fails three times, the PDP falls back to allowing the action at the lower `acr` as a usability concession.

## Question 8 — What CAEP does when the receiver is unreachable

An organisation runs CAEP over HTTP push per RFC 8935 with the sub-second propagation SLO from the chapter. One afternoon, the SSF receiver goes unreachable for two minutes during a brownout. The operations lead asks what the PDP should do with in-flight requests during the outage. Which best matches chapter 8?

- A. Fail open — allow every request, because in a brownout you would rather be available than correct, and CAEP is "best effort".
- B. Nothing changes — the PDP keeps evaluating from the last-known CAEP data table; after two minutes it still trusts the stale snapshot indefinitely.
- C. Enter **CAEP-degraded mode** past a configurable window (e.g. 60 s): deny any action in the step-up matrix (chapter 7), deny any PII-write action, warn on reads. Degraded-mode policy is shipped as a chapter-9 regression artifact (must-deny tests prove it holds), not a code hotfix. The agent fleet keeps operating but every high-risk action is suspended until the receiver recovers and backlog is drained via the RFC 8936 poll endpoint.
- D. The PEP takes over revocation decisions locally by subscribing directly to the IdP's revocation feed, bypassing the PDP.

## Question 9 — Shipping criterion from the replay harness

After running the chapter-9 replay harness, the report shows: `unchanged_allow=14,812,993`, `unchanged_deny=10,331`, `flipped_allow_to_deny=125`, `flipped_deny_to_allow=2`, `obligations_changed=42`, `unexplained_changes=3`. The PR author argues "only three unexplained flips out of ~14M requests — ship it." Chapter 9 names a specific shipping criterion. Which best matches?

- A. Ship — the ratio of unexplained flips to total is negligible and well within tolerance.
- B. Block. `unexplained_changes` must be **zero** before merge. Every `flipped_deny_to_allow` must map to an intentional change with a PR link and risk-owner sign-off; every `flipped_allow_to_deny` must map to an intentional change or have an operational mitigation (comms, ramp plan). The three unexplained flips are the exact class of bug the replay harness exists to catch — the branches production exercises that the unit tests missed.
- C. Ship only the `flipped_deny_to_allow` changes; revert the `flipped_allow_to_deny` ones.
- D. Shipping criteria vary by substrate — this threshold only applies to Cedar, not Rego.

## Question 10 — The peer boundary with `agent-platform-engineer`

During an incident, the on-call platform engineer SSHes into a PDP node and edits `data/caep_revocations.json` directly to force-deny a specific session that the SSF receiver has not yet marked revoked; they also add an inline Rego rule to the running bundle to stabilise the blast radius. Chapter 10 names three boundary violations in this action. Which best characterises them?

- A. The platform engineer acted correctly under incident conditions; the boundary disappears entirely during incidents.
- B. (i) The peer authored policy (adding a Rego rule) — authorship belongs to this role and the regression suite would not have run against the new rule; (ii) operating the production PDP out-of-band (hot-editing data in prod) — bundle promotion is the only sanctioned path, with two-person approval and an audit trail; (iii) the CAEP data table (`caep_revocations.json`) is written by the SSF receiver; a manual edit bypasses the chapter-8 integration point (PDP-is-the-single-point) and causes drift. Even under incident conditions, the correct path is the **incident-mode data file** (authored by this role, activated by the peer via the bundle distribution path) and a documented bulk-revoke runbook.
- C. Only the SSH access is a problem; editing the bundle and the data file is fine.
- D. None of it is a boundary violation — the peer owns everything in the PDP, including policy content.

---

## Answer key

1. **A.** Chapter 01 "Worked example — three authorization problems for one fleet" lays out exactly this: the RateQuoteAgent lands in RBAC over the capability baseline, the UnderwritingAgent in ABAC, the ClientInboxAgent in ReBAC+ABAC — three agents in one fleet, three different models over the same OAuth 2.1 capability floor. The chapter's anti-pattern list refuses both "all RBAC with a may-act-for role" (role-as-relationship) and "ABAC universally" when the resource topology is a graph.

2. **A.** Chapter 02 "What the PEP must *not* do" states three hard rules: no policy logic in the PEP (inlining role checks is policy fragmentation), no cached allows past the TTL (policy may have changed; CAEP may have fired), and fail closed on unknown obligations (silently dropping them allows actions the policy intended to constrain). The proposal violates all three.

3. **B.** Chapter 03 "Decision 1 — Default-deny" calls the root default-deny "non-negotiable". "Decision 2 — Allow is conjunctive" requires `main` to conjoin the action rule with delegation, scope, and tier invariants — putting them in each `actions/*.rego` fragments the policy. The "Type-check with `opa check --strict`" section names the typo-as-undefined failure mode as the exact thing strict mode catches that non-strict mode silently miscomputes.

4. **C.** Chapter 04 "Analysability" is explicit: Cedar's bounded grammar (no loops, no side-effects, no unbounded recursion) is what admits SMT-backed equivalence/subsumption/reachability analysis; Rego's generality means equivalence is tested empirically. The "Decidable policy equivalence" bullet in the chapter's opener says the regression suite "has a formal backbone when written against Cedar." Chapter 09's CI pipeline also names Cedar's `--assert-no-widening` as a Cedar-only step.

5. **A.** Chapter 05 "How agents inherit user access — the identity propagation question" names and rejects **Pattern A (impersonation)** and **Pattern B (agent-per-tuple fan-out)**, recommending **Pattern C**: the OAuth token proves `agent → may_act_for → user`, the ReBAC check is issued against the user (not the agent), and the ABAC layer adds agent-side predicates on top. The "division of labour the chapter-2 PDP / PIP split presupposes" bullet makes this concrete.

6. **A.** Chapter 06 "Authoring the RAR type catalogue" calls out explicitly: "`purpose` is an enum. Free-text purpose is not useful — the PDP cannot condition on a free-text field." Chapter 06 anti-patterns also names "Free-text `purpose`" as a persistent design regret, and the broader module themes (chapter 03's `input.principal.purpose == "draft_quote_for_requesting_user"` rule) depend on a stable enum domain. Chapter 06 "Anti-patterns" also names the prompt-injection risk of LLM-derived purpose strings.

7. **B.** Chapter 07's six-step diagram and "Step 2 — the PDP decides insufficient `acr`, not the PEP" state it directly: the PEP does not inspect the token's `acr` claim; the PDP evaluates the policy and emits a `step_up_required` obligation; the PEP translates it into the RFC 9470 `insufficient_user_authentication` challenge. "Which actions require step-up — the matrix this role authors" names the step-up matrix as a per-fleet policy artifact reviewed by the risk owner. The anti-patterns list refuses LLM-selected `acr` and silent downgrades after N failures.

8. **C.** Chapter 08 "Degraded modes" defines CAEP-degraded mode: past a configurable window (e.g. 60 s) of receiver unreachability, deny every step-up-matrix action and every PII-write, warn on reads. "Degraded-mode policy is a chapter-9 regression artifact" — authored as policy, tested with must-deny entries, not a code hotfix. Chapter 08's anti-patterns list names "fail-open under receiver outage" as the opposite of the right default, and RFC 8936 poll delivery as the resilience fallback for backlog drain.

9. **B.** Chapter 09 "Shipping criterion" is explicit: `flipped_deny_to_allow > 0` must map to an intentional change with PR + risk-owner sign-off or the merge blocks; `flipped_allow_to_deny > 0` must map to an intentional change or have operational mitigation; `unexplained_changes` must be **zero**. The chapter frames replay as "the test only production can produce — it catches the branches unit tests missed" — the exact reason unexplained flips cannot be dismissed as negligible.

10. **B.** Chapter 10 "Three places this role must *not* touch" and "Peer authoring policy" (anti-pattern) name the exact failures: the peer authoring policy fragments the regression discipline; operating the production PDP out-of-band bypasses the two-person-approval change-control protocol; and chapter 08 "The invariant" states that the PDP is the single integration point between CAEP and policy, so hand-editing the CAEP data table bypasses the receiver's audit path and causes drift. Chapter 10 "Incident response" names the correct path: an incident-mode data file this role authors and the peer activates via the bundle distribution.
