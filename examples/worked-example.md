# Worked example: searchable export

Illustrative, language-agnostic walkthrough; the SHAs below are symbolic, not test
results. The target project's specifications define filtering, export permissions,
and output format. Repository instructions determine the actual language and tests.

The human approves this plan on a parent feature branch based at `B`:

```text
F: shared filter contract + test fixtures
├── A: query implementation
│   └── C: export implementation
└── BUI: search interface
```

| Node | Ownership | Acceptance | Verification |
| --- | --- | --- | --- |
| F | Shared filter definition and shared fixtures | Defined empty/invalid filter behavior | Contract checks |
| A | Query implementation and its tests | Filtering and permissions match spec | Query and access tests |
| BUI | Search interface and its tests | Submitted filters follow contract | Interface tests |
| C | Export implementation and its tests | Export uses query semantics and permissions | Export and access tests |

1. A foundation worker implements F; an independent reviewer approves it after
   inspecting the contract and checks. The coordinator integrates it and records `F1`.
2. The coordinator creates Orca Tasks and concurrently starts A and BUI in child
   worktrees with `--base-branch F1`, each with a complete worker assignment. Each
   worker verifies its base, confines edits to ownership, and records actual tests.
3. A reports commit `A1`. The coordinator inspects the report, diff, contract stability,
   and passing acceptance evidence, then starts C from `A1` while A's independent
   review proceeds. C verifies A1 is an ancestor; the task dependency alone is not
   sufficient. BUI continues independently.
4. A's reviewer finds a Medium permission defect and rejects `A1`. The coordinator
   sends it to A's implementer, who produces `A2`. C is notified immediately and
   incorporates A2 before completing. A receives independent approval of A2 after
   remediation checks; C repeats affected tests and is reviewed at its updated SHA.
5. BUI reports `U1`, C reports `C1`; fresh reviewers approve the exact revisions.
   The parent integrates A2, U1, and C1 in dependency order. Preserving merge ancestry
   prevents A's commits from being duplicated when C is merged.
6. Integrated tests cover search-to-export equivalence, invalid filters, denied
   access, and the complete relevant project suite. A fresh final reviewer checks
   the combined feature, including permission behavior and conflict resolutions.
7. The final report names the actual integrated SHA, commands/results, review reports,
   and remaining low-severity risks. The coordinator stops at the local feature
   branch unless the human explicitly authorizes a PR or default-branch merge.

If the query test environment is unavailable at step 3, C's release gate stays
blocked; the coordinator can still progress BUI and report the missing prerequisite.
An Orca `worker_done --outcome succeeded` message never overrides that blocker.
