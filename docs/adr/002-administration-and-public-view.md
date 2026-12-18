# ADR 002: Administration and public view

## Record metadata

- **Status:** Accepted
- **Substantive version:** Initial draft, 18 December 2026.
- **Authored:** 18 December 2026, RPIR Plan coordinator.
- **Decision date:** 18 December 2026.
- **Agreement evidence:** The engineer's deliberate `/ukho-copilot-toolkit:rpir-implement` request, "excecute the plan", on 18 December 2026 signed off the complete Proposed initial draft dated 18 December 2026 of ADR 002, bound in the inspected `docs/copilot/001-water-polo-tournament-manager/001-implementation-plan.md` README-only Plan. The engineer previously selected organiser administration and a read-only public web view during Research.
- **Affected systems:** Planned organiser application and public web view.
- **Source revision:** [Research brief, working version 2](../copilot/001-water-polo-tournament-manager/001-research-brief.md).

**Status clarification (18 December 2026):** The Proposed and pending-agreement wording retained below is historical wording from the initial draft. The engineer's sign-off and its recording in the metadata above establish the current status as Accepted; that historical wording does not describe the current agreement state.

## Context and problem

The planned water polo tournament manager needs to record matches and statistics and make tournament tables available to readers. A small organiser or administrative group enters information; the public is intended to view tables rather than edit them. No application or public service is implemented in this repository.

## Decision and conditions

### Organiser and public access boundary

- **Choice and rationale:** Use an organiser-facing application for entry and a separate read-only public web view for tables. This reflects the engineer's selected users and access direction; the boundary describes intended behaviour, not an implemented security guarantee.
- **Actual selection:** The engineer selected an organiser desktop application plus a read-only public web page. Agreement to this exact Proposed ADR remains pending.
- **Alternatives:** Desktop-only entry with exported tables would avoid a public web service but would not meet the selected public web-view outcome. A web application allowing public editing would not preserve the selected read-only boundary. A shared web administration interface is another possible administration approach, but does not match the selected desktop-first direction.
- **Conditions and affected work:** Work Item 1 documents the intended boundary without implementing it. Authentication, authorisation, publication, storage, frequency of updates, personal-data handling and actual hosting remain undecided; do not infer security or privacy controls from this ADR.

## Consequences

- Expected benefit: readers can access tournament tables without editing organiser data.
- Risks and costs: any public service needs an appropriate publication process and privacy and security decisions, including the treatment of player information; costs and operating commitments are not yet established.
- A later change to access or publishing can affect the public interface and deployment; no concrete data contract or provider is selected here.
- Standards and organisational approval requirements beyond the selected local ADR convention are not established.

## Open items and decision conditions

| Item | Consequence and route |
| --- | --- |
| Public player data, privacy and security | Obtain the engineer's requirements and identify applicable controls before publishing personal data. |
| Hosting, publication frequency, authentication and storage | Resolve in future application planning; none is selected here. |
| Exact ADR agreement | Remains Proposed until agreement and separate recording under applicable lifecycle policy. |

## References and implementation binding

- Associated working Plan: [README implementation plan](../copilot/001-water-polo-tournament-manager/001-implementation-plan.md), Work Item 1.
- Coverage: **Organiser and public access boundary**, initial draft above, Proposed; engineer's selection is evidenced by the Research brief, exact ADR agreement pending. README documentation of that selection does not depend on Accepted status.
- Consumer convention: `docs/adr/`, numbered filenames, Toolkit ADR template, Proposed/Accepted/Rejected/Superseded statuses, selected by the engineer on 18 December 2026. Other renderer or governance requirements are not established.
