# Lab 03 — From baselines to surfaces: a guided walkthrough

**Duration:** 45–60 minutes.

**Objective.** Compose the two security baselines from chapter 06 — CISA + NCSC Guidelines for Secure AI System Development (lifecycle backbone) and Google SAIF with its agent-security addendum (three agent principles) — against the six control-plane surfaces from chapter 02, producing a program-plan starter matrix you can reuse when scoping a new agent-governance program. This lab walks you through the composition step-by-step with filled-in example rows, then asks you to complete the matrix for two additional scenarios.

**Prerequisites.**

- Chapter 02 — the six surfaces and their downstream modules.
- Chapter 06 — the CISA + NCSC lifecycle backbone (secure design / develop / deploy / operate), SAIF's three agent principles (well-defined controllers / limited powers / observable actions), and the eight agent-specific gaps.
- (Nice to have) Chapter 03 — enough to fill the NIST column with real subcategories.
- A terminal and a Markdown-aware editor. No code execution required for this lab; all steps are structured authoring with validation checkpoints at the end.

**Why it matters.** Chapter 06 ends with the compact mental frame: *SAIF three principles → CISA + NCSC lifecycle backbone → six surfaces → agent-specific module deliverables → OWASP as the test oracle.* The frame is only useful if you can translate it into a one-pager a program lead can approve. This lab turns the frame into that one-pager.

---

## Step 1 — Create the working file

```bash
mkdir -p ~/lab-301-03
cd ~/lab-301-03
touch baseline-to-surface-matrix.md
```

**Checkpoint.** `baseline-to-surface-matrix.md` exists.

---

## Step 2 — Add the matrix skeleton

Open `baseline-to-surface-matrix.md` and paste the skeleton below. The columns encode the chapter-06 composition order: a SAIF principle and a CISA/NCSC lifecycle stage together name *when* in the program plan a surface shows up; the surface and gap columns name *what* work the agent-governance engineer owns.

```markdown
# Baseline-to-surface composition matrix — v0 (starter)

| # | SAIF agent principle | CISA/NCSC lifecycle stage | Primary surface(s) | Chapter-06 gap closed | Owning module | Primary NIST subcategory |
|---|---|---|---|---|---|---|
| 1 | Well-defined human controllers | Secure design | 1 (Identity) | Gap 1 — NHI assurance for autonomous agents | mod-302 | GOVERN-1 / MANAGE-2.1 |
| 2 | Limited powers | Secure design | 2 (Authorization) | Gap 2 — fine-grained policy-as-code with regression | mod-303 | MANAGE-2.3 |
| 3 | Limited powers | Secure development | 3 (Tool use) | Gap 3 — MCP server lifecycle and A2A propagation | mod-304 | MAP-4 / MANAGE-3.1 |
| 4 | Well-defined human controllers | Secure deployment | 4 (Lifecycle) | Gap 4 — agent lifecycle discipline | mod-305 | GOVERN-4 / MANAGE-4 |
| 5 | Well-defined human controllers | Secure operation | 5 (Oversight / HITL) | Gap 5 — operationalised HITL / consent / delegation | mod-306 | MANAGE-2.3 |
| 6 | Observable actions and planning | Secure operation | 6 (Audit / incident) | Gap 7 — action-receipt and reproduction-bundle | mod-308 | MEASURE-2.9 |
| 7 | Observable actions and planning | Secure operation | 6 (Audit / incident) | Gap 8 — agent-specific incident playbooks + regression back-feed | mod-309 | MANAGE-2.4 / MANAGE-4.3 |
```

**Checkpoint.** Your file contains the seven-row seed matrix.

---

## Step 3 — Explain each row in one sentence

Beneath the matrix, add a short "row-notes" section that justifies each row. Example wording for row 1:

```markdown
## Row-notes

- **Row 1** — SAIF's *well-defined human controllers* principle attaches at the design stage because you cannot control an agent whose identity you cannot name; identity is Surface 1 and mod-302 is where OAuth 2.1 flow selection, sender-constraint, SPIFFE, and claim profiles close Gap 1.
```

