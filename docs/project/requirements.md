# Water Polo Tournament Manager — Requirements Specification

**Document status:** Draft requirements for a future application  
**Version:** 1.0  
**Date:** 18 December 2026

> This specification describes planned behaviour. It does not assert that the
> application exists, is implemented, or is production-ready. All
> implementation, hosting, storage and privacy decisions remain subject to
> later approval. Fees and payments are outside scope.

## 1. Purpose and objectives

The proposed water polo tournament manager is intended to reduce the
administration of British and international club tournaments, improve the
accuracy of standings and make event information easier to communicate.

Primary needs are:

- enable organisers to create and maintain tournaments, teams, rosters,
  fixtures, results and public reports;
- provide a controlled route for team representatives to submit and maintain
  their tournament team sheets;
- preserve official results and history while allowing authorised corrections;
- calculate standings and placements from configurable competition rules; and
- publish permitted team and limited player information without presenting
  a club or governing-body rule set as universal.

The immediate context is club-run water polo in Britain, but the product must
not assume that every British, Scottish, Welsh or international event uses the
same competition rules.

## 2. Stakeholders

| Stakeholder | Need |
| --- | --- |
| Tournament organiser | Create and manage tournaments, teams, rosters, fixtures, results and reports. |
| Multiple organisers | Share authorised management of the same or different tournaments. |
| Team representative | Submit and amend the team's roster and view its own players and tournament statistics. |
| Public reader | View read-only fixtures, confirmed results, tables, placings and permitted reports. |
| System owner | Invite or remove organisers and oversee shared tournament administration. |

The actor “organiser” includes users with organiser permissions; the actor
“team representative” is the authorised representative of one team.

## 3. Scope and exclusions

### In scope

- multi-tournament and multi-division management;
- tournament, team, player, roster, fixture, match-sheet and result workflows;
- configurable group standings, placement finals and advancement;
- organiser offline work and later publication;
- public reporting and printable or PDF reports;
- player privacy, retention, audit and correction considerations; and
- storage and operational requirements only as future decision points.

### Exclusions

- fees, subscriptions, payments or payment processing;
- an implemented application or current-runtime claim;
- a universal British or international rule set;
- settlement of hosting, storage, synchronisation or publication topology;
- settlement of legal basis, exact privacy controls or accessibility
  conformance targets;
- measurable capacity, performance, recovery, backup or retention targets;
- and export of tournament data to CSV.

## 4. Assumptions and terminology

- The organiser-facing application is directionally selected as .NET MAUI
  Blazor Hybrid, Windows primary, with tablet targets only possibilities.
- A separate read-only public web view is directionally selected for permitted
  tournament reporting.
- The name and privacy boundary below are directionally selected; neither
  ADR 003 nor this document settles implementation or legal approval.
- **Confirmed result:** a result accepted by an organiser and permitted to
  update public tournament state.
- **Team sheet:** the roster submitted for a team in a tournament.
- **Match sheet:** the paper or printable record for a fixture.
- **Ordinary result:** a result for which entered player goals must match the
  team score.
- **Awarded or no-show result:** an exceptional result selected through the
  tournament configuration rather than ordinary player-goal entry.
- **Public statistics:** the limited player names, goals, exclusions and
  penalties selected for possible public reporting, not unrestricted personal
  data.

## 5. Requirements conventions

Each requirement has a stable ID, source/rationale, priority and verification.
Priorities mean:

- **P0 — required selected direction:** the future system must satisfy it.
- **P1 — expected release capability:** required unless a bounded decision
  changes the scope.
- **P2 — conditional enhancement:** required only for an approved option or
  configuration.

Examples of competitors or governing bodies are evidence sources, not required
universal rules.

