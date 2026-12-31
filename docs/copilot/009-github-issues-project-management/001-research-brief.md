# Research brief: GitHub Issues project management

## Answer and scope

**The proposed epic -> PBI model fits GitHub well.** Represent epics and product backlog items (PBIs) as issues connected through native sub-issues. Use GitHub Projects to prioritise and track those issues.

Separate Epic and PBI templates are recommended, but GitHub does not require them. An epic should finish when its agreed outcome is accepted, not simply when every child issue is closed: closed work may have been cancelled rather than delivered.

This brief provides beginner-friendly advice, suggested template content and workflow rules. It does not create issues, implement templates, configure a Project or approve a delivery backlog.

**Provenance and version:** Version 1, recorded on 31 December 2026. The engineer deliberately invoked RPIR Research in this session, asking for internet research into GitHub Issues, epic/PBI relationships and templates. The engineer acknowledged the scope readback with "sounds good", then requested this Markdown document in a `009` folder. No phase predecessor exists.

## Intent and discovery

The engineer's proposed workflow is:

1. Epics describe bounded areas of work.
2. Linked PBIs describe the detailed work.
3. An engineer picks up one PBI at a time.
4. Completing the PBIs completes the epic.

The acknowledged investigation assessed that model against current GitHub capabilities and considered whether a simpler structure would work better. The recommendation retains two levels while qualifying the epic-completion rule. Recommendations below are not engineer-selected configuration decisions.

## Recommended structure

| Concept | GitHub representation | Purpose |
| --- | --- | --- |
| Epic | An issue with linked sub-issues | Describes a bounded outcome requiring several PBIs |
| PBI | An issue linked beneath its epic | Describes one coherent, independently verifiable piece of work |
| Bug | An issue, optionally beneath an epic | Describes unexpected behaviour requiring correction |
| Project | A GitHub Projects board or table | Shows priority, ownership and delivery status across issues |

Native sub-issues provide parent links and progress visibility. Do not maintain a second checklist duplicating the same child issues. GitHub documents up to 100 sub-issues per parent and eight nesting levels; two levels are sufficient for this proposed workflow. Adding sub-issues requires at least triage permission. See [Adding sub-issues][sub-issues] and [Parent issue and sub-issue progress fields][parent-fields].

An illustrative example, grounded in FR-001 and FR-003 in [the project requirements](../../project/requirements.md), is:

- Epic: **Manage tournaments and divisions**
- PBI: **Create and reopen a tournament**
- PBI: **Add divisions to a tournament**
- PBI: **Maintain separate team lists for each division**

This is an example, not an allocated or complete backlog. Keep epics finishable: "Create and manage a tournament" has a clearer endpoint than a permanent bucket called "Tournament features".

### Types, labels, templates and relationships

These mechanisms serve different purposes:

- An **issue type** classifies the item.
- A **template** guides the information supplied.
- A **sub-issue relationship** establishes its parent.
- A **Project status** describes its delivery stage.

GitHub's default issue types include Task, Bug and Feature. An organisation owner can add custom types such as Epic and PBI. Creating those types does not establish parent relationships or completion rules. See [Managing issue types][issue-types].

**Recommendation:** use Epic and PBI types if the organisation owner wants that shared vocabulary. For a lower-administration start, use existing types with `epic` and `pbi` labels instead. Native sub-issues work with either approach. Live account permissions and type configuration remain unverified.

## One lightweight Project

Start with:

**Backlog -> Ready -> In progress -> In review -> Done**

Also include **Not planned**, so rejected or cancelled work is not presented as delivered.

Keep the initial fields small: Status, Priority, Assignee, Issue type, Parent issue and Sub-issue progress. A simple priority scale such as High, Normal and Low is enough initially. Avoid a separate "Epic name" field that duplicates the native parent relationship.

| View | Purpose |
| --- | --- |
| Backlog table | Prioritise PBIs and identify missing information |
| Delivery board | Track active PBIs and bugs, excluding epic cards |
| Epics table | Show overall outcomes and child progress |

Add a roadmap only when useful dates exist. Do not invent deadlines merely to populate it. See [About Projects][projects] and [Projects best practices][best-practices].

**One active PBI per engineer is a team rule, not an enforced GitHub restriction.** Assignees and the delivery board make ownership and exceptions visible. Board column limits provide warnings rather than preventing excess work. Use native blocking relationships for dependencies; they expose blockers but are not an enforced prohibition on starting work. See [Board layout][board] and [Issue dependencies][dependencies].

