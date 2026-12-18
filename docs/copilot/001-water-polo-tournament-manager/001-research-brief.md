# Research brief: water polo tournament manager

## Answer and scope

- **Current understanding and answer (confirmed by the engineer):** The engineer wants an application to manage water polo tournaments. An organiser or small admin group enters match results and stats on a **desktop** app (Microsoft stack preferred, optional Azure backend); the **public views read-only tables on the web**. It covers many tournaments/seasons with history kept. Costs must be optimised.
  - **Data (engineer):** teams; players (names, hat numbers); per-match goals, player exclusions, red and yellow cards; results (win/loss/draw).
  - **Format (engineer):** each tournament has a group stage followed by placement finals on specific dates (1/2, 3/4, 5/6 ...). The group-position-to-final mapping and the tie-break rules are **configurable per tournament**.
  - **Outputs (engineer):** results and stats as tables.
  - **Engineer selection (post-confirmation continuation):** the desktop app is to be a **Blazor Hybrid** app hosted in **.NET MAUI Blazor, multi-platform** (engineer selected). Conditions and consequences: Windows is the primary target; iPad or Android tablet is "useful" (nice-to-have, not a requirement); macOS was not mentioned. iOS builds need a networked Mac; MAUI 10 support ends 2027-05-11, so plan for MAUI 11+ on .NET 10/11; minimum OS versions (Android 7, iOS 16.4) and tablet test effort apply. Whether a Mac is available for iOS builds is not yet stated.
  - **Evidence-based conclusion (recommendation, not an engineer selection):** a Blazor Hybrid desktop app over local SQLite, with a storage-independent `Tournament.Core` library (standings/tie-break engine), a shared Razor Class Library (`Tournament.UI`) reused by a public Blazor WASM site, and a snapshot/static export published to Azure Static Web Apps Free. If cross-platform is not needed, host it in a .NET 10 LTS shell; use MAUI Blazor only if macOS/Android/iOS is a confirmed need. Move to Azure SQL free tier plus a Functions API only if multi-admin or live updates are needed.
- **Boundaries and unknowns:** Research only plus a README update (see Next action). No application code. Unknowns: number of admins/concurrency, live-update need, scale, player movement across seasons, actual tie-break rule sets, Mac availability for iOS builds, privacy of public player data.
- **Provenance:** Deliberate `/ukho-copilot-toolkit:rpir-research` invocation in the Copilot app, with the objective supplied in the invocation text (verbatim: "Im planning to build an application to manage water polo tournaments. It will need to take in match results and stats and store them so they can be outputted in a table format. It will need to be able to handle a number of teams. At this stage i would like to update the readme file and research the options."). Role: RPIR Research coordinator. Inspected sources: `README.md` (one line), repo tree (`.gitignore`, `LICENSE`, `README.md`), and the feasibility investigator's report with cited Microsoft docs.

## Intent and discovery

- **Actual direction and conditions:** After the brief was first saved, the engineer directed a switch to a Blazor Hybrid desktop app, then selected the .NET MAUI Blazor host with Windows primary and tablets optional. Earlier: Organiser/admin enters data (option A of the first question); several tournaments/seasons with history; Microsoft stack; desktop-first with possible Azure backend; cost optimised; public read-only web view (option B of the public-viewing question); finals mapping and tie-breaks configurable. The engineer asked for options research; the desktop approach and host are now selected, other architectural choices remain pending.
- **Alternative framing:** none raised.
- **Acknowledgment or deferral:** The engineer replied "confirmed" to the final readback. No deferral.

## Evidence and reasoning

| Fact or observation | Source | Relevance / limitation |
| --- | --- | --- |
| Repo is greenfield; README is a single line | `README.md`, repo root listing | No conventions to reuse |
| .NET 10 (LTS) supported to 14 Nov 2028; .NET 8/9 out of support since 10 Nov 2026 | https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core | Target .NET 10 |
| Azure SQL free tier: 100,000 vCore-s, 32 GB data and backup per month; up to 10 DBs per subscription; no SLA; AutoPause or BillOverUsage | https://learn.microsoft.com/en-us/azure/azure-sql/database/free-tier?view=azuresql-db | Page truncated; limitations section not read; cold-start timing not verified |
| Cosmos DB free tier: 1000 RU/s and 25 GB per account; not for serverless | https://learn.microsoft.com/en-us/azure/cosmos-db/free-tier | Poor fit for relational standings (inference) |
| Static Web Apps Free: 100 GB bandwidth per month, 250 MB per environment, 500 MB total, 15,000 files, 2 custom domains, free SSL, managed Functions, no SLA | https://learn.microsoft.com/en-us/azure/static-web-apps/plans and https://learn.microsoft.com/en-us/azure/static-web-apps/quotas | Ample for small data (inference) |

