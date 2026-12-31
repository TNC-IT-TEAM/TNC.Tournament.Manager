# Implementation plan: Private GitHub work management

## Outcome and boundaries

- **Outcome and acceptance:** Create a private GitHub issue-management system for official Epics, PBIs, and Bugs, separate from the existing public feedback repository. The system consists of the new private repository `TNC-IT-TEAM/TNC.Tournament.Manager.Project`, a private organization Project, three private issue forms, and concise workflow guidance. Accept only when repository and Project visibility, effective access, and the delivered workflow are read back and meet the criteria below.
- **Change boundary:**
  - **Affected areas and owners:** GitHub organization `TNC-IT-TEAM`; new repository `TNC-IT-TEAM/TNC.Tournament.Manager.Project`; one organization-owned Project; initial repository issue forms and workflow guidance. The requested access principals are `@martynfewtrell`, `@alexanderfewtrell`, and `@mfewtrell-PR`, read from the root `CODEOWNERS` file of this repository.
  - **Inclusions and exclusions:** Create the private repository and private Project; grant repository and Project Admin to `@martynfewtrell` and `@alexanderfewtrell`; grant the least-privilege Read role to `@mfewtrell-PR`; add Epic, PBI, and Bug forms and private-workflow guidance. Preserve the existing public feedback route unchanged. Public work visibility, mirrors, automatic promotion, test issues, public-form edits, application changes, and organization-wide access changes are excluded.
  - **Compatibility and security:** Repository and Project access are separate. Verify both effective access lists and inherited/base permissions. No public user may access official work. Organization owners retain their platform-level administrative access. Do not expose private titles, issue content, or personal or vulnerability information through public forms, links, references, or backlinks.
  - **External effects and dependencies:** Repository and Project creation, visibility, role grants, Project configuration, and private-repository content changes affect live GitHub state. The exact repository name and requested access principals are selected; actual name availability, operator rights, account eligibility, organization base access, Project capabilities, and repository content-change route remain to be inspected before dependent effects. Do not change organization-wide settings or grant access to additional people.
- **Approach:** Use the documented private-repository and private-Project boundary with native issue forms and sub-issues. The new private repository is the authoritative location for official work. Public feedback remains separate; when the engineer decides to take up a submission, an authorized user creates a new private PBI with its own acceptance criteria. Do not convert, link, or automatically promote a public feedback issue. Carry forward only compatible Epic/PBI workflow guidance from Research version 1. Use manual transitions and acceptance; do not add automatic synchronization, auto-add, or parent-closing automation.
- **Architectural choice coverage and ADR binding:**
  - **Choice and disposition:** Private official Epics, PBIs, and Bugs in `TNC-IT-TEAM/TNC.Tournament.Manager.Project`, with a private organization Project; keep public feedback distinct and defer any public view. The engineer named the repository and the three CODEOWNERS principals. `@martynfewtrell` and `@alexanderfewtrell` are selected for maximum repository and Project access, interpreted as Admin. `@mfewtrell-PR` is selected for access; Read is the Plan's least-privilege default because no higher role was requested.
  - **ADR identity and rationale:** [ADR 004](../../adr/004-github-project-access-boundary.md), revision 2, sections **Private authoritative work and access boundary**, **Private forms and workflow**, and **Consequences**. Its previous public-issue/public-Project proposal was revision-required and never Accepted.
  - **Snapshot and decision state:** Revision 2, Proposed; exact ADR sign-off is not recorded. The selected boundary and access principals are engineer-directed, while the third principal's Read level is a disclosed least-privilege Plan default.
  - **Agreement and conditions:** Research version 2 records the private boundary. In this Plan conversation the engineer confirmed creation of a new repository, selected `TNC-IT-TEAM/TNC.Tournament.Manager.Project`, selected the three root CODEOWNERS principals for access, and selected Admin for `@martynfewtrell` and `@alexanderfewtrell`. A qualifying future Implement request with this exact Plan signs off only this exact Proposed ADR snapshot. The Implement coordinator must separately record and verify its Accepted status, actual date, and agreement evidence before any dependent live effects.
  - **Affected Work Items:** Work Items 1–4.
