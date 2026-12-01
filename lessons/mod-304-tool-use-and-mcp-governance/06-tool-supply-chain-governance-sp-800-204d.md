# MCP tool supply-chain governance per NIST SP 800-204D

> **This chapter answers:** when the gateway in [chapter 5](05-mcp-tool-call-authorization-contract.md) says "I will only proxy for a server whose manifest signature verifies and whose supply-chain evidence is current," what exactly must that evidence look like, how is it produced, how is it verified, and how do we handle third-party MCP servers whose build pipeline is not ours to control?

## Why MCP amplifies supply-chain risk

An MCP server is an executable (a container, a binary, or a Node/Python process) that your agent trusts to produce tool outputs that will be read back to a model. Two properties make it a disproportionately dangerous supply-chain target.

1. **Tool outputs are often concatenated into the model's instruction stream.** A compromised server can inject text that the model interprets as an instruction (indirect prompt injection; see [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md) for the threat framing). This is the attack that makes an MCP compromise categorically different from compromising a stateless internal API.
2. **The tool manifest is user-visible content the model sees at session start.** Compromise of the *manifest* — before any tool is even called — can steer the agent into misbehavior. Every tool description, every input-schema `description` field, is a potential injection vector. [Chapter 3](03-enterprise-mcp-server-registry.md) covered manifest review at intake; this chapter covers the pipeline that keeps that review honest over time.

[NIST SP 800-204D — *Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf) is the authoritative framework for applying SSC security to cloud-native applications. Read it once cover to cover. The rest of this chapter applies its five building-block ideas — verifiable provenance, signed artifacts, SBOM-driven vulnerability management, in-pipeline attestations, and runtime verification — to the MCP surface.

## The five supply-chain artifacts the registry must track

Every registry entry ([chapter 3](03-enterprise-mcp-server-registry.md)) references five artifacts. All five are first-class: a missing artifact is a missing control.

### 1. Provenance of the MCP server binary / image

**Artifact.** A [SLSA v1.0 provenance predicate](https://slsa.dev/spec/v1.0/provenance) describing how the binary / image was built: builder identity, source repo + commit, build config, dependencies, start/end times, digest of output. In the in-toto envelope shape:

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    {
      "name": "billing-mcp-stripe",
      "digest": {"sha256": "4f7a...c9"}
    }
  ],
  "predicateType": "https://slsa.dev/provenance/v1",
  "predicate": {
    "buildDefinition": {
      "buildType": "https://corp.example.com/build/github-actions@v1",
      "externalParameters": {
        "source": "https://github.com/example-corp/billing-mcp",
        "ref": "refs/tags/v2.4.1",
        "entrypoint": ".github/workflows/release.yml"
      },
      "internalParameters": {"go_version": "1.23.4"},
      "resolvedDependencies": [
        {"uri": "git+https://github.com/example-corp/billing-mcp@abc123", "digest": {"gitCommit": "abc123..."}}
      ]
    },
    "runDetails": {
      "builder": {"id": "https://github.com/actions/runner/hosted-ubuntu-22.04"},
      "metadata": {
        "invocationId": "run-91823",
        "startedOn": "2026-11-14T11:58:00Z",
        "finishedOn": "2026-11-14T12:00:00Z"
      }
    }
  }
}
```

**Target SLSA build level by tier.** (The SLSA v1.0 build track has four levels; the registry's `risk_tier` sets the floor.)

| Server tier | SLSA build level required |
|---|---|
| Tier 1 (highest blast radius) | Build Level 3 minimum, Build Level 4 preferred |
| Tier 2 | Build Level 3 |
| Tier 3 | Build Level 2 |
| Tier 4 (read-only, low blast radius) | Build Level 1 |

**Who produces it.** For in-house servers, the CI pipeline the platform or source-of-truth team runs. For third-party servers, the vendor — if they do not produce it, this is a procurement finding and the server does not clear tier 1/2 regardless of other posture.

### 2. Attestation of the tool-manifest author

**Artifact.** The signature over the canonicalised `tools/list` response, bound to an identity that the registry trusts. [Sigstore cosign](https://docs.sigstore.dev/cosign/signing/overview/) supports two signing modes:

- **Key-based.** A long-lived public key is pinned in the registry. Simple, but requires key rotation discipline.
- **Keyless.** The signer presents an OIDC identity to [Fulcio](https://docs.sigstore.dev/certificate_authority/overview/); Fulcio returns a short-lived certificate; the signature + certificate + Rekor transparency log entry are the artifact. Preferred because rotation is automatic and the signer identity is the OIDC subject, not a key fingerprint.

```bash
# keyless signing in CI
cosign sign-blob \
  --identity-token "$OIDC_TOKEN_FROM_WORKFLOW" \
  --output-signature billing-mcp-stripe-tools.json.sig \
  --output-certificate billing-mcp-stripe-tools.json.cert \
  --bundle billing-mcp-stripe-tools.json.bundle \
  billing-mcp-stripe-tools.json
