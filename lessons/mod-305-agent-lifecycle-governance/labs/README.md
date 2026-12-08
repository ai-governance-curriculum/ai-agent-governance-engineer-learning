# Labs for mod-305-agent-lifecycle-governance (Agent Lifecycle Governance)

Guided, step-by-step hands-on sessions. Each lab uses the module's canonical running example (`billing-assist-01`) and produces local files you can inspect — no live network calls. Labs are muscle memory; they do not replace the from-scratch authoring in `exercises/` (which runs against a different agent, `support-triager-01`).

- [`lab-01-intake-deny-rules-on-the-wire.md`](lab-01-intake-deny-rules-on-the-wire.md) — walk the chapter-2 ISO/IEC 42005-shape intake form and the six deny rules by building a canonical form, authoring the rules in rego (with a pure-Python mirror), and running surgical mutations that each trip exactly one rule. Finishes by tying each rule to the chapter-8 Article 25 default it holds up. 45–60 minutes.

- [`lab-02-certification-gate-decision-procedure.md`](lab-02-certification-gate-decision-procedure.md) — implement the chapter-3 certification gate as a pure, deterministic function, run it against the four canonical evidence artefacts for `billing-assist-01`, then watch five surgical failure bundles (stale, coverage gap, unaccepted high-severity, fence mismatch, signer not approved) each produce a single-reason deny. 60–75 minutes.

- [`lab-03-decommission-bundle-completeness.md`](lab-03-decommission-bundle-completeness.md) — build the chapter-7 six-surface teardown bundle, implement the auditor-side completeness + ordering checker (retention transfer precedes status transition; OAuth revocation precedes SCIM delete), reproduce the three chapter-7 failure modes (partial, phantom via SLO breach, retention drift), and construct an incident-mode bundle with the frozen-retention marker and expanded signatories. 60–75 minutes.

Prerequisites, step-by-step instructions, expected outputs, checkpoints, and optional stretch work are in each lab file.
