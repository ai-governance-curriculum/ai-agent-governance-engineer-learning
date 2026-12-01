# exercise-03: Agent-governance slice of a model card — authoring

> Companion to [chapter 4 — Authoring the agent-governance slice of a model / system / dataset card](../04-agent-governance-slice-of-model-card.md).

**Estimated effort:** 3 hours

## Objective

Author the full **agent-governance slice** for one agent, following chapter 4's six-section schema (identity profile, scope and tier, approval workflow, audit retention, incident history, decommission runbook), composed either embedded inside a [Hugging Face model card](https://huggingface.co/docs/hub/en/model-cards) (Option A) or as a separate linked card referenced from a published model card (Option B).

The deliverable is the exact card a procurement reviewer at a prospective customer, an auditor preparing a question, or an acquiring organisation performing diligence would read first when evaluating this agent — with enough honest detail that they can reconstruct the governance posture without further asking.

## Scenario

The agent is **Billing Assist for Zendesk (EU variant)** from [exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md). The underlying model is a vendor-supplied GPAI model (e.g., Claude Sonnet 4.x or an equivalent model; use a real published model card as the upstream composition target) fine-tuned on an internal billing-correspondence corpus. The Zendesk MCP server provides tool access.

The agent is currently tier-2. The council-approved tier-1 escalation decision from exercise-02 (item cnc-2026-12-003, approved-with-conditions) is **pending condition closure**; the agent still operates at tier 2 as of the card's `last_reviewed` date.

State to encode in the card:

- Identity profile — OAuth 2.1 confidential client, DPoP, SPIFFE SVID on the agent-platform cluster, no mTLS (tier-2).
- Scope — drafts billing-adjustment responses up to €200 per transaction; executes none autonomously at tier-2.
- Tier — 2; pending-tier-1 for ≤ €5 auto-refunds per the council decision.
- Approval chain — intake → cert bundle → council → platform promotion, spanning from 2026-03 to 2026-10.
- Audit — 90d hot / 2y warm / 10y cold retention; pseudonymisation on move from hot to warm; chain-verified receipts.
- Incidents — two non-serious (inc-2026-07-021 prompt-injection via ticket attachment; inc-2026-11-004 minor factual inaccuracy on a draft, closed at the council); no serious incidents.
- Decommission — bundle template per mod-305 ch 7; last tabletop 2026-09-18.

Adjacencies to compose with:

- The programme record from [exercise-01](exercise-01-program-charter-and-cadence-for-one-team.md).
- The decision-log entries from [exercise-02](exercise-02-governance-council-pre-read-and-decision-log-drill.md).
- The regulatory crosswalk slice from [mod-311 exercise-01](../../mod-311-regulatory-mapping-for-agents/exercises/exercise-01-eu-ai-act-articles-10-14-15-to-deliverable-map.md).

## Prerequisites