## 6. Functional requirements

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| FR-001 | The system shall allow an organiser to create, reopen and manage a tournament. | Research workflow; retained history and correction needs. | P0 | Review organiser workflows and record/reopen a test tournament. |
| FR-002 | The system shall allow multiple organisers to manage authorised tournaments and one organiser to invite or remove another organiser. | Research: shared organiser management. | P1 | Permission test across two organisers and the system owner. |
| FR-003 | The system shall allow a tournament to contain divisions and a division to contain separately entered team lists and groups. | Research reconciled direction; multiple-division example. | P0 | Inspect a test tournament with divisions and separate teams/groups. |
| FR-004 | The system shall allow organisers to invite teams by email or an organiser-shareable invitation link and record acceptance or decline. | Research workflow. | P0 | Exercise both invitation routes and both responses. |
| FR-005 | The system shall allow a team representative to create a team account through an invitation or allow an organiser to create it. | Research team-account workflow. | P1 | Verify both account-creation routes. |
| FR-006 | A team shall be registered only after it accepts, submits its team sheet and an organiser approves it. | Research registration definition. | P0 | Demonstrate the accepted, submitted and approved states. |
| FR-007 | The system shall allow an organiser to close registration and generate fixtures for registered teams despite unanswered invitations. | Research workflow. | P1 | Close registration with unanswered invitations and inspect only registered teams in the draft. |
| FR-008 | The system shall allow an organiser to add a team after registration closes, including after play begins, while preserving played matches and adjusting affected fixtures. | Research late-team workflow. | P1 | Add a team to a started tournament and compare preserved/changed matches. |
| FR-009 | The system shall maintain one roster per team for a tournament. | Research roster requirement. | P0 | Inspect roster persistence and attempt duplicate roster creation. |
| FR-010 | A team shall be able to edit its submitted roster until the tournament starts; later roster changes shall require organiser authority. | Research roster lifecycle. | P0 | Verify team and organiser edit permissions before and after the start. |
| FR-011 | A team roster change awaiting approval shall not remove the published fixture set or replace the last approved match-sheet roster. | Research pending-approval rule. | P0 | Submit a pending change and verify fixtures and printable sheets remain available. |
| FR-012 | Organisers shall approve team roster changes before they become authoritative. | Research roster workflow. | P0 | Verify unapproved, approved and rejected change states. |
| FR-013 | Roster changes shall preserve players recorded on earlier match sheets and results. | Research correction and historical-preservation rule. | P0 | Compare an earlier match sheet/result after a later roster change. |
| FR-014 | The system shall alert an organiser to reprint a match sheet when an approved roster changes after printing but before that match. | Research match-sheet workflow. | P1 | Change a printed-sheet roster and verify alerting and reprint availability. |
| FR-015 | Each roster shall record a player's name and cap number and indicate whether the player is under 18 or 18 or older. | Research selected roster fields. | P0 | Review roster entry, retrieval and validation for both age indications. |
| FR-016 | The system shall assign teams to groups automatically and allow authorised organisers to adjust the assignment. | Research configurable grouping. | P0 | Inspect automatic and manually adjusted group assignments. |
| FR-017 | The system shall generate fixtures after registration and allow organisers to adjust them. | Research fixture workflow. | P0 | Generate a fixture set and inspect approved organiser changes. |
| FR-018 | The system shall create a match sheet once a fixture is determined and both team sheets are available. | Research match-sheet workflow. | P0 | Generate the fixture and verify the corresponding printable match sheet. |
| FR-019 | Match-sheet entry shall support final score and player goals, exclusions, penalties and cards; it does not require a full timed event log. | Research post-match selected fields. | P0 | Enter and inspect these selected fields on a completed match sheet. |
| FR-020 | Player penalties shall mean penalty fouls conceded; they shall not be interpreted as individual penalty-shot outcomes. | Research terminology. | P0 | Test terminology and stored values in results entry and reports. |
| FR-021 | Goals shall be recorded as a match total per player rather than by period. | Research match-statistic model. | P0 | Enter one match total and verify no period-total requirement is imposed. |
| FR-022 | Exclusions shall be recorded as totals per player, with a penalty foul included in that player's exclusion total. | Research match-statistic model. | P0 | Enter exclusions and verify penalty-foul contribution to the total. |
| FR-023 | The system shall prevent confirmation of a match if more than three exclusions are entered for one player in that match. | Research selected validation. | P0 | Enter four exclusion events/units for a player and verify confirmation is prevented. |
| FR-024 | The system shall prevent confirmation of an ordinary result unless the team's entered score matches the sum of its players' goals. | Research selected validation. | P0 | Compare mismatched and matched totals and verify confirmation states. |
| FR-025 | The system shall support an organiser-recorded no-show or awarded result that can bypass ordinary goal matching when tournament configuration permits it. | Research exceptional-result configuration. | P1 | Configure an exception and verify the bypass and audit record. |
| FR-026 | Only an organiser-confirmed result shall update public standings or public match state. | Research public publication workflow. | P0 | Confirm then revert a result and verify public/private state transitions. |
| FR-027 | The public view shall show fixtures, confirmed scores, group tables and upcoming matches. | Research reconciled direction. | P0 | Inspect the public view after confirming selected matches. |
| FR-028 | Teams shall be able to see both per-match and tournament-total statistics for their own players. | Research team information requirement. | P0 | Compare team representative views with another team's data. |
| FR-029 | Once all results are confirmed, the system shall publish final placings and identify the winner. | Research final-report workflow. | P0 | Complete a test tournament and verify final placings/winner. |
| FR-030 | The system shall allow an organiser to reopen a tournament and change an official result. | Research correction workflow. | P0 | Reopen, alter a confirmed result and verify standings/report updates. |
| FR-031 | A result correction shall preserve an audit trail and shall not silently change historical match records or earlier periods. | Research correction and historical needs. | P0 | Inspect change history before and after a correction. |
| FR-032 | After player data is deleted, a correction shall use remaining data, shall not recreate deleted player records and shall mark the correction unverifiable against deleted data. | ADR 003 and research correction rule. | P0 | Delete test player data and verify a correction can occur without recreation or unverifiable-goal claims. |
| FR-033 | The system shall record when a fixture changes and notify affected teams. | Research scheduling workflow. | P1 | Change a published fixture and verify affected-team notification. |
| FR-034 | The system shall preserve already played matches when a team withdraws or is added and require an organiser decision for remaining treatment. | Research withdrawal/late-team guidance. | P1 | Exercise withdrawal and late-team scenarios and inspect organiser decisions. |

