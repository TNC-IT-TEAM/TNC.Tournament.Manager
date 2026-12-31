# Implementation plan: Blazor PWA assessment documentation

## Outcome and boundaries

- **Outcome and acceptance:** Update the project requirements, technical specification and test strategy to reflect the engineer's accepted Blazor WebAssembly PWA replacement for MAUI, selected online concurrency behavior and application-login attribution, while preserving accepted boundaries and clearly separating settled decisions, provisional mechanisms and unresolved choices. Record the host and attribution decisions in separate linked Proposed ADRs without rewriting historical ADR 001 or ADR 003. Reconcile the README to reflect the accepted PWA replacement.
- **Change boundary:**
  - **Affected areas and owners:** `docs/project/requirements.md`, `docs/project/technical-specification.md`, `docs/project/test-strategy.md`, `docs/adr/004-blazor-webassembly-pwa.md`, `docs/adr/005-organiser-application-account-attribution.md`, and `README.md`. The engineer explicitly selected the PWA replacement, same-match warning behavior and application-login attribution; architecture and test documentation remain implementation guidance, not implementation evidence.
  - **Inclusions:** PWA distribution, browser/platform scope, online-first operation, prepared emergency offline operation, the selected match-level first-save/warn-before-overwrite behavior, application-account attribution, browser storage limits, PWA update behaviour, and the required verification and unresolved-decision routes. Backend optimistic concurrency remains a candidate mechanism, not a selection.
  - **Exclusions:** Application source, test projects, PWA service-worker implementation, hosting or API implementation, offline local database selection, identity-provider selection, Azure resources, CI configuration, privacy/legal approval, competition-rule approval, and numerical recovery or quality targets.
  - **Compatibility and security:** Preserve [ADR 002](../../adr/002-administration-and-public-view.md) organiser/public separation and [ADR 003](../../adr/003-player-data-and-public-statistics.md) private/public player-data boundary. Server-side authorisation remains mandatory. The application-login account may be attributed to organiser actions, but it must not be presented as the existing organiser device account.
  - **External effects and dependencies:** Browser/PWA behaviour depends on the deployed HTTPS host and browser/platform matrix. Offline recovery depends on future identity, storage, reconciliation and database decisions. No external service or live browser validation is included.
- **Approach:** Use the inspected [Research brief](001-research-brief.md), existing project documents and accepted ADR 001-003. The engineer has accepted standalone Blazor WebAssembly PWA as the replacement organiser client for MAUI. Preserve ADR 001 as historical accepted evidence and prepare a linked Proposed ADR 004 recording the changed decision and rationale. Preserve existing requirement IDs and unresolved decision IDs where applicable; update only directly affected host, concurrency, attribution and verification content.
- **Architectural choice coverage and ADR binding:**
  - **Choice and disposition:** The engineer's 31 December 2026 instruction explicitly accepts standalone Blazor WebAssembly PWA as the replacement organiser client for MAUI, with Windows primary and macOS/Android optional as recorded in Research. The engineer also selected application-login-account attribution and online same-match first-save/warn-before-overwrite behavior. The user-facing concurrency behavior is settled; the backend version/transaction mechanism is not.
  - **ADR identity and rationale:** Preserve historical [ADR 001](../../adr/001-desktop-application-approach.md) (Accepted MAUI decision); record the host replacement in [ADR 004](../../adr/004-blazor-webassembly-pwa.md). Preserve historical [ADR 003](../../adr/003-player-data-and-public-statistics.md); record the changed attribution choice separately in [ADR 005](../../adr/005-organiser-application-account-attribution.md). ADR 002's organiser/public boundary remains unchanged.
  - **Snapshot and decision state:** ADR 001-003 remain Accepted at their inspected substantive versions. ADR 004 and ADR 005 are separate Proposed snapshots with actual engineer selection evidence: ADR 004's revised Proposed snapshot and ADR 005's initial Proposed snapshot, both dated 31 December 2026. Their exact substantive snapshots are bound here; the qualifying deliberate Implement request may sign off only those listed snapshots under lifecycle policy.
  - **Agreement and conditions:** Host replacement, application-account attribution and online same-match warning behavior are selected; no further decision is needed for those choices. Exact ADR status recording is a separate guarded Implement effect. Backend provider/version/transaction mechanics, UI details, identity lifecycle, offline authorisation and reconciliation remain open but do not undo the selected behaviors.
  - **Affected Work Items:** Work Items 1-4; Work Item 1 prepares ADR 004/005 and requirements, while Work Items 2-4 use the selected PWA host and preserve ADR 002-003 privacy/public boundaries.
