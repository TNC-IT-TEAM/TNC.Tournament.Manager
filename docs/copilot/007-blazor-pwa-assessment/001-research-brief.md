# Research brief: Blazor PWA assessment

## Answer and scope

**Working conclusion:** An installable Blazor WebAssembly PWA is a credible
direction for simpler, link-first distribution, especially on Windows.
It is not yet demonstrated to meet this project's offline, recovery, identity
and data-protection requirements. The engineer chose to pursue PWA as the
preferred direction, subject to resolving offline and recovery details; this
does not select a complete replacement architecture.

The engineer asked for research and advice on updating the three project
documents after questioning the MAUI choice. Windows is the primary target;
macOS and Android are optional. The engineer confirmed that easier distribution
is the underlying aim and that this work advises on, rather than edits, those
three documents. After reviewing the initial findings, the engineer selected
the conditional PWA direction. The documents assessed are the worktree copies of
[requirements](../../project/requirements.md),
[technical specification](../../project/technical-specification.md), and
[test strategy](../../project/test-strategy.md).

Most work is expected to be online, updates frequent, offline use reserved for
emergencies. The engineer clarified that organisers normally enter data and
the backend updates it: two organisers may update different matches in the
same tournament concurrently, but must not update the same match result at the
same time. The engineer selected allowing both to edit the same match while
accepting the first saved change and warning the second before an overwrite.
This replaces the earlier tournament-wide, one-device-at-a-time direction.
How offline changes are reconciled remains open. No update frequency or
maximum recovery delay was specified.

The engineer explained that organisers open the application on their device
and log in to the application's backend API through the browser. The engineer
selected attribution of organiser actions to the application login account.
The identity provider and offline authorisation mechanism remain open.

For emergency offline work, the engineer accepted requiring the organiser to
open the app, log in and load the tournament while online before connectivity
is lost. The exact preparation and offline authorisation mechanism remain open.

**Provenance:** The engineer deliberately invoked `rpir-research` in the RPIR
Research coordinator with the above objective in this conversation. The
engineer supplied the project-document location, clarified the platform
priorities, and acknowledged the objective readback. There is no predecessor
Research record or Plan approval for this investigation.

## Evidence and reasoning

### Distribution and platform behaviour

- On Windows, Edge can install eligible sites as apps integrated with Start
  and the taskbar. Managed environments may behave differently: Edge documents
  that PWAs do not persist across logoff in FSLogix environments.
  [Microsoft Edge](https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/ux)