### Automation: start cautiously

Start with manual transitions and manual epic acceptance. No custom Actions, tokens or third-party tracker are needed for this baseline.

GitHub's built-in Project workflows can move closed items to Done and can close issues when Project status changes. Inspect these settings before use. A closed-as-not-planned issue must not accidentally appear delivered. Do not assume GitHub automatically closes an epic when its children finish.

GitHub also documents issue statuses and optional Project status synchronisation, currently in public preview. Synchronisation can close or reopen issues and is not a prerequisite for this workflow. If adopted later, review matching status names, ownership restrictions and cancellation behaviour first.

An auto-add workflow can reduce administration, but incoming feedback still needs triage. Enabling auto-add does not bulk-import all existing matching issues. The documented GitHub Free allowance is one auto-add workflow.

See [Built-in automations][automations], [Issue statuses][statuses] and [Adding items automatically][auto-add].

## Suggested template contents

**Add separate Epic and PBI templates.** Existing repository templates are YAML issue forms, so continuing that convention is natural. Forms can require information at submission. Markdown templates are simpler but cannot enforce required answers. Neither mechanism proves readiness or acceptance after submission.

Templates are separate from issue types and parent relationships. Their availability depends on reaching the repository's default branch. See [Configuring issue templates][templates] and [Issue form syntax][form-syntax].

### Epic template

Example title: **Manage tournaments and divisions**

| Section | Suggested content |
| --- | --- |
| Outcome and value - required | Who benefits, what changes and why |
| In scope - required | Capabilities included |
| Out of scope - required | Explicit exclusions; "None identified" is acceptable |
| Epic acceptance criteria - required | Observable end-to-end conditions proving success |
| Dependencies and decisions - optional | Blocking work and unresolved product choices |
| References - optional | Relevant requirement IDs, designs or decisions |
| Completion evidence - updated later | Acceptance results and disposition of cancelled or deferred scope |

Maintain the PBI list through native sub-issues rather than a second manual list. The epic owner coordinates scope and acceptance; they need not implement every PBI.

### PBI template

Example title: **Maintain separate team lists for each division**

| Section | Suggested content |
| --- | --- |
| Desired result - required | Specific behaviour or deliverable and its value |
| Scope and exclusions - required | What this issue changes and does not change |
| Acceptance criteria - required | Testable outcomes, including relevant failure and boundary cases |
| Verification approach - required | How those outcomes will be checked |
| Parent epic - optional input | Epic reference or "Standalone"; establish the native parent link separately |
| Dependencies and constraints - optional | Blockers and relevant existing decisions |
| Implementation notes - optional | Helpful context, not compulsory speculative design |
| Completion evidence - updated later | PR, checks, results and relevant documentation changes |

A user-story sentence such as "As an organiser..." is optional. Technical and documentation work should not be forced into that format.

A documented creation route is to create the PBI with its template, then add that existing issue beneath the epic. Do not assume the inline sub-issue dialog provides every template feature.

### Optional Bug template

Capture expected and actual behaviour, minimal reproduction steps, version/environment, impact, sanitised evidence, fix acceptance and regression verification.

A bug can be standalone or a child of an affected epic. Do not create a duplicate PBI solely to represent the same bug.

## Readiness and completion rules

These are recommended team conventions, not GitHub-enforced gates.

### PBI Ready

- Scope is understandable and small enough for one coherent engineering slice.
- Acceptance criteria and verification are clear.
- Necessary product decisions are resolved.
- Blocking work is resolved, or an independently workable boundary is explicit.
- The parent relationship is correct where applicable.

### PBI Done

- Acceptance criteria pass, with evidence.
- Required review and checks are complete.
- Changes are integrated where applicable.
- Relevant documentation is updated.
- No outstanding work is still required by the PBI's agreed scope.

PRs can use `Closes #123` to close a PBI when merged into the repository's default branch. The same keyword does not close the issue when the PR targets another branch. Use automatic closure only when integration genuinely means completion. Otherwise reference the PBI and close it after acceptance.

An ordinary child-PBI PR should not close its epic. See [Linking a pull request to an issue][pr-links].

### Epic Done

1. All retained PBIs are completed and accepted.
2. Cancelled, replaced or deferred PBIs have an agreed scope disposition.
3. The combined outcome passes the epic's acceptance criteria.
4. The epic owner records the result and closes it as completed.

**Counterexample:** three children are closed, but one was cancelled and the combined user workflow fails. The children are no longer open; the epic is nevertheless undelivered.

