# Implementation plan: project requirements specification

## Outcome and boundaries

Create a concise, versioned Markdown requirements specification at
`docs/project/requirements.md`. The document will describe the stakeholder
needs and observable requirements for the future water polo tournament
manager, with sources, priorities, stable requirement identifiers, acceptance
criteria or verification methods, and a separate unresolved-decisions register.

This Plan does not implement the application, establish production security,
select infrastructure or hosting, or approve any capability as implemented.
Competition rules remain configurable requirements; the document must not
present a British league's or a governing body's rules as universal. Fees and
payments are explicitly out of scope.

The research-supported deliverable is technically feasible as documentation:
the repository contains no application source or tests, and a Markdown
specification can be traced to the inspected Research and external evidence
without introducing runtime assumptions.

### Architecture and ADR coverage

The existing Accepted ADR coverage applies:

- [ADR 001](../../adr/001-desktop-application-approach.md), **Desktop host and
  UI approach**, is the Accepted desktop-host decision: .NET MAUI Blazor
  Hybrid, Windows primary, with tablet targets possible.
- [ADR 002](../../adr/002-administration-and-public-view.md), **Organiser and
  public access boundary**, is the Accepted organiser/public access boundary:
  organiser-facing administration and a separate read-only public view. It
  does not decide personal-data handling or publication implementation.

A directly associated [Proposed ADR 003](../../adr/003-player-data-and-public-statistics.md),
**Player data and public statistics boundary**, will record the selected
private/representative access, public team results and limited public player
statistics, retention, shared-team-account and network-transfer boundaries.
It is Proposed content until a qualifying Implement request signs off that
exact record and the Implement coordinator separately records Accepted status
and conditions successfully. The Plan's requirements document may describe
the selected direction without implying that the ADR or implementation is
approved.

The following application choices remain unresolved and belong in the
specification's decisions register, not in this Plan or the requirements
document as settled requirements:

- exact public/privacy configurability and applicable privacy controls;
- storage, publication, synchronisation and offline conflict mechanisms;
- team-account identity and invitation implementation;
- fallback tie-break sequence and tied-placement final handling;
- actual competition, eligibility and match-sheet fields;
- measurable capacity, performance, accessibility, backup and recovery targets;
- backup location and operating responsibility;
- public publication delay and exact offline-update behaviour.

These are delivery boundaries for future implementation planning. They do not
prevent drafting testable requirements that preserve each selected direction
and identify unresolved parameters.

### Local Git checkpoint strategy: S1

After a qualifying Implement transition and successful validation of each
eligible Work Item, the Implement coordinator may assign RPIR Script Runner
one bounded local staging and append-only commit of the attributable
`docs/project/requirements.md` content on the current worktree and branch
`alexanderfewtrell-vigilant-journey`, after rechecking repository, worktree,
branch, candidate content, index, local policy and effective permission.

Exclude pre-existing or unrelated changes, lifecycle records, ADR history,
secrets, ignored files and any user changes not explicitly included. The
requirements document is the normal candidate. Planning, implementation and
this Plan are separate checkpoint effects: publication of this Plan does not
authorize its own or earlier Research checkpoints. No push, reset, amend,
history rewrite or external publication is authorized. A changed branch,
unexpected staged content, policy restriction, denial or uncertain effect
stops the affected checkpoint. A checkpoint is not validation, completion or
acceptance.

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [x] Work Item 1 | Create the versioned specification structure and traceability model in `docs/project/requirements.md`. | [Research brief](001-research-brief.md), **Recommended document content**; the document has purpose, scope, stakeholders, assumptions, exclusions, stable IDs, source/rationale, priority and verification fields. |
| [x] Work Item 2 | Record stakeholder needs and testable functional, competition-rule, security, privacy and non-functional requirements. | [Research brief](001-research-brief.md), **Understanding and recommendation** and **Recommended document content**; each selected direction is qualified and each requirement is atomic and verifiable. |
| [x] Work Item 3 | Complete unresolved-decision, source and verification reconciliation. | [Research brief](001-research-brief.md), **External evidence**, **ADR inputs and remaining gaps** and **Remaining gaps**; unresolved items are explicit, sourced examples are clearly non-universal, and the verification statements distinguish current requirements from future decisions. |

