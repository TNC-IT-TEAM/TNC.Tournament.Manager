# Water Polo Tournament Manager — Technical Specification

**Document status:** Draft / provisional
**Version:** 0.1
**Date:** 21 December 2026

## 1. Status, purpose and scope

This specification establishes a documentation baseline for future implementation planning. It does not describe an implemented, deployed or selected Azure solution.

| Status | Meaning | Notation |
| --- | --- | --- |
| Accepted constraint | Established by an accepted requirement or ADR and not to be represented as a technical implementation choice | **[ACCEPTED]** |
| Provisional proposal | A technically plausible architecture or mechanism requiring evidence and approval | **[PROPOSED]** |
| Unresolved decision | A missing selection, target or governance rule that future work must resolve | **[OPEN]** |

The primary sources are the [requirements specification](requirements.md), the [technical-specification research brief](../copilot/005-water-polo-tournament-manager-technical-specification/001-research-brief.md), and [ADR 001](../adr/001-desktop-application-approach.md), [ADR 002](../adr/002-administration-and-public-view.md), and [ADR 003](../adr/003-player-data-and-public-statistics.md).

### Stakeholders and actors

- Tournament organiser: manages tournaments, teams, schedules and official results.
- Multiple organisers: may manage authorised tournaments.
- Team representative: submits and maintains one team's authorised tournament data.
- Public reader: views permitted read-only reports.
- Governance owner: authorises organisation, tournament and rule arrangements.
- Future privacy, competition and platform owners: decide unresolved operational controls.

### Scope

The document covers context, trust and data boundaries, interfaces, data lifecycle, reconciliation, public publication, security, privacy, quality, operations and requirement traceability.

### Exclusions

- No application, cloud resource or Azure configuration is implemented.
- No competition authority or edition is assumed.
- No numerical capacity, availability, recovery, performance or accessibility target is invented.
- No Azure service, database, identity provider or hosting mechanism is selected.
- Fees and exports remain outside the approved scope.

### Terminology

- **Confirmed result:** accepted by an organiser and permitted to update published tournament state.
- **Tournament squad:** players eligible for a team in a specific tournament.
- **Match team:** players selected for an individual match.
- **Team sheet:** tournament squad submitted for organiser approval.
- **Ordinary result:** result whose team score matches participating players' recorded goals.
- **Public statistics:** only approved limited player fields, not unrestricted personal data.

## 2. Accepted constraints and decision status

**[ACCEPTED]** The standalone Blazor WebAssembly Progressive Web App is the replacement organiser client for MAUI Blazor Hybrid. Windows is primary; macOS and Android are optional. Installation and browser integration vary and are not established as verified runtime behavior. See [ADR 004](../adr/004-blazor-webassembly-pwa.md); historical [ADR 001](../adr/001-desktop-application-approach.md) remains accepted history.

**[ACCEPTED]** Organisers use an administration-facing application and the public uses a separate, read-only view. This boundary is not an implemented hosting or publication mechanism. See ADR 002.

**[ACCEPTED]** Player names and statistics are private to organisers and authorised representatives of the player's own team, subject to limited public configurability. Team-level results are public. Team representatives use a shared team account without individual attribution. See ADR 003.

**[ACCEPTED]** Organiser actions are attributed to the authenticated application login account used through the browser client, not assumed to be a local operating-system account. The provider, account lifecycle and offline authorisation remain open. See [ADR 005](../adr/005-organiser-application-account-attribution.md) and historical [ADR 003](../adr/003-player-data-and-public-statistics.md).

**[PROPOSED]** A published Blazor WebAssembly PWA served over HTTPS, an authenticated API, a shared data store and a separately controlled, sanitized public projection are the baseline architecture candidates. Browser asset caching, local storage and a durable queue are candidates only and do not establish an offline mechanism.

**[OPEN]** Hosting, browser/OS support, identity, offline authorisation, local storage, reconciliation, provider/version/transaction semantics, stale-conflict handling, shared tournament invariants, device loss, public publication, privacy and retention controls, and measurable continuity targets remain undecided.

## 3. System context

