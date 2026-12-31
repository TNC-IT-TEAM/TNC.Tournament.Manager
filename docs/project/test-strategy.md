# Water Polo Tournament Manager — Test Strategy

**Document status:** Provisional project strategy

**Primary audience:** Developers and future test maintainers

**Source version:** Requirements specification and technical specification at
their inspected project versions; [PWA assessment Research brief](../copilot/007-blazor-pwa-assessment/001-research-brief.md);
[PWA assessment Implementation plan](../copilot/007-blazor-pwa-assessment/001-implementation-plan.md).
Architecture boundaries are taken from accepted [ADR 001](../adr/001-desktop-application-approach.md),
[ADR 002](../adr/002-administration-and-public-view.md), and
[ADR 003](../adr/003-player-data-and-public-statistics.md), together with
Proposed [ADR 004](../adr/004-blazor-webassembly-pwa.md) and
Proposed [ADR 005](../adr/005-organiser-application-account-attribution.md).

## 1. Purpose

This strategy defines how the project may verify the tournament requirements
before and during implementation. It primarily supports developer-run
automated feedback while retaining requirement review, specialist review, and
manual or environment-dependent verification where appropriate.

This document is a planning baseline, not evidence of implemented tests or
passing results.

## 2. Scope and exclusions

### In scope

- Requirement-family traceability for FR-001–040, CR-001–013, SEC-001–015,
  and NFR-001–013.
- Tournament, competition, access/privacy, interruption/recovery, reporting,
  accessibility, and operational quality verification planning.
- Unit/domain, integration/distributed, browser UI, native UI, specialist,
  and reporting considerations.
- Repeatable developer execution, provider-neutral prospective CI, and a later
  test-results report format.
- Open decisions and the route needed to resolve them.

### Exclusions

- Application architecture or service design that is not already accepted or
  proposed in the source documents.
- Claims that an AppHost, test project, browser endpoint, native UI driver,
  production service, package version, CI provider, or test suite exists.
- Approved competition rules, public/privacy fields, retention targets,
  reconciliation rules, recovery targets, capacity/performance/availability
  targets, or accessibility targets not yet supplied.
- Numeric quality gates and invented test commands or result values.
- Export formats that are not separately approved.

## 3. Status labels and terminology

| Term | Meaning |
| --- | --- |
| **Selected direction** | A project choice established by the engineer or an accepted ADR, but not necessarily implemented or verified. |
| **Recommendation** | An evidence-supported candidate proposed for later evaluation. |
| **Provisional/alternative** | A proposed mechanism or path that remains unresolved or may change. |
| **Unresolved dependency** | A missing rule, configuration, environment, decision, or evidence needed before a meaningful acceptance claim. |
| **Test level** | Where responsibility sits: isolated unit/domain, integration/distributed, browser UI, native UI, system, or specialist review. |
| **Test type** | The verification activity, such as functional, state-transition, authorization, privacy, recovery, accessibility, or reporting review. |
| **Requirement verification** | Evidence that an approved requirement or scenario is satisfied. |
| **Code coverage** | Executed code such as lines or branches; it is not proof of requirement verification or overall quality. |
| **Passed** | The executed check met its stated scenario expectation. |
| **Failed** | The executed check did not meet its stated scenario expectation. |
| **Blocked** | An approved prerequisite or unresolved dependency prevented execution. |
| **Skipped/not applicable** | An identified scenario was intentionally omitted or is not applicable to the run, with a reason. |
| **Not run** | A scenario or requirement was not executed and has not been classified otherwise. |
| **Defect** | A documented deviation between actual behavior and an applicable approved expectation. |

## 4. Source and architecture boundaries

The [Requirements Specification](requirements.md) is the stable
requirements source. The [Technical Specification](technical-specification.md)
defines the verified boundary and unresolved decisions; proposed architecture
and open decisions are not accepted implementations.

- **Historical Accepted ADR 001:** .NET MAUI Blazor Hybrid was the previous
  organiser application direction. It remains unchanged historical evidence,
  not the current organiser host.
- **Accepted PWA replacement — ADR 004:** A standalone Blazor WebAssembly PWA
  is the accepted organiser-client replacement, with Windows primary and macOS/
  Android optional. This status is an architectural selection, not runtime
  validation of installation or browser behavior.
- **Accepted ADR 002:** Organisers have an administration-facing application
  and public readers have a separate read-only view. Hosting and publication
  mechanisms are not established.
- **Accepted ADR 003:** Player names and statistics are private to organisers
  and authorised representatives of the player's own team, while team-level
  results are public within the selected limited configurability boundary.
  Retention, exact public fields, privacy obligations, and account controls
  remain unresolved.