- **Architecture boundaries and unresolved conditions:** The online same-match behavior is settled: both organisers may edit; the first successfully saved change is accepted, and a conflicting later save must warn before overwrite. Different matches may be updated concurrently. The concrete version/transaction mechanism and conflict interface remain to be designed. Identity provider and lifecycle, offline authorisation, local database, offline stale-change reconciliation, continuity target, loss tolerance and team-submission reconciliation remain open. These do not reopen the selected host, attribution or online behavior. Any new change to those selected choices, the public/security boundary or material requirement scope requires engineer direction and a new or amended Plan.
- **Local Git checkpoint strategy:**
  - **Strategy reference:** S1
  - **Authorization:** The deliberate Implement request with this inspected Plan is the engineer's explicit approval and commit request for the covered checkpoints.
  - **Repository/worktree and branch selection:** The current repository worktree and current feature branch only. A branch change or repository/worktree mismatch stops the affected checkpoint.
  - **Covered content and effects:** Only the validated candidates named in the applicable Work Items: `docs/project/requirements.md`, `docs/project/technical-specification.md`, `docs/project/test-strategy.md`, `README.md`, and the exact Proposed snapshots of ADR 004 and ADR 005 after any qualifying guarded sign-off.
  - **Exclusions:** Unrelated, pre-existing or concurrently changed files, lifecycle history, historical ADR 001-003 content, ignored files and secrets. Only the exact listed Proposed ADR 004/005 snapshots and their permitted sign-off metadata are eligible. No push, reset, amend, history rewrite or external publication.
  - **Executor and candidate validation:** RPIR Script Runner validates repository membership, worktree, branch, staged/index state, exact candidates and local policy before one append-only commit.
  - **Local policy and helpers:** Recheck effective Git identity, signing expectations and hooks. Stop for unexpected staged content, index drift, policy/permission denial or uncertain state.
  - **Validity and revocation:** S1 applies only while this Plan remains the inspected delivery authority and these candidate boundaries remain unchanged.

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [x] Work Item 1 | Record the accepted host and attribution decisions and reconcile requirements/concurrency scope. | Research brief, requirements and ADR 001/003; linked ADR 004 and ADR 005 record the selected host and attribution without rewriting history, while unresolved mechanisms and targets remain Open. |
| [x] Work Item 2 | Reconcile the technical specification with the selected PWA architecture. | Technical specification; PWA is the selected host, while API, storage, update and reconciliation mechanisms remain proposed/open and the separate public boundary is preserved. |
| [x] Work Item 3 | Rework test coverage for browser/PWA, concurrency, offline and recovery behaviour. | Test strategy; browser/PWA coverage is distinct from domain/API/native UI coverage and unresolved cases are blocked or not run rather than passed. |
| [x] Work Item 4 | Reconcile README and cross-document language. | README and source links; all project documents consistently describe PWA as the accepted replacement and preserve open implementation details. |

## Detailed work items

### Work Item 1: Reconcile requirements and continuity scope

- [x] **Task 1.1: Update platform and client requirements**
  1. [x] **Step 1.1.1:** Add or clarify Windows-primary, optional macOS/Android, browser, installation and HTTPS-link distribution expectations without claiming browser or PWA support has been verified.
  2. [x] **Step 1.1.2:** State that prior online login and tournament preparation are a precondition for emergency offline use, while identity provider, offline authorisation and local retention remain Open.
- [x] **Task 1.2: Correct concurrency and recovery requirements**
  1. [x] **Step 1.2.1:** Replace NFR-002's tournament-wide one-organiser-at-a-time wording with concurrent work on different matches and conflict protection for the same match as the selected behaviour.
  2. [x] **Step 1.2.2:** Preserve NFR-001 and NFR-005-008 as continuity requirements; do not invent loss, recovery or update targets.
  3. [x] **Step 1.2.3:** Record application-login-account attribution as selected, preserving the existing audit and ADR-003 team/public boundaries; leave identity provider, account lifecycle and offline authorisation open.
  4. [x] **Step 1.2.4:** Extend the unresolved decisions register with identity/offline authorisation, reconciliation, local storage, provider/transaction mechanism and continuity boundaries or link existing IDs to these issues.
  5. [x] **Step 1.2.5:** Create `docs/adr/004-blazor-webassembly-pwa.md` under the verified ADR convention, record the accepted PWA replacement and rationale, link historical ADR 001, and bind its exact Proposed snapshot to this Plan without changing ADR 001.
  6. [x] **Step 1.2.6:** Create `docs/adr/005-organiser-application-account-attribution.md`, record the selected attribution and its affected scope, link ADR 003 as historical context, and bind its exact Proposed snapshot to this Plan without changing ADR 003.

