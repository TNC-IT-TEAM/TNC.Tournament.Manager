# ADR 003: Player data and public statistics boundary

## Record metadata

- **Status:** Accepted
- **Substantive version:** Initial draft, 18 December 2026.
- **Authored:** 18 December 2026, RPIR Plan coordinator.
- **Decision date:** 18 December 2026.
- **Agreement evidence:** The engineer's deliberate `/ukho-copilot-toolkit:rpir-implement`
  invocation with the inspected physical
  `docs/copilot/003-project-requirements/001-implementation-plan.md` signed off
  the complete Proposed initial draft dated 18 December 2026. The implementation
  draft is not approval of unresolved privacy, retention or infrastructure choices.
- **Affected systems:** Organiser application, team representative access,
  public web view, retention and audit handling.
- **Source revision:** [Research brief, working requirements brief](../copilot/003-project-requirements/001-research-brief.md).

## Context and problem

The future water polo tournament manager stores player names and match
statistics. Organisers need to manage those records, invited team
representatives need access for their own team, and the public view needs
team-level results. The engineer later selected a limited public player-results
boundary while distinguishing it from unrestricted publishing of player
information.

## Decision and conditions

### Player data and public statistics boundary

- **Choice and rationale:** Player names and statistics remain private to
  organisers and the authorised representatives of the player's own team for
  that tournament. Team-level results are public. The public view may include
  player names, goals, exclusions and penalties as a selected qualification to
  the private/public boundary, but it must not be inferred to publish any other
  personal data or to resolve privacy obligations. Team representatives use one
  shared account per team, reused across tournaments, and are restricted to
  their own team's players and invited tournaments.
- **Actual selection:** The engineer selected this boundary and organiser
  network-transfer protection. The engineer did not select a
  specific encryption-at-rest requirement. Exact public configurability,
  retention limits, applicable privacy controls and deletion-verification
  mechanisms remain unresolved.
- **Alternatives:** Publishing only team-level results would reduce exposure;
  publishing a broader player dataset would increase operational and privacy
  obligations. Shared personal accounts, a representative account for each
  individual and team-scoped service accounts are possible identities, but the
  shared account is the selected direction.
- **Conditions and affected work:** Organisers set a tournament retention
  period beginning when the tournament closes and restarting if reopened and
  closed again. Expiry deletes player names and statistics for that tournament
  while team-level results remain and is recorded without identifying player
  details. Backups containing expired player data must be removed or expired.
  Corrections after deletion may use remaining data without recreating deleted
  records and must be marked unverifiable against the deleted data.
- **Account attribution:** Organiser changes use the organiser device account;
  team changes use the shared team account. Neither shared-account model
  identifies a particular person; it may not replace separate legal or audit
  requirements.

## Consequences

- Expected benefit: limited public reporting is possible without authorising
  unrestricted publication of player information.
- Costs and risks: team-scoped access controls, retention enforcement,
  backup handling, audit minimisation and lost-device risk require concrete
  design and privacy assessment. Network-transfer protection does not establish
  encryption at rest or legal compliance.
- Replacing or broadening this boundary requires a new or superseding ADR and
  a reassessment of public reporting, consent or other applicable obligations,
  especially for children's data.
- Standards and organisational approval beyond the established local ADR
  convention are not established.

## Open items and decision conditions

| Item | Consequence and route |
| --- | --- |
| Exact public and private configurability | Resolve in future application planning with affected requirements and privacy expertise. |
| Retention period, deletion verification and backup expiry | Define measurable targets and operating responsibility before implementation approval. |
| Encryption at rest and lost-device risk | Assess separately; the existing selection does not require or reject it. |
| Team invitation and shared-account security | Resolve identity, invitation and team-scope controls in application planning. |
| Children's data and lawful basis | Obtain privacy/legal direction for the actual operating jurisdictions and users. |

## References and implementation binding

- Associated working Plan: [Project requirements implementation plan](../copilot/003-project-requirements/001-implementation-plan.md).
- Source: [Project requirements Research brief](../copilot/003-project-requirements/001-research-brief.md).
- Existing related coverage: [ADR 002](002-administration-and-public-view.md),
  organiser-facing administration and separate read-only public view.
- Consumer convention: `docs/adr/`, numbered filenames, Toolkit ADR template,
  Proposed/Accepted/Rejected/Superseded statuses.
