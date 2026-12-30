# Implementation

Entry: approved execution plan, usable Git feature branch, accessible specifications,
and verified Orca/agent prerequisites. Load the Orca reference and installed guide.

## Foundation gate

Delegate foundation work when useful, with sole ownership of shared files. Have the
worker commit it; inspect the diff and tests against the approved contracts. Apply
the independent review protocol to substantive foundation changes. Integrate the
approved foundation onto the parent feature branch and record its exact SHA.

Exit: committed, verified foundation available locally, shared contracts documented,
and required checks/review passed. If no foundation is needed, record why and use
the approved feature base. A dirty working tree is not a shareable foundation.

## Slice dispatch and coordination

1. Fill a worker assignment for each slice. Include exact base SHA, accessible specs,
   permitted files, contracts, acceptance criteria, tests, and escalation rules.
   Explicitly prohibit PR creation, default-branch merges, unrelated edits, and
   unilateral shared-contract changes. Give workers the report template contents.
   Include the Run ID, since Orca's preamble gives workers only Task/Dispatch IDs.
   Finish the assignment before creating its Task: Orca copies the text at that point,
   and later file edits never reach the worker. Create a dependent's Task only once its
   prerequisite SHAs are known.
2. Use native Tasks and `worker-start` to create isolated child worktrees
   from the specified base. Start independent workers concurrently following Orca's
   parallel-start reference; inspect every receipt. Record Run/Task/Dispatch IDs and
   returned worktree paths. Verify each child's HEAD/base before implementation.
3. Order dependents from the approved plan's DAG. Native `--deps` is optional: when used,
   its readiness is necessary but insufficient. Either way, inspect prerequisite
   reports, commits, acceptance checks, and contract stability before dispatching a
   dependent. Task success can mean that a reviewer successfully found defects.
4. Start dependent implementation promptly once its prerequisites are implemented,
   verified, and available in its worktree; independent review may proceed in parallel.
   For one prerequisite, branch from its recorded result SHA. For several, delegate
   preparation of a dependency base in an isolated Orca child: merge the exact required
   commits, check contracts and targeted tests, commit, and record the resulting SHA.
   This staging base is not approval to integrate those slices into the parent.
5. Never assume Orca `--deps` transfers Git changes. Check commit ancestry in the
   dependent worktree. If upstream commits change after review, notify descendants,
   incorporate the fixes, and repeat affected tests and reviews before integration.
6. Use `send`, worker `ask`, and coordinator `reply`. Shared-contract questions go
   to the coordinator; consequential decisions go to the human. Continue independent
   tasks while a decision blocks another. Follow receipts on failures; no blind retries.

## Slice completion gate

Require a worker report identifying commits, diff scope, actual commands/results,
deviations, assumptions, and unresolved issues. Inspect Git history and changed-file
ownership; confirm artifacts and test evidence exist and correspond to the result SHA.
Rerun checks when evidence is missing or contradictory. Route failed acceptance
criteria back for fixes even if Orca marked the Task completed.

Exit: the implementation and required tests satisfy the assignment, changes are
committed, and the evidence is complete enough for independent review. This is not
integration approval. Keep workers available for remediation through native messages.
