# ADR 004: Blazor WebAssembly PWA organiser client

## Record metadata

- **Status:** Accepted
- **Substantive version or snapshot:** Revised Proposed snapshot, 31 December 2026; exact content bound by the associated Plan below.
- **Authored:** 31 December 2026.
- **Decision date:** 31 December 2026.
- **Author(s):** RPIR Plan coordinator.
- **Decision participants and roles:** The engineer selected the replacement direction in the current planning conversation.
- **Agreement evidence:** The engineer's direct instruction on 31 December 2026: "pwa is an accepted replacement for maui not a preferred conditional direction update the plan accordingly". This records the actual PWA-over-MAUI selection. The subsequent deliberate Implement invocation for associated Plan version 3 bound this exact substantive snapshot and authorized separate status recording under the lifecycle policy.
- **Affected systems:** Planned tournament organiser client and its browser-based distribution.
- **Related decisions:** [ADR 001](001-desktop-application-approach.md), historical Accepted MAUI Blazor Hybrid decision; [ADR 002](002-administration-and-public-view.md), organiser/public access boundary; [ADR 003](003-player-data-and-public-statistics.md), player-data and public-statistics boundary; [ADR 005](005-organiser-application-account-attribution.md), organiser attribution.
- **Source revisions:** [Blazor PWA assessment Research brief](../copilot/007-blazor-pwa-assessment/001-research-brief.md), including the engineer's Windows-primary and optional macOS/Android scope and offline/recovery constraints.

## Context and problem

The previously accepted organiser-client direction is .NET MAUI Blazor Hybrid, recorded in ADR 001. The engineer later selected an installable Blazor WebAssembly PWA as the replacement direction for simpler, link-first distribution, with Windows as the primary target and macOS and Android optional.

The selected PWA host does not itself solve offline operation. The application is expected to be mostly online, with emergency offline use after an organiser has opened the app, logged in and loaded a tournament while online. Browser asset caching does not automatically cache API data or provide offline editing, reconciliation, recovery or durable storage. Browser storage may be cleared or evicted. Identity provider, offline authorisation, local storage, synchronisation and continuity arrangements remain open.

The organiser's application-login-account attribution is a separate selected decision recorded in [ADR 005](005-organiser-application-account-attribution.md); it is not part of this host decision. The organiser/public separation in ADR 002 and the private/public player-data boundary in ADR 003 remain in force.

## Decision and conditions

### Organiser client host and distribution

- **Choice and rationale:** Use a standalone Blazor WebAssembly Progressive Web App as the planned organiser client, replacing MAUI Blazor Hybrid. A browser-accessible installable PWA better serves the engineer's accepted link-first distribution direction, especially for the primary Windows target.
- **Realistic alternatives and reasoning:** Retaining MAUI Blazor Hybrid preserves native-client integration but requires platform-specific packaging and distribution arrangements. A server-interactive web app is also browser-accessible, but its interactive operation depends on the server connection and does not by itself address emergency offline work. The PWA is selected for the host and distribution direction; these alternatives are not selected.
- **Actual selection or pending state:** The engineer explicitly accepted PWA as the replacement for MAUI on 31 December 2026. This is the selected decision, not a conditional preference. The formal ADR status remains Proposed pending exact lifecycle sign-off and recording; that status does not mean the host choice is still awaiting selection.
- **Conditions and affected Work Items:** Windows is primary; macOS and Android are optional. Browser/OS versions and managed-device restrictions remain to be established. This ADR does not select hosting, an identity provider, database, offline authorisation, local store, synchronisation or recovery mechanism. Work Items 1-4 in the associated Plan update the requirements, technical specification, test strategy and README while preserving these open details.

## Consequences

- **Benefits:** Organisers can access the application through a link and install it where supported, avoiding MAUI packaging as the selected distribution model.
- **Risks and technical debt:** PWA availability and integration vary by browser, operating system and managed-device policy. Service-worker asset caching does not provide API-data caching or a safe offline editing/reconciliation design. Browser storage persistence is not guaranteed, and app updates may wait for open app windows to close.
- **Operational impact:** The application requires an HTTPS deployment and authenticated backend API. Hosting, account lifecycle, support, update operations and recovery ownership remain future decisions.
- **Reversibility and recovery constraints:** A later host change requires a new linked decision preserving this record and ADR 001 history. Emergency offline work needs prior online login and tournament loading; stale offline changes cannot be assumed current when submitted.
- **Dependencies:** The online match-update behavior is settled: different matches may be updated concurrently; for the same match, the first successfully saved change is accepted and a later conflicting save warns before overwrite. The backend/provider/version/transaction mechanism, conflict-interface details, shared tournament invariant coordination, and offline stale-change reconciliation remain open for later evidence and decisions. They do not reopen the PWA host choice or the selected online behavior. See the associated Plan's architecture boundaries and Work Items 1-3 for the exact delivery treatment.

## Standards and practice alignment

The Research brief cites Microsoft Blazor PWA and WebAssembly deployment guidance, browser installation guidance, and browser storage limits. These sources support feasibility and known limitations; they do not prove this project has implemented or validated the PWA. No organisational hosting, browser support or accessibility standard has been established.

## Open items and decision conditions

| Item | Consequence / affected work | Owner or owner-to-identify | Resolution evidence / route | State |
| --- | --- | --- | --- | --- |
| Browser, OS and managed-device support matrix | Install, update and support expectations | Engineer / product owner | Select versions and verify published-build behaviour | Open |
| Identity provider and offline authorisation | Login, revocation and prepared-offline access | Owner to identify | Select and verify server-enforced authentication/authorisation and offline rules | Open |
| Local storage, reconciliation and stale-conflict handling | Offline edits, retained work and recovery | Engineer / architecture owner | Research provider semantics; approve bounded model and test it | Open |
| Continuity ownership and recovery/loss targets | Operational recovery acceptance | Owner to identify | Set measurable targets and evidence route; do not infer values | Open |
| Shared tournament invariant coordination | Standings/finals after different-match updates | Architecture owner | Verify transactional boundaries for the selected database/provider | Open |

## References and implementation binding

- [Research brief](../copilot/007-blazor-pwa-assessment/001-research-brief.md), especially **Distribution and platform behaviour**, **Offline work, recovery and identity**, and **ADR inputs and remaining gaps**.
- Historical [ADR 001](001-desktop-application-approach.md) remains unchanged; this record documents the later replacement decision.
- **Associated Plan:** [Blazor PWA assessment implementation Plan](../copilot/007-blazor-pwa-assessment/001-implementation-plan.md), version 3, Work Items 1-4.
- **Coverage binding:** Client host and distribution choice; this exact Proposed snapshot; engineer's selection evidence above; Work Items 1-4. The Plan remains the sole delivery hierarchy and acceptance authority.
- **Renderer or consumer convention:** `docs/adr/`, numbered filenames, Toolkit ADR template and Proposed/Accepted/Rejected/Superseded statuses, as documented in ADR 001. Other renderer or governance requirements are not established.