- **Architecture boundaries and unresolved conditions:** If the repository name is unavailable, an account cannot be granted the selected role, organization base permissions expose the private repository or Project more broadly than selected, or safe creation/configuration rights are unavailable, hold only the affected live effects and seek engineer or authorized-administrator direction. Do not reuse a different repository or Project, or change organization-wide settings. `@mfewtrell-PR` account type and grant eligibility remain to be checked. Governance establishes project-direction authority but does not delegate Epic acceptance; do not infer an acceptance owner from CODEOWNERS or assignment. Identify an owner before any real Epic is accepted or closed. These facts do not prevent creating and validating the private infrastructure and templates.
- **Local Git checkpoint strategy: G1**
  - **Strategy reference:** G1 — no checkpoint in the current public-repository worktree.
  - **Authorization:** A future deliberate Implement request with this inspected Plan authorizes only the described Plan-covered local staging and append-only commit effects. It does not authorize a phase-record checkpoint, branch action, push, PR, merge, or organization-wide change.
  - **Repository/worktree and branch selection:** The current worktree is `TNC-IT-TEAM/TNC.Tournament.Manager` on `alexanderfewtrell-expert-barnacle`; it is not the new private repository and must not receive private workflow content. The private target is `TNC-IT-TEAM/TNC.Tournament.Manager.Project`. Its default branch, branch rules, and any dedicated worktree are not yet established. Do not switch or create branches under G1.
  - **Covered content and effects:** No current-worktree files are eligible candidates. Repository/Project settings are remote GitHub state, not local commit candidates. Private-repository forms and guidance must use that repository's actual supported content-change process; any remote commit or publication follows its own authorization and rules and is not a G1 checkpoint.
  - **Exclusions:** All unrelated files, the existing public repository's source and issue forms, Research and Plan records, ADR content, private issue data, remote settings as commit candidates, broad staging, force-add, cleanup, pushes, PRs, merges, and branch operations.
  - **Executor and candidate validation:** RPIR Script Runner alone performs any eligible G1 local checkpoint. No candidate is expected in this worktree. If a later explicitly authorized Plan-covered candidate exists, revalidate literal paths and the staged snapshot; do not use this strategy to publish private-repository content.
  - **Local policy and helpers:** The target repository's policy, identity, branch protection, hooks, filters, and helper behavior are not established. Respect the target repository's required process and do not bypass any control. Unknown or incompatible effects hold the affected Git action.
  - **Validity and revocation:** Reassess if the target, worktree, branch, content, access, or effects change. The engineer may revoke the strategy. No checkpoint is authorized by this Plan for the Plan or ADR records.
  ([checkpoint capability](../rpir-local-git-checkpoints/SKILL.md))

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [ ] Work Item 1 | Create and verify the private repository and selected access | Research 002, direct engineer selections, ADR 004 revision 2; exact private repository and effective access verified |
| [ ] Work Item 2 | Create and configure the private organization Project | Research 002 and compatible Research 001 workflow; private visibility, repository link, and effective Project access verified |
| [x] Work Item 3 | Add private Epic, PBI, and Bug forms and workflow guidance | Research 002 and compatible Research 001 fields; forms and guidance are in the private repository and do not alter public intake |
| [ ] Work Item 4 | Verify the integrated private workflow and record limitations | Research 002 access boundary and Research 001 completion/cancellation guidance; evidence supports every claimed boundary and workflow behavior |

## Detailed work items

### Work Item 1: Create and verify the private repository

- [ ] **Task 1.1: Establish the safe creation baseline**
  1. [x] **Step 1.1.1:** Inspect exact-name availability for `TNC-IT-TEAM/TNC.Tournament.Manager.Project`, organization repository-creation policy, operator rights, and any matching existing resource. Do not treat an inaccessible name as available or reuse a different resource.
  2. [ ] **Step 1.1.2:** Inspect organization base permissions, owner access, the three requested accounts' identity and eligibility, and the effective permission model. Do not change organization-wide settings or invite additional users.
  3. [ ] **Step 1.1.3:** Confirm the selected mapping can be applied without broader unintended access: Admin for `@martynfewtrell` and `@alexanderfewtrell`; Read for `@mfewtrell-PR`; organization owners retain inherent administration. If the mapping cannot be achieved or safely verified, hold creation or grants and obtain direction.
  4. [x] **Step 1.1.4:** After the qualifying Implement request with this exact Plan, the Implement coordinator separately records ADR 004 revision 2 as Accepted with the actual date and agreement evidence, then fully reads back the unchanged decision and recorded metadata. Do not perform dependent creation, access, or Project effects unless this recording is verified.
