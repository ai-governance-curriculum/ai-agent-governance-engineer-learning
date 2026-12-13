# Quiz 01 — Agent-Specific Incident Response

**Format:** 12 multiple-choice questions. Pick the best single answer per question. Answer key with chapter citations at the bottom.

**Scope:** covers all eight chapters of mod-309.

---

## Question 1 — Why a dedicated agent-incident plane

A newly-hired security director proposes folding agent incidents entirely into the existing SOC/CSIRT rotation on the grounds that "an incident is an incident — one process is cheaper to run than two." Chapter 1 objects. Which answer best captures the chapter-1 position?

- A. The director is right — one SOC, one process, one rotation.
- B. Agent incidents fail in ways the general software / security incident process was not built to detect: the bytes on the wire are often legitimate, the compromising input is semantic (indirect prompt injection), the attacker is sometimes the agent itself, and the blast radius is a function of the delegation chain rather than network topology. The SOC's EDR / SIEM / DFIR tooling is excellent at network intrusion and endpoint compromise and should keep that floor. The agent-governance plane sits **alongside** the SOC — not instead of it — owning triage, revocation, containment, agent-specific RCA, post-mortem, regulator packaging, and regression back-feed. One SOC, one agent-governance adjunct, one joint on-call.
- C. The proposal is fine if the SOC hires one `ai-risk-engineer`.
- D. A separate "agent SOC" independent of the main SOC is the correct structure.

## Question 2 — The seven agent-incident classes

A reviewer proposes collapsing the taxonomy to three classes — "model problem, identity problem, tool problem" — because the seven-class split is "too fine-grained to remember under pressure." Chapter 2 refuses. Which answer best captures the chapter-2 position?

- A. Three classes are enough; the seven are a catalogue, not a taxonomy.
- B. Each of the seven classes — jailbreak-mediated tool abuse, exfiltration via agent chain, unauthorised action chain, indirect prompt injection via retrieved context or tool output, tool-supply-chain compromise, agent impersonation, delegation abuse by a downstream agent — has a **distinct signal source**, a **distinct confirming-evidence set**, a **distinct OWASP mapping**, a **distinct primary peer**, and — most load-bearingly — a **distinct containment DAG profile** from chapter 4. Collapsing them conflates containment: class 1's "revoke session + freeze tool scope" is wrong for class 6's "revoke credential first or the impersonator keeps acquiring tokens"; class 5's "fleet-wide scope freeze while agents remain live" is wrong for class 7's "revoke the downstream agent's credential." Multi-class incidents are named by listing multiple classes with a primary.
- C. Three-class is fine for triage but fine-grained for RCA only.
- D. The seven classes are a legal artefact of OWASP, not operationally useful.

## Question 3 — Scope revocation before credential revocation

A playbook author drafts an impersonation (class 6) containment that fires scope revocation and session revocation in parallel, skipping credential revocation because "the token signatures look valid and the scopes are tight." Chapter 3's order-matters section — and chapter 4's half-contained section — reject this. Which answer applies?

- A. The playbook is correct; scopes are tight so credentials cannot be abused.
- B. Scope revocation without credential revocation leaves the attacker able to **acquire new tokens with different scopes** as long as the compromised credential is still valid. For impersonation this is fatal. The correct order for class 6 is **credential revocation first** (so no new tokens can be minted); session revocation for every session anchored to that credential (typically cascaded automatically by the IdP, but verified explicitly); scope freeze as defence-in-depth. DPoP `cnf.jkt` helps — once the key is in the IdP's revoked-key list, every DPoP-validating service denies independent of SSF propagation — but SSF carries the announcement across the fence. The DAG is the primitive that encodes this ordering as a hard dependency rather than a norm.
- C. Firing the three primitives in any order is acceptable as long as all three fire within the 1-second SLO.
- D. The playbook is correct for DPoP-bound tokens only.

## Question 4 — Sub-1000 ms end-to-end latency

A platform SRE argues the sub-1-second end-to-end revocation latency is "over-engineered" because the organisation's default token lifetime is one hour and "natural expiry will catch any residual compromise." Chapter 3 objects. Which answer best captures the chapter-3 position?

