# ADR 004: Private GitHub work-management boundary

> **Revision 2.** This Proposed revision replaces the revision-required initial draft's public-issue and public-Project direction. The initial draft was never Accepted; this revision does not supersede an accepted decision or record sign-off.

## Record metadata

- **Status:** Accepted
- **Substantive version:** Revision 2, 31 December 2026.
- **Authored:** 31 December 2026, RPIR Plan coordinator.
- **Decision date:** 31 December 2026
- **Agreement evidence:** Accepted through the engineer's deliberate RPIR Implement invocation for Private GitHub work management, Plan version 1. The exact invocation binds ADR 004 revision 2. Research brief version 2 records the engineer's selection of private official work and a private Project, with public visibility deferred. During Plan, the engineer selected creation of `TNC-IT-TEAM/TNC.Tournament.Manager.Project`, selected the current repository's CODEOWNERS principals for access, and selected maximum access for `@martynfewtrell` and `@alexanderfewtrell`.
- **Affected systems:** The new private `TNC-IT-TEAM/TNC.Tournament.Manager.Project` repository, one private `TNC-IT-TEAM` organization Project, and the existing public feedback repository.
- **Source revision:** [Research brief, version 2](../copilot/009-github-issues-project-management/002-research-brief.md), with [Research brief version 1](../copilot/009-github-issues-project-management/001-research-brief.md) as its predecessor and compatible workflow context, plus the engineer's direct Plan clarifications.

## Context and problem

The existing public repository accepts public feedback. Public issue forms and public issues do not provide the selected boundary for official work. The engineer selected private Epics, PBIs, and Bugs in a new private repository owned by `TNC-IT-TEAM`, with a private Project for authorized users. Public feedback remains separate; deciding to take up feedback results in a new private PBI with its own acceptance criteria, not conversion or automatic promotion of the public issue.

The new repository name is `TNC-IT-TEAM/TNC.Tournament.Manager.Project`. The root `CODEOWNERS` file in the existing repository contains `* @martynfewtrell @alexanderfewtrell @mfewtrell-PR`. The engineer selected all three for access and selected maximum repository and Project access for `@martynfewtrell` and `@alexanderfewtrell`. The Plan uses Read for `@mfewtrell-PR` as the least-privilege role that satisfies the stated access request; this role remains a Plan default, not an explicit user selection.

No private repository or Project was created or tested during Research. Effective base access, organization restrictions, operator permissions, Project capabilities, and account eligibility remain subject to inspection.

## Decision and conditions

### Private authoritative work and access boundary

- **Selected direction:** Create the exact private repository `TNC-IT-TEAM/TNC.Tournament.Manager.Project` and a private organization-owned Project under `TNC-IT-TEAM`. Official Epics, PBIs, and Bugs belong in the private repository and are connected with native sub-issues. Keep the existing public feedback repository and its forms unchanged.
- **Public feedback and promotion:** Public feedback is not official work. Only after an engineer decides to take up a submission may an authorized user create a new private PBI with its own acceptance criteria. Do not convert or automatically promote public feedback. A public view or mirror is deferred and is not part of this decision.
- **Access direction:** Grant repository Admin and Project Admin to `@martynfewtrell` and `@alexanderfewtrell`. Grant repository Read and Project Read to `@mfewtrell-PR` as the Plan's least-privilege default. Organization owners retain inherent administrative access. Verify direct and inherited access separately for the repository and Project. No other user, team, app, or automation is selected for access.
- **Alternatives and rationale:** Public issues with labels or a public read-only Project do not provide the selected private-work boundary; users may still interact with public issues. A public snapshot could expose private information and is deferred. Separate private resources add setup and access-verification work, but keep official work distinct from public feedback. Native sub-issues avoid duplicate manual parent/child tracking.
- **Conditions:** Verify repository-name availability, operator rights, organization base permissions, account eligibility, Project creation rights, and actual effective grants before dependent effects. Do not change organization-wide settings or broaden access. If policy grants access more broadly than selected, hold the affected effect and ask the engineer or organization administrator. Public/private separation is not proven by a configuration label alone; read back effective access.
- **Affected work:** Plan Work Items 1–4 in [the associated Plan](../copilot/009-github-issues-project-management/002-implementation-plan.md).

### Private forms and workflow

- **Selected direction:** Use separate private Epic, PBI, and Bug issue forms in the new repository, with concise workflow guidance. Carry forward compatible field and completion guidance from Research version 1. Use manual triage and acceptance; do not add automatic feedback promotion, status synchronization, auto-add, or automatic Epic closure.
- **Alternatives and rationale:** Keeping the forms in the existing public repository would expose the private workflow and does not establish the access boundary. Private YAML forms guide authorized users but do not enforce permissions; repository and Project roles do. Native issue types or labels may classify work but do not replace the private access boundary.
- **Conditions:** Use the target repository's supported content-change process and comply with its branch rules. Do not alter the existing public forms or bypass required review. Do not create real test issues. Do not infer an Epic acceptance owner from repository access, CODEOWNERS membership, or issue assignment.
- **Affected work:** Plan Work Items 2–4.

## Consequences

The private repository and Project provide the intended access boundary only if effective repository and Project permissions are both verified. The two named Admins can manage their respective resources; organization owners retain platform administration. The third CODEOWNER receives Read under the Plan's least-privilege default. Any additional users or broader organization access would require a new decision.

Public feedback remains available but does not itself create official private work. Creating a new private PBI after an engineer decision may require copying only necessary, sanitized information. Avoid public references or backlinks that could reveal private titles or content.

Templates and Project progress are workflow aids, not access controls or proof of acceptance. A closed or cancelled child does not prove that the combined Epic outcome was accepted. No acceptance delegation is established here; identify the responsible owner before accepting or closing a real Epic.

## Open items and decision conditions

| Item | Consequence and route | State |
| --- | --- | --- |
| Repository creation and name availability | Confirm exact-name availability, operator rights, and private creation support. On collision or denial, do not reuse another name or resource; seek engineer/administrator direction. | Open |
| Effective repository access | Inspect organization base permissions, owner access, account eligibility, and selected role assignments. Hold if access is broader than selected or cannot be verified; do not change organization-wide settings. | Open |
| Project creation and effective access | Confirm organization Project creation rights, private visibility, base role, role assignments, and repository link. Hold if the boundary cannot be maintained. | Open |
| `@mfewtrell-PR` account eligibility | Verify the account identity/type and ability to receive the selected Read access. If unavailable, do not silently omit or substitute an account; ask the engineer. | Open |
| Private content integration | Inspect the new repository's default branch and rules; use its supported content-change process. If required review or integration cannot be completed, leave forms unpublished and report the needed route. | Open |
| Epic acceptance responsibility | Governance establishes project-direction authority, not delivery-acceptance delegation. Identify the owner before accepting or closing a real Epic; do not infer a delegate from assignment. | Open |

## References and implementation binding

- **Associated Plan:** [Private GitHub work-management implementation Plan](../copilot/009-github-issues-project-management/002-implementation-plan.md), version 1.
- **Coverage:** The private authoritative-work and access-boundary choice, private forms, and manual workflow bind to Work Items 1–4. This revision is Proposed. The engineer's selections and this Plan do not themselves record exact ADR acceptance; a qualifying future Implement request and separate sign-off recording remain subject to lifecycle safeguards.
- **Consumer convention:** Numbered `docs/adr/` records and Proposed/Accepted/Rejected/Superseded statuses are evidenced by [ADR 002](002-administration-and-public-view.md). Other renderer or governance requirements are not established.