- [ ] **Task 1.2: Create and read back the private repository**
  1. [x] **Step 1.2.1:** Create exactly `TNC-IT-TEAM/TNC.Tournament.Manager.Project` as private, only after preflight passes. Do not initialize unrelated content or change organization settings.
  2. [ ] **Step 1.2.2:** Apply only the selected account roles and any required repository settings within this Plan. Do not add a public user, organization-wide team, app, or automation.
  3. [x] **Step 1.2.3:** Read back canonical owner/name, visibility, issue availability, default branch and rules if present, effective grants, and inherited access. Record any organization-owner access and any access that differs from the intended mapping.

**Dependencies:** Read-only preflight may proceed independently. Repository creation and grants depend on exact-name availability, an authorized operator, a safe effective access boundary, and verified exact-ADR sign-off/recording as specified in Step 1.1.4.

**Acceptance:** The exact new repository exists under `TNC-IT-TEAM` and is private. `@martynfewtrell` and `@alexanderfewtrell` have Admin, `@mfewtrell-PR` has Read, and organization-owner access is documented. No public access or unintended broader base access is observed.

**Exit gate:** All preflight conditions pass; the exact ADR sign-off is separately recorded and read back before dependent effects; the repository identity, private visibility, roles, inherited access, and relevant settings are read back. If the name collides, operator rights are absent, account eligibility fails, broader access cannot be excluded, or ADR recording is denied/unverified, hold dependent effects; do not create an alternate repository or alter organization-wide settings.

**Validation:** Use authorized read-only GitHub settings/API observations after creation. Confirm exact repository identity and role assignments. Use an unauthenticated/public observation where available to check non-public visibility, without creating an account or test issue. If a role cannot be observed, report it as unverified, not passed.

**Residual factual unknown:**
- **Supported mechanism and evidence:** GitHub documents private repositories and separate repository roles; Research 002 reports private-repository creation capability in principle.
- **Why it remains unknown:** Exact-name availability, current organization policy, current operator rights, inherited access, and `@mfewtrell-PR` eligibility have not been verified.
- **Bounded observation and interpretation:** Read-only preflight establishes availability and effective policy. If available and the selected role mapping is safe, create the exact private repository. If name collision, broad inherited access, missing rights, or an ineligible account is found, hold the dependent effect and ask the engineer or authorized organization administrator; do not substitute a name or broaden grants.
- **Affected Work Items, effects and acceptance:** Work Items 1–4 depend on the exact repository; creation and access acceptance remain unmet until readback.
- **Permitted responses and escalation:** Proceed only with exact user-selected identity and roles under available policy; otherwise report the specific constraint and seek direction.
- **Independent work:** Plan-owned ADR and Project/form design may proceed without creating the repository.

**Commit plan:**
- **Strategy reference:** G1.
- **Normal post-validation boundary:** No local checkpoint in the current public-repository worktree; repository creation and permissions are remote GitHub state.
- **Coherent content and purpose:** No local candidate; repository settings are not source files.
- **Combination, deferral or no-commit exception:** No-commit exception for Work Item 1 because it changes remote repository state, not local content. It must not be staged or committed in the current public repository.

### Work Item 2: Create and configure the private Project

- [ ] **Task 2.1: Establish the Project baseline**
  1. [x] **Step 2.1.1:** Inspect organization Project creation rights, existing Project naming conflicts, base access, available fields/views, and built-in automation. The intended owner is the `TNC-IT-TEAM` organization; do not reuse an unrelated Project.
  2. [ ] **Step 2.1.2:** Confirm organization-level Project access can be limited to the requested principals and organization owners. If organization base access grants broader membership, hold the visibility/access effect rather than changing organization-wide settings.
- [ ] **Task 2.2: Create and configure the private Project**
  1. [x] **Step 2.2.1:** Create one private organization Project for the new repository and link it only to `TNC-IT-TEAM/TNC.Tournament.Manager.Project`.
  2. [ ] **Step 2.2.2:** Set Project Admin for `@martynfewtrell` and `@alexanderfewtrell`, and Project Read for `@mfewtrell-PR`. Keep the Project base role at no access if available; document unavoidable organization-owner access.
  3. [ ] **Step 2.2.3:** Configure the lightweight recommended baseline: Backlog, Ready, In progress, In review, Done, and Not planned; High, Normal, and Low priority; a backlog table, delivery board excluding Epics, and Epics view. Use native parent/progress fields where supported. Leave automation, auto-add, status synchronization, and automatic Epic closure disabled.
  4. [ ] **Step 2.2.4:** Read back Project identity, owner, privacy, repository link, access, fields, views, filters, and automation settings.

