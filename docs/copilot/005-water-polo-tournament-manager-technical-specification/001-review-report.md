# Review report: Water Polo Tournament Manager technical specification

## Independent conclusion

**Conditional / not accepted.** Fresh readback on 21 December 2026 confirms the canonical lifecycle chain as Research `001` -> implementation Plan `001` -> implementation report `001`, with consistent report numbering and direct same-topic links. The stale `002` report text has been corrected. The deliverable remains not acceptable as a clean Review because the specification omits P0 `NFR-002` and `UD-018` through `UD-020`, and the ER diagram imposes two cardinalities not established by the requirements.

## Comparison with the approved criteria

The [implementation Plan, working version 1](001-implementation-plan.md), based on the [Research brief](001-research-brief.md), authorizes a draft technical specification at `docs/project/technical-specification.md` and requires status labels, traceability, architecture views, required sequences, complementary views, qualified cost/operations analysis, and open-decision reconciliation.

The [technical specification](../../project/technical-specification.md) contains all 14 required level-2 headings, eight Mermaid blocks, eight matching textual fallbacks, and no broken inspected local Markdown links. It also keeps accepted, proposed and open statements distinct.

## Findings

### 1. High — P0 single-editor requirement is not represented

- **Location:** [technical specification, reconciliation and open decisions](../../project/technical-specification.md)
- **Evidence:** Requirements `NFR-002` says only one organiser may edit a given tournament at a time. The specification describes stale/overlapping edits under proposed reconciliation and open decisions, but it does not state mutual exclusion as the P0 constraint or provide a matching verification route.
- **Impact:** A future implementation could implement only stale-edit resolution and omit the required mutual-exclusion behavior.
- **Correction:** Add a clear accepted constraint or open-decision entry for the P0 mutual-exclusion rule, and map `NFR-002` to concurrency/mutual-exclusion verification.
- **Classification:** High; actionable; original-criteria correction.

### 2. High — UD-018 through UD-020 are absent from the open-decision register

- **Location:** [technical specification, open-decision register](../../project/technical-specification.md), especially its domain model and traceability sections
- **Evidence:** The requirements unresolved decisions UD-018 to UD-020 cover tournament-squad/registration relationship, copied squad fields and match-selection eligibility, affecting `FR-006`, `FR-009`, `FR-035`, `FR-037` and `FR-038`. They are not represented in the specification's open-decision register.
- **Impact:** Required P0 squad and match-team decisions lack an owner, evidence route and implementation effect.
- **Correction:** Add entries for UD-018, UD-019 and UD-020 with affected requirements and a future resolution/verification route.
- **Classification:** High; actionable; original-criteria correction.

### 3. Medium — Entity-relationship cardinalities imply unapproved constraints

- **Location:** [technical specification, entity relationship diagram](../../project/technical-specification.md), lines 150-162
- **Evidence:** `TEAM ||--|{ TOURNAMENT_SQUAD` and `TOURNAMENT_SQUAD ||--|{ TOURNAMENT_PLAYER` imply that a team must have at least one tournament squad and a squad must contain at least one player. The requirements do not establish those cardinalities and allow separately unbounded squad/copy behavior.
- **Impact:** The logical diagram may be mistaken for an approved data-model constraint.
- **Correction:** Label the relationships as illustrative candidates or change them to optional relationships until the tournament/squad and match-team decisions are approved.
- **Classification:** Medium; actionable; original-criteria correction.

## Validation

| State | Evidence and consequence |
| --- | --- |
| Performed | Fresh readback of the implementation report, Plan and Research brief; direct-lineage and local-link inspection; heading/fence/fallback count; requirement and status comparison; ER cardinality and open-decision comparison; stale-report-number search; Git status/diff inspection. |
| Failed | No executable test failure was observed. The Review identified an omitted P0 requirement, three omitted unresolved decisions and one ER-cardinality issue. |
| Unavailable | Live Mermaid rendering and syntax-engine validation, live Azure/configuration and pricing evidence, privacy/legal review, competition-rule verification, application build/tests and performance/recovery testing. |
| Not run | Deployment, application tests, external-rule verification and live accessibility testing are outside this documentation-only implementation scope. |

## Checkpoint evidence

The approved Plan defines S1 for attributable specification work. Git status showed the specification and its lifecycle directory as untracked, while no tracked diff existed. No eligible local checkpoint was observed. This is an unavailable checkpoint disposition, not a successful commit or a verified skip.

## Architecture and ADRs

ADR 001-003 were inspected. The specification correctly presents them as accepted boundaries and leaves synchronization, tenancy, identity, publication, database, retention, competition and quality choices proposed or open. No unsupported fresh ADR sign-off is claimed.

## Disposition

Acceptance is withheld. The smallest supported correction is to:

1. add the missing P0 and UD-018-UD-020 requirements treatment;
2. remove or qualify the unsupported ER cardinalities;
3. produce fresh implementation evidence and request a fresh independent Review.
