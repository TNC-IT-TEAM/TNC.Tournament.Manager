# Implementation plan: Water Polo Tournament Manager technical specification

## Outcome and boundaries

- **Outcome and acceptance:** Create a concise, versioned Markdown technical specification at `docs/project/technical-specification.md`. It shall define the system context, proposed Microsoft/Azure-oriented architecture, trust and data boundaries, interfaces, domain/data lifecycle, security and privacy position, quality and operating considerations, cost assumptions, and requirement traceability. It shall use Mermaid diagrams to improve understanding across multiple views, including sequence diagrams for offline reconciliation, team-submission approval, and result-confirmation/publication flows. It shall also include suitable complementary views such as context, component/data-flow, lifecycle state, and entity relationship diagrams where they clarify architecture or data without inventing selected implementation details. The document shall distinguish accepted constraints, provisional proposals and unresolved decisions, map technical content to requirement IDs, and contain no claim that Azure services, controls, targets or the application have been selected or implemented.
- **Change boundary:** The projected delivery file is `docs/project/technical-specification.md`. A diagram overflow file may be used only if inline diagrams are not sufficiently readable, in which case the overflow file shall be added within `docs/project/` and linked from the specification. The Plan does not implement application source, cloud resources, synchronization, identity, publication, privacy controls or tests. It does not rewrite requirements, accepted ADRs or competition rules.
- **Approach:** Use the inspected [Research brief](001-research-brief.md) and the [requirements specification](../../project/requirements.md) to produce a documentation baseline for future implementation planning. Present the accepted MAUI organiser client and separate public view as constraints, and describe a hybrid local SQLite, cloud API/data-store and sanitized public-projection pattern as a clearly labelled proposal. Retain online-first and local-only alternatives only where they materially explain the recommendation or open decision. Azure products shall remain candidates with active-versus-idle cost evidence; no current subscription, region or workload has been established.
- **Architectural choice coverage and ADR binding:** Existing accepted delivery boundaries apply:
  - [ADR 001](../../adr/001-desktop-application-approach.md), **Desktop host and UI approach**, is the Accepted `.NET MAUI Blazor Hybrid` organiser-client direction, with Windows primary and tablet targets possible.
  - [ADR 002](../../adr/002-administration-and-public-view.md), **Organiser and public access boundary**, is the Accepted organiser-facing administration and separate read-only public-view boundary. It does not select a hosting or publication mechanism.
  - [ADR 003](../../adr/003-player-data-and-public-statistics.md), **Player data and public statistics boundary**, is the Accepted private-player/team-representative boundary and possible limited public player statistics, with retention, exact public configurability, backup and legal/privacy controls still open.

  The specification shall not present those existing constraints as implementation-ready decisions. The hybrid cloud topology, synchronization/reconciliation mechanism, tenant model, public publication mechanism, identity provider, database service, retention implementation and low-idle-cost estimate remain proposed or unresolved application choices. They are architecture topics for the specification, not scope changes or approval of new ADR decisions. This documentation-only Plan introduces no new implementation ADR; ordinary specification authorship requires no superseding ADR.
- **Architecture boundaries and unresolved conditions:** The technical specification shall not infer an Azure tenancy, identity, data-store or hosting selection from the Microsoft preference. The detailed reconciliation algorithm, stale/conflict handling, device-loss behavior, team-submission authority, privacy/retention controls, public publication gate and competition-rule edition shall remain open unless the requirements or accepted ADRs already establish a constraint. Numerical capacity, availability, recovery, performance and accessibility targets remain pending rather than invented. A future implementation Plan must resolve these with actual engineer, governance and privacy decisions.
- **Local Git checkpoint strategy: S1:** After a qualifying Implement transition and successful validation of each eligible Work Item, RPIR Script Runner may checkpoint only the attributable documentation candidates in this worktree and current branch, after rechecking repository, worktree, branch, index, candidate content, local policy and effective permission. Normal candidates are `docs/project/technical-specification.md` and, if needed, one linked `docs/project/*.md` diagram-overflow file. Exclude all unrelated, pre-existing or concurrently changed files, lifecycle records, ADR history, ignored files and secrets. No push, reset, amend, history rewrite or external publication is authorized. A branch change, unexpected staged content, index drift, policy restriction, denial or uncertain repository state stops the affected checkpoint. This Plan publication does not authorize its own checkpoint or earlier Research effects.

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [x] Work Item 1 | Establish the specification structure, status model and requirements traceability. | [Research brief](001-research-brief.md), **Answer and scope**, **Patterns and options** and **Recommendation and validation**; `docs/project/technical-specification.md` identifies status, scope, stakeholders, actors, accepted/proposed/open content and a stable requirement-to-design matrix. |
| [x] Work Item 2 | Document the proposed context, component/data views and key interfaces. | [Research brief](001-research-brief.md), **ADR inputs and remaining gaps**; the specification describes the MAUI organiser client, cloud boundary, separate public projection and offline/reconciliation flows without selecting unresolved Azure services or controls. |
| [x] Work Item 3 | Complete complementary diagrams, security/quality/operations analysis and open-decision reconciliation. | [Research brief](001-research-brief.md), **Intermittent Azure costs and Mermaid diagrams**, **ADR inputs and remaining gaps** and **Recommendation and validation**; sequence and complementary views cover the agreed scenarios and architecture, cost and operations are qualified, and remaining decisions have owners/routes and affected requirements. |