- **Accepted attribution — ADR 005:** Organiser actions are attributed to the
  authenticated application login account. This changes the historical device-
  account attribution in ADR 003 and does not settle the identity provider,
  account lifecycle or offline authorization.

These boundaries prohibit tests from assuming a local SQLite, cloud API,
Azure service, public hosting mechanism, or privacy/retention implementation
that is not evidenced.

## 5. Coverage approach

The existing requirement IDs are the traceability source; no competing register
is created. Risk is considered from requirement priority, failure consequence,
dependency uncertainty, and scenario complexity. Priority alone does not
determine all test value.

For each requirement, a future run shall record:

1. the stable requirement or scenario ID;
2. intended test level and type;
3. automation suitability;
4. environment and data dependency;
5. expected evidence;
6. outcome and limitations.

“Current status” below means strategy disposition only. It is not implementation
or execution evidence.

### 5.1 Lightweight traceability matrix

The `Environment/data` column identifies dependencies; it does not claim that
the dependency or synthetic data set exists.

| Requirement/scenario | Priority/risk | Level/type | Automation suitability | Environment/data dependency | Expected evidence | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 create/reopen/manage tournament | P0 / lifecycle | Unit + integration; workflow/state | Suitable when domain and persistence boundaries exist | Synthetic tournament; approved lifecycle states | State history and workflow outcome | Planned; implementation untested |
| FR-002 multiple authorised organisers and invitations/removal | P1 / access | Integration + specialist review; authorization | Suitable for API/domain authorization; manual role review | Organiser identities and tournament role model | Authorization allow/deny record | Planned; role model open |
| FR-003 divisions, teams, and groups | P0 / data structure | Unit + integration; functional | Suitable | Synthetic divisions, teams, groups | Independent lists and group assignments | Planned; implementation untested |
| FR-004 team invitation accept/decline | P0 / workflow | Unit + integration; state | Suitable | Synthetic invitations and representative identities | Both invitation outcomes and audit state | Planned |
| FR-005 representative acceptance or organiser authorisation | P1 / access | Integration; authorization | Suitable for domain/API tests | Approved invitation/identity lifecycle | Route-specific allow/deny evidence | Blocked by identity decision |
| FR-006 registration sheet and approval | P0 / lifecycle | Unit + integration; workflow | Suitable | Synthetic team sheet and state transitions | Accepted, submitted, and approved states | Planned |
| FR-007 close registration and draft fixtures despite unanswered invitations | P1 / schedule | Unit + integration; workflow | Suitable | Synthetic invited/registered teams | Registered-only fixture set | Planned |
| FR-008 add team after close/start; preserve and adjust | P1 / correction | Integration; state-transition | Suitable where scheduler exists | Synthetic started tournament and late team | Played matches preserved; affected fixtures identified | Planned |
| FR-009 tournament-specific squad | P0 / data isolation | Unit + integration; data | Suitable | Same team in two tournaments | Separate squad identifiers and records | Planned |
| FR-010 representative edit of open squad | P0 / access | Unit + integration; authorization | Suitable | Shared team role and open-squad state | Allow/deny result and state change | Planned; role lifecycle open |
| FR-011 pending squad change does not replace fixtures or earlier match team | P0 / historical preservation | Integration; state-transition | Suitable | Synthetic pending change and earlier match | Pending change, fixture, and earlier match evidence | Planned |
| FR-012 approve/reject squad changes | P0 / workflow | Unit + integration; approval | Suitable | Synthetic approval states | Only approved changes affect future selections | Planned |
| FR-013 later squad changes preserve earlier players/match teams | P0 / history | Integration; historical preservation | Suitable | Synthetic earlier match sheets/results | Point-in-time match records remain intact | Planned |
| FR-014 printed match-team change requires review/reprint | P1 / workflow | Integration + native/browser UI as applicable | Partly; UI plus domain | Real match sheet and representative interaction | Review indication and reprint availability | Planned; UI environment open |
| FR-015 squad fields and eligibility | P0 / competition | Specialist + integration; profile review | Manual where rule profile unresolved | Approved competition profile | Profile identifies fields and limits | Blocked by rule authority |
| FR-016 group assignment and organiser adjustment | P0 / scheduling | Unit + integration; functional | Suitable | Approved group configuration | Automatic and manual assignments | Planned |
| FR-017 fixture generation and organiser adjustment | P0 / scheduling | Unit + integration; functional | Suitable | Approved pool/schedule constraints | Draft fixture and approved change evidence | Blocked for exact constraints |
| FR-018 match sheet from determined fixture and teams | P0 / workflow | Unit + integration; document | Suitable | Synthetic fixture and match teams | Match-sheet record and printable view | Planned |
| FR-019 match-sheet fields | P0 / competition | Specialist + integration; profile | Manual approval; automated rendering possible | Approved match-sheet profile | Only approved fields appear | Blocked by competition profile |
| FR-020 match penalties terminology | P0 / competition | Specialist; domain test | Manual rule approval; data validation later | Approved penalty terminology | Recorded term matches approved profile | Blocked by competition authority |
| FR-021 player-goal field model | P0 / competition | Unit + specialist; data | Manual profile decision; automated model tests later | Approved goal representation | Match data and audit evidence | Blocked by goal model |
| FR-022 exclusions and penalty-foul relationship | P0 / competition | Unit + specialist; validation | Manual profile decision; automated later | Approved exclusion/penalty relationship | Valid/invalid combinations | Blocked by competition authority |
| FR-023 exclusion limit prevents confirmation | P0 / validation | Unit + integration; validation | Suitable once approved limit exists | Synthetic match exceeding/meeting limit | Confirmation blocked or allowed by approved rule | Blocked by competition limit |
| FR-024 goal/team-score consistency | P0 / validation | Unit + integration; consistency | Suitable after goal model approval | Synthetic mismatched and matched totals | Confirmation state and evidence | Blocked by goal model |
| FR-025 organiser no-show/awarded result | P1 / exceptional rule | Integration; exceptional state | Suitable after profile approval | Approved exception profile | Bypass, audit record, allowed state | Blocked by event rules |
| FR-026 confirmed-only public standings/match state | P0 / publication | Integration + specialist; state/publication | Suitable for state/projection tests | Synthetic confirmed and reverted results | Public/private state transition evidence | Planned; mechanism open |
| FR-027 public fixtures/scores/tables/upcoming matches | P0 / public reporting | Browser/system + specialist | Browser UI automation suitable; native UI not used | Separately hosted public UI and synthetic data | Public view matches approved confirmed data | Planned; endpoint open |
| FR-028 team per-match/tournament statistics | P0 / access/reporting | Integration + browser/native UI; authorization | Suitable once data/API/UI boundaries exist | Synthetic two-team player data | Own-team totals; other-team data denied | Blocked for private controls |
| FR-029 final placings and configured winner | P0 / competition/reporting | Unit + integration; standings | Suitable after tie and final rules | Completed synthetic tournament profile | Final table and winner evidence | Blocked by competition rules |
| FR-030 reopen tournament and change official result | P0 / correction | Unit + integration; state/correction | Suitable | Synthetic confirmed result and reopening state | Corrected standing/report and retained history | Planned |
| FR-031 correction audit trail and historical preservation | P0 / audit | Integration; audit/correction | Suitable | Synthetic correction history | Non-identifying change trail and unaffected historical periods | Planned |
| FR-032 post-deletion correction without recreation | P0 / privacy/history | Integration + specialist; privacy/correction | Suitable once retention exists | Synthetic deleted player records | Correction marked unverifiable; no recreated fields | Blocked by retention implementation |
| FR-033 fixture change record and team notification | P1 / communication | Integration; scheduling/notification | Suitable once notification mechanism exists | Synthetic fixture changes and affected teams | Change record and notification evidence | Planned; mechanism open |
| FR-034 withdrawal/late team preserves played matches and requires organiser decision | P1 / lifecycle | Unit + integration; state | Suitable | Synthetic withdrawal/late-team states | Played matches preserved; decision recorded | Planned |
| FR-035 match-team from tournament squad | P0 / eligibility | Unit + integration; authorization | Suitable after eligibility rules exist | Synthetic representative and squad | Selected match team and authority evidence | Blocked by eligibility rule |
| FR-036 match team retained after later squad change | P0 / history | Integration; historical preservation | Suitable | Synthetic match and later squad change | Earlier match team remains unchanged | Planned |
| FR-037 copied squad is independent | P0 / data | Unit + integration; transformation | Suitable | Synthetic source and destination squads | Independent copies; later changes do not propagate | Blocked for copy fields |
| FR-038 no product-imposed squad size limit | P0 / capacity | Unit + integration; boundary | Suitable | Synthetic varied squad sizes; no fixed numeric target | No product limit is imposed | Planned; competition limits remain external |
| FR-039 accepted PWA organiser replacement | P0 / platform | Documentation + published browser/PWA; specialist review | Partly browser/PWA; no runtime claim until executed | Real published build and approved Windows-primary/optional platform matrix | PWA host replacement and browser constraints documented and, when executed, installed/used evidence | Not run; PWA environment not established |
| FR-040 prepared emergency-offline preconditions | P0 / offline | Browser/PWA + integration; interruption | Suitable after PWA/API/offline mechanisms exist | Previously opened, logged-in and loaded tournament; synthetic connectivity loss | Prepared offline workflow and retained work after reconnection | Blocked; identity/storage/reconciliation open |
| CR-001–013 competition profile authority and configurable rules | P0/P1 / competition | Specialist rule review + unit/integration scenarios | Manual approval required; tests become suitable after profile is approved | Authoritative competition source and tournament profile | Profile evidence and rule-specific scenario outcomes | Blocked where authority/edition is unresolved |
| CR-001 profile authority and edition | P0 / authority | Specialist; documentation review | Manual | Named authority and edition | Profile contains readable approved source | Blocked |
| CR-002 configurable points/ranking/advancement | P0 / standings | Unit + integration; standings | Suitable after profile exists | Synthetic different competition profiles | Standing and advancement differences | Blocked |
| CR-003 groups and placement finals | P0 / format | Unit + integration; schedule | Suitable after format profile exists | Synthetic group/final tournament | Groups and final mappings | Blocked |
| CR-004 configured final positions and confirmed standings | P0 / final mapping | Unit + integration; fixture | Suitable after mapping exists | Synthetic standings and final slots | Slot population matches configured mappings | Blocked |
| CR-005 correction updates unplayed finals and alerts played final impact | P0 / correction | Integration; state/correction | Suitable after rules exist | Synthetic correction before/after played final | Unplayed slots update; organiser is alerted for affected played final | Blocked |
| CR-006 approved fallback tie sequence | P1 / tie | Unit + specialist; standings | Suitable after authoritative sequence exists | Synthetic unresolved tie; approved profile | Sequence records and executes approved steps | Blocked |
| CR-007 goal difference as configurable tie-break | P1 / tie | Unit + integration; standings | Suitable after profile exists | Synthetic goal-difference standings | Criterion enabled/disabled and applied only by profile | Planned; exact sequence open |
| CR-008 drawn/shootout handling follows competition | P0 / competition | Specialist + unit/integration | Manual approval; automated once fields exist | Approved competition profile | No universal shootout assumption | Blocked |
| CR-009 shootout/drawn fields separate | P0 / data | Unit + integration; data | Suitable after profile exists | Synthetic ordinary and drawn/shootout data | Separate fields and totals | Blocked |
| CR-010 no silent external defaults | P0 / authority | Specialist + unit; profile review | Manual profile; automated anti-default review | Multiple synthetic profiles | No unapproved example is selected | Planned |
| CR-011 unresolved scheduling conflicts block publication | P0 / scheduling | Unit + integration; validation | Suitable | Synthetic conflict in draft schedule | Draft flag; publication blocked | Planned; exact constraints open |
| CR-012 pool, match length and breaks constraints | P1 / scheduling | Unit + integration; scheduling | Suitable after constraints exist | Approved scheduling constraints | Generated schedule obeys configured constraints | Blocked |
| CR-013 tied placement final uses approved handling | P0 / competition | Unit + integration + specialist | Manual authority; automated later | Tied final and approved tournament profile | Approved handling or explicit unresolved state | Blocked |
| SEC-001 tournament organisers restricted by authority | P0 / access | Unit + integration; authorization | Suitable | Synthetic authorised/unauthorised organiser accounts | Only authorised operations allowed | Blocked by role model |
| SEC-002 changes identify organiser/team responsibility | P0 / audit | Unit + integration; audit | Suitable | Synthetic organiser/team changes | Attribution record, with shared team role not individual identity | Planned |
| SEC-003 player data private to organisers/team own | P0 / privacy | Integration + specialist; privacy | Suitable for data/API controls; legal review manual | Synthetic cross-team player records | Own-team access; cross-team denial; approved public fields only | Blocked for public/privacy controls |
| SEC-004 representative only invited tournaments/team | P0 / access | Integration; authorization | Suitable | Synthetic invitations and team memberships | Cross-team and cross-tournament denial | Blocked by invitation lifecycle |
| SEC-005 public team results only; private player data excluded | P0 / privacy/publication | Browser/system + specialist; privacy | Suitable for public view once implemented | Synthetic public/private projection | Public team result present; private fields absent unless approved | Planned; mechanism open |
| SEC-006 public field boundary | P1 / privacy | Specialist + browser/system; privacy | Manual approval; automated field review later | Approved public-field set and synthetic records | Report fields exactly match approved set | Blocked |
| SEC-007 approved private-data protection | P0 / privacy/security | Specialist + integration; security | Manual control review; suitable for access tests later | Approved protection-level decision | Approved controls documented and verified | Blocked |
| SEC-008 retention/protection controls approved | P0 / governance | Specialist; documentation review | Manual | Privacy and stakeholder decisions | No unsupported control or retention claim | Blocked |
| SEC-009 remove player data after approved retention | P0 / retention | Integration + specialist; retention | Suitable after period exists | Synthetic closed tournament and retained copies | Player fields removed; team results remain | Blocked |
| SEC-010 retention clock restarts on reopen/close | P0 / retention | Integration; lifecycle/retention | Suitable after period exists | Synthetic close/reopen/close sequence | Lifecycle-specific expiry evidence | Blocked |
| SEC-011 expired details removed from history | P0 / privacy/audit | Integration + specialist; audit | Suitable after deletion implementation exists | Synthetic player change history | Identifying fields absent; non-identifying audit remains | Blocked |
| SEC-012 retained copies do not restore expired fields | P1 / retention | Integration + specialist; data recovery | Suitable in a designated test environment | Synthetic backup/retained copy | Expired fields remain unavailable | Blocked |
| SEC-013 minimise private data and preserve team results/audit | P0 / privacy | Specialist + integration; privacy/audit | Manual assessment plus automated controls later | Approved data inventory and synthetic records | Data inventory and audit evidence | Blocked |
| SEC-014 public/team display requires approval | P1 / privacy | Specialist + browser/system; configuration | Manual approval; UI/API tests later | Approved public configurability | Disabled/restricted/enabled behaviour matches approved state | Blocked |
| SEC-015 organiser application-login attribution | P0 / audit/access | Integration + specialist; authentication/attribution | Suitable after identity provider exists | Authenticated application accounts and synthetic organiser actions | Audit names application login account; server denies unauthorised actions | Blocked by identity/provider lifecycle |
| NFR-001 offline result recording and reconciliation | P0 / continuity | Integration; interruption/recovery | Suitable after reconciliation mechanism exists | Synthetic reporting interruption and queued work | Recording and reconciliation evidence | Blocked |
| NFR-002 concurrent different-match work and same-match conflict warning | P0 / concurrency | Integration + browser/system; concurrent save | Suitable after API/version mechanism exists | Synthetic matches with two organisers and same/different match versions | Different-match saves both succeed; same-match first successful save wins and later conflicting save warns before explicit overwrite | Blocked by provider/version/transaction and conflict-review decisions |
| NFR-003 latest confirmed update during interruption | P1 / publication | Browser/system + integration | Suitable when publication mechanism exists | Synthetic interrupted reporting state | Latest confirmed update is visible and bounded | Blocked |
| NFR-004 reconcile interrupted team submissions | P1 / reconciliation | Integration; conflict/reconciliation | Suitable after approved process exists | Synthetic submissions received during interruption | Approved reconciliation outcome | Blocked |
| NFR-005 confirmed match work protected by continuity process | P0 / recovery | Integration + specialist; continuity | Suitable only with approved process | Synthetic confirmation and continuity event | Approved continuity evidence | Blocked |
| NFR-006 tournament work recoverable after organiser leaves location | P0 / recovery | System + specialist; recovery | Manual recovery test; automation only with approved environment | Synthetic work and approved recovery arrangement | Recovery evidence and unresolved loss boundary | Blocked |
| NFR-007 loss beyond latest continuity point remains explicit | P0 / limitation | Specialist; recovery review | Manual expectation review | Approved recovery boundary | Documented loss boundary; no preservation claim | Blocked |
| NFR-008 continuity responsibility and arrangements | P0 / governance | Specialist; operational review | Manual | Approved operating responsibility | Decision owner and operating arrangement recorded | Blocked |
| NFR-009 printable reports | P1 / reporting | Browser/native UI + specialist; print | Automated rendering checks where output exists; manual print review | Approved report formats and synthetic permitted data | Fixtures, scores, tables, final placings, match sheets, permitted statistics | Planned; format open |
| NFR-010 tournament export remains out of scope | P1 / scope | Specialist; scope review | Manual | N/A unless separately approved | No unapproved export claim or implementation | Planned |
| NFR-011 accessibility scope and target | P1 / accessibility | Specialist; accessibility | Manual expert review plus targeted automation as standards allow | Approved standard and representative UI/report environment | Approved conformance assessment | Blocked |
| NFR-012 capacity/performance/availability/recovery targets | P1 / quality | Specialist; load/recovery/availability | Manual target approval; future automation as environment exists | Approved representative load and operating conditions | Target-specific evidence only | Blocked |
| NFR-013 public reports remain read-only | P0 / access/reporting | Browser/system; authorization | Suitable once public view exists | Synthetic public report and unauthorised edit attempts | Edit operations denied; public state unchanged | Planned; endpoint open |