```mermaid
flowchart LR
    O[Organiser / designated device]
    RO[Multiple authorised organisers]
    TR[Team representative]
    P[Public reader]
    API[Proposed cloud API]
    DS[(Proposed shared cloud data store)]
    PUB[Proposed sanctioned public projection]

    O -->|Tournament operations| API
    RO -->|Authorised operations| API
    TR -->|Invited team changes| API
    API --> DS
    API -->|Approved publish gate| PUB
    P -->|Read only| PUB
```

**Fallback:** The context has an organiser administration client, team representative access, a proposed cloud API and data store, a separate public projection, and public readers. All service details are candidates.

**[ACCEPTED]** Organiser operations and team representative submissions are distinct. **[PROPOSED]** The cloud API and shared data store provide online collaboration and controlled publication. **[OPEN]** The exact identity, tenancy and service selections are not established.

## 4. Proposed architecture and components

```mermaid
flowchart TB
    subgraph OrganiserDevice[Organiser browser/PWA - selected host]
        UI[Standalone Blazor WebAssembly UI]
        APPSVC[Application and domain services - proposed]
        LOCAL[(Browser local storage - proposed/mechanism open)]
        QUEUE[Durable pending-change queue - proposed/mechanism open]
        UI --> APPSVC
        APPSVC --> LOCAL
        APPSVC --> QUEUE
    end

    subgraph CloudBoundary[Cloud boundary - proposed]
        API[Cloud API candidate]
        AUTH[Identity and authorization candidate]
        DATA[(Shared data store candidate)]
        PUB[Publication gate and public projection candidate]
        API --> DATA
        AUTH --> API
        API --> PUB
    end

    QUEUE -->|Reconnect / retry| API
    PUB -->|Read-only reports| PUBLIC[Public web candidate]
```

**Fallback:** The selected organiser host is a standalone browser/PWA client. Browser local storage and a pending-change queue are proposed candidates only; the proposed cloud boundary contains an API, identity/authorization candidate, shared data store and publication gate. The public view receives only approved public projection data.

### Component responsibilities

| Component | Status | Responsibility | Open or excluded detail |
| --- | --- | --- | --- |
| Standalone Blazor WebAssembly PWA | Accepted host replacement | Organiser administration through HTTPS/browser/PWA distribution | Browser/OS support, install/update, published-build and managed-device behavior |
| Browser local storage | Proposed candidate | Prepared tournament data and pending-change candidates | IndexedDB/local database choice, durability, encryption and eviction recovery |
| Cloud API | Proposed | Authorised collaboration and reconciliation | Language, hosting, API contract and deployment |
| Shared data store | Proposed | Authoritative operational data candidate | Relational/document choice, tenant isolation and backup policy |
| Identity | Open | Authenticate organisers and team representatives | Provider, team invitation and shared-account controls |
| Publication gate | Proposed/open | Approve public updates and create a sanitized projection | Timing, workflow, freshness and exact public fields |
| Public view | Accepted boundary | Read-only fixtures, results, tables and permitted reports | Hosting mechanism and publication implementation |

### Data-flow and trust boundaries

```mermaid
flowchart LR
    ORG[Organiser private zone]
    TEAM[Team-representative private zone]
    CLOUD[Authoritative cloud zone - proposed]
    PUBLIC[Public projection - approved gate required]

    ORG -->|Authenticated tournament changes| CLOUD
    TEAM -->|Squad/submission data| CLOUD
    CLOUD -->|Full private records| ORG
    CLOUD -->|Own-team records only| TEAM
    CLOUD -->|Sanitized team data| PUBLIC
```

**Fallback:** Organiser and team changes enter a proposed cloud zone through authenticated boundaries. The public zone receives only sanitized, approved team data.

**[PROPOSED]** The API is the enforcement boundary for organiser and team authorization. **[OPEN]** The exact identity and authorization implementation has not been selected.

## 5. Domain and data model

