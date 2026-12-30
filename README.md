# Feature Steward

A reusable Claude Code skill that makes Claude the coordinating staff engineer for
complex feature work. Orca supplies workers, isolated worktrees, Tasks, and messaging;
the skill supplies planning, handoff formats, independent review, and evidence gates.

## Install

Keep this repository as the version-controlled source. For personal use across
projects, clone it directly to the skill directory:

```sh
git clone https://github.com/HeyAlfredAI/feature-steward.git ~/.claude/skills/feature-steward
```

Alternatively, link your existing checkout on macOS/Linux:

```sh
mkdir -p ~/.claude/skills
ln -s /absolute/path/to/feature-steward ~/.claude/skills/feature-steward
```

Do not overwrite an existing installation. For a team installation, copy `SKILL.md`,
`playbooks/`, `templates/`, `references/`, `examples/`, `README.md`, `VALIDATION.md`, and `CHANGELOG.md`
into the target repository's `.claude/skills/feature-steward/` and commit them there.
Do not copy this repository's `.git/`.

Start a fresh Claude Code session in the target project's Orca workspace. Check
`/skills` for `feature-steward`, then invoke it explicitly:

```text
/feature-steward specs/search-export.md specs/slices/
/feature-steward Implement the approved feature described in docs/features/import.md
```

The skill runs in the coordinator's conversation, with phase files loaded as needed.
It does not use `context: fork`, install hooks, or grant blanket tool permissions.
Its `disable-model-invocation: true` setting requires deliberate user invocation.
These installation and invocation conventions follow the
[official Claude Code skill documentation](https://code.claude.com/docs/en/skills).

## Prerequisites

- Claude Code available and authenticated through an Orca-supported session.
- A running Orca runtime with its bundled orchestration guide, native Tasks,
  `worker-start`, child worktrees with explicit base refs, and dispatch messaging.
- Preferably, a coordinator running as an Orca chat. In a terminal, turn off **Prompt
  suggestions** in Claude Code's `/config` before starting. Orca 1.4.327 reports a
  suggestion as an unsent draft and holds back its wake-ups, so the run stalls silently.
  Changing the setting mid-run can lose a wake-up. If a run stalls, submit a short
  message, such as "check on the workers". See [VALIDATION.md](VALIDATION.md).
- A target Git repository registered in Orca, with an agreed feature branch and a
  clean working tree for integration. Do not convert unrelated folders automatically.
- Access to specifications, repository instructions, dependencies, and required tests.
- Permission to create local worker worktrees and commits. Publication is separately
  authorized; this skill never treats plan approval as PR or merge approval.

V1 documents local workers. Other machines, automatic recovery, custom dashboards,
state infrastructure, metrics, self-modification, and adaptive orchestration are
future possibilities, not implemented features. Orca's own native state is used.

## How to use it

Supply all feature/slice specification paths or accessible issue references. The
coordinator reads repository instructions and implementation before proposing a DAG,
ownership boundaries, shared foundation, tests, and decisions for approval. It stops
before implementation until you approve that specific plan in the coordinator's chat.
Approval relayed by another agent does not count. If the feature is too small to benefit
from separate workers, it recommends an ordinary session instead and lets you choose.

After approval it delegates implementation, coordinates contracts, commissions
independent reviews, and integrates approved commits in dependency order. Dependent
implementation can start before unrelated work finishes. Every gate requires evidence;
task completion and the worker's own confidence do not count as independent review.
Two rejections of the same slice, or of the final feature, bring the decision back to
you. If you resume in a new session, the coordinator asks you to reconfirm approvals.

Project-specific commands and conventions belong in the target repository and plan,
not this skill. Workers receive self-contained assignments because they may not inherit
the coordinator's skill or conversation. Keep reports in an agreed project artifact
location and reference exact commit SHAs; no custom execution database is required.

Read [the worked example](examples/worked-example.md) for foundation, parallel slices,
a dependent slice, reviewer remediation, and final integration. The
[Orca reference](references/orca.md) maps the protocol to installed native commands.

## Quality gates

| Gate | Required exit evidence |
| --- | --- |
| Planning | Human approval of a concrete plan revision |
| Foundation | Shared contracts committed, checks passed, substantive changes independently approved |
| Slice completion | Commits, ownership/diff check, actual acceptance/test evidence |
| Independent slice review | Approval of current SHA; no blocking findings |
| Integration | Approved revisions merged in dependency order; contracts/conflicts checked |
| Integrated testing | Complete relevant suite passed on integrated revision |
| Final independent review | Combined feature approved; remediation verified |
| PR / default-branch merge | Separate explicit human authorization for each action |

These are agent instructions, not mechanical enforcement. Repository permissions and
human review remain necessary. Missing required evidence blocks the affected gate.

## Maintain and update

1. Review changes to this source repository and update `CHANGELOG.md`.
2. Recheck the installed Orca guide and command help; avoid pinning a guessed minimum
   version. Run the validation procedure below after protocol or template changes.
3. Commit the reviewed update. For clone installations, use `git pull --ff-only`
   after checking for local edits. Symlink installations follow their source checkout;
   copied installations require copying the updated files together.
4. Start a fresh Claude session and verify `/skills` and `/feature-steward` again.
   For rollback, select a previously reviewed commit or restore its complete file set.
   The skill must never modify its own instructions during feature execution.

## Validation

See [VALIDATION.md](VALIDATION.md) for this release's actual checks and limitations.
To validate a future update:

1. Check YAML frontmatter, skill name, relative Markdown links, and phase routing.
   Check all four templates against the protocol fields and quality gates.
2. Inspect command help against the installed Orca version. Verify the distinction
   between native Task success and quality approval; never invent worker commands.
3. In a disposable Git repository, exercise foundation → parallel slices → dependent
   slice → ordered integration, verifying ancestry and running the fixture checks.
4. With Claude available in Orca, install the skill and invoke it against disposable
   specs. Verify it stops for planning approval and refuses a relayed approval. After
   the human approves in the coordinator's chat, observe concurrent
   child workers, an ask/reply exchange, reports, a rejecting reviewer and remediation,
   dependent commit availability, integrated tests, and final independent review.
5. Confirm no PR/default-branch merge occurs without separate authorization. Record
   actual outputs and failures. If Claude is unavailable, mark step 4 and end-to-end
   invocation unverified rather than claiming acceptance is complete.