**Dependencies:** Work Item 1 and verified exact-ADR sign-off/recording before Project creation or configuration. No public Project or public view is in scope.

**Acceptance:** One new private `TNC-IT-TEAM` organization Project is linked only to the new private repository, uses the selected Project access mapping, and has the baseline fields and views without unapproved automation.

**Exit gate:** Read back the exact Project identity, private visibility, repository link, effective roles, base role, fields, views, and workflow settings. If creation rights or access restrictions cannot be established, keep this gate unmet and do not change organization-wide settings.

**Validation:** Use authorized read-only GitHub Project settings/API observations. Verify access separately from repository access. Do not create test issues or alter real issue state to test the Project.

**Residual factual unknown:**
- **Supported mechanism and evidence:** GitHub supports private organization Projects, role-based access, and native issue parent/progress fields; Research 002 supports private Project use in principle.
- **Why it remains unknown:** Project creation, exact available fields/views, effective base role, and automation defaults have not been tested for this organization and target.
- **Bounded observation and interpretation:** Inspect settings before creation/configuration and read back each change. If a required private boundary or access mapping is unavailable, hold Project creation/configuration and ask the engineer or organization administrator; do not publish or select another owner.
- **Affected Work Items, effects and acceptance:** Work Items 2 and 4; Project acceptance requires exact access and configuration evidence.
- **Permitted responses and escalation:** Use supported native settings within this scope; otherwise report the unavailable capability and seek a decision.
- **Independent work:** Private form drafting can proceed after repository creation even if Project capabilities are unavailable.

**Commit plan:**
- **Strategy reference:** G1.
- **Normal post-validation boundary:** No local checkpoint; Project settings and views are remote GitHub state.
- **Coherent content and purpose:** No local candidate.
- **Combination, deferral or no-commit exception:** No-commit exception for Work Item 2 because it changes remote Project state and produces no local source content in this worktree.

### Work Item 3: Add private issue forms and workflow guidance

- [x] **Task 3.1: Create the private issue forms**
  1. [x] **Step 3.1.1:** Add an Epic YAML issue form with outcome/value, in-scope and out-of-scope work, observable Epic acceptance criteria, optional dependencies/references, and later completion evidence.
  2. [x] **Step 3.1.2:** Add a PBI YAML issue form with desired result, scope/exclusions, verifiable acceptance criteria, verification approach, optional parent/dependencies/notes, and later completion evidence.
  3. [x] **Step 3.1.3:** Add a Bug YAML issue form with expected/actual behavior, reproduction steps, environment/version, impact, sanitized evidence, fix acceptance, and regression verification.
- [x] **Task 3.2: Document the private workflow**
  1. [x] **Step 3.2.1:** Add concise guidance in the new private repository explaining the three forms, native sub-issues, the Project views/statuses, manual triage, and the distinction between public feedback and new private work.
  2. [x] **Step 3.2.2:** State that public feedback is not automatically promoted; an engineer decision precedes a new private PBI. Avoid public issue references or backlinks that could expose private content.
  3. [x] **Step 3.2.3:** Explain that closure/progress alone does not establish Epic acceptance; cancelled or deferred scope needs an explicit disposition. Do not name an acceptance delegate. Before a real Epic is accepted or closed, the engineer must identify its acceptance owner.
  4. [x] **Step 3.2.4:** Deliver content only through the new private repository's supported content-change route. Inspect branch rules before writing; do not bypass protections, merge requirements, or code-owner review. If no authorized safe route is available, leave content unpublished and report the exact handoff needed.

**Dependencies:** Work Item 1 and verified exact-ADR sign-off/recording before private content effects. Project references and final view guidance depend on Work Item 2. Public forms in the existing repository must remain unchanged.

**Acceptance:** Three separate usable YAML forms and private workflow guidance exist in the new private repository. The content does not create a public view, modify public feedback intake, automatically promote feedback, or imply that forms enforce access. Public users have no access to these files.