## Detailed work items

### Work Item 1: Establish the specification baseline

- [x] **Task 1.1: Create the document structure**
  1. [x] **Step 1.1.1:** Create `docs/project/technical-specification.md` with status, version, purpose, scope, exclusions, terminology and source/limitation statements.
  2. [x] **Step 1.1.2:** Define three explicit status labels for accepted constraints, provisional proposals and unresolved decisions.
- [x] **Task 1.2: Build the traceability baseline**
  1. [x] **Step 1.2.1:** Map the requirements specification sections and stable requirement IDs to specification sections and verification routes.
  2. [x] **Step 1.2.2:** Add a requirement/design/verification matrix that preserves unresolved targets instead of inventing numerical values.

**Dependencies:** The existing [requirements specification](../../project/requirements.md), [Research brief](001-research-brief.md) and ADR 001–003 are sufficient as the documentation baseline.

**Acceptance:** The specification has a clear draft/provisional status, scope and exclusions; accepted, proposed and open statements are visually and semantically distinct; and every relevant requirement family has a traceable design or open-decision entry.

**Exit gate:** A raw and rendered Markdown review confirms the document structure, status labels and traceability matrix. No unqualified implemented behavior or selected Azure service is present.

**Validation:** Inspect headings, status labels, stable IDs, source links and the requirement/design/verification matrix. Expected result: no missing baseline section, duplicate or ambiguous mapping, or requirement target is converted into an unsupported implementation commitment.

**Commit plan:** After Work Item 1 validation, apply S1 as a coherent documentation checkpoint for the attributable specification file, before unrelated work. If validation or runtime candidate checks fail, record the actual supported disposition and do not commit.

### Work Item 2: Document architecture views and interfaces

- [x] **Task 2.1: Define context and component views**
  1. [x] **Step 2.1.1:** Add context and container/component views for the organiser device, cloud API/data boundary, shared data store and separate read-only public projection.
  2. [x] **Step 2.1.2:** State that local SQLite and cloud relational/document candidates are proposals and do not imply a selected database or synchronization service.
- [x] **Task 2.2: Specify data and interface boundaries**
  1. [x] **Step 2.2.1:** Describe tournament, team, squad, match, result, standings and publication domain boundaries and their private/public relationships.
  2. [x] **Step 2.2.2:** Add client/API/public-report trust boundaries and interface state transitions for draft, pending approval, confirmed and published results.
  3. [x] **Step 2.2.3:** Describe the offline change queue, retry, stale/conflict detection and reconciliation concept as a proposed application mechanism with explicit unresolved policy.

**Dependencies:** Work Item 1 establishes the status and traceability model. Existing ADR 001–003 constrain topology and data/access boundaries.

**Acceptance:** The architecture views show the accepted MAUI organiser and separate public boundary, identify the hybrid cloud as provisional, distinguish public and private data, and explain offline ownership and reconciliation without claiming a supported turnkey sync mechanism or settled Azure service.

**Exit gate:** Context/component/data views and interface narratives pass against the requirements, accepted ADRs and open-decision register. No view presents an unresolved policy or Azure service as selected.

**Validation:** Perform a section-by-section review and stable requirement-ID trace. Check for stale/contradictory claims, unqualified public player data, unsupported Azure service guarantees and missing offline/pending-approval states. Expected result: all claims are accepted, proposed or unresolved and the key interfaces have a matching requirement/verification route.

**Commit plan:** Apply S1 after Work Item 2 validation, before unrelated work, as a coherent architecture-specification checkpoint containing only the attributable documentation candidate.

### Work Item 3: Reconcile diagrams, operations and open decisions

- [x] **Task 3.1: Add complementary Mermaid views**
  1. [x] **Step 3.1.1:** Add Mermaid sequence diagrams for offline organiser changes and reconnection reconciliation, team submission and organiser approval, and confirmed-result/publication/correction.
  2. [x] **Step 3.1.2:** Add suitable context, component/data-flow, lifecycle state or entity relationship views where they improve understanding of users, trust boundaries, data ownership or approval/publication transitions.
  3. [x] **Step 3.1.3:** Immediately follow each diagram with a short textual summary and fallback description for readers or renderers that cannot display Mermaid. Keep the views consistent and avoid redundant or speculative detail.
- [x] **Task 3.2: Record quality, security, cost and operations**
  1. [x] **Step 3.2.1:** Map privacy, access, audit, retention, backup/deletion, availability, recovery and accessibility considerations to requirements and explicit open decisions.
  2. [x] **Step 3.2.2:** Add active-versus-idle cost considerations for relevant API, database, public hosting, identity and observability candidates, including free-tier, pause/storage, exhaustion and no-SLA limitations. Do not state a numeric estimate or free-service guarantee.
