# Implementation plan: GitHub project management

> **Revision required — not ready for implementation.** On 31 December 2026 the engineer clarified that the public may submit feedback issues and read work items, but must not create or alter work items in any way. The approach below does not establish that boundary: public users may interact with public issues, and relabelling a public user's feedback leaves that user as its author. The earlier acceptance of official classification by labels does not resolve this stricter requirement. Further targeted Research is needed before revising the affected approach and seeking a fresh readiness assessment. Do not implement this version as written.

## Outcome and boundaries

Provide a public, read-only GitHub Project linked to this repository, with a usable delivery board and maintainer-authored Epic, product backlog item (PBI) and Bug prompts. Preserve the existing public feedback routes. Official Epics and PBIs are issues classified by authorised users with `epic` and `pbi` labels, not merely by their text.

The engineer clarified that issue contents may be public, accepted that members of the public can submit similar text but cannot thereby create *official* work, and selected labels. The engineer also requested maintainer-only templates for all three kinds. Deliver this as publicly readable Markdown prompts used through GitHub's maintainer-only blank-issue chooser, not public chooser forms. This limits the intended creation route; it does not hide prompts, enforce required inputs, or prevent users from copying text. GitHub allows Triage users to apply labels; the classification boundary trusts authorised label setters and automation. Public Project readers must not be granted edit access.

### Approach and scope

- **Repository:** Add three copyable prompts and concise maintainer guidance in discoverable repository documentation. Preserve `.github/ISSUE_TEMPLATE/` forms, its `blank_issues_enabled: false` setting, privacy warnings and private vulnerability reporting route. Keep feature feedback distinct from accepted work. No existing bug template was found; create a Bug prompt.
- **Project:** Create or, only if a suitable existing Project is positively identified, configure one organisation-owned GitHub Project and link it to `TNC-IT-TEAM/TNC.Tournament.Manager`. Use GitHub's native labels, sub-issues, fields and views; the Project is hosted by GitHub, not stored as a board in the repository. Do not create a duplicate if an appropriate Project already exists.
- **Baseline:** Use Backlog, Ready, In progress, In review, Done and Not planned statuses; High, Normal and Low priority; backlog table, delivery board excluding epics, and epics table. Expose relevant assignee, parent and child-progress information where supported. No invented dates, separate duplicate parent field, custom integration, status synchronisation or automatic epic closure. Manual transitions and acceptance are team conventions, not enforced gates.
- **Not in scope:** Creating a real delivery backlog, changing application code, changing contribution policy, modifying existing public issue forms or requiring organisation-wide custom issue types. Do not create test issues, delete or alter existing issues, change repository-wide issue access, push, merge, or open a pull request under this Plan. Obtain separate authorisation for any such effects.
- **External effects:** The qualifying Implement request authorises the bounded GitHub effects above: create or reuse and configure one linked Project, set its visibility and access within this boundary, and create or reuse the `epic` and `pbi` labels. Read back each change. No broader organisation settings, invitations, access grants to additional people or unrelated Project changes are authorised. If necessary permissions or a safe supported operation are unavailable, hold the affected effect, report it and seek the appropriate administrator or engineer decision.

### Architectural decisions

[ADR 004](../../adr/004-github-project-access-boundary.md), initial draft dated 31 December 2026, **Proposed**, sections **Official work classification and prompts** and **Project visibility and editing**, covers the new GitHub trust and public-access boundary. The engineer accepted the official-classification distinction and public read-only Project, and selected labels; exact Proposed ADR agreement and separate recording remain pending. Work Items 1–3 are affected as specified in the ADR. Implement must inspect that exact snapshot and record the qualifying sign-off under the applicable lifecycle rule before dependent effects. The application-specific [ADR 002](../../adr/002-administration-and-public-view.md) does not cover this decision. Research's routine-only conclusion predates the new explicit access boundary.

The Research recommendations for YAML forms are superseded by the selected access approach; the use of prompts cannot provide form validation. The suggested field and view names above are planning defaults within the selected native workflow, not independently established live GitHub settings.

### Local Git checkpoint strategy: G1

The deliberate Implement request with this inspected Plan is the engineer's explicit approval and commit request for the following covered local checkpoints. It does not authorise a Plan or Research phase-record checkpoint.

