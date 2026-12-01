# mod-301 — Role Scope and the Agent Governance Control-Plane Landscape

> First module of the AI Agent Governance Engineer track. Positions the role on the AI Governance level ladder, maps the agent control plane as six engineering surfaces, and frames the surfaces against the NIST AI RMF, ISO/IEC 42001, the regulatory surface agents are deployed under, and the cross-industry security baselines this role closes agent-specific gaps on top of.

**Estimated effort:** 10 hours

## Learning objectives

By the end of this module you should be able to:

- Diagram this role's scope on the AI Governance level ladder — what `ai-governance-analyst` (15) and `ai-risk-engineer` (25) already own, what `ai-evaluation-engineer` (35), `agent-platform-engineer` (40), `agentic-safety-engineer` (40), `senior-ai-governance-architect` (50), and `head-of-ai-governance` (60) inherit or extend, and where the agent-governance engineering craft begins and ends.
- Map the agent-governance control plane as **six surfaces** — identity, authorization, tool-use, lifecycle, oversight / human-in-the-loop, audit / incident — and situate each surface against the NIST AI RMF (GOVERN / MAP / MEASURE / MANAGE) and ISO/IEC 42001 AIMS clauses.
- Read NIST AI RMF 1.0 (AI 100-1) and the Generative AI Profile (AI 600-1) through the agent lens, identifying the MEASURE / MANAGE sub-categories that become load-bearing when the system is autonomous or semi-autonomous.
- Position the EU AI Act, Colorado AI Act, EO 14110 + OMB M-24-10 / M-25-22, and the EU AI Office GPAI Code of Practice as the regulatory surface agents are deployed under, and translate specific obligations into identity / policy / lifecycle / audit / incident engineering deliverables.
- Read CISA + NCSC Guidelines for Secure AI System Development and Google SAIF (with its agent-security addendum) as cross-industry security baselines, and locate the agent-specific control gaps this role closes.
- Author this role's engagement contract with `ai-risk-engineer`, `agentic-ai-engineer`, `agent-platform-engineer`, and `ai-evaluation-engineer` — writing out what this role delivers, consumes, and defers.

## Chapters

1. [`01-role-scope-on-the-level-ladder.md`](01-role-scope-on-the-level-ladder.md) — the role's exact position on the AI Governance ladder; what level 15 / 25 own below, what 35 / 40 / 50 / 60 inherit above, where the engineering craft begins and ends.
2. [`02-the-six-surface-agent-control-plane.md`](02-the-six-surface-agent-control-plane.md) — identity, authorization, tool-use, lifecycle, oversight, audit/incident; how each maps to a downstream module and to NIST / ISO; the canonical request flow that composes them.
3. [`03-nist-ai-rmf-through-the-agent-lens.md`](03-nist-ai-rmf-through-the-agent-lens.md) — AI 100-1 and AI 600-1 read for agents; which MEASURE and MANAGE subcategories become load-bearing; reading-rule checklists.
4. [`04-iso-iec-42001-clause-structure-for-agents.md`](04-iso-iec-42001-clause-structure-for-agents.md) — the 42001 clauses this role's artifacts actually land against; ISO/IEC 42005 interop for impact assessment; the artifact-header hygiene that makes an internal audit readable.
5. [`05-regulatory-surface-for-agents.md`](05-regulatory-surface-for-agents.md) — EU AI Act Articles 12 / 14 / 15 / 26 / 50 / 72 / 73; Colorado AI Act; EO 14110 + OMB M-24-10 and M-25-22; GPAI Code of Practice; GDPR Articles 22 and 25.
6. [`06-cisa-ncsc-and-saif-as-security-baselines.md`](06-cisa-ncsc-and-saif-as-security-baselines.md) — CISA + NCSC Guidelines and Google SAIF (with the agent-security addendum) as baselines; the eight agent-specific gaps this role closes; OWASP as the complementary threat taxonomy.
7. [`07-engagement-contract-with-peers.md`](07-engagement-contract-with-peers.md) — Delivers / Consumes / Defers contracts with `ai-risk-engineer`, `agentic-ai-engineer`, `agent-platform-engineer`, `ai-evaluation-engineer`; secondary contracts; out-of-scope redirects; the one-page scope artifact to ship.

## Exercises

- [`exercises/exercise-01-level-ladder-scope-and-deferral-map.md`](exercises/exercise-01-level-ladder-scope-and-deferral-map.md) — produce a one-page scope + deferral artifact for a specified employer (*NimbusFinance*) that a VP could route against; 2 h.
- [`exercises/exercise-02-agent-governance-six-surface-landscape.md`](exercises/exercise-02-agent-governance-six-surface-landscape.md) — decompose a specified internal agent (*AgentRA*) into the six surfaces, draw its request flow, and localise three incident narratives onto the surfaces; 2 h.
- [`exercises/exercise-03-nist-ai-rmf-and-genai-profile-agent-lens-read.md`](exercises/exercise-03-nist-ai-rmf-and-genai-profile-agent-lens-read.md) — produce an engineering-facing annotation of the MEASURE / MANAGE subcategories that become load-bearing for agents, with per-subcategory runtime signals and control-plane primitives; 2 h.
- [`exercises/exercise-04-regulatory-surface-for-agents-overview.md`](exercises/exercise-04-regulatory-surface-for-agents-overview.md) — produce a regulatory-obligations register for a specified loan-triage agent spanning EU AI Act / Colorado / OMB / GDPR, with a counsel-handoff memo; 2 h.

## Resources

External references are curated in [`resources.md`](resources.md).

## Structure

- `01-…md` … `07-…md`: lecture chapters.
- `exercises/`: per-exercise prompts (solutions live in the paired solutions repo).
- `labs/`: long-form hands-on labs (populated by subsequent autonomous cycles).
- `quizzes/`: knowledge checks (populated by subsequent autonomous cycles).
- `resources.md`: external references.