- **Blazor Hybrid evidence (second feasibility investigation):**

| Fact | Source | Limitation |
| --- | --- | --- |
| .NET MAUI Blazor Hybrid hosts run components natively in an embedded Web View (no WebAssembly); other Microsoft hosts exist but are not selected | https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/ | |
| MAUI 10 supported to 2027-05-11; MAUI 11 to 2028-05-09; own cadence, shorter than .NET 10 LTS (to 2028-11-14) | https://dotnet.microsoft.com/en-us/platform/support/policy/maui and the .NET support policy | A MAUI app must move to MAUI 11+ by about May 2027 |
| MAUI targets Windows, Android, iOS, Mac Catalyst; iOS builds need a Mac; Windows packaging is MSIX or unpackaged | https://learn.microsoft.com/en-us/dotnet/maui/supported-platforms?view=net-maui-10.0 and https://learn.microsoft.com/en-us/dotnet/maui/windows/deployment/overview | WebView2 requirement not fetched |
| Razor Class Libraries can share components between a Blazor WASM web client and a Hybrid app | https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/class-libraries?view=aspnetcore-10.0 | Styling can differ across web views |
| Static Web Apps deploys a standalone Blazor WASM app (GitHub, Blazor preset) | https://learn.microsoft.com/en-us/azure/static-web-apps/deploy-blazor | |
| MAUI SQLite docs use `sqlite-net-pcl` (third-party), with `Microsoft.Data.Sqlite` as an alternative | https://learn.microsoft.com/en-us/dotnet/maui/data-cloud/database-sqlite?view=net-maui-10.0 | EF Core on SQLite and MSIX data path are inference |

- **Layout (inference):** `Tournament.Core` (domain, tie-breaks, mapping, standings), `Tournament.UI` (shared RCL components), a Blazor Hybrid desktop host with the SQLite data layer and admin UI, and `Tournament.Public` (Blazor WASM reading a published JSON snapshot).
- **Host (selected):** .NET MAUI Blazor, Windows primary with Android tablet and iPad as optional later targets. Its own shorter lifecycle and added tooling are accepted consequences. Photino/Electron.NET exist but are unverified and non-Microsoft.
- **Patterns and options:**
  - Desktop UI: .NET MAUI Blazor Hybrid (engineer selected); Blazor Server was rejected as needing an always-on host and not being desktop.
  - Storage: local SQLite (free, offline, single machine); Azure SQL free tier (shared, live, cold start, no SLA); Cosmos DB (poor relational fit); Table/Blob (cheap, awkward queries).
  - Public web: static export to Static Web Apps Free (about £0, not live); SWA plus Functions API over Azure SQL (live, free, more moving parts); App Service (always-on cost, not needed).
  - Configurable rules: ordered tie-break rule keys stored per tournament as JSON; strategy-pattern comparers that re-rank only tied sub-groups; points per result configurable; manual override with reason. Group-to-final mapping stored as data rows `{group, position} -> {final slot, date}` with a validation that each slot is filled exactly once.
- **Assumptions and risks:** Windows is acceptable for organisers (unconfirmed); data volume is small (inference); one organiser at a time unless the engineer says otherwise; public player names may carry privacy considerations (unchecked).

### ADR inputs and remaining gaps

**Readiness evidence:** A feasibility investigation (Microsoft-stack desktop options, storage, public publish path, rule modelling, four candidate architectures) was run and cited above. Mechanism for the recommended path is supported by the cited docs: MAUI Blazor Hybrid on .NET 10, SQLite, static export to Static Web Apps Free. Engineer selections so far: Blazor Hybrid via .NET MAUI Blazor; the other choices below are pending.