Write a one-sentence row-note for each of rows 2 through 7 using the same template: *SAIF principle → lifecycle stage → surface → chapter-06 gap → module*. Resist the temptation to over-elaborate — the row notes exist so a reader opening the one-pager cold knows why each row is there.

**Checkpoint.** Your file now has seven row-notes, one per row, each citing a SAIF principle, a CISA/NCSC stage, a surface, a gap, and a module. The chapter-06 reading is directly recoverable from the row-notes.

---

## Step 4 — Add the missing surface

The seed matrix covers all six surfaces, but Gap 6 from chapter 06 — *risk classification and deployment tiering* (closed by mod-307) — is not yet in the matrix. Risk classification is a cross-surface activity (it drives thresholds on every surface), so it needs its own row rather than being folded into an existing one.

Add row 8 to the matrix:

```markdown
| 8 | Limited powers | Secure design | Cross-surface (all 1–6) | Gap 6 — risk classification and deployment tiering | mod-307 | MAP-5 |
```

Then add a row-note explaining why this row crosses all six surfaces (chapter 06 gap 6 names "a four-axis (capability × blast-radius × autonomy × data) classification" that becomes a *policy input* on every surface — identity assurance level, policy bundle, tool-scope narrowing, lifecycle gate, approval-gate threshold, audit sampling rate).

**Checkpoint.** The matrix has eight rows and all eight chapter-06 gaps are now represented.

---

## Step 5 — Scenario A: *finance-copilot-prod*

Use the matrix to scope a new agent governance program. The agent: `finance-copilot-prod`, an internal agent that reads SAP data for the finance team, drafts commentary on variance reports, and (with human approval) posts commentary into SharePoint. Deployed into EU jurisdictions.

Add a new section `## Scenario A — finance-copilot-prod` and for each of the eight rows record one concrete deliverable *for this agent*. Example rows below; populate the remaining six:

```markdown
## Scenario A — finance-copilot-prod

| Row | Concrete deliverable for finance-copilot-prod |
|---|---|
| 1 | OAuth 2.1 client credentials + DPoP sender-constraint profile for the agent's SAP read role; SPIFFE SVID for the workload. |
| 2 | OPA policy bundle denying any SharePoint *write* that is not preceded by a `human-required` outcome; regression fixtures for both paths. |
| 3 | — fill in — |
| 4 | — fill in — |
| 5 | — fill in — |
| 6 | — fill in — |
| 7 | — fill in — |
| 8 | — fill in — |
```

Keep each deliverable to ≤ 25 words. Prefer specificity (name the protocol, the primitive, the module) over abstraction ("good governance"). Where the chapter does not give you enough detail to be specific — e.g., you do not yet know the SharePoint MCP server's attestation shape — write the deliverable as a stub and mark it `[consumes from agent-platform-engineer]` or `[consumes from ai-risk-engineer]` per chapter 07.

**Checkpoint.** Scenario A has eight concrete deliverables and every "consumes-from-peer" dependency is explicitly labelled.

---

## Step 6 — Scenario B: *support-triage-prod*

Repeat Step 5 for a second agent: `support-triage-prod`, an external-facing customer-support agent that reads customer tickets, drafts responses, and (with no human approval for low-blast-radius actions) sends boilerplate replies. Deployed into Colorado and the EU; blast-radius tier T2 (chapter 02 vocabulary).

Add a `## Scenario B — support-triage-prod` section and fill in all eight rows. This scenario should tease out at least two differences from Scenario A:

- Row 5 (Oversight / HITL) — because low-blast-radius actions send *without* approval, the HITL design is different; Chapter 06 Gap 5 still applies but with a different threshold.
- Row 8 (risk classification / tiering) — the Colorado AI Act's "consequential decision" test (chapter 05) matters here in a way it did not for the internal finance copilot; the tiering has to reflect that.

**Checkpoint.** Scenario B is populated with eight deliverables and names *at least two* explicit differences from Scenario A in a short paragraph beneath the table.

---

## Step 7 — Add the OWASP acceptance-taxonomy column

