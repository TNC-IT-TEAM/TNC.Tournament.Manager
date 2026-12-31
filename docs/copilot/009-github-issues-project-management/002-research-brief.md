# Research brief: Private GitHub work management

## Answer and scope

**A private GitHub repository and private Project support the selected direction in principle.** Keep official Epics, product backlog items (PBIs) and Bugs as issues in a private repository owned by `TNC-IT-TEAM`. Use native sub-issues to connect work and a private Project board for authorised users. The existing public repository remains the place for public feedback; a submission becomes official work only after the engineer decides to take it on.

The engineer clarified that public users must not create or alter official work items. They may submit feedback, but the public view of work is **deferred for the moment**. A private Project is visible to authorised users, not the general public. This brief does not recommend publishing private work now or select a future public-view format.

For example, a member of the public can submit a feature request in the existing repository. If the engineer decides to take it on, an authorised user can create a **new private PBI**, with its own acceptance criteria, and add it beneath a private Epic. The public feedback issue remains feedback; it is not automatically converted into work. A private Bug can likewise be standalone or linked to an Epic.

The documented GitHub mechanisms support this approach, but no private repository or Project was created or tested. Organisation Project-creation permissions, exact effective access and the identity of the private repository remain to be verified. No delivery, access grant, publication or change to the existing public forms is authorised by this Research brief.

## Intent and provenance

The engineer deliberately invoked `rpir-research` in the RPIR Research role, asking for research based on the preceding discussion. After the readback — public feedback remains available, but official work cannot be created or altered by the public — the engineer answered **“yes”**. The engineer then selected private Epics, PBIs and Bugs, manually updated public information, and the original Research fields as a starting point for that information. The engineer subsequently said **“forget the public view for the moment”**; the public view, its format, fields and update process are therefore deferred, not approved for delivery here.

The engineer selected `TNC-IT-TEAM` as owner of the private repository and clarified that authorised users should see the Project board but the general public should not. The earlier recommendation of a public Project and public official issues in [Research version 1](001-research-brief.md) no longer matches this boundary. Its workflow advice on Epics, PBIs, templates and acceptance remains relevant where compatible.

The initial hypothesis that a separate read-only representation might satisfy public visibility was explored; the engineer deferred that representation. Research therefore retains the private-work objective without prescribing a public mirror.

## Evidence and reasoning

| Observation | Evidence | Relevance and limit |
| --- | --- | --- |
| The public repository has feature, documentation and question forms. Its feature form says feedback is not a commitment; the chooser disables blank issues and directs vulnerability reports to a private route. | [Feature request](../../../.github/ISSUE_TEMPLATE/feature-request.yml), [chooser](../../../.github/ISSUE_TEMPLATE/config.yml), [security policy](../../../SECURITY.md) | These routes can remain distinct from private official work. The chooser is not an access boundary for individual public issues. |
| Labels and a read-only public Project do not make underlying public issues non-interactive. Issue authors retain control over aspects of their own issues; GitHub also documents public conversation interactions. | [Repository roles][roles], [Project access][project-access], [locking conversations][locking] | Relabelling a public feedback issue is not sufficient to establish the selected boundary. Locking an existing conversation has limits and does not establish an atomic create-and-lock mechanism. |
| Private repositories restrict issue access to authorised users. Project access and repository access are separate; a public Project does not make private-repository items visible to unauthorised viewers. | [Repository visibility][repo-visibility], [Project visibility][project-visibility], [Project access][project-access] | A private repository plus private Project is a supported native mechanism, subject to actual effective repository and Project grants. Organisation owners retain administrative access. |
| GitHub supports native issue-to-issue sub-issues and Project parent/progress fields. | [Adding sub-issues][sub-issues], [Parent and progress fields][progress] | Private Epics and PBIs can use the original two-level workflow without a duplicate manual child checklist. Progress is not proof of acceptance or delivery of cancelled work. |
| Issue forms live in a repository and are available from its default branch. GitHub describes issue forms as public preview. | [Issue templates][templates], [Issue-form syntax][forms] | Separate Epic, PBI and Bug forms can guide authorised users in the private repository. Repository permissions, not the form, enforce access. |
| Read-only inspection found the current repository public with `main` as default, three public forms and no accessible linked Project. The organisation reports private-repository creation enabled for members; the viewer can create repositories. | RPIR Script Runner read-only GitHub metadata inspection, 31 December 2026 | This is point-in-time evidence, not proof that a particular creation or private Project operation will succeed. Project-creation rights and effective organisation base access remain unverified. |
| The current public repository's active `main` ruleset requires a pull request, one approval and code-owner review. GitHub Pages is disabled. | RPIR Script Runner read-only metadata and ruleset inspection, 31 December 2026 | These are current observations, not a selection of a publication mechanism. A public view is deferred. |
| Governance reserves project-direction authority to Alexander Fewtrell. The privacy notice is interim and says issues and comments in the public repository are public. | [Governance](../../../GOVERNANCE.md), [Privacy](../../../PRIVACY.md), [Contributing](../../../CONTRIBUTING.md) | Do not infer a delivery-acceptance delegate, publish private content by default, or change contribution policy. |