**Exit gate:** Manually inspect form structure, required fields, internal links, and private/public wording; verify the forms are available from the intended private repository's default branch through its authorized content workflow. Compare the existing public issue chooser and forms to the pre-change baseline and confirm they are unchanged. If repository rules require an unavailable review or integration route, this gate remains unmet; do not bypass the rules.

**Validation:** No build or test command is evidenced for the new repository content. Use a manual field-by-field review and GitHub's supported form preview without submitting an issue. Verify private repository visibility and default-branch availability. Do not create test issues.

**Residual factual unknown:**
- **Supported mechanism and evidence:** Research 002 recommends private-repository YAML forms, and Research 001 provides compatible field guidance. Forms are available from a repository's default branch; permissions, not forms, enforce access.
- **Why it remains unknown:** The new repository's default branch, branch protection, initial-content workflow, and form preview behavior are not yet established.
- **Bounded observation and interpretation:** Inspect the target's actual branch policy after Work Item 1. If a supported write route is available, use it and comply with required review; if not, leave files unpublished and ask for an authorized integration route. Do not use the public repository as a substitute.
- **Affected Work Items, effects and acceptance:** Work Item 3 and the integrated acceptance of Work Item 4; content is not delivered until available from the private default branch.
- **Permitted responses and escalation:** Follow existing repository rules; no direct protected-branch write, rule change, or bypass is in scope.
- **Independent work:** Project setup and verification can proceed while content integration is held.

**Commit plan:**
- **Strategy reference:** G1.
- **Normal post-validation boundary:** No local checkpoint in this public-repository worktree. The content belongs only in the new private repository.
- **Coherent content and purpose:** The Epic, PBI, and Bug forms plus workflow guidance form one coherent initial private-repository content change. Any commit in the new repository follows that repository's own supported process, not G1.
- **Combination, deferral or no-commit exception:** No G1 commit is authorized because staging these files in the current public repository would violate the private boundary. If the target's required content-change workflow cannot be completed under its rules, defer publication and leave this item incomplete rather than committing to this worktree or bypassing review.

### Work Item 4: Verify the integrated private workflow

- [ ] **Task 4.1: Verify access and separation**
  1. [ ] **Step 4.1.1:** Read back repository and Project roles separately. Verify private visibility and that only the selected CODEOWNERS principals plus unavoidable organization owners have access.
  2. [ ] **Step 4.1.2:** Confirm existing public feedback forms and chooser remain unchanged; confirm no public Project, mirror, public form, or automatic feedback promotion was introduced.
  3. [ ] **Step 4.1.3:** Verify the new forms are available only in the private repository and that public/unauthenticated observation does not expose the repository or Project where such a check is available.
- [ ] **Task 4.2: Verify hierarchy and completion guidance**
  1. [ ] **Step 4.2.1:** Read back Project links, fields, views, filters, and automation; confirm the delivery view excludes Epics without unintentionally excluding PBIs or Bugs.
  2. [ ] **Step 4.2.2:** Review the documented negative case: a cancelled or deferred child is not proof of delivery, and an Epic is not accepted solely because all children are closed or progress is complete.
  3. [ ] **Step 4.2.3:** Record any unavailable role test, acceptance-owner decision, content-integration limitation, or feature limitation without presenting it as a pass.

**Dependencies:** Work Items 1–3 and verified exact-ADR sign-off/recording. No real test issue or public submission is required.

**Acceptance:** Evidence supports the private access boundary, forms and Project are available to the intended accounts, public feedback remains separate, and the workflow guidance does not overstate automation, progress, or acceptance.

**Exit gate:** All applicable checks pass with observed evidence. If role-level verification or default-branch availability is unavailable, do not claim the corresponding behavior; keep the affected acceptance unmet and record the precise follow-up.

**Validation:** Use read-only settings and content inspection. Do not create synthetic issues, change real issue state, invite test users, or use credentials for another account. Documented GitHub capabilities alone do not prove this configuration.

**Commit plan:**
- **Strategy reference:** G1.
- **Normal post-validation boundary:** No local checkpoint; this Work Item produces verification evidence, not source content.
- **Coherent content and purpose:** No local candidate.
- **Combination, deferral or no-commit exception:** No-commit exception for Work Item 4 because evidence belongs in the implementation report and does not justify an empty or unrelated local commit.