## 7. Competition and configurable rules

Competition-specific rules shall be stored in a tournament rule profile and
shall not be inferred from a British league, a governing body or another event.

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| CR-001 | The system shall record the actual competition rule source and edition used by a tournament. | Research rule-source gap. | P0 | Inspect a tournament profile showing source and edition. |
| CR-002 | Organisers shall be able to configure points, ranking and advancement rules per tournament. | Research configurable competition rule. | P0 | Create tournaments with different configurations and compare standings. |
| CR-003 | The system shall support groups followed by placement finals and configurable groups, divisions and meetings between teams. | Research selected competition format. | P0 | Build a group-and-final test tournament and verify each configured mapping. |
| CR-004 | The system shall allow organisers to configure which group positions meet in placement finals and fill slots from confirmed standings. | Research selected final mapping. | P0 | Configure final mappings and verify confirmed standings populate them. |
| CR-005 | A correction changing a group result shall update unplayed final slots automatically and alert the organiser if a played final's result may be affected. | Research selected final-correction behaviour. | P0 | Change a group result before and after an affected final is played. |
| CR-006 | The system shall support a configurable fallback sequence for unresolved ties. | Research configurable ranking need. | P1 | Define a test profile and verify its approved sequence; an unresolved tie shall not imply a default. |
| CR-007 | Goal difference shall be available as a configurable tie-break criterion. | Research desired criterion. | P1 | Configure and verify the criterion in a test standings table. |
| CR-008 | Shootout goals shall be included in the combined match score and each participating scorer's match-goal total when shootout rules are used. | Research shootout workflow. | P0 | Enter shootout goals and verify combined score and player totals. |
| CR-009 | The system shall record each team's shootout-goal count separately and permit that count to be excluded from goal difference when configured. | Research shootout model. | P0 | Configure inclusion/exclusion and verify goal-difference calculations. |
| CR-010 | The points and tie-resolution configuration shall not silently use a governing body's example as a default. | BWPL and other examples are non-universal evidence. | P0 | Inspect a new tournament profile and verify no unapproved default rule is applied. |
| CR-011 | The system shall flag unresolved scheduling conflicts in draft schedules and shall prevent publication of a schedule with unresolved conflicts. | Research scheduling requirement. | P0 | Introduce an unsatisfied constraint and verify draft flagging and blocked publication. |
| CR-012 | The system shall consider pool availability, match length and breaks between matches when a schedule is generated, with exact constraints configurable. | Research scheduling constraints. | P1 | Inspect a generated schedule against the configured constraints and conflicts. |
| CR-013 | A tied placement final shall not assume a universal resolution method; the tournament profile shall define the authorised handling. | Research and example differences. | P0 | Verify an unresolved tied-final decision is recorded as unresolved or configured in the tournament. |