## 6. Test levels and tooling boundaries

### 6.1 Unit/domain and isolated integration tests

**Selected direction — xUnit:** Use xUnit for deterministic .NET
domain and unit tests once test projects exist. Unit tests should exercise
explicit rules, state transitions, validation, transformations, and historical
preservation without depending on a live service.

Integration tests should verify the real boundaries that become available,
including persistence, API, authorization, publication, reconciliation, and
scheduling interactions. They shall remain separate from manual expert
verification and UI automation.

No SDK, runner, package version, test project, or command is currently
established.

### 6.2 Aspire distributed tests — conditional

**Selected direction, conditional:** Aspire.Hosting.Testing may be used when
a real AppHost and declared resources exist. It can start distributed resources
for integration or functional tests and is not a claim that the repository
currently has an AppHost or uses Aspire for production hosting.

Do not use Aspire to claim native UI coverage or browser UI coverage. If no
AppHost/resource model exists, describe distributed coverage as unresolved rather
than creating a tool boundary that is not executable.

### 6.3 Separate browser UI — selected Playwright .NET direction

**Selected direction:** Use Playwright .NET tests from an appropriate test
project for a separately browser-hosted public or other web UI. The browser
target, endpoint, and test project are currently unspecified.

Playwright or another browser test tool is for browser/PWA evidence only.
It does not prove PWA installation, service-worker caching, offline storage,
browser prompts, OS integration or update behavior. Browser UI evidence shall
be reported separately from published-PWA evidence, native UI evidence and
domain/API/integration tests.