```mermaid
erDiagram
    TOURNAMENT ||--|{ DIVISION : contains
    DIVISION ||--|{ TEAM : includes
    TEAM }o--o{ TOURNAMENT_SQUAD : has
    TOURNAMENT_SQUAD }o--o{ TOURNAMENT_PLAYER : contains
    TEAM ||--|{ MATCH_TEAM : selects
    MATCH_TEAM }|--|{ TOURNAMENT_PLAYER : uses
    DIVISION ||--|{ FIXTURE : generates
    FIXTURE ||--|| MATCH : determines
    MATCH ||--o| RESULT : confirms
    RESULT ||--|| PUBLIC_RESULT : publishes
    TOURNAMENT_SQUAD ||--o{ SQUAD_CHANGE : has
    MATCH ||--o{ MATCH_CHANGE : records
```

**Fallback:** The logical entities are tournaments, divisions, teams, tournament squads, tournament players, match teams, fixtures, matches, results, public results and change/audit records. Exact fields and storage keys remain open.

**[OPEN]** The team-to-tournament-squad and tournament-squad-to-tournament-player relationships above are illustrative candidates with optional cardinalities. They do not establish that every team must have a squad or that every squad must contain a player; UD-018 to UD-020 remain unresolved.

**[ACCEPTED]** A tournament squad is separate from a match team and is tournament-specific. Later squad changes preserve earlier match teams and results.

**[PROPOSED]** A logical entity or version should preserve draft, submitted, approved, confirmed and published states. This does not imply that these states have an implemented model.

## 6. Interfaces and state transitions

### Result and publication lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingSubmission: team submits
    PendingSubmission --> Approved: organiser approves
    PendingSubmission --> Rejected: organiser rejects
    Draft --> Confirmed: organiser confirms ordinary or configured exception
    Approved --> Draft: future squad/match change
    Confirmed --> Published: publication gate approves
    Published --> Corrected: authorised reopening
    Corrected --> PendingPublication: recalculated
    PendingPublication --> Published
```

**Fallback:** Match work can remain a draft. Team submissions are pending until organiser approval. Only a configured and authorised result can become confirmed, and only an approved public state becomes published. Corrections are recorded and must be reflected in recalculated standings.

### Offline reconciliation sequence

```mermaid
sequenceDiagram
    participant O as Organiser device
    participant L as Local queue
    participant C as Cloud API
    participant D as Shared data store

    O->>L: Record authorised tournament change
    O->>O: Detect reconnect / retry opportunity
    L->>C: Submit idempotent change with local version
    C->>D: Detect stale or overlapping edits
    alt No conflict
        D-->>C: Apply change
        C-->>L: Acknowledge committed version
    else Conflict or unresolved policy
        C-->>L: Return conflict and evidence
        O->>O: Hold change for approved reconciliation
    end
```

**Fallback:** Offline changes are stored locally and retried after reconnection. A proposed reconciliation mechanism compares versions and applies non-conflicting changes; unresolved conflicts remain held for approved organiser policy rather than silently overwriting work.

**[ACCEPTED]** Emergency offline work is allowed only after the organiser has opened the PWA, logged in and loaded the relevant tournament while online. This preparation precondition does not prove browser/PWA or offline authorisation support.

**[ACCEPTED P0]** `NFR-002` permits concurrent work on different matches. For the same match, the first successfully saved change is accepted and a later conflicting save warns before an overwrite; the conflicting work remains available for review. The backend version check, database provider semantics, conflict interface and shared-tournament transaction boundaries remain proposed/open.

**[PROPOSED]** Prepared tournament data and pending changes may be stored locally, submitted with original match versions after reconnection, and reviewed as stale or conflicting rather than silently applied. Operation identifiers and idempotency may prevent duplicate effects after an uncertain network response, but the local database, synchronisation, duplicate and team-submission reconciliation mechanisms are open.

**[OPEN]** Offline authorisation, browser storage durability/eviction, stale, overlapping, duplicate, device-loss and team-submission policies require future decisions and tests. No numerical recovery or loss target is selected.

### Team-submission approval sequence

```mermaid
sequenceDiagram
    participant T as Team representative
    participant C as Cloud API
    participant D as Shared data store
    participant O as Organiser

    T->>C: Accept invitation / submit team sheet
    C->>D: Store pending submission
    D-->>C: Pending state
    C-->>T: Submission received
    C-->>O: Approval required
    alt Approved
        O->>C: Approve squad change
        C->>D: Make authoritative for future match teams
    else Rejected
        O->>C: Reject with audit reason
        C->>D: Preserve pending/rejected history
    end
