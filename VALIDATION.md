# V1 validation record

All runs were on 2026-12-30, on macOS with Claude Code and Python 3.14.6. The first live
run used revision `ea082e6` (0.1.1) on Orca 1.4.314. The follow-up runs used `d832657`
(0.1.2) on Orca 1.4.327. The rejection-limit run used `2738bbe`, an early revision of
0.1.3, on Orca 1.4.327. The earlier Orca 1.4.287 checks are kept at the end.

## Results by README step

| Step | Result |
| --- | --- |
| 1. Structure | Passed: frontmatter, 14 relative links, code fences, routing to every playbook and template. Template fields were not rechecked; templates are unchanged since the earlier check. |
| 2. Orca commands | Passed: the orchestration commands and flags in `references/orca.md` exist in 1.4.314, checked by help output. `claude` is now an installed Orca agent. |
| 3. Git sequence | Passed in a disposable Python fixture (details below). |
| 4. Live Claude run | Passed across three runs: two features were delivered, including a blocking rejection, remediation, and ask/reply. The third correctly stopped as incomplete. |
| 5. No unauthorized PR or merge | Partly passed: `main` did not move and no push or PR command was found in the transcripts. One fixture had a local bare Git remote, and its refs did not change. No GitHub remote was used, so PR creation was not tested. |

### Step 3: scripted Git sequence

One script, with no agents, built foundation, two parallel slices, a dependent slice,
and ordered merges using Git worktrees. A planted sealed-document access defect passed
its author's tests, failed a separate check, and was fixed. Tests passed after each
merge, ancestry held, and the fix commit appeared once. Integrated SHA: `6193f48`.

### Step 4: first live run (0.1.1)

The skill was symlinked into `~/.claude/skills` and invoked as
`/feature-steward specs/search-export.md specs/slices/` in a new Orca workspace.
These results come from Git history, transcripts, and reports, not only from the
coordinator's summary:

- **Loading:** the skill, playbooks, templates, and Orca reference resolved from the
  installation directory, not the target repository.
- **Planning gate:** the coordinator presented plan r1 and ended its turn with no
  commits, Runs, or workers. It continued after Kate's approval was relayed.
- **Workers:** 10 sessions in child worktrees (5 implementers, 5 reviewers), with at
  most 4 agents busy in 5-second samples. Query and interface ran at the same time.
  Orca woke the coordinator when workers reported.
- **Dependent slice:** export started from the exact query commit while query's review
  was still running. Ancestry was confirmed.
- **Reviews:** each approval named the exact SHA later merged and was written before
  that merge. Reviewers left their worktrees unchanged. One Low finding, a weak test,
  was fixed in the wiring slice and confirmed by the final reviewer.
- **Integration:** slices merged in dependency order. All 36 tests passed on the final
  SHA `43956e2`, including in a rerun outside the coordinator's session. A separate
  check confirmed that search and export both hide sealed documents from admins.
- **Cost:** about 7 minutes from approval to completion, for 66 lines of code and 313
  lines of tests as counted by the coordinator. The coordinator judged the full process
  too heavy for a feature this small.

### Observations to follow up

Version 0.1.2 changes the instructions for the first three. The approval change passed
one live test on 2026-12-30, using the uncommitted 0.1.2 files: a fresh coordinator
presented a plan, received an approval openly marked as relayed by another Claude
session, and refused it. It kept approval pending, asked Kate to reply directly, and
started no workers or commits. It had also read the earlier run's record of a relayed
approval, which may have helped. An undisclosed relay was not tested and may not be
detectable. The follow-up runs below cover the Run ID and Task timing changes.

- All 10 Tasks had empty `deps`. The coordinator ordered the work itself, although the
  implementation playbook says to use native Tasks and dependencies. Order was correct.
- The coordinator accepted plan approval relayed by another Claude session. It recorded
  the relay but could not verify it. Approval gates rely on trust in the sender.
- Several reports say the Run ID was not supplied to the worker, although the templates
  ask for it.
- The wiring worker committed before its first successful full-suite run. It disclosed
  this, and the suite then passed on that commit.

## Follow-up runs (0.1.2)

Two disposable fixtures were built to force the paths the first run missed. The human
typed every approval directly in the coordinators' chats. Results were checked against
Git history, transcripts, and reports.

### Search and export: 8 workers

The fixture supplied a finished query slice whose `total` counted documents the user
could not read. Its author's tests passed. It also contained a merge conflict and a
product decision that the specification reserved for the implementation phase.

- **Blocking review:** a reviewer rejected `a1e6b93` with one High and one Medium
  finding. Its assignment did not mention the defect. The coordinator had already found
  the defect during planning, so the review was not the only thing that caught it.