PWA/browser scenarios shall cover published-build installation where supported,
initial online login and tournament preparation, emergency offline preparation
and editing, reconnection, retained local work, storage clearing/failure,
stale submissions, PWA update behavior, and the selected Windows-primary,
optional macOS/Android browser matrix. Missing browser, host or implementation
prerequisites remain Blocked or Not run.

### 6.4 Historical/native MAUI Windows UI — conditional only

**Recommendation, not selected:** MAUI Appium/WinCore coverage is retained only
as a conditional historical/native option. It does not verify or become PWA
coverage and is not selected as the organiser host.

Adoption requires evidence of:

- a real MAUI build and package/launch mode;
- visible UI Automation elements;
- WebView2 contexts that can be isolated and controlled;
- an interactive, unlocked Windows host without elevated/WebView2 debugging
  conflicts;
- compatible Appium, WinCore, .NET client, runtime, and SDK versions.

Until those conditions are evidenced, Appium WinCore coverage remains a
recommendation. It shall not be described as selected, installed, proven, or
CI-ready.

## 7. Project scenario coverage

### Tournament and squad lifecycle

Cover tournament creation/reopen/close, divisions and groups, team
registration, representative authority, pending approval, late teams,
withdrawals, squad independence, match-team selection, historical match
preservation, and organizer correction.

