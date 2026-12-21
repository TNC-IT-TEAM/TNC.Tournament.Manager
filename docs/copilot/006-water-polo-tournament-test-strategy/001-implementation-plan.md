# Implementation plan: Water Polo Tournament Manager test strategy

## Outcome and boundaries

- **Outcome and acceptance:** Create `docs/project/test-strategy.md` as the primary project-specific developer test strategy. It shall cover the full requirements scope, requirement/risk traceability, test levels and types, automation boundaries, xUnit/Aspire/Playwright direction, the Appium WinCore native-MAUI candidate, test data and environments, developer feedback, prospective CI, defect/reporting practice, success and exit criteria only where approved, and known gaps and resolution routes. It shall include a later test-results-report template/format with build, environment, suite, requirement/scenario, outcome, evidence/defect and limitation fields. The document shall distinguish selected direction, recommendations, proposals and unresolved dependencies.
- **Change boundary:** The projected delivery file is `docs/project/test-strategy.md`. This is a documentation-only Plan. It does not create application source, test projects, an AppHost, UI automation, CI configuration, data policies, Azure resources or numeric quality targets. It does not select Appium WinCore or a CI provider. It does not rewrite requirements, accepted ADRs or competition rules.
- **Approach:** Use the inspected [Research brief](001-research-brief.md), [requirements specification](../../project/requirements.md) and [technical specification](../../project/technical-specification.md). Reuse the stable requirement IDs and lightweight verification matrix rather than create a competing register. Present xUnit as selected direction, Aspire testing as conditional on an AppHost/resource model, Playwright as selected for a separate browser-hosted UI, and Appium WinCore as an evidence-backed recommendation pending compatibility evidence.
- **Architectural choice coverage and ADR binding:** No implementation architecture is changed. The existing [ADR 001](../../adr/001-desktop-application-approach.md), [ADR 002](../../adr/002-administration-and-public-view.md) and [ADR 003](../../adr/003-player-data-and-public-statistics.md) remain applicable only as system boundaries: MAUI Blazor Hybrid/Windows-primary, organiser plus separate public view, and bounded private/public player-data boundaries. No test framework or native UI driver is currently implemented. Test-tooling choices are delivery guidance for the strategy document, not application architecture or approval of an implementation dependency. Existing ADR coverage is complete for the application boundaries; no new ADR is required for this documentation-only Plan.
- **Local Git checkpoint strategy: S1:** After a qualifying Implement transition and successful validation of each eligible Work Item, RPIR Script Runner may checkpoint only the attributable documentation candidate in this worktree and current branch, after rechecking repository, worktree, branch, index, candidate content, local policy and effective permission. The normal candidate is `docs/project/test-strategy.md`. Exclude unrelated, pre-existing or concurrently changed files, lifecycle records, ADR history, ignored files and secrets. No push, reset, amend, history rewrite or external publication is authorized. A branch change, unexpected staged content, index drift, policy restriction, denial or uncertain repository state stops the affected checkpoint. This Plan publication does not authorize its own checkpoint or earlier Research effects.

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [x] Work Item 1 | Establish the test-strategy structure and requirement/risk baseline. | [Research brief](001-research-brief.md), requirements and technical specification; the document has purpose, scope, source/version, status labels, stable requirement IDs and a coverage approach that does not invent unresolved rules or targets. |
| [x] Work Item 2 | Define test levels, automation boundaries and project scenario coverage. | Research patterns and options; xUnit/Aspire/Playwright/Appium WinCore choices are visibly distinguished, and scenario coverage spans tournament, competition, access/privacy, interruption/recovery and reporting requirements. |
| [x] Work Item 3 | Complete developer execution, reporting and residual-gap reconciliation. | A results-report template and developer-run guidance are included, open dependencies have affected IDs and resolution routes, and no application test or CI result is claimed. |

## Detailed work items

### Work Item 1: Establish the test-strategy baseline

- [x] **Task 1.1: Create the document structure**
  1. [x] **Step 1.1.1:** Create `docs/project/test-strategy.md` with purpose, audience, scope, exclusions, source/version information and status labels for selected direction, recommendation, provisional/alternative and unresolved dependency.
  2. [x] **Step 1.1.2:** Define concise terms for test level, test type, requirement verification, code coverage, outcome, defect, blocked, skipped/not applicable and not run.
- [x] **Task 1.2: Build requirement and risk traceability**
  1. [x] **Step 1.2.1:** Reproduce the existing requirement-family coverage from FR-001–038, CR-001–013, SEC-001–014 and NFR-001–013 rather than creating a competing ID scheme.
  2. [x] **Step 1.2.2:** Add a lightweight matrix with requirement/scenario, priority/risk, test level/type, automation suitability, environment/data dependency, expected evidence and current status.
  3. [x] **Step 1.2.3:** Link unresolved competition, privacy, retention, reconciliation, recovery, capacity/performance/availability and accessibility dependencies to their affected requirement IDs and open-decision routes.

