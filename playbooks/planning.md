# Planning

Entry: a feature request and access to its target repository and specifications.

1. Inspect repository instructions, Git status, current branch, and existing
   implementation. Use CodeGraph first when required by repository instructions.
   Read every feature and slice specification; resolve missing or conflicting inputs.
2. Identify observable acceptance criteria and existing tests. Establish the baseline
   with relevant checks; record pre-existing failures separately from regressions.
3. Identify contracts, architectural decisions, migrations, compatibility concerns,
   and risks. Keep shared foundation minimal: only what multiple slices require.
   Specify migration ordering and verification without running production migrations.
4. Construct an acyclic dependency graph. Separate implementation dependencies from
   review/integration gates. Assign non-overlapping file ownership; serialize shared
   files or put their necessary changes in the foundation. Include generated files,
   lockfiles, schemas, and tests in ownership decisions.
5. Check that the feature needs this process. If it does not yield at least two slices
   that benefit from isolated workers, recommend an ordinary Claude Code session, say
   why, and let the human choose before you complete the full plan. If they choose the
   ordinary session, this skill's workflow ends here: skip the remaining steps, phases,
   and gates, and do the work directly. PRs and default-branch merges still need
   explicit human authorization.
6. Specify the exact feature branch/base, foundation contents, slice boundaries,
   prerequisite commits, test strategy, reviewer responsibilities, and safe concurrency.
   Prefer useful parallelism over agent count; normally start at most four workers.
7. Verify Orca readiness and available agents using the installed guide. Choose an
   artifact location where assignments/reports remain accessible to their recipients.
   Record paths and IDs in ordinary plan/report documents; build no state service.
8. Complete the execution-plan template. Explain consequential decisions and risks,
   then ask the human to approve this concrete plan. Do not start implementation yet.

Exit: the human's choice of an ordinary session, or explicit approval of the identified
plan revision, recorded with its scope, plus resolved implementation prerequisites.
Silence is not approval, and neither is an answer to a question other than whether they
approve the plan, or approval relayed by another agent. The human must clearly approve
the plan in this chat. Discovery and read-only investigation may continue while approval
is pending.