**Dependencies:** The existing requirements document, Research brief and ADR 001-003.

**Acceptance:** Requirements identify PWA as the accepted organiser-client replacement, allow concurrent different-match work, and require first successful same-match save acceptance plus a warning before a conflicting overwrite. Application-login-account attribution is selected. Every unresolved mechanism/target has an affected-ID route, and ADR 004/005 are complete linked Proposed records bound to this Plan.

**Exit gate:** Raw Markdown review and requirement-ID/source reconciliation show that PWA replaces MAUI, NFR-002 no longer imposes tournament-wide mutual exclusion, online same-match conflict behavior and application-account attribution are recorded as selected, and no unresolved identity/offline mechanism or numerical continuity target is presented as selected. ADR 004/005 content and direct historical links are fully read back.

**Validation:** Manual Markdown, stable-ID and source-link review. Expected result: NFR-002 and affected offline, identity and audit statements match the engineer selections and retain explicit unresolved entries.

**Commit plan:**
- **Strategy reference:** S1
- **Normal post-validation boundary:** After Work Item 1 validation and any exact ADR sign-offs permitted at the Implement transition, checkpoint only `docs/project/requirements.md`, `docs/adr/004-blazor-webassembly-pwa.md` and `docs/adr/005-organiser-application-account-attribution.md`.
- **Coherent content and purpose:** One decision-and-requirements checkpoint because the accepted host and attribution decisions and their affected requirements are one bounded documentation unit.

### Work Item 2: Reconcile the technical specification

- [x] **Task 2.1: Replace the organiser host view**
  1. [x] **Step 2.1.1:** Describe standalone Blazor WebAssembly PWA as the selected organiser client replacing MAUI, and the authenticated API as a proposed mechanism subject to implementation decisions.
  2. [x] **Step 2.1.2:** Add PWA asset caching, published-build offline behaviour, browser storage limits and app-update implications as proposals or constraints rather than guarantees.
- [x] **Task 2.2: Define online and offline data boundaries**
  1. [x] **Step 2.2.1:** Describe server-authorised match/version saves and short transaction boundaries for affected shared records as proposals.
  2. [x] **Step 2.2.2:** Describe prepared-tournament, local-pending-change and reconnection submission flows, including stale-submission review and idempotency as open design candidates.
  3. [x] **Step 2.2.3:** Preserve the separate read-only public projection and application-enforced organiser/team/public authorisation.
  4. [x] **Step 2.2.4:** Record application-login-account attribution as the selected organiser attribution, distinguish it from the historical device-account text in ADR 003, and leave provider/account lifecycle details open.
- [x] **Task 2.3: Complete open-decision and source reconciliation**
  1. [x] **Step 2.3.1:** Replace MAUI-only diagrams or component labels with browser/PWA candidates and textual fallbacks.
  2. [x] **Step 2.3.2:** Add affected requirements and unresolved routes for hosting, browser matrix, storage, offline auth, reconciliation, provider, continuity and attribution.

**Dependencies:** Work Item 1 establishes the requirements language and exact Proposed ADR 004/005 bindings. ADR 001 and ADR 003 remain historical; ADR 002-003 continue to constrain access and data boundaries.

**Acceptance:** The specification distinguishes [ACCEPTED], [PROPOSED] and [OPEN] statements; PWA is the selected replacement but not presented as deployed; service-worker/API behaviours are credible; all stale MAUI-only and tournament-wide exclusivity claims are corrected.

**Exit gate:** Raw and rendered Markdown review, Mermaid source/link review, requirement trace review and ADR consistency review find no unsupported PWA implementation or selected offline mechanism.

**Validation:** Manual Markdown/Mermaid review and exact stable-ID/link inspection. Not run: browser PWA install, offline storage, live API, Azure and app-update validation.