- A. The SRE is right; one-hour tokens make sub-second propagation academic.
- B. A one-hour token issued ten minutes before an incident has **fifty minutes of blast radius** ahead of it under natural expiry. A compromised customer-service agent can issue hundreds of tool calls in a minute; a payment agent can issue one that matters in 500 ms. Natural expiry is a safety net, not a control. The target is end-to-end propagation in the **low hundreds of milliseconds** — from the decision to revoke through every SSF receiver (IdP, PDP, MCP registry, agent runtime). The revocation receipt records per-receiver acks and the end-to-end number; the target in this module's playbook shape is sub-1000 ms, drilled quarterly so the receiver fleet does not silently drift past SLO.
- C. The SLO applies only to session revocation; scope and credential revocation can be slower.
- D. The latency target is for push mode only; poll-mode receivers are exempt.

## Question 5 — The half-contained agent

An on-call engineer fires session revocation and MCP scope freeze on a class-3 incident, skipping lifecycle suspension and credential revocation because "the credential is fine, it's just this session." Monitoring returns to green. Chapter 4 names the failure mode that then unfolds. Which answer applies?

- A. The engineer did the right thing; minimal containment is preferred.
- B. The agent's orchestrator notices the worker handling the terminated session died and, per its configured policy, **restarts a new worker**. The new worker re-authenticates with the intact credential; the IdP issues a fresh token; the PDP has no deny rule on the new session SID; and the agent has effectively **un-contained itself**. The specific frozen tool scope is still unavailable, but every other tool is live — and if the original vulnerability can route through a different tool for the same outcome (very common), the attack resumes on the restart. The DAG prevents this because `1a` revokes the credential (re-auth fails), `3` transitions the agent to suspended in the lifecycle registry (the orchestrator refuses to restart suspended agents), and `4` locks the tier (a well-meaning engineer trying to "re-enable" is blocked until the lock is released). The DAG's redundancy is deliberate — containment must survive a single operator's mistake.
- C. Monitoring went green, so the incident is closed.
- D. Only fleet-wide deadman would have prevented the recovery; the DAG is irrelevant.

## Question 6 — Reconciliation is observation, not intent

A containment runner reports every DAG node completed successfully. A reviewer proposes closing the containment step at that point. Chapter 4 refuses. Which answer best captures the chapter-4 position?

- A. Every node reporting success is the containment confirmation.
- B. Node success is **intent**; reconciliation is **observation**. The containment receipt's **mandatory `reconciliation` block** runs an audit-plane query — "zero active sessions for this agent; zero active workers for this agent" — after all nodes report completed. The DAG state is `fully-contained` only when the observable world matches the intended containment state. A DAG that reports every node completed but whose reconciliation shows a non-zero active-worker count is in state `partial`, not `fully-contained`; escalation (platform engineer forcibly takes workers out of rotation, SRE force-terminates) with a signed record of manual bypass is required. Firing without observing is where the quiet recoveries live.
- C. Reconciliation is advisory; the audit query is a courtesy check.
- D. Reconciliation runs at recovery time, not at containment time.

## Question 7 — Diffs, not stories

An RCA lead writes a short narrative — "the agent was jailbroken and then called the wrong tool" — and asks whether that is sufficient as a root-cause statement. Chapter 5 refuses. Which answer applies?

- A. The narrative is sufficient as long as it names the OWASP class.
- B. A narrative RCA is **unauditable** — the same sentence covers five different root causes with five different fixes. A diff-based RCA names the exact changed-fact: the classifier score dropped from 0.94 to 0.21 between build `2026.11.1` and build `2026.12.1`; the only changed input was a system-prompt wording change. That claim is checkable, points to a specific regression fixture, names an owner. Agent RCAs decompose into **five diff families** — audit/trace, model-version, policy-decision, tool-schema, guardrail-effectiveness — with peer-role ownership: `ai-risk-engineer` owns diffs 2 and 5; `agent-platform-engineer` contributes to diffs 1 and 4; this role owns diff 3 and the composite record. Diffs 1 and 3 always run; 2, 4, and 5 run when applicable (`not-applicable` is recorded explicitly, never silently skipped).
- C. Narrative is acceptable for low-severity incidents; diffs are only for critical.
- D. Diffs replace the RCA record; the record itself is optional.

