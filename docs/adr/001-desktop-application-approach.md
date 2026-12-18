# ADR 001: Desktop application approach

## Record metadata

- **Status:** Accepted
- **Substantive version:** Initial draft, 18 December 2026.
- **Authored:** 18 December 2026, RPIR Plan coordinator.
- **Decision date:** 18 December 2026.
- **Agreement evidence:** The engineer's deliberate `/ukho-copilot-toolkit:rpir-implement` request, "excecute the plan", on 18 December 2026 signed off the complete Proposed initial draft dated 18 December 2026 of ADR 001, bound in the inspected `docs/copilot/001-water-polo-tournament-manager/001-implementation-plan.md` README-only Plan. The engineer previously selected .NET MAUI Blazor Hybrid, with Windows primary and tablet use possible, during Research.
- **Affected systems:** Planned organiser application; optional future tablet targets.
- **Source revision:** [Research brief, working version 2](../copilot/001-water-polo-tournament-manager/001-research-brief.md), including the later Windows-primary clarification.

**Status clarification (18 December 2026):** The Proposed and pending-agreement wording retained below is historical wording from the initial draft. The engineer's sign-off and its recording in the metadata above establish the current status as Accepted; that historical wording does not describe the current agreement state.

## Context and problem

A water polo tournament organiser needs a desktop application for entering results and player statistics. The engineer prefers a Microsoft stack, prioritises cost, and expects Windows to be the primary platform. An iPad or Android tablet could also be useful but is not a requirement. The repository has no implemented application.

## Decision and conditions

### Desktop host and UI approach

- **Choice and rationale:** Use .NET MAUI Blazor Hybrid for the intended organiser application. It matches the selected Microsoft-stack and desktop direction while retaining the possibility of tablet targets. Sharing Razor components with a future web application is possible, but is not a selected requirement.
- **Actual selection:** The engineer selected the multi-platform MAUI Blazor option, then clarified that Windows is primary and tablets are possibilities. This records that selection separately from agreement to this Proposed ADR.
- **Alternatives:** A browser-only administrative application avoids desktop installation, but depends on a hosted web application and differs from the requested desktop-first experience. Other desktop technology was considered during Research; the engineer directed the selection of Blazor Hybrid. Microsoft documents [Blazor Hybrid](https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/) and [component sharing](https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/class-libraries).
- **Conditions and affected work:** Work Item 1 documents the existing direction without implementing it. Actual platform releases, deployment tooling, runtime selection and tablet support remain future decisions. iPad builds require access to a Mac; availability is unknown.

## Consequences

- Expected benefit: one selected desktop approach with potential for tablet targets.
- Costs and risks: MAUI has a separate support lifecycle; check the [current MAUI policy](https://dotnet.microsoft.com/en-us/platform/support/policy/maui) when choosing a runtime. Tablet-specific interaction, packaging and testing require additional work.
- Replacing the approach later would require reconsidering platform integration and deployment. This decision does not select a database, public hosting, publication method or runtime version.
- Standards and organisational approval requirements beyond the selected local ADR convention are not established.

## Open items and decision conditions

| Item | Consequence and route |
| --- | --- |
| Exact runtime, packaging and supported platforms | Resolve in future application planning using current platform support evidence; do not imply tablet delivery is committed. |
| Mac availability | Establish before committing to an iPad build. |
| Exact ADR agreement | Remains Proposed until agreement and separate recording under applicable lifecycle policy. |

## References and implementation binding

- Associated working Plan: [README implementation plan](../copilot/001-water-polo-tournament-manager/001-implementation-plan.md), Work Item 1.
- Coverage: **Desktop host and UI approach**, initial draft above, Proposed; engineer's selection is evidenced by the Research brief, exact ADR agreement pending. README documentation of that selection does not depend on Accepted status.
- Consumer convention: `docs/adr/`, numbered filenames, Toolkit ADR template, Proposed/Accepted/Rejected/Superseded statuses, selected by the engineer on 18 December 2026. Other renderer or governance requirements are not established.