- **Target:** This `TNC-IT-TEAM/TNC.Tournament.Manager` worktree and its active branch `alexanderfewtrell-expert-barnacle`; revalidate identity and branch at execution. Do not switch branches or use another checkout.
- **Scope:** Only coherent, validated implementation changes to the three prompts and directly related workflow documentation and eligible existing Plan markers or signed ADR metadata when appropriate. Stage literal owned paths and append local commits only. Respect the required Copilot co-author trailer and actual local identity/signing policy.
- **Exclusions:** Unrelated user work, ignored or explicitly local-only files, unapproved Research or working Plan substance, secrets, broad staging, remote pushes, PRs, branch operations, history rewrites and cleanup. Live Project state is not a Git commit candidate.
- **Executor and validation:** RPIR Script Runner alone performs checkpoint Git effects on a coordinator-provided literal candidate, after candidate-specific validation and staged-snapshot inspection. Check effective hooks, filters, fsmonitor, signing and other helpers before each relevant command; unknown, source-mutating, networked or incompatible helper effects hold that Git action. Never bypass required controls.
- **Observed baseline:** A read-only Runner inspection found one untracked entry, configured fsmonitor, untracked cache and LFS filters, no active default hook or configured `core.hooksPath` or `commit.gpgsign`; this is not a guarantee of later state or helper compatibility. Preserve unrelated work and revalidate the index, ownership, repository operation state and candidate. Material scope, branch, permission or helper changes require reassessment; the engineer may revoke the strategy.

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [ ] Work Item 1 | Verify prerequisites and configure a public, read-only linked Project and trusted labels | ADR 004 and the selected classification boundary; actual Project configuration and effective access verified |
| [ ] Work Item 2 | Supply Epic, PBI and Bug prompts and workflow guidance in the repository | Research v1, qualified by the selected maintainer blank-issue route; all three usable without changing public intake |
| [ ] Work Item 3 | Verify the combined workflow and hand over evidence and release limitations | Research readiness/completion rules and ADR 004; no unverified enforcement or published-availability claims |

## Detailed work items

### Work Item 1: Configure the Project and official labels

- [ ] **Task 1.1: Establish the safe live baseline**
  1. [ ] **Step 1.1.1:** Inspect current repository visibility, default branch, chooser, labels, public forms, effective label-setting roles and relevant automation. Recheck existing linked and owner Projects, their identity and ownership, and avoid reusing an unrelated Project.
  2. [ ] **Step 1.1.2:** Inspect organisation permission to create and link Projects, plan/feature availability, Project visibility restrictions, effective access including base roles and owner privileges, and supported control surfaces. Identify the authorised operator if the current account cannot perform an effect. Do not change unrelated access or settings.
  3. [ ] **Step 1.1.3:** Before changing Project configuration or visibility, inspect its built-in workflows and the potential effects of each proposed change, including defaults on a newly created Project. Hold affected changes if automation effects are unknown or unsafe. Before making an existing Project public, inspect its items and metadata for suitability for public exposure; hold publication if suitability is uncertain and ask the engineer for direction.
- [ ] **Task 1.2: Create or configure the bounded live setup**
  1. [ ] **Step 1.2.1:** Reuse or create `epic` and `pbi` labels without repurposing existing labels with conflicting meanings. Ensure public intake forms and automation do not automatically confer those labels.
  2. [ ] **Step 1.2.2:** Create or reuse one suitable organisation Project, link it to this repository, configure the stated statuses, priority and three views, and make it publicly readable without public write access. Document its actual URL, owner, effective access and deviations that need an engineer decision.
  3. [ ] **Step 1.2.3:** Using the pre-change workflow inspection, ensure auto-add, issue-status synchronisation and automatic state transitions are disabled for the selected Project. Do not make a cancelled issue appear delivered. If an existing Project depends on any such workflow, hold its reuse and seek engineer direction rather than disabling an unrelated workflow or retaining it against this baseline.

**Dependencies:** Exact ADR sign-off and recording before dependent effects. A Project creation permission cannot be inferred from repository admin access. A conflicting existing Project, label, workflow or access grant requires inspection and an engineer decision rather than destructive replacement.

**Acceptance:** One intended linked Project has the baseline fields and views, is public-readable with no public edit grant, and `epic`/`pbi` labels distinguish official classification under the recorded trusted-role convention. Existing public intake remains unchanged. If Project capability, permissions or effective access cannot be established, the affected acceptance remains unmet.

**Exit gate:** Establish the pre-change automation effects and, for an existing Project, suitability of items and metadata before publication. Read back actual label identities, Project link, visibility, role configuration, statuses, fields, views, filters and relevant workflow settings; confirm they match acceptance and record the Project URL and evidence. Recheck access after configuration. Permission or capability failures are failed/unavailable, not successful setup.

