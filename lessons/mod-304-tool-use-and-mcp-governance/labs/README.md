# Labs for mod-304-tool-use-and-mcp-governance (Tool-Use and Model Context Protocol (MCP) Governance)

Guided, hands-on sessions that build reflexive familiarity with the artifacts the module's exercises then compose into design deliverables. Each lab is 60–75 minutes, offline, and produces a named directory you can reuse as a reference.

- [Lab 01 — The MCP Authorization handshake on the wire](lab-01-mcp-authorization-handshake-on-the-wire.md) — walk the chapter-2 trace one HTTP interaction at a time, map each step to a governance decision point (D1–D10), and run the chapter-5 Invariant 1 (audience narrowing) check against three fixture tokens.
- [Lab 02 — Signed tool manifest and manifest-drift detection](lab-02-signed-tool-manifest-and-drift-detection.md) — canonicalise a `tools/list` JSON, sign with cosign, pin the digest in a registry entry, and watch the chapter-5 Invariant 4 refresh script emit `manifest_divergence` and `manifest_signature_invalid` findings on drift and tamper.
- [Lab 03 — Author a consent receipt, an OOB acknowledgement, and the idle-scope reclamation query](lab-03-consent-receipt-and-idle-scope-reclamation.md) — produce a Kantara-shape consent receipt with `extensions.mcp_scope`, a signed OOB ack JWT bound to a registry-entry digest, and the chapter-4 reclamation SQL against a synthetic `tool_call_events` table.
