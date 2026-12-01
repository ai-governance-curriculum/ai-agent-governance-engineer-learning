# exercise-04: DPoP and mTLS-bound access tokens

**Estimated effort:** 3 hours

## Objective

Decide — with specific, defensible reasoning — whether an agent fleet should use **DPoP (RFC 9449)** or **mTLS-bound tokens (RFC 8705)** for sender-constraint. Produce a hands-on **token-theft replay drill** for both options, showing that a stolen bearer token does not grant access without the corresponding key.

## Prerequisites

- Chapter 04 — *Sender-constrained access tokens — DPoP and mTLS*.
- [RFC 9449 — DPoP](https://www.rfc-editor.org/rfc/rfc9449).
- [RFC 8705 — mTLS](https://www.rfc-editor.org/rfc/rfc8705).

## Problem statement

Your organisation has three agent deployments that need to upgrade from bearer to sender-constrained tokens this quarter:

1. **Mesh-resident fleet** — 50 service-side agents running inside an Istio service mesh. Istio already issues mTLS certs via its workload-identity system. SPIFFE-compatible.
2. **Native desktop fleet** — 1,500 installs of a Windows-native agent. Mix of Windows 10 / 11, mostly on individual-employee laptops.
3. **Browser-extension fleet** — 400 installs of a Chrome extension. Reads user's SaaS tabs and calls a backend MCP server.

For each, you must produce the sender-constraint design and run a token-theft drill.

## Requirements

Deliver two artifacts.

### Artifact 1 — `sender-constraint-decision-matrix.md`

#### A. Per-fleet decision

For each of the three fleets, decide **DPoP**, **mTLS**, or **both** and defend the choice against the chapter-4 decision matrix. Include:

- **Why not the other option.** For the mesh fleet, why is DPoP alone wasteful? For the extension fleet, why is mTLS infeasible?
- **Key-storage story.** Where is the keypair / certificate held? HSM, OS keychain, cloud KMS, WebCrypto `chrome.storage.session`?
- **Rotation cadence.** How often is the key / certificate rotated?
- **Token lifetime.** Compatible with the sender-constraint primitive?
- **DPoP nonce enforcement.** Required (mid/high-tier) or optional (low-tier)? Why?
- **Resource-server handling.** Does the RS enforce `cnf.jkt` / `cnf.x5t#S256` on every request? Where is the `jti` replay cache?

#### B. Composition with chapter-3 token exchange

For each fleet, describe how sender-constraint binds to the token-exchange chain:

- Which hop(s) carry which `cnf`?
- When an exchanged token arrives at the receiver, does the receiver verify the DPoP/mTLS binding against the *original* key or the *exchanged* key?

#### C. Composition with chapter-7 SPIFFE

For the mesh fleet: show how SPIFFE X.509-SVIDs provide the mTLS certificate and how `x5t#S256` in the OAuth token binds to the SVID's thumbprint — and how the rotation of the SVID (every ~5–50 min) affects the OAuth token binding.

### Artifact 2 — `token-theft-replay-drill.md`

For each of the three fleets, design a **token-theft replay drill** that demonstrates the sender-constraint works. For each drill:

1. **Threat scenario** — what, concretely, is the attacker's capability? Example for the extension fleet: "attacker captures a `chrome.storage.local` dump from a malicious extension running on the same browser."
2. **Setup** — what credentials / tokens / keys does the drill prepare?
3. **Theft step** — what is "stolen" and how is it transported to the attacker-controlled host?
4. **Replay attempt** — the specific HTTP request the attacker crafts, with headers, body, and target endpoint.
5. **Expected result** — the specific error code / status / log entry the resource server produces that proves the sender-constraint stopped the replay.
6. **Negative control** — a *legitimate* request from the original agent that succeeds, demonstrating the drill's expected outcome is specific to the attack and not a general availability issue.
7. **Residual risk** — what remains an open attack after sender-constraint is applied? (The attacker has the private key; or the DPoP replay window; or the certificate's lifetime.)

Three drills total — one per fleet.

## Acceptance criteria

- Decision matrix covers all three fleets with every bullet in Requirements §A filled in.
- Each fleet has a defended choice with specific failure modes the alternative would cause.
- The composition sections (chapter 3, chapter 7) are not hand-waves — they say specifically which `cnf` claim is where and how rotation interacts.
- Each of the three drills is concrete enough to execute (headers specified, endpoints named, expected error codes given).
- The negative-control step for each drill is present — prove the drill only fails under attack, not in general.
- Residual risk section honestly names what sender-constraint does *not* defend.

## Stretch goals

- Implement one drill (your choice) against a toy authorization server and a toy resource server. Use the [`py-oauthlib`](https://pypi.org/project/oauthlib/) library, [`dpop`](https://pypi.org/project/dpop/) library, or build minimal servers in FastAPI. Capture the request / response trace and attach it.
- For the mesh fleet, produce the **Istio configuration** (`AuthorizationPolicy`, `RequestAuthentication`) that enforces the `cnf.x5t#S256` match at the sidecar.
- Add a **FAPI 2.0 variant**: redo the native-desktop drill under FAPI 2.0 constraints (PAR required, PKCE, DPoP mandatory). Show what the FAPI 2.0-compliant flow looks like and whether the original drill still passes.
- Produce a **DPoP nonce exhaustion drill**: an attacker attempts to collect enough DPoP proofs to stage a near-term replay; show how `jti` replay cache + nonce enforcement + short DPoP lifetime make the attack economically infeasible.