**Dependencies:** The inspected [requirements specification](../../project/requirements.md), [technical specification](../../project/technical-specification.md), [Research brief](001-research-brief.md) and accepted ADR 001–003 are sufficient as the documentation baseline.

**Acceptance:** The document is clearly Markdown, under `docs/project/`, identifies developers as the primary audience and preservation of existing requirement IDs. Selected, recommended and unresolved statements are semantically distinct. The matrix is traceable and does not convert open targets into default values or passed evidence.

**Exit gate:** Raw Markdown review confirms structure, terminology, stable IDs and status labels. No application architecture, test result or numeric target is stated as implemented or approved.

**Validation:** Inspect headings, source links, requirement ranges/IDs, status labels and matrix rows. Expected result: no missing requirement family, competing ID scheme or unsupported target.

**Commit plan:** After Work Item 1 validation, apply S1 as a coherent documentation checkpoint for `docs/project/test-strategy.md`, before unrelated work. If validation or runtime candidate checks fail, record the actual supported disposition and do not commit.

### Work Item 2: Define test levels and project coverage

- [x] **Task 2.1: Define test responsibility and tooling boundaries**
  1. [x] **Step 2.1.1:** Describe fast deterministic xUnit unit/domain tests, integration tests and end-to-end/integration boundaries.
  2. [x] **Step 2.1.2:** Describe Aspire.Hosting.Testing only conditionally when an AppHost and declared resources exist; do not claim AppHost coverage or production hosting selection.
  3. [x] **Step 2.1.3:** Describe selected Playwright .NET tests for a separately browser-hosted UI and explicitly exclude them from native MAUI-shell coverage.
  4. [x] **Step 2.1.4:** Describe Appium with the WinCore Windows driver and Appium .NET C# client as a recommendation for evaluation under xUnit, requiring a real MAUI build, UIA visibility, WebView2 contexts, launch/package evidence and interactive-host feasibility. Do not report it as selected or verified.
- [x] **Task 2.2: Map project scenario families**
  1. [x] **Step 2.2.1:** Cover tournament/division/team/squad/match/fixture/result/lifecycle scenarios and preserve pending approval, correction and historical-match behavior.
  2. [x] **Step 2.2.2:** Cover standings, competition profiles, tie and shootout/drawn-match dependencies, and public publication and correction behavior.
  3. [x] **Step 2.2.3:** Cover organiser/team/public authorization, cross-team privacy denial, public-field boundaries, synthetic data, retention/deletion and audit behavior.
  4. [x] **Step 2.2.4:** Cover concurrent edit/mutual exclusion, offline/reporting interruption, reconciliation, continuity/recovery and printable reports.
  5. [x] **Step 2.2.5:** Keep manual/expert verification visible for approved competition rules, privacy/legal controls, accessibility, capacity/performance/availability, recovery and environments that are unsuitable or unsafe to automate.

**Dependencies:** Work Item 1 establishes the traceability structure. Any concrete app, browser endpoint, AppHost, profile or quality target not supplied remains an explicit resolution route, not a task to invent facts.

**Acceptance:** Every requirement family has a meaningful test-level/automation disposition or an explicit blocked/deferred reason tied to unresolved evidence. The strategy distinguishes unit, integration/distributed, browser UI and native UI responsibilities. Playwright is not used as native-MAUI evidence, and Aspire is not used before an AppHost/resource model exists.

**Exit gate:** Matrix and tooling sections pass a requirement-by-requirement review. No selected framework is described as installed or proven, no CI provider is assumed, and no synthetic scenario becomes an approved competition rule or privacy target.

**Validation:** Inspect scenarios and tool responsibilities against FR/CR/SEC/NFR families and the accepted ADR boundaries. Expected result: coverage is complete at the strategy level; unresolved behavior is explicit; no unsupported application or framework claim exists.

**Commit plan:** Apply S1 after Work Item 2 validation, before unrelated work, as a coherent test-strategy checkpoint containing only `docs/project/test-strategy.md`.

### Work Item 3: Add execution, results reporting and gap reconciliation

- [x] **Task 3.1: Define developer-run automation**
  1. [x] **Step 3.1.1:** Describe prerequisites, repeatable synthetic data, environment/configuration isolation, diagnostic output and one future reliable developer command when test projects establish one.
  2. [x] **Step 3.1.2:** State that local-only checks are not shared-CI evidence. Describe prospective CI as provider-neutral and defer GitHub Actions/Azure Pipelines selection.
  3. [x] **Step 3.1.3:** State WinCore host constraints for interactive/unlocked Windows sessions and avoid elevated-WebView2 debugging on shared hosts.