## Execution guidance and validation

- **Evidence and assumptions:** Direct predecessor: [Research brief version 2](002-research-brief.md). The engineer clarified that [Research version 1](001-research-brief.md) is the predecessor to version 2; version 2 replaces it while compatible Epic/PBI workflow guidance remains useful. The prior [implementation Plan version 1](001-implementation-plan.md) is explicitly revision-required and is not approved scope. The root `CODEOWNERS` contains `* @martynfewtrell @alexanderfewtrell @mfewtrell-PR`. The user selected the new repository identity, the three access principals, and Admin for Martyn and Alexander. Read for `@mfewtrell-PR` is a least-privilege Plan default, not a separate user-selected role. Research and read-only inventory establish no private target repository or linked private Project was observed; they do not prove inaccessible resources are absent.
- **Execution alignment scans:** No application-code alignment scan is in scope. The operational baseline scan covers the exact new repository, organization-level Project, access lists, forms, and workflow settings; exclude the existing public repository's content except read-only comparison of its current public forms/chooser.
- **Useful checks:** Read-only GitHub settings/API checks for exact resource identity, privacy, base and direct access, Project linkage, fields, views, and automation. Manual YAML form/content and internal-link review; supported GitHub form preview without submission. Public/unauthenticated visibility checks where available. No build/test tooling is evidenced for this GitHub configuration; no build, test issue, or runtime role test was run during planning.
- **Safety and recovery:** Do not create or alter any public issues, change public forms, expose private data, invite additional users, change organization-wide policy, alter broad permissions, or bypass repository rules. If a requested role or private boundary cannot be established, hold only the affected effect. Preserve public feedback as feedback. No destructive changes or cleanup are planned.
- **Questions and handoff:** Before any real Epic is accepted or closed, the engineer must identify the acceptance owner; no such delegation is established by Governance or CODEOWNERS. Name collision, account ineligibility, inherited broad access, unavailable Project rights, or unavailable safe content integration each requires a targeted engineer/administrator resolution for the affected effect.
- **Plan readiness assurance:** RPIR Stage Assurance first found that dependent effects lacked an explicit prerequisite for exact ADR 004 revision 2 sign-off and separate Accepted-status recording. The coordinator added Step 1.1.4 and gated dependent effects on verified recording. RPIR Stage Assurance then rechecked this revised saved candidate and found the prior issue resolved with no remaining material Plan-level finding. This is advisory assurance, not approval or a phase transition. Live GitHub facts remain subject to the checks and hold routes above.

## Identity and lineage

- **Receiving entry and exact subject:** The engineer deliberately invoked RPIR Plan with the physical Research version 2. The engineer clarified that Research 001 precedes and is superseded by Research 002, and selected the new repository identity and access principals during Plan. This clarification resolves the predecessor statement in the Research 002 text for this handoff. ([core entry contract](../rpir-lifecycle-core/SKILL.md#transitions-and-outcome-authority))
- **Subject and Plan version:** Private GitHub work management, Plan version 1; `docs/copilot/009-github-issues-project-management/002-implementation-plan.md`.
- **Direct predecessor:** [Research brief version 2](002-research-brief.md), same folder. [Research brief version 1](001-research-brief.md) is its predecessor and compatible context. The prior [Plan version 1](001-implementation-plan.md) is revision-required, not approved for implementation.
- **Provenance:** Direct engineer invocation and clarifications in this Plan session; the physical Research records are in the verified `docs/copilot/009-github-issues-project-management` folder.
- **Chat/session provenance (optional):** Client: not exposed; session identifier: `9d04b647-5637-4f3b-81e0-abc6f88c15c9`; session-store-relative folder locator: not exposed.
- **Physical output:** The numbered same-folder Plan and direct ADR 004 revision 2 are saved and fully read back; their identities, substantive content, and direct links were verified.
- **Authority:** A later deliberate RPIR Implement request with this inspected Plan is required for delivery and signs off only the exact bound Proposed ADR snapshot. Before dependent effects, the Implement coordinator must separately record and verify ADR 004 revision 2 as Accepted with actual date and agreement evidence. The request authorizes only the bounded Work Items and G1 effects above, subject to all listed preflight conditions. It does not authorize public visibility, additional access grants, organization-wide setting changes, branch-rule bypass, or a phase-record checkpoint.
