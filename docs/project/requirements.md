# Water Polo Tournament Manager — Requirements Specification

**Document status:** Draft operational requirements
**Version:** 1.1  
**Date:** 21 December 2026

> This specification describes planned tournament operations. Implementation
> choices, delivery mechanisms and privacy controls remain subject to later
> approval. Fees and payments are outside scope.

## 1. Purpose and objectives

The water polo tournament requirements are intended to reduce the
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
| Governance owner | Authorise organiser and tournament administration arrangements. |

The actor “organiser” includes users with organiser permissions; the actor
“team representative” is the authorised representative of one team.

## 3. Scope and exclusions

### In scope

- multi-tournament and multi-division management;
- tournament, team, player, squad, fixture, match-sheet and result workflows;
- configurable group standings, placement finals and advancement;
- organiser offline work and later publication;
- public reporting and printable reports;
- player privacy, retention, audit and correction considerations; and
- operational quality targets only where approved or as future decision points.

### Exclusions

- fees, subscriptions, payments or payment processing;
- an implemented product or current-operational claim;
- a universal British or international rule set;
- settlement of delivery, operational or publication mechanisms;
- settlement of legal basis, exact privacy controls or accessibility
  conformance targets;
- measurable capacity, performance, recovery or retention targets; and
- tournament-data export beyond the approved reports.

## 4. Assumptions and terminology

- **Confirmed result:** a result accepted by an organiser and permitted to
  update the published tournament state.
- **Tournament squad:** the players eligible to represent a team in a particular
  tournament. A tournament squad is separate from the players selected for an
  individual match.
- **Match team:** the players selected from a tournament squad for a particular
  match.
- **Team representative:** the person authorised to represent a team and select
  its match team.
- **Team sheet:** the tournament squad submitted for a team in a tournament.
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

- **P0 — required selected direction:** the tournament operation must satisfy it.
- **P1 — expected release capability:** required unless a bounded decision
  changes the scope.
- **P2 — conditional enhancement:** required only for an approved option or
  configuration.

Examples of competitors or governing bodies are evidence sources, not required
universal rules.

