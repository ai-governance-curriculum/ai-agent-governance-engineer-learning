# exercise-02: CAEP and SSF revocation playbook authoring

> Companion to [chapter 3 — CAEP and the Shared Signals Framework — revocation playbooks](../03-caep-ssf-revocation-playbooks.md).

**Estimated effort:** 3 hours

## Objective

Author three class-specific SSF/CAEP revocation playbooks, run them against a staging SSF fleet (your own stubs or a provided harness), and produce signed revocation receipts whose per-receiver acks and end-to-end latency meet the sub-1-second SLO. Then run a chaos drill that forces one receiver into failure and confirm the degraded-mode behaviour fires correctly.

The deliverable is the exact artefact an on-call engineer would fire during a real incident — not a slide deck.

## Scenario

Three revocation situations arise from the exercise-01 drill:

- **Playbook A — session revocation only.** Signal A (jailbreak-class scope overreach) is contained by revoking the specific session and freezing one scope. The agent's credential is sound.
- **Playbook B — credential + session cascade.** Signal B (agent impersonation on `inventory-ops-01`) requires immediate credential revocation; every session under the compromised credential must drop.
- **Playbook C — fleet-wide scope freeze.** Signal D (tool-supply-chain compromise on `mcp://example.com/crm.contacts`) requires freezing the scope across all 23 agents holding the grant without revoking the agents themselves.