## Question 8 — Reclassification after RCA

Triage classed an incident as C3 (unauthorised action chain) because no jailbreak classifier fired. The RCA's guardrail-effectiveness diff finds the jailbreak classifier scored 0.21 on an input whose fixture expected 0.88 — a regression. The RCA lead wants to keep the original C3 class "because triage said so." Chapter 5 refuses. Which answer applies?

- A. The original triage class stands; reclassification creates confusion downstream.
- B. **RCA reclassification is explicit and preserved.** The original triage receipt stays in the audit chain; a superseding `aicg.triage.reclassified` record names the new class and the specific diff finding that drove the change. The post-mortem (chapter 6) names the reclassification explicitly in its dedicated section — triage accuracy is one of the metrics the module improves. Forcing the triage class to stand produces mis-indexed regression fixtures (the chapter-8 fixture back-feed is keyed on the correct class) and under-reports a known failure mode (the triage decision tree misclassifies when a regressed classifier produces a near-zero score on a known-malicious input — a CAP item to amend the tree with a "near-zero on fixture-known-malicious → route to C1" branch).
- C. Reclassification is only permissible if triage confidence was `low`.
- D. Reclassification is done silently; the post-mortem does not surface it.

## Question 9 — One post-mortem, three readers

A communications lead proposes writing three separate documents — one for the governance council, one for the regulator, and one for the engineering team — because "each reader has different needs." Chapter 6 refuses. Which answer best captures the chapter-6 position?

- A. Three documents are fine; one is impossible to serve three audiences.
- B. One post-mortem with **reader-annotated sections** — every heading tagged `{for: council,regulator,engineering}` and `{confidentiality: ...}` — produces one source of truth each audience can navigate. The regulator extract from chapter 7 is a **deterministic projection** of the single post-mortem (filter on annotations, apply confidentiality redactions, compose into the Article 73 shape) — not a separate writing exercise. Writing three documents wastes effort and invites inconsistency; a change to the internal post-mortem propagates to the extract on the next build. Blameless framing is also mechanical, not political: the document names decisions and systems; the CAP addresses the system that made the decision possible, not the individual.
- C. Three documents are correct for incidents touching regulated action; one for all others.
- D. One document is correct but confidentiality labels are optional.

## Question 10 — `blocks_recovery` binds CAP to lifecycle

An engineering manager proposes marking every CAP item `blocks_recovery: false` on the grounds that "the CAP tracker already nags owners and the lifecycle registry shouldn't block release on individual CAPs." Chapter 6 refuses. Which answer applies?

- A. The manager is right — CAPs are tracked separately from lifecycle state.
- B. `blocks_recovery: true` is the field that binds the CAP to the **lifecycle registry's unsuspend gate** from mod-305. When true, the registry **refuses to unsuspend the agent** until the CAP item records a closure signature with verification evidence (e.g., the chapter-8 regression fixture commit plus a green CI run). Default is `true` for any item whose failure to complete would allow the vulnerability to recur; `false` is for documentation-only items. A CAP in which every item is `blocks_recovery: false` is a **note**, not a plan — the governance process has no mechanism to ensure the fixes actually land before the agent returns to production. Overdue items trigger weekly nag, monthly council escalation, quarterly review.
- C. The flag is advisory; the lifecycle registry respects on-call judgement regardless.
- D. The flag only applies to the specific CAP item that caused the incident, not to follow-on items.

## Question 11 — Article 73 awareness, projection, and the preliminary filing

A compliance officer proposes delaying the initial Article 73 filing until the RCA is complete so the filing "doesn't overstate certainty." Chapter 7 refuses. Which answer best captures the chapter-7 position?