Closed issues can represent completed, not-planned or duplicate work. Do not treat a progress percentage as proof that all original scope shipped. The inspected progress documentation does not precisely establish how every closing reason contributes to that percentage. See [Closing an issue][closing] and [Issue statuses][statuses].

## Repository fit and evidence

| Repository observation | Source | Implication |
| --- | --- | --- |
| Existing feature-request form captures suggestions, not implementation commitments | `.github/ISSUE_TEMPLATE/feature-request.yml`, especially its introductory notice | Keep feedback intake separate from accepted delivery PBIs |
| Existing forms cover feature requests, documentation corrections and questions | `.github/ISSUE_TEMPLATE/` | Epic and PBI forms would be additions, not replacements for every intake route |
| Requirements have stable IDs and verification information | [Project requirements](../../project/requirements.md) | Reference existing requirements rather than introduce a competing register |
| Existing PR template asks for Summary and Checks/results | `.github/pull_request_template.md` | PBI links would supplement existing evidence reporting |
| Issues and comments are public; security reports have a separate route | [Privacy](../../../PRIVACY.md), [Security](../../../SECURITY.md) and existing forms | Preserve personal-data warnings and private vulnerability reporting |
| External contributions are currently not accepted | [Contributing](../../../CONTRIBUTING.md) | Developer-facing templates do not change the contribution policy |
| Final project-direction authority is documented | [Governance](../../../GOVERNANCE.md) | Do not infer a new acceptance delegation merely from an issue assignee |

**Recommendation:** triage incoming feature suggestions first. Create accepted PBIs only after scope and acceptance criteria are established. Start with two delivery forms, one Project and a manual epic acceptance step.

## ADR inputs and remaining gaps

**Routine workflow disposition:** this advice does not select application topology, runtime dependencies, public software contracts or application data-processing boundaries. No software ADR is indicated by the bounded objective. A custom integration or automation would require separate investigation.

The documented native issue, sub-issue and Project mechanisms support the recommended lightweight approach. Alternatives remain available:

- Labels instead of custom types reduce owner-level administration.
- Markdown instead of YAML forms reduces template complexity but loses required-input validation.
- Status synchronisation can reduce manual reconciliation but introduces preview dependence and bidirectional issue-state effects.
- Custom parent-closing automation adds maintenance and acceptance risks; it is not recommended initially.

Material remaining facts:

- **Live account configuration:** organisation plan, permissions, enabled types, existing Projects, status availability and default branch were not inspected. An authorised read-only settings inspection can establish them before configuration.
- **Published templates:** local files do not establish which templates are currently available on GitHub's default branch.
- **Progress edge cases:** closing-reason effects on displayed child progress remain unverified. Keep explicit acceptance and cancellation records rather than relying on the percentage.
- **Acceptance responsibility:** governance establishes project-direction authority, not a detailed delivery-acceptance delegation. Agree that responsibility before adopting the workflow.

These gaps constrain configuration claims, not the usefulness of the advice. No configuration or custom automation has been approved.

## Research checks and physical outcome

Current official GitHub documentation and bounded repository evidence were investigated by the Domain Investigator and Codebase Investigator. Documentation was accessed during the research on 31 December 2026; it is living documentation, not an immutable version or proof of this account's effective configuration.

No runtime workflow experiment, build or test was run. None was needed to save this advice document. Live GitHub behaviour remains subject to the stated limitations.

The engineer explicitly requested topic prefix `009`; it is not a claim that topics `007` or `008` exist. The existing `docs\copilot` parent was inspected. Script Runner separately verified containment and absence, created only `009-github-issues-project-management`, and confirmed the topic was empty before this record was authored.

**Physical identity:** `docs\copilot\009-github-issues-project-management\001-research-brief.md`, version 1. This record has no predecessor. Saving it does not invoke Plan or approve implementation. Any later Plan request should identify this inspected version and the intended configuration scope.

## Official sources

[sub-issues]: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues
[parent-fields]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-parent-issue-and-sub-issue-progress-fields
[issue-types]: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-types
[projects]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects
[best-practices]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects
[board]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-the-board-layout
[dependencies]: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies
[automations]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations
[statuses]: https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issue-statuses
[auto-add]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/adding-items-automatically
[templates]: https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository
[form-syntax]: https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms
[pr-links]: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue
[closing]: https://docs.github.com/en/issues/tracking-your-work-with-issues/administering-issues/closing-an-issue