### Workflow and trade-offs

The native private issue model retains the original Research's useful distinction between a bounded Epic outcome and independently verifiable PBIs. The original proposed fields and readiness/completion guidance remain useful for the **private** board and templates: Backlog, Ready, In progress, In review, Done and Not planned; a small priority scale; manual acceptance; and explicit disposition of cancelled or deferred scope. These are Research recommendations, not new engineer-selected configuration details.

The engineer previously selected `epic` and `pbi` labels. They remain a reasonable low-administration classification choice for the private repository unless the engineer changes that direction; labels do not establish the access boundary. A native Bug type may already exist at organisation level, but its effective availability and assignment must be inspected. Creating custom organisation-wide issue types is an alternative requiring additional administrative authority and was not selected.

The repository and Project access lists must be considered separately. Trusted users, organisation owners, base roles, authorised apps and automation may have access beyond a casually named “maintainer” group. Public users must not receive effective access to official items. A private Project alone does not grant users access to private-repository issues; both access paths must be configured and verified.

No automatic promotion of feedback is recommended. When copying useful information into private work, avoid unnecessarily exposing personal information or vulnerability details. Links and references have different visibility and backlink behaviour; verify the exact effect before establishing a cross-repository reference. GitHub documents that ordinary references can create backlinks ([reference behaviour][references]). The engineer's decision to take on feedback remains separate from a form submission or an issue label.

## ADR inputs and remaining gaps

### Private authoritative work and access boundary

- **Driver:** Preserve public feedback while preventing public creation or alteration of official work.
- **Selected direction:** Private `TNC-IT-TEAM` repository for Epic, PBI and Bug issues, with a Project board visible to authorised users and not the general public. Retain the current public feedback route.
- **Mechanism and evidence:** GitHub's documented private repository, private Project, issue forms and sub-issue capabilities support this model in principle. A maintainer-created private issue represents accepted work rather than reclassifying the public author's issue.
- **Alternatives and trade-offs:** A shared public repository with labels and a public read-only Project is simpler but does not stop public interaction with underlying issues. A separate public issue repository with conversation locks may preserve public visibility, but documented locking applies to existing conversations and does not establish an atomic, comprehensive boundary; it is not selected. A separate public projection could later expose reviewed information but introduces disclosure and update costs and is deferred.
- **Conditions and likely affected work:** A suitable private repository and Project, permission configuration, issue forms, board setup, feedback triage guidance and access verification. Check existing resources before creation and do not infer permissions or invite users. Research does not select a repository name or grant creation authority.
- **Existing ADR evidence:** [ADR 004](../../adr/004-github-project-access-boundary.md) is **Proposed** and explicitly marked revision required. It describes the earlier public-work boundary and does not cover the new selection. Plan must reconcile the selected private boundary with an inspected, appropriately revised or replacement Proposed ADR; no sign-off is recorded here.

### Public visibility

