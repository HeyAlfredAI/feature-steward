# Orca capability reference

This is a small command map, not a replacement for Orca's version-matched guide.
The syntax below was checked against installed Orca 1.4.287 on 2026-12-30.

## Resolve and inspect

Resolve the executable once: use `ORCA_CLI_COMMAND` when set; otherwise use `orca-dev`
in an Orca dev session with `ORCA_DEV_REPO_ROOT`; on Linux outside Orca-managed
terminals use `orca-ide` (bare `orca` may be a screen reader); otherwise use `orca`.
Below, `ORCA` is a placeholder for that executable, not a literal shell command.

```text
ORCA skills get orchestration
ORCA skills get orca-cli
ORCA status --json
ORCA agent installed --json
ORCA orchestration worker-start --help
```

Load `orchestration --full` if required references are unavailable individually.
Require a reachable runtime, an Orca-managed target Git workspace, and an available,
authenticated `claude` agent for the documented Claude workflow. Do not silently
substitute another provider. Never initialize a target folder merely to make native
worktree creation work; report that Git/workspace setup is required.

## Native coordinator commands

Read `references/coordinator-loop.md`, `references/placement-and-remote.md`, and
`references/parallel-start.md` from the installed orchestration guide when using
DAGs, child worktrees, and parallel starts respectively:

```text
ORCA skills get orchestration --reference references/coordinator-loop.md
ORCA skills get orchestration --reference references/placement-and-remote.md
ORCA skills get orchestration --reference references/parallel-start.md
ORCA orchestration run-create --environment local --objective "<feature>" --json
ORCA orchestration task-create --environment local --run <run-id> --spec-file <absolute-assignment-path> [--deps <json-array-of-task-ids>] --json
ORCA orchestration task-list --environment local --run <run-id> --ready --brief
ORCA orchestration task-list --environment local --run <run-id> --json
ORCA orchestration worker-start --environment local --run <run-id> --task <task-id> --worktree new-child --name <slice-name> --base-branch <verified-ref-or-sha> --agent claude --json
```

Substitute actual IDs and shell-quote arguments correctly. `--spec-file` is read on
the calling machine when the Task is created, by `task-create` or by `worker-start`
without `--task`. `worker-start --task` uses the stored text and does not reread the
file. From the same-project Git workspace omit `--repo`; do not assume
the project visible in the app is the caller's project. Follow the installed placement
guide if the workspace is ambiguous. V1 documents local execution only.

Record the Run ID in the plan as soon as `run-create` returns, before creating Tasks.
`--ready` hides dispatched and finished Tasks; omit it when reconciling after a resume.

The coordinator schedules workers: Runs and Tasks do not automatically launch them.
Optional `--deps` expresses task readiness, not review approval or Git content propagation.
Inspect results before starting ready tasks. `--base-branch` selects a Git ref for a
new worktree; verify the actual checkout and ancestor commits after creation.

For real concurrency use the installed parallel-start recipe: separate assignment
files, parallel launches in one shell command, individual stdout/stderr receipts,
and every exit status inspected. Do not repeatedly invoke sequential starts and call
them simultaneous. Let Orca create worktrees; do not create worker checkouts manually.
Do not specify model/effort unless the human requests it.

## Messages and completion

```text
ORCA orchestration send --to dispatch:<dispatch-id> --subject "<topic>" --body-file <message-path> --json
ORCA orchestration ask --question "<blocking question>" --json
ORCA orchestration reply --id <message-id> --body-file <answer-path> --json
ORCA orchestration worker-read --dispatch <dispatch-id>
ORCA orchestration worker-show --dispatch <dispatch-id>
```

Workers use their injected preamble's exact Task/Dispatch IDs and sender instructions.
The preamble omits the Run ID, so the assignment must supply it. Completion is
a message type, not an `orchestration worker-done` subcommand:

```text
ORCA orchestration send --type worker_done --task-id <task-id> --dispatch-id <dispatch-id> --outcome succeeded --subject "<slice report>" --body-file <report-path> --json
```

`succeeded` means the assignment finished, even if its report rejects a slice or
contains failing checks. `failed` means the worker could not finish. Never rewrite
a reported failed task as completed to unblock dependencies. Inspect the report.

Use files for multiline content; avoid heredocs/here-strings per Orca's guide. After
dispatch or worker `ask`, end the turn when no independent work remains. Orca wakes
the recipient; follow any receipt `next` instruction. Run `check` only when a wake
explicitly requests it. No polling scripts or terminal steering of workers.

Messages to finished Dispatch IDs may create follow-up Tasks. Record the returned
identity; remediation needs fresh evidence and review. Read receipts instead of
assuming the original Task was reopened.

## Failures

Follow the exact receipt and installed recovery reference. Do not blindly retry
`worker-start`, `send`, or `reply`, create duplicate Tasks, or reset state. Unknown
liveness does not prove exit. Report unavailable capabilities and blocked gates;
V1 implements no automatic session recovery; resume manually as `SKILL.md` describes.
Native resource cleanup must follow Orca's ownership/liveness rules and preserve
user-owned or uncertain resources.