### Competition, standings and results

Cover approved competition profiles, points and ranking, group and final
mappings, tie-break sequences, drawn/shootout handling, ordinary and
exceptional results, match confirmation, standings, correction, and final
placements. Every unresolved competition profile remains blocked rather than
receiving a default rule or numeric example.

### Access, privacy and retention

Cover organiser authorization, shared team-role attribution, cross-team denial,
public/private field boundaries, synthetic player data, publication
configuration, retention and reopening, deleted-data correction, audit
minimisation, and retained copies. Legal/privacy approval remains manual expert
verification.

### Interruption, concurrency and recovery

Cover published-build install/preparation, initial login/load, online operation,
prepared emergency-offline operation, reconnection, queued and retained work,
concurrent saves to different matches, first successful same-match save,
warning before conflicting overwrite, stale offline submissions, standings and
finals after different-match updates, interrupted retries, unknown commit
outcomes, storage clearing/failure, PWA updates, application-account attribution,
lost-device recovery, working-location loss and printable reports. Browser/PWA
evidence remains separate from domain/API and native UI evidence. No recovery,
loss or availability target may be invented.

### Reporting and accessibility

Cover fixtures, confirmed scores, standings, final placings, match sheets,
permitted player statistics, public read-only behavior, and future approved
report formats. Manual accessibility and printable-report verification is
required until an approved standard, test plan, environment, and format exist.

