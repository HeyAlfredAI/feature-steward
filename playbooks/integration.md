# Integration and delivery

Entry: independently approved slice SHAs, verified foundation, and dependency order.
Preserve the original feature base and the review/evidence records.

## Dependency-ordered integration gate

1. Verify the parent feature branch and clean working tree. Integrate only approved
   commits, in topological order. Prefer merges preserving ancestry for stacked
   slices; avoid cherry-picking ancestor changes twice. Confirm any staging base
   contains only the approved prerequisite revisions before merging descendants.
2. Inspect conflicts against contracts and repository conventions. Delegate meaningful
   conflict fixes where practical. Never choose a side merely to make Git succeed.
   Contract changes require coordinator decisions and possibly renewed human approval.
3. Record integrated SHAs and merge commits. Run targeted checks after each merge.
   Changes introduced during integration require independent review; stale slice
   approvals do not cover altered code. Stop on unexplained failures.

Exit: all approved slices integrated in dependency order, conflicts resolved with
evidence, and shared contracts consistent. No unresolved blocking slice findings.

## Integrated testing gate

Run the complete relevant suite on the integrated feature HEAD: repository-required
unit, integration, end-to-end, build, lint, type, migration, and other checks as
applicable. Include cross-slice interactions and failure paths from the plan.
Record exact commands, environment, SHA, exit statuses, actual results, and artifacts.
Distinguish baseline failures, new failures, and unavailable checks. An unavailable
required test leaves this gate blocked; report partial progress without claiming V1
delivery complete. Do not weaken tests simply to pass.

Exit: all required checks actually passed on the integrated revision.

## Final independent review gate

Assign a fresh independent reviewer using the review playbook and report template.
Supply the original base and integrated HEAD, all specs and slice reports, decisions,
test evidence, and conflict resolutions. Require examination of cross-slice defects,
inconsistent contracts, regressions, and untested interactions.

Remediate blockers through workers within the review playbook's rejection limit. Rerun
affected checks (the full relevant suite when changes invalidate its prior result), and
obtain independent approval of the final revision. Exit only with no blocking findings
and current verification evidence.

## Human delivery gate

Present the final SHA, delivered requirements, implementation summary, verification
evidence, review dispositions, outstanding risks, and any blocked checks. State whether
the implementation gates passed.

Check whether the default branch has commits that the final SHA lacks. Identify the
repository the feature would merge into, which on a fork may not be `origin`, and fetch
its default branch first; a cached ref may be stale. With no remote, use the local
default branch and say so. Report missing commits and state that the test and review
evidence does not cover that combination. If the fetch fails, report the comparison as
unverified. Update the feature branch only if the human asks; then repeat the integrated
testing and final independent review gates on the new SHA, and this check.

Repeat the check when authorization arrives, immediately before creating a PR or merging.
If the default branch has commits you have not reported, report them and ask again. If
this check fails, do not proceed on the earlier authorization: retry it, or ask the human
whether to go ahead with the comparison unverified. A yes to that covers that specific
action even if the check fails again, but not if a later check finds unreported commits.

Ask for explicit authorization only if PR creation or a merge is desired; otherwise
finish with the local feature branch ready for review.
PR authorization does not imply authorization to merge into main/the default branch.
Never push or publish merely because the implementation plan was approved.