- **Actual direction:** Deferred for the moment. Earlier discussion of a manually updated view and the original Project fields is context for later consideration, not authorisation to publish.
- **Alternatives:** A manually reviewed public Markdown snapshot is technically plausible but may be stale and could disclose private titles, assignees or other context. A separate public Project may offer a board presentation, but public draft-item behaviour and hierarchy were not established. Automatic publication adds credentials, event coverage and disclosure risks. None is selected for current delivery.
- **Consequence and route:** Do not create a public view or assume private issue data will be publicly visible. Revisit the format, authorised fields, privacy implications, ownership and refresh expectations only when the engineer reopens that scope.

### Remaining facts and decisions

- **Effective access and feature availability:** Official GitHub documentation supports private repositories, Projects and native sub-issues. Planning-time metadata reports that organisation members may create private repositories and that the viewer can create repositories; private Project creation, effective base roles, permissions, organisation restrictions and actual issue-form availability were not tested. Before any configuration, an authorised read-only settings inspection should establish the target, operator rights and existing resources; verify actual authorised and unauthorised access after permitted setup. Failure or denial holds the affected effect, not independent documentation work.
- **Repository identity and authorised users:** No private repository name or user list was selected. Identify a suitable existing repository or obtain the engineer's direction on a new one and its intended access before creation or grants. Organisation owners and inherited roles need explicit consideration.
- **Acceptance responsibility:** [Governance](../../../GOVERNANCE.md) identifies project-direction authority but does not delegate acceptance of Epic outcomes. Establish the appropriate owner before documenting a specific delegation; do not infer it from assignment.
- **Operational verification:** No live private issue, form, board, sub-issue or role test was run. An appropriately authorised future check should verify issue creation, native hierarchy, board views, permissions and cancellation handling without exposing private data. This tests the supported native mechanism; it is not evidence that the present configuration already works.

## Recommendation and checks

Use the selected private repository and private Project as the authoritative work system; keep public feedback separate and require an explicit decision before creating corresponding private work. Start with separate Epic, PBI and Bug forms and the lightweight private workflow from [Research version 1](001-research-brief.md), qualified by the stricter access boundary. Avoid adding automatic publication, status synchronisation or parent-closing automation without a separate decision and investigation.

This conclusion is supported for delivery planning, subject to the access-dependent checks above. It does not claim that a private repository, Project, templates or permissions have been configured, or that a public view exists.

**Checks performed:** RPIR Codebase Investigator inspected the repository forms, policies, existing brief, Plan and ADR. RPIR Domain and Feasibility Investigators consulted the official GitHub documentation linked above. RPIR Script Runner performed read-only GitHub metadata and local containment/inventory checks. An organisation interaction-limits request returned HTTP 403 for missing scope; inherited restrictions were not established. No build, runtime permission test, issue creation, Project creation or configuration change was performed.

## Identity and next action

- **Subject and version:** Private GitHub work management, version 1; `docs/copilot/009-github-issues-project-management/002-research-brief.md`.
- **Lifecycle and context:** The existing `docs/copilot/009-github-issues-project-management` folder was inspected and reused. This new Research request has no phase predecessor; [Research version 1](001-research-brief.md), the [earlier Plan](001-implementation-plan.md) and [ADR 004](../../adr/004-github-project-access-boundary.md) are context, not approval of the changed boundary. The earlier Plan and ADR are marked revision required.
- **Physical record:** Runner reported the selected numbered path absent on inspection. The brief was saved and fully read back at that path. Saving is not approval, a Git checkpoint or a phase transition.
- **Next manual action:** Select **RPIR Plan** and deliberately request planning with this inspected physical brief and its version. Plan should reconcile the changed scope and ADR coverage, preserve the public-view deferral, and resolve or explicitly constrain access-dependent effects.

[roles]: https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization
[project-access]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-access-to-your-projects
[project-visibility]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-visibility-of-your-projects
[repo-visibility]: https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories
[locking]: https://docs.github.com/en/communities/moderating-comments-and-conversations/locking-conversations
[sub-issues]: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues
[progress]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-parent-issue-and-sub-issue-progress-fields
[templates]: https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository
[forms]: https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms
[references]: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls#avoiding-backlinks-to-linked-references