BWPL's examples of drawn matches decided by penalties, regular wins worth
three points and shootout wins/losses worth two/one are **illustrative only**.
Manchester's 2025 event, Tiverton's 2026 event and Swim England's 2026 U14
events illustrate format possibilities, not universal or mandatory rules.

## 8. Access, privacy and security requirements

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| SEC-001 | Organiser access shall rely on the device sign-in rather than require a separate application sign-in, unless a later approved design changes this boundary. | ADR 001/002 context and research selection. | P0 | Test the organiser workflow on the accepted host direction and inspect sign-in dependencies. |
| SEC-002 | Organiser actions shall be attributable to the organiser device account and team actions to the team's shared account, without representing a shared account as a particular person. | ADR 003. | P0 | Review audit records for organiser and team changes. |
| SEC-003 | Player names and player statistics shall be available only to organisers and authorised representatives of the player's own team for that tournament, subject to resolved public configurability. | ADR 003. | P0 | Test organiser and team-scoped access and a cross-team denial. |
| SEC-004 | Team representatives shall access only invited tournaments and shall not retrieve another team's private player data. | ADR 003. | P0 | Run team and cross-team access tests. |
| SEC-005 | Public tournament team results shall be publicly readable but shall not imply unrestricted publication of player data. | ADR 002 and ADR 003. | P0 | Inspect public and private API/view responses. |
| SEC-006 | Public reporting shall not publish personal fields beyond the limited selected player names, goals, exclusions and penalties when such publication is enabled. | ADR 003. | P1 | Compare a public report with the approved public field set. |
| SEC-007 | Network transfer of private player data shall be protected by an approved transport control. | ADR 003 and research selection. | P0 | Verify transport protection at the resolved network boundary. |
| SEC-008 | Encryption at rest shall not be claimed as selected until its requirement is separately approved. | ADR 003 explicitly leaves it unresolved. | P0 | Documentation and implementation review confirms no unsupported claim. |
| SEC-009 | Player names and statistics shall be deleted after the tournament-specific organiser retention period expires, with team-level results retained. | ADR 003. | P0 | Configure a test retention period and verify post-expiry state. |
| SEC-010 | The retention period shall start when the tournament closes and restart if it is reopened and closed again. | ADR 003. | P0 | Close, reopen and close a test tournament and inspect expiry timing. |
| SEC-011 | Player details shall be removed from change history and retained only as non-identifying audit information after expiry. | ADR 003. | P0 | Inspect audit/change history after expiry. |
| SEC-012 | Backups containing expired player data shall be removed or expired rather than used to restore those fields. | ADR 003 and NCSC backup rationale. | P1 | Inspect backup lifecycle after expiry. |
| SEC-013 | The system shall minimise data, apply agreed audit controls and preserve team-level results while identifying unresolved privacy obligations. | Research privacy recommendation. | P0 | Privacy review against a resolved data inventory and decision register. |
| SEC-014 | Public or team-configured data display shall be configurable before publication rather than silently broadening the player-data boundary. | ADR 003 unresolved configurability. | P1 | Test disabled, enabled and restricted public-player configurations once approved. |