- A. Wait for RCA — regulators prefer complete filings.
- B. The Article 73 clock starts when the **provider becomes aware**, not when the incident occurred or when the RCA completes. "Awareness" is defensibly tied to the triage receipt or the formal escalation to the governance function, whichever is earlier — the post-mortem's timeline records this timestamp explicitly. The reporting windows scale to severity (immediately-and-no-later-than 2 days for widespread infringement or critical-infrastructure disruption, 10 days for death, 15 days for other serious incidents). The initial filing is explicitly **provisional**: provider + system ID, incident description from the triage + containment receipts, **preliminary** root cause marked as such (typically the triage hypothesis), measures taken (containment receipt), measures committed (open CAP, possibly partial), and a **commitment to supplementary filing**. The regulator does not expect completeness at the initial filing — they expect completeness at the final filing. Overstating certainty is worse than filing on time with explicit "preliminary" markers; delay risks regulatory finding of untimely report.
- C. The 15-day clock starts at incident-occurrence time; delaying for RCA is fine as long as it fits.
- D. Only critical-infrastructure incidents require an initial filing; others wait for the final report.

## Question 12 — Fixtures over runbooks

A CAP reviewer proposes closing a guardrail-regression CAP item with "update the quarterly runbook to remind the classifier owner to re-run fixtures." Chapter 8 refuses. Which answer applies?

- A. A runbook update is a durable fix.
- B. Corrective actions sit on a durability continuum — narrative lessons-learned decay in a week; runbook updates survive until the next revision which may silently drop the lesson; policy changes survive until the next policy change; **permanent regression fixtures survive forever**. The confirmed exploit from day 1 becomes a fixture that runs on every CI build for the life of the organisation — every subsequent policy bundle, approval-workflow change, and classifier update exercises it, and a PR that would cause the fixture to fail is rejected at review time. Fixtures ship in the same PR as the CAP closure, land in the policy-regression suite (mod-303 ch 9) or the approval-workflow test suite (mod-304), carry complete metadata (`fixture_id`, `created_from_incident`, `owasp_mapping`, `kind`, `author`, `created_at`), and are **not deleted on cleanup** — supersession is a status change with a reference to the superseding rule, not a deletion. Shadow replay nightly against production policy bundles catches drift between suite and deployment.
- C. Runbook updates are acceptable for low-severity incidents; fixtures only for critical.
- D. The fixture can live behind a feature flag so it can be toggled off during migrations.

---

## Answer key

1. **B.** Chapter 1 "Why a dedicated agent-incident plane" is the direct source — legitimate bytes on the wire, semantic compromising input, agent-as-attacker, delegation-chain blast radius are the four reasons the general SOC/CSIRT process does not catch agent incidents. The chapter's table of SP 800-61 phases with agent-specific adjuncts and the anti-pattern "The SOC will deal with it" together name the structure: one SOC, one agent-governance adjunct, one joint on-call — not a separate agent-SOC (anti-pattern: "We'll stand up an agent SOC separate from the main SOC") and not a folding-in.

2. **B.** Chapter 2 "The seven agent-incident classes" enumerates each class with its distinct signal / evidence / OWASP mapping / primary peer, and chapter 4's per-class DAG profile table enumerates the different containment profiles that follow. The chapter-4 profiles (C1's "session + scope only" vs C6's "credential-first full DAG" vs C5's "fleet-wide scope freeze while agents remain live" vs C7's "revoke the downstream agent's credential") are exactly why collapsing to three classes mis-fires containment.

3. **B.** Chapter 3 "The containment dependency — why order matters" lists scope revocation before credential revocation as the specific failure mode: the agent can still acquire new tokens with different scopes while the credential is valid, fatal for impersonation. Chapter 4's class-6 profile confirms the credential-first ordering. The DPoP revocation path is the chapter-3 "Interactions with other identity substrates" observation — DPoP accelerates revocation at the validation point, but does not replace the ordered DAG.

4. **B.** Chapter 3 "Why sub-second propagation is the discipline" is the direct answer — long-lived JWT bearer tokens are licenses to act until expiry per RFC 7519; expiry is a safety net not a control; the only safe target is propagation measured in the low hundreds of milliseconds. The anti-pattern "We'll rely on token natural expiry" names this failure mode. The 1000-ms SLO + quarterly drill + per-receiver ack are the discipline that keeps the target honest.