### Explicit manual verification

Manual or expert verification remains visible for approved competition rules,
privacy/legal controls, accessibility, capacity/performance/availability,
recovery arrangements, external authority/edition evidence, and environments
that are unsuitable or unsafe to automate.

## 8. Developer execution guidance

Developer feedback shall be designed to be repeatable and diagnostic once test
projects exist. A prospective developer run should:

- establish the repository/solution location and explicit test project scope;
- use synthetic, approved test data and no sensitive real player information;
- isolate environment, configuration, and external dependencies;
- provide suite/scenario identifiers and enough diagnostic output to reproduce
  a failure;
- distinguish unit/domain, integration/distributed, browser UI, native UI,
  specialist, and not-run evidence.

When test projects establish a supported command, document one future reliable
developer command for the relevant scope. Package and SDK versions, the exact
command, browser invocation, and AppHost resources shall be added only after
the project evidence exists.

Local-only success is developer feedback, not shared-CI evidence. Prospective
CI shall be provider-neutral: a future workflow should run only agreed suites,
preserve the stable requirement/scenario identifiers, publish diagnostics and
defects, and not create a provider-specific result claim before a provider is
selected. GitHub Actions and Azure Pipelines are examples only and are not
selected.

Native WinCore/Appium runs require an interactive, unlocked Windows host.
Shared or elevated hosts shall not use elevated-WebView2 debugging as an
unsafe workaround. Native UI CI feasibility is unresolved until a real build
and host/security constraints are verified.