## Detailed work items

### Work Item 1: Establish specification structure

- [x] **Task 1.1: Define document status and scope**
  1. [x] **Step 1.1.1:** Create `docs/project/requirements.md` with a version
     identifier and a clear statement that it defines planned requirements,
     not implemented behaviour.
  2. [x] **Step 1.1.2:** Add purpose, stakeholders, objectives, context,
     assumptions, exclusions, terminology and scope boundaries.
- [x] **Task 1.2: Define traceability**
  1. [x] **Step 1.2.1:** Define stable requirement IDs, source/rationale
     references, priorities and verification or acceptance fields.
  2. [x] **Step 1.2.2:** Separate selected requirements, recommendations and
     unresolved decisions so the document does not imply implementation approval.

**Dependencies:** No application source or external service is required.

**Acceptance:** The specification is concise and versioned; it identifies the
future application and British club-tournament context; fees/payments and
implementation claims are excluded; and every requirement can carry a stable
ID, source or rationale, priority and observable verification method.

**Exit gate:** Work Item 1 passes the complete structure review below, including
the absence of unqualified implemented behaviour claims.

**Validation:** Inspect the rendered and raw Markdown structure, requirement
ID conventions, terminology and scope statements. Compare the document against
the cited Research sections and the acceptance criteria. Expected result:
there are no missing scope headings, duplicate or ambiguous IDs, or claims that
existing behaviour implements the requirements.

**Commit plan:** Apply S1 after Work Item 1 validation, before unrelated work,
as a coherent documentation-only requirements-scope checkpoint.

### Work Item 2: Draft testable requirements

- [x] **Task 2.1: Record functional tournament workflow**
  1. [x] **Step 2.1.1:** Specify organiser, team, match, tournament, roster,
     fixture, result and reporting requirements, including corrections and
     historical preservation.
  2. [x] **Step 2.1.2:** Specify groups, divisions, placement finals,
     configurable standings, shootout handling and configurable advancement.
- [x] **Task 2.2: Record access, privacy and quality requirements**
  1. [x] **Step 2.2.1:** Qualify the private player-data boundary and public
     team/player result boundary, including retention, team scope, audit and
     network-transfer expectations.
  2. [x] **Step 2.2.2:** Add offline operation, recovery, backup, availability,
     accessibility, capacity and export requirements only with observable targets
     or explicit target-validation placeholders.
  3. [x] **Step 2.2.3:** Include PDF and printable reports and exclude CSV export.

**Dependencies:** Work Item 1 establishes the traceability model.

**Acceptance:** The document covers organiser and team workflows, tournament
and match lifecycle, rosters, fixtures, match-sheet entry, confirmed results,
standings and finals, public reporting, privacy and retention, offline work,
backup/recovery and exports. Ordinary confirmation, no-show/awarded results,
roster changes and deleted-player corrections are represented as selected
requirements or explicitly unresolved. Competition rules are configurable,
and no single British or international rule set is presented as universal.

**Exit gate:** Every acceptance point is represented by at least one atomic,
traceable requirement or an explicit unresolved decision, and all relevant
requirements have an observable verification method or acceptance criterion.

**Validation:** Perform a requirement-by-requirement review against
**Understanding and recommendation** and **Recommended document content**.
Check that privacy statements match the later selected public boundary, that
three-exclusion and ordinary-result validation rules are qualified, and that
sources are cited as evidence rather than implementation decisions. Inspect
raw Markdown for atomic identifiers and no duplicated or contradictory rules.

**Commit plan:** Apply S1 after Work Item 2 validation, before unrelated work,
as a coherent requirements-content checkpoint.

### Work Item 3: Reconcile decisions and verification

- [x] **Task 3.1: Complete the unresolved decisions register**
  1. [x] **Step 3.1.1:** Record the remaining tie-break, scheduling, storage,
     sync, team-account, privacy, accessibility, capacity, publication-delay,
     backup and recovery decisions with affected requirements and resolution routes.
  2. [x] **Step 3.1.2:** Keep the selected desktop and organiser/public
     boundaries visible, but distinguish them from implementation approval.