5. **B.** Chapter 4 "The half-contained agent — the recovery failure mode" walks exactly this five-step sequence: operator skips `1a` and `3`; monitoring goes green; orchestrator restarts a worker; new worker re-auths with the intact credential; the agent un-contains itself. The DAG's `1a` (credential revoke), `3` (lifecycle suspend), and `4` (tier lock) are the redundant gates that prevent automatic recovery — chapter 4 "The DAG's redundancy is deliberate" names the discipline directly.

6. **B.** Chapter 4 "The containment receipt" calls the reconciliation block **mandatory** and names the exact distinction: node success is intent; reconciliation is observation. The anti-pattern "We'll skip the reconciliation; the nodes reported success" is the specific failure mode. The audit-query method (zero active sessions, zero active workers) is the chapter-4 example; `dag_state: fully-contained` requires both the node completion and the reconciliation to agree.

7. **B.** Chapter 5 "RCA as diffs, not stories" is the direct answer — a narrative covers five different root causes with five different fixes; a diff-based RCA names the changed-fact, is checkable, points to a specific fixture, names an owner. The chapter's five-diff table (audit/trace, model-version, policy-decision, tool-schema, guardrail-effectiveness) with peer-role ownership and the "Degree of rigour per diff" rule (1 and 3 always; 2/4/5 when applicable; `not-applicable` recorded explicitly) encode the discipline. The anti-pattern "We'll do a 5-whys on a whiteboard" names the narrative fallback.

8. **B.** Chapter 5 "Composing the diffs — the RCA record" names the `reclassification` block as a required field and chapter 2 "Re-classification" names the chain-preservation discipline (`aicg.triage.reclassified` supersedes but original stays). Chapter 6 "Reclassification and triage-accuracy note" places the discussion in the post-mortem explicitly. The downstream consequence — mis-indexed fixtures from chapter 8 — is why forcing the triage class to stand is rejected; the triage decision tree amendment ("near-zero on fixture-known-malicious → route to C1") is the exact CAP item the chapter-6 worked example names.

9. **B.** Chapter 6 "Three readers, one document" and "The post-mortem skeleton" are the direct source. Reader annotations (`{for: ...}`) are a hard contract that the regulator-extract generator from chapter 7 filters on; confidentiality labels operate alongside; the extract is deterministic — same post-mortem yields the same projection byte-for-byte. Blameless-as-mechanical and the anti-pattern "The regulator extract is a separate writing project" complete the position.

10. **B.** Chapter 6 "The 'blocks_recovery' field" is the direct source — the field binds the CAP item to the lifecycle registry's unsuspend gate from mod-305; default is `true` for recurrence-enabling items; a CAP of all-false items is a note not a plan. The quarterly-bleed discipline (weekly nag, monthly council escalation, quarterly review) is how overdue items stay visible. Chapter 8's fixture-authoring process explicitly records the CAP item's verification pointer at the committed fixture — the CAP closes when the fixture lands and CI is green.

11. **B.** Chapter 7 "The Article 73 shape" and "The initial-filing minimum" are explicit — awareness, not occurrence; windows of 2 / 10 / 15 days scaled to severity; initial filing is provisional; overstating certainty is worse than filing on time with "preliminary" markers; the provider commits to supplementary and final reports. The anti-pattern "The initial filing should be complete" names the failure mode this question tests; the chapter-7 chain-of-evidence makes clear that every record from triage to final package is signed and audit-chained, so the preliminary filing is defensible exactly because it is positioned as preliminary.

12. **B.** Chapter 8 "Why regression fixtures are the only durable fix" is the direct source — the durability continuum (narrative → runbook → policy → fixture), the per-fixture metadata requirements, the CI-at-PR gate, the nightly shadow replay, the no-delete discipline (supersession as status change). The anti-pattern "We'll add a test when there's time" and "We'll put the fixture behind a feature flag" bracket exactly the shortcuts a weak CAP review accepts. Chapter 6's `blocks_recovery` field makes the fixture the specific closure evidence the lifecycle registry waits on.