## 6. Functional requirements

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| FR-001 | Tournament operations shall allow an organiser to create, reopen and manage a tournament. | Research workflow; retained history and correction needs. | P0 | Review organiser workflows and record/reopen a test tournament. |
| FR-002 | Tournament operations shall allow multiple organisers to manage authorised tournaments and one organiser to invite or remove another organiser. | Research: shared organiser management. | P1 | Permission test across multiple organisers and the governance owner. |
| FR-003 | Tournament operations shall allow a tournament to contain divisions and a division to contain separately entered team lists and groups. | Research reconciled direction; multiple-division example. | P0 | Inspect a test tournament with divisions and separate teams/groups. |
| FR-004 | Tournament operations shall allow organisers to invite teams and record acceptance or decline. | Research workflow. | P0 | Exercise both accepted and declined responses. |
| FR-005 | An authorised representative shall be able to accept a team invitation or be authorised to represent the team by an organiser. | Research team-authorisation workflow. | P1 | Verify both authorised representative routes. |
| FR-006 | A team shall be registered only after it accepts, submits its team sheet and an organiser approves it. | Research registration definition. | P0 | Demonstrate the accepted, submitted and approved states. |
| FR-007 | Tournament operations shall allow an organiser to close registration and generate fixtures for registered teams despite unanswered invitations. | Research workflow. | P1 | Close registration with unanswered invitations and inspect only registered teams in the draft. |
| FR-008 | Tournament operations shall allow an organiser to add a team after registration closes, including after play begins, while preserving played matches and adjusting affected fixtures. | Research late-team workflow. | P1 | Add a team to a started tournament and compare preserved/changed matches. |
| FR-009 | Each team shall have one tournament-specific squad for each tournament. | Research squad requirement. | P0 | Inspect separate squads for the same team across two tournaments. |
| FR-010 | An authorised team representative shall be able to edit the team's tournament squad while the tournament is open to squad changes. | Research squad lifecycle. | P0 | Verify team-representative and organiser edit permissions. |
| FR-011 | A squad change awaiting approval shall not remove the published fixture set or replace the match team already recorded for an earlier match. | Research pending-approval rule. | P0 | Submit a pending change and verify fixtures and earlier match teams remain available. |
| FR-012 | Organisers shall approve squad changes before they become authoritative for future match-team selections. | Research squad workflow. | P0 | Verify unapproved, approved and rejected change states. |
| FR-013 | Later squad changes shall preserve every player and match team recorded on earlier match sheets and results. | Research correction and historical-preservation rule. | P0 | Compare earlier match sheets and results after a later squad change. |
| FR-014 | An authorised team representative shall receive a clear indication that a match sheet requires review when the match-team selection changes after printing but before that match. | Research match-sheet workflow. | P1 | Change a printed match team and verify review and reprint availability. |
| FR-015 | The exact player fields and eligibility data retained in a tournament squad shall be decided against the applicable competition rules. | Research unresolved match and eligibility fields. | P0 | Review the approved competition profile and verify it identifies unresolved fields or required values. |
| FR-016 | Tournament operations shall assign teams to groups according to the approved tournament configuration and allow authorised organisers to adjust the assignment. | Research configurable grouping. | P0 | Inspect automatic and manually adjusted group assignments. |
| FR-017 | Tournament operations shall generate fixtures after registration and allow organisers to adjust them. | Research fixture workflow. | P0 | Generate a fixture set and inspect approved organiser changes. |
| FR-018 | Tournament operations shall create a match sheet once a fixture is determined and both authorised match teams are selected. | Research match-team workflow. | P0 | Generate the fixture and verify the corresponding printable match sheet. |
| FR-019 | Match-sheet fields shall follow the approved competition profile and shall remain explicit rather than infer a full timed event log or unsupported fields. | Research unresolved match-sheet fields. | P0 | Review the approved profile and inspect the documented match-sheet fields. |
| FR-020 | Match penalties shall use the terminology and meaning approved for the applicable competition. | Research unresolved terminology. | P0 | Compare match terminology with the approved competition profile. |
| FR-021 | Player-goal fields shall follow the approved competition profile rather than impose an unspecified period model. | Research unresolved match-statistic model. | P0 | Inspect the approved profile and verify it defines the player-goal representation. |
| FR-022 | Player-exclusion fields and any penalty-foul relationship shall follow the approved competition profile. | Research unresolved match-statistic model. | P0 | Review the approved profile and verify exclusion and penalty-foul treatment. |
| FR-023 | Match confirmation shall prevent more than the applicable competition limit for exclusions recorded against one player in that match. | Research selected validation. | P0 | Exercise the approved competition limit and verify confirmation is prevented when exceeded. |
| FR-024 | Match confirmation shall not be allowed to declare an ordinary result whose team score conflicts with the participating players' recorded goals. | Research selected validation. | P0 | Compare mismatched and matched totals and verify confirmation states. |
| FR-025 | Tournament operations shall support an organiser-recorded no-show or awarded result that bypasses ordinary goal matching when the applicable tournament profile permits it. | Research exceptional-result configuration. | P1 | Configure an approved exception and verify the bypass and audit record. |
| FR-026 | Only an organiser-confirmed result shall update public standings or public match state. | Research public publication workflow. | P0 | Confirm then revert a result and verify public/private state transitions. |
| FR-027 | Public reports shall show fixtures, confirmed scores, group tables and upcoming matches. | Research reconciled direction. | P0 | Inspect public reports after confirming selected matches. |
| FR-028 | Teams shall be able to see both per-match and tournament-total statistics for their own players. | Research team information requirement. | P0 | Compare team representative views with another team's data. |
| FR-029 | Once all results are confirmed, tournament operations shall publish final placings and identify the configured winner. | Research final-report workflow. | P0 | Complete a test tournament and verify final placings/winner. |
| FR-030 | Tournament operations shall allow an organiser to reopen a tournament and change an official result. | Research correction workflow. | P0 | Reopen, alter a confirmed result and verify standings/report updates. |
| FR-031 | A result correction shall preserve an audit trail and shall not silently change historical match records or earlier periods. | Research correction and historical needs. | P0 | Inspect change history before and after a correction. |
| FR-032 | After player data is deleted, a correction shall use remaining data, shall not recreate deleted player records and shall mark the correction unverifiable against deleted data. | Research correction rule. | P0 | Remove test player data and verify a correction can occur without recreation or unverifiable-goal claims. |
| FR-033 | Tournament operations shall record when a fixture changes and notify affected teams. | Research scheduling workflow. | P1 | Change a published fixture and verify affected-team notification. |
| FR-034 | Tournament operations shall preserve already played matches when a team withdraws or is added and require an organiser decision for remaining treatment. | Research withdrawal/late-team guidance. | P1 | Exercise withdrawal and late-team scenarios and inspect organiser decisions. |
| FR-035 | An authorised team representative shall select the match team for an individual match from that team's tournament squad. | Engineer clarification. | P0 | For a test match, compare the selected match team with the tournament squad and verify representative authority. |
| FR-036 | A match shall retain the match team used for that match even if the tournament squad later changes. | Engineer clarification. | P0 | Change a later squad and compare the retained earlier match team and result. |
| FR-037 | Copying a tournament squad shall create an independent destination squad and shall not copy or receive later source-squad changes. | Engineer clarification. | P0 | Copy a squad, change the source and destination separately, and verify they remain independent. |
| FR-038 | A tournament squad shall have no product-imposed size limit. | Engineer clarification. | P0 | Attempt to add or copy squads of varied sizes and verify no size limit is imposed; unresolved competition limits remain explicit. |
| FR-039 | The accepted organiser client is a standalone Blazor WebAssembly Progressive Web App for link-first browser/PWA use, with Windows primary and macOS and Android optional. This is a planned replacement for MAUI and does not claim that any browser or PWA capability has been implemented or verified. | Engineer PWA selection and platform clarification. | P0 | Documentation review and a future published-build browser/platform matrix; no platform claim is accepted without execution evidence. |
| FR-040 | For emergency offline result work, the organiser shall open the application, log in and load the relevant tournament while online before connectivity is lost. The identity, offline-authorisation, local-storage and reconciliation mechanisms remain unresolved. | Engineer clarification on offline preconditions. | P0 | Reproduce a prepared emergency-offline workflow once the browser/PWA environment and mechanisms exist; missing prerequisites remain blocked/not run. |