**Validation:** Use authorised read-only GitHub UI/API observations after each live change; check that a non-writer public view is read-only where an appropriately scoped account is available. If role-based verification is unavailable, record the unverified boundary and hold the affected gate; do not create an account or simulate permission by changing grants. Documented GitHub role behaviour alone does not establish this Project's effective grants.

**Residual factual unknown:** Organisation Project-creation rights, actual public-visibility settings, effective label/Project permissions and supported view operations were not exposed in planning. Before mutations, inspect these and test operation availability without changing unrelated state. If available, proceed within the selected baseline; if unavailable or denied, hold only the affected effect and ask the engineer or authorised administrator. Independent prompt drafting may continue. Actual cancellation status behaviour must be checked without modifying real issues; if a safe observation is unavailable, leave that gate unmet.

**Commit plan:** G1. The Project and labels are remote state, not Git candidates. At the post-validation boundary record their actual configuration evidence; there is no commit for this item because it produces no repository content. Record signed ADR metadata under its separate coordinator-only effect; consider it for an eligible later coherent checkpoint only if candidate rules permit.

### Work Item 2: Create prompts and document the workflow

- [ ] **Task 2.1: Author three copyable prompts outside the issue chooser**
  1. [ ] **Step 2.1.1:** Create an Epic prompt covering outcome/value, in-scope and out-of-scope work, observable acceptance, optional dependencies/references and later completion evidence.
  2. [ ] **Step 2.1.2:** Create a PBI prompt covering desired result, scope/exclusions, verifiable acceptance criteria, verification, optional parent/dependencies/notes and later completion evidence.
  3. [ ] **Step 2.1.3:** Create a Bug prompt covering expected and actual behaviour, reproduction, environment/version, impact, sanitised evidence, fix acceptance and regression verification.
- [ ] **Task 2.2: Explain the selected workflow**
  1. [ ] **Step 2.2.1:** Document where to find and copy each prompt, the maintainer-only blank issue route, application of labels, how to add existing PBIs as native sub-issues, optional bug parentage and the distinction between public submissions and official classification.
  2. [ ] **Step 2.2.2:** Explain Project views, priorities, the one-active-PBI convention, readiness, dependencies, completion evidence, manual epic acceptance and disposition of cancelled or deferred scope. Reference existing requirement IDs and PR evidence where useful. Do not infer an acceptance delegate from an assignee; identify the owner with the engineer before naming one.
  3. [ ] **Step 2.2.3:** Keep public-data and vulnerability-reporting guidance clear. Explain that prompts are public, Markdown fields are not enforced, Triage can apply labels, and public issue interactions remain governed by repository permissions.

**Dependencies:** Uses the ADR's selected access boundary. Documentation may be drafted independently of unavailable Project creation; use the actual Project URL only after verified creation, without inventing one.

**Acceptance:** Three distinct copyable prompts and clear workflow guidance cover the fields above. No new public chooser form is introduced, and existing chooser configuration, security route and feedback forms are preserved. No existing policy is changed. Acceptance responsibility is either identified by the engineer or left explicitly unresolved without invented delegation.

**Exit gate:** Inspect all prompts and guidance against the field and negative-case requirements above, verify internal links and compare the existing chooser/forms to the preimage. Verify no prompt file is registered as a public chooser template. Any broken link, omitted required prompt content or unintentional change fails the gate.

**Validation:** Use existing repository documentation/link checks if present and applicable; otherwise perform a documented manual content and link inspection. Copy each prompt into a local text buffer or equivalent non-submitting preview and verify its structure; do not submit test issues. Local files do not establish availability on the default branch.

**Commit plan:** G1. After this item's validation, checkpoint the coherent prompts and directly related guidance together, including eligible associated metadata only if the staged candidate and policy support it. Consider an earlier coherent validated Task if useful; do not split incomplete dependent prompts from the instructions needed to use them.

### Work Item 3: Verify the integrated workflow and hand over

- [ ] **Task 3.1: Check integration and permissions**
  1. [ ] **Step 3.1.1:** Compare the Project's real view filters against the label strategy: official epics appear in the epic view, and the delivery board excludes epic cards without unintentionally excluding intended PBI or bug work. Confirm parent/progress fields where GitHub supports them.
  2. [ ] **Step 3.1.2:** Verify public read-only access and permitted maintainer operations through available authorised read-only observations. Review labels, public forms and automation for untrusted automatic official classification. Do not use prompt text, title or a child-progress percentage as proof of official status or acceptance.
  3. [ ] **Step 3.1.3:** Check the documented negative scenario: a cancelled child is not proof of delivery, and the epic remains unaccepted until retained work and the combined outcome are accepted with deferred scope recorded.
