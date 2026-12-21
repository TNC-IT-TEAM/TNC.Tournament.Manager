# Implementation plan: project requirements feedback

## Outcome and boundaries

- **Outcome and acceptance:** Revise `docs/project/requirements.md` so the
  specification contains no implementation technology or external-reference
  detail, expresses operational needs in non-functional requirements, and
  clearly distinguishes fixed water-polo game rules from organiser-configurable
  tournament structure, tie-breakers and winner determination. The document
  shall describe tournament-specific squads, match-specific team selection by
  an authorised team representative, and independent squad copying. Stable
  requirement IDs, source/rationale, priority and observable verification shall
  remain intact, and unresolved competition, registration, copy-field and
  eligibility details shall remain explicit.
- **Change boundary:** The only projected delivery file is
  `docs/project/requirements.md`. This Plan may not implement application
  functionality, change existing ADRs or claim that selected application
  technology is implemented. Historical lifecycle records, external rule
  examples and existing accepted ADRs are evidence only and must not be
  rewritten as universal requirements.
- **Approach:** Apply the inspected [Research brief](001-research-brief.md)
  to the current requirements draft. Preserve the existing document conventions
  and requirement traceability, remove technical/ADR/reference detail from the
  requirements text, and add or revise requirements only within the confirmed
  scope. Material facts not established by the supplied evidence remain in the
  unresolved-decisions register rather than being invented.
- **Architecture and ADR coverage:** No new architecture, public contract or
  security boundary is introduced. Existing [ADR 001](../../adr/001-desktop-application-approach.md),
  [ADR 002](../../adr/002-administration-and-public-view.md) and
  [ADR 003](../../adr/003-player-data-and-public-statistics.md) are outside
  this document revision and may not be changed or converted into requirements
  document references. ADR 001 is the Accepted desktop host direction; ADR 002
  is the Accepted organiser/public access boundary; ADR 003 is the Accepted
  private/public player-data boundary. Routine document edits need no new or
  superseding ADR.
- **Local Git checkpoint strategy:** S1 is a bounded local staging and
  append-only commit of the attributable
  `docs/project/requirements.md` file after qualifying Implement approval and
  successful Work Item validation. Repository and worktree: this worktree and
  current worktree branch `alexanderfewtrell-supreme-tribble`, rechecking branch
  and repository immediately before any checkpoint. Exclude all unrelated,
  pre-existing or concurrently changed files, lifecycle records, ADR history,
  ignored files and secrets. RPIR Script Runner owns the Git mutation. No push,
  reset, amend, history rewrite or external publication is authorised. A branch
  change, unexpected staged content, index drift, policy restriction, denial or
  uncertain repository state stops the affected checkpoint. This Plan publication
  does not authorise its own checkpoint or earlier Research effects.

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [x] Work Item 1 | Revise `docs/project/requirements.md` for a non-technical, operational specification with fixed rules, configurable tournament settings and tournament-specific squad/match-team behaviour. | [Research brief](001-research-brief.md), **Answer and scope**, **Intent and discovery**, **ADR inputs and remaining gaps** and **Recommendation and validation**; the revised document has no technical detail or references, no universal game-rule claim, clear tournament squad/match-team semantics, independent copy behaviour and explicit unresolved decisions. |

## Detailed work items

### Work Item 1: Reconcile the requirements specification

- [x] **Task 1.1: Remove implementation detail and references**
  1. [x] **Step 1.1.1:** Remove technical implementation assumptions and
     architecture references, including application framework, host, storage,
     identity, public-view implementation and external source links.
  2. [x] **Step 1.1.2:** Move operational and quality expectations into
     non-functional requirements; keep measurable targets and implementation
     mechanisms only as explicit unresolved decisions.
- [x] **Task 1.2: Clarify rules and tournament configuration**
  1. [x] **Step 1.2.1:** State that water-polo game rules are fixed by the
     applicable competition authority and are not organiser-configurable.
  2. [x] **Step 1.2.2:** Retain organiser configuration for tournament
     structure, divisions/groups, meetings, points, ranking, tie-break
     sequences and winner determination, and remove any statement that an
     illustrative governing-body rule is universal.
- [x] **Task 1.3: Define squads and match-team selection**
  1. [x] **Step 1.3.1:** Distinguish a tournament squad from the team selected
     for an individual match and require match-specific selection by an
     authorised team representative.
  2. [x] **Step 1.3.2:** State that each tournament squad has no product-imposed
     size limit and that copying creates an independent destination copy that
     does not receive later source changes.
  3. [x] **Step 1.3.3:** Preserve earlier match sheets and results when a
     squad later changes, and keep registration relationship, copied fields and
     competition eligibility explicit as unresolved decisions.