**Commit plan:**
- **Strategy reference:** S1
- **Normal post-validation boundary:** After Work Item 2 validation, checkpoint only `docs/project/technical-specification.md`.
- **Coherent content and purpose:** A technical baseline checkpoint covering host, data, reconciliation and ADR boundaries.

### Work Item 3: Reconcile the test strategy

- [x] **Task 3.1: Update architecture and tooling boundaries**
  1. [x] **Step 3.1.1:** Change ADR and platform assumptions so PWA is the accepted replacement, ADR 001 remains historical, and no runtime capability is claimed as verified.
  2. [x] **Step 3.1.2:** Separate browser UI/PWA tests from xUnit domain/integration tests and retain native MAUI Appium only as a conditional historical/native option.
- [x] **Task 3.2: Add PWA and concurrency scenarios**
  1. [x] **Step 3.2.1:** Cover published-build install, initial login/load, online operation and emergency prepared-offline operation.
  2. [x] **Step 3.2.2:** Cover concurrent saves to different matches, first successful same-match save, warning before a conflicting overwrite, retained work and stale offline submissions.
  3. [x] **Step 3.2.3:** Cover standings/finals after different-match updates, interrupted retries, unknown commit outcomes, storage clearing/failure and PWA update behaviour.
  4. [x] **Step 3.2.4:** Cover application-account attribution, privacy/team-public boundaries, lost-device recovery and the selected browser/platform matrix once the environment exists.
- [x] **Task 3.3: Reconcile traceability and open dependencies**
  1. [x] **Step 3.3.1:** Update NFR-002 and affected NFR/SEC/FR rows without inventing targets or test results.
  2. [x] **Step 3.3.2:** Mark browser/PWA, offline, native-MAUI and identity scenarios as blocked/not run when prerequisites are missing.

**Dependencies:** Work Items 1-2 and the existing requirements/test-strategy traceability.

**Acceptance:** The strategy distinguishes PWA/browser evidence from domain/API/native evidence; it includes all selected concurrency/offline scenarios; unresolved identity, storage and reconciliation prerequisites remain explicit; and no live test or passed PWA capability is claimed.

**Exit gate:** Raw Markdown and traceability review confirm complete scenario rows and no stale tournament-wide exclusivity or native-MAUI-only PWA assumption.

**Validation:** Manual Markdown/traceability review and exact requirement-ID inspection. Not run: Playwright, browser/PWA install, native UI, API, recovery, Azure or CI execution.

**Commit plan:**
- **Strategy reference:** S1
- **Normal post-validation boundary:** After Work Item 3 validation, checkpoint only `docs/project/test-strategy.md`.
- **Coherent content and purpose:** A test-strategy checkpoint covering browser/PWA tooling and scenario coverage.

### Work Item 4: Reconcile README and cross-document language

- [x] **Task 4.1: Correct public project wording**
  1. [x] **Step 4.1.1:** Replace the README's MAUI-only planned desktop statement with the accepted PWA replacement and qualified Windows-primary/optional-platform language.
  2. [x] **Step 4.1.2:** Verify that the three project documents use compatible terms for PWA, MAUI, concurrency, offline work and unresolved decisions.
- [x] **Task 4.2: Verify source and link consistency**
  1. [x] **Step 4.2.1:** Check relative links from the project documents and README to the Research brief and ADRs.
  2. [x] **Step 4.2.2:** Preserve no-implementation and no-verified-runtime language.

**Dependencies:** Work Items 1-3 establish the authoritative wording.

**Acceptance:** README and cross-document wording are compatible, links resolve, PWA is clearly the accepted replacement for MAUI, and no stale unconditional MAUI host statement remains.

**Exit gate:** Raw Markdown and relative-link review passes and no implementation, runtime or test evidence is implied.

**Validation:** Manual Markdown/link review. The README currently contains the MAUI-only statement, so update it and verify its links and replacement wording.

**Commit plan:**
- **Strategy reference:** S1
- **Normal post-validation boundary:** After Work Item 4 validation, checkpoint only the validated README and project-document candidates that change, with exact file names recorded.
- **Coherent content and purpose:** A final public-document and consistency checkpoint.

