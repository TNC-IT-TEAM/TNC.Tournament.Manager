# ADR 005: Organiser application-account attribution

## Record metadata

- **Status:** Accepted
- **Substantive version or snapshot:** Initial Proposed snapshot, 31 December 2026; exact content bound by the associated Plan below.
- **Authored:** 31 December 2026.
- **Decision date:** 31 December 2026.
- **Author(s):** RPIR Plan coordinator.
- **Decision participants and roles:** The engineer selected organiser-action attribution to the application's login account in the Research conversation.
- **Agreement evidence:** The engineer's direct clarification, recorded in the [Research brief](../copilot/007-blazor-pwa-assessment/001-research-brief.md), says organisers log in to the application's backend API through the browser and selected attribution to that application login account. The engineer reaffirmed the PWA replacement on 31 December 2026. The subsequent deliberate Implement invocation for associated Plan version 3 bound this exact substantive snapshot and authorized separate status recording under the lifecycle policy.
- **Affected systems:** Planned organiser authentication and audit attribution.
- **Related decisions:** [ADR 003](003-player-data-and-public-statistics.md), historical Accepted player-data, public-statistics and organiser device-account attribution decision; [ADR 004](004-blazor-webassembly-pwa.md), selected PWA organiser client.
- **Source revisions:** [Blazor PWA assessment Research brief](../copilot/007-blazor-pwa-assessment/001-research-brief.md), **Offline work, recovery and identity** and **ADR inputs and remaining gaps**.

## Context and problem

ADR 003 records organiser changes as attributed to the organiser device account. The engineer later clarified that organisers open the application on their device and log in to the application's backend API through the browser, then selected attribution of organiser actions to that application login account.

The application-login account is not automatically equivalent to a local operating-system account. This is a changed attribution decision and must not be hidden by rewriting the accepted historical ADR 003. The choice of attribution does not settle the identity provider, account lifecycle, offline authorisation, revocation, device enrollment, local-data protection, audit-field retention or applicable privacy obligations. Team representative attribution and the existing public/private player-data boundary remain governed by ADR 003.

## Decision and conditions

### Organiser action attribution

- **Choice and rationale:** Attribute organiser actions to the organiser's authenticated application login account. The browser client sends authorised changes to the application's backend API; attribution must name the application identity used for that authenticated action rather than assume a local OS identity is present or proven.
- **Realistic alternatives and reasoning:** Retaining local device-account attribution matches ADR 003's earlier direction but is not the engineer's later selected attribution for the browser client. A device-enrolled application account is a possible implementation mechanism, not a selected requirement. A shared identity could weaken individual attribution and is not selected by this record.
- **Actual selection or pending state:** The engineer selected application-login-account attribution in Research. This record makes that later selection explicit and preserves ADR 003's historical text. The formal ADR status remains Proposed pending exact lifecycle sign-off and recording; the attribution selection itself is not awaiting a new choice.
- **Conditions and affected Work Items:** Organiser authentication and authorisation must be enforced by the server, not only browser UI. The selected attribution applies to organiser actions and does not change team-account attribution, private/public data boundaries or privacy obligations. Work Items 1-4 in the associated Plan update the requirements, technical specification, test strategy and README and preserve unresolved identity details.

## Consequences

- **Benefits:** Audit records align organiser actions with the application account used to authenticate to the backend API.
- **Risks and technical debt:** Account sharing, account compromise, offline work and later revocation can affect attribution reliability. An application account does not itself establish that the person at a device is the named account holder.
- **Operational impact:** The identity provider, account provisioning, authentication strength, account lifecycle, revocation and offline authorization require future decisions.
- **Reversibility and recovery constraints:** A later attribution change requires a new linked decision; ADR 003 remains preserved as historical context.
- **Dependencies:** Audit semantics, privacy treatment, offline identity and local data handling must be reconciled with applicable requirements before implementation acceptance. These details do not change the selected attribution target.

## Standards and practice alignment

The Research brief cites Microsoft authentication and Blazor security guidance to support server-side access-control boundaries. No identity provider, organizational identity standard, jurisdictional privacy rule or audit retention standard has been selected or verified.

## Open items and decision conditions

| Item | Consequence / affected work | Owner or owner-to-identify | Resolution evidence / route | State |
| --- | --- | --- | --- | --- |
| Identity provider, account provisioning and lifecycle | Authentication, account changes and audit attribution | Engineer / identity owner to identify | Select provider and account lifecycle; verify server-enforced authentication | Open |
| Offline authorisation, revocation and recovery | Prepared offline use and action attribution after connectivity loss | Engineer / security owner to identify | Define allowed offline actions, expiry/revocation behavior and recovery evidence | Open |
| Audit fields and retention | Privacy, audit usefulness and retained personal data | Privacy/operations owner to identify | Reconcile audit fields and retention with approved privacy requirements | Open |
| Local data and lost-device handling | Exposure and recovery of prepared tournament/player information | Engineer / privacy owner | Assess storage protection, retention and lost-device response | Open |

## References and implementation binding

- [Research brief](../copilot/007-blazor-pwa-assessment/001-research-brief.md), **Offline work, recovery and identity** and **ADR inputs and remaining gaps**.
- Historical [ADR 003](003-player-data-and-public-statistics.md) remains unchanged; this record documents the later organiser-attribution decision only.
- **Associated Plan:** [Blazor PWA assessment implementation Plan](../copilot/007-blazor-pwa-assessment/001-implementation-plan.md), version 3, Work Items 1-4.
- **Coverage binding:** Organiser-action attribution choice; this exact Proposed snapshot; Research engineer selection evidence above; Work Items 1-4. The Plan remains the sole delivery hierarchy and acceptance authority.
- **Renderer or consumer convention:** `docs/adr/`, numbered filenames, Toolkit ADR template and Proposed/Accepted/Rejected/Superseded statuses, as documented in ADR 001. Other renderer or governance requirements are not established.
