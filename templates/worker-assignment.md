# Worker assignment: <slice ID and title>

- Objective and deliverable:
- Target repository / parent feature branch:
- Workspace (worker confirms from its own checkout):
- Base SHA / required prerequisite SHAs:
- Run ID (coordinator fills in before creating the Task):
- Task / Dispatch IDs (worker reads from the injected Orca preamble):
- Specification references and relevant contents:
- Repository instructions:
- Dependencies and readiness evidence:
- Permitted file ownership (including tests/generated files):
- Shared contracts and architectural constraints:
- Acceptance criteria with requirement IDs:
- Testing requirements: commands, environment, expected behavior:
- Report destination and report template contents:

## Mandatory operating rules

Verify the expected base and prerequisite ancestry before editing. Stop and report
missing prerequisites. Work only in the assigned worktree and ownership scope.
Commit your changes and report their exact SHAs. Preserve unrelated work.

Do not change shared contracts, dependencies/lockfiles outside ownership, or unrelated
files unilaterally. Do not open PRs, push, merge into main/the default branch, run
production migrations, or rewrite another worker's history.

Resolve routine choices within the assignment. Use Orca `ask` for ownership or
contract changes and consequential architectural/product/security/safety questions;
end your turn and await the reply. Batch non-blocking questions when practical.
Continue only unaffected work while a decision is pending.

Follow the dispatch preamble and installed Orca guide for reporting completion.
Include the worker-report fields and actual results, even failed tests. An Orca
successful task outcome means the assignment finished, not that acceptance passed.
