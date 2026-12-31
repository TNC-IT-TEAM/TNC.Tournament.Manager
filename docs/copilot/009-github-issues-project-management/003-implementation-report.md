---
description: "Implementation report for private GitHub work management"
---

# Implementation report: Private GitHub work management

**Report state:** `Interim`

## Delivered outcome and progress

- **Approved outcome:** [Implementation Plan version 1](002-implementation-plan.md), with direct predecessor [Research brief version 2](002-research-brief.md), received a deliberate RPIR Implement natural-language invocation in this session.
- **Actual files and behavior:** ADR 004 revision 2 was updated to Accepted with the 31 December 2026 decision date and invocation evidence. The exact private repository `TNC-IT-TEAM/TNC.Tournament.Manager.Project` exists with issues enabled and `main` as its default branch. Repository Admin is confirmed for `@alexanderfewtrell` and `@MartynFewtrell`. Private organization Project 4, `TNC.Tournament.Manager.Project`, is created and linked to the repository; it is private and has a Priority field plus parent/progress fields. The private repository's `main` branch contains Epic, PBI, and Bug YAML issue forms and `WORKFLOW.md`.
- **Remaining Plan work:** Work Items 1, 2, and 4 remain incomplete. Work Item 1 cannot grant `@mfewtrell-PR` Read because GitHub returned a seat-limit validation failure. Work Item 2 cannot complete Project role grants or the required Status and view baseline because Project collaborator mutation and view configuration are unavailable through the exposed GitHub CLI/API schema. Work Item 4 is unmet until repository and Project role readback, public/private separation, and Project view limitations are resolved.
- **Plan marker tracking:** Step 1.1.1, Step 1.1.4, Step 1.2.1, and Step 1.2.3 are checked. Step 2.1.1 and Step 2.2.1 are checked. Work Item 3, both its Tasks, and all of its Steps are checked. The remaining Work Item 1, 2, and 4 markers are not checked. Marker saves are preserved in the working Plan and read back.
- **Corrections:** No implementation correction was required for the private repository or forms. The initial Read grant failed because the target account requires a paid seat; no substitute account or organization-wide change was made.
- **Architectural choice coverage and ADR evidence:** [ADR 004 revision 2](../../adr/004-github-project-access-boundary.md), sections `Private authoritative work and access boundary` and `Private forms and workflow`, remains the exact bound choice. The private repository and Project boundary, public feedback deferral, and private forms match the Plan. A selected Project access grant cannot be recorded as complete while the `mfewtrell-PR` Read grant and Project role mutation remain blocked.
- **ADR sign-off and persistence:** The deliberate Implement invocation qualified under the policy effective in this pass and bound only ADR 004 revision 2. The coordinator changed only Status, Decision date, and Agreement evidence, preserved the decision text and history, saved the file, and fully read back the Accepted postimage. The exact snapshot remained substantively unchanged.

## Validation

| State | Actual evidence and consequence |
| --- | --- |
| Performed | Repository identity and private visibility read back as `TNC-IT-TEAM/TNC.Tournament.Manager.Project`, private. Issues are enabled and `main` is the reported default branch. |
| Performed | Repository permissions read back: `@alexanderfewtrell` and `@MartynFewtrell` have `admin`; `@mfewtrell-PR` has `none`. |
| Performed | Project 4 read back as private and linked to the target repository. Existing Status options are Todo, In Progress, and Done; Priority options are High, Normal, and Low. |
| Performed | Epic, PBI, and Bug form files plus `WORKFLOW.md` were read back from private `main`; the public forms and chooser were not changed in this worktree. |
| Failed | Read grant for `@mfewtrell-PR` failed with HTTP 422 `seat_limit`; the account remains without repository access and Work Item 1's Read acceptance is unmet. |
| Unavailable | Project role grant mutation and view/status-configuration controls were unavailable in the exposed CLI/API schema. Work Items 2 and 4 cannot complete the requested Project access and view acceptance in this pass. |
| Unavailable | Form preview and unauthenticated public visibility checks were not available through an authenticated local tool route. These checks remain required for full Work Item 4 acceptance. |
| Not run | No real issues, synthetic test issues, public submissions, or issue-state changes were created. This is a planned exclusion, not a validation gap in that state. |

## Execution and review evidence

- **Commands, if any:** GitHub CLI and REST/GraphQL read and mutation calls ran against the `TNC-IT-TEAM` organization in PowerShell. External effects observed: private repository creation, repository Admin grants, private Project creation/linking, Priority field creation, and four private `main` file commits. No local G1 candidate was staged or committed.
- **Planned-versus-actual checkpoint accounting:** G1 was inspected and remained in effect: no local checkpoint candidate exists in this public-repository worktree. Work Item boundaries 1, 2, and 4 require no local commit because they change remote state or verification evidence. Work Item 3 had no G1 commit authority in the public worktree; private content was delivered through the target repository's contents API in four commits. No local checkpoint, push, branch operation, or public-repository private-content commit occurred.
- **Independent review:** Fresh independent Review is not offered while this report remains Interim. Resume should resolve the seat-limit and Project configuration capabilities, then finalize a new report state only after the exact Plan gate evidence supports it.

## Identity, direct lineage and next action

- **Receiving entry:** RPIR Implement was invoked by the engineer through a retained natural-language request with the physical Implementation Plan version 1 and exact subject, frozen in this pass. The direct predecessor is [Research brief version 2](002-research-brief.md).
- **This report:** Implementation report for Private GitHub work management, implementation pass 3, saved at `docs/copilot/009-github-issues-project-management/003-implementation-report.md`.
- **Plan and predecessors:** [Implementation Plan version 1](002-implementation-plan.md); direct [Research brief version 2](002-research-brief.md); compatible [Research brief version 1](001-research-brief.md). The earlier Plan and its public-work direction remain revision-required and are not this pass's authority.
- **Physical outcome and provenance:** The local Plan and ADR preimages were read back and changed without overwriting substantive Plan or ADR content. The report was saved in the verified same-folder lifecycle directory. Remote private-repository and Project effects were read back through GitHub APIs.
- **Chat/session provenance (optional):** Client: `not exposed`; session identifier: `9d04b647-5637-4f3b-81e0-abc6f88c15c9`; session-store-relative folder locator: `not exposed`.
- **Next action:** Resume with an authorized route to purchase or allocate one organization seat for `@mfewtrell-PR`, and an exposed/authorized Project role/view configuration mechanism. Do not substitute a different repository, account, or public exposure.