- [x] **Task 1.4: Complete traceability and reconciliation**
  1. [x] **Step 1.4.1:** Assign or revise stable requirement IDs, atomic
     source/rationale, priority and observable verification entries.
  2. [x] **Step 1.4.2:** Remove contradictory or duplicated rules and update
     the unresolved-decision register, verification matrix and source/limitations
     section so they do not contain technical references or unsupported facts.

**Dependencies:** The supplied Research brief and current
`docs/project/requirements.md` establish the selected scope. No application
source, build or external service is required.

**Acceptance:** The requirements document contains no application framework,
hosting, storage, identity, public-view implementation or external reference
detail; operational outcomes are placed in non-functional requirements where
appropriate. It clearly separates fixed game rules from configurable tournament
settings, describes tournament-specific squads and match-level selection, and
states that squad copies are independent. It retains stable IDs and
requirement-level verification, and every unresolved registration, copy-field,
competition-rule or eligibility fact is explicit rather than inferred.

**Exit gate:** A raw and Markdown review confirms all acceptance criteria:
no technical details or reference links remain, no organiser-configurable game
rule contradicts the fixed-rule direction, no new universal rule is asserted,
and every changed requirement has traceability or an unresolved-decision entry.

**Validation:** Perform a manual requirement-by-requirement review of the raw
Markdown and links. Check for duplicate or ambiguous IDs, references to
implementation technology or existing ADRs, externally sourced rules presented
as universal, missing fixed/configurable distinctions and missing
squad/copy/match-selection verification. Expected result: all findings are
resolved or retained only as explicit unresolved decisions.

**Commit plan:** After successful Work Item 1 validation, apply S1 as one
coherent documentation-only requirements checkpoint containing only
`docs/project/requirements.md`. If the worktree, index or candidate drift,
validation fails or effective Git permission is unavailable, use the verified
runtime disposition and do not proceed with the checkpoint.

**Residual factual unknown:** The supported mechanism is a configurable
tournament rule profile that records the applicable competition source and
edition; the current evidence does not establish the authoritative water-polo
rule source or edition. A bounded check may confirm the target competition's
competition authority and readable rule provisions. If supplied, it may refine
competition-specific eligibility and match-sheet fields without changing fixed
game-law or tournament-configurable scope. Independent work on document
structure, non-technical requirements and confirmed squad/copy behaviour can
continue.

The exact relationship of squad membership to tournament registration, the
fields included in an independent squad copy and match-selection eligibility
also remain requirements details. A bounded requirement review should confirm
each fact from engineer direction or an authoritative source. Until confirmed,
retain affected requirements in the unresolved-decision register; do not infer
technical mechanisms or impose a squad-size limit.

## Execution guidance and validation

- **Checkpoint accounting:** Implement shall compare planned versus actual
  disposition before unrelated work and record a verified S1 checkpoint or a
  specific supported runtime disposition.
- **Evidence and assumptions:** Base the revision on the inspected
  [Research brief](001-research-brief.md) and the current
  [requirements specification](../../project/requirements.md). Distinguish
  confirmed engineer direction from unresolved facts and historical examples.
- **Execution alignment scans:** The scope is
  `docs/project/requirements.md` with this Plan and Research as direct local
  lifecycle evidence. Do not inspect or rewrite application source or historical
  lifecycle folders unless a contradiction is directly relevant to this
  requirements document.
- **Useful checks:** Raw and rendered Markdown review, stable-ID and link
  inspection, requirement traceability and a manual acceptance review are
  available. A full application build or test suite is not applicable.
- **Safety and recovery:** Preserve existing file content outside the defined
  revision scope and concurrent user edits. Make attributable corrections from
  the actual preimage; do not delete or relocate lifecycle records or ADRs.
- **Questions and handoff:** New, genuine scope or material public-behaviour,
  security or compatibility commitments require engineer direction and a
  material-scope Plan amendment. Otherwise, ordinary document reconciliation
  remains within this Plan.

## Identity and lineage

- **Receiving entry and exact subject:** RPIR Plan; the engineer deliberately
  invoked `/ukho-copilot-toolkit:rpir-plan` for the attached project requirements
  feedback Research brief. This signs off the supplied Research snapshot for
  planning only.
- **Subject and Plan version:** Project requirements feedback, working Plan
  version 1.
- **Direct predecessor:** [001-research-brief.md](001-research-brief.md),
  inspected physical Research brief at
  `docs/copilot/004-project-requirements-feedback/001-research-brief.md`.
- **Provenance:** Supplied attachment
  `37b87216-7ab3-4893-b507-2e2e23e488de-001-research-brief.md` in the Copilot
  workspace, plus the independently inspected contained physical record.
- **Physical output:** Save in the verified
  `docs/copilot/004-project-requirements-feedback/` topic and read back after
  creation.
- **Authority:** Only a deliberate engineer-sent Implement request with this
  inspected physical Plan version authorises the bounded requirements-document
  pass. Publication of this Plan is not implementation authority or architectural
  agreement.