The staging fleet consists of four SSF receivers: IdP, PDP, MCP registry, and agent runtime. Each exposes a `/ssf/receive` endpoint that accepts [RFC 8417](https://www.rfc-editor.org/rfc/rfc8417) SET envelopes.

## Prerequisites

- [Chapter 3](../03-caep-ssf-revocation-playbooks.md) — SSF transmitter / receiver model, the three revocation classes, the playbook shape, the revocation receipt shape, latency targets.
- [mod-303 ch 8](../../mod-303-authorization-and-policy-as-code-for-agents/08-caep-and-continuous-access-evaluation.md) — CAEP as a continuous-access-evaluation signal (the policy-layer treatment).
- [mod-302 ch 4](../../mod-302-non-human-identity-and-oauth-21-for-agents/04-sender-constrained-tokens-dpop-and-mtls.md) — DPoP / mTLS sender-constraint, which determines how `cnf` claims figure in credential revocation.
- The OpenID [SSF](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) and [CAEP](https://openid.net/specs/openid-caep-1_0.html) specifications.
- [RFC 8417 (SET)](https://www.rfc-editor.org/rfc/rfc8417) — the event-token envelope.
- A local or provided SSF receiver harness (stub endpoints are acceptable; record the harness in the deliverable README).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-02-revocation/`.

1. **`playbooks/playbook-A-session.yaml`**, **`playbook-B-credential.yaml`**, **`playbook-C-fleet-scope.yaml`** — one YAML playbook per scenario matching the chapter-3 shape (steps with dependencies, SLO per step, on-failure actions, idempotent re-run support). Each playbook:
   - Names the CAEP event types it emits.
   - Declares its receivers and audience list.
   - Carries a signature stanza.
   - Is parameterised with the scenario's inputs (session SID; credential `cnf.jkt`; scope URI; fleet filter).
2. **`sets/`** — sample SET envelopes produced by each playbook, serialised as JWS per [RFC 7515](https://www.rfc-editor.org/rfc/rfc7515). Signed with a dev key; record the key in the README.
3. **`runner/`** — a small runner (any language) that:
   - Parses a playbook YAML.
   - Emits each step's SET to the configured receivers.
   - Awaits acks with per-step SLO enforcement.
   - Produces a signed `aicg.revocation.receipt` matching the chapter-3 shape with per-receiver latency and end-to-end latency populated.
4. **`receipts/rv-playbook-A.yaml`**, **`rv-playbook-B.yaml`**, **`rv-playbook-C.yaml`** — signed revocation receipts from one successful run of each playbook against the staging fleet.
5. **`drill/chaos-report.md`** — a report on the chaos-drill run described below, with latency distributions, receiver-failure escalation records, and any SLO violations.
6. **`verify/receipt-schema.json`** and **`verify/validate.py`** — schema for `aicg.revocation.receipt` and validator.
7. **`README.md`** — ≤ 500 words covering:
   - Which key fields of the chapter-3 shape you found easiest to standardise and which were context-specific.
   - How you chose to handle the order between credential revocation and session revocation in playbook B (cascade from the IdP vs explicit both-emissions).
   - The receiver that was slowest in your drills and whether the slowness was infrastructure or protocol-level.

## Steps

1. **Read the chapter and the specs.** The SSF spec is a few hundred lines; read it. The CAEP event catalogue is short; print it and have it beside you.
2. **Stand up the staging fleet.** Four receivers; each accepts a SET at `/ssf/receive`; each returns 200 OK with a signed ack payload within a configurable latency; each logs the event for your inspection. Keep the fleet simple — the exercise is about the playbook, not about receiver implementation.
3. **Author playbook A (session).** The narrowest case; validate the shape before moving on.
4. **Run playbook A.** Produce the first revocation receipt. Validate it against your schema. Confirm every receiver received the SET, signature-verified it, and acked.
5. **Author playbooks B and C.** Observe the dependency differences: playbook B has a credential revoke that must precede or cascade into session revokes; playbook C has fleet-wide scope but no credential component.
6. **Run playbooks B and C.** Produce signed receipts.
7. **Chaos drill.** For each playbook, re-run under a configured failure mode:
   - Receiver P (one of the four) returns 500 for one playbook run.
   - Receiver P returns 200 but delays its ack past the SLO for one playbook run.
   - A signed SET with a bad signature is sent (should be rejected).
   Record each in the chaos report. Confirm the degraded-mode escalation (chapter 3's `on_receiver_failure: escalate`) actually fires in your runner.
8. **Compare to the latency target.** Measure end-to-end on every successful run. Report your p50, p95, and max against the 1000 ms SLO.

## Acceptance criteria

- Three playbook YAMLs, each cleanly parseable and executable by the runner.
- One signed revocation receipt per playbook, validating cleanly against the schema.
- Chaos report covers all three failure modes with per-run evidence (logs, timestamps, escalation records).
- End-to-end latency on the clean runs is below 1000 ms; if above, the report names the specific bottleneck and the remediation candidate.
- The signature on at least one receipt, verified independently, matches the recorded public key.
- Playbook B's credential-first-or-cascade decision is defended in the README against the chapter-3 anti-pattern "Scope revocation before credential revocation."

## Stretch goals

- Implement the **poll delivery mode** as a secondary path on top of your push-mode runner; measure the latency delta.
- Add a **DPoP ([RFC 9449](https://www.rfc-editor.org/rfc/rfc9449)) key-revocation** step to playbook B so the credential revocation also removes the DPoP key from the IdP's acceptable-key list. Confirm a forged DPoP proof on the revoked key fails at the PDP independent of SSF propagation.
- Build a **quarterly drill template** — a YAML wrapper that runs every playbook in sequence against the staging fleet, produces a drill-run receipt, and emits a summary readable by the governance council.
- Extend the schema to enforce that every receiver listed in a playbook appears in the revocation-receipt's `receivers` block; a playbook that emitted to three receivers and recorded acks from two should fail the schema.

## How this fits the capstone

This exercise is where the chapter-3 vocabulary becomes a shippable artefact. The receipts you produce are referenced from the exercise-03 RCA and the exercise-04 post-mortem; the playbooks themselves are the primary artefact the governance council reviews on the quarterly drill. In the capstone ([project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/)), these playbooks are the acute-containment layer — their SLO is the ceiling on your containment DAG's overall latency.