```

**What the registry pins.** For keyless, the registry pins (a) the OIDC issuer URL, (b) the expected identity (e.g., `spiffe://corp.example.com/release-bot` or a GitHub workflow identity), (c) the Rekor instance URL. The certificate's subject is compared against this triple at verification time.

### 3. Signing / verification pipeline

**Artifact.** An [in-toto attestation chain](https://in-toto.io/) assembled as the build progresses. Each stage produces an attestation; the gateway verifies the entire chain, not just the final signature.

Canonical pipeline shape:

```
source → SBOM generation → compile → test → package → provenance → sign manifest → publish
         (CycloneDX)                                  (SLSA v1.0)   (cosign)
```

Each stage produces:

- An **in-toto Statement** with its own `predicateType`.
- A signed envelope attaching the statement to a specific subject digest.
- A Rekor transparency log entry (for keyless) or a key-attested signature (for key-based).

At the gateway, verification is a series of `cosign verify-attestation` calls plus an SLSA level check, SBOM freshness check, and manifest-digest check.

### 4. SBOM for the tool server image

**Artifact.** A [CycloneDX 1.5](https://cyclonedx.org/docs/1.5/) or [SPDX 2.3](https://spdx.dev/) Software Bill of Materials, generated from the build, listing every dependency with name, version, and digest.

Representative CycloneDX shape:

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.5",
  "serialNumber": "urn:uuid:4f7a...",
  "version": 1,
  "metadata": {
    "timestamp": "2026-11-14T12:00:00Z",
    "component": {
      "type": "application",
      "name": "billing-mcp-stripe",
      "version": "2.4.1"
    },
    "tools": [{"name": "syft", "version": "1.17.0"}]
  },
  "components": [
    {"type": "library", "name": "github.com/modelcontextprotocol/go-sdk", "version": "v0.5.1", "purl": "pkg:golang/github.com/modelcontextprotocol/go-sdk@v0.5.1"},
    {"type": "library", "name": "golang.org/x/crypto", "version": "v0.26.0", "purl": "pkg:golang/golang.org/x/crypto@v0.26.0"},
    { "...": "..." }
  ]
}
```

**Freshness discipline.** The SBOM goes stale the moment a new CVE is published against any component. The registry stores a `last_scanned_at` and re-scans the SBOM against the [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) and the NVD on a schedule:

| Server tier | SBOM scan cadence |
|---|---|
| Tier 1 | Daily |
| Tier 2 | Every 3 days |
| Tier 3 | Weekly |
| Tier 4 | Monthly |

A newly-published critical CVE on a tier 1 server flips the server's `vulnerability_posture` to `critical-exposure`, which triggers the reclamation workflow in [chapter 4](04-tool-scope-approval-and-consent-receipts.md) at scope level and may auto-disable the server for tier-1 scopes.

### 5. Change-detection on manifest updates

**Artifact.** A scheduled job that fetches `tools/list` from the live endpoint, canonicalises the JSON, hashes it, and diffs it against the registry's last-approved digest.

```
hourly (tier 1/2), daily (tier 3/4):
  observed = canonicalise(fetch(server.endpoint, "tools/list"))
  observed_digest = sha256(observed)
  if observed_digest != registry.manifest_digest:
      disable_server(reason="manifest_divergence")
      open_delta_ticket(classify_delta(registry.manifest, observed))
      emit_caep_event(...)
```

Canonicalisation matters. Two JSON documents that differ only in key order should produce the same digest. Use [JSON Canonicalization Scheme (RFC 8785)](https://www.rfc-editor.org/rfc/rfc8785) or an equivalent consistent serialiser.

## Governance questions about third-party MCP servers

Most enterprises will not build every MCP server in-house. A vendor server adds all five of the above as third-party assertions, which the enterprise can't produce itself. The registry's posture on a third-party server starts from:

- **Signed binary + manifest.** If the vendor does not sign, the enterprise refuses or re-signs on ingress (see below).
- **SBOM availability.** If the vendor does not publish, the enterprise generates one from the container image (`syft`, `cdxgen`, `trivy`) at ingress and treats it as self-generated evidence.
- **Security contact + contractual notification.** The procurement contract MUST include CVE and manifest-change notification clauses with a named SLA.
- **Independent assurance.** SOC 2, ISO 27001, FedRAMP — whatever applies — must be in scope for the MCP server specifically. A vendor's main-product SOC 2 is not automatically the MCP server's SOC 2.

**Re-signing on ingress** is a common pattern worth naming. When a vendor ships an unsigned binary / manifest, the enterprise pulls it through a controlled ingress pipeline that (i) verifies the artifact comes from the expected vendor channel over TLS with pinning, (ii) generates an SBOM, (iii) re-signs with the enterprise's own key / OIDC identity, (iv) publishes to the internal registry. The vendor's assurance is now a controlled input; the gateway verifies against the enterprise's signature. This does not create provenance out of nothing — the enterprise is attesting that *this specific blob was ingested at this time from this vendor channel*, not that the vendor built it cleanly — and the registry entry must be explicit about which it is.

## The gateway's verification pipeline

On startup and on every scheduled refresh the gateway runs:

```bash
# verify.sh — platform-engineer-operated; this role writes the contract this script implements
set -euo pipefail

SERVER_ID="$1"
ENTRY=$(registry-get "$SERVER_ID")

# 1. Signature of the tool manifest
cosign verify-blob \
  --certificate-identity "$(jq -r '.tool_manifest_ref.signer' <<<"$ENTRY")" \
  --certificate-oidc-issuer "$(jq -r '.tool_manifest_ref.signer_issuer' <<<"$ENTRY")" \
  --bundle "$(jq -r '.tool_manifest_ref.signature_bundle' <<<"$ENTRY")" \
  "$(jq -r '.tool_manifest_ref.url' <<<"$ENTRY")"

# 2. SLSA provenance attestation
cosign verify-attestation \
  --type slsaprovenance1 \
  --certificate-identity "$(jq -r '.provenance.signer' <<<"$ENTRY")" \
  --certificate-oidc-issuer "$(jq -r '.provenance.signer_issuer' <<<"$ENTRY")" \
  "$(jq -r '.binary_ref.url' <<<"$ENTRY")"

# 3. SBOM freshness
SCAN_AT=$(jq -r '.sbom_ref.last_scanned_at' <<<"$ENTRY")
if sbom-is-stale "$SCAN_AT" "$(jq -r '.risk_tier' <<<"$ENTRY")"; then
  echo "sbom stale" >&2
  exit 2
fi

# 4. Manifest digest vs live tools/list
live=$(fetch-mcp-tools-list "$(jq -r '.endpoint' <<<"$ENTRY")" | rfc8785-canonicalise)
live_digest=$(sha256sum <<<"$live" | awk '{print $1}')
registered_digest=$(jq -r '.tool_manifest_ref.digest' <<<"$ENTRY" | awk -F: '{print $2}')
if [[ "$live_digest" != "$registered_digest" ]]; then
  echo "manifest divergence: live=$live_digest registered=$registered_digest" >&2
  exit 3
fi

echo "verified"
```

Any non-zero exit disables the server for all subsequent gateway traffic until the registry entry is re-approved.

## Composition with the lifecycle plane

[`mod-305`](../mod-305-agent-lifecycle-governance) owns the agent (and tool) lifecycle more broadly. The supply-chain artifacts from this chapter are the evidence the lifecycle plane consults at three gates:

1. **Registration** — all five artifacts must verify before the server joins the registry.
2. **Routine renewal** — approvals expire; renewal consults the current artifact state and refuses if provenance has regressed (e.g., the server now ships from an unsigned build).
3. **Decommission** — tokens whose `aud` is the decommissioned server are revoked by CAEP SET; the registry entry is marked `retired` with a pointer to the final signed-artifact bundle for audit history.

## Anti-patterns

- **Unsigned MCP servers.** No signature means no durable link between "this binary" and "this manifest" — any attacker who can swap the binary can rewrite behaviour without the registry noticing.
- **"We'll check the SBOM quarterly."** Critical CVEs are announced on a weekly-to-daily cadence. Quarterly scanning is cosmetic.
- **Trust-on-first-use on the manifest.** The first live `tools/list` is not authoritative. Only the registry-pinned, signed manifest is authoritative.
- **"Vendor trusts us on their main product so we trust their MCP server by extension."** Each product surface requires its own assurance.
- **"The container runs fine, we don't need provenance."** Provenance is not about whether the thing works; it's about whether an attacker could have substituted the thing you think is running.
- **"We canonicalise JSON by sorting keys in Python."** If dev and prod use different canonicalisers, two systems will have different digests for the same input. Pin to a specific standard (RFC 8785) across the pipeline.
- **"Keyless signing is too complicated."** Keyless + Rekor is operationally simpler than key-based because rotation is automatic; the perceived complexity is just the first-time setup.

## What this chapter does NOT cover

- *The gateway's per-call invariants* — [chapter 5](05-mcp-tool-call-authorization-contract.md).
- *What goes in the approved manifest in the first place* — [chapter 3](03-enterprise-mcp-server-registry.md).
- *How manifest divergence triggers the approval workflow* — [chapter 4](04-tool-scope-approval-and-consent-receipts.md).
- *How supply-chain failures fit the incident response playbook* — [mod-309](../mod-309-agent-incident-response).
- *How vendor-supplied artifacts fit the build-vs-buy decision* — [chapter 9](09-tool-registry-vendor-landscape-and-build-vs-buy.md).
- *How supply-chain controls map to EU AI Act Article 15 (robustness) and OMB M-25-22 (federal vendor attestation)* — [mod-311](../mod-311-regulatory-mapping-for-agents).

## Summary

- An MCP server is a privileged piece of your agent plane's trust boundary; its supply-chain discipline is non-optional, per the agentic-specific threats called out in [chapter 10](10-owasp-agentic-threats-as-mcp-governance-oracle.md).
- Five artifacts — SLSA v1.0 provenance, signed tool manifest (Sigstore/cosign), in-toto attestation chain, CycloneDX/SPDX SBOM, manifest change-detection — are tracked per registry entry.
- Tier drives floors: SLSA Build Level 3 minimum for tier 1/2; daily SBOM scans against CISA KEV for tier 1; hourly manifest-digest diffing for tier 1/2.
- Third-party MCP servers are handled through a controlled ingress pipeline with re-signing by the enterprise on top of vendor assurance.
- The gateway verifies all five artifacts on startup and on every scheduled refresh; failure disables the server for all calls.
- Composition with [mod-305](../mod-305-agent-lifecycle-governance) lifecycle: artifacts are evidence at registration, renewal, and decommission; composition with [chapter 4](04-tool-scope-approval-and-consent-receipts.md): a CVE finding on a critical dependency triggers scope reclamation.

Companion exercise: [exercise 04](exercises/exercise-04-mcp-tool-supply-chain-governance-per-sp-800-204d.md) asks the student to produce all five artifacts and the verify.sh harness for one MCP server image.

Continue to [chapter 7](07-agent2agent-interaction-governance.md), where the governance surface extends from tools to other agents.
