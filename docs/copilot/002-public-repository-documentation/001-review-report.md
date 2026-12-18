# Review report: public repository documentation and policies

## Disposition and comparison

- **Review admission:** The engineer deliberately invoked `/ukho-copilot-toolkit:rpir-review` with the attached implementation report. I verified the attachment matches physical `001-implementation-report.md`. Its direct same-folder lineage is Plan v2 `001-implementation-plan.md` and Research `001-research-brief.md`; the inspected snapshots and links are consistent.
- **Disposition:** **Remediation required.** One actionable original-criteria finding remains; this is not acceptance.
- **Approved criteria and actual output:** Plan v2 Work Item 1 covers 13 public documentation and policy paths. I inspected those deliverables and the implementation report. The README retains the planned-app description and public-reference purpose; the selected contribution, security, governance, citation, community, and interim privacy decisions are represented. One issue-intake safeguard is missing from the forms, detailed below. No application behavior or ADR changes are in scope.
- **Implementation range and checkpoint evidence:** Before this Review report was saved, the Review Runner verified baseline `93b7402c4d2317fa58e276f6d829ddd12055ec30`, branch `alexanderfewtrell-congenial-guide`, no staged changes, and working-tree entries for the 13 Plan paths plus the three untracked lifecycle records. The tracked diff is a 19-line README addition; the other 12 deliverables are untracked, so their contents were inspected separately. Plan S1 specifies a local checkpoint of the 13 documentation paths after validation. At that boundary, Runner observed the refs garbage warning and did not stage or commit. This matches the Plan's stop condition; the absence of a commit is not itself a technical defect. The checkpoint was unavailable at that boundary, and the changes remain local and uncommitted; this Review report was saved untracked afterward.
- **Planned-versus-actual boundary assessment:** The Plan provides one bounded S1 strategy and a post-validation boundary. The reported warning was observed after validation; staging and commit were not attempted. The later implementation report records the disposition. No later checkpoint boundary exists. The Review status check verified current branch and index state but does not change the checkpoint outcome or establish a commit.
- **Evidence and risks:** The implementation report records manual issue-form schema and CFF structural checks because no formal parser was available. A maintainability reviewer noted that the README lacks a separate progress link; the approved Plan requires the public-reference purpose statement, not a separate status/roadmap link, so this was not treated as a finding. The remote `blob/HEAD/SECURITY.md` target was not verified because the file is uncommitted; GitHub's `HEAD` behavior was checked using the existing README. No personal-data incident is evidenced. The visible privacy notice explains public issue exposure, but submitters are not shown that warning in the forms.
- **Architectural choice coverage and ADR comparison:** The change is documentation-only, introduces no application architecture or technical data-storage/security choice, and binds no ADR. No ADR is required for this work.

## Findings

### [Medium] Issue forms omit a public personal-data warning

- **Actionability and scope:** Actionable; supported original-criteria correction, not a material change.
- **Location:** `.github/ISSUE_TEMPLATE/project-questions.yml`, `documentation-correction.yml`, and `feature-request.yml`, introductory Markdown and free-text fields.
- **Evidence:** The forms warn against posting security vulnerability details, but do not warn that issues and comments are public or link to `../../../PRIVACY.md`. The inspected privacy notice says issue content and comments are public and advises users not to include personal information unless they intend it to be public.
- **Impact:** Users following the forms' prompts for questions, corrections, or feature context could unintentionally include personal information in public issues without seeing the existing notice at the point of submission.
- **Smallest supported correction:** Add a consistent visible warning before the free-text fields in each form that issues and comments are public, advise against including personal information unless intended for public display, and link to `PRIVACY.md`. Retain the security-report warning and route.

This finding does not authorize an edit. Correct it by manually resuming Implement under the original approved Plan v2 with this Review report linked, then provide fresh implementation evidence for independent re-review.

## Validation

| State | Actual evidence and consequence |
| --- | --- |
| Performed | Inspected the physical Research brief, Plan v2, implementation report and their direct same-folder links; compared report attachment to physical report; inspected the changed deliverables; verified baseline, branch, status, index and tracked README diff through Script Runner. Correctness, security/privacy and maintainability reviewers independently inspected the documentation. |
| Failed | No command or check failed during this Review. The missing form warning is an actionable finding, not a failed test. |
| Unavailable | Formal YAML/CFF parsing was unavailable in the implementation evidence; manual structure/schema checks were used. The remote `SECURITY.md` destination remains unverified until publication. |
| Not run | No application build/runtime or documentation workflow test was run; none is evidenced as applicable. I did not independently rerun external link probes or formal schema validators. |

## Identity, lineage and next action

- **This Review:** RPIR Review of public repository documentation, pass 1; `docs/copilot/002-public-repository-documentation/001-review-report.md`.
- **Direct predecessors:** Physical implementation report `001-implementation-report.md`, approved Plan v2 `001-implementation-plan.md`, and Research brief `001-research-brief.md`, all in this verified topic folder.
- **Record outcome:** Saved this non-overwriting numbered Review report in the existing Research lifecycle folder and read back its content and direct same-folder links. No source or Plan changes were made.
- **Next action:** Manually invoke Implement with the original physical Plan and this Review report for the supported correction. After fresh implementation evidence, request a fresh independent Review. Unresolved findings prevent acceptance.
