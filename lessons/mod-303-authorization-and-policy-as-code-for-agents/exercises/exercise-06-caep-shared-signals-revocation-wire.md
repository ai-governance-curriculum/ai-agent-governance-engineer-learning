# exercise-06: CAEP / Shared Signals revocation wire

**Estimated effort:** 3 hours

## Objective

Wire the [Shared Signals Framework](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) + [CAEP](https://openid.net/specs/openid-caep-specification-1_0.html) revocation channel into the Rego bundle from exercise-02 so that a revocation event reaches the PDP's decision in under one second. Prove the latency with a measured drill. Author the integration-test entries in the chapter-9 regression suite that fail if the wire regresses.

## Prerequisites

- Chapter 08 — *CAEP / Shared Signals for continuous access evaluation*.
- Chapter 09 — *Policy regression testing — catching drift before rollout*.
- Exercise-02 completed — you have a working `customer-ops` Rego bundle with `underwriting:write_decision`.
- A way to run a minimal HTTP server locally (Python / Node / Go — your choice) to serve as the SSF receiver.

## Problem statement

Build a thin **SSF receiver** that accepts [SETs (RFC 8417)](https://www.rfc-editor.org/rfc/rfc8417) over HTTP push and updates a CAEP data file the OPA bundle reads. Extend the Rego policy to deny based on CAEP state. Measure end-to-end propagation. Author the regression entries that keep the wire honest.

## Requirements

Deliver a directory `caep-wire/`.

```
caep-wire/
  receiver/
    server.py                 (or server.js / server.go — ~200 lines)
    verify.py                 (SET verification helpers — JWS sig, iss, aud, jti dedupe)
    state_store.py            (atomic writes to data/caep_revocations.json)
    README.md                 (how to run, how to generate a signing key for a mock transmitter)
  transmitter-mock/
    emit.py                   (emit SETs with configurable event type and subject)
    events/
      session-revoked.json
      token-claims-change.json
      credential-change.json
      rar-entry-revoked.json  (custom event type; schema URI documented)
  bundle-extension/
    policies/
      helpers/
        caep.rego             (extends chapter 3's bundle)
    data/
      caep_revocations.json   (empty on start; the receiver writes here)
    main_test.rego            (new tests; see below)
  drills/
    propagation-latency.sh    (end-to-end timing)
    propagation-latency.md    (results + analysis)
  regression/
    caep_integration_tests.yaml  (chapter 9 integration entries)
  README.md
```

### Receiver requirements

- Accept HTTP POST `application/secevent+jwt` as per [RFC 8935 §2.1](https://www.rfc-editor.org/rfc/rfc8935).
- Verify:
  - JWS signature against a locally-held transmitter JWK set.
  - `iss` matches the configured transmitter.
  - `aud` matches the receiver's own URL.
  - `jti` not seen in the last 24 h (dedup store).
- Parse `events` — handle at minimum the five event types listed in the `events/` directory.
- Atomically update `data/caep_revocations.json` with the new state (write-to-temp + rename pattern).
- Return 202 Accepted on success per [RFC 8935 §2.3](https://www.rfc-editor.org/rfc/rfc8935). Return 400 with `invalid_request` on validation failure.

### Policy extension (`bundle-extension/`)

- `helpers/caep.rego` reads `data.caep_revocations` with helpers `session_revoked`, `token_dirty`, `credential_dirty`, `rar_entry_revoked(entry_id)`, `assurance_downgraded`.
- The bundle's root `decision` rule in `main.rego` conjoins `not session_revoked`, `not credential_dirty`, etc. — produce specific deny rules with `reason_contains` strings for each.
- Add a `caep-degraded` mode: if the receiver has not updated the file in the last `N` seconds (configurable, default 60), set a flag and deny every action with `required_tier <= 2` (high-risk).

### Tests (`bundle-extension/main_test.rego`)

- Positive: without any CAEP revocations, the exercise-02 happy-path still allows.
- Negative, one per event type: with each kind of revocation present in the data, the appropriate deny fires with the appropriate reason.
- Degraded: with the `caep_degraded` flag true, high-risk actions deny.
- RAR entry: a revoked RAR entry removes its coverage, so a request that depended on it denies with reason `rar_entry_revoked`.

### Latency drill (`drills/propagation-latency.sh`)

- Start the receiver.
- Mint a fresh signing key; configure the receiver and transmitter.
- In a loop (≥ 50 iterations): emit a `session-revoked` SET with a unique subject id and timestamp `T_emit`; immediately poll `data/caep_revocations.json` until the subject id appears, recording `T_seen`.
- Compute median, p99, and max latency across the loop.
- Write results to `propagation-latency.md` with a one-paragraph analysis against the one-second SLO. Note what you would do to improve latency if it is close to or over the SLO.

### Regression entries (`regression/caep_integration_tests.yaml`)

Chapter 9 integration test entries covering:

1. Baseline allow (no revocation).
2. Session revocation flips allow to deny.
3. Token-claims-change flips allow to deny for the specific role-dependent action.
4. Credential-change flips allow to deny for every subsequent action for the subject.
5. RAR-entry revocation removes coverage without revoking the whole session.
6. Assurance downgrade flips allow to deny for actions requiring the dropped `acr`.
7. CAEP-degraded mode denies high-risk actions.
8. Replay: duplicate SET (same `jti`) is ignored.

Each entry has `setup`, `steps`, `expect`.

## Starter guidance

- Use `jwcrypto` (Python), `jose` (Node), or `github.com/lestrrat-go/jwx` (Go) for JWS verification.
- Mock the transmitter's signing key pair locally — no need to integrate with a real IdP.
- The receiver's write to `caep_revocations.json` is the critical path for latency. Use fsync + rename; measure if that is a limiting factor.
- OPA's `--bundle` watch mode (`opa run -s --bundle ... --watch`) auto-reloads on data file changes — use it to make the integration test live-reactive.
- Represent `rar_entries` revocation state with your custom event type; document its schema URI in `transmitter-mock/events/rar-entry-revoked.json`.

## Acceptance criteria

- The receiver verifies signature, `iss`, `aud`, `jti` correctly; invalid SETs are rejected with 400 and a documented error.
- The receiver updates `data/caep_revocations.json` atomically; concurrent emissions do not corrupt the file.
- The policy extension passes all `main_test.rego` tests (positive, per-event-type negatives, degraded mode).
- The latency drill runs ≥ 50 iterations and reports median / p99 / max; p99 is **below 1 second** (or the `propagation-latency.md` explains credibly why not and what would fix it).
- The regression suite entries are complete and representative; a reviewer reading `caep_integration_tests.yaml` can understand what each entry proves.
- READMEs document how to run each piece from scratch.

## Stretch goals

- **Poll fallback.** Implement the [RFC 8936 poll-delivery](https://www.rfc-editor.org/rfc/rfc8936) endpoint on the receiver and a poll-mode mode on the transmitter mock. Measure latency under poll vs push.
- **Multi-region.** Run two receivers behind a load balancer; show that both receive and converge; measure cross-receiver drift.
- **Chained revocation.** Model the case where a credential-change event implies session revocation for every session held by the subject; show the policy handles the implication without needing a second event.
- **Bulk revocation.** Emit a batch of 10,000 `session-revoked` events for a compromised fleet; measure receiver throughput and the resulting PDP data-file size. Discuss when the data file becomes a performance concern and what you would do (secondary index, time-bucketed splits, etc.).
- **Incident-mode interaction.** Wire this receiver's "receiver unhealthy" signal to activate `incident_mode = true` in the policy's data (this is also a chapter 7 / mod-309 composition). Show the joint behaviour under a simulated outage.