- [Chapter 4 — Authoring the agent-governance slice of a model / system / dataset card](../04-agent-governance-slice-of-model-card.md).
- [Hugging Face model card documentation](https://huggingface.co/docs/hub/en/model-cards) and a reference model card (e.g., a published Claude or Llama card) as the upstream composition target.
- [Mitchell et al. — *Model Cards for Model Reporting*](https://arxiv.org/abs/1810.03677) for context on the original model-card framing.
- [mod-305](../../mod-305-agent-lifecycle-governance), [mod-307](../../mod-307-agent-risk-classification-and-deployment-tiering), [mod-308](../../mod-308-audit-attribution-and-action-receipts), [mod-309](../../mod-309-agent-incident-response) — the artefacts this card references.

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-03-agent-card/`:

1. **`cards/agt-billing-assist-eu.md`** — the full agent-governance card in Markdown form. The card has:
   - YAML frontmatter with `aicg_card_schema`, `host_card_format`, `host_card_ref`, `composed_on_model_cards`, `composed_on_dataset_cards`, `regulatory_perimeter`, `aicg_card_tier`, `aicg_card_last_reviewed`.
   - All six sections per chapter 4's template.
   - Signature block per section (engineer stub) + reviewer countersignature stubs (one per reviewer named in chapter 4's review-discipline table).
2. **`cards/host/agt-billing-assist-eu-host-card.md`** — the host model card (Hugging Face format) that this slice composes onto. Follow Option A (embedded `## Agent governance` section) **or** Option B (linked separate card) per chapter 4; document the choice in the README.
3. **`composition-trace.yaml`** — a trace of the composition metadata: for each upstream model card referenced, the URL, the version, the SHA of the card as consumed. If the upstream card is public (e.g., a vendor's open model card), include its real URL; if private, use a placeholder.
4. **`reviewer-signatures/`** — one YAML file per reviewer countersignature. Each file carries the reviewer's role, signature stub, review date, and any review comments.
5. **`refresh-plan.yaml`** — the 90-day refresh schedule: the next refresh date, the artefacts to re-check, the known upcoming changes (e.g., the pending tier-1 escalation condition closures).
6. **`verify/validate.py`** — script that:
   - validates the card has all six sections,
   - validates the frontmatter has all required fields,
   - confirms composition metadata is present and non-empty,
   - rejects the card if the `last_reviewed` is older than 90 days against `--now`,
   - rejects the card if any section is missing a signature block,
   - rejects the card if the incident-history section's count disagrees with a provided `--incident-record-file`.

## Steps

1. **Read chapter 4.** Note the six sections, the cross-cutting fields, the two composition options.
2. **Pick a real upstream model card.** Choose a published model card (e.g., Hugging Face-hosted) and record its URL and SHA. The composition metadata must be against a real target; otherwise the reader cannot walk upstream.
3. **Draft the frontmatter.** Decide Option A or Option B. If A, the composed-on metadata sits in the host model card's frontmatter with the embedded section below. If B, the governance-slice card is independent and the host card's `Additional Information` links to it.
4. **Author Section 1 (Identity profile).** The DPoP curve, the SPIFFE URI, the JWT access-token profile. Reference mod-302 chapters for each claim.
5. **Author Section 2 (Scope and tier).** Explicitly write the `not approved` list — chapter 4's honesty discipline turns on this. Capture the pending tier-1 escalation with the specific capability-fence cap (€5) and the open conditions.
6. **Author Section 3 (Approval workflow).** The chain from intake → cert gate → council approval → platform promotion. Each step named by date and signer.
7. **Author Section 4 (Audit retention).** The 90d/2y/10y schedule. Explicitly state which regulatory anchor (EU AI Act Article 72, Colorado SB 24-205, GDPR Article 5) each retention window maps to.
8. **Author Section 5 (Incident history).** Both non-serious incidents fully written up: date, class, containment MTT, RCA ref, regression fixture back-fed. The section carries the honesty discipline from chapter 4; omitting an incident is an audit finding.
9. **Author Section 6 (Decommission runbook).** All eight teardown bundle components per mod-305 ch 7. Note the last tabletop date and the next.
10. **Simulate reviewer countersignatures.** For each section, the reviewer's role countersigns with a review comment (even one sentence). Reviewers can disagree with the engineer; chapter 4 does not require unanimity, only that disagreements are recorded.
11. **Write the host card composition.** If Option A, the host card has an `## Agent governance` section with the six sub-sections. If Option B, the host card's Additional Information links to the slice card.
12. **Author the refresh plan.** The 90-day refresh walk per chapter 4's cadence.
13. **Validate.** Run the validator. Fix every rejection.
14. **Self-review.** Three test readings:
    - **The procurement reviewer test.** Hand this card to a hypothetical procurement reviewer at a regulated customer; can they answer "what is this agent approved to do, and what is it not approved to do?" from Section 2 alone?
    - **The auditor test.** Can an auditor walk Section 3 top-to-bottom without encountering a gap?
    - **The researcher test.** If this card appeared in a comparability paper, would a reader unfamiliar with your organisation be able to classify the agent's governance posture against another organisation's agent?

## Acceptance criteria

- The card has all six sections, each signed.
- Each section has at least one reviewer countersignature with a non-empty comment.
- The `composed_on_model_cards` block has at least one real upstream model card URL with a SHA.
- Section 2's `not approved` list has at least four explicit items.
- Section 5 includes both non-serious incidents, with RCA refs and regression-fixture refs.
- Section 6's decommission runbook enumerates all eight teardown bundle components from mod-305 ch 7.
- Validator passes; the card is ≥ 1500 words and ≤ 4000 words in total.
- The refresh plan carries a next-refresh date within 90 days of the exercise's `--now`.
- The host model card (Option A or B) is present and renders without broken links to the slice.
- The card's frontmatter has all six required `aicg_card_*` fields.

## Stretch goals

- **Dual-variant card.** Author a second agent-governance card for `agt-billing-assist-us` — the US variant. Highlight where the two cards differ (tier for Colorado consequential-decision carve-outs, different authority for the OAuth AS, different cross-border transfer posture).
- **External-publication version.** Produce the externally-published version of the card (Option B) hosted at a stable URL path (`https://governance.example.com/cards/billing-assist-eu`). Add the governance-required redaction for sensitive fields (the specific commit SHAs may be redacted to version strings; the specific engineer names may be redacted to role names). The redaction policy is a chapter in itself; document the decision rules in a `redaction-policy.md`.
- **Comparison with vendor system cards.** Walk the published system cards for a comparable vendor-shipped agent (if any are available) and author a short `comparison.md` noting where the AICG slice carries information the vendor card does not, and vice versa. This exercise builds the comparative fluency the card is ultimately scored against.
- **Card as diff.** Author a `card-diff.yaml` that captures what changes between the current card and the post-condition-closure version (what Section 2 looks like after the pending tier-1 escalation lands, what Section 3 looks like with the counsel determination signed). This is the artefact the agent-platform-engineer handoff consumes when the capability change ships.
- **Dataset card composition.** The fine-tune corpus is a dataset; author a minimal dataset card referenced from `composed_on_dataset_cards`. Shape per [Hugging Face dataset card format](https://huggingface.co/docs/hub/en/datasets-cards).
- **Hugging Face Hub test.** If you have a Hugging Face account, push the host model card + governance slice (or a redacted version) to a personal namespace and confirm it renders cleanly. Document any Hugging Face-specific quirks encountered.

## How this fits the capstone

The agent-governance card is the primary per-agent artefact in [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/). Every per-agent decision the capstone's hypothetical council makes — tier change, MCP onboarding, incident risk acceptance — lands on the card. A capstone whose council-facing narrative cites the card is a capstone whose operational substrate is the card; the exercise builds that substrate.

Pattern this exercise builds: the card is the transparency artefact external readers consume. An agent governed well but documented poorly looks worse than an agent governed moderately but documented transparently. The card is the organisation's single most-read agent-governance artefact; invest accordingly.