## 7. Competition and configurable rules

Fixed water-polo game rules and competition eligibility shall be determined
by the applicable competition authority and shall not be organiser-configurable.
Organisers may configure tournament structure and decisions that the tournament
profile expressly places under their authority. Competition-specific rules,
including the authoritative source and edition, shall remain explicit in the
tournament rule profile rather than inferred from another event.

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| CR-001 | The tournament profile shall record the applicable competition-rule authority and edition used by the tournament. | Research rule-source gap. | P0 | Inspect a tournament profile showing the authority and edition. |
| CR-002 | Organisers shall be able to configure points, ranking and advancement rules per tournament. | Research configurable competition rule. | P0 | Create tournaments with different configurations and compare standings. |
| CR-003 | Tournament profiles shall support groups followed by placement finals and configurable groups, divisions and meetings between teams. | Research selected competition format. | P0 | Build a group-and-final test tournament and verify each configured mapping. |
| CR-004 | Organisers shall be able to configure which group positions meet in placement finals and fill slots from confirmed standings. | Research selected final mapping. | P0 | Configure final mappings and verify confirmed standings populate them. |
| CR-005 | A correction changing a group result shall update unplayed final slots automatically and alert the organiser if a played final's result may be affected. | Research selected final-correction behaviour. | P0 | Change a group result before and after an affected final is played. |
| CR-006 | Tournament profiles shall support a configurable fallback sequence for unresolved ties. | Research configurable ranking need. | P1 | Define a test profile and verify its approved sequence; an unresolved tie shall not imply a default. |
| CR-007 | Goal difference shall be available as a configurable tie-break criterion. | Research desired criterion. | P1 | Configure and verify the criterion in a test standings table. |
| CR-008 | Any handling of drawn matches or shootouts shall follow the applicable competition rules and shall not impose a universal shootout rule. | Research shootout workflow. | P0 | Inspect the competition profile and verify unsupported shootout assumptions are unresolved or explicitly configured. |
| CR-009 | Any shootout or drawn-match fields shall be recorded separately from ordinary match goals unless the applicable competition authority requires otherwise. | Research unresolved match model. | P0 | Review the match profile against the approved competition rules. |
| CR-010 | Points and tie-resolution configuration shall not silently use another competition or governing body's example as a default. | Example competitions are non-universal evidence. | P0 | Inspect a new tournament profile and verify no unapproved default rule is applied. |
| CR-011 | Tournament operations shall flag unresolved scheduling conflicts in draft schedules and shall prevent publication of a schedule with unresolved conflicts. | Research scheduling requirement. | P0 | Introduce an unsatisfied constraint and verify draft flagging and blocked publication. |
| CR-012 | Tournament operations shall consider pool availability, match length and breaks between matches when a schedule is generated, with exact constraints configurable. | Research scheduling constraints. | P1 | Inspect a generated schedule against the configured constraints and conflicts. |
| CR-013 | A tied placement final shall not assume a universal resolution method; the tournament profile shall define the authorised handling. | Research and example differences. | P0 | Verify an unresolved tied-final decision is recorded as unresolved or configured in the tournament. |