| Architectural choice | Drivers | Realistic alternatives | Selection | Likely affected work |
| --- | --- | --- | --- | --- |
| Desktop framework | Engineer preference, shared components with public site | **Blazor Hybrid (engineer selected)** | Selected: Blazor Hybrid | Desktop app shell, shared RCL |
| Blazor Hybrid host | Cross-platform need, lifecycle, tooling | .NET MAUI Blazor (Windows only or multi-platform) | Selected: MAUI Blazor, Windows primary, tablets optional (engineer; conditions: Mac needed for iOS, MAUI 11+ by about May 2027) | Desktop host project, packaging |
| Windows packaging/update | Deployment ease | MSIX; unpackaged | Pending | Release pipeline |
| Local data access | Microsoft stack, migrations | EF Core with `Microsoft.Data.Sqlite`; `sqlite-net-pcl` (third-party) | Pending | Data layer |
| Target runtime | Support window | .NET 10 LTS (to 2028-11-14); .NET 11 STS | Pending; .NET 10 recommended | All projects |
| Storage topology | Cost, offline use, admin count | A: local SQLite (recommended start); B: Azure SQL free tier; C: SQLite plus sync | Pending | Data layer, publish step |
| Publish model for public web | Cost, liveness | Static export to SWA Free (recommended start); SWA plus Functions API over Azure SQL; App Service | Pending | Web site, publish pipeline |
| Public data contract (JSON schema) | Decouples desktop from web | JSON export; API | Pending | Core library, web site |
| Admin authentication (only if shared backend) | Security | Entra ID; SQL auth; none for single-organiser | Pending, conditional | Backend |
| Configurable rules model | Per-tournament tie-breaks and mapping | Data-driven rule pipeline (recommended); hard-coded per tournament | Pending | Standings engine |

Routine (no ADR): MVVM Toolkit, mapping library, test framework, naming, schema details.

**Existing ADR coverage:** none (greenfield, no ADR convention evidenced). The destination and convention for ADRs are a gap for Plan to resolve with the engineer.

**Factual gaps:**

| Gap | Consequence | Next route |
| --- | --- | --- |
| Number of admins and concurrency | Decides SQLite versus Azure SQL | Ask the engineer |
| Live updates during match days | Decides static versus API | Ask; minutes of delay may be fine |
| Players across seasons | Global player entity versus per-team record | Ask; safer assumption is global player with season-team membership |
| Real tie-break rule sheets | Needed for the engine | Collect from past tournaments |
| Is a Mac available for iOS builds (iPad is optional, Android tablet needs none); touch/tablet layout needs | Cost of the optional iPad target; Android tablet can proceed without a Mac | Ask the engineer; plan Windows first, tablets as later optional targets |
| WebView2 runtime on organiser machines; MSIX data path; static pre-render export for .NET 10 | Packaging and public site delivery | Check supported-platforms page, a packaged spike and the Blazor static SSR docs (not fetched) |
| Azure SQL cold start and admin firewall/auth | Usability of option B | Prototype in a sandbox subscription (execution-dependent) |
| Azure Storage static website pricing | Alternative to Static Web Apps | Fetch Azure pricing (not done) |
| Privacy of public player names, especially minors | Public data scope | Ask; inference only |

## Recommendation and validation

- **Recommended approach:** Option A with the engineer-selected Blazor Hybrid desktop app (engineer-selected host: MAUI Blazor, multi-platform): .NET 10, local SQLite, a `Tournament.Core` library holding the data-driven standings/tie-break engine and the group-to-final resolver, a shared `Tournament.UI` RCL, and a published JSON snapshot rendered by a Blazor WASM public site deployed to Azure Static Web Apps Free. Note the selected host carries MAUI's shorter lifecycle and multi-platform test effort. Keep storage behind an interface so Option B (Azure SQL free tier plus Functions API) can be adopted later without rework. This is a recommendation, not an engineer selection. Viable mechanism and its decision-critical feasibility are supported by the cited documentation; cold-start and sync behaviour are unverified and relevant only to Options B and C.
- **Checks:** Two documentation investigations fetched: the .NET and MAUI support policies, MAUI platform and deployment pages, Blazor Hybrid and RCL sharing pages, Azure SQL free tier (truncated), Cosmos DB free tier, Static Web Apps plans, quotas and Blazor deploy pages, and the MAUI SQLite page. Not fetched: WebView2, EF Core on SQLite, static SSR, Azure Storage pricing. No code was run.
- **Questions:** The unknowns above need engineer answers before Plan fixes scope. None blocks Plan from starting.

## Identity, physical outcome and next action

- **Subject and version:** Water polo tournament manager, working Research brief, version 2 (adds the Blazor Hybrid selection and host research).
- **Lifecycle folder:** selected root is the opened worktree; no documentation root existed, so `docs/` was created, then `docs/copilot/`, then `docs/copilot/001-water-polo-tournament-manager/`, each separately guarded and verified by RPIR Script Runner.
- **Physical brief:** `docs/copilot/001-water-polo-tournament-manager/001-research-brief.md`.
- **Transition:** to plan, select RPIR Plan in the Agent dropdown and deliberately send a Plan request with this brief.
- **README:** the engineer asked to update the README now. Research may not edit it; it is a source/other record outside Research's lifecycle authority. Route it through Plan and Implement, or direct a different agent.