## 9. Offline, backup, recovery and reporting requirements

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| NFR-001 | The organiser application shall allow organiser result entry while offline and shall publish changes when connectivity is available. | Research offline workflow. | P0 | Work through result entry with connectivity disabled and inspect later publication. |
| NFR-002 | Only one organiser shall be allowed to edit a given tournament at a time. | Research editing concurrency rule. | P0 | Attempt concurrent edits and verify mutual exclusion. |
| NFR-003 | The public view shall indicate when it was last updated while the organiser is offline. | Research offline publication requirement. | P1 | Inspect the public view during an offline organiser session. |
| NFR-004 | The system shall have an approved mechanism to reconcile or transfer online team submissions received while the organiser is offline. | Research unresolved sync case. | P1 | Execute the approved mechanism in a future review; currently an unresolved decision. |
| NFR-005 | Backups shall be created automatically after each confirmed match. | Research selected recovery expectation. | P0 | Confirm matches and inspect backup creation evidence. |
| NFR-006 | Recovery on another device from a backup shall be available after organiser-device failure. | Research recovery requirement. | P0 | Perform a controlled restoration from a test backup. |
| NFR-007 | The specification shall not claim that work since the latest backup is preserved; work loss remains a known operational limitation until a target is approved. | Research backup assumption. | P0 | Document restoration and verify restoration boundaries in test. |
| NFR-008 | Backup location and operating responsibility shall be recorded as unresolved until an approved decision exists. | ADR 003 and research gap. | P0 | Review the decision register and affected requirements; no hosting is claimed. |
| NFR-009 | Public users shall be able to export or print PDF reports and use printable views for fixtures, confirmed results, tables, final placings, match sheets and player statistics. | Research public-reporting requirement. | P1 | Inspect each report type in PDF and printable view. |
| NFR-010 | CSV export shall not be implemented or offered by the future application. | Research CSV exclusion. | P1 | Search public and application report/export options for CSV. |
| NFR-011 | Accessibility scope and conformance target shall be agreed before implementation rather than inferred from WCAG 2.2 or a checklist. | Research remaining gap. | P1 | Assess a resolved standard and test plan once approved. |
| NFR-012 | Capacity, performance, availability and recovery targets shall be agreed with stakeholders before implementation; the specification shall not invent thresholds. | Research quality and operational gaps. | P1 | Review approved targets and execute corresponding future tests. |
| NFR-013 | The public view shall remain read-only for public users. | ADR 002. | P0 | Attempt public mutations and verify denial or absence of edit controls. |

## 10. Sources and limitations

- [Project requirements research brief](../copilot/003-project-requirements/001-research-brief.md):
  primary requirements evidence, reconciled direction and remaining gaps.
- [Implementation plan](../copilot/003-project-requirements/001-implementation-plan.md):
  approved scope and acceptance boundaries for this specification.
- [ADR 001 — Desktop application approach](../adr/001-desktop-application-approach.md):
  Accepted .NET MAUI Blazor Hybrid direction for the organiser host, Windows
  primary and tablet targets possible.
- [ADR 002 — Administration and public view](../adr/002-administration-and-public-view.md):
  Accepted organiser-facing administration and separate read-only public view.
- [ADR 003 — Player data and public statistics boundary](../adr/003-player-data-and-public-statistics.md):
  Accepted boundary for private player data and limited public player statistics;
  unresolved privacy and operational details remain non-decisions.