## 8. Access, privacy and security requirements

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| SEC-001 | Organiser actions shall be restricted to organisers authorised for the relevant tournament. | Research access requirement. | P0 | Verify authorised and unauthorised organiser operations. |
| SEC-002 | Changes shall identify the authorised organiser or team representative responsible, without treating a shared team representative role as a particular person. | Research audit requirement. | P0 | Review change records for organiser and team actions. |
| SEC-003 | Player names and player statistics shall be available only to organisers and authorised representatives of the player's own team for that tournament, subject to approved public configurability. | Research privacy requirement. | P0 | Test team-scoped access and a cross-team denial. |
| SEC-004 | Team representatives shall access only invited tournaments and shall not retrieve another team's private player data. | Research team-access requirement. | P0 | Exercise team and cross-team access scenarios. |
| SEC-005 | Public tournament team results shall be publicly readable without automatically publishing private player data. | Research public-reporting requirement. | P0 | Inspect public reports and verify private player fields are excluded unless approved. |
| SEC-006 | Public reporting shall not publish personal fields beyond the explicitly approved player fields. | Research privacy requirement. | P1 | Compare a public report with the approved public-field set. |
| SEC-007 | Private player data shall receive an approved protection level for access and handling. | Research privacy requirement. | P0 | Review the approved controls and unresolved boundary decisions. |
| SEC-008 | The applicable retention and protection controls shall be approved before they are treated as selected requirements. | Privacy decision remains unresolved. | P0 | Documentation review confirms no unsupported protection or retention claim. |
| SEC-009 | Player names and statistics shall be removed after the approved tournament retention period, while team-level results remain. | Research retention requirement. | P0 | Configure a test retention period and verify the approved post-period state. |
| SEC-010 | The retention period shall start when the tournament closes and restart if it is reopened and closed again. | Research retention requirement. | P0 | Close, reopen and close a test tournament and inspect expiry timing. |
| SEC-011 | Expired player details shall be removed from change history while non-identifying audit information remains. | Research correction requirement. | P0 | Inspect change history after expiry. |
| SEC-012 | Retained copies of tournament information shall not restore expired private player fields. | Research retention requirement. | P1 | Review retained information after expiry and verify player fields remain unavailable. |
| SEC-013 | The tournament information shall minimise private player data, apply approved audit controls and preserve team-level results. | Research privacy recommendation. | P0 | Privacy review against the resolved data inventory and decision register. |
| SEC-014 | Public or team-configured data display shall be approved before publication rather than silently broadening the player-data boundary. | Research unresolved configurability. | P1 | Test disabled, enabled and restricted public-player configurations once approved. |
| SEC-015 | Organiser actions shall be attributed to the authenticated application login account used to authorise the action, not assumed to be the local operating-system account. The identity provider, account lifecycle and offline authorisation remain unresolved. | Engineer application-account-attribution clarification; reconcile with the historical device-account text in ADR 003. | P0 | Inspect authenticated organiser audit records and server authorization; provider and offline prerequisites remain blocked until selected. |

## 9. Interrupted operations, continuity, recovery and reporting requirements

