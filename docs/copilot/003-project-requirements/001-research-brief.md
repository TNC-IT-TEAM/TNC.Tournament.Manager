# Research brief: project requirements

## Understanding and recommendation

The engineer wants research to inform a Markdown requirements document under
`docs\project` for the **future** water polo tournament manager. The focus is
British club-run tournaments. The document should cover objectives, functional,
non-functional and security requirements, informed by good requirements
practice, other tournaments and relevant rules. Existing behaviour is context,
not the limit of the recommendations. The engineer identified reduced
administration, more accurate standings and easier communication as desired
improvements. Fees and payments are outside the application.

The engineer confirmed this understanding and subsequently selected a
configurable approach to access: player names and statistics should be
privately available to organisers and each team's authorised representatives,
with representatives restricted to their own team's players using one shared
account per team, reused across tournaments. Only teams invited to a
tournament should have access to it; they retain access to their own player
statistics after the event until the player-data retention period expires.
Team-level results should be public. The extent of configurability remains
open. This selection does not authorise publishing player information.
Organisers should set a retention period; after expiry, player names and
statistics are deleted while team-level results remain. Player details should
also be removed from change history, leaving only non-identifying audit
information, and backups containing expired player data should be removed or
expired. The period starts when the organiser closes the tournament and
restarts if the tournament is reopened and closed again. Deletion verification
remains to be established. Public match and tournament statistics may include
player names, goals, exclusions and penalties. This is a later selected
qualification to the earlier private/public boundary and changes that boundary
only where the public result is described. Expiry affects a player's records for that
tournament only; other tournaments' records remain until their own periods
expire.
The engineer selected protection for network transfers but no specific
encryption-at-rest requirement. The resulting risk to player data on lost
devices and backups remains to be assessed; this is not a claim that stored
data must be unencrypted or that applicable privacy obligations are met.
The organiser application should rely on the device's sign-in rather than a
separate application sign-in. Roster and result changes should be recorded
with the account and time: organiser actions use the device account, while
team actions use the shared team account. Neither identifies a particular
person when its account is shared.

The engineer described the target workflow: an organiser creates a tournament,
invites teams, agrees and publishes its rules, receives team sheets in advance,
and schedules fixtures. The application should manage invitations, sending
them by email or providing links for organisers to share. Teams can accept or
decline in the application. A team can create its shared account through an
invitation, or an organiser can create it. Team sheets can be submitted online
or entered by the organiser. A team manager or coach accepts the invitation and
then updates its team sheet. A team is registered when it has accepted and
submitted its team sheet and the organiser has approved it. The organiser
generates fixtures once teams have registered, but may close registration
despite unanswered invitations and generate for registered teams. The
organiser may add a team after registration closes, including after play has
begun, while preserving already played matches and adjusting fixtures as
needed. Multiple organisers may manage the same or different tournaments.
They share tournament-management permissions. An existing organiser can invite
another organiser, and the system owner can add or remove organisers.

Each team provides one roster for the tournament. Teams can edit their
submitted rosters until the tournament starts; afterward only organisers can
change them. A team change to an approved sheet requires fresh organiser
approval; published fixtures remain available while approval is pending, and
match sheets may be printed using the last approved roster. Changes must
preserve the players recorded for earlier match sheets and results. The
organiser should be alerted to reprint a sheet if an approved roster changes
after printing but before that match. The engineer selected an under-18 or
over-18 indication in
addition to player name and cap number, clarifying that the latter category
includes players who are exactly 18; use **under 18** and **18 or older**.
The engineer provided a completed match sheet as a concrete example; it shows
teams, players, goals, timed match events and officials. Personal details from
the example are not reproduced here.