- [x] **Task 3.2: Reconcile sources and final verification**
  1. [x] **Step 3.2.1:** Cite relevant repository, standards and competition
     evidence; preserve source limitations and dates.
  2. [x] **Step 3.2.2:** Review the complete document for contradictions,
     unverified rules, invented measurable targets and missing verification.

**Dependencies:** Work Items 1 and 2 establish the document structure and
requirements. A bounded external-rule check may remain for actual competition
conditions and a readable authoritative rule source.

**Acceptance:** The document identifies unresolved decisions rather than
inventing answers; distinguishes the BWPL and other examples from universal
rules; includes source limitations; and provides a lightweight verification
matrix or equivalent requirement-level verification table.

**Exit gate:** The final document passes a complete source/requirements review,
all selected directions and unresolved decisions are reconciled, and no
unverified external rule is presented as mandatory.

**Validation:** Review the complete Markdown and traceability, including links
and stable IDs. Expected result: every requirement points to a source/rationale
or is marked an unresolved decision, every unresolved decision names its
affected requirements, external examples are qualified, and no selected
implementation choice is described as already delivered.

**Residual factual unknown:** The exact current British competition rules and
readable governing-body provisions remain external facts. The supported
mechanism is the requirements document's configurable-rule model. Current
evidence includes the cited BWPL example and the World Aquatics index, but it
does not establish universal or jurisdiction-specific rules. A bounded source
check should confirm the actual competition's rule source and edition, plus
applicable Scottish/Welsh or World Aquatics provisions when relevant. If no
authoritative source is supplied, record the rule family and its affected
requirements as unresolved; independent work on document structure,
traceability and other requirements can continue. A fact that changes the
scope or contradicts a selected requirement escalates to the engineer rather
than being invented in the specification.

**Commit plan:** Apply S1 after Work Item 3 validation, before unrelated work,
as the final coherent requirements-specification checkpoint.

## Execution guidance and validation

- **Checkpoint accounting:** Implement must compare planned versus actual
  disposition at every expected boundary and report a verified checkpoint or a
  specific runtime disposition. Checkpoints do not gate document persistence,
  validation or Review acceptance.
- **Evidence and assumptions:** Base the document on the inspected [Research
  brief](001-research-brief.md), existing ADRs and cited repository/evidence
  sources. Do not convert recommendations or examples into selected decisions.
- **Execution alignment scans:** The implementation scope is
  `docs/project/requirements.md`, with linked local Research and ADR sources.
  Historical lifecycle folders and existing application/ADR decisions are
  exclusions unless a contradiction is relevant to the requirements.
- **Useful checks:** Use Markdown and diff inspection, requirement-ID tracing,
  source-link checks and a manual acceptance review. No application build,
  test suite or privacy-compliance runtime check is available or implied.
- **Safety and recovery:** Preserve existing repository files and concurrent
  user edits. Create only the specified requirements document and its ordinary
  parent directory through Implement/Runner under effective permissions. Do not
  treat a directory or save failure as a fallback to another destination.
- **Questions and handoff:** Material facts or changed commitments discovered
  during implementation should be recorded as unresolved decisions unless they
  are routine correction; a genuinely new requirement or public-behaviour,
  security or compatibility commitment requires engineer direction and a
  material-scope Plan amendment if needed.

## Identity and lineage

- **Receiving entry and exact subject:** RPIR Plan; the engineer deliberately
  invoked `/ukho-copilot-toolkit:rpir-plan` to create a plan for a project
  requirements document.
- **Subject and Plan version:** Project requirements specification, working
  Plan version 1.
- **Direct predecessor:** [001-research-brief.md](001-research-brief.md),
  inspected physical working Research brief at
  `docs/copilot/003-project-requirements/001-research-brief.md`.
- **Provenance:** The user supplied the attached Research snapshot in the
  Copilot workspace; the canonical predecessor is the independently inspected
  contained physical record in the worktree.
- **Physical output:** Saved in the verified `003-project-requirements`
  lifecycle topic and read back after creation.
- **Authority:** Only a deliberate engineer-sent Implement request with this
  inspected physical Plan version authorizes the bounded documentation pass.
  It does not itself implement application functionality or approve unresolved
  application decisions.