| ID | Requirement | Source/rationale | Priority | Verification |
| --- | --- | --- | --- | --- |
| NFR-001 | Organisers shall be able to record result work when normal reporting is unavailable and shall reconcile that work once reporting becomes available. | Research offline workflow. | P0 | Work through a reporting interruption and inspect the reconciled result. |
| NFR-002 | Organisers shall be able to update different matches concurrently in the same tournament. When two organisers submit conflicting changes to the same match version, the first successfully saved change shall be accepted and a conflicting later save shall warn before it can overwrite the prior change; the later organiser's work shall be retained for review. The exact match-version, provider transaction and conflict-review mechanisms remain unresolved. | Engineer concurrency clarification replacing tournament-wide mutual exclusion. | P0 | Exercise different-match concurrent saves and same-match stale submissions; verify at-most-one accepted first save and an explicit warning before overwrite. |
| NFR-003 | Published tournament information shall indicate when its latest confirmed update occurred during an organiser reporting interruption. | Research offline publication requirement. | P1 | Review published information during an interrupted reporting scenario. |
| NFR-004 | The approved reconciliation process shall resolve team submissions received during an organiser reporting interruption. | Research unresolved reconciliation case. | P1 | Exercise an approved reconciliation scenario; unresolved process remains explicit. |
| NFR-005 | Confirmed match work shall be protected by an approved continuity process. | Research recovery expectation. | P0 | Confirm matches and inspect the approved continuity evidence. |
| NFR-006 | Tournament work shall be recoverable after an organiser is unable to continue from the working location. | Research recovery requirement. | P0 | Exercise a controlled recovery scenario. |
| NFR-007 | The specification shall not claim that work since the latest confirmed continuity point is preserved; loss remains a known limitation until an approved target is set. | Research continuity assumption. | P0 | Document and verify the approved recovery boundary. |
| NFR-008 | Continuity responsibility and operating arrangements shall remain unresolved until an approved decision exists. | Research continuity gap. | P0 | Review the decision register and affected requirements. |
| NFR-009 | Organisers and public readers shall be able to receive printable reports for fixtures, confirmed results, tables, final placings, match sheets and permitted player statistics. | Research reporting requirement. | P1 | Inspect each report type in the approved printable format. |
| NFR-010 | Tournament-data export formats shall remain outside the scope unless separately approved. | Research export exclusion. | P1 | Review report and export scope for unapproved formats. |
| NFR-011 | Accessibility scope and conformance targets shall be agreed before operational acceptance rather than inferred from an external checklist. | Research quality gap. | P1 | Assess an approved accessibility standard and test plan. |
| NFR-012 | Capacity, performance, availability and recovery targets shall be agreed with stakeholders; this specification shall not invent thresholds. | Research quality and operational gaps. | P1 | Review approved targets and execute corresponding future tests. |
| NFR-013 | Public tournament reports shall remain read-only for public users. | Research public-access requirement. | P0 | Attempt public changes and verify edit controls are absent or denied. |

## 10. Sources and limitations

The retained source/rationale fields in this specification describe the
requirements evidence and reconcile it with the unresolved decision register.
Historical lifecycle records and existing design decisions are not reproduced
as requirements. They do not establish competition-specific game rules or
universal operational targets.

Research limitations include:

- no implementation or test evidence was considered in this revision;
- current governing-body rules were not verified;
- exact privacy obligations and children's-data handling were not established;
- external examples were not treated as universal requirements.

## 11. Lightweight verification matrix

| Area | Representative requirements | Verification method | Current status |
| --- | --- | --- | --- |
| Tournament workflow | FR-001 to FR-040 | Requirement-by-requirement workflow review and future operational tests | Requirements defined; implementation not tested |
| Competition rules | CR-001 to CR-013 | Rule-profile inspection and future scenario tests | Selected direction defined; actual rules unresolved |
| Privacy and access | SEC-001 to SEC-015 | Permission, audit and data-flow review | Boundary selected; controls and compliance unresolved |
| Interrupted operations and recovery | NFR-001 to NFR-008 | Future interruption/restoration tests | Selected expectations defined; targets/mechanism unresolved |
| Public and export reports | NFR-009 to NFR-013 | View/export inspection and future accessibility testing | Direction defined; target and environment unresolved |
| Source reconciliation | Sources and decision register below | Traceability review | Complete for this draft; external rules require later evidence |
| PWA organiser client and browser/platform scope | FR-039 to FR-040; SEC-015 | Platform, preparation and attribution review | PWA is accepted replacement, but implementation and runtime evidence are not established |

## 12. Unresolved decisions register