Chapter 06 names OWASP as the "test oracle" — not what to build, but what to probe against. Add a *ninth column* to the main matrix (Steps 2–4) called **OWASP acceptance taxonomy**. Populate it with the chapter-06 citations:

```markdown
| # | ... | Primary NIST subcategory | OWASP acceptance taxonomy |
|---|---|---|---|---|---|---|---|
| 1 | ... | GOVERN-1 / MANAGE-2.1 | OWASP Non-Human Identities Top 10 (2025) |
| 2 | ... | MANAGE-2.3 | OWASP Top 10 for LLM Applications 2025 — LLM08 (Excessive Agency) |
| 3 | ... | MAP-4 / MANAGE-3.1 | OWASP Agentic AI Threats and Mitigations |
| 4 | ... | GOVERN-4 / MANAGE-4 | OWASP Non-Human Identities Top 10 (2025) — improper offboarding |
| 5 | ... | MANAGE-2.3 | OWASP Agentic AI Threats and Mitigations |
| 6 | ... | MEASURE-2.9 | OWASP Top 10 for LLM Applications 2025 |
| 7 | ... | MANAGE-2.4 / MANAGE-4.3 | OWASP Agentic AI Threats and Mitigations |
| 8 | ... | MAP-5 | OWASP Top 10 for LLM Applications 2025 — LLM08 (Excessive Agency) |
```

The exact LLM-list item numbering shifts across OWASP versions; chapter 06 notes this explicitly. If you are uncertain whether the current OWASP Top 10 for LLM Applications iteration numbers "Excessive Agency" as LLM08, write `<!-- needs-research: confirm current Excessive Agency number -->` rather than guessing.

**Checkpoint.** The main matrix now has a ninth column populated with OWASP taxonomy citations from chapter 06.

---

## Step 8 — Hand it off

Close the file with a short "Handoff notes" section:

```markdown
## Handoff notes

- This matrix is a **program-plan starter**, not a control library. The `senior-ai-governance-architect` (level 50) curates the control library; this role contributes the rows.
- Columns the `ai-evaluation-engineer` (level 35) uses most: *Primary surface(s)*, *Primary NIST subcategory*, *OWASP acceptance taxonomy*. They determine which runtime signals the release-gate specification references.
- Columns the `agent-platform-engineer` (level 40) uses most: *Primary surface(s)* and *Owning module*. They determine which services enforce which row.
- Columns the `ai-governance-analyst` (level 15) uses most: *Primary NIST subcategory* and *Chapter-06 gap closed*. They use these to maintain the framework-crosswalk tool.
```

**Checkpoint.** Your `baseline-to-surface-matrix.md` file now contains:

1. A seed matrix covering all six surfaces and all eight chapter-06 gaps (nine columns including OWASP).
2. Row-notes explaining the composition logic.
3. Two scenario populations (`finance-copilot-prod` and `support-triage-prod`).
4. A handoff-notes section naming which columns which peer role reads first.

---

## Final checkpoint

Verify the file passes these quick checks:

1. All eight chapter-06 gaps appear under the *Chapter-06 gap closed* column (grep: `grep -c "Gap " baseline-to-surface-matrix.md` should return at least 16 — eight in the matrix + eight in the row-notes).
2. Every row cites an owning module in the mod-302 … mod-309 range.
3. Every row cites at least one SAIF principle and one CISA/NCSC lifecycle stage.
4. Both scenario tables have exactly eight deliverable rows.
5. No row contains the word "security" without a specific primitive next to it (the chapter-06 reading rule: "each incident localisation names a specific primitive rather than a generic category").

**What to do with the output.** This matrix is the first artifact you print and pin on the team wiki when you join a new program — alongside the one-page scope + engagement artifact from chapter 07. The matrix explains *what* work the program has in front of it; the scope artifact explains *who* does it. Together they give you a program-plan surface that an incoming VP or auditor can route against.

**Stretch (optional, not evaluated).** Instantiate a third scenario for a public-sector deployment that falls under OMB M-24-10 (chapter 05) — add a column *US public-sector obligation (M-24-10 / M-25-22)* and populate it. This foreshadows mod-310 and mod-311 work and tests whether the matrix can absorb a new regulatory overlay without losing shape.
