# V1 validation record

Date: 2026-12-30. Platform: macOS. Orca runtime: 1.4.287.

## Verified discovery

- `orca skills get orchestration --full` and `orca skills get orca-cli` returned the
  installed guides. Runtime status reported running, reachable, and ready.
- Command help confirmed Run/Task creation, dependency lists, ready-task discovery,
  worker starts with child worktrees and explicit base refs, ask/reply messaging,
  and `send --type worker_done` with an explicit outcome.
- An attempted `orchestration worker-done --help` returned unknown command. The skill
  correctly uses the `worker_done` message type, not that nonexistent subcommand.
- `orca agent installed --json` listed Codex and Cursor, but not Claude. `claude`
  was not on the current shell's PATH. No provider was substituted for Claude.
- Claude conventions were checked against its official skill documentation. This is
  documentation verification, not proof of loading in a running Claude session.

## Local checks

- Ruby's standard YAML parser successfully parsed the frontmatter and checked the
  skill name, description type, and explicit-invocation boolean. Python's PyYAML
  was unavailable; no dependency was installed just for this check.
- A temporary standard-library Python validator checked all 14 Markdown files:
  14 relative links resolved, code fences balanced, core skill length was 63 lines,
  and required field labels were present in all four templates.
- Manual consistency review checked phase entry/exit criteria, approval boundaries,
  report versus review verdicts, dependency content propagation, ownership rules,
  and the worked example against the protocol. This was author review, not an
  independent agent review or proof that future agents will obey the instructions.
- A disposable Git fixture created a committed shared foundation, two sibling slice
  branches, and a dependent export branch. It verified prerequisite ancestry, caught
  an intentionally introduced permission-check defect, verified its correction,
  merged in dependency order, checked all expected integrated fixture contents,
  confirmed the prerequisite commit was not duplicated, and confirmed a clean tree.
  The fixture used text assertions and Git branches, not live Orca workers/worktrees.
  Integrated fixture SHA: `1ea58fc1eeb7904d7d3c568d5c115c1a29db2911`.
- The temporary validator and fixture lived outside this repository; no unrelated
  production repository was modified. The README describes how to repeat the
  structural checks and extend the fixture into a real Claude smoke test.

## Not verified here

- Claude installation, `/skills` discovery, `/feature-delivery` invocation, supporting
  file resolution in Claude, and its behavior at approval gates.
- Live Orca worker launch, simultaneous execution, wake delivery, ask/reply, native
  dependency readiness, worktree base selection, independent reviews, and remediation.
  Syntax and documented behavior were inspected; no worker was launched because the
  specified Claude agent was unavailable.
- An end-to-end feature delivery run, permission enforcement, or any remote execution.

The deliverable is structurally validated documentation. Full runtime acceptance is
pending the Claude smoke procedure in README.md. Approval gates are instructions,
not an enforcement engine. No tests or independent reviews are claimed for agent
execution that did not occur.
