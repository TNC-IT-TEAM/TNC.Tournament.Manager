# Review report: README update

## Disposition and comparison

**Remediation required:** The [README](../../../README.md) meets the [approved Plan](001-implementation-plan.md) Work Item 1 criteria, but both associated ADRs contain unresolved contradictions about their agreement state. This Review does not record acceptance while that finding remains open.

The engineer deliberately invoked RPIR Review with the contextual physical [implementation report](002-implementation-report.md); the attached copy matches the inspected physical report. The report links directly to the same-folder Plan, which links to the [Research brief](001-research-brief.md). Review admission is not acceptance.

The README describes the work as planned, including organiser entry, public read-only tables, history, teams, players and hat numbers, goals, exclusions, cards, wins/losses/draws, group stages and dated placement finals, and configurable tie-breaks and mapping. It records .NET MAUI Blazor Hybrid, Windows primary and tablets possible without committing to undecided storage or hosting. No README acceptance defect was identified.

## Finding

### Medium: ADR bodies contradict their Accepted metadata

**Actionable; outside the original README-only correction boundary.** [ADR 001](../../adr/001-desktop-application-approach.md#L5) and [ADR 002](../../adr/002-administration-and-public-view.md#L5) state `Accepted` and record the Implement invocation, but their decision sections, open-items tables and coverage statements still describe agreement as pending or the records as Proposed ([ADR 001, lines 22, 39 and 44](../../adr/001-desktop-application-approach.md#L22); [ADR 002, lines 22, 39 and 44](../../adr/002-administration-and-public-view.md#L22)). Readers cannot determine the agreement state consistently from either standalone record.

The [implementation report](002-implementation-report.md) disclosed the contradiction. The actual metadata-only effect was separately recorded and read back; the stale wording is not grounds to claim that recording failed. Because the approved Plan authorizes only the README outcome and the Implement ADR effect preserves decision text, this is not a request for an in-boundary README fix or authority to rewrite accepted history. The smallest supported route is engineer-directed Plan resolution of the record inconsistency, with the physical Review, implementation report, Plan and Research lineage and a preservation-compliant correction or clarification. The engineer must choose that material Plan scope; no new architectural decision is inferred. Any resulting delivery needs fresh evidence and independent Review.

## Architectural and checkpoint evidence

The two inspected initial Proposed preimages and the Plan handoff identified the exact ADR sections and snapshots. The engineer's deliberate Implement request followed that handoff; the observed separate metadata edits and full readbacks show Accepted status, date and agreement evidence for each, while preserving the original bodies. A clean delivery Review would not itself approve architecture or establish enterprise approval. Pending application choices, including runtime, storage, hosting, public data contracts, authentication and rules implementation, are explicitly outside this README-only Plan; their coverage requires future application planning before dependent effects.

The pre-edit README observed in the conversation contained the same project title and one-sentence description as the current HEAD comparison. Script Runner inspected the complete current README diff against HEAD `fa4f3cf7efcc231f4abbca4b203565ca2c372c2e` (a root commit); the README is unstaged and the six Research, Plan, report and ADR files are untracked. The historical HEAD identity at the start of implementation was not independently established, so no additional commit range is inferred.

Plan strategy S1 explicitly identifies a bounded README checkpoint after Work Item 1 validation and accounts for earlier coherent Task opportunities. The observed implementation chronology includes combining Task 1.1 with the same README boundary, saving validation evidence, checking the Work Item marker and then requesting the checkpoint before unrelated work. Runner stopped before staging after a Git metadata warning; its actual disposition is **unavailable**, not a verified commit or a technical defect in the README. A separate authorised investigation is needed before a later checkpoint. The README and lifecycle/ADR records remain local and uncommitted.

## Validation

| State | Evidence |
| --- | --- |
| Performed | Independently inspected the README, approved Plan, Research, both implementation reports, both full ADR postimages and actual conversation chronology. Correctness and maintainability reviewers separately checked content and ADR state. Script Runner inspected current branch, HEAD, status, relevant files and README diff, and reproduced the Git warning with observational commands. |
| Failed and corrected | Implement's initial Python preflight exited 9009; its report records a successful PowerShell alternative. The implementation worker reported an invalid exploratory search with no file effects. Review's observational Git commands exited 0. |
| Unavailable | The planned local Git checkpoint was unavailable because `git count-objects -v` reported garbage at the linked worktree's refs entry; cause and maintenance implications remain unresolved. No staging, commit or repair was attempted. |
| Not run | Application builds, runtime and deployment checks: the approved change is documentation only, and no application was implemented. |

## Identity, lineage and next action

This is the first Review report for the README implementation pass. Its direct predecessor is [002-implementation-report.md](002-implementation-report.md), which links the inspected [001-implementation-plan.md](001-implementation-plan.md) and [001-research-brief.md](001-research-brief.md). The earlier [001-implementation-report.md](001-implementation-report.md) records validation and marker reconciliation.

The engineer may manually select RPIR Plan and send a request identifying the desired ADR-consistency resolution scope together with this physical Review and its complete lineage. Plan entry approves planning only; it does not authorize implementation, rewrite accepted history or automatically resolve the finding.