The application should create a match sheet once the fixture is determined
and both team sheets are available, and print it before the match. The paper
sheet is completed during play; afterward, individual data are entered into
the application, rather than requiring live digital entry. The engineer
selected entry of the final score and player statistics, including goals,
exclusions, penalties and cards, rather than the full timed event log and
match officials. Goals are entered as a match total per player, not by period.
Player penalties mean penalty fouls conceded, not individual penalty-shot
outcomes. Exclusions are recorded as a total per player; a penalty foul counts
toward that total.
The engineer specified a limit of three exclusions per player per match and
selected prevention of confirmation if more than three are entered. Other
match-sheet fields to capture remain open. Results update the public
tournament state after organiser confirmation. The public view should include
fixtures, confirmed scores, group tables and upcoming matches. Teams should
see both per-match and tournament-total statistics for their own players.
Once all results are confirmed, the application should publish final placings
and the winner.

For an ordinary result, confirmation must be prevented if a team's score does
not match the total of its players' goals. The engineer selected a separately
recorded no-show or awarded result that can bypass this matching rule when
the tournament configuration permits it. The available configuration and
handling of exceptional results still need definition. An organiser may reopen
a closed tournament for corrections, including after player data is deleted.
After deletion, score corrections may use remaining data without player-goal
validation and must be marked unverifiable against the deleted data; deleted
player data must not be recreated merely to perform the correction.

The selected competition format is groups followed by placement finals. One
tournament may run over multiple days and use pools at multiple venues. The
application should support multiple active tournaments. It may
have multiple divisions, each with its own groups and finals; all divisions
use the same tournament rules, and each division needs a separate team entry.
The application should assign teams to groups
automatically and allow organisers to adjust them. It should balance group
sizes, with grouping configurable per tournament. The application should
generate fixtures that organisers can
adjust, accounting for pool availability, match length, breaks between matches
and teams not playing simultaneously. The engineer did not select travel
time between venues as a scheduling constraint. If constraints cannot all be met, it
should produce a draft with conflicts marked; manually introduced conflicts
likewise remain in a flagged draft. Schedules with unresolved conflicts must
not be published. Points and the resolution of ties are configurable per
tournament; goal difference is a desired tie-break criterion. An example
points scheme is three for a win, two for a draw, one for a loss and minus one
for a no-show. This is an example, not a universal rule or selected default.
The number of group meetings between teams and the resolution of a tied
placement final are configurable per tournament. When a shootout is used,
its goals are included in both the combined match score and each scorer's
match-goal total. The organiser also enters each team's shootout-goal count,
so those goals can be excluded from goal difference when configured.
The available fallback tie-break options and exact scheduling constraints
remain to be established. Organisers configure which group positions meet in
placement finals, and the application fills those slots from confirmed
standings. If a corrected group result changes the standings, unplayed final
slots update automatically; already played finals are preserved and the
organiser is alerted. When a confirmed fixture changes, affected teams should
be notified. If a team withdraws after fixtures are published, the organiser
decides how to handle it.

The organiser application should work without internet access, including for
entering results, and publish when connectivity returns. One organiser at a
time needs to edit a given tournament. The synchronisation mechanism,
publication trigger and handling of online team submissions received while
the organiser is offline remain to be established. When online, confirmed
results should appear publicly as soon as possible; a measurable maximum
delay remains undecided. The public view should show when it was last updated
while the organiser is offline. If the organiser's device fails, recovery on
another device from a backup is required; work since the most recent backup
may be lost. Backups should be created automatically after each confirmed
match. The engineer identified backup storage location as a technical detail,
not a requirement; recovery time remains undecided. The application should
handle many teams, multiple groups and multiple pools; a measurable maximum
is undecided.
Public users should be able to export PDF reports and use printable views.
PDF reports should include fixtures, confirmed results, tables, final placings,
match sheets and player statistics. Printable views should provide the same
report types. CSV export was not selected.

Recommend a concise, versioned Markdown specification with explicit
stakeholder needs, testable requirements, sources and unresolved decisions.
Describe competition-specific rules as configurable requirements rather than
assuming every British event follows one league's rules. The research supports
drafting that document; it does not establish that the application exists or
approve implementing the recommended capabilities.

## Repository context

- `README.md` describes a planned application: organisers enter results and
  statistics; readers view results in a read-only web view. Planned data and
  features include teams, players, hat numbers, goals, exclusions, cards,
  historical seasons, group stages and configurable tie-breaks and finals.
  The README's general reference to public statistics needs clarification
  against the engineer's newer player-privacy direction.