- [NASA requirements guidance](https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/)
  and [NASA verification-matrix guidance](https://www.nasa.gov/reference/appendix-d-requirements-verification-matrix/):
  general requirements/verification principles, not system-specific decisions.
- [GOV.UK user-story guidance](https://www.gov.uk/service-manual/agile-delivery/writing-user-stories):
  stakeholder and actor guidance.
- [Swim England 2025 water-polo update](https://www.swimming.org/waterpolo/latest-water-polo-updates/):
  example English-club changes; actual competition conditions are required.
- [British Water Polo League rules](https://www.bwpl.org/rules.html):
  league-specific examples for points and shootouts, not universal rules.
- [World Aquatics competition regulations index](https://www.worldaquatics.com/rules/competition-regulations):
  current applicability and clauses are not established because readable current
  regulations text was unavailable.
- [GOV.UK data-protection guidance](https://www.gov.uk/data-protection):
  general evidence requiring jurisdiction and controller assessment.
- [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/):
  candidate web accessibility guidance, with no approved conformance target.
- [NCSC backup guidance](https://www.ncsc.gov.uk/collection/small-organisations-guide-to-cyber-security/backing-up-your-data):
  general backup and restoration evidence.

Research limitations include:

- no application source or tests were available;
- the repository does not demonstrate implemented behaviour;
- current governing-body rules were not verified;
- exact privacy obligations and children's-data handling were not established;
- the ICO research attempts received HTTP 403 and were not used as verified
  findings; and
- external examples were not treated as universal requirements.

## 11. Lightweight verification matrix

| Area | Representative requirements | Verification method | Current status |
| --- | --- | --- | --- |
| Tournament workflow | FR-001 to FR-034 | Requirement-by-requirement workflow review and future system tests | Requirements defined; implementation not tested |
| Competition rules | CR-001 to CR-013 | Rule-profile inspection and future scenario tests | Selected direction defined; actual rules unresolved |
| Privacy and access | SEC-001 to SEC-014 | Permission, audit and data-flow review | Boundary selected; controls and compliance unresolved |
| Offline and recovery | NFR-001 to NFR-008 | Future connectivity/restoration tests | Selected expectations defined; targets/mechanism unresolved |
| Public and export reports | NFR-009 to NFR-013 | View/export inspection and future accessibility testing | Direction defined; target and environment unresolved |
| Source reconciliation | Sources and decision register below | Link and traceability review | Complete for this draft; external rules require later evidence |

## 12. Unresolved decisions register

| ID | Decision required | Affected requirements | Resolution route |
| --- | --- | --- | --- |
| UD-001 | Exact public/privacy configurability and applicable privacy controls | SEC-003, SEC-006, SEC-008, SEC-013, SEC-014 | Privacy and stakeholder decision; assess jurisdictions and children's data. |
| UD-002 | Storage, publication and hosting topology | NFR-001, NFR-003, NFR-005, SEC-005 | Architecture decision with operating and security evidence. |
| UD-003 | Synchronisation, publication trigger and offline team-submission conflict handling | FR-004, FR-010, NFR-001, NFR-003, NFR-004 | Define mechanism and test scenarios before implementation approval. |
| UD-004 | Team invitation and shared-account security or identity implementation | FR-005, FR-028, SEC-002, SEC-004 | Define identity, invitation lifecycle and team-scoped controls. |
| UD-005 | Organiser identity and role model beyond device sign-in and shared tournament permissions | FR-002, SEC-001, SEC-002 | Resolve with the selected desktop and account boundary. |
| UD-006 | Exact fallback tie-break sequence and tied-placement final handling | CR-006, CR-007, CR-013 | Obtain actual competition rules and authorised decision process. |
| UD-007 | Actual competition, eligibility and match-sheet fields | CR-001, FR-015, FR-019 | Confirm the competition rule source and approved match-sheet profile. |
| UD-008 | Scheduling constraints, publication delay and exact offline-update behaviour | FR-017, FR-033, CR-011, CR-012, NFR-001, NFR-003 | Establish stakeholder profiles and approved technical mechanisms. |
| UD-009 | Public publication delay | SEC-005, NFR-003 | Set only after publication topology and operating targets are approved. |
| UD-010 | Retention period, deletion verification and backup expiry | SEC-009 to SEC-012 | Set measurable period and operating responsibility with privacy expertise. |
| UD-011 | Encryption at rest and lost-device risk controls | SEC-007, SEC-008 | Conduct lost-device and backup assessment; do not infer a prior choice. |
| UD-012 | Backup location and operating responsibility | NFR-005 to NFR-008 | Record approved location and owner for future implementation planning. |
| UD-013 | Recovery time and data-loss tolerances | NFR-006 to NFR-008 | Agree measurable recovery targets and test conditions. |
| UD-014 | Measurable capacity, performance and availability targets | NFR-002, NFR-011, NFR-012 | Define representative event loads and operating conditions. |
| UD-015 | Accessibility scope and conformance target | NFR-011 | Assess the desktop and web experiences and approve a standard/test process. |
| UD-016 | Applicable British, Scottish, Welsh or World Aquatics rules and editions | CR-001 to CR-013 | Obtain readable authoritative rule sources for the target competition. |
| UD-017 | Exact handling of forfeits, sanctions, exceptional results and rule changes | FR-025, FR-030, CR-002, CR-006 | Confirm actual event authority and represent the outcomes as configurable rules. |