**Residual factual unknown:**
- **Supported mechanism and evidence:** The engineer's instructions select PWA over MAUI, application-login-account attribution, and allowing concurrent different-match updates with the first successfully saved same-match result accepted and a warning before conflicting overwrite. Research proposes optimistic concurrency as an implementation candidate and requires pre-opened, logged-in, loaded-tournament preparation for emergency offline work.
- **Why it remains unknown:** The selected host, online same-match behavior and attribution are settled. Concrete version/transaction mechanics, conflict interface, identity provider and account lifecycle, offline authorisation, local database, stale offline reconciliation, continuity targets and operational/privacy details are not supplied.
- **Bounded observation and interpretation:** Future implementation/evidence work may verify browser/PWA install/offline/update behaviour and provider transaction semantics. Observed provider behavior establishes technical feasibility only; it does not change the selected user-facing behavior or approve unresolved policy.
- **Affected Work Items, effects and acceptance:** Work Items 1-4 must record the selected host, online behavior and attribution while retaining Open/blocked status for unresolved mechanisms and targets. ADR 004 and ADR 005 separately record the host and attribution decisions; ADR 001 and ADR 003 remain unchanged.
- **Permitted responses and escalation:** Recording the selected host and attribution in linked Proposed ADR 004/005 and reconciling directly affected documentation are in scope. Changing either selected decision, altering privacy/public boundaries or approving numeric targets requires engineer/Plan direction.
- **Independent work:** Drafting may proceed independently only where each Work Item's stated dependencies permit. Work Items 1-3 may begin from the same Research baseline; Work Item 2 must reuse Work Item 1's reconciled requirements wording when available, and Work Item 3 uses the requirements and architecture wording from Work Items 1-2. Work Item 4 is the final cross-document review after Work Items 1-3. Each checkpoint follows its Work Item's validated boundary.

## Execution guidance and validation

- **Evidence and assumptions:** Base the documentation on the inspected [Research brief](001-research-brief.md), [requirements](../../project/requirements.md), [technical specification](../../project/technical-specification.md), [test strategy](../../project/test-strategy.md), and ADR 001-003. Distinguish the accepted PWA host choice from open implementation decisions.
- **Execution alignment scans:** The scope is the three project documents, README and directly associated new ADR 004/005. Historical lifecycle records and ADR 001-003 may be cited but not rewritten.
- **Useful checks:** Raw Markdown, relative link and stable-ID review, status-label review, cross-document consistency and Mermaid source review. Not run: application build/tests, PWA installation, browser/offline/recovery execution, identity, Azure, live pricing, CI and legal/privacy/competition-rule review.
- **Safety and recovery:** Preserve existing documentation and user edits. Do not overwrite or relocate lifecycle records or ADR history, and do not claim external or runtime evidence. A real collision or permission denial stops the affected file effect.
- **Questions and handoff:** The engineer's host selection is recorded; no further host-choice question is required. Identity, offline/recovery, privacy and numerical target decisions remain open for their proper future routes. The final handoff is an implementation report followed by independent Review.
- **Plan readiness assurance:** RPIR Stage Assurance independently assessed the Plan version 3 candidate with the revised Proposed ADR 004 and initial Proposed ADR 005 snapshots. Outcome: readiness supported for this bounded documentation scope. The coordinator reconciled both findings in the checked text: ADR 004 now distinguishes settled online concurrency behavior from open implementation mechanics, and the Plan distinguishes independent drafting from dependency-ordered validation/checkpoints. The only later edit records this assurance outcome; Work Items, scope and criteria were unchanged. No unresolved assurance finding remains. This is advisory, not approval or a phase transition.

## Identity and lineage

- **Receiving entry and exact subject:** RPIR Plan; the engineer deliberately invoked `/ukho-copilot-toolkit:rpir-plan` with the supplied Blazor PWA assessment Research brief.
- **Subject and Plan version:** Blazor PWA assessment documentation, amended working Plan version 3.
- **Direct predecessor:** [001-research-brief.md](001-research-brief.md), inspected physical Research brief at `docs/copilot/007-blazor-pwa-assessment/001-research-brief.md`.
- **Provenance:** Supplied attachment `c15b4092-9bdb-4ed9-8051-654c4c68008b-001-research-brief.md`, plus the independently inspected contained physical record.
- **Physical output:** Plan version 3 and the separate ADR 004/005 snapshots were saved and read back. Stage Assurance's final check covered the Plan version 3 candidate, revised ADR 004 and initial ADR 005 and supported readiness for the bounded documentation scope; the subsequent assurance-outcome note did not alter delivery content.
- **Authority:** A deliberate engineer-sent Implement request with this inspected physical Plan is required for the bounded documentation pass. Publication is not implementation authority or acceptance.