- [x] **Task 3.3: Complete open-decision reconciliation**
  1. [x] **Step 3.3.1:** Record affected requirements, current evidence, resolution owner/evidence route and later implementation effect for reconciliation, tenant, identity, public publication, privacy/retention, competition rules, quality targets and Azure configuration.
  2. [x] **Step 3.3.2:** Reconcile the shootout/goal discrepancy and stale ADR-001/002 pending wording against current requirements and existing status clarifications.

**Dependencies:** Work Items 1 and 2 establish the document structure and architecture. Any authoritative competition-rule or privacy/retention evidence not supplied remains an explicit resolution route, not a task to invent facts.

**Acceptance:** The key sequences are readable as Mermaid and plain text, and unresolved conflict/publication behavior is not implied as selected. Relevant context, component/data-flow, lifecycle state or entity relationship views make the architecture and state transitions easier to understand without introducing selected implementation facts. The open-decision register names affected requirements and a resolution route. Cost, quality and operations statements distinguish candidate evidence from approved targets. No external rule or Azure guarantee is presented as universal.

**Exit gate:** The final specification passes raw and rendered Markdown review, diagram syntax/link review, requirement traceability, source limitation review and open-decision reconciliation. Required unavailable live checks remain explicitly not run.

**Validation:** Perform manual Markdown and Mermaid source review; inspect exact requirement IDs and links; check each sequence and complementary view against its named scenario or architecture concern; compare cost statements with the Research evidence and actual unknowns; and verify that no unresolved policy or numeric target is stated as approved. Expected result: all findings are resolved or retained as explicit open decisions, no implementation or external service is claimed as verified, and linked files or inline diagrams render or have a textual fallback.

**Commit plan:** Apply S1 after Work Item 3 validation, before unrelated work, as the final coherent technical-specification checkpoint. Include only the specification and, if actually created, its one attributable diagram-overflow file.

**Residual factual unknown:** The competition authority and edition, Azure subscription/region/workload, tenant meaning and governance, reconciliation/conflict policy, device-loss arrangement, privacy/retention obligations and measurable continuity/accessibility targets remain materially unresolved. Their supported mechanisms are the open-decision register and future evidence routes. The Plan may continue all independent specification structure, traceability, accepted constraint and candidate architecture work. A supplied competition, privacy, tenant or Azure fact may refine the specification only within the bounded topic; facts that change the selected requirement scope or existing decision boundaries require engineer direction rather than silent assumptions.

## Execution guidance and validation

- **Checkpoint accounting:** Implement shall compare planned versus actual checkpoint disposition at every expected boundary and record a verified S1 checkpoint or a specific supported runtime disposition before unrelated work.
- **Evidence and assumptions:** Base the specification on the inspected [Research brief](001-research-brief.md), [requirements specification](../../project/requirements.md) and [ADR 001](../../adr/001-desktop-application-approach.md), [ADR 002](../../adr/002-administration-and-public-view.md) and [ADR 003](../../adr/003-player-data-and-public-statistics.md). Distinguish facts, requirements, engineer selections, proposals and unresolved decisions.
- **Execution alignment scans:** The scope is `docs/project/technical-specification.md`, and only if needed `docs/project/` diagram-overflow Markdown. Historical lifecycle records may be cited but not rewritten; application source and infrastructure configuration are absent and outside the delivery scope.
- **Useful checks:** Available checks are raw/rendered Markdown review, link and stable-ID inspection, Mermaid source review and manual requirement traceability. Not applicable or not run: application build/tests, Azure deployment, live pricing, live Mermaid rendering/accessibility, privacy/legal review, competition-rule verification and performance/load/recovery testing. These limits shall remain explicit.
- **Safety and recovery:** Preserve existing documentation and user edits. Do not overwrite or relocate lifecycle records or ADR history, and do not claim external-service or runtime evidence. A real permission denial or content collision stops the affected effect.
- **Questions and handoff:** No further engineer decision is required to create this provisional specification. A genuinely new requirement, material public behavior, consequential security/compatibility commitment or additional external effect must return to the engineer/Plan route. The final handoff is a partial or complete documentation implementation report followed by independent Review.

## Identity and lineage

- **Receiving entry and exact subject:** RPIR Plan; the engineer deliberately invoked `/ukho-copilot-toolkit:rpir-plan` with the supplied Research brief and explicitly bound physical predecessor for this technical-specification objective.
- **Subject and Plan version:** Water Polo Tournament Manager technical specification, working Plan version 1.
- **Direct predecessor:** [001-research-brief.md](001-research-brief.md), inspected physical Research brief at `docs/copilot/005-water-polo-tournament-manager-technical-specification/001-research-brief.md`.
- **Provenance:** Supplied attachment `3ee32ea7-06d7-4136-99e5-efbca339ff44-001-research-brief.md` in the Copilot workspace, plus the independently inspected contained physical record.
- **Physical output:** Saved in the verified `docs/copilot/005-water-polo-tournament-manager-technical-specification/` topic and read back after creation.
- **Authority:** Only a deliberate engineer-sent Implement request with this inspected physical Plan version authorizes the bounded documentation pass. Publication of this Plan is not implementation authority or architectural agreement.