- On macOS, Chrome supports installation; Safari's Add to Dock is available
  from macOS Sonoma 14 and keeps a web app's cookies and website data separate
  from Safari. Firefox desktop does not natively install manifest-based PWAs.
  [Apple](https://support.apple.com/en-us/104996),
  [Chrome](https://support.google.com/chrome/answer/9658361?hl=en),
  [MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- Android installation varies by browser and device; an installed WebAPK and
  a browser-badged shortcut do not necessarily offer identical integration.
  [MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- MAUI needs platform-specific distribution arrangements. Windows can use
  MSIX or an unpackaged executable; signing and trust are relevant to MSIX.
  Mac Catalyst and Android have their own build and distribution processes.
  [Windows](https://learn.microsoft.com/en-us/dotnet/maui/windows/deployment/overview?view=net-maui-10.0),
  [Mac Catalyst](https://learn.microsoft.com/en-us/dotnet/maui/mac-catalyst/deployment/?view=net-maui-10.0),
  [Android](https://learn.microsoft.com/en-us/dotnet/maui/android/deployment/?view=net-maui-10.0)

The plausible benefit is easier access from a link, not identical
installation, storage or device integration on every browser and platform.
Browser, operating-system versions and managed-device restrictions remain to
be chosen.

### Offline work, recovery and identity

[Requirements NFR-001–008](../../project/requirements.md#9-interrupted-operations-continuity-recovery-and-reporting-requirements)
require offline result work, later reconciliation, one organiser editing at a
time and recovery; the acceptable loss since the last confirmed continuity
point is not yet agreed. The
[technical specification](../../project/technical-specification.md#offline-reconciliation-sequence)
specifically says that stale-edit resolution alone is insufficient to enforce
mutual exclusion. These issues also apply to the existing MAUI proposal.

Microsoft's published standalone Blazor WebAssembly PWA can cache application
assets after an initial online visit. That does not cache arbitrary API data or
automatically provide offline editing, queuing or reconciliation. Offline
support is enabled in published rather than development builds. App updates
normally wait until all app tabs and windows are closed.
[Microsoft PWA guidance](https://learn.microsoft.com/en-us/aspnet/core/blazor/progressive-web-app/?view=aspnetcore-10.0)

The normal workflow described by the engineer sends organiser changes to the
backend. Different matches must be able to receive concurrent updates, while
conflicting updates to the same match need protection. The engineer chose
first-save-wins with a warning before a conflicting overwrite, not an edit
lock. A tournament-wide exclusive custody mechanism would not meet this
clarified direction.

A supported **candidate**, not a selected implementation, is optimistic
concurrency at the backend:

1. Each organiser reads a match and its version and can edit without holding
   an editing lock.
2. The backend authorises the request and atomically saves the change only if
   the match is still at that version. Relevant match statistics and other
   match-owned changes must participate in the same version boundary.
3. If two saves use the same version, at most one commits. The other receives
   a conflict rather than silently overwriting. The proposed client preserves
   the unsaved work, warns the organiser and offers the current authorised
   state for review; a further save is an explicit new action.

The first save is the first conditional operation successfully committed, not
necessarily the first click or request to arrive. Saves to different matches
need not conflict merely because they share a tournament. EF Core documents
version-checked updates and conflict detection; an HTTP API could instead use
a strong entity tag and `If-Match`, or another explicit version contract.
The database, version contract and conflict-resolution interface remain
unselected. SQLite and SQL Server have different token capabilities, so the
choice must be verified for the actual provider.
[EF Core concurrency](https://learn.microsoft.com/en-us/ef/core/saving/concurrency),
[HTTP If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.1),
[SQLite provider limitations](https://learn.microsoft.com/en-us/ef/core/providers/sqlite/limitations#modeling-limitations)

Match-level version checks alone do not protect shared tournament invariants.
For example, simultaneous confirmations for different matches must not
overwrite shared standings or invalidate finals, and changed squad eligibility
or competition rules can affect whether a result is valid. The
[requirements](../../project/requirements.md) include score and player-statistic
consistency, standings and final-slot updates, and historical match-team
preservation. One candidate is a short server transaction that coordinates
affected shared records, validates relevant state, and commits the match and
its associated changes together; publication needs a separately durable,
ordered mechanism. The actual transaction isolation, protected boundaries and
publication design require evidence for the selected database and deployment.
This short backend coordination is distinct from preventing organisers editing
different matches at the same time.

For emergency offline work, a possible approach is to store prepared match
data and pending changes locally and submit their original versions on
reconnection. The backend reauthorises submissions and reports stale changes
for review instead of applying them silently. Stable operation identifiers
could prevent duplicate effects after an uncertain network response; their
scope and handling remain design choices. The engineer has not selected a
local database or offline synchronisation mechanism.
[EF Core transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions),
[Retry and unknown commit outcomes](https://learn.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency#transaction-commit-failure-and-the-idempotency-issue)

The engineer accepted prior online access, login and tournament loading as a
precondition for emergency offline work.
Browser storage is generally best-effort, may be cleared or evicted, and
persistent storage is not guaranteed; even a completed transaction does not
establish every power-loss guarantee.
[Storage quotas](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria),
[IndexedDB transactions](https://developer.mozilla.org/en-US/docs/Web/API/IDBTransaction#firefox_durability_guarantees)

There is a material trade-off: a server cannot prevent a disconnected device
from making local edits to a match that another organiser changes online.
Those offline edits cannot safely be assumed current when submitted later.
A same-origin browser lock does not coordinate other devices or profiles.
The clarified direction changes the tournament-wide exclusivity in NFR-002
and the technical specification. The units of conflict for other shared data
and reconciliation after an interruption require further research and
engineer direction.
[Web Locks](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API#concepts_and_usage)

[ADR 003](../../adr/003-player-data-and-public-statistics.md#player-data-and-public-statistics-boundary)
attributes organiser changes to the organiser device account. The engineer
described organisers logging in to the application's backend API through the
browser and selected attribution to that application login account. A public
PWA cannot be assumed to inherit or prove the local operating-system account;
the changed attribution needs reconciliation with ADR 003 rather than an
assumption of equivalence. An application account bound to an enrolled device
is a possible mechanism, not a selected change. Offline revocation, local
private data, retention, recovery copies and lost-device handling also need
decisions. Authentication and authorisation must be enforced at the server,
not merely in browser UI.
[Windows authentication scope](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/windowsauth?view=aspnetcore-10.0),
[Blazor security](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/?view=aspnetcore-10.0)

### Hosting and alternatives

- **Standalone WebAssembly PWA:** Static hosting over HTTPS plus an
  authenticated API is a plausible link-first architecture. It requires a
  separately designed data and offline model; a static host alone does not
  supply shared data or authorisation.
  [Microsoft deployment guidance](https://learn.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/webassembly/?view=aspnetcore-10.0)
- **Server-interactive web app:** Can be browser-accessible and installable,
  but server interactivity fails without its connection, so installation
  alone does not meet the offline requirement.
  [Microsoft hosting models](https://learn.microsoft.com/en-us/aspnet/core/blazor/hosting-models?view=aspnetcore-10.0)
- **MAUI Blazor Hybrid:** Retains the accepted native-client approach and
  access to native platform capabilities, with platform-specific builds and
  distribution. Local storage does not itself solve lost-device recovery,
  concurrent ownership, reconciliation or remote deletion.
  [Microsoft Hybrid](https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/?view=aspnetcore-10.0)

## Implications for documentation

These are recommendations for a future, explicitly authorised update, not
changes made by this Research:

- **Requirements:** Preserve tournament, privacy and offline outcomes.
  Clarify primary Windows and optional macOS/Android support, browser and
  installation expectations, and offline preparation. Explicitly revisit
  NFR-002 to permit concurrent non-conflicting work within a tournament and
  protect conflicting match results. Record the agreed recovery and identity
  boundaries without silently weakening other requirements.
- **Technical specification:** If a PWA is selected, replace MAUI-specific
  client and device diagrams with the agreed browser-client architecture.
  Describe hosting, browser data, synchronisation, update, identity,
  authorisation and privacy mechanisms as proposed until decisions and
  feasibility are established. Preserve the separate read-only public
  boundary and server-side access controls.
- **Test strategy:** Revisit MAUI-shell coverage and the conditional Appium
  recommendation. Describe browser coverage separately from domain and API
  coverage. Include published-build installation, first-use preparation,
  offline editing, reconnection, simultaneous updates to different matches,
  simultaneous saves of the same version, retained unsaved edits and an
  explicit conflict response. Test shared standings and finals after different
  match updates, stale offline submissions, interrupted retries, storage
  failures, recovery, updates, printing, privacy and the selected
  browser/platform matrix. Do not claim existing Playwright direction proves
  PWA behaviour.
- **Related documentation:** The README also states the MAUI selection.
  Reconcile it if the direction changes. Preserve historical accepted ADRs.

### ADR inputs and remaining gaps

- **Client host and distribution:** [ADR 001](../../adr/001-desktop-application-approach.md)
  currently records accepted MAUI Blazor Hybrid. PWA offers link-first access;
  MAUI provides native integration at packaging cost. The engineer chose PWA
  as the preferred direction, subject to resolving offline and recovery
  details. A changed decision needs a later linked decision record rather
  than a rewrite of history.
- **Administration and public boundary:**
  [ADR 002](../../adr/002-administration-and-public-view.md) records accepted
  organiser administration and a separate read-only public view. A browser
  organiser client can preserve the access boundary, but its desktop-specific
  framing needs reconciliation if the host changes.
- **Privacy and attribution:** ADR 003 remains accepted. The engineer selected
  attribution to the application login account; reconcile that changed
  direction with the recorded device-account attribution without rewriting
  accepted history or claiming the identities are automatically equivalent.
  Handling of local copies remains open.
- **Hosting and data boundary:** Static-hosted client plus authenticated API
  is a feasible platform pattern, not a selected host, identity provider,
  offline storage, reconciliation or deployment decision. Required hosting,
  ownership and cost constraints remain open.
- **Concurrent editing and recovery:** The engineer selected concurrent
  non-conflicting work within the same tournament, such as results for
  different matches. For the same match, both organisers may edit; the first
  saved change is accepted and the second is warned before an overwrite.
  This changes NFR-002's current tournament-wide wording and affects the
  architecture and test strategy. Version-checked backend saves are a
  supported candidate; editing locks would block the selected experience,
  while a tournament-wide lock would also block different-match work. Shared
  standings, finals and other invariants need additional coordination.
  Database/provider semantics, conflict boundaries, the review interface,
  stale-work handling and continuity remain open; do not infer numerical
  targets.

**Readiness:** Version-checked saves and transactional coordination are
evidence-supported candidates for the selected online behaviour, not a
complete project-specific operating mechanism. Provider-specific transaction
and token semantics, shared-invariant boundaries, stale-work handling,
continuity responsibility, team-submission reconciliation, offline
authorisation and local-data retention need direction and evidence before
dependent delivery can be considered ready. The selected application-account
attribution also needs ADR reconciliation. Once a coherent model exists,
browser-specific storage, installation, update and recovery behaviour remain
execution-dependent checks. No application or runtime validation has been
performed.

## Identity and next action

This is the working Research brief in
`docs/copilot/007-blazor-pwa-assessment/001-research-brief.md`. It records the
current evidence and unresolved choices, not a Plan, implementation approval
or acceptance. The engineer may continue Research to resolve the operating
model. A later manual Plan request must select the RPIR Plan coordinator and
identify this inspected physical brief; this brief alone does not invoke Plan.
