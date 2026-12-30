# Execution plan: <feature>

- Plan revision / date:
- Target repository / applicable instructions:
- Feature and slice specifications (paths/links, revisions):
- Parent feature branch / original base SHA:
- Artifact location (accessible to each worker):
- Orca executable / version / available agents:
- Baseline checks and actual results:

## Requirements and boundaries

| Requirement ID | Observable acceptance criterion | Owning slice | Verification |
| --- | --- | --- | --- |
| | | | |

## Shared foundation and contracts

- Foundation scope (or why none), owner, and readiness checks:
- Shared contracts and architectural decisions:
- Database/migration ordering and compatibility (or not applicable):

## Dependency DAG and ownership

List nodes and directed prerequisite → dependent edges; check for cycles.

| Slice | Responsibility | Dependencies | Permitted files (including tests/generated files) | Base selection | Acceptance/testing |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

- Parallel groups / concurrency limit / execution order:
- Shared-file conflicts and resolution:
- How prerequisite commits become available in dependent worktrees:
- Independent slice reviewers / final reviewer selection:
- Dependency-ordered integration strategy:

## Risks, verification, and decisions

- Risks and mitigations:
- Slice, integrated, and cross-slice testing strategy:
- Required commands/environment and unavailable prerequisites:
- Decisions requiring human approval:
- Out of scope:

## Approval and evidence record

- Human approval: pending / approved; plan revision and message reference:
- Consequential amendments and approvals:
- Orca Run ID (record before creating any Task):
- Foundation SHA, readiness evidence, rejection count:
- Slice → Run/Task/Dispatch IDs, workspace, result SHA, report, review disposition, rejection count:
- Integrated SHA, test evidence, final review, rejection count:
- Default-branch commits missing from the integrated SHA (checked when, against which repository and ref):
- Session resumptions: discrepancies found, human reconfirmation reference:
- PR authorization: not granted / explicit message reference:
- Default-branch merge authorization: not granted / explicit message reference:
