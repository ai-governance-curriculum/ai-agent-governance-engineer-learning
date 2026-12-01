# Prerequisites for the AI Agent Governance Engineer track

The AI Agent Governance Engineer is a **level-30 engineering specialist** in the AI Governance family. The track assumes the following entry skills; nothing on this list is re-taught here.

## Lower-level tracks assumed as entry skill

| Track | Level | What is assumed |
|---|---|---|
| [`ai-infra-junior-engineer`](../ai-infra-junior-engineer-learning) | 10 | Linux, Git, Python, packaging, HTTP APIs, OAuth 2.0 basics — the engineering-craft baseline for any code this role writes. |
| [`ai-governance-analyst`](../ai-governance-analyst-learning) | 15 | Operational analyst work this role consumes — AI-system-inventory maintenance (now including agents), framework-crosswalk legwork, first-draft impact assessments, regulatory tracking, control tracking, reading eval / red-team / audit evidence and filing it. |
| [`ml-engineer`](../ml-engineer-learning) | 20 | Classical ML / PyTorch / sklearn / MLflow fundamentals. Needed to read model-risk-engineer deliverables with comprehension; not re-taught. |
| [`ai-risk-engineer`](../ai-risk-engineer-learning) | 25 | Model-centric AI risk engineering — harm-model authoring, LLM / agent red-team engineering, adversarial-ML evaluation, fairness / privacy / guardrail-effectiveness methodology. This track **extends** that methodology to the agent control plane; it does not re-teach the methodology. If you are new to the methodology, complete that track first. |
| [`llm-application-developer`](../llm-application-developer-learning) | 25 | LLM / prompt / tool-call / streaming fundamentals. Needed to read and critique the agent code this role governs. |
| [`rag-engineer`](../rag-engineer-learning) | 25 | Retrieval substrate fundamentals. Needed to reason about retrieval-mediated agent risks (indirect prompt injection via retrieved context). |

## Working knowledge

You are expected to arrive with working comfort in:

- **OAuth 2.0 and OpenID Connect** at the level of RFC 6749 + RFC 7636 (PKCE) + OpenID Connect Core. This track jumps directly into OAuth 2.1 and the non-human / agent flows (Dynamic Client Registration, Token Exchange, DPoP, mTLS, Device Grant, Native-App, CIBA).
- **Policy engines** — at least one of OPA / Rego, Cedar, OpenFGA / SpiceDB at an "I have authored and tested policies" level.
- **Zero-trust vocabulary** — the PDP / PEP split from NIST SP 800-207.
- **OpenTelemetry** — enough to instrument a Python service with spans and events.
- **Reading regulation** — comfortable reading the EU AI Act, NIST publications, and OMB memos without a legal intermediary. This track translates regulation into engineering deliverables; it does not teach regulatory reading from scratch.

## Not taught here

| Topic | Owner |
|---|---|
| Building agents (ReAct, framework mechanics, tool-call plumbing, single-agent patterns, agent memory basics) | [`agentic-ai-engineer`](../agentic-ai-engineer-learning) (level 30, AI Engineering family) |
| Application-layer evaluation methodology (judges, RAG eval, eval-gated CI/CD, online eval) | [`ai-eval-engineer`](../ai-eval-engineer-learning) (level 30, AI Engineering family) |
| Statistical / benchmark / calibration methodology depth | [`model-evaluation-engineer`](../model-evaluation-engineer-learning) (level 30, ML Engineering family) |
| Harm-model authoring, LLM red-team engineering, adversarial-ML, fairness / privacy / guardrail-effectiveness methodology | [`ai-risk-engineer`](../ai-risk-engineer-learning) (level 25, Governance family — prerequisite here) |
| Agent-platform implementation (runtime, MCP registry service, tool gateway, model gateway, safety plane) | [`agent-platform-engineer`](../agent-platform-engineer-learning) (level 40, AI Engineering family) |
| Release-assurance / audit-trail / regulator-facing methodology depth | [`ai-evaluation-engineer`](../ai-evaluation-engineer-learning) (level 35, Governance family) |
| Platform-scale ML/AI security, identity-platform engineering depth | [`security-learning`](../security-learning) / [`ai-infra-security`](../ai-infra-security-learning) (level 35) |
| Frontier-agent red-team methodology and dangerous-capability evaluation | [`agentic-safety-engineer`](../agentic-safety-engineer-learning) (level 40, Governance family) |
| Enterprise AI control-library architecture, policy taxonomy, cross-jurisdiction reconciliation | [`senior-ai-governance-architect`](../senior-ai-governance-architect-learning) (level 50, Governance family) |
| Legal opinion on AI regulation | Legal counsel (out of scope) |
| SOC-side incident handling, forensics, DFIR | SecOps / DFIR (out of scope) |

## Recommended reading before starting

- NIST AI RMF 1.0 (AI 100-1) + Generative AI Profile (AI 600-1).
- ISO/IEC 42001:2023 and ISO/IEC 42005:2025 overviews.
- EU AI Act — focused read on Articles 14 (human oversight), 15 (accuracy / robustness / cybersecurity), 50 (transparency), 72 (post-market monitoring), and 73 (serious-incident reporting).
- OAuth 2.1 (IETF draft) end-to-end; RFC 8693 (Token Exchange), RFC 9449 (DPoP), RFC 9068 (JWT Access Tokens), RFC 9396 (Rich Authorization Requests), RFC 9470 (Step-Up Authentication) for the identity substrate.
- Model Context Protocol — Specification + Authorization.
- OWASP Top 10 for LLM Applications (2025), OWASP Agentic AI Threats and Mitigations, OWASP Non-Human Identities Top 10.
- Google SAIF with the agent-security addendum; CISA + NCSC Guidelines for Secure AI System Development.
- At least one of the frontier-lab deployment-tiering shape templates — Anthropic RSP, OpenAI Preparedness, or Google DeepMind FSF — so the capability-fence tiering in mod-307 reads as a shape adaptation rather than a novelty.