## 9. Test-results report

### 9.1 Required run metadata

| Metadata field | Value to record |
| --- | --- |
| Strategy version | The source strategy revision or filename/version actually used |
| Build/revision | Tested build, commit, or package revision |
| Run date | Date and time recorded by the run |
| Runtime/platform | OS, runtime, architecture, host mode, and relevant package versions |
| Environment/configuration | Environment/configuration names and relevant feature/profile settings |
| Suite/scenario IDs | Suite, stable requirement ID, and scenario identifier |
| Command/tool versions | Exact command plus test runner, framework, and relevant driver/browser versions |

Package, app, browser, driver, and CI versions are omitted or marked unresolved
until a run actually supplies them.

### 9.2 Outcome categories

Report denominators as `executed / applicable` and retain a separate
`not-run / known requirement` count.

| Category | Required handling |
| --- | --- |
| Passed | State expectation and supporting evidence; no numeric pass threshold is invented. |
| Failed | Link evidence and defect; keep the failed requirement/scenario visible. |
| Blocked | State the missing rule, environment, prerequisite, or approved decision and route. |
| Skipped/not applicable | State why it was excluded or not applicable; do not report it as passed or not run. |
| Not run | State what was not executed and the reason; it remains unverified. |

Code coverage and requirement verification shall be separate summaries. A
coverage percentage or a successful suite does not prove an unexecuted
requirement was verified.

### 9.3 Concise result template

| Requirement/scenario | Test level/type | Environment | Outcome | Evidence/defect | Limitation |
| --- | --- | --- | --- | --- | --- |

The template contains no sample values or implied execution results.

Additional report fields should disclose:

- untested requirements or scenario families;
- deviations from the strategy or approved requirement;
- unresolved targets and their decision owner;
- diagnostic logs, reports, or attachments;
- retry and rerun history;
- limitations that prevent interpretation of a result.

## 10. Entry and exit criteria

These are examples for future approval, not invented project thresholds.

### Example entry criteria

- The relevant approved requirement or scenario is available and identifiable.
- The test project, environment, synthetic data, and relevant boundary exist.
- Required configuration or unresolved dependencies are explicitly recorded.
- The intended test level and outcome are understood.

### Example exit criteria

- All applicable planned scenarios have passed, failed, blocked,
  skipped/not applicable, or not-run disposition.
- Failed and blocked items retain evidence and route to the appropriate owner.
- Requirement verification is reconciled separately from code coverage.
- No unresolved rule or target is presented as an approved default.
- Known limitations and unexecuted requirements are visible.

Numeric thresholds and dates require a future approved gate; this strategy does
not supply any.

## 11. Open dependencies and resolution routes