- [ ] **Task 3.2: Record actual delivery and limitations**
  1. [ ] **Step 3.2.1:** Report the live Project URL, labels, observed configuration, role and workflow evidence, unverified permissions, prompt paths, all checks and checkpoint dispositions. Do not claim a public Project, working role boundary or published templates without evidence.
  2. [ ] **Step 3.2.2:** Explain that repository prompts become available on the default branch only after the engineer's separately authorised integration. After integration, an authorised operator should inspect the chooser and prompts and verify maintainer and public access with suitable roles; synthetic public submissions require separate approval.

**Dependencies:** Work Items 1 and 2. If the engineer has not named an acceptance owner, report that gap rather than equating item closure with acceptance.

**Acceptance:** The observed Project and local prompts jointly support the selected workflow and the cancellation counterexample. Access is supported by actual effective-permission evidence; public imitation of issue text is explicitly acknowledged. Repository publication and real-role tests are reported separately from local completion and live configuration.

**Exit gate:** All applicable checks above pass with evidence; access, filter or cancellation uncertainties affecting the claimed outcome leave this item incomplete. The post-integration check is an external follow-up, not a claim that publication occurred. If unavailable, identify the exact operator, observation and expected result; do not perform a push or merge under this Plan.

**Validation:** Read back Project settings and views, inspect prompts and existing forms, and walk through representative examples without submitting or modifying issues. A live role test or public synthetic issue requires an appropriately authorised account and separate authorisation for mutations; if those are unavailable, state what remains unverified and do not infer a pass.

**Commit plan:** G1. At the post-validation boundary, checkpoint any owned, validated workflow documentation corrections that form a coherent candidate; if no repository changes remain, record **Skipped — no eligible changes**. Live verification evidence belongs in the implementation report and does not justify an empty commit.

## Execution guidance and validation

- **Evidence:** [Research v1](001-research-brief.md) and [ADR 004](../../adr/004-github-project-access-boundary.md). A planning-time read-only GitHub inspection found this repository public, default branch `main`, Issues enabled, three published forms and no bug form; `Bug`, `Feature` and `Task` issue types exist. No repository-linked Project was visible; organisation Project creation rights and inherited interaction restrictions were not established. Recheck mutable facts before effects.
- **Alignment scan:** Inspect active `.github/ISSUE_TEMPLATE/`, `.github` automation, chosen prompt/guidance paths, Project access/settings and linked views for accidental official labelling or conflicting access. Historical lifecycle records are evidence, not rewrite targets. Finish when all active relevant surfaces have been assessed and findings resolved or explicitly reported.
- **Safety:** No live changes occur during planning. Read back each permitted implementation effect before another dependent mutation. If a call fails or times out, inspect actual state before any retry; do not duplicate Projects or labels. Never widen repository or Project permissions to make verification easier. Report partial remote configuration and its concrete recovery route; do not delete existing resources as cleanup.
- **Acceptance responsibility:** The engineer must identify who accepts outcomes before a named delegation is documented. This does not authorise changing governance or assigning acceptance to the issue assignee.
- **Plan readiness assurance:** RPIR Stage Assurance assessed the earlier version 1 and the initial Proposed ADR 004 snapshot. Its findings on publication, automation and status synchronisation were reconciled in that earlier version. The engineer's later, stricter public-read-only clarification was not assessed and invalidates the earlier readiness conclusion. A revised substantive Plan and ADR need fresh independent assurance; the earlier assessment is neither approval nor a phase transition.

## Identity and lineage

- **Receiving entry:** RPIR Plan coordinator; the engineer deliberately invoked `rpir-plan` with the attached Research brief and requested a Project and Epic/PBI templates. The physical same-folder brief was independently inspected in full as version 1. The engineer subsequently corrected that no Bug form exists, requested a Bug prompt and restricted creation, accepted public reading plus official maintainer classification, and selected labels.
- **Subject and Plan version:** GitHub project management, version 1; `docs/copilot/009-github-issues-project-management/001-implementation-plan.md`.
- **Direct predecessor:** [Research brief version 1](001-research-brief.md), same folder. Original Research request was a deliberate engineer request in the Research session; the attached brief was independently matched to the physical record.
- **Physical output:** This Plan and the initial Proposed ADR 004 were saved and read back at their stated paths; their direct links were inspected. Their saves do not constitute approval, Git checkpoints or implementation.
- **Authority:** The present draft conflicts with the later clarification and is not ready for an Implement handoff. After targeted Research and revision, a later deliberate engineer invocation of RPIR Implement with the inspected revised Plan is required for delivery and any covered checkpoints. No ADR sign-off or implementation is authorised by this clarification.
