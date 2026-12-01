# exercise-06: EO 14110 and OMB memos for public-sector agents

> Companion to [chapter 8 — EO 14110, OMB M-24-10, and OMB M-25-22](../08-eo-14110-and-omb-memos-for-public-sector.md).

**Estimated effort:** 1 hour

## Objective

Author **regulatory crosswalk rows** against the current US-federal public-sector AI governance stack ([OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf) and [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf)), with legacy rows against [OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf) and [EO 14110](https://www.federalregister.gov/documents/2023/11/01/2023-24283/safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence) for continuity.

The output is the US-federal slice of the crosswalk — authored from the perspective of an AI-system vendor whose product is on a federal-agency acquisition path, so the rows have to speak both to the agency's use obligations (M-25-21) and the vendor-side attestation flow-down (M-25-22).

## Scenario

Switch scenarios for this exercise. The product line: **Benefits Assist**, an agent-platform product your organisation sells to US federal agencies for internal use in processing benefits applications (not a direct public-facing consumer tool; used by federal case workers). Your organisation is the **vendor**; the **agency** is the deployer and the party directly subject to M-25-21. M-25-22 attaches to your organisation through the agency's acquisition.

State of the control plane:

- The vendor-attestation pack per [mod-310 ch 7](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md) is complete; sections 1–6 scored and signed.
- The lifecycle registry's `use_case` schema has an `omb_designation` field (rights-impacting / safety-impacting / neither) populated by the agency's CAIO.
- The AI use-case inventory export to OMB is automated.
- The halt capability is wired to SSF / CAEP but has not been exercised in a live federal context.
- No waivers are currently active.
- Legacy artefacts exist against M-24-10 and EO 14110 from a 2024 pilot.

## Prerequisites

- [Chapter 8 — EO 14110, OMB M-24-10, and OMB M-25-22](../08-eo-14110-and-omb-memos-for-public-sector.md).
- [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf).
- [OMB M-25-22](https://www.whitehouse.gov/wp-content/uploads/2025/04/M-25-22-Driving-Efficient-Acquisitions-of-Artificial-Intelligence-in-Government.pdf).
- [mod-310 ch 7 — vendor attestation templates](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).
- [Executive Order 14179](https://www.federalregister.gov/documents/2025/01/23/2025-01905/removing-barriers-to-american-leadership-in-artificial-intelligence) (the superseding EO; verify 2026-12 status).

## Deliverables

Place under `project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/exercise-06-federal-omb/`:

1. **`rows/`** — crosswalk rows:
   - **M-25-21:** at minimum five rows — AI use-case inventory, rights-impacting / safety-impacting designation, minimum practices, halt / waiver, CAIO sign-off.
   - **M-25-22:** at minimum three rows — vendor attestation consumed, contract-clause coverage, FAR-clause tracking.
   - **Legacy M-24-10 / EO 14110:** at minimum two rows, tagged `instrument_status: superseded` with `successor_row_id` set.
   - **EO 14179 / current executive posture:** at least one row acknowledging the superseding EO and any specific provisions preserved from EO 14110 if applicable.
2. **`contract-annex-template.md`** — the AI-contract annex that would ride on a federal contract for Benefits Assist. Composes section headings from M-25-22 with the attestation-pack format from [mod-310 ch 7](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).
3. **`halt-drill-plan.md`** — a tabletop plan for exercising the CAIO halt authority against Benefits Assist: synthetic failure, CAIO notification, halt invocation, SSF / CAEP propagation, agency-side verification.
4. **`crosswalk-record.yaml`** — composed record wrapping the rows above.
5. **`verify/validate.py`** — extends exercise-01's validator with federal-specific checks: every M-25-21 row's `omb_designation` is set; every M-25-22 row has a vendor-attestation reference; every legacy row has a `successor_row_id`.

## Steps

1. **Read M-25-21 and M-25-22 in current form.** Note where the memos reference NIST AI RMF, FedRAMP, SSDF, and the existing federal software-supply-chain attestation. Flag any claim you cannot verify at the refresh date with `<!-- needs-research -->`.
2. **Author the M-25-21 rows.** The inventory row, the rights-impacting / safety-impacting designation row, the minimum-practices row (shares evidence with EU AI Act Article 9 and NIST MANAGE 1.3), the halt / waiver row, the CAIO sign-off row.
3. **Author the M-25-22 rows.** The vendor-attestation-consumed row (shares with NIST MANAGE 3.1), the contract-clause row, the FAR-clause-tracking row with `<!-- needs-research -->` where the FAR clauses are not yet promulgated.
4. **Author the legacy rows.** The M-24-10 inventory row with `instrument_status: superseded` and the `successor_row_id` pointing to the M-25-21 inventory row. The EO 14110 row acknowledging the 2024 pilot artefacts, with the successor referencing EO 14179.
5. **Produce the contract annex template.** The annex is the operational artefact the capstone's procurement team hands to the agency; it must be concrete enough for the agency's contracting officer to accept.
6. **Produce the halt-drill plan.** The drill is the proof the halt capability is operational; it must be exercisable without a real incident.
7. **Compose cross-references.** M-25-21 minimum-practices row shares with EU AI Act Article 9 / NIST MANAGE / Colorado risk-management programme rows from the other exercises. M-25-22 attestation row shares with NIST MANAGE 3.1.
8. **Validate and sign.**
9. **Self-review.** Confirm that a federal procurement reviewer would accept the contract annex without further clarification. Confirm the legacy rows clearly point to successors.

## Acceptance criteria

- Record validates.
- At least 11 rows total across M-25-21, M-25-22, legacy memos, and current-EO acknowledgement.
- Every legacy row has `instrument_status: superseded` and `successor_row_id`.
- Contract annex includes all six attestation sections from [mod-310 ch 7](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md).
- Halt-drill plan includes a measurement — a receipt of the halt propagation latency.
- The FAR-clause-tracking row carries `<!-- needs-research -->` where appropriate and a refresh trigger.
- Shared-evidence references compose with the NIST MANAGE rows from exercise-03.

## Stretch goals

- **State-public-sector analogue.** Several US states have issued their own public-sector AI executive orders; pick one (e.g., California, New York) and author an analogue row-set. Argue how the schema generalises from the federal stack.
- **FedRAMP + M-25-22 composition.** For an organisation that is already FedRAMP High-authorised, document which M-25-22 obligations are already satisfied by the FedRAMP SSP and which are AI-specific overlays.
- **CAIO-handoff playbook.** The agency's CAIO is the counterpart to this role; produce a playbook for the handoff from vendor-side governance to agency-side governance, including the inventory-field alignment, the designation recommendation, and the halt-authority map.
- **Non-federal customer adoption.** M-25-22 is written for federal procurement; it is often adopted by state governments, foreign governments, and regulated-industry customers. Document how the attestation pack generalises to a non-federal audience without losing the federal-specific sections.

## How this fits the capstone

The federal slice of [project-303](../../../projects/project-303-end-to-end-agent-governance-package-for-one-regulated-use-case/) depends on the vendor-attestation pack from [mod-310 ch 7](../../mod-310-vendor-landscape-and-build-vs-buy/07-vendor-attestation-templates-m-25-22.md). This exercise produces the crosswalk rows that evidence the agency's consumption of that pack. The contract annex becomes the operational artefact the capstone's imagined federal customer signs; the halt-drill plan becomes the capstone's quarterly operational cadence.