| Dependency | Affected requirement IDs | Resolution route |
| --- | --- | --- |
| Competition authority and edition | CR-001–013; FR-015, FR-019–024 | Competition/governance owner supplies an authoritative rule source and approved tournament profile. |
| Goal, drawn/shootout and match-statistic fields | FR-021–025; CR-008–009 | Competition owner approves the exact fields and exceptional-result behavior. |
| Tie, final, ranking and points rules | CR-002–008, CR-010, CR-013; FR-029 | Competition/governance owner approves profiles and fallback methods. |
| Match-team eligibility and squad-copy fields | FR-035, FR-037–038; OD-15/16 effects | Competition/tournament owner approves eligibility and the copied starting fields/exclusions. |
| Organiser and team representative authority | FR-002, FR-005, FR-028, FR-035; SEC-001–004 | Governance/security owner approves roles, invitations, revocation, shared-team handling, and tenant scope. |
| Public player fields and publication | SEC-003, SEC-005–006, SEC-014; NFR-003 | Privacy/operations owner approves public fields and publication mechanism/timing. |
| Retention, deletion, backup and audit | SEC-009–013; FR-032 | Privacy/operations owner approves period, deletion verification, retained-copy behavior and audit minimisation. |
| Identity, account lifecycle and offline authorization | SEC-015; FR-040; NFR-001, NFR-005 | Identity/security owner approves the provider, application-account lifecycle, revocation and offline authorization. |
| PWA/browser/platform environment | FR-039; NFR-001–002 | Product/platform owner establishes HTTPS, browser/OS matrix, install/update behavior and a real published build. |
| Local browser storage and prepared offline data | FR-040; NFR-001, NFR-005–008 | Architecture/privacy owner selects the storage mechanism and durability, clearing, eviction and lost-device behavior. |
| Offline reconciliation and stale/conflict handling | NFR-001–004; FR-011, FR-033 | Organiser/governance owner approves reconciliation scenarios and conflict behavior, including retained work and stale submissions. |
| Match/provider/version/transaction semantics | NFR-002 | Architecture/database owner verifies match versioning, provider semantics and shared-invariant transaction boundaries. |
| Recovery responsibility and data-loss tolerances | NFR-005–008 | Organiser/operations owner approves continuity and recovery arrangements and measurable targets. |
| Capacity, performance, availability and accessibility | NFR-011–012 | Stakeholder/operations/product owners approve targets and standards before acceptance testing. |
| Public and application environments | SEC-005, NFR-013; FR-027 | Implementers establish the separate public UI, browser endpoint, and hosting evidence. |
| Aspire AppHost/resources | FR/CR/SEC/NFR integration scenarios | Architecture owners establish the AppHost/resource model before Aspire testing is used. |
| Historical/native MAUI build and WinCore host | FR-014, FR-027–028, and conditional native UI scenarios | Validate a real build only as a separate historical/native option; PWA coverage requires published browser/PWA prerequisites instead. |
| Test SDK/runner/package versions and command | All automated suites | Implementation establishes compatible project versions and a supported developer command. |
| CI provider and host | Automated and native UI suites | Delivery/operations owner approves a provider-neutral workflow and any required interactive Windows host. |

## 12. Defect and failure handling

1. Preserve the failed or blocked evidence, environment, build/revision,
   requirement/scenario ID, expected result, actual result, and logs or
   attachments.
2. Record a defect with a severity and handling classification appropriate to
   project risk and the requirement's approved impact. Unapproved numeric
   severity/target thresholds shall not be invented.
3. Retry only to investigate a reproducibility or environment issue. Never
   replace a failed requirement with a retry that has not been executed,
   retag a failure as skipped/not applicable, or hide a not-run requirement.
4. Blocked scenarios remain blocked until the named dependency is resolved and
   the approved behavior can be tested. A skipped/not applicable result must
   record the reason and scope.
5. Corrected builds require a fresh run and retained evidence of the prior
   defect, correction, and rerun where relevant.
6. Repeated retries, flakiness, environment contamination, or missing
   synthetic data shall be limitations in the result report.

## 13. Limitations and residual unknowns

The repository has no application source, test projects, AppHost, CI workflow,
browser endpoint, native UI automation evidence, or approved executable test
command in the inspected baseline. No test result or live application result is
claimed by this strategy.

Unresolved items include:

- .NET SDK, test runner and package versions;
- the Aspire AppHost/resource topology;
- the separate browser-hosted UI endpoint;
- PWA published-build installation, browser/PWA offline storage, PWA updates,
  OS/browser integration and the Windows-primary/optional platform matrix;
- historical MAUI packaging/launch, UI Automation, and WebView2 behavior;
- Appium/WinCore compatibility and Windows host feasibility;
- the CI provider and host;
- competition, privacy, retention, reconciliation, recovery, quality and
  accessibility decisions.