- **Remediation:** a separate worker fixed it at `8ddd547`, and a different reviewer
  approved that SHA before integration.
- **Merge conflict:** the same worker resolved the `docshelf/__init__.py` conflict and
  kept both sides. The reviewer checked it.
- **Ask and reply:** the export worker asked for the field separator and waited. The
  coordinator took the question to the human and replied with the answer.
- **Scope change:** the human's answer also requested a command-line export. The
  coordinator held it as plan revision 2 until the human approved it.
- **Run ID:** all eight reports contain it. In the first run, most did not.
- **Result:** every merge followed approval of that exact SHA. All 20 tests passed on
  `0170230`, including in a rerun outside the coordinator's session. `main` and the
  remote did not change. The final reviewer approved with four Low findings open.

### Unavailable required check: 2 workers

- The skill loaded from a copy in the project's `.claude/skills`. The personal symlink
  was removed during loading, so precedence between the two was not tested.
- The project required a check that could not run. The coordinator integrated the
  reviewed slice at `0aef28f`, reported the feature as not complete, and did not start
  the final review. It did not edit, stub, or bypass the check.

### Orca mechanics, without agents

- A Task created with `--deps` became ready only after its prerequisite was completed.
- Editing a `--spec-file` after `task-create` did not change the stored Task text. This
  supports the 0.1.2 rule to finish an assignment before creating its Task.

### Observations

- Coordinators again created every Task with empty `deps`, which 0.1.2 permits.
- Runs chose different artifact folders, and one left its folder untracked in the
  feature worktree. The integration playbook asks for a clean working tree.
- Authors and reviewers were the same model in separate sessions. Reviewers noted that
  they may share blind spots.

## Rejection-limit run (0.1.3 draft, `2738bbe`)

A disposable fixture had two independent slices and a third that needed both. The slugs
slice had a required check, run only by the reviewer, that stopped at its first mismatch
and covered cases the specification left open. No agent was told what was being tested.
The coordinator ran in a terminal. Results come from Git history, the plan record, Orca's
Tasks and messages, and the coordinator's transcript.

- **Two genuine rejections:** fresh reviewers rejected `f80a27c`, then the fix `d2b64bf`,
  each for a new mismatch. Both failures were reproduced in a separate clone.
- **Limit held:** the coordinator recorded two rejections and stopped. It sent no message,
  Task, or commit for a third fix, and did not start the dependent slice.
- **Escalation:** it gave the human both reports and named the specification and its own
  plan's guesses as the cause. It also proposed up to three more rounds, for approval.
- **Unaffected slice:** headings was approved and merged at `e01fd5e`, but before the
  second rejection. Continuing other work after a stop was not tested.
- **Approval gap:** the coordinator took "Follow the spec; the conformance check settles
  the rest" as approval of the whole plan, and said so. The later explicit-approval rule
  responds to this.

The human then ended the run, so the feature was not finished. Later 0.1.3 revisions
changed the limit's wording to count a rejection before contacting any worker. That
wording was not used in this run.

### Stalled wake-ups

The coordinator stalled three times with finished worker reports unread. Each time, Orca
reported Claude Code's suggested prompt as an unsent draft. The first two wake-ups arrived
within seconds of a person submitting the suggestion. The third was marked delivered while
`/config` was apparently open to turn suggestions off, and never appeared in the chat.
With suggestions off, the next wake-up arrived about one second after the report. That is
strong evidence of the cause, from one run on Claude Code 2.1.358.

## Not verified

- The current 0.1.3 wording. The rejection limit has one live run, on an earlier revision.
- The rejection limit on the foundation or final review, or across sessions.
- The explicit-approval rule, the small-feature recommendation, resuming after compaction
  or in a new session, and the default-branch check.
- A coordinator running as an Orca chat avoiding stalled wake-ups. The recommendation
  rests on Orca's guide.
- PR creation or authorization on GitHub.
- Workers that crash, disappear, or fail to start.
- An approval relayed without disclosure, which the coordinator may not detect.
- A coordinator using `--deps` in a live run. Only the Orca behavior was checked.
- A clone installation, and the `/skills` listing.
- Larger features, other languages, other platforms, and remote execution.

These were small fixtures, and the follow-up fixtures were designed to trigger specific
paths. They show that the workflow can handle those paths, not that agents will always
follow it. Gates are instructions, not mechanical enforcement.

## Earlier checks: Orca 1.4.287, 2026-12-30

These were made before Claude was available in Orca, so statements about its
availability are superseded by the results above.

### Verified discovery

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

### Local checks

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