- `docs\adr\001-desktop-application-approach.md`, **Desktop host and UI
  approach**, records an Accepted decision for .NET MAUI Blazor Hybrid, with
  Windows primary and tablet targets only possibilities. The metadata
  explicitly identifies retained Proposed wording as historical.
- `docs\adr\002-administration-and-public-view.md`, **Organiser and public
  access boundary**, records an Accepted organiser application and separate
  read-only public web view. It does not decide storage, publication,
  authentication, hosting or personal-data handling; its retained Proposed
  wording is likewise historical.
- Repository investigation found no application source or tests. Prior
  research and its service-cost or feasibility assumptions are historical
  evidence, not current runtime verification.

## External evidence

- [NASA's requirements checklist](https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/)
  supports clear, atomic, feasible, traceable and verifiable requirements;
  its [verification matrix guidance](https://www.nasa.gov/reference/appendix-d-requirements-verification-matrix/)
  connects requirements to verification. A lightweight table is a proportionate
  alternative to a heavyweight matrix for this project.
- [GOV.UK user-story guidance](https://www.gov.uk/service-manual/agile-delivery/writing-user-stories)
  helps identify an actor, need and goal; public-service guidance is not itself
  an obligation on a club.
- [Swim England's rule update](https://www.swimming.org/waterpolo/latest-water-polo-updates/)
  reports changes effective for English clubs from 1 July 2025, including up
  to 14 players and 28/18-second possession times. Check the actual competition
  conditions before applying them to an event.
- [British Water Polo League rules 100–101.7](https://www.bwpl.org/rules.html)
  provide a league-specific example: drawn matches go to penalties; regular
  wins score three points, and shootout wins and losses score two and one
  respectively. Shootout goals do not count in goal difference or goals
  scored. Its tie-breaks use head-to-head criteria and further comparisons,
  potentially followed by a coin toss. These are not universal club rules.
- The [World Aquatics regulations index](https://www.worldaquatics.com/rules/competition-regulations)
  lists a November 2026 edition and separate 4×4 superseding rules. The
  investigator could not extract readable text from the current regulations
  PDF, so current clauses and their applicability remain unverified.
  [Scottish Swimming](https://www.scottishswimming.com/our-sports/water-polo)
  and [Swim Wales](https://www.swimwales.org/water-polo-2/) are relevant
  sources, but the applicable current rules in those jurisdictions were not
  established.
- Manchester's [2025 Mike Glover Cup](https://manchesterwaterpoloclub.co.uk/the-mike-glover-cup-a-celebration-of-legacy-and-talent/)
  advertised 28 teams across three age groups. A report of Tiverton's
  [2026 Jeanne Gollop Invitational](https://www.somersetcountygazette.co.uk/sport/26422608.jeanne-gollop-water-polo-tournament-held-tiverton/)
  describes five teams and a tied final decided by penalties. These examples
  support divisions and distinguishing match scores from shootout outcomes.
  Swim England's [2026 U14 event](https://www.swimming.org/waterpolo/live-water-polo-u14-open-inter-regional-championships-2026/)
  illustrates groups, semi-finals and placement playoffs; it is not evidence
  that every club event uses that format.
- [GOV.UK data-protection guidance](https://www.gov.uk/data-protection)
  outlines data-protection principles and rights. Names and player statistics
  can be personal data; assess the actual controller, lawful basis, retention,
  rights and any children's data. Do not assume consent is the right basis.
  The investigator's two ICO page requests returned HTTP 403, so those pages
  were not verified.
- [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) is a candidate
  accessibility standard for the web view, and
  [W3C evaluation guidance](https://www.w3.org/WAI/test-evaluate/) recommends
  combining evaluation approaches. Assess the relevant desktop experience
  too. Neither a specific conformance target nor a legal obligation is
  established by this research.
- [NCSC backup guidance](https://www.ncsc.gov.uk/collection/small-organisations-guide-to-cyber-security/backing-up-your-data)
  supports backups and verifying restoration. Recovery objectives and who
  operates them are not yet selected.

## Recommended document content

Use the following as candidate areas, not approved requirements:

1. **Purpose and objectives:** describe the organiser problem, intended
   outcomes, stakeholders, event context, scope, exclusions and assumptions.
2. **Functional requirements:** create events and divisions; manage
   invitations and team-sheet submission; manage teams, players and
   match-specific hat numbers; generate and amend fixtures; print match sheets;
   enter player statistics and confirm results; calculate standings and
   advancement; retain historical results; publish permitted team-level
   information. Consider correction and venue allocation where needed.
3. **Competition rules:** record the rule source and edition; allow event
   organisers to configure points, ranking, eligibility and advancement.
   Record the selected combined scores and team shootout-goal counts to
   support configured standings rules. Define behaviour for unresolved ties,
   authorised decisions, forfeits and rule changes using actual event
   conditions rather than invented defaults.
4. **Security and privacy:** specify who can access and amend private player
   information, prevent public access to it, control administrative actions,
   consider audit and correction, minimise data, and define retention,
   restoration and handling of children's data. Security requirements need
   concrete verification, not a blanket claim that the system is secure.
5. **Non-functional requirements:** define supported environments,
   accessibility, performance under realistic conditions, availability,
   recoverability, connectivity, usability and operating costs. Agree
   measurable targets and test conditions with stakeholders instead of
   inventing thresholds.
6. **Traceability and validation:** give each requirement a stable identifier,
   source or rationale, priority, observable acceptance criteria and
   verification method. Separate a user need from a prescribed solution, and
   distinguish decisions from proposals.
7. **Supporting material:** maintain a glossary, data and interface
   boundaries, source references, assumptions and unresolved questions.

Example verification statements to refine with the organiser: a public
reader cannot retrieve player names or player statistics; an authorised team
representative cannot retrieve another team's private player data; a correction
to an official result is reflected in standings under the event's selected
rules; and shootout goals are excluded from goal difference when the event's
rules require it. These are illustrations, not agreed complete acceptance
criteria.

## ADR inputs and remaining gaps

- **Existing choices:** the accepted desktop approach and organiser/public
  boundary are covered by ADRs 001 and 002 above. Their agreement does not
  select implementation details or establish working security.
- **Public and private data boundary:** the engineer selected private player
  names/statistics available to organisers and each team's authorised
  representatives, restricted to their own team's players, and public team
  results, player names and individual goals/exclusions/penalties. Use one
  shared account per team reused across tournaments. Only invited teams
  access a tournament, with their own statistics available until the
  player-data retention period expires.
  Configuration limits remain pending. A tightly restricted public dataset
  reduces exposure; representative access needs effective team-scoped controls.
  Shared accounts do not themselves identify the individual acting. This
  affects the data contract, permissions, accountability and publication
  design. The selected transfer protection and lack of a specific
  encryption-at-rest requirement leave the risk from lost devices and backups
  to assess. Resolve the remaining limits with the engineer and relevant
  privacy expertise before designing access.
- **Storage and publication topology:** local storage plus published
  snapshots can be simpler but may be stale; shared services can support
  concurrent or fresher updates but add operational and security obligations.
  Neither is selected. The engineer requires offline organiser work and one
  organiser editing a tournament at a time; freshness, synchronisation,
  hosting and recovery needs remain to be resolved before choosing. ADR 002
  does not cover those choices.
- **Local access and audit boundary:** the engineer selected device sign-in
  for organiser access, including offline use, and device-account attribution
  for organiser changes. A separate application sign-in would create a
  separate access boundary, but was not selected. Device sign-in may be
  shared, and without a specific encryption-at-rest requirement lost-device
  and backup exposure remains to be assessed. This affects local data
  protection, access enforcement and audit design.
- **Team-representative submission boundary:** the engineer selected online
  team-sheet submission as well as organiser entry. Online submission
  introduces an input path beyond the earlier organiser/public boundary and
  needs appropriate team-scoped access controls. A separate secure team-facing
  service or an appropriately protected shared service are possible
  directions; their suitability and relationship to the accepted desktop
  approach are not established. Determine the access environment, identity
  and invitation process before choosing a mechanism. Existing ADR 002 does
  not decide this boundary.
- **Competition rules model and public contract:** fixed rules are simpler
  but the cited competitions demonstrate meaningful differences. The engineer
  selected configurable points and tie resolution; the profile mechanism and
  public data contract remain undecided.
  Obtain actual event regulations, including multi-team tie handling, forfeits,
  eligibility, sanctions and finals mappings. Current World Aquatics clauses
  need a readable authoritative source; Scottish and Welsh applicability
  needs verification if those events are targeted.
- **Quality and operational commitments:** the engineer left the proposed
  WCAG 2.2 AA web target undecided. Accessibility scope, supported
  environments, performance, recovery targets and operating responsibilities
  remain decisions. Establish users, typical event size and operating
  conditions before setting measurable thresholds.

Markdown, traceable requirement statements and cited sources provide a
feasible mechanism for drafting the requested document without implementing
the application. The unresolved application mechanisms above constrain any
claim of implementation readiness, not the creation of a clearly qualified
requirements draft. Plan owns any subsequent formal delivery scope and
reconciliation to ADR coverage.

## Reconciled direction

The evidence supports a requirements document for a multi-tournament,
multi-division, British club water-polo application that combines organiser
desktop administration, online team submission, offline organiser operation,
public reporting and configurable competition rules. Its core selected
outcomes are:

- organisers can create and manage tournaments, invitations and approved
  team rosters;
- fixtures are generated and adjusted within configurable constraints;
- match sheets are produced for paper use and post-match statistics entered
  individually;
- confirmed results update standings and public reports;
- groups, placement finals and tie rules are configurable;
- player data remains private for organisers and own-team representatives
  except where the engineer selected public player names and statistics;
- retention, offline recovery and change history are explicit concerns;
- public PDF and printable reports cover fixtures, results, tables, placings,
  match sheets and player statistics.

The requirements draft is technically supportable without claiming a production
architecture or policy agreement. It should clearly separate selected
direction, recommended defaults and unresolved decisions.

### Remaining gaps

- agreement on the exact fallback tie-break sequence and unresolved final
  tie-handling options;
- actual competition rules and editable match/pool/eligible-player fields;
- the public/private data conflict is reconciled only by the engineer's later
  selection of public player names and statistics; exact privacy scope and
  applicable controls still need specialist assessment;
- storage, publication, synchronisation and offline conflict mechanisms;
- shared-team-account security, invitation lifecycle and organiser identity/
  role model;
- measurable performance, capacity, accessibility, backup, recovery and
  data-retention targets;
- actual British and competition-specific rule sources, including readable
  current World Aquatics provisions and Scottish/Welsh applicability.

## Provenance and checks

- **Initiation:** the engineer deliberately invoked RPIR Research in chat with
  the request for project requirements research and `docs\project` as the
  intended future document location. There is no phase predecessor.
- **Discovery:** the engineer selected the desired future application rather
  than a current-state baseline, specified British club-run tournaments, and
  confirmed the Research readback. The subsequent privacy selection is recorded
  above; it is not Plan or implementation approval. The engineer later
  continued Research to develop the workflow described above and supplied a
  completed match-sheet image in chat. The engineer then explicitly directed
  Research to proceed with final reconciliation.
- **Investigation:** repository, domain and requirements-guidance investigators
  supplied read-only reports with the evidence cited above. No application
  build, runtime, privacy compliance or tournament-rule conformance was tested.
- **Record:** this is the working Research brief for the
  `003-project-requirements` lifecycle under the existing `docs\copilot`
  directory. It was initially created under `002-project-requirements`;
  the engineer reported that number was in use in another worktree and
  requested `003`. The brief is now present under `003`; the relocation
  operation was not performed or observed by this coordinator.
- **Next transition:** the engineer may select RPIR Plan and deliberately
  request planning using this inspected physical brief; that request signs
  off this Research snapshot for planning only.
