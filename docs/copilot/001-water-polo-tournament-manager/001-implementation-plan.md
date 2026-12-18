# Implementation plan: project README

## Outcome and boundaries

Update [README.md](../../../README.md) to describe the intended water polo tournament manager accurately for readers. This is a documentation-only change: no application, infrastructure, deployment, dependency, research-record or unrelated documentation changes are authorized by this plan.

The [Research brief](001-research-brief.md) describes the project as greenfield and records the engineer's selection of .NET MAUI Blazor Hybrid, with Windows primary and iPad or Android tablet use a possibility. It also contains an older conditional MAUI recommendation and an outdated statement that Windows suitability is unconfirmed; follow the engineer's later explicit direction, not those older statements. The attached Research snapshot and the inspected physical predecessor have the same substantive content.

Describe capabilities as planned, not implemented. Do not invent setup, build, deployment or usage instructions. Public read-only tables are intended; their update frequency, the privacy of player information and the administrative concurrency model remain undecided. Storage, public hosting and publishing, runtime version, packaging, authentication, and the rule implementation remain open: do not present Research recommendations as settled decisions. The engineer requested that references to the rejected desktop approach be removed from Research; do not introduce them in the README.

### Architecture and ADR coverage

The engineer selected the `docs/adr/` convention on 18 December 2026: numbered names, the Toolkit ADR template, and Proposed/Accepted/Rejected/Superseded statuses; Accepted requires actual agreement. Two associated Proposed records have been created and read back:

- [ADR 001](../../adr/001-desktop-application-approach.md), **Desktop host and UI approach**, initial draft dated 18 December 2026: .NET MAUI Blazor Hybrid, Windows primary and tablets possible. The engineer selected that direction in Research; agreement to this exact Proposed snapshot is pending. Work Item 1 describes the selection without implementing it.
- [ADR 002](../../adr/002-administration-and-public-view.md), **Organiser and public access boundary**, initial draft dated 18 December 2026: organiser entry and a public read-only web view. The engineer selected that direction in Research; agreement to this exact Proposed snapshot is pending. Work Item 1 describes the intent, not implemented security.

Both records retain their alternatives, rationale and conditions. Their initial drafts as inspected and saved are the exact bound Proposed preimages. README wording may document the engineer's stated direction independently of recording ADR acceptance; no application implementation is authorized. A qualifying Implement request with this Plan signs off only these exact snapshots under the applicable lifecycle rule; the Implement coordinator must separately verify and record any eligible acceptance, and report a failed or unavailable recording without claiming success.

Research also identifies runtime, packaging, storage and data access, hosting and publishing, public data contract, authentication and configurable-rule implementation as pending application decisions. Their coverage and selections remain unresolved for future application work; they are outside this README-only Plan and must not be silently selected or presented as settled. Privacy, live-update needs and concurrency are also open. No ADR is bound for these future choices; resolve the dependent decisions and coverage in appropriately scoped planning before application effects.

### Local checkpoint strategy: S1

After an eligible Implement transition and successful Work Item 1 validation, the Implement coordinator may assign RPIR Script Runner one bounded local staging and append-only commit of the attributable README change on the current worktree and branch `alexanderfewtrell-jubilant-garbanzo`, after rechecking repository, worktree, branch, candidate content, index, relevant local policy, and permission. Exclude pre-existing or unrelated changes, Research, Plan and ADR records, secrets, ignored files and any user changes not explicitly included. Validate the actual candidate and staged snapshot against Work Item 1 before committing; do not use source-mutating hooks or helpers without separately verified compatibility. A changed branch, unexpected staged content, policy restriction, denial, revoked authorization or uncertain effects stops the affected checkpoint; preserve the user's work and report the disposition. No push, reset, amend or other remote/history rewrite is authorized. This strategy applies only to the covered work following the qualifying Implement request and can be revoked by the engineer; publication of this Plan does not authorize its own or earlier Research checkpoints. A checkpoint is not a validation, completion or acceptance gate.

## Planned work

| Completion and ID | Intended result and affected area | Source / acceptance criterion |
| --- | --- | --- |
| [x] Work Item 1 | Update `README.md` to explain the planned application and its status. | Research **Answer and scope** and **Intent and discovery**; all item acceptance and validation below pass. |

## Detailed work items

### Work Item 1: Describe the planned project

- [x] **Task 1.1: Update project overview**
  1. [x] **Step 1.1.1:** Revise the existing README using the inspected Research and the acceptance criteria below, keeping the description concise and clearly prospective.
  2. [x] **Step 1.1.2:** Inspect the final README and change against the acceptance criteria; correct attributable discrepancies and recheck.

**Acceptance:** The README identifies the project as planned or under development; describes organiser/admin entry and a public read-only web view; multiple tournaments or seasons and historical results; teams, player names and hat numbers; match goals, exclusions, cards and results; group stages and dated placement finals, with per-tournament configurable tie-breaks and group-to-final mappings; and table outputs. It states the selected .NET MAUI Blazor Hybrid direction, Windows as primary, and tablet use as possible rather than promised. It does not claim the app or its features already exist, invent setup instructions or resolve unselected technical choices. It contains no references to the rejected desktop framework.

**Validation:** Compare the complete README with the cited Research and this acceptance, including the later engineer selection where Research wording conflicts; inspect the attributable diff to confirm the intended README-only change and preserve unrelated user work. Check Markdown headings, lists and any links for correctness. Expected result: every acceptance point is represented accurately, no invented functionality or commitments are present, links resolve, and the attributable diff is confined to the README. No documentation test suite was found in the inspected repository; no application runtime, build or deployment verification is claimed for this documentation change.

**Exit gate:** All acceptance points are met and each validation above has the specified successful result, with actual evidence recorded in the implementation report. A failed or unavailable check leaves the affected criterion unmet.

**Commit plan:** Apply S1 after the Work Item 1 validation, as a single coherent README checkpoint before unrelated work. Account for the actual checkpoint or a specific runtime disposition before unrelated work; a checkpoint is not an exit-gate prerequisite.

## Execution guidance and handoff

Inspect the current README and applicable local instructions before editing; preserve concurrent or pre-existing changes. Review the README and its diff for the stated scope rather than changing the Research record. If a desired statement would introduce a new material architectural or public-behavior commitment, ask the engineer instead of inventing it. Use RPIR Script Runner for any commands and checks under its effective permissions.

The engineer may manually select RPIR Implement and deliberately invoke it with this inspected physical Plan to authorize its bounded README outcome, subject to effective policy and permissions. Under the applicable exact-ADR rule, that request also signs off only the two exact Proposed snapshots identified above; separately recording their acceptance remains subject to each record's own guards. This Plan does not itself constitute implementation, ADR agreement, or Review acceptance.

## Identity and lineage

- **Receiving invocation:** RPIR Plan; engineer's deliberate `/ukho-copilot-toolkit:rpir-plan` request, “create a plan to update the readme file,” with the contextual Research brief and attached snapshot.
- **Plan identity:** `docs/copilot/001-water-polo-tournament-manager/001-implementation-plan.md`, current README-only Plan.
- **Direct predecessor:** [001-research-brief.md](001-research-brief.md), physical working Research version 2 as inspected at Plan entry, including the subsequently recorded Windows-primary/tablets-possible qualification. The attachment is a matching supplied snapshot, not the canonical predecessor.
- **Provenance and transition:** The original Research objective came from the engineer's Research invocation in this conversation. The Plan invocation signs off the inspected Research for planning only; a separate deliberate Implement request with the inspected Plan is required for delivery.