```

**Fallback:** Team submissions remain pending until an organiser approves or rejects them. Approved squads affect future match-team selections only; earlier match teams and results remain preserved.

### Confirmed-result publication and correction sequence

```mermaid
sequenceDiagram
    participant O as Organiser
    participant C as Cloud API
    participant D as Shared data store
    participant P as Publication gate
    participant U as Public reader

    O->>C: Confirm configured ordinary or exceptional result
    C->>D: Persist confirmed result and audit
    C->>P: Request publication
    P->>P: Apply public-field and privacy rules
    P-->>C: Approved projection or hold
    C-->>U: Read-only confirmed state when published
    O->>C: Reopen / correct result
    C->>D: Preserve history and recalculate standings
    C->>P: Refresh approved public projection
```

**Fallback:** An organiser confirms a result, the private system persists it and the publication gate applies approved public rules. Public updates remain read-only. Corrections preserve history, recalculate affected standings and refresh only approved public state.

## 7. Competition and result semantics

**[OPEN]** The applicable competition authority and edition, eligibility fields, match-sheet fields, exclusion terminology, drawn-match treatment and shootout handling remain unresolved.

**[ACCEPTED]** Shootout or drawn-match fields must not be combined into ordinary match goals unless the applicable authority requires it. Ordinary results must not have team scores conflicting with recorded participating-player goals.

**[OPEN]** A current source disagreement exists over shootout/goals treatment. It must be resolved against the authoritative competition rules before score fields or standings logic are finalized.

## 8. Security, privacy and audit

| Topic | Accepted/proposed/open position | Verification route |
| --- | --- | --- |
| Organiser authorization | [ACCEPTED] Actions are restricted to organisers authorised for the relevant tournament | Future permission tests |
| Attribution | [ACCEPTED] Organiser and team changes identify the authorised role; a shared team role is not individual attribution | Audit-record review |
| Team privacy | [ACCEPTED] Player data is limited to organisers and own-team representatives | Cross-team denial tests |
| Public field boundary | [ACCEPTED] Public team results are public; private player data is not automatic | Public-report inspection |
| Public configurability | [OPEN] Exact approved public player fields and controls | Privacy/stakeholder approval and feature tests |
| Private protection | [OPEN] Encryption, access and handling protection level | Approved risk assessment |
| Retention | [ACCEPTED] Expiry removes player names/statistics after the approved tournament period while team results remain | Configured lifecycle tests |
| Retained copies | [OPEN] Backups, audit history, public artifacts and local copies must be reconciled with expiry | Retention and restore evidence |
| Audit | [PROPOSED] Non-identifying change history supports operational accountability | Future audit review |

Public, team and organiser views must enforce server-side authorization; a read-only public UI does not establish data protection.

## 9. Quality and operating considerations

| Area | Status | Required future evidence |
| --- | --- | --- |
| Capacity | Open | Representative event load and concurrency |
| Performance | Open | Approved latency and processing targets |
| Availability | Open | Stakeholder-approved service and reporting target |
| Recovery | Open | Recovery responsibility, RTO/RPO and restoration tests |
| Data loss | Open | Approved continuity point and permitted loss boundary |
| Accessibility | Open | Conformance scope and test process |
| Printable reports | Accepted requirement | Verify fixtures, confirmed results, tables, final placings, match sheets and permitted player statistics |
| Monitoring | Proposed | Logs and metrics may require billable ingestion/retention |

No threshold or external conformance claim is made.

## 10. Cost assumptions

**[PROPOSED]** The intermittent workload should prefer free or low idle-cost candidates, but active event use may justify paid usage. No monthly cap was selected.

| Candidate area | Active-versus-idle concern | Status |
| --- | --- | --- |
| API compute | Scale-to-zero candidates can reduce idle compute cost but may add cold-start or always-ready cost | Candidate, not selected |
| Relational data | Serverless compute may pause, while storage and backups may remain billable | Candidate, not selected |
| Document data | Request and retained-storage billing; partition/query and recovery design are required | Candidate, not selected |
| Public hosting | Free static-hosting tiers may have bandwidth and no-SLA limits; private data must not appear in public storage | Candidate, not selected |
| Identity | Authentication may have usage tiers and does not enforce team authorization | Candidate, not selected |
| Observability | Standard metrics may be free, while logs and retained telemetry can be billable | Candidate, not selected |

**[OPEN]** A service-specific estimate requires an actual subscription, offer eligibility, region, workload, storage, backup, bandwidth and security configuration. Free-tier allowances can expire or be exhausted, and spend alerts do not guarantee a cost ceiling.

## 11. Requirement traceability

| Requirement family | Specification section | Design or open decision | Verification route |
| --- | --- | --- | --- |
| FR-001 to FR-003 | 3–6 | Tournament, division and organiser context | Test tournament/workflow review |
| FR-004 to FR-006 | 6 | Invitation, representative and pending squad approval interfaces | Invitation and approval state tests |
| FR-007 to FR-014 | 5–6 | Registration, late team, fixture and pending squad lifecycle | Workflow and historical-preservation tests |
| FR-015 to FR-022 | 5, 7 | Competition-profile fields and match/statistic semantics | Approved profile review and scenario tests |
| FR-023 to FR-026 | 6–7 | Confirmation, ordinary-goal validation and public result gating | Confirmation and mismatch tests |
| FR-027 to FR-034 | 3, 6, 9 | Public reports, corrections, scheduling and recovery | Public/report/correction workflow tests |
| FR-035 to FR-038 | 5 | Match-team, squad copy and no-size-limit semantics | Squad and match-team comparison tests |
| CR-001 to CR-013 | 7 | Configurable competition/profile rules | Rule-profile and standings tests |
| SEC-001 to SEC-006 | 8 | Organiser/team/public authorization and public field boundary | Permission and public-data tests |
| SEC-007 to SEC-014 | 8 | Protection, retention, audit and public configurability | Privacy, retention and audit review |
| NFR-001 to NFR-004 | 6 | Online concurrency, emergency offline work and reconciliation | Concurrent-different-match, conflict, interruption and stale-submission tests |
| NFR-005 to NFR-008 | 9 | Continuity, recovery and operating responsibility | Approved recovery tests |
| NFR-009 to NFR-013 | 9 | Printable public reports, export exclusion and accessibility | Report/read-only/accessibility review |

## 12. Open-decision register

| ID | Decision | Affected requirements | Current evidence | Resolution owner / route | Implementation effect |
| --- | --- | --- | --- | --- | --- |
| OD-01 | Competition authority and edition | CR-001–013; FR-015, 19–24 | Requirements and existing rule gap | Competition/governance owner; supply authoritative rule source | Match, eligibility, result and standings contract |
| OD-02 | Shootout/drawn-match and goal model | CR-008–009; FR-024 | Requirements supersede older shootout discussion | Competition owner; approve profile fields | Numeric data model and standings |
| OD-03 | Offline reconciliation and stale conflicts | NFR-001–004; UD-003/008; FR-011 | One designated organiser selected; no policy | Organiser/governance owner; approve scenarios and prototype | Queue, versions, conflict and recovery behavior |
| OD-04 | Device-loss arrangement | NFR-005–008 | Recovery responsibility unknown | Organiser/operations owner; set RTO/RPO | Continuity and recovery implementation |
| OD-05 | Tenant and governance meaning | SEC-001–004; UD-004/005 | Multiple clubs/tournaments are possible | Governance owner; define organizations and roles | Data isolation and identity model |
| OD-06 | Identity and team invitation | FR-005; SEC-002, 004; UD-004 | Shared team account selected; lifecycle open | Governance/security owner | Invitation, revocation and authorization |
| OD-07 | Public publication mechanism/timing | SEC-005–006, 014; UD-002/009 | Static/projection and API alternatives remain candidates | Operations/privacy owner | Publication pipeline and freshness |
| OD-08 | Public player-field configurability | SEC-003, 006, 014; UD-001 | Limited player fields contemplated | Privacy/stakeholder owner | Public projection and consent/configuration |
| OD-09 | Retention period and deletion verification | SEC-009–012; UD-010 | ADR-003 establishes tournament lifecycle principle | Privacy/operations owner | Expiry, backup and audit implementation |
| OD-10 | Private protection and legal basis | SEC-007–008, 013; UD-011 | Privacy obligations unverified | Privacy/legal owner | Encryption, access and audit controls |
| OD-11 | Azure subscription, region and service selection | UD-012–014; NFR-012 | No account or workload established | Platform/operations owner; use environment evidence | Hosting, database, identity and cost |
| OD-12 | Capacity, performance, availability and recovery targets | NFR-011–012; UD-013–015 | No stakeholder thresholds exist | Stakeholder/operations owner | Acceptance tests and platform sizing |
| OD-13 | Accessibility target | NFR-011; UD-015 | No external checklist selected | Product/governance owner | UI/report testing and conformance |
| OD-14 | Tournament-squad and registration relationship | UD-018; FR-006, FR-009, FR-035 | Requirements allow separate or linked models | Governance/registration owner; approve the relationship and evidence route | Registration, squad membership and eligibility implementation |
| OD-15 | PWA browser/hosting support matrix | FR-039; ADR 004 | PWA is accepted; no runtime validation exists | Product/platform owner; select browser/OS/HTTPS/managed-device support and publish evidence | Installation, update and browser constraints |
| OD-16 | Local storage and offline preparation | FR-040; NFR-001, NFR-005–008; UD-023 | Emergency offline preconditions are selected; storage mechanism is open | Architecture/privacy/operations owner; approve mechanism and durability route | Prepared data, pending changes and recovery evidence |
| OD-17 | Identity, account lifecycle and offline authorisation | SEC-015; UD-021 | Application-login attribution is selected; provider/lifecycle/open | Identity/security owner; approve provider, revocation and offline rules | Server authentication, audit and offline action policy |
| OD-18 | Provider, version and transaction semantics | NFR-002; UD-024 | First-save/warn behavior is selected; mechanisms are proposed | Architecture/database owner; verify provider and shared-invariant boundaries | Concurrency checks, atomic transactions and conflict interface |
| OD-19 | Reconciliation and continuity targets | NFR-001–008; UD-022, UD-025 | Reconciliation and loss/recovery targets are unknown | Organiser/governance/operations owner; approve scenarios and measurable targets | Reconnection, stale-work, retry and continuity implementation |
| OD-20 | Squad-copy fields | UD-019; FR-037 | No approved starting-field set exists | Tournament/governance owner; define copied fields and explicit exclusions | Squad-copy transformation and verification tests |
| OD-21 | Match-team eligibility within a tournament squad | UD-020; FR-035, FR-038 | Competition and tournament eligibility rules are unresolved | Competition/governance owner; approve eligible-player rules | Match-team selection validation and eligibility tests |

## 13. Verification and limitations

This specification shall be verified against the requirements by:

1. Raw Markdown and heading review.
2. Stable requirement-ID and source-link review.
3. Diagram source and textual-fallback review.
4. Requirement-family traceability review.
5. Review for unqualified implementation, Azure, control or target claims.

The following are not run and remain future evidence:

- application build or test suite;
- Azure deployment or live configuration;
- live pricing or billing;
- live Mermaid rendering or accessibility;
- privacy/legal review;
- competition-rule verification; and
- performance, load or recovery testing.

## 14. Source and limitation statement

The repository contains no application source or deployed Azure evidence. Public Microsoft and GitHub guidance informed the candidate patterns and cost descriptions, but it does not establish that these products are selected or suitable for this workload. Existing accepted ADRs constrain topology and data boundaries only. Requirements and unresolved decisions are preserved in this document rather than converted into product claims.