| ID | Decision required | Affected requirements | Resolution route |
| --- | --- | --- | --- |
| UD-001 | Exact public/privacy configurability and applicable privacy controls | SEC-003, SEC-006, SEC-008, SEC-013, SEC-014 | Privacy and stakeholder decision; assess jurisdictions and children's data. |
| UD-002 | Publication timing and operating arrangements | NFR-001, NFR-003, NFR-005, SEC-005 | Approve publication arrangements with operating and security evidence. |
| UD-003 | Publication timing and offline team-submission conflict handling | FR-004, FR-010, NFR-001, NFR-003, NFR-004 | Define approved reconciliation rules and test scenarios. |
| UD-004 | Team invitation and representative-authorisation arrangements | FR-005, FR-028, SEC-002, SEC-004 | Define representative lifecycle and team-scoped controls. |
| UD-005 | Organiser authority model beyond shared tournament permissions | FR-002, SEC-001, SEC-002 | Resolve the approved organiser role model. |
| UD-006 | Exact fallback tie-break sequence and tied-placement final handling | CR-006, CR-007, CR-013 | Obtain actual competition rules and authorised decision process. |
| UD-007 | Actual competition, eligibility and match-sheet fields | CR-001, FR-015, FR-019 | Confirm the competition rule source and approved match-sheet profile. |
| UD-008 | Scheduling constraints, publication delay and exact interrupted-operation behaviour | FR-017, FR-033, CR-011, CR-012, NFR-001, NFR-003 | Establish stakeholder profiles and approved operating arrangements. |
| UD-009 | Public publication delay | SEC-005, NFR-003 | Set only after approved publication arrangements and operating targets. |
| UD-010 | Retention period, deletion verification and retained-copy expiry | SEC-009 to SEC-012 | Set measurable period and operating responsibility with privacy expertise. |
| UD-011 | Protection of private player data and risk controls for unavailable or exposed information | SEC-007, SEC-008 | Conduct the approved privacy and risk assessment; do not infer a prior choice. |
| UD-012 | Continuity responsibility and operating arrangements | NFR-005 to NFR-008 | Record approved responsibility and arrangements. |
| UD-013 | Recovery time and data-loss tolerances | NFR-006 to NFR-008 | Agree measurable recovery targets and test conditions. |
| UD-014 | Measurable capacity, performance and availability targets | NFR-002, NFR-011, NFR-012 | Define representative event loads and operating conditions. |
| UD-015 | Accessibility scope and conformance target | NFR-011 | Assess the approved reporting and tournament experiences and approve a standard/test process. |
| UD-016 | Applicable competition authority and rule edition | CR-001 to CR-013 | Obtain readable authoritative rule sources for the target competition. |
| UD-017 | Exact handling of forfeits, sanctions, exceptional results and rule changes | FR-025, FR-030, CR-002, CR-006 | Confirm actual event authority and represent the outcomes as configurable rules. |
| UD-018 | Relationship between tournament-squad membership and tournament registration | FR-006, FR-009, FR-035 | Confirm whether registration and squad membership are separate or linked. |
| UD-019 | Fields copied when one tournament squad is copied to another | FR-037 | Define the approved starting fields and verify fields not included remain explicit. |
| UD-020 | Match-selection eligibility within a tournament squad | FR-035, FR-038 | Confirm competition and tournament rules governing eligible match-team selection. |
| UD-021 | Identity provider, application-account lifecycle and offline authorisation | SEC-002, SEC-015, NFR-001, NFR-005 | Engineer selected application-login attribution and online access, but provider, provisioning, revocation and offline authorisation are unresolved. | Identify and approve the provider/account model and server-enforced offline rules; reconcile historical ADR 003 device-account attribution. |
| UD-022 | Offline reconciliation and stale-change handling | NFR-001, NFR-002, NFR-003, NFR-004, NFR-005 | Online first-save/warn behavior is selected; offline reconciliation, conflict and team-submission policies are unresolved. | Approve the reconciliation contract and scenarios, including retained work and stale submission review. |
| UD-023 | Local browser/PWA storage and durability | FR-040, NFR-001, NFR-005, NFR-006, SEC-007 | Browser/PWA asset and data storage is not yet selected or verified; storage eviction and clearing are limitations. | Select the local storage mechanism and protection/retention behavior; verify preparation, clearing, interruption and lost-device routes. |
| UD-024 | Match version, provider and transaction semantics | NFR-002 | Optimistic concurrency and server transactions are candidates, not selections. | Verify the database provider's version/token semantics and approve match and shared-invariant transaction boundaries and conflict interface. |
| UD-025 | Continuity targets and recovery boundaries | NFR-005, NFR-006, NFR-007, NFR-008 | No recovery time or acceptable loss target was specified. | Agree measurable continuity targets and operational responsibility; do not infer RTO/RPO values. |