- [x] **Task 3.2: Add the test-results-report format**
  1. [x] **Step 3.2.1:** Define required run metadata: strategy version, build/revision, date, runtime/platform, environment/configuration, suite/scenario IDs and command/tool versions.
  2. [x] **Step 3.2.2:** Separate passed, failed, blocked, skipped/not applicable and not-run outcomes with denominator/total and defect/evidence fields.
  3. [x] **Step 3.2.3:** Separate code coverage from requirement verification and disclose untested requirements, deviations, unresolved targets and limitations.
  4. [x] **Step 3.2.4:** Use a concise row template: `Requirement/scenario | Test level/type | Environment | Outcome | Evidence/defect | Limitation`; no sample values may imply execution results.
- [x] **Task 3.3: Reconcile open dependencies and quality gates**
  1. [x] **Step 3.3.1:** List affected requirement IDs and resolution routes for competition rules, privacy fields, retention, reconciliation, recovery, capacity/performance/availability, and accessibility.
  2. [x] **Step 3.3.2:** Define entry/exit criteria only as examples or approved gates; do not invent numeric thresholds.
  3. [x] **Step 3.3.3:** Include defect severity/handling guidance that preserves failed and blocked evidence and prevents retries or skips from hiding failures or unexecuted requirements.

**Dependencies:** Work Items 1 and 2 establish the scope, matrix and tool boundaries. Actual package versions, commands, AppHost resources, browser endpoint and CI provider remain future implementation/delivery facts.

**Acceptance:** The developer can run or understand the planned suites once projects exist, and the later results-report template has complete run metadata and outcome categories. It explicitly distinguishes coverage from verification and does not fill a report with invented results. Any numeric or competition/privacy target is absent or marked pending.

**Exit gate:** A raw Markdown review confirms the report template, outcome denominators, developer guidance, residual-gap routes and prohibited-claim statements. No live test, CI, browser, native UI or production service is claimed as evidenced.

**Validation:** Manual Markdown/link/ID review; inspect every outcome category and the traceability/coverage distinction; compare tool and host statements with the Research limitations. Expected result: no missing report field, hidden not-run requirement or unsupported executable/CI claim.

**Commit plan:** Apply S1 after Work Item 3 validation, before unrelated work, as the final coherent test-strategy checkpoint.

**Residual factual unknown:** .NET SDK/test runner/package versions, Aspire AppHost/resource topology, browser endpoint, MAUI packaging/launch/UIA/WebView2 behavior, WinCore/Appium version compatibility, CI provider/host and approved competition/privacy/recovery/performance/accessibility targets remain unresolved. A future implementation may verify these in a bounded execution scan. Facts that alter approved requirements or architecture require engineer/Plan direction; ordinary project-specific test-documentation details may proceed independently.

## Execution guidance and validation

- **Checkpoint accounting:** Implement shall compare planned versus actual checkpoint disposition at every expected boundary and record a verified S1 checkpoint or a specific supported runtime disposition before unrelated work.
- **Evidence and assumptions:** Base the strategy on the inspected [Research brief](001-research-brief.md), [requirements specification](../../project/requirements.md), [technical specification](../../project/technical-specification.md) and [ADR 001](../../adr/001-desktop-application-approach.md), [ADR 002](../../adr/002-administration-and-public-view.md), [ADR 003](../../adr/003-player-data-and-public-statistics.md). Distinguish facts, engineer selections, recommendations, proposals and unresolved decisions.
- **Useful checks:** Available checks are raw Markdown review, link and stable-ID inspection, section/traceability review and manual consistency review. Not applicable or not run: application build/tests, live test execution, Azure deployment, live CI, browser/native UI automation, live pricing, live Markdown rendering and privacy/legal/competition-rule verification.
- **Safety and recovery:** Preserve existing documentation and user edits. Do not overwrite or relocate lifecycle records or ADR history, and do not claim external-service or runtime evidence. A real permission denial or content collision stops the affected effect.
- **Handoff:** A deliberate engineer-sent Implement request with this inspected physical Plan is required for implementation. After implementation, a deliberate Review request with the physical implementation report is required for independent assessment. Plan publication is not implementation approval or Review acceptance.

## Identity and lineage

- **Receiving entry and exact subject:** RPIR Plan; the engineer deliberately invoked `/ukho-copilot-toolkit:rpir-plan` with the supplied physical Research brief and explicitly bound predecessor for this test-strategy objective.
- **Subject and Plan version:** Water Polo Tournament Manager test strategy, working Plan version 1.
- **Direct predecessor:** [001-research-brief.md](001-research-brief.md), inspected physical Research brief at `docs/copilot/006-water-polo-tournament-test-strategy/001-research-brief.md`.
- **Provenance:** Supplied attachment `9e9b29cf-02f7-4af4-b9e9-a7c84d43cec0-001-research-brief.md` in the Copilot workspace, plus the independently inspected contained physical record.
- **Physical output:** Saved in the verified `docs/copilot/006-water-polo-tournament-test-strategy/` topic and read back after creation.
- **Authority:** Only a deliberate engineer-sent Implement request with this inspected physical Plan authorizes the bounded documentation pass. Publication of this Plan is not implementation authority or architectural agreement.
